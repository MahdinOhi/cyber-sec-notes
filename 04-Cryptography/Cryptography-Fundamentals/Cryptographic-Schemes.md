---
title: Cryptographic Schemes
aliases:
  - Cryptosystems
  - Cryptographic Constructions
tags:
  - cryptography
  - fundamentals
  - schemes
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Cryptographic Schemes

> [!info]+ Key idea
>
> A cryptographic scheme is a complete construction that combines primitives into a system with a stated security goal and a proof or strong argument that breaking the system requires breaking an underlying assumption. Schemes, not raw primitives, are what applications actually deploy.

## From primitives to schemes

A primitive such as a block cipher performs a narrow task. An application needs more. It needs to encrypt messages of arbitrary length, detect tampering, manage multiple keys, and resist attackers who can choose inputs. A scheme is the layer that provides these capabilities.

Formally, a scheme is a collection of algorithms with defined roles and a security claim. For an authenticated encryption scheme, the collection is usually written as $(\mathsf{KeyGen}, \mathsf{Encrypt}, \mathsf{Decrypt})$:

$$k \leftarrow \mathsf{KeyGen}(\lambda)$$

$$(c, t) \leftarrow \mathsf{Encrypt}(k, m, ad)$$

$$m \text{ or } \bot \leftarrow \mathsf{Decrypt}(k, c, t, ad)$$

Here $\lambda$ is the security parameter, $k$ the generated key, $m$ the message, $ad$ associated data that is authenticated but not encrypted, $c$ the ciphertext, $t$ an authentication tag, and $\bot$ a special symbol meaning that verification failed. The associated data is bound to the ciphertext so that an attacker cannot swap a valid ciphertext into a different context; see [[AEAD]] and [[GCM]].

A signature scheme instead has $(\mathsf{KeyGen}, \mathsf{Sign}, \mathsf{Verify})$:

$$(pk, sk) \leftarrow \mathsf{KeyGen}(\lambda)$$

$$\sigma \leftarrow \mathsf{Sign}(sk, m)$$

$$\{0,1\} \ni b \leftarrow \mathsf{Verify}(pk, m, \sigma)$$

Here $pk$ and $sk$ are the public and private keys, $\sigma$ is the signature, and the verifier outputs one for accept and zero for reject; see [[Digital-Signatures]].

The difference from [[Cryptographic-Algorithms]] is one of scope. An algorithm is a single procedure; a scheme is a package of procedures with rules for how they interact. The distinction from [[Cryptographic-Primitives]] is that a scheme has a composed structure and a higher-level goal.

## The role of composition and proofs

The main intellectual tool of modern cryptography is the security reduction. A reduction shows that if an attacker could break the scheme, then an attacker could also break an underlying primitive or solve an assumed hard problem. Since the underlying problem is assumed hard, the scheme is secure.

For example, a proof for a MAC construction might show that any attacker who forges a tag with advantage $\epsilon$ can be turned into an attacker who finds a collision in the hash function with related advantage. For AEAD, proofs often rely on the block cipher being a secure pseudo-random permutation. See [[Block-Ciphers]] and [[Hash-Properties]].

A reduction has the following shape:

$$\text{Adv}_{\text{scheme}}(\mathcal{A}) \leq \text{Adv}_{\text{primitive}}(\mathcal{B}) + \text{small loss}$$

Here $\mathcal{A}$ is an attacker against the scheme, $\mathcal{B}$ is a constructed attacker against the primitive, and the small loss accounts for things like collision probabilities that are independent of the primitive's strength. The equation says the scheme cannot be much easier to break than the primitive.

This is why primitives and schemes are studied together but never confused. A proof transfers security only under the exact conditions stated in the theorem. If an implementation violates those conditions, such as by reusing a nonce, the proof no longer applies and the scheme can fail catastrophically; see [[Nonce-Reuse-Symmetric]].

> [!warning]+ A proof is not a guarantee of implementation safety
>
> Security proofs operate on the abstract scheme. They typically say nothing about timing leaks, fault attacks, poor randomness, incorrect error handling, or protocol misuse. Those require separate engineering controls; see [[Side-Channel-Attacks]] and [[Insecure-Error-Handling]].

## Families of schemes

Encryption schemes provide confidentiality and, in modern authenticated forms, integrity.

Symmetric authenticated encryption schemes include AES-GCM, ChaCha20-Poly1305, and AES-CCM; see [[GCM]], [[ChaCha20]], and [[CCM]]. They are fast and are the default for bulk data.

Public-key encryption schemes include RSA-OAEP and schemes built from key-encapsulation mechanisms; see [[RSA-OAEP]] and [[Key-Encapsulation]]. They are used mainly to protect small values such as symmetric keys.

Hybrid schemes combine a KEM with a data-encryption scheme. This is the pattern used in modern protocols; see [[Hybrid-Post-Quantum-Key-Exchange]].

Signature schemes provide authenticity and non-repudiation. Examples include RSA-PSS, ECDSA, EdDSA and the post-quantum ML-DSA and SLH-DSA; see [[RSA-PSS]], [[ECDSA]], [[EdDSA]], [[ML-DSA]], and [[SLH-DSA]].

Message authentication schemes provide integrity without non-repudiation, because a MAC key is shared. HMAC and Poly1305 are examples; see [[HMAC]] and [[Poly1305]].

Key-derivation schemes turn a secret and context into one or more subkeys; see [[Key-Derivation-Functions]] and [[HKDF]].

Commitment schemes let a party commit to a value and reveal it later without changing it. They are an advanced topic that is not covered by a dedicated note in this learning plan, so they are only mentioned here for completeness.

The following diagram shows how scheme families relate to the goals they serve.

```mermaid
flowchart TD
    S["Cryptographic schemes"] --> E["Encryption schemes"]
    S --> G["Signature schemes"]
    S --> M["MAC schemes"]
    S --> K["Key derivation and establishment"]
    E --> E1["Symmetric AEAD, for example AES-GCM"]
    E --> E2["Public-key and hybrid, for example RSA-OAEP"]
    G --> G1["RSA-PSS, EdDSA, ML-DSA"]
    M --> M1["HMAC, Poly1305"]
    K --> K1["HKDF and KEMs"]
    E1 --> A["Deployed protocols"]
    E2 --> A
    G1 --> A
    M1 --> A
    K1 --> A
```

The diagram emphasises that a protocol selects and combines schemes. TLS 1.3, for instance, uses a key-establishment scheme, a signature scheme, a key-derivation scheme, and an AEAD scheme; see [[TLS-1.3]].

## Security goals of a scheme

A scheme's claim is always relative to a goal and an attacker model.

For encryption, the baseline goals are indistinguishability under chosen-plaintext attack and, preferably, under chosen-ciphertext attack; see [[Chosen-Plaintext-Attacks]] and [[Chosen-Ciphertext-Attacks]]. The stronger CCA notion protects against an attacker who can submit ciphertexts for decryption, which reflects many real protocols.

For signatures, the goal is existential unforgeability under chosen-message attack: the attacker may obtain signatures on messages of their choice but cannot produce a valid signature on any new message.

For MACs, the analogous goal is unforgeability under chosen-message attack. Since the key is shared, anyone who can verify can also forge, which is why MACs do not provide non-repudiation; see [[Non-Repudiation]].

For hash functions, the three standard goals are preimage resistance, second-preimage resistance and collision resistance; see [[Hash-Properties]].

For randomness generators, the goal is that output is indistinguishable from uniform randomness even after seeing previous outputs; see [[Secure-Random-Number-Generation]].

These goals are often confused. A scheme that achieves IND-CPA does not necessarily achieve integrity. A signature does not provide confidentiality. A MAC does not provide non-repudiation. Each must be selected deliberately; see [[Security-Goals]].

## A worked example: authenticated encryption

Consider the task of protecting records in a network protocol. A naive approach encrypts with CBC and appends an unkeyed checksum. This fails because an attacker can modify ciphertext and recompute the checksum. A better approach uses AES-GCM, which provides both confidentiality and integrity in one scheme.

The security claim for GCM is roughly that an attacker who does not know the key cannot distinguish ciphertexts from random and cannot produce a valid tag for a new message, provided nonces are unique. The tag length affects forgery probability: with a 128-bit tag, the chance of a random forgery is about $2^{-128}$; with a 32-bit truncated tag, it is about $2^{-32}$, which is unacceptable. See [[GCM]] and [[Cryptographic-Security-Levels]].

The following minimal code shows the scheme interface in use. It uses a library so that the implementation details are handled correctly.

```python
# Scheme-level usage: AES-GCM as an authenticated encryption scheme.
# Objective: show the three algorithms KeyGen, Encrypt and Decrypt.
# Dependencies: Python 3.11+, cryptography

import os
from cryptography.hazmat.primitives.ciphers.aead import AESGCM


def keygen() -> bytes:
    return AESGCM.generate_key(bit_length=256)


def encrypt(key: bytes, message: bytes, associated: bytes) -> tuple[bytes, bytes]:
    nonce = os.urandom(12)
    sealed = AESGCM(key).encrypt(nonce, message, associated)
    return nonce, sealed  # sealed includes the 16-byte tag


def decrypt(key: bytes, nonce: bytes, sealed: bytes,
            associated: bytes) -> bytes | None:
    try:
        return AESGCM(key).decrypt(nonce, sealed, associated)
    except Exception:
        return None  # generic failure; do not reveal why verification failed


if __name__ == "__main__":
    key = keygen()
    n, s = encrypt(key, b"lab record", b"seq=1")
    print("decrypted:", decrypt(key, n, s, b"seq=1"))
    print("wrong context:", decrypt(key, n, s, b"seq=2"))
```

Installation is `pip install cryptography` inside a lab environment. `keygen` produces a 256-bit key; `encrypt` returns a nonce and a sealed value containing ciphertext plus tag; `decrypt` returns `None` on any failure. Expected output: the first decryption succeeds, and the second returns `None` because the associated data changed and the tag no longer verifies. This is a described expectation; the code was not executed here. Common errors include catching an overly broad exception in production and reusing a nonce. Production limitations: the key is ephemeral, and a real system needs key storage, replay protection, and explicit limits on ciphertext size.

## Schemes, parameters and security levels

A scheme is not fully specified until its parameters are chosen. Parameters include key length, block size, tag length, curve or modulus choice, iteration counts for password schemes, and nonce length.

Security level is the estimated work for the best known attack, expressed in bits. A 128-bit security level means roughly $2^{128}$ operations. Different parameter sets give different levels; see [[Cryptographic-Security-Levels]] and [[Computational-Complexity-in-Cryptography]].

Standards define parameter sets so that implementers do not choose ad hoc values. For post-quantum schemes, FIPS 203, 204 and 205 each define several parameter sets with different size and security trade-offs; see [[ML-KEM]], [[ML-DSA]], and [[SLH-DSA]].

> [!important]+ Parameter discipline
>
> Never invent parameters for a scheme. A reduction may be valid while a particular parameter choice is too small. Always use sets published in the relevant standard, and record the standard version.

## Deprecated and obsolete schemes

Schemes age. A scheme may be deprecated because its underlying primitive was broken, because its security proof was flawed, or because parameters became too small.

DES-based encryption is obsolete because of its 56-bit key.

RSA with PKCS version 1.5 encryption is deprecated because of chosen-ciphertext attacks; RSA-OAEP is the replacement; see [[Bleichenbacher-Attack]].

Unauthenticated CBC and CTR mode encryption are no longer recommended as complete solutions; use AEAD; see [[Authenticated-Encryption]].

Schemes based on SHA-1 for signatures are deprecated because collisions were demonstrated; see [[SHA-1]].

The ongoing transition is from RSA and elliptic-curve schemes toward post-quantum schemes. Because migration takes years, hybrid schemes are used in the interim. See [[Cryptographic-Standards-and-Recommendations]].

## Recurring design patterns

Scheme designers reuse a small number of patterns. Recognising them makes a new specification much easier to understand.

Encrypt-then-MAC computes a MAC over the ciphertext and then appends the tag. The receiver verifies the tag before decrypting. This composition is generally preferred because it removes any need for the decryption algorithm to be safe against chosen ciphertexts, and because it avoids exposing a padding oracle. See [[Message-Authentication-Codes]] and [[Padding-Oracle-Attacks]].

MAC-then-encrypt computes a tag over the plaintext and encrypts both. This pattern is used in some legacy protocols and has caused real vulnerabilities when the MAC check is performed after decryption; see [[Lucky-Thirteen]].

Encrypt-and-MAC computes both independently from the plaintext. It can be secure but requires careful key separation, because structure in one output may leak through the other.

Authenticated encryption avoid the composition problem entirely by defining a single primitive with a joint security claim; see [[Authenticated-Encryption]] and [[AEAD]].

Key encapsulation separates the problem of transporting a symmetric key from the problem of encrypting data. The sender encapsulates a random key to the receiver's public key, and both parties feed that key into a derivation function; see [[Key-Encapsulation]] and [[Hybrid-Post-Quantum-Key-Exchange]].

Challenge-response proves knowledge of a secret without revealing it. One party sends a random challenge, and the other computes a response using a keyed function. Reusing challenges enables replay, so they must be fresh; see [[Nonces-and-Challenges]] and [[Replay-Protection]].

Commit-and-reveal lets a party fix a value without disclosing it, then reveal it later. It underlies many advanced protocols, including some zero-knowledge constructions; see [[Introduction-to-Cryptographic-Protocols]].

Each pattern has conditions under which its security proof holds. Applying a pattern outside those conditions is a common source of vulnerabilities. For example, MAC-then-encrypt is not inherently broken, but combining it with a CBC padding check that leaks errors is. The scheme and its implementation must be evaluated together.

> [!note]+ Associated data is part of the scheme
>
> AEAD schemes authenticate associated data such as headers and sequence numbers. Omitting this binding allows an attacker to take a valid ciphertext from one context and replay it in another. Treat associated data as a required input, not an optional convenience; see [[AEAD]].

## Schemes and formal security levels

A scheme's security level is derived from two things: the strength of its underlying primitive and the tightness of its reduction. A reduction is tight when breaking the scheme is essentially as hard as breaking the primitive. A lossy reduction means the scheme may be easier to break than the primitive by a significant factor, which must be compensated for with larger parameters.

For example, a birthday-type bound can reduce an $n$-bit primitive to roughly $n/2$ bits of scheme security. This is why collision-resistant hashes need double the output length of the desired collision-security level; see [[Birthday-Bound]] and [[Hash-Length-and-Security]].

Security levels also interact with the number of uses. A tag with a $t$-bit length has forgery probability around $q / 2^t$ after $q$ attempts in a simple model. If a system processes a billion records, a 32-bit tag becomes unacceptable even though a single forgery attempt looks unlikely. This calculation is a standard part of parameter selection; see [[Cryptographic-Security-Levels]].

Finally, a security level is only as good as the assumption behind it. A scheme whose proof relies on a primitive behaving like a random oracle may lose that guarantee when instantiated with a real hash function. Such results are useful but must be reported with the caveat; see [[Computational-Security]] and [[Information-Theoretic-Security]].

A final practical point concerns testing. Because a scheme has several algorithms, correct implementation of each one is not enough; the ways they interact must also be tested. Known-answer vectors check individual algorithms, while negative tests check that modified ciphertexts, wrong keys and wrong context labels are rejected. Interoperability tests between independent implementations catch encoding mistakes that single-library tests miss. The testing labs in Module 7 apply these ideas to real libraries.

## Summary

A scheme is a complete construction of algorithms with a stated goal and a security argument, usually a reduction to an underlying primitive or hard problem. Schemes sit above primitives and below protocols, and they come in families for encryption, signatures, MACs, key derivation and establishment. Security depends on parameters, correct composition, and adherence to usage rules such as nonce uniqueness. Proofs cover the abstract scheme, not implementation or protocol mistakes.

The remaining notes in this module turn to the goals themselves, beginning with [[Security-Goals]], [[Confidentiality]], [[Integrity]], [[Authentication]], and [[Non-Repudiation]].

## References

- [Handbook of Applied Cryptography](https://cacr.uwaterloo.ca/hac/) — Menezes, van Oorschot and Vanstone, CRC Press, 1996. Accessed 2026-11-24.
- [RFC 5116: An Interface and Algorithms for Authenticated Encryption](https://www.rfc-editor.org/rfc/rfc5116) — Internet Engineering Task Force, 2008. Accessed 2026-11-24.
- [NIST SP 800-38D: Galois/Counter Mode](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-38d.pdf) — National Institute of Standards and Technology, 2007. Accessed 2026-11-24.
- [RFC 8017: PKCS #1: RSA Cryptography Specifications Version 2.2](https://www.rfc-editor.org/rfc/rfc8017) — Internet Engineering Task Force, 2016. Accessed 2026-11-24.
- [Introduction to Modern Cryptography](https://web.cs.ucdavis.edu/~rogaway/classes/227/spring05/book/main.pdf) — Bellare and Rogaway, lecture-note draft, 2005. Accessed 2026-11-24.
- [FIPS 204: Module-Lattice-Based Digital Signature Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.204.pdf) — National Institute of Standards and Technology, 2024. Accessed 2026-11-24.
