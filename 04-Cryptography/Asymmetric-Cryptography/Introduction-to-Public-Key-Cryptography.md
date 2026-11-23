---
title: Introduction to Public-Key Cryptography
aliases:
  - Asymmetric Cryptography
  - Public Key Cryptography
tags:
  - cryptography
  - asymmetric
  - fundamentals
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Introduction to Public-Key Cryptography

> [!info]+ Key idea
>
> Public-key cryptography uses a pair of mathematically related keys: one that may be published freely and one that must be kept secret. This removes the need for two strangers to share a secret before they can communicate securely, and it enables encryption, digital signatures, and key establishment in ways that secret-key cryptography alone cannot.

## The problem that public-key cryptography solves

To understand why public-key cryptography matters, start with the limitation of the symmetric cryptography studied in Module 2. In symmetric encryption, the same secret key is used to lock and unlock data. If Alice wants to send an encrypted message to Bob, both must already possess the same secret key. This raises a practical question: how did they get that key in the first place?

If Alice and Bob have never met and can only communicate over an open channel that an attacker can read, then sending the key over that channel exposes it. Sending it by courier, by phone, or on a USB stick works only when a trusted physical path exists. This is the key-distribution problem, and before the 1970s it was the central obstacle to widespread secure communication. Large organisations solved it with couriers, diplomatic bags, and key-management hierarchies, but ordinary users had no practical answer.

Public-key cryptography breaks this deadlock. Instead of one shared secret, each user owns two related keys:

- The public key can be given to everyone, published in a directory, or embedded in a certificate. It is used for encryption to that user, or for verifying that user's signature.
- The private key is kept secret by its owner. It is used to decrypt messages encrypted with the matching public key, or to create signatures.

Because the public key is not secret, it can travel over an insecure channel. Alice can look up Bob's public key, use it to encrypt a message, and send the ciphertext across an open network. Only Bob, who holds the matching private key, can recover the plaintext. No prior secret relationship is required.

> [!important]+ One-way relationship
>
> The two keys are mathematically linked, but deriving the private key from the public key must be computationally infeasible. The security of every public-key system rests on this asymmetry: easy to compute in one direction, infeasible in the other without extra secret information.

## A short history

The idea was published publicly in 1976 by Whitfield Diffie and Martin Hellman in _New Directions in Cryptography_, which introduced the concept of a public-key cryptosystem and a method for key agreement now called Diffie-Hellman. A similar idea had been developed earlier at the British intelligence agency GCHQ by James Ellis, Clifford Cocks, and Malcolm Williamson, but that work remained classified until the 1990s.

In 1977, Ron Rivest, Adi Shamir, and Leonard Adleman introduced the RSA cryptosystem, published in 1978, which provided both public-key encryption and digital signatures based on the difficulty of factoring large integers. RSA remains the most widely deployed public-key algorithm for encryption and signatures, and it is the main subject of the RSA notes in this module. Other important families followed: ElGamal encryption and signatures based on the discrete logarithm problem, elliptic-curve cryptography which offers the same security with much smaller keys, and most recently lattice-based schemes selected by NIST as post-quantum standards.

Historical detail matters here because it explains the algorithm landscape. RSA dominates certificates and key transport, Diffie-Hellman and its elliptic-curve variant dominate key agreement, and newer lattice schemes are being introduced to resist quantum attackers. Each rests on a different hard problem, and each has different key sizes and performance properties.

## Three families of public-key mechanisms

Textbooks often speak of "public-key encryption" as if it were the only use, but there are three distinct jobs that public-key primitives perform.

### Public-key encryption

In public-key encryption, a sender encrypts a message with the recipient's public key, and only the holder of the matching private key can decrypt. The public key can be distributed openly. This provides confidentiality without a pre-shared secret. Because the mathematics is expensive, public-key encryption is normally used to encrypt small values such as a symmetric session key, not large files. The file itself is encrypted with a fast symmetric cipher under that session key. This combination is called hybrid encryption and is described in [[Public-Key-Encryption]] and [[Key-Encapsulation]].

### Digital signatures

A digital signature is the private-key operation. The signer uses a private key to sign a message or, more commonly, a hash of the message, and anyone with the corresponding public key can verify the signature. A valid signature provides evidence of origin, integrity, and non-repudiation: the signer cannot easily claim later that they did not sign, because only the private-key holder could have produced it. Digital signatures are covered in [[Digital-Signatures]] and, for RSA specifically, in [[RSA-Digital-Signatures]].

### Key establishment and key exchange

Public-key methods allow two parties to agree on a shared secret over an insecure channel. In key exchange, both parties contribute to the final secret, as in Diffie-Hellman. In key transport, one party generates a secret and encrypts it to the other party's public key, as in RSA key transport. In key encapsulation, one party generates a random secret and encapsulates it to the other's public key, and the recipient decapsulates it. These approaches are compared in [[Key-Exchange]] and [[Key-Encapsulation]].

The following diagram shows how the primitive families relate to the goals they serve.

```mermaid
flowchart TD
    PK["Public-key cryptography"] --> PKE["Public-key encryption"]
    PK --> SIG["Digital signatures"]
    PK --> KEX["Key establishment"]
    PKE --> CONF["Confidentiality for small values"]
    SIG --> AUTH["Origin authentication and integrity"]
    SIG --> NR["Non-repudiation"]
    KEX --> SESS["Shared session keys"]
    KEX --> HYB["Hybrid encryption systems"]
    CONF --> HYB
    SESS --> HYB
```

## Symmetric versus asymmetric cryptography

It is tempting to think of public-key cryptography as a replacement for symmetric cryptography. It is better understood as a complement. The two have very different performance and key-management properties, and modern protocols use both.

| Property | Symmetric cryptography | Asymmetric cryptography |
|---|---|---|
| Keys | One shared secret key | A public key and a private key |
| Key distribution | Hard: the secret must be delivered securely | Easy: the public key can be published |
| Typical speed | Very fast, often gigabytes per second | Much slower, especially RSA private-key operations |
| Typical key size | 128 to 256 bits | 2048 to 4096 bits for RSA, 256 bits for elliptic curves |
| Message size | Suitable for large data streams | Limited to small blocks or hashed values |
| Main uses | Bulk encryption, MACs | Signatures, key establishment, encrypting small values |
| Security basis | Confusion, diffusion, substitution, permutation | Hard mathematical problems such as factoring or discrete logarithms |

The speed difference is substantial. A symmetric cipher such as AES can process data orders of magnitude faster than RSA can perform a private-key exponentiation. This is why TLS, after using public-key cryptography to authenticate and establish a session key, switches to a symmetric cipher for the actual data. The public-key part solves the trust and key-distribution problem; the symmetric part solves the throughput problem.

## The mathematical foundation

Public-key systems are built from functions that are easy to compute in one direction and hard to reverse. These are called one-way functions. For cryptography we need a trapdoor one-way function: easy to invert if you know a secret (the trapdoor), and infeasible to invert if you do not. The concept is developed fully in [[Trapdoor-One-Way-Functions]].

Different algorithms use different hard problems:

- RSA relies on the integer factorization problem: given a large composite number $n = pq$, find the primes $p$ and $q$. Multiplying two large primes is easy; factoring their product with classical computers at the required size is believed to be infeasible. See [[Introduction-to-RSA]].
- Diffie-Hellman and DSA rely on the discrete logarithm problem in a finite field: given $g$ and $g^x \bmod p$, recover $x$. See [[Discrete-Logarithm-Problem]].
- Elliptic-curve systems rely on the elliptic-curve discrete logarithm problem. See [[ECDLP]].
- Post-quantum schemes rely on problems such as structured lattice problems, which are believed to resist attacks by large quantum computers. See [[Post-Quantum-Cryptography]].

These are hardness assumptions, not proofs of security in an absolute sense. A mathematical breakthrough or a large quantum computer could break an assumption. The confidence in these systems comes from decades of failed attempts to solve the underlying problems efficiently, and from the fact that reducing a cryptographic break to solving the hard problem is often possible.

The mathematical prerequisites for this module are in Module 1: [[Modular-Arithmetic]], [[Prime-Numbers]], [[Eulers-Totient-Function]], [[Extended-Euclidean-Algorithm]], [[Chinese-Remainder-Theorem]], and [[Computational-Complexity-in-Cryptography]]. Readers who are not comfortable with those ideas should review them before continuing, because the RSA notes derive every step from them.

## How public keys are trusted

A public key by itself proves nothing about who owns it. If Alice receives a public key over the network, how does she know it belongs to Bob and not to an attacker who substituted their own key? An attacker who can replace public keys can decrypt messages intended for Bob and forge signatures that appear to come from him.

Solving this identity problem is the role of public-key infrastructure, or PKI. A certificate is a signed statement that binds an identity to a public key, issued by a trusted certificate authority. A relying party validates the certificate chain up to a trust anchor, checks validity dates and revocation, and only then uses the public key. PKI is introduced in [[Public-Key-Infrastructure]] and detailed in [[Certificate-Authorities]] and [[Public-Key-Certificates]]. An alternative trust model, the Web of Trust used by OpenPGP, lets users sign each other's keys directly instead of relying on central authorities.

> [!warning]+ Public does not mean trusted
>
> A public key being openly available does not make it authentic. Confidentiality without authentication is vulnerable to an active attacker who substitutes keys. Real protocols combine encryption with authentication precisely to close this gap.

## Where public-key cryptography appears in practice

Public-key cryptography is embedded in many familiar systems:

- Web browsing: TLS uses certificates and public-key key exchange or key transport to authenticate the server and establish session keys. The message-level protocol is described in [[TLS]] and in Module 5.
- Email security: OpenPGP and S/MIME sign and encrypt email using public keys.
- Code signing: software vendors sign binaries and updates so that operating systems can verify integrity and origin before installation.
- Secure messaging: messaging applications use public-key mechanisms for initial key agreement and identity keys.
- Cryptocurrencies: transactions are authorised with digital signatures, and a public key or its hash serves as an address.
- Device and network authentication: certificates authenticate devices in enterprise networks and in protocols such as IPsec and 802.1X.

In nearly all of these cases the actual bulk data is protected with symmetric cryptography. Public-key cryptography is the trustworthy front door, not the whole building.

## Key sizes and current guidance

Public-key keys must be far larger than symmetric keys to provide comparable security, because the best attacks against them are much faster than brute force over the full key space. As of the standards current in November 2026, NIST guidance in SP 800-57 Part 1 Revision 5 treats RSA moduli of at least 2048 bits as acceptable through 2030, and recommends 3072 bits or more for longer protection. FIPS 186-5 requires RSA moduli of at least 2048 bits for signature generation. Elliptic-curve systems reach similar security with roughly 256-bit keys. Post-quantum schemes have their own parameter sets standardised in FIPS 203, FIPS 204, and FIPS 205.

Small numeric examples in this module use primes such as 61 and 53 so that every arithmetic step can be followed by hand. Such examples are educational only and are completely insecure. They must never be used to protect real information. The distinction is repeated in every worked example that follows.

## Common misconceptions

Several misunderstandings recur when learning this subject.

- "Public-key encryption is stronger than symmetric encryption." Security depends on key size, algorithm, and implementation, not on whether keys are symmetric. A 128-bit symmetric key and a 3072-bit RSA key offer roughly comparable classical security.
- "The private key can be derived from the public key with enough computing time." For a correctly generated key and a sound algorithm, that is exactly what the hardness assumption says is infeasible. It is not merely a matter of waiting longer.
- "Public-key encryption replaces symmetric encryption." It complements it. Hybrid systems use both because each solves a different problem.
- "Encryption provides authentication." Encrypting to a public key only guarantees that the holder of the matching private key can decrypt. It does not prove who sent the message. Signatures or MACs provide that assurance.
- "A certificate proves the sender is trustworthy." A certificate binds a key to an identity after some validation process. It says nothing about the holder's intentions.

## Summary and path forward

Public-key cryptography solves key distribution, enables signatures, and supports key establishment. Its security rests on hard mathematical problems and on the infeasibility of deriving a private key from a public key. It is slower than symmetric cryptography and is therefore used together with it. Trust in public keys comes from certificates and infrastructure, or from a Web of Trust.

The next notes build this foundation in a deliberate order. [[Public-and-Private-Keys]] and [[Key-Pairs]] formalise the key concepts. [[Mathematical-Foundations-Public-Key]] and [[Trapdoor-One-Way-Functions]] develop the number theory. The application notes cover encryption, signatures, and key establishment. The PKI notes explain how keys are trusted and represented, and the RSA notes work through the most widely deployed public-key algorithm in full mathematical detail.

## References

- [New Directions in Cryptography](https://ieeexplore.ieee.org/document/1055638) — Whitfield Diffie and Martin Hellman, IEEE Transactions on Information Theory, 22(6), 1976. Accessed 2026-11-24.
- [A Method for Obtaining Digital Signatures and Public-Key Cryptosystems](https://dl.acm.org/doi/10.1145/359340.359342) — Ron Rivest, Adi Shamir, and Leonard Adleman, Communications of the ACM, 21(2), 1978. Accessed 2026-11-24.
- [FIPS 186-5: Digital Signature Standard (DSS)](https://csrc.nist.gov/pubs/fips/186-5/final) — National Institute of Standards and Technology, 2023. Accessed 2026-11-24.
- [NIST SP 800-57 Part 1 Revision 5: Recommendation for Key Management](https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final) — Elaine Barker, NIST, 2020. Accessed 2026-11-24.
- [RFC 8017: PKCS #1 RSA Cryptography Specifications Version 2.2](https://www.rfc-editor.org/rfc/rfc8017) — K. Moriarty et al., IETF, 2016. Accessed 2026-11-24.
- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — E. Rescorla, IETF, 2018. Accessed 2026-11-24.
- [Introduction to Public-Key Cryptography](https://en.wikipedia.org/wiki/Public-key_cryptography) — Wikipedia contributors, overview and history, current. Accessed 2026-11-24.
