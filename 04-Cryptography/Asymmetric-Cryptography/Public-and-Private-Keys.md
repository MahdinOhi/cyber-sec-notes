---
title: Public and Private Keys
aliases:
  - Public Key
  - Private Key
tags:
  - cryptography
  - asymmetric
  - key-management
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Public and Private Keys

> [!info]+ Key idea
>
> An asymmetric key pair consists of a public key that may be disclosed to anyone and a private key that must remain secret. The two are mathematically linked so that data transformed with one key can only be reversed with the other, while deriving the private key from the public key is computationally infeasible.

## The two halves of a key pair

Public-key cryptography always works with keys in pairs. Generating a key pair produces two values that are related by a mathematical structure specific to the algorithm. One value is designated the public key and the other the private key. The pair belongs to a single entity, called the owner or subject, who keeps the private key and publishes the public key.

The names describe how each key is handled, not how it is made. A public key is not a "weaker" key; it is a key that is safe to disclose. A private key is not a "stronger" key; it is a key whose secrecy is essential. Both are typically large numbers or structured collections of numbers, and both are generated together by a key-generation algorithm. For RSA the public key is the pair $(n, e)$ and the private key is either $(n, d)$ or the richer CRT representation $(p, q, d_P, d_Q, q_{Inv})$, as defined in [[RSA-Key-Generation]].

The mathematical link between the keys has two essential properties.

- The public key can be computed from the private key, or both can be computed from the same random seed material, during generation. In RSA the prime factors $p$ and $q$ are generated first; the modulus $n = pq$ and exponent $e$ form the public key, and the private exponent $d$ is derived from $p$, $q$, and $e$.
- The private key cannot be feasibly recovered from the public key alone. In RSA this would require factoring $n$ to obtain $p$ and $q$, which is believed to be infeasible for a sufficiently large, correctly generated modulus.

> [!important]+ The trapdoor idea
>
> The private key is the trapdoor that makes the one-way function reversible. Without the trapdoor, computing the inverse is believed to be infeasible; with it, the inverse is fast and easy. This is the central design principle developed in [[Trapdoor-One-Way-Functions]].

## What each key is used for

The same pair can support two different operations, and the direction of use depends on the goal.

For encryption, the sender uses the recipient's public key to encrypt, and the recipient uses the matching private key to decrypt:

$$
c = \text{Enc}(K_{pub}, m), \qquad m = \text{Dec}(K_{priv}, c)
$$

For signatures, the signer uses their own private key to sign, and any verifier uses the signer's public key to verify:

$$
\sigma = \text{Sign}(K_{priv}, m), \qquad \text{Verify}(K_{pub}, m, \sigma) \in \{\text{valid}, \text{invalid}\}
$$

This reversal of direction is a common source of confusion. The private key is always the key that creates something secret or authoritative: it decrypts and it signs. The public key is always the key that is used openly: it encrypts and it verifies.

| Operation | Key used | Result | Goal |
|---|---|---|---|
| Encrypt to a recipient | Recipient's public key | Ciphertext | Confidentiality |
| Decrypt a received ciphertext | Own private key | Plaintext | Confidentiality |
| Sign a message or hash | Own private key | Signature | Authenticity and integrity |
| Verify a signature | Signer's public key | Valid or invalid | Authenticity and integrity |

In key establishment the roles are similar. In RSA key transport, a sender encrypts a session key with the recipient's public key. In Diffie-Hellman, each party generates an ephemeral private value and publishes the corresponding public value, and both combine their private value with the other's public value to obtain the same shared secret. See [[Key-Exchange]].

## Why the public key can be published safely

Disclosing a public key does not, by itself, let an attacker decrypt or forge. The security argument has two parts.

First, the mathematical one-way function prevents deriving the private key from the public key by any known efficient method. Publishing $(n, e)$ of an RSA key does not reveal $d$ unless $n$ can be factored. Careful key generation ensures that factoring is out of reach.

Second, the public operation is not invertible without the trapdoor. Given a ciphertext $c$, computing the plaintext requires solving a problem equivalent to inverting the one-way function, which requires the private key. Given a signature $\sigma$, producing a matching message that verifies is equally infeasible for a secure scheme.

There is an important qualification. A public key must be authentic even though it need not be secret. If an attacker can replace Bob's published public key with their own, then messages encrypted "to Bob" are readable by the attacker, and signatures "from Bob" verify with the attacker's key. The requirement is therefore integrity and authenticity of the public key, which is what [[Public-Key-Infrastructure]], [[Certificate-Authorities]], and [[Public-Key-Certificates]] address. Fingerprints, certificate transparency, and key pinning are additional defences described in Module 5.

## Why the private key must be protected

The private key is the single point of failure for the key pair. Anyone who obtains it can decrypt all ciphertexts addressed to that key and create signatures that are indistinguishable from the owner's. Because signatures provide non-repudiation, a stolen private key can be used to sign documents that the owner will struggle to disown.

Protecting a private key means addressing its entire lifecycle:

- Generation: use a cryptographically secure random source. In RSA the primes must be generated randomly and independently; weak randomness can produce repeated or related keys across many users. See [[RSA-Key-Generation]] and [[Randomness-and-Entropy]].
- Storage at rest: encrypt the private key file with a strong passphrase or store it in a hardware security module, smart card, or trusted platform module. A hardware module can be configured so the key never leaves the device, which also reduces software exposure.
- Use: limit the number of processes and users that can access the key, isolate signing operations in a dedicated service, and guard against side-channel leakage through timing, power, or fault behaviour. See [[RSA-Implementation-Mistakes]].
- Backup and recovery: keep an encrypted backup so that loss of the device does not destroy the key. Losing a private key means losing the ability to decrypt past ciphertexts and to sign as that identity.
- Rotation and revocation: replace keys on a defined schedule and immediately if compromise is suspected. Old public keys must be revoked so that relying parties stop trusting them. See [[Public-Key-Infrastructure]].
- Destruction: securely erase the key at end of life, including copies in backups and configuration management systems.

> [!warning]+ Never transmit a private key
>
> A private key should be generated where it will be used and should not be sent over a network or pasted into tickets and chat messages. Transporting private keys is a common cause of real-world compromise. Certificate authorities, in particular, protect their signing keys in hardware and often require multiple people to authorise use.

## A small RSA illustration of the relationship

The following toy example shows the relationship between the two keys. It is educational only and completely insecure; the primes are far too small to resist factoring.

Choose $p = 61$ and $q = 53$. Then

$$
n = p \cdot q = 61 \cdot 53 = 3233
$$

and

$$
\phi(n) = (p-1)(q-1) = 60 \cdot 52 = 3120.
$$

Choose the public exponent $e = 17$, which is coprime to 3120. The private exponent is the modular inverse of 17 modulo 3120, namely $d = 2753$, because $17 \cdot 2753 \equiv 1 \pmod{3120}$. The full derivation is in [[RSA-Key-Generation]].

The public key is $(n, e) = (3233, 17)$ and the private key is $(n, d) = (3233, 2753)$. Notice that the public key carries no secret: an observer who sees 3233 and 17 knows everything needed to encrypt. Yet recovering 2753 from those two numbers requires finding the factorisation $3233 = 61 \cdot 53$, which for a real 2048-bit or 3072-bit modulus is infeasible.

The direction of use is visible in the arithmetic. Encrypting $m = 65$ gives $c = 65^{17} \bmod 3233 = 2790$. Decrypting gives $m = 2790^{2753} \bmod 3233 = 65$. Reversing the roles does not work for the intended purpose: the public exponent is chosen for efficient encryption, not for hiding a signing operation, and proper padding schemes are required for real security. See [[RSA-Encryption]] and [[RSA-Padding]].

## Key separation and reuse

A single key pair should generally be used for one purpose only. RFC 8017 explicitly discourages using one RSA key pair for both encryption and signature schemes, because a weakness in one scheme may then compromise the other and because security proofs may no longer apply. In practice this means separate keys for TLS server authentication, code signing, email signing, and key encryption, even when they belong to the same organisation.

Key separation limits the damage of a compromise and makes revocation precise. If a code-signing key is leaked, TLS certificates signed by a different key remain valid. It also supports good operational practice: a code-signing key can be kept offline except during release, while a TLS key must be available on a server.

Within one key pair, the owner should also avoid using the same RSA key with different padding schemes or across multiple protocols in ways that create an oracle. Historical padding-oracle attacks exploited exactly such cross-scheme behaviour; see [[Bleichenbacher-Attack]] and [[ROBOT-Attack]].

## Private-key formats and representation

Private keys are stored in standard formats so that different software can import them. The most common are PKCS #8 and the traditional RSA format, encoded as PEM text or DER binary. These formats often wrap the private key in an encrypted structure protected by a password-based encryption scheme. The details are covered in [[Key-Formats]], [[PEM-and-DER]], and [[PKCS-Standards]].

Public keys appear in several forms: as SubjectPublicKeyInfo structures inside X.509 certificates, as raw algorithm-specific values, or as SSH authorized-key text lines. A key's fingerprint, the hash of its canonical encoding, provides a short, comparable identifier that people can check out of band.

## Mermaid overview of key-pair operations

The diagram below places the two keys at the centre and shows the four principal operations. Note how each operation uses exactly one key of the pair.

```mermaid
flowchart LR
    subgraph Owner["Key owner"]
        PRIV["Private key, kept secret"]
        PUB["Public key, published"]
    end
    SENDER["Sender with public key"] -->|"encrypt"| CIPHER["Ciphertext"]
    PUB -.->|"used by sender"| SENDER
    CIPHER -->|"decrypt"| PLAIN["Recovered message"]
    PRIV -.->|"used by owner"| PLAIN
    PRIV -->|"sign"| SIG["Signature"]
    SIG -->|"verify"| OK["Valid or invalid"]
    PUB -.->|"used by verifier"| OK
```

## Common mistakes

- Publishing or backing up a private key without encryption. Any copy of the private key is as sensitive as the original.
- Assuming a public key is authentic simply because it was downloaded over HTTPS. The TLS certificate authenticates the website, not the key the website serves for other purposes.
- Reusing one key pair for encryption and signing across many applications, which complicates revocation and weakens security arguments.
- Generating keys with a predictable random source. Repeated primes across different users have been found in real deployments and allow an attacker to factor multiple moduli at once.
- Storing the private exponent $d$ without the CRT parameters when performance matters. Recomputing CRT values on each use wastes time; see [[RSA-Modular-Exponentiation]].

## Summary

The public key and private key are two halves of one mathematical structure. The public key is distributed and used for encryption and verification; the private key is protected and used for decryption and signing. The private key cannot practically be derived from the public key, which is what makes open distribution safe. Public keys still need authenticity, private keys need protection across their whole lifecycle, and the two should be used with clear separation of purpose. The next note, [[Key-Pairs]], examines how pairs are generated, identified, and managed as objects in their own right.

## References

- [RFC 8017: PKCS #1 RSA Cryptography Specifications Version 2.2](https://www.rfc-editor.org/rfc/rfc8017) — K. Moriarty et al., IETF, 2016. Accessed 2026-11-24.
- [FIPS 186-5: Digital Signature Standard (DSS)](https://csrc.nist.gov/pubs/fips/186-5/final) — National Institute of Standards and Technology, 2023. Accessed 2026-11-24.
- [NIST SP 800-57 Part 1 Revision 5: Recommendation for Key Management](https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final) — Elaine Barker, NIST, 2020. Accessed 2026-11-24.
- [RFC 5280: Internet X.509 Public Key Infrastructure Certificate and CRL Profile](https://www.rfc-editor.org/rfc/rfc5280) — D. Cooper et al., IETF, 2008. Accessed 2026-11-24.
- [RFC 5208: Public-Key Cryptography Standards (PKCS) #8](https://www.rfc-editor.org/rfc/rfc5208) — B. Kaliski, IETF, 2008. Accessed 2026-11-24.
- [Python cryptography documentation: Key interfaces](https://cryptography.io/en/latest/hazmat/primitives/asymmetric/rsa/) — Python Cryptographic Authority, current. Accessed 2026-11-24.
