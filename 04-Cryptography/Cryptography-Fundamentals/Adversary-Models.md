---
title: Adversary Models
aliases:
  - Adversarial Models
  - Attacker Models
tags:
  - cryptography
  - fundamentals
  - security-models
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Adversary Models

> [!info]+ Key idea
>
> An adversary model is a formal description of what an attacker can observe, query, control and compute. Security definitions are written relative to such models, so a scheme proven secure against a passive observer may fail against one who can choose ciphertexts. Naming the model is part of any meaningful security claim.

## Why models must be formal

In everyday security work, saying "the attacker is hostile" is enough to start a discussion. In cryptography it is not enough. A security proof needs a precise set of attacker capabilities; otherwise it is unclear what was proved. Adversary models supply that precision.

A model specifies several things. What information the attacker sees. Which operations the attacker can invoke and how often. Whether the attacker must commit to a choice in advance or can adapt. How much time and memory the attacker has. What counts as success. Whether the attacker can choose keys, influence randomness, or measure physical properties.

Changing any of these changes the model. An attacker who only sees ciphertexts is far weaker than one who can submit chosen plaintexts and inspect the results. A scheme secure against the first may be trivially broken by the second; see [[Ciphertext-Only-Attacks]] and [[Chosen-Plaintext-Attacks]].

> [!important]+ Attack models are capabilities, not techniques
>
> A model describes what the attacker is allowed to do. An attack technique is what they actually do with those capabilities. Frequency analysis is a technique; ciphertext-only access is a model. Confusing the two leads to statements like "this scheme resists chosen plaintext" without saying what the attacker can do with it.

## The hierarchy of access models

The classical models are ordered by the information and access the attacker has.

Ciphertext-only attack. The attacker obtains one or more ciphertexts and no corresponding plaintext. This is the weakest model and therefore the one that any deployed scheme must resist at minimum; see [[Ciphertext-Only-Attacks]].

Known-plaintext attack. The attacker knows some plaintext-ciphertext pairs, perhaps from predictable headers or leaked content; see [[Known-Plaintext-Attacks]].

Chosen-plaintext attack. The attacker can select messages and obtain their encryptions under the target key. This corresponds to an attacker who can inject packets into a protocol; see [[Chosen-Plaintext-Attacks]].

Chosen-ciphertext attack. The attacker can also submit ciphertexts and learn information about the decryption result, such as whether it succeeded; see [[Chosen-Ciphertext-Attacks]].

Each model includes the capabilities of the previous ones. Security in a stronger model implies security in the weaker ones, but not the reverse. Modern standards generally require at least chosen-plaintext security and, for interactive protocols, chosen-ciphertext security; see [[Computational-Security]].

The diagram below places the main models on a spectrum of attacker capability.

```mermaid
flowchart LR
    A["Ciphertext only: observe"] --> B["Known plaintext: observe some pairs"]
    B --> C["Chosen plaintext: encrypt selected messages"]
    C --> D["Chosen ciphertext: decrypt selected values"]
    D --> E["Adaptive and active: choose queries step by step"]
    E --> F["Physical: measure timing, power or faults"]
    F --> G["Compromise: keys or endpoints exposed"]
```

The diagram is a spectrum, not a list of mutually exclusive categories. A real attacker may combine several capabilities. Cryptographic proofs typically address one point on the spectrum at a time, which is why a scheme can satisfy one definition and fail at another.

## Formal security games

A model is turned into a definition through a game between a challenger and an attacker. The game fixes exactly what the attacker may query and what winning means.

For chosen-plaintext security, the game proceeds as follows. The challenger generates a key. The attacker may query an encryption oracle on chosen messages. The attacker then submits two equal-length messages $m_0$ and $m_1$. The challenger chooses a random bit $b$ and returns $E(k, m_b)$. The attacker continues querying and outputs a guess $b'$. The attacker wins if $b' = b$, and the advantage is

$$\text{Adv} = \left| \Pr[b' = b] - \tfrac{1}{2} \right|$$

Here $b$ is the hidden bit, $b'$ is the guess, and $1/2$ is the random-guessing baseline. See [[Chosen-Plaintext-Attacks]] and [[Chosen-Ciphertext-Attacks]] for the versions with decryption oracles.

For unforgeability of a MAC or signature, the attacker can request tags on chosen messages and wins by producing a valid tag on a message that was never queried; see [[Message-Authentication-Codes]] and [[Digital-Signatures]].

For hash functions, the attacker wins by finding a collision, a preimage or a second preimage; see [[Hash-Properties]] and [[Birthday-Bound]].

The game formulation makes assumptions visible. If the definition gives the attacker no decryption oracle, the scheme is not claimed secure against chosen-ciphertext attacks. If it gives the noise-free oracle, it says nothing about timing; see [[Side-Channel-Attacks]].

## Adaptive versus non-adaptive attackers

An important distinction is whether the attacker must choose all queries in advance.

A non-adaptive attacker submits a batch of queries and receives answers. This is sometimes sufficient for a first analysis and easier to prove.

An adaptive attacker chooses the next query based on answers already received. This is more realistic for interactive protocols and is strictly stronger. Chosen-ciphertext security is often divided into a non-adaptive version, sometimes called CCA1 or lunchtime attack, and an adaptive version called CCA2, which is the standard target; see [[Chosen-Ciphertext-Attacks]].

The distinction matters because many attacks are adaptive by nature. Padding-oracle attacks choose each modified ciphertext based on the previous response; see [[Padding-Oracle-Attacks]]. A proof against non-adaptive attackers does not cover this.

## Resource bounds

A model also limits the attacker's resources. The standard theoretical bound is polynomial time in the security parameter; see [[Computational-Security]]. Concrete statements use explicit numbers.

Time $t$ measures the number of computational steps or a realistic estimate of wall-clock work.

Queries $q$ count how many oracle calls the attacker makes, such as encryptions or decryptions.

Memory $s$ measures storage, which matters for meet-in-the-middle and birthday attacks; see [[Meet-in-the-Middle-Attacks]] and [[Birthday-Bound]].

Success probability $\epsilon$ measures how often the attacker achieves the goal.

A typical concrete claim says that no attacker with time below $t$, fewer than $q$ queries and memory below $s$ succeeds with probability greater than $\epsilon$. These parameters are compared against operational limits: how long a secret must stay secret, how many messages will be sent, and what an attacker can afford; see [[Cryptographic-Security-Levels]].

> [!note]+ Resources grow over time
>
> A bound that was comfortable decades ago may be trivial today. DES was once considered secure against brute force; see [[History-and-Evolution-of-Cryptography]]. Quantum computing changes the resource model for specific problems; see [[Shor-Algorithm]] and [[Grover-Algorithm]].

## Beyond the classical models

Several additional adversary models appear in modern cryptography.

The related-key model lets the attacker obtain encryptions under keys related in a known way. It is relevant when key derivation is flawed; see [[Related-Key-Attacks]].

The chosen-prefix model lets the attacker choose the beginning of a message before a collision is found; see [[Chosen-Prefix-Collision-Attacks]].

The unknown key-share model considers an attacker who convinces one party that a key is shared with the wrong party; see [[Unknown-Key-Share-Attacks]].

Side-channel models give the attacker physical measurements such as timing, cache behaviour, power consumption or electromagnetic emissions; see [[Timing-Attacks]], [[Cache-Attacks]], and [[Power-Analysis]].

Fault models let the attacker induce errors in computation and observe the results; see [[Fault-Injection]] and [[Differential-Fault-Analysis]].

Insider models give the attacker legitimate access, such as a dishonest server or a compromised participant; see [[Threat-Models]].

Quantum models allow the attacker to use quantum algorithms; see [[Post-Quantum-Cryptography]].

Each of these models changes what must be proved. A scheme secure in the standard model may be vulnerable when side channels are allowed, and a scheme secure against classical attackers may fail against quantum ones.

## Choosing the right model

The model should come from the deployment, not from convenience. A protocol that accepts attacker-supplied ciphertexts and returns distinct errors is effectively giving a chosen-ciphertext oracle, whether or not the designers intended it; see [[Insecure-Error-Handling]] and [[Padding-Oracle-Attacks]]. A device that an attacker can hold in a lab is exposed to side channels and faults.

A common engineering error is to prove a scheme secure in a weak model and then deploy it in a setting with more capable attackers. The proof remains true but irrelevant. The reverse error, demanding the strongest model for every component, wastes resources and may lead to unusable designs. Threat modelling decides the right level; see [[Threat-Models]].

> [!tip]+ A practical checklist
>
> Ask: can the attacker observe, modify, inject, replay, choose inputs, choose keys, measure physical signals, or compromise endpoints? Is the interaction adaptive? What are realistic time, query and memory bounds? Then check that the scheme's security definition covers those answers.

## Worked comparison of security notions

The practical meaning of the models becomes clear when the same scheme is evaluated under each.

Consider a cipher that encrypts by applying a fixed permutation to each block with no randomness, such as ECB; see [[ECB]]. Under a ciphertext-only model, an attacker sees repeated blocks and learns that the corresponding plaintext blocks are equal. That already breaks a security claim of confidentiality for structured data. Under a known-plaintext model the attacker learns which ciphertext corresponds to a known block. Under a chosen-plaintext model the attacker can build a full dictionary. Under a chosen-ciphertext model, if decryption errors differ, the attacker may gain even more; see [[Ciphertext-Only-Attacks]], [[Known-Plaintext-Attacks]], [[Chosen-Plaintext-Attacks]], and [[Chosen-Ciphertext-Attacks]].

Now consider a properly randomised AEAD scheme with unique nonces. Ciphertext-only access reveals almost nothing beyond length. Known plaintext does not help because the nonce changes the keystream. Chosen plaintext does not help because the attacker cannot choose the nonce. Chosen ciphertext does not help because modified ciphertexts fail the tag check and return a uniform error; see [[AEAD]] and [[GCM]].

The comparison shows why the model matters more than the raw cryptographic primitive. Both examples use the same AES block cipher internally; the difference is the construction and its usage rules; see [[Cryptographic-Schemes]].

> [!important]+ Match the model to the interface
>
> If an application exposes a decryption endpoint that returns distinct errors, it has created a chosen-ciphertext oracle whether or not the specification mentions one. Review the actual interface, not just the design document; see [[Padding-Oracle-Attacks]].

## Probabilistic and malicious adversaries

Another axis concerns how the attacker behaves.

A semi-honest or honest-but-curious adversary follows the protocol but tries to learn extra information from the messages it sees. This model is useful for analysing privacy properties and for protocols among cooperating parties; see [[Secure-Group-Communication]].

A malicious adversary may deviate from the protocol in arbitrary ways, sending malformed messages, aborting selectively or lying about inputs. Security against malicious adversaries is harder to achieve and is the standard assumption for public protocols; see [[Protocol-Design-Principles]].

A covert adversary cheats but tries not to be caught. This intermediate model appears in some multi-party computation research.

The distinction matters because a protocol secure against semi-honest participants can fail completely against malicious ones. For example, a party that submits a malformed public key may cause another party to derive a predictable shared secret; see [[Weak-DH-Parameter-Attacks]] and [[Unknown-Key-Share-Attacks]].

## Leakage and physical models

Standard security games assume the attacker interacts only through specified interfaces. Real attackers can observe physical properties.

Timing models let the attacker measure how long operations take. Differences caused by secret-dependent branches or memory access can reveal key bits; see [[Timing-Attacks]] and [[Cache-Attacks]].

Power and electromagnetic models let an attacker with physical access measure electrical behaviour; see [[Power-Analysis]] and [[Electromagnetic-Analysis]].

Fault models let the attacker induce computation errors with voltage, clock or laser manipulation; see [[Fault-Injection]] and [[Differential-Fault-Analysis]].

Memory models let the attacker read residual data from memory, swap files or snapshots; see [[Insecure-Key-Storage]].

These capabilities are not covered by ordinary CPA or CCA proofs. A scheme can be provably secure and trivially breakable on a real device; see [[Side-Channel-Attacks]]. Defences require implementation techniques such as constant-time code, masking and erasure, plus physical protections.

## The quantum adversary model

Quantum adversaries are modelled as having access to quantum computation while interacting with classical protocols. Two algorithms dominate the discussion.

Shor's algorithm solves factoring and discrete logarithms in polynomial time on a sufficiently large quantum computer, breaking RSA, finite-field Diffie-Hellman and elliptic-curve systems; see [[Shor-Algorithm]].

Grover's algorithm gives a quadratic speed-up for unstructured search, reducing the effective strength of an $n$-bit symmetric key to about $n/2$ bits; see [[Grover-Algorithm]].

Post-quantum security definitions ask whether a scheme resists such adversaries. The final standards FIPS 203, 204 and 205 provide schemes designed for this model; see [[ML-KEM]], [[ML-DSA]], [[SLH-DSA]], and [[Cryptographic-Standards-and-Recommendations]].

> [!warning]+ Recorded traffic changes the model
>
> An attacker can be passive today and computationally powerful later. Security definitions that assume the attacker and the communication happen at the same time do not capture this. Long-term confidentiality requires algorithms that remain hard in the future; see [[Perfect-Forward-Secrecy]].

## Why definitions differ between primitives

The adversary models used for encryption, signatures and hashes reflect different goals, and this is sometimes a source of confusion.

For encryption the attacker wins by learning something about plaintext. The games therefore give access to encryption or decryption oracles and ask whether the attacker can distinguish messages; see [[Chosen-Plaintext-Attacks]] and [[Chosen-Ciphertext-Attacks]].

For signatures and MACs the attacker wins by forging. The game gives access to signing or tagging oracles and asks whether the attacker can produce a valid value for a new message; see [[Digital-Signatures]] and [[Message-Authentication-Codes]].

For hash functions the attacker wins by finding collisions or preimages. There is no key and no oracle; the attacker simply computes; see [[Hash-Properties]] and [[Birthday-Bound]].

For key exchange the attacker wins by distinguishing the agreed key from random or by impersonating a participant; see [[Key-Agreement]] and [[Authenticated-Key-Exchange]].

These games cannot be ranked against one another because the winning conditions differ. A scheme can have a strong signature proof and a weak encryption proof, or the reverse. Reading a protocol specification therefore means reading each primitive's claim separately and then checking the composition; see [[Cryptographic-Schemes]] and [[Protocol-Design-Principles]].

> [!note]+ Adaptive security across the system
>
> A protocol that is secure when each component is considered alone can fail when an attacker adapts queries across components. Domain separation and transcript binding are the standard defences; see [[HKDF]] and [[Finished-Messages]].

## Summary

An adversary model formally specifies an attacker's information, oracle access, adaptivity, resources and success condition. The classical models range from ciphertext-only to adaptive chosen-ciphertext, with modern models adding related-key, side-channel, fault, insider and quantum capabilities. Security is always relative to a model, so the model must be chosen from the real threat environment rather than for mathematical convenience.

The following notes apply these models to the four classical attack settings, beginning with [[Ciphertext-Only-Attacks]] and ending with [[Chosen-Ciphertext-Attacks]].

## References

- [Introduction to Modern Cryptography](https://web.cs.ucdavis.edu/~rogaway/classes/227/spring05/book/main.pdf) — Bellare and Rogaway, lecture-note draft, 2005. Accessed 2026-11-24.
- [How to Play any Mental Game](https://doi.org/10.1145/22145.22198) — S. Goldwasser, S. Micali and C. Rackoff, STOC 1987. Accessed 2026-11-24.
- [New Directions in Cryptography](https://doi.org/10.1109/TIT.1976.1055638) — W. Diffie and M. Hellman, IEEE Transactions on Information Theory 22(6), 1976. Accessed 2026-11-24.
- [RFC 4949: Internet Security Glossary, Version 2](https://www.rfc-editor.org/rfc/rfc4949) — Internet Engineering Task Force, 2007. Accessed 2026-11-24.
- [Handbook of Applied Cryptography, Chapter 1](https://cacr.uwaterloo.ca/hac/about/chap1.pdf) — Menezes, van Oorschot and Vanstone, CRC Press, 1996. Accessed 2026-11-24.
