---
title: Introduction to Cryptography
aliases:
  - Intro to Cryptography
  - What is Cryptography
tags:
  - cryptography
  - fundamentals
  - introduction
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Introduction to Cryptography

> [!info]+ Key idea
>
> Cryptography is the engineering discipline of building communication and storage systems that remain trustworthy even when an adversary can observe, record, and manipulate the underlying data. It does this by replacing physical trust with mathematical trust based on keys, algorithms, and explicitly stated assumptions.

## Why this note exists

Most people meet cryptography as a lock icon in a browser. That image is useful but shallow. It hides the real subject: cryptography is a way of reasoning about adversaries. When you send a message, you cannot control who sees the network packets, who copies the database backup, or who records the ciphertext today and waits ten years for a quantum computer. Cryptography accepts that the attacker is powerful and asks a narrower question: what can we still guarantee?

This note sets the vocabulary and the mental model for the entire series. It explains what cryptography is, what problems it solves, how a cryptographic system is put together, and how to read the rest of the textbook. It intentionally stays at the level of ideas and simple examples. The mathematics, algorithm internals, and attack techniques come later in [[Modular-Arithmetic]], [[Entropy]], [[Advanced-Encryption-Standard]], and the other planned notes listed in the learning plan.

A warning about depth: this note is long because the foundations deserve long treatment. It is not padded. Every section answers a question a beginner actually asks, and each abstraction is introduced only after a concrete example.

## A working definition

A compact definition is this: cryptography is the study and practice of techniques for protecting information by transforming it into an unreadable or unverifiable form, and for reversing or checking that transformation only by parties who possess the right secret.

That sentence contains four ideas that will reappear throughout the series.

First, protection is achieved by transformation, not by hiding the medium. You do not hide the letter; you change its content so that the letter is meaningless to anyone without the key.

Second, the transformation is reversible or checkable only with additional information called a key. A key is a relatively short secret value that parameterises an algorithm. The same algorithm with a different key produces a completely different result. [[Keys-and-Keyspaces]] develops this fully.

Third, the definition is about parties and permissions, not just mathematics. Cryptography always involves at least a sender, a receiver, and an implied attacker. The attacker is part of the design brief. This is why [[Threat-Models]] and [[Adversary-Models]] come early in the series.

Fourth, cryptography is an engineering discipline. A mathematically perfect design can still fail because of a random number generator, an error message, a reused value, or an incorrect key length. The style guide for this series calls this the difference between a primitive on paper and a deployed system, and it is why [[Secure-Random-Number-Generation]] and [[Cryptographic-Standards-and-Recommendations]] exist.

> [!note]+ Cryptography is not only about secrecy
>
> Many beginners equate cryptography with encryption. Encryption is only one branch. Modern cryptography also covers integrity checking, authentication, digital signatures, key exchange, randomness generation, and protocols that combine all of these. [[Security-Goals]] lists the full set.

## The four questions cryptography answers

Every cryptographic mechanism answers one or more of the following questions.

1. Who is allowed to read this? This is the confidentiality question, answered by encryption and access control. See [[Confidentiality]].
2. Has this data been changed? This is the integrity question, answered by hash functions, message authentication codes, and authenticated encryption. See [[Integrity]].
3. Who or what created this data? This is the authentication question, answered by MACs, digital signatures, and challenge-response protocols. See [[Authentication]].
4. Can the creator later deny having created it? This is the non-repudiation question, answered mainly by digital signatures supported by a trusted infrastructure. See [[Non-Repudiation]].

A fifth question has become central in the last two decades: will today's secret still be secret tomorrow? This is the question of forward secrecy and post-quantum security, covered in [[Forward-Secrecy-DH]], [[Perfect-Forward-Secrecy]], and [[Post-Quantum-Cryptography]].

These questions are independent in principle but coupled in practice. A system that encrypts well but does not authenticate its ciphertext can be manipulated by an attacker who flips bits without reading the content. This is the classic reason unauthenticated encryption is considered incomplete protection, and it is why modern constructions combine confidentiality and integrity into authenticated encryption, as discussed in [[Authenticated-Encryption]].

## A first concrete example

To make the definition concrete, consider a message that must be sent across an unreliable channel. The sender has a message $m$ and a secret key $k$. An encryption algorithm $E$ produces a ciphertext $c$:

$$c = E(k, m)$$

The receiver, who holds the same key, applies a decryption algorithm $D$:

$$m = D(k, c)$$

Here $m$ is the plaintext, the original readable message; $c$ is the ciphertext, the transformed unreadable message; $k$ is the key, a short secret that selects the particular transformation; $E$ is the encryption algorithm, a public procedure describing how to transform; and $D$ is the decryption algorithm, the inverse procedure. The pair $(E, D)$ together with a key space and a message space is called a cipher or cryptosystem, defined more carefully in [[Cryptographic-Algorithms]].

The important structural point is that $E$ and $D$ are assumed to be public. Only $k$ is secret. This principle, called Kerckhoffs's principle, is explored in [[Kerckhoffs-Principle]]. Its opposite, relying on the secrecy of the algorithm itself, is [[Security-Through-Obscurity]] and is considered a design error in modern cryptography.

The following diagram shows the complete communication picture, including the attacker. The attacker sees the ciphertext but is assumed not to know the key.

```mermaid
flowchart LR
    A["Sender Alice"] -->|"plaintext m"| B["Encryption E"]
    K["Secret key k"] --> B
    B -->|"ciphertext c"| C["Public channel"]
    C -->|"ciphertext c"| D["Decryption D"]
    K2["Same key k"] --> D
    D -->|"plaintext m"| E["Receiver Bob"]
    C -.->|"observed and stored"| F["Attacker Eve"]
    F -.->|"tries to recover m or k"| G["Cryptanalysis"]
```

In this diagram Alice and Bob share a key before communication begins. That pre-sharing is the central practical difficulty of symmetric cryptography and motivates public-key cryptography, where keys come in pairs and only one half must be kept secret. [[Modern-Cryptography]] traces that transition.

### An educational implementation and why it is insecure

The code below implements the simplest historical substitution cipher. It is included only to make the transformation visible. It is not secure, must never be used for real data, and is labelled accordingly.

```python
# EDUCATIONAL ONLY - Caesar shift cipher, insecure for any real use.
# Objective: show that "encryption" is just a reversible transformation
# parameterised by a key. Dependencies: none, Python 3.11+.

ALPHABET_SIZE = 26  # English alphabet; toy parameter, not a security choice


def caesar_encrypt(plaintext: str, shift: int) -> str:
    """Shift each uppercase letter forward by `shift` positions."""
    result = []
    for ch in plaintext.upper():
        if "A" <= ch <= "Z":
            offset = ord(ch) - ord("A")
            shifted = (offset + shift) % ALPHABET_SIZE
            result.append(chr(ord("A") + shifted))
        else:
            result.append(ch)
    return "".join(result)


def caesar_decrypt(ciphertext: str, shift: int) -> str:
    """Reverse the shift by subtracting the key."""
    return caesar_encrypt(ciphertext, -shift)


if __name__ == "__main__":
    message = "CRYPTOGRAPHY IS INTERESTING"
    key = 3  # toy key: only 25 useful possibilities
    encrypted = caesar_encrypt(message, key)
    print("Plaintext :", message)
    print("Ciphertext:", encrypted)
    print("Recovered :", caesar_decrypt(encrypted, key))
```

The objective is to demonstrate that encryption is a function with two inputs and that decryption reverses it. There are no dependencies beyond Python 3.11. Installation is unnecessary. The important pieces are the modular reduction, which wraps the letter $Z$ back to $A$, and the negative key in decryption, which performs the inverse shift.

The expected output for the given message is deterministic: the plaintext prints unchanged, the ciphertext prints a letter-shifted version, and the recovered text equals the original. Illustrative output would show the word `CRYPTOGRAPHY` becoming `FUBSWRJUDSKB` with a shift of three. This output has not been executed in this writing environment, so treat it as a described expectation, not recorded terminal output.

Why is this insecure? The key space contains only 25 useful shifts, so an attacker can try every one in microseconds. That is a brute-force attack, and it succeeds because the key space is tiny. [[Keys-and-Keyspaces]] quantifies this. The cipher also preserves letter frequency, so statistical analysis recovers the message even without trying keys; see [[Ciphertext-Only-Attacks]]. The lesson is not that substitution is bad in isolation but that security must be measured against a stated adversary, which is the subject of [[Computational-Security]].

## Cryptography, cryptanalysis, and cryptology

The field has three traditional names that are easy to confuse. Cryptography is the design of secure systems. Cryptanalysis is the art and science of breaking them, meaning recovering information or forging results without the intended secret. Cryptology is the umbrella discipline covering both. The distinctions are developed in [[Cryptography-vs-Cryptanalysis-vs-Cryptology]], and the historical contest between designers and breakers is the thread of [[History-and-Evolution-of-Cryptography]].

It is important to understand that cryptanalysis is not the enemy of cryptography; it is its quality-control process. A cipher is only trusted after many skilled people have tried and failed to break it. This is why standards bodies publish algorithms openly and invite public scrutiny, and why secret algorithms are viewed with suspicion.

The relationship is also practical. When a designer says an attack is impractical, they mean that under an explicit cost model the required work exceeds any plausible attacker's resources. [[Computational-Complexity-in-Cryptography]] provides the language for that statement. An attack that needs $2^{128}$ operations is not impossible in the philosophical sense; it is impossible in the engineering sense. That distinction between absolute and practical security is one of the most important ideas in the whole series, and it separates [[Information-Theoretic-Security]] from [[Computational-Security]].

## Classical and modern cryptography

Historically, cryptography meant hand-operated substitution and transposition: Caesar shifts, Vigenère tables, rotor machines, and codebooks. These are studied in [[Classical-Cryptography]]. They were designed before electronic computers and before a formal theory of security, so their designs rely on linguistic patterns and mechanical complexity that a modern attacker dismantles easily.

Modern cryptography begins with two shifts in thinking. The first is mathematical: security is stated as a theorem relative to a hard problem or an assumption about a primitive. The second is systemic: security is stated as a property of a construction used in a defined environment, not of an algorithm in isolation. Claude Shannon's 1949 work gave the first rigorous treatment of secrecy systems, and the 1970s brought public-key cryptography and the Data Encryption Standard. The full timeline is in [[Modern-Cryptography]].

The practical dividing line matters for a learner. Classical ciphers are still worth studying because they teach pattern leakage, key space, and the danger of trusting complexity. But no classical cipher should be used in a new system. When you encounter a design that resembles a classical cipher, the correct reaction is to treat it as a teaching example and move to a standardised modern construction. [[Cryptographic-Standards-and-Recommendations]] explains how to identify the modern ones.

## Where cryptography appears in real systems

Cryptography is infrastructure. It is present in far more places than most users notice.

- Web browsing uses TLS 1.3 to encrypt traffic, authenticate servers with certificates, and derive fresh session keys. The message-level treatment is in [[TLS-1.3]].
- Messaging applications use a combination of asymmetric key exchange and symmetric authenticated encryption, often with per-message keys to provide forward secrecy. See [[Perfect-Forward-Secrecy]].
- Storage encryption protects laptop disks and cloud backups; here the threat is physical theft or provider compromise rather than network observation.
- Software updates and package managers use digital signatures so that a downloaded binary can be verified against a developer key. See [[Digital-Signatures]].
- Password storage uses deliberately slow hash functions, not ordinary encryption, because the store must resist offline guessing. See [[Password-Hashing]] and [[Argon2]].
- Cryptocurrencies and distributed ledgers use hash functions and signatures for integrity and ownership proofs.
- Hardware security modules, smart cards, and trusted platform modules isolate keys from the operating system.

Each of these systems combines several primitives. A primitive is a low-level building block such as a block cipher, a hash function, or a key-exchange method. [[Cryptographic-Primitives]] catalogues them, and [[Cryptographic-Schemes]] explains how primitives are assembled into complete systems. Understanding the layering prevents a common beginner mistake: judging a whole protocol by the strength of one component.

## The role of assumptions

No practical cryptographic system is unconditionally secure. Every claim rests on assumptions of one of the following kinds.

1. Computational assumptions. We assume a problem such as factoring a large composite or computing a discrete logarithm cannot be solved quickly. See [[Computational-Complexity-in-Cryptography]].
2. Randomness assumptions. We assume the system can generate values that an attacker cannot predict. See [[Randomness-and-Entropy]] and [[Secure-Random-Number-Generation]].
3. Implementation assumptions. We assume the code does not leak the key through timing, power consumption, error messages, or memory. See [[Side-Channel-Attacks]].
4. Protocol assumptions. We assume participants follow the specification and that the adversary is limited to the capabilities in the stated model. See [[Protocol-Design-Principles]].

When any assumption fails, the security claim fails with it. This is why responsible documentation always states assumptions next to security claims. A sentence such as "this scheme is secure" is meaningless without the qualifiers "against a passive adversary, assuming the hash function is collision resistant and the random generator is secure, for $2^{128}$ work."

The one historical exception that achieves unconditional security is the one-time pad, which uses a truly random key as long as the message and never reuses it. It is covered in [[One-Time-Pad]]. Its impracticality explains why the rest of the series focuses on computational security.

## Measuring security instead of assuming it

Security is measured, not asserted. Three measures appear repeatedly.

Key length measures the size of the secret search space. For a symmetric key of $n$ bits, exhaustive search requires on average $2^{n-1}$ trials. A 128-bit key therefore needs roughly $2^{127}$ trials, which is infeasible. This simple calculation is formalised in [[Cryptographic-Security-Levels]].

Security level measures the work an attacker must do to break a system, expressed in bits. A 128-bit security level means approximately $2^{128}$ operations. Not all key sizes give the same security level: a 256-bit elliptic-curve key gives roughly 128 bits of security, while a 3072-bit RSA key is needed for a similar level. The comparison diagram appears in [[Cryptographic-Security-Levels]].

Probability of failure measures how likely a randomised attack is to succeed within a given budget. [[Birthday-Bound]] gives the classic estimate that a collision in an $n$-bit random function becomes likely after about $2^{n/2}$ evaluations, which is why 128-bit hashes offer only 64 bits of collision resistance.

> [!warning]+ Toy parameters are educational only
>
> Any number in this note used for explanation, such as a 26-letter alphabet or a three-position shift, is a teaching device. Real parameters come from current standards. Do not copy small values from examples into a design.

## How to read this series

The textbook is organised so that each note builds on earlier ones. The recommended path through Module 1 is to read the conceptual notes first, in the order given in the learning plan, then work through the mathematics. When a note uses notation you have not seen, follow the link to the relevant mathematical note rather than guessing.

Three habits will make the material much easier.

First, always identify the adversary. Before evaluating a scheme, ask who is attacking, what they can observe, and what they can control. This habit is formalised in [[Threat-Models]] and [[Adversary-Models]].

Second, always identify the property. A scheme can be secure in one sense and broken in another. A cipher can hide plaintext while failing under chosen-ciphertext manipulation. See [[Passive-and-Active-Attacks]].

Third, always identify the assumption. When someone claims a system is secure, ask which problem is assumed hard and what happens if that assumption falls. This is the habit that separates a competent cryptographer from a cipher enthusiast.

## Common misconceptions

- "Encryption proves who sent the message." It usually does not. Symmetric encryption proves only that someone with the key created it; if the key is shared, attribution is impossible. Signatures or MACs are needed. See [[Authentication]].
- "A longer key always means a stronger system." Only if the algorithm uses the key well and the rest of the system does not introduce a weaker link. A 256-bit key with a reused nonce can be catastrophically broken. See [[Nonce-Reuse-Symmetric]].
- "Secret algorithms are safer." Public scrutiny is how confidence is built. See [[Kerckhoffs-Principle]].
- "Cryptography solves all security problems." It cannot fix a stolen key, a malicious insider, an unpatched application, or a user who approves a fraudulent request. Cryptography moves trust to explicitly defined places; it does not eliminate trust.
- "Quantum computers break all cryptography." They threaten specific public-key assumptions with Shor's algorithm and reduce symmetric security with Grover's algorithm, but standardised post-quantum algorithms already exist. See [[Post-Quantum-Cryptography]] and [[Cryptographic-Standards-and-Recommendations]].

## Summary of the mental model

A cryptographic system is a transformation family parameterised by keys, evaluated by an algorithm that is assumed public, used by parties whose capabilities are stated in a model, and attacked by an adversary whose power is stated in a separate model. Security is a quantified property under those models, resting on assumptions about computation, randomness, and implementation. The goal is not to make attack impossible but to make success overwhelmingly unlikely within any realistic budget.

Everything else in this series is an elaboration of that paragraph. The next note, [[History-and-Evolution-of-Cryptography]], shows how the ideas were discovered, often in response to failures. [[Cryptography-vs-Cryptanalysis-vs-Cryptology]] then fixes the terminology precisely before the detailed study begins.

## References

- [FIPS 197: Advanced Encryption Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.197.pdf) — National Institute of Standards and Technology, 2001. Accessed 2026-11-24.
- [NIST Cryptographic Standards and Guidelines](https://csrc.nist.gov/projects/cryptographic-standards-and-guidelines) — National Institute of Standards and Technology, current. Accessed 2026-11-24.
- [RFC 4949: Internet Security Glossary, Version 2](https://www.rfc-editor.org/rfc/rfc4949) — Internet Engineering Task Force, 2007. Accessed 2026-11-24.
- [Handbook of Applied Cryptography](https://cacr.uwaterloo.ca/hac/) — Menezes, van Oorschot and Vanstone, CRC Press, 1996. Accessed 2026-11-24.
- [Introduction to Modern Cryptography](https://web.cs.ucdavis.edu/~rogaway/classes/227/spring05/book/main.pdf) — Bellare and Rogaway, lecture-note draft, 2005. Accessed 2026-11-24.
- [Communication Theory of Secrecy Systems](https://doi.org/10.1002/j.1538-7305.1949.tb03624.x) — C. E. Shannon, Bell System Technical Journal 28(4), 1949. Accessed 2026-11-24.
- [New Directions in Cryptography](https://doi.org/10.1109/TIT.1976.1055638) — W. Diffie and M. Hellman, IEEE Transactions on Information Theory 22(6), 1976. Accessed 2026-11-24.
