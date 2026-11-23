---
title: Authenticated Key Exchange
aliases:
  - AKE
  - Authenticated key agreement
tags:
  - cryptography
  - key-exchange
  - authentication
  - protocols
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Authenticated Key Exchange

> [!info]+ Key idea
>
> An authenticated key exchange (AKE) combines a key-agreement protocol such as Diffie-Hellman with a mechanism that proves the identities of the parties. Without authentication, DH is vulnerable to a man-in-the-middle attack; with signatures or MACs over the exchange, the shared secret is guaranteed to be shared with the intended peer.

## Introduction

[[Diffie-Hellman-Key-Exchange]] solves the problem of creating a shared secret over a public channel, but it does not solve the problem of knowing with whom you are sharing it. [[Man-in-the-Middle-DH]] showed that an active attacker can substitute public values and establish separate secrets with each victim. The fix is to bind the public values to identities, turning an unauthenticated exchange into an authenticated key exchange, abbreviated AKE.

An AKE is one of the most important constructions in practical cryptography. Every secure communication protocol that establishes session keys relies on one: TLS 1.3, SSH, IPsec/IKEv2, Signal, and WireGuard all implement some form of authenticated key exchange. Understanding AKE means understanding how DH, digital signatures, MACs, and certificates fit together.

This note explains what authentication must cover, surveys the main AKE constructions (signed Diffie-Hellman, station-to-station, SIGMA, MQV, and PSK-based methods), describes how TLS 1.3 does it, and lists the security properties that a sound AKE must satisfy.

## What must be authenticated

Authentication in an AKE means proving that the public value came from a specific identity and that it belongs to this particular session. Three things must be bound together:

- The identity of the sender (for example, a domain name or a user identifier).
- The sender's public value $A = g^a \bmod p$ or $Q_A = d_A G$.
- The context of the exchange, including the other party's public value, the protocol version, and any nonces, so that a value cannot be replayed in a different session.

If a signature covers only the public value $A$ and not the rest of the transcript, an attacker might replay a signed $A$ from an old session in a new one. If it covers only the identity and not $A$, the attacker can substitute $A$. Correct AKE designs sign or MAC the whole transcript, or at least all values that matter.

## Signed Diffie-Hellman

The simplest AKE adds a digital signature to the basic DH exchange. Suppose Alice has a long-term signing key pair $(sk_A, pk_A)$ and Bob has $(sk_B, pk_B)$. The protocol runs as follows.

1. Alice generates ephemeral $a$, computes $A = g^a \bmod p$, signs the value (ideally with context) to get $\sigma_A = \text{Sign}_{sk_A}(A)$, and sends $A$ and $\sigma_A$.
2. Bob generates ephemeral $b$, computes $B = g^b \bmod p$, signs $\sigma_B = \text{Sign}_{sk_B}(B)$, and sends $B$ and $\sigma_B$.
3. Each party verifies the other's signature using the trusted public key, then computes the shared secret $K = g^{ab} \bmod p$.

Mallory cannot substitute her own value $M$ because she cannot produce a valid signature under Alice's or Bob's private key. The attack of [[Man-in-the-Middle-DH]] fails at the verification step.

The public keys $pk_A$ and $pk_B$ must be trusted. In practice they are distributed through a public-key infrastructure ([[Public-Key-Infrastructure]]) and certificates ([[Public-Key-Certificates]]). If the verifier does not check the certificate chain correctly, an attacker can present their own key and sign with it, a failure known as certificate validation failure.

Signed DH can use any secure signature algorithm, such as RSA-PSS ([[RSA-PSS]]), ECDSA ([[ECDSA]]), or EdDSA ([[EdDSA]]).

## Station-to-Station and SIGMA

Signed DH as described above has a subtle issue: it does not give key confirmation. Alice knows she sent $A$ to someone who can sign with Bob's key, but she does not know that Bob actually computed the shared secret, because the signature covers $B$ but not the derived key.

The Station-to-Station (STS) protocol, by Diffie, van Oorschot, and Wiener, adds key confirmation by having each party send a MAC computed with the shared secret over the signed public values. The MAC proves that the sender derived the same $K$.

SIGMA (SIGn-and-MAc) is a family of AKE protocols that generalizes this idea. In SIGMA, one party signs a transcript that includes the DH public values, and then both parties exchange MACs computed from the shared key over the transcript. This provides both authentication (from the signature) and key confirmation (from the MAC). TLS 1.3 uses an AKE closely related to SIGMA: the server signs a transcript containing its key share, and both parties exchange `Finished` messages that are MACs over the whole handshake using keys derived from the DH secret.

## PSK-based authentication

When both parties already share a secret, for example a password or a pre-shared key, authentication can use MACs instead of signatures. The shared secret is used to compute a MAC over the public values and the transcript. This is cheaper than signature verification and avoids needing a PKI.

Pre-shared key (PSK) authentication is common in constrained environments and in session resumption. TLS 1.3 supports PSK-based handshakes, including combinations of PSK and (EC)DHE that give both authentication and forward secrecy. The risk is that a weak PSK (for example, one derived from a human-chosen password) can be guessed offline if an attacker records the exchange. Protocols such as PAKE (password-authenticated key exchange) are designed to make such guessing hard.

## MQV and implicit authentication

Not all AKEs use explicit signatures. MQV (Menezes-Qu-Vanstone) and its elliptic-curve variant ECMQV use a combination of static and ephemeral keys so that the shared secret itself implicitly authenticates the parties: only the party holding the claimed static private key can compute the correct key. This avoids sending separate signatures. MQV requires careful validation and has been the subject of many attacks against flawed variants, so it is less commonly deployed than signed DH. HMQV and OAKE are improved constructions with stronger proofs.

## How TLS 1.3 authenticates key exchange

TLS 1.3 (RFC 8446) uses ephemeral elliptic-curve Diffie-Hellman, almost always ECDHE with X25519 or P-256, together with certificate-based signatures. The relevant steps are:

1. The client sends a `ClientHello` containing a random nonce and a `key_share` extension with its ephemeral public value.
2. The server sends a `ServerHello` with its own nonce and key share, then a `Certificate` message and a `CertificateVerify` message. The `CertificateVerify` contains a signature over a hash of the transcript up to that point, made with the private key corresponding to the certificate. This binds the server's identity to its ephemeral key share.
3. Both parties compute the ECDHE shared secret and derive handshake keys with HKDF.
4. Both send `Finished` messages, which are MACs over the entire handshake using a key derived from the shared secret. This gives key confirmation and detects any tampering.

Because the signature covers the transcript including the server's key share, an attacker cannot substitute a different share without invalidating the signature. Because the `Finished` messages cover the full transcript, any modification by an attacker is detected. TLS 1.3 therefore resists the man-in-the-middle attack described in [[Man-in-the-Middle-DH]], provided certificate validation is done correctly.

The handshake is documented in detail in `05-Cryptographic-Protocols/TLS-Handshake.md`.

## A diagram of signed DH with key confirmation

The diagram below shows the essential messages of a signed AKE with key confirmation. Note that the signature covers the public value and that the confirmation MAC covers the shared secret.

```mermaid
sequenceDiagram
    participant Alice
    participant Bob
    Alice->>Bob: A = g^a mod p, signature over A and context
    Bob->>Alice: B = g^b mod p, signature over B and context
    Note over Bob: verify Alice signature and compute K = A^b mod p
    Note over Alice: verify Bob signature and compute K = B^a mod p
    Alice->>Bob: MAC over transcript using key derived from K
    Bob->>Alice: MAC over transcript using key derived from K
    Note over Alice, Bob: both confirmed same K with authenticated peer
```

The first two messages provide authentication. The two MAC messages provide key confirmation. The final note states the achieved property.

## Security properties of a sound AKE

A rigorous AKE analysis considers several properties.

Mutual authentication: both parties are assured of the other's identity. Some protocols provide only server authentication, as in a typical HTTPS connection with an unauthenticated client.

Key secrecy: the session key is unknown to anyone except the legitimate parties.

Forward secrecy: long-term key compromise does not reveal past session keys; requires ephemeral DH. See [[Forward-Secrecy-DH]].

Known-key security: revealing one session key does not reveal others.

Key confirmation: each party knows the other holds the same key.

Key-compromise impersonation resistance: compromise of Alice's long-term key does not let an attacker impersonate Bob to Alice.

Replay protection: nonces and transcript hashes prevent old messages from being reused.

Formal security models such as Bellare-Rogaway and Canetti-Krawczyk are used to prove AKE protocols secure under these properties.

## Worked example with a signature

To see the authentication step concretely, revisit the numerical example from [[Man-in-the-Middle-DH]]. There Alice sends $A = 8$ and an attacker substitutes $M = 11$. If Alice signs her value, she sends

$$\sigma_A = \text{Sign}_{sk_A}(8 \parallel \text{context}).$$

Bob verifies $\sigma_A$ using Alice's trusted public key $pk_A$. If Mallory sends $M = 11$ with her own signature $\sigma_M = \text{Sign}_{sk_M}(11)$, Bob's verification with $pk_A$ fails, because $\sigma_M$ is not a valid signature under Alice's key. Bob aborts, and the attack fails. The mathematics of DH is unchanged; only the authentication step differs.

We do not give a full numeric signature here because that would duplicate [[RSA-PSS]] and [[ECDSA]]; the point is the binding of identity to public value.

## Common mistakes

Signing only the public value without the transcript enables replay. Verifying a certificate without checking its chain and hostname enables rogue-key attacks. Omitting key confirmation allows an attacker to make one party believe a session exists while the other derives a different key. Reusing ephemeral keys removes forward secrecy. Using a weak MAC or a short signature reduces the authentication strength. Accepting invalid public points opens invalid-curve attacks; see [[ECC-Security-Considerations]].

## Security models for AKE

Formal analysis of AKE protocols uses security models that define what the adversary can do and what it means to break the protocol. The Bellare-Rogaway model and the Canetti-Krawczyk model are the best known.

In these models, the adversary controls the network and can ask the protocol participants to start sessions, deliver messages, and reveal certain secrets. The goal is to distinguish a real session key from a random value. A protocol is secure if no efficient adversary can do so with non-negligible advantage.

Queries in the model typically include:

- Send: the adversary delivers a message to a party, causing the party to respond according to the protocol.
- Reveal: the adversary learns the session key of a completed session.
- Corrupt: the adversary learns the long-term private key of a party.
- Test: the adversary is given either the real key of a fresh session or a random key and must decide which.

The notion of freshness determines which sessions may be tested. A session is fresh if neither it nor a matching session has had its key revealed, and if the long-term key of the participant was not corrupted before the session completed. This formalizes forward secrecy: if corruption happens after the session, the session is still fresh and its key must remain indistinguishable from random.

Different models capture additional properties. Extended models consider compromise of session state, which is relevant to protocols with ephemeral key leakage. Key-compromise impersonation resistance is modelled by allowing corruption of one party and asking the adversary to impersonate another to that party.

Proving an AKE secure in such a model is difficult but valuable. TLS 1.3's key exchange has been analyzed in several formal frameworks, which increases confidence in its design.

## Certificate-based authentication details

Certificate-based AKE relies on a public-key infrastructure. Each party holds a private key and a certificate that binds its identity to the corresponding public key. Verification involves:

1. Building a chain from the peer's certificate to a trusted root.
2. Checking signatures on every link.
3. Checking validity dates and revocation status.
4. Checking that the identity in the certificate matches the expected peer, for example the hostname in TLS.
5. Checking key usage extensions to confirm the key is allowed for signing.

Only after these checks is the peer's public key trusted enough to verify the signature over the key exchange. Skipping any step creates an opening for an attacker. In particular, verifying the chain but not the hostname allows any valid certificate to impersonate any site.

Mutual authentication requires both parties to present certificates. This is common in machine-to-machine settings and in mutual TLS; see `05-Cryptographic-Protocols/Mutual-TLS.md`. In ordinary HTTPS, only the server authenticates, and the client is authenticated later at the application layer if needed.

## Authentication without PKI

Not every system has a certificate authority. Alternatives include:

- Raw public keys: the peer's public key is configured directly. This is used in some IoT and VPN deployments.
- Web of trust: users sign each other's keys, as in OpenPGP. See `05-Cryptographic-Protocols/OpenPGP.md`.
- Trust on first use: the first key seen is pinned, and changes trigger a warning. SSH uses this model by default; see `05-Cryptographic-Protocols/SSH.md`.
- Pre-shared keys: a symmetric secret configured in advance, used to MAC the exchange.
- Password-authenticated key exchange: a low-entropy password is used in a protocol designed to resist offline guessing.

Each model has different trust assumptions and operational costs, but all of them solve the same fundamental problem: giving the recipient of a public value a reason to believe it came from the intended peer.

## Key compromise impersonation

A subtle property of AKE protocols is key-compromise impersonation resistance. If an attacker steals Alice's long-term private key, can they impersonate Bob to Alice? An attacker holding Alice's key can certainly impersonate Alice to Bob, but that is expected. The stronger concern is using Alice's compromised key to convince Alice that she is talking to Bob.

Some protocols fail this property. In a simple signed DH where Alice signs her ephemeral value and Bob signs his, an attacker with Alice's key can start a session with Alice, sign a value using Alice's key, and claim to be Bob. Alice verifies the signature with what she believes is Bob's key, but if the attacker has also substituted Bob's public key or if the keys are not properly separated, the deception succeeds.

Resistance is achieved by designing the exchange so that a signature must be made with the claimed peer's key over a transcript that includes the verifier's fresh contribution. Key separation between signing and agreement also helps.

## Authentication with KEMs

Key encapsulation mechanisms can provide implicit authentication. If Alice encapsulates a secret to Bob's public key, only Bob can decapsulate it. If the encapsulations are bound to the session transcript, the resulting shared secret proves that the party who decapsulated holds Bob's private key.

This idea underlies many post-quantum AKE designs, because post-quantum KEMs can replace the DH exchange while retaining authentication through the KEM's public key. Hybrid designs combine an ephemeral classical DH with a post-quantum KEM, deriving the session key from both. See [[Hybrid-Post-Quantum-Key-Exchange]].

The security of KEM-based AKE depends on the KEM's chosen-ciphertext security and on careful construction of the key schedule. Naively combining a KEM with a signature can be vulnerable to attacks where an attacker modifies the ciphertext and observes the result, so protocols use established constructions.

## Practical AKE checklist

When reviewing an AKE design, ask the following questions.

Does every public value belong to this session? Look for nonces and transcript hashes that prevent replay.

Are the signed or MACed values bound to the peer identity? Check that certificates or public keys are validated against the expected identity.

Is there key confirmation? Look for a final MAC over the entire handshake.

Is the agreement ephemeral? Check that long-term keys are not used to derive the session secret directly.

Are the keys used for signing and agreement distinct? Reusing one key for both roles is a design flaw.

Are received points or values validated? Check for curve-membership and subgroup validation.

Does the construction have a formal analysis? Well-studied protocols are safer than novel ones.

These questions cover the failures seen in real protocols. A design that answers all of them positively is likely to be sound, though formal analysis is still the gold standard.

## References

- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — IETF, August 2018. Accessed 2026-11-24.
- [NIST SP 800-56A Rev. 3: Pair-Wise Key-Establishment Schemes Using Discrete Logarithm Cryptography](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-56Ar3.pdf) — NIST, April 2018. Accessed 2026-11-24.
- [Authentication and Authenticated Key Exchanges](https://doi.org/10.1007/BF00191356) — Whitfield Diffie, Paul C. van Oorschot, Michael J. Wiener, Designs, Codes and Cryptography, Vol. 2, 1992. Accessed 2026-11-24.
- [SIGMA: The SIGn-and-MAc Approach to Authenticated Diffie-Hellman and Its Use in the IKE Protocols](https://doi.org/10.1007/3-540-45682-1_23) — Hugo Krawczyk, CRYPTO 2003, Springer, 2003. Accessed 2026-11-24.
- [HMQV: A High-Performance Secure Diffie-Hellman Protocol](https://doi.org/10.1007/11535218_33) — Hugo Krawczyk, CRYPTO 2005, Springer, 2005. Accessed 2026-11-24.
- [RFC 4253: The Secure Shell (SSH) Transport Layer Protocol](https://www.rfc-editor.org/rfc/rfc4253) — IETF, January 2006. Accessed 2026-11-24.
