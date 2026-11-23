---
title: Replay Attacks in Cryptography
aliases:
  - Replay attack crypto
  - Replay protection failure
tags:
  - cryptography
  - attacks
  - protocol
  - freshness
type: attack-technique
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Replay Attacks in Cryptography

> [!info]+ Key idea
>
> A replay attack occurs when an attacker records a legitimate, correctly encrypted or signed message and later sends it again to produce an unauthorized effect. The message is not broken and the key is not recovered; the attacker simply reuses a valid artifact at the wrong time. Freshness mechanisms such as nonces, timestamps, and sequence numbers exist to stop this.

> [!note]+ Attack class
>
> This is a protocol design failure, not a mathematical break. Even perfect encryption and perfect signatures are replayable unless the protocol includes a freshness check and the verifier keeps enough state to recognize reuse.

## Definition and overview

A replay attack is the malicious or fraudulent repetition or delay of a valid data transmission. In a cryptographic setting, the attacker captures a message that was produced by a legitimate party, such as an authentication response, a payment instruction, or a session setup token, and replays it later while pretending to be that party.

The key insight is that encryption and authentication by themselves guarantee that a message was created by someone holding a key, but they do not guarantee that the message is new. A ciphertext that was valid once is still valid the second time it is delivered, because the same key and the same algorithm will decrypt and verify it again. Without an explicit freshness component, a verifier cannot tell the difference between the original delivery and a replay.

Replay attacks matter in authentication protocols, message queuing, wireless networks, contactless payments, software update mechanisms, and any system where a command causes a state change. The defenses are collected under the topic of [[Replay-Protection]] and are closely related to the use of nonces described in [[Nonces-and-Challenges]].

## History

Replay was recognized early in the design of authentication protocols. The Needham-Schroeder symmetric-key protocol of 1978 was intended to distribute session keys safely, but Denning and Sacco showed in 1981 that a captured old session key ticket could be replayed if the initiator did not check freshness, because the key had no timestamp. Their fix was to add timestamps, which became a classic lesson in protocol design.

The attack has since appeared in many practical contexts. Early wireless networks, simple radio remotes, and poorly designed challenge-response systems were vulnerable because they accepted the same token repeatedly. In the web world, replay is closely related to the misuse of CSRF tokens and one-time links. In modern protocols, replay protection is a standard design requirement: TLS uses random values and sequence numbers, IPsec uses sequence numbers and anti-replay windows, and Kerberos uses timestamps and authenticators.

The history of replay is also a history of state management. Nonces require the verifier to remember what it has seen, and timestamps require loosely synchronized clocks. Each approach has operational costs, which is why designers sometimes take shortcuts that reintroduce the vulnerability.

## Target and affected systems

Replay targets any protocol where a message triggers an action and the verifier does not reliably distinguish a fresh message from an old one. Common examples include:

- Authentication exchanges where a password-derived response or a signed challenge is accepted more than once.
- Session resumption or token-based access where a captured token is reused after it should have expired.
- Payment and banking instruction messages, where replaying a transfer could cause a duplicate transaction.
- Wireless and IoT protocols with short, stateless frames and no sequence tracking.
- Software update commands or remote-control signals.
- Multicast and sensor networks where an attacker can inject recorded traffic.

 Systems that use AEAD modes with implicit sequence numbers, such as TLS 1.3 record protection, are naturally resistant as long as the sequence number state is maintained correctly. The related note [[Nonce-Reuse-Symmetric]] covers the opposite failure, where a fresh value is accidentally repeated by the honest party.

## Conditions required for the attack

A replay attack succeeds when the following conditions hold:

- The attacker can capture the target message. This may require only passive eavesdropping, which makes replay cheaper than a man-in-the-middle attack.
- The message remains valid when replayed, meaning the key, token, or credential has not expired or been revoked.
- The verifier does not check a freshness value, or checks one that the attacker can copy along with the message.
- The verifier does not maintain enough state to detect that the same value was already accepted.
- Replaying the message causes a useful effect, such as authenticating a session or repeating a transaction.

If the protocol uses a challenge-response design where the challenge is chosen fresh by the verifier and never reused, a recorded response to an old challenge will not match the new challenge, and replay fails. That is the essential mechanism of challenge-response authentication.

## Attacker capabilities and prerequisites

The attacker in the basic replay scenario is passive during capture and active during delivery. It needs the ability to record traffic and to retransmit it later. It does not need to know any secret key, break any cipher, or forge any signature. This low barrier is what makes replay a persistent problem.

More advanced variants give the attacker more capability. A reflection variant, described in [[Reflection-Attacks-Crypto]], lets the attacker use the victim's own messages against it. A relay or amortizing attack can combine captured responses from multiple sessions. None of these require cryptanalysis; they exploit the protocol's lack of state or freshness.

The assumption about network position is weaker than for a man-in-the-middle. The attacker does not need to stay on-path after capture, which means the capture and the replay can be separated in time and place. This is why replay is a serious threat to systems with long-lived credentials.

## Technical and mathematical foundation

There is no hard mathematics in a replay attack. The relevant technical foundation is the distinction between authenticity and freshness.

A message authentication code or a digital signature proves integrity and origin. If a verifier receives a value tag equal to the MAC of message m under key K, it learns that someone with K produced m. It does not learn when that happened. Formally, the verification function returns true for the pair (m, tag) regardless of how many times it has been evaluated before.

Freshness is added with one of three main tools:

- A nonce, which is a number used once. The verifier generates a random challenge N, sends it to the claimant, and requires the response to depend on N. Because the verifier chooses a new N for every run, an old response will not match.
- A timestamp, where the message includes the current time and the verifier accepts it only within a small window. This requires synchronized clocks and a replay cache to cover the window.
- A sequence number, where each message carries a monotonically increasing counter and the verifier rejects any value it has already accepted.

The security condition for a nonce-based protocol is that the probability of the same nonce repeating must be negligible. This connects replay resistance to the quality of the random number generator, covered in [[Secure-Random-Number-Generation]]. With a k-bit random nonce, the chance of a collision after q sessions is roughly q squared over 2 to the power k plus one, which is the birthday bound discussed in [[Birthday-Bound]].

For timestamps, the tradeoff is explicit. A window that is too wide gives the attacker more time to replay; a window that is too tight causes legitimate messages to be rejected because of clock skew. Kerberos, for example, uses timestamps together with a replay cache.

## Attack mechanism

The mechanism is capture, preserve, deliver. The attacker records a valid exchange and later injects it into a new run where it produces an effect.

```mermaid
flowchart LR
    subgraph Capture
        L["Legitimate client"] -->|"authenticated message M"| S["Server"]
        L --> S
        E["Attacker records M"] 
    end
    subgraph Replay
        E -->|"same message M later"| S2["Server in a new session"]
        S2 -->|"accepts M as fresh"| R["Unauthorized result"]
    end
```

In the capture phase the attacker simply observes a legitimate message and stores it. In the replay phase the attacker submits the stored message as if it were new. If the server accepts it, the attacker inherits whatever the original message authorized.

The diagram deliberately shows that the attacker does not modify the message. Modification would break the MAC or signature and cause verification to fail. Replaying the exact bytes is what makes the attack work against otherwise sound cryptography.

A subtle point is that the attacker may replay the message to a different verifier, not just the original one. If several servers share the same key and none of them coordinate their replay caches, a message accepted by one can be accepted again by another. This is one reason large systems prefer per-server keys or centralized token validation.

## Step-by-step conceptual demonstration

Consider a toy authentication protocol where a client proves identity by sending a fixed encrypted token. This is intentionally bad and is used only to show the failure.

1. The client encrypts the text "I am Alice" under a shared key and sends the resulting ciphertext to the server.
2. The server decrypts it, sees the expected text, and grants access.
3. An attacker records the ciphertext without modifying it.
4. An hour later the attacker opens a new connection and sends exactly the same ciphertext.
5. The server decrypts it, sees the same valid text, and grants access again.
6. The attacker never learned the key and never broke the encryption, yet it authenticated as Alice.

Now add a nonce, which is the standard fix:

1. The server generates a random 128-bit nonce N and sends it to the client.
2. The client computes a MAC over the string "I am Alice" concatenated with N, and sends both the string and the MAC.
3. The server recomputes the MAC over the received string and the N it generated, and accepts only if they match.
4. When the attacker replays the old response, the server has chosen a new nonce N prime.
5. The MAC in the old response was computed over N, not N prime, so verification fails.
6. The attacker cannot compute a MAC over N prime without the key, so replay is defeated.

For a local educational lab, a small script can demonstrate this with a fixed token first and then with a nonce, using the `hmac` and `secrets` modules from Python. The script should run only against a local process and should use clearly labeled dummy keys. The expected observation is that the fixed token is accepted twice while the nonce-based token is accepted only for the nonce it was created with.

## Impact

The impact of replay depends on what the replayed message authorizes:

- Authentication bypass, allowing an attacker to gain access without credentials.
- Duplicate financial transactions or repeated redemption of a one-time coupon or ticket.
- Replay of software update commands or configuration changes.
- Corruption of state in systems that assume each message is processed once, such as counters or inventory updates.
- Reanimation of a terminated session if a session token is accepted after logout.

Replay is often a component in larger attacks. For example, combining a captured authentication token with a man-in-the-middle position can extend access beyond the original session. It also interacts with forward secrecy: recorded encrypted traffic from an old session cannot be decrypted later just by replaying handshake messages, because the ephemeral key material is gone.

## Detection

Detection strategies include:

- Server-side replay caches that record recently seen nonces or token identifiers and reject duplicates.
- Timestamp checks with a narrow acceptance window and alerts for messages outside it.
- Sequence number validation, where a gap or a repeated value is logged.
- Monitoring for repeated identical ciphertexts or identical authentication tokens from different sources.
- Anomaly detection on transaction identifiers that appear more than once.
- In wireless networks, monitoring for duplicate frame sequence numbers.

A caveat is that a well-designed replay protection mechanism usually fails the attack before it has any effect, so detection is largely a logging and auditing concern. The important log fields are the nonce or token identifier, the source address, the time, and the result of the freshness check.

## Prevention

Prevention is a protocol design responsibility:

- Use challenge-response with a fresh random nonce from the verifier for every authentication attempt.
- Include timestamps with a small acceptance window and maintain a replay cache covering that window.
- Use sequence numbers with strict monotonic validation and a sliding anti-replay window, as in IPsec.
- Make tokens single-use and invalidate them immediately after use.
- Bind session state to the negotiated keys so a token from one session cannot be used in another.
- Use AEAD record protection with correct sequence number handling, as in TLS 1.3 and [[AEAD]].
- Generate nonces with a cryptographically secure random source and ensure they are never reused.

Designers must also protect the freshness value itself. A nonce that is transmitted in cleartext can be copied, which is fine, but a nonce that is predictable may allow an attacker to precompute a response. The nonce must be unpredictable if the protocol requires the claimant to prove possession of a key in a way that could be precomputed.

## Mitigation and incident response

When replay is discovered in a deployed system:

- Invalidate all outstanding tokens, tickets, and session identifiers, forcing re-authentication.
- Identify and reverse any duplicate state changes, such as double charges or repeated orders.
- Shorten acceptance windows temporarily while a permanent fix is prepared.
- Patch the protocol to add freshness checking and deploy it to all verifiers, since a single verifier without the check remains an entry point.
- Coordinate replay caches across servers or move to a centralized validation service.
- Review logs for the full period during which the affected credential was valid.

For systems that cannot be patched quickly, a compensating control is to add an application-level uniqueness constraint, such as rejecting a transaction identifier that has already been processed.

## Current relevance and practicality

Replay remains practical today against systems that use static tokens, weak session handling, or stateless designs without freshness. It is a standard finding in web application testing, in contactless card and NFC research, and in IoT security reviews. It is not practical against modern TLS 1.3, IPsec with anti-replay enabled, or any protocol that correctly enforces nonces or sequence numbers, because the verifier will reject the reused value.

The rise of stateless architectures has made replay slightly harder to solve in some settings, because a verifier that keeps no state cannot remember which nonces it has seen. In such cases signed tokens with strict expiration and a short lifetime are used, accepting a small replay window as a tradeoff. Designers should state that tradeoff explicitly rather than pretending the problem is gone.

## Related attacks

- [[Reflection-Attacks-Crypto]] uses the victim's own messages in a related way.
- [[Key-Substitution]] and [[Man-in-the-Middle-Crypto]] can deliver captured values for later replay.
- [[Nonce-Reuse-Symmetric]] is the honest-party version of freshness failure.
- [[Protocol-Confusion]] can make a value from one protocol replayable in another.

## References

- Needham, R. M. and Schroeder, M. D. "Using Encryption for Authentication in Large Networks of Computers." Communications of the ACM, 1978. https://dl.acm.org/doi/10.1145/359560.359607. Accessed 2026-11-24.
- Denning, D. E. and Sacco, G. M. "Timestamps in Key Distribution Protocols." Communications of the ACM, 1981. https://dl.acm.org/doi/10.1145/358722.358740. Accessed 2026-11-24.
- Kent, S. and Seo, K. "RFC 4303: IP Encapsulating Security Payload (ESP)." IETF, 2005. https://www.rfc-editor.org/rfc/rfc4303. Accessed 2026-11-24.
- Rescorla, E. "RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3." IETF, 2018. https://www.rfc-editor.org/rfc/rfc8446. Accessed 2026-11-24.
- Orlin, S. et al. "RFC 7519: JSON Web Token (JWT)." IETF, 2015. https://www.rfc-editor.org/rfc/rfc7519. Accessed 2026-11-24.
- NIST. "SP 800-63B: Digital Identity Guidelines, Authentication and Authenticator Management." 2017. https://doi.org/10.6028/NIST.SP.800-63b. Accessed 2026-11-24.
