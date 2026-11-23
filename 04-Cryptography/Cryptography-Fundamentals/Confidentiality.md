---
title: Confidentiality
aliases:
  - Confidentiality in Cryptography
  - Secrecy
tags:
  - cryptography
  - fundamentals
  - security-goals
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Confidentiality

> [!info]+ Key idea
>
> Confidentiality is the property that information is not made available to unauthorised parties. Cryptography provides it by encryption, but only under a stated adversary model, and only for the representation that is actually encrypted. Length, timing and metadata usually remain visible.

## Definition and scope

Confidentiality, often called secrecy, is the security goal that limits access to information to those who are authorised. In a cryptographic context it is achieved by transforming data so that an attacker who observes the transformed value cannot recover useful information about the original without the key.

The definition is deliberately about information, not about bytes. If an attacker learns that a message is either "yes" or "no" without learning which, confidentiality has been partially breached. If they learn the exact length of a password, they have gained information even if they cannot read it. This is why the formal definitions in modern cryptography are phrased in terms of the attacker's advantage at learning any partial information; see [[Computational-Security]].

Confidentiality is one of several goals listed in [[Security-Goals]]. It is distinct from integrity, which concerns unauthorised modification, and from authentication, which concerns origin; see [[Integrity]] and [[Authentication]]. A mechanism can provide one without the others. A signature does not hide the message, and encryption by itself does not reliably detect modification.

It is also distinct from access control. Access control decides who may open a file; encryption decides whether someone who obtained the file can read it. The two are complementary. A byte string on a disk with strict permissions is confidential only while those permissions hold; an encrypted byte string remains unreadable after the file is copied to an attacker's machine, provided the key is safe.

> [!note]+ Confidentiality is not the same as privacy
>
> Privacy is a broader social and legal goal that includes collection limits, consent and use restrictions. Cryptography supports privacy by protecting data in transit and at rest, but a system can be cryptographically confidential and still invasive. The broader topic belongs to the identity and access management domain.

## Formal definitions of secrecy

The oldest and strongest definition is perfect secrecy, introduced by Claude Shannon. A cipher has perfect secrecy if the ciphertext reveals no information at all about the plaintext, in the sense that the probability distribution of the plaintext is unchanged after observing the ciphertext:

$$\Pr[M = m \mid C = c] = \Pr[M = m]$$

Here $M$ is a random variable for the plaintext, $C$ a random variable for the ciphertext, $m$ a particular plaintext value, and $c$ a particular ciphertext value. The equation says that knowing $c$ does not change the probability that the message was $m$. Shannon showed that this requires a key at least as long as the message, used only once. The one-time pad achieves it; see [[One-Time-Pad]] and [[Information-Theoretic-Security]].

Perfect secrecy is impractical for most applications because of the key-distribution burden. Modern cryptography therefore uses computational secrecy. The standard notion is indistinguishability: an attacker who can encrypt chosen messages cannot tell which of two messages was encrypted. Formally, for a security parameter $\lambda$:

$$\left| \Pr[\mathcal{A}(1^\lambda, E(k, m_b)) = b] - \tfrac{1}{2} \right| \leq \text{negl}(\lambda)$$

Here $\mathcal{A}$ is any efficient attacker, $1^\lambda$ is the unary representation of the security parameter, $k$ a random key, $m_0$ and $m_1$ attacker-chosen messages of equal length, $b$ the challenger's secret bit, and $\text{negl}$ a negligible function. The definition is explained in [[Chosen-Plaintext-Attacks]] and [[Computational-Security]].

The word "equal length" matters. Most practical encryption schemes reveal message length, and the definition excludes the trivial attack of distinguishing a short message from a long one. Applications that need to hide length must pad messages to a fixed size; see [[Padding-Schemes]].

A stronger variant, indistinguishability under chosen-ciphertext attack, gives the attacker access to a decryption oracle as well. This matters for interactive protocols where an attacker can inject ciphertexts and observe responses; see [[Chosen-Ciphertext-Attacks]].

## Mechanisms that provide confidentiality

Symmetric encryption is the main tool. A block cipher with an appropriate mode processes fixed-size blocks; a stream cipher generates a keystream combined with the plaintext; see [[Block-Ciphers]], [[Stream-Ciphers]], [[Advanced-Encryption-Standard]], and [[ChaCha20]].

Public-key encryption allows encryption to a recipient whose public key is known, without sharing a secret in advance; see [[Public-Key-Encryption]] and [[RSA-OAEP]].

Hybrid encryption combines the two, using public-key cryptography to establish or wrap a symmetric key and symmetric encryption for the data; see [[Key-Encapsulation]].

Secret sharing splits a secret into parts distributed among parties so that only authorised subsets can reconstruct it. It provides confidentiality with a threshold property and is an advanced topic not covered by a dedicated note in this learning plan.

Steganography hides the existence of a message rather than its meaning. It is not a substitute for encryption, because a hidden message that is found is readable. It belongs to a different branch of security.

Key management is part of the mechanism, not an accessory. A strong cipher with a leaked key provides no confidentiality. The key lifecycle is described in [[Keys-and-Keyspaces]].

> [!warning]+ Encryption without integrity is fragile
>
> An attacker who cannot read a ciphertext may still be able to modify it in ways that cause predictable changes to the plaintext. Many systems have been broken this way. Use authenticated encryption so that confidentiality and integrity are delivered together; see [[Authenticated-Encryption]] and [[AEAD]].

## What confidentiality does not hide

Real systems leak information that the cipher is not designed to protect. Recognising these channels is essential for honest security claims.

Message length is the most common leak. Even AEAD preserves length, so an observer can infer whether a message is short or long, and in some applications can infer its content from length alone.

Timing reveals when a message was sent and how long an operation took. Traffic analysis can map communication patterns without reading any content.

Destination and routing metadata reveal who communicates with whom. Encryption of the payload does not hide the IP addresses unless a tunnelling or anonymity system is used.

File names, headers and protocol identifiers are usually outside the encrypted portion unless explicitly protected as associated data; see [[AEAD]].

Key identity is often exposed as a key identifier in the message, so an observer can tell which key was used even though they cannot read the content.

Access patterns in encrypted storage can reveal which records are queried. Protecting them requires additional mechanisms such as oblivious access, which is an advanced research area.

The following table summarises common channels.

| Channel | Hidden by ordinary encryption | Hidden by AEAD | Requires protocol-level measures |
|---|---|---|---|
| Message content | Yes | Yes | No |
| Equality of two messages | Only with randomised encryption | Yes | No |
| Message length | No | No | Padding or fixed sizes |
| Timing and volume | No | No | Traffic shaping |
| Destination and metadata | No | No | Tunnelling and anonymity systems |
| Modification of content | No | Yes | Already covered by AEAD |

The practical conclusion is that a confidentiality mechanism must be matched to the threat model. If the attacker is a passive network observer reading content, encryption is sufficient. If the attacker is an adversary performing traffic analysis, additional measures are required; see [[Threat-Models]] and [[Passive-and-Active-Attacks]].

```mermaid
flowchart TD
    D["Sensitive data"] --> E["Encryption"]
    E --> C["Ciphertext"]
    C --> P["Public channel or storage"]
    P --> A1["Attacker sees content?"]
    A1 -->|"No, key unknown"| B1["Content confidential"]
    P --> A2["Attacker sees length?"]
    A2 -->|"Yes"| B2["Length leaks unless padded"]
    P --> A3["Attacker sees timing?"]
    A3 -->|"Yes"| B3["Traffic pattern leaks"]
    P --> A4["Attacker modifies data?"]
    A4 -->|"Possible"| B4["Need integrity, so use AEAD"]
```

The diagram shows that encryption closes one question while leaving others open. Each additional concern requires an explicit control.

## Confidentiality across the data lifecycle

Data exists in several states, and confidentiality must be maintained in each.

At creation, secrets such as keys and tokens must be generated from a secure source and not written to logs; see [[Secure-Random-Number-Generation]].

In transit, protocols such as TLS 1.3 protect content with AEAD and establish keys with authenticated key exchange; see [[TLS-1.3]].

At rest, disk and database encryption protect against physical theft or unauthorized access to storage; see [[XTS]] for the disk-encryption mode.

In use, data exists in memory and registers. Cryptography offers limited protection here, which is why trusted execution environments and careful memory handling are used for high-value secrets; see [[Side-Channel-Attacks]].

At destruction, keys and data must be erased in a way that accounts for backups and copies. Encryption makes deletion of a key an effective way to render old ciphertext unreadable, a technique sometimes called crypto-shredding.

Each state has different attackers. A network attacker cannot read a disk; a disk thief cannot necessarily observe traffic; a compromised host defeats both. Threat modelling should consider each state separately; see [[Threat-Models]].

## Failure modes in practice

Confidentiality failures in real systems are usually mundane.

Using a broken or deprecated algorithm such as DES or RC4 invites direct attack; see [[Cryptographic-Standards-and-Recommendations]].

Using ECB mode leaks patterns in the plaintext; see [[ECB]].

Reusing a nonce in a stream cipher or GCM can reveal the XOR of two messages and compromise the authentication key; see [[Nonce-Reuse-Symmetric]].

Generating keys from a predictable source makes brute force trivial; see [[Weak-Random-Number-Generation]].

Storing keys near the encrypted data defeats the protection; see [[Insecure-Key-Storage]].

Leaking plaintext through error messages or logs bypasses encryption entirely; see [[Insecure-Error-Handling]].

Using a small key space or a low-entropy password makes exhaustive search feasible; see [[Keys-and-Keyspaces]] and [[Password-Cracking-Fundamentals]].

> [!important]+ Confidentiality is a chain
>
> It holds only if every link holds: generation, key management, algorithm choice, mode choice, nonce handling, implementation, and decommissioning. An attacker needs only one weak link. This is why standards and threat models matter as much as the mathematics of the cipher.

## Measuring confidentiality strength

Strength is expressed as a security level in bits, meaning the estimated work for the best known attack. A 128-bit level is the common baseline. Symmetric keys of 128 bits give approximately that level; 256-bit symmetric keys give more. RSA needs much longer keys for the same level, and elliptic-curve keys are shorter; see [[Cryptographic-Security-Levels]].

For the one-time pad, strength is unconditional and does not depend on attacker computing power; see [[Information-Theoretic-Security]]. For every practical scheme, strength is computational and could in principle be undermined by a future algorithmic breakthrough; see [[Computational-Complexity-in-Cryptography]].

Post-quantum considerations affect long-term confidentiality. Because an attacker can record ciphertext today and decrypt it later, applications with long secrecy lifetimes should migrate to post-quantum key establishment. The final standards are FIPS 203, 204 and 205; see [[Post-Quantum-Cryptography]] and [[ML-KEM]].

## Passive and active threats to confidentiality

The appropriate confidentiality mechanism depends on what the attacker can do. It is worth making this concrete.

A purely passive attacker records traffic without altering it. Encryption with a strong authenticated scheme protects content against this attacker, although length and timing still leak. This is the easiest threat to defend against and the one most early ciphers were designed for.

An active attacker can modify, inject, delete or replay messages. Confidentiality against an active attacker requires integrity as well, because manipulation can often be converted into disclosure. Padding-oracle attacks are the clearest example: the attacker sends deliberately malformed ciphertexts and learns plaintext from the pattern of errors; see [[Padding-Oracle-Attacks]] and [[Chosen-Ciphertext-Attacks]].

An attacker with access to the key is outside the model for confidentiality. Encryption cannot protect against someone who legitimately holds the key, which is why key custody and access control matter. Insider threats, compromised endpoints and stolen credentials defeat confidentiality without any attack on the algorithm; see [[Insecure-Key-Storage]].

An attacker with long-term storage can wait. Traffic recorded today may be decrypted years later if a key is recovered or if the public-key algorithm is broken by quantum computing. This is why long-lived confidentiality requires post-quantum key establishment, not just a long symmetric key; see [[Post-Quantum-Cryptography]] and the post-quantum motivation in [[Quantum-Computing-and-Cryptography]].

> [!important]+ Name the attacker before choosing the mechanism
>
> A scheme that is confidential against a passive observer can fail against an active one. A scheme that resists both is useless against a key thief. [[Adversary-Models]] formalises these distinctions.

## Confidentiality in layered systems

Confidentiality is often provided at several layers, and understanding which layer protects what prevents misplaced confidence.

At the application layer, a messaging service may encrypt each message with a per-message key so that the service operator cannot read content; see [[End-to-End-Encryption]]. This protects against a malicious server but not against a compromised endpoint.

At the transport layer, TLS protects the entire connection between processes; see [[TLS-1.3]]. This protects against network observers but not against an application that logs data before encryption or after decryption.

At the network layer, IPsec can protect traffic between hosts or networks without application changes; see [[IPsec]]. This protects packets in transit but not data at rest.

At the storage layer, disk or database encryption protects against physical theft and unauthorized file access; see [[XTS]].

These layers are complementary, not alternatives. A failure at one layer does not necessarily break the others, but it may remove the only protection for a particular threat. For example, transport encryption does not help when a backup is stolen from a storage service, and disk encryption does not help when an attacker observes traffic on the network.

When several layers are used, key separation becomes important. The same key must not be reused at different layers, because a value exposed at one layer could then be replayed at another. Derive distinct keys with clear labels; see [[Key-Derivation-Functions]] and [[Cross-Protocol-Attacks]].

## Honest statements about confidentiality

A useful confidentiality statement answers four questions. What data is protected? In which state, such as in transit or at rest? Against which adversary, with what capabilities? For how long, given the lifetime of keys and the threat of future cryptanalytic advances?

A statement that omits these questions is not necessarily false, but it is not useful. "We use AES-256" says nothing about the mode, nonce handling, key storage or metadata exposure. "Our messages are encrypted end to end" says nothing about whether metadata is visible or whether endpoint compromise is in scope. "Military-grade encryption" is not a technical claim at all.

A good statement sounds more like this: message content is encrypted with AES-256-GCM under per-session keys established by an authenticated key exchange; the scheme is intended to resist a network attacker who can observe and modify packets; message lengths and timing are not hidden; and the session keys are ephemeral so that later key compromise does not expose past sessions. Every clause can be checked. See [[Cryptographic-Security-Levels]] and [[Threat-Models]].

## Summary

Confidentiality limits information access to authorised parties and is provided by encryption under an explicit model. Perfect secrecy offers unconditional protection but needs a one-time key as long as the message; computational secrecy is practical and dominates real systems. Encryption leaves length, timing and metadata exposed, so matching the mechanism to the threat model is essential. Confidentiality must be maintained across the full data lifecycle, and failures usually arise from key management, nonce handling or implementation rather than from the core algorithm.

The next note, [[Integrity]], covers the complementary goal of detecting unauthorised change.

## References

- [Communication Theory of Secrecy Systems](https://doi.org/10.1002/j.1538-7305.1949.tb03624.x) — C. E. Shannon, Bell System Technical Journal 28(4), 1949. Accessed 2026-11-24.
- [RFC 4949: Internet Security Glossary, Version 2](https://www.rfc-editor.org/rfc/rfc4949) — Internet Engineering Task Force, 2007. Accessed 2026-11-24.
- [FIPS 197: Advanced Encryption Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.197.pdf) — National Institute of Standards and Technology, 2001. Accessed 2026-11-24.
- [NIST SP 800-38A: Block Cipher Modes of Operation](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-38a.pdf) — National Institute of Standards and Technology, 2001. Accessed 2026-11-24.
- [RFC 5116: An Interface and Algorithms for Authenticated Encryption](https://www.rfc-editor.org/rfc/rfc5116) — Internet Engineering Task Force, 2008. Accessed 2026-11-24.
- [NIST SP 800-57 Part 1 Revision 5: Recommendation for Key Management](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-57pt1r5.pdf) — National Institute of Standards and Technology, 2020. Accessed 2026-11-24.
