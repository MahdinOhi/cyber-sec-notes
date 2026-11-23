---
title: Conditional Probability
aliases:
  - Bayes' Theorem
  - Conditional Distributions
tags:
  - cryptography
  - mathematics
  - probability
type: math
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Conditional Probability

> [!info]+ Key idea
>
> Conditional probability measures how the likelihood of an event changes when we learn that another event has occurred. Bayes' theorem turns this idea into a formula for updating beliefs from evidence, which is how cryptanalysts reason about leaked information and how probabilistic primality tests are interpreted.

## 1. Definition

If $B$ is an event with $P(B) > 0$, the conditional probability of $A$ given $B$ is

\[ P(A \mid B) = \frac{P(A \cap B)}{P(B)} \]

where $A$ and $B$ are events in the same sample space, $A \cap B$ is the event that both occur, $P(B)$ is the probability of the conditioning event, and $P(A \mid B)$ is read as "the probability of $A$ given $B$". The definition restricts attention to outcomes where $B$ happened, then asks what fraction of those also satisfy $A$.

Worked example: roll a fair six-sided die. Let $B$ be "the result is even", so $B = \{2,4,6\}$ and $P(B) = 1/2$. Let $A$ be "the result is greater than 3", so $A = \{4,5,6\}$. The intersection is $\{4,6\}$, so $P(A \cap B) = 2/6 = 1/3$. Therefore $P(A \mid B) = (1/3)/(1/2) = 2/3$. Before learning the result was even, the probability of greater than 3 was $1/2$; after learning it, the probability rises to $2/3$.

If $A$ and $B$ are independent, then $P(A \cap B) = P(A)P(B)$, so $P(A \mid B) = P(A)$; learning $B$ changes nothing. This is the formal statement of independence introduced in [[Probability-Fundamentals]].

## 2. The multiplication rule and chains

Rearranging the definition gives the multiplication rule:

\[ P(A \cap B) = P(A \mid B)\,P(B) = P(B \mid A)\,P(A) \]

where all terms are defined as above. For a sequence of events $A_1, A_2, \ldots, A_k$, the chain rule generalises this to

\[ P(A_1 \cap A_2 \cap \cdots \cap A_k) = \prod_{i=1}^{k} P(A_i \mid A_1 \cap \cdots \cap A_{i-1}) \]

where each factor is the probability of the next event given all earlier ones, and the product multiplies the $k$ factors. When the events are independent, every conditional reduces to the unconditional probability and the chain rule collapses to the product rule.

Worked example: draw two cards without replacement from a standard 52-card deck. The probability that the first is an ace is $4/52$. Given that the first was an ace, the probability that the second is also an ace is $3/51$, because one ace has been removed. By the chain rule, the probability of both being aces is $(4/52)(3/51) = 12/2652 = 1/221$, about 0.00452. Without replacement creates dependence, so the second factor is not $4/52$.

This is the same structure as nonce reuse in a stream cipher: after one key or nonce is reused, later events are no longer independent, and a single observation can reveal relationships among many messages.

## 3. Law of total probability

Let $B_1, B_2, \ldots, B_k$ be a partition of the sample space, meaning the events are disjoint and their union is the whole sample space. Then for any event $A$:

\[ P(A) = \sum_{i=1}^{k} P(A \mid B_i)\,P(B_i) \]

where $B_i$ are the partitioning events, $P(B_i)$ are their probabilities summing to 1, and $P(A \mid B_i)$ is the probability of $A$ within each part. This is useful when $A$ is easier to compute inside each part than overall.

Worked example: a laboratory has two generators, G1 and G2. Generator G1 is used with probability 0.7 and produces a weak bit with probability 0.01, while G2 is used with probability 0.3 and produces a weak bit with probability 0.04. The overall probability of a weak bit is $0.01 \cdot 0.7 + 0.04 \cdot 0.3 = 0.007 + 0.012 = 0.019$. The total probability is a weighted average of the conditional probabilities.

## 4. Bayes' theorem

Starting from the two expressions for $P(A \cap B)$ in the multiplication rule and equating them gives

\[ P(A \mid B) = \frac{P(B \mid A)\,P(A)}{P(B)} \]

where $P(A)$ is the prior probability of $A$ before seeing evidence $B$, $P(B \mid A)$ is the likelihood of the evidence assuming $A$ is true, $P(B)$ is the total probability of the evidence, and $P(A \mid B)$ is the posterior probability after seeing the evidence. Using the law of total probability to expand the denominator gives the common binary form

\[ P(A \mid B) = \frac{P(B \mid A)\,P(A)}{P(B \mid A)\,P(A) + P(B \mid A^{c})\,P(A^{c})} \]

where $A^{c}$ denotes the complement of $A$, meaning $A$ does not occur, and the denominator sums the two ways the evidence $B$ can arise.

The diagram below shows how prior and likelihood combine into a posterior.

```mermaid
flowchart TD
    PRIOR["Prior probability P of hypothesis A"] --> LIK["Multiply by likelihood of evidence given A"]
    ALT["Prior probability of not A"] --> LIK2["Multiply by likelihood of evidence given not A"]
    LIK --> SUM["Normalise by the total probability of the evidence"]
    LIK2 --> SUM
    SUM --> POST["Posterior probability P of A given evidence"]
```

Normalisation matters: the posterior must lie between 0 and 1 and the posterior probabilities of a hypothesis and its complement must sum to 1.

## 5. Worked example: interpreting a primality test

Suppose a candidate integer is drawn from a pool where 1 in 100 candidates is actually prime, so the prior probability $P(\text{prime}) = 0.01$ and $P(\text{composite}) = 0.99$. A probabilistic primality test never rejects a prime and accepts a composite with probability $0.01$, so $P(\text{pass} \mid \text{composite}) = 0.01$ and $P(\text{pass} \mid \text{prime}) = 1$.

Applying Bayes' theorem, the probability that a candidate is prime given that it passed is

\[ P(\text{prime} \mid \text{pass}) = \frac{1 \cdot 0.01}{1 \cdot 0.01 + 0.01 \cdot 0.99} = \frac{0.01}{0.01 + 0.0099} = \frac{0.01}{0.0199} \approx 0.503 \]

So after one pass the candidate is prime with probability only about 50 percent, because composites are much more common in the pool. This is the base-rate fallacy: a test with a low false-positive rate can still produce mostly false positives when the condition is rare.

If the test is run independently twice with fresh random bases, the false-positive probability for a composite becomes $0.01^{2} = 0.0001$, and the posterior becomes $0.01 / (0.01 + 0.0001 \cdot 0.99) \approx 0.990$. Repeating independent rounds is what makes probabilistic primality testing reliable in practice; see [[Prime-Numbers]] and [[Fermats-Little-Theorem]].

## 6. Worked example: conditional probability in attack reasoning

Suppose an implementation leaks one bit about a 128-bit key with probability 0.6, meaning with probability 0.6 the observed bit equals the true key bit and with probability 0.4 it is noise. Before the leak, each key is equally likely, so the prior probability of any particular key is $2^{-128}$. After observing a specific leaked bit, keys whose corresponding bit matches are more likely than those whose bit does not.

Formally, let $K$ be the event that a particular key is correct and $L$ the observed leak. Then $P(L \mid K) = 0.6$ and $P(L \mid K^{c}) = 0.4 + 0.6/(2^{128}-1)$ approximately, because a wrong key agrees with the observed bit by chance for about half the remaining keys. Bayes' theorem updates the posterior, but because the prior is so tiny, a single noisy bit does not make any single key likely. An attacker needs many independent leaks to reduce the keyspace enough for search. This calculation is the mathematical basis for why side-channel attacks accumulate many traces rather than relying on one observation.

A cleaner cryptographic use is the one-time pad. Let $M$ be a plaintext random variable and $C = M \oplus K$ the ciphertext, where $K$ is a uniform key independent of $M$. Then for every $m$ and $c$,

\[ P(M = m \mid C = c) = P(M = m) \]

where $M$ is the plaintext variable, $C$ is the ciphertext variable, $m$ and $c$ are specific values, and the equality says the ciphertext gives no information about the plaintext. This is the definition of perfect secrecy developed in [[Information-Theory-Basics]] and [[Entropy]], and it is proved using conditional probability.

## 7. Ordinary arithmetic versus probabilistic reasoning over finite sets

Conditional probability is not a form of modular arithmetic, but the two meet when the sample space is a finite ring such as $\mathbb{Z}_{n}$. Uniform sampling over $\mathbb{Z}_{n}$ assigns probability $1/n$ to each residue class, and conditioning on an event such as "the residue is invertible" restricts the sample space to the $\phi(n)$ units, after which each unit has probability $1/\phi(n)$. This is the probabilistic version of the transition from $\mathbb{Z}_{n}$ to $\mathbb{Z}_{n}^{*}$ described in [[Eulers-Totient-Function]].

The contrast with ordinary integer arithmetic is that probabilities are real numbers in $[0,1]$ and do not obey modular wraparound. Adding probabilities uses ordinary addition, and subtracting from 1 uses ordinary subtraction; reducing a probability modulo $n$ would be meaningless. A common implementation error is to treat a probability or a count of outcomes as if it were a key value to be reduced modulo a prime, which destroys the interpretation.

## 8. Python implementation

The script computes the worked examples with exact fractions where possible and a stable join approximation for the birthday calculation.

```python
# Educational conditional probability calculations

from fractions import Fraction

def bayes(prior: Fraction, true_positive: Fraction, false_positive: Fraction) -> Fraction:
    """Return the posterior probability of a hypothesis given a positive test."""
    numerator = true_positive * prior
    denominator = numerator + false_positive * (1 - prior)
    if denominator == 0:
        raise ValueError("Evidence has zero probability")
    return numerator / denominator

def monty_switch_win_probability() -> Fraction:
    """Return the exact win probability when switching in the three-door puzzle."""
    return Fraction(2, 3)

prior = Fraction(1, 100)
single = bayes(prior, Fraction(1), Fraction(1, 100))
double = bayes(prior, Fraction(1), Fraction(1, 100) ** 2)

print(single, float(single))      # 100/199 and about 0.5025
print(double, float(double))      # about 0.9901
print(monty_switch_win_probability())

# Verify the one-time pad conditional equality by exhaustive enumeration for two bits
from itertools import product
messages = list(product([0, 1], repeat=2))
keys = messages
count_matching = 0
count_c_zero_matching = 0
for m in messages:
    for k in keys:
        c = tuple(a ^ b for a, b in zip(m, k))
        if c == (0, 0) and m == (1, 0):
            count_c_zero_matching += 1
print(count_c_zero_matching, len(keys))
```

The `bayes` helper takes exact rational inputs and returns the posterior. The one-time pad check counts how many keys produce ciphertext `(0,0)` for a fixed plaintext `(1,0)`; since XOR with a uniform key is a bijection, exactly one key does so for each plaintext, so the likelihood is the same for every plaintext and learning the ciphertext does not favour any plaintext. Dependencies are Python 3.11 standard library only and no installation is required. The exact values `100/199` and the double-test posterior about `0.9901` were verified by the formula; `100/199` is approximately 0.5025, so the prose rounds it to about 0.503. The final print should be `1 4`. No simulation randomness is used in these exact computations.

## 9. Common mathematical mistakes

- Reversing the conditional, such as using $P(B \mid A)$ when $P(A \mid B)$ is required. These are different quantities and Bayes' theorem exists precisely to convert between them.
- Ignoring the prior. A highly accurate test can still give a low posterior when the hypothesis is rare, as the primality example shows.
- Treating repeated tests as independent when they reuse the same randomness or the same random bases. Independence must be justified by the construction.
- Conditioning on an event of probability zero, which makes the definition undefined.
- Assuming $P(A \mid B) = P(B \mid A)$ in symmetric-looking problems. Only special cases satisfy this.
- Forgetting to renormalise after restricting the sample space. Conditional probabilities over the new space must again sum to 1.
- Applying the one-time pad secrecy argument with a reused key. The independence of $K$ from $M$ fails after reuse, and the conditional equality no longer holds.

## 10. A classification example and conditional independence

Worked example: a simple filter. Suppose an event of interest, such as a malformed packet carrying an exploit, occurs with prior probability 0.001 in a traffic stream. A detector fires on a malicious packet with probability 0.99 and fires on a benign packet with probability 0.05. The posterior probability that a packet is malicious given that the detector fired is

\[ \frac{0.99 \cdot 0.001}{0.99\cdot 0.001 + 0.05 \cdot 0.999} = \frac{0.00099}{0.00099 + 0.04995} \approx 0.0194 \]

so only about 1.9 percent of alarms are true positives. The detector has a high true-positive rate, but the low prior dominates. Repeating with a second independent detector that also has rates 0.99 and 0.05 raises the posterior to about 0.282; a third raises it to about 0.886. This is why security systems combine signals and why a single alert should not be treated as proof. The calculation is identical in structure to the primality example earlier in the note.

Conditional independence. Events $A$ and $B$ are conditionally independent given $C$ if

\[ P(A \cap B \mid C) = P(A \mid C)\,P(B \mid C) \]

where $A$, $B$, and $C$ are events and $P(C)>0$. Conditional independence does not imply ordinary independence, and ordinary independence does not imply conditional independence. A classic illustration: let two independent fair bits determine a third bit that is their XOR. Knowing the third bit makes the first two dependent in a precise way, even though they were independent before conditioning. XOR-based secret sharing relies on exactly this phenomenon: two shares are individually independent of the secret, but together determine it completely.

This distinction matters in cryptanalysis. Two side-channel measurements may be independent when conditioned on the correct key hypothesis but correlated under a wrong hypothesis, which is how statistical distinguishers are built. Assuming unconditional independence where only conditional independence holds is a common error in security arguments, and it can turn a small theoretical failure probability into a practical break. Always specify what is being conditioned on before quoting an independence assumption.

In a stream of a million packets, the expected number of true alarms is about one thousand while false alarms number in the tens of thousands, which is why high-volume systems set thresholds that reflect the base rate, not just the detector's accuracy. The same reasoning applies to intrusion alerts and to false-accept rates in biometric authentication, where a match probability that sounds small can still produce many false matches in a large population.

## 11. Where to go next

[[Random-Variables]] formalises conditional distributions, [[Entropy]] measures uncertainty and conditional entropy, and [[Information-Theory-Basics]] states perfect secrecy in terms of mutual information. [[Prime-Numbers]] applies repeated independent tests in practice.

## References

- [Handbook of Applied Cryptography, Chapter 2](https://cacr.uwaterloo.ca/hac/) — Menezes, A. J., van Oorschot, P. C., and Vanstone, S. A., CRC Press, 1996. Accessed 2026-11-24.
- [Probability and Computing: Randomized Algorithms and Probabilistic Analysis](https://www.cambridge.org/) — Mitzenmacher, M. and Upfal, E., Cambridge University Press, 2nd edition, 2017. Accessed 2026-11-24.
- [Elements of Information Theory, Chapter 1 and Chapter 2](https://www.wiley.com/) — Cover, T. M. and Thomas, J. A., Wiley-Interscience, 2nd edition, 2006. Accessed 2026-11-24.
- [NIST SP 800-90A Revision 1: Recommendation for Random Number Generation Using Deterministic Random Bit Generators](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-90Ar1.pdf) — NIST, 2015. Accessed 2026-11-24.
- [RFC 4086: Randomness Requirements for Security](https://www.rfc-editor.org/rfc/rfc4086) — IETF, 2005. Accessed 2026-11-24.
- [Python 3 documentation: fractions and itertools](https://docs.python.org/3/library/fractions.html) — Python Software Foundation, current. Accessed 2026-11-24.
