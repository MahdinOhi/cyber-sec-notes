---
title: Mathematical Foundations of Public-Key Cryptography
aliases:
  - Public-Key Mathematics
  - Number Theory for Asymmetric Cryptography
tags:
  - cryptography
  - asymmetric
  - mathematics
type: math
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Mathematical Foundations of Public-Key Cryptography

> [!info]+ Key idea
>
> Public-key cryptography is built on modular arithmetic, prime numbers, groups, and a small number of hard problems. The operations are elementary, but reversing them without secret information is believed to be infeasible at proper parameter sizes.

## Why mathematics is unavoidable here

Symmetric ciphers can be explained largely in terms of substitution, permutation, and diffusion. Public-key algorithms are different: their security comes from a mathematical relationship between two keys that is easy to create and use but infeasible to reverse. To understand RSA, Diffie-Hellman, or elliptic-curve cryptography, a reader must be comfortable with a handful of number-theoretic ideas.

This note gathers the required concepts and states them precisely. It is a bridge from the Module 1 mathematics notes to the algorithms of Module 3. The deeper treatment of each individual topic is in [[Modular-Arithmetic]], [[Prime-Numbers]], [[Greatest-Common-Divisor]], [[Eulers-Totient-Function]], [[Fermats-Little-Theorem]], [[Eulers-Theorem]], [[Chinese-Remainder-Theorem]], [[Groups]], and [[Finite-Fields]]. Here the emphasis is on what each idea contributes to public-key constructions.

## Ordinary arithmetic versus modular arithmetic

Ordinary integer arithmetic goes on forever: $7 + 8 = 15$ and $2^{100}$ is a very large number. Modular arithmetic works with remainders. Given a positive integer $n$, called the modulus, we say that two integers $a$ and $b$ are congruent modulo $n$ if they have the same remainder when divided by $n$:

$$
a \equiv b \pmod n \quad \text{means} \quad n \mid (a - b).
$$

The notation $n \mid (a-b)$ means that $n$ divides $a-b$ exactly. For example, $17 \equiv 5 \pmod{12}$ because $17 - 5 = 12$, which is divisible by 12. The expression $a \bmod n$ denotes the remainder itself, a number in the range $0$ to $n-1$.

Modular arithmetic is sometimes called clock arithmetic. On a 12-hour clock, adding nine hours to eight o'clock gives five o'clock: $8 + 9 \equiv 5 \pmod{12}$. The arithmetic wraps around whenever the result reaches the modulus.

The operations of addition, subtraction, and multiplication respect congruence. If $a \equiv b \pmod n$ and $c \equiv d \pmod n$, then:

$$
a + c \equiv b + d \pmod n,
$$
$$
a - c \equiv b - d \pmod n,
$$
$$
a \cdot c \equiv b \cdot d \pmod n.
$$

These rules mean that we can reduce intermediate results modulo $n$ at every step without changing the final answer. That is the key to efficient computation with very large exponents, developed in [[RSA-Modular-Exponentiation]].

The set of possible remainders $\{0, 1, 2, \ldots, n-1\}$ with addition and multiplication modulo $n$ forms a structure called the ring of integers modulo $n$, written $\mathbb{Z}_n$ or $\mathbb{Z}/n\mathbb{Z}$. Rings are introduced in [[Rings]].

> [!important]+ Why the modulus matters
>
> Public-key algorithms deliberately work inside a finite set of size $n$. Exponentiation stays inside that set, so values never grow beyond $n$, but recovering an exponent from the result becomes a hard problem when $n$ is large and chosen correctly.

## Primes and why they are needed

A prime number is an integer greater than 1 whose only positive divisors are 1 and itself. Examples are 2, 3, 5, 7, 11, and so on. An integer greater than 1 that is not prime is composite. Primes are the building blocks of the integers because of the fundamental theorem of arithmetic: every integer greater than 1 can be written as a product of primes, and that factorisation is unique up to the order of the factors.

RSA chooses two large primes $p$ and $q$ and forms the modulus $n = pq$. Multiplication is easy, but factoring $n$ back into $p$ and $q$ is believed to be hard when $p$ and $q$ are large, randomly chosen, and of similar size. This asymmetry is the RSA trapdoor. See [[Prime-Numbers]] and [[Introduction-to-RSA]].

Testing whether a number is prime is much easier than factoring a composite number. Practical systems use probabilistic primality tests such as Miller-Rabin, or deterministic tests for special number ranges, to generate primes efficiently. FIPS 186-5 specifies requirements for generating primes for RSA and for primality testing. A composite accidentally used as a prime breaks the mathematical relationship and therefore the algorithm.

The distribution of primes is described by the prime number theorem: the number of primes less than $x$ is approximately $x / \ln x$. This means that among numbers of a given size, primes are common enough that random search finds one after a modest number of trials. For a 1024-bit prime, roughly one in every $\ln(2^{1024}) \approx 710$ odd numbers is prime, so a few hundred candidates suffice on average.

## Greatest common divisor and coprimality

The greatest common divisor of two integers $a$ and $b$, written $\gcd(a, b)$, is the largest positive integer that divides both. Two numbers are coprime or relatively prime if $\gcd(a,b) = 1$.

The Euclidean algorithm computes $\gcd(a,b)$ efficiently by repeatedly replacing the larger number with the remainder of the division. Its extended version also finds integers $x$ and $y$ such that

$$
a x + b y = \gcd(a, b).
$$

When $\gcd(a, b) = 1$, this gives $a x + b y = 1$. Reducing modulo $b$ yields $a x \equiv 1 \pmod b$, so $x$ is the multiplicative inverse of $a$ modulo $b$. This is how RSA computes the private exponent $d$ from the public exponent $e$. The full algorithm is in [[Extended-Euclidean-Algorithm]] and [[Multiplicative-Inverses]].

Worked example: find the inverse of 17 modulo 3120.

$$
\begin{aligned}
3120 &= 17 \cdot 183 + 9 \\
17 &= 9 \cdot 1 + 8 \\
9 &= 8 \cdot 1 + 1
\end{aligned}
$$

Working backwards:

$$
\begin{aligned}
1 &= 9 - 8 \\
  &= 9 - (17 - 9) = 2 \cdot 9 - 17 \\
  &= 2 \cdot (3120 - 17 \cdot 183) - 17 \\
  &= 2 \cdot 3120 - 367 \cdot 17.
\end{aligned}
$$

Therefore $-367 \cdot 17 \equiv 1 \pmod{3120}$, and the positive representative is $3120 - 367 = 2753$. Indeed $17 \cdot 2753 = 46801 = 15 \cdot 3120 + 1$, so $17 \cdot 2753 \equiv 1 \pmod{3120}$.

## Euler's totient function and Euler's theorem

Euler's totient function $\phi(n)$ counts the positive integers less than or equal to $n$ that are coprime to $n$. For a prime $p$, every positive integer less than $p$ is coprime to $p$, so $\phi(p) = p - 1$. If $p$ and $q$ are distinct primes, then

$$
\phi(pq) = (p-1)(q-1).
$$

This formula is the basis of RSA key generation. For the toy primes $p = 61$ and $q = 53$, $\phi(n) = 60 \cdot 52 = 3120$.

Euler's theorem states that if $\gcd(a, n) = 1$, then

$$
a^{\phi(n)} \equiv 1 \pmod n.
$$

Fermat's little theorem is the special case where $n = p$ is prime:

$$
a^{p-1} \equiv 1 \pmod p \quad \text{for } p \nmid a.
$$

These theorems explain why RSA works. If $e \cdot d \equiv 1 \pmod{\phi(n)}$, then $e d = 1 + k\phi(n)$ for some integer $k$, and for a message $m$ coprime to $n$:

$$
(m^e)^d = m^{ed} = m^{1 + k\phi(n)} = m \cdot (m^{\phi(n)})^k \equiv m \cdot 1^k \equiv m \pmod n.
$$

The full RSA proof actually uses the Carmichael function $\lambda(n) = \operatorname{lcm}(p-1, q-1)$, which divides $\phi(n)$ and gives a slightly stronger statement; it also handles the case where $m$ is not coprime to $n$. RFC 8017 defines validity in terms of $\lambda(n)$. See [[RSA-Mathematical-Foundations]] and [[Eulers-Theorem]].

## Groups and why they matter

A group is a set $G$ together with an operation that combines any two elements to give a third, satisfying four properties: closure, associativity, existence of an identity element, and existence of an inverse for every element. If the operation is also commutative, the group is called abelian.

The set of integers modulo $n$ that are coprime to $n$, written $\mathbb{Z}_n^*$, forms a group under multiplication modulo $n$. Its size is $\phi(n)$. For a prime $p$, the group $\mathbb{Z}_p^*$ has $p-1$ elements and is central to Diffie-Hellman.

Groups matter because they provide the setting for exponentiation. In a group, raising an element to an integer power is repeated application of the group operation. The discrete logarithm problem asks: given a generator $g$ and a value $h = g^x$ in a group, find $x$. In $\mathbb{Z}_p^*$ with a large prime $p$, this is believed to be hard. On elliptic curves, the analogous problem uses point multiplication instead of modular exponentiation and is believed to be harder for the same key size. See [[Groups]], [[Finite-Fields]], [[Discrete-Logarithm-Problem]], and [[ECDLP]].

## The Chinese Remainder Theorem

The Chinese Remainder Theorem (CRT) describes how to reconstruct a number modulo a composite from its residues modulo coprime factors. If $p$ and $q$ are coprime and $n = pq$, then for any pair of residues $(a_p, a_q)$ with $0 \le a_p < p$ and $0 \le a_q < q$, there is exactly one $x$ modulo $n$ such that

$$
x \equiv a_p \pmod p, \qquad x \equiv a_q \pmod q.
$$

An explicit reconstruction uses the inverse of $q$ modulo $p$, written $q_{Inv}$:

$$
h = (a_p - a_q) \cdot q_{Inv} \bmod p, \qquad x = a_q + q \cdot h.
$$

This formula appears almost verbatim in RFC 8017's RSA decryption primitive. Its cryptographic value is speed. Instead of computing one exponentiation modulo a 2048-bit $n$, a private-key holder can compute two exponentiations modulo 1024-bit primes and combine them. Each small exponentiation costs roughly a quarter of the work of the large one, making CRT decryption about four times faster in idealised cost terms. The technique is detailed in [[RSA-Modular-Exponentiation]] and [[Chinese-Remainder-Theorem]].

## The hard problems behind public-key cryptography

Security claims in public-key cryptography are reductions: if an attacker can break the scheme, then they can solve an underlying problem believed to be hard. The main problems are the following.

- Integer factorization: given a composite $n$, find its prime factors. Best known classical algorithm for general large semiprimes is the number field sieve, with sub-exponential running time. This underlies RSA. See [[RSA-Security]].
- Discrete logarithm in a finite field: given $g, g^x \bmod p$, find $x$. Sub-exponential algorithms exist, which is why large prime fields are needed. This underlies Diffie-Hellman and DSA.
- Elliptic-curve discrete logarithm: given points $P$ and $Q = xP$ on a curve, find $x$. No sub-exponential classical algorithm is known for well-chosen curves, which is why elliptic-curve keys are much smaller.
- RSA problem: given $n$, $e$, and $c = m^e \bmod n$, recover $m$. This is at most as hard as factoring, but whether it is equivalent to factoring is an open question.

A quantum computer running Shor's algorithm could solve integer factorization and discrete logarithms in polynomial time, which would break RSA, Diffie-Hellman, and elliptic-curve cryptography. This is the motivation for the post-quantum standards FIPS 203, FIPS 204, and FIPS 205. See [[Quantum-Computing-and-Cryptography]] and [[Shor-Algorithm]].

> [!warning]+ Hard is not impossible
>
> These problems are hard in the sense that no efficient classical algorithm is known, not that they are mathematically proven to be impossible. Parameter sizes are chosen against the best known attacks plus a security margin, and they must be revisited as algorithms improve.

## Computational complexity in one paragraph

An algorithm is efficient if its running time grows polynomially with the size of its input, measured in bits. It is infeasible in the cryptographic sense if the best known algorithm requires time that grows faster than any polynomial, such as exponential or sub-exponential time. A 2048-bit RSA modulus has about 617 decimal digits; brute-force search over its possible factors is astronomically beyond reach, and even the number field sieve is out of reach at that size. Complexity theory, covered in [[Computational-Complexity-in-Cryptography]], gives the language for these statements.

## Worked miniature example combining the ideas

Take $p = 11$, $q = 13$, both prime. Then $n = 143$ and $\phi(n) = 10 \cdot 12 = 120$. Choose $e = 7$; $\gcd(7, 120) = 1$, so an inverse exists. Using the extended Euclidean algorithm, $d = 103$ because $7 \cdot 103 = 721 = 6 \cdot 120 + 1$.

For a message $m = 9$, encryption gives

$$
c = 9^7 \bmod 143.
$$

Compute by repeated squaring: $9^2 = 81$, $9^4 = 81^2 \bmod 143 = 6561 \bmod 143 = 122$, and $9^7 = 9^4 \cdot 9^2 \cdot 9 = 122 \cdot 81 \cdot 9 \bmod 143 = 48$. Decryption computes $48^{103} \bmod 143 = 9$, as Euler's theorem guarantees. These numbers are tiny and insecure, used only to display the machinery.

CRT can be illustrated on the same example. Since $143 = 11 \cdot 13$, the inverse of 13 modulo 11 is 6, because $13 \cdot 6 = 78 \equiv 1 \pmod{11}$. Given residues modulo 11 and 13, the reconstruction formula above recovers the value modulo 143. For a real modulus the same structure saves a large factor in private-key operations.

## Summary

Public-key cryptography rests on modular arithmetic, primes, coprimality, inverses, Euler's theorem, groups, the Chinese Remainder Theorem, and a small set of hard problems. Each concept has a direct algorithmic role: primes and factoring give RSA its trapdoor, Euler's theorem makes encryption and decryption inverse operations, the extended Euclidean algorithm computes the private exponent, and CRT accelerates private-key computation. The next note, [[Trapdoor-One-Way-Functions]], packages these ideas into the abstract primitive that defines public-key security.

## References

- [FIPS 186-5: Digital Signature Standard (DSS)](https://csrc.nist.gov/pubs/fips/186-5/final) — National Institute of Standards and Technology, 2023. Accessed 2026-11-24.
- [RFC 8017: PKCS #1 RSA Cryptography Specifications Version 2.2](https://www.rfc-editor.org/rfc/rfc8017) — K. Moriarty et al., IETF, 2016. Accessed 2026-11-24.
- [NIST SP 800-56B Revision 2: Pair-Wise Key-Establishment Using Integer Factorization Cryptography](https://csrc.nist.gov/pubs/sp/800/56/b/r2/final) — Elaine Barker et al., NIST, 2019. Accessed 2026-11-24.
- [Handbook of Applied Cryptography](https://cacr.uwaterloo.ca/hac/) — Alfred Menezes, Paul van Oorschot, and Scott Vanstone, CRC Press, 1996, Chapter 2. Accessed 2026-11-24.
- [A Computational Introduction to Number Theory and Algebra](https://www.math.harvard.edu/~shnidman/1170/shnidman_number_theory.pdf) — Victor Shoup, Cambridge University Press, 2008. Accessed 2026-11-24.
- [NIST SP 800-57 Part 1 Revision 5: Recommendation for Key Management](https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final) — Elaine Barker, NIST, 2020. Accessed 2026-11-24.
