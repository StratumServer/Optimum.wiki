# Building from Source

This page is for developers who want to build, test, or modify Optimum. Players looking to install Optimum can download a prebuilt installer from the [v0.4.8 release](https://github.com/StratumServer/Optimum/releases/tag/v0.4.8) and follow [[Installation]].

## Requirements

- .NET 10 SDK (matching `global.json`)
- `ilspycmd` pinned at `11.0.0.9375` (defined in `.config/dotnet-tools.json` and `.config/ilspycmd-compat.json`; `bootstrap.sh` installs or replaces it automatically if missing or out of range)
- Linux / macOS: `bash`, `python3`, `git`, `curl`, `perl`, `tar`, and `pwsh` (for packaging scripts)
- Windows: Git for Windows and PowerShell 5.1+ (or PowerShell 7)
- NixOS: use the locked flake shell (`nix --extra-experimental-features 'nix-command flakes' develop --no-update-lock-file`), which supplies the exact .NET 10 SDK and required tools

Bootstrap downloads the official Vintage Story 1.22.7 client archive directly from `vintagestory.at` and verifies its size and SHA-256 against `forks.json` (`vintageStoryPins`).

## Quick Start

On Linux, macOS, WSL, or Git Bash:

```bash
git clone https://github.com/StratumServer/Optimum.git
cd Optimum
make check
make build
make test
make run
```

`make build` runs `make bootstrap` automatically when `.bootstrap-complete` is absent: it downloads and verifies the official client, decompiles engine assemblies with `ilspycmd`, clones the pinned Anego Studios repositories from `forks.json`, applies tracked patches from `patches/`, and compiles the solution in Release mode.

On Windows PowerShell:

```powershell
git clone https://github.com/StratumServer/Optimum.git
cd Optimum
.\scripts\bootstrap.ps1
dotnet build VintageStory.slnx -c Release
```

To target another Vintage Story client version during bootstrap, override `VERSION`:

```bash
make bootstrap VERSION=1.22.7
```

## Project Layout

Bootstrap extracts the official client into `.vanilla/`, decompiles engine assemblies into `build/`, captures a clean `.baseline/` snapshot, checks out pinned upstream forks (`VintagestoryApi`, `Cairo`, `VSEssentials`, `VSSurvivalMod`, `VSCreativeMod`), and applies patches from `patches/`. Original Optimum source, wrappers, shaders, and translations live under `sources/`.

```text
Optimum/
├── Optimum.Launcher/               Runtime launcher, shader scanner, cache & GUI preflight
├── Optimum.Patcher/                Mono.Cecil engine, API, and runtime mod patchers
├── Optimum.Installer/              Cross-platform Avalonia installer GUI
├── Optimum.Cli/                    Headless CLI (preflight, build, install, patch, update)
├── Optimum.Bootstrap.Core/         Shared prerequisite, build, install, and patch orchestration
├── optimum-api-contracts/          Bridge methods invoked by patched vanilla code
├── optimum-game-content/           Runtime mod host
├── Optimum.Tests/                  Core engine, Cairo/Skia, profiler, and runtime donor tests
├── Optimum.Launcher.Tests/         Launcher, shader scanner, and cache validation tests
├── Optimum.Cli.Tests/              CLI verb and NDJSON output tests
├── Optimum.Bootstrap.Core.Tests/   Orchestration and build driver tests
├── Optimum.Installer.Tests/        Installer wizard state-machine tests
├── Optimum.Update.Tests/           In-place overlay staging and rollback tests
├── Optimum.Pharos.SvgDiagnostic/   Standalone GPU SVG readback diagnostic
├── patches/                        Tracked source patches, runtime donor patches, and cecil-owned.list
├── sources/                        Optimum source (Config, Cairo Skia wrapper, Profiler, shaders, lang)
├── scripts/                        Bootstrap, validation, benchmark, install, and packaging scripts
├── build/                          Generated decompiled source (ignored by Git)
├── .baseline/                      Clean pre-patch snapshot (ignored by Git)
└── .vanilla/                       Downloaded official client & donor caches (ignored by Git)
```

## Patcher Architecture

- `Optimum.Patcher/Program.cs`: engine transplants, injected helper types and members, and IL hooks targeting `VintagestoryLib.dll`.
- `Optimum.Patcher/api-patcher.cs`: ABI-safe changes and bridge hooks targeting `VintagestoryAPI.dll`.
- `Optimum.Patcher/mod-patcher.cs`: runtime donor manifests (`EssentialsManifest`, `SurvivalManifest`) targeting `VSEssentials.dll` and `VSSurvivalMod.dll`.

Remember two Cecil constraints when editing transplanted methods:

1. Injected fields do not run C# field initializers unless the constructor is also transplanted (`InjectedFieldInitializerVerifier` catches violations). Initialize injected fields lazily or at the point of use.
2. Keep compiler-generated closure classes and `MethodImplOptions.NoInlining` explicit when Harmony mod compatibility depends on the method boundary.

## Tests and Release Verification

Run the full verification gate before opening a PR or cutting a release:

```bash
make check
make build
make patch-il
make runtime-mods
bash scripts/check-patches.sh --strict-unavailable
make check-patch-syntax
make check-shaders
make check-compat
git diff --check
```

Run all six test suites:

```bash
make test                                              # Optimum.Tests + Optimum.Launcher.Tests
make installer-test                                    # Bootstrap.Core, Cli, Installer, and Update suites
```

Or invoke individual test projects directly:

```bash
dotnet test Optimum.Tests -c Release
dotnet test Optimum.Launcher.Tests -c Release
dotnet test Optimum.Cli.Tests -c Release
dotnet test Optimum.Bootstrap.Core.Tests -c Release
dotnet test Optimum.Installer.Tests -c Release
dotnet test Optimum.Update.Tests -c Release
```

For reference, v0.4.8 validation passed:

- `Optimum.Tests`: 3,350 passed, 15 skipped
- `Optimum.Launcher.Tests`: 127 passed
- `Optimum.Bootstrap.Core.Tests`: 333 passed
- `Optimum.Installer.Tests`: 118 passed
- `Optimum.Update.Tests`: 97 passed
- `Optimum.Cli.Tests`: 38 passed

## Patch Workflow

1. Edit original files under `sources/` or patched source trees under the working checkout.
2. Run `make build`, `make patch-il`, `make runtime-mods`, and the matching test projects.
3. Wire any new engine, API, or mod targets in `Optimum.Patcher/` (`Program.cs`, `api-patcher.cs`, or `mod-patcher.cs`) and keep `patches/cecil-owned.list` accurate.
4. Run `make patches` (`scripts/extract-patches.sh`) to regenerate tracked patches from `.baseline/` (confirm every `cecil-owned.list` entry still resolves afterward).
5. Run `bash scripts/check-patches.sh --strict-unavailable`, `make check-patch-syntax`, `make check-shaders`, and `make check-compat`.
6. Run `make run` to test live client behavior.

Bootstrap regenerates `build/VintagestoryLib` and `build/Vintagestory` from `.vanilla/` and `patches/`. Direct edits in `build/` are lost on the next bootstrap unless extracted into `patches/`.

## Useful Make Targets

| Target | Description |
|---|---|
| `make check` | Report installed and missing bootstrap/packaging tools without installing anything |
| `make bootstrap` | Download and verify the official client, decompile, clone forks, and apply patches |
| `make refresh` | Force a clean re-bootstrap from scratch |
| `make build` | Bootstrap if needed, then build `VintageStory.slnx` in Release |
| `make patch-il` | Run the Cecil engine and API patchers against the vanilla DLLs |
| `make runtime-mods` | Patch official `VSEssentials.dll` and `VSSurvivalMod.dll` into `.build/runtime-mods` |
| `make deploy` | Build, patch, validate shaders, and deploy outputs to the local client directory |
| `make run` / `make run-creative` | Deploy and launch the client (optionally straight into a creative world) |
| `make patches` | Extract tracked patches from the working tree against `.baseline/` |
| `make check-patches` | Verify tracked patches against the current working tree |
| `make check-patch-syntax` | Validate patch syntax and headers with `git apply` |
| `make check-shaders` | Validate shader overlays under `sources/shaders/` |
| `make check-compat` | Check for decompiler cast divergences against vanilla |
| `make test` | Run `Optimum.Tests` and `Optimum.Launcher.Tests` |
| `make installer-test` | Build and test `Optimum.Installer.slnf` (no game bootstrap required) |
| `make server-smoke` | Run the isolated dedicated-server smoke test |
| `make package` | Build every distribution package supported by the host |
| `make package-overlay` | Build a platform patch overlay archive and manifest for RiftLauncher |
