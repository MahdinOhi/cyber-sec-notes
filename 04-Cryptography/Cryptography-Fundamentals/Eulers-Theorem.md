---
title: Euler's Theorem
aliases:
  - Euler Theorem
  - Euler-Fermat Theorem
tags:
  - cryptography
  - mathematics
  - number-theory
type: math
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Euler's Theorem

> [!info]+ Key idea
>
> Euler's theorem says that if $a$ and $n$ are coprime, then $a^{\phi(n)} \equiv 1 \pmod{n}$, where $\phi(n)$ is Euler's totient function. It generalises Fermat's little theorem to composite moduli and supplies the core correctness argument for RSA encryption and decryption.

## 1. Statement and historical context

Let $n$ be a positive integer and let $a$ be an integer with $\gcd(a, n) = 1$. Then

\[ a^{\phi(n)} \equiv 1 \pmod{n} \]

where $a$ is the base, $n$ is the positive modulus, $\phi(n)$ is Euler's totient function counting the invertible residues modulo $n$, and the congruence states that $a^{\phi(n)} - 1$ is divisible by $n$.

Leonhard Euler published this result in 1760 as a generalisation of the theorem his friend Fermat had stated about prime moduli a century earlier. When $n = p$ is prime, $\phi(p) = p-1$ and Euler's theorem reduces exactly to [[Fermats-Little-Theorem]]. The generalisation matters because RSA uses a composite modulus $n = pq$, for which the exponent must be $\phi(n)$ or the Carmichael function $\lambda(n)$, not $n-1$.

Worked example: let $n = 10$ and $a = 3$. Since $\phi(10) = 4$, the theorem predicts $3^{4} \equiv 1 \pmod{10}$. Indeed $3^{4} = 81 = 8 \cdot 10 + 1$.

Worked example: let $n = 12$ and $a = 5$. Since $\phi(12) = 4$, we compute $5^{4} = 625 = 52 \cdot 12 + 1$, so $625 \equiv 1 \pmod{12}$.

Worked example showing the coprimality requirement: let $n = 12$ and $a = 2$. Here $\gcd(2,12) = 2$, so the theorem does not apply. Indeed $2^{4} = 16 \equiv 4 \pmod{12}$, not 1.

## 2. Two proofs

The group-theoretic proof is the shortest. The invertible residues modulo $n$ form a group $\mathbb{Z}_{n}^{*}$ of order $\phi(n)$ under multiplication modulo $n$; see [[Groups]] and [[Eulers-Totient-Function]]. Lagrange's theorem says that the order of any element divides the order of the group. The order of $a$ is the smallest positive integer $t$ with $a^{t} \equiv 1 \pmod{n}$, so $t \mid \phi(n)$ and therefore $a^{\phi(n)} \equiv 1 \pmod{n}$.

The elementary proof avoids group theory. List the $\phi(n)$ totatives of $n$ as $r_1, r_2, \ldots, r_{\phi(n)}$. Multiplying each by $a$ modulo $n$ produces another list of $\phi(n)$ residues that are coprime to $n$ and pairwise distinct, because $a$ is invertible; see the analogous argument in [[Fermats-Little-Theorem]]. The two lists contain the same elements in a different order, so their products are congruent:

\[ \prod_{i=1}^{\phi(n)} r_i \equiv \prod_{i=1}^{\phi(n)} (a r_i) \equiv a^{\phi(n)} \prod_{i=1}^{\phi(n)} r_i \pmod{n} \]

where $n$ is the modulus, $a$ is coprime to $n$, $r_i$ are the totatives of $n$, and $\phi(n)$ is their count. Since each $r_i$ is invertible, the product is invertible and may be cancelled, leaving $a^{\phi(n)} \equiv 1 \pmod{n}$.

## 3. Consequences

The first consequence is exponent reduction. If $\gcd(a,n)=1$, then for a non-negative integer $k$:

\[ a^{k} \equiv a^{k \bmod \phi(n)} \pmod{n} \]

where $k$ is the exponent, $\phi(n)$ is the totient, and the reduction is valid because powers repeat with period dividing $\phi(n)$. This is what makes modular exponentiation with large exponents feasible.

The second consequence is inversion:

\[ a^{-1} \equiv a^{\phi(n)-1} \pmod{n} \]

where $a$ is coprime to $n$. This is valid whenever $\phi(n)$ is known, but for RSA key generation the extended Euclidean algorithm is preferred because it does not require knowing the factorisation of $\phi(n)$.

The third consequence is RSA correctness, developed in the next section.

The diagram below connects the theorem to its main uses.

```mermaid
flowchart TD
    E["Euler theorem a to the power phi n is one mod n"] --> F["Fermat theorem as the prime case"]
    E --> R["Exponent reduction modulo phi n"]
    E --> I["Inversion by exponentiation"]
    E --> RSA["RSA correctness for coprime messages"]
    RSA --> CRT["Chinese remainder argument covers all messages"]
```

The diagram shows that Euler's theorem alone proves RSA decryption only when the message is coprime to the modulus. The remaining case needs the Chinese remainder theorem, which is why [[Chinese-Remainder-Theorem]] is a logical prerequisite for a complete RSA proof.

## 4. RSA correctness worked through

Let $p$ and $q$ be distinct primes and set $n = pq$. Let $e$ satisfy $\gcd(e, \phi(n)) = 1$ and choose $d$ with

\[ e d \equiv 1 \pmod{\phi(n)} \]

where $e$ is the public exponent, $d$ is the private exponent, and $\phi(n) = (p-1)(q-1)$. Encryption computes $c \equiv m^{e} \pmod{n}$ and decryption computes $m' \equiv c^{d} \pmod{n}$. We want $m' \equiv m \pmod{n}$.

Substituting gives

\[ c^{d} \equiv (m^{e})^{d} = m^{ed} \pmod{n} \]

where $m$ is the plaintext residue, $e$ and $d$ are the exponents, and $n$ is the modulus. Since $ed \equiv 1 \pmod{\phi(n)}$, there exists an integer $k$ with $ed = 1 + k\phi(n)$. Hence

\[ m^{ed} = m^{1 + k\phi(n)} = m \cdot \left(m^{\phi(n)}\right)^{k} \]

where $k$ is a non-negative integer, $\phi(n)$ is the totient, and $m$ is the message. If $\gcd(m,n)=1$, Euler's theorem gives $m^{\phi(n)} \equiv 1 \pmod{n}$, so $m^{ed} \equiv m \cdot 1^{k} \equiv m \pmod{n}$.

For a message not coprime to $n$, the argument is applied modulo each prime. If $p \mid m$, then $m^{ed} \equiv 0 \equiv m \pmod{p}$ because $ed \ge 1$. If $p \nmid m$, Fermat's little theorem gives $m^{p-1} \equiv 1 \pmod{p}$, and since $p-1$ divides $\phi(n)$ it also divides $ed-1$, so $m^{ed} \equiv m \pmod{p}$. The same reasoning applies modulo $q$. By the Chinese remainder theorem, congruence modulo both $p$ and $q$ implies congruence modulo $n$, so $m^{ed} \equiv m \pmod{n}$ for every residue $m$.

Worked example with educational parameters: let $p = 61$, $q = 53$, $n = 3233$, $\phi(n) = 3120$, $e = 17$, and $d = 2753$. Take $m = 65$, which is not coprime to 3233 because $65 = 5 \cdot 13$ and 3233 is coprime to both 5 and 13, so actually $\gcd(65,3233)=1$ and the simple case applies. Encryption: $65^{17} \bmod 3233 = 2790$. Decryption: $2790^{2753} \bmod 3233 = 65$. Both values are the standard RSA illustration; the modulus is only 12 bits and offers no security.

## 5. Ordinary arithmetic versus modular exponentiation

In ordinary integer arithmetic, $ed = 1 + k\phi(n)$ means the exponents differ by an enormous additive multiple, and $m^{ed}$ is an astronomically large integer with no periodic behaviour. In modular arithmetic, the equality of exponents modulo $\phi(n)$ is enough to guarantee equality of the resulting powers, because the multiplicative group has finite order. That reduction from an additive relation between exponents to equality of powers is the mathematical engine of RSA.

A second contrast is that ordinary exponentiation is injective in the exponent for a base greater than 1, so $m^{e_1} = m^{e_2}$ implies $e_1 = e_2$. Modulo $n$, exponents are only defined up to multiples of the element's order, so many different exponents produce the same result. This is why an attacker who learns $\phi(n)$ can compute a working private exponent that differs from the original $d$, and why any exponent congruent to $d$ modulo $\lambda(n)$ decrypts correctly.

## 6. Cryptographic algorithms that use Euler's theorem

- RSA key generation and correctness, as specified in RFC 8017 and NIST SP 800-56B, rely directly on the theorem and the Carmichael refinement.
- RSA-based blind signatures use exponent relations modulo $\phi(n)$ to let a signer sign a blinded message without learning it.
- Paillier encryption uses the structure of $\mathbb{Z}_{n^{2}}^{*}$ and a related order $\phi(n)$ to achieve additive homomorphisms.
- Diffie-Hellman parameter validation reasons about the order of subgroups whose size divides $\phi(p) = p-1$.
- Primality and order-testing routines check whether $a^{\phi(n)} \equiv 1 \pmod{n}$ as part of stronger compositeness tests.
- Elementary primality tests for special forms use totient-based order arguments before applying probabilistic rounds.

## 7. Python implementation

The script demonstrates the theorem numerically, derives toy RSA parameters, and checks encrypt-decrypt round trips including a message chosen to share a factor with the modulus.

```python
# Educational Euler theorem and toy RSA demonstration

from math import gcd

def totient_prime_product(p: int, q: int) -> int:
    """Return phi of n for n equal to the product of two distinct primes."""
    return (p - 1) * (q - 1)

def mod_inverse(a: int, m: int) -> int:
    """Return the inverse of a modulo m using extended Euclid."""
    old_r, r = a, m
    old_s, s = 1, 0
    while r:
        q = old_r // r
        old_r, r = r, old_r - q * r
        old_s, s = s, old_s - q * s
    if old_r != 1:
        raise ValueError("No inverse exists")
    return old_s % m

p, q = 61, 53
n = p * q
phi = totient_prime_product(p, q)
e = 17
d = mod_inverse(e, phi)

print("phi:", phi, "lambda:", (p - 1) * (q - 1) // gcd(p - 1, q - 1))
print("d:", d, "check:", (e * d) % phi)
for message in [65, 2, 61, 0]:
    ciphertext = pow(message, e, n)
    recovered = pow(ciphertext, d, n)
    print(message, ciphertext, recovered, recovered == message)

print(pow(3, 4, 10))     # 1, Euler theorem for n equals ten
print(pow(5, 4, 12))     # 1, Euler theorem for n equals twelve
```

The loop includes `message = 61`, which is not coprime to $n$ because 61 divides 3233, so it exercises the Chinese remainder case; `message = 0` exercises the trivial case. Dependencies are Python 3.11 standard library only and no installation is required. The expected output is `phi: 3120 lambda: 780`, `d: 2753 check: 1`, four round-trip lines whose final boolean is True, and two lines equal to 1. These follow from the worked example and were checked by direct computation of the printed values. No padding, authentication, or side-channel protection is present; this is a mathematical demonstration, not encryption for any real purpose.

## 8. Common mathematical mistakes

- Applying Euler's theorem when $\gcd(a,n) > 1$. The conclusion can fail, as the example with $a=2$ and $n=12$ shows.
- Using $n-1$ instead of $\phi(n)$ as the exponent for a composite modulus. That is Fermat's theorem incorrectly extended to composites.
- Claiming that Euler's theorem alone proves RSA for every message. It covers the coprime case; the general case needs the Chinese remainder theorem.
- Forgetting that the private exponent is defined modulo $\phi(n)$ or $\lambda(n)$, not modulo $n$. Reducing $d$ modulo $n$ produces an exponent that usually fails.
- Confusing $d = e^{-1} \bmod \phi(n)$ with $d = e^{-1} \bmod n$. The modulus of the inversion is the order of the group, not the RSA modulus.
- Assuming that computing $\phi(n)$ from a public RSA modulus is feasible. It is equivalent in difficulty to factoring $n$.
- Treating the toy RSA parameters as secure. A 12-bit modulus is trivially factored; production sizes and padding are specified in RFC 8017 and current NIST guidance.

## 9. Additional worked examples and the order viewpoint

Example with a composite modulus: let $n = 15$ and $a = 7$. Since $\gcd(7,15)=1$ and $\phi(15) = 8$, the theorem predicts $7^{8} \equiv 1 \pmod{15}$. Compute powers: $7^{2} = 49 \equiv 4$, $7^{4} \equiv 4^{2} = 16 \equiv 1$, and therefore $7^{8} \equiv 1^{2} = 1$. The element actually has order 4, which divides 8, exactly as Lagrange's theorem requires. This shows that $\phi(n)$ is a safe exponent but not necessarily the smallest one.

Example with a product of two primes: let $n = 21 = 3 \cdot 7$ and $a = 5$. Then $\phi(21) = 2 \cdot 6 = 12$, and $5^{12} \bmod 21$ should be 1. By the Chinese remainder theorem it suffices to check modulo 3 and modulo 7. Modulo 3, $5 \equiv 2$ and $2^{12} \equiv 1$ by Fermat's little theorem because 12 is even. Modulo 7, $5^{6} \equiv 1$ by Fermat's theorem and $12 = 2 \cdot 6$, so $5^{12} \equiv 1$. Congruence modulo both factors gives congruence modulo 21. This decomposition is the standard way to reason about large composite moduli without computing huge powers directly.

The order viewpoint. For a unit $a$ modulo $n$, define $\operatorname{ord}_n(a)$ as the smallest positive $t$ with $a^{t} \equiv 1 \pmod{n}$. Euler's theorem says $\operatorname{ord}_n(a) \mid \phi(n)$, and the Carmichael function $\lambda(n)$ is the least common multiple of $\operatorname{ord}_n(a)$ over all units $a$, so every unit satisfies $a^{\lambda(n)} \equiv 1 \pmod{n}$ and $\lambda(n) \mid \phi(n)$. Worked example: for $n=21$, $\lambda(21) = \operatorname{lcm}(2,6) = 6$, and indeed $a^{6} \equiv 1 \pmod{21}$ for every unit $a$, while $\phi(21)=12$ is a larger valid exponent. RFC 8017 uses $\lambda(n)$ because it produces the smallest private exponent consistent with correctness.

Why the theorem fails without coprimality. Let $n = 8$ and $a = 2$. Then $\phi(8) = 4$ but $2^{4} = 16 \equiv 0 \pmod{8}$, not 1. The reason is structural: 2 is not a unit and lies outside the group of order $\phi(n)$, so Lagrange's theorem says nothing about it. This is why the complete RSA correctness proof in Section 4 needs the Chinese remainder argument for messages divisible by $p$ or $q$. A proof that quotes only Euler's theorem is incomplete, and a textbook that states RSA correctness without this case is glossing over a real gap.

Comparison with Fermat's theorem. The two results differ only in the group order used: $p-1$ for a prime field and $\phi(n)$ for the unit group of a composite. When $n$ is prime, $\phi(n) = n-1$ and Euler's theorem collapses to Fermat's. When $n$ is composite, using $n-1$ is simply wrong, as the example $n=8$, $a=3$ shows: $\phi(8)=4$ and $3^{4}=81 \equiv 1$, but $3^{7}=2187 \equiv 3 \pmod{8}$. This numerical check is a quick way to detect a mistaken exponent in an implementation.

RSA key generation in practice. RFC 8017 chooses the public exponent first, commonly 65537, then computes the private exponent as the inverse of $e$ modulo $\lambda(n)$ where $\lambda(n) = \operatorname{lcm}(p-1,q-1)$. Because 65537 is prime and small, checking $\gcd(e,\lambda(n)) = 1$ is cheap, and the extended Euclidean algorithm produces $d$ immediately. The resulting $d$ may differ from the value computed modulo $\phi(n)$, but both decrypt correctly because $\lambda(n)$ divides $\phi(n)$; the lambda-based value is simply smaller. Implementations that compute $d$ modulo $\phi(n)$ are still standards-compliant, since PKCS#1 accepts any positive $d$ less than $\lambda(n)$ satisfying $ed \equiv 1 \pmod{\lambda(n)}$ and also describes the totient-based computation.

A final numerical check: with $p=61$ and $q=53$, $\lambda(n) = 780$ and $17^{-1} \bmod 780 = 413$, since $17 \cdot 413 = 7021 = 9 \cdot 780 + 1$. Decrypting the toy ciphertext 2790 with 413 gives 65, the same plaintext obtained with $d = 2753$. This confirms that the smaller exponent is valid and illustrates why standards prefer it.

## 11. Where to go next

[[Chinese-Remainder-Theorem]] completes the RSA correctness argument and explains the fast decryption technique used in practice. [[Groups]] provides Lagrange's theorem, the structural reason that exponents work modulo the group order.

## References

- [Handbook of Applied Cryptography, Chapter 2 and Chapter 8](https://cacr.uwaterloo.ca/hac/) — Menezes, A. J., van Oorschot, P. C., and Vanstone, S. A., CRC Press, 1996. Accessed 2026-11-24.
- [A Computational Introduction to Number Theory and Algebra, Chapter 2](https://shoup.net/ntb/) — Shoup, V., Cambridge University Press, 2nd edition, 2008. Accessed 2026-11-24.
- [Discrete Mathematics and Its Applications, Section 4.4](https://www.mheducation.com/) — Rosen, K. H., McGraw-Hill, 8th edition, 2019. Accessed 2026-11-24.
- [RFC 8017: PKCS #1, RSA Cryptography Specifications Version 2.2](https://www.rfc-editor.org/rfc/rfc8017) — IETF, 2016. Accessed 2026-11-24.
- [NIST SP 800-56B Revision 2: Recommendation for Pair-Wise Key Establishment Using Integer Factorization Cryptography](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-56Br2.pdf) — NIST, 2019. Accessed 2026-11-24.
- [Python 3 documentation: Built-in Functions, pow](https://docs.python.org/3/library/functions.html) — Python Software Foundation, current. Accessed 2026-11-24.
