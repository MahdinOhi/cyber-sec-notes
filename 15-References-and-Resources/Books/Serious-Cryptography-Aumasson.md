---
title: "Serious Cryptography (Aumasson)"
module: References and Resources
category: Books
resource_type: book
difficulty: intermediate
status: ACTIVE
last_verified: 2026-11-27
tags:
  - book
  - cryptography
  - modern
  - practical
url: https://nostarch.com/serious-cryptography-2nd-edition
related_modules:
  - 04-Cryptography
  - 07-Web-Security
  - 15-References-and-Resources
---

# Serious Cryptography (Aumasson)

> [!info]+ Key idea
>
> A modern, practice-oriented cryptography book that explains what current primitives do, how they fail, and how to choose between them.

---

## Purpose and audience

The book answers the question a developer asks after a first course: which primitive should I use, and what goes wrong if I use it incorrectly. It covers randomness, encryption, hashing, key exchange, and post-quantum topics with an emphasis on real constraints and implementation mistakes.

The reader should know basic algebra and some programming. It is suitable for developers, security engineers, and students who want current context without a full theoretical treatment.

## Bibliographic record

The table below records only metadata that was confirmed from an official source.
A value of `not verified` means no official page available to this session confirmed the field.

| Field | Recorded value | Verification |
|---|---|---|
| Title | Serious Cryptography, 2nd Edition: A Practical Introduction to Modern Encryption | All listed fields confirmed from the No Starch Press product page |
| Author | Jean-Philippe Aumasson | All listed fields confirmed from the No Starch Press product page |
| Publisher | No Starch Press | All listed fields confirmed from the No Starch Press product page |
| Edition | 2nd edition | All listed fields confirmed from the No Starch Press product page |
| Year | August 2024 | All listed fields confirmed from the No Starch Press product page |
| ISBN | 9781718503847 | All listed fields confirmed from the No Starch Press product page |
| Official URL | https://nostarch.com/serious-cryptography-2nd-edition | All listed fields confirmed from the No Starch Press product page |

## Official source and verification

The No Starch Press product page was retrieved on 2026-11-27. It confirms the full title, author, second edition, August 2024 publication, 376 pages, and ISBN-13 9781718503847. The page notes that the author holds a doctorate in cryptography and designed widely used algorithms.

> [!note]+ Verification limit
>
> Cryptography changes faster than any printed book. Parameter recommendations and algorithm status must be checked against current NIST and standards documents before deployment.

## Organization and main topics

The book begins with the role of randomness and then introduces encryption, hashing, and authentication. It proceeds to key exchange and public-key systems, then to protocol composition and implementation pitfalls. The second edition brings the discussion up to contemporary concerns, including post-quantum transition. Each chapter balances conceptual explanation with practical guidance.

The following study map is a vault learning aid. It is not the publisher's table of contents.
Each entry names a subject and states the practical question that the subject answers.
Check the map against the book before relying on it for exam or course planning.

1. Randomness — why unpredictable bits underpin every cryptographic operation.
2. Symmetric encryption — how modern ciphers protect bulk data.
3. Modes of operation — how a cipher becomes a safe encryption scheme.
4. Hashing — how digests support integrity and identification.
5. Password hashing — how slow, salted functions resist guessing.
6. Message authentication — how integrity becomes authenticity with a key.
7. Key exchange — how two parties agree on a secret in public.
8. Public-key encryption — how key pairs are used safely.
9. Digital signatures — how signatures are generated and verified.
10. Protocol composition — how primitives are combined without weakening them.
11. Implementation pitfalls — how side channels and misuse occur.
12. Key management — how secrets are stored, rotated, and retired.
13. Post-quantum cryptography — why current algorithms face a future threat.
14. Algorithm selection — how to choose primitives for a real project.
15. Standards alignment — how the book's guidance maps to current documents.
16. Review habits — how to audit a cryptographic design critically.

```mermaid
flowchart TD
  A["Randomness"]
  B["Encryption"]
  A --> B
  C["Integrity"]
  B --> C
  D["Key exchange"]
  C --> D
  E["Post-quantum"]
  D --> E
```

The diagram is a modern dependency chain. Randomness and key management appear early because failures there cannot be repaired by a stronger cipher later.

## Where this resource fits

The difficulty level recorded for this resource is `intermediate`. That level describes the reading effort, not the importance of the subject. A resource at a higher level can still be useful to a beginner when it is consulted one section at a time.

The vault position of this note is in `15-References-and-Resources/Books`. The subject belongs primarily to 04-Cryptography. Related notes listed below give alternative explanations or a structured revision plan. Read this note as a guide to choosing and using a resource, not as a replacement for the resource itself.

A learner should revisit this note after finishing the book. The verification fields record what was known at the time of writing. A later edition, a retired URL, or a corrected author list changes the record. Updating one field with evidence is better than replacing the entire note with a fresh but untraceable summary.

## Deep dive: concepts that matter

The paragraphs below explain the ideas that make this resource worth studying.
They are original vault writing. They do not reproduce or paraphrase the book's text.

Randomness is the foundation of almost every cryptographic operation. Keys, nonces, salts, and challenges must be unpredictable in the way the protocol requires. A value that looks random to a human can still be generated by a predictable process. A learner should distinguish entropy collection from random number generation and explain why a small seed cannot produce unlimited unpredictability. That distinction explains many real failures.

Authenticated encryption combines confidentiality and integrity in one construction. Encrypting and then appending a hash is not automatically equivalent, because a flawed composition can leak information or accept modified messages. A learner should compare a composed scheme with an integrated mode on a synthetic message. The point is to see why modern guidance favors a single well-analyzed construction over a hand-built combination.

Password hashing is deliberately slow and salted. Speed is undesirable because it helps an attacker test guesses. A salt prevents one precomputed table from serving many users. A learner should explain why a general-purpose hash is unsuitable for passwords and how a memory-hard function changes the attacker's cost. The explanation should stay at the level of properties rather than specific parameter numbers, which change over time.

Key exchange lets two parties agree on a secret over an open channel. The security depends on authenticating the parties as well as on the mathematics of the exchange. A learner should mark where authentication occurs in a synthetic exchange and what would happen if it were omitted. The exercise makes it clear that an unauthenticated exchange can be defeated by an attacker who relays messages between the parties.

Digital signatures provide a verifiable link between a key holder and a message. Verification uses a public key, but the public key must itself be trusted. A learner should describe how a public key becomes trusted in a synthetic system. That question leads to certificates, key pins, and other trust anchors, and it shows that a signature is only as strong as the identity binding behind it.

Composition is where many systems fail. A primitive that is safe alone can become unsafe when reused with a different nonce scheme, a different key, or a different encoding. A learner should list the contexts in which a key is used in a synthetic application and check for reuse. The habit of tracking key and nonce usage separately catches errors that algorithm selection alone cannot catch.

Post-quantum cryptography prepares for attackers with large quantum computers. The threat is not that all encryption becomes readable immediately, but that long-lived confidential data recorded today could be decrypted later. A learner should explain why migration planning starts before a practical attack exists. The discussion should note that standards are still evolving and that hybrid deployments may be used during transition.

Library discipline is the practical lesson. Implementers should use maintained libraries, follow current guidance, and avoid custom designs for production use. A learner should write a short checklist for reviewing a cryptographic code change. The checklist should include key management, nonce handling, error behavior, and dependency currency. That checklist turns the book's concepts into a repeatable engineering habit.

## Topic-to-module study table

This table turns the study map into a plan. The module column names a vault folder as path text.
The exercise column points to one of the practical tasks listed earlier in this note.

| Subject | Vault module | Suggested exercise |
|---|---|---|
| Randomness | `04-Cryptography` | Generate synthetic random values |
| Symmetric encryption | `07-Web-Security` | Implement a teaching-only authenticated encryption example with a library |
| Modes of operation | `15-References-and-Resources` | Compare two password-hashing configurations on a synthetic dataset |
| Hashing | `04-Cryptography` | Write a short review of a synthetic protocol design |
| Password hashing | `07-Web-Security` | Check one algorithm recommendation against a current NIST document |
| Message authentication | `15-References-and-Resources` | Generate synthetic random values |
| Key exchange | `04-Cryptography` | Implement a teaching-only authenticated encryption example with a library |
| Public-key encryption | `07-Web-Security` | Compare two password-hashing configurations on a synthetic dataset |
| Digital signatures | `15-References-and-Resources` | Write a short review of a synthetic protocol design |
| Protocol composition | `04-Cryptography` | Check one algorithm recommendation against a current NIST document |
| Implementation pitfalls | `07-Web-Security` | Generate synthetic random values |
| Key management | `15-References-and-Resources` | Implement a teaching-only authenticated encryption example with a library |

## Technical depth and learning curve

The depth is intermediate to advanced. Mathematical detail is present but kept purposeful. The book is strongest where it explains why a choice is safe and how implementations fail. It does not replace a standards document or a formal proof.

## Prerequisites

Readers who already know the items below move through Serious Cryptography (Aumasson) without frequent interruptions.

- Basic algebra and modular arithmetic
- Introductory programming
- Understanding of confidentiality and integrity
- Awareness of common protocol terms
- Access to current standards for cross-checking
- Interest in implementation quality

## Exercises and practical work

1. Generate synthetic random values and test basic statistical properties
2. Implement a teaching-only authenticated encryption example with a library
3. Compare two password-hashing configurations on a synthetic dataset
4. Write a short review of a synthetic protocol design
5. Check one algorithm recommendation against a current NIST document

Use synthetic data and libraries intended for teaching. Do not handle real credentials or deploy experimental constructions.

## Programming languages and tools

The practical material associated with Serious Cryptography (Aumasson) uses the following languages and tools.

- Python is convenient for examples
- C is relevant for implementation pitfalls
- Cryptographic libraries are preferred over hand-written primitives
- Standards prose is companion reading
- Command-line tools support test vectors

## Mapping to vault modules

The list below connects Serious Cryptography (Aumasson) to the vault modules that teach the same concepts.

- `04-Cryptography/Practical-Implementations` — library use and mistakes.
- `04-Cryptography/Cryptographic-Protocols` — composition of primitives.
- `07-Web-Security/Authentication-Security` — password and token protection.

Related notes inside this domain: [[Applied-Cryptography-Schneier]], [[Cryptography-and-Network-Security-Stallings]], [[Study-Guide-Applied-Cryptography]], [[00-Book-Index]].

## Strengths

- Current edition with post-quantum context
- Strong practical focus
- Clear explanation of implementation failure modes
- Full bibliographic record verified from the publisher
- Good bridge from theory to library use

## Limitations

- Second edition still dates quickly in this field
- Not a formal proof-oriented text
- Parameter details need current standards
- No verified first-edition record in this vault
- Assumes some programming background

## Recommended reading order

Read randomness first. Continue with symmetric encryption and integrity, then key exchange and signatures. Move to protocol composition and implementation pitfalls. Finish with post-quantum material and a current standards check. Keep a separate list of every parameter that the book states as a recommendation. Check each list entry against the current standard before using it in any real configuration.

## Quick reference table

Use this table to find a subject and the question it answers. The module column gives a path text entry.

| Subject | Question answered | Vault module |
|---|---|---|
| Randomness | why unpredictable bits underpin every cryptographic operation. | `04-Cryptography` |
| Symmetric encryption | how modern ciphers protect bulk data. | `04-Cryptography` |
| Modes of operation | how a cipher becomes a safe encryption scheme. | `04-Cryptography` |
| Hashing | how digests support integrity and identification. | `04-Cryptography` |
| Password hashing | how slow, salted functions resist guessing. | `04-Cryptography` |
| Message authentication | how integrity becomes authenticity with a key. | `04-Cryptography` |
| Key exchange | how two parties agree on a secret in public. | `04-Cryptography` |
| Public-key encryption | how key pairs are used safely. | `04-Cryptography` |
| Digital signatures | how signatures are generated and verified. | `04-Cryptography` |
| Protocol composition | how primitives are combined without weakening them. | `04-Cryptography` |
| Implementation pitfalls | how side channels and misuse occur. | `04-Cryptography` |
| Key management | how secrets are stored, rotated, and retired. | `04-Cryptography` |

## Study session workflow

Before reading, open the bibliographic record and the verification section of this note. Decide whether the status is strong enough for your purpose. If the status is `UNVERIFIED`, treat the description as a learning goal rather than as a statement about a specific publication. Confirm the official URL yourself when the field is `not verified`.

During reading, keep the study map beside you. Mark each topic that you can explain without looking at another source. Return to the deep-dive paragraphs for the topics you cannot yet explain. Write a short answer in your own words and record where you found the evidence.

After reading, choose one exercise from this note and one vault module from the mapping section. Complete the exercise in an isolated lab using synthetic data. Record what you observed separately from what you inferred. That separation is the habit that makes security study reliable.

## Study checklist

Use these questions to test understanding after each reading session.
Answer them in your own words and check each answer against the official source listed below.

1. Explain in your own words: Randomness?
2. Explain in your own words: Symmetric encryption?
3. Explain in your own words: Modes of operation?
4. Explain in your own words: Hashing?
5. Explain in your own words: Password hashing?
6. Explain in your own words: Message authentication?
7. Explain in your own words: Key exchange?
8. Explain in your own words: Public-key encryption?
9. Explain in your own words: Digital signatures?
10. Explain in your own words: Protocol composition?
11. Explain in your own words: Implementation pitfalls?
12. Explain in your own words: Key management?
13. Explain in your own words: Post-quantum cryptography?
14. Explain in your own words: Algorithm selection?
15. Explain in your own words: Standards alignment?
16. Explain in your own words: Review habits?

## Verification checklist for future maintainers

Run through these checks before changing a field in this note.

1. Open the official URL listed in the frontmatter and confirm that it still resolves.
2. Confirm that the page names the same title: Serious Cryptography, 2nd Edition: A Practical Introduction to Modern Encryption.
3. Confirm the author field against the same page before changing it.
4. Check whether a newer edition exists and record the publisher's own wording.
5. Compare the edition field with the page: 2nd edition.
6. Compare the year field with the page: August 2024.
7. Verify the ISBN before using it in a purchase or library request.
8. Update `last_verified` only on the day the check is actually performed.

## Verification status

Status is `ACTIVE`. The No Starch Press product page was retrieved on 2026-11-27 and confirmed title, author, edition, publication date, page count, and ISBN.

## References

- - [Serious Cryptography, 2nd Edition](https://nostarch.com/serious-cryptography-2nd-edition) — No Starch Press. Accessed 2026-11-27.
- `15-References-and-Resources/LEARNING-PLAN.md` — vault planning document and quality framework. Accessed 2026-11-27.
