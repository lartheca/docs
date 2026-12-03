# Network calls

Every outbound network call the Lartheca server or apps can make, as required by [ADR-0010](adr/0010-privacy-byok.md). A contribution that adds a call updates this page in the same pull request.

| Component | Destination | When | What it sees | How to change or turn off |
|---|---|---|---|---|
| Server and apps (iroh) | n0's public relay servers | When a direct connection between an app and the server is not possible (NAT, CGNAT) and while it is being set up | End-to-end encrypted traffic, which device NodeIDs talk to each other, their IP addresses and traffic volume | `LARTHECA_IROH_RELAYS` for self-hosted relays, or turn relays off (direct connections only) — [ADR-0014](adr/0014-iroh-device-access.md) |
| Server and apps (iroh) | n0's public discovery service (DNS) | At startup and while running, to publish and look up NodeID addresses | The server's NodeID and its current addresses | Turned off with the relays, or replaced by self-hosted relays and direct addresses |

No other outbound call exists yet. Metadata providers (TMDB and others) and the *arr suite are added here when they are integrated; they use the user's own keys and servers.
