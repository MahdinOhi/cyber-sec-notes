---
title: Routing Protocol Attacks
aliases:
  - IGP Attacks
  - OSPF and RIP Attacks
  - Routing Authentication
tags:
  - network-security
  - routing
  - ospf
  - protocol-attack
type: attack-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Routing Protocol Attacks

> [!info]+ Key idea
>
> Interior gateway protocols such as OSPF, RIP, and EIGRP exchange reachability information between routers inside an organisation. If an attacker can join that exchange, they can inject false routes, change metrics, or flood the routing table — causing traffic to be intercepted, diverted, or dropped. Authentication and passive interfaces are the core defences.

## 1. Scope

This note covers attacks on interior gateway protocols (IGPs): OSPF (Open Shortest Path First, RFC 2328), RIP (Routing Information Protocol, RFC 2453), and EIGRP (a Cisco protocol). External routing and BGP-specific threats are in [[BGP-Security-Threats]]. [[OSPF]], [[RIP]], and [[Dynamic-Routing]] in the fundamentals domain explain normal operation.

An attacker usually needs either physical or logical access to the routing domain, or the ability to send packets to a router's control plane. This makes IGP attacks more of an insider or lateral-movement concern than Internet-wide threats; see [[Lateral-Movement]].

> [!warning+] Authorised use only
>
> Routing changes can break a network. Perform any exercise in a lab or simulator with private AS numbers and ranges. Never inject routes into a production or shared network.

## 2. OSPF message fields

OSPF packets have a common header (RFC 2328). No fields below are invented.

| Field | Size | Meaning | Relevance to attacks |
|---|---|---|---|
| Version | 1 byte | OSPF version, 2 for IPv4 | Must match to form adjacency |
| Type | 1 byte | 1 Hello, 2 Database Description, 3 Link State Request, 4 Link State Update, 5 Link State Ack | Hellos form adjacencies; LSAs carry routes |
| Packet Length | 2 bytes | Total length | Parsing |
| Router ID | 4 bytes | Identifies the sending router | Spoofable without authentication |
| Area ID | 4 bytes | OSPF area | Must match on a link |
| Checksum | 2 bytes | Header integrity | Caught by standard checksums |
| Authentication Type | 2 bytes | 0 none, 1 simple password, 2 cryptographic | Determines whether forged packets can be accepted |
| Authentication Data | 8 bytes | Password or digest data | Weak or absent authentication is the core weakness |

Link State Advertisements (LSAs) describe routers, networks, and metrics. An attacker who can inject an LSA can make a router appear to be the best path to a destination.

### 2.1 RIP and EIGRP fields

RIP (RFC 2453) uses UDP port 520 and messages containing a command (request or reply), version, address family, address, and metric (hop count). A forged RIP reply can install a route with a low hop count. EIGRP uses IP protocol 88 and relies on neighbour relationships and a metric based on bandwidth and delay; it also supports authentication.

## 3. Attack techniques

### 3.1 Adjacency spoofing

An attacker sends OSPF Hello packets to form an adjacency with a router. Once adjacent, the attacker can participate in the link-state database and inject LSAs. Without authentication, the router accepts a neighbour based on Hello contents such as area ID and hello/dead intervals.

### 3.2 LSA injection and metric manipulation

A forged LSA can advertise a low-cost path to a network, causing routers to send traffic through the attacker. An attacker can also advertise a route to a network they do not own (black hole) or make the attacker appear to be the best path to a default route. With OSPF's shortest-path calculation, small metric changes can redirect large amounts of traffic.

### 3.3 LSA flooding and database overload

Flooding many LSAs, or repeatedly aging and re-advertising them, forces routers to recompute shortest paths and consume CPU and memory. This is a routing-control-plane denial of service, related to [[Resource-Exhaustion]].

### 3.4 RIP poisoning and EIGRP abuse

A forged RIP reply with a low metric can insert a false route quickly; RIP's lack of authentication in version 1 and slow convergence make it particularly weak. EIGRP attacks similarly target neighbour relationships and metrics, though its authentication options reduce the risk when configured.

```mermaid
flowchart LR
    R1["Router R1<br/>legitimate"] <-->|"OSPF Hello / LSA"| R2["Router R2<br/>legitimate"]
    A["Attacker on lab subnet"] -->|"forged Hello"| R2
    A -->|"forged LSA with low cost"| R2
    R2 -->|"updated routing table"| T["Traffic now sent via attacker"]
    AUTH["Authentication + passive interfaces"] -.->|"blocks forged packets"| R2
```

The diagram shows the attack path: forged Hello packets create an adjacency, then forged LSAs influence the routing table. The dotted line is the defence — authentication prevents the forged packets from being accepted.

## 4. Illustrative metric calculation

All numbers are invented lab examples.

```text
OSPF cost is derived from interface bandwidth; higher bandwidth -> lower cost.
Legitimate path: R1 -> R2 -> destination, total cost = 10 + 10 = 20
Attacker advertises direct path with cost = 1
Routers recompute shortest path and choose the attacker's path.
```

```text
LSA flood: if a router can process 200 LSA updates/s and an attacker sends
1,000/s, the queue grows and shortest-path recalculations lag, delaying
convergence. CPU utilisation of the routing process rises sharply.
```

## 5. Normal versus abnormal behaviour

Normal IGP behaviour shows stable neighbour adjacencies, slow LSA changes, and predictable routing tables. Abnormal signs include:

- New or unexpected neighbours, especially from access-layer ports.
- Frequent adjacency flapping and repeated LSA flooding.
- Routes pointing to unexpected next hops.
- CPU spikes on routers' routing processes.
- Authentication failures in router logs.

## 6. Weaknesses exploited

- OSPF and RIP originally offered weak or no authentication; simple passwords are sent in clear text when type 1 is used.
- Routers trust routing updates from any peer on the segment.
- Dynamic routing protocols listen on multicast addresses by default, so an attacker on the same VLAN can reach them.
- Redistribution between protocols can spread a false route widely if not filtered.

## 7. Impact

- Traffic interception and man-in-the-middle attacks against traffic leaving the local network.
- Denial of service through black-holed routes or routing-process overload.
- Network-wide instability and slow convergence, affecting all services.
- Propagation of false routes into BGP if redistribution is not controlled, amplifying the damage.

## 8. Detection

- Router logs: adjacency changes, authentication failures, LSA count anomalies.
- Routing table monitoring: unexpected next hops, default routes, or metric changes.
- Control-plane telemetry: CPU utilisation, LSA flood queues, and protocol packet counts.
- IDS rules for unexpected protocol traffic, for example OSPF Hellos originating from access ports.

Wireshark filters on a prepared capture:

```text
ospf                                 // OSPF packets
ospf.msgtype == 1                    // Hellos
ospf.lsa                             // LSAs
rip                                  // RIP packets
```

Suricata rule concept for OSPF Hellos from an unauthorised source in the lab:

```text
alert ip any any -> 224.0.0.5 any (msg:"LAB Unexpected OSPF Hello source"; content:"|01|"; depth:1; sid:900120; rev:1;)
```

Purpose: alert on IP packets addressed to the OSPF all-routers multicast group with a first byte suggesting a Hello. This is a coarse concept; production rules should parse OSPF fields and use an allowlist of legitimate router addresses. Privileges: read access to the interface. Expected output: alerts with source address. Common error: legitimate DR/BDR elections produce multicast Hellos; whitelist known routers. Verify with a lab capture.

## 9. Prevention and mitigation

- Enable cryptographic authentication. OSPF supports MD5 (RFC 2328) and HMAC-SHA (RFC 5709); use HMAC-SHA where supported. RIP version 2 supports MD5 authentication. EIGRP supports HMAC-SHA.
- Use passive interfaces so routing Hellos are sent only on router-to-router links, not on user-facing VLANs.
- Apply route filters and prefix lists to limit which routes can be accepted or redistributed.
- Use access control lists to permit routing protocol traffic only from known neighbours.
- Enable control-plane policing to protect the router CPU from floods.
- Monitor adjacencies and routing tables as security signals.

Illustrative Cisco IOS OSPF configuration for a lab:

```cisco
key chain LAB-OSPF-KEYS
 key 1
  key-string Lab-Only-Password-123
!
router ospf 10
 area 0 authentication message-digest
 passive-interface default
 no passive-interface GigabitEthernet0/0
 network 192.168.56.0 0.0.0.255 area 0
!
interface GigabitEthernet0/0
 ip ospf message-digest-key 1 md5 Lab-Only-Password-123
```

Purpose: enable MD5 authentication on OSPF area 0, make all interfaces passive by default, and enable OSPF only on the router-to-router interface. The key string is a lab-only dummy credential. Privileges: privileged configuration mode. Warn: mismatched keys or a missed `no passive-interface` will break adjacencies and isolate the router; take a backup, apply during a lab window, and revert with `no area 0 authentication message-digest` if needed. Prefer HMAC-SHA where both platforms support it because MD5 is legacy. Verify with `show ip ospf neighbor` and `show ip route`.

## 10. Lessons from incidents and engineering practice

Routing incidents — most famously BGP hijacks and large route leaks — have repeatedly shown that authentication alone is insufficient: misconfiguration, overly broad redistribution, and missing filters cause more outages than deliberate attacks. The same lesson applies to IGPs. A router with authentication enabled but every interface participating in OSPF is still exposed to any device on a user VLAN. Defence in depth means combining authentication, passive interfaces, strict filtering, control-plane protection, and monitoring. Operationally, changes to routing should follow a review process with rollback, because a single wrong LSA or filter can affect an entire network. Where routing runs over a shared or untrusted medium, protecting the packets cryptographically is essential; otherwise, the protocol's trust assumptions no longer hold.

## 11. Related notes

- [[BGP-Security-Threats]] — external routing threats and RPKI.
- [[OSPF]], [[RIP]], [[Dynamic-Routing]], [[Routing-Tables]] — fundamentals domain background.
- [[Resource-Exhaustion]] — control-plane CPU and memory impact.
- [[Lateral-Movement]] — how an attacker reaches the routing domain.
- [[Secure-Routing]] — planned Module 3 defence detail.

## References

- [RFC 2328: OSPF Version 2](https://www.rfc-editor.org/rfc/rfc2328) — IETF, 1998. Accessed 2026-11-23.
- [RFC 5709: OSPFv2 HMAC-SHA Cryptographic Authentication](https://www.rfc-editor.org/rfc/rfc5709) — IETF, 2010. Accessed 2026-11-23.
- [RFC 2453: RIP Version 2](https://www.rfc-editor.org/rfc/rfc2453) — IETF, 1998. Accessed 2026-11-23.
- [RFC 5082: The Generalized TTL Security Mechanism (GTSM)](https://www.rfc-editor.org/rfc/rfc5082) — IETF, 2007. Accessed 2026-11-23.
- [Cisco IOS Security Configuration Guide](https://www.cisco.com/) — Cisco Systems, current. Accessed 2026-11-23.
- [NIST SP 800-41 Rev. 1: Guidelines on Firewalls and Firewall Policy](https://doi.org/10.6028/NIST.SP.800-41r1) — NIST, 2009. Accessed 2026-11-23.
