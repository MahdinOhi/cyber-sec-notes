---
title: Linux and Ethical Hacking Tools
aliases:
  - Linux Tools Vault
  - Ethical Hacking Tools Domain
tags:
  - linux
  - ethical-hacking
  - index
type: index
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Linux and Ethical Hacking Tools

A complete, command-level textbook covering Linux internals and the major ethical-hacking tools.

> [!info]+ Start here
>
> Read [[LEARNING-PLAN]] for objectives, prerequisites, dependency diagrams, and the final assessment. Use [[PROGRESS]] for live status. Begin with [[Introduction-to-Linux]] and [[Kernel-Space-and-User-Space]].

> [!warning+] Authorized use only
>
> Every offensive exercise uses local VMs, private lab networks, intentionally vulnerable applications, prepared PCAPs, generated test hashes, or owned wireless equipment. Never scan public systems, attack third-party wireless networks, or use real credentials.

---

## Modules

| Module | Directory | Focus |
|---|---|---|
| 1 | `Linux-Fundamentals/` | Kernel, processes, filesystem, permissions, commands, Bash, security |
| 2 | `Reconnaissance-Tools/` | Methodology, Nmap theory, Amass, theHarvester, Whois |
| 3 | `Scanning-and-Enumeration/` | Methodology, practical Nmap, Gobuster, Netcat |
| 4 | `Network-Analysis-Tools/` | Packet structures, Wireshark, tcpdump |
| 5 | `Web-Security-Tools/` | HTTP, Burp Suite, ZAP, Nikto, SQLMap |
| 6 | `Password-and-Credential-Tools/` | Password security, Hashcat, John the Ripper |
| 7 | `Exploitation-Tools/` | Exploitation concepts, Metasploit, SearchSploit |
| 8 | `Wireless-Tools/` | 802.11 security, Aircrack-ng |
| 9 | `Tool-Usage-Templates/` | 15 reusable report and script templates |

## Key entry points

- Linux: [[Linux-Architecture]], [[Processes]], [[Linux-Filesystem-Hierarchy]], [[Filesystem-Permissions]], [[Bash-Script-Structure]], [[nftables]]
- Reconnaissance: [[Reconnaissance-Fundamentals]], [[Nmap-Overview]], [[Amass-Overview]], [[theHarvester-Overview]], [[WHOIS-Fundamentals]]
- Scanning: [[Scanning-Fundamentals]], [[Nmap-Practical-Overview]], [[Gobuster-Overview]], [[Netcat-Fundamentals]]
- Network analysis: [[Packet-Analysis-Fundamentals]], [[Wireshark-Architecture]], [[tcpdump-Architecture]]
- Web: [[HTTP-Fundamentals-Tools]], [[Burp-Suite-Overview]], [[ZAP-Overview]], [[SQLMap-Overview]]
- Credentials: [[Password-Authentication]], [[Hashcat-Overview]], [[John-Overview]]
- Exploitation: [[Vulnerability]], [[Metasploit-Overview]], [[SearchSploit-Overview]]
- Wireless: [[Wireless-Networking]], [[Aircrack-ng-Overview]]

---

## Project records

- [[LEARNING-PLAN]] — objectives, hierarchy, eight Mermaid diagrams, lab catalogue, completion criteria, final assessment.
- [[PROGRESS]] — status of all 655 planned notes.

## Cross-domain connections

- `01-Networking-Fundamentals/` — TCP, DNS, HTTP, TLS foundations.
- `02-System-Security/` — host hardening and configuration.
- `03-Network-Security/` — network attacks, defences, wireless security.
- `04-Cryptography/` — hashing, KDFs, certificates.
- `06-Operating-System-Security/` — kernel and memory protection.
- `07-Web-Security/` — web vulnerabilities.
- `08-Penetration-Testing/` — methodology and reporting.
- `09-Digital-Forensics/` — PCAP evidence.
- `10-Malware-Analysis/` — payloads and persistence.
- `11-Identity-and-Access-Management/` — SSH keys and authentication.
- `12-Security-Standards-and-Frameworks/` — governance.
- `13-Security-Research-and-Case-Studies/` — real incidents.
- `14-Practical-Labs-and-CTFs/` — extra practice.
- `15-References-and-Resources/` — shared standards library.

Full table: [[LEARNING-PLAN#13. Cross-Links to Other Vault Sections|LEARNING-PLAN]].

## References

- [Kali Linux Documentation](https://www.kali.org/docs/) — Offensive Security, current. Accessed 2026-11-25.
- [Nmap Reference Guide](https://nmap.org/book/man.html) — Nmap Project. Accessed 2026-11-25.
- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark. Accessed 2026-11-25.
- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE. Accessed 2026-11-25.
