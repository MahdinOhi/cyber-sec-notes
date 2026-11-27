---
title: DNSSEC OSINT
aliases:
  - DNSSEC
  - DNS Security Extensions
tags:
  - osint
  - dns
  - dnssec
  - cryptography
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# DNSSEC OSINT

> [!info]+ Key idea
>
> DNSSEC adds cryptographic signatures to DNS records. It proves that an answer came from the zone operator and was not changed in transit, but it provides no confidentiality and says nothing about whether the published data is wise.

This note explains the DNSSEC trust chain, its record types, and what an investigator can conclude from validation results. Examples use owned or reserved zones.

## Fundamentals

### The problem DNSSEC solves

DNS was designed without authentication. A resolver accepts an answer from the first server that replies. An attacker who can spoof a reply may redirect a user to another address. This is called DNS cache poisoning. DNS Security Extensions (DNSSEC) were designed to let a resolver verify the origin and integrity of a record.

Origin authentication means the resolver can confirm which zone published the data. Data integrity means the resolver can confirm the data was not modified after signing. DNSSEC does not encrypt DNS answers. Anyone can still read them. It does not hide queries. It does not prove that a web server is honest or that a service is reachable.

The core specifications are Request for Comments (RFC) 4033, 4034, and 4035, published in 2005. They define signing, record formats, and validation. Later documents update algorithms and operational practice.

### The trust chain

DNSSEC builds a chain from a trusted starting point, called a trust anchor, down to the zone being queried. The root zone is signed. Its keys are published and widely distributed. The root signs the delegation to each top-level domain. Each top-level domain signs the delegation to a child zone. The child signs its own records.

```mermaid
flowchart TD
  A["Trust anchor at root"] --> B["Root signs TLD delegation"]
  B --> C["TLD signs child DS record"]
  C --> D["Child publishes DNSKEY records"]
  D --> E["DNSKEY verifies RRSIG signatures"]
  E --> F["Signed record accepted as authentic"]
  F --> G["Resolver sets authenticated data flag"]
```

The diagram shows that each level vouches for the next. A broken link at any level prevents validation. An investigator can inspect each link to find where a chain fails.

### DNSSEC record types

- DNSKEY holds a public key. A zone usually has a key signing key (KSK) and a zone signing key (ZSK).
- DS holds a digest of a child key. It sits in the parent zone and links the child to the parent.
- RRSIG holds a digital signature over a set of records.
- NSEC and NSEC3 prove that a name or type does not exist. NSEC3 reduces the ability to enumerate a zone by walking negative answers.
- CDNSKEY and CDS support automated key rollover.

A digital signature is a value produced from data and a private key. Anyone with the matching public key can check it without learning the private key. A digest is a fixed-length value computed from data. It is used in the DS record to refer to a key without copying the whole key.

## Technical Internals

### Signing a zone

The operator signs each set of records with the zone signing key. The signature and its timing values are stored in RRSIG records. The key signing key signs the DNSKEY set. The operator computes a digest of the key signing key and sends it to the parent. The parent publishes that digest in a DS record. A validating resolver walks down this chain.

Signature validity has a start and an end time. A resolver that checks outside that window rejects the signature. This is why clock errors can cause validation failures. An expired signature usually means the operator forgot to re-sign the zone.

### Validation

A validating resolver sets a flag called authenticated data (AD) when it can prove an answer. The flag appears in the response header. It does not appear on individual records. A resolver that is not validating will not set the flag even for a correctly signed zone. An investigator must know whether the resolver validates before interpreting the result.

The `DO` bit in a query asks for DNSSEC records to be included. Without it, a resolver may return only the plain answer. The `AD` flag and the `DO` bit are different things. One reports validation. The other requests records.

### NSEC and NSEC3

When a name does not exist, DNS needs to prove that fact. NSEC records list the names before and after the missing name in canonical order. NSEC3 stores hashed names instead, which makes casual zone walking harder. A hash is a one-way computed value that cannot be reversed easily.

NSEC3 uses a salt and a number of iterations. Older guidance allowed high iteration counts. RFC 9276 recommends low values because high counts burden validators without adding useful security. An investigator who sees an unusual NSEC3 configuration can record it. Calling it an attack would need more evidence.

### Algorithm support

DNSSEC supports several signature algorithms. A resolver must support an algorithm to validate it. If a zone uses an algorithm that a resolver does not support, validation fails even though the zone is correctly signed. The root and most top-level domains use widely supported algorithms. A failure at a resolver may be a local capability issue rather than a zone problem.

## Verification and Analysis

### What to check

1. Does the zone publish DNSKEY records?
2. Does the parent publish a DS record for the zone?
3. Are RRSIG records present on the answers?
4. Does a validating resolver set the AD flag?
5. Are signature times current?
6. Do several validating resolvers agree?

A zone with DNSKEY but no DS from the parent is not chained to the root. It may be testing DNSSEC. A zone with DS but missing RRSIG has a signing problem. A zone with valid signatures but no AD flag at a particular resolver may be affected by that resolver's settings.

### Interpretation table

| Observation | Meaning | Confidence |
|---|---|---|
| DNSKEY and DS present, AD set | Chain validates at that resolver | High for validation. |
| DNSKEY present, DS absent | Zone signed but not linked to parent | High for the record pattern. |
| DS present, RRSIG absent | Signing problem or filter | Check authoritative data. |
| AD not set, DNSSEC records present | Resolver may not validate | Check resolver policy. |
| Signature expired | Zone not re-signed | High if times are current at the validator. |

### Common failure causes

Validation failures often come from operational mistakes. A parent may hold an old DS record after a key rollover. A zone may be signed with a key whose matching DS was removed. A signature may have expired. A clock may be wrong. A firewall may strip DNSSEC records from responses. Each cause has a different remediation. Do not report a single cause without inspecting the chain.

### What DNSSEC does not prove

A valid signature proves that the zone operator published a value. It does not prove that the value is correct. A zone can be correctly signed with a wrong address. It does not prove that the domain belongs to a particular person. It does not prove that a service is online. Those require other sources.

> [!warning]+ Boundary
>
> DNSSEC data is public. Use it to answer configuration questions. Do not use key material or zone enumeration to target systems. Keep all direct queries within owned or authorised zones.

## Practical Implementation

### Ask for DNSSEC records

```bash
dig +dnssec example.com A
```

The `+dnssec` flag sets the DO bit and requests signatures. Expected output includes the A answer, an RRSIG record, and a response header with flags. Look for `ad` in the flags line when using a validating resolver. No RRSIG means the zone is unsigned or the resolver stripped the records.

### Check the chain

```bash
dig +short DNSKEY example.com
dig +short DS example.com
```

The first command shows public keys in the child zone. The second shows the digest published by the parent. Expected output is long base64 strings and numeric fields. An empty DS result means the parent does not publish a delegation signer record. That is consistent with an unsigned zone.

### Use a validating resolver comparison

```bash
dig @resolver1 example.com A +dnssec
dig @resolver2 example.com A +dnssec
```

Replace the placeholders with resolver addresses you are allowed to query. Compare the `ad` flag in each response header. Agreement supports an assessment about the zone. A difference may reflect resolver configuration rather than zone state.

### Validate with delv

`delv` is a tool from the Internet Systems Consortium that performs DNSSEC validation and shows the result. It needs a trust anchor, which most installations provide.

```bash
delv example.com A
```

Expected output shows the validated answer and a line describing the validation result. A failure message names the point where validation stopped. Use it on owned or authorised domains. If `delv` is not installed, use `dig` with a validating resolver instead.

## Advanced Topics

### Key rollover

A key signing key may be replaced on a schedule. During rollover, the parent publishes DS records for both the old and new keys. After the change, the old record is removed. A moment when only one is present can cause validation failures for some resolvers. An investigator who sees two DS records can infer a rollover. That is an assessment, not proof.

RFC 5011 describes automated trust anchor updates. It applies mainly to large resolvers, not to ordinary domain investigation. The relevant point is that trust anchors change over time. An old validation result may not reflect a current chain.

### DANE and TLSA records

DNS-based Authentication of Named Entities (DANE) uses DNSSEC-protected TLSA records to bind a certificate or public key to a name. A validating client can use that binding during Transport Layer Security. TLSA records sit under names such as `_443._tcp.example.com`. This is a defensive use of DNSSEC. Module 4's TLS note explains certificate inspection. DANE is an advanced topic and is not needed for basic OSINT.

### Enterprise self-audit

An organisation can validate its own signed zones from several networks. Check that DS records match current keys, signatures are fresh, and validating resolvers set the AD flag. Monitor expiration dates. A lapsed signature can break validation for every user at once. Keep the audit internal.

### Investigator OPSEC

DNSSEC queries are still DNS queries. A resolver can log them. Use a dedicated research environment when the topic is sensitive. Do not use personal accounts on public DNS dashboards. More guidance is in `10-Reporting-and-Operational-Security/`.

## Record Fields in Detail

A DNSKEY record contains flags, a protocol value, an algorithm number, and the key data. The flags field says whether the key is a zone signing key or a key signing key. The protocol value is normally three. The algorithm number identifies the signature algorithm. The key data is encoded in base64. An investigator does not need to read the raw key to answer most questions. The presence, count, and flags are usually enough.

A DS record contains a key tag, an algorithm number, a digest type, and the digest. The key tag helps a resolver select the matching DNSKEY. The digest type identifies the hash function. The digest is a short value computed from the public key. A resolver compares the digest it computes with the one in the DS record. A match means the parent vouches for that key.

An RRSIG record contains the type covered, the algorithm, the number of labels, the original TTL, an expiration time, an inception time, a key tag, the signer name, and the signature. The key tag and signer name tell the resolver which key to use. The times define the validity window. The original TTL is the value from the unsigned record set. This detail matters because the signed answer may show a reduced TTL while the signature still refers to the original.

NSEC records list the next existing name in canonical order and the record types present at the current name. NSEC3 stores hashed names and a next hashed name. Both prove absence. NSEC can reveal the names in a zone by walking the chain of next names. NSEC3 makes that harder. This is why NSEC3 is common on larger zones.

## Reading Validation Results

A `dig` response header contains flags such as `qr`, `rd`, `ra`, and `ad`. `qr` means the message is a response. `rd` means recursion was desired. `ra` means recursion was available. `ad` means the data was authenticated. The presence of `ad` is the key result for DNSSEC. Its absence has several explanations. The resolver may not validate. The query may not have requested DNSSEC. The zone may be unsigned. The chain may be broken.

Separate these possibilities in analysis. First check whether the zone publishes DNSKEY and the parent publishes DS. Then check whether the resolver is known to validate. Then check times. Only after those steps should you consider a chain failure. A single `dig` output cannot distinguish all causes by itself.

`delv` performs validation locally and reports a trace. It is more informative than a flag. A successful result states that the answer is validated. A failure names the point where the chain broke. Use it for teaching and for owned zones. Keep the output as evidence with a timestamp.

## Additional Guidance for Reports

Describe DNSSEC findings in three parts. First, state what records were observed. Second, state whether validation succeeded at a named resolver. Third, state what the result does not prove. For example, a finding may say that the zone published DNSKEY and DS records and that a validating resolver set the AD flag at the stated time. The limitation says that record correctness and service availability were not assessed.

Avoid phrases that overstate the technology. DNSSEC does not make a site safe. It does not verify a web certificate by itself. It does not stop an attacker who controls the zone operator's account. It protects the path between an authoritative server and a validating resolver. That is a narrow and valuable guarantee.

## Historical Background and Detailed Chain Analysis

DNSSEC was standardised in 2005 after years of work on DNS weaknesses. Deployment was slow because signing and key management added complexity. The root zone was signed in 2010. Many top-level domains followed. Adoption among individual domains remains uneven. An unsigned domain is common and is not suspicious by itself.

The chain has four links in a typical query. First, a trust anchor holds a root key. Second, the root signs the top-level domain's key. Third, the top-level domain signs a DS digest for the child. Fourth, the child's DNSKEY verifies the RRSIG on the answer. If any link is broken, validation stops. A report should name the link that failed rather than saying only that DNSSEC is broken.

Key separation is a common design. The zone signing key signs ordinary records and can be rotated often. The key signing key signs the DNSKEY set and changes less often. Only the key signing key has a DS record in the parent. This limits the size of the parent's data. An investigator who sees two DNSKEY records with different flags is looking at this design.

Signature timing is another detail. Each RRSIG carries an inception time and an expiration time. A resolver rejects a signature outside that window. An operator must re-sign before expiration. A typical failure occurs when a zone is signed automatically but the signing job stops. The answer then remains available but no longer validates.

## Worked Scenario

### Question and scope

A student owns a signed zone. The question is whether a public validating resolver accepts it. The scope allows read-only DNS queries.

### Collection

The student queries the A record with `+dnssec` against a known validating resolver. The response header contains the AD flag. The answer includes an RRSIG record. The student also queries DNSKEY and DS records and records their values. A second non-validating resolver returns the same answer without the AD flag.

### Analysis

The student records that validation succeeded at the first resolver. The second resolver's lack of an AD flag is attributed to its configuration, not to the zone. The DS record matches a key in the DNSKEY set. Signature times are current. No conclusion is drawn about the web service.

### Reporting

The report lists the zone, the resolvers, the flags, and the time. It states that the zone validated at one resolver. Limitations note that private validators and local policies were not tested. The report does not claim that DNSSEC protects the site from all attacks.

## Limitations and Common Mistakes

- DNSSEC proves origin and integrity, not confidentiality.
- A valid signature does not make a record correct.
- An absent AD flag may reflect resolver settings.
- A missing DS means no chain to the root.
- Expired signatures break validation.
- Algorithm support differs between resolvers.
- An unsigned zone is common and not suspicious by itself.
- A DS record belongs to the parent zone, not the child.

## Related Notes

- [[DNS-Records-Overview]] places DNSSEC records in context.
- [[NS-Records]] explains delegation and DS placement.
- [[SOA-Records]] covers zone versioning.
- [[TLS-Certificate-Inspection]] covers related trust checks for certificates.
- [[DNS-Record-Analysis-Lab]] includes DNSSEC observations.

## References

- [RFC 4033 — DNSSEC introduction and requirements](https://www.rfc-editor.org/rfc/rfc4033) — IETF, 2005. Accessed 2026-11-27.
- [RFC 4034 — Resource records for DNSSEC](https://www.rfc-editor.org/rfc/rfc4034) — IETF, 2005. Accessed 2026-11-27.
- [RFC 4035 — Protocol modifications for DNSSEC](https://www.rfc-editor.org/rfc/rfc4035) — IETF, 2005. Accessed 2026-11-27.
- [RFC 5155 — DNSSEC hashed authenticated denial of existence](https://www.rfc-editor.org/rfc/rfc5155) — IETF, 2008. Accessed 2026-11-27.
- [RFC 5011 — Automated updates of DNSSEC trust anchors](https://www.rfc-editor.org/rfc/rfc5011) — IETF, 2007. Accessed 2026-11-27.
- [RFC 9276 — Guidance for NSEC3 parameter settings](https://www.rfc-editor.org/rfc/rfc9276) — IETF, 2022. Accessed 2026-11-27.
- [IANA DNSSEC information and root trust anchors](https://www.iana.org/dnssec/) — IANA. Accessed 2026-11-27.
