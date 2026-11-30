# ADR-0005: Contract-first APIs: OpenAPI and Protobuf

- **Status:** Accepted
- **Date:** 2026-11-30

## Context

Lartheca has several independent consumers of its interfaces: Flutter clients, the Swift tvOS app, `stream-rust`, and later third-party tools and the MCP gateway. Hand-written clients drift from the server.

## Decision

- The public API is defined in `contracts/openapi/` before implementation. The Dart and Swift clients are generated from it.
- The internal Go ↔ Rust interface is defined in `contracts/protobuf/`.
- CI fails if the implementation does not match the contract, or if a change breaks backward compatibility without a version bump.

## Consequences

- Any API change starts with a contract change, reviewed like code.
- Client SDKs come for free for each language with a generator.
- The API is versioned (`/api/v1/`) from the first release.
