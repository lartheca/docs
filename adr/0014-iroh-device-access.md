# ADR-0014: iroh as the entry point, device-based access with accounts and profiles

- **Status:** Accepted
- **Date:** 2026-12-03

## Context

The roadmap planned username/password logins over HTTP in V1 and iroh remote access in V1.1. Families sharing a server need to reach it from outside the home, often behind CGNAT, without port forwarding or a reverse proxy. They also need zero friction on their own phone and strict separation on a shared TV or for the admin and adult content. There is no web interface on the server: everything happens in the native apps or the admin command line.

## Decision

- **iroh is the server's entry point from V1.** `stream-rust` hosts the iroh endpoint, serves media bytes and forwards API requests to `server-go` with the device's iroh NodeID. `server-go` makes every decision ([ADR-0002](0002-go-core-rust-media-engine.md) unchanged). The HTTP port only serves a local health check.
- **Three levels of identity:**
  - a **device**, joined with an iroh ticket (text or QR code) and approved;
  - an **account**, with e-mail and password;
  - a **profile** (Netflix style), with an optional PIN.
- **Library access is granted per account.** Each account has a main profile that manages its profiles (age limit, quality, PIN) and alone can act as admin.
- **First admin:** the server logs a one-time ticket (text and QR code) at startup until an admin exists.
- **Device approval:** admin only by default. The admin can grant an account the right to approve devices; devices it approves are locked to that account.
- **Invitations move to V1:** the admin generates a link or QR code and sends it himself. The server sends no e-mail or SMS.
- **Sessions are opaque tokens** stored hashed in the database, bound to a device; no JWT. Passwords and PINs use Argon2id.
- **Relays and discovery:** n0's public iroh relays and discovery by default, listed in the [network calls](../network-calls.md) document, replaceable by self-hosted relays or turned off.
- **No web interface on the server.** Admin tasks are done in the apps or with `lartheca admin …` inside the container, which is also the recovery path.

Full design: [access, devices, accounts and profiles over iroh](../design/2026-12-03-access-iroh-accounts-design.md).

## Consequences

- Clients need iroh: a shared Rust client core, used from Flutter through `flutter_rust_bridge` and from the tvOS app through UniFFI. A throwaway spike checks iOS, tvOS and Android first.
- The OpenAPI contract replaces `/auth/login` and `/auth/refresh` (still alpha, no client yet) with setup, devices, sessions, accounts, profiles and invitations.
- Third-party players that only speak HTTP (Infuse, Kodi) cannot reach the server in V1.
- The server's iroh key lives in `/config`; losing it means re-pairing every device.
- The Rust toolchain moves to at least 1.91 (iroh 1.6).
- V1.1 (remote access) is folded into V1.
