---
title: Modern Cryptography
aliases:
  - Modern Cryptographic Systems
  - Contemporary Cryptography
tags:
  - cryptography
  - fundamentals
  - modern
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Modern Cryptography

> [!info]+ Key idea
>
> Modern cryptography replaces secret methods with public algorithms, formal security definitions, and standardised parameters. Security is no longer a claim that a cipher looks complicated; it is a quantified statement about an adversary's advantage under an explicit model and an explicit computational assumption.

## What changed from classical cryptography

Classical cryptography, described in [[Classical-Cryptography]], was dominated by substitution, transposition, and mechanical devices. Its security claims were informal: a cipher was considered strong if no one had broken it yet, and the method was often kept secret. Modern cryptography changed all three aspects.

First, algorithms became public. Following Kerckhoffs's principle, the design is published and only the key is secret; see [[Kerckhoffs-Principle]]. The opposite approach, [[Security-Through-Obscurity]], is rejected because hidden designs cannot be independently evaluated.

Second, security became formal. Instead of asking "can the attacker read the message," designers define a game: the attacker interacts with a system under a stated model and tries to achieve a stated goal. A scheme is secure if no efficient attacker has more than negligible advantage in that game. This shift is examined in [[Computational-Security]] and [[Adversary-Models]].

Third, parameters became standardised. Key sizes, block sizes, nonce lengths, and algorithm choices are specified by standards bodies such as NIST and the IETF, and implementations are checked against published test vectors. See [[Cryptographic-Standards-and-Recommendations]].

The result is a discipline in which one can compare schemes meaningfully. Saying "AES with a 128-bit key offers 128 bits of security against known attacks" is a precise claim that can be checked. Saying "this substitution cipher is very secure" is not.

## The three pillars of the modern field

Modern cryptography is usually organised around three kinds of primitive.

Symmetric cryptography uses one shared secret key for both encryption and decryption. It is fast and is the workhorse for bulk data. Block ciphers such as AES and stream ciphers such as ChaCha20 belong here; see [[Secret-Key-Encryption]], [[Advanced-Encryption-Standard]], and [[ChaCha20]].

Asymmetric cryptography, also called public-key cryptography, uses a pair of keys: a public key that can be distributed and a private key that is kept secret. It enables encryption to someone you have never met, digital signatures, and key agreement. RSA, Diffie-Hellman, and elliptic-curve systems belong here; see [[Introduction-to-Public-Key-Cryptography]], [[Public-Key-Encryption]], and [[Digital-Signatures]].

Hash functions and related primitives map arbitrary inputs to fixed-length outputs with strong resistance to inversion and collisions. They support integrity, authentication through MACs, password storage, and many protocol constructions. See [[Cryptographic-Hash-Functions]], [[Hash-Properties]], and [[Message-Authentication-Codes]].

A fourth category, sometimes treated separately, consists of protocols: complete interaction sequences that combine primitives to achieve higher-level goals. TLS 1.3 is the central example; see [[TLS-1.3]] and [[Introduction-to-Cryptographic-Protocols]].

```mermaid
flowchart TD
    P["Modern cryptography"] --> S["Symmetric primitives"]
    P --> A["Asymmetric primitives"]
    P --> H["Hash functions and MACs"]
    S --> S1["Block ciphers: AES"]
    S --> S2["Stream ciphers: ChaCha20"]
    A --> A1["Encryption: RSA and KEMs"]
    A --> A2["Key exchange: DH and ECDH"]
    A --> A3["Signatures: RSA-PSS and Ed25519"]
    H --> H1["Unkeyed hashes: SHA-2 and SHA-3"]
    H --> H2["Keyed MACs: HMAC and Poly1305"]
    S1 --> PR["Protocols: TLS 1.3, messaging, VPNs"]
    A2 --> PR
    A3 --> PR
    H2 --> PR
```

The diagram shows that protocols sit above the primitives. A failure at the primitive level is serious, but a failure at the protocol level can defeat perfectly strong primitives. The TLS handshake, for example, must bind the negotiated parameters to the session keys; otherwise an active attacker can manipulate the negotiation. See [[Protocol-Design-Principles]].

## Public-key cryptography and the key-distribution problem

The central practical obstacle in symmetric cryptography is that both parties need the same secret before they can communicate. If they already share a secret, they could arguably have exchanged the message through that channel. This is the key-distribution problem.

Diffie and Hellman solved the key-agreement part in 1976. Their scheme lets two parties who have never met agree on a shared value over a public channel. Each party has a private exponent and a public value derived from it. Alice computes $A = g^a \bmod p$ and Bob computes $B = g^b \bmod p$, where $p$ is a large prime, $g$ is a generator, and $a$ and $b$ are secret random exponents. After exchanging $A$ and $B$, Alice computes $K = B^a \bmod p$ and Bob computes $K = A^b \bmod p$. Both obtain

$$K \equiv g^{ab} \pmod p$$

Here $p$ is the prime modulus, $g$ the generator of a multiplicative group, $a$ and $b$ the private exponents, $A$ and $B$ the public values, and $K$ the shared secret. An attacker who sees $p$, $g$, $A$ and $B$ must compute $g^{ab}$, which appears to require solving the discrete logarithm problem. See [[Diffie-Hellman-Key-Exchange]] and [[Discrete-Logarithm-Problem]].

The original scheme does not authenticate the parties, so it is vulnerable to a man-in-the-middle attacker who runs one exchange with Alice and another with Bob. Authentication is added through signatures or certificates; see [[Authenticated-Key-Exchange]] and [[Public-Key-Infrastructure]]. Elliptic-curve versions give the same security with much smaller keys, because the best known attacks on elliptic-curve discrete logarithms are generic; see [[Elliptic-Curve-Diffie-Hellman]] and [[X25519]].

Public-key encryption was introduced shortly afterwards. RSA encrypts a message as $c = m^e \bmod n$ and decrypts as $m = c^d \bmod n$, where $n$ is the product of two large primes and $e$ and $d$ are related through the group order. The security rests on the hardness of factoring $n$ and on the RSA problem. See [[Introduction-to-RSA]]. Modern deployments use carefully specified padding such as RSA-OAEP for encryption and RSA-PSS for signatures, because raw RSA is algebraically malleable; see [[RSA-OAEP]] and [[RSA-PSS]].

Public-key operations are much slower than symmetric ones, so real systems use hybrid encryption: generate a random symmetric key, encrypt the data with it, and encrypt or wrap the symmetric key with the public-key scheme. This combines the key-distribution advantage of asymmetric cryptography with the throughput of symmetric cryptography. See [[Key-Encapsulation]].

## Security definitions and the concept of negligible

The formal turn is best understood through the idea of a security parameter. Let $\lambda$ be a security parameter, typically the key length or a related value. A scheme is secure if the probability that any polynomial-time attacker succeeds is negligible in $\lambda$.

A function $f(\lambda)$ is negligible if it decreases faster than the inverse of any polynomial. Formally, for every polynomial $p$ there exists a $\lambda_0$ such that for all $\lambda > \lambda_0$:

$$f(\lambda) < \frac{1}{p(\lambda)}$$

Here $\lambda$ is the security parameter, $f$ is the attacker's success probability or advantage as a function of $\lambda$, and $p$ ranges over all polynomials. The definition captures the idea that increasing the key length eventually makes the attacker's chance smaller than any target an engineer might care about.

Why use polynomials? Polynomial time is the standard mathematical model of efficient computation; see [[Computational-Complexity-in-Cryptography]]. An attacker using super-polynomial time is excluded by the model, just as a brute-force search over $2^{128}$ keys is excluded in practice by the energy and time required.

Common security notions include the following:

- IND-CPA, meaning indistinguishability under chosen-plaintext attack. The attacker can encrypt chosen messages and must distinguish two candidate plaintexts. See [[Chosen-Plaintext-Attacks]].
- IND-CCA, meaning the same game with access to a decryption oracle. This is the standard for encryption schemes used in protocols. See [[Chosen-Ciphertext-Attacks]].
- EUF-CMA, meaning existential unforgeability under chosen-message attack, the standard goal for signatures. The attacker can request signatures on chosen messages and must produce a valid signature on a new message.
- Collision resistance for hash functions, meaning no efficient attacker finds two distinct inputs with the same output. See [[Collision-Resistance]].

Each definition corresponds to a concrete game with a challenger and an attacker. Writing the game explicitly prevents the common mistake of proving one property while actually needing another.

## Modes, authenticated encryption, and the failure of naive composition

A block cipher encrypts only a fixed-size block, so a mode of operation is needed to encrypt longer messages. Early modes such as Electronic Codebook, Cipher Block Chaining, Cipher Feedback, Output Feedback and Counter each have different properties; see [[ECB]], [[CBC]], [[CFB]], [[OFB]], and [[CTR]].

The Electronic Codebook mode applies the block cipher independently to each block. Identical plaintext blocks produce identical ciphertext blocks, so patterns leak. The classic illustration is an image encrypted with ECB in which the outline of the picture remains visible. ECB must never be used for real encryption.

Chaining modes hide patterns but do not authenticate. An attacker who modifies a ciphertext block can cause predictable changes in the plaintext, and padding schemes can turn decryption behaviour into an oracle. Padding-oracle attacks were exploited in real systems; see [[Padding-Oracle-Vulnerabilities]].

The modern answer is authenticated encryption with associated data, usually abbreviated AEAD. A single construction provides confidentiality and integrity, and optionally authenticates unencrypted context such as packet headers. AES-GCM and ChaCha20-Poly1305 are the dominant examples; see [[GCM]], [[AEAD]], and [[Authenticated-Encryption]].

AEAD introduces a strict requirement: a nonce, a value that must never repeat under the same key. GCM with a reused nonce can reveal the XOR of two plaintexts and allow recovery of the authentication key under some conditions. This is a catastrophic, practical failure. See [[Nonce-Reuse-Symmetric]].

> [!warning]+ Unauthenticated encryption is incomplete
>
> Encryption without integrity protection can often be manipulated by an attacker who never learns the plaintext. Modern designs should use AEAD by default. If a legacy protocol requires separate encryption and MAC, the composition order and key separation must be specified carefully; see [[Message-Authentication-Codes]] and [[Authenticated-Encryption]].

## Randomness as a security foundation

Modern cryptography depends on unpredictable values. Keys, nonces, initialisation vectors, salts, and private exponents must be generated from a cryptographically secure random source. If the generator is predictable, the strongest algorithm offers no protection.

A cryptographically secure pseudo-random number generator, abbreviated CSPRNG, is designed so that its output is indistinguishable from true randomness to a computational attacker. It is seeded with entropy collected from hardware events and operating-system sources, then stretched to produce as many bits as needed. See [[Randomness-and-Entropy]] and [[Secure-Random-Number-Generation]].

History provides stark examples of failure. In 1996, an early version of Netscape's SSL used a random seed derived largely from the time of day, allowing attackers to predict session keys. Debian's OpenSSL package in 2008 contained a defect that drastically reduced entropy for generated keys, producing duplicate keys across many systems. Both were implementation failures, not algorithm failures, and both illustrate why implementation assumptions are listed next to security claims. See [[Weak-Random-Number-Generation]].

In Python, security-sensitive randomness must use the `secrets` module rather than `random`. The following example generates a symmetric key and a nonce. It is production-appropriate for the generation step, although key storage and lifecycle are separate concerns.

```python
# Generate a symmetric key and a nonce using the OS CSPRNG.
# Objective: demonstrate correct source of randomness.
# Dependencies: Python 3.11+ standard library.

import secrets

key_256 = secrets.token_bytes(32)   # 256-bit key for AES-256
nonce_96 = secrets.token_bytes(12)  # 96-bit nonce for AES-GCM

print("key length in bytes:", len(key_256))
print("nonce length in bytes:", len(nonce_96))
print("key as hex:", key_256.hex())
```

The objective is to show the correct API and lengths. No installation is required. `secrets.token_bytes(n)` requests $n$ bytes from the operating system's cryptographically secure generator, and `hex()` renders them for display. The output varies on every run and has not been recorded here. Common errors include using `random.randbytes`, reusing a nonce across messages, and logging secret key material. Production limitations: the printed key must never be written to logs, and long-lived keys should come from a managed key store rather than being regenerated per process.

## The post-quantum generation

Modern cryptography is currently undergoing its most significant parameter and algorithm migration. As explained in [[History-and-Evolution-of-Cryptography]], Shor's algorithm threatens factoring and discrete logarithms, while Grover's algorithm mainly affects symmetric key lengths.

NIST's post-quantum programme produced final standards in August 2024. FIPS 203 defines ML-KEM, a module-lattice-based key-encapsulation mechanism derived from CRYSTALS-Kyber. FIPS 204 defines ML-DSA, a module-lattice-based digital signature derived from CRYSTALS-Dilithium. FIPS 205 defines SLH-DSA, a stateless hash-based signature derived from SPHINCS+. These are final standards and must not be described as drafts. See [[ML-KEM]], [[ML-DSA]], and [[SLH-DSA]].

Migration is complicated by message sizes. Lattice-based public keys and signatures are much larger than elliptic-curve equivalents, which affects TLS handshake size and packet fragmentation. Hybrid key exchange, combining a classical exchange with a post-quantum one, is used during the transition so that security holds if either component remains sound. See [[Hybrid-Post-Quantum-Key-Exchange]].

Symmetric algorithms fare better. AES-256 gives roughly 128 bits of security against Grover's algorithm, and SHA-384 or SHA-512 give adequate collision resistance. The main work is in public-key algorithms and in protocols that depend on them.

> [!important]+ Standard status check
>
> As of 2026-11-24, FIPS 203, 204 and 205 are final. ML-KEM, ML-DSA and SLH-DSA are their standardised names. Always verify the current status against the NIST post-quantum project page before writing time-sensitive guidance.

## What modern cryptography does not solve

A balanced view requires listing the limits.

It does not protect a compromised endpoint. If an attacker has full control of a device, they can read the key after decryption. Host hardening and secure configuration belong to the system-security domain, not to this series.

It does not guarantee correct key management. Keys must be generated, stored, rotated, revoked and destroyed properly; see the key-management labs in Module 7.

It does not make bad protocol logic good. A secure signature is useless if the verifier accepts a signature over the wrong data.

It does not eliminate the need for trust. Certificates rely on certificate authorities, and software relies on developers and distributors. Cryptography redistributes and formalises trust rather than removing it; see [[Public-Key-Infrastructure]].

It does not remain correct forever. Algorithms are deprecated as attacks improve. MD5 and SHA-1 are historical examples; see [[SHA-1]].

## Summary

Modern cryptography is defined by public algorithms, formal security games, standardised parameters, and a clear separation between primitives and protocols. Its three pillars are symmetric encryption, asymmetric cryptography, and hash-based primitives, combined in protocols such as TLS 1.3. Security is measured in bits of work against a stated adversary under a stated assumption. Current practice uses authenticated encryption, careful randomness, and a migration toward the final post-quantum standards FIPS 203, 204 and 205.

The next notes in this module define the building blocks more carefully: [[Plaintext-and-Ciphertext]], [[Encryption-and-Decryption]], [[Keys-and-Keyspaces]], [[Cryptographic-Algorithms]], [[Cryptographic-Primitives]], and [[Cryptographic-Schemes]]. Together they turn the high-level picture here into precise vocabulary.

## References

- [New Directions in Cryptography](https://doi.org/10.1109/TIT.1976.1055638) — W. Diffie and M. Hellman, IEEE Transactions on Information Theory 22(6), 1976. Accessed 2026-11-24.
- [A Method for Obtaining Digital Signatures and Public-Key Cryptosystems](https://doi.org/10.1145/359340.359342) — R. Rivest, A. Shamir and L. Adleman, Communications of the ACM 21(2), 1978. Accessed 2026-11-24.
- [FIPS 197: Advanced Encryption Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.197.pdf) — National Institute of Standards and Technology, 2001. Accessed 2026-11-24.
- [FIPS 203: Module-Lattice-Based Key-Encapsulation Mechanism Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.203.pdf) — National Institute of Standards and Technology, 2024. Accessed 2026-11-24.
- [FIPS 204: Module-Lattice-Based Digital Signature Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.204.pdf) — National Institute of Standards and Technology, 2024. Accessed 2026-11-24.
- [FIPS 205: Stateless Hash-Based Digital Signature Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.205.pdf) — National Institute of Standards and Technology, 2024. Accessed 2026-11-24.
- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — Internet Engineering Task Force, 2018. Accessed 2026-11-24.
- [RFC 4086: Randomness Requirements for Security](https://www.rfc-editor.org/rfc/rfc4086) — Internet Engineering Task Force, 2005. Accessed 2026-11-24.
- [Introduction to Modern Cryptography](https://web.cs.ucdavis.edu/~rogaway/classes/227/spring05/book/main.pdf) — Bellare and Rogaway, lecture-note draft, 2005. Accessed 2026-11-24.
