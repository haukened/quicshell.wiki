## Purpose

This document collects all Architecture Decision Records (ADRs) made for the project. Each ADR captures a significant architectural decision along with its context, the decision itself, and its consequences. This helps maintain a clear history of why decisions were made, facilitating future understanding and evolution of the system.

---

## ADR-0000: CLEAN/SOLID/Testability

**Context**  
The codebase needs to be maintainable, scalable, and testable. Adhering to well-known principles such as CLEAN architecture and SOLID principles ensures separation of concerns, modularity, and ease of testing.

**Decision**  
Adopt CLEAN architecture and SOLID principles throughout the codebase. Emphasize testability by designing components with clear boundaries and dependencies that can be easily mocked or stubbed in tests.

**Consequences**  
- Improved code maintainability and readability.  
- Easier to write unit and integration tests.  
- Facilitates future refactoring and feature additions.  
- Potential initial overhead in designing interfaces and abstractions.

---

## ADR-0002: Implementation Language — Rust

**Status:** Accepted

**Context**  
qsh is a security‑critical transport and identity system. The implementation must minimize memory‑safety bugs, support modern transports (QUIC), integrate strong cryptography (including post‑quantum), and deliver predictable performance under load. We compared Go and Rust given team experience and ecosystem maturity.

**Decision**  
Implement the reference server (`qshd`) and client (`qsh`) in **Rust**.

Rationale:  
- **Memory safety without GC:** Rust’s ownership/borrowing model eliminates use‑after‑free, double‑free, and data‑race classes at compile time, while avoiding GC pauses that can impact latency‑sensitive I/O.  
- **Mature QUIC stacks:** First‑class libraries such as **quinn** and **s2n‑quic** enable robust QUIC/UDP on `22/udp` with connection migration and HTTP/3 interop where needed.  
- **Crypto ecosystem:** High‑quality crates (**RustCrypto**, `ring`) and clean FFI to PQ libs (e.g., **pqclean**, **liboqs**) support the fixed suite: X25519, Ed25519, ML‑KEM‑768, ML‑DSA‑44, XChaCha20‑Poly1305, HKDF‑SHA‑384 (canonical labels—avoid informal names like “Kyber” / “Dilithium” in code paths to preserve clarity).  
- **Tooling for correctness:** `cargo`, `clippy`, `miri`, property testing (`proptest`/`quickcheck`), and fuzzing (`cargo-fuzz`/libFuzzer/AFL++) fit our security posture.  
- **Performance & ergonomics:** Zero‑cost abstractions, `no_std` potential for constrained targets, and async I/O (`tokio`/`async-std`) for high‑concurrency servers.

**Consequences**  
- **Pros**  
  - Strong compile‑time guarantees reduce entire classes of vulnerabilities.  
  - Excellent QUIC and async ecosystems for our transport model.  
  - Direct integration with C PQ implementations when needed; constant‑time primitives available; support for memory zeroization (`zeroize`).  
  - Deterministic latency profile (no GC) for interactive shells.  
- **Cons / Mitigations**  
  - **Learning curve:** adopt a narrow, documented subset; code reviews enforce idioms; pair with design docs and examples.  
  - **Compile times:** use workspaces, incremental builds, and CI caching.  
  - **Unsafe boundaries:** isolate in small, well‑audited modules with explicit safety docs and fuzz/property tests.  
- **Neutral**  
  - The protocol spec remains **language‑agnostic**. Alternate implementations (e.g., Go) are welcome, but the **Rust reference** defines canonical behavior and test vectors.

---

## ADR-0003: Fixed Cryptographic Suite (No Negotiation)

**Context**  
Most secure protocols (e.g., TLS, SSH) support cryptographic negotiation, but this increases complexity, attack surface, and interoperability failures. qsh prioritizes simplicity and strong security defaults over legacy compatibility.

**Decision**  
qsh uses a **fixed, non-negotiable cryptographic suite** (no on-wire algorithm identifiers). Suite: X25519, Ed25519, ML-KEM-768, ML-DSA-44, XChaCha20-Poly1305, HKDF-SHA-384. Shared secret concatenation order: `x25519_shared || mlkem_shared` (no length prefixes) before HKDF-Extract; hybrid signatures require both signature parts (Ed25519 + ML-DSA-44) to verify.

**Consequences**  
- Eliminates downgrade attacks and negotiation logic.  
- Simplifies implementation and testing.  
- No support for legacy or alternate algorithms; requires all peers to be updated in lockstep for future cryptographic agility.

---

## ADR-0004: Hybrid Post-Quantum + Classical

**Context**  
Post-quantum (PQ) cryptography is new and evolving; some algorithms may be found vulnerable. Classical algorithms are well-studied but not quantum-safe. Hybrid approaches combine both to hedge risks.

**Decision**  
qsh mandates **hybrid key exchange and signatures**: classical (X25519, Ed25519) + PQ (ML-KEM-768, ML-DSA-44). KEM shared secrets concatenate exactly as `x25519_shared || mlkem_shared` into HKDF-Extract. Signatures are produced and verified independently; success requires both. No algorithm negotiation is permitted.

**Consequences**  
- Achieves security unless both PQ and classical algorithms are broken.  
- Increases handshake size and computational cost.  
- Implementation must carefully combine keys and signatures to avoid downgrade or cross-protocol attacks.

---

## ADR-0005: Port Assignment

**Context**  
qsh aspires to be a drop-in, modern successor to SSH. Operators, firewalls, scanners, and muscle memory already associate **port 22** with “secure remote shell.” Using other ports (e.g., 443) introduces collisions with web servers and load balancers, while brand-new ports create deployment friction (change tickets, firewall updates, unfamiliarity). QUIC benefits from UDP, but many networks still block arbitrary UDP.

**Decision**  
qsh standardizes on the **SSH well-known port**:  
- **22/UDP** — preferred transport (QUIC, `ALPN=qshq/1`) for migration, multipath, and better loss recovery.  
- **22/TCP** — mandatory fallback (qsh-over-TCP with the `QSH1\n` preface) for networks that block UDP.

Servers SHOULD listen on both; clients MUST attempt UDP first and seamlessly fall back to TCP when QUIC is unavailable.

**Consequences**  
- **Operational simplicity:** Reuses existing firewall rules, monitoring, and admin expectations for remote shell. Fewer tickets and fewer surprises.  
- **Clear coexistence story:** During migration, SSH can temporarily move to an alternate port (e.g., `2222/TCP`) while qsh takes **22**. Fast rollback is straightforward.  
- **Avoids 443 entanglement:** No SNI multiplexing, TLS termination complexity, or web/app collisions. Web servers keep 443; qsh owns 22.  
- **User experience:** Clients auto-prefer QUIC; if they land on TCP, they show a one-line warning (“connected via TCP/22 fallback”). Interactive UX stays predictable.  
- **Security posture:** Same inner cryptography on both paths; TCP receives a deterministic preface (`QSH1\n`) to make SSH clients fail fast and reduce fingerprinting ambiguity.  
- **Scanning & inventory:** Some tools may initially label the service as “SSH” on 22; the non-SSH preface/handshake reveals qsh quickly. Docs and banners clarify.  
- **Edge networks:** Environments that block UDP still work via TCP fallback; enabling UDP/22 later instantly unlocks QUIC’s roaming/migration benefits without reconfiguration.

**Migration notes (non-normative)**  
1) Pilot qsh on `:2222` (UDP+TCP) in labs.  
2) Flip canary hosts: qsh → `22`, SSH → `2222` (rollback path preserved).  
3) Fleet rollout: move SSH off 22 or retire it; keep `22/TCP` + `22/UDP` for qsh.

---

## ADR-0006: Handshake Encoding with Deterministic CBOR

**Context**  
Binary protocol encoding must be unambiguous, compact, and easy to implement in multiple languages. JSON is not suitable for cryptographic handshakes due to ambiguity and lack of canonicalization.

**Decision**  
All handshake and authentication messages are encoded using **deterministic CBOR** (RFC 8949 §4.2.1). An explicit `pad` field carries padding that is excluded from the transcript hash, enabling adaptive length hiding without invalidating signatures or confirm tags.

**Consequences**  
- No ambiguity in encoding; signatures are stable across implementations.  
- Enables cross-language interoperability.  
- Slight complexity in enforcing deterministic encoding, but mature libraries exist.

---

## ADR-0007: Authorized Keys Model, No CA by Default

**Context**  
SSH supports both raw public keys and CA-signed user/host certificates. PKI adds complexity and operational overhead.

**Decision**  
qsh adopts the **authorized_keys** model: each server and user maintains a list of trusted peer public keys (or their hashes). No CA or PKI is required or assumed by default, though extension is possible.

**Consequences**  
- Simple, auditable trust model.  
- No need for CA infrastructure or certificate management.  
- Manual key distribution and rotation; optional support for CA extensions in future.

---

## ADR-0008: TOFU-Plus for Host Keys

**Context**  
Traditional SSH uses Trust On First Use (TOFU) for host keys, warning on changes but not enforcing pinning. This is vulnerable to MITM on first connection.

**Decision**  
qsh implements a **TOFU-Plus** model: on first connection, the client pins the host hybrid key. Subsequent connections MUST present the same key or a rotation object (Stage 3) signed by the old key. A claimed rotation without a valid old-key signature is a hard failure (no silent override). Optional out-of-band attestation can strengthen first-use trust.

**Consequences**  
- Protects against host key changes and MITM after first use.  
- Still vulnerable to MITM on initial connection unless out-of-band verification is used.  
- User experience similar to SSH, but with stronger warnings and optional attestation.

---

## ADR-0009: Per-Channel (Per-Direction) Rekeying

**Context**  
Long-lived connections (e.g., shells, port forwards) may be vulnerable to key compromise or cryptanalysis over time. SSH and TLS support periodic rekeying.

**Decision**  
qsh supports **per-channel, per-direction rekeying**: each direction of a logical channel rekeys independently after ≥1 MiB plaintext sent OR 30 s since last rekey (whichever first). Rekey uses chained HKDF: `k_ch' = HKDF-Expand(k_ch, "qsh v1 ch rekey" || uint64(counter), key_len)` providing forward secrecy windows. Either side may initiate; simultaneous attempts resolve by lower channel id.

**Consequences**  
**Pros**  
- Limits compromise blast radius to one direction of one channel.  
- Narrows cryptanalytic window (≤1 MiB / 30 s) vs multi-GB/hour keys.  
- Busy channels rekey without affecting idle ones.  
**Cons**  
- Added control signaling & cutover logic complexity.  
- Need to accept old-key frames briefly until sequence boundary.  
**Mitigations**  
- Strict sequence boundary; reject late old-key frames.  
- 500 ms ACK timeout with bounded retries prevents stalls.

---

## ADR-0010: No 0-RTT

**Context**  
QUIC supports 0-RTT data for lower latency, but this is vulnerable to replay and precludes strong authentication.

**Decision**  
qsh disables and forbids **0-RTT application data**. Even with future resumption tickets (Stage 3) a fresh hybrid KEM and confirm phase run before any user payload.

**Consequences**  
- Avoids replay and pre-authentication attacks.  
- Slightly increased connection latency.  
- Simpler implementation and auditing.

---

## ADR-0011: Fallback Behavior with Banner Preface

**Context**  
Some clients or network tools may connect to qsh endpoints expecting SSH or HTTP. Providing a recognizable banner aids diagnostics and fallback.

**Decision**  
qsh servers send a **fixed ASCII preface** `QSH1\n` on TCP connections prior to HELLO. Legacy SSH clients fail fast with protocol mismatch; scanners observe deterministic behavior. QUIC path relies on ALPN instead (no preface).

**Consequences**  
- Easier diagnostics and protocol negotiation.  
- Minor risk of banner-based fingerprinting.  
- Banner must not leak sensitive information.

---

## ADR-0012: Logging Policy (Client IP Modes)

**Context**  
Operational logging needs vary (abuse response, auditing) while jurisdictions impose privacy constraints on storing network identifiers. A one-size policy either over-collects or hinders defense.

**Decision**  
Provide tiered, configurable logging modes:  
* `privacy-minimal`: omit client IP for successful sessions (security failures still log IP).  
* `standard` (recommended default): log IP:port for all sessions.  
* `enterprise`: log IP:port plus derived tags (CIDR grouping / geo) when locally configured.  
Security events (failed handshakes, auth failures, abuse heuristics) ALWAYS log source IP regardless of mode. Retention window, hashing, and redaction are configurable knobs documented for operators.

**Consequences**  
- Adjustable privacy vs observability trade-off.  
- Minimal mode lowers linkage risk for routine use.  
- Enterprise mode supports forensics & compliance reporting.  
- Uniform security-event logging enables intrusion detection / rate limiting.  
- Requires clear docs on retention & PII handling to avoid accidental over-collection.

---

## ADR-0013: Environment Variable Sanitization

**Context**  
Forwarding arbitrary environment variables risks leaking secrets (tokens, credentials) or influencing dynamic loaders and tooling (`LD_PRELOAD`, `LD_LIBRARY_PATH`). A rigid, static allowlist impedes workflows; an unrestricted pass-through is unsafe.

**Decision**  
Apply pattern-based acceptance plus a baseline denylist:  
* Name regex: `[A-Z0-9_]{1,64}` (ASCII only). Reject control chars / NUL.  
* Values: UTF-8 NFC; length ≤ 4096 bytes.  
* Duplicate names: reject entire env set (avoid ambiguous shadowing).  
* Deny baseline (strip or reject): `LD_PRELOAD`, `LD_LIBRARY_PATH`, `DYLD_INSERT_LIBRARIES`, `SSH_AUTH_SOCK`, `GIT_SSH`, `GIT_SSH_COMMAND` (implementation may extend, never shrink baseline).  
* Config knob (`AllowClientEnv`) may whitelist additional prefixes/names after evaluation.

**Consequences**  
- Prevents common loader / agent injection vectors.  
- Deterministic failure surface simplifies debugging misconfigurations.  
- Extensible without frequent code changes (pattern + denylist model).  
- Some legitimate mixed-case or locale-specific names need remapping or server override.