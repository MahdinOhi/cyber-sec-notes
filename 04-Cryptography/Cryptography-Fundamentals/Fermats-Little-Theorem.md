---
title: Fermat's Little Theorem
aliases:
  - Fermat Little Theorem
  - FLT
tags:
  - cryptography
  - mathematics
  - number-theory
type: math
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Fermat's Little Theorem

> [!info]+ Key idea
>
> Fermat's little theorem states that raising an integer not divisible by a prime $p$ to the power $p-1$ gives 1 modulo $p$. It provides a fast way to compute inverses in prime fields, it is the foundation of the Miller-Rabin primality test, and it supplies part of the correctness argument for RSA.

## 1. Statement of the theorem

Let $p$ be a prime number and let $a$ be an integer. If $\gcd(a, p) = 1$, equivalently if $p$ does not divide $a$, then

\[ a^{p-1} \equiv 1 \pmod{p} \]

where $p$ is a prime modulus, $a$ is an integer coprime to $p$, $p-1$ is the exponent, and the congruence says that $a^{p-1} - 1$ is divisible by $p$.

A second form, valid for every integer $a$ whether or not $p$ divides it, is

\[ a^{p} \equiv a \pmod{p} \]

where $p$ is prime and $a$ is any integer. The two forms are equivalent: if $p \nmid a$, multiply the first form by $a$ to get the second; if $p \mid a$, both sides of the second form are congruent to 0.

Worked example: let $p = 7$ and $a = 3$. Then $p - 1 = 6$ and $3^{6} = 729$. Dividing 729 by 7 gives quotient 104 and remainder 1 because $7 \cdot 104 = 728$, so $3^{6} \equiv 1 \pmod{7}$. The second form gives $3^{7} = 2187$ and $2187 = 7 \cdot 312 + 3$, so $3^{7} \equiv 3 \pmod{7}$.

Worked counterexample to over-generalisation: let $n = 9$ and $a = 2$. Then $2^{8} = 256$ and $256 \bmod 9 = 4$, not 1. The theorem requires a prime modulus.

## 2. Historical background

Pierre de Fermat stated the result in a letter in 1640, in the context of perfect numbers and prime divisors of expressions of the form $2^{k}-1$. He did not publish a proof. Leonhard Euler gave the first published proof in 1736, using what would now be recognised as group-theoretic reasoning, and later generalised the theorem to composite moduli; that generalisation is [[Eulers-Theorem]].

The theorem is called "little" to distinguish it from Fermat's Last Theorem, which concerns integer solutions of $x^{n} + y^{n} = z^{n}$ and is unrelated to cryptography. Confusing the two is a common beginner error.

## 3. Why the theorem is true

One clean proof uses the multiplication map. Consider the $p-1$ nonzero residues modulo $p$, namely $1, 2, \ldots, p-1$. Multiply each by $a$, where $\gcd(a,p)=1$, to obtain the residues $a, 2a, \ldots, (p-1)a$ reduced modulo $p$. None of these is zero, because $p$ dividing $ka$ would imply $p$ divides $k$ or $a$, and both are impossible for $1 \le k \le p-1$ with $p \nmid a$. The residues are also distinct: if $ia \equiv ja \pmod{p}$, then $(i-j)a \equiv 0 \pmod{p}$, and cancelling $a$ gives $i \equiv j \pmod{p}$, hence $i = j$ within the chosen range.

Therefore multiplication by $a$ merely permutes the nonzero residues. The product of the original residues equals the product of the permuted ones:

\[ 1 \cdot 2 \cdots (p-1) \equiv (a \cdot 1)(a \cdot 2) \cdots (a \cdot (p-1)) \equiv a^{p-1} \, (p-1)! \pmod{p} \]

where $p$ is the prime modulus, $a$ is coprime to $p$, and $(p-1)!$ denotes the product of the integers from 1 to $p-1$. Since $(p-1)!$ is not divisible by $p$, it is invertible modulo $p$, so it may be cancelled to obtain $a^{p-1} \equiv 1 \pmod{p}$.

A second proof uses the binomial theorem and the fact that $\binom{p}{k}$ is divisible by $p$ for $0 < k < p$ when $p$ is prime, giving $(x+1)^{p} \equiv x^{p} + 1 \pmod{p}$, then induction on $a$ proves $a^{p} \equiv a \pmod{p}$.

## 4. Consequences used in cryptography

The theorem has three consequences that appear constantly.

First, inversion in a prime field:

\[ a^{-1} \equiv a^{p-2} \pmod{p} \]

where $p$ is prime, $a$ is nonzero modulo $p$, and $p-2$ is the exponent. This follows by dividing $a^{p-1} \equiv 1$ by $a$. In elliptic curve implementations over prime fields, this formula is an alternative to the extended Euclidean algorithm for computing coordinate inverses, though exponentiation is usually slower.

Second, exponent reduction: for $p$ prime and $a \not\equiv 0 \pmod{p}$,

\[ a^{k} \equiv a^{k \bmod (p-1)} \pmod{p} \]

where $k$ is a non-negative integer exponent and $p-1$ is the order of the multiplicative group modulo $p$. This lets a verifier reduce a large exponent before exponentiating, and it explains why group orders matter so much in protocol design.

Third, the Fermat primality test: choose a random base $a$ with $2 \le a \le n-2$ and check whether $a^{n-1} \equiv 1 \pmod{n}$. If not, $n$ is certainly composite. If yes, $n$ may be prime. Repeating with independent bases gives increasing confidence, but not a proof.

The relationships are summarised below.

```mermaid
flowchart TD
    T["Fermat little theorem for prime p"] --> I["Inverse formula a to the power p minus two"]
    T --> R["Reduce exponents modulo p minus one"]
    T --> P["Fermat primality test"]
    P --> L["Limitation: Carmichael numbers pass for all coprime bases"]
    L --> M["Use Miller-Rabin which adds strong witness checks"]
```

The diagram makes the limitation explicit: the Fermat test alone is not safe for generating cryptographic primes, because certain composites satisfy the congruence for every base coprime to them.

## 5. Carmichael numbers and the converse error

The converse of Fermat's little theorem is false. A composite integer $n$ is called a Carmichael number if $a^{n-1} \equiv 1 \pmod{n}$ for every integer $a$ with $\gcd(a,n)=1$. The smallest example is $n = 561 = 3 \cdot 11 \cdot 17$. Such a number passes the Fermat test for every coprime base, so a primality procedure based only on Fermat's theorem can accept a composite prime candidate.

Korselt's criterion characterises these numbers: a composite squarefree integer $n$ is Carmichael if $p-1$ divides $n-1$ for every prime divisor $p$ of $n$. For $n = 561$, the divisors 3, 11, and 17 give $p-1$ values of 2, 10, and 16, all of which divide 560. This is why [[Prime-Numbers]] uses Miller-Rabin instead of the Fermat test for key generation.

Even without Carmichael numbers, the Fermat test has a weakness: for any odd composite that is not Carmichael, at least half of the possible bases are witnesses to compositeness, so several rounds drive the error probability down. Miller-Rabin strengthens the test by examining square roots of 1 and achieves a bound of one quarter per round.

## 6. Worked numerical examples

Example one, inverse in a prime field: find $3^{-1} \bmod 11$. By the formula, $3^{-1} \equiv 3^{11-2} = 3^{9} \pmod{11}$. Compute by squaring: $3^{2} = 9$, $3^{4} = 81 \equiv 4 \pmod{11}$, $3^{8} \equiv 4^{2} = 16 \equiv 5 \pmod{11}$, and $3^{9} = 3^{8} \cdot 3 = 5 \cdot 3 = 15 \equiv 4 \pmod{11}$. Check: $3 \cdot 4 = 12 \equiv 1 \pmod{11}$. The extended Euclidean algorithm gives the same answer, as shown in [[Multiplicative-Inverses]].

Example two, exponent reduction: compute $2^{100} \bmod 13$. Here $p = 13$, so exponents may be reduced modulo 12. Since $100 \bmod 12 = 4$, we have $2^{100} \equiv 2^{4} = 16 \equiv 3 \pmod{13}$. Direct exponentiation would need far more work.

Example three, a Fermat test that detects compositeness: test $n = 15$ with base $a = 2$. Compute $2^{14} \bmod 15$. Since $2^{4} = 16 \equiv 1 \pmod{15}$, we get $2^{14} = 2^{12} \cdot 2^{2} \equiv 1 \cdot 4 = 4 \pmod{15}$, which is not 1, so 15 is composite.

Example four, a Fermat test that fails: test $n = 341 = 11 \cdot 31$ with base $a = 2$. Since $2^{10} \equiv 1 \pmod{341}$ can be verified by direct computation, $2^{340} = (2^{10})^{34} \equiv 1 \pmod{341}$, so base 2 declares 341 probably prime even though $11 \cdot 31 = 341$. Such a base is called a Fermat liar for that composite.

## 7. Ordinary integer arithmetic versus arithmetic in a prime field

In ordinary integer arithmetic, $a^{p-1}$ is an enormous number for even modest $p$; for $p = 101$ and $a = 2$ it has about 31 digits. There is no simplification and no wraparound. In arithmetic modulo $p$, the same power collapses to 1, so exponentiation can be reduced to a short chain of squarings on values smaller than $p$.

The theorem also highlights a structural difference from composite moduli. Modulo a prime $p$, every nonzero residue has order dividing $p-1$, and the set of nonzero residues forms a cyclic group; see [[Groups]]. Modulo a composite $n$, the order of a unit divides $\phi(n)$ rather than $n-1$, which is why [[Eulers-Theorem]] uses the totient and why RSA key generation needs $\phi(n)$ or $\lambda(n)$. Assuming that $a^{n-1} \equiv 1 \pmod{n}$ for a composite $n$ is a category error, not merely a numerical mistake.

## 8. Python implementation

The script implements the Fermat test and the inversion formula, and demonstrates both a true prime and a composite that fools base 2.

```python
# Educational Fermat theorem demonstrations, not production primality code

import secrets

def fermat_test(n: int, rounds: int = 40) -> bool:
    """Return True if n passes rounds of Fermat tests with secure random bases."""
    if n < 2:
        return False
    if n in (2, 3):
        return True
    if n % 2 == 0:
        return False
    for _ in range(rounds):
        base = secrets.randbelow(n - 3) + 2
        if pow(base, n - 1, n) != 1:
            return False
    return True

def inverse_in_prime_field(a: int, p: int) -> int:
    """Return a inverse modulo the prime p using Fermats formula."""
    if p < 2:
        raise ValueError("The modulus must be a prime")
    residue = a % p
    if residue == 0:
        raise ValueError("Zero has no inverse")
    return pow(residue, p - 2, p)

print(pow(3, 6, 7))                         # 1
print(inverse_in_prime_field(3, 11))        # 4
print(pow(2, 100, 13))                      # 3
print(pow(2, 340, 341))                     # 1, a Fermat liar case
print(fermat_test(97))                      # True
print(fermat_test(341))                     # Almost always False, but can pass
```

The `pow(base, exponent, modulus)` call performs modular exponentiation by repeated squaring, so each test costs only a few hundred multiplications even for large inputs. Dependencies are Python 3.11 standard library only and no installation is required. The first four outputs are deterministic and were verified by the worked examples. The two `fermat_test` calls are probabilistic because bases are random; 341 is expected to fail in almost every run but base 11 or base 31 among others can behave differently, so treat that line as illustrative rather than a fixed test vector. The function is educational: production code must use a checked library and preferably Miller-Rabin or Baillie-PSW with deterministic guarantees for the relevant range. No timing or side-channel testing was performed.

## 9. Cryptographic algorithms that use Fermat's little theorem

- RSA correctness is often argued with the theorem in the special case where the message is a multiple of one prime factor; the full argument uses [[Chinese-Remainder-Theorem]] and [[Eulers-Theorem]].
- Diffie-Hellman security parameter selection relies on Fermat's theorem to reason about the order of elements in $\mathbb{Z}_{p}^{*}$, whose size is $p-1$.
- Miller-Rabin primality testing starts from Fermat's theorem and adds square-root checks to defeat liars and Carmichael numbers.
- DSA and ECDSA reduce exponents modulo the subgroup order, a generalisation of the exponent-reduction consequence.
- Elliptic curve implementations over prime fields can compute inverses with $a^{p-2}$ when a constant-time inversion routine is available.
- Fermat-like tests appear in library key-generation routines as an early rejection step before more expensive checks.

## 10. Common mathematical mistakes

- Applying the theorem with a composite modulus. The exponent $n-1$ is correct only when $n$ is prime.
- Ignoring the coprimality condition in the first form. If $p \mid a$, then $a^{p-1} \equiv 0 \pmod{p}$, not 1; use the form $a^{p} \equiv a \pmod{p}$ instead.
- Treating a passing Fermat test as a proof of primality. Carmichael numbers and ordinary liars make it a probabilistic test only.
- Confusing this theorem with Fermat's Last Theorem about $x^{n}+y^{n}=z^{n}$.
- Reducing exponents modulo $p$ instead of $p-1$. The order of the multiplicative group is $p-1$, so that is the correct modulus for exponents of nonzero elements.
- Using `pow(a, p - 2, p)` when $p$ might be composite. For a composite modulus use the extended Euclidean algorithm and verify the result.
- Assuming the inverse formula is always faster than extended Euclid. Exponentiation with a large prime can be slower; measure for the target platform.

## 11. Additional worked examples and refinements

Example: reduce a huge exponent in a prime field. Compute $7^{222} \bmod 13$ using the exponent-reduction consequence. Since $p = 13$, exponents of nonzero elements may be reduced modulo $p-1 = 12$. The exponent $222 = 18 \cdot 12 + 6$, so $7^{222} \equiv 7^{6} \pmod{13}$. Compute $7^{2} = 49 \equiv 10$, $7^{4} \equiv 10^{2} = 100 \equiv 9$, and $7^{6} = 7^{4} \cdot 7^{2} \equiv 9 \cdot 10 = 90 \equiv 12 \pmod{13}$. This agrees with repeated squaring on the full exponent and shows how dramatically the theorem shortens hand calculation.

Example: a base divisible by the prime. Let $p = 5$ and $a = 10$. The first form of the theorem does not apply because $5 \mid 10$, and indeed $10^{4} = 10000 \equiv 0 \pmod{5}$, not 1. The second form gives $10^{5} = 100000 \equiv 0 \equiv 10 \pmod{5}$, which is true. Using the wrong form for a divisible base is a common error in primality-test implementations that fail to pre-filter small factors.

Refinement: the Fermat quotient. For a prime $p$ and a base $a$ not divisible by $p$, the integer

\[ q_p(a) = \frac{a^{p-1} - 1}{p} \]

where $p$ is prime, $a$ is coprime to $p$, and $q_p(a)$ is called the Fermat quotient, is always an integer by Fermat's little theorem. Its value is used in some primality criteria and in the study of Wieferich primes, which are primes satisfying $q_p(2) \equiv 0 \pmod{p}$. Only two Wieferich primes are known below $6.7 \times 10^{15}$, namely 1093 and 3511. They are a curiosity rather than a cryptographic concern, but they illustrate that the arithmetic surrounding the theorem has subtle structure.

Carmichael numbers were named after Robert Carmichael, who described them in 1910, though examples were known earlier. Korselt's criterion, published in 1899, gives the characterisation used in the main text. The smallest Carmichael number 561 has only three prime factors, and larger ones are plentiful enough that a Fermat-only primality test is unacceptable for key generation. Miller's 1976 test and the Rabin refinement in 1980 addressed this by adding square-root checks; see [[Prime-Numbers]].

## 12. Where to go next

[[Eulers-Totient-Function]] counts the invertible residues for any modulus, and [[Eulers-Theorem]] generalises $a^{p-1} \equiv 1 \pmod{p}$ to $a^{\phi(n)} \equiv 1 \pmod{n}$. Together they complete the mathematical foundation of RSA.

## References

- [Handbook of Applied Cryptography, Chapter 4](https://cacr.uwaterloo.ca/hac/) — Menezes, A. J., van Oorschot, P. C., and Vanstone, S. A., CRC Press, 1996. Accessed 2026-11-24.
- [A Computational Introduction to Number Theory and Algebra, Chapter 2](https://shoup.net/ntb/) — Shoup, V., Cambridge University Press, 2nd edition, 2008. Accessed 2026-11-24.
- [Discrete Mathematics and Its Applications, Section 4.4](https://www.mheducation.com/) — Rosen, K. H., McGraw-Hill, 8th edition, 2019. Accessed 2026-11-24.
- [NIST FIPS 186-5: Digital Signature Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.186-5.pdf) — NIST, 2023. Accessed 2026-11-24.
- [RFC 8017: PKCS #1, RSA Cryptography Specifications Version 2.2](https://www.rfc-editor.org/rfc/rfc8017) — IETF, 2016. Accessed 2026-11-24.
- [Python 3 documentation: Built-in Functions, pow](https://docs.python.org/3/library/functions.html) — Python Software Foundation, current. Accessed 2026-11-24.
