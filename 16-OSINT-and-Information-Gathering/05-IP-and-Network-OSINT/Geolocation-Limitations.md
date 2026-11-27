---
title: Geolocation Limitations
aliases:
  - Limits of IP Geolocation
  - Location Uncertainty
tags:
  - osint
  - geolocation
  - ethics
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Geolocation Limitations

> [!info]+ Key idea
>
> IP geolocation is an estimate of network location with variable accuracy. It cannot identify a person, a home or a current device position. Analysts must record confidence and alternative explanations for every location result.

Geolocation is useful and dangerous in equal measure. A country estimate can help map infrastructure. A city estimate can be wrong by hundreds of kilometres. Coordinates can look precise while being arbitrary. This note explains why the errors occur, how to assess confidence and how to report results responsibly. It follows [[IP-Geolocation]] and supports [[Reputation-vs-Proof]] and [[IP-Reputation]].

## Fundamentals

Geolocation databases map address blocks to places. The mapping is maintained at the network level. It is not a measurement of an individual device. An address may represent a home, a data centre, a mobile gateway, a VPN exit or an anycast node. The database cannot know which one applies at a given moment.

Errors come from several sources. The registry country field reflects an administrative address. The provider may map a whole prefix to one city. Mobile networks centralize traffic, so a phone in one region appears at another. Cloud services move workloads between data centres. Anycast presents one address in many locations.

Why does this matter in OSINT? A confident location claim can damage a report and harm people. An analyst who says a person is in a city based on an address has made an unsupported claim. An analyst who says a network appears to be in a country, with a stated source and confidence, has made a defensible observation.

Terminology. Accuracy is closeness to the true location. Precision is the detail shown in the output. Confidence is the provider's reliability estimate. Alternative explanation is a different cause that fits the same evidence. Confidence level is the analyst's own rating, such as low, medium or high. Attribution error is assigning an address to the wrong actor.

A simple example. A lookup reports city `Ashburn` for an address. The address belongs to a cloud provider. The result indicates a data centre region, not the location of a customer. An analyst records the provider and the region as the finding.

## Technical Internals

The most common data source is the registry record. Regional Internet Registries store a country code for each prefix holder. That code may be the organization's mailing address. A global company may register in one country and operate infrastructure in many others. A mapping built from this field inherits the error.

The second source is operator-published data. Some networks publish the cities where they have points of presence. This is more reliable for infrastructure but may not cover every prefix. The third source is latency measurement. Probes send packets from known locations and estimate distance from delay. Routing paths and congestion distort the estimate.

The fourth source is third-party correction. Users submit changes to databases. Corrections can improve accuracy or introduce new errors. Because the process is proprietary, an analyst cannot audit it fully.

Mobile networks create a specific problem. A device may be far from the gateway that assigns its public address. A lookup returns the gateway location. The same device may appear in a different city after a network change. Tall buildings and signal routing add further variation.

VPNs, proxies and the Tor network deliberately mask the original path. The address seen by a service is an exit node. Geolocation returns the exit node's location. This says nothing about the user.

Anycast is another structural problem. A single address is announced from many locations. The network selects the nearest node. A database must choose one location to store. The output is therefore an arbitrary representative.

The following diagram shows several causes of the same observed address.

```mermaid
flowchart TD
  A["Observed public address"] --> B["Cloud data centre"]
  A --> C["Mobile gateway"]
  A --> D["VPN exit node"]
  A --> E["Anycast node"]
  A --> F["Office NAT device"]
  B --> G["Geolocation returns one stored place"]
  C --> G
  D --> G
  E --> G
  F --> G
```

The diagram makes the central point visible. One address can have several real-world causes. The database returns one answer without knowing which cause applies.

## Verification and Analysis

Start by classifying evidence. Observed fact: a provider returned a location string at a stated time. Source claim: the provider asserts that the address is in that place. Corroborated finding: two independent providers agree and registry data supports the country. Analytical assessment: the network likely has infrastructure in that region. Unverified assumption: a person is physically there. Avoid the last one.

Assess confidence with a simple scale. High confidence applies when the country matches registry data and a published operator location. Medium confidence applies when two providers agree but no operator data exists. Low confidence applies when providers disagree or the address belongs to a cloud, mobile or anycast network. Record the scale in the report.

List alternative explanations for every result. A city may reflect a data centre, a gateway, an exit node or a mailing address. If the analyst cannot rule out these alternatives, the claim must stay at network level.

Common false positives include treating coordinates as a street address, using location to infer nationality, and assuming a location result is current. Databases are updated periodically. A result may reflect an old assignment.

Corroboration uses [[IP-Ownership]], [[ASN-Lookup]], [[Reverse-DNS-OSINT]] and [[Hosting-Providers]]. If the prefix holder is a cloud provider, lower confidence. If the reverse DNS name includes an airport code for a data centre, confidence may rise. Always label the reasoning.

Ethical boundaries are absolute. Do not use geolocation to locate, track or profile private individuals. Do not publish coordinates for a person. Do not combine location with social media posts. A location result is an indicator, not proof of identity, presence or wrongdoing.

## Practical Implementation

Compare two providers for an owned address and record the disagreement:

```bash
curl -sS 'https://ipinfo.io/json' -o geo1.json
curl -sS 'https://ipapi.co/json/' -o geo2.json
```

Both queries come from the local machine. Expected output is two JSON files. Common errors include a rate limit and a service change.

Read the fields side by side:

```python
import json
from pathlib import Path

first = json.loads(Path("geo1.json").read_text(encoding="utf-8"))
second = json.loads(Path("geo2.json").read_text(encoding="utf-8"))
for key in ("country", "region", "city"):
    a = first.get(key)
    b = second.get(key)
    verdict = "agree" if a == b else "conflict"
    print(f"{key}: {a} | {b} -> {verdict}")
```

The objective is to surface conflicts instead of hiding them. Expected output is three lines with a verdict. Common errors include different key names. The limit is that agreement does not prove accuracy; providers may share data.

Check the registry country for the same prefix:

```bash
whois 8.8.8.8 | grep -i '^country'
```

The command reads a public registry field. Expected output is a two-letter country code. Common errors include a missing field and a referral chain.

## Advanced Topics

Automation should store provider name, version, retrieval time and raw response. Track changes over time; a city change may be a database update. Never overwrite old results.

Multi-source workflows compare geolocation with published data centre regions and routing data. A match between a provider's published region and a geolocation result supports an infrastructure assessment. A mismatch is a reason to lower confidence, not to discard the result.

Operational security follows the passive-first rule. Use a research network. Do not use personal accounts with geolocation services.

Enterprise self-audit checks how owned addresses map in major databases. Incorrect country mappings can trigger wrong access policies. Providers usually accept correction requests with evidence.

## Limitations and Common Mistakes

The main mistakes are treating a city as a home, treating coordinates as precise, ignoring VPNs and mobile gateways, and forgetting that anycast has no single location. Another mistake is using geolocation to infer nationality. Each mistake should be explicitly avoided in a report.

## Related Notes

- [[IP-Geolocation]] explains how databases are built.
- [[Reputation-vs-Proof]] applies the same indicator logic to reputation.
- [[Hosting-Providers]] explains cloud addresses.
- [[CDN-Identification]] explains anycast distortion.
- Related vault path: `10-Reporting-and-Operational-Security/`.

## Supplementary discussion

### Why precision is misleading

A coordinate pair looks authoritative. It is often the centroid of a city, a provider office or a data centre. The number of decimal places does not indicate accuracy. A coordinate with six decimal places can still be hundreds of kilometres from the relevant network.

Precision is a property of the output format. Accuracy is a property of the estimate. Analysts must not confuse them. A report should state country-level findings confidently and city-level findings cautiously.

### Causes of error

| Cause | Effect | Example |
|---|---|---|
| Registry billing address | Country may be wrong for servers | Multinational operator |
| Cloud hosting | Location is a data centre | Customer elsewhere |
| Mobile gateway | User far from gateway | Regional routing |
| VPN or proxy | Exit node location shown | Deliberate masking |
| Anycast | One address in many places | Representative chosen |
| Stale database | Old assignment reported | Prefix reassigned |

### Worked case

An analyst receives a geolocation result that places an owned address in a particular city. The prefix holder is a cloud provider. Two databases disagree on the city but agree on the country. The analyst searches public operator documentation and finds a published data centre region in that country.

The report states that the country agrees across sources, the city is uncertain, and the most likely explanation is infrastructure in the published region. The analyst lists VPN, stale data and anycast as alternative explanations. No conclusion is drawn about any person.

### Defensive perspective

A geolocation flag should never be used alone for a high impact decision. Fraud systems and access controls need a review path. An analyst who reports location must attach a confidence level and a list of alternative explanations.

The ethical rule is absolute. Geolocation of infrastructure is acceptable. Geolocation of a private individual is not. Do not combine an address with social media posts or personal records to infer where someone lives.

## Glossary
- Alternative explanation: A different cause that fits the same evidence.
- Confidence level: An analyst rating such as low, medium or high.
- Attribution error: Assigning an address to the wrong actor.
- Staleness: The condition of data that no longer reflects current state.
- Centroid: A representative point such as a city centre.
- Gateway: A device that forwards traffic between networks.
- Exit node: The node where traffic leaves an anonymizing network.

## Review questions
1. What is the difference between precision and accuracy?

   Answer: Precision is output detail. Accuracy is closeness to the truth.
2. Name three causes of geolocation error.

   Answer: Cloud hosting, mobile gateways and VPN exits.
3. What must accompany a location finding?

   Answer: A confidence level and a list of alternative explanations.

## References

- [MaxMind — GeoLite2 accuracy discussion](https://dev.maxmind.com/geoip/geolite2-free-geolocation-data) — MaxMind. Accessed 2026-11-27.
- [RFC 5737 — IPv4 Address Blocks Reserved for Documentation](https://www.rfc-editor.org/rfc/rfc5737) — IETF. Accessed 2026-11-27.
- [RFC 4271 — A Border Gateway Protocol 4](https://www.rfc-editor.org/rfc/rfc4271) — IETF. Accessed 2026-11-27.
- [IANA — IPv4 Address Space Registry](https://www.iana.org/assignments/ipv4-address-space/) — IANA. Accessed 2026-11-27.
- [Tor Project — FAQ on exit nodes](https://support.torproject.org/faq/) — Tor Project. Accessed 2026-11-27.
- [ipinfo.io API documentation](https://ipinfo.io/developers) — ipinfo. Accessed 2026-11-27.
