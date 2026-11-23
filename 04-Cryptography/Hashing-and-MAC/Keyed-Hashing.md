---
title: Keyed Hashing
aliases:
  - Keyed Hash Function
  - Secret-prefix hash
tags:
  - cryptography
  - hashing
  - mac
  - kdf
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Keyed Hashing

> [!info]+ Key idea
>
> Keyed hashing means mixing a secret key into a hash computation so that only key holders can reproduce the result. Done properly it yields a MAC such as HMAC; done naively with a prefix or suffix it yields a construction vulnerable to length extension or collision attacks.

A keyed hash function is a hash function that takes two inputs: a message and a secret key. Its output is a short digest that depends on both. The purpose is to obtain authentication, integrity checking, key derivation, or password protection from a hash primitive. The phrase covers several quite different designs, and the main job of this note is to separate the safe ones from the unsafe ones and to explain why the difference matters.

The safest and most studied keyed hash construction is [[HMAC]]. It is used as a MAC in protocols and as the internal pseudorandom function of [[PBKDF2]] and [[HKDF]]. Password hashing functions such as [[Argon2]] also use keyed hashing internally, but they add memory cost and work factors because the security game is different. The naive constructions, by contrast, appear constantly in home-grown code and are a frequent source of real vulnerabilities; they are catalogued in [[Keyed-Hashing-Mistakes]].

## What it means to key a hash

An unkeyed hash $H(m)$ is a public function: anyone can compute it. A keyed hash $H_K(m)$ depends on a secret $K$, so an attacker without $K$ cannot compute the output for a new message. This single change converts a checksum into an authenticator.

The desirable properties of a keyed hash are:

- It is deterministic. The same $(K,m)$ always gives the same output.
- It is keyed. Without $K$, computing $H_K(m)$ for a new $m$ is infeasible.
- It is unforgeable. Given valid outputs for chosen messages, producing one for a new message is infeasible.
- It is pseudorandom. The output is computationally indistinguishable from random bytes of the same length when $K$ is secret and $m$ is new.

The last property is what makes a keyed hash useful as a KDF: if the output looks random, it can serve as an encryption key, a nonce-derived mask, or a session key. HMAC is proven to be a pseudorandom function under reasonable assumptions about the underlying compression function, which is why it is the default choice for both MACs and KDFs.

## The naive constructions and why they fail

Developers who have not studied MAC design usually reach for one of three constructions. Understanding their failures is the fastest way to appreciate what HMAC is doing.

### Secret prefix: $H(K \parallel m)$

This seems reasonable: the attacker cannot reproduce the input without $K$. The problem is the length-extension property of Merkle-Damgård hashes (MD5, SHA-1, SHA-2). These hashes process a message block by block and output the final chaining state. An attacker who observes $H(K\parallel m)$ for an unknown $K$ learns the internal state after processing $K\parallel m\parallel \text{padding}$. They can then continue the hash computation with chosen suffix bytes and obtain a valid digest for $K\parallel m\parallel \text{padding}\parallel \text{suffix}$, without knowing $K$. If a protocol verifies by recomputing $H(K\parallel m')$ over the extended message, forgery succeeds. This attack is described in detail in [[Hash-Based-Authentication]] and in the attack note [[Hash-Length-Extension-Attacks]] (planned in Module 6).

### Secret suffix: $H(m \parallel K)$

This resists length extension, because the secret comes after the message and the attacker cannot append anything after it. However, for Merkle-Damgård hashes it is vulnerable to a birthday-style collision attack. An attacker who can find two different messages $m_1$ and $m_2$ with $H(m_1)=H(m_2)$ will get identical tags under the same key. Finding such collisions requires about $2^{L/2}$ work for an $L$-bit hash, which is $2^{128}$ for SHA-256 and infeasible, but only $2^{64}$ for MD5 and $2^{80}$ for SHA-1, both of which are broken. More importantly, the construction lacks a security proof and subtle multi-query attacks exist. It should not be used.

### Envelope: $H(K_1 \parallel m \parallel K_2)$

Using two keys improves matters but still does not give the clean security reduction of HMAC, and it requires managing two secrets. The extra complexity buys little over the standard construction.

> [!warning]+ Never invent your own keyed hash
>
> The three constructions above are the ones most often written by hand. None is a substitute for HMAC. Use a standard primitive from a maintained library; the design of secure keyed hashing took the cryptographic community several years and several published attacks to settle.

## HMAC as the reference construction

HMAC applies the key twice, with two different pads, so that the message is processed inside an inner hash and the result is processed by an outer hash starting from a hidden state. The formula is:

$$
\operatorname{HMAC}(K,m) = H\bigl((K' \oplus \text{opad}) \parallel H\bigl((K' \oplus \text{ipad}) \parallel m\bigr)\bigr)
$$

Here $K'$ is the key normalised to one block, $\text{ipad}$ and $\text{opad}$ are fixed byte patterns, and $H$ is the underlying hash. [[HMAC]] derives this formula step by step and explains why it defeats length extension. For the purposes of this note, the important observation is that the design does not try to "hide" the key by placing it next to the message. It uses the key to select two different hash inputs, so that an attacker cannot continue either computation.

## Keyed hashing versus key derivation

The same primitive can serve two different goals, and confusing them causes design errors.

When keyed hashing is used as a MAC, the input message is known to the attacker and often to the whole network. The goal is to prevent the attacker from producing a valid tag for a modified message. HMAC-SHA-256 is the standard tool.

When keyed hashing is used as a KDF, the input is a high-entropy secret such as a Diffie-Hellman shared value, and the goal is to produce one or more pseudorandom keys of the right lengths. [[HKDF]] defines an extract-and-expand construction built on HMAC that is specifically designed for this purpose. The "extract" step concentrates entropy from the input into a short pseudorandom key, and the "expand" step derives multiple outputs using context strings.

When keyed hashing is used for password storage or password-based key derivation, the input has low entropy and the attacker can guess it offline. Fast keyed hashes are useless here; the construction must be deliberately slow and memory-hard, as in [[PBKDF2]], [[bcrypt]], [[scrypt]], and [[Argon2]]. This distinction is the single most important reason not to reuse a MAC as a password hashing function.

The following table summarises the three settings.

| Setting | Input entropy | Attacker model | Suitable primitive |
|---|---|---|---|
| Message authentication | Key is secret, message public | Chooses messages, observes tags | HMAC, CMAC, Poly1305 |
| Key derivation from a secret | High-entropy shared secret | Observes public context | HKDF |
| Password hashing | Low-entropy guessable secret | Offline dictionary attack | Argon2id, scrypt, PBKDF2 |

## Keyed hashing with SHA-3

SHA-3 differs from SHA-2 internally: it uses the sponge construction rather than Merkle-Damgård. A sponge does not expose its full internal state in the output, so plain length extension does not apply to SHA-3. One might therefore think that $H(K\parallel m)$ is safe with SHA-3. It is still not a standard MAC: it lacks the broad analysis that HMAC has, and the security of the result depends on details of capacity and output length.

For SHA-3, the standard keyed construction is KMAC, defined in NIST SP 800-185. KMAC uses the sponge's ability to absorb a key and a domain-separation string directly, and provides both a MAC and a XOF variant. Where SHA-3 is required, prefer KMAC over an improvised keyed hash. [[SHA-3]] and [[SHAKE128]] introduce the sponge and extendable-output functions that KMAC builds on.

## Implementation patterns

The following example shows the three uses of keyed hashing with maintained Python libraries.

```python
# Objective: demonstrate keyed hashing for MAC, KDF and password hashing.
# Dependencies: pip install cryptography argon2-cffi, Python 3.11+
# Illustrative only. Keys shown here are random for a local lab.

import hashlib
import hmac
import os

from cryptography.hazmat.primitives.kdf.hkdf import HKDF
from cryptography.hazmat.primitives import hashes
from argon2.low_level import hash_secret_raw, Type

key = os.urandom(32)

# 1. MAC: HMAC-SHA-256
tag = hmac.new(key, b"message", hashlib.sha256).digest()

# 2. KDF: HKDF-SHA-256 extract and expand
shared_secret = os.urandom(32)
hkdf = HKDF(algorithm=hashes.SHA256(), length=32,
            salt=os.urandom(16), info=b"session keys")
session_key = hkdf.derive(shared_secret)

# 3. Password hashing: Argon2id with a random salt
salt = os.urandom(16)
password_hash = hash_secret_raw(
    secret=b"correct horse battery staple",
    salt=salt,
    time_cost=2,
    memory_cost=19456,      # 19 MiB, see current OWASP guidance
    parallelism=1,
    hash_len=32,
    type=Type.ID,
)
print(len(tag), len(session_key), len(password_hash))  # 32 32 32
```

Each use has a different parameter set and a different attacker model. The HMAC tag is fast to compute and verify. HKDF consumes a high-entropy secret and derives a key with explicit context. Argon2id deliberately burns memory and time to slow down password guessing. They are not interchangeable.

Work-factor values are examples that reflect current OWASP minimum guidance at the time of writing; they are not universal constants. Tune them against the target hardware and recheck current guidance before deploying; [[Work-Factors]] covers this in detail.

## Security requirements

Keys for keyed hashing should come from a cryptographically secure generator or from a KDF. At least 128 bits of key entropy is the normal minimum. Keys must be separated by purpose: a key used for HMAC should not also be used for encryption or for a different protocol, because cross-protocol use can turn one oracle into an attack on another. [[HKDF]] and [[Key-Derivation-Functions]] explain how to derive distinct subkeys from one master secret.

Outputs should be at least 128 bits for authentication. Truncation reduces forgery resistance. For key derivation, output length should match the requirement of the consuming algorithm, typically 32 bytes for AES-256 or ChaCha20.

Verification must use a constant-time comparison such as `hmac.compare_digest`; see [[Timing-Safe-Comparison]].

## Summary

Keyed hashing adds a secret to a hash computation. The naive prefix and suffix constructions are insecure for Merkle-Damgård hashes because of length extension and collision structure. HMAC is the standard, analysed construction and serves both as a MAC and as the pseudorandom function inside KDFs. KMAC is the corresponding standard for SHA-3. The same primitive must not be reused across authentication, key derivation, and password hashing, because each setting faces a different attacker and demands different cost parameters.

## Historical lessons

The 1990s supplied a cautionary history for keyed hashing. Systems used constructions such as $H(K\parallel m)$, $H(m\parallel K)$, and $H(K\parallel m\parallel K)$ because hash functions were available and block ciphers were not always easy to deploy. Researchers then demonstrated length-extension attacks against the prefix form and collision-based attacks against the suffix form. The IPsec and SNMP communities had to revise specifications as a result.

HMAC was proposed in 1996 as a construction with a proof. Its acceptance was not immediate: implementers had to accept that two hash passes were necessary and that the key needed normalisation. RFC 2104 settled the design in 1997, and NIST's FIPS 198 gave it regulatory standing. The episode is a useful model for evaluating new keyed-hash proposals: a construction should come with a reduction to a well-studied primitive, published vectors, and support in maintained libraries before anyone deploys it.

SHA-3 introduced a different internal structure. Because the sponge construction does not reveal its full state, plain length extension does not apply. That did not lead to a rush of $H(K\parallel m)$ deployments: NIST standardised KMAC in SP 800-185 instead, precisely so that domain separation and variable-length output would be handled correctly. [[Sponge-Construction]] explains the underlying difference.

## Security definitions in more detail

A keyed hash used as a MAC should be existentially unforgeable under chosen-message attack. An attacker may request tags for adaptively chosen messages and wins by producing a valid tag for any new message. This is a strong requirement: it rules out attacks that recover the key, attacks that predict tags for new messages, and attacks that manipulate existing tags.

A keyed hash used as a PRF has an even stronger requirement. An attacker with oracle access must not be able to distinguish the function from a truly random function of the same input and output lengths. PRF security implies MAC security, which is why KDFs built from PRFs are also good MACs.

For password KDFs the definition changes. The attacker is given the salt and the derived value and tries to guess the password. The security parameter is the work factor rather than the key length. A function can be an excellent PRF and a terrible password KDF; HMAC-SHA-256 is exactly that case.

## Domain separation as a design rule

Domain separation means making inputs to different uses of the same primitive distinct so that a result from one context cannot be used in another. The simplest method is a fixed prefix string. For a MAC:

$$
T = \operatorname{HMAC}\bigl(K,\ \texttt{"app-v1/session-cookie"} \parallel m\bigr)
$$

For HKDF the equivalent mechanism is the `info` parameter. For signatures, standards such as RFC 8032 hash a domain-separation prefix into the message. Without it, a signature on one type of object might be valid as a signature on another type.

A related rule is to include lengths when concatenating variable-length fields. Concatenating a one-byte field `A` and a two-byte field `BC` gives the same bytes as a two-byte field `AB` and a one-byte field `C`. Fixed-width encodings or explicit length prefixes remove the ambiguity. [[Message-Integrity]] shows a verification function that follows this rule.

## Key lifecycle for keyed hashes

Keys used for keyed hashing should be generated with a cryptographically secure generator, stored in a key store or secrets manager, and rotated according to a defined schedule. At least 128 bits of entropy is the normal minimum; 256 bits is common.

Rotation requires the verifier to know which key version was used. Protocols often include a key identifier alongside the tag, or derive versioned keys from a master secret using HKDF with labels such as `key-v3`. During rotation the verifier accepts tags from both the old and new keys, then retires the old one.

Never use a key for both keyed hashing and encryption. HMAC keys and AES keys may look like random bytes, but cross-use creates cross-protocol attacks. Derive separate keys with a KDF and label each purpose. [[Key-Derivation-Functions]] explains the general approach.

Destruction matters too. Keys in memory should be overwritten when no longer needed, though Python's immutable bytes objects make this difficult; this is one reason high-security applications use native code or specialised memory handling. Keys in configuration files should be removed from source history, not merely deleted from the working tree.

## Choosing a keyed hash in practice

For a standalone MAC over network messages, use HMAC-SHA-256. It is supported everywhere, has conformance vectors, and needs no nonce.

For a user-facing web token that many services must verify, reconsider whether a shared key is appropriate. A signature is usually better because verifiers must not be able to forge tokens; see [[MAC-vs-Digital-Signature]].

For a high-speed protocol where both endpoints share a key and nonces can be managed, AES-GCM or ChaCha20-Poly1305 gives authentication and confidentiality together.

For deriving keys from a shared secret, use HKDF, not a bare keyed hash. For deriving keys or verifiers from a password, use Argon2id, scrypt, bcrypt, or PBKDF2. The differences are not stylistic: each construction is designed for a particular attacker model.

## References

- [RFC 2104: HMAC: Keyed-Hashing for Message Authentication](https://www.rfc-editor.org/rfc/rfc2104) — H. Krawczyk, M. Bellare, R. Canetti, IETF, February 1997. Accessed 2026-11-24.
- [FIPS 180-4: Secure Hash Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.180-4.pdf) — NIST, August 2015. Accessed 2026-11-24.
- [NIST SP 800-185: SHA-3 Derived Functions: cSHAKE, KMAC, TupleHash, and ParallelHash](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-185.pdf) — NIST, December 2016. Accessed 2026-11-24.
- [RFC 5869: HMAC-based Extract-and-Expand Key Derivation Function (HKDF)](https://www.rfc-editor.org/rfc/rfc5869) — H. Krawczyk, P. Eronen, IETF, May 2010. Accessed 2026-11-24.
- [FIPS 202: SHA-3 Standard: Permutation-Based Hash and Extendable-Output Functions](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.202.pdf) — NIST, August 2015. Accessed 2026-11-24.
- [Python `hmac` module documentation](https://docs.python.org/3/library/hmac.html) — Python Software Foundation, current. Accessed 2026-11-24.
