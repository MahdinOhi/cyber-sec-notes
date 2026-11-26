---
title: DNS Reconnaissance
aliases:
  - DNS Enumeration Concepts
  - DNS Information Gathering
tags:
  - penetration-testing
  - reconnaissance
  - dns
  - protocol
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Reconnaissance Concepts
difficulty: beginner
---

# DNS Reconnaissance

> [!info]+ Key idea
>
> DNS reconnaissance queries the domain name system to learn how an in-scope zone is built. It reveals names, addresses, mail routing, and configuration clues before any host-level scan begins.

> [!warning]+ Authorization boundary
>
> Use owned domains or targets with written permission. A zone transfer is an active action against a name server and must be explicitly authorized. Do not query or transfer zones belonging to third parties.

---

## 1. Fundamentals

The domain name system, or DNS, is a distributed database that maps names to values. A resolver is the client side of DNS. It accepts a name from an application and returns an answer. An authoritative name server holds the records for a zone. DNS reconnaissance is the practice of asking carefully chosen questions of that system and interpreting the answers.

Why does DNS matter to a tester? Because almost every network asset has a name. A web server, a mail server, a virtual private network endpoint, and a cloud storage bucket may all be listed in a zone. Reading a zone often gives a more complete inventory than scanning an address range, because a scan only finds hosts that are live at that moment. DNS records survive service outages and often reveal retired infrastructure.

DNS reconnaissance answers five questions. Which names exist in the zone? What values do those names hold? Which servers are authoritative? Is the zone protected by DNSSEC? Does the zone allow a transfer? Each question maps to a record type or a query behaviour.

The word "zone" needs a precise definition. A zone is a contiguous part of the namespace for which one name server is responsible. A domain may contain many zones if subdomains are delegated. A tester who queries only the parent zone will miss delegated child zones. That gap is a common cause of incomplete results.

A record is one entry in a zone. It has a name, a type, a class, a time to live, and a value. The time to live, or TTL, is the number of seconds a resolver may cache the answer. A short TTL suggests a record that changes often. A long TTL suggests stability, but it also means a tester may see a cached answer after a change.

DNS reconnaissance is usually passive toward the target when a public resolver answers from cache. It becomes active when the tester queries an authoritative server directly or requests a full transfer. [[Passive-vs-Active-Reconnaissance]] explains the boundary. A tester records which resolver supplied each answer.

---

## 2. Core theory

Resolution follows a referral path. A client asks a recursive resolver for a name. The resolver checks its cache. On a miss, it asks a root server, which refers it to the top-level domain servers. Those servers refer it to the authoritative servers for the zone. The authoritative server returns the answer. The resolver caches it for the TTL and returns it to the client.

A tester can reproduce that path. Querying the root and top-level levels reveals delegations. Querying the authoritative server reveals the zone data. Comparing the two reveals delegation points. A delegated subdomain may be hosted by a different provider and may contain records absent from the parent.

Record types answer different questions. The address records `A` and `AAAA` map a name to IPv4 and IPv6 addresses. `CNAME` maps a name to another name. `MX` identifies mail exchangers. `NS` identifies name servers. `TXT` holds arbitrary text, often used for verification and policy. `SOA` holds zone administration data. `PTR` maps an address back to a name. Each type has a security meaning developed in [[DNS-Records-Security-Relevance]].

A zone transfer is a special operation. The `AXFR` transaction copies the whole zone from a primary server to a secondary server. If a misconfigured server allows a transfer to any client, a tester can obtain every record in one request. That is a powerful enumeration step and a clear misconfiguration. It is also active and must be authorized.

Incremental transfers, or `IXFR`, send only changes. A tester may encounter them when watching zone updates. Understanding the difference prevents confusion when a transfer returns a small answer.

DNSSEC adds cryptographic signatures to DNS. Resource records such as `DNSKEY`, `DS`, `RRSIG`, and `NSEC` carry keys and signatures. A validating resolver can detect tampered answers. For a tester, DNSSEC reveals structure. The presence of `NSEC` records can allow zone walking, where a tester enumerates every name by following the chain of signed gaps. `NSEC3` hashes names and makes this harder.

Wildcards change interpretation. A wildcard record answers for names that have no explicit entry. A tester probes a random label to detect a wildcard. If the random label resolves, the tester filters enumeration results that all point to the same address. Without that check, a guess list appears fully successful.

```mermaid
flowchart TD
  A["Client query"] --> B["Recursive resolver cache"]
  B -->|Hit| C["Cached answer"]
  B -->|Miss| D["Root server referral"]
  D --> E["Top-level domain referral"]
  E --> F["Authoritative name server"]
  F --> G["Answer with TTL"]
  G --> H["Resolver caches answer"]
  H --> C
```

The diagram shows the referral path. A cache hit stops at the resolver. A cache miss continues to the authoritative server. A tester who needs a fresh answer queries the authoritative server directly.

Time to live shapes testing. A record with a TTL of 3600 may remain cached for an hour. A tester who changes a lab zone and immediately queries a public resolver may see the old value. The fix is to lower the TTL before the change or query the authoritative server. Record the method in the evidence store.

Load balancing and anycast complicate answers. A name may return several addresses. A different resolver may return them in a different order. Anycast places the same address at many locations, so the address does not identify a physical host. A tester must not map one address to one machine without evidence.

---

## 3. Technical internals

A DNS message has a header and four sections. The header carries an identifier, flags, and counters. The sections are question, answer, authority, and additional. The question section restates the query. The answer section holds the returned records. The authority section holds referrals or the `SOA` record for a negative answer. The additional section holds extra records such as glue addresses.

Flags carry meaning. The `RD` bit asks the server to recurse. The `RA` bit says the server supports recursion. The `AA` bit says the answer is authoritative. A tester reads these flags to know whether an answer came from the zone owner or from a cache. A response with `AA` set is strong evidence about the zone.

Status codes describe outcomes. `NOERROR` means the query succeeded, though the answer section may be empty. `NXDOMAIN` means the name does not exist. `SERVFAIL` means the server failed. `REFUSED` means the server declined. A tester records the status rather than only the answer lines.

The `SOA` record holds several fields. The primary name server is listed. The responsible mailbox is encoded with a dot instead of an at sign. The serial number tracks zone changes. The refresh, retry, and expire timers control secondary server behaviour. The negative caching TTL controls how long a missing name is cached. These fields reveal operational practice.

Zone file syntax uses names, TTL values, classes, types, and values. An origin directive sets the default suffix. A record name without a trailing dot is relative to the origin. A name with a trailing dot is absolute. A tester reading a captured zone file must respect that rule.

DNSSEC validation builds a chain of trust. A trust anchor holds a root key. `DS` records link parent keys to child keys. `DNSKEY` records hold the keys. `RRSIG` records hold signatures over record sets. A tester who sees these records knows that validation is possible. A tester who sees `NSEC` can walk names. A tester who sees `NSEC3` must treat enumeration as impractical in most cases.

EDNS0 extends DNS messages with options. A client can advertise a larger payload and request DNSSEC records. A tester may see `OPT` records in the additional section. Their presence explains why a response is larger than expected.

```mermaid
flowchart TD
  A["DNS response"] --> B["Read flags"]
  B --> C["Read status code"]
  C --> D["Read answer records"]
  D --> E["Read authority section"]
  E --> F["Read additional section"]
  F --> G["Record all fields"]
```

The diagram shows a reading order. A tester examines the whole message. Reading only the answer lines loses information about authority and referrals.

---

## 4. Practical implementation

Use a domain you control. The following steps map a zone without touching third-party infrastructure.

1. Identify the authoritative name servers from registration data or an `NS` query.
2. Query the `SOA` record and note the serial number and timers.
3. Query each record type for the zone apex and for known names.
4. Query the authoritative server directly for one name to obtain a fresh answer.
5. Probe a random label to detect a wildcard.
6. Attempt a zone transfer only if the scope explicitly allows it.
7. Store every response with the resolver, the query time, and the status.

```bash
# Read the start of authority record.
dig lab.example.test SOA +noall +answer

# List name servers.
dig lab.example.test NS +noall +answer

# Ask the authoritative server directly for a fresh answer.
dig @ns1.example.test www.lab.example.test A +noall +answer

# Check DNSSEC-related records.
dig lab.example.test DNSKEY +noall +answer

# Zone transfer, only on an owned and authorized zone.
dig @ns1.example.test lab.example.test AXFR
```

The first two commands read zone metadata. The third queries the authoritative server and is active. The fourth checks for DNSSEC keys. The fifth requests a full transfer and must never be run outside a zone the tester owns or is authorized to test.

Expected output for the `SOA` query is one record with the primary server and timer values. The `NS` query returns one line per server. The `A` query returns an address. The `DNSKEY` query returns keys if DNSSEC is enabled. The `AXFR` query returns every record in the zone, one per line. If the server refuses, the output states that the transfer failed.

Interpretation follows the fields. An `AA` flag means the answer is authoritative. A short TTL means the record may change often. Multiple addresses mean load balancing or redundancy. A refusal to transfer is a secure configuration, not a failure of the test.

Common errors include a timeout against a name server that blocks external queries, a `REFUSED` status on a transfer, and cached answers after a zone change. Record the exact status. Repeat through a public resolver before concluding that a record is absent.

Limitations matter. DNS reveals only published names. Internal names in a private split-horizon zone will not appear. A name that exists only in a certificate log may not be in DNS. A tester states coverage limits.

Defensive relevance is strong. Restrict zone transfers to known secondary servers. Monitor authoritative DNS logs for high rates of random name queries. Keep TTL values appropriate for the service. Use DNSSEC where the operational cost is acceptable. Remove records for retired services.

---

## 5. Advanced practice

Enterprise DNS reconnaissance is part of asset management. The team holds a canonical zone inventory and compares it with public answers. A mismatch triggers investigation. A name that resolves but is not in the inventory may be an unauthorized asset. A name in the inventory that does not resolve may be a retired service still listed as active.

Authorized zone transfer analysis is a useful lab exercise. A tester creates a local zone with a deliberately permissive transfer setting. The transfer output shows every record in a single response. The tester then restricts transfers to a known secondary and confirms that the same request fails. That exercise demonstrates both the enumeration risk and the fix.

DNSSEC zone walking is an advanced technique. With `NSEC` records, a tester can query a name, read the next name in the canonical order from the signature record, and repeat until the chain closes. The result is a near complete name list. `NSEC3` prevents this by hashing names. A tester who encounters `NSEC3` should record that the zone resists walking rather than claim the zone has no names.

Passive DNS is a related source. It records observations of DNS answers collected from many resolvers over time. A tester can query it for a domain and see names that once resolved. This is historical evidence. It does not prove current reachability. It often reveals old subdomains that no longer exist in the zone.

Correlation joins DNS to certificates and web headers. A name found in a certificate log but absent from DNS is a historical lead. A name found in DNS with a cloud address is a cloud asset. [[Cloud-Asset-Discovery]] follows that lead. A tester records all three sources in one table.

Automation increases coverage but needs care. A script can query many record types for many names. It must respect rate limits and log every status. [[Reconnaissance-Automation]] describes the pipeline. A script should never attempt a zone transfer unless a flag is set by an authorized operator.

Trade-offs include depth and noise. Querying every record type for every name is thorough but slow. Querying only `A` and `MX` is fast but shallow. A tester starts with core types and expands when a name looks interesting. The process stops when new queries return only cached or negative answers.

> [!important]+ Transfer rule
>
> A zone transfer is a bulk read of a name server. Treat it as active collection. Run it only against a zone the tester owns or a target where the scope explicitly permits it.

---

## Guided lab exercise

The objective is to map a lab zone with DNS queries and interpret every answer. Prerequisites are a domain you own, a configured resolver, and permission to query its authoritative name server. Take a snapshot of the zone configuration before you start.

Follow these steps. First, query the `SOA` record and record the primary server, the serial number, and the timer values. Second, query the `NS` records and list every server. Third, query `A`, `AAAA`, `MX`, `TXT`, and `CNAME` records for the zone apex and for each known name. Fourth, query the authoritative server directly for one name and compare the answer with the resolver answer. Fifth, probe a random label to detect a wildcard. Sixth, query `DNSKEY` to learn whether DNSSEC is enabled. Seventh, if the scope explicitly allows it, request a zone transfer from the primary server.

Expected observations vary. The `SOA` answer contains one record with several numeric fields. The `NS` answer contains one line per server. The direct authoritative answer carries the authoritative flag. The resolver answer may carry a different time to live because part of it has elapsed. The random probe either returns a negative answer or a wildcard address. The `DNSKEY` answer is empty when DNSSEC is off. A transfer returns all records on an owned zone or a refusal on a hardened one.

Interpretation follows a fixed order. Read the status code, then the flags, then the answer records, then the authority section, then the additional section. State which answers are authoritative. State which answers came from cache. Mark any name that resolves because of a wildcard. Keep historical leads separate from current records.

Cleanup requires care only if you changed the zone. Restore the original TTL values and confirm that the zone still serves the expected records. Delete any temporary transfer file that holds the whole zone. Store the observation table as evidence.

The exercise demonstrates why DNS reconnaissance is both powerful and limited. It gives a complete view of published data. It says nothing about hosts that are offline or names that live in a private split view.

## Evidence table example

| Field | Example value | Source |
|---|---|---|
| Name | `www.lab.example.test` | Authoritative DNS |
| Type | `A` | Authoritative DNS |
| TTL | 300 | Authoritative DNS |
| Value | lab address, recorded during test | Authoritative DNS |
| Authority flag | Set | Response header |
| Observation time | recorded during test | Tester log |

The table shows the minimum fields for a useful DNS observation. A tester fills real values from the lab. Placeholder values are never copied into a client report.

## Troubleshooting field guide

A `SERVFAIL` response may indicate a misconfigured zone or a resolver problem. Query a second resolver. A `REFUSED` response to a transfer is expected on a hardened server. A random label that resolves indicates a wildcard, so filter results by comparing answers. A `DNSKEY` query that returns an empty answer means DNSSEC is not enabled for that zone, not that the query failed.

A cached answer after a change can confuse a test. Lower the TTL before changing a lab zone or query the authoritative server directly. A response with a large additional section may include EDNS0 options. Record them only if they affect interpretation.

## Common mistakes

- Running a zone transfer outside the authorized scope.
- Reading only the answer section and ignoring flags.
- Treating a wildcard answer as a real host.
- Assuming an `NXDOMAIN` proves the asset does not exist anywhere.
- Forgetting that DNSSEC records can leak names through `NSEC` walking.

## Defensive perspective

Restrict transfers to approved secondary servers. Log and alert on transfer attempts from unknown sources. Monitor authoritative DNS query patterns for enumeration. Use DNSSEC with `NSEC3` where appropriate. Keep an accurate inventory of every published name and remove stale records. Split internal and external views so that private names are never served publicly.

## References

- [RFC 1035: Domain names, implementation and specification](https://www.rfc-editor.org/rfc/rfc1035) — RFC Editor. November 1987. Accessed 2026-11-26.
- [RFC 1034: Domain names, concepts and facilities](https://www.rfc-editor.org/rfc/rfc1034) — RFC Editor. November 1987. Accessed 2026-11-26.
- [RFC 2181: Clarifications to the DNS Specification](https://www.rfc-editor.org/rfc/rfc2181) — RFC Editor. July 1997. Accessed 2026-11-26.
- [RFC 4034: Resource Records for the DNS Security Extensions](https://www.rfc-editor.org/rfc/rfc4034) — RFC Editor. March 2005. Accessed 2026-11-26.
- [RFC 6840: Clarifications and Implementation Notes for DNSSEC](https://www.rfc-editor.org/rfc/rfc6840) — RFC Editor. February 2013. Accessed 2026-11-26.
- [BIND 9 Administrator Reference Manual, dig documentation](https://downloads.isc.org/isc/bind9/cur/9.20/doc/arm/html/tools.html) — Internet Systems Consortium. Current stable branch. Accessed 2026-11-26.
- [NIST Special Publication 800-115, Technical Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. Final. Accessed 2026-11-26.
