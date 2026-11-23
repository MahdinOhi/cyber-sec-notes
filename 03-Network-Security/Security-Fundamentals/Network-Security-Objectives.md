---
title: Network Security Objectives
aliases:
  - Goals of Network Security
  - Network Security Properties
tags:
  - network-security
  - fundamentals
  - objectives
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Network Security Objectives

> [!info]+ Key idea
>
> Network security aims at confidentiality, integrity, and availability, but those three goals are too coarse for packets in motion. Peer authenticity, accountability, and non-repudiation decide whether you know who sent traffic, can attribute it, and can prove it later.

## From the CIA triad to network properties

The system security series introduces the CIA triad in [[Security-Objectives-CIA-Triad]], with individual notes on [[Confidentiality]], [[Integrity]], and [[Availability]]. Those ideas remain valid on a network, but they need a more precise vocabulary because packets have no inherent identity and travel through devices controlled by other parties.

Consider a simple request from a client to a server. Confidentiality means an observer on the path cannot read the payload. Integrity means the payload and the addressing information were not changed in transit. Availability means the path and the server remain usable. Those three statements cover only part of what a defender needs. The defender also needs to know that the peer is who it claims to be (authenticity), that actions can be attributed to a principal (accountability), and that the principal cannot plausibly deny having sent the traffic (non-repudiation).

> [!note+] Why the extra properties matter
>
> On a single host, the operating system associates every process with a user account, so identity is built in. On a network, an IP source address is just a field in a packet. It can be forged, and even a correct address says nothing about which human or program sent the packet. Authenticity, accountability, and non-repudiation are the network's substitutes for the host's built-in identity.

## The six objectives in network terms

### Confidentiality

Confidentiality keeps information from reaching unauthorised parties. On a network it applies to payloads and to metadata such as destinations, timing, and volume. A passive observer can learn a great deal without reading a single plaintext byte; see [[Packet-Sniffing]] in Module 2 and the local note [[Network-Monitoring]] for the defensive use of the same visibility.

Primary mechanisms are encryption in transit ([[TLS]] for application traffic, IPsec for network-layer traffic, WPA3 for wireless), physical isolation of links, and segmentation that limits who can observe a segment. Switch networks already limit passive sniffing compared with hubs; see [[Hub]] and [[Switch]]. An attacker who gains a position on-path defeats the assumption that the segment is private, which is why encryption remains necessary even on internal cabling.

A network-specific subtlety: encryption protects the payload but not necessarily the destination address, because routing needs it. Traffic analysis remains possible unless tunnelling hides the outer headers. This is one reason [[Tunneling]] and covert channels appear in Module 2.

### Integrity

Integrity means data has not been altered without detection. On a network this covers both the packet contents and the control-plane information that decides where packets go: ARP caches, routing tables, DNS records, and DHCP offers. Changing any of these can redirect traffic without changing the application payload at all.

Mechanisms include message authentication codes and digital signatures in protocols (TLS record authentication, IPsec authentication headers, DNSSEC), hashing for software distribution, and protocol-specific protections such as Dynamic ARP Inspection and DHCP snooping. The local notes [[Network-Vulnerabilities]] and [[Network-Threats]] explain the corresponding weaknesses; Module 2 covers the attacks at packet level.

A useful distinction: encryption without authentication does not guarantee integrity. A stream cipher can be modified by an attacker who knows the structure of the plaintext, even without knowing the key. Modern protocols therefore authenticate every record.

### Availability

Availability means authorised users can use the network and its services when needed. It covers link bandwidth, device processing capacity, memory such as routing and state tables, name resolution, and the control plane itself. A network can be perfectly confidential and intact yet useless if a flood consumes every link or a routing table is poisoned.

Mechanisms include redundancy (multiple links, routers, and power), rate limiting, quality of service, capacity planning, state-table limits, DDoS scrubbing, and failover design. See [[Network-Security-Controls]] for preventive and corrective controls and [[Network-Security-Lifecycle]] for capacity review. Availability is measured with uptime, loss, latency, jitter, and time to recovery; see [[Bandwidth-Throughput-Latency-and-Jitter]].

### Authenticity

Authenticity is proof that a peer is who it claims to be. In host security, the equivalent idea is covered by [[Authenticity]]. On a network it applies to several distinct relationships:

- A device proving identity to the network before admission (802.1X and certificates; [[Network-Access-Control]]).
- A server proving identity to a client (TLS certificates; [[TLS]]).
- A router proving identity to a neighbour (routing protocol authentication; [[BGP]] and [[OSPF]]).
- A source proving that a packet really came from it (IPsec, authenticated ARP where available, cryptographically protected DNS).

Without authenticity, an access control list keyed to an IP address is meaningless: an attacker can spoof the address and inherit its permissions. That is why [[Network-Threats]] includes spoofing as a foundational technique and why the packet-level attacks in Module 2 begin there.

### Accountability

Accountability means actions can be attributed to a specific principal. On a single host, audit logs record which user performed which action. On a network, the equivalent requires correlating identity with flows: RADIUS accounting records, firewall logs with user identity, DHCP lease logs mapping MAC addresses to hostnames, 802.1X session records, and centralised time synchronisation via [[NTP]].

Accountability is a control objective, not just a logging aspiration. It requires that identities are unique (no shared accounts), that logs are protected from alteration, and that clocks agree. If three administrators use one account, the network can record traffic but cannot say who caused it. The system security note [[Accountability]] covers the host-side principle.

### Non-repudiation

Non-repudiation means a party cannot credibly deny having performed an action. On a network it is the strongest form of evidence: cryptographically signed records, secure timestamps, and preserved logs that together show a specific identity initiated a specific transaction. The host-side treatment is [[Non-Repudiation]].

In practice, non-repudiation is harder than accountability. A firewall log can show that an IP address connected; proving which human was at the keyboard requires strong identity binding, secure time, and tamper-evident storage. Digital signatures can provide proof of origin for messages, but only if the signing key was protected. Many organisations achieve accountability but not full non-repudiation, and should describe the difference honestly in reports.

## Interactions and trade-offs between objectives

The six objectives support each other but also conflict. Encryption improves confidentiality but can hide traffic from a monitoring system, reducing the organisation's ability to detect attacks (an accountability and availability concern). Strict default-deny policies improve confidentiality and integrity but can reduce availability during misconfiguration or device failure. Logging improves accountability but creates sensitive data that itself needs confidentiality protection. Strong authentication improves authenticity but adds dependence on the identity provider, which becomes an availability critical point.

> [!tip]+ Architecture is objective balancing
>
> A design is not "secure" in the abstract; it is secure relative to a stated priority order. A hospital emergency department may rank availability first, a bank may rank integrity first, and a legal firm may rank confidentiality first. [[Network-Security-Policies]] records those priorities so that later decisions can be judged against them.

## Worked example: a payment zone

Consider a small retail network with a payment terminal, a back-office server, and a guest Wi-Fi network. The objective map looks like this:

| Objective | Applied to the payment zone |
|---|---|
| Confidentiality | TLS between terminal and processor; guest VLAN cannot route to payment VLAN; no mirroring of payment ports to general monitoring |
| Integrity | Signed software updates; DNSSEC or pinned resolver; ARP inspection on the access switch |
| Availability | Redundant internet path; local buffering of transactions; rate limiting so guest traffic cannot starve the terminal |
| Authenticity | mTLS between terminal and gateway; 802.1X on the terminal port with a device certificate |
| Accountability | RADIUS accounting, NTP-synced firewall logs, unique device identity per terminal |
| Non-repudiation | Signed transaction records with trusted timestamps retained under change control |

Now imagine the design decision "allow the back-office PC to query the payment server for reports". That decision serves a business need but creates a path. The implementation must restrict it to one source, one destination, and one port, and log it. If the rule is written as `permit ip any any`, the architecture's objective of confidentiality has been undermined by implementation, even though the design document still says the zone is isolated. [[Network-Security-Assessment]] explains how to find such gaps.

## Objectives as metrics

Objectives become manageable when expressed as measurable statements:

- Confidentiality: percentage of internal flows encrypted; number of plaintext protocols detected; count of ports where promiscuous mode is possible.
- Integrity: percentage of devices with verified configuration baselines; number of unsigned updates detected; DNS validation success rate.
- Availability: link and service uptime; packet loss and latency; time to restore service after failure.
- Authenticity: percentage of ports using 802.1X; number of unsigned routing adjacencies; certificate expiry count.
- Accountability: percentage of flows with an attributable identity; log coverage and retention; clock drift across devices.
- Non-repudiation: percentage of critical transactions signed; integrity of archived logs; evidence chain documentation.

These metrics feed [[Network-Monitoring]] and [[Network-Security-Assessment]]. A metric that cannot be collected is not a control; it is an aspiration.

## Links to the rest of the module

[[Confidentiality-Integrity-and-Availability]] expands the first three objectives at the network layer with mechanisms, attacks, and metrics. [[Network-Threats]] describes the actors and techniques that oppose them. [[Network-Trust-Boundaries]] and [[Security-Zones]] show where objectives are applied spatially. [[Zero-Trust-Architecture]] reframes authenticity and accountability as continuous requirements rather than one-time checks.

## References

- "Internet Security Glossary, Version 2" (RFC 4949) — IETF, 2007. https://www.rfc-editor.org/rfc/rfc4949. Accessed 2026-11-23.
- "Security and Privacy Controls for Information Systems and Organizations" (SP 800-53 Rev. 5) — NIST, 2020. https://doi.org/10.6028/NIST.SP.800-53r5. Accessed 2026-11-23.
- "Standards for Security Categorization of Federal Information and Information Systems" (FIPS 199) — NIST, 2004. https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.199.pdf. Accessed 2026-11-23.
- "Guide to a Secure Enterprise Network Landscape" concepts appear in the NIST CSRC cybersecurity publications — NIST, current. https://csrc.nist.gov/. Accessed 2026-11-23.
- "Introduction to Information Security" (SP 800-12 Rev. 1) — NIST, 2017. https://doi.org/10.6028/NIST.SP.800-12r1. Accessed 2026-11-23.
