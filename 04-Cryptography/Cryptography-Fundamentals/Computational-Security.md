---
title: Computational Security
aliases:
  - Computational Secrecy
  - Complexity-Theoretic Security
tags:
  - cryptography
  - fundamentals
  - security-models
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Computational Security

> [!info]+ Key idea
>
> Computational security means that breaking a scheme is infeasible for any attacker with realistic computing resources, not that it is mathematically impossible. Security is stated as a negligible success probability for efficient adversaries, rests on unproved computational assumptions, and is the basis of virtually every deployed cryptographic system.

## Why a weaker notion is necessary

The only known way to achieve security against an attacker with unlimited computing power is to use a key as long as the message and never reuse it, as in the one-time pad; see [[Information-Theoretic-Security]]. That requirement is impractical for most applications because the key must be distributed and stored securely before any message can be sent.

Computational security accepts a different bargain. It assumes the attacker has bounded resources, meaning a realistic amount of time, memory and money. Under that assumption, a scheme is secure if the best possible attack needs far more resources than any attacker could marshal. The scheme remains breakable in principle, but not in practice.

This is not a retreat from rigour. The assumption about bounded resources is made explicit, and the security claim is given a precise mathematical form. A computationally secure scheme can be analysed, compared and proved secure relative to a stated assumption. See [[Computational-Complexity-in-Cryptography]].

> [!note]+ The core distinction
>
> Information-theoretic security is unconditional: no amount of computation helps. Computational security is conditional: an attacker with enough computation would succeed, but the required amount is beyond any plausible capability. See [[Information-Theoretic-Security]].

## The security parameter

Modern definitions use a security parameter $\lambda$, an integer that controls the size of all keys and other parameters. Increasing $\lambda$ makes the scheme harder to break. Typically $\lambda$ corresponds to a key length or a related measure; for a symmetric cipher one might take $\lambda = 128$.

An adversary is called efficient or polynomial-time if its running time is bounded by a polynomial in $\lambda$. This is a mathematical model of what can be computed in the real world. An algorithm requiring $2^{\lambda}$ operations is not polynomial-time and is excluded by the model, just as brute-forcing a 128-bit key is excluded in practice.

The attacker's success is measured by an advantage function. A function $f(\lambda)$ is negligible if it decays faster than the reciprocal of every polynomial. Formally, for every polynomial $p$ there exists a threshold $\lambda_0$ such that

$$f(\lambda) < \frac{1}{p(\lambda)} \quad \text{for all } \lambda > \lambda_0$$

Here $f$ is typically the attacker's advantage or success probability above guessing, $p$ is any polynomial chosen as a benchmark, and $\lambda$ is the security parameter. A scheme is secure if every efficient attacker's advantage is negligible. See [[Cryptographic-Security-Levels]] for the concrete interpretation.

The definition captures an important intuition. Engineers may choose any polynomial benchmark they care about, and making $\lambda$ large enough will eventually beat it. Security is not a fixed yes-or-no property; it is a statement about how the attacker's chances shrink as parameters grow.

## Concrete security

Asymptotic definitions are elegant but do not tell an engineer how many bits to choose. Concrete security keeps the actual resource numbers in the statement. An attack is described as requiring time $t$, $q$ oracle queries and memory $s$, and succeeding with probability $\epsilon$. A scheme is secure if no attack with resources below a chosen bound succeeds with probability above a chosen threshold.

A typical concrete statement for a MAC might be: no attacker using $2^{60}$ time and $2^{30}$ queries forges a tag with probability better than $2^{-64}$. This can be compared directly with operational requirements and with the cost of hardware. See [[Birthday-Bound]] for the kind of bound that drives such numbers.

Concrete security also exposes the tightness of reductions. If a proof shows that breaking the scheme requires solving the underlying problem with at most a small loss, the reduction is tight and the parameters can be chosen confidently. If the loss is large, parameters must be increased, sometimes substantially; see [[Cryptographic-Schemes]].

## Hard problems and assumptions

Computational security always rests on assumptions. The most common types are the following.

A one-way function is easy to compute but hard to invert. No function has been proved one-way, but candidates are widely believed to be; see [[Trapdoor-One-Way-Functions]].

The factoring assumption says that factoring a randomly chosen product of two large primes is hard. It underlies RSA; see [[Introduction-to-RSA]].

The discrete logarithm assumption says that finding an exponent from its group element is hard. It underlies Diffie-Hellman and DSA; see [[Discrete-Logarithm-Problem]].

The lattice assumption, in the form of learning with errors and related problems, underlies ML-KEM and ML-DSA; see [[Lattice-Based-Cryptography]], [[ML-KEM]], and [[ML-DSA]].

The random-oracle model treats a hash function as an ideal random function during a proof. Real hash functions are not random oracles, so such proofs require care; see [[Cryptographic-Hash-Functions]].

These assumptions are not theorems. Confidence comes from decades of failed attempts to break them and from reductions connecting many schemes to a small number of well-studied problems. If an assumption falls, every scheme built on it falls. See [[History-and-Evolution-of-Cryptography]] for historical examples of assumptions that failed.

> [!important]+ An assumption must be named
>
> Saying a system is computationally secure without naming the assumed hard problem is not a security claim. The phrase "secure under the RSA assumption" can be evaluated. The phrase "military-grade encryption" cannot.

## Reductions and security proofs

A reduction is the standard tool for transferring confidence. To prove a scheme secure, one shows that any attacker who breaks the scheme can be converted into an algorithm that solves the assumed hard problem. Since the problem is assumed hard, the attacker cannot exist.

Symbolically, the relationship is written as

$$\text{Adv}_{\text{scheme}}(\mathcal{A}) \leq \text{Adv}_{\text{problem}}(\mathcal{B}(\mathcal{A})) + \varepsilon$$

Here $\mathcal{A}$ is an attacker against the scheme, $\mathcal{B}$ is a constructed solver for the hard problem that uses $\mathcal{A}$ as a subroutine, and $\varepsilon$ is a small error term. If the right-hand side is negligible, so is the left-hand side.

Reductions have limits. A proof operates on the abstract scheme exactly as specified. It does not cover a different mode of operation, a reused nonce, a flawed random generator, a side channel, or a protocol that passes the wrong input; see [[Side-Channel-Attacks]] and [[Weak-Random-Number-Generation]]. The proof is a statement about a mathematical object, not about deployed software.

Another limit is that some schemes have proofs in idealized models that do not perfectly match real primitives. A random-oracle proof is strong evidence but not an absolute guarantee, and instantiations must be chosen carefully. This subtlety is covered in more advanced texts; see [[Hash-Properties]] for the underlying properties.

## Concrete cost estimation

A useful exercise is to translate a security level into physical terms. The following educational code estimates how long a brute-force search would take at a given rate. It uses no cryptographic libraries because it only performs arithmetic.

```python
# EDUCATIONAL ONLY - estimate exhaustive search time for a symmetric key.
# Objective: make the meaning of a security level concrete.
# Dependencies: Python 3.11 standard library only.

SECONDS_PER_YEAR = 365.25 * 24 * 3600


def search_time_years(key_bits: int, trials_per_second: float) -> float:
    """Expected years to find a uniformly random key by exhaustive search."""
    average_trials = (2 ** key_bits) / 2
    return average_trials / trials_per_second / SECONDS_PER_YEAR


if __name__ == "__main__":
    rate = 1e12  # one trillion trials per second, deliberately optimistic
    for bits in (40, 56, 80, 128, 256):
        years = search_time_years(bits, rate)
        print(f"{bits:3d}-bit key: {years:.3e} years")
```

Installation is unnecessary. The function computes the expected number of trials, $(2^{n})/2$, divides by the trial rate, and converts seconds to years. The rate of one trillion trials per second is far beyond typical single-machine performance and is chosen to show that even an optimistic attacker fails at large key sizes.

Expected output is a sequence of estimates: a 40-bit key falls in seconds, a 56-bit key in days, an 80-bit key in years or centuries depending on the rate, and 128-bit and 256-bit keys in times vastly exceeding the age of the universe. These are described expectations, not recorded output. Common errors include forgetting the factor of one half, ignoring that a real attacker needs a recognisable correct key, and assuming the algorithm has no better attack than brute force.

The production limitation is important: this calculation measures only exhaustive search against a uniform key. Structural attacks, weak randomness and implementation flaws can reduce the work dramatically; see [[Keys-and-Keyspaces]] and [[Brute-Force-Attacks-Crypto]].

## Computational security versus information-theoretic security

The two notions differ in several precise ways.

Information-theoretic security makes no assumption about the attacker's computing power. Its security proof uses probability alone. Computational security assumes a polynomial-time attacker and uses complexity theory.

Information-theoretic security typically requires a key as long as the message and single use. Computational security uses short reusable keys.

Information-theoretic security remains valid against future algorithmic breakthroughs, including quantum computers. Computational security depends on assumptions that quantum algorithms may undermine; see [[Shor-Algorithm]] and [[Post-Quantum-Cryptography]].

Information-theoretic security is rare and expensive. Computational security is practical and ubiquitous.

| Aspect | Information-theoretic | Computational |
|---|---|---|
| Attacker power | Unlimited | Polynomial-time or bounded resources |
| Basis of proof | Probability and information theory | Hardness assumptions |
| Key length | At least message length | Short fixed length |
| Effect of quantum computers | None | Can break some assumptions |
| Practical use | Specialised, for example one-time pad | Nearly all deployed systems |

> [!note]+ Hybrid claims
>
> Some systems combine both kinds of reasoning. A scheme might use an information-theoretically secure component inside a computationally secure construction. The overall claim is still computational, but proofs may be cleaner. The one-time pad is the classic information-theoretic component.

## Limitations and evolving risk

Computational security is a moving target. Three factors can erode a claim over time.

Algorithmic progress can reduce the work of an attack. A scheme considered secure at 64 bits is now trivially breakable; the history of DES illustrates this; see [[History-and-Evolution-of-Cryptography]].

Hardware progress increases the resources available to attackers. Moore's law and specialised hardware such as GPUs and FPGAs have changed practical security levels; see [[Brute-Force-Attacks-Crypto]].

Quantum computing threatens specific assumptions. Shor's algorithm breaks factoring and discrete logarithms, while Grover's algorithm reduces symmetric search by a square root. Post-quantum schemes are designed under different assumptions; see [[ML-KEM]], [[ML-DSA]], and [[SLH-DSA]] in Module 3.

Because of this, standards are revised, algorithms are deprecated, and security claims are date-stamped. A note that says a scheme is secure must say when that was checked; see [[Cryptographic-Standards-and-Recommendations]].

## Asymptotic and concrete viewpoints

Cryptography uses two styles of security statement, and understanding both prevents confusion.

The asymptotic style uses a security parameter and polynomial-time adversaries. It asks whether an attacker's advantage is negligible for all polynomials. This style is compact, supports clean proofs, and lets researchers compare constructions without choosing particular numbers. Its weakness is that it says nothing about whether 128 bits or 256 bits should be deployed.

The concrete style keeps actual numbers. It specifies time, queries, memory and success probability, and asks whether those are acceptable for a given application. Its weakness is that estimates of an attacker's resources are uncertain and change over time.

A well-written security claim often uses both: an asymptotic theorem to establish the structure of the guarantee, followed by a concrete parameter recommendation from a standard. See [[Cryptographic-Security-Levels]] for how bits of security are chosen.

The two views are linked through the security parameter. If an asymptotic proof says advantage is negligible in $\lambda$, then for any polynomial benchmark there exists a $\lambda_0$ beyond which the advantage is smaller than that benchmark. Choosing $\lambda$ at or above the practical security level bridges the gap; see [[Computational-Complexity-in-Cryptography]].

## What a computational assumption really claims

It is worth unpacking what is meant when a problem is called hard.

Factoring a composite number is easy to verify: multiply the factors and check. It is believed hard to find the factors for a randomly chosen 2048-bit or 3072-bit number. No proof of hardness exists. Confidence comes from the failure of many mathematicians to find an efficient classical algorithm; see [[Introduction-to-RSA]].

Computing a discrete logarithm in a well-chosen group is similarly believed hard; see [[Discrete-Logarithm-Problem]]. Elliptic-curve groups give the same believed strength with much shorter keys because the best known attacks are generic; see [[ECDLP]].

Lattice problems underlying ML-KEM and ML-DSA are believed hard even against quantum attackers, but they are younger assumptions than factoring and require careful parameter selection; see [[Lattice-Based-Cryptography]], [[ML-KEM]], and [[ML-DSA]].

A hardness assumption is a statement about average instances of a problem, not worst-case instances. Some schemes can be proved secure based on worst-case hardness of a lattice problem through a reduction, which is a stronger guarantee; see [[Post-Quantum-Cryptography]].

> [!important]+ Assumptions are not facts
>
> A scheme resting on an assumption is secure only while the assumption holds. Standards bodies choose algorithms after decades of analysis and publish parameter sets that reflect the current state of knowledge; see [[Cryptographic-Standards-and-Recommendations]].

## Computational security in protocols

Security proofs usually cover a scheme in isolation. A protocol combines several schemes, and its security depends on how they are composed; see [[Cryptographic-Schemes]] and [[Introduction-to-Cryptographic-Protocols]].

Composition is not automatic. A scheme secure against chosen-plaintext attackers can be deployed in a way that creates a chosen-ciphertext oracle through error messages; see [[Chosen-Ciphertext-Attacks]]. A signature scheme secure in isolation can be applied to the wrong transcript field, allowing cross-protocol replay; see [[Cross-Protocol-Attacks]].

Protocol proofs therefore use additional tools. Transcript hashing binds messages together. Domain separation with labels keeps derived keys independent; see [[Key-Derivation-Functions]]. Fresh nonces prevent replay; see [[Nonces-and-Challenges]]. Formal analysis tools can model these interactions and search for attacks; see [[Formal-Protocol-Analysis]].

The practical lesson is that computational security at the primitive level is necessary but not sufficient. A system's overall security is the weakest combination of assumption, scheme, composition and implementation.

## Misconceptions

"Computational security means probably secure." It means secure under a precisely stated model and assumption, with a quantified advantage. The probability statement is about the attacker's success, not about the truth of the assumption.

"A 256-bit key always means 256 bits of computational security." Only if the algorithm supports it and no better attack exists. Elliptic-curve keys are much shorter for the same level; see [[Cryptographic-Security-Levels]].

"Quantum computers break computationally secure schemes." They break specific assumptions. Symmetric algorithms survive with larger keys, and post-quantum schemes use different assumptions; see [[Post-Quantum-Cryptography]].

"A proof means an implementation is safe." Proofs cover the abstract scheme. Timing leaks, nonce reuse and weak randomness are outside the proof; see [[Side-Channel-Attacks]] and [[Weak-Random-Number-Generation]].

## Summary

Computational security defines security as negligible attacker advantage under bounded resources and explicit hardness assumptions. It uses a security parameter, negligible functions and reductions, and is expressed concretely in time, queries and success probability. It underpins all practical cryptography but depends on unproved assumptions, implementation correctness and the continued hardness of the chosen problem. Unlike information-theoretic security, it can be affected by algorithmic and quantum advances.

The next note, [[Information-Theoretic-Security]], presents the unconditional alternative and explains why it is rarely practical.

## References

- [New Directions in Cryptography](https://doi.org/10.1109/TIT.1976.1055638) — W. Diffie and M. Hellman, IEEE Transactions on Information Theory 22(6), 1976. Accessed 2026-11-24.
- [Communication Theory of Secrecy Systems](https://doi.org/10.1002/j.1538-7305.1949.tb03624.x) — C. E. Shannon, Bell System Technical Journal 28(4), 1949. Accessed 2026-11-24.
- [Theory and Applications of Trapdoor Functions](https://doi.org/10.1109/SFCS.1982.8) — A. C. Yao, IEEE Symposium on Foundations of Computer Science, 1982. Accessed 2026-11-24.
- [How to Play any Mental Game](https://doi.org/10.1145/22145.22198) — S. Goldwasser, S. Micali and C. Rackoff, STOC 1987. Accessed 2026-11-24.
- [Introduction to Modern Cryptography](https://web.cs.ucdavis.edu/~rogaway/classes/227/spring05/book/main.pdf) — Bellare and Rogaway, lecture-note draft, 2005. Accessed 2026-11-24.
- [NIST SP 800-57 Part 1 Revision 5: Recommendation for Key Management](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-57pt1r5.pdf) — National Institute of Standards and Technology, 2020. Accessed 2026-11-24.
