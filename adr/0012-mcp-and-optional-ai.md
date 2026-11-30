# ADR-0012: MCP gateway and optional AI

- **Status:** Accepted
- **Date:** 2026-11-30

## Context

Administrators may want to manage Lartheca with an AI assistant (requests, invitations, library maintenance). AI must never become a dependency, and an assistant must not bypass permissions.

## Decision

- Every feature works without AI.
- From V2, `server-go` exposes an MCP endpoint at `/mcp`, disabled by default.
- Authentication uses OAuth 2.1; an MCP session acts as a specific user and goes through exactly the same permission checks as any client.
- Destructive or sensitive actions (deleting media, changing permissions, creating invitations beyond a limit) require explicit confirmation by the user.
- All MCP actions are written to an audit log.

## Consequences

- The MCP gateway is a thin layer over existing services, not a parallel API.
- The permission model of ADR-0001 must express fine-grained scopes usable by MCP tokens.
