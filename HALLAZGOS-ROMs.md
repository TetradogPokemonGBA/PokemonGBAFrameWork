# Hallazgos sobre las ROMs de Pokémon (GBA)

Documento de trabajo con lo que se ha ido averiguando al construir
`PokeEmpty` y su herramienta `rom2pack`, que extrae packs de contenido
desde cualquier ROM de Pokémon (cualquier idioma, cualquier compilación).

El objetivo es que este framework pueda leer esas ROMs **sin** conocer de
antemano el idioma ni la compilación, que es justo lo que hacia falta para
generar los packs de `PokeEmpty`.

Todo lo que hay aqui son **hechos medidos** sobre ROMs reales (16 MB, region
JAP / USA / ESP / ITA / FRA / DEU), no suposiciones.

---

## 1. Cabecera de la ROM

Los datos que nos interesan estan en los primeros bytes:

| Offset | Qué es |
|---|---|
| `0x00..0x03` | punto de entrada (branch) |
| `0xA0..0xAB` | título (ASCII, 12 bytes) |
| `0xAC..0xAF` | **código de juego**: `BPEE` (Emerald), `BPRE` (FireRed), `BPGE` (LeafGreen), `BPRS`/`BPGS` (ES), `BPEF`/`BPRF`/`BPGF` (FR), `BPEI`/`BPRI`/`BPGI` (IT), `BPED`/`BPRD`/`BPGD` (DE), `BPEJ`/`BPRJ`/`BPGJ` (JA) |
| `0x104` | **código de idioma**: `1`=JA, `2`=EN, `3`=FR, `4`=IT, `5`=DE, `6`=KO, `7`=ES |

El código de idioma es la clave: sin él, el escáner de texto no sabe qué
bytes son imprimibles.

> Nota: el punto de entrada a `0x00` **no** es el punto de entrada real. En
> las ROMs de Pokémon el header apunta a la rutina de arranque; el código
> real empieza en `0x08000000` en modo **ARM**, y salta a Thumb más
> adelante. Un emulador que arranque en Thumb desde el header se queda
> colgado (`SWI: 0`).

---

## 2. Charsets de texto

El texto **no** es ASCII: usa un charset propio. Los rangos que importan:

| Bytes | Qué son |
|---|---|
| `0x00` | espacio |
| `0x01..0x2B` | **acentos y signos** (A mayúscula acentuada, N con tilde, a acentuada, `¿`, `¡`...) |
| `0x35`, `0x36` | `=`, `;` |
| `0x51..0x5D` | `¿`, `¡` y signos |
| `0x68`, `0x6F` | `a` con circunflejo, `i` con tilde |
| `0x79..0x7C` | flechas |
| `0x84..0x86` | super/subíndices |
| `0xA1..0xAA` | dígitos `0`-`9` |
| `0xAB..0xB0` | símbolos (`¡`, `¿`, `…`, ...) |
| `0xBB..0xD4` | `A`-`Z` |
| `0xD5..0xEE` | `a`-`z` |
| `0xF0..0xFB` | `:` `;` `!` `?` `.` `-` `/` `'` `"` `(` `)` `[` `]` |
| `0xFF` | fin de cadena |

### El detalle que rompe todo

**El charset retail es más ancho que el del decomp.** Empieza en `0xA1`, no en
`0xBB`: los símbolos `0xAB..0xB0` (`¡`, `¿`, ...) son válidos. Si empiezas en
`0xBB`, el **item 0** de la tabla de items se pierde (su nombre usa `0xAC`) y
con él se cae la tabla entera.

**El rango `0x01..0x2B` es obligatorio.** Si el escáner lo ignora, las cadenas
en español, italiano, francés y alemán se **truncan en el primer carácter
acentuado**, y las tablas dejan de detectarse bien. Es la causa de que
muchas herramientas aparentemente "no funcionen" con ROMs no inglesas.

### Charset japonés

Las ROMs japonesas usan **otro charset** (el del juego original, anterior a
la internacionalización):

| Bytes | Qué son |
|---|---|
| `0x01..0x50` | hiragana (80 caracteres) |
| `0x51..0xA0` | katakana (80 caracteres) |
| `0xAB..0xB0` | puntuación japonesa (`。`, `！`, `？`, `ー`...) |
| `0xBB..0xEE` | igual que en occidente |

Las cadenas japonesas **no contienen ni una letra latina**. Si el escáner
exige una letra para dar por válida una cadena, no detecta nada: la
cobertura del japonés cae del 60% al 12%.

Solución: parametrizar el escáner por idioma (el byte `0x104` lo dice) y
considerar "letra" a las kana cuando el idioma es japonés.

---

## 3. Las tablas de texto

El texto se referencia desde el código mediante **punteros absolutos** a
`0x08000000 + offset`. Las tablas son arrays de esos punteros.

Para encontrar el texto de una ROM **sin ROM de referencia**:

1. Escanear byte a byte buscando cadenas (bytes imprimibles + `0xFF`).
2. Buscar **grupos de punteros consecutivos** que apunten a texto.
3. Un grupo de ≥2 punteros es una tabla.

Los punteros son la clave: leer el puntero en la **misma posición** del
código de otra ROM lleva directamente al texto de esa ROM, aunque la zona de
datos se haya desplazado por el idioma. Es el mismo mecanismo que usa
`PokeEmpty`.

**Lo que NO funciona**: alinear dos ROMs por offset fijo. La zona de datos
se mueve, y el desplazamiento **no es global**: en Emerald, el desplazamiento
de una sub-zona es `+0x6264` y el de la siguiente `+0x2ADC`. No hay un
offset único que valga para todo.

### Emparejar tablas entre idiomas

Para emparejar la tabla *i* de la ROM de referencia con la tabla *j* de la
ROM del usuario, el índice por sí solo no es fiable (el escáner detecta
sub-tablas de longitudes distintas según el idioma). Lo que funciona es un
**alineamiento de secuencias** (Needleman-Wunsch) usando:

- el **número de entradas** como rasgo principal,
- los **hashes coincidentes** como refuerzo.

Con eso se emparejan 281/281 tablas en Emerald y 168/172 en FireRed.

---

## 4. Compresión: el detalle que rompe la comparación de gráficos

Parte del contenido está comprimido. Los formatos:

### LZ77 (`LZ77UnCompVram`)

```
[0x10][tamaño 3 bytes, little endian][bloques de 8 flags]
```

- Un byte `flags` contiene 8 bits, del bit alto al bajo.
- Bit a `1`: referencia hacia atrás. Siguen 2 bytes:
  - `longitud = (byte0 >> 4) + 3`
  - `distancia = ((byte0 & 0xF) << 8 | byte1) + 1`
- Bit a `0`: un byte literal.

### RLE (`RLEUnCompVram`)

```
[0x30][tamaño 3 bytes][órdenes]
```

- Byte de orden con el bit alto a `1`: repetir el siguiente byte
  `(flags & 0x7F) + 3` veces.
- Con el bit alto a `0`: copiar `(flags & 0x7F) + 1` bytes literales.

### Por qué esto importa

**El contenido descomprimido es idéntico en todos los idiomas. Los bytes
comprimidos NO lo son.** El compressor elige las referencias según lo que
tiene alrededor, así que el mismo gráfico sale con bytes distintos en cada
ROM.

Medido sobre Emerald EN vs DE: **4694 de 4780 bloques LZ77 (98%)** tienen
contenido byte a byte idéntico. Los 86 que difieren son gráficos que cambian
con el idioma.

**Conclusión: el ancla para emparejar gráficos entre idiomas es el hash del
contenido *descomprimido*, nunca el de los bytes comprimidos.**

### Trampa: el byte `0x30`

El byte `0x30` (cabecera RLE) aparece **también** en los tiles 4bpp sin
comprimir. Si se interpreta como RLE wherever aparece:

- se generan miles de falsos positivos,
- y se **tapan bloques LZ77 legítimos** que están justo detrás.

Medido: con RLE activo se detectan 3590 bloques; solo con LZ77, **4780**.
Por eso el escáner de bloques debe recorrer **solo LZ77**, y el RLE buscarlo
puntualmente cuando haga falta.

---

## 5. Gráficos: cómo localizarlos en cualquier idioma

Los assets (sprites, paletas, tilemaps) se localizan en **tres fases**:

### Fase 1 — hash del contenido lógico

Se recorren los bloques comprimidos de la ROM, se descomprimen y se compara
el hash del contenido con el del perfil. Es el ancla exacta.

Además, en los ROMs japoneses el contenido se guarda **sin comprimir**
(433 de 497 assets de FireRed aparecen byte a byte idénticos en JA), así que
también hay que probar la búsqueda **por bytes crudos**.

### Fase 2 — delta respecto a un vecino

Los assets mantienen **su orden y sus distancias** dentro de la zona de
datos. Si un asset está en `X`, el siguiente está en `X + delta`.

Sirve para los gráficos **cambian con el idioma** (el texto dibujado en
pantalla, las banderas): su contenido no coincide, pero su posición sí.

### Lo que NO sirve: los punteros del código

Un puntero a un asset está en la **zona de datos**, no en el código. Y la
zona de datos se mueve entre idiomas, así que el puntero no sirve como ancla.
Medido: solo 10 de 276 assets se localizaban bien por puntero.

### Cobertura medida

Sobre 20 combinaciones de juego e idioma (3 juegos × hasta 6 idiomas):

| Juego | EN | ES | FR | IT | DE | JA |
|---|---|---|---|---|---|---|
| Emerald | 278 | 277 | 277 | 276 | 276 | 272 |
| FireRed | 496 | 494 | 493 | 494 | 494 | 482 |
| LeafGreen | 496 | 494 | 494 | 494 | 494 | 483 |

Sobre 497 assets del perfil de FireRed: **482-496 localizados** según el
idioma.

---

## 6. Descubrir el contenido sin decomp: el metodo de las huellas

Para una **compilacion** o un **ROM hack** no hay decomp: no hay nombres de
simbolos ni tamanos. Hay que **deducirlo** de la ROM.

### La idea

Un asset se detecta por **dos señales** que se refuerzan:

1. **Un puntero lo referencia.** Los assets (graficos, paletas, tilemaps) se
   referencian desde el codigo con punteros absolutos, igual que las tablas
   de texto. El puntero dice *donde* esta el asset.
2. **El asset tiene forma.** Su contenido lo delata:
   - una **paleta**: 32 bytes (16 colores de 16 bits) con los bits de alfa
     (el bit 15) iguales en todos los colores;
   - un **tilemap**: pares de bytes con el indice de tile en 10 bits
     (bits 0-9) y unos flags;
   - un **grafico**: multiplos de 32 bytes (un tile 4bpp son 32 bytes).

### El tamano

Los assets van **seguidos** en la zona de datos: el final de uno es donde
empieza el siguiente. Asi que el tamano es la distancia hasta el siguiente
asset.

Los assets de una tabla (los 412 sprites de los Pokemon, las 126 paletas,
los 1537 textos) suelen tener **todos** el mismo tamano, y ese tamano se usa
para el ultimo de la cadena.

### Lo que se midio

Comparando el descubrimiento con el manifiesto del decomp (Emerald ingles):

| medida | valor |
|---|---|
| assets localizados | **93%** (382 de 411) |
| ...con el tamano exacto | 63% |
| paletas | 114 de 126 |
| tilemaps | 33 |

Y sobre el *Emerald (J)(Independent)* (una compilacion, sin decomp):

| medida | valor |
|---|---|
| tablas de texto | 1537 (el oficial tiene 281) |
| assets | 34068 |
| pistas de audio | 2033 |

### La trampa: la zona de datos NO se deduce por densidad

La primera idea era "la zona de datos es donde hay mas punteros". **No
funciona**: la zona de *codigo* tiene mas punteros que la de datos (cada
funcion referencia tablas y cadenas). Medido: la ventana mas densa esta en
`0x00300000` (codigo) y los assets estan en `0x0DC0000`.

Lo que si funciona es la **forma del contenido**: se recorren los punteros y
se ve que el target tiene forma de asset. Sin ninguna zona beforehand.

### Sin offsets fijos

Todo el proceso usa solo:

- la base de la ROM en el espacio de la GBA (`0x08000000`), que es una
  direccion del *hardware*, no un offset del fichero;
- la cabecera (`0xAC` codigo de juego, `0x104` idioma), que es del hardware.

Ningun offset del contenido. Por eso funciona igual con una compilacion.

### El byte identificador: donde NO sirve

El framework usa un puntero con **byte identificador** (el cuarto byte es
`0x08` para ROMs de 16 MB y `0x09` para las de 32 MB). Es un invento para
poder **reescribir** una ROM: asi se distingue un puntero de un dato.

**El retail NO lo usa.** Medido: un puntero real del retail a
`0x00C08230` se guarda como `30 82 C0 08`... que no aparece en la ROM. El
retail guarda punteros **normales**, con la base dentro del valor.

O sea: para **leer** una ROM hay que buscar los valores en el rango
`0x08000000..0x08FFFFFF`. El byte identificador solo sirve para escribir.

Conviene anotarlo, porque es facil adaptsarlo sin querer y entonces el
descubrimiento de assets no encuentra nada.

### Las tablas de punteros

Una tabla de punteros es una secuencia de punteros **seguidos**. Se cuenta
cuantos tiene avanzando de 4 en 4 bytes mientras el valor siga siendo un
puntero.

Los assets de una tabla van **juntos** en la ROM: el final de uno es donde
empieza el siguiente. Asi que la tabla da el tamaño de cada asset:

```
off = punteros[i]
size = punteros[i + 1] - off
```

Es el metodo mas fiable de todos: no hay heuristicas.

Medido con el retail en ingles, comparando con el manifiesto del decomp:

| metodo | assets localizados | tamaño exacto |
|---|---|---|
| tablas de punteros | 24% | 66% |
| forma del contenido (paletas, tilemaps) | 93% | 63% |
| **los mapas** (tilemaps) | 91% | **66%** |

Los tilemaps de los mapas tienen el tamaño **exacto** por construccion (no
es una heuristica): salen del ancho y alto del mapa.

Las tablas de punteros no bastan solas: muchisimos assets (los sprites de
los Pokemon, las paletas sueltas) los referencia un **un solo** puntero, y
eso no forma tabla. Pero cuando hay tabla, el tamaño es exacto.

### Los mapas: la via que da los tamaños EXACTOS

Adivinar el tamaño de un tilemap por su contenido (parecen pares de bytes)
falla a menudo: puede que despues haya mas bytes que tambien encajen.

La via buena es la **estructura del juego**: los **map headers** apuntan a
los datos de cada mapa, y esos datos dicen el **ancho** y el **alto** en
tiles. Asi que el tilemap son `ancho * alto` entradas de 2 bytes: **exacto**.

#### El formato

**Map header** (uno por mapa, en una tabla de punteros):

```
  u32 puntero a los datos del mapa
  u32 puntero a los sprites
  u32 puntero a los scripts
  u32 puntero a las conexiones
  u16 cancion
  u16 indice del mapa
  u8  nombre
  u8  destello, u8 clima, u8 tipo
  ...
```

**Datos del mapa**:

```
  u32 ancho (en tiles)
  u32 alto (en tiles)
  u32 puntero al borde
  u32 puntero al tilemap
  u32 puntero al tileset global
  u32 puntero al tileset local
  ...
```

**Cabecera de tileset** (la que da los graficos y las paletas):

```
  u8  comprimido
  u8  primario
  u8  , u8
  u32 puntero a los tiles
  u32 puntero a las paletas
  u32 puntero a los bloques
  u32 puntero al comportamiento
  u32 puntero a la animacion
```

#### Como se localizan los map headers

Por **estructura**, sin ningun offset fijo:

1. Se recorren los punteros de la ROM.
2. Uno es un map header si sus 4 primeros campos son punteros validos, su
   cancion e indice son razonables, y su puntero a los datos da un mapa con
   ancho y alto **sensatos** (1..256).

Medido en el Emerald retail: **465 map headers** (la tabla tiene 552
entradas) y **374 tilemaps** con el tamaño exacto.

Lo bueno de esto: los **datos de los mapas son los mismos en todos los
idiomas** (solo cambian las direcciones). Asi que un perfil generado de una
ROM sirve para las demas.

#### El tamano de los tiles: se deduce por el FORMATO

De la cabecera del tileset se sabe **donde** estan los tiles y las paletas,
pero no **cuanto miden**. Se deduce del formato, sin adivinar:

- Un tile 4bpp son **32 bytes** (16 pixeles, 4 bits por pixel).
- Un **bloque** son **16 tiles**: o sea **512 bytes**.
- El puntero a los tiles de la cabecera es en realidad la **tabla de
  bloques**: un array de punteros. Se cuenta hasta que uno deja de ser un
  puntero, y ese es el numero de bloques.

Asi el tamaño de los tiles es **exacto**: `bloques * 512`.

Y el layout real (el del decomp, `struct Tileset`):

```
  u8  isCompressed
  u8  isSecondary
  u8  , u8
  u32 puntero a los tiles (la tabla de bloques)
  u32 puntero a las paletas
  u32 puntero a los metatiles
  u32 puntero a los atributos de metatile
  u32 callback
```

Y el de `struct MapLayout`:

```
  s32 width
  s32 height
  u16 *border
  u16 *map
  Tileset *primaryTileset
  Tileset *secondaryTileset
```

#### El mismo truco que usa el framework para el lado de las imagenes

En `BloqueImagen.GetLadoBmp` el lado de la imagen se deduce de los bytes
descomprimidos: `sqrt(longitud / 32) * 8`. O sea, **el final se deduce del
formato del dato**, no de donde acaba el siguiente.

Es la misma idea: el tamano de un recurso no se busca, se **deduce** de las
reglas de su formato.

### La forma del contenido

Lo que si funciona para lo que no esta en tablas:

- **Paleta**: 32 bytes (16 colores de 16 bits) con los bits de alfa iguales
  en todos los colores. Y ademas con **varios colores distintos** (si no,
  seria un bloque de ceros, que aparece por todas partes).
- **Tilemap**: pares de bytes con el indice de tile en 10 bits.
- **Grafico**: multiplos de 32 bytes.

### El rendimiento

Con 34000 assets, hay que tener cuidado con dos cosas:

1. **No descomprimir en bucle.** Un asset comprimido se descomprime entero.
   Con un cache, se descomprime una vez por bloque.
2. **No recorrer la ROM entera por asset.** El indice de bloques (hash de los
   primeros bytes -> offsets) se construye **una vez** y se consulta.

Medido: de 6 minutos a 6 segundos con las dos optimizaciones.

---

## 7. El audio: el bytecode MPlayDef

El audio **no cambia con el idioma**: las mismas canciones, los mismos
efectos. Por eso se localiza por **estructura**, no por hash.

### La tabla de canciones

Es un array de entradas de **8 bytes**:

```text
  u32 puntero a la cancion
  u16 reproductor (0 = BGM, 1..3 = efectos)
  u16 id
```

En Emerald: 609 entradas. La tabla **no tiene por que estar alineada a 8
bytes**: en la version inglesa esta en `0x6B49F8` y en la **`0x6C5BE4`** en la
aleman. Si se busca avanzando de 8 en 8 bytes, la tabla no aparece: hay que
avanzar de 4 en 4.

Ademas hay entradas que apuntan a canciones **vacias** (`NumTrks = 0`): no
aportan contenido pero no deben romper el grupo.

### La cabecera de la cancion

```text
  u8  NumTrks    numero de pistas
  u8  NumBlks    numero de bloques de patron
  u8  Priority
  u8  Reverb
  u32 grupo de voces
  u32[NumTrks] punteros a las pistas
```

### El bytecode de una pista

| Byte | Que es | Bytes que consume |
|---|---|---|
| `0x00..0x7F` | tono o velocidad | 1 |
| `0x80..0xB0` | espera (`W00`..`W96`) | 1 |
| `0xB1` | `FINE`: **termina la pista** | 1 |
| `0xB2..0xCE` | comando con un parametro (`GOTO`, `PATT`, `PRIO`, `TEMPO`, `KEYSH`...) | 2 |
| `0xCF..0xFF` | comando de nota: tono + velocidad | 3 |

### Las tres trampas

1. **El `0x00` no termina la pista.** Es un comando valido (el `KEYSH 0` con
   el que empiezan muchas pistas). Lo que termina la pista es el comando
   **`FINE`** (0xB1).
2. **El final de la pista no siempre es el `FINE`.** Hay pistas que acaban
   con un `GOTO` que salta a otro sitio. El final "de verdad" lo marca el
   **comienzo de la siguiente pista**: las pistas van seguidas en la zona de
   datos.
3. **La tabla no esta alineada a 8 bytes** (ver arriba).

### Lo que se midio

| juego | canciones | pistas |
|---|---|---|
| Emerald | 609 | 2082 |
| FireRed | 346 | 1061 |
| LeafGreen | 346 | 1061 |

El mismo numero en todos los idiomas (el audio es el mismo), lo que confirma
que la localizacion por estructura es la correcta.

---

## 8. Los tamaños de los símbolos

Cuando los tamaños vienen de una tabla de símbolos (`.map` de GNU ld, o el
`.sym` de un decomp), el tamaño dado es **la distancia hasta el siguiente
símbolo**: incluye el **relleno de alineación**.

Ese relleno hay que quitarlo, porque:

- no es contenido,
- hace que el hash no coincida con el del asset real.

El tamaño real se deduce del tipo de recurso:

| Sufijo | Alineación | Por qué |
|---|---|---|
| `_Gfx`, `_Tiles`, `_Tile`, `_Bitmap`, `_Img` | 32 | un tile 4bpp son 32 bytes |
| `_Pal`, `_Palette` | 32 | 16 colores de 16 bits |
| `_Tilemap`, `_Map` | 2 | cada entrada son 2 bytes |
| otros | 4 | alineación general |

**Cuidado con los assets comprimidos**: ahí el tamaño del símbolo **es** el
tamaño comprimido (no hay relleno), y el tamaño real del contenido lo dice
la cabecera del bloque. Recortar el tamaño comprimido rompe la
descompresión.

---

## 9. Fuentes de símbolos disponibles

Para no depender de un decomp concreto, hay dos fuentes equivalentes:

### a) El `.map` de un build (GNU ld)

```
.rodata        0x082e8510   0x923050
 .rodata      0x082e8704   0x98b28 src/anim_mon_front_pics.o
                0x082e8704                gMonFrontPic_CircledQuestionMark
                0x082e8a3c                gMonFrontPic_Bulbasaur
```

El tamaño de un símbolo es la distancia hasta el siguiente, dentro de la
misma sección.

Cuidado: el `.map` mezcla **direcciones de RAM** (`0x02xxxxxx`, `0x03xxxxxx`)
con las de ROM (`0x08xxxxxx`). Solo sirven las de ROM, y solo las que no
están en `.text` (eso es código).

### b) Las tablas de símbolos de un recompilador

`FireRedLeafGreenRecomp` trae en `variants/<juego>/symbols/`:

| Fichero | Contenido |
|---|---|
| `all_symbols.tsv` | `addr  size  region  kind  mode  name` (50810 líneas) |
| `imported_data_symbols.tsv` | `addr  region  size  name` |
| `imported_symbols.tsv` | funciones |

La ventaja: apuntan al **ROM retail**, no a un build recompilado. Los
assets están **exactamente** donde los dice la tabla (506 de 506 verificados
en FireRed).

---

## 10. El perfil: qué es y por qué es distribuible

El perfil de un juego es la **plantilla** que mantiene los identificadores
estables entre idiomas:

```
Perfil
├── game, game_code, language, language_id
├── strings[]      hash de cada cadena (FNV-1a de 64 bits)
├── references[]   posición del puntero -> índice de la cadena
├── tables[]       índice de tabla -> índices de sus cadenas
└── assets[]       nombre, hash del contenido, tamaño, offset
```

**No contiene contenido**: solo hashes, índices y posiciones. Por eso se puede distribuir sin problema de derechos: es la receta, no el contenido.

De ahí sale la tabla global `strings/all`: todos los textos del perfil con el
**mismo índice** en cualquier idioma, para que el motor pueda usar también
los textos que el juego no tiene en tablas (a los que el código apunta con
un puntero suelto).

---

## 11. Pendiente

- [ ] Los 15 assets que faltan en japonés (FireRed/LeafGreen) son
      `sPokeball_Gfx`, `sLinkMon_Pal`, `sGbaScreen_Gfx` y otros parecidos:
      hay que ver por qué no se localizan.
- [ ] El reparto de los assets en las ROMs japonesas es distinto: el bloque de
      datos está en otra zona y con otra alineación.
- [ ] Los efectos de sonido (`se_*`) se localizan, pero las pistas muy
      cortas se confunden a veces con las de una cancion.
- [ ] Falta cobertura completa en las tablas de 1-2 entradas (sub-tablas).
- [ ] Automatizar la generación del perfil a partir de las ROMs del usuario,
      sin necesitar los decomps.
- [ ] Los **patrones** (`PATT`/`PEND`): son bloques de musica reutilizables
      que hay que resolver como referencias, no como datos.
- [ ] Afinar los falsos positivos del descubrimiento de assets: el tamano de
      un tilemap puede cortar el asset por la mitad.
