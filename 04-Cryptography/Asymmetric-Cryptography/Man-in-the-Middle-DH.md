---
title: Man-in-the-Middle Attack on Diffie-Hellman
aliases:
  - MITM DH
  - Diffie-Hellman man-in-the-middle
tags:
  - cryptography
  - attack-technique
  - key-exchange
  - man-in-the-middle
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Man-in-the-Middle Attack on Diffie-Hellman

> [!info]+ Key idea
>
> Plain, unauthenticated Diffie-Hellman is vulnerable to a man-in-the-middle attack because the public values carry no proof of who sent them. An attacker can establish one shared secret with Alice and a different one with Bob, then relay and read all traffic, unless the exchange is authenticated.

## Introduction

The most important limitation of the basic [[Diffie-Hellman-Key-Exchange]] protocol is that it does not authenticate the parties. Alice receives a value $B$ and assumes it came from Bob. But the protocol provides no way to check that assumption. An active attacker positioned between them can intercept the public values, substitute their own, and end up sharing a separate secret with each victim.

This attack is not a weakness in the discrete logarithm problem or in the arithmetic. It is a protocol-level flaw: the messages are not bound to identities. The attack is possible even when the cryptography is perfect. The defence is authentication, which is the subject of [[Authenticated-Key-Exchange]].

This note walks through the attack step by step, gives a numerical example, shows a diagram, explains the consequences, and surveys detection and mitigation. All discussion is framed around authorized lab environments and defensive understanding, as required by the vault's ethical boundaries. Never perform this attack against systems you do not own or have explicit permission to test.

## Threat model

We assume an attacker named Mallory who can:

- read every message on the channel (passive capability);
- delete, modify, delay, or inject messages (active capability);
- position herself between Alice and Bob, so Alice believes she is talking to Bob and Bob believes he is talking to Alice.

This is the standard "active attacker on the network" model. It applies to public Wi-Fi, hostile routers, compromised infrastructure, and any network where an adversary can intercept traffic.

Crucially, Mallory does not need to solve the discrete logarithm problem. She does not recover Alice's or Bob's private exponents. She simply runs two legitimate DH exchanges, one with each victim, and relays the decrypted-and-re-encrypted traffic.

## The attack step by step

Let the public parameters be a prime $p$ and generator $g$.

1. Alice chooses a secret $a$ and sends her public value $A = g^a \bmod p$.
2. Mallory intercepts $A$. She chooses her own secret $m$ and computes $M = g^m \bmod p$. She sends $M$ to Bob, pretending to be Alice.
3. Bob chooses a secret $b$ and sends his public value $B = g^b \bmod p$.
4. Mallory intercepts $B$. She sends $M$ (her own public value) to Alice, pretending to be Bob.
5. Alice computes $K_A = M^a \bmod p = g^{ma} \bmod p$. She believes this is her secret with Bob. It is actually her secret with Mallory.
6. Bob computes $K_B = M^b \bmod p = g^{mb} \bmod p$. He believes this is his secret with Alice. It is actually his secret with Mallory.
7. Mallory computes both $K_A = A^m \bmod p$ and $K_B = B^m \bmod p$, because she knows $a$'s public value $A$, $b$'s public value $B$, and her own secret $m$.

The result is two separate shared secrets. Alice and Bob think they share one, but each of their keys is known to Mallory. When Alice encrypts a message with $K_A$, Mallory decrypts it, reads or modifies it, and re-encrypts it with $K_B$ for Bob. The same works in the other direction. Neither victim notices anything unusual if Mallory forwards traffic faithfully.

## Worked numerical example

We use the small parameters from [[Diffie-Hellman-Key-Exchange]]: $p = 23$, $g = 5$. Let Alice's secret be $a = 6$ and Bob's secret be $b = 15$. Recall the honest public values would be $A = 8$ and $B = 19$, giving the shared secret $K = 2$.

Now Mallory chooses $m = 9$. Her public value is

$$M = g^m \bmod p = 5^9 \bmod 23 = 11.$$

(From the earlier chain, $5^8 \equiv 16$, so $5^9 \equiv 16 \cdot 5 = 80 \equiv 11 \pmod{23}$.)

Step 1: Alice sends $A = 8$. Mallory intercepts it and sends $M = 11$ to Bob.

Step 2: Bob sends $B = 19$. Mallory intercepts it and sends $M = 11$ to Alice.

Step 3: Alice computes her key.

$$K_A = M^a \bmod p = 11^6 \bmod 23.$$

We compute $11^2 = 121 \equiv 6 \pmod{23}$, $11^4 \equiv 6^2 = 36 \equiv 13 \pmod{23}$, and $11^6 = 11^4 \cdot 11^2 \equiv 13 \cdot 6 = 78 \equiv 9 \pmod{23}$. So $K_A = 9$.

Mallory computes the same: $K_A = A^m = 8^9 \bmod 23$. Checking: $8^2 = 64 \equiv 18$, $8^4 \equiv 18^2 = 324 \equiv 2$, $8^8 \equiv 4$, and $8^9 = 8^8 \cdot 8 \equiv 4 \cdot 8 = 32 \equiv 9 \pmod{23}$. Match.

Step 4: Bob computes his key.

$$K_B = M^b \bmod p = 11^{15} \bmod 23.$$

We compute $11^4 \equiv 13$, $11^8 \equiv 13^2 = 169 \equiv 8 \pmod{23}$, and $11^{15} = 11^8 \cdot 11^4 \cdot 11^2 \cdot 11 \equiv 8 \cdot 13 \cdot 6 \cdot 11 = 6864$. Reducing: $23 \cdot 298 = 6854$, remainder 10. So $K_B = 10$.

Mallory computes the same: $K_B = B^m = 19^9 \bmod 23$. Checking: $19^2 \equiv 16$, $19^4 \equiv 3$, $19^8 \equiv 9$, $19^9 = 19^8 \cdot 19 \equiv 9 \cdot 19 = 171 \equiv 10 \pmod{23}$ (since $23 \cdot 7 = 161$). Match.

Alice uses key 9, Bob uses key 10, and Mallory knows both. The honest secret would have been 2, but neither victim ever obtains it.

> [!warning]+ Toy values are educational only
>
> With $p = 23$ every exponent is trivially recoverable by brute force. Real Diffie-Hellman uses 2048-bit or larger groups or elliptic curves. The attack here does not depend on the small size; it works the same way with strong parameters because it targets the missing authentication, not the mathematics.

## The attack as a diagram

The sequence diagram shows Mallory intercepting and replacing both public values. The two different keys are visible at the bottom.

```mermaid
sequenceDiagram
    participant Alice
    participant Mallory
    participant Bob
    Alice->>Mallory: A = g^a mod p
    Mallory->>Bob: M = g^m mod p pretending to be Alice
    Bob->>Mallory: B = g^b mod p
    Mallory->>Alice: M = g^m mod p pretending to be Bob
    Note over Alice, Mallory: shared key K_A = g^(a*m) mod p
    Note over Mallory, Bob: shared key K_B = g^(b*m) mod p
    Note over Mallory: relays traffic decrypting with K_A and re-encrypting with K_B
```

The diagram makes the core problem clear: Alice's `Note over Alice, Mallory` and Bob's `Note over Mallory, Bob` are different keys. Because Alice has no way to verify that the value she received came from Bob, she accepts Mallory's value $M$.

## Consequences

A successful man-in-the-middle attack on key agreement breaks every security goal that depends on the session key:

- Confidentiality: Mallory reads all plaintext.
- Integrity: Mallory modifies messages before forwarding them.
- Impersonation: each victim believes they are talking to the other.
- Downgrade amplification: if the protocol also negotiates algorithms, Mallory can combine substitution with downgrade attacks.

Because the DH mathematics is sound, the victims see no error. The only way to notice is through an out-of-band check, such as comparing a hash of the shared secret over a trusted channel, or through proper authentication that makes substitution fail.

## Detection

Detecting an active MITM on unauthenticated DH is difficult after the fact. Options include:

- Out-of-band verification: compare a fingerprint of the shared secret or public values over a channel the attacker cannot control, such as reading it aloud or scanning a QR code.
- Transcript checks: in protocols with authentication, any substitution causes signature or MAC verification to fail, which is detectable immediately.
- Anomaly monitoring: unexpected certificate changes, new IP paths, or unusual latency can hint at interception, but these are unreliable signals.
- Certificate transparency and pinning: for TLS-based systems, these make substitution by a rogue certificate harder to hide. See `05-Cryptographic-Protocols/Certificate-Pinning.md`.

## Mitigation through authentication

The fix is not to change the DH arithmetic but to authenticate the public values. The main approaches are:

- Digital signatures: Alice signs her public value $A$ (and the protocol transcript) with a long-term private key whose public key Bob trusts, usually via a certificate. Mallory cannot forge this signature, so her substituted value is rejected. This is how TLS 1.3 and SSH authenticate their key exchanges.
- Pre-shared keys: if Alice and Bob already share a secret, each can MAC their public value. An attacker without the pre-shared key cannot produce a valid MAC.
- KEM-based authentication: a party encrypts part of the exchange under the peer's public key, implicitly proving knowledge of the corresponding private key.
- Certificate-based PKI: a trusted certificate authority binds identities to public keys, so a verifier can check that a signature belongs to the claimed party.

These constructions are examined in detail in [[Authenticated-Key-Exchange]]. The essential rule is: never deploy unauthenticated DH against an active attacker.

A second mitigation is key confirmation. After deriving the shared secret, each party proves knowledge of it by sending a MAC computed from the key over the transcript. Without this, an attacker might still confuse parties about whether the key was derived correctly.

## A note on ethical scope

This note describes the attack so that defenders can understand and prevent it. Any practical demonstration must use an isolated lab: for example, two local virtual machines and a proxy you control, with permission to intercept that traffic. Do not apply these techniques to third-party networks or systems. The vault's ethical boundary in `AGENTS.md` permits only authorized testing.

## Why the mathematics cannot detect the attack

A common misconception is that a stronger group or a larger prime would prevent the man-in-the-middle attack. It would not. In the attack, Mallory never solves a discrete logarithm. She runs two completely legitimate DH exchanges, each with strong parameters and secure randomness. From the perspective of the group arithmetic, nothing is wrong.

The failure is in the binding between a public value and an identity. Alice receives a field element $M$ and has no way to know whether it was produced by Bob or by Mallory. The group does not carry identity information. Authentication must be layered on top, using a signature, a MAC, or a certified key. This is a general lesson: a secure primitive does not automatically give a secure protocol.

The same reasoning applies to key exchange in elliptic curves. X25519, despite its excellent design, is vulnerable to the same substitution attack if the public key share is not authenticated. TLS 1.3 addresses this by signing the transcript, which includes the key share; see [[Authenticated-Key-Exchange]].

## Real-world context

The theoretical attack became a practical concern as public networks grew. Unencrypted wireless networks, hostile ISPs, and compromised routers all give an attacker the position needed to intercept and inject traffic. Tools that perform SSL stripping or intercept TLS with a rogue certificate are direct descendants of this idea.

Several incidents illustrate the importance of authentication failures. Certificate authorities that were compromised issued certificates for major domains, allowing attackers to present valid-looking keys and intercept traffic. In other cases, implementations skipped hostname verification, so any valid certificate was accepted. In both situations, the underlying DH or ECDH was fine, but the identity binding failed.

The response included certificate transparency logs, stricter validation rules, HTTP Strict Transport Security, and certificate pinning in high-security applications. These mechanisms make substitution by an unauthorized party detectable or impossible. See `05-Cryptographic-Protocols/Certificate-Validation-Failures.md` and `05-Cryptographic-Protocols/Certificate-Pinning.md`.

## Defences in depth

A robust system should apply several layers.

Authenticated key exchange is the primary defence. A signature or MAC over the public values and transcript makes substitution fail immediately. The signature must be verified against a trusted key, with a validated certificate chain where PKI is used.

Key confirmation ensures that both parties actually derived the same key. A MAC over the transcript computed with the session key, such as the Finished message in TLS, detects any remaining confusion.

Out-of-band verification gives a human-checkable fallback. Comparing a short authentication string over a different channel, such as speaking it aloud or scanning a QR code, can reveal an attacker even if the PKI is compromised. This is used in some messaging apps for verifying contacts.

Forward secrecy limits the damage if a long-term key is stolen later, though it does not prevent the attack itself. See [[Forward-Secrecy-DH]].

Protocol hardening such as fixed groups, no fallback to export ciphers, and strict mode prevents downgrade attacks that make interception easier.

## Testing authentication in a lab

In an authorized lab, one can demonstrate the attack and its fix with two virtual machines and a local proxy. Set up a small service using plain DH with no authentication, place a proxy that terminates and re-initiates the exchange, and observe that both clients believe they are connected. Then enable signature-based authentication and repeat; the proxy's substituted key share should cause signature verification to fail and the connection to abort.

Such a lab must use only systems you own. The vault's ethical boundary in `AGENTS.md` allows testing in personal virtual machines, isolated networks, and intentionally vulnerable applications only. Never intercept third-party traffic.

Expected observations: in the unauthenticated case, the proxy can read and modify traffic without any warning; in the authenticated case, the connection fails with a signature or certificate error. The comparison makes the role of authentication tangible.

## Variants of the attack

The basic substitution attack has several variants.

Key-share substitution with different groups: if a protocol allows the attacker to influence the group parameters, they can choose a weak group in which the discrete log is easy. TLS 1.2's export cipher suites and negotiable DH groups enabled this class of attack. TLS 1.3 fixed group lists prevent it.

Replay: if public values carry no freshness, an attacker can replay an old legitimate exchange. The victim derives an old key that the attacker may know. Nonces and transcript hashes defeat this.

Reflection: if a protocol is symmetric and the attacker can make a party talk to itself, the attacker may use the victim's own value against it. Proper role separation and transcript binding prevent reflection.

Unknown key-share: an attacker convinces one party that it shares a key with a different identity than it actually does. This can happen if signatures do not bind the public value to the intended peer. The victim may then send data to the wrong party under a key they believe is shared with someone else.

Each variant is a reminder that the arithmetic of DH is only one part of a secure exchange. The protocol around it must specify exactly which values are signed, which identities are bound, and how freshness is ensured.

## Detecting substitution through key confirmation

Authentication prevents substitution, but key confirmation detects a different problem: a party may complete the exchange without the other party having derived the same key. A MAC over the transcript using a key derived from the shared secret provides confirmation. If an attacker tampered with any message, the MACs will not match and the handshake fails.

In TLS 1.3, the Finished messages are keyed with a MAC derived from the handshake secret. They are the last messages of the handshake and cover everything that came before. An attacker who modifies a key share or a signature causes the Finished verification to fail, even if they somehow passed earlier checks.

Key confirmation is not a substitute for authentication. An attacker who can create two valid exchanges can still provide correct confirmation for each. Authentication and confirmation solve complementary problems.

## Summary of the lesson

The man-in-the-middle attack on DH is the clearest illustration of a principle that recurs throughout cryptography: a secure primitive is not a secure protocol. The group arithmetic is sound and the discrete log remains hard, yet the exchange fails completely because messages are not bound to identities.

Every modern key-exchange protocol therefore includes three elements: an ephemeral contribution for freshness and forward secrecy, a signature or MAC for authentication, and a transcript-bound KDF with confirmation messages for integrity. Removing any one of them reintroduces a vulnerability.

## References

- [Diffie and Hellman, New Directions in Cryptography](https://doi.org/10.1109/TIT.1976.1055638) — Whitfield Diffie and Martin Hellman, IEEE Transactions on Information Theory, Vol. 22, No. 6, November 1976. Accessed 2026-11-24.
- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — IETF, August 2018. Accessed 2026-11-24.
- [NIST SP 800-56A Rev. 3: Pair-Wise Key-Establishment Schemes Using Discrete Logarithm Cryptography](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-56Ar3.pdf) — NIST, April 2018. Accessed 2026-11-24.
- [Handbook of Applied Cryptography, Chapter 12: Key Establishment Protocols](https://cacr.uwaterloo.ca/hac/about/chap12.pdf) — Alfred Menezes, Paul van Oorschot, Scott Vanstone, CRC Press, 1996. Accessed 2026-11-24.
- [RFC 4253: The Secure Shell (SSH) Transport Layer Protocol](https://www.rfc-editor.org/rfc/rfc4253) — IETF, January 2006. Accessed 2026-11-24.
- [RFC 4949: Internet Security Glossary, Version 2](https://www.rfc-editor.org/rfc/rfc4949) — IETF, August 2007. Accessed 2026-11-24.
