---
title: Blowfish
aliases:
  - Blowfish cipher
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

# Blowfish

> [!info]+ Key idea
>
> Blowfish is a 1993 Feistel block cipher with a 64-bit block, keys from 32 to 448 bits, and a key schedule that builds its S-boxes by encrypting repeatedly. It was influential because it was fast, patent-free, and publicly available, but its 64-bit block makes it unsuitable for large amounts of data today. [[Twofish]] is its modern successor.

## 1. Background

Blowfish was designed by Bruce Schneier in 1993 and published at the Cambridge Security Workshop on Fast Software Encryption. At the time, many strong ciphers were patented, proprietary, or restricted by export controls. Schneier placed Blowfish in the public domain and stated that it would remain unpatented in all countries. That decision helped it appear in a wide range of software.

The design goal was a general-purpose replacement for DES that was compact, fast in software, and free of legal restrictions. Blowfish achieves this with a 64-bit block, a variable-length key, and a 16-round [[Feistel-Networks]] structure. It was one of the first secure block ciphers that anyone could use without a licence.

Its most famous secondary legacy is bcrypt, the password-hashing function that deliberately exploits Blowfish's slow key setup. [[bcrypt]] is still widely used for password storage.

## 2. Parameters

| Property | Value |
|---|---|
| Block size | 64 bits, two 32-bit halves |
| Key size | 32 to 448 bits |
| Structure | Feistel network |
| Rounds | 16 |
| Subkeys | 18 P-array words plus four S-boxes of 256 32-bit words |
| Key schedule | Approximately 521 block encryptions |
| Public domain | Yes |

The key-size range of 32 to 448 bits comes from the original paper. The reference implementation uses keys up to 576 bits, which is longer than the P-array, so some implementations accept that too. The common limit quoted in the literature is 448 bits.

## 3. Structure

Like all Feistel ciphers, Blowfish splits the 64-bit block into a left half $L$ and a right half $R$, each 32 bits. Each round does four things:

1. XOR $L$ with a subkey from the P-array.
2. Compute $F(L)$, a nonlinear function.
3. XOR the result with $R$.
4. Swap $L$ and $R$.

After the sixteenth round, the final swap is undone, and the two halves are XORed with the last two P-array entries. This final whitening step means the plaintext and ciphertext both pass through key material directly.

```mermaid
flowchart TD
    P["64-bit block split into L and R"] --> RND["Round: XOR L with P-array word"]
    RND --> F["Compute F of the XORed L"]
    F --> X["XOR result with R"]
    X --> SW["Swap L and R"]
    SW --> RND
    RND --> FIN["After 16 rounds, undo final swap"]
    FIN --> W["XOR halves with the last two P-array words"]
    W --> C["64-bit ciphertext"]
```

Because it is a Feistel network, decryption uses the same round structure with the P-array entries consumed in reverse order. The F function does not need to be invertible, which gave the designer freedom to make it strongly nonlinear.

## 4. The F function

The P-array holds 18 words of 32 bits each, written $P_1$ through $P_{18}$. The four S-boxes each hold 256 words of 32 bits, written $S_0$ through $S_3$. Both arrays are key-dependent, which is the unusual feature of Blowfish.

F takes a 32-bit input and splits it into four bytes $a$, $b$, $c$, and $d$. It uses those bytes as indices into the four S-boxes and combines the results:

$$
F(x) = ((S_0[a] + S_1[b]) \bmod 2^{32} \oplus S_2[c]) + S_3[d] \pmod{2^{32}}
$$

Addition is ordinary 32-bit modular addition, and the single XOR is between the sum of the first two S-box outputs and the third. The final addition uses the fourth S-box.

Because each S-box is key-dependent, an attacker cannot precompute the F function. The cost is that changing the key is expensive.

### Educational code for F and a round

This snippet illustrates the F function and one Feistel round. It is teaching code, not a complete Blowfish implementation.

```python
# EDUCATIONAL ONLY - illustrates the Blowfish F function and one round.
MASK = 0xFFFFFFFF

def f_function(x, sboxes):
    a = (x >> 24) & 0xFF
    b = (x >> 16) & 0xFF
    c = (x >> 8) & 0xFF
    d = x & 0xFF
    value = (sboxes[0][a] + sboxes[1][b]) & MASK
    value ^= sboxes[2][c]
    return (value + sboxes[3][d]) & MASK


def feistel_round(left, right, p_word, sboxes):
    left ^= p_word
    right ^= f_function(left, sboxes)
    return right, left      # swap halves


# A tiny illustrative S-box set. Real values come from the key schedule.
sboxes = [[(i * 2654435761) & MASK for i in range(256)] for _ in range(4)]
l, r = 0x12345678, 0x9ABCDEF0
l, r = feistel_round(l, r, 0xA5A5A5A5, sboxes)
print(f"{l:08x} {r:08x}")
```

The constants in the illustrative S-box set are arbitrary and exist only to make the snippet runnable. Real Blowfish S-boxes are generated from the key. The `feistel_round` function returns `(right, left)` to perform the swap described above.

## 5. The key schedule

The key schedule is the most distinctive part of Blowfish.

1. Initialise the P-array and the four S-boxes with the hexadecimal digits of $\pi$, a "nothing up my sleeve" constant chosen because its digits appear random and are publicly verifiable.
2. XOR the 32-bit words of the key into the P-array, cycling the key if necessary.
3. Encrypt the all-zero 64-bit block with the algorithm as it now stands.
4. Replace $P_1$ and $P_2$ with the two 32-bit halves of the result.
5. Encrypt the new result and replace $P_3$ and $P_4$, continuing until all 18 P-array words are replaced.
6. Continue encrypting to replace all 1024 S-box entries.

In total, the algorithm encrypts 521 blocks to fill the arrays, processing roughly 4 KB of data. This is slow compared with the key schedules of AES or Twofish. Applications that set up a key once and encrypt a lot of data do not notice, but applications that change keys frequently do.

The slow schedule is a feature in bcrypt. By repeating the setup many times, bcrypt makes password guessing expensive. See [[Password-Hashing]] for the general idea and [[Work-Factors]] for how the cost is tuned.

## 6. Security

The full 16-round Blowfish has no practical key-recovery attack. Published results target reduced variants: four rounds are susceptible to a second-order differential attack, and for certain weak keys 14 rounds can be distinguished from a random permutation. These results do not break the standard 16-round cipher with a good key.

The more serious practical limitation is the 64-bit block size. Any block cipher with a block of $b$ bits begins to show collisions after roughly $2^{b/2}$ blocks have been encrypted under one key. For $b = 64$, that is $2^{32}$ blocks, or about 32 GB of data with 8-byte blocks. The SWEET32 attack of 2016 showed how such collisions can be exploited against protocols such as TLS and OpenVPN that use 64-bit block ciphers in CBC mode. GnuPG recommends not using Blowfish for files larger than 4 GB.

This is a birthday-bound issue, not a flaw in Blowfish's round function. It applies to DES, 3DES, and any other 64-bit block cipher. [[Birthday-Bound]] explains the mathematics, and [[CBC]] explains why the mode makes the collisions exploitable.

Another consideration is weak keys. A class of reflectively weak keys has been identified for which a reduced-round version can be attacked. Choosing keys randomly through a cryptographically secure generator avoids these special cases.

## 7. Blowfish versus Twofish

[[Twofish]] was designed by an extended team including Schneier as a candidate for the AES standard. It fixes the main limitations of Blowfish:

- It uses a 128-bit block, eliminating the birthday-bound problem for realistic data volumes.
- It supports 128, 192, and 256-bit keys, matching the AES key sizes.
- It has a faster key schedule.
- It uses key-dependent S-boxes like Blowfish but adds an MDS matrix and a more elaborate Feistel round.

Twofish was an AES finalist but was not selected; Rijndael became AES. Both ciphers are unpatented. Schneier has recommended migrating from Blowfish to Twofish where a block cipher is needed.

| Property | Blowfish | Twofish |
|---|---|---|
| Block size | 64 bits | 128 bits |
| Key size | 32 to 448 bits | 128, 192, 256 bits |
| Rounds | 16 | 16 |
| Structure | Feistel | Feistel with key-dependent S-boxes and MDS |
| Key setup | Slow, about 521 encryptions | Much faster |
| Practical data limit | About 32 GB per key | Large, due to 128-bit block |

## 8. Where Blowfish still appears

Blowfish remains in legacy systems, some VPN products, and older file-encryption tools. Its presence in bcrypt means the design is still relevant to password storage even where it is no longer used for bulk encryption. Some libraries expose Blowfish for compatibility, but modern applications should prefer AES or ChaCha20.

If a protocol offers a Blowfish cipher suite, the safe choice is normally to negotiate AES instead. A 64-bit block cipher should not be used to protect large or long-lived data streams.

## 9. Design rationale

Blowfish was created at a time when DES was ageing and most strong alternatives were encumbered by patents. The design choices reflect that context. A 64-bit block matched DES and kept the implementation small. A variable-length key allowed users to choose their own security margin. The S-boxes were made key-dependent so that an attacker could not precompute a fixed description of the F function.

The key schedule initialises its tables from the hexadecimal digits of $\pi$. This is a "nothing up my sleeve" value: a public constant with no apparent pattern that nobody could have chosen to hide a weakness. The same idea appears in many later designs, including the constants of [[ChaCha20]].

The F function is not invertible, which is acceptable because Blowfish is a Feistel cipher. That freedom let the designer use addition and XOR in a combination that is difficult to approximate linearly while remaining cheap in software.

## 10. bcrypt and the legacy of slow key setup

Blowfish's expensive key schedule is normally a drawback, but bcrypt turns it into a feature. bcrypt derives from a modified Blowfish key setup called EksBlowfish, which repeats the setup many times according to a cost parameter. Raising the cost by one doubles the work. This makes password guessing expensive while keeping legitimate logins tolerable.

bcrypt is still a reasonable choice for password hashing, though Argon2id is preferred in new systems because it also resists GPU and ASIC attacks through memory hardness. See [[bcrypt]], [[Argon2id]], and [[Work-Factors]] for the comparison.

The practical data limit from the 64-bit block deserves emphasis. A birthday collision becomes likely after about $2^{32}$ blocks, which is 32 GB with 8-byte blocks. GnuPG recommends keeping individual Blowfish-encrypted files under 4 GB. For a long-lived VPN tunnel carrying gigabytes per day, the limit can be reached quickly, which is exactly the scenario SWEET32 exploited.

## 11. Common misconceptions

- Blowfish is not AES, and it was never an AES finalist. Twofish was.
- The 448-bit key does not make Blowfish stronger than AES-256 in any meaningful way, because the 64-bit block dominates the practical security for bulk data.
- Blowfish is not broken mathematically, but it is deprecated for large data because of its block size.
- bcrypt is not the same as Blowfish encryption. It is a password-hashing function derived from Blowfish's key schedule.

## 12. Summary

Blowfish is a 1993 Feistel cipher with a 64-bit block, 16 rounds, variable keys, and S-boxes derived from the key through a slow schedule based on $\pi$. It was influential and remains important through bcrypt, but its 64-bit block makes it unsuitable for encrypting large amounts of data. [[Twofish]] is its direct successor and a better choice where a non-AES block cipher is wanted.

## References

- Schneier, Bruce. Description of a New Variable-Length Key, 64-Bit Block Cipher, Blowfish. Fast Software Encryption, Cambridge Security Workshop Proceedings, Springer-Verlag, 1994, pages 191 to 204. https://www.schneier.com/paper-blowfish-fse.html. Accessed 2026-11-24.
- Shirey, Robert. RFC 4949: Internet Security Glossary, Version 2. IETF, August 2007. https://www.rfc-editor.org/rfc/rfc4949. Accessed 2026-11-24.
- Bhargavan, Karthikeyan and Leurent, Gaetan. On the Practical In-Security of 64-bit Block Ciphers, SWEET32. ACM CCS 2016. https://sweet32.info/. Accessed 2026-11-24.
- Vaudenay, Serge. On the Weak Keys of Blowfish. Fast Software Encryption 1996. https://link.springer.com/chapter/10.1007/3-540-60883-4_4. Accessed 2026-11-24.
- Rijmen, Vincent. Cryptanalysis and Design of Iterated Block Ciphers. PhD Thesis, KU Leuven, 1997. Accessed 2026-11-24.
- GnuPG Frequently Asked Questions, recommended ciphers and file size limits. Current. https://gnupg.org/faq/gnupg-faq.html. Accessed 2026-11-24.
