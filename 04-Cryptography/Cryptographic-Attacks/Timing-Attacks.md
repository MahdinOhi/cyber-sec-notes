---
title: Timing Attacks
aliases:
  - Timing Side-Channel Attack
  - Time-Based Cryptanalysis
tags:
  - cryptography
  - cryptanalysis
  - side-channels
  - implementation
type: attack-technique
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Timing Attacks

> [!info]+ Key idea
>
> A timing attack infers secrets by measuring how long cryptographic operations take. If execution time depends on secret data — through early exits, data-dependent branches, or variable-time instructions — repeated measurements can reveal the key. Timing attacks are dangerous because they can often be mounted remotely.

---

## Definition and Scope

A timing attack is a side-channel attack that exploits variations in execution time. When a cryptographic routine's running time depends on secret values, an attacker who can measure that time accurately can statistically infer the secrets.

Timing attacks are implementation failures, not algorithm flaws. The mathematics of RSA or AES may be sound while the code leaks through, for example, a modular exponentiation loop whose iterations depend on the bits of the private exponent. They are part of the [[Side-Channel-Attacks]] family and can be combined with protocol leaks such as padding oracles.

> [!warning]+ Classification
>
> Timing attacks target how code is written and compiled. The defence is constant-time programming, not changing the algorithm. They can be remote, which makes them more accessible than physical side channels.

---

## Historical Background

Paul Kocher introduced timing attacks in 1996, showing that the time taken by RSA decryption and Diffie-Hellman exponentiation could reveal private exponents. His insight was that modular multiplication implementations often took different amounts of time for different operands, creating a measurable signal.

A major step toward practical remote attacks came in 2003 when David Brumley and Dan Boneh demonstrated a remote timing attack against OpenSSL's RSA implementation over a network, showing that network jitter could be overcome with enough samples. In 2013 the Lucky Thirteen attack used timing differences in TLS CBC padding checks to recover plaintext, blending timing with a padding oracle. See [[Lucky-Thirteen]] and [[Padding-Oracle-Attacks]].

The response was a systematic move toward constant-time cryptographic libraries. Modern libraries such as OpenSSL, Go's crypto package, and the `cryptography` Python package take constant-time design seriously.

---

## Target Algorithms and Protocols

Timing attacks target:

- RSA and Diffie-Hellman implementations using variable-time modular exponentiation. See [[RSA-Modular-Exponentiation]] and [[Diffie-Hellman-Key-Exchange]].
- Signature schemes where comparison or verification exits early on a mismatch. See [[Timing-Safe-Comparison-Failures]].
- CBC padding checks and MAC verification where success and failure take different times. See [[Padding-Oracle-Attacks]].
- OpenSSL and other libraries in versions that used sliding-window exponentiation or table lookups indexed by secrets.
- Web applications that compare tokens, cookies, or HMACs with a naive loop. See [[HMAC]].

They do not depend on the algorithm being weak; even AES can leak through table lookups, though constant-time AES using hardware instructions (AES-NI) avoids this.

---

## Required Conditions and Attacker Capabilities

- Ability to measure operation time with sufficient precision, locally or remotely.
- Many samples to average out noise; remote attacks may need thousands to millions of measurements.
- Knowledge of the implementation or at least a leakage model.
- A way to trigger the same secret-dependent operation repeatedly with chosen inputs.
- For remote attacks, enough network stability or statistical techniques to separate signal from jitter.

---

## Mathematical and Technical Foundation

The timing attack treats the measured time $T$ as a random variable whose mean depends on a secret bit or value. If a branch executes additional work when a secret bit is 1, then:

\[ \mathbb{E}[T \mid b=1] - \mathbb{E}[T \mid b=0] = \Delta \]

where $\Delta$ is the extra time. Even if $\Delta$ is tiny relative to noise, averaging over many samples reveals it. The attacker guesses a secret bit, partitions measurements according to the guessed condition, and compares the means.

For modular exponentiation, the square-and-multiply algorithm processes the bits of the exponent $d$:

\[ \text{for each bit of } d:\quad \text{square};\ \text{if bit is 1 then multiply} \]

If multiplication takes measurably longer than squaring, the pattern of long and short operations reveals the bits of $d$. In practice implementations use windowing and blinding, which complicate but do not eliminate the leak if the underlying operations are variable time.

Statistical tools include the mean difference test, correlation, and more advanced methods that model the full distribution. The same correlation framework as in [[Side-Channel-Attacks]] applies:

\[ \rho = \frac{\sum_i (x_i - \bar{x})(y_i - \bar{y})}{\sqrt{\sum_i (x_i - \bar{x})^2}\ \sqrt{\sum_i (y_i - \bar{y})^2}} \]

where $x_i$ is the predicted timing class for a key guess and $y_i$ is the measured time.

> [!note]+ Constant-time principle
>
> Constant-time code executes the same sequence of operations regardless of secret values. It avoids secret-dependent branches, secret-dependent memory addresses, and variable-time instructions. This removes the timing signal at its source.

---

## Attack Mechanism

- Identify an operation whose time depends on a secret, such as a comparison loop or exponentiation step.
- Trigger the operation many times with varied inputs while measuring elapsed time.
- For each candidate secret value, predict which measurements should be slower.
- Correlate predictions with measurements and select the best candidate.
- Recover secret bits incrementally, using each recovered bit to refine subsequent measurements.
- Verify the recovered key against a known pair or signature.

---

## Step-by-Step Conceptual Demonstration

Objective: simulate leaking timing from a naive comparison and recover a secret byte, offline.

Dependencies: Python 3.11 standard library.

The example models a comparison that stops at the first mismatching byte, so more matching bytes mean more time. By measuring many guesses the attacker learns the secret byte by byte. This is local and uses invented values only.

```python
import random
import time

secret = bytes([0x41, 0x42, 0x43, 0x44])

def leaking_compare(a, b):
    # Educational toy: early-exit comparison, not constant time.
    for x, y in zip(a, b):
        if x != y:
            return False
        time.sleep(0.0002)  # exaggerate per-byte cost for visibility
    return len(a) == len(b)

def measure(guess):
    samples = []
    for _ in range(3):
        start = time.perf_counter()
        leaking_compare(guess, secret)
        samples.append(time.perf_counter() - start)
    return sum(samples) / len(samples)

recovered = bytearray()
for pos in range(len(secret)):
    best_byte, best_time = None, -1
    for candidate in range(256):
        guess = bytes(recovered) + bytes([candidate]) + bytes(len(secret) - pos - 1)
        t = measure(guess)
        if t > best_time:
            best_time, best_byte = t, candidate
    recovered.append(best_byte)

print("recovered:", bytes(recovered).hex())
```

`leaking_compare` exits early on a mismatch, `measure` averages noisy timings, and the outer loop recovers bytes sequentially. Expected output: `41424344`, the secret in hex. This is illustrative and not recorded from a verified run; the exaggerated sleep makes it reliable locally.

Common errors include using too few samples and assuming network timing is as clean as local timing. Production limits: real systems must use constant-time comparison such as `hmac.compare_digest` or `crypto/subtle.ConstantTimeCompare`. See [[Timing-Safe-Comparison-Failures]]. A safe environment is an offline venv.

---

## Security Impact

A successful timing attack recovers private keys or passwords, compromising confidentiality, authentication, and signatures. Because the attack can be remote and requires no physical access, it is a serious threat to servers and web applications. Historical attacks against OpenSSL and TLS showed that real deployments were vulnerable.

---

## Detection

Timing side channels are detected by measuring whether execution time varies with secret-dependent inputs. Statistical tests compare timing distributions across different secret values. In deployed systems, monitoring for many repeated requests with carefully varied inputs can hint at timing probing, but detection is unreliable. The primary approach is proactive code review and testing with tools that flag secret-dependent branches and memory access.

---

## Prevention and Mitigation

- Use constant-time comparison functions such as `hmac.compare_digest` in Python or `crypto/subtle` in Go. See [[Timing-Safe-Comparison-Failures]].
- Write constant-time cryptographic code: no secret-dependent branches or table indices.
- Use hardware acceleration such as AES-NI and constant-time libraries like OpenSSL's current releases.
- Apply RSA blinding, which randomizes the exponentiation input so timing correlates with random values rather than the key.
- Ensure success and failure paths take the same time, including error handling and padding checks.
- Use authenticated encryption so timing leaks in padding do not expose plaintext. See [[AEAD]].

---

## Current Relevance

Timing attacks are highly practical against poorly implemented code and remain a real threat in web applications and older cryptographic libraries. They are largely mitigated in current maintained libraries that use constant-time primitives and blinding. The Lucky Thirteen family shows that even well-designed protocols can reintroduce timing leaks through implementation details, so constant-time discipline remains essential.

> [!important]+ Practicality statement
>
> Highly practical against variable-time implementations and naive comparisons, including remotely. Not effective against constant-time libraries with blinding. The defence is careful implementation, not a different algorithm.

---

## Related Concepts

A member of the [[Side-Channel-Attacks]] family alongside [[Cache-Attacks]] and [[Power-Analysis]]. Realized in [[Lucky-Thirteen]] and often used for [[Padding-Oracle-Attacks]]. Defended by [[Timing-Safe-Comparison-Failures]] and [[Insecure-Error-Handling]]. Related to remote oracle behaviour in [[Chosen-Ciphertext-Attacks-Crypto]].

---

## References

- Kocher, P. C. "Timing Attacks on Implementations of Diffie-Hellman, RSA, DSS, and Other Systems." *CRYPTO '96*, LNCS 1109, Springer, 1996. Accessed 2026-11-24.
- Brumley, D. and Boneh, D. "Remote Timing Attacks are Practical." *USENIX Security Symposium*, 2003. Accessed 2026-11-24.
- AlFardan, N. J. and Paterson, K. G. "Lucky Thirteen: Breaking the TLS and DTLS Record Protocols." *IEEE Symposium on Security and Privacy*, 2013. Accessed 2026-11-24.
- Python Software Foundation. *hmac.compare_digest documentation*. https://docs.python.org/3/library/hmac.html#hmac.compare_digest — Accessed 2026-11-24.
- OpenSSL Project. *OpenSSL documentation*. https://docs.openssl.org/ — Accessed 2026-11-24.
- Menezes, A. J., Oorschot, P. C. van, and Vanstone, S. A. *Handbook of Applied Cryptography*, Chapter 14. CRC Press, 1996. http://cacr.uwaterloo.ca/hac/ — Accessed 2026-11-24.
