---
title: Network Penetration Testing
aliases:
  - Network Pen Test
  - Infrastructure Penetration Testing
tags:
  - penetration-testing
  - methodology
  - fundamentals
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Methodology
difficulty: beginner
---

# Network Penetration Testing

> [!info]+ Key idea
>
> Network penetration testing assesses hosts, ports, protocols, and network devices to find exploitable weaknesses. It is the oldest form of penetration testing and still the foundation for understanding exposure, because every other target depends on network reachability.

> [!warning]+ Authorization boundary
>
> Scanning is intrusive. Run it only on lab networks or systems with written permission. Respect rate limits and test windows. Do not scan address ranges that include systems you do not own.

---

## 1. Definition and scope

Network penetration testing (sometimes called infrastructure penetration testing) evaluates the network layer of an organization. It targets the devices and services that move and expose data: routers, switches, firewalls, servers, workstations, and the protocols they run.

A typical engagement covers:

- Host discovery on defined address ranges.
- TCP and User Datagram Protocol (UDP) port scanning.
- Service and version detection.
- Operating system fingerprinting.
- Protocol-specific enumeration.
- Safe validation of identified weaknesses.
- Review of network segmentation and trust.

The output is a map of exposed services and verified findings about them. This map feeds other test types. A web application test, for example, begins by finding which host exposes the web service.

> [!note]+ Relationship to tools
>
> Full tool documentation for Nmap, Wireshark, and other utilities belongs in `05-Linux-and-Ethical-Hacking-Tools/`. This note explains how network testing uses those tools in the penetration testing lifecycle.

---

## 2. Why network testing exists

Network testing exists because exposure is measurable at the network layer. Before an attacker can exploit an application, they must find a reachable service. Scanning answers that question systematically.

It also verifies segmentation. An organization may believe that its database server is isolated. A network test from a user segment proves whether that is true. This is one of the most valuable outputs of internal testing.

A third reason is breadth. A single scan can cover hundreds of hosts and reveal stale systems that nobody remembers. Forgotten systems are a common entry point because they are rarely patched.

---

## 3. The network testing process

```mermaid
flowchart TD
  A["Authorized address ranges"] --> B["Host discovery"]
  B --> C["TCP port scan"]
  B --> D["UDP port scan"]
  C --> E["Service and version detection"]
  D --> E
  E --> F["Operating system fingerprinting"]
  F --> G["Protocol-specific enumeration"]
  G --> H["Vulnerability mapping"]
  H --> I["Safe validation in lab"]
  I --> J["Evidence and findings"]
```

The diagram shows that host discovery comes before scanning, and enumeration comes before vulnerability mapping. Each step narrows the target set.

Inputs and outputs:

- Input: written address ranges and rules of engagement.
- Discovery output: list of live hosts.
- Scan output: port states per host.
- Enumeration output: service names, versions, and protocol data.
- Final output: verified findings with evidence.

Dependencies: correct address ranges, a stable network, and a test window. Decision points include which scan intensity to use, whether to scan UDP, and when a finding is safe to validate.

---

## 4. Depth level 1: fundamentals

A beginner should understand port states before running a scan. The common states are:

- Open: a service accepted a connection.
- Closed: no service is listening, but the host responded.
- Filtered: a firewall or filter blocked the probe, so the state is unknown.

These states come from TCP behavior. A SYN packet to an open port receives a SYN-ACK reply. A SYN to a closed port receives a reset (RST). A filtered port often produces no reply or an error. Understanding this prevents misinterpretation. Port states are covered deeply in Module 04.

A minimal lab scan:

```bash
# Purpose: list open TCP ports on an authorized lab host.
# Authorization: isolated lab host only.
nmap -sT --open 192.168.70.10
```

Expected output: open ports with service names. Interpretation: each port is an entry point. Common errors: host down, wrong address. Limitation: a default scan covers common ports only. Defensive relevance: firewall logs record the attempt.

---

## 5. Depth level 2: core theory

Network testing is built on the idea that services announce themselves. When a service listens on a port, it often responds to probes with a banner (a short text greeting). Banners reveal software names and versions. Version detection uses banners and behavioral probes to identify software.

Another core idea is fingerprinting. Operating system fingerprinting sends crafted packets and observes how the target replies. Different operating systems implement the TCP stack differently, so replies differ. This is inference, not certainty.

A third idea is the attack surface. Each open port is a potential entry. The size of the surface is the number of reachable services. Reducing the surface means closing unused ports and restricting access with firewalls.

Protocol behavior matters. TCP is connection-oriented and reliable. UDP is connectionless and does not guarantee delivery. Scanning UDP is slower and less reliable because there is no handshake. A tester must interpret UDP results carefully.

---

## 6. Depth level 3: technical internals

Several internals are specific to network testing.

TCP scanning uses the three-way handshake. A connect scan completes the handshake, which is reliable but noisy because it is logged as a normal connection. A SYN scan sends only the first step and interprets the reply, which is quieter but requires privileges on many systems. The choice depends on rules of engagement.

Service version detection sends probes to open ports and matches replies against a database of signatures. A signature may be a banner string or a response pattern. A modified or patched service can defeat signature matching.

Operating system fingerprinting sends a sequence of crafted TCP, UDP, and ICMP probes. The replies form a fingerprint compared against known patterns. Firewalls and traffic normalizers can distort the fingerprint.

Protocol enumeration extracts data from specific services. Server Message Block (SMB) reveals shares and users. Simple Network Management Protocol (SNMP) reveals device configuration if the community string is weak. Lightweight Directory Access Protocol (LDAP) reveals directory entries. Network File System (NFS) reveals exported shares. Each protocol has its own method and risk.

Firewalls and intrusion detection systems observe these actions. A tester should expect logs and should report detection gaps when no alert appears.

---

## 7. Depth level 4: practical implementation in a lab

Exercise: enumerate one lab host safely.

Step 1, discover the host:

```bash
# Purpose: verify the lab host responds before scanning.
ping -c 2 192.168.70.10
```

Step 2, enumerate services with versions:

```bash
# Purpose: identify service names and versions on the lab host.
# Flag -sV enables version detection.
# Flag -sC runs safe default scripts.
nmap -sV -sC --open 192.168.70.10
```

Expected output: a table with ports, states, services, versions, and script results. Interpretation: each version should be compared with known vulnerability data. Common errors: permission warnings for some scripts. Limitation: version detection can misidentify patched services. Defensive relevance: banners should be minimized and logs monitored.

Step 3, verify one finding manually. If port 21 (File Transfer Protocol) is open, connect with a client in the lab and observe whether anonymous login works. Use a lab-only connection and record the response. Do not access real data.

Step 4, write a finding: state the service, the version, the weakness, the safe proof, and the fix. Link to the vulnerability analysis and reporting notes for the deeper process.

> [!important]+ Output honesty
>
> The outputs described are illustrative. Capture real results in your lab and label untested examples honestly.

---

## 8. Depth level 5: advanced practice

At an advanced level, network testing uses automation and correlation. Scan results are parsed into structured data, compared across time, and correlated with asset inventories. Changes become alerts.

Large environments require careful scheduling. Scans are split into segments to respect rate limits and avoid overwhelming monitoring. A tester coordinates with operations teams.

Evasion and detection become a topic. A tester may need to test whether security controls block common scan patterns. This must be authorized and documented. The goal is control validation, not hiding malicious activity.

Cloud networks change the model. Virtual private clouds, security groups, and network access control lists replace physical firewalls. Scanning rules depend on provider policy. See [[Cloud-Penetration-Testing]].

Wireless networks add radio considerations. See [[Wireless-Penetration-Testing]].

Findings are rated with Common Vulnerability Scoring System (CVSS) version 4.0 and prioritized with threat intelligence such as CISA Known Exploited Vulnerabilities and FIRST EPSS. These tools are covered in the Vulnerability Analysis domain.

---

## 9. Common mistakes, decision points, and completion criteria

Common mistakes:

- Scanning outside the authorized range.
- Ignoring filtered ports and assuming they are closed.
- Trusting a version banner without verification.
- Running aggressive scans during business hours.
- Forgetting that UDP scanning is unreliable.
- Reporting a vulnerability without a safe proof.

Decision points:

- Which scan type fits the rules of engagement?
- Is UDP scanning worth the time and noise?
- Which finding deserves manual validation?
- When should a test window pause?

Completion criteria for this note:

1. Explain open, closed, and filtered states.
2. Describe the network testing workflow.
3. Name three protocols enumerated internally.
4. Run a safe lab scan and interpret each column.

---

## 10. Connection to Module 01

This note is the network target view from [[Types-of-Penetration-Testing]]. It underpins [[Internal-vs-External-Penetration-Testing]] and [[Attack-Surface-Identification]]. Full tool detail is in `05-Linux-and-Ethical-Hacking-Tools/`, and protocol internals are in `01-Networking-Fundamentals/` and Module 04.

---

## References

- [NIST Special Publication 800-115, Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST, 2008. Accessed 2026-11-26.
- [Nmap Reference Guide](https://nmap.org/book/man.html) — Nmap Project. Accessed 2026-11-26.
- [RFC 793, Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793) — IETF, 1981. Accessed 2026-11-26.
- [Penetration Testing Execution Standard](https://www.pentest-standard.org/) — PTES contributors. Accessed 2026-11-26.
- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-26.
