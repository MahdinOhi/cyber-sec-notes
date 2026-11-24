---
title: Password-Based Key Derivation Functions
aliases:
  - Password KDF
  - Password-Based Key Derivation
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

# Password-Based Key Derivation Functions

> [!info]+ Key idea
>
> A password-based key derivation function turns a low-entropy password into a higher-cost derived value suitable for a verifier or an encryption key. It does not create entropy; it makes each guess expensive by mixing in a salt and repeating a resource-heavy computation.

> [!note+] Related theory
>
> The general family of KDFs is covered in `04-Cryptography/Hashing-and-MAC/Key-Derivation-Functions.md`, and the specific functions in `04-Cryptography/Hashing-and-MAC/PBKDF2.md`, `04-Cryptography/Hashing-and-MAC/bcrypt.md`, `04-Cryptography/Hashing-and-MAC/scrypt.md`, and `04-Cryptography/Hashing-and-MAC/Argon2id.md`. This note explains how they are selected and used for passwords.

## Introduction

Passwords are poor keys. They usually have tens of bits of entropy rather than the 128 or 256 bits expected by a cipher, and they are not uniformly distributed. Feeding a password directly into AES as a key would leave the system vulnerable to dictionary attacks against the encrypted data. A password-based key derivation function, commonly abbreviated password KDF, addresses this by stretching the password: it applies a deliberately expensive computation so that testing each candidate password costs meaningful time and memory.

Formally, a KDF takes a password, a salt, and a set of parameters and produces one or more derived keys. The password is called the base key in standards terminology. The salt need not be secret but must be unique. The parameters control the cost. The output can be used as a verifier, as an encryption key, or as input to another system.

The word stretching is useful because it describes exactly what happens: a short secret is turned into a longer derived value, and the stretching process is what an attacker must repeat. No entropy is created, so the derived key is only as unpredictable as the original password. The KDF's value is purely in raising the cost of each guess.

Password KDFs appear in disk encryption, password managers, document encryption, Wi-Fi security, and verifier databases. A WPA2 pre-shared key, for example, is derived with PBKDF2 over many iterations. A password manager may derive its vault key with Argon2id. A web service stores a verifier produced by a password KDF.

## The main functions

### PBKDF2

PBKDF2, specified in PKCS #5 and later RFC 8018, applies a pseudorandom function such as HMAC-SHA256 repeatedly. Its parameters are the hash function, the iteration count, the salt, and the desired output length. It is simple, standardised, and available in almost every language. Its weakness is that the computation uses little memory, so specialist hardware can run many derivations in parallel.

The core operation is:

$$
DK = \text{PBKDF2}(PRF, Password, Salt, c, dkLen)
$$

where c is the iteration count. Each additional iteration roughly adds one unit of work. Current guidance suggests a high iteration count, chosen according to the hash function and measured on target hardware.

### bcrypt

bcrypt was published in 1999 and is based on the Blowfish block cipher. It has a tunable work factor that doubles the cost for each increment, a 128-bit salt, and a design that made parallel hardware attacks harder at the time it was introduced. It remains widely used and acceptable when configured with an adequate cost. Its limitations include a 72-byte password limit in the original algorithm and no memory hardness in the sense of modern functions.

### scrypt

scrypt, published in 2009, introduced memory hardness through a construction that fills a large pseudo-random buffer and then reads from it in a pattern determined by the password. The parameters are N, a CPU and memory cost that must be a power of two; r, a block-size parameter; and p, a parallelisation parameter. Because each derivation needs substantial RAM, an attacker cannot simply add more arithmetic units. Some implementations have a time-memory trade-off parameter that must be handled carefully.

### Argon2

Argon2 won the Password Hashing Competition in 2015 and is specified in RFC 9106. It comes in three variants: Argon2d uses data-dependent memory access and is fast but potentially vulnerable to side channels; Argon2i uses data-independent access and is safer against side channels but weaker against some trade-offs; Argon2id combines both and is the recommended default for password storage. Its parameters are memory size, iteration count, parallelism, output length, and salt length, plus optional secret and associated-data fields.

The following table compares the four functions at a conceptual level.

| Function | Main cost knob | Memory use | Standard | Current status |
|---|---|---|---|---|
| PBKDF2 | Iteration count | Low | RFC 8018 | Acceptable, weaker against hardware attacks |
| bcrypt | Work factor | Low to moderate | De facto | Acceptable, password length limit |
| scrypt | N, r, p | High | RFC 7914 | Good where parameters are chosen carefully |
| Argon2id | Memory, time, parallelism | High | RFC 9106 | Recommended default |

## Choosing parameters

Parameter selection is a performance decision with security consequences. The process is to decide how much latency the service can tolerate per derivation, measure candidate settings on production-like hardware, and then choose the strongest setting within that budget with headroom for peak load.

For Argon2id, a common starting point is 64 MiB of memory, three iterations, and a parallelism that matches the available cores, then adjust based on measurement. For bcrypt, a cost of 12 or higher is often cited, again depending on hardware. For PBKDF2 with HMAC-SHA256, iteration counts in the hundreds of thousands are common in modern guidance. These figures are starting points for discussion, not universal answers; record the hardware and version with any choice.

A high cost that causes the service to time out under load is worse than a moderate cost that is actually applied. It is also possible to make a cost so high that an attacker can use it against you: if every login attempt allocates 256 MiB, a flood of attempts can exhaust memory. Rate limiting and bounded concurrency are part of the design.

## Practical work in the lab

PBKDF2 is available in Python's standard library, which makes it convenient for demonstrating the mechanics. The following uses a dummy password and a fixed salt so that the output is reproducible; a real system would generate a fresh random salt.

```python
import hashlib
import binascii

password = b"lab-only-dummy-1"
salt = b"salt1234"
iterations = 100000
derived = hashlib.pbkdf2_hmac("sha256", password, salt, iterations, dklen=32)
print(binascii.hexlify(derived).decode())
print("857dbd286adf6a62af5a7e99af7f68fb86b73a446df1a30729a7d27ec0cb2d65")
```

The second line is the value generated locally on 2026-11-25 for these exact inputs, so the two lines should match. If they do not, check the byte strings for hidden whitespace. Notice that the salt and iteration count are inputs; a verifier record must store both so that verification can repeat the derivation.

Argon2id needs an external maintained package. The setup and basic use were shown in [[Password-Hashing]]; the following example focuses on decoding and inspecting the encoded verifier.

```python
from argon2 import PasswordHasher
from argon2.parameters import Type

ph = PasswordHasher(time_cost=3, memory_cost=65536, parallelism=4)
verifier = ph.hash("lab-only-dummy-1")
print(verifier.split("$")[1:4])
```

The printed fields show the algorithm name, version, and parameter string. Encoding the parameters inside the verifier is what makes lazy rehashing possible: the application can detect an old parameter set and replace the verifier after a successful login.

A Linux command-line alternative for local experiments is `mkpasswd`, which can produce SHA-crypt and yescrypt verifiers. Check the available methods with `mkpasswd --method=help`; the list varies by version and distribution. Do not assume a method exists on your system without checking.

## Security analysis

### What the KDF defends

The KDF raises the cost of each guess in an offline attack. If a stolen database uses a well-parameterised memory-hard KDF and passwords have reasonable entropy, the attacker's budget may be exhausted before many accounts are recovered. The KDF also makes online guessing slightly more expensive for the attacker in terms of latency, but that is not its main role.

### What it does not defend

A KDF cannot fix a weak password, phishing, credential reuse, or a compromised application server. It also does not hide the salt or parameters; those are normally stored in plain text. If the pepper is stored in the database, the KDF provides no protection against database-only theft beyond its cost.

### Common errors

Using a fast hash and calling it a KDF is the most serious error. Choosing parameters from a blog post without measuring leads to either weak or unusable settings. Forgetting to store the parameters makes old verifiers unverifiable after a library upgrade. Using a KDF with a small password input limit for long passphrases can truncate input silently. Reusing a salt across accounts defeats the uniqueness property.

## Advanced topics

### KDFs for encryption keys

When deriving a key for encryption, the output length must match the cipher's requirement, and the salt and parameters must be stored with the ciphertext so that decryption can repeat the derivation. Authenticated encryption should then be used so that a wrong password is detected reliably. Avoid deriving a key and an authentication key from the same output without a proper key-separation construction; a KDF that can produce multiple outputs or a separate KDF step for each purpose is preferable.

### Memory hardness and hardware trends

The shift toward memory-hard functions reflects the growing gap between arithmetic throughput and memory bandwidth in special-purpose hardware. A function that is expensive on a CPU may be cheap on an ASIC if it uses little memory. Memory hardness ties the cost to RAM, which is expensive to scale per device. Research continues into functions with better trade-off resistance, so the algorithm identifier stored with each verifier is an important piece of future-proofing.

### Hashcat and KDF modes

Password recovery tools implement KDFs as hash modes. For example, the official Hashcat mode list includes PBKDF2-HMAC-SHA256 as mode 40024 in current versions, scrypt as 8900, and Argon2 as 34000, with bcrypt modes in the 25600 to 30600 range for common pre-hash variants. Mode numbering can change between releases, so always confirm with `hashcat -hh` on the installed version. The existence of these modes is a reminder that a KDF slows attackers but does not make attack impossible. See [[Hashcat-Overview]] and [[Supported-Hash-Formats]].

### Migration to a new KDF

Store the algorithm with each verifier, verify with the old function on login, derive a new verifier with the new function, and replace the record. Track progress and set a deadline for forced resets of inactive accounts. Keep the old implementation only as long as needed and remove it when migration completes, because unused cryptographic code is a maintenance burden.

## Standards and parameter encoding

Standards matter here because a derived value is useless if nobody can reproduce it later. PKCS #5, published as RFC 8018, defines PBKDF2 and specifies how the salt, iteration count, and output length are used. RFC 7914 does the same for scrypt with its N, r, and p parameters. RFC 9106 defines Argon2 and its encoded format, including the version field.

bcrypt has no single RFC but uses a widely deployed textual format that begins with a version marker such as `$2b$`, followed by the cost and the salt. This self-describing property is what allows a verifier database to hold records from several algorithm generations at once.

When you store a derived value, store at least the algorithm identifier, the parameters, and the salt. If any of those are implicit in application code, a future change to the default will silently break old records. A version field in the record is inexpensive insurance.

## Comparing cost knobs

The four functions expose different knobs, and understanding them helps when reading a configuration.

PBKDF2's iteration count multiplies arithmetic work linearly. Doubling it doubles the time and doubles the attacker's cost. There is no memory knob, so hardware parallelism is largely unconstrained.

bcrypt's work factor is an exponent: increasing it by one doubles the key schedule work. Its 72-byte input limit means that long passphrases are truncated unless a pre-hash step is used, and even then the construction must be reviewed.

scrypt's N parameter must be a power of two and controls both memory and CPU cost. The r parameter controls block size and p controls parallelism. The product of these determines total memory. An incorrect combination can produce a function that is either too weak or too slow.

Argon2id's memory cost is expressed in kibibytes, its time cost is the number of passes, and its parallelism is the number of lanes. The three interact: lowering memory while raising time does not provide the same resistance to hardware attacks. Follow the RFC guidance and local measurement rather than improvising.

## Practical selection guide

For a new interactive service, Argon2id with a memory cost chosen from local benchmarks is the usual starting point. Use a 16-byte random salt and a 32-byte output. Store the algorithm and parameters in the verifier string.

Where a language's Argon2 support is not available, bcrypt with a cost that produces acceptable latency is acceptable. Be aware of the input length limit and document it.

Where regulatory or platform constraints require a standard primitive, PBKDF2 with HMAC-SHA256 and a high iteration count is acceptable. Do not pair it with a fast hash and a small iteration count and call it sufficient.

For offline key protection, for example encrypting a file with a password, prefer a memory-hard KDF if the environment supports it. The attacker in that scenario has the ciphertext and can work offline without any rate limiting, so the KDF is the only barrier.

## Common misconceptions

A KDF does not create entropy. A password with twenty bits of entropy remains a twenty-bit secret after stretching; the derived value is simply more expensive to test. Strong passwords and strong KDFs are complementary.

More iterations are not always better. If the cost causes timeouts, the service may bypass it under load, which removes the protection entirely. Measure and choose a value that is actually applied.

KDF output is not automatically safe as a key for multiple purposes. Deriving an encryption key and an authentication key from the same output without separation can create weaknesses. Use a KDF that supports multiple outputs or derive each key with a distinct context label.

Hashcat supporting a KDF as a hash mode is not evidence that the KDF is weak. It means the function is deterministic and implementable, which all password KDFs are. The mode's measured speed tells you how much protection the chosen parameters provide in practice.

## Summary

Password KDFs stretch a low-entropy password into a derived value by applying a costly salted computation. PBKDF2 is simple and standard but not memory-hard; bcrypt is widely deployed with a tunable work factor; scrypt and Argon2 add memory hardness, with Argon2id the recommended default. Parameters must be measured on the target hardware and stored with each verifier. A KDF raises the price of guessing but cannot rescue a weak password or replace other authentication controls.

## Related notes

- [[Password-Hashing]]
- [[Salting]]
- [[Peppering]]
- [[Password-Storage]]
- [[Hashcat-Overview]]

## References

- [RFC 8018: PKCS #5: Password-Based Cryptography Specification Version 2.1](https://www.rfc-editor.org/rfc/rfc8018) — K. Moriarty et al., IETF, January 2017. Accessed 2026-11-25.
- [RFC 9106: Argon2 Memory-Hard Function for Password Hashing and Proof-of-Work Applications](https://www.rfc-editor.org/rfc/rfc9106) — A. Biryukov et al., IETF, September 2021. Accessed 2026-11-25.
- [RFC 7914: The scrypt Password-Based Key Derivation Function](https://www.rfc-editor.org/rfc/rfc7914) — C. Percival and S. Josefsson, IETF, August 2016. Accessed 2026-11-25.
- [hashlib.pbkdf2_hmac documentation](https://docs.python.org/3/library/hashlib.html#hashlib.pbkdf2_hmac) — Python Software Foundation, current. Accessed 2026-11-25.
- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-25.
- [Hashcat Wiki — main page and hash mode list](https://hashcat.net/wiki/doku.php?id=hashcat) — Hashcat Project, current as of 2026-11-25. Accessed 2026-11-25.
