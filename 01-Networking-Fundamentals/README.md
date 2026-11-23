---
title: Networking Fundamentals
aliases:
  - Networking Fundamentals Vault
tags:
  - networking
  - index
  - mocs
status: active
created: 2026-11-23
updated: 2026-11-23
---

# Networking Fundamentals

Welcome to the Networking Fundamentals domain. This is the first and foundational domain in the cybersecurity learning vault. It is a complete, beginner-to-advanced series that teaches how computer networks work, from the first definition of a network through packet analysis and hands-on building and troubleshooting.

> [!info]+ Start here
>
> If you are new to this subject, open [[LEARNING-PLAN]] first. It explains the learning objectives, prerequisites, module order, and dependency map. Then begin with [[Introduction-to-Computer-Networking]] and follow the links. Check [[PROGRESS]] to see what is written and validated.

> [!warning]+ Study order matters
>
> The practical labs at the end assume the theory from Modules 01 to 05. Do not start with the labs unless you already know the material. If a lab does not make sense, go back to the theory note it links to.

---

## How to Use This Domain

1. Read [[LEARNING-PLAN]] once, in full.
2. Work through Module 01 to Module 05 in order. Each note links to related notes and to later topics.
3. Use [[PROGRESS]] to track what is complete. A note is only complete when it passes the checklist in [[LEARNING-PLAN#5. Note Creation Checklist|LEARNING-PLAN]].
4. After the theory, do the labs in Module 06 in the order listed in [[LEARNING-PLAN#6. Practical Lab Sequence|LEARNING-PLAN]].
5. Use the exercises in `Practical-Labs/Network-Exercises/` to test yourself. Attempt the questions before reading the solutions.

---

## Module Index

### Module 01: Network Basics

Directory: `Network-Basics/`

Builds the vocabulary of networking: what a network is, how networks are sized and shaped, which devices do what, and how communication is described.

- [[Introduction-to-Computer-Networking]]
- [[What-Is-a-Computer-Network]]
- [[Network-Characteristics-and-Components]]
- [[Types-of-Networks]]
- [[Network-Topologies]]
- [[Network-Devices]] — overview, then the individual devices:
  - [[Router]]
  - [[Switch]]
  - [[Hub]]
  - [[Bridge]]
  - [[Repeater]]
  - [[Gateway]]
  - [[Modem]]
  - [[Access-Point]]
- [[Client-Server-Architecture]]
- [[Peer-to-Peer-Architecture]]
- [[Network-Architectures]]
- [[Bandwidth-Throughput-Latency-and-Jitter]]
- [[Unicast-Broadcast-Multicast-and-Anycast]]
- [[Full-Duplex-Half-Duplex-and-Simplex]]

### Module 02: Network Models

Directory: `Network-Models/`

The layered models that organize every network conversation, plus encapsulation and the communication flow.

- [[Introduction-to-Network-Models]]
- [[OSI-Model]]
- [[Physical-Layer]]
- [[Data-Link-Layer]]
- [[Network-Layer]]
- [[Transport-Layer]]
- [[Session-Layer]]
- [[Presentation-Layer]]
- [[Application-Layer]]
- [[TCP-IP-Model]]
- [[OSI-vs-TCP-IP]]
- [[Data-Encapsulation-and-Decapsulation]]
- [[PDUs-Protocol-Data-Units]]
- [[Network-Layering-and-Communication-Flow]]

### Module 03: Protocols

Directory: `Protocols/`

The rules devices follow. Every protocol note explains purpose, layer, mechanism, structure, flow, uses, security, and where relevant packet inspection.

Transport:

- [[TCP]]
- [[UDP]]
- [[TCP-Three-Way-Handshake]]
- [[TCP-Connection-Termination]]
- [[TCP-Flow-Control]]
- [[TCP-Congestion-Control]]
- [[TCP-Retransmission]]
- [[TCP-vs-UDP]]

Application:

- [[HTTP]]
- [[HTTPS]]
- [[DNS]]
- [[DHCP]]
- [[FTP]]
- [[SFTP]]
- [[SSH]]
- [[SMTP]]
- [[POP3]]
- [[IMAP]]
- [[SNMP]]
- [[NTP]]

Network and supporting:

- [[ARP]]
- [[ICMP]]
- [[IGMP]]
- [[IP]]
- [[IPv6-Neighbor-Discovery]]

Security protocols:

- [[TLS]]
- [[DTLS]]

> [!important]+ Ports are not universal
>
> TCP and UDP define ports. ARP, ICMP, IGMP, and IPv6 Neighbor Discovery do not use TCP or UDP ports. Each note states its layer and transport explicitly.

### Module 04: Addressing and Routing

Directory: `Addressing-and-Routing/`

How devices are identified and how packets find their path. Includes step-by-step binary subnetting maths and routing commands.

- [[Introduction-to-Network-Addressing]]
- [[IPv4-Addressing]]
- [[IPv4-Address-Classes]]
- [[Public-and-Private-IP-Addresses]]
- [[Static-and-Dynamic-IP-Addressing]]
- [[Subnet-Masks]]
- [[Subnetting-Fundamentals]]
- [[CIDR-Notation]]
- [[VLSM]]
- [[Network-Address-and-Broadcast-Address]]
- [[Default-Gateway]]
- [[MAC-Addressing]]
- [[ARP-and-MAC-Resolution]]
- [[IPv6-Addressing]]
- [[IPv6-Address-Types]]
- [[IPv4-vs-IPv6]]
- [[Routing-Fundamentals]]
- [[Static-Routing]]
- [[Dynamic-Routing]]
- [[Routing-Tables]]
- [[Default-Routes]]
- [[RIP]]
- [[OSPF]]
- [[BGP]]
- [[NAT]]
- [[PAT]]
- [[Traceroute-and-Packet-Forwarding]]

### Module 05: Network Services

Directory: `Network-Services/`

How protocols become services people deploy and operate. This module links to the deep protocol notes instead of repeating them.

- [[Introduction-to-Network-Services]]
- [[Ports-and-Port-Numbers]]
- [[TCP-and-UDP-Sockets]]
- [[Well-Known-Registered-and-Dynamic-Ports]]
- [[DNS-Services]]
- [[DHCP-Services]]
- [[Proxy-Servers]]
- [[Forward-Proxy-vs-Reverse-Proxy]]
- [[Load-Balancers]]
- [[Network-Address-Translation-Services]]
- [[VPN-Services]]
- [[Network-Time-Synchronization]]
- [[Common-Network-Service-Misconfigurations]]

### Module 06: Practical Labs

Directory: `Practical-Labs/`

#### Wireshark

- [[Wireshark-Installation-and-Interface]]
- [[Capturing-Network-Traffic]]
- [[Understanding-Ethernet-Frames]]
- [[Analyzing-ARP]]
- [[Analyzing-DNS]]
- [[Analyzing-DHCP]]
- [[Analyzing-TCP-Three-Way-Handshake]]
- [[Analyzing-UDP-Traffic]]
- [[Inspecting-HTTP-and-HTTPS]]
- [[Understanding-TCP-Retransmissions]]
- [[Applying-Display-Filters]]
- [[Applying-Capture-Filters]]
- [[Following-TCP-Streams]]
- [[Identifying-Suspicious-Network-Traffic]]

#### Cisco Packet Tracer

- [[Introduction-to-Cisco-Packet-Tracer]]
- [[Connecting-Two-Computers]]
- [[Basic-Switch-Configuration]]
- [[Router-Configuration]]
- [[Static-IP-Configuration]]
- [[DHCP-Configuration]]
- [[VLAN-Fundamentals]]
- [[Inter-VLAN-Routing]]
- [[Static-Routing]]
- [[Basic-Network-Design]]
- [[Troubleshooting-Network-Connectivity]]

#### Network Exercises

- [[OSI-Model-Identification]]
- [[TCP-vs-UDP-Comparison]]
- [[Subnetting-Problems]]
- [[CIDR-Calculation]]
- [[IP-Address-Classification]]
- [[MAC-Address-Identification]]
- [[Port-Identification]]
- [[Routing-Table-Interpretation]]
- [[Protocol-Identification]]
- [[Network-Troubleshooting-Scenarios]]

---

## Project Records

- [[LEARNING-PLAN]] — objectives, prerequisites, module sequence, dependency map, checklists, lab sequence, cross-domain links, and completion criteria.
- [[PROGRESS]] — live status of every note, with research and validation columns.

---

## Safety and Ethics

> [!warning]+ Authorized environments only
>
> Every lab in this domain is designed for an isolated environment: a personal virtual machine, a local Packet Tracer file, or a capture you make on your own network. Capture traffic only where you own the network or have explicit written permission. Do not scan, probe, or attack systems you do not control. Offensive techniques are described only so you can recognize and defend against them.

---

## Cross-Domain Connections

This domain feeds directly into:

- `03-Network-Security/` — attacks, defenses, wireless security, and network forensics.
- `07-Web-Security/` — HTTP, HTTPS, proxies, and load balancers.
- `08-Penetration-Testing/` — scanning, enumeration, and network scoping.
- `09-Digital-Forensics/` — network forensics and timeline analysis.
- `04-Cryptography/` — TLS, SSH, VPNs, and certificates.

A full connection table is in [[LEARNING-PLAN#7. Cross-Domain Connections|LEARNING-PLAN]].

---

## References

- [RFC 1122: Requirements for Internet Hosts — Communication Layers](https://www.rfc-editor.org/rfc/rfc1122)
- [ITU-T Recommendation X.200: OSI Basic Reference Model](https://www.itu.int/rec/T-REC-X.200-199407-I/en)
- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/)
- [Cisco Networking Documentation](https://www.cisco.com/c/en/us/support/index.html)
