# Implementation plan: Starling v0.9.3 far-terrain control

## Verified architecture

Starling v0.9.3 already ships a far-terrain LOD pipeline. It is not necessary to port Distant Horizons' renderer as a first step.

Relevant source:
- crates/sunrise-client-render/src/lod.rs
  - Plan::with_previous(camera, detail, distance, ...) clamps the requested distance to MAX_CHUNKS, then builds the quadtree plan.
  - Lod owns the active Plan, current area, worker queues and sampled/meshed tiles.
- crates/sunrise-client-render/src/gfx/lod.rs
  - Owns GPU tile storage, visibility and drawing. Do not duplicate this renderer.

## Chosen implementation route

Use a Sunrise native mod, not a content-only mod. The official native route supports mixins and bridges to change private game code/fields when public hooks do not expose the required control.

Target candidate: the call path that supplies the distance argument to Plan::with_previous, or the configuration value feeding that argument. Prefer changing the upstream setting/value over replacing the LOD planner.

## Required verification before writing the patch

1. Trace the exact call site of Plan::with_previous in the v0.9.3 source and identify the owning type/method.
2. Confirm the target function and argument index against the exact Sunrise SDK/native-mixins build pinned by Starling v0.9.3.
3. Check whether the existing lodDistance setting is already user-configurable; if so, expose a safe preset/control rather than overriding it globally.
4. Keep the default conservative for Android. Bound distance and worker/memory use; never raise the range without a cap.
5. Build with cargo sunrise-mod check and cargo sunrise-mod build; verify the .smod package and native build log.
6. Test in Starling v0.9.3 on an ARM64 phone, comparing FPS, memory and temperature with the mod off.

## Current status

Architecture and route verified; implementation is not yet coded or built. No fake or no-op .smod is being shipped. The exact native patch target and pinned SDK/tool hashes still need to be resolved before a real package can be produced.

## Official references

- Starling v0.9.3: https://github.com/starling-client/starling/releases/tag/v0.9.3
- Native route: https://github.com/starling-client/starling/blob/v0.9.3/docs/modding/src/concepts/native-route.md
- Native mod quickstart: https://github.com/starling-client/starling/blob/v0.9.3/docs/modding/src/start/first-mod.md
- LOD planner: https://github.com/starling-client/starling/blob/v0.9.3/crates/sunrise-client-render/src/lod.rs
- LOD GPU renderer: https://github.com/starling-client/starling/blob/v0.9.3/crates/sunrise-client-render/src/gfx/lod.rs
