---
title: Denial-of-Service Fundamentals
aliases:
  - DoS Fundamentals
  - Availability Attacks
  - Denial of Service Basics
tags:
  - network-security
  - denial-of-service
  - availability
  - attack-classification
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Denial-of-Service Fundamentals

> [!info]+ Key idea
>
> A denial-of-service (DoS) attack consumes a finite resource — link bandwidth, packets per second, memory, state-table entries, or application work — faster than the target can replenish or process it, so legitimate users lose service. The three practical classes are volumetric, protocol, and application-layer attacks, measured respectively in bits per second, packets per second, and requests per second.

## 1. What denial of service means

Availability (the "A" in the confidentiality, integrity, availability triad) means a system is ready for use when an authorised user needs it. A denial-of-service attack deliberately breaks that promise. It does not usually steal data or change data; instead it makes a service slow, unreliable, or completely unreachable.

> [!warning+] Scope and safety
>
> This note explains attacks so you can recognise, measure, and defend against them. It does not contain instructions for flooding public systems. All numbers are illustrative lab examples using private ranges such as `192.168.56.0/24`. Any test traffic stays inside an isolated VM network or a prepared packet capture.

A single machine launching an attack is called a DoS attack. When many machines coordinate, it is a distributed denial-of-service (DDoS) attack, documented in [[Distributed-Denial-of-Service]]. The underlying resource-exhaustion idea is the same; distribution changes the scale and the defence.

## 2. The resource model: why any service can be exhausted

Every networked service has a set of finite resources. An attacker does not need a bug in the software to cause a denial of service; they only need a path that consumes more of a resource than the system has.

- Network link capacity, measured in bits per second (bps).
- Packet-processing capacity, measured in packets per second (pps), limited by router forwarding engines, interrupt handling, and table lookups.
- Connection state, such as the TCP half-open queue, firewall connection-tracking tables, and NAT translation tables.
- Host memory and CPU, consumed by buffers, reassembly tables, encryption, and application logic.
- Application capacity, such as database connections, thread pools, and expensive request handlers.

A useful mental model is a bucket with a small drain. Legitimate traffic fills the bucket slowly and the drain keeps up. Attack traffic fills it faster than the drain. Once the bucket overflows, new work is dropped, delayed, or rejected. Different attacks target different buckets, which is why a defence that fixes one class (for example a bigger pipe) may do nothing for another class (for example a slow application query).

## 3. The three attack classes

### 3.1 Comparison

| Class | Typical layer | Resource targeted | Main metric | Common examples | Primary defence |
|---|---|---|---|---|---|
| Volumetric | 3–4 (network/transport) | Link bandwidth | bps | [[UDP-Flood]], [[ICMP-Flood]], [[DNS-Amplification]], [[NTP-Amplification]] | Capacity, Anycast, upstream filtering, scrubbing |
| Protocol | 3–4 (network/transport) | State tables and stack implementation | pps | [[SYN-Flood]], fragmented-packet attacks, [[ICMP-Abuse]] | SYN cookies, rate limits, stack hardening, ACLs |
| Application layer | 7 (application) | Application and database work | requests/s | [[HTTP-Flood]], [[Application-Level-DoS]] | WAF, caching, per-user rate limits, bot filtering |

A real incident can combine all three. A campaign may start with a volumetric burst, continue with a protocol attack that exhausts firewall state, and finish with a low-rate application attack that is hard to distinguish from real users.

### 3.2 Volumetric attacks

Volumetric attacks try to fill the link with more bits than it can carry. The attacker sends large volumes directly from bots, or more efficiently uses reflection and amplification so that third-party servers send the traffic to the victim. [[Amplification-Attacks]] and [[Reflection-Attacks]] cover the mechanisms in depth. The key quantity is the amplification ratio:

```text
Amplification ratio = response bytes sent to victim / request bytes sent by attacker
```

If a 60-byte request produces a 3,000-byte response, the ratio is 3,000 / 60 = 50. The attacker supplies 2% of the traffic and the reflector supplies 98%. This is why a small botnet can saturate a large link.

### 3.3 Protocol attacks

Protocol attacks abuse the behaviour of a protocol implementation rather than simply filling the pipe. The classic example is the TCP SYN flood ([[SYN-Flood]]), where an attacker sends many SYN segments and never completes the handshake, filling the half-open connection queue. Other examples include malformed or overlapping fragments ([[Fragmentation-Based-Attacks]]) that force a host to spend CPU and memory on reassembly, and ICMP-based abuses ([[ICMP-Abuse]]).

These attacks are measured in packets per second because the limiting factor is often the number of packets a device can inspect or the number of state entries it can hold. A small link can still be overwhelmed if the packets are tiny and the state table is small.

### 3.4 Application-layer attacks

Application-layer attacks send requests that look like normal user traffic but are expensive to serve. A search request, a login with a slow password hash, or a report that runs a complex database query can consume far more server CPU than a simple static page fetch. Slowloris-style attacks open many connections and keep them alive by sending headers slowly, exhausting the web server's connection slots with very little bandwidth.

Because the traffic is well-formed and often comes from real browsers in a botnet, these attacks are the hardest to detect. [[HTTP-Flood]] and [[Application-Level-DoS]] explain them in detail.

## 4. Packet fields that matter in DoS

The IP header (RFC 791) and transport headers (RFC 793, RFC 768) contain the fields an attacker controls and a defender inspects. Nothing in this table is invented; these are the standard fields used throughout this series.

### 4.1 IPv4 header fields relevant to flooding and filtering

| Field | Size | Role in DoS analysis |
|---|---|---|
| Version / IHL | 4 bits each | Confirms IPv4 and header length; options change the length |
| Total Length | 16 bits | Used to identify tiny (high pps) or maximum-size (high bps) packets |
| Identification | 16 bits | Used in fragmentation and reassembly attacks |
| Flags / Fragment Offset | 3 + 13 bits | MF and offset reveal fragmented or overlapping traffic |
| Time to Live | 8 bits | Low TTL can indicate forged packets or traceroute-like behaviour |
| Protocol | 8 bits | 6 = TCP, 17 = UDP, 1 = ICMP; selects the defence path |
| Source Address | 32 bits | Spoofed in reflection attacks; validated by ingress filtering |
| Destination Address | 32 bits | Often a single victim address or a broadcast address in historical attacks |

### 4.2 Transport fields

| Protocol | Field | Relevance |
|---|---|---|
| TCP | Source port, destination port, sequence number, flags, window, options | SYN/finish flags drive state-machine attacks; sequence numbers matter in spoofing |
| UDP | Source port, destination port, length, checksum | Connectionless, so source addresses are easy to forge; reflection relies on this |
| ICMP | Type, code, identifier, sequence | Echo request/reply used in historical floods and amplification |

## 5. Normal versus abnormal flow

A normal client-server exchange is balanced. A client sends a small request, the server sends a proportionally larger response, and connections are completed and closed at a reasonable rate.

```mermaid
flowchart LR
    C["Legitimate client"] -->|"small request"| S["Server"]
    S -->|"proportional response"| C
    B["Bot"] -->|"spoofed request: source = victim"| R["Open reflector"]
    R -->|"large response"| V["Victim"]
    B2["Bot 2"] -->|"SYN, no final ACK"| FW["Firewall state table"]
    FW -->|"half-open entry"| Q[("Backlog queue fills")]
```

In the upper path, traffic is symmetrical and completes. In the lower paths, the attacker either redirects a large response to the victim (reflection/amplification) or leaves protocol state half-finished so the queue fills. The defender's job is to spot the imbalance: too many responses arriving from servers the victim never contacted, or too many connections stuck in an intermediate state.

## 6. Illustrative capacity calculations

All figures below are invented lab numbers used to show the method, not measurements of a real event.

### 6.1 Bandwidth saturation

Assume a lab target link of 1 Gbps with a normal baseline of 150 Mbps.

```text
Available headroom = 1000 - 150 = 850 Mbps
Direct bot capacity = 200 bots x 2 Mbps each = 400 Mbps   (not enough alone)
Reflector contribution = 20 reflectors x 40 Mbps each = 800 Mbps
Total arriving traffic = 400 + 800 = 1200 Mbps > 1000 Mbps link
Result: at least 200 Mbps of traffic is dropped; legitimate sessions suffer loss.
```

### 6.2 Packets per second versus bits per second

A router may forward 1 Gbps of large packets but far less than 1 Gbps of tiny packets because each packet costs lookups and interrupts. For 64-byte Ethernet frames, the on-wire size includes a 20-byte preamble and 12-byte interframe gap, so 96 bytes per packet:

```text
pps = 1,000,000,000 bps / (96 bytes x 8 bits) ~ 1,302,083 pps
```

If the lab router's forwarding limit is 800,000 pps, a flood of small packets saturates the pps budget at roughly 615 Mbps of actual link use. Monitoring only bps would miss the problem.

### 6.3 State exhaustion

With a half-open queue of 512 entries and an average half-open lifetime of 63 seconds:

```text
Sustainable SYN rate before overflow = 512 / 63 ~ 8 SYNs per second
```

An attacker sending 500 SYNs per second fills the queue in about one second. This is why protocol attacks need very little bandwidth.

## 7. Attack surface, actors, and prerequisites

- Attack surface: anything reachable that accepts traffic — a public web server, a DNS resolver, a router's control plane, or a protocol that trusts unauthenticated peers.
- Actors: hacktivists seeking attention, criminals extorting payment, competitors, and state-sponsored groups. Motives change the choice of target and duration.
- Prerequisites: for direct floods, control of or access to many hosts (a botnet); for reflection, the ability to spoof source addresses and a pool of open reflectors; for application attacks, knowledge of expensive endpoints and a way to blend in with real traffic.
- Enablers: unfiltered networks that allow spoofed packets to leave (the problem addressed by RFC 2827 ingress filtering), misconfigured open resolvers and NTP servers, and applications without per-user cost controls.

## 8. Impact

- Direct impact: service unavailable, timeouts, packet loss, and failed transactions.
- Indirect impact: cascading failures when a dependency (authentication, DNS, payment gateway) is unavailable; alert fatigue; mistaken remediation that blocks legitimate users.
- Business impact: lost revenue, breach of service-level agreements, reputational damage, and regulatory reporting in some sectors.
- Safety impact: when networked systems support healthcare, transport, or industrial processes, loss of availability can affect physical safety.

## 9. Detection and prevention overview

Detection starts with baselines. You cannot tell that traffic is abnormal without knowing what normal looks like. [[DDoS-Detection]] covers signals, baselines, flow analysis, and thresholds in detail. Common signals include:

- Sudden change in bps, pps, or new connections per second.
- Unusual protocol mix, for example a UDP spike on a web-only service.
- A high ratio of responses to requests from remote servers, indicating reflection.
- A large number of unique source addresses, or the opposite — a few sources generating most traffic.
- Application signals such as a spike in one URI, high cache-miss rate, or many slow connections.

Prevention and mitigation are covered in [[DDoS-Mitigation]]. In short: reduce the attack surface (close open resolvers, disable unused services, apply ingress filtering), increase capacity, absorb traffic with Anycast and content delivery networks, filter close to the source with upstream providers, and protect state with SYN cookies and rate limits.

## 10. Defensive analysis example

The following Wireshark display filters help you inspect a suspected incident in a prepared capture. They are analysis filters, not attack tools.

```text
ip.src == 192.168.56.0/24          // traffic from the lab range
tcp.flags.syn == 1 && tcp.flags.ack == 0   // SYN-only segments (handshake starts)
udp                                 // all UDP, useful for reflection review
icmp                                 // ICMP traffic
ip.flags.mf == 1 || ip.frag_offset > 0      // fragmented IPv4 traffic
```

A Suricata rule concept for detecting a SYN flood uses a rate threshold. It does not block traffic by itself; it produces an alert for an analyst.

```text
alert tcp any any -> $HOME_NET 443 (msg:"LAB Possible SYN flood"; flags:S; threshold: type both, track by_src, count 100, seconds 1; sid:900001; rev:1;)
```

Purpose: alert when one source sends more than 100 SYN-only segments in one second. The `flags:S` option matches SYN without ACK; `threshold` with `type both` fires once the count is reached and again after the interval. Required privileges: read access to the capture interface or file. Expected output: an alert in `fast.log` or EVE JSON. A likely error is forgetting that `track by_src` can be evaded by a distributed botnet, which is why this is only one signal. Verify by replaying a prepared PCAP in the lab and confirming the alert count.

## 11. Packet-processing and engineering depth

Modern defence is a pipeline, not one device. Traffic enters through an Internet service provider link, may pass through an Anycast network that spreads the load across many scrubbing centres, and is cleaned with a combination of stateless filters, stateful checks, and application inspection before clean traffic is returned to the origin. Key engineering trade-offs include:

- Where to filter. Filtering near the source saves bandwidth but requires cooperation from upstream providers. Filtering at the origin protects the application but only after the link is already saturated.
- Stateless versus stateful. Stateless filters are fast and resist spoofing but cannot tell a legitimate repeated request from an attack. Stateful checks are more accurate but their own state tables can be exhausted — the reason [[Connection-Exhaustion]] and [[Resource-Exhaustion]] matter.
- Overreaction. Blocking all UDP, all ICMP, or all traffic from a country can break real services (for example Path MTU Discovery, described in [[ICMP-Abuse]]). Mitigations must be measured against the baseline.
- Automation. Detection-to-mitigation time matters more than perfect accuracy. Response playbooks, BGP Flowspec rules, and provider APIs are used to push filters quickly.

## 12. Related notes

- [[Distributed-Denial-of-Service]] — how attacks are scaled with botnets and reflectors.
- [[SYN-Flood]], [[UDP-Flood]], [[ICMP-Flood]] — the specific volumetric and protocol floods.
- [[Reflection-Attacks]], [[Amplification-Attacks]] — how small requests become large attacks.
- [[HTTP-Flood]], [[Application-Level-DoS]] — Layer 7 attacks.
- [[DDoS-Detection]], [[DDoS-Mitigation]] — detection and defence.
- [[Resource-Exhaustion]], [[Connection-Exhaustion]] — the host and state mechanics.
- [[Network-Security-Objectives]] — availability as a security objective.

## References

- [RFC 791: Internet Protocol](https://www.rfc-editor.org/rfc/rfc791) — IETF, 1981. Accessed 2026-11-23.
- [RFC 793: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793) — IETF, 1981. Accessed 2026-11-23.
- [RFC 768: User Datagram Protocol](https://www.rfc-editor.org/rfc/rfc768) — IETF, 1980. Accessed 2026-11-23.
- [RFC 4987: TCP SYN Flooding Attacks and Common Mitigations](https://www.rfc-editor.org/rfc/rfc4987) — IETF, 2007. Accessed 2026-11-23.
- [MITRE ATT&CK: Network Denial of Service, T1498](https://attack.mitre.org/techniques/T1498/) — MITRE, current. Accessed 2026-11-23.
- [NIST SP 800-94: Guide to Intrusion Detection and Prevention Systems](https://doi.org/10.6028/NIST.SP.800-94) — NIST, 2007. Accessed 2026-11-23.
- [CISA Secure by Design](https://www.cisa.gov/securebydesign) — CISA, current. Accessed 2026-11-23.
