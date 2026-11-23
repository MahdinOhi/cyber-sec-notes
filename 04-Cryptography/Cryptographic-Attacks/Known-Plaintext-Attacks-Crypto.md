---
title: Known-Plaintext Attacks
aliases:
  - Known Plaintext Cryptanalysis
  - Known-Plaintext Attack Model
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

# Known-Plaintext Attacks

> [!info]+ Key idea
>
> In a known-plaintext attack the attacker already knows some plaintext-ciphertext pairs and uses them to recover the key or decrypt other messages. It is a realistic and powerful model because real protocols often transmit predictable headers, fixed fields, or known file formats.

---

## Definition and Scope

A known-plaintext attack (KPA) assumes the attacker has a set of plaintexts and their matching ciphertexts, but cannot choose them. The goal is usually key recovery, which then compromises all other messages under that key, or decryption of a target ciphertext.

This is an attack model rather than a single technique. Many concrete attacks operate in the known-plaintext setting, including classical statistical attacks, linear cryptanalysis, and some algebraic attacks. The model sits between the weaker ciphertext-only model and the stronger chosen-plaintext model. It is realistic because attackers frequently know parts of plaintext: protocol headers, file magic bytes, standardized greetings, metadata, or guessed content.

> [!warning]+ Classification
>
> The known-plaintext model is not itself a flaw. A modern cipher is expected to resist it. When an attack works with known plaintext, the cause is a weakness in the algorithm or the mode of operation, not in how the attacker obtained the pairs.

---

## Historical Background

Known plaintext has been exploited since the early days of cryptanalysis. A classic example is the "crib" used at Bletchley Park against Enigma: analysts guessed a piece of plaintext, such as a standard weather report phrase or a fixed salutation, and used it to constrain the rotor settings. Because German messages followed rigid formats, known or guessable plaintext was abundant.

During the Cold War, the VENONA project recovered plaintext fragments from Soviet messages that had reused one-time-pad key material, turning a small amount of known plaintext into large-scale decryption. In modern cryptanalysis, linear cryptanalysis as published by Matsui against DES required known plaintext-ciphertext pairs, and the strength of the attack is measured partly by how many pairs are needed. These historical cases show that predictable plaintext is a persistent, practical weakness.

---

## Target Algorithms and Protocols

Known-plaintext techniques can target:

- Classical ciphers where a crib reveals the substitution mapping. See [[Frequency-Analysis]].
- Block ciphers analyzed with linear or differential methods. See [[Linear-Cryptanalysis]] and [[Differential-Cryptanalysis]].
- Stream ciphers and one-time pads where key reuse turns known plaintext into key material. See [[Key-Reuse]] and [[One-Time-Pad]].
- Modes that reuse an initialization vector or counter, where known plaintext exposes relationships between messages. See [[IV-Reuse]].
- Protocols with fixed headers that leak structure even when the body is secret.

Modern authenticated ciphers are designed to remain secure in this model.

---

## Required Conditions and Attacker Capabilities

- Model: passive. The attacker observes or otherwise obtains plaintext-ciphertext pairs but does not choose them.
- Quantity: enough pairs for the technique. Linear cryptanalysis of DES, for example, needs about $2^{43}$ known plaintexts, a large but historically discussed figure.
- Accuracy: the pairs must be correct and aligned; a wrong pair poisons statistical attacks.
- Knowledge of the algorithm, per [[Kerckhoffs-Principle]].
- A target ciphertext to decrypt, or the goal of full key recovery.

The attacker cannot feed chosen values into the encryption engine, which distinguishes this from [[Chosen-Plaintext-Attacks-Crypto]].

---

## Mathematical and Technical Foundation

The core idea is that encrypting a known plaintext under an unknown key produces a deterministic relationship the attacker can exploit. For a block cipher $E$ with key $K$:

\[ C = E_K(P) \]

Given a pair $(P, C)$, the attacker knows both $P$ and $C$ and wants $K$. For an ideal cipher, every key consistent with a single pair is equally likely, so one pair reveals nothing about which key is correct without further structure. Real ciphers have structure that statistical attacks exploit.

In linear cryptanalysis, an attacker finds a linear approximation relating bits of $P$, $C$, and $K$ that holds with probability $p \neq 1/2$. Given many known pairs, each pair votes for a key bit; the majority vote reveals the key bit with high probability. The required number of pairs scales roughly as $\varepsilon^{-2}$ where $\varepsilon = |p - 1/2|$ is the bias. This is developed in [[Linear-Cryptanalysis]].

For a reused one-time pad or stream cipher keystream, the relationship is direct. If two ciphertexts use the same keystream $S$:

\[ C_1 = P_1 \oplus S, \quad C_2 = P_2 \oplus S \]

then XORing them cancels $S$:

\[ C_1 \oplus C_2 = P_1 \oplus P_2 \]

If $P_1$ is known, $S = C_1 \oplus P_1$ is recovered, and every other message under that keystream decrypts. This is the deep reason [[Key-Reuse]] and [[Nonce-Reuse-Attacks]] are catastrophic.

---

## Attack Mechanism

- Collect known plaintext-ciphertext pairs from the target.
- Identify a structural relationship in the cipher that can be tested with those pairs, such as a linear approximation or a keystream cancellation.
- For each candidate key or key bit, evaluate how well the collected pairs satisfy the relationship.
- Select the candidate with the strongest statistical support.
- Verify the recovered key against additional pairs, then decrypt the target.

In the stream-cipher case the mechanism is a direct computation rather than statistics: XOR a known plaintext with its ciphertext to get the keystream, then use that keystream on other ciphertexts.

---

## Step-by-Step Conceptual Demonstration

Objective: show how one known plaintext-ciphertext pair under a reused keystream exposes all other messages. Local and offline only.

Dependencies: Python 3.11 standard library.

The example fixes a toy keystream used to encrypt two invented messages. Knowing the first plaintext exposes the keystream and decrypts the second. The XOR values are tiny fixed integers for clarity, not real encryption.

```python
def xor_bytes(a, b):
    return bytes(x ^ y for x, y in zip(a, b))

keystream = bytes([0x2A, 0x7F, 0x13, 0x55, 0x91, 0x04, 0x38, 0xC2])
known_plaintext = b"HELLO!!!"
other_plaintext = b"SECRET!!"

known_ciphertext = xor_bytes(known_plaintext, keystream)
other_ciphertext = xor_bytes(other_plaintext, keystream)

# Attacker knows known_plaintext and both ciphertexts, not the keystream.
recovered_keystream = xor_bytes(known_ciphertext, known_plaintext)
recovered_other = xor_bytes(other_ciphertext, recovered_keystream)

print("recovered keystream:", recovered_keystream.hex())
print("recovered message:", recovered_other.decode())
```

`xor_bytes` performs bitwise XOR, `known_ciphertext` and `other_ciphertext` represent the intercepted data, and the attacker recovers the keystream from the known pair. Expected output: the original keystream in hex and the message "SECRET!!". This is illustrative and not recorded from a verified run.

Common errors include assuming one pair reveals a block-cipher key — it does not; block ciphers need structural attacks and many pairs. The toy XOR has no authentication, so a real system would also use a MAC. Production limits: never reuse a keystream, and use AEAD such as AES-GCM or ChaCha20-Poly1305 with unique nonces.

---

## Security Impact

When a known-plaintext attack succeeds, the attacker recovers the key and decrypts all traffic under it, or in the keystream case decrypts every message sharing the reused stream. The impact is total loss of confidentiality for the affected key, and often integrity as well if the attacker can forge messages using the recovered key.

The existence of fixed, predictable plaintext in a protocol enlarges the attacker's capability at no cost, which is why good protocol design minimizes known structure and always uses authenticated encryption with unique nonces.

---

## Detection

Known-plaintext attacks are typically offline and leave no runtime trace. Detection is therefore proactive: assess whether your protocol sends large amounts of predictable plaintext, whether nonces or keystreams can repeat, and whether the algorithm has known weaknesses in this model. Monitoring for repeated ciphertext prefixes or identical IVs in logs can reveal the conditions that make KPA devastating, as in [[IV-Reuse]].

---

## Prevention and Mitigation

- Use ciphers and modes proven secure against known-plaintext attack, which all current standard AEAD schemes are. See [[AEAD]].
- Never reuse a nonce, IV, or keystream with the same key. See [[Nonce-Reuse-Attacks]] and [[IV-Reuse]].
- Minimize predictable plaintext where practical, though this is a secondary defence because modern ciphers do not rely on hiding plaintext structure.
- Use authenticated encryption so tampering is detected. See [[GCM]].
- Retire algorithms with published known-plaintext breaks, such as DES for sensitive data.

---

## Current Relevance

The known-plaintext model is a standard requirement that every modern cipher meets. Against AES, ChaCha20, and standard modes, known plaintext does not help an attacker — the ciphers are designed to be secure even when the attacker knows arbitrary plaintext-ciphertext pairs, and the stronger chosen-plaintext model is also assumed in their analysis.

The model becomes dangerous only through misuse: reusing a keystream or nonce, using a broken legacy cipher, or leaking keys. Those are configuration and implementation failures, not weaknesses in modern algorithms.

> [!important]+ Practicality statement
>
> Not a practical attack on correctly configured modern ciphers. Practical when combined with nonce or key reuse, legacy algorithms, or predictable keystreams. The defence is standard AEAD with unique nonces and no key reuse.

---

## Related Concepts

One of the adversary models from [[Adversary-Models]] and [[Threat-Models]] in Module 1. Stronger than ciphertext-only, weaker than [[Chosen-Plaintext-Attacks-Crypto]] and [[Chosen-Ciphertext-Attacks-Crypto]]. Used as the setting for [[Linear-Cryptanalysis]]. Exploited catastrophically under [[Key-Reuse]] and [[Nonce-Reuse-Attacks]].

---

## References

- Menezes, A. J., Oorschot, P. C. van, and Vanstone, S. A. *Handbook of Applied Cryptography*, Chapter 1. CRC Press, 1996. http://cacr.uwaterloo.ca/hac/ — Accessed 2026-11-24.
- Katz, J. and Lindell, Y. *Introduction to Modern Cryptography*, 3rd edition, Chapter 3. CRC Press, 2020. Accessed 2026-11-24.
- Matsui, M. "Linear Cryptanalysis Method for DES Cipher." *EUROCRYPT '93*, LNCS 765, Springer, 1994. Accessed 2026-11-24.
- Coppersmith, D. et al. "The Data Encryption Standard (DES) and its strength against attacks." *IBM Journal of Research and Development*, 38(3), 1994. Accessed 2026-11-24.
- Kahn, D. *The Codebreakers: The Story of Secret Writing*. Macmillan, 1967. Accessed 2026-11-24.
- National Institute of Standards and Technology. *NIST SP 800-38D: Recommendation for Block Cipher Modes of Operation: Galois/Counter Mode (GCM) and GMAC*. 2007. https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-38d.pdf — Accessed 2026-11-24.
