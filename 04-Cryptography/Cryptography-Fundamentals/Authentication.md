---
title: Authentication
aliases:
  - Authentication in Cryptography
  - Origin Authentication
tags:
  - cryptography
  - fundamentals
  - security-goals
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Authentication

> [!info]+ Key idea
>
> Authentication is the property that a claimed identity or origin is verified. Cryptography provides it through keyed evidence such as MACs and signatures, but the strength of the claim depends on how the key is bound to the identity and how the protocol prevents replay and impersonation.

## What authentication means

Authentication is the process of verifying a claim about identity or origin. In security engineering the term covers two related but distinct cases.

Entity authentication, sometimes called identification, establishes that a communicating party is who they claim to be. Logging in with a password, presenting a certificate in TLS, and unlocking a phone with a fingerprint are examples.

Message authentication, also called data origin authentication, establishes that a message was created by a party holding a particular key. Verifying a MAC tag or a digital signature on a message is an example.

These are different claims. Authenticating a session proves that a party is present and participated in the current exchange. Authenticating a message proves only that someone with the key produced it at some earlier time. A system often needs both; see [[Authentication-Protocols]] and [[Message-Authentication-Codes]].

Authentication is also different from authorisation. Authentication answers "who are you"; authorisation answers "what are you allowed to do." A perfectly authenticated user may still be denied access to a resource. Cryptography contributes mainly to authentication; authorisation is usually a policy decision enforced by the system. See [[Integrity]] for the related goal of detecting modification.

> [!note]+ In this series
>
> The vault has several notes named Authentication in different domains. This note covers the cryptographic mechanisms. Identity and access management treats authentication systems, credential policy and multi-factor design in its own domain.

## Mutual and unilateral authentication

Authentication may be one-way or mutual.

Unilateral authentication means one party verifies the other. In ordinary web browsing, the client authenticates the server using its certificate, while the server may not authenticate the client at all; see [[TLS-1.3]] and [[Mutual-TLS]].

Mutual authentication means both parties verify each other. This is important in protocols where both sides have secrets to protect, such as enterprise VPNs or device-to-device communication. It can be achieved with signatures, with pre-shared keys, or with a challenge-response exchange in both directions; see [[Nonces-and-Challenges]].

The distinction matters because an attacker can exploit a one-way protocol by impersonating the unauthenticated side. If a client sends data to an authenticated server without proving who it is, any observer who knows the server's public key can also send data, and the server has no way to tell who produced it.

## Cryptographic mechanisms for authentication

Several kinds of evidence can support authentication.

A shared secret such as a password is the oldest mechanism. The claimant proves knowledge of the secret without necessarily revealing it; see [[Password-Hashing]] for how such secrets are stored safely.

A message authentication code proves possession of a symmetric key. Only parties holding the key can produce a valid tag; see [[HMAC]]. This gives message authentication but cannot identify which key holder acted, because all holders share the key.

A digital signature proves possession of a private key. Since the private key is unique to one party, a valid signature can support a claim about identity, provided the public key is bound to that identity by a trusted authority; see [[Digital-Signatures]] and [[Public-Key-Infrastructure]].

A challenge-response protocol prevents simple replay. The verifier sends a random challenge, and the claimant computes a response using a key. Because the challenge changes each time, a recorded response from an earlier run is useless; see [[Replay-Protection]] and [[Nonces-and-Challenges]].

Biometrics and hardware tokens are not cryptographic mechanisms by themselves, but they can be combined with them. A token may hold a private key that never leaves the device, and a biometric may unlock local use of that key. Authentication system design belongs to the identity and access management domain.

The following diagram shows a mutual authentication exchange using signatures and nonces.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: ClientHello with random nonce Nc
    S->>C: ServerHello with nonce Ns and certificate
    S->>C: Signature over transcript using server private key
    C->>C: Verify signature with certified public key
    C->>S: Signature over transcript using client private key
    S->>C: Verify client signature with certified public key
    C->>S: Authenticated request under derived session keys
```

The diagram shows why nonces matter. The signature covers a transcript that includes both random values, so the signature is valid only for this particular exchange. An attacker who records the messages cannot replay them because a new exchange will have different nonces and therefore a different transcript; see [[Finished-Messages]] and [[TLS-Handshake]].

## The key-binding problem

Cryptographic authentication proves possession of a key. Turning that into a claim about a person or organisation requires binding the key to an identity. This is the key-binding problem, and it is solved in different ways.

In a small system with pre-provisioned keys, the administrator configures which key belongs to which party. The binding is out of band and trusted by construction.

In a large public system, certificates provide the binding. A certificate authority verifies the identity of a key holder and signs a document containing the public key and the identity. A verifier who trusts the authority can trust the binding; see [[Public-Key-Certificates]] and [[Certificate-Authorities]].

In a decentralised system, a web of trust or a transparency log may provide the binding; see [[OpenPGP]] and [[Certificate-Pinning]].

In all cases, the security of authentication depends on something outside pure cryptography: the correctness of the identity check performed when the key was enrolled. If a certificate authority issues a certificate to an impostor, the mathematics is irrelevant; see [[Certificate-Validation-Failures]].

> [!important]+ Authentication is a chain of trust
>
> It requires secure key generation, secure key storage, a trusted binding between key and identity, a protocol that proves current possession, and replay protection. A failure at any point breaks the claim.

## Password-based authentication

Passwords deserve separate discussion because they are the most common authentication mechanism and the most commonly mishandled.

A password is a low-entropy secret chosen by a user. Storing it in plaintext is unacceptable; storing a fast hash is also unacceptable because an attacker who obtains the store can test billions of guesses per second. The correct approach uses a deliberately slow, salted password-hashing function such as Argon2id, bcrypt or scrypt; see [[Password-Hashing]], [[Argon2]], and [[Salt]].

On the wire, a password must never be sent in the clear. Protocols either use a secure transport such as TLS, or a password-authenticated key exchange that resists offline dictionary attacks; see [[TLS-1.3]]. Password-authenticated key exchange is an advanced protocol topic not covered by a dedicated note in this plan.

A common mistake is to hash a password with a fast hash on the client and send the digest. The digest then becomes the effective password, and an attacker who steals it can replay it directly. This is sometimes called pass-the-hash.

Multi-factor authentication adds a second kind of evidence, such as a one-time code or a hardware token, so that compromise of one factor is insufficient. Cryptographic authenticators such as FIDO2 use a private key that never leaves the device and require a user presence check, an identity-management topic outside this series.

## Authentication versus integrity

The two goals are closely related but not identical.

A MAC provides both message integrity and origin authentication relative to a shared key. If the tag verifies, the message has not changed and was produced by a key holder. But because all holders share the key, it cannot say which one.

A signature provides integrity, origin authentication and non-repudiation, because only one party holds the signing key; see [[Non-Repudiation]].

A hash alone provides neither against an active attacker, because anyone can recompute it; see [[Integrity]].

This is why the phrase "authenticated encryption" is meaningful: the tag proves that the ciphertext was produced by a key holder and has not been modified; see [[AEAD]] and [[Authenticated-Encryption]].

## Attack and failure modes

Authentication systems are attacked both cryptographically and operationally.

Replay attacks resend a valid authentication exchange. Nonces, timestamps and sequence numbers are the defences; see [[Replay-Attacks-Crypto]].

Impersonation uses a stolen or guessed credential. Strong key storage, rate limiting and multi-factor authentication reduce the risk.

Key substitution replaces a legitimate public key with an attacker's key. Validating certificates and checking names and usage fields are the defences; see [[Key-Substitution]] and [[Certificate-Validation-Failures]].

Reflection attacks bounce a challenge back to the party that issued it, so that the honest party unknowingly answers its own challenge. Protocol designs separate roles and include identities in the signed data; see [[Reflection-Attacks-Crypto]].

Downgrade attacks force the use of an older, weaker authentication method. Modern protocols remove obsolete options and authenticate the negotiation transcript; see [[Downgrade-Attacks-Crypto]].

Weak randomness produces predictable nonces or keys, enabling replay or key recovery; see [[Weak-Random-Number-Generation]].

Cross-protocol attacks reuse a signature or key from one context in another. Domain separation and distinct keys prevent this; see [[Cross-Protocol-Attacks]].

> [!warning]+ Never authenticate data without binding context
>
> A signature over a bare value can be replayed in a different protocol or role. Include the protocol version, participant identities, session identifiers and nonces in the signed transcript. TLS 1.3 follows this rule by signing a transcript hash; see [[TLS-Handshake]].

Oops, the callout title has an extra plus sign. Let me fix that in the file after writing. Actually I wrote `> [!warning]+` correctly in the content? Let me check: I wrote `> [!warning]+ Never authenticate...` — yes that's wrong, it should be `> [!warning]+ Never authenticate`. I'll fix after.

## Measuring authentication strength

Authentication strength is expressed both in bits of key strength and in properties of the protocol. A 128-bit MAC key gives roughly 128 bits of resistance to forgery by guessing a tag. A signature's strength depends on the underlying hard problem and the parameter set; see [[Cryptographic-Security-Levels]].

But the effective strength is often limited by the human or operational layer. A 256-bit key protected by a six-digit PIN offers at most about twenty bits against an attacker who can guess the PIN. A strong certificate is worthless if the certificate authority can be tricked into issuing one to the wrong party. Honest statements about authentication strength must therefore describe the whole chain.

## Authentication in protocols

Cryptographic authentication rarely happens in a single message. It is usually part of a protocol in which several values are exchanged and checked. Understanding the protocol-level view prevents a common error: treating a valid MAC or signature as proof of a complete authentication claim.

A typical authenticated key exchange proceeds as follows. Both parties contribute random nonces. They run a key-agreement primitive to obtain a shared secret. They derive traffic keys from that secret together with a hash of the whole message transcript. Each party then sends a verification value computed over the transcript using its authentication key. Only after both verifications succeed do they use the traffic keys. See [[TLS-Handshake]] and [[HKDF-in-TLS]].

This design achieves several properties at once. The nonces guarantee freshness. The key agreement provides a shared secret that no passive observer can compute. The transcript hash binds every negotiation message, so an attacker who changes a cipher suite or a key share invalidates the verification. The signatures or MACs prove possession of the authentication keys. See [[Authenticated-Key-Exchange]] and [[Finished-Messages]].

A simplified version of the reasoning can be written as follows. Let $T$ be the transcript containing both nonces, the public key shares and the negotiation parameters. Each party computes a verification value

$$V = \text{MAC}(k_{\text{auth}}, H(T))$$

Here $k_{\text{auth}}$ is an authentication key, $H$ is a hash function, $T$ is the transcript, and $V$ is the verification value. Because $H(T)$ changes if any message changes, and because an attacker without $k_{\text{auth}}$ cannot compute a valid $V$, the exchange proves both possession and integrity of the negotiation. See [[HMAC]] and [[Hash-Properties]].

> [!important]+ Authenticate the negotiation, not just the data
>
> An attacker who can change the agreed algorithm without detection can force a weak choice. This is why modern protocols sign or MAC the full transcript. See [[Downgrade-Attacks-Crypto]] and [[TLS-1.3]].

## Authentication across different settings

Different environments impose different constraints on authentication.

In a client-server setting with many clients, public-key authentication scales well because the server stores public keys or certificates rather than a shared secret per client; see [[Public-Key-Infrastructure]].

In a constrained device setting, public-key operations may be expensive, so pre-shared symmetric keys are common. The trade-off is that every device must be provisioned with its own key, and compromise of the provisioning system exposes all of them; see [[Cryptographic-Protocols-in-IoT]].

In a group setting, authentication becomes harder because every member must be convinced of every other member's identity. Group key agreement protocols address this; see [[Secure-Group-Communication]].

In a physical setting, proximity can be part of the authentication claim. Distance-bounding protocols use timing measurements to prevent an attacker from relaying a challenge to a legitimate device far away. This is an advanced protocol topic outside the planned scope of this module.

In all settings, the fundamental question remains the same: what evidence does the verifier have that the claimed party, and no one else, produced the response during this specific exchange?

## Common misconceptions

Authentication is a term with many everyday meanings, and a few misconceptions recur in security work.

Encryption is not authentication. A ciphertext encrypted under a key shared by a group proves only that some group member produced it. It does not identify which one, and it does not prove that the message is fresh. See [[Confidentiality]].

A valid signature is not automatically a valid authentication decision. The verifier must check that the public key is the right one, that the certificate is valid, that the signed data has the expected structure, and that the signature is not a replay; see [[Certificate-Validation-Failures]].

A successful login is not proof of identity in the strongest sense. It proves that the caller supplied the expected credential, which may have been stolen, phished or shared. Multi-factor methods raise the bar but do not remove the need for careful system design.

Mutual authentication is not the same as confidentiality. Two parties can prove their identities and then send data in plaintext; the authentication claim remains true while the confidentiality claim fails.

These distinctions matter when reviewing claims. A product that says it authenticates users may be providing password checking over an unencrypted channel. A protocol that signs messages may still be replayable. Asking what evidence is verified, by whom, and for which exchange clears up most ambiguity.

## Summary

Authentication verifies a claimed identity or origin. Entity authentication establishes participation in a current exchange, while message authentication establishes who produced data. MACs, signatures, passwords and challenge-response protocols provide it, but each requires a trusted binding between key and identity, fresh nonces to prevent replay, and careful protocol design to prevent reflection, downgrade and cross-protocol attacks.

The next note, [[Non-Repudiation]], explains which authentication mechanisms can also convince a third party.

## References

- [RFC 4949: Internet Security Glossary, Version 2](https://www.rfc-editor.org/rfc/rfc4949) — Internet Engineering Task Force, 2007. Accessed 2026-11-24.
- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — Internet Engineering Task Force, 2018. Accessed 2026-11-24.
- [RFC 2104: HMAC: Keyed-Hashing for Message Authentication](https://www.rfc-editor.org/rfc/rfc2104) — Internet Engineering Task Force, 1997. Accessed 2026-11-24.
- [RFC 8017: PKCS #1: RSA Cryptography Specifications Version 2.2](https://www.rfc-editor.org/rfc/rfc8017) — Internet Engineering Task Force, 2016. Accessed 2026-11-24.
- [NIST SP 800-63B: Digital Identity Guidelines, Authentication and Authenticator Management](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-63b.pdf) — National Institute of Standards and Technology, 2017. Accessed 2026-11-24.
- [Handbook of Applied Cryptography, Chapter 10](https://cacr.uwaterloo.ca/hac/about/chap10.pdf) — Menezes, van Oorschot and Vanstone, CRC Press, 1996. Accessed 2026-11-24.
