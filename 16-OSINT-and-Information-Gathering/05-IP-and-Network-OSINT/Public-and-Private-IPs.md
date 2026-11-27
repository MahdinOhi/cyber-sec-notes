---
title: Public and Private IPs
aliases:
  - Public vs Private Addresses
  - Routable and Non-Routable Addresses
tags:
  - osint
  - networking
  - addressing
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Public and Private IPs

> [!info]+ Key idea
>
> A public IP address is globally routable on the Internet. A private IP address is valid only inside a local network and is reused in millions of networks. An analyst must never treat a private address as a unique public identity.

Network address translation, or NAT, lets many devices share one public address. Inside the local network, each device uses a private address. This design slowed IPv4 exhaustion and became the default in homes and offices. For OSINT, the distinction is critical. A private address in a log or a document cannot identify a specific household or device. This note explains the reserved ranges, the translation mechanism and the analytic consequences. It connects to [[IPv4-and-IPv6-OSINT]], [[IP-Ownership]] and [[Geolocation-Limitations]].

## Fundamentals

A public address is assigned from a globally unique pool. The Internet Assigned Numbers Authority, or IANA, allocates blocks to regional Internet registries, which allocate smaller blocks to network operators. Only one organisation can use a given public prefix at a time. A router on the public Internet can deliver a packet to that prefix.

A private address comes from ranges reserved for local use. The Internet Engineering Task Force defined these ranges in RFC 1918. Routers on the public Internet drop packets addressed to them. Any organisation may use the same private ranges internally without coordination.

The IPv4 private ranges are `10.0.0.0/8`, `172.16.0.0/12` and `192.168.0.0/16`. The first contains over 16 million addresses. The second spans `172.16.0.0` through `172.31.255.255`. The third contains 65,536 addresses and is common in home routers. Other special ranges include loopback `127.0.0.0/8`, link-local `169.254.0.0/16`, carrier-grade NAT `100.64.0.0/10` and the documentation blocks defined in RFC 5737.

IPv6 has unique local addresses in `fc00::/7` and link-local addresses in `fe80::/10`. These serve similar purposes. IPv6 global unicast addresses beginning with `2000::/3` are the public equivalents.

Why does this matter? An analyst who sees `192.168.1.10` in a leaked document has learned almost nothing about location or identity. That address appears in countless homes. An analyst who sees a public address can query ownership data, but even then the address identifies a network, not a person. Recognising the difference prevents serious reporting errors.

Terminology. Routable means a router will forward a packet toward the destination. Network address translation rewrites source addresses as packets leave a local network. Port address translation, a common form of NAT, also rewrites port numbers so many devices can share one address. An inside address is the private address on the local network. An outside address is the public address seen by the Internet.

## Technical Internals

NAT operates at the boundary between a local network and the Internet. A device sends a packet with a private source address. The NAT device records the internal address and port, replaces the source with its public address and a chosen port, and forwards the packet. Return traffic arrives at the public address and port. The NAT device consults its translation table and forwards the packet to the original device.

This mechanism has consequences for OSINT. A public log records the NAT device's address, not the internal device. Many people can appear under one address. A single person can appear under several addresses if they move between networks. Mapping an address to an individual is therefore unreliable.

Carrier-grade NAT adds another layer. Internet service providers use `100.64.0.0/10` addresses inside their own networks and translate again at the provider edge. A customer may never have a unique public address. This is defined in RFC 6598. It makes attribution from an address even weaker.

Split-horizon DNS is related. A private network may return private addresses for internal names while the public zone returns public addresses. An analyst reading only the public answer sees a different view from an employee. Both views are correct in their context.

The following diagram shows a typical home network boundary.

```mermaid
flowchart TD
  A["Laptop 192.168.1.20"] --> B["Home router with NAT"]
  C["Phone 192.168.1.21"] --> B
  B --> D["Public address 198.51.100.7"]
  D --> E["Internet service"]
  E --> F["Remote log records 198.51.100.7"]
```

The diagram shows why a remote log cannot distinguish the laptop from the phone. Both appear as the same public address.

Documentation ranges deserve special attention. RFC 5737 reserves `192.0.2.0/24`, `198.51.100.0/24` and `203.0.113.0/24` for examples. RFC 5398 reserves an autonomous system number range for documentation. These addresses never route on the public Internet. They are safe to use in examples and labs.

Python can classify addresses using the standard library:

```python
import ipaddress

samples = ["10.1.2.3", "172.20.5.6", "192.168.0.1", "8.8.8.8", "169.254.1.1"]
for text in samples:
    address = ipaddress.ip_address(text)
    print(text, "private" if address.is_private else "public",
          "link_local" if address.is_link_local else "")
```

`is_private` reflects the standard reserved ranges. `is_link_local` identifies addresses used only on one segment. Expected output is one line per sample. The limit is that the module does not reflect every special-purpose range; consult the IANA registry for authoritative classification.

## Verification and Analysis

Classify first, then research. Observed fact: a document contained the string `10.0.0.5`. Source claim: a report describes that address as a server. Corroborated finding: two public sources agree on a public address. Analytical assessment: the address belongs to a cloud provider. Unverified assumption: the address belongs to a named person. Avoid the last one.

Common false positives include treating a private address as a geolocation clue, assuming that a public address is dedicated to one customer, and reading a documentation range as a live host. Another error is assuming that NAT always exists; many IPv6 deployments use globally unique addresses per device.

Corroboration uses registry data from [[IP-Ownership]], routing data from [[Autonomous-System-Numbers]], reverse names from [[Reverse-DNS-OSINT]] and reputation from [[IP-Reputation]]. Multiple sources improve the assessment but never convert an address into a person.

Ethical boundaries are strict. Do not attempt to identify a household from a private address. Do not combine an address with public social data to locate people. Use owned or authorized networks for practical exercises. Respect the privacy rules in the OSINT style guide.

## Practical Implementation

Inspect local addresses on a lab machine:

```bash
ip -brief address show
```

The command lists interfaces. Loopback and private addresses are expected. Do not run it on a system you do not control.

Check whether an address is in a documentation range with a registry query:

```bash
whois -h whois.iana.org 192.0.2.1
```

IANA publishes special-purpose registries. Expected output identifies the reservation. Common errors include a timeout and a referral to another server.

Query a public address record for an owned domain:

```bash
dig example.test A +short
```

The answer is a public address. Compare it with local private addresses to see the boundary clearly.

A short script reads a saved list and separates private from public addresses:

```python
import ipaddress
from pathlib import Path

for raw in Path("addresses.txt").read_text(encoding="utf-8").splitlines():
    text = raw.strip()
    if not text:
        continue
    try:
        address = ipaddress.ip_address(text)
    except ValueError:
        print("invalid", text)
        continue
    print("private" if address.is_private else "public", text)
```

The script performs no network access. Expected output is one classified line per address. Common errors include trailing whitespace and CIDR suffix in an address-only list. The limit is that special ranges need manual review.

## Advanced Topics

Automation should keep the original address string and a normalized form. Store the classification method and the date of the registry data. Private addresses should be flagged so they never enter geolocation or reputation workflows.

Multi-source workflows compare NAT behaviour with connection records in a lab. A controlled experiment can show that several internal devices produce one public address in an external log. This is a teaching exercise, not a surveillance method.

Operational security follows the usual rule. Address analysis is passive. Registry queries go to third parties. Keep volumes low and use a research network.

Enterprise self-audit checks published material for private addresses. Documentation, screenshots and public configuration samples often leak internal ranges. The leak is not a direct compromise, but it can reveal network design. Replace real ranges with documentation ranges.

## Limitations and Common Mistakes

A private address is not unique. A public address is not a person. NAT can change the apparent source between requests. Carrier-grade NAT adds another translation. IPv6 privacy addresses change over time. These five facts should appear in any report that uses address evidence.

## Related Notes

- [[IPv4-and-IPv6-OSINT]] covers address formats and special ranges.
- [[IP-Geolocation]] explains why location inference is approximate.
- [[Geolocation-Limitations]] develops the privacy argument.
- [[Network-Ownership]] combines address and routing evidence.
- Related vault path: `01-Networking-Fundamentals/Addressing-and-Routing/`.

## Supplementary discussion

### How translation changes evidence

Network address translation creates a mismatch between what a local device sends and what a remote service sees. The remote log records the public address of the translation device. If many devices share that address, the log cannot distinguish them. The local device keeps a private address that is reused in millions of other networks.

This mismatch is the central reason that address evidence is weak for personal attribution. An analyst can sometimes identify the network operator of a public address. The analyst cannot identify the device behind it without internal records that are not public.

### Special ranges compared

| Range | Scope | Routable publicly | OSINT meaning |
|---|---|---|---|
| 10.0.0.0/8 | Private | No | Reused internally |
| 172.16.0.0/12 | Private | No | Reused internally |
| 192.168.0.0/16 | Private | No | Common home range |
| 100.64.0.0/10 | Carrier NAT | No | Provider internal |
| 127.0.0.0/8 | Loopback | No | Local host only |
| 169.254.0.0/16 | Link-local | No | Single segment |
| 192.0.2.0/24 | Documentation | No | Example only |

### Worked case

An analyst reviews a public incident report that lists an address as the source of activity. The address is 192.168.50.12. Classification shows it is private. The analyst records that the value cannot be a public source address on the Internet. Possible explanations include an internal report, a redacted value or an error by the report author.

The analyst does not attempt to locate a network for that address. Instead the report is checked for a public address elsewhere. A second address in the same report is public and proceeds to registry lookup. The finding states that one listed value is private and was excluded. This is a useful contribution because it improves the quality of public reporting.

### Defensive perspective

A public report should never present a private address as an Internet source. Reviewers can catch this before publication. Organizations should also replace real internal ranges with documentation ranges in public samples, screenshots and tutorials.

For defenders, logs that record only translated addresses have limited attribution value. Internal logs that include both the private and public sides of a connection are more useful. Retention and privacy policy govern what may be kept.

## Glossary
- Private address: An address valid only inside a local network.
- Public address: A globally routable address assigned from a unique pool.
- NAT: Network address translation, which rewrites addresses at a network boundary.
- PAT: Port address translation, which also rewrites port numbers.
- Inside address: The private address used on a local network.
- Outside address: The public address seen by the Internet.
- Carrier grade NAT: Provider level translation using the 100.64.0.0/10 range.
- Documentation range: An address block reserved for examples.

## Review questions
1. Why is a private address not a unique identity?

   Answer: Private ranges are reused in millions of networks.
2. What does NAT hide from a remote log?

   Answer: The internal device address and port.
3. What is carrier grade NAT?

   Answer: Provider level translation using a reserved shared range.

## References

- [RFC 1918 — Address Allocation for Private Internets](https://www.rfc-editor.org/rfc/rfc1918) — IETF. Accessed 2026-11-27.
- [RFC 6598 — IANA-Reserved IPv4 Prefix for Shared Address Space](https://www.rfc-editor.org/rfc/rfc6598) — IETF. Accessed 2026-11-27.
- [RFC 5737 — IPv4 Address Blocks Reserved for Documentation](https://www.rfc-editor.org/rfc/rfc5737) — IETF. Accessed 2026-11-27.
- [RFC 4193 — Unique Local IPv6 Unicast Addresses](https://www.rfc-editor.org/rfc/rfc4193) — IETF. Accessed 2026-11-27.
- [IANA Special-Purpose Address Registry](https://www.iana.org/assignments/iana-ipv4-special-registry/) — IANA. Accessed 2026-11-27.
- [Python documentation — ipaddress](https://docs.python.org/3/library/ipaddress.html) — Python Software Foundation. Accessed 2026-11-27.
