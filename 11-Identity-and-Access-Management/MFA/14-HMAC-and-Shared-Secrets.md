---
title: HMAC and Shared Secrets in OTP Systems
module: Identity and Access Management
category: OTP Internals
difficulty: Advanced
tags:
  - mfa
  - hmac
  - rfc-2104
  - shared-secrets
  - cryptography
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# HMAC and Shared Secrets in OTP Systems

> [!info]+ Key idea
>
> HMAC turns a hash function into a keyed authentication function. TOTP and HOTP use it to combine a shared secret with a moving factor, so both sides compute the same code without sending it. The secret's entropy, storage, and access control decide the real security.

## Introduction

A hash function alone does not authenticate a message. Anyone can compute the hash of a value. A keyed construction is needed so that only parties holding a secret can produce the expected output. HMAC, specified in RFC 2104, is the standard construction used by HOTP and TOTP.

In an OTP system the shared secret is generated at enrollment and given to both the authenticator and the verifier. Each side reads a moving factor, a counter for HOTP or a time step for TOTP, and computes HMAC over the secret and that factor. A truncation step turns the output into a short code. The code carries no secret; observing it does not reveal the key.

This note explains the HMAC construction, hash choices, secret generation, encoding, storage, key hierarchy, and verification. It supports [[07-TOTP]], [[08-HOTP]], [[15-TOTP-Algorithm-and-Time-Steps]], and [[17-Dynamic-Truncation-and-Verification-Windows]]. Use it for understanding, not as an invitation to implement primitives in production.

> [!warning]+ Use maintained libraries
>
> Python's `hmac` module and the `cryptography` package are maintained implementations. Build OTP systems with `pyotp`, `django-otp`, or an equivalent library. Write a primitive only in an isolated educational exercise with an explicit warning.

## What HMAC Provides

HMAC provides a keyed integrity check. Given a message and a secret key, it produces a fixed-length tag. A party who holds the same key can recompute the tag and compare. An attacker without the key cannot produce a valid tag for a new message, except with negligible probability.

The security of HMAC rests on the underlying hash function's resistance to collision and second-preimage attacks, and on the keyed construction preventing length-extension attacks that affect plain hash functions such as SHA-1 with the Merkle-Damgard construction. HMAC is not encryption. It does not hide the message. In OTP systems the message is the moving factor, which is not secret.

## The HMAC Construction

RFC 2104 defines HMAC as follows. Let H be a cryptographic hash function. Let B be the block size in bytes: 64 for SHA-1 and SHA-256, and 128 for SHA-512. Let K be the secret key.

If K is longer than B, replace it with H(K). If K is shorter than B, append zero bytes until it has length B. Define ipad as the byte 0x36 repeated B times, and opad as the byte 0x5c repeated B times.

The tag is computed as:

HMAC(K, m) = H( (K' XOR opad) || H( (K' XOR ipad) || m ) )

where K' is the padded key and || denotes concatenation.

The inner hash processes the message with a key-dependent prefix. The outer hash processes the inner result with a second key-dependent prefix. Two different pads prevent an attacker from treating the construction as a single hash of key followed by message.

```mermaid
flowchart TD
  K["Secret key K"] --> L["If longer than block size, hash it"]
  L --> P["Pad to block length B"]
  P --> I["XOR with ipad 0x36"]
  P --> O["XOR with opad 0x5c"]
  M["Moving factor message"] --> C["Concatenate with inner padded key"]
  I --> C
  C --> H1["Inner hash"]
  H1 --> C2["Concatenate with outer padded key"]
  O --> C2
  C2 --> H2["Outer hash"]
  H2 --> T["HMAC tag"]
```

The diagram shows the two-pass structure. The inner hash binds the message to the key. The outer hash protects against extension of the inner computation.

## Hash Function Choices

RFC 4226 specifies HMAC-SHA-1 for HOTP. RFC 6238 permits SHA-1, SHA-256, and SHA-512 for TOTP. NIST SP 800-131A Rev.2 sets minimum security strengths; 112 bits is the floor at publication. SHA-1 as part of HMAC remains acceptable in these standards even though SHA-1 collisions are broken for other uses, because HMAC's security does not rely on collision resistance in the same way.

SHA-256 and SHA-512 produce longer tags and are sometimes required by local policy. Both sides must agree on the algorithm, so store it with the credential. A provisioning URI may include an `algorithm` parameter.

Changing the hash algorithm is not a simple configuration update. Existing credentials were generated under the old algorithm, so a change requires re-enrollment or a per-credential algorithm field.

## Dynamic Truncation in Context

The HMAC tag is longer than the six-digit code a user can type. HOTP and TOTP use dynamic truncation to select a subset of the tag. The low four bits of the final tag byte determine an offset from zero to fifteen. Four bytes starting at that offset form a 31-bit integer after masking the high bit. The integer is reduced modulo one million to give six decimal digits.

Using a data-dependent offset prevents an attacker from focusing on a fixed part of the tag. The mask avoids sign differences across implementations. [[17-Dynamic-Truncation-and-Verification-Windows]] explains the step with a worked example.

## Shared Secret Generation

The secret must be unpredictable. Generate it with an approved random bit generator, which in practice means the operating system cryptographic random source accessed through a maintained library. Never derive it from a username, a password, a timestamp, or a device identifier.

NIST requires OTP keys to provide at least 112 bits of security strength. Common implementations use 160 bits, encoded as 32 Base32 characters. That gives a comfortable margin and matches authenticator applications.

The secret must be unique per credential. Reusing a key across users or services means a compromise in one place affects all. Generate a fresh key for each enrollment and for each re-enrollment.

```mermaid
flowchart TD
  R["Approved random source"] --> G["Generate 160 bit key"]
  G --> E["Encode as Base32 for provisioning"]
  G --> C["Encrypt raw or encoded key at rest"]
  E --> Q["QR code shown once"]
  C --> S["Encrypted record with key identifier"]
  S --> V["Verification service decrypts in memory"]
```

The diagram separates the provisioning form from the stored form. The encoded string is convenient for users; the encrypted record is what the verifier keeps.

## Encoding with Base32 and Base64

RFC 4648 defines Base32 and Base64 encodings. Base32 uses letters A to Z and digits 2 to 7, which makes it case-insensitive and easy to type or scan. Authenticator applications expect Base32 for TOTP and HOTP secrets. Base64 is used in some provisioning formats and recovery codes, but it is case-sensitive and includes characters that are easy to confuse.

Encoding is not encryption. A Base32 string exposes the full key to anyone who sees it. Treat provisioning URIs and manual entry strings as secrets. Never include them in a screenshot, a support ticket, or a log.

Padding rules matter. Base32 secrets are often presented without trailing `=` padding. Both sides must decode consistently. A mismatch is a common cause of codes that never verify.

## Secret Storage and Key Hierarchy

The verifier needs the secret to recompute codes. That makes the secret store a high-value target. NIST requires strong protection with access controls that limit access to only the components that need it.

A practical design uses a key hierarchy. A master encryption key lives in a managed key service or hardware security module. Data encryption keys derived from it encrypt individual secret records. Access to decryption is restricted to the verification service identity. The master key never appears in application configuration files.

Use authenticated encryption such as AES-GCM or Fernet. Authenticated encryption detects tampering, so an attacker who alters an encrypted record cannot produce a valid decryption. Include a key identifier with each record so rotation can proceed gradually.

Never store the secret as a password hash. Password hashing is one-way and cannot be reversed to recompute a code. Never store it in plaintext in a database, cache, backup, or environment variable.

## Verification and Constant-Time Comparison

The verifier decrypts the secret in memory, computes the expected code, and compares it with the submitted value. Use a constant-time comparison function where available. A naive string comparison can leak timing information about how many characters matched, which helps an attacker guess a code one digit at a time.

`pyotp` and similar libraries handle code generation and comparison. If a library provides a verify method, use it rather than comparing strings manually. The verifier must also enforce expiry, throttle failures, and consume the code once. [[18-OTP-Replay-Prevention]] covers the replay table.

## Using Maintained Libraries

The Python standard library `hmac` module provides HMAC with any hash from `hashlib`. The `cryptography` package provides AES-GCM and Fernet. The following example is illustrative and `NOT_TESTED`. It shows the shape of a keyed computation and encrypted storage, not a production OTP generator.

```python
import hashlib
import hmac
import os
from cryptography.fernet import Fernet

key_source = os.environ["MFA_KEY"]
cipher = Fernet(key_source.encode("ascii"))

def compute_tag(key: bytes, message: bytes) -> bytes:
    return hmac.new(key, message, hashlib.sha256).digest()

def store_secret(secret_b32: str) -> bytes:
    return cipher.encrypt(secret_b32.encode("ascii"))

def check_code(expected: str, submitted: str) -> bool:
    return hmac.compare_digest(expected, submitted)
```

Explanation: `hmac.new` uses the maintained implementation with SHA-256. `Fernet.encrypt` produces authenticated ciphertext. `hmac.compare_digest` gives constant-time comparison. Expected output format is raw tag bytes, ciphertext bytes, and a Boolean.

Error handling: fail closed when the Fernet key is missing or when decryption raises an invalid token error. Security considerations: keep the master key in a managed service, restrict decryption access, and never log secrets. Limitations: this example does not implement truncation, drift windows, or replay prevention. Use `pyotp` for those. Testing should assert that a changed key produces a different tag, that a tampered ciphertext fails to decrypt, and that comparison rejects a near-match.

## Threat Analysis

Secret theft from the verifier is the highest impact threat. Encrypt at rest, restrict access, and monitor decryption events.

Secret theft from the authenticator is harder to defend against on a general-purpose device. Hardware tokens with secure elements provide better protection.

Weak randomness produces guessable keys. Use an approved source and test generated keys for obvious faults in a lab.

Timing side channels are reduced by constant-time comparison and by using library code that avoids branches on secret data.

Hash algorithm downgrade occurs when an attacker influences which algorithm is used. Store the algorithm with the credential and never accept a client preference.

Replay of a valid code is prevented by verifier logic, not by HMAC. HMAC proves the code was generated from the key; it does not prove this is the first use.

## Historical Context and Test Vectors

RFC 2104 was published in 1997 to standardise keyed hashing after several ad hoc constructions were found flawed. RFC 4231 provides test vectors for HMAC with SHA-224, SHA-256, SHA-384, and SHA-512. RFC 4226 Appendix D provides HOTP vectors, and RFC 6238 Appendix B provides TOTP vectors.

Use these vectors to validate a library integration. A mismatch usually means a key encoding problem, a wrong hash algorithm, or a message formatting error. Never adjust a library to match a mistaken expectation.

## Worked Numerical Walkthrough

A simplified walkthrough helps connect the pieces. Assume a 20-byte key and a message consisting of an eight-byte counter. The key is already 20 bytes, so it is padded to the hash block size of 64 bytes by appending 44 zero bytes. The inner pad is 64 bytes of 0x36 and the outer pad is 64 bytes of 0x5c. XOR the padded key with each pad to produce two 64-byte strings.

The inner hash receives the inner-padded key followed by the eight-byte counter. The outer hash receives the outer-padded key followed by the inner hash output. The result is a 20-byte tag with SHA-1 or a 32-byte tag with SHA-256.

Dynamic truncation then uses the low four bits of the tag's last byte as an offset. If that value is nine, bytes nine through twelve form a 32-bit value. Masking the high bit leaves 31 bits. Dividing by one million and taking the remainder gives a number from zero to 999999, which is padded to six digits.

The verifier repeats the computation with its copy of the key and the same counter. If both clocks or counters agree, the codes match. If not, the drift window in [[16-Counter-Synchronization-and-Drift]] allows a small difference.

## Key Lifecycle Management

A shared key passes through several states. It is generated in a controlled process, provisioned once to the authenticator, stored encrypted at the verifier, used for verification, suspended if suspicious, and retired when the credential is revoked.

Generation must be random and unique. Provisioning must occur over an authenticated protected channel. Storage must use authenticated encryption. Verification should limit decryption to one service identity and log access without logging the key.

Rotation means generating a new key and re-enrolling the authenticator. There is no in-place rotation of a symmetric OTP key without giving the new key to the user. Design the user flow and notify the subscriber.

Retirement requires deleting the plaintext and ciphertext according to retention policy. A backup may still hold an old copy, so include backups in the deletion plan.

## STRIDE Threat Analysis

Spoofing threats include use of a stolen key to generate codes. Access control and encryption mitigate them.

Tampering threats include alteration of encrypted records. Authenticated encryption detects modification.

Repudiation threats arise if verification logs are incomplete. Record factor identifier, time, and outcome without secrets.

Information disclosure threats include keys in logs, screenshots, and support tools. Restrict display and redact aggressively.

Denial of service threats include decryption failures at scale. Monitor key service availability and fail closed.

Elevation of privilege threats include a broad decryption role. Use least privilege and separate the verification service from administrators.

## Worked Scenarios with Synthetic Identities

Scenario one: `ada.lovelace@example.test` enrolls a software TOTP credential. The verifier generates 160 bits, encodes them as Base32, displays a URI once, and stores the encrypted key with a key identifier. A later breach of the application database exposes ciphertext only. The attacker cannot decrypt without the managed key.

Scenario two: A developer copies a production secret store into a test environment to debug verification. The test environment uses a weaker key. This defeats the protection. The correct practice is to generate synthetic keys for testing and never copy production secrets.

Scenario three: An attacker submits codes that differ from the expected value in one digit and measures response time. A naive string comparison could leak the number of matching leading digits. The library's constant-time comparison prevents this.

## Common Misconceptions

Some readers assume HMAC encrypts the message. It does not. The moving factor is not secret, and the tag does not hide it.

Others assume SHA-1 is unsuitable for HMAC because collisions were demonstrated. HMAC's security analysis differs, and RFC 4226 and RFC 6238 specify SHA-1 as the base algorithm. Local policy may still prefer SHA-256.

Some assume a longer code is stronger than a longer key. Code length affects guessing; key length affects the ability to compute codes at all. Both matter, but a 160-bit key with a six-digit code is stronger than a 40-bit key with an eight-digit code.

Finally, some assume encoding hides the key. Base32 and Base64 are reversible by design.

## Verification Test Checklist

A lab validation plan should assert the following. A generated key has at least 112 bits of entropy from an approved source. The stored record contains no plaintext key. A tampered ciphertext fails decryption. A known RFC test vector produces the published tag. A changed key produces a different code. A near-match code is rejected in constant time. The algorithm identifier is stored with the credential. No secret appears in logs or error messages.

## Advanced Cryptographic Context

HMAC is a keyed hash construction, not an encryption scheme. It gives an integrity tag that only a holder of the key can compute. In OTP systems the message is a counter or time step, which is not secret. The code is a truncated tag. This design means an observer learns only a short value with no direct information about the key.

The security proof for HMAC relies on the compression function of the hash behaving like a pseudorandom function. SHA-1 collisions do not break HMAC-SHA-1 in the same way they break signature schemes, which is why RFC 4226 and RFC 6238 still specify it. Local policy may prefer SHA-256 or SHA-512, but both sides must agree on the algorithm.

### Worked Key Strength Calculation

NIST SP 800-131A Rev.2 sets a minimum security strength of 112 bits at publication. A Base32 string of 32 characters encodes 160 bits. A six-digit code conveys about 19.9 bits of output, but its guessing resistance comes from throttling, not from the code's entropy as a key.

Compare a weak design with a 40-bit key and an eight-digit code. The key can be recovered with 2 to the power of 40 operations offline, which is feasible for a determined attacker. The longer code does not help, because the attacker computes codes after recovering the key. Key strength dominates.

Compare a strong design with a 160-bit key and a six-digit code. Offline key recovery is infeasible. Online guessing is limited by throttling. This is the correct balance. [[17-Dynamic-Truncation-and-Verification-Windows]] explains how the window affects guessing chances.

### HMAC in Other Identity Protocols

HMAC appears throughout identity systems. OAuth 2.0 uses HMAC in some client authentication methods, though RFC 9700 prefers stronger approaches for public clients. JSON Web Tokens may use HMAC for symmetric signatures, which creates key confusion risks when an attacker can choose the algorithm. Kerberos uses keyed checksums in its tickets. The same principle applies everywhere: a keyed tag proves integrity to parties holding the key.

Do not reuse an OTP shared key as an HMAC key for another protocol. Key separation is a basic rule. A key used in one context should never be valid in another. Store a purpose identifier with each key and reject a key presented for a different purpose.

### Key Derivation and Separation

Some systems derive several keys from one master secret using a key derivation function. NIST SP 800-108 describes derivation functions. If derivation is used, include a context string that names the purpose and the credential. Never derive keys by simple concatenation or a plain hash.

For OTP systems, direct random generation per credential is simpler and safer than derivation. A 160-bit random key costs little. Keep the design simple.

### Library Boundaries

The Python standard library `hmac` module is maintained and correct. Use `hmac.new(key, message, digestmod)` for tags and `hmac.compare_digest` for comparison. The `cryptography` package provides encryption, key derivation, and certificate handling. `pyotp` composes these into OTP generation.

Never implement the ipad and opad construction yourself in production. Understanding the construction helps with debugging and test vectors, but implementation belongs to maintained libraries. [[15-TOTP-Algorithm-and-Time-Steps]] uses `pyotp` for the same reason.

### Test Vector Discipline

RFC 4231 provides HMAC vectors for SHA-224 through SHA-512. RFC 4226 Appendix D provides HOTP vectors. RFC 6238 Appendix B provides TOTP vectors. Use them when integrating a new library or changing a parameter.

A failing vector usually means one of four errors. The key may have been decoded with the wrong alphabet. The message may use a decimal string instead of an eight-byte big-endian counter. The digest may differ. The digit count may differ. Check each in order.

### Threat Model Extensions

Side channels are a concern when comparison is not constant time. A naive loop can reveal how many leading characters matched. Use the library helper.

Length extension attacks affect plain hash functions with the Merkle-Damgard construction. HMAC's two-pass structure resists them. This is one reason not to invent a keyed hash by concatenating a key with a message.

Replay is outside HMAC's scope. A valid tag remains valid until the verifier consumes it. [[18-OTP-Replay-Prevention]] supplies the missing state.

### Historical Note

RFC 2104 was published in 1997 after researchers showed that several ad hoc keyed hash constructions were vulnerable. Its ipad and opad design has withstood decades of analysis. That longevity is a reason to use it through a library rather than design something new.

## Summary

HMAC combines a hash function with a secret key through two keyed passes using ipad and opad. HOTP and TOTP use HMAC over a moving factor and truncate the tag into a short code. Generate at least 112 bits of key material with an approved random source, encode it as Base32 for provisioning, and store it encrypted under a managed key. Use maintained libraries, constant-time comparison, throttling, and replay prevention. Continue with [[15-TOTP-Algorithm-and-Time-Steps]] and [[17-Dynamic-Truncation-and-Verification-Windows]].

## References

- [RFC 2104: HMAC: Keyed-Hashing for Message Authentication](https://www.rfc-editor.org/rfc/rfc2104) — IETF. Accessed 2026-11-27.
- [RFC 4226: HOTP: An HMAC-Based One-Time Password Algorithm](https://www.rfc-editor.org/rfc/rfc4226) — IETF. Accessed 2026-11-27.
- [RFC 6238: TOTP: Time-Based One-Time Password Algorithm](https://www.rfc-editor.org/rfc/rfc6238) — IETF. Accessed 2026-11-27.
- [RFC 4648: The Base16, Base32, and Base64 Data Encodings](https://www.rfc-editor.org/rfc/rfc4648) — IETF. Accessed 2026-11-27.
- [RFC 4231: Identifiers and Test Vectors for HMAC-SHA-224, HMAC-SHA-256, HMAC-SHA-384, and HMAC-SHA-512](https://www.rfc-editor.org/rfc/rfc4231) — IETF. Accessed 2026-11-27.
- [NIST SP 800-131A Revision 2, Transitioning the Use of Cryptographic Algorithms and Key Lengths](https://csrc.nist.gov/pubs/sp/800/131/a/r2/final) — NIST. Accessed 2026-11-27.
- [cryptography documentation: Fernet](https://cryptography.io/en/latest/fernet/) — cryptography contributors. Accessed 2026-11-27.
