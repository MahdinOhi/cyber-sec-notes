---
title: Cryptographic Algorithms
aliases:
  - Cryptographic Algorithm
  - Cipher Definition
tags:
  - cryptography
  - fundamentals
  - definitions
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Cryptographic Algorithms

> [!info]+ Key idea
>
> A cryptographic algorithm is a precisely specified family of transformations indexed by keys, together with the input and output spaces and the rules for using them. Treating an algorithm as a formal object rather than a vague recipe is what allows security proofs, interoperability, and meaningful comparison between schemes.

## Why a formal definition helps

In casual speech, "algorithm" means a set of steps. In cryptography that is not enough. Two implementations of the same algorithm must produce compatible results, and a security proof must refer to an exact object. Therefore a cryptographic algorithm is defined with mathematical precision: the sets it operates on, the key space, the encryption and decryption procedures, and the conditions they satisfy.

This note builds that definition and then separates the related terms algorithm, primitive, scheme, and protocol. The next notes in the sequence, [[Cryptographic-Primitives]] and [[Cryptographic-Schemes]], handle the latter two in depth.

A helpful analogy is a programming interface. A cipher's specification is like an interface with typed inputs and outputs and a contract that implementations must obey. Test vectors check that an implementation obeys the contract; security proofs reason about the contract itself. The testing and validation labs in Module 7 work through known-answer vectors in detail.

## The formal object

A symmetric encryption algorithm, often called a cipher, is a tuple $(\mathcal{M}, \mathcal{C}, \mathcal{K}, E, D)$ with the following components.

$\mathcal{M}$ is the plaintext space, a finite set of valid messages.

$\mathcal{C}$ is the ciphertext space, a finite set of possible ciphertexts.

$\mathcal{K}$ is the key space, a finite set of valid keys.

$E$ is the encryption algorithm. For each $k \in \mathcal{K}$, it defines a mapping from $\mathcal{M}$ to $\mathcal{C}$. If encryption is randomised, $E$ also takes a random input $r$.

$D$ is the decryption algorithm. For each $k \in \mathcal{K}$, it maps $\mathcal{C}$ back to $\mathcal{M}$.

The correctness condition is

$$\forall k \in \mathcal{K},\ \forall m \in \mathcal{M}:\quad D(k, E(k, m)) = m$$

Here the symbols mean: for every key $k$ in the key space and every message $m$ in the message space, decrypting the encryption of $m$ returns $m$. If encryption uses randomness, the condition is required for every possible value of the random input.

For a public-key encryption algorithm the tuple becomes $(\mathcal{M}, \mathcal{C}, \mathcal{K}_{\text{pub}}, \mathcal{K}_{\text{priv}}, E, D)$ with a key-generation algorithm $\mathsf{Gen}$ that outputs a pair $(pk, sk)$:

$$(pk, sk) \leftarrow \mathsf{Gen}(\lambda)$$

$$c \leftarrow E(pk, m)$$

$$m \leftarrow D(sk, c)$$

Here $\lambda$ is the security parameter, $pk$ is the public key, $sk$ is the private key, and the arrow indicates an algorithm that may be randomised. See [[Public-Key-Encryption]] and [[Introduction-to-RSA]].

> [!note]+ The security parameter
>
> The security parameter $\lambda$ is an integer that controls all sizes in the scheme. Increasing $\lambda$ increases key length and reduces the attacker's advantage. Modern definitions say a scheme is secure when every efficient attacker's advantage is negligible in $\lambda$; see [[Computational-Security]].

## Deterministic and randomised algorithms

If $E$ always produces the same ciphertext for the same key and message, it is deterministic. If it uses a random value, it is randomised or probabilistic.

Deterministic encryption has legitimate uses, for example encrypting a database index where equality must be searchable, but it leaks whether two plaintexts are equal. See [[Plaintext-and-Ciphertext]] and [[ECB]].

Randomised encryption avoids this leakage. Two common randomisation mechanisms are a random initialisation vector or nonce, and probabilistic padding. In counter-based and GCM modes the nonce must be unique but need not be unpredictable; see [[Nonces]] and [[GCM]]. In schemes such as RSA-OAEP the randomness must be unpredictable and is drawn from a secure generator; see [[RSA-OAEP]].

The distinction is formalised by writing the random input explicitly:

$$c = E(k, m; r), \quad r \xleftarrow{\$} \mathcal{R}$$

Here $r$ is drawn uniformly at random from the randomness space $\mathcal{R}$, and the semicolon separates the random input from the ordinary inputs. The symbol $\xleftarrow{\$}$ denotes uniform random sampling.

## Algorithms with auxiliary inputs

Real cryptographic algorithms often take more inputs than just a key and a message.

A nonce is a value that must not repeat under the same key. It is combined with the key to derive a unique keystream or initialisation vector; see [[Nonces]].

Associated data is extra information authenticated but not encrypted, such as a packet header; see [[AEAD]].

A context or label separates different uses of the same key, preventing cross-protocol attacks; see [[Key-Derivation-Functions]] and [[HKDF]].

A password and salt are inputs to password-hashing algorithms, where the salt is a public random value that prevents precomputation; see [[Salt]] and [[Argon2]].

A public parameter set such as a prime and generator is shared by all users of a Diffie-Hellman scheme; see [[Diffie-Hellman-Key-Exchange]].

All of these inputs are part of the algorithm's specification. An implementation that omits or mishandles one is not implementing the standard algorithm, even if the core mathematics is correct.

## Algorithm versus primitive versus scheme

These three words are often used loosely, but the distinction is useful.

A primitive is a low-level building block with a single well-defined function and security property. Examples are a block cipher, a hash function, a random permutation, or a hard problem such as factoring. See [[Cryptographic-Primitives]].

An algorithm is the concrete procedure that implements a primitive or a scheme. AES is an algorithm that implements a block cipher; SHA-256 is an algorithm that implements a hash function.

A scheme is a complete construction built from primitives to achieve a security goal, usually with a proof. RSA-OAEP is an encryption scheme built from the RSA primitive and a hash function; AES-GCM is an authenticated encryption scheme built from the AES block cipher and a universal hash. See [[Cryptographic-Schemes]].

A protocol is an interaction among parties using one or more schemes. TLS 1.3 is a protocol; see [[TLS-1.3]] and [[Introduction-to-Cryptographic-Protocols]].

The hierarchy can be pictured as layers.

```mermaid
flowchart TD
    L1["Hard problems and assumptions"] --> L2["Primitives, for example block ciphers and hash functions"]
    L2 --> L3["Algorithms, for example AES and SHA-256"]
    L3 --> L4["Schemes, for example AES-GCM and RSA-OAEP"]
    L4 --> L5["Protocols, for example TLS 1.3"]
    L5 --> L6["Applications, for example secure web browsing"]
```

Each layer relies on the ones below it. A failure at a lower layer undermines everything above it, but a failure at a higher layer can also defeat perfectly sound lower layers. This is why protocol analysis is a separate discipline; see [[Protocol-Design-Principles]].

## What it means for an algorithm to be secure

Security is not a property of the algorithm alone; it is a property of the algorithm together with a goal and an adversary model. The same algorithm can be secure against one attacker and insecure against another.

For a symmetric encryption scheme, the standard goal is indistinguishability under chosen-plaintext attack. The attacker queries an encryption oracle and tries to tell which of two messages was encrypted. The formal advantage is

$$\text{Adv}_{\mathcal{A}} = \left| \Pr[b' = b] - \tfrac{1}{2} \right|$$

Here $\mathcal{A}$ is the attacker, $b$ is the challenger's secret bit, and $b'$ is the attacker's guess. The scheme is secure if this advantage is negligible for every efficient $\mathcal{A}$; see [[Chosen-Plaintext-Attacks]].

For a signature scheme the goal is unforgeability under chosen-message attack. For a hash function it is collision resistance or preimage resistance. Each goal has its own game. Stating the game explicitly is what prevents the common error of proving a weaker property than the application needs; see [[Hash-Properties]] and [[Digital-Signature-Fundamentals]].

Attacks are also classified by the information available to the attacker. The four classical models are ciphertext-only, known-plaintext, chosen-plaintext and chosen-ciphertext; see [[Ciphertext-Only-Attacks]], [[Known-Plaintext-Attacks]], [[Chosen-Plaintext-Attacks]], and [[Chosen-Ciphertext-Attacks]]. A scheme's security claim must name the model.

> [!important]+ Security claims are conditional
>
> A correct statement has the form: scheme $S$ achieves property $P$ against attackers in model $M$, assuming primitive $X$ is secure. Dropping any qualifier produces a claim that cannot be checked.

## Standardisation and test vectors

An algorithm becomes interoperable only when its specification fixes every detail: byte ordering, padding, round constants, parameter encodings, and error behaviour. Standards such as FIPS 197 for AES and RFC 8017 for RSA specify these details; see [[Cryptographic-Standards-and-Recommendations]].

Test vectors are published input-output pairs that let an implementer check correctness. For AES, the FIPS 197 appendix gives known-answer vectors for 128, 192 and 256-bit keys. For hash functions, NIST and the IETF publish vectors for empty and short inputs. A library that matches all official vectors is likely to implement the algorithm correctly, although matching vectors does not prove the absence of side channels.

The following educational Python code uses a published AES known-answer test vector from FIPS 197. It is a verification example, not an encryption recommendation.

```python
# Check a published AES-128 known-answer vector from FIPS 197 Appendix B.
# Objective: verify a library implementation against an official vector.
# Dependencies: Python 3.11+, pycryptodome (pip install pycryptodome)

from Crypto.Cipher import AES

KEY = bytes.fromhex("000102030405060708090a0b0c0d0e0f")
PLAINTEXT = bytes.fromhex("00112233445566778899aabbccddeeff")
EXPECTED = bytes.fromhex("69c4e0d86a7b0430d8cdb78070b4c55a")

cipher = AES.new(KEY, AES.MODE_ECB)  # ECB only for a single-block vector test
actual = cipher.encrypt(PLAINTEXT)
print("vector matches:", actual == EXPECTED)
print("computed:", actual.hex())
```

Installation is `pip install pycryptodome` inside a lab virtual environment. The vector uses ECB mode only because a single block is being tested; this is not a recommendation to use ECB for data. The expected ciphertext is the published FIPS 197 value. The script prints a boolean and the computed hex string. This is a described expectation; the code was not executed here. Common errors include wrong byte order, treating the hex string as ASCII, and using a different AES key size. Production limitation: passing one vector does not validate authentication, nonce handling, or side-channel resistance.

## Algorithm agility and deprecation

Because attacks improve, systems need algorithm agility: the ability to replace an algorithm without redesigning the whole system. TLS 1.3 supports a small set of cipher suites and negotiates them explicitly; see [[TLS-1.3]].

Deprecation is the process of removing algorithms that are no longer safe. DES was replaced by AES; MD5 and SHA-1 are deprecated for signatures; 1024-bit RSA is deprecated. The history is in [[History-and-Evolution-of-Cryptography]] and current status in [[Cryptographic-Standards-and-Recommendations]].

An important rule for learners: a note or tutorial that recommends an algorithm without a date is incomplete. Standards status changes, and this series records 2026-11-24 as the check date.

## Implementation considerations

An algorithm specification describes mathematical behaviour, not physical behaviour. Implementations can leak information through timing, cache access, power draw, electromagnetic radiation, and error messages. See [[Side-Channel-Attacks]], [[Timing-Attacks]], and [[Cache-Attacks]].

Constant-time implementation means that execution time and memory access patterns do not depend on secret data. This matters for operations such as comparisons, table lookups, and modular exponentiation. Algorithms differ in how hard they are to implement in constant time; this was one criterion in the AES and post-quantum selections.

Other implementation requirements include zeroising sensitive memory, avoiding compiler optimisations that remove zeroisation, validating inputs before use, and failing closed. These topics belong to implementation notes in Module 7.

> [!warning]+ Do not design your own algorithm
>
> Creating a new cipher is a research activity that requires years of public analysis. For any practical system, select a standardised algorithm and focus engineering effort on correct integration, randomness, key management, and testing. See [[Security-Through-Obscurity]].

## Parameterised algorithm families

Most standard algorithms are families rather than single fixed procedures. AES supports three key sizes and uses a different number of rounds for each: ten rounds for 128-bit keys, twelve for 192-bit keys and fourteen for 256-bit keys. The block size stays at 128 bits. The relationship is specified by the standard and is part of the algorithm's identity; see [[AES-Key-Sizes-and-Rounds]].

SHA-2 is also a family. SHA-224, SHA-256, SHA-384 and SHA-512 differ in output length, internal word size and the constants they use. SHA-384 is not simply SHA-512 with the output truncated; it uses different initial values, which gives domain separation between the two. This matters because a system that accepts both should not treat a SHA-384 digest as a truncated SHA-512 digest. See [[SHA-2-Variants]].

The post-quantum standards also define parameter sets. ML-KEM offers sets commonly called ML-KEM-512, ML-KEM-768 and ML-KEM-1024, trading key size and ciphertext size against security level. ML-DSA and SLH-DSA likewise define multiple sets, with SLH-DSA offering both fast and small variants and SHA-2 and SHAKE-based parameter options. See [[ML-KEM]], [[ML-DSA]], and [[SLH-DSA]].

Choosing a parameter set is a security decision, not a convenience. A smaller set may meet a performance target while giving a security level below the system's requirement. A larger set may increase message size enough to cause fragmentation or interoperability problems. Standards publish the intended security categories so that designers can compare them; see [[Cryptographic-Security-Levels]]. The selected set must be recorded in configuration and documented in design notes.

An algorithm's name alone is therefore insufficient. A complete specification states the algorithm, the variant, the parameter set, the mode, and the key length. Saying "we use AES" leaves unanswered whether the mode is GCM or ECB, which is the difference between a secure system and a broken one. Saying "we use SHA" leaves unanswered whether the digest is SHA-1 or SHA-256.

> [!important]+ Write the full algorithm identifier
>
> In design documents and configuration, record the exact identifier: AES-256-GCM, SHA-256, X25519, ML-KEM-768. Ambiguous names cause ambiguous implementations, and ambiguity in cryptography usually favours the attacker.

## Algorithmic structure and attack surface

Algorithms can be classified by their internal structure, and the structure determines which attacks are plausible.

Substitution-permutation networks apply rounds of nonlinear substitution and linear diffusion to the whole state. AES uses this structure; see [[Substitution-Permutation-Networks]] and [[AES-Internal-Architecture]].

Feistel networks split the block into halves and apply a round function to one half before swapping. DES uses this structure, which has the advantage that the round function need not be invertible; see [[Feistel-Networks]].

Sponge constructions absorb input into a state and squeeze output from it, used in SHA-3; see [[Sponge-Construction]].

Merkle-Damgard constructions process blocks through a compression function with a chaining value, used in SHA-2; see [[Merkle-Damgard-Construction]].

Arithmetic constructions over large numbers or finite fields underpin RSA and elliptic-curve systems; see [[RSA-Modular-Exponentiation]] and [[Scalar-Multiplication]].

Each structure has a characteristic attack surface. SPN and Feistel ciphers are analysed with differential and linear cryptanalysis; see [[Differential-Cryptanalysis]] and [[Linear-Cryptanalysis]]. Merkle-Damgard hashes are vulnerable to length extension if used naively as MACs; see [[Hash-Length-Extension-Attacks]]. Arithmetic schemes are sensitive to parameter choices such as small exponents or weak primes; see [[Small-Exponent-Attacks]] and [[Weak-DH-Parameter-Attacks]].

Understanding structure is not academic. When a new attack is published, the first question is whether it applies to the structure your system uses. A result against a Feistel cipher with eight rounds says nothing directly about a ten-round SPN, and a result against one parameter set of a lattice scheme may not transfer to another. Structural literacy lets a practitioner judge relevance quickly.

## Summary

A cryptographic algorithm is a formal tuple of spaces and procedures with a correctness condition. It may be deterministic or randomised, and it may take auxiliary inputs such as nonces and associated data. Security is a property of the algorithm together with a goal and an adversary model. Algorithms sit between primitives and schemes in a layered hierarchy, are pinned down by standards and test vectors, and must be implemented with side-channel awareness.

The next notes examine [[Cryptographic-Primitives]] and [[Cryptographic-Schemes]] in detail, then turn to the security goals that these objects are designed to achieve.

## References

- [FIPS 197: Advanced Encryption Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.197.pdf) — National Institute of Standards and Technology, 2001. Accessed 2026-11-24.
- [RFC 8017: PKCS #1: RSA Cryptography Specifications Version 2.2](https://www.rfc-editor.org/rfc/rfc8017) — Internet Engineering Task Force, 2016. Accessed 2026-11-24.
- [RFC 4949: Internet Security Glossary, Version 2](https://www.rfc-editor.org/rfc/rfc4949) — Internet Engineering Task Force, 2007. Accessed 2026-11-24.
- [Handbook of Applied Cryptography, Chapter 1](https://cacr.uwaterloo.ca/hac/about/chap1.pdf) — Menezes, van Oorschot and Vanstone, CRC Press, 1996. Accessed 2026-11-24.
- [Introduction to Modern Cryptography](https://web.cs.ucdavis.edu/~rogaway/classes/227/spring05/book/main.pdf) — Bellare and Rogaway, lecture-note draft, 2005. Accessed 2026-11-24.
- [NIST Cryptographic Standards and Guidelines](https://csrc.nist.gov/projects/cryptographic-standards-and-guidelines) — National Institute of Standards and Technology, current. Accessed 2026-11-24.
