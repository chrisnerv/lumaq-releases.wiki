# Licenses

The texts below are shipped with LumaQ: installer licence page, `licenses\` folder next to the program, and Settings › About › **Licences and notices** (every text unfolds in the panel). This page repeats the inventory of that section for version 0.6.10.

## LumaQ

<!-- TODO Christopher: à vérifier — licence de LumaQ lui-même (aucun fichier LICENSE dans le dépôt ; le code est dans un dépôt privé). Indiquer ici la licence ou « proprietary, free of charge ». -->

## Playback engine

| Component | Licence | Notes |
|---|---|---|
| **libmpv** (`libmpv-2.dll`), shinchiro build 20260903 (mpv-winbuild-cmake) | mpv: GNU GPL v2 or later (parts LGPL 2.1+) | The library also contains FFmpeg and other statically linked libraries |
| **FFmpeg** inside libmpv | GNU GPL v3 (built with `--enable-gpl --enable-version3`) | As built, the whole `libmpv-2.dll` is under GPL v3. Sources: the mpv and FFmpeg projects; exact build scripts at shinchiro/mpv-winbuild-cmake, release 20260903 |

Texts shipped: `THIRD-PARTY.txt` (the notice), `GPL-2.0.txt`, `GPL-3.0.txt`, `LGPL-2.1.txt`, `mpv-Copyright.txt`, `FFmpeg-LICENSE.md`.

## Downloaded on demand (not in the installer)

| Component | Licence | Notes |
|---|---|---|
| **FFmpeg** `ffmpeg.exe`, "essentials" build from gyan.dev | GNU GPL v3 | Downloaded at the first clip export (about 110 MB), fingerprint checked, kept in the data folder |
| **QuickJS-NG** `qjs.exe` | MIT | JavaScript engine needed by yt-dlp for YouTube (2 MB), downloaded at the first YouTube address, version and fingerprint pinned in LumaQ |

## Online playback

| Component | Licence | Notes |
|---|---|---|
| **yt-dlp** (Windows executable, PyInstaller build of the project) | GPL v3 or later for the executable (it includes GPL components); the project's own source code is under the Unlicense | Shipped with LumaQ, copied to the data folder, updatable from Settings › About |

## Upscaling and sharpness shaders

| Component | Licence | Notes |
|---|---|---|
| **Anime4K** v4.0.1 | MIT, © 2019 bloc97 | Preset A "Fast" files; mode "Anime" |
| **FSRCNNX** x2 8-0-4-1 | GNU GPL v3, author igv | Modes "Real" and "Auto" |
| **FidelityFX CAS** (Contrast Adaptive Sharpening) | MIT, © 2017-2019 Advanced Micro Devices, mpv port by agyild | The "Sharpness" slider; LumaQ ships an RGB variant of the shader |

## Interface

| Component | Licence | Notes |
|---|---|---|
| **audioMotion-analyzer** 4.5.4 | GNU AGPL v3 or later, © Henrique Avila Vianna | Music visualizer. The embedded copy is the unminified source; its hard-coded black background is replaced by LumaQ's background colour, the only change, noted at the top of the file |
| **Inter** Regular 3.012 | SIL Open Font License 1.1, © 2020 The Inter Project Authors | The only interface font, shipped unmodified |

## Rust libraries in the executable

`lumaq.exe` links 319 Rust libraries (crates) at exact versions, listed with their declared licence and repository in `CARGO-DEPENDENCIES.txt`; the full licence texts and notices of those versions are in `CARGO-LICENSES.txt`. Both are generated from the lock file at every build and shipped with LumaQ. 19 more libraries are used only to build the program and are not distributed. The framework is Tauri (MIT or Apache-2.0).

## Where the texts are

- Installer: licence page (the third-party notice), and `licenses\` in the installation folder.
- In LumaQ: Settings › About, line "Licences and notices", then one line per text.
- Source of the notice: `LICENSES/THIRD-PARTY.txt` of the project.
