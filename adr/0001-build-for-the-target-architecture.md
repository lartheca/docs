# ADR-0001: Build the foundations for the target architecture from V1

- **Status:** Accepted
- **Date:** 2026-11-30

## Context

Lartheca will eventually cover five media universes, remote access, invitations and an MCP gateway. A common approach is to start with the simplest possible stack and restructure later. For this project, a later restructuring would mean rewriting the data model, the permission system, the API contracts and the deployment, which costs far more than designing them correctly up front.

## Decision

Structural foundations are built for the target architecture from V1:

- the Go / Rust server split (ADR-0002) and its supervision (ADR-0003);
- contracts (ADR-0005);
- a data model and permission system that cover all five universes, including isolated adult libraries;
- the native module layout on clients (ADR-0007, ADR-0008).

**Features**, by contrast, ship progressively (see the [roadmap](../roadmap.md)). V1 exposes only the Video universe, but nothing in its foundations is specific to video.

## Consequences

- V1 takes longer to reach than a minimal prototype.
- Later phases add modules and tables, not migrations of the core model.
- Every V1 design review must check: "does this still hold for music, reading, audiobooks and adult content?"
