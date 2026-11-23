---
title: DNS Attacks
aliases:
  - DNS Protocol Attacks
  - NXDOMAIN Flood
  - DNS Water Torture
tags:
  - network-security
  - dns
  - denial-of-service
  - protocol-attack
type: attack-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# DNS Attacks

> [!info]+ Key idea
>
> DNS is attacked both for availability and for integrity. A random-subdomain or NXDOMAIN flood forces authoritative servers to do expensive lookups for names that do not exist, while cache poisoning tries to corrupt answers. DNS can also carry covert data, a topic previewed here and developed in [[DNS-Tunneling]].

## 1. Scope

This note covers attacks that abuse the DNS protocol itself: NXDOMAIN and random-subdomain floods, the relationship to cache poisoning, and a preview of DNS tunneling. Amplification using DNS is detailed in [[DNS-Amplification]]; the wire format was introduced there and in [[DNS]] in the fundamentals domain.

> [!warning+] Authorised use only
>
> All examples are for analysis and defence in a lab. Never query third-party DNS servers for testing. Use prepared captures or a private lab with a DNS server you control.

## 2. DNS message fields

DNS is specified in RFC 1034 and RFC 1035. No fields below are invented.

| Section | Field | Size | Relevance |
|---|---|---|---|
| Header | ID | 16 bits | Matches query to response; central to cache poisoning |
| Header | QR, OPCODE, AA, TC, RD, RA | 1–4 bits each | Flags showing query/response, recursion, and authority |
| Header | RCODE | 4 bits | 0 = NOERROR, 3 = NXDOMAIN (name does not exist) |
| Header | QDCOUNT, ANCOUNT, NSCOUNT, ARCOUNT | 16 bits each | Counts questions and answer, authority, additional records |
| Question | QNAME | variable | The name queried; random labels drive random-subdomain attacks |
| Question | QTYPE | 16 bits | A (1), TXT (16), ANY (255), and others |
| Question | QCLASS | 16 bits | Usually IN (1) |
| Answer / Authority | NAME, TYPE, CLASS, TTL, RDLENGTH, RDATA | variable | Records returned; signed records enlarge responses |

## 3. NXDOMAIN and random-subdomain floods

### 3.1 Mechanism

In a random-subdomain attack (sometimes called a water-torture attack), the attacker generates queries for many nonexistent names under a legitimate domain, such as `abc123.example.com`, `xyz789.example.com`. The authoritative server for `example.com` cannot answer from cache because each name is unique. It performs a full lookup, finds nothing, and returns NXDOMAIN. Thousands of queries per second can consume CPU and bandwidth at the authoritative server and at recursive resolvers.

If the zone is signed with DNSSEC, the negative answer includes authenticated denial-of-existence records (NSEC or NSEC3), which are much larger than a plain NXDOMAIN. That increases the response size and can turn an availability problem into an amplification problem.

```mermaid
sequenceDiagram
    participant B as Bot
    participant R as Recursive resolver
    participant A as Authoritative server for example.com
    B->>R: Query random1.example.com (A)
    R->>A: Query random1.example.com
    A-->>R: NXDOMAIN (plus DNSSEC records if signed)
    R-->>B: NXDOMAIN
    B->>R: Query random2.example.com
    R->>A: Query random2.example.com
    Note over A: Unique names defeat caching, CPU and bandwidth rise
```

### 3.2 Normal versus abnormal flow

Normally, a resolver answers most queries from cache and only asks authoritative servers for uncached names. NXDOMAIN answers are cached for the zone's negative TTL, so repeated queries for the same nonexistent name are cheap. The abnormal pattern is a flood of unique nonexistent names that keeps the cache-hit rate near zero and the authoritative server busy.

### 3.3 Illustrative calculation

All numbers are invented lab examples.

```text
Query size: 60 bytes
NXDOMAIN response without DNSSEC: 90 bytes
NXDOMAIN response with DNSSEC NSEC records: 600 bytes

Attack rate: 5,000 queries/s to the authoritative server
  Without DNSSEC: 5000 x 90 x 8 = 3.6 Mbps out; 5000 lookups/s of CPU
  With DNSSEC:    5000 x 600 x 8 = 24 Mbps out; same lookups plus signing cost

If the server can handle 2,000 full lookups/s, a 5,000 q/s flood exceeds
capacity by 2.5x -> legitimate queries are delayed or dropped.
```

RFC 8020 (NXDOMAIN cutting) helps: if a resolver learns that a name does not exist, it can cache that a whole empty region of the tree does not exist and answer many related queries locally. This reduces but does not eliminate the problem, because attackers can place random labels at different levels.

## 4. Relationship to cache poisoning

Cache poisoning is an integrity attack: the attacker tries to make a resolver store a false mapping, for example the address of a trusted site pointing to an attacker-controlled server. The mechanism relies on guessing or learning the DNS transaction ID and source port so a forged response is accepted before the real one. RFC 5452 documents measures such as randomising source ports and transaction IDs; the famous 2008 weakness showed what happens when they are predictable.

The two attacks differ in goal but share the same substrate:

| Aspect | NXDOMAIN flood | Cache poisoning |
|---|---|---|
| Goal | Availability: exhaust resolver or authoritative server | Integrity: corrupt stored answers |
| Traffic | High rate of unique queries | A few forged responses timed to real queries |
| Prerequisite | Ability to send many queries | Ability to spoof a response that matches ID and port |
| Defence | Rate limits, NXDOMAIN cutting, Anycast | Randomisation, DNSSEC, source-port entropy |

A successful poisoning can itself enable denial of service, for example by pointing a victim's name at an invalid address. Both are covered operationally by secure resolver configuration; see [[Secure-DNS]] in Module 3.

## 5. DNS tunneling preview

DNS tunneling encodes data in DNS queries and responses, for example in long subdomain labels or TXT records, to carry a covert channel between a client and an attacker-controlled authoritative server. It is an availability-adjacent abuse because it consumes DNS resources, but its primary purpose is covert communication and data exfiltration. [[DNS-Tunneling]] develops the mechanism, detection through query-length and entropy analysis, and defences. Detection signals include unusually long labels, high-entropy subdomains, rare record types, and a single domain receiving many unique queries.

## 6. Weaknesses exploited

- Unique query names defeat caching, forcing repeated authoritative lookups.
- Negative answers can be large when DNSSEC is used.
- Resolvers that accept queries from anyone amplify the effect.
- Transaction IDs and source ports must be sufficiently random to prevent forged responses.
- DNS is often allowed through firewalls, which makes it attractive for covert channels.

## 7. Impact

- Slow or failing name resolution for legitimate users.
- Authoritative server CPU and bandwidth exhaustion, which can affect other zones on the same server.
- Resolver cache pollution if poisoning succeeds, leading to misdirected traffic.
- Data leakage if DNS tunneling is used.

## 8. Detection

- Ratio of NXDOMAIN replies to total replies.
- Count of unique queried names per domain per minute.
- Query rate to authoritative servers and cache-hit ratio at resolvers.
- Response size distribution, especially large negative answers.
- For tunneling: label length, character entropy, and query volume per domain.

Wireshark filters for a prepared capture:

```text
dns.flags.rcode == 3              // NXDOMAIN responses
dns.qry.name contains "example"   // a specific domain
dns.qry.type == 16                // TXT queries, often seen in tunneling
```

Suricata rule concept for a high rate of NXDOMAIN responses from a resolver you operate:

```text
alert udp 192.168.56.53 any -> any any (msg:"LAB High NXDOMAIN rate from resolver"; threshold: type both, track by_dst, count 50, seconds 10; sid:900080; rev:1;)
```

Purpose: alert when one lab resolver sends more than 50 responses to one destination in 10 seconds — a rough proxy for a flood. A more precise rule would inspect the RCODE field with DNS app-layer keywords. Privileges: read access to the interface. Expected output: alerts with destination address. Common error: a busy resolver naturally sends many responses; tune against a baseline. Verify with a prepared PCAP.

## 9. Prevention and mitigation

- Deploy response rate limiting at authoritative servers and resolvers.
- Implement NXDOMAIN cutting (RFC 8020) in resolver software.
- Use Anycast for authoritative service so a flood is spread across sites.
- Restrict recursive service to authorised clients; close open resolvers.
- Randomise transaction IDs and source ports; validate responses strictly.
- Deploy DNSSEC where the operational benefit outweighs the larger responses, and monitor negative-answer size.
- Monitor DNS logs as a security signal, not just an operational one.

Illustrative BIND options for a lab authoritative server:

```text
options {
    recursion no;
    rate-limit { responses-per-second 10; window 5; };
};
zone "lab.example" {
    type master;
    file "/etc/bind/db.lab.example";
};
```

`recursion no` makes the server authoritative-only, so it will not perform recursion for attackers; `rate-limit` reduces repeated identical responses. Warn: changing recursion affects clients that relied on the server; test in a lab, back up the configuration, validate with `named-checkconf`, and reload during a maintenance window.

## 10. Engineering depth and current practice

Large DNS operators treat authoritative service as critical infrastructure: Anycast distributes load, anycast plus RRL absorbs floods, and analytics watch query-name entropy in real time. The arms race has shifted from simple floods to random-subdomain attacks that are hard to distinguish from legitimate traffic because every query is unique and well-formed. DNSSEC is a double-edged control — it prevents poisoning but increases response size and CPU cost — so operators weigh it per zone. Secure transport options such as DNS-over-TLS and DNS-over-HTTPS remove UDP reflection for those clients but also reduce visibility for network defenders, an important trade-off when designing monitoring.

## 11. Related notes

- [[DNS-Amplification]] — using DNS as an amplifier.
- [[DNS-Cache-Poisoning]], [[DNS-Spoofing]] — integrity attacks on DNS.
- [[DNS-Tunneling]] — covert channels over DNS.
- [[Amplification-Attacks]], [[DDoS-Detection]].
- [[DNS]] and [[DNS-Services]] — fundamentals domain background.

## References

- [RFC 1034: Domain Names - Concepts and Facilities](https://www.rfc-editor.org/rfc/rfc1034) — IETF, 1987. Accessed 2026-11-23.
- [RFC 1035: Domain Names - Implementation and Specification](https://www.rfc-editor.org/rfc/rfc1035) — IETF, 1987. Accessed 2026-11-23.
- [RFC 8020: NXDOMAIN: There Really Is Nothing Underneath](https://www.rfc-editor.org/rfc/rfc8020) — IETF, 2016. Accessed 2026-11-23.
- [RFC 5452: Measures for Making DNS More Resilient against Forged Answers](https://www.rfc-editor.org/rfc/rfc5452) — IETF, 2009. Accessed 2026-11-23.
- [RFC 6891: Extension Mechanisms for DNS (EDNS(0))](https://www.rfc-editor.org/rfc/rfc6891) — IETF, 2013. Accessed 2026-11-23.
- [BIND 9 Configuration Reference](https://downloads.isc.org/isc/bind9/cur/9.19/doc/arm/html/reference.html) — Internet Systems Consortium, current. Accessed 2026-11-23.
