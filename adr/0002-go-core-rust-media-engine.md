# ADR-0002: Go business core and Rust media engine from V1

- **Status:** Accepted
- **Date:** 2026-11-30

## Context

The server has two very different workloads: business logic (accounts, permissions, libraries, *arr integrations, API) and media handling (probing, Direct Play, FFmpeg orchestration, HLS, later iroh/QUIC). Starting in Go alone and extracting streaming into Rust later was considered and rejected, because that extraction would mean redesigning the internal interface and rewriting the streaming path once users depend on it (ADR-0001).

## Decision

- `server-go` owns all business logic, persistent data and the public API.
- `stream-rust` owns everything that touches media bytes, and makes no authorization decisions: it validates streaming tokens issued by `server-go`.
- They communicate over gRPC / Protobuf on a Unix socket inside the container.

## Consequences

- Each language is used where it is strongest: Go for fast development of the API and integrations, Rust for memory-safe, low-overhead media I/O and future QUIC transport.
- The internal gRPC contract must be versioned and tested from day one (ADR-0005).
- Two toolchains in CI and in the Docker build (mitigated by ADR-0004).
- Contributors can work on one side without knowing the other.
