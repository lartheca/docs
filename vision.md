# Vision

## The problem

Running a personal media server today means stitching together many separate tools: Jellyfin or Plex for playback, Overseerr for requests, Radarr and Sonarr for movies and series, Prowlarr for indexers, Wizarr for invitations, Navidrome for music, Audiobookshelf for audiobooks, Kavita or Komga for books and comics. Each has its own interface, its own accounts and its own resource footprint. Commercial platforms are simpler, but they collect data and depend on a central service.

## What Lartheca is

Lartheca brings these features together in one ecosystem with one user experience:

- a lightweight server, shipped as a single Docker image;
- native client apps on every major platform;
- a single interface to search, request, follow and play media, with the *arr suite doing the acquisition behind the scenes.

Lartheca does not replace the *arr suite. It integrates it and drives it, so users never have to open the *arr interfaces themselves.

## Founding principles

| Principle | Commitment |
|---|---|
| **Self-hosting** | Users run their own infrastructure. |
| **Privacy** | No telemetry, no mandatory data collection, no hidden network calls. |
| **Open source** | Source code is public, modifiable and auditable. |
| **BYOK** | Users bring their own API keys for optional free-access providers, subject to terms and quotas. Lartheca ships no shared keys or mandatory paid subscriptions. |
| **Sovereignty** | No mandatory central Lartheca server. Everything works without us. |
| **Native apps** | Each platform gets an experience that feels at home on it. |
| **Optional AI** | Every feature works without any AI. AI is an add-on, never a requirement. |
| **Lightweight** | The server must run comfortably on modest hardware (8 GB RAM machines, small NAS). |
| **Simple deployment** | One Docker image for the server. |
| **Build it right once** | Structural choices are made up front rather than deferred and rewritten later. |

## The five media universes (target)

| Universe | Content | Integrations | Phase |
|---|---|---|---|
| **Video** | Movies and series (MKV, MP4), Direct Play, HLS transcoding, subtitles, resume | Radarr, Sonarr, Prowlarr, TMDB | V1 |
| **Music** | Artists, albums, tracks | Lidarr, Last.fm | V2+ |
| **Reading** | Ebooks, PDF, EPUB, manga, comics (CBZ/CBR), page sync | LazyLibrarian, OpenLibrary | V2+ |
| **Audiobooks** | Long-form listening, position sync | LazyLibrarian | V2+ |
| **Private / restricted** | Isolated local libraries, invisible to unauthorized users, PIN protection | Local metadata; additional providers not committed | V2+ |

All universes share one foundation: authentication, permissions, search, libraries and progress sync. This foundation is designed for all five universes from V1, even though only Video ships first (see [ADR-0001](adr/0001-build-for-the-target-architecture.md)).

Current implementation and release gates are tracked in [development status](development-status.md) and [roadmap](roadmap.md).

## Who it is for

- Self-hosters who want one coherent system instead of a dozen web interfaces.
- Families and friend groups sharing a server, with clear per-user permissions.
- Contributors who want to improve a media platform in mainstream languages (Go, Rust, Dart).
