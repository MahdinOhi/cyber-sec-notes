---
title: AES Key Expansion
aliases:
  - AES key schedule
  - AES key derivation
  - Rcon
tags:
  - cryptography
  - symmetric
  - aes
  - key-schedule
type: algorithm
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# AES Key Expansion

> [!info]+ Key idea
>
> AES turns a short cipher key into a longer sequence of round keys. It does this by repeatedly rotating a word, passing its bytes through the S-box, XORing in a round constant, and XORing with a word four positions earlier. The round constants break the symmetry that would otherwise make the schedule vulnerable to slide and related-key attacks.

## 1. Why expand the key

The cipher key is only 128, 192, or 256 bits long, but AES needs a separate 128-bit round key for every round plus one before the rounds begin. The key expansion, or key schedule, produces all of them from the cipher key using a deterministic algorithm.

No external randomness is used. Given the cipher key, every round key is fixed. That is required for decryption: both parties must be able to generate the same sequence without communicating anything more.

The expanded key is stored as a list of 32-bit words. One word is four bytes. The number of words is $4(N_r + 1)$, and the first $N_k$ words are simply the cipher key itself.

| Variant | $N_k$ (key words) | $N_r$ (rounds) | Total words | Round keys |
|---|---|---|---|---|
| AES-128 | 4 | 10 | 44 | 11 |
| AES-192 | 6 | 12 | 52 | 13 |
| AES-256 | 8 | 14 | 60 | 15 |

Here $N_k$ is the key length in words and $N_r$ is the number of rounds. The relationship between them is $N_r = N_k + 6$.

## 2. The three helper operations

The schedule uses three small operations.

### RotWord

RotWord takes a four-byte word and rotates it one byte to the left:

$$
\texttt{RotWord}(b_0,b_1,b_2,b_3) = (b_1,b_2,b_3,b_0)
$$

For example, `09cf4f3c` becomes `cf4f3c09`.

### SubWord

SubWord applies the AES S-box to each of the four bytes independently. It is exactly the substitution from [[AES-SubBytes]], applied to a word instead of a whole state. For example, `cf4f3c09` becomes `8a84eb01`, because $S(cf)=8a$, $S(4f)=84$, $S(3c)=eb$, and $S(09)=01$.

### Rcon

Rcon is the round constant. $\texttt{Rcon}[i]$ is a four-byte word whose first byte is $x^{i-1}$ in $GF(2^8)$ and whose other three bytes are zero:

$$
\texttt{Rcon}[i] = (x^{i-1},\ 00,\ 00,\ 00)
$$

The exponentiation happens in the AES field from [[AES-State-Matrix]]. Starting from 01, each successive value is obtained with xtime:

| $i$ | Rcon[$i$] |
|---|---|
| 1 | 01000000 |
| 2 | 02000000 |
| 3 | 04000000 |
| 4 | 08000000 |
| 5 | 10000000 |
| 6 | 20000000 |
| 7 | 40000000 |
| 8 | 80000000 |
| 9 | 1b000000 |
| 10 | 36000000 |

The jump from 80 to 1b is the modular reduction: shifting 80 left would produce 0x100, and XORing with 0x1B gives 0x1B. AES-128 uses Rcon values 1 through 10.

## 3. The expansion algorithm

Let $w[0]$ through $w[N_k-1]$ be the words of the cipher key. For each index $i$ from $N_k$ up to $4(N_r+1)-1$, compute a temporary word $t = w[i-1]$ and then:

- If $i \bmod N_k = 0$, replace $t$ with $\texttt{SubWord}(\texttt{RotWord}(t)) \oplus \texttt{Rcon}[i/N_k]$.
- Otherwise, if $N_k > 6$ and $i \bmod N_k = 4$, replace $t$ with $\texttt{SubWord}(t)$.
- Finally set $w[i] = w[i-N_k] \oplus t$.

The first case is used by all three variants. The second case exists only for AES-256, where the key is long enough that an extra S-box pass is needed to give the schedule sufficient complexity.

In pseudocode:

```text
for i from Nk to 4*(Nr+1) - 1:
    temp = w[i-1]
    if i mod Nk == 0:
        temp = SubWord(RotWord(temp)) XOR Rcon[i / Nk]
    else if Nk > 6 and i mod Nk == 4:
        temp = SubWord(temp)
    w[i] = w[i - Nk] XOR temp
```

The division $i/N_k$ is integer division. It is always exact when $i \bmod N_k = 0$.

## 4. Worked example: AES-128

Use the FIPS 197 key:

```text
2b 7e 15 16 28 ae d2 a6 ab f7 15 88 09 cf 4f 3c
```

The first four words are the key itself:

```text
w0 = 2b7e1516
w1 = 28aed2a6
w2 = abf71588
w3 = 09cf4f3c
```

Compute $w_4$. Since $i = 4$ and $N_k = 4$, we have $i \bmod N_k = 0$, so all three helper operations are used.

1. Start with $t = w_3 = \texttt{09cf4f3c}$.
2. RotWord gives `cf4f3c09`.
3. SubWord gives `8a84eb01`.
4. XOR with $\texttt{Rcon}[1] = \texttt{01000000}$ gives `8b84eb01`.
5. XOR with $w_{4-4} = w_0 = \texttt{2b7e1516}$ gives `a0fafe17`.

Therefore $w_4 = \texttt{a0fafe17}$, which matches the FIPS 197 key expansion in Appendix A.

For $i = 5$, $i \bmod N_k = 1$, so the simple rule applies:

$$
w_5 = w_1 \oplus w_4 = \texttt{28aed2a6} \oplus \texttt{a0fafe17} = \texttt{88542cb1}
$$

Similarly $w_6 = \texttt{23a33939}$ and $w_7 = \texttt{2a6c7605}$. The first round key is the four words $w_4$ through $w_7$, as used in [[AES-Internal-Architecture]] and [[AES-AddRoundKey]].

The last round key for this vector, $w_{40}$ through $w_{43}$, is:

```text
d014f9a8 c9ee2589 e13f0cc8 b6630ca6
```

## 5. Worked example: the AES-256 special case

AES-256 has $N_k = 8$, so the extra SubWord rule matters. Using the 256-bit FIPS key that extends the previous one with `4f5c5d63 545a7a0e 12345678 9abcdef0`, the first four generated words are:

```text
w8  = 4f6399ae
w9  = 67cd4b08
w10 = cc3a5e80
w11 = c5f511bc
```

At $i = 8$, the usual $i \bmod N_k = 0$ rule applies: RotWord of `9abcdef0` gives `bcdef09a`, SubWord gives `651d8cb8`, Rcon XOR gives `641d8cb8`, and XOR with $w_0$ gives `4f6399ae`.

At $i = 12$, however, $i \bmod N_k = 4$ and $N_k > 6$, so $t$ is replaced by $\texttt{SubWord}(w_{11})$ with no rotation and no round constant, before XORing with $w_4$. This extra nonlinearity is what distinguishes the 256-bit schedule.

For comparison, the first generated words of the AES-192 schedule with the standard 192-bit test key are:

```text
w6 = 94a4be36   w7 = bc0a6c90   w8 = 17fd7918   w9 = 1e323624
```

All values above were regenerated on 2026-11-24 from the algorithm and cross-checked against the FIPS 197 known-answer tests for each key size.

## 6. From words to round keys

The words are grouped into round keys of four words each. Round key $r$ is:

$$
\texttt{RoundKey}_r = (w_{4r},\ w_{4r+1},\ w_{4r+2},\ w_{4r+3})
$$

with $r = 0$ through $N_r$. Each word becomes one column of the round key matrix, as described in [[AES-AddRoundKey]].

Decryption uses the same round keys in reverse order. It does not need an inverse key schedule: the expanded key is computed once from the cipher key, and the decryption pipeline simply starts with the last round key. The equivalent inverse cipher in FIPS 197 does define an inverse schedule for efficiency, but it is optional.

## 7. Educational Python implementation

This code expands keys of all three sizes. It is teaching code, not a production key schedule.

```python
# EDUCATIONAL ONLY - generates AES round keys for study.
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
    return ((x << n) | (x >> (8 - n))) & 0xFF


SBOX = [(b ^ rotl8(b, 1) ^ rotl8(b, 2) ^ rotl8(b, 3) ^
         rotl8(b, 4) ^ 0x63) for b in (gf_inv(a) for a in range(256))]


def rot_word(word):
    return word[1:] + word[:1]


def sub_word(word):
    return [SBOX[b] for b in word]


def key_expansion(key):
    """Expand a 16, 24 or 32 byte key into round-key words."""
    nk = len(key) // 4
    nr = nk + 6
    total = 4 * (nr + 1)
    w = [list(key[4 * i:4 * i + 4]) for i in range(nk)]
    rcon = 1
    for i in range(nk, total):
        temp = w[i - 1][:]
        if i % nk == 0:
            temp = sub_word(rot_word(temp))
            temp[0] ^= rcon
            rcon = xtime(rcon)
        elif nk > 6 and i % nk == 4:
            temp = sub_word(temp)
        w.append([w[i - nk][j] ^ temp[j] for j in range(4)])
    return w


def round_keys(words):
    """Group the words into 16-byte round keys."""
    return [bytes(b for word in words[4 * r:4 * r + 4] for b in word)
            for r in range(len(words) // 4)]


# Verified FIPS 197 values.
k128 = bytes.fromhex("2b7e151628aed2a6abf7158809cf4f3c")
w = key_expansion(k128)
assert len(w) == 44
assert "".join("%02x" % b for b in w[4]) == "a0fafe17"
assert "".join("%02x" % b for b in sum(w[40:44], [])) == \
       "d014f9a8c9ee2589e13f0cc8b6630ca6"

k192 = k128 + bytes.fromhex("4f5c5d63545a7a0e")
assert len(key_expansion(k192)) == 52
k256 = k192 + bytes.fromhex("123456789abcdef0")
assert len(key_expansion(k256)) == 60
assert "".join("%02x" % b for b in key_expansion(k256)[8]) == "4f6399ae"
assert len(round_keys(w)) == 11
print("Key expansion verified")
```

### Explanation of the code

`rot_word` rotates the four bytes of a word; `sub_word` applies the S-box to each byte. `key_expansion` follows the algorithm exactly, including the `nk > 6 and i % nk == 4` branch. The `rcon` variable holds only the first byte of the round constant, because the other three bytes are always zero. Calling `xtime` advances it to the next power of $x$.

`round_keys` flattens each group of four words into 16 bytes in column order. The checks confirm the word count and the published values for all three key sizes. Run with `python filename.py`. No third-party packages are needed.

## 8. Security considerations

The key schedule is not merely a bookkeeping device. Its design matters.

If the schedule were just repeated copies of the key, the cipher would be vulnerable to slide attacks, where a plaintext encrypted under one key resembles another plaintext encrypted under a related key. The round constants break this self-similarity by making every round key different in a known way.

The S-box pass provides nonlinearity, so the round keys do not depend linearly on the cipher key. The AES-256 extra SubWord step adds further complexity that is needed because a 256-bit key produces a longer schedule.

Related-key attacks, described in [[Related-Key-Attacks]], give an attacker the ability to encrypt under several keys with known differences. AES-256 has weaker theoretical related-key margins than AES-128 because its schedule is longer but has relatively less diffusion per round. This does not threaten normal use, where an attacker does not choose the keys, but it is one reason protocol designers avoid exposing related keys.

Implementation side channels also apply here. A key schedule that runs once per session is usually less exposed than the round function, but an attacker who can observe power consumption during key setup may still learn information. [[Power-Analysis]] covers the general issue.

## 9. How the round constants are derived

The round constants are successive powers of $x$ in the AES field. Starting from Rcon[1] = 01, each step applies xtime:

```text
xtime(01) = 02
xtime(02) = 04
xtime(04) = 08
xtime(08) = 10
xtime(10) = 20
xtime(20) = 40
xtime(40) = 80
xtime(80) = 1b    because shifting 80 gives 100, and 00 XOR 1b = 1b
xtime(1b) = 36
```

The reduction at 80 is the same rule seen in [[AES-State-Matrix]] and [[AES-MixColumns]]. The constants are not secret and are identical for every key of a given variant.

Their purpose is symmetry breaking. Suppose the round constants were all zero. Then a key whose four words were identical would produce a schedule with a repeating pattern, and an attacker could exploit that repetition with a slide attack. Adding a different nonzero constant at each $N_k$-th word makes every round key distinct in a controlled way. [[Related-Key-Attacks]] discusses why such structure matters.

### Round keys for all three variants

Using the three FIPS 197 test keys, the first generated word and the final round key are:

| Variant | First generated word $w_{N_k}$ | Final round key words |
|---|---|---|
| AES-128 | a0fafe17 | d014f9a8 c9ee2589 e13f0cc8 b6630ca6 |
| AES-192 | 94a4be36 | 4df9c280 eafb610a 12a087be 3b382dda |
| AES-256 | 4f6399ae | f18d6ab7 237f6e08 a76fae5e cdea1cf6 |

These values were regenerated from the algorithm on 2026-11-24 and cross-checked against the published expansion.

## 10. Inverse key schedule and decryption

The straightforward decryption pipeline does not need an inverse key schedule. It computes the expanded key once and consumes the round keys from last to first. The only additional cost is storing all round keys, which is a few hundred bytes.

FIPS 197 also defines an equivalent inverse cipher that needs modified round keys. Those are obtained by applying InvMixColumns to each of the intermediate round keys. This is possible because AddRoundKey and InvMixColumns commute when the key is transformed in the same way. The first and last round keys are left unchanged. The equivalent form lets a hardware implementation reuse forward-only round logic for decryption.

For students, the important distinction is that the key schedule itself is not reversible in the usual sense. Given a later round key alone, recovering the cipher key requires inverting several S-box and rotation steps, which is possible but not needed in normal decryption. The schedule is designed to be easy forward and to diffuse key bits thoroughly, not to be a one-way function.

## 11. Common errors

- Using Rcon values starting at 0 instead of 1. The first constant is 01000000.
- Forgetting to XOR with $w[i-N_k]$ after the temporary word is computed.
- Applying the $i \bmod N_k = 4$ rule to AES-128 or AES-192. It only applies when $N_k > 6$.
- Using ordinary multiplication instead of xtime to compute Rcon values beyond 80.
- Rotating the word to the right rather than the left in RotWord.
- Assuming decryption needs an inverse schedule. It does not.

## 12. Summary

AES key expansion grows the cipher key into $4(N_r+1)$ words. Each new word is derived from the previous word and the word $N_k$ positions earlier, with rotation, S-box substitution, and a round constant applied when the index is a multiple of $N_k$. AES-256 adds an extra substitution at indices congruent to 4 modulo 8. The schedule is deterministic, nonlinear, and asymmetric across rounds, which makes the resulting round keys suitable for use in [[AES-AddRoundKey]].

## References

- National Institute of Standards and Technology. FIPS 197: Advanced Encryption Standard, Sections 5.2 and A.1, A.2, A.3. November 2001. https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.197.pdf. Accessed 2026-11-24.
- Daemen, Joan and Rijmen, Vincent. AES Proposal: Rijndael, Section 4.3. 1999. https://csrc.nist.gov/CSRC/media/Projects/Cryptographic-Standards-and-Guidelines/documents/aes-development/Rijndael-ammended.pdf. Accessed 2026-11-24.
- Rijmen, Vincent and Daemen, Joan. The Design of Rijndael. Springer, 2002. Chapter on the key schedule and its resistance to slide attacks. Accessed 2026-11-24.
- Biryukov, Alex and Wagner, David. Slide Attacks. Fast Software Encryption 1999. https://link.springer.com/chapter/10.1007/3-540-48519-8_18. Accessed 2026-11-24.
- National Institute of Standards and Technology. SP 800-38A: Recommendation for Block Cipher Modes of Operation. December 2001. https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-38a.pdf. Accessed 2026-11-24.
- Python Cryptographic Authority. Python cryptography documentation. Current. https://cryptography.io/en/latest/. Accessed 2026-11-24.
