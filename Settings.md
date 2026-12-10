# Settings

Optimum adds a dedicated **Optimum** tab to the Vintage Story settings menu (accessible from both the main menu and in-game). Changes made in the tab save immediately to `ModConfig/optimum.json` in your Vintage Story data path.

Advanced and diagnostic options that do not have a UI control live in `ModConfig/optimum.json`. The client loads that file once at startup, so restart the game after editing it by hand. Removing Optimum and running vanilla ignores the file.

## Optimum Settings Tab

### Graphics Column

| Setting | Control | Options / Range | Default | What it controls |
|---|---|---|---|---|
| Render Scale (FSR) | Dropdown | Native (1.0x), Quality (0.85x), Balanced (0.77x), Performance (0.67x) | Native (1.0x) | Renders the world at reduced resolution and upscales with AMD FSR 1.0 (EASU + RCAS). Rebuilds framebuffers live with no restart. Native bypasses FSR completely. |
| FSR Sharpness | Slider | 0% to 100% (step 5%) | 20% | Adjusts FSR RCAS contrast-adaptive sharpening. Higher values sharpen edges; lower values reduce ringing. |
| Cap God-Rays Samples | Switch | ON / OFF | OFF | Limits the god-rays post-process to 100 texture samples instead of vanilla's 180. |
| Shadow Distance | Slider | 20 to 200 blocks (step 10) | 80 blocks | Skips entity shadow draws past this distance. |
| Chisel LOD | Switch | ON / OFF | ON | Renders distant chiseled blocks as simplified solid cubes. |
| Chisel LOD Distance | Slider | 48 to 256 blocks (step 16) | 64 blocks | Distance past which chiseled blocks switch to simplified LOD geometry. |

### General Column

| Setting | Control | Options | Default | What it controls |
|---|---|---|---|---|
| Limit Background FPS | Switch | ON / OFF | ON | Caps the client to 30 FPS when the game window loses focus (with a 300 ms debounce). |
| Smooth Chunk Exploration | Switch | ON / OFF | OFF | Paces integrated-server chunk sending during fast flight (`AdaptiveRadius`). Disabled in multiplayer and when view distance is 128 blocks or lower. |
| GUI Render Backend | Dropdown | Skia GPU, Skia CPU, Cairo | Skia GPU | Selects the GUI rendering backend. Skia GPU uses hardware acceleration with automatic per-element fallback and automatically downgrades on backend failure. |

Note: **Merge Block Faces** (Greedy Mesh presets: Off, Balanced, Aggressive) is compiled into every build, but its UI dropdown is only exposed when compiled with `OPTIMUM_GREEDY_MESH`. You can still configure it directly in `ModConfig/optimum.json`.

### Compatibility Status and Action Buttons

Below the two columns, the Optimum tab displays:

- **Mod Compatibility Status:** lists any Optimum features automatically paused by the launcher's shader and render-hook scanner (`.optimum/shader-compatibility.json`), grouped by the mod causing the conflict. Hover a row for technical details. Your saved preferences stay intact and re-enable once the conflicting mod is removed.
- **Send Optimum Feedback** (in-game, when the `UserFeedback` mod is enabled): opens the UserFeedback panel pre-selected for Optimum with sanitized Optimum config and diagnostics attached.
- **Open Profiler** (in-game): opens the opt-in Optimum Integrated Profiler window. See [[Profiler]].

## In-Game Chat Commands

All runtime diagnostic commands live under `.optimum`:

| Command | Description |
|---|---|
| `.optimum status` | Print all active Optimum toggles, ecosystem mod guards, interop state, circuit breakers, and diagnostic counters |
| `.optimum reset` | Reset all Optimum diagnostic counters and circuit breakers |
| `.optimum stutterwatch [thresholdMs]` | Toggle per-frame stutter logging to `Logs/client-main.txt` for frames at or above `thresholdMs` (default 25 ms) |
| `.optimum profiler [ui\|hud\|record [seconds]\|snapshot\|glcounters\|off]` | Control the opt-in in-game profiler and Perfetto exports (see [[Profiler]]) |
| `.optimum chisel lodstats` / `lodreset` / `dumpmesh` | Show or reset chisel LOD counters, or export chisel meshes from the current chunk |
| `.optimum chunk renderstats` / `renderreset` | Show or reset chunk draw-call, pool, and frustum-cull counters |
| `.optimum chunk uploadstats` / `uploadreset` | Show or reset chunk upload byte, time, and call counters |
| `.optimum chunk dumpblocks` | Export block data from the current chunk for offline meshing tests |
| `.optimum worldgen passstats` / `passreset` | Show or reset per-pass worldgen timing counters |
| `.optimum greedy stats` / `reset` | Show or reset greedy meshing counters |

## `ModConfig/optimum.json` Reference

Every persisted setting in `ModConfig/optimum.json` is listed below with its shipped default. When Optimum parses the file cleanly, it writes back the full schema with clamped values so new keys appear automatically.

### Rendering, Shadows, and Upscaling

| Key | Default | Description |
|---|---|---|
| `RenderScale` | `1.0` | FSR world render scale (clamped 0.5 to 1.0) |
| `FsrSharpness` | `0.2` | FSR RCAS sharpness (clamped 0.0 to 1.0) |
| `DynamicRenderScale` | `false` | Dynamically step render scale between FSR tiers to hold target FPS |
| `DynamicRenderScaleTargetFps` | `60` | Target FPS for dynamic render scale |
| `DynamicRenderScaleMinScale` | `0.67` | Lowest scale dynamic render scale may select (clamped 0.5 to 1.0) |
| `DynamicRenderScaleUpscaler` | `"Auto"` | Upscaler selection for dynamic render scale |
| `GodRaysSampleCap` | `false` | Cap god-rays post-process at 100 samples instead of 180 |
| `SsaoDepthPosition` | `true` | Reconstruct SSAO view-space position from depth |
| `EntityShadowCull` | `true` | Skip entity shadows beyond `ShadowCullDistance` |
| `ShadowCullDistance` | `80` | Entity shadow cutoff in blocks |
| `ShadowFarVegetation` | `true` | Skip vegetation (`BlendNoCull`) in the far shadow cascade |
| `ShadowFarReuse` | `true` | Reuse distant shadow maps while sun and scene stay unchanged |
| `DynamicLightScale` | `true` | Scale held-item dynamic light search radius with view distance |
| `DynamicLightCache` | `true` | Reuse dynamic-light entity scans while stationary (max 15 frames) |
| `EntityLightBatch` | `true` | Batch visible entity chunk-light lookups per chunk segment |
| `EntityShaderStateCache` | `true` | Share view/water uniforms and animation UBO lookups per pass |
| `ChiselLod` | `true` | Render distant chiseled blocks as simplified solid geometry |
| `ChiselLodDistance` | `64` | Chisel LOD distance in blocks (minimum 48) |
| `OcclusionCullingScale` | `true` | Scale occlusion-culling chunk threshold with view distance |
| `BfsChunkVisibility` | `true` | Use breadth-first face-connectivity walk instead of vanilla raycast |
| `SimdCulling` | `true` | Use AVX2 / ARM NEON SIMD frustum culling when supported |
| `IndirectDraw` | `false` | Use `glMultiDrawElementsIndirect` chunk submission (OpenGL 4.3+, opt-in) |
| `FrontToBackChunkSort` | `false` | Sort opaque terrain chunks front-to-back (opt-in) |
| `ChunkFaceBucketCull` | `false` | Bucket chunk faces for directional culling (opt-in) |
| `GreedyMeshEnabled` | `false` | Merge coplanar identical block faces into larger tiled quads (opt-in) |
| `GreedyMeshMaxMergeWidth` | `8` | Max greedy merge width in blocks (clamped 1 to 8) |
| `GreedyMeshMaxMergeHeight` | `8` | Max greedy merge height in blocks (clamped 1 to 8) |
| `GreedyMeshLightTolerance` | `0` | Light quantization tolerance for greedy merges (clamped 0 to 4; 0 = exact) |
| `GreedyMeshFarDistance` | `0` | Horizontal distance (blocks) past which greedy mesh merges aggressively (0 = off) |
| `GreedyMeshTextureGrad` | `true` | Use `textureGrad()` in merged quads to avoid mip seams at tile boundaries |

### GUI and World Map

| Key | Default | Description |
|---|---|---|
| `GuiRenderBackend` | `"skia-gpu"` | Active GUI backend: `"skia-gpu"`, `"skia-cpu"`, or `"cairo"` |
| `GuiGpuRenderEnabled` | `true` | Legacy mirror flag synced with `GuiRenderBackend` |
| `MapPageCache` | `true` | Enable 8x8-chunk GPU texture-array world map cache |
| `MapPageCacheMaxLayers` | `128` | GPU texture-array layer count (clamped 16 to 512) |
| `MapPageCacheBc7` | `true` | Use BC7 Mode 6 compression when `GL_ARB_texture_compression_bptc` is available |
| `MapPageCachePregen` | `false` | Fill unexplored map chunks with desaturated approximate terrain (opt-in) |

### Chunk Streaming, Worldgen, and Loading

| Key | Default | Description |
|---|---|---|
| `MultiWorkerTesselation` | `true` | Build chunk meshes across multiple worker threads |
| `TesselationWorkers` | `0` | Explicit tessellation worker count (`0` = auto, or clamped 1 to 8) |
| `ChunkReadPoolEnabled` | `true` | Enable parallel read-only WAL SQLite pool for chunk loading |
| `ChunkReadPoolWorkers` | `4` | Max read-only SQLite connections in the chunk read pool (clamped 1 to 8) |
| `ChunkDeserializeParallel` | `true` | Parallelize chunk deserialization after reading raw bytes |
| `ChunkDeserializeParallelMinY` | `4` | Minimum chunk map Y height for parallel deserialization (clamped 2 to 64) |
| `WorldgenWorkerPolicy` | `"auto"` | Worldgen threading policy: `"auto"`, `"serial"`, `"1"`, `"2"`, or `"3"` |
| `WorldgenWorkStealing` | `false` | Experimental worldgen work stealing (kept off by default) |
| `AdaptiveRadius` | `false` | Enable Smooth Chunk Exploration radius pacing in singleplayer |
| `AdaptiveRadiusFloor` | `4` | Lowest effective chunk radius when pacing (clamped 1 to 48) |
| `AdaptiveRadiusHighThreshold` | `60` | Smoothed queue depth above which radius shrinks |
| `AdaptiveRadiusLowThreshold` | `20` | Smoothed queue depth below which radius recovers |
| `LaunchTaskBudgetEnabled` | `true` | Drain multiple startup launch tasks per frame within budget |
| `LaunchTaskBudgetMs` | `12` | Per-frame launch task time budget in ms (clamped 1 to 500) |
| `MainThreadTaskBudgetEnabled` | `true` | Budget in-world `MainThreadTasks` per frame in strict FIFO order |
| `MainThreadTaskBudgetMs` | `4` | Per-frame in-world task budget in ms (clamped 1 to 100; scales 2x/4x under deep backlogs) |
| `ShaderPreprocessParallel` | `true` | Preprocess shader assets off the main thread before GL compilation |
| `LazyInventoryMeshes` | `true` | Tessellate inventory block/item meshes on first access |
| `LazyInventoryMeshPrep` | `true` | Prepare visible and lookahead inventory meshes in parallel batches |

When troubleshooting slow or unusual singleplayer chunk loading, test changing `ChunkReadPoolEnabled`, `ChunkReadPoolWorkers`, `ChunkDeserializeParallel`, and `ChunkDeserializeParallelMinY` one at a time with a full client restart between tests.

### Frame Timing, Entities, Bases, and Audio

| Key | Default | Description |
|---|---|---|
| `BackgroundFpsLimit` | `true` | Cap unfocused window to 30 FPS |
| `PreciseFramePacing` | `true` | Three-stage sleep/yield/spin frame limiter |
| `RepulsionGate` | `true` | Skip client entity repulsion physics beyond `RepulsionDistance` |
| `RepulsionDistance` | `64` | Entity repulsion cutoff in blocks |
| `AnimBlockLod` | `true` | Reduce tick rate for distant animated block entities |
| `AnimBlockLodFrameBudget` | `256` | Hard cap on animated block updates per frame (`0` disables the cap) |
| `WeatherWindThrottle` | `true` | Cache wind speed lookups for 4 frames |
| `ParticleDistanceGate` | `true` | Skip particle emitters beyond 48 blocks |
| `RandomTickSlice` | `true` | Spread random block ticks across 8 sub-passes |
| `BakeOpenDoors` | `true` | Bake settled open doors, gates, and trapdoors into static chunk meshes |
| `FirepitIdleRenderer` | `true` | Skip idle firepit content renderers when empty or static cold clay pot |
| `FirepitIdleServerTick` | `true` | Pause server ticks on cold, empty, ambient-temperature firepits |
| `EntityTesselationFrameBudget` | `2` | Cap dressed-NPC re-tessellations per frame (`0` disables the cap) |
| `EntityOutfitShapeCache` | `false` | Cache assembled dressed-humanoid outfit shapes (opt-in) |
| `EntityOutfitAnimatorCache` | `false` | Cache dressed-humanoid animators by outfit signature (opt-in) |
| `EntityOutfitTexturePrewarm` | `false` | Prewarm outfit variant textures during loading screen (opt-in) |

### Memory, Runtime, and Compatibility

| Key | Default | Description |
|---|---|---|
| `MeshPartPool` | `true` | Pool per-chunk `CustomMeshDataPart` buffers |
| `MeshPoolReclaim` | `true` | Reclaim unused chunk `MeshDataPool` memory |
| `ItemRenderInfoReuse` | `true` | Reuse per-render-thread `ItemRenderInfo` scratch in GUI item slots |
| `GlFinalizerReclaim` | `true` | Reclaim finalized OpenGL handles through a bounded queue |
| `IgnoreJsonLineInfo` | `true` | Skip Newtonsoft.Json `LineInfo` allocations in Aggressive RAM mode when DeveloperMode is off |
| `CompactServerAssets` | `true` | Serialize and compress `ServerAssets` once and release retained trees |
| `ReuseCommonNatFloat` | `true` | Reuse common `NatFloat` sound and packet instances |
| `LegacySsboMigration` | `true` | One-time migration to enable `allowSSBOs` on legacy `clientsettings.json` (OpenGL 4.3+, skips macOS and Intel Arc) |
| `LegacySsboMigrated` | `false` | Tracks whether the one-time SSBO migration already ran |
| `KometGuard` | `true` | Keep Optimum's Komet KAPI holds, Vulkan yield, and MDI/SIMD render-path guards active when Komet is detected |
