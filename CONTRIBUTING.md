# Contributing to Lartheca

Lartheca is an early-stage self-hosted media platform. Read the [vision](vision.md), [architecture](architecture.md), [roadmap](roadmap.md), [development status](development-status.md) and accepted [ADRs](adr/) before proposing structural changes.

## Workflow

1. Discuss scope in an issue in the relevant repository; check existing pull requests to avoid duplicate work.
2. Fork or create a topic branch from the appropriate base. Never commit directly to main.
3. For API changes, edit the contracts first. For schema changes, add matching numbered migrations for both SQLite and PostgreSQL; never rewrite merged migrations.
4. Add focused tests and run the relevant checks. Report commands, platform and actual results in the PR.
5. Update the repository changelog and affected README, configuration, contracts, architecture or roadmap. Update the public development status when a milestone changes. Label proposed work and unverified tests explicitly.
6. Open a focused PR in English. Explain risks, compatibility, dependencies, and any remaining work. Keep unfinished changes in draft.

Structural decisions require an ADR. Do not add dependencies without maintainer review of purpose and license. Never publish credentials, bootstrap tickets, private keys (including provider-vault.key) or personal media.

## Local server development

Use [testing.md](testing.md) for the current integration branches, macOS signing precautions, vault testing and the functional regression matrix. Do not report a health check as a successful end-to-end test.

Use Docker with Linux containers: OrbStack on macOS, Docker Desktop on macOS/Windows, or Docker Engine on Linux. Both linux/amd64 and linux/arm64 are target image architectures. Host networking and hardware acceleration differ by platform.

Clone https://github.com/lartheca/server and follow its README. Use a disposable configuration directory and synthetic or legally owned media for tests. Keep local Compose overrides, databases and keys outside version control.

From the server repository, configure media paths in a local Compose override, then run:

```sh
docker compose up --build -d
docker compose exec lartheca curl -fsS http://127.0.0.1:7700/api/v1/health
```

The example targets the iroh packaging branch or a later revision containing it. Check the README for the branch being tested. Health checks verify startup only.

For native development use the toolchain versions pinned by the server, protoc, FFmpeg and, for the AWS-LC experimental branch, CMake. Run `make check`; run store tests against both databases using the documented PostgreSQL test environment. CI also validates contracts and builds both image architectures.

## Security reports

Do not disclose exploitable vulnerabilities in public issues. Use GitHub private vulnerability reporting if enabled; otherwise contact the maintainers privately before publishing details. Never include secret values in logs or PRs.

## Documentation

Documentation is written in English. Accepted ADRs are superseded rather than rewritten. Keep implementation status honest: distinguish design, draft PR, merged code, local test, CI and release.
