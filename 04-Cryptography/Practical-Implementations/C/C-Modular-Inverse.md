---
title: "Lab: C Modular Inverse"
aliases:
  - Modular Inverse in C
  - Extended Euclid Lab
tags:
  - cryptography
  - c
  - lab
  - number-theory
type: lab
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Lab: C Modular Inverse

> [!info]+ Key idea
>
> A modular inverse of $a$ modulo $m$ is a number $x$ such that $a \cdot x \equiv 1 \pmod m$. It exists exactly when $a$ and $m$ are coprime, and the extended Euclidean algorithm finds it by working backwards through the GCD computation. In RSA this inverse turns the public exponent into the private exponent.

> [!warning]+ Toy values only
>
> The 64-bit implementation below is for learning. Real RSA inverses use moduli of thousands of bits and are computed with BIGNUM routines inside OpenSSL, as shown in [[C-OpenSSL-RSA]].

## Lab Title

Extended Euclidean Algorithm and Modular Inverse in C

## Objective

You will implement the extended Euclidean algorithm, extract the modular inverse from Bézout's identity, verify it by multiplication modulo $m$, and observe what happens when the inputs are not coprime. You will then use the inverse in a toy RSA key setup.

## Difficulty

Intermediate. You need the Euclidean algorithm from [[C-Euclidean-Algorithm]] and comfort with C loops and helper functions.

## Learning Outcomes

After completing this lab you will be able to:

- Run the extended Euclidean algorithm to find coefficients $x$ and $y$ with $ax + my = \gcd(a,m)$.
- Extract the modular inverse when the GCD is 1.
- Normalise a negative coefficient into the range $0 \le x < m$.
- Explain why no inverse exists when $\gcd(a,m) \neq 1$.
- Use the inverse to derive a toy RSA private exponent.
- Explain why modular inverses matter in RSA, ECC, and modular division.

## Prerequisites

- [[Extended-Euclidean-Algorithm]] and [[Multiplicative-Inverses]] from Module 1.
- [[C-Euclidean-Algorithm]] from this lab category.
- Basic C: functions, loops, signed and unsigned integer types.

## Required Software

| Item | Purpose | Assumed version |
|---|---|---|
| GCC or Clang | Compile C | GCC 12+ / Clang 15+ |
| Shell | Run commands | any |
| Text editor | Edit source | any |

No OpenSSL headers are needed for this lab.

## Environment Setup

```bash
mkdir -p ~/crypto-labs/c/inverse
cd ~/crypto-labs/c/inverse
```

Everything stays local. The program prints integers only and writes no files.

## Initial State

An empty directory. The first test pair is $a = 7$, $m = 26$. Because $\gcd(7,26) = 1$, an inverse exists; you can check by hand that $7 \times 15 = 105 = 4 \times 26 + 1$, so the answer is 15. The second pair, $a = 6$, $m = 26$, has GCD 2 and must fail.

## Step-by-Step Procedure

1. Work through the extended Euclid table for $a=7$, $m=26$ by hand, keeping the coefficient pairs at every step.
2. Implement the iterative version that maintains two coefficient pairs.
3. Normalise the resulting coefficient into the range $[0, m-1]$.
4. Verify with `(a * x) % m == 1`, using a wider type to avoid overflow.
5. Run the failure case with a non-coprime pair.
6. Use the inverse in a toy RSA example: primes 61 and 53, modulus 3233, $\phi = 3120$, public exponent 17, private exponent 2753.
7. Confirm encryption and decryption round trip on a small numeric message.

## Commands and Code

Save this as `inverse.c`:

```c
#include <stdio.h>
#include <stdint.h>
#include <inttypes.h>

/* Return 1 on success and write the inverse of a mod m into *out.
   Returns 0 when no inverse exists (gcd(a,m) != 1). */
static int mod_inverse_u64(uint64_t a, uint64_t m, uint64_t *out)
{
    if (m == 0) {
        return 0;
    }

    int64_t old_r = (int64_t)(a % m), r = (int64_t)m;
    int64_t old_s = 1, s = 0;   /* coefficient of a */
    int64_t old_t = 0, t = 1;   /* coefficient of m */

    while (r != 0) {
        int64_t q = old_r / r;

        int64_t tmp_r = old_r - q * r;
        old_r = r;
        r = tmp_r;

        int64_t tmp_s = old_s - q * s;
        old_s = s;
        s = tmp_s;

        int64_t tmp_t = old_t - q * t;
        old_t = t;
        t = tmp_t;
    }

    if (old_r < 0 || (uint64_t)old_r != 1) {
        return 0;
    }

    int64_t x = old_s % (int64_t)m;
    if (x < 0) {
        x += (int64_t)m;
    }
    *out = (uint64_t)x;
    return 1;
}

/* Widening multiplication check for the toy verification step. */
static int verify_inverse(uint64_t a, uint64_t x, uint64_t m)
{
    __uint128_t product = (__uint128_t)a * (__uint128_t)x;
    return (uint64_t)(product % m) == 1;
}

int main(void)
{
    uint64_t x = 0;

    if (mod_inverse_u64(7, 26, &x) && verify_inverse(7, x, 26)) {
        printf("inverse of 7 mod 26 = %" PRIu64 "\n", x);
    } else {
        printf("unexpected failure for 7 mod 26\n");
        return 1;
    }

    if (mod_inverse_u64(6, 26, &x)) {
        printf("ERROR: 6 should have no inverse mod 26\n");
        return 1;
    } else {
        printf("6 has no inverse mod 26 (gcd is 2)\n");
    }

    /* Toy RSA: p=61, q=53, n=3233, phi=3120, e=17, d=2753. */
    uint64_t n = 3233, e = 17, d = 0, message = 123;
    if (!mod_inverse_u64(e, 3120, &d)) {
        printf("toy RSA key setup failed\n");
        return 1;
    }
    printf("derived d = %" PRIu64 "\n", d);

    __uint128_t c = 1, m = 1;
    for (int i = 0; i < (int)e; i++)  { c = c * message % n; }
    for (int i = 0; i < (int)d; i++)  { m = m * (uint64_t)c % n; }
    printf("toy RSA round trip: %" PRIu64 " -> %" PRIu64 " -> %" PRIu64 "\n",
           message, (uint64_t)c, (uint64_t)m);

    return m == message ? 0 : 1;
}
```

Compile and run:

```bash
gcc -std=c11 -Wall -Wextra -Wpedantic -O2 inverse.c -o inverse
./inverse
```

The `__uint128_t` type is a GCC and Clang extension giving a 128-bit unsigned integer. It lets the verification multiply two 64-bit values without overflow. For fully portable code use OpenSSL BIGNUM; `__int128` is not available on every compiler or target.

## Expected Output

Illustrative, derived from the arithmetic rather than a captured run:

```text
inverse of 7 mod 26 = 15
6 has no inverse mod 26 (gcd is 2)
derived d = 2753
toy RSA round trip: 123 -> 855 -> 123
```

Check these values locally. The ciphertext 855 comes from $123^{17} \bmod 3233$; decrypting with $d = 2753$ returns 123.

## Technical Explanation

The ordinary Euclidean algorithm computes the GCD but discards the information needed to express it as a linear combination. The extended version keeps two coefficient pairs throughout the computation. At every step it maintains

\[ a \cdot s + m \cdot t = r \]

where $r$ is the current remainder. Initially $a \cdot 1 + m \cdot 0 = a$. When the new remainder is $r' = r_{\text{old}} - q r$, the coefficients update in exactly the same way: $s' = s_{\text{old}} - q s$ and $t' = t_{\text{old}} - q t$. This preserves the invariant.

When the algorithm ends, the last nonzero remainder is the GCD. If it equals 1, the identity becomes $a \cdot s + m \cdot t = 1$. Reducing modulo $m$ removes the second term, leaving $a \cdot s \equiv 1 \pmod m$, so $s$ is the inverse. If the GCD is greater than 1, the identity says $a \cdot s + m \cdot t = g > 1$, and no inverse can exist because any multiple of $a$ modulo $m$ is then also a multiple of $g$.

The coefficient $s$ can be negative. The normalisation step uses the C remainder operator and adds $m$ once if the result is negative, producing a representative in the standard range. This matters because an inverse is an equivalence class: all values congruent modulo $m$ work, but callers expect a canonical answer.

The toy RSA example uses the same inverse computation. With $p = 61$ and $q = 53$, $n = 3233$ and $\phi(n) = 60 \times 52 = 3120$. The public exponent $e = 17$ is coprime with 3120, so an inverse exists and equals 2753. Encryption and decryption then work because $ed \equiv 1 \pmod{\phi(n)}$. These numbers are far too small for security; they are used only to make the arithmetic visible.

## Mathematical Explanation

Bézout's identity states that for integers $a$ and $m$ there exist integers $x$ and $y$ such that

\[ a x + m y = \gcd(a,m) \]

A modular inverse exists if and only if $\gcd(a,m) = 1$, because then $a x \equiv 1 \pmod m$. The inverse is written $a^{-1} \bmod m$, and it satisfies

\[ a \cdot a^{-1} \equiv 1 \pmod m \]

Worked example, $a = 7$, $m = 26$. The division chain is $26 = 3 \times 7 + 5$, $7 = 1 \times 5 + 2$, $5 = 2 \times 2 + 1$. Back-substitute: $1 = 5 - 2 \times 2 = 5 - 2(7 - 5) = 3 \times 5 - 2 \times 7 = 3(26 - 3 \times 7) - 2 \times 7 = 3 \times 26 - 11 \times 7$. So $x = -11$, and $-11 \bmod 26 = 15$. Check: $7 \times 15 = 105 = 4 \times 26 + 1$.

Modular inverses are the modular equivalent of division. To compute $a / b \bmod m$ you multiply $a$ by $b^{-1} \bmod m$. This operation appears in point addition formulas for elliptic curves, in the Chinese Remainder Theorem, and in RSA key derivation; see [[Finite-Fields]] and [[Point-Addition]].

## Security Analysis

A failed inverse computation should be treated as an error, not as a value to work around. In RSA key generation, accepting a non-coprime exponent produces a key pair that cannot decrypt correctly, and in some protocols it can create exploitable degenerate keys.

The implementation uses signed 64-bit coefficients because intermediate Bézout coefficients can be negative and can briefly exceed the modulus in magnitude. For very large unsigned inputs this can overflow `int64_t`, which is undefined behaviour in C. Production code uses BIGNUM routines such as `BN_mod_inverse`, which handle arbitrary sizes and detect nonexistence cleanly.

Timing is another consideration. The extended Euclidean algorithm has data-dependent branches, so it is not constant-time. When the modulus is secret, as in some RSA-CRT operations, implementations use blinding or constant-time alternatives. This is another reason to prefer vetted library code in real systems.

## Verification

Use three checks:

1. Hand calculation for $7^{-1} \bmod 26 = 15$.
2. Multiplication check in the program: $(a \times x) \bmod m = 1$.
3. Independent tool check with Python:

```python
print(pow(7, -1, 26))
print(pow(17, -1, 3120))
```

The first prints 15 and the second prints 2753. Python's three-argument `pow` with a negative exponent computes the modular inverse and raises an error when it does not exist.

## Common Errors

- Using `a % m` without normalising a negative result can store a negative inverse in an unsigned variable, producing a huge wrong value.
- Checking only `old_r != 1` without checking the sign can mis-handle a negative GCD from signed inputs.
- Declaring the coefficients as `uint64_t` loses the negative signs that the algorithm depends on.
- Forgetting that `pow(a, -1, m)` in Python requires Python 3.8 or later.
- Assuming every odd number has an inverse modulo any even modulus. Coprimality, not parity alone, is the condition.

## Troubleshooting

If the inverse check fails for a coprime pair, print the full sequence of $r$, $s$, and $t$ values and verify the invariant $a s + m t = r$ after each step. The first step where it breaks identifies the faulty update.

If the toy RSA round trip fails, check that $\phi(n)$ is computed as $(p-1)(q-1)$ and that the repeated-multiplication loops run exactly `e` and `d` times.

## Cleanup

```bash
rm -f inverse
```

No key files were written; the toy numbers are public educational values.

## Knowledge Check

1. State Bézout's identity and explain how it yields a modular inverse.
2. Why does $\gcd(a,m) > 1$ make an inverse impossible?
3. How do you convert a negative coefficient into the canonical inverse?
4. What is the private exponent $d$ when $e = 17$ and $\phi(n) = 3120$?
5. Why should production code use `BN_mod_inverse` instead of this fixed-width version?

## References

- [Extended Euclidean algorithm and modular inverses, Handbook of Applied Cryptography Chapter 2](https://cacr.uwaterloo.ca/hac/about/chap2.pdf) — Menezes, Oorschot, Vanstone, 1996. Accessed 2026-11-24.
- [FIPS 186-5: Digital Signature Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.186-5.pdf) — NIST, 2023. Accessed 2026-11-24.
- [RFC 8017: PKCS #1 v2.2, RSA private exponent](https://www.rfc-editor.org/rfc/rfc8017) — IETF, 2016. Accessed 2026-11-24.
- [BN_mod_inverse manual page](https://docs.openssl.org/3.0/man3/BN_mod_inverse/) — OpenSSL Project, 3.0. Accessed 2026-11-24.
- [GCC 128-bit integer documentation](https://gcc.gnu.org/onlinedocs/gcc/_005f_005fint128.html) — GNU Project, current. Accessed 2026-11-24.
