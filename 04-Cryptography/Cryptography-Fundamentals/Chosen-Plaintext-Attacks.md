---
title: Chosen-Plaintext Attacks
aliases:
  - CPA
  - Chosen Plaintext Attack
tags:
  - cryptography
  - fundamentals
  - attacks
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Chosen-Plaintext Attacks

> [!info]+ Key idea
>
> A chosen-plaintext attack is a formal adversary model in which the attacker can obtain encryptions of messages they choose. The attacker uses those pairs to learn the key or to distinguish ciphertexts. Modern encryption must be secure in this model, which forces randomized encryption rather than a fixed mapping from plaintext to ciphertext.

## The model stated precisely

In a chosen-plaintext attack, abbreviated CPA, the attacker is given access to an encryption oracle. The attacker can submit a message $m$ of their choosing and receive the corresponding ciphertext $c = E(k, m)$ under the target key $k$. The key itself is not revealed. The attacker's goal is to recover the key, recover other plaintexts, or distinguish encryptions of two candidate messages.

The crucial word is chosen. Unlike a known-plaintext attack, where the attacker works with pairs that happen to be available, a CPA attacker controls the inputs. This is a strictly stronger capability; see [[Known-Plaintext-Attacks]] and [[Adversary-Models]].

The model is realistic. An attacker who can inject packets into a network, upload files to a service, or influence the content of an encrypted message effectively has an encryption oracle. Even in settings where direct injection is impossible, predictable protocol headers give the attacker known plaintext, which is close to chosen plaintext.

> [!note]+ Capability versus technique
>
> Chosen-plaintext access is a capability, not an attack method. What the attacker does with it depends on the scheme. For a classical substitution cipher, chosen plaintext reveals the substitution table directly. For a modern cipher, the goal is usually to distinguish or find bias.

## The IND-CPA security game

Modern cryptography states CPA security as indistinguishability. The game has the following steps.

1. The challenger generates a key $k$ from the security parameter.
2. The attacker may query an encryption oracle on any messages, receiving $E(k, m)$ each time.
3. The attacker submits two messages $m_0$ and $m_1$ of equal length.
4. The challenger selects a bit $b \in \{0,1\}$ uniformly at random and returns $c^{*} = E(k, m_b)$.
5. The attacker may query the oracle further and then outputs a guess $b'$.
6. The attacker wins if $b' = b$.

The advantage is the excess over random guessing:

$$\text{Adv}_{\text{CPA}} = \left| \Pr[b' = b] - \frac{1}{2} \right|$$

Here $b$ is the hidden challenge bit, $b'$ is the attacker's guess, and the probability is over all randomness in the game. A scheme is IND-CPA secure if this advantage is negligible for every efficient attacker; see [[Computational-Security]].

The equal-length requirement acknowledges that most schemes reveal length; see [[Confidentiality]]. The encryption oracle lets the attacker learn how the scheme behaves before making the challenge, which models a real attacker who can send chosen traffic before observing a target message.

This definition captures semantic security: an attacker learns no partial information about the plaintext from the ciphertext, beyond what they already knew; see [[Security-Goals]].

## Why deterministic encryption fails

If encryption is deterministic, the CPA game is trivial for the attacker. Submit $m_0$ to the oracle, receive $c_0$, then submit $m_0$ and $m_1$ as the challenge. If the returned ciphertext equals $c_0$, the answer is $m_0$; otherwise it is $m_1$. The attacker wins with advantage close to one.

This is why secure encryption must be randomized, or at least must use a unique nonce so that encrypting the same message twice gives different ciphertexts; see [[Plaintext-and-Ciphertext]] and [[Nonces]].

Electronic Codebook mode is the classic failure. Because each block is encrypted independently, identical plaintext blocks produce identical ciphertext blocks. An attacker who can submit chosen blocks learns exactly which ciphertext corresponds to each block; see [[ECB]]. The well-known image of a penguin encrypted with ECB, where the outline remains visible, is the visual version of this argument.

Even without the visual pattern, deterministic encryption leaks equality of messages, which is often enough to break applications. A database that encrypts names deterministically reveals which users have the same name. A voting system that encrypts choices deterministically reveals how many voters chose each option; see [[Confidentiality]].

> [!warning]+ Deterministic encryption has narrow uses
>
> Searchable encryption and some database systems deliberately use deterministic encryption to support equality queries. This is a conscious trade-off that leaks equality. It must never be presented as general-purpose confidentiality; see [[ECB]] and [[Plaintext-and-Ciphertext]].

## A worked CPA against a classical cipher

The weakness is easy to see with a substitution cipher. Suppose the attacker has an encryption oracle for a monoalphabetic substitution. To learn the full mapping, they submit the alphabet as plaintext:

```text
ABCDEFGHIJKLMNOPQRSTUVWXYZ
```

The returned ciphertext gives the image of every letter. The attacker can now decrypt any message encrypted under the same key. This is a total break achieved with one chosen query; see [[Monoalphabetic-Substitution-Cipher]] and [[Classical-Cryptography]].

For a Vigenère cipher with unknown keyword length $d$, the attacker can submit a long repeated string such as a long run of `A` characters. The resulting ciphertext repeats the keyword shifted by the value of $A$, revealing $d$ directly and the key letters; see [[Vigenere-Cipher]].

For a Hill cipher, the attacker chooses the standard basis vectors as plaintext blocks. The returned ciphertexts are the columns of the key matrix, from which the whole matrix is recovered by linear algebra; see [[Hill-Cipher]] and [[Known-Plaintext-Attacks]].

These examples show why classical ciphers are unusable against a capable attacker. A modern cipher is designed so that even a large number of chosen plaintext-ciphertext pairs does not reveal the key; see [[Advanced-Encryption-Standard]].

## A modern CPA demonstration

The following code compares deterministic and randomized encryption under a chosen-plaintext style test. It is educational and uses a library for the secure path.

```python
# EDUCATIONAL ONLY - compare deterministic and randomized encryption.
# Objective: show why CPA security requires randomized encryption.
# Dependencies: Python 3.11+, pycryptodome (pip install pycryptodome)

from Crypto.Cipher import AES

KEY = bytes(range(16))  # toy key, educational only
MSG_A = b"A" * 16
MSG_B = b"B" * 16


def ecb_encrypt(message: bytes) -> bytes:
    return AES.new(KEY, AES.MODE_ECB).encrypt(message)


def ctr_encrypt(message: bytes) -> bytes:
    cipher = AES.new(KEY, AES.MODE_CTR)
    return cipher.nonce + cipher.encrypt(message)


if __name__ == "__main__":
    c_a = ecb_encrypt(MSG_A)
    print("deterministic equality leaked:", c_a == ecb_encrypt(MSG_A))
    print("deterministic different messages differ:", c_a != ecb_encrypt(MSG_B))
    print("randomized same message differs:",
          ctr_encrypt(MSG_A) != ctr_encrypt(MSG_A))
```

Installation: `pip install pycryptodome` in a lab virtual environment. The ECB path shows that the same plaintext yields the same ciphertext, allowing an attacker to build a lookup table. The CTR path uses a fresh random nonce from the library, so repeated messages produce different ciphertexts. Expected output: the deterministic equality check is true, different messages differ, and the randomized encryptions differ. This is a described expectation, not recorded output.

Common errors include assuming that a random nonce makes ECB secure; it does not, because ECB has no nonce. Production limitations: CTR here has no authentication, so it is vulnerable to active attacks; use [[GCM]] or [[AEAD]] in real systems.

## Defences against chosen-plaintext attacks

Several design choices provide CPA security.

Randomized encryption ensures that encrypting the same message twice gives different ciphertexts; see [[Randomness-and-Entropy]].

Unique nonces in counter-based modes provide the same effect without requiring fresh randomness for every message; see [[Nonces]] and [[CTR]].

Secure padding such as OAEP introduces randomness into public-key encryption; see [[RSA-OAEP]].

Authenticated encryption with a unique nonce provides both CPA security and integrity; see [[AEAD]] and [[GCM]].

Key separation prevents an attacker from using an oracle from one protocol to attack another; see [[Key-Derivation-Functions]] and [[Cross-Protocol-Attacks]].

> [!important]+ CPA security is a baseline, not a finish line
>
> It protects against an attacker who chooses plaintexts but cannot submit ciphertexts for decryption. Interactive systems usually need chosen-ciphertext security as well; see [[Chosen-Ciphertext-Attacks]] and [[Passive-and-Active-Attacks]].

## CPA security for public-key encryption

Public-key encryption has an additional feature: the encryption key is public. Therefore every party, including the attacker, can compute $E(pk, m)$ without an oracle. Chosen-plaintext access is implicitly available to everyone.

This is why CPA security is the minimum acceptable notion for public-key encryption, and why raw RSA is unacceptable. Raw RSA is deterministic: anyone can encrypt a candidate message and compare with the intercepted ciphertext. RSA-OAEP adds randomness to prevent this; see [[RSA-OAEP]] and [[Introduction-to-RSA]].

The same reasoning applies to hybrid schemes and key encapsulation; see [[Key-Encapsulation]].

## CPA in public-key and hybrid systems

Public-key encryption makes chosen-plaintext access unavoidable. The encryption function uses only public information, so any attacker can encrypt arbitrary messages without contacting a server; see [[Public-Key-Encryption]]. This has two consequences.

First, deterministic public-key encryption is always broken in the CPA sense. An attacker who intercepts a ciphertext can encrypt candidate messages and compare. Raw RSA has exactly this property; see [[Introduction-to-RSA]]. Padding schemes such as RSA-OAEP add randomness so that encrypting the same message twice gives different ciphertexts; see [[RSA-OAEP]].

Second, the security definition for public-key encryption is stated directly in the CPA model. IND-CPA means that an attacker who can encrypt anything cannot tell which of two messages was encrypted. For many applications this is not enough, and IND-CCA2 is required; see [[Chosen-Ciphertext-Attacks]].

Hybrid schemes combine a key-encapsulation mechanism with a data-encryption scheme. The CPA security of the whole depends on both parts: the encapsulated key must be indistinguishable from random, and the data scheme must hide plaintext under the derived key; see [[Key-Encapsulation]] and [[Hybrid-Post-Quantum-Key-Exchange]].

## Chosen plaintext in cryptanalysis

CPA access is not only a theoretical model. It underlies several important attack families.

Differential cryptanalysis compares the encryptions of pairs of plaintexts with a fixed difference. An attacker who can choose those pairs can look for statistical biases in the ciphertext differences; see [[Differential-Cryptanalysis]].

Linear cryptanalysis approximates the cipher with linear equations and can be helped by chosen inputs, although it is often feasible with known plaintext; see [[Linear-Cryptanalysis]].

Integral attacks choose structured sets of plaintexts whose sum has a predictable property; see [[Integral-Cryptanalysis]].

These techniques were used to evaluate AES and earlier ciphers. A cipher intended for widespread use must resist them even when the attacker can choose a very large number of inputs; see [[Advanced-Encryption-Standard]].

## Limits and misconceptions

A CPA proof says nothing about integrity. An IND-CPA secure scheme can be malleable, allowing an attacker who cannot decrypt to modify ciphertexts in useful ways; see [[Integrity]] and [[Passive-and-Active-Attacks]].

A CPA proof assumes the oracle returns correct encryptions under the target key. If an implementation leaks errors, timing or internal state, the proof no longer applies; see [[Side-Channel-Attacks]] and [[Insecure-Error-Handling]].

A CPA proof assumes each nonce is unique. In a nonce-based scheme, an attacker who can cause nonce reuse may break security completely; see [[Nonce-Reuse-Symmetric]].

CPA security is not the same as CCA security. Many real systems need the stronger notion; see [[Chosen-Ciphertext-Attacks]].

> [!tip]+ Reading a security claim
>
> When a document says a scheme is secure, look for the model in parentheses: IND-CPA, IND-CCA, or something else. If no model is named, the claim is not yet meaningful; see [[Adversary-Models]].

## Historical perspective

The importance of chosen-plaintext security became clear as ciphers moved into interactive systems. Early designs were often evaluated under ciphertext-only assumptions, reflecting a world where messages were intercepted after transmission. In networked systems, an attacker can send data and observe the result, which changes the model entirely; see [[History-and-Evolution-of-Cryptography]].

Modern standardisation reflects this shift. Algorithms and modes are evaluated against attackers with chosen-plaintext and often chosen-ciphertext access. Test suites include negative cases and misuse scenarios, and standards warn explicitly against nonce reuse and unauthenticated modes; see [[Cryptographic-Standards-and-Recommendations]].

## CPA security in standardised modes

Standards make CPA security a practical requirement rather than an abstract one. Modes such as CBC and CTR depend on randomisation or unique counters so that encrypting the same message twice gives different ciphertexts; see [[CBC]], [[CTR]], [[Initialization-Vectors]], and [[Counter-Management]]. GCM combines counter mode with authentication and requires unique nonces; see [[GCM]].

The common pattern is that randomisation or uniqueness is supplied by the mode, not by the underlying block cipher. A block cipher itself is a deterministic permutation; see [[Block-Ciphers]]. This is why using a block cipher directly on messages, as in ECB, fails CPA security; see [[ECB]].

For public-key encryption the randomisation comes from padding or from the encapsulation mechanism; see [[RSA-OAEP]] and [[Key-Encapsulation]]. The post-quantum KEM defined by FIPS 203 is designed with indistinguishability requirements that serve the same purpose; see [[ML-KEM]].

## Practical availability of encryption oracles

It is worth emphasising how often an encryption oracle exists in real systems. A web service that encrypts user-supplied data before storing it lets a user influence plaintext. A messaging client that encrypts attachments lets a sender choose the content. A network protocol that encrypts a field taken from a request gives the caller direct control. In each case the attacker need not compromise the server; ordinary functionality provides the oracle; see [[Threat-Models]].

The model also covers indirect control. An attacker who can choose a password, a file name or a form field may determine part of the encrypted plaintext. Even partial control can be enough to mount a distinguisher or to detect equality; see [[Plaintext-and-Ciphertext]] and [[Known-Plaintext-Attacks]].

For public-key encryption the oracle is universal, because the encryption key is public; see [[Public-Key-Encryption]]. This is why CPA security is a baseline requirement for every public-key encryption scheme and why deterministic constructions are rejected; see [[RSA-OAEP]].

The model also has a direct engineering consequence: any interface that lets a caller choose encrypted content should be treated as an oracle in the threat model, and its outputs should be indistinguishable under CPA; see [[Threat-Models]] and [[Cryptographic-Security-Levels]].

CPA security is thus the first formal hurdle any encryption scheme must clear, and it is a prerequisite for the stronger chosen-ciphertext security described in [[Chosen-Ciphertext-Attacks]]. Every modern standard builds it in through randomness or unique nonces; see [[Cryptographic-Standards-and-Recommendations]].

## Summary

A chosen-plaintext attack gives the attacker an encryption oracle for messages of their choice. The standard security notion, IND-CPA, requires that the attacker cannot distinguish which of two messages was encrypted, with negligible advantage. Deterministic encryption fails this notion because it leaks equality, so secure schemes use randomness or unique nonces. Classical ciphers fall immediately to chosen plaintext, while modern AEAD schemes are designed to resist it.

The next note, [[Chosen-Ciphertext-Attacks]], adds the attacker's ability to submit ciphertexts for decryption.

## References

- [Introduction to Modern Cryptography](https://web.cs.ucdavis.edu/~rogaway/classes/227/spring05/book/main.pdf) — Bellare and Rogaway, lecture-note draft, 2005. Accessed 2026-11-24.
- [How to Play any Mental Game](https://doi.org/10.1145/22145.22198) — S. Goldwasser, S. Micali and C. Rackoff, STOC 1987. Accessed 2026-11-24.
- [NIST SP 800-38A: Block Cipher Modes of Operation](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-38a.pdf) — National Institute of Standards and Technology, 2001. Accessed 2026-11-24.
- [RFC 8017: PKCS #1: RSA Cryptography Specifications Version 2.2](https://www.rfc-editor.org/rfc/rfc8017) — Internet Engineering Task Force, 2016. Accessed 2026-11-24.
- [RFC 5116: An Interface and Algorithms for Authenticated Encryption](https://www.rfc-editor.org/rfc/rfc5116) — Internet Engineering Task Force, 2008. Accessed 2026-11-24.
- [Handbook of Applied Cryptography, Chapter 1](https://cacr.uwaterloo.ca/hac/about/chap1.pdf) — Menezes, van Oorschot and Vanstone, CRC Press, 1996. Accessed 2026-11-24.
