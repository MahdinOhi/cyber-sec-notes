---
title: Digital Signature Fundamentals
aliases:
  - Digital Signature Scheme Fundamentals
  - Signature Scheme Basics
tags:
  - cryptography
  - asymmetric-cryptography
  - digital-signatures
  - security-properties
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Digital Signature Fundamentals

> [!info]+ Key idea
>
> A digital signature is a public-key primitive that lets anyone verify who signed a message and whether the message changed, using a private key to sign and a public key to verify. It provides authentication, integrity, and evidence for non-repudiation, but it does not provide confidentiality.

## Introduction

A digital signature is the asymmetric counterpart of a [[Message-Authentication-Codes|message authentication code]]. Where a MAC uses one shared secret for both creation and verification, a signature uses a private key for creation and a corresponding public key for verification. This asymmetry is what makes signatures suitable for public verification and for non-repudiation: the holder of the public key can check a signature without being able to create one.

The concept was formalized in the late 1970s alongside public-key cryptography. Practical systems followed in three waves: RSA-based signatures, discrete-logarithm signatures such as [[ElGamal-Signatures]], [[DSA]], [[ECDSA]], and [[EdDSA]], and most recently post-quantum signatures such as [[ML-DSA]] and [[SLH-DSA]]. Understanding the common framework makes all of these easier to compare, because they share the same interface and security goals even though their mathematics differs completely.

This note establishes the vocabulary used throughout the signature notes in this module. It connects to [[Non-Repudiation]], [[Authentication]], [[Integrity]], and [[Public-and-Private-Keys]] from the foundations of Module 3.

## The signature scheme interface

A digital signature scheme is a triple of algorithms.

1. A key generation algorithm $\mathsf{KeyGen}$, run by the signer, which uses randomness to output a key pair $(sk, pk)$, where $sk$ is the private signing key and $pk$ is the public verification key.
2. A signing algorithm $\mathsf{Sign}$, which takes the private key $sk$ and a message $m$ and outputs a signature $\sigma$:

\[
\sigma \leftarrow \mathsf{Sign}(sk, m).
\]

3. A verification algorithm $\mathsf{Verify}$, which takes the public key $pk$, the message $m$, and the signature $\sigma$, and outputs either accept or reject:

\[
\mathsf{Verify}(pk, m, \sigma) \in \{\text{accept}, \text{reject}\}.
\]

Correctness requires that an honestly generated signature always verifies:

\[
\mathsf{Verify}(pk, m, \mathsf{Sign}(sk, m)) = \text{accept}
\]

for every key pair produced by $\mathsf{KeyGen}$ and every message $m$.

### Plain signatures and hash-then-sign

Signing a message directly is inefficient for large messages and awkward because most signature schemes only handle inputs of a fixed length. Real systems therefore hash the message first, as described in [[Cryptographic-Hash-Functions]]. The signature is computed on the digest:

\[
\sigma \leftarrow \mathsf{Sign}\big(sk, H(m)\big).
\]

Verification recomputes $H(m)$ from the received message and checks $\sigma$ against it. This gives three properties at once. It handles messages of any length, it produces a short fixed-size signature, and it inherits the collision resistance of the hash: if an attacker finds two messages with the same hash, a signature on one is valid for the other.

Some schemes, notably [[ML-DSA]] and [[SLH-DSA]], internally hash the message together with additional public data such as the signer's public key. This prevents an attacker from reusing a signature across different keys or contexts, a property called domain separation.

## Security goals

### What a signature proves

A valid signature gives a verifier three assurances.

- Authentication: the signature was produced by the holder of the private key associated with $pk$, assuming the key has not been compromised.
- Integrity: the message has not been altered since signing, because changing the message changes its hash and breaks verification.
- Non-repudiation: the signer cannot easily deny having signed, because only they could have produced a valid signature. This is a legal and procedural claim, not a purely mathematical one, and it depends on secure key storage, correct key binding to an identity, and a trustworthy timestamp. See [[Public-Key-Infrastructure]] and [[Certificate-Authorities]].

### What a signature does not provide

- Confidentiality: signatures do not hide the message. The message is usually transmitted in plaintext alongside the signature. Encrypt separately if secrecy is needed, for example by combining a public-key scheme with symmetric encryption as described in [[Public-Key-Encryption]] and the KEM patterns in [[Key-Encapsulation]].
- Freshness: a valid signature may be very old. Protocols add nonces or timestamps to prevent replay, as covered in [[Replay-Protection]].
- Authorization: a signature proves who signed, not that the signer was permitted to do so. Authorization is a separate policy decision in identity and access management contexts.
- Perfect non-repudiation if the private key was stolen or shared. Key management failures defeat the mathematical guarantee.

### Formal security notions

The standard goal is existential unforgeability under chosen message attack, abbreviated EUF-CMA. An attacker is given the public key and may ask for signatures on any messages they choose. The attacker succeeds if they can produce a valid signature on a message that was never submitted to the signing oracle. Existential means the attacker wins by forging any new message, not necessarily a chosen one.

A stronger notion is strong unforgeability, SUF-CMA, where the attacker also wins by producing a different valid signature on a message that was already signed. This rules out signature malleability, discussed below.

Security proofs are usually stated in the random oracle model, where the hash function is idealized as a truly random function. Proofs in the standard model avoid this idealization but are harder to obtain. A proof in the random oracle model is evidence of good design, not a guarantee that a concrete hash behaves ideally.

### Attack goals against signatures

| Attack goal | Meaning | Difficulty |
|---|---|---|
| Total break | Recover the private signing key | Strongest attack |
| Universal forgery | Forge a signature on any chosen message | Very strong |
| Selective forgery | Forge a signature on a specific chosen message | Strong |
| Existential forgery | Forge a signature on some new message | Weakest that still breaks the scheme |

Any signature scheme that permits existential forgery is considered broken, because in practice even one forged message can cause harm.

## Signature workflow

```mermaid
flowchart TD
    A["Signer runs KeyGen to obtain private sk and public pk"] --> B["Publish pk through an authenticated channel"]
    A --> C["Hash the message to H(m)"]
    C --> D["Sign the digest with sk to produce sigma"]
    D --> E["Send message m and signature sigma"]
    E --> F["Verifier obtains pk from a trusted source"]
    F --> G["Recompute H(m) from received message"]
    G --> H["Run Verify with pk H(m) and sigma"]
    H --> I{"Is the signature valid"}
    I -->|"yes"| J["Accept message as authentic and intact"]
    I -->|"no"| K["Reject message"]
```

The diagram separates two distinct trust requirements. The verifier must obtain the public key authentically, otherwise an attacker can substitute their own key. This is the job of [[Public-Key-Infrastructure]] and [[Public-Key-Certificates]]. The verifier must also use the same message that was hashed, which is why signatures are normally bound to an entire document, including its metadata and encoding.

## Deterministic, randomized, and stateful signing

Signature schemes differ in how they use randomness during signing.

- Randomized signing uses fresh randomness for every signature. [[ElGamal-Signatures]], [[DSA]], and [[ECDSA]] require a fresh random nonce $k$. If $k$ is reused or predicted, the private key is exposed, as shown in [[DSA]].
- Deterministic signing produces the same signature every time for the same key and message. RFC 6979 gives a deterministic nonce procedure for DSA and ECDSA, and [[EdDSA]] is deterministic by design. Determinism removes the risk of a bad random source but can make fault attacks easier, because the attacker knows the internal values should repeat.
- Rejection sampling is used by lattice signatures such as [[ML-DSA]]. The signer draws a random value, computes a candidate signature, and rejects it if it would leak information about the secret. The process repeats until a safe candidate is found. This is a controlled use of randomness that supports a security proof.
- Stateful signing keeps a counter that must never be reused. Older hash-based signatures such as XMSS and LMS are stateful. [[SLH-DSA]] is stateless because it derives per-signature seeds pseudorandomly from the secret key and the message.

## Signature malleability

A scheme is malleable if an attacker can turn a valid signature $\sigma$ on message $m$ into a different valid signature $\sigma'$ on the same or a related message without knowing the private key. Malleability undermines strong unforgeability and can break protocols that count signatures or assume uniqueness.

Historical examples include raw RSA signatures, where multiplying the signature by a suitable value changes the signed digest in a predictable way. RSA-PSS fixes this with randomization and a encoded digest. Some ECDSA implementations accept both a low and a high representation of the same $s$ value, so Bitcoin adopted a canonical low-$s$ rule. Bare ElGamal encryption is also malleable, as shown in [[ElGamal-Encryption]].

Defenses include canonical encoding rules, strict verification that rejects non-canonical values, and schemes designed for strong unforgeability. Verification should never accept a signature that is not in the exact expected format.

## Signatures compared with MACs

| Property | Digital signature | Message authentication code |
|---|---|---|
| Keys | Private key signs, public key verifies | One shared secret for both |
| Verification by third parties | Yes | No, verifiers share the secret |
| Non-repudiation | Possible, with proper key binding | Not possible in the same sense |
| Speed | Slow, based on public-key mathematics | Fast, based on hashes or block ciphers |
| Signature or tag size | Tens to thousands of bytes | Typically 16 to 64 bytes |
| Typical use | Certificates, software signing, documents, protocols | Network authentication, TLS records, API requests |
| Notes in this vault | [[Digital-Signature-Fundamentals]], [[RSA-PSS]], [[ECDSA]] | [[HMAC]], [[Poly1305]], [[MAC-vs-Digital-Signature]] |

The practical rule is to use a MAC when all parties are trusted with the same secret and a signature when verification must be public or non-repudiation matters. [[TLS]] uses both: signatures authenticate the handshake and MACs or AEAD tags protect the record stream.

## Common implementation mistakes

- Hashing incorrectly: signing a hash computed with a different encoding, line ending, or canonicalization than the verifier uses. XML and JSON signing are notorious for this.
- Skipping range checks: accepting signature components that are zero, negative, or larger than the group order. DSA and ECDSA require $0 < r, s < q$ or $< n$.
- Nonce reuse: reusing or predicting $k$ in DSA and ECDSA leads to full key recovery.
- Non-canonical encodings: accepting multiple byte encodings of the same group element, which can enable signature malleability.
- Missing context binding: signing a bare hash without including the scheme identifier, protocol version, or signer identity, which allows cross-protocol replay.
- Use of deprecated primitives: MD5 and SHA-1 are broken for collision resistance and must not be used in new signature systems. See [[Collision-Attacks]] and the deprecation discussion in [[SHA-1]].
- Confusing encryption with signing: a signature does not hide the message, and encrypting with a private key is not a secure signature scheme in general.

## Standards and algorithm choices

NIST's Digital Signature Standard is FIPS 186-5, published in February 2023. It approves RSA with PSS or PKCS#1 v1.5 for legacy use, ECDSA, and EdDSA, and it no longer approves DSA for new signature generation. The post-quantum signature standards are FIPS 204 for [[ML-DSA]] and FIPS 205 for [[SLH-DSA]], both finalized in August 2024. IETF specifications such as RFC 8017 for RSA, RFC 8032 for Ed25519 and Ed448, and RFC 8446 for TLS 1.3 define how signatures are encoded and used in protocols.

When choosing a signature scheme today, the main criteria are standards approval, post-quantum requirements, signature size, verification speed, and implementation maturity. For long-lived trust anchors, a hybrid or post-quantum migration plan is advisable because Shor's algorithm would break RSA, DSA, ECDSA, and EdDSA on a sufficiently large quantum computer. See [[Post-Quantum-Cryptography]] and [[Quantum-Computing-and-Cryptography]].

## Relationship to other notes

The concrete signature schemes build directly on this framework: [[RSA-PSS]] and [[RSA-Digital-Signatures]], [[ElGamal-Signatures]], [[DSA]], [[ECDSA]], [[EdDSA]], [[ML-DSA]], and [[SLH-DSA]]. The supporting primitives are [[Cryptographic-Hash-Functions]], [[Secure-Random-Number-Generation]], and [[Key-Pairs]]. Protocol usage is covered in [[TLS-Handshake]] and [[Certificate-Verification]], while software signing is discussed in the code-signing material planned for other modules.

## Key lifecycle and trust in verification

A mathematically valid signature is only as trustworthy as the public key used to verify it. If an attacker can substitute their own key, they can sign arbitrary messages and the verifier will accept them. This is why public keys are distributed inside certificates signed by a [[Certificate-Authorities|certificate authority]], and why [[Certificate-Verification|certificate verification]] must check the chain, validity dates, revocation status, and intended usage before trusting a key.

The private key needs a full lifecycle: generation with sufficient entropy, secure storage, backup, rotation, revocation, and destruction. Hardware modules and secure enclaves are commonly used for high-value signing keys; see [[Key-Formats]] and [[PEM-and-DER]] for how keys are represented and [[Public-Key-Infrastructure]] for how identity is bound. A signature from a leaked key provides no assurance, and non-repudiation is weakened if the key holder can plausibly claim the key was compromised.

Verifiers should treat signature verification as a decision point with clear failure behavior. A failed verification should be logged, should not be silently ignored, and should not fall back to an insecure check. Protocol-level guidance on this appears in [[Invalid-Signature-Verification]] where planned in the attacks module.

## What bytes are actually signed

Signatures are computed over bytes, not over abstract documents. Two systems may display the same text while hashing different byte sequences because of line endings, character encodings, whitespace, or serialization order. This is a frequent source of interoperability failures and security bugs in XML and JSON signing. PDF signatures, for example, exclude the signature placeholder bytes from the digest using a byte-range technique; changing the wrong bytes breaks verification.

The practical rule is to define a canonical representation before signing and use the identical representation when verifying. Cryptographic hashes are deterministic over bytes, so an encoding mismatch produces a completely different digest. For structured data, canonicalization rules specify how to order object members, encode strings, and represent numbers. See [[Cryptographic-Hash-Functions]] and [[Deterministic-Hashing]] for the underlying behavior.

## Signature formats and encapsulation

Signature values are encoded into byte strings using standard formats. Raw signatures consist of the scheme's integers or group elements packed into fixed-width fields. General-purpose containers such as PKCS#7 and CMS wrap the signature together with certificates and algorithm identifiers, which lets a verifier find the right key and parameters. These formats are described in [[PKCS-Standards]] and [[PEM-and-DER]].

Encodings must be canonical. A verifier should reject signatures with unexpected lengths, leading zeros, or values outside the allowed range. Accepting non-canonical encodings enables signature malleability and can allow the same logical signature to bypass deduplication systems. The same principle applies to public keys: one key should have one accepted encoding.

## References

- [Digital Signature Standard](https://doi.org/10.6028/NIST.FIPS.186-5) — NIST, FIPS 186-5, 3 February 2023. Accessed 2026-11-24.
- [Module-Lattice-Based Digital Signature Standard](https://doi.org/10.6028/NIST.FIPS.204) — NIST, FIPS 204, 13 August 2024. Accessed 2026-11-24.
- [Stateless Hash-Based Digital Signature Standard](https://doi.org/10.6028/NIST.FIPS.205) — NIST, FIPS 205, 13 August 2024. Accessed 2026-11-24.
- [PKCS #1: RSA Cryptography Specifications Version 2.2](https://www.rfc-editor.org/info/rfc8017) — IETF, RFC 8017, 2016. Accessed 2026-11-24.
- [Edwards-curve Digital Signature Algorithm](https://www.rfc-editor.org/info/rfc8032) — IETF, RFC 8032, 2017. Accessed 2026-11-24.
- [Deterministic Usage of DSA and ECDSA](https://www.rfc-editor.org/info/rfc6979) — IETF, RFC 6979, 2013. Accessed 2026-11-24.
- [Introduction to Modern Cryptography](https://www.crcpress.com/Introduction-to-Modern-Cryptography/Katz-Lindell/p/book/9781135358592) — Jonathan Katz and Yehuda Lindell, CRC Press, third edition, 2021. Accessed 2026-11-24.
- [Handbook of Applied Cryptography](https://cacr.uwaterloo.ca/hac/) — Alfred Menezes, Paul van Oorschot, and Scott Vanstone, CRC Press, 1996, chapter 11. Accessed 2026-11-24.
