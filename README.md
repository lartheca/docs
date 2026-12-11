# Lartheca Documentation

> Your media. Your server. Your rules.

Lartheca is a self-hosted, open-source and sovereign media platform: one server, native client apps, and a single interface to drive the *arr suite.

**Project status (2026-12-10):** development alpha. Native macOS access, branding and credential administration have been locally demonstrated; discovery is in draft testing. No public V1 yet. Target: 2026-12-30, conditional on release gates. See [development status](development-status.md) for verified milestones and open work.

## Contents

| Document | What it covers |
|---|---|
| [Development status](development-status.md) | Current milestones, tests, open PRs and limitations |
| [Testing](testing.md) | Repeatable local and CI checks, safety and release gates |
| [Contributing](CONTRIBUTING.md) | Development workflow and local testing |
| [Vision](vision.md) | Why Lartheca exists, founding principles, the five media universes |
| [Architecture](architecture.md) | Server (Go + Rust), clients (Flutter + native), data, deployment |
| [Roadmap](roadmap.md) | V0, V1, V1.1 and V2+ scope |
| [Architecture Decision Records](adr/README.md) | Every structural decision, its context and its consequences |
| [Designs](design/) | Detailed designs approved for implementation |
| [Network calls](network-calls.md) | Every outbound connection the server and apps can make |

## Repositories

| Repository | Content | License |
|---|---|---|
| [`server`](https://github.com/lartheca/server) | Go core, Rust media engine, Docker image | AGPL-3.0 |
| [`client`](https://github.com/lartheca/client) | Flutter apps and native integrations | MPL-2.0 ([ADR-0011](adr/0011-licensing.md)) |
| [`docs`](https://github.com/lartheca/docs) | This documentation | CC BY 4.0 |
| [`.github`](https://github.com/lartheca/.github) | Organization profile and community files | MIT |

## Contributing to the docs

Any structural change to the project starts with a new ADR in [`adr/`](adr/), using the [template](adr/template.md). An accepted ADR is never edited afterwards: it is superseded by a new one.
