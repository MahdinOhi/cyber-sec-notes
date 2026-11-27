---
title: DNS Records Overview
aliases:
  - DNS Record Types
  - Domain Name System Records
tags:
  - osint
  - domain
  - dns
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# DNS Records Overview

> [!info]+ Key idea
>
> DNS records are public statements published by the operator of a zone. They reveal addresses, mail routing, delegation, policy text, and trust settings, but they describe the current configuration, not ownership or intent.

This note introduces the Domain Name System (DNS) as an intelligence source. It explains how a query is answered, which record types matter most, and how to separate cached answers from authoritative data. Every example uses an owned or reserved domain.

## Fundamentals

### What DNS does

The Domain Name System translates readable names into network addresses and stores other facts about a domain. Without it, a user would need to remember numerical addresses for every site. DNS also routes email, identifies name servers, publishes policy text, and supports cryptographic trust. An investigator reads these records to learn how a domain is configured.

DNS is a distributed database. No single machine holds every record. The name space is divided into zones. Each zone is managed by an authoritative name server. A resolver is a service that asks authoritative servers on behalf of clients. Most client devices use a recursive resolver provided by an internet service provider or a public service.

### A brief history

Early networks shared a single host table. Each machine kept a copy of a file that listed names and addresses. Administrators distributed updates by hand. As the number of hosts grew, this approach became slow and error-prone. The Internet adopted DNS in 1983. The new design put each part of the name space under a separate authority and let servers answer questions for their own part only.

The design still shapes investigations today. Because no server holds everything, an investigator must follow referrals. Because answers are cached, two observers can see different values at the same time. Because each zone has an owner, the records in a zone reflect that owner's choices. These are features of the architecture, not bugs.

### The hierarchy

The tree has a root at the top. Below the root are top-level domains such as `.com`. Below a top-level domain are second-level domains such as `example.com`. Below that are subdomains such as `www.example.com`. A dot separates the labels when the name is written in full. The full form with a trailing dot is called a fully qualified domain name.

A zone is a portion of the tree that one operator controls. The operator edits records in a zone file. A zone file is a text file with one record per line. The start of authority (SOA) record marks the top of the zone. Delegation to child zones happens through name server (NS) records.

### Resource records

Each entry in a zone is a resource record. A resource record has a name, a time to live (TTL), a class, a type, and data. The name says which label the record belongs to. The TTL says how long a resolver may cache the answer, in seconds. The class is almost always `IN`, which means Internet. The type says what kind of value follows. The data is the value itself.

| Type | Purpose | Typical value |
|---|---|---|
| A | Maps a name to an IPv4 address | `192.0.2.10` |
| AAAA | Maps a name to an IPv6 address | `2001:db8::10` |
| NS | Names an authoritative server | `ns1.example.com` |
| MX | Names a mail exchanger with a preference | `10 mail.example.com` |
| TXT | Carries text values | `v=spf1 -all` |
| CNAME | Aliases one name to another | `www.example.com` |
| SOA | Holds zone metadata | Primary server and serial number |
| DNSKEY | Holds a DNSSEC public key | Key data |
| DS | Links a child zone to a parent trust chain | Key digest |
| PTR | Maps an address back to a name | `host.example.com` |

The first seven types are the core of domain investigation. DNSKEY and DS appear when DNSSEC is enabled. PTR records support reverse DNS and are covered in Module 5.

> [!note]+ Example ranges
>
> Addresses such as `192.0.2.0/24` and `2001:db8::/32` are reserved for documentation. They cannot be used on the public internet. They are safe in teaching material.

## Technical Internals

### How resolution works

A client usually does not contact authoritative servers itself. It asks a recursive resolver. The resolver walks the tree from the root downward. It asks a root server for the top-level domain. It asks the top-level server for the domain. It asks the domain's authoritative server for the final record. This process is iterative because the resolver must repeat the question at each level. The client's question is recursive because the resolver takes on the full job.

```mermaid
flowchart TD
  A["Application requests a name"] --> B["Stub resolver on the device"]
  B --> C["Recursive resolver"]
  C --> D["Root server referral"]
  D --> E["Top-level domain server referral"]
  E --> F["Authoritative name server"]
  F --> G["A, AAAA, MX, TXT, NS, CNAME or SOA answer"]
  G --> H["Resolver caches answer for TTL seconds"]
  H --> I["Answer returned to application"]
```

The diagram shows the path of a normal query. Each referral names a more specific server. The authoritative server is the only source that can state the record with authority. Everything a resolver returns from cache is a copy of an earlier answer. An investigator who needs proof of current configuration should query the authoritative server directly.

### Caching and time to live

Caching keeps the DNS system fast. Every answer carries a TTL. A resolver may store the answer for that many seconds. When the TTL expires, the resolver asks again. Negative answers are cached too. If a name does not exist, the resolver may remember that for a period defined by the SOA record. This is called negative caching.

A TTL is a maximum, not a promise. A resolver may keep a record longer if its operator chooses. Different resolvers can therefore return different answers at the same moment. This is common with content delivery networks, which use short TTLs to shift traffic. An investigator should record which resolver answered. When a finding matters, query several resolvers and the authoritative server.

### Zone files and record syntax

A zone file line usually starts with the owner name. It then lists TTL, class, type, and value. Some files use variables such as `@` for the zone apex and `* wildcards` for unmatched names. The apex is the zone name itself, such as `example.com`. A wildcard record can answer for names that have no explicit record. This matters in subdomain discovery because a wildcard can make every guessed name appear to resolve.

TTL values may be written in seconds or in a compact form such as `1h` for one hour. Serial numbers in the SOA record help secondary servers detect changes. A primary server holds the editable copy. A secondary server receives a copy through a zone transfer. Zone transfer is a normal replication mechanism, not an attack. Public authoritative servers should not allow unauthorised transfers.

### Classes, TTLs, and record names

The class field is nearly always `IN` in the public Internet. Other classes exist for special systems, but an investigator rarely sees them. TTL values are written in seconds in a zone file. A value of `3600` means one hour. Some tools accept short forms such as `1h` or `7d`. A TTL of zero means the answer should not be cached, although resolvers may apply a minimum.

Record names are relative to the zone unless they end with a dot. The name `www` inside the zone `example.com` means `www.example.com`. The name `@` means the zone apex itself. A name that ends with a dot is absolute. Confusing relative and absolute names is a common source of errors when reading zone files. When writing evidence, always use the full absolute name.

### Passive collection versus direct interaction

The records described here are public. An investigator can collect them in two ways.

Passive collection reads data that another service already publishes. Examples include registration records, Certificate Transparency logs, public DNS archives, and web archives. The target's servers see nothing. Passive collection is the default choice because it is quiet and repeatable.

Direct interaction sends traffic to infrastructure controlled by the target. A direct DNS query to the target's authoritative server is a small, normal interaction. Fetching a web page from the target is a clearer example. Direct interaction can reveal the researcher's address in logs. It can also change the target's statistics.

The boundary is a decision, not a technical limit. Use passive sources first. Move to direct interaction only when the research question needs it and the target is owned or authorised. Never run intrusive scans, zone transfer attempts against third parties, or denial-of-service tests. The record types in this note are read-only lookups and are safe on owned domains.

## Verification and Analysis

### Authoritative data versus a copy

Start with a query against a public resolver. Then repeat it against a server listed in the NS records. If the answers match, the finding is stronger. If they differ, record both. A difference can come from caching, from a recent change, or from split-horizon DNS, where a server gives different answers to different clients.

Check the TTL in the answer. A short TTL means the record may change soon. A long TTL means a cached answer may be old. Neither value proves the record is correct. It only describes how long a copy may be kept.

### Corroborate across record types

Records tell a more useful story when combined.

- An A record and an AAAA record for the same name show dual-stack support.
- MX records show which provider handles mail. A TXT record may show the matching email policy.
- CNAME records reveal aliases and may point to a content delivery network.
- NS records show which service controls delegation. SOA metadata shows the primary server.
- DNSSEC records show whether the zone has a trust chain.

A single record is a fact about configuration. A pattern across records is an assessment. Label the two differently. For example, "the MX record names a mail provider" is an observation. "The domain likely uses that provider for email" is an assessment supported by the observation.

### A resolver comparison table

| Source | What it shows | Main limitation |
|---|---|---|
| Local recursive resolver | The answer most users get | May hold a cached copy |
| Public recursive resolver | A second independent view | Another cache, possibly another region |
| Authoritative server | The zone operator's current data | May apply policy by client address |
| Passive DNS archive | What was seen in the past | Coverage is incomplete |
| Registration record | The delegated name servers | May be stale |

Use the table as a checklist. If all sources agree, confidence is high. If one differs, look for a reason before reporting a discrepancy. Record the source name and the time for every row. Without those two details, a table of addresses has little evidential value.

### Common false leads

Wildcard DNS makes missing names answer with an address. This can create false subdomains in a discovery exercise. A record that appears in cache may no longer exist at the authoritative server. A content delivery network may return different addresses in different regions. A reverse DNS name may be a generic provider name rather than the true host. Each of these can mislead an investigator who trusts one answer.

> [!warning]+ Boundary
>
> DNS lookups against owned or authorised domains are safe and passive in practice. Do not use DNS queries to enumerate third-party networks aggressively. Do not attempt zone transfers against systems you do not control. Do not use DNS data to target private individuals.

## Practical Implementation

### Query with dig

`dig` is a command-line DNS client. It is part of the BIND tool set and is available on most Linux and macOS systems. The basic syntax is `dig [options] NAME TYPE`.

```bash
dig +short A example.com
dig +short AAAA example.com
dig +short MX example.com
dig +short TXT example.com
```

The `+short` flag prints only the answers. Each line is one value. An empty result means no answer of that type was returned. It does not mean the name does not exist. A `CNAME` chain may appear in the output before the final address. Add `CNAME` as the type to see the alias directly.

```bash
dig +trace NS example.com
```

`+trace` makes `dig` walk the hierarchy from the root. Expected output shows referral lines for the root, the top-level domain, and the domain, followed by the final answer. This is useful for learning and for finding where delegation breaks. It sends more queries than a normal lookup, so use it sparingly.

```bash
dig @ns1.example.com example.com SOA +norecurse
```

The `@` symbol selects a specific server. `+norecurse` asks that server to answer only from its own zone data. This is how an investigator checks authoritative data without relying on a resolver cache. Use only servers for a domain you own or are authorised to study.

### Alternative clients

`nslookup` and `host` are simpler clients. `nslookup` is available on Windows and Linux. `host` is common on Linux and macOS. Both answer the same questions as `dig` but with less control over output. They are useful for a quick check and for teaching the difference between a recursive answer and an authoritative answer. `dig` remains the better choice for evidence because its output shows flags, TTL, and the server that replied.

### Query with dnspython

`dnspython` is a maintained Python library for DNS. Install it in a virtual environment with `python -m pip install dnspython`. The script below queries several record types and prints the answers. Run it on a domain you own.

```python
import dns.resolver

def show(name, rtype):
    try:
        answer = dns.resolver.resolve(name, rtype)
        for item in answer:
            print(rtype, item.to_text())
    except dns.resolver.NoAnswer:
        print(rtype, "no answer")
    except dns.resolver.NXDOMAIN:
        print(rtype, "domain not found")

for record_type in ("A", "AAAA", "MX", "NS", "TXT", "CNAME", "SOA"):
    show("example.com", record_type)
```

The `resolve` function sends one query per type. `NoAnswer` means the name exists but has no record of that type. `NXDOMAIN` means the name does not exist. `to_text` converts the record into readable form. Expected output is a few lines per type. Some types will legitimately return no answer. Code in this note is `NOT_TESTED`; treat the output description as illustrative.

## Advanced Topics

### Anycast and CDN behaviour

Large DNS operators use anycast, which means the same address is announced from many locations. A query reaches a nearby site. The answer can differ by location because each site may hold slightly different data or may apply traffic policy. This is another reason to record the resolver used. A finding such as "the site resolves to address X" should say when and from where.

### Split-horizon DNS

Some operators give different answers to internal and external clients. This is called split-horizon DNS. An external investigator sees only the public view. An internal user may see private addresses and different names. Never assume the public view is the whole configuration. Do not try to obtain the internal view without authorisation.

### DNS over HTTPS and DNS over TLS

DNS over HTTPS (DoH) and DNS over TLS (DoT) encrypt the query between a client and a resolver. They change privacy, not the records. The same A, AAAA, MX, and TXT values are returned. Investigators may use them to reduce exposure of their own queries. They do not make authoritative data more trustworthy. Module 5 discusses encrypted DNS in more detail.

### Automation limits

DNS is built for high query volumes, but public resolvers still apply limits. Write scripts with delays and caches. Avoid repeated full-zone enumeration. Record the query time and the resolver address for each answer. If a task needs a large historical view, use a passive DNS service rather than generating traffic.

### Enterprise self-audit

An organisation can review its own zones for stale records, missing IPv6 delegation, weak email policy text, and unexpected name servers. Compare the public view with the intended configuration. This is an authorised use of the same commands. Keep the results internal, because record inventories can help an attacker map a network.

## Limitations and Common Mistakes

- DNS records describe configuration, not legal ownership.
- A cached answer may be old. Check authoritative data when it matters.
- A wildcard can create apparent subdomains that do not really exist.
- Short TTLs make addresses unstable. Record timestamps.
- Different regions can see different answers because of anycast or traffic policy.
- A missing record is not proof of a missing service.
- Encrypted DNS protects the query, not the truth of the answer.

DNS is a configuration source. Read it as the operator's published view of a name at a moment in time. Combine it with registration data and certificate evidence before making a claim about a domain. The next notes explain each record type in turn so that the meaning of every field is clear.

## Related Notes

- [[A-Records]] and [[AAAA-Records]] explain address records in detail.
- [[MX-Records]], [[TXT-Records]], [[NS-Records]], [[CNAME-Records]], and [[SOA-Records]] cover the other core types.
- [[DNSSEC-OSINT]] explains the trust records.
- [[DNS-Record-Analysis-Lab]] applies these commands to an owned zone.

## References

- [RFC 1034 — Domain names: concepts and facilities](https://www.rfc-editor.org/rfc/rfc1034) — IETF, 1987. Accessed 2026-11-27.
- [RFC 1035 — Domain names: implementation and specification](https://www.rfc-editor.org/rfc/rfc1035) — IETF, 1987. Accessed 2026-11-27.
- [RFC 8499 — DNS terminology](https://www.rfc-editor.org/rfc/rfc8499) — IETF, 2019. Accessed 2026-11-27.
- [RFC 2308 — Negative caching of DNS queries](https://www.rfc-editor.org/rfc/rfc2308) — IETF, 1998. Accessed 2026-11-27.
- [IANA DNS parameters](https://www.iana.org/assignments/dns-parameters/dns-parameters.xhtml) — IANA. Accessed 2026-11-27.
- [ISC BIND 9 documentation hub](https://www.isc.org/bind/) — Internet Systems Consortium. Accessed 2026-11-27.
