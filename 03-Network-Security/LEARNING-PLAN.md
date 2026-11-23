---
title: Network Security Learning Plan
aliases:
  - Network Security Roadmap
  - Network Security Plan
tags:
  - network-security
  - learning-plan
  - index
type: index
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Network Security Learning Plan

This is the roadmap for the `03-Network-Security/` knowledge series. Read it before any other note in the domain. It defines objectives, prerequisites, the complete topic hierarchy, dependencies, lab requirements, cross-domain links, completion criteria, and the final assessment.

> [!info]+ Series goal
>
> Build a textbook-quality Network Security knowledge base that takes a Computer Science undergraduate with basic networking knowledge from security fundamentals through packet-level attack analysis, practical defence configuration, wireless security, and hands-on labs in isolated environments.

> [!warning+] Audience and safety
>
> You are assumed to know IP addressing, TCP and UDP, DNS, VLANs, and basic programming in Python. Every practical exercise stays inside a lab you own: local VMs, an internal virtual network, containers, prepared packet captures, or your own access point. Never scan public IP addresses, attack nearby Wi-Fi networks, flood public systems, or capture third-party traffic.

---

## 1. Learning Objectives

By the end of this series you should be able to:

1. Explain network security objectives, threat models, trust boundaries, security zones, and how traffic moves through a protected network.
2. Distinguish a secure network design from a secure network implementation, with examples of each.
3. Explain the packet-level operation of reconnaissance, spoofing, poisoning, sniffing, session hijacking, and denial-of-service attacks.
4. Recognise attack prerequisites, root causes, and protocol weaknesses from packet captures and logs.
5. Design layered defences using segmentation, firewalls, IDS/IPS, secure protocols, and monitoring.
6. Write, test, and audit firewall rules on Linux, Windows, Cisco IOS, and pfSense.
7. Write Suricata and Zeek detection rules, explain alert pipelines, and tune false positives.
8. Explain IPsec, TLS, WireGuard, OpenVPN, secure DNS, and certificate-based authentication at the packet and handshake level.
9. Explain IEEE 802.11 architecture, WPA2 and WPA3 handshakes, enterprise 802.1X/RADIUS, and common wireless attacks with their defences.
10. Use Wireshark, Nmap, Scapy, Suricata, Zeek, Kismet, and Python for authorized lab analysis.
11. Build and document a small segmented network, then validate it against a threat model.
12. Produce professional artefacts: a packet analysis report, a detection rule set, a firewall audit, a wireless audit, and a defence architecture proposal.

---

## 2. Required Prerequisites

Required before starting:

- Networking fundamentals from `01-Networking-Fundamentals/`: `[[What-Is-a-Computer-Network]]`, `[[OSI-Model]]`, `[[TCP]]`, `[[UDP]]`, `[[IP]]`, `[[ARP]]`, `[[DNS]]`, `[[DHCP]]`, `[[Subnetting-Fundamentals]]`, `[[VLAN-Fundamentals]]`, `[[NAT]]`, `[[TLS]]`.
- Python basics: functions, loops, dictionaries, and reading a file.
- Basic Linux and Windows command-line use.

Helpful but taught where needed:

- System security vocabulary from `02-System-Security/`: `[[Confidentiality]]`, `[[Integrity]]`, `[[Availability]]`, `[[Threat-Vulnerability-Risk-and-Exploit]]`.
- Packet capture familiarity from `01-Networking-Fundamentals/Practical-Labs/Wireshark/`.

Not required: prior penetration testing experience, cryptography mathematics, or wireless engineering.

---

## 3. Complete Topic Hierarchy

| Module | Directory | Notes | Focus |
|---|---|---|---|
| Module 1 | `Security-Fundamentals/` | 25 | Vocabulary, architecture, zones, trust, traffic models, standards |
| Module 2 | `Network-Attacks/` | 75 | Reconnaissance, network-level attacks, DoS, protocol abuse, credentials, advanced threats |
| Module 3 | `Network-Defenses/` | 83 | Architecture, firewalls, IDS/IPS, secure protocols, monitoring, automation |
| Module 4 | `Wireless-Security/` | 64 | 802.11 basics, WPA/WPA3, wireless attacks, defence, tools |
| Module 5 | `Practical-Labs/` | 61 | Nine lab categories with complete procedures |

Total planned notes: 308, plus this plan, `PROGRESS.md`, and `README.md`.

> [!note]+ Duplicate topics resolved
>
> The task lists several topics twice across sections. To avoid duplicate notes, the following are documented once: "TCP SYN Flood" and "SYN Flood" become `SYN-Flood.md`; "UDP Flood", "ICMP Flood", and "Reflection Attacks" each have one note used by both the attack and DoS sections; "IP Address Spoofing" links to `IP-Spoofing.md`. Module 1 covers defense-in-depth and architecture concepts; Module 3 covers their implementation.

### Module 1 — Network Security Fundamentals

`Security-Fundamentals/`: [[Introduction-to-Network-Security]], [[Network-Security-vs-System-Security]], [[Network-Security-Architecture]], [[Network-Security-Objectives]], [[Confidentiality-Integrity-and-Availability]], [[Network-Threats]], [[Network-Vulnerabilities]], [[Network-Attack-Surfaces]], [[Threat-Modeling-for-Networks]], [[Network-Trust-Boundaries]], [[Security-Zones]], [[Network-Segmentation]], [[Network-Security-Policies]], [[Network-Security-Controls]], [[Defense-in-Depth-Networks]], [[Zero-Trust-Architecture]], [[Perimeter-Based-Security]], [[Internal-Network-Security]], [[North-South-Traffic]], [[East-West-Traffic]], [[Network-Access-Control]], [[Network-Monitoring]], [[Network-Security-Assessment]], [[Network-Security-Lifecycle]], [[Network-Security-Standards]].

### Module 2 — Network Attacks

`Network-Attacks/`:

- Reconnaissance (11): [[Network-Reconnaissance]], [[Passive-Reconnaissance]], [[Active-Reconnaissance]], [[DNS-Enumeration]], [[WHOIS-Information]], [[Network-Mapping]], [[Host-Discovery]], [[Port-Scanning]], [[Service-Enumeration]], [[OS-Fingerprinting]], [[Banner-Grabbing]].
- Network-level (20): [[IP-Spoofing]], [[MAC-Spoofing]], [[ARP-Spoofing]], [[ARP-Poisoning]], [[Man-in-the-Middle-Attacks]], [[DNS-Spoofing]], [[DNS-Cache-Poisoning]], [[DHCP-Starvation]], [[Rogue-DHCP-Server]], [[VLAN-Hopping]], [[MAC-Flooding]], [[Switch-Table-Attacks]], [[ICMP-Based-Attacks]], [[Packet-Sniffing]], [[Session-Hijacking]], [[SYN-Flood]], [[UDP-Flood]], [[ICMP-Flood]], [[Reflection-Attacks]], [[Amplification-Attacks]].
- Denial of service (10 unique): [[DoS-Fundamentals]], [[Distributed-Denial-of-Service]], [[HTTP-Flood]], [[DNS-Amplification]], [[NTP-Amplification]], [[Resource-Exhaustion]], [[Connection-Exhaustion]], [[Application-Level-DoS]], [[DDoS-Detection]], [[DDoS-Mitigation]]. The SYN, UDP, ICMP, and reflection topics link to the network-level notes above.
- Protocol attacks (11 unique): [[TCP-Attacks]], [[UDP-Abuse]], [[DNS-Attacks]], [[DHCP-Attacks]], [[ARP-Attacks]], [[ICMP-Abuse]], [[BGP-Security-Threats]], [[Routing-Protocol-Attacks]], [[IPv6-Neighbor-Discovery-Attacks]], [[Rogue-Router-Advertisements]], [[Fragmentation-Based-Attacks]].
- Credential attacks (11): [[Password-Sniffing]], [[Credential-Interception]], [[Weak-Authentication]], [[Password-Guessing]], [[Brute-Force-Attacks]], [[Dictionary-Attacks]], [[Password-Spraying]], [[Credential-Replay]], [[NTLM-Relay-Fundamentals]], [[Kerberos-Attack-Fundamentals]], [[Weak-Network-Authentication]].
- Advanced attacks (12): [[Advanced-Persistent-Threats]], [[Lateral-Movement]], [[Network-Pivoting]], [[Tunneling]], [[Covert-Channels]], [[Command-and-Control-Traffic]], [[DNS-Tunneling]], [[Data-Exfiltration]], [[Living-off-the-Land-Techniques]], [[Network-Evasion-Techniques]], [[Firewall-Evasion-Fundamentals]], [[Intrusion-Detection-Evasion-Fundamentals]].

### Module 3 — Network Defenses

`Network-Defenses/`:

- Architecture (11): [[Introduction-to-Network-Defense]], [[Network-Defense-in-Depth]], [[Secure-Network-Architecture]], [[Security-Zone-Design]], [[DMZ-Architecture]], [[Internal-Network-Segmentation]], [[Microsegmentation]], [[Zero-Trust-Network-Architecture]], [[Secure-Network-Design]], [[NAC-Implementation]], [[Secure-Remote-Access]].
- Firewalls (17): [[Firewall-Fundamentals]], [[Packet-Filtering]], [[Stateful-Inspection]], [[Stateless-Filtering]], [[Application-Layer-Firewalls]], [[Next-Generation-Firewalls]], [[Host-Based-Firewalls]], [[Network-Based-Firewalls]], [[Web-Application-Firewalls]], [[Firewall-Rules]], [[Default-Deny-Policies]], [[Inbound-and-Outbound-Filtering]], [[Firewall-Rule-Ordering]], [[NAT-and-Firewall-Interaction]], [[Firewall-Logging]], [[Firewall-Auditing]], [[Firewall-Troubleshooting]].
- IDS/IPS (15): [[IDS-Fundamentals]], [[IPS-Fundamentals]], [[Network-Based-IDS]], [[Host-Based-IDS-Network]], [[Network-Signature-Based-Detection]], [[Anomaly-Based-Detection]], [[Network-Behavior-Based-Detection]], [[Stateful-Protocol-Analysis]], [[IDS-False-Positives]], [[IDS-False-Negatives]], [[Alert-Correlation]], [[Detection-Rules]], [[Network-Security-Monitoring]], [[IDS-IPS-Deployment]], [[Detection-Engineering]].
- Secure protocols (15): [[Network-Encryption]], [[Network-TLS-Deployment]], [[Secure-Web-Transport]], [[Secure-Remote-Administration]], [[IPsec]], [[VPN-Technologies]], [[WireGuard]], [[OpenVPN]], [[Secure-DNS]], [[DNS-over-HTTPS]], [[DNS-over-TLS]], [[Secure-Email-Transport]], [[SNMPv3]], [[Secure-Routing]], [[Certificate-Based-Authentication]].
- Monitoring (15): [[Network-Monitoring-Fundamentals]], [[Packet-Capture]], [[Flow-Monitoring]], [[NetFlow]], [[IPFIX]], [[sFlow]], [[Network-Telemetry]], [[Bandwidth-Monitoring]], [[Latency-Monitoring]], [[Traffic-Baselines]], [[Network-Anomaly-Detection]], [[Network-Log-Analysis]], [[DNS-Monitoring]], [[Connection-Monitoring]], [[Suspicious-Traffic-Detection]].
- Automation (10): [[Network-Security-Automation]], [[Python-for-Network-Security]], [[Scapy-Fundamentals]], [[Automated-Network-Inventory]], [[Automated-Port-Auditing]], [[Firewall-Rule-Validation]], [[Log-Analysis-Automation]], [[Network-Configuration-Auditing]], [[Security-Alert-Automation]], [[Network-Monitoring-Scripts]].

### Module 4 — Wireless Security

`Wireless-Security/`:

- Fundamentals (14): [[Introduction-to-Wireless-Security]], [[IEEE-802.11-Architecture]], [[Wireless-Network-Components]], [[Wireless-Access-Points]], [[Wireless-Clients]], [[SSID-and-BSSID]], [[Wireless-Channels]], [[Frequency-Bands]], [[2.4-GHz-Band]], [[5-GHz-Band]], [[6-GHz-Band]], [[Wireless-Authentication]], [[Wireless-Association]], [[Wireless-Management-Frames]].
- Protocols (14): [[WEP]], [[WPA]], [[WPA2]], [[WPA3]], [[WPA2-Personal]], [[WPA2-Enterprise]], [[WPA3-Personal]], [[WPA3-Enterprise]], [[IEEE-802.1X]], [[EAP]], [[RADIUS]], [[Protected-Management-Frames]], [[OWE]], [[Enterprise-Wi-Fi-Authentication]].
- Attacks (15): [[Wireless-Reconnaissance]], [[Rogue-Access-Points]], [[Evil-Twin-Attacks]], [[Deauthentication-Attacks]], [[Disassociation-Attacks]], [[Wireless-Eavesdropping]], [[Wireless-Password-Attacks]], [[WPS-Weaknesses]], [[Captive-Portal-Abuse]], [[KRACK-Fundamentals]], [[Wireless-MITM]], [[Management-Frame-Attacks]], [[Wireless-Denial-of-Service]], [[Client-Misconfiguration]], [[Unauthorized-Access-Points]].
- Defence (14): [[Secure-Access-Point-Configuration]], [[WPA3-Deployment]], [[Strong-Wireless-Authentication]], [[Enterprise-Wi-Fi-Security]], [[RADIUS-Configuration]], [[802.1X-Deployment]], [[Wireless-Client-Isolation]], [[Guest-Network-Isolation]], [[Wireless-Network-Segmentation]], [[Rogue-AP-Detection]], [[Wireless-Intrusion-Detection]], [[Wireless-Monitoring]], [[Secure-Roaming]], [[Wireless-Security-Auditing]].
- Tools (7): [[Wireshark-for-Wireless]], [[Kismet]], [[Aircrack-ng]], [[hcxtools]], [[hostapd]], [[wpa_supplicant]], [[Bettercap]].

### Module 5 — Practical Labs

`Practical-Labs/` with nine subdirectories:

| Category | Directory | Labs |
|---|---|---|
| Packet Analysis | `Packet-Analysis/` | 11 |
| Network Reconnaissance | `Network-Reconnaissance/` | 6 |
| Network Attacks | `Network-Attacks/` | 7 |
| Firewall Configuration | `Firewall-Configuration/` | 8 |
| IDS and IPS | `IDS-IPS/` | 7 |
| Network Monitoring | `Network-Monitoring/` | 6 |
| Wireless Security | `Wireless-Security/` | 7 |
| Python Network Security | `Python-Network-Security/` | 7 |
| Network Defense Architecture | `Network-Defense-Architecture/` | 2 |

---

## 4. Module Descriptions

### Module 1: Network Security Fundamentals

Builds the vocabulary and mental model. Explains how devices, protocols, services, applications, and controls interact; how traffic crosses a protected network; and why a correct design can still fail through a poor implementation. Includes real small-office and enterprise architecture examples.

### Module 2: Network Attacks

Provides packet-level explanations of how attacks work. Every note states prerequisites, layer, packet fields, normal and abnormal behaviour, abuse mechanism, root cause, impact, detection, prevention, and mitigation. All exercises remain in isolated labs, and every attack note includes defensive detection and mitigation.

### Module 3: Network Defenses

Turns principles into implemented controls. Covers architecture, firewall rule processing, IDS/IPS detection pipelines, secure protocols and handshakes, telemetry and monitoring, and Python automation. Includes before-and-after configurations and explicit warnings for rules that can block remote access.

### Module 4: Wireless Security

Explains IEEE 802.11 architecture and frames, WEP through WPA3, the four-way handshake, enterprise 802.1X/RADIUS, wireless attacks and their defences, and the authorised use of wireless tools. All wireless exercises use your own AP or prepared captures.

### Module 5: Practical Labs

Nine categories of hands-on work with 22 required sections per lab. Labs use VMs, containers, prepared PCAPs, and isolated networks. Every attack lab includes a detection and mitigation exercise.

---

## 5. Topic Dependencies

### Learning path

```mermaid
flowchart TD
    N1["Prerequisites: networking and Python"] --> M1["Module 1: Fundamentals"]
    M1 --> M2["Module 2: Network Attacks"]
    M1 --> M3["Module 3: Network Defenses"]
    M2 --> M3
    M2 --> M4["Module 4: Wireless Security"]
    M3 --> M4
    M3 --> M5["Module 5: Practical Labs"]
    M4 --> M5
```

### Topic dependency diagram

```mermaid
flowchart TD
    PROTO["TCP, IP, ARP, DNS, DHCP"] --> RECON["Reconnaissance and scanning"]
    PROTO --> SPOOF["Spoofing and poisoning attacks"]
    SPOOF --> MITM["MITM and session hijacking"]
    PROTO --> DOS["DoS and amplification"]
    ZONES["Zones, segmentation, trust boundaries"] --> FW["Firewall design and rules"]
    RECON --> IDS["IDS and detection rules"]
    SPOOF --> IDS
    DOS --> MON["Monitoring and baselines"]
    FW --> ARCH["Secure network architecture"]
    IDS --> ARCH
    MON --> ARCH
    ARCH --> LABS["Practical labs"]
    PROTO --> 802["802.11 frames and handshakes"]
    802 --> WATTACK["Wireless attacks"]
    WATTACK --> WDEF["Wireless defence"]
    WDEF --> LABS
```

### Why this order

- Fundamentals first: every later note uses terms such as zone, trust boundary, and attack surface.
- Attacks before defences: a firewall rule or detection signature only makes sense once you know the traffic pattern it blocks.
- Wireless comes after both: it reuses attack and defence concepts in a different medium with different frames and keys.
- Labs last: every tool and command has been explained in theory first.

---

## 6. Recommended Learning Sequence

1. Phase 1: read Module 1 in order.
2. Phase 2: read Module 2 sections A to F in order. Keep a packet sketch for each attack.
3. Phase 3: read Module 3 sections A to F. Build a small lab firewall and one Suricata rule while reading.
4. Phase 4: read Module 4 sections A to E. Use your own AP and prepared captures only.
5. Phase 5: work through Module 5 labs in the order listed per category.
6. Phase 6: complete the final practical assessment in section 13 without consulting notes.

---

## 7. Practical Exercises

- Packet Analysis: capture Ethernet, ARP, DNS, DHCP, TCP handshake, retransmissions, UDP, ICMP, TLS; detect unusual patterns; write display filters.
- Network Reconnaissance: host discovery, selected port scans, service versions, inventory, Nmap output analysis, TCP versus UDP scanning.
- Network Attacks: ARP spoofing between isolated VMs, DNS spoofing in a lab, SYN flood trace analysis without sending destructive traffic, rogue DHCP on an isolated network, prepared PCAP spoofing analysis, simulated MITM, suspicious DNS detection. Every lab adds detection and mitigation.
- Firewall Configuration: Linux rules, UFW, nftables, Windows Firewall, default-deny, selected services, rule audit, allowed and blocked traffic tests.
- IDS and IPS: install Suricata, capture traffic, write a rule, detect suspicious DNS, analyse alerts, use Zeek, compare IDS and IPS.
- Network Monitoring: capture, baseline, DNS logs, connection logs, abnormal traffic, Python traffic report.
- Wireless Security: inspect your own AP, identify channels, analyse a prepared capture, configure a secure AP, WPA2 or WPA3, guest network, simulated rogue AP detection.
- Python Network Security: inventory script, Nmap XML parser, TCP checker, PCAP parser, DNS log analyser, firewall rule auditor, monitoring script.
- Network Defense Architecture: design a small office network and an enterprise segmented network.

---

## 8. Required Tools

Nmap, Wireshark, TShark, tcpdump, Scapy, Suricata, Zeek, Security Onion concepts, iptables, nftables, UFW, Windows Defender Firewall, Cisco IOS ACLs, pfSense, Kismet, Aircrack-ng, hcxtools, hostapd, wpa_supplicant, Bettercap, Python 3.11+, Bash, PowerShell.

---

## 9. Recommended Software

- Ubuntu 24.04 LTS VM for Linux firewall, IDS, and Python labs.
- Windows 11 23H2 or Server 2022 evaluation VM for Windows Firewall and PowerShell.
- Cisco IOS 15.x image in Packet Tracer or GNS3 for ACL labs.
- pfSense CE in a VM for firewall labs.
- Kali Linux or a dedicated security VM for authorized lab tooling only.
- A wireless interface that supports monitor mode, used only against your own AP.
- Python packages: `scapy`, `python-nmap` or raw XML parsing, `dpkt` or `scapy` for PCAP parsing. Install inside a virtual environment.

---

## 10. Lab Requirements

> [!warning]+ Isolation mandatory
>
> Use VirtualBox or VMware with an internal/host-only network. Take a snapshot before each lab. Use only the private ranges `192.168.56.0/24`, `10.0.0.0/24`, or `172.16.0.0/16`. Never bridge a vulnerable VM to a production network. Never scan public IPs or attack nearby wireless networks.

Each lab must state: objective, difficulty, learning outcomes, prerequisites, tools, environment, topology, IP plan, safety, initial configuration, procedure, commands, scripts, expected output, packet-level explanation, security analysis, verification, troubleshooting, cleanup, questions, and references.

---

## 11. Cross-Links to Other Vault Sections

| Network Security topic | Related section | Connection |
|---|---|---|
| Fundamentals and protocols | `01-Networking-Fundamentals/` | ARP, IP, TCP, UDP, DNS, DHCP, VLANs, NAT, TLS foundations |
| [[Network-Security-Controls]] | `02-System-Security/` | Host hardening complements network controls |
| Secure protocols | `04-Cryptography/` | Keys, hashes, certificates, and cipher design |
| Attack and tool notes | `05-Linux-and-Ethical-Hacking-Tools/` | Tool fluency and command practice |
| [[Host-Based-IDS-Network]] | `06-Operating-System-Security/` | Host internals and memory protection |
| [[Web-Application-Firewalls]], [[HTTP-Flood]] | `07-Web-Security/` | Web-layer attacks and defences |
| Reconnaissance and attack notes | `08-Penetration-Testing/` | Authorised testing methodology |
| Packet capture and logs | `09-Digital-Forensics/` | Network evidence and timelines |
| C2 and exfiltration notes | `10-Malware-Analysis/` | Malware behaviour and indicators |
| [[Certificate-Based-Authentication]], [[NAC-Implementation]] | `11-Identity-and-Access-Management/` | Identity and access controls |
| [[Network-Security-Standards]] | `12-Security-Standards-and-Frameworks/` | Governance and compliance context |
| APT and case context | `13-Security-Research-and-Case-Studies/` | Real incidents and research |
| All labs | `14-Practical-Labs-and-CTFs/` | Additional practice platforms |
| All references | `15-References-and-Resources/` | Shared standards library |

---

## 12. Module Completion Criteria

### Universal note checklist

- [ ] Five depth levels applied where applicable.
- [ ] Packet fields and protocol behaviour verified against official specifications.
- [ ] Attack notes include prerequisites, mechanism, impact, detection, prevention, and mitigation.
- [ ] Defence notes include practical configuration, verification, and rollback.
- [ ] Commands and scripts explained with purpose, syntax, arguments, privileges, output, errors, implications, and verification.
- [ ] Mermaid diagrams explain real flows and are explained in text.
- [ ] All tool use confined to authorised labs with safety warnings.
- [ ] `## References` with title, organisation, URL, date or version, and access date.
- [ ] No invented packet fields, protocol behaviour, commands, or references.
- [ ] Valid Markdown, language-tagged code blocks, no highlighting, minimal bold.
- [ ] Obsidian links resolve to planned or existing notes; no duplicate notes.

### Module 1 checklist

- [ ] All 25 notes exist.
- [ ] Relationship between devices, protocols, services, applications, and controls explained.
- [ ] Traffic flow through a protected network shown with a diagram.
- [ ] Secure design versus secure implementation explicitly contrasted.
- [ ] At least one real-world small-office and enterprise architecture example.

### Module 2 checklist

- [ ] All 75 notes exist, with duplicate topics documented once.
- [ ] Each attack states layer, packet structure, sequence, normal and abnormal behaviour, abuse, detection, and mitigation.
- [ ] Nmap commands include packet-level explanation.
- [ ] DoS notes distinguish volumetric, protocol, and application-layer attacks and include calculations.
- [ ] No instructions for flooding public systems.
- [ ] Credential and advanced attack notes use isolated examples and link to IAM paths where relevant.

### Module 3 checklist

- [ ] All 83 notes exist.
- [ ] Firewall notes cover iptables, nftables, UFW, Windows Defender Firewall, Cisco ACLs, and pfSense with before-and-after rules.
- [ ] Rule evaluation order and packet processing explained with diagrams.
- [ ] Warnings present for rules that can block SSH or remote access.
- [ ] IDS notes include Snort, Suricata, Zeek, and Security Onion with example rules and alerts.
- [ ] Secure protocol notes explain handshakes, authentication, key exchange, validation, and implementation errors.
- [ ] Monitoring notes include Wireshark and Zeek examples and key metrics.
- [ ] Automation notes include complete documented Python scripts.

### Module 4 checklist

- [ ] All 64 notes exist.
- [ ] WPA2 four-way handshake explained in detail with a packet-level diagram.
- [ ] WPA2/WPA3 personal and enterprise modes distinguished.
- [ ] 802.1X, EAP, and RADIUS flow explained.
- [ ] Every wireless attack has a defensive measure.
- [ ] All tool notes include architecture, installation, commands, options, output, errors, defensive use, and legal limits.
- [ ] No instructions targeting third-party or nearby networks.

### Module 5 checklist

- [ ] All 61 labs exist in the correct category directory.
- [ ] Every lab has all 22 required sections in the exact order.
- [ ] Every lab uses an isolated environment and has a cleanup procedure.
- [ ] Every attack lab includes detection and mitigation exercises.
- [ ] No lab targets a public IP or third-party wireless network.
- [ ] Scripts are complete, explained, and use dummy data.

---

## 13. Final Practical Assessment

Complete without consulting the notes. Produce one Markdown report with evidence.

1. Build an isolated lab: one Linux VM, one Windows VM, one internal network, snapshots taken.
2. Document the IP plan and a threat model with two trust boundaries and three assets.
3. Capture and annotate traffic for ARP, DNS, DHCP, and the TCP three-way handshake.
4. Run an authorized Nmap scan of your own lab host, identify service versions, and produce an inventory.
5. Demonstrate ARP spoofing between two isolated VMs, capture the traffic, then show how Dynamic ARP Inspection or static entries would stop it.
6. Write a default-deny firewall policy on Linux that permits only SSH from your management VM. Test allowed and blocked traffic, then document the rule order and a rollback.
7. Install Suricata, write a rule detecting suspicious DNS traffic, generate the traffic in your lab, and analyse the alert.
8. Build a traffic baseline from your lab and identify one injected anomaly.
9. Inspect your own access point, identify its channel and security mode, and configure a lab AP with WPA2 or WPA3 plus a guest network.
10. Write a Python script that parses a PCAP or Nmap XML file and prints a short report.
11. Design a segmented small-office network with a DMZ and document north-south and east-west controls.
12. Submit the report with commands, packet annotations, configurations, alerts, and verification evidence.

Passing standard: every claim is backed by evidence, all attack work stayed inside the lab, and every attack exercise has a documented detection and mitigation.

---

## References

- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework) — NIST, 2024. Accessed 2026-11-23.
- [NIST SP 800-41 Rev. 1: Guidelines on Firewalls and Firewall Policy](https://doi.org/10.6028/NIST.SP.800-41r1) — NIST, 2009. Accessed 2026-11-23.
- [NIST SP 800-94: Guide to Intrusion Detection and Prevention Systems](https://doi.org/10.6028/NIST.SP.800-94) — NIST, 2007. Accessed 2026-11-23.
- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE, current. Accessed 2026-11-23.
- [CISA Secure by Design](https://www.cisa.gov/securebydesign) — CISA, current. Accessed 2026-11-23.
- [RFC 791: Internet Protocol](https://www.rfc-editor.org/rfc/rfc791) — IETF, 1981. Accessed 2026-11-23.
- [IEEE 802.11 standard information](https://standards.ieee.org/ieee/802.11/7009/) — IEEE, current. Accessed 2026-11-23.
- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark, current. Accessed 2026-11-23.
