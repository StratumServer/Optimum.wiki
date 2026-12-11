# FAQ

## Is this a mod?

No. Optimum is a client-side performance patch and launcher that applies engine-level optimizations via Mono.Cecil before the game starts. You do not drop a `.dll` into your `Mods/` folder. Your regular mods load on top of the patched engine.

## Do I need to install anything on the server?

No. Optimum is client-only and connects to any server running Vintage Story 1.22.7.

## Do I need to build from source?

No. Download the prebuilt platform installer from the [v0.4.8 release](https://github.com/StratumServer/Optimum/releases/tag/v0.4.8), or install Optimum through RiftLauncher's overlay assets. Because Vintage Story is proprietary, Optimum never bundles game binaries or assets: the installer downloads the official Vintage Story 1.22.7 archive from `vintagestory.at`, verifies its SHA-256 checksum against `forks.json`, builds Optimum locally, and installs it into a separate folder. See [[Installation]].

## Will I get banned for using Optimum?

Optimum optimizes client rendering, memory usage, and local singleplayer simulation without altering multiplayer gameplay rules or the network protocol. A few optional settings (such as FSR render scale or Chisel LOD) trade distant detail for performance. Check your server's rules if a server restricts modified clients.

## Can I use my existing worlds and mods?

Yes. Optimum uses the standard Vintage Story data path (`%APPDATA%\VintagestoryData` on Windows, `~/.config/VintagestoryData` on Linux, `~/Library/Application Support/VintagestoryData` on macOS). Your worlds, servers, settings, and mods carry over with zero migration, and you can switch between Optimum and vanilla freely.

## How do I use a separate data folder?

Launch with `--dataPath "/path/to/data"`, or create a one-line `datapath.cfg` file inside the Optimum install folder containing the absolute path. On Windows, the installer accepts an install folder and data folder on different drives as long as both are subdirectories outside your Vintage Story install and the Optimum workspace.

## Does Optimum modify my existing Vintage Story files?

No. Optimum installs into its own self-contained folder and downloads the official 1.22.7 client directly from `vintagestory.at`. Inside the Optimum folder, patched assembly copies are written to `<DataPath>/.optimum/cache/`. Deleting the Optimum folder removes Optimum completely.

## How do I verify downloads?

Every GitHub release includes a **Checksums and scans** table with SHA-256 hashes for every asset and VirusTotal scan links for installers and overlays. Compare your download with `certutil -hashfile <file> SHA256` (Windows), `sha256sum <file>` (Linux), or `shasum -a 256 <file>` (macOS).

## How do in-place updates work?

If you installed Optimum as an in-place overlay (via RiftLauncher or `optimum patch`), the main menu displays an `Update to v<version>` button when a newer release ships. It verifies every file against SHA-256 digests from the GitHub Releases API, stages the update under `.optimum/pending/`, backs up replaced files to `.optimum/rollback/`, and rolls back automatically if anything fails. Standard installer builds update through the Optimum Installer (with Velopack self-updates on Windows and Linux).

## How do I profile lag or stutter and report performance issues?

Open **Settings -> Optimum -> Open Profiler** in-game, or type `.optimum profiler` in chat. You can toggle the live HUD (`.optimum profiler hud`), inspect per-stage GPU/CPU times and GC allocations, or record a Perfetto bundle written to `Logs/OptimumProfiler/`. For a bug report, close the profiler window first, stand where the FPS is worst, and type `.optimum profiler record 15`. Attach `report.md`, `summary.json`, and `trace.perfetto.json.gz` plus your `Logs` folder in a zip to your GitHub issue. The full steps are in [Profiler](Profiler#recording-a-capture-for-a-bug-report). If you have the `UserFeedback` mod installed, you can also use **Send Optimum Feedback** in the Optimum settings tab.

## What GUI Render Backend should I use?

Leave **GUI Render Backend** on **Skia GPU** (the default). Optimum probes your OpenGL context at startup and falls back per element or downgrades to **Skia CPU** or legacy **Cairo** automatically if a driver has trouble. If you ever suspect a UI rendering glitch with a specific GPU driver or mod, switch to **Skia CPU** or **Cairo** in **Settings -> Optimum**.

## Why does "Off-thread mipmaps" say "no effect with Optimum"?

In vanilla Vintage Story, the "Faster startup" / off-thread mipmaps option can leave texture atlases without mipmaps (blurry textures) or crash on Windows and with Komet because background worker threads have no OpenGL context. Since v0.4.6, Optimum always generates texture atlas mipmaps safely on the main OpenGL thread.

## Does Optimum work with Komet, OptiTime, and shader packs?

Yes. Optimum v0.4.8 connects to Komet via KAPI 1.0 and `vsmod-interop/1` to coordinate `JoinPacer`, `SharpUpscale`, `FarShadowReuse`, `MeshRecycle`, `DeepCulling`, and Komet Vulkan automatically. OptiTime 1.5.18+ is compatible alongside Optimum (older versions should be updated or removed). Shader packs including Coriaender Shaders, Ancestral Bliss Shaders, and SheyderMod 2.1.1 work with Optimum's automatic shader compatibility scanner. See [[Compatibility]] for details.

## Does Optimum work on ARM Linux or ARM Windows?

Vintage Story only provides native ARM clients on macOS (`osx-arm64`). Linux and Windows packages target x64 and run on ARM hardware through emulation (`box64` on Linux, x64 emulation on Windows-on-ARM).

## The macOS build shows a Gatekeeper warning (or Windows shows SmartScreen).

Optimum installers are not yet code-signed with an EV certificate or Apple Developer notarization, so SmartScreen and Gatekeeper warn on first open. On macOS, right-click `Optimum.app`, choose **Open**, and confirm once. You can verify the asset SHA-256 hash against the release table first.

## The first launch takes a few seconds. Is that normal?

Yes. On first launch (or after an Optimum or Vintage Story update), Optimum patches copies of `VintagestoryLib.dll`, `VintagestoryAPI.dll`, `VSEssentials.dll`, and `VSSurvivalMod.dll` into `.optimum/cache/` while showing a splash screen. Every launch after that validates the cache hashes and starts right away.

## What happens if Vintage Story updates or a startup error occurs?

The launcher invalidates its cache whenever a vanilla DLL hash changes. If a required patch, assembly check, or JIT preflight fails, Optimum restores built-in vanilla mods, logs `Launch aborted` and the exact reason to `Logs/optimum-launcher.log`, shows an error dialog on Windows, and exits before starting the game.

If you see `"Field not found"` or `"Method not found"` at startup, delete `<DataPath>/.optimum/cache/` and relaunch to force a clean re-patch. If the error persists, confirm your Optimum release matches your Vintage Story version (1.22.7 for v0.4.8) and attach `Logs/optimum-launcher.log` to an issue. You can always launch the original `Vintagestory.exe` directly to play vanilla.

## Can I contribute?

Yes. Original Optimum tooling is licensed under MIT, and patches and overlays follow the composite terms in [[Legal]]. See [[Building from Source]] and [CONTRIBUTING.md](https://github.com/StratumServer/Optimum/blob/main/CONTRIBUTING.md).
