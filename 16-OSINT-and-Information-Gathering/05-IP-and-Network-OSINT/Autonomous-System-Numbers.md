---
title: Autonomous System Numbers
aliases:
  - ASN
  - AS Number
tags:
  - osint
  - routing
  - bgp
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Autonomous System Numbers

> [!info]+ Key idea
>
> An autonomous system number identifies a network that makes its own routing decisions. An analyst uses the ASN to connect an address to an organization and to understand how traffic is routed. An ASN describes a network, not a person or a website.

The Internet is a network of networks. Each large network is an autonomous system, or AS. Examples include internet service providers, cloud companies, universities and large enterprises. Every autonomous system has a number, called an autonomous system number or ASN. Border Gateway Protocol, or BGP, uses these numbers to describe paths between networks. This note explains ASNs, their ranges and their OSINT value. It connects to [[BGP-Fundamentals]], [[ASN-Lookup]] and [[IP-Ownership]].

## Fundamentals

An autonomous system is a set of IP prefixes under a common routing policy. A routing policy is a rule set that decides which paths are preferred and which routes are advertised to neighbours. An internet service provider is a typical AS. A large company with multiple connections may also run one.

ASNs are assigned by regional Internet registries from a pool managed by IANA. The original format used 16 bits, giving numbers from 0 to 65535. Four-byte ASNs were introduced to avoid exhaustion and are written as numbers above 65535. RFC 6793 describes the four-byte format. Both forms appear in routing data.

Private ASNs exist for internal use. The ranges 64512 through 65534 and 4200000000 through 4294967294 are reserved. A private ASN is not visible on the public Internet. Seeing one in public routing data usually indicates a configuration mistake or a lab.

Why does this matter in OSINT? An ASN provides a stable label for a network. An address may change, but the ASN of a provider often stays the same for years. An analyst can use it to group addresses, identify hosting providers and find relationships between domains. A domain whose address records point into the same ASN as another domain may share infrastructure. That is an assessment to verify.

Terminology. A prefix is a block of addresses written with a length such as `/24`. An origin AS is the network that announces a prefix in BGP. An upstream provider is a network that carries traffic for a smaller network. A peer is a network that exchanges routes directly. A route server is a service that lets many networks exchange routes at an exchange point.

A simple example. An analyst sees that two different websites resolve to addresses announced by the same ASN. The analyst records that both use infrastructure associated with that ASN. The analyst does not claim that the same company owns both websites.

## Technical Internals

BGP routers exchange network reachability information. Each announcement includes a prefix and an AS path. The AS path is a list of the autonomous systems a route has passed through. The last number in the path is the origin AS. An analyst reading a BGP looking glass result can therefore see which AS announced a prefix and which providers carry it.

Four-byte ASNs appear in two notations. The plain decimal form is common in modern tools. The asdot notation writes a number such as 65546 as `1.10`. Older tools may use either form. An analyst should record which notation was used to avoid confusion.

AS objects in RIR databases contain descriptive fields. Common fields include `as-name`, `org`, `descr`, `country`, `admin-c`, `tech-c`, `mnt-by` and `source`. The `descr` field often contains the company name. The `org` field links to an organisation object. These fields are source claims; a company may rename itself without updating the record.

Route origin authorization, or ROA, is part of Resource Public Key Infrastructure, or RPKI. An ROA states which AS is authorized to announce a prefix. RFC 6811 describes origin validation. An analyst can check ROA status in a RIPEstat or similar tool. A prefix with no ROA is not necessarily malicious; many operators have not deployed RPKI.

The following diagram shows how an address maps to an ASN.

```mermaid
flowchart TD
  A["Observed address"] --> B["Find covering prefix"]
  B --> C["Look up prefix in routing table"]
  C --> D["Read origin AS from AS path"]
  D --> E["Query RIR for AS description"]
  E --> F["Record origin and organization"]
  F --> G["Compare with registry holder"]
```

The diagram separates routing evidence from registry evidence. Both are needed for a strong assessment.

A simple lookup with `whois` on a documentation AS number:

```bash
whois -h whois.ripe.net AS64496
```

AS64496 is reserved for documentation in RFC 5398. Expected output is a reservation note. This is safe practice.

## Verification and Analysis

Evidence types must be separated. Observed fact: a looking glass returned an AS path ending in a specific ASN at a stated time. Source claim: the RIR description names an organization. Corroborated finding: two looking glasses agree on the origin. Analytical assessment: the prefix is operated by that organization. Unverified assumption: the organization owns the content served from the address. Avoid the last one.

Common false positives include treating the description field as a precise legal name, assuming that one ASN means one physical location, and reading an upstream AS as the owner of the prefix. An upstream provider carries traffic but does not necessarily control the address space. Another error is ignoring four-byte ASNs in older tools.

Corroboration uses registry data from [[IP-Ownership]], routing data from [[BGPtools]] and [[ASN-Lookup]], and reverse DNS from [[Reverse-DNS-OSINT]]. Agreement raises confidence. Disagreement is recorded as a conflict.

Ethical boundaries. ASN data is public infrastructure information. Do not use it to identify or locate private individuals. Do not combine it with personal data. Use authorized targets only.

## Practical Implementation

Query an AS description through a RIR:

```bash
whois -h whois.ripe.net AS3333
```

AS3333 is a well-known research network record. Expected output includes an AS name and description. Common errors include a referral and a rate limit.

Use a public HTTP API from a research service, keeping the request small:

```bash
curl -sS 'https://rdap.arin.net/registry/autnum/15169' | head -c 2000
```

The path selects an autonomous system record. Expected output is JSON. Common errors include a wrong RIR and an unknown number.

A Python script can read a saved RDAP record:

```python
import json
from pathlib import Path

data = json.loads(Path("asn.json").read_text(encoding="utf-8"))
print("handle:", data.get("handle"))
print("name:", data.get("name"))
for event in data.get("events", []):
    print("event:", event.get("eventAction"), event.get("eventDate"))
```

`handle` and `name` are the primary fields. Expected output is a short summary. The limit is that RIR schemas differ; inspect the raw file first.

## Advanced Topics

Automation should store the AS number, the prefix, the origin path, the source and the timestamp. Normalize four-byte notation. Track changes in origin over time; a change may indicate a migration or a hijack, but it may also be a legitimate policy change.

Multi-source workflows compare AS descriptions with registry organisation records and with hosting provider documentation. A cloud provider publishes its prefixes; comparing those with observed addresses gives a strong hosting assessment.

Operational security follows the passive-first rule. Looking glass and RDAP queries go to third parties. Use a research network and modest rates.

Enterprise self-audit verifies that the organization's prefixes are announced by the expected AS, that ROAs are current, and that private ASNs do not leak into public paths.

## Limitations and Common Mistakes

An ASN does not identify a website. It does not prove ownership of content. It does not reveal a physical location. Descriptions can be stale. Private ASNs can leak. These limits belong in any report.

## Related Notes

- [[BGP-Fundamentals]] explains path selection and announcements.
- [[ASN-Lookup]] covers lookup sources and workflows.
- [[IP-Ownership]] covers registry allocation.
- [[Network-Ownership]] combines the sources.
- Related vault path: `01-Networking-Fundamentals/Addressing-and-Routing/`.

## Supplementary discussion

### Private and public AS numbers

Public AS numbers are globally unique and visible in routing. Private AS numbers are reserved for internal use. The 16-bit private range runs from 64512 to 65534. The 32-bit private range runs from 4200000000 to 4294967294. A private number may appear inside an organization's network but should be removed before routes are announced publicly.

Seeing a private number in a public route is a configuration issue, not a security finding by itself. It is visible in looking glass data and can confuse an analyst who does not recognize the range.

### AS record fields

| Field | Purpose | Reliability |
|---|---|---|
| as-name | Short network name | Medium, informal |
| org | Linked organisation | High for registry link |
| descr | Human description | Medium, may be stale |
| country | Registered country | Not physical location |
| source | RIR database | High |

### Worked case

An analyst studies an owned address. Routing data shows an AS path ending in a specific public AS number. A registry query for that number returns an AS name and an organisation object. A second public service reports the same origin number.

The analyst records the origin AS as corroborated because two routing views agree. The organisation name is recorded as a registry claim. A published list from the provider includes the prefix, which strengthens the hosting assessment. The analyst does not claim that the organisation owns every host in the prefix.

A different address in the same report resolves to a private AS number. The analyst recognizes the reserved range and records it as an internal identifier with no public routing meaning.

### Defensive perspective

Operators should keep AS descriptions current and ensure that private numbers do not leak into public announcements. RPKI route origin authorizations should match the AS that actually announces each prefix. Monitoring public views of the organisation's AS numbers reveals configuration mistakes.

For analysts, an AS number is a network label. It does not identify a website, a person or a physical site.

## Glossary
- Autonomous system: A network that makes its own routing decisions.
- ASN: Autonomous system number, the identifier of that network.
- Origin AS: The network that first announced a prefix.
- Upstream: A network that carries traffic for a smaller network.
- Peer: A network that exchanges routes directly with another.
- Private ASN: A reserved number for internal use.
- ROA: Route origin authorization, an RPKI record naming the authorized origin.
- asdot: A notation that writes a four byte AS number as two decimal values.

## Review questions
1. How does an analyst find the origin of a prefix?

   Answer: Read the last number in an AS path from a looking glass or routing API.
2. Why do private AS numbers matter?

   Answer: They are reserved for internal use and should not appear in public routing.
3. Does a matching AS description prove content ownership?

   Answer: No. It describes a network, not the websites served from addresses in it.

## References

- [RFC 6793 — BGP Support for Four-Octet Autonomous System Number Space](https://www.rfc-editor.org/rfc/rfc6793) — IETF. Accessed 2026-11-27.
- [RFC 4271 — A Border Gateway Protocol 4](https://www.rfc-editor.org/rfc/rfc4271) — IETF. Accessed 2026-11-27.
- [RFC 6811 — BGP Prefix Origin Validation](https://www.rfc-editor.org/rfc/rfc6811) — IETF. Accessed 2026-11-27.
- [RFC 5398 — Autonomous System Number Reservation for Documentation Use](https://www.rfc-editor.org/rfc/rfc5398) — IETF. Accessed 2026-11-27.
- [IANA — Autonomous System Numbers Registry](https://www.iana.org/assignments/as-numbers/) — IANA. Accessed 2026-11-27.
- [RIPEstat documentation](https://stat.ripe.net/docs/) — RIPE NCC. Accessed 2026-11-27.
- [ARIN — RDAP documentation](https://www.arin.net/resources/registry/rdap/) — ARIN. Accessed 2026-11-27.
