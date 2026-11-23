---
title: Security Goals
aliases:
  - Goals of Cryptography
  - Security Objectives
tags:
  - cryptography
  - fundamentals
  - security-goals
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Security Goals

> [!info]+ Key idea
>
> Security goals are the properties a system is supposed to guarantee: confidentiality, integrity, authentication, non-repudiation, and related properties such as freshness and anonymity. No single mechanism achieves all of them, so a design must state which goals it needs and choose mechanisms for each.

## Why goals must be named explicitly

A cryptographic mechanism is never good in the abstract. It is good for something. A hash function can detect accidental corruption but cannot hide content. A signature can prove authorship but exposes the message. A symmetric cipher can hide content but cannot tell two key holders apart. These are not defects; they are consequences of what each mechanism is designed to do.

Design failures often begin when a goal is assumed but never stated. A development team might encrypt a database column, declare the data protected, and overlook that an attacker can modify the ciphertext to change the decrypted value in a predictable way. The team needed integrity as well as confidentiality. Another team might use a MAC to verify messages and assume it proves which user sent them, overlooking that every holder of the MAC key can produce the same tag. The team needed authentication in the sense of identifying an individual, not just a key holder.

Naming goals early has a practical benefit: it makes gaps visible. Once a system lists confidentiality, integrity, authentication, non-repudiation, freshness, and availability as separate requirements, the designer can ask which mechanism satisfies each one and notice any that have no answer. That habit is the essence of [[Threat-Models]].

This note introduces the goals and shows how they relate. The individual goals have their own notes: [[Confidentiality]], [[Integrity]], [[Authentication]], and [[Non-Repudiation]]. Related properties such as [[Forward-Secrecy-DH]] and [[Perfect-Forward-Secrecy]] extend the list with time-dependent behaviour.

## The classic goals

Most textbooks group the goals into four categories, sometimes called the security services.

Confidentiality means that information is accessible only to authorised parties. It is achieved mainly by encryption, supported by key management and access control. See [[Confidentiality]] and [[Encryption-and-Decryption]].

Integrity means that information cannot be changed without detection. It is achieved by hash functions, message authentication codes, digital signatures, and authenticated encryption. See [[Integrity]] and [[Hash-Properties]].

Authentication means that the identity of a party or the origin of data can be verified. It is achieved by MACs, signatures, and challenge-response protocols. See [[Authentication]] and [[Digital-Signatures]].

Non-repudiation means that a party cannot credibly deny having performed an action. It is achieved mainly by digital signatures together with a trusted infrastructure that establishes key ownership. See [[Non-Repudiation]] and [[Public-Key-Infrastructure]].

A fifth goal, availability, is important in security generally but is not mainly a cryptographic goal. Cryptography can support it through designs that fail safely, but denial of service is usually handled at the network and system level.

The diagram below shows the goals and the primitives that commonly provide them.

```mermaid
flowchart TD
    G["Security goals"] --> C["Confidentiality"]
    G --> I["Integrity"]
    G --> A["Authentication"]
    G --> N["Non-repudiation"]
    G --> F["Freshness"]
    C --> C1["Symmetric and asymmetric encryption"]
    I --> I1["Hashes, MACs and AEAD tags"]
    A --> A1["MACs, signatures and challenge-response"]
    N --> N1["Signatures plus trusted key binding"]
    F --> F1["Nonces, timestamps and sequence numbers"]
    C1 --> X["A protocol combines the results"]
    I1 --> X
    A1 --> X
    N1 --> X
    F1 --> X
```

The diagram makes two points. First, no primitive serves every goal; each goal has its own mechanisms. Second, a real protocol combines them. TLS 1.3, for example, provides confidentiality through AEAD, integrity through the AEAD tag, server authentication through signatures and certificates, and freshness through random nonces in the handshake; see [[TLS-1.3]].

> [!note]+ Integrity without confidentiality is possible
>
> A signed plaintext message is readable by anyone but cannot be changed without detection. This is normal for software updates and public announcements. Confidentiality without integrity is also possible in the mathematical sense but is almost never acceptable in practice, because ciphertext can be manipulated. See [[Authenticated-Encryption]].

## Goals versus mechanisms versus properties

Three words are often mixed up, and separating them removes confusion.

A goal is what the system owner wants, expressed in ordinary language: "an attacker must not read the records."

A mechanism is the technical means: "encrypt the records with AES-256-GCM."

A security property is the formal statement proved about the mechanism: "no efficient attacker has more than negligible advantage in the indistinguishability game under chosen-plaintext attack."

A mechanism can satisfy a property without achieving the goal if the goal was stated incompletely. Encrypting a record does not stop an attacker who has stolen the key. It does not stop an attacker who reads the record from a log file before it is encrypted. It does not stop an attacker who changes the encrypted record in an unauthenticated mode. The property is true; the goal is not met.

This is why a security assessment examines the whole path from data creation to destruction. Cryptography protects representations of information at particular points, not information in the abstract. [[Threat-Models]] describes how to enumerate those points.

## Freshness and replay

Freshness is the property that a message or key is new and belongs to the current interaction. Without freshness, an attacker can record a valid message and replay it later. Encryption and signatures do not automatically prevent this: a signed message from last year is still a valid signed message today.

Freshness is achieved with random challenges, nonces, sequence numbers, or timestamps checked against a bounded window. The mechanism must be appropriate to the setting. A timestamp requires synchronised clocks; a sequence number requires reliable state; a random challenge requires an interactive protocol. See [[Nonces-and-Challenges]], [[Replay-Protection]], and [[Session-Keys]].

The relationship to forward secrecy is subtle. Forward secrecy protects past sessions from later key compromise; freshness prevents old messages from being accepted as new. A protocol can have one without the other. See [[Forward-Secrecy-DH]].

## Anonymity, unlinkability and privacy

Some systems need goals beyond the classic four.

Anonymity means that an observer cannot determine which party performed an action.

Unlinkability means that an observer cannot tell whether two actions came from the same party.

Privacy is a broader goal that includes limiting collection and use of data, not just hiding it on the wire.

Encryption alone provides weak anonymity at best, because network metadata and message sizes reveal patterns. Achieving unlinkability usually requires protocol-level measures such as fresh identifiers, padded message sizes, and mix networks. These are topics for later modules; see [[End-to-End-Encryption]] and [[Secure-Group-Communication]].

It is worth stating clearly that cryptography is a tool for privacy, not a complete privacy solution. A system that encrypts everything but logs every user action has made no privacy promise in the cryptographic sense.

## Non-repudiation as a special case

Non-repudiation deserves special mention because it is frequently misunderstood. In ordinary language it means that someone cannot deny something. In security engineering it means that a third party can be convinced of authorship without needing the alleged signer's cooperation.

A MAC cannot provide this. If Alice and Bob share a MAC key and Alice receives a message with a valid tag, she knows Bob could have produced it, but she cannot convince a judge, because she herself could have produced the same tag. The key is shared, so the evidence is not exclusive.

A digital signature can provide it, because only the signer holds the private key. But even a signature is not sufficient by itself: a third party must be able to bind the public key to the claimed identity. That binding is the job of certificates and public-key infrastructure. See [[Digital-Signatures]], [[MAC-vs-Digital-Signature]], and [[Public-Key-Infrastructure]].

> [!important]+ Non-repudiation is a system goal
>
> It needs a signature algorithm, secure key generation, a trusted key-to-identity binding, secure time stamping where required, and a verification procedure. No single primitive delivers it alone.

## Goals in specific systems

Different applications prioritise different goals, and seeing concrete cases helps make the abstraction useful.

A messaging application needs confidentiality of message content, integrity against modification, authentication of the correspondent, and forward secrecy so that a later device compromise does not expose old conversations. It may also need deniability, which is in tension with non-repudiation. See [[Signal-Protocol-Fundamentals]] and [[Double-Ratchet-Algorithm]].

A software update system needs integrity and authenticity above all, because the update file is usually public. Confidentiality is irrelevant; non-repudiation may matter for accountability. This is a direct application of the digital signature notes in Module 3.

A backup system needs confidentiality and integrity, plus the ability to recover keys years later. It may deliberately not need non-repudiation. The key retention problem is often harder than the encryption.

A voting system needs anonymity, integrity, and verifiability, with strong tensions between them. Cryptography contributes but cannot solve all of the operational and social requirements.

These examples show why a checklist of goals is more useful than a single label such as "secure." A system can be excellent for one use and unsuitable for another.

## Trade-offs and tensions

Goals can conflict.

Non-repudiation and deniability are opposites. A signature that proves authorship to a judge also prevents a sender from plausibly denying a message. Some messaging protocols deliberately avoid signatures for this reason, which is discussed with the secure messaging protocols in Module 5.

Confidentiality and auditability can conflict. An auditor who needs to inspect content requires access that weakens confidentiality.

Forward secrecy and simple key recovery can conflict. A system designed to recover old messages after a lost key sacrifices the property that a later compromise does not expose old sessions; see [[Perfect-Forward-Secrecy]].

Anonymity and accountability conflict. A system that cannot identify a misbehaving user has limited options for response.

Good design makes these trade-offs explicit rather than pretending all goals can be maximised simultaneously. The role of threat modelling is to decide which goals dominate in a given context; see [[Threat-Models]].

## Goals in formal security definitions

In modern cryptography a security goal is expressed as a game between a challenger and an attacker. The game makes the goal testable and prevents vague claims. Understanding the structure of these games makes the rest of the series much easier to follow.

A game has four parts. First, the system is initialised with a security parameter and randomly generated keys. Second, the attacker is given certain capabilities, such as access to an encryption oracle or the ability to choose messages. Third, the attacker tries to achieve a winning condition, such as distinguishing two messages or forging a tag. Fourth, the attacker's advantage is measured against a baseline such as random guessing.

For confidentiality, the winning condition is guessing a hidden bit correctly more often than chance. The corresponding equation was given in [[Confidentiality]]. For integrity and authentication, the winning condition is producing a valid tag or signature on a message that was not authorised. For non-repudiation, the same unforgeability game is used, with the additional requirement that the public key be bound to the claimed identity. See [[Digital-Signatures]].

The advantage of this style is that it exposes exactly what is assumed. A proof for a scheme secure against chosen-plaintext attackers says nothing about chosen-ciphertext attackers, because the second game gives the attacker an extra capability. A scheme proven unforgeable under chosen-message attack says nothing about confidentiality, because the winning condition is different. When a system needs several goals, it needs several proofs or one construction with a combined claim. See [[Adversary-Models]] and [[Computational-Security]].

A common beginner mistake is to read "secure" as a single ranking. It is not. Scheme A can be stronger than scheme B for confidentiality and weaker for integrity. Two schemes with the same security level can have very different resistance to implementation attacks. The game-based language replaces the ranking with a list of precise claims.

> [!note]+ Why games matter for engineers
>
> When a specification says a protocol provides authenticated encryption, the reader can immediately ask which game, which oracle access, and which advantage bound. That question is often enough to spot a misleading claim before any code is written.

## Goals in system design

Translating goals into a working system requires more than choosing algorithms. It requires deciding where each property is enforced and how failures are detected.

Start by listing the assets: the data, keys, credentials and identities that matter. Then list the adversaries and their capabilities, which is the work of [[Threat-Models]]. For each asset and adversary pair, ask which goals are at risk. A password database faces offline guessing, so the relevant goals are confidentiality of stored values and resistance to dictionary attacks. A software update faces malicious modification, so integrity and authenticity dominate.

Next, map each goal to a mechanism and record the mapping explicitly. A table with columns for asset, threat, goal, mechanism and residual risk is simple but effective. It makes omissions visible, such as a requirement for integrity with no mechanism assigned. It also makes trade-offs visible, such as a decision to accept metadata leakage in exchange for performance.

Then check the boundaries. A goal often fails where one component hands data to another. A signature verified by one service and trusted by another is only as strong as the interface between them. A key generated in one environment and imported into another may lose its protection. Cryptography protects mathematical objects; systems must preserve those protections across boundaries. See [[Protocol-Design-Principles]].

Finally, define how failure is handled. If integrity verification fails, does the system reject, log and continue, fall back to an insecure mode, or reveal why verification failed? Each choice has security consequences. Failing open defeats the check; revealing detailed errors creates an oracle; silent fallback enables downgrade attacks. See [[Authentication-Failure-Handling]] and [[Insecure-Error-Handling]].

These steps are not complicated, but they are often skipped. The result is a system that uses strong cryptography without achieving its security goals. The habit of naming goals is therefore the most valuable practical skill this module teaches.

## Summary

Security goals are explicit properties: confidentiality, integrity, authentication, non-repudiation, freshness, anonymity and others. Each is achieved by different mechanisms, and no primitive delivers them all. Goals differ from mechanisms and from formal properties, and they often trade off against one another. A system's security claim must list the goals it meets, the adversary assumed, and the mechanisms used, which is the subject of the following notes.

## References

- [RFC 4949: Internet Security Glossary, Version 2](https://www.rfc-editor.org/rfc/rfc4949) — Internet Engineering Task Force, 2007. Accessed 2026-11-24.
- [NIST SP 800-53 Revision 5: Security and Privacy Controls](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-53r5.pdf) — National Institute of Standards and Technology, 2020. Accessed 2026-11-24.
- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — Internet Engineering Task Force, 2018. Accessed 2026-11-24.
- [Handbook of Applied Cryptography, Chapter 1](https://cacr.uwaterloo.ca/hac/about/chap1.pdf) — Menezes, van Oorschot and Vanstone, CRC Press, 1996. Accessed 2026-11-24.
- [NIST SP 800-57 Part 1 Revision 5: Recommendation for Key Management](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-57pt1r5.pdf) — National Institute of Standards and Technology, 2020. Accessed 2026-11-24.
