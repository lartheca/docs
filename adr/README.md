# Architecture Decision Records

An ADR records one structural decision: its context, the decision itself, and its consequences. Accepted ADRs are never edited; a later ADR supersedes them.

**Statuses:** Proposed · Accepted · Superseded · Rejected

| # | Decision | Status |
|---|---|---|
| [0001](0001-build-for-the-target-architecture.md) | Build the foundations for the target architecture from V1 | Accepted |
| [0002](0002-go-core-rust-media-engine.md) | Go business core and Rust media engine from V1 | Accepted |
| [0003](0003-single-docker-image-s6-overlay.md) | Single Docker image supervised by s6-overlay | Accepted |
| [0004](0004-docker-build-cargo-chef.md) | Multi-stage Docker build with cargo-chef caching | Accepted |
| [0005](0005-contract-first-apis.md) | Contract-first APIs: OpenAPI and Protobuf | Accepted |
| [0006](0006-sqlite-wal.md) | SQLite in WAL mode as the server database | Accepted (extended by 0013) |
| [0007](0007-flutter-clients-native-modules.md) | Flutter clients with native modules; PWA abandoned | Accepted |
| [0008](0008-tvos-native-swift-app.md) | Dedicated native Swift app for tvOS | Accepted |
| [0009](0009-books-lazylibrarian.md) | LazyLibrarian instead of Readarr for books and audiobooks | Accepted |
| [0010](0010-privacy-byok.md) | No telemetry, bring your own keys | Accepted |
| [0011](0011-licensing.md) | Licensing of server and client: AGPL-3.0 server, MPL-2.0 client | Accepted |
| [0012](0012-mcp-and-optional-ai.md) | MCP gateway and optional AI | Accepted |
| [0013](0013-optional-postgresql.md) | SQLite by default, optional PostgreSQL | Accepted |
| [0014](0014-iroh-device-access.md) | iroh as the entry point, device-based access with accounts and profiles | Accepted |

New ADR: copy [template.md](template.md) and take the next number.
