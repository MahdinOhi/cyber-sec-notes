---
title: DNS Cache Poisoning
aliases:
  - DNS Cache Poisoning
  - DNS Resolver Poisoning
  - Kaminsky Attack
tags:
  - network-security
  - dns
  - spoofing
  - cache
type: attack-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# DNS Cache Poisoning

> [!info]+ Key idea
>
> DNS cache poisoning inserts a false record into a recursive resolver's cache so that many users are redirected at once. Unlike [[DNS-Spoofing]], which targets one victim's queries, poisoning the resolver weaponises the shared cache and can affect every client that trusts it.

> [!warning]+ Authorized use only
>
> Poison only a resolver you own in an isolated lab (for example a BIND instance on `192.168.56.53`). Never attempt to poison a public or third-party resolver. Demonstrations here use a deliberately weakened lab resolver for learning; production resolvers use randomisation and DNSSEC that make this far harder.

## What DNS cache poisoning is

A recursive DNS resolver caches answers so it does not repeat the full lookup for every client. If an attacker can make the resolver store a false answer, all clients that ask for that name receive the forged data until the cache entry expires.

The classic attack, publicised by Dan Kaminsky in 2008, targeted the resolver's cache with forged replies that included additional records for the authoritative name servers of a domain. By poisoning the NS records for a whole zone, the attacker could redirect all names under that domain without guessing each hostname.

## Prerequisites

- DNS resolution, recursion, and caching, from [[DNS]].
- DNS message format and resource records, from [[DNS-Enumeration]].
- UDP behaviour, from [[UDP]].
- The on-path variant in [[DNS-Spoofing]].
- Randomness concepts: transaction IDs and source ports.

## Network layer and protocol

DNS cache poisoning is an application-layer attack on the resolver. The forged packets are UDP datagrams sent to the resolver's ephemeral source port, disguised as replies from an authoritative server.

### DNS header fields central to poisoning (RFC 1035)

| Field | Size (bits) | Role |
|---|---|---|
| ID | 16 | Transaction ID; older resolvers used predictable values, making guessing feasible |
| Flags | 16 | QR must be 1 (reply); AA indicates authoritative answer |
| QDCOUNT | 16 | Number of questions (normally 1) |
| ANCOUNT | 16 | Number of answers |
| NSCOUNT | 16 | Number of authority records; the Kaminsky attack abuses this |
| ARCOUNT | 16 | Number of additional records; also abused to inject glue |

A resource record contains NAME, TYPE, CLASS, TTL, RDLENGTH, RDATA. The TTL controls how long the poisoned entry persists.

### The guessing problem

For a forged reply to be accepted, it must match:

- The 16-bit transaction ID (65,536 possibilities).
- The destination UDP port (the resolver's source port; historically often fixed at 53, now randomised).
- The question section (name and type).

Modern resolvers randomise both the ID and the source port, giving roughly 2^32 combinations, and use 0x20 encoding (randomising letter case in the query name) for additional entropy. These measures are described in RFC 5452 and are why the classic attack is largely historical on patched software.

## Communication flow

```mermaid
sequenceDiagram
    participant Attacker as "Lab attacker 192.168.56.20"
    participant Resolver as "Lab resolver 192.168.56.53"
    participant Auth as "Authoritative server (lab)"
    participant Client as "Lab client 192.168.56.10"
    Note over Attacker,Resolver: "Race with many forged replies"
    Client->>Resolver: "A query for www.lab.example.internal"
    Resolver->>Auth: "Recursive query with random ID and port"
    Attacker->>Resolver: "Many forged replies with guessed IDs/ports"
    Note over Resolver: "One guess matches, forged answer cached"
    Resolver-->>Client: "Forged answer pointing to attacker IP"
    Note over Client: "All future clients get the cached false record"
```

In a lab demonstration the resolver is configured with weak randomness so the guessing succeeds quickly. On a patched resolver the forged replies almost never match, and the legitimate answer wins. The diagram shows why volume matters: the attacker sends many guesses hoping one arrives with the right ID and port before the real answer.

## Normal versus abnormal flow

Normal: a resolver sends one query with a random ID and port, receives one matching reply from the authoritative server, and caches the answer with a reasonable TTL. Abnormal: a flood of replies with varying IDs and ports, answers pointing to unexpected IPs, and authority/additional sections containing records the authoritative server never sent.

## Attack mechanism

1. Trigger the resolver to query a name under a domain you control in the lab (so you know a query is coming).
2. Send a burst of forged UDP replies to the resolver's source port, varying the transaction ID and carrying a forged answer plus NS/glue records pointing to the attacker.
3. If a forged reply matches the ID, port, and question, the resolver accepts and caches it.
4. All clients that query the resolver now receive the false mapping.
5. Maintain the poison until the TTL expires or flush it.

The security weakness is the lack of cryptographic validation in traditional DNS: acceptance is based on matching transient values, not on a signature. DNSSEC fixes this by signing records so forged answers fail validation.

## Security weakness and root cause

- DNS replies historically relied only on a 16-bit ID and predictable ports for authenticity.
- Glue and additional records are accepted and cached even when they are not directly relevant to the question, which enabled zone-wide poisoning.
- Cache sharing amplifies a single mistake into many victims.

## Impact

- Mass redirection of users to attacker infrastructure for phishing or malware.
- Email interception if MX records are poisoned.
- Disruption of name resolution for a whole organization.
- Loss of trust in DNS and downstream services that depend on it.
- The effect persists until cache entries expire or are flushed.

## Detection methods

- Monitor resolvers for floods of replies with mismatched or varying transaction IDs and ports.
- Alert on sudden changes in cached records, especially NS and glue records for a domain.
- Compare cached answers against authoritative servers periodically.
- Track answer TTLs that are unusually long.
- Deploy DNSSEC validation, which causes forged answers to be rejected and logged.
- Correlate with [[DNS-Spoofing]] and scan-style anomalies.

Lab capture filters:

```bash
# Watch all DNS traffic at the lab resolver
sudo tcpdump -i eth0 -n 'port 53'

# Look for replies with suspiciously high rate (use Wireshark for deeper stats)
sudo tcpdump -i eth0 -n 'udp port 53 and udp[8] & 0x80 != 0' -c 100
```

Wireshark display filters: `dns.flags.response == 1` for replies, `dns.id == 0x1234` to track a specific ID, and `dns.resp.ttl > 86400` for unusually long TTLs.

## Prevention and mitigation

- Source-port randomisation and transaction-ID randomisation (RFC 5452).
- 0x20 case encoding of query names for extra entropy.
- DNSSEC validation so forged answers are cryptographically rejected.
- Restrict recursion to authorized clients and disable it on authoritative-only servers.
- Keep resolver software patched; historical vulnerabilities made guessing far easier.
- Limit cache acceptance of unrelated additional records where the implementation allows it.
- Monitor and alert on cache changes and reply floods.

## Authorized lab example

Assume a lab BIND resolver at `192.168.56.53` deliberately configured for a teaching scenario with weak randomness, and a lab attacker at `192.168.56.20`. Use a domain you control, such as `lab.example.internal`.

```bash
# 1) Verify current cached answer on the lab resolver (from a lab client)
dig @192.168.56.53 www.lab.example.internal A +noall +answer

# 2) Inspect transaction IDs and source ports during a controlled query
sudo tcpdump -i eth0 -n 'host 192.168.56.53 and port 53'

# 3) Illustrative Scapy sketch: send forged replies with varying IDs (lab only)
sudo python3 -c "from scapy.all import IP, UDP, DNS, DNSRR, send; \
[send(IP(src='203.0.113.53', dst='192.168.56.53')/UDP(sport=53, dport=53000)/DNS(id=i, qr=1, aa=1, qd=DNSQR(qname='www.lab.example.internal'), an=DNSRR(rrname='www.lab.example.internal', type='A', ttl=600, rdata='192.168.56.20'))) for i in range(1000)]"

# 4) Recheck the cached answer and then flush the resolver cache
dig @192.168.56.53 www.lab.example.internal A +noall +answer
sudo rndc flush
```

Purpose: step 1 records the legitimate answer. Step 2 shows the query ID and source port the resolver uses. Step 3 is an illustrative Scapy sketch that sends forged replies with many IDs; in a real lab you would learn the actual ephemeral port from step 2 and target it, and use addresses from the documentation range `203.0.113.0/24` for the pretend authoritative server. Step 4 checks whether the cache changed and then flushes it with `rndc flush` on the lab resolver.

Expected output (illustrative): on a deliberately weakened lab resolver, the final `dig` may return `192.168.56.20`; on a properly configured resolver, the legitimate answer remains. Errors: "rndc: command not found" means BIND tools are missing; "connection refused" on port 53 means the resolver is not running; "Permission denied" means use `sudo` for raw packets.

Verification: capture step 3 and confirm many replies with different IDs; confirm that after `rndc flush` the resolver re-queries and returns the legitimate answer.

## Limitations and misconceptions

- The classic Kaminsky-style poisoning is largely historical on fully patched, randomised resolvers; treat it as a lesson in why randomness and DNSSEC matter.
- DNSSEC only helps where the zone is signed and the validator is enabled end to end.
- Poisons are temporary: TTL expiry or a cache flush removes them.
- This is distinct from [[DNS-Spoofing]], which forges answers to one victim without poisoning shared state.

## Relationship to the rest of this module

DNS cache poisoning is the resolver-centric counterpart of [[DNS-Spoofing]]. It relates to [[Amplification-Attacks]] (which also abuse DNS) and to the secure-DNS defenses in Module 3. [[DNS-Enumeration]] explains the record structure used here.

## References

- [RFC 1035: Domain Names - Implementation and Specification](https://www.rfc-editor.org/rfc/rfc1035) — IETF, 1987. Accessed 2026-11-23.
- [RFC 5452: Measures for Making DNS More Resilient against Forged Answers](https://www.rfc-editor.org/rfc/rfc5452) — IETF, 2009. Accessed 2026-11-23.
- [RFC 6840: Clarifications and Implementation Notes for DNS Security (DNSSEC)](https://www.rfc-editor.org/rfc/rfc6840) — IETF, 2013. Accessed 2026-11-23.
- [ISC BIND 9 Administrator Reference Manual](https://kb.isc.org/docs/bind-9-administrator-reference-manual) — Internet Systems Consortium, version 9.x. Accessed 2026-11-23.
- [Wireshark Display Filter Reference: DNS](https://www.wireshark.org/docs/dfref/d/dns.html) — Wireshark, current. Accessed 2026-11-23.
- [MITRE ATT&CK: Adversary-in-the-Middle (T1557)](https://attack.mitre.org/techniques/T1557/) — MITRE, current. Accessed 2026-11-23.
