# Testing and release verification

Updated 2026-12-10. Use development branches only for alpha testing. See [development status](development-status.md).

## Local environment

Maintainer reference: ARM64 macOS, OrbStack Linux containers, Flutter 3.50.1, Dart 3.14.0, Xcode 27, Go 1.24+, rustup Rust 1.99.1 and CMake. Keep personal Xcode signing settings, development media, database, Compose overrides and credentials outside published commits.

Clone server and client as siblings. Current integration branches are server appearance/1-contract (PR #22) and client native/iroh-core (PR #3). Verify branch and clean working tree before pulling; never discard local signing changes or force reset. If local gofmt changes block a pull, inspect git diff and stash only the affected formatting files, retaining the stash until reviewed.

## Server checks

From the server repository:

```sh
git status --short
git pull --ff-only
cd server-go
go test ./...
go vet ./...
go test -v ./internal/vault
gofmt -l .
cd ..
make rust-test
```

Apply gofmt to modified Go files and submit the formatting on the topic branch. Run the full CI with PostgreSQL (LARTHECA_TEST_POSTGRES_URL and LARTHECA_TEST_REQUIRE_POSTGRES), contracts and both image architectures. A local SQLite result is not PostgreSQL evidence.

For the maintainer's existing local Compose override:

```sh
docker compose -f compose.yaml -f ../dev/compose.local.yaml up --build -d
docker exec lartheca curl -fsS http://127.0.0.1:7700/api/v1/health
```

Other contributors must create their own override and use disposable data. Keep existing volumes. Health does not prove authentication or playback. Never share bootstrap tickets, raw logs containing credentials, database files or private keys.

## Client checks

```sh
git status --short
git pull --ff-only
flutter pub get
flutter analyze
flutter test
cd native/iroh-core
cargo fmt --check
cargo check --locked
cargo clippy --locked -- -D warnings
cargo test --locked
cd ../..
flutter run -d macos
```

The macOS build embeds the Rust library using tool/build_macos_core.sh. The local Apple Development signing/provisioning and Keychain entitlement were required on the maintainer machine; do not commit personal signing IDs or disable Keychain security. Actual iOS and other native platform tests are still required.

## Functional regression matrix

| Test | Expected result |
| --- | --- |
| First setup on disposable database | One administrator; replay rejected |
| Restart client | Paired server and account restored; PIN required independently |
| Wrong PIN, expired unlock, revoked device/session | Access denied server-side |
| Ordinary account or delegated approver | Cannot administer server credentials or branding |
| Secondary profiles | Create/edit/avatar/delete; restricted discovery denied |
| Branding | Publish and refresh; invalid/oversized asset rejected |
| Vault | Save dummy key, replace, delete, restart and verify presence; no key returned |
| Provider test | Fake credential rejected or provider unavailable; real credential accepted when service reachable |
| TMDB discovery | Popular films and series, title search, pagination, details; no adult-marked results or request button |
| Missing provider / provider errors | Clear unavailable state; local library must remain independent (target) |
| Requests | Currently absent; later require enabled, validated matching integration and authorized profile |
| Backup/restore | Recover SQLite or PostgreSQL and corresponding identity/vault key; verify restored authentication and credentials (pending) |
| Media playback | Device-bound authorization, Range, subtitles, resume, revocation (pending) |
| Network security | Direct and relay paths, hybrid negotiated group, classical-only rejection (pending) |

Record platform, exact commit, commands, actual outcomes and limitations. Do not equate compilation with functional coverage. Use only synthetic or lawfully accessible media. The latest status is in development-status.md.
