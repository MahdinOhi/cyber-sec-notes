---
title: Congruences
aliases:
  - Modular Congruence
  - Congruence Relations
tags:
  - cryptography
  - mathematics
  - number-theory
type: math
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Congruences

> [!info]+ Key idea
>
> Congruence is the statement that two integers leave the same remainder when divided by a modulus. It is an equivalence relation that is compatible with addition, subtraction, and multiplication, which is why modular computations on representatives give the same answer as computations on whole residue classes.

## 1. Definition and notation

For integers $a$ and $b$ and a positive integer $n$, we say that $a$ is congruent to $b$ modulo $n$, written

\[ a \equiv b \pmod{n} \quad \text{if and only if} \quad n \mid (a - b) \]

where $a$ and $b$ are the integers being compared, $n$ is the positive modulus, and the notation $n \mid (a-b)$ means that $a-b$ is an integer multiple of $n$. Equivalently, $a \bmod n = b \bmod n$, where `mod` is the remainder operation from [[Modular-Arithmetic]].

Worked example: $38 \equiv 14 \pmod{12}$ because $38 - 14 = 24$ and $12 \mid 24$. Also $38 \bmod 12 = 2$ and $14 \bmod 12 = 2$, so the remainders agree. Conversely, $38 \not\equiv 15 \pmod{12}$ because $38 - 15 = 23$ is not a multiple of 12.

The phrase "modulo $n$" after a congruence states the modulus for the whole relation, whereas the expression $a \bmod n$ is an operation that returns a single number. Confusing these two uses of the word mod is a common notation error.

## 2. Congruence as an equivalence relation

Congruence modulo $n$ satisfies three properties that make it an equivalence relation, meaning it partitions the integers into disjoint classes.

- Reflexivity: $a \equiv a \pmod{n}$ for every integer $a$, because $a - a = 0$ and $n \mid 0$.
- Symmetry: if $a \equiv b \pmod{n}$, then $b \equiv a \pmod{n}$, because $n \mid (a-b)$ implies $n \mid (b-a)$.
- Transitivity: if $a \equiv b \pmod{n}$ and $b \equiv c \pmod{n}$, then $a \equiv c \pmod{n}$, because $n \mid (a-b)$ and $n \mid (b-c)$ imply $n \mid (a-c)$.

These properties justify speaking of a residue class $[a]_{n}$, introduced in [[Modular-Arithmetic]], as a single mathematical object. All members of a class are congruent to one another, and members of different classes are not.

The diagram below shows the partition for modulus 4. Each box is one residue class containing infinitely many integers.

```mermaid
flowchart TD
    Z["All integers"] --> C0["Class 0: numbers divisible by 4"]
    Z --> C1["Class 1: remainder one on division by 4"]
    Z --> C2["Class 2: remainder two on division by 4"]
    Z --> C3["Class 3: remainder three on division by 4"]
    C0 --> OP["Addition and multiplication are well defined on these classes"]
    C1 --> OP
    C2 --> OP
    C3 --> OP
```

The phrase "well defined" means that the result does not depend on which representative of a class you choose. If $a \equiv a'$ and $b \equiv b'$ modulo $n$, then $a + b \equiv a' + b'$ and $ab \equiv a'b'$ modulo $n$. Without this property, computing with residues would be meaningless because different representatives of the same value could produce different answers.

## 3. Compatibility rules and worked examples

Let $a$, $b$, $c$, and $d$ be integers and let $n$ be a positive modulus. If $a \equiv b \pmod{n}$ and $c \equiv d \pmod{n}$, then the following hold.

- Addition: $a + c \equiv b + d \pmod{n}$.
- Subtraction: $a - c \equiv b - d \pmod{n}$.
- Multiplication: $ac \equiv bd \pmod{n}$.
- Exponentiation: $a^{k} \equiv b^{k} \pmod{n}$ for every non-negative integer $k$.
- Polynomial evaluation: if $f$ is a polynomial with integer coefficients, then $f(a) \equiv f(b) \pmod{n}$.

Worked example: let $n = 7$, $a = 15$, $b = 1$, $c = 23$, and $d = 2$. Since $15 \equiv 1 \pmod{7}$ and $23 \equiv 2 \pmod{7}$, addition gives $15 + 23 = 38 \equiv 1 + 2 = 3 \pmod{7}$, and indeed $38 = 5 \cdot 7 + 3$. Multiplication gives $15 \cdot 23 = 345 \equiv 1 \cdot 2 = 2 \pmod{7}$, and $345 = 49 \cdot 7 + 2$. Exponentiation gives $15^{3} \equiv 1^{3} = 1 \pmod{7}$.

The compatibility rules are what allow modular exponentiation to compute $c = m^{e} \bmod n$ by reducing the base at every multiplication. They are also what make polynomial-based error detection work: a cyclic redundancy check computes a polynomial remainder, and two messages whose polynomials are congruent modulo the generator polynomial produce the same check value.

## 4. Cancellation and division

Cancellation is the delicate part. If $ac \equiv bc \pmod{n}$, then subtracting gives $(a-b)c \equiv 0 \pmod{n}$. This does not force $a \equiv b \pmod{n}$ unless $c$ is invertible modulo $n$.

Cancellation rule: if $\gcd(c, n) = 1$, then $ac \equiv bc \pmod{n}$ implies $a \equiv b \pmod{n}$. More generally, if $g = \gcd(c,n)$, then $ac \equiv bc \pmod{n}$ implies $a \equiv b \pmod{n/g}$.

Worked example of unsafe cancellation: take $n = 6$, $c = 2$, $a = 1$, and $b = 4$. Then $ac = 2$ and $bc = 8$, and $8 - 2 = 6$ is divisible by 6, so $2 \cdot 1 \equiv 2 \cdot 4 \pmod{6}$. But $1 \not\equiv 4 \pmod{6}$. Since $\gcd(2,6) = 2$, the correct conclusion is $1 \equiv 4 \pmod{3}$, which is true because $4 - 1 = 3$.

Worked example of safe cancellation: take $n = 7$, $c = 3$, $a = 5$, $b = 1$. If $3 \cdot 5 = 15 \equiv 1 \pmod{7}$ and $3 \cdot 1 = 3$, these are not congruent, so the premise fails. Instead take $a = 5$ and $b = 5$, trivially congruent. For a genuine example, suppose $3a \equiv 3 \cdot 4 \pmod{7}$; since $\gcd(3,7)=1$, cancel to get $a \equiv 4 \pmod{7}$.

Division modulo $n$ is defined as multiplication by an inverse, so solving $ax \equiv b \pmod{n}$ requires $\gcd(a,n)$ to divide $b$. When $\gcd(a,n) = 1$ the unique solution is $x \equiv a^{-1} b \pmod{n}$, computed by the method in [[Multiplicative-Inverses]].

## 5. Solving linear congruences step by step

Problem: solve $12x \equiv 20 \pmod{28}$.

Step one: compute $g = \gcd(12, 28) = 4$. Step two: check whether $g$ divides 20; since $20 / 4 = 5$ is an integer, solutions exist and there are exactly $g = 4$ of them modulo 28. Step three: divide the congruence by 4 to obtain $3x \equiv 5 \pmod{7}$. Step four: find $3^{-1} \bmod 7$, which is 5 because $3 \cdot 5 = 15 \equiv 1 \pmod{7}$. Step five: multiply to get $x \equiv 5 \cdot 5 = 25 \equiv 4 \pmod{7}$. Step six: lift back to modulus 28 by adding multiples of 7, giving the four solutions 4, 11, 18, and 25. Verification: $12 \cdot 4 = 48$ and $48 - 20 = 28$, so 4 is a solution; the other three follow by adding 7 because $12 \cdot 7 = 84$ is divisible by 28.

This procedure is used in cryptanalysis when a linear relation between key bits and ciphertext bits produces a congruence, and in protocol analysis when checking whether two stated constraints are simultaneously satisfiable.

## 6. Congruences over polynomials

Congruence is not limited to integers. Let $F$ be a field such as $\mathbb{F}_{2}$ and let $m(x)$ be a nonconstant polynomial over $F$. For polynomials $f(x)$ and $g(x)$ over $F$, define

\[ f(x) \equiv g(x) \pmod{m(x)} \quad \text{if and only if} \quad m(x) \mid (f(x) - g(x)) \]

where $f(x)$ and $g(x)$ are polynomials with coefficients in $F$, $m(x)$ is the nonzero modulus polynomial, and the vertical bar means polynomial divisibility. This is the structure used in AES: bytes are polynomials over $\mathbb{F}_{2}$, multiplication is polynomial multiplication, and the result is reduced modulo $m(x) = x^{8} + x^{4} + x^{3} + x + 1$; see [[Polynomials-over-Finite-Fields]].

The same formal properties hold: polynomial congruence is an equivalence relation and is compatible with addition and multiplication. This unity of idea is why one set of notes can serve both RSA and AES even though the underlying sets, integers and binary polynomials, are different.

## 7. Ordinary arithmetic versus congruence arithmetic

In ordinary integer arithmetic, equality $a = b$ means that $a$ and $b$ are the same integer, and equality is preserved by every function. In congruence arithmetic, $a \equiv b \pmod{n}$ means that the two integers occupy the same position in the cycle of length $n$, and the relation is preserved only by operations built from addition, subtraction, and multiplication, that is by polynomial operations with integer coefficients.

Two contrasts matter particularly in cryptography. First, equality implies congruence for every modulus, but congruence does not imply equality; $21 \equiv 9 \pmod{12}$ while $21 \ne 9$. Second, ordinary equality allows unrestricted cancellation and division, while congruence allows them only under the gcd condition above. An implementation that treats a modular equation as an ordinary equation will typically compute the wrong inverse and produce a key that fails.

A third contrast is size. In ordinary arithmetic, adding or multiplying makes numbers larger without bound. Under congruence, all results remain in the finite set $\{0, 1, \ldots, n-1\}$, so the computation has a fixed cost regardless of how many operations are chained. That boundedness is the practical reason cryptography uses congruences.

## 8. Cryptographic algorithms that use congruences

- RSA encryption and decryption are pairs of congruences: $c \equiv m^{e} \pmod{n}$ and $m \equiv c^{d} \pmod{n}$.
- Diffie-Hellman computes $K \equiv B^{a} \equiv A^{b} \pmod{p}$, where $A \equiv g^{a} \pmod{p}$ and $B \equiv g^{b} \pmod{p}$.
- DSA and ECDSA define signature verification as a congruence check modulo the subgroup order.
- The one-time pad and stream ciphers use congruence implicitly when XOR is viewed as addition modulo 2 on each bit.
- AES MixColumns is a matrix multiplication where each entry is a polynomial congruence modulo $x^{8}+x^{4}+x^{3}+x+1$.
- Hash functions process words with additions modulo $2^{32}$ or $2^{64}$, and the final digest is a congruence class represented as a fixed-width bit string.
- Secret-sharing schemes such as Shamir's use polynomial congruences over a finite field, so that reconstructing from fewer shares leaves the secret undetermined.

## 9. Python implementation

Python does not have a congruence operator, so congruence is tested by comparing remainders. The helper below also checks the gcd condition for cancellation.

```python
# Educational congruence helpers

from math import gcd

def congruent(a: int, b: int, n: int) -> bool:
    """Return True when a is congruent to b modulo n."""
    if n <= 0:
        raise ValueError("The modulus must be positive")
    return a % n == b % n

def can_cancel(c: int, n: int) -> bool:
    """Return True when c can be cancelled in congruences modulo n."""
    return gcd(c, n) == 1

def lift_solution(residue: int, modulus: int, original_modulus: int) -> list[int]:
    """List all representatives of a residue within a larger modulus."""
    if original_modulus % modulus != 0:
        raise ValueError("The small modulus must divide the large modulus")
    return list(range(residue % modulus, original_modulus, modulus))

print(congruent(38, 14, 12))                 # True
print(congruent(38, 15, 12))                 # False
print(can_cancel(3, 7))                      # True
print(can_cancel(2, 6))                      # False
print(lift_solution(4, 7, 28))               # [4, 11, 18, 25]
print(all(12 * x % 28 == 20 for x in lift_solution(4, 7, 28)))  # True
```

The final comprehension verifies every lifted solution of the worked example $12x \equiv 20 \pmod{28}$. Dependencies are Python 3.11 standard library only. No installation is required. All printed values follow from the worked examples. No side-channel or timing testing was performed, and these helpers are for mathematical exploration rather than production cryptography.

## 10. Common mathematical mistakes

- Writing $a = b \pmod{n}$ with an equality sign instead of the congruence symbol. Plain equality of representatives is a different and stronger claim.
- Omitting the modulus. Congruence is always relative to a specific $n$, and changing $n$ changes the truth of the statement.
- Cancelling a factor without checking that it is coprime to the modulus. This is the modular equivalent of dividing by zero.
- Assuming congruence is preserved by arbitrary functions. It is preserved by polynomial operations with integer coefficients, but not by exponentiation with a variable exponent or by taking logarithms.
- Confusing $a \bmod n$ with the class $[a]_n$. The first is a representative; the second is the whole set of representatives.
- Using languages whose `%` operator can return negative results. Python returns a non-negative remainder for a positive modulus, but C and JavaScript differ, so cross-language implementations must normalise.
- Treating congruences as equations when lifting solutions to a larger modulus. The number of solutions changes, as the worked example with four solutions modulo 28 shows.

## 11. Further worked examples

Example: reduce a large power using congruence. Compute $7^{222} \bmod 13$. Since $7^{2} = 49 \equiv 10 \pmod{13}$, $7^{4} \equiv 10^{2} = 100 \equiv 9 \pmod{13}$, and $7^{8} \equiv 9^{2} = 81 \equiv 3 \pmod{13}$. Continue with $7^{16} \equiv 3^{2} = 9$, $7^{32} \equiv 9^{2} \equiv 3$, and $7^{64} \equiv 9$. Write the exponent in binary as $222 = 128 + 64 + 16 + 8 + 4 + 2$. Multiplying the corresponding residues modulo 13 step by step gives a result of 12. Every intermediate value stayed below 13 even though the exponent was large, which is the practical benefit of compatibility with multiplication.

Example: a congruence with no solution. Solve $6x \equiv 7 \pmod{9}$. Here $g = \gcd(6,9) = 3$, and 3 does not divide 7, so no solution exists. The left side $6x \bmod 9$ can only take the values 0, 3, and 6, never 7. Contrast with $6x \equiv 3 \pmod{9}$, where 3 divides 3 and there are exactly three solutions modulo 9; dividing through gives $2x \equiv 1 \pmod{3}$, so $x \equiv 2 \pmod{3}$, giving $x = 2, 5, 8$.

Example: combining congruences. Suppose a residue satisfies $x \equiv 4 \pmod{7}$ and $x \equiv 1 \pmod{3}$. Since $\gcd(7,3) = 1$, the Chinese remainder theorem from [[Chinese-Remainder-Theorem]] guarantees a unique solution modulo 21. Testing the candidates 4, 11, and 18, which are the numbers congruent to 4 modulo 7, gives residues modulo 3 of 1, 2, and 0, so $x \equiv 4 \pmod{21}$ is the answer. This kind of combination appears in RSA decryption and in protocol checks where several constraints must hold simultaneously.

Congruences also express periodicity. The sequence $a^{k} \bmod n$ is eventually periodic, and when $\gcd(a,n) = 1$ it is purely periodic with period dividing $\phi(n)$; see [[Eulers-Theorem]]. Recognising that exponent sequence as a congruence rather than an equality is what allows a verifier to accept a signature without ever recovering the private exponent, because the verifier checks a congruence relation rather than reconstructing the original computation.

## 12. Where to go next

[[Chinese-Remainder-Theorem]] shows how to combine congruences with different coprime moduli into a single congruence, which is how fast RSA decryption works. [[Fermats-Little-Theorem]] and [[Eulers-Theorem]] are powerful congruence statements that let us replace large exponents with small ones.

## References

- [Handbook of Applied Cryptography, Chapter 2](https://cacr.uwaterloo.ca/hac/) — Menezes, A. J., van Oorschot, P. C., and Vanstone, S. A., CRC Press, 1996. Accessed 2026-11-24.
- [A Computational Introduction to Number Theory and Algebra, Chapter 2](https://shoup.net/ntb/) — Shoup, V., Cambridge University Press, 2nd edition, 2008. Accessed 2026-11-24.
- [Discrete Mathematics and Its Applications, Section 4.4](https://www.mheducation.com/) — Rosen, K. H., McGraw-Hill, 8th edition, 2019. Accessed 2026-11-24.
- [NIST FIPS 197: Advanced Encryption Standard, Section 5.2](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.197.pdf) — NIST, 2001. Accessed 2026-11-24.
- [RFC 8017: PKCS #1, RSA Cryptography Specifications Version 2.2](https://www.rfc-editor.org/rfc/rfc8017) — IETF, 2016. Accessed 2026-11-24.
- [Python 3 documentation: Numeric Types, integer division and modulo](https://docs.python.org/3/reference/expressions.html) — Python Software Foundation, current. Accessed 2026-11-24.
