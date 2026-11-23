---
title: Chosen-Plaintext Attacks
aliases:
  - Chosen Plaintext Cryptanalysis
  - CPA Model
tags:
  - cryptography
  - cryptanalysis
  - adversary-models
  - attack-models
type: attack-technique
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Chosen-Plaintext Attacks

> [!info]+ Key idea
>
> In a chosen-plaintext attack the attacker can submit plaintexts of their choice and observe the resulting ciphertexts. This active capability lets the attacker construct exactly the inputs that expose a cipher's structure, and it is the standard model in which modern encryption is required to be secure.

---

## Definition and Scope

A chosen-plaintext attack (CPA) gives the attacker access to an encryption oracle: they choose a plaintext, the system encrypts it under the target key, and the attacker sees the ciphertext. The goal is to recover the key or to distinguish the cipher from an ideal random permutation, which in turn breaks confidentiality.

There are two forms. In a non-adaptive CPA the attacker prepares all queries before seeing any answers. In an adaptive CPA each query depends on previous answers. The adaptive form is strictly stronger and is the basis of the standard security notion called indistinguishability under chosen plaintext attack (IND-CPA), which every modern encryption scheme is expected to satisfy.

The model is not itself a vulnerability. It is a conservative assumption about attacker power. A scheme that fails under CPA is considered broken even if real attackers might only have known plaintext, because chosen inputs are often available in practice.

> [!warning]+ Classification
>
> CPA is an adversary model, not an implementation bug. When a scheme fails here the cause is a mathematical weakness in the algorithm or mode, such as deterministic encryption or weak pseudorandomness.

---

## Historical Background

The chosen-plaintext model became formalized as cryptography shifted from ad hoc design to rigorous security definitions in the 1980s and 1990s. The concept of semantic security and the equivalence with indistinguishability, developed by Goldwasser and Micali and refined by others, established that encryption should hide information even when the attacker can encrypt chosen messages.

Before this formalization, the practical relevance of chosen plaintext was demonstrated by real systems. During World War II, some cryptanalytic successes relied on inducing enemies to transmit known or chosen content, a practice known as gardening or baiting in intelligence history. In the modern era, the model is central to evaluating block cipher modes: ECB and bare CBC fail CPA because they are deterministic, while randomized or nonce-based modes such as CBC with a random IV and counter mode pass. See [[ECB]] and [[CTR]].

The model also underpins differential cryptanalysis: the attacker chooses pairs of plaintexts with a specific difference, which is precisely a chosen-plaintext capability. See [[Differential-Cryptanalysis]].

---

## Target Algorithms and Protocols

Chosen-plaintext capability exposes:

- Deterministic encryption such as ECB mode, where equal plaintexts always produce equal ciphertexts, leaking equality and structure. See [[ECB]].
- Block ciphers analyzed with differential or integral techniques that require chosen input differences. See [[Differential-Cryptanalysis]] and [[Integral-Cryptanalysis]].
- Stream ciphers or modes where an attacker can learn keystream by encrypting a chosen plaintext, then reuse it. See [[Key-Reuse]].
- Any scheme that is not IND-CPA secure, including textbook RSA encryption, which is deterministic. See [[RSA-Padding]] and [[RSA-OAEP]].

Protocols that expose an encryption oracle to untrusted input are effectively giving attackers this capability.

---

## Required Conditions and Attacker Capabilities

- Access to an encryption oracle that encrypts under the target key, either directly or through a protocol action that reveals the ciphertext.
- Ability to submit many chosen plaintexts, often millions for statistical attacks.
- For adaptive attacks, the ability to observe each result before choosing the next query.
- Knowledge of the algorithm, per [[Kerckhoffs-Principle]].

The model assumes the attacker cannot directly read the key, only the oracle's outputs.

---

## Mathematical and Technical Foundation

The formal goal is indistinguishability. Consider a challenger with a secret key. The attacker submits two equal-length plaintexts $m_0$ and $m_1$. The challenger flips a hidden bit $b$, encrypts $m_b$, and returns $C = E_K(m_b)$. The attacker may make many such queries and wins by guessing $b$ with probability significantly better than $1/2$. A scheme is IND-CPA secure if no efficient attacker can do so.

For deterministic encryption the attack is trivial. Encrypt $m_0$ and $m_1$ once through separate queries, or simply notice that encrypting the same plaintext twice gives the same ciphertext. If the challenge ciphertext equals the encryption of a known message, the attacker identifies $b$ with certainty. Randomized encryption avoids this by including fresh randomness or a unique nonce so that repeated plaintexts produce different ciphertexts:

\[ C = E_K(m;\, r) \]

where $r$ is fresh randomness per encryption. In counter mode the nonce plays this role implicitly. See [[CTR]] and [[GCM]].

Differential cryptanalysis in the CPA model relies on chosen differences. The attacker submits pairs $(P, P')$ with $P \oplus P' = \Delta$ and studies the resulting difference $\Delta' = C \oplus C'$. The probability

\[ \Pr[\Delta' \mid \Delta] \]

may be biased for the correct key, allowing key recovery. This is fully developed in [[Differential-Cryptanalysis]].

---

## Attack Mechanism

Generic CPA mechanism:

- Query the encryption oracle with carefully chosen plaintexts.
- Record the returned ciphertexts.
- Look for structure: equal ciphertexts for equal plaintexts, statistical biases, or relationships predicted by a cryptanalytic distinguisher.
- Use the structure to guess key bits or to win the indistinguishability game.
- Verify any recovered key on fresh queries.

For deterministic ECB the demonstration is immediate: choose two identical blocks and observe identical ciphertext blocks, revealing that the scheme leaks plaintext equality.

For differential attacks the mechanism is a multi-round statistical distinguisher, built from the S-box difference distribution table, as described in the dedicated note.

---

## Step-by-Step Conceptual Demonstration

Objective: show offline how deterministic encryption fails CPA by leaking equality, using a local toy block operation.

Dependencies: Python 3.11 standard library.

The example models ECB-like deterministic encryption of two blocks with a fixed toy substitution. Encrypting the same block twice gives the same output. This is local and uses invented values.

```python
def toy_block_encrypt(block, key):
    # Educational toy only: a fixed byte-wise shift, not a real cipher.
    return bytes((b + key) % 256 for b in block)

key = 7
p0 = bytes([10, 20, 30, 40])
p1 = bytes([10, 20, 30, 40])  # attacker chooses the same plaintext again
c0 = toy_block_encrypt(p0, key)
c1 = toy_block_encrypt(p1, key)
print("c0:", c0.hex())
print("c1:", c1.hex())
print("equal ciphertexts:", c0 == c1)
```

`toy_block_encrypt` stands in for a deterministic block cipher, and the two equal plaintexts produce equal ciphertexts. Expected output: equal hexadecimal strings and `equal ciphertexts: True`. This is illustrative and not recorded from a verified run.

Common errors include thinking that a single collision proves a cipher is broken — real block ciphers are permutations, so equal plaintexts always give equal ciphertexts under a fixed key; the failure is using the cipher deterministically without randomness or a nonce. Production limit: never use ECB; use AEAD with unique nonces. A safe environment is an offline venv.

---

## Security Impact

A scheme vulnerable to CPA fails to protect confidentiality when an attacker can influence plaintext, which is common in real protocols that encrypt user-supplied data. Deterministic encryption leaks equality patterns, allowing an attacker to detect repeated messages, infer structure, and in statistical attacks recover the key. The impact ranges from information leakage to full key compromise and forgery.

---

## Detection

CPA capability is a property of the interface, not an event. To detect exposure, audit whether encryption oracles are reachable by untrusted users, whether encryption is deterministic, and whether nonces are unique. Runtime signs of exploitation are rare, but unusually large numbers of encryption requests with patterned plaintexts can indicate an attacker probing an oracle. Rate limiting and input validation help, but the real fix is to use a CPA-secure scheme.

---

## Prevention and Mitigation

- Use randomized or nonce-based IND-CPA-secure encryption: AES-GCM, ChaCha20-Poly1305, or CBC with a fresh random IV plus a MAC. See [[AEAD]] and [[GCM]].
- Never use ECB mode. See [[ECB]].
- Never reuse a nonce with the same key. See [[Nonce-Reuse-Attacks]].
- Use randomized padding schemes for public-key encryption, such as RSA-OAEP, since textbook RSA is deterministic. See [[RSA-OAEP]].
- Limit or eliminate encryption oracles exposed to untrusted input where possible, and rate-limit them.

---

## Current Relevance

The CPA model is the baseline for modern encryption security. All standardized algorithms and modes are required to be IND-CPA secure, and AES-GCM, ChaCha20-Poly1305, and similar AEAD schemes meet it. Therefore CPA is not a practical attack against a correctly configured modern system.

It remains practically relevant against legacy deterministic schemes, ECB mode, textbook RSA, systems that expose deterministic encryption oracles, and as the required setting for differential and integral cryptanalysis of reduced-round ciphers during algorithm design.

> [!important]+ Practicality statement
>
> Not a practical attack on correctly configured AEAD. Practical against deterministic encryption, ECB, textbook RSA, and as the model enabling differential and integral attacks. The defence is randomized or nonce-based authenticated encryption.

---

## Related Concepts

An adversary model from [[Adversary-Models]]. Stronger than [[Known-Plaintext-Attacks-Crypto]], weaker than [[Chosen-Ciphertext-Attacks-Crypto]] in the standard hierarchy. The required setting for [[Differential-Cryptanalysis]] and [[Integral-Cryptanalysis]]. Connected to deterministic-mode failures in [[ECB]] and [[RSA-Padding]].

---

## References

- Goldwasser, S. and Micali, S. "Probabilistic Encryption." *Journal of Computer and System Sciences*, 28(2), 1984. Accessed 2026-11-24.
- Katz, J. and Lindell, Y. *Introduction to Modern Cryptography*, 3rd edition, Chapter 3. CRC Press, 2020. Accessed 2026-11-24.
- Biham, E. and Shamir, A. "Differential Cryptanalysis of DES-like Cryptosystems." *Journal of Cryptology*, 4(1), 1991. Accessed 2026-11-24.
- National Institute of Standards and Technology. *NIST SP 800-38D: Recommendation for Block Cipher Modes of Operation: Galois/Counter Mode (GCM) and GMAC*. 2007. https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-38d.pdf — Accessed 2026-11-24.
- National Institute of Standards and Technology. *FIPS 197: Advanced Encryption Standard*. 2001. https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.197.pdf — Accessed 2026-11-24.
- Menezes, A. J., Oorschot, P. C. van, and Vanstone, S. A. *Handbook of Applied Cryptography*, Chapter 1. CRC Press, 1996. http://cacr.uwaterloo.ca/hac/ — Accessed 2026-11-24.
