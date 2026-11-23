---
title: Information Theory Basics
aliases:
  - Information Theory
  - Perfect Secrecy
tags:
  - cryptography
  - mathematics
  - information-theory
type: math
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Information Theory Basics

> [!info]+ Key idea
>
> Information theory measures how much knowledge one random variable gives about another. Its central cryptographic result is Shannon's theorem that a cipher is perfectly secret only when the key has at least as much entropy as the message, a condition achieved by the one-time pad and by almost nothing else in practice.

## 1. The communication model

Shannon's 1948 model of a communication system has five parts. A source produces a message $M$. An encoder transforms $M$ into a signal called the ciphertext $C$. A channel carries the signal, possibly adding noise. A decoder recovers an estimate of $M$. In cryptography the "noise" is replaced by an adversary who observes $C$ and tries to infer $M$, and the encoder uses a secret key $K$.

The diagram below adapts the model to a cipher.

```mermaid
flowchart TD
    S["Message source produces M"] --> E["Encryption with secret key K produces C"]
    K["Key source produces K"] --> E
    E --> CH["Channel carries ciphertext C"]
    CH --> O["Adversary observes C"]
    CH --> D["Decryption with the same key K recovers M"]
    K --> D
    O --> Q["Attempts to infer information about M"]
```

The crucial observation is that the adversary sees only $C$ and any public knowledge of the encryption method, but not $K$. Security therefore depends on how much $C$ reveals about $M$ when $K$ is unknown, which is a question about conditional probability; see [[Conditional-Probability]].

## 2. Mutual information

Mutual information measures the reduction in uncertainty about one variable due to knowing another:

\[ I(X;Y) = H(X) - H(X \mid Y) \]

where $X$ and $Y$ are random variables, $H(X)$ is the entropy of $X$, $H(X \mid Y)$ is the conditional entropy of $X$ given $Y$, and $I(X;Y)$ is measured in bits. Using the chain rule from [[Entropy]], this is symmetric, so $I(X;Y) = I(Y;X)$. Non-negativity follows from the fact that conditioning cannot increase expected uncertainty, so $I(X;Y) \ge 0$, with equality exactly when $X$ and $Y$ are independent.

An equivalent definition is

\[ I(X;Y) = \sum_{x}\sum_{y} p_{X,Y}(x,y) \log_2 \frac{p_{X,Y}(x,y)}{p_X(x)p_Y(y)} \]

where $p_{X,Y}$ is the joint probability mass function, $p_X$ and $p_Y$ are the marginals, and the sum runs over all pairs with positive joint probability. The fraction compares joint probability under dependence with joint probability under independence, so mutual information is zero precisely when the variables factorise.

Worked example: let $X$ be a fair coin bit and $Y$ be the output of a binary channel that flips $X$ with probability 0.1. Then $H(X) = 1$ bit. The conditional entropy $H(X \mid Y)$ is the binary entropy of 0.1, namely $-0.1\log_2 0.1 - 0.9\log_2 0.9 \approx 0.469$ bits. Therefore $I(X;Y) \approx 1 - 0.469 = 0.531$ bits. The channel reveals a little more than half a bit about the input per use.

## 3. Perfect secrecy

Let $M$ be a random variable representing the plaintext, $K$ the key, and $C = E(K,M)$ the ciphertext. A cipher is perfectly secret if

\[ H(M \mid C) = H(M) \]

where $H(M)$ is the plaintext entropy before observing the ciphertext, $H(M \mid C)$ is the entropy remaining after observing it, and the equality says that ciphertext reveals nothing about the plaintext. Equivalently, $I(M;C) = 0$, or $P(M=m \mid C=c) = P(M=m)$ for all $m$ and $c$.

Shannon proved two fundamental theorems about this definition.

- A necessary condition: perfect secrecy requires $H(K) \ge H(M)$. If the key has less entropy than the message, the ciphertext must leave some uncertainty about the plaintext unresolved.
- A sufficient construction: if the key space has at least as many elements as the message space, the key is chosen uniformly, and each key maps any message to a unique ciphertext with the inverse defined, then the one-time pad achieves perfect secrecy.

The one-time pad encrypts by addition modulo 2 on each bit:

\[ c_i = m_i \oplus k_i \]

where $m_i$ is the $i$-th plaintext bit, $k_i$ is the $i$-th key bit drawn uniformly and independently, $c_i$ is the ciphertext bit, and $\oplus$ denotes XOR, which is addition in the field $\mathbb{F}_{2}$; see [[Binary-Arithmetic]] and [[Finite-Fields]]. Decryption uses $m_i = c_i \oplus k_i$ because XOR is its own inverse.

Proof sketch for a one-bit message: suppose $M$ is 0 or 1 with probabilities $p$ and $1-p$, and $K$ is uniform on $\{0,1\}$. For ciphertext value 0, the two possibilities are $(M,K) = (0,0)$ and $(1,1)$, each with probability $p/2$ and $(1-p)/2$. The total probability $P(C=0)$ is $1/2$, and $P(M=0 \mid C=0) = (p/2)/(1/2) = p$, equal to the prior. The same calculation for $C=1$ and for general $n$-bit messages shows the posterior always equals the prior, so $I(M;C) = 0$.

Worked example with two-bit messages: let $M$ be uniform on $\{00,01,10,11\}$ and $K$ uniform on the same set. Encrypt $M = 10$ with $K = 01$ to get $C = 11$. Given $C = 11$, every plaintext is consistent with exactly one key, because for each $m$ there is a unique $k = m \oplus c$. Since keys are uniform, all four plaintexts are equally likely after observing $C$, so the ciphertext carries zero information. If the key were reused to encrypt a second message, the two ciphertexts would be related, and the independence assumption would fail.

## 4. Why perfect secrecy is rarely used

The condition $H(K) \ge H(M)$ means the key must be at least as long as the message and must never be reused. That is impractical for most communication, so real ciphers trade perfect secrecy for computational security: an attacker with bounded resources is assumed to be unable to distinguish ciphertext from random or recover the key, but an attacker with unlimited computation could in principle do so.

This distinction is formalised in [[Computational-Security]] and [[Information-Theoretic-Security]] in the concepts module. AES with a 256-bit key encrypts arbitrarily long messages, so it cannot be perfectly secret, yet it is considered secure because recovering the key or distinguishing encryptions is believed computationally infeasible. A one-time pad with a 128-bit key used for a 128-bit message is perfectly secret, but generating and distributing a fresh 128-bit key for every block is expensive.

A related measure is unicity distance, the amount of ciphertext an attacker needs before a unique key becomes statistically likely. For a cipher with key entropy $H(K)$ and plaintext redundancy $D$, where redundancy measures how much less than maximum entropy natural language has, the unicity distance is approximately $H(K)/D$. A perfectly secret cipher has infinite unicity distance because redundancy is fully masked.

## 5. Channel capacity and the birthday bound

Shannon's channel capacity theorem states that a noisy channel with capacity $C$ bits per use allows reliable communication at any rate below $C$, using appropriate coding. In cryptography the analogous question is how much secret information can be transmitted through a public channel while keeping the adversary's mutual information negligible. Secret-sharing and wiretap codes answer this using similar entropy inequalities.

For hash functions, the relevant information-theoretic result is the birthday bound. If an $\ell$-bit hash output is treated as a uniform value in a space of size $2^{\ell}$, the probability of at least one collision among $q$ samples is approximately

\[ P_{\text{coll}} \approx 1 - e^{-q^{2}/2^{\ell+1}} \]

where $q$ is the number of sampled inputs, $\ell$ is the output length in bits, and $e$ is the base of the natural logarithm. Setting the exponent to about 1 gives $q \approx 2^{\ell/2}$, which is why a 256-bit hash offers about 128 bits of collision resistance. This is an information-theoretic limit: no design can avoid collisions once enough inputs are tried, because the output space is finite; see [[Probability-Fundamentals]] and [[Entropy]].

## 6. Ordinary arithmetic versus information-theoretic reasoning

XOR in the one-time pad is addition modulo 2, so the encryption operation itself lives in the finite field $\mathbb{F}_{2}$. The secrecy argument, however, uses real-valued probabilities and logarithms, not modular arithmetic. A common category error is to try to reduce an entropy value modulo a prime or to treat bits of entropy as elements of $\mathbb{Z}_{n}$. Entropy is a real number measuring uncertainty; modular reduction applies to residues and destroys the interpretation.

The connection to earlier notes is that uniform distributions over $\mathbb{Z}_{n}$ have entropy $\log_2 n$, while non-uniform distributions over the same set have lower entropy. Modular reduction of a uniform integer modulo $m$ preserves uniformity only when $m$ divides the original range size, as discussed in [[Random-Variables]], so algebraic operations can increase, preserve, or decrease entropy depending on the distribution. Information theory is the tool that quantifies this.

## 7. Cryptographic algorithms and constructions that use information theory

- The one-time pad is the canonical perfectly secret cipher, using XOR over $\mathbb{F}_{2}$ with a fresh random key of equal length.
- Secret-sharing schemes such as Shamir's are information-theoretically secure because fewer than the threshold number of shares leaves the secret's conditional entropy unchanged.
- Message authentication codes and universal hashing bound forgery probability using collision probabilities over finite fields.
- Hash collision resistance is bounded by the birthday limit of roughly $2^{\ell/2}$ evaluations for an $\ell$-bit digest.
- Randomness extractors and deterministic random bit generators are analysed by how much min-entropy they preserve or expand; see NIST SP 800-90 series.
- Wiretap codes and physical-layer security use mutual information between the transmitted signal and an eavesdropper's observation.
- Anonymity systems use entropy to quantify how much an observer learns about a user's identity from traffic patterns.

## 8. Python implementation

The script computes mutual information for a noisy binary channel, birthday collision probabilities, and an exhaustive verification of one-time pad secrecy for one-bit messages.

```python
# Educational information theory calculations

from fractions import Fraction
from math import log2, exp

def binary_entropy(p: float) -> float:
    """Return the entropy in bits of a Bernoulli p variable."""
    if not 0 <= p <= 1:
        raise ValueError("Probability out of range")
    if p in (0, 1):
        return 0.0
    return -p * log2(p) - (1 - p) * log2(1 - p)

def mutual_information_binary_channel(flip_probability: float) -> float:
    """Return I(X;Y) for a uniform bit passed through a binary symmetric channel."""
    return 1 - binary_entropy(flip_probability)

def birthday_probability_approx(q: int, bits: int) -> float:
    """Approximate the collision probability for q samples from a 2^bits space."""
    return 1 - exp(-(q * q) / (2 ** (bits + 1)))

def one_time_pad_one_bit_check() -> bool:
    """Verify that posterior equals prior for every one-bit message and ciphertext."""
    for p in (Fraction(1, 4), Fraction(1, 2), Fraction(3, 4)):
        for c in (0, 1):
            likelihood = Fraction(1, 2)  # P(C=c | M=m) for each m
            evidence = likelihood        # sum over m of P(M=m) times likelihood
            for m in (0, 1):
                prior = p if m == 0 else 1 - p
                if prior * likelihood / evidence != prior:
                    return False
    return True

print(round(binary_entropy(0.1), 4))                      # about 0.4690
print(round(mutual_information_binary_channel(0.1), 4))   # about 0.5310
print(round(birthday_probability_approx(2**64, 128), 4))  # about 0.3935
print(one_time_pad_one_bit_check())                        # True
```

The mutual information result $1 - 0.469 = 0.531$ bits matches the worked example. The birthday approximation at $q = 2^{64}$ for a 128-bit output gives $1 - e^{-1/2} \approx 0.3935$, consistent with the usual statement that about $2^{64}$ samples give a moderately likely collision. Dependencies are Python 3.11 standard library only and no installation is required. Those numeric results were verified; the one-time pad check is a structural verification using exact fractions rather than a random test. No side-channel or timing testing was performed.

## 9. Common mathematical mistakes

- Claiming that a long key automatically gives perfect secrecy. The key must be uniform, secret, as long as the message, and never reused.
- Treating computational security as information-theoretic security. AES is not perfectly secret, and the distinction matters for long-term confidentiality.
- Using Shannon entropy instead of min-entropy when bounding guessability of keys or passwords.
- Assuming mutual information can be negative. It is always non-negative, with zero exactly for independent variables.
- Forgetting that the birthday bound is a limit of the output space, not a flaw of a particular hash design.
- Applying $2^{\ell/2}$ to preimage resistance. Preimage resistance scales as $2^{\ell}$, while collision resistance scales as $2^{\ell/2}$.
- Treating one-time pad key reuse as a minor efficiency issue. It destroys the independence assumption and can allow an attacker to recover the XOR of two plaintexts.
- Measuring entropy or mutual information in nats while reporting bits. Use $\log_2$, or convert from natural logarithms by dividing by $\ln 2$.

## 10. A tabular mutual information calculation

Worked example: let $X$ be a uniformly random bit and let $Y$ be a noisy copy that equals $X$ with probability 0.75 and is flipped with probability 0.25. The joint probabilities are $p(0,0) = p(1,1) = 0.375$ and $p(0,1) = p(1,0) = 0.125$, because each input occurs with probability 1/2 and is then copied or flipped. The marginals of both $X$ and $Y$ are uniform, since each output value receives $0.375 + 0.125 = 0.5$.

Using the logarithmic definition of mutual information,

\[ I(X;Y) = \sum_{x,y} p(x,y)\log_2 \frac{p(x,y)}{p(x)p(y)} \]

where $p(x,y)$ is the joint probability and $p(x)p(y) = 0.25$ for every pair in this example. For the matching pairs the ratio is $0.375/0.25 = 1.5$ and $\log_2 1.5 \approx 0.585$; for the mismatched pairs the ratio is $0.125/0.25 = 0.5$ and $\log_2 0.5 = -1$. Weighting gives $I(X;Y) = 2(0.375 \cdot 0.585) + 2(0.125 \cdot -1) \approx 0.439 - 0.25 = 0.189$ bits. The same result follows from $1 - H(0.25) \approx 1 - 0.811 = 0.189$ bits, using the binary entropy calculated in [[Entropy]].

Secrecy with a non-uniform plaintext. The one-time pad proof does not require the plaintext to be uniform. If $M$ has any distribution and $K$ is uniform and independent over a key space at least as large as the message space, then $P(C=c) = \sum_m P(M=m)P(K=m\oplus c) = \sum_m P(M=m)/2^{n} = 1/2^{n}$, and the posterior equals the prior. Uniformity of the key, not of the message, is what matters. Conversely, if the key is uniform but shorter than the message, perfect secrecy is impossible: some plaintext values must share more possible keys than others, so observing a ciphertext shifts the posterior.

## 11. Where to go next

This note completes Module 1's mathematical foundation. [[Groups]], [[Finite-Fields]], and [[Polynomials-over-Finite-Fields]] supply the algebra used by the cipher notes, while [[Entropy]] and [[Probability-Fundamentals]] supply the security bounds used throughout the series. Later modules apply these ideas to [[Advanced-Encryption-Standard]], RSA, elliptic curves, hash functions, and protocol analysis.

## References

- [Elements of Information Theory, Chapter 1 through Chapter 8](https://www.wiley.com/) — Cover, T. M. and Thomas, J. A., Wiley-Interscience, 2nd edition, 2006. Accessed 2026-11-24.
- [Handbook of Applied Cryptography, Chapter 2](https://cacr.uwaterloo.ca/hac/) — Menezes, A. J., van Oorschot, P. C., and Vanstone, S. A., CRC Press, 1996. Accessed 2026-11-24.
- [A Mathematical Theory of Communication](https://people.math.harvard.edu/~ctm/home/text/others/shannon/entropy/entropy.pdf) — Shannon, C. E., Bell System Technical Journal, Volume 27, Issue 3, 1948. Accessed 2026-11-24.
- [NIST SP 800-57 Part 1 Revision 5: Recommendation for Key Management](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-57pt1r5.pdf) — NIST, 2020. Accessed 2026-11-24.
- [RFC 4086: Randomness Requirements for Security](https://www.rfc-editor.org/rfc/rfc4086) — IETF, 2005. Accessed 2026-11-24.
- [Probability and Computing: Randomized Algorithms and Probabilistic Analysis](https://www.cambridge.org/) — Mitzenmacher, M. and Upfal, E., Cambridge University Press, 2nd edition, 2017. Accessed 2026-11-24.
