---
title: Brute-Force Attacks in Cryptography
aliases:
  - Exhaustive Key Search
  - Exhaustive Search Attack
tags:
  - cryptography
  - cryptanalysis
  - brute-force
  - key-search
type: attack-technique
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Brute-Force Attacks in Cryptography

> [!info]+ Key idea
>
> A brute-force attack tries every possible key until one works. It needs no cleverness about the algorithm — only time. The size of the key space and the cost of testing one candidate determine whether exhaustive search is feasible, which is why key length is the first line of defence in cryptography.

---

## Definition and Scope

A brute-force, or exhaustive, attack searches the entire key space systematically. For a key of $k$ bits there are $2^k$ possible keys, and the attacker tests them one by one until the correct one is found. On average this takes $2^{k-1}$ trials; in the worst case it takes all $2^k$.

Brute force is a generic attack: it applies to any cipher regardless of its internal design. That makes it the baseline against which all other attacks are measured. A cryptanalytic attack is only interesting if it beats brute force. The attack is purely a matter of computational resources, not a weakness in the algorithm's mathematics — though an algorithm with a small key space is mathematically weak because brute force becomes practical.

Two variants are worth distinguishing. Exhaustive key search tries all keys. Password guessing (covered in [[Dictionary-Attacks-Crypto]]) tries likely passwords first and is far more effective against human-chosen secrets because people pick predictable values.

> [!warning]+ Authorized use only
>
> Brute-force demonstrations in this note use toy keys and small key spaces running locally. Never run password or key crackers against systems you do not own or have explicit written permission to test.

---

## Historical Background

Exhaustive search has always been the obvious fallback when no smarter attack is known. Its modern fame comes from DES. When the Data Encryption Standard was published in 1977 with a 56-bit key, critics including Whitfield Diffie and Martin Hellman argued that $2^{56}$ operations was within reach of government resources and perhaps of organized crime within a decade. Their 1977 paper described a brute-force searching machine and estimated its cost.

Events proved the critics right. In 1998 the Electronic Frontier Foundation built Deep Crack, a custom machine that broke a DES-encrypted message in about 56 hours by trying keys in parallel. In 1999 it did so in under a day in a combined effort with distributed computing. These results ended any claim that DES was adequate and accelerated the transition to AES, which supports 128-bit keys and beyond.

The same logic applies to export controls of the 1990s: deliberately weakened "export-grade" keys (for example 40-bit RC4 or 512-bit RSA) were brute-forceable and were abandoned. The history of brute force is therefore a history of key sizes growing as computation got cheaper.

---

## Target Algorithms and Protocols

Brute force applies in principle to every symmetric key, private key, password-derived key, token, and nonce. In practice it is relevant when:

- The key space is small, such as DES's 56 bits, 40-bit export ciphers, or a 4-digit PIN.
- The secret is derived from a human password with low entropy, where guessing common values succeeds long before the full space is searched. See [[Dictionary-Attacks-Crypto]].
- An implementation truncates a key or accepts a legacy short key.
- An offline verification oracle exists: the attacker can test guesses quickly without interacting with a remote service, for example against a captured password hash or an encrypted file.

It is not relevant against a correctly configured 128-bit or 256-bit symmetric key, a 2048-bit RSA key, or a well-derived key from a high-entropy source. The work required is astronomically beyond available resources.

---

## Required Conditions and Attacker Capabilities

- Model: typically ciphertext-only plus knowledge of the algorithm and a way to recognize a correct guess. To verify a guess the attacker needs a check: known plaintext, a padding format, a hash to compare, or a protocol response.
- Data: at least one ciphertext, ideally with a known plaintext prefix or a valid-format check.
- Resources: many parallel processors, and for some attacks dedicated hardware (GPUs, FPGAs, or ASICs).
- Time: measured in key trials per second multiplied by the fraction of the space searched.

The critical concept is the verification oracle. If every guess produces a distinguishable "right or wrong" answer offline, search is purely a hardware problem. If verification requires one network request per guess, rate limiting and lockout can stop the attack.

---

## Mathematical and Technical Foundation

For a $k$-bit key the key space has size $2^k$. If an attacker can test $r$ keys per second, the expected time to success is:

\[ T_{\text{avg}} = \frac{2^{k-1}}{r} \text{ seconds} \]

The worst case is $2^k / r$. Suppose an attacker can test one billion keys per second ($r = 10^9 \approx 2^{30}$). Then:

\[ T_{\text{avg}} = \frac{2^{k-1}}{2^{30}} = 2^{k-31} \text{ seconds} \]

For a 40-bit key this is $2^{9} = 512$ seconds, about 8.5 minutes. For a 56-bit key it is $2^{25}$ seconds, roughly 1.1 years on that single machine, but trivially parallelized across many machines. For a 128-bit key it is $2^{97}$ seconds, vastly longer than the age of the universe. This arithmetic is the entire reason key length matters.

Password-based keys add the idea of entropy. A password chosen from a dictionary of $D$ words has at most $\log_2 D$ bits of entropy, regardless of how long the derived key is. Key derivation functions such as PBKDF2, bcrypt, scrypt, and Argon2 deliberately slow each guess to raise the cost of $r$, a defence developed in [[Password-Hashing]].

> [!note]+ Brute force vs meet-in-the-middle
>
> Exhaustive search over two independently keyed operations can sometimes be beaten by a time-memory trade-off that searches the two halves separately. That is the [[Meet-in-the-Middle-Attacks]] technique, which reduces time at the cost of large memory.

---

## Attack Mechanism

- Obtain a target and a verification condition, such as a known plaintext-ciphertext pair or a correctly formatted decrypted block.
- Enumerate candidate keys in a defined order across the key space.
- For each candidate, perform a trial decryption or encryption and compare the result with the verification condition.
- If the result matches, accept the candidate, then confirm against additional data to avoid false positives.
- Stop when the correct key is found or resources are exhausted.

Parallelization is straightforward because different key ranges are independent. GPUs thousands of cores, FPGAs custom logic, and distributed networks of machines all reduce wall-clock time. The only limit is memory and the cost of the verification step.

---

## Step-by-Step Conceptual Demonstration

Objective: brute-force a tiny toy key fully offline to see the exponential scaling.

Dependencies: Python 3.11 standard library only. No packages, no network.

The example searches a 12-bit numeric key space (4096 possibilities) for a key that unlocks a toy check. It is deliberately small so it finishes instantly. This is an educational toy, not a secure system.

```python
KEY_SPACE = 1 << 12  # 4096 toy keys, insecure on purpose
TARGET = 0b101101010011

def check(candidate):
    # A toy verification oracle: real systems use a MAC or known plaintext.
    return (candidate * 2654435761) & 0xFFF == TARGET

found = None
for key in range(KEY_SPACE):
    if check(key):
        found = key
        break

print("found key:", found)
print("trials:", None if found is None else found + 1)
```

`KEY_SPACE` sets how many candidates are tried, `check` stands in for a verification oracle, and the loop enumerates keys. Expected output: a single key value and the number of trials, which will be somewhere between 1 and 4096. This output is illustrative and not recorded from a verified run.

To see scaling, change `KEY_SPACE` to $1 \ll 16$ and observe that the work grows by a factor of 16. Doubling the key length squares the work. Common errors include integer overflow assumptions in languages other than Python and mistaking the toy check for real authentication. Production limitations: never implement key checks this way; use a constant-time MAC, and never trust brute-force "success" from a single weak check.

A safe local test environment is an offline Python venv with no network. Do not point such scripts at remote logins or captured credentials from real services.

---

## Security Impact

A successful brute-force attack recovers the key and therefore all confidentiality and integrity protected by it. For DES and export-grade ciphers this was a real and decisive break. For password-derived keys it lets an attacker offline-test guesses at high speed, leading to account takeover and data exposure.

The broader impact is that key length and secret entropy are security parameters, not implementation details. Underestimating them has repeatedly turned theoretically sound systems into practical failures.

---

## Detection

Brute force against an online service leaves recognizable traces: a high rate of failed authentication attempts, many requests from one source or a distributed set, constant timing across attempts, and repeated use of common passwords. Defences include rate limiting, exponential backoff, account lockout, CAPTCHA, and monitoring of failure rates. See `02-System-Security/` for detection engineering material.

Brute force against offline data (an encrypted file or stolen hash dump) leaves no runtime trace at all. The only defence is to make each guess slow and expensive (password hashing with high work factors and memory hardness) and to choose high-entropy secrets.

---

## Prevention and Mitigation

- Use adequate key lengths: at least 128 bits for symmetric encryption, 2048 bits or more for RSA, and standard curve sizes for ECC. Follow NIST SP 800-57 and current IETF guidance.
- Derive keys from high-entropy sources using [[Secure-Random-Number-Generation]]; never from human passwords without a slow KDF.
- Use password hashing with Argon2id, scrypt, bcrypt, or PBKDF2 with calibrated work factors for stored credentials. See [[Argon2]] and [[Password-Hashing]].
- Rate-limit and monitor online guessing, and add multi-factor authentication so one guessed password is not enough.
- Retire legacy algorithms with small keys (DES, 40-bit RC4, 512-bit RSA) everywhere. See [[Data-Encryption-Standard]].

---

## Current Relevance

Brute force is not practical against properly chosen modern keys. A 128-bit AES key, a 256-bit key, or a 2048-bit RSA key cannot be exhausted by any foreseeable classical computer, and Grover's algorithm on a quantum computer only squares the work for symmetric keys, which is why 256-bit symmetric keys are considered quantum-resistant. See [[Grover-Algorithm]].

It remains highly practical in two situations: small or legacy keys, and low-entropy human passwords guessed offline. These are configuration and design failures rather than flaws in modern algorithms.

> [!important]+ Practicality statement
>
> Not practical against current secure configurations with standard key sizes. Practical against legacy short keys and weak passwords. The fix is longer keys, high-entropy secrets, slow KDFs, and rate limiting — not a new cipher.

---

## Related Concepts

Builds on [[Keys-and-Keyspaces]] and [[Computational-Security]] from Module 1. Contrasts with [[Meet-in-the-Middle-Attacks]] and [[Differential-Cryptanalysis]]. Applied to human secrets in [[Dictionary-Attacks-Crypto]] and [[Password-Hashing]].

---

## References

- Diffie, W. and Hellman, M. E. "Exhaustive Cryptanalysis of the NBS Data Encryption Standard." *IEEE Computer*, 10(6), 1977. Accessed 2026-11-24.
- Electronic Frontier Foundation. "Cracking DES: Secrets of Encryption Research, Wiretap Politics & Chip Design." O'Reilly Media, 1998. https://www.eff.org/descracker — Accessed 2026-11-24.
- National Institute of Standards and Technology. *NIST SP 800-57 Part 1 Revision 5: Recommendation for Key Management*. 2020. https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-57pt1r5.pdf — Accessed 2026-11-24.
- National Institute of Standards and Technology. *SP 800-63B: Digital Identity Guidelines, Authentication and Authenticator Management*. 2017. https://pages.nist.gov/800-63-3/sp800-63b.html — Accessed 2026-11-24.
- Menezes, A. J., Oorschot, P. C. van, and Vanstone, S. A. *Handbook of Applied Cryptography*, Chapter 1. CRC Press, 1996. http://cacr.uwaterloo.ca/hac/ — Accessed 2026-11-24.
- Kaliski, B. and RSA Laboratories. *PKCS #5: Password-Based Cryptography Specification Version 2.0*, RFC 2898. IETF, 2000. https://www.rfc-editor.org/rfc/rfc2898 — Accessed 2026-11-24.
