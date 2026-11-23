---
title: MAC vs Digital Signature
aliases:
  - MAC versus Digital Signature
  - Symmetric vs Asymmetric Authentication
tags:
  - cryptography
  - mac
  - signatures
  - authentication
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# MAC vs Digital Signature

> [!info]+ Key idea
>
> A MAC uses one shared secret and is fast, private to verify, and unable to settle disputes. A digital signature uses a private/public key pair and is slower, publicly verifiable, and capable of non-repudiation. The choice is driven mainly by who must verify and who must be prevented from forging.

Message authentication codes and digital signatures both attach a short value to a message so that a receiver can confirm its origin and integrity. They solve the same surface problem with opposite key models. A MAC uses symmetric cryptography: the same secret key creates and verifies the tag. A signature uses asymmetric cryptography: a private key creates the signature and a related public key verifies it. This difference has consequences for key distribution, speed, verifiability, legal evidence, and protocol design.

The MAC side is covered in [[Message-Authentication-Codes]], [[HMAC]], and [[Hash-Based-Authentication]]. The signature side is introduced in [[Digital-Signatures]] and detailed for specific algorithms in Module 3. This note compares them and gives selection guidance.

## Key model

For a MAC with key $K$:

$$
T = \operatorname{MAC}(K,m), \qquad \operatorname{Verify}(K,m,T) \in \{\text{accept},\text{reject}\}
$$

The same $K$ is used in both equations. Any party that can verify can also create tags. This is fine when all verifiers are trusted, as in a client and server that share a provisioning secret.

For a signature with signing key $sk$ and verification key $pk$:

$$
\sigma = \operatorname{Sign}(sk,m), \qquad \operatorname{Verify}(pk,m,\sigma) \in \{\text{accept},\text{reject}\}
$$

The verification key is public. Anyone can verify, but only the holder of $sk$ can sign. This is essential when the verifier population is large or untrusted.

## Public verifiability and non-repudiation

Public verifiability is the ability of any party to check a tag without possessing a secret. Signatures provide it; MACs do not. This determines many real-world choices.

Software vendors sign updates with a private key. Millions of machines verify with a public key embedded in the operating system. If a MAC were used, every machine would need the secret, and any one of them could be compromised to produce malicious updates.

Certificates in PKI are signed by certificate authorities. Browsers verify them with public keys. A MAC would make the CA's signing key shared with every browser, which is impossible to secure. DNSSEC signs DNS records so that any resolver can verify them; again, public verification is the point.

Non-repudiation follows from the same asymmetry. If a signature verifies under a public key known to belong to Alice, and Alice protected her private key, a third party can treat that as evidence that Alice signed. With a MAC, Bob could have produced the tag himself, so Alice can plausibly deny it. [[Non-Repudiation]] explains the legal and procedural qualifications: key protection, identity binding, and timestamping all matter.

## Performance and size

MACs are fast. HMAC-SHA-256 runs at gigabytes per second on modern CPUs, and polynomial MACs such as [[Poly1305]] and [[GMAC]] are faster still. Signatures involve public-key operations: RSA signing uses modular exponentiation with a large private exponent, and Ed25519 uses elliptic-curve scalar multiplication. These are orders of magnitude slower per operation than a symmetric MAC, though still only milliseconds on a modern machine.

Signature sizes are larger. A MAC tag is typically 16 to 32 bytes. An Ed25519 signature is 64 bytes, an ECDSA P-256 signature is usually 64 bytes in raw form or around 70 to 72 bytes in DER encoding, and an RSA-2048 signature is 256 bytes. Public keys and certificates add further overhead, and certificate chains can be several kilobytes.

Verification cost also differs. RSA signature verification with a small public exponent is relatively cheap, while Ed25519 verification is efficient but still heavier than a MAC. For high-volume internal traffic where both endpoints are trusted, MACs are the clear performance winner.

## Key distribution and lifecycle

A MAC needs every communicating pair to share a secret. With $n$ parties that all need to authenticate each other, pairwise keys require roughly $n(n-1)/2$ secrets. This does not scale to open systems. A group key reduces the count but means any member can impersonate any other.

A signature system needs one private key per signer and one public key per signer, distributed openly. Key distribution becomes a matter of binding identities to public keys, which is what PKI and Web of Trust systems do. [[Public-Key-Infrastructure]] in Module 3 covers that machinery.

Revolution is easier with signatures: a signer can rotate its private key and publish the new public key. For MACs, changing a shared key requires coordinated updates at every party, which is a significant operational burden in large deployments.

Compromise consequences differ too. A stolen MAC key lets the attacker both forge and verify. A stolen signing key lets the attacker forge but not undo signatures already made; revocation and timestamping become important tools. A stolen verification key is not a problem at all because it is public.

## Hash usage in both

Both primitives rely on hash functions, but differently.

HMAC uses the hash compression function directly, twice, with inner and outer pads; see [[HMAC]]. Signature schemes typically hash the message first to a fixed-length digest and then sign that digest with the public-key algorithm. RSA-PSS adds randomised padding and a salt before signing; ECDSA and Ed25519 hash the message as part of their internal construction.

This shared dependence means that a broken hash can affect both. MD5 collisions were used to create rogue CA certificates in 2008, and chosen-prefix collisions were used to forge code-signing certificates. SHA-1 collision attacks culminated in the SHAttered demonstration in 2017 and the chosen-prefix SHAMBLES result in 2020, leading to deprecation. [[MD5]], [[SHA-1]], and [[Birthday-Attacks-Hash]] cover the mathematics.

## Comparison table

| Property | MAC | Digital signature |
|---|---|---|
| Key model | One shared secret | Private key signs, public key verifies |
| Speed | Very fast | Slower by orders of magnitude |
| Tag size | 16 to 32 bytes | 64 to 256 bytes typical |
| Public verification | No | Yes |
| Non-repudiation | No | Yes, with identity binding |
| Key distribution | Pairwise secrets needed | Public keys distributed openly |
| Compromise of verification key | Forgery possible | No effect |
| Typical use | TLS records, IPsec, API signatures | Certificates, software signing, documents |
| Standard examples | HMAC, CMAC, GMAC, Poly1305 | RSA-PSS, ECDSA, Ed25519 |

## Side-by-side in Python

The following example uses a MAC and a signature for the same message, with maintained libraries.

```python
# Objective: compare MAC and signature creation and verification.
# Dependencies: pip install cryptography, Python 3.11+

import hashlib
import hmac
import os

from cryptography.hazmat.primitives.asymmetric import ed25519

message = b"release v1.4.2 approved"

# MAC: shared key, private verification
shared = os.urandom(32)
mac_tag = hmac.new(shared, message, hashlib.sha256).digest()
mac_ok = hmac.compare_digest(mac_tag, hmac.new(shared, message, hashlib.sha256).digest())
assert mac_ok

# Signature: private signing key, public verification key
signing_key = ed25519.Ed25519PrivateKey.generate()
verifying_key = signing_key.public_key()
signature = signing_key.sign(message)
verifying_key.verify(signature, message)   # raises InvalidSignature on failure
print(len(mac_tag), len(signature))        # 32 64
```

The MAC path needs one secret known to both sides. The signature path needs a private key for signing and publishes only the public part. In the signature case, verification can be performed by anyone who has `verifying_key`, and failure raises an exception instead of returning a boolean. The example uses Ed25519 because it is fast, safe, and has small keys and signatures.

The `verify` call must be given the exact original message. Signature schemes do not recover the message; they check it. If a protocol signs a hash, the verifier must recompute that exact hash.

## Hybrid designs

Real systems often use both. TLS is the clearest example: public-key signatures authenticate the server during the handshake, and then MACs or AEAD tags protect every record. The signatures solve identity and key exchange for parties that have never met; the symmetric primitives provide efficient integrity after a shared secret has been established. This pattern is called a hybrid or hybrid encryption system in the broad sense; see [[Secret-Key-Encryption]] and [[Public-Key-Encryption]].

Hybrid designs also appear in software distribution: a vendor signs a manifest with a private key, the manifest lists hashes of individual files, and installers verify the signature once and then check file hashes. Here the signature gives public verifiability for the root of trust, while fast hashes handle bulk data.

Combining the two incorrectly is a common mistake. Signing a MAC tag does not make the MAC publicly verifiable in the usual sense, because the tag was computed with a secret the verifier does not have; the signature only proves that someone signed that tag. Conversely, putting a signature inside an encrypted channel hides public verifiability from outsiders. Designers must be explicit about which property is needed.

## Choosing between them

Use a MAC when all communicating parties are trusted, the number of verifiers is small, performance matters, and no third party needs to verify or adjudicate. Typical cases are TLS records, VPN packets, internal service-to-service calls, and API request signing with pre-provisioned secrets.

Use a signature when verifiers are untrusted or numerous, when the value must be verifiable long after the signing session, when non-repudiation matters, or when the signer must not share a forging capability. Typical cases are certificates, software updates, firmware, legal documents, and public ledger entries.

If in doubt, ask two questions: who is allowed to verify, and who must be prevented from forging? If the answers differ, a signature is required. If both answers are "the same small set of trusted parties", a MAC is simpler and faster.

## Summary

MACs and signatures both bind data to a key, but their key models lead to different guarantees. A MAC is fast, compact, and private to verify and forge; a signature is slower, larger, publicly verifiable, and supports non-repudiation. MACs need pairwise secret distribution and struggle with many verifiers; signatures need public-key infrastructure but scale to open systems. Modern protocols use both: signatures to establish identity and keys, MACs to protect bulk traffic efficiently.

## Key management in practice

The operational differences between the two key models are often more important than the cryptographic ones. A MAC key must be distributed to every verifier through a secure channel. If there are $n$ mutually authenticating parties, pairwise keys number $n(n-1)/2$, and each addition requires updating every existing member. In a small, stable set of devices, this is manageable. In an open system it is impossible.

A signature key is held by one signer. Verification keys can be published, cached, and distributed through insecure channels, provided the binding between a key and an identity is established through a trusted mechanism. PKI performs that binding with certificates; Web of Trust and trust-on-first-use are alternatives. [[Public-Key-Infrastructure]] in Module 3 explains the machinery.

Revocation also differs. If a MAC key leaks, every party using it must receive a new key before secure communication can resume. If a signing key leaks, the owner can publish a revocation and a new public key; verifiers that have cached the old key must be updated, but the private key itself never needed distribution. Timestamping can limit the damage: a signature with a trusted timestamp produced before the revocation date may remain valid.

Backup and recovery follow the same pattern. A MAC key must be backed up securely at every site that verifies. A signing key is backed up only by its owner, often in a hardware security module, and the public key is not sensitive.

## Performance numbers and their context

Published benchmarks vary widely with hardware and library. A representative modern server can compute HMAC-SHA-256 at several gigabytes per second, while an Ed25519 signature takes a few tens of microseconds and verification a bit longer. RSA-2048 signing is slower still, and RSA verification benefits from a small public exponent. Polynomial MACs such as GMAC and Poly1305 can exceed HMAC throughput.

These numbers matter at different scales. For a web server terminating TLS, the handshake signature happens once per connection while record MACs happen on every byte, so the symmetric primitive dominates total cost. For a device that verifies thousands of software updates from many vendors, signature verification dominates. Choose the primitive for the bottleneck, not in the abstract.

Signature size affects bandwidth and storage. A certificate chain with several signatures can add kilobytes to every handshake, which is significant for constrained networks. MAC tags add 16 to 32 bytes. This is another reason protocols use signatures to establish trust and MACs for ongoing traffic.

## Hybrid and post-quantum considerations

The hybrid pattern of signatures for setup and MACs for traffic is stable even with post-quantum algorithms. NIST's post-quantum signature standards ML-DSA (FIPS 204) and SLH-DSA (FIPS 205) produce larger signatures than Ed25519, which increases handshake cost but does not change record-level MAC performance. Hybrid key exchange combines a classical and a post-quantum secret, and the combined secret is fed into HKDF to derive symmetric keys. [[ML-DSA]] and [[Hybrid-Post-Quantum-Key-Exchange]] in Module 3 cover the standards.

Symmetric MACs are relatively robust against quantum attacks: Grover's algorithm reduces the effective strength of an $n$-bit key to about $n/2$ bits, so AES-256 and 256-bit HMAC keys remain comfortable. Public-key algorithms based on factoring or discrete logarithms are much more affected. This asymmetry reinforces the design pattern: use public-key cryptography sparingly to establish a secret, then symmetric cryptography for bulk protection.

## Legal and procedural aspects

Non-repudiation is not purely cryptographic. A signature is evidence only if the verifier can establish that the private key belonged to the claimed signer at the time of signing, that the key was not compromised, and that the signed object has not been altered. Certificate authorities, key revocation lists, audit logs, and trusted timestamps supply these assurances. A robust legal signature scheme also requires secure key storage and procedures for loss or compromise.

A MAC cannot be promoted to non-repudiation by adding logs, because the verifier still holds the forging key. A tamper-evident log can show that a tag existed at a certain time, but not which key holder created it. If a dispute must be resolvable, design for signatures from the start.

## A decision checklist

Ask whether verifiers must be trusted with forging power. If yes, a MAC is acceptable. If no, use a signature. Ask whether a third party may need to verify the value years later without access to a secret. If yes, use a signature. Ask whether the environment is constrained to a single trusted domain with a small number of parties. If yes, a MAC is simpler and much faster. Finally, ask whether the protocol already establishes a shared secret. If it does, a MAC or AEAD is the natural choice for subsequent traffic; if it does not and the parties have never met, a signature or public-key mechanism is needed to bootstrap trust.

## References

- [RFC 2104: HMAC: Keyed-Hashing for Message Authentication](https://www.rfc-editor.org/rfc/rfc2104) — H. Krawczyk, M. Bellare, R. Canetti, IETF, February 1997. Accessed 2026-11-24.
- [FIPS 186-5: Digital Signature Standard (DSS)](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.186-5.pdf) — NIST, February 2023. Accessed 2026-11-24.
- [RFC 8032: Edwards-Curve Digital Signature Algorithm (EdDSA)](https://www.rfc-editor.org/rfc/rfc8032) — S. Josefsson, I. Liusvaara, IETF, January 2017. Accessed 2026-11-24.
- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — E. Rescorla, IETF, August 2018. Accessed 2026-11-24.
- [Python `cryptography` Ed25519 documentation](https://cryptography.io/en/latest/hazmat/primitives/asymmetric/ed25519/) — Python Cryptographic Authority, current. Accessed 2026-11-24.
- [Introduction to Modern Cryptography, Chapters 9 and 12](https://www.cs.umd.edu/~jkatz/imc.html) — J. Katz, Y. Lindell, CRC Press, 3rd edition, 2020. Accessed 2026-11-24.
