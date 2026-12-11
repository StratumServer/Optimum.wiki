# Profiler

Optimum v0.4.6 introduced an opt-in, in-game performance profiler with live GPU and CPU stage timing, memory and lock tracking, world census inspection, and Perfetto trace export.

When the profiler is closed, it has zero overhead. `OptimumProfilerService` keeps no active session, no UI dialogs, no CLR `EventListener`, and no OpenGL queries until you open the window, toggle the HUD, or start a recording. Closing the last active view tears everything down and restores only the switches the profiler turned on.

## Opening and Controlling the Profiler

You can open the profiler window from the in-game settings menu at **Settings -> Optimum -> Open Profiler**, or control every mode from chat with `.optimum profiler`:

| Command | What it does |
|---|---|
| `.optimum profiler` or `.optimum profiler ui` | Open or close the 5-tab profiler window |
| `.optimum profiler hud` | Toggle the compact top-right HUD overlay |
| `.optimum profiler record [seconds]` | Record for 1 to 120 seconds (default 10 s, up to 36,000 frames) and export a bundle automatically |
| `.optimum profiler snapshot` | Export the current rolling 240-frame window while the UI or HUD is active |
| `.optimum profiler glcounters` | Toggle hardware OpenGL `PrimitivesGenerated` and `SamplesPassed` (overdraw) counters |
| `.optimum profiler off` or `.optimum profiler stop` | Close the UI and HUD, stop any active recording, and release all profiler resources |

## Recording a Capture for a Bug Report

Use the chat command with the profiler window closed. The window redraws while it is open, and that drawing time lands in the capture. This matters most when you are reporting low FPS or stutter.

1. Load into the world where the FPS drops and stand in the spot where it is worst. If it depends on where you look (for example, facing a treeline), face that way.
2. Close the profiler window and the HUD if either is open (`.optimum profiler off`).
3. If you are comparing two versions, turn VSync off for the test. With VSync on, a frame that needs 17 ms waits for the next refresh and shows up as 33 ms, which hides how much slower one version is than the other.
4. Type `.optimum profiler record 15` and keep playing normally for 15 seconds. If the drop happens while flying or exploring, do that during the recording.
5. When it finishes, chat shows the folder the bundle was saved to (see [Perfetto Export Bundles](#perfetto-export-bundles)).
6. Attach `report.md`, `summary.json`, and `trace.perfetto.json.gz` from that folder, plus your `Logs` folder in a zip.

To compare versions, record the same spot, view direction, time of day, and weather on each version. The profiler ships with v0.4.6 and later, so v0.4.6 is the oldest version you can record on.

For scripted runs and automated testing, set the `OPTIMUM_PROFILER_SMOKE` environment variable to a comma-separated list of actions (`hud`, `ui`, `glcounters`, `record`, or `record:<seconds>`). Mods and UI hooks can also push the client EventBus event `"optimum:profiler:open"`.

## Lightweight vs. Extended Instrumentation

The profiler runs at two levels so the compact HUD stays as light as possible:

- **HUD only (lightweight):** registers render-stage CPU probes, a non-blocking 4-slot OpenGL timestamp query ring (`GL_TIMESTAMP`, OpenGL 3.3+), and exact .NET GC and lock counters (`GC.GetTotalAllocatedBytes`, `GC.CollectionCount`, `GC.GetTotalPauseDuration`, `Monitor.LockContentionCount`). On OpenGL 4.3+, it also emits `KHR_debug` push/pop groups per render stage so external RenderDoc captures show labeled passes.
- **Window and recordings (extended):** adds an in-process CLR `EventListener` for sampled allocation types (`GCAllocationTick`, roughly one sample per 100 KB across SOH, LOH, and POH) and lock contention durations (`ContentionStop`), reads vanilla's `FrameProfiler` markers to separate FPS-limiter sleep, `SwapBuffers`, and tick/input time, and enables Optimum diagnostic counters and detailed world scans when viewing those tabs or exporting.

## Compact HUD Overlay

`.optimum profiler hud` opens a small, non-focusable overlay in the top-right corner. It redraws at 6 Hz so the overlay itself does not skew measurements.

The HUD displays:

- Average FPS, 1% low FPS, and a color-coded bottleneck verdict badge.
- Mean and P95 frame time, CPU render time, and GPU span time.
- Heap allocation rate (MB/s), Gen0/Gen1/Gen2 collection counts, and all-thread lock contentions per second.
- Active recording progress (`REC`) while a timed capture is running.
- A 240-frame frametime sparkline with 16.6 ms (60 FPS, green) and 33.3 ms (30 FPS, amber) reference lines.

## Profiler Window Tabs

The full window (`.optimum profiler ui` or **Settings -> Optimum -> Open Profiler**) redraws at 4 Hz and provides toolbar buttons for **HUD**, **Overdraw** (`glcounters`), **Record 10s**, **Snapshot**, and **Reset**, plus five tabs:

### Pipeline

Shows side-by-side GPU (green) and CPU (blue) mean millisecond bars across ten contiguous render segments: `Before`, `ShadowFar`, `ShadowNear`, `Opaque`, `OIT`, `PostProc`, `FinalComp`, `Blit/FSR`, `Ortho`, and `Done`, plus `Tick+Swap` for CPU time outside rendering. Because each probe owns time until the next marker that fired, skipped stages fold into their predecessor without losing time. `ShadowFar` is measured between `BeforeEnd` and `ShadowNearStart` without inserting a renderer into the `ShadowFar` stage, so `OptimumShadowFarReuse` keeps its renderer list untouched.

When **Overdraw** (`.optimum profiler glcounters`) is enabled, this tab also displays mean hardware `PrimitivesGenerated` and `SamplesPassed` counts for `ShadowNear`, `Opaque`, `OIT`, and `Ortho`. The `Opaque` counter splits around vanilla `SystemRenderSunMoon`'s occlusion query (render order 999) so the sun query stays intact.

### Optimum

Displays the active Optimum version, the top 12 optimization hit/skip counters with skip percentages, the active `ShadowFar` renderer summary, and subsystem diagnostic summaries.

### GC & Locks

Shows sampled SOH and LOH allocation totals, GC pause percentage, all-thread lock contention count and duration, the top 10 allocating .NET types with their LOH share, and the top 8 vanilla `FrameProfiler` markers sorted by total time.

### World & GPU

Reports the active OpenGL renderer and version, chunk totals (loaded, empty, unpacked, awaiting tessellation, dirty queue, tessellations per second), entity counts (loaded, rendered, shadow-rendered, active animators), shader count and load errors, opened GUIs, per-pass `MeshDataPool` utilization (pool count, used vs. capacity vertices, rendered triangles), and the top BlockEntity types in loaded chunks.

### Record & Export

Shows whether a timed recording is running, lists the three files written to each bundle, and displays the full path of the most recent export. Recordings started from the window include the window's own drawing time; for bug reports, follow [Recording a Capture for a Bug Report](#recording-a-capture-for-a-bug-report).

## Reading the Bottleneck Verdict

The profiler classifies the active window based on where the render thread spends its time:

| Verdict | Meaning |
|---|---|
| `FPS LIMIT` | VSync or the FPS cap is idling at least 25% of frame time while the GPU is below 85% utilization. |
| `GPU-BOUND` | The GPU span fills most of the frame and runs behind CPU submission, or `SwapBuffers` waits with high GPU utilization while uncapped. |
| `PRESENT-BOUND` | Uncapped `SwapBuffers` waits at least 20% of frame time while the GPU itself is mostly idle (compositor, remoting, or driver readback). |
| `GC STALL` | Garbage collection pauses exceed 5% of total frame time. Check the **GC & Locks** tab for top allocating types. |
| `CPU-BOUND` | The main thread dominates the frame. The reason line names the heaviest CPU render stage or `Tick+Input`. |
| `TICK OR SWAP` | Appears in HUD-only mode when time outside rendering dominates; open the full window so `FrameProfiler` can separate game tick from `SwapBuffers`. |
| `WARMING UP` | Not enough frames have been collected yet. |

## Perfetto Export Bundles

Running `.optimum profiler record` or `.optimum profiler snapshot` (or clicking **Record 10s** or **Snapshot** in the window) captures the frame ring and world snapshot, then writes all files on a background worker thread so the game does not hitch. Bundles are saved under your Vintage Story data path at:

```text
Logs/OptimumProfiler/<yyyyMMdd-HHmmss-fff>/
```

Each folder contains three files:

1. `trace.perfetto.json.gz`: compressed Chrome Trace Event Format file. Drag and drop it directly into [ui.perfetto.dev](https://ui.perfetto.dev) to inspect the frame timeline across **Render Thread (CPU)**, **GPU Pipeline (Timestamps)**, and **CLR Runtime (GC & Locks)** tracks, along with `FrameMs`, `GpuSpanMs`, `AllocMBs`, `LoadedChunks`, and `MeshPoolMB` counter tracks. Note that the GPU clock is not synchronized with the CPU clock, so GPU slice durations are exact while their horizontal offset relative to CPU slices is approximate.
2. `summary.json`: machine-readable JSON snapshot containing hardware info, verdict, frame and GPU percentiles (mean, P50, P95, P99, max), wait breakdown, per-stage CPU and GPU means, optional GL hardware counters, GC and sampled allocation types, world census, and `FrameProfiler` markers.
3. `report.md`: concise Markdown summary ready to paste into GitHub issues or bug reports.

## Companion Diagnostics

For targeted hitch logging without keeping the profiler open, run `.optimum stutterwatch [thresholdMs]` (default 25 ms). It writes an Optimum subsystem breakdown to `Logs/client-main.txt` for every frame at or above the threshold. Run `.optimum status` for a full snapshot of all active toggles, ecosystem mod guards, and diagnostic counters.
