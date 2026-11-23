---
title: Probability Fundamentals
aliases:
  - Probability Theory Basics
  - Elementary Probability
tags:
  - cryptography
  - mathematics
  - probability
type: math
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Probability Fundamentals

> [!info]+ Key idea
>
> Probability assigns a number between 0 and 1 to each possible outcome of a random experiment. Cryptography uses it to measure the success chance of a brute-force search, the false-accept rate of a primality test, and the likelihood that two hash inputs collide.

## 1. Experiments, sample spaces, and events

A random experiment is a process whose outcome cannot be predicted with certainty but whose set of possible outcomes is known. The sample space $\Omega$ is the set of all possible outcomes, and an event $E$ is a subset of $\Omega$. For a single coin flip, $\Omega = \{\text{heads}, \text{tails}\}$; for two flips, $\Omega = \{HH, HT, TH, TT\}$, where H and T denote heads and tails and the order of the letters records the first and second flip.

A probability measure $P$ assigns a real number $P(E)$ to each event, read as "the probability of $E$", and satisfies the Kolmogorov axioms:

- Non-negativity: $P(E) \ge 0$ for every event $E$.
- Normalisation: $P(\Omega) = 1$, meaning some outcome must occur.
- Additivity: for pairwise disjoint events $E_1, E_2, \ldots$, meaning $E_i \cap E_j = \varnothing$ for $i \ne j$,

\[ P\left(\bigcup_{i} E_i\right) = \sum_{i} P(E_i) \]

where $\Omega$ is the sample space, $E_i$ are disjoint events, $\varnothing$ is the empty set, the union denotes the event that at least one $E_i$ occurs, and the sum adds their probabilities.

From these axioms follow $P(\varnothing) = 0$, the complement rule $P(E^{c}) = 1 - P(E)$ where $E^{c}$ is the set of outcomes not in $E$, and the addition rule

\[ P(A \cup B) = P(A) + P(B) - P(A \cap B) \]

where $A$ and $B$ are events, $A \cup B$ means at least one occurs, and $A \cap B$ means both occur. The subtraction corrects for double-counting outcomes in both events.

## 2. Three interpretations of probability

The classical interpretation, developed in the seventeenth century by Pascal, Fermat, and Laplace, applies when all outcomes are equally likely. Then

\[ P(E) = \frac{\text{number of outcomes in } E}{\text{number of outcomes in } \Omega} \]

where $E$ is the event and $\Omega$ is the finite sample space. This is the interpretation used for dice, cards, and uniformly random keys.

The frequentist interpretation defines probability as the long-run relative frequency of an event in repeated independent trials. It is useful for measuring hardware randomness and for justifying statistical tests such as those in NIST SP 800-22.

The subjective or Bayesian interpretation treats probability as a degree of belief updated with evidence; see [[Conditional-Probability]]. Cryptographic security arguments often use a hybrid: a uniform distribution over keys is assumed, and an adversary's success probability is bounded under that assumption.

## 3. Counting equally likely outcomes

When outcomes are equally likely, probability reduces to counting. Three counting rules cover most cryptographic cases.

- The product rule: if one choice has $a$ options and a second independent choice has $b$ options, there are $ab$ combined outcomes.
- Permutations: the number of ordered arrangements of $r$ distinct items chosen from $n$ is $n!/(n-r)!$, where $n!$ is the factorial of $n$.
- Combinations: the number of unordered selections of $r$ items from $n$ is

\[ \binom{n}{r} = \frac{n!}{r!\,(n-r)!} \]

where $n$ is the total number of items, $r$ is the number selected, and $n!$ is the product of all positive integers up to $n$.

Worked example: a fair coin flipped three times has $2^{3} = 8$ equally likely outcomes. The probability of exactly two heads is the number of outcomes with two heads divided by 8. There are $\binom{3}{2} = 3$ such outcomes, namely HHT, HTH, and THH, so the probability is $3/8 = 0.375$.

Worked example: a six-sided die rolled twice has $6 \times 6 = 36$ outcomes. The probability that the two rolls sum to 7 is the count of pairs $(1,6)$, $(2,5)$, $(3,4)$, $(4,3)$, $(5,2)$, and $(6,1)$, which is 6, so $P = 6/36 = 1/6$.

Worked example: a random 8-bit key is chosen uniformly. The sample space has $2^{8} = 256$ elements. The probability that an attacker guesses it on the first try without information is $1/256$. If $n = 128$, the probability is $2^{-128}$, which is about $2.9 \times 10^{-39}$. This illustrates why key length is measured in bits: each additional bit doubles the size of the sample space and halves the guessing probability.

## 4. Independence and mutual exclusivity

Two events $A$ and $B$ are independent if

\[ P(A \cap B) = P(A)\,P(B) \]

where $A$ and $B$ are events and $P(A \cap B)$ is the probability that both occur. Independence means knowing that one event occurred does not change the probability of the other; see [[Conditional-Probability]].

Two events are mutually exclusive if $A \cap B = \varnothing$, meaning they cannot both occur. Independence and mutual exclusivity are different and, for events of positive probability, incompatible: if two events are mutually exclusive, then $P(A \cap B) = 0$, which cannot equal $P(A)P(B) > 0$.

Worked example: rolling a die, let $A$ be "the result is even" with $P(A) = 3/6 = 1/2$, and let $B$ be "the result is greater than 4" with $P(B) = 2/6 = 1/3$. The intersection is the outcome 6, so $P(A \cap B) = 1/6$. Since $P(A)P(B) = (1/2)(1/3) = 1/6$, the events are independent. Now let $C$ be "the result is odd". Then $A$ and $C$ are mutually exclusive, with $P(A \cap C) = 0$, and they are not independent.

Worked example with coin flips: the outcomes of separate fair coin flips are independent. The probability of three heads in a row is $(1/2)^{3} = 1/8$, obtained by the product rule. This independence is what makes a one-time pad secure when its key bits are truly random: each key bit masks one plaintext bit independently.

## 5. Random variables and expectation in brief

A random variable $X$ is a function from the sample space to a set of numbers; it is developed fully in [[Random-Variables]]. If $X$ takes finitely many values $x_1, \ldots, x_k$ with probabilities $p_1, \ldots, p_k$, its expectation is

\[ \mathbb{E}[X] = \sum_{i=1}^{k} x_i \, p_i \]

where $x_i$ is a possible value, $p_i = P(X = x_i)$ is its probability, and the probabilities sum to 1. Expectation is a weighted average and need not be a possible value of $X$.

Worked example: for a fair die, $\mathbb{E}[X] = (1+2+3+4+5+6)/6 = 21/6 = 3.5$. For the number of heads in three fair flips, the possible values are 0, 1, 2, 3 with probabilities 1/8, 3/8, 3/8, 1/8, giving expectation $0 \cdot 1/8 + 1 \cdot 3/8 + 2 \cdot 3/8 + 3 \cdot 1/8 = 12/8 = 1.5$.

Expected running time matters in cryptanalysis. For a uniform $n$-bit key, the number of guesses needed to find the key by exhaustive search has expectation roughly $2^{n-1}$ when guesses are made without repetition, which is why doubling the key length squares the expected work.

The diagram below relates the core events and rules.

```mermaid
flowchart TD
    O["Sample space of all outcomes"] --> A["Event A as a subset"]
    O --> B["Event B as a subset"]
    A --> U["Union means A or B"]
    B --> U
    A --> I["Intersection means A and B"]
    B --> I
    I --> IND["If P of intersection equals product then independent"]
    A --> COMP["Complement means not A"]
    COMP --> RULE["Probability of complement equals one minus probability of A"]
```

The diagram is a reminder that union, intersection, and complement are set operations; probability then assigns numbers to those sets. Confusing the logical words "or" and "and" with arithmetic addition and multiplication is a frequent source of wrong answers.

## 6. Finite sets, modular arithmetic, and uniform sampling

There is a useful connection between this note and the earlier arithmetic notes. Choosing a uniformly random element of $\mathbb{Z}_{n}$ means choosing one of the $n$ residue classes with probability $1/n$ each. Under [[Modular-Arithmetic]], the integers collapse into $n$ classes; under probability, we assign equal weight to each class. The two structures combine whenever a protocol samples a random exponent, a random salt, or a random polynomial coefficient from a finite ring or field.

Ordinary integer arithmetic versus modular arithmetic becomes relevant to probability in a subtle way. Sampling an integer uniformly from an unbounded range is impossible, so every real random sampler works in a finite set and then maps it into the desired structure. Reducing a uniformly random integer modulo $n$ gives a uniform residue only when the original range is an exact multiple of $n$; otherwise some residues are slightly more likely, a bias called modulo bias. Secure implementations reject samples above the largest multiple of $n$ in the range rather than reducing them; this is one of the reasons [[Secure-Random-Number-Generation]] uses rejection sampling.

## 7. Cryptographic algorithms that use probability

- RSA and ECDSA use probabilistic primality tests whose error bound is expressed as $4^{-t}$ after $t$ rounds.
- AES and other block ciphers are analysed statistically, with differential and linear probabilities measuring how likely a characteristic is to hold.
- Hash functions rely on the birthday bound: for an $\ell$-bit digest, a collision is likely after roughly $2^{\ell/2}$ evaluations.
- One-time pad security is stated as an equality of probabilities: the ciphertext distribution is independent of the plaintext when the key is uniform and used once.
- GCM and other AEAD modes rely on universal hashing, where the probability that a wrong tag verifies is bounded by a small function of the tag length and message length.
- Side-channel analysis uses statistical tests to distinguish key-dependent behaviour from noise.
- Randomness testing suites such as NIST SP 800-22 use hypothesis tests to detect biased generators.

## 8. Python implementation

The script computes exact probabilities with the `fractions` module and simulates coin flips and birthday collisions with the `secrets` module for secure randomness.

```python
# Educational probability demonstrations

from fractions import Fraction
from math import comb
from secrets import randbelow

def probability_exact_heads(flips: int, heads: int) -> Fraction:
    """Return the exact probability of heads successes in flips fair coin flips."""
    if not 0 <= heads <= flips:
        raise ValueError("Impossible count of heads")
    return Fraction(comb(flips, heads), 2 ** flips)

def simulate_heads(flips: int, trials: int) -> float:
    """Estimate the average number of heads using secure randomness."""
    total = 0
    for _ in range(trials):
        total += sum(randbelow(2) for _ in range(flips))
    return total / trials

def birthday_collision_probability(items: int, space: int) -> float:
    """Approximate the probability of a collision among items drawn from space."""
    if items > space:
        return 1.0
    no_collision = 1.0
    for i in range(items):
        no_collision *= (space - i) / space
    return 1.0 - no_collision

print(probability_exact_heads(3, 2))          # 3/8
print(float(probability_exact_heads(3, 2)))   # 0.375
print(round(simulate_heads(3, 100000), 3))    # about 1.5
print(round(birthday_collision_probability(23, 365), 4))  # about 0.5073
```

The function `probability_exact_heads` uses $\binom{n}{k}$ divided by $2^{n}$, matching the worked example. The birthday function multiplies the probabilities that each new item avoids all previous ones, which is exact for a uniform finite space up to floating-point rounding. Dependencies are Python 3.11 standard library only and no installation is required. The exact outputs `3/8` and `0.375` and the birthday value about `0.5073` were verified; the simulated mean is random and will vary around 1.5, so it is not a fixed test vector. The simulation uses `secrets` rather than `random` because secure randomness is the subject of this series. No statistical quality testing of the generator was performed.

## 9. Common mathematical mistakes

- Adding probabilities of overlapping events without subtracting the intersection. Use the addition rule from Section 1.
- Confusing independence with mutual exclusivity. Mutually exclusive events of positive probability cannot be independent.
- Assuming equally likely outcomes without justification. Real coins, dice, and generators can be biased; the classical formula requires uniformity.
- Forgetting that the probabilities of all disjoint outcomes covering the sample space must sum to 1. This is a useful arithmetic check.
- Treating the complement rule as applying to any subset rather than to the complement relative to the stated sample space.
- Applying reduction modulo $n$ to a random integer without checking for modulo bias, which slightly favours small residues.
- Confusing the probability of a specific 128-bit key with the probability of guessing any key after many tries. The latter grows with the number of attempts and is governed by the birthday-style calculation.
- Reporting floating-point results as exact. Use rational arithmetic for small combinatorial probabilities.

## 10. Inclusion-exclusion and a second worked example

The addition rule extends to more than two events through inclusion-exclusion. For three events $A$, $B$, and $C$,

\[ P(A \cup B \cup C) = P(A)+P(B)+P(C) - P(A\cap B) - P(A\cap C) - P(B\cap C) + P(A\cap B\cap C) \]

where the pairwise intersections are subtracted because they were counted twice and the triple intersection is added back because it was subtracted too many times. The pattern alternates signs for any number of events.

Worked example: in a uniformly random 8-bit string, let $A$ be "the first bit is 1", $B$ be "the second bit is 1", and $C$ be "the third bit is 1". Each event has probability $1/2$, each pairwise intersection has probability $1/4$, and the triple intersection has probability $1/8$. Inclusion-exclusion gives $3/2 - 3/4 + 1/8 = 7/8$. The complement event, that all three bits are 0, has probability $1/8$, so the answer $1 - 1/8 = 7/8$ is confirmed. This is a standard trick: when a direct count is awkward, count the complement.

Worked example with a finite ring: choose $x$ uniformly from $\mathbb{Z}_{12}$ and let $A$ be "x is even" and $B$ be "x is divisible by 3". There are 6 even residues and 4 residues divisible by 3, so $P(A) = 1/2$ and $P(B) = 1/3$. The intersection consists of residues divisible by 6, namely 0 and 6, so $P(A\cap B) = 2/12 = 1/6$. Since $(1/2)(1/3) = 1/6$, the events are independent. Now repeat with $\mathbb{Z}_{10}$: $P(A) = 1/2$ and $P(B) = 1/5$, while the intersection is just 0 with probability $1/10$, again equal to the product. In both cases divisibility by coprime factors behaves independently under a uniform choice, a fact that underlies the Chinese remainder argument in [[Chinese-Remainder-Theorem]].

A related caution: if the distribution is not uniform, these independence relations can fail even though the divisibility conditions are unchanged. Cryptographic protocols that sample exponents or salts implicitly rely on uniformity, and a biased sampler breaks the counting arguments used throughout security proofs.

## 11. Where to go next

[[Conditional-Probability]] introduces dependence and Bayes' theorem, [[Random-Variables]] formalises distributions and expectation, and [[Entropy]] measures uncertainty in bits. [[Information-Theory-Basics]] connects these ideas to one-time pad security and key strength.

## References

- [Handbook of Applied Cryptography, Chapter 2](https://cacr.uwaterloo.ca/hac/) — Menezes, A. J., van Oorschot, P. C., and Vanstone, S. A., CRC Press, 1996. Accessed 2026-11-24.
- [Probability and Computing: Randomized Algorithms and Probabilistic Analysis](https://www.cambridge.org/) — Mitzenmacher, M. and Upfal, E., Cambridge University Press, 2nd edition, 2017. Accessed 2026-11-24.
- [Discrete Mathematics and Its Applications, Chapter 8](https://www.mheducation.com/) — Rosen, K. H., McGraw-Hill, 8th edition, 2019. Accessed 2026-11-24.
- [NIST SP 800-90A Revision 1: Recommendation for Random Number Generation Using Deterministic Random Bit Generators](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-90Ar1.pdf) — NIST, 2015. Accessed 2026-11-24.
- [RFC 4086: Randomness Requirements for Security](https://www.rfc-editor.org/rfc/rfc4086) — IETF, 2005. Accessed 2026-11-24.
- [Python 3 documentation: secrets and fractions](https://docs.python.org/3/library/secrets.html) — Python Software Foundation, current. Accessed 2026-11-24.
