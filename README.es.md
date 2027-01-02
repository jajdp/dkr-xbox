# Diddy Kong Racing en Xbox — el port UWP

Cómo coger [Golden Balloon](https://github.com/akratch/goldenballoon), el port nativo de
*Diddy Kong Racing* (N64, 1997), y hacerlo correr **en una Xbox Series X o Series S en modo desarrollador**,
como un paquete UWP que construyes y firmas tú.

*(English: [README.md](README.md))* · **[¿Algo falla?](#algo-falla)**

No existía ningún port UWP de este juego, así que se escribió desde cero: no hay un segundo
proyecto de CMake ni un árbol duplicado.

Y no es una demostración que llega al título: **el juego se ha terminado en la consola** —el modo
aventura, la segunda vuelta en espejo y el modo de pistas—. Son todos los modos que tiene el juego,
jugados hasta el final con mando, así que es jugable de principio a fin.

## En qué consola se probó

**En una Xbox Series X y en una Xbox Series S**, las dos en modo desarrollador.

- **Series X** — donde se construyó, se midió y se jugó hasta el final. Toda cifra de aquí que no nombre
  una consola sale de esta.
- **Series S** — jugado con mando en diciembre de 2026, y **va bien**: es el mismo paquete, sin cambiar
  nada para esta consola. El contador de FPS también marca **60**, una vez puestas las dos líneas de la
  sección siguiente.

## 60 FPS: dos líneas en un archivo de texto

**Recién instalado, el juego muestra 30 imágenes por segundo. Puede mostrar 60.** Las 30 son la cadencia
del propio juego de N64, y de ella dependen las físicas y el reloj de carrera, así que eso no se toca. Lo
que sube es cuántas imágenes se *presentan*: Golden Balloon, el proyecto sobre el que está hecho este
port, reconstruye las intermedias. Se mueve como a 60 y se juega exactamente igual.

Abre el juego una vez y ciérralo. Después, con el Device Portal de la consola, pon en la carpeta
`LocalState\mdkr64\mdkr64\` del juego un archivo llamado `diagnostico.txt` con estas dos líneas:

```text
MDKR_PRESENT_RATE=60
MDKR_PRESENT_SMOOTHING=interpolate
```

Vuelve a abrir el juego y el contador de FPS marca 60 (**R3** lo muestra y lo oculta). Así es en la
Series X y en la Series S.

⚠ **El archivo es de la consola, no del paquete.** En una segunda Xbox el juego vuelve a 30 hasta que lo
pongas también allí. Actualizar el juego conserva el archivo; desinstalarlo lo borra.

Paso a paso, y por qué tiene que ser el número y no la palabra `display`:
[`docs/INSTALL.es.md`](docs/INSTALL.es.md) §8.

## Qué es este repositorio

**Una receta y las herramientas que la aplican** a tu propia copia, en tu propia máquina:

| | |
|---|---|
| `src/` | La entrada WinRT y la capa de compatibilidad de UWP: 533 líneas, todas propias |
| `tools/` | Cinco parches, el constructor, el empaquetador y el verificador — [índice](tools/README.md) |
| `package/` | El manifiesto del paquete |
| `docs/` | Cómo construirlo, y por qué es como es |

## Qué **no** es

Aquí no hay **ninguna ROM, ningún material artístico del juego, ningún ejecutable compilado,
ningún paquete `.msix`**. Esto no produce un juego jugable por sí solo, y nada de lo que se puede
descargar aquí es un juego. Hacen falta tu propio volcado legítimo de la ROM y una copia de Golden
Balloon ya funcionando. Ver [`NOTICE.es.md`](NOTICE.es.md).

Los nueve mosaicos del paquete tampoco están: los del port real están hechos con la carátula del
juego. Pones los tuyos — [`docs/ASSETS.es.md`](docs/ASSETS.es.md) da las medidas exactas, y el
empaquetador se detiene con un mensaje claro si falta alguno.

## Qué lo hace sostenible

**Traduce la build de escritorio en vez de mantener otra.** La lista de objetos sale de
`build.ninja` y la orden de compilación de cada uno, de `compile_commands.json`; cada una se
traduce al dialecto de la consola y se vuelve a ejecutar. Un archivo que añada el proyecto base
entra solo — y eso importa, porque este port se escribió contra la `v1.7.0` y la versión anterior
tenía cuatro semanas.

## Qué hace falta tener antes

| | |
|---|---|
| El proyecto del juego | [akratch/goldenballoon](https://github.com/akratch/goldenballoon) `v1.7.0`, **compilando y corriendo en tu PC primero** |
| Tu propia ROM | Revisión **1.1**: en los sets habituales, la marcada «(Rev A)». La 1.0 se rechaza |
| Visual Studio | Con las herramientas de C++ de escritorio, más el SDK de Windows 10/11. La versión no está fijada y la carga de UWP no hace falta — [`docs/INSTALL.es.md`](docs/INSTALL.es.md) §1 |
| PowerShell | El que ya trae Windows: **no hace falta PowerShell 7**. Las órdenes llevan `-ExecutionPolicy Bypass` porque un Windows de fábrica no deja correr un `.ps1` sin eso |
| llvm-mingw, Dawn para UWP, SDL2 compilado para WinRT | De dónde sale cada uno, y por qué ese: [`docs/DEPENDENCIES.es.md`](docs/DEPENDENCIES.es.md) |
| Una Xbox en modo desarrollador | Y un certificado para firmar; uno autofirmado vale |

## Cómo va

Tres órdenes. El §0 de [`docs/INSTALL.es.md`](docs/INSTALL.es.md) explica la terminal con más
calma, y el resto de esa guía es la versión larga de estas tres líneas.

> **Dónde se escribe:** en **PowerShell** —pulsa la tecla **Windows**, escribe `powershell` y
> pulsa **Enter**—, en una ventana **normal**: no hace falta «ejecutar como administrador»,
> desde la carpeta de este repositorio.

```powershell
# 1. parchea tu copia (idempotente, todo o nada, no borra nada)
python tools\apply_uwp.py <ruta de goldenballoon>

# 2. compila y enlaza dentro de la cadena de UWP
powershell -ExecutionPolicy Bypass -File tools\build-uwp.ps1 -Raiz <árbol> -Toolchain <llvm-mingw>\bin `
     -Dawn <uwp-dep>\x64 -Sdl2 <fuentes de SDL2> -Enlazar

# 3. empaqueta y firma (tus mosaicos, tu certificado, tu ROM)
python tools\package_uwp.py --version 0.1.1.0 --exe <árbol>\build-uwp\mdkr64.exe ...
```

Paso a paso, con las builds de escritorio de las que lee el paso 2 y la parte de la consola:
**[`docs/INSTALL.es.md`](docs/INSTALL.es.md)** ([in English](docs/INSTALL.md)).

## Qué hubo que resolver

Ninguno de estos es un fallo de la consola. Los cinco son diferencias entre MinGW y MSVC que el
árbol de escritorio nunca tuvo que afrontar, y **cuatro de los cinco sirven para cualquier otra
decompilación de N64** que se lleve por esta vía. El detalle, con lo que dijo el volcado en cada
caso, está en **[`docs/HOW-IT-WORKS.es.md`](docs/HOW-IT-WORKS.es.md)**.

| | Síntoma | Causa |
|---|---|---|
| 1 | Los corredores invisibles, el texto bien | `macros.h` anulaba **todos** los `__attribute__` del árbol, porque clang apuntando a MSVC no define `__GNUC__`. La víctima fue el único `__attribute__((constructor))`: la trigonometría devolvía 0 y el RNG nunca se sembraba |
| 2 | 4750 errores de compilación | `-mno-ms-bitfields` es incompatible con el ABI de MSVC — y quitarlo a ciegas lleva la unión `Gfx` de 8 bytes a 16 y desincroniza el display list entero. Había que arreglar dos estructuras; el volcado de layouts dijo cuáles |
| 3 | ~1300 símbolos sin resolver desde zstd | El `emmintrin.h` de Visual Studio solo *declara* las intrínsecas SSE2. Las cabeceras de clang tienen que ir primero |
| 4 | Arranca, muere al instante, nada en pantalla | `setvbuf(…, _IOLBF, 0)`. MinGW se traga el cero; UCRT hace fast-fail dentro de un AppContainer. Un fallo latente del port de escritorio que solo el CRT estricto delata |
| 5 | El enlace falla por `sprintf` | UCRT emite una copia en línea en cada unidad, que choca con la definición propia del decomp. La que no tiene ni un llamador en todo el árbol |

Y dos cosas que hace una consola y no hace un PC: **B cerraba el juego** (el sistema lo lee como
navegación «atrás» y cierra la aplicación si no marcas el evento como atendido), y no hay teclado,
así que el contador de FPS lo dibuja el juego y se conmuta con **R3**.

## Cómo se dio por bueno

No con una captura. Se corre el mismo tramo determinista en el PC y en la consola y se comparan
los hashes de simulación: **900 de 900 coinciden** — la consola simula exactamente lo mismo que
el PC.

Y la receta se juzga aparte del port: aplicada a una copia limpia de la `v1.7.0`, reproduce los
dieciséis archivos que el port toca, y al compilarla da **256 de 256 objetos con la sección
`.text` idéntica** frente al árbol que corre en la consola. Los ejecutables difieren en 13 bytes
de 5.829.120 — la marca de tiempo del enlace y el GUID de depuración. Ver
[`CHANGELOG.md`](CHANGELOG.md).

## ¿Algo falla?

**[Avísanos aquí](https://github.com/jajdp/dkr-xbox/issues/new/choose)**, tanto si es el juego como si es un paso de la guía. El formulario
pide tu versión, dónde juegas, cómo se repite y **una prueba: el registro, una foto o un vídeo**. Sin ella solo podemos adivinar.

- **El registro**: `registro.txt`. Bájalo **antes de volver a abrir el juego**, porque empieza de nuevo. En el portal de la consola, con el
  juego cerrado, está en **File explorer** → **LocalAppData** → la carpeta que empieza por el `Name` que le pusiste a tu paquete →
  `LocalState` → `mdkr64` → `mdkr64`, y se baja con el icono de la columna **Save**.
- **Una foto o un vídeo**: con el móvil vale. El portal también hace fotos, en **Media capture** → **Capture Screenshot**.
- **Tu partida**, si puedes, dentro de un `.zip`: los archivos de `LocalState\mdkr64\mdkr64\save`. Nos ahorra jugar hasta ahí.

Si te va bien, también hay un formulario para decirlo: es lo que menos sabemos.

## Créditos y licencia

**Casi nada de lo que hace que esto funcione es nuestro.** Este repositorio es una receta que une el trabajo de otros; sin cualquiera de estas piezas no habría port.

| Qué hace | Quién lo hizo | Licencia |
|---|---|---|
| **[goldenballoon](https://github.com/akratch/goldenballoon)** — el port de *Diddy Kong Racing* | **akratch** | see the project |
| **[uwp-dep](https://github.com/worleydl/uwp-dep)** — Dawn, SDL3, nod y dxcompiler **compilados para UWP**: la única razón por la que algo de esto corre en una Xbox | **Daniel Worley** (worleydl) | libuwp: zlib, © 2025 |
| **[SDL](https://github.com/libsdl-org/SDL)** — ventana, mando y audio | **Sam Lantinga** and the SDL contributors | zlib |
| **[Dawn](https://dawn.googlesource.com/dawn)** — la implementación de WebGPU | **The Dawn & Tint Authors** (Google) | BSD-3-Clause |

Mención especial a **Daniel Worley**: las compilaciones UWP de `uwp-dep` son lo que hace posible este port a Xbox. No las hicimos nosotros, las usamos.

**La receta de empaquetado, las herramientas y esta documentación** son de **Recompilaciones**.


Port y herramientas de **Recompilaciones**. Se publica bajo la [licencia MIT](LICENSE), la misma
de [Golden Balloon](https://github.com/akratch/goldenballoon), el proyecto del que esto es un
derivado.

Los scripts de parcheo y el código que escriben llevan sus comentarios en castellano, que es
donde se escribieron; la documentación va en los dos idiomas.

*Diddy Kong Racing* es © Nintendo / Rare. Este proyecto no está afiliado a ellos, ni a Microsoft,
ni a los autores de Golden Balloon o de la decompilación de la que deriva, y no distribuye nada
que les pertenezca. Qué hay y qué no hay aquí exactamente —incluidas las 57 líneas de código del
proyecto base que cita, y de dónde sale cada una— está detallado en
[`NOTICE.es.md`](NOTICE.es.md). Los titulares de derechos pueden escribir a **jajdpmail@gmail.com**.
