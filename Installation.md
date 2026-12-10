# Installation

Optimum's source is public, and every GitHub release provides prebuilt installers and RiftLauncher overlays. Optimum releases do not distribute Vintage Story game binaries or assets. Instead, the installer downloads the official Vintage Story 1.22.7 client from `vintagestory.at`, verifies its size and SHA-256 checksum against the pins in `forks.json`, builds Optimum locally, and installs a separate self-contained folder. Your existing Vintage Story installation is never used as a build source and is never modified.

When you launch `Optimum.exe` (or `optimum-launch.sh` on Linux), Optimum validates its cache and applies patches to copies of four game assemblies on first run. Subsequent launches reuse the cached assemblies and start right away.

Read the [Optimum Privacy Policy](https://github.com/StratumServer/Optimum/blob/main/PRIVACY.md) for details on what local files and network endpoints the installers, build scripts, and launcher use.

## Requirements

- A licensed [Vintage Story](https://www.vintagestory.at) account (the game authenticates with Anego Studios on launch, same as vanilla)
- .NET 10 SDK
- Git
- Windows: PowerShell 5.1+ (for `install-windows.cmd` or manual PowerShell builds)
- Linux / macOS: `bash`, `python3`, `git`, `curl`, `perl`, `tar` (plus `pwsh` when packaging)

The first build downloads the official Vintage Story 1.22.7 client archive (around 570 to 615 MB depending on platform) and decompiles it. The installer checks available disk space before starting, validates cached archives, and resumes partial downloads when the server supports byte ranges. Later builds reuse the local cache.

## Vintage Story Version

Optimum v0.4.8 targets Vintage Story 1.22.7. Optimum never modifies or updates your existing Vintage Story installation. See [[Compatibility]] for version matching rules.

## Graphical Installer (Recommended)

`Optimum.Installer` is a cross-platform Avalonia wizard for Windows, Linux, and macOS. It checks and installs prerequisites, clones the matching Optimum source tag into your user cache (no existing Git checkout required), downloads and verifies the official Vintage Story client, builds the patched runtime, and installs it with live progress logs and rollback on failure.

Download the latest installer from the [v0.4.8 release](https://github.com/StratumServer/Optimum/releases/tag/v0.4.8):

- **Windows x64:** `Optimum-v0.4.8-win-x64-Setup.exe` (auto-updating Velopack installer) or `Optimum-v0.4.8-win-x64-Installer-Portable.zip`
- **Linux x64:** `Optimum-v0.4.8-linux-x64-Installer.AppImage`, `.deb`, or `.rpm`
- **macOS Apple Silicon (`osx-arm64`) and Intel (`osx-x64`):** `.pkg` installer or `-Installer-Portable.zip` (archival downloads; builds are unsigned, so macOS Gatekeeper warns on first open)

Windows installers are not code-signed with an EV certificate, so Windows SmartScreen may warn on first run. Starting in v0.4.8, closing the Windows installer mid-build stops its child build processes cleanly, retries locked workspace folders, and decodes console output as UTF-8.

To run the graphical installer directly from a source checkout:

```bash
git clone https://github.com/StratumServer/Optimum.git
cd Optimum
dotnet run --project Optimum.Installer -c Release
```

### Verifying Downloads and VirusTotal Reports

Every release includes a **Checksums and scans** table with SHA-256 digests for all installer assets, overlays, and Velopack feeds, plus advisory VirusTotal scan links for executable and archive assets. Verify a downloaded file locally with:

- **Windows:** `certutil -hashfile <file> SHA256` or `Get-FileHash <file> -Algorithm SHA256`
- **Linux:** `sha256sum <file>`
- **macOS:** `shasum -a 256 <file>`

VirusTotal links report third-party scan results at release time; they are advisory and do not replace platform code signing.

## Command-Line Installer (`Optimum.Cli`)

`Optimum.Cli` runs the same bootstrap, build, install, and patching engine without a window for scripting and CI:

```bash
optimum preflight --json
optimum build --acknowledge-decompile --acquire-source --output /abs/out
optimum install --package /abs/out/Optimum-v* --install-dir ~/.local/share/optimum
optimum uninstall --install-dir ~/.local/share/optimum
```

Available verbs are `preflight`, `capabilities`, `build`, `install`, `patch`, `apply-update`, `validate`, and `uninstall`. `build` requires `--acknowledge-decompile` because it decompiles the official client locally. `--acquire-source` performs a shallow HTTPS clone at the matching release tag into the user cache (override with `--source-cache <absolute-path>`).

## Platform Scripts

The original per-platform scripts remain available in the repository.

### Windows (script)

1. Clone the repository: `git clone https://github.com/StratumServer/Optimum.git`
2. Open the folder and double-click `install-windows.cmd`.
3. The panel checks for .NET 10 SDK, Git, and `ilspycmd`, offering download links for missing tools.
4. Pick your Optimum install folder (and optional separate data folder), choose Desktop and Start Menu shortcuts, and click **Install**.
   - Install and data folders may sit on different drives, must be subdirectories rather than drive roots, and must stay outside your Vintage Story install and the Optimum workspace.
   - The script always downloads the official Vintage Story 1.22.7 client from `vintagestory.at` and checks it against `forks.json` (`vintageStoryPins`); it does not copy from a local Vintage Story folder.
5. Launch via the Desktop shortcut, Start Menu, or `Optimum.exe`.

### Linux (script)

```bash
git clone https://github.com/StratumServer/Optimum.git
cd Optimum
./scripts/install-linux.sh
```

The interactive script checks required tools, offers to install missing ones, asks where to install (default `~/.local/share/optimum`), and creates a `.desktop` menu entry. Launch from your application menu or `~/.local/share/optimum/optimum-launch.sh`.

#### ModDB 1-Click Mod Installation on Linux

Optimum's Linux `.desktop` entry registers `MimeType=x-scheme-handler/vintagestorymodinstall;` and forwards `-i <uri>` through `optimum-launch.sh`. Existing default URI handlers are kept untouched unless you opt in via the installer Options screen, `optimum install --shortcuts menu,uri`, or `./scripts/install-linux.sh --set-default-uri-handler`. Optimum shares Vintage Story's `SingleInstanceVintageStoryWithUriScheme` user-session named pipe, so if any Vintage Story or Optimum client is already running, that window handles the install prompt; otherwise the default XDG handler starts its configured installation.

#### NixOS

For source builds on NixOS, use the locked flake development shell from the repository root:

```sh
nix --extra-experimental-features 'nix-command flakes' develop --no-update-lock-file
```

The shell provides the .NET 10 SDK matching `global.json`, Git, Perl, Python 3, curl, tar, coreutils, and PowerShell. To run the packaged Linux AppImage on NixOS, enable `appimage-run` with the game's native dependencies:

```nix
programs.appimage.enable = true;
programs.appimage.binfmt = true;
programs.appimage.package = pkgs.appimage-run.override {
  extraPkgs = pkgs: [
    pkgs.dotnet-runtime
    pkgs.openal
    pkgs.gtk3
  ];
};
```

### macOS

```bash
git clone https://github.com/StratumServer/Optimum.git
cd Optimum
make build
./scripts/package-macos.sh --arch arm64        # Apple Silicon .dmg
./scripts/package-macos.sh --arch x64          # Intel .dmg
```

Open the `.dmg` and drag `Optimum.app` to Applications. Unsigned builds trigger a Gatekeeper warning on first open; right-click the app and choose **Open** once to approve it.

## Upgrading and In-Place Updates

- **Installer installations:** re-run the Optimum Installer (or accept its Velopack self-update on Windows and Linux). It detects the existing version, replaces Optimum files while keeping your settings and worlds intact, and clears the patch cache so the next launch rebuilds it.
- **Patched-in-place installations (RiftLauncher or `optimum patch`):** when a newer release exists, the main menu shows an `Update to v<version>` button under the Optimum version line. Clicking it reads the manifest and overlay SHA-256 digests from the GitHub Releases API over HTTPS, downloads and verifies every file into `.optimum/pending/<version>-<rid>/`, and prompts to restart. On restart, `optimum.exe apply-update` backs up affected files to `.optimum/rollback/`, applies the overlay, verifies what it wrote, and relaunches the game. If any step fails, it restores the previous version automatically. External launchers can set `OPTIMUM_MANAGED_BY` to keep the in-game updater off when managing updates themselves.

## Uninstall

Optimum only touches its own files. Removing Optimum leaves your vanilla Vintage Story installation, worlds, settings, and mods intact.

| Platform | Method |
|---|---|
| Windows | Programs & Features -> Optimum -> Uninstall |
| Windows | Re-run the installer -> click **Uninstall** |
| Linux / macOS | `optimum uninstall --install-dir ~/.local/share/optimum` or `./scripts/uninstall.sh` |
| Manual (any OS) | Delete the Optimum install folder (and optionally `.optimum/` and `ModConfig/optimum.json` in your data path) |

## How It Works

```text
You launch Optimum.exe (or optimum-launch.sh)
  -> Launcher scans Mods/ for shader and render-hook conflicts (.optimum/shader-compatibility.json)
  -> First launch (or after an Optimum / VS update): splash screen shows while Cecil patches copies of:
       VintagestoryLib.dll      (engine transplants, injected helpers, and IL hooks)
       VintagestoryAPI.dll      (ABI-safe API patches and bridge hooks)
       Mods/VSEssentials.dll    (runtime donor manifest)
       Mods/VSSurvivalMod.dll   (runtime donor manifest)
     -> Patched copies cached to <DataPath>/.optimum/cache/
  -> Later launches: cache hashes validated, game starts immediately
  -> On patch, validation, or JIT preflight failure: prints the error, restores built-in vanilla mods,
     writes "Launch aborted" to Logs/optimum-launcher.log, shows an error dialog on Windows, and exits
```

Since v0.4.7, runtime-patched official mods (`VSEssentials.dll` and `VSSurvivalMod.dll`) ship on Linux and macOS alongside Windows.

## Data Path

Optimum uses the standard Vintage Story data path by default, so your worlds, servers, settings, and mods carry over with zero migration:

| Platform | Default data path |
|---|---|
| Windows | `%APPDATA%\VintagestoryData` |
| Linux | `~/.config/VintagestoryData` |
| macOS | `~/Library/Application Support/VintagestoryData` |

Pass `--dataPath "/path/to/data"` to `Optimum.exe` (or place a single-line `datapath.cfg` in the game folder) to use a separate data path.

## Files Installed

The install folder holds a self-contained copy of Vintage Story 1.22.7 plus Optimum's runtime files:

| File / Folder | Purpose |
|---|---|
| `Optimum.exe` / `Optimum.dll` | Launcher, cache validation, shader scan, and splash screen |
| `Optimum.Patcher.dll` and `Mono.Cecil*.dll` | Cecil IL patcher (transplants, injection, API and mod patchers) |
| `Optimum.Api.Contracts.dll` | Bridge methods called from patched vanilla assemblies |
| `Optimum.GameContent.dll` | Runtime commands, diagnostics, and profiler host |
| `Lib/cairo-sharp.dll` | Optimum's managed Skia GPU / Skia CPU / Cairo GUI wrapper |
| `Mods/optimum/` | Optimum metadata and `UserFeedback` mod integration config |
| `runtimes/<rid>/native/` | GLFW and Skia native libraries |
| `.optimum/donors/` | Optimum donor assemblies (`VintagestoryLib.Donor.dll`, `VintagestoryAPI.Contracts.dll`, `VSEssentials.Donor.dll`, `VSSurvivalMod.Donor.dll`) |
| `.optimum/vanilla/Mods/` | Pristine `VSEssentials.dll` and `VSSurvivalMod.dll` inputs for runtime patching |
| `assets/game/shaders/` and `assets/game/lang/` | Optimized shaders and Optimum translations |

Runtime state under your data path lives in `.optimum/cache/` (patched assemblies), `.optimum/shader-compatibility.json` (mod scan report), `Logs/optimum-launcher.log`, `Logs/OptimumProfiler/` (exported profiler bundles), and `ModConfig/optimum.json` (your settings).
