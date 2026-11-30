# ADR-0006: SQLite in WAL mode as the server database

- **Status:** Accepted
- **Date:** 2026-11-30

## Context

The server must run on modest hardware with a single Docker image and no extra service to administer. A personal or family media server has few concurrent writers.

## Decision

- SQLite in WAL mode, stored in `/config`.
- Schema changes go through versioned migrations in `migrations/`, applied at startup.
- A single write path in `server-go`; `stream-rust` never accesses the database.
- The data access layer stays behind repository interfaces, so another engine (PostgreSQL) can be added later without touching business logic.

## Consequences

- No database service to install or back up separately: backing up `/config` is enough.
- `/config` must sit on local storage, not a network share, because SQLite locking is unreliable over SMB/NFS. This is documented in the install guide.
- Very large multi-user deployments may eventually need PostgreSQL; the repository layer keeps that door open.
