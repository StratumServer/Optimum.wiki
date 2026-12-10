# Optimum v0.4.8

Optimum v0.4.8 targets Vintage Story 1.22.7. It builds on the 0.4.x series (multi-worker chunk tessellation, Skia GPU GUI rendering, the opt-in in-game profiler, faster terrain generation, runtime-patched official mods on Linux and macOS, and persistent SSBO uploads) with targeted compatibility and stability fixes for v0.4.7.

For detailed benchmarks and per-version changelogs across v0.4.0 through v0.4.8, see [GitHub Releases](https://github.com/StratumServer/Optimum/releases).

## What's Fixed in v0.4.8

- **InsanityLib loads again (#870):** On v0.4.7, InsanityLib threw an `InvalidProgramException` during startup in `ModJsonPatchLoader.ApplyPatches`, breaking mods that rely on its `mod://` and config patch conditions. v0.4.8 keeps the faster JSON patch loader while restoring the local variable slot layout InsanityLib's Harmony transpiler expects.
- **Komet runs at full speed alongside Optimum (#868):** Komet's "Skip deep chunks" (`DeepCulling`) rebuilt deep underground chunks in a loop under Optimum (about 2,800 rebuilds every 10 seconds in a static scene). Optimum now holds `DeepCulling` off through Komet's KAPI 1.0 bridge automatically, alongside its existing holds for `FarShadowReuse` and `MeshRecycle`. No manual `ModConfig/komet.json` edits are needed.
- **Crucibles and modded cookware stay visible on cold firepits (#864):** Crucibles and cookware from mods such as Crucibulum and A Culinary Artillery no longer disappear when a firepit cools below 50 C.
- **In-place GUI maps stay fast (#867):** GUI surfaces that clear and redraw in place, such as Frontier's Map while panning, now compact their managed Cairo recording history instead of slowing down and allocating more memory the longer the map stays open.
- **Windows installer cleanup and UTF-8 output (#865):** Closing the Windows installer mid-build stops its child build processes, retries locked workspace folders instead of failing immediately, and decodes redirected console output as UTF-8.

## Major 0.4.x Highlights Since v0.3.18

If you are upgrading from the 0.3.x series, the 0.4.x releases also added:

- **Opt-in in-game profiler (v0.4.6):** live HUD overlay, 5-tab GPU/CPU/GC/World window, and asynchronous Perfetto bundle exports with zero overhead when closed. See [[Profiler]].
- **Skia GPU GUI backend (v0.4.x):** hardware-accelerated GUI composition (`skia-gpu`, `skia-cpu`, or legacy `cairo`), Windows GDI font matching, crisp transparent text and stack numbers, and smooth linear UI minification.
- **Dedicated Optimum settings tab & UserFeedback integration:** moved Optimum controls into their own **Optimum** tab with live mod compatibility status, **Open Profiler**, and **Send Optimum Feedback**.
- **Multi-worker chunk building & persistent SSBO uploads (v0.4.0, v0.4.7):** parallel background tessellation, persistently mapped SSBO chunk uploads (`GL_ARB_buffer_storage`), single-lock chunk border copies, and zero-alloc lighting updates.
- **Faster worldgen, loading, and Linux/macOS runtime parity (v0.4.5, v0.4.7):** `GenTerra` / `ColumnNoise` terrain generation speedups, budgeted launch and main-thread tasks, fast JSON patch / wildcard / treegen loading, and runtime-patched `VSEssentials.dll` and `VSSurvivalMod.dll` across Windows, Linux, and macOS.
- **Broader mod and shader pack support (v0.4.5 to v0.4.8):** Komet KAPI 1.0 integration (OpenGL and Vulkan), OptiTime 1.5.18+ coexistence, and compatibility fixes for Coriaender Shaders, Ancestral Bliss Shaders, SheyderMod 2.1.1, BetterEntityInteraction 1.0.5, Toolsmith, and Doden's Landscapes.
- **In-place updates & release verification:** main-menu `Update to v<version>` for RiftLauncher / `optimum patch` installs, pinned official client SHA-256 verification, and SHA-256 checksum plus VirusTotal tables on every release.

## Downloads and Validation

Download installers, RiftLauncher overlays, and view the SHA-256 checksums and VirusTotal scan reports on the [v0.4.8 GitHub release page](https://github.com/StratumServer/Optimum/releases/tag/v0.4.8).

Validation for v0.4.8 passed all six test suites (`Optimum.Tests`: 3,350 passed, 15 skipped; `Optimum.Launcher.Tests`: 127; `Optimum.Bootstrap.Core.Tests`: 333; `Optimum.Installer.Tests`: 118; `Optimum.Update.Tests`: 97; `Optimum.Cli.Tests`: 38) plus full patch, shader, and compatibility checks.
