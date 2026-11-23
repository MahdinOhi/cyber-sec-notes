---
title: Twofish
aliases:
  - Twofish cipher
tags:
  - cryptography
  - symmetric
  - block-cipher
  - feistel
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Twofish

> [!info]+ Key idea
>
> Twofish is a 128-bit block cipher with 128, 192, or 256-bit keys and 16 Feistel rounds. It was an AES finalist and a successor to [[Blowfish]]. Its distinctive features are key-dependent S-boxes, a pseudo-Hadamard transform, and an MDS matrix that gives strong diffusion. It is unpatented and still appears in OpenPGP.

## 1. Background

Twofish was submitted to the NIST AES competition in 1998 by a team led by Bruce Schneier and including John Kelsey, Doug Whiting, David Wagner, Chris Hall, and Niels Ferguson. It was one of the five finalists alongside MARS, RC6, Rijndael, and Serpent. Rijndael was selected and became [[Advanced-Encryption-Standard]].

The design draws on several earlier ideas. It inherits key-dependent S-boxes and the overall goal from Blowfish, the pseudo-Hadamard transform from the SAFER family of ciphers, and byte-mixing concepts from the Square cipher. Its name reflects both the two-byte S-box construction ideas in the design and its relationship to Blowfish.

Twofish was not patented, and the reference implementation was released into the public domain. This makes it freely usable without licensing concerns, a property it shares with Blowfish and that helped its adoption in OpenPGP and various libraries.

## 2. Parameters

| Property | Value |
|---|---|
| Block size | 128 bits |
| Key sizes | 128, 192, or 256 bits |
| Structure | Feistel network with key-dependent S-boxes |
| Rounds | 16 |
| Key schedule | Complex, uses a Reed-Solomon-like code and MDS matrix |
| License | Public domain reference implementation |

The 128-bit block fixes the main weakness of Blowfish. With a 128-bit block, the birthday bound sits around $2^{64}$ blocks, which is far beyond any realistic amount of data encrypted under a single key. See [[Birthday-Bound]] for the underlying calculation.

## 3. Overall structure

Twofish encrypts a 128-bit block as two 64-bit halves and runs 16 Feistel rounds. Before the first round and after the last, the two halves are XORed with four 32-bit subkeys, a technique called key whitening. Whitening makes the first and last round outputs depend directly on key material.

```mermaid
flowchart TD
    P["128-bit plaintext"] --> W["Input whitening with four subkeys"]
    W --> RND["16 Feistel rounds"]
    RND --> G["Apply g function to each half"]
    G --> MDS["S-box lookup and MDS multiplication"]
    MDS --> PHT["Pseudo-Hadamard transform"]
    PHT --> K["Add round subkeys and rotate"]
    K --> XOR["XOR result into the opposite half"]
    XOR --> RND
    RND --> OW["Output whitening with four subkeys"]
    OW --> C["128-bit ciphertext"]
```

Decryption uses the same network with the round subkeys applied in reverse order, which is the standard Feistel trick described in [[Feistel-Networks]].

## 4. The round function

The nonlinear core of Twofish is the function $g$. It takes a 32-bit word and does the following.

1. Split the word into four bytes.
2. Replace each byte using one of four key-dependent 8-bit S-boxes.
3. Treat the four resulting bytes as a vector over $GF(2^8)$ and multiply by a 4 by 4 MDS matrix.

The result is a 32-bit word. The MDS matrix is maximum distance separable, meaning it has the best possible diffusion for its dimensions: changing one input byte changes all four output bytes. Its branch number is 5, the same desirable value as the AES MixColumns matrix in [[AES-MixColumns]].

The field used by the Twofish MDS matrix is $GF(2^8)$ with reduction polynomial $x^8 + x^6 + x^5 + x^3 + 1$, which is different from the polynomial used by AES. This matters when comparing implementations; the two ciphers cannot share field arithmetic code directly.

The outputs of the two $g$ calls in a round are combined with 32-bit addition, a pseudo-Hadamard transform, round-key addition, and a one-bit rotation before being XORed into the opposite half. The pseudo-Hadamard transform, or PHT, maps a pair $(a, b)$ to $(a + b,\ a + 2b)$ modulo $2^{32}$. It is a simple, fast mixing operation that spreads changes between the two halves.

### Key-dependent S-boxes

Twofish builds four 8-bit S-boxes from part of the key. The key is conceptually split in two: one half supplies the round subkeys, while the other half is used to construct the S-boxes. This is why the key schedule is described as complex; the S-boxes are not fixed tables but are derived from key material using a construction involving a 4 by 4 matrix over $GF(2^8)$ and a Reed-Solomon-like encoding.

Key-dependent S-boxes frustrate precomputation attacks because an attacker cannot build a fixed table of S-box behaviour before knowing the key. The cost is a slower key setup than AES, though still much faster than Blowfish's 521 encryptions.

### Educational illustration of the PHT

This small snippet shows the pseudo-Hadamard transform. It is teaching code, not a Twofish implementation.

```python
# EDUCATIONAL ONLY - illustrates the Twofish pseudo-Hadamard transform.
MASK = 0xFFFFFFFF

def pht(a, b):
    """Mix two 32-bit words as (a + b, a + 2b) modulo 2^32."""
    return ((a + b) & MASK, (a + 2 * b) & MASK)

a, b = 0x12345678, 0x9ABCDEF0
mixed = pht(a, b)
print(f"{mixed[0]:08x} {mixed[1]:08x}")
```

The transform is invertible because 2 is odd modulo $2^{32}$ and therefore has a modular inverse. Invertibility is needed for decryption, although Feistel networks do not strictly require the round function to be invertible because the XOR structure handles reversal.

## 5. The key schedule

Twofish accepts a 128, 192, or 256-bit key. The schedule derives 40 32-bit round subkeys and the four key-dependent S-boxes. It uses a Reed-Solomon code over $GF(2^8)$ to derive the S-box material and an MDS matrix to mix the key bytes. The design goal was to make every subkey and every S-box entry depend on every key bit.

Whiting et al. published an efficient implementation technique that trades precomputation time for memory. An implementation can precompute tables of subkeys and S-box entries to roughly double throughput, at the cost of additional RAM. This flexibility was one of the design goals: Twofish can be tuned for smart cards with little memory or for high-speed servers.

## 6. Security

No practical attack breaks the full 16-round Twofish. The best published results target reduced-round versions.

- In 1999, Niels Ferguson described an impossible differential attack on 6 of the 16 rounds of the 256-bit key version.
- Around 2000, Moriai and Yin reported a truncated differential distinguisher for the full cipher requiring roughly $2^{51}$ chosen plaintexts, which corresponds to about 32 petabytes of data. This is a distinguisher and a hypothetical characteristic, not a key-recovery attack that threatens real use.
- Bruce Schneier responded in 2005 that Twofish was not remotely broken and that no extensions to these results had appeared.

The design has a substantial margin, and two decades of analysis have not changed that. Its security is generally considered comparable to AES.

## 7. Cryptanalysis context

Twofish's Feistel structure means its round function need not be invertible, which gave the designers more freedom than AES had. The use of key-dependent S-boxes means that differential characteristics cannot be precomputed without the key, a property sometimes called a countermeasure against known attacks.

The MDS matrix and the PHT provide diffusion across both bytes and halves. Combined with 16 rounds, this gives rapid avalanche: a single flipped plaintext bit affects essentially every output bit after a few rounds.

## 8. Performance and adoption

When Twofish was introduced, it was slightly slower than Rijndael for 128-bit keys and somewhat faster for 256-bit keys. That comparison changed after 2008, when Intel and AMD processors began shipping AES-NI hardware instructions. Rijndael implementations using AES-NI became orders of magnitude faster than software Twofish. Hardware support is a major reason AES dominates today, and it is not a statement about the mathematical strength of either cipher.

Twofish is included in OpenPGP, as documented in RFC 9580, and appears in libraries such as Crypto++, GnuTLS, and OpenSSL in some configurations. It is a reasonable choice when a non-AES, unpatented, 128-bit block cipher is required, though AES remains the default recommendation.

## 9. Twofish compared with AES and Blowfish

| Property | Blowfish | Twofish | AES |
|---|---|---|---|
| Block size | 64 bits | 128 bits | 128 bits |
| Key sizes | 32 to 448 bits | 128, 192, 256 bits | 128, 192, 256 bits |
| Structure | Feistel | Feistel | Substitution-permutation network |
| Rounds | 16 | 16 | 10, 12, 14 |
| S-boxes | Key-dependent | Key-dependent | Fixed |
| Hardware acceleration | No | No | Widely available as AES-NI |
| Standardisation | None | AES finalist | FIPS 197 |

The choice between Twofish and AES in practice usually comes down to hardware support and ecosystem rather than security. Both are well analysed.

## 10. Design goals and trade-offs

Twofish was designed with flexibility as an explicit goal. The designers wanted a cipher that could be implemented efficiently across very different platforms: smart cards with a few hundred bytes of RAM, embedded controllers, high-speed network devices, and desktop processors. The specification therefore permits several trade-offs.

An implementation can compute subkeys and S-boxes on the fly to save memory, or precompute them to roughly double throughput at the cost of extra RAM. The key schedule can be run fully at setup time or interleaved with encryption. These choices do not change the cipher's output; they only change the resource profile.

The key is treated in two parts. One part generates the round subkeys, while the other is encoded into the four S-boxes using a construction based on a matrix over $GF(2^8)$ and a Reed-Solomon-like code. This split is a deliberate evolution of Blowfish's fully key-dependent S-boxes, but with a faster schedule.

Input and output whitening are inherited from ideas in earlier designs such as DES-X. XORing four subkeys with the block before the first round and after the last ensures that an attacker cannot control the input to the first round function or observe the output of the last one directly.

## 11. The cryptanalysis timeline in context

Twofish's security has been examined since its submission in 1998. The 1999 impossible differential result attacks six rounds of the 256-bit version. The 2000 truncated differential work describes a distinguisher for the full cipher that needs roughly $2^{51}$ chosen plaintexts, which is about 32 petabytes of data, and it does not recover the key. Schneier's 2005 response noted that no extensions to those results had appeared.

This pattern is normal for a strong block cipher. Reduced-round variants fall first, and full-round results usually remain distinguishers with impractical data requirements rather than key recovery. A cipher is considered healthy when the gap between the best attack and the full design stays large over many years. Twofish has maintained that gap.

## 12. Common misconceptions

- Twofish was an AES finalist but was not selected. Rijndael was.
- Twofish is not simply Blowfish with a larger block. The round function, key schedule, and diffusion layer are substantially different designs.
- The key-dependent S-boxes do not make Twofish unanalysable. They are part of a public, specified algorithm that has been studied for decades.
- Lack of AES-NI support does not mean Twofish is insecure. It means AES is usually faster on commodity hardware.

## 13. Summary

Twofish is a public-domain 128-bit block cipher with 128, 192, and 256-bit keys and 16 Feistel rounds. It uses key-dependent S-boxes, an MDS matrix over $GF(2^8)$ with polynomial $x^8 + x^6 + x^5 + x^3 + 1$, and a pseudo-Hadamard transform. It was an AES finalist and remains a respected design with no practical attack on the full cipher, though AES hardware support makes it the more common deployment choice.

## References

- Schneier, Bruce, Kelsey, John, Whiting, Doug, Wagner, David, Hall, Chris, and Ferguson, Niels. Twofish: A 128-Bit Block Cipher. June 1998. https://www.schneier.com/wp-content/uploads/2016/02/paper-twofish-paper.pdf. Accessed 2026-11-24.
- Schneier, Bruce. Twofish project page with specification and reference code. Current. https://www.schneier.com/twofish.html. Accessed 2026-11-24.
- Moriai, Shiho and Yin, Yiqun Lisa. Cryptanalysis of Twofish II. IEICE Technical Report, 2000. http://www.schneier.com/twofish-analysis-shiho.pdf. Accessed 2026-11-24.
- Ferguson, Niels. Impossible Differentials in Twofish. Twofish Technical Report 5, October 1999. https://www.schneier.com/paper-twofish-impossible.html. Accessed 2026-11-24.
- Huigens, Daniel and Winter, Paul and Niibe, Yutaka. RFC 9580: OpenPGP. IETF, July 2024. https://www.rfc-editor.org/rfc/rfc9580. Accessed 2026-11-24.
- Schneier, Bruce. Twofish Cryptanalysis Rumors. Schneier on Security blog, November 2005. https://www.schneier.com/blog/archives/2005/11/twofish_cryptan.html. Accessed 2026-11-24.
