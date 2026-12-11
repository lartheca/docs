# Roadmap

Lartheca ships a genuinely usable video product first, then widens its scope. The **foundations** (permissions, data model, contracts, server split, supervision) are built for the full target from V1, so later phases add features without rewriting the core ([ADR-0001](adr/0001-build-for-the-target-architecture.md)).

## V0 — Foundations (current)

- [x] GitHub organization and repositories
- [x] Organization profile and licenses of public repositories
- [x] Vision, architecture and decision records
- [ ] Repository settings, branch protection, security policy
- [ ] CONTRIBUTING, CODE_OF_CONDUCT, SECURITY, issue and PR templates
- [x] Client license decided: MPL-2.0 (ADR-0011)
- [ ] V1 business rules: users, libraries, media, permissions, requests
- [x] SQLite data model covering all five universes
- [x] OpenAPI and Protobuf contracts
- [ ] Project scaffolding: Go, Rust, Flutter, Swift tvOS, Docker with s6-overlay and cargo-chef
- [x] CI: lint, tests, contract checks, multi-arch image build (amd64, arm64)

## V1 — Video MVP

**Included**

- Movies and series libraries, local file detection and indexing
- TMDB metadata (user's own key)
- Radarr, Sonarr and Prowlarr integration: search, request, live queue status
- Administrator-configured optional qBittorrent integration: connection tests, aggregate download progress, transfer rates and ETA; Radarr/Sonarr remain responsible for acquisition and import
- Access over iroh, from anywhere (NAT, CGNAT) without port forwarding or reverse proxy; n0 relays by default, self-hostable ([ADR-0014](adr/0014-iroh-device-access.md))
- Devices joined by ticket or QR code and approved; accounts (e-mail and password); Netflix-style profiles with age limits and PINs; permissions
- Invitation links and QR codes, sent by the admin himself
- Admin command line, no web interface
- SQLite by default, PostgreSQL as an option ([ADR-0013](adr/0013-optional-postgresql.md))
- Direct Play, HTTP Range, HLS transcoding, optional hardware acceleration, transcoding can be disabled
- Subtitles, resume playback, progress sync
- Offline downloads
- First clients: one mobile and one desktop platform (Flutter), plus the tvOS Swift app as soon as the API is stable

**Explicitly excluded**

- Music, reading, audiobooks, adult libraries
- MCP
- Web interface on the server
- Access by HTTP clients that do not speak iroh (Infuse, Kodi)

## V1.1 — Remote access

Folded into V1: iroh is the server's entry point from the start ([ADR-0014](adr/0014-iroh-device-access.md)).

## V2+ — Full ecosystem

- Music (Lidarr, Last.fm)
- Ebooks, manga, comics and audiobooks (LazyLibrarian, OpenLibrary)
- Adult libraries (Whisparr, StashDB, TPDB)
- Invitation web links that open the app or its store page (Universal Links / App Links)
- MCP server and AI administration
- Advanced native integrations, possible embedded web player
