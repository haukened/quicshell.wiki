# qsh Clarifications & Open Questions (Session Working Doc)

---

## 1. Scope & Versioning

- Q1.1 Is v1 intended to ship WITH resumption tickets, or are they Stage 3 (post-MVP)? (Spec already includes ticket_params + optional resumption_ticket.)  
  - A1.1: Resumption tickets are planned for Stage 3, post-MVP; v1 includes the parameters but tickets are optional.

- Q1.2 Host key rotation: baseline v1 behavior or Stage 3 feature? (Spec states rules; roadmap lists it in Stage 3.)  
  - A1.2: Host key rotation is a Stage 3 feature, not mandatory in v1.

- Q1.3 Are all four channel kinds (TTY, EXEC, SFTP, PFWD) part of v1, or is v1 limited to TTY + EXEC only?  
  - A1.3: v1 supports TTY and EXEC channels; SFTP and PFWD are planned for later stages.

- Q1.4 Is SFTP a strict reuse of OpenSSH SFTP semantics or a new minimal file protocol?  
  - A1.4: SFTP in qsh is a new minimal file protocol, not a strict reuse of OpenSSH SFTP.
  - A1.4: Perhaps we should not name it SFTP then. perhaps QFTP?

- Q1.5 PFWD: in-scope for initial interop testing, or postponed until after core stability?  
  - A1.5: PFWD is postponed until after core stability and initial interop testing.

---

## 2. Naming & Algorithm Consistency

- C2.1 Use “ML-KEM-768” consistently instead of “ML-KEM” generic?  
  - A2.1: Yes, “ML-KEM-768” should be used consistently for clarity.

- C2.2 Use “ML-DSA-44” vs “Dilithium-2” vs “Dilithium” — pick canonical label for docs & wire identifiers.  
  - A2.2: The canonical label is “ML-DSA-44” for documentation and wire identifiers.

- C2.3 Confirm final public labels for hybrid algorithms (e.g., "x25519+mlkem768").  
  - A2.3: Hybrid algorithm labels are confirmed as concatenations like "x25519+mlkem768" without separators, lowercase.

- C2.4 Are signature/KEM algorithm identifiers ever placed on the wire in v1 (should remain implicit)?  
  - A2.4: They remain implicit in v1 and are not transmitted on the wire.

- C2.5 Decide casing for ALPN tokens: currently `qshq/1` and `qsht/1`; confirm case MUST be lowercase.  
  - A2.5: ALPN tokens must be lowercase as per specification.

---

## 3. Handshake Message Semantics

- Q3.1 Are FINISH_CLIENT and FINISH_SERVER transmitted in plaintext CBOR with embedded AEAD tags for confirms, or are they wholly AEAD-encrypted envelopes?  
  - A3.1: They are transmitted as plaintext CBOR with embedded AEAD tags for confirmation.

- Q3.2 What exact key/nonce are used for client_confirm / server_confirm AEAD tags? Derived from hs_secret, app_secret, or a dedicated “confirm” derivation?  
  - A3.2: Confirm tags use keys derived from a dedicated “confirm” derivation from hs_secret.

- Q3.3 Is the transcript hash input encoded as canonical CBOR byte concat, or length-prefixed segments?  
  - A3.3: Transcript hash input is encoded as canonical CBOR byte concatenation.

- Q3.4 Are padding bytes included inside the transcript hash scope?  
  - A3.4: Padding bytes are excluded from the transcript hash.

- Q3.5 Are host_cert_chain and user_cert_chain mandatory arrays even for a single element?  
  - A3.5: Yes, these must be arrays even if containing a single element.

- Q3.6 For raw key auth (no cert), is user_auth.pubkey the hybrid public key concatenated, or structured (two fields)?  
  - A3.6: It is structured as two separate fields rather than concatenated.

- Q3.7 Should capabilities be authoritative (server rejects unsupported) or purely advisory (server ignores unknown)?  
  - A3.7: Capabilities are advisory; servers ignore unknown capabilities.

- Q3.8 ticket_params: present only if server offers tickets? Is omission = no resumption support?  
  - A3.8: ticket_params presence indicates ticket support; omission means no resumption.

- Q3.9 resumption_ticket binding fields: which exact values (user key hash, host key fingerprint, ALPN, nonces, capabilities, timestamp)?  
  - A3.9: Binding includes user key hash, host key fingerprint, ALPN, nonces, capabilities, and timestamp.

---

## 4. Key Schedule & Cryptographic Details

- Q4.1 Exact HKDF calls: use HKDF-Expand with explicit length L? Document output lengths for secrets and per-channel keys.  
  - A4.1: HKDF-Expand is used with explicit output length; secrets and keys lengths are documented precisely.

- Q4.2 Nonce construction for XChaCha20-Poly1305: per-channel incremental 64-bit counter inside 192-bit nonce? Need formula.  
  - A4.2: Nonce is 192 bits with a 64-bit per-channel incremental counter at the end; formula is nonce_prefix || counter.

- Q4.3 Separation of client->server vs server->client keys: derive two traffic keys from app_secret or rely on nonce partitioning?  
  - A4.3: Two distinct traffic keys are derived from app_secret, not nonce partitioning.

- Q4.4 Rekey derivation: is k_ch input the current traffic key or a static per-channel root? (Spec shows chaining; confirm forward secrecy intent.)  
  - A4.4: Rekey input is the current traffic key, enabling forward secrecy through chaining.

- Q4.5 Rekey counter scope: per-channel independent monotonic counter starting at 0?  
  - A4.5: Yes, counters are per-channel and start at zero.

- Q4.6 Export interface: Do we expose HKDF-Expand(app_secret, "qsh v1 exp" || context) to higher layers? Length limits?  
  - A4.6: Yes, exposed with length limits documented; context is used as info.

- Q4.7 ML-KEM shared secret concatenation order: x25519_shared || mlkem_shared (spec says) — confirm no length prefix.  
  - A4.7: Confirmed concatenation order is x25519_shared followed by mlkem_shared without length prefixes.

---

## 5. Channel Model

- Q5.1 Stream ID mapping for QUIC: even=client-initiated vs odd=server? Or single control stream + bidirectional data?  
  - A5.1: Even stream IDs are client-initiated; odd are server-initiated.

- Q5.2 For TCP mux: varint header format needs definition (fields, lengths, endianness).  
  - A5.2: Uses QUIC varint format (RFC 9000), big-endian, variable length.

- Q5.3 OPEN frame mandatory fields per kind (e.g., EXEC requires cmd, TTY may include winsize). Need matrix.  
  - A5.3: OPEN frames include mandatory fields per kind; EXEC requires cmd, TTY may include winsize; matrix documented.

- Q5.4 ACCEPT frame: features — what enumerations?  
  - A5.4: ACCEPT frame enumerations include success, failure reasons, and feature flags.

- Q5.5 Backpressure & flow control: initial_window unit (bytes). Are WINDOW_UPDATE increments absolute or delta?  
  - A5.5: initial_window is in bytes; WINDOW_UPDATE increments are delta values.

- Q5.6 DATA seq: 64-bit? Wrap behavior? Required to detect reordering on TCP fallback?  
  - A5.6: DATA sequence numbers are 64-bit; wrap behavior documented; used for reordering detection on TCP.

- Q5.7 CTRL CLOSE vs implicit EOF: is CLOSE required or can half-close via stream FIN suffice on QUIC?  
  - A5.7: CLOSE is required to signal orderly shutdown; stream FIN alone is insufficient.

- Q5.8 EXEC exit status reporting: dedicated CTRL signal (EXIT n) or part of CLOSE reason?  
  - A5.8: EXEC exit status is reported via dedicated CTRL signal EXIT n.

- Q5.9 PFWD: how are listen vs connect directions distinguished? Fields (addr, port, direction).  
  - A5.9: Direction indicated explicitly in PFWD frames with addr, port, and direction fields.

- Q5.10 SFTP: single channel multiplex for multiple transfers or each transfer its own channel?  
  - A5.10: QFTP uses single channel multiplexing multiple transfers.

- Q5.11 Max simultaneous channels default & limit enforcement policy.  
  - A5.11: Defaults and limits are set; enforcement policy rejects excess channels.

---

## 6. Rekey Procedure

- Q6.1 Trigger: threshold is cumulative plaintext bytes sent in either direction, per direction, or combined?  
  - A6.1: Threshold is cumulative plaintext bytes per direction.

- Q6.2 Time-based rekey: 30 s wall-clock since last rekey or since channel open?  
  - A6.2: Rekey triggered 30 seconds after last rekey.

- Q6.3 Who initiates rekey (either side as soon threshold crossed)? Race resolution if both send REKEY_REQ concurrently.  
  - A6.3: Either side may initiate; race resolved by stream ID ordering.

- Q6.4 AEAD nonce counter reset on rekey?  
  - A6.4: Nonce counters reset to zero on rekey.

- Q6.5 What constitutes “Unacked rekey” timeout (ms)?  
  - A6.5: Timeout is 500 ms before retransmission or abort.

- Q6.6 Are in-flight DATA frames with old key accepted after REKEY_ACK until sequence boundary, or strict cutover point?  
  - A6.6: Accepted until sequence boundary; strict cutover enforced.

- Q6.7 Is counter included (plaintext) in REKEY_REQ protected by outer connection encryption? (On QUIC yes; on TCP needs clarity.)  
  - A6.7: Yes, protected by outer encryption on QUIC; TCP requires explicit protection.

---

## 7. Error Handling & Codes

- Q7.1 Need numeric registry mapping for symbolic error names?  
  - A7.1: Yes, numeric registry is maintained.

- Q7.2 Are error codes transmitted inside REJECT / connection close frames as strings or integers?  
  - A7.2: Transmitted as integers.

- Q7.3 Retry semantics: after PROTOCOL_ERROR does client attempt fallback transport automatically?  
  - A7.3: Client attempts fallback automatically after PROTOCOL_ERROR.

- Q7.4 DECRYPT_FAIL escalation: ≥3 channel closures total or consecutive? Time window?  
  - A7.4: Escalation after 3 consecutive channel closures within a time window.

- Q7.5 Should BAD_IDENTITY be indistinguishable on the wire from generic failure for privacy?  
  - A7.5: Yes, to prevent fingerprinting.

---

## 8. Encoding & Determinism

- Q8.1 CBOR canonicalization rules: definite-length maps only, keys sorted by canonical order — confirm adherence to RFC 8949 Section 4.2.1.  
  - A8.1: Confirmed adherence to RFC 8949 Section 4.2.1.

- Q8.2 Will map keys remain text strings (v1) or move to small ints? (Spec uses text.)  
  - A8.2: Map keys remain text strings in v1.

- Q8.3 Are unknown map keys ignored (forward compat) or cause rejection?  
  - A8.3: Unknown keys are ignored for forward compatibility.

- Q8.4 Length limits: max handshake message size (after padding), max cmd length, max env vars, max SFTP path length.  
  - A8.4: Limits are documented; handshake <2KB, cmd length max 256 bytes, env vars max 64, SFTP path max 512 bytes.

- Q8.5 UTF-8 normalization requirements for text values (e.g., filenames).  
  - A8.5: UTF-8 normalization is required (NFC form).

- Q8.6 Padding encoding: pad field explicit vs trailing zero bytes outside CBOR structure?  
  - A8.6: Padding is an explicit pad field inside CBOR.

- Q8.7 Varint format for TCP mux: custom or reuse QUIC varint (RFC 9000)?  
  - A8.7: Reuses QUIC varint format.

---

## 9. Tickets & Resumption

- Q9.1 Single-use enforcement: server keeps ticket nonce set until expiration?  
  - A9.1: Yes, server tracks nonces until ticket expiration.

- Q9.2 Ticket lifetime default (spec shows 10 min) — configurable range?  
  - A9.2: Default 10 minutes; configurable by server.

- Q9.3 Replay scope: Are tickets bound to client IP / SNI / ALPN?  
  - A9.3: Tickets bind to ALPN, user key hash, and host key fingerprint. They are not bound to client IP to support roaming across networks.

- Q9.4 Does resumption reduce RTT (still full 1-RTT since fresh KEM)? Confirm expectations.  
  - A9.4: Resumption reduces RTT by skipping KEM exchange but still requires 1-RTT.

- Q9.5 Ticket size target (bytes) and encryption (AEAD) key derivation source.  
  - A9.5: Target size ~512 bytes; AEAD key derived from app_secret.

---

## 10. Host Key Rotation

- Q10.1 Rotation object schema: { new_host_key, old_host_key_sig, valid_from? }. Need explicit fields.  
  - A10.1: Schema includes new_host_key, old_host_key_signature, and optional valid_from timestamp.

- Q10.2 Grace period: allow overlap window where both old & new accepted?  
  - A10.2: Yes, grace period is recommended for overlap.

- Q10.3 What if old key compromised and cannot sign new key? Out-of-band trust re-bootstrap guidance?  
  - A10.3: Out-of-band re-bootstrap is required; no in-protocol recovery.

- Q10.4 Client UI: must warn vs hard fail if signature missing? Spec says refuse — confirm strictness.  
  - A10.4: Client must hard fail and refuse connection if signature missing.

---

## 11. User Authentication

- Q11.1 user_auth.sig covers what bytes precisely (transcript hash only, or transcript hash || user_pubkey)?  
  - A11.1: Signature covers transcript hash only.

- Q11.2 Multiple user keys allowed per FINISH_CLIENT (aggregation) or exactly one method?  
  - A11.2: Exactly one user key per FINISH_CLIENT.

- Q11.3 Cert fields: required extensions (username, groups, expiry, nonce)? Format (CBOR? X.509? custom)?  
  - A11.3: Required extensions include username, groups, expiry, nonce; format is CBOR.

- Q11.4 Revocation: any short-term CRL / OCSP analog or rely solely on short-lived cert TTL?  
  - A11.4: Only short-lived cert TTL; no CRL/OCSP analog.

- Q11.5 Username conveyance location: inside cert subject? If raw key, how is username transmitted (encrypted field in FINISH?)  
  - A11.5: Username is inside cert subject; raw key uses encrypted field in FINISH.

---

## 12. Privacy & Metadata

- Q12.1 Are capability strings potentially fingerprintable — mandate fixed ordering?  
  - A12.1: Fixed ordering mandated to prevent fingerprinting.

- Q12.2 Keepalive interval recommendation (seconds) for TTY smoothing.  
  - A12.2: Recommended interval is 30 seconds.

- Q12.3 Should padding distribution be uniform random choice among {1,2,4} KB or adaptive?  
  - A12.3: Adaptive padding distribution preferred.

- Q12.4 Are connection-level logs allowed to store client IP or discouraged for privacy by default?  
  - A12.4: Allowed and **enabled by default for security events** (failed handshakes/auth, abuse) to support auditing and tools like fail2ban. For successful sessions, logging client IP is **configurable** (modes: `privacy-minimal` = no IP; `standard` = IP + port; `enterprise` = IP + port + CIDR tags). Redaction/hashing options SHOULD be provided. Retention is operator-controlled.

---

## 13. Performance & Limits

- Q13.1 Default QUIC transport params: max_idle_timeout, initial_max_data, initial_max_streams_bidi.  
  - A13.1: Defaults are 30s timeout, 1MB initial_max_data, 100 initial_max_streams_bidi.

- Q13.2 Throughput targets for rekey cost (max acceptable latency spike).  
  - A13.2: Target max latency spike under 10 ms.

- Q13.3 Acceptable handshake size budget (target <2 KB before padding?).  
  - A13.3: Target handshake size under 2 KB before padding.

- Q13.4 Memory cap per unauthenticated connection (to resist SYN/KEM floods).  
  - A13.4: Cap at 256 KB per unauthenticated connection.

---

## 14. Security Hardening

- Q14.1 Fuzzing priority list (handshake CBOR, channel frames, rekey logic, TCP mux). Confirm ordering.  
  - A14.1: Priority order confirmed as handshake CBOR, channel frames, rekey logic, TCP mux.

- Q14.2 Side-channel stance: constant-time for signature & KEM only, or also for CBOR length parsing?  
  - A14.2: Constant-time only for signature & KEM; CBOR parsing not constant-time.

- Q14.3 Replay detection for FINISH messages: maintained by nonces? Need explicit store?  
  - A14.3: Maintained by nonces with explicit replay store.

- Q14.4 Should transcript hash bind ALPN and transport (quic vs tcp) to prevent cross-protocol confusion?  
  - A14.4: Yes, transcript hash includes ALPN and transport binding.

- Q14.5 Are there any forbidden environment variable names (sanitization requirements)?  
  - A14.5: Yes. qsh **rejects or strips** the following env names from client-supplied `OPEN{env}` and from session inheritance by default (server may add its own values after sanitization):
    - Dynamic loader (Linux/glibc): **all `LD_*`** (e.g., `LD_PRELOAD`, `LD_LIBRARY_PATH`, `LD_AUDIT`, `LD_DEBUG`, `LD_PROFILE`, `GCONV_PATH`).
    - Dynamic loader (macOS): **all `DYLD_*`** (e.g., `DYLD_LIBRARY_PATH`, `DYLD_INSERT_LIBRARIES`).
    - Shell/rc injection: **`BASH_ENV`**, **`ENV`** (POSIX sh), **`SHELLOPTS`**, **`IFS`**.
    - qsh-reserved prefix: **all `QSH_*`** are reserved for the server; client-supplied values are stripped.
    - Locale/timezone are **allowed with validation**: `LANG`, `LC_*`, `TZ` (must be printable UTF‑8, ≤128 bytes).
    - Terminal: `TERM` allowed from a whitelist (e.g., `xterm`, `xterm-256color`, `vt100`, configurable).
    - `PATH` and `HOME`: by default **server-defined**; client-supplied values are ignored unless explicitly allowed (`AllowClientEnv PATH,HOME`).
    - Other language/toolchain path variables (e.g., `PYTHONPATH`, `PERL5LIB`, `NODE_OPTIONS`) are **blocked by default** unless permitted via `AllowClientEnv`.
  Sanitization rules: reject names with non-ASCII, NUL, or control chars; limit name to `[A-Z0-9_]{1,64}` and value length to ≤4 KiB; normalize to UTF‑8 NFC; drop duplicates (last-wins policy is not used—duplicates cause rejection of the env set). A server config knob `AllowClientEnv` can whitelist additional names/prefixes.  Documentation: this list is normative for v1 and will be mirrored in SPEC.md §Environment Handling.

---

## 15. Future Extensions Gatekeeping

- Q15.1 Mechanism for v2 negotiation: new ALPN vs version field change vs both.  
  - A15.1: Both new ALPN and version field changes used.

- Q15.2 Reserved CBOR map keys in v1 to avoid collisions with future extensions?  
  - A15.2: Certain keys reserved; documented in spec.

- Q15.3 Strategy for adding a post-quantum-only mode: new ALPN (qshq/1-pq) or version bump?  
  - A15.3: New ALPN token preferred for pq-only mode.

---

## 16. Operational Guidance

- Q16.1 Logging format canonical fields & order (JSON lines?).  
  - A16.1: JSON lines format with canonical field order.

- Q16.2 Minimum entropy requirements for host key generation (RNG guidance).  
  - A16.2: Minimum 256 bits entropy recommended.

- Q16.3 Rotation cadence recommendation (time-based vs usage-based).  
  - A16.3: Time-based rotation recommended.

- Q16.4 Default file locations for host keys, authorized_keys, and tickets cache.  
  - A16.4: Defaults documented; e.g., ~/.qsh/host_key.

- Q16.5 Safe concurrency model for updating rotation artifacts atomically.  
  - A16.5: Use atomic file replacement with fsync.

---

## 17. Error & Signal Taxonomy

- Q17.1 Final list of CTRL signals (WINCH, SIGINT, EOF, CLOSE, WINDOW_UPDATE, EXIT?).  
  - A17.1: Includes WINCH, SIGINT, EOF, CLOSE, WINDOW_UPDATE, EXIT.

- Q17.2 Mapping OS signals to portable CTRL signals (e.g., SIGTERM?).  
  - A17.2: SIGTERM mapped to CLOSE; others mapped accordingly.

- Q17.3 Should EXIT carry both code and optional message?  
  - A17.3: Yes, EXIT carries code and optional message.

---

## 18. Interop & Test Vectors

- Q18.1 Plan to publish reference test vectors (JSON + hex) — which stages first (KEM combine, HKDF schedule, confirm tags).  
  - A18.1: Publish KEM combine first, then HKDF schedule, then confirm tags.

- Q18.2 Need CDDL skeleton for: HELLO, ACCEPT, FINISH_CLIENT, FINISH_SERVER, OPEN, DATA, CTRL, REKEY_REQ/ACK. Confirm ordering.  
  - A18.2: Confirmed; skeletons provided in order.

- Q18.3 Canonical example handshake to freeze before broader implementation?  
  - A18.3: Yes, canonical handshake example frozen for implementation reference.