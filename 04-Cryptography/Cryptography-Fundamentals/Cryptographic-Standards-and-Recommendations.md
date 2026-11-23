---
title: Cryptographic Standards and Recommendations
aliases:
  - Cryptographic Standards
  - Crypto Standards
tags:
  - cryptography
  - fundamentals
  - standards
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Cryptographic Standards and Recommendations

> [!info]+ Key idea
>
> Cryptographic standards fix algorithms, parameters, encodings and usage rules so that independent implementations interoperate and can be evaluated. As of 2026-11-24, FIPS 203, 204 and 205 are final post-quantum standards, and older algorithms such as DES, MD5 and SHA-1 are deprecated. Standards status is time-sensitive and must always be date-stamped.

## Why standards exist

A cryptographic algorithm described only in a research paper is not yet deployable. Different implementers may choose different byte orders, padding rules, parameter encodings or error behaviour, and their products will not interoperate. Standards resolve this by specifying every detail needed for compatibility; see [[Cryptographic-Algorithms]].

Standards also record consensus about security. When NIST publishes a FIPS or the IETF publishes an RFC, the document reflects review by experts and often a public analysis period; see [[Kerckhoffs-Principle]]. Choosing a standardised algorithm is therefore a way of inheriting that review rather than performing it yourself; see [[Security-Through-Obscurity]].

Finally, standards support governance. Organisations need to demonstrate compliance with rules about algorithm use, key length and deprecation. Documents such as NIST SP 800-131A define transitions and deadlines; see the transition guidance described below.

> [!important]+ Status changes over time
>
> An algorithm that was recommended decades ago may be deprecated now. Every statement about a recommended algorithm should carry a date. This note was checked on 2026-11-24.

## The main standards bodies

NIST, the National Institute of Standards and Technology, publishes Federal Information Processing Standards, abbreviated FIPS, and Special Publications in the SP 800 series. FIPS documents specify algorithms; SP documents give guidance on modes, key management, randomness and transitions.

The IETF publishes Requests for Comments, abbreviated RFCs, through working groups. RFCs define internet protocols and often the cryptographic mechanisms they use; see [[TLS-1.3]] and the TLS notes in Module 5.

ISO and IEC publish international standards, including the ISO/IEC 27000 family for information security management and ISO/IEC 18033 for encryption algorithms. These often overlap with NIST guidance.

ETSI and national bodies publish additional standards for telecommunications and specific industries.

IANA maintains registries of protocol identifiers, such as TLS cipher suites and named groups; see [[Cipher-Suites]].

For a learner, NIST and IETF documents cover nearly everything in this series; see the vault's `15-References-and-Resources/` domain for a shared standards library.

## Core standards map

The following table lists the documents most relevant to this series.

| Purpose | Standard | Notes |
|---|---|---|
| Block cipher | FIPS 197 | AES with 128, 192 and 256-bit keys |
| Hash function | FIPS 180-4 | SHA-1 and SHA-2 family |
| Hash function | FIPS 202 | SHA-3 and SHAKE |
| Digital signatures | FIPS 186-5 | DSA, ECDSA and EdDSA |
| Key encapsulation | FIPS 203 | ML-KEM, final in 2024 |
| Digital signatures | FIPS 204 | ML-DSA, final in 2024 |
| Digital signatures | FIPS 205 | SLH-DSA, final in 2024 |
| Block cipher modes | NIST SP 800-38A and successors | CBC, CTR, GCM, XTS and others |
| Random generation | NIST SP 800-90A, B and C | Deterministic generators and entropy sources |
| Key establishment | NIST SP 800-56A, B and C | Pairwise and group key establishment |
| Key management | NIST SP 800-57 | Key lifecycle and strength guidance |
| Algorithm transitions | NIST SP 800-131A | Deprecation and disallowance dates |
| Authentication | NIST SP 800-63B | Digital identity guidance |
| TLS | RFC 8446 | TLS 1.3 |
| RSA | RFC 8017 | PKCS number 1 version 2.2 |
| Elliptic curves for security | RFC 7748 | Curve25519 and Curve448 |
| EdDSA signatures | RFC 8032 | Ed25519 and Ed448 |
| Key derivation | RFC 5869 | HKDF |
| Stream cipher | RFC 7539 | ChaCha20 and Poly1305 |
| Authenticated encryption interface | RFC 5116 | AEAD interface and algorithms |
| Password hashing | RFC 9106 | Argon2 |
| Randomness requirements | RFC 4086 | General guidance |

See [[Advanced-Encryption-Standard]], [[SHA-2]], [[SHA-3]], [[ML-KEM]], [[ML-DSA]], [[SLH-DSA]], [[GCM]], [[XTS]], [[Secure-Random-Number-Generation]], [[Key-Agreement]], [[Keys-and-Keyspaces]], [[HKDF]], [[ChaCha20]], and [[Argon2]] for the technical content behind each entry.

## Post-quantum standards status

NIST began a public post-quantum standardisation process in 2016. Submissions were evaluated over several rounds on security, performance and implementation characteristics. In 2022 NIST selected algorithms for key establishment and signatures, and in August 2024 it published the first final standards:

FIPS 203 specifies ML-KEM, a module-lattice-based key-encapsulation mechanism derived from CRYSTALS-Kyber; see [[ML-KEM]].

FIPS 204 specifies ML-DSA, a module-lattice-based digital signature derived from CRYSTALS-Dilithium; see [[ML-DSA]].

FIPS 205 specifies SLH-DSA, a stateless hash-based signature derived from SPHINCS+; see [[SLH-DSA]].

These are final standards, not drafts. It is incorrect to describe them as draft algorithms or to use only the competition names when referring to the standardised schemes. The competition names remain useful for discussing the submitted algorithms; see [[Post-Quantum-Cryptography]].

> [!warning]+ Verify before quoting status
>
> Standards status and additional algorithm selections continue to evolve. Before writing time-sensitive guidance, check the NIST post-quantum project page and the current FIPS list. This note records the state as of 2026-11-24.

Migration is underway. Because implementations, protocols and certificates take years to update, deployments commonly use hybrid key exchange that combines a classical elliptic-curve exchange with a post-quantum one; see [[Hybrid-Post-Quantum-Key-Exchange]]. The hybrid approach keeps the connection secure if either component remains sound. Long-term confidentiality is the main driver, because an attacker can record traffic today and decrypt it later; see [[Perfect-Forward-Secrecy]] and [[Shor-Algorithm]].

## Deprecated and disallowed algorithms

Standards distinguish algorithms that are acceptable, deprecated and disallowed. Deprecated algorithms may still be supported for compatibility but should not be used in new systems. Disallowed algorithms must not be used for protected information.

| Algorithm | Current guidance | Reason |
|---|---|---|
| DES | Disallowed | 56-bit key is brute-forceable |
| RC4 | Disallowed | Output biases |
| MD5 | Disallowed for signatures and collision use | Practical collisions |
| SHA-1 | Deprecated and disallowed for signatures | Practical collisions demonstrated |
| 3DES | Deprecated and disallowed for new use | Small effective block and key strength |
| RSA 1024 | Disallowed | Insufficient factoring resistance |
| RSA 2048 | Limited long-term use | About 112 bits of security |
| ECB mode | Not acceptable for general encryption | Leaks plaintext patterns |
| Unauthenticated CBC or CTR | Not recommended as complete protection | No integrity |

See [[History-and-Evolution-of-Cryptography]] for the history of these deprecations, [[SHA-1]] for the collision results, and [[ECB]] and [[Authenticated-Encryption]] for the mode guidance.

> [!important]+ Recommended baseline
>
> New systems typically use AES-256-GCM or ChaCha20-Poly1305 for data encryption, SHA-256 or SHA-3 for hashing, X25519 or a post-quantum KEM for key establishment, Ed25519 or a post-quantum signature for signing, and Argon2id for password storage. Each choice must be checked against the deployment's constraints and the current standard; see [[Cryptographic-Security-Levels]].

## How to check a standard

A reliable process avoids most mistakes.

Identify the exact document and version. A standard may have multiple revisions, and requirements can change; see [[Cryptographic-Algorithms]].

Check the publication date and status. Look for superseding documents and errata.

Read the algorithm's parameter sets rather than relying on memory. Standards define multiple sets with different security levels; see [[Cryptographic-Security-Levels]].

Check test vectors and validate implementations against them; see [[Cryptographic-Algorithms]].

Check the transition guidance for deprecated options; see the NIST transition guidance in the plan.

Record the check date in design documents, because status changes; see [[Threat-Models]].

```mermaid
flowchart TD
    A["Need a cryptographic mechanism"] --> B["Consult current standards and RFCs"]
    B --> C["Choose algorithm and exact parameter set"]
    C --> D["Check deprecation and transition guidance"]
    D --> E["Implement using maintained library"]
    E --> F["Validate against official test vectors"]
    F --> G["Document standard version and check date"]
    G --> H["Review when standards or threats change"]
    H --> B
```

The diagram treats standard selection as a cycle, not a one-time decision; see [[History-and-Evolution-of-Cryptography]] for examples of why algorithms had to be replaced.

## Recommendations in practice

Standards tell you which algorithms are acceptable; they do not guarantee a secure system. The following practices turn a standard into a safe deployment.

Use high-level authenticated encryption interfaces rather than composing primitives by hand; see [[AEAD]] and [[Misuse-Resistant-Encryption]].

Use maintained libraries and track security advisories; see [[Cryptographic-Primitives]].

Use the operating system random source through a secure API; see [[Secure-Random-Number-Generation]].

Derive separate keys for separate purposes with labelled KDFs; see [[Key-Derivation-Functions]].

Establish algorithm agility so that a deprecated algorithm can be replaced without redesigning the system; see [[TLS-1.3]] and [[Downgrade-Attacks-Crypto]].

Test negative cases, not only known-answer vectors; see [[Authentication-Failure-Handling]].

Document the threat model and the assumptions the design relies on; see [[Threat-Models]].

> [!tip]+ A good design note
>
> State the exact algorithm and parameter set, the standard and version, the security level claimed, the adversary model assumed, the check date, and the plan for migration when the standard changes. Such a note is short and prevents most ambiguity; see [[Adversary-Models]].

## FIPS documents versus SP documents versus RFCs

The three main document types serve different purposes.

A FIPS is a formal standard that specifies an algorithm or mechanism in detail. It defines inputs, outputs, parameters and often test vectors. FIPS 197 for AES and FIPS 203 for ML-KEM are examples; see [[Advanced-Encryption-Standard]] and [[ML-KEM]].

An SP 800 document is guidance. It may define modes, key-management practices, randomness requirements or transitions. SP 800-38A defines block cipher modes and SP 800-57 covers key management; see [[GCM]] and [[Keys-and-Keyspaces]].

An RFC specifies internet protocols and the mechanisms they use. RFC 8446 defines TLS 1.3, and RFC 8017 specifies RSA; see [[TLS-1.3]] and [[RSA-OAEP]].

A standard may be mandatory for a particular regulated context and advisory elsewhere. This series recommends standardised algorithms because they have been publicly evaluated, not because using them is universally legally required; see [[Kerckhoffs-Principle]].

> [!note]+ Versions matter
>
> A standard can be revised. Always record the revision, such as SP 800-90A Revision 1 or FIPS 180-4; see [[Cryptographic-Algorithms]].

## From standard to implementation

Standards are specifications, not software. Turning one into a safe implementation requires several steps.

Choose a maintained library that implements the standard and is widely used; see [[Cryptographic-Primitives]]. Check the library's documentation for the exact algorithm names and parameter choices.

Validate the implementation against official known-answer vectors; see [[Cryptographic-Algorithms]]. Then add negative tests that check rejection of modified ciphertexts, wrong keys and wrong context labels; see [[Authentication-Failure-Handling]].

Check the usage rules in the standard. A mode may be approved only with particular nonce lengths or data limits; see [[GCM]] and [[Counter-Management]].

Check the implementation's side-channel behaviour. A mathematically correct implementation can leak through timing or memory access; see [[Timing-Attacks]] and [[Side-Channel-Attacks]].

Document the choice with the standard version and a check date; see [[Threat-Models]].

## International and sector-specific standards

ISO and IEC standards often mirror or extend NIST guidance. ISO/IEC 18033 covers encryption algorithms, and the ISO/IEC 27000 family covers information security management. Sector-specific bodies publish additional rules for finance, telecommunications and government.

For this series, the authoritative sources are NIST FIPS and SP documents plus IETF RFCs, because they cover the primitives and protocols being taught; see the vault's `15-References-and-Resources/` domain for the shared standards library. When a domain-specific rule applies, consult that domain's standards directly rather than assuming the general recommendation is sufficient.

## Common mistakes when consulting standards

Several mistakes recur often enough to list explicitly.

Confusing the competition name with the standard name. CRYSTALS-Kyber became ML-KEM in FIPS 203; CRYSTALS-Dilithium became ML-DSA in FIPS 204; SPHINCS+ became SLH-DSA in FIPS 205; see [[ML-KEM]], [[ML-DSA]], and [[SLH-DSA]].

Treating a draft as final. Before August 2024 the post-quantum algorithms were drafts; after that date the three FIPS documents are final; see [[Post-Quantum-Cryptography]].

Quoting a key length without a security level. RSA 3072 bits and AES 128 bits both target roughly 128 bits of security; see [[Cryptographic-Security-Levels]].

Assuming that an algorithm appearing in a standard is appropriate for every use. A standard may define parameters that are unsuitable for a constrained device or a long-lived secret; see [[Cryptographic-Protocols-in-IoT]] and [[Cryptographic-Security-Levels]].

Forgetting the mode. AES is a block cipher, not a complete encryption scheme; see [[Authenticated-Encryption]].

Ignoring errata and revisions. Standards are updated; see [[Cryptographic-Algorithms]].

> [!warning]+ Never cite a standard you have not checked
>
> Verify the document number, version and status from the issuing body before writing it into a design note. This note records a check date precisely so that a reader knows when it was last verified; see [[Threat-Models]].

## Final perspective

Standards are a social technology as much as a technical one. They encode the accumulated experience of researchers, implementers and operators, and they give users a way to ask whether a mechanism has been reviewed; see [[Kerckhoffs-Principle]]. But a standard cannot replace a threat model, correct implementation or sound key management; see [[Threat-Models]] and [[Keys-and-Keyspaces]]. Treat the standards map in this note as a starting point: choose an algorithm, record its exact identifier, verify its current status, and revisit the decision when guidance changes. That habit is the practical conclusion of the entire fundamentals module.

The standards landscape is deliberately conservative: new algorithms are adopted only after extensive public analysis, and deprecated ones are retired only after migration paths exist; see [[History-and-Evolution-of-Cryptography]] and [[Hybrid-Post-Quantum-Key-Exchange]].

## Summary

Cryptographic standards define algorithms, parameters and encodings so that implementations interoperate and can be reviewed. NIST FIPS and SP documents, IETF RFCs and international standards provide the authoritative sources. As of 2026-11-24, FIPS 203, 204 and 205 are final post-quantum standards, while DES, RC4, MD5 and SHA-1 are deprecated or disallowed. Choosing a standard is the start of a process that includes parameter selection, implementation, testing and periodic review.

This completes Module 1. The concepts and models defined here are used throughout the rest of the series.

## References

- [NIST Cryptographic Standards and Guidelines](https://csrc.nist.gov/projects/cryptographic-standards-and-guidelines) — National Institute of Standards and Technology, current. Accessed 2026-11-24.
- [FIPS 197: Advanced Encryption Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.197.pdf) — National Institute of Standards and Technology, 2001. Accessed 2026-11-24.
- [FIPS 202: SHA-3 Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.202.pdf) — National Institute of Standards and Technology, 2015. Accessed 2026-11-24.
- [FIPS 203: Module-Lattice-Based Key-Encapsulation Mechanism Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.203.pdf) — National Institute of Standards and Technology, 2024. Accessed 2026-11-24.
- [FIPS 204: Module-Lattice-Based Digital Signature Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.204.pdf) — National Institute of Standards and Technology, 2024. Accessed 2026-11-24.
- [FIPS 205: Stateless Hash-Based Digital Signature Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.205.pdf) — National Institute of Standards and Technology, 2024. Accessed 2026-11-24.
- [NIST SP 800-131A Revision 2: Transitioning the Use of Cryptographic Algorithms and Key Lengths](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-131Ar2.pdf) — National Institute of Standards and Technology, 2019. Accessed 2026-11-24.
- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — Internet Engineering Task Force, 2018. Accessed 2026-11-24.
- [NIST Post-Quantum Cryptography](https://csrc.nist.gov/projects/post-quantum-cryptography) — National Institute of Standards and Technology, current. Accessed 2026-11-24.
