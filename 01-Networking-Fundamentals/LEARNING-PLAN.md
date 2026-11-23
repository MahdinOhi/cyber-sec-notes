---
title: Networking Fundamentals Learning Plan
aliases:
  - Network Fundamentals Plan
  - Networking Series Plan
tags:
  - networking
  - learning-plan
  - index
status: active
created: 2026-11-23
updated: 2026-11-23
---

# Networking Fundamentals Learning Plan

This file is the roadmap for the entire `01-Networking-Fundamentals/` knowledge series. It explains what you will learn, in what order, and why each topic comes before or after another. Read this page first, then follow the modules in order.

> [!info]+ Series goal
>
> Build a textbook-quality, beginner-to-advanced networking knowledge base that supports cybersecurity learning. Every note should teach one subject in enough depth that a beginner can understand it, explain it to someone else, recognize it in a real network, and apply the knowledge safely in a lab.

> [!warning]+ How to use this plan
>
> Do not jump straight to the labs. The labs assume you already understand the theory they demonstrate. Work through Module 01 to Module 05, then use Module 06 to prove you understand what you read. If a lab confuses you, return to the linked theory note.

---

## 1. Learning Objectives

By the end of this series you should be able to:

1. Describe what a computer network is, why networks exist, and how networks are classified by size and purpose.
2. Name the common network devices and explain exactly where each one operates and what problem it solves.
3. Explain the OSI model and the TCP/IP model, and trace a single user action (for example, opening a website) layer by layer from your application to the network cable and back.
4. Explain how data is encapsulated and decapsulated, and name the protocol data unit (PDU) at each layer.
5. Describe the purpose, header structure, communication flow, and security implications of the major transport, application, network, and supporting protocols.
6. Perform IPv4 subnetting calculations by hand, including binary conversion, subnet masks, CIDR notation, network and broadcast addresses, and VLSM.
7. Explain IPv4 and IPv6 addressing, the difference between public and private addresses, and how NAT and PAT let private networks reach the internet.
8. Explain how routing works, how a routing table is read, and how static and dynamic routing protocols choose paths.
9. Explain how ports, sockets, and common network services fit together, and how to spot common service misconfigurations.
10. Capture and inspect real traffic with Wireshark, read display and capture filters, follow TCP streams, and recognize suspicious patterns.
11. Build and troubleshoot small networks in Cisco Packet Tracer, including VLANs and inter-VLAN routing.
12. Solve written networking problems (subnetting, CIDR, OSI identification, port identification, routing table interpretation, and troubleshooting scenarios).

> [!tip]+ Cybersecurity connection
>
> Attackers and defenders both need networking knowledge. You cannot analyze a packet capture, read a firewall log, or understand an exploit chain without knowing how protocols actually behave. This series is the foundation for the network security, penetration testing, and digital forensics domains later in the vault.

---

## 2. Prerequisite Knowledge

This series is written for a beginner. You do not need prior networking experience. The following basic skills are helpful but are explained when they first appear:

- Basic computer use: opening a browser, running a command prompt or terminal, and editing a text file.
- Basic arithmetic: binary numbers (base 2), decimal numbers (base 10), powers of 2, division, and remainders. Binary is taught from scratch in [[IPv4-Addressing]].
- Familiarity with the idea that computers exchange information through cables or radio waves.
- Willingness to work in an isolated lab. All practical exercises use personal virtual machines, local software, or Cisco Packet Tracer. Never test against systems you do not own or have written permission to test.

> [!note]+ What is not required
>
> You do not need programming experience, Linux administration skills, or knowledge of cryptography before starting. Where a note mentions a concept from another domain, it links to the relevant note instead of assuming you already know it.

---

## 3. Module Sequence

The series has six modules. The first five build theory. The sixth module applies that theory in labs.

| Module | Directory | Topic count | Purpose |
|---|---|---|---|
| Module 01 | `Network-Basics/` | 20 | Build the vocabulary and mental picture of what a network is. |
| Module 02 | `Network-Models/` | 14 | Learn the layered models that organize all network communication. |
| Module 03 | `Protocols/` | 27 | Study the rules that devices follow at each layer. |
| Module 04 | `Addressing-and-Routing/` | 27 | Learn how devices are identified and how packets find their way. |
| Module 05 | `Network-Services/` | 13 | See how protocols are packaged into services people actually use. |
| Module 06 | `Practical-Labs/` | 35 | Observe, build, and troubleshoot real networks. |

### Module 01: Network Basics

Directory: `Network-Basics/`

- [[Introduction-to-Computer-Networking]]
- [[What-Is-a-Computer-Network]]
- [[Network-Characteristics-and-Components]]
- [[Types-of-Networks]]
- [[Network-Topologies]]
- [[Network-Devices]] with individual device notes: [[Router]], [[Switch]], [[Hub]], [[Bridge]], [[Repeater]], [[Gateway]], [[Modem]], and [[Access-Point]]
- [[Client-Server-Architecture]]
- [[Peer-to-Peer-Architecture]]
- [[Network-Architectures]]
- [[Bandwidth-Throughput-Latency-and-Jitter]]
- [[Unicast-Broadcast-Multicast-and-Anycast]]
- [[Full-Duplex-Half-Duplex-and-Simplex]]

### Module 02: Network Models

Directory: `Network-Models/`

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

Transport protocols:

- [[TCP]], [[UDP]], [[TCP-Three-Way-Handshake]], [[TCP-Connection-Termination]], [[TCP-Flow-Control]], [[TCP-Congestion-Control]], [[TCP-Retransmission]], [[TCP-vs-UDP]]

Application protocols:

- [[HTTP]], [[HTTPS]], [[DNS]], [[DHCP]], [[FTP]], [[SFTP]], [[SSH]], [[SMTP]], [[POP3]], [[IMAP]], [[SNMP]], [[NTP]]

Network and supporting protocols:

- [[ARP]], [[ICMP]], [[IGMP]], [[IP]], [[IPv6-Neighbor-Discovery]]

Security protocols added to complete the protocol set:

- [[TLS]], [[DTLS]]

> [!note]+ Why TLS and DTLS are here
>
> [[HTTPS]], [[SMTP]], [[IMAP]], [[POP3]], and many VPNs depend on TLS, and UDP-based applications such as WebRTC depend on DTLS. These two notes explain the security layer that those protocols rely on. Read [[TCP]] and [[UDP]] before them. [[TLS]] covers the stream protocol; [[DTLS]] covers the datagram variant and explains why QUIC is neither TLS nor DTLS.

> [!important]+ Ports are not universal
>
> Not every protocol uses a TCP or UDP port. TCP and UDP are the protocols that define ports. ARP, ICMP, IGMP, and IPv6 Neighbor Discovery operate below or beside them and do not use port numbers. Each protocol note states its layer explicitly.

### Module 04: Addressing and Routing

Directory: `Addressing-and-Routing/`

- [[Introduction-to-Network-Addressing]]
- [[IPv4-Addressing]], [[IPv4-Address-Classes]], [[Public-and-Private-IP-Addresses]], [[Static-and-Dynamic-IP-Addressing]]
- [[Subnet-Masks]], [[Subnetting-Fundamentals]], [[CIDR-Notation]], [[VLSM]], [[Network-Address-and-Broadcast-Address]]
- [[Default-Gateway]], [[MAC-Addressing]], [[ARP-and-MAC-Resolution]]
- [[IPv6-Addressing]], [[IPv6-Address-Types]], [[IPv4-vs-IPv6]]
- [[Routing-Fundamentals]], [[Static-Routing]], [[Dynamic-Routing]], [[Routing-Tables]], [[Default-Routes]]
- [[RIP]], [[OSPF]], [[BGP]]
- [[NAT]], [[PAT]], [[Traceroute-and-Packet-Forwarding]]

### Module 05: Network Services

Directory: `Network-Services/`

- [[Introduction-to-Network-Services]], [[Ports-and-Port-Numbers]], [[TCP-and-UDP-Sockets]], [[Well-Known-Registered-and-Dynamic-Ports]]
- [[DNS-Services]], [[DHCP-Services]], [[Network-Address-Translation-Services]], [[Network-Time-Synchronization]]
- [[Proxy-Servers]], [[Forward-Proxy-vs-Reverse-Proxy]], [[Load-Balancers]], [[VPN-Services]]
- [[Common-Network-Service-Misconfigurations]]

> [!note]+ Avoiding duplication
>
> Module 05 explains services, deployment patterns, and misconfigurations. It does not repeat full protocol explanations. Each service note links to the matching note in `Protocols/` or `Addressing-and-Routing/` for the deep technical details.

### Module 06: Practical Labs

Directory: `Practical-Labs/`

- `Wireshark/` — 14 labs on capture, inspection, filters, streams, and suspicious traffic.
- `Packet-Tracer/` — 11 labs on building, configuring, and troubleshooting networks.
- `Network-Exercises/` — 10 written exercise sets with questions first and solutions in a separate section.

---

## 4. Topic Dependency Map

The diagram below shows why the modules are ordered this way. An arrow means "the topic at the start should be understood before the topic at the end."

```mermaid
flowchart TD
    A[Module 01: Network Basics] --> B[Module 02: Network Models]
    B --> C[Module 03: Protocols]
    B --> D[Module 04: Addressing and Routing]
    C --> E[Module 05: Network Services]
    D --> E
    A --> F[Module 06: Practical Labs]
    B --> F
    C --> F
    D --> F
    E --> F
```

### Detailed dependency map

```mermaid
flowchart TD
    NB[Network Basics] --> NM[Network Models]
    NM --> OSI[OSI and TCP/IP Layers]
    OSI --> ENC[Encapsulation and PDUs]
    ENC --> TP[Transport Protocols: TCP and UDP]
    TP --> APP[Application Protocols: HTTP, DNS, DHCP, and others]
    NM --> IPADDR[IP Addressing and Subnetting]
    IPADDR --> MAC[MAC Addressing and ARP]
    MAC --> ROUTE[Routing Fundamentals and Routing Tables]
    ROUTE --> DYNAMIC[Dynamic Routing Protocols]
    TP --> SERVICES[Network Services]
    APP --> SERVICES
    IPADDR --> NAT[NAT and PAT]
    NAT --> SERVICES
    TP --> WIRESHARK[Wireshark Labs]
    MAC --> WIRESHARK
    APP --> WIRESHARK
    ROUTE --> PT[Packet Tracer Labs]
    IPADDR --> PT
    NM --> EX[Network Exercises]
    IPADDR --> EX
    TP --> EX
```

### Why this order works

> [!info]+ Dependency reasoning
>
> - Network Basics comes first because every later note uses words like packet, node, bandwidth, and broadcast.
> - Network Models comes second because protocols are defined by the layer they operate at. You cannot understand "Layer 3 protocol" before learning what Layer 3 means.
> - Protocols and Addressing and Routing are studied side by side. Each depends on the layering model, and some concepts (ARP, IP, ICMP) appear in both. [[ARP]] is defined in `Protocols/` and [[ARP-and-MAC-Resolution]] in `Addressing-and-Routing/` links to it rather than repeating it.
> - Network Services comes after protocols because a service is a protocol packaged for real use, plus configuration, ports, and deployment patterns.
> - Practical Labs come last so that every filter, packet, and command you see has already been explained in theory.

> [!warning]+ Review performed on this plan
>
> The plan was checked for missing prerequisites. Binary arithmetic was added to the prerequisite section and taught in [[IPv4-Addressing]] because subnetting depends on it. The distinction between ports and protocols was made explicit because beginners often assume every protocol uses a port. The ARP duplication between `Protocols/` and `Addressing-and-Routing/` was resolved by assigning the primary explanation to `Protocols/` and linking from `Addressing-and-Routing/`.

---

## 5. Note Creation Checklist

Use this checklist for every note written in this series.

### Content

- [ ] The note introduces the concept in simple English before using technical terms.
- [ ] Every unfamiliar term is explained in parentheses when it first appears.
- [ ] The note explains what the concept is, why it exists, how it works, its components, its real-world use, its advantages and limitations, and its security implications.
- [ ] Depth matches the topic: simple ideas stay short, complex ideas get a full explanation.
- [ ] No invented standards, RFC numbers, port numbers, commands, or packet fields.
- [ ] Historical concepts (for example, IP address classes) are marked as historical.

### Structure

- [ ] Logical Markdown headings with no excessive nesting.
- [ ] Paragraphs for theory, nested bullets for short facts, numbered lists for procedures, and tables only for real comparisons.
- [ ] A callout near the top summarizing the key point, written as `> [!title]+` followed by `>` on the next line.
- [ ] No `==highlighting==` and minimal bold text.
- [ ] A References section at the end with direct links to primary sources (RFCs, vendor documentation, standards, man-pages).

### Diagrams and code

- [ ] Mermaid diagrams are used where they clarify a process or structure, and the surrounding text explains them.
- [ ] Mermaid syntax is valid.
- [ ] Code blocks always have a language identifier such as `bash`, `powershell`, `python`, `c`, or `text`.
- [ ] Every command is explained: syntax, important flags, expected output, and when it is safe to use.

### Obsidian integration

- [ ] Internal links use `[[Note Name]]` and point to notes that exist.
- [ ] Related foundational and advanced topics are connected.
- [ ] No full explanation is duplicated from another note.
- [ ] The file uses a descriptive filename and sits in the correct module directory.
- [ ] YAML frontmatter is present with accurate title, aliases, tags, status, and dates where useful.

### Validation

- [ ] Markdown syntax checked.
- [ ] Mermaid syntax checked.
- [ ] Code language identifiers checked.
- [ ] Internal links checked.
- [ ] Technical claims verified against the references listed.
- [ ] File placement confirmed.
- [ ] Beginner readability confirmed.

> [!tip]+ Definition of done
>
> A note is `COMPLETED` only when every box above is satisfied. `REVIEW_REQUIRED` means the content is written but has not passed this checklist. See [[PROGRESS]] for the live status of every topic.

---

## 6. Practical Lab Sequence

Labs should be attempted in the order below. Each lab assumes the theory note linked in its prerequisites has been read.

### Phase 1: Observe traffic (Wireshark)

1. [[Wireshark-Installation-and-Interface]]
2. [[Capturing-Network-Traffic]]
3. [[Understanding-Ethernet-Frames]]
4. [[Analyzing-ARP]]
5. [[Analyzing-DNS]]
6. [[Analyzing-DHCP]]
7. [[Analyzing-TCP-Three-Way-Handshake]]
8. [[Analyzing-UDP-Traffic]]
9. [[Inspecting-HTTP-and-HTTPS]]
10. [[Understanding-TCP-Retransmissions]]
11. [[Applying-Display-Filters]]
12. [[Applying-Capture-Filters]]
13. [[Following-TCP-Streams]]
14. [[Identifying-Suspicious-Network-Traffic]]

### Phase 2: Build networks (Packet Tracer)

1. [[Introduction-to-Cisco-Packet-Tracer]]
2. [[Connecting-Two-Computers]]
3. [[Basic-Switch-Configuration]]
4. [[Router-Configuration]]
5. [[Static-IP-Configuration]]
6. [[DHCP-Configuration]]
7. [[VLAN-Fundamentals]]
8. [[Inter-VLAN-Routing]]
9. [[Static-Routing]]
10. [[Basic-Network-Design]]
11. [[Troubleshooting-Network-Connectivity]]

### Phase 3: Prove understanding (Network Exercises)

1. [[OSI-Model-Identification]]
2. [[TCP-vs-UDP-Comparison]]
3. [[Subnetting-Problems]]
4. [[CIDR-Calculation]]
5. [[IP-Address-Classification]]
6. [[MAC-Address-Identification]]
7. [[Port-Identification]]
8. [[Routing-Table-Interpretation]]
9. [[Protocol-Identification]]
10. [[Network-Troubleshooting-Scenarios]]

> [!warning]+ Lab safety
>
> All labs in this series are designed for an isolated environment: a personal virtual machine, a local Packet Tracer file, or a capture you make yourself on your own network. Do not sniff traffic on networks you do not own or administer. Do not run scanning or attack tools against real systems. Capture filters and display filters change only what your own Wireshark shows; they do not affect other machines.

---

## 7. Cross-Domain Connections

This series is the first domain in a larger cybersecurity vault. The table below shows where its ideas reappear.

| Networking topic | Connected domain | Why the connection matters |
|---|---|---|
| [[OSI-Model]], [[TCP-IP-Model]] | 03-Network-Security | Firewalls, IDS, and IPS are described by the layers they inspect. |
| [[TCP]], [[UDP]], [[Ports-and-Port-Numbers]] | 03-Network-Security | Port scanning and service enumeration depend on port and protocol behavior. |
| [[Subnetting-Fundamentals]], [[CIDR-Notation]] | 08-Penetration-Testing | Scoping a test and reading scan results requires network boundaries. |
| [[NAT]], [[PAT]], [[Default-Gateway]] | 03-Network-Security | Firewall rules and egress filtering are written around translated addresses. |
| [[DNS]], [[HTTP]], [[HTTPS]] | 07-Web-Security | Web attacks travel inside these protocols. |
| [[ARP]], [[MAC-Addressing]] | 03-Network-Security | ARP spoofing is a classic local-network attack. |
| Wireshark labs | 09-Digital-Forensics | Network forensics is built on packet capture analysis. |
| [[SSH]], [[SFTP]], [[HTTPS]] | 04-Cryptography | These protocols rely on encryption, hashing, and certificates. |
| [[DHCP]], [[DNS-Services]] | 02-System-Security | Misconfigured network services are a common hardening finding. |
| [[NTP]], [[Network-Time-Synchronization]] | 09-Digital-Forensics | Accurate timestamps are required to correlate logs during an investigation. |
| [[Proxy-Servers]], [[Load-Balancers]] | 07-Web-Security | Reverse proxies and load balancers sit in front of web applications. |
| [[VPN-Services]] | 11-Identity-and-Access-Management | VPNs often integrate with authentication and access control. |

---

## 8. Completion Criteria

The series is complete only when all of the following are true.

1. Every note listed in the Module Sequence exists as a non-empty Markdown file in the correct directory.
2. Every note passes the [[LEARNING-PLAN#5. Note Creation Checklist|Note Creation Checklist]].
3. `PROGRESS.md` shows every topic as `COMPLETED` with research and validation marked complete.
4. Every protocol note states its layer, purpose, mechanism, structure, use cases, security implications, and references.
5. Every lab includes objective, prerequisites, lab environment, step-by-step procedure, commands or filters, expected observations, explanation of results, and learning outcomes.
6. Every exercise set presents questions first and solutions in a separate section.
7. Internal links resolve to notes that exist.
8. All Mermaid diagrams render with valid syntax.
9. All references point to real, verifiable sources.
10. The `README.md` for this domain provides a working navigation index into every module.
11. The root `LOG.md` records the work performed and the root `MEMORY.md` records the series structure.

> [!success]+ Final measure of success
>
> A beginner should be able to start at [[Introduction-to-Computer-Networking]], follow the links module by module, finish the labs, and then correctly interpret a real packet capture and troubleshoot a small network without needing another source.

---

## References

- [RFC 1122: Requirements for Internet Hosts — Communication Layers](https://www.rfc-editor.org/rfc/rfc1122)
- [RFC 791: Internet Protocol](https://www.rfc-editor.org/rfc/rfc791)
- [RFC 768: User Datagram Protocol](https://www.rfc-editor.org/rfc/rfc768)
- [RFC 793: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793)
- [ITU-T Recommendation X.200: Information technology — OSI — Basic Reference Model: The basic model](https://www.itu.int/rec/T-REC-X.200-199407-I/en) (identical text to ISO/IEC 7498-1)
- [Cisco Documentation](https://www.cisco.com/c/en/us/support/index.html)
- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/)
