---
title: Salt
aliases:
  - Cryptographic Salt
  - Password Salt
tags:
  - cryptography
  - passwords
  - hashing
  - randomness
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Salt

> [!info]+ Key idea
>
> A salt is a unique, random, non-secret value included in each password hash computation. It makes identical passwords produce different hashes and forces an attacker to attack each account separately instead of using one precomputed table.

A salt is one of the simplest and most important defences in password storage. It is a byte string generated randomly for each account and fed into the password hashing function alongside the password. It is not a secret: it is stored in the database next to the hash, and it is assumed known to an attacker. Its value comes from uniqueness and unpredictability at generation time, not from concealment.

The role of salts is best understood by contrast. Without a salt, the same password always produces the same hash. An attacker who steals a database can group identical hashes, reuse one lookup table across every breach, and precompute candidate hashes long before any breach occurs. With a unique salt per account, those shortcuts disappear. See [[Password-Hashing]] for the overall context and [[Pepper]] for the secret companion value that is often confused with salt.

## What a salt accomplishes

Suppose two users choose the same password "summer2026". With an unsalted hash, their stored digests are identical. An attacker sees this immediately and knows one cracked password unlocks both accounts. Across many breaches, the most common passwords can be recovered by comparing hashes against a single precomputed table.

With unique salts $s_A$ and $s_B$, the stored values are:

$$
h_A = \operatorname{KDF}(password, s_A), \qquad h_B = \operatorname{KDF}(password, s_B)
$$

Even though the passwords match, $h_A$ and $h_B$ differ. The attacker must run the expensive KDF separately for each salt and each candidate password. Precomputation for one account does not help with another.

The security gain is substantial but bounded. A salt does not make a weak password stronger in an information-theoretic sense; it removes amortisation. If an attacker is targeting one specific account, the salt provides little protection beyond preventing a precomputed table. The slow work factor of the KDF is what makes each guess expensive. [[Work-Factors]] explains that part.

## Salt properties

A good salt has three properties.

It is unique. Every account, and ideally every hash computation, gets a different salt. Reusing a salt between two accounts partially restores the amortisation problem.

It is random and unpredictable. The salt should be drawn from a cryptographically secure generator. Predictable salts, such as a username or a counter, allow an attacker to precompute tables for likely values before the breach. Note that uniqueness alone would be enough if the salt were guaranteed never to repeat, but randomness is the practical way to achieve that across distributed systems.

It is long enough. 128 bits (16 bytes) is the standard recommendation. RFC 9106 recommends a 16-byte salt for Argon2 and notes that 64 bits is acceptable only where space is tightly constrained. A 64-bit salt has a birthday collision probability of about $2^{-32}$ after roughly $2^{32}$ salts, which in large systems is not negligible.

Salts may be stored in cleartext. They are not secrets, and hiding them provides no meaningful benefit because an attacker with the database already has them. Trying to keep a salt secret while also storing it beside the hash is a category error; the value that should be kept secret is a pepper, discussed in [[Pepper]].

## Generating and storing salts

```python
import os
import secrets

# Preferred for clarity in security-sensitive code.
salt_a = secrets.token_bytes(16)

# Equivalent and also correct.
salt_b = os.urandom(16)

print(len(salt_a), len(salt_b))   # 16 16
```

Never use `random.randint`, `random.choice`, or a timestamp as a salt. The `random` module uses a pseudorandom generator designed for simulation, not for security, and its state can be recovered from observed outputs; see [[Secure-Random-Number-Generation]].

Salts are usually stored as part of an encoded hash string. The modular PHC string format used by Argon2 and several other functions looks like this in structure:

```text
$argon2id$v=19$m=19456,t=2,p=1$c2FsdCBieXRlcw$...
```

The `salt` field holds a base64-encoded salt, while earlier fields record the algorithm, version, and cost parameters. Storing everything in one string avoids a common bug: losing the association between a hash and the salt used to create it. Password hashing libraries produce such strings automatically, and [[Password-Storage-Design]] explains how to handle them.

The salt must be generated before the KDF runs and passed to it, not appended to the resulting hash. Appending a salt after hashing would not affect the computation and would provide no protection.

## Salts in different algorithms

Every password hashing function accepts a salt, but parameter names and recommended lengths differ.

PBKDF2 takes a salt that is concatenated with the block index in each iteration; RFC 8018 recommends at least 8 bytes, and modern practice uses 16 bytes. [[PBKDF2]] gives the formula.

bcrypt embeds a 16-byte salt in its encoded output string. The implementation handles generation; callers generally do not supply their own. [[bcrypt]] describes the format.

scrypt takes a salt parameter, typically 16 bytes or more. RFC 7914 does not mandate a length, but 16 bytes is the common choice. [[scrypt]] covers its parameters.

Argon2 recommends a 16-byte salt and requires that it be unique per password. RFC 9106 allows a secret value and associated data as additional optional inputs, but these are not substitutes for the salt. [[Argon2]] explains the inputs.

HKDF is different. It takes a salt in the extract step, but that salt need not be secret or unique per user; it is more accurately a noncesque value that selects a hash table. [[HKDF]] clarifies the distinction.

## Common mistakes

Reusing one global salt for all users is a frequent error, often caused by generating a salt at application startup. This reduces the protection to that of an unsalted hash for the purpose of cross-account amortisation, although it still prevents generic rainbow tables built for unsalted hashes.

Using a username or email address as a salt makes the salt predictable. An attacker can precompute for targeted users before obtaining the database. It also cannot be changed without changing the identifier.

Using a short salt, such as 4 bytes, increases collision probability. With $2^{32}$ possible salts and a large user base, collisions become likely, and two users with the same password and same salt would again have identical hashes.

Deriving the salt from the password is circular and useless: it becomes a deterministic function of the password, so identical passwords still produce identical stored values.

Storing the salt in a separate table without a reliable foreign key risks losing the association during backup restores or migrations. Store salt and hash together in one encoded field.

Treating the salt as a pepper and hiding it in source code confuses the two concepts. If it is in source code, it is shared across all users and cannot provide uniqueness.

## Salt versus pepper

The distinction is worth stating plainly.

| Property | Salt | Pepper |
|---|---|---|
| Secret? | No | Yes |
| Unique per user? | Yes | Usually global, sometimes per user |
| Stored with hash? | Yes | No, kept in configuration or HSM |
| Main purpose | Prevent amortisation and precomputation | Add a secret not available from database alone |
| Rotation | Easy, requires rehash on next login | Requires re-encryption or dual support |

A salt is stored in the database and is known to the attacker. A pepper is kept outside the database and is unknown to an attacker who steals only the database. Both can be used together. [[Pepper]] covers the operational trade-offs.

## Summary

A salt is a unique, random, non-secret value fed into each password hash. It ensures that identical passwords yield different hashes, defeats precomputed lookup tables, and forces attackers to pay the full KDF cost for every account and every guess. Use at least 16 bytes from `secrets.token_bytes` or `os.urandom`, store it with the hash in a single encoded string, and never reuse a salt between accounts. A salt does not replace a slow KDF and should not be confused with a pepper.

## A concrete illustration

The effect of salting is easiest to see with a deliberately simple example. Use an insecurely fast hash only to make the point, and never store real passwords this way.

```python
import hashlib

def weak_hash(password: str, salt: bytes) -> str:
    return hashlib.sha256(salt + password.encode()).hexdigest()

salt_a = bytes.fromhex("00000000000000000000000000000001")
salt_b = bytes.fromhex("00000000000000000000000000000002")

print(weak_hash("summer2026", salt_a))
print(weak_hash("summer2026", salt_b))
```

The two outputs differ even though the password is identical. An attacker who obtains both records cannot tell that the passwords match, and a precomputed table for the first salt is useless for the second. The salts shown here are sequential only to keep the example readable. Real salts must be random; see the note on predictability above.

If the salt were empty or global, both records would contain the same digest, revealing a shared password instantly. This is exactly what happened in several historical breaches where unsalted hashes were published.

## Salt length and collision probability

A salt of $b$ bits has $2^b$ possible values. With $u$ users, the expected number of salt collisions is approximately:

$$
E[\text{collisions}] \approx \frac{u(u-1)}{2^{b+1}}
$$

For $b=64$ and $u=10^{9}$ users, this is roughly $10^{18}/2^{65}$, or about 0.027. That is small but not negligible at very large scale. For $b=128$, the expected value is about $10^{-20}$, which is safe for any conceivable system. This is the arithmetic behind the 16-byte recommendation.

The collision matters because two users with the same password and the same salt would have identical hashes. An attacker cracking one would immediately know the other's password. A 128-bit salt makes that event vanishingly unlikely.

Note that the salt does not need to be unique globally across all applications, only within one hash database. Two different services can use the same salt value without weakening each other, because their stored hashes and possibly their peppers differ.

## Rainbow tables and precomputation

Before salts were standard, attackers could compute a large table mapping candidate passwords to their hashes once and reuse it for every breach. A rainbow table is a space-efficient way to store such a mapping using chains of hash and reduction functions. It trades lookup time for storage and can cover a large fraction of common passwords.

Salts defeat this because the table would have to be recomputed for each salt. A unique 128-bit salt per user makes precomputation completely impractical. This is the historical reason salts became mandatory in password storage, and it remains a good way to explain their purpose.

Modern attacks rarely use classic rainbow tables because GPU cracking is fast enough to compute hashes on demand. But the principle still holds: the salt prevents an attacker from reusing work across accounts or across breaches.

## Salts outside password storage

Salts appear in other protocols, but their role changes. In HKDF the extract step takes a salt that selects a hash family; it need not be unique per user and is often a fixed value in a protocol specification. In challenge-response protocols a salt-like value may be used to make a stored verifier unique. In key derivation for encryption, a salt ensures that encrypting the same password under different deployments produces different keys.

Do not assume that every field called "salt" has the same requirements. Read the specification of the primitive or protocol. For password hashing, uniqueness and randomness are essential; for HKDF extraction, they are helpful but not always required. [[HKDF]] explains the different role.

## Testing salt handling

A test suite for password storage should verify that hashing the same password twice produces two different stored strings, that the salt field has the expected length, that verification succeeds with the stored string, and that changing a single byte of the salt causes verification to fail. A migration test should confirm that hashes created with a previous salt length remain verifiable.

If the library generates the salt internally, extract it from the encoded hash string with the library's parsing function rather than parsing base64 by hand. [[Password-Storage-Design]] shows the PHC format that carries the salt alongside parameters.

## Salts and parallel cracking

Modern cracking tools distribute work across many GPUs and often assign different salts to different workers. A unique salt per account does not prevent this; it simply means that each worker must complete a full KDF evaluation for each guess-account pair. The salt's value is that a single computation cannot be reused for another account. This is why salts matter even when attackers have enormous parallel capacity.

The cost of a parallel attack with $u$ accounts and $g$ guesses per account is roughly $u \cdot g \cdot c$, where $c$ is the KDF cost. Without salts, precomputation reduces the effective cost to roughly $g \cdot c$ plus table storage, because one table serves all accounts. The difference is a factor of $u$, which for a large breach is enormous.

A global salt would reduce the factor from $u$ to 1 if all accounts shared it, which is why per-user uniqueness is not optional. A per-application salt shared by all users of that service is better than nothing against generic tables but still allows amortisation within the breach.

## Salting and hash migration

When an application migrates from a weak hash to a stronger one, the salt is part of the data that must be preserved or regenerated. If the old scheme used a short salt, the new hash should use a fresh 16-byte salt generated at migration time. The old record must remain verifiable until the user logs in, so store both formats or include a scheme version.

A common error is reusing the old salt with the new KDF to avoid storing an extra field. This preserves any weakness in the old salt. Generate a new salt whenever the KDF changes; [[Password-Storage-Design]] describes the migration flow.

## Generating salts in web frameworks

Most password hashing libraries generate the salt internally and include it in the encoded string. Passing a salt argument manually is usually a mistake unless the application has a specific reason. `PasswordHasher.hash()` from `argon2-cffi`, `bcrypt.hashpw()` with `gensalt()`, and `cryptography`'s KDF `derive()` calls all handle salts in their own way. The application's responsibility is to store the resulting string intact and to avoid generating salts from anything other than a secure random source.

If a framework stores salt and hash in separate fields, verify after a database restore that the pairs are still aligned. A migration that copies only one column produces records that can never be verified. [[Password-Storage-Design]] recommends a single encoded field for this reason.

## References

- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-24.
- [RFC 8018: PKCS #5: Password-Based Cryptography Specification Version 2.1](https://www.rfc-editor.org/rfc/rfc8018) — K. Moriarty et al., IETF, January 2017. Accessed 2026-11-24.
- [RFC 9106: Argon2 Memory-Hard Function](https://www.rfc-editor.org/rfc/rfc9106) — A. Biryukov, D. Dinu, D. Khovratovich, S. Josefsson, IETF, September 2021. Accessed 2026-11-24.
- [Python `secrets` module documentation](https://docs.python.org/3/library/secrets.html) — Python Software Foundation, current. Accessed 2026-11-24.
- [NIST SP 800-63B: Digital Identity Guidelines](https://pages.nist.gov/800-63-3/sp800-63b.html) — NIST, June 2017, with later updates. Accessed 2026-11-24.
- [Password Hashing Competition recommendation](https://password-hashing.net/) — Password Hashing Competition, 2015. Accessed 2026-11-24.
