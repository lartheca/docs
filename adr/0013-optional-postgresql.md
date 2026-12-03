# ADR-0013: SQLite by default, optional PostgreSQL

- **Status:** Accepted
- **Date:** 2026-12-03

## Context

[ADR-0006](0006-sqlite-wal.md) chose SQLite so that a default installation needs no database service, and kept PostgreSQL as a possible later addition. Self-hosters who already run a PostgreSQL server want to keep Lartheca's data there, to centralize and back it up with their other services. Refusing them goes against the self-hosting principle; making PostgreSQL mandatory goes against "lightweight" and "simple deployment".

## Decision

- SQLite in WAL mode in `/config` stays the default, and ADR-0006 applies to it unchanged.
- PostgreSQL is supported as an option, chosen by one setting: `LARTHECA_DATABASE_URL`.
- Both databases are first-class: every feature works on both, and CI runs the store tests against both.
- One hand-written SQL code path with a thin dialect layer, and one migration folder per database with the same numbered versions. Design: [optional PostgreSQL](../design/2026-12-03-optional-postgresql-design.md).
- Out of scope: other databases, and moving data between SQLite and PostgreSQL (a possible later CLI command).

## Consequences

- Every new query and migration is written and tested for both databases.
- CI needs a PostgreSQL service.
- A PostgreSQL installation is backed up with the user's PostgreSQL tooling; `/config` still holds the server identity and the key vault.
