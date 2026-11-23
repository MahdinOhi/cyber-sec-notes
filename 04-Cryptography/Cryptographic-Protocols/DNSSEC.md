---
title: DNSSEC
aliases:
  - DNS Security Extensions
  - DNS Chain of Trust
tags:
  - cryptography
  - protocol
  - dns
  - signatures
type: protocol
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# DNSSEC

> [!info]+ Key idea
>
> DNSSEC signs DNS records so a resolver can prove that an answer came from the authoritative zone and was not modified. Trust flows from a root key through signed DS records in each parent zone, and signed NSEC or NSEC3 records prove that a name truly does not exist. DNSSEC provides authenticity and integrity, never confidentiality.

## Purpose and scope

The Domain Name System was designed without authentication. A resolver that receives a crafted reply can cache a false address, redirecting users to an attacker-controlled host. This is DNS cache poisoning, and it was the motivation for DNS Security Extensions. The core specifications are RFC 4033, RFC 4034, and RFC 4035, all published in 2005, with clarifications in RFC 6840 and later algorithm updates.

The DNS protocol itself, record types, and resolution process belong in `01-Networking-Fundamentals/Protocols/DNS.md`. Detection of DNS abuse belongs in `03-Network-Security/`. This note explains the cryptographic part: the record types, the chain of trust, signature validation, authenticated denial of existence, key rollover, and the failure modes that matter in practice.

## Architecture, participants, and the chain of trust

The participants are the root zone, authoritative name servers for each zone, recursive resolvers, and stub clients. A zone owner generates a Key Signing Key and one or more Zone Signing Keys. The ZSK signs the DNS records in the zone. The KSK signs the DNSKEY record set that contains the ZSK. The hash of the KSK is placed in a Delegation Signer record in the parent zone, and the parent signs that DS record with its own ZSK.

Validation begins with a configured trust anchor, normally the root KSK. The resolver obtains the root DNSKEY set and verifies it against the trust anchor. It then follows a delegation: the parent's signed DS record identifies the child's KSK, the resolver fetches the child's DNSKEY set, hashes it, and compares the result with the DS. Once the child KSK is trusted, its signature on the child ZSK is verified, and the ZSK can validate the zone's other records.

```mermaid
flowchart TD
    A["Configured root trust anchor"] --> B["Root DNSKEY signed by root KSK"]
    B --> C["Root signs DS record for example zone"]
    C --> D["Child DNSKEY set hashes to the DS value"]
    D --> E["Child KSK signs child ZSK"]
    E --> F["Child ZSK signs A, AAAA, MX and other RRsets"]
    F --> G["Resolver accepts authenticated answer"]
```

The diagram shows that trust is hierarchical and anchored at one key. If a resolver has no trust anchor, it cannot validate anything. If a link in the chain is missing, the delegation is called insecure, not bogus. An insecure delegation is a gap where an attacker can still spoof answers.

## Resource records and cryptographic structure

DNSSEC adds several record types. DNSKEY holds a public key with flags that indicate whether it is a KSK or ZSK. RRSIG holds a signature over a resource record set, or RRset. DS holds a hash of a child's DNSKEY. NSEC and NSEC3 provide authenticated denial of existence. NSEC3PARAM carries parameters for NSEC3 hashing.

An RRSIG record contains the type covered, the algorithm number, the number of labels in the original owner name, the original TTL, a signature expiration time, a signature inception time, the key tag, the signer name, and the signature bytes. It is important that the signature covers the owner name, class, type, TTL, and all records in the RRset. Signing the RRset as a unit prevents an attacker from mixing records from different answers.

The expiration and inception times bound the validity of a signature. A signature that has expired makes the data bogus, which is why DNSSEC zones need regular re-signing. TTLs in DNSSEC responses must not exceed the remaining signature lifetime, or a cached answer could outlive its signature.

The DS hash is computed over the child's DNSKEY owner name, class, type, and key material. Common digest algorithms are SHA-256 and SHA-384. Older SHA-1 DS records are deprecated because of collision concerns.

## Cryptographic primitives and algorithm numbers

DNSSEC supports several algorithm identifiers. RSA with SHA-256 is algorithm 8; RSA with SHA-512 is 10. ECDSA with the P-256 curve and SHA-256 is algorithm 13, and Ed25519 is algorithm 15, defined in RFC 8080. RFC 8624 provides current implementation guidance and recommends ECDSA P-256 and Ed25519 for new deployments because of their small signatures and strong security margins.

The signature equations are the standard ones for each scheme. For RSA, the signer computes $s = m^d \bmod n$ over a padded digest and the verifier checks $s^e \bmod n$ against the encoded digest. For ECDSA, the signer derives $r$ and $s$ from a nonce and the private scalar, and the verifier checks the point equation involving $u_1$ and $u_2$. These schemes are covered in [[RSA-Digital-Signatures]] and [[ECDSA]]. The domain parameters for Ed25519 are in [[Ed25519]].

Zone signing keys are typically rolled more often than key signing keys. Because the ZSK appears directly in DNSKEY and its signature is verified locally within the zone, replacing it only requires re-signing the zone. Replacing a KSK requires updating the DS record in the parent and waiting for caches to converge, which is much slower.

## Message sequence and validation

A validating resolver follows a specific sequence when it receives a query. It first checks whether the answer is covered by an RRSIG whose signer name matches a trusted key. If the answer comes from a child zone, it walks down the chain from the trust anchor, validating DS and DNSKEY records at each level. It verifies the signature expiration, the key tag, and the algorithm against its local policy. If every step succeeds, the answer is authenticated.

If the queried name does not exist, the authoritative server returns a denial-of-existence record. The resolver must verify that the NSEC or NSEC3 record is signed by the zone's ZSK and that it proves the name is truly absent. Without this step, an attacker could answer a nonexistent name with a forged NXDOMAIN and cause a denial of service.

```mermaid
flowchart TD
    A["Resolver sends query with DO bit set"] --> B["Authoritative server returns answer plus RRSIG"]
    B --> C{"DNSKEY and DS chain validates?"}
    C -->|No| D["Answer is bogus, return SERVFAIL"]
    C -->|Yes| E{"NXDOMAIN?"}
    E -->|Yes| F["Verify signed NSEC or NSEC3 proof"]
    E -->|No| G["Return authenticated answer with AD flag"]
    F --> H["Authenticated denial of existence"]
```

The AD flag in a DNS response tells a stub client that the recursive resolver performed validation. The CD flag from a client tells the resolver to disable validation, which is useful for debugging but dangerous in production.

## Authenticated denial of existence

NSEC records list the next existing name in canonical order, proving that no name exists between two records. The side effect is zone walking: an attacker can enumerate all names in a signed zone by following the chain. NSEC3, defined in RFC 5155, hashes owner names with a salt and an iteration count before ordering them, which makes enumeration harder.

NSEC3 is not a confidentiality mechanism. An attacker who guesses a name can compute its hash and check against the published NSEC3 records, so offline dictionary attacks remain possible. The iteration count raises the cost of guessing but also raises the cost of validation, so it must be kept moderate. A salt that is rotated with each re-signing limits precomputation.

The choice between NSEC and NSEC3 is a trade-off between transparency and enumeration resistance. Many zones now use NSEC3 with a low iteration count, consistent with current operational guidance.

## Replay protection and freshness

DNSSEC does not use sequence numbers or nonces. Freshness comes from the signature inception and expiration times and from DNS TTLs. A recorded signed answer can be replayed until its signature expires, but not after. This is sufficient because DNS data changes relatively slowly and resolvers refresh records.

Key rollover adds another freshness dimension. RFC 5011 describes automated trust anchor rollover for the root: a new key is first published with a special revocation and hold-down process, and resolvers add it to their set of trust anchors only after observing it repeatedly over time. This prevents a single forged response from replacing the root key.

## Security assumptions and trust model

DNSSEC assumes the root trust anchor delivered with the resolver software is authentic, that zone operators protect their private signing keys, that parent zones correctly publish DS records, and that validators implement all checks including denial of existence. It assumes the network is hostile but the cryptographic primitives are sound.

It does not protect the last mile between resolver and application unless that path is separately secured, and it does not encrypt DNS queries. Protocols such as DNS over TLS and DNS over HTTPS address confidentiality, but they are distinct from DNSSEC. It also does not validate the identity of the web server whose address it returns; that is the job of TLS certificates.

## Common attacks and failure modes

Zone walking through NSEC is a privacy issue rather than an integrity failure. Key compromise is much more serious: an attacker with a ZSK can forge records for that zone until the key is revoked and replaced. Compromise of a KSK is worse because it allows forging DNSKEY sets.

Validation failures usually come from operational mistakes. An expired signature, a DS record that does not match the child DNSKEY, an algorithm the validator does not support, or a clock error on the authoritative server can all make a zone bogus and cause widespread SERVFAIL responses. Because a bogus answer is treated as an attack, the practical effect is a self-inflicted outage.

Downgrade is possible where an attacker can strip DNSSEC records from a response on a path where the resolver is not validating. A stub that blindly trusts an upstream resolver has no protection. Insecure delegations are gaps by design: if a parent zone is signed but a child is not, an attacker can spoof the child's records.

## Defensive configuration and practical implementation

A validating resolver enables DNSSEC validation and trusts the standard root anchor. On BIND, the relevant options are short:

```text
options {
    dnssec-validation auto;
    dnssec-lookaside auto;
};
```

The `auto` form uses the built-in root trust anchor and supports automated rollover. Operational practice also includes monitoring signature expiry, alerting on bogus zones, and rehearsing KSK rollover with the parent.

The following commands inspect signatures and the chain:

```bash
dig +dnssec example.com A
dig +dnssec DNSKEY example.com
dig +dnssec DS example.com
drill -S example.com A
```

The `+dnssec` flag requests DNSSEC records and sets the DO bit. In the answer, an RRSIG record accompanies each RRset, and the flags in the AD and CD header bits show the validation state. The `drill -S` command walks the whole chain from the root and is useful for teaching and for diagnosing a broken delegation.

## Key rollover and operational signing

A signed zone is not a one-time task. Signatures expire, keys age, and parent records must be updated in the correct order. Zones use a regular re-signing schedule, often daily, that refreshes RRSIG records before the old ones expire. Since a cached record must not outlive its signature, the zone TTL is normally chosen so that records expire from caches by the time their signatures do.

ZSK rollover is comparatively simple. The operator generates a new ZSK, adds it to the DNSKEY set, signs the zone with both the old and new ZSK during an overlap period, then removes the old key after the maximum TTL has elapsed. Resolvers that cached the old DNSKEY set can still validate signatures made with the old key. The overlap must be longer than the TTL of the DNSKEY record, or some resolvers will see signatures from a key they no longer trust.

KSK rollover is harder because the parent's DS record must change. The standard procedure has several stages. First the new KSK is added to the child DNSKEY set and signs the DNSKEY RRset alongside the old KSK. Then the parent publishes a DS record for the new KSK while retaining the old one. After the parent's DS TTL has elapsed, the old DS is removed. After the child DNSKEY TTL has elapsed, the old KSK is removed. Performing these steps out of order makes the zone bogus for resolvers that see an intermediate state.

RFC 5011 automates this for trust anchors rather than DS records. A resolver watches for a newly published key with a revocation flag and a hold-down timer, and only adds it after observing consistent announcements. An attacker who can inject a single forged DNSKEY response cannot immediately replace the trust anchor; they would need to sustain the forgery for the whole hold-down period.

Operators commonly keep KSK private material offline or in a hardware security module, while ZSKs are online so that signing can be automated. Splitting the roles limits the impact of a compromised signing host: an attacker who steals the online ZSK can forge records for a limited time, but cannot alter the DNSKEY set or publish a new KSK.

## Validation outcomes and deployment reality

A validator classifies every response as secure, insecure, or bogus. A secure answer has a complete chain to a trust anchor and valid signatures. An insecure answer comes from a delegation with no DS record, so no DNSSEC validation is expected. A bogus answer has a broken signature, an expired signature, an unsupported algorithm, or a missing denial-of-existence proof. Validators should return SERVFAIL for bogus data and must not fall back to accepting it.

This strict behaviour means a configuration error can look like an attack. An authoritative server with an expired signature causes resolvers worldwide to return SERVFAIL for that zone. Monitoring signature expiry and testing the chain with a tool such as `drill -S` before a rollover are standard operational controls.

Deployment is uneven. Many authoritative zones are signed, but many stub resolvers do not validate on their own; they rely on a recursive resolver to set the AD bit. Applications that need end-to-end DNS authenticity should perform validation themselves or use a validating resolver they control. DNSSEC also does not protect the connection from the stub to the resolver, which is why DNS over TLS and DNS over HTTPS are separate, complementary mechanisms.

## Relationship to the rest of the vault

DNS record structure and resolution belong in `01-Networking-Fundamentals/Protocols/DNS.md`. DNS abuse and monitoring belong in `03-Network-Security/`. The signature primitives are in [[RSA-Digital-Signatures]], [[ECDSA]], and [[Ed25519]], and the hash functions in [[SHA-2]]. Trust anchor management is related to [[Public-Key-Infrastructure]]. Transport protection for DNS is a separate topic from DNSSEC.

## References

- [RFC 4033: DNS Security Introduction and Requirements](https://www.rfc-editor.org/rfc/rfc4033) — IETF, 2005. Accessed 2026-11-24.
- [RFC 4034: Resource Records for the DNS Security Extensions](https://www.rfc-editor.org/rfc/rfc4034) — IETF, 2005. Accessed 2026-11-24.
- [RFC 4035: Protocol Modifications for the DNS Security Extensions](https://www.rfc-editor.org/rfc/rfc4035) — IETF, 2005. Accessed 2026-11-24.
- [RFC 5155: DNSSEC Hashed Authenticated Denial of Existence](https://www.rfc-editor.org/rfc/rfc5155) — IETF, 2008. Accessed 2026-11-24.
- [RFC 5011: Automated Updates of DNSSEC Trust Anchors](https://www.rfc-editor.org/rfc/rfc5011) — IETF, 2007. Accessed 2026-11-24.
- [RFC 6840: Clarifications and Implementation Notes for DNSSEC](https://www.rfc-editor.org/rfc/rfc6840) — IETF, 2013. Accessed 2026-11-24.
- [RFC 8080: Edwards-Curve Digital Security Algorithm (EdDSA) for DNSSEC](https://www.rfc-editor.org/rfc/rfc8080) — IETF, 2017. Accessed 2026-11-24.
- [RFC 8624: Algorithm Implementation Requirements and Usage Guidance for DNSSEC](https://www.rfc-editor.org/rfc/rfc8624) — IETF, 2019. Accessed 2026-11-24.
