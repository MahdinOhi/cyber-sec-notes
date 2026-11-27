---
title: A Records
aliases:
  - A Record
  - IPv4 Address Record
tags:
  - osint
  - dns
  - ipv4
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# A Records

> [!info]+ Key idea
>
> An A record maps a domain name to an IPv4 address. It is the most common DNS answer and the first clue to where a service is hosted, but it shows a current mapping, not a permanent owner.

This note explains the A record, how IPv4 addresses are written, and how to read address answers without overstating what they prove. All examples use documentation address ranges that cannot exist on the public internet.

## Fundamentals

### Definition

An A record is a resource record in the Domain Name System that maps a name to an Internet Protocol version 4 (IPv4) address. The letter A stands for address. The record was part of the original DNS specification in Request for Comments (RFC) 1035. It remains the most requested record type on the internet.

An IPv4 address is a 32-bit number, which means it is built from 32 binary digits. People write it as four decimal numbers separated by dots, such as `192.0.2.10`, because groups of eight bits are easier for humans to read than a long string of ones and zeros. Each number is between 0 and 255. This form is called dotted decimal notation. The four parts are called octets because each one represents eight bits. A network prefix is often written with a slash and a length, such as `192.0.2.0/24`. The length says how many bits form the network part.

### Public, private, and documentation addresses

Not every IPv4 address is routable on the public internet. RFC 1918 reserves three ranges for private use inside organisations. Those ranges are `10.0.0.0/8`, `172.16.0.0/12`, and `192.168.0.0/16`. Addresses in these ranges appear on local networks, not as public web hosts. RFC 5737 reserves `192.0.2.0/24`, `198.51.100.0/24`, and `203.0.113.0/24` for documentation. This vault uses the documentation ranges in examples.

Seeing a private address in a public A record is unusual. It can happen with split-horizon DNS, where an internal view differs from the public view. It can also happen when a configuration mistake leaks an internal value. An investigator should not treat it as proof of a vulnerability. It is a lead that needs more context.

### Reading an address and its prefix

An IPv4 address has two parts in most contexts. The network part identifies a group of addresses. The host part identifies one machine inside that group. A prefix length tells where the split occurs. In `192.0.2.0/24`, the first 24 bits are the network. The remaining eight bits allow 256 addresses, from `192.0.2.0` to `192.0.2.255`. Some of those addresses are reserved for network and broadcast use, so fewer are available for hosts.

Understanding prefixes helps an investigator read registry data. A registry may allocate a block such as `192.0.2.0/24` to one organisation. An A record inside that block is consistent with that allocation. An address outside every known block of the expected provider is a lead worth checking. It is still only a lead, because address blocks can be transferred and sub-allocated.

Dotted decimal values can be written in other forms, such as hexadecimal or a single long integer. Some old tools accept those forms. Modern DNS tools almost always display dotted decimal. When comparing addresses from different sources, convert them to the same notation first.

### Why A records matter in OSINT

An A record answers a simple question: which address does this name point to right now? That address can be looked up in a Regional Internet Registry to find the organisation that received the address block. It can be checked against public reputation sources. It can be compared with earlier observations to see whether hosting changed.

The record does not say who owns the domain. It does not say who owns the server, or even whether one machine answers for the address. An address can be reassigned, shared, or hidden behind a proxy at any time. A content delivery network can publish an address that belongs to the provider, while the domain owner controls only the configuration. An investigator who treats an A record as an ownership statement will reach the wrong conclusion.

> [!note]+ Terminology
>
> The apex is the zone name itself, such as `example.com`. A record at the apex maps the bare domain to an address. A record at `www.example.com` maps a subdomain. Both are ordinary A records.

## Technical Internals

### A record structure

In a zone file, an A record line contains the owner name, TTL, class, type, and address. A shortened line might read `www 3600 IN A 192.0.2.10`. The owner name `www` is relative to the zone. The TTL of 3600 means one hour. The class `IN` means Internet. The type `A` selects an IPv4 address. The final field is the address in dotted decimal form.

The address in the record is stored as four bytes. DNS tools convert those bytes into the dotted form for display. The answer also carries the TTL, which tells a resolver how long it may keep a copy. A short TTL is common when traffic is balanced across many machines. A long TTL is common for stable services.

### Multiple A records

A name can have several A records at once. This is legal and common. A resolver may return all of them, or it may rotate their order. Rotation is called DNS round robin. It spreads client requests across several addresses without a special load balancer. A query repeated several times may show different orderings. That does not mean the records changed. Only the order changed.

Some services use many addresses and change them frequently. A content delivery network may return an address near the user. The same name can then resolve to different addresses in different places. An investigator must record the time and the vantage point of an observation. A claim such as "the site uses address X" should become "this resolver returned address X at this time".

### Wildcards and aliases

A wildcard record has an owner name beginning with an asterisk, such as `*.example.com`. It answers for names that have no explicit record. A wildcard A record can make a guessed subdomain appear to exist. This is important in subdomain discovery, because a tool may report every guess as valid. Check whether the answer comes from a wildcard before reporting a new host.

A CNAME record can point a name to another name, which then has an A record. When a client asks for the A record of an aliased name, the resolver may return both the alias and the final address. The alias relationship is covered in [[CNAME-Records]]. An investigator should follow and record the chain instead of reporting only the final address.

### How the answer reaches a client

When a recursive resolver receives an A query, it checks its cache first. If a fresh entry exists, it answers immediately. If not, it walks the delegation path from the root to the authoritative server. The authoritative server returns all A records it holds for that name. The resolver stores them with the TTL and sends them to the client. The client's operating system may then sort or choose among them.

This path explains two observations. First, a resolver answer can be old even though the zone is correct. Second, the order of addresses in an answer is not a ranking. A client may choose the last address, the first address, or an address based on measured latency. Never infer which machine served a user from the order in a `dig` answer.

Some resolvers add synthetic answers. A service may return a special address for names that do not exist, a practice sometimes called wildcard resolution. This is another reason to confirm an address with an authoritative query before reporting that a host is live.

### DNSSEC and A records

When a zone is signed with Domain Name System Security Extensions (DNSSEC), the A record is accompanied by cryptographic signatures. A validating resolver can confirm that the answer came from the zone operator and was not altered in transit. DNSSEC does not make the address correct in a business sense. It only proves that the record was published by the zone operator. More detail appears in [[DNSSEC-OSINT]].

## Verification and Analysis

### Check the authoritative source

A normal query goes through a recursive resolver. The answer may come from cache. To check current data, query a server listed in the NS records of the zone. Use the `@` option in `dig` and add `+norecurse`. The authoritative server answers from its own zone. If its answer matches the recursive resolver, the observation is stronger. If they differ, record both, with timestamps and server names.

### Compare across resolvers

Two public resolvers in different regions may return different addresses. This is normal with traffic management. Run the same query against at least two resolvers when the address matters. Put the results in a table with columns for resolver, address, TTL, and time. Agreement raises confidence. Disagreement is a finding to explain, not an error to hide.

### Reverse lookup

A reverse Domain Name System (PTR) record can map an address back to a host name. The reverse zone is organised under `in-addr.arpa`. A reverse name may show a provider host rather than the original domain name. This is common on shared hosting and content delivery networks. A reverse name that matches the domain is useful corroboration. A reverse name that does not match is not proof of a problem. Module 5 explains reverse DNS in detail.

### A false positive from shared infrastructure

Consider a name that resolves to an address also used by thousands of unrelated sites. A reputation service reports spam from that address. A quick conclusion might say the domain is malicious. That conclusion is weak. The address may belong to a shared hosting provider, and the abuse may come from a different customer. The correct finding is narrower: the name resolved to an address that a reputation source flagged on a stated date. The source is an indicator, not proof. Corroborate with certificate names, site content, and independent reputation data before assessing intent.

A second example involves a wildcard. A tool guesses ten subdomains and all ten resolve to the same address. The tool reports ten new hosts. An authoritative query for a name that is certainly random still returns that address. The wildcard explains the result. The correct finding is that the zone uses a wildcard A record, not that ten hosts were discovered.

### Ownership and reputation checks

Once an address is observed, the next step is often to find which organisation holds the address block. Regional Internet Registries publish this data. Reputation services may report abuse history. Treat a reputation flag as an indicator, not as proof of malicious activity. Shared infrastructure and recycled addresses cause false positives. Record the source and the date of any reputation claim.

> [!warning]+ Boundary
>
> Use address lookups on domains you own or are authorised to study. Do not scan address ranges to find vulnerable systems. Do not use A record data to locate or profile private individuals. Passive registry and DNS lookups stay within the style boundaries of this vault.

## Practical Implementation

### Query with dig

The basic command asks for the A record of a name.

```bash
dig +short A example.com
```

`+short` prints only answer values. Expected output is one or more dotted decimal addresses. An empty result means the name has no A record, or the query failed. Add `A` explicitly to avoid relying on the default query type. To see TTL and flags, remove `+short`. The response header then shows status, answer count, and the server that replied.

```bash
dig @ns1.example.com example.com A +norecurse
```

This command asks a chosen server for the record without asking it to recurse. Expected output includes the answer section with a TTL. If the server refuses the query, it may not be authoritative for the zone. Check the NS records first. Use this form only on owned or authorised domains.

### Operating system resolver

Python can ask the operating system resolver through the `socket` library. This uses whatever resolver the machine is configured to use.

```python
import socket

for info in socket.getaddrinfo("example.com", 443, socket.AF_INET):
    print(info[4][0])
```

`getaddrinfo` returns connection information. The `AF_INET` filter keeps only IPv4 results. The address is stored at index four of each tuple. Expected output is one or more address strings. A `gaierror` means the name could not be resolved. This method is convenient but does not reveal TTL or the answering server. Use `dig` when evidence quality matters. Code in this note is `NOT_TESTED`; treat the described output as illustrative.

### Quick checks with host and nslookup

The `host` command prints a short answer with the record type and address. `nslookup` is the usual client on Windows. Both are useful for a first check.

```bash
host -t A example.com
```

The `-t A` flag selects the A record type. Expected output names the domain, the record type, and one or more addresses. `nslookup example.com` gives a similar result with a server header. Neither tool shows as much detail as `dig`, so use `dig` when the TTL or answering server matters.

### Query with dnspython

The following script uses `dnspython` to show TTL and address, which the operating system call does not expose. Install it in a virtual environment with `python -m pip install dnspython`.

```python
import dns.resolver

answer = dns.resolver.resolve("example.com", "A")
for record in answer:
    print(record.address, "ttl", answer.rrset.ttl)
```

The `resolve` call returns an answer object. `record.address` gives the dotted decimal address. `answer.rrset.ttl` gives the remaining time to live. Expected output is one line per A record. A `NoAnswer` exception means the name has no A record. A `NXDOMAIN` exception means the name does not exist.

## Advanced Topics

### Anycast and traffic management

Anycast means the same address is announced from many locations. A user reaches a nearby site automatically. Large DNS and web providers use anycast for resilience. An A record that points to an anycast address does not reveal a physical machine. It reveals an entry point into a network. Geolocating such an address is unreliable.

Load balancing can also change answers over time. A short TTL allows an operator to move traffic during an outage. A monitoring script that records A answers over days can reveal patterns, but it should not present one moment as a permanent state. Store raw answers with timestamps so a later review can see the sequence.

### IPv4 exhaustion and shared addresses

Public IPv4 addresses are scarce. Many services share addresses through carrier-grade network address translation or through reverse proxies. A single address can host hundreds of unrelated domains. An investigator must not assume that an address belongs exclusively to one site. Certificate data and virtual host configuration often matter more than the address alone.

### Dual-stack considerations

Many names have both A and AAAA records. The AAAA record is covered in [[AAAA-Records]]. A client may prefer IPv6 when both exist. An investigator who checks only A records can miss the path most users take. Query both types and record both answers. A name with only A records may simply not have IPv6 deployed.

### Historical address observations

An address seen today may not be the one seen last month. Passive DNS services collect observations from many sensors and can show earlier answers. This is covered in [[Historical-DNS]]. A change of address can indicate a hosting migration, a new content delivery provider, or a simple traffic shift. Without context, it proves none of those. Compare the change with certificate dates and registration events before interpreting it.

### Enterprise self-audit

An organisation can check its public A records against an internal inventory. Look for addresses outside approved ranges, records with very long TTLs before a planned migration, and stale records for retired services. This is authorised and passive. Keep the inventory private because it describes network structure. Compare public answers from two resolvers to catch regional differences.

### Investigator OPSEC

DNS queries reveal the researcher's address to the resolver. Public resolvers may log queries. Use a dedicated research machine or container if the work is sensitive. Do not use a personal account on a public DNS dashboard. For quieter collection, prefer public archives where the target sees nothing. More guidance is in `10-Reporting-and-Operational-Security/`.

## Limitations and Common Mistakes

- An A record maps a name to an address. It does not prove ownership of either.
- A wildcard can make a guessed name appear to resolve.
- Round robin changes answer order, not the underlying records.
- Cached answers may be older than the authoritative zone.
- Shared hosting means one address can serve many unrelated domains.
- A short TTL makes a single observation unstable.
- Private addresses in public records need context, not an alarm.

An A record is a small piece of data with a large number of possible interpretations. Record the exact answer, the TTL, the server, the resolver, and the time. Then decide what the answer supports. This habit turns a simple lookup into evidence that another investigator can check.

## Related Notes

- [[DNS-Records-Overview]] places A records beside the other core types.
- [[AAAA-Records]] covers the IPv6 equivalent.
- [[CNAME-Records]] explains aliases that lead to A records.
- [[Subdomain-Discovery]] shows how address answers can create false positives.
- [[DNS-Record-Analysis-Lab]] practises querying address records.

## References

- [RFC 1035 — Domain names: implementation and specification](https://www.rfc-editor.org/rfc/rfc1035) — IETF, 1987. Accessed 2026-11-27.
- [RFC 1918 — Address allocation for private internets](https://www.rfc-editor.org/rfc/rfc1918) — IETF, 1996. Accessed 2026-11-27.
- [RFC 5737 — IPv4 address blocks reserved for documentation](https://www.rfc-editor.org/rfc/rfc5737) — IETF, 2010. Accessed 2026-11-27.
- [RFC 8499 — DNS terminology](https://www.rfc-editor.org/rfc/rfc8499) — IETF, 2019. Accessed 2026-11-27.
- [IANA IPv4 address space registry](https://www.iana.org/assignments/ipv4-address-space/ipv4-address-space.xhtml) — IANA. Accessed 2026-11-27.
- [ISC BIND 9 documentation hub](https://www.isc.org/bind/) — Internet Systems Consortium. Accessed 2026-11-27.
