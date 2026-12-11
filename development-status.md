# Development status

**Snapshot: 2026-12-10, afternoon (Europe/Paris).** Development alpha; no public V1 release. Target: **2026-12-30**, conditional on release gates. This page supersedes earlier milestone status statements, not accepted ADRs.

## How to read this page

- **Integrated foundation**: code in the shared base, not necessarily a complete user workflow.
- **Local validation**: the maintainer reported a successful test on ARM64 macOS with OrbStack Linux containers; not a claim of multi-platform or security certification.
- **Draft / test pending**: implementation exists on a development branch; functionality or latest regression coverage is not established.
- **Planned**: no complete implementation. A schema, contract or visible menu alone is not a feature.

## Current development branches

| Repository | Branch / PR | Status |
| --- | --- | --- |
| Server | [#17](https://github.com/lartheca/server/pull/17), iroh packaging | Open |
| Server | [#18](https://github.com/lartheca/server/pull/18), access contracts; [#19](https://github.com/lartheca/server/pull/19), access schema | Draft, stacked |
| Server | [#20](https://github.com/lartheca/server/pull/20), hybrid TLS | Draft, independent of #21 |
| Server | [#21](https://github.com/lartheca/server/pull/21), access store and HTTP handlers | Draft |
| Server | [#22](https://github.com/lartheca/server/pull/22), appearance/1-contract (includes later admin, vault and discovery work) | Draft |
| Client | [#2](https://github.com/lartheca/client/pull/2), Flutter scaffold | Open |
| Client | [#3](https://github.com/lartheca/client/pull/3), native/iroh-core | Draft |
| Docs | [#3](https://github.com/lartheca/docs/pull/3), proposed PQ ADR; [#4](https://github.com/lartheca/docs/pull/4), contributor progress | Open |

Latest inspected code revisions: server e577ebd601e642d86a4e92c57d593f6bde133dd2; client 4a48f28b2847114da2a1ee1eb5e2a654dbe01a18. Server [CI run](https://github.com/lartheca/server/actions/runs/48552099868): contracts and Rust passed; Go stopped at gofmt; Docker skipped. Client [CI run](https://github.com/lartheca/client/actions/runs/48552191975): success. These checks do not prove native runtime behavior. Latest Go tests and PostgreSQL parity are not confirmed.

## Server and security

| Feature | State and evidence |
| --- | --- |
| Go/Rust split, Unix gRPC, Docker, scanner, FFprobe, Range engine | Integrated foundations; full authenticated library-to-player flow missing |
| SQLite, PostgreSQL | Both supported by schema and store; SQLite development upgrade and startup locally verified; latest PostgreSQL regression pending |
| iroh-only remote API, persistent NodeID | Native macOS pairing and health locally verified; direct vs relay path and CGNAT not isolated |
| Bootstrap, account password, PIN | First admin creation, login, profile listing and PIN unlock locally verified |
| Opaque device-bound sessions | Issuance, lookup, revoke and cross-node checks implemented; prior Go tests passed; persistent/account-level login throttling, renewal and races need work |
| Device approval and revocation | Implemented; delegated approval scope and account lock; graphical mutation and latest adversarial regression pending |
| Profiles | Creation, edit, avatar, deletion implemented for secondary profiles; UI functional tests pending; main-profile editing and robust age-policy enforcement incomplete |
| Accounts | Admin listing and update (disable, expiry, delegated approval), invitation issue/redeem implemented; end-to-end invitation and account mutation tests pending |
| Device status | Valid session counts and last activity implemented server-side; UI coverage, individual session revoke, live presence and audit history missing |
| Appearance | Versioned branding, colors, layout presets and bounded logo/background uploads; logo publishing locally verified; advanced options and all-platform rendering not established |
| Credential vault | AES-256-GCM, random 32-byte key in /config/provider-vault.key (0600), provider-bound AAD, SQL ciphertext; TMDB/Fanart.tv save and read-presence locally verified; backup/restore, key-loss recovery, rotation and comprehensive authorization tests pending |
| Provider tests | TMDB API key or Bearer and Fanart.tv personal key, fixed HTTPS endpoints, no redirects, bounded timeout/concurrency; maintainer reported working connection tests after updating Docker; live result is transient, not persisted |
| TMDB discovery | Draft: popular movie/series, title search, pagination, localized text, simple details; authorized unrestricted profile only, adult-marked results excluded; maintainer confirmed real TMDB key configured, graphical discovery not yet validated |
| Artwork | Server branding artwork works; metadata poster/backdrop proxy/cache and Fanart enrichment missing |
| External services | Admin menu entries for Radarr, Sonarr, Lidarr, Prowlarr and Bazarr only; no functional configuration, health validation, queue sync or requests |
| Media access and requests | Existing database model and engine primitives; authorization, library browsing, requests and playback integration incomplete; discovery can_request is always false |
| HLS, hardware transcode, offline, subtitles and progress | Not complete end-to-end |
| Recovery CLI, backup/restore and upgrades | Release gates, not complete |
| Post-quantum transport | Separate #20 experiment; hybrid-preferred AWS-LC provider, prior Rust 59/59 passed locally. Negotiated group, strict fallback rejection, direct/relay and all clients not demonstrated. Ed25519 identities remain classical; no blanket PQ claim |

## Client

- macOS ARM64: native Rust C ABI embedded in Flutter, Swift platform channel and Data Protection Keychain. Maintainer resolved missing entitlement with local Apple Development signing; reproducible signing instructions and clean-device setup still need validation.
- Local reports: iroh bootstrap/login/PIN, restart restores server locator and session without asking for ticket/password again; profile chooser; branding logo, Dock icon and branded About panel; credential save and revised compact provider cards; provider connection test after server rebuild. Dock hover name remains the actual bundle name.
- Three primary destinations: Streaming (default), Account Settings, Server Administration (authorized only). Media universe selectors are not proof that those libraries work. Device-admin permission currently also gates administration UI; distinguish actual server admin from delegated approver before release.
- New secondary profile/account administration screens and AppIntents shortcut have not been comprehensively functionally tested. Default language can be stored, but full translations are not implemented.
- Last supplied local regression before later provider/discovery commits: Go tests and vet passed at 681aefb after local gofmt; Flutter 26/26 passed at 028e423 with 19 informational diagnostics, zero errors/warnings; native Rust check/Clippy passed, cargo test ran zero unit tests. Subsequent macOS builds and provider UI were reported working. Latest discovery commit has green client CI, not a local discovery test.
- iOS project files exist, but actual iOS build/playback not validated. Android, Windows, Linux, Android TV and Swift tvOS production apps not validated. No store release.

## Product scope and rules

- Bring your own keys; only free-access providers are candidates for the default offering, subject to provider terms and quotas. No shared key, mandatory subscription or central Lartheca account. TMDB free noncommercial terms and attribution must be respected. Fanart.tv personal access is optional. MusicBrainz, Open Library and other candidates are not functional connectors yet. TPDB free official API access is unverified.
- External integrations require explicit configuration and validation. A media request must be authorized server-side, routed only to an enabled and valid matching integration, and deduplicated. Until then no request button. Local media access must not depend on external providers.
- Restricted libraries and age-limited profiles must be enforced server-side. Local private-library support remains future work; no claim of working restricted playback.
- Branding is declarative, no remote code/CSS. API keys never returned by status endpoints; provider responses and logs must not disclose secrets.

## V1 critical path — target 2026-12-30

See [roadmap](roadmap.md) for milestones and scope. No date overrides security gates. Current schedule risk is high: 20 calendar days remain, while authenticated playback, request integrations, cross-platform validation and strict hybrid transport are incomplete. If gates fail, publish a clearly labeled alpha/RC or revise the target rather than silently weakening scope.

## Review and next tests

Review #17 → #18 → #19, reconcile #20 and #21, then #22; retarget stacked PRs after squash merges without deleting dependency branches prematurely. Client #2 → #3. Do not merge drafts with failing checks. First fix formatting, run full Go/SQLite/PostgreSQL and Rust CI plus both Docker architectures. Test discovery on macOS, wrong/expired unlock, restricted profiles, provider failure and credential non-disclosure. Then implement secure library playback and external-service validation. See [testing](testing.md) for repeatable commands.

## Historical milestones

Earlier dated implementation notes are preserved in Git history, including bootstrap, pairing probe and local signing troubleshooting. They describe their own revisions, not the current release status.
