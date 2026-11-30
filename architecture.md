# Architecture

## Overview

```
┌──────────────────────────────────────────────────────────────┐
│ Clients                                                      │
│  Flutter (Dart): Android · iOS · Windows · macOS · Linux     │
│  Swift: tvOS  ·  Native modules via platform channels        │
└───────────────┬──────────────────────────────────────────────┘
                │ REST (OpenAPI) · WebSocket · HTTP Range / HLS
┌───────────────▼──────────────────────────────────────────────┐
│ Lartheca server — one Docker image, supervised by s6-overlay │
│                                                              │
│  ┌──────────────────────┐   gRPC / Protobuf   ┌───────────┐  │
│  │ server-go            │◄── Unix socket ────►│stream-rust│  │
│  │ business core & API  │                     │media      │  │
│  └─────┬────────────────┘                     │engine     │  │
│        │                                      └─────┬─────┘  │
│   SQLite (WAL)                                FFmpeg/FFprobe │
└────────┼─────────────────────────────────────────────┼───────┘
         │ /config                                 /media │
         ▼                                               ▼
   *arr suite (Radarr, Sonarr, Prowlarr, Lidarr,   External metadata
   LazyLibrarian, Whisparr) + download clients      APIs (BYOK)
```

## Server

The server is split into two processes with strict responsibilities. They live in the same image and the administrator never deploys them separately ([ADR-0002](adr/0002-go-core-rust-media-engine.md), [ADR-0003](adr/0003-single-docker-image-s6-overlay.md)).

### `server-go` — business core

Go owns every business decision and all persistent data.

- Authentication: JWT and sessions, Argon2id password hashing.
- Accounts, roles and permissions, shared by all five universes.
- Encrypted API key vault (AES-256-GCM).
- SQLite in WAL mode, versioned migrations ([ADR-0006](adr/0006-sqlite-wal.md)).
- Library management and indexing; file watching with `fsnotify` plus periodic reconciliation to catch missed events.
- *arr and metadata provider integrations.
- Public REST API, described by OpenAPI ([ADR-0005](adr/0005-contract-first-apis.md)).
- WebSocket events (requests, queues, library changes).
- Issuing and renewing streaming tokens.
- Playback history and progress sync.
- Invitations (V2+) and the MCP gateway (V2+).

### `stream-rust` — media engine

Rust owns everything that touches media bytes.

- File probing with FFprobe.
- Direct Play with HTTP Range support.
- FFmpeg orchestration and on-the-fly HLS transcoding.
- Hardware acceleration (VAAPI, QSV, NVENC, VideoToolbox where available).
- Transcoding can be disabled entirely by the administrator, so clients decode locally.
- Future iroh / QUIC transport (V1.1).

`stream-rust` makes no authorization decisions. Every request it serves carries a streaming token that `server-go` issued and that `stream-rust` validates.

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
| flutter_rust_bridge | Shared Rust code on clients (iroh, later) |

Native code lives in clearly separated modules with documented channel interfaces, so a contributor who only knows Dart can work on the whole client experience without touching Swift or Kotlin.

tvOS is served by a dedicated Swift app using AVPlayer, consuming the same API ([ADR-0008](adr/0008-tvos-native-swift-app.md)). Android TV uses the Flutter client with a remote-control navigation layer.

## Data and storage

| Path | Content |
|---|---|
| `/config` | SQLite database, encrypted key vault, logs, transcode cache settings |
| `/media` | User libraries, read-only by default |
| `/transcode` | Optional temporary volume (tmpfs recommended) |

## Security model

- Passwords: Argon2id. Tokens: short-lived access JWT plus refresh tokens.
- Streaming tokens are scoped to one media item and one session, and renewed during long playback.
- *arr and metadata API keys never leave the server.
- Adult libraries are excluded at query level for unauthorized users, not just hidden in the UI.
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
