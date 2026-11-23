---
title: Padding Schemes
aliases:
  - Padding
  - Block Cipher Padding
tags:
  - cryptography
  - symmetric
  - modes
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Padding Schemes

> [!info]+ Key idea
>
> Block ciphers require whole blocks, so a final partial block must be filled with extra bytes before encryption. Padding schemes define those bytes and how the receiver removes them unambiguously; when padding validity is leaked to an attacker, it enables a devastating padding oracle attack.

## What this note covers

This note explains why padding is needed, the main padding schemes (bit padding, PKCS#7, ANSI X.923, ISO/IEC 7816-4, and zero padding), how each is constructed and removed, and the padding oracle attack that arises when decryption errors reveal padding validity. It includes worked byte-level examples and guidance on authenticated encryption, which removes most padding risks.

The note builds on [[Block-Ciphers]] and [[CBC]], and it connects to [[Initialization-Vectors]], [[Authenticated-Encryption]], and [[Padding-Oracle-Vulnerabilities]] in Module 6.

## Why padding is necessary

A block cipher processes fixed-size blocks. AES, for example, works on 128-bit blocks, which is 16 bytes. If a plaintext message is not an exact multiple of 16 bytes, the final block is incomplete and must be filled before the cipher can process it.

Consider a 30-byte message with AES. That is one full 16-byte block plus a partial block of 14 bytes. Two bytes must be added to complete the second block. The padding scheme defines what those bytes are, and the receiver must be able to remove exactly the padding bytes after decryption without removing any real message bytes.

There is an important subtlety. If the message length is already an exact multiple of the block size, a full extra block of padding is still added. This is necessary because the receiver needs an unambiguous signal that the final block is padding rather than message data. Without this rule, a message ending in bytes that look like padding would be ambiguous.

Padding is required by block-cipher modes such as [[ECB]] and [[CBC]] that operate on whole blocks. Stream-like modes such as [[CTR]] and AEAD modes such as [[GCM]] do not require padding, because they can encrypt data of any length directly. This is one of their practical advantages.

## Requirements for a good padding scheme

A padding scheme must satisfy two properties:

- It must be reversible. Given the decrypted final block, the receiver must be able to distinguish padding bytes from message bytes and remove exactly the right number.
- It must be unambiguous. There must be exactly one valid way to interpret a padded block, so an attacker cannot craft a block with multiple interpretations.

The safest way to achieve this is to encode the padding length inside the padding bytes themselves. All the widely used schemes do this in one form or another.

## Bit padding

Bit padding, standardised as ISO/IEC 9797-1, is the simplest scheme. Append a single 1 bit to the message, then append as many 0 bits as needed to fill the block.

For a block of 8 bytes (64 bits), a message of 5 bytes (the byte 0xAA repeated, say) is padded as follows:

- The five message bytes occupy positions 0 to 4.
- Position 5 gets the byte 0x80, which is binary 10000000: a 1 bit followed by seven 0 bits. This is the start marker.
- Positions 6 and 7 get 0x00.

Padded block: `AA AA AA AA AA 80 00 00`.

During removal, the receiver scans backwards from the end to find the first byte containing a 1 bit, which is 0x80, and removes that byte and everything after it. The 1 bit acts as an unambiguous delimiter. If the message fills the block exactly, a whole new block of `80 00 ... 00` is added.

Bit padding is used in hash functions such as SHA-2 (see [[Padding-in-Hash-Functions]] in Module 4) and in MAC constructions. It is simple but has a small ambiguity issue if the message could itself end in a 0x80 byte followed by zero bytes, which is why length is often appended separately in hash constructions.

## PKCS#7 padding

PKCS#7 padding is the most common scheme for block ciphers. It is defined in RFC 5652 and PKCS#7. If $n$ bytes of padding are needed, each padding byte has the value $n$.

For a 16-byte AES block:

- A message of 14 bytes needs 2 padding bytes, each with value 0x02: `... MM 02 02`.
- A message of 15 bytes needs 1 padding byte of value 0x01: `... MM 01`.
- A message of 16 bytes needs a full new block of 16 bytes, each 0x10: `10 10 ... 10`.

Worked example. Let the block size be 8 bytes and the message be the 5 bytes `41 42 43 44 45` (ASCII "ABCDE"). Three padding bytes are needed, each with value 0x03. The padded block is:

`41 42 43 44 45 03 03 03`

Removal checks that the last byte has a value between 1 and the block size, then verifies that all of the last $n$ bytes equal $n$, then removes them. If the last byte were 0x03 but the three bytes were not `03 03 03`, the padding would be invalid.

PKCS#7 is used with CBC mode in TLS 1.2 and many other protocols. The related PKCS#5 padding is identical for 8-byte blocks.

> [!warning]+ Padding removal must be constant-time
>
> Checking padding byte by byte and returning a different error for invalid padding creates a padding oracle, described below. Implementations must validate padding in constant time and, ideally, not reveal padding errors at all. Use an authenticated mode instead.

## ANSI X.923 and ISO/IEC 7816-4 padding

Two other schemes are worth knowing.

ANSI X.923 fills the padding block with zero bytes and puts the padding length in the final byte. For a 5-byte message in an 8-byte block, the padded block is `41 42 43 44 45 00 00 03`. The receiver reads the last byte to learn the count and checks that the preceding bytes are zero.

ISO/IEC 7816-4 padding uses a 0x80 marker byte followed by zero bytes, similar to bit padding but byte-aligned. A 5-byte message in an 8-byte block becomes `41 42 43 44 45 80 00 00`. The receiver scans backwards for the 0x80 byte.

Both schemes are unambiguous when the rules are followed, but PKCS#7 is dominant because its self-describing repeated byte is simple to validate.

## Zero padding

Zero padding simply appends zero bytes until the block is full. It is the simplest scheme but is generally unsafe with binary data, because a legitimate message may end in zero bytes, making it impossible to know where the message ends and padding begins. Zero padding is acceptable in specific contexts where the message format guarantees no trailing zeros, such as some text protocols, and is used for key and nonce material where length is externally known.

## The padding oracle attack

The padding oracle attack is one of the most important practical attacks on unauthenticated block-cipher modes. It was described by Serge Vaudenay in 2002 and demonstrated against real systems including ASP.NET.

The attack requires a "padding oracle": a system that reveals whether a decrypted ciphertext has valid padding. The leak need not be explicit. A server that returns different HTTP status codes, different error messages, or simply responds at different times for valid versus invalid padding provides such an oracle.

The attack proceeds block by block in CBC mode. Recall that in CBC decryption, the plaintext block is:

\[
P_i = D_K(C_i) \oplus C_{i-1}
\]

where $D_K$ is block decryption and $C_{i-1}$ is the previous ciphertext block, called the initialization vector when $i = 1$. The attacker wants to learn $P_i$ but does not know $D_K(C_i)$, which is an intermediate value.

The insight is that the attacker can modify $C_{i-1}$ freely, and this changes $P_i$ in a predictable way before the padding is checked. For each byte of the target block, starting from the last:

1. The attacker varies the last byte of $C_{i-1}$ until the oracle says the padding is valid. For random manipulation, a valid final padding byte of 0x01 occurs with probability about 1 in 256, so after at most 256 guesses the attacker finds a value that makes the decrypted plaintext end in 0x01.
2. From the relationship $P_i[\text{last}] = D_K(C_i)[\text{last}] \oplus C_{i-1}[\text{last}]$, and knowing that the decrypted last byte is now 0x01, the attacker computes $D_K(C_i)[\text{last}] = C_{i-1}[\text{last}] \oplus 0x01$.
3. Now knowing the intermediate byte, the attacker sets the desired plaintext byte to any value by choosing $C_{i-1}[\text{last}] = D_K(C_i)[\text{last}] \oplus \text{desired}$.
4. The attacker moves to the second-to-last byte, now forcing the padding to be `02 02` and repeating the process. Each byte takes at most 256 oracle queries, so a 16-byte block needs at most about 4096 queries.

After recovering all bytes of $D_K(C_i)$, the attacker XORs with the real $C_{i-1}$ to obtain the true plaintext $P_i$. The attack recovers the plaintext without ever learning the key. It is a chosen-ciphertext attack and is entirely practical.

The diagram below shows the feedback loop the attacker exploits.

```mermaid
flowchart TD
    A["Attacker modifies previous ciphertext block"] --> B["Server decrypts with secret key"]
    B --> C["Server checks padding validity"]
    C --> D{"Padding valid?"}
    D -->|"yes"| E["Different response reveals information"]
    D -->|"no"| F["Different error reveals information"]
    E --> G["Attacker learns intermediate byte and repeats"]
    F --> G
```

The core lesson: any observable difference between valid and invalid padding can be converted into a decryption oracle. Even a timing difference of a few milliseconds is enough with enough queries.

## Defences against padding oracle attacks

The strongest defence is to avoid the situation entirely:

- Use an authenticated encryption mode such as AES-GCM ([[GCM]]) or ChaCha20-Poly1305 ([[ChaCha20]]), which needs no padding and rejects tampered ciphertext before any padding is examined; see [[AEAD]].
- If CBC is unavoidable, apply encrypt-then-MAC: encrypt the plaintext, then compute a MAC over the ciphertext, and verify the MAC before decrypting. A failed MAC gives no information about padding. See [[Authenticated-Encryption]].
- Never return different error messages, status codes, or timings for padding failures versus other failures. Treat all decryption failures identically.
- Use constant-time padding validation so that the time taken does not depend on where the first invalid byte occurs.

Note that adding a MAC incorrectly (for example MAC-then-encrypt with naive error handling) does not fix the problem, and some historical TLS implementations failed in exactly this way.

## Padding in other contexts

Padding is not unique to CBC. Hash functions pad their input to a block boundary as part of the Merkle-Damgard construction; see [[Padding-in-Hash-Functions]]. RSA encryption uses padding schemes such as OAEP to add randomness and structure; see [[RSA-OAEP]]. These are different purposes and different schemes, but the same principle applies: padding must be unambiguous and must not create an oracle.

## Padding in modern protocols

Different protocols have made different choices, which illustrates the trade-offs.

TLS 1.2 with CBC used PKCS#7 padding and suffered from several padding oracle attacks, including Lucky Thirteen and POODLE ([[POODLE]] and [[Lucky-Thirteen]] in Module 6), because of how error handling and timing leaked information. The fixes involved constant-time decryption and uniform error responses, but the underlying fragility remained.

TLS 1.3 removed CBC and padding entirely by using only AEAD modes such as AES-GCM and ChaCha20-Poly1305; see [[TLS]] and [[AEAD]]. IPsec and modern VPNs similarly prefer AEAD.

Hash functions use padding for a different purpose: to extend the message to a multiple of the compression function's block size and to encode the message length. See [[Padding-in-Hash-Functions]] in Module 4.

The trend is clear: avoid padding where possible by using a stream-like or AEAD mode, and if padding is unavoidable, never leak its validity.

## Why PKCS#7 validation must be constant time

The padding oracle attack works because validation can take different amounts of time or return different messages depending on where the first invalid padding byte occurs. A naive implementation checks the last byte, then the second-to-last, and returns as soon as it finds an error. The time taken reveals how many padding bytes were correct, which is enough for the attacker.

A constant-time implementation examines all padding bytes regardless of where an error occurs and combines the results into a single validity flag. It then returns the same generic error for all decryption failures. This removes the timing channel. Even so, the safest approach is not to decrypt untrusted ciphertext at all before verifying an authentication tag; see [[Authenticated-Encryption]].

## Common pitfalls

Using zero padding with arbitrary binary data, making the message length ambiguous.

Returning different errors for padding failures versus authentication failures.

Implementing PKCS#7 validation with early returns.

Using CBC without a MAC, which enables both padding oracles and malleability.

Assuming that a padding error is harmless because it reveals only one bit; a padding oracle is a full decryption oracle.

## A worked padding oracle query sequence

To make the attack concrete, suppose the block size is 8 bytes and the attacker has intercepted a ciphertext whose last block decrypts to an unknown plaintext ending in some padding. The attacker modifies the preceding ciphertext block, which they are allowed to do, and submits the altered ciphertext to the oracle.

Query 1: the attacker sets the last byte of the preceding block so that the final plaintext byte is guessed to be 0x01. If the oracle reports valid padding, the guess is right with high probability. Otherwise, they try another of the 256 possible byte values. On average about 128 queries suffice.

Query 2: having fixed the last plaintext byte to 0x01, the attacker now varies the second-to-last byte until the plaintext ends in 0x02 0x02. Another 256 queries at most.

Repeating for all eight positions needs at most about 2,048 oracle queries per block, easily achievable against a vulnerable server. At each step the attacker learns one byte of the intermediate decryption value, and from that the true plaintext byte. The attack converts the weak signal of "valid or invalid padding" into full plaintext recovery; see [[Padding-Oracle-Vulnerabilities]] in Module 6.

## Summary

Padding fills the final partial block so a block cipher can process a whole number of blocks. A scheme must be reversible and unambiguous. Bit padding uses a single 1 bit followed by zeros; PKCS#7 repeats the padding length in every padding byte and is the most common; ANSI X.923 and ISO 7816-4 are alternatives; zero padding is only safe when trailing zeros are impossible. The padding oracle attack exploits any observable difference between valid and invalid padding to decrypt ciphertext block by block without the key. The fix is authenticated encryption or encrypt-then-MAC with uniform error handling. Prefer AEAD modes, which need no padding at all.

## References

- [RFC 5652: Cryptographic Message Syntax](https://www.rfc-editor.org/rfc/rfc5652) — IETF, 2009. Accessed 2026-11-24.
- [NIST SP 800-38A: Recommendation for Block Cipher Modes of Operation](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-38a.pdf) — National Institute of Standards and Technology, 2001. Accessed 2026-11-24.
- [Padding Oracle Attacks: Theory and Practice](https://www.iacr.org/archive/eurocrypt2002/23320260/23320260.pdf) — Serge Vaudenay, EUROCRYPT 2002. Accessed 2026-11-24.
- [RFC 5246: The Transport Layer Security (TLS) Protocol Version 1.2](https://www.rfc-editor.org/rfc/rfc5246) — IETF, 2008. Accessed 2026-11-24.
- [NIST SP 800-38D: Recommendation for Block Cipher Modes of Operation - Galois/Counter Mode](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-38d.pdf) — National Institute of Standards and Technology, 2007. Accessed 2026-11-24.
- [Introduction to Modern Cryptography](https://www.cryptoplexity.org/) — Jonathan Katz and Yehuda Lindell, CRC Press, 3rd edition, 2020. Accessed 2026-11-24.
