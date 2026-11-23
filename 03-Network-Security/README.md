---
title: Network Security
aliases:
  - Network Security Vault
  - Network Security Domain
tags:
  - network-security
  - index
type: index
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Network Security

Welcome to the Network Security domain: a complete, packet-level textbook covering how networks are attacked, defended, monitored, and secured at the wireless layer.

> [!info]+ Start here
>
> Read [[LEARNING-PLAN]] first, then begin with [[Introduction-to-Network-Security]]. Use [[PROGRESS]] to see what is complete. The labs in Module 5 assume the theory from Modules 1 to 4.

> [!warning+] Authorized labs only
>
> All practical work stays inside VMs, containers, prepared packet captures, an isolated virtual network, or your own access point. Never scan public IP addresses, flood public systems, deauthenticate nearby wireless clients, capture third-party traffic, or collect real credentials. Every attack note and lab includes detection and mitigation.

---

## Module 1: Network Security Fundamentals

Directory: `Security-Fundamentals/`

[[Introduction-to-Network-Security]], [[Network-Security-vs-System-Security]], [[Network-Security-Architecture]], [[Network-Security-Objectives]], [[Confidentiality-Integrity-and-Availability]], [[Network-Threats]], [[Network-Vulnerabilities]], [[Network-Attack-Surfaces]], [[Threat-Modeling-for-Networks]], [[Network-Trust-Boundaries]], [[Security-Zones]], [[Network-Segmentation]], [[Network-Security-Policies]], [[Network-Security-Controls]], [[Defense-in-Depth-Networks]], [[Zero-Trust-Architecture]], [[Perimeter-Based-Security]], [[Internal-Network-Security]], [[North-South-Traffic]], [[East-West-Traffic]], [[Network-Access-Control]], [[Network-Monitoring]], [[Network-Security-Assessment]], [[Network-Security-Lifecycle]], [[Network-Security-Standards]].

## Module 2: Network Attacks

Directory: `Network-Attacks/`

Reconnaissance: [[Network-Reconnaissance]], [[Passive-Reconnaissance]], [[Active-Reconnaissance]], [[DNS-Enumeration]], [[WHOIS-Information]], [[Network-Mapping]], [[Host-Discovery]], [[Port-Scanning]], [[Service-Enumeration]], [[OS-Fingerprinting]], [[Banner-Grabbing]].

Network-level: [[IP-Spoofing]], [[MAC-Spoofing]], [[ARP-Spoofing]], [[ARP-Poisoning]], [[Man-in-the-Middle-Attacks]], [[DNS-Spoofing]], [[DNS-Cache-Poisoning]], [[DHCP-Starvation]], [[Rogue-DHCP-Server]], [[VLAN-Hopping]], [[MAC-Flooding]], [[Switch-Table-Attacks]], [[ICMP-Based-Attacks]], [[Packet-Sniffing]], [[Session-Hijacking]], [[SYN-Flood]], [[UDP-Flood]], [[ICMP-Flood]], [[Reflection-Attacks]], [[Amplification-Attacks]].

Denial of service: [[DoS-Fundamentals]], [[Distributed-Denial-of-Service]], [[HTTP-Flood]], [[DNS-Amplification]], [[NTP-Amplification]], [[Resource-Exhaustion]], [[Connection-Exhaustion]], [[Application-Level-DoS]], [[DDoS-Detection]], [[DDoS-Mitigation]].

Protocol attacks: [[TCP-Attacks]], [[UDP-Abuse]], [[DNS-Attacks]], [[DHCP-Attacks]], [[ARP-Attacks]], [[ICMP-Abuse]], [[BGP-Security-Threats]], [[Routing-Protocol-Attacks]], [[IPv6-Neighbor-Discovery-Attacks]], [[Rogue-Router-Advertisements]], [[Fragmentation-Based-Attacks]].

Credential attacks: [[Password-Sniffing]], [[Credential-Interception]], [[Weak-Authentication]], [[Password-Guessing]], [[Brute-Force-Attacks]], [[Dictionary-Attacks]], [[Password-Spraying]], [[Credential-Replay]], [[NTLM-Relay-Fundamentals]], [[Kerberos-Attack-Fundamentals]], [[Weak-Network-Authentication]].

Advanced attacks: [[Advanced-Persistent-Threats]], [[Lateral-Movement]], [[Network-Pivoting]], [[Tunneling]], [[Covert-Channels]], [[Command-and-Control-Traffic]], [[DNS-Tunneling]], [[Data-Exfiltration]], [[Living-off-the-Land-Techniques]], [[Network-Evasion-Techniques]], [[Firewall-Evasion-Fundamentals]], [[Intrusion-Detection-Evasion-Fundamentals]].

## Module 3: Network Defenses

Directory: `Network-Defenses/`

Architecture: [[Introduction-to-Network-Defense]], [[Network-Defense-in-Depth]], [[Secure-Network-Architecture]], [[Security-Zone-Design]], [[DMZ-Architecture]], [[Internal-Network-Segmentation]], [[Microsegmentation]], [[Zero-Trust-Network-Architecture]], [[Secure-Network-Design]], [[NAC-Implementation]], [[Secure-Remote-Access]].

Firewalls: [[Firewall-Fundamentals]], [[Packet-Filtering]], [[Stateful-Inspection]], [[Stateless-Filtering]], [[Application-Layer-Firewalls]], [[Next-Generation-Firewalls]], [[Host-Based-Firewalls]], [[Network-Based-Firewalls]], [[Web-Application-Firewalls]], [[Firewall-Rules]], [[Default-Deny-Policies]], [[Inbound-and-Outbound-Filtering]], [[Firewall-Rule-Ordering]], [[NAT-and-Firewall-Interaction]], [[Firewall-Logging]], [[Firewall-Auditing]], [[Firewall-Troubleshooting]].

IDS and IPS: [[IDS-Fundamentals]], [[IPS-Fundamentals]], [[Network-Based-IDS]], [[Host-Based-IDS-Network]], [[Network-Signature-Based-Detection]], [[Anomaly-Based-Detection]], [[Network-Behavior-Based-Detection]], [[Stateful-Protocol-Analysis]], [[IDS-False-Positives]], [[IDS-False-Negatives]], [[Alert-Correlation]], [[Detection-Rules]], [[Network-Security-Monitoring]], [[IDS-IPS-Deployment]], [[Detection-Engineering]].

Secure protocols: [[Network-Encryption]], [[Network-TLS-Deployment]], [[Secure-Web-Transport]], [[Secure-Remote-Administration]], [[IPsec]], [[VPN-Technologies]], [[WireGuard]], [[OpenVPN]], [[Secure-DNS]], [[DNS-over-HTTPS]], [[DNS-over-TLS]], [[Secure-Email-Transport]], [[SNMPv3]], [[Secure-Routing]], [[Certificate-Based-Authentication]].

Monitoring: [[Network-Monitoring-Fundamentals]], [[Packet-Capture]], [[Flow-Monitoring]], [[NetFlow]], [[IPFIX]], [[sFlow]], [[Network-Telemetry]], [[Bandwidth-Monitoring]], [[Latency-Monitoring]], [[Traffic-Baselines]], [[Network-Anomaly-Detection]], [[Network-Log-Analysis]], [[DNS-Monitoring]], [[Connection-Monitoring]], [[Suspicious-Traffic-Detection]].

Automation: [[Network-Security-Automation]], [[Python-for-Network-Security]], [[Scapy-Fundamentals]], [[Automated-Network-Inventory]], [[Automated-Port-Auditing]], [[Firewall-Rule-Validation]], [[Log-Analysis-Automation]], [[Network-Configuration-Auditing]], [[Security-Alert-Automation]], [[Network-Monitoring-Scripts]].

## Module 4: Wireless Security

Directory: `Wireless-Security/`

Fundamentals: [[Introduction-to-Wireless-Security]], [[IEEE-802.11-Architecture]], [[Wireless-Network-Components]], [[Wireless-Access-Points]], [[Wireless-Clients]], [[SSID-and-BSSID]], [[Wireless-Channels]], [[Frequency-Bands]], [[2.4-GHz-Band]], [[5-GHz-Band]], [[6-GHz-Band]], [[Wireless-Authentication]], [[Wireless-Association]], [[Wireless-Management-Frames]].

Protocols: [[WEP]], [[WPA]], [[WPA2]], [[WPA3]], [[WPA2-Personal]], [[WPA2-Enterprise]], [[WPA3-Personal]], [[WPA3-Enterprise]], [[IEEE-802.1X]], [[EAP]], [[RADIUS]], [[Protected-Management-Frames]], [[OWE]], [[Enterprise-Wi-Fi-Authentication]].

Attacks: [[Wireless-Reconnaissance]], [[Rogue-Access-Points]], [[Evil-Twin-Attacks]], [[Deauthentication-Attacks]], [[Disassociation-Attacks]], [[Wireless-Eavesdropping]], [[Wireless-Password-Attacks]], [[WPS-Weaknesses]], [[Captive-Portal-Abuse]], [[KRACK-Fundamentals]], [[Wireless-MITM]], [[Management-Frame-Attacks]], [[Wireless-Denial-of-Service]], [[Client-Misconfiguration]], [[Unauthorized-Access-Points]].

Defence: [[Secure-Access-Point-Configuration]], [[WPA3-Deployment]], [[Strong-Wireless-Authentication]], [[Enterprise-Wi-Fi-Security]], [[RADIUS-Configuration]], [[802.1X-Deployment]], [[Wireless-Client-Isolation]], [[Guest-Network-Isolation]], [[Wireless-Network-Segmentation]], [[Rogue-AP-Detection]], [[Wireless-Intrusion-Detection]], [[Wireless-Monitoring]], [[Secure-Roaming]], [[Wireless-Security-Auditing]].

Tools: [[Wireshark-for-Wireless]], [[Kismet]], [[Aircrack-ng]], [[hcxtools]], [[hostapd]], [[wpa_supplicant]], [[Bettercap]].

## Module 5: Practical Labs

Directory: `Practical-Labs/`

- `Packet-Analysis/` — [[Capture-Ethernet-Traffic]], [[Analyze-ARP-Traffic]], [[Analyze-DNS-Traffic]], [[Analyze-DHCP-Traffic]], [[Inspect-TCP-Three-Way-Handshake-Network]], [[Analyze-TCP-Retransmissions-Network]], [[Inspect-UDP-Traffic-Network]], [[Analyze-ICMP-Traffic]], [[Inspect-TLS-Handshake-Network]], [[Detect-Unusual-Traffic-Patterns]], [[Write-Wireshark-Display-Filters]].
- `Network-Reconnaissance/` — [[Discover-Hosts-Private-Lab]], [[Scan-Selected-Ports]], [[Identify-Service-Versions-Network]], [[Create-Network-Inventory]], [[Analyze-Nmap-Output]], [[Compare-TCP-UDP-Scanning]].
- `Network-Attacks/` — [[ARP-Spoofing-Lab]], [[DNS-Spoofing-Lab]], [[SYN-Flood-Trace-Analysis]], [[Rogue-DHCP-Lab]], [[Packet-Spoofing-PCAP-Analysis]], [[Simulated-MITM-Lab]], [[Suspicious-DNS-Detection-Lab]].
- `Firewall-Configuration/` — [[Create-Linux-Firewall-Rules]], [[Configure-UFW-Lab]], [[Configure-Nftables-Lab]], [[Configure-Windows-Firewall-Network]], [[Create-Default-Deny-Policy-Network]], [[Allow-Selected-Services-Network]], [[Audit-Firewall-Rules-Network]], [[Test-Firewall-Rules]].
- `IDS-IPS/` — [[Install-Suricata]], [[Capture-Traffic-with-Suricata]], [[Write-Basic-Detection-Rule]], [[Detect-Suspicious-DNS-Suricata]], [[Analyze-Suricata-Alerts]], [[Use-Zeek-for-Connections]], [[Compare-IDS-IPS-Behavior]].
- `Network-Monitoring/` — [[Capture-Network-Traffic-Lab]], [[Generate-Traffic-Baseline]], [[Inspect-DNS-Logs-Network]], [[Analyze-Connection-Logs]], [[Identify-Abnormal-Traffic]], [[Create-Python-Traffic-Report]].
- `Wireless-Security/` — [[Inspect-Own-Access-Point]], [[Identify-Wireless-Channels-Lab]], [[Analyze-Wireless-PCAP]], [[Configure-Secure-Access-Point]], [[Configure-WPA2-WPA3-Lab]], [[Setup-Guest-Network-Lab]], [[Detect-Simulated-Rogue-AP]].
- `Python-Network-Security/` — [[Build-Network-Inventory-Script]], [[Parse-Nmap-XML]], [[Build-TCP-Connection-Checker]], [[Parse-PCAP-Files]], [[Analyze-DNS-Logs-Python]], [[Create-Firewall-Rule-Auditor]], [[Build-Network-Monitoring-Script]].
- `Network-Defense-Architecture/` — [[Design-Small-Office-Network]], [[Design-Enterprise-Segmented-Network]].

---

## Project Records

- [[LEARNING-PLAN]] — objectives, prerequisites, hierarchy, dependencies, tools, labs, cross-links, checklists, final assessment.
- [[PROGRESS]] — live status of all 308 notes.

---

## Cross-Domain Connections

- `01-Networking-Fundamentals/` — protocol and packet foundations.
- `02-System-Security/` — host controls that complement network controls.
- `04-Cryptography/` — keys, hashes, certificates.
- `05-Linux-and-Ethical-Hacking-Tools/` — command and tool fluency.
- `06-Operating-System-Security/` — host internals.
- `07-Web-Security/` — web-layer attacks and WAFs.
- `08-Penetration-Testing/` — authorised testing methodology.
- `09-Digital-Forensics/` — network evidence and timelines.
- `10-Malware-Analysis/` — C2, exfiltration, and malware behaviour.
- `11-Identity-and-Access-Management/` — identity, NAC, certificates.
- `12-Security-Standards-and-Frameworks/` — governance.
- `13-Security-Research-and-Case-Studies/` — real incidents.
- `14-Practical-Labs-and-CTFs/` — extra practice.
- `15-References-and-Resources/` — shared standards library.

Full table: [[LEARNING-PLAN#11. Cross-Links to Other Vault Sections|LEARNING-PLAN]].

---

## References

- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework) — NIST, 2024. Accessed 2026-11-23.
- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE, current. Accessed 2026-11-23.
- [RFC 791: Internet Protocol](https://www.rfc-editor.org/rfc/rfc791) — IETF, 1981. Accessed 2026-11-23.
- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark, current. Accessed 2026-11-23.
