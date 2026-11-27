---
title: TXT Records
aliases:
  - TXT Record
  - DNS Text Record
tags:
  - osint
  - dns
  - email
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# TXT Records

> [!info]+ Key idea
>
> A TXT record carries text in DNS. It is used for email policy, service verification, and domain ownership checks, so it can reveal how a domain is managed and which providers it trusts.

This note explains text records, their structure, and the way investigators read them. It does not ask the reader to search for secrets or private data. Examples use owned or reserved domains.

## Fundamentals

### Definition

A TXT record is a resource record that stores text. The type was defined in RFC 1035 and general use was described in RFC 1464. Each record holds one or more character strings. A string can contain up to 255 characters. A longer value is split into several strings inside the same record. A name may have many TXT records at once.

Text records were originally meant for human notes. They now carry machine-readable policy. The most common uses are Sender Policy Framework (SPF), DomainKeys Identified Mail (DKIM), and Domain-based Message Authentication, Reporting and Conformance (DMARC). They also carry verification tokens for search consoles, cloud services, and certificate authorities.

### Common uses in public DNS

- SPF says which hosts may send email for a domain. It is published as a TXT record at the domain name.
- DKIM stores a public key at a selector name, such as `selector._domainkey.example.com`.
- DMARC publishes a policy at `_dmarc.example.com`.
- Site verification records prove control of a domain to a service provider.
- Automation records support certificate issuance and other checks.

A record name that begins with an underscore is a service label. The underscore does not change DNS rules. It simply separates operational records from ordinary host names.

### Why TXT records matter in OSINT

Text records reveal relationships. An SPF record may name a mail provider. A verification record may name a analytics or cloud service. A DMARC policy shows how strictly a domain handles unauthenticated mail. Those facts help build a picture of the tools and providers attached to a domain.

The records are public statements. They do not prove that a service is still used. A verification token may remain after an account is closed. An SPF record may list a provider that was replaced. Record the observation and avoid conclusions about current contracts.

> [!note]+ Terminology
>
> A selector is a label that identifies a DKIM key. A domain can have several selectors, one per mail system. The full lookup name combines the selector with `._domainkey` and the domain.

## Technical Internals

### Zone syntax and string limits

A TXT line in a zone file contains the owner name, TTL, class, type, and one or more quoted strings. For example, `example.com. 3600 IN TXT "v=spf1 -all"`. When a value is longer than 255 characters, it is split into several quoted strings separated by spaces. DNS tools join them when displaying the answer, but some tools insert quotes at the split. An investigator should be aware of this when copying a long value.

Multiple TXT records at the same name are normal. A domain may have one for SPF and several for verification. The order of records in an answer is not meaningful. Tools may rotate it. Sort or label records by content before comparing two answers.

### Policy records

SPF begins with the marker `v=spf1`. It contains mechanisms such as `include`, `ip4`, and `ip6`, and ends with a qualifier such as `-all`. The all mechanism defines what happens to hosts that do not match. A value of `-all` is a hard fail. A value of `~all` is a soft fail.

DKIM public keys begin with `v=DKIM1`. The key data is base64 encoded. Base64 is a way to represent binary data using text characters. DMARC records begin with `v=DMARC1` and include a policy such as `p=none`, `p=quarantine`, or `p=reject`. Module 7 explains these policies in full. This note treats them as examples of text record content.

### DNSSEC and TXT records

If the zone is signed, TXT answers can be validated with DNSSEC. Validation proves the record was published by the zone operator. It does not prove that the policy is sensible. A valid SPF record can still be wrong. Keep authenticity and correctness separate.

### Relationship with other record types

A name cannot have both a CNAME record and other records at the same name. This rule affects TXT records. If `www.example.com` is a CNAME, a TXT record cannot also sit on `www.example.com`. Verification records must be placed at a name that is not an alias. This is a frequent source of failed verification attempts.

## Verification and Analysis

### Confirm authority and exact text

Query a public resolver, then query an authoritative server directly. Compare the exact strings, including spaces and punctuation. A difference in one character can change the meaning of a policy. Store the raw answer rather than a retyped summary.

Check the record name. SPF sits at the domain name. DMARC sits at `_dmarc` plus the domain. DKIM sits under a selector. A record at an unexpected name may be a test or a leftover from a service. Report the name exactly.

### Interpret cautiously

- An SPF record proves a policy was published, not that it is enforced.
- A DKIM key proves a key was published, not that messages are signed.
- A verification token proves control at some time, not current account status.
- A DMARC policy of `none` is a monitoring setting, not a weakness by itself.
- Multiple SPF records at one name are a configuration error.

### Boundaries for TXT data

Text records can contain many kinds of values. An investigator must not use them to hunt for credentials, private documents, or secrets. If a value looks sensitive, do not copy it into a shared report. Do not test whether a token still works. Do not use verification records to access a service. Keep collection to policy strings that answer the research question.

> [!warning]+ Boundary
>
> Never create DNS queries whose purpose is to find exposed credentials, secrets, or private documents. Do not publish verification tokens. Reduce collected data to the fields needed for the question.

### False leads

A search engine may display a shortened or cached version of a text record. A provider may publish a generic verification string shared by many customers. A long record split across strings may be misread by a simple parser. Always check the authoritative answer before treating a value as evidence.

## Practical Implementation

### Query with dig

```bash
dig +short TXT example.com
```

Expected output is one or more quoted strings. A line beginning with `v=spf1` is an SPF policy. An empty result means no TXT answer was returned for that name.

```bash
dig +short TXT _dmarc.example.com
dig +short TXT selector._domainkey.example.com
```

These commands query policy names. The second command uses an illustrative selector. Expected output is a DMARC policy and a DKIM key record. A `NXDOMAIN` status means the name does not exist. That is a normal result when a domain publishes no DKIM key under that selector.

### Query the authoritative server

```bash
dig @ns1.example.com example.com TXT +norecurse
```

Use a server from the NS set. Expected output includes the TXT records and their TTL from the zone. Use this form only for owned or authorised domains when traffic volume matters.

### Python parse

Install `dnspython` in a virtual environment with `python -m pip install dnspython`. The script lists each TXT record as a single joined string.

```python
import dns.resolver

answer = dns.resolver.resolve("example.com", "TXT")
for record in answer:
    value = b"".join(record.strings).decode("utf-8", errors="replace")
    print(value)
```

The `strings` member holds the character chunks. Joining them rebuilds the full value. `decode` converts bytes to text. `errors="replace"` keeps unusual bytes from stopping the script. Expected output is one value per record. A `NoAnswer` exception means no TXT record exists. Code in this note is `NOT_TESTED`; treat the described output as illustrative.

## Advanced Topics

### SPF complexity

SPF has a limit on the number of DNS lookups a receiver may perform while evaluating it. Long policies use include mechanisms that point to other domains. Flattening replaces includes with addresses. This makes the record long and can split it into several strings. An investigator who sees a very long SPF record can infer a complex sending setup. The inference is an assessment, not proof of how many systems send mail.

### Verification records as ownership evidence

A verification record shows that someone could edit DNS at the time it was added. That is useful evidence of control. It does not identify the person. It does not prove control today. When citing such a record, cite the DNS query time and the provider named in the string.

### Enterprise self-audit

An organisation can inventory its text records and compare them with an approved list. Check for duplicate SPF records, stale verification tokens, and DKIM selectors that are no longer used. Remove values that are no longer needed to reduce noise and avoid leaking provider relationships. Keep the inventory private.

### Automation limits

Text records are small and stable. Scripts can query a set of owned domains with delays. Store the exact raw strings and the query time. Do not loop over large third-party lists. Do not attempt to discover hidden or private strings. Respect the same boundaries that apply to all passive collection.

### Investigator OPSEC

DNS queries reveal the researcher's address to the resolver. Use a dedicated research profile. Avoid third-party dashboards that store query history in a personal browser account. More guidance is in `10-Reporting-and-Operational-Security/`.

## Email Policy Records in Detail

SPF is evaluated by a receiving mail server. The server reads the envelope sender domain, finds the TXT record at that name, and checks whether the connecting address matches a mechanism. Mechanisms can name address ranges, other domains through include statements, or special values such as `a` and `mx`. The trailing all mechanism decides the result for everything that did not match. A hard fail asks the receiver to reject. A soft fail asks it to accept but mark. A neutral result is effectively no statement.

An investigator can read an SPF record as a list of declared sending sources. That list is a claim by the domain owner. It may be incomplete or outdated. A receiver may also apply its own rules regardless of the policy. Do not describe SPF as a security control that guarantees authenticity. Describe it as a published policy that a receiver may use.

DKIM works differently. The sending system signs selected parts of a message with a private key. The receiving system retrieves the public key from DNS using the selector in the message header. The signature covers the message body and selected header fields. Publication of a key does not mean every message is signed. It means a key exists that a receiver can use if a signature is present.

DMARC ties the two together. It asks receivers to check that the visible sender domain aligns with the domain authenticated by SPF or DKIM. It also tells them what to do when neither passes. A policy of `none` collects reports without changing delivery. A policy of `reject` asks receivers to refuse failures. Reading a DMARC record reveals the owner's chosen posture, not the actual rate of passing messages.

## Record Size, Chunking, and Parsing

DNS limits a single character string to 255 bytes. A longer logical value must be stored as several strings inside one TXT record. Some DNS tools display the chunks with separate quote marks. Others concatenate them without a visible separator. Both displays represent the same record. When writing evidence, note how the tool displayed the value so a reviewer can interpret it.

Multiple TXT records at one name are a set. There is no ordering rule for the set. A responder may change the order between queries. A script that reads only the first record will sometimes miss the policy it is looking for. Iterate over all records and select by content, not by position.

Long SPF policies can exceed the practical lookup limit. The specification limits the number of DNS lookups performed during evaluation. Flattening replaces include statements with direct address mechanisms. This avoids lookups but makes the record long and harder to maintain. An investigator who sees a flattened policy can say the record contains direct mechanisms. The reason for flattening is an assessment unless the operator states it.

## Additional Practical Commands

`host -t TXT example.com` prints text records in a compact form. `nslookup -type=TXT example.com` is the Windows equivalent. Both are useful for a quick check. Use `dig` for evidence because it shows TTL, status, and the server that answered.

Save raw answers to files during a lab. A file name can include the query name and the date. Keep the command that produced it in the same log. When a later question arises, the raw file settles what was returned. A summary written from memory cannot.

```bash
dig +short TXT _dmarc.example.com > dmarc-observation.txt
```

This command stores a single answer in a file. Expected result is no terminal output because the answer is redirected. The file contains the quoted policy string. Check the file with a text editor before using it. A redirection can hide an error message, so run the query once without redirection first.

## More Verification Analysis

Treat each text record as one source claim. A single policy in DNS does not show that the policy is followed. Corroborate with a second source when the question matters. For mail policy, the message headers of an authorised test message can show whether DKIM signatures are present. That test is outside passive collection and must be authorised. For a verification token, a public provider page may describe the service without exposing the token itself.

Confidence scales with source independence. A DMARC record from the authoritative server and the same record from a public resolver agree, but they are copies of the same data. That is corroboration of the observation, not of the policy's effect. A different kind of source is needed for the effect. State this difference in reports.

## Historical Background and Detailed Examples

TXT records were part of the first DNS specification. Their original purpose was to hold notes that did not fit other record types. The format stayed almost unchanged while the uses multiplied. Email authentication grew in the 2000s and made TXT records central to mail security. Service verification followed as cloud providers needed a simple way to confirm domain control. The history explains why the record type is both simple and crowded.

One detailed example is a domain that publishes SPF at its apex, DMARC under `_dmarc`, and a DKIM key under a selector. Three queries return three different policies. Together they describe the domain's email posture. A report should list them as three observations with three names. Combining them into a single claim about email security would overstate the evidence.

A second example is a verification token that names a website analytics provider. The token shows a relationship at some point. It does not prove that the provider is active today. The report should say the record was present at the query time. If the question is about current usage, a second source is needed.

A third example involves a split string. A long record returns two quoted chunks. A simple script that reads only the first chunk will show a truncated policy. That is a parsing error, not a DNS problem. Joining chunks before analysis avoids it.

## Evidence Table Example

| Query name | Record type | Observed value type | Source | Time |
|---|---|---|---|---|
| The domain name | TXT | SPF policy | Authoritative server | Recorded |
| `_dmarc` plus domain | TXT | DMARC policy | Public resolver | Recorded |
| Selector plus domain | TXT | DKIM key | Public resolver | Recorded |

Fill this table with exact values during a lab. Use one row per name. Do not guess a selector. If a query returns no answer, write that instead of leaving a blank. A blank cell can be confused with missing data.

## Limitations and Common Mistakes

- A text record is a published statement, not proof of enforcement.
- Long values are split into chunks that must be joined.
- A CNAME at the same name prevents a TXT record.
- Verification tokens can outlive the relationship they describe.
- A record at an unexpected name may be a leftover test.
- Do not publish tokens or other sensitive strings.
- Multiple SPF records are an error, not a policy choice.

Text records are dense with meaning because several standards share one record type. Read the exact name, the exact string, and the exact time. Then state what the record proves and what it does not. That habit keeps a useful source from becoming a source of overconfident claims. A policy that is published is not automatically a policy that is followed by receivers. Check the effect with a different source before claiming enforcement.

## Related Notes

- [[DNS-Records-Overview]] places TXT among the other core types.
- [[MX-Records]] covers the mail routing records used with policy text.
- [[CNAME-Records]] explains why aliases block other records at the same name.
- [[Historical-DNS]] can show when a policy record appeared.
- [[DNS-Record-Analysis-Lab]] queries text records in practice.

## References

- [RFC 1035 — Domain names: implementation and specification](https://www.rfc-editor.org/rfc/rfc1035) — IETF, 1987. Accessed 2026-11-27.
- [RFC 1464 — Using DNS to store arbitrary string attributes](https://www.rfc-editor.org/rfc/rfc1464) — IETF, 1993. Accessed 2026-11-27.
- [RFC 7208 — Sender Policy Framework](https://www.rfc-editor.org/rfc/rfc7208) — IETF, 2014. Accessed 2026-11-27.
- [RFC 6376 — DomainKeys Identified Mail signatures](https://www.rfc-editor.org/rfc/rfc6376) — IETF, 2011. Accessed 2026-11-27.
- [RFC 7489 — Domain-based Message Authentication, Reporting and Conformance](https://www.rfc-editor.org/rfc/rfc7489) — IETF, 2015. Accessed 2026-11-27.
- [IANA DNS parameters](https://www.iana.org/assignments/dns-parameters/dns-parameters.xhtml) — IANA. Accessed 2026-11-27.
