---
title: Passive DNS
aliases:
  - DNS History
  - Historical DNS Data
tags:
  - osint
  - dns
  - historical
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Passive DNS

> [!info]+ Key idea
>
> Passive DNS is a historical record of DNS answers collected from sensors. It lets an analyst see which names and addresses were associated in the past without querying the target. A historical association is evidence of an observation, not proof of current ownership or activity.

Normal DNS answers show the current state of a zone. They do not show what the zone said last year. Passive DNS services fill that gap. They operate sensors that observe DNS traffic and record question-and-answer pairs with timestamps. Analysts query those databases to find old addresses, former subdomains and infrastructure changes. This note explains how the data is collected and how to use it responsibly. It connects to [[Historical-DNS]], [[Reverse-DNS-OSINT]], [[Subdomain-Discovery]] and [[Certificate-Transparency]].

## Fundamentals

A passive DNS sensor observes DNS messages at a point in the network, such as a recursive resolver or a network tap. When it sees a response, it records the queried name, the record type, the answer value and the time. It does not send its own queries to authoritative servers. Over time, the collection becomes a historical database.

The term is often confused with passive collection in general. Here it has a specific meaning: DNS data collected by observation rather than by direct query. The distinction matters for OPSEC. Querying a passive DNS database does not contact the target's name servers.

Why does this matter in OSINT? Historical DNS answers reveal change. A domain that pointed to one provider in 2023 and another in 2026 shows a migration. A subdomain that existed for a week may indicate a short-lived campaign or a test system. A hostname that once resolved to an address now associated with a different brand suggests a transfer. These are leads to corroborate.

Terminology. A passive DNS sensor is a collection point. A database record usually contains the domain, the record type, the answer, a first-seen time and a last-seen time. A unique record is a distinct combination of those fields. A RRset is the set of records with the same name, type and class. A first-seen value is the earliest time the sensor observed the record.

A simple example. A passive DNS record shows that `old.example.test` had an A record pointing to a specific address between March and June 2024. The analyst records that observation. The analyst does not claim the hostname is currently active.

## Technical Internals

Sensors are usually placed at recursive resolvers or at large network boundaries. They see the answers returned to many users. A single answer observed once is weak evidence. Repeated observations over time increase confidence that the answer was real.

The data model is simple but the details vary. Most services store the queried name, the record type, the answer value, the first-seen timestamp and the last-seen timestamp. Some store the TTL and the resolver location. A record may persist in the database long after it was removed from the zone. That is the point of the service.

Access models differ. Some services are community tools with rate limits. Others require an account or a paid subscription. Some require a justification because the data can expose infrastructure details. An analyst must respect access rules and terms.

Passive DNS complements but does not replace other sources. Certificate Transparency logs show names for which certificates were issued; see [[Certificate-Transparency]]. Archived pages show names that served content; see [[Public-Web-Archives]]. A name in all three sources is well supported. A name in only one source needs caution.

The following flowchart shows how a passive DNS observation becomes historical evidence.

```mermaid
flowchart TD
  A["Resolver answers a query"] --> B["Sensor observes response"]
  B --> C["Store name, type, answer, time"]
  C --> D["Repeat observations over time"]
  D --> E["First seen and last seen values"]
  E --> F["Analyst queries database"]
  F --> G["Historical record with limits"]
```

The diagram shows that a record depends on someone else's query. If nobody queried a name, the sensor saw nothing. This is a major source of gaps.

A query always uses the exact endpoint published by the service. Read the provider's documentation before writing a command; never guess an API path. A generic `curl` pattern looks like this, where the URL is supplied by the reader from official documentation:

```bash
curl -sS 'DOCUMENTED_ENDPOINT_FROM_PROVIDER' -H 'Authorization: TOKEN_FROM_YOUR_ACCOUNT'
```

The placeholder above is not a real address. It shows only the structure: a documented URL and a token from an authorized account. Expected output is JSON or a text block. Common errors include an authentication failure and a rate limit.

## Verification and Analysis

Evidence categories. Observed fact: a provider returned a passive DNS record with specific first-seen and last-seen dates. Source claim: the provider asserts the record was observed. Corroborated finding: a certificate or archived page supports the same association. Analytical assessment: the hostname probably belonged to that infrastructure in that period. Unverified assumption: the hostname still belongs to the same operator. Avoid the last one.

Common false positives include treating a last-seen date as a deletion date, assuming that a first-seen date is the creation date of a hostname, and reading an answer as proof of service ownership. Sensors have blind spots. A private or low-traffic name may never be observed.

Corroboration uses [[Certificate-Transparency]] for issuance dates, [[Public-Web-Archives]] for content, [[Historical-DNS]] for other history sources and [[IP-Ownership]] for the address block. Agreement raises confidence. Disagreement is recorded.

Ethical boundaries. Passive DNS data can expose internal-looking hostnames. Do not use it to probe hidden services or to collect private information. Do not try to identify people from historical records. Respect access controls and rate limits. Use owned or authorized domains for practice.

A reputation flag is still an indicator. A historical association with an address that later appeared in a threat feed does not prove that the domain was malicious. Keep the reasoning from [[Reputation-vs-Proof]].

## Practical Implementation

Check whether a domain has public passive DNS data through a service you can access. Use the official documentation for the exact endpoint. For a local, fully controlled exercise, a small database can be queried with Python:

```python
import json
from pathlib import Path

records = json.loads(Path("passive-dns.json").read_text(encoding="utf-8"))
for item in records:
    print(
        item.get("name"),
        item.get("type"),
        item.get("answer"),
        item.get("first_seen"),
        item.get("last_seen"),
    )
```

The objective is to read a saved export without network access. `get` tolerates missing fields. Expected output is one line per record. Common errors include a different field naming scheme. The limit is that a local export is only as complete as its collector.

A second script groups records by answer value:

```python
import json
from collections import defaultdict
from pathlib import Path

records = json.loads(Path("passive-dns.json").read_text(encoding="utf-8"))
grouped = defaultdict(list)
for item in records:
    grouped[item.get("answer")].append(item.get("name"))

for answer, names in sorted(grouped.items()):
    print(answer, "->", ", ".join(sorted(set(names))))
```

`defaultdict` groups names by address. Expected output is one line per answer. Common errors include null answer fields. This is useful for finding shared infrastructure.

## Advanced Topics

Automation should store the provider, query, raw response and retrieval time. Normalize timestamps to Coordinated Universal Time. Keep raw data so a later analyst can re-interpret it.

Multi-source workflows combine passive DNS with certificates, archives and routing history. A hostname that appears in certificates and passive DNS but not in the current zone was probably retired. A hostname that appears only in passive DNS may have been low traffic or internal.

Operational security is strong for passive DNS because the query goes to the provider. Use a research account with no personal details. Do not use credentials from other services.

Enterprise self-audit uses passive DNS to find forgotten public hostnames. An organization can request corrections where records are wrong. A common surprise is a legacy hostname that still appears in historical data and resolves to a retired address.

## Limitations and Common Mistakes

Sensors see only traffic that passes them. Absence from passive DNS proves nothing. First-seen and last-seen are observation bounds, not lifecycle dates. Access rules vary. Historical data may be outdated. These limits must accompany any finding.

## Related Notes

- [[Historical-DNS]] covers other historical sources.
- [[Subdomain-Discovery]] uses passive data for name discovery.
- [[Reverse-DNS-OSINT]] covers PTR records.
- [[Certificate-Transparency]] provides independent hostname evidence.
- Related vault path: `01-Networking-Fundamentals/Network-Services/`.

## Supplementary discussion

### Collection bias

A passive DNS sensor records answers to queries that pass its vantage point. A name that nobody queries will not appear. Names popular in one region may be absent from a sensor elsewhere. This creates a systematic bias toward public, frequently queried names.

The bias matters when interpreting absence. An empty result means the sensor did not observe the record. It does not mean the record never existed. An analyst should state the provider name when reporting absence so a reader understands the limits of the observation.

### Data fields and their meaning

| Field | Meaning | Caution |
|---|---|---|
| Name | Queried domain | May be a wildcard result |
| Type | Record type | Determines interpretation |
| Answer | Returned value | Historical, not current |
| First seen | Earliest observation | Not creation date |
| Last seen | Latest observation | Not deletion date |

### Worked case

An analyst studies an owned domain that changed hosting provider. Passive DNS shows an old address with first and last seen dates from a previous year and a newer address that began recently. The analyst saves both records.

A certificate log shows a certificate issued for the same hostname in the same month as the new address. An archive capture from the old period shows content served from the domain. The analyst writes an assessment that the hosting changed in that period. The exact cutover date is recorded as unknown because the observation windows overlap.

The analyst notes that passive DNS coverage may be incomplete. The absence of older records for a staging hostname is not treated as evidence that the hostname did not exist.

### Defensive perspective

Organizations can use passive DNS to find public hostnames that were forgotten. A legacy name that still resolves to a retired address may be a maintenance issue. A name associated with an old provider may indicate a missed DNS update.

Privacy rules limit what may be done with historical records. Use the data to understand infrastructure, not to profile people. Respect provider access terms.

## Glossary
- Passive DNS: Historical DNS data collected by observation from sensors.
- Sensor: A collection point such as a recursive resolver.
- RRset: Records sharing the same name, type and class.
- First seen: The earliest time a record was observed.
- Last seen: The latest time a record was observed.
- Blind spot: A name that sensors never observed.
- Access model: The rules governing who may query a database.

## Review questions
1. What causes blind spots in passive DNS?

   Answer: Sensors only record names that someone queried through their vantage point.
2. Is first seen the creation date of a hostname?

   Answer: No. It is the earliest observation by that provider.
3. Why keep the raw response?

   Answer: It allows later reinterpretation and preserves source evidence.

## References

- [RFC 1035 — Domain names — implementation and specification](https://www.rfc-editor.org/rfc/rfc1035) — IETF. Accessed 2026-11-27.
- [Farsight Security — DNSDB documentation](https://docs.dnsdb.io/) — Farsight Security. Accessed 2026-11-27.
- [SecurityTrails — Passive DNS documentation](https://docs.securitytrails.com/) — SecurityTrails. Accessed 2026-11-27.
- [CIRCL — Passive DNS service](https://www.circl.lu/services/passive-dns/) — CIRCL. Accessed 2026-11-27.
- [Certificate Transparency](https://certificate.transparency.dev/) — CT project. Accessed 2026-11-27.
- [Internet Archive Wayback Machine](https://web.archive.org/) — Internet Archive. Accessed 2026-11-27.
