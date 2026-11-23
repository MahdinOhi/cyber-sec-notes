---
title: Passive and Active Attacks
aliases:
  - Passive Attacks
  - Active Attacks
tags:
  - cryptography
  - fundamentals
  - attacks
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Passive and Active Attacks

> [!info]+ Key idea
>
> A passive attack only observes data, while an active attack modifies, injects, deletes or replays it. Confidentiality defends against passive observation; integrity, authentication and freshness defend against active manipulation. Most real attackers combine both, so modern protocols assume an active adversary by default.

## The fundamental divide

Attacks on cryptographic systems are often classified by whether the attacker interferes with the system.

A passive attack observes or copies data without altering it. Eavesdropping on a network link, recording encrypted traffic, and analysing message lengths are passive attacks. The attacker is like a reader who looks over a shoulder; the communication proceeds normally and may leave no trace.

An active attack changes the data or the behaviour of the system. Modifying a ciphertext, injecting a forged message, deleting a packet, replaying an old message and impersonating a participant are active attacks. The attacker influences the protocol rather than merely watching it.

This distinction is fundamental because the security goals differ. Passive attacks threaten confidentiality. Active attacks threaten integrity, authentication and freshness, and they can often be converted into disclosure attacks through oracles; see [[Confidentiality]], [[Integrity]], and [[Authentication]].

> [!note]+ A cipher can be secure in one model and weak in the other
>
> A scheme that hides plaintext from a passive observer may be malleable, meaning an attacker can transform a ciphertext into another with a predictably related plaintext. This is why authenticated encryption is the modern default; see [[Authenticated-Encryption]].

## Passive attacks in detail

Passive attacks are attractive because they are hard to detect. If an attacker only reads copies of traffic, the legitimate participants see nothing unusual.

Eavesdropping captures messages in transit. On a shared or wireless network, any nearby receiver may be able to record packets. Encryption prevents reading the payload; see [[Encryption-and-Decryption]].

Traffic analysis studies patterns even when content is encrypted. Message timing, size, frequency and destination can reveal who is communicating and possibly what is happening. A sudden burst of messages between two parties may indicate an event. Defences require padding, traffic shaping or anonymity systems; see [[Confidentiality]].

Recording for later decryption is a special passive attack. An attacker stores ciphertext today and waits for a key to be recovered or for a cryptanalytic advance, such as a quantum computer breaking the key-establishment algorithm. This is the harvest-now-decrypt-later scenario; see [[Post-Quantum-Cryptography]].

Cryptanalysis from ciphertext alone is passive in the model sense. The attacker applies statistical or mathematical techniques to recorded data; see [[Ciphertext-Only-Attacks]] and [[Frequency-Analysis]].

Passive attacks also occur against storage. Copying a database file, reading a backup tape or photographing a screen are passive actions. Disk encryption protects the first two if the key is safe; see [[XTS]].

The common defence against passive attacks is encryption with strong keys, combined with care about metadata and randomness. Because detection is difficult, prevention is essential.

## Active attacks in detail

Active attacks are more varied and usually more detectable, but often more damaging.

Modification changes data in transit. In a stream cipher or counter mode, flipping a ciphertext bit flips the corresponding plaintext bit; see [[CTR]] and [[Stream-Ciphers]]. Without an authentication tag, the receiver cannot tell.

Injection inserts new messages into a conversation. An attacker who knows the message format may craft a valid-looking request and send it to a server. Authentication prevents an outsider from doing this; see [[Message-Authentication-Codes]].

Deletion removes messages. A receiver who never sees a message may not know it existed. Sequence numbers and acknowledgement protocols are needed to detect gaps; see [[Replay-Protection]].

Replay resends a genuine old message. Because the message was authentic when created, integrity and authentication alone do not detect it. Fresh nonces, timestamps or sequence numbers are required; see [[Nonces-and-Challenges]].

Impersonation pretends to be another party. The attacker may use a stolen key, a forged certificate or a protocol flaw; see [[Authentication]] and [[Key-Substitution]].

Man-in-the-middle attack places the attacker between two parties, relaying and possibly altering messages. Without authenticated key exchange, a Diffie-Hellman exchange is vulnerable; see [[Man-in-the-Middle-Crypto]] and [[Authenticated-Key-Exchange]].

Oracle attacks use a system's behaviour as a source of information. A padding oracle reveals plaintext through the pattern of errors produced by modified ciphertexts; see [[Padding-Oracle-Attacks]] and [[Bleichenbacher-Attack]].

Denial of service prevents legitimate use. Cryptography offers limited protection, although proof-of-work and client puzzles can raise the cost; see [[Security-Goals]] for the availability goal.

```mermaid
flowchart TD
    A["Attacker on the channel"] --> B["Passive: observe and record"]
    A --> C["Active: interfere"]
    B --> B1["Eavesdropping"]
    B --> B2["Traffic analysis"]
    B --> B3["Store now, decrypt later"]
    C --> C1["Modify or inject"]
    C --> C2["Delete or replay"]
    C --> C3["Impersonate or relay"]
    C --> C4["Probe via error oracles"]
    B1 --> D["Defence: encryption and randomness"]
    B2 --> E["Defence: padding and anonymity"]
    C1 --> F["Defence: AEAD tags"]
    C2 --> G["Defence: nonces and sequence numbers"]
    C3 --> H["Defence: authenticated key exchange"]
    C4 --> I["Defence: uniform errors and constant time"]
```

The diagram pairs each attack with its main defence. Notice that no single mechanism covers all pairs. Encryption stops eavesdropping but not replay; nonces stop replay but not eavesdropping. This is why protocols combine several controls; see [[Security-Goals]].

## Formal treatment of the two models

In cryptographic definitions, passive and active capabilities are expressed through oracle access.

A passive attacker is typically given access only to recorded ciphertexts, or to an encryption oracle in the CPA game. They cannot alter values sent by honest parties; see [[Chosen-Plaintext-Attacks]].

An active attacker is given additional powers, such as a decryption oracle in the CCA game, the ability to inject messages, or the ability to modify the protocol transcript; see [[Chosen-Ciphertext-Attacks]] and [[Adversary-Models]].

The difference is reflected in security notions. IND-CPA security addresses an attacker who chooses plaintexts but not ciphertexts. IND-CCA2 security addresses an adaptive attacker who can submit ciphertexts for decryption; see [[Computational-Security]].

A related distinction appears in authentication. A passive attacker might forge a signature by pure computation; an active attacker can first ask for signatures on chosen messages and use the answers; see [[Digital-Signatures]].

The models are nested. Any attack available to a passive attacker is also available to an active one, so CCA security implies CPA security. Designers choose the strongest model that the deployment plausibly allows.

## Converting active manipulation into disclosure

A key insight of modern cryptography is that active attacks can break confidentiality. This is why the distinction is not merely a checklist item.

In a padding-oracle attack, the attacker modifies a ciphertext and observes whether the receiver reports a padding error. Each query reveals a small amount of information, and repeated queries recover plaintext; see [[Padding-Oracle-Attacks]].

In a chosen-ciphertext attack against RSA with PKCS version 1.5 encryption, carefully constructed ciphertexts cause the receiver's error behaviour to reveal information about the plaintext; see [[Bleichenbacher-Attack]] and [[RSA-OAEP]].

In a nonce-reuse attack against GCM, an attacker who can inject chosen plaintexts can exploit repeated nonces to recover the authentication key; see [[Nonce-Reuse-Symmetric]] and [[GCM]].

In a compression oracle attack, an attacker sends chosen plaintext that is compressed and encrypted, then infers secrets from the resulting ciphertext length; see [[CRIME-and-BREACH]].

All four begin with the ability to send data and observe a response. A design that considers only passive eavesdropping would miss them. This is the practical reason modern standards require authenticated encryption and uniform error handling; see [[AEAD]] and [[Authentication-Failure-Handling]].

> [!warning]+ Error messages are part of the attack surface
>
> Distinguishing "bad padding" from "bad MAC" can give an attacker a decryption oracle. Return one generic error, log details internally, and verify authentication before using or interpreting plaintext; see [[Insecure-Error-Handling]].

## Detection and response

Passive attacks are usually invisible. A defender can only reduce what is exposed: encrypt content, pad lengths where necessary, and minimise metadata. Detection relies on indirect signals, such as unusual network destinations or unexpected storage access; see [[Confidentiality]].

Active attacks may be detected through integrity checks, sequence numbers, transcript verification and anomaly detection. AEAD tags reject modified ciphertext. Certificates and transcript hashes detect impersonation and tampering in handshakes; see [[Finished-Messages]] and [[TLS-1.3]].

Response differs too. After a passive leak, the exposed data may remain secret if the key was safe; if keys were exposed, re-encryption and rotation are needed. After an active attack, the system must decide whether to reject, reset the connection, revoke a key or alert an operator. Failing open is dangerous; see [[Authentication-Failure-Handling]].

## Relationship to other attack classifications

Passive versus active is only one way to classify attacks. Other axes include the information available to the attacker, which gives the four classical models; see [[Ciphertext-Only-Attacks]], [[Known-Plaintext-Attacks]], [[Chosen-Plaintext-Attacks]], and [[Chosen-Ciphertext-Attacks]].

Another axis is the target: primitive, implementation, protocol or user; see [[Side-Channel-Attacks]] and [[Protocol-Design-Principles]].

A third axis is the attacker's goal: key recovery, plaintext recovery, forgery, distinguisher or denial of service; see [[Cryptography-vs-Cryptanalysis-vs-Cryptology]].

These axes combine. A chosen-ciphertext attack is active, gives the attacker chosen inputs, and may target a primitive or a protocol. Keeping the axes separate prevents confusion when reading attack literature.

## Worked example: a web session

A concrete example ties the categories together. Suppose a user logs in to a website and sends a request containing a session token.

A passive attacker on the network can record the request. If the connection is unencrypted, the token is visible and can be reused. If TLS is used, the token is hidden; see [[TLS-1.3]].

An attacker who can modify packets might change the request body. Without an integrity tag, the server could accept a modified order amount; see [[Integrity]] and [[AEAD]].

An attacker who records a valid request and resends it later performs a replay. Even with encryption and integrity, the request is authentic; freshness is required; see [[Replay-Protection]].

An attacker who tricks the user's browser into connecting to a fake site performs impersonation. A certificate check is needed; see [[Certificate-Validation-Failures]].

An attacker who observes request sizes and timing can infer what the user is doing even when content is encrypted; see [[CRIME-and-BREACH]] for an example of a compression-based length oracle.

This single scenario includes observation, modification, replay, impersonation and side-channel leakage. It explains why protocols combine several mechanisms rather than relying on encryption alone.

## Detection differences

Passive and active attacks differ sharply in detectability.

Passive attacks are nearly invisible. The attacker does not change packets, so no integrity check fires and no log records an anomaly. Defenders can only limit exposure through encryption, padding and metadata minimisation, and infer attacks from indirect signs such as unexpected destinations; see [[Confidentiality]].

Active attacks often leave traces. Modified ciphertext fails authentication, replayed messages are caught by sequence numbers, and impersonation fails certificate validation; see [[AEAD]], [[Replay-Protection]], and [[Public-Key-Infrastructure]]. However, an attacker who carefully crafts inputs that still pass validation may avoid detection, which is why error behaviour must be uniform; see [[Insecure-Error-Handling]].

The asymmetry has a strategic consequence. A defender should assume passive observation is always occurring and design confidentiality accordingly, while designing active defences to fail closed when manipulation is detected; see [[Threat-Models]].

## Combining passive and active capabilities

Real attackers are not limited to one category. A common pattern is to begin passively, collect data, and later become active using what was learned.

An attacker might record encrypted traffic, then compromise a key server and decrypt the archive, then use the recovered session tokens to inject requests. Forward secrecy limits what the stolen key can reveal about old sessions; see [[Forward-Secrecy-DH]].

Another pattern is to use active probing to create data that is later analysed passively. Chosen-plaintext queries build a dictionary that helps interpret future traffic; see [[Chosen-Plaintext-Attacks]].

A third pattern is to combine active manipulation with an oracle. The attacker modifies ciphertext, observes an error, and learns plaintext through repeated queries; see [[Padding-Oracle-Attacks]].

Because capabilities combine, security models are nested: a scheme should be analysed under the strongest realistically available attacker, not the weakest; see [[Adversary-Models]].

> [!important]+ Defence in layers
>
> Encryption protects against observation, tags against modification, nonces against replay, certificates against impersonation, and padding against length leakage. No single control covers all of these, which is why protocol design is a systems problem; see [[Security-Goals]].

## Relationship to attack taxonomy

Passive versus active is one axis among several. Another axis is the information available to the attacker, which produces the four classical models; see [[Ciphertext-Only-Attacks]] and [[Chosen-Ciphertext-Attacks]].

A third axis is the target: the mathematical primitive, the implementation, the protocol or the user; see [[Side-Channel-Attacks]] and [[Protocol-Design-Principles]].

A fourth axis is the goal: key recovery, plaintext recovery, forgery, distinguishing, or denial of service; see [[Cryptography-vs-Cryptanalysis-vs-Cryptology]].

Keeping the axes separate prevents category errors. A chosen-plaintext attack is active in the broad sense because the attacker injects chosen messages, but it is formalised as an oracle-based model in security proofs. A timing attack is passive in the sense that it does not modify data, but it requires physical access and is outside the standard oracle models; see [[Timing-Attacks]].

## Defensive design implications

The passive-active distinction leads to concrete engineering rules.

Assume that all traffic is recorded. Choose algorithms and key lifetimes accordingly; see [[Perfect-Forward-Secrecy]] and [[Post-Quantum-Cryptography]]. This is the default assumption for any system with a long confidentiality requirement.

Assume that all interfaces can be reached by an attacker. A decryption function exposed through an API, a file parser, or an error message is a potential oracle; see [[Chosen-Ciphertext-Attacks]] and [[Insecure-Error-Handling]].

Fail closed. If authentication or integrity verification fails, reject the data and stop processing; see [[Authentication-Failure-Handling]].

Separate keys by purpose and protocol. This limits what an oracle in one context can reveal about another; see [[Key-Derivation-Functions]] and [[Cross-Protocol-Attacks]].

Use freshness to turn recorded messages into invalid ones; see [[Nonces-and-Challenges]] and [[Replay-Protection]].

Protect metadata explicitly when passive analysis is a concern; see [[Confidentiality]].

> [!tip]+ A simple review question
>
> For each channel in a design, ask what an attacker could learn by only reading it, and what they could learn by writing to it. If the first answer is content, encryption is missing. If the second answer is plaintext or key information, integrity or error handling is missing; see [[Security-Goals]].

## Summary

Passive attacks observe without interfering and mainly threaten confidentiality; active attacks modify or inject data and threaten integrity, authentication and freshness. The distinction is formalised through oracle access in security games, with IND-CPA representing a weaker passive-style model and IND-CCA an active one. Active manipulation can be converted into disclosure through error oracles, which is why modern systems use authenticated encryption, uniform errors and freshness mechanisms.

The next four notes define the classical attack models precisely, starting with [[Ciphertext-Only-Attacks]].

## References

- [RFC 4949: Internet Security Glossary, Version 2](https://www.rfc-editor.org/rfc/rfc4949) — Internet Engineering Task Force, 2007. Accessed 2026-11-24.
- [RFC 5116: An Interface and Algorithms for Authenticated Encryption](https://www.rfc-editor.org/rfc/rfc5116) — Internet Engineering Task Force, 2008. Accessed 2026-11-24.
- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — Internet Engineering Task Force, 2018. Accessed 2026-11-24.
- [Handbook of Applied Cryptography, Chapter 1](https://cacr.uwaterloo.ca/hac/about/chap1.pdf) — Menezes, van Oorschot and Vanstone, CRC Press, 1996. Accessed 2026-11-24.
- [Introduction to Modern Cryptography](https://web.cs.ucdavis.edu/~rogaway/classes/227/spring05/book/main.pdf) — Bellare and Rogaway, lecture-note draft, 2005. Accessed 2026-11-24.
