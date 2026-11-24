---
title: ASN Discovery
aliases:
  - ASN Discovery
  - Autonomous System Research
tags:
  - reconnaissance
  - bgp
  - networking
  - linux
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# ASN Discovery

> [!info]+ Key idea
>
> An autonomous system number identifies a network that makes its own routing decisions on the internet. Discovering the autonomous systems associated with an organization reveals which address ranges it controls and where its traffic is handled.

> [!warning]+ Authorized use only
>
> Research only lab-owned or explicitly authorized networks. Examples use the private range `192.168.56.0/24`, which has no public autonomous system. Do not probe systems discovered through routing data outside a written scope.

## Introduction

The internet is built from many separately managed networks. Each of these networks is an autonomous system, a collection of IP prefixes under a single routing policy. Every autonomous system has a number, called an autonomous system number or ASN. Border Gateway Protocol, usually shortened to BGP, is the protocol that exchanges reachability information between them.

ASN discovery is the process of finding which autonomous systems belong to an organisation and which address ranges they announce. This is useful in reconnaissance because it gives a more complete picture of network ownership than DNS alone. A company may register several domains that all resolve into address ranges it controls, and those ranges are grouped under one or more autonomous systems.

For a defender, knowing your own autonomous systems and prefixes is a prerequisite for detecting route leaks and hijacks. For a tester, the information defines a boundary: it helps decide which addresses are genuinely part of the target and which belong to providers.

## Background: Autonomous Systems and BGP

An autonomous system is defined by a common routing policy. A large organisation may run one or several. An internet service provider runs at least one and often many. Each system is identified by a number assigned by a regional registry.

BGP is the routing protocol used between autonomous systems. Each system announces the prefixes it can reach, and neighbouring systems select paths based on policies and attributes. A route announcement is a statement of reachability, not proof of ownership, but it is the best public evidence available about which network is responsible for a prefix.

> [!note]+ Public versus private ranges
>
> The range `192.168.56.0/24` is private and is never announced in public BGP. It is used throughout this domain for labs. To study real BGP data safely, use prepared data files or a lab routing simulator rather than probing live networks.

## What ASN Discovery Reveals

A successful ASN discovery exercise produces several kinds of information.

- The autonomous system numbers associated with an organisation name.
- The prefixes announced by each autonomous system.
- The upstream providers and peers visible in route paths.
- The registry records that describe who holds the number and prefixes.
- Relationships between autonomous systems, inferred from announcements.

Each item should carry its source and observation time. Routing changes more slowly than DNS but faster than registration data, and a stale route view can mislead a later scan.

## Sources of ASN Information

Several public sources provide routing and registration data. The choice depends on the question.

- Regional internet registry databases, which record who holds an autonomous system number and which prefixes are allocated.
- Looking glass servers, which show the routing table from a particular network's viewpoint.
- Public route data services, which aggregate announcements from many vantage points.
- BGP-related data sets published by research and infrastructure organisations.
- Prepared lab captures, which are the safest source for learning.

WHOIS and RDAP can also be used for autonomous system numbers and prefixes, since registries expose those objects. The method described in [[WHOIS-Fundamentals-Method]] applies directly.

## The Discovery Workflow

Discovery moves from an organisation name to numbers, then to prefixes, and finally to a validated inventory.

```mermaid
flowchart TD
    A["Organization name"] --> B["Registry search for ASNs"]
    B --> C["Lookup prefix announcements"]
    C --> D["Identify upstreams and peers"]
    D --> E["Correlate with DNS addresses"]
    E --> F["Store scope evidence"]
    F --> G["Flag third-party ranges"]
```

Correlation with DNS is an important step. An address returned by a DNS query can be matched to a prefix to determine which autonomous system announces it. If the system belongs to a cloud provider rather than the target organisation, the scope decision becomes clear.

## Practical: Registry and RDAP Queries

The following commands use public registry interfaces that do not contact the target network. They are safe read-only lookups. The placeholders must be replaced with the endpoints documented by the relevant registry.

```bash
# Query registry WHOIS for an autonomous system number in a lab data set
whois AS64512 | tee ~/recon-lab/outputs/asn-whois.txt

# Query RDAP for the same number using a registry endpoint
curl -s 'https://rdap.example-registry.test/autnum/64512' \
  | python3 -m json.tool

# Query RDAP for a prefix, again using a documented endpoint
curl -s 'https://rdap.example-registry.test/ip/192.168.56.0/24' \
  | python3 -m json.tool
```

AS64512 is an autonomous system number from the private-use range reserved for documentation and internal experiments. It is not announced publicly, so real registry queries will return no matching object. That makes it a safe teaching example. For an authorized exercise with real infrastructure, use the numbers documented in your scope statement and the registry that allocated them.

Expected output in the lab is a negative or not-found response, which is correct. The point of the exercise is to learn the query form and the data structure, not to obtain live routing data.

## Working With Prepared Route Data

A safer way to study routing is to use a prepared text file. The script below parses a simplified route listing and reports prefixes associated with a given autonomous system. The format is illustrative and clearly labelled as such.

```text
# Illustrative prepared route data, not live BGP output
192.168.56.0/24 64512
192.168.57.0/24 64512
10.10.0.0/16 64513
```

```python
from collections import defaultdict
from pathlib import Path

path = Path.home() / "recon-lab" / "outputs" / "routes.txt"
by_asn = defaultdict(list)

for line in path.read_text().splitlines():
    text = line.strip()
    if not text or text.startswith("#"):
        continue
    parts = text.split()
    if len(parts) == 2:
        prefix, asn = parts
        by_asn[asn].append(prefix)

for asn in sorted(by_asn):
    print(f"AS{asn}: {', '.join(sorted(by_asn[asn]))}")
```

The script uses only standard-library modules. It skips comments and blank lines, then groups prefixes by autonomous system number. Expected output is one line per number with the associated prefixes. This is an educational reimplementation of a route lookup, not a replacement for a real route data service.

## Correlating DNS Addresses With Prefixes

The most practical use of ASN data in reconnaissance is deciding whether a discovered address belongs to the target. The script below loads addresses from a DNS inventory and checks whether they fall inside prefixes from the prepared route data.

```python
import ipaddress
from pathlib import Path

base = Path.home() / "recon-lab" / "outputs"
routes = []
for line in (base / "routes.txt").read_text().splitlines():
    parts = line.strip().split()
    if len(parts) == 2 and not parts[0].startswith("#"):
        routes.append((ipaddress.ip_network(parts[0]), parts[1]))

addresses = []
for line in (base / "confirmed.txt").read_text().splitlines():
    if "\t" in line:
        addresses.append(line.split("\t")[1].strip())

for address_text in addresses:
    address = ipaddress.ip_address(address_text)
    matches = [asn for network, asn in routes if address in network]
    print(f"{address_text}: {', '.join(matches) if matches else 'no lab prefix'}")
```

`ipaddress` is part of the Python standard library and handles both IPv4 and IPv6 values. `ip_network` creates a prefix object, and the `in` operator tests membership. The result labels each address with the autonomous system from the prepared data. In the lab every address should fall inside a private prefix; a public address would indicate that the DNS inventory is outside the intended scope.

## Autonomous System Number Ranges

Autonomous system numbers are 32-bit values in current practice. The original 16-bit range was expanded so that the supply would not run out. Certain blocks are reserved for special purposes, and recognising them prevents misinterpretation.

Numbers from 64512 to 65534 are reserved for private use. They are used inside organisations and in labs and are never announced publicly. Another small block is reserved for documentation, which is why examples in this note use AS64512. Numbers in the public range are assigned by regional registries and appear in the global routing table when the holder announces prefixes.

> [!important]+ Private numbers in a public lookup
>
> If a registry query for a private-use number returns no result, that is expected. Treat it as confirmation that the number is not publicly registered, not as evidence that the number is invalid.

A related concept is the route origin authorisation, a signed object that states which autonomous system is permitted to originate a prefix. It is part of the resource public key infrastructure and helps detect route hijacks. It does not replace ASN discovery but adds a trust signal when available.

## Practical Lab: A Simulated Routing View

The safest way to learn ASN analysis is to build a small simulated routing table in a file. The example below extends the prepared data with origin information and a simple path, then reports which prefixes are originated by each system.

```text
# Illustrative simulated routing entries
prefix,origin,path
192.168.56.0/24,64512,64512
192.168.57.0/24,64512,64512
10.10.0.0/16,64513,64513 64512
```

```python
import csv
from pathlib import Path

path = Path.home() / "recon-lab" / "outputs" / "routing-view.csv"
with path.open(newline="") as handle:
    rows = list(csv.DictReader(line for line in handle if not line.startswith("#")))

for origin in sorted({row["origin"] for row in rows}):
    prefixes = [row["prefix"] for row in rows if row["origin"] == origin]
    print(f"AS{origin} originates: {', '.join(prefixes)}")
```

The `csv` module handles comma-separated values from the standard library. The generator expression filters comment lines before the reader sees them. Each row has a prefix, an origin autonomous system, and a path. The output groups prefixes by origin, which is the core operation in ASN discovery.

This is an educational reimplementation and not a BGP parser. A real routing table contains thousands of attributes and requires a dedicated tool or data service. State that clearly in any report so that the evidence is not mistaken for live routing data.

## Security Analysis

From an attacker's perspective, autonomous system data reveals the size and shape of a target's network holdings. A range that is announced but absent from DNS may still host reachable services. A prefix belonging to a provider indicates shared infrastructure and a potential scope boundary.

From a defender's perspective, the same data supports several controls. Monitoring your own prefixes for unexpected announcements detects route hijacks. Tracking which autonomous systems originate your prefixes reveals accidental leaks. Maintaining an accurate list of authorised prefixes makes incident response faster.

Detection of adversarial ASN research is difficult because it uses public data. The later active scanning of discovered ranges is more visible and is covered in [[Active-Reconnaissance-Linux]].

## Legal and Operational Risks

Looking up registration and routing data is generally harmless. The risk arises when the data is used to expand a scan beyond the agreed scope. A prefix announced by an organisation may include addresses used by customers or providers, particularly in shared hosting. Always confirm that a specific address is in scope before probing it.

Another risk is relying on routing data as proof of ownership. A route announcement is a claim made by a network operator. It can be mistaken, temporary, or malicious. Corroborate with registry records and DNS observations before treating a prefix as owned by the target.

## Integrating ASN Data Into Scope Decisions

The practical reason to discover autonomous systems during reconnaissance is to make better scope decisions. A written scope often names domains rather than address ranges. When a discovered hostname resolves to an address, matching that address to a prefix and an autonomous system tells you whether the address is likely part of the organisation's own network or a provider's infrastructure.

The decision is not automatic. A cloud provider may host an organisation's own application, so the address is in scope even though the autonomous system belongs to the provider. A shared content delivery network may host many unrelated sites, so an address there is usually out of scope unless the scope statement explicitly includes it. Record the evidence and the reasoning rather than a bare label.

A useful inventory entry therefore contains the hostname, the address, the prefix, the originating autonomous system, and a scope note. This structure is what allows a later tester to understand why a host was scanned or skipped. It also makes it possible to review the decision if the scope changes mid-engagement.

## Limitations

ASN discovery cannot reveal prefixes that are not announced publicly. Internal networks, such as the lab range used here, are invisible to public routing data. It also cannot tell whether an address inside a prefix is actually in use. Routing describes reachability at the network level, not the state of individual hosts.

The view of routing depends on the vantage point. Different looking glasses may show different paths and, in unusual cases, different origin announcements. Record which source supplied each observation.

## Common Errors

One error is assuming that an organisation name in a registry record proves operational control of every prefix registered to it. Acquisitions and shared infrastructure complicate this. A second is querying the wrong registry, which produces an empty result that looks like absence. Regional registries divide the world by geography, and the correct one depends on the resource.

A third is using private autonomous system numbers in a public lookup and treating the negative result as a finding. Numbers from the private-use range are intentionally absent from public routing.

## Advanced Considerations

At scale, ASN and prefix data is monitored continuously. A new prefix originating from an unexpected autonomous system is an alert. Automation stores route observations with timestamps and compares them over time. The pattern is described in [[Reconnaissance-Automation]].

Another advanced topic is relationship inference. By examining paths from many vantage points, it is possible to infer which systems are providers, peers, and customers. This is useful for understanding how traffic reaches a target but requires care because inference from incomplete data can be wrong.

## Recording ASN Evidence

Store each observation with the autonomous system number, the prefix, the source, and the time. A prefix seen in a registry record and a prefix seen in a route view are different kinds of evidence and should be labelled as such. A registry record states an allocation; a route view states what is currently announced. Confusing the two can lead to treating an allocated but unused prefix as live infrastructure.

## Knowledge Check

- What does an autonomous system number identify?
- Why is the range `192.168.56.0/24` absent from public routing data?
- How does correlating DNS addresses with prefixes help enforce scope?
- Why is a route announcement not proof of ownership?

## References

- [RFC 4271: Border Gateway Protocol 4](https://www.rfc-editor.org/rfc/rfc4271) — IETF, 2006. Accessed 2026-11-25.
- [RFC 1930: Guidelines for Creation, Selection, and Registration of an Autonomous System](https://www.rfc-editor.org/rfc/rfc1930) — IETF, 1996. Accessed 2026-11-25.
- [RFC 6996: Autonomous System Numbers for Documentation and Internal Use](https://www.rfc-editor.org/rfc/rfc6996) — IETF, 2013. Accessed 2026-11-25.
- [IANA Autonomous System Number Registry](https://www.iana.org/assignments/as-numbers/as-numbers.xhtml) — IANA, current. Accessed 2026-11-25.
- [RFC 3912: WHOIS Protocol Specification](https://www.rfc-editor.org/rfc/rfc3912) — IETF, 2004. Accessed 2026-11-25.
- [Nmap Reference Guide](https://nmap.org/book/man.html) — Nmap Project, current. Accessed 2026-11-25.
- [MITRE ATT&CK: Gather Victim Network Information T1590](https://attack.mitre.org/techniques/T1590/) — MITRE, current. Accessed 2026-11-25.
