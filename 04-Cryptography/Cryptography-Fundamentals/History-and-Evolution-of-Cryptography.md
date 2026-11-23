---
title: History and Evolution of Cryptography
aliases:
  - History of Cryptography
  - Evolution of Cryptography
tags:
  - cryptography
  - fundamentals
  - history
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# History and Evolution of Cryptography

> [!info]+ Key idea
>
> Cryptography evolved from secret writing based on linguistic tricks, through mechanical rotor machines, into a mathematical discipline with public algorithms, formal security definitions, and standardised primitives. Each transition was driven by a new kind of attacker and by a new understanding of what "secure" means.

## Why study the history

History is not decoration in a cryptography textbook. It explains why the field looks the way it does. The requirement that algorithms be public, the habit of publishing ciphers for attack, the distinction between computational and information-theoretic security, and the existence of standards bodies are all responses to specific historical failures. A learner who understands those failures is less likely to repeat them.

This note follows the development from ancient substitution to post-quantum standards. It emphasises mechanisms: what each system did, why it seemed strong at the time, and exactly which idea eventually broke it. Terminology is fixed in [[Cryptography-vs-Cryptanalysis-vs-Cryptology]], the classical systems are described in more detail in [[Classical-Cryptography]], and the modern era is analysed in [[Modern-Cryptography]].

A theme runs through the whole story: secrecy based on complexity eventually fails, while secrecy based on well-understood hard problems and published scrutiny survives longer. That theme is the intellectual bridge to [[Kerckhoffs-Principle]] and [[Computational-Security]].

## Era one: secret writing before machinery

The earliest cryptographic systems were physical and linguistic. A message was hidden by changing letters, rearranging them, or writing in a different medium. The oldest known examples come from ancient Egypt, where non-standard hieroglyphs appear in inscriptions, probably for prestige or ritual rather than serious secrecy. Sparta used the scytale, a rod around which a strip of leather was wrapped; the message became readable only when wrapped around a rod of the same diameter. This is a transposition cipher: the letters are unchanged but their order is permuted.

The Greeks and Romans developed substitution, where each letter is replaced by another. The Caesar cipher, in which each letter is shifted by a fixed number of positions, is the canonical example. Its mechanism is simple. If letters are numbered from $0$ to $25$ and the shift is $k$, encryption is

$$c \equiv (m + k) \pmod{26}$$

where $m$ is the numeric value of the plaintext letter, $c$ the ciphertext letter, $k$ the shift key, and the modulus $26$ the size of the alphabet. Decryption subtracts $k$. The conjugate overline notation is not needed here. The attack is trivial: try all 25 non-zero shifts. A more powerful attack uses letter-frequency statistics without even guessing the key. Both ideas are developed in [[Ciphertext-Only-Attacks]] and [[Classical-Cryptography]].

Medieval Arab scholars made the first major theoretical advance. Al-Kindi, a ninth-century philosopher, wrote a manuscript on deciphering cryptographic messages and described frequency analysis: count how often each ciphertext symbol appears and compare the distribution with the known frequencies of the language. This was the first systematic cryptanalytic technique and the first clear statement that hidden messages leak statistical structure. It is the intellectual ancestor of all statistical attacks described in [[Introduction-to-Cryptanalysis]].

The Vigenère cipher, published in the sixteenth century and misattributed to Blaise de Vigenère, defeated simple frequency analysis by using a keyword to select different shifts for successive letters. This is polyalphabetic substitution. If the key has length $d$, the plaintext letter at position $i$ is shifted by the $i \bmod d$ character of the keyword. The mechanism hides single-letter frequencies because the same plaintext letter maps to different ciphertext letters at different positions. For three centuries it was considered unbreakable, earning the description "le chiffre indéchiffrable."

It was broken in the nineteenth century, first by Charles Babbage and then independently by Friedrich Kasiski, who found the key length by measuring distances between repeated ciphertext sequences. With the period known, the cipher becomes $d$ independent Caesar ciphers, each solvable by frequency analysis. The lesson is important: a system can be strong against one known attack and weak against a different one. Modern security definitions try to capture all attacks at once, which is why [[Adversary-Models]] matters.

> [!note]+ Chained historical idea
>
> Frequency analysis defeated simple substitution. Polyalphabetic substitution defeated frequency analysis. Kasiski examination defeated polyalphabetic substitution. Every advance created a new defence and then a new attack. This cycle continues today with post-quantum algorithms and quantum attacks.

## Era two: machines and the industrialisation of code

The nineteenth and early twentieth centuries brought mechanical encryption. Thomas Jefferson's wheel cipher of the 1790s used rotating disks with scrambled alphabets; Auguste Kerckhoffs published his principles for military cryptography in 1883, stating among other things that a cipher should remain secure even if everything about the system except the key is known by the enemy. That statement, later formalised by Claude Shannon as "the enemy knows the system," is treated in [[Kerckhoffs-Principle]].

Radio communication created a new problem during the First World War. Messages could be intercepted by anyone, so secrecy had to be mathematical rather than physical. The Zimmermann Telegram of 1917, a German diplomatic message to Mexico, was intercepted and decrypted by British cryptanalysts, influencing the United States' entry into the war. It is a historical example of the strategic value of cryptanalysis.

The interwar period produced rotor machines, of which the Enigma family is the most famous. A rotor machine implements a rapidly changing substitution: each keypress advances one or more rotors, so the electrical path through the machine changes before the next letter. With three or more rotors, the number of possible settings is large enough to defeat hand search. A plugboard that swapped pairs of letters before and after the rotors increased the space further.

Enigma was broken because of design and operational weaknesses rather than because the underlying idea was flawed. The reflector made encryption symmetric and ensured that no letter could encrypt to itself, which gave cryptanalysts a powerful constraint. Operators reused message keys, transmitted predictable phrases, and followed rigid procedures. Polish cryptanalysts, later joined by British teams at Bletchley Park, exploited these weaknesses with counting machines and, later, electronic computers. The historical lesson is that key management and protocol discipline can matter more than raw key space; see [[Keys-and-Keyspaces]].

The Second World War also produced the one-time pad in practical form. If the key is truly random, at least as long as the message, and never reused, the ciphertext reveals no information about the plaintext. This is information-theoretic security, proved by Shannon, and it remains the only widely known scheme with that property. See [[One-Time-Pad]] and [[Information-Theoretic-Security]]. Its key-distribution burden makes it unsuitable for most applications, which is why computational security is the practical alternative.

Another wartime development was the Lorenz cipher, used for high-command teleprinter traffic. Its breaking by Tommy Flowers' Colossus computer demonstrated that electronic machines could perform cryptanalysis at scale. That same capability soon made purely mechanical cipher design obsolete.

## Era three: the mathematical revolution

The 1970s transformed cryptography from an art into a branch of computer science. Three developments define the era.

First, the Data Encryption Standard was published as a federal standard in 1977. DES encrypts 64-bit blocks with a 56-bit key using a Feistel network of 16 rounds. Its design was influenced by IBM's Lucifer cipher and was reviewed by the National Security Agency, which shortened the key from 112 bits to 56 bits. That decision was controversial and, in hindsight, correct in the sense that 56 bits is brute-forceable: the Electronic Frontier Foundation's Deep Crack machine recovered a DES key in 56 hours in 1998, and a 2006 FPGA cluster reduced this to under a day. DES is now retired, and the history of its key length is the standard example for [[Cryptographic-Security-Levels]] and [[Computational-Security]].

Second, Diffie and Hellman published "New Directions in Cryptography" in 1976. They introduced public-key distribution: two parties who have never met can agree on a shared secret by exchanging public values over an insecure channel. The security rests on the difficulty of computing a discrete logarithm in a finite field. The paper also introduced the idea of a one-way function with a trapdoor and a digital signature scheme. This is the origin of key exchange, public-key encryption, and signatures as separate concepts; see [[Diffie-Hellman-Key-Exchange]], [[Public-Key-Encryption]], and [[Digital-Signatures]].

Third, Rivest, Shamir and Adleman published their public-key cryptosystem in 1978, based on the difficulty of factoring the product of two large primes. RSA became and remains the most widely deployed asymmetric algorithm for encryption and signatures, although modern practice uses it mainly for signatures and key encapsulation with carefully specified padding. See [[Introduction-to-RSA]] and [[RSA-OAEP]].

The same decade produced another idea whose importance was not immediately obvious. In 1977 Diffie and Hellman described a "public key cryptosystem" based on the knapsack problem, and Merkle and Hellman built a practical version; it was broken within a few years. The episode established a lasting rule: a hard problem is not enough, because the encryption function may leak the private key. Hardness must be connected to the ability to break the scheme through a reduction, a topic developed in [[Computational-Complexity-in-Cryptography]].

Shannon's 1949 paper "Communication Theory of Secrecy Systems" supplied the theoretical framework earlier than the practical revolution, but its ideas were absorbed gradually. It defined perfect secrecy, showed that the one-time pad achieves it, and introduced the distinction between theoretical and practical secrecy. It is the foundation of [[Information-Theoretic-Security]].

## Era four: formal models and the modern standard

From the 1980s onward, cryptography acquired formal security definitions. Instead of saying "this cipher looks hard to break," researchers defined what it means for an attacker to win a game.

The concept of a one-way function was formalised, and Goldwasser, Micali and Rackoff developed semantic security for encryption: given a ciphertext, a polynomial-time attacker should learn no partial information about the plaintext that they did not already know. This is much stronger than "the attacker cannot recover the whole message." Their work on zero-knowledge proofs also showed how one party can prove knowledge of a secret without revealing it.

For hash functions, the standard properties were named and separated: preimage resistance, second-preimage resistance, and collision resistance. The birthday attack showed that finding a collision in an $n$-bit hash needs roughly $2^{n/2}$ work, a result from [[Birthday-Bound]] that has influenced hash-length choices ever since.

For encryption against active attackers, the notions of chosen-plaintext and chosen-ciphertext security were formalised. A scheme secure against adaptive chosen-ciphertext attack, often written IND-CCA2, became the gold standard. The attack models themselves are defined in [[Chosen-Plaintext-Attacks]], [[Chosen-Ciphertext-Attacks]], [[Known-Plaintext-Attacks]], and [[Ciphertext-Only-Attacks]].

The Advanced Encryption Standard competition ran from 1997 to 2000. NIST invited submissions, held open conferences, and selected the Rijndael design by Belgium's Joan Daemen and Vincent Rijmen. AES was published as FIPS 197 in 2001, supporting 128, 192 and 256-bit keys with a 128-bit block. Its selection process is important as a model: an open competition with public analysis produced an algorithm that has resisted two decades of cryptanalysis. It replaced DES and is documented in [[Advanced-Encryption-Standard]] and [[AES-Internal-Architecture]].

The 1990s and 2000s also saw the rise of practical protocol cryptography. SSL was developed at Netscape and evolved into TLS. Version 1.3, standardised as RFC 8446 in 2018, removed obsolete algorithms, reduced handshake latency, and made forward secrecy the normal case. See [[TLS-1.3]]. Elliptic-curve cryptography moved from theory to deployment because it gives the same security as RSA with much smaller keys; see [[Elliptic-Curve-Diffie-Hellman]] and [[X25519]].

During this period several widely used systems failed in ways that taught new lessons. MD5 and SHA-1 were broken by collision attacks and are deprecated; see [[SHA-1]]. Wired Equivalent Privacy in Wi-Fi failed because of weak key scheduling and nonce reuse. Many systems used the same key for encryption and authentication or reused initialisation vectors. These failures are examined across the attack notes of Module 6, beginning with [[Introduction-to-Cryptanalysis]].

> [!important]+ The pattern of the modern era
>
> The strongest systems of the modern era are not the most complicated. They are the ones with simple, published designs, precise security definitions, and parameters chosen from measured attack complexity. Complexity moved from the algorithm into the proof and the standard.

## Era five: the post-quantum transition

Quantum computing changed the long-term planning of cryptography. In 1994 Peter Shor discovered an algorithm that factors integers and computes discrete logarithms in polynomial time on a sufficiently large quantum computer. Such a machine would break RSA, finite-field Diffie-Hellman, and elliptic-curve cryptography. Lov Grover's 1996 search algorithm gives a quadratic speed-up for brute force, reducing an $n$-bit symmetric key to roughly $n/2$ bits of security, which is manageable by doubling key sizes. See [[Shor-Algorithm]] and [[Grover-Algorithm]].

A subtle attack model appeared alongside this: an adversary can record encrypted traffic today and decrypt it years later when a quantum computer becomes available. This is the "harvest now, decrypt later" scenario, and it motivated early deployment of quantum-resistant key exchange. It is one reason [[Forward-Secrecy-DH]] and [[Perfect-Forward-Secrecy]] are not sufficient by themselves; keys that are ephemeral still rely on a public-key exchange that may be broken retroactively.

NIST began a public post-quantum standardisation process in 2016. Submissions were evaluated on security, performance, and implementation characteristics. In 2022 NIST selected CRYSTALS-Kyber for key encapsulation and CRYSTALS-Dilithium for digital signatures, with SPHINCS+ selected as a hash-based signature backup. The final standards were published in August 2024:

- FIPS 203 specifies ML-KEM, derived from CRYSTALS-Kyber, for key establishment.
- FIPS 204 specifies ML-DSA, derived from CRYSTALS-Dilithium, for digital signatures.
- FIPS 205 specifies SLH-DSA, derived from SPHINCS+, a stateless hash-based signature scheme.

These are final standards, not drafts. Any material describing them as draft algorithms is out of date. Their security rests on structured lattice problems and hash-function properties rather than factoring or discrete logarithms. See [[ML-KEM]], [[ML-DSA]], [[SLH-DSA]], and [[Cryptographic-Standards-and-Recommendations]].

The transition is not a simple replacement. Deployments use hybrid key exchange that combines a classical elliptic-curve exchange with a post-quantum one, so the connection remains secure if either assumption holds. This is described in [[Hybrid-Post-Quantum-Key-Exchange]]. Standards bodies also continue to evaluate additional algorithms to diversify the mathematical assumptions in use.

> [!warning]+ Do not treat post-quantum migration as finished
>
> FIPS 203, 204 and 205 are final, but deployment across protocols, libraries and certificates is ongoing. Migrating a real system requires inventory, interoperability testing, and attention to message sizes. Treat any claim of complete quantum safety with care.

## What history teaches about design

Several rules emerge from the timeline.

Open publication beats secrecy. Every durable standard was publicly specified and publicly attacked. Secret designs, from proprietary cipher chips to unreleased algorithms, have a poor record; see [[Security-Through-Obscurity]].

Key management is as hard as algorithm design. Enigma's collapse and the one-time pad's impracticality both come from key handling. The same is true today when long-lived keys are stored in source code or reused across environments; see [[Insecure-Key-Storage]].

Statistical leakage is relentless. Frequency analysis, Kasiski examination, differential cryptanalysis, linear cryptanalysis and side channels are all ways of extracting structure that the designer hoped to hide. Any deterministic transformation applied repeatedly tends to leak.

Definitions matter. The move from "looks secure" to "secure under a defined game against a defined adversary" is the single most important conceptual advance of the modern era. It allows proofs and comparisons. That is the subject of [[Threat-Models]] and [[Adversary-Models]].

Standards are living documents. DES was once state of the art and is now a historical curiosity. MD5 and SHA-1 followed the same path. A note in this series that recommends an algorithm must also record when that recommendation was checked. [[Cryptographic-Standards-and-Recommendations]] explains the process and the sources to watch.

## Timeline at a glance

- Antiquity to middle ages: substitution and transposition, used for military and diplomatic messages.
- Ninth century: al-Kindi describes frequency analysis, the first cryptanalytic technique.
- Sixteenth to eighteenth centuries: polyalphabetic ciphers, including the Vigenère cipher.
- Nineteenth century: Babbage and Kasiski break polyalphabetic substitution; Kerckhoffs publishes his principles in 1883.
- Early twentieth century: rotor machines and radio-driven cryptanalysis; the Zimmermann Telegram is decrypted in 1917.
- 1930s to 1940s: Enigma and Lorenz broken; Colossus demonstrates electronic cryptanalysis; the one-time pad is used for high-level links.
- 1949: Shannon publishes the mathematical theory of secrecy.
- 1976: Diffie and Hellman introduce public-key distribution.
- 1977 to 1978: DES standardised; RSA published.
- 1997 to 2000: the AES competition; Rijndael selected.
- 2018: TLS 1.3 published as RFC 8446.
- 2024: FIPS 203, 204 and 205 published as final post-quantum standards.

## Summary

The history of cryptography is a move from hiding the method to publishing the method and hiding only the key, from relying on complexity to relying on measured hardness, and from informal assurance to formal security games. The modern practitioner inherits all of these lessons. When you meet a new scheme, ask what adversary it assumes, what property it claims, what assumption it rests on, and whether it has survived public analysis. Those four questions are the historical method made explicit.

## References

- [La cryptographie militaire](https://www.petitcolas.net/fabien/kerckhoffs/index.html) — Auguste Kerckhoffs, Journal des sciences militaires, 1883. Accessed 2026-11-24.
- [Communication Theory of Secrecy Systems](https://doi.org/10.1002/j.1538-7305.1949.tb03624.x) — C. E. Shannon, Bell System Technical Journal 28(4), 1949. Accessed 2026-11-24.
- [New Directions in Cryptography](https://doi.org/10.1109/TIT.1976.1055638) — W. Diffie and M. Hellman, IEEE Transactions on Information Theory 22(6), 1976. Accessed 2026-11-24.
- [A Method for Obtaining Digital Signatures and Public-Key Cryptosystems](https://doi.org/10.1145/359340.359342) — R. Rivest, A. Shamir and L. Adleman, Communications of the ACM 21(2), 1978. Accessed 2026-11-24.
- [FIPS 197: Advanced Encryption Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.197.pdf) — National Institute of Standards and Technology, 2001. Accessed 2026-11-24.
- [FIPS 203: Module-Lattice-Based Key-Encapsulation Mechanism Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.203.pdf) — National Institute of Standards and Technology, 2024. Accessed 2026-11-24.
- [FIPS 204: Module-Lattice-Based Digital Signature Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.204.pdf) — National Institute of Standards and Technology, 2024. Accessed 2026-11-24.
- [FIPS 205: Stateless Hash-Based Digital Signature Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.205.pdf) — National Institute of Standards and Technology, 2024. Accessed 2026-11-24.
- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — Internet Engineering Task Force, 2018. Accessed 2026-11-24.
- [NIST Post-Quantum Cryptography](https://csrc.nist.gov/projects/post-quantum-cryptography) — National Institute of Standards and Technology, current. Accessed 2026-11-24.
