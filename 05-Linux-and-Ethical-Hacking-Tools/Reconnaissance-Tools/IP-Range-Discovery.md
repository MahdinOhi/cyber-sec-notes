---
title: IP Range Discovery
aliases:
  - Network Range Discovery
  - CIDR Discovery
tags:
  - reconnaissance
  - osint
  - ip
  - networking
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# IP Range Discovery

> [!info]+ Key idea
>
> IP range discovery turns a domain, an organisation name, or a single IP address into the network blocks that belong to that organisation. It answers "what address space should I care about?" before any active scanning begins, and it relies mostly on public registration and routing data.

## Overview

Before scanning a target, an assessor needs to know which IP addresses are in scope. A domain name may resolve to a handful of addresses, but the organisation may own much larger blocks registered under different names, subsidiaries, or regional registries. IP range discovery collects those blocks from public sources and expresses them as CIDR (Classless Inter-Domain Routing) prefixes such as `203.0.113.0/24`.

> [!warning]+ Authorized scope
>
> Discovery is only the first step. Treat every range as "candidate infrastructure" until the engagement scope says otherwise. Scanning an address that merely appears in the same registry record as the target can easily cross into systems you do not own. All examples below use documentation ranges (`192.0.2.0/24`, `198.51.100.0/24`, `203.0.113.0/24`) or a local lab.

## Prerequisites

- Familiarity with IPv4 addressing, subnet masks and CIDR notation (see `01-Networking-Fundamentals/Addressing-and-Routing/CIDR-Notation.md`).
- Understanding of DNS records (`A`, `AAAA`, `NS`, `MX`) and autonomous system numbers (ASNs).
- Basic shell and Python skills.

## Fundamental concepts

### Sources of range information

1. **DNS A and AAAA records** for the target domain and its subdomains give individual host addresses.
2. **WHOIS / RDAP records** for those addresses give the registered network block and the organisation that holds it (see `Reconnaissance-Tools/Whois/`).
3. **ASN registration data** links an organisation to the prefixes it announces in BGP (Border Gateway Protocol, the routing protocol of the internet).
4. **Regional Internet Registry (RIR) databases** — ARIN, RIPE NCC, APNIC, LACNIC, AFRINIC — publish allocation and assignment data.
5. **Certificate Transparency logs** and public asset inventories sometimes contain addresses or network names not found in DNS.

### IPv4 versus IPv6 ranges

IPv4 range discovery usually produces prefixes between `/16` and `/24` for an organisation. IPv6 allocations are commonly `/32`, `/40` or `/48` for end sites and `/32` or shorter for providers. A `/48` contains 2^80 addresses, so brute-force host discovery is meaningless. IPv6 reconnaissance instead relies on DNS records, certificate data, and known address patterns.

## Technical background

### Turning a hostname into a block

The workflow is iterative:

1. Resolve the domain to one or more addresses.
2. Query the registry for the address to obtain the enclosing prefix and the organisation.
3. Search the organisation name and related ASN identifiers for other prefixes.
4. Deduplicate and merge adjacent prefixes where possible.
5. Compare the result with the authorized scope and discard out-of-scope networks.

### ASN-to-prefix mapping

An ASN is a 16- or 32-bit number assigned by a registry. Route announcements and registry records associate ASNs with prefixes. Given an ASN from a WHOIS record, an analyst can retrieve the advertised prefixes and add them to the candidate list. This is powerful and dangerous: a single ASN may cover infrastructure shared with customers or partner organisations.

## Command-line usage

DNS resolution with `dig`:

```bash
# Query A records for a documentation-only name
dig +short A example.com

# Query AAAA records
dig +short AAAA example.com

# Reverse lookup for a single address in a lab range
dig +short -x 192.168.56.10
```

- `+short` prints only the answer section.
- `A` requests IPv4 addresses; `AAAA` requests IPv6 addresses.
- `-x` performs a reverse (PTR) lookup.

Expected output is a list of addresses or an empty answer when no record exists. A `;; communications error` line means the resolver could not be reached, not that the domain has no records.

WHOIS for an address:

```bash
whois 192.0.2.10
```

The output varies by registry but normally includes `NetRange`, `CIDR`, `OriginAS`, `Organization`, and contact details. Registrant privacy rules often hide personal data; network and ASN data usually remain visible.

Using `ipcalc` to reason about a block:

```bash
ipcalc 192.0.2.0/24
```

This prints the network address, broadcast address, netmask, usable host range, and the number of addresses. It is useful for verifying that a discovered prefix contains the original address and for splitting a large block into scan-sized chunks.

## Python automation

The following script resolves a set of domains, queries RDAP (Registration Data Access Protocol, the modern replacement for WHOIS) for each unique address, and prints the network names and CIDR blocks found. It uses only the standard library.

```python
#!/usr/bin/env python3
"""Resolve domains and query RDAP for the enclosing network blocks."""
import json
import socket
import urllib.error
import urllib.request

RDAP_IPV4 = "https://rdap.arin.net/registry/ip/{}"


def resolve(host):
    """Return unique IPv4 addresses for host."""
    try:
        infos = socket.getaddrinfo(host, None, socket.AF_INET)
    except socket.gaierror as exc:
        print(f"[!] resolution failed for {host}: {exc}")
        return []
    return sorted({info[4][0] for info in infos})


def rdap(ip):
    """Fetch RDAP data for an IP and extract network information."""
    try:
        with urllib.request.urlopen(RDAP_IPV4.format(ip), timeout=10) as response:
            data = json.load(response)
    except (urllib.error.URLError, ValueError) as exc:
        print(f"[!] RDAP failed for {ip}: {exc}")
        return None
    names = [n.get("vcardArray", [None, []])[1] for n in data.get("entities", [])]
    cidr = data.get("cidr")
    start = data.get("startAddress")
    end = data.get("endAddress")
    return {"ip": ip, "cidr": cidr, "start": start, "end": end, "entities": len(names)}


def main():
    domains = ["example.com", "example.net"]
    addresses = set()
    for domain in domains:
        addresses.update(resolve(domain))
    for address in sorted(addresses):
        result = rdap(address)
        if result:
            print(result)


if __name__ == "__main__":
    main()
```

- `socket.getaddrinfo` with `AF_INET` restricts the query to IPv4.
- `urllib.request.urlopen` performs an HTTPS GET against the ARIN RDAP endpoint; other registries need different base URLs or the IANA bootstrap file.
- `cidr`, `startAddress` and `endAddress` are standard RDAP network object members (RFC 9083, STD 95).
- The `entities` list is counted rather than printed because entity structures are nested vCard arrays.

Dependencies: Python 3.11+ standard library only. Run with `python3 ip_range_discovery.py`. Network access to the registry is required; in an offline lab the script will print RDAP errors, which is expected and should not be interpreted as "no data".

## Practical examples

Example 1 — manual chain for a lab domain:

```bash
dig +short A lab.example          # 192.168.56.10
whois 192.168.56.10                # private space: no public registration
```

Private addresses (RFC 1918) have no public registration record. The correct conclusion is "this is lab infrastructure", not "the registry is broken".

Example 2 — documentation range:

```bash
ipcalc 203.0.113.0/24
```

The `203.0.113.0/24` block is reserved for documentation (RFC 5737). It is safe to use in examples and must never be treated as a real target.

## Security analysis

Range discovery itself is passive and low risk, but it changes what happens next. A broader range means more traffic in the scanning phase, more log volume, and a greater chance of touching shared infrastructure. Defenders can observe the follow-up DNS and RDAP queries, though they are indistinguishable from normal research at low volume.

Common mistakes:

- Assuming one ASN equals one organisation. Large providers and cloud platforms announce ranges used by many customers.
- Treating a registry's organisation string as proof of ownership. Subsidiaries and historical records are common.
- Scanning a whole `/16` because it appears in a WHOIS record. Registry blocks are often far larger than the systems actually operated by the registered party.
- Forgetting IPv6. An organisation can have a large IPv6 presence that DNS reveals even when IPv4 ranges look small.

## Detection and defence

Organisations can reduce unwanted discovery by keeping registration data accurate, monitoring certificate transparency logs for unexpected certificates, and maintaining a documented external attack surface inventory so that unknown ranges are noticed quickly. Defensively, the value of this exercise is knowing what an attacker can learn without sending a single packet to your systems.

## Advanced topics

At scale, discovery pipelines combine RDAP bootstrap data, ASN announcements, DNS zone data, and certificate transparency feeds into a graph of relationships between domains, certificates, addresses, and organisations. Tools such as Amass (see `Reconnaissance-Tools/Amass/`) implement parts of this correlation. The output is ranked by confidence, because a name appearing in one source is weaker evidence than the same relationship appearing in three independent sources.

## Summary

IP range discovery converts names into candidate network blocks using DNS, WHOIS/RDAP, ASN data, and registry records. It is passive, but it defines the scope of every later active step. Validate every discovered range against the engagement scope, be careful with shared provider address space, and treat IPv6 as a first-class target.

## Knowledge check

1. Why is an ASN-to-prefix lookup potentially dangerous for scoping?
2. What does a `CIDR` field in an RDAP network object tell you?
3. Why is brute-force host discovery impractical on a typical IPv6 allocation?

## Related notes

- `Reconnaissance-Tools/ASN-Discovery.md`
- `Reconnaissance-Tools/Whois/RDAP.md`
- `Reconnaissance-Tools/Subdomain-Enumeration.md`
- `01-Networking-Fundamentals/Addressing-and-Routing/CIDR-Notation.md`

## References

- [RFC 9083: JSON Over HTTP Generic Registration Data Access Protocol (RDAP) Response](https://www.rfc-editor.org/rfc/rfc9083) — IETF, 2022. Accessed 2026-11-25.
- [RFC 7484: Finding the Authoritative Registration Data (RDAP) Service](https://www.rfc-editor.org/rfc/rfc7484) — IETF, 2015. Accessed 2026-11-25.
- [RFC 5737: IPv4 Address Blocks Reserved for Documentation](https://www.rfc-editor.org/rfc/rfc5737) — IETF, 2010. Accessed 2026-11-25.
- [IANA IPv4 Address Space Registry](https://www.iana.org/assignments/ipv4-address-space/ipv4-address-space.xhtml) — IANA, current. Accessed 2026-11-25.
- [Nmap Reference Guide: Host Discovery](https://nmap.org/book/man-host-discovery.html) — Nmap Project, current. Accessed 2026-11-25.
