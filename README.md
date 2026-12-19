# KingTR4K

**GTA 6 Port to PC made by: Trenjamin Button, ROIDADDICT & 4k**

**[💬 Join KingTR4K on Discord](https://discord.gg/2jmYm4kyJ5)** · **[github.com/trenjamin](https://github.com/trenjamin)** · **[github.com/roidaddict](https://github.com/roidaddict)**

KingTR4K is a high-performance standalone Windows x64 compatibility layer and desktop launcher for the Xbox Series title. It runs the game from a copy you supply and focuses on pushing rendered frame rates, VRAM stability, and effortless PC setup.

Current port release: **v0.0.2** - port core updated to the latest work, including the redesigned performance and settings overlays.

**This repository and its release packages contain no original game files, game code, game assets, saves, caches, or proprietary SDK binaries.** Supply your own copy of the Xbox Series title. The project is independent of the game's developer and publisher. The layer uses replacement HLSL written by hand or adapted from the layer's own shader translation output. See [`shaders/replace/README.md`](shaders/replace/README.md) in the source tree.

## Community & support

- Chat, help and news: [KingTR4K on Discord](https://discord.gg/2jmYm4kyJ5)
- Made by: **Trenjamin Button**, **ROIDADDICT** & **4k**
- Code and releases: [github.com/trenjamin](https://github.com/trenjamin)

## Requirements

- **Minimum GPU** is **NVIDIA RTX** or **AMD Radeon RX 6000+ (RDNA 2+)**, with **8 GB or more of VRAM** on either family. NVIDIA RTX is the tested Windows configuration. GPUs without mesh shaders may show missing objects.
- ⚠️ AMD Radeon support is experimental (RDNA 2 or newer). Even high-end GPUs may crash, show missing textures or fail to start. Start with FSR and frame generation off.
- Selected Radeon RX 7000 cards enable the car glass shader by default. RX 6000, RX 9000 and unrecognized Radeon devices skip it because some drivers hang or crash during compilation. Car windows may appear dark or flicker when it is skipped. Set `LARP_AMD_GLASS_PREPASS=0` before starting the launcher to disable the shader on other Radeon cards.
- Windows 10 or 11 x64 and an x86-64-v3 CPU with AVX2, BMI2 and FMA. For experimental Linux support, see the [Linux guide](linux/README.md).
- A Direct3D 12 GPU and driver with enhanced barriers, Shader Model 6.6, Resource Binding Tier 3 for direct descriptor indexing, and support for 32-lane waves. Hardware ray tracing requires DXR. [Direct3D 12 descriptor indexing requirements](https://microsoft.github.io/DirectX-Specs/d3d/HLSL_SM_6_6_DynamicResources.html#device-capability).
- Microsoft Direct3D 12 Agility SDK beside the executable. The downloader also offers DLSS, FidelityFX, XeSS, Streamline, and SDL3 for the features you use.

## Quick start (from the KingTR4K launcher)

The KingTR4K launcher can download this repository, build the runner for your PC and launch the game — no manual compile step.

1. Install **KingTR4K-Setup.exe** (per-user install to `%LOCALAPPDATA%\KingTR4K`) or extract the portable package to a writable folder outside your game directory.
2. Open the launcher and go to **Launch Game** - **KingTR4K** is the only runner listed.
3. Click **Update Source**. The launcher clones this repository (`https://github.com/trenjamin/KingTR4K`) with Git.
4. Click **Build**. The launcher installs the required tools when missing (Git, Visual Studio Build Tools with the C++ x64 workload and Windows SDK, Rust via rustup), then runs:
   - `set "RUSTFLAGS=-C target-cpu=x86-64-v3"`
   - `cargo build --release --locked -p larp`
   and copies the verified shader pack beside `target\release\kingtr4k.exe`.
5. Pick your game folder, install any runtime files you want from the **Runtime** page (DLSS, FSR, XeSS, Streamline, MFG-Unlocker, SDL3), set your graphics options and press **Launch Game**.

If the built executable is missing after a build, check the Console for the failed step. A CPU without AVX2/BMI2/FMA (x86-64-v3) cannot run the KingTR4K build.

### Portable notes

- To keep launcher settings beside the executable, create an empty file named `kingtr4k-portable.txt` next to the launcher executable before first launch.
- New installations follow the Windows display language. Choose **Settings → Game & Paths → Launcher Language** to switch.
- If a PlayStation controller does not respond, install **SDL3** under **Runtimes** and choose **SDL** under **Settings → Controls → DualSense Controller → PlayStation input**. Restart the game.
- If the mouse pointer stays visible while you use a controller, try setting `LARP_HIDE_PAD_CURSOR=1`.

## Build from source (command line)

Install Rust via rustup, Visual Studio Build Tools with the C++ x64 workload and Windows SDK, and an x64 DirectX Shader Compiler (`DXC`). This checkout pins its Rust toolchain in `rust-toolchain.toml`.

```powershell
git clone https://github.com/trenjamin/KingTR4K.git
cd KingTR4K
$env:RUSTFLAGS = '-C target-cpu=x86-64-v3'
cargo build --release --locked -p larp
```

The build writes `target\release\kingtr4k.exe` and the compiled shader pack under `target\shader-replace`. Keep `shader-replace` beside `kingtr4k.exe` when moving a build, or point `LARP_SHADER_REPLACE` at an existing compiled shader folder.

Run `cargo build -j 1` to compile replacement shaders serially (up to four DXC workers otherwise).

## Repository layout

| Path | Purpose |
| --- | --- |
| `apps/larp` | Main runner executable (`kingtr4k.exe`) |
| `crates/` | Runtime crates: core, PE loader, HLE, GPU/D3D12, shader translation, pipeline, formats, overlays, ultrawide, audio codecs |
| `shaders/replace/` | Replacement HLSL shaders and shader pack manifest sources |
| `third-party/` | Bundled upstream sources (libdeflate, opus) with their licenses |
| `scripts/get-runtimes.ps1` | Verified runtime downloader (D3D12 Agility SDK, DLSS, FSR, XeSS, Streamline, MFG-Unlocker, SDL3) |
| `launcher/` | Tauri desktop launcher source (Windows/Linux) |
| `linux/` | Experimental native Linux launcher/runtime notes |
| `docs/` | Replay, frame-warp and development documentation |

## Runtime downloader (CLI)

Open PowerShell in the repository folder. Example downloading the Direct3D runtime, DLSS, Streamline, MFG-Unlocker, FidelityFX and SDL3. Use `-Components D3D12` for the Direct3D runtime alone. The downloader verifies pinned SHA-256 digests and saves upstream license terms beside them.

```powershell
.\scripts\get-runtimes.ps1 -Components D3D12,DLSS,Streamline,MFG,FSR,SDL3
$env:LARP_DLSS_PATH = Join-Path $PWD.Path 'dlss'
$env:LARP_STREAMLINE_DIR = Join-Path $PWD.Path 'streamline'
$env:LARP_MFG_UNLOCKER = Join-Path $PWD.Path 'mfg\MFGUnlocker.dll'
$env:LARP_FSR_PATH = Join-Path $PWD.Path 'fsr'
$env:LARP_RESOLUTION = '1920x1080'
$env:LARP_FRAME_RATE = '60'
.\target\release\kingtr4k.exe run 'F:\Games\Xbox Series Title\game_scarlett_master.exe' --execute --console series-s
```

Run `.\target\release\kingtr4k.exe config` to see the active data and cache paths. On Windows they default to `%LOCALAPPDATA%\larp\data` and `%LOCALAPPDATA%\larp\cache`. If a `data` or `cache` folder already exists beside the executable, that folder is used instead. Set `LARP_DATA_DIR` and `LARP_CACHE_DIR` to use other locations.

## Features

- **D3D12 on Windows** with enhanced barriers, SM 6.6, descriptor indexing and optional DXR hardware ray tracing.
- **Shader translation and replacement pack:** translated HLSL plus hand-written replacement shaders compiled at build time by DXC; the verified shader pack is staged beside `kingtr4k.exe`.
- **Upscalers and frame generation:** DLSS (including DLSS 5 openNR with native 2x Frame Generation on RTX 40), FSR, XeSS, FSR frame generation, native DLSS Frame Generation on RTX 50 / RTX 40 without MFG-Unlocker, and the INT8 path on RTX 20/30.
- **NVIDIA Image Scaling (NIS)** sharpening in linear HDR, alongside RCAS and CAS.
- **HDR:** HDR10 output with launcher sliders for peak brightness, black level, overall brightness and HUD brightness (`LARP_HDR_PAPER_WHITE`).
- **First-person FOV** (70°–120° on supported game builds) saved in settings.
- **Native PC keyboard & mouse controls:** raw mouse aiming, context-aware driving/boat/aircraft bindings, partial trigger pressure keys, PC key-cap prompts and the in-game settings overlay.
- **Redesigned F9 performance overlay:** compact translucent readout with displayed and real FPS, Frame Generation provider and multiplier, and a smoothed 12-second frame-time graph; Full mode keeps the detailed readout.
- **Redesigned F10 in-game settings overlay:** mouse-friendly, translucent (40%–100% opacity), movable to any corner, resizable (75%–115%), with Graphics, Display, Controls, Key bindings and Advanced pages, live Frame Generation status and one-key **F11** warning dismissal.
- **VRAM estimates:** calibrated VRAM range, per-setting VRAM info in the launcher, and a **Last run** badge comparing measured peak usage with the available budget.
- **Ultrawide** (21:9, 32:9 and custom shapes with HUD layout fixes, native Auto resolution on ultrawide monitors), off by default.
- **Post-processing & screen-effect toggles:** motion blur, depth of field, vignette, aim & speed vignette, dark screen edges, heat haze.
- **Mods:** `.dll` and `.asi` mods in the `mods` folder beside the executable, managed from the launcher.
- **Photo Mode PNG export**, **offline shader prewarming** (`prepare-shaders`), **long-frame hitch diagnostics** (`LARP_HITCH_MS`) and the `F9` performance overlay.
- **Launcher:** source download, build, runtime downloads, mod management, profile import/export and a **PC Setup** checklist (pagefile, GPU scheduling, shader cache, overlays, VRAM).

Environment variable and troubleshooting references are kept in the source tree (`docs/`, `apps/larp`, `launcher/`).

## Credits and license

**KingTR4K — GTA 6 Port to PC — is made by Trenjamin Button, ROIDADDICT & 4k.** The crew built and maintains this port, its launcher, and its release packages.

KingTR4K is licensed under **GPL-3.0-or-later**. Third-party source retains its upstream notices; see [`LICENSE`](LICENSE) and the license files under `third-party/`, `launcher/`, `crates/` and `shaders/replace/`. Publish each binary release alongside equivalent access to the complete corresponding source for that exact build at no additional charge, including its build scripts, shader sources, and launcher sources.

### Upstream credit and notices

KingTR4K builds on open-source work from the Xbox Series compatibility-layer community and the open `larp` lineage (GPL-3.0-or-later). The projects below are credited as **upstream sources we adapted code, research and ideas from** — they are not the authors of KingTR4K. Notices retained in the source files identify the original authors, including:

- **VIctory** by Marvisak and contributors — original Xbox Series compatibility layer concepts.
- **XCL** by ivall and contributors — title behavior reference.
- **larp / CNF** contributors — direct source base and compatibility fixes.
- **VI-Ultrawide** by outcome — ultrawide support (`crates/larp-ultrawide`).
- **Universal MFG-Unlocker** by dashdogy — frame generation unlocking downloaded on demand with SHA-256 verification.
- **OceanDrive** by SpaYco and contributors — PSO compilation and shader-heap ideas (GPL-3.0).
- **Darner** by TrustNo1 and contributors — mouse/keyboard bindings and screen-effect hooks.
- **DropItLikeItsHot**, **MiniXS**, **Boxon**, **larpcity/larp**, **Community Enhanced larp**, **GIMZZY**, **Tequila** (recompdev) and other community forks — ported correctness, stability, performance and shader-cache work.

Additional contributor notices and PR attributions are preserved in source comments and file headers throughout the tree. Third-party licenses: `third-party/libdeflate-1.27/COPYING`, `third-party/opus-1.5.2/COPYING`, and notices shipped by the runtime downloader. 
