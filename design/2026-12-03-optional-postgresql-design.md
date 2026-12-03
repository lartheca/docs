# Optional PostgreSQL, SQLite by default — design

Status: approved by the maintainer · 2026-12-03 · scope: `lartheca/server` (`server-go`), `lartheca/docs` (new ADR)

## Intent

Self-hosters who already run a PostgreSQL server must be able to put Lartheca's data there, to centralize and back it up with the rest. Nobody else should notice: a default installation keeps a local SQLite file and needs nothing more.

## Goals

- One setting chooses the database: `LARTHECA_DATABASE_URL`.
  - empty: SQLite file `lartheca.db` in `LARTHECA_CONFIG_DIR` (today's behaviour);
  - `sqlite:/absolute/path.db`: SQLite file elsewhere (another local volume);
  - `postgres://…` or `postgresql://…`: PostgreSQL;
  - anything else: the server refuses to start with a clear message.
- Every feature behaves the same on both databases, and CI proves it.

## Non-goals

- Other databases (MySQL, MariaDB…).
- Moving an existing installation's data from SQLite to PostgreSQL or back (possible later as a CLI command).
- Running several Lartheca servers on one database.

## Anti-goals

- PostgreSQL required, or the default image getting heavier or harder to start.
- Two diverging code bases where a feature exists on one database only.

## Constraints

- ADR-0006 chose SQLite only. A new ADR in `lartheca/docs` ("SQLite by default, optional PostgreSQL") amends it; this design depends on it. Decision by the maintainer, 2026-12-03.
- `CLAUDE.md`: standard library first, merged migrations are never edited, the image builds with `CGO_ENABLED=0` and Go 1.24.
- SQLite still must not sit on a network share (SMB/NFS); the docs already say so.

## Approaches

1. **Hand-written SQL, one code path, a thin dialect layer (chosen).** Queries stay in `internal/store` as today, written in the subset both databases accept. The layer rewrites `?` placeholders to `$n` for PostgreSQL and converts the few differing types (timestamps, booleans) in one place. Each database has its own migration files.
   - Keeps the code reviewable and dependency-light.
   - Costs some care: every new query must run on both, which the dual test run enforces.
2. **ORM or query builder** (for example `bun`). Hides dialects, but is a large dependency against the "standard library first" rule, and makes the SQL harder to review.
3. **`sqlc` with two engines.** Generates typed code, but needs the queries written twice (once per engine) plus a generation step.

Choice: 1, made by Claude since the maintainer handed over the how. Option 3 can be revisited if the query count grows past what hand-written SQL handles comfortably.

## Design

- **Driver:** `github.com/jackc/pgx/v5/stdlib` through `database/sql` (MIT, pure Go). Pin the newest version that builds with Go 1.24.
- **Migrations:** `migrations/sqlite/` and `migrations/postgres/`, the same numbered versions in both folders.
  - `0001_init.sql` moves to `migrations/sqlite/` unchanged. Its version name stays `0001_init`, so installed databases see nothing new.
  - `migrations/postgres/0001_init.sql` is the equivalent schema in PostgreSQL types: `boolean`, `timestamptz`, `jsonb`, and `citext` or a lower-case unique index for case-insensitive usernames.
  - `LARTHECA_MIGRATIONS_DIR` points at the parent folder, and the store picks the subfolder for its database.
- **Connections:** SQLite keeps one connection (WAL, `busy_timeout`). PostgreSQL uses a small pool (default 10, setting `LARTHECA_DATABASE_MAX_CONNS`).
- **Startup:** the connection string is never logged, since it contains a password. The log shows only the database kind and host.
- **CLI and API** use the same store, so every later feature (accounts, devices…) works on both databases with no extra code.
- **Docker:** nothing to add for SQLite users. `compose.yaml` gets a commented example of `LARTHECA_DATABASE_URL`.

## Testing

- Store tests run against SQLite always, and against PostgreSQL when `LARTHECA_TEST_POSTGRES_URL` is set.
- CI runs a pinned `postgres` service container, sets that variable, and fails if it is missing. Locally, the PostgreSQL run is skipped without the variable.
- The `contracts` job validates both migration folders: `sqlite3` for SQLite, the PostgreSQL service for PostgreSQL.

## Left to the builder

- The exact dialect helper API and where type conversion lives.
- How the store tests are parameterized over both databases.
- The PostgreSQL version pinned in CI (a supported major version).
