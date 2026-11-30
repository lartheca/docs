# Roadmap

Lartheca ships a genuinely usable video product first, then widens its scope. The **foundations** (permissions, data model, contracts, server split, supervision) are built for the full target from V1, so later phases add features without rewriting the core ([ADR-0001](adr/0001-build-for-the-target-architecture.md)).

## V0 — Foundations (current)

- [x] GitHub organization and repositories
- [x] Organization profile and licenses of public repositories
- [x] Vision, architecture and decision records
- [ ] Repository settings, branch protection, security policy
- [ ] CONTRIBUTING, CODE_OF_CONDUCT, SECURITY, issue and PR templates
- [ ] Client license decision applied and CLA set up (ADR-0011)
- [ ] V1 business rules: users, libraries, media, permissions, requests
- [ ] SQLite data model covering all five universes
- [ ] OpenAPI and Protobuf contracts
- [ ] Project scaffolding: Go, Rust, Flutter, Swift tvOS, Docker with s6-overlay and cargo-chef
- [ ] CI: lint, tests, contract checks, multi-arch image build (amd64, arm64)

## V1 — Video MVP

**Included**

- Movies and series libraries, local file detection and indexing
- TMDB metadata (user's own key)
- Radarr, Sonarr and Prowlarr integration: search, request, live queue status
- Accounts, permissions, authentication
- Direct Play, HTTP Range, HLS transcoding, optional hardware acceleration, transcoding can be disabled
- Subtitles, resume playback, progress sync
- Offline downloads
- First clients: one mobile and one desktop platform (Flutter), plus the tvOS Swift app as soon as the API is stable

**Explicitly excluded**

- Music, reading, audiobooks, adult libraries
- Invitations, MCP
- Remote access without a reverse proxy

## V1.1 — Remote access

- iroh / QUIC integration
- Connections behind NAT and CGNAT without port forwarding
- Self-hostable relays, documented trust model

## V2+ — Full ecosystem

- Music (Lidarr, Last.fm)
- Ebooks, manga, comics and audiobooks (LazyLibrarian, OpenLibrary)
- Adult libraries (Whisparr, StashDB, TPDB)
- Wizarr-style invitations with Universal Links / App Links
- MCP server and AI administration
- Advanced native integrations, possible embedded web player
