---
title: Cryptographic Primitives
aliases:
  - Primitives
  - Building Blocks of Cryptography
tags:
  - cryptography
  - fundamentals
  - primitives
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Cryptographic Primitives

> [!info]+ Key idea
>
> Cryptographic primitives are small, well-defined building blocks with precisely stated security properties. Complex systems are assembled from them, but a primitive's strength never automatically transfers to the whole system: composition, parameter choice, and usage rules determine the result.

## What qualifies as a primitive

A primitive is a cryptographic building block that performs one narrow job and has one or more well-defined security properties. It is specified independently of any particular application, which allows it to be analysed once and reused many times.

Typical primitives include block ciphers, stream ciphers, hash functions, pseudo-random functions, message authentication codes, digital signature algorithms, key-agreement methods, public-key encryption methods, and random number generators. See [[Block-Ciphers]], [[Stream-Ciphers]], [[Cryptographic-Hash-Functions]], [[Message-Authentication-Codes]], [[Digital-Signatures]], [[Key-Agreement]], [[Public-Key-Encryption]], and [[Secure-Random-Number-Generation]].

The defining features are:

A small, formal interface with typed inputs and outputs.

A precise security goal stated as a game against an adversary.

Independence from any specific application or protocol, so that the same primitive can appear in many systems.

A standardised set of parameters so that implementations interoperate.

A primitive is different from a scheme. A scheme combines primitives into a complete solution with a security proof, such as AES-GCM or RSA-OAEP; see [[Cryptographic-Schemes]]. It is also different from a protocol, which is an interaction among parties; see [[Introduction-to-Cryptographic-Protocols]].

> [!note]+ Why the distinction matters
>
> If you know which primitive a system uses, you know only a small part of its security. A system can use AES correctly as a primitive and still be broken by a reused nonce, a malleable mode, or a protocol flaw. Always ask how the primitive is composed.

## A taxonomy of primitives

Primitives are often grouped by the security property they provide.

Confidentiality primitives hide content. Block ciphers and stream ciphers belong here, together with the modes that apply them; see [[Secret-Key-Encryption]], [[Advanced-Encryption-Standard]], and [[ChaCha20]].

Integrity primitives detect change. Cryptographic hash functions and message authentication codes belong here; see [[Hash-Properties]] and [[HMAC]].

Authenticity and non-repudiation primitives prove origin. Digital signatures belong here; see [[Digital-Signature-Fundamentals]] and [[Non-Repudiation]].

Key-establishment primitives let parties agree on secrets. Diffie-Hellman, elliptic-curve Diffie-Hellman, and key-encapsulation mechanisms belong here; see [[Diffie-Hellman-Key-Exchange]], [[Elliptic-Curve-Diffie-Hellman]], and [[Key-Encapsulation]].

Randomness primitives generate values that attackers cannot predict; see [[Randomness-and-Entropy]] and [[Secure-Random-Number-Generation]].

Some primitives serve several roles. A block cipher can be used for encryption, for building a hash function, for a pseudo-random function, and for a message authentication code. A hash function can be used for integrity, for password storage, for key derivation, and as a component of signatures. This reuse is powerful but dangerous, because the security proof for one use may not hold for another. Key separation and domain separation are the standard defences; see [[Key-Derivation-Functions]] and [[Cross-Protocol-Attacks]].

The following diagram maps primitives to the goals they serve.

```mermaid
flowchart TD
    P["Cryptographic primitives"] --> C["Confidentiality"]
    P --> I["Integrity"]
    P --> A["Authenticity"]
    P --> K["Key establishment"]
    P --> R["Unpredictability"]
    C --> C1["Block ciphers and stream ciphers"]
    I --> I1["Hash functions and MACs"]
    A --> A1["Digital signatures"]
    K --> K1["DH, ECDH and KEMs"]
    R --> R1["CSPRNGs and entropy sources"]
    C1 --> S["Schemes: AEAD, RSA-OAEP, signatures"]
    I1 --> S
    A1 --> S
    K1 --> S
    R1 --> S
```

The diagram shows the many-to-one relationship: several primitives feed a single scheme. For example, an AEAD scheme may use a block cipher, a universal hash, and a nonce. If any input is weak or misused, the scheme fails.

## Security properties of the main primitives

Each primitive has a characteristic goal, and the goals are not interchangeable.

A block cipher should behave like a random permutation to anyone who does not know the key. An attacker with chosen plaintexts and chosen ciphertexts should not be able to distinguish it from a random permutation with better than negligible advantage. See [[Block-Ciphers]] and [[Chosen-Plaintext-Attacks]].

A stream cipher should produce a keystream indistinguishable from random bits, given the key is unknown and the nonce is unique. See [[Stream-Ciphers]].

A hash function should be preimage resistant, second-preimage resistant and collision resistant. These are separate goals with different complexities; see [[Hash-Properties]], [[Preimage-Resistance]], [[Second-Preimage-Resistance]], and [[Collision-Resistance]].

A message authentication code should be unforgeable under chosen-message attack. An attacker who can request tags for chosen messages should not be able to produce a valid tag for a new message; see [[Message-Authentication-Codes]].

A signature scheme should be existentially unforgeable under chosen-message attack; see [[Digital-Signatures]].

A key-agreement scheme should produce a shared value indistinguishable from random to a passive observer, and should not leak the private inputs; see [[Key-Agreement]] and [[Elliptic-Curve-Diffie-Hellman]].

A pseudo-random generator should stretch a short random seed into a long output that no efficient attacker can distinguish from uniform randomness; see [[Secure-Random-Number-Generation]].

> [!important]+ Properties do not combine automatically
>
> A hash function that is collision resistant is not necessarily a good MAC when used as $\text{MAC}(k, m) = H(k \,\|\, m)$, because of length-extension attacks. HMAC uses a specific nested construction instead; see [[HMAC]] and [[Hash-Length-Extension-Attacks]]. This is the clearest example of why composition must be proved rather than assumed.

## Hard problems and primitives

Primitives are often built on computational problems believed to be hard.

Factoring large composite numbers underlies RSA; see [[Introduction-to-RSA]].

The discrete logarithm problem underlies Diffie-Hellman and DSA; see [[Discrete-Logarithm-Problem]].

The elliptic-curve discrete logarithm problem underlies ECC; see [[ECDLP]].

Lattice problems, especially variants of learning with errors, underlie the post-quantum standards ML-KEM and ML-DSA; see [[Lattice-Based-Cryptography]], [[ML-KEM]], and [[ML-DSA]].

Hash-based constructions underlie SLH-DSA and many practical MACs; see [[SLH-DSA]].

The relationship between a hard problem and a primitive is not enough by itself. As explained in [[History-and-Evolution-of-Cryptography]], early knapsack cryptosystems were based on an NP-hard problem but still broken, because the public key leaked the private structure. A reduction is needed: a proof that breaking the scheme implies solving the problem. See [[Computational-Complexity-in-Cryptography]].

## Symmetry and asymmetry in primitives

Symmetric primitives use one shared secret and are fast. They include block ciphers, stream ciphers, MACs, and symmetric key derivation.

Asymmetric primitives use a key pair and are slower but solve key distribution and non-repudiation. They include public-key encryption, signatures, and key agreement.

Unkeyed primitives such as hash functions use no secret at all. They still provide security properties because of computational assumptions about inversion and collision finding.

Randomness primitives may have no input at all beyond a seed and are judged by unpredictability rather than invertibility.

A modern system almost always combines symmetric and asymmetric primitives. The asymmetric part establishes or wraps a key; the symmetric part protects the bulk data. This hybrid pattern appears in TLS, secure messaging, and disk encryption; see [[Key-Encapsulation]] and [[Hybrid-Post-Quantum-Key-Exchange]].

## A worked composition example

To see how primitives combine, consider building a secure channel. The ingredients might be:

1. A key-agreement primitive, such as X25519, to derive a shared secret; see [[X25519]].
2. A key-derivation function, such as HKDF, to turn the shared secret into distinct traffic keys; see [[HKDF]].
3. An AEAD scheme, such as AES-GCM, to encrypt records; see [[GCM]].
4. A signature primitive, such as Ed25519, to authenticate the key agreement; see [[Ed25519]].
5. A hash function inside the signature and the KDF; see [[SHA-2]].
6. A CSPRNG to generate ephemeral keys and nonces; see [[Secure-Random-Number-Generation]].

Each primitive contributes one property. The protocol must specify the order of operations, the exact inputs to each function, and how values are bound to the session. If the hash in step 4 is replaced with a weaker one, the whole channel may be vulnerable even though AES remains strong. If nonces repeat in step 3, AEAD security collapses. This is why [[TLS-1.3]] contains detailed rules about transcript hashing and key separation.

```python
# Illustrative composition using maintained library APIs.
# Objective: show how distinct primitives are combined with labelled subkeys.
# Dependencies: Python 3.11+, cryptography
# This is NOT a complete protocol and must not be used to secure real traffic.

import os
from cryptography.hazmat.primitives import hashes
from cryptography.hazmat.primitives.kdf.hkdf import HKDF
from cryptography.hazmat.primitives.ciphers.aead import AESGCM

shared_secret = os.urandom(32)  # stands in for an ECDH output in this illustration

client_key = HKDF(
    algorithm=hashes.SHA256(),
    length=32,
    salt=b"lab-salt-not-a-secret",
    info=b"client-to-server traffic key v1",
).derive(shared_secret)

server_key = HKDF(
    algorithm=hashes.SHA256(),
    length=32,
    salt=b"lab-salt-not-a-secret",
    info=b"server-to-client traffic key v1",
).derive(shared_secret)

print("keys distinct:", client_key != server_key)
nonce = os.urandom(12)
ciphertext = AESGCM(client_key).encrypt(nonce, b"lab message", b"header")
print("ciphertext length:", len(ciphertext))
```

Installation: `pip install cryptography` in a lab virtual environment. HKDF derives two different keys from the same secret using the `info` label, which is the domain-separation mechanism. The salt is public but should be unique per context in real protocols. AESGCM encrypts with one derived key and a fresh nonce. Expected output: the keys differ, and the ciphertext length equals the message length plus sixteen bytes for the tag. This is a described expectation, not recorded output. Common errors include using the same `info` label for both directions and reusing nonces. Production limitations: this snippet has no authentication of the key agreement, no transcript binding, and no replay protection, so it is not a protocol.

## Primitives and standards

Standardisation is what turns a research primitive into a deployable one. A standard fixes parameters, encodings, and test vectors so that independent implementations interoperate.

For symmetric encryption: AES is FIPS 197, and GCM is specified in NIST SP 800-38D.

For hashing: SHA-2 is FIPS 180-4 and SHA-3 is FIPS 202.

For randomness: NIST SP 800-90A, 800-90B and 800-90C cover generators and entropy sources.

For public key: RSA is RFC 8017, elliptic curves are covered by FIPS 186-5 and RFC 7748.

For post-quantum: ML-KEM is FIPS 203, ML-DSA is FIPS 204 and SLH-DSA is FIPS 205, all final standards published in 2024.

See [[Cryptographic-Standards-and-Recommendations]] for the full picture and for the rule that standards status must be date-stamped.

> [!warning]+ Avoid obsolete primitives
>
> DES, RC4, MD5 and SHA-1 are historical. They may appear in old systems, but they must not be selected for new designs. Each was once considered strong, which is exactly why studying their deprecation is useful. See [[History-and-Evolution-of-Cryptography]].

## Three representative primitives in more detail

Abstract descriptions become clearer when attached to concrete examples. The following three primitives illustrate how a narrow interface supports a precise security claim.

The AES block cipher encrypts a 128-bit block under a key of 128, 192 or 256 bits. Internally it arranges the block as a four-by-four matrix of bytes and applies rounds of substitution, row shifting, column mixing and round-key addition. The substitution boxes are nonlinear and are chosen so that small input differences produce unpredictable output differences. The MixColumns step provides diffusion across bytes. Together they implement confusion and diffusion, the two ideas introduced in [[Confusion-and-Diffusion]]. The security claim is that AES behaves like a random permutation to an attacker who does not know the key, within the limits of the best published attacks. See [[Advanced-Encryption-Standard]] and [[AES-MixColumns]].

SHA-256 maps a message of length less than $2^{64}$ bits to a 256-bit digest. It pads the message, splits it into 512-bit blocks, and processes them through a compression function with eight chaining variables and sixty-four rounds. The design ensures that changing one input bit changes roughly half the output bits, a property called the avalanche effect; see [[Avalanche-Effect]]. SHA-256 provides collision resistance at roughly 128 bits, preimage resistance at 256 bits, and second-preimage resistance at 256 bits. These unequal strengths follow from the birthday bound; see [[Birthday-Bound]] and [[Hash-Length-and-Security]].

X25519 is a key-agreement primitive based on elliptic-curve arithmetic over Curve25519. It takes a private scalar and a public point and produces a shared point whose encoding is the shared secret. The curve was designed with security and implementation in mind: it avoids many exceptional cases, supports constant-time implementations, and uses a prime close to a power of two for efficient arithmetic. Its security relies on the elliptic-curve discrete logarithm problem; see [[Curve25519]], [[X25519]], and [[ECDLP]].

These three primitives have almost nothing in common mathematically, yet each can be described by the same template: a fixed interface, a security goal stated as a game, standardised parameters, and a body of published analysis. That uniformity is what makes them building blocks.

## Interfaces, implementations and misuse resistance

A primitive's specification describes behaviour, not ergonomics. A primitive can be mathematically sound but easy to misuse, and ease of misuse is a real security property of an application programming interface.

Consider nonce handling. A primitive may require a unique nonce per encryption, but if the library generates a random nonce internally and hides it from the caller, the caller cannot accidentally reuse it. This is a misuse-resistant design. If instead the library accepts a caller-supplied nonce with no guidance, mistakes are likely. See [[Misuse-Resistant-Encryption]] and [[Nonce-Reuse-Symmetric]].

Consider error handling. A decryption primitive that returns different errors for a bad tag and a bad length gives an attacker a side channel. Good interfaces return a single generic failure and avoid revealing where verification stopped; see [[Authentication-Failure-Handling]] and [[Insecure-Error-Handling]].

Consider key representation. A primitive that accepts a raw byte string as a key makes it easy to pass a password by mistake. A well-designed interface distinguishes key objects from password objects and forces an explicit derivation step; see [[Key-Derivation-Functions]].

These interface concerns are part of the practical study of primitives. They explain why two libraries implementing the same standard can have very different safety records. The mathematical security claim is unchanged, but the probability of implementation error changes dramatically.

> [!tip]+ Evaluating a library
>
> Check whether it uses maintained code, implements current standards, exposes misuse-resistant defaults, generates randomness from the operating system, and documents nonce and key requirements clearly. Prefer high-level authenticated encryption interfaces over raw block cipher calls; see [[AEAD]] and the Python implementation labs in Module 7.

## Summary

Primitives are small building blocks with formal interfaces and precise security goals. They fall into families serving confidentiality, integrity, authenticity, key establishment and randomness, and they are often built on hard computational problems. Security does not transfer automatically from primitives to schemes, so composition must be specified and proved. Standards pin down parameters and enable interoperability. The final post-quantum primitives are ML-KEM, ML-DSA and SLH-DSA in FIPS 203, 204 and 205.

The next note, [[Cryptographic-Schemes]], explains how primitives are assembled into complete constructions.

## References

- [Handbook of Applied Cryptography](https://cacr.uwaterloo.ca/hac/) — Menezes, van Oorschot and Vanstone, CRC Press, 1996. Accessed 2026-11-24.
- [RFC 4949: Internet Security Glossary, Version 2](https://www.rfc-editor.org/rfc/rfc4949) — Internet Engineering Task Force, 2007. Accessed 2026-11-24.
- [FIPS 180-4: Secure Hash Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.180-4.pdf) — National Institute of Standards and Technology, 2015. Accessed 2026-11-24.
- [FIPS 202: SHA-3 Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.202.pdf) — National Institute of Standards and Technology, 2015. Accessed 2026-11-24.
- [RFC 5869: HMAC-based Extract-and-Expand Key Derivation Function](https://www.rfc-editor.org/rfc/rfc5869) — Internet Engineering Task Force, 2010. Accessed 2026-11-24.
- [RFC 5116: An Interface and Algorithms for Authenticated Encryption](https://www.rfc-editor.org/rfc/rfc5116) — Internet Engineering Task Force, 2008. Accessed 2026-11-24.
- [FIPS 203: Module-Lattice-Based Key-Encapsulation Mechanism Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.203.pdf) — National Institute of Standards and Technology, 2024. Accessed 2026-11-24.
