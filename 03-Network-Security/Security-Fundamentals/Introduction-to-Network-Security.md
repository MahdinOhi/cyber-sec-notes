---
title: Introduction to Network Security
aliases:
  - Network Security Intro
  - Why Network Security Matters
tags:
  - network-security
  - fundamentals
  - introduction
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Introduction to Network Security

> [!info]+ Key idea
>
> Network security protects the paths between systems, not just the systems themselves. A network is the fabric that lets devices, protocols, services, and applications reach one another, so a weakness in that fabric can expose every host connected to it, no matter how well each host is hardened.

## Why this field exists

A computer connected to nothing else is a small problem. A computer connected to a network is part of a much larger system that can be reached, observed, and influenced from elsewhere. Networking was invented to share resources cheaply: files, printers, web pages, databases, and processing power. The same properties that make sharing easy also make attack easy. If a service is reachable across a cable or a radio link, then anyone who can send packets to that service can try to use it, misuse it, or overwhelm it.

Network security is the discipline of managing that exposure. It asks questions such as: who is allowed to talk to whom, over which path, using which protocol, with what proof of identity, and with what ability to detect and recover when the answer turns out to be wrong. It is not a single product. It is a set of design decisions, controls, and operating habits that together determine whether a network can be trusted to carry the organisation's traffic.

Consider the scale of the problem. A typical modern network includes endpoint laptops, servers, switches, routers, wireless access points, firewalls, printers, cameras, phones, and often cloud connections and remote users. Each device runs software with defects. Each protocol was designed for a world with fewer adversaries. [[TCP]] and [[IP]], for example, were built when the internet was a research network operated by mutually trusting institutions. They assume cooperation that does not exist on an open network. Network security supplies the missing assumptions: authentication, validation, limits, and observation.

> [!note+] Terminology used in this series
>
> A "control" is anything that reduces risk: a firewall rule, an access list, an encryption setting, a monitoring sensor, or a procedure. A "protocol" is an agreed format and sequence for communication, such as [[ARP]] or [[DNS]]. A "service" is software that answers requests on behalf of other software, such as a web server or a DHCP server. An "application" is the program a human actually uses, such as a browser or an email client.

## How network security differs from general IT security and system security

General IT security (often called information security) covers all forms of information and all the ways an organisation handles it: paper records, people, physical access, legal obligations, software, and hardware. System security narrows the focus to individual computing systems: an operating system, a process, a file, a user account, and the applications on one machine. The vault's companion series covers that ground in notes such as [[Introduction-to-System-Security]], [[Confidentiality]], [[Attack-Surface]], and [[Security-Boundaries-and-Trust-Boundaries]].

Network security narrows the focus to the interactions between systems. Its unit of analysis is the packet, the flow, the path, the zone, and the boundary. Several differences matter in practice:

| Question | System security focus | Network security focus |
|---|---|---|
| Primary asset | A host, its data, its processes | The paths and services that connect hosts |
| Typical attacker action | Exploit a local bug, escalate a privilege | Reach a service, spoof a peer, intercept or redirect traffic, flood a link |
| Main controls | Patch, harden, encrypt at rest, restrict local accounts | Segment, filter, authenticate links, encrypt in transit, monitor flows |
| Boundary | Process, user, privilege, file system | Interface, subnet, VLAN, zone, perimeter |
| Evidence | Host logs, file integrity, process lists | Packet captures, flow records, firewall and IDS logs |
| Failure mode | One compromised host | Many hosts reachable through one weak path |

The two disciplines overlap heavily. A firewall rule lives on a host or a network device, so it is both a host setting and a network control. [[TLS]] protects data in transit (network security) but depends on certificates stored on a host (system security). A compromised endpoint can be used to attack the network from inside, and a poorly designed network can let an attacker reach every endpoint. Treat the distinction as a lens for thinking, not a wall between teams. The dedicated comparison note is [[Network-Security-vs-System-Security]].

## A concrete breach at the network layer

The 2020 SolarWinds intrusion is a useful example because official reporting describes it in terms of trust, paths, and privileged network positions rather than a single software bug. According to CISA's advisory AA20-352A, the actor inserted a backdoor into a legitimate, signed software update for SolarWinds Orion, a network management platform. Organisations commonly give such platforms broad visibility and highly privileged credentials because their job is to monitor and configure many devices at once. Once the tainted software was installed, it contacted a specific domain over apparent DNS traffic and received further instructions. The actor then used stolen or forged identity tokens and legitimate administrative accounts to move through victim environments, including into cloud services, while blending into normal activity. CISA noted that a network in this context is defined by shared logical trust or shared account credentials, not merely by cables and IP ranges [CISA AA20-352A, 2020/2021].

Several network-layer lessons follow directly from that report:

- A trusted management system with wide reach is a high-value target. Its position gives an attacker a head start.
- Command and control hidden in ordinary protocol traffic (DNS in this case) evades simplistic "allow port 53" policies unless egress is inspected.
- Lateral movement that uses valid credentials looks like normal traffic to a device that only checks addresses and ports.
- Recovery may require rebuilding identity trust stores and resetting credentials on managed network devices, not just removing one binary.
- Visibility matters: CISA recommends capturing host, platform, and network logs centrally for extended periods.

This is not an argument that network security alone could have prevented the intrusion. Supply-chain trust, identity hygiene, and endpoint security are all involved. The point is that the damage spread along network relationships: which hosts were reachable, which credentials were trusted where, and which traffic was allowed to leave. Those are network security questions. CISA's guidance to deny unnecessary traffic between the management enclave and the internet is a network control applied to a systemic problem.

> [!warning+] Authorised practice only
>
> Every command and exercise in this series is meant for a lab you own: local virtual machines, an internal virtual network, containers, prepared packet captures, or your own access point. Never scan public addresses, capture third-party traffic, or attack systems without written permission. Private lab ranges used here are `192.168.56.0/24`, `10.0.0.0/24`, and `172.16.0.0/16`; dummy credentials are `labuser` / `Lab-Only-Password-123`.

## How the pieces interact

A protected network is easiest to understand as a chain of decisions applied to each packet as it travels from an application to the wire and back.

1. An application, such as a browser, creates data and hands it to a transport protocol. [[TCP]] or [[UDP]] adds port numbers so the receiving machine knows which application to deliver to. See [[Ports-and-Port-Numbers]].
2. [[IP]] adds source and destination addresses. The host compares the destination with its own network and decides whether the target is local or remote. [[Routing-Tables]] and [[Default-Gateway]] describe that decision.
3. If the target is local, [[ARP]] discovers the destination MAC address so an Ethernet frame (described in [[Understanding-Ethernet-Frames]]) can be built. If the target is remote, the frame is addressed to the next-hop router.
4. A switch forwards the frame based on MAC addresses and its VLAN configuration; see [[Switch]] and [[VLAN-Fundamentals]]. A router moves the packet between networks; see [[Router]].
5. At one or more points, controls inspect the packet: access lists, firewall rules, NAT, intrusion detection, or encryption. Each control can permit, deny, log, modify, or encrypt the traffic.
6. On arrival, the reverse process delivers the data to the destination application, which validates it.

Security controls attach at different stages. Encryption can hide payloads at the transport or application layer. An access list can drop a packet at a router interface. A detection system can observe a copy of the packet without changing it. An authentication system can decide whether the device is allowed onto the network at all. The same physical packet can therefore be subject to several independent checks, and a failure in one does not automatically compensate for a failure in another.

The diagram shows a typical north-south journey (a user reaching an internet service) and an east-west journey (one internal host reaching another), with control points marked.

```mermaid
flowchart TD
    Client["Client application<br/>browser, mail, SSH"]
    OS["Host TCP/IP stack<br/>TCP or UDP, IP, ARP"]
    SW["Access switch<br/>VLAN and port ACL"]
    FW["Firewall / router<br/>stateful rules, NAT, logging"]
    IDS["IDS sensor<br/>SPAN or tap copy"]
    DMZ["DMZ services<br/>web, DNS, mail relay"]
    LAN["Internal LAN<br/>servers and workstations"]
    Internet["Internet service"]

    Client --> OS
    OS --> SW
    SW --> FW
    FW -->|"north-south"| Internet
    FW -->|"published service"| DMZ
    FW -->|"allowed internal flow"| LAN
    LAN -->|"east-west"| LAN
    SW -.->|"traffic copy"| IDS
    FW -.->|"flow records and logs"| IDS
```

The key observation is that the internal LAN hosts can talk to each other without crossing the perimeter firewall in many designs. That is why perimeter-only thinking fails, a subject developed in [[Perimeter-Based-Security]] and [[East-West-Traffic]].

## Secure design versus secure implementation

A recurring theme of this module is that a correct design and a correct implementation are different achievements. This distinction is worth stating now because it explains why two organisations with the same diagram can have very different outcomes.

Secure network design is the set of decisions made before configuration: which zones exist, what each zone is allowed to reach, where controls are placed, how identity is established, how traffic will be observed, and how the network should fail. Design answers "what should be true" and "why". It is expressed in diagrams, policy documents, data-flow descriptions, and threat models. A design can be good even if no device has been configured yet.

Secure network implementation is the process of making a device or system match that design: the actual ACL entries, VLAN assignments, firewall rule order, routing statements, certificate trust stores, monitoring taps, and change records. Implementation answers "what is configured" and "does the behaviour match the intent". A single reversed rule, an overly permissive "any" entry, a missing logging statement, or a switch port left in the wrong VLAN can turn a sound design into an insecure network.

> [!important]+ The two failure modes are different
>
> A bad design cannot be rescued by perfect configuration: if the design allows all internal hosts to reach all others, no amount of careful rule entry will create containment that was never specified. A bad implementation cannot be rescued by a good diagram: if the intended deny rule is shadowed by an earlier permit, the traffic flows anyway. Both must be checked, using different evidence.

### Small office example

Imagine a small accounting office with twelve staff, one internet router, one switch, one wireless access point, and a NAS (network attached storage) device holding client files. A reasonable design has three zones: staff, guest Wi-Fi, and a management zone for the router and NAS administration. The design says guests reach only the internet, staff reach the NAS and the internet, and no wireless client can administer infrastructure.

The implementation must make that true. On the switch, staff ports are assigned to VLAN 10, the guest SSID maps to VLAN 20, and management uses VLAN 99. The router gets inter-VLAN rules: deny VLAN 20 to VLAN 10 and 99, permit VLAN 10 to the NAS on the file-sharing ports, permit both to the internet, and permit only a designated admin workstation to VLAN 99. The AP broadcasts two SSIDs with different passwords, and the management interface is bound to VLAN 99 rather than all interfaces. Verification means testing from a guest device that the NAS is unreachable, and confirming with a port scan in the lab that only intended ports answer. A design that says "guests are isolated" but a guest SSID bridged onto the staff VLAN is a design-to-implementation gap.

### Enterprise example

An enterprise with two sites, a data centre, a DMZ, and cloud workloads needs a more elaborate design: separate zones for users, servers, management, payment systems, and guests; explicit zone-to-zone policies; two internet exits; a security operations centre consuming telemetry; and a remote-access path for staff. The design includes trust boundaries at the internet edge, between user and server zones, and around the payment environment. [[Security-Zones]] and [[Network-Trust-Boundaries]] develop this model.

Implementation across that estate is where drift appears. A firewall rule added during an incident and never removed, a new switch port defaulting to the native VLAN, a router with an unexpected default route, or a monitoring sensor attached to the wrong SPAN session can each contradict the design. Testing therefore operates at two levels: architecture review against the design, and configuration review plus active verification against the running devices. [[Network-Security-Assessment]] covers that evidence-gathering discipline, and [[Network-Security-Lifecycle]] places it in the full life of a network.

## Roadmap for this series

Module 1, Network Security Fundamentals (this module), builds vocabulary and a mental model: objectives, threats, attack surfaces, trust boundaries, zones, traffic directions, controls, assessment, lifecycle, and standards. It explains how devices, protocols, services, applications, and controls interact and how traffic crosses a protected network.

Module 2, Network Attacks, explains packet-level attack mechanics, starting with reconnaissance and moving through spoofing, poisoning, interception, denial of service, protocol abuse, credential attacks, and advanced threats. Every attack note states prerequisites, mechanism, impact, detection, and mitigation, and stays inside isolated labs.

Module 3, Network Defenses, implements the principles: architecture, firewall rules, IDS/IPS pipelines, secure protocols, telemetry, monitoring, and Python automation. It contains the implementation counterpart to this module's concept notes: [[Secure-Network-Architecture]] and [[Network-Defense-in-Depth]].

Module 4, Wireless Security, applies the same ideas to IEEE 802.11, including WPA2, WPA3, enterprise 802.1X and RADIUS, and wireless attacks and defences. Module 5, Practical Labs, turns theory into evidence with 22-section lab reports.

Assumed software versions for examples across the series: Ubuntu 24.04, Windows 11 23H2 or Server 2022, Cisco IOS 15.x, nftables 1.0.x, Suricata 7.x, Zeek 6.x, Python 3.11+, and Nmap 7.9x. Illustrative command output is always labelled as such.

## Where to start reading

Read [[Security-Objectives-CIA-Triad]]-adjacent material first if the three objectives are new: [[Confidentiality-Integrity-and-Availability]] and [[Network-Security-Objectives]] define what "secure" means here. Then proceed through [[Network-Threats]], [[Network-Attack-Surfaces]], [[Network-Trust-Boundaries]], and [[Security-Zones]] before the traffic and control notes. Readers coming from the system security series can follow the link in [[Network-Security-vs-System-Security]] to see how the concepts carry across.

## References

- "Advanced Persistent Threat Compromise of Government Agencies, Critical Infrastructure, and Private Sector Organizations" (Advisory AA20-352A) — Cybersecurity and Infrastructure Security Agency (CISA), December 2020, revised April 2021. https://www.cisa.gov/news-events/cybersecurity-advisories/aa20-352a. Accessed 2026-11-23.
- "Equifax Data Breach Settlement" — Federal Trade Commission, 2019. https://www.ftc.gov/enforcement/refunds/equifax-data-breach-settlement. Accessed 2026-11-23.
- "The Protection of Information in Computer Systems" — Jerome H. Saltzer and Michael D. Schroeder, Proceedings of the IEEE, 63(9), 1975. https://doi.org/10.1109/PROC.1975.9939. Accessed 2026-11-23.
- "Internet Security Glossary, Version 2" (RFC 4949) — IETF, 2007. https://www.rfc-editor.org/rfc/rfc4949. Accessed 2026-11-23.
- "Cybersecurity Framework 2.0" — NIST, 2024. https://www.nist.gov/cyberframework. Accessed 2026-11-23.
- "Guide to Intrusion Detection and Prevention Systems" (SP 800-94) — NIST, 2007. https://doi.org/10.6028/NIST.SP.800-94. Accessed 2026-11-23.
- "MITRE ATT&CK" — MITRE, current. https://attack.mitre.org/. Accessed 2026-11-23.
