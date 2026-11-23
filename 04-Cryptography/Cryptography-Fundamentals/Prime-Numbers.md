---
title: Prime Numbers
aliases:
  - Primes
  - Primality
tags:
  - cryptography
  - mathematics
  - number-theory
  - primes
type: math
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Prime Numbers

> [!info]+ Key idea
>
> A prime number is an integer greater than 1 that has no positive divisors other than 1 and itself. Primes are the building blocks of modular arithmetic because the integers modulo a prime form a field in which every nonzero element has an inverse, a property that RSA key generation and Diffie-Hellman parameter selection depend on.

## 1. Definition and first examples

An integer $p > 1$ is prime if the only positive integers that divide it are 1 and $p$. An integer greater than 1 that is not prime is composite, meaning it can be written as a product of two smaller positive integers. The number 1 is neither prime nor composite; it is called a unit and treating it as prime would break the uniqueness statements below.

The first primes are 2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, and 37. The number 2 is the only even prime, and consequently the only prime whose parity is even. The number 4 is composite because $4 = 2 \cdot 2$, and 9 is composite because $9 = 3 \cdot 3$. Two integers $a$ and $b$ are called coprime or relatively prime when $\gcd(a, b) = 1$, a condition explored in [[Greatest-Common-Divisor]].

The importance of primes comes from the fundamental theorem of arithmetic, which states that every integer $n > 1$ can be written as a product of primes in exactly one way up to the order of the factors:

\[ n = p_1^{e_1} \, p_2^{e_2} \cdots p_k^{e_k} \]

where $p_1 < p_2 < \cdots < p_k$ are distinct prime numbers, each $e_i$ is a positive integer exponent giving the multiplicity of $p_i$, and $k$ is the number of distinct prime factors. For example, $360 = 2^{3} \cdot 3^{2} \cdot 5$, and no other multiset of primes multiplies to 360. This theorem is why factoring a large composite is a well-defined problem with a unique answer, and it is the assumption behind RSA's one-way behaviour.

## 2. A short history

Euclid of Alexandria proved around 300 BCE that there are infinitely many primes, a result recorded in Book IX of the Elements. The Chinese sieve tradition and the sieve of Eratosthenes, devised in the third century BCE, gave a practical method for enumerating primes up to a bound. Pierre de Fermat studied primes in the seventeenth century and conjectured, incorrectly as it turned out, that all numbers of the form $2^{2^{k}} + 1$ are prime. Leonhard Euler later showed that Fermat's conjecture fails and proved the convenience of using base 2 for primality checks through what is now called Fermat's little theorem, discussed in [[Fermats-Little-Theorem]].

Carl Friedrich Gauss and Adrien-Marie Legendre conjectured the prime number theorem in the late eighteenth century, and Jacques Hadamard and Charles de la Vallée Poussin proved it independently in 1896. The theorem says that the number of primes not exceeding $x$, written $\pi(x)$, satisfies

\[ \pi(x) \sim \frac{x}{\ln x} \]

where $x$ is a large positive real number, $\pi(x)$ is the prime-counting function, $\ln x$ is the natural logarithm of $x$, and the symbol $\sim$ means that the ratio of the two sides tends to 1 as $x$ grows without bound. A sharper approximation is the logarithmic integral $\operatorname{Li}(x) = \int_{2}^{x} \frac{dt}{\ln t}$. For $x = 10^{6}$ there are 78,498 primes, while $x / \ln x$ is about 72,382, so the asymptotic estimate is already within roughly eight percent.

The twentieth century turned primes from a pure-math curiosity into an engineering resource. The RSA cryptosystem, published in 1977, uses two large primes to build a composite modulus. Diffie-Hellman key exchange uses a large prime modulus and, for maximum security, a prime $p$ such that $(p-1)/2$ is also prime. Modern standards specify exact generation procedures and parameter sizes; FIPS 186-5 covers prime generation for digital signatures, and RFC 8017 covers RSA key generation.

## 3. Why there are infinitely many primes

Euclid's proof is a model of reasoning by contradiction and is worth reproducing because it shows that no finite list can ever suffice for cryptography.

Assume there are only finitely many primes $p_1, p_2, \ldots, p_k$. Construct the integer

\[ N = p_1 p_2 \cdots p_k + 1 \]

where each $p_i$ is one of the assumed finitely many primes and $k$ is their count. The integer $N$ is greater than 1, so by the fundamental theorem it has at least one prime divisor $q$. If $q$ were one of the listed primes $p_i$, then $q$ would divide the product $p_1 p_2 \cdots p_k$ and also divide $N$, so $q$ would divide their difference $N - p_1 p_2 \cdots p_k = 1$, which is impossible because no prime divides 1. Therefore $q$ is a prime not in the list, contradicting the assumption that the list was complete. Hence infinitely many primes exist.

A modern refinement gives a lower bound on the $n$-th prime: for $n \ge 6$, the $n$-th prime is greater than $n(\ln n + \ln \ln n)$. This bound matters for parameter selection because it tells us that the search space for primes of a given size is large enough that an adversary cannot precompute all of them.

## 4. The classification picture

The following diagram organises the positive integers by factorisation structure and links that structure to the algebraic property that cryptography exploits.

```mermaid
flowchart TD
    POS["Positive integers"] --> ONE["The unit 1"]
    POS --> PRIME["Prime numbers with exactly two divisors"]
    POS --> COMP["Composite numbers with more than two divisors"]
    PRIME --> FIELD["Z modulo p is a field with all nonzero elements invertible"]
    COMP --> RING["Z modulo n is a ring with zero divisors"]
    FIELD --> DH["Diffie-Hellman and elliptic curve prime fields"]
    RING --> RSA["RSA uses a composite modulus with a hidden factorisation"]
```

The field property of $\mathbb{Z}_{p}$ follows because if $p$ is prime and $a$ is not divisible by $p$, then $\gcd(a, p) = 1$, so [[Extended-Euclidean-Algorithm]] produces an inverse. If $n$ is composite with factor $n = uv$, then $u$ and $v$ are nonzero residues whose product is $0 \bmod n$, so cancellation fails and the structure is only a ring; see [[Rings]] and [[Fields]].

## 5. Finding primes by trial division and sieving

The simplest primality test checks all candidate divisors up to $\sqrt{n}$. If $n = ab$ with $1 < a \le b < n$, then $a \le \sqrt{n}$, so a divisor must exist in that range and none need be checked above it.

Worked example: test whether 97 is prime. The square root of 97 is about 9.85, so only the primes 2, 3, 5, and 7 need checking. 97 is odd, its digit sum 16 is not divisible by 3, it does not end in 0 or 5, and $97 = 7 \cdot 13 + 6$. None divide 97, so 97 is prime. Testing 91: the same candidates apply, and $91 = 7 \cdot 13$, so 91 is composite.

Trial division is far too slow for cryptographic primes. A 1024-bit prime has roughly 308 decimal digits, and $\sqrt{n}$ is itself a 512-bit number, so no enumeration can reach it. The sieve of Eratosthenes is efficient for listing all primes below a modest bound but likewise cannot enumerate primes of cryptographic size. Large primes are instead generated by choosing random odd candidates of the desired bit length and running a probabilistic primality test.

## 6. The Miller-Rabin primality test

The Miller-Rabin test is the standard practical method for generating cryptographic primes. It is probabilistic: a composite number passes one round with probability at most one quarter, and after $t$ independent rounds the probability of accepting a composite is at most $4^{-t}$. The test relies on two facts about primes derived from [[Fermats-Little-Theorem]].

Given an odd candidate $n > 3$, write

\[ n - 1 = d \cdot 2^{s} \]

where $d$ and $s$ are positive integers, $s \ge 1$, and $d$ is odd. For a randomly chosen base $a$ with $2 \le a \le n - 2$, compute the sequence

\[ x_0 = a^{d} \bmod n, \qquad x_{j+1} = x_j^{2} \bmod n \quad \text{for } j = 0, 1, \ldots, s-2 \]

where $a$ is the test base, $d$ and $s$ come from the decomposition of $n-1$, and each $x_j$ is a residue modulo $n$. The candidate passes this round if $x_0 = 1$ or if some $x_j = n - 1$ for $j$ between 0 and $s-1$. These conditions hold for every prime $n$ because the only square roots of 1 modulo a prime are 1 and $n-1$; a composite that satisfies them for a base is called a strong pseudoprime to that base.

Worked example: test $n = 21$, which is composite. Write $21 - 1 = 20 = 5 \cdot 2^{2}$, so $d = 5$ and $s = 2$. Choose base $a = 2$. Compute $x_0 = 2^{5} \bmod 21 = 32 \bmod 21 = 11$. Compute $x_1 = 11^{2} \bmod 21 = 121 \bmod 21 = 16$, because $121 = 5 \cdot 21 + 16$. Neither 11 nor 16 equals 1 or $20 = n-1$, so 21 is declared composite, correctly.

Worked example: test $n = 17$. Write $16 = 1 \cdot 2^{4}$, so $d = 1$ and $s = 4$. Choose base $a = 3$. Compute $x_0 = 3^{1} \bmod 17 = 3$. Then $x_1 = 9$, $x_2 = 81 \bmod 17 = 13$, and $x_3 = 169 \bmod 17 = 16 = n-1$. The sequence reached $n-1$, so 17 passes this round. Additional independent bases make the conclusion reliable.

## 7. Special prime forms used in cryptography

Certain prime shapes make arithmetic faster or resist particular attacks.

- Mersenne primes have the form $2^{k} - 1$ where $k$ is prime. Reduction modulo such a prime uses a single fold because $2^{k} \equiv 1 \pmod{p}$, so a high bit can be replaced by a low bit. The prime $2^{127} - 1$ was used in early cryptographic experiments.
- Generalised Mersenne primes have the form $f(2^{k})$ for a sparse polynomial $f$, which allows very fast reduction. Curve25519 uses $2^{255} - 19$ and Curve448 uses $2^{448} - 2^{224} - 1$; see RFC 7748.
- Safe primes have the form $p = 2q + 1$ where $q$ is also prime. The multiplicative group modulo $p$ then has a subgroup of prime order $q$, which prevents small-subgroup attacks in Diffie-Hellman.
- Strong primes were historically recommended for RSA to resist Pollard's $p-1$ and $p+1$ factoring methods. Current guidance emphasises sufficient size and randomness over elaborate strong-prime conditions; see RFC 8017 and NIST SP 800-56B.

The following table summarises where each form appears.

| Prime form | Defining condition | Main advantage | Used by |
|---|---|---|---|
| Mersenne | $p = 2^{k} - 1$ with $k$ prime | Very cheap reduction | Early experimental systems |
| Generalised Mersenne | $p = f(2^{k})$ with sparse $f$ | Fast reduction in software | Curve25519, Curve448 |
| Safe prime | $p = 2q + 1$ with $q$ prime | Large prime-order subgroup | Finite-field Diffie-Hellman |
| Random prime | Chosen uniformly from a bit range | No special structure to exploit | RSA moduli under RFC 8017 |

## 8. Python implementation

The script below implements trial division, the sieve, and Miller-Rabin with cryptographically secure randomness from the `secrets` module. The `secrets` module is required because predictable bases would allow an adversary to craft a composite that passes every round.

```python
# Educational primality tools. Use a vetted library for production key generation.

import secrets

def trial_division_is_prime(n: int) -> bool:
    """Test primality by checking divisors up to the square root."""
    if n < 2:
        return False
    if n % 2 == 0:
        return n == 2
    divisor = 3
    while divisor * divisor <= n:
        if n % divisor == 0:
            return False
        divisor += 2
    return True


def sieve(limit: int) -> list[int]:
    """Return every prime up to and including limit."""
    if limit < 2:
        return []
    flags = [True] * (limit + 1)
    flags[0] = flags[1] = False
    candidate = 2
    while candidate * candidate <= limit:
        if flags[candidate]:
            for multiple in range(candidate * candidate, limit + 1, candidate):
                flags[multiple] = False
        candidate += 1
    return [value for value, is_prime in enumerate(flags) if is_prime]


def decompose(n_minus_one: int) -> tuple[int, int]:
    """Write an even integer as d times two to the power s with d odd."""
    s = 0
    d = n_minus_one
    while d % 2 == 0:
        d //= 2
        s += 1
    return d, s


def miller_rabin_round(n: int, base: int, d: int, s: int) -> bool:
    """Run one strong-probable-prime round for the given base."""
    x = pow(base, d, n)
    if x == 1 or x == n - 1:
        return True
    for _ in range(s - 1):
        x = pow(x, 2, n)
        if x == n - 1:
            return True
    return False


def is_probable_prime(n: int, rounds: int = 40) -> bool:
    """Return True if n passes rounds of Miller-Rabin with secure random bases."""
    if n < 2:
        return False
    small_primes = [2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37]
    for prime in small_primes:
        if n == prime:
            return True
        if n % prime == 0:
            return False
    d, s = decompose(n - 1)
    for _ in range(rounds):
        base = secrets.randbelow(n - 3) + 2
        if not miller_rabin_round(n, base, d, s):
            return False
    return True

print(trial_division_is_prime(97))       # True
print(trial_division_is_prime(91))       # False
print(sieve(30))                         # [2, 3, 5, 7, 11, 13, 17, 19, 23, 29]
print(is_probable_prime(97))             # True
print(is_probable_prime(2**127 - 1))     # True, a known Mersenne prime
```

Dependencies are Python 3.11 standard library only. No installation is required. The small outputs are deterministic and were checked by inspection. The Mersenne case with exponent 127 is a documented prime and the function is expected to return True; statistical behaviour over random candidates was not measured, and the implementation has not been subjected to constant-time analysis. With 40 rounds the theoretical false-accept bound is $4^{-40} \approx 8.3 \times 10^{-25}$, which is smaller than typical hardware failure rates, but production systems should still use maintained libraries such as OpenSSL or the `cryptography` package rather than this educational code.

## 9. Ordinary integer arithmetic versus prime-modulus arithmetic

In ordinary integer arithmetic the fact that 3 and 7 are primes is a statement about their divisors and has no effect on how $3 \cdot 7$ is computed. In arithmetic modulo $p$ with $p$ prime, primality changes the entire algebraic character of the system. Every nonzero residue has a multiplicative inverse, the cancellation law holds, and there are no zero divisors. Modulo a composite $n$, the residue 2 may have no inverse, and two nonzero residues can multiply to zero.

This is why RSA, which deliberately uses a composite modulus, must know the factorisation to compute $\phi(n)$ and why factoring $n$ breaks the system. Diffie-Hellman instead chooses a prime modulus precisely so that it can work inside the large prime-order subgroup where exponentiation is a permutation. Elliptic curve cryptography over a prime field uses the same principle with field elements replaced by curve points.

## 10. Cryptographic algorithms that use primes

- RSA key generation chooses two large random primes $p$ and $q$, sets $n = pq$, and computes $\phi(n) = (p-1)(q-1)$ using [[Eulers-Totient-Function]].
- Finite-field Diffie-Hellman uses a prime $p$ and a generator $g$ of a subgroup of large prime order $q$; FIPS 186-5 and RFC 3526 specify suitable groups.
- DSA and ECDSA reduce computations modulo a prime subgroup order $q$.
- ECDH over prime curves such as NIST P-256 and curve25519 performs all coordinate arithmetic in $\mathbb{F}_{p}$.
- Miller-Rabin and the Baillie-PSW test are used internally by key generation routines to check candidate primes.
- Hash-based constructions sometimes use primes to define message padding lengths or domain-separation constants, though most use powers of two instead.

## 11. Common mathematical mistakes

- Treating 1 as prime. This destroys uniqueness in the fundamental theorem of arithmetic because factors of 1 could be inserted arbitrarily.
- Assuming that a number passing Fermat's little theorem for one base is prime. Carmichael numbers pass for every base coprime to them, which is why Miller-Rabin is preferred.
- Using `random` instead of `secrets` to choose Miller-Rabin bases. Predictable bases can be defeated by adversarially constructed pseudoprimes.
- Confusing safe primes with strong primes. A safe prime has the form $2q+1$ with $q$ prime; a strong prime is defined by conditions on the factors of $p-1$ and $p+1$.
- Believing that primality testing scales like factoring. Testing is fast and in the complexity class BPP in practice, while factoring a 2048-bit RSA modulus is infeasible with known classical algorithms.
- Generating primes that are too close together or share bits. RSA requires independent random primes with sufficient entropy from an approved generator; see [[Entropy]] and [[Secure-Random-Number-Generation]] in the concepts module.
- Reusing a prime-generated parameter across unrelated systems without checking subgroup order. This can expose a system to precomputation attacks such as Logjam.

## 12. Where to go next

[[Greatest-Common-Divisor]] and [[Euclidean-Algorithm]] provide the tool for testing coprimality and computing inverses, [[Fermats-Little-Theorem]] and [[Eulers-Theorem]] explain the correctness of modular exponentiation, and [[Chinese-Remainder-Theorem]] explains the fast RSA decryption technique that uses $p$ and $q$ separately.

## References

- [Handbook of Applied Cryptography, Chapter 4](https://cacr.uwaterloo.ca/hac/) — Menezes, A. J., van Oorschot, P. C., and Vanstone, S. A., CRC Press, 1996. Accessed 2026-11-24.
- [A Computational Introduction to Number Theory and Algebra](https://shoup.net/ntb/) — Shoup, V., Cambridge University Press, 2nd edition, 2008. Accessed 2026-11-24.
- [NIST FIPS 186-5: Digital Signature Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.186-5.pdf) — NIST, 2023. Accessed 2026-11-24.
- [NIST SP 800-56B Revision 2: Recommendation for Pair-Wise Key Establishment Using Integer Factorization Cryptography](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-56Br2.pdf) — NIST, 2019. Accessed 2026-11-24.
- [RFC 8017: PKCS #1, RSA Cryptography Specifications Version 2.2](https://www.rfc-editor.org/rfc/rfc8017) — IETF, 2016. Accessed 2026-11-24.
- [RFC 7748: Elliptic Curves for Security](https://www.rfc-editor.org/rfc/rfc7748) — IETF, 2016. Accessed 2026-11-24.
- [Python 3 documentation: secrets, Generation of Secure Random Numbers](https://docs.python.org/3/library/secrets.html) — Python Software Foundation, current. Accessed 2026-11-24.
