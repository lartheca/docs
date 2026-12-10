# Architecture

This document describes the target architecture. For implemented versus planned components see [development status](development-status.md). Current native macOS transport uses a Rust C ABI and Swift platform channel, not the proposed generated bridge/UniFFI path. HLS, playback authorization, WebSocket events and full integrations remain incomplete.

## Overview

```
┌──────────────────────────────────────────────────────────────┐
│ Clients                                                      │
│  Flutter (Dart): Android · iOS · Windows · macOS · Linux     │
│  Swift: tvOS  ·  Native modules via platform channels        │
└───────────────┬──────────────────────────────────────────────┘
                │ iroh (QUIC): REST (OpenAPI) · WebSocket · HTTP Range / HLS
┌───────────────▼──────────────────────────────────────────────┐
│ Lartheca server — one Docker image, supervised by s6-overlay │
│                                                              │
│  ┌──────────────────────┐   gRPC / Protobuf   ┌───────────┐  │
│  │ server-go            │◄── Unix socket ────►│stream-rust│  │
│  │ business core & API  │                     │media      │  │
│  └─────┬────────────────┘                     │engine     │  │
│        │                                      └─────┬─────┘  │
│   SQLite (WAL) or PostgreSQL                  FFmpeg/FFprobe │
└────────┼─────────────────────────────────────────────┼───────┘
         │ /config                                 /media │
         ▼                                               ▼
   *arr suite (Radarr, Sonarr, Prowlarr, Lidarr,   External metadata
   LazyLibrarian, future adapters) + download clients      APIs (BYOK)
```

## Server

The server is split into two processes with strict responsibilities. They live in the same image and the administrator never deploys them separately ([ADR-0002](adr/0002-go-core-rust-media-engine.md), [ADR-0003](adr/0003-single-docker-image-s6-overlay.md)).

### `server-go` — business core

Go owns every business decision and all persistent data.

- Access: approved devices, accounts (e-mail and password) and Netflix-style profiles with optional PINs; Argon2id for passwords and PINs; opaque device sessions ([ADR-0014](adr/0014-iroh-device-access.md)).
- Accounts, roles and permissions, shared by all five universes.
- Encrypted API key vault (AES-256-GCM).
- SQLite in WAL mode by default, PostgreSQL as an option, versioned migrations ([ADR-0006](adr/0006-sqlite-wal.md), [ADR-0013](adr/0013-optional-postgresql.md)).
- Library management and indexing; file watching with `fsnotify` plus periodic reconciliation to catch missed events.
- *arr and metadata provider integrations.
- Public REST API, described by OpenAPI ([ADR-0005](adr/0005-contract-first-apis.md)).
- WebSocket events (requests, queues, library changes).
- Issuing and renewing streaming tokens.
- Playback history and progress sync.
- Invitation links and QR codes (V1), the MCP gateway (V2+).
- Admin command line (`lartheca admin …`), also the recovery path. There is no web interface.

### `stream-rust` — media engine

Rust owns everything that touches media bytes.

- File probing with FFprobe.
- Direct Play with HTTP Range support.
- FFmpeg orchestration and on-the-fly HLS transcoding.
- Hardware acceleration (VAAPI, QSV, NVENC, VideoToolbox where available).
- Transcoding can be disabled entirely by the administrator, so clients decode locally.
- The iroh endpoint: the server's entry point. It serves media bytes and forwards API requests to `server-go` with the device's NodeID ([ADR-0014](adr/0014-iroh-device-access.md)).
- Builds iroh tickets for `server-go` and the admin command line.

`stream-rust` makes no authorization decisions. Every media request it serves carries a streaming token that `server-go` issued and that `stream-rust` validates; every API request it forwards is decided by `server-go`.

### Internal communication

Go and Rust talk over gRPC with Protobuf on a Unix socket inside the container. The `.proto` files in `contracts/protobuf/` are the single source of truth for this interface.

### Process supervision

s6-overlay is PID 1 in the container. It starts both processes, orders their startup (`stream-rust` ready before `server-go` accepts traffic), restarts either one on crash, and stops the container cleanly if a process keeps failing.

### Build

Multi-stage Docker build. Rust dependencies are pre-built and cached with `cargo-chef`, Go modules are cached the same way, so a code change only recompiles project code ([ADR-0004](adr/0004-docker-build-cargo-chef.md)). The final image contains only the two binaries, FFmpeg, and s6-overlay.

## Clients

Flutter covers Android, iOS, Windows, macOS and Linux from one Dart codebase ([ADR-0007](adr/0007-flutter-clients-native-modules.md)).

| Component | Role |
|---|---|
| Riverpod | State management |
| Drift | Local SQLite cache, offline mode |
| Dio | HTTP |
| OpenAPI generator | API client generated from the server contract |
| media_kit | Video playback (libmpv) |
| Platform channels | Native code: biometrics, keychain, AirPlay, Picture-in-Picture, background downloads |
| flutter_rust_bridge | Shared Rust client core: iroh, tickets, HTTP over iroh (also used by the tvOS app through UniFFI) |

Native code lives in clearly separated modules with documented channel interfaces, so a contributor who only knows Dart can work on the whole client experience without touching Swift or Kotlin.

tvOS is served by a dedicated Swift app using AVPlayer, consuming the same API ([ADR-0008](adr/0008-tvos-native-swift-app.md)). Android TV uses the Flutter client with a remote-control navigation layer.

## Data and storage

| Path | Content |
|---|---|
| `/config` | SQLite database (unless PostgreSQL is configured), server iroh key, provider-vault.key (0600), logs, transcode cache settings |
| `/media` | User libraries, read-only by default |
| `/transcode` | Optional temporary volume (tmpfs recommended) |

## Security model

- Only approved devices reach the server: iroh authenticates every device by its key, and `server-go` checks its approval on every request ([ADR-0014](adr/0014-iroh-device-access.md)).
- Passwords and PINs: Argon2id. Sessions: opaque tokens bound to a device, stored hashed, revocable at once.
- Outbound connections are all listed in [network calls](network-calls.md); iroh relays default to n0's and can be self-hosted or turned off.
- Target: streaming tokens scoped to one media item and one device/profile session, renewed during playback. Existing engine tokens are not yet fully device-bound.
- Provider keys are submitted by authorized administrators over iroh, encrypted in SQL using AES-256-GCM and a persistent server key, never returned by status endpoints, and decrypted for authorized provider calls. Back up the vault key securely along with the database.
- Target: restricted libraries excluded at query level for unauthorized users. Full media authorization is not complete; discovery denies age-restricted profiles until classification filtering exists.
- The MCP endpoint (V2+) uses OAuth 2.1 and goes through the same permission checks as any client. Sensitive actions require explicit user confirmation ([ADR-0012](adr/0012-mcp-and-optional-ai.md)).

## Repository layout

```
lartheca/server/
├── server-go/
├── stream-rust/
├── contracts/
│   ├── openapi/
│   └── protobuf/
├── migrations/
├── integrations/
├── docker/          # s6-overlay service definitions
├── tests/
├── scripts/
├── Dockerfile
└── compose.yaml

lartheca/client/
├── lib/{core,features,shared}/
├── android/ ios/ windows/ macos/ linux/
├── native/          # documented platform channel modules
├── tvos/            # Swift app (see ADR-0008)
├── test/ integration_test/
└── pubspec.yaml
```
