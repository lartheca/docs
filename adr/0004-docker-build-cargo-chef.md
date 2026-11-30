# ADR-0004: Multi-stage Docker build with cargo-chef caching

- **Status:** Accepted
- **Date:** 2026-11-30

## Context

Rust compile times are long, and a naive `docker build` recompiles every dependency on each code change. Development and CI both build through Docker.

## Decision

Multi-stage Dockerfile:

1. **chef / planner**: `cargo chef prepare` produces a dependency recipe.
2. **rust-deps**: `cargo chef cook --release` builds dependencies only; this layer stays cached while `Cargo.lock` is unchanged.
3. **rust-build**: builds `stream-rust` itself.
4. **go-build**: `go mod download` in its own cached layer, then `go build`.
5. **runtime**: minimal base image with the two binaries, FFmpeg and s6-overlay.

BuildKit cache mounts are used for the Cargo registry and the Go module cache. CI reuses the layer cache between runs. Images are built for `linux/amd64` and `linux/arm64`.

## Consequences

- A code-only change recompiles only project code.
- Changing a dependency still triggers a full dependency rebuild; this is expected.
- Local development outside Docker (`cargo check`, `go run`) remains possible and documented for fast iteration.
