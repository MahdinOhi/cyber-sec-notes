---
title: Collision Attacks
aliases:
  - Hash Collision Attack
  - Collision Finding Attack
tags:
  - cryptography
  - cryptanalysis
  - hash-functions
  - integrity
type: attack-technique
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Collision Attacks

> [!info]+ Key idea
>
> A collision attack finds two different inputs that produce the same hash output. Because digital signatures and many integrity checks sign or store only the hash, a collision lets an attacker replace one message with another while keeping the same hash, defeating the protection.

---

## Definition and Scope

A collision attack finds $x \neq y$ such that $H(x) = H(y)$ for a hash function $H$. This is an attack on the collision-resistance property of a hash, one of the three core hash properties alongside preimage and second-preimage resistance. See [[Hash-Properties]].

For an ideal $n$-bit hash the generic cost is about $2^{n/2}$ work by the birthday effect, developed in [[Birthday-Attacks-Crypto]]. A collision attack is considered a break when it does substantially better than this bound, as happened with MD5 and SHA-1.

The attack is mathematical and targets the hash construction. Its consequences show up in protocols that rely on collision resistance, such as digital signatures and certificate systems.

> [!warning]+ Classification
>
> A collision attack is a mathematical break of a hash function. It is not an implementation error. However, its damage is realized at the protocol layer whenever a system treats a hash as a unique fingerprint of a message.

---

## Historical Background

The theoretical basis is the birthday attack. Practical collision attacks progressed from generic bounds to devastating construction-specific results. In 2004 Xiaoyun Wang and colleagues announced collisions for MD5 and SHA-0, and soon after for SHA-1 in reduced form. These were not brute-force birthday searches but clever differential attacks on the compression functions, far below the theoretical bounds.

In 2008 a team led by Marc Stevens constructed a chosen-prefix collision for MD5 and used it to forge a Certificate Authority certificate, demonstrating real-world impact. In 2017 the SHAttered attack produced the first full chosen-prefix collision for SHA-1, and in 2020 the SHAmbles attack improved chosen-prefix collisions for SHA-1 further. These results drove the deprecation of SHA-1 for digital signatures and certificates. See [[Chosen-Prefix-Collision-Attacks]] and [[SHA-1]].

---

## Target Algorithms and Protocols

Collision attacks target:

- Weak hash functions: MD5 (128-bit, fully broken) and SHA-1 (160-bit, practical chosen-prefix collisions). See [[MD5]] and [[SHA-1]].
- Digital signature schemes that sign a hash of a message, where a collision allows signature reuse across two messages. See [[RSA-Digital-Signatures]] and [[Digital-Signature-Fundamentals]].
- Certificate authorities and PKI, where a forged certificate can impersonate a site. See `11-Identity-and-Access-Management/`.
- Any integrity mechanism that uses a short or broken hash as a message fingerprint.

They do not break SHA-2 or SHA-3 at full output length, whose collision cost remains infeasible. See [[SHA-2]] and [[SHA-3]].

---

## Required Conditions and Attacker Capabilities

- Ability to compute many hashes on chosen inputs, which is public and cheap.
- Roughly $2^{n/2}$ work for a generic attack, or far less for broken constructions using differential methods.
- For chosen-prefix collisions, the ability to choose two different prefixes and find suffixes that make the hashes match.
- A protocol that relies on collision resistance in a way the attacker can exploit, such as signing a hash or comparing hashes for identity.

---

## Mathematical and Technical Foundation

A hash function maps arbitrary-length messages to fixed-length outputs. Collision resistance means it is computationally infeasible to find two distinct inputs with the same output. For an ideal $n$-bit hash, the number of inputs is effectively infinite while outputs number $2^n$, so collisions must exist; the question is how hard they are to find.

The generic birthday bound gives the baseline:

\[ \Pr[\text{collision after } q \text{ tries}] \approx 1 - e^{-q^2/(2^{n+1})} \]

requiring $q \approx 2^{n/2}$ trials for high probability.

Construction-specific collision attacks use differential cryptanalysis of the compression function. An attacker finds a differential characteristic through the compression function: two message blocks with a specific difference that, with some probability, produce equal chaining values. By searching for message pairs satisfying the characteristic, the attacker finds collisions far faster than the birthday bound. MD5 and SHA-1 have compression functions whose round structure lets differential trails with usable probability be constructed.

A key distinction is between:

- Classical collision: the attacker has no control over the two messages; any colliding pair suffices.
- Chosen-prefix collision: the attacker chooses two meaningful prefixes, such as two different certificate bodies, and computes suffixes that make their hashes equal. This is far more dangerous because it can be targeted at a real protocol. See [[Chosen-Prefix-Collision-Attacks]].

---

## Attack Mechanism

Generic mechanism:

- Generate random messages and compute their hashes.
- Store hashes in a table; detect when a new hash matches a stored one.
- The two messages form a collision.

Construction-specific mechanism (as used against MD5 and SHA-1):

- Find a differential characteristic through the compression function with a workable probability.
- Choose message pairs satisfying the required input difference.
- Search for pairs that actually produce a collision, using the characteristic to guide the search.
- For chosen-prefix collisions, first compute a birthday search to find suitable intermediate chaining values, then construct message blocks that bridge the chosen prefixes to those values using the differential method.

The output is two distinct messages with identical hashes, which can then be substituted in a protocol.

---

## Step-by-Step Conceptual Demonstration

Objective: find a collision in a deliberately weak toy hash, offline, and show how two different messages share a hash.

Dependencies: Python 3.11 standard library.

The example uses a tiny 16-bit output built from a real hash truncated to 4 hex digits, so a birthday collision appears quickly. It illustrates the concept; it does not attack a real hash.

```python
import hashlib

def weak_hash(message):
    # Educational toy: 16-bit output, trivially collision-prone.
    return hashlib.sha256(message).hexdigest()[:4]

seen = {}
found = None
for i in range(200000):
    m = ("lab-message-" + str(i)).encode()
    h = weak_hash(m)
    if h in seen and seen[h] != m:
        found = (seen[h], m, h)
        break
    seen[h] = m

if found:
    print("message A:", found[0].decode())
    print("message B:", found[1].decode())
    print("shared hash:", found[2])
```

`weak_hash` truncates SHA-256 to 16 bits, making collisions easy to find locally, and the loop stops when two distinct messages share a hash. Expected output: two different message strings and a shared 4-hex-digit hash. This is illustrative and not recorded from a verified run.

Common errors include thinking a truncated toy hash reflects real MD5 or SHA-1 security and confusing a collision with a preimage. Production limits: never use truncated or broken hashes for integrity. A safe environment is an offline venv with invented messages.

---

## Security Impact

A practical collision attack can forge digital signatures, create malicious certificates, and replace files or messages while preserving their hash. The MD5 certificate forgery and the SHAttered SHA-1 collision showed that theoretical breaks become real attacks. The impact is loss of authenticity and integrity wherever a hash is used as a unique identifier or is signed directly.

---

## Detection

Collision attacks against a broken hash are not detectable at runtime; the fix is to stop using the hash. Protocol-level mitigations include refusing MD5- and SHA-1-signed certificates, monitoring for weak hash usage in signatures and file checksums, and using transparency logs to detect certificate misissuance. In a lab, testing whether a system accepts MD5 or SHA-1 signatures is a concrete check.

---

## Prevention and Mitigation

- Use collision-resistant hashes: SHA-256, SHA-384, SHA-512, or SHA-3. See [[SHA-2]] and [[SHA-3]].
- Deprecate MD5 and SHA-1 for all collision-sensitive uses, especially signatures and certificates. See [[MD5]] and [[SHA-1]].
- Use randomized hashing and domain separation where appropriate, and include context in what is signed.
- Use HMAC rather than a bare hash for authentication, since HMAC's security does not rely solely on collision resistance. See [[HMAC]].
- In PKI, reject weak signature algorithms and follow current CA/Browser Forum and NIST guidance. See `12-Security-Standards-and-Frameworks/`.

---

## Current Relevance

Collision attacks are practical against MD5 and SHA-1, and not practical against SHA-2 or SHA-3 at full strength. Because of these attacks MD5 and SHA-1 have been removed from most security-critical uses, though legacy systems may still accept them. The attack family remains relevant to deprecated-algorithm audits, to CTF and research, and as a caution that output length alone does not guarantee security if the construction is flawed.

> [!important]+ Practicality statement
>
> Practical against MD5 and SHA-1, including chosen-prefix collisions used to forge certificates. Not practical against SHA-256, SHA-512, or SHA-3. The main defence is migrating legacy systems off broken hashes.

---

## Related Concepts

Built on the birthday bound in [[Birthday-Attacks-Crypto]]. Uses differential techniques from [[Differential-Cryptanalysis]]. Extended by [[Chosen-Prefix-Collision-Attacks]]. Contrasts with [[Preimage-Attacks]]. Applies to [[MD5]], [[SHA-1]], and digital signatures in [[Digital-Signature-Fundamentals]].

---

## References

- Wang, X., Feng, D., Lai, X., and Yu, H. "Collisions for Hash Functions MD4, MD5, HAVAL-128 and RIPEMD." Cryptology ePrint Archive, Report 2004/199, 2004. https://eprint.iacr.org/2004/199 — Accessed 2026-11-24.
- Stevens, M., Bursztein, E., Karpman, P., Albertini, A., and Markov, Y. "The first collision for full SHA-1." *CRYPTO 2017*, LNCS 10401, Springer, 2017. Accessed 2026-11-24.
- Stevens, M., Karpman, P., and Peyrin, T. "Freestart Collision for Full SHA-1." *EUROCRYPT 2016*, LNCS 9665, Springer, 2016. Accessed 2026-11-24.
- Bellovin, S. M. et al. "Security Requirements for Cryptographic Hash Functions", RFC 4270. IETF, 2005. https://www.rfc-editor.org/rfc/rfc4270 — Accessed 2026-11-24.
- National Institute of Standards and Technology. *FIPS 180-4: Secure Hash Standard*. 2015. https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.180-4.pdf — Accessed 2026-11-24.
- Menezes, A. J., Oorschot, P. C. van, and Vanstone, S. A. *Handbook of Applied Cryptography*, Chapter 9. CRC Press, 1996. http://cacr.uwaterloo.ca/hac/ — Accessed 2026-11-24.
