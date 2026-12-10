# Features

This page covers the optimizations, diagnostics, and fixes shipped in Optimum v0.4.8 for Vintage Story 1.22.7. Actual gains depend on your hardware, view distance, and mod list. Settings that can trade visual detail for lower GPU or CPU load note the tradeoff in [[Settings]].

Optimum patches copies of the game assemblies using Cecil engine transplants, API patch rules, and runtime donor manifests. Since v0.4.7, runtime patches for `VSEssentials.dll` and `VSSurvivalMod.dll` ship across Windows, Linux, and macOS.

## In-Game Profiler

Optimum ships a zero-overhead-when-closed in-game profiler (introduced in v0.4.6). Open it from **Settings -> Optimum -> Open Profiler** or with `.optimum profiler` in chat to view a compact HUD overlay with a 240-frame sparkline, inspect GPU and CPU timing across all ten render stages, track GC allocations and lock contention, inspect chunk `MeshDataPool` usage, or export Perfetto traces (`trace.perfetto.json.gz`, `summary.json`, `report.md`) to `Logs/OptimumProfiler/`. See [[Profiler]] for the full guide.

## GUI Rendering (Skia GPU and Managed Cairo)

Optimum replaces the hot GUI composition path with a managed `cairo-sharp.dll` wrapper supporting three selectable backends in **Settings -> Optimum -> GUI Render Backend**:

- **Skia GPU (`skia-gpu`, default):** hardware-accelerated GUI composition with automatic per-element fallback, a live OpenGL probe, and automatic downgrade to Skia CPU or Cairo if a driver fails.
- **Skia CPU (`skia-cpu`):** Skia software rasterization fallback.
- **Cairo (`cairo`):** legacy native libcairo rendering.

Key GUI improvements across 0.4.x include smooth linear minification on scaled UI textures (such as the main menu banner), Windows GDI font matching so custom body fonts resolve accurately, crisp transparent dialog text and stack-number anti-aliasing matching vanilla, cached GUI patterns that refresh on GUI scale changes, safe cross-thread surface handoff and exact managed-to-libcairo context migration, removal of periodic HUD and radar frame spikes under Skia GPU, and history compaction for surfaces that redraw in place (preventing progressive slowdown in mods like Frontier's Map while panning).

## Chunk Streaming, Meshing, and Visibility

- **Multi-Worker Chunk Tessellation:** chunk meshes build across multiple background worker threads (auto-sized from CPU core count, configurable via `MultiWorkerTesselation` and `TesselationWorkers`) with dynamic backlog pacing and nearby-first upload prioritization.
- **Persistent Coherent SSBO Uploads:** terrain SSBO chunk uploads write directly into persistently mapped GPU buffers (`GL_ARB_buffer_storage`) when supported instead of stalling the driver with synchronous `GL.BufferSubData` calls, with automatic fallback on unsupported drivers.
- **BFS Chunk Visibility Culling:** replaces vanilla's per-shell raycast visibility walk with a conservative breadth-first flood fill over the per-chunk face-connectivity graph (around 5x to 6.5x faster per walk with comparable visible chunk counts).
- **SIMD Frustum Culling:** accelerates chunk mesh pool and model frustum tests with hardware SIMD vectors (AVX2 / ARM NEON).
- **MeshPart Pool & Trimmed Mesh Copies:** recycles per-chunk `CustomMeshDataPart` buffers through per-worker pools with bounded main-thread reclamation (~88% less per-chunk finalize allocation), locks each neighbor chunk once instead of twice during border copying (`54 -> 27` locks per chunk), and copies chunk mesh custom data at its used size rather than full capacity.
- **Zero-Alloc Chunk Lighting:** `ChunkIlluminator` light propagation and sunlight floods reuse pooled scratch buffers and packed coordinates instead of allocating per block update.
- **Smart Chunk Culling:** scales the occlusion-culling engagement threshold with view distance instead of vanilla's fixed 100-chunk floor, so culling works at low view distances too.
- **Smooth Chunk Exploration (Adaptive Radius, opt-in):** paces how fast the integrated server sends chunks while flying fast so the generation queue stays bounded, then restores full radius as the queue drains. Coordinates automatically with Komet's `JoinPacer` via `vsmod-interop/1` and KAPI 1.0.
- **Optional Advanced Meshing & Draw Paths:** `IndirectDraw` (`glMultiDrawElementsIndirect` on OpenGL 4.3+), `FrontToBackChunkSort`, `ChunkFaceBucketCull`, and `GreedyMesh` (vectorized pre-scan and bit-packed slice merging) are available in `ModConfig/optimum.json` (off by default).

## World Generation, Loading, and Saves

- **Faster Terrain Generation:** `GenTerra` octave reuse, layer merging, height bounds, and thread-local `ColumnNoise` buffers ship in runtime builds, cutting per-column terrain generation time by 20% to 41% vs. vanilla across release benchmarks with full support for tall custom worlds.
- **Parallel SQLite Chunk Read Pool & Deserialization:** fans singleplayer chunk column `SELECT` queries across a read-only WAL SQLite connection pool (`ChunkReadPoolEnabled`, `ChunkReadPoolWorkers`) and deserializes chunk layers in parallel (`ChunkDeserializeParallel`).
- **Budgeted Launch and Main-Thread Tasks:** drains multiple startup launch tasks per frame within `LaunchTaskBudgetMs` (default 12 ms) and budgets in-world `MainThreadTasks` (`MainThreadTaskBudgetMs`, default 4 ms, scaling up under deep backlogs) while keeping strict FIFO order.
- **Faster Modded JSON Patching and Config Loading:** caches wildcard prefix matches, reuses UTF-8 serialization buffers, and removes per-match allocations in `ModJsonPatchLoader`, `RegistryObjectType.WildCardMatch` / `loadInherits`, and `TreeGenBranch` / `TreeGenTrunk` while keeping local variable slot layout compatible with mod transpilers such as InsanityLib.
- **Faster Inventory & Crafting:** lazy inventory mesh tessellation and bounded background lookahead speed up world join and creative inventory opening; creative inventory search runs more than 2x faster than vanilla; 3x3 crafting grid deduplication checks recipes once per mouse drag step instead of once per slot while keeping mod hooks intact.
- **Faster World Saves & DB Maintenance:** span-based codecs and pooled serialization slabs eliminate per-BlockEntity save allocations; `/db prune` and `/db backuppartial` run batched SQLite operations without full protobuf deserialization.

## Rendering, Shadows, and Upscaling

- **FSR 1.0 Upscaling (EASU + RCAS):** renders the 3D world at Quality (0.85x), Balanced (0.77x), or Performance (0.67x) resolution, upscales with Edge-Adaptive Spatial Upsampling, and sharpens with configurable RCAS sharpness (0% to 100%, default 20%). Rebuilds framebuffers live without a restart. Native (1.0x) bypasses FSR completely and preserves vanilla's own sub-100% Resolution slider.
- **Dynamic Render Scale (opt-in):** adjusts world resolution between quantized FSR tiers using non-blocking `GL_TIMESTAMP` queries to hold a target FPS (`DynamicRenderScale` in `optimum.json`, default off).
- **Far Shadow Map Reuse:** skips rebuilding distant shadow cascades when the sun and nearby scene have not changed, invalidating only on real scene changes and standing down when flying across new terrain or when shadow mods conflict.
- **Entity Shadow Distance Culling & Far Vegetation Skip:** skips entity shadows past a configurable distance (default 80 blocks) and omits vegetation (`BlendNoCull`) from the far shadow cascade.
- **Lighter Post-Processing & SSAO:** reconstructs SSAO positions from depth (`SsaoDepthPosition`), trims redundant bloom and ambient occlusion blur lookups, and offers an opt-in 100-sample cap for god-rays (`Cap God-Rays Samples`, default off; vanilla uses 180).
- **Chiseled Block LOD & Shadow LOD:** uses the engine's native LOD system to render distant chiseled blocks (past 64 blocks by default) as simplified solid geometry in both the main pass and shadow depth pass, cutting distant chiseled vertex counts up to 83x in heavy microblock builds while respecting `canChisel = false` blocks such as VS Roofing.
- **Dynamic Light Radius Scaling & Scan Reuse:** scales held-item light search radius with view distance (35 to 60 blocks instead of vanilla's fixed 120) and reuses the previous frame's dynamic light scan while standing still (refreshing on movement or at most every 15 frames).
- **Entity Render Pre-Cull, Light Batching, and Shader State Cache:** skips out-of-range entities before matrix setup, resolves visible entity chunk light samples in one batched pass per chunk segment with zero allocation, shares `viewMatrix` / `waterWaveCounter` uniforms and animation UBO lookups across compatible entity draws, and reuses `entity.IsRendered` for name-tag frustum checks.
- **Base & Item Rendering Cuts:** settled open doors, gates, trapdoors, and cabinet doors bake into static chunk meshes with zero animated draw calls (`BakeOpenDoors`); cold empty firepits pause idle client renderers and server ticks (`FirepitIdleRenderer`, `FirepitIdleServerTick`) while keeping crucibles and modded cookware visible; `ItemRenderInfo` reuses a per-render-thread scratch object in GUI slots; watering cans, sign posts, querns, potted plants, and rope/cloth renderers share meshes and avoid per-frame allocations.
- **Trader / Villager Re-Tessellation Stutter Controls:** `EntityTesselationFrameBudget` (default 2 per frame) spreads dressed-NPC re-tessellations across frames, with optional `EntityOutfitShapeCache`, `EntityOutfitAnimatorCache`, and `EntityOutfitTexturePrewarm` in `ModConfig/optimum.json`.

## World Map

- **Map Page Cache:** groups map chunks into 8x8 pages (256x256 pixels), persists them on disk under `ModData/optimum-map/{world-id}/` with background reads and writes so map I/O never stalls the main thread, coalesces dirty tile uploads into a 128-layer `GL_TEXTURE_2D_ARRAY`, and draws the visible map in one instanced call. Compresses pages to BC7 Mode 6 (64 KB vs. 256 KB) when the GPU exposes `GL_ARB_texture_compression_bptc`, and eliminates the once-per-second stutter when mods recreate many map icons.
- **Map Terrain Pre-Generation (opt-in):** setting `MapPageCachePregen` to `true` fills unexplored chunks in the viewport with desaturated approximate terrain shaded from climate/ocean/forest maps and `GenTerra` noise on the background map thread. Real explored terrain always takes priority.

## Frame Timing, Gameplay Systems, and Audio

- **Precise Frame Pacing:** replaces vanilla's coarse `Thread.Sleep(1)` limiter with a three-stage sleep/yield/spin loop (gating the spin tail to CPUs with more than 5 cores and using `timeBeginPeriod(1)` on Windows).
- **Background FPS Limiter:** caps the client to 30 FPS when unfocused, with a 300 ms focus debounce so loading screens and quick alt-tabs do not false-trigger it.
- **Lighter Gameplay & Server Simulation:** slices random block ticks across 8 sub-passes (`RandomTickSlice`) to flatten tick spikes; ships runtime optimizations for animal AI (`AiTaskManager`, phased `AiTaskSeekFoodAndEat`), pooled `EntityPartitioning`, `BlockEntityBarrel` recipe caching, `PathfindingAsync` main-thread batching, `BlockAnvil` and `BlockShelf` interaction caches, `Handbook` lookup caches and `GuiElementFlatList` viewport culling, repulsion distance gating (default 64 blocks), distance-first animation checks, and animated block LOD with a 256-animator frame budget.
- **Weather & Particles:** caches wind lookups for 4 frames, caches rain heightmaps and pools rain-distance searches, caps classic cloud view distance at 512 blocks, and skips particle emitters beyond 48 blocks.
- **Audio & Memory:** identical sound effects share a single OpenAL buffer instead of duplicating decoded audio in RAM, finished music tracks free their decoded buffers promptly, ambient sound updates skip while stationary, flight sound skips sub-1% volume deltas, and OpenAL sources and buffers clean up properly on exit.

## Memory, GC, and Runtime Polish

- **Lower RAM Footprint:** keeps .NET 10 dynamic heap sizing tuned for 8 GB systems, pools repeated 3D shape strings, compresses `ServerAssets` once (`CompactServerAssets`), skips JSON `LineInfo` annotations in Aggressive RAM mode (`IgnoreJsonLineInfo`), reuses common `NatFloat` packets (`ReuseCommonNatFloat`), reclaims finalized OpenGL resources on a bounded queue (`GlFinalizerReclaim`), and replaces ten high-contention render locks with .NET `System.Threading.Lock`.
- **Hot-Path Hygiene:** adds `[MethodImpl(AggressiveInlining)]` to thirteen `Mat4f` operations, reuses `BlockPos` across particle ticks, uses case-insensitive animation dictionary lookups, and automatically migrates legacy `clientsettings.json` files to `allowSSBOs: true` on OpenGL 4.3+ hardware (excluding macOS and Intel Arc).
- **Native UserFeedback Integration:** exposes a **Send Optimum Feedback** button in the Optimum settings tab when the `UserFeedback` mod is enabled and attaches sanitized, path-free Optimum config and diagnostic state to reports.

## Shader Optimizations

Optimum overlays modified GLSL shaders into `assets/game/shaders/` inside its own install folder (never modifying vanilla):

- `chunkshadowmap.fsh`: raises alpha discard threshold from 0.02 to 0.15.
- `cloudvolumetric.fsh`: caps volumetric cloud march steps at 100 (vanilla: 200).
- `chunkliquid.fsh`: uses a 3x3 water/lava foam depth grid instead of 5x5 (9 reads vs. 25).
- `godrays.fsh`: supports the opt-in 100-sample cap (`GodRaysSampleCap`, default off so vanilla's 180-sample output is preserved unless enabled).
- `ssao.fsh` and G-buffer fragment shaders: support depth-based position reconstruction (`SsaoDepthPosition`).
- `fsr-easu.*`, `fsr-rcas.*`, `final.fsh`, `optimum-map.*`: power FSR 1.0 upscaling and the instanced Map Page Cache.

## Selected Bugfixes

- **Main-Thread Atlas Mipmaps:** keeps texture atlas mipmap generation on the main OpenGL thread, preventing Windows crashes and missing/blurry mipmaps when vanilla's "Faster startup" option is enabled.
- **Cold Firepit Crucibles & Modded Cookware (v0.4.8):** keeps crucibles and modded cookware visible on cold firepits instead of hiding them below 50 C.
- **Hot Crucible Glow Curve (v0.4.5):** routes crucible incandescence through `RgbaGlowIn` on the vanilla heat curve so hot crucibles do not turn black on Nvidia drivers or flat bright yellow too early.
- **InsanityLib & Mod Transpiler Compatibility (v0.4.8):** keeps `ModJsonPatchLoader.ApplyPatches` local variable slots aligned with vanilla so mods like InsanityLib load alongside fast JSON patching.
- **Broken Handbook Page Isolation (v0.4.7):** skips a single failing handbook page instead of losing the entire handbook.
- **Modded Item Icons & Shader Slot Limit (v0.4.5):** fixes missing/black item icons on heavily modded servers and raises the shader slot limit for mods like Doden's Landscapes.
- **Extra-Dimension Occlusion Culling (v0.4.5):** fixes invisible chunks in extra dimensions when occlusion culling is enabled.
- **Loading-Screen Resize & Safe Signal Exit (v0.4.6):** prevents crashes when resizing the window during startup and routes external close signals to the main thread so singleplayer worlds finish saving before exit.
- **Mouse Wheel at Low Sensitivity (#9710):** preserves floating-point scroll deltas instead of truncating to `int`.
- **Creative Search Cache & SVG Reload Containment:** prevents a null collectible code from crashing the creative search render thread, and reloads unloaded SVG texture assets so waypoint icon packs stay intact.
- **Prospecting Pick Node Search:** lazily initializes injected fields so Node Search Mode reports ore counts and "no ore nearby" properly.
