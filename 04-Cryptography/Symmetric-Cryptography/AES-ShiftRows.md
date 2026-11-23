---
title: AES ShiftRows
aliases:
  - AES row shift
  - InvShiftRows
tags:
  - cryptography
  - symmetric
  - aes
  - permutation
type: algorithm
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# AES ShiftRows

> [!info]+ Key idea
>
> ShiftRows rotates the four rows of the AES state by different amounts. Row 0 does not move, row 1 moves one byte left, row 2 moves two bytes left, and row 3 moves three bytes left. It is a pure permutation: no byte values change, only their positions. Together with MixColumns it spreads a single changed byte across the whole state.

## 1. What the transformation does

ShiftRows is the second transformation in a full AES round. It is applied after [[AES-SubBytes]] and before [[AES-MixColumns]]. It reads the state as four rows of four bytes and rotates each row independently.

The rotation amounts are part of the standard:

- Row 0 is rotated by 0 positions, so it is unchanged.
- Row 1 is rotated by 1 position to the left.
- Row 2 is rotated by 2 positions to the left.
- Row 3 is rotated by 3 positions to the left, which is the same as 1 position to the right.

Writing the state as $s_{r,c}$, the new value at row $r$ and column $c$ is the old value at row $r$ and column $(c + r) \bmod 4$:

$$
s'_{r,c} = s_{r,(c+r) \bmod 4}
$$

The modulo operation wraps the row around, which is why this is a rotation rather than a shift that discards bytes. In the special case $r = 0$, the formula gives $s'_{0,c} = s_{0,c}$, confirming that the top row stays put.

> [!note]+ Why rotate left
>
> The direction is a convention chosen by the designers. Rotating right would also be invertible, but it would define a different cipher. FIPS 197 specifies left rotation, and the inverse operation used in decryption rotates right.

## 2. Worked example from the FIPS 197 vector

Take the state immediately after SubBytes in round 1 of the official AES-128 example, as derived in [[AES-SubBytes]]:

```text
row 0:  d4  e0  b8  1e
row 1:  27  bf  b4  41
row 2:  11  98  5d  52
row 3:  ae  f1  e5  30
```

Apply the rotation row by row.

Row 0 does not move:

```text
d4  e0  b8  1e
```

Row 1 moves one position left. The sequence 27, bf, b4, 41 becomes bf, b4, 41, 27:

```text
bf  b4  41  27
```

Row 2 moves two positions left. The sequence 11, 98, 5d, 52 becomes 5d, 52, 11, 98:

```text
5d  52  11  98
```

Row 3 moves three positions left, which is equivalent to one position right. The sequence ae, f1, e5, 30 becomes 30, ae, f1, e5:

```text
30  ae  f1  e5
```

The complete state after ShiftRows is:

```text
d4  e0  b8  1e
bf  b4  41  27
5d  52  11  98
30  ae  f1  e5
```

Verify with the formula for one byte: $s'_{1,0} = s_{1,(0+1)\bmod 4} = s_{1,1} = \texttt{bf}$. That matches the first byte of row 1 above.

The first column after the rotation is d4, bf, 5d, 30. That exact column is the input to the standard's published MixColumns worked example in [[AES-MixColumns]], which links the two notes together.

## 3. Visual view

The arrows below show where each old row position moves. Each row wraps around independently.

```text
row 0:  [0] [1] [2] [3]   stays   [0] [1] [2] [3]
row 1:  [0] [1] [2] [3]   becomes [1] [2] [3] [0]
row 2:  [0] [1] [2] [3]   becomes [2] [3] [0] [1]
row 3:  [0] [1] [2] [3]   becomes [3] [0] [1] [2]
```

The numbers are column indices. For row 3, moving three positions left is the same as taking the element from column 3 first, then 0, then 1, then 2.

## 4. The inverse transformation

Decryption uses InvShiftRows, which rotates each row in the opposite direction. The inverse formula is:

$$
s_{r,c} = s'_{r,(c-r) \bmod 4}
$$

Equivalently:

- Row 0 stays unchanged.
- Row 1 rotates one position to the right.
- Row 2 rotates two positions to the right.
- Row 3 rotates three positions to the right, which is one position left.

Applying InvShiftRows to the state from section 2 restores the original SubBytes state:

```text
d4  e0  b8  1e
27  bf  b4  41
11  98  5d  52
ae  f1  e5  30
```

A useful property is that InvShiftRows commutes with InvSubBytes. These two steps act on different aspects of each byte: one changes position, the other changes value. Doing them in either order gives the same result. FIPS 197 uses this fact in the equivalent inverse cipher, but a student implementing decryption should still follow the simple reverse order until the vectors pass.

## 5. Why ShiftRows exists

SubBytes changes byte values but leaves every byte in its original column. If no permutation followed, a byte would only ever mix with the three bytes that started in the same column. The cipher would split into four independent 32-bit problems, which would be far easier to attack.

ShiftRows breaks that separation. It moves bytes from row 1 into column 0, from row 2 into column 0, and from row 3 into column 0, so after the next MixColumns each output column contains bytes that originally came from different columns. After a few rounds, every output byte depends on every input byte. This is diffusion, one of the two pillars of block cipher design introduced in [[Confusion-and-Diffusion]].

The row shifts are also carefully chosen so that the four columns do not simply cycle in a short pattern. Because the shifts are 0, 1, 2, and 3, the mapping has good spread properties over several rounds. Combined with [[AES-MixColumns]], which has a branch number of 5, it guarantees strong diffusion across the full cipher.

## 6. Educational Python implementation

The code below implements ShiftRows and its inverse on a state represented as a list of four rows. It is teaching code, not production cryptography.

```python
# EDUCATIONAL ONLY - demonstrates the AES ShiftRows permutation.
def shift_rows(state):
    """Rotate row r left by r positions."""
    return [row[r:] + row[:r] for r, row in enumerate(state)]


def inv_shift_rows(state):
    """Rotate row r right by r positions, the inverse of shift_rows."""
    result = []
    for r, row in enumerate(state):
        split = len(row) - r
        result.append(row[split:] + row[:split])
    return result


def shift_rows_matrix(state):
    """Equivalent matrix-index version using s'[r][c] = s[r][(c+r) % 4]."""
    return [[state[r][(c + r) % 4] for c in range(4)] for r in range(4)]


# Verified FIPS 197 round-1 state after SubBytes.
state = [[0xD4, 0xE0, 0xB8, 0x1E],
         [0x27, 0xBF, 0xB4, 0x41],
         [0x11, 0x98, 0x5D, 0x52],
         [0xAE, 0xF1, 0xE5, 0x30]]

expected = [[0xD4, 0xE0, 0xB8, 0x1E],
            [0xBF, 0xB4, 0x41, 0x27],
            [0x5D, 0x52, 0x11, 0x98],
            [0x30, 0xAE, 0xF1, 0xE5]]

assert shift_rows(state) == expected
assert shift_rows_matrix(state) == expected
assert inv_shift_rows(expected) == state
print("ShiftRows permutation verified")
```

### Explanation of the code

The `for r, row in enumerate(state)` loop pairs each row with its index. For row $r$, the expression `row[r:] + row[:r]` rotates left by $r$. For $r = 0$, this is `row[0:] + row[:0]`, which is the unchanged row. The comprehension returns the four rotated rows in their original order.

`inv_shift_rows` uses `split = 4 - r` and takes `row[split:] + row[:split]`, which rotates right by $r$. The two implementations `shift_rows` and `shift_rows_matrix` are included to show that the slice form and the indexed formula are the same operation.

The self-checks use the FIPS 197 round-1 state and verify both directions. Run with `python filename.py`. No packages are needed.

## 7. A second worked example

To make the rotation rule fully concrete, consider an arbitrary state with symbolic bytes:

```text
a0  a1  a2  a3
b0  b1  b2  b3
c0  c1  c2  c3
d0  d1  d2  d3
```

After ShiftRows the state is:

```text
a0  a1  a2  a3
b1  b2  b3  b0
c2  c3  c0  c1
d3  d0  d1  d2
```

Every row uses the same rule $s'_{r,c} = s_{r,(c+r)\bmod 4}$. The top row is copied unchanged, and the other three rows are rotations. Applying InvShiftRows to the second matrix returns the first, which can be checked directly for any row.

## 8. ShiftRows in context

A permutation layer of this kind is often called a P-box, short for permutation box. DES uses a fixed bit-level P-box after its S-boxes. AES uses a byte-level permutation instead, which is one reason it is efficient in software: moving whole bytes is cheap, while moving individual bits is not.

The four rotation offsets 0, 1, 2, and 3 form an arithmetic progression. This choice matters. If two rows used the same offset, bytes from those rows would always stay in the same pair of columns after repeated rounds. The distinct offsets ensure that every row visits every column over successive rounds when combined with MixColumns.

From a mathematical standpoint, ShiftRows is an element of the permutation group on 16 positions. It has order 4, because applying it four times returns the state to its starting arrangement. Its inverse is its third power. Encryption applies it once per round, so after four rounds its net effect on positions alone would cancel, but the intervening SubBytes and MixColumns operations prevent any useful shortcut.

> [!important]+ Permutations alone are not enough
>
> A permutation never changes byte values. If AES used only ShiftRows and MixColumns, it would be linear over $GF(2^8)$ and trivially invertible with linear algebra. SubBytes supplies the nonlinearity that makes the permutation layers meaningful.

## 9. Common errors

- Rotating rows to the right instead of left in the forward direction. This produces a different cipher and will fail the FIPS vector.
- Forgetting that row 3 left by 3 equals right by 1. Getting this wrong still produces a permutation but the wrong one.
- Treating the state as row-major when applying the indexed formula. The row index is the first index in $s_{r,c}$.
- Assuming ShiftRows changes byte values. It does not; it only permutes positions.
- Forgetting to use the inverse direction during decryption.

## 10. Summary

ShiftRows rotates the four rows of the AES state by 0, 1, 2, and 3 byte positions to the left. It is a reversible permutation that moves bytes between columns, and its main purpose is diffusion. The inverse operation rotates the rows to the right. Its correctness is easy to verify against the FIPS 197 round-1 example, where the state after ShiftRows has first column d4, bf, 5d, 30.

## References

- National Institute of Standards and Technology. FIPS 197: Advanced Encryption Standard, Sections 5.1.2 and B.1.1.3. November 2001. https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.197.pdf. Accessed 2026-11-24.
- Daemen, Joan and Rijmen, Vincent. AES Proposal: Rijndael, Section 3.2.2. 1999. https://csrc.nist.gov/CSRC/media/Projects/Cryptographic-Standards-and-Guidelines/documents/aes-development/Rijndael-ammended.pdf. Accessed 2026-11-24.
- National Institute of Standards and Technology. SP 800-38A: Recommendation for Block Cipher Modes of Operation. December 2001. https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-38a.pdf. Accessed 2026-11-24.
- Canteaut, Anne. Lecture notes on block cipher design and diffusion. Current. https://www.rocq.inria.fr/secret/Anne.Canteaut/. Accessed 2026-11-24.
- Python Cryptographic Authority. Python cryptography documentation. Current. https://cryptography.io/en/latest/. Accessed 2026-11-24.
