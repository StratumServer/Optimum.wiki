# Packaging

This page is for developers building Optimum packages. Players can download installers from the [v0.3.18 release](https://github.com/StratumServer/Optimum/releases/tag/v0.3.18) and follow [[Installation]].

## Optimum Game Package

A full local Optimum install is a separate copy of Vintage Story with the Optimum launcher, Cecil patcher, runtime donors, shaders, and language files. The original game installation stays unchanged. The bootstrap obtains the licensed client locally; packages do not include a complete Vintage Story client or game assets.

| Component | Purpose |
|---|---|
| Copy of the local Vintage Story install | Runtime files used by Optimum, left unchanged on disk |
| `Optimum.exe` and `Optimum.dll` | Launcher, cache validation, and assembly loading |
| `Optimum.Patcher.dll` and `Mono.Cecil*.dll` | Cecil transplant, injection, and IL hooks |
| `Optimum.Api.Contracts.dll` and `Optimum.GameContent.dll` | Runtime bridge and commands |
| `.optimum/donors/` | Optimum-built donor assemblies |
| `assets/game/shaders/` and `assets/game/lang/` | Optimum shader and language overlays |

## Package Commands

```bash
make build
make package                  # all targets this host can produce
make package-linux            # Linux tar.gz
make package-appimage         # Linux AppImage
make package-macos ARCH=arm64 # macOS package
make package-win              # Windows folder and portable zip
make package-overlay          # platform patch archive and manifest
```

The native package scripts are `scripts/package-linux.sh`, `scripts/package-macos.sh`, and `scripts/package.ps1`. `scripts/package-overlay.sh` builds a standalone overlay archive for RiftLauncher and rejects a target RID that does not match the host CLI executable.

## Release Assets

Publishing a GitHub release triggers `release-installer.yml` and `release-overlay.yml`. The release tag must match `VERSION`. The installer workflow builds platform packages, and the overlay workflow downloads the official Vintage Story client archive on native Linux and Windows runners, bootstraps Optimum, validates patches and shaders, prepares runtime donors, packages overlays, and attaches them to that release.

| Platform | Installer assets |
|---|---|
| Windows x64 | `Optimum-v<version>-win-x64-Setup.exe` and `Optimum-v<version>-win-x64-Installer-Portable.zip` |
| Linux x64 | `Optimum-v<version>-linux-x64-Installer.AppImage`, `.deb`, and `.rpm` |
| macOS Apple Silicon | `Optimum-v<version>-osx-arm64-Installer.pkg` and `-Installer-Portable.zip` |
| macOS Intel | `Optimum-v<version>-osx-x64-Installer.pkg` and `-Installer-Portable.zip` |

| RiftLauncher overlay | Manifest |
|---|---|
| `Optimum-v<version>-linux-x64-overlay.tar.gz` | `optimum-manifest-linux-x64.json` |
| `Optimum-v<version>-win-x64-overlay.tar.gz` | `optimum-manifest-win-x64.json` |

Each manifest names its matching RID, Optimum version, supported Vintage Story version, archive size and SHA-256, and hashes of the staged files. RiftLauncher PR #559 proposes host-platform manifest selection and archive validation for these assets. Until that change is merged, use the overlays directly only with a consumer that supports the per-RID manifests. See [[Compatibility]] and [[optimum-0.3.18-release-notes]].

The release also includes Velopack update packages and feeds. Windows installers are not code-signed with an EV certificate, and macOS packages are not notarized, so SmartScreen or Gatekeeper may warn.

## GitHub Release Process

1. Update `VERSION`, `OptimumConfig.Version`, package examples, and release notes together.
2. Run `make check`, `make build`, `make check-patches`, `make check-shaders`, and the five release test projects.
3. Commit the focused changes, open a pull request to `main`, and integrate the reviewed release commit.
4. Create and publish a GitHub release named `v<version>` from the merged `main` commit. The release tag must match the value in `VERSION`.
5. Confirm both release workflows pass and verify the installer packages, overlay archives, and per-RID manifests on the release page.

The published event builds and uploads the release assets. Do not publish a release before the version change is merged.

## Host and Target Support

| Package target | Linux host | macOS host | Windows host |
|---|---|---|---|
| linux-x64 | Supported | Supported | Supported |
| osx-x64 and osx-arm64 | Unsigned package path | Native package path | Archive fallback |
| win-x64 | Requires WSL or a prepared client cache | Requires a prepared client cache | Native package path |

Vintage Story has native ARM client support on macOS. Linux and Windows packages target x64 and run on ARM hardware through emulation.
