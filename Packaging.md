# Packaging

This page is for developers creating Optimum packages and releases. Players can download prebuilt installers from the [v0.4.8 release](https://github.com/StratumServer/Optimum/releases/tag/v0.4.8) and follow [[Installation]].

## Optimum Game Package

A local Optimum install is a self-contained copy of Vintage Story 1.22.7 paired with Optimum's launcher, Cecil patcher, managed Skia/Cairo wrapper, runtime donors, shaders, and translations. Bootstrap downloads the official client archive for the target platform and checks its SHA-256 against `forks.json` (`vintageStoryPins`); Optimum repositories and GitHub releases never bundle complete game binaries or assets.

On Windows, the package keeps the official DLLs untouched on disk and the launcher patches copies into `<DataPath>/.optimum/cache/` at startup. On Linux and macOS, packaging applies the same Cecil engine, API, and runtime mod donor patches (`VSEssentials.dll` and `VSSurvivalMod.dll`, shipped across all three platforms since v0.4.7).

| Component | Purpose |
|---|---|
| Official Vintage Story 1.22.7 client files | Verified against `vintageStoryPins` in `forks.json` |
| `Optimum.exe` and `Optimum.dll` | Launcher, shader compatibility scanner, cache validation, and splash screen |
| `Optimum.Patcher.dll` and `Mono.Cecil*.dll` | Cecil engine, API, and runtime mod patchers |
| `Optimum.Api.Contracts.dll` and `Optimum.GameContent.dll` | Runtime bridge, commands, diagnostics, and profiler |
| `Lib/cairo-sharp.dll` | Managed Skia GPU / Skia CPU / Cairo GUI wrapper |
| `Mods/optimum/` | Optimum metadata and `UserFeedback` config |
| `.optimum/donors/` | Optimum donor assemblies (`VintagestoryLib`, `VintagestoryAPI`, `VSEssentials`, `VSSurvivalMod`) |
| `assets/game/shaders/` and `assets/game/lang/` | Optimized shaders and language overlays |

## Package Commands

```bash
make build
make package                  # all targets this host can produce
make package-linux            # Linux x64 tar.gz
make package-appimage         # Linux x64 AppImage
make package-macos ARCH=arm64 # macOS .dmg (arm64 or x64)
make package-win              # Windows x64 folder and portable zip
make package-overlay          # platform patch overlay archive and manifest
```

You can also invoke the scripts directly:

```bash
./scripts/package-linux.sh                     # Optimum-v0.4.8-linux-x64.tar.gz
./scripts/package-linux.sh --format zip
./scripts/package-linux.sh --format appimage   # Optimum-v0.4.8-linux-x64.AppImage
./scripts/package-macos.sh --arch arm64        # Apple Silicon .dmg
./scripts/package-macos.sh --arch x64          # Intel .dmg
./scripts/package-all.sh                       # all capable targets
./scripts/package-overlay.sh                   # overlay archive + manifest for host RID
```

On Windows PowerShell:

```powershell
.\scripts\package.ps1                          # Optimum-v0.4.8-win-x64/ folder
.\scripts\package.ps1 -Zip                     # folder + portable zip
```

Off-Windows packaging for `win-x64` downloads `vs_install_win-x64_<version>.exe` into `.vanilla/archives/` and extracts it with `innoextract` 1.11 or newer when no matching `.vanilla/win-x64/package-client` cache exists (or pass `-ClientArchive`). `scripts/package-overlay.sh` builds the standalone overlay archive for RiftLauncher and verifies the target RID matches the host CLI binary.

## GitHub Release Assets

Publishing a signed tag and GitHub release matching `VERSION` triggers two workflows:

- **`release-installer.yml`:** builds self-contained Velopack-updateable installers for Windows and Linux, archival packages for macOS Apple Silicon and Intel, and runs `Checksums and VirusTotal reports` to append the SHA-256 and VirusTotal table to the release body.
- **`release-overlay.yml`:** downloads the official Vintage Story client on native Linux and Windows runners, bootstraps Optimum, validates patches and shaders, prepares runtime donors, packages platform overlays with per-RID manifests, and attaches them to the release.

A complete release publishes 18 assets:

| Category | Assets |
|---|---|
| Windows x64 installer | `Optimum-v<version>-win-x64-Setup.exe`, `Optimum-v<version>-win-x64-Installer-Portable.zip` |
| Linux x64 installer | `Optimum-v<version>-linux-x64-Installer.AppImage`, `.deb`, `.rpm` |
| macOS Apple Silicon | `Optimum-v<version>-osx-arm64-Installer.pkg`, `-Installer-Portable.zip` |
| macOS Intel | `Optimum-v<version>-osx-x64-Installer.pkg`, `-Installer-Portable.zip` |
| RiftLauncher overlays | `Optimum-v<version>-linux-x64-overlay.tar.gz`, `optimum-manifest-linux-x64.json`, `Optimum-v<version>-win-x64-overlay.tar.gz`, `optimum-manifest-win-x64.json` |
| Velopack update feeds | `Optimum.Installer-<version>-full.nupkg`, `Optimum.Installer-<version>-linux-full.nupkg`, `RELEASES`, `releases.linux.json`, `releases.win.json` |

Each `optimum-manifest-<rid>.json` records the target RID, Optimum version, Vintage Story version, archive size and SHA-256, and SHA-256 hashes of every staged file. Both RiftLauncher and Optimum's in-game updater verify overlays against these manifests before patching a game directory.

Windows installers are not EV code-signed and macOS builds are not notarized, so SmartScreen and Gatekeeper warn on first open.

## GitHub Release Process

1. Update `VERSION`, `sources/VintagestoryApi/Config/OptimumConfig.cs`, `sources/mods/optimum/modinfo.json`, and `README.md` package examples together.
2. Run the full local verification gate (`make check`, `make build`, `make patch-il`, `make runtime-mods`, `scripts/check-patches.sh --strict-unavailable`, `make check-patch-syntax`, `make check-shaders`, `make check-compat`, `git diff --check`) and all six test projects.
3. Open a pull request to `main`, verify green CI checks, and squash-merge.
4. Create and push a GPG-signed annotated tag `v<version>` on the merged `main` commit and publish the GitHub release (tag must match `VERSION`).
5. Confirm both `Release installer` and `Release RiftLauncher overlays` succeed and verify all 18 assets, manifests, and the appended `## Checksums and scans` table on the release page.

## Host Prerequisites and Matrix

Beyond the build tools (.NET 10 SDK, `bash`, `git`, `curl`, `perl`, `python3`), packaging uses:

- `appimagetool`: builds Linux `.AppImage` (auto-downloaded to `.tools/` on first use).
- `pwsh`: PowerShell 7 for cross-platform packaging scripts.
- `innoextract >= 1.11`: extracts Inno Setup 6.4.3 Windows installers off-Windows when no package cache exists (distro 1.9 is too old).
- `mkisofs` / `genisoimage` and `cmake` + `git`: builds unsigned `.dmg` images on Linux via `libdmg-hfsplus`.

| Target | Linux host | macOS host | Windows host |
|---|---|---|---|
| `linux-x64` | `tar.gz` / `AppImage` | `tar.gz` | `tar.gz` |
| `osx-x64` / `osx-arm64` | Unsigned `.dmg` | Native `.dmg` (`hdiutil`) | `.tar.gz` fallback |
| `win-x64` | `pwsh` + `innoextract >= 1.11` or package cache | `pwsh` + `innoextract >= 1.11` or package cache | Native |

Vintage Story ships native ARM binaries only for macOS (`osx-arm64`). Linux and Windows packages target x64 and run on ARM via emulation (`box64` or Windows-on-ARM).
