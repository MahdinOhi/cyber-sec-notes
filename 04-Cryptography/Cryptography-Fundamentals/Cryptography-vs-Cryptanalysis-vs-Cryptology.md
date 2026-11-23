---
title: Cryptography vs Cryptanalysis vs Cryptology
aliases:
  - Cryptography Cryptanalysis Cryptology
  - Three Branches of Cryptology
tags:
  - cryptography
  - fundamentals
  - terminology
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Cryptography vs Cryptanalysis vs Cryptology

> [!info]+ Key idea
>
> Cryptology is the whole field. Cryptography is the constructive half, building systems that protect information. Cryptanalysis is the destructive half, finding weaknesses in those systems. The two halves are partners: a cryptographic design earns trust only by surviving serious cryptanalytic attempts.

## Why precise terminology matters

Beginners often use "cryptography" to mean the entire subject, including attacks. That is common but imprecise, and the imprecision causes real confusion. When someone says "cryptography was broken," they might mean that an algorithm was designed badly, that an attack was discovered, or that a protocol was misconfigured. Those are three different claims with three different remedies.

This note fixes the three terms and then explores the relationship between design and attack. It also introduces the vocabulary used to compare attacks: attack surface, adversary capability, advantage, and security definition. The historical competition between the two halves is told in [[History-and-Evolution-of-Cryptography]], and the formal models that make the comparison possible are in [[Adversary-Models]] and [[Computational-Security]].

## The three terms

Cryptology derives from Greek words meaning "hidden" and "study." It is the umbrella discipline covering all scientific work on secret communication, including both construction and analysis. A person who works in cryptology is a cryptologist.

Cryptography, literally "hidden writing," is the branch concerned with designing methods to achieve security goals: confidentiality, integrity, authentication, non-repudiation, and related properties. A cryptographer designs ciphers, hash functions, signature schemes, key-exchange protocols, and the systems that combine them. See [[Cryptographic-Primitives]], [[Cryptographic-Schemes]], and [[Security-Goals]].

Cryptanalysis is the branch concerned with analysing and defeating those methods. A cryptanalyst tries to recover plaintext, recover keys, forge signatures, distinguish a cipher from random, or find any deviation from the claimed security property. The word does not imply criminal intent: most cryptanalysis is published research that improves the field. See [[Ciphertext-Only-Attacks]] and [[Classical-Cryptography]].

A useful analogy is the relationship between architecture and structural engineering. One designs buildings; the other tests whether they stand. Both are necessary, and the best practitioners understand both.

> [!note]+ Pronunciation and spelling
>
> Both "cryptography" and "cryptology" are used for the overall field in casual writing. In this series, cryptology always means the union, cryptography always means construction, and cryptanalysis always means attack. Keeping the distinction makes later statements much clearer.

## What a cryptographer actually does

The work of a cryptographer is more constrained than most people expect. It is not enough to invent a transformation that scrambles data. A modern design task normally includes the following steps.

1. State the security goal precisely. Is the aim secrecy, integrity, authentication, or a combination? See [[Security-Goals]].
2. State the setting and the adversary. Will the attacker only observe traffic, or can they submit chosen messages and inspect results? See [[Adversary-Models]].
3. Choose or assume an underlying hard problem or primitive. This might be a block cipher, a hash function, or a lattice problem. See [[Computational-Complexity-in-Cryptography]].
4. Construct a scheme and specify every detail, including key sizes, nonce handling, and error behaviour.
5. Give a security argument, usually a reduction showing that breaking the scheme would solve the assumed hard problem.
6. Publish the design so that cryptanalysts can attack it.
7. Recommend concrete parameters from standards, and document implementation requirements such as constant-time behaviour and safe randomness. See [[Cryptographic-Standards-and-Recommendations]].

Notice how little of this is about keeping the algorithm secret. Step 6 is the opposite of secrecy. It is an invitation to attack. The designer wins if no attack succeeds after years of public scrutiny.

## What a cryptanalyst actually does

Cryptanalysis is not a single activity. It spans several distinct styles, each with its own inputs and goals.

Mathematical cryptanalysis looks for structural weaknesses in the algorithm. Differential cryptanalysis studies how differences in plaintext propagate through rounds; linear cryptanalysis approximates the cipher with linear equations; algebraic cryptanalysis expresses the cipher as a system of equations. These techniques are treated in [[Differential-Cryptanalysis]] and [[Linear-Cryptanalysis]].

Statistical cryptanalysis exploits patterns in output, such as biased byte distributions or repeated structures. Frequency analysis, the oldest technique, belongs here; see [[Frequency-Analysis]].

Brute-force and meet-in-the-middle attacks reduce the search space by trading time for memory. Their feasibility is determined by the key space, discussed in [[Keys-and-Keyspaces]] and [[Brute-Force-Attacks-Crypto]].

Implementation attacks target the realisation rather than the abstract design. Timing attacks measure how long operations take, power analysis measures electrical consumption, and fault injection induces errors. See [[Side-Channel-Attacks]] and [[Timing-Attacks]].

Protocol attacks abuse the way a secure primitive is used. Replay, reflection, downgrade, and key-substitution attacks often break systems whose primitives are individually sound. See [[Protocol-Design-Principles]].

Attack models specify what the cryptanalyst may do. In a ciphertext-only attack they see only encrypted messages; in a known-plaintext attack they know some plaintext-ciphertext pairs; in a chosen-plaintext attack they can encrypt messages of their choosing; in a chosen-ciphertext attack they can also decrypt chosen ciphertexts. These are defined formally in [[Ciphertext-Only-Attacks]], [[Known-Plaintext-Attacks]], [[Chosen-Plaintext-Attacks]], and [[Chosen-Ciphertext-Attacks]].

## The adversarial relationship

The two halves drive each other. A new construction invites new analysis; a successful attack forces a new construction. The diagram below shows the loop.

```mermaid
flowchart TD
    A["Cryptographer designs a scheme"] --> B["Publish specification"]
    B --> C["Cryptanalyst attacks the scheme"]
    C --> D{"Attack found?"}
    D -->|"Yes"| E["Publish the break"]
    E --> F["Scheme deprecated or patched"]
    F --> A
    D -->|"No, after sustained analysis"| G["Confidence grows"]
    G --> H["Standardisation and deployment"]
    H --> C
```

The loop is the reason cryptanalysis is considered a service to the field. A scheme that has never been attacked is not trusted, no matter how clever its design. Conversely, a published break is not a failure of the research process; it is the research process working. The failure would be deploying the scheme without allowing the analysis.

This is also why security claims are time-stamped. A statement that a cipher is secure means "no efficient attack is known under the stated model as of this date." It is not a mathematical proof that no attack can ever exist, unless the scheme has an information-theoretic proof, which is rare. The distinction is developed in [[Information-Theoretic-Security]] and [[Computational-Security]].

## Comparing attacks: the notion of advantage

Modern cryptanalysis rarely claims "the message is recovered with certainty." Instead it measures an attacker's advantage: the extra success probability the attacker gains over guessing.

Consider an encryption scheme and an attacker who must decide whether a given ciphertext encrypts message $m_0$ or $m_1$. Define a bit $b \in \{0,1\}$ chosen uniformly, and let the attacker output a guess $\hat{b}$. The attacker's advantage is

$$\text{Adv} = \left| \Pr[\hat{b} = b] - \frac{1}{2} \right|$$

where $\Pr[\hat{b} = b]$ is the probability that the guess is correct, and $1/2$ is the success probability of random guessing. If the advantage is negligible for all efficient attackers, the scheme is said to hide even one bit of information about the plaintext. This is the idea behind semantic security, and it is far stronger than requiring that the whole plaintext cannot be recovered.

For a block cipher, a common goal is distinguishing: given a black box that is either the cipher with a random key or a truly random permutation, decide which. An attack that distinguishes with advantage $\epsilon$ after $q$ queries and time $t$ is written as an $(t, q, \epsilon)$ distinguisher. The best-known attacks on AES are expressed this way; see [[Advanced-Encryption-Standard]].

For a hash function, the three goals have different complexities. Preimage resistance in an $n$-bit output hash costs about $2^n$ work, second-preimage resistance about $2^n$, and collision resistance about $2^{n/2}$ because of the birthday effect. [[Birthday-Bound]] derives this, and [[Hash-Properties]] states the goals carefully.

> [!tip]+ Reading an attack paper
>
> Look for four things: the adversary model used, the resources claimed (time, queries, memory), the success probability or advantage, and whether the attack is practical or only theoretical. A result requiring $2^{100}$ operations is a genuine cryptanalytic breakthrough but not a practical threat. [[Cryptographic-Security-Levels]] explains how to judge practicality.

## Break, weakness, and theoretical attack

Cryptanalysis uses careful words to describe severity.

A total break recovers the secret key. With the key, the attacker can decrypt all past and future messages under that key, unless forward secrecy limits the damage; see [[Forward-Secrecy-DH]].

A global deduction lets the attacker compute the plaintext from the ciphertext without finding the key. This is enough to defeat confidentiality.

An instance deduction recovers the plaintext of one message or a few messages, perhaps because those messages had unusual structure.

A distinguishing attack shows only that the cipher's output is not perfectly random. This may seem weak, but it is enough to reject a cipher as a secure pseudorandom permutation and can cascade into other attacks.

A theoretical attack has complexity beyond practical reach but violates the design's security claim. For example, an attack on full-round AES with complexity $2^{126}$ would be a theoretical break even though it cannot be executed. The distinction matters for standardisation: NIST would not standardise a cipher with such an attack, but deployed systems using it would not be immediately endangered.

Related-key attacks assume the attacker can obtain encryptions under several related keys, a capability that may be unrealistic in some protocols and realistic in others. The model matters more than the raw result; see [[Threat-Models]].

## The roles in practice

In industry, the constructive and analytic roles appear under different job titles. Cryptographers work on protocol design, standards, and library implementation. Cryptanalysts work in academic research, government agencies, security consultancies, and product security teams evaluating designs. Security engineers mostly use standardised primitives rather than inventing them, but they need enough cryptanalytic literacy to recognise dangerous patterns such as nonce reuse, unauthenticated encryption, weak randomness, and home-grown algorithms.

The warning against home-grown designs is not elitism. It is a consequence of the adversarial loop. A private design has not gone through the publish-attack-improve cycle, so its weaknesses are likely to be discovered by an attacker who is motivated and skilled. The correct approach is to use a standard algorithm and spend the scarce design effort on the parts that are genuinely application-specific, such as key management and protocol integration.

> [!warning]+ Authorised context only
>
> Cryptanalytic experiments in this series are performed on local data, toy parameters, or intentionally vulnerable lab systems. Never apply attack techniques to systems you do not own or have explicit written permission to test. See the ethical boundaries in the vault instructions and the lab environment rules in the learning plan.

## A worked miniature example

The interaction between construction and analysis can be seen in a toy example. Suppose a designer proposes the shift cipher from [[Introduction-to-Cryptography]] and claims it is secure because the ciphertext looks scrambled.

A cryptanalyst analyses it as follows. The key space is $\{1, 2, \ldots, 25\}$, so exhaustive search needs at most 25 trials. Under a ciphertext-only model, with no known plaintext at all, the analyst can also use letter frequencies. For English text, the letter $E$ appears about 12.7 percent of the time. If the most common ciphertext letter is $H$, the estimated shift is $H - E = 3$ in numeric terms. The plaintext is recovered without trying all keys.

The designer responds with a polyalphabetic cipher using a keyword. The analyst adapts: find the key length using repeated-sequence distances, split the text into that many columns, and apply frequency analysis to each column. The designer responds with a longer key, and so on. Each round requires a better understanding of what information leaks.

Modern examples follow the same shape with deeper mathematics. DES was designed to resist differential cryptanalysis, a fact revealed later; AES was designed with a wide security margin against both differential and linear attacks; hash functions were redesigned after collisions were found in MD5 and SHA-1. The historical details are in [[History-and-Evolution-of-Cryptography]].

## How the two halves shape security practice

The division between construction and analysis is not merely academic. It determines how standards are written, how libraries are reviewed, and how a security team evaluates a new product.

Standards bodies institutionalise the partnership. When NIST ran the Advanced Encryption Standard competition, it published the candidate algorithms and invited the global research community to attack them. Rounds of analysis eliminated weak candidates, and the surviving design was adopted as FIPS 197. The same open pattern was used for the post-quantum programme that produced FIPS 203, 204 and 205. In each case the standard is trustworthy because cryptanalysts were given the opportunity to break the candidates and did not succeed; see [[Cryptographic-Standards-and-Recommendations]].

Library maintainers operate in the same way. A widely used cryptographic library is valuable not because its authors are brilliant but because many people examine it. When a flaw is found in a library, the responsible sequence is to publish a precise description, assign an identifier, fix the defect, and notify users. Hiding the flaw would leave deployed systems exposed and would deny the community the chance to learn from the mistake.

Security teams use the same distinction when evaluating products. A vendor claim such as "military-grade encryption" is meaningless because it names neither a construction nor a security property. A useful claim states the algorithm, the mode, the key length, the adversary model, and the standards conformance. It also states what the system does not protect. A team that asks these questions is applying cryptanalytic literacy even if it never publishes research.

The two halves also differ in their typical failure modes. A cryptographer's most common mistake is overclaiming: proving one property while the application needs a stronger one, or assuming a primitive behaves like a random oracle when it does not. A cryptanalyst's most common mistake is understating: showing a theoretical distinguisher and declaring a system practically broken without considering the resources required. Both mistakes are corrected by stating assumptions and resources precisely, which is why this series insists on them in every security claim.

> [!note]+ Research versus deployment
>
> A theoretical result can be a genuine cryptanalytic advance while having no effect on deployed systems. Conversely, a trivial implementation error can compromise millions of users. Judging severity requires both mathematical understanding and operational context. [[Cryptographic-Security-Levels]] provides the vocabulary for severity.

Students sometimes wonder which half they should specialise in. The answer is that the boundary is porous. Designing a secure scheme requires imagining the strongest plausible attacker, which is cryptanalytic thinking. Finding a good attack requires understanding the designer's intent and where the construction deviates from it, which is constructive thinking. The most effective researchers move between both roles. The same is true for engineers: a developer who understands how attacks work will write better integration code, and an analyst who understands implementation constraints will produce more relevant research.

## Summary of distinctions

| Term | Scope | Main activity | Typical output |
|---|---|---|---|
| Cryptology | Entire field | Study of secret communication and its attacks | Theory, algorithms, attacks, standards |
| Cryptography | Constructive branch | Design systems achieving security goals | Ciphers, hashes, signatures, protocols |
| Cryptanalysis | Analytic branch | Find deviations from claimed security | Key recovery, forgeries, distinguishers, proofs of weakness |

The boundary is not always sharp. Designing a secure scheme requires thinking like an attacker, and a good attack often suggests a better construction. That is why the two are taught together in this series, and why the notes on attack models appear in the same module as the notes on security goals.

## Where the series goes next

The following notes build directly on this one. [[Classical-Cryptography]] shows early constructions and the attacks that defeated them. [[Modern-Cryptography]] explains the shift to public algorithms and formal security. [[Security-Goals]] enumerates what a construction is trying to achieve. [[Adversary-Models]] and [[Threat-Models]] make the attacker's capabilities precise. Together they provide the language needed for every later note.

## References

- [RFC 4949: Internet Security Glossary, Version 2](https://www.rfc-editor.org/rfc/rfc4949) — Internet Engineering Task Force, 2007. Accessed 2026-11-24.
- [Handbook of Applied Cryptography, Chapter 1](https://cacr.uwaterloo.ca/hac/about/chap1.pdf) — Menezes, van Oorschot and Vanstone, CRC Press, 1996. Accessed 2026-11-24.
- [Communication Theory of Secrecy Systems](https://doi.org/10.1002/j.1538-7305.1949.tb03624.x) — C. E. Shannon, Bell System Technical Journal 28(4), 1949. Accessed 2026-11-24.
- [New Directions in Cryptography](https://doi.org/10.1109/TIT.1976.1055638) — W. Diffie and M. Hellman, IEEE Transactions on Information Theory 22(6), 1976. Accessed 2026-11-24.
- [How to Play any Mental Game](https://doi.org/10.1145/22145.22198) — S. Goldwasser, S. Micali and C. Rackoff, STOC 1987. Accessed 2026-11-24.
- [Introduction to Modern Cryptography](https://web.cs.ucdavis.edu/~rogaway/classes/227/spring05/book/main.pdf) — Bellare and Rogaway, lecture-note draft, 2005. Accessed 2026-11-24.
- [NIST Cryptographic Standards and Guidelines](https://csrc.nist.gov/projects/cryptographic-standards-and-guidelines) — National Institute of Standards and Technology, current. Accessed 2026-11-24.
