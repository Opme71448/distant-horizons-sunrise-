# Distant Horizons for Starling v0.9.3 / Sunrise

An independent native `.smod` project targeting Minecraft Java 26.3 on Starling v0.9.3.

## Goal

Build a phone-friendly Distant-Horizons-style far-terrain experience. First investigate whether a native mod can safely expose or adjust Starling's existing far-terrain LOD system; only consider a separate renderer if the supported mod API allows it.

## Target

- Starling v0.9.3 (release commit `e8f7d1528fd3384287110e52b62f770e0bae0df6`)
- Sunrise native mod API and `.smod` package
- Minecraft Java 26.3
- 64-bit ARM Android devices

## Status

Research and project setup. No working `.smod` has been built or tested yet. The target source contains an internal far-terrain LOD renderer; the next step is verifying which supported public hooks or settings a native mod can use.

## Build

Use the official Sunrise native-mod toolchain. A release must pass `cargo sunrise-mod check` and `cargo sunrise-mod build` against the exact SDK for the target Starling build, then be tested in Starling v0.9.3.

## Licensing

This is an independent implementation. Distant Horizons is a separate project; no Distant Horizons source code is copied here. Any future third-party code must retain its required license notices.
