---
title: Cryptography Learning Plan
aliases:
  - Cryptography Roadmap
tags:
  - cryptography
  - learning-plan
  - index
type: index
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Cryptography Learning Plan

This is the roadmap for the `04-Cryptography/` knowledge series. Read it before any other note. It defines objectives, mathematical and programming prerequisites, the full topic hierarchy, dependencies, labs, standards policy, completion criteria, and the final assessment.

> [!info]+ Series goal
>
> Build a textbook that explains how cryptographic algorithms work internally — the mathematics, the round structure, the security proofs and assumptions, the implementation traps, and the protocols built from the primitives. The reader should finish able to reason about which primitive to use, why, and how it can fail.

> [!warning]+ Toy values are educational only
>
> Small primes, tiny moduli, and hand-computed examples exist to make the mathematics visible. They are never secure parameters. Production parameters come from current standards and are cited in each note.

---

## 1. Learning Objectives

1. Explain the history and goals of cryptography and distinguish cryptography, cryptanalysis, and cryptology.
2. Apply modular arithmetic, prime-number theory, finite fields, groups, and probability to cryptographic constructions.
3. Explain the internal operation of classical and modern symmetric ciphers, especially AES and ChaCha20.
4. Explain block cipher modes, authenticated encryption, and why nonce reuse and unauthenticated encryption fail.
5. Explain RSA, Diffie-Hellman, ECDH, X25519, ECC signatures, and their mathematical foundations.
6. Explain hash functions, HMAC, password hashing, and key derivation with correct security properties.
7. Explain TLS 1.3 at message level and the role of other cryptographic protocols.
8. Analyze classical, implementation, protocol, and advanced cryptanalytic attacks and state whether each is practical today.
9. Implement cryptographic operations with maintained libraries in Python, C with OpenSSL, and the OpenSSL CLI.
10. Manage keys across their full lifecycle and explain how key-management failures defeat strong algorithms.
11. Test cryptographic code with official vectors and negative tests.
12. Recognize the current NIST post-quantum standards and avoid describing drafts as standards.

---

## 2. Required Mathematical Knowledge

You will build this knowledge in Module 1, but the pace assumes comfort with:

- Algebra: variables, polynomials, exponents, logarithms.
- Arithmetic: division with remainder, factors, primes.
- Sets and functions: injective, surjective, bijective.
- Basic proof notation: implies, iff, for all, there exists.

Module 1 teaches from first principles: number systems, binary arithmetic, modular arithmetic, primes, GCD, Euclid and extended Euclid, inverses, congruences, Fermat, Euler, CRT, finite fields, groups, rings, fields, polynomials over finite fields, probability, conditional probability, random variables, entropy, information theory, and computational complexity.

---

## 3. Required Programming Knowledge

- Python 3.11+: functions, classes, bytes, bitwise operations, exceptions, virtual environments.
- Basic C: pointers, arrays, structs, memory allocation, explicit cleanup.
- Comfort with a shell and installing packages with `pip` and a system package manager.

No prior cryptography library experience is required.

---

## 4. Complete Topic Hierarchy

Total planned notes: 440 plus this plan, `PROGRESS.md`, and the domain README. Two additional comparison notes (`Block-Cipher-Mode-Comparison.md`, `AEAD-Comparison.md`) were created during Module 2 writing and added to the tracker.

### Module 1 — Cryptography Fundamentals (58 notes)

`Cryptography-Fundamentals/`

Concepts (35): [[Introduction-to-Cryptography]], [[History-and-Evolution-of-Cryptography]], [[Cryptography-vs-Cryptanalysis-vs-Cryptology]], [[Classical-Cryptography]], [[Modern-Cryptography]], [[Plaintext-and-Ciphertext]], [[Encryption-and-Decryption]], [[Keys-and-Keyspaces]], [[Cryptographic-Algorithms]], [[Cryptographic-Primitives]], [[Cryptographic-Schemes]], [[Security-Goals]], [[Confidentiality]], [[Integrity]], [[Authentication]], [[Non-Repudiation]], [[Forward-Secrecy-DH]], [[Perfect-Forward-Secrecy]], [[Computational-Security]], [[Information-Theoretic-Security]], [[Kerckhoffs-Principle]], [[Security-Through-Obscurity]], [[Threat-Models]], [[Adversary-Models]], [[Passive-and-Active-Attacks]], [[Chosen-Plaintext-Attacks]], [[Chosen-Ciphertext-Attacks]], [[Known-Plaintext-Attacks]], [[Ciphertext-Only-Attacks]], [[Randomness-and-Entropy]], [[Secure-Random-Number-Generation]], [[Cryptographic-Security-Levels]], [[Birthday-Bound]], [[Computational-Complexity-in-Cryptography]], [[Cryptographic-Standards-and-Recommendations]].

Mathematics (23): [[Number-Systems]], [[Binary-Arithmetic]], [[Modular-Arithmetic]], [[Prime-Numbers]], [[Greatest-Common-Divisor]], [[Euclidean-Algorithm]], [[Extended-Euclidean-Algorithm]], [[Multiplicative-Inverses]], [[Congruences]], [[Fermats-Little-Theorem]], [[Eulers-Totient-Function]], [[Eulers-Theorem]], [[Chinese-Remainder-Theorem]], [[Finite-Fields]], [[Groups]], [[Rings]], [[Fields]], [[Polynomials-over-Finite-Fields]], [[Probability-Fundamentals]], [[Conditional-Probability]], [[Random-Variables]], [[Entropy]], [[Information-Theory-Basics]].

### Module 2 — Symmetric Cryptography (54 notes)

`Symmetric-Cryptography/`

Foundations: [[Introduction-to-Symmetric-Cryptography]], [[Secret-Key-Encryption]], [[Block-Ciphers]], [[Stream-Ciphers]], [[Substitution-and-Permutation]], [[Confusion-and-Diffusion]], [[Feistel-Networks]], [[Substitution-Permutation-Networks]], [[Key-Scheduling]], [[Padding-Schemes]], [[Initialization-Vectors]], [[Nonces]], [[Counter-Management]].

Classical: [[Caesar-Cipher]], [[Monoalphabetic-Substitution-Cipher]], [[Vigenere-Cipher]], [[Playfair-Cipher]], [[Hill-Cipher]], [[Transposition-Ciphers]], [[One-Time-Pad]].

Modern ciphers: [[Data-Encryption-Standard]], [[Triple-DES]], [[Advanced-Encryption-Standard]], [[AES-Internal-Architecture]], [[AES-State-Matrix]], [[AES-SubBytes]], [[AES-ShiftRows]], [[AES-MixColumns]], [[AES-AddRoundKey]], [[AES-Key-Expansion]], [[AES-Key-Sizes-and-Rounds]], [[Blowfish]], [[Twofish]], [[Camellia]], [[ChaCha20]].

Modes: [[ECB]], [[CBC]], [[CFB]], [[OFB]], [[CTR]], [[GCM]], [[CCM]], [[XTS]], [[Authenticated-Encryption]], [[AEAD]], [[Misuse-Resistant-Encryption]], [[Nonce-Reuse-Symmetric]], [[Padding-Oracle-Vulnerabilities]].

Practical: [[AES-GCM-Encryption-and-Decryption]], [[AES-CBC-with-Authentication]], [[ChaCha20-Poly1305-Implementation]], [[Key-and-Nonce-Generation]], [[File-Encryption-Streaming]], [[Authentication-Failure-Handling]].

### Module 3 — Asymmetric Cryptography (63 notes)

`Asymmetric-Cryptography/`

Foundations: [[Introduction-to-Public-Key-Cryptography]], [[Public-and-Private-Keys]], [[Key-Pairs]], [[Mathematical-Foundations-Public-Key]], [[Trapdoor-One-Way-Functions]], [[Public-Key-Encryption]], [[Digital-Signatures]], [[Key-Exchange]], [[Key-Encapsulation]], [[Public-Key-Infrastructure]], [[Certificate-Authorities]], [[Public-Key-Certificates]], [[Key-Formats]], [[PEM-and-DER]], [[PKCS-Standards]].

RSA: [[Introduction-to-RSA]], [[RSA-Mathematical-Foundations]], [[RSA-Key-Generation]], [[RSA-Encryption]], [[RSA-Decryption]], [[RSA-Modular-Exponentiation]], [[RSA-Padding]], [[RSA-OAEP]], [[RSA-PSS]], [[RSA-Digital-Signatures]], [[RSA-Security]], [[RSA-Attacks]], [[RSA-Implementation-Mistakes]].

Key exchange: [[Diffie-Hellman-Key-Exchange]], [[Discrete-Logarithm-Problem]], [[Finite-Field-Diffie-Hellman]], [[Ephemeral-Diffie-Hellman]], [[Elliptic-Curve-Diffie-Hellman]], [[X25519]], [[Key-Agreement]], [[Man-in-the-Middle-DH]], [[Authenticated-Key-Exchange]], [[Forward-Secrecy-DH]].

ECC: [[Introduction-to-ECC]], [[Elliptic-Curve-Mathematics]], [[Elliptic-Curves-over-Finite-Fields]], [[Point-Addition]], [[Point-Doubling]], [[Scalar-Multiplication]], [[ECDLP]], [[Curve-Parameters]], [[NIST-Curves]], [[Curve25519]], [[Ed25519]], [[ECDSA]], [[EdDSA]], [[ECC-Security-Considerations]].

Other systems: [[ElGamal-Encryption]], [[ElGamal-Signatures]], [[DSA]], [[Digital-Signature-Fundamentals]], [[Post-Quantum-Cryptography]], [[Lattice-Based-Cryptography]], [[ML-KEM]], [[ML-DSA]], [[SLH-DSA]], [[Hybrid-Post-Quantum-Key-Exchange]], [[Quantum-Computing-and-Cryptography]].

### Module 4 — Hashing and MAC (49 notes)

`Hashing-and-MAC/`

Hash functions: [[Introduction-to-Hash-Functions]], [[Cryptographic-Hash-Functions]], [[Hash-Properties]], [[Preimage-Resistance]], [[Second-Preimage-Resistance]], [[Collision-Resistance]], [[Avalanche-Effect]], [[Deterministic-Hashing]], [[Hash-Length-and-Security]], [[Birthday-Attacks-Hash]], [[Merkle-Damgard-Construction]], [[Sponge-Construction]], [[Padding-in-Hash-Functions]], [[MD5]], [[SHA-1]], [[SHA-2]], [[SHA-2-Variants]], [[SHA-3]], [[SHAKE128]], [[SHAKE256]], [[BLAKE2]], [[BLAKE3]], [[Hash-Comparison]].

MAC: [[Message-Authentication-Codes]], [[HMAC]], [[CMAC]], [[GMAC]], [[Poly1305]], [[Keyed-Hashing]], [[Hash-Based-Authentication]], [[Message-Integrity]], [[Authentication-vs-Integrity]], [[MAC-vs-Digital-Signature]], [[Timing-Safe-Comparison]], [[Keyed-Hashing-Mistakes]].

Password/KDF: [[Password-Hashing]], [[Salt]], [[Pepper]], [[Work-Factors]], [[Memory-Hard-Functions]], [[PBKDF2]], [[bcrypt]], [[scrypt]], [[Argon2]], [[Argon2id]], [[HKDF]], [[Key-Derivation-Functions]], [[Password-Storage-Design]], [[Password-Cracking-Fundamentals]].

### Module 5 — Cryptographic Protocols (52 notes)

`Cryptographic-Protocols/`

Foundations: [[Introduction-to-Cryptographic-Protocols]], [[Protocol-Design-Principles]], [[Protocol-Participants]], [[Protocol-Messages]], [[Nonces-and-Challenges]], [[Session-Keys]], [[Key-Establishment]], [[Authentication-Protocols]], [[Replay-Protection]], [[Protocol-State-Machines]], [[Downgrade-Attacks]], [[Protocol-Versioning]], [[Formal-Protocol-Analysis]].

TLS: [[Introduction-to-TLS]], [[SSL-and-TLS-History]], [[TLS-1.2]], [[TLS-1.3]], [[TLS-Handshake]], [[ClientHello]], [[ServerHello]], [[Key-Share]], [[Certificate-Exchange]], [[Certificate-Verification]], [[Finished-Messages]], [[Session-Resumption]], [[PSK]], [[Cipher-Suites]], [[HKDF-in-TLS]], [[AEAD-in-TLS]], [[Perfect-Forward-Secrecy-TLS]], [[TLS-Extensions]], [[Certificate-Pinning]], [[Mutual-TLS]], [[Common-TLS-Attacks]], [[TLS-Configuration-and-Testing]].

Other: [[SSH]], [[IPsec]], [[IKEv2]], [[WireGuard]], [[OpenVPN]], [[Kerberos]], [[OAuth2-Security]], [[OpenID-Connect-Security]], [[DNSSEC]], [[Secure-Email]], [[S-MIME]], [[OpenPGP]], [[Signal-Protocol-Fundamentals]], [[End-to-End-Encryption]], [[Double-Ratchet-Algorithm]], [[Secure-Group-Communication]], [[Cryptographic-Protocols-in-IoT]].

### Module 6 — Cryptographic Attacks (61 notes)

`Cryptographic-Attacks/`

Classical/statistical: [[Introduction-to-Cryptanalysis]], [[Frequency-Analysis]], [[Brute-Force-Attacks-Crypto]], [[Dictionary-Attacks-Crypto]], [[Known-Plaintext-Attacks-Crypto]], [[Chosen-Plaintext-Attacks-Crypto]], [[Chosen-Ciphertext-Attacks-Crypto]], [[Related-Key-Attacks]], [[Differential-Cryptanalysis]], [[Linear-Cryptanalysis]], [[Integral-Cryptanalysis]], [[Meet-in-the-Middle-Attacks]], [[Birthday-Attacks-Crypto]], [[Collision-Attacks]], [[Preimage-Attacks]].

Implementation: [[Side-Channel-Attacks]], [[Timing-Attacks]], [[Cache-Attacks]], [[Power-Analysis]], [[Electromagnetic-Analysis]], [[Fault-Injection]], [[Differential-Fault-Analysis]], [[Padding-Oracle-Attacks]], [[Chosen-Ciphertext-Vulnerabilities]], [[Weak-Random-Number-Generation]], [[Nonce-Reuse-Attacks]], [[IV-Reuse]], [[Key-Reuse]], [[Insecure-Key-Storage]], [[Hardcoded-Cryptographic-Secrets]], [[Insecure-Error-Handling]], [[Timing-Safe-Comparison-Failures]].

Protocol: [[Man-in-the-Middle-Crypto]], [[Replay-Attacks-Crypto]], [[Downgrade-Attacks-Crypto]], [[Certificate-Validation-Failures]], [[Weak-Cipher-Suite-Negotiation]], [[TLS-Misconfiguration]], [[Invalid-Signature-Verification]], [[Key-Substitution]], [[Unknown-Key-Share-Attacks]], [[Reflection-Attacks-Crypto]], [[Protocol-Confusion]], [[Cross-Protocol-Attacks]].

Advanced: [[RSA-Factorization-Attacks]], [[Small-Exponent-Attacks]], [[Common-Modulus-Attacks]], [[Bleichenbacher-Attack]], [[ROBOT-Attack]], [[Heartbleed]], [[Lucky-Thirteen]], [[BEAST]], [[CRIME-and-BREACH]], [[POODLE]], [[Logjam]], [[Weak-DH-Parameter-Attacks]], [[Hash-Length-Extension-Attacks]], [[Chosen-Prefix-Collision-Attacks]], [[Quantum-Cryptanalysis]], [[Shor-Algorithm]], [[Grover-Algorithm]].

### Module 7 — Practical Implementations (101 notes/labs)

`Practical-Implementations/` with subdirectories `Python/` (25), `C/` (16), `OpenSSL/` (19), `Key-Management/` (17), `File-Encryption/` (3), `Protocol-Implementation/` (4), `Cryptanalysis-Labs/` (7), `Testing-and-Validation/` (10). The exact items are listed in `PROGRESS.md`.

---

## 5. Module Descriptions

- Module 1 builds the mathematical and conceptual language. It ends with standards and adversary models so later notes can state precise security claims.
- Module 2 explains symmetric algorithm internals from classical ciphers through AES and ChaCha20, then modes and authenticated encryption, with library-based implementations.
- Module 3 covers public-key mathematics, RSA, key exchange, ECC, signatures, and the current NIST post-quantum standards.
- Module 4 covers hash constructions, MD5/SHA-1 deprecation, SHA-2/SHA-3, MACs, password hashing, and KDFs.
- Module 5 explains cryptographic protocols, with TLS 1.3 at message level and a survey of other security protocols.
- Module 6 analyzes cryptanalytic attacks, separating mathematical breaks from implementation and protocol failures.
- Module 7 turns theory into working code and complete labs across eight categories.

---

## 6. Topic Dependencies

### Learning path

```mermaid
flowchart TD
    PRE["Programming and algebra basics"] --> M1["Module 1: Fundamentals and Mathematics"]
    M1 --> M2["Module 2: Symmetric Cryptography"]
    M1 --> M3["Module 3: Asymmetric Cryptography"]
    M2 --> M4["Module 4: Hashing and MAC"]
    M3 --> M4
    M2 --> M5["Module 5: Protocols"]
    M3 --> M5
    M4 --> M5
    M2 --> M6["Module 6: Cryptographic Attacks"]
    M3 --> M6
    M4 --> M6
    M5 --> M7["Module 7: Practical Implementations"]
    M6 --> M7
```

### Mathematics-to-algorithm dependencies

```mermaid
flowchart TD
    MOD["Modular arithmetic"] --> RSA["RSA"]
    MOD --> DH["Diffie-Hellman"]
    PRIME["Prime numbers and GCD"] --> RSA
    EULER["Euler totient and Fermat"] --> RSA
    FF["Finite fields"] --> AES["AES"]
    FF --> ECC["Elliptic-curve cryptography"]
    GROUP["Groups and ECDLP"] --> ECC
    POLY["Polynomials over finite fields"] --> AES
    PROB["Probability and entropy"] --> SEC["Security proofs and key strength"]
    PROB --> HASH["Hash collision bounds"]
    COMPLEX["Computational complexity"] --> SEC
```

### Symmetric, asymmetric, and hybrid relationships

```mermaid
flowchart TD
    SYM["Symmetric encryption: fast, shared key"] --> HYBRID["Hybrid encryption"]
    ASYM["Asymmetric encryption: key encapsulation"] --> HYBRID
    ASYM --> SIG["Digital signatures"]
    HASH["Hash functions"] --> SIG
    HASH --> MAC["MACs"]
    KDF["Key derivation"] --> SYM
    KDF --> ASYM
    HYBRID --> TLS["TLS and secure messaging"]
```

### Primitives, protocols, and applications

```mermaid
flowchart TD
    P1["Block ciphers and AEAD"] --> PROTO["Cryptographic protocols"]
    P2["Hash functions and MACs"] --> PROTO
    P3["Key exchange and signatures"] --> PROTO
    PROTO --> APP1["Secure web and email"]
    PROTO --> APP2["VPNs and messaging"]
    PROTO --> APP3["Code signing and PKI"]
    ATT["Cryptanalysis"] --> PROTO
```

---

## 7. Recommended Learning Sequence

1. Module 1 concepts in order, then the mathematics in order. Do the mathematical Python labs alongside.
2. Module 2 foundations and classical ciphers, then AES internals slowly, then modes, then library implementations.
3. Module 3 foundations, RSA, Diffie-Hellman, ECC, then post-quantum.
4. Module 4 hash constructions, algorithms, MACs, then password hashing and KDFs.
5. Module 5 protocol foundations, TLS 1.3, then other protocols.
6. Module 6 attacks in listed order.
7. Module 7 labs in category order, using VMs and local environments only.

---

## 8. Practical Exercises

Mathematical labs, symmetric labs, asymmetric labs, hashing/MAC labs, protocol labs, cryptanalysis labs, Python/C/OpenSSL implementation labs, key-management lifecycle, and test-vector validation. All labs use local data, toy values, or intentionally vulnerable local applications. Never attack public systems.

---

## 9. Required Tools and Libraries

Python 3.11+ with `cryptography`, `hashlib`, `hmac`, `secrets`, `argon2-cffi`, `pycryptodome` (educational); GCC and OpenSSL development headers; OpenSSL CLI 3.x; optional SageMath, GMP, Wireshark, TShark, Python virtual environments.

---

## 10. Recommended Lab Environments

- Ubuntu 24.04 LTS VM or container with Python venv and build tools.
- Isolated network for TLS and protocol labs; local HTTPS server with self-signed lab certificates.
- No real keys, credentials, or production systems. Use dummy keys and passwords.

---

## 11. Cross-Links to Other Vault Sections

| Topic | Related section | Connection |
|---|---|---|
| Primitives and modes | `01-Networking-Fundamentals/` | TLS, IP, DNS foundations |
| Randomness and key storage | `02-System-Security/` | Host hardening and secure configuration |
| TLS, VPN, DNSSEC | `03-Network-Security/` | Secure protocols and monitoring |
| Password hashing, KDFs | `06-Operating-System-Security/` | Authentication and credential storage |
| TLS and secrets | `07-Web-Security/` | Web transport and secret handling |
| Attack analysis | `08-Penetration-Testing/` | Authorised testing context |
| Hashes and signatures | `09-Digital-Forensics/` | Integrity evidence |
| Malware signing | `10-Malware-Analysis/` | Code signing and evasion |
| Certificates and identity | `11-Identity-and-Access-Management/` | PKI and authentication |
| Standards | `12-Security-Standards-and-Frameworks/` | Governance |
| Cryptographic incidents | `13-Security-Research-and-Case-Studies/` | Real failures |
| Labs | `14-Practical-Labs-and-CTFs/` | Extra practice |
| Standards library | `15-References-and-Resources/` | Shared references |

---

## 12. Module Completion Criteria

Per note: mathematical correctness, algorithm correctness, correct parameters and key sizes, no deprecated algorithms recommended for new systems, verified standard names/status, working code with language tags, correct test vectors, valid Mermaid (no semicolons inside diagrams), resolving links, references with access dates, no duplication.

- [ ] Module 1: 58 notes; every equation defined and numerically demonstrated.
- [ ] Module 2: 54 notes; AES round-by-round with worked state matrices; modes comparison table; library implementations.
- [ ] Module 3: 63 notes; RSA and ECC derivations; post-quantum standards named correctly (FIPS 203/204/205).
- [ ] Module 4: 49 notes; HMAC derivation; password hashing comparison; deprecation reasons for MD5/SHA-1.
- [ ] Module 5: 52 notes; TLS 1.3 message-level explanation and diagrams.
- [ ] Module 6: 61 notes; each attack with prerequisites, mechanism, detection, mitigation, and current practicality.
- [ ] Module 7: 101 notes/labs; all 20 lab sections in order; code explained and tested where possible.

---

## 13. Final Practical Assessment

1. Derive RSA keys from small primes, encrypt and decrypt a toy message, then explain why the example is insecure.
2. Implement the AES state matrix transformations on a given test vector and compare with a library.
3. Show that ECB leaks patterns and that CBC without a MAC is malleable.
4. Demonstrate GCM nonce reuse with a locally generated example and explain the consequences.
5. Compute a modular inverse with extended Euclid and use it in a toy RSA example.
6. Explain the WPA2-style four-way handshake concept using hash and MAC primitives.
7. Generate, inspect, and verify a certificate chain locally.
8. Hash a password with Argon2id and explain work-factor and memory choices.
9. Inspect a TLS 1.3 handshake with a local server and map messages to the note's sequence diagram.
10. Write a test suite using official vectors and negative tests for one primitive.

---

## References

- [NIST Cryptographic Standards and Guidelines](https://csrc.nist.gov/projects/cryptographic-standards-and-guidelines) — NIST, current. Accessed 2026-11-24.
- [FIPS 197: Advanced Encryption Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.197.pdf) — NIST, 2001. Accessed 2026-11-24.
- [FIPS 202: SHA-3 Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.202.pdf) — NIST, 2015. Accessed 2026-11-24.
- [RFC 9846: TLS 1.3](https://www.rfc-editor.org/rfc/rfc9846) — IETF, July 2026. Current specification, obsoletes RFC 8446. Accessed 2026-11-24.
- [RFC 8446: TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446) — IETF, 2018. Original specification, obsoleted by RFC 9846. Accessed 2026-11-24.
- [Python cryptography documentation](https://cryptography.io/en/latest/) — Python Cryptographic Authority, current. Accessed 2026-11-24.
- [OpenSSL documentation](https://docs.openssl.org/) — OpenSSL Project, current. Accessed 2026-11-24.
