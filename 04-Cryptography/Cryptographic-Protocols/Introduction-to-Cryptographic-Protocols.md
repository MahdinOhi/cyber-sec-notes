---
title: Introduction to Cryptographic Protocols
aliases:
  - Crypto Protocols
  - Security Protocols
tags:
  - cryptography
  - protocols
  - fundamentals
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Introduction to Cryptographic Protocols

> [!info]+ Key idea
>
> A cryptographic protocol is an agreed sequence of messages and rules that lets two or more parties achieve a security goal using cryptographic primitives. The primitives provide the mathematical tools, while the protocol decides who sends what, in which order, and with which checks, and it is the protocol that usually fails in practice.

---

> [!note]+ Standards status
>
> TLS 1.3 was originally specified in RFC 8446 (August 2018). The current specification is RFC 9846 (July 2026), a backward-compatible minor update that keeps the version number 1.3 and obsoletes RFC 8446. Among other clarifications, RFC 9846 forbids reusing key shares between connections, forbids negotiating TLS 1.0 and TLS 1.1, makes a key update before the usage limit a MUST, limits the number of KeyUpdate messages, adds the general_error alert, and replaces the term master secret with main secret. Section numbers quoted from RFC 8446 correspond to the same material in RFC 9846.

## 1. What a Cryptographic Protocol Is

A cryptographic protocol is a distributed algorithm. Several participants, called principals or parties, exchange messages over a communication channel and each one follows a locally defined set of rules. The rules say what a party may send in a given situation, what it must check when a message arrives, and what state it must remember between steps. When all parties follow the rules, some goal is achieved, such as agreeing on a secret key or proving an identity.

The word protocol is borrowed from diplomacy. A diplomatic protocol defines who speaks first, which credentials are presented, and how a treaty is signed. A cryptographic protocol does the same thing with bits. It defines the order of messages, the format of each message, and the cryptographic checks that make cheating detectable.

It helps to separate three layers of description.

- The primitive layer contains individual mathematical tools such as a block cipher, a hash function, a digital signature, or a key-agreement scheme. These are covered in [[Cryptographic-Primitives]], [[Digital-Signatures]], and [[Key-Agreement]].
- The protocol layer combines those tools into a multi-step conversation with security goals. Examples include TLS, SSH, IPsec, and the Signal protocol.
- The application layer uses the established secure channel. [[HTTPS]], secure email, and instant messaging sit here.

A protocol can be secure only if its primitives are secure, but secure primitives do not automatically produce a secure protocol. This distinction is the central lesson of Module 5.

> [!important]+ The whole is harder than the parts
>
> A strong cipher used in the wrong order, with the wrong identity bound to the key, or without a freshness check can give an attacker everything. Most real-world cryptographic failures are protocol failures, not breaks of AES, SHA-2, or elliptic curves.

---

## 2. Why Protocols Are Needed

Consider two people, Alice and Bob, who want to talk privately over an untrusted network. They each have access to excellent cryptographic primitives. Alice can encrypt with AES-GCM, Bob can verify an ECDSA signature, and both can compute a hash. What is still missing?

- They must agree on which algorithms to use. This is negotiation.
- They must agree on which keys to use, and each must be sure the other actually has the matching key. This is key establishment and key confirmation.
- They must know that the party on the other end is really Bob and not an attacker relaying the conversation. This is authentication.
- They must be sure that a message recorded yesterday cannot be replayed today. This is freshness and replay protection.
- They must keep state: what has been sent, what has been received, which keys are active, and when a key must be replaced. This is state management.

None of these is provided by a single primitive. A hash function does not know about time. A signature does not know which connection it belongs to unless the protocol puts that information into the signed data. A cipher does not know whether the key it was given was agreed with the right person.

A protocol supplies the context that primitives lack. It binds keys to identities, binds messages to a conversation, and orders operations so that a cheater cannot gain an advantage by reordering or omitting steps.

---

## 3. Security Goals of Protocols

Different protocols pursue different goals. The following list appears throughout this module and in the TLS notes.

### 3.1 Authentication

Authentication means proving an identity or the origin of data. In entity authentication, a party demonstrates that it is the principal it claims to be. In data-origin authentication, a message carries proof of who created it. TLS authenticates the server with a certificate and optionally the client with a client certificate; see [[Authentication-Protocols]] and [[Mutual-TLS]].

### 3.2 Confidentiality

Confidentiality keeps data secret from parties who are not intended to read it. A protocol achieves this by deriving traffic keys known only to the legitimate participants and using them with an authenticated cipher. See [[Confidentiality]] and [[AEAD-in-TLS]].

### 3.3 Integrity

Integrity means that any modification of a message in transit is detected. Modern protocols use authenticated encryption ([[AEAD]]) so that encryption and integrity come from one primitive rather than two separately combined mechanisms.

### 3.4 Key Confirmation

Key confirmation is the property that one party can prove to the other that it possesses the same shared secret. In TLS the Finished message is the key-confirmation step: it is a MAC over the whole handshake using a key derived from the freshly established secret. If an attacker altered any earlier message, the two sides would compute different transcripts and the MAC would fail. See [[Finished-Messages]].

### 3.5 Freshness and Replay Protection

Freshness means that a message or key belongs to the current execution of the protocol, not to an old one. Nonces, timestamps, and sequence numbers provide freshness. Without them an attacker can record a valid authentication exchange and replay it later; see [[Nonces-and-Challenges]] and [[Replay-Protection]].

### 3.6 Forward Secrecy

Forward secrecy means that compromise of a long-term key today does not reveal past session keys. It is achieved by using ephemeral (short-lived) key exchange for each session, so that the long-term key is used only for authentication. See [[Perfect-Forward-Secrecy]] and [[Perfect-Forward-Secrecy-TLS]].

---

## 4. The Adversary: Dolev-Yao and Beyond

Protocol analysis assumes a powerful attacker. In the Dolev-Yao model, named after Danny Dolev and Andrew Yao, the attacker completely controls the network.

- The attacker can read, copy, delay, and delete any message.
- The attacker can inject fabricated messages and modify messages in transit.
- The attacker can combine and decompose messages it has seen, and can encrypt or decrypt only with keys it knows.
- Cryptography is treated as an ideal black box: the attacker cannot invert a hash or break a cipher unless it has the key.

This model is deliberately pessimistic. If a protocol is secure when the attacker controls the entire network, it should also be secure when the attacker is merely able to sniff Wi-Fi. The model does not cover implementation bugs such as buffer overflows, side channels, or bad random number generators, which are analyzed in Module 6.

A weaker but very common attacker is the honest-but-curious participant: a legitimate party that follows the protocol but tries to learn extra information from the messages it sees. Protocol designers often add privacy properties, such as encrypting as much of the handshake as possible in TLS 1.3, to limit what even a passive observer learns.

> [!note]+ What the model does not cover
>
> The Dolev-Yao model says nothing about password guessing against a weak pre-shared key, about timing leaks in a signature implementation, or about a compromised endpoint. Those require separate analysis. [[Formal-Protocol-Analysis]] explains both the power and the limits of the model.

---

## 5. A First Protocol: Unauthenticated Diffie-Hellman

To see how protocol rules matter, start with a simple key exchange. Diffie-Hellman ([[Diffie-Hellman-Key-Exchange]]) lets two parties agree on a shared secret over a public channel.

Let $p$ be a large prime and $g$ a generator of a subgroup of $\mathbb{Z}_p^*$. Alice chooses a random secret $a$ and sends $A = g^a \bmod p$. Bob chooses a random secret $b$ and sends $B = g^b \bmod p$. Alice computes $K = B^a \bmod p$ and Bob computes $K = A^b \bmod p$. Both equal $g^{ab} \bmod p$.

The mathematics is correct, but the protocol is incomplete. An attacker Mallory can sit in the middle.

```mermaid
sequenceDiagram
    participant A as "Alice"
    participant M as "Mallory"
    participant B as "Bob"
    A->>M: "A = g^a mod p"
    M->>B: "A' = g^x mod p"
    B->>M: "B = g^b mod p"
    M->>A: "B' = g^y mod p"
    Note over A,M: "Alice thinks she shares g^(ay) with Bob"
    Note over M,B: "Bob thinks he shares g^(xb) with Alice"
```

Alice and Bob derive different keys, and Mallory derives both. The protocol lacks authentication: neither side checks who sent the share. Adding a digital signature over the exchanged values, or using certificates as TLS does, binds the share to an identity. This is the idea behind [[Authenticated-Key-Exchange]] and [[Man-in-the-Middle-DH]].

---

## 6. The Anatomy of a Protocol Message

Most protocol messages have three parts: a fixed header, a set of parameters, and optional extensions. TLS is a good example. Its ClientHello contains a legacy version field, a 32-byte random value, a session identifier, a list of cipher suites, a compression list, and a variable-length extension block. Each extension is a type-length-value record, so new features can be added without redesigning the message. See [[Protocol-Messages]] and [[TLS-Extensions]].

Three rules make such a design work.

- Every field must have an unambiguous encoding. Length-prefixed or fixed-size fields avoid ambiguity.
- The receiver must validate every field before using it. Unexpected values should cause a clean failure, not a best guess.
- The bytes of the message, including type and length headers, must be fed into a transcript hash when the protocol uses one. TLS does this for the Finished message and the CertificateVerify signature.

A transcript hash ([[Hash-Properties]]) is a hash over the concatenation of all previous handshake messages. It gives a compact, tamper-evident fingerprint of the conversation so far. If an attacker changes one byte anywhere in the handshake, the transcript hash changes and all later checks fail.

---

## 7. Phases of a Secure Channel Protocol

Many protocols, including TLS 1.3, can be divided into three phases.

1. Negotiation and key exchange. The parties exchange capabilities and contribute keying material. In TLS 1.3 this is the ClientHello and ServerHello exchange, including key_share.
2. Parameter confirmation and authentication. The parties confirm the negotiated parameters, present credentials, and prove possession of the corresponding private keys. In TLS 1.3 this is EncryptedExtensions, Certificate, CertificateVerify, and Finished.
3. Data protection. The parties use traffic keys derived from the established secret to protect application data. TLS 1.3 uses AEAD record protection with sequence-number-derived nonces.

This phase structure is visible in the TLS 1.3 message diagram in [[TLS-1.3]] and [[TLS-Handshake]]. Other protocols use different message names but the same logic. SSH, for example, exchanges a version banner, performs a key exchange, then authenticates over the encrypted channel.

---

## 8. A Map of Protocol Families

The protocols studied in this course fall into several families.

| Family | Goal | Examples | Main note |
|---|---|---|---|
| Key establishment | Agree on a shared secret | Diffie-Hellman, ECDH, KEMs | [[Key-Establishment]] |
| Authentication | Prove an identity | Challenge-response, Kerberos | [[Authentication-Protocols]] |
| Secure channel | Protect a stream of data | TLS, SSH, IPsec | [[Introduction-to-TLS]], [[TLS]] |
| Group messaging | Secure communication among many parties | Signal, Double Ratchet | [[Signal-Protocol-Fundamentals]] |
| Identity infrastructure | Distribute and validate public keys | X.509, DNSSEC | [[Public-Key-Infrastructure]] |
| Authorization | Decide what an authenticated party may do | OAuth 2.0, OpenID Connect | [[OAuth2-Security]] |

The remaining notes in this module follow the same path: first the general principles that apply to all protocols, then TLS 1.3 as a detailed case study, then a survey of other protocol families.

---

## 9. How Protocols Fail

History gives a repeatable list of protocol mistakes. Each has a dedicated note later in the module.

- Negotiating down to a weak version or cipher because an attacker blocked the strong options. See [[Downgrade-Attacks]].
- Using the same key for two different purposes, such as encryption and authentication. See [[Protocol-Design-Principles]] and [[Key-Establishment]].
- Omitting freshness, so an old message is accepted again. See [[Replay-Protection]].
- Authenticating a key but not the identity it belongs to, enabling key substitution.
- Extending a protocol with new fields that older implementations silently ignore. See [[Protocol-Versioning]].
- Assuming that encryption implies authentication. See [[Authenticated-Encryption]].
- Letting the order of messages be controlled by the attacker, so that a message intended for one phase is interpreted in another. This is a protocol-confusion or cross-protocol attack.

TLS 1.3 was designed specifically to remove many of these opportunities: it removed legacy algorithms, encrypted nearly all handshake messages, made version negotiation explicit, and derived separate keys for every direction and purpose.

---

## 10. How to Read a Protocol Specification

A specification such as RFC 8446 contains four kinds of information that should be read differently.

- Normative requirements use words such as MUST, SHOULD, and MAY. A MUST is part of interoperability and security.
- Presentation language describes the exact byte layout of messages. It is not executable code but a precise notation for fields and lengths.
- Diagrams show message flows and state machines. They are summaries, not complete specifications; the surrounding text defines the mandatory checks.
- Security considerations explain the threats the designers considered and the limits of the guarantees.

When studying a protocol, follow one message at a time and ask three questions. What does the sender know at this point? What does the receiver check before accepting it? Which secrets exist on each side, and how were they derived? Those questions are the thread that runs through all 35 notes in this module.

---

## 11. Summary

A cryptographic protocol turns primitives into a security service by defining message order, message format, and checks. Its goals include authentication, confidentiality, integrity, key confirmation, freshness, and forward secrecy. The attacker is assumed to control the network, so any unchecked message is potentially hostile. TLS is the most widely deployed example and the main case study of this module, but the reader is asked not to duplicate the general protocol description in [[TLS]]; this module explains the cryptographic message-level mechanics that note intentionally summarizes.

---

## 12. A Short Worked Scenario

To make the abstract discussion concrete, consider a small manufacturing company that wants its sensors to send readings to a central server. The engineering team first proposes encrypting each reading with AES-GCM using a key compiled into every sensor. This is a primitive, not a protocol. There is no answer to several questions. Which sensor sent a reading? What happens if an attacker records a reading and sends it again? If one sensor is stolen, how is its key replaced? How do readings from two different installations stay separate?

A protocol design answers each question. Each sensor receives a unique certificate with a private key held in a secure element. The sensor opens a TLS 1.3 connection, contributes an ephemeral key share, verifies the server certificate, signs the transcript with its own key, and sends its readings under traffic keys derived from that handshake. The server maps the client certificate to a device identity. Replays fail because record sequence numbers are implicit in the AEAD nonce. A stolen device is handled by revoking one certificate, not by replacing every key.

Notice that no new cryptographic primitive was invented. The improvement came from defining roles, adding a transcript-bound proof, using fresh keys per connection, and deciding what identity means. This is the work of a protocol.

The same scenario also illustrates why protocol thinking matters for the reader of this vault. When you encounter a security product, ask which messages prove which claims and which keys were fresh. If a vendor says "military-grade encryption" but cannot describe the authentication and freshness properties, the description is incomplete regardless of the cipher used.

---

## 13. Common Misconceptions

A first misconception is that encrypting a message authenticates it. An unauthenticated cipher can be malleable, and a modified ciphertext may decrypt to a different plaintext. [[Authenticated-Encryption]] explains why confidentiality and integrity should come from one primitive.

A second misconception is that a protocol is secure if each step uses a strong algorithm. The unauthenticated Diffie-Hellman example earlier in this note disproves this: the mathematics was sound and the conversation was completely compromised.

A third misconception is that keeping the protocol secret improves security. [[Security-Through-Obscurity]] explains why public review is stronger, and [[Formal-Protocol-Analysis]] shows that automated tools need a precise public model to be useful.

A fourth misconception is that a successful connection proves a human identity. It proves control of a key or secret. Applications that need user identity must authenticate the user separately.

---

## References

- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — IETF, 2018. Original specification, obsoleted by RFC 9846. Accessed 2026-11-24.
- [RFC 9846: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc9846) — IETF, July 2026. Current specification, backward-compatible minor update of RFC 8446. Accessed 2026-11-24.
- [RFC 9325: Recommendations for Secure Use of Transport Layer Security and Datagram Transport Layer Security](https://www.rfc-editor.org/rfc/rfc9325) — IETF, 2022. Accessed 2026-11-24.
- [RFC 5246: The Transport Layer Security (TLS) Protocol Version 1.2](https://www.rfc-editor.org/rfc/rfc5246) — IETF, 2008. Accessed 2026-11-24.
- [RFC 5116: An Interface and Algorithms for Authenticated Encryption](https://www.rfc-editor.org/rfc/rfc5116) — IETF, 2008. Accessed 2026-11-24.
- [NIST SP 800-52 Rev. 2: Guidelines for the Selection, Configuration, and Use of Transport Layer Security Implementations](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-52r2.pdf) — NIST, 2019. Accessed 2026-11-24.
- [RFC 4949: Internet Security Terms and Definitions](https://www.rfc-editor.org/rfc/rfc4949) — IETF, 2007. Accessed 2026-11-24.
