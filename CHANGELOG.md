# Changelog

All notable changes to KingTR4K are recorded here. KingTR4K is the crew's GTA 6 PC port — **made by Trenjamin Button, ROIDADDICT & 4k**.

## 0.0.2 - Port core update with redesigned overlays

KingTR4K port core updated with the latest work - redesigned performance and settings overlays, upscaling and ray-tracing fixes - and stays rebranded as **KingTR4K**, made by Trenjamin Button, ROIDADDICT & 4k. The launcher and installer stay as they are; this release updates the port source and the `kingtr4k.exe` runtime.

### Overlays and controls
- Redesigned translucent **F9** performance overlay: displayed FPS as the hero readout with real FPS beside it when Frame Generation is active, Frame Generation provider and multiplier, and a smoothed 12-second frame-time graph; Full mode keeps the detailed panel.
- Redesigned mouse-friendly translucent **F10** in-game settings overlay with **Graphics**, **Display**, **Controls**, **Key bindings** and **Advanced** pages. Overlay opacity (40%-100%), position (all four corners) and size (75%-115%) are live under Display; warnings clear with **F11**.
- Live Frame Generation status in F10 (DLSS, FSR and XeSS), restart-required warnings, the working generator named when the selected one cannot run, and Auto showing the generator it actually uses.
- DualSense and DualShock 4 stick center value 128 mapped to zero; keyboard and mouse navigation fixes.

### Upscaling and frame generation
- DLSS 5 openNR restored with native 2x DLSS Frame Generation on RTX 40; stays paused with MFG-Unlocker at 3x/4x to avoid a known GPU hang.
- Native DLSS Frame Generation on RTX 50 and native 2x on RTX 40 without MFG-Unlocker; INT8 path on RTX 20/30 without loading the unlocker, and DLSS Frame Generation loaded with the game when selected so F10 can toggle it without a restart.
- NVIDIA Image Scaling (NIS) sharpening in linear HDR alongside RCAS and CAS.

### Ray tracing, lighting and shaders
- Ray-traced reflection, lighting split and mirror fixes on NVIDIA and AMD, including corrected 2-way/3-way/4-way split lighting and temporal filter weights.
- All DXR committed-triangle ray-query getters guarded behind `COMMITTED_TRIANGLE_HIT` (translator and 13 compute replacement shaders) to prevent AMD RDNA 4 out-of-bounds hangs and device losses.
- AMD plain-branch terrain fix across AMD shaders (black terrain and stretched geometry on RDNA).
- Remote streetlamp cube-array sampling, sun-shadow atlas sampling, underwater volumetric lighting, Format 26 accounting fixes and tiled-resource overlap synchronization.

### Runtime and memory
- Draw-record pool expanded to 40,000 records with thread-local overflow scratch to fix the pool-exhaustion crash.
- Batched unmapped placed texture eviction, staged resource retirement, and indirect dispatch splitting/clamping to D3D12's 65,535-group limit.
- Ray-tracing spill handling and acceleration-structure lifetime fixes; streamed texture view preparation on Wine/Proton; prefer game window for swap-chain creation.
- Retry failed zlib DirectStorage reads without the Windows file cache before falling back; idle sharpening texture release; junction/symlink-aware DXCache folder detection.
- Improved startup and frame-time robustness, shader cache reuse and the calibrated VRAM model with `vram-model.json` and `vram-observed.json` (**Last run** badge).

### Launcher source and packaging
- Upstream launcher source in `launcher/` updated and rebranded as KingTR4K (only the crew's runner is listed). The KingTR4K launcher app and installer stay unchanged.
- Upstream release tooling, scripts and docs updated; developer-only CI, agent and evaluation files are not carried in this repository.
## 0.0.1 — KingTR4K first version

The first public version of KingTR4K. The release attaches the built `kingtr4k.exe` runtime; the launcher and installer are separate tools and are not part of the release assets.

### Launch and build
- Rebranded runtime and desktop launcher as **KingTR4K** with crew credits (Trenjamin Button, ROIDADDICT & 4k), Discord community link and GitHub links.
- Launcher **Install / Update Source** clones this repository and **Build** compiles it on the user's PC with Visual Studio Build Tools and Rust (`cargo build --release --locked -p larp`, x86-64-v3 tuned).
- The build writes `target\release\kingtr4k.exe` and stages the verified replacement shader pack (`target\shader-replace`) beside it.
- Removed legacy alternative runner entries; the KingTR4K runner is the port's build-from-source runner, with optional NVIDIA runtime helpers and custom runner slots.
- Runtime downloader (`scripts/get-runtimes.ps1`) fetches D3D12 Agility SDK, DLSS, FidelityFX, XeSS, Streamline, MFG-Unlocker and SDL3 with pinned SHA-256 verification and upstream license terms.

### Runtime and graphics
- D3D12 on Windows x64 with enhanced barriers, Shader Model 6.6, resource binding tier 3 and optional DXR ray tracing.
- Shader translation pipeline with hand-written replacement HLSL shaders under `shaders/replace/`, compiled at build time by DXC.
- Upscaling and frame generation: DLSS, FSR (including FSR frame generation), XeSS, and native DLSS Frame Generation on RTX 20/30/40 via built-in MFG-Unlocker with Streamline.
- HDR10 output with launcher controls for peak brightness, black level, brightness and HUD brightness.
- First-person FOV (70°–120° on supported builds).
- Ultrawide support (21:9, 32:9 and custom resolutions) with scaled HUD and menu layout.
- Post-processing and screen-effect toggles: motion blur, depth of field, vignette, aim & speed vignette, dark screen edges and heat haze.
- Native PC keyboard and mouse controls: 1:1 raw mouse look, context-aware vehicle/boat/aircraft bindings, partial trigger pressure keys, PC key-cap prompts and a live in-game `F10 → Controls` editor.
- Mods folder support for `.dll` and `.asi` mods managed from the launcher.
- Photo Mode SDR PNG export, offline shader prewarming (`prepare-shaders`), hitch/frame-time logging (`LARP_HITCH_MS`) and the `F9` performance overlay.

### Launcher
- Source download, build and launch flow for the KingTR4K runner, with console output for every step.
- Runtime downloads, mod management, PC Setup checklist, profile import/export, and per-runner environment variables (DLSS, Streamline, FSR, XeSS, MFG-Unlocker paths).

### Licensing
- KingTR4K is released under **GPL-3.0-or-later**. Upstream notices remain in source headers, `LICENSE`, `third-party/` and the launcher sources. See the README for upstream lineage.
