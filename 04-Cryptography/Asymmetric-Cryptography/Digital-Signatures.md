---
title: Digital Signatures
aliases:
  - Digital Signature Scheme
tags:
  - cryptography
  - asymmetric
  - signatures
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Digital Signatures

> [!info]+ Key idea
>
> A digital signature is a cryptographic value computed with a private key over a message, which anyone can verify with the corresponding public key. It provides evidence of origin, integrity, and non-repudiation without requiring the verifier to possess any secret.

## What a signature is for

A handwritten signature on a paper document suggests that the signer agreed to its contents. A digital signature aims to provide a stronger and more precise set of guarantees. When a signature over a message verifies under a public key known to belong to a particular person or device, the verifier has evidence that the message was created or approved by the holder of that key and that the message has not changed since signing.

Three properties are usually claimed:

- Origin authentication: the signature could only have been produced by someone with the private key.
- Integrity: any change to the message, even a single bit, makes verification fail.
- Non-repudiation: the signer cannot easily deny having signed, because the evidence is verifiable by anyone and does not depend on a secret shared with the verifier.

The third property is legally and operationally significant and is why digital signatures are the basis for software update signing, electronic contracts, and certificate issuance. It also means that protecting the private key is even more critical than in encryption: a stolen signing key can be used to produce convincing evidence that the attacker is the owner. See [[Non-Repudiation]] and [[Public-and-Private-Keys]].

## Formal definition

A digital signature scheme consists of three algorithms.

- Key generation, $\text{KeyGen}(\lambda)$, outputs a signing key $K_{sign}$ and a verification key $K_{verify}$.
- Signing, $\sigma = \text{Sign}(K_{sign}, m)$, takes the private signing key and a message and produces a signature. Signing may be randomised, as in RSA-PSS and ECDSA, or deterministic, as in EdDSA.
- Verification, $\text{Verify}(K_{verify}, m, \sigma)$, returns valid or invalid.

Correctness requires that an honestly produced signature always verifies:

$$
\text{Verify}(K_{verify}, m, \text{Sign}(K_{sign}, m)) = \text{valid}.
$$

The standard security goal is existential unforgeability under chosen-message attack, abbreviated EUF-CMA. An attacker is given the verification key and may ask for signatures on messages of their choice. The scheme is secure if the attacker cannot produce a valid signature on any message that was not among the queries, except with negligible probability. A stronger notion, strong unforgeability, also forbids producing a different valid signature on a message that was already signed.

## Hash-then-sign

Signing a large message directly with a public-key operation is inefficient, and public-key schemes have strict input size limits. Every practical signature scheme therefore hashes the message first and signs the digest:

$$
h = H(m), \qquad \sigma = \text{Sign}(K_{sign}, h).
$$

Verification recomputes the hash and checks the signature against it. This construction is secure when the hash function has appropriate properties. If an attacker could find two messages with the same hash, a signature on one would also be valid for the other. Collision resistance is therefore essential for hash-then-sign. Second-preimage resistance is also needed so that an attacker cannot replace a signed message with a different one having the same digest. See [[Cryptographic-Hash-Functions]], [[Collision-Resistance]], and [[SHA-2]].

The hash also gives signatures a fixed-size input, which simplifies padding and scheme design. RFC 8017 defines encoding methods such as EMSA-PSS and EMSA-PKCS1-v1_5 that combine the hash with structured padding before the RSA operation.

## The signature flow

The following diagram shows the signer and verifier sides and makes clear which key is used at each step.

```mermaid
flowchart LR
    subgraph Signer["Signer"]
        MSG["Message"] --> HASH["Hash function"]
        HASH --> DIGEST["Message digest"]
        PRIV["Private signing key"] --> SIGN["Sign operation"]
        DIGEST --> SIGN
        RAND["Fresh randomness if required"] --> SIGN
        SIGN --> SIG["Signature"]
    end
    MSG --> VER["Verify operation"]
    SIG --> VER
    PUB["Signer public verification key"] --> VER
    VER --> RESULT["Valid or invalid"]
    VER2["Recomputed hash of received message"] --> VER
```

The verifier does not need any secret. This is what makes signatures publicly verifiable and suitable for certificates and software updates: any device with the right public key can check the signature independently.

## Signature schemes in common use

Several families of signature schemes appear in modern systems.

### RSA signatures

RSA signatures apply the private exponent to an encoded message. RFC 8017 specifies two schemes: RSASSA-PSS, which uses randomised PSS encoding and has a security proof, and RSASSA-PKCS1-v1_5, which is older, deterministic, and retained for compatibility. PSS is preferred for new applications. RSA signature generation and verification are mathematically the inverse of RSA decryption and encryption respectively, but the encoding step is what makes them safe. See [[RSA-Digital-Signatures]], [[RSA-PSS]], and [[RSA-Padding]].

### DSA and ECDSA

The Digital Signature Algorithm, standardised in FIPS 186, is based on the discrete logarithm problem. Its elliptic-curve variant ECDSA is widely used in TLS certificates and code signing. ECDSA signatures require per-signature randomness; if the same random value is reused for two signatures, the private key can be recovered directly. This has caused real-world breaches when random number generators were faulty. See [[DSA]] and [[ECDSA]].

### EdDSA and Ed25519

Edwards-curve Digital Signature Algorithm is a modern scheme designed to be fast, deterministic, and resistant to many implementation pitfalls. Ed25519 uses Curve25519-family parameters and derives the per-signature randomness deterministically from the message and private key, eliminating the catastrophic nonce-reuse risk of ECDSA. EdDSA is included in FIPS 186-5. See [[EdDSA]] and [[Ed25519]].

### Post-quantum signatures

FIPS 204 standardises ML-DSA, a lattice-based signature scheme, and FIPS 205 standardises SLH-DSA, a stateless hash-based scheme. These are the current NIST post-quantum signature standards and would remain secure against a large quantum computer. See [[ML-DSA]], [[SLH-DSA]], and [[Post-Quantum-Cryptography]].

| Scheme | Hard problem | Signature size | Notable property |
|---|---|---|---|
| RSA-PSS | Factoring or RSA problem | About modulus size, typically 256 to 384 octets | Widely deployed, requires padding |
| ECDSA P-256 | Elliptic-curve discrete logarithm | About 64 octets | Compact, nonce reuse is catastrophic |
| Ed25519 | Elliptic-curve discrete logarithm | 64 octets | Deterministic, fast, robust |
| ML-DSA | Module lattice problems | Roughly 2 to 5 kilobytes depending on parameter set | Post-quantum, larger signatures |
| SLH-DSA | Hash function security | Several kilobytes to tens of kilobytes | Post-quantum, conservative assumptions |

## A library example with Ed25519

The following Python example signs and verifies a message using Ed25519 from the `cryptography` library. Ed25519 is chosen because it is simple to use correctly and does not require the caller to supply randomness.

```python
from cryptography.hazmat.primitives.asymmetric import ed25519

private_key = ed25519.Ed25519PrivateKey.generate()
public_key = private_key.public_key()

message = b"release artifact version 1.4.2"
signature = private_key.sign(message)

public_key.verify(signature, message)
print("valid signature accepted")

tampered = b"release artifact version 1.4.3"
try:
    public_key.verify(signature, tampered)
    print("unexpected success")
except Exception:
    print("tampered message rejected")
```

Objective: demonstrate signing, verification, and detection of modification.

Dependencies: Python 3.11 or later with `pip install cryptography`.

Important parts: `generate()` creates a key pair using the operating system random source. `sign()` produces a 64-octet signature over the message bytes, hashing internally as specified by the algorithm. `verify()` raises an exception if the signature is invalid, rather than returning a Boolean value.

Expected output: the first verification succeeds, and verification of a changed message raises an exception, producing the message "tampered message rejected".

Common errors: passing a string instead of bytes, comparing signatures with ordinary equality instead of using the library verifier, and catching overly broad exceptions in ways that hide verification failures.

Security properties: Ed25519 provides EUF-CMA security under standard assumptions and avoids nonce misuse by determinism. Production limitations: the example does not bind the signature to a context string or identity, and real signing systems must protect the private key and decide what message format is being signed.

## How signatures bind identity

A signature proves that the holder of a particular private key approved a message. It does not, by itself, say who that holder is. Binding a public key to an identity is the job of certificates and PKI, described in [[Public-Key-Infrastructure]] and [[Public-Key-Certificates]]. A code-signing certificate issued to a company, for example, lets an operating system trust that a signed update came from that company, because a trusted certificate authority vouched for the key.

Without such binding, an attacker can generate their own key pair, sign a malicious file, and publish both the file and their public key. The signature will verify perfectly but against the wrong identity. Fingerprints, pinned keys, and certificate transparency logs are defences against this substitution problem.

## Signature malleability and canonical encodings

Some signature schemes allow more than one valid signature for the same message and key. This is called malleability. Bitcoin's original use of ECDSA exposed a related issue where a third party could transform a signature into a different valid one without knowing the private key, changing the transaction identifier. Modern designs require canonical signature encodings, and strong unforgeability is preferred where possible.

RSA-PSS is randomised, so many distinct valid signatures exist for the same message, but the encodings are well defined and verification is strict. RSA-PKCS1-v1_5 signatures are deterministic, but historical verification implementations that accepted malformed encodings enabled forgery attacks; see [[RSA-Attacks]]. The lesson is that verification must follow the standard exactly and reject anything non-canonical.

## Detached signatures and signed structures

Signatures can be attached to a message or stored separately as detached signatures. Package managers often publish a checksum file plus a detached signature over that file. S/MIME email may include the signature in the message structure. Code signing formats such as Authenticode embed the signature in the binary.

The exact bytes being signed must be specified unambiguously. Ambiguity has led to attacks where a parser interprets a message differently from the signing tool. Good practice is to sign a canonical encoding of a structured object, including version numbers, algorithm identifiers, and context strings, so that a signature cannot be replayed in a different setting.

## Common mistakes

- Signing a raw message without hashing. This is inefficient and may exceed scheme limits.
- Using a hash function with insufficient collision resistance. MD5 and SHA-1 are deprecated for signatures; see [[Collision-Attacks]].
- Reusing ECDSA nonces or using a weak random source for per-signature randomness.
- Accepting signatures with a loose verifier that ignores padding structure or trailing bytes.
- Treating a valid signature as proof that the signer is who you think, without validating a certificate chain.
- Using one key pair for both signing and encryption, which RFC 8017 discourages and which complicates security proofs.

## Summary

Digital signatures provide origin authentication, integrity, and non-repudiation using a private signing key and a public verification key. Security is stated as existential unforgeability under chosen-message attack, and hash-then-sign requires a collision-resistant hash. RSA-PSS, ECDSA, EdDSA, and the post-quantum standards serve different needs and have very different sizes and implementation risks. A signature only proves possession of a key, so certificates are needed to bind keys to identities. The next notes turn to the related problem of establishing shared secrets with public-key methods.

## References

- [FIPS 186-5: Digital Signature Standard (DSS)](https://csrc.nist.gov/pubs/fips/186-5/final) — National Institute of Standards and Technology, 2023. Accessed 2026-11-24.
- [RFC 8017: PKCS #1 RSA Cryptography Specifications Version 2.2](https://www.rfc-editor.org/rfc/rfc8017) — K. Moriarty et al., IETF, 2016. Accessed 2026-11-24.
- [RFC 8032: Edwards-Curve Digital Signature Algorithm (EdDSA)](https://www.rfc-editor.org/rfc/rfc8032) — S. Josefsson and I. Liusvaara, IETF, 2017. Accessed 2026-11-24.
- [FIPS 204: Module-Lattice-Based Digital Signature Standard](https://csrc.nist.gov/pubs/fips/204/final) — National Institute of Standards and Technology, 2024. Accessed 2026-11-24.
- [FIPS 205: Stateless Hash-Based Digital Signature Standard](https://csrc.nist.gov/pubs/fips/205/final) — National Institute of Standards and Technology, 2024. Accessed 2026-11-24.
- [Python cryptography documentation: Ed25519](https://cryptography.io/en/latest/hazmat/primitives/asymmetric/ed25519/) — Python Cryptographic Authority, current. Accessed 2026-11-24.
