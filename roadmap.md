# Roadmap

Updated 2026-12-10. See [development status](development-status.md) for verified evidence and PRs.

## Release target

**V1 target: 2026-12-30.** This is a maintainer objective, not a committed release date. No public V1 exists yet. The schedule is high risk; release only if the agreed gates pass.

## V0 — Foundations (current development alpha)

- [x] Organization, public repositories, licenses, architecture and initial ADRs.
- [x] Go/Rust server split, Docker supervision, scanner, probe and Range engine foundations.
- [x] SQLite and PostgreSQL schema foundations, OpenAPI/Protobuf, CI workflows.
- [x] Native macOS pairing, bootstrap, login, profile PIN and persistent sign-in locally demonstrated.
- [x] Server branding and encrypted TMDB/Fanart.tv credential administration locally demonstrated.
- [ ] Merge and reconcile stacked development PRs; latest server CI is not green.
- [ ] Complete authorization, migration, recovery and release regression checks.

## V1 — Video MVP

The intended release remains a usable movie and series product, not just a discovery browser.

| Workstream | Current state | Target deliverable |
| --- | --- | --- |
| Access and profiles | Working local core, draft changes | Secure device approval, invites, account/profile management, expiry and recovery |
| Libraries | Scanner/engine foundations | Authenticated library browsing, indexing, availability and permissions |
| Discovery | TMDB implementation pending runtime validation | Popular movies/series, search, artwork, details, attribution and cache |
| External integrations | Menus only | Radarr, Sonarr, Prowlarr with BYOK, validation, authorized requests and queue status |
| Playback | Direct Play engine foundation | Device/profile-bound media access, native playback, Range, subtitles, resume; HLS/transcode and offline downloads remain original V1 scope, not implemented end-to-end |
| Clients | macOS alpha verified | First desktop and mobile clients; tvOS as API stabilizes, platform claims only after tests |
| Remote access | iroh local path demonstrated | Direct/relay compatibility, NAT/CGNAT tests, strict hybrid transport gate |
| Operations | Docker local builds | Install, upgrade, backup/restore, recovery CLI and security docs |

## Delivery milestones (proposed)

| Dates (2026) | Priority | Exit evidence |
| --- | --- | --- |
| Dec 10–14 | Stabilize access, vault, discovery and stacked PRs | Green CI, SQLite/PostgreSQL parity, profile and credential regression, macOS discovery |
| Dec 15–19 | Authenticated libraries, playback, Radarr/Sonarr and request permissions | Local media can be browsed and played; unauthorized access denied; valid integration required for requests |
| Dec 20–24 | Native vertical slice, artwork, queue/progress, connectivity | End-to-end desktop/mobile test, direct and relay, hybrid negotiation and downgrade rejection |
| Dec 25–27 | Installation, upgrades, recovery, backups, compatibility | Restore including vault key, security and platform regression, release documentation |
| Dec 28–30 | Release candidate and decision | All agreed V1 gates satisfied, or explicit scope/date revision |

Dates are planning windows, not promises. Re-estimate after each verified milestone. If original scope cannot be delivered safely, the maintainer must explicitly approve any scope reduction. Label incomplete builds alpha/RC rather than claiming V1.

## Release gates

- No failing required checks; both database dialects and Docker architectures validated.
- End-to-end authentication, authorization, restricted-profile isolation, revocation and secure media access verified.
- No secret exposure; restore database and keys; recovery without account lockout.
- Working local movie/series browse and playback, provider and integration failures handled safely, request permission and deduplication enforced server-side.
- Native platforms claimed at release actually tested; hybrid key exchange and strict fallback behavior verified as required by the security design.
- Clear installation, upgrade and known-limitations docs.

## Product boundaries

Three primary destinations: Streaming, Account Settings, Server Administration. Free-access optional providers with user-owned credentials, subject to their own terms/quotas. No mandatory subscription, central account, web administration or plain HTTP player access. Requests are unavailable unless the corresponding integration is enabled, validated and authorized.

## V1.1 and later

Remote access is folded into V1 (ADR-0014). Additional generalist providers and integrations, full language preferences/translations, advanced personalization, expanded platform support and playback refinements follow according to release readiness.

V2+: music, reading, comics/manga, audiobooks, isolated private libraries, optional MCP and native platform features. Existing database structures are not evidence of working media universes. No additional provider is promised until official access, terms, security and implementation are verified.
