# ADR-0010: No telemetry, bring your own keys

- **Status:** Accepted
- **Date:** 2026-11-30

## Context

Sovereignty and privacy are founding principles. Many media servers send usage data, depend on a central account service, or ship shared API keys that tie every installation to the vendor.

## Decision

- No telemetry, analytics or crash reporting is sent anywhere by default. Any future diagnostic feature is opt-in, explicit and documented.
- No mandatory Lartheca account or central server.
- Users bring their own keys for TMDB, TPDB, StashDB, Last.fm and any other provider. Lartheca ships no shared keys.
- Keys are stored in the server's encrypted vault (AES-256-GCM) and never sent to clients.
- Every outbound network call is listed in a public "network calls" document, kept up to date by CI review.

## Consequences

- Setup asks the user to create provider keys; the first-run wizard must make this easy, with direct links and validation.
- Without a key, the affected feature degrades gracefully (local metadata only) rather than failing.
- Contributors cannot add an outbound call without updating the network calls document.
