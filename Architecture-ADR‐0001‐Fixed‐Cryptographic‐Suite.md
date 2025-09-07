# ADR-0001: Fixed Cryptographic Suite (No Negotiation)

**Status:** Accepted

## Context
SSH and TLS both suffer from cipher negotiation complexity, which creates downgrade vectors, config sprawl, and long deprecation cycles.

## Decision
qsh v1 defines a **single mandatory cryptographic suite**:
- Hybrid KEM: X25519 + ML-KEM-768
- Hybrid signatures: Ed25519 + ML-DSA-44
- HKDF-SHA-384
- XChaCha20-Poly1305

No cipher negotiation is allowed in v1.

## Consequences
- Removes downgrade attacks and interoperability friction.
- Keeps spec short and auditable.
- Any new crypto requires a version bump (e.g. qsh v2).