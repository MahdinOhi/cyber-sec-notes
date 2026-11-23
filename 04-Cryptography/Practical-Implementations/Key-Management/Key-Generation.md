---
title: Key Generation
aliases:
  - Generating Cryptographic Keys
  - Secure Key Creation
tags:
  - cryptography
  - key-management
  - randomness
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Key Generation

> [!info]+ Key idea
>
> A cryptographic key is only as strong as the randomness used to create it. Key generation is the first and most critical stage of the key lifecycle because every later protection, from storage to rotation, inherits the strength or the weakness of the key produced here.

## Introduction and purpose

Key generation is the process of creating keying material (the secret numbers or byte strings that cryptographic algorithms use) in a way that makes each key unpredictable to anyone who is not authorised to know it. The word "unpredictable" is precise: an attacker who observes some generated keys must not be able to guess any other generated key, even with unlimited computing power, except by brute-force searching the entire key space.

This note is part of the Key-Management group in Module 7. It assumes the mathematical foundations of [[Randomness-and-Entropy]] and [[Secure-Random-Number-Generation]] from Module 1 and connects to [[Key-and-Nonce-Generation]] in Module 2. It explains how keys are generated for symmetric algorithms such as AES, for asymmetric algorithms such as RSA and elliptic curves, and for derived keys such as those produced by [[HKDF]] and [[Key-Derivation-Functions]].

Generation is not merely a single call to a random number function. A complete generation procedure also decides the algorithm, the key size, the source of randomness, whether the key is generated inside a hardware boundary, how it is labelled, and how it is immediately protected. Skipping any of those decisions is a common cause of real-world compromise.

## The complete key lifecycle in context

Key generation sits at the start of a lifecycle that every key follows from birth to destruction. The diagram below shows the whole lifecycle so that the role of generation is clear. Later notes in this group expand each stage.

```mermaid
flowchart TD
    A["1 Plan and policy: algorithm, key size, lifetime"] --> B["2 Generate: unpredictable random keying material"]
    B --> C["3 Register and label: owner, purpose, ID, dates"]
    C --> D["4 Distribute and install: secure channel to authorised entity"]
    D --> E["5 Store and protect: secrets inside a trust boundary"]
    E --> F["6 Use: encrypt, decrypt, sign, verify, derive"]
    F --> G{"7 Rotate: replace at end of crypto period"}
    G -->|"still valid"| F
    G -->|"new key active"| H["8 Retire old key from new operations"]
    H --> I["9 Expire: reach end of lifetime"]
    I --> J["10 Archive or escrow: recovery of old data only"]
    I --> K["11 Revoke: emergency invalidation"]
    K --> L["12 Destroy: cryptographically erase all copies"]
    J --> L
    L --> A
```

The lifecycle is a loop, not a straight line. When a key is destroyed, a new key is planned and generated to replace its function. Generation therefore repeats continuously in any healthy system. The dashed idea of "birth" is misleading: in practice generation is a routine operational event, and the discipline comes from making every occurrence an identical, auditable procedure.

In the diagram, stage 2 is this note. Stage 1 sets the parameters that generation consumes: for example, a policy that says "all new symmetric encryption keys are 256-bit AES keys with a one-year cryptoperiod." Stages 3 and 4 then take the freshly generated key and attach identity to it before it is used. A key generated without identity is a secret nobody can manage.

## How failures at generation defeat strong algorithms

A common misconception is that a strong algorithm compensates for a weak key. It does not. AES-256 with a key chosen from only one million possibilities offers about twenty bits of real security, not 256, because an attacker searches the million possibilities rather than the $2^{256}$ key space. The algorithm is perfect; the key is the weak link.

The same reasoning applies to every family of algorithms:

- If a symmetric key is produced by a predictable pseudo-random number generator (PRNG, an algorithm that produces numbers that look random but are determined by an internal state), an attacker who recovers or guesses that state reproduces every key.
- If an RSA prime is generated with insufficient randomness or from a small set of candidates, two keys may share a prime. Computing the greatest common divisor of their public moduli then factors both in seconds. This has been observed on a large scale in keys collected from the internet, and it is caused by poor entropy during generation, not by a flaw in RSA.
- If an elliptic-curve private key is generated from a weak source, an attacker who guesses the scalar recovers the corresponding public key's secret directly.
- If a password-derived key uses a low-entropy password, offline guessing succeeds regardless of the strength of the wrapping cipher. [[Password-Hashing]] and [[Argon2]] address that case.

NIST SP 800-57 Part 1 states the principle directly: the security of a cryptographic system depends on the secrecy, strength, and proper management of its keys, and weak key generation invalidates the strength claimed for the algorithm. The defensive consequence is that generation must use a approved random bit generator (RBG), with a security strength at least equal to the strength of the key being produced.

## Technical details

### What counts as a strong key

The effective strength of a key is the amount of guessing work an attacker must perform, measured in bits. A uniformly random $n$-bit key has $2^n$ possibilities and therefore $n$ bits of strength. Important mappings from current guidance:

- AES-128 provides 128 bits of security.
- AES-192 provides 192 bits, and AES-256 provides 256 bits, although the security of a system is often limited to 128 bits by other components such as SHA-256 collision resistance.
- A 256-bit elliptic curve such as P-256 or Curve25519 provides roughly 128 bits of security.
- RSA needs much larger keys for equivalent strength: 3072-bit RSA is roughly comparable to 128-bit symmetric security.

For new systems, current NIST guidance in SP 800-57 Part 1 and SP 800-131A Rev. 2 permits AES-128 and above, and recommends at least 3072 bits for RSA and finite-field Diffie-Hellman where 128-bit security is required. Keys below those sizes are legacy-only.

### Random bit generators

Three constructs appear in standards and code:

- A true random number generator (TRNG) harvests physical unpredictability such as electronic noise. It supplies entropy (unpredictable information, measured in bits) but is slow and can fail.
- A hash-based or block-cipher-based deterministic random bit generator (DRBG) takes a seed containing entropy and expands it into many apparently random bits. NIST SP 800-90A defines Hash_DRBG, HMAC_DRBG, and CTR_DRBG.
- The operating system combines hardware and software entropy sources into a pool and exposes an interface such as `getrandom(2)` on Linux, `CryptGenRandom` or BCryptGenRandom on Windows, or `/dev/urandom`. Python's `secrets` module and OpenSSL's `RAND_bytes` call these interfaces.

The practical rule is to use the operating system interface and never write a custom generator. The OS interface already performs the difficult jobs of entropy estimation, reseeding, and isolation between processes.

### Generating keys by algorithm family

Symmetric keys are the simplest case: generate $n$ bits uniformly at random. For AES-256 that is 32 bytes from a cryptographically secure source.

Asymmetric key generation is more involved because the key must satisfy mathematical structure. RSA generation chooses two large random primes $p$ and $q$ such that $n = p \cdot q$ has the required bit length, then selects a public exponent $e$ and computes the private exponent $d$ as the modular inverse of $e$ modulo $\phi(n) = (p-1)(q-1)$. The primes must be independent and unpredictable; generating them from a small seed is fatal.

Elliptic-curve generation selects a private scalar $d$ uniformly at random from the interval $[1, n-1]$, where $n$ is the order of the base point, then computes the public point $Q = d \cdot G$. Uniformity matters: a scalar chosen from a biased distribution leaks information about $d$.

Derived keys are generated by a KDF such as HKDF ([[HKDF]]) from a high-entropy secret and a context string. They are not random in the same sense; they are deterministic given the input keying material. This is useful for producing many labelled subkeys from one master secret, but it means the master secret must itself be generated securely.

## Practical procedure with code

The following Python example generates three kinds of key using only maintained libraries. All values shown are local laboratory examples, not production secrets.

```python
from cryptography.hazmat.primitives.asymmetric import rsa, ec
from cryptography.hazmat.primitives.ciphers.aead import AESGCM
from cryptography.hazmat.primitives import serialization
import secrets

# 1. A 256-bit symmetric key for AES-GCM.
aes_key = AESGCM.generate_key(bit_length=256)
assert len(aes_key) == 32
print("AES key length (bytes):", len(aes_key))

# 2. An RSA key pair. public_exponent 65537 is the standard choice.
rsa_key = rsa.generate_private_key(public_exponent=65537, key_size=3072)
print("RSA modulus bits:", rsa_key.key_size)

# 3. A P-256 elliptic-curve key pair.
ec_key = ec.generate_private_key(ec.SECP256R1())
print("Curve:", ec_key.curve.name)

# 4. A raw random token suitable as a key identifier or session nonce.
token = secrets.token_bytes(16)
print("Token (hex):", token.hex())
```

Important points about this code. `AESGCM.generate_key` calls the operating system's secure random source and returns the exact number of bytes required. `rsa.generate_private_key` may take noticeable time because it must find probable primes; 3072 bits is a realistic minimum for new use. `ec.generate_private_key` is fast and produces a 256-bit scalar. `secrets.token_bytes` is the Python module intended for security-sensitive values; the `random` module is not, because it uses a Mersenne Twister whose state can be reconstructed from observed outputs.

Serialising a generated key immediately is good practice, because it forces an explicit decision about protection:

```python
pem = rsa_key.private_bytes(
    encoding=serialization.Encoding.PEM,
    format=serialization.PrivateFormat.PKCS8,
    encryption_algorithm=serialization.BestAvailableEncryption(b"lab-passphrase-123"),
)
print(pem.decode("ascii").splitlines()[0])
```

The passphrase above is a dummy laboratory value. In a real system it would come from a secret manager or hardware module, never from source code. Note that `BestAvailableEncryption` encrypts the private-key file; it does not make the key safe if the passphrase is weak.

OpenSSL CLI equivalents, useful for checking behaviour without writing code:

```bash
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:3072 -aes-256-cbc -pass pass:lab-passphrase-123 -out lab-rsa.pem
openssl genpkey -algorithm EC -pkeyopt ec_paramgen_curve:P-256 -out lab-ec.pem
openssl rand -hex 32
```

The `-pass pass:` form exposes the passphrase in the process list and shell history, so it is acceptable only in an isolated lab. Production uses a file descriptor, a prompt, or a hardware interface.

## Verification

A generated key should be checked for three properties. First, length: confirm the byte count matches the algorithm's requirement. Second, uniqueness: generate many keys in a loop and confirm no duplicates appear; duplicates would indicate a broken entropy source. Third, statistical sanity: for a large sample, check that zero and one bits appear with roughly equal frequency. Statistical tests are weak evidence of security, but they detect catastrophic failures such as a generator that always returns zero.

```python
import secrets
sample = [secrets.token_bytes(32) for _ in range(1000)]
assert len(set(sample)) == 1000
bits = "".join(format(b, "08b") for k in sample[:16] for b in k)
ratio = bits.count("1") / len(bits)
print("fraction of one bits:", round(ratio, 4))
assert 0.45 < ratio < 0.55
```

The expected fraction of one bits is near 0.5. A value far from that is a warning, not proof of a backdoor, because random fluctuations and biased hardware both produce unusual ratios.

## Security analysis

The main threats at generation are weak entropy, generator state compromise, predictable seeds, and accidental reuse. Mitigations follow directly:

- Use the operating system's cryptographically secure interface or a FIPS-validated module where policy requires it.
- Use a DRBG with a security strength at least equal to the key being generated, and reseed it according to SP 800-90A.
- Generate keys inside a hardware security module when the key must never exist in software memory; see [[Hardware-Security-Modules]].
- Never derive distinct long-term keys from a single shared secret without a proper KDF and domain separation ([[Key-Separation]]).
- Record metadata at generation time: key identifier, algorithm, size, creation time, owner, and intended purpose. [[Key-Storage]] and [[Key-Rotation]] require this information.

## Common errors and troubleshooting

- Using `random` or `Math.random()` to create keys. Replace with `secrets` or the platform CSPRNG.
- Generating an RSA key with a small exponent other than 65537 without a specific reason. Use 65537 unless a standard says otherwise.
- Reusing a key for both signing and encryption. Generate separate keys with separate purposes.
- Confusing a password with a key. A password is low-entropy input to a KDF, not a uniformly random key.
- Treating a generated key as usable before it is labelled and stored. An unlabelled secret becomes an unmanageable secret.

## Summary

Key generation converts randomness and policy into a usable secret. Its security requirement is absolute: the key must be unpredictable to every unauthorised party. A perfect algorithm with a predictable key is worthless, and most real-world cryptographic failures in this area come from poor randomness rather than from broken ciphers. Use approved random sources, correct key sizes, immediate labelling and protection, and hardware boundaries where the threat model demands them.

## References

- [NIST SP 800-57 Part 1 Rev. 5: Recommendation for Key Management, Part 1: General](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-57pt1r5.pdf) — National Institute of Standards and Technology, May 2020. Accessed 2026-11-24.
- [NIST SP 800-90A Rev. 1: Recommendation for Random Number Generation Using Deterministic Random Bit Generators](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-90Ar1.pdf) — National Institute of Standards and Technology, June 2015. Accessed 2026-11-24.
- [NIST SP 800-90B: Recommendation for the Entropy Sources Used for Random Bit Generation](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-90B.pdf) — National Institute of Standards and Technology, January 2018. Accessed 2026-11-24.
- [NIST SP 800-131A Rev. 2: Transitioning the Use of Cryptographic Algorithms and Key Lengths](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-131Ar2.pdf) — National Institute of Standards and Technology, March 2019. Accessed 2026-11-24.
- [FIPS 186-5: Digital Signature Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.186-5.pdf) — National Institute of Standards and Technology, February 2023. Accessed 2026-11-24.
- [Python secrets module documentation](https://docs.python.org/3/library/secrets.html) — Python Software Foundation, current. Accessed 2026-11-24.
- [Python cryptography documentation](https://cryptography.io/en/latest/) — Python Cryptographic Authority, current. Accessed 2026-11-24.
- [OpenSSL genpkey documentation](https://docs.openssl.org/master/man1/openssl-genpkey/) — OpenSSL Project, current. Accessed 2026-11-24.
