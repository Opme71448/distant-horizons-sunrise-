# Technical findings: far terrain on Starling

## Important discovery

The Starling Preview source at commit `40574922ba36e247d4b83073ba3230d9e66ee9fc` already contains a native far-terrain / LOD pipeline. Its source tree includes:

- `crates/sunrise-client-render/src/lod.rs` — bounded voxel-column terrain beyond resident chunks.
- `crates/sunrise-level/src/lod_data.rs` — portable far-terrain columns, spans, tile keys, and zoom aim.
- `crates/sunrise-sim/src/lod_net/` — LOD networking.
- `crates/sunrise-level/src/lod_data/cache.rs` — far-terrain cache.
- `crates/sunrise-client-gameplay/src/game/world/far_terrain_edits.rs` — edits to far terrain.
- `crates/sunrise-client-render/src/lod/mesh.rs` and `packed.rs` — LOD mesh generation and packed representation.

The Starling sync-3 API note also explicitly says the far-terrain implementation was retained in Starling.

## What this means for this project

A separate mod should not blindly duplicate the renderer or attempt to call private renderer internals. The correct next step is to determine whether the target Starling Preview exposes configuration or supported hooks for the built-in LOD system. If it does, this project can provide a small settings/control mod. If it does not, a true standalone Distant Horizons-style renderer would need a supported Sunrise rendering extension or a Starling engine change; pretending a normal `.smod` can access private GPU internals would be misleading.

## Phone-first constraints

Any implementation must keep sampling and meshing off the render thread, cap worker counts and memory, and avoid sustained high GPU/CPU load on Android.

## Sources

- Starling commit: https://github.com/starling-client/starling/commit/40574922ba36e247d4b83073ba3230d9e66ee9fc
- Starling mod guide: https://github.com/starling-client/starling/blob/sync-sunrise-1/docs/creators/mods.md
- Sunrise native mod guide: https://github.com/sunrise-org/sunrise/blob/main/docs/modding/src/start/first-mod.md

## Mod control check (2026-12-17)

Inspected the Starling source at `40574922ba36e247d4b83073ba3230d9e66ee9fc`.

- The native renderer has a dedicated far-terrain LOD pipeline (`sunrise-client-render/src/lod.rs`, `gfx/lod.rs`) and a distance parameter used by its LOD planner.
- The renderer draws far tiles through its own GPU terrain arenas and passes.
- The inspected Sunrise vocabulary APIs for terrain drawing and client options do not expose a far-terrain LOD control or a way to inject tiles into the native LOD pipeline.
- The ordinary render-distance option is not the same thing as the far-terrain distance.

Conclusion: a standalone Sunrise `.smod` cannot be honestly presented as a Distant Horizons renderer or LOD-distance controller using the inspected public API. The viable implementation path is a Starling engine fork/patch that exposes a supported setting or hook for its existing LOD pipeline. Do not ship a dummy `.smod` that only changes a menu label.
