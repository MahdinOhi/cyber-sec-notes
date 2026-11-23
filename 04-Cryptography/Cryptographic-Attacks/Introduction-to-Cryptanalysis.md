---
title: Introduction to Cryptanalysis
aliases:
  - Cryptanalysis Fundamentals
  - Attack Models Overview
tags:
  - cryptography
  - cryptanalysis
  - attacks
  - adversary-models
type: attack-technique
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Introduction to Cryptanalysis

> [!info]+ Key idea
>
> Cryptanalysis is the study of finding weaknesses in cryptographic systems so that protected information or properties can be recovered without the intended secret. This note builds the vocabulary — attack goals, attacker models, and the crucial difference between breaking the mathematics of an algorithm and exploiting a failure in its implementation or protocol — used by every other note in Module 6.

---

## Definition and Scope

Cryptography is the practice of building systems that protect information. Cryptanalysis is the opposing practice: finding ways to defeat those protections. Together the two fields form cryptology. A cryptanalyst does not necessarily "break" a cipher in the dramatic sense; more often the work means showing that a security claim is weaker than advertised, recovering a key, distinguishing a cipher from random output, or forging a value that should have been unforgeable.

The single most important organizing idea in this module is that a cryptographic system can fail at three different layers:

- The mathematical algorithm itself may be weak. The design has a structural property that lets an attacker do better than brute force regardless of how perfectly it is coded. [[Differential-Cryptanalysis]] and [[Linear-Cryptanalysis]] are examples.
- The implementation may be flawed. The mathematics is sound, but the software or hardware leaks information through timing, power use, cache behaviour, error messages, or memory. [[Timing-Attacks]], [[Power-Analysis]], and [[Insecure-Error-Handling]] are examples.
- The protocol or key-management around the algorithm may be flawed. A strong cipher is combined with a weak nonce scheme, a reused key, a missing integrity check, or a downgrade path. [[Nonce-Reuse-Attacks]], [[Padding-Oracle-Attacks]], and [[IV-Reuse]] are examples.

A break at the algorithm layer is rare against modern primitives and is a major scientific result. A break at the implementation or protocol layer is common and is what most real-world incidents use. Confusing these layers is the most frequent mistake beginners make, so this note fixes the vocabulary before the individual attacks are examined.

> [!warning]+ Ethical boundary
>
> Everything in this module is framed around authorized learning: personal virtual machines, intentionally vulnerable local applications, local containers, and CTF platforms. Never apply these techniques to systems you do not own or have explicit written permission to test. The educational examples use toy keys and small values that are never secure.

---

## Historical Background

Cryptanalysis is as old as cryptography. Classical ciphers were broken by pen-and-paper methods long before computers existed. Al-Kindi, a ninth-century Arab scholar, described frequency analysis — using the statistical distribution of letters in a language — in a work on deciphering ciphertexts, and this idea dominated cryptanalysis for roughly a thousand years. The Vigenere cipher, invented in the sixteenth century, resisted simple frequency analysis for centuries because it flattened the letter distribution. It was finally defeated in the nineteenth century by methods that guessed the keyword length and then applied frequency analysis to each column (the precursor of the [[Frequency-Analysis]] note).

The twentieth century transformed the field. The Enigma machine used by Nazi Germany was broken by Polish and then British cryptanalysts at Bletchley Park, combining mathematical insight with captured material and early computing. The Data Encryption Standard (DES), published in 1977, became the first widely studied modern block cipher. Its 56-bit key made exhaustive search a concrete concern, which produced the famous 1998 Deep Crack machine and motivated the time-memory trade-off ideas behind [[Meet-in-the-Middle-Attacks]]. Differential cryptanalysis was published publicly by Eli Biham and Adi Shamir in the late 1980s, and linear cryptanalysis by Mitsuru Matsui in 1993. The fact that the DES designers already understood differential cryptanalysis — and tuned the S-boxes against it — was revealed later and is a landmark lesson in designing with cryptanalysis in mind.

In the 1990s and 2000s the focus widened from pure mathematics to implementations. Paul Kocher's timing attacks (1996), differential power analysis (1999 with Jaffe and Jun), cache attacks, and padding-oracle attacks showed that a mathematically perfect algorithm can still leak its secrets through how it is built and deployed. This is why Module 6 devotes the majority of its notes to implementation and protocol failures rather than to mathematical breaks.

---

## Goals of an Attack

Different attacks achieve different outcomes, and the strength of a result depends on which goal it reaches. In increasing order of severity:

- Distinguishing attack: the attacker can tell whether a black box is the cipher under a random key or a truly random function, without learning the key. This sounds weak but breaks the claim that the cipher behaves like an ideal primitive.
- Information-theoretic recovery of plaintext: the attacker learns something about the message without recovering the key. Classical frequency analysis often stops here.
- Key recovery: the attacker learns the secret key. This is the most severe outcome because it compromises every message protected by that key.
- Forgery or decryption without the key: in an authentication or chosen-ciphertext setting, the attacker produces a valid tag or decrypts a chosen ciphertext, breaking integrity or confidentiality directly.

Cryptographers also speak of full versus partial breaks. A full break recovers the whole key; a partial break recovers some bits or works only for a subset of keys. An attack is practical if it runs in realistic time and data with available equipment, and theoretical if the required resources are far beyond what an attacker could gather.

---

## Attacker Capabilities and Models

A cryptanalytic model states what information and oracle access the attacker has. The model determines how realistic and how strong an attack is. The standard models, several of which have dedicated notes, are:

- Ciphertext-only: the attacker sees only encrypted messages. This is the weakest model and the hardest to attack. Classical frequency analysis typically works here.
- Known-plaintext: the attacker knows some pairs of plaintext and matching ciphertext, but cannot choose them. See [[Known-Plaintext-Attacks-Crypto]].
- Chosen-plaintext: the attacker can submit plaintexts of their choice and see the resulting ciphertexts. See [[Chosen-Plaintext-Attacks-Crypto]].
- Chosen-ciphertext: the attacker can submit ciphertexts of their choice and learn something about the decryption (for example whether padding was valid). See [[Chosen-Ciphertext-Attacks-Crypto]] and [[Chosen-Ciphertext-Vulnerabilities]].
- Related-key: the attacker can obtain encryptions under keys with a known relationship to the target key. See [[Related-Key-Attacks]].

A second axis is adaptivity. In a non-adaptive attack all queries are fixed in advance; in an adaptive attack each query depends on previous answers. Adaptive attacks are stronger because the attacker can steer the search.

A third axis is computational: how much time (number of operations), how much data (known or chosen plaintext-ciphertext pairs), how much memory, and how many oracle queries. An attack is usually quoted as a triple of these quantities. For example, exhaustive search of a $k$-bit key needs about $2^k$ time, negligible data, and negligible memory. Any attack that does meaningfully better than the generic bound for its model is a cryptanalytic result.

> [!note]+ Kerckhoffs's principle
>
> Introduced in the nineteenth century and named after Auguste Kerckhoffs, this principle says a cryptosystem should remain secure even if everything about it except the key is public. Modern cryptanalysis assumes this: algorithms are published and studied, and security must rest only on the secrecy of the key. See [[Kerckhoffs-Principle]].

---

## Mathematical and Technical Foundation

Most cryptanalysis rests on a small set of mathematical ideas developed in Module 1.

Probability and statistics. A cipher should map plaintexts to ciphertexts in a way that looks random. When it does not — when some output is more likely than chance — an attacker can exploit the bias. If a random event has probability $p$ and the unbiased expectation is $p_0 = 1/2$, the bias is $\varepsilon = |p - p_0|$. Distinguishing attacks need about $1/\varepsilon^2$ samples to reliably observe a bias, a relationship that appears in [[Linear-Cryptanalysis]].

Complexity and work factors. The security of a $k$-bit key against brute force is $2^k$ operations on average $2^{k-1}$. Security of an $n$-bit hash against a collision is about $2^{n/2}$ because of the birthday effect, developed in [[Birthday-Attacks-Crypto]]. Against a preimage it is about $2^n$, developed in [[Preimage-Attacks]].

Algebraic structure. Many attacks exploit the algebraic form of a cipher. Linear and differential cryptanalysis study how differences and linear approximations propagate through the nonlinear components called S-boxes (substitution boxes). A good S-box is chosen specifically to resist these attacks, as set out in [[Differential-Cryptanalysis]] and [[Linear-Cryptanalysis]].

Information leakage. An implementation may reveal far more than the algorithm's inputs and outputs. If the time to compare a guess depends on how many bytes match, or if power consumption depends on the value being processed, the physical implementation becomes an oracle. These ideas are developed in [[Side-Channel-Attacks]] and its sub-notes.

---

## A Framework for Analysing Every Attack

Each later note follows the same set of questions. Learning to ask them is more valuable than memorizing any single attack.

- Definition: what exactly is the weakness and what does the attacker obtain?
- History: who discovered it, when, and against what system?
- Target: which algorithm, mode, protocol, or implementation is affected?
- Conditions and capabilities: what must be true, and what access does the attacker need?
- Foundation: what mathematics or system behaviour makes it work?
- Mechanism: what is the step-by-step process?
- Demonstration: how can it be shown safely on a toy or local example?
- Impact: what is the damage if it succeeds?
- Detection: what observable signs indicate an attack is happening?
- Prevention and mitigation: how is it stopped in design and in deployment?
- Current relevance: is it practical against correctly configured modern systems?

Applying this framework consistently makes it easy to separate a mathematical break from an implementation or protocol failure, which is a core requirement of this module.

---

## Security Impact and Current Relevance

The practical lesson of modern cryptanalysis is counterintuitive. Against well-studied, correctly implemented, correctly configured algorithms such as AES, ChaCha20-Poly1305, SHA-2, SHA-3, X25519, and RSA with OAEP or PSS, the mathematical attacks in this module are not practical. Differential and linear cryptanalysis were devastating against DES but AES was designed with explicit margins against them and remains secure after decades of study. Collision attacks are real against MD5 and SHA-1, which is why those algorithms were deprecated, but not against SHA-2 or SHA-3.

What is practical today is almost always at the implementation or protocol layer: timing leaks, cache leaks, padding oracles, nonce and IV reuse, weak random number generators, hard-coded keys, and plaintext comparisons that leak through response time. These require no new mathematics; they require carelessness in coding or configuration. The 32 notes that follow therefore spend roughly half their space on these "boring" but damaging failures.

> [!important]+ Practicality summary
>
> Mathematical breaks: relevant to legacy algorithms (DES, MD5, SHA-1, RC4, export-grade DH) and to the design of new ciphers, but not practical against current secure configurations. Implementation and protocol failures: practical against real deployments even when the underlying algorithm is strong, and responsible for the majority of real incidents.

---

## Detection and Prevention Overview

Detection varies by layer. Mathematical attacks leave no runtime trace — they happen offline against captured data — so defence means choosing algorithms with security margins and retiring broken ones. Implementation attacks often produce measurable signals: unusual timing distributions, repeated nonces in logs, repeated ciphertext prefixes, anomalous decryption-failure rates (padding oracles), or processes reading sensitive cache lines. Protocol attacks show up as odd negotiation behaviour, repeated sessions, or validation errors.

Prevention follows from the same split. At the algorithm layer, use standard vetted primitives and obey key-size guidance from NIST and IETF. At the implementation layer, use constant-time libraries, authenticated encryption, fresh randomness from a cryptographic generator, and constant-time comparison. At the protocol layer, require integrity checks before parsing, reject downgrades, bind nonces to keys and messages, and validate all inputs. Each of these is expanded in the relevant note.

---

## Relationship to the Rest of the Vault

This note is the conceptual entry point for Module 6. It connects to the adversary models introduced in Module 1 ([[Adversary-Models]], [[Threat-Models]], [[Kerckhoffs-Principle]]) and to the primitives whose failures are studied here ([[Advanced-Encryption-Standard]], [[RSA-OAEP]], [[GCM]], [[Hash-Properties]]). Notes about classical ciphers live in Module 2 ([[Vigenere-Cipher]], [[Caesar-Cipher]]), and hash attack properties in Module 4 ([[Birthday-Bound]], [[Collision-Resistance]]). Cross-domain material on authorized testing belongs in `08-Penetration-Testing/`.

---

## References

- Menezes, A. J., Oorschot, P. C. van, and Vanstone, S. A. *Handbook of Applied Cryptography*, Chapter 1. CRC Press, 1996. http://cacr.uwaterloo.ca/hac/ — Accessed 2026-11-24.
- Katz, J. and Lindell, Y. *Introduction to Modern Cryptography*, 3rd edition, Chapters 1 and 3. CRC Press, 2020. Accessed 2026-11-24.
- Biham, E. and Shamir, A. "Differential Cryptanalysis of DES-like Cryptosystems." *Journal of Cryptology*, 4(1), 1991. Accessed 2026-11-24.
- Matsui, M. "Linear Cryptanalysis Method for DES Cipher." *EUROCRYPT '93*, LNCS 765, Springer, 1994. Accessed 2026-11-24.
- Kocher, P. C. "Timing Attacks on Implementations of Diffie-Hellman, RSA, DSS, and Other Systems." *CRYPTO '96*, LNCS 1109, Springer, 1996. Accessed 2026-11-24.
- Diffie, W. and Hellman, M. E. "Exhaustive Cryptanalysis of the NBS Data Encryption Standard." *IEEE Computer*, 10(6), 1977. Accessed 2026-11-24.
- National Institute of Standards and Technology. *NIST SP 800-57 Part 1 Revision 5: Recommendation for Key Management*. 2020. https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-57pt1r5.pdf — Accessed 2026-11-24.
- Kahn, D. *The Codebreakers: The Story of Secret Writing*. Macmillan, 1967. Accessed 2026-11-24.
