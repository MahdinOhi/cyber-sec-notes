---
title: Secure Random Number Generation
aliases:
  - CSPRNG
  - Cryptographically Secure Random Number Generator
tags:
  - cryptography
  - fundamentals
  - randomness
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Secure Random Number Generation

> [!info]+ Key idea
>
> A cryptographically secure random number generator collects real entropy, conditions it, and stretches it into values that no efficient attacker can predict. The generator is part of the security boundary: a weak seed or predictable generator defeats every algorithm that depends on it.

## What a CSPRNG must do

A cryptographically secure pseudo-random number generator, abbreviated CSPRNG or DRBG (deterministic random bit generator), takes a seed containing entropy and produces a stream of output bits. Its security requirement is that an attacker who sees any amount of output cannot predict future bits or recover previous ones with better than negligible advantage; see [[Computational-Security]] and [[Randomness-and-Entropy]].

This differs from an ordinary pseudo-random generator used in simulations. A simulation generator is designed for statistical uniformity and repeatability; a CSPRNG is designed for unpredictability against an adversary. The standard Python `random` module is not a CSPRNG and must never be used for keys, tokens or nonces; see [[Weak-Random-Number-Generation]].

A CSPRNG has three conceptual stages.

Entropy collection gathers unpredictable input from hardware or system events.

Conditioning compresses and mixes the entropy into a seed with full entropy; see the NIST entropy-source guidance.

Generation expands the seed into output using a deterministic algorithm, typically based on a hash function, block cipher or elliptic-curve construction; see the NIST generator guidance.

> [!important]+ A generator does not create entropy
>
> Deterministic generation preserves the entropy of the seed. A 256-bit seed can produce a gigabyte of output, but the whole stream has at most 256 bits of uncertainty. Reseeding with fresh entropy restores security; see [[Randomness-and-Entropy]].

## Generator designs

Several construction families are used in practice.

Hash-based generators use a cryptographic hash function as a compression and expansion primitive. A hash-DRBG maintains a state value and produces output by hashing counters and additional input; see [[Cryptographic-Hash-Functions]] and the NIST generator guidance.

HMAC-based generators use a keyed hash as both a pseudo-random function and an update mechanism. They are simple to analyse because HMAC has well-studied properties; see [[HMAC]].

Block-cipher-based generators use a block cipher in counter mode to expand a key. CTR-DRBG is a standard example; see [[CTR]] and the NIST generator guidance.

Elliptic-curve generators use operations on elliptic curves to produce output with a proof based on the difficulty of the elliptic-curve problem; see [[ECDLP]].

The details differ, but all maintain internal state that evolves as output is produced. Forward security of the generator is desirable: if the current state is compromised, previously produced output should remain unpredictable. This is achieved by updating the state irreversibly after each request; see [[Forward-Secrecy-DH]].

## Seeding and reseeding

Seeding is the most critical step. If the seed is predictable, output is predictable regardless of generator quality.

Operating systems collect entropy from hardware interrupts, timing jitter, dedicated CPU instructions and device noise. They mix these into a pool and expose an interface such as `getrandom()` on Linux or `BCryptGenRandom` on Windows. Applications should use that interface rather than implementing their own collection; see [[Randomness-and-Entropy]].

Reseeding adds fresh entropy periodically. It protects against state compromise that has not been detected and limits how much output is produced from a single seed. Standards specify reseed intervals and limits on the number of requests; see the NIST generator guidance.

A classic failure occurs when a virtual machine is cloned. If the image was snapshotted after the generator had been seeded, every clone starts with the same state and produces identical random streams. This has caused duplicate keys in real deployments. The mitigation is to reseed after cloning and to avoid snapshotting seeded generators; see [[Weak-Random-Number-Generation]].

> [!warning]+ Never derive multiple keys from one seed without a KDF
>
> If several keys are needed, use a key-derivation function with distinct labels rather than taking successive slices of generator output. Labels provide domain separation and prevent cross-protocol reuse; see [[HKDF]] and [[Key-Derivation-Functions]].

## Protection against prediction

A CSPRNG must resist an attacker who observes outputs. The standard notion is that the output stream is indistinguishable from a uniformly random stream of the same length; see [[Computational-Security]] and [[Chosen-Plaintext-Attacks]] for the style of indistinguishability argument.

Prediction attacks can take several forms. An attacker may try to recover the internal state from output, or may guess the seed from a small space, or may exploit a bug that causes output to repeat. All are prevented by a large seed, a strong generation algorithm and correct state handling; see [[Keys-and-Keyspaces]].

Backtracking resistance means that compromise of the current state does not reveal past output. This is typically achieved by applying a one-way function to the state after each generation. Prediction resistance means that compromise does not reveal future output, which requires frequent reseeding from fresh entropy; see [[Forward-Secrecy-DH]].

Test vectors published with standards let implementers check correctness. Passing vectors does not prove that the entropy source is good; see [[Randomness-and-Entropy]].

## Correct usage in software

The following example shows the correct APIs in Python and OpenSSL. The objective is to demonstrate secure key, token and nonce generation with maintained interfaces.

```python
# Generate security-sensitive values with the operating system CSPRNG.
# Objective: demonstrate correct APIs for keys, tokens and nonces.
# Dependencies: Python 3.11+ standard library.

import secrets

key = secrets.token_bytes(32)         # 256-bit symmetric key
token = secrets.token_urlsafe(32)     # URL-safe session token
nonce = secrets.token_bytes(12)       # 96-bit nonce for AES-GCM

print("key bytes:", len(key))
print("token length:", len(token))
print("nonce bytes:", len(nonce))
```

Installation is unnecessary. `secrets.token_bytes` draws from the operating system's secure generator; `token_urlsafe` renders bytes in a URL-safe encoding with roughly the same entropy. Expected output shows 32 key bytes, a token string and 12 nonce bytes; this is a described expectation and was not executed here. Common errors include using `random.randint` for tokens and logging generated secrets. Production limitation: long-lived keys should come from a managed key store, and nonces must be unique rather than merely random; see [[Nonce-Reuse-Symmetric]].

The equivalent shell command for arbitrary bytes is:

```bash
openssl rand -hex 32
```

This prints 32 random bytes as 64 hexadecimal characters. The command is safe for lab use and for generating test values; production key storage should still use a key-management system. Do not use pseudo-random shell variables such as `$RANDOM` for cryptographic values.

```mermaid
flowchart TD
    H["Hardware and OS entropy"] --> P["OS entropy pool"]
    P --> G["CSPRNG with internal state"]
    G --> R["Reseed periodically"]
    G --> O1["Key generation"]
    G --> O2["Session tokens"]
    G --> O3["Nonces"]
    G --> O4["Ephemeral secrets"]
    O1 --> S["Use KDF for multiple derived keys"]
```

The diagram emphasises that all security-sensitive values trace back to the same entropy pool; see [[Randomness-and-Entropy]]. A compromise of that pool affects everything derived from it.

## Historical failures

Several incidents show what happens when generation is weak.

An early version of Netscape's SSL used a seed derived largely from the time of day and a process identifier, making session keys predictable; see [[History-and-Evolution-of-Cryptography]].

A Debian distribution of OpenSSL had a defect that removed most entropy contributions, producing keys drawn from a tiny space. Duplicate keys were found across many systems; see [[Weak-Random-Number-Generation]].

Embedded devices that generate SSH keys at first boot have produced identical keys when the generator was seeded from a fixed value before enough entropy was available.

PlayStation 3's signature scheme failed because the per-signature random value was reused, allowing the private key to be recovered; see [[ECDSA]] and [[Key-Reuse]].

These failures were not caused by weak algorithms. They were caused by predictable values; see [[Randomness-and-Entropy]].

## Standards and validation

NIST SP 800-90A specifies deterministic random bit generators. NIST SP 800-90B addresses entropy sources and their assessment. NIST SP 800-90C discusses construction of generators from entropy sources; see [[Cryptographic-Standards-and-Recommendations]].

RFC 4086 gives general randomness requirements for security protocols; see [[Randomness-and-Entropy]]. Test vectors accompany the standard designs and should be used during implementation; see [[Cryptographic-Algorithms]].

> [!tip]+ Practical rule
>
> Never implement your own generator. Use the operating system interface through a maintained library. Check that you are using a security-sensitive API, not a general-purpose random function, and ensure that virtual machines and containers reseed after cloning.

## Inside a deterministic generator

A deterministic random bit generator maintains internal state and updates it as output is produced. A simplified view has three operations.

Instantiation takes an entropy input, a nonce and optionally a personalisation string, and produces an initial state. The personalisation string separates generators used for different purposes, so two instances with the same entropy input produce different output; see [[Key-Derivation-Functions]].

Generate produces output from the current state and then updates the state irreversibly. The irreversibility gives backtracking resistance: an attacker who learns the new state cannot compute the old state or the output already produced; see [[Forward-Secrecy-DH]].

Reseed mixes fresh entropy into the state. Regular reseeding gives prediction resistance against an attacker who has learned the current state; see [[Randomness-and-Entropy]].

A hash-based design might compute output as a hash of a counter and the state, then update the state by hashing the old state with a domain-separation constant; see [[SHA-2]] and [[HKDF]]. A block-cipher-based design encrypts successive counter values under a key held in the state and periodically refreshes that key; see [[CTR]] and [[Advanced-Encryption-Standard]].

> [!important]+ The state is a secret
>
> Anyone who obtains the generator state can reproduce future output. State must be protected in memory, excluded from core dumps, and zeroised when no longer needed; see [[Insecure-Key-Storage]] and [[Side-Channel-Attacks]].

## Generator failure modes

Generators fail in characteristic ways.

A weak seed is the most common failure. If the seed comes from a small space, an attacker can enumerate it even when the generator itself is sound; see [[Randomness-and-Entropy]].

State reuse occurs when a virtual machine or container image is copied after the generator was seeded. Every copy produces the same stream; see [[Weak-Random-Number-Generation]].

A bug in entropy mixing can reduce a large input to a small effective seed. The Debian OpenSSL incident removed most entropy contributions, leaving only a tiny space of possible keys; see [[History-and-Evolution-of-Cryptography]].

Predictable output can come from using the wrong API. Python's `random` module and C's `rand()` are not cryptographically secure; see [[Weak-Random-Number-Generation]].

Insufficient reseeding leaves a generator vulnerable after state compromise. Standards specify maximum request counts and reseed intervals; see [[Cryptographic-Standards-and-Recommendations]].

Shared generators across processes can cause accidental duplicates if the implementation forks without reseeding; see [[Randomness-and-Entropy]].

## Health tests and validation

Standards require health tests on entropy sources. A repetitive count test checks that the source has produced at least two different values, detecting a stuck source. An adaptive proportion test checks that a particular value does not occur too often, detecting strong bias. These tests are necessary but not sufficient; see [[Randomness-and-Entropy]].

Known-answer tests verify that an implementation of a standard generator produces the expected output for specified inputs; see [[Cryptographic-Algorithms]]. Passing them confirms correct implementation of the deterministic part but says nothing about the entropy source.

Continuous tests during operation can detect sudden failure, such as a hardware generator that begins producing constant output. On detection, a well-designed system stops issuing random values rather than falling back to a weaker source; see [[Threat-Models]].

> [!warning]+ Never fall back silently
>
> If the secure source fails, do not substitute a predictable one. Fail closed and report the failure; see [[Authentication-Failure-Handling]] and [[Insecure-Error-Handling]].

## Language and library considerations

Most modern languages expose a secure generator through a dedicated module or operating-system interface.

Python provides the `secrets` module and `os.urandom`; see the Python implementation labs in Module 7.

Java provides `java.security.SecureRandom`, although callers should ensure it is properly seeded.

C and C++ programs should use `getrandom()`, `BCryptGenRandom` or an equivalent platform API rather than `rand()`.

OpenSSL provides the EVP random interface and the `openssl rand` command; see the OpenSSL labs in Module 7.

In all cases, the responsibility of the application is to call the secure API, request enough bytes, avoid logging secret output and handle failure; see [[Randomness-and-Entropy]].

## Operating-system interfaces in detail

Modern operating systems expose randomness through a small number of well-defined interfaces. Linux provides `getrandom()` and the device files `/dev/urandom` and `/dev/random`. Windows provides `BCryptGenRandom` and related APIs. macOS and other BSD systems provide `getentropy()`. These interfaces sit above the entropy pool and a generator, so applications generally do not need to manage seeds themselves; see [[Randomness-and-Entropy]].

A common misconception is that `/dev/random` is always preferable to `/dev/urandom` because it blocks until more entropy is available. On modern systems both draw from the same conditioned pool, and `/dev/urandom` is appropriate for cryptographic use after the pool has been initialised; see [[Cryptographic-Standards-and-Recommendations]]. Blocking interfaces can create denial-of-service risks and are rarely the right choice.

Containers and virtual machines deserve special attention. A container shares the host kernel entropy pool, which is usually fine, but a cloned virtual machine image may have a seeded generator copied with it. Best practice is to reseed after cloning and to avoid snapshotting a running system that has already generated keys; see [[Weak-Random-Number-Generation]].

## Randomness in protocols

Protocols specify exactly which values must be random or unique.

In TLS 1.3, clients and servers send random nonces in their hello messages and generate ephemeral key pairs from secure randomness; see [[TLS-1.3]] and [[ClientHello]]. A predictable nonce can enable replay or weaken transcript binding; see [[Replay-Protection]].

In authenticated encryption, a nonce must be unique per key and is often generated randomly; see [[GCM]] and [[Nonces]]. If random generation is used, the birthday bound limits how many messages are safe; see [[Birthday-Bound]].

In password storage, salts are random and unique per user but need not be secret; see [[Salt]] and [[Argon2]].

In signature schemes, a per-signature random value must never repeat; see [[ECDSA]] and [[EdDSA]]. Deterministic variants replace randomness with a value derived from the key and message, avoiding this failure mode; see [[Ed25519]].

Each of these requirements traces back to the same generator, which is why its failure has system-wide consequences; see [[Threat-Models]].

## Summary

A cryptographically secure generator collects entropy, conditions it and stretches it into unpredictable output. It maintains evolving state, should provide backtracking and prediction resistance, and must be seeded from a trustworthy operating system source. Correct usage means using dedicated security APIs, reseeding after cloning, and deriving multiple subkeys with a KDF. Historical failures show that weak randomness defeats strong algorithms.

The next note, [[Cryptographic-Security-Levels]], explains how to express and compare the strength that these components provide.

## References

- [RFC 4086: Randomness Requirements for Security](https://www.rfc-editor.org/rfc/rfc4086) — Internet Engineering Task Force, 2005. Accessed 2026-11-24.
- [NIST SP 800-90A Revision 1: Random Number Generation Using Deterministic Random Bit Generators](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-90Ar1.pdf) — National Institute of Standards and Technology, 2015. Accessed 2026-11-24.
- [NIST SP 800-90B: Entropy Sources Used for Random Bit Generation](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-90B.pdf) — National Institute of Standards and Technology, 2018. Accessed 2026-11-24.
- [NIST SP 800-90C: Recommendation for Random Bit Generator Constructions](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-90C.pdf) — National Institute of Standards and Technology, 2016. Accessed 2026-11-24.
- [Python secrets module documentation](https://docs.python.org/3/library/secrets.html) — Python Software Foundation, current. Accessed 2026-11-24.
- [OpenSSL rand command documentation](https://docs.openssl.org/3.0/man1/openssl-rand/) — OpenSSL Project, current. Accessed 2026-11-24.
