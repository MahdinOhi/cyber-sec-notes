---
title: Integrity
aliases:
  - Data Integrity
  - Integrity in Cryptography
tags:
  - cryptography
  - fundamentals
  - security-goals
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Integrity

> [!info]+ Key idea
>
> Integrity is the property that data has not been changed without authorisation, or that any such change is detected. Cryptography provides it with hash functions, message authentication codes, digital signatures and authenticated encryption, each with different guarantees about who can verify and who can create a valid value.

## What integrity means

Integrity is the security goal concerned with unauthorised modification. A system has data integrity if a change to data is either performed by an authorised party or detected by an honest verifier. The goal does not require the data to be secret: a public software update can have strong integrity protection while being readable by everyone.

It is useful to distinguish two related ideas. Data integrity in the strict sense means the content has not changed. Origin integrity means the data really came from the claimed source. A plain hash can detect accidental corruption, which is data integrity against random errors, but it cannot detect a deliberate attacker who recomputes the hash. A keyed mechanism is needed for that. See [[Hash-Properties]] and [[Message-Authentication-Codes]].

The distinction between accidental and deliberate change matters because the attacker model changes. A checksum such as a cyclic redundancy check detects random transmission errors but is trivially defeated by an attacker who updates the checksum to match modified data. Cryptographic integrity mechanisms are designed for an adversary who actively tries to forge a valid value; see [[Passive-and-Active-Attacks]].

Integrity is one of the goals listed in [[Security-Goals]]. It is complementary to [[Confidentiality]] and is a prerequisite for meaningful [[Authentication]]: if an attacker can change the data, verifying who sent it is of limited value.

> [!note]+ Detection versus prevention
>
> Cryptographic integrity usually detects modification after the fact rather than preventing it. The receiver verifies a tag or signature and rejects invalid data. Preventing unauthorised writes is an access-control problem; cryptography supplies the evidence that a write was unauthorised.

## The mechanisms and their guarantees

Three families of mechanisms provide cryptographic integrity, and they differ in who can produce and verify a valid value.

Unkeyed hash functions produce a fixed-length digest from a message. Anyone can recompute a digest, so a hash provides integrity only if the reference digest is stored or transmitted through a channel the attacker cannot modify. It is used for software download verification when the digest comes from a trusted site, and inside other constructions. See [[Cryptographic-Hash-Functions]] and [[Hash-Properties]].

Message authentication codes use a shared secret key. Only parties holding the key can compute a valid tag, and any holder can verify one. A MAC gives integrity and origin authentication against outsiders, but it cannot distinguish which key holder produced the tag. See [[HMAC]] and [[CMAC]].

Digital signatures use a private key to sign and a public key to verify. Anyone can verify, but only the private-key holder can sign. This adds non-repudiation, because the signer cannot claim that anyone else produced the signature. See [[Digital-Signatures]] and [[MAC-vs-Digital-Signature]].

Authenticated encryption combines confidentiality and integrity in one construction. The receiver rejects any ciphertext that fails verification, which prevents malleability. See [[Authenticated-Encryption]], [[AEAD]], and [[GCM]].

The following table compares the mechanisms.

| Mechanism | Secret needed to create | Needed to verify | Detects active attacker | Non-repudiation |
|---|---|---|---|---|
| Checksum | None | None | No | No |
| Hash digest | None | None | Only if reference is trusted | No |
| MAC | Shared key | Same shared key | Yes | No |
| Signature | Private key | Public key | Yes | Yes |
| AEAD tag | Shared key | Same shared key | Yes | No |

## Internal mechanism of a MAC

To understand how integrity is achieved, it helps to look inside a hash-based MAC. HMAC computes a tag from a message $m$ and a key $k$ using a cryptographic hash $H$ with block length $B$:

$$k_0 = \begin{cases} k \text{ padded with zeros to } B & \text{if } |k| \le B \\ H(k) \text{ padded to } B & \text{otherwise} \end{cases}$$

$$\text{HMAC}(k, m) = H\bigl((k_0 \oplus \text{opad}) \,\|\, H((k_0 \oplus \text{ipad}) \,\|\, m)\bigr)$$

Here $k$ is the secret key, $k_0$ is the key adjusted to one block, $\text{ipad}$ and $\text{opad}$ are fixed inner and outer padding constants, $\oplus$ is bitwise exclusive-or, and $\|$ denotes concatenation. The nested structure matters: it prevents the length-extension attack that breaks the naive construction $H(k \,\|\, m)$; see [[Hash-Length-Extension-Attacks]] and [[HMAC]].

A verifier recomputes the tag from the received message and compares it with the received tag. The comparison must be constant-time to avoid leaking the tag through timing; see [[Timing-Safe-Comparison]] and [[Timing-Attacks]]. If the comparison returns early on the first differing byte, an attacker can recover the tag byte by byte.

The security of a MAC is stated as unforgeability under chosen-message attack. An attacker who can obtain tags for messages of their choice must not be able to produce a valid tag for a new message. See [[Message-Authentication-Codes]].

## Internal mechanism of a signature

A digital signature uses a key pair. Signing typically hashes the message and applies a private-key operation; verification applies the corresponding public-key operation and compares the result with the hash. For RSA-PSS, the signature is

$$\sigma = \text{RSA}^{-1}_{sk}(\text{EMSAPSS}(H(m), r))$$

Here $H(m)$ is the message digest, $r$ is random salt, $\text{EMSAPSS}$ is the padding encoding that binds the digest and salt, and $\text{RSA}^{-1}_{sk}$ is the private-key operation; see [[RSA-PSS]] and [[RSA-Digital-Signatures]]. The randomness is essential: deterministic RSA signatures have been vulnerable to forgery through careful message selection.

For elliptic-curve signatures such as Ed25519, the private scalar and the message digest are combined to produce a pair of values that satisfy a verification equation involving the public key. A critical requirement is that the per-signature random value, or its deterministic substitute, must never repeat; otherwise the private key can be recovered. See [[EdDSA]], [[Ed25519]], and [[ECDSA]].

```mermaid
flowchart TD
    M["Message m"] --> H["Hash function H"]
    H --> D["Digest H of m"]
    D --> Sign["Sign with private key"]
    SK["Private key sk"] --> Sign
    Sign --> S["Signature sigma"]
    M --> Verify["Verifier receives m and sigma"]
    S --> Verify
    PK["Public key pk"] --> Verify
    Verify --> R{"Equation holds?"}
    R -->|"Yes"| OK["Accept, integrity and origin verified"]
    R -->|"No"| BAD["Reject, data changed or wrong key"]
```

The diagram shows why signatures provide integrity: a change to the message changes the digest, which breaks the verification equation. It also shows why the public key must be authentic; if an attacker substitutes their own public key, their signatures verify. That binding is provided by certificates; see [[Public-Key-Infrastructure]] and [[Certificate-Validation-Failures]].

## Malleability and why encryption alone fails

Malleability is the ability to transform a ciphertext into another ciphertext whose plaintext is predictably related to the original. In a malleable scheme, an attacker can change data without knowing it.

In CTR mode, flipping one ciphertext bit flips the corresponding plaintext bit, because the ciphertext is the plaintext XOR a keystream; see [[CTR]]. In CBC mode, changing a ciphertext block affects the next plaintext block in a predictable way; see [[CBC]]. Neither mode provides integrity.

The practical consequence is serious. If a protocol encrypts a bank transfer amount without authentication, an attacker who cannot read the message may still be able to alter it. Padding-oracle attacks go further: by submitting modified ciphertexts and observing whether decryption succeeds, an attacker can recover plaintext bit by bit; see [[Padding-Oracle-Attacks]] and [[Bleichenbacher-Attack]].

Authenticated encryption solves the problem by appending a tag computed over the ciphertext and associated data. The receiver verifies the tag before using the plaintext. See [[GCM]], [[CCM]], and [[AEAD]].

> [!warning]+ Verify before use
>
> A verifier must check the tag or signature before acting on the message. Decrypting and processing first, then checking, opens the system to oracle attacks. Error messages must be uniform so that the attacker cannot distinguish failure reasons; see [[Authentication-Failure-Handling]].

## Integrity in storage and protocols

Integrity appears in several places beyond message transfer.

File systems and databases use checksums and journaling for accidental corruption. These are not sufficient against a determined attacker who can modify both data and checksum.

Software distribution uses signatures so that a downloaded package can be checked against a developer key; see [[Digital-Signatures]] and [[Public-Key-Infrastructure]].

Blockchains and append-only logs use hash chaining: each record includes the hash of the previous record, so changing an old record breaks every later hash. This is a direct application of the hash properties described in Module 4.

Protocols bind the handshake transcript into the finished messages so that an attacker who changes any negotiation message is detected; see [[Finished-Messages]] and [[TLS-1.3]].

Backup systems need integrity checks that survive years of storage, including protection of the reference values so that an attacker cannot simply recompute them after modifying the backup.

## Failure modes

Common integrity failures include the following.

Using an unkeyed hash as a MAC lets an attacker recompute the digest after modification.

Using a broken hash such as MD5 or SHA-1 for signatures allows an attacker to create two documents with the same digest; see [[SHA-1]] and [[Collision-Attacks]].

Using a non-constant-time tag comparison leaks the tag; see [[Timing-Safe-Comparison]].

Accepting a signature over the wrong data, such as a hash without domain separation or a certificate with unchecked fields; see [[Certificate-Validation-Failures]] and [[Invalid-Signature-Verification]].

Ignoring verification failures and continuing to process data defeats the check entirely.

Replaying an old valid message is not detected by integrity alone, because the message was genuinely created by an authorised party. Freshness mechanisms are needed; see [[Replay-Protection]] and [[Nonces-and-Challenges]].

## Integrity in distributed systems

Integrity becomes harder when data moves between systems that do not fully trust one another. Several patterns are used repeatedly.

Hash chaining links records so that each one contains the digest of its predecessor. Changing an old record changes its digest, which no longer matches the value stored in the next record. An attacker who can modify both records can recompute the chain, so the mechanism needs an additional anchor such as a signed checkpoint or a public log; see [[Hash-Properties]] and [[Digital-Signatures]].

Merkle trees aggregate many values into one root digest. A verifier who trusts the root can check an individual value with a short proof containing sibling hashes. This is used in certificate transparency logs and distributed systems, and it is an application of the hash notes in Module 4.

Signed transcripts bind a whole conversation to a set of keys. Protocols hash all negotiation messages and sign or authenticate the hash, so an attacker who changes any early message is detected when the transcript is checked; see [[Finished-Messages]] and [[TLS-1.3]].

Sequence numbers and nonces add freshness, which integrity alone does not provide. A perfectly signed message from an old session is still valid, and without freshness an attacker can replay it; see [[Replay-Protection]].

> [!note]+ Integrity is only as strong as the reference value
>
> A digest is useful only if the verifier has a trustworthy copy of it. If an attacker can replace both the data and the reference digest, the check passes. This is why reference values are signed, stored in a different trust domain, or published in a transparency log.

## Integrity and error handling

The way a system reports integrity failures is part of its security. Detailed errors can help an attacker turn a verifier into an oracle.

A padding-oracle attack works because a server reveals whether decryption failed because of invalid padding or an invalid MAC. The distinction lets an attacker test guesses about plaintext one byte at a time; see [[Padding-Oracle-Attacks]] and [[Bleichenbacher-Attack]].

A timing difference between a valid and invalid tag check can leak the tag if the comparison stops at the first differing byte; see [[Timing-Safe-Comparison]].

A system that falls back to an insecure mode after an integrity failure gives the attacker a downgrade path; see [[Downgrade-Attacks-Crypto]].

The safe pattern is to verify first, return a single generic error, avoid revealing which check failed, and never continue processing unverified data. Logging detailed diagnostics internally is acceptable if logs are protected; exposing them to the requester is not. See [[Authentication-Failure-Handling]] and [[Insecure-Error-Handling]].

## Integrity for large data sets

Verifying an entire large file can be expensive, and this creates engineering trade-offs.

Streaming verification computes a hash or MAC as data arrives, so the verifier does not need to hold the whole file in memory. The final tag is compared once all bytes have been processed. This is standard for large downloads and backups.

Chunked verification divides data into blocks with a tag per block. It allows random access and early detection of corruption but increases storage and bookkeeping. It is used in some storage systems and content-addressed stores.

Range verification with Merkle trees allows a verifier to check a small piece of data using a short proof, provided a trusted root is available.

In all cases the tag or root must be protected by a key or a trusted channel. An unkeyed digest stored next to the file it describes protects against accidental corruption only. This distinction is easy to miss in backup systems, where a corrupted backup and a recomputed digest may both be replicated.

## Relationship to other goals

Integrity interacts with the other security goals in ways that are worth stating explicitly.

With confidentiality, integrity is a partner rather than a duplicate. Encryption hides content, but without integrity an attacker can alter ciphertext in ways that produce predictable changes in plaintext. Authenticated encryption exists because these two goals must normally be delivered together; see [[Authenticated-Encryption]].

With authentication, integrity supplies the evidence. A valid tag or signature proves both that the data is unchanged and that a particular key holder produced it. Without integrity, an authentication claim cannot be trusted, because the authenticated data may have been substituted; see [[Authentication]].

With non-repudiation, integrity is a prerequisite but not enough. A signature proves that the exact signed bytes were produced by the signer, which requires integrity of the signed representation; see [[Non-Repudiation]].

With freshness, integrity is insufficient. An unchanged old message is still intact and still authentic, but it may not belong to the current session. Nonces and sequence numbers address this; see [[Replay-Protection]].

This pattern appears throughout the series: goals combine, and a mechanism that delivers one goal often relies on another. Reading a security claim therefore means checking the whole cluster of properties, not just the headline word. [[Security-Goals]] provides the map.

## Summary

Integrity ensures that data has not been changed without authorisation, or that such change is detected. Hashes detect accidental change when the reference is trusted, MACs protect against outsiders with a shared key, signatures add public verifiability and non-repudiation, and AEAD combines integrity with confidentiality. Verification must happen before use and in constant time. Integrity alone does not prevent replay, and it depends on authentic keys and trusted reference values.

The next note, [[Authentication]], explains how cryptographic evidence is used to verify identity and origin.

## References

- [FIPS 180-4: Secure Hash Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.180-4.pdf) — National Institute of Standards and Technology, 2015. Accessed 2026-11-24.
- [RFC 2104: HMAC: Keyed-Hashing for Message Authentication](https://www.rfc-editor.org/rfc/rfc2104) — Internet Engineering Task Force, 1997. Accessed 2026-11-24.
- [RFC 8017: PKCS #1: RSA Cryptography Specifications Version 2.2](https://www.rfc-editor.org/rfc/rfc8017) — Internet Engineering Task Force, 2016. Accessed 2026-11-24.
- [RFC 5116: An Interface and Algorithms for Authenticated Encryption](https://www.rfc-editor.org/rfc/rfc5116) — Internet Engineering Task Force, 2008. Accessed 2026-11-24.
- [NIST SP 800-38D: Galois/Counter Mode](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-38d.pdf) — National Institute of Standards and Technology, 2007. Accessed 2026-11-24.
- [Handbook of Applied Cryptography, Chapter 9](https://cacr.uwaterloo.ca/hac/about/chap9.pdf) — Menezes, van Oorschot and Vanstone, CRC Press, 1996. Accessed 2026-11-24.
