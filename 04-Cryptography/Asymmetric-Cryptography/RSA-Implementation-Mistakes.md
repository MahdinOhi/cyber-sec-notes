---
title: RSA Implementation Mistakes
aliases:
  - RSA Pitfalls
tags:
  - cryptography
  - asymmetric
  - rsa
  - implementation
type: implementation
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# RSA Implementation Mistakes

> [!info]+ Key idea
>
> RSA is rarely broken by factoring. It is broken by raw exponentiation without padding, weak random number generation, informational error messages, non-constant-time code, key reuse, and poor key storage. Avoiding these mistakes matters more than choosing a larger modulus.

## Why implementation dominates

The mathematical core of RSA is short: generate two primes, form $n = pq$, choose $e$, compute $d$, and exponentiate modulo $n$. That simplicity is deceptive. Secure use requires padding, strict decoding, constant-time arithmetic, sound randomness, key validation, careful error handling, and disciplined key management. Every one of these has been the source of a real vulnerability.

This note collects the mistakes in a form usable during design and code review. It complements [[RSA-Attacks]], which describes the attacks that exploit them.

## Category 1: primitive misuse

### Using raw RSA for encryption or signing

Calling $c = m^e \bmod n$ directly on a message is not encryption. It is deterministic, multiplicative, and exposes small messages by root extraction. The correct approach is RSAES-OAEP for encryption and RSASSA-PSS for signatures, as specified in RFC 8017. See [[RSA-Padding]], [[RSA-OAEP]], and [[RSA-PSS]].

### Treating the primitive as a general-purpose cipher

RSA cannot encrypt arbitrary-length data. With OAEP and SHA-256, a 2048-bit key carries at most 190 octets. Larger data must be encrypted with a symmetric AEAD cipher under a key delivered through RSA or a KEM. See [[Public-Key-Encryption]] and [[Key-Encapsulation]].

### Using one key pair for multiple schemes

RFC 8017 explicitly warns against using the same RSA key pair with more than one scheme. OAEP and PKCS #1 v1.5 encryption together can let a weakness in the legacy scheme affect the modern one; PSS and v1.5 signatures together invalidate parts of the PSS security argument. Use separate keys and certificates per purpose. See [[Key-Pairs]].

### Choosing deprecated padding

PKCS #1 v1.5 encryption is retained only for compatibility and is vulnerable to Bleichenbacher-style oracles. SHA-1 and MD5 are deprecated for signatures. New systems should use OAEP, PSS, and SHA-256 or stronger. See [[RSA-Attacks]].

## Category 2: key-generation mistakes

### Small keys and educational values

Keys below 2048 bits are deprecated; 1024-bit and smaller moduli are not adequate. Toy values such as $p = 61$, $q = 53$, $n = 3233$ exist only to make the arithmetic visible and are completely insecure. A common mistake is copying a worked example into a test environment that later becomes production. Label such values clearly and never let them escape the lab. See [[RSA-Key-Generation]].

### Predictable randomness

Using Python's `random` module, a fixed seed, or a generator that is not seeded from the operating system produces keys an attacker may reproduce or partially predict. Use `secrets`, `os.urandom`, a hardware random generator, or a library that does so internally. See [[Secure-Random-Number-Generation]].

### Shared primes and moduli

If a random generator repeats a prime across two keys, computing $\gcd(n_1, n_2)$ reveals it and factors both moduli. This has happened at scale in embedded devices. Validate generated keys and monitor certificate data sets for shared factors. See [[RSA-Attacks]].

### Primes that are too close or too small

Primes near $\sqrt n$ allow Fermat factorisation; small factors are found by elliptic-curve factorisation. Generate independent primes of roughly equal half-length and check the difference. See [[RSA-Key-Generation]].

### Choosing a small private exponent

Selecting a small $d$ to speed up decryption exposes the key to Wiener's continued-fraction attack. Always choose $e$ first and compute $d = e^{-1} \bmod \lambda(n)$. See [[RSA-Attacks]].

### Discarding CRT parameters

Storing only $(n, d)$ forces recomputation of the CRT values or slower direct exponentiation. The standard private-key representation includes $p$, $q$, $d_P$, $d_Q$, and $q_{Inv}$. See [[RSA-Modular-Exponentiation]].

## Category 3: arithmetic and encoding mistakes

### No range checks

RFC 8017 requires that message and ciphertext representatives lie in the range $0$ to $n-1$. Values outside that range must be rejected. Accepting them can produce unexpected behaviour and enable attacks.

### Wrong byte order or conversion

RSA schemes use big-endian octet strings. The OS2IP and I2OSP primitives define the conversion precisely. Mixing up endianness, dropping leading zeros, or using a different length produces invalid encoded blocks and subtle interoperability failures. See [[RSA-Encryption]] and [[PEM-and-DER]].

### Incorrect OAEP or PSS parameters

The hash used for the main digest and for MGF1 must be consistent across encryption and decryption or signing and verification. The label must match. The salt length in PSS must be consistent. Changing one parameter silently breaks verification or produces a generic error. Record the parameters alongside the key.

### Insufficient encoded-message length

PSS and OAEP require the modulus to be large enough for the hash and salt. With too small a key, the encoding fails. Check the length conditions from RFC 8017 rather than assuming a key size works with every hash.

## Category 4: error-handling and side-channel mistakes

### Different errors for different failures

Returning "bad padding", "invalid hash", or distinct HTTP status codes creates an oracle. Bleichenbacher, ROBOT, and Manger attacks all exploited observable differences in failure behaviour. Return one generic failure and log details only on the server side where the attacker cannot see them. See [[RSA-Attacks]] and [[RSA-OAEP]].

### Early returns in decoding

Even with one error message, returning as soon as the leading octet is wrong changes the response time. Decode the whole block before reporting failure, using constant-time comparisons where needed. See [[RSA-Decryption]].

### Variable-time exponentiation

A square-and-multiply loop that branches on secret exponent bits leaks those bits through timing and power. Use a vetted library with constant-time arithmetic and blinding. The educational `mod_pow_educational` function in [[RSA-Modular-Exponentiation]] is correct mathematically but must never be used with a secret exponent. See [[Timing-Attacks]].

### No fault checks

If an attacker can disturb one CRT branch, the resulting value can reveal a factor. Verify the result before releasing it, either by recomputing modulo the small primes or by re-encrypting and comparing. See [[Fault-Injection]].

### Comparing signatures with ordinary equality

Signature verification must follow the scheme's verification algorithm. Comparing signature bytes to a stored expected value, or searching for a hash in recovered data, is not verification. See [[RSA-Digital-Signatures]].

## Category 5: key storage and lifecycle mistakes

### Unencrypted private keys

A private key stored without encryption is only as secure as file permissions and disk encryption. Use encrypted PKCS #8, an operating-system key store, or hardware that never exports the key. See [[Key-Formats]] and [[PKCS-Standards]].

### Hardcoded keys and secrets

Keys embedded in source code or container images are exposed to anyone with repository or image access. Generate keys at deployment time or reference a secret manager. See [[Hardcoded-Cryptographic-Secrets]] in the attacks module.

### Logging private material

Debug logs that print private numbers, CRT components, or derived keys turn a temporary logging setting into a permanent compromise. Never log private key material, and scrub core dumps.

### No rotation or revocation

A key used for years without rotation increases the value of a compromise and the amount of data exposed if it leaks. Rotate deliberately, revoke old certificates, and destroy old private keys including backups. See [[Key-Pairs]] and [[Public-Key-Infrastructure]].

### Trusting public keys without validation

Accepting any public key or certificate presented by a peer enables man-in-the-middle attacks. Validate the chain, dates, usage extensions, hostname, and revocation status. See [[Public-Key-Certificates]] and [[Certificate-Validation-Failures]].

## Category 6: protocol and design mistakes

### RSA key transport without forward secrecy

Static RSA key transport, used in older TLS versions, lets an attacker who later steals the server key decrypt recorded sessions. TLS 1.3 removed it in favour of ephemeral key exchange. See [[Forward-Secrecy-DH]] and [[Key-Exchange]].

### Signing the wrong bytes

Signatures bind only the bytes they cover. Signing a raw hash without context, or signing a structure a parser can reinterpret, enables replay and cross-protocol attacks. Include version numbers, algorithm identifiers, identities, and nonces in the signed structure. See [[Digital-Signatures]].

### Missing certificate checks in verification

A valid signature from a key whose certificate is expired, revoked, or not permitted for the purpose must not be accepted. Signature verification and certificate validation are separate steps. See [[Public-Key-Infrastructure]].

## A practical review checklist

Before shipping code that uses RSA, confirm the following.

- Key size is at least 2048 bits, with 3072 bits where policy or lifetime requires it.
- Primes and randomness come from a vetted generator, and keys are validated.
- Encryption uses OAEP with a modern hash; signatures use PSS.
- One key pair is used for one purpose.
- All decoded structure is checked, and all failures produce one generic result.
- Private-key operations use constant-time library code with blinding.
- Fault checks are present where hardware faults are plausible.
- Private keys are encrypted at rest and are never logged or hardcoded.
- Certificates and public keys are validated before use.
- Deprecated algorithms, hashes, and TLS modes are disabled.
- Educational examples and toy numbers are absent from production paths.

## Testing practices

Good tests catch implementation mistakes early.

- Round-trip tests for encryption, decryption, signing, and verification with each supported parameter set.
- Negative tests with corrupted ciphertexts, wrong labels, wrong hashes, and wrong salt lengths, asserting the same generic failure.
- Interoperability tests against an independent implementation such as OpenSSL.
- Known-answer tests from RFC 8017 or library test vectors, clearly labelled with their source. Not every note in this module supplies vectors; do not invent them.
- Timing regression tests where feasible, checking that failure paths have comparable duration.
- Static analysis and secret scanning to catch hardcoded keys and logging of sensitive values.

See Module 7 for test-vector and validation labs.

## Summary

RSA implementation mistakes cluster around primitive misuse, weak key generation, encoding errors, leaky error handling, poor key storage, and incomplete protocol checks. The most dangerous pattern is believing that correct mathematics implies a secure system. Using maintained libraries, standard padding, secure randomness, constant-time operations, uniform errors, and disciplined key management avoids the failures that have actually broken RSA deployments. This completes Module 3's RSA sequence.

## References

- [RFC 8017: PKCS #1 RSA Cryptography Specifications Version 2.2](https://www.rfc-editor.org/rfc/rfc8017) — K. Moriarty et al., IETF, 2016. Accessed 2026-11-24.
- [FIPS 186-5: Digital Signature Standard (DSS)](https://csrc.nist.gov/pubs/fips/186-5/final) — National Institute of Standards and Technology, 2023. Accessed 2026-11-24.
- [NIST SP 800-56B Revision 2: Pair-Wise Key-Establishment Using Integer Factorization Cryptography](https://csrc.nist.gov/pubs/sp/800/56/b/r2/final) — Elaine Barker et al., NIST, 2019, reaffirmed 2026. Accessed 2026-11-24.
- [NIST SP 800-57 Part 1 Revision 5: Recommendation for Key Management](https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final) — Elaine Barker, NIST, 2020. Accessed 2026-11-24.
- [Chosen Ciphertext Attacks Against Protocols Based on the RSA Encryption Standard PKCS #1](https://link.springer.com/content/pdf/10.1007/BFb0055716.pdf) — Daniel Bleichenbacher, CRYPTO 1998, Springer, 1998. Accessed 2026-11-24.
- [Python cryptography documentation: RSA](https://cryptography.io/en/latest/hazmat/primitives/asymmetric/rsa/) — Python Cryptographic Authority, current. Accessed 2026-11-24.
