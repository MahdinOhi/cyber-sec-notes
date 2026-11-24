---
title: Password Hashing
aliases:
  - Password Hashing Function
  - Password KDF
tags:
  - linux
  - passwords
  - cryptography
  - fundamentals
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Password Hashing

> [!info]+ Key idea
>
> A password hash is deliberately slow and resource-hungry, unlike a normal cryptographic hash which is designed to be fast. Its job is to turn each password guess into an expensive operation so that an attacker with a stolen verifier database cannot test billions of candidates per second.

> [!note+] Prerequisite reading
>
> The underlying hash functions are explained in `04-Cryptography/Hashing-and-MAC/Cryptographic-Hash-Functions.md`. This note explains what changes when the input is a human password and how to implement the storage side safely.

## Introduction

A cryptographic hash function maps an input of any size to a fixed-size digest and is designed to be fast and deterministic. That speed is a virtue for file integrity and digital signatures, but a serious liability for password verification. If a service stores `SHA-256(password)`, an attacker with the digest can test enormous numbers of guesses per second on ordinary hardware.

Password hashing solves this by using a function whose evaluation costs a configurable amount of time and memory. The cost is small enough that a server can afford one evaluation per login, but large enough that guessing millions of passwords becomes expensive. The term password hashing is slightly loose: the constructions are key derivation functions with specific properties, and the output is a derived value rather than a plain message digest.

The idea goes back to the 1970s Unix crypt design, which used a modified DES algorithm with a 12-bit salt and 25 iterations. It was innovative for its time but is trivially weak today. The field then moved through MD5-crypt and SHA-crypt, then to dedicated functions: PBKDF2, standardised in RFC 2898 and later RFC 8018; bcrypt, designed in 1999 and based on Blowfish; scrypt, published in 2009; and Argon2, selected as the winner of the Password Hashing Competition in 2015 and standardised in RFC 9106.

Each generation addressed a new attacker capability. PBKDF2 made iteration count explicit. bcrypt made the cost tunable and added a larger salt. scrypt added memory hardness to limit the advantage of parallel hardware. Argon2 combined memory hardness with resistance to side-channel and trade-off attacks. Understanding this progression makes the current recommendations easier to justify.

## What makes a good password hash

A password hashing function should have the following properties.

It must be deterministic given the password, salt, and parameters, so that verification can repeat the derivation.

It must be slow in a controllable way. The cost is expressed as an iteration count for PBKDF2, a work factor for bcrypt, or a memory size and pass count for Argon2.

It must use a unique salt so that identical passwords produce different verifiers and precomputation cannot be shared.

It should be memory-hard, meaning that evaluation requires a substantial amount of RAM that cannot be reduced without a large time penalty. This narrows the speed advantage of specialised hardware.

It should resist time-memory trade-offs, so that an attacker cannot save memory by doing more computation in a way that remains cheap.

It should have a stable, well-reviewed implementation in maintained libraries. Home-made constructions are a recurring source of vulnerabilities.

The distinction between a fast hash and a password hash is worth stating plainly. The following table compares them.

| Property | Fast cryptographic hash | Password hash or KDF |
|---|---|---|
| Design goal | Speed and uniformity | High, tunable cost per evaluation |
| Typical use | File integrity, signatures, MACs | Verifier storage, key protection |
| Speed | Billions per second on GPU | Thousands or fewer per second |
| Salt | Not inherent | Required, unique per password |
| Memory use | Small constant | Often tens of megabytes or more |
| Example | SHA-256, BLAKE2 | Argon2id, bcrypt, scrypt, PBKDF2 |

## How a password hash works internally

Consider Argon2id, the current recommended default. It takes the password, a salt, a memory cost in kilobytes, an iteration count, a parallelism degree, a version, a secret value, and an associated data value. The secret field is where a pepper can be supplied. The output is a fixed-length derived key, commonly 32 bytes.

Internally Argon2 fills a large memory matrix in blocks. It begins with an initial hash of the inputs, then fills the memory in slices. For Argon2id, half of the slices use data-independent indexing and half use data-dependent indexing. Data-independent access makes the function resistant to cache-timing attacks because memory addresses do not depend on the secret. Data-dependent access makes certain time-memory trade-off attacks harder. After the memory is filled, a final pass produces the output.

The memory cost is the dominant factor in resisting GPU attacks. A graphics card has many arithmetic units but limited memory bandwidth per unit and a relatively small amount of fast memory per core. Requiring, for example, 64 MiB per guess means that a card with 8 GiB of memory can hold at most about 128 guesses in flight, and bandwidth becomes the bottleneck. This is why memory hardness is emphasised in modern guidance.

bcrypt works differently. It runs the Blowfish key schedule repeatedly, using the password to initialise the state and then performing a large number of rounds. Its cost is a power-of-two work factor, so each increment doubles the work. It has a 128-bit salt and a 31-character password limit in the original implementation, which matters for passphrases. scrypt uses a sequential memory-hard construction called ROMix, controlled by parameters N, r, and p. PBKDF2 repeatedly applies HMAC with an iteration count; it is easy to implement and widely available but has little memory hardness, so GPU and ASIC attacks are comparatively cheap.

## Practical implementation

The following example uses `argon2-cffi`, a maintained Python binding to the reference Argon2 implementation. The lab setup assumes a virtual environment.

```bash
python3 -m venv ~/hash-lab-venv
source ~/hash-lab-venv/bin/activate
python -m pip install argon2-cffi
```

Create and verify a verifier for a dummy password:

```python
from argon2 import PasswordHasher
from argon2.exceptions import VerifyMismatchError, VerificationError

ph = PasswordHasher(
    time_cost=3,
    memory_cost=65536,
    parallelism=4,
    hash_len=32,
    salt_len=16,
)

password = "lab-only-dummy-1"
verifier = ph.hash(password)
print(verifier)

try:
    ok = ph.verify(verifier, password)
    print("verified" if ok else "not verified")
except (VerifyMismatchError, VerificationError):
    print("verification failed")
```

Each call to `hash` generates a fresh 16-byte salt, so the printed string changes on every run. `verify` parses the parameters from the string, rederives the value, and performs a constant-time comparison. A wrong password raises `VerifyMismatchError`; a malformed verifier raises `VerificationError`. Catching both avoids an unhandled exception that could reveal internal state.

On Linux, the system equivalent is handled through the C library's crypt interface and PAM. The `mkpasswd` utility on Debian family systems can generate SHA-crypt or yescrypt verifiers for local experiments:

```bash
mkpasswd -m sha-512 lab-only-dummy-1 salt1234
```

This prints a `$6$` style verifier for the dummy input and fixed salt. The exact output depends on the utility version, so verify against your own system rather than expecting a specific string. Do not use a fixed salt in production. Use a fixed salt only when you want a reproducible teaching example.

## Cost selection and benchmarking

A work factor must be chosen on the hardware that will run the service. Too low and offline attacks are cheap; too high and logins become slow or exhaust memory. The process is to measure a single derivation on the production-like host, then choose the largest cost that fits the latency budget with headroom for peak load.

The following small benchmark uses the same library and dummy input. It reports seconds per derivation for a few memory settings; the numbers will depend on the machine.

```python
import time
from argon2 import PasswordHasher

for memory_kib in (16384, 32768, 65536):
    ph = PasswordHasher(time_cost=3, memory_cost=memory_kib, parallelism=4)
    start = time.perf_counter()
    ph.hash("lab-only-dummy-1")
    elapsed = time.perf_counter() - start
    print(f"memory_cost={memory_kib} KiB: {elapsed:.3f} s per derivation")
```

Do not paste the resulting numbers into a document as universal benchmarks; they are specific to the host. Record the hardware and version alongside any measurement. As a rough industry practice, a login derivation in the range of a few hundred milliseconds to around a second is often acceptable for interactive services, while high-value stores may tolerate more.

## Security analysis

### Threat model

An attacker obtains a copy of the verifier database. The algorithm, parameters, and salts are assumed known. The attacker's goal is to recover as many passwords as possible within a time or money budget. They can use GPUs, cloud instances, or a botnet. The defender's only lever at this point is the cost per guess and the entropy of the passwords themselves.

### Common mistakes

Using a general-purpose hash with a salt is still fast. Using a fixed salt across the database removes the uniqueness property. Using an iteration count chosen years ago ignores hardware progress. Relying on a custom construction instead of a reviewed library introduces implementation flaws. Using a cost so high that the service disables it under load provides no protection. Truncating password input silently reduces entropy.

### Detection and mitigation

Detection focuses on the database access that precedes offline cracking, as described in [[Password-Storage]]. Mitigation is to choose a modern function with strong parameters, rehash when those parameters increase, and add a pepper and multi-factor authentication. For an incident, assume that every verifier using a weak or obsolete algorithm is compromised and force resets.

### Limitations

A password hash cannot make a weak password strong. A password with ten bits of entropy falls quickly no matter how good the KDF. It also cannot defend against phishing, reuse, or client-side capture. These are addressed by user education, password managers, and multi-factor authentication.

## Advanced topics

### Memory-hard functions and parallelism

The reason scrypt and Argon2 outperform PBKDF2 against well-equipped attackers is that they consume memory that cannot be cheaply parallelised. An attacker can buy more GPUs, but each GPU has finite memory bandwidth. A memory-hard function makes bandwidth the limiting resource rather than arithmetic, which is much harder to scale cheaply. See `04-Cryptography/Hashing-and-MAC/Memory-Hard-Functions.md`.

### Algorithm selection for constraints

Not every environment can afford 64 MiB per login. Embedded devices, smart cards, and high-throughput services may need smaller settings. In such cases choose the most memory-hard option the environment supports, keep the salt unique, and compensate with multi-factor authentication and strict rate limiting. Document the reason for the choice so that future maintainers know it was deliberate.

### Interaction with rate limiting

A slow KDF helps offline attacks but also makes online attacks slightly more expensive for the server, which is not a defence: the attacker's requests still reach the login endpoint. Rate limiting and account lockout remain necessary. See [[Authentication-Rate-Limiting]].

### Future developments

Cryptographic guidance changes as hardware and attacks evolve. Password Hashing Competition finalists other than Argon2, such as Lyra2 and yescrypt, are used in some systems. Newer systems may adopt functions with better trade-off resistance. The durable practice is to store the algorithm identifier with each verifier so that migration is possible without a global reset.

## How to read a verifier string

A self-describing verifier lets you see exactly which function and parameters were used. This is useful during migration and incident response.

An Argon2 encoded verifier begins with `$argon2id$`, followed by a version field, a parameter field such as `m=65536,t=3,p=4`, a base64 salt, and a base64 derived value. Reading those fields tells you the memory cost, pass count, and parallelism without consulting application code.

A bcrypt verifier begins with a version marker such as `$2b$`, then a two-digit cost, then a combined salt and derived value. The cost is a power-of-two exponent, so a cost of 12 means 4096 key schedule rounds.

An SHA-crypt verifier begins with `$6$`, then a salt, then the derived value. It is a general-purpose hash adapted for passwords with iterations, not a memory-hard function. It remains common in Linux shadow files but is weaker than Argon2 against modern hardware.

Being able to parse these formats helps when auditing a verifier store. A query over the prefix field reveals which algorithms are still in use and how many records need migration. Do this on a copy of the data and avoid exposing derived values to unnecessary viewers.

## Work factor migration in practice

Hardware improves over time, so a work factor chosen today will be too low later. The migration pattern is lazy: on successful login, check whether the record uses the current parameter set, and if not, derive a new verifier and replace the old one. The clear text password is available only at that moment, which is why the replacement happens there.

For accounts that never log in, a deadline is needed. After the deadline, force a reset. Track the fraction of records migrated and report it as a project metric rather than assuming migration will finish on its own.

Keep the old algorithm implementation available until migration completes, then remove it. Dead cryptographic code is a liability because it may be enabled accidentally or contain an unpatched flaw.

## Common misconceptions

Hashing twice with the same function is not the same as a designed KDF. Iteration must be part of a reviewed construction with correct handling of the password and salt. A loop written without that care can introduce subtle weaknesses.

A longer digest is not necessarily a stronger password hash. Output length matters for the derived key, but the resistance to guessing comes from the cost per evaluation. A 512-bit output from a fast hash still falls quickly.

Salting and hashing are separate controls. Hashing makes the derivation one-way; salting makes it per-account. Using only one leaves a gap.

On-line rate limiting and password hashing solve different problems. Hashing slows offline attacks after a database theft; rate limiting slows online attempts against the login endpoint. Both are needed.

## Summary

Password hashing uses an intentionally expensive key derivation function to make each guess costly. Fast hashes, fixed salts, and custom loops are not adequate. Argon2id with a unique random salt and a memory cost chosen from local benchmarks is the current default, with bcrypt, scrypt, and PBKDF2 as supported alternatives. Store the parameters with the verifier, rehash lazily as costs increase, and remember that no hash can rescue a low-entropy password or replace multi-factor authentication.

## Related notes

- [[Password-Storage]]
- [[Salting]]
- [[Key-Derivation-Functions-Password]]
- [[Rainbow-Tables]]
- [[Brute-Force-Attacks]]

## References

- [RFC 9106: Argon2 Memory-Hard Function for Password Hashing and Proof-of-Work Applications](https://www.rfc-editor.org/rfc/rfc9106) — A. Biryukov et al., IETF, September 2021. Accessed 2026-11-25.
- [RFC 8018: PKCS #5: Password-Based Cryptography Specification Version 2.1](https://www.rfc-editor.org/rfc/rfc8018) — K. Moriarty et al., IETF, January 2017. Accessed 2026-11-25.
- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-25.
- [argon2-cffi documentation](https://argon2-cffi.readthedocs.io/) — H. Wu and contributors, current. Accessed 2026-11-25.
- [Password Hashing Competition](https://password-hashing.net/) — Password Hashing Competition, 2015. Accessed 2026-11-25.
- [A Future-Adaptable Password Scheme](https://www.usenix.org/legacy/events/usenix99/provos/provos.pdf) — N. Provos and D. Mazieres, USENIX Annual Technical Conference, 1999. Accessed 2026-11-25.
- [scrypt: A new key derivation function](https://www.tarsnap.com/scrypt/scrypt.pdf) — C. Percival, 2009. Accessed 2026-11-25.
