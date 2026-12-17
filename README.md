# Distant Horizons for Starling / Sunrise

An independent native Sunrise mod project targeting Minecraft Java 26.3 and Starling Preview.

## Goal

Build a phone-friendly distant-terrain renderer inspired by Distant Horizons: capture terrain data from chunks as they become available, generate simplified level-of-detail meshes, cache them, and render them beyond the normal loaded-chunk distance.

## Status

Project initialized. The repository is intentionally not presenting a placeholder `.smod` as a working port. The next implementation step is to pin the exact Sunrise SDK build and verify the available client rendering and chunk lifecycle hooks before writing the renderer.

## Build

This project will use the official Sunrise native-mod toolchain. A real release must pass `cargo sunrise-mod check` and `cargo sunrise-mod build` against the pinned SDK and Minecraft 26.3 build.

## Compatibility target

- Starling Preview / Sunrise native mods (`.smod`)
- Minecraft Java 26.3
- 64-bit ARM Android devices, with conservative memory, GPU, and thermal budgets

## Licensing

This project is an independent implementation. Distant Horizons is a separate project; no Distant Horizons source code is copied here. Any future third-party code must retain its required license notices.
