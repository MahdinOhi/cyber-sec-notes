---
title: Birthday Attacks in Cryptography
aliases:
  - Birthday Paradox Attack
  - Birthday Bound Attack
tags:
  - cryptography
  - cryptanalysis
  - hash-functions
  - probability
type: attack-technique
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Birthday Attacks in Cryptography

> [!info]+ Key idea
>
> A birthday attack exploits the surprising fact that in a set of only about $\sqrt{N}$ randomly chosen items from a space of size $N$, two are likely to be equal. In cryptography this means finding a hash collision takes roughly $2^{n/2}$ work for an $n$-bit hash, not $2^n$, which halves the effective strength of hash functions against collisions.

---

## Definition and Scope

A birthday attack is a generic technique for finding collisions in a function by exploiting the birthday phenomenon. It is not tied to a particular hash algorithm; it applies to any function with an $n$-bit output. The attack is probabilistic and mathematical, targeting the pigeonhole principle combined with probability.

The name comes from the birthday paradox: in a room of only 23 people, there is about a 50% chance that two share a birthday, even though there are 365 possible birthdays. The reason is that the number of pairs grows quadratically with the number of people, so matches appear much sooner than intuition suggests.

> [!warning]+ Classification
>
> Birthday attacks are generic mathematical attacks on the output length of a hash. They are why collision resistance of an $n$-bit hash is at most $2^{n/2}$. They are not implementation flaws, and they do not break preimage resistance, which remains around $2^n$.

---

## Historical Background

The birthday paradox is a well-known result in probability. Its application to cryptanalysis is usually credited to Gilles Brassard who noted it in 1979, and to Shafi Goldwasser and Silvio Micali who applied it to signatures, with Philip Rogaway and others formalizing the implications. A classic early illustration is Michael Yuval's 1979 "How to Swindle Rabin" note, which described using birthday ideas to attack a signature scheme.

The practical consequences became clear as hash functions were broken. MD5 (128-bit output) has a collision bound of $2^{64}$, but construction flaws reduced the actual cost of finding collisions to seconds. SHA-1 (160-bit output) had a bound of $2^{80}$, but the SHAttered attack in 2017 produced a real collision far below that. These results forced the deprecation of MD5 and SHA-1 and underpin the shift to SHA-2 and SHA-3. See [[MD5]], [[SHA-1]], and [[Chosen-Prefix-Collision-Attacks]].

---

## Target Algorithms and Protocols

Birthday attacks target:

- Cryptographic hash functions, for finding collisions. See [[Collision-Attacks]].
- Digital signatures, where a hash collision lets an attacker sign one message and claim it applies to another.
- Message authentication codes and any construction relying on collision resistance.
- Random nonces and identifiers, where the birthday bound limits how many can be issued before repeats become likely. This matters for GCM nonces and session IDs. See [[Nonce-Reuse-Attacks]] and [[Birthday-Bound]].

They do not directly break preimage resistance or second-preimage resistance, which have different bounds. See [[Preimage-Attacks]].

---

## Required Conditions and Attacker Capabilities

- Ability to compute the hash on many chosen inputs, which is cheap for public hash functions.
- Roughly $2^{n/2}$ evaluations to find a collision with high probability for an $n$-bit ideal hash.
- Storage for the generated values if using a table, though cycle-finding methods such as rho reduce memory to nearly constant.
- No secret information is needed; the attack is public and offline.

---

## Mathematical and Technical Foundation

### The birthday probability

Suppose a hash function has output space of size $N = 2^n$, and we draw $q$ independent random inputs. The probability that all $q$ outputs are distinct is:

\[ \Pr[\text{all distinct}] = \prod_{i=1}^{q-1} \left(1 - \frac{i}{N}\right) \]

Using the approximation $1 - x \approx e^{-x}$ for small $x$:

\[ \Pr[\text{all distinct}] \approx \exp\!\left(-\frac{q(q-1)}{2N}\right) \approx e^{-q^2/(2N)} \]

Therefore the probability of at least one collision is:

\[ \Pr[\text{collision}] \approx 1 - e^{-q^2/(2N)} \]

Setting this to $1/2$ and solving gives the famous approximation:

\[ q \approx \sqrt{2N \ln 2} \approx 1.17\sqrt{N} \]

With $N = 2^n$, this is about $2^{n/2}$ evaluations up to a small constant. For a 128-bit hash that is about $2^{64}$ evaluations; for a 160-bit hash about $2^{80}$.

### Worked numerical example

For MD5, $n = 128$, so $N = 2^{128}$. The birthday bound gives $q \approx 1.17 \times 2^{64} \approx 2^{64.2}$ hashes. Even at a billion hashes per second ($2^{30}$), that is roughly $2^{34.2}$ seconds, or hundreds of years — infeasible by brute force but conceptually the true upper bound. The point is that collisions are far easier than preimages for the same hash.

For nonces, the same math says that with an $n$-bit nonce chosen uniformly at random, the probability of a repeat grows significantly after about $2^{n/2}$ uses. This is why GCM guidance limits the number of encryptions under a fixed key to well below $2^{64}$ for 96-bit nonces, and why random 64-bit nonces are dangerous. See [[Nonce-Reuse-Attacks]] and [[GCM]].

### Collision versus preimage

It is essential to distinguish these goals:

- Collision: find any two different inputs $x \neq y$ with $H(x) = H(y)$. Birthday bound $2^{n/2}$.
- Preimage: given a target hash $h$, find any $x$ with $H(x) = h$. Cost $2^n$.
- Second preimage: given $x$, find $y \neq x$ with $H(y) = H(x)$. Cost $2^n$ for an ideal hash.

The birthday attack only accelerates the first goal. This distinction is developed in [[Collision-Attacks]] and [[Preimage-Attacks]].

---

## Attack Mechanism

Basic birthday collision search:

- Randomly generate inputs $x_i$ and compute their hashes $h_i = H(x_i)$.
- Store each $(h_i, x_i)$ in a hash table keyed by $h_i$.
- If a new hash matches a stored one, the two inputs form a collision.
- Stop when a collision is found, expected after about $2^{n/2}$ trials.

Memory can be reduced with Floyd's cycle-finding or Pollard's rho method, which detect collisions using a sequence with tortoise and hare pointers, at the cost of some extra computation. This makes large birthday searches possible with modest memory.

---

## Step-by-Step Conceptual Demonstration

Objective: observe the birthday effect on a tiny toy hash, offline.

Dependencies: Python 3.11 standard library.

The example hashes random 2-byte inputs into an 8-bit space (so $N=256$) and watches how quickly a collision appears. The expected number of trials is about $\sqrt{256} \approx 16$ to 20, not 256.

```python
import hashlib
import secrets

def toy_hash(data):
    return hashlib.sha256(data).digest()[0]  # 8-bit output, toy only

seen = {}
for i in range(1000):
    x = secrets.token_bytes(2)
    h = toy_hash(x)
    if h in seen:
        print("collision after trials:", i + 1)
        print("inputs:", seen[h].hex(), x.hex(), "hash:", format(h, '02x'))
        break
    seen[h] = x
```

`toy_hash` keeps only one byte to create a small 8-bit output space, `secrets.token_bytes` provides local random inputs, and the loop stops on the first collision. Expected output: a collision after roughly 16 to 30 trials, though the exact number varies randomly. This is illustrative and not recorded from a verified run.

Common errors include using Python's `random` instead of `secrets` for randomness, using a full-size hash and expecting a quick collision, and misunderstanding that a collision found this way is not a chosen-prefix collision. Production limits: 8-bit outputs are educational only. A safe environment is an offline venv.

---

## Security Impact

Birthday attacks halve the collision security of hash functions, which has forced the retirement of MD5 and SHA-1 and the use of adequate output lengths. They affect digital signatures, certificate hashes, and any protocol relying on collision resistance. In nonce usage they cause catastrophic failures when a stream cipher or AEAD nonce repeats, enabling key recovery and message forgery as described in [[Nonce-Reuse-Attacks]].

---

## Detection

Birthday attacks leave no runtime trace. Defence is design-time: use hashes with sufficient output length, limit the number of items used under a fixed key or nonce, and retire algorithms whose collision resistance has been broken by construction-specific attacks. In nonce management, track and enforce nonce uniqueness so the birthday regime is never approached.

---

## Prevention and Mitigation

- Use hash functions with adequate output size: SHA-256, SHA-384, SHA-512, or SHA-3. See [[SHA-2]] and [[SHA-3]].
- Retire MD5 and SHA-1 for collision-sensitive uses. See [[MD5]] and [[SHA-1]].
- Keep nonce usage far below the birthday bound and never reuse a nonce with a key. See [[Nonce-Reuse-Attacks]], [[GCM]], and NIST SP 800-38D.
- Use randomized hashing or salting where collision sensitivity matters, and use domain separation in derived values.
- Prefer 128-bit or larger random identifiers to limit accidental collisions.

---

## Current Relevance

Birthday attacks are entirely relevant as a design constraint: they are why 256-bit hashes are used for collision resistance and why nonce budgets are limited. As practical attacks on standard hashes they are not a threat to SHA-2 or SHA-3 at full output length, because $2^{128}$ work is infeasible. They were decisive against MD5 and SHA-1 when combined with construction-specific weaknesses. They remain highly practical against systems that use too-short nonces, tags, or random identifiers.

> [!important]+ Practicality statement
>
> A generic bound, not an exploit against a secure full-length hash. Not practical against SHA-256 or SHA-3. Highly relevant to nonce and identifier sizing, where too-short random values collide in practice. Retire MD5 and SHA-1 for collision use.

---

## Related Concepts

Built on the birthday phenomenon in [[Birthday-Bound]] and [[Probability-Fundamentals]]. Leads directly to [[Collision-Attacks]] and [[Chosen-Prefix-Collision-Attacks]]. Contrasts with [[Preimage-Attacks]]. Enabled by poor sizing in [[Nonce-Reuse-Attacks]] and analyzed in [[Hash-Length-and-Security]].

---

## References

- Yuval, G. "How to Swindle Rabin." *Cryptologia*, 3(3), 1979. Accessed 2026-11-24.
- Menezes, A. J., Oorschot, P. C. van, and Vanstone, S. A. *Handbook of Applied Cryptography*, Chapter 9. CRC Press, 1996. http://cacr.uwaterloo.ca/hac/ — Accessed 2026-11-24.
- National Institute of Standards and Technology. *FIPS 180-4: Secure Hash Standard*. 2015. https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.180-4.pdf — Accessed 2026-11-24.
- National Institute of Standards and Technology. *NIST SP 800-38D: Recommendation for Block Cipher Modes of Operation: Galois/Counter Mode (GCM) and GMAC*. 2007. https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-38d.pdf — Accessed 2026-11-24.
- Stevens, M., Bursztein, E., Karpman, P., Albertini, A., and Markov, Y. "The first collision for full SHA-1." *CRYPTO 2017*, LNCS 10401, Springer, 2017. Accessed 2026-11-24.
- Katz, J. and Lindell, Y. *Introduction to Modern Cryptography*, 3rd edition, Chapter 5. CRC Press, 2020. Accessed 2026-11-24.
