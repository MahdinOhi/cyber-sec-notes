---
title: Chosen-Prefix Collision Attacks
aliases:
  - Chosen-prefix collision
  - CPC attack
tags:
  - cryptography
  - attacks
  - hashing
  - collisions
type: attack-technique
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Chosen-Prefix Collision Attacks

> [!info]+ Key idea
>
> A chosen-prefix collision attack finds two different attacker-chosen prefixes and then computes two suffixes so that the full messages hash to the same value. Unlike a plain collision, where the attacker has little control over the beginning, a chosen-prefix collision lets the attacker decide what each message starts with. This makes it powerful for forging certificates and code signatures.

> [!note]+ Attack class
>
> This is a mathematical cryptanalytic attack on the collision resistance of a hash function, specifically MD5 and, more recently, SHA-1. It is not an implementation bug. Modern systems should use SHA-2 or SHA-3, which are not practically vulnerable to these attacks.

## Definition and overview

A cryptographic hash collision is a pair of different messages that produce the same hash. There are several attack models:

- In a plain collision attack, the attacker finds any two messages that collide, with little control over their content.
- In a chosen-prefix collision attack, the attacker first chooses two different prefixes, such as two different certificate identities, and then finds suffixes that make the two full messages collide.

The chosen-prefix model is much stronger and much more useful in practice. An attacker can choose one prefix to be a legitimate certificate request and another to be a malicious one, then compute colliding suffixes so that a single signature over the hash of the legitimate-looking document also validates the malicious one.

The attack was developed for MD5 over many years and culminated in practical demonstrations. For SHA-1, a plain collision was demonstrated in 2017 by the SHAttered team, and chosen-prefix collisions were demonstrated in 2020 by Leurent and Peyrin.

## History

MD5 collisions were known in theory in the 1990s and became practical in 2004, when Xiaoyun Wang and colleagues broke MD5 with efficient collision attacks. In 2008, a team led by Marc Stevens used MD5 collisions to create a rogue certificate authority certificate, demonstrating the real-world impact at the 25th Chaos Communication Congress.

Chosen-prefix collisions for MD5 were refined by Marc Stevens and colleagues, with a 2009 result and a much faster technique published in 2012 that could generate collisions in seconds to minutes. This made attacks against MD5-based signatures very practical.

For SHA-1, the SHAttered result in 2017 produced a plain collision using a large computation. In 2020, Gaëtan Leurent and Thomas Peyrin published "SHA-1 is a Shambles", demonstrating a chosen-prefix collision on SHA-1 and applying it to the PGP Web of Trust. These results confirmed that SHA-1 must not be used for collision-resistant applications.

## Target and affected systems

The target is any system that relies on a hash function's collision resistance, especially where an attacker can influence message prefixes:

- Digital certificates and certificate authorities that sign hashes of certificate data.
- Code-signing systems that sign a hash of a binary or manifest.
- Document signing and timestamping schemes.
- Git and other systems that use hashes for content addressing, where collision attacks can cause ambiguity.
- Any protocol that signs a hash rather than the full message using MD5 or SHA-1.

Systems using SHA-2 or SHA-3 with adequate output size are not practically affected by chosen-prefix collisions.

## Conditions required for the attack

A chosen-prefix collision needs:

- A hash function with a practical collision attack, such as MD5 or SHA-1.
- The ability to choose two different prefixes, typically the meaningful parts of two documents.
- The ability to append computed suffix blocks to each message, which must be accepted by the verifier.
- A signature scheme that signs the hash of the message rather than the message itself, so that colliding hashes imply a valid signature on both documents.
- Enough computational resources to run the collision search, which varies from seconds for MD5 to substantial for SHA-1.

If the verifier signs the full message or uses a collision-resistant hash, the attack fails.

## Attacker capabilities and prerequisites

The attacker needs the ability to compute collisions using specialized techniques and significant but accessible computation. For MD5, commodity hardware is enough. For SHA-1, the computation is much larger but still within reach of well-resourced attackers.

The attacker also needs a legitimate signature on one of the two colliding documents. In certificate attacks, this is obtained by submitting a carefully crafted certificate request to a certificate authority that still uses the weak hash. Once the authority signs the hash, the same signature validates the attacker's malicious document because it has the same hash.

## Technical and mathematical foundation

Hash functions based on the Merkle-Damgård construction process messages in blocks through a compression function. A collision attack uses differential cryptanalysis: the attacker specifies a difference pattern between two messages and searches for values that cause the differences to cancel out by the end, producing the same hash.

In a plain collision attack, the attacker chooses the initial values and finds a pair of messages that collide. In a chosen-prefix attack, the prefixes are fixed by the attacker, so the compression states entering the collision-producing part are already different. The attacker must first use a "birthday search" to find a pair of intermediate states that can be connected by a differential path, then apply the differential collision technique to make the final states equal.

The birthday bound, described in [[Birthday-Bound]], explains why collision resistance is roughly half the hash output length for an ideal hash. A 128-bit hash has about 64 bits of collision resistance, and a 160-bit hash about 80 bits, which is why MD5 and SHA-1 became vulnerable as attacks improved well below those bounds.

The reason a collision breaks signatures is that many signature schemes sign the hash of a document rather than the document itself. If two documents have the same hash, a signature on one is a valid signature on the other. Chosen prefixes make the two documents meaningfully different, so the attacker can substitute a malicious one.

SHA-2 and SHA-3 have larger outputs and no practical chosen-prefix collisions. The relevant properties are covered in [[Collision-Resistance]] and [[SHA-2]].

## Attack mechanism

The mechanism is connect two chosen prefixes with computed suffixes that collide.

```mermaid
flowchart TD
    A["Choose two different meaningful prefixes"] --> B["Birthday search for connectable intermediate states"]
    B --> C["Build differential collision blocks"]
    C --> D["Two full messages with identical hash"]
    D --> E["Obtain signature on benign message hash"]
    E --> F["Reuse signature on malicious message"]
```

The two stages, birthday search and differential collision construction, are what make chosen-prefix attacks harder than plain collisions but still feasible for weak hashes.

## Step-by-step conceptual demonstration

Conceptual steps for a certificate-style attack:

1. The attacker chooses prefix A as a certificate request for a benign domain and prefix B as a certificate request with different, malicious attributes.
2. The hash function processes each prefix into an internal state. Because the prefixes differ, the states differ.
3. The attacker searches for pairs of intermediate values that can be joined by a known differential path of the compression function.
4. The attacker computes suffix blocks for each message that drive the two different states to the same final state.
5. The two complete certificate requests now have identical hashes.
6. The attacker submits request A to a certificate authority that still uses the weak hash and obtains a signature over its hash.
7. The attacker attaches that signature to request B. Because B has the same hash, the signature verifies.
8. The attacker now has a valid-looking certificate with attributes the authority never approved.
9. With SHA-2 or SHA-3, no practical method exists to build the colliding suffixes, so the attack fails.

A local educational lab should not attempt a full MD5 or SHA-1 chosen-prefix collision. Instead, demonstrate the concept with a deliberately tiny toy hash where collisions are easy to find by brute force, showing that equal hashes imply signature reuse. Use locally generated toy data and clearly label it educational.

## Impact

- Forgery of digital certificates, enabling impersonation and man-in-the-middle attacks.
- Code-signing bypass, allowing malicious software to appear legitimately signed.
- Document and contract forgery where signatures are applied to hashes.
- Breakdown of non-repudiation and integrity guarantees that depend on collision resistance.
- Historical erosion of trust in MD5 and SHA-1, forcing migrations across the industry.

The impact is severe because it attacks the root of trust, not just one session.

## Detection

- Inventory all systems that still use MD5 or SHA-1 for signatures, certificates, or collision-sensitive purposes.
- Check certificate chains and signatures for weak hash algorithms; modern browsers reject SHA-1 certificates.
- Monitor certificate transparency logs for suspicious certificates with weak hashes or unusual structures.
- Review code signing and document signing systems for deprecated hash use.
- Use automated tools that flag weak hash usage in protocols and configurations.

## Prevention

- Use SHA-256 or SHA-512 from the SHA-2 family, or SHA-3, for all collision-sensitive applications.
- Do not use MD5 or SHA-1 for digital signatures, certificates, or any purpose requiring collision resistance.
- Where a signature scheme is designed, consider signing the full message or using a construction that is robust to collision attacks.
- Disable acceptance of weak hash algorithms in TLS and certificate validation, following RFC 9325.
- Migrate legacy data and signatures to stronger hashes where possible.
- Follow the hash deprecation guidance in [[MD5]] and [[SHA-1]].

## Mitigation and incident response

- Identify all certificates and signatures that rely on MD5 or SHA-1 and replace them with SHA-2 or SHA-3 equivalents.
- Revoke certificates that use weak hashes and reissue them with strong algorithms.
- Audit logs for suspicious certificates or signed artifacts that may have exploited collisions.
- Update validation systems to reject weak hash algorithms outright.
- Rotate keys if there is evidence that a collision attack was used to forge signatures.
- Review software update and code-signing pipelines for weak hash use.

## Current relevance and practicality

Chosen-prefix collisions are not practical against SHA-2 or SHA-3, which remain collision-resistant. They are practical against MD5, where they are fast, and feasible against SHA-1 with significant resources. Because MD5 and SHA-1 are deprecated and rejected by modern browsers and libraries, the attack mainly threatens legacy systems and protocols that still accept weak hashes.

The results on SHA-1 are a strong reminder that collision resistance degrades over time as cryptanalysis improves, which is why standards bodies deprecate hash functions well before practical attacks appear.

## Related attacks

- [[Hash-Length-Extension-Attacks]] exploits a different structural property of Merkle-Damgård hashes.
- [[Collision-Attacks]] and [[Birthday-Attacks-Hash]] cover the general collision model.
- [[MD5]] and [[SHA-1]] document the deprecation of weak hashes.
- [[Invalid-Signature-Verification]] covers verifiers that accept bad signatures.
- [[Certificate-Validation-Failures]] covers acceptance of weak or fraudulent certificates.

## References

- Stevens, M., Lenstra, A. K. and de Weger, B. "Chosen-prefix collisions for MD5 and applications." International Journal of Applied Cryptography, 2012. https://doi.org/10.1504/IJACT.2012.048084. Accessed 2026-11-24.
- Leurent, G. and Peyrin, T. "SHA-1 is a Shambles: First Chosen-Prefix Collision on SHA-1 and Application to the PGP Web of Trust." USENIX Security Symposium, 2020. https://www.usenix.org/conference/usenixsecurity20/presentation/leurent. Accessed 2026-11-24.
- Stevens, M. et al. "Short chosen-prefix collisions for MD5 and the creation of a rogue CA certificate." CRYPTO 2009, 2009. https://doi.org/10.1007/978-3-642-03356-8_5. Accessed 2026-11-24.
- Wang, X. et al. "Collisions for Hash Functions MD4, MD5, HAVAL-128 and RIPEMD." CRYPTO 2004 rump session, 2004. https://eprint.iacr.org/2004/199. Accessed 2026-11-24.
- NIST. "FIPS 180-4: Secure Hash Standard." 2015. https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.180-4.pdf. Accessed 2026-11-24.
