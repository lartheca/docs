# ADR-0011: Licensing of server and client

- **Status:** Proposed
- **Date:** 2026-11-30

## Context

Current licenses:

| Repository | License |
|---|---|
| `server` | AGPL-3.0 |
| `client` | GPL-3.0 |
| `docs` | CC BY 4.0 |
| `.github` | MIT |

**Server — AGPL-3.0.** Appropriate: anyone offering a modified Lartheca server as a network service must publish their changes. Dependencies must stay AGPL-compatible; FFmpeg is called as a separate executable, which avoids linking issues.

**Client — GPL-3.0: a problem for app stores.** Apple's App Store terms add usage restrictions that conflict with the GPL's ban on further restrictions; this is why VLC was removed from the App Store in 2011. Google Play and the Microsoft Store are less exposed but not fully clear. A copyright holder can publish their own code in a store regardless, but **as soon as external contributions are accepted under GPL without a contributor agreement, the project can no longer legally publish in the App Store**.

## Options

| Option | Store publishing | Protection against proprietary forks | Contributor friction |
|---|---|---|---|
| **A. MPL-2.0 for the client** | Compatible | File-level copyleft: modified files must stay open | None |
| **B. Keep GPL-3.0 + CLA** | The project can publish; forks cannot | Strong | Every contributor signs a CLA |
| **C. GPL-3.0 + App Store exception** | Compatible | Strong | None, but every contributor must agree to the exception |

## Recommended decision

**Option A: relicense the client under MPL-2.0** before the first external contribution. It is store-compatible, keeps modified files open, requires no CLA, and is already used by media projects for this reason. The server stays AGPL-3.0.

## Consequences

- To be applied in `client/LICENSE` and in this documentation once accepted.
- The change is only free now: no external contributor has yet submitted code under GPL-3.0.

*This ADR is a technical analysis, not legal advice.*
