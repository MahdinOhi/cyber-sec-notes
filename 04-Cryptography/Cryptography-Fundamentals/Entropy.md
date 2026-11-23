---
title: Entropy
aliases:
  - Shannon Entropy
  - Min-Entropy
tags:
  - cryptography
  - mathematics
  - information-theory
  - randomness
type: math
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Entropy

> [!info]+ Key idea
>
> Entropy measures the average uncertainty in a random variable, expressed in bits. A uniform 128-bit key has 128 bits of entropy, while a biased generator or a human-chosen password has far less than its length suggests, and that gap determines real security.

## 1. Shannon entropy

Claude Shannon introduced entropy in 1948 as a measure of average surprise or uncertainty. For a discrete random variable $X$ taking values $x_1, \ldots, x_k$ with probabilities $p_1, \ldots, p_k$, the Shannon entropy is

\[ H(X) = - \sum_{i=1}^{k} p_i \log_2 p_i \]

where $X$ is the random variable, $p_i = P(X = x_i)$ is the probability of the $i$-th value with $p_i > 0$, $\log_2$ is the logarithm to base 2, and $H(X)$ is measured in bits. Terms with $p_i = 0$ are treated as zero because $\lim_{p \to 0} p \log_2 p = 0$. The base 2 is chosen so that one fair binary choice has entropy one bit.

Intuitively, a rare outcome carries more surprise than a common one, and entropy averages that surprise over all outcomes. A variable with only one possible outcome has no uncertainty and entropy 0. A variable with $k$ equally likely outcomes has entropy $\log_2 k$, its maximum.

Worked example: a fair coin has $p_1 = p_2 = 1/2$, so $H(X) = -(1/2)\log_2(1/2) - (1/2)\log_2(1/2) = -(1/2)(-1) - (1/2)(-1) = 1$ bit. A fair six-sided die has $H = \log_2 6 \approx 2.585$ bits. A uniformly random 128-bit string has $2^{128}$ equally likely values, so its entropy is $\log_2 2^{128} = 128$ bits.

Worked example with bias: suppose a coin produces heads with probability 0.75 and tails with 0.25. Then

\[ H(X) = -0.75 \log_2 0.75 - 0.25 \log_2 0.25 \]

where $\log_2 0.75 \approx -0.415$ and $\log_2 0.25 = -2$. Thus $H(X) \approx 0.75 \cdot 0.415 + 0.25 \cdot 2 = 0.311 + 0.5 = 0.811$ bits. The coin still produces one bit per flip, but only about 0.811 bits of entropy per flip; the rest is redundancy that a compressor could remove. For eight independent such flips, entropy adds to about 6.49 bits rather than 8.

## 2. Properties

Entropy is non-negative and satisfies

\[ 0 \le H(X) \le \log_2 \vert \mathcal{X} \vert \]

where $\mathcal{X}$ is the set of values $X$ can take, $\vert \mathcal{X} \vert$ is the number of such values, and the upper bound is achieved exactly when the distribution is uniform on $\mathcal{X}$.

For independent random variables, entropy is additive:

\[ H(X, Y) = H(X) + H(Y) \quad \text{when } X \text{ and } Y \text{ are independent} \]

where $H(X,Y)$ is the joint entropy of the pair. If the variables are dependent, the correct relation uses conditional entropy:

\[ H(X,Y) = H(X) + H(Y \mid X) \]

where $H(Y \mid X)$ is the average uncertainty remaining in $Y$ after observing $X$, and it is always at most $H(Y)$, with equality exactly when $Y$ is independent of $X$; see [[Conditional-Probability]] and [[Information-Theory-Basics]].

Worked example: a uniformly random 256-bit AES key has 256 bits of entropy. If an attacker learns the first 128 bits through a side channel, the conditional entropy $H(K \mid \text{first half})$ is 128 bits, so the effective security against search is reduced from $2^{256}$ to $2^{128}$. Entropy accounting is therefore a way to track how leaked information degrades a system.

## 3. Min-entropy and other measures

Shannon entropy measures average uncertainty, but security usually depends on the worst case: how likely is the most probable secret? Min-entropy captures this:

\[ H_{\infty}(X) = - \log_2 \left( \max_{x} P(X = x) \right) \]

where the maximum is taken over all attainable values of $X$, and $H_{\infty}(X)$ is measured in bits. For a uniform variable on $2^{n}$ values, min-entropy is $n$, equal to Shannon entropy. For the biased coin with $P(\text{heads}) = 0.75$, min-entropy is $-\log_2 0.75 \approx 0.415$ bits, much lower than the Shannon value of 0.811.

This matters because an attacker who guesses the most likely value succeeds with probability $\max_x P(X=x)$, so the number of guesses to cover the most likely value is about $2^{H_{\infty}(X)}$. Modern randomness guidance, including NIST SP 800-90B and SP 800-90C, uses min-entropy to quantify entropy sources: a noise source that supplies 64 bits of min-entropy can seed a deterministic generator whose output may be longer, but the seed's entropy is what bounds unpredictability.

Collision entropy, written $H_2(X) = -\log_2 \sum_i p_i^{2}$, measures the probability that two independent samples from the same distribution agree. It is the quantity that appears in collision and birthday analyses; see [[Probability-Fundamentals]]. The ordering $H_{\infty}(X) \le H_2(X) \le H(X)$ holds for every distribution.

The following diagram relates the entropy measures and their cryptographic interpretations.

```mermaid
flowchart TD
    X["Random variable X such as a key or password"] --> S["Shannon entropy H X measures average uncertainty"]
    X --> M["Min-entropy H infinity measures worst case guessability"]
    X --> C["Collision entropy H2 measures repeat probability"]
    S --> COMP["Compression limit and average key strength"]
    M --> GUESS["Guess probability and RNG seeding"]
    C --> COLL["Birthday collisions and duplicate outputs"]
```

The diagram explains why a single number is rarely enough. Shannon entropy tells a compressor how small a file can get; min-entropy tells a defender how hard the most likely secret is to guess; collision entropy tells a hash designer how soon duplicates appear.

## 4. Entropy versus keyspace size

A common error is to equate the number of possible secrets with the entropy of the secret. Consider a password chosen from a dictionary of 10,000 words. The keyspace looks like 10,000 possibilities, but if users strongly prefer a small set of common words, the distribution is far from uniform and the min-entropy may be far below $\log_2 10000 \approx 13.3$ bits. If the most likely password has probability 0.01, then min-entropy is $-\log_2 0.01 \approx 6.64$ bits, meaning an attacker trying popular passwords first needs only about 100 guesses for a good chance of success.

The same distinction applies to keys generated by a flawed random number generator. A 256-bit output that is produced by a generator with only 40 bits of internal state cannot have more than 40 bits of entropy, no matter how random it looks. Testing output for statistical defects cannot prove high entropy; this is why standards require characterisation of the entropy source and why NIST SP 800-90B defines specific health tests. See [[Secure-Random-Number-Generation]] in the concepts module.

Ordinary arithmetic versus modular arithmetic reappears here in a precise way. If $U$ is uniform on $\{0,1,\ldots,n-1\}$, then $H(U) = \log_2 n$. Reducing $U$ modulo $m$ when $m$ divides $n$ gives a uniform variable on $\mathbb{Z}_{m}$ with entropy $\log_2 m$. When $m$ does not divide $n$, the distribution on $\mathbb{Z}_{m}$ is non-uniform and its entropy is strictly below $\log_2 m$. Thus the algebraic operation of modular reduction can destroy entropy, which is why secure samplers use rejection rather than plain reduction.

## 5. Cryptographic algorithms that use entropy

- AES key strength is bounded by the entropy of the key, so a 256-bit key is only 256 bits strong if all 256 bits are uniformly random.
- One-time pad security requires the key to have at least as much entropy as the message; see [[Information-Theory-Basics]].
- Password-based key derivation functions such as PBKDF2, bcrypt, scrypt, and Argon2 cannot create entropy; they only slow down guesses against a low-entropy password.
- Nonce generation requires enough entropy to avoid collisions, and deterministic constructions use counters to avoid relying on chance.
- Primality test bases must be drawn from a source with enough unpredictability that an adversary cannot pre-select composites that pass.
- Hash collision bounds are expressed using entropy-like quantities, with an $\ell$-bit digest offering about $\ell/2$ bits of collision resistance.
- NIST SP 800-90A, 90B, and 90C define deterministic generators, entropy source validation, and construction of random bit generators from entropy sources.

## 6. Python implementation

The script computes Shannon entropy, min-entropy, and collision entropy exactly where possible, and demonstrates entropy loss from a biased coin and from modulo bias.

```python
# Educational entropy calculations

from math import log2
from secrets import randbelow

def shannon_entropy(counts: list[int]) -> float:
    """Return Shannon entropy in bits from a list of outcome counts."""
    total = sum(counts)
    return -sum((c / total) * log2(c / total) for c in counts if c)

def min_entropy(counts: list[int]) -> float:
    """Return min-entropy in bits from a list of outcome counts."""
    total = sum(counts)
    return -log2(max(counts) / total)

def collision_entropy(counts: list[int]) -> float:
    """Return collision entropy in bits from a list of outcome counts."""
    total = sum(counts)
    return -log2(sum((c / total) ** 2 for c in counts))

print(round(shannon_entropy([1, 1]), 4))        # 1.0, fair coin
print(round(shannon_entropy([3, 1]), 4))        # about 0.8113
print(round(min_entropy([3, 1]), 4))            # about 0.4150
print(round(shannon_entropy([1] * 256), 4))     # 8.0, uniform byte
modulo_counts = [0] * 4
for _ in range(60000):
    modulo_counts[randbelow(6) % 4] += 1
print(modulo_counts)                            # residue 0 occurs about twice as often
```

Dependencies are Python 3.11 standard library only and no installation is required. The deterministic entropy values `1.0`, about `0.8113`, about `0.4150`, and `8.0` were verified by the formulas above. The modulo-bias list is random and will vary, with the first entry roughly twice the others because values 0 and 4 map to residue 0. No statistical test suite was applied to the generator output.

## 7. Common mathematical mistakes

- Using natural logarithms when bits are required. Use $\log_2$, or divide a natural-log result by $\ln 2$.
- Equating bit length with entropy. A 256-bit human-chosen password or a low-state generator output can have far less than 256 bits of entropy.
- Believing a statistical test can prove entropy. Tests can detect some defects but cannot certify unpredictability; source characterisation is required.
- Using Shannon entropy to bound guessing cost. Min-entropy is the correct measure for the most likely secret.
- Treating entropy as additive for dependent variables. Only independent components add; otherwise use conditional entropy.
- Assuming hashing increases entropy. A hash function is deterministic, so the output cannot have more entropy than the input distribution.
- Confusing entropy with keyspace cardinality. $\log_2 10000 \approx 13.3$ is a bound achieved only by a uniform distribution.
- Reducing a random value modulo $m$ without checking divisibility, which lowers entropy and biases the result.

## 8. Worked entropy calculations for keys and passwords

Example: entropy of a uniformly random 256-bit key. There are $2^{256}$ possible keys, each with probability $2^{-256}$, so

\[ H(K) = -2^{256} \cdot 2^{-256} \log_2 2^{-256} = 256 \text{ bits} \]

where $K$ is the key random variable, the number of outcomes is $2^{256}$, and each outcome's probability is $2^{-256}$. The calculation uses the fact that all terms in the sum are identical, so the sum equals the number of terms times one term. An attacker performing an optimal search needs on average about $2^{255}$ trials, which is why 256 bits is considered a comfortable security level.

Example: entropy of a human-chosen password. Suppose a password is chosen by picking one of 2000 common words with probability 0.8 and one of 100000 rarer words with probability 0.2, with a uniform choice within each group. The most likely password has probability $0.8/2000 = 0.0004$, so the min-entropy is $-\log_2 0.0004 \approx 11.3$ bits. The Shannon entropy is higher because the rarer words contribute more surprise, but an attacker tries common words first, so the min-entropy is the relevant security number. Stretching the password with Argon2id increases the cost per guess but does not increase the 11.3 bits of entropy; see the hashing module.

Example: concatenating independent sources. If a 256-bit key is built by XORing two independent 256-bit strings, each with 128 bits of min-entropy, the result can have up to 256 bits of min-entropy, but the exact value depends on the distributions and the XOR operation. If the two sources are correlated, the entropy can be much lower. This is why NIST SP 800-90C specifies carefully analysed combining functions rather than leaving integrators to improvise.

Entropy rate of text. English text has an entropy rate estimated between roughly 1 and 2 bits per character, far below the 8 bits needed to store a character. This redundancy is what makes frequency analysis possible and why compressing text before encryption can reduce the amount of ciphertext an attacker needs; see [[Information-Theory-Basics]]. It also explains why a password made of natural-language words has much less entropy than its character count suggests.

Differential entropy warning. For continuous random variables, the analogue $h(X) = -\int f(x)\log f(x)\,dx$ is called differential entropy and can be negative. It does not share all the interpretations of discrete entropy, and it should not be used directly to bound the guesswork of a discrete secret. Cryptographic key spaces are discrete, so the discrete formulas in this note are the correct ones.

## 9. Entropy and compression

Shannon's source coding theorem states that a source with entropy $H$ bits per symbol cannot be losslessly compressed below $H$ bits per symbol on average, and that codes exist approaching that bound. The theorem converts entropy from an abstract measure into a concrete engineering limit. A biased coin producing heads 75 percent of the time carries only about 0.811 bits per flip, so a clever compressor could represent long sequences using fewer than one bit per flip; a uniform bit cannot be compressed at all on average.

Worked example with counts: suppose a generator emits 750 zeros and 250 ones in a thousand outputs. The empirical probabilities are 0.75 and 0.25, giving empirical Shannon entropy of about 0.811 bits per symbol. A naive fixed-length encoding uses 1000 bits for the block. An ideal arithmetic code could use about 811 bits, because frequent zeros get shorter codewords and rare ones get longer ones. The gap of roughly 189 bits is redundancy that a statistical test can exploit, which is why compression is often used as a quick and dirty randomness check: if a sequence compresses substantially, its entropy is below the nominal rate. Compression alone is not a proof of randomness, since a deterministic but unfamiliar pattern may also compress, but it is a useful sanity check.

For cryptographic keys the implication runs the other way. Because a uniformly random 128-bit string has 128 bits of entropy and cannot be compressed, an implementation that stores keys in a compressed container gains nothing and may introduce parsing bugs. More importantly, a key derived from a low-entropy source cannot be turned into a high-entropy key by encoding it in more bits: hashing changes the representation but the number of possible inputs, and therefore the uncertainty, stays the same.

## 10. Where to go next

[[Information-Theory-Basics]] uses entropy to state perfect secrecy and key-length requirements, [[Conditional-Probability]] supplies the update rules behind conditional entropy, and [[Random-Variables]] defines the mass functions used in the formulas.

## References

- [Elements of Information Theory, Chapter 1 through Chapter 4](https://www.wiley.com/) — Cover, T. M. and Thomas, J. A., Wiley-Interscience, 2nd edition, 2006. Accessed 2026-11-24.
- [Handbook of Applied Cryptography, Chapter 2](https://cacr.uwaterloo.ca/hac/) — Menezes, A. J., van Oorschot, P. C., and Vanstone, S. A., CRC Press, 1996. Accessed 2026-11-24.
- [NIST SP 800-90B: Recommendation for the Entropy Sources Used for Random Bit Generation](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-90B.pdf) — NIST, 2018. Accessed 2026-11-24.
- [NIST SP 800-90C: Recommendation for Random Bit Generator Constructions](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-90C.pdf) — NIST, 2016. Accessed 2026-11-24.
- [NIST SP 800-57 Part 1 Revision 5: Recommendation for Key Management](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-57pt1r5.pdf) — NIST, 2020. Accessed 2026-11-24.
- [RFC 4086: Randomness Requirements for Security](https://www.rfc-editor.org/rfc/rfc4086) — IETF, 2005. Accessed 2026-11-24.
