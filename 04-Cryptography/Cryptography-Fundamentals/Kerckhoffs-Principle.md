---
title: Kerckhoffs's Principle
aliases:
  - Kerckhoffs Principle
  - Kerckhoffs's Law
tags:
  - cryptography
  - fundamentals
  - design-principles
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Kerckhoffs's Principle

> [!info]+ Key idea
>
> Kerckhoffs's principle says that a cryptographic system should remain secure even if the attacker knows everything about how it works; only the key should be secret. Public algorithms can be scrutinised, standardised and replaced, while secret designs cannot be evaluated and fail silently.

## Historical origin

In 1883 the Dutch cryptographer Auguste Kerckhoffs published a series of articles on military cryptography in the Journal des sciences militaires. He was writing at a time when armies used codebooks and cipher machines, and he wanted to state what a good military cipher system required in practice. His paper listed six requirements.

The system should be unbreakable in practice, even if not mathematically unbreakable.

Compromising the system should not inconvenience the correspondents, meaning that a change of key should be enough to restore security.

The key should be memorable without written notes and easily changed.

The ciphertext should be transmittable by telegraph, reflecting the communication technology of the time.

The apparatus should be portable and operable by one person.

The system should be easy to use, requiring neither long instructions nor strained concentration.

The second requirement is the one that became famous. It states that the enemy may know the system; security must not depend on keeping the method secret. Claude Shannon later restated this as the maxim "the enemy knows the system," and modern cryptography treats it as a foundational design rule; see [[History-and-Evolution-of-Cryptography]] and [[Information-Theoretic-Security]].

It is worth noticing that Kerckhoffs's list is practical, not abstract. He was concerned with field operations, key changes, telegraph transmission and ease of use. The modern principle inherits that practical spirit: it is about building systems that remain safe under realistic conditions of exposure and human error.

## The precise claim

The principle is often shortened to "the algorithm should be public and the key secret." That is a useful summary but slightly too strong. The exact claim is about where security resides.

A system satisfying the principle is secure under the assumption that the attacker knows the complete specification: the algorithm, the implementation structure, the key length, the mode of operation, and the environment. Only the key is unknown. If knowing those details lets the attacker break the system, the system fails the principle, regardless of whether the details are actually published.

This means the principle is a design requirement, not a publication requirement. An algorithm can satisfy it and still be kept secret for a time, but keeping it secret adds no security that can be relied upon. Conversely, publishing an algorithm that relies on hidden details for security is dishonest, because the claim collapses once those details are known.

> [!important]+ The enemy knows the system
>
> Shannon's restatement is not pessimism. It is the assumption that makes security measurable. If a design only works while the attacker is ignorant, its strength cannot be quantified. See [[Computational-Security]].

## Why the principle is sound

Several independent arguments support the modern preference for public algorithms.

Public scrutiny finds flaws. When many skilled people examine a design, mistakes are found before attackers exploit them. The AES competition and the post-quantum standardisation process both relied on open publication and public attack; see [[Cryptographic-Standards-and-Recommendations]].

Security claims become verifiable. A published algorithm with a stated security goal can be analysed. A secret algorithm cannot be independently evaluated, so claims about it are untestable; see [[Security-Through-Obscurity]].

Standardisation becomes possible. Interoperable systems need a common specification. If every vendor keeps its algorithm secret, products cannot communicate and users cannot switch; see [[Cryptographic-Algorithms]].

Key management scales. A design whose security rests on a short key can change that key when compromise is suspected. A design whose security rests on a hidden method requires redesign and redeployment when the method leaks; see [[Keys-and-Keyspaces]].

Insider risk is reduced. In a secret design, every engineer who knows the design is a potential source of leakage. In a public design, only the keys need protection, and those can be held by far fewer people.

Failure is contained. If a published algorithm is broken, the whole community learns at once and can migrate. If a secret algorithm is broken quietly, an attacker may exploit it for years while the owner remains unaware.

These arguments do not mean that publishing everything is always wise. Operational details such as which systems are deployed, where keys are stored and what monitoring exists may legitimately be confidential. The principle concerns the mechanism that provides security, not every fact about the system.

## The principle in modern standards

Modern standardisation bodies apply the principle systematically. Algorithms are published as FIPS documents or RFCs, analysed by researchers, and implemented in multiple independent libraries. Test vectors let implementers check correctness; see [[Cryptographic-Algorithms]].

NIST's Advanced Encryption Standard competition published all candidate algorithms and invited attack. The selected design, Rijndael, became FIPS 197. The post-quantum process followed the same model, producing final standards FIPS 203 for ML-KEM, FIPS 204 for ML-DSA and FIPS 205 for SLH-DSA in 2024; see [[Advanced-Encryption-Standard]], [[ML-KEM]], [[ML-DSA]], and [[SLH-DSA]].

The principle also applies to protocols. TLS 1.3 is specified in RFC 8446 with every message and key derivation described; see [[TLS-1.3]]. Security does not come from hiding the handshake but from the strength of the keys and the correctness of the transcript binding; see [[Finished-Messages]].

> [!note]+ Open design versus open source
>
> Kerckhoffs's principle is about the design, not necessarily the implementation source code. A proprietary implementation can follow the principle if its algorithm is public and its security depends only on keys. Conversely, open source code that relies on a hidden protocol detail fails the principle.

## Nuances and limits

The principle is widely accepted but easy to overinterpret.

It does not forbid keeping keys secret. That is the entire point: all secrecy moves to the key.

It does not forbid layer of obscurity that add cost to an attacker. Hiding a network topology or using non-standard ports may reduce opportunistic scanning. The error is relying on such measures as the primary defence; see [[Security-Through-Obscurity]].

It does not guarantee security. A public algorithm can be weak. Publication enables analysis; it does not ensure that analysis has happened or that the design survived it; see [[Cryptography-vs-Cryptanalysis-vs-Cryptology]].

It assumes sound implementation. A perfect design with a timing leak is insecure; see [[Timing-Attacks]].

It does not address human factors. A public algorithm with a confusing interface will be misused; see [[Misuse-Resistant-Encryption]].

A related but weaker idea is "security through diversity," where different systems use different algorithms so that a single break does not affect all of them. This can be useful at the ecosystem level but does not justify secret designs.

```mermaid
flowchart TD
    A["Design a cryptographic system"] --> B{"Does security depend on the method being secret?"}
    B -->|"Yes"| C["Fails Kerckhoffs principle"]
    C --> D["No public scrutiny, fragile to leaks"]
    B -->|"No"| E["Security rests on the key"]
    E --> F["Publish the algorithm"]
    F --> G["Public cryptanalysis"]
    G --> H{"Weakness found?"}
    H -->|"Yes"| I["Fix or replace algorithm"]
    I --> G
    H -->|"No"| J["Confidence and standardisation"]
```

The diagram shows why public design is a process rather than a one-time decision. Publication starts a loop of attack and improvement; the result is a standard that many implementations can use safely.

## Consequences for evaluation

When evaluating a system, the principle suggests a specific line of questioning.

Is the algorithm published in a standard or a peer-reviewed specification? If not, why not?

Does the security claim still hold if the attacker knows every detail? If not, what exactly is being hidden?

Has the design been analysed by people other than its authors? Where is the analysis published?

Are the parameters and modes specified unambiguously, so that independent implementations interoperate?

What happens when a key is compromised? Can security be restored by changing the key alone?

These questions are practical, not philosophical. A vendor who refuses to answer them is asking the customer to trust an unevaluated claim. See [[Cryptographic-Standards-and-Recommendations]].

> [!tip]+ A concise test
>
> Imagine the complete specification appearing in a public document tomorrow. If the system would still be safe, the design follows Kerckhoffs's principle. If not, its security depends on secrecy of the method.

## The six requirements in modern language

Kerckhoffs's original list is often reduced to a single sentence, which loses useful context. Reading all six requirements in modern terms shows that he was describing a complete engineering discipline.

The first requirement, practical unbreakability, corresponds to a security claim under a realistic adversary. Kerckhoffs accepted that mathematical unbreakability might be unattainable and asked instead that the system resist the attackers of his day. Modern cryptography makes the same distinction between theoretical and computational security; see [[Computational-Security]].

The second requirement, that compromise of the system should not inconvenience the correspondents, is the key idea. In modern terms, security must be renewable by changing the key. This anticipates key rotation, revocation and rekeying; see [[Keys-and-Keyspaces]].

The third requirement, that the key be memorable and easily changed, is an early recognition of human factors. Today we would say that key management must be usable, and that systems which force users into insecure workarounds will fail; see [[Password-Hashing]].

The fourth requirement, telegraph compatibility, is technology-specific but expresses a general truth: cryptographic mechanisms must fit the medium they travel over. Modern equivalents include packet sizes, bandwidth constraints and encoding rules; see [[Cryptographic-Algorithms]].

The fifth requirement, portability and single-operator use, anticipates deployment constraints. A system that requires specialised infrastructure will not be used widely, and a system that requires two people to operate has more opportunities for procedural failure.

The sixth requirement, ease of use, is the most modern of all. Complex systems are misused. The principle that security interfaces should be misuse-resistant is a direct descendant; see [[Misuse-Resistant-Encryption]].

> [!note]+ Kerckhoffs was an engineer
>
> His requirements cover operations, usability and deployment as well as secrecy. Treating the principle as only a slogan about publishing algorithms misses much of its value.

## The principle in cryptanalysis

The principle also explains how cryptanalysis is organised. Because the algorithm is assumed known, researchers can study its structure directly. They look for differential characteristics, linear approximations, algebraic relations, biased outputs and weak key schedules; see [[Differential-Cryptanalysis]] and [[Linear-Cryptanalysis]].

This work is only possible when specifications are public. A cipher whose details are hidden cannot be analysed in this way, and its weaknesses will be discovered by attackers with reverse engineering skills instead. The contrast is between flaws found by researchers who publish them and flaws found by attackers who exploit them; see [[Cryptography-vs-Cryptanalysis-vs-Cryptology]].

Open analysis also produces accumulated knowledge. When a new design appears, researchers can apply techniques developed against earlier ciphers. This is why proposals that reuse well-understood structures are easier to gain confidence in, and why novel structures require more scrutiny; see [[Classical-Cryptography]] and [[Modern-Cryptography]].

## Key management as the consequence

Accepting the principle moves all secrecy into the key. That has a practical consequence: key management becomes the central engineering problem.

If the algorithm is public, an attacker who obtains a key can decrypt everything protected by it. Keys therefore need secure generation from unpredictable sources; see [[Secure-Random-Number-Generation]]. They need storage that resists theft, such as hardware modules or encrypted key stores; see [[Insecure-Key-Storage]]. They need limited lifetimes so that exposure is bounded; see [[Session-Keys]]. They need revocation when compromised; see [[Public-Key-Infrastructure]].

This is a smaller and more tractable problem than hiding an entire algorithm, because keys are small, replaceable and can be protected by physical and technical controls. The principle is therefore not just philosophically attractive; it is operationally superior; see [[Keys-and-Keyspaces]].

## Limits of the principle in practice

The principle does not settle every design question.

It says nothing about the quality of the algorithm. A public cipher can be weak, and publication alone is not evidence of strength; see [[Cryptographic-Standards-and-Recommendations]].

It says nothing about implementation. A perfect design can leak through timing, power or error messages; see [[Side-Channel-Attacks]].

It says nothing about protocol logic. A secure primitive can be combined incorrectly; see [[Protocol-Design-Principles]].

It does not forbid legitimate secrecy of non-mechanism details. Keeping deployment topology, monitoring configuration or incident plans confidential is sensible. The rule applies to the mechanism that provides security.

It can be misused as a rhetorical device. A vendor may publish an algorithm but keep the parameters, padding rules or key schedule secret, which is effectively obscurity. Full disclosure means all details needed to evaluate the security claim; see [[Security-Through-Obscurity]].


## Contrast with earlier practices

Military cryptography before Kerckhoffs often treated the method itself as a secret. Codebooks, cipher disks and procedural rules were closely held, and operators were trained to protect them. When a method was captured, the entire system had to be replaced, which was slow and expensive during a campaign; see [[History-and-Evolution-of-Cryptography]].

The practical problem was not only espionage. A secret method could not be evaluated by anyone outside a small circle, so weaknesses in key schedules, rotor wiring or procedures often went unnoticed until an enemy exploited them. Kerckhoffs's second requirement was a direct response: a compromised system should be restored by changing the key, not by inventing a new method.

Modern practice has taken this to its logical conclusion. Algorithms are published as standards, implementations are open to inspection, and security is concentrated in keys that are small enough to protect and cheap enough to replace; see [[Cryptographic-Standards-and-Recommendations]] and [[Keys-and-Keyspaces]].

> [!note]+ A historical compromise
>
> Some designs kept the algorithm secret while also using a key. This provided a period of added difficulty, but once the design leaked, only the key remained. Such systems were not secure by Kerckhoffs's standard even when they were hard to break in practice; see [[Security-Through-Obscurity]].
The principle also shapes education. Students are taught published algorithms precisely because learning a hidden method would teach only that method, while learning a standard teaches transferable reasoning about security properties and attack models; see [[Cryptographic-Algorithms]] and [[Adversary-Models]].

## Summary

Kerckhoffs's principle requires that a cryptographic system remain secure when the attacker knows everything except the key. Originating in nineteenth-century military requirements and restated by Shannon, it underlies public algorithm publication, peer review, standardisation and manageable key compromise. It does not forbid keeping keys or operational details secret, and it does not by itself guarantee security. Its opposite, relying on hidden design, is the subject of [[Security-Through-Obscurity]].

## References

- [La cryptographie militaire](https://www.petitcolas.net/fabien/kerckhoffs/index.html) — Auguste Kerckhoffs, Journal des sciences militaires, 1883. Accessed 2026-11-24.
- [Communication Theory of Secrecy Systems](https://doi.org/10.1002/j.1538-7305.1949.tb03624.x) — C. E. Shannon, Bell System Technical Journal 28(4), 1949. Accessed 2026-11-24.
- [RFC 4949: Internet Security Glossary, Version 2](https://www.rfc-editor.org/rfc/rfc4949) — Internet Engineering Task Force, 2007. Accessed 2026-11-24.
- [FIPS 197: Advanced Encryption Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.197.pdf) — National Institute of Standards and Technology, 2001. Accessed 2026-11-24.
- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — Internet Engineering Task Force, 2018. Accessed 2026-11-24.
- [NIST Post-Quantum Cryptography](https://csrc.nist.gov/projects/post-quantum-cryptography) — National Institute of Standards and Technology, current. Accessed 2026-11-24.
