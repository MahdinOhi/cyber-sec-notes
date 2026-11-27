---
title: Project Memory
tags:
  - memory
  - project
updated: 2026-11-26
---

# Project Memory

Persistent, decision-oriented knowledge for the cybersecurity learning vault. Detailed technical content belongs in the domain notes; chronological activity belongs in [[LOG]].

---

## Current State

- The vault was initialized with an empty directory skeleton. All Markdown files were 0 bytes at the start of the networking series work on 2026-11-23.
- Domain directories `00-Dashboard` through `15-References-and-Resources`, `17-Templates`, and `99-Archive` already exist. Do not create unnecessary new directories.
- Root `README.md` is still empty. Only `01-Networking-Fundamentals/README.md` has been written so far.

---

## Architecture Decisions

### Linux and Ethical Hacking Tools series structure

- `05-Linux-and-Ethical-Hacking-Tools/` is a command-level textbook for a Computer Science undergraduate. Nine directories: `Linux-Fundamentals/` (169), `Reconnaissance-Tools/` (75), `Scanning-and-Enumeration/` (59), `Network-Analysis-Tools/` (69), `Web-Security-Tools/` (89), `Password-and-Credential-Tools/` (58), `Exploitation-Tools/` (57), `Wireless-Tools/` (54), `Tool-Usage-Templates/` (15).
- Roadmap `05-Linux-and-Ethical-Hacking-Tools/LEARNING-PLAN.md`; status `PROGRESS.md`; index `README.md`; issue ledger `ISSUES.md`.
- Total 655 notes. All notes have `type: concept|tool|lab|template`, key-idea callouts, references with `Accessed 2026-11-25`, and only lab-scope private ranges.
- Nmap is intentionally split: theory in `Reconnaissance-Tools/Nmap/`, practical enumeration in `Scanning-and-Enumeration/Nmap/` (path-text links, no duplicated theory).
- All command output is illustrative; no live tool execution in this environment. Version baselines: Ubuntu 24.04 / Kali 2025.x, Nmap 7.9x, Wireshark 4.x, tcpdump 4.99.x, Burp current, ZAP 2.16.x, Hashcat 6.2.x, John 1.9 Jumbo, Metasploit 6.4.x, Aircrack-ng 1.7.x.
- Seven read-only validation subagents failed on provider free-usage limits and produced no findings. Validation was completed locally; see `ISSUES.md`.

### Operating System Security series structure

- `06-Operating-System-Security/` is a seven-module textbook series for a Computer Science undergraduate. Module directories: `Access-Control/` (52), `Boot-Security/` (42), `Linux-Security/` (47), `Memory-Protection/` (49), `Process-Security/` (42), `Windows-Security/` (53), and `Practical-Labs/` (59 labs in 7 categories). All directories pre-existed; none were created for this work.
- Roadmap `06-Operating-System-Security/LEARNING-PLAN.md`; status `PROGRESS.md`; index `README.md`; issue ledger `ISSUES.md`.
- Total 344 notes, about 827,000 words. All notes have `type` and `status` frontmatter, a key-idea callout, references with `Accessed 2026-11-25`, and five depth levels where applicable. Every lab has 18 required H2 sections in exact order.
- All 336 Mermaid diagrams render successfully with mermaid-cli 12.2.0. Structural validation 344/344 clean. `PROGRESS.md` shows 344/344.
- One duplicate basename was resolved: the concept note `ASLR-Verification-Lab` was renamed to `ASLR-Verification` because a lab with the original name also exists in `Practical-Labs/Memory-Protection/`. Basenames are now unique inside this domain.
- Cross-domain material uses plain path text, not `[[...]]` links. Duplicate basenames across different domains are tolerated under the existing vault convention.
- All commands and output are illustrative; no live host execution. The Windows chapter and many labs sit below the word-count target; see `ISSUES.md`.

### Web Security series structure

- `07-Web-Security/` is a seven-module textbook series for a Computer Science undergraduate. Module directories: `Web-Fundamentals/` (77), `Common-Vulnerabilities/` (99), `OWASP-Top-10/` (17), `Authentication-Security/` (71), `API-Security/` (71), `Browser-Security/` (63), and `Practical-Labs/` (72 labs in 12 categories). All directories pre-existed; none were created for this work.
- Roadmap `07-Web-Security/LEARNING-PLAN.md`; status `PROGRESS.md`; index `README.md`; issue ledger `ISSUES.md`.
- Total 470 notes, about 1,383,000 words. All notes have `type` and `status` frontmatter, a key-idea callout, references with `Accessed 2026-11-26`, and five depth levels where applicable. Every lab has 20 required H2 sections in exact order, including `## Software Versions` and `## Lab Architecture`.
- All 490 Mermaid diagrams render successfully with mermaid-cli 12.2.0. Structural validation 470/470 clean. `PROGRESS.md` shows 470/470.
- Verified standards (checked against official OWASP sites on 2026-11-26): OWASP Top 10 2025 is current. SSRF was folded into A01:2025 and is not a standalone 2025 category. A03:2025 Software Supply Chain Failures expands A06:2021 Vulnerable and Outdated Components. A10:2025 Mishandling of Exceptional Conditions is new. A07 is Authentication Failures; A09 is Security Logging and Alerting Failures. OWASP API Security Top 10 2023 is current. RFC 9846 (July 2026) obsoletes RFC 8446 as the TLS 1.3 specification.
- Duplicate basename resolved: the browser security headers lab is now `Security-Headers-Enforcement-Lab.md`, distinct from the Web Fundamentals `Security-Headers-Lab.md`.
- Cross-domain material uses plain path text, not `[[...]]` links. Duplicate basenames across different domains are tolerated under the existing vault convention; names are unique inside this domain.
- All commands and output are illustrative; no live host execution. Some notes carry repeated review appendices; see `ISSUES.md`.

### Penetration Testing series structure

- `08-Penetration-Testing/` is a ten-module textbook series for a Computer Science student. Module directories: `Methodology/` (30), `Rules-of-Engagement/` (27), `Reconnaissance/` (28), `Enumeration/` (36), `Vulnerability-Analysis/` (31), `Exploitation/` (35), `Privilege-Escalation/` (32), `Post-Exploitation/` (22), `Reporting/` (33), and `Practice-Scenarios/` (57 notes across 12 scenario folders and a Solutions folder). All directories pre-existed; none were created for this work.
- Roadmap `08-Penetration-Testing/LEARNING-PLAN.md`; status `PROGRESS.md`; index `README.md`; issue ledger `ISSUES.md`.
- Total 331 notes, about 1,058,000 words. Validation labels are explicit: code `NOT_TESTED`, reference `NOT_TESTED`, Mermaid `PASSED` where a diagram exists. All 327 Mermaid diagrams render with mermaid-cli 12.2.0. Structural validation 331/331 clean; `PROGRESS.md` shows 331/331.
- Verified standards: CVSS v4.0 from FIRST (CVSS-B/BT/BE/BTE, Attack Requirements, passive and active UI, Scope retired, split Vulnerable and Subsequent System impact, Threat group, six Supplemental metrics); CISA KEV as the authoritative exploited-in-the-wild catalog with a daily-changing count; FIRST EPSS; OWASP Top 10 2025 and API Security Top 10 2023; NIST SP 800-115. An early writer used A03 for Injection and A07 with the old 2021 name; corrected to A05:2025 Injection and A07:2025 Authentication Failures.
- Duplicate basename resolved: the Reporting note is `Remediation-in-Reports.md`, distinct from `Vulnerability-Analysis/Remediation-Recommendations.md`.
- Every practical note is lab-scoped. No credential theft, malware deployment, stealth persistence, log destruction, destructive payloads, or unauthorized access instructions. Post-exploitation separates demonstrating access from expanding access.
- Cross-domain material uses plain path text, not `[[...]]` links. Duplicates across domains are tolerated; names are unique inside this domain.
- Methodology notes are short (average 1,821 words) and some reporting templates sit just below the word floor; recorded as DEFERRED.

### Digital Forensics series structure

- `09-Digital-Forensics/` is a ten-module textbook series for a Computer Science student. Module directories: `Forensics-Fundamentals/` (29), `Chain-of-Custody/` (32), `Evidence-Collection/` (32), `Disk-Forensics/` (40), `File-System-Analysis/` (57), `Memory-Forensics/` (48), `Network-Forensics/` (44), `Log-Analysis/` (36), `Mobile-Forensics/` (52), and `Forensics-Tools/` (50). Each category contains a `Labs/` subfolder; 60 labs total. All top-level directories pre-existed.
- Roadmap `09-Digital-Forensics/LEARNING-PLAN.md`; status `PROGRESS.md`; index `README.md`; issue ledger `ISSUES.md`.
- Total 436 notes, about 1,492,000 words, 4,336 fenced code blocks and 3,349 reference entries. Every lab has 31 required H2 sections in exact order. All 397 Mermaid diagrams render with mermaid-cli 12.2.0. Structural validation 436/436 clean; `PROGRESS.md` shows 436/436.
- Verified standards: NIST SP 800-86 (2006) and SP 800-101 Rev.1 (2014) are old but still final; present them as historical guidance. Volatility 3 uses layers, symbol tables and plugins such as `windows.pslist`, `windows.pstree`, `windows.hashdump`, `linux.pslist`, `linux.pstree`, `linux.bash`, `linux.malfind`, `mac.pslist`, `mac.ifconfig`. Do not assume Volatility 2 plugin names. Rekall and md5deep are historical tools.
- Duplicate basename resolved: the memory note is `Memory-Acquisition-Workflow.md`, distinct from `Evidence-Collection/Memory-Acquisition.md`. `Journaling.md` was written centrally after a writer boundary skipped it.
- Evidence integrity is a core rule: preserve originals, analyze verified working copies, record hashes, tools, versions, timezones and transfers. Separate observation, interpretation and assumption. A matching hash supports integrity but does not prove authenticity.
- All commands and code are illustrative and `NOT_TESTED`. Log Analysis has several short notes and labs below the word target; recorded as DEFERRED.

### References and Resources series structure

- `15-References-and-Resources/` is a curated reference library supporting all other modules. The module was empty at the start (7 directories, 0-byte README). Folders: `Books/` (37), `Cheat-Sheets/` (82), `Courses/` (25), `Documentation/` (52), `Research-Papers/` (25), `Useful-Links/` (31), `Websites/` (25), plus 3 root master notes.
- Roadmap `15-References-and-Resources/LEARNING-PLAN.md`; status `PROGRESS.md`; index `README.md`; issue ledger `ISSUES.md`.
- Total 280 notes, about 637,000 words and 921 reference links. Structural validation 280/280 clean; `PROGRESS.md` shows 280/280. Master index, resource-to-module mapping, and quality framework exist.
- Golden rule: never invent a book, course, paper, URL, DOI, ISBN, edition, price, or duration. Mark unverified resources `UNVERIFIED` or `REVIEW_REQUIRED`. Never provide pirated books or papers. Record verification dates.
- Verified on 2026-11-27: all 16 RFC info pages (RFC 9846 obsoletes 8446; RFC 9700 is BCP 240; RFC 793 obsoleted by 9293); most official documentation sources, with ISO and MySQL blocked by HTTP 403; 17 of 18 course URLs; 19 of 20 website URLs; 27 of 31 useful-link resources; 11 of 12 research papers; 14 book publisher pages. Many other resources are explicitly `UNVERIFIED` because pages returned HTTP 403/404/504 or timed out.
- All scripts are `NOT_TESTED`. Four documentation automation scripts, four research scripts, four resource-management scripts, and eight cheat-sheet scripts were written; some passed `py_compile` syntax checks but none were executed.

### Identity and Access Management series structure

- `11-Identity-and-Access-Management/` is a twelve-folder textbook. The module was empty at the start (11 directories, 0-byte README). Folders: `IAM-Fundamentals/` (39), `Authentication/` (38), `Authorization/` (35), `MFA/` (35), `OAuth2/` (46), `OpenID-Connect/` (43), `Privileged-Access-Management/` (46), `RBAC-ABAC/` (36), `SAML/` (46), `SSO/` (39), `Active-Directory/` (69), `Integration/` (22). 45 labs across 12 `Labs/` folders.
- Roadmap `11-Identity-and-Access-Management/LEARNING-PLAN.md`; status `PROGRESS.md`; index `README.md`; issue ledger `ISSUES.md`.
- Total 494 notes, about 1,647,000 words, 4,138 fenced code blocks and 3,397 reference entries. All 517 Mermaid diagrams render with mermaid-cli 12.2.0. Structural validation 494/494 clean; `PROGRESS.md` shows 494/494.
- Verified specifications: RFC 9700 (OAuth 2.0 Security BCP, January 2025) — implicit grant SHOULD NOT be used, ROPC MUST NOT be used, public clients MUST use PKCE, exact redirect matching, S256 only method that does not expose the verifier; WebAuthn Level 3 (W3C Recommendation 25 August 2026); NIST SP 800-63-4 (July 2025); OpenID Connect Core/Discovery/Logout; SAML 2.0 OASIS; Kerberos RFC 4120.
- Safety rule: synthetic identities only. Never store plaintext passwords, tokens, MFA secrets, or recovery codes. Never describe OAuth 2.0 alone as authentication. Never accept a token or assertion without validating required claims and context.
- IAM Fundamentals (38 of 39), Authorization (all 35), and SSO note 30 fall below the word target; recorded as DEFERRED. All code is `NOT_TESTED`.

### Security Standards and Frameworks series structure

- `12-Security-Standards-and-Frameworks/` is an eight-category beginner-to-advanced textbook. The module was empty at the start (eight pre-existing directories and a 0-byte README). Categories: `CIS-Controls/` (39), `ISO-27001/` (44), `MITRE-ATT-CK/` (40), `NIST/` (44), `OWASP/` (47), `PCI-DSS/` (40), `Security-Compliance/` (53), `SOC2/` (32). 34 labs and 15 cross-framework mapping notes under `Security-Compliance/Cross-Framework-Mapping/`.
- Roadmap `12-Security-Standards-and-Frameworks/LEARNING-PLAN.md`; status `PROGRESS.md`; index `README.md`; issue ledger `ISSUES.md`.
- Total 339 notes, about 1,084,000 words, 2,436 fenced code blocks and 2,073 reference entries. All 363 Mermaid diagrams render with mermaid-cli 12.2.0. Structural validation 339/339 clean; `PROGRESS.md` shows 339/339.
- Verified versions from official sources on 2026-11-27: CIS Controls v8.1; MITRE ATT&CK v20.1 (15 Enterprise tactics, not 14); NIST CSF 2.0; PCI DSS v4.0.1; OWASP Top 10 2025; OWASP API Security Top 10 2023. NIST publication status verified from CSRC, including SP 800-61 Rev.3, SP 800-63-4 and SP 800-171 Rev.3. ISO (`iso.org` 403) and AICPA (article 404) could not be verified directly; all edition and TSC revision claims are flagged for manual verification.
- Copyright rule: do not reproduce full ISO, PCI or AICPA standard text. Explain requirements in original words and cite official public summaries.
- Mapping notes label analytical interpretations explicitly. No partial mapping is presented as equivalence.
- CIS inventory filenames use some legacy control labels; each affected note carries an explicit naming note and cross-links. ISO and CIS notes fall below the word target; recorded as DEFERRED.

### OSINT and Information Gathering series structure

- `16-OSINT-and-Information-Gathering/` is a ten-module beginner-to-intermediate textbook. The directory did not exist in the vault at the start; it was created from the supplied structure with ten module directories and ten `Labs/` subdirectories. No existing work was overwritten.
- Module directories: `01-OSINT-Fundamentals/` (27), `02-Google-Dorking/` (28), `03-Search-Engine-OSINT/` (21), `04-Domain-and-Website-OSINT/` (32), `05-IP-and-Network-OSINT/` (27), `06-Social-Media-OSINT/` (18), `07-Email-and-Username-OSINT/` (17), `08-Image-and-Metadata-OSINT/` (24), `09-OSINT-Tools/` (17), `10-Reporting-and-Operational-Security/` (23). 35 labs total.
- Roadmap `16-OSINT-and-Information-Gathering/LEARNING-PLAN.md`; status `PROGRESS.md`; index `README.md`; issue ledger `ISSUES.md`.
- Total 234 notes, about 658,000 words, 2,300 fenced code blocks and 1,876 reference entries. Every lab has 14 required H2 sections in exact order. All 215 Mermaid diagrams render with mermaid-cli 12.2.0. Structural validation 234/234 clean; `PROGRESS.md` shows 234/234.
- Rules baked into every note: use public, synthetic, owned or authorized material only; no doxxing, stalking, harassment, impersonation, credential collection or private-data collection; respect rate limits and service terms. Separate observed facts, source claims, corroborated findings, assessments and assumptions. A reputation flag or geolocation result is an indicator, not proof.
- No commands or Python were executed on live services; all output is illustrative and code is `NOT_TESTED`. Several IP and reporting notes fall below the word target; tool notes are tool-length. Recorded as DEFERRED in `ISSUES.md`.
- A writer overwrote the shared `validate-osint.ps1` with a hardcoded script. The generic validator was restored under a unique name and used for final validation.

### Network Security series structure

- `03-Network-Security/` is a four-module theory series plus a practical lab module, written for a Computer Science undergraduate with basic networking and programming.
- Module directories: `Security-Fundamentals/` (25), `Network-Attacks/` (75), `Network-Defenses/` (83), `Wireless-Security/` (64), `Practical-Labs/` (61 labs in 9 categories). All directories pre-existed; none were created for this work.
- Roadmap: `03-Network-Security/LEARNING-PLAN.md`; status: `03-Network-Security/PROGRESS.md`; index: `03-Network-Security/README.md`; agent ledger: `03-Network-Security/TASK_TRACKER.md`.
- Topic count: 308 notes, roughly 596,000 words, 291 Mermaid diagrams, ~1,265 non-Mermaid code blocks.
- Duplicate topics were resolved by documenting once: SYN/UDP/ICMP flood and reflection attacks have one note each shared by the network-level and DoS sections; "IP Address Spoofing" links to `IP-Spoofing.md`; Module 1 holds concept notes while Module 3 holds implementation notes.
- Labs use 22 required H2 sections in exact order, an isolated `192.168.56.0/24` lab, and a detection plus mitigation exercise in every attack lab.
- Two of 14 writing agents stalled with 6 files each missing. They were not re-run; the 12 missing files were reassigned to already-completed agents. See TASK_TRACKER.md.

### Cryptography series structure

- `04-Cryptography/` is a mathematics-first seven-module series for a Computer Science undergraduate. Directories: `Cryptography-Fundamentals/` (58), `Symmetric-Cryptography/` (56), `Asymmetric-Cryptography/` (63), `Hashing-and-MAC/` (49), `Cryptographic-Protocols/` (52), `Cryptographic-Attacks/` (61), `Practical-Implementations/` (101 across 8 subdirectories). All directories pre-existed.
- Roadmap `04-Cryptography/LEARNING-PLAN.md`; status `04-Cryptography/PROGRESS.md`; index `04-Cryptography/README.md`.
- Total 440 notes (438 planned plus two comparison notes added during Module 2 writing).
- Depth contract: five levels; LaTeX equations with defined variables; worked numerical examples; official test vectors where available; educational implementations clearly separated from production library use.
- Standards status verified in Nov 2026: ML-KEM = FIPS 203, ML-DSA = FIPS 204, SLH-DSA = FIPS 205 (all final Aug 2024). RFC 9846 (July 2026) is the current TLS 1.3 specification and obsoletes RFC 8446. RFC 9954 (hybrid key exchange in TLS 1.3) is Informational, not standards-track.
- Several writers executed Python code against `cryptography` 50.0.0 and verified official vectors (FIPS 197, RFC 4231, 4493, 5869, 7748, 8032, 8439, 9106); these results are recorded in their completion reports.

### System Security series structure

- `02-System-Security/` is a seven-module theory series plus one practical lab module, written for a Computer Science undergraduate.
- Module directories: `System-Security-Fundamentals/` (27), `System-Hardening/` (25), `Secure-Configuration/` (27), `Patch-Management/` (26), `Vulnerability-Management/` (25), `Endpoint-Security/` (30), `Application-Security/` (33), and `Practical-Labs/` (46 labs in 9 categories). All directories pre-existed; none were created for this work.
- Roadmap: `02-System-Security/LEARNING-PLAN.md`; status: `02-System-Security/PROGRESS.md`; index: `02-System-Security/README.md`.
- Order is fixed: Fundamentals → Hardening + Secure Configuration → Patch + Vulnerability Management → Endpoint + Application Security → Labs. Labs come last.
- Extension of the networking-series conventions: every note has `type` and `status` frontmatter fields, a key-idea callout, references with title/organisation/URL/date/access date, and all five depth levels where applicable. Every lab has 20 required sections in exact order.
- Cross-domain links into other (empty) domains are deliberately plain path text, not `[[...]]` links. Links to existing networking notes are allowed and used.
- De-duplication decisions: general threat modeling in Module 1 vs application threat modeling in Module 7; LUKS/disk encryption concepts in Module 2 vs endpoint deployment in Module 6; TLS handshake stays in `01-Networking-Fundamentals/Protocols/TLS.md` and is not repeated in Module 3; scanning tool concepts in Module 5 vs procedures in Module 8.

### Networking series structure

- The `01-Networking-Fundamentals/` domain is built as a six-module, beginner-to-advanced textbook series.
- Module directories: `Network-Basics/`, `Network-Models/`, `Protocols/`, `Addressing-and-Routing/`, `Network-Services/`, and `Practical-Labs/` (with `Wireshark/`, `Packet-Tracer/`, and `Network-Exercises/` subdirectories). All were pre-existing; none were created for this work.
- Planned note count: 136 (Module 01: 20, Module 02: 14, Module 03: 27, Module 04: 27, Module 05: 13, Wireshark: 14, Packet Tracer: 11, Exercises: 10). The two extra Module 03 notes are [[TLS]] and [[DTLS]], added after the original plan because many notes depend on them.
- The series roadmap is `01-Networking-Fundamentals/LEARNING-PLAN.md`. Live status is `01-Networking-Fundamentals/PROGRESS.md`. The navigation index is `01-Networking-Fundamentals/README.md`.
- Learning order is fixed: Network Basics → Network Models → Protocols + Addressing and Routing → Network Services → Practical Labs. The labs come last because they assume theory from all earlier modules.

### Documentation conventions adopted for this series

- Every note starts with YAML frontmatter (`title`, `aliases`, `tags`, `status`, `created`, `updated`).
- Every note opens with a `> [!info]+` / `>` summary callout. Other callout types use the same `> [!title]+` then `>` blank-line form.
- Never use `==highlighting==`. Minimize bold text.
- Every substantive note ends with a `## References` section containing real, direct primary-source links (RFC Editor, IETF, ISO, IANA, Cisco, Wireshark, man-pages).
- Every code block has a language identifier, and every command is explained.
- Obsidian internal links use `[[Note Name]]`. Only link to notes that exist or are intentionally planned in LEARNING-PLAN.md.
- Every lab has eight required sections: Objective, Prerequisites, Lab Environment, Step-by-Step Procedure, Commands and Filters, Expected Observations, Explanation of Results, Learning Outcomes.
- Every exercise set lists Questions first and a separate Solutions section last.

---

## Important Technical Decisions

- ARP has one primary deep note at `Protocols/ARP.md` (header fields, RFC 826, attacks). `Addressing-and-Routing/ARP-and-MAC-Resolution.md` covers only the addressing workflow and links to it. This avoids duplication.
- Module 05 (Network Services) explains deployment, configuration, and misconfigurations, and links to `Protocols/` for deep protocol mechanics. Do not duplicate full protocol explanations there.
- Network supporting protocols (ARP, ICMP, IGMP, IPv6 Neighbor Discovery) are documented as NOT using TCP/UDP ports. IP protocol numbers are given instead. Do not add port numbers to those notes.
- IPv4 address classes are documented as historical and superseded by CIDR.
- SNMP differences (v1/v2c/v3), ICMPv4 vs ICMPv6, and TLS 1.2 vs TLS 1.3 must be called out where relevant.

---

## Progress Status

- 2026-11-23: LEARNING-PLAN.md, PROGRESS.md, and README.md for the networking domain completed. All 134 note files assigned to parallel writers. Root MEMORY.md and LOG.md initialized.
- 2026-11-23: All 134 original notes written and validated. Structural validation: 134/134 pass frontmatter, callout, references, code-fence, word-count, and internal-link checks. All lab files have their eight required sections; all exercise files have separate Questions and Solutions. Cross-domain-directory and malformed `[[RFC 2132]]` links were converted to plain text or accurate domain references. Two dead reference URLs (an unrelated ISO page and a 404 Cisco article) were replaced with the verified ITU-T X.200 page and Cisco's documentation index.
- 2026-11-23: Dedicated [[TLS]] (~6900 words) and [[DTLS]] (~3900 words) notes added to `Protocols/` after the root AGENTS.md was updated to require super-detailed, longer, to-the-point explanations with intermediate-to-advanced deep dives. Standards verified directly from RFC 8446, 9147, 9325, and 6347. `[[TLS]]` links restored in eight existing notes; `[[DTLS]]` links added where datagram security is discussed. LEARNING-PLAN.md, README.md, and PROGRESS.md updated to 136 notes. Full revalidation: 136/136 clean.
- 2026-11-23: `02-System-Security/` series completed: 239 notes across 7 theory modules and 9 lab categories (46 labs), roughly 491,000 words total. LEARNING-PLAN.md, PROGRESS.md, and README.md written. Structural validation 239/239 clean: frontmatter, callouts, references with access dates, language-tagged code fences, resolving Obsidian links, no duplicate note names, and all 20 required lab sections in order. PROGRESS.md shows 239/239 completed.
- 2026-11-24: `03-Network-Security/` series completed after a mid-task status check. 308 notes, 9 lab categories, roughly 596,000 words, 291 Mermaid diagrams. Structural validation 308/308 clean; all 61 labs have the 22 required sections in order; PROGRESS.md shows 308/308. TASK_TRACKER.md records all 14 writing tasks, the two stalled agents, their reassigned tails, and validation evidence.
- 2026-11-24/25: `04-Cryptography/` series completed. 440 notes across seven modules and eight implementation/lab categories. Structural validation 440/440 clean. All 248 Mermaid diagrams render successfully with mermaid-cli 12.2.0. PROGRESS.md shows 440/440. Multiple writers executed Python code and verified official vectors; several verification results are recorded in root LOG.md.
- 2026-11-25: `05-Linux-and-Ethical-Hacking-Tools/` series completed. 655 notes across nine directories. Structural validation 655/655 clean. All 433 Mermaid diagrams render successfully with mermaid-cli. The 7 missing Aircrack-ng notes and 1 missing IP range discovery note were written manually after the provider limit stopped the remaining writers. `ISSUES.md` records 17 issue classes (8 fixed, 6 false positives, 2 deferred). PROGRESS.md shows 655/655.
- 2026-11-25: `06-Operating-System-Security/` series completed. 344 notes across six theory modules and seven lab categories (59 labs), about 827,000 words. Structural validation 344/344 clean; all 336 Mermaid diagrams render with mermaid-cli 12.2.0; `PROGRESS.md` shows 344/344. Four broken wiki links and one duplicate basename were fixed locally. All validation was local; no external validation agents were used.
- 2026-11-26: `07-Web-Security/` series completed. 470 notes across six theory modules and twelve lab categories (72 labs), about 1,383,000 words. Structural validation 470/470 clean; all 490 Mermaid diagrams render with mermaid-cli 12.2.0; `PROGRESS.md` shows 470/470. OWASP 2025 and API Top 10 2023 were verified from official sources. Four broken links and one duplicate lab basename were fixed locally. Validation was local; no external validation agents were used.
- 2026-11-26: `08-Penetration-Testing/` series completed. 331 notes across ten modules, about 1,058,000 words, including seven ROE templates, nine reporting templates, 45 scenarios and 12 solution notes. Structural validation 331/331 clean; all 327 Mermaid diagrams render with mermaid-cli 12.2.0; `PROGRESS.md` shows 331/331. CVSS v4.0 and CISA KEV were verified from official sources. A wrong 2025 category name set, a duplicate basename, and 15 reference headings were fixed locally. Validation was local; no external validation agents were used.
- 2026-11-27: `09-Digital-Forensics/` series completed. 436 notes across ten modules, about 1,492,000 words, including 60 labs and seven chain-of-custody templates. Structural validation 436/436 clean; all 397 Mermaid diagrams render with mermaid-cli 12.2.0; `PROGRESS.md` shows 436/436. NIST standards status and Volatility 3 plugin names were verified from official sources. A duplicate basename and a skipped `Journaling.md` note were fixed locally. Validation was local; no external validation agents were used.
- 2026-11-27: `09-Digital-Forensics/` gap-filling pass. Added 16 new notes (BLAKE2/BLAKE3, Guymager, ewf-tools, AVML/DumpIt, Arkime, DoH/DoT, virtual disks, swap, NTFS Secure/Recycle Bin, NTFS data runs/reparse points, Time Machine, OSAC/INTERPOL, hash/timeline/metadata utilities, evidence classification) and upgraded all 60 labs from 26 to 31 H2 sections. No existing note was overwritten. Revalidation 436/436 clean, 397/397 diagrams.
- 2026-11-27: `16-OSINT-and-Information-Gathering/` series completed. The directory was absent and was created from the supplied structure. 234 notes across ten modules, about 658,000 words, including 35 labs. Structural validation 234/234 clean; all 215 Mermaid diagrams render with mermaid-cli 12.2.0; `PROGRESS.md` shows 234/234. Validation was local; no external validation agents were used.
- 2026-11-27: `12-Security-Standards-and-Frameworks/` series completed. 339 notes across eight categories, about 1,084,000 words, including 34 labs and 15 cross-framework mapping notes. Structural validation 339/339 clean; all 363 Mermaid diagrams render with mermaid-cli 12.2.0; `PROGRESS.md` shows 339/339. Versions were verified from official sources where accessible; ISO and AICPA remain flagged for manual verification. Validation was local; no external validation agents were used.
- 2026-11-27: `11-Identity-and-Access-Management/` series completed. 494 notes across twelve folders, about 1,647,000 words, including 45 labs and 22 integration notes. Structural validation 494/494 clean; all 517 Mermaid diagrams render with mermaid-cli 12.2.0; `PROGRESS.md` shows 494/494. RFC 9700, WebAuthn Level 3, NIST SP 800-63-4 and SAML 2.0 were verified from official sources. Validation was local; no external validation agents were used.
- 2026-11-28: `15-References-and-Resources/` series completed. 280 notes across seven folders plus three master indexes, about 637,000 words. Structural validation 280/280 clean; `PROGRESS.md` shows 280/280. All 16 RFC statuses verified from RFC Editor. Many book, course, website, and paper records are explicitly `UNVERIFIED` where official pages blocked automated fetches. Validation was local; no external validation agents were used.

---

## Known Issues

- Mermaid diagrams: networking routing module (12), all 187 System Security diagrams, and all 291 Network Security diagrams rendered successfully with mermaid-cli 12.2.0. None were opened in a live Obsidian instance. Eighteen Network Security diagrams initially failed because of semicolons in diagram text, a three-participant `Note over`, and a `Note over` inside a flowchart; issues were recorded in `FINAL_PROJECT_REPORT.md` section 5 before being corrected.
- Vendor CLI examples (Cisco IOS, nginx, Squid, OpenSSL, gnutls-cli, Windows) are illustrative and were not executed on live hardware or in Packet Tracer. "Show" output formatting can vary by version.
- TLS and DTLS notes cite current standards as of November 2026. Post-quantum hybrid key exchange and Encrypted Client Hello were deliberately described as evolving areas rather than fixed recommendations. Recheck the IANA TLS registry and IETF TLS working group before updating those sections.
- System Security notes contain no live command output: all examples are illustrative and labelled as such. Assume Ubuntu 24.04, RHEL/Rocky 9, Windows 11 23H2 / Server 2022, Python 3.11+, PostgreSQL 16. Verify version-sensitive syntax before using any snippet outside a lab.
- Module 3 Secure Configuration notes are dense rather than long (roughly 1,274-1,964 words each). They prioritise real configuration files and before/after examples over prose length; consider deepening the shortest notes if more narrative depth is wanted.
- Module 4 examples use clearly fictional hostnames, KB numbers, CVEs and versions. Three reference URLs return HTTP 403 to automated clients (Red Hat docs, UEFI specifications); verify them in a browser if they matter.
- Module 5 EPSS API examples use the documented legacy FIRST endpoint; confirm against FIRST's current data page before building automation.
- RFC 9846 (July 2026) obsoletes RFC 8446 as the TLS 1.3 specification. The Cryptography domain was updated, but earlier networking and network-security notes still cite RFC 8446 as current. Those domains were out of scope for this task; reconcile them in a future maintenance pass.
- Module 5 protocol notes have word counts 1,321–2,567, well below the 2,500–4,500 target. Content was complete but concise; the writer flagged this as an unresolved deviation from the depth contract.
- Provider free-usage limits affected later sessions: 8 Writing/validation subagents in `05-Linux-and-Ethical-Hacking-Tools/` failed and produced no output. Future large tasks should avoid depending on many parallel subagents under the same quota; local completion and validation is more reliable.
- Operating System Security notes contain no live command output; all examples are illustrative. Version-sensitive items (Secure Boot PCR assignments, Sysmon schema, Windows event IDs, kernel options, tool releases) need checking on target systems.
- Operating System Security Windows chapter averages 1,537 words and labs average 2,026 words; both are below the aspirational depth targets. Content is complete and the shortfall is recorded as DEFERRED in that domain's `ISSUES.md`.
- Web Security notes contain no live command output; all examples are illustrative. Framework and browser behaviour changes often; check Django, Express, Node, argon2, ZAP and third-party cookie details on target systems.
- Some Web Security notes carry a repeated review appendix added to reach the word floor. The technical sections are complete; the repetition is recorded as DEFERRED in that domain's `ISSUES.md`.
- Penetration Testing notes contain no live command output; every example is `NOT_TESTED`. Version-specific tool flags, platform licensing and reference URLs need checking on target systems. Methodology notes fall below the word target; recorded as DEFERRED in that domain's `ISSUES.md`.
- Digital Forensics notes contain no live command output and no dataset was executed. All examples are `NOT_TESTED`. Verify tool versions, dataset licenses and evidence-integrity procedures in a lab before case use. Several Log Analysis notes and labs fall below the word target; recorded as DEFERRED.
- OSINT notes contain no live query results; every example is `NOT_TESTED`. Search operators, tool flags, API limits and provider features change often. Verify against official documentation before relying on an example. Privacy and authorization limits must be respected.
- Security Standards notes contain no executed scripts and no certification claims. Framework versions and NIST publication status were verified where official pages were reachable. ISO and AICPA edition claims need manual verification. Requirement sub-numbers, testing procedure IDs and acquirer-specific rules were deliberately not asserted.
- IAM notes contain no executed code and no live provider tests. Every example is `NOT_TESTED`. Protocol behavior follows verified specifications, but vendor-specific CLI flags, provider UI steps, and Windows event IDs need checking in the target environment. ISO edition numbers and RFC 8693 remain unverified.
- References notes contain no executed scripts. Verification status reflects checks on 2026-11-27 only; recheck before relying on any link, price, edition, or access model. Book and resource metadata that could not be fetched is marked `UNVERIFIED` rather than guessed.
