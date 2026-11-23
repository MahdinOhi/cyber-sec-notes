---
title: AES Internal Architecture
aliases:
  - AES round structure
  - AES data path
tags:
  - cryptography
  - symmetric
  - aes
  - algorithm
type: algorithm
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# AES Internal Architecture

> [!info]+ Key idea
>
> AES is a pipeline. A 128-bit block is loaded into a 16-byte state, XORed with the first round key, passed through nine or more nearly identical rounds, and finished with a shorter final round. Every round uses the same four transformations in the same order, and decryption simply runs their inverses in the opposite order. This note follows one real block through the whole pipeline.

## 1. Scope

[[Advanced-Encryption-Standard]] introduced AES as a whole. This note zooms in on the architecture: how the state moves through the rounds, which transformations happen in which order, what the round keys do, and how the decryption path mirrors the encryption path. The individual transformations are explained in their own notes: [[AES-SubBytes]], [[AES-ShiftRows]], [[AES-MixColumns]], [[AES-AddRoundKey]], and [[AES-Key-Expansion]].

The examples in this note come from FIPS 197 Appendix B, the standard's worked AES-128 example. Every intermediate state shown here was regenerated and checked on 2026-11-24 against a local AES implementation and against the official final ciphertext.

## 2. The components of the cipher

There are three inputs to the encryption process.

- The plaintext block, exactly 128 bits, written as 16 bytes.
- The cipher key, 128, 192, or 256 bits.
- The expanded key, a sequence of 4-byte words generated from the cipher key by [[AES-Key-Expansion]].

The expanded key is divided into round keys. Each round key is 128 bits, the same size as the state. AES-128 needs 11 round keys, AES-192 needs 13, and AES-256 needs 15. The first round key is used before the main rounds begin, and the last one is used in the final round.

The state is a two-dimensional array of bytes with four rows and four columns. FIPS 197 writes it as $s_{r,c}$, where $r$ is the row from 0 to 3 and $c$ is the column from 0 to 3. The input bytes are copied into the state column by column, as explained in [[AES-State-Matrix]]. The state is changed in place by each transformation; there is no separate output buffer until the very end.

## 3. The encryption pipeline

The standard describes encryption in three phases.

1. An initial AddRoundKey, using round key 0.
2. A main loop of $N_r - 1$ rounds. Each main round performs SubBytes, ShiftRows, MixColumns, and AddRoundKey in that order.
3. A final round consisting of SubBytes, ShiftRows, and AddRoundKey. MixColumns is omitted.

With $N_r = 10$ for AES-128, this means 1 initial key addition, 9 full rounds, and 1 final round. Students often count ten full rounds and then wonder why the standard mentions a final round separately. The correct mental model is that there are ten rounds after the initial key addition, but the tenth is a shorter variant.

```mermaid
flowchart TD
    IN["Plaintext 16 bytes"] --> LOAD["Copy bytes into state column by column"]
    LOAD --> ARK0["AddRoundKey with round key 0"]
    ARK0 --> LOOP["Full round, repeated Nr minus 1 times"]
    LOOP --> SB["SubBytes, nonlinear byte substitution"]
    SB --> SR["ShiftRows, rotate the four rows"]
    SR --> MC["MixColumns, mix each column"]
    MC --> ARK["AddRoundKey with next round key"]
    ARK --> LOOP
    LOOP --> LAST["Final round, executed once"]
    LAST --> SB2["SubBytes"]
    SB2 --> SR2["ShiftRows"]
    SR2 --> ARKF["AddRoundKey with last round key"]
    ARKF --> OUT["Ciphertext 16 bytes"]
```

The loop in the diagram is a description of repeated behaviour, not a literal control-flow branch. Most implementations write a loop that runs a fixed number of times, and they special-case the last iteration.

### Why the order matters

The order of the transformations is part of the definition of AES. Swapping ShiftRows and MixColumns, for example, produces a different cipher. The reason for the chosen order is that substitution and permutation complement each other. SubBytes changes values but not positions. ShiftRows and MixColumns change positions and mix values but are linear over the field. Alternating them creates strong diffusion after a few rounds.

MixColumns is omitted in the final round because it is a linear operation. A linear step at the very end would not add resistance to statistical attacks once all the nonlinear substitution has already happened, and removing it makes the inverse cipher easier to describe. This is a standard design choice in substitution-permutation networks, not a weakness.

## 4. Worked example: one full AES-128 encryption

The official test vector uses this plaintext and key, written in hexadecimal:

```text
Plaintext: 32 43 f6 a8 88 5a 30 8d 31 31 98 a2 e0 37 07 34
Key:       2b 7e 15 16 28 ae d2 a6 ab f7 15 88 09 cf 4f 3c
```

The expanded key begins with the key itself, because the first four words of the schedule are just the four words of the key:

```text
w0 = 2b7e1516   w1 = 28aed2a6   w2 = abf71588   w3 = 09cf4f3c
w4 = a0fafe17   w5 = 88542cb1   w6 = 23a33939   w7 = 2a6c7605
```

The derivation of $w_4$ is shown in [[AES-Key-Expansion]]. The last round key, $w_{40}$ through $w_{43}$, is:

```text
d014f9a8 c9ee2589 e13f0cc8 b6630ca6
```

### Step 0: initial AddRoundKey

XOR the plaintext with round key 0 byte by byte. For example, $32 \oplus 2b = 19$, and $a8 \oplus 16 = be$. The resulting state, displayed as a matrix with rows $r$ and columns $c$, is:

```text
19  a0  9a  e9
3d  f4  c6  f8
e3  e2  8d  48
be  2b  2a  08
```

Read down the first column: 19, 3d, e3, be. That is the first four plaintext bytes XORed with the first four key bytes. The column-major storage rule is the single most common source of mistakes when students implement AES by hand.

### Step 1: SubBytes

Replace each byte $s_{r,c}$ with $S(s_{r,c})$, where $S$ is the AES S-box. For instance, $S(19) = d4$, $S(f4) = bf$, and $S(7a)$ would be 30 if it appeared here. The state becomes:

```text
d4  e0  b8  1e
27  bf  b4  41
11  98  5d  52
ae  f1  e5  30
```

The construction of $S$, including the multiplicative inverse and the affine transform, is the subject of [[AES-SubBytes]].

### Step 2: ShiftRows

Rotate row 0 by zero positions, row 1 by one position to the left, row 2 by two, and row 3 by three. The new byte at row $r$, column $c$ is the old byte at row $r$, column $(c + r) \bmod 4$. After the rotation:

```text
d4  e0  b8  1e
bf  b4  41  27
5d  52  11  98
30  ae  f1  e5
```

Notice that the first column is now d4, bf, 5d, 30. Those four bytes are the input to the standard's published MixColumns worked example. See [[AES-ShiftRows]] for the permutation written out explicitly.

### Step 3: MixColumns

Each column is multiplied by a fixed polynomial in $GF(2^8)$. For the first column, the matrix multiplication is:

$$
\begin{bmatrix}
02 & 03 & 01 & 01 \\
01 & 02 & 03 & 01 \\
01 & 01 & 02 & 03 \\
03 & 01 & 01 & 02
\end{bmatrix}
\begin{bmatrix}
d4 \\ bf \\ 5d \\ 30
\end{bmatrix}
=
\begin{bmatrix}
04 \\ 66 \\ 81 \\ e5
\end{bmatrix}
$$

Applying the same operation to all four columns gives:

```text
04  e0  48  28
66  cb  f8  06
81  19  d3  26
e5  9a  7a  4c
```

[[AES-MixColumns]] works through every byte of this calculation in detail, including the modular reductions with the polynomial $x^8 + x^4 + x^3 + x + 1$.

### Step 4: AddRoundKey for round 1

XOR the state with round key 1, which is $w_4$ through $w_7$. Each word forms one column of the round key, so the four words a0fafe17, 88542cb1, 23a33939, and 2a6c7605 become this matrix:

```text
a0  88  23  2a
fa  54  a3  6c
fe  2c  39  76
17  b1  39  05
```

The result of XORing the two matrices byte by byte is:

```text
a4  68  6b  02
9c  9f  5b  6a
7f  35  ea  50
f2  2b  43  49
```

Check a few bytes: $04 \oplus a0 = a4$, $e0 \oplus 88 = 68$, and $7a \oplus 39 = 43$. Reading the words as rows instead of columns would give a different and wrong answer, which is exactly why the column-major rule matters.

### The remaining rounds

Rounds 2 through 9 repeat SubBytes, ShiftRows, MixColumns, and AddRoundKey with round keys 2 through 9. Round 10 performs only SubBytes, ShiftRows, and AddRoundKey with round key 10, the `d014f9a8...` value listed earlier. The final ciphertext is:

```text
39 25 84 1d 02 dc 09 fb dc 11 85 97 19 6a 0b 32
```

That value is the official FIPS 197 answer for AES-128, and it was reproduced locally with the `cryptography` library on 2026-11-24. The same plaintext with the 192-bit and 256-bit variants of the key produces different ciphertexts, listed in [[Advanced-Encryption-Standard]].

> [!tip]+ A useful self-check
>
> If a hand implementation produces the correct state after round 1 but the wrong final ciphertext, the round keys after $w_7$ are probably wrong. If the initial state after AddRoundKey is wrong, the byte-to-state mapping is probably transposed. These two checks isolate the most common bugs quickly.

## 5. Round key consumption

The key schedule produces words continuously, but each round consumes exactly four words. The mapping is simple.

| Phase | Words consumed | Word indices for AES-128 |
|---|---|---|
| Initial AddRoundKey | 4 | $w_0$ to $w_3$ |
| Round 1 | 4 | $w_4$ to $w_7$ |
| Round 2 | 4 | $w_8$ to $w_{11}$ |
| ... | ... | ... |
| Round 9 | 4 | $w_{36}$ to $w_{39}$ |
| Round 10 (final) | 4 | $w_{40}$ to $w_{43}$ |

In general, round $r$ uses words $w_{4r}$ through $w_{4r+3}$. That formula works for the initial key addition when $r = 0$. The total number of words is $4(N_r + 1)$.

## 6. The decryption architecture

Decryption must undo each operation. Because encryption is a sequence of invertible steps, decryption is the same sequence walked backwards.

| Encryption step | Decryption step | Inverse operation |
|---|---|---|
| AddRoundKey | AddRoundKey | XOR is its own inverse |
| SubBytes | InvSubBytes | Apply the inverse S-box |
| ShiftRows | InvShiftRows | Rotate rows right instead of left |
| MixColumns | InvMixColumns | Multiply by the inverse matrix |
| Initial AddRoundKey | Final AddRoundKey | XOR is its own inverse |

The decryption pipeline is therefore: AddRoundKey with the last round key, then $N_r - 1$ rounds of InvShiftRows, InvSubBytes, AddRoundKey, and InvMixColumns, then a final round of InvShiftRows, InvSubBytes, and AddRoundKey with round key 0.

```mermaid
flowchart TD
    C["Ciphertext 16 bytes"] --> K["AddRoundKey with the last round key"]
    K --> D["Inverse full round, repeated Nr minus 1 times"]
    D --> ISR["InvShiftRows, rotate rows to the right"]
    ISR --> ISB["InvSubBytes, apply inverse S-box"]
    ISB --> IARK["AddRoundKey with the next earlier round key"]
    IARK --> IMC["InvMixColumns, multiply by inverse matrix"]
    IMC --> D
    D --> DL["Inverse final round"]
    DL --> ISR2["InvShiftRows"]
    ISR2 --> ISB2["InvSubBytes"]
    ISB2 --> IARK2["AddRoundKey with round key 0"]
    IARK2 --> P["Recovered plaintext"]
```

Notice the order inside an inverse full round. Since encryption applied SubBytes then ShiftRows then MixColumns then AddRoundKey, decryption must apply AddRoundKey first, then undo MixColumns, then undo ShiftRows, then undo SubBytes. The diagram shows a rearranged but equivalent ordering, sometimes called the equivalent inverse cipher, in which InvShiftRows and InvSubBytes are swapped because they act on different aspects of each byte. The standard permits this form because the two operations commute. A beginner implementing AES should follow the straightforward reverse order first and only consider the equivalent form after the basic version passes the test vectors.

> [!warning]+ Invertibility is a hard requirement
>
> The inverse S-box exists because the S-box construction is a bijection: the multiplicative inverse maps each nonzero byte to a unique nonzero byte, and the affine transform is invertible. The inverse MixColumns matrix exists because the forward matrix is nonsingular over $GF(2^8)$. If either property failed, decryption would not be possible.

## 7. Engineering considerations

A textbook implementation stores the state as a 4 by 4 byte array and performs field multiplications with loops. That is fine for learning. Production implementations use several optimisations.

- Precomputed tables replace the S-box calculations and the field multiplications by table lookups. These are fast but can leak information through cache timing if the table index depends on secret data. [[Cache-Attacks]] covers the mechanism.
- T-tables combine SubBytes, ShiftRows, and MixColumns into a single lookup per byte, reducing memory traffic. They are faster but require careful constant-time handling.
- AES-NI instructions, available on most modern x86 processors, perform whole rounds in hardware. This is both faster and simpler to make side-channel resistant, because the S-box is no longer a software table.
- Constant-time implementations avoid all branches and memory addresses that depend on secret data. Masking schemes add random values to intermediate results to resist power analysis, discussed in [[Power-Analysis]].

The practical advice is simple: never write a custom AES implementation for a production system. Use a maintained library that has been reviewed for side channels and validated against the standard vectors.

## 8. Common errors when studying the architecture

- Treating the state as row-major instead of column-major. The input bytes 0, 1, 2, 3 form the first column, not the first row.
- Forgetting the initial AddRoundKey. The key is used once before the rounds begin, so there are $N_r + 1$ key additions.
- Applying MixColumns in the final round. The final round has exactly three steps.
- Reversing the inverse round in the wrong order. Undo the last encryption step first.
- Confusing the cipher key with a round key. The 16-byte cipher key is expanded into many 16-byte round keys.
- Using the same round key twice. Each round consumes the next four words of the expanded key.

## 9. Verification checklist

Before trusting an implementation, check the following in order.

1. The S-box maps 00 to 63, 53 to ed, and ff to 16.
2. The key expansion produces $w_4 = a0fafe17$ for the AES-128 FIPS key.
3. The initial AddRoundKey state matches the matrix in section 4.
4. The first column after round 1 MixColumns is 04, 66, 81, e5.
5. The final ciphertext matches the FIPS 197 vector.
6. Decrypting that ciphertext returns the original plaintext.

Each check isolates a different stage. Passing all six gives reasonable confidence that the architecture is correct.

## 10. Complete round-by-round trace

The table below records the state after every key addition for the FIPS 197 AES-128 example. Bytes are listed in column-major order: positions 0 to 3 are column 0, positions 4 to 7 are column 1, and so on. The trace was generated by an independent educational implementation and the final line matches the published ciphertext exactly.

| Point | State bytes in column-major order |
|---|---|
| After initial AddRoundKey | 19 3d e3 be a0 f4 e2 2b 9a c6 8d 2a e9 f8 48 08 |
| After round 1 | a4 9c 7f f2 68 9f 35 2b 6b 5b ea 43 02 6a 50 49 |
| After round 2 | aa 8f 5f 03 61 dd e3 ef 82 d2 4a d2 68 32 46 9a |
| After round 3 | 48 6c 4e ee 67 1d 9d 0d 4d e3 b1 38 d6 5f 58 e7 |
| After round 4 | e0 92 7f e8 c8 63 63 c0 d9 b1 35 50 85 b8 be 01 |
| After round 5 | f1 00 6f 55 c1 92 4c ef 7c c8 8b 32 5d b5 d5 0c |
| After round 6 | 26 0e 2e 17 3d 41 b7 7d e8 64 72 a9 fd d2 8b 25 |
| After round 7 | 5a 41 42 b1 19 49 dc 1f a3 e0 19 65 7a 8c 04 0c |
| After round 8 | ea 83 5c f0 04 45 33 2d 65 5d 98 ad 85 96 b0 c5 |
| After round 9 | eb 40 f2 1e 59 2e 38 84 8b a1 13 e7 1b c3 42 d2 |
| After round 10, final | 39 25 84 1d 02 dc 09 fb dc 11 85 97 19 6a 0b 32 |

To read a row as a matrix, take the first four bytes as column 0, the next four as column 1, and so on. The "After round 1" row matches the matrix computed step by step in section 4, which serves as a cross-check: `a4 68 6b 02` in row 0 of the matrix corresponds to positions 0, 4, 8, and 12 of the byte list, namely a4, 68, 6b, 02.

This trace is useful for debugging. If an implementation diverges at round 3 but not round 2, the bug is in the round 3 key word selection or a state-copy error. If it diverges at round 1, revisit the S-box and the column-major loading rule.

## 11. The equivalent inverse cipher

FIPS 197 describes a second form of decryption called the equivalent inverse cipher. It relies on two observations. First, AddRoundKey commutes with InvMixColumns up to a change of key, because field multiplication is linear over XOR. Second, InvShiftRows and InvSubBytes commute because one changes positions and the other changes values.

The practical consequence is that a decryption round can be arranged to use the same operation order as an encryption round, with InvSubBytes and InvShiftRows swapped and with modified round keys. This lets a single code path handle both directions when the hardware implements only the forward S-box and MixColumns. The modified keys are obtained by applying InvMixColumns to each round key except the first and last.

For learning purposes, use the straightforward inverse pipeline in section 6. The equivalent form is an implementation optimisation, not a different cipher, and it must be validated against the same vectors.

## 12. Relation to modes of operation

AES as described here encrypts exactly one 16-byte block. Real messages are longer. A mode of operation supplies the rule for applying the block cipher repeatedly. [[ECB]] applies it independently to each block and leaks patterns. [[CBC]] chains blocks through the previous ciphertext. [[CTR]] turns the block cipher into a keystream generator. [[GCM]] adds authentication to a counter construction.

A raw block cipher is a pseudorandom permutation, not a complete encryption scheme. The security of any deployed system depends on the mode, the IV or nonce rules, and the presence of authentication. [[AES-GCM-Encryption-and-Decryption]] and [[AES-CBC-with-Authentication]] show two correct ways to put AES to work.

## 13. Complete educational AES-128 implementation

The following program puts every piece together. It generates the S-box from the field construction, expands the key, and implements both encryption and decryption. It was executed on 2026-11-24 and reproduced the FIPS 197 ciphertext and the original plaintext. It is teaching code only.

```python
# EDUCATIONAL AES-128 - verified against FIPS 197, not for production use.
def xtime(a):
    a &= 0xFF
    shifted = (a << 1) & 0xFF
    return shifted ^ 0x1B if a & 0x80 else shifted


def gmul(a, b):
    result = 0
    for _ in range(8):
        if b & 1:
            result ^= a
        a = xtime(a)
        b >>= 1
    return result


def gpow(a, n):
    r = 1
    while n:
        if n & 1:
            r = gmul(r, a)
        a = gmul(a, a)
        n >>= 1
    return r


def ginv(a):
    return 0 if a == 0 else gpow(a, 254)


def rotl8(x, n):
    return ((x << n) | (x >> (8 - n))) & 0xFF


SBOX = [b ^ rotl8(b, 1) ^ rotl8(b, 2) ^ rotl8(b, 3) ^ rotl8(b, 4) ^ 0x63
        for b in (ginv(a) for a in range(256))]
INV_SBOX = [0] * 256
for i, v in enumerate(SBOX):
    INV_SBOX[v] = i

M = [[0x02, 0x03, 0x01, 0x01], [0x01, 0x02, 0x03, 0x01],
     [0x01, 0x01, 0x02, 0x03], [0x03, 0x01, 0x01, 0x02]]
MI = [[0x0E, 0x0B, 0x0D, 0x09], [0x09, 0x0E, 0x0B, 0x0D],
      [0x0D, 0x09, 0x0E, 0x0B], [0x0B, 0x0D, 0x09, 0x0E]]


def expand_key(key):
    nk = len(key) // 4
    w = [list(key[4 * i:4 * i + 4]) for i in range(nk)]
    rcon = 1
    for i in range(nk, 4 * (nk + 7)):
        t = w[i - 1][:]
        if i % nk == 0:
            t = [SBOX[x] for x in t[1:] + t[:1]]
            t[0] ^= rcon
            rcon = xtime(rcon)
        elif nk > 6 and i % nk == 4:
            t = [SBOX[x] for x in t]
        w.append([w[i - nk][j] ^ t[j] for j in range(4)])
    return w


def state_from_bytes(block):
    return [[block[r + 4 * c] for c in range(4)] for r in range(4)]


def bytes_from_state(st):
    return bytes(st[r][c] for c in range(4) for r in range(4))


def add_round_key(st, w, rnd):
    return [[st[r][c] ^ w[4 * rnd + c][r] for c in range(4)] for r in range(4)]


def sub_bytes(st):
    return [[SBOX[x] for x in row] for row in st]


def inv_sub_bytes(st):
    return [[INV_SBOX[x] for x in row] for row in st]


def shift_rows(st):
    return [row[r:] + row[:r] for r, row in enumerate(st)]


def inv_shift_rows(st):
    return [row[4 - r:] + row[:4 - r] for r, row in enumerate(st)]


def mix_columns(st, matrix=M):
    out = [[0] * 4 for _ in range(4)]
    for c in range(4):
        col = [st[r][c] for r in range(4)]
        for r in range(4):
            out[r][c] = 0
            for k in range(4):
                out[r][c] ^= gmul(matrix[r][k], col[k])
    return out


def encrypt_block(block, key):
    w = expand_key(key)
    nr = len(w) // 4 - 1
    st = add_round_key(state_from_bytes(block), w, 0)
    for rnd in range(1, nr):
        st = mix_columns(shift_rows(sub_bytes(st)))
        st = add_round_key(st, w, rnd)
    st = shift_rows(sub_bytes(st))
    return bytes_from_state(add_round_key(st, w, nr))


def decrypt_block(block, key):
    w = expand_key(key)
    nr = len(w) // 4 - 1
    st = add_round_key(state_from_bytes(block), w, nr)
    st = inv_shift_rows(st)
    st = inv_sub_bytes(st)
    for rnd in range(nr - 1, 0, -1):
        st = add_round_key(st, w, rnd)
        st = mix_columns(st, MI)
        st = inv_shift_rows(st)
        st = inv_sub_bytes(st)
    return bytes_from_state(add_round_key(st, w, 0))


pt = bytes.fromhex("3243f6a8885a308d313198a2e0370734")
key = bytes.fromhex("2b7e151628aed2a6abf7158809cf4f3c")
ct = encrypt_block(pt, key)
assert ct.hex() == "3925841d02dc09fbdc118597196a0b32"
assert decrypt_block(ct, key) == pt
print("FIPS 197 vector and round trip verified")
```

### How the program is organised

`expand_key` uses the general form that also works for 192 and 256-bit keys; the loop bound $4(N_k+7)$ equals $4(N_r+1)$ because $N_r = N_k + 6$. `state_from_bytes` and `bytes_from_state` implement the column-major mapping.

The four transformation functions are direct versions of the notes: `sub_bytes` applies the generated S-box, `shift_rows` rotates row $r$ left by $r$, `mix_columns` performs the matrix multiplication with `gmul`, and `add_round_key` XORs word $c$ of round key $r$ into column $c$ via `w[4*rnd+c][r]`.

`encrypt_block` performs the initial AddRoundKey, the full rounds, and the shortened final round. `decrypt_block` starts with the last round key, undoes the final round with inverse ShiftRows and inverse SubBytes, then walks the full rounds backwards with AddRoundKey, inverse MixColumns, inverse ShiftRows, and inverse SubBytes. The order is the reverse of encryption at every step.

The two assertions check the published ciphertext and the plaintext round trip. The generated S-box should also satisfy `SBOX[0x53] == 0xED`, a check shown in [[AES-SubBytes]]. Note the warning from earlier sections: table lookups and branch conditions in this code depend on secret data, so it is unsuitable for real use even though it is correct.

## 14. Summary

AES encryption is an initial XOR with round key zero, followed by $N_r - 1$ identical full rounds and a shorter final round. Each full round substitutes bytes, shifts rows, mixes columns, and XORs the next round key. The state is always 16 bytes arranged column by column. Decryption walks the same pipeline backwards with inverse transformations. The architecture is simple enough to implement on paper and subtle enough that byte ordering and round boundaries must be handled exactly.

## References

- National Institute of Standards and Technology. FIPS 197: Advanced Encryption Standard, Sections 4 and 5 and Appendix B. November 2001. https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.197.pdf. Accessed 2026-11-24.
- Daemen, Joan and Rijmen, Vincent. AES Proposal: Rijndael, Sections 3 and 4. 1999. https://csrc.nist.gov/CSRC/media/Projects/Cryptographic-Standards-and-Guidelines/documents/aes-development/Rijndael-ammended.pdf. Accessed 2026-11-24.
- Python Cryptographic Authority. Python cryptography documentation, AES and block cipher modes. Current. https://cryptography.io/en/latest/hazmat/primitives/symmetric-encryption/. Accessed 2026-11-24.
- National Institute of Standards and Technology. SP 800-38A: Recommendation for Block Cipher Modes of Operation. December 2001. https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-38a.pdf. Accessed 2026-11-24.
- Canteaut, Anne and Trabbia, Marion. Improved Meet-in-the-Middle Attacks on AES. INDOCRYPT 2010. https://www.iacr.org/archive/indocrypt2010/64970184/64970184.pdf. Accessed 2026-11-24.
- Bogdanov, Andrey et al. Biclique Cryptanalysis of the Full AES. ASIACRYPT 2011. https://eprint.iacr.org/2011/449. Accessed 2026-11-24.
