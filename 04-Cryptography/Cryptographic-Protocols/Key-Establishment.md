---
title: Key Establishment
aliases:
  - Key Agreement
  - Shared Secret Establishment
tags:
  - cryptography
  - protocols
  - key-exchange
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Key Establishment

> [!info]+ Key idea
>
> Key establishment is the process by which two parties obtain a shared secret. The cryptographic method matters less than the binding between the secret and the identities of the parties, because an unauthenticated exchange of shares gives an attacker a free man-in-the-middle opportunity.

---

> [!note]+ Standards status
>
> TLS 1.3 was originally specified in RFC 8446 (August 2018). The current specification is RFC 9846 (July 2026), a backward-compatible minor update that keeps the version number 1.3 and obsoletes RFC 8446. Among other clarifications, RFC 9846 forbids reusing key shares between connections, forbids negotiating TLS 1.0 and TLS 1.1, makes a key update before the usage limit a MUST, limits the number of KeyUpdate messages, adds the general_error alert, and replaces the term master secret with main secret. Section numbers quoted from RFC 8446 correspond to the same material in RFC 9846.

## 1. Three Ways to Establish a Key

Protocols use three broad mechanisms.

- Key transport: one party generates a secret and encrypts it for the other using a public key or a wrapping key. RSA key transport in TLS 1.2 is the classic example.
- Key agreement: both parties contribute inputs and compute the same secret, typically with Diffie-Hellman or elliptic-curve Diffie-Hellman. Neither side alone chooses the result.
- Key encapsulation: one party generates a random secret and encapsulates it with the other's public key. This is the post-quantum pattern used by KEMs such as ML-KEM; see [[Key-Encapsulation]] and [[ML-KEM]].

TLS 1.3 permits (EC)DHE, PSK-only, and PSK with (EC)DHE. Static RSA and static DH key transport were removed because they do not provide forward secrecy. See [[Perfect-Forward-Secrecy-TLS]].

---

## 2. Diffie-Hellman as a Building Block

Diffie-Hellman lets two parties derive $K = g^{ab} \bmod p$ without sending $a$ or $b$. Its elliptic-curve version, [[X25519]], uses scalar multiplication on Curve25519 and is the dominant choice in TLS 1.3.

The mathematics gives secrecy against a passive observer, assuming the discrete logarithm problem is hard. It gives nothing against an active attacker. The missing ingredient is authentication of the shares.

The standard fix is to sign the transcript containing the shares. TLS 1.3 uses the CertificateVerify message: the server signs a structure containing a context string and the transcript hash, which includes both Hello messages and therefore both key shares. The client verifies that signature with the public key from the validated certificate. See [[Certificate-Verification]].

In PSK mode, possession of the PSK authenticates the handshake implicitly. The binder in the pre_shared_key extension is a MAC over the ClientHello computed with a key derived from the PSK, so an attacker who does not know the PSK cannot produce a valid binder. See [[PSK]].

---

## 3. What Must Be Authenticated

Key establishment must bind at least four things.

- The identity of each participant.
- The key shares or encapsulated ciphertexts contributed by each participant.
- The negotiated algorithms and parameters.
- The fact that all of the above belong to this particular execution.

Failing to bind any one of them opens an attack.

- If identity is not bound, the attacker substitutes its own share.
- If shares are not bound, the attacker mixes shares from different connections.
- If parameters are not bound, the attacker negotiates a weaker algorithm.
- If the execution is not bound, the attacker replays an old handshake.

TLS 1.3 handles all four with a single mechanism: the transcript hash. Every security-relevant value appears in the handshake messages, and the hash of those messages is included in the key derivation, the CertificateVerify signature, and the Finished MAC.

---

## 4. The Key Schedule as a Combiner

TLS 1.3 combines PSK and (EC)DHE inputs using HKDF-Extract, so that either input alone still provides security if the other is weak or absent.

$$
\text{Early Secret} = \text{HKDF-Extract}(0, \text{PSK})
$$

$$
\text{Handshake Secret} =
\text{HKDF-Extract}(\text{Derive-Secret}(\text{Early Secret}, \text{''derived''}, ''), \text{(EC)DHE})
$$

If no PSK is used, a zero string of Hash.length bytes is substituted and the early secret is still well defined. If no DHE is used, a zero string is substituted at the second extract. This elegant construction lets one schedule support three key exchange modes.

The resulting handshake secret is then expanded into directional handshake traffic secrets. The master secret, derived after another extract with a zero input, produces application traffic secrets, exporter material, and the resumption master secret. Full details are in [[HKDF-in-TLS]].

> [!note+] Hybrid key exchange
>
> A hybrid design combines a classical ECDH share with a post-quantum KEM so that the connection remains secure if either component is broken. This is an active area of IETF work and deployment. Treat specific hybrid groups as evolving and check current registries rather than assuming a fixed standard.

---

## 5. Man-in-the-Middle and Unknown Key Share Attacks

An unknown key share attack is subtler than ordinary impersonation. The victim ends up sharing a key with the attacker while believing it shares that key with an honest party. Even if the honest party is not directly impersonated, the confusion can be exploited.

A classic defense is to include both parties' identities in the key confirmation data. If Alice computes a MAC over the key and the string "Alice and Bob", Bob cannot later claim the key was shared with someone else. TLS achieves this through the combination of certificate-based identity, role-specific context strings in CertificateVerify, and the Finished MAC over the transcript.

Implementation defenses also matter. A client must verify that the certificate is valid for the hostname it requested, not merely for some hostname. A server must not accept a key share in a group it did not offer. A party must reject a key share identical to its own.

---

## 6. Key Confirmation

Agreement is not confirmation. After a key exchange, each party computes a secret, but neither knows whether the other computed the same value until they exchange proof. Key confirmation is usually the last handshake step.

In TLS 1.3, the Finished message contains:

$$
\text{verify\_data} = \text{HMAC}(\text{finished\_key},
\text{Transcript-Hash}(\text{Handshake Context}))
$$

with

$$
\text{finished\_key} =
\text{HKDF-Expand-Label}(\text{base\_key}, \text{''finished''}, '', \text{Hash.length})
$$

If either party derived a different secret or saw a different transcript, the MAC values differ and the handshake fails. Because the Finished message is itself protected with handshake traffic keys, an attacker cannot modify it without detection either. See [[Finished-Messages]].

---

## 7. Comparing Methods

| Method | Forward secrecy | Authentication source | Cost | TLS 1.3 status |
|---|---|---|---|---|
| Static RSA transport | No | Server certificate | Low server cost | Removed |
| Static DH | No | Certificate plus DH key | Moderate | Removed |
| Ephemeral DH with signature | Yes | Signature over transcript | Moderate | Primary certificate mode |
| PSK only | No | Shared secret and binder | Very low | Allowed |
| PSK with (EC)DHE | Yes | PSK binder plus fresh DHE | Low to moderate | Recommended for resumption |
| KEM encapsulation | Depends on KEM | Public key wrapping | Low | Used in hybrid experiments |

---

## 8. A Practical X25519 Exchange

The following educational code shows the mathematics of an ephemeral exchange using the `cryptography` library. It does not include authentication and must never be used to derive real traffic keys.

```python
from cryptography.hazmat.primitives.asymmetric.x25519 import X25519PrivateKey
from cryptography.hazmat.primitives import serialization

alice_private = X25519PrivateKey.generate()
bob_private = X25519PrivateKey.generate()

alice_public = alice_private.public_key().public_bytes(
    encoding=serialization.Encoding.Raw,
    format=serialization.PublicFormat.Raw,
)
bob_public = bob_private.public_key().public_bytes(
    encoding=serialization.Encoding.Raw,
    format=serialization.PublicFormat.Raw,
)

alice_shared = alice_private.exchange(bob_private.public_key())
bob_shared = bob_private.exchange(alice_private.public_key())
assert alice_shared == bob_shared
```

Objective: show that both sides derive the same 32-byte shared secret while only 32-byte public shares are transmitted. Dependencies: Python 3.11 and `cryptography`. Expected result: the assertion passes. Security properties: X25519 provides about 128 bits of security and constant-time scalar multiplication in well-reviewed libraries. Limitations: the raw exchange is unauthenticated and vulnerable to man-in-the-middle; TLS adds the signature over the transcript. Illustrative code, not executed here.

---

## 9. Summary

Key establishment must produce a shared secret and prove who shares it. Diffie-Hellman provides secrecy against passive observers, signatures or PSK binders provide authentication, and the transcript binds both to a specific conversation. TLS 1.3 combines these in a single HKDF schedule that supports certificate-based exchange, PSK-only resumption, and PSK with ephemeral Diffie-Hellman.

---

## 10. Frequently Asked Questions

What is the difference between key transport and key agreement? In transport, one side chooses the key and sends it; in agreement, both contribute. TLS 1.3 uses agreement plus PSK modes.

Why is unauthenticated Diffie-Hellman insecure? An attacker can substitute shares in both directions and derive two separate keys. See [[Man-in-the-Middle-DH]].

What binds a share to an identity? A signature over the transcript in certificate mode, or a PSK binder in resumption.

Can a KEM be used instead of DH? Yes in principle. RFC 9954 describes an Informational concatenation-based hybrid construction for TLS 1.3.

What is an unknown key share attack? The victim ends up sharing a key with the attacker while believing it shares with an honest party.

Does PSK-only mode provide forward secrecy? No. PSK with ephemeral exchange does.

How does TLS confirm that both sides have the same key? With the Finished MAC over the transcript.

---

## 11. Review Questions

1. Write the X25519 shared secret equation. K = aB = bA = abG.

2. Which transcript range feeds the handshake traffic secrets? ClientHello through ServerHello.

3. What fills the DHE input in PSK-only mode? A zero string of Hash.length bytes.

4. Which message proves server identity in a certificate handshake? CertificateVerify.

5. Why must identities be in key confirmation data? To prevent unknown key share attacks.

---

## 12. Security Analysis

Key establishment is where cryptographic mathematics meets protocol context. The discrete logarithm or lattice problem protects the shared secret from a passive observer; the transcript-bound signature or PSK binder protects it from an active attacker. Neither alone is sufficient.

The most important design rule is that everything affecting the key must be authenticated. Cipher suites, groups, shares, randoms, and identities all enter the transcript hash. If a value were left out, an attacker could change it without affecting the final checks.

Implementation validation is equally important. Shares must be in the offered group, public keys must be validated, and all-zero shared secrets must be rejected. Group downgrade is prevented by authenticating supported_groups. [[Key-Share]] and [[Downgrade-Attacks]] cover these mechanisms in detail.

---

## References

- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — IETF, 2018. Original specification, obsoleted by RFC 9846. Accessed 2026-11-24.
- [RFC 9846: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc9846) — IETF, July 2026. Current specification, backward-compatible minor update of RFC 8446. Accessed 2026-11-24.
- [RFC 7748: Elliptic Curves for Security](https://www.rfc-editor.org/rfc/rfc7748) — IETF, 2016. Accessed 2026-11-24.
- [RFC 5869: HMAC-based Extract-and-Expand Key Derivation Function (HKDF)](https://www.rfc-editor.org/rfc/rfc5869) — IETF, 2010. Accessed 2026-11-24.
- [NIST SP 800-56A Rev. 3: Recommendation for Pair-Wise Key-Establishment Schemes Using Discrete Logarithm Cryptography](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-56Ar3.pdf) — NIST, 2018. Accessed 2026-11-24.
- [Python cryptography documentation](https://cryptography.io/en/latest/) — Python Cryptographic Authority, current. Accessed 2026-11-24.
