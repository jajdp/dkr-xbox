# Diddy Kong Racing on Xbox — the UWP port

How to take [Golden Balloon](https://github.com/akratch/goldenballoon), the native source port of
*Diddy Kong Racing* (N64, 1997), and run it **on an Xbox Series X or Series S in Developer Mode**, as a UWP
package you build and sign yourself.

*(Español: [README.es.md](README.es.md))* · **[Something fails?](#something-fails)**

No UWP build of this game existed, so the port was written from scratch: there is no second CMake
project and no duplicated tree.

And it is not a demo that reaches the title screen: **the game has been finished on the console** —
Adventure mode, the mirrored second run through it, and Tracks. That is every mode the game has, all
of it played to the end with a controller, so it is playable from start to finish.

## Which console this was tested on

**An Xbox Series X and an Xbox Series S**, both in Developer Mode.

- **Series X** — where it was built, measured and played to the end. Any figure here that does not name
  a console comes from this one.
- **Series S** — played with a controller in December 2026, and **it runs well**: the same package, with
  nothing changed for this console. The FPS counter reads **60** on it too, once the two lines of the
  next section are in place.

## 60 FPS: two lines in a text file

**As installed, the game shows 30 frames per second. It can show 60.** Thirty is the N64 game's own
cadence, and the physics and the race clock depend on it, so that is left alone. What goes up is how
many frames are *presented*: Golden Balloon, the project this port is built on, reconstructs the ones in
between. It moves like 60 and plays exactly the same.

Open the game once and close it. Then, through the console's Device Portal, put a file called
`diagnostico.txt` in the game's `LocalState\mdkr64\mdkr64\` folder, with these two lines:

```text
MDKR_PRESENT_RATE=60
MDKR_PRESENT_SMOOTHING=interpolate
```

Open the game again and the FPS counter reads 60 (**R3** shows and hides it). It does on the Series X
and on the Series S.

⚠ **The file belongs to the console, not to the package.** On a second Xbox the game is back at 30 until
you put the file there too. Updating the game keeps the file; uninstalling it deletes it.

Step by step, and why it has to be the number and not the word `display`:
[`docs/INSTALL.md`](docs/INSTALL.md) §8.

## What this repository is

**A recipe and the tools that apply it**, to your own checkout, on your own machine:

| | |
|---|---|
| `src/` | The WinRT entry point and the UWP compatibility layer — 533 lines, all first-party |
| `tools/` | Five patches, the builder, the packer and the verifier — [index](tools/README.md) |
| `package/` | The package manifest |
| `docs/` | How to build it, and why it is shaped this way |

## What this repository is **not**

It contains **no ROM, no game assets, no built executable, no `.msix` package and no artwork**.
It cannot produce a playable game on its own, and nothing you can download here is a game. You
need your own legally dumped ROM and a working build of Golden Balloon first. See
[`NOTICE.md`](NOTICE.md).

The nine package tiles are not here either: the ones on the real console were made from the
game's cover art. You supply your own — [`docs/ASSETS.md`](docs/ASSETS.md) lists the exact sizes,
and the packer stops with a clear message if any is missing.

## What makes it sustainable

**It translates the desktop build instead of maintaining a second one.** The object list comes
from `build.ninja` and each compile command from `compile_commands.json`; every one is translated
into the console's dialect and re-run. A file the upstream adds appears on its own — which
matters, because this port was written against `v1.7.0` and the release before it was four weeks
old.

## What you need first

| | |
|---|---|
| The game project | [akratch/goldenballoon](https://github.com/akratch/goldenballoon) `v1.7.0`, **building and running on your PC first** |
| Your own ROM | Revision **1.1** — in the usual sets, the one marked "(Rev A)". The 1.0 is rejected |
| Visual Studio | With the C++ desktop tools, plus the Windows 10/11 SDK. The version is not pinned and the UWP workload is not needed — [`docs/INSTALL.md`](docs/INSTALL.md) §1 |
| PowerShell | The one Windows already ships: **PowerShell 7 is not needed**. The commands carry `-ExecutionPolicy Bypass` because a stock Windows will not run a `.ps1` without it |
| llvm-mingw, Dawn for UWP, SDL2 built for WinRT | Where each comes from, and why that one: [`docs/DEPENDENCIES.md`](docs/DEPENDENCIES.md) |
| An Xbox in Developer Mode | And a certificate to sign with — a self-signed one is fine |

## How it goes

Three commands. [`docs/INSTALL.md`](docs/INSTALL.md) §0 covers the terminal at more length, and
the rest of that guide is the long version of these three lines.

> **Where to type this:** in **PowerShell** — press the **Windows** key, type `powershell` and
> press **Enter** — in an **ordinary** window: you do not need "run as administrator", from this
> repository's folder.

```powershell
# 1. patch your checkout (idempotent, all-or-nothing, nothing is deleted)
python tools\apply_uwp.py <path-to-goldenballoon>

# 2. build and link inside the UWP toolchain
powershell -ExecutionPolicy Bypass -File tools\build-uwp.ps1 -Raiz <tree> -Toolchain <llvm-mingw>\bin `
     -Dawn <uwp-dep>\x64 -Sdl2 <SDL2 sources> -Enlazar

# 3. package and sign (your own tiles, your own certificate, your own ROM)
python tools\package_uwp.py --version 0.1.1.0 --exe <tree>\build-uwp\mdkr64.exe ...
```

Step by step, including the desktop builds that step 2 reads from and the console side:
**[`docs/INSTALL.md`](docs/INSTALL.md)** ([en español](docs/INSTALL.es.md)).

## What it had to solve

None of these is a console bug. All five are MinGW-vs-MSVC differences the desktop tree never had
to face, and **four of the five transfer to any other N64 decompilation** taken down this road.
The detail, with what the dump said in each case, is in
**[`docs/HOW-IT-WORKS.md`](docs/HOW-IT-WORKS.md)**.

| | Symptom | Cause |
|---|---|---|
| 1 | Racers invisible, text fine | `macros.h` disarmed **every** `__attribute__` in the tree, because clang targeting MSVC does not define `__GNUC__`. The casualty was the only `__attribute__((constructor))`: trigonometry returned 0 and the RNG was never seeded |
| 2 | 4750 compile errors | `-mno-ms-bitfields` cannot be used with the MSVC ABI — and removing it blindly grows the `Gfx` union from 8 bytes to 16 and desynchronises the whole display list. Two structures needed fixing; the layout dump found which |
| 3 | ~1300 undefined symbols from zstd | Visual Studio's `emmintrin.h` only *declares* the SSE2 intrinsics. Clang's headers have to come first |
| 4 | Launches, dies instantly, nothing on screen | `setvbuf(…, _IOLBF, 0)`. MinGW swallows the zero; UCRT fast-fails inside an App Container. A latent desktop bug the strict CRT exposes |
| 5 | Link fails on `sprintf` | UCRT emits an inline copy in every unit, which collides with the decomp's own definition. The one that has no callers anywhere |

And two things the console does that a PC does not: **B closed the game** (the system reads it as
back-navigation and closes the app unless you mark the event handled), and there is no keyboard,
so the FPS counter is drawn by the game and toggled with **R3**.

## How it was judged good

Not with a screenshot. The same deterministic stretch is run on the PC and on the console and the
simulation hashes are compared: **900 of 900 match** — the console simulates exactly what the PC
does.

And the recipe is judged separately from the port: applied to a clean `v1.7.0` checkout, it
reproduces all sixteen files the port touches, and building it gives **256 of 256 objects with an
identical `.text` section** against the tree that runs on the console. The executables differ by 13
bytes out of 5,829,120 — the link timestamp and the debug GUID. See [`CHANGELOG.md`](CHANGELOG.md).

## Something fails?

**[Tell us here](https://github.com/jajdp/dkr-xbox/issues/new/choose)**, whether it is the game or a step of the guide. The form asks for
your version, where you play, how to repeat it and **one proof: the log, a picture or a video**. Without it we can only guess.

- **The log**: `registro.txt`. Get it **before opening the game again**, because it starts over. In the console's portal, with the game
  closed, it is in **File explorer** → **LocalAppData** → the folder that starts with the `Name` you gave your package → `LocalState` →
  `mdkr64` → `mdkr64`, and the icon under **Save** downloads it.
- **A picture or a video**: one from your phone is fine. The portal takes pictures too, in **Media capture** → **Capture Screenshot**.
- **Your save**, if you can, inside a `.zip`: the files in `LocalState\mdkr64\mdkr64\save`. It spares us playing up to that point.

If it works well for you, there is a form to say so too: it is what we know least about.

## Credits and license

**Almost none of what makes this work is ours.** This repository is a recipe that glues together other people's work; without any one of these pieces there would be no port at all.

| What it does | Who made it | License |
|---|---|---|
| **[goldenballoon](https://github.com/akratch/goldenballoon)** — the *Diddy Kong Racing* port | **akratch** | see the project |
| **[uwp-dep](https://github.com/worleydl/uwp-dep)** — Dawn, SDL3, nod and dxcompiler **built for UWP** — the single reason any of this runs on an Xbox | **Daniel Worley** (worleydl) | libuwp: zlib, © 2025 |
| **[SDL](https://github.com/libsdl-org/SDL)** — window, input and audio | **Sam Lantinga** and the SDL contributors | zlib |
| **[Dawn](https://dawn.googlesource.com/dawn)** — the WebGPU implementation | **The Dawn & Tint Authors** (Google) | BSD-3-Clause |

Special mention to **Daniel Worley**: the UWP builds in `uwp-dep` are what make an Xbox port of this possible. We did not build them, we used them.

**The packaging recipe, the tooling and this documentation** are by **Recompilaciones**.


Port and tooling by **Recompilaciones**. Released under the [MIT License](LICENSE), matching the
license of [Golden Balloon](https://github.com/akratch/goldenballoon), the project this is a
derivative of.

The patch scripts and the code they write carry their comments in Spanish, which is where they
were written; the documentation is in both languages.

*Diddy Kong Racing* is © Nintendo / Rare. This project is not affiliated with them, with
Microsoft, or with the authors of Golden Balloon or of the decompilation it derives from, and it
distributes nothing that belongs to them. Exactly what is and is not included here — including
the 57 lines of upstream code it quotes, and where each one comes from — is accounted for in
[`NOTICE.md`](NOTICE.md). Rights holders can write to **jajdpmail@gmail.com**.
