# Optimum

Optimum is a client-side performance patch for Vintage Story. It builds a self-contained installation against the official Vintage Story 1.22.7 client, leaves your existing game files untouched, and caches patched assemblies for fast launches. Optimum v0.4.8 targets Vintage Story 1.22.7. See [[Compatibility]].

## Quick Start

1. Download a platform installer from the [v0.4.8 release](https://github.com/StratumServer/Optimum/releases/tag/v0.4.8) (or install through RiftLauncher using the platform overlay assets).
2. Run the installer. It downloads and verifies the official Vintage Story 1.22.7 client against pinned SHA-256 checksums, builds Optimum locally, and installs it into a separate folder.
3. Launch Optimum from the installed app or its shortcut.

On first launch, Optimum patches copies of four game assemblies while a splash screen shows progress. Later launches validate the cache and start right away until Optimum or Vintage Story changes.

## Pages

- [[Installation]]: installers, CLI, Linux/macOS/Windows setup, in-place updates, and uninstall
- [[Features]]: optimizations, GUI backend, worldgen, streaming, and fixes shipped in v0.4.8
- [[Settings]]: controls in the Optimum settings tab, chat commands, and `ModConfig/optimum.json` keys
- [[Profiler]]: opt-in in-game GPU/CPU/GC profiler, HUD overlay, and Perfetto trace exports
- [[Compatibility]]: server support, Komet KAPI 1.0, OptiTime 1.5.18+, shader packs, and mod notes
- [[FAQ]]: common questions and troubleshooting
- [[Building from Source]]: developer setup, patch workflow, tests, and Make targets
- [[Packaging]]: building local packages, RiftLauncher overlays, and GitHub release assets
- [[Legal]]: composite license (MIT and historical terms), vendor exception, and privacy policy

## Release Notes

- [[optimum-0.4.8-release-notes]]: v0.4.8 highlights and fixes (full 0.4.x history on [GitHub Releases](https://github.com/StratumServer/Optimum/releases))
- [[optimum-0.3.18-release-notes]]: v0.3.18, Komet adaptive-radius coordination and platform overlays
- [[optimum-0.3.13-release-notes]]: v0.3.13, shader compatibility and safe Windows paths
- [[optimum-0.3.12-release-notes]]: v0.3.12, from-source Windows install fix
- [[optimum-0.3.10-release-notes]]: v0.3.10, build fixes and version string
- [[optimum-0.3.6-release-notes]]: v0.3.6, community fixes, type forwards, and OIT rebuild
- [[optimum-0.3.3-release-notes]]: v0.3.3, crash recovery and validation
