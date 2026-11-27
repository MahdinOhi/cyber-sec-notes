---
title: Network Ownership
aliases:
  - Infrastructure Ownership Correlation
  - Network Attribution Assessment
tags:
  - osint
  - correlation
  - ownership
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Network Ownership

> [!info]+ Key idea
>
> Network ownership combines registry records, routing data, reverse DNS and hosting information into one assessment. Agreement between independent sources supports an assessment about infrastructure. It never proves who operates a specific host or who used an address.

A single source gives a thin answer. Registry data names a prefix holder. Routing data names an origin AS. Reverse DNS names an address. Each describes a different layer. Network ownership is the workflow that combines them into a coherent picture while keeping the evidence separate. This note builds on [[IP-Ownership]], [[Autonomous-System-Numbers]], [[BGP-Fundamentals]], [[Reverse-DNS-OSINT]] and [[Hosting-Providers]].

## Fundamentals

Ownership in networking has several meanings. A registry records who holds a prefix. A routing system shows who announces it. A hosting provider operates the physical infrastructure. A customer rents a service on that infrastructure. These parties can be four different organizations.

Why does this matter in OSINT? An analyst often needs to know who is responsible for a network. Abuse reports go to the registry abuse contact. Infrastructure mapping groups related services. Corporate research links subsidiaries and providers. Each goal requires a different kind of ownership evidence.

Terminology. A prefix holder is the organization in the registry record. An origin AS is the network announcing the prefix. A provider is a company that sells network or hosting service. A customer is the party using the service. A correlation is a relationship inferred from two or more observations. An assessment is a judgement with a stated confidence level.

A simple example. A domain resolves to an address. The registry shows a cloud provider as prefix holder. The origin AS matches the same provider. The reverse DNS name includes a regional code. The analyst assesses that the service is hosted with that provider in that region. The analyst does not claim that the domain owner is the provider.

## Technical Internals

The correlation workflow has five stages. First, normalize the address and identify the covering prefix. Second, query the registry for the holder and abuse contact. Third, query a routing view for the origin AS and path. Fourth, perform a reverse DNS lookup and forward confirmation. Fifth, compare with published provider ranges and hosting data.

Each stage produces a record with a source and a timestamp. Keeping records separate is essential. If an analyst merges them too early, a later reader cannot see which source supported which part of the assessment.

Agreement rules help. Registry holder and AS description match: moderate support for operator identity. Origin AS and published provider prefix match: strong support for hosting. Reverse DNS name matches the service hostname: moderate support for service identity. All three together produce a high-confidence hosting assessment. A conflict in any stage lowers confidence and should be recorded.

Corporate relationships add complexity. A provider may operate under several brands. An ASN description may use a subsidiary name. A prefix may be transferred between companies. Historical records may show the previous holder. An analyst should record these possibilities as alternative explanations.

The following flowchart shows the complete workflow.

```mermaid
flowchart TD
  A["Observed address"] --> B["Registry prefix and holder"]
  A --> C["Routing origin AS"]
  A --> D["Reverse DNS name"]
  A --> E["Published provider ranges"]
  B --> F["Correlation table"]
  C --> F
  D --> F
  E --> F
  F --> G{"Independent sources agree"}
  G -->|Yes| H["Assessment with confidence"]
  G -->|No| I["Record conflict and alternatives"]
```

The diagram shows that the final assessment is built from four independent inputs. Removing one input weakens the result.

A simple command to begin the workflow:

```bash
whois 8.8.8.8 | grep -Ei 'org|country| abuse'
```

Expected output is a few registry fields. Common errors include a referral chain and a missing abuse field. Use an owned address for real practice.

## Verification and Analysis

Evidence categories. Observed fact: a registry returned a holder name at a stated time. Observed fact: a looking glass returned an origin AS. Observed fact: a reverse query returned a name. Source claim: an AS description names an organization. Corroborated finding: registry and routing agree. Analytical assessment: the address is hosted with that provider. Unverified assumption: the provider owns the content. Avoid the last one.

Common false positives include treating a transit provider as the origin, reading a registry country as a server location, and assuming that a reverse DNS name identifies the customer. Another mistake is ignoring CDN fronting, which hides the origin entirely; see [[CDN-Identification]].

Corroboration uses [[IP-Ownership]], [[ASN-Lookup]], [[BGPtools]], [[Reverse-DNS-OSINT]], [[Hosting-Providers]] and [[Passive-DNS]]. Agreement across independent sources raises confidence. Note that two services may use the same upstream data; they are not truly independent.

Ethical boundaries. Ownership data describes infrastructure. Do not use it to identify or locate private individuals. Do not combine it with personal data. Use owned or authorized addresses for exercises. Respect registry rate limits.

## Practical Implementation

Collect the four inputs for an owned address:

```bash
whois OWNED_ADDRESS | grep -Ei 'org|country|abuse'
dig -x OWNED_ADDRESS +short
curl -sS 'DOCUMENTED_ENDPOINT_FROM_PROVIDER' -H 'Authorization: TOKEN_FROM_YOUR_ACCOUNT'
```

Replace the placeholder address with one you control and use a documented API endpoint. Expected output is a registry summary, a hostname and a routing record. Common errors include a missing reverse record and an API rate limit.

A Python script can assemble a correlation table from saved records:

```python
import json
from pathlib import Path

registry = Path("registry.txt").read_text(encoding="utf-8")
ptr = Path("ptr.txt").read_text(encoding="utf-8").strip()
routing = json.loads(Path("routing.json").read_text(encoding="utf-8"))
print("registry lines:", len(registry.splitlines()))
print("PTR:", ptr)
print("origin:", routing.get("origin_asn"))
```

The objective is to gather evidence in one view. Expected output is three lines. Common errors include a different JSON schema. The limit is that the script performs no judgement; the analyst must assess the result.

## Advanced Topics

Automation should store each source record with its own timestamp. Build a correlation table that lists source, field, value and confidence. Update the table when a source changes rather than overwriting history.

Multi-source workflows add certificate names and passive DNS. A hostname in a certificate that resolves into the same prefix strengthens the infrastructure grouping. A passive DNS record showing an earlier provider supports a migration assessment.

Operational security follows the passive-first rule. Queries go to registries, resolvers and lookup services. Use a research network and moderate rates.

Enterprise self-audit verifies that owned prefixes, AS descriptions, reverse records and published provider lists are consistent. Inconsistencies confuse partners and abuse handlers.

## Limitations and Common Mistakes

Ownership has multiple layers. A registry holder is not necessarily the operator. An origin AS is not necessarily the content owner. A reverse name is not a service identity. Public data may be stale. State these limits.

## Related Notes

- [[IP-Ownership]] covers registry records.
- [[Hosting-Providers]] identifies cloud and hosting services.
- [[CDN-Identification]] explains fronting.
- Attribution methodology is outside this domain; see path text `10-Reporting-and-Operational-Security/`.
- [[Reputation-vs-Proof]] applies the indicator rule.

## Supplementary discussion

### Keeping evidence layers separate

The most useful correlation table has one row per source. Each row names the source, the field, the observed value and the timestamp. The analyst's assessment appears only after all rows. This structure prevents a reader from mistaking an inference for a fact.

When sources conflict, add a row that records the conflict. Do not silently choose one value. A conflict is useful evidence because it may reveal a transfer, a caching delay or a different view of the network.

### Correlation rules

| Agreement | Resulting confidence |
|---|---|
| Registry and origin AS agree | Medium for operator identity |
| Published provider range and origin agree | High for hosting |
| Reverse DNS matches service hostname | Medium for service identity |
| All three agree | High for infrastructure assessment |
| Any conflict | Lower confidence, list alternatives |

### Worked case

An analyst correlates four sources for an owned address. The registry record names a cloud provider. The origin AS description matches. The address falls inside a published prefix list. Reverse DNS returns a hostname that includes a regional code.

All four agree on the provider, so the hosting assessment is written with high confidence. The regional code is recorded as a clue about the edge region and is not treated as a customer location. The report notes that the content owner is a separate party that was not identified from network data.

A second address in the same prefix returns a different reverse name. The analyst treats it as another customer on the same infrastructure and makes no link between the two services.

### Defensive perspective

Organizations should keep registry records, AS descriptions, reverse names and published prefix lists consistent. Inconsistency confuses abuse handlers and partners. A periodic public-view audit uses the same passive sources as an analyst.

Network data describes infrastructure. It does not establish legal responsibility for content. Keep that distinction in every report.

## Glossary
- Prefix holder: The organization named in a registry record.
- Origin AS: The network announcing a prefix.
- Tenant: A customer using infrastructure owned by a provider.
- Correlation: A relationship inferred from two or more observations.
- Assessment: A judgement with a stated confidence level.
- Alternative explanation: A different cause consistent with the evidence.
- Evidence layer: One independent source in a correlation table.

## Review questions
1. Why keep sources in separate rows?

   Answer: So readers can see which source supports which part of an assessment.
2. What increases confidence in a hosting assessment?

   Answer: Agreement between registry, routing, published ranges and reverse DNS.
3. Does network data identify a content owner?

   Answer: No. It describes infrastructure only.

## References

- [RFC 7484 — RDAP](https://www.rfc-editor.org/rfc/rfc7484) — IETF. Accessed 2026-11-27.
- [RFC 4271 — BGP version 4](https://www.rfc-editor.org/rfc/rfc4271) — IETF. Accessed 2026-11-27.
- [RFC 1035 — Domain names](https://www.rfc-editor.org/rfc/rfc1035) — IETF. Accessed 2026-11-27.
- [RIPEstat documentation](https://stat.ripe.net/docs/) — RIPE NCC. Accessed 2026-11-27.
- [IANA — IPv4 Address Space Registry](https://www.iana.org/assignments/ipv4-address-space/) — IANA. Accessed 2026-11-27.
- [RIPE NCC — Database documentation](https://www.ripe.net/manage-ips-and-asns/db/support/documentation/ripe-database-documentation/) — RIPE NCC. Accessed 2026-11-27.
