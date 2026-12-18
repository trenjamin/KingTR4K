# Changelog

All notable changes to KingTR4K are recorded here. KingTR4K is the crew's GTA 6 PC port — **made by Trenjamin Button, ROIDADDICT & 4k**.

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
