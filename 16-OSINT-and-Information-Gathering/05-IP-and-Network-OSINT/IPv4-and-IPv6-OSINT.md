---
title: IPv4 and IPv6 OSINT
aliases:
  - IP Address Versions
  - IPv4 vs IPv6 OSINT
tags:
  - osint
  - networking
  - addressing
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# IPv4 and IPv6 OSINT

> [!info]+ Key idea
>
> IPv4 and IPv6 are the two address systems used on the Internet. An analyst reads an address to learn its format, scope and allocation status. The address format alone never identifies a person or a device owner.

An Internet Protocol address is a number that identifies an interface on a network. Two versions are in use. IPv4 uses 32 bits and is written in dotted decimal form. IPv6 uses 128 bits and is written in hexadecimal groups. Most OSINT work still centres on IPv4, but IPv6 appears in DNS records, certificates and logs. This note explains both formats, their special ranges and what an analyst can and cannot conclude from them. It connects to [[Public-and-Private-IPs]], [[IP-Ownership]] and [[Reverse-DNS-OSINT]].

## Fundamentals

IPv4 was designed in the 1970s as part of the early Internet protocol suite. An IPv4 address is a 32-bit number. Humans write it as four decimal numbers from 0 to 255 separated by dots, such as `203.0.113.10`. Each decimal number represents eight bits, called an octet. The total space holds about 4.3 billion addresses. That seemed large at the time but was exhausted by the 2010s.

IPv6 was created to solve the address shortage. An IPv6 address is 128 bits. It is written as eight groups of four hexadecimal digits separated by colons, such as `2001:db8::1`. Hexadecimal uses the digits 0 to 9 and the letters A to F to represent values 10 to 15. A double colon may replace one run of zero groups. The address space is vastly larger than IPv4.

Why does this matter in OSINT? An investigator constantly meets addresses. They appear in DNS answers, registration records, log excerpts, threat reports and web headers. Recognising the format helps the analyst ask the right next question. An IPv4 address may be checked against regional registry records. An IPv6 address requires a different reverse DNS structure. A private address cannot be routed on the public Internet and must not be treated as a public identity.

Terminology to learn. A bit is a binary digit, either 0 or 1. A prefix is the network portion of an address, written with a length such as `/24`. Classless Inter-Domain Routing, or CIDR, is the notation that replaced the old address classes. A subnet is a block of addresses sharing a prefix. A unicast address identifies one interface. A multicast address identifies a group. Anycast means the same address is announced from several locations and the network routes to the nearest one.

A simple example. The address `198.51.100.7/24` tells an analyst the address and that the first 24 bits form the network. The remaining 8 bits identify hosts inside that network. The analyst can now reason about the block rather than one address.

## Technical Internals

The IPv4 header is typically 20 bytes long and may grow to 60 bytes with options. It contains a version field, a time to live field, a protocol field and source and destination addresses. The time to live, or TTL, is decremented by each router. When it reaches zero, the packet is discarded. This prevents packets from looping forever. Analysts sometimes use the initial TTL value to infer the operating system of a host, but middleboxes can change it, so the inference is weak.

IPv4 originally used address classes. Class A, B and C blocks had fixed sizes. This wasted large numbers of addresses and was replaced by CIDR in the 1990s. Modern records use prefix lengths. When an old text refers to a "Class C", it usually means a `/24` block. The class system is historical and should not be used for new analysis.

Special IPv4 ranges matter in OSINT. The loopback range `127.0.0.0/8` refers to the local machine. The link-local range `169.254.0.0/16` is used when no address is assigned. Carrier-grade NAT uses `100.64.0.0/10`. The documentation ranges `192.0.2.0/24`, `198.51.100.0/24` and `203.0.113.0/24` are reserved for examples and are safe in labs. The multicast range is `224.0.0.0/4`. These ranges are defined in IANA registries and RFC 5737.

IPv6 has its own structure. Global unicast addresses begin with `2000::/3`. The loopback address is `::1`. The unspecified address is `::`. Link-local addresses use `fe80::/10` and are valid only on one network segment. Unique local addresses use `fc00::/7` and are roughly the IPv6 equivalent of private space. Multicast uses `ff00::/8`. The documentation range is `2001:db8::/32`. IPv6 does not use broadcast; it uses multicast instead. Neighbor Discovery replaces the Address Resolution Protocol used in IPv4.

IPv6 privacy extensions create temporary addresses that change over time. A device may have a stable global address and several temporary ones. This means an IPv6 address seen in a log may no longer be assigned to the device. Analysts must be careful about time.

The following diagram shows how an analyst classifies an address before deeper research.

```mermaid
flowchart TD
  A["Observed address"] --> B{"Contains a colon"}
  B -->|Yes| C["IPv6 format"]
  B -->|No| D["IPv4 format"]
  C --> E["Check scope and prefix"]
  D --> E
  E --> F{"Publicly routable"}
  F -->|No| G["Private, loopback or reserved"]
  F -->|Yes| H["Query registry and ASN data"]
  G --> I["Do not treat as public identity"]
  H --> J["Corroborate with other sources"]
```

The diagram makes classification the first step. Only publicly routable addresses proceed to ownership research.

Python's standard library has an `ipaddress` module that handles both versions.

```python
import ipaddress

for text in ("203.0.113.10/24", "2001:db8::1", "10.0.0.1"):
    address = ipaddress.ip_interface(text)
    print(
        text,
        "version", address.version,
        "network", address.network,
        "private", address.ip.is_private,
        "loopback", address.ip.is_loopback,
    )
```

The objective is to classify addresses safely without network access. `ip_interface` accepts an address with or without a prefix. `version` reports 4 or 6. `is_private` and `is_loopback` apply the standard definitions. Expected output is one line per address. Common errors include a malformed prefix and an IPv6 address with an invalid compression. The limit is that the module reflects current registry data only loosely; check IANA for authoritative ranges.

## Verification and Analysis

Address classification produces different evidence types. Observed fact: a log contained a specific address at a stated time. Source claim: a registry record names an organization for a prefix. Corroborated finding: routing data and registry data agree. Analytical assessment: the address probably belongs to a cloud service. Unverified assumption: the address identifies a particular person. Avoid the last one.

Common false positives follow. A public address may be shared by many customers through network address translation. A cloud address may be reassigned between customers. A residential address may change after a router restart. A documentation address in a configuration file is an example, not a live host. An IPv6 temporary address may have expired.

Corroboration uses several sources. Compare the address with registry records from [[IP-Ownership]], with autonomous system data from [[Autonomous-System-Numbers]], with reverse DNS from [[Reverse-DNS-OSINT]] and with reputation indicators from [[IP-Reputation]]. Agreement across sources raises confidence. Disagreement should be recorded, not hidden.

Ethical boundaries are strict. Do not use an address to locate or identify a private individual. Do not treat a home network address as a public identity. Do not combine an address with social media data to profile a person. Use owned or authorized material and follow the privacy rules in the OSINT style guide.

## Practical Implementation

Query a DNS record to see both address families:

```bash
dig example.test A +short
dig example.test AAAA +short
```

The A record returns IPv4 and the AAAA record returns IPv6. An empty answer is normal. Common errors include a missing IPv6 route on the local network.

Display local interfaces for context in a lab:

```bash
ip -brief address show
```

The command lists interfaces and addresses on the local machine. Use it only on a lab system you control. Expected output includes loopback and private addresses.

Check the registry view of a documentation block:

```bash
whois -h whois.iana.org 203.0.113.0
```

IANA maintains the authoritative registry of address allocations. Expected output may state that the range is reserved for documentation. Common errors include a network timeout.

A Python script can group addresses by version and scope from a saved list:

```python
import ipaddress
from collections import Counter
from pathlib import Path

counts = Counter()
for raw in Path("addresses.txt").read_text(encoding="utf-8").splitlines():
    raw = raw.strip()
    if not raw:
        continue
    try:
        address = ipaddress.ip_address(raw)
    except ValueError:
        counts["invalid"] += 1
        continue
    counts[f"v{address.version} {'private' if address.is_private else 'public'}"] += 1

for key, value in sorted(counts.items()):
    print(key, value)
```

`Counter` tallies categories. `ip_address` parses without a prefix. `ValueError` catches malformed input. Expected output is a small frequency table. The limit is that the script does not check current registry status.

## Advanced Topics

Automation should record the exact address string, the parser version and the timestamp. IPv6 text has multiple valid forms, so normalize addresses with `ipaddress` before deduplication. Store both the original and normalized forms.

Multi-source workflows combine address format with routing and ownership. A global unicast address in the same prefix as a certificate hostname strengthens a hosting assessment. An address in a documentation range in a public report is a clear error by the report author. These checks improve the quality of a report.

Operational security is modest. Address analysis is usually passive. DNS queries and registry queries go to third parties. Keep query volumes low and use a research network.

Enterprise self-audit uses address classification to check public documentation. An organization can scan its own published material for real internal addresses that should not be public, and for documentation ranges used correctly. This is a privacy control, not an attack.

## Limitations and Common Mistakes

A frequent mistake is treating any public address as a stable identity. Addresses are reassigned, shared and masked by proxies. A second mistake is assuming that a private address in a leak reveals a home network. Private addresses are reused in billions of networks. A third mistake is ignoring IPv6 because it seems rare; modern clients prefer it when available. A fourth is reading TTL values as a reliable operating system fingerprint. State these limits explicitly.

## Related Notes

- [[Public-and-Private-IPs]] explains scope and routability in more detail.
- [[IP-Ownership]] covers registry records and allocation chains.
- [[Autonomous-System-Numbers]] explains routing identity.
- [[Reverse-DNS-OSINT]] shows how to query names for addresses.
- Related vault path: `01-Networking-Fundamentals/Addressing-and-Routing/`.

## Supplementary discussion

### Historical development of the address formats

IPv4 was specified in the early days of the Internet when the research community was small. A 32-bit address allowed roughly 4.3 billion interfaces, which seemed generous. The original design divided addresses into classes, with fixed block sizes. Rapid growth in the 1990s exposed the inefficiency of that design and led to classless addressing and, eventually, address exhaustion.

IPv6 work began in the 1990s with the goal of providing a practically unlimited address space and a cleaner packet format. The 128-bit design was chosen to support deep hierarchies of allocation and to allow stateless address configuration. Adoption has been gradual. Many networks run both protocols, and DNS records commonly contain both A and AAAA answers.

For an analyst, this history explains why both formats coexist and why the data sources differ. An IPv4 lookup may return a registry record with a long allocation history. An IPv6 lookup may involve a prefix that was assigned recently or through a different regional policy.

### Special purpose ranges in detail

The Internet Assigned Numbers Authority maintains registries of special purpose address blocks. Analysts should know the categories. Private ranges are defined in RFC 1918 and are reused everywhere. Loopback refers to the local host. Link-local addresses work only on a single network segment. Carrier-grade NAT addresses are defined in RFC 6598. Documentation ranges in RFC 5737 are reserved for examples. Benchmarking ranges are reserved for measurement. Multicast ranges serve group delivery.

IPv6 has parallel categories. Unique local addresses use fc00::/7. Link-local uses fe80::/10. The documentation range is 2001:db8::/32. Multicast uses ff00::/8. The global unicast range begins with 2000::/3. Recognizing these patterns prevents an analyst from treating an example address as a live host.

### Decision criteria for classification

| Question | Method | Confidence |
|---|---|---|
| Is the format valid | Parse with a standard library | High |
| Is the address private | Compare with reserved ranges | High for definition |
| Who holds the prefix | Registry query | High for record |
| Which AS announces it | Routing query | Medium, view dependent |
| Where is it located | Geolocation database | Low to medium |
| Which host uses it | Reverse DNS | Low, often shared |

The table ends with the weakest claims. The further an analyst moves from format and registry facts, the more carefully the result must be labelled.

### Worked case

An analyst receives three addresses from a public report. The first is 10.4.5.6, the second is 203.0.113.9 and the third is a global unicast address from a cloud prefix. Parsing shows that all three are syntactically valid. Classification shows that the first is private, the second is documentation-only and the third is public.

The analyst stops work on the first two. A private address cannot be located on the public Internet. A documentation address is an example. The third address proceeds to registry and routing queries. The registry names a cloud provider and the origin AS matches. The analyst records a hosting assessment with medium confidence and explicitly notes that the first two addresses were excluded.

### Defensive perspective

Organizations should use documentation ranges in public examples and internal documentation where possible. Publishing real internal ranges reveals network design. A self-audit can scan public documentation for addresses that should not be there and replace them with reserved ranges.

Security teams should also track IPv6. A network that monitors only IPv4 has a blind spot. Address policies, logging and access controls must cover both families.

## Glossary
- Octet: One of four decimal parts of an IPv4 address, representing eight bits.
- Prefix: The network portion of an address written with a length such as /24.
- CIDR: Classless Inter-Domain Routing, the notation that replaced address classes.
- Loopback: A range that refers to the local host.
- Unique local address: An IPv6 range roughly equivalent to private IPv4 space.
- Anycast: An address announced from several locations with routing to the nearest.
- Privacy extension: An IPv6 feature that creates temporary changing addresses.
- IANA: The Internet Assigned Numbers Authority, manager of global address pools.

## Review questions
1. How do the two address formats differ?

   Answer: IPv4 uses 32 bits in dotted decimal, IPv6 uses 128 bits in hexadecimal groups.
2. Why are documentation ranges useful?

   Answer: They are reserved for examples and safe in labs.
3. Can an address identify a device owner?

   Answer: No. It identifies a network interface at a time.

## References

- [RFC 4291 — IP Version 6 Addressing Architecture](https://www.rfc-editor.org/rfc/rfc4291) — IETF. Accessed 2026-11-27.
- [RFC 5952 — A Recommendation for IPv6 Address Text Representation](https://www.rfc-editor.org/rfc/rfc5952) — IETF. Accessed 2026-11-27.
- [RFC 5737 — IPv4 Address Blocks Reserved for Documentation](https://www.rfc-editor.org/rfc/rfc5737) — IETF. Accessed 2026-11-27.
- [RFC 4193 — Unique Local IPv6 Unicast Addresses](https://www.rfc-editor.org/rfc/rfc4193) — IETF. Accessed 2026-11-27.
- [IANA IPv4 Address Space Registry](https://www.iana.org/assignments/ipv4-address-space/) — IANA. Accessed 2026-11-27.
- [IANA IPv6 Global Unicast Address Assignments](https://www.iana.org/assignments/ipv6-address-space/) — IANA. Accessed 2026-11-27.
- [Python documentation — ipaddress](https://docs.python.org/3/library/ipaddress.html) — Python Software Foundation. Accessed 2026-11-27.
- [RFC 4941 — Privacy Extensions for Stateless Address Autoconfiguration in IPv6](https://www.rfc-editor.org/rfc/rfc4941) — IETF. Accessed 2026-11-27.
