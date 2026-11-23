---
title: RSA Modular Exponentiation
aliases:
  - Square and Multiply
  - RSA CRT Acceleration
tags:
  - cryptography
  - asymmetric
  - rsa
  - implementation
type: algorithm
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# RSA Modular Exponentiation

> [!info]+ Key idea
>
> RSA operations reduce to computing $b^e \bmod n$ with very large numbers. Repeated squaring makes this take time proportional to the number of bits in the exponent, and the Chinese Remainder Theorem makes private-key operations about three to four times faster still.

## Why exponentiation needs a special algorithm

Naively computing $m^e$ by multiplying $m$ by itself $e-1$ times is impossible for real RSA exponents. With $e = 65537$ the naive method needs 65,536 multiplications; with a private exponent $d$ of about 2048 bits it needs roughly $2^{2047}$ multiplications, a number with no physical meaning.

Modular exponentiation solves this by using two facts:

- The binary representation of an exponent has only as many bits as the exponent's bit length, so about 2048 bits for a typical $d$.
- Reduction modulo $n$ can be performed after every multiplication, because $(a \cdot b) \bmod n = ((a \bmod n)(b \bmod n)) \bmod n$. Values therefore stay smaller than $n$.

The resulting algorithm, square-and-multiply, needs about 1.5 multiplications per bit of the exponent on average. For a 2048-bit exponent that is roughly 3000 modular multiplications, which is fast enough for practical use.

## The square-and-multiply algorithm

Write the exponent $e$ in binary as bits $e_{t-1} e_{t-2} \ldots e_1 e_0$, with $e_{t-1} = 1$. The left-to-right method starts with the most significant bit and processes one bit at a time:

1. Set $r = 1$.
2. For $i$ from $t-1$ down to 0:
   - Square: $r = r^2 \bmod n$.
   - If $e_i = 1$, multiply: $r = r \cdot b \bmod n$.
3. Return $r$.

At every step, $r$ equals $b$ raised to the prefix of the exponent processed so far. Squaring doubles the exponent, and an optional multiplication adds one. After the final bit the exponent is exactly $e$.

For $e = 17 = 10001_2$, the algorithm performs squarings and one extra multiplication at the final step. This is why 65537 is popular: $65537 = 10000000000000001_2$ needs 16 squarings and one multiplication, making public-key operations very fast.

A right-to-left variant maintains a running power $p = b^{2^i} \bmod n$ and multiplies it into the result when bit $e_i$ is 1. Both variants need the same number of operations.

### Worked trace with verified values

For $b = 65$, $e = 17$, and $n = 3233$, the binary exponent is `10001`. Reading bits left to right:

| Bit | Operation | Result |
|---|---|---|
| 1 | $r = 1^2 \cdot 65 \bmod 3233$ | 65 |
| 0 | $r = 65^2 \bmod 3233$ | 992 |
| 0 | $r = 992^2 \bmod 3233$ | 1232 |
| 0 | $r = 1232^2 \bmod 3233$ | 1547 |
| 1 | $r = 1547^2 \cdot 65 \bmod 3233$ | 2790 |

The last line works because $1547^2 \bmod 3233 = 789$, and $789 \cdot 65 \bmod 3233 = 2790$, matching the chain in [[RSA-Encryption]]. Every value in the table was verified computationally.

A simpler implementation used for teaching is shown below. It is correct but not constant-time, so it must not be used with secret exponents in production.

```python
def mod_pow_educational(base: int, exponent: int, modulus: int) -> int:
    """Square-and-multiply for learning; not constant-time."""
    if modulus <= 0:
        raise ValueError("modulus must be positive")
    result = 1
    base %= modulus
    while exponent > 0:
        if exponent & 1:
            result = (result * base) % modulus
        base = (base * base) % modulus
        exponent >>= 1
    return result

print(mod_pow_educational(65, 17, 3233))
print(pow(65, 17, 3233))
```

Objective: show the algorithm in a few readable lines and compare it with Python's built-in modular exponentiation.

Dependencies: Python 3.11 or later, no external packages.

Important parts: the loop examines the low bit of the exponent each iteration, multiplies it into the result when set, squares the base, and shifts the exponent right. The result is the same as `pow(base, exponent, modulus)`, which uses an optimised constant-time implementation in CPython's big-integer library.

Expected output: both print statements produce 2790.

Common errors: forgetting to reduce after each multiplication, which causes enormous intermediate values, and using this variable-time version with a secret exponent.

Security properties: mathematically correct for nonnegative exponents and positive moduli. Production limitations: the branch on `exponent & 1` and the loop count leak information about the exponent, so use a vetted library for private-key operations.

## Complexity of exponentiation

Let $t$ be the bit length of the exponent. The algorithm always performs $t$ squarings and performs a multiplication for each set bit. For a random exponent about $t/2$ bits are set, so the total is about $1.5t$ modular multiplications.

For $e = 65537$, only two bits are set, so the cost is about $t + 1$ multiplications with $t = 17$. For a 2048-bit private exponent, the cost is about 3072 modular multiplications. Each modular multiplication of 2048-bit operands is itself built from many machine-word operations, which is why RSA private-key operations take milliseconds rather than microseconds.

Optimisations used in real libraries include sliding-window and $k$-ary methods, which precompute small powers of the base and process several exponent bits at once, and Montgomery multiplication, which avoids expensive division by representing residues in a special form. These are implementation techniques that preserve the mathematics; the Handbook of Applied Cryptography chapter 14 in the references gives the details.

## CRT acceleration

The private exponent $d$ is roughly as long as the modulus, so a direct decryption takes about $1.5L$ modular multiplications for an $L$-bit modulus. The Chinese Remainder Theorem allows the same result to be computed with two exponentiations modulo half-size primes.

With $p$ and $q$ roughly $L/2$ bits, $d_P = d \bmod (p-1)$ and $d_Q = d \bmod (q-1)$ are roughly $L/2$ bits each. Each exponentiation therefore costs about $1.5 \cdot (L/2)$ multiplications of operands half as large.

A simple cost model assumes multiplication cost proportional to the square of the operand length. Then one full-size multiplication costs about four times as much as a half-size one. The comparison is:

- Direct: $1.5L$ full-size multiplications, proportional to $1.5L \cdot L^2$.
- CRT: $2 \cdot 1.5(L/2)$ half-size multiplications, proportional to $1.5L \cdot (L/2)^2$, plus a cheap recombination step.

The ratio is about 4, so CRT decryption is roughly four times faster than direct decryption. Real implementations see speedups around three to four times because the recombination and memory overhead reduce the ideal gain.

The recombination step is inexpensive:

$$
m_1 = c^{d_P} \bmod p, \qquad m_2 = c^{d_Q} \bmod q,
$$
$$
h = (m_1 - m_2) \cdot q_{Inv} \bmod p, \qquad m = m_2 + q\,h.
$$

RFC 8017 specifies exactly these steps. See [[RSA-Decryption]] and [[RSA-Key-Generation]] for the parameter definitions and [[Chinese-Remainder-Theorem]] for the underlying theorem.

Multi-prime RSA extends the idea to more than two primes, reducing each exponentiation further. RFC 8017 supports multi-prime keys, but they are less commonly deployed and require careful parameter choices.

## A verified CRT trace

For the toy key $n = 3233$, $p = 61$, $q = 53$, $d_P = 53$, $d_Q = 49$, $q_{Inv} = 38$, and ciphertext $c = 2790$:

$$
m_1 = 2790^{53} \bmod 61 = 4,
$$
$$
m_2 = 2790^{49} \bmod 53 = 12,
$$
$$
h = (4 - 12) \cdot 38 \bmod 61 = 1,
$$
$$
m = 12 + 53 \cdot 1 = 65.
$$

These values were verified computationally. They illustrate that the small exponentiations are much easier to perform by hand than the direct computation of $2790^{2753} \bmod 3233$.

## Side-channel issues

The square-and-multiply algorithm as written above has a branch that depends on each secret exponent bit. An attacker who can measure timing with sufficient precision may recover the exponent. Power analysis and electromagnetic analysis can reveal the pattern of squarings and multiplications even when timing is uniform. See [[Timing-Attacks]] and [[Power-Analysis]].

Defences used in production include:

- Montgomery ladder or always-square-and-multiply algorithms that perform the same operations regardless of the bit value.
- Constant-time multiplication and conditional selection rather than data-dependent branches.
- Blinding, where the ciphertext is multiplied by a random value before exponentiation and the result is adjusted afterwards. This makes the intermediate values unpredictable to an attacker.
- CRT fault checks, where the result is verified modulo the small primes or by re-encryption before being released. See [[Fault-Injection]].

OpenSSL and maintained language libraries implement these defences. The practical rule is never to implement private-key exponentiation from a textbook algorithm in production code.

## Public versus private exponentiation

The two directions have very different cost profiles:

| Operation | Exponent | Typical size | Optimisation |
|---|---|---|---|
| Encryption and verification | $e = 65537$ | 17 bits | Few multiplications, no CRT needed |
| Decryption and signing | $d$ | About modulus length | CRT and blinding essential |

This asymmetry is why RSA verification is fast and RSA signing is relatively slow. In TLS, a server signs once per handshake while clients verify once, which suits the asymmetry well. In systems where a device must decrypt many messages, elliptic-curve alternatives are often preferred.

## Summary

Modular exponentiation by repeated squaring reduces RSA operations from exponential to linear time in the exponent's bit length. The public exponent 65537 makes public operations cheap; private operations use CRT parameters to gain roughly a three-to-four times speedup. The simple algorithm leaks information through branches and must be replaced by constant-time, blinded implementations for secret exponents. The next note examines padding, which is what turns the mathematical primitive into a secure scheme.

## References

- [RFC 8017: PKCS #1 RSA Cryptography Specifications Version 2.2](https://www.rfc-editor.org/rfc/rfc8017) — K. Moriarty et al., IETF, 2016. Accessed 2026-11-24.
- [Handbook of Applied Cryptography, Chapters 14 and 8](https://cacr.uwaterloo.ca/hac/) — Alfred Menezes, Paul van Oorschot, and Scott Vanstone, CRC Press, 1996. Accessed 2026-11-24.
- [A Method for Obtaining Digital Signatures and Public-Key Cryptosystems](https://dl.acm.org/doi/10.1145/359340.359342) — Ron Rivest, Adi Shamir, and Leonard Adleman, Communications of the ACM, 21(2), 1978. Accessed 2026-11-24.
- [Timing Attacks on Implementations of Diffie-Hellman, RSA, DSS, and Other Systems](https://link.springer.com/content/pdf/10.1007/3-540-68697-5_9.pdf) — Paul Kocher, CRYPTO 1996, Springer, 1996. Accessed 2026-11-24.
- [Python documentation: built-in pow](https://docs.python.org/3/library/functions.html#pow) — Python Software Foundation, current. Accessed 2026-11-24.
- [FIPS 186-5: Digital Signature Standard (DSS)](https://csrc.nist.gov/pubs/fips/186-5/final) — National Institute of Standards and Technology, 2023. Accessed 2026-11-24.
