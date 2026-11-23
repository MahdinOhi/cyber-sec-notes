---
title: Hill Cipher
aliases:
  - Hill Cipher
  - Matrix Substitution Cipher
tags:
  - cryptography
  - classical
  - cipher
type: algorithm
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Hill Cipher

> [!info]+ Key idea
>
> The Hill cipher encrypts blocks of letters by multiplying a numeric vector by a matrix modulo 26. It hides single-letter and digraph frequencies through linear diffusion, but because the whole system is linear, a known-plaintext attack solves for the key matrix with basic linear algebra.

## What this note covers

This note explains the Hill cipher, its matrix arithmetic over the integers modulo 26, the invertibility condition on the key matrix, a full worked encryption and decryption example, a Python educational implementation, and the known-plaintext attack that breaks it. It shows why linear diffusion without non-linear confusion is insecure.

The note belongs to the classical section ([[Classical-Cryptography]]), follows [[Playfair-Cipher]], and leads to [[Transposition-Ciphers]] and [[One-Time-Pad]]. It uses [[Modular-Arithmetic]] and [[Multiplicative-Inverses]], plus basic matrix algebra.

## History and idea

The Hill cipher was invented by Lester S. Hill in 1929. It was the first cipher to use linear algebra in a serious way. Instead of substituting one letter at a time, it treats a block of $m$ letters as a vector and multiplies it by an $m \times m$ matrix modulo 26.

This gives genuine diffusion across the block: each output letter depends on every input letter in the block. For a block size of 3, a single plaintext letter influences all three ciphertext letters. That is a real improvement over the Caesar, substitution, and Vigenere ciphers, which process letters independently or in small fixed pairs.

The fatal flaw is that the transformation is entirely linear. Linear systems are solved easily with matrix algebra, so a small amount of known plaintext reveals the key. Modern ciphers therefore combine linear diffusion with non-linear substitution, an idea formalised in [[Confusion-and-Diffusion]] and realised in [[Advanced-Encryption-Standard]].

## Mathematical setup

Map letters to numbers A = 0 through Z = 25. A block of $m$ letters becomes a column vector $\mathbf{p}$ in $\mathbb{Z}_{26}^m$, the set of $m$-element vectors whose entries are integers modulo 26.

The key is an $m \times m$ matrix $K$ with entries in $\mathbb{Z}_{26}$. Encryption is:

\[
\mathbf{c} = K\mathbf{p} \bmod 26
\]

where $\mathbf{c}$ is the ciphertext vector. Decryption requires the inverse matrix $K^{-1}$ modulo 26:

\[
\mathbf{p} = K^{-1}\mathbf{c} \bmod 26
\]

The matrix $K$ must be invertible modulo 26. A square matrix over a ring is invertible if and only if its determinant has a multiplicative inverse in that ring. For modulo 26, this means:

\[
\gcd(\det(K), 26) = 1
\]

Since $26 = 2 \times 13$, the determinant must be odd and not divisible by 13. If this condition fails, the matrix has no inverse and decryption is impossible. Note that $\mathbb{Z}_{26}$ is not a field (because 26 is not prime), which makes matrix inversion slightly subtler than over a prime modulus; see [[Fields]] and [[Finite-Fields]].

The inverse of a 2 by 2 matrix $K = \begin{pmatrix} a & b \\ c & d \end{pmatrix}$ modulo 26 is:

\[
K^{-1} = (\det K)^{-1} \begin{pmatrix} d & -b \\ -c & a \end{pmatrix} \bmod 26
\]

where $(\det K)^{-1}$ is the modular multiplicative inverse of $ad - bc$ modulo 26; see [[Multiplicative-Inverses]] and [[Extended-Euclidean-Algorithm]].

## Worked example with a 2 by 2 matrix

Use the key matrix:

\[
K = \begin{pmatrix} 3 & 3 \\ 2 & 5 \end{pmatrix}
\]

Check invertibility: $\det K = 3 \times 5 - 3 \times 2 = 15 - 6 = 9$. Since $\gcd(9, 26) = 1$, the matrix is invertible. The modular inverse of 9 modulo 26 is 3, because $9 \times 3 = 27 \equiv 1 \pmod{26}$.

Therefore:

\[
K^{-1} = 3 \begin{pmatrix} 5 & -3 \\ -2 & 3 \end{pmatrix} = \begin{pmatrix} 15 & -9 \\ -6 & 9 \end{pmatrix} \equiv \begin{pmatrix} 15 & 17 \\ 20 & 9 \end{pmatrix} \pmod{26}
\]

since $-9 \bmod 26 = 17$ and $-6 \bmod 26 = 20$.

Encrypt the plaintext "HI", which is the vector $\mathbf{p} = (7, 11)^T$ (H = 7, I = 11).

\[
K\mathbf{p} = \begin{pmatrix} 3 & 3 \\ 2 & 5 \end{pmatrix} \begin{pmatrix} 7 \\ 11 \end{pmatrix} = \begin{pmatrix} 3\cdot7 + 3\cdot11 \\ 2\cdot7 + 5\cdot11 \end{pmatrix} = \begin{pmatrix} 21 + 33 \\ 14 + 55 \end{pmatrix} = \begin{pmatrix} 54 \\ 69 \end{pmatrix}
\]

Reduce modulo 26: $54 \bmod 26 = 2$, $69 \bmod 26 = 17$. The ciphertext vector is $(2, 17)^T$, which corresponds to the letters C and R. So "HI" encrypts to "CR".

Decrypt by applying $K^{-1}$:

\[
K^{-1}\mathbf{c} = \begin{pmatrix} 15 & 17 \\ 20 & 9 \end{pmatrix} \begin{pmatrix} 2 \\ 17 \end{pmatrix} = \begin{pmatrix} 30 + 289 \\ 40 + 153 \end{pmatrix} = \begin{pmatrix} 319 \\ 193 \end{pmatrix}
\]

Reduce modulo 26: $319 \bmod 26 = 7$ (since $26 \times 12 = 312$), $193 \bmod 26 = 11$ (since $26 \times 7 = 182$). The vector is $(7, 11)^T$, recovering "HI".

Encrypt a second block to show diffusion. Plaintext "AT" = $(0, 19)^T$:

\[
K\mathbf{p} = \begin{pmatrix} 3\cdot0 + 3\cdot19 \\ 2\cdot0 + 5\cdot19 \end{pmatrix} = \begin{pmatrix} 57 \\ 95 \end{pmatrix} \equiv \begin{pmatrix} 5 \\ 17 \end{pmatrix} \pmod{26}
\]

giving "FR" (F = 5, R = 17). So "HIAT" encrypts to "CRFR". Changing the first letter of the block changes both output letters, which is diffusion in action.

## Python educational implementation

The following implementation uses only the standard library and shows modular matrix inverse via the adjugate formula for 2 by 2 matrices.

```python
"""Educational 2x2 Hill cipher over Z_26. For teaching only."""

def mod_inverse(a: int, m: int = 26) -> int:
    """Return x such that a*x = 1 mod m, or raise if none exists."""
    for x in range(m):
        if (a * x) % m == 1:
            return x
    raise ValueError(f"{a} has no inverse modulo {m}")

def mat_inv2(K: list[list[int]]) -> list[list[int]]:
    a, b = K[0]
    c, d = K[1]
    det = (a * d - b * c) % 26
    inv_det = mod_inverse(det)
    return [
        [(inv_det * d) % 26, (-inv_det * b) % 26],
        [(-inv_det * c) % 26, (inv_det * a) % 26],
    ]

def mat_vec(M: list[list[int]], v: list[int]) -> list[int]:
    return [(M[i][0] * v[0] + M[i][1] * v[1]) % 26 for i in range(2)]

def text_to_nums(text: str) -> list[int]:
    return [ord(ch.upper()) - ord("A") for ch in text if ch.isalpha()]

def nums_to_text(nums: list[int]) -> str:
    return "".join(chr(n + ord("A")) for n in nums)

K = [[3, 3], [2, 5]]
Kinv = mat_inv2(K)

def encrypt(plaintext: str) -> str:
    nums = text_to_nums(plaintext)
    out = []
    for i in range(0, len(nums), 2):
        block = nums[i:i + 2]
        if len(block) == 1:
            block.append(23)  # pad with X
        out.extend(mat_vec(K, block))
    return nums_to_text(out)

def decrypt(ciphertext: str) -> str:
    nums = text_to_nums(ciphertext)
    out = []
    for i in range(0, len(nums), 2):
        out.extend(mat_vec(Kinv, nums[i:i + 2]))
    return nums_to_text(out)

ct = encrypt("HIAT")
print("Ciphertext:", ct)       # CRFR
print("Recovered :", decrypt(ct))  # HIAT
```

To run it, save as `hill.py` and run `python hill.py` with Python 3.11 or later. The expected ciphertext is `CRFR` and the recovered text is `HIAT`. The simple `mod_inverse` uses trial multiplication, which is fine for modulus 26 but would be replaced by the extended Euclidean algorithm for large moduli. The code was reasoned through but not executed in the writing environment.

## Why the Hill cipher is insecure

The cipher provides diffusion but almost no confusion, because the transformation is purely linear. Linear systems can be solved with matrix algebra, and that is exactly how the cipher falls.

### Known-plaintext attack

Suppose the attacker knows $m$ plaintext-ciphertext block pairs, where $m$ is the block size. For a 2 by 2 matrix, two blocks are enough. Write the known plaintext vectors as columns of a matrix $P$ and the corresponding ciphertext vectors as columns of $C$. Then:

\[
C = K P \bmod 26
\]

If $P$ is invertible modulo 26, the attacker computes:

\[
K = C P^{-1} \bmod 26
\]

and recovers the key directly. With two known digraphs such as "HI" → "CR" and "AT" → "FR" from our example:

\[
P = \begin{pmatrix} 7 & 0 \\ 11 & 19 \end{pmatrix}, \qquad C = \begin{pmatrix} 2 & 5 \\ 17 & 17 \end{pmatrix}
\]

$\det P = 7 \times 19 - 0 \times 11 = 133 \equiv 3 \pmod{26}$, and 3 inverse modulo 26 is 9. So $P^{-1} = 9 \begin{pmatrix} 19 & 0 \\ -11 & 7 \end{pmatrix} \equiv \begin{pmatrix} 15 & 0 \\ 13 & 11 \end{pmatrix} \pmod{26}$. Computing $C P^{-1}$ recovers $\begin{pmatrix} 3 & 3 \\ 2 & 5 \end{pmatrix}$, the original key. The key is recovered with no search at all.

Even without known plaintext, the linear structure leaks. The cipher preserves linear relationships: if two plaintext blocks differ in a particular way, the ciphertext blocks differ in a corresponding predictable way. Chosen-plaintext attacks exploit this trivially, and a ciphertext-only attack is possible using the statistical structure of bigrams in English combined with linear algebra.

### Other weaknesses

- The key matrix must be invertible modulo 26. A randomly chosen matrix fails this test with noticeable probability, and a singular matrix yields a cipher that cannot be decrypted uniquely.
- Working modulo 26 is awkward because 26 is composite; entries must be handled carefully, and some vectors cannot be recovered if the matrix is not invertible.
- For small block sizes, the diffusion is limited. A 2 by 2 matrix spreads one letter across two output letters, which is modest.
- The cipher has no non-linear step, so no amount of increasing the block size fixes the fundamental algebraic weakness.

> [!important]+ The deeper lesson
>
> Diffusion alone is not enough. The Hill cipher spreads each input letter across the block, satisfying one of Shannon's principles, but it provides no confusion because the mapping is linear. Secure ciphers, from DES to AES, always combine non-linear S-boxes with linear diffusion. See [[Confusion-and-Diffusion]], [[Data-Encryption-Standard]], and [[Advanced-Encryption-Standard]].

## Chosen-plaintext attack in detail

The known-plaintext attack described above needs $m$ independent block pairs. A chosen-plaintext attack needs even less cleverness. If the attacker can choose the plaintexts, they submit the standard basis vectors: for a 2 by 2 cipher, the vectors $(1,0)$ and $(0,1)$, corresponding to the letters A and B.

Encrypting $(1,0)$ gives the first column of the key matrix $K$, because $K e_1$ is exactly column 1. Encrypting $(0,1)$ gives the second column. The attacker reads the two ciphertext blocks and writes down the key directly, with no matrix inversion at all. This is a dramatic demonstration of linearity: the cipher's response to basis vectors reveals its entire structure.

For larger matrices, the same trick works with $m$ basis vectors. This is why any linear cipher is trivially broken under chosen plaintext; see [[Chosen-Plaintext-Attacks]].

## Working modulo 26 and why prime moduli are easier

The Hill cipher works in the ring $\mathbb{Z}_{26}$, which is not a field because 26 is composite. This has two consequences.

First, a matrix is invertible only if its determinant is coprime to 26, as stated above. Over a prime modulus such as 257, every non-zero determinant would be invertible, simplifying key selection. Some educational implementations use a prime larger than 26 to avoid the issue.

Second, division is not always possible. The modular inverse of a number exists only when it is coprime to the modulus; see [[Multiplicative-Inverses]]. The extended Euclidean algorithm finds inverses efficiently; see [[Extended-Euclidean-Algorithm]].

These complications are not the cipher's main problem, but they make implementation error-prone and illustrate why cryptographers prefer finite fields with prime or prime-power order; see [[Finite-Fields]].

## Common mistakes

Choosing a key matrix whose determinant is not coprime to 26, making decryption impossible.

Using the ordinary matrix inverse with fractions instead of the modular inverse.

Padding with a fixed letter that an attacker can exploit as a crib.

Assuming that a larger block size fixes the weakness; linearity remains.

Confusing diffusion with confusion. The Hill cipher spreads letters but is entirely linear, so it provides no confusion.

## Outline of a 3 by 3 example

The 2 by 2 example is enough to show the mechanics, but larger blocks illustrate diffusion more clearly. Take the key matrix over $\mathbb{Z}_{26}$:

\[
K = \begin{pmatrix} 6 & 24 & 1 \\ 13 & 16 & 10 \\ 20 & 17 & 15 \end{pmatrix}
\]

Its determinant is $6(16\cdot15 - 10\cdot17) - 24(13\cdot15 - 10\cdot20) + 1(13\cdot17 - 16\cdot20)$. Computing the inner terms: $240 - 170 = 70$, $195 - 200 = -5$, $221 - 320 = -99$. So $\det K = 6\cdot70 - 24\cdot(-5) + (-99) = 420 + 120 - 99 = 441$. Reducing modulo 26: $441 - 26\cdot16 = 441 - 416 = 25$. Since $\gcd(25, 26) = 1$, the matrix is invertible, and $25^{-1} \equiv 25 \pmod{26}$ because $25 \times 25 = 625 = 26\cdot24 + 1$.

Encrypt the block "ACT" as the vector $(0, 2, 19)^T$. The first output component is $6\cdot0 + 24\cdot2 + 1\cdot19 = 48 + 19 = 67 \equiv 15 \pmod{26}$, the letter P. The second is $13\cdot0 + 16\cdot2 + 10\cdot19 = 32 + 190 = 222 \equiv 14 \pmod{26}$, the letter O. The third is $20\cdot0 + 17\cdot2 + 15\cdot19 = 34 + 285 = 319 \equiv 7 \pmod{26}$, the letter H. The block "ACT" encrypts to "POH". One input letter influences all three output letters, showing diffusion across the block. This is the property the Hill cipher got right, even though its linearity made it insecure.

## Hill cipher in software

A software implementation of the Hill cipher needs modular matrix arithmetic. Matrix multiplication is straightforward, but inversion modulo 26 requires care, because ordinary real-valued inversion does not apply. For small matrices the adjugate formula works: compute the determinant, find its modular inverse, and multiply the adjugate matrix by that inverse modulo 26; see [[Multiplicative-Inverses]]. For larger matrices, Gaussian elimination over the ring $\mathbb{Z}_{26}$ is possible but must handle the fact that not every non-zero element is invertible.

The educational Python example earlier used a trial loop to find the modular inverse, which is fine for modulus 26 but would be hopelessly slow for cryptographic moduli. The extended Euclidean algorithm ([[Extended-Euclidean-Algorithm]]) computes inverses efficiently and is the standard tool. These implementation details are another reason the Hill cipher is interesting pedagogically: it exercises many of the algebraic concepts used later in RSA and elliptic-curve cryptography, even though the cipher itself is insecure.

## Summary

The Hill cipher encrypts blocks of $m$ letters by multiplying a numeric vector by an $m \times m$ key matrix modulo 26: $\mathbf{c} = K\mathbf{p} \bmod 26$. The matrix must be invertible, requiring $\gcd(\det K, 26) = 1$. The worked 2 by 2 example with key $\begin{pmatrix}3&3\\2&5\end{pmatrix}$ encrypts "HI" to "CR". The cipher gives good diffusion but no non-linear confusion, so a known-plaintext attack with $m$ block pairs solves $K = C P^{-1}$ directly and recovers the key without search. It is a historical teaching tool only; modern ciphers combine linear diffusion with non-linear substitution.

## References

- [Cryptography and Network Security: Principles and Practice](https://www.pearson.com/en-us/subject-catalog/p/cryptography-and-network-security-principles-and-practice/P200000003364) — William Stallings, Pearson, 8th edition, 2022. Accessed 2026-11-24.
- [The Code Book](https://www.simonsingh.net/The_Black_Chamber/) — Simon Singh, Anchor, 1999. Accessed 2026-11-24.
- [Communication Theory of Secrecy Systems](https://people.math.harvard.edu/~ctm/home/text/others/shannon/entropy/entropy.pdf) — Claude E. Shannon, Bell System Technical Journal, 1949. Accessed 2026-11-24.
- [Handbook of Applied Cryptography](https://cacr.uwaterloo.ca/hac/) — Alfred Menezes, Paul van Oorschot, and Scott Vanstone, CRC Press, 1996. Accessed 2026-11-24.
- [Introduction to Modern Cryptography](https://www.cryptoplexity.org/) — Jonathan Katz and Yehuda Lindell, CRC Press, 3rd edition, 2020. Accessed 2026-11-24.
