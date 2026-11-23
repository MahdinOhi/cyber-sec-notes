---
title: Timing-Safe Comparison Failures
aliases:
  - Non-Constant-Time Comparison
  - Early-Exit Comparison Attack
tags:
  - cryptography
  - cryptanalysis
  - implementation
  - side-channels
type: attack-technique
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Timing-Safe Comparison Failures

> [!info]+ Key idea
>
> Comparing a secret with user input using a normal loop that exits at the first mismatch leaks how many leading bytes matched. An attacker can exploit this timing difference to recover the secret byte by byte. Constant-time comparison functions remove the leak.

---

## Definition and Scope

A timing-safe comparison failure occurs when code compares secret data such as a MAC, token, password hash, or API key using a comparison that returns early on a mismatch. The time taken depends on the position of the first difference, which reveals a prefix of the secret.

This is an implementation failure and a specific form of [[Timing-Attacks]]. It is not an algorithm weakness: HMAC and MACs are secure, but verifying them with a naive comparison undermines them. See [[HMAC]] and [[Timing-Safe-Comparison]].

> [!warning]+ Classification
>
> The comparison operation, not the cryptographic primitive, leaks. All examples here use local toy values and simulated timing, never real systems.

---

## Historical Background

Early-exit timing leaks have been known since the broader study of timing attacks began in the 1990s. They became a practical concern for web applications and protocols where an attacker can send many guesses and measure response time. Standard libraries responded by providing constant-time comparison primitives: Python's `hmac.compare_digest`, Go's `crypto/subtle.ConstantTimeCompare`, OpenSSL's `CRYPTO_memcmp`, and similar functions in other languages.

The Lucky Thirteen attack showed that even protocols with uniform error messages could leak padding information through timing variations, which is closely related to how comparisons and checks are implemented. See [[Lucky-Thirteen]] and [[Insecure-Error-Handling]].

---

## Target Algorithms and Protocols

Timing-unsafe comparisons affect:

- HMAC and MAC tag verification. See [[HMAC]], [[GMAC]], and [[Poly1305]].
- Authentication tokens, session cookies, CSRF tokens, and API keys in web applications.
- Password hash comparisons during login. See [[Password-Hashing]].
- Signature verification and certificate checks where comparison timing is observable.
- Any equality check involving a secret value.

They do not indicate a flaw in the MAC or hash algorithm itself.

---

## Required Conditions and Attacker Capabilities

- A remote or local interface that compares a secret with attacker-supplied input.
- Ability to measure comparison time with enough precision and repeat many times.
- Ability to submit guesses and observe timing differences.
- Some control over the input so the attacker can fix a prefix and vary one byte.

Remote attacks need many samples to overcome network jitter, but they are feasible, as shown by Brumley and Boneh. See [[Timing-Attacks]].

---

## Mathematical and Technical Foundation

A naive comparison works like this (illustrative pseudocode, not runnable code):

```text
for i in range(len(a)):
    if a[i] != b[i]:
        return False
return True
```

The number of iterations equals the length of the matching prefix plus one. If each iteration takes a small time $t$, the total time for a guess with a matching prefix of length $\ell$ is approximately:

\[ T(\ell) \approx T_0 + \ell \cdot t \]

The guess with the longest matching prefix takes the most time. An attacker recovers the secret one byte at a time: for each position, try all possible byte values while keeping the known prefix fixed, and choose the byte that maximizes response time.

A constant-time comparison instead processes every byte regardless of differences (illustrative pseudocode):

```text
diff = 0
for i in range(len(a)):
    diff |= a[i] ^ b[i]
return diff == 0
```

Here every iteration runs, and the final result is derived from an accumulated value. The time is independent of where the mismatch occurred, eliminating the leaked prefix length. In practice, library implementations also guard against compiler optimizations that might reintroduce early exits, so developers should use vetted functions rather than writing their own.

> [!note]+ Compiler caution
>
> Hand-written constant-time loops can be optimized by compilers into branches. Using a standard library function is safer because such functions are written and tested to resist this.

---

## Attack Mechanism

- Identify a comparison involving a secret where timing is observable.
- Send guesses with a fixed known prefix and one varying byte.
- Measure response time across many repetitions per guess.
- Choose the byte with the highest average time as the next secret byte.
- Extend the known prefix and repeat until the full secret is recovered.
- Verify the recovered secret against the authentication check.

---

## Step-by-Step Conceptual Demonstration

Objective: show how early-exit comparison leaks a prefix and how constant-time comparison hides it, offline.

Dependencies: Python 3.11 standard library.

The example simulates comparison time by counting iterations rather than using real clocks, making the difference clear and deterministic.

```python
secret = b"TOKEN123"

def naive_compare(a, b):
    iterations = 0
    for x, y in zip(a, b):
        iterations += 1
        if x != y:
            break
    return iterations

def constant_time_compare(a, b):
    if len(a) != len(b):
        return 0
    diff = 0
    for x, y in zip(a, b):
        diff |= x ^ y
    return len(a)

guess_a = b"TOKEN000"
guess_b = b"XXXXXXXX"
print("naive iterations, good prefix:", naive_compare(secret, guess_a))
print("naive iterations, wrong prefix:", naive_compare(secret, guess_b))
print("constant-time iterations:", constant_time_compare(secret, guess_a), constant_time_compare(secret, guess_b))
```

`naive_compare` counts iterations until the first mismatch; `constant_time_compare` always processes all bytes. Expected output: more iterations for the good prefix in the naive case and equal counts for the constant-time case. This is illustrative and not recorded from a verified run.

Common errors include rolling a custom constant-time function that a compiler optimizes and comparing unequal lengths without care, since length itself can leak information. Production limits: use library functions such as `hmac.compare_digest`. A safe environment is an offline venv.

---

## Security Impact

A successful timing attack recovers MACs, tokens, or password-derived values, enabling authentication bypass and forgery. Because it can be remote and requires no special access, it is a practical threat to web applications and network protocols.

---

## Detection

Detection is difficult at runtime because the leak is statistical. Proactive code review should flag any comparison involving secrets that is not a constant-time primitive. Statistical testing can compare response-time distributions for guesses with different matching prefixes. Static analysis tools can detect suspicious comparison loops.

---

## Prevention and Mitigation

- Use constant-time comparison functions: `hmac.compare_digest` in Python, `crypto/subtle.ConstantTimeCompare` in Go, `CRYPTO_memcmp` in OpenSSL. See [[Timing-Safe-Comparison]].
- Avoid early exits and secret-dependent branches in verification code.
- Avoid exposing timing differences through error handling; keep responses uniform. See [[Insecure-Error-Handling]].
- Add rate limiting and noise where remote timing is a concern, though these are secondary defences.
- Treat token and MAC verification as security-critical code requiring careful review.

---

## Current Relevance

Timing-safe comparison failures are highly practical and remain common in application code, even when the underlying cryptography is strong. They are entirely preventable with standard library functions. Awareness has improved, but new frameworks and custom code reintroduce the bug regularly.

> [!important]+ Practicality statement
>
> Highly practical against naive comparisons, including remotely. Not a threat when vetted constant-time comparison functions are used. The defence is library constant-time primitives and uniform error handling.

---

## Related Concepts

A concrete form of [[Timing-Attacks]] and a member of the [[Side-Channel-Attacks]] family. Related to [[Insecure-Error-Handling]] and [[Padding-Oracle-Attacks]]. Applies to [[HMAC]], [[Timing-Safe-Comparison]], and token verification in `07-Web-Security/`.

---

## References

- Kocher, P. C. "Timing Attacks on Implementations of Diffie-Hellman, RSA, DSS, and Other Systems." *CRYPTO '96*, LNCS 1109, Springer, 1996. Accessed 2026-11-24.
- Brumley, D. and Boneh, D. "Remote Timing Attacks are Practical." *USENIX Security Symposium*, 2003. Accessed 2026-11-24.
- Python Software Foundation. *hmac.compare_digest documentation*. https://docs.python.org/3/library/hmac.html#hmac.compare_digest — Accessed 2026-11-24.
- Go Project. *crypto/subtle package documentation*. https://pkg.go.dev/crypto/subtle — Accessed 2026-11-24.
- AlFardan, N. J. and Paterson, K. G. "Lucky Thirteen: Breaking the TLS and DTLS Record Protocols." *IEEE Symposium on Security and Privacy*, 2013. Accessed 2026-11-24.
- MITRE. *CWE-208: Observable Timing Discrepancy*. https://cwe.mitre.org/data/definitions/208.html — Accessed 2026-11-24.
