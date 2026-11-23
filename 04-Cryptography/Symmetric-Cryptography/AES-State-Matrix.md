---
title: AES State Matrix
aliases:
  - AES state
  - AES byte ordering
  - AES GF(2^8)
tags:
  - cryptography
  - symmetric
  - aes
  - finite-fields
type: algorithm
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# AES State Matrix

> [!info]+ Key idea
>
> Inside AES, a 16-byte block is arranged as a 4 by 4 matrix called the state, filled column by column. Each byte of the state is an element of the finite field $GF(2^8)$ defined by the polynomial $x^8 + x^4 + x^3 + x + 1$. Understanding this representation explains why AES operations are invertible and why byte order matters so much in implementations.

## 1. The state

AES operates on a 128-bit block. That is 16 bytes. The algorithm does not treat those bytes as one long number. Instead, it arranges them into a rectangular array with four rows and four columns, called the state. FIPS 197 writes the element in row $r$ and column $c$ as $s_{r,c}$, with both indices running from 0 to 3.

The state is the working memory of the cipher. The input block is copied into it at the start. Each transformation modifies the state in place. After the final round, the state is copied out as the ciphertext block.

The reason for a matrix rather than a flat array is that the transformations act on different geometric features. [[AES-SubBytes]] acts on individual bytes, [[AES-ShiftRows]] acts on rows, [[AES-MixColumns]] acts on columns, and [[AES-AddRoundKey]] acts on the whole rectangle. The matrix makes those relationships visible.

## 2. Column-major loading

The input bytes are placed into the state column by column, from left to right and top to bottom within each column. If the 16 input bytes are named $in_0$ through $in_{15}$, the mapping is:

$$
s_{r,c} = in_{r + 4c}
$$

This means the first four input bytes become the first column, the next four become the second column, and so on. The alternative row-major arrangement would put the first four bytes in the first row, but that is not what AES specifies.

The following table shows the mapping explicitly.

| Byte index | State position | Column |
|---|---|---|
| $in_0$ | $s_{0,0}$ | 0 |
| $in_1$ | $s_{1,0}$ | 0 |
| $in_2$ | $s_{2,0}$ | 0 |
| $in_3$ | $s_{3,0}$ | 0 |
| $in_4$ | $s_{0,1}$ | 1 |
| $in_5$ | $s_{1,1}$ | 1 |
| ... | ... | ... |
| $in_{15}$ | $s_{3,3}$ | 3 |

Take the first 16 bytes of the FIPS 197 test vector:

```text
32 43 f6 a8 88 5a 30 8d 31 31 98 a2 e0 37 07 34
```

The state is:

```text
32  88  31  e0
43  5a  31  37
f6  30  98  07
a8  8d  a2  34
```

Read the columns to confirm: column 0 is 32, 43, f6, a8, which are exactly the first four input bytes in order. [[AES-Internal-Architecture]] continues this example through the first AddRoundKey and the rest of the encryption.

> [!warning]+ The most common implementation mistake
>
> Transposing the state when loading or unloading bytes is the single most frequent error in student AES code. The symptom is that the S-box and key schedule look correct, yet the final ciphertext is wrong. Always verify the initial AddRoundKey state against the known answer before debugging anything else.

## 3. Why finite fields appear

A byte has 8 bits, so it can take 256 values. We could treat a byte as an integer from 0 to 255 and do ordinary arithmetic, but AES needs multiplication that behaves well. In particular, it needs every nonzero value to have a multiplicative inverse, so that multiplication can be undone.

The integers modulo 256 do not form a field, because some nonzero values have no inverse. For example, there is no number $x$ with $2x \equiv 1 \pmod{256}$, since $2x$ is always even. Arithmetic modulo a prime would give a field, but 256 is not prime.

The solution is to interpret each byte as a polynomial over $GF(2)$, the field with just two elements 0 and 1. A byte such as 0x57, which is binary 01010111, becomes the polynomial:

$$
x^6 + x^4 + x^2 + x + 1
$$

Each bit position is the coefficient of a power of $x$. Adding two such polynomials is done by XORing their bytes, because in $GF(2)$ we have $1 + 1 = 0$. Multiplication is ordinary polynomial multiplication, followed by a reduction modulo a fixed irreducible polynomial of degree 8.

AES uses the polynomial:

$$
m(x) = x^8 + x^4 + x^3 + x + 1
$$

Its coefficient bits are 1 0001 1011 in binary, which is hexadecimal 0x11B. The leading $x^8$ term is implicit in the reduction, so implementations usually write 0x1B as the reduction constant. [[Finite-Fields]] and [[Polynomials-over-Finite-Fields]] explain the general theory; this note applies it to AES.

Because $m(x)$ is irreducible, the set of 256 bytes with polynomial addition and multiplication modulo $m(x)$ is a field, written $GF(2^8)$. Every nonzero byte therefore has exactly one multiplicative inverse. That fact is used directly to build the AES S-box in [[AES-SubBytes]].

## 4. Addition and subtraction

Adding two elements of $GF(2^8)$ means adding the polynomials coefficient by coefficient in $GF(2)$. In $GF(2)$, addition is XOR: $0+0=0$, $0+1=1$, $1+0=1$, and $1+1=0$, with no carry. Therefore byte addition in the AES field is simply a bitwise XOR.

$$
0x57 \oplus 0x83 = 0xd4
$$

Subtraction is the same operation, because every element is its own additive inverse. This is why [[AES-AddRoundKey]] can use XOR both to apply a key and to remove it.

## 5. Multiplication and the xtime operation

Multiplication is more interesting. To multiply two bytes, multiply their polynomials normally, then reduce the result modulo $m(x)$. A fast way to do this with bytes is the xtime operation, meaning multiply by $x$, which corresponds to multiplying by the byte 0x02.

Shifting a byte left by one bit multiplies the polynomial by $x$. If the most significant bit was 0 before the shift, the result fits in 8 bits and nothing more is needed. If the most significant bit was 1, the shift produces an $x^8$ term, and we must reduce by XORing with 0x1B, which represents $m(x)$ without its leading term.

In Python-like pseudocode:

```text
xtime(a) = ((a << 1) XOR 0x1B) AND 0xFF   if the high bit of a is 1
xtime(a) = (a << 1) AND 0xFF               otherwise
```

Two worked examples make this concrete.

First, $0x57 \cdot 0x02$. The byte 0x57 is 01010111. Shifting left gives 10101110, which is 0xAE. The original high bit was 0, so no reduction happens. Thus $\text{xtime}(0x57) = 0xae$.

Second, $0xae \cdot 0x02$. The byte 0xae is 10101110. Shifting left gives 1 01011100, or 0x15C, which is too large. The high bit was 1, so XOR the low byte 0x5C with 0x1B:

$$
0x5c \oplus 0x1b = 0x47
$$

So $\text{xtime}(0xae) = 0x47$.

To multiply by an arbitrary byte, repeatedly apply xtime and XOR the intermediate results wherever a bit of the multiplier is set. This is the same shift-and-add idea used in ordinary binary multiplication, except that addition is XOR.

### Worked example: 0x57 times 0x83

FIPS 197 Section 4.2 gives this classic example. The multiplier 0x83 is binary 10000011, so only bits 0, 1, and 7 are set. We need $0x57 \cdot 2^0$, $0x57 \cdot 2^1$, and $0x57 \cdot 2^7$.

```text
0x57 * 0x01 = 0x57
0x57 * 0x02 = 0xae       (xtime once)
xtime(0xae) = 0x47       (times 4)
xtime(0x47) = 0x8e       (times 8)
xtime(0x8e) = 0x07       (times 16, after reduction)
xtime(0x07) = 0x0e       (times 32)
xtime(0x0e) = 0x1c       (times 64)
xtime(0x1c) = 0x38       (times 128)
```

Now XOR the three contributions for bits 0, 1, and 7:

$$
0x57 \oplus 0xae \oplus 0x38 = 0xc1
$$

So $0x57 \cdot 0x83 = 0xc1$ in the AES field. This result is not an ordinary integer product; it is a product in $GF(2^8)$.

## 6. Multiplicative inverses

Every nonzero byte $a$ has an inverse $a^{-1}$ satisfying:

$$
a \cdot a^{-1} \equiv 1 \pmod{m(x)}
$$

One way to compute the inverse is the extended Euclidean algorithm for polynomials, analogous to the integer version in [[Extended-Euclidean-Algorithm]]. Another is to use the fact that the multiplicative group of $GF(2^8)$ has 255 elements, so by Fermat's theorem for finite fields, $a^{255} = 1$ and therefore $a^{-1} = a^{254}$. The educational code below uses this second method because it is short and easy to verify.

The byte 0x00 has no inverse and is defined specially as mapping to itself in the S-box construction. [[AES-SubBytes]] explains why this special case does not create a weakness.

## 7. Educational Python implementation

The following code is for learning and verification only. It implements field arithmetic exactly as described above. It is not a substitute for a reviewed cryptographic library.

```python
# EDUCATIONAL ONLY - teaches AES field arithmetic, not for production use.
def xtime(a):
    """Multiply a byte by x, which is the byte 0x02, in GF(2^8)."""
    a &= 0xFF
    shifted = (a << 1) & 0xFF
    return shifted ^ 0x1B if a & 0x80 else shifted


def gf_mul(a, b):
    """Multiply two bytes in GF(2^8) using shift-and-add."""
    result = 0
    for _ in range(8):
        if b & 1:
            result ^= a
        a = xtime(a)
        b >>= 1
    return result


def gf_pow(a, exponent):
    """Exponentiation by squaring inside GF(2^8)."""
    result = 1
    while exponent:
        if exponent & 1:
            result = gf_mul(result, a)
        a = gf_mul(a, a)
        exponent >>= 1
    return result


def gf_inv(a):
    """Multiplicative inverse, with the S-box convention for zero."""
    return 0 if a == 0 else gf_pow(a, 254)


def load_state(block):
    """Copy 16 bytes into a 4x4 state in column-major order."""
    assert len(block) == 16
    return [[block[r + 4 * c] for c in range(4)] for r in range(4)]


def unload_state(state):
    """Reverse the column-major mapping."""
    return bytes(state[r][c] for c in range(4) for r in range(4))


# Self-checks against values published in FIPS 197.
assert gf_mul(0x57, 0x83) == 0xC1
assert gf_inv(0x53) == 0xCA
assert unload_state(load_state(bytes(range(16)))) == bytes(range(16))
```

### Explanation of the code

`xtime` implements the reduction rule. The expression `a & 0x80` tests the high bit before shifting. `gf_mul` loops exactly eight times, once per bit of the multiplier. Each iteration conditionally XORs the current value of `a` into the result, then doubles `a` with `xtime` and moves to the next bit of `b`. The loop does not depend on secret data in a way that matters here because this is teaching code, but note that a table-free multiply like this is also a side-channel-safe approach in real implementations if written carefully.

`gf_pow` uses exponentiation by squaring, which needs only a handful of multiplications instead of 254. `gf_inv` applies the $a^{254}$ rule and returns 0 for the zero byte as a convention.

`load_state` and `unload_state` implement the column-major mapping. The nested comprehension in `load_state` reads `block[r + 4*c]`, which is exactly $in_{r+4c}$. The self-check with `bytes(range(16))` confirms the round trip preserves every byte.

To run the code, save it as a `.py` file and use `python filename.py`. It needs no third-party packages. Python 3.11 or newer is sufficient.

## 8. How each transformation sees the state

The matrix view makes the four AES transformations easy to distinguish.

- [[AES-SubBytes]] replaces each $s_{r,c}$ with another byte. It does not move anything.
- [[AES-ShiftRows]] replaces row $r$ with a rotated copy of itself. It moves bytes horizontally.
- [[AES-MixColumns]] replaces each column with a linear combination of that column's four bytes. It moves bytes vertically and mixes them.
- [[AES-AddRoundKey]] XORs each $s_{r,c}$ with the corresponding byte of the round key. It does not move anything.

This division of labour is the architecture of AES. Substitution supplies nonlinearity, row and column operations supply diffusion, and key addition supplies key dependence.

## 9. Relationship to the round key layout

The expanded key is also presented as four-byte words, and each word becomes one column of a round key. If round key $r$ consists of words $w_{4r}$ to $w_{4r+3}$, then the byte at state position $s_{i,j}$ is XORed with byte $i$ of word $w_{4r+j}$. This is the same column-major convention as the state, and it is why [[AES-Key-Expansion]] and the state representation fit together so neatly.

## 10. Common misconceptions

- The state is not a 16-byte array processed in order. Its geometry is used by ShiftRows and MixColumns.
- The field modulus 0x11B is not the AES key or a mask. It is the polynomial that defines the arithmetic.
- XOR is addition in this field, not an error or a shortcut.
- Multiplication by 0x01 is the identity, and multiplication by 0x02 is xtime. These facts are used throughout [[AES-MixColumns]].
- The inverse of a byte is not its bitwise complement. It is a field inverse and is generally a different value.

## 11. Further worked field arithmetic

The table below lists the first eight powers of $x$ in the AES field, which is exactly the sequence produced by repeated xtime operations. These values are used constantly in [[AES-MixColumns]] and in the round constants of [[AES-Key-Expansion]].

| Power | Polynomial | Byte |
|---|---|---|
| $x^0$ | 1 | 01 |
| $x^1$ | $x$ | 02 |
| $x^2$ | $x^2$ | 04 |
| $x^3$ | $x^3$ | 08 |
| $x^4$ | $x^4$ | 10 |
| $x^5$ | $x^5$ | 20 |
| $x^6$ | $x^6$ | 40 |
| $x^7$ | $x^7$ | 80 |
| $x^8$ | $x^4+x^3+x+1$ | 1b |

The last row is the reduction of $x^8$ modulo $m(x)$, which is where the 0x1b constant comes from.

### A second multiplication example

Multiply 0xad by 0x0e. The multiplier 0x0e is binary 00001110, so bits 1, 2, and 3 are set. We need $x$ times 0xad, $x^2$ times 0xad, and $x^3$ times 0xad.

```text
xtime(ad): high bit 1, so (ad << 1) = 15a, low byte 5a, 5a XOR 1b = 41
xtime(41): high bit 0, so (41 << 1) = 82
xtime(82): high bit 1, so (82 << 1) = 104, low byte 04, 04 XOR 1b = 1f
```

Now XOR the three contributions:

$$
0x41 \oplus 0x82 \oplus 0x1f = 0xdc
$$

So $0xad \cdot 0x0e = 0xdc$ in the AES field. This is the kind of multiplication that appears in InvMixColumns.

### Finding an inverse by exponentiation

To find the inverse of 0x53, compute $0x53^{254}$. Writing 254 in binary as 11111110 allows exponentiation by squaring with eight squarings and seven extra multiplications. The result, verified in the code of [[AES-SubBytes]], is 0xca. Checking the answer:

$$
0x53 \cdot 0xca \equiv 1 \pmod{x^8+x^4+x^3+x+1}
$$

This inverse is the first step in constructing the AES S-box.

## 12. Bit, nibble, and byte views

The same 128-bit block can be viewed at three levels, and AES uses all of them.

- At the byte level, the state is a 4 by 4 array. [[AES-SubBytes]] and [[AES-AddRoundKey]] work here.
- At the row and column level, the state is four rows and four columns of bytes. [[AES-ShiftRows]] and [[AES-MixColumns]] work here.
- At the bit level, each byte is a degree-7 polynomial. The affine transform in the S-box works here.

The hexadecimal representation of a byte is a compact way to see its nibble structure. The high nibble selects a row of the S-box table and the low nibble selects a column, as explained in [[AES-SubBytes]]. This is a presentation convenience only; the field arithmetic does not depend on the hexadecimal grouping.

A practical warning follows from these multiple views: a byte such as `1b` is simultaneously the integer 27, the bit string 00011011, the polynomial $x^4+x^3+x+1$, and one entry in the state matrix. Confusing these representations is the root of most implementation errors. Always state which view is being used in a calculation.

## 13. Summary

The AES state is a 4 by 4 byte matrix filled column by column from the 16-byte input block. Its bytes live in $GF(2^8)$, the field defined by $x^8 + x^4 + x^3 + x + 1$. Addition in that field is XOR, and multiplication is polynomial multiplication followed by modular reduction, implemented efficiently with xtime. These properties make every AES transformation invertible and give the cipher its algebraic structure.

## References

- National Institute of Standards and Technology. FIPS 197: Advanced Encryption Standard, Sections 2, 3, and 4. November 2001. https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.197.pdf. Accessed 2026-11-24.
- Daemen, Joan and Rijmen, Vincent. AES Proposal: Rijndael, Section 2. 1999. https://csrc.nist.gov/CSRC/media/Projects/Cryptographic-Standards-and-Guidelines/documents/aes-development/Rijndael-ammended.pdf. Accessed 2026-11-24.
- National Institute of Standards and Technology. SP 800-38A: Recommendation for Block Cipher Modes of Operation. December 2001. https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-38a.pdf. Accessed 2026-11-24.
- Cormen, Thomas H. et al. Introduction to Algorithms. Third Edition. MIT Press, 2009. Background on field arithmetic and the extended Euclidean algorithm. Accessed 2026-11-24.
- Python Cryptographic Authority. Python cryptography documentation. Current. https://cryptography.io/en/latest/. Accessed 2026-11-24.
