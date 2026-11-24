---
title: Linux and Ethical Hacking Tools Learning Plan
aliases:
  - Linux Tools Roadmap
  - Ethical Hacking Tools Plan
tags:
  - linux
  - ethical-hacking
  - learning-plan
type: index
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Linux and Ethical Hacking Tools Learning Plan

This is the roadmap for `05-Linux-and-Ethical-Hacking-Tools/`. Read it before any other note in the domain. It defines objectives, prerequisites, the full hierarchy, tool descriptions, dependencies, labs, cross-links, completion criteria, and the final assessment.

> [!info]+ Series goal
>
> Build a textbook that explains Linux internals and the major ethical-hacking tools from the command line upward: how each tool works internally, which protocols and OS mechanisms it relies on, how to read its output, how to automate it, and how to use it only in authorized labs.

> [!warning+] Authorized use only
>
> All offensive exercises use local VMs, private lab networks, intentionally vulnerable applications, prepared PCAPs, generated test hashes, or owned wireless equipment. Never scan public systems, attack third-party wireless networks, collect real credentials, or use leaked password databases.

---

## 1. Learning Objectives

1. Explain Linux architecture: kernel/user space, syscalls, processes, memory, filesystems, permissions, and boot.
2. Use the Linux command line fluently and explain the internal behaviour of common commands.
3. Write safe Bash and Python automation for system inventory, auditing, and tool output parsing.
4. Explain reconnaissance methodology and the internals of Nmap, Amass, theHarvester, and Whois/RDAP.
5. Explain scanning and enumeration, and use Gobuster and Netcat safely in a lab.
6. Explain packet structures and use Wireshark and tcpdump with correct capture/display filters.
7. Explain HTTP/S and use Burp Suite, OWASP ZAP, Nikto, and SQLMap against local vulnerable apps.
8. Explain password storage and use Hashcat and John the Ripper on generated test hashes.
9. Explain exploitation concepts and use Metasploit and SearchSploit against an intentionally vulnerable VM.
10. Explain 802.11 security and use Aircrack-ng against an owned AP or prepared capture.
11. Produce professional reports and reusable templates for every phase.
12. Understand detection and remediation for every demonstrated technique.

---

## 2. Required Prerequisites

- Basic programming: variables, loops, functions, reading files.
- Basic computer concepts: processes, files, memory, IP addresses.
- Familiarity with a command line is helpful but not assumed.

---

## 3. Linux Knowledge Requirements

Module 1 builds everything from first principles: shell basics, filesystem hierarchy, permissions, users, processes, systemd, networking commands, and security mechanisms (capabilities, SELinux, AppArmor, namespaces, seccomp, nftables, auditd).

---

## 4. Networking Knowledge Requirements

You should know what an IP address, port, TCP, UDP, DNS, and HTTP are. Tool notes explain packet-level details as needed; authoritative background lives in `01-Networking-Fundamentals/`.

---

## 5. Programming Knowledge Requirements

Python 3.11+ basics and the ability to read Bash. Automation notes introduce `python-nmap`, `scapy`, `dpkt`, `requests`, and standard-library modules with installation instructions.

---

## 6. Complete Topic Hierarchy

| Module | Directory | Notes |
|---|---|---:|
| 1 | `Linux-Fundamentals/` | 169 |
| 2 | `Reconnaissance-Tools/` | 75 |
| 3 | `Scanning-and-Enumeration/` | 59 |
| 4 | `Network-Analysis-Tools/` | 69 |
| 5 | `Web-Security-Tools/` | 89 |
| 6 | `Password-and-Credential-Tools/` | 54 |
| 7 | `Exploitation-Tools/` | 54 |
| 8 | `Wireless-Tools/` | 52 |
| 9 | `Tool-Usage-Templates/` | 15 |

Total planned notes: **655** plus this plan, `PROGRESS.md`, and `README.md`. The per-module totals in the table are authoritative; early headline estimates were revised while expanding the exact topic inventory.

### Module 1 — Linux Fundamentals

- Introduction (17): Introduction-to-Linux, History-of-Unix-and-Linux, Linux-Distributions, Linux-Kernel, Linux-Architecture, GNU-and-Linux, Open-Source-Software, Linux-vs-Windows, Linux-in-Cybersecurity, Linux-Security-Distributions, Kali-Linux, Parrot-Security-OS, Ubuntu, Debian, Arch-Linux, Fedora, Linux-Server-Environments.
- Architecture and internals (25): Kernel-Space-and-User-Space, System-Calls, Kernel-Architecture, Processes, Threads, Process-Scheduling, Process-States, Signals, Inter-Process-Communication, Memory-Management, Virtual-Memory, Paging, Shared-Libraries, Dynamic-Linking, Static-Linking, File-Descriptors, Standard-Input, Standard-Output, Standard-Error, Linux-Boot-Process, GRUB, systemd, Init-Systems, Kernel-Modules, Device-Drivers.
- Filesystem (29): Linux-Filesystem-Hierarchy, Root-Directory, etc-directory, home-directory, var-directory, tmp-directory, usr-directory, bin-directory, sbin-directory, dev-directory, proc-directory, sys-directory, run-directory, Filesystem-Types, Inodes, Hard-Links, Symbolic-Links, Mounting, Filesystem-Permissions, Ownership, ACLs, Special-Permissions, Sticky-Bit, SUID, SGID, Umask, File-Attributes, Disk-Usage, Filesystem-Security.
- Users and permissions (20): Users, Groups, UID, GID, Root-User, Sudo, PAM, passwd-File, shadow-File, group-File, sudoers-File, User-Creation, User-Deletion, Group-Management, Password-Management, Account-Locking, Login-Shells, SSH-Authentication-Linux, Access-Control-Linux, Privilege-Escalation-Misconfigurations.
- Command line (38): 20 shell-concept notes and 18 command-group notes covering every required command with full option explanations.
- Bash scripting (20): Bash-Script-Structure, Bash-Variables, Bash-Arrays, Bash-Conditionals, Bash-Loops, Bash-Functions, Bash-Arguments, Bash-Exit-Status, Bash-IO, Bash-File-Handling, Bash-Process-Management, Bash-Pipes, Bash-Redirection, Bash-Error-Handling, Bash-Logging, Bash-Signal-Handling, Cron-Jobs, Secure-Shell-Scripting, Bash-Debugging, Bash-Security-Scripts.
- Security fundamentals (20): Linux-Security-Architecture, Linux-Capabilities, SELinux, AppArmor, Linux-Namespaces, Control-Groups, Seccomp, Linux-Firewall, Netfilter, nftables, iptables, SSH-Hardening-Linux, Audit-Framework, Kernel-Hardening, ASLR-Linux, DEP-NX-Linux, Stack-Canaries, Secure-Boot-Linux, LUKS, Linux-Logging.

### Module 2 — Reconnaissance Tools

Methodology (16), `Reconnaissance-Tools/Nmap/` (25), `Amass/` (11), `theHarvester/` (11), `Whois/` (12).

### Module 3 — Scanning and Enumeration

Methodology (19), `Scanning-and-Enumeration/Nmap/` (12 practical notes linking to the main theory path), `Gobuster/` (15), `Netcat/` (13).

### Module 4 — Network Analysis Tools

Methodology (20), `Wireshark/` (30), `tcpdump/` (19).

### Module 5 — Web Security Tools

Methodology (20), `Burp-Suite/` (22), `OWASP-ZAP/` (16), `Nikto/` (12), `SQLMap/` (19).

### Module 6 — Password and Credential Tools

Fundamentals (21), `Hashcat/` (20), `John-the-Ripper/` (13).

### Module 7 — Exploitation Tools

Fundamentals (15), `Metasploit/` (24), `SearchSploit/` (15).

### Module 8 — Wireless Tools

Fundamentals (33), `Aircrack-ng/` (19).

### Module 9 — Tool Usage Templates

15 reusable templates: Tool Overview, Command Reference, Installation Guide, Practical Lab, Reconnaissance Report, Port Scan Report, Vulnerability Assessment Report, Web Security Testing Report, Packet Analysis Report, Password Audit Report, Exploit Analysis Report, Troubleshooting Guide, Python Automation Script, Bash Automation Script, Tool Comparison.

---

## 7. Tool Descriptions

| Tool | Primary purpose | Directory |
|---|---|---|
| Nmap | Host discovery, port scanning, service/OS detection, NSE | `Reconnaissance-Tools/Nmap/`, `Scanning-and-Enumeration/Nmap/` |
| Amass | Subdomain and external asset discovery | `Reconnaissance-Tools/Amass/` |
| theHarvester | OSINT email/host discovery | `Reconnaissance-Tools/theHarvester/` |
| Whois/RDAP | Registration data | `Reconnaissance-Tools/Whois/` |
| Gobuster | Directory/DNS/vhost enumeration | `Scanning-and-Enumeration/Gobuster/` |
| Netcat/Ncat | TCP/UDP connections and debugging | `Scanning-and-Enumeration/Netcat/` |
| Wireshark/TShark | GUI and CLI packet analysis | `Network-Analysis-Tools/Wireshark/` |
| tcpdump | CLI packet capture and BPF filters | `Network-Analysis-Tools/tcpdump/` |
| Burp Suite | HTTP proxy and web testing | `Web-Security-Tools/Burp-Suite/` |
| OWASP ZAP | Passive/active web scanning | `Web-Security-Tools/OWASP-ZAP/` |
| Nikto | Web server misconfiguration scanning | `Web-Security-Tools/Nikto/` |
| SQLMap | SQL injection detection and analysis | `Web-Security-Tools/SQLMap/` |
| Hashcat | GPU/CPU password recovery | `Password-and-Credential-Tools/Hashcat/` |
| John the Ripper | CPU password recovery | `Password-and-Credential-Tools/John-the-Ripper/` |
| Metasploit | Exploit framework and sessions | `Exploitation-Tools/Metasploit/` |
| SearchSploit | Local exploit database search | `Exploitation-Tools/SearchSploit/` |
| Aircrack-ng | 802.11 capture and WPA auditing | `Wireless-Tools/Aircrack-ng/` |

---

## 8. Topic Dependencies

```mermaid
flowchart TD
    A["Linux Fundamentals"] --> B["Reconnaissance Tools"]
    A --> C["Bash and Python Automation"]
    B --> D["Scanning and Enumeration"]
    D --> E["Network Analysis Tools"]
    B --> F["Web Security Tools"]
    D --> F
    E --> F
    F --> G["Password and Credential Tools"]
    G --> H["Exploitation Tools"]
    E --> I["Wireless Tools"]
    C --> J["Tool Usage Templates"]
    H --> J
```

```mermaid
flowchart TD
    FS["Filesystem and permissions"] --> USERS["Users and sudo"]
    USERS --> PROC["Processes and signals"]
    PROC --> NET["Networking commands"]
    NET --> SYS["systemd and logging"]
    SYS --> SEC["Security mechanisms"]
    SEC --> TOOLS["Security tool operation"]
```

```mermaid
flowchart TD
    PASSIVE["Passive reconnaissance"] --> ACTIVE["Active reconnaissance"]
    ACTIVE --> DISCOVERY["Host and port discovery"]
    DISCOVERY --> ENUM["Service enumeration"]
    ENUM --> VULN["Vulnerability mapping"]
    VULN --> REPORT["Reconnaissance report"]
```

```mermaid
flowchart TD
    IFACE["Capture interface"] --> BPF["Capture filter"]
    BPF --> CAP["Packet capture"]
    CAP --> DISSECT["Protocol dissection"]
    DISSECT --> DISPLAY["Display filters"]
    DISPLAY --> STREAM["Stream and conversation analysis"]
    STREAM --> ANOM["Anomaly detection"]
```

```mermaid
flowchart TD
    SCOPE["Define scope"] --> PROXY["Configure proxy"]
    PROXY --> BROWSE["Browse local app"]
    BROWSE --> PASSIVE["Passive analysis"]
    PASSIVE --> ACTIVE["Active scans on local lab"]
    ACTIVE --> VALIDATE["Manual validation"]
    VALIDATE --> REPORT["Web test report"]
```

```mermaid
flowchart TD
    HASH["Obtain generated hash"] --> ID["Identify format"]
    ID --> SELECT["Select tool and attack mode"]
    SELECT --> RUN["Controlled recovery"]
    RUN --> ANALYZE["Analyze result"]
    ANALYZE --> REPORT["Password audit report"]
```

```mermaid
flowchart TD
    VULN["Verify vulnerability"] --> MODULE["Select module"]
    MODULE --> PAYLOAD["Configure payload"]
    PAYLOAD --> EXPLOIT["Run against lab VM"]
    EXPLOIT --> SESSION["Inspect session"]
    SESSION --> REMEDIATE["Remediate and verify"]
```

```mermaid
flowchart TD
    AUTH["Authorized scope"] --> RECON["Reconnaissance"]
    RECON --> SCAN["Scanning and enumeration"]
    SCAN --> WEB["Web and network analysis"]
    WEB --> CREDS["Credential auditing"]
    CREDS --> EXPLOIT["Exploitation in lab"]
    EXPLOIT --> POST["Post-exploitation and evidence"]
    POST --> REPORT["Final assessment report"]
```

---

## 9. Recommended Learning Sequence

1. Module 1 in order: introduction, architecture, filesystem, users, command line, scripting, security.
2. Module 2: methodology, then Nmap, then other recon tools.
3. Module 3: use the lab Nmap path after the theory path; then Gobuster and Netcat.
4. Module 4: packet fundamentals, Wireshark, tcpdump.
5. Module 5: HTTP fundamentals, then Burp, ZAP, Nikto, SQLMap.
6. Module 6: password fundamentals, then Hashcat and John.
7. Module 7: exploitation fundamentals, then Metasploit and SearchSploit.
8. Module 8: wireless fundamentals, then Aircrack-ng.
9. Module 9 templates as you produce reports.

---

## 10. Practical Exercises

Labs are embedded in the relevant tool directories and cover every category listed in the task: Linux filesystem/processes/syscalls/users/permissions/scripts/network/logs/SSH/security controls; reconnaissance passive research/DNS/WHOIS/subdomains/host discovery/reporting; scanning TCP/UDP/versions/HTTP/directories/XML; network analysis Ethernet/ARP/DNS/DHCP/TCP/TLS/suspicious PCAP/filters/automation; web Burp/ZAP/Nikto/SQLMap including fix verification; password hash generation/identification/comparison/controlled recovery/audit report; exploitation SearchSploit/Metasploit/session inspection/remediation; wireless interface inspection/monitor mode/captures/channel analysis/secure AP/WPA2 vs WPA3.

---

## 11. Required Software

Kali Linux or Ubuntu 24.04 VM, VirtualBox/VMware, Python 3.11+ with `python-nmap`, `scapy`, `dpkt`, `requests`, `python-whois`, Bash, git, and the tools listed in section 7. Install only from official repositories.

---

## 12. Recommended Lab Environments

- Internal/host-only network `192.168.56.0/24`.
- Intentionally vulnerable VMs and local web apps (e.g. DVWA, Juice Shop) running locally.
- Prepared PCAP files and generated test hashes.
- Owned wireless adapter and AP for wireless labs.
- Snapshot before every lab; cleanup after every lab.

---

## 13. Cross-Links to Other Vault Sections

| Topic | Section | Connection |
|---|---|---|
| Networking commands and protocols | `01-Networking-Fundamentals/` | TCP, DNS, HTTP, TLS, subnetting foundations |
| Linux permissions and hardening | `02-System-Security/` | Host hardening and secure configuration |
| Scanning and wireless attacks | `03-Network-Security/` | Network attacks and wireless defence |
| Password hashing | `04-Cryptography/` | Hash functions, KDFs, password storage |
| Kernel and OS security | `06-Operating-System-Security/` | OS internals and memory protection |
| Web tool targets | `07-Web-Security/` | Web vulnerabilities |
| Authorised testing workflow | `08-Penetration-Testing/` | Methodology and reporting |
| PCAP evidence | `09-Digital-Forensics/` | Network forensics |
| Malware and shells | `10-Malware-Analysis/` | Payloads and persistence |
| SSH keys and authentication | `11-Identity-and-Access-Management/` | Identity controls |
| Standards | `12-Security-Standards-and-Frameworks/` | Governance |
| Cases | `13-Security-Research-and-Case-Studies/` | Real incidents |
| More labs | `14-Practical-Labs-and-CTFs/` | Practice platforms |
| References | `15-References-and-Resources/` | Shared standards library |

---

## 14. Module Completion Criteria

- [ ] Module 1: 169 notes; every listed command explained with purpose, syntax, options, output, errors, security implications, verification.
- [ ] Module 2: 75 notes; recon methodology and four tool paths complete.
- [ ] Module 3: 59 notes; separate practical Nmap path with no duplicated theory.
- [ ] Module 4: 69 notes; Wireshark and tcpdump filters explained with real examples.
- [ ] Module 5: 89 notes; Burp edition-specific features identified; SQLMap labs local only.
- [ ] Module 6: 54 notes; generated test hashes only; no real credentials.
- [ ] Module 7: 54 notes; all exploitation against lab VMs with remediation.
- [ ] Module 8: 52 notes; wireless labs use owned AP or prepared captures.
- [ ] Module 9: 15 non-empty templates.
- [ ] Every lab has the 21 required sections in order.
- [ ] Every note has references with access date and valid internal links.

---

## 15. Final Practical Assessment

1. Build an isolated lab network with a Linux attack VM and an intentionally vulnerable target.
2. Perform passive and active reconnaissance on the lab target and produce a report.
3. Scan and enumerate services; parse Nmap XML into an inventory.
4. Capture traffic with tcpdump and analyse it in Wireshark with display filters.
5. Test a local web application with Burp or ZAP; validate one finding manually.
6. Generate test hashes and run a controlled recovery exercise; write a password audit report.
7. Search for a known vulnerability with SearchSploit and verify the version on the lab target.
8. Use Metasploit against the vulnerable VM, inspect the session, then apply remediation and verify.
9. Inspect a prepared WPA2 handshake capture and explain how to secure the AP.
10. Produce a final assessment report using the templates from Module 9.

Passing standard: every action is within authorized scope, every command is explained with evidence, and every attack has detection and remediation.

---

## References

- [Kali Linux Documentation](https://www.kali.org/docs/) — Offensive Security, current. Accessed 2026-11-25.
- [Nmap Reference Guide](https://nmap.org/book/man.html) — Nmap Project, current. Accessed 2026-11-25.
- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark, current. Accessed 2026-11-25.
- [Metasploit Framework Documentation](https://docs.metasploit.com/) — Rapid7, current. Accessed 2026-11-25.
- [OWASP Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP, current. Accessed 2026-11-25.
- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE, current. Accessed 2026-11-25.
