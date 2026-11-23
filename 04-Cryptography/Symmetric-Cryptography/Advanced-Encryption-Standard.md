---
title: Advanced Encryption Standard
aliases:
  - AES
  - Rijndael
  - FIPS 197
tags:
  - cryptography
  - symmetric
  - block-cipher
  - aes
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Advanced Encryption Standard

> [!info]+ Key idea
>
> The Advanced Encryption Standard, or AES, is the world's most widely used symmetric block cipher. It encrypts data in fixed 128-bit blocks with 128-bit, 192-bit, or 256-bit keys, and it does so by repeatedly applying layers of byte substitution, row shifting, column mixing, and key XOR. This note is the map of the algorithm. The notes linked from it open each component in full detail.

> [!note]+ Educational framing
>
> Everything here is explanatory. The small examples and the Python snippets in the AES notes are teaching tools, not production cryptography. Real systems should call a maintained library such as Python `cryptography`, OpenSSL, or a hardware-backed implementation.

## 1. What AES is and why it exists

AES is a symmetric-key block cipher. Symmetric means the same secret key is used to encrypt and to decrypt. A block cipher means the algorithm processes a fixed-size group of bits at a time rather than a continuous stream. AES always processes exactly 128 bits, which is 16 bytes, in one invocation. If a message is longer than 16 bytes, a mode of operation such as [[CBC]], [[CTR]], or [[GCM]] decides how the cipher is applied repeatedly. If a message is shorter, a padding scheme such as [[Padding-Schemes]] fills the last block.

The algorithm was published by the United States National Institute of Standards and Technology, or NIST, as Federal Information Processing Standard 197, abbreviated FIPS 197, in November 2001. It replaced the Data Encryption Standard, or DES, which had become too small in key size: DES uses a 56-bit key, and dedicated hardware can search that entire space. Triple DES, or [[Triple-DES]], was a temporary bridge. AES was designed from scratch to be fast in both software and hardware, to be simple enough to analyse, and to offer key sizes with a comfortable security margin.

The cipher that became AES was called Rijndael, designed by the Belgian cryptographers Joan Daemen and Vincent Rijmen. The AES version is a restricted form of Rijndael: the original family allowed several block sizes, but AES fixes the block at 128 bits. This distinction matters when reading older papers, because a statement about Rijndael with a 256-byte-state variant is not a statement about AES.

## 2. A short history

NIST issued a call for candidate algorithms in 1997, after it became clear that DES and even Triple DES were not a satisfactory long-term standard. The process was public: anyone could submit a design, and anyone could attack one. Fifteen candidates were accepted in the first round. Cryptographers from around the world tested them, and five finalists remained in 1999: MARS, RC6, Rijndael, Serpent, and [[Twofish]]. In October 2000 NIST announced that Rijndael had been selected, praising its combination of security, performance, efficiency, and flexibility. FIPS 197 followed in 2001.

```mermaid
timeline
    title AES standardisation timeline
    1997 : NIST issues call for a DES replacement
    1998 : Fifteen candidate algorithms accepted
    1999 : Five finalists announced after public analysis
    2000 : Rijndael selected as the proposed AES
    2001 : FIPS 197 published in November
    2026 : AES remains the dominant symmetric standard
```

The public competition is historically important because it changed how block ciphers are trusted. Confidence in AES does not come from a secret design reviewed by a closed committee. It comes from decades of published cryptanalysis by independent researchers, plus the algorithm's unusually clean algebraic structure, which makes it possible to reason about it precisely.

## 3. Core parameters

The standard defines three variants. They differ only in key length, number of rounds, and the amount of key material generated. The block size and the state size never change.

| Parameter | AES-128 | AES-192 | AES-256 |
|---|---|---|---|
| Block size | 128 bits | 128 bits | 128 bits |
| Key size $N_k$ | 128 bits (4 words) | 192 bits (6 words) | 256 bits (8 words) |
| State width $N_b$ | 4 words | 4 words | 4 words |
| Number of rounds $N_r$ | 10 | 12 | 14 |
| Expanded key words | 44 | 52 | 60 |
| Round keys needed | 11 | 13 | 15 |

Here a word is 32 bits, which is four bytes. The state is the working copy of the data inside the cipher. It is a rectangle of four rows and four columns of bytes, so $N_b = 4$ means four columns. The number of columns is fixed even though the key length varies. [[AES-Key-Sizes-and-Rounds]] compares the three variants in depth and explains why the round counts were chosen.

## 4. Design philosophy

AES is a substitution-permutation network, or SPN. That phrase simply means each round applies a substitution stage, which changes byte values nonlinearly, followed by a permutation stage, which moves bytes to different positions. These two ideas correspond to the classic goals called confusion and diffusion, introduced in [[Confusion-and-Diffusion]].

Confusion makes the relationship between the key and the ciphertext complicated. In AES this job belongs mostly to [[AES-SubBytes]], which replaces every byte using a nonlinear table called an S-box. Diffusion spreads the influence of a single plaintext byte over many ciphertext bytes. In AES this job belongs to [[AES-ShiftRows]] and [[AES-MixColumns]] together.

Every byte operation in AES happens in the finite field $GF(2^8)$, the field of 256 elements. This is not an arbitrary decoration. Working in a field guarantees that multiplication by a nonzero constant is invertible, which in turn guarantees that the mixing step can be undone during decryption. [[AES-State-Matrix]] develops the arithmetic from first principles, and [[Finite-Fields]] and [[Polynomials-over-Finite-Fields]] supply the mathematical background.

> [!important]+ Why invertibility matters
>
> A block cipher must be a permutation: for every key, each distinct 128-bit plaintext maps to a distinct 128-bit ciphertext. If any round step destroyed information, two different plaintexts could collapse to the same ciphertext and decryption would be impossible. Every AES step is carefully chosen to be reversible.

## 5. The overall structure

The encryption process begins with one AddRoundKey operation, then repeats $N_r - 1$ full rounds, and ends with one final round that omits MixColumns. The initial key XOR is sometimes called round 0, even though it is not a full round.

```mermaid
flowchart TD
    P["128-bit plaintext block"] --> A["Initial AddRoundKey with round key 0"]
    A --> R["Rounds 1 through Nr minus 1"]
    R --> S1["SubBytes"]
    S1 --> S2["ShiftRows"]
    S2 --> S3["MixColumns"]
    S3 --> S4["AddRoundKey"]
    S4 --> R
    R --> F["Final round"]
    F --> F1["SubBytes"]
    F1 --> F2["ShiftRows"]
    F2 --> F3["AddRoundKey with final round key"]
    F3 --> C["128-bit ciphertext block"]
```

The loop in the diagram is conceptual. In a real implementation there is no branch back; the rounds are unrolled or iterated a fixed number of times. The important point is the order of operations and the fact that the last round is different. Omitting MixColumns in the last round does not weaken the cipher; it simply removes a step that would add no security at that point and would make the decryption schedule less tidy. [[AES-Internal-Architecture]] walks through a complete block with verified intermediate states.

### The four transformations

Each transformation has its own dedicated note. The summaries here are deliberately short.

- [[AES-SubBytes]] applies the S-box to each byte independently. The S-box is built from a multiplicative inverse in $GF(2^8)$ followed by an affine transformation. It is the only nonlinear step in AES.
- [[AES-ShiftRows]] rotates the four rows of the state by 0, 1, 2, and 3 byte positions to the left. It moves bytes between columns.
- [[AES-MixColumns]] treats each column as a polynomial and multiplies it by a fixed polynomial modulo $x^4 + 1$, using arithmetic in $GF(2^8)$. It mixes the four bytes of every column.
- [[AES-AddRoundKey]] XORs the state with a 128-bit round key produced by [[AES-Key-Expansion]]. It is simple, but it is the step that actually injects the secret key.

### Decryption

Decryption applies the inverse of each step in reverse order: AddRoundKey is its own inverse, InvShiftRows rotates right, InvSubBytes uses the inverse S-box, and InvMixColumns multiplies by the inverse matrix. The key schedule can be reused in reverse order, although generating the round keys from the last one backwards requires the inverse of the key expansion. [[AES-Internal-Architecture]] gives the full inverse flow.

## 6. Official known-answer tests

FIPS 197 Appendix B and Appendix C publish test vectors for all three key sizes. These are the first checks any implementation should pass. All three use the same 128-bit plaintext and a key whose first 16 bytes are identical, so they also demonstrate that changing the key length changes the round keys and the ciphertext.

```text
Plaintext: 32 43 f6 a8 88 5a 30 8d 31 31 98 a2 e0 37 07 34

AES-128 key: 2b 7e 15 16 28 ae d2 a6 ab f7 15 88 09 cf 4f 3c
AES-128 ciphertext: 39 25 84 1d 02 dc 09 fb dc 11 85 97 19 6a 0b 32

AES-192 key: 2b 7e 15 16 28 ae d2 a6 ab f7 15 88 09 cf 4f 3c
             4f 5c 5d 63 54 5a 7a 0e
AES-192 ciphertext: 04 cd 32 07 d3 21 95 03 41 bb ba f2 6d 13 d5 27

AES-256 key: 2b 7e 15 16 28 ae d2 a6 ab f7 15 88 09 cf 4f 3c
             4f 5c 5d 63 54 5a 7a 0e 12 34 56 78 9a bc de f0
AES-256 ciphertext: 04 30 9d c4 b3 93 61 87 bd d1 c3 e0 3e 25 f4 ef
```

> [!tip]+ Verification note
>
> These three ciphertexts were checked on 2026-11-24 with Python 3.13.12 and the `cryptography` 50.0.0 library using AES in ECB mode on this single block. ECB is used here only because it applies the raw block cipher with no mode machinery. Never use ECB to encrypt real data, because it leaks patterns, as [[ECB]] explains.

A minimal check looks like this. The comment labels the vector as a test, not a secure configuration.

```python
# Test-only code: verifies the FIPS 197 AES-128 single-block vector.
from cryptography.hazmat.primitives.ciphers import Cipher, algorithms, modes

key = bytes.fromhex("2b7e151628aed2a6abf7158809cf4f3c")
plaintext = bytes.fromhex("3243f6a8885a308d313198a2e0370734")
expected = "3925841d02dc09fbdc118597196a0b32"

encryptor = Cipher(algorithms.AES(key), modes.ECB()).encryptor()
ciphertext = encryptor.update(plaintext) + encryptor.finalize()
assert ciphertext.hex() == expected
print(ciphertext.hex())
```

The `Cipher` object binds an algorithm and a mode. Calling `encryptor()` creates a stateful object; `update()` consumes data and `finalize()` returns any buffered output and checks that the mode is complete. With ECB on exactly one block, the output is 16 bytes.

## 7. Security status

AES has been studied continuously since 1997. No attack recovers the full key from a practical amount of data for any of the three variants. The best published key-recovery results are biclique attacks that are only slightly faster than exhaustive search. For AES-128 that is still around $2^{126}$ operations, which is far outside practical reach. Reduced-round versions can be attacked, and that is expected: a cipher is designed so that the full number of rounds leaves a large margin above the best known attack.

The relevant security level is therefore tied to the key size. AES-128 offers roughly 128 bits of resistance to classical brute force, AES-192 roughly 192, and AES-256 roughly 256. A large-scale quantum computer running Grover's algorithm could search a keyspace of size $2^n$ in about $2^{n/2}$ operations, which is why AES-256 is often preferred for data that must resist future quantum adversaries. This does not make AES-128 broken today, and it does not depend on any quantum computer currently existing.

Most real-world failures involving AES are not failures of the cipher. They are failures of the things around it: reused nonces, unauthenticated modes, weak key derivation, poor randomness, or implementation side channels. [[GCM]] nonce reuse and [[Padding-Oracle-Vulnerabilities]] are two concrete examples. [[AES-GCM-Encryption-and-Decryption]] and [[AES-CBC-with-Authentication]] show how to use AES safely with a library.

## 8. Where AES is used

AES appears in an enormous range of systems because it is fast, standardised, and well understood.

- Transport Layer Security, or [[TLS]], negotiates AES-based authenticated encryption cipher suites for web traffic. Modern TLS 1.3 commonly uses AES-GCM or ChaCha20-Poly1305.
- Wi-Fi protected access, WPA2, uses AES in counter mode with a CBC-MAC construction for its data confidentiality and integrity protocol.
- Disk and file encryption tools use AES in XTS mode, described in [[XTS]], or in authenticated constructions.
- IPsec, described in [[IPsec]], uses AES-CBC and AES-GCM through the Encapsulating Security Payload.
- Password managers, messaging applications, and storage systems use AES-GCM or AES-CBC with a separate MAC.

Hardware support matters in practice. Since around 2008, most Intel and AMD processors expose the AES instruction set, often called AES-NI, which performs the expensive field operations directly in hardware. Software AES without such instructions is still fast enough for many purposes, but it is also more exposed to timing and cache side channels, discussed in [[Side-Channel-Attacks]].

## 9. Common misconceptions

One misconception is that AES has a 256-bit block size because AES-256 exists. It does not. The block is always 128 bits; only the key changes. Another is that more rounds always mean more security in a way that can be compared directly across algorithms. Round counts are specific to a design and cannot be compared between AES and, say, [[Camellia]] without analysing each construction.

A third misconception is that AES alone protects data. A block cipher is a primitive. It becomes a secure encryption scheme only when placed in a correct mode with correct nonce handling and, for almost all applications, authentication. [[Authenticated-Encryption]] explains why confidentiality without integrity is rarely enough.

Finally, AES is not a hash function and not a key exchange. It cannot by itself solve the problem of two parties agreeing on a shared secret over an insecure channel. That problem belongs to [[Diffie-Hellman-Key-Exchange]] and [[Key-Agreement]].

## 10. The AES finalists

Understanding the alternatives helps explain why AES looks the way it does.

| Candidate | Structure | Block | Key sizes | Outcome |
|---|---|---|---|---|
| MARS | Complex Feistel with multiple layers | 128 | 128 to 448 | Not selected |
| RC6 | Feistel with multiplication and rotation | 128 | 128 to 256 | Not selected |
| Rijndael | Substitution-permutation network | 128 | 128 to 256 | Selected as AES |
| Serpent | Substitution-permutation network, very conservative | 128 | 128 to 256 | Not selected |
| Twofish | Feistel with key-dependent S-boxes | 128 | 128 to 256 | Not selected |

Rijndael was praised for its simplicity, efficiency, and clean algebraic structure. Serpent was considered more conservative but slower. Twofish, described in [[Twofish]], was flexible and unpatented. The selection was not a claim that the other finalists were insecure; all four were strong designs. It was a judgement about the best overall balance.

NIST published the finalists' designs and the analysis they received. That openness is one reason confidence in AES is high: anyone can check the reasoning and continue the analysis, which people have done for more than two decades.

## 11. Standards and implementation landscape

FIPS 197 defines the cipher itself. The modes of operation that turn it into an encryption scheme are standardised separately in the NIST SP 800-38 series. SP 800-38A covers modes such as [[CBC]] and [[CTR]], SP 800-38D covers [[GCM]], and SP 800-38E covers [[XTS]] for storage. ISO/IEC 18033-3 includes AES among approved block ciphers.

Software implementations appear in OpenSSL, the Python `cryptography` package, Java's javax.crypto, Go's standard library, and many embedded libraries. Hardware support is widespread: Intel and AMD processors provide AES-NI instructions, ARM processors provide the ARMv8 cryptographic extension, and dedicated accelerators exist in network devices and smart cards.

The existence of hardware support changes the security picture in a useful way. A hardware S-box does not use a data-dependent memory lookup, so the classic cache-timing attack on table-based AES disappears. This is one reason hardware-backed AES is preferred where available. When hardware is absent, ChaCha20, described in [[ChaCha20]], is often a better choice than a software AES implementation because its operations are constant-time by construction.

## 12. Summary and learning path

AES is a byte-oriented substitution-permutation network with a 128-bit block, key sizes of 128, 192, and 256 bits, and 10, 12, and 14 rounds. Its four round operations are SubBytes, ShiftRows, MixColumns, and AddRoundKey. It is invertible, heavily analysed, and ubiquitous.

The natural reading order from here is [[AES-Internal-Architecture]] for the full data flow, then [[AES-State-Matrix]] for the representation and field arithmetic, then one note per transformation, and finally [[AES-Key-Expansion]]. The two implementation notes at the end of this module show how to use AES safely in real programs.

## References

- National Institute of Standards and Technology. FIPS 197: Advanced Encryption Standard. November 2001. https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.197.pdf. Accessed 2026-11-24.
- Daemen, Joan and Rijmen, Vincent. AES Proposal: Rijndael. 1999. https://csrc.nist.gov/CSRC/media/Projects/Cryptographic-Standards-and-Guidelines/documents/aes-development/Rijndael-ammended.pdf. Accessed 2026-11-24.
- National Institute of Standards and Technology. SP 800-38A: Recommendation for Block Cipher Modes of Operation. December 2001. https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-38a.pdf. Accessed 2026-11-24.
- National Institute of Standards and Technology. SP 800-38D: Recommendation for Block Cipher Modes of Operation, Galois Counter Mode and GMAC. November 2007. https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-38d.pdf. Accessed 2026-11-24.
- Python Cryptographic Authority. Python cryptography documentation, symmetric encryption. Current. https://cryptography.io/en/latest/hazmat/primitives/symmetric-encryption/. Accessed 2026-11-24.
- Schneier, Bruce. Applied Cryptography. Second Edition. John Wiley and Sons, 1996. Standard reference for the AES selection context and block cipher design principles. Accessed 2026-11-24.
- Bogdanov, Andrey et al. Biclique Cryptanalysis of the Full AES. ASIACRYPT 2011. https://eprint.iacr.org/2011/449. Accessed 2026-11-24.
- NIST. Cryptographic Standards and Guidelines project page. Current. https://csrc.nist.gov/projects/cryptographic-standards-and-guidelines. Accessed 2026-11-24.
