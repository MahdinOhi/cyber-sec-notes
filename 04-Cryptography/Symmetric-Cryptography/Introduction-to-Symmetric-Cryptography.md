---
title: Introduction to Symmetric Cryptography
aliases:
  - Symmetric Cryptography
  - Symmetric Encryption Introduction
tags:
  - cryptography
  - symmetric
  - foundations
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Introduction to Symmetric Cryptography

> [!info]+ Key idea
>
> Symmetric cryptography is the oldest and most widely used form of encryption, in which the same secret key is used both to encrypt a message and to decrypt it. It is the workhorse behind secure web traffic, disk encryption, and messaging, because it is fast and provides strong confidentiality when used correctly.

## What this note covers

This note introduces the branch of cryptography where the sender and receiver share one secret. It explains what symmetric cryptography is, where it came from, how it fits together with the other branches of the field, and why it remains essential even in a world of public-key cryptography. It also introduces the central difficulty that symmetric systems create: getting both parties the same secret key without anyone else learning it.

The note connects to many others in this module. The foundational idea of a shared secret is developed in [[Secret-Key-Encryption]]. The two great families of modern symmetric algorithms are [[Block-Ciphers]] and [[Stream-Ciphers]]. The classical ciphers that motivate modern design are collected under [[Classical-Cryptography]], and the mathematical language of security is in [[Information-Theoretic-Security]] and [[Computational-Security]].

## Definition and simple explanation

Symmetric cryptography is a method of encryption where the same secret key (a piece of information kept hidden from everyone except the communicating parties) is used for two opposite jobs:

- to transform a readable message into an unreadable one, called encryption (the job of the sender), and
- to transform the unreadable message back into the readable one, called decryption (the job of the receiver).

The word "symmetric" means "the same on both sides." Both sides must possess an identical copy of the key. If Alice wants to send a secret note to Bob, she locks it with a key, and Bob unlocks it with a copy of that same key. Anyone who sees the locked note but does not have the key should learn nothing useful about the original message.

The original readable message is called the plaintext. The scrambled result is called the ciphertext. The algorithm (the step-by-step procedure) that performs the transformation is called a cipher, and the exact behaviour of the cipher is controlled by the key. This vocabulary is defined carefully in [[Plaintext-and-Ciphertext]] and [[Encryption-and-Decryption]].

A useful everyday analogy is a locked box with a single key that both opens and closes it. Alice puts her letter in the box, snaps it shut with the key, and sends the box across a public channel. Bob uses his identical key to open it. A courier who carries the box can see it but cannot read the letter, because the courier has no key. The security rests entirely on keeping the key secret, not on hiding the box.

> [!important]+ The single most important rule
>
> In symmetric cryptography, the algorithm is assumed to be public and only the key is secret. This idea is called Kerckhoffs's principle (named after the nineteenth-century cryptographer Auguste Kerckhoffs) and is developed in [[Kerckhoffs-Principle]]. A design is considered weak if it depends on attackers not knowing how it works. Dependence on secrecy of the method is called security through obscurity and is covered in [[Security-Through-Obscurity]].

## A short history

Symmetric methods are by far the oldest. People have been hiding messages with shared secrets for thousands of years, long before computers existed.

- The Caesar cipher, used by Julius Caesar for military messages, shifts each letter by a fixed number of places. It is studied in [[Caesar-Cipher]].
- Substitution ciphers replace each letter with another according to a fixed rule, studied in [[Monoalphabetic-Substitution-Cipher]].
- Polyalphabetic ciphers, such as the Vigenere cipher, use several substitutions in rotation and were considered unbreakable for centuries. See [[Vigenere-Cipher]].
- Mechanical rotor machines, most famously the German Enigma of the Second World War, automated substitution with rotating wheels. Their defeat by Allied codebreakers is a landmark in the history of cryptanalysis.

All of these are classical ciphers, documented in [[Classical-Cryptography]] and in the classical section of this module. They are studied today not because anyone should use them, but because their failures teach the principles that modern ciphers obey.

The modern era begins in the 1970s. The United States National Bureau of Standards (now NIST) published the Data Encryption Standard, or DES, in 1977 as a federal standard. DES was the first widely deployed modern block cipher and is examined in [[Data-Encryption-Standard]]. When DES's 56-bit key became too small to resist brute-force search, Triple-DES (applying DES multiple times) was introduced as a temporary fix; see [[Triple-DES]]. In 2001 NIST replaced DES with the Advanced Encryption Standard, or AES, which remains the dominant symmetric algorithm today; see [[Advanced-Encryption-Standard]].

Alongside block ciphers, stream ciphers encrypt data one small unit at a time. The RC4 stream cipher was once common in web protocols but is now deprecated. The modern recommended stream cipher is ChaCha20, covered in [[ChaCha20]]. The history of these transitions is part of [[History-and-Evolution-of-Cryptography]].

## How symmetric encryption works at a high level

Every symmetric cipher, no matter how complicated inside, follows the same abstract shape. There are three inputs and one output on the encryption side.

The encryption function takes the plaintext $P$, the secret key $K$, and sometimes an extra public value such as an initialization vector or nonce, and produces the ciphertext $C$:

\[
C = E_K(P)
\]

Here $E$ is the encryption algorithm, and the subscript $K$ reminds us that the same algorithm with a different key gives a different result. The decryption function reverses the process:

\[
P = D_K(C)
\]

For the scheme to be useful, decryption with the correct key must always recover the original plaintext. This is called correctness, and it is written as:

\[
D_K(E_K(P)) = P
\]

In words: encrypt, then decrypt with the same key, and you get back exactly what you started with.

Two properties make a cipher secure in the sense that matters:

- Without the key, an attacker who sees $C$ cannot work out $P$. This is confidentiality, defined in [[Confidentiality]].
- The key space (the set of all possible keys, see [[Keys-and-Keyspaces]] and [[Randomness-and-Entropy]]) must be large enough that trying every key is infeasible. If a key has only $2^{40}$ possibilities, a determined attacker with modern hardware can search them all.

The diagram below shows the symmetric model, including the fact that the same key travels (by some secure means) to both parties while the ciphertext travels over a public channel.

```mermaid
flowchart LR
    A["Alice holds plaintext and key"] --> B["Encryption algorithm E"]
    K["Shared secret key K"] --> B
    K -.->|"delivered securely in advance"| D
    B -->|"ciphertext C over public channel"| C["Network or public channel"]
    C --> D["Decryption algorithm D"]
    D --> E2["Bob recovers plaintext"]
```

The dashed line is the key-distribution problem, and it is the defining weakness of pure symmetric systems. The solid lines are the part that works well: fast encryption of bulk data.

## Where symmetric cryptography is used today

Symmetric encryption protects enormous amounts of data because it is fast. Modern processors include special instructions (such as AES-NI on x86 chips) that make AES encryption extremely quick, often several gigabytes per second.

Common uses include:

- Transport security. The TLS protocol that secures HTTPS uses symmetric encryption (usually AES in Galois/Counter Mode, or ChaCha20 with Poly1305) to protect the actual web traffic. The symmetric key is agreed at the start of the connection using public-key methods; see [[TLS]] in the network security domain and [[AEAD]].
- Disk and file encryption. Tools such as LUKS on Linux and BitLocker on Windows encrypt stored data with a symmetric key derived from a passphrase or hardware secret.
- Messaging. Applications such as Signal encrypt messages with symmetric algorithms and change keys frequently.
- Wireless networks. Wi-Fi protected access uses symmetric ciphers to protect radio traffic.
- Password managers and password storage rely on symmetric encryption to keep stored secrets confidential (see [[Password-Hashing]] in Module 4 for the related but distinct topic of verifying passwords).

In almost every real protocol, symmetric encryption is combined with public-key cryptography. This is called a hybrid system. Public-key methods solve the key-distribution and authentication problem at the start of a session, and then symmetric methods do the fast bulk encryption. The reasoning is covered in [[Introduction-to-Public-Key-Cryptography]].

## Why symmetric cryptography is still necessary

A natural question is: if public-key cryptography solves key distribution, why bother with symmetric ciphers at all? The answer is speed and efficiency.

- Symmetric algorithms are typically thousands of times faster than public-key algorithms for the same amount of data.
- Symmetric keys are short (128 to 256 bits) compared with RSA keys (2048 to 4096 bits) or elliptic-curve keys (about 256 bits but with much more expensive operations).
- Symmetric algorithms have no expensive big-integer mathematics; they are built from simple operations such as substitution, bit permutation, and exclusive-OR (XOR).

Public-key cryptography is therefore used sparingly: to exchange a short symmetric key or to sign a small value. Symmetric cryptography carries the heavy load of encrypting the megabytes and gigabytes of actual data. The two approaches are complementary, not competitors.

## The two families of modern symmetric ciphers

Modern symmetric algorithms come in two broad shapes, both covered in this module.

A block cipher encrypts data in fixed-size chunks called blocks. For example, AES works on 128-bit (16-byte) blocks. The same key and the same block always produce the same ciphertext block, so a mode of operation is needed to safely encrypt messages longer than one block. Block ciphers are the subject of [[Block-Ciphers]], with modes such as [[ECB]], [[CBC]], and [[CTR]] later in this module.

A stream cipher generates a long pseudorandom keystream (a sequence of bits that looks random to anyone who does not know the key) and combines it with the plaintext one bit or one byte at a time, usually with XOR. Stream ciphers are the subject of [[Stream-Ciphers]], and modern examples include [[ChaCha20]].

Both families rely on the same deep design ideas: substitution and permutation (see [[Substitution-and-Permutation]]), and the principles of confusion and diffusion introduced by Claude Shannon (see [[Confusion-and-Diffusion]]). They are built as many repeated rounds, organised either as a Feistel network ([[Feistel-Networks]]) or a substitution-permutation network ([[Substitution-Permutation-Networks]]), with the round keys produced by a key schedule ([[Key-Scheduling]]).

## What can go wrong

The algorithms themselves are usually the strongest part of a symmetric system. Real-world failures almost always come from how they are used. This module collects the important traps.

- Reusing a nonce or initialization vector with the same key can completely break confidentiality in some modes. See [[Nonces]], [[Initialization-Vectors]], [[Counter-Management]], and [[Nonce-Reuse-Symmetric]].
- Using a mode that does not authenticate data allows an attacker to alter ciphertext in controlled ways, a property called malleability. See [[Authenticated-Encryption]] and [[AEAD]].
- Padding a message incorrectly, or revealing whether padding was valid, creates a padding oracle that can decrypt data without the key. See [[Padding-Schemes]] and [[Padding-Oracle-Vulnerabilities]].
- Using a weak or repeated key, or generating keys with a poor random number source, defeats even a perfect cipher. See [[Secure-Random-Number-Generation]] and [[Weak-Random-Number-Generation]] in Module 6.
- Reusing the key of a one-time pad destroys its perfect security entirely. See [[One-Time-Pad]].

The study of how these systems fail is cryptanalysis, introduced in [[Introduction-to-Cryptanalysis]]. The classical ciphers later in this module are the cleanest place to see cryptanalysis in action, because their weaknesses can be demonstrated by hand.

## Standards and recommendations

For new systems, current guidance is unambiguous. Use AES (with 128- or 256-bit keys) in an authenticated mode such as Galois/Counter Mode, or use ChaCha20 with Poly1305. Both are recommended by NIST and by the IETF respectively, and both are supported in modern TLS 1.3. The relevant standards are FIPS 197 for AES and RFC 8439 for ChaCha20-Poly1305.

Two legacy algorithms must not be chosen for new systems. DES has a 56-bit key that can be brute-forced, and Triple-DES is deprecated by NIST for new encryption applications and is limited to legacy use. They are documented here for historical and educational understanding only. RC4, Blowfish (for new designs with large files), and unauthenticated modes are also best avoided; the modern recommendations are in [[Cryptographic-Standards-and-Recommendations]].

> [!warning]+ Educational use only
>
> The classical ciphers and tiny examples in this module are intentionally weak and exist only to make the mathematics visible. Never use them to protect real information. A Caesar shift or a hand-built substitution cipher offers no meaningful confidentiality against even a beginner.

## The key-distribution problem in depth

Symmetric cryptography has one structural weakness: before two parties can communicate securely, they must already share a secret. This is the key-distribution problem, and it is worth understanding precisely because it explains why public-key cryptography was invented and why hybrid systems are the norm.

Imagine Alice and Bob have never met and want to exchange encrypted email over the internet. If they use only symmetric encryption, one of them must generate a key and send it to the other. But any channel they use to send the key is itself insecure: if an attacker can read the channel, the attacker reads the key, and the encryption is worthless. They would need a secure channel to establish the key, but the whole point of the encryption is to create a secure channel where none exists. This circular dependency is the key-distribution problem.

Historically, the problem was solved physically. Diplomatic couriers carried one-time pads in locked briefcases. Military commanders distributed key material by hand before operations. Bank networks used trusted couriers to deliver master keys to automated teller machines. These approaches work but are slow, expensive, and do not scale to millions of internet users who have never met.

Public-key cryptography, introduced in the 1970s, breaks the circle. Alice can publish a public key that anyone can use to encrypt a message to her, while only she holds the matching private key. Bob uses Alice's public key to encrypt a short symmetric key, sends it, and Alice decrypts it with her private key. From that point on, both use fast symmetric encryption for the bulk data. This is the hybrid model introduced in [[Introduction-to-Public-Key-Cryptography]] and used by TLS.

Even with public-key cryptography, the symmetric key still matters. It is generated freshly for each session, which gives forward secrecy when combined with ephemeral key exchange: compromising a long-term private key later does not reveal past session keys. See [[Forward-Secrecy-DH]] and [[Perfect-Forward-Secrecy]].

## Common misconceptions

Several misunderstandings recur when students first meet symmetric cryptography.

A key is not a password. Passwords are human-chosen and usually low-entropy; keys are random bit strings chosen from a huge space. Systems that use a password directly as an encryption key are weak unless a password-based key derivation function is used first; see [[Password-Hashing]] in Module 4.

Encryption is not authentication. A ciphertext proves that someone with the key produced it, but since both parties have the key, it does not prove which one. Digital signatures or message authentication codes are needed for that; see [[Message-Authentication-Codes]].

A long key does not fix a bad design. The classical ciphers illustrate this dramatically: the Vigenere cipher has a large key space but is broken by statistics, and the Hill cipher uses linear algebra that can be inverted with a few known plaintexts.

Obscurity is not security. Hiding the algorithm may slow a casual observer, but a published algorithm that resists public analysis is far stronger; see [[Kerckhoffs-Principle]] and [[Security-Through-Obscurity]].

## Practical guidance for choosing a symmetric algorithm

For a new application, the decision is usually straightforward. Use AES in Galois/Counter Mode when AES hardware acceleration is available, which is true on most servers and modern desktop and mobile processors. Use ChaCha20 with Poly1305 on devices without AES acceleration, where it is faster and constant-time in software. Both provide authenticated encryption, so they protect both confidentiality and integrity; see [[AEAD]].

Avoid ECB mode in every circumstance, because it leaks patterns. Avoid CBC and CTR unless you are implementing a well-understood protocol that handles IVs and authentication correctly. Never use DES, 3DES, RC4, or any classical cipher. Do not design a custom cipher: even experienced cryptographers routinely find flaws in home-made constructions, and the standard algorithms have received decades of analysis.

Key and nonce generation should come from a cryptographically secure random source. In Python, use the `secrets` module, not `random`. Nonces must be unique per key; see [[Nonces]] and [[Secure-Random-Number-Generation]].

## Summary

Symmetric cryptography uses one shared secret key for both encryption and decryption. It is ancient, fast, and still essential, forming the bulk-encryption layer of nearly every secure protocol. Its strength comes from well-designed algorithms and large random keys, and its central practical difficulty is distributing the key securely, a problem usually solved by combining symmetric methods with public-key methods in a hybrid system. The rest of this module opens the black box: first the design principles, then the classical teaching ciphers, then DES and Triple-DES, and finally the modern algorithms and modes that should actually be deployed.

## References

- [FIPS 197: Advanced Encryption Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.197.pdf) — National Institute of Standards and Technology, 2001. Accessed 2026-11-24.
- [NIST SP 800-38A: Recommendation for Block Cipher Modes of Operation](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-38a.pdf) — National Institute of Standards and Technology, 2001. Accessed 2026-11-24.
- [RFC 8439: ChaCha20 and Poly1305 for IETF Protocols](https://www.rfc-editor.org/rfc/rfc8439) — IETF, 2018. Accessed 2026-11-24.
- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — IETF, 2018. Accessed 2026-11-24.
- [Cryptography and Network Security: Principles and Practice](https://www.pearson.com/en-us/subject-catalog/p/cryptography-and-network-security-principles-and-practice/P200000003364) — William Stallings, Pearson, 8th edition, 2022. Accessed 2026-11-24.
- [Introduction to Modern Cryptography](https://www.cryptoplexity.org/) — Jonathan Katz and Yehuda Lindell, CRC Press, 3rd edition, 2020. Accessed 2026-11-24.
- [The Code Book](https://www.simonsingh.net/The_Black_Chamber/) — Simon Singh, Anchor, 1999. Accessed 2026-11-24.
