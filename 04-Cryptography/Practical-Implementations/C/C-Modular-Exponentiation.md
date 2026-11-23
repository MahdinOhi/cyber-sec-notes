---
title: "Lab: C Modular Exponentiation"
aliases:
  - Modular Exponentiation in C
  - Square and Multiply Lab
tags:
  - cryptography
  - c
  - lab
  - modular-arithmetic
type: lab
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Lab: C Modular Exponentiation

> [!info]+ Key idea
>
> Modular exponentiation computes $b^e \bmod m$ without ever forming the enormous number $b^e$. The square-and-multiply algorithm keeps every intermediate value below $m$, which is why RSA and Diffie-Hellman are practical at all. This lab implements it with fixed-width integers for education and then shows the production approach using OpenSSL BIGNUM.

> [!warning]+ Toy sizes only
>
> A 64-bit implementation is far too small for real cryptography. It is used here so you can inspect every intermediate value. Real RSA uses moduli of 2048 bits or more; see [[RSA-Key-Generation]] and [[RSA-Modular-Exponentiation]].

## Lab Title

Square-and-Multiply Modular Exponentiation in C, from uint64_t to BIGNUM

## Objective

You will implement binary modular exponentiation, prove it against small hand-computed examples, observe integer overflow with unsafe variants, and then repeat the operation with OpenSSL BIGNUM arithmetic. By the end you should understand both the algorithm and why constant-time behaviour matters when the exponent is secret.

## Difficulty

Intermediate. You need C loops and unsigned integer types, plus the idea of congruence from [[Modular-Arithmetic]].

## Learning Outcomes

After completing this lab you will be able to:

- Compute $b^e \bmod m$ by repeated squaring in $O(\log e)$ multiplications.
- Explain why reducing modulo $m$ after every operation is valid.
- Detect overflow in a fixed-width multiplication before it occurs.
- Use `BN_mod_exp` for production-sized values.
- Explain the difference between a variable-time and a constant-time exponentiation.
- Connect the algorithm to RSA encryption and decryption in [[C-OpenSSL-RSA]].

## Prerequisites

- [[Modular-Arithmetic]] and [[Binary-Arithmetic]] from Module 1.
- Basic C: functions, loops, `uint64_t`, `printf`.
- A compiler and, for the second half, OpenSSL development headers.

## Required Software

| Item | Purpose | Assumed version |
|---|---|---|
| GCC or Clang | Compile C | GCC 12+ / Clang 15+ |
| OpenSSL development headers | BIGNUM API | OpenSSL 3.x |
| `pkg-config` | Locate include and library paths | 0.29+ |
| Linux, macOS, or WSL | Run binaries | current |

## Environment Setup

```bash
mkdir -p ~/crypto-labs/c/modexp
cd ~/crypto-labs/c/modexp
pkg-config --modversion openssl
```

If `pkg-config --modversion openssl` prints nothing, the development package is missing. Install `libssl-dev` on Debian or Ubuntu, `openssl-devel` on Fedora or RHEL, or use `brew install openssl@3` on macOS. The header is `<openssl/bn.h>` and the library is `libcrypto`.

No files or keys are produced by this lab. Everything runs on literals embedded in the source.

## Initial State

An empty directory. You will create `modexp.c` and `modexp_bn.c`. The inputs are small numbers such as base 7, exponent 13, modulus 17, chosen so that every step can be checked by hand.

## Step-by-Step Procedure

1. Compute $7^{13} \bmod 17$ by hand using repeated squaring and write down the sequence of Squares and Multiplies.
2. Implement the right-to-left square-and-multiply loop using `uint64_t`.
3. Add an overflow check using `__builtin_mul_overflow` or a division test before each multiplication.
4. Compile with warnings and run the small examples.
5. Try a deliberately too-large product and confirm the overflow check fires.
6. Rewrite the operation with `BN_mod_exp` and link against `libcrypto`.
7. Compare both programs on inputs that fit in 64 bits.

## Commands and Code

Save the fixed-width version as `modexp.c`:

```c
#include <stdio.h>
#include <stdint.h>
#include <inttypes.h>

/* Compute (base^exp) mod mod using right-to-left square and multiply. */
static int mod_exp_u64(uint64_t base, uint64_t exp, uint64_t mod, uint64_t *out)
{
    uint64_t result = 1;
    uint64_t b = base % mod;

    if (mod == 0) {
        return 0;
    }
    while (exp > 0) {
        if (exp & 1u) {
            uint64_t product;
            if (__builtin_mul_overflow(result, b, &product)) {
                return 0;
            }
            result = product % mod;
        }
        exp >>= 1;
        if (exp > 0) {
            uint64_t square;
            if (__builtin_mul_overflow(b, b, &square)) {
                return 0;
            }
            b = square % mod;
        }
    }
    *out = result;
    return 1;
}

int main(void)
{
    struct case_t { uint64_t b, e, m, expected; };
    const struct case_t cases[] = {
        {7, 13, 17, 6},
        {2, 10, 17, 4},
        {3, 5, 7, 5},
        {123, 1, 17, 4}
    };

    for (size_t i = 0; i < sizeof(cases) / sizeof(cases[0]); i++) {
        uint64_t got = 0;
        int ok = mod_exp_u64(cases[i].b, cases[i].e, cases[i].m, &got);
        printf("%" PRIu64 "^%" PRIu64 " mod %" PRIu64 " = %" PRIu64
               " (expected %" PRIu64 ") %s\n",
               cases[i].b, cases[i].e, cases[i].m, got, cases[i].expected,
               ok && got == cases[i].expected ? "PASS" : "FAIL");
    }
    return 0;
}
```

Compile and run:

```bash
gcc -std=c11 -Wall -Wextra -Wpedantic -O2 modexp.c -o modexp
./modexp
```

The `__builtin_mul_overflow` helper is a GCC and Clang extension. It reports overflow before it happens and is preferable to checking after the fact, because unsigned overflow in C wraps silently instead of trapping. If you need strict ISO C, replace it with a division test: if `a != 0 && product / a != b`, the multiplication overflowed.

The BIGNUM version uses OpenSSL's high-level BN API. Save as `modexp_bn.c`:

```c
#include <stdio.h>
#include <openssl/bn.h>
#include <openssl/err.h>

static int bn_modexp_hex(const char *b_hex, const char *e_hex,
                         const char *m_hex, char **out_hex)
{
    BIGNUM *base = NULL, *exp = NULL, *mod = NULL, *result = NULL;
    BN_CTX *ctx = NULL;
    int ok = 0;

    ctx = BN_CTX_new();
    if (ctx == NULL) {
        goto cleanup;
    }
    if (!BN_hex2bn(&base, b_hex) || !BN_hex2bn(&exp, e_hex) ||
        !BN_hex2bn(&mod, m_hex) || (result = BN_new()) == NULL) {
        goto cleanup;
    }
    if (BN_is_zero(mod) || !BN_mod_exp(result, base, exp, mod, ctx)) {
        goto cleanup;
    }
    *out_hex = BN_bn2hex(result);
    ok = (*out_hex != NULL);

cleanup:
    if (!ok) {
        ERR_print_errors_fp(stderr);
    }
    BN_free(base);
    BN_free(exp);
    BN_free(mod);
    BN_free(result);
    BN_CTX_free(ctx);
    return ok;
}

int main(void)
{
    char *answer = NULL;

    if (!bn_modexp_hex("7", "D", "11", &answer)) {
        return 1;
    }
    printf("7^13 mod 17 = %s\n", answer);
    OPENSSL_free(answer);
    return 0;
}
```

Compile with one of these equivalent commands:

```bash
gcc -std=c11 -Wall -Wextra modexp_bn.c -o modexp_bn -lcrypto
gcc -std=c11 -Wall -Wextra modexp_bn.c -o modexp_bn $(pkg-config --cflags --libs openssl)
```

`-lcrypto` links the OpenSSL cryptography library. The `pkg-config` form is more portable because it supplies the correct include paths and any extra link flags for your platform. Use backticks or `$(...)` so the shell expands the flags.

## Expected Output

The following is illustrative, derived from the arithmetic, not a recorded terminal session:

```text
7^13 mod 17 = 6 (expected 6) PASS
2^10 mod 17 = 4 (expected 4) PASS
3^5 mod 7 = 5 (expected 5) PASS
123^1 mod 17 = 4 (expected 4) PASS
7^13 mod 17 = 6
```

The last line is hexadecimal from `BN_bn2hex`; for the value 6 it is printed as `6`. Confirm this locally; the code is presented for study and was not compiled in this environment.

## Technical Explanation

Naive exponentiation multiplies the base by itself $e$ times, which needs $e-1$ multiplications. If $e$ is a 2048-bit RSA exponent, that is more operations than there are atoms in the observable universe. Square-and-multiply writes the exponent in binary and processes one bit at a time. For each bit it squares the current base, and when the bit is 1 it also multiplies the result by that base.

The invariant is simple. After processing the first $k$ bits of the exponent, `result` holds $b$ raised to the value of those bits modulo $m$, and `b` holds $b^{2^k} \bmod m$. Squaring advances $k$ by one; multiplying folds the next power into the result. The loop runs once per bit, so the cost is about $1.5 \log_2 e$ multiplications on average.

Reducing after every multiplication is valid because modular reduction is a ring homomorphism: $(x \bmod m) \cdot (y \bmod m) \bmod m = (x \cdot y) \bmod m$. Keeping values smaller than $m$ is not just an optimisation; with fixed-width integers it is the only way to avoid overflow.

The BIGNUM version removes the width limit. `BN_mod_exp` uses Montgomery multiplication and sliding-window techniques internally. `BN_CTX` is a scratch space that avoids repeated heap allocations inside the loop. Every allocated object is freed on the single `cleanup` path, which is the standard C error-handling idiom for functions with several failure points.

## Mathematical Explanation

Let $n$ be the number of bits in $e$, with $e = \sum_{i=0}^{n-1} e_i 2^i$ and $e_i \in \{0,1\}$. Then

\[ b^e = b^{\sum e_i 2^i} = \prod_{i=0}^{n-1} \left(b^{2^i}\right)^{e_i} \]

Taking the whole expression modulo $m$ gives the algorithm directly: maintain $t_i = b^{2^i} \bmod m$ by repeated squaring, and multiply the accumulator by $t_i$ exactly when $e_i = 1$.

Worked example, $7^{13} \bmod 17$. Write $13 = 1101_2 = 8 + 4 + 1$. The successive squares are $7^1 \equiv 7$, $7^2 = 49 \equiv 15$, $7^4 \equiv 15^2 = 225 \equiv 4$, and $7^8 \equiv 4^2 = 16 \equiv -1 \pmod{17}$. Multiply the powers selected by the binary digits: $16 \cdot 4 = 64 \equiv 13 \pmod{17}$, then $13 \cdot 7 = 91 \equiv 6 \pmod{17}$ because $91 = 5 \times 17 + 6$. The result is 6.

> [!important]+ Always verify test vectors from an independent source
>
> Hand arithmetic is easy to get wrong even when the method is right. In a real lab, take vectors from a standard such as FIPS 186-5 or from a second implementation. Never mark a value as verified until you have actually run it.

## Security Analysis

When the exponent is public, as in RSA encryption with a public exponent, variable running time leaks nothing useful. When the exponent is secret, as in RSA decryption or signing, a variable-time square-and-multiply leaks the pattern of zero and one bits through timing, power consumption, or cache behaviour. The fix used in real libraries is a constant-time ladder, for example the Montgomery ladder or a fixed-window method with constant memory access, together with blinding of the base and exponent.

OpenSSL's `BN_mod_exp` is not automatically constant-time for all inputs. For secret exponents use `BN_mod_exp_mont_consttime` or the EVP public-key interfaces, which select hardened implementations. This is one of the reasons production code should call the high-level APIs described in [[C-OpenSSL-RSA]] instead of reimplementing the maths.

The overflow check in the fixed-width version is a correctness control, not a security control. It stops silent wrapping, which would produce a plausible but wrong answer and could hide a bug in a test harness.

## Verification

Use three independent checks:

1. Hand calculation using the binary expansion of the exponent.
2. A second implementation, such as Python's built-in `pow(7, 13, 17)`, which uses the same mathematics in different code.
3. The OpenSSL BIGNUM result, converted from hexadecimal to decimal.

```python
print(pow(7, 13, 17))
print(pow(2, 10, 17))
```

Check that all three agree. If they disagree, the code is wrong or the hand calculation is wrong; do not assume the program is correct because it compiled cleanly.

## Common Errors

- Forgetting `mod == 0` handling leads to division by zero on the first reduction.
- Using signed integers can produce negative results when the product wraps.
- Reducing only at the end overflows even for modest inputs; reduce at every step.
- Passing an uninitialised output pointer to `BN_hex2bn` is undefined behaviour. Always initialise BIGNUM pointers to NULL before calling it.
- Forgetting `OPENSSL_free` on the string returned by `BN_bn2hex` causes a small leak that matters in long-running services.

## Troubleshooting

If `BN_mod_exp` fails and `ERR_print_errors_fp` prints a reason, read the reason string before changing code. Common causes include a zero modulus and a null BIGNUM.

If the linker reports `undefined reference to BN_mod_exp`, the `-lcrypto` flag is missing or placed before the source file on the command line. Place libraries after the source file.

## Cleanup

```bash
rm -f modexp modexp_bn
```

No key material was written to disk.

## Knowledge Check

1. Why does square-and-multiply take about $\log_2 e$ steps rather than $e$ steps?
2. State the modular multiplication identity that justifies reducing after every operation.
3. What goes wrong if you skip the overflow check with `uint64_t`?
4. Why is variable-time exponentiation dangerous when the exponent is secret?
5. What does `BN_CTX` provide, and why does `BN_mod_exp` need it?

## References

- [FIPS 186-5: Digital Signature Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.186-5.pdf) — NIST, 2023. Accessed 2026-11-24.
- [BN_mod_exp manual page](https://docs.openssl.org/3.0/man3/BN_mod_exp/) — OpenSSL Project, 3.0. Accessed 2026-11-24.
- [BN_CTX manual page](https://docs.openssl.org/3.0/man3/BN_CTX/) — OpenSSL Project, 3.0. Accessed 2026-11-24.
- [RSA problem and modular exponentiation, RFC 8017](https://www.rfc-editor.org/rfc/rfc8017) — IETF, 2016. Accessed 2026-11-24.
- [GCC documentation for __builtin_mul_overflow](https://gcc.gnu.org/onlinedocs/gcc/Integer-Overflow-Builtins.html) — GNU Project, current. Accessed 2026-11-24.
- [Handbook of Applied Cryptography, Chapter 14: Efficient Exponentiation](https://cacr.uwaterloo.ca/hac/about/chap14.pdf) — Menezes, Oorschot, Vanstone, 1996. Accessed 2026-11-24.
