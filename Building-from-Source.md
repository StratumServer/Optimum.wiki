# Building from Source

This page is for developers who want to modify Optimum. Players can download a prebuilt installer from the [v0.3.18 release](https://github.com/StratumServer/Optimum/releases/tag/v0.3.18) and follow [[Installation]].

## Requirements

- .NET 10 SDK
- `ilspycmd` 10.1.0.8386 through 10.1.1.8388; the build prefers 10.1.1.8388
- bash, Python 3, Git, curl, and Perl
- A licensed Vintage Story 1.22.7 client source for the build

## Quick Start

On Linux, WSL, or Git Bash:

```bash
git clone https://github.com/StratumServer/Optimum.git
cd Optimum
make check
make build
make test
make run
```

`make build` bootstraps a clean build when needed. It downloads and decompiles the official client, checks out the pinned open-source forks, applies Optimum's source patches, and compiles the donors and launcher. `make test` runs `Optimum.Tests` and `Optimum.Launcher.Tests` after the build.

On Windows PowerShell:

```powershell
git clone https://github.com/StratumServer/Optimum.git
cd Optimum
./scripts/bootstrap.ps1
dotnet build VintageStory.slnx -c Release
```

The Windows bootstrap downloads the official installer, extracts it, decompiles the client with ILSpy, clones the open-source forks at the revisions pinned in `forks.json`, and applies patches.

## Bootstrap and Project Layout

Bootstrap extracts the official client into `.vanilla/`, decompiles engine assemblies into `build/`, creates a clean `.baseline/` snapshot, checks out the source forks pinned in `forks.json`, and applies tracked patches from `patches/`. Optimum's original source, shaders, and language files live under `sources/`.

```text
Optimum/
├── Optimum.Launcher/           Runtime launcher and cache validation
├── Optimum.Patcher/            Cecil engine, API, and mod patchers
├── Optimum.Tests/              Core tests
├── Optimum.Launcher.Tests/     Launcher tests
├── Optimum.Cli.Tests/          CLI tests
├── Optimum.Bootstrap.Core.Tests/ Installer and build orchestration tests
├── Optimum.Installer.Tests/    Installer UI and packaging tests
├── optimum-api-contracts/      API bridge methods
├── optimum-game-content/       Runtime commands and diagnostics
├── patches/                    Tracked patches and ownership lists
├── sources/                    Optimum source, shaders, and language files
├── scripts/                    Build, package, and install scripts
├── build/                      Generated decompiled source, ignored by Git
├── .baseline/                  Generated clean snapshot, ignored by Git
└── .vanilla/                   Local client files and caches, ignored by Git
```

## Patcher

`Optimum.Patcher/Program.cs` describes engine transplants and IL hooks. `Optimum.Patcher/api-patcher.cs` applies ABI-safe changes to `VintagestoryAPI.dll`, while `Optimum.Patcher/mod-patcher.cs` applies runtime manifests to `VSEssentials.dll` and `VSSurvivalMod.dll`.

A transplanted method must not depend on compiler-generated lambda or LINQ helper types unless the patcher also injects those types. Cecil-injected fields do not run their C# initializers. Use a local or initialize the field at the point of use. The patcher runs consistency checks before writing output.

## Tests and Release Checks

`make test` runs the core and launcher suites. Run the other current test projects directly:

```bash
dotnet test Optimum.Cli.Tests -c Release
dotnet test Optimum.Bootstrap.Core.Tests -c Release
dotnet test Optimum.Installer.Tests -c Release
```

The v0.3.18 validation passed 747 Optimum tests with 34 skipped, 21 launcher tests, 24 CLI tests, 154 Bootstrap Core tests, and 78 installer tests. A complete release check also runs:

```bash
make check
make build
make check-patches
make check-shaders
```

## Patch Workflow

1. Edit an original file under `sources/` or an authorized generated source tree.
2. Run `make build` and the relevant test projects.
3. Add new engine methods to the correct patcher target and preserve donor ownership boundaries.
4. Run `scripts/extract-patches.sh` to regenerate tracked patches from the clean baseline.
5. Run `make check-patches` and `make check-shaders`.
6. Run `make run` for changes that affect the live client.

Bootstrap regenerates `build/VintagestoryLib` and `build/Vintagestory` from the clean decompile and tracked patches. Direct edits in those generated folders disappear on the next bootstrap unless you extract the changes into `patches/`.

## Useful Make Targets

| Target | Description |
|---|---|
| `make check` | Report required tools without installing anything |
| `make bootstrap` | Download the client, decompile, clone forks, and apply patches |
| `make build` | Bootstrap if needed, then compile |
| `make check-patches` | Check patches against the current working tree |
| `make check-shaders` | Validate shader overlays |
| `make patches` | Regenerate patches from the working tree |
| `make deploy` | Run the patcher and deploy outputs to the local client |
| `make run` | Build, deploy, and launch the client |
| `make test` | Run the core and launcher test suites |
| `make installer-test` | Build and test the installer solution filter |
| `make package-overlay` | Build a platform patch archive and manifest |
| `make package` | Build packages supported by the host |
