---
title: "Lab: C Euclidean Algorithm"
aliases:
  - Euclidean Algorithm in C
  - GCD Implementation Lab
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

# Lab: C Euclidean Algorithm

> [!info]+ Key idea
>
> The Euclidean algorithm finds the greatest common divisor of two integers by repeatedly replacing the larger number with the remainder of the division. It runs in logarithmic time, needs only a few machine words of memory, and is the first step toward modular inverses, RSA key generation, and fraction-free checks in finite fields.

> [!note]+ Educational implementation
>
> The functions here use `uint64_t` so every step is visible. Production systems use arbitrary-precision libraries such as OpenSSL BIGNUM, shown in [[C-Modular-Exponentiation]] and used by [[C-OpenSSL-RSA]].

## Lab Title

Iterative Euclidean GCD in C, with a Trace and a Correctness Check

## Objective

You will implement the Euclidean algorithm iteratively, print each division step, verify the result with a brute-force method on small inputs, and explain why the algorithm terminates quickly. You will also see where GCD appears in RSA and in testing whether two numbers are coprime.

## Difficulty

Beginner to intermediate. You need C loops, the modulo operator, and the definition of divisibility from [[Greatest-Common-Divisor]].

## Learning Outcomes

After completing this lab you will be able to:

- Compute $\gcd(a,b)$ with the Euclidean algorithm in $O(\log \min(a,b))$ division steps.
- Trace the sequence of remainders for a concrete example.
- Explain why the last nonzero remainder is the greatest common divisor.
- Handle the cases where one input is zero.
- Explain how coprimality is tested with GCD and why RSA needs it.
- Avoid signed-integer pitfalls when implementing number theory in C.

## Prerequisites

- [[Greatest-Common-Divisor]] and [[Modular-Arithmetic]] from Module 1.
- Basic C: `while` loops, functions, `uint64_t`, `printf`.

## Required Software

| Item | Purpose | Assumed version |
|---|---|---|
| GCC or Clang | Compile the program | GCC 12+ / Clang 15+ |
| Shell | Run commands | bash, zsh, or PowerShell |
| Text editor | Edit source | any |

No OpenSSL headers are required for this lab.

## Environment Setup

```bash
mkdir -p ~/crypto-labs/c/euclid
cd ~/crypto-labs/c/euclid
gcc --version
```

The working directory holds only source files you create. No keys, no certificates, no network activity.

## Initial State

An empty directory. The example inputs are small pairs such as `(1071, 462)` and `(48, 18)`, chosen because their steps fit on one screen. The number 1071 and 462 are the classic textbook example: their GCD is 21.

## Step-by-Step Procedure

1. By hand, write the division chain for 1071 and 462 until the remainder is zero.
2. Implement `gcd_u64` with a `while (b != 0)` loop and a `uint64_t` remainder.
3. Add a tracing version that prints `a = q*b + r` at each step.
4. Compile with strict warnings and run it on the hand-computed example.
5. Verify with a brute-force GCD that counts down from the smaller input.
6. Test edge cases: zero, equal numbers, one, and a large prime pair.
7. Explain how `gcd(e, phi) == 1` is used during RSA key generation.

## Commands and Code

Save this as `gcd.c`:

```c
#include <stdio.h>
#include <stdint.h>

/* Iterative Euclidean algorithm. Requires a or b to be nonzero. */
static uint64_t gcd_u64(uint64_t a, uint64_t b)
{
    while (b != 0) {
        uint64_t r = a % b;
        a = b;
        b = r;
    }
    return a;
}

/* Slow reference implementation, used only to check the fast one. */
static uint64_t gcd_bruteforce(uint64_t a, uint64_t b)
{
    uint64_t limit = (a < b) ? a : b;
    if (limit == 0) {
        return (a == 0) ? b : a;
    }
    for (uint64_t d = limit; d >= 1; d--) {
        if (a % d == 0 && b % d == 0) {
            return d;
        }
    }
    return 1;
}

/* Print every division step of the algorithm. */
static uint64_t gcd_trace(uint64_t a, uint64_t b)
{
    printf("trace for (%" PRIu64 ", %" PRIu64 ")\n", a, b);
    while (b != 0) {
        uint64_t q = a / b;
        uint64_t r = a % b;
        printf("  %" PRIu64 " = %" PRIu64 " * %" PRIu64 " + %" PRIu64 "\n",
               a, q, b, r);
        a = b;
        b = r;
    }
    printf("  gcd = %" PRIu64 "\n", a);
    return a;
}

int main(void)
{
    uint64_t a = 1071;
    uint64_t b = 462;

    uint64_t g1 = gcd_trace(a, b);
    uint64_t g2 = gcd_u64(a, b);
    uint64_t g3 = gcd_bruteforce(a, b);

    printf("iterative = %" PRIu64 ", brute force = %" PRIu64 "\n", g2, g3);
    if (g1 != g2 || g2 != g3) {
        fprintf(stderr, "mismatch between implementations\n");
        return 1;
    }

    printf("gcd(48,18) = %" PRIu64 "\n", gcd_u64(48, 18));
    printf("gcd(0,7)   = %" PRIu64 "\n", gcd_u64(0, 7));
    printf("gcd(7,0)   = %" PRIu64 "\n", gcd_u64(7, 0));
    printf("gcd(17,19) = %" PRIu64 " (coprime)\n", gcd_u64(17, 19));

    return 0;
}
```

Add the header for the `PRIu64` format macro if your compiler complains:

```c
#include <inttypes.h>
```

Compile and run:

```bash
gcc -std=c11 -Wall -Wextra -Wpedantic -O2 gcd.c -o gcd
./gcd
```

The `-Wall -Wextra -Wpedantic` combination is the minimum warning set used throughout this module. Never ignore warnings in cryptographic code: an implicit conversion from `uint64_t` to `int` can silently change a value.

## Expected Output

Illustrative output from the algorithm above, not a captured terminal session:

```text
trace for (1071, 462)
  1071 = 2 * 462 + 147
  462 = 3 * 147 + 21
  147 = 7 * 21 + 0
  gcd = 21
iterative = 21, brute force = 21
gcd(48,18) = 6
gcd(0,7)   = 7
gcd(7,0)   = 7
gcd(17,19) = 1 (coprime)
```

Run the program yourself and compare. If your trace differs, check that you assign `a = b` before `b = r`, or use a temporary variable.

## Technical Explanation

The algorithm relies on the identity $\gcd(a,b) = \gcd(b, a \bmod b)$ for $b > 0$. A common divisor of $a$ and $b$ also divides $a - qb$ for any integer $q$, and $a \bmod b = a - qb$ where $q = \lfloor a/b \rfloor$. Therefore the set of common divisors is unchanged when $a$ is replaced by the remainder. The pair shrinks each iteration because the remainder is always strictly smaller than $b$. Since the values are non-negative integers, they cannot shrink forever, so the loop terminates at $b = 0$, at which point $a$ is the GCD.

The number of steps is at most about 2.08 times the number of decimal digits of the smaller input, a result known as Lamé's theorem. The worst case occurs for consecutive Fibonacci numbers. This logarithmic behaviour is why GCD is cheap even for values with hundreds of digits when an efficient big-integer division is available.

The brute-force reference is deliberately slow. It is only used on small inputs to catch implementation mistakes. Do not use it in any real program.

The zero cases are handled naturally: if `b` is zero the loop never runs and `a` is returned, so `gcd(7,0) = 7`. If both are zero the result is zero, which is mathematically a convention rather than a useful value; callers should reject it.

## Mathematical Explanation

For integers $a$ and $b$, not both zero, the greatest common divisor $g$ is the largest positive integer dividing both. The Euclidean algorithm produces a chain

\[ r_0 = a,\quad r_1 = b,\quad r_{i-1} = q_i r_i + r_{i+1},\quad 0 \le r_{i+1} < r_i \]

ending when $r_{k+1} = 0$. Then $r_k = \gcd(a,b)$. Two integers are coprime exactly when this final value is 1.

For the example, $1071 = 2 \times 462 + 147$, $462 = 3 \times 147 + 21$, and $147 = 7 \times 21 + 0$, so $\gcd(1071,462) = 21$.

The connection to RSA is direct. During key generation one chooses a public exponent $e$ and requires $\gcd(e, \phi(n)) = 1$, where $\phi$ is Euler's totient function. If they are coprime, $e$ has a multiplicative inverse modulo $\phi(n)$, which becomes the private exponent $d$. The inverse is computed by the extended Euclidean algorithm in [[C-Modular-Inverse]] and [[Extended-Euclidean-Algorithm]]. Without the GCD step, RSA key generation could silently produce an unusable key pair.

## Security Analysis

GCD itself reveals no secret when applied to public values, but its role in key generation is security-critical. If a generator accepts an $e$ that is not coprime with $\phi(n)$, no private exponent exists and decryption fails. If two RSA moduli share a prime factor, computing $\gcd(n_1, n_2)$ recovers that factor instantly and breaks both keys. This is why large-scale key-generation quality matters; see [[RSA-Attacks]] and [[Common-Modulus-Attacks]].

From an implementation point of view, the main risks are overflow and signed arithmetic. The `%` operator on negative signed values has implementation-defined sign behaviour in older C standards, so use unsigned types for number-theoretic code. A 64-bit GCD is exact for all `uint64_t` inputs because the remainder is always smaller than the divisor and division itself is exact in hardware.

## Verification

Check the algorithm three ways:

1. Compare the trace with your hand division chain.
2. Compare `gcd_u64` with `gcd_bruteforce` on every pair of integers from 1 to 100 using a nested loop. This is a small exhaustive test that catches off-by-one errors.
3. Confirm coprimality: for a prime pair such as 17 and 19 the result must be 1.

Add this temporary loop to `main` if you want the exhaustive check:

```c
for (uint64_t x = 1; x <= 100; x++) {
    for (uint64_t y = 1; y <= 100; y++) {
        if (gcd_u64(x, y) != gcd_bruteforce(x, y)) {
            printf("FAIL at %" PRIu64 ",%" PRIu64 "\n", x, y);
            return 1;
        }
    }
}
printf("exhaustive 1..100 check passed\n");
```

## Common Errors

- Swapping the assignments so that `b = r` happens before `a = b` destroys the old value of `b` and gives wrong results.
- Forgetting to include `<inttypes.h>` produces a compiler warning about the `PRIu64` macro and may print incorrect values on Windows.
- Passing signed negative numbers into a `%` based implementation gives platform-dependent results.
- Assuming `gcd(0,0)` is meaningful. Reject this case at the caller.

## Troubleshooting

If the loop never terminates, the modulus operation is being applied with `a < b` in a way that never reduces the pair, or one argument is being modified unexpectedly. Add a step counter to the trace and abort after a few thousand iterations while debugging.

If the brute-force reference disagrees with the fast version only for large inputs, the reference is probably overflowing its loop variable. Keep it on small test ranges.

## Cleanup

```bash
rm -f gcd
```

No sensitive data was created.

## Knowledge Check

1. State the identity that makes the Euclidean algorithm work.
2. How many division steps does the algorithm need for consecutive Fibonacci numbers?
3. Why is the final nonzero remainder the greatest common divisor?
4. What condition involving GCD must hold between the RSA public exponent and $\phi(n)$?
5. Why should number-theoretic C code use unsigned integer types?

## References

- [Greatest common divisor and Euclidean algorithm, NIST DLMF](https://dlmf.nist.gov/4.11) — NIST, current. Accessed 2026-11-24.
- [FIPS 186-5: Digital Signature Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.186-5.pdf) — NIST, 2023. Accessed 2026-11-24.
- [RFC 8017: PKCS #1 v2.2, RSA Key Generation](https://www.rfc-editor.org/rfc/rfc8017) — IETF, 2016. Accessed 2026-11-24.
- [The Art of Computer Programming, Volume 2, Seminumerical Algorithms](https://www-cs-faculty.stanford.edu/~knuth/taocp.html) — Donald E. Knuth, Addison-Wesley, 1997. Accessed 2026-11-24.
- [GCC integer overflow builtins and arithmetic warnings](https://gcc.gnu.org/onlinedocs/gcc/Integer-Overflow-Builtins.html) — GNU Project, current. Accessed 2026-11-24.
