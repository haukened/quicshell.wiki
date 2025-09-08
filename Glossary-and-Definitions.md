| Term                | Definition                                                                                                   | Reference |
|---------------------|--------------------------------------------------------------------------------------------------------------|-----------|
| AAD                 | Associated Data input to AEAD; authenticated but not encrypted bytes bound to a ciphertext.                 | [RFC 5116](https://tools.ietf.org/html/rfc5116) |
| ADR                 | Architecture Decision Record capturing important architectural decisions.                                    | [ADR](https://adr.github.io/) |
| AEAD                | Authenticated Encryption with Associated Data providing confidentiality & integrity.                         | [RFC 5116](https://tools.ietf.org/html/rfc5116) |
| ALPN                | Application-Layer Protocol Negotiation extension used to select `qshq/1` or `qsht/1`.                        | [RFC 7301](https://tools.ietf.org/html/rfc7301) |
| Capability (Token)  | Advisory, uppercase ASCII token in HELLO advertising optional behaviors (e.g. `EXEC`, `TTY`).                | qsh spec §5.1 |
| CBOR                | Concise Binary Object Representation; qsh uses deterministic (canonical) encoding.                           | [RFC 8949](https://tools.ietf.org/html/rfc8949) |
| Channel             | Logical bidirectional stream (QUIC stream or framed substream over TCP fallback) multiplexing sessions.     | qsh spec §6 |
| CLEAN Architecture  | Pattern emphasizing separation of concerns and independence of frameworks.                                   | [Wikipedia](https://en.wikipedia.org/wiki/Clean_Architecture) |
| Confirm Tag         | AEAD authentication tag over the handshake transcript proving both sides derived identical secrets.         | qsh spec §3, §5.2 |
| Exporter            | HKDF interface deriving application secrets from `app_secret` with context (`qsh v1 exp`).                  | qsh spec §3 |
| Grace Window        | Overlap period during host key rotation where old & new keys are both accepted.                             | qsh spec §10 |
| HKDF                | HMAC-based Extract-and-Expand Key Derivation Function used for schedule & exporter.                          | [RFC 5869](https://tools.ietf.org/html/rfc5869) |
| Host Fingerprint    | Stable hash/fingerprint of host hybrid public key used for pinning & ticket AAD.                             | qsh spec §4, §9 |
| Host Key Pinning    | TOFU-plus persistence of initial host key; future connections verify continuity or signed rotation.         | qsh spec §4, §10 |
| Hybrid KEM          | Combination of X25519 and ML-KEM-768; concatenated shared secrets HKDF-extracted for handshake secret.       | qsh spec §3 |
| Hybrid Signature    | Combination of Ed25519 and ML-DSA-44; both signatures must verify for identity assertions.                   | qsh spec §3 |
| KEM                 | Key Encapsulation Mechanism for secure key exchange (part of hybrid KEM).                                   | [NIST PQC](https://csrc.nist.gov/Projects/post-quantum-cryptography) |
| Key Epoch           | Period of use for a directional channel traffic key between rekeys.                                         | qsh spec §6.3 |
| ML-DSA-44           | Post-quantum digital signature algorithm (Dilithium family parameter set).                                   | [NIST PQC Candidate](https://csrc.nist.gov/Projects/post-quantum-cryptography/round-3-submissions) |
| ML-KEM-768          | Post-quantum key encapsulation mechanism (ML-KEM parameter set 768).                                         | [NIST PQC Candidate](https://csrc.nist.gov/Projects/post-quantum-cryptography/round-3-submissions) |
| Nonce Prefix        | 128-bit per-(channel,direction,epoch) value combined with 64-bit counter to form XChaCha20-Poly1305 nonce.   | qsh spec §3 |
| Padding             | Optional `pad` field (byte string) excluded from transcript, used for size obfuscation.                      | qsh spec §5, §8 |
| PQ (Post-Quantum)   | Algorithms believed secure against quantum adversaries (e.g., ML-KEM, ML-DSA).                              | [NIST PQC](https://csrc.nist.gov/Projects/post-quantum-cryptography) |
| QUIC                | UDP-based transport providing multiplexed streams and congestion control.                                    | [RFC 9000](https://tools.ietf.org/html/rfc9000) |
| QUIC Varint         | Variable-length integer encoding used for stream IDs and some length fields.                                | [RFC 9000](https://www.rfc-editor.org/rfc/rfc9000#section-16) |
| Rekey               | Process deriving a new directional channel key after byte/time thresholds (1 MiB / 30 s) or safety caps.    | qsh spec §6.3 |
| Resumption Ticket   | Encrypted, single-use token allowing fast auth lookups reuse (fresh KEM still required).                     | qsh spec §9 |
| Rotation Object     | Signed structure proving host key rotation continuity (new key signed by old key).                          | qsh spec §10 |
| Sequence Number     | 64-bit per-channel, per-direction DATA frame counter; monotonic; wrap forbidden.                            | qsh spec §6.2 |
| SOLID Principles    | Object-oriented design principles for maintainable software.                                                | [Wikipedia](https://en.wikipedia.org/wiki/SOLID) |
| TOFU (Trust On First Use) | Model where first interaction establishes trust which is then pinned.                                 | [Wikipedia](https://en.wikipedia.org/wiki/Trust_on_first_use) |
| TOFU-Plus           | TOFU model augmented by signed rotation objects & optional transparency mechanisms.                         | qsh spec §4, §10 |
| Transcript Hash     | SHA-384 hash over canonical CBOR of HELLO, ACCEPT, FINISH_CLIENT (excluding padding) used for binding.       | qsh spec §5.2 |
| Unicode NFC         | Normalization Form C; required for certain textual fields (e.g., command, env values).                      | [Unicode](https://unicode.org/reports/tr15/) |
| Window Update       | Flow-control signal increasing channel byte credit (`window_update` CTRL).                                  | qsh spec §6.2, §6.5 |
| X25519              | Elliptic-curve Diffie-Hellman function over Curve25519 (Montgomery form).                                   | [RFC 7748](https://www.rfc-editor.org/rfc/rfc7748) |
| Ed25519             | Edwards-curve digital signature algorithm over Curve25519.                                                  | [RFC 8032](https://www.rfc-editor.org/rfc/rfc8032) |
| XChaCha20-Poly1305  | Extended-nonce variant of ChaCha20-Poly1305 AEAD with 192-bit nonces.                                       | [RFC 8439](https://tools.ietf.org/html/rfc8439) |
| qsh                 | QuicShell secure remote shell protocol defined by this specification.                                      | qsh spec |
