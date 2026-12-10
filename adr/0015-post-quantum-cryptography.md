# ADR-0015: Post-quantum cryptography and crypto agility

- **Status:** Proposed
- **Date:** 2026-12-10

## Context

Lartheca protects long-lived private media, account credentials and library metadata. An adversary may record encrypted traffic today and attempt to decrypt it with a future quantum computer. A separate threat is future active impersonation of devices or servers.

The current server pins iroh 1.6.0 and rustls 0.23.48; its lockfile selects ring 0.17.14, not AWS-LC. Its iroh identities are Ed25519. The current configuration therefore must not be described as post-quantum secure. Hybrid key establishment does not make classical authentication quantum resistant.

## Decision proposed

- Target hybrid X25519 + ML-KEM-768 for end-to-end iroh TLS 1.3 key establishment in V1, on direct and relayed connections. Use maintained upstream implementations, not a custom handshake.
- Require hybrid negotiation for Lartheca peer sessions in strict mode, with no silent classical fallback. Prefer strict mode by default once end-to-end and platform compatibility is demonstrated. Any compatibility mode must be explicit, observable, documented and never silently enabled. If the required guarantee cannot be enforced, do not claim it.
- Evaluate the iroh AWS-LC provider and rustls post-quantum configuration on the pinned version; verify the provider, features, negotiated group, relay behavior and build requirements before changing production dependencies. An AWS-LC provider alone is not proof of hybrid negotiation.
- Treat relay HTTPS, discovery, external provider HTTPS and optional PostgreSQL TLS as separate transport boundaries. A relay carrying end-to-end hybrid-encrypted peer traffic need not itself negotiate a hybrid outer connection for payload confidentiality; metadata and relay authentication are separate risks.
- Retain Ed25519 identities for upstream compatibility only while clearly documenting that future active quantum impersonation remains possible. Evaluate upstream post-quantum identity support and standardized ML-DSA (FIPS 204), with authenticated migration and explicit revocation. Do not invent a signature protocol or silently replace trusted identities.
- Keep internal database identifiers independent of cryptographic keys. Version identity encodings, tickets and encrypted envelopes as needed. Do not assume future public keys fit a 64-character hexadecimal field; the current NodeID format validation remains correct for current iroh.
- Use AES-256-GCM for the planned secrets vault, with unique nonces per key, authenticated versioned envelopes, protected master keys and a rotation/recovery procedure. This is a target, not evidence that the vault is implemented.
- Use Argon2id with random salts and versioned, benchmarked cost parameters for passwords and PINs. Rate-limit PIN and password attempts, including across devices. Low-entropy PINs cannot become quantum resistant merely by hashing.
- Generate session, bootstrap, pairing, invitation, unlock and streaming tokens from a cryptographically secure random source with at least 256 bits of entropy; persist only suitable cryptographic digests for verification. Bind tokens to their intended scope, expire and revoke them, and avoid logging them (except the explicitly authorized first-run bootstrap delivery defined by ADR-0014, which must be protected and short-lived).
- Use established cryptographic libraries and protocol-defined key derivation; no custom primitives. Document algorithm and key lifecycle, dependency review and upgrade procedures.
- SQLite, PostgreSQL, media files, client caches and backups are separate at-rest security boundaries. Document encrypted host storage, backup and database deployment requirements; do not claim whole-database or media encryption merely because the secrets vault is encrypted.

## Verification and release gates

1. Confirm upstream provider APIs and licenses; pin reviewed dependencies and update lockfiles reproducibly.
2. Test hybrid negotiation on real peer handshakes, including direct and relayed paths. In strict mode a classical-only peer must fail; test downgrade rejection and ensure alternate entry points do not bypass policy.
3. Build and test Linux amd64/arm64 Docker images and native client targets (Android, iOS, tvOS, macOS, Windows, Linux). Measure startup, handshake latency and memory; document unsupported targets.
4. Verify session/token entropy, hashing, revocation and device/profile binding. Test secret envelope tampering, nonce handling, key rotation and backup recovery once implemented.
5. Keep an inventory of remaining classical authentication, external transport and at-rest limitations. No blanket "quantum-safe" or FIPS certification claim without evidence.

## Consequences

The V1 transport may need new native build tools and platform-specific validation. Strict mode may reject older peers. Full post-quantum authentication depends on upstream capabilities and a reviewed identity migration; it is not delivered by this ADR. The Go/Rust responsibility split and iroh-only entry point remain unchanged.

## References

- NIST FIPS 203: https://csrc.nist.gov/pubs/fips/203/final
- NIST FIPS 204: https://csrc.nist.gov/pubs/fips/204/final
- iroh post-quantum key exchange: https://www.iroh.computer/blog/iroh-post-quantum-handshakes
- iroh identity and PQC roadmap: https://www.iroh.computer/blog/iroh-the-nsa-and-pqc
