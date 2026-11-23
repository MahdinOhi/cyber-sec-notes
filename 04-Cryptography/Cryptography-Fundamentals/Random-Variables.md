---
title: Random Variables
aliases:
  - Discrete Random Variables
  - Probability Distributions
tags:
  - cryptography
  - mathematics
  - probability
  - statistics
type: math
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Random Variables

> [!info]+ Key idea
>
> A random variable maps outcomes of a random experiment to numbers so that we can compute averages, spreads, and tail probabilities. Cryptographic keys and nonces are modelled as uniform random variables over finite sets, and attack success is modelled with binomial, geometric, and hypergeometric distributions.

## 1. Definition

A random variable $X$ is a function from a sample space $\Omega$ to a set of values, usually numbers. It is neither random nor a variable in the algebraic sense: it is a deterministic mapping whose value depends on a random outcome. For a coin flip, define $X(\text{heads}) = 1$ and $X(\text{tails}) = 0$; then $X$ counts the number of heads in one flip.

A discrete random variable takes values in a finite or countably infinite set. Its probability mass function, written $p_X(x)$ or $P(X = x)$, assigns a probability to each possible value $x$ and satisfies

\[ \sum_{x} p_X(x) = 1 \quad \text{and} \quad p_X(x) \ge 0 \]

where the sum runs over all values the variable can take, $p_X(x)$ is the probability that $X$ equals $x$, and the two conditions generalise the probability axioms from [[Probability-Fundamentals]].

The cumulative distribution function is

\[ F_X(x) = P(X \le x) \]

where $F_X(x)$ is the probability that the random variable takes a value at most $x$. For a discrete variable, $F_X$ is a step function that jumps at each attainable value.

A continuous random variable takes values in an interval and is described by a probability density function $f_X$, with $P(a \le X \le b) = \int_a^b f_X(t)\,dt$. Most cryptography uses discrete variables because keys, nonces, and hash outputs are finite bit strings.

## 2. Expectation and variance

The expectation or mean of a discrete random variable is

\[ \mathbb{E}[X] = \sum_{x} x \, p_X(x) \]

where $x$ ranges over all attainable values and $p_X(x)$ is the probability mass at $x$. Expectation is linear, meaning $\mathbb{E}[aX + bY] = a\mathbb{E}[X] + b\mathbb{E}[Y]$ for constants $a$ and $b$ and random variables $X$ and $Y$, even when $X$ and $Y$ are not independent.

The variance measures spread:

\[ \operatorname{Var}(X) = \mathbb{E}\left[(X - \mathbb{E}[X])^{2}\right] = \mathbb{E}[X^{2}] - (\mathbb{E}[X])^{2} \]

where $\mathbb{E}[X]$ is the mean, $X - \mathbb{E}[X]$ is the deviation from the mean, and the second equality is a convenient computational form. The square root of the variance is the standard deviation, which has the same units as $X$.

Worked example: for a fair die, $p_X(k) = 1/6$ for $k = 1, \ldots, 6$. The expectation is $3.5$. Compute $\mathbb{E}[X^{2}] = (1+4+9+16+25+36)/6 = 91/6 \approx 15.167$. Then $\operatorname{Var}(X) = 91/6 - (3.5)^{2} = 15.167 - 12.25 = 2.917$, so the standard deviation is about 1.708.

Worked example with a biased bit: let $X = 1$ with probability $p$ and 0 otherwise. This is a Bernoulli random variable. Then $\mathbb{E}[X] = 1 \cdot p + 0 \cdot (1-p) = p$ and $\operatorname{Var}(X) = p(1-p)$. The variance is largest when $p = 1/2$, which is exactly the condition cryptographers want for a random bit generator.

## 3. Common discrete distributions

Uniform distribution on a set of size $n$: every value has probability $1/n$, the mean of the values depends on the set, and this is the model for a perfectly random $n$-bit key when the set is $\{0,1\}^{n}$.

Bernoulli distribution with parameter $p$: a single trial that succeeds with probability $p$; it models one output bit of a biased generator.

Binomial distribution with parameters $n$ and $p$: the number of successes in $n$ independent Bernoulli trials. Its probability mass function is

\[ P(Y = k) = \binom{n}{k} p^{k} (1-p)^{n-k} \]

where $n$ is the number of trials, $p$ is the success probability of each trial, $k$ is the observed number of successes, and $\binom{n}{k}$ counts the ways to choose which $k$ trials succeeded. The mean is $np$ and the variance is $np(1-p)$.

Geometric distribution with parameter $p$: the number of trials until the first success, with $P(T = k) = (1-p)^{k-1}p$ for $k = 1, 2, \ldots$ and mean $1/p$. It models the number of guesses until an attacker finds the right key when each guess has probability $p$ of success.

Hypergeometric distribution: the number of successes when sampling without replacement from a finite population. It models the birthday problem exactly, because selecting items from a set of possible hash outputs is sampling without replacement from the space of distinct outputs.

The diagram below groups these distributions by the experiment they describe.

```mermaid
flowchart TD
    R["Discrete random variables"] --> U["Uniform: one draw from a finite set"]
    R --> B["Bernoulli: one yes or no trial"]
    B --> BI["Binomial: count successes in n independent trials"]
    B --> G["Geometric: trials until the first success"]
    U --> H["Hypergeometric: draws without replacement"]
    U --> KEY["Uniform keys and nonces"]
    BI --> BIAS["Detecting biased generator output"]
    G --> SEARCH["Expected brute-force search length"]
    H --> BIRTH["Birthday collision calculations"]
```

The figure ties each distribution to a cryptographic use. The birthday calculation is also covered in [[Probability-Fundamentals]] and [[Entropy]], where the collision bound is expressed in bits.

## 4. Worked examples

Example one, binomial: suppose each bit of a generator is biased so that 1 occurs with probability 0.55. In a block of 8 bits, the probability of exactly 6 ones is

\[ P(Y=6) = \binom{8}{6} (0.55)^{6} (0.45)^{2} \]

where $\binom{8}{6} = 28$, $0.55^{6} \approx 0.02768$, and $0.45^{2} = 0.2025$, giving $P(Y=6) \approx 28 \cdot 0.02768 \cdot 0.2025 \approx 0.1569$. A generator that is only slightly biased per bit still produces visibly skewed block statistics, which is why randomness tests count patterns across many samples.

Example two, geometric: if each password guess succeeds with probability $2^{-40}$, the expected number of guesses until success is $2^{40}$, about 1.1 trillion. This is why password stretching, discussed in the hashing module, increases the cost per guess rather than changing the probability space.

Example three, uniform keys: let $K$ be uniformly distributed over the $2^{128}$ possible 128-bit keys, so $P(K = k) = 2^{-128}$ for every key $k$. If an attacker tries $t$ distinct keys, the probability of success is $t \cdot 2^{-128}$ by additivity of disjoint events. To reach a 50 percent success chance the attacker needs about $2^{127}$ trials, which is infeasible. The corresponding statement for hash collisions is more favourable to the attacker because of the birthday effect, giving roughly $2^{64}$ work for a 128-bit digest.

Example four, expectation of a sum: let $X_i$ be the indicator that the $i$-th bit of a random 128-bit string is 1, so $\mathbb{E}[X_i] = 1/2$. The number of ones is $S = \sum_i X_i$, and by linearity $\mathbb{E}[S] = \sum_i 1/2 = 64$. Linearity holds even though the bits are independent here; it would still hold if they were dependent, which is useful when analysing correlated hardware noise.

## 5. Joint distributions and independence

For two discrete random variables $X$ and $Y$, the joint probability mass function is $p_{X,Y}(x,y) = P(X=x \text{ and } Y=y)$, and it satisfies

\[ \sum_{x}\sum_{y} p_{X,Y}(x,y) = 1 \]

where the double sum runs over all pairs of values. The marginal distribution of $X$ is obtained by summing over $Y$:

\[ p_X(x) = \sum_{y} p_{X,Y}(x,y) \]

where $p_X(x)$ is the probability that $X$ takes value $x$ regardless of $Y$. The variables are independent if $p_{X,Y}(x,y) = p_X(x)p_Y(y)$ for all $x$ and $y$, which matches the event-level definition in [[Conditional-Probability]].

Worked example: let $X$ be the first bit and $Y$ the second bit of a uniformly random two-bit string. The joint distribution assigns probability $1/4$ to each pair $(0,0)$, $(0,1)$, $(1,0)$, and $(1,1)$. The marginal probability $P(X=1)$ is $1/4 + 1/4 = 1/2$, and since $p_{X,Y}(1,1) = 1/4 = (1/2)(1/2)$, the bits are independent. Now suppose a faulty generator only outputs 00 or 11, each with probability 1/2. The marginals are still uniform, but $p_{X,Y}(1,1) = 1/2 \ne 1/4$, so the bits are dependent. This is why testing single-bit frequencies alone cannot detect a bad generator; pairwise and higher-order tests are needed, as discussed in NIST SP 800-22.

## 6. Random variables over modular sets

When a random variable takes values in $\mathbb{Z}_{n}$, the probability mass function assigns weight to residue classes rather than to integers. If $U$ is uniform over $\{0,1,\ldots,n-1\}$ and $V = U \bmod m$ for a divisor $m$ of $n$, then $V$ is uniform over $\mathbb{Z}_{m}$, because each residue modulo $m$ receives exactly $n/m$ of the original outcomes. This is the probabilistic counterpart of the ring homomorphism from $\mathbb{Z}_{n}$ to $\mathbb{Z}_{m}$.

If $m$ does not divide $n$, the resulting distribution is not uniform, which is the modulo bias mentioned in [[Probability-Fundamentals]]. For example, reducing a uniform draw from $\{0,1,2,3,4,5\}$ modulo 4 gives residue 0 twice as often as the others because 0 and 4 both map to 0. Cryptographic libraries avoid this by rejection sampling. Thus ordinary modular reduction is a deterministic map, while uniformity is a property of the distribution placed on the input set; mixing them up is a common implementation error.

## 7. Cryptographic algorithms that use random variables

- Key and nonce generation assumes a uniform random variable over a fixed bit space; see [[Entropy]] and [[Secure-Random-Number-Generation]].
- Miller-Rabin chooses random bases, so its error probability is a statement about a random variable over the set of possible bases.
-hash functions are modelled as random functions in security proofs, so collision resistance becomes a statement about a hypergeometric-style birthday calculation.
- Differential cryptanalysis counts how often a characteristic holds, treating the probability as an expectation over random plaintexts and key bits.
- Side-channel attacks model measurement noise as a random variable and use the mean and variance to decide whether a hypothesis about a key bit fits the traces.
- Randomised padding schemes such as OAEP rely on fresh randomness, and their security proofs are stated as bounds on adversarial success probability; see RFC 8017.
- Erasure-coding and secret-sharing schemes use uniform random polynomials, with each coefficient a uniform random variable over a finite field.

## 8. Python implementation

The script computes the binomial distribution exactly with `fractions`, simulates biased bits with `secrets`, and computes a birthday collision probability by the exact product formula.

```python
# Educational discrete random variable demonstrations

from fractions import Fraction
from math import comb
from secrets import randbelow

def binomial_pmf(n: int, k: int, p: Fraction) -> Fraction:
    """Return the exact probability of k successes in n Bernoulli trials."""
    if not 0 <= k <= n:
        raise ValueError("k must be between 0 and n")
    return Fraction(comb(n, k)) * (p ** k) * ((1 - p) ** (n - k))

def sample_biased_bit(p_numerator: int, p_denominator: int) -> int:
    """Return one bit with the requested bias using secure randomness."""
    return 1 if randbelow(p_denominator) < p_numerator else 0

def birthday_probability(items: int, space: int) -> float:
    """Return the exact collision probability up to floating point rounding."""
    if items > space:
        return 1.0
    no_collision = 1.0
    for i in range(items):
        no_collision *= (space - i) / space
    return 1.0 - no_collision

p = Fraction(55, 100)
print(binomial_pmf(8, 6, p))                     # exact fraction
print(round(float(binomial_pmf(8, 6, p)), 4))    # about 0.1569
print(sum(binomial_pmf(8, k, p) for k in range(9)))  # 1
samples = [sample_biased_bit(55, 100) for _ in range(10000)]
print(round(sum(samples) / len(samples), 3))     # random, about 0.55
print(round(birthday_probability(23, 365), 4))   # about 0.5073
```

The exact binomial values were verified by the worked example: `binomial_pmf(8, 6, 55/100)` is approximately 0.1569 and the nine probabilities sum to exactly 1. Dependencies are Python 3.11 standard library only and no installation is required. The sample mean is random and will vary around 0.55, so treat it as an illustration rather than a test vector. The birthday value is deterministic. No statistical test suite was run against the generator, and these routines have no constant-time guarantees.

## 9. Common mathematical mistakes

- Confusing a random variable with its observed value. $X$ is a function; $x$ is a number it can return.
- Forgetting to check that a proposed probability mass function sums to 1 over its full support.
- Assuming independence from equal marginals. The faulty generator example shows that two bits can each be uniform while being dependent.
- Applying linearity of expectation only when variables are independent. Independence is not required.
- Using the binomial formula when sampling is without replacement. Use the hypergeometric distribution instead.
- Treating the birthday bound as $2^{\ell}$ trials for an $\ell$-bit hash. The collision bound is about $2^{\ell/2}$ trials.
- Reducing a uniform random integer modulo $m$ when $m$ does not divide the range size, which introduces bias.
- Reporting a simulated frequency as an exact probability. Simulations estimate; exact combinatorial formulas prove.

## 10. Variance of the binomial and tail bounds

For a binomial random variable with parameters $n$ and $p$, the mean is $np$ and the variance is $np(1-p)$. These can be derived by writing the binomial as a sum of $n$ independent Bernoulli indicators $X_i$, each with mean $p$ and variance $p(1-p)$. Linearity of expectation gives $\mathbb{E}[Y] = \sum_i p = np$. For independent variables the variance of a sum equals the sum of variances, so $\operatorname{Var}(Y) = \sum_i p(1-p) = np(1-p)$.

Worked example: count the number of ones in a random 128-bit string, so $n=128$ and $p=1/2$. The mean is 64 and the variance is $128 \cdot 1/2 \cdot 1/2 = 32$, giving a standard deviation of about 5.66. Seeing a block with 90 ones would be roughly 4.6 standard deviations from the mean, which is strong evidence of bias. Randomness tests use such deviations, combined over many blocks, to detect faulty generators; see NIST SP 800-22.

Chebyshev's inequality bounds tail probabilities using only the mean and variance:

\[ P(\vert X - \mu \vert \ge k\sigma) \le \frac{1}{k^{2}} \]

where $\mu = \mathbb{E}[X]$ is the mean, $\sigma$ is the standard deviation, and $k$ is any positive number. Worked example: with the 128-bit string, $\mu = 64$ and $\sigma \approx 5.66$. For $k=3$, the probability that the number of ones lies outside the interval $64 \pm 17$ is at most $1/9 \approx 0.111$. The bound is loose but requires no assumption about the distribution beyond its variance, which makes it useful when a generator's behaviour is not fully known.

The binomial distribution also quantifies the reliability of repeated independent tests. If each round of a probabilistic primality test rejects a composite with probability at least $3/4$, the probability that $t$ rounds all fail to reject is at most $(1/4)^{t}$, because the number of failures is binomial with parameters $t$ and at most $1/4$. This is the direct probabilistic basis for the error bound quoted in [[Prime-Numbers]] and [[Fermats-Little-Theorem]].

## 11. Where to go next

[[Entropy]] uses the probability mass function to measure uncertainty, [[Information-Theory-Basics]] relates entropy to key strength and perfect secrecy, and [[Conditional-Probability]] supplies the update rules used in cryptanalysis.

## References

- [Handbook of Applied Cryptography, Chapter 2](https://cacr.uwaterloo.ca/hac/) — Menezes, A. J., van Oorschot, P. C., and Vanstone, S. A., CRC Press, 1996. Accessed 2026-11-24.
- [Probability and Computing: Randomized Algorithms and Probabilistic Analysis](https://www.cambridge.org/) — Mitzenmacher, M. and Upfal, E., Cambridge University Press, 2nd edition, 2017. Accessed 2026-11-24.
- [Elements of Information Theory, Chapter 1](https://www.wiley.com/) — Cover, T. M. and Thomas, J. A., Wiley-Interscience, 2nd edition, 2006. Accessed 2026-11-24.
- [NIST SP 800-22 Revision 1a: A Statistical Test Suite for Random and Pseudorandom Number Generators](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-22r1a.pdf) — NIST, 2010. Accessed 2026-11-24.
- [NIST SP 800-90A Revision 1: Recommendation for Random Number Generation Using Deterministic Random Bit Generators](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-90Ar1.pdf) — NIST, 2015. Accessed 2026-11-24.
- [Python 3 documentation: fractions and secrets](https://docs.python.org/3/library/fractions.html) — Python Software Foundation, current. Accessed 2026-11-24.
