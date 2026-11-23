---
title: Cryptography
aliases:
  - Cryptography Vault
  - Cryptography Domain
tags:
  - cryptography
  - index
type: index
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Cryptography

A complete, mathematics-first cryptography textbook for a Computer Science undergraduate.

> [!info]+ Start here
>
> Read [[LEARNING-PLAN]] for objectives, mathematical prerequisites, dependency diagrams, labs, and the final assessment. Use [[PROGRESS]] for live status. Begin with [[Introduction-to-Cryptography]] and [[Number-Systems]].

> [!warning]+ Educational values only
>
> Small primes, tiny moduli, and hand-worked examples make the mathematics visible but are never secure parameters. All attack demonstrations use local educational data or intentionally vulnerable local applications. Never attack public systems, and never use toy values for real security.

---

## Modules

| Module | Directory | Focus |
|---|---|---|
| 1 | `Cryptography-Fundamentals/` | 35 concept notes and 23 mathematical foundations |
| 2 | `Symmetric-Cryptography/` | Classical ciphers, AES internals, ChaCha20, modes, AEAD |
| 3 | `Asymmetric-Cryptography/` | RSA, Diffie-Hellman, ECC, signatures, post-quantum standards |
| 4 | `Hashing-and-MAC/` | Hash constructions, SHA-2/SHA-3, HMAC, password hashing, KDFs |
| 5 | `Cryptographic-Protocols/` | Protocol design, TLS 1.3, SSH, IPsec, secure messaging |
| 6 | `Cryptographic-Attacks/` | Classical, implementation, protocol, and advanced attacks |
| 7 | `Practical-Implementations/` | Eight lab categories with Python, C, OpenSSL, and key management |

## Key entry points

- Mathematics: [[Modular-Arithmetic]], [[Finite-Fields]], [[Eulers-Totient-Function]], [[Probability-Fundamentals]]
- Symmetric: [[Advanced-Encryption-Standard]], [[AES-Internal-Architecture]], [[GCM]], [[ChaCha20]]
- Asymmetric: [[Introduction-to-RSA]], [[Diffie-Hellman-Key-Exchange]], [[Elliptic-Curve-Mathematics]], [[ML-KEM]]
- Hashing: [[SHA-2]], [[SHA-3]], [[HMAC]], [[Argon2id]]
- Protocols: [[TLS-1.3]], [[TLS-Handshake]], [[Double-Ratchet-Algorithm]]
- Attacks: [[Differential-Cryptanalysis]], [[Timing-Attacks]], [[Bleichenbacher-Attack]], [[Shor-Algorithm]]
- Implementation: `Practical-Implementations/Python/`, `Practical-Implementations/OpenSSL/`, `Practical-Implementations/Key-Management/`

---

## Project records

- [[LEARNING-PLAN]] — objectives, prerequisites, hierarchy, dependencies, checklists, final assessment.
- [[PROGRESS]] — status of all 438 planned notes.

## Cross-domain connections

- `01-Networking-Fundamentals/` — TLS, DNS, IP, TCP foundations.
- `02-System-Security/` / `06-Operating-System-Security/` — key storage and authentication.
- `03-Network-Security/` — secure protocols and monitoring.
- `07-Web-Security/` — web transport and secrets.
- `08-Penetration-Testing/` / `09-Digital-Forensics/` — authorised testing and integrity evidence.
- `11-Identity-and-Access-Management/` — PKI and identity.
- `12-Security-Standards-and-Frameworks/` — governance.
- `15-References-and-Resources/` — shared standards library.

Full table: [[LEARNING-PLAN#11. Cross-Links to Other Vault Sections|LEARNING-PLAN]].

## References

- [NIST Cryptographic Standards and Guidelines](https://csrc.nist.gov/projects/cryptographic-standards-and-guidelines) — NIST, current. Accessed 2026-11-24.
- [FIPS 197: Advanced Encryption Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.197.pdf) — NIST, 2001. Accessed 2026-11-24.
- [RFC 9846: TLS 1.3](https://www.rfc-editor.org/rfc/rfc9846) — IETF, July 2026. Current specification. Accessed 2026-11-24.
- [RFC 8446: TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446) — IETF, 2018. Original, obsoleted specification. Accessed 2026-11-24.
