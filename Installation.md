# Installation

Optimum's source is public, and the release page provides prebuilt installers. The installers do not include Vintage Story game binaries or assets. They obtain client files from your licensed installation, build Optimum locally, and produce a self-contained Optimum folder. Your original Vintage Story installation is never modified.

When you launch `Optimum.exe` from that folder, it applies the performance patches to copies of the game's assemblies on first run, and caches the result for instant launches thereafter. Vanilla assemblies on disk are never written.

## Requirements

- A working [Vintage Story](https://www.vintagestory.at) installation (used as the decompile and packaging source)
- .NET 10 SDK
- Git
- Windows: PowerShell 5.1+ (only for the `install-windows.cmd` script path) · Linux/macOS: bash, python3, curl, perl

The first build downloads the official client (~570MB) and decompiles it. Subsequent builds reuse the cache.

## Vintage Story Version

Optimum v0.3.18 targets Vintage Story 1.22.7. Install Vintage Story 1.22.7 first. Optimum never updates the game installation. See [[Compatibility]] for details.

## Cross-platform installer

`Optimum.Installer` is an Avalonia wizard for Windows, Linux, and macOS. It checks and acquires the prerequisites, downloads and decompiles the client, builds the patched runtime, and installs it, with a live progress log and a rollback on failure. It does not need an existing checkout: it clones the matching Optimum source into your user cache before the build.

```bash
git clone https://github.com/StratumServer/Optimum.git
cd Optimum
dotnet run --project Optimum.Installer -c Release
```

`Optimum.Cli` is the same engine without a window, for scripting and CI:

```bash
optimum preflight --json
optimum build --acknowledge-decompile --acquire-source --output /abs/out
optimum install --package /abs/out/Optimum-v* --install-dir ~/.local/share/optimum
optimum uninstall --install-dir ~/.local/share/optimum
```

When a GitHub release is published, `release-installer.yml` builds updateable Windows and Linux packages and publishes macOS packages for manual download. Windows assets use `Optimum-v<version>-win-x64-Setup.exe` and `Optimum-v<version>-win-x64-Installer-Portable.zip`. Linux assets include AppImage, deb, and rpm packages. macOS publishes pkg installers and portable zip archives for Apple Silicon and Intel. `release-overlay.yml` also builds Linux x64 and Windows x64 patch archives with matching per-platform manifests for RiftLauncher. Nothing is code-signed yet, so Windows SmartScreen and macOS Gatekeeper may warn on first run. See [[Packaging]] for the release asset list.

The sections below are the per-platform scripts. They still work.

## Windows (script)

1. Clone the repository: `git clone https://github.com/StratumServer/Optimum.git`
2. Open the folder.
3. Double-click `install-windows.cmd`.
4. The installer shows a checklist of prerequisites (.NET 10 SDK, Git, ilspycmd, a local Vintage Story install) and offers a Download link for anything missing.
5. The installer auto-detects your VS installation and builds against Vintage Story 1.22.7.
   - If multiple installations are found, pick from the dropdown.
   - If none are found, click Browse to locate your VS folder.
   - If the selected install does not contain 1.22.7, the status line shows a mismatch and Install stays disabled until you select a supported install.
6. Check or uncheck Desktop shortcut and Start Menu options, choose the Optimum install folder, and choose a separate data folder when needed.
   - Install and data folders may sit on different drives.
   - Choose subdirectories instead of drive roots.
   - Keep both folders outside the Vintage Story folder and the extracted Optimum workspace.
7. Click **Install**.
8. Launch via the desktop shortcut, Start Menu, or `Optimum.exe` in the folder you chose.

The installer registers Optimum in **Programs & Features**. You can uninstall from the Windows control panel like any other application.

### Upgrading

Re-run the installer. It detects the existing Optimum version, removes the old files (preserving your settings), and installs the new version. The patch cache is cleared and regenerated on next launch.

## Linux

```bash
./scripts/install-linux.sh
```

The interactive installer shows a ✓/✗ checklist of required tools (.NET 10 SDK, bash, python3, git, curl, perl), offers to install anything missing, auto-detects VS installations (common paths, Steam, Flatpak) and shows a numbered list if multiple are found, confirms Vintage Story 1.22.7, asks where to install (default `~/.local/share/optimum`), and creates a `.desktop` menu entry, optionally with a desktop shortcut.

Run the game from the menu, or with `~/.local/share/optimum/optimum-launch.sh`.

### Upgrading

Re-run the same script. It detects the existing version and upgrades in-place.

## macOS

```bash
git clone https://github.com/StratumServer/Optimum.git
cd Optimum
make build
./scripts/package-macos.sh --arch arm64        # Apple Silicon .dmg
./scripts/package-macos.sh --arch x64          # Intel .dmg
```

Open the .dmg and drag Optimum.app to Applications. Builds on Linux are unsigned; Gatekeeper shows a warning on first open, so right-click > Open to accept.

## Uninstall

Optimum only touches its own files. Uninstalling restores vanilla completely.

| Platform | Method |
|----------|--------|
| Windows | Programs & Features → Optimum → Uninstall |
| Windows | Re-run installer → click **Uninstall** |
| Linux/macOS | `./scripts/uninstall.sh` |
| Linux/macOS | `./scripts/install-linux.sh --uninstall --vs-dir /path` |
| Manual (any) | Delete the Optimum install folder. Your original Vintage Story install and your data path (worlds, settings, mods) are untouched. |

## How It Works

```
You launch Optimum.exe instead of Vintagestory.exe
  → First launch: a splash screen appears while Cecil patches four assemblies
      VintagestoryLib.dll   (engine transplant: 4 types, 52 methods, 1 IL hook)
      VintagestoryAPI.dll   (API rules: inventory, chisel LOD, chisel shadow, logger, version label)
      Mods/VSEssentials.dll    (runtime donor manifest)
      Mods/VSSurvivalMod.dll   (runtime donor manifest)
    → results cached to .optimum/cache/
  → Every other launch: cache validated, game starts instantly
  → VS or Optimum updates: cache auto-invalidates, re-patches next launch
  → Failure: prints the failed patch, validation, or preflight check, restores built-in vanilla mods, and exits before game startup

If Optimum stops during patching, assembly validation, or JIT preflight, keep the error output and report it with your Optimum and Vintage Story versions. Do not launch through the Optimum shortcut again until the reported error is resolved. You can still start the original Vintage Story executable yourself because Optimum does not change vanilla files.
```

## Data Path

Optimum uses your standard Vintage Story data path. Your worlds, servers, settings, and mods carry over with zero migration. To use a separate data path, pass `--dataPath "/path/to/data"` to Optimum.exe.

The Windows installer accepts an install folder and a data folder on different drives. It rejects drive roots, paths inside the Vintage Story folder, paths inside the extracted Optimum workspace, and overlapping install and data folders before it starts the build. It checks write access before decompilation.

At launch, Optimum scans mod folders and archives for shader paths and render-hook indicators. The report lives at `.optimum/shader-compatibility.json`. Optimum disables optional features that could collide with an installed shader package and keeps vanilla behavior when the scan fails. The scanner does not load mod assemblies or replace third-party shaders.

## This is Not a Mod

Optimum is not a .dll you drop into the Mods folder. It is a launcher that applies engine-level optimizations before the game starts. Most standard client mods load normally. Shader replacement and render-hook mods need a compatibility test because they can own the same engine paths.

## Files Installed

The install folder is a complete, self-contained copy of the game plus:

| File | Purpose |
|------|---------|
| `Optimum.exe` | Launcher (what you run) |
| `Optimum.dll` | Launcher logic (cache, assembly loading, splash screen) |
| `Optimum.Patcher.dll` | Cecil patcher (transplant, injection, IL hooks) |
| `Optimum.Api.Contracts.dll` | Optimum bridge methods called from patched vanilla code |
| `Optimum.GameContent.dll` | Optimum runtime mod system (status command, diagnostics) |
| `Mono.Cecil*.dll` | Cecil library (IL manipulation) |
| `runtimes/<rid>/native/` | GLFW and Skia natives for the patch splash screen |
| `.optimum/donors/` | Donor assemblies: `VintagestoryLib.Donor.dll`, `VintagestoryAPI.Contracts.dll`, `VSEssentials.Donor.dll`, `VSSurvivalMod.Donor.dll` |
| `.optimum/vanilla/Mods/` | Pristine copies of `VSEssentials.dll` and `VSSurvivalMod.dll` used as patch input |
| `.optimum/cache/` | Cached patched assemblies (auto-generated) |
| `Logs/optimum-launcher.log` | Launcher and patcher diagnostics, rewritten each run |

Your Optimum settings live outside this folder, in `ModConfig/optimum.json` under your Vintage Story data path.

Optimized shaders and the Optimum language strings are overlaid into `assets/game/shaders/` and `assets/game/lang/` in this folder. Your original Vintage Story installation is not touched.
