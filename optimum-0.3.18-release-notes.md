# Optimum v0.3.18

Optimum v0.3.18 targets Vintage Story 1.22.7. This release adds Komet coordination for adaptive chunk radius, updates the installer and bootstrap, and publishes native overlays for Linux x64 and Windows x64.

## Compatibility and settings

- Komet can negotiate ownership of adaptive-radius updates with Optimum through `vsmod-interop/1`. Optimum restores its configured behavior when Komet releases control.
- Optimum keeps its render-path guard active when an interop provider is present. The protocol does not negotiate render-path ownership.
- Extra settings are built from data instead of hardcoded controls.

## Fixes

- Tessellation keeps queue order when no `EntityPlayer` is available.
- Chat status displays the full status and escapes markup characters.
- Bootstrap rejects incomplete decompile caches and creates a runtime-donor snapshot when its manifest is missing.
- Donor scripts verify the selected .NET SDK. The PowerShell build driver skips profiles and handles execution-policy restrictions.
- macOS packaging handles empty arrays on Bash 3.2 and treats icon conversion as optional.
- Linux desktop entries include searchable names and keywords, and installer branding uses the current Optimum logo.

## Downloads

The [v0.3.18 release](https://github.com/StratumServer/Optimum/releases/tag/v0.3.18) includes Windows and Linux installers, macOS installers for Apple Silicon and Intel, plus Linux x64 and Windows x64 overlay archives. Each overlay has a matching `optimum-manifest-<rid>.json` manifest with archive and file hashes. RiftLauncher PR #559 proposes support for selecting and validating these per-platform assets.

## Validation

- Optimum.Tests: 747 passed, 34 skipped.
- Optimum.Launcher.Tests: 21 passed.
- Optimum.Cli.Tests: 24 passed.
- Optimum.Bootstrap.Core.Tests: 154 passed.
- Optimum.Installer.Tests: 78 passed.
- Installer packages built on Windows, Linux, and macOS. Overlay builds and publication passed on Linux and Windows.
- The published overlays were checked against their manifests, including RID, Optimum version, Vintage Story version, archive size, SHA-256, and every listed file hash.

Windows installers are not code-signed with an EV certificate, so SmartScreen may warn on first run. macOS packages are not notarized, so Gatekeeper may warn.
