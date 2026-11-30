# ADR-0008: Dedicated native Swift app for tvOS

- **Status:** Accepted
- **Date:** 2026-11-30

## Context

Flutter does not officially support tvOS. Community ports exist but carry a maintenance risk, and Apple TV users expect native focus behavior, AVPlayer playback, HDR and Dolby Vision handling.

## Decision

tvOS gets a dedicated SwiftUI app using AVPlayer, in `tvos/` inside the client repository. It consumes the same OpenAPI contract through a generated Swift client (ADR-0005). The community Flutter tvOS port may be re-evaluated later; switching would require a new ADR.

## Consequences

- Best possible playback quality and platform integration on Apple TV.
- A second UI codebase to maintain; its scope is limited to browsing, playback and settings.
- Features reach tvOS after the Flutter clients; the gap is tracked in the roadmap.
