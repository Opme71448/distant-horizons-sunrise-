# Technical findings: far terrain on Starling v0.9.3

## Verified target

- Starling release: `v0.9.3`
- Release date: 17 December 2026
- Release commit: `e8f7d1528fd3384287110e52b62f770e0bae0df6`
- Minecraft target: Java 26.3
- Native mod package: `.smod`
- Native mods are built for the exact Starling/Sunrise build and compiled on-device through Options > Mods > Compile (64-bit ARM Android).

Official release: https://github.com/starling-client/starling/releases/tag/v0.9.3
Creator guide: https://github.com/starling-client/starling/blob/v0.9.3/docs/creators/mods.md

## Far-terrain engine exists in the target source

The v0.9.3 source still contains Starling/Sunrise's native far-terrain LOD renderer:

- `crates/sunrise-client-render/src/lod.rs` — far-terrain sampling, planning, caching and worker coordination.
- `crates/sunrise-client-render/src/lod/mesh.rs` — far-terrain mesh generation.
- `crates/sunrise-client-render/src/gfx/lod.rs` — GPU tile storage, visibility and drawing.
- `crates/sunrise-level/src/lod_data.rs` — portable columns, spans, tile keys and zoom-aim data.

This was checked against the actual `v0.9.3` tag, not inferred from the older Starling Preview commit.

## What this means for this project

The target already has a Distant-Horizons-like far-terrain system internally. The best first implementation to investigate is a native mod that exposes or adjusts supported existing LOD settings, if the public mod API provides a safe hook. A separate renderer should not be duplicated until the API and renderer ownership boundaries are understood.

The presence of private renderer code does not by itself mean an ordinary `.smod` can access it. The public mod vocabulary and current hooks must be checked before promising a working control mod. Do not ship a dummy `.smod` that only changes a menu label.

## v0.9.3 modding facts

The v0.9.3 creator guide confirms:

- Starling uses Sunrise's native mod API, `cargo sunrise-mod`, and `.smod` packages.
- Native mods are Rust code and compile on 64-bit ARM phones using Options > Mods > Compile.
- Starling v0.9.3's store build service supports native mods that change input, HUD, chat or camera, and mods with their own modules.
- Native mods must be rebuilt against the SDK for the Starling update they run on.

## Phone-first constraints

Any implementation must keep sampling and meshing off the render thread, cap worker counts and memory, and avoid sustained high GPU/CPU load on Android. Test with the stats overlay and monitor FPS, memory and temperature.

## Sources

- Starling v0.9.3 release: https://github.com/starling-client/starling/releases/tag/v0.9.3
- Starling v0.9.3 creator mod guide: https://github.com/starling-client/starling/blob/v0.9.3/docs/creators/mods.md
- Starling v0.9.3 far-terrain source: https://github.com/starling-client/starling/blob/v0.9.3/crates/sunrise-client-render/src/lod.rs
- Starling v0.9.3 LOD GPU renderer: https://github.com/starling-client/starling/blob/v0.9.3/crates/sunrise-client-render/src/gfx/lod.rs
- Starling v0.9.3 LOD data: https://github.com/starling-client/starling/blob/v0.9.3/crates/sunrise-level/src/lod_data.rs
