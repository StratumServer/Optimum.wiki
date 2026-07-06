# Optimum

Optimum is a client-side fork of Vintage Story that applies compile-time performance patches to the engine. It decompiles the official client, modifies the source, and recompiles optimized DLLs. No Harmony. No runtime patching. The engine itself runs faster.

Players connect to any server without any server-side component. Worlds, accounts, and mods carry over unchanged.

## Current Release

Optimum v0.2.3 targets Vintage Story 1.22.3.

- Windows installer accepts `innounp` exit codes when extraction produced `Vintagestory.exe`.
- Release packages ship the Cecil-patched engine DLL, including the Eco Machina chunk tesselation compatibility fix.
- Waypoint icon rendering reloads stale SVG assets and avoids crashes after texture asset unloads.
- OptiTime needs disabling when it conflicts. Removing it from the Mods folder works.

## Pages

- [[Installation]]
- [[Features]]
- [[Settings]]
- [[Building from Source]]
- [[Packaging]]
- [[Compatibility]]
- [[Legal]]
- [[FAQ]]
