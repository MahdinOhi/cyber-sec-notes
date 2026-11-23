---
title: Known-Plaintext Attacks
aliases:
  - KPA
  - Known Plaintext Attack
tags:
  - cryptography
  - fundamentals
  - attacks
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Known-Plaintext Attacks

> [!info]+ Key idea
>
> A known-plaintext attack is a formal adversary model in which the attacker knows some plaintext-ciphertext pairs but cannot choose them. The pairs constrain the key and can reveal it for weak ciphers. Modern encryption is designed so that any feasible number of known pairs gives negligible advantage.

## The model stated precisely

In a known-plaintext attack, abbreviated KPA, the attacker possesses one or more pairs $(m_i, c_i)$ where $c_i = E(k, m_i)$ under the target key, plus additional ciphertexts to attack. The attacker did not choose the messages; they became known through predictable structure, leaked files, protocol headers or prior disclosure.

The attacker's goal may be to recover the key, which breaks all messages under it, or to decrypt other ciphertexts. The model sits between ciphertext-only and chosen-plaintext in terms of capability; see [[Ciphertext-Only-Attacks]] and [[Chosen-Plaintext-Attacks]].

This model is highly realistic. Real messages contain predictable text: file signatures, protocol headers, standard greetings, known field names, language-specific phrases. A database record may begin with a fixed schema. An encrypted file may be a standard format whose first bytes are known. Even when the exact plaintext is unknown, partial knowledge often suffices.

> [!note]+ Known plaintext includes partial knowledge
>
> An attacker who knows only that the first four bytes of a file are a particular header has known plaintext for those bytes. Many attacks work with partial or probabilistic knowledge rather than complete messages.

## Where known plaintext comes from

Known plaintext is easier to obtain than beginners expect.

File formats have magic numbers and headers. A PNG file begins with a fixed byte sequence; a PDF begins with a fixed header. Encrypting such a file gives known plaintext for free.

Protocols have fixed fields. A packet beginning with a version number, a message type and a fixed string gives an attacker several known bytes per message.

Messages contain predictable phrases. Formal letters, emails with standard templates and repeated commands supply known text.

Backups and copies may leak. If a plaintext version of a message exists in an email archive or a temporary file, the attacker can pair it with the captured ciphertext.

The attacker may know the structure without the content. In a database of records with fixed-width columns, the positions of fields are known even if values are not; see [[Ciphertext-Only-Attacks]] for the statistical version of this idea.

These sources explain why ciphers must resist known plaintext as a baseline. A design that is secure only when the attacker knows nothing about the message is not usable in practice; see [[Adversary-Models]].

## Classical examples

The Vigenère cipher can be attacked with known plaintext. If the attacker knows a stretch of plaintext and the corresponding ciphertext, the key letters follow from

$$k_i \equiv (c_i - m_i) \pmod{26}$$

Here $m_i$ is the known plaintext letter value, $c_i$ the ciphertext value, and $k_i$ the keyword letter at position $i$. With enough known text, the entire keyword is recovered; see [[Vigenere-Cipher]].

A monoalphabetic substitution cipher is even more vulnerable. Each known pair reveals one mapping, and a few sentences usually expose enough letters to reconstruct the substitution or to guess the remaining words; see [[Monoalphabetic-Substitution-Cipher]] and [[Frequency-Analysis]].

The Hill cipher is linear, so known plaintext directly solves for the key matrix. If the plaintext-ciphertext pairs are arranged as columns of matrices $M$ and $C$, then

$$C \equiv K M \pmod{26}$$

and, when $M$ is invertible,

$$K \equiv C M^{-1} \pmod{26}$$

Here $K$ is the secret matrix, $M$ the matrix of known plaintext vectors, and $C$ the corresponding ciphertext vectors. This is a complete key recovery with a number of pairs equal to the block dimension; see [[Hill-Cipher]] and [[Multiplicative-Inverses]].

These examples motivated a key principle of modern cipher design: the relationship between plaintext, ciphertext and key must be nonlinear, so that known pairs cannot be solved algebraically; see [[Confusion-and-Diffusion]] and [[Classical-Cryptography]].

## Formal view and modern security

In modern definitions, known-plaintext resistance is implied by stronger notions. If a scheme is IND-CPA secure, it is also secure when the attacker knows some plaintext-ciphertext pairs, because the CPA attacker can simply choose those same messages; see [[Chosen-Plaintext-Attacks]].

The implication runs one way. Resistance to known plaintext does not imply CPA security. A scheme might be safe when the attacker uses pre-existing pairs but fail when allowed to choose clever inputs. This is why standards specify CPA or CCA security rather than KPA security; see [[Computational-Security]].

For a well-designed modern cipher, knowing many plaintext-ciphertext pairs does not reveal the key, because the cipher is designed to resist algebraic and statistical solving. AES has a large security margin against the best known attacks despite decades of analysis; see [[Advanced-Encryption-Standard]] and [[Differential-Cryptanalysis]].

The one-time pad is a special case. Knowing a plaintext-ciphertext pair reveals the corresponding part of the key, but since each key is used once, that knowledge does not help with other messages; see [[One-Time-Pad]] and [[Information-Theoretic-Security]].

## A worked illustration with a toy cipher

The following code shows how known plaintext recovers a repeating-key shift. It is educational only and uses a tiny key space.

```python
# EDUCATIONAL ONLY - recover a repeating shift key from known plaintext.
# Objective: show how known pairs constrain the key.
# Dependencies: Python 3.11 standard library only.

ALPHABET_SIZE = 26  # toy alphabet, not a security parameter


def to_numbers(text: str) -> list[int]:
    return [ord(ch) - ord("A") for ch in text.upper() if ch.isalpha()]


def recover_key(known_plain: str, known_cipher: str, key_length: int) -> list[int]:
    p = to_numbers(known_plain)
    c = to_numbers(known_cipher)
    key = [None] * key_length
    for i, (pm, cm) in enumerate(zip(p, c)):
        pos = i % key_length
        candidate = (cm - pm) % ALPHABET_SIZE
        if key[pos] is None:
            key[pos] = candidate
        elif key[pos] != candidate:
            raise ValueError("inconsistent known plaintext")
    return [k for k in key if k is not None]


if __name__ == "__main__":
    plain = "ATTACKATDAWN"
    shifts = [3, 7]
    cipher = "".join(
        chr((ord(ch) - ord("A") + shifts[i % 2]) % 26 + ord("A"))
        for i, ch in enumerate(plain)
    )
    print("ciphertext:", cipher)
    print("recovered key:", recover_key(plain, cipher, 2))
```

Installation is unnecessary. The function converts letters to numbers, computes the shift at each key position from a known pair, and checks consistency across multiple occurrences. Expected output: the ciphertext is the shifted version of the plaintext and the recovered key equals the two shifts used. This is a described expectation, not recorded output.

Common errors include mismatched lengths and forgetting modular reduction for negative differences. Production limitation: this works only because the cipher is a simple repeating shift; no amount of known plaintext breaks a modern cipher this way.

## Defences and design lessons

Modern designs resist known plaintext through several properties.

Nonlinearity prevents solving the key from known pairs by linear algebra; see [[AES-SubBytes]] and [[Confusion-and-Diffusion]].

Diffusion spreads each plaintext bit across many ciphertext bits, so partial knowledge does not isolate key material; see [[AES-MixColumns]].

Randomization or unique nonces ensures that knowing one pair does not reveal whether another ciphertext encrypts the same message; see [[Plaintext-and-Ciphertext]].

Large key spaces make exhaustive search infeasible even when some key information is known; see [[Keys-and-Keyspaces]].

Key separation limits the damage if a pair from one context is exposed; see [[Key-Derivation-Functions]].

> [!warning]+ Never reuse keys across protocols
>
> Known plaintext from one protocol can be used against another if both use the same key. This is a cross-protocol attack and has broken real systems; see [[Cross-Protocol-Attacks]].

## Relationship to other attack models

Ciphertext-only attacks require the least access and are therefore the most dangerous if they succeed; see [[Ciphertext-Only-Attacks]]. Known-plaintext attacks add information without interaction. Chosen-plaintext attacks add control over inputs; see [[Chosen-Plaintext-Attacks]]. Chosen-ciphertext attacks add control over decryptions; see [[Chosen-Ciphertext-Attacks]].

The models form a strict hierarchy of capability. Security against a stronger attacker implies security against a weaker one, so proving CPA security automatically covers known plaintext. This is why the series emphasises the stronger models while still teaching the weaker ones: they explain how attacks work historically and why design principles exist; see [[Adversary-Models]].

## Known plaintext in modern cryptanalysis

Known-plaintext access remains useful against some modern systems, not because ciphers can be solved linearly, but because it enables other attacks.

In block cipher modes, known plaintext can help an attacker detect nonce reuse. If two ciphertexts are identical and the attacker knows one plaintext, the other is revealed; see [[Nonce-Reuse-Symmetric]] and [[ECB]].

In authenticated encryption with a reused nonce, known plaintext helps recover authentication keys; see [[GCM]].

In protocols that compress before encrypting, known plaintext can help an attacker craft inputs whose compression length reveals secrets; see [[CRIME-and-BREACH]].

In deterministic encryption used for database indexes, known plaintext lets an attacker build a dictionary of values; see [[Plaintext-and-Ciphertext]].

In side-channel attacks, known plaintext is often required so that the attacker can correlate measurements with expected intermediate values; see [[Power-Analysis]] and [[Differential-Fault-Analysis]].

These examples show that resistance to key recovery is not the same as resistance to known plaintext in every sense. A scheme can keep the key secret while leaking equality, length or structure; see [[Confidentiality]].

## Partial and probabilistic knowledge

Real known plaintext is rarely perfect. An attacker may know a format header but not the rest, or may know that a field is one of a small set of values. Cryptanalysis works with such partial knowledge.

If an attacker knows that a plaintext byte takes one of $k$ values, the set of possible keys consistent with the ciphertext is reduced by a factor related to $k$. With several such constraints, only a small number of keys remain; see [[Keys-and-Keyspaces]] and [[Conditional-Probability]].

Probabilistic knowledge can be handled by assigning likelihoods to candidate plaintexts and scoring candidate keys by how well they explain the observed ciphertext. This is the statistical foundation of classical attacks and of modern distinguishers; see [[Frequency-Analysis]] and [[Probability-Fundamentals]].

It is worth noting that modern ciphers are designed so that even exact knowledge of large amounts of plaintext does not reduce the key search space by a meaningful amount; see [[Advanced-Encryption-Standard]]. If a cipher did allow such reduction, it would be considered broken regardless of whether a full key was recovered.

## Comparison with the other models

The four classical models can be compared by the resources the attacker needs.

Ciphertext-only requires access to intercepted data alone and is therefore the most widely applicable; see [[Ciphertext-Only-Attacks]].

Known plaintext requires additional information about the intercepted messages, which is often available through formats and protocols.

Chosen plaintext requires the ability to influence the sender, which is a stronger capability but common in interactive systems; see [[Chosen-Plaintext-Attacks]].

Chosen ciphertext requires access to decryption results, which is the strongest and often depends on implementation behaviour; see [[Chosen-Ciphertext-Attacks]].

Security claims are nested: a scheme secure in the strongest model is automatically secure in the weaker ones. The reverse is false; see [[Adversary-Models]].

> [!note]+ Why study weak models
>
> If a scheme fails under ciphertext-only attack, it is broken in the most fundamental way. Historical ciphers illustrate this clearly, and the reasoning behind those attacks explains why modern designs use confusion, diffusion and randomization; see [[Classical-Cryptography]].

## Defensive perspective

From a designer's point of view, the existence of known plaintext is not an exceptional condition to be hoped against. It should be assumed.

Assume that an attacker knows protocol headers, file magic numbers, language patterns and templates. Design the encryption so that this knowledge does not help; see [[Confusion-and-Diffusion]].

Assume that some plaintext will be leaked through logs or backups. Ensure that different messages use different nonces so that leaked plaintext cannot be matched to other traffic; see [[Nonces]].

Assume that an attacker will compare ciphertexts for equality. Use randomized encryption or unique nonces; see [[Plaintext-and-Ciphertext]].

These assumptions are built into modern security definitions, which is why CPA security has replaced older informal criteria; see [[Computational-Security]].

## Known plaintext in protocol design

Protocol designers assume that an attacker knows a great deal about message structure, and this assumption shapes modern designs.

Because headers and fields are predictable, protocols authenticate them as associated data rather than relying on their secrecy; see [[AEAD]]. Because file formats have magic numbers, file encryption protects the whole file rather than assuming the first bytes are secret; see [[XTS]]. Because protocols have standard messages, key-exchange designs derive separate keys for each direction and purpose; see [[Key-Derivation-Functions]] and [[HKDF]].

This design posture is sometimes summarised as assuming that the attacker knows everything except the keys; see [[Kerckhoffs-Principle]]. Known plaintext is simply one concrete way in which that knowledge becomes available. A design that would fail if an attacker knew a protocol header is not a sound design.

The same reasoning explains why security by obscurity fails: hiding a file format only delays the moment when the attacker has the known plaintext that the design should already tolerate; see [[Security-Through-Obscurity]].

## Historical significance

Known-plaintext attacks were central to the development of modern cipher design. The Hill cipher, introduced in 1929, was one of the first systems whose security could be analysed algebraically, and its vulnerability to known pairs showed that linearity is dangerous; see [[Hill-Cipher]] and [[Classical-Cryptography]].

During the Second World War, cryptanalysts often had fragments of known plaintext in otherwise encrypted messages, such as standard weather reports or routine reports with fixed wording. Those fragments were enough to recover keys for systems with structural weaknesses; see [[History-and-Evolution-of-Cryptography]].

The modern response is to design ciphers whose output does not yield useful equations even when many exact plaintext-ciphertext pairs are available. Confusion and diffusion are the two properties that make this possible; see [[Confusion-and-Diffusion]], [[AES-SubBytes]], and [[AES-MixColumns]].

> [!note]+ From pairs to distinguishers
>
> Modern attacks often stop short of key recovery. A scheme is considered broken if an attacker can distinguish its output from random using known pairs. This is a weaker goal than key recovery but still fatal to a security claim; see [[Cryptography-vs-Cryptanalysis-vs-Cryptology]].

## Summary

A known-plaintext attack gives the attacker plaintext-ciphertext pairs they did not choose. Such pairs arise naturally from file headers, protocol fields and predictable phrases. Classical ciphers fall to them through direct key recovery, including linear algebra for the Hill cipher. Modern ciphers resist any feasible number of known pairs, and CPA security implies security in this model. The main defences are nonlinearity, diffusion, randomization and key separation.

The next note, [[Ciphertext-Only-Attacks]], completes the four classical models by describing the weakest attacker with the least information.

## References

- [Handbook of Applied Cryptography, Chapter 1](https://cacr.uwaterloo.ca/hac/about/chap1.pdf) — Menezes, van Oorschot and Vanstone, CRC Press, 1996. Accessed 2026-11-24.
- [Communication Theory of Secrecy Systems](https://doi.org/10.1002/j.1538-7305.1949.tb03624.x) — C. E. Shannon, Bell System Technical Journal 28(4), 1949. Accessed 2026-11-24.
- [FIPS 197: Advanced Encryption Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.197.pdf) — National Institute of Standards and Technology, 2001. Accessed 2026-11-24.
- [Introduction to Modern Cryptography](https://web.cs.ucdavis.edu/~rogaway/classes/227/spring05/book/main.pdf) — Bellare and Rogaway, lecture-note draft, 2005. Accessed 2026-11-24.
- [RFC 4949: Internet Security Glossary, Version 2](https://www.rfc-editor.org/rfc/rfc4949) — Internet Engineering Task Force, 2007. Accessed 2026-11-24.
