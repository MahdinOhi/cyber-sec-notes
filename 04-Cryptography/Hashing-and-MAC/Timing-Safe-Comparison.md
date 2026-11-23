---
title: Timing-Safe Comparison
aliases:
  - Constant-Time Comparison
  - Constant-Time Tag Verification
tags:
  - cryptography
  - implementation
  - side-channel
  - mac
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Timing-Safe Comparison

> [!info]+ Key idea
>
> Comparing a received MAC tag with the expected tag using a normal equality operator often stops at the first differing byte. That tiny timing difference can leak the tag one byte at a time. Python's `hmac.compare_digest` performs a constant-time comparison and is the correct tool for MACs, signatures, and password-derived values.

A MAC is only as strong as its verification step. The mathematics of HMAC or Poly1305 can be flawless, yet an attacker can recover the tag if the comparison that accepts or rejects it leaks information through execution time. This class of flaw is a timing side channel: the observable behaviour of the program depends on secret data in a way the designer did not intend.

This note explains how the leak arises, what constant-time comparison guarantees, how to use `hmac.compare_digest` correctly, and what pitfalls remain even after switching to a safe primitive. The broader attack family is covered in [[Timing-Attacks]] in Module 6.

## How an early-exit comparison leaks

Consider the naive Python comparison:

```python
if received_tag == expected_tag:
    accept()
```

For bytes-like objects, CPython compares byte by byte. It returns as soon as a difference is found. The time taken therefore depends on the position of the first mismatch. If the first byte differs, the comparison is very fast. If the first 15 bytes match and byte 16 differs, it takes measurably longer.

An attacker who can submit many candidate tags and measure the response time can exploit this. The attack proceeds byte by byte:

1. Fix the first byte and randomise the rest. Most attempts fail immediately. If one candidate consistently takes slightly longer, its first byte is likely correct.
2. Hold the correct first byte, vary the second byte, and repeat.
3. Continue until all 16 or 32 bytes are recovered.

For a 16-byte tag this is roughly $16 \times 256 = 4096$ attempts rather than $2^{128}$. Even when measurement noise is large, statistical averaging over many trials can recover the signal. Remote timing attacks over a network have been demonstrated repeatedly, especially in data centres where jitter is low. Local attacks and attacks in shared cloud environments are easier still.

The same issue applies to comparisons of password hashes, signature verification results, authentication tokens, and any secret value checked against attacker-controlled input.

## What constant-time means

A constant-time comparison performs the same sequence of operations regardless of where the first difference occurs. A typical implementation XORs all corresponding bytes together, ORs the results, and checks whether the accumulated value is zero:

```text
diff = 0
for i in range(n):
    diff |= a[i] XOR b[i]
return diff == 0
```

Every byte is read and combined, so the loop length does not depend on secret data. The final branch on `diff` is the same regardless of the inputs. In compiled languages the compiler must be prevented from optimising the loop into an early exit; this usually requires specific intrinsics or volatile operations. In Python, the standard library function handles the details.

Constant-time here means data-independent with respect to the contents of the compared values. It does not mean the comparison takes exactly the same number of nanoseconds on every call: scheduler noise, cache state, and interpreter behaviour still vary. The guarantee is that the variation is not correlated with the secret bytes.

## Using `hmac.compare_digest`

Python has provided `hmac.compare_digest` since version 3.3. It returns `True` if the two arguments are equal and `False` otherwise, using an implementation designed to resist timing analysis.

```python
import hashlib
import hmac
import os

key = os.urandom(32)
message = b"critical update"
tag = hmac.new(key, message, hashlib.sha256).digest()

received = tag
if hmac.compare_digest(received, tag):
    print("accepted")
else:
    print("rejected")
```

The function accepts `bytes`, `bytearray`, and `str` objects. Both arguments must be of the same type in modern Python versions, otherwise a `TypeError` is raised. For ASCII strings, the comparison operates on the encoded form; when comparing hexadecimal digests, either compare the hex strings with `compare_digest` or decode both to bytes first, but do not mix forms.

The following pattern is correct for network input:

```python
def verify_tag(received: bytes, expected: bytes) -> bool:
    if len(received) != len(expected):
        return False
    return hmac.compare_digest(received, expected)
```

Checking the length first is acceptable because tag length is normally public protocol information, not a secret. It also avoids the type mismatch problem. If tag length itself were secret, even that check would need care, but standard MACs have fixed, public lengths.

Common errors include calling `==` on `bytes`, converting one operand to a string with `.hex()` and comparing with `==`, using `secrets.compare_digest` without realising it is an alias of `hmac.compare_digest` (which is actually fine), or wrapping `compare_digest` in a helper that short-circuits before calling it.

## Why the standard library matters

Writing a constant-time comparison in pure Python is not reliable. The interpreter and the underlying C code may introduce data-dependent behaviour through string interning, hashing, or optimisations that a source-level loop cannot control. `hmac.compare_digest` is implemented in C or backed by a platform primitive specifically chosen for this purpose. Using it is both simpler and safer than a hand-written loop.

In other languages the equivalent functions are:

- OpenSSL: `CRYPTO_memcmp`
- C with libsodium: `sodium_memcmp`
- Go: `subtle.ConstantTimeCompare`
- Java: `MessageDigest.isEqual` in recent versions
- Node.js: `crypto.timingSafeEqual`
- Rust: the `subtle` crate's `ct_eq`

Do not substitute a generic library equality function unless its documentation explicitly promises data-independent behaviour.

## Beyond the comparison itself

Switching to a constant-time comparison removes one leak but does not make a protocol side-channel free.

Early rejection elsewhere can reveal the same information. If the code checks a version byte, a message type, or a tag prefix with a normal `==` before reaching the constant-time comparison, the leak remains. Audit the whole verification path, not just the final line.

Error messages must be uniform. Returning "bad tag length", "bad tag", and "bad nonce" as distinct responses lets an attacker distinguish failure causes. Log details internally if useful, but present a single generic failure to the caller.

Decryption must not happen before authentication. AEAD APIs such as `cryptography`'s AESGCM enforce this by raising `InvalidTag` and returning no plaintext. If a custom composition decrypts first and verifies afterwards, an attacker can use padding or parsing behaviour as an oracle. [[AEAD]] and [[Padding-Oracle-Vulnerabilities]] develop the point.

Password comparison deserves special mention. Verify stored password hashes with the password hashing library's own verify function, such as `argon2.PasswordHasher.verify`, rather than comparing raw hash bytes yourself. Those functions parse the stored parameters, recompute the hash, and perform the comparison in a safe way. [[Password-Storage-Design]] covers the full flow.

## Measuring the difference

A simple laboratory demonstration can make the effect visible. The following code measures the time taken by a naive comparison for a matching prefix of length zero versus length fifteen. It is illustrative and should be run only on local test data.

```python
import time

a = bytes([0]) * 16
b0 = bytes([1]) + bytes([0]) * 15     # mismatch at byte 0
b15 = bytes([0]) * 15 + bytes([1])    # mismatch at byte 15

def naive_equal(x: bytes, y: bytes) -> bool:
    return x == y

for candidate in (b0, b15):
    start = time.perf_counter()
    for _ in range(2_000_000):
        naive_equal(a, candidate)
    elapsed = time.perf_counter() - start
    print(f"mismatch position sample: {candidate.index(1)} time: {elapsed:.4f}s")
```

The printed times will differ, though the exact values depend on the machine and Python version. Replacing `naive_equal` with `hmac.compare_digest` should make the two timings much closer. Microbenchmarks are noisy; the purpose is to demonstrate the principle, not to produce a forensic measurement. No output values are asserted here because they are hardware-dependent.

## Summary

A normal equality comparison on a MAC tag exits early, and that early exit can leak the tag one byte at a time through timing. The fix is a data-independent comparison: `hmac.compare_digest` in Python, or the documented equivalent in other languages. Check lengths explicitly, keep error messages uniform, authenticate before decrypting, and use password hashing libraries' own verification functions. Constant-time comparison removes one side channel; the rest of the verification path must be audited separately.

## The mathematics of byte-by-byte recovery

Suppose a tag has $n$ bytes and the verifier's comparison stops at the first mismatch. Let $t_i$ be the expected time when the first $i$ bytes match. For most candidate tags, $t_0$ is small because byte 0 differs. If byte 0 is correct, the comparison proceeds to byte 1, and the expected time increases by the cost of one byte comparison. The difference between $t_0$ and $t_1$ may be only a few nanoseconds, but it is systematic.

An attacker submits many candidates and records the response time for each. Averaging repeated measurements reduces random noise. The candidate whose first byte is correct will show a consistently higher mean. Once byte 0 is known, the attacker fixes it and repeats for byte 1, and so on. The total number of comparisons is roughly $n \times 256$, which for a 32-byte tag is about 8192, rather than the $2^{256}$ expected from guessing the whole tag at once.

In practice the signal is obscured by network jitter, scheduling, and garbage collection. Remote attacks therefore need many more samples and work best on low-latency networks. Local attacks, shared virtualisation hosts, and serverless functions with warm execution environments are easier targets. Published research has demonstrated remote recovery of cryptographic keys through timing differences, so this is not merely theoretical.

The same structure applies to any branch that depends on secret data, not just string comparison. A password check that returns early when the username is unknown, a decryption path that fails at different stages depending on padding bytes, and a signature verifier that checks fields sequentially can all leak information in the same way.

## Underlying causes in compiled and interpreted code

Even a source-level loop that reads every byte can be optimised. A C compiler may recognise that the loop computes an equality and replace it with a library call that exits early. A Python loop over bytes invokes the interpreter for each iteration, and the timing depends on the values being compared through type dispatch and caching behaviour. This is why hand-written constant-time code is unreliable in high-level languages.

The safe approach is to call a function whose implementation was written and reviewed for this purpose. `hmac.compare_digest` uses a C implementation designed to avoid early exits and data-dependent branching. In compiled languages, use the platform's documented constant-time comparison and prevent the compiler from optimising it away, typically with intrinsics or volatile operations.

Branch prediction and cache state add further complications. Accessing a lookup table at an index derived from a secret can leak through cache timing, which is why AES implementations use dedicated instructions or bitsliced arithmetic. Constant-time comparison is one piece of a broader side-channel-resistant implementation discipline; [[Side-Channel-Attacks]] in Module 6 covers the rest.

## Testing a verification path

A structural review should confirm that no early exit occurs before the constant-time comparison. Check the order of operations in the verifier: length check, parse, recompute, compare. Only the length check is allowed to branch on attacker-controlled data that is not secret.

A dynamic test can measure timing distributions for mismatches at different byte positions. Run many thousands of trials for each position, compute the mean and standard deviation, and check for a systematic trend. The test is noisy and will not prove safety, but a clear trend is strong evidence of a bug.

Unit tests should also confirm behaviour: equal values return true, any single-byte change returns false, different lengths are rejected, and type mismatches raise an exception rather than silently comparing. Tests that only check the result and not the path can miss a timing flaw.

## Other languages, briefly

Go's `subtle.ConstantTimeCompare` returns 1 or 0 and returns immediately if lengths differ, so callers should ensure lengths are fixed or accept that length is public. OpenSSL's `CRYPTO_memcmp` compares a fixed number of bytes. Java's `MessageDigest.isEqual` was changed in modern JDKs to use a constant-time comparison. Node.js `crypto.timingSafeEqual` requires equal-length buffers. Rust's `subtle` crate provides `ct_eq` with a `ConstantTimeEq` trait. Each has documentation that should be read before use; the common mistake is assuming a generic equality function is safe.

## Why length checks are usually acceptable

`hmac.compare_digest` raises a `TypeError` if its arguments are of different types, and mismatched lengths can behave differently across Python versions. Checking `len(received) == len(expected)` before calling it is therefore good engineering. This check reveals the length of the expected tag, but MAC tag lengths are fixed by the protocol and public, so no secret is exposed. The same reasoning applies to comparing a username or a version number: these are not secret values.

The rule changes if the value being compared is itself secret and variable-length, which is rare in cryptographic protocols. In that case even the length must be hidden, and the comparison function must be designed to accept a fixed maximum length and process all bytes regardless. Standard MAC and signature formats avoid this situation by fixing output lengths.

## Common code-review findings

Reviews frequently find a constant-time comparison at the end of a function preceded by a chain of ordinary comparisons on secret-derived values. For example, a token verifier may compare a prefix with `==` to select a key, then use `compare_digest` for the final tag. The early comparison still leaks. The fix is either to make every check data-independent or to ensure that the early values are public.

Another finding is a custom helper that converts bytes to integers and compares with `==`. Integer comparison in Python short-circuits on the first differing bit and is not constant-time. Converting to hexadecimal strings and comparing those with `==` is no better. Only a function documented as constant-time should be used.

A third finding is swallowing the exception raised by a verification API and returning a detailed reason to the caller. This creates an oracle even if the underlying comparison is perfect. Keep failure handling uniform: one exception type, one user-facing message, and one audit event.

## Constant-time does not mean secret-free

A constant-time comparison hides the position of the first difference. It does not hide whether the values were equal in the first place, because the caller necessarily branches on the boolean result. That is fine: acceptance or rejection is public by design. It also does not hide the length of the expected value, which is why length checks are acceptable when the length is fixed by the protocol.

The comparison is one component of a larger verification path. Recomputing the expected tag must also avoid secret-dependent branches. HMAC and AEAD implementations are designed with this in mind, but a custom construction may not be. If the verifier selects a key based on a secret-derived value, or iterates a number of times that depends on secret data, the constant-time comparison at the end does not repair the earlier leak.

## A note on compiled languages

In C, a hand-written loop can be optimised into an early-exit comparison. Even using a XOR accumulator, the compiler may reorder operations or introduce branches through vectorisation. The portable solution is a library function such as `CRYPTO_memcmp`, which is implemented with assembly or intrinsics specifically chosen for data independence. Marking a variable volatile is not a sufficient substitute on all compilers. Rust's `subtle` crate uses compiler barriers for the same reason.

## References

- [Python `hmac` module documentation, `compare_digest`](https://docs.python.org/3/library/hmac.html#hmac.compare_digest) — Python Software Foundation, current. Accessed 2026-11-24.
- [RFC 2104: HMAC: Keyed-Hashing for Message Authentication](https://www.rfc-editor.org/rfc/rfc2104) — H. Krawczyk, M. Bellare, R. Canetti, IETF, February 1997. Accessed 2026-11-24.
- [Cache Attacks and Countermeasures: the Case of AES](https://www.iacr.org/archive/ct-rsa2006/38600101/38600101.pdf) — D. Osvik, A. Shamir, E. Tromer, CT-RSA 2006, LNCS 3860, 2006. Accessed 2026-11-24.
- [Remote Timing Attacks Are Practical](https://www.usenix.org/legacy/events/sec03/tech/full_papers/brumley/brumley.pdf) — D. Brumley, D. Boneh, USENIX Security Symposium, 2003. Accessed 2026-11-24.
- [OpenSSL `CRYPTO_memcmp` documentation](https://docs.openssl.org/master/man3/CRYPTO_memcmp/) — OpenSSL Project, current. Accessed 2026-11-24.
- [Go `crypto/subtle` documentation](https://pkg.go.dev/crypto/subtle) — Go Authors, current. Accessed 2026-11-24.
