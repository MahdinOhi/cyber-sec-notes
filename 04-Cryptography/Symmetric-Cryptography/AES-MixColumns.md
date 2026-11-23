---
title: AES MixColumns
aliases:
  - AES column mixing
  - InvMixColumns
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

# AES MixColumns

> [!info]+ Key idea
>
> MixColumns replaces each column of the AES state with a linear combination of that column's four bytes, using multiplication in $GF(2^8)$. It is the main diffusion step of AES: changing one input byte changes all four output bytes of its column. The operation is a matrix multiplication modulo $x^4 + 1$, and it is invertible because the matrix has an inverse over the field.

## 1. What the transformation does

MixColumns is applied in each full AES round, after [[AES-ShiftRows]] and before [[AES-AddRoundKey]]. It is skipped in the final round. It operates independently on each of the four columns of the state. For a column with bytes $a_0, a_1, a_2, a_3$, it produces a new column $b_0, b_1, b_2, b_3$ in which every output byte depends on all four input bytes.

No bytes move between columns during MixColumns. The movement between columns was already handled by ShiftRows. MixColumns instead mixes the four bytes within each column, so the combination of the two steps spreads influence widely.

## 2. The polynomial view

The cleanest way to understand MixColumns is to treat a column as a polynomial of degree at most 3 whose coefficients are bytes in $GF(2^8)$:

$$
a(x) = a_3 x^3 + a_2 x^2 + a_1 x + a_0
$$

Here $a_0$ is the byte in row 0, $a_1$ is the byte in row 1, and so on. MixColumns multiplies this polynomial by a fixed polynomial:

$$
c(x) = \texttt{03}\,x^3 + \texttt{01}\,x^2 + \texttt{01}\,x + \texttt{02}
$$

and reduces the result modulo $x^4 + 1$:

$$
b(x) = c(x) \cdot a(x) \bmod (x^4 + 1)
$$

The coefficients 01, 02, and 03 are ordinary AES field elements. The byte 02 represents the polynomial $x$, and 03 represents $x + 1$. Multiplication of field elements follows [[AES-State-Matrix]].

Reducing modulo $x^4 + 1$ means replacing $x^4$ with $-1$, which in $GF(2)$ is the same as $+1$ because $-1 = 1$ in a field of characteristic 2. Therefore $x^5 = x$, $x^6 = x^2$, and $x^7 = x^3$. This wraparound is what gives the operation its cyclic structure.

## 3. The matrix form

Multiplying by $c(x)$ modulo $x^4 + 1$ can be written as a matrix multiplication over $GF(2^8)$:

$$
\begin{bmatrix}
b_0 \\ b_1 \\ b_2 \\ b_3
\end{bmatrix}
=
\begin{bmatrix}
02 & 03 & 01 & 01 \\
01 & 02 & 03 & 01 \\
01 & 01 & 02 & 03 \\
03 & 01 & 01 & 02
\end{bmatrix}
\begin{bmatrix}
a_0 \\ a_1 \\ a_2 \\ a_3
\end{bmatrix}
$$

Expanded into individual equations:

$$
\begin{aligned}
b_0 &= (02 \cdot a_0) \oplus (03 \cdot a_1) \oplus a_2 \oplus a_3 \\
b_1 &= a_0 \oplus (02 \cdot a_1) \oplus (03 \cdot a_2) \oplus a_3 \\
b_2 &= a_0 \oplus a_1 \oplus (02 \cdot a_2) \oplus (03 \cdot a_3) \\
b_3 &= (03 \cdot a_0) \oplus a_1 \oplus a_2 \oplus (02 \cdot a_3)
\end{aligned}
$$

The additions are XORs, because addition in $GF(2^8)$ is byte-wise XOR. Multiplication by 01 is the identity. Multiplication by 02 is xtime, and multiplication by 03 is xtime followed by XOR with the original value:

$$
03 \cdot a = (02 \cdot a) \oplus a
$$

This is why implementations can compute MixColumns with only xtime and XOR, which are cheap operations.

> [!tip]+ A compact implementation trick
>
> Because 03 multiplication is just `xtime(a) ^ a`, a MixColumns implementation needs only one field-multiply helper. Some highly optimised versions precompute tables for 02 and 03 multiplication and use four lookups per output byte.

## 4. Worked example: the FIPS 197 column

FIPS 197 Section 5.2 and Appendix B give a complete worked example. The first column after ShiftRows in round 1 is:

```text
a0 = d4
a1 = bf
a2 = 5d
a3 = 30
```

The expected result, from the standard, is:

```text
b0 = 04
b1 = 66
b2 = 81
b3 = e5
```

Let us derive every byte. Recall xtime from [[AES-State-Matrix]]: multiply by 2 by shifting left, and XOR with 0x1B if the original high bit was 1.

### Computing the field products

```text
02 * d4:  d4 high bit is 1, so (d4 << 1) = 1a8, low byte a8, a8 XOR 1b = b3
03 * d4:  b3 XOR d4 = 67

02 * bf:  bf high bit is 1, so (bf << 1) = 17e, low byte 7e, 7e XOR 1b = 65
03 * bf:  65 XOR bf = da

02 * 5d:  5d high bit is 0, so (5d << 1) = ba
03 * 5d:  ba XOR 5d = e7

02 * 30:  30 high bit is 0, so (30 << 1) = 60
03 * 30:  60 XOR 30 = 50
```

Multiplication by 01 leaves each byte unchanged.

### Computing b0

$$
\begin{aligned}
b_0 &= (02 \cdot d4) \oplus (03 \cdot bf) \oplus 5d \oplus 30 \\
    &= b3 \oplus da \oplus 5d \oplus 30 \\
    &= 69 \oplus 5d \oplus 30 \\
    &= 34 \oplus 30 \\
    &= 04
\end{aligned}
$$

### Computing b1

$$
\begin{aligned}
b_1 &= d4 \oplus (02 \cdot bf) \oplus (03 \cdot 5d) \oplus 30 \\
    &= d4 \oplus 65 \oplus e7 \oplus 30 \\
    &= b1 \oplus e7 \oplus 30 \\
    &= 56 \oplus 30 \\
    &= 66
\end{aligned}
$$

### Computing b2

$$
\begin{aligned}
b_2 &= d4 \oplus bf \oplus (02 \cdot 5d) \oplus (03 \cdot 30) \\
    &= d4 \oplus bf \oplus ba \oplus 50 \\
    &= 6b \oplus ba \oplus 50 \\
    &= d1 \oplus 50 \\
    &= 81
\end{aligned}
$$

### Computing b3

$$
\begin{aligned}
b_3 &= (03 \cdot d4) \oplus bf \oplus 5d \oplus (02 \cdot 30) \\
    &= 67 \oplus bf \oplus 5d \oplus 60 \\
    &= d8 \oplus 5d \oplus 60 \\
    &= 85 \oplus 60 \\
    &= e5
\end{aligned}
$$

Every result matches the FIPS 197 worked example. Applying the same computation to the other three columns of the round-1 state gives the full matrix shown in [[AES-Internal-Architecture]]:

```text
04  e0  48  28
66  cb  f8  06
81  19  d3  26
e5  9a  7a  4c
```

## 5. InvMixColumns

Decryption requires undoing the column mixing. The inverse operation multiplies the column by the inverse of the matrix above:

$$
\begin{bmatrix}
0e & 0b & 0d & 09 \\
09 & 0e & 0b & 0d \\
0d & 09 & 0e & 0b \\
0b & 0d & 09 & 0e
\end{bmatrix}
$$

The constants 0e, 0b, 0d, and 09 look arbitrary but are precisely the coefficients of the inverse polynomial modulo $x^4 + 1$. They are field elements: 0e is $x^3 + x^2 + x$, 0b is $x^3 + x + 1$, 0d is $x^3 + x^2 + 1$, and 09 is $x^3 + 1$.

As a spot check, applying InvMixColumns to the column 04, 66, 81, e5 must return d4, bf, 5d, 30. For the first output byte:

$$
\begin{aligned}
a_0 &= (0e \cdot 04) \oplus (0b \cdot 66) \oplus (0d \cdot 81) \oplus (09 \cdot e5) \\
    &= 38 \oplus b7 \oplus d7 \oplus 8c \\
    &= 8f \oplus d7 \oplus 8c \\
    &= 58 \oplus 8c \\
    &= d4
\end{aligned}
$$

The other three bytes work similarly, and the full inverse column returns d4, bf, 5d, 30. This confirms the matrix really is the inverse.

Why is the inverse matrix guaranteed to exist? The forward matrix corresponds to multiplying by $c(x)$ modulo $x^4 + 1$. That ring is not a field, but the specific polynomial $c(x)$ is invertible in it because its coefficients were chosen so that $c(x)$ and $x^4 + 1$ share no common factor. The designers verified this when the cipher was designed; it is not a property of arbitrary matrices.

## 6. Diffusion and the branch number

MixColumns has a branch number of 5. In simple terms, if one byte of a column changes and the other three stay the same, then after MixColumns all four output bytes change. More generally, the number of changed input bytes plus the number of changed output bytes is at least 5. This is the maximum possible for a 4-byte column transformation.

Branch number matters because it gives a guarantee against differential and integral attacks. A high branch number means differences spread quickly, so an attacker cannot trace a small difference through many rounds without it becoming large and unpredictable. [[AES-ShiftRows]] moves bytes between columns so that MixColumns can act on bytes from different original positions, and the two together give AES its strong diffusion.

## 7. Educational Python implementation

The following code implements MixColumns and InvMixColumns using the field multiplication helpers. It is for learning and verification only.

```python
# EDUCATIONAL ONLY - demonstrates AES MixColumns field arithmetic.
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


FORWARD = [[0x02, 0x03, 0x01, 0x01],
           [0x01, 0x02, 0x03, 0x01],
           [0x01, 0x01, 0x02, 0x03],
           [0x03, 0x01, 0x01, 0x02]]

INVERSE = [[0x0E, 0x0B, 0x0D, 0x09],
           [0x09, 0x0E, 0x0B, 0x0D],
           [0x0D, 0x09, 0x0E, 0x0B],
           [0x0B, 0x0D, 0x09, 0x0E]]


def mix_column(column, matrix=FORWARD):
    """Apply one 4-byte matrix multiplication in GF(2^8)."""
    return [_dot(matrix[r], column) for r in range(4)]


def _dot(row, column):
    value = 0
    for coefficient, byte in zip(row, column):
        value ^= gf_mul(coefficient, byte)
    return value


def mix_columns(state, matrix=FORWARD):
    """Apply the transformation to all four columns of a 4x4 state."""
    result = [[0] * 4 for _ in range(4)]
    for c in range(4):
        column = [state[r][c] for r in range(4)]
        mixed = mix_column(column, matrix)
        for r in range(4):
            result[r][c] = mixed[r]
    return result


# FIPS 197 worked column and round-1 state.
column = [0xD4, 0xBF, 0x5D, 0x30]
assert mix_column(column) == [0x04, 0x66, 0x81, 0xE5]
assert mix_column([0x04, 0x66, 0x81, 0xE5], INVERSE) == column

state = [[0xD4, 0xE0, 0xB8, 0x1E],
         [0xBF, 0xB4, 0x41, 0x27],
         [0x5D, 0x52, 0x11, 0x98],
         [0x30, 0xAE, 0xF1, 0xE5]]
expected = [[0x04, 0xE0, 0x48, 0x28],
            [0x66, 0xCB, 0xF8, 0x06],
            [0x81, 0x19, 0xD3, 0x26],
            [0xE5, 0x9A, 0x7A, 0x4C]]
assert mix_columns(state) == expected
assert mix_columns(expected, INVERSE) == state
print("MixColumns verified")
```

### Explanation of the code

`FORWARD` and `INVERSE` store the two matrices in row order. `_dot` computes one output byte by XORing four field products. `mix_column` applies all four rows of the matrix to one column. `mix_columns` extracts each column from the row-based state, mixes it, and writes the result back into the same column position.

The self-checks verify both directions and the full FIPS 197 round-1 state. Run with `python filename.py`. No packages are needed.

> [!warning]+ Table-based implementations and side channels
>
> Using precomputed multiplication tables makes MixColumns fast, but a table lookup whose index depends on secret data can leak through CPU caches. See [[Cache-Attacks]]. Hardware AES instructions avoid this issue entirely.

## 8. A second worked column

The first column of the FIPS 197 round-1 state is the standard example, but the same arithmetic applies to the other three columns. Take column 1 after ShiftRows, which is:

```text
a0 = e0
a1 = b4
a2 = 52
a3 = ae
```

The two field products needed for the first output byte are:

```text
02 * e0: high bit 1, so (e0 << 1) = 1c0, low byte c0, c0 XOR 1b = db
03 * b4: first compute 02 * b4 = 73, then 73 XOR b4 = c7
```

Now compute the output byte:

$$
\begin{aligned}
b_0 &= db \oplus c7 \oplus 52 \oplus ae \\
    &= 1c \oplus 52 \oplus ae \\
    &= 4e \oplus ae \\
    &= e0
\end{aligned}
$$

The full column result is e0, cb, 19, 9a, which matches the verified round-1 state in [[AES-Internal-Architecture]]. Notice that the first output byte equals the first input byte in this particular column; that is a coincidence of these values, not a general property.

## 9. Implementation trade-offs

There are three common ways to implement MixColumns.

- The direct field method uses xtime and XOR for every coefficient, as in the educational code. It needs no lookup tables and is naturally constant time if written without secret-dependent branches.
- Table-based methods precompute multiplication by 02 and 03 for all 256 byte values. Each output byte then needs a few table lookups and XORs. This is faster on some processors but exposes cache timing if table indices depend on secret data, as discussed in [[Cache-Attacks]].
- T-table methods combine SubBytes, ShiftRows, and MixColumns into four large lookup tables. This was a popular optimisation in early AES implementations and is fast, but it requires careful masking to be side-channel safe.

Hardware AES instructions, introduced in section 7 of [[Advanced-Encryption-Standard]], perform the entire round in a few cycles and avoid these trade-offs entirely.

The inverse matrix uses larger coefficients 0e, 0b, 0d, and 09, which need more xtime steps per byte. That is why AES decryption is usually somewhat slower than encryption in software when no dedicated instructions are available.

## 10. Common errors

- Treating the matrix entries as ordinary integers. They are field elements, so multiplication must use GF(2^8) rules and addition must use XOR.
- Using 0x1B as the modulus instead of 0x11B. The 0x1B constant is used only after the high bit has been shifted out.
- Forgetting that multiplication by 03 is xtime XOR the original byte, not a plain multiplication by three.
- Applying InvMixColumns in the wrong round of decryption. The inverse full round order is AddRoundKey, InvMixColumns, InvShiftRows, InvSubBytes.
- Applying MixColumns in the final encryption round. The final round omits it.

## 11. Summary

MixColumns multiplies each column of the state by a fixed polynomial modulo $x^4 + 1$, implemented as a 4 by 4 matrix over $GF(2^8)$. It is the main diffusion step, with a maximum branch number of 5. The worked FIPS 197 column d4, bf, 5d, 30 becomes 04, 66, 81, e5, and the inverse matrix maps it back. Along with SubBytes, ShiftRows, and AddRoundKey, it forms one full AES round.

## References

- National Institute of Standards and Technology. FIPS 197: Advanced Encryption Standard, Sections 2.3, 5.1.3, and B.1.1.4. November 2001. https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.197.pdf. Accessed 2026-11-24.
- Daemen, Joan and Rijmen, Vincent. AES Proposal: Rijndael, Section 3.2.3. 1999. https://csrc.nist.gov/CSRC/media/Projects/Cryptographic-Standards-and-Guidelines/documents/aes-development/Rijndael-ammended.pdf. Accessed 2026-11-24.
- Rijmen, Vincent and Daemen, Joan. The Design of Rijndael. Springer, 2002. Standard reference for branch numbers and the inverse polynomial construction. Accessed 2026-11-24.
- National Institute of Standards and Technology. SP 800-38A: Recommendation for Block Cipher Modes of Operation. December 2001. https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-38a.pdf. Accessed 2026-11-24.
- Python Cryptographic Authority. Python cryptography documentation. Current. https://cryptography.io/en/latest/. Accessed 2026-11-24.
