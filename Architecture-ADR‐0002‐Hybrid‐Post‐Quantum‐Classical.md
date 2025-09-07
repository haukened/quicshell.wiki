# ADR-0002: Hybrid Post-Quantum + Classical

**Status:** Accepted

## Context
Relying on a single algorithm family risks catastrophic breakage if either classical or post-quantum primitives are compromised.

## Decision
qsh uses **hybrid crypto in AND-mode**:
- Both X25519 and ML-KEM-768 must succeed to derive the shared secret.
- Both Ed25519 and ML-DSA-44 signatures must verify.

## Consequences
- Provides resilience: attacker must break both families.
- Slightly larger key and signature sizes.
- Aligns with NIST guidance during PQ transition.