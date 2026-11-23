---
title: AES AddRoundKey
aliases:
  - AES key addition
tags:
  - cryptography
  - symmetric
  - aes
type: algorithm
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# AES AddRoundKey

> [!info]+ Key idea
>
> AddRoundKey XORs the 16-byte state with a 16-byte round key. It is the simplest AES step, yet it is the only step that uses the secret key. XOR is its own inverse, so the same operation both applies and removes a round key. The round keys themselves are produced by [[AES-Key-Expansion]].

## 1. What the transformation does

AddRoundKey combines the current state with a round key using the bitwise XOR operation. If the state byte at row $r$, column $c$ is $s_{r,c}$ and the round key byte at the same position is $k_{r,c}$, then the new state byte is:

$$
s'_{r,c} = s_{r,c} \oplus k_{r,c}
$$

The operation is applied to all 16 bytes at once. It adds nothing to the size of the block and it moves no bytes. It happens once before the main rounds, once at the end of every full round, and once in the final round.

In total, AES-128 performs 11 key additions, AES-192 performs 13, and AES-256 performs 15. The number is always $N_r + 1$, where $N_r$ is the number of rounds.

## 2. Why XOR works in both directions

XOR has a special algebraic property: applying it twice with the same value returns the original.

$$
a \oplus k \oplus k = a
$$

This follows from the fact that $k \oplus k = 0$ and $a \oplus 0 = a$. In the language of [[AES-State-Matrix]], XOR is addition in $GF(2^8)$, and every element is its own additive inverse, so subtraction and addition are the same operation.

The practical consequence is elegant. Encryption uses AddRoundKey with round key $r$. Decryption uses AddRoundKey with the same round key $r$, just at the corresponding point in the reversed pipeline. There is no separate "subtract round key" transformation. This is why the decryption table in [[AES-Internal-Architecture]] lists AddRoundKey as its own inverse.

## 3. How round keys are laid out

The expanded key is a sequence of 32-bit words. Each round key consists of four consecutive words. A word becomes one column of the round key matrix, with its first byte in row 0 and its last byte in row 3.

For round $r$, the four words are $w_{4r}$, $w_{4r+1}$, $w_{4r+2}$, and $w_{4r+3}$. If word $w_{4r+c}$ contains bytes $(b_0, b_1, b_2, b_3)$, then:

$$
k_{i,c} = b_i
$$

This is exactly the same column-major convention used when loading the plaintext into the state in [[AES-State-Matrix]]. The consistency is deliberate: it makes the XOR a simple byte-to-byte operation with no index rearrangement.

> [!warning]+ A frequent source of wrong answers
>
> Writing the four words of a round key as four rows instead of four columns produces a transposed round key. The S-box and MixColumns may still be correct, but the ciphertext will be wrong. Always confirm the round key layout against the known answer before debugging later rounds.

## 4. Worked examples

### Initial AddRoundKey

The FIPS 197 AES-128 test vector starts with this plaintext state, loaded column by column:

```text
32  88  31  e0
43  5a  31  37
f6  30  98  07
a8  8d  a2  34
```

The initial round key is the cipher key itself, split into four words:

```text
2b  28  ab  09
7e  ae  f7  cf
15  d2  15  4f
16  a6  88  3c
```

XORing the two matrices byte by byte gives the state after the initial AddRoundKey:

```text
19  a0  9a  e9
3d  f4  c6  f8
e3  e2  8d  48
be  2b  2a  08
```

Check the first byte: $32 \oplus 2b = 19$. Check the byte at row 3, column 0: $a8 \oplus 16 = be$. Both match the verified FIPS trace in [[AES-Internal-Architecture]].

### AddRoundKey for round 1

After SubBytes, ShiftRows, and MixColumns in round 1, the state is:

```text
04  e0  48  28
66  cb  f8  06
81  19  d3  26
e5  9a  7a  4c
```

Round key 1 consists of words $w_4$ through $w_7$:

```text
a0  88  23  2a
fa  54  a3  6c
fe  2c  39  76
17  b1  39  05
```

The XOR result is:

```text
a4  68  6b  02
9c  9f  5b  6a
7f  35  ea  50
f2  2b  43  49
```

For example, $04 \oplus a0 = a4$, $9a \oplus b1 = 2b$, and $4c \oplus 05 = 49$. These values match the standard's worked example.

### Removing a round key during decryption

If a decryption routine receives the state `a4 68 6b 02` in row 0 and XORs it with the same round key row `a0 88 23 2a`, it recovers `04 e0 48 28`, the value before the key addition. No inversion logic is needed.

## 5. The security role of key addition

The other three AES transformations are public and fixed. Given the S-box, the shift offsets, and the MixColumns matrix, anyone can compute them. If AES consisted only of those steps, it would be a fixed permutation with no secret at all, and encryption would offer no confidentiality.

AddRoundKey is the point where the secret key enters the data path. Each round mixes a different slice of the expanded key into the state, so after the first round the intermediate values depend on the key, and the nonlinearity of SubBytes then makes that dependence complex. This is the mechanism by which AES achieves key-dependent behaviour.

The initial key addition is sometimes called key whitening. It ensures that the cipher does not begin by applying only public transformations to the plaintext. The final key addition similarly ensures that the last operation before the output depends on the key. Both properties are useful against certain attacks.

## 6. Relationship to other designs

XORing data with a key stream is also the basic operation of a stream cipher. The difference is that AES uses it on a block state at specific round boundaries, with the state heavily transformed between key additions. See [[Stream-Ciphers]] for the contrasting model and [[One-Time-Pad]] for the theoretical ideal that a perfectly random, single-use XOR key would provide.

Feistel ciphers such as [[Blowfish]] and [[Twofish]] also use XOR to combine round function output with one half of the block. The idea of mixing key material with data using XOR is therefore a common design pattern, not unique to AES.

## 7. Educational Python implementation

This teaching code applies and removes round keys. It uses the same state representation as the other transformation notes: a list of four rows.

```python
# EDUCATIONAL ONLY - demonstrates AES round key XOR.
def add_round_key(state, round_key):
    """XOR a 4x4 state with a 4x4 round key."""
    return [[state[r][c] ^ round_key[r][c] for c in range(4)]
            for r in range(4)]


def words_to_round_key(words):
    """Turn four 4-byte words into a 4x4 key with one word per column."""
    assert len(words) == 4 and all(len(w) == 4 for w in words)
    return [[words[c][r] for c in range(4)] for r in range(4)]


# Verified FIPS 197 values.
plaintext_state = [[0x32, 0x88, 0x31, 0xE0],
                   [0x43, 0x5A, 0x31, 0x37],
                   [0xF6, 0x30, 0x98, 0x07],
                   [0xA8, 0x8D, 0xA2, 0x34]]

key0 = words_to_round_key([
    [0x2B, 0x7E, 0x15, 0x16],
    [0x28, 0xAE, 0xD2, 0xA6],
    [0xAB, 0xF7, 0x15, 0x88],
    [0x09, 0xCF, 0x4F, 0x3C],
])

expected0 = [[0x19, 0xA0, 0x9A, 0xE9],
             [0x3D, 0xF4, 0xC6, 0xF8],
             [0xE3, 0xE2, 0x8D, 0x48],
             [0xBE, 0x2B, 0x2A, 0x08]]

after0 = add_round_key(plaintext_state, key0)
assert after0 == expected0
assert add_round_key(after0, key0) == plaintext_state   # self-inverse

key1 = words_to_round_key([
    [0xA0, 0xFA, 0xFE, 0x17],
    [0x88, 0x54, 0x2C, 0xB1],
    [0x23, 0xA3, 0x39, 0x39],
    [0x2A, 0x6C, 0x76, 0x05],
])

before1 = [[0x04, 0xE0, 0x48, 0x28],
           [0x66, 0xCB, 0xF8, 0x06],
           [0x81, 0x19, 0xD3, 0x26],
           [0xE5, 0x9A, 0x7A, 0x4C]]
expected1 = [[0xA4, 0x68, 0x6B, 0x02],
             [0x9C, 0x9F, 0x5B, 0x6A],
             [0x7F, 0x35, 0xEA, 0x50],
             [0xF2, 0x2B, 0x43, 0x49]]
assert add_round_key(before1, key1) == expected1
print("AddRoundKey verified")
```

### Explanation of the code

`add_round_key` is a straightforward nested comprehension over all 16 positions. `words_to_round_key` converts the flat word representation into the matrix representation: word $c$ supplies column $c$, so the byte at row $r$, column $c$ is `words[c][r]`.

The self-checks verify the initial key addition, the round-1 key addition, and the self-inverse property. Run with `python filename.py`. No packages are needed.

## 8. Key whitening

Applying key material before the first round and after the last is called whitening. The initial XOR in AES means the S-box never sees a raw plaintext byte; it sees a byte that already depends on the key. The final XOR means the output bytes depend on the key directly, not only through the last S-box.

Whitening is useful against attacks that need to control the input to the first nonlinear layer. If the first operation were a public S-box, an attacker could choose plaintext bytes and know exactly which S-box entries would be used. With an initial key XOR, the actual S-box input is unknown without the key. The same reasoning applies in reverse at the end of the cipher.

Some ciphers use whitening more explicitly. [[Twofish]] and [[Camellia]] both describe their initial and final XOR operations as whitening steps.

## 9. Relationship to the one-time pad

XORing data with a secret value is the defining operation of a [[One-Time-Pad]]. If the XOR value were as long as the message, truly random, and never reused, the result would be information-theoretically secure. AES cannot do that with a short key, so it generates a key-dependent pseudorandom sequence through ten or more rounds and uses that to mask the data.

The contrast is instructive. A one-time pad gets its security from the randomness and length of the pad. AES gets its security from the computational difficulty of recovering the key or distinguishing the round transformations from random. Both use XOR, but their security arguments are completely different. [[Information-Theoretic-Security]] and [[Computational-Security]] develop this distinction.

This also explains why key reuse is fatal in stream ciphers such as [[ChaCha20]] but not inherently fatal in a block cipher used with a proper mode. The block cipher's round structure makes different plaintexts produce different intermediate states even under the same key.

## 10. A final-round example

The last key addition in the AES-128 FIPS example uses round key 10:

```text
d0  14  f9  a8
c9  ee  25  89
e1  3f  0c  c8
b6  63  0c  a6
```

The state immediately before this addition, after SubBytes and ShiftRows in round 10, is:

```text
e9  cb  3d  af
31  32  2e  09
7d  2c  89  07
b5  72  5f  94
```

XORing them byte by byte gives the final ciphertext state:

```text
39  02  dc  19
25  dc  11  6a
84  09  85  0b
1d  fb  97  32
```

Read in column-major order, that is `39 25 84 1d 02 dc 09 fb dc 11 85 97 19 6a 0b 32`, the official FIPS 197 ciphertext. These intermediate values were regenerated locally and provide another check point for an implementation.

## 11. Common errors

- Using the cipher key for every round instead of the expanded round keys.
- Writing round key words as rows rather than columns.
- Forgetting the initial AddRoundKey before the first round.
- Trying to write an inverse function for decryption. XOR with the same key is already the inverse.
- Mixing up byte order when converting a word like a0fafe17 into its four bytes. The first byte, a0, belongs in row 0.

## 12. Summary

AddRoundKey XORs the state with a round key of the same size. It is performed $N_r + 1$ times and is the only AES step involving the secret key. Because XOR is self-inverse, the same operation is used in encryption and decryption. The round key is arranged in four words, each forming one column, which matches the state layout. The FIPS 197 examples show the plaintext becoming `19 a0 9a e9` in row 0 after the initial addition, and the round-1 state becoming `a4 68 6b 02` in row 0.

## References

- National Institute of Standards and Technology. FIPS 197: Advanced Encryption Standard, Sections 5.1.4 and B.1.1.5. November 2001. https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.197.pdf. Accessed 2026-11-24.
- Daemen, Joan and Rijmen, Vincent. AES Proposal: Rijndael, Section 3.2.4. 1999. https://csrc.nist.gov/CSRC/media/Projects/Cryptographic-Standards-and-Guidelines/documents/aes-development/Rijndael-ammended.pdf. Accessed 2026-11-24.
- National Institute of Standards and Technology. SP 800-38A: Recommendation for Block Cipher Modes of Operation. December 2001. https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-38a.pdf. Accessed 2026-11-24.
- Shannon, Claude E. Communication Theory of Secrecy Systems. Bell System Technical Journal, 1949. Background on the role of key mixing and confusion. Accessed 2026-11-24.
- Python Cryptographic Authority. Python cryptography documentation. Current. https://cryptography.io/en/latest/. Accessed 2026-11-24.
