---
title: ASN Lookup
aliases:
  - AS Number Lookup
  - Autonomous System Lookup
tags:
  - osint
  - tool
  - routing
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# ASN Lookup

> [!info]+ Key idea
>
> ASN lookup connects an IP address or prefix to the autonomous system that announces it. Analysts combine registry records, routing views and published provider ranges. Agreement between sources produces a stronger assessment than any single tool.

An address alone says little. The autonomous system that announces its prefix says much more about the network operator. ASN lookup is the workflow that performs this mapping. It uses RIR databases, looking glasses, public APIs and provider-published address lists. This note explains the sources, the workflow and the limits. It connects to [[Autonomous-System-Numbers]], [[BGP-Fundamentals]], [[BGPtools]] and [[Hosting-Providers]].

## Fundamentals

An ASN lookup answers one of three questions. Given an address, which prefix contains it? Given a prefix, which AS announces it? Given an AS number, which organization does the record describe? Each question uses a different source.

Address to prefix uses routing tables and registry records. Prefix to origin AS uses BGP data from looking glasses or public APIs. AS number to organization uses RIR databases such as RIPE, ARIN and APNIC. These three steps are often chained in a single tool.

Why does this matter in OSINT? The result identifies a network operator. That supports hosting identification, infrastructure grouping and abuse reporting. A domain whose addresses resolve into a cloud provider's AS is hosted, not self-operated. Two domains in the same AS may share an operator. Both are assessments that require corroboration.

Terminology. A covering prefix is the most specific network block that contains an address. An origin is the AS at the end of a BGP path. A looking glass is a public server that shows routing information from its own viewpoint. A route object is a registry record describing an announced prefix. A bogon is an address that should not appear in public routing.

A simple example. An analyst has an address from an owned domain. A lookup returns a covering prefix and an origin AS. A registry query for that AS returns an organization name. The analyst records three observations with sources.

## Technical Internals

The lookup chain has several stages. First, the analyst normalizes the address with a parser such as Python's `ipaddress`. Second, a registry query finds the holder of the covering prefix. Third, a routing query finds the origin AS. Fourth, an AS record query finds the description.

Public services implement these stages differently. RIPEstat provides prefix origin data and AS information. BGPView provides prefix and AS endpoints. Team Cymru historically offered a WHOIS-style service for IP to ASN mapping, useful in scripts. RIR RDAP services provide structured organisation data. Each service has its own update cycle.

Provider-published ranges are a separate source. Large cloud providers publish JSON files listing their address prefixes. Comparing an observed address with those files is a reliable hosting check. See [[Hosting-Providers]] for the workflow.

Historical data matters. An address may have been announced by a different AS in the past. A current lookup cannot reveal that. Historical BGP archives exist but often require a subscription. Free tools give a recent view only.

The following flowchart shows a complete lookup workflow.

```mermaid
flowchart TD
  A["Observed address"] --> B["Normalize with parser"]
  B --> C["Registry prefix lookup"]
  C --> D["Routing view for origin AS"]
  D --> E["AS description lookup"]
  E --> F{"Sources agree"}
  F -->|Yes| G["Record as assessment"]
  F -->|No| H["Record conflict and lower confidence"]
```

The diagram shows that agreement is a check, not a guarantee. A conflict is valuable information.

A common command-line lookup uses `whois` against a community service:

```bash
whois -h whois.cymru.com 8.8.8.8
```

The service returns an AS number and description in a compact format. Expected output is one or two lines. Common errors include a blocked port and a format change. Verify the service documentation before using it in automation.

## Verification and Analysis

Evidence categories apply. Observed fact: a service returned an origin AS for a prefix at a stated time. Source claim: the AS description names an organization. Corroborated finding: two services agree. Analytical assessment: the address is hosted by that organization. Unverified assumption: the organization owns the content. Avoid the last one.

Common false positives include treating an upstream provider as the origin, reading a stale AS description as current, and assuming that one address represents a whole provider. Another mistake is ignoring four-byte AS numbers in older tools.

Corroboration uses [[IP-Ownership]] for registry data, [[BGPtools]] for routing views and [[Reverse-DNS-OSINT]] for hostname evidence. Agreement across independent sources raises confidence. Record the source and time for each.

Ethical boundaries. Lookup services are public. Use them within rate limits. Do not use the result to target individuals or private systems. Keep the investigation on infrastructure.

## Practical Implementation

Look up an AS description with RDAP:

```bash
curl -sS 'https://rdap.arin.net/registry/autnum/15169' -o asn.json
```

The path selects an autonomous system record. Expected output is a JSON file. Common errors include a wrong registry and an unknown number.

Query a public API for a prefix:

```bash
curl -sS 'https://api.bgpview.io/asn/15169/prefixes' | head -c 1500
```

The endpoint lists prefixes announced by an AS. Expected output is JSON. Common errors include a rate limit.

A Python script can combine a saved RDAP record and a saved API response:

```python
import json
from pathlib import Path

asn = json.loads(Path("asn.json").read_text(encoding="utf-8"))
routes = json.loads(Path("routes.json").read_text(encoding="utf-8"))
print("AS name:", asn.get("name"))
items = routes.get("data", {}).get("ipv4_prefixes", [])
print("IPv4 prefix count:", len(items))
for item in items[:5]:
    print(" ", item.get("prefix"))
```

The objective is to produce a short summary from two sources. `[:5]` limits output. Expected output is a name and a few prefixes. Common errors include a changed JSON schema. The limit is that the script does not validate RPKI status.

## Advanced Topics

Automation should store raw responses from each source with timestamps. Normalize ASN notation. Compare current results with a baseline to detect origin changes. Keep request rates low.

Multi-source workflows combine ASN data with hosting provider ranges and certificate names. Agreement between a provider's published prefix list, the observed origin AS and the reverse DNS domain is strong evidence of hosting.

Operational security follows the passive-first rule. Queries go to lookup services. Use a research network and avoid personal accounts.

Enterprise self-audit checks that owned prefixes appear under the expected AS in multiple public views, and that published provider ranges are accurate.

## Limitations and Common Mistakes

An origin AS does not prove content ownership. Descriptions can be stale. Public APIs differ in freshness. A single lookup is a snapshot. State these limits.

## Related Notes

- [[Autonomous-System-Numbers]] explains the number space.
- [[BGP-Fundamentals]] explains path announcements.
- [[IP-Ownership]] covers registry records.
- [[Hosting-Providers]] uses ASN data for hosting checks.
- Related vault path: `01-Networking-Fundamentals/Addressing-and-Routing/`.

## Supplementary discussion

### Service selection

Different lookup services specialize in different questions. A regional registry answers which organization holds an AS number. A looking glass answers which paths are visible from a point. A commercial or community API may combine prefix and AS data. Provider-published ranges answer whether an address belongs to a specific provider.

Choose the source that directly answers the question. An AS description question uses a registry. A current origin question uses a routing view. A hosting question uses published provider ranges. Using one service for every question produces shallow results.

### Comparison of lookup sources

| Source | Best question | Limitation |
|---|---|---|
| RIR RDAP | AS description and organisation | Registry view only |
| Looking glass | Current origin path | Single vantage point |
| Community API | Quick prefix to AS mapping | Freshness varies |
| Provider ranges | Hosting identification | Only covers that provider |

### Worked case

An analyst has an address from an owned domain. A community API returns an origin AS. A registry query for that AS returns an organisation description. A published provider range list contains the address. A looking glass confirms the same origin.

The analyst records four observations with sources and times. The hosting assessment is written as high confidence because three independent sources agree. The organisation description is recorded as a registry claim even though it matches the provider name.

A second lookup for a different address returns a private AS number. The analyst recognizes the reserved range and does not treat it as a public origin. The report notes the difference.

### Defensive perspective

Organizations should verify that their AS numbers and prefixes appear correctly in public lookup services. A missing record can cause customers to misclassify traffic. A stale description can confuse partners and abuse handlers.

Analysts should not rely on a single service. Record the service name and retrieval time. Results change as routing and registry data change.

## Glossary
- Covering prefix: The most specific block that contains an address.
- Origin: The autonomous system at the end of a BGP path.
- Looking glass: A public server that shows routing from its own viewpoint.
- Route object: A registry record describing an announced prefix.
- Bogon: An address that should not appear in public routing.
- Published range: A list of prefixes that a provider makes public.
- Freshness: How recent the data in a service is.

## Review questions
1. Which source answers an AS description question?

   Answer: A regional registry RDAP or WHOIS service.
2. Which source answers a current origin question?

   Answer: A looking glass or routing API.
3. Why should a lookup record the service name?

   Answer: Different services have different freshness and methods.

## References

- [RIPEstat documentation](https://stat.ripe.net/docs/) — RIPE NCC. Accessed 2026-11-27.
- [BGPView API documentation](https://api.bgpview.io/docs) — BGPView. Accessed 2026-11-27.
- [Team Cymru — IP to ASN mapping](https://www.team-cymru.com/ip-asn-mapping) — Team Cymru. Accessed 2026-11-27.
- [RFC 4271 — A Border Gateway Protocol 4](https://www.rfc-editor.org/rfc/rfc4271) — IETF. Accessed 2026-11-27.
- [RFC 7484 — RDAP](https://www.rfc-editor.org/rfc/rfc7484) — IETF. Accessed 2026-11-27.
- [IANA — AS Numbers Registry](https://www.iana.org/assignments/as-numbers/) — IANA. Accessed 2026-11-27.
- [ARIN — RDAP documentation](https://www.arin.net/resources/registry/rdap/) — ARIN. Accessed 2026-11-27.
