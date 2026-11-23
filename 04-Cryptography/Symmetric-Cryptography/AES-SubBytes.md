---
title: AES SubBytes
aliases:
  - AES S-box
  - AES substitution
tags:
  - cryptography
  - symmetric
  - aes
  - s-box
type: algorithm
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# AES SubBytes

> [!info]+ Key idea
>
> SubBytes replaces every byte of the state with another byte looked up in the AES S-box. That table is not random: each output is the multiplicative inverse of the input in $GF(2^8)$, followed by a simple affine transformation. This construction gives AES its nonlinearity, and it is reversible, which is what makes decryption possible.

## 1. What the transformation does

SubBytes is applied once in every AES round, including the final round. It operates on each byte independently. If the byte at row $r$ and column $c$ of the state is $a$, it is replaced by $S(a)$, where $S$ is a fixed 256-entry table called the S-box, short for substitution box.

Nothing moves during this step. Row 0 stays row 0, column 2 stays column 2, and only the values change. The transformation is a byte-wise substitution, which is the classic source of confusion in a block cipher, as discussed in [[Confusion-and-Diffusion]].

Because the same table is used for every byte and every round, SubBytes is cheap. Because the table is nonlinear, it is the only step in AES that prevents the whole cipher from being described by a system of linear equations. Without it, AES would collapse to trivial linear algebra.

## 2. The S-box table

The complete AES S-box is printed below. The leftmost column gives the high nibble of the input byte, and the top row gives the low nibble. For example, input `53` means row `5`, column `3`, giving output `ed`.

```text
     0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f
00: 63 7c 77 7b f2 6b 6f c5 30 01 67 2b fe d7 ab 76
01: ca 82 c9 7d fa 59 47 f0 ad d4 a2 af 9c a4 72 c0
02: b7 fd 93 26 36 3f f7 cc 34 a5 e5 f1 71 d8 31 15
03: 04 c7 23 c3 18 96 05 9a 07 12 80 e2 eb 27 b2 75
04: 09 83 2c 1a 1b 6e 5a a0 52 3b d6 b3 29 e3 2f 84
05: 53 d1 00 ed 20 fc b1 5b 6a cb be 39 4a 4c 58 cf
06: d0 ef aa fb 43 4d 33 85 45 f9 02 7f 50 3c 9f a8
07: 51 a3 40 8f 92 9d 38 f5 bc b6 da 21 10 ff f3 d2
08: cd 0c 13 ec 5f 97 44 17 c4 a7 7e 3d 64 5d 19 73
09: 60 81 4f dc 22 2a 90 88 46 ee b8 14 de 5e 0b db
0a: e0 32 3a 0a 49 06 24 5c c2 d3 ac 62 91 95 e4 79
0b: e7 c8 37 6d 8d d5 4e a9 6c 56 f4 ea 65 7a ae 08
0c: ba 78 25 2e 1c a6 b4 c6 e8 dd 74 1f 4b bd 8b 8a
0d: 70 3e b5 66 48 03 f6 0e 61 35 57 b9 86 c1 1d 9e
0e: e1 f8 98 11 69 d9 8e 94 9b 1e 87 e9 ce 55 28 df
0f: 8c a1 89 0d bf e6 42 68 41 99 2d 0f b0 54 bb 16
```

Three useful spot checks: $S(00) = 63$, $S(53) = ed$, and $S(ff) = 16$. These were regenerated from the construction below and match FIPS 197.

The table is a permutation of the 256 byte values. No two inputs give the same output, so the substitution can be undone. That property is essential, and it follows from the two mathematical steps used to build the table.

## 3. Step one: multiplicative inversion

The first part of the construction takes the multiplicative inverse of the input byte in $GF(2^8)$. If the input is $a$, compute:

$$
b = a^{-1} \quad \text{with} \quad 0^{-1} \text{ defined as } 0
$$

The field and its modulus $x^8 + x^4 + x^3 + x + 1$ are explained in [[AES-State-Matrix]]. The inverse exists for every nonzero byte because the field's nonzero elements form a multiplicative group of order 255. The zero byte has no inverse, so the designers defined it to map to itself. This convention is harmless and avoids a special error case in hardware.

Inversion alone is a highly nonlinear operation. If we wrote $y = x^{-1}$ over the field, then a small change in $x$ would usually cause a large and irregular change in $y$. However, inversion by itself has weaknesses. In particular, it has a simple algebraic representation, and it maps 0 to 0 and 1 to 1, giving fixed points that a designer may want to avoid. A second step fixes these issues.

## 4. Step two: the affine transformation

The second part applies an affine transformation to the bits of $b$. An affine transformation is a linear operation followed by adding a constant. Here addition is XOR. FIPS 197 defines it bit by bit as:

$$
s_i = b_i \oplus b_{i+4} \oplus b_{i+5} \oplus b_{i+6} \oplus b_{i+7} \oplus c_i
$$

for $0 \le i < 8$, where all subscripts are taken modulo 8 and $c$ is the byte 0x63, or binary 01100011. The bit $b_0$ is the least significant bit.

The same transformation can be written more compactly using 8-bit rotations:

$$
S(a) = b \oplus \operatorname{rotl}(b,1) \oplus \operatorname{rotl}(b,2) \oplus \operatorname{rotl}(b,3) \oplus \operatorname{rotl}(b,4) \oplus \texttt{0x63}
$$

where $\operatorname{rotl}(b,k)$ rotates the byte left by $k$ bit positions. This form is the one used in the educational code later in this note, and it is easier to implement correctly than the indexed formula.

Adding the constant 0x63 is what removes the fixed points of inversion. With this constant, $S(00) = 63$ rather than 00, and $S(ff) = 16$ rather than ff.

> [!important]+ Why both steps are needed
>
> Inversion supplies strong nonlinearity but has simple algebraic structure and fixed points. The affine transform is linear and would be useless alone, but combined with inversion it produces a table with good resistance to differential and linear cryptanalysis. The combination of a nonlinear layer and a linear mixing layer is a recurring theme in symmetric design.

## 5. Worked example: from 0x53 to 0xed

FIPS 197 uses input 0x53 as its example. Follow the two steps.

### Inversion

The multiplicative inverse of 0x53 in $GF(2^8)$ is 0xca. We can confirm this by multiplying them with the field arithmetic from [[AES-State-Matrix]]; the result is 1.

### Affine transformation

Write $b = \texttt{0xca} = 11001010_2$. Its bits from most significant to least are:

```text
b7 b6 b5 b4 b3 b2 b1 b0
1  1  0  0  1  0  1  0
```

The constant $c = \texttt{0x63} = 01100011_2$, so $c_7=0$, $c_6=1$, $c_5=1$, $c_4=0$, $c_3=0$, $c_2=0$, $c_1=1$, $c_0=1$. Applying the formula bit by bit:

```text
s0 = b0 ^ b4 ^ b5 ^ b6 ^ b7 ^ c0 = 0 ^ 0 ^ 0 ^ 1 ^ 1 ^ 1 = 1
s1 = b1 ^ b5 ^ b6 ^ b7 ^ b0 ^ c1 = 1 ^ 0 ^ 1 ^ 1 ^ 0 ^ 1 = 0
s2 = b2 ^ b6 ^ b7 ^ b0 ^ b1 ^ c2 = 0 ^ 1 ^ 1 ^ 0 ^ 1 ^ 0 = 1
s3 = b3 ^ b7 ^ b0 ^ b1 ^ b2 ^ c3 = 1 ^ 1 ^ 0 ^ 1 ^ 0 ^ 0 = 1
s4 = b4 ^ b0 ^ b1 ^ b2 ^ b3 ^ c4 = 0 ^ 0 ^ 1 ^ 0 ^ 1 ^ 0 = 0
s5 = b5 ^ b1 ^ b2 ^ b3 ^ b4 ^ c5 = 0 ^ 1 ^ 0 ^ 1 ^ 0 ^ 1 = 1
s6 = b6 ^ b2 ^ b3 ^ b4 ^ b5 ^ c6 = 1 ^ 0 ^ 1 ^ 0 ^ 0 ^ 1 = 1
s7 = b7 ^ b3 ^ b4 ^ b5 ^ b6 ^ c7 = 1 ^ 1 ^ 0 ^ 0 ^ 1 ^ 0 = 1
```

Reading the bits from $s_7$ down to $s_0$ gives 11101101, which is 0xed. Therefore:

$$
S(\texttt{0x53}) = \texttt{0xed}
$$

This matches the S-box table and the FIPS 197 example. The cross-check using rotations gives the same result:

```text
0xca XOR rotl1(0xca) XOR rotl2(0xca) XOR rotl3(0xca) XOR rotl4(0xca) XOR 0x63
= 0xca XOR 0x95 XOR 0x2b XOR 0x56 XOR 0xac XOR 0x63
= 0xed
```

## 6. The inverse S-box

Decryption needs to recover $a$ from $S(a)$. Because the S-box is a permutation, an inverse table exists. The inverse operation conceptually reverses the two construction steps: first undo the affine transformation, then take the multiplicative inverse in $GF(2^8)$.

A simple and safe way to build the inverse table is to invert the forward table directly: for each index $i$, set `inv[S[i]] = i`. This avoids having to derive the inverse affine formula and is the approach used in the code below. A few verified values are:

```text
S-inverse(0x63) = 0x00
S-inverse(0xed) = 0x53
S-inverse(0x16) = 0xff
```

InvSubBytes applies this inverse table byte by byte, in exactly the same positions as SubBytes.

## 7. SubBytes in the AES round

Using the state from the FIPS 197 worked example in [[AES-Internal-Architecture]], the state after the initial AddRoundKey is:

```text
19  a0  9a  e9
3d  f4  c6  f8
e3  e2  8d  48
be  2b  2a  08
```

Applying the S-box to every byte gives the state after SubBytes in round 1:

```text
d4  e0  b8  1e
27  bf  b4  41
11  98  5d  52
ae  f1  e5  30
```

For example, $S(19) = d4$ from row `0`, column `9` of the table, and $S(2b) = f1$ from row `2`, column `b`. These values were verified against the official FIPS 197 trace.

## 8. Educational Python implementation

This code constructs the S-box from the mathematics rather than hardcoding a table. It is for learning and verification only, not for production cryptography.

```python
# EDUCATIONAL ONLY - generates the AES S-box from its definition.
def xtime(a):
    a &= 0xFF
    shifted = (a << 1) & 0xFF
    return shifted ^ 0x1B if a & 0x80 else shifted


def gf_mul(a, b):
    result = 0
    for _ in range(8):
        if b & 1:
            result ^= a
        a = xtime(a)
        b >>= 1
    return result


def gf_pow(a, exponent):
    result = 1
    while exponent:
        if exponent & 1:
            result = gf_mul(result, a)
        a = gf_mul(a, a)
        exponent >>= 1
    return result


def gf_inv(a):
    return 0 if a == 0 else gf_pow(a, 254)


def rotl8(x, n):
    x &= 0xFF
    n %= 8
    return ((x << n) | (x >> (8 - n))) & 0xFF


def build_sbox():
    """Inversion in GF(2^8) followed by the affine transform."""
    sbox = []
    for a in range(256):
        b = gf_inv(a)
        s = (b ^ rotl8(b, 1) ^ rotl8(b, 2) ^
             rotl8(b, 3) ^ rotl8(b, 4) ^ 0x63)
        sbox.append(s & 0xFF)
    return sbox


def build_inverse_sbox(sbox):
    inverse = [0] * 256
    for a, s in enumerate(sbox):
        inverse[s] = a
    return inverse


SBOX = build_sbox()
INV_SBOX = build_inverse_sbox(SBOX)


def sub_bytes(state):
    """Apply SubBytes to a 4x4 list of rows."""
    return [[SBOX[b] for b in row] for row in state]


def inv_sub_bytes(state):
    return [[INV_SBOX[b] for b in row] for row in state]


# Self-checks against published FIPS 197 values.
assert SBOX[0x00] == 0x63
assert SBOX[0x53] == 0xED
assert SBOX[0xFF] == 0x16
assert INV_SBOX[0xED] == 0x53
assert len(set(SBOX)) == 256          # the S-box is a permutation
state = [[0x19, 0xA0, 0x9A, 0xE9],
         [0x3D, 0xF4, 0xC6, 0xF8],
         [0xE3, 0xE2, 0x8D, 0x48],
         [0xBE, 0x2B, 0x2A, 0x08]]
assert sub_bytes(state)[0][0] == 0xD4
print("S-box construction verified")
```

### Explanation of the code

`gf_inv` uses the $a^{254}$ rule from [[AES-State-Matrix]]; `gf_pow` performs exponentiation by squaring. `rotl8` rotates a byte left, handling the wraparound with the OR of two shifts. `build_sbox` loops over all 256 possible input bytes and applies inversion then the affine transform in its rotation form.

`build_inverse_sbox` inverts the mapping by assigning `inverse[s] = a`. The check `len(set(SBOX)) == 256` proves the table is a permutation, which is the reason this inversion is well defined.

`sub_bytes` indexes every element of a 4 by 4 state represented as rows. No bytes move. Running the file with `python filename.py` prints the verification message. No third-party packages are required.

> [!warning]+ Do not copy this into a real product
>
> A software S-box implemented as a lookup table can leak secret-dependent cache access patterns, as described in [[Cache-Attacks]]. Production code should use AES-NI or a reviewed constant-time implementation from a maintained library.

## 9. Security properties of the S-box

The AES designers chose this particular construction because it has strong resistance to the main statistical attacks on block ciphers.

- It is a permutation, so decrypting is always possible.
- It is nonlinear. Linear cryptanalysis, described in [[Linear-Cryptanalysis]], looks for linear approximations of the cipher. Inversion makes good approximations difficult.
- It has differential uniformity 4. In differential cryptanalysis, described in [[Differential-Cryptanalysis]], an attacker studies how input differences produce output differences. A uniformity of 4 means no input difference maps to any output difference with probability higher than $4/256$, which is low.
- It has a high algebraic degree. The inverse function over $GF(2^8)$ has algebraic degree 7, which complicates algebraic attacks.
- It has no fixed points after the affine constant is added, meaning $S(a) \ne a$ for every byte $a$.

These properties do not make AES unbreakable by themselves. They are one layer in a design whose full-round security comes from the interaction of all layers across many rounds.

## 10. Common errors

- Confusing the input nibble order when reading the S-box table. The left column is the high nibble and the top row is the low nibble.
- Forgetting the special case for input 0x00. It maps to 0x63, not to an error.
- Applying the affine transform before inversion. The order matters and is inversion first.
- Using the forward S-box during decryption. InvSubBytes needs the inverse table.
- Assuming the S-box is secret. It is public and fixed; the key enters through [[AES-AddRoundKey]] and [[AES-Key-Expansion]].

## 11. The inverse affine transformation

The inverse S-box can also be derived mathematically rather than by inverting the table. Undoing the affine transform requires solving the eight equations from section 4 for the original bits $b_i$. The result is another XOR of rotated copies of the output bits, followed by a different constant. Applying that inverse affine step and then taking the multiplicative inverse in $GF(2^8)$ recovers the input.

The important point is not the exact rotation pattern but the structure: both steps are invertible, so the whole construction is a permutation. The code in section 7 avoids deriving the inverse formula by building the inverse table directly, which is simpler and less error-prone.

### A table of verified mappings

The following values were generated from the construction and can be used as quick checks for an implementation.

| Input | Inverse in the field | S-box output |
|---|---|---|
| 00 | 00 by convention | 63 |
| 01 | 01 | 7c |
| 53 | ca | ed |
| 7f | 82 | d2 |
| ab | 4a | 62 |
| ca | 53 | 74 |
| ff | 1c | 16 |

Notice that input `ab` maps to `62`, even though its field inverse is `4a`. The affine transform changes the value substantially. The mapping is not symmetric: input `62` maps to a different output again.

## 12. Measuring the S-box quality

Cryptographers evaluate S-boxes using two main tables.

The difference distribution table, or DDT, records for every pair of input and output differences how many input pairs produce them. For the AES S-box the largest entry is 4, out of 256 possible inputs. That means no differential characteristic through one S-box holds with probability greater than $4/256 = 2^{-6}$. This property is called differential uniformity 4. [[Differential-Cryptanalysis]] builds attacks from such characteristics, so a low maximum is desirable.

The linear approximation table, or LAT, records correlations between linear combinations of input bits and output bits. The AES S-box has a low maximum linear correlation, which limits the effectiveness of [[Linear-Cryptanalysis]].

A third measure is nonlinearity, the distance of the S-box from the closest affine function. The AES S-box has nonlinearity 112, close to the best known for an 8-bit permutation.

These numbers explain why the particular combination of inversion and affine transform was chosen. Inversion alone would have a simpler algebraic representation; adding the affine constant removes fixed points and improves the profile against both attacks.

> [!note]+ Security is a property of the whole cipher
>
> Good S-box properties do not prove that AES is secure. They show that the main statistical attacks need many rounds to work. The full cipher's security comes from ten or more rounds of these S-boxes interleaved with strong diffusion.

## 13. Summary

SubBytes is a byte-wise substitution using the AES S-box. The S-box is built by taking the multiplicative inverse in $GF(2^8)$ and then applying an affine transformation over bits, with constant 0x63. This produces a nonlinear, invertible table with no fixed points and good resistance to differential and linear attacks. It is the only nonlinear step in AES and therefore the heart of the cipher's confusion property.

## References

- National Institute of Standards and Technology. FIPS 197: Advanced Encryption Standard, Sections 5.1.1 and B.1.1.2. November 2001. https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.197.pdf. Accessed 2026-11-24.
- Daemen, Joan and Rijmen, Vincent. AES Proposal: Rijndael, Section 3.2.1. 1999. https://csrc.nist.gov/CSRC/media/Projects/Cryptographic-Standards-and-Guidelines/documents/aes-development/Rijndael-ammended.pdf. Accessed 2026-11-24.
- Nyberg, Kaisa. Differentially Uniform Mappings for Cryptography. EUROCRYPT 1993. Lecture Notes in Computer Science, Springer. Standard reference on differential uniformity. Accessed 2026-11-24.
- Biham, Eli and Shamir, Adi. Differential Cryptanalysis of DES-like Cryptosystems. Journal of Cryptology, 1991. Accessed 2026-11-24.
- Matsui, Mitsuru. Linear Cryptanalysis Method for DES Cipher. EUROCRYPT 1993. Accessed 2026-11-24.
- Python Cryptographic Authority. Python cryptography documentation, AES. Current. https://cryptography.io/en/latest/hazmat/primitives/symmetric-encryption/. Accessed 2026-11-24.
