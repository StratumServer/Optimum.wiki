# Compatibility

## Server Compatibility

Optimum is client-only. It connects to any Vintage Story server running the matching game version (1.22.7) without modifying the server. From the server's side, Optimum behaves like a standard Vintage Story client.

## Version Matching

Each Optimum release targets one Vintage Story version. Optimum v0.4.8 targets Vintage Story 1.22.7. Connecting a 1.22.7 client to a 1.22.2 or 1.23.x server fails at the version handshake, same as vanilla.

When Optimum or Vintage Story updates, the launcher detects the DLL hash mismatch, clears its patch cache, and re-patches automatically on the next launch. If a game update breaks a patch target, the launcher prints the failure, restores built-in vanilla mods, logs `Launch aborted` to `Logs/optimum-launcher.log`, and exits before starting a half-patched client.

## Automatic Shader and Render-Hook Compatibility Scanner

Before loading the game, `Optimum.Launcher` runs a metadata-only scan over your `Mods/` folders and writes `<DataPath>/.optimum/shader-compatibility.json`. It never loads mod assemblies and never modifies or replaces third-party shaders.

When a mod overrides stock shaders or hooks render stages that collide with an optional Optimum feature, Optimum pauses only the overlapping feature while keeping your saved preference intact. The guarded features are `GreedyMesh`, `RenderScale`, `GodRaysSampleCap`, `EntityLightBatch`, `EntityShaderStateCache`, `Oit`, `MapPageCache`, `ShaderPreprocessParallel`, and `SsaoDepthPosition`. Open **Settings -> Optimum** to see which mod paused which feature, and hover any line for technical details.

## Performance Ecosystem Mods

Optimum actively detects other performance mods in the Vintage Story ecosystem (`OptimumCompatibilityGuard`):

| Mod | Status | Details |
|---|---|---|
| Komet | **Coordinates via KAPI 1.0 and `vsmod-interop/1`** | When `KometGuard` is on (default), Optimum connects to Komet's late-bound KAPI 1.0 bridge (`Komet.Core.dll`, zero compile-time dependency) and automatically coordinates overlapping features: it yields Optimum's `AdaptiveRadius` when Komet's `JoinPacer` is active, holds off Komet's `SharpUpscale` (when Optimum FSR/DynamicRenderScale is active on OpenGL), `FarShadowReuse` (when Optimum `ShadowFarReuse` is active on OpenGL), `MeshRecycle` (when `MeshPartPool` is active), and `DeepCulling` (on both OpenGL and Vulkan, preventing an endless deep-chunk rebuild loop under Optimum). When KAPI reports Komet Vulkan is active, Optimum yields its OpenGL-only render passes automatically. Optimum also keeps its MDI/SIMD render-path guard active while Komet is present. |
| OptiTime | **Compatible (1.5.18+)** | OptiTime 1.5.18 and newer check patch targets against vanilla and keep only optimizations Optimum does not provide, so both can stay installed together. Older OptiTime versions (before 1.5.18) can overwrite Optimum code and trigger an update advisory; update to 1.5.18+ or remove the old version. |
| Tungsten | **Compatible** | Server-side optimizations run alongside Optimum without overlap. |
| Synergy | **Compatible** | Client-server sync and network optimizations run alongside Optimum without overlap. |

Run `.optimum status` in chat to inspect detected ecosystem mods, active KAPI holds, and interop state.

## Shader Packs and Graphics Mods

| Mod | Status | Notes |
|---|---|---|
| Coriaender Shaders | **Compatible (v0.4.5+)** | Fixed the `BeforeOIT.OnRenderFrame` startup crash by preserving vanilla OIT IL and shader anchors (#773, #795). |
| Ancestral Bliss Shaders | **Compatible (v0.4.5+)** | Fixed shader patch errors while keeping zero overhead when playing without shader packs (#773). |
| SheyderMod 2.1.1 | **Compatible (v0.4.5+)** | Runs alongside Optimum's shader compatibility scanner without errors. |
| Salty's Immersive Light | **Requires visual test** | Modifies client lighting data without replacing a shader file. Verify lighting and shadows on your setup. |
| Natural Foliage | **Compatible** | Texture-only package in audited releases; does not replace Optimum shader files. |
| Doden's Landscapes | **Compatible (v0.4.5+)** | Raised the shader slot limit so mods registering many custom shaders load without hitting the cap (#768). |

## Gameplay, UI, and Library Mods

Most client-side mods that add items, blocks, recipes, or UI elements through the standard modding API work out of the box.

| Mod | Status | Notes |
|---|---|---|
| UserFeedback | **Native integration (v0.4.5+)** | Adds a **Send Optimum Feedback** button to **Settings -> Optimum** and attaches sanitized, path-free Optimum config and diagnostics (#760). |
| InsanityLib | **Compatible (v0.4.8+)** | `ModJsonPatchLoader.ApplyPatches` preserves vanilla local slot layout for InsanityLib's Harmony transpiler while keeping fast JSON patching (#870). |
| Frontier's Map | **Compatible (v0.4.8+)** | Managed Cairo recorder compacts in-place redraw history so panning stays fast instead of slowing down over time (#867). |
| BetterEntityInteraction 1.0.5 | **Compatible (v0.4.5+)** | Preserves ray-trace selection transpiler anchors (#770). |
| Toolsmith | **Compatible (v0.4.5+)** | Preserves vanilla slot-overlay bounds return layout (#757). |
| Crucibulum / A Culinary Artillery | **Compatible (v0.4.8+)** | Keeps modded cookware and crucibles visible on cold firepits (#864). |
| TerraTag | **Compatible** | Map overlay labels, seam fixes, and mipmaps work as expected. |
| Eco Machina | **Compatible** | Preserves IL local layout in `CalculateVisibleFaces`. |
| VS Roofing | **Compatible** | Chisel LOD respects `canChisel = false`. |
| SmithingPlus | **Compatible** | Creative search cache crash containment protects against null collectible codes. |
| Waypoint icon packs | **Compatible** | SVG asset reload prevents icon loss after texture category unload. |
| Mods using Harmony / MonoMod | **Usually compatible** | Gameplay Harmony patches generally apply without issues. Conflicts can still happen if a Harmony transpiler targets a method whose body Optimum transplanted via Cecil, or if a MonoMod hook loads an old .NET 6 assembly missing from .NET 10. If a mod fails at startup, check `Logs/client-main.txt` and report the mod name and version. |

## Worlds, Saves, and Vanilla Files

Optimum does not change world save formats, world generation outputs (beyond faster execution), or block/item definitions. You can open the same world folder in Optimum and vanilla Vintage Story interchangeably.

Your original Vintage Story installation is never modified. Patched assemblies live under `<DataPath>/.optimum/cache/`, and Optimum settings live in `<DataPath>/ModConfig/optimum.json`, which vanilla ignores.
