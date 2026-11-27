---
title: Hosting Providers
aliases:
  - Cloud Provider Identification
  - Hosting Infrastructure
tags:
  - osint
  - hosting
  - infrastructure
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Hosting Providers

> [!info]+ Key idea
>
> Hosting providers own the infrastructure that serves many customers. An analyst identifies them through published address ranges, ASN records and reverse DNS. The provider is not the owner of the content, and a shared address cannot identify one customer.

Most websites do not run on hardware owned by the site operator. They run on shared hosting, virtual private servers or cloud platforms. Identifying the hosting provider helps an analyst understand the infrastructure and the correct abuse channel. This note explains the identification methods and their limits. It connects to [[Network-Ownership]], [[CDN-Identification]], [[ASN-Lookup]] and [[IP-Ownership]].

## Fundamentals

A hosting provider sells computing and network resources. Types include shared hosting, where many customers use one server; virtual private servers, where each customer gets an isolated virtual machine; dedicated servers; and cloud platforms, where resources are allocated from a large pool. Each type changes what an observer can learn.

Why does this matter in OSINT? Knowing the provider explains why an address is shared, why content moves between addresses, and where abuse reports should go. It also prevents an analyst from attributing a website's content to the company that owns the address block. A cloud prefix says cloud hosting, not cloud authorship.

Terminology. A cloud provider is a company that sells computing resources from large data centres. A published range is a list of address prefixes that the provider makes public. Reverse DNS is the PTR mapping for an address; see [[Reverse-DNS-OSINT]]. An origin AS is the network announcing a prefix. A tenant is a customer using the provider's infrastructure.

A simple example. A domain resolves to an address inside a prefix published by a cloud provider. The origin AS matches the provider. The analyst records that the site is hosted with that provider. The analyst makes no claim about who operates the site.

## Technical Internals

The strongest method uses published ranges. Major cloud providers publish JSON files listing their address prefixes. These files are updated regularly and are meant for customers who need to allow traffic. An analyst can download the current file and check whether an observed address falls inside one of the prefixes. This is a direct, verifiable check.

A generic command reads a published file from the provider's official documentation URL:

```bash
curl -sS 'DOCUMENTED_PROVIDER_RANGE_URL' -o provider-ranges.json
```

The placeholder is not a real address. Use the exact URL from the provider's documentation. Expected output is a JSON file. Common errors include a changed URL and a rate limit.

The second method uses ASN data. A cloud provider usually has one or more ASNs. A lookup from [[ASN-Lookup]] returns the description. Comparing the origin AS with the provider's known ASNs supports the identification.

The third method uses reverse DNS. Cloud providers often set PTR names that include a region or a service code. A reverse lookup may reveal the provider even when the prefix is not in a downloaded list. However, PTR names can be overridden by customers.

The fourth method uses certificate and header evidence. A certificate subject or a response header may mention a provider. These are weak signals because they can be changed.

The following diagram shows the identification workflow.

```mermaid
flowchart TD
  A["Observed address"] --> B["Check published provider ranges"]
  A --> C["Look up origin AS"]
  A --> D["Reverse DNS query"]
  B --> E["Compare results"]
  C --> E
  D --> E
  E --> F{"Evidence agrees"}
  F -->|Yes| G["Hosting assessment"]
  F -->|No| H["Record conflict"]
```

The diagram shows that published ranges are one input among three. Agreement makes the assessment stronger.

Python's `ipaddress` module can check membership in a list of prefixes:

```python
import ipaddress
import json
from pathlib import Path

data = json.loads(Path("provider-ranges.json").read_text(encoding="utf-8"))
prefixes = [ipaddress.ip_network(item["prefix"]) for item in data["prefixes"]]
address = ipaddress.ip_address("DOCUMENTED_OR_OWNED_ADDRESS")
match = next((str(net) for net in prefixes if address in net), None)
print("matching prefix:", match)
```

`ip_network` parses each prefix. The `in` operator performs the containment test. Replace the placeholder with an owned address. Expected output is a matching prefix or `None`. Common errors include a changed JSON schema and an IPv6 prefix in a list expected to be IPv4. The limit is that the file may be hours or days old.

## Verification and Analysis

Evidence categories. Observed fact: an address fell inside a published prefix at a stated time. Source claim: a provider says the prefix belongs to it. Corroborated finding: the published prefix, origin AS and reverse DNS agree. Analytical assessment: the site is hosted with that provider. Unverified assumption: the provider owns the content. Avoid the last one.

Common false positives include shared ranges that include several providers, outdated published files, and CDN fronting where the observed address belongs to a content delivery network rather than the origin host. Another error is treating a provider's abuse contact as the site's contact.

Corroboration uses [[IP-Ownership]] for the registry holder, [[Autonomous-System-Numbers]] for the AS description, [[Reverse-DNS-OSINT]] for the hostname and [[Certificate-Transparency]] for related names. Agreement raises confidence.

Ethical boundaries. Provider data is public. Do not use it to identify customers as individuals. Do not treat a hosting flag as evidence of wrongdoing. Use owned or authorized addresses for practice. A hosting provider is infrastructure, not an accusation.

## Practical Implementation

Check an owned domain's address against a saved provider list using the script above. Then verify the AS description:

```bash
whois -h whois.ripe.net AS3333 | grep -Ei 'as-name|descr'
```

AS3333 is a public research network record. Expected output is a name and description. Common errors include a rate limit and a referral.

Inspect a response header for a hosting clue on an owned site:

```bash
curl -sS -I https://example.test/ | grep -Ei 'server|via|x-powered'
```

Expected output is a short header list. Common errors include a CDN that replaces origin headers.

## Advanced Topics

Automation should store the provider file version or publication date with each check. Prefix lists change. Re-check before publishing a finding.

Multi-source workflows combine hosting data with [[Network-Ownership]] and [[CDN-Identification]]. If a site is behind a content delivery network, the hosting provider of the origin cannot be confirmed from public DNS alone. Record that limit.

Operational security follows the passive-first rule. Downloading provider lists is passive. Fetching a site's headers is direct and may be logged. Use a research profile.

Enterprise self-audit verifies that the organization's published prefix lists are current and that abuse contacts are monitored. A common problem is an outdated list that causes customer firewall rules to fail.

## Limitations and Common Mistakes

A hosting provider is not the content owner. Published lists lag changes. Reverse names can be customized. Shared addresses prevent customer-level attribution. These limits must accompany any hosting finding.

## Related Notes

- [[CDN-Identification]] explains fronting and anycast.
- [[Network-Ownership]] combines infrastructure evidence.
- [[ASN-Lookup]] supplies origin data.
- [[IP-Ownership]] covers registry records.
- Related vault path: `01-Networking-Fundamentals/Network-Services/`.

## Supplementary discussion

### Hosting models and what they reveal

Shared hosting places many customers on one server and often one address. A reverse lookup may return the provider's name. Virtual private servers give each customer an isolated environment but still share address space. Cloud platforms allocate resources from a large pool and may move workloads between hosts. Dedicated servers offer more stable addresses.

The model affects attribution. On shared hosting, an address says almost nothing about a specific customer. On a dedicated server, the address may be stable but still belongs to the provider. An analyst should describe the model when it can be determined and state uncertainty when it cannot.

### Evidence for hosting identification

| Evidence | Strength | Limitation |
|---|---|---|
| Published provider prefix | High | File may be old |
| Origin AS description | Medium | May use a subsidiary name |
| Reverse DNS name | Medium | Customer can override |
| Response header | Low | Easily changed |

### Worked case

An analyst checks an owned domain. The address falls inside a prefix published by a cloud provider. The origin AS description matches the same company. A reverse query returns a name containing a region code. The analyst concludes that the service is hosted with that provider in that region.

The report does not identify the customer because hosting data cannot do that. A second domain resolves to a different address in the same prefix. The analyst records that both use the same provider and makes no claim that they share an operator.

A third domain is fronted by a content delivery network. Its address belongs to the CDN, so the origin provider cannot be determined passively. The report states that limit.

### Defensive perspective

Publish and maintain accurate address range lists if the organization provides hosting or cloud services. Customers use them for firewall rules. An outdated list causes operational problems and misclassification.

For a hosted service, understand what the provider sets in reverse DNS and headers. Adjust settings where disclosure is unnecessary, but do not expect to hide hosting completely.

## Glossary
- Hosting provider: A company that sells computing and network resources.
- Shared hosting: Many customers on one server or address.
- Virtual private server: An isolated virtual machine on shared hardware.
- Cloud platform: A provider that allocates resources from a large pool.
- Tenant: A customer using the provider's infrastructure.
- Published range: A provider list of address prefixes.
- Origin AS: The network announcing an address prefix.

## Review questions
1. Which evidence is strongest for hosting identification?

   Answer: An address inside a provider's published prefix list.
2. Why does shared hosting weaken attribution?

   Answer: Many customers use the same server or address.
3. What cannot be learned when a CDN fronts a site?

   Answer: The origin provider and address.

## References

- [IANA — IPv4 Address Space Registry](https://www.iana.org/assignments/ipv4-address-space/) — IANA. Accessed 2026-11-27.
- [RIPEstat documentation](https://stat.ripe.net/docs/) — RIPE NCC. Accessed 2026-11-27.
- [RFC 7484 — RDAP](https://www.rfc-editor.org/rfc/rfc7484) — IETF. Accessed 2026-11-27.
- [RFC 1035 — Domain names](https://www.rfc-editor.org/rfc/rfc1035) — IETF. Accessed 2026-11-27.
- [Python documentation — ipaddress](https://docs.python.org/3/library/ipaddress.html) — Python Software Foundation. Accessed 2026-11-27.
- [curl documentation](https://curl.se/docs/) — curl project. Accessed 2026-11-27.
