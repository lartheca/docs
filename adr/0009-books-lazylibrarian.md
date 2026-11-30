# ADR-0009: LazyLibrarian instead of Readarr for books and audiobooks

- **Status:** Accepted
- **Date:** 2026-11-30

## Context

The Reading and Audiobooks universes need an acquisition backend. Readarr was the *arr-family option, but the Servarr team retired it in June 2025: its metadata service became unusable and the repository was archived. Community forks exist (Chaptarr, Readarr Redux), but they are young and their long-term maintenance is uncertain.

## Decision

Lartheca integrates **LazyLibrarian** for ebooks, audiobooks, magazines and comics. It is long-running, actively maintained and handles both ebooks and audiobooks in one instance. Metadata comes from OpenLibrary with the user's own configuration (ADR-0010).

The integration sits behind a generic "book acquisition provider" interface in `integrations/`, so a Readarr-compatible fork can be added as a second provider without changing the core.

## Consequences

- No dependency on a retired project.
- LazyLibrarian has its own API rather than the *arr API; the adapter costs more work than a Readarr-compatible one.
- Indexers are configured in LazyLibrarian directly (no native Prowlarr sync); Lartheca's setup flow must guide the user through it.
