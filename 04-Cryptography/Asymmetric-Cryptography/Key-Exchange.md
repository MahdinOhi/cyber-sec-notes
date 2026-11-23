---
title: Key Exchange
aliases:
  - Key Agreement
  - Key Establishment
tags:
  - cryptography
  - asymmetric
  - key-exchange
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Key Exchange

> [!info]+ Key idea
>
> Key exchange lets two parties who share no secret derive the same shared key over an insecure channel. Diffie-Hellman and its elliptic-curve variants are the standard mechanisms, but they do not authenticate the parties, so they must be combined with signatures or certificates in real protocols.

## The goal of key exchange

Encryption and signatures solve confidentiality and authenticity, but secure communication also needs a shared symmetric key for fast data protection. Key exchange is the process by which two parties obtain such a key when they start with no common secret.

A key-exchange protocol has several desirable properties.

- Shared secret: both honest parties compute the same value.
- Secrecy: a passive observer who records all messages cannot compute the value.
- Authentication: each party knows that the value is shared with the intended peer and not with an attacker.
- Freshness: the value is new for each session, so old recordings cannot be replayed.
- Forward secrecy: compromise of long-term private keys does not reveal past session keys.

Different mechanisms provide different subsets of these properties. Plain Diffie-Hellman provides the first two. Authentication must be added separately, and forward secrecy depends on whether long-term or ephemeral keys are used.

## Three ways to establish a shared secret

It is useful to distinguish three related but different approaches.

In key transport, one party generates a secret and encrypts it to the other party's public key. RSA key transport works this way: the client generates a premaster secret, encrypts it with the server's RSA public key, and the server decrypts it. This is simple but gives no forward secrecy with a static server key, and TLS 1.3 removed it. See [[Public-Key-Encryption]].

In key agreement, both parties contribute to the final secret. Diffie-Hellman is the classic example: neither party can choose the result alone, and both must participate. See [[Diffie-Hellman-Key-Exchange]].

In key encapsulation, one party generates a random secret and encapsulates it to the other party's public key, producing a ciphertext that only the private-key holder can decapsulate. The result is then used as a shared secret. This is the modern preferred pattern and is used by RSA-KEM and by the post-quantum ML-KEM. See [[Key-Encapsulation]].

| Approach | Who chooses the secret | Forward secrecy with static keys | Example |
|---|---|---|---|
| Key transport | Sender alone | No | RSA key transport in TLS 1.2 |
| Key agreement | Both parties | Yes with ephemeral exponents | ECDHE in TLS 1.3 |
| Key encapsulation | Initiator generates and encapsulates | Depends on key lifetime | ML-KEM, RSA-KEM |

## Diffie-Hellman in outline

Diffie-Hellman works in a cyclic group. Let $p$ be a large prime and $g$ a generator of a suitable subgroup modulo $p$. Alice chooses a secret random exponent $a$ and computes

$$
A = g^a \bmod p.
$$

Bob chooses a secret random exponent $b$ and computes

$$
B = g^b \bmod p.
$$

They exchange $A$ and $B$ over the open channel. Alice computes

$$
K = B^a \bmod p = (g^b)^a \bmod p = g^{ab} \bmod p,
$$

and Bob computes

$$
K = A^b \bmod p = (g^a)^b \bmod p = g^{ab} \bmod p.
$$

Both arrive at the same value. An observer sees $g$, $p$, $A$, and $B$, but computing $g^{ab}$ from those values is the computational Diffie-Hellman problem, believed to be hard for well-chosen parameters. See [[Discrete-Logarithm-Problem]] and [[Finite-Field-Diffie-Hellman]].

The elliptic-curve version replaces modular exponentiation with scalar multiplication on a curve. Alice chooses $a$ and publishes $A = aG$, Bob chooses $b$ and publishes $B = bG$, and both compute the shared point $abG$. Because the elliptic-curve discrete logarithm problem is harder per bit, keys are much smaller: a 256-bit curve gives roughly the security of a 3072-bit finite-field Diffie-Hellman group. See [[Elliptic-Curve-Diffie-Hellman]] and [[X25519]].

The following diagram shows the message flow and where the shared secret comes from.

```mermaid
sequenceDiagram
    participant Alice
    participant Bob
    Alice->>Alice: Choose random secret a
    Alice->>Bob: Send public value A equals g to the power a
    Bob->>Bob: Choose random secret b
    Bob->>Alice: Send public value B equals g to the power b
    Alice->>Alice: Compute K equals B to the power a
    Bob->>Bob: Compute K equals A to the power b
    Note over Alice,Bob: Both hold the same shared secret K
```

## The man-in-the-middle problem

Plain Diffie-Hellman provides secrecy against a passive eavesdropper but not authentication. An active attacker can intercept the exchange and run two separate key agreements: one with Alice and one with Bob. Alice believes she shares a key with Bob, and Bob believes he shares a key with Alice, but in fact the attacker holds both keys and can read and modify all traffic. This is the man-in-the-middle attack on Diffie-Hellman. See [[Man-in-the-Middle-DH]].

Authentication is added by tying the exchanged values to identities. Common approaches include:

- Signing the Diffie-Hellman public values with a long-term signing key, as in TLS 1.3's CertificateVerify message. The verifier checks the signature against a certificate chain.
- Using a password-authenticated key exchange, where a shared low-entropy password authenticates the session.
- Using pre-shared keys known to both parties.
- Using certificate-based authentication in both directions for mutual TLS.

See [[Authenticated-Key-Exchange]] and [[Certificate-Authorities]]. A key exchange without authentication should be treated as incomplete for any real deployment.

## Ephemeral keys and forward secrecy

If Alice and Bob reuse long-term Diffie-Hellman private exponents for many sessions, then stealing one exponent reveals all shared secrets derived from it. Ephemeral key exchange generates a fresh exponent for every session and discards it afterwards. Even if a long-term signing key is stolen later, recorded sessions cannot be decrypted because the ephemeral exponents are gone. This property is forward secrecy. See [[Forward-Secrecy-DH]] and [[Forward-Secrecy-DH]].

TLS 1.3 uses ephemeral Elliptic Curve Diffie-Hellman, abbreviated ECDHE, as a standard key-exchange mode. The server signs the transcript including its ephemeral public share, so the exchange is both authenticated and forward secret. Static RSA key transport, used in older TLS versions, was removed from TLS 1.3 partly because it lacks forward secrecy.

## From shared secret to session keys

The raw output of a key exchange is not used directly as an encryption key. It may be biased, too short, or unsuitable for the cipher. A key derivation function, or KDF, expands it into one or more session keys with the desired lengths and properties. TLS 1.3 uses HKDF for this purpose. See [[HKDF]] and [[Key-Derivation-Functions]].

A well-designed KDF also mixes in context such as protocol version, identities, and the transcript of the handshake. This prevents a key from being reused in a different context and ensures that both parties derive the same keys only if they saw the same messages. Authentication of the transcript is what detects tampering during the exchange.

## A library example with X25519

X25519 is a modern elliptic-curve Diffie-Hellman function designed for correctness, speed, and resistance to implementation mistakes. The following example performs an unauthenticated exchange. It is educational: without authentication it is vulnerable to a man-in-the-middle attack.

```python
from cryptography.hazmat.primitives.asymmetric.x25519 import X25519PrivateKey
from cryptography.hazmat.primitives import serialization

alice_private = X25519PrivateKey.generate()
bob_private = X25519PrivateKey.generate()
alice_public = alice_private.public_key()
bob_public = bob_private.public_key()

shared_alice = alice_private.exchange(bob_public)
shared_bob = bob_private.exchange(alice_public)

print("shared secrets match:", shared_alice == shared_bob)
print("shared secret length:", len(shared_alice), "octets")

wire_format = alice_public.public_bytes(
    encoding=serialization.Encoding.Raw,
    format=serialization.PublicFormat.Raw,
)
print("public key length:", len(wire_format), "octets")
```

Objective: show that two independently generated X25519 keys derive the same 32-octet shared secret.

Dependencies: Python 3.11 or later with `pip install cryptography`.

Important parts: `generate()` uses secure randomness. `exchange()` performs the scalar multiplication and returns a 32-octet value. The public bytes are 32 octets in raw form, much smaller than RSA or finite-field Diffie-Hellman values.

Expected output: the shared secrets match and are 32 octets long; the public key is 32 octets long.

Common errors: using a raw secret as an AES key without a KDF, forgetting to authenticate the exchange, and reusing ephemeral keys across sessions.

Security properties: X25519 provides strong confidentiality against passive attackers and is hard to misuse compared with generic curve implementations. Production limitations: this snippet has no authentication, no transcript binding, and no KDF, so it must not be used as a complete protocol.

## Parameter selection and attacks

Not all groups are safe. Finite-field Diffie-Hellman requires a prime $p$ where $p-1$ has a large prime factor, otherwise the discrete logarithm problem can be solved by the Pohlig-Hellman algorithm. Small subgroups and poorly chosen generators enable attacks that leak bits of the secret exponent. Historically, many systems reused a small set of 1024-bit primes, which made precomputation attacks feasible against all of them at once; the Logjam attack exploited this. See [[Weak-DH-Parameter-Attacks]].

Elliptic-curve systems require a curve with a large prime-order subgroup, no known special structure, and a large embedding degree. Standard curves such as NIST P-256 and Curve25519 were designed with published criteria. Custom curves should be avoided. See [[Curve-Parameters]] and [[Curve25519]].

## Key exchange in protocols

Key exchange is a building block, not a complete protocol. TLS 1.3 combines ephemeral key shares, certificates, signatures, HKDF, and authenticated encryption into a handshake whose messages are bound together by a transcript hash. IPsec uses IKEv2, which performs a Diffie-Hellman exchange inside authenticated messages. Secure messaging applications use extended Diffie-Hellman constructions such as the Double Ratchet to obtain forward secrecy over long-lived conversations. See [[TLS-Handshake]], [[IKEv2]], and Module 5.

## Summary

Key exchange produces a shared secret over an insecure channel. Diffie-Hellman and ECDH derive it from contributions by both parties, while key transport and key encapsulation take different approaches. Plain Diffie-Hellman lacks authentication and is vulnerable to man-in-the-middle attacks, so real protocols sign the exchange or use certificates. Ephemeral exponents provide forward secrecy, and a KDF turns the raw secret into usable session keys. The next note focuses on key encapsulation as a distinct pattern.

## References

- [New Directions in Cryptography](https://ieeexplore.ieee.org/document/1055638) — Whitfield Diffie and Martin Hellman, IEEE Transactions on Information Theory, 22(6), 1976. Accessed 2026-11-24.
- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — E. Rescorla, IETF, 2018. Accessed 2026-11-24.
- [RFC 7748: Elliptic Curves for Security](https://www.rfc-editor.org/rfc/rfc7748) — A. Langley et al., IETF, 2016. Accessed 2026-11-24.
- [NIST SP 800-56A Revision 3: Pair-Wise Key-Establishment Using Discrete Logarithm Cryptography](https://csrc.nist.gov/pubs/sp/800/56/a/r3/final) — Elaine Barker et al., NIST, 2018. Accessed 2026-11-24.
- [NIST SP 800-56B Revision 2: Pair-Wise Key-Establishment Using Integer Factorization Cryptography](https://csrc.nist.gov/pubs/sp/800/56/b/r2/final) — Elaine Barker et al., NIST, 2019. Accessed 2026-11-24.
- [Python cryptography documentation: X25519](https://cryptography.io/en/latest/hazmat/primitives/asymmetric/x25519/) — Python Cryptographic Authority, current. Accessed 2026-11-24.
