---
title: Plaintext and Ciphertext
aliases:
  - Plaintext
  - Ciphertext
tags:
  - cryptography
  - fundamentals
  - terminology
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Plaintext and Ciphertext

> [!info]+ Key idea
>
> Plaintext is the original, meaningful data before protection; ciphertext is the transformed data produced by encryption. The useful security claim is not that ciphertext looks random by eye, but that no efficient attacker can learn meaningful information about the plaintext from it without the key.

## Why these two terms matter

Every cryptographic discussion starts by naming what is being protected and what an attacker sees. Plaintext and ciphertext are those two objects. They sound trivial, and the definitions are short, but the subtle parts are where beginners go wrong.

The first subtlety is that "plaintext" does not mean "text." A plaintext can be a file, a database record, a network packet, a digital signature input, or a single bit. The word is historical. Similarly, ciphertext need not be text; it is usually a byte string.

The second subtlety is that ciphertext is not automatically secret in the everyday sense. It is publicly observable in most deployments. An attacker can record it, copy it, compare it across sessions, and modify it in transit. The protection comes from the key, not from the ciphertext being hidden. Confusing these two ideas leads to designs that rely on the attacker not noticing a value; see [[Security-Through-Obscurity]].

The third subtlety is that the relationship between plaintext and ciphertext is defined by an algorithm and a key. Change either and the ciphertext changes. That is why [[Encryption-and-Decryption]] and [[Keys-and-Keyspaces]] are treated as separate topics.

## Formal definition

Let $\mathcal{M}$ be the message space, the set of all valid plaintexts, and let $\mathcal{C}$ be the ciphertext space, the set of all possible ciphertexts. An encryption algorithm $E$ takes a key $k$ from the key space $\mathcal{K}$ and a message $m \in \mathcal{M}$ and returns $c \in \mathcal{C}$:

$$c = E(k, m)$$

A decryption algorithm $D$ takes the same key and the ciphertext and returns the original message:

$$m = D(k, c)$$

Here $m$ denotes a plaintext element, $c$ a ciphertext element, $k$ a key, and $\mathcal{M}$, $\mathcal{C}$, $\mathcal{K}$ the message, ciphertext and key spaces respectively. The requirement $D(k, E(k, m)) = m$ for all valid $m$ and $k$ is called correctness. It is a separate property from security: a scheme can be correct but completely insecure, like the Caesar cipher; see [[Classical-Cryptography]].

For some schemes the ciphertext space is larger than the message space, because encryption is randomised. In that case a plaintext $m$ can produce many possible ciphertexts depending on a random value such as an initialisation vector. This is essential for modern security: if encryption is deterministic, an attacker can compare two ciphertexts and tell whether the underlying plaintexts are equal. See [[Initialization-Vectors]] and [[Nonces]].

In keyed hashing and message authentication, the input is sometimes called a message and the output a tag or MAC rather than ciphertext, even though the mathematical shape is similar. The terminology in [[Message-Authentication-Codes]] explains why the distinction matters for security goals.

## What ciphertext is supposed to hide

A weak statement of the encryption goal is "the attacker cannot recover the plaintext." This is too weak, because an attacker might learn something useful without recovering the whole message. For example, they might learn that two messages are identical, or that a salary starts with the digit 1, or that a plaintext belongs to a small set of candidates.

The modern standard is semantic security, also called indistinguishability under chosen-plaintext attack. In the IND-CPA game, the attacker chooses two messages $m_0$ and $m_1$ of equal length. The challenger picks a secret bit $b$, encrypts $m_b$, and gives the ciphertext to the attacker. The attacker outputs a guess $\hat{b}$ and wins if $\hat{b} = b$. The scheme is secure if the attacker's advantage is negligible:

$$\text{Adv} = \left| \Pr[\hat{b} = b] - \frac{1}{2} \right| \leq \text{negl}(\lambda)$$

Here $b$ is the challenger's random bit, $\hat{b}$ is the attacker's guess, $\lambda$ is the security parameter, and $\text{negl}$ is a negligible function as defined in [[Computational-Security]]. The equation says the attacker cannot do better than guessing with any meaningful margin.

This definition has an important consequence: secure encryption must hide equality of plaintexts. If encrypting the same message twice always gives the same ciphertext, the attacker wins the game by encrypting $m_0$ and comparing. Therefore encryption must be probabilistic or use a unique nonce. See [[Chosen-Plaintext-Attacks]] and [[ECB]].

> [!note]+ Ciphertext indistinguishability versus randomness
>
> Indistinguishability is a behavioural property defined by a game. Random-looking output is a statistical observation. A ciphertext can look random and still be distinguishable, for example if it leaks the plaintext length or if one bit of the output is a function of one bit of the input. Security definitions are preferred because they cover all attacks at once.

## Information leaked by real ciphertext

Even a secure encryption scheme leaks some information. Understanding what remains is essential for system design.

Length is usually leaked. Most schemes preserve message length or reveal it up to padding. If the message is "yes" or "no," an observer may learn the answer from the ciphertext length alone. Applications must pad or fix message lengths when this matters. See [[Padding-Schemes]].

Timing and traffic patterns are leaked by the communication system, not by the cipher. When a message is sent, how often, and to whom can reveal sensitive information. Traffic analysis defeats encryption without attacking the algorithm. This belongs to the network-security domain.

Metadata such as headers, IP addresses, and file names is often unencrypted unless the protocol explicitly protects it as associated data. AEAD supports this: see [[AEAD]].

Identity of the key is often leaked when a system includes a key identifier in the ciphertext so the receiver knows which key to try. This is a practical necessity in systems with many keys.

The following table summarises what common schemes hide and reveal.

| Property | Deterministic encryption | Randomised encryption with nonce | AEAD with unique nonce |
|---|---|---|---|
| Equal plaintexts give equal ciphertexts | Often yes | No | No |
| Plaintext integrity | No | No | Yes |
| Attacker can detect modification | Not reliably | Not reliably | Yes |
| Nonce reuse consequence | Not applicable | Can be catastrophic | Catastrophic |

The lesson is that ciphertext is an active object. An attacker who can modify it is in a different model from one who only observes it; see [[Passive-and-Active-Attacks]].

## A concrete byte-level example

The following educational example shows the same plaintext encrypted twice, first deterministically and then with a random initialisation vector using a standard library. It uses a toy key for demonstration only. The point is to observe that equality of ciphertexts reveals equality of plaintexts when encryption is deterministic.

```python
# EDUCATIONAL ONLY - demonstrates leakage from deterministic encryption.
# Do not implement or use custom crypto in production.
# Dependencies: Python 3.11+, pycryptodome (install: pip install pycryptodome)

from Crypto.Cipher import AES


def deterministic_ecb(key: bytes, message: bytes) -> bytes:
    # ECB is shown ONLY to illustrate deterministic leakage.
    return AES.new(key, AES.MODE_ECB).encrypt(message)


def random_iv_ctr(key: bytes, message: bytes) -> bytes:
    cipher = AES.new(key, AES.MODE_CTR)  # library generates a random nonce
    return cipher.nonce + cipher.encrypt(message)


if __name__ == "__main__":
    key = bytes(range(16))  # toy key,educational only
    msg = b"SECRET MESSAGE!"  # exactly 16 bytes, one AES block

    a = deterministic_ecb(key, msg)
    b = deterministic_ecb(key, msg)
    print("ECB ciphertexts equal:", a == b)

    c = random_iv_ctr(key, msg)
    d = random_iv_ctr(key, msg)
    print("CTR ciphertexts equal:", c == d)
    print("CTR nonce plus ciphertext length:", len(c))
```

The objective is to show that deterministic encryption leaks plaintext equality. Installation requires `pip install pycryptodome` in a virtual environment, and this is a lab-only dependency. The function `deterministic_ecb` uses ECB solely as an illustration of determinism and must never be used for real data. The function `random_iv_ctr` lets the library generate a nonce and prepends it so that decryption is possible.

Expected output: the first comparison prints `True`, the second prints `False` with overwhelming probability, and the length is the nonce length plus sixteen bytes. This output is a described expectation and has not been executed here. Common errors include reusing a nonce and treating the nonce as secret; neither is correct. The production limitation is that this snippet has no authentication, so an attacker can modify the ciphertext. A real application should use [[GCM]] or another AEAD mode.

## Plaintext and ciphertext in other primitives

The terms extend beyond encryption.

In a digital signature, the input data is the message and the output is a signature. The message is often transmitted in plaintext alongside the signature, because signatures provide authenticity and integrity, not secrecy; see [[Digital-Signatures]].

In a hash function, the input is called the preimage or message and the output a digest or hash value. A hash is not encryption because it has no key and is not reversible; see [[Cryptographic-Hash-Functions]].

In a key derivation function, the input is called input keying material and the output a derived key. The transformation is designed to be one-way in a different sense; see [[Key-Derivation-Functions]].

In a MAC, the output is a tag computed from a message and a key. It can be appended to the plaintext message so that a receiver can check integrity; see [[HMAC]].

Keeping these names straight prevents category errors. A beginner who thinks of a hash as ciphertext will expect to decrypt it, which is impossible. A beginner who thinks a signature hides the message will fail to encrypt it.

## Encoding versus encryption

One of the most common practical mistakes is confusing encoding with encryption. Base64, hexadecimal, URL encoding, and compression are reversible transformations with no secret key. Anyone can undo them. They change representation, not confidentiality.

A classic incident pattern is storing a password as Base64 and assuming it is protected. It is not; a single decode recovers it. Real password storage uses a slow, salted hash such as Argon2id; see [[Password-Hashing]] and [[Argon2]].

Encryption also differs from obfuscation in code protection and from tokenisation in payment systems. Tokenisation replaces sensitive data with a random identifier and stores the mapping elsewhere, which reduces the scope of systems that handle the raw value. Each approach has different trust boundaries and should not be described as encryption.

> [!tip]+ A quick test
>
> Ask whether a secret is required to reverse the transformation. If not, it is encoding, not encryption. Ask whether an attacker can modify the result without detection. If yes, integrity is missing and you need a MAC or AEAD.

## From ciphertext to cryptanalysis

Cryptanalysis is often classified by what the attacker has access to. In a ciphertext-only attack they possess only one or more ciphertexts. In a known-plaintext attack they also know some corresponding plaintexts. In a chosen-plaintext attack they can obtain ciphertexts for messages they choose. In a chosen-ciphertext attack they can obtain decryptions of chosen ciphertexts. These are formalised in [[Ciphertext-Only-Attacks]], [[Known-Plaintext-Attacks]], [[Chosen-Plaintext-Attacks]], and [[Chosen-Ciphertext-Attacks]].

The distinction matters because a scheme can be secure when the attacker only observes traffic and insecure when the attacker can inject packets. For example, padding-oracle attacks turn a decryption interface into a tool for recovering plaintext bit by bit; see [[Padding-Oracle-Attacks]].

## Ciphertext at rest and in motion

The same ciphertext faces different risks depending on where it sits. Understanding the environment helps explain why the simple sender-receiver picture is only a starting point.

Ciphertext in transit across a network can be recorded indefinitely. An attacker who stores it today may be able to decrypt it years later if the key is recovered or if the underlying public-key algorithm is broken by a quantum computer. This is the harvest-now-decrypt-later problem, and it is why long-lived confidentiality requires post-quantum key agreement. See [[Post-Quantum-Cryptography]] and [[Perfect-Forward-Secrecy]].

Ciphertext at rest in a database or backup has a different exposure window. Backups are often copied to locations with weaker access control, retained for years, and rarely rotated. A key that protects a production database may be unavailable or stale when someone tries to restore an old backup. Key-management design must account for this, including the ability to re-encrypt archived data when algorithms are deprecated. See [[Cryptographic-Standards-and-Recommendations]] for the rule that deprecation requires migration plans.

Ciphertext in memory is a third case. Decrypted plaintext exists temporarily in application memory, and an attacker with sufficient access can read it there. This is why endpoint compromise defeats encryption: the protection applies to the stored or transmitted representation, not to the live data. Secure memory handling and disciplined zeroisation reduce the window but cannot remove it entirely; see [[Side-Channel-Attacks]].

These environments also determine which metadata leaks. A network observer sees timing, destinations and volumes. A database administrator sees row counts and column sizes. A cloud provider sees storage patterns. None of these require attacking the cipher. Threat modelling must therefore consider the whole system, not just the transformation; see [[Threat-Models]].

> [!important]+ Ciphertext is data, not a secret container
>
> Treat ciphertext as an ordinary byte string that happens to be hard to interpret. It can be copied, reordered, truncated, replayed and combined with other values. The security of a system depends on what happens when an attacker does those things, which is the subject of [[Passive-and-Active-Attacks]].

## How cryptanalysts describe plaintext knowledge

Attack models are often explained by what the attacker knows about plaintext, and this vocabulary is worth making precise.

In a ciphertext-only attack the attacker has one or more ciphertexts and no corresponding plaintext. This is the weakest model from the attacker's perspective and therefore the most important to resist, because any real deployment must assume at least this much exposure. Classical frequency analysis works here; see [[Frequency-Analysis]].

In a known-plaintext attack the attacker knows some plaintext-ciphertext pairs. These may come from predictable headers, file formats, or previously leaked content. The attacker uses the pairs to constrain the key. See [[Known-Plaintext-Attacks]].

In a chosen-plaintext attack the attacker can select messages and obtain their encryptions. This is realistic when an attacker can inject packets into a protocol or upload files to a service. See [[Chosen-Plaintext-Attacks]].

In a chosen-ciphertext attack the attacker can also submit ciphertexts and learn something about the result, such as whether decryption succeeded. Error messages and padding checks often provide this capability unintentionally; see [[Chosen-Ciphertext-Attacks]] and [[Padding-Oracle-Attacks]].

The models form a hierarchy: an attacker with more capability can do at least as much as one with less. A scheme proven secure in the strongest model automatically satisfies the weaker ones, but the reverse is not true. This is why modern standards require CCA-secure encryption for interactive protocols; see [[Adversary-Models]].

## Summary

Plaintext is the input to encryption, ciphertext is the output, and the key determines the mapping. Correctness requires decryption to recover the plaintext, while security requires an attacker without the key to gain negligible information under a stated model. Real ciphertext leaks metadata such as length and timing, so system design must address those channels separately. Deterministic encryption leaks plaintext equality and is avoided in modern designs. Encoding is not encryption.

The next note, [[Encryption-and-Decryption]], shows the complete flow with a diagram and examines how the algorithms, keys, and modes fit together.

## References

- [Handbook of Applied Cryptography, Chapter 1](https://cacr.uwaterloo.ca/hac/about/chap1.pdf) — Menezes, van Oorschot and Vanstone, CRC Press, 1996. Accessed 2026-11-24.
- [RFC 4949: Internet Security Glossary, Version 2](https://www.rfc-editor.org/rfc/rfc4949) — Internet Engineering Task Force, 2007. Accessed 2026-11-24.
- [FIPS 197: Advanced Encryption Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.197.pdf) — National Institute of Standards and Technology, 2001. Accessed 2026-11-24.
- [NIST SP 800-38A: Recommendation for Block Cipher Modes of Operation](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-38a.pdf) — National Institute of Standards and Technology, 2001. Accessed 2026-11-24.
- [RFC 5116: An Interface and Algorithms for Authenticated Encryption](https://www.rfc-editor.org/rfc/rfc5116) — Internet Engineering Task Force, 2008. Accessed 2026-11-24.
- [Introduction to Modern Cryptography](https://web.cs.ucdavis.edu/~rogaway/classes/227/spring05/book/main.pdf) — Bellare and Rogaway, lecture-note draft, 2005. Accessed 2026-11-24.
