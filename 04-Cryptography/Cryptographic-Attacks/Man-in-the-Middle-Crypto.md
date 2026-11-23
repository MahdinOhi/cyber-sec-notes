---
title: Man-in-the-Middle Attacks in Cryptography
aliases:
  - MITM crypto attack
  - Cryptographic man in the middle
tags:
  - cryptography
  - attacks
  - protocol
  - key-exchange
type: attack-technique
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Man-in-the-Middle Attacks in Cryptography

> [!info]+ Key idea
>
> A man-in-the-middle attack happens when an adversary secretly places itself between two parties who believe they are talking directly to each other. In cryptography the goal is usually to break a key exchange so that the attacker holds separate keys with each victim and can read, inject, or modify traffic while both victims think their channel is private and authenticated.

> [!note]+ Attack class
>
> This is a protocol and authentication failure, not a mathematical break of the underlying cipher. Strong encryption does not help if the key was agreed with the wrong party. Against modern TLS with correct certificate validation it is prevented; against unauthenticated key exchange it remains straightforward.

## Definition and overview

In a man-in-the-middle attack (often shortened to MITM) an adversary positions itself on the communication path between two legitimate parties, commonly called Alice and Bob. Rather than simply observing traffic, the attacker actively relays messages so that the conversation continues normally and neither Alice nor Bob notices anything unusual. The critical cryptographic failure is that each victim ends up sharing a secret key with the attacker instead of with each other.

It is useful to separate two levels. At the network level, an attacker must be able to intercept and inject packets, which may require control of a router, a malicious Wi-Fi access point, DNS poisoning, or ARP spoofing. At the cryptographic level, the attacker must defeat whatever mechanism is supposed to bind the key to the identity of the remote party. If that binding is missing or ignored, the network position alone is enough to compromise the session.

Classic unauthenticated Diffie-Hellman is the textbook example. Diffie-Hellman lets two parties derive a shared secret over a public channel, but by itself it proves nothing about who is on the other end. An attacker who can intercept and rewrite the public values can run two separate exchanges and decrypt both directions. The fix is not a bigger prime or a stronger cipher; it is authentication of the exchange, for example with digital signatures or certificates, as explained in [[Authenticated-Key-Exchange]] and [[Man-in-the-Middle-DH]].

## History

The general problem was described clearly in Stephen Bellovin's 1989 paper "Security Problems in the TCP/IP Protocol Suite", which highlighted that the design of early internet protocols trusted the network in ways that made active interception practical. The term "man-in-the-middle" became common in the security literature through authentication protocol research.

A landmark in the cryptographic study of the problem is the Needham-Schroeder public-key protocol from 1978. Gavin Lowe showed in 1995 that an active attacker could impersonate one party to another by relaying and re-encrypting messages, an attack now called Lowe's attack. That result is historically important because it showed a protocol can look correct to its designers and still be broken by a relatively simple relay, and it motivated the use of formal methods for protocol analysis (see [[Formal-Protocol-Analysis]]).

On the practical side, MITM techniques have appeared in many real incidents and tools. Rogue wireless access points, rogue certificate authorities, and compromised network infrastructure have all been used to terminate TLS sessions. The DigiNotar incident of 2011, in which attackers obtained fraudulent certificates for major domains, is an example of attacking the trust binding rather than the cipher. Browser certificate warnings, certificate transparency, and HTTP Strict Transport Security are all defenses that grew out of this threat model.

## Target and affected systems

The target of a cryptographic MITM is the key establishment and identity binding part of a protocol, not the bulk encryption algorithm. Affected systems include:

- Unauthenticated key exchange protocols, such as raw Diffie-Hellman or unauthenticated ECDH.
- Legacy or misconfigured TLS where certificate validation is disabled, ignored, or where the client accepts any certificate.
- Protocols that trust the first key they see, sometimes called trust-on-first-use, when an attacker can be present at that first connection.
- IoT and industrial protocols that use pre-shared keys poorly or skip authentication to save bandwidth.
- Applications that perform custom handshakes but never bind the key to a verified identity.

The reason TLS is generally safe here is that the server proves possession of a private key corresponding to a certificate that chains to a trusted authority and matches the requested hostname. When all of those checks are done correctly, an attacker without the private key cannot complete the handshake, so relaying fails at the authentication step. The related note [[Certificate-Validation-Failures]] covers what happens when those checks are wrong.

## Conditions required for the attack

For a cryptographic MITM to succeed, several conditions normally need to hold at the same time:

- The attacker must be able to observe and modify messages in both directions. This is an active, on-path capability.
- The key exchange must not be authenticated, or the authentication must be skipped, weakened, or incorrectly checked by one of the parties.
- The attacker must be able to compute its own valid public values quickly enough to keep up with the handshake. For standard finite-field or elliptic-curve groups this is cheap.
- The session must not use an independent out-of-band check, such as comparing a short authentication string over a separate trusted channel.
- If certificates are involved, the attacker must either lack a trusted certificate and hope the victim ignores warnings, or possess a certificate the victim will accept.

If any one of these conditions fails, the attack usually collapses. In particular, correct authentication is a complete barrier for the pure relaying variant, because the attacker cannot produce a signature or a valid certificate for the claimed identity.

## Attacker capabilities and prerequisites

The attacker is assumed to be active and on-path. Concretely, this means it can drop, delay, replay, and rewrite messages, not just read them. It needs no knowledge of the victims' long-term secrets and no access to their devices. It does need the ability to perform ordinary public-key operations in whichever group the protocol uses, which is trivial on commodity hardware.

It is important to be precise about what the attacker cannot do in the pure MITM model. It cannot forge a valid signature under a victim's private key, break a well-designed block cipher, or invert a cryptographic hash. Its power comes entirely from being in the right network position and from a missing or ignored identity check. This is why MITM is classified as a protocol failure and why the defenses are protocol-level rather than algorithm-level.

A useful comparison is with a passive eavesdropper. A passive attacker who only records ciphertext cannot read an encrypted session even if the key exchange is unauthenticated, because it does not learn the resulting secret. The active MITM learns the secret by participating in two exchanges, which is exactly the extra capability that turns eavesdropping into decryption.

## Technical and mathematical foundation

The mathematics of Diffie-Hellman is covered fully in [[Diffie-Hellman-Key-Exchange]]. Here we restate only what the attack needs.

Let p be a large prime and g a generator of a subgroup modulo p. Alice chooses a secret a and sends A equal to g to the power a modulo p. Bob chooses a secret b and sends B equal to g to the power b modulo p. Alice computes the shared value as B to the power a modulo p, and Bob computes A to the power b modulo p. Both obtain the same value because

\[
(g^b)^a \equiv g^{ab} \equiv (g^a)^b \pmod p
\]

The security of this exchange rests on the difficulty of recovering a from A, which is the discrete logarithm problem. But notice what the equation does not say: it says nothing about who generated A or B. An attacker can substitute its own public value and the algebra still works perfectly.

The attack is therefore not a weakness in the discrete logarithm problem. It is a missing step: there is no verification that A came from Alice and B came from Bob. Authentication adds that step by signing the public values, or by embedding them in a certificate-authenticated handshake such as TLS 1.3, so that each party can confirm the identity bound to the key share.

## Attack mechanism

The mechanism is to run two independent key exchanges at once and translate between them. The attacker presents a forged identity to each victim.

```mermaid
flowchart LR
    A["Alice victim"] -->|"public value A"| M["Attacker in the middle"]
    M -->|"forged value X pretending to be Bob"| A
    M -->|"forged value Y pretending to be Alice"| B["Bob victim"]
    B -->|"public value B"| M
    A -->|"encrypted with key K1"| M
    M -->|"decrypt then re-encrypt with K2"| B
    B -->|"encrypted with key K2"| M
    M -->|"decrypt then re-encrypt with K1"| A
```

In the diagram Alice believes she is talking to Bob and uses key K1, which she actually shares with the attacker. Bob believes he is talking to Alice and uses key K2, which he actually shares with the attacker. Because the attacker knows both K1 and K2, it can decrypt every message from one victim and re-encrypt it for the other. It can also modify the plaintext in between, since it holds the keys and the integrity check is computed under those same compromised keys.

The relay must be transparent enough that timing and content look normal. In practice an attacker forwards messages immediately and only alters the small number of handshake messages needed to substitute the public values. Once the handshake completes, the victims see a working encrypted channel and have no local indication of the interception.

## Step-by-step conceptual demonstration with educational values

The following uses tiny numbers so every operation is visible. These values are educational only and are completely insecure.

Setup: prime p equal to 23 and generator g equal to 5.

Honest exchange, for reference:

1. Alice picks a equal to 6 and computes A equal to 5 to the power 6 modulo 23, which is 8.
2. Bob picks b equal to 15 and computes B equal to 5 to the power 15 modulo 23, which is 19.
3. Alice computes the shared secret as 19 to the power 6 modulo 23, which is 2.
4. Bob computes the shared secret as 8 to the power 15 modulo 23, which is also 2.

Attacked exchange:

1. Alice sends A equal to 8. The attacker intercepts it and does not forward it to Bob.
2. The attacker picks its own secret x equal to 9 and computes X equal to 5 to the power 9 modulo 23, which is 11.
3. The attacker sends X equal to 11 to Alice while claiming to be Bob.
4. Bob sends B equal to 19. The attacker intercepts it and does not forward it to Alice.
5. The attacker picks another secret y equal to 4 and computes Y equal to 5 to the power 4 modulo 23, which is 4.
6. The attacker sends Y equal to 4 to Alice's side? No, it sends Y to Bob while claiming to be Alice.
7. Alice computes her key as 11 to the power 6 modulo 23, which is 9. This is K1, shared with the attacker.
8. Bob computes his key as 4 to the power 15 modulo 23, which is 3. This is K2, shared with the attacker.
9. The attacker computes K1 from x and A, and K2 from y and B, so it knows both 9 and 3.
10. When Alice encrypts a message with a key derived from 9, the attacker decrypts it, reads or alters it, then re-encrypts it with a key derived from 3 for Bob, and the reverse in the other direction.

Both Alice and Bob see a valid session key. Neither can tell that the peer is the attacker, because unauthenticated Diffie-Hellman provides no identity information at all.

For a local lab, the same idea is demonstrated safely with an isolated network, a self-signed certificate, and a client deliberately configured not to verify it. No real credentials or production systems should be used.

## Impact

A successful cryptographic MITM can produce several serious outcomes:

- Confidentiality loss: the attacker reads all plaintext that the victims believe is protected.
- Integrity loss: the attacker modifies messages in flight, including financial transactions, commands, or software updates.
- Credential theft: login cookies, tokens, and passwords sent over the compromised channel can be captured.
- Impersonation: the attacker can act as either victim for the lifetime of the session.
- Persistence: if the attacker can repeat the attack, it can maintain long-term interception.

The severity depends on what runs over the channel. Intercepting a low-value sensor reading is very different from intercepting an administrative session or a software update mechanism. Code signing and update channels are especially sensitive because a MITM there can lead to widespread compromise.

## Detection

Detection operates at two levels.

At the application level, the strongest defense is also a detection mechanism: verify the peer identity. Certificate validation, hostname checking, and certificate pinning cause the handshake to fail when a certificate does not match, which alerts the user or the application. Modern browsers show prominent warnings for invalid certificates, and certificate transparency logs make the issuance of fraudulent certificates visible to domain owners.

At the network level, defenders can look for indicators such as:

- Certificate warnings reported by users or clients.
- Unexpected changes in the server certificate fingerprint, which may indicate a rogue issuer or a local interception proxy.
- ARP spoofing, rogue DHCP servers, or unexpected wireless access points with the same service set identifier.
- Unusual routing changes or address resolution anomalies that place a host on the path.
- TLS fingerprint anomalies where the handshake parameters do not match the expected client or server profile.

It is important to be honest about limits. A well-resourced on-path attacker that holds a certificate the client trusts can be invisible to network monitoring. Detection in that case depends on transparency mechanisms and out-of-band verification rather than on traffic analysis.

## Prevention

Prevention is fundamentally about binding the key to an identity:

- Authenticate the key exchange with digital signatures or certificates so that a substituted public value fails verification. TLS 1.3 does this as part of the handshake described in [[TLS-1.3]] and [[TLS-Handshake]].
- Validate certificates fully, including the chain of trust, validity dates, revocation or transparency status, and hostname match. See [[Certificate-Validation-Failures]].
- Use certificate pinning or a managed trust store for high-value clients where the expected certificate is known in advance.
- Prefer forward-secret key exchange so that later compromise of a long-term key does not retroactively expose recorded sessions.
- Disable fallback to legacy, unauthenticated versions of a protocol.
- Use an out-of-band channel for critical setup, such as comparing a short authentication string or scanning a safety number in messaging applications.
- Avoid custom key-exchange designs; use maintained libraries and standard protocols.

## Mitigation and incident response

When a MITM is suspected, the immediate priority is to stop the interception and then limit what was exposed.

- Move users off the untrusted network and verify the current network path and certificate in use.
- If a certificate was fraudulently issued or a private key may have been exposed, revoke the certificate and reissue it, and publish the revocation through the normal channels.
- Rotate any credentials, tokens, or cookies that may have crossed the compromised channel, and invalidate active sessions.
- Inspect logs for modified transactions or unusual administrative actions during the suspected window.
- Patch the underlying configuration error, such as a disabled verification flag, a permissive trust store, or a legacy protocol that is still enabled.
- Where feasible, notify affected users and require a password change or re-authentication.

Longer term, deploying certificate transparency monitoring, tightening the trust store, and enforcing modern protocol versions reduce the chance of recurrence.

## Current relevance and practicality

Against a correctly configured modern TLS 1.3 connection, the classic MITM is not practical. The handshake authenticates the server, optional client authentication can authenticate the client, and downgrade protections prevent silent fallback to older versions. The encryption itself remains secure, so an attacker cannot simply decrypt traffic it records.

The attack is still highly relevant in four situations: unauthenticated custom protocols, applications that disable certificate checking, environments with a compromised or coerced certificate authority, and legacy systems that still accept old protocol versions. It is also common in local lab exercises and in security testing, where an authorized tester uses an interception proxy with a deliberately installed lab certificate. This last case is legitimate and useful: it is the same mechanism used to inspect an application's TLS traffic during development, and it should never be used against systems without explicit permission.

The practical takeaway is that cryptographic strength and identity binding are separate concerns. A protocol can use excellent algorithms and still be completely compromised if it fails to prove who holds the key.

## Related attacks

- [[Replay-Attacks-Crypto]] can be combined with interception.
- [[Downgrade-Attacks-Crypto]] is often the first step toward a MITM on legacy protocols.
- [[Certificate-Validation-Failures]] is the most common way TLS MITM becomes possible.
- [[Key-Substitution]] is a closely related failure of identity binding.
- [[Unknown-Key-Share-Attacks]] and [[Reflection-Attacks-Crypto]] are protocol-level identity confusions in the same family.

## References

- Bellovin, S. M. "Security Problems in the TCP/IP Protocol Suite." ACM SIGCOMM Computer Communication Review, 1989. https://dl.acm.org/doi/10.1145/318593.318660. Accessed 2026-11-24.
- Needham, R. M. and Schroeder, M. D. "Using Encryption for Authentication in Large Networks of Computers." Communications of the ACM, 1978. https://dl.acm.org/doi/10.1145/359560.359607. Accessed 2026-11-24.
- Lowe, G. "An Attack on the Needham-Schroeder Public-Key Authentication Protocol." Information Processing Letters, 1995. https://doi.org/10.1016/0020-0190(95)00047-T. Accessed 2026-11-24.
- Rescorla, E. "RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3." IETF, 2018. https://www.rfc-editor.org/rfc/rfc8446. Accessed 2026-11-24.
- Cooper, D. et al. "RFC 5280: Internet X.509 Public Key Infrastructure Certificate and Certificate Revocation List Profile." IETF, 2013. https://www.rfc-editor.org/rfc/rfc5280. Accessed 2026-11-24.
- Laurie, B., Langley, A. and Kasper, E. "RFC 6962: Certificate Transparency." IETF, 2013. https://www.rfc-editor.org/rfc/rfc6962. Accessed 2026-11-24.
- Diffie, W. and Hellman, M. "New Directions in Cryptography." IEEE Transactions on Information Theory, 1976. https://doi.org/10.1109/TIT.1976.1055638. Accessed 2026-11-24.
