---
title: Initialization Vectors
aliases:
  - IV
  - Initialization Vector
tags:
  - cryptography
  - symmetric
  - modes
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Initialization Vectors

> [!info]+ Key idea
>
> An initialization vector (IV) is a public starting value fed into a mode of operation so that encrypting the same plaintext with the same key produces different ciphertext. An IV is not secret, but using a fresh, correct IV for every encryption is essential; reusing one can destroy confidentiality.

## What this note covers

This note explains what an initialization vector is, why modes need it, how its requirements differ between modes (unpredictable for CBC, unique for CTR), how IVs are transmitted, and what goes wrong when they are reused or misused. It covers worked examples and the relationship between IVs, nonces, and counters.

The note builds on [[Block-Ciphers]] and [[CBC]], and it connects to [[Nonces]], [[Counter-Management]], [[Padding-Schemes]], and [[IV-Reuse]] in Module 6.

## Definition and purpose

An initialization vector is a fixed-size input to a mode of operation that is used to initialise the first block's processing. It is usually the same size as the block (16 bytes for AES) and is transmitted openly alongside the ciphertext.

The IV solves a specific problem. A block cipher is deterministic: encrypting the same block with the same key gives the same ciphertext. If a message always starts with the same plaintext, the first ciphertext block would always be identical, leaking information to an attacker. The IV randomises the first block, and because modes such as CBC chain each block to the previous one, that randomness propagates through the whole message.

The IV does not need to be secret. It is normally prepended to the ciphertext and sent in the clear. Its job is to provide uniqueness or unpredictability, not confidentiality. Secrecy comes entirely from the key.

> [!important]+ IV versus key
>
> The IV is public and changes for every message; the key is secret and usually stays the same for many messages. Confusing the two is a common mistake. Sending the IV encrypted does not help, and keeping the IV fixed does not make the cipher stronger: it makes it weaker.

## How the IV is used in CBC mode

Cipher Block Chaining ([[CBC]]) XORs the first plaintext block with the IV before encrypting it:

\[
C_1 = E_K(P_1 \oplus IV)
\]

For subsequent blocks, the previous ciphertext block plays the role of the IV:

\[
C_i = E_K(P_i \oplus C_{i-1})
\]

Decryption reverses this:

\[
P_1 = D_K(C_1) \oplus IV
\]

The diagram below shows where the IV enters.

```mermaid
flowchart LR
    IV["Initialization vector IV"] --> XOR1["XOR with first plaintext block"]
    P1["Plaintext block P1"] --> XOR1
    XOR1 --> E1["Block encryption with key K"]
    E1 --> C1["Ciphertext block C1"]
    C1 --> XOR2["XOR with second plaintext block"]
    P2["Plaintext block P2"] --> XOR2
    XOR2 --> E2["Block encryption with key K"]
    E2 --> C2["Ciphertext block C2"]
```

Because the IV is XORed into the first block and the first ciphertext block feeds the second, a fresh random IV makes the entire ciphertext different even when the plaintext is unchanged.

### Worked byte example

Use an 8-byte block and an IV of `00 00 00 00 00 00 00 00` first, then a different IV. Let the first plaintext block be `41 42 43 44 45 46 47 48` ("ABCDEFGH").

With an all-zero IV, $P_1 \oplus IV = P_1$, so the input to the block cipher is `41 42 43 44 45 46 47 48`.

With a random IV of `2A 3B 4C 5D 6E 7F 80 91`, the XOR is:

- `41 ⊕ 2A = 6B`
- `42 ⊕ 3B = 79`
- `43 ⊕ 4C = 0F`
- `44 ⊕ 5D = 19`
- `45 ⊕ 6E = 2B`
- `46 ⊕ 7F = 39`
- `47 ⊕ 80 = C7`
- `48 ⊕ 91 = D9`

The input to the block cipher becomes `6B 79 0F 19 2B 39 C7 D9`, which is completely different. After encryption, the ciphertext blocks differ completely too. This shows how the IV randomises the output.

## IV requirements depend on the mode

The required property of the IV is not the same everywhere. This is a critical point that is often misunderstood.

### CBC requires an unpredictable IV

For CBC encryption, the IV must be unpredictable (chosen uniformly at random by a secure random number generator) before the plaintext is known. If an attacker can predict the IV, they can mount a chosen-plaintext attack that tests guesses about the plaintext. This is the reasoning behind the classic BEAST attack against TLS 1.0; see [[BEAST]] in Module 6.

The IV must also never be repeated with the same key. Repeating it with the same key and the same plaintext prefix leaks that equality, and repeating it with chosen plaintexts allows an attacker to extract information. Generate a fresh random IV for every CBC encryption using `secrets.token_bytes()` in Python or an equivalent secure source ([[Secure-Random-Number-Generation]]).

### CTR and GCM require a unique nonce, not an unpredictable IV

Counter mode ([[CTR]]) and GCM ([[GCM]]) do not require unpredictability. They require that the combination of IV (often called a nonce in this context) and counter never repeat under the same key. The IV can even be a counter that increments for each message, as long as uniqueness is guaranteed. What is fatal is reuse: if two messages use the same IV and counter sequence, the same keystream is used twice and the two plaintexts can be recovered by XORing the ciphertexts; see [[Nonce-Reuse-Symmetric]].

The distinction is subtle but important: CBC needs randomness, CTR needs uniqueness. Using a random IV in CTR is acceptable if the probability of collision is negligible, but a deterministic counter is also fine. Using a predictable counter in CBC is not fine.

### Other modes

- CFB and OFB ([[CFB]], [[OFB]]) behave like CBC and CTR respectively: CFB needs an unpredictable IV, OFB needs a unique one, and reusing an IV in OFB causes keystream reuse.
- ECB ([[ECB]]) has no IV at all, which is one of its many problems.

## IV transmission and storage

The IV is normally sent with the ciphertext. Common formats prepend it: the message is `IV || ciphertext || tag`, where the tag is from an authenticator. Because the IV is public, this leaks nothing.

When an AEAD mode such as GCM is used, the IV should be included as associated data so that any change to the IV causes authentication to fail. Most libraries handle this automatically.

Key points for handling IVs:

- Generate the IV with a cryptographically secure random source, not `random` or a timestamp alone.
- For CBC, produce a fresh IV per message, even under the same key.
- For CTR and GCM, guarantee the IV is unique per key; a random 96-bit GCM IV is acceptable for a moderate number of messages, but careful systems use a counter or a combination of random prefix and counter; see [[Counter-Management]].
- Never reuse an IV with the same key in a stream-like mode.
- Store or transmit the IV alongside the ciphertext so the receiver can decrypt.

## What goes wrong with IV reuse

Reusing an IV has different consequences depending on the mode.

In CBC with the same IV and key, equal plaintext prefixes produce equal ciphertext prefixes, so an observer learns when two messages start the same way. More seriously, a predictable or reused IV enables chosen-plaintext attacks that recover plaintext byte by byte.

In CTR or GCM with a repeated IV, the keystream repeats. If an attacker obtains two ciphertexts encrypted with the same keystream:

\[
C_1 = P_1 \oplus Z, \quad C_2 = P_2 \oplus Z
\]
\[
C_1 \oplus C_2 = P_1 \oplus P_2
\]

The keystream cancels, leaving the XOR of the two plaintexts. Since natural-language plaintexts are highly structured, an attacker can separate them using crib dragging and statistical methods. In GCM, nonce reuse additionally destroys the authentication guarantee and can reveal the authentication subkey, allowing the attacker to forge tags; see [[GCM]] and [[Nonce-Reuse-Symmetric]].

> [!warning]+ Random is not automatically unique
>
> A random IV is unique only with some probability. For an $n$-bit IV, the chance of a collision after $q$ messages is roughly $q^2 / 2^{n+1}$ by the birthday bound ([[Birthday-Bound]]). A 96-bit GCM IV with random values reaches a noticeable collision probability only after about $2^{48}$ messages, which is acceptable for most systems. A 64-bit IV becomes risky much sooner, around $2^{32}$ messages.

## IV versus nonce versus counter

The terms are often used loosely. This module distinguishes them as follows:

- An initialization vector is the public starting value for a mode, historically associated with CBC and other block modes.
- A nonce is a number used once, a public value that must not repeat under the same key; see [[Nonces]]. In AEAD APIs, the value is usually called a nonce.
- A counter is a value that increments with each block or message; see [[Counter-Management]]. In CTR mode the nonce and block counter are concatenated to form the input to the block cipher.

In practice, an IV in GCM is a nonce, and a nonce in CTR often includes a counter. Understanding the underlying requirement (unpredictable for CBC, unique for CTR-style modes) matters more than the terminology.

## Standards and practical guidance

NIST SP 800-38A specifies the modes and their IV requirements. For CBC, it calls the IV an initialization vector and requires it to be unpredictable. For CTR it calls the input an initial counter and requires uniqueness. RFC 5116 gives guidance on nonce generation for authenticated encryption, and RFC 8439 specifies the 96-bit nonce for ChaCha20-Poly1305.

The modern recommendation is to avoid CBC and CTR with hand-managed IVs entirely and use an AEAD mode. AES-GCM with a 96-bit nonce, or ChaCha20-Poly1305 with a 96-bit nonce, are the leading choices. Let the library generate or manage nonces where possible; if you must generate them, use `secrets` in Python and enforce uniqueness.

## IV requirements by mode

A quick reference helps avoid the most common error.

| Mode | IV requirement | Consequence of reuse |
|---|---|---|
| ECB | No IV | Patterns leak, insecure |
| CBC | Fresh, random, unpredictable | Plaintext equality leaks, chosen-plaintext attacks |
| CFB | Fresh, random, unpredictable | Keystream reuse, plaintext leaks |
| OFB | Unique | Keystream reuse |
| CTR | Unique | Keystream reuse, plaintext XOR leaks |
| GCM | Unique 96-bit nonce | Plaintext XOR leaks and tag forgery |

The pattern is that modes which XOR the plaintext with a keystream need uniqueness, while modes that feed the IV into the block cipher as part of a chaining construction need unpredictability. Confusing these two categories is the most common IV mistake.

## Worked example: two messages under the same CBC IV

Suppose an attacker observes two CBC ciphertexts encrypted under the same key and the same IV. Both start with the same plaintext block, say a standard header "LOGIN: ". Because the first block is $C_1 = E_K(P_1 \oplus IV)$, equal plaintexts and equal IVs give equal first ciphertext blocks. The attacker immediately learns that the two messages have the same first block, which may be a sensitive equality.

More powerfully, if the IV is predictable, the attacker can mount a chosen-plaintext attack: guess a plaintext block $P$, compute the IV that would produce an observed first ciphertext block, and check whether that IV was used. This is the idea behind the BEAST attack against TLS 1.0; see [[BEAST]] in Module 6.

In CTR mode with the same IV reused for two messages, the keystream repeats. If an attacker knows one plaintext, they recover the other immediately by XORing the two ciphertexts and then XORing with the known plaintext. This is why the requirement is strict uniqueness.

## Common pitfalls

Using an all-zero IV by default. This is acceptable only in very specific constructions where the IV is not security-relevant; never assume it is safe.

Using a timestamp as the sole IV source; collisions are likely.

Letting a counter reset after a device restart while keeping the same key.

Sending the IV encrypted. The IV is public; encrypting it adds no security and complicates decryption.

Confusing the IV with the key in documentation, leading to an IV being treated as secret and reused.

## A worked CTR IV reuse demonstration

Use 4-byte blocks to keep the arithmetic small. Suppose a CTR keystream block is $Z = E_K(IV \parallel i)$ and two messages are encrypted with the same IV and the same counter value.

Let the first plaintext block be $P_1 = 0\text{x}11223344$ and the second be $P_2 = 0\text{x}55667788$. Suppose the keystream block for that counter is $Z = 0\text{x}A0B1C2D3$, an invented value used only for illustration.

Then $C_1 = P_1 \oplus Z = 0\text{x}B193F197$ and $C_2 = P_2 \oplus Z = 0\text{x}F5D7B55B$.

An attacker computes $C_1 \oplus C_2 = 0\text{x}444444CC$. Independently, $P_1 \oplus P_2 = 0\text{x}11223344 \oplus 0\text{x}55667788 = 0\text{x}444444CC$. The two values match exactly: the keystream cancelled without the attacker knowing $Z$ or the key. If the attacker knows $P_1$, they recover $P_2$ by XORing the known plaintext with the ciphertext difference. This is why IV uniqueness is absolute in CTR and GCM; see [[Nonce-Reuse-Symmetric]].

## IV handling in TLS 1.2 versus TLS 1.3

The evolution of TLS illustrates the broader trend in IV handling. TLS 1.2 supported several cipher suites, including CBC suites that required a fresh random IV for each record and had to defend against padding oracles and BEAST-style attacks; see [[TLS-1.2]] in the network security domain. The implementations were subtle and historically error-prone.

TLS 1.3 removed CBC and static-IV constructions entirely, keeping only AEAD modes. Each record is encrypted with a nonce derived from a per-key base value and a sequence number, which guarantees uniqueness without relying on randomness per record; see [[TLS]] and [[AEAD]]. This design eliminates the class of IV mistakes that plagued earlier versions and is a strong argument for using modern protocols rather than trying to make legacy modes safe.

## Summary

An initialization vector is a public random or unique value that initialises a block-cipher mode so that repeated plaintexts produce different ciphertexts. In CBC the IV must be fresh, random, and unpredictable; in CTR and GCM the IV (usually called a nonce) must be unique but need not be random. Reusing an IV in a stream-like mode repeats the keystream and reveals the XOR of the two plaintexts, and in GCM it also breaks authentication. The IV is transmitted openly with the ciphertext. Prefer AEAD modes with library-managed nonces, and never reuse an IV under the same key.

## References

- [NIST SP 800-38A: Recommendation for Block Cipher Modes of Operation](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-38a.pdf) — National Institute of Standards and Technology, 2001. Accessed 2026-11-24.
- [NIST SP 800-38D: Recommendation for Block Cipher Modes of Operation - Galois/Counter Mode](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-38d.pdf) — National Institute of Standards and Technology, 2007. Accessed 2026-11-24.
- [RFC 5116: An Interface and Algorithms for Authenticated Encryption](https://www.rfc-editor.org/rfc/rfc5116) — IETF, 2008. Accessed 2026-11-24.
- [RFC 8439: ChaCha20 and Poly1305 for IETF Protocols](https://www.rfc-editor.org/rfc/rfc8439) — IETF, 2018. Accessed 2026-11-24.
- [Cryptography and Network Security: Principles and Practice](https://www.pearson.com/en-us/subject-catalog/p/cryptography-and-network-security-principles-and-practice/P200000003364) — William Stallings, Pearson, 8th edition, 2022. Accessed 2026-11-24.
- [Introduction to Modern Cryptography](https://www.cryptoplexity.org/) — Jonathan Katz and Yehuda Lindell, CRC Press, 3rd edition, 2020. Accessed 2026-11-24.
