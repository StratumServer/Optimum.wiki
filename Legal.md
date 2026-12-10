# Legal

## Game Ownership

Vintage Story is developed and published by Anego Studios. All game assets, textures, sounds, models, and official client binaries belong to Anego Studios. Optimum does not distribute, bundle, or claim ownership of those files.

## What Optimum Distributes

Optimum releases include:

- **Optimum source code** (tools, launcher, patcher, installer, build scripts, and source diffs).
- **Platform installers** for Windows, Linux, and macOS. These download and verify the official Vintage Story client from `vintagestory.at` on the user's machine and build a local Optimum installation.
- **Linux x64 and Windows x64 patch overlays** with SHA-256 manifests for RiftLauncher and in-place updates. These contain only Optimum files, never a complete Vintage Story client or game assets.
- **Optimum donor assemblies**, which hold Optimum's optimized method bodies and are read by Mono.Cecil to patch copies of the user's local game assemblies at runtime. They are not runnable game binaries on their own.

Optimum releases do **not** distribute:

- Game assets (textures, models, sounds, JSON definitions)
- Complete runnable Vintage Story binaries
- Account credentials, offline bypasses, or authentication workarounds

## How It Works Legally

1. The user owns a legitimate Vintage Story license.
2. The installer or build script downloads the official Vintage Story archive from `vintagestory.at`, verifies its size and SHA-256 against `forks.json`, and builds Optimum locally.
3. On launch, Optimum's Cecil patcher reads the user's local game assemblies and transplants Optimum's optimized method bodies from `.optimum/donors/` into patched copies inside `<DataPath>/.optimum/cache/`.
4. Cached patched assemblies stay strictly local on the user's machine and are never uploaded or redistributed.
5. The original Vintage Story installation on disk is never modified.

## Composite License

Optimum is a composite work. See [LICENSE](https://github.com/StratumServer/Optimum/blob/main/LICENSE), [LICENSE-SCOPE.md](https://github.com/StratumServer/Optimum/blob/main/LICENSE-SCOPE.md), and [NOTICE](https://github.com/StratumServer/Optimum/blob/main/NOTICE) in the repository for the exact path-level split:

- **MIT License (`LICENSE-MIT`):** applies to original Optimum tooling and project files, including `Optimum.Launcher/`, `Optimum.Patcher/`, `Optimum.Installer/`, `Optimum.Cli/`, `Optimum.Bootstrap.Core/`, `optimum-api-contracts/`, `optimum-game-content/`, all test projects (`Optimum.*.Tests/`), `scripts/`, `.github/`, `.config/`, `Makefile`, solution/project files, `forks.json`, and `VERSION`.
- **SIL Open Font License 1.1:** applies to the bundled Spectral fonts in `Optimum.Installer/Assets/Fonts/Spectral-*.ttf` (`OFL-Spectral.txt`).
- **Historical License and Upstream Terms (`LICENSE-OPTIMUM-LEGACY-GPL-COMMONS`):** applies to `patches/`, `sources/`, `Vintagestory/`, `logo.*`, and any path outside the MIT scope. Because patch files and source overlays integrate with or derive from Vintage Story and Anego Studios repositories, those paths retain the historical GPL-3.0 with Commons Clause license and all applicable upstream Anego Studios notices.
- **Anego Studios Vendor Exception:** Anego Studios has perpetual, irrevocable, royalty-free permission to use, modify, and incorporate Optimum patches into their products without Commons Clause restrictions.

## Valid License Required

Optimum requires a valid Vintage Story account. The client authenticates with Anego Studios' servers on launch, identical to vanilla. Optimum provides no offline mode, no license bypass, and no authentication workaround.

## Privacy

Optimum operates no project telemetry endpoint, analytics service, account server, or automatic crash uploader. Local settings, logs, caches, and profiler bundles stay on your machine unless you choose to share them. During builds, installs, or update checks, tools contact `vintagestory.at`, GitHub, and NuGet over HTTPS. Read the full [Optimum Privacy Policy](https://github.com/StratumServer/Optimum/blob/main/PRIVACY.md) for every detail.

## Relationship to Anego Studios

Optimum is an independent community project. It is not affiliated with, endorsed by, sponsored by, or associated with Anego Studios.
