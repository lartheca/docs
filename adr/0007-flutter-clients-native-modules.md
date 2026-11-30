# ADR-0007: Flutter clients with native modules; PWA abandoned

- **Status:** Accepted
- **Date:** 2026-11-30

## Context

Lartheca targets Android, iOS, Windows, macOS, Linux and TVs. Writing a separate native app per platform is out of reach for an open-source project. A PWA was considered and abandoned: limited background downloads, weak media integration and poor TV support.

## Decision

- One Flutter (Dart) codebase for Android, iOS, Windows, macOS and Linux.
- Video playback through media_kit (libmpv), which plays most formats without server transcoding.
- Platform-specific features (biometrics, keychain, AirPlay, Picture-in-Picture, background downloads) are native modules in `native/`, exposed through documented platform channels.
- Android TV uses the Flutter client with a dedicated remote-control focus/navigation layer.
- tvOS: see ADR-0008.

## Consequences

- A contributor who only knows Dart can work on the whole client experience.
- Each platform channel must have a written interface (method names, arguments, errors) in the client repository.
- Native modules are kept thin; logic stays in Dart unless it cannot.
