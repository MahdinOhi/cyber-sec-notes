---
title: RSA Mathematical Foundations
aliases:
  - RSA Mathematics
  - RSA Correctness Proof
tags:
  - cryptography
  - asymmetric
  - rsa
  - mathematics
type: math
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# RSA Mathematical Foundations

> [!info]+ Key idea
>
> RSA works because a public exponent $e$ and a private exponent $d$ can be chosen so that $e d \equiv 1 \pmod{\lambda(n)}$, making $m^{ed} \equiv m \pmod n$ for every message. Factoring $n$ reveals $\lambda(n)$ and therefore $d$, which is the trapdoor.

## Notation used throughout the RSA notes

| Symbol | Meaning |
|---|---|
| $p, q$ | Two distinct large secret primes |
| $n$ | The RSA modulus, $n = pq$ |
| $\phi(n)$ | Euler's totient, the count of integers coprime to $n$ |
| $\lambda(n)$ | Carmichael function, $\operatorname{lcm}(p-1, q-1)$ |
| $e$ | The public exponent |
| $d$ | The private exponent |
| $m$ | Message representative, an integer with $0 \le m < n$ |
| $c$ | Ciphertext representative, an integer with $0 \le c < n$ |
| $k$ | An integer such that $e d = 1 + k\lambda(n)$ |
| $d_P, d_Q$ | CRT exponents modulo $p-1$ and $q-1$ |
| $q_{Inv}$ | CRT coefficient with $q \cdot q_{Inv} \equiv 1 \pmod p$ |
| $a \equiv b \pmod n$ | $n$ divides $a - b$ |
| $a \bmod n$ | The remainder of $a$ on division by $n$ |

Every equation in the RSA notes uses this notation. The modular congruence and the remainder operation are related but not identical: $17 \equiv 5 \pmod{12}$ is a statement about divisibility, while $17 \bmod 12 = 5$ names the specific remainder in the range $0$ to $11$.

## Step 1: generating primes and forming the modulus

Key generation begins by choosing two distinct random primes $p$ and $q$. For a modulus of $L$ bits, each prime is roughly $L/2$ bits long. For a 2048-bit modulus this means two approximately 1024-bit primes; for 3072 bits, two approximately 1536-bit primes.

Primes are found by generating random odd candidates of the required size and testing them for primality. Practical implementations use probabilistic tests such as Miller-Rabin, often combined with trial division by small primes. FIPS 186-5 specifies acceptable generation and testing methods for RSA primes. See [[Prime-Numbers]] and [[RSA-Key-Generation]].

The primes must be:

- Distinct. If $p = q$, then $n = p^2$ and $\phi(n) = p(p-1)$, and the structure is weaker.
- Large enough that factoring $n$ is infeasible.
- Chosen independently with a cryptographically secure random source. If two users share a prime, computing $\gcd(n_1, n_2)$ factors both moduli immediately.
- Not too close together, because Fermat's factorisation method works well when $p$ and $q$ are near $\sqrt n$.

The modulus is

$$
n = p \cdot q.
$$

If $p$ and $q$ are each about $L/2$ bits, then $n$ is about $L$ bits. The public key contains $n$; the factors are secret. Multiplying is cheap even for thousand-bit numbers, while factoring the result is believed to be hard. This is the elementary asymmetry at the heart of RSA.

## Step 2: computing Euler's totient

Euler's totient function $\phi(n)$ counts the positive integers up to $n$ that are coprime to $n$. For a prime $p$, every integer from 1 to $p-1$ is coprime to $p$, so $\phi(p) = p - 1$. Because $\phi$ is multiplicative on coprime arguments,

$$
\phi(n) = \phi(pq) = \phi(p)\,\phi(q) = (p-1)(q-1).
$$

This quantity counts the size of the multiplicative group $\mathbb{Z}_n^*$, whose elements are the invertible residues modulo $n$. Euler's theorem states that for any $a$ coprime to $n$,

$$
a^{\phi(n)} \equiv 1 \pmod n.
$$

This is the first step toward the RSA correctness proof. See [[Eulers-Totient-Function]] and [[Eulers-Theorem]].

## Step 3: the Carmichael function and the exponent condition

RFC 8017 defines RSA validity in terms of the Carmichael function rather than Euler's totient. For $n = pq$,

$$
\lambda(n) = \operatorname{lcm}(p-1, q-1).
$$

Because the least common multiple divides the product, $\lambda(n)$ divides $\phi(n)$. For any $a$ coprime to $n$, the stronger statement

$$
a^{\lambda(n)} \equiv 1 \pmod n
$$

also holds. This follows from the Chinese Remainder Theorem: modulo $p$ the exponent $p-1$ divides $\lambda(n)$, and modulo $q$ the exponent $q-1$ divides $\lambda(n)$, so $a^{\lambda(n)} \equiv 1$ modulo both primes and therefore modulo $n$.

The public exponent $e$ must satisfy

$$
3 \le e \le n - 1, \qquad \gcd(e, \lambda(n)) = 1.
$$

The coprimality condition is essential: it guarantees that $e$ has a multiplicative inverse modulo $\lambda(n)$. If $e$ shared a factor with $\lambda(n)$, no private exponent with the required property would exist.

In practice $e = 65537 = 2^{16} + 1$ is used almost universally. It is prime, large enough to avoid the small-exponent attacks described in [[RSA-Attacks]], and its binary representation has only two set bits, which makes $m^e \bmod n$ fast by the square-and-multiply method. See [[RSA-Modular-Exponentiation]].

The value $e = 3$ was used historically but is now avoided because of small-exponent and related-message attacks unless padding and strict validation prevent the underlying weaknesses.

## Step 4: computing the private exponent

The private exponent $d$ is the multiplicative inverse of $e$ modulo $\lambda(n)$:

$$
d = e^{-1} \bmod \lambda(n),
$$

which means

$$
e \cdot d \equiv 1 \pmod{\lambda(n)}.
$$

Equivalently, there exists an integer $k$ such that

$$
e d = 1 + k\lambda(n).
$$

The inverse is computed with the extended Euclidean algorithm, which finds integers $x$ and $y$ with $e x + \lambda(n) y = \gcd(e, \lambda(n)) = 1$; reducing modulo $\lambda(n)$ gives $e x \equiv 1 \pmod{\lambda(n)}$, so $d = x \bmod \lambda(n)$. See [[Extended-Euclidean-Algorithm]] and [[Multiplicative-Inverses]].

RFC 8017 also permits computing $d$ modulo $\phi(n)$; using $\lambda(n)$ yields the smallest valid exponent and is the modern reference. Implementations must keep $d$ secret, because knowledge of $d$ together with $e$ and $n$ can lead to the factorisation of $n$ with high probability. See [[RSA-Security]].

## Step 5: encryption and decryption

For a message representative $m$ with $0 \le m < n$, encryption is

$$
c = m^e \bmod n.
$$

For a received ciphertext representative $c$ with $0 \le c < n$, decryption is

$$
m = c^d \bmod n.
$$

Both operations are modular exponentiations, and both are performed efficiently by repeated squaring rather than by multiplying $m$ by itself $e$ times. For realistic exponents the private operation uses the CRT representation described below.

A critical practical point is that these equations operate on integers derived from encoded message bytes. RFC 8017's OS2IP primitive converts an octet string to an integer, and I2OSP converts back. Real RSA encryption does not apply the exponentiation directly to arbitrary user text; it applies it to a padded encoded block. See [[RSA-Padding]] and [[RSA-OAEP]].

## Step 6: proof of correctness

We must show that $(m^e)^d \equiv m \pmod n$ for every $m$ in the permitted range.

Using $e d = 1 + k\lambda(n)$,

$$
(m^e)^d = m^{ed} = m^{1 + k\lambda(n)} = m \cdot \left(m^{\lambda(n)}\right)^k.
$$

Case one, $\gcd(m, n) = 1$: Euler's theorem in its Carmichael form gives $m^{\lambda(n)} \equiv 1 \pmod n$, so

$$
m \cdot \left(m^{\lambda(n)}\right)^k \equiv m \cdot 1^k \equiv m \pmod n.
$$

Case two, $\gcd(m, n) \neq 1$: since $n = pq$ and $m < n$, the only possibilities are that $p$ divides $m$ or $q$ divides $m$, but not both unless $m = 0$. Suppose $p \mid m$. Then $m \equiv 0 \pmod p$, so

$$
m^{ed} \equiv 0 \equiv m \pmod p.
$$

Modulo $q$, we have $\gcd(m, q) = 1$, so Fermat's little theorem gives $m^{q-1} \equiv 1 \pmod q$. Since $q-1$ divides $\lambda(n)$, we get $m^{\lambda(n)} \equiv 1 \pmod q$, and therefore

$$
m^{ed} = m \cdot \left(m^{\lambda(n)}\right)^k \equiv m \pmod q.
$$

Thus $m^{ed} \equiv m$ modulo both $p$ and $q$. Because $p$ and $q$ are coprime, the Chinese Remainder Theorem implies

$$
m^{ed} \equiv m \pmod{n}.
$$

The same argument with the roles of $p$ and $q$ exchanged handles the case $q \mid m$. The case $m = 0$ is immediate. Hence decryption always recovers the message representative, not only when the message is coprime to the modulus. This complete proof uses the CRT, which is why the Chinese Remainder Theorem is a prerequisite for RSA rather than merely a speed optimisation. See [[Chinese-Remainder-Theorem]] and [[Fermats-Little-Theorem]].

## Step 7: CRT parameters and acceleration

The private key is usually stored not just as $(n, d)$ but with extra values that make decryption about four times faster.

$$
d_P = d \bmod (p-1), \qquad d_Q = d \bmod (q-1), \qquad q_{Inv} = q^{-1} \bmod p.
$$

These satisfy $e d_P \equiv 1 \pmod{p-1}$ and $e d_Q \equiv 1 \pmod{q-1}$. Decryption then proceeds as:

$$
m_1 = c^{d_P} \bmod p, \qquad m_2 = c^{d_Q} \bmod q,
$$
$$
h = (m_1 - m_2)\, q_{Inv} \bmod p,
$$
$$
m = m_2 + q\, h.
$$

These are exactly the steps in RFC 8017's RSADP primitive. Each exponentiation is modulo a prime of half the modulus length, so the work is much smaller than a single exponentiation modulo $n$. A rough cost model says multiplication cost grows with the square of operand length, so two half-size exponentiations cost about half the total of one full-size one, and the shorter exponents give a further factor approaching two. The combined speedup is typically around three to four times. See [[RSA-Modular-Exponentiation]].

## Step 8: the algebraic structure and why padding is required

RSA exponentiation is a group automorphism of $\mathbb{Z}_n^*$ and a permutation of the full set $\{0, \ldots, n-1\}$ when $e$ is valid. It also preserves multiplication:

$$
(m_1 m_2)^e \equiv m_1^e m_2^e \pmod n.
$$

This multiplicative homomorphism is mathematically elegant and cryptographically dangerous. An attacker who observes $c_1 = m_1^e \bmod n$ and $c_2 = m_2^e \bmod n$ can compute

$$
c_1 c_2 \bmod n = (m_1 m_2)^e \bmod n,
$$

a valid ciphertext of the product of the messages, without knowing either message. In addition, textbook RSA is deterministic, so equal messages yield equal ciphertexts, and small messages with $m^e < n$ are recovered by ordinary root extraction.

Padding schemes break these properties. OAEP introduces a random seed so the encoded block is different every time, and it adds structural checks that make manipulated ciphertexts fail. PSS does the analogous job for signatures. See [[RSA-OAEP]], [[RSA-PSS]], and [[RSA-Padding]].

## Step 9: the relationship to factoring

If an attacker can factor $n$, they compute $\lambda(n) = \operatorname{lcm}(p-1, q-1)$ and then $d = e^{-1} \bmod \lambda(n)$, which breaks the system. Conversely, if an attacker knows $d$ and $e$ with $e d \equiv 1 \pmod{\lambda(n)}$, then $e d - 1$ is a multiple of $\lambda(n)$, which is divisible by $p-1$ and $q-1$. There are randomised algorithms that use this information to split $n$, so exposing $d$ is effectively as bad as exposing the factors.

Whether breaking the RSA problem without factoring is possible remains open. The security reduction for RSA-OAEP relates breaking the scheme to inverting the RSA function in the random oracle model; RFC 8017 discusses the limits of that reduction, noting that it is not tight for concrete parameters. The practical conclusion is that RSA's security is well studied but conditional, and that implementation errors are a more likely source of failure than a mathematical break.

## Full worked example with small primes (INSECURE)

The following example is educational only. The primes are far too small and the modulus can be factored instantly. Never use these values for real security.

Let $p = 61$ and $q = 53$.

$$
n = p q = 61 \cdot 53 = 3233.
$$

$$
\phi(n) = (61-1)(53-1) = 60 \cdot 52 = 3120.
$$

$$
\lambda(n) = \operatorname{lcm}(60, 52) = 780.
$$

Choose $e = 17$. Check $\gcd(17, 780) = 1$, so the inverse exists. Using the extended Euclidean algorithm, $d = 2753$. Verification:

$$
17 \cdot 2753 = 46801 = 60 \cdot 780 + 1 \equiv 1 \pmod{780}.
$$

The public key is $(n, e) = (3233, 17)$; the private key is $(3233, 2753)$.

Take the message representative $m = 65$. Encryption:

$$
c = 65^{17} \bmod 3233 = 2790.
$$

Decryption:

$$
m = 2790^{2753} \bmod 3233 = 65.
$$

The CRT values are:

$$
d_P = 2753 \bmod 60 = 53, \qquad d_Q = 2753 \bmod 52 = 49, \qquad q_{Inv} = 53^{-1} \bmod 61 = 38.
$$

Check $q_{Inv}$: $53 \cdot 38 = 2014 = 33 \cdot 61 + 1$, so the congruence holds. CRT decryption gives

$$
m_1 = 2790^{53} \bmod 61 = 4, \qquad m_2 = 2790^{49} \bmod 53 = 12,
$$
$$
h = (4 - 12) \cdot 38 \bmod 61 = 1,
$$
$$
m = 12 + 53 \cdot 1 = 65.
$$

All arithmetic in this example was verified computationally. The point of displaying it is that every equation in RSA is simple arithmetic; the security comes entirely from the size of the numbers and the difficulty of factoring $n$.

## A second miniature example

Let $p = 11$, $q = 13$. Then $n = 143$, $\phi(n) = 120$, and $\lambda(n) = 60$. With $e = 7$, the extended Euclidean algorithm gives $d = 103$, since $7 \cdot 103 = 721 = 12 \cdot 60 + 1$. For $m = 9$, $c = 9^7 \bmod 143 = 48$ and $48^{103} \bmod 143 = 9$. Again, this is far too small for any security purpose.

## Summary

RSA key generation chooses $n = pq$, an exponent $e$ coprime to $\lambda(n) = \operatorname{lcm}(p-1,q-1)$, and $d = e^{-1} \bmod \lambda(n)$. Encryption and decryption are $c = m^e \bmod n$ and $m = c^d \bmod n$. Correctness follows from Euler's theorem in the coprime case and from the CRT in the general case. CRT parameters $d_P$, $d_Q$, and $q_{Inv}$ accelerate private-key operations. The multiplicative structure of raw RSA makes padding mandatory. The next note walks through key generation procedures and standards requirements in detail.

## References

- [A Method for Obtaining Digital Signatures and Public-Key Cryptosystems](https://dl.acm.org/doi/10.1145/359340.359342) — Ron Rivest, Adi Shamir, and Leonard Adleman, Communications of the ACM, 21(2), 1978. Accessed 2026-11-24.
- [RFC 8017: PKCS #1 RSA Cryptography Specifications Version 2.2](https://www.rfc-editor.org/rfc/rfc8017) — K. Moriarty et al., IETF, 2016. Accessed 2026-11-24.
- [FIPS 186-5: Digital Signature Standard (DSS)](https://csrc.nist.gov/pubs/fips/186-5/final) — National Institute of Standards and Technology, 2023. Accessed 2026-11-24.
- [Handbook of Applied Cryptography, Chapter 8](https://cacr.uwaterloo.ca/hac/) — Alfred Menezes, Paul van Oorschot, and Scott Vanstone, CRC Press, 1996. Accessed 2026-11-24.
- [NIST SP 800-56B Revision 2: Pair-Wise Key-Establishment Using Integer Factorization Cryptography](https://csrc.nist.gov/pubs/sp/800/56/b/r2/final) — Elaine Barker et al., NIST, 2019, reaffirmed 2026. Accessed 2026-11-24.
- [NIST SP 800-57 Part 1 Revision 5: Recommendation for Key Management](https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final) — Elaine Barker, NIST, 2020. Accessed 2026-11-24.
