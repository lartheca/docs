# Development status

Last reviewed: 2026-12-10. This is a development snapshot, not a release announcement. See the [server pull requests](https://github.com/lartheca/server/pulls) and [roadmap](roadmap.md) for live status.

## Server

| Area | Status |
| --- | --- |
| Go/Rust architecture, gRPC, Docker supervision | Integrated |
| SQLite and optional PostgreSQL | Integrated |
| Library scanner, FFprobe, Direct Play engine | Integrated foundations; not a complete user-facing playback flow |
| iroh endpoint and API forwarding | Integrated foundations; packaging finalization in [server #17](https://github.com/lartheca/server/pull/17) |
| Account/device/profile API | Draft contract in [server #18](https://github.com/lartheca/server/pull/18); no handlers yet |
| Identity schema | Draft [server #19](https://github.com/lartheca/server/pull/19); SQLite upgrade and health verified on OrbStack, PostgreSQL validation outstanding in this snapshot |
| Hybrid key establishment | Draft [server #20](https://github.com/lartheca/server/pull/20); AWS-LC build and startup verified on Linux arm64 under OrbStack, provider preference test passed; initial Rust suite 58/59 on OrbStack. Server-side TLS alert 120 observed for invalid ALPN, but the client timed out; revised bounded non-establishment regression test passed individually on OrbStack (server commit 4d45d10); full Rust suite passed 59/59 on OrbStack; CI Rust and contracts passed, Go failed on two stale migration assertions (fixed on schema branch in 7833234 and 9824eeb; schema PR #19 Go, Rust and contracts checks passed; Docker pending; fixes merged into transport branch at bfeb57d, transport CI pending), Docker job skipped. Actual negotiated group and strict downgrade protection remain unverified |
| Account and main profile persistence | Draft [server #21](https://github.com/lartheca/server/pull/21); atomic creation and case-insensitive lookup; account and device tests passed on SQLite under OrbStack; Go CI (including PostgreSQL), Rust and contracts passed at 9ff5fee, Docker pending in supplied results; opaque 256-bit token primitives passed local tests; device-bound session issuance, lookup and logout passed local SQLite tests; PostgreSQL confirmation pending; device approval and transactional revocation tests passed locally on SQLite at cdfc7f6; PostgreSQL CI pending |
| Bootstrap, password/PIN verification, device approval API and request addressing, profile unlocks, invitations | Not yet implemented |
| HLS, metadata integrations, media permissions and full client playback | Planned |

## Clients

Flutter scaffolding is under review in [client #2](https://github.com/lartheca/client/pull/2). Native iroh compatibility, particularly tvOS, remains a release gate. No usable client/server product release is claimed.

## Security

The proposed [ADR-0015](https://github.com/lartheca/docs/pull/3) targets hybrid post-quantum key establishment and crypto agility. Ed25519 identities are classical; database and media encryption at rest are separate concerns. A successful build or health check does not establish a cryptographic guarantee.

## Review order

Server PRs #17 → #18 → #19 form the shared base. PRs #20 (transport) and #21 (account persistence) branch independently from #19. Review and merge in dependency order, retargeting the next PR after each squash merge. Do not delete a base branch before its dependent PR is retargeted. Draft PRs are not release-ready.

## Next implementation milestones

- Verify negotiated hybrid groups and classical-only peer rejection; assess relay and native client compatibility.
- Implement account, profile, device, session and ticket persistence with SQLite and PostgreSQL parity.
- Implement Argon2id credentials, cryptographically random tokens, atomic bootstrap and authorization.
- Add end-to-end tests, then connect native clients.

Update this page in the same change cycle as milestones, with links to PRs and evidence. Mark unverified claims as such; never mark a draft as released.

## V1 delivery target — 2026-12-30

Maintainer target: a usable V1 in 20 days from 2026-12-10. This is a target, not a release guarantee. Proposed critical path:

- Dec 10–14: finish bootstrap, account/device sessions, profile unlocks and authorization; integrate stacked server changes after checks.
- Dec 15–19: authenticated library browsing, scanning, Direct Play and progress; verify device-bound media access.
- Dec 20–24: native client vertical slice, pairing and playback, direct and relay interoperability; verify negotiated hybrid key exchange.
- Dec 25–27: installation, upgrades, backups, compatibility, security and cross-platform regression tests.
- Dec 28–30: release candidate, blocker fixes and release decision. Do not waive authentication, media isolation or downgrade-protection gates to meet the date.

Argon2id and the full local Go test suite passed at 37094d6. New HTTP device registration/status/login/logout handlers and bounded authentication work are implemented on auth/3-store; tests pending. Bootstrap, profile unlock, persistent/account-level throttling, and client workflows are not complete. Advanced features may need explicit scope reduction if the deadline cannot be met safely.

### Bootstrap milestone (2026-12-10)

Full local Go tests and go vet passed at server commit 78b0752, including the HTTP login/logout integration test. First administrator bootstrap is implemented on auth/3-store: startup rotates a 24-hour one-time token and calls the engine MakeTicket RPC; POST /api/v1/setup creates the administrator, profile and approved device in one transaction. Dual-dialect tests for rotation, rollback, replay and concurrent setup have been authored but not yet run. The setup ticket is intentionally visible in local container logs; do not share those logs without redacting the ticket. Native client pairing and actual direct/relayed connections remain unverified. Profile unlocks, admin API, account-level throttling, recovery CLI and strict hybrid key exchange remain release blockers.

### Profile and device administration milestone (2026-12-10)

At server commit 21149d3, local Go tests and go vet passed; Docker ARM64 rebuilt and started, SQLite persisted, and startup issued a bootstrap ticket. The actual native pairing flow remains untested. The bootstrap ticket was generated before relay discovery completed; remote reachability of that ticket requires verification. The auth branch does not yet include the separate hybrid transport changes in PR #20.

Profile listing, PIN-based and PIN-free selection, 15-minute session-bound unlocks, and scoped device administration routes are now implemented on auth/3-store. Administrative routes require X-Lartheca-Profile-Unlock. An HTTP integration test covers setup, login, wrong PIN, profile unlock, device approval/revocation and logout. New tests are pending. Persistent account-level throttling, authorization race hardening, invitation/pairing tickets, recovery CLI and actual client/transport verification remain release gates.

### Pairing and invitation milestone (2026-12-10)

Local Go tests and go vet passed at 33924ed, including bootstrap, profile unlock and device administration HTTP integration. Pairing and invitation issuance and atomic redemption are implemented in PR #21; new persistence tests await execution on both dialects. Pairing defaults to 24 hours and one use, invitations to seven days and one use, with a maximum of seven days and 100 invitation uses. Native-client ticket exchange, account-level throttling, recovery CLI, concurrent authorization hardening and strict hybrid transport remain unverified or unfinished.

### Native macOS validation (2026-12-10)

Local Go tests and go vet passed at 2cb2a70, including pairing and invitation persistence. The maintainer has a macOS ARM64 machine available for native pairing, administrator and settings validation. The existing Flutter scaffold PR #2 still assumes direct HTTP and must be adapted to ADR-0014. A development-only Rust pairing probe was added to server PR #20 at 51b1fcd; it reads a ticket from stdin, connects over iroh with the hybrid-preferred provider, and checks health without consuming the token. Native compilation and connectivity are not yet verified. This is not a client application, and neither strict post-quantum negotiation nor secure persistent client identity is established by this probe.

### Apple client build validation (2026-12-10)

The maintainer generated macOS and iOS Flutter platform projects using Flutter 3.50.1 / Dart 3.14.0 on ARM64 macOS and Xcode 27. The macOS debug application built and started; all 23 existing Flutter tests passed after moving the unrelated generated counter-app test outside the repository. Five Material import deprecation diagnostics remain; analyzer clean status is not yet achieved. iOS build and signing are not yet validated. Generated Apple project files and lockfile are local, not yet committed; personal signing team settings must be removed before publication. Protobuf, rustup and CMake are available. Server PR #21 local Go formatting, vet and tests passed at 8f6d855. Native pairing probe Clippy failure due to unused ticket validation was addressed at a1fd727 on PR #20; CI and native connectivity remain to be verified.

### First native iroh connection (2026-12-10)

Client Apple platform projects and pubspec.lock were published at 5a44cc4 after removing the personal iOS signing team. Rust 1.99.1 ARM64 built the pairing probe with the AWS-LC provider at server commit a1fd727 in 51.85 seconds. The maintainer successfully decoded a setup ticket and reached the running Docker server over iroh, receiving HTTP 200 from health without consuming the setup token. The server was previously built from the authentication branch, so this is not evidence of negotiated hybrid key exchange. Direct versus relay path, persistent client identity, actual setup redemption and Flutter integration remain to be verified.

### First graphical macOS pairing connection (2026-12-10)

The client native/iroh-core branch now builds and embeds the Rust C ABI library through Xcode. The maintainer validated the Flutter ticket screen and a successful iroh health exchange from the sandboxed macOS application at 079a20d with local Apple Development signing and an Xcode-managed provisioning profile. Data Protection Keychain initially returned errSecMissingEntitlement (-34018); configuring local signing and adding the Keychain capability resolved the observed failure. Personal signing settings remain local and must not be committed. A reproducible contributor signing setup, identity persistence across restarts, bootstrap redemption, authenticated sign-in and negotiated hybrid key exchange remain unverified. Existing 23 Flutter tests passed before the signing change; six Material import deprecation diagnostics remain.

### Native administrator authentication (2026-12-10)

The maintainer successfully completed bootstrap from the macOS Flutter application, restarted the client, authenticated with the existing account, retrieved the main profile and unlocked it using its PIN. The client preserves HTTP status for non-JSON responses at 77fb357; the server was also instructed to be rebuilt from auth/3-store before the successful profile test. The precise root cause of the earlier profile-loading failure is not isolated because both changes were applied together. Session and unlock tokens are currently in memory only. Logout, wrong-PIN rejection from the graphical client, unlock expiry, server-side profile lock revocation, automatic reconnect and strict post-quantum negotiation remain to be verified. No personal signing settings should be committed.

### Client navigation and persistent sign-in requirements (2026-12-10)

Maintainer confirmed exactly three primary destinations: Streaming, Account Settings, Server Administration. Streaming is the default experience, with a combined personalized home and optional media-specific sections for movies, series, music, books, comics/manga and audiobooks. Account settings and server administration are distinct; administration is shown only when authorized and protected server-side. The initial ticket is entered once: persist a sanitized server locator without the bootstrap/invitation secret, retain the device identity and opaque session token in platform secure storage, and reconnect automatically on launch. Do not persist the account password or profile PIN. Validate the session with the server, require sign-in again if expired/revoked, and respect profile unlock/PIN policy independently. Explicit logout revokes the session and clears its local token, while retaining the paired server unless explicitly forgotten. Current prototype persists only the device identity; server locator and session persistence remain implementation priorities before the main UI. These requirements supersede the earlier administration-first UI mockup.

### Persistent sign-in and streaming-first shell (2026-12-10)

The maintainer confirmed that reopening the macOS client restores the server and account session without entering the ticket or password again, returning to the profile PIN screen. Client commits f7d4fe5 and 4b0e198 introduce a streaming-first home, media universe selectors, account settings and a server administration destination gated by a successful authenticated managed-device listing. The new shell has not yet been compiled or tested on macOS. Catalog and playback are not connected; the device list is read-only. Session renewal, profile unlock expiry in the UI and broader authorization tests remain open.

### Server-controlled client branding (2026-12-10)

Maintainer requests cinematic profile selection and streaming navigation inspired by major streaming services, plus server-controlled white-label appearance across connected clients. Preserve the three primary destinations: Streaming, Account Settings, Server Administration. Introduce a versioned declarative appearance document containing display name, server-owned logo asset reference, palette, light/dark policy, supported navigation placement presets, button style, media-universe ordering and home layout presets. Clients render locally with accessible responsive controls and safe defaults; no remote code, arbitrary CSS, external tracking assets or modification of OS application identity/signing. Only an authenticated server administrator with an unlocked main profile may publish appearance changes; delegated device approval is not sufficient. Authenticated clients retrieve the current revision via iroh, cache per server identity and refresh on launch/resume and periodically while connected. Preview before publishing, reset to defaults, validate contrast and bounded image assets, and keep account/security controls discoverable regardless of theme. Client commit 166a481 replaces profile radio buttons with selectable cards; custom avatars and server branding are not yet implemented or tested. Proposed branding API and migrations require implementation in both SQLite and PostgreSQL.
