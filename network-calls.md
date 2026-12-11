# Network calls

Every outbound network call the Lartheca server or apps can make, as required by [ADR-0010](adr/0010-privacy-byok.md). A contribution that adds a call updates this page in the same pull request.

| Component | Destination | When | What it sees | How to change or turn off |
|---|---|---|---|---|
| Server and apps (iroh) | n0's public relay servers | When a direct connection between an app and the server is not possible (NAT, CGNAT) and while it is being set up | End-to-end encrypted traffic, which device NodeIDs talk to each other, their IP addresses and traffic volume | `LARTHECA_IROH_RELAYS` for self-hosted relays, or turn relays off (direct connections only) — [ADR-0014](adr/0014-iroh-device-access.md) |
| Server and apps (iroh) | n0's public discovery service (DNS) | At startup and while running, to publish and look up NodeID addresses | The server's NodeID and its current addresses | Turned off with the relays, or replaced by self-hosted relays and direct addresses |

| Server (integration configuration) | Administrator-configured Prowlarr, Sonarr, Radarr Web API | When the administrator tests or saves a connection or refreshes the integration status (GET /api/v1/system/status for Prowlarr, GET /api/v3/system/status for Sonarr and Radarr); Radarr/Sonarr also supply folder and quality profile choices via GET /api/v3/rootfolder and GET /api/v3/qualityprofile (automatic selection at request time); authorized acquisition uses the configured service. Administrator download settings use GET /api/v3/qualitydefinition, and explicit size edits use GET/PUT /api/v3/qualitydefinition/{id} on supported versions | Server IP, user-provided API key, and for authorized acquisition the selected media identity and operator-selected import settings | Remove the configuration in Integrations or remove the operator environment override; HTTPS recommended; private HTTP is explicit opt-in |
| Server (qBittorrent) | Administrator-configured qBittorrent Web API v2 | When the administrator tests/saves/refreshes the integration: POST /api/v2/auth/login, GET /api/v2/app/version, GET /api/v2/transfer/info, GET /api/v2/torrents/info?filter=downloading, POST /api/v2/auth/logout | Server IP, Web UI username/password, ephemeral session cookie; server reads only aggregate download information for the administrator UI | Remove the connection from Integrations; no direct client-to-provider traffic, no redirects; HTTPS recommended |

These integration calls become available with the corresponding server implementation. No shared credentials or telemetry are used.
