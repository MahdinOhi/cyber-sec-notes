---
title: Authentication Failure Handling
aliases:
  - InvalidTag Handling
  - AEAD Failure Semantics
tags:
  - cryptography
  - symmetric
  - implementation
type: implementation
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Authentication Failure Handling

> [!info]+ Key idea
>
> A failed AEAD tag check means the record is unusable. Never release plaintext, never fall back to unauthenticated decryption, and never reveal why verification failed. RFC 5116 models decryption as returning plaintext or a single FAIL symbol.

## Introduction

The most dangerous moment in an AEAD implementation is the moment verification fails. The code has already computed candidate plaintext, and it is tempting to log the reason, return a detailed error, retry with different parameters, or continue with partially verified data. Each of those choices can create an oracle that an attacker uses to learn secrets ([[Padding-Oracle-Vulnerabilities]]).

RFC 5116 defines authenticated decryption with exactly two outcomes: the plaintext, or a special FAIL symbol. There is no "wrong AAD" failure, no "corrupted ciphertext" failure, and no partial output. This note explains how to implement that discipline in Python with the `cryptography` library.

## Why detailed failure information is dangerous

Suppose a server returns one message when the tag is wrong and another when the AAD is wrong. An attacker can use the difference to test guesses about authenticated metadata. Suppose decryption returns plaintext from `update()` before the tag has been checked at `finalize()`. An attacker can observe how the application behaves with that unverified data and learn from it.

Even timing is a channel. RFC 5246 requires TLS implementations to process correct and incorrect padding in essentially the same time, because the difference was exploitable in practice. The same principle applies to tag comparison: use a constant-time comparison such as `hmac.compare_digest`.

The rule is: one generic failure, uniform processing, no plaintext.

## High-level APIs

`AESGCM`, `ChaCha20Poly1305`, `AESCCM`, `AESGCMSIV`, and `AESSIV` all append the tag to the ciphertext and raise `cryptography.exceptions.InvalidTag` from `decrypt()` when verification fails. The exception does not distinguish wrong key, wrong nonce, wrong AAD, or modified ciphertext. That is exactly what a secure API should do.

```python
import secrets
from cryptography.exceptions import InvalidTag
from cryptography.hazmat.primitives.ciphers.aead import AESGCM, ChaCha20Poly1305


def open_record(aead, key, nonce, sealed, aad):
    try:
        return aead.decrypt(nonce, sealed, aad)
    except InvalidTag:
        return None


key = secrets.token_bytes(32)
nonce = secrets.token_bytes(12)
aead = AESGCM(key)
sealed = aead.encrypt(nonce, b"important", b"context")

assert open_record(aead, key, nonce, sealed, b"context") == b"important"
assert open_record(aead, key, nonce, sealed, b"wrong") is None
```

Objective: decrypt a record with a single generic failure value. Dependencies: `pip install cryptography`. The wrong-AAD call demonstrates that identical ciphertext with different metadata fails. Expected output is that the first assertion holds and the second returns `None`. This code was not executed in this environment; run it locally to verify.

In a real application, prefer raising a domain-specific exception such as `AuthenticationError` over returning `None`, so that callers cannot accidentally treat the failure value as valid data. The exception text must be identical for every cause.

## Low-level APIs: buffer before release

The `Cipher` interface with `modes.GCM` exposes `decryptor.update()` and `finalize()`. With this API, `update()` may return plaintext before the tag is verified. `InvalidTag` is raised only when the tag is checked, typically in `finalize()` or `finalize_with_tag()`.

```python
from cryptography.exceptions import InvalidTag
from cryptography.hazmat.primitives.ciphers import Cipher, algorithms, modes


def safe_streaming_decrypt(key, iv, tag, aad, ciphertext):
    dec = Cipher(algorithms.AES(key), modes.GCM(iv, tag)).decryptor()
    dec.authenticate_additional_data(aad)
    try:
        candidate = dec.update(ciphertext) + dec.finalize()
    except InvalidTag:
        return None
    return candidate
```

The important detail is that `candidate` is assigned only after both calls complete. If `finalize()` raises, no plaintext is returned and the local variable is discarded. Do not write `dec.update(...)` output to a file or network socket before verification; see [[File-Encryption-Streaming]] for the pattern used in chunked files.

## Manual MAC verification

When composing encryption and MAC manually ([[Authenticated-Encryption]]), use `hmac.compare_digest` or `secrets.compare_digest`:

```python
import hashlib
import hmac


def verify_tag(received: bytes, expected: bytes) -> bool:
    if len(received) != len(expected):
        return False
    return hmac.compare_digest(received, expected)
```

A naive loop or the `==` operator can stop at the first difference, leaking tag bytes through timing. Length mismatches still return quickly, which is standard practice because the length is public data.

## Anti-patterns to avoid

- `except Exception: return plaintext` or any fallback that continues after `InvalidTag`.
- Retrying decryption with a different nonce or AAD until something verifies. That is an active oracle.
- Logging the received tag, the expected tag, or a detailed reason for failure in a place the requester can read.
- Returning different HTTP status codes for "bad tag" and "malformed record".
- Using the unverified plaintext from `update()` for any decision, including parsing, logging, or caching.
- Using `assert` for verification; assertions can be disabled with Python's `-O` flag.
- Treating `InvalidTag` as a network error and silently dropping the record without rate limiting.

## Operational response

A failed authentication should be treated as a security event:

- Discard all data from the record.
- Return one uniform error to the caller.
- Log the event without secrets: key identifier, record identifier, source address, timestamp.
- Rate-limit repeated failures from the same source to slow oracle probing.
- Do not rotate keys automatically on isolated failures; corruption and misconfiguration happen. Do rotate after a suspected nonce-reuse incident ([[Nonce-Reuse-Symmetric]]).

For high-volume systems, monitor failure rates. A sudden increase may indicate an attack, a deployment mismatch such as wrong AAD format, or a key rotation that was not coordinated.

## Testing failure behaviour

A good test suite includes negative cases:

1. Flip one byte of ciphertext and expect the same failure as all other cases.
2. Use a wrong but well-formed nonce and expect the same failure.
3. Change one byte of AAD and expect the same failure.
4. Use a different key and expect the same failure.
5. Truncate the tag and expect the same failure.
6. Assert that no plaintext is visible to the caller in any of these cases.
7. For low-level APIs, assert that the output buffer remains empty or is discarded.

Compare not only the exception type but also any externally visible message and response time. This is the practical meaning of a uniform failure.

## Comparison at a glance

| Behaviour | Secure | Insecure |
|---|---|---|
| Failure signal | One generic FAIL or exception | Different reasons per cause |
| Plaintext on failure | None | Partial or buffered output released |
| Tag comparison | Constant time | Early-exit comparison |
| Retry with new parameters | No | Yes |
| Logging | Metadata only | Tags, keys, or plaintext |
| Fallback to unauthenticated mode | Never | Sometimes |
| Response timing | Uniform | Depends on verification stage |

## References

- [RFC 5116: An Interface and Algorithms for Authenticated Encryption](https://www.rfc-editor.org/rfc/rfc5116) — D. McGrew, IETF, January 2008, section 2.2. Accessed 2026-11-24.
- [RFC 5246: The Transport Layer Security Protocol Version 1.2](https://www.rfc-editor.org/rfc/rfc5246) — IETF, August 2008, section 6.2.3.2. Accessed 2026-11-24.
- [Python cryptography, AEAD classes and exceptions](https://cryptography.io/en/latest/hazmat/primitives/aead/) — Python Cryptographic Authority, current. Accessed 2026-11-24.
- [Python cryptography, symmetric encryption modes](https://cryptography.io/en/latest/hazmat/primitives/symmetric-encryption/) — Python Cryptographic Authority, current. Accessed 2026-11-24.
- [Python hmac.compare_digest documentation](https://docs.python.org/3/library/hmac.html#hmac.compare_digest) — Python Software Foundation, current. Accessed 2026-11-24.
