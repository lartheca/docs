# Network calls

Every outbound network call the Lartheca server or apps can make, as required by [ADR-0010](adr/0010-privacy-byok.md). A contribution that adds a call updates this page in the same pull request.

| Component | Destination | When | What it sees | How to change or turn off |
|---|---|---|---|---|
| Server and apps (iroh) | n0's public relay servers | When a direct connection between an app and the server is not possible (NAT, CGNAT) and while it is being set up | End-to-end encrypted traffic, which device NodeIDs talk to each other, their IP addresses and traffic volume | `LARTHECA_IROH_RELAYS` for self-hosted relays, or turn relays off (direct connections only) — [ADR-0014](adr/0014-iroh-device-access.md) |
| Server and apps (iroh) | n0's public discovery service (DNS) | At startup and while running, to publish and look up NodeID addresses | The server's NodeID and its current addresses | Turned off with the relays, or replaced by self-hosted relays and direct addresses |

| Go server (draft #22) | https://api.themoviedb.org/3/authentication | Explicit administrator connection test | Personal API key (query) or Bearer token, server IP, user agent | Remove stored TMDB credential; do not invoke test |
| Go server (draft #22) | https://api.themoviedb.org/3/discover/movie, /discover/tv, /search/movie, /search/tv | Opening discovery, refreshing, searching or paging | Personal credential, search text, language, page, server IP | Remove stored TMDB credential; discovery then unavailable |
| Go server (draft #22) | https://webservice.fanart.tv/v3/movies/550 | Explicit administrator connection test | Personal key in api-key header, server IP, fixed movie ID | Remove stored Fanart.tv credential |

Provider calls are HTTPS, fixed destinations, no redirects and bounded timeouts. They are not tunneled over iroh; the native client communicates with the Lartheca server over iroh. Provider keys are not returned to clients. No functional Arr calls or metadata artwork downloads are implemented in this snapshot. No telemetry is intended; this table describes inspected application paths, not an independent network audit.
