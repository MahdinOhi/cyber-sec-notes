---
title: Preimage Attacks
aliases:
  - Hash Preimage Attack
  - Second Preimage Attack
tags:
  - cryptography
  - cryptanalysis
  - hash-functions
  - one-way-functions
type: attack-technique
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Preimage Attacks

> [!info]+ Key idea
>
> A preimage attack tries to find an input that produces a given hash output. For an ideal $n$-bit hash this costs about $2^n$ evaluations, far more than the $2^{n/2}$ needed for a collision. Preimage resistance is the "one-way" property of a hash and is generally much harder to break than collision resistance.

---

## Definition and Scope

Preimage resistance means that given a hash output $h$, it is computationally infeasible to find any input $x$ with $H(x) = h$. A preimage attack is any method that does this faster than the generic brute-force cost of $2^n$ for an $n$-bit hash.

A related goal is second-preimage resistance: given a specific input $x$, find a different input $y \neq x$ with $H(y) = H(x)$. For an ideal hash this also costs about $2^n$. These two properties are stronger than collision resistance and are what make hashes suitable for password storage, commitment schemes, and integrity checks where the original message is known.

> [!warning]+ Classification
>
> A preimage attack is a mathematical attack on a hash's one-way property. It differs from collision attacks, which only find any two colliding messages. A hash can be broken for collisions (MD5, SHA-1) while still resisting practical preimage attacks.

---

## Historical Background

The one-way property is foundational to hash functions and was formalized alongside the first hash constructions in the 1970s and 1980s. Generic preimage search has always been the baseline: try inputs until the target hash appears.

Preimage attacks faster than brute force have been found for weakened hash designs and reduced-round versions of MD5 and SHA-1. For example, preimage attacks on MD5 have been demonstrated with complexities around $2^{123}$ for the full compression function, which is below the generic $2^{128}$ but still far beyond practical resources. For SHA-1, full preimage attacks remain impractical. These results show that collision breaks do not automatically imply preimage breaks.

For password hashing the term "preimage attack" is often used loosely to describe cracking a password from its hash, which is usually a [[Dictionary-Attacks-Crypto|dictionary attack]] rather than a true inversion of the hash. See [[Password-Hashing]].

---

## Target Algorithms and Protocols

Preimage attacks target:

- Hash functions whose one-wayness is weakened by structural flaws, including reduced-round MD5 and SHA-1 and various legacy hashes. See [[MD5]] and [[SHA-1]].
- Password hashes, where the "input" is a password and guessing it is effectively a preimage search over a low-entropy space. See [[Password-Hashing]].
- Commitment schemes and any protocol where hiding the preimage is the security goal.
- Proof-of-work systems, where finding an input below a target is essentially a partial preimage search and the difficulty is tuned by the target.

They do not break the preimage resistance of SHA-2 or SHA-3 at full output length. See [[SHA-2]] and [[SHA-3]].

---

## Required Conditions and Attacker Capabilities

- For a generic preimage attack, about $2^n$ hash evaluations and modest storage.
- Knowledge of the target hash value $h$.
- For password cracking, a candidate list or generator and a verification hash, with cost determined by entropy and KDF cost.
- For structural preimage attacks, a differential or meet-in-the-middle technique applicable to the hash construction, plus significant computation.

No secret is needed; hashes are public functions.

---

## Mathematical and Technical Foundation

For an ideal hash with $n$-bit output, each input maps to one of $2^n$ outputs. Given a target $h$, the expected number of trials to find a preimage is:

\[ E[\text{trials}] = 2^n \]

because each attempt hits $h$ with probability $2^{-n}$. Unlike collisions, there is no quadratic speedup: the search is linear in the output space. This is the generic bound and the definition of preimage resistance for an ideal hash.

The probability of finding a preimage after $q$ random attempts is:

\[ \Pr[\text{success}] = 1 - \left(1 - 2^{-n}\right)^q \approx 1 - e^{-q/2^n} \]

To reach 50% success, $q \approx 2^n \ln 2 \approx 0.69 \cdot 2^n$.

Structural attacks try to beat this. A meet-in-the-middle preimage attack, described in [[Meet-in-the-Middle-Attacks]], splits the hash computation into two halves and matches intermediate states, reducing work for some constructions to about $2^{n/2}$ or $2^{3n/4}$ depending on structure. Differential preimage attacks guide the search using characteristics through the compression function. These are real but usually remain far above practical resources for standard hashes.

The crucial design implication is that the output length directly sets preimage strength: a 256-bit hash gives $2^{256}$ preimage work, which is why it is considered secure against both classical and quantum adversaries. Grover's algorithm can reduce generic preimage search to about $2^{n/2}$ on a quantum computer, which is why 256-bit hashes are recommended for long-term security. See [[Grover-Algorithm]].

---

## Attack Mechanism

Generic preimage search:

- Choose candidate inputs, typically sequentially or from a wordlist.
- Compute $H(x)$.
- Compare with the target $h$; stop on a match.
- Use parallel hardware to increase the number of trials per second.

Structural preimage attack:

- Find a weakness in the compression function, such as a differential characteristic or a meet-in-the-middle split.
- Construct inputs that satisfy the required structure and steer the intermediate values toward the target.
- Combine partial matches into a full preimage with work below the generic bound.

For password hashes the mechanism is a dictionary or brute-force search over the low-entropy password space, checked against the stored hash. See [[Dictionary-Attacks-Crypto]].

---

## Step-by-Step Conceptual Demonstration

Objective: find a preimage for a small toy hash by exhaustive search, offline.

Dependencies: Python 3.11 standard library.

The example uses an 8-bit truncated hash and searches over short numeric strings to find one matching a target hash. It illustrates the linear $2^n$ scaling.

```python
import hashlib

def toy_hash(s):
    return hashlib.sha256(s).digest()[0]

target_message = b"target"
target = toy_hash(target_message)

for i in range(1 << 16):
    candidate = str(i).encode()
    if toy_hash(candidate) == target:
        print("preimage found:", candidate.decode())
        print("hash:", format(target, '02x'))
        break
```

`toy_hash` truncates to 8 bits so the search is short, `target` is the hash of an invented message, and the loop searches candidates. Expected output: some numeric string whose 8-bit hash equals the target, with roughly 256 trials on average. This is illustrative and not recorded from a verified run; the found input may differ from `target_message` because 8-bit hashes have many preimages.

Common errors include expecting the found input to equal the original message — a preimage need not be unique — and using the truncated toy hash for anything real. Production limits: 8-bit outputs are educational; real hashes need full output. A safe environment is an offline venv.

---

## Security Impact

A successful preimage attack on a hash used for integrity would let an attacker construct a message matching a stored hash, breaking commitments and integrity checks. For password hashes it leads to credential compromise. Against full SHA-2 or SHA-3 no practical preimage attack exists, so the main real-world impact comes from low-entropy inputs such as passwords, not from inverting the hash.

---

## Detection

Generic preimage search leaves no runtime trace. Structural attacks are also offline. Defence is design-time: use hashes with adequate output length and, for passwords, slow salted KDFs. In password systems, monitor for offline cracking indicators such as a stolen hash database, and require strong passwords and multi-factor authentication.

---

## Prevention and Mitigation

- Use hashes with adequate output size: SHA-256 or SHA-3 for preimage resistance, and 256-bit outputs for quantum long-term security. See [[SHA-2]] and [[SHA-3]].
- Use slow, salted, memory-hard password hashing so password preimage search is expensive. See [[Argon2]] and [[Password-Hashing]].
- Avoid publishing hashes of low-entropy values where an attacker can verify guesses offline.
- Use domain separation and context in hashes used for commitments or signatures.
- Retire broken legacy hashes where structural weaknesses reduce preimage work. See [[MD5]].

---

## Current Relevance

Preimage attacks are not practical against full SHA-2 or SHA-3; their cost remains astronomical. The attack family is highly relevant to password hashing, where the input space is small enough that guessing succeeds, and to proof-of-work, where preimage-like search is the intended mechanism. Structural preimage results against reduced-round hashes are important for design but do not threaten current configurations.

> [!important]+ Practicality statement
>
> Not practical against full SHA-256, SHA-512, or SHA-3. Practical against low-entropy inputs such as passwords and in proof-of-work systems. The main defences are adequate output length and slow password hashing.

---

## Related Concepts

One of the three hash properties in [[Hash-Properties]], contrasted with [[Collision-Attacks]] and second-preimage resistance. Uses generic search from [[Brute-Force-Attacks-Crypto]] and birthday structure from [[Birthday-Attacks-Crypto]]. Related to password cracking in [[Dictionary-Attacks-Crypto]]. Quantum impact in [[Grover-Algorithm]].

---

## References

- Menezes, A. J., Oorschot, P. C. van, and Vanstone, S. A. *Handbook of Applied Cryptography*, Chapter 9. CRC Press, 1996. http://cacr.uwaterloo.ca/hac/ — Accessed 2026-11-24.
- National Institute of Standards and Technology. *FIPS 180-4: Secure Hash Standard*. 2015. https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.180-4.pdf — Accessed 2026-11-24.
- National Institute of Standards and Technology. *FIPS 202: SHA-3 Standard: Permutation-Based Hash and Extendable-Output Functions*. 2015. https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.202.pdf — Accessed 2026-11-24.
- Sasaki, Y. and Aoki, K. "Finding Preimages in Full MD5 Faster Than Exhaustive Search." *EUROCRYPT 2009*, LNCS 5479, Springer, 2009. Accessed 2026-11-24.
- Grover, L. K. "A fast quantum mechanical algorithm for database search." *Proceedings of the 28th Annual ACM Symposium on Theory of Computing*, 1996. Accessed 2026-11-24.
- Bellovin, S. M. et al. "Security Requirements for Cryptographic Hash Functions", RFC 4270. IETF, 2005. https://www.rfc-editor.org/rfc/rfc4270 — Accessed 2026-11-24.
