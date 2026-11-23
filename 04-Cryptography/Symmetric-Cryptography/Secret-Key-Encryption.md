---
title: Secret-Key Encryption
aliases:
  - Symmetric Encryption
  - Secret Key Cryptography
tags:
  - cryptography
  - symmetric
  - foundations
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Secret-Key Encryption

> [!info]+ Key idea
>
> Secret-key encryption is the formal study of ciphers where encryption and decryption use the same hidden key. This note defines the cipher precisely, explains keyspaces and Kerckhoffs's principle, and shows why a large random key and a public algorithm are the foundations of confidentiality.

## What this note covers

This note gives the precise model behind symmetric encryption. It defines a cipher as a pair of functions, introduces the keyspace and the idea of a secure key length, states Kerckhoffs's principle formally, and works through a tiny educational cipher so every idea is concrete. It also explains the two security goals that secret-key encryption targets and the standard attack models used to judge it.

This is the formal companion to [[Introduction-to-Symmetric-Cryptography]]. It relies on ideas developed in [[Plaintext-and-Ciphertext]], [[Encryption-and-Decryption]], [[Keys-and-Keyspaces]], and [[Kerckhoffs-Principle]], and it leads directly into [[Block-Ciphers]] and [[Stream-Ciphers]].

## Formal definition of a cipher

A secret-key cipher (also called a symmetric cipher) is a pair of algorithms, encryption $E$ and decryption $D$, together with a set of possible keys called the keyspace $\mathcal{K}$, a set of possible plaintexts $\mathcal{P}$, and a set of possible ciphertexts $\mathcal{C}$.

For every key $K \in \mathcal{K}$ and every plaintext $P \in \mathcal{P}$:

\[
E_K(P) = C \quad \text{and} \quad D_K(C) = P
\]

The encryption algorithm $E_K$ must be invertible, meaning that for each key there is exactly one matching decryption algorithm $D_K$ that recovers the plaintext. This is called the correctness condition, written compactly as:

\[
D_K(E_K(P)) = P
\]

Three requirements make the definition useful in practice.

First, the algorithm works for every valid plaintext, not just a chosen few. Second, the key is chosen at random from the keyspace, so an attacker cannot predict which key is in use. Third, the same algorithm is used by everyone; only the key changes. This last point is Kerckhoffs's principle, and it is what allows secure algorithms to be published, studied, and standardised.

> [!important]+ Algorithm public, key secret
>
> A cipher is considered secure only if it remains secure when the attacker knows every detail of $E$ and $D$. The entire secret is the key $K$. This is the difference between a professional cipher and an amateur one: professionals invite public scrutiny of the algorithm; amateurs rely on hiding it. See [[Kerckhoffs-Principle]] and [[Security-Through-Obscurity]].

## The keyspace and key length

The keyspace $\mathcal{K}$ is the set of all keys the algorithm accepts. Its size is the number of possible keys. If a key is an $n$-bit string, the keyspace has $2^n$ elements:

\[
|\mathcal{K}| = 2^n
\]

For example, a 40-bit key gives $2^{40}$ possibilities, which is about $1.1 \times 10^{12}$. A 128-bit key gives $2^{128}$, about $3.4 \times 10^{38}$. The difference is enormous, and it is the reason modern standards require at least 128 bits.

The security of a cipher against exhaustive key search (trying every key until one works, see [[Brute-Force-Attacks-Crypto]]) depends directly on $|\mathcal{K}|$. On average an attacker must try half the keyspace, that is $2^{n-1}$ keys, before finding the right one. If a cipher can test one billion ($10^9$) keys per second, then the expected times are:

- 40-bit key: $2^{39}$ keys at $10^9$ per second is about $5.5 \times 10^{11}$ seconds, roughly 17,000 years for one machine, but trivial for a large distributed cluster or specialized hardware.
- 56-bit key (DES): $2^{55}$ keys is about $3.6 \times 10^{16}$ seconds for one machine, but specialised machines and distributed projects have broken it in days; see [[Data-Encryption-Standard]].
- 128-bit key: $2^{127}$ keys is far beyond any foreseeable computing power, even with quantum speed-up from Grover's algorithm, which effectively halves the exponent; see [[Grover-Algorithm]].

This is why 128 bits is the practical minimum today and 256 bits is often chosen for long-term security. The relationship between key length and security level is explored in [[Cryptographic-Security-Levels]].

> [!note]+ Key length is not algorithm strength
>
> A large keyspace only helps if the algorithm has no shortcut. An attacker who can exploit a mathematical weakness may recover the key without trying all possibilities. DES has a 56-bit key but also a relatively short key for its design; the classical ciphers have tiny keyspaces and structural weaknesses. Both the key length and the design matter.

## A tiny educational cipher, step by step

To make the model concrete, consider an absurdly small cipher over a four-letter alphabet $\{A, B, C, D\}$ mapped to the numbers $\{0, 1, 2, 3\}$ modulo 4. This is a toy used only for teaching, with a keyspace of just four keys.

The cipher is a shift (like a Caesar cipher with modulus 4; see [[Caesar-Cipher]]). Encryption adds the key $K$ to each plaintext letter number modulo 4:

\[
C_i = (P_i + K) \bmod 4
\]

Decryption subtracts the key:

\[
P_i = (C_i - K) \bmod 4
\]

Let the plaintext be "BAD", which maps to the numbers $1, 0, 3$. Let the key be $K = 2$.

Encryption steps:

1. First letter: $P_1 = 1$, so $C_1 = (1 + 2) \bmod 4 = 3$, which maps to D.
2. Second letter: $P_2 = 0$, so $C_2 = (0 + 2) \bmod 4 = 2$, which maps to C.
3. Third letter: $P_3 = 3$, so $C_3 = (3 + 2) \bmod 4 = 5 \bmod 4 = 1$, which maps to B.

The ciphertext is "DCB". Decryption reverses it:

1. $P_1 = (3 - 2) \bmod 4 = 1$, letter B.
2. $P_2 = (2 - 2) \bmod 4 = 0$, letter A.
3. $P_3 = (1 - 2) \bmod 4 = -1 \bmod 4 = 3$, letter D.

The plaintext "BAD" is recovered. This demonstrates correctness. But it also demonstrates insecurity: the keyspace has only four keys, so an attacker tries all four and immediately finds that $K = 2$ produces meaningful text.

Even if we enlarged this to the 26-letter English alphabet, a single shift has only 26 keys and is broken instantly by brute force. A monoalphabetic substitution has $26!$ keys (see [[Monoalphabetic-Substitution-Cipher]]), which is a huge keyspace, yet it is still broken by frequency analysis because the algorithm leaks statistical structure. The lesson is that keyspace size alone is not enough; the transformation must also hide patterns.

Here is the tiny cipher as a Python teaching program. It is intentionally simple and has no security whatsoever.

```python
"""Educational 4-letter shift cipher. NOT secure, for demonstration only."""

ALPHABET = "ABCD"

def encrypt(plaintext: str, key: int) -> str:
    """Encrypt by shifting each letter number forward by key modulo 4."""
    out = []
    for ch in plaintext.upper():
        p = ALPHABET.index(ch)
        c = (p + key) % 4
        out.append(ALPHABET[c])
    return "".join(out)

def decrypt(ciphertext: str, key: int) -> str:
    """Decrypt by shifting each letter number backward by key modulo 4."""
    out = []
    for ch in ciphertext.upper():
        c = ALPHABET.index(ch)
        p = (c - key) % 4
        out.append(ALPHABET[p])
    return "".join(out)

# Worked example from the note
ciphertext = encrypt("BAD", 2)
print("Ciphertext:", ciphertext)   # Expected: DCB
print("Recovered :", decrypt(ciphertext, 2))  # Expected: BAD

# Demonstrate the weakness: try all four keys
for guess in range(4):
    print(guess, decrypt(ciphertext, guess))
```

The final loop is the brute-force attack in miniature. For each guess from 0 to 3 it decrypts and prints a candidate. Only one candidate is a meaningful word, so an attacker identifies $K = 2$ immediately. In a real cipher the keyspace is so large that this loop cannot be completed, and the transformation is designed so that wrong keys produce no recognisable structure.

To run the code, save it as `tiny_shift.py` and execute `python tiny_shift.py` with Python 3.11 or later. No packages are needed. Expected output is the ciphertext `DCB`, the recovered `BAD`, and four decrypted candidates for the brute-force loop. The example was verified by reading the modular arithmetic, but it was not executed in this writing environment.

## Security goals of secret-key encryption

Secret-key encryption primarily targets confidentiality (see [[Confidentiality]]): keeping the plaintext hidden from anyone without the key. It does not, by itself, guarantee other goals.

- Integrity (see [[Integrity]]) means detecting unauthorised changes to the message. A bare cipher does not do this. Many encryption schemes are malleable, meaning an attacker can change the ciphertext in ways that cause predictable changes to the plaintext. Modes such as CBC and CTR without a message authentication code are malleable; see [[Authenticated-Encryption]].
- Authentication (see [[Authentication]]) means confirming who sent the message. Symmetric encryption alone cannot prove origin, because anyone with the shared key could have produced the ciphertext. A message authentication code is needed; see [[Message-Authentication-Codes]] in Module 4.
- Non-repudiation (see [[Non-Repudiation]]) is generally impossible with symmetric keys, because both parties hold the same secret and either could have created any message.

Modern practice therefore combines encryption with authentication in an authenticated encryption with associated data scheme, such as AES-GCM or ChaCha20-Poly1305; see [[AEAD]]. A common mistake is to assume that "encrypted" means "safe from tampering." It does not.

## Attack models

Cryptographers judge ciphers against formal attack models, which describe what information the attacker can obtain. These are defined in detail in Module 1: [[Ciphertext-Only-Attacks]], [[Known-Plaintext-Attacks]], [[Chosen-Plaintext-Attacks]], and [[Chosen-Ciphertext-Attacks]]. In increasing order of power:

1. Ciphertext only. The attacker sees encrypted messages but knows no plaintext. This is the weakest attack and the easiest to defend against.
2. Known plaintext. The attacker has some plaintext-ciphertext pairs.
3. Chosen plaintext. The attacker can ask for the encryption of messages they choose.
4. Chosen ciphertext. The attacker can ask for the decryption of ciphertexts they choose, which is a very strong model and the one that breaks unauthenticated schemes in practice.

A cipher is considered broken if an attacker can recover the key or distinguish encryptions from random data in any of these models with realistic effort. The classical ciphers in this module fail even in the ciphertext-only model, which is why they are insecure.

## A note on perfect security

There is one cipher that achieves perfect confidentiality: the one-time pad, studied in [[One-Time-Pad]]. If the key is as long as the message, truly random, and never reused, then the ciphertext reveals absolutely nothing about the plaintext, no matter how powerful the attacker. This is information-theoretic security (see [[Information-Theoretic-Security]] and [[Entropy]]).

The catch is practical: the key must be as long as every message and delivered with perfect secrecy, which is usually impossible. All other ciphers, including AES, are computationally secure. Their security rests on the assumption that the attacker has limited computing power and that no shortcut attack exists, not on a mathematical proof of perfect secrecy. This distinction is fundamental and is developed in [[Computational-Security]].

## Formal security notions

Cryptographers do not rely on intuition about whether a cipher looks secure. They define security goals precisely. The oldest and strongest goal is perfect secrecy, defined by Shannon: a cipher has perfect secrecy if the ciphertext gives no information about the plaintext, formally $\Pr[P \mid C] = \Pr[P]$ for all $P$ and $C$. The one-time pad achieves this; see [[One-Time-Pad]] and [[Information-Theoretic-Security]].

Because perfect secrecy requires a key as long as the message, practical ciphers aim for computational security. The standard notion is indistinguishability under a chosen-plaintext attack, often written IND-CPA. Informally, an attacker submits two plaintexts of equal length, receives the encryption of one of them under a secret key, and must guess which one was encrypted. If no efficient attacker can guess with probability noticeably better than one half, the cipher is IND-CPA secure. This is formalised in [[Computational-Security]] and [[Chosen-Plaintext-Attacks]].

For encryption that also resists tampering, the stronger notion is indistinguishability under chosen-ciphertext attack, or IND-CCA2. Here the attacker can also ask for decryptions of chosen ciphertexts, except the exact challenge ciphertext. Modern AEAD schemes target this level; see [[AEAD]] and [[Chosen-Ciphertext-Attacks]].

A related notion is semantic security, which says that anything an attacker can compute from the ciphertext, they could compute without it. These definitions sound abstract, but they are what allow cryptographers to prove that a mode of operation is secure when built from a secure block cipher.

Returning to the tiny shift cipher in the worked example, it fails even the weakest notion. With four keys, an attacker given only the ciphertext can recover the plaintext with certainty by trying all keys. It is not even IND-CPA secure, because an attacker can distinguish encryptions of different plaintexts with ease.

## Common mistakes in secret-key systems

Several errors recur in real systems.

Using a key derived directly from a human password. Passwords have low entropy and are vulnerable to guessing; a password-based key derivation function with a salt and work factor is required. See [[Password-Hashing]] in Module 4.

Treating a nonce as a secret. Nonces are public; their job is uniqueness. Keeping a nonce secret is unnecessary, and generating a fresh one for every message is essential; see [[Nonces]].

Reusing a key-nonce pair. In stream-like modes this repeats the keystream and reveals the XOR of two plaintexts; see [[Nonce-Reuse-Symmetric]].

Assuming encryption implies integrity. A bare cipher is malleable. An attacker who flips a bit in a CBC or CTR ciphertext flips a predictable bit in the plaintext. An authentication tag is required; see [[Authenticated-Encryption]].

Using a deprecated algorithm for compatibility. DES and 3DES are broken or deprecated; see [[Data-Encryption-Standard]] and [[Triple-DES]].

## Key lifecycle considerations

A symmetric key does not exist in isolation. It is generated, distributed, stored, used, rotated, and eventually destroyed. Each phase creates risk.

Generation must use a secure random source. Distribution must protect the key in transit, usually via public-key methods. Storage should use hardware protection where possible, such as a hardware security module or a trusted platform module. Rotation limits the amount of data encrypted under one key, which reduces exposure if a key is compromised. Destruction must be complete, including backups and memory.

The amount of data encrypted under one key matters. Even with a strong cipher, protocols limit data per key to keep birthday-bound and authentication advantages negligible. TLS 1.3, for example, limits the number of records per key; see [[TLS]] in the network security domain.

## Summary

A secret-key cipher is a public pair of algorithms controlled by a secret key drawn at random from a large keyspace. Correctness requires that decryption reverses encryption, and security requires that the key cannot be recovered or bypassed. Kerckhoffs's principle makes the algorithm public and the key the only secret. Key length must be large enough to defeat exhaustive search (128 bits minimum today), but keyspace alone is insufficient: the cipher must also hide statistical patterns, as the classical ciphers demonstrate. Finally, encryption by itself provides confidentiality but not integrity or authentication, so modern systems pair it with a MAC in an authenticated encryption scheme.

## References

- [FIPS 197: Advanced Encryption Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.197.pdf) — National Institute of Standards and Technology, 2001. Accessed 2026-11-24.
- [NIST SP 800-38A: Recommendation for Block Cipher Modes of Operation](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-38a.pdf) — National Institute of Standards and Technology, 2001. Accessed 2026-11-24.
- [Introduction to Modern Cryptography](https://www.cryptoplexity.org/) — Jonathan Katz and Yehuda Lindell, CRC Press, 3rd edition, 2020. Accessed 2026-11-24.
- [Cryptography and Network Security: Principles and Practice](https://www.pearson.com/en-us/subject-catalog/p/cryptography-and-network-security-principles-and-practice/P200000003364) — William Stallings, Pearson, 8th edition, 2022. Accessed 2026-11-24.
- [La Cryptographie Militaire](https://www.cs.mcgill.ca/~dprecup/courses/InfoSec/uploads/2013/01/Kerckhoffs-1883.pdf) — Auguste Kerckhoffs, Journal des Sciences Militaires, 1883. Accessed 2026-11-24.
- [Handbook of Applied Cryptography](https://cacr.uwaterloo.ca/hac/) — Alfred Menezes, Paul van Oorschot, and Scott Vanstone, CRC Press, 1996. Accessed 2026-11-24.
