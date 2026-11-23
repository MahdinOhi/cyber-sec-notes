---
title: Groups
aliases:
  - Group Theory
  - Algebraic Groups
tags:
  - cryptography
  - mathematics
  - abstract-algebra
  - groups
type: math
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Groups

> [!info]+ Key idea
>
> A group is a set with one operation that is associative, has an identity, and gives every element an inverse. Diffie-Hellman, elliptic curve cryptography, and digital signatures all work inside groups, because a group guarantees that exponentiation and scalar multiplication are reversible only by someone who knows the right secret.

## 1. Definition and axioms

A group is a pair $(G, \ast)$ consisting of a set $G$ and a binary operation $\ast$ that combines any two elements of $G$ to produce another element of $G$, subject to four axioms.

- Closure: for all $a, b \in G$, the result $a \ast b$ is also in $G$.
- Associativity: for all $a, b, c \in G$, $(a \ast b) \ast c = a \ast (b \ast c)$.
- Identity: there exists an element $e \in G$ such that $e \ast a = a \ast e = a$ for every $a \in G$.
- Inverse: for every $a \in G$, there exists an element $a^{-1} \in G$ with $a \ast a^{-1} = a^{-1} \ast a = e$.

Here $G$ denotes the set, $\ast$ denotes the group operation, $a$, $b$, and $c$ are arbitrary elements, $e$ is the identity element, and $a^{-1}$ is the inverse of $a$. If the operation also satisfies $a \ast b = b \ast a$ for all $a, b \in G$, the group is called abelian, named after Niels Henrik Abel.

The order of a group, written $\vert G \vert$, is the number of elements in the set. A finite group has finite order; an infinite group such as the integers under addition does not. The order of an element $a$, written $\operatorname{ord}(a)$, is the smallest positive integer $t$ such that $a^{t} = e$, where $a^{t}$ means applying the operation to $a$ repeatedly $t$ times.

## 2. Examples relevant to cryptography

- $(\mathbb{Z}, +)$ is an infinite abelian group with identity 0 and inverse $-a$; see [[Number-Systems]].
- $(\mathbb{Z}_{n}, +)$ is a finite abelian group of order $n$ with identity 0 and inverse $n-a$.
- $(\mathbb{Z}_{n}^{*}, \cdot)$ is the group of units modulo $n$ under multiplication, of order $\phi(n)$; see [[Eulers-Totient-Function]].
- $(\mathbb{Z}_{p}^{*}, \cdot)$ for prime $p$ is a cyclic abelian group of order $p-1$.
- The set of points on an elliptic curve over a finite field, together with a special point at infinity, forms a finite abelian group under point addition; see [[Finite-Fields]].
- The set of invertible $n \times n$ matrices under matrix multiplication forms a non-abelian group; some multivariate and lattice constructions use matrix groups.
- The set of all permutations of $m$ objects under composition forms a non-abelian group called the symmetric group.

The diagram below shows the family relationships and highlights the abelian property that most cryptographic groups share.

```mermaid
flowchart TD
    G["Groups"] --> AB["Abelian groups where order does not matter"]
    G --> NA["Non-abelian groups where order matters"]
    AB --> ADD["Additive groups Z n under addition"]
    AB --> MULT["Multiplicative unit groups Z n star"]
    AB --> EC["Elliptic curve point groups"]
    MULT --> DH["Diffie-Hellman key exchange"]
    EC --> ECDH["Elliptic curve Diffie-Hellman and ECDSA"]
    ADD --> OTP["Additive structure behind stream cipher XOR"]
```

The figure explains a practical distinction. Additive groups are written with $+$ and repeated application as $na$, while multiplicative groups are written with juxtaposition and repeated application as $a^{n}$. Elliptic curve groups are conventionally written additively, so scalar multiplication is $kP$, but the underlying hardness problem is the multiplicative-style discrete logarithm.

## 3. Subgroups and cyclic groups

A subset $H$ of a group $G$ is a subgroup if it is itself a group under the same operation, written $H \le G$. For a finite group, it is enough that $H$ is nonempty and closed under the operation and inversion. The intersection of subgroups is a subgroup, and the order of a subgroup divides the order of the group.

A group is cyclic if every element is a power of a single element $g$, called a generator:

\[ G = \{ g^{0}, g^{1}, g^{2}, \ldots, g^{t-1} \} \]

where $G$ is the group, $g$ is a generator, $t = \operatorname{ord}(g) = \vert G \vert$ is the order of the generator, and the listed powers are all distinct. In an additive cyclic group the corresponding notation is $\{0, g, 2g, \ldots, (t-1)g\}$. Cyclic groups are always abelian.

Worked example: the group $\mathbb{Z}_{7}^{*}$ has order 6 and is cyclic. Take generator $g = 3$. Compute powers modulo 7:

- $3^{0} = 1$
- $3^{1} = 3$
- $3^{2} = 9 \bmod 7 = 2$
- $3^{3} = 6$
- $3^{4} = 18 \bmod 7 = 4$
- $3^{5} = 12 \bmod 7 = 5$
- $3^{6} = 15 \bmod 7 = 1$

All six nonzero residues appear, so 3 is a generator. The element 2 has order 3 because $2^{3} = 8 \equiv 1 \pmod{7}$, so it generates a subgroup of order 3, namely $\{1, 2, 4\}$.

Worked example: $\mathbb{Z}_{8}^{*}$ has elements 1, 3, 5, 7 and order $\phi(8) = 4$. Every non-identity element squares to 1 modulo 8 because $3^{2} = 9 \equiv 1$, $5^{2} = 25 \equiv 1$, and $7^{2} = 49 \equiv 1$. Therefore no element has order 4, and $\mathbb{Z}_{8}^{*}$ is not cyclic. This illustrates why prime moduli are preferred in discrete-log systems: their unit groups are always cyclic.

## 4. Lagrange's theorem and element orders

Lagrange's theorem states that if $H$ is a subgroup of a finite group $G$, then $\vert H \vert$ divides $\vert G \vert$. A direct corollary is that the order of any element divides the order of the group, because the powers of an element form a cyclic subgroup. This is the structural explanation for [[Fermats-Little-Theorem]] and [[Eulers-Theorem]]: the order of $a$ divides $\phi(n)$, so $a^{\phi(n)} = e$.

Worked example: in $\mathbb{Z}_{11}^{*}$ the group order is 10. The element 3 has order 5 because $3^{5} = 243 = 22 \cdot 11 + 1$, and 5 divides 10. The element 2 has order 10 because its powers cycle through all ten nonzero residues, so 2 is a generator.

This divisibility fact is a security consideration. If the group order has only small prime factors, the Pohlig-Hellman algorithm solves discrete logarithms efficiently by working in small subgroups. Safe primes, discussed in [[Prime-Numbers]], are chosen so that $p-1 = 2q$ with $q$ large, forcing any nontrivial subgroup to have large order.

## 5. The discrete logarithm problem

In a cyclic group $G$ with generator $g$, the discrete logarithm problem asks: given $g$ and $h = g^{x}$, find the integer $x$, where $x$ is defined modulo the order of $g$. Computing $h$ from $x$ is fast by repeated squaring, but recovering $x$ from $h$ is believed hard for carefully chosen groups.

Worked example in $\mathbb{Z}_{7}^{*}$: given $g = 3$ and $h = 6$, find $x$ with $3^{x} \equiv 6 \pmod{7}$. From the power table above, $3^{3} = 27 \bmod 7 = 6$, so $x = 3$ modulo 6. In this tiny group a brute-force search finds the answer immediately, which is why the group is educational only. With a 2048-bit prime modulus and a large prime-order subgroup, the best known classical algorithms are far too slow.

Diffie-Hellman key exchange uses this asymmetry. Alice chooses secret $a$ and publishes $A = g^{a}$; Bob chooses secret $b$ and publishes $B = g^{b}$. Both compute the shared value

\[ K = B^{a} \bmod p = A^{b} \bmod p = g^{ab} \bmod p \]

where $g$ is a generator of a subgroup modulo the prime $p$, $a$ and $b$ are secret random exponents, $A$ and $B$ are public values, and $K$ is the shared secret. An eavesdropper sees $g$, $A$, and $B$ but not $a$ or $b$, so computing $K$ appears to require solving a discrete logarithm or the related computational Diffie-Hellman problem.

Elliptic curve groups replace the exponentiation $g^{a}$ with scalar multiplication $aP$ on a curve point $P$, giving the elliptic curve discrete logarithm problem. Because the best known attacks on elliptic curves are generic, a 256-bit curve offers roughly the same security as a 3072-bit finite-field Diffie-Hellman group.

## 6. Ordinary arithmetic versus group arithmetic

In ordinary integer arithmetic, the expression $a^{t}$ grows without bound as $t$ increases, and distinct exponents always give distinct results for $a > 1$. In a finite group, powers cycle with period equal to the order of the element, so exponents are only meaningful modulo that order. This is why protocol specifications always state the group order and why operations on exponents in DSA and ECDSA are performed modulo $q$, the order of the subgroup, rather than modulo the field prime.

A second contrast is that ordinary arithmetic offers subtraction and division as inverse operations in a single number system, whereas a group has exactly one operation and expresses inversion through that operation. Multiplicative groups write the inverse as $a^{-1}$; additive groups write it as $-a$. Confusing the two notations in elliptic curve code is a frequent bug, because the same library may use additive notation for curve points and multiplicative notation for field elements.

## 7. Python implementation

The script checks the group axioms for a small set, computes element orders, finds a generator, and demonstrates the Diffie-Hellman shared secret in a toy group.

```python
# Educational group theory demonstrations

from math import gcd

def is_abelian_group(elements: set[int], operation, identity: int) -> bool:
    """Check closure, identity, inverses, associativity and commutativity."""
    for a in elements:
        for b in elements:
            if operation(a, b) not in elements:
                return False
            if operation(a, b) != operation(b, a):
                return False
            if operation(a, identity) != a:
                return False
        if not any(operation(a, b) == identity for b in elements):
            return False
    for a in elements:
        for b in elements:
            for c in elements:
                if operation(operation(a, b), c) != operation(a, operation(b, c)):
                    return False
    return True

def element_order(a: int, modulus: int) -> int:
    """Return the multiplicative order of a modulo a prime modulus."""
    if gcd(a, modulus) != 1:
        raise ValueError("Element must be a unit")
    result = 1
    value = a % modulus
    while value != 1:
        value = (value * a) % modulus
        result += 1
    return result

def find_generators(prime: int) -> list[int]:
    """List generators of the multiplicative group modulo a prime."""
    order = prime - 1
    return [g for g in range(2, prime) if element_order(g, prime) == order]

def mod_pow(base: int, exponent: int, modulus: int) -> int:
    """Fast modular exponentiation with repeated squaring."""
    result = 1
    base %= modulus
    while exponent:
        if exponent & 1:
            result = (result * base) % modulus
        base = (base * base) % modulus
        exponent >>= 1
    return result

units_7 = {1, 2, 3, 4, 5, 6}
print(is_abelian_group(units_7, lambda a, b: (a * b) % 7, 1))  # True
print(element_order(3, 7))    # 6
print(element_order(2, 7))    # 3
print(find_generators(7))     # [3, 5]
a_secret, b_secret = 4, 3
A_public = mod_pow(3, a_secret, 7)
B_public = mod_pow(3, b_secret, 7)
print(A_public, B_public, mod_pow(B_public, a_secret, 7), mod_pow(A_public, b_secret, 7))
```

The axiom checker is deliberately naive with triple nesting, so it is usable only for tiny sets. The Diffie-Hellman lines produce A = 4 and B = 6 with shared secret 1 in this toy group, because 3 has order 6 and the exponents 4 and 3 multiply to 12, a multiple of 6. That degenerate result is a useful reminder that toy parameters can be mathematically correct yet cryptographically worthless. Dependencies are Python 3.11 standard library only and no installation is required. All outputs follow from the worked examples. The group checker has no side-channel relevance; the exponentiation routine is educational and not constant-time, so use a vetted library for real key agreement. No timing testing was performed.

## 8. Cryptographic algorithms that use groups

- Finite-field Diffie-Hellman and DSA use subgroups of $\mathbb{Z}_{p}^{*}$; see RFC 3526 and FIPS 186-5.
- ECDH, ECDSA, EdDSA, and X25519 use groups of elliptic curve points; see RFC 7748 and RFC 8032.
- RSA uses the group of units modulo $n$ for correctness, although its security comes from factoring rather than a discrete logarithm.
- Hash-based signatures and some commitment schemes use groups derived from hash functions rather than number theory.
- Pairing-based cryptography uses bilinear maps between three groups, typically two elliptic curve groups and a multiplicative group in a finite field extension.
- Password-authenticated key exchange protocols such as SPAKE2 use group elements masked by a shared password.

## 9. Common mathematical mistakes

- Forgetting to define the operation when writing "the group $\mathbb{Z}_{n}$". The same set with a different operation can be a group, a monoid, or neither.
- Assuming every finite multiplicative set is a group. Zero is never a unit modulo $n$ for $n > 1$, so all residues do not form a multiplicative group.
- Confusing the order of the group with the order of an element. The element order divides the group order but may be much smaller.
- Using a modulus whose group order has only small factors, which makes Pohlig-Hellman attacks practical.
- Writing elliptic curve operations with multiplicative notation. Curve groups are conventionally additive, so $kP$ is scalar multiplication, not exponentiation.
- Assuming all groups are abelian. Matrix and permutation groups are not, though most cryptographic groups are.
- Treating a toy group as evidence of security. A six-element group can be solved by inspection, and the illustration exists only to make the definitions concrete.

## 10. Cosets and a proof sketch of Lagrange's theorem

Given a subgroup $H$ of a group $G$ and an element $g \in G$, the left coset $gH$ is the set $\{gh \mid h \in H\}$, where $g$ is a fixed representative and $h$ ranges over the subgroup. Cosets have the same size as $H$ because multiplication by $g$ is a bijection, and any two cosets are either identical or disjoint: if $g_1H$ and $g_2H$ share an element, then $g_1^{-1}g_2$ lies in $H$, so the cosets coincide. Since the cosets partition $G$ into equal-sized blocks, $\vert G \vert = (\text{number of cosets}) \cdot \vert H \vert$, and therefore $\vert H \vert$ divides $\vert G \vert$. This is Lagrange's theorem, and it is the source of the order divisibility used throughout public-key cryptography.

Worked example: in $\mathbb{Z}_{12}$ under addition, let $H = \{0, 4, 8\}$, a subgroup of order 3. The cosets are $H$, $1 + H = \{1,5,9\}$, $2 + H = \{2,6,10\}$, and $3 + H = \{3,7,11\}$. There are four cosets of size 3, and $3 \cdot 4 = 12 = \vert \mathbb{Z}_{12} \vert$, confirming the theorem. In the multiplicative group $\mathbb{Z}_{7}^{*}$ of order 6, the subgroup $\{1,2,4\}$ has order 3, and its coset $3 \cdot \{1,2,4\} = \{3,6,5\}$ gives the other three elements, so $3 \cdot 2 = 6$.

Cosets explain why subgroup selection matters for security. If a Diffie-Hellman group has a small subgroup, an attacker can reduce a public value into that subgroup, force the shared secret into a small set, and learn information about the victim's exponent; see [[Prime-Numbers]]. Validating that received points lie in the intended prime-order subgroup prevents this class of attack, and the check is expressed entirely in terms of subgroup order and cosets.

## 11. Where to go next

[[Rings]] adds a second operation to the group structure, [[Fields]] requires inverses for both operations, and [[Finite-Fields]] applies these ideas to the specific sets used by AES and ECC. [[Eulers-Theorem]] is now explained by Lagrange's theorem from this note.

## References

- [Handbook of Applied Cryptography, Chapter 2 and Chapter 3](https://cacr.uwaterloo.ca/hac/) — Menezes, A. J., van Oorschot, P. C., and Vanstone, S. A., CRC Press, 1996. Accessed 2026-11-24.
- [A Computational Introduction to Number Theory and Algebra, Chapter 5](https://shoup.net/ntb/) — Shoup, V., Cambridge University Press, 2nd edition, 2008. Accessed 2026-11-24.
- [Contemporary Abstract Algebra](https://www.cengage.com/) — Gallian, J. A., Cengage Learning, 10th edition, 2021. Accessed 2026-11-24.
- [NIST SP 800-56A Revision 3: Recommendation for Pair-Wise Key-Establishment Schemes Using Discrete Logarithm Cryptography](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-56Ar3.pdf) — NIST, 2018. Accessed 2026-11-24.
- [RFC 7748: Elliptic Curves for Security](https://www.rfc-editor.org/rfc/rfc7748) — IETF, 2016. Accessed 2026-11-24.
- [RFC 8032: Edwards-Curve Digital Signature Algorithm](https://www.rfc-editor.org/rfc/rfc8032) — IETF, 2017. Accessed 2026-11-24.
