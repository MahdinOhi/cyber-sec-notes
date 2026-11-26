---
title: Penetration Testing Learning Plan
aliases:
  - Penetration Testing Roadmap
tags:
  - penetration-testing
  - learning-plan
type: index
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Penetration Testing Learning Plan

This plan builds a professional penetration testing textbook in `08-Penetration-Testing/`. It starts with methodology and authorization. It ends with integrated practice scenarios and reporting.

> [!info]+ Key idea
>
> A penetration test is an authorized security assessment. The tester validates whether weaknesses are real and what impact they have. Authorization, scope, evidence, and reporting frame every technical action.

> [!warning]+ Authorization boundary
>
> Use only local virtual machines, containers, isolated networks, CTF environments, or targets with written permission. Technical access never equals authorization. Do not attack public systems.

---

## 1. Learning Objectives

After this series, the reader can:

1. Explain the penetration testing lifecycle and the purpose of each phase.
2. Define scope, rules of engagement, and legal boundaries for an assessment.
3. Collect passive and active intelligence from authorized targets.
4. Enumerate services, users, and configurations with correct interpretation of output.
5. Identify, verify, and prioritize vulnerabilities with CVSS v4.0, EPSS, and KEV.
6. Validate web, network, and system weaknesses in a controlled lab.
7. Analyze Linux and Windows privilege boundaries.
8. Assess post-access impact without causing damage.
9. Write accurate, reproducible, business-focused findings and reports.
10. Run integrated practice scenarios from reconnaissance through reporting.

---

## 2. Prerequisites from Modules 01–07

| Module | Required knowledge |
|---|---|
| `01-Networking-Fundamentals/` | DNS, TCP, UDP, IP, HTTP, TLS, packet structure |
| `02-System-Security/` | Hardening, secure configuration, patch and vulnerability management |
| `03-Network-Security/` | Network attacks, firewalls, IDS/IPS, wireless security |
| `04-Cryptography/` | Hashing, certificates, public-key cryptography |
| `05-Linux-and-Ethical-Hacking-Tools/` | Nmap, Wireshark, Burp Suite, command-line tooling |
| `06-Operating-System-Security/` | Linux and Windows access control, processes, memory protection |
| `07-Web-Security/` | HTTP internals, OWASP Top 10 2025, authentication, APIs, browser security |

Use path text when linking to prerequisite modules. Do not duplicate their explanations. Add penetration testing application and deeper operational detail instead.

---

## 3. Complete Learning Roadmap

```mermaid
flowchart TD
  P1["Phase 1 Methodology"] --> P2["Phase 2 Rules of Engagement"]
  P2 --> P3["Phase 3 Reconnaissance"]
  P3 --> P4["Phase 4 Enumeration"]
  P4 --> P5["Phase 5 Vulnerability Analysis"]
  P5 --> P6["Phase 6 Exploitation"]
  P6 --> P7["Phase 7 Privilege Escalation"]
  P7 --> P8["Phase 8 Post-Exploitation"]
  P8 --> P9["Phase 9 Reporting"]
  P9 --> P10["Phase 10 Practice Scenarios"]
  P1 --> P10
  P2 --> P10
  P3 --> P10
  P4 --> P10
  P5 --> P10
```

Each phase has its own practical exercise. The final phase combines all phases into full assessments.

---

## 4. Ten Phases

### Phase 1 — Methodology

Directory: `Methodology/` (30 notes).

- Objectives: understand the profession, test types, and lifecycle.
- Topics: introduction, assessment types, black/white/gray box, internal versus external, network/web/API/mobile/cloud/wireless/physical assessments, red/blue/purple teams, lifecycle phases, evidence, risk, reporting, retesting, ethics.
- Prerequisites: basic CS and networking.
- Practical exercise: map a fictional engagement from pre-engagement to retest using the lifecycle diagram.
- Expected skills: explain why each phase exists and when it is complete.
- Completion criteria: all 30 notes exist and the full lifecycle diagram is present in `Penetration-Testing-Lifecycle.md`.

### Phase 2 — Rules of Engagement

Directory: `Rules-of-Engagement/` (27 notes).

- Objectives: define legal and operational boundaries.
- Topics: authorization, scope, exclusions, test windows, allowed and prohibited activity, third parties, cloud restrictions, DoS limits, social engineering and physical authorization, data and credential handling, emergency stop, incident handling, documentation, seven reusable templates.
- Prerequisites: Phase 1.
- Practical exercise: complete the scope definition and rules of engagement templates for a fictional lab.
- Expected skills: write a scope that names assets, exclusions, windows, and escalation paths.
- Completion criteria: all notes and all seven templates exist with filled fictional examples.

### Phase 3 — Reconnaissance

Directory: `Reconnaissance/` (28 notes).

- Objectives: gather authorized intelligence passively and actively.
- Topics: OSINT, DNS records, WHOIS, subdomains, certificate transparency, search engines, public code repositories, fingerprinting, cloud assets, attack surface mapping, automation, correlation, and tools (`whois`, `dig`, `curl`, `openssl`, `amass`, `subfinder`, `theHarvester`, `crt.sh`).
- Prerequisites: DNS and HTTP from Module 01.
- Practical exercise: map a lab domain with DNS queries and certificate data.
- Expected skills: interpret each record type and explain its security relevance.
- Completion criteria: all notes exist and each tool note has purpose, syntax, options, output, errors, limits, and defensive relevance.

### Phase 4 — Enumeration

Directory: `Enumeration/` (36 notes).

- Objectives: identify services, versions, users, and misconfigurations.
- Topics: port states, TCP and UDP behavior, SYN and connect scanning concepts, version detection, OS fingerprinting, banner analysis, SMB, NetBIOS, LDAP, SNMP, SSH, FTP, SMTP, HTTP, databases, NFS, RPC, Windows domain, Active Directory, Linux, cloud, automation, false positives, and tools.
- Prerequisites: Phases 1–3, TCP internals from Module 01.
- Practical exercise: enumerate a local lab host and explain every open port.
- Expected skills: distinguish discovery, scanning, and enumeration and interpret ambiguous output.
- Completion criteria: all notes exist and link to Module 05 tool notes instead of duplicating them.

### Phase 5 — Vulnerability Analysis

Directory: `Vulnerability-Analysis/` (31 notes).

- Objectives: find, verify, and prioritize weaknesses.
- Topics: vulnerability versus threat versus risk, CVE, CWE, CAPEC, CVSS v4.0, EPSS, CISA KEV, databases, scanning architectures, authenticated scans, manual verification, false positives and negatives, prioritization, exploitability, dependency and configuration weaknesses, research, validation, remediation, and tools.
- Prerequisites: Phase 4.
- Practical exercise: validate a scanner finding manually and assign a CVSS v4.0 vector.
- Expected skills: explain why a scanner report is not a confirmed vulnerability.
- Completion criteria: all notes exist and CVSS v4.0 uses FIRST nomenclature (Base, BT, BE, BTE; Attack Requirements; passive and active UI; no Scope; Supplemental metrics).

### Phase 6 — Exploitation

Directory: `Exploitation/` (35 notes).

- Objectives: validate weaknesses safely in authorized labs.
- Topics: exploit theory, preconditions, RCE and LCE concepts, web injection validation, authentication and access control validation, memory corruption fundamentals, stack and heap concepts, ROP fundamentals, mitigations (ASLR, DEP/NX, canaries, PIE, CFI), calling conventions, reliability, validation, documentation, and tools.
- Prerequisites: Phase 5 and Web Security Module 07.
- Practical exercise: validate SQL injection and path traversal in DVWA or Juice Shop, then verify mitigations.
- Expected skills: state preconditions, execution flow, impact, reliability, and mitigation for each validated issue.
- Completion criteria: all notes exist, every example stays in a local lab, and no instructions enable unauthorized compromise or malware deployment.

### Phase 7 — Privilege Escalation

Directory: `Privilege-Escalation/` (32 notes).

- Objectives: analyze privilege boundaries on Linux and Windows.
- Topics: horizontal versus vertical, local versus remote, Linux UID/GID/capabilities, SUID/SGID, sudo, cron, PATH, services, kernels, secrets, Windows tokens, services, registry, privileges, unquoted paths, DLL search order, scheduled tasks, Active Directory, containers, detection, hardening, and tools.
- Prerequisites: Phase 6 and Module 06.
- Practical exercise: enumerate privilege boundaries on a deliberately vulnerable Linux and Windows VM.
- Expected skills: explain each privilege model and identify misconfigurations with native commands.
- Completion criteria: all notes exist and exercises reference only vulnerable local VMs or authorized labs.

### Phase 8 — Post-Exploitation

Directory: `Post-Exploitation/` (22 notes).

- Objectives: assess impact after authorized access.
- Topics: access validation, environment identification, permissions, sensitive data exposure, configuration review, reachability, trust relationships, lateral movement concepts, persistence risk, credential exposure, privilege boundaries, exfiltration risk, evidence, impact, cleanup, reporting, and defensive detection.
- Prerequisites: Phase 7.
- Practical exercise: document demonstrated access and impact on a lab host, then restore the snapshot.
- Expected skills: separate demonstrating access from expanding access, and avoid destructive actions.
- Completion criteria: all notes exist and every technique has a defensive section.

### Phase 9 — Reporting

Directory: `Reporting/` (33 notes).

- Objectives: produce professional, reproducible findings and reports.
- Topics: executive and technical summaries, scope, limitations, finding structure, severity, CVSS scoring, business and technical impact, evidence, reproduction, proof of concept, root cause, remediation, references, prioritization, retesting, review, presentation, responsible disclosure, and nine templates.
- Prerequisites: Phase 8.
- Practical exercise: write a full finding from a lab scenario and peer-review it against the quality checklist.
- Expected skills: write findings that are accurate, reproducible, evidence-based, business-focused, and actionable.
- Completion criteria: all notes and all nine templates exist with fictional examples only.

### Phase 10 — Practice Scenarios

Directory: `Practice-Scenarios/` (57 notes across 12 scenario folders and a solutions folder).

- Objectives: integrate all phases in realistic labs.
- Scenario groups: beginner reconnaissance, network scanning, service enumeration, vulnerability identification, web assessment, API assessment, Linux privilege escalation, Windows privilege escalation, Active Directory, post-exploitation, full assessments, advanced multi-stage.
- Prerequisites: Phases 1–9.
- Practical exercise: complete at least one scenario from each group.
- Expected skills: run an assessment end to end and report it.
- Completion criteria: every scenario has the 24 required sections, and beginner scenarios do not reveal the full solution inline.

---

## 5. Topic Dependency Map

```mermaid
flowchart TD
  M1["Methodology"] --> M2["Rules of Engagement"]
  M2 --> M3["Reconnaissance"]
  M3 --> M4["Enumeration"]
  M4 --> M5["Vulnerability Analysis"]
  M5 --> M6["Exploitation"]
  M6 --> M7["Privilege Escalation"]
  M7 --> M8["Post-Exploitation"]
  M8 --> M9["Reporting"]
  M9 --> M10["Practice Scenarios"]
  NET["Networking 01"] --> M3
  SYS["System Security 02"] --> M7
  NW["Network Security 03"] --> M4
  CRY["Cryptography 04"] --> M5
  TOOLS["Tools 05"] --> M4
  OS["OS Security 06"] --> M7
  WEB["Web Security 07"] --> M6
```

---

## 6. Penetration Testing Lifecycle

```mermaid
flowchart TD
  A["Pre-engagement and authorization"] --> B["Scope and rules of engagement"]
  B --> C["Reconnaissance"]
  C --> D["Enumeration and attack surface mapping"]
  D --> E["Vulnerability discovery and validation"]
  E --> F["Controlled exploitation"]
  F --> G["Privilege and impact analysis"]
  G --> H["Evidence collection"]
  H --> I["Risk rating and reporting"]
  I --> J["Remediation and retest"]
```

---

## 7. Rules of Engagement Workflow

```mermaid
flowchart TD
  A["Request received"] --> B["Written authorization checked"]
  B --> C["Assets and exclusions defined"]
  C --> D["Test windows and rate limits agreed"]
  D --> E["Emergency contacts recorded"]
  E --> F["Activity logged during test"]
  F --> G["Unexpected impact detected"]
  G --> H["Emergency stop invoked"]
  H --> I["Client notified and incident handled"]
  F --> J["Test completed and artifacts handed over"]
```

---

## 8. Reconnaissance and Attack Surface

```mermaid
flowchart TD
  A["Authorized target list"] --> B["Passive OSINT"]
  A --> C["DNS and certificate data"]
  B --> D["Correlated intelligence"]
  C --> D
  D --> E["Attack surface map"]
  E --> F["Prioritized enumeration targets"]
```

---

## 9. Network Scanning and Enumeration

```mermaid
flowchart TD
  A["Host discovery"] --> B["TCP port scan"]
  A --> C["UDP port scan"]
  B --> D["Service and version detection"]
  C --> D
  D --> E["OS fingerprinting"]
  E --> F["Protocol-specific enumeration"]
  F --> G["Verified service inventory"]
```

---

## 10. Vulnerability Assessment Lifecycle

```mermaid
flowchart TD
  A["Asset inventory"] --> B["Automated scan"]
  B --> C["Scanner findings"]
  C --> D["Manual verification"]
  D --> E["Exploitability assessment"]
  E --> F["CVSS v4.0 and business context"]
  F --> G["Prioritized finding list"]
  D --> H["False positive recorded"]
```

---

## 11. Exploitation and Privilege Paths

```mermaid
flowchart TD
  A["Validated weakness"] --> B["Preconditions checked"]
  B --> C["Controlled validation in lab"]
  C --> D["Access demonstrated"]
  D --> E["Local privilege analysis"]
  E --> F{"Boundary failure found"}
  F -->|Yes| G["Impact documented safely"]
  F -->|No| H["Access level recorded"]
  G --> I["Evidence captured"]
  H --> I
```

---

## 12. Linux Privilege Model

```mermaid
flowchart TD
  A["Process"] --> B["UID and GID"]
  B --> C["Supplementary groups"]
  C --> D["Linux capabilities"]
  D --> E["File permissions and ACLs"]
  E --> F["Privileged execution path"]
  F --> G["Root or service identity"]
```

---

## 13. Windows Security Token Model

```mermaid
flowchart TD
  A["User logon"] --> B["Access token"]
  B --> C["User SID and group SIDs"]
  C --> D["Privileges"]
  D --> E["Integrity level"]
  E --> F["Security descriptor check"]
  F --> G["Allowed or denied access"]
```

---

## 14. Post-Exploitation and Evidence

```mermaid
flowchart TD
  A["Authorized access"] --> B["Identify context and environment"]
  B --> C["Map reachable resources"]
  C --> D["Assess exposed data safely"]
  D --> E["Document impact"]
  E --> F["Capture minimal evidence"]
  F --> G["Remove test artifacts"]
  G --> H["Restore snapshot"]
```

---

## 15. Reporting Workflow

```mermaid
flowchart TD
  A["Verified finding"] --> B["Reproduce steps"]
  B --> C["Capture evidence"]
  C --> D["Rate severity and business impact"]
  D --> E["Write root cause and remediation"]
  E --> F["Peer review"]
  F --> G["Deliver report"]
  G --> H["Retest after remediation"]
```

---

## 16. Required Tools

Use these tools inside isolated labs only.

| Phase | Tools |
|---|---|
| Reconnaissance | `whois`, `dig`, `nslookup`, `curl`, `openssl`, `amass`, `subfinder`, `theHarvester`, `crt.sh` |
| Enumeration | Nmap, Netcat, Socat, Wireshark, tcpdump, smbclient, enum4linux-ng, LDAP and SNMP utilities, rpcclient, showmount, PowerShell |
| Vulnerability analysis | Nmap NSE, Greenbone/OpenVAS, Nessus, Trivy, Grype, OWASP Dependency-Check, pip-audit, npm audit |
| Exploitation and validation | Burp Suite, OWASP ZAP, Metasploit Framework, SearchSploit, SQLMap, GDB, Python, Scapy |
| Privilege analysis | LinPEAS, WinPEAS, Linux Smart Enumeration, Seatbelt, native Linux and Windows commands |
| Reporting | Markdown, Obsidian, CVSS calculator, Python report scripts |

Do not repeat full tool documentation from Module 05. Link to it with path text.

---

## 17. Practice Environment

Preferred local or authorized resources: OWASP Juice Shop, OWASP WebGoat, DVWA, Metasploitable, VulnHub machines, PortSwigger Web Security Academy, TryHackMe rooms, Hack The Box Academy, local Linux and Windows VMs, and Docker vulnerable applications.

Verify current availability, account requirements, licensing, and whether a resource is free or paid before relying on it. Record uncertainty in `ISSUES.md` when a platform term changes. Isolate every lab network. Take snapshots before tests.

---

## 18. Writing Conventions

- Use short direct sentences, active voice, and one idea per sentence.
- Explain every abbreviation and technical term at first use.
- Start notes with YAML frontmatter and one H1.
- Open each note with `> [!info]+ Key idea` followed by `>` on the next line.
- Never use `==highlighting==`. Minimize bold text.
- Give every code block a language identifier and explain it immediately.
- Label all untested output as illustrative. Never fabricate captured output.
- End substantive notes with `## References` and `Accessed 2026-11-26`.
- Use Mermaid node IDs with quoted labels and no semicolons.
- Keep all practical work inside authorized lab boundaries.

---

## 19. Completion Criteria

- [x] All 331 notes exist with non-empty content.
- [x] Every category has detailed documentation.
- [x] Every required topic maps to a note.
- [x] All notes and seven ROE templates exist.
- [x] All nine reporting templates exist.
- [x] Every scenario has the 24 required sections.
- [x] CVSS v4.0 follows FIRST nomenclature.
- [x] Mermaid diagrams use valid syntax.
- [x] Internal links resolve or are documented in ISSUES.md.
- [x] Safety and authorization guidance appears in every practical note.
- [x] PROGRESS.md records accurate validation labels.
- [x] Root MEMORY.md and LOG.md are updated.

---

## 20. Final Assessment

1. Plan a full internal assessment with scope and ROE.
2. Reconstruct the lifecycle and explain each phase's exit criteria.
3. Enumerate a lab host and interpret every result.
4. Validate a finding manually and assign a CVSS v4.0 vector.
5. Explain the mitigations for a memory corruption flaw.
6. Analyze a Linux and a Windows privilege boundary.
7. Document impact after access without expanding access.
8. Write a reproducible finding and a client-ready summary.
9. Complete an integrated practice scenario and report it.

---

## 21. References

- [FIRST CVSS v4.0](https://www.first.org/cvss/v4.0/) — FIRST. Accessed 2026-11-26.
- [CISA Known Exploited Vulnerabilities Catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) — CISA. Accessed 2026-11-26.
- [FIRST EPSS](https://www.first.org/epss/) — FIRST. Accessed 2026-11-26.
- [MITRE CVE](https://www.cve.org/) — MITRE. Accessed 2026-11-26.
- [MITRE CWE](https://cwe.mitre.org/) — MITRE. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-26.
- [NIST SP 800-115](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. Accessed 2026-11-26.
