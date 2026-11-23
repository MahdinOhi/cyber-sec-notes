---
title: Chinese Remainder Theorem
aliases:
  - CRT
  - Remainder Theorem
tags:
  - cryptography
  - mathematics
  - number-theory
type: math
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Chinese Remainder Theorem

> [!info]+ Key idea
>
> The Chinese remainder theorem reconstructs a unique residue modulo a product of pairwise coprime moduli from its residues modulo each factor. RSA uses it to decrypt roughly four times faster by working separately modulo the secret primes $p$ and $q$ and combining the results.

## 1. Historical background and statement

The theorem appears in the Chinese mathematical text *Sunzi Suanjing*, written roughly between the third and fifth centuries CE, in a puzzle about counting objects by remainders. It was formalised in modern number theory in the nineteenth century and now underlies efficient implementations of RSA and many signal-processing algorithms.

Let $m_1, m_2, \ldots, m_k$ be pairwise coprime positive integers, meaning $\gcd(m_i, m_j) = 1$ whenever $i \ne j$. Let $a_1, a_2, \ldots, a_k$ be any integers. Then the system of congruences

\[ x \equiv a_1 \pmod{m_1}, \quad x \equiv a_2 \pmod{m_2}, \quad \ldots, \quad x \equiv a_k \pmod{m_k} \]

where $x$ is the unknown integer, each $a_i$ is a prescribed residue, and each $m_i$ is a modulus, has a solution, and that solution is unique modulo

\[ M = m_1 m_2 \cdots m_k \]

where $M$ is the product of all moduli. Pairwise coprimality is essential: without it a solution may not exist, or may not be unique modulo the product.

## 2. Constructive solution

Define

\[ M_i = \frac{M}{m_i} \quad \text{and} \quad y_i = M_i^{-1} \pmod{m_i} \]

where $M$ is the product of all moduli, $M_i$ is the product of all moduli except $m_i$, and $y_i$ is the multiplicative inverse of $M_i$ modulo $m_i$, which exists because the moduli are pairwise coprime and therefore $\gcd(M_i, m_i) = 1$. A solution is given by

\[ x = \sum_{i=1}^{k} a_i \, M_i \, y_i \pmod{M} \]

where $a_i$ is the prescribed residue for modulus $m_i$, $M_i$ and $y_i$ are defined above, and the final reduction modulo $M$ gives the unique representative in the range 0 through $M-1$.

To verify the formula modulo a particular $m_j$, observe that every term with $i \ne j$ contains the factor $m_j$ inside $M_i$ and therefore vanishes modulo $m_j$. The $j$-th term becomes $a_j M_j y_j \equiv a_j \cdot 1 = a_j \pmod{m_j}$, because $M_j y_j \equiv 1 \pmod{m_j}$ by the definition of $y_j$.

The following diagram shows the flow of information in a two-modulus CRT computation, which is the case RSA uses.

```mermaid
flowchart TD
    A["Residue a1 modulo m1"] --> J["Combine with weights M1 and y1"]
    B["Residue a2 modulo m2"] --> K["Combine with weights M2 and y2"]
    J --> C["Sum the weighted terms"]
    K --> C
    C --> D["Reduce modulo M"]
    D --> E["Unique residue modulo m1 times m2"]
```

The diagram explains why the method is fast: the weighted terms involve only small inverses and one final reduction modulo the large product.

## 3. Worked example one: the classical puzzle

Solve the system $x \equiv 2 \pmod{3}$, $x \equiv 3 \pmod{5}$, and $x \equiv 2 \pmod{7}$.

Step one: compute $M = 3 \cdot 5 \cdot 7 = 105$. Step two: compute $M_1 = 105/3 = 35$, $M_2 = 105/5 = 21$, and $M_3 = 105/7 = 15$. Step three: find inverses. For $M_1$, reduce $35 \bmod 3 = 2$, and $2 \cdot 2 = 4 \equiv 1 \pmod{3}$, so $y_1 = 2$. For $M_2$, reduce $21 \bmod 5 = 1$, so $y_2 = 1$. For $M_3$, reduce $15 \bmod 7 = 1$, so $y_3 = 1$.

Step four: form the sum

\[ x = 2 \cdot 35 \cdot 2 + 3 \cdot 21 \cdot 1 + 2 \cdot 15 \cdot 1 = 140 + 63 + 30 = 233 \]

where the terms correspond to the three congruences in order. Reducing gives $233 \bmod 105 = 23$. Verification: $23 \bmod 3 = 2$, $23 \bmod 5 = 3$, and $23 \bmod 7 = 2$, so the answer is correct. Uniqueness means every other solution differs from 23 by a multiple of 105.

## 4. Worked example two: RSA decryption with CRT

Use the educational RSA parameters $p = 61$, $q = 53$, $n = 3233$, $e = 17$, $d = 2753$, and ciphertext $c = 2790$. These values form a 12-bit toy system and are not secure.

Instead of computing $m = c^{d} \bmod n$ directly, compute two smaller exponentiations.

Step one: reduce the exponent modulo each prime minus one:

\[ d_P = d \bmod (p-1) = 2753 \bmod 60 = 53 \]
\[ d_Q = d \bmod (q-1) = 2753 \bmod 52 = 49 \]

where $d_P$ and $d_Q$ are the reduced private exponents used with primes $p$ and $q$.

Step two: compute the residues:

\[ m_1 = c^{d_P} \bmod p = 2790^{53} \bmod 61 = 4 \]
\[ m_2 = c^{d_Q} \bmod q = 2790^{49} \bmod 53 = 12 \]

where $m_1$ is the plaintext residue modulo $p$ and $m_2$ is the plaintext residue modulo $q$. Both equal the plaintext 65 reduced modulo their respective primes, because $65 \bmod 61 = 4$ and $65 \bmod 53 = 12$.

Step three: precompute $q_{\text{inv}} = q^{-1} \bmod p = 53^{-1} \bmod 61 = 38$, since $53 \cdot 38 = 2014 = 33 \cdot 61 + 1$.

Step four: compute the recombination factor

\[ h = q_{\text{inv}} \, (m_1 - m_2) \bmod p = 38 \cdot (4 - 12) \bmod 61 = 38 \cdot (-8) \bmod 61 = 1 \]

where $h$ is an integer in the range 0 through $p-1$ that determines how many copies of $q$ must be added to $m_2$.

Step five: reconstruct the plaintext

\[ m = m_2 + q \, h = 12 + 53 \cdot 1 = 65 \]

where $m$ is the recovered plaintext residue modulo $n$. This matches the direct computation $2790^{2753} \bmod 3233 = 65$.

Why this is faster: direct exponentiation with a 2048-bit $d$ uses a 2048-bit modulus. The CRT version uses two exponents roughly half that size and two moduli roughly half that size. Since multiplication cost grows quadratically with operand size, two half-size exponentiations cost about one quarter as much as one full-size one, giving the commonly cited fourfold speedup, ignoring the cheap recombination step.

## 5. Non-coprime moduli

If the moduli are not pairwise coprime, the theorem must be modified. The system $x \equiv a_i \pmod{m_i}$ has a solution if and only if

\[ a_i \equiv a_j \pmod{\gcd(m_i, m_j)} \]

for every pair of indices $i$ and $j$. When this holds, the solution is unique modulo $\operatorname{lcm}(m_1, \ldots, m_k)$, the least common multiple of the moduli, rather than modulo their product.

Worked example: $x \equiv 3 \pmod{4}$ and $x \equiv 5 \pmod{6}$. Here $\gcd(4,6) = 2$ and $3 \bmod 2 = 1$ while $5 \bmod 2 = 1$, so the condition holds. The least common multiple is 12, and checking residues shows $x = 11$ works: $11 \bmod 4 = 3$ and $11 \bmod 6 = 5$. By contrast, $x \equiv 2 \pmod{4}$ and $x \equiv 5 \pmod{6}$ has no solution because the residues disagree modulo 2.

In RSA the moduli $p$ and $q$ are distinct primes, so they are automatically coprime and the simple form applies.

## 6. Ordinary arithmetic versus CRT arithmetic

In ordinary integer arithmetic, knowing that a number leaves remainder 4 on division by 61 and 12 on division by 53 gives two weak facts that do not by themselves identify the number; infinitely many integers share each remainder. In modular arithmetic with the product modulus 3233, the same two facts identify exactly one residue class, namely 65. The finiteness of the modular world is what turns partial information into complete information.

The theorem also illustrates a difference in computational strategy. Ordinary arithmetic would reconstruct the full integer first and then test properties. CRT keeps computation in small, independent components and combines only at the end, which is both faster and naturally parallel. The same principle appears in (the now deprecated) RSA export specifications and in lattice schemes that work componentwise modulo several small primes before lifting.

## 7. Python implementation

The script implements generic CRT for pairwise coprime moduli and the RSA-specific two-prime recombination, including a consistency check against direct exponentiation.

```python
# Educational Chinese remainder theorem helpers

from math import gcd
from functools import reduce

def crt(residues: list[int], moduli: list[int]) -> int:
    """Combine residues modulo pairwise coprime moduli into one residue."""
    if len(residues) != len(moduli) or not residues:
        raise ValueError("Need matching nonempty lists")
    for i in range(len(moduli)):
        if moduli[i] <= 0:
            raise ValueError("Moduli must be positive")
        for j in range(i + 1, len(moduli)):
            if gcd(moduli[i], moduli[j]) != 1:
                raise ValueError("Moduli must be pairwise coprime")
    product = reduce(lambda a, b: a * b, moduli)
    total = 0
    for residue, modulus in zip(residues, moduli):
        other = product // modulus
        inverse = pow(other, -1, modulus)
        total += residue * other * inverse
    return total % product

def rsa_crt_decrypt(c: int, d: int, p: int, q: int) -> int:
    """Decrypt using the two-prime CRT form of RSA."""
    d_p = d % (p - 1)
    d_q = d % (q - 1)
    q_inv = pow(q, -1, p)
    m_1 = pow(c, d_p, p)
    m_2 = pow(c, d_q, q)
    h = (q_inv * (m_1 - m_2)) % p
    return m_2 + q * h

print(crt([2, 3, 2], [3, 5, 7]))                    # 23
print(rsa_crt_decrypt(2790, 2753, 61, 53))         # 65
print(pow(2790, 2753, 3233))                        # 65, direct cross-check
```

The generic `crt` function validates pairwise coprimality before using `pow(other, -1, modulus)` to find each $y_i$, which relies on Python 3.8 or newer. The RSA helper follows the five steps in the worked example exactly. Dependencies are Python 3.11 standard library only and no installation is required. All three outputs match the worked examples and the direct cross-check. These functions are educational and have no constant-time behaviour, so production RSA must use a vetted constant-time implementation such as OpenSSL. No timing or fault-injection testing was performed; note that CRT implementations require blinding or checks because a fault in one branch can reveal the private factor.

## 8. Cryptographic algorithms that use the Chinese remainder theorem

- RSA decryption and signing use the two-prime CRT form with $d_P$, $d_Q$, and $q_{\text{inv}}$ as defined in RFC 8017; this is the dominant performance optimisation in practice.
- RSA key generation stores CRT parameters in private key structures so that later operations avoid recomputing them.
- Multi-prime RSA extends the same idea to more than two factors for additional parallelism.
- Pairing-based cryptography uses CRT-style recombination when mapping between product groups and extension fields.
- Fully homomorphic encryption schemes use RNS decomposition, a CRT variant over many small moduli, to make large-integer arithmetic efficient.
- Secret sharing and threshold cryptography reconstruct a secret from shares by polynomial interpolation, a generalisation of the same uniqueness idea.
- Side-channel resistant implementations use CRT together with blinding, and must verify results because a single faulty branch can leak a factor; see [[Prime-Numbers]] and the attack modules.

## 9. Common mathematical mistakes

- Applying the product form when moduli are not pairwise coprime. Use the gcd consistency condition and the least common multiple instead.
- Computing $y_i$ as the inverse of $m_i$ modulo $M_i$ rather than the inverse of $M_i$ modulo $m_i$. Reversing the roles produces a different and wrong weight.
- Forgetting the final reduction modulo $M$. The raw sum is a correct representative but may be much larger than needed.
- Reducing the RSA private exponent modulo $p$ rather than modulo $p-1$. The exponent belongs to the multiplicative group, whose order is $p-1$.
- Dropping the $q_{\text{inv}}$ factor in RSA recombination. Without it the result is not the correct residue modulo $p$.
- Assuming CRT speeds up every operation. Key generation and verification with small public exponents gain little; decryption and signing benefit most.
- Ignoring fault attacks. An implementation that computes one CRT branch incorrectly and leaks the result can expose $p$ through a gcd with the faulty signature.

## 10. The ring isomorphism viewpoint

The Chinese remainder theorem is more than a method for solving congruences; it is a structural statement about rings. For coprime positive integers $m_1$ and $m_2$, the map

\[ \phi : \mathbb{Z}_{m_1 m_2} \to \mathbb{Z}_{m_1} \times \mathbb{Z}_{m_2} \]

defined by $\phi(x) = (x \bmod m_1,\; x \bmod m_2)$ is a ring isomorphism, where $\mathbb{Z}_{m_1 m_2}$ is the ring of residues modulo the product, $\mathbb{Z}_{m_1} \times \mathbb{Z}_{m_2}$ is the product ring with componentwise operations, and $\phi$ preserves both addition and multiplication. Bijectivity is exactly the uniqueness part of the theorem, and preservation of operations follows because reduction modulo a factor is a ring homomorphism; see [[Rings]].

Worked example with $m_1 = 3$ and $m_2 = 5$: the residue 17 in $\mathbb{Z}_{15}$ maps to $(2, 2)$ because $17 \bmod 3 = 2$ and $17 \bmod 5 = 2$. Adding 8, which maps to $(2,3)$, gives 25 in $\mathbb{Z}_{15}$, congruent to 10, and the pair sum is $(2+2 \bmod 3,\; 2+3 \bmod 5) = (1,0)$, which is exactly the image of 10. Multiplying 17 and 8 gives $136 \bmod 15 = 1$, and the componentwise product is $(2 \cdot 2 \bmod 3,\; 2 \cdot 3 \bmod 5) = (1,1)$, again matching. The isomorphism explains why CRT computations can be done in parallel and why a mistake in one component is detectable by recombining and comparing.

Multi-prime RSA and parallelism. If $n = pqr$ with three distinct primes, the general CRT reconstructs a residue from components modulo $p$, $q$, and $r$. The reconstruction weights are again of the form $M_i y_i$ with $M_i = n/m_i$ and $y_i = M_i^{-1} \bmod m_i$. Each component exponentiation uses a modulus about one third the size, giving roughly a ninefold speedup over a single exponentiation, at the cost of a larger private key structure. Implementations must weigh this against the increased attack surface: more primes mean more opportunities for a fault or a side-channel leak to reveal one factor.

Padding and authentication interaction. Raw RSA with CRT is a mathematical operation and is not a secure encryption scheme by itself. RFC 8017 specifies OAEP for encryption and PSS for signatures, and these paddings are applied before the modular exponentiation. A CRT implementation must recombine and then produce the same padded result as the direct exponentiation, including error behaviour; distinguishable error messages between the CRT branches have historically enabled Bleichenbacher-style attacks. This is a reminder that an algebraic optimisation can introduce protocol-level vulnerabilities.

## 11. Where to go next

[[Rings]] places the product structure $\mathbb{Z}_{pq} \cong \mathbb{Z}_{p} \times \mathbb{Z}_{q}$ in its abstract setting, and [[Groups]] explains the group orders behind the reduced exponents. [[Finite-Fields]] develops the analogous decomposition ideas used in AES and coding theory.

## References

- [Handbook of Applied Cryptography, Chapter 2 and Chapter 8](https://cacr.uwaterloo.ca/hac/) — Menezes, A. J., van Oorschot, P. C., and Vanstone, S. A., CRC Press, 1996. Accessed 2026-11-24.
- [A Computational Introduction to Number Theory and Algebra, Chapter 2](https://shoup.net/ntb/) — Shoup, V., Cambridge University Press, 2nd edition, 2008. Accessed 2026-11-24.
- [Discrete Mathematics and Its Applications, Section 4.5](https://www.mheducation.com/) — Rosen, K. H., McGraw-Hill, 8th edition, 2019. Accessed 2026-11-24.
- [RFC 8017: PKCS #1, RSA Cryptography Specifications Version 2.2](https://www.rfc-editor.org/rfc/rfc8017) — IETF, 2016. Accessed 2026-11-24.
- [NIST SP 800-56B Revision 2: Recommendation for Pair-Wise Key Establishment Using Integer Factorization Cryptography](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-56Br2.pdf) — NIST, 2019. Accessed 2026-11-24.
- [Python 3 documentation: Built-in Functions, pow](https://docs.python.org/3/library/functions.html) — Python Software Foundation, current. Accessed 2026-11-24.
