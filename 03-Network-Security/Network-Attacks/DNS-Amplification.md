---
title: DNS Amplification
aliases:
  - DNS Amplification Attack
  - Open Resolver Amplification
  - DNS Reflection Flood
tags:
  - network-security
  - denial-of-service
  - dns
  - amplification
type: attack-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# DNS Amplification

> [!info]+ Key idea
>
> A DNS amplification attack sends a small DNS query to an open resolver with the victim's address forged as the source. The resolver returns a much larger response to the victim, multiplying the attacker's bandwidth by the ratio of response bytes to request bytes — often tens of times.

## 1. What makes DNS useful for amplification

DNS (Domain Name System) translates names to addresses and is normally carried in UDP packets on port 53. Two properties make it a powerful reflector (a third party that unintentionally sends traffic to a victim):

- UDP is connectionless, so a reply goes to whatever source address appears in the packet. If that address is forged, the reply goes to the victim.
- Certain queries produce responses much larger than the request, especially queries for `ANY`, long `TXT` records, or DNSSEC-signed records with large RRsets.

Because the attacker sends only the small request, a modest botnet can generate a large flood. This is the mechanism introduced in [[Amplification-Attacks]] and [[Reflection-Attacks]] and measured in [[DoS-Fundamentals]].

> [!warning+] Authorised use only
>
> Checking a resolver must be done only for a server you own or are explicitly authorised to test. Never send test queries to public open resolvers. All examples here use invented lab addresses such as `192.168.56.53` and prepared captures.

## 2. Protocol background: DNS message fields

The DNS wire format is specified in RFC 1035, with RFC 1034 describing the overall design. No fields below are invented.

| Section | Field | Size | Relevance to amplification |
|---|---|---|---|
| Header | ID | 16 bits | Matches query to response; random in legitimate queries |
| Header | QR | 1 bit | 0 = query, 1 = response |
| Header | OPCODE | 4 bits | 0 = standard query |
| Header | RD | 1 bit | Recursion desired; set when asking a resolver to resolve on your behalf |
| Header | RA | 1 bit | Recursion available; set in responses from resolvers that recurse |
| Header | RCODE | 4 bits | 0 = no error, 3 = NXDOMAIN (see [[DNS-Attacks]]) |
| Header | QDCOUNT | 16 bits | Number of questions, usually 1 |
| Header | ANCOUNT | 16 bits | Number of answers — large values mean large responses |
| Header | NSCOUNT | 16 bits | Authority records |
| Header | ARCOUNT | 16 bits | Additional records; EDNS0 options appear here |
| Question | QNAME | variable | The name being queried; long labels increase query size somewhat |
| Question | QTYPE | 16 bits | `ANY` (255) or `TXT` (16) often yields big answers |
| Question | QCLASS | 16 bits | Normally `IN` (1) |
| Answer | NAME, TYPE, CLASS, TTL, RDLENGTH, RDATA | variable | RDATA carries the actual records that dominate response size |

The size difference comes from the answer section. A question naming a domain is small; the answer containing many resource records can be thousands of bytes. RFC 6891 (EDNS0) allows a client to advertise a larger UDP payload size (commonly 4096 bytes), which permits a larger response before truncation.

## 3. Open resolvers

A DNS resolver that performs recursive lookups for any client on the Internet is an open resolver. Recursion means the resolver does the full work of finding the answer, following referrals from root servers to authoritative servers. A recursion-free authoritative server only answers for zones it hosts and is a much weaker reflector.

An attacker prefers open resolvers because:

- They accept queries from arbitrary source addresses.
- They set the RD bit and perform recursion, generating work and often a large answer.
- They are widely deployed, including on poorly configured home routers and small-business servers.

Operators prevent abuse with `allow-recursion` or `allow-query-cache` restrictions so recursion is offered only to their own address ranges. The same setting prevents the server from being used in an attack.

## 4. Normal versus abnormal flow

```mermaid
sequenceDiagram
    participant C as Legitimate client
    participant R as Open resolver
    participant B as Bot with spoofing ability
    participant V as Victim
    C->>R: Query for lab.example (source = C, 60 bytes)
    R-->>C: Answer (source = R, 200 bytes)
    Note over C,R: Normal, balanced exchange
    B->>R: ANY query, forged source = V (60 bytes)
    Note over R: Resolver believes V asked
    R-->>V: Large answer (3000 bytes)
    B->>R: Another forged query (60 bytes)
    R-->>V: Another large answer (3000 bytes)
```

Normally the requester and the answer recipient are the same machine. In the abnormal flow the requester is a bot, but the answer goes to an unrelated victim. A defender at the victim sees unsolicited DNS responses from many resolvers it never contacted.

## 5. Mechanism and calculation

The attack chain:

1. The attacker identifies open resolvers (defensively, an operator checks their own with `dig`).
2. A bot crafts a DNS query whose IP source address is the victim's address (see [[IP-Spoofing]]).
3. The resolver answers the query and sends the response to the source address — the victim.
4. Repeated by many bots and many resolvers, the responses saturate the victim's link.

Illustrative lab calculation:

```text
Query size (QNAME + header + EDNS0 OPT): 60 bytes
Response size (ANY with several TXT records): 3000 bytes
Amplification ratio = 3000 / 60 = 50x

One bot generating 2 Mbps of 60-byte queries:
  query rate = 2,000,000 / (60 x 8) ~ 4167 queries/s
  response bandwidth at victim = 4167 x 3000 x 8 = 100 Mbps

20 such bots -> 2000 Mbps = 2 Gbps at the victim
Victim link = 1 Gbps -> link saturated
```

A second calculation shows why packet rate also matters:

```text
At the victim: 83,333 responses/s of 3000 bytes = 2000 Mbps (bandwidth-bound)
If the response were 200 bytes, the same bps would need 1,250,000 pps (pps-bound)
```

The defender must watch both bps and pps, as described in [[DoS-Fundamentals]].

## 6. Weaknesses exploited

- The IP source address is not authenticated by default, so a bot can impersonate the victim.
- Open recursion lets strangers generate large answers.
- Large RDATA in DNSSEC-signed zones and `ANY` queries increases the response-to-request ratio.
- Victim networks often accept unsolicited UDP responses without checking whether a matching query was sent.

## 7. Impact

- Saturation of the victim's Internet link and firewall session table.
- CPU load on DNS infrastructure if the victim runs its own resolvers.
- Loss of service for legitimate users, including users who rely on DNS to reach the victim.
- Collateral load on the open resolvers, which may degrade service for their real customers.

## 8. Detection

Signals visible at the victim and at the resolver:

- A spike in UDP source port 53 traffic arriving at the victim, especially responses with a high ANCOUNT.
- Queries of type `ANY` or for unusual record types far above baseline at a resolver you operate.
- A high ratio of responses to requests, the signature of reflection.
- Many different resolver addresses sending unsolicited answers.

Wireshark display filters for a prepared capture:

```text
udp.srcport == 53                 // DNS responses arriving
dns.flags.response == 1           // only responses
dns.qry.type == 255               // ANY queries
dns.count.answers > 5             // large responses
```

Suricata rule concept: alert on many `ANY` queries to a resolver you own.

```text
alert udp any any -> 192.168.56.53 53 (msg:"LAB Possible DNS amplification query flood"; threshold: type both, track by_src, count 30, seconds 5; sid:900030; rev:1;)
```

Purpose: alert when one source sends more than 30 DNS queries in 5 seconds. The rule uses a rate threshold rather than trying to decode a specific query type; in production you would refine it with DNS app-layer keywords and a whitelist for your own monitoring systems. Privileges: read access to the interface. Expected output: an alert with source address. Common error: legitimate caching servers can exceed this rate; tune against a baseline. Verify with a prepared PCAP.

## 9. Prevention and mitigation

- Stop being a reflector: restrict recursion to authorised clients. Example BIND configuration for a lab resolver:

```text
options {
    recursion yes;
    allow-recursion { 192.168.56.0/24; 10.0.0.0/8; };
    allow-query-cache { 192.168.56.0/24; 10.0.0.0/8; };
    rate-limit { responses-per-second 10; window 5; };
};
```

`allow-recursion` limits recursive service to the listed ranges, and `rate-limit` enables DNS Response Rate Limiting (RRL) to reduce identical responses to a single destination. Take a configuration backup and restart DNS during a maintenance window; verify with `named-checkconf` and by querying from an authorised and an unauthorised lab address.

- Stop spoofed packets leaving your network: apply ingress and egress filtering (RFC 2827). Illustrative Cisco IOS ACL on a lab edge interface, dropping packets whose source is not in the lab range:

```cisco
ip access-list extended LAB-ANTISPOOF
 permit ip 192.168.56.0 0.0.0.255 any
 deny ip any any log
!
interface GigabitEthernet0/0
 ip access-group LAB-ANTISPOOF in
```

Warn: this is access-affecting. Ensure the correct subnet is permitted or you will cut off management access; rollback is `no ip access-group LAB-ANTISPOOF in`. Verify with `show access-lists` counters and a test from an allowed lab host.

- Protect the victim: use Anycast distribution, sufficient link capacity, upstream filtering, and scrubbing, as described in [[DDoS-Mitigation]].
- Reduce response size: limit `ANY` responses and avoid unnecessary large DNSSEC records where operationally acceptable, understanding that DNSSEC security benefits must be weighed against abuse potential.

## 10. Engineering depth and current practice

Operators of large resolvers use RRL, anycast, and close monitoring of query type distribution. The arms race includes "DNS water torture" attacks (random subdomains to force authoritative servers to generate NXDOMAIN answers), covered in [[DNS-Attacks]]. Modern deployments also consider DNS-over-TLS and DNS-over-HTTPS, which remove UDP reflection for those connections but introduce different availability concerns. Anti-spoofing remains the most effective structural defence: if source addresses cannot be forged, reflection attacks disappear at the source. This requires cooperation across Internet service providers, which is why BCP 38/RFC 2827 remains a recurring industry recommendation.

## 11. Related notes

- [[Amplification-Attacks]], [[Reflection-Attacks]] — the general mechanisms.
- [[IP-Spoofing]] — the required source-address forgery.
- [[NTP-Amplification]] — the analogous time-server attack.
- [[DNS-Attacks]] — NXDOMAIN floods, cache poisoning, and tunneling preview.
- [[DDoS-Detection]], [[DDoS-Mitigation]] — detection and defence.
- [[DNS]] and [[DNS-Services]] — protocol foundations in the fundamentals domain.

## References

- [RFC 1034: Domain Names - Concepts and Facilities](https://www.rfc-editor.org/rfc/rfc1034) — IETF, 1987. Accessed 2026-11-23.
- [RFC 1035: Domain Names - Implementation and Specification](https://www.rfc-editor.org/rfc/rfc1035) — IETF, 1987. Accessed 2026-11-23.
- [RFC 6891: Extension Mechanisms for DNS (EDNS(0))](https://www.rfc-editor.org/rfc/rfc6891) — IETF, 2013. Accessed 2026-11-23.
- [RFC 2827: Network Ingress Filtering](https://www.rfc-editor.org/rfc/rfc2827) — IETF, 2000. Accessed 2026-11-23.
- [BIND 9 Configuration Reference](https://downloads.isc.org/isc/bind9/cur/9.19/doc/arm/html/reference.html) — Internet Systems Consortium, current. Accessed 2026-11-23.
- [CISA Secure by Design](https://www.cisa.gov/securebydesign) — CISA, current. Accessed 2026-11-23.
