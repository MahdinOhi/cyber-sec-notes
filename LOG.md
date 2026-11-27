# Change Log

Reverse chronological record of meaningful actions performed by agents in this vault. Newest entries appear at the top.

---

## 2026-11-28 — References and Resources series completed

- **Action:** Built a curated cybersecurity reference library in `15-References-and-Resources/`. The module was empty at the start (seven directories, 0-byte README). No existing note was overwritten.
- **Files created:** 280 substantive notes plus `LEARNING-PLAN.md`, `PROGRESS.md`, `README.md`, and `ISSUES.md`.
  - `Books/` — 37 notes: curated books by topic and six study guides.
  - `Cheat-Sheets/` — 82 notes: networking, Linux, Windows, security tools, web, crypto, IAM, programming, forensics, and eight safe automation scripts.
  - `Courses/` — 25 notes: free, paid, subscription, and audit-only courses plus six learning guides.
  - `Documentation/` — 52 notes: official documentation sources, 16 RFC notes, a four-script automation set, and indexes.
  - `Research-Papers/` — 25 notes: 12 paper summaries, eight research templates, and four metadata scripts.
  - `Useful-Links/` — 31 notes: organizations, advisories, threat intelligence, datasets, labs, and three resource-management scripts.
  - `Websites/` — 25 notes: technical website directory and four detailed reviews.
  - Root — `00-Master-Resource-Index.md`, `Resource-to-Module-Mapping.md`, and `Resource-Quality-Framework.md`.
- **Files updated:** `PROGRESS.md` from 280 NOT_STARTED rows to 280 COMPLETED rows with verification labels; `LEARNING-PLAN.md` completion checklist; `ISSUES.md` with 14 entries; root `MEMORY.md` with series structure, verification summary, and known issues.
- **Research performed:** Verified all 16 RFC info pages from the RFC Editor. Confirmed RFC 9846 obsoletes RFC 8446 for TLS 1.3, RFC 9700 is BCP 240, RFC 793 is obsoleted by RFC 9293, and RFC 9110 is STD 97. Verified 17 of 18 course URLs, 19 of 20 website URLs, 27 of 31 useful-link resources, 11 of 12 research papers through Crossref or arXiv, and 14 book publisher pages. Web search returned HTTP 402 throughout, so direct page fetches were used.
- **Validation performed:** structural validation 280/280 clean; 280/280 planned paths exist; 280/280 unique basenames; 280/280 tracker rows COMPLETED; 9/9 plan criteria checked. About 637,000 words and 921 reference links. Several Mermaid sets rendered with mermaid-cli 12.2.0. Validation was local; no external validation agents were used.
- **Problems found and fixed:** a writer overwrote the shared `validate-refs.ps1` with a hardcoded script; a uniquely named generic validator was restored. A course index used backslashes inside 18 wiki links; these were normalized. Three Useful-Links notes lacked a `## References` section; these were added.
- **Known issues:** no script was executed; all are `NOT_TESTED`. Many resources are `UNVERIFIED` because publisher or provider pages returned HTTP 403, 404, 504, or timed out. ACM, freeCodeCamp, CISA blog, and the StackGuard paper are specifically flagged. Verification reflects checks on 2026-11-27 and must be repeated before reliance.
- **Remaining work:** recheck unverified URLs and book metadata in a browser; confirm prices and access models before any purchase; deepen resources whose publisher pages become available.

---

## 2026-11-27 — Identity and Access Management series completed

- **Action:** Built the complete IAM textbook in `11-Identity-and-Access-Management/`. The module was empty at the start (11 directories, 0-byte README). No existing note was overwritten.
- **Files created:** 494 substantive notes plus `LEARNING-PLAN.md`, `PROGRESS.md`, `README.md`, and `ISSUES.md`.
  - `IAM-Fundamentals/` — 39 notes: identity types, enterprise IAM architecture, PDP/PEP, JML, governance, machine identity, Zero Trust, and 3 labs.
  - `Authentication/` — 38 notes: factors, password hashing, public-key and certificate auth, WebAuthn Level 3 passkeys, authentication attacks, and 4 labs.
  - `Authorization/` — 35 notes: access decision flow, DAC/MAC/RBAC/ABAC/ReBAC/capabilities, broken access control, secure engineering, and 4 labs.
  - `MFA/` — 35 notes: factor independence, all MFA methods, TOTP/HOTP internals, attacks, Django/Flask implementation, and 4 labs.
  - `OAuth2/` — 46 notes: roles, endpoints, grants, PKCE, RFC 9700 security, sender-constrained tokens, protected APIs, and 4 labs.
  - `OpenID-Connect/` — 43 notes: ID tokens, discovery, JWKS, flows, validation, logout, and 4 labs.
  - `Privileged-Access-Management/` — 46 notes: vaults, rotation, session recording, JIT/JEA, privileged attacks, sudo and Windows admin, and 4 labs.
  - `RBAC-ABAC/` — 36 notes: core/hierarchical/constrained RBAC, ABAC attributes, XACML, policies, evaluators, and 4 labs.
  - `SAML/` — 46 notes: assertions, bindings, Web Browser SSO, signature wrapping, validation steps, local IdP/SP lab workflow, and 4 labs.
  - `SSO/` — 39 notes: architecture, protocol comparison, session boundaries, IdP compromise, multi-app lab, and 3 labs.
  - `Active-Directory/` — 69 notes: forest architecture, LDAP, Kerberos message flows, NTLM, Group Policy, AD security, attack mechanisms, and 7 labs.
  - `Integration/` — 22 notes: 19 cross-topic links, master IAM architecture, end-to-end identity flow, and protocol/product distinction.
- **Files updated:** `PROGRESS.md` from 494 NOT_STARTED rows to 494 COMPLETED rows with validation labels; `LEARNING-PLAN.md` completion checklist; `ISSUES.md` with 15 entries; root `MEMORY.md` with series structure, verified specifications, and known issues.
- **Research performed:** Fetched RFC 9700 (OAuth 2.0 Security BCP, January 2025), W3C WebAuthn Level 3 Recommendation (25 August 2026), NIST SP 800-63-4, OpenID Connect Core/Discovery/Logout specifications, OASIS SAML 2.0, and Microsoft Learn pages. Writers verified MITRE ATT&CK technique IDs and OASIS SAML schemas live. Web search returned HTTP 402, so direct page fetches were used.
- **Validation performed:** structural validation 494/494 clean; 494/494 planned paths exist; 494/494 unique basenames; all 517 Mermaid diagrams rendered successfully with mermaid-cli 12.2.0; 494/494 tracker rows COMPLETED; all 45 labs verified for the 19-section contract; 9/9 plan criteria checked. About 1,647,000 words, 4,138 code blocks and 3,397 reference entries. Validation was local; no external validation agents were used.
- **Problems found and fixed:** three wrongly pathed SSO lab wiki links, markdown bold in two SAML notes, and a state diagram with label-first transitions in Integration note 01. Word-count shortfalls in IAM Fundamentals, Authorization and SSO note 30 were recorded as DEFERRED. ISO edition numbers and RFC 8693 remain flagged for manual verification.
- **Known issues:** no code was executed; all output is illustrative and code validation is `NOT_TESTED`. No plaintext credentials, tokens, MFA secrets, or recovery codes appear. OAuth 2.0 is never described alone as authentication. Implicit grant and ROPC are marked as legacy.
- **Remaining work:** verify ISO edition numbers and RFC 8693; check vendor-specific CLI flags, provider UI steps, and Windows event IDs in a lab; deepen the short IAM Fundamentals and Authorization notes.

---

## 2026-11-27 — Security Standards and Frameworks series completed

- **Action:** Built the complete standards and compliance textbook in `12-Security-Standards-and-Frameworks/`. The module was empty at the start (eight directories, 0-byte README). No existing note was overwritten.
- **Files created:** 339 substantive notes plus `LEARNING-PLAN.md`, `PROGRESS.md`, `README.md`, and `ISSUES.md`.
  - `CIS-Controls/` — 39 notes: v8.1 architecture, Safeguards, Implementation Groups, all 18 Controls, CIS Benchmarks, hardening and 5 labs.
  - `ISO-27001/` — 44 notes: ISO/IEC standardization, ISMS, clauses 4–10, Annex A themes A.5–A.18, risk treatment, SoA, audit, certification and 5 labs.
  - `MITRE-ATT-CK/` — 40 notes: v20.1 matrices, all 15 Enterprise tactics, technique identifiers, STIX/TAXII, detection engineering, Sigma, Navigator, STIX parsing and 4 labs.
  - `NIST/` — 44 notes: CSF 2.0 functions, Profiles and Tiers, RMF, SP 800-53/53A/53B, SP 800-30/37/61/63/86/115/137/171/207/218, FIPS 199/200, gap assessments and 4 labs.
  - `OWASP/` — 47 notes: Top 10 2025, API Security Top 10 2023, ASVS, WSTG, Cheat Sheet Series, SAMM, Dependency-Check, ZAP, Juice Shop, WebGoat, Threat Dragon, MASVS, secure code and 4 labs.
  - `PCI-DSS/` — 40 notes: v4.0.1 architecture, scope, Requirements 1–12, CDE, segmentation, validation, SAQ/ROC/AOC, QSA/ASV and 4 labs.
  - `Security-Compliance/` — 53 notes: governance, policy templates, risk registers, audit evidence, continuous monitoring, a fictional case study, 15 cross-framework mappings including the master matrix, and 4 labs.
  - `SOC2/` — 32 notes: SOC 1/2/3, Trust Services Criteria, Type I and II, readiness, evidence, limitations and 4 labs.
- **Files updated:** `PROGRESS.md` from 339 NOT_STARTED rows to 339 COMPLETED rows with validation labels; `LEARNING-PLAN.md` completion checklist; `ISSUES.md` with 18 entries; root `MEMORY.md` with series structure, verified versions, copyright rule and known issues.
- **Research performed:** Fetched official CIS Controls v8.1, MITRE ATT&CK version history, NIST CSF 2.0, PCI SSC document library, and OWASP pages. NIST CSRC pages were used to verify publication revisions: SP 800-61 Rev.3, SP 800-63-4, SP 800-171 Rev.3, SP 800-53 Rev.5 Release 5.2.0, SP 800-53A Rev.5. Writers verified ATT&CK technique IDs against the official STIX bundle and OWASP project versions from official project pages. `iso.org` returned HTTP 403 and AICPA article paths returned 404, so ISO edition and TSC revision claims were not asserted.
- **Validation performed:** structural validation 339/339 clean; 339/339 planned paths exist; 339/339 unique basenames; all 363 Mermaid diagrams rendered with mermaid-cli 12.2.0; 339/339 tracker rows COMPLETED; all 34 labs verified to contain the 19 required sections; 9/9 plan criteria checked. About 1,084,000 words, 2,436 code blocks and 2,073 reference entries. Validation was local; no external validation agents were used.
- **Problems found and fixed:** the original plan said 14 Enterprise ATT&CK tactics but v20.1 has 15; the plan and notes were corrected. Duplicate `Risk-Register-Lab.md` basename resolved by renaming the compliance lab. Writers flagged CIS inventory filenames that use legacy control labels; explicit naming notes and cross-links were added and the issue recorded. A03 OWASP source inconsistency, ISO/AICPA access failures and word-count shortfalls were recorded in `ISSUES.md`.
- **Known issues:** no commands or scripts were executed; all output is illustrative and code is `NOT_TESTED`. CIS and ISO notes fall below the word target. ISO edition, AICPA TSC revision, requirement sub-numbers, testing procedure IDs and acquirer-specific rules were deliberately not asserted.
- **Remaining work:** manually verify ISO and AICPA version claims; deepen short CIS and ISO notes; confirm acquirer-specific PCI rules and brand thresholds before field use.

---

## 2026-11-27 — OSINT and Information Gathering series completed

- **Action:** Built a beginner-to-intermediate OSINT textbook in `16-OSINT-and-Information-Gathering/`. The directory did not exist in the vault. It was created from the supplied structure with ten module directories and ten `Labs/` subdirectories before writing. No existing note was overwritten.
- **Files created:** 234 substantive notes plus `LEARNING-PLAN.md`, `PROGRESS.md`, `README.md`, and `ISSUES.md`.
  - `01-OSINT-Fundamentals/` — 27 notes: principles, lifecycle, requirements, source reliability, verification, correlation, ethics, privacy and OPSEC, plus 3 labs.
  - `02-Google-Dorking/` — 28 notes: exact phrase, exclusion, OR, wildcards, grouping, date and language filters; site, filetype/ext, intitle, inurl, intext, before/after, related and cache operators; combinations, indexing, false positives, refinement and defensive self-audit, plus 4 labs.
  - `03-Search-Engine-OSINT/` — 21 notes: Google, Bing, DuckDuckGo, Internet Archive, specialized engines, news, academic, cached and archived content, verification, indexing differences, bias, plus 3 labs.
  - `04-Domain-and-Website-OSINT/` — 32 notes: WHOIS, RDAP, DNS records, DNSSEC, subdomains, Certificate Transparency, TLS, web archives and metadata, plus the `whois`, `dig`, `nslookup`, `host`, `curl`, `openssl` commands, plus 4 labs.
  - `05-IP-and-Network-OSINT/` — 27 notes: IPv4/IPv6, ownership, ASNs, BGP, geolocation, passive DNS, reputation, RIRs and public threat sources, plus 4 labs.
  - `06-Social-Media-OSINT/` — 18 notes: public profiles, search, hashtags, post verification, authenticity, timelines, fake accounts, impersonation, misinformation, platform terms and ethics, plus 3 labs.
  - `07-Email-and-Username-OSINT/` — 17 notes: address structure, MX, SPF, DKIM, DMARC, exposure checks, username reuse, enumeration risks and privacy, plus 3 labs.
  - `08-Image-and-Metadata-OSINT/` — 24 notes: EXIF, IPTC, XMP, GPS, timestamps, removal, reverse search, authenticity, manipulation, landmarks and visual verification, plus 4 labs.
  - `09-OSINT-Tools/` — 17 notes: theHarvester, Amass, SpiderFoot, Maltego, Recon-ng, ExifTool, Sherlock, Shodan, Censys, WHOIS/RDAP and DNS utilities, plus 4 labs.
  - `10-Reporting-and-Operational-Security/` — 23 notes: planning, source records, evidence, hashing, confidence, corroboration, timelines, findings, limitations, report writing, a reusable template, browser isolation, account separation and metadata leakage, plus 3 labs.
- **Files updated:** `PROGRESS.md` from 234 NOT_STARTED rows to 234 COMPLETED rows; `LEARNING-PLAN.md` completion checklist; `ISSUES.md` with 12 entries; root `MEMORY.md` with series structure, standards status, progress and known issues.
- **Research performed:** Writers consulted official Google Search Central, IETF RFCs (1035, 7484, 3912, 7208, 7489, 6238-family email auth records), ICANN, RIPE NCC, ARIN, APNIC, Certificate Transparency, ExifTool, CIPA EXIF, IPTC, Adobe XMP, and official tool documentation for theHarvester, Amass, SpiderFoot, Maltego, Sherlock, Censys and Shodan. Web search returned HTTP 402, so direct page fetches were used where needed.
- **Validation performed:** structural validation 234/234 clean; 234/234 planned paths exist; 234/234 unique basenames; all 215 Mermaid diagrams rendered successfully with mermaid-cli 12.2.0; 234/234 tracker rows COMPLETED; all 35 labs verified to contain the 14 required sections; 10/10 plan criteria checked. About 658,000 words, 2,300 code blocks and 1,876 reference entries. Validation was local; no external validation agents were used.
- **Problems found and fixed:** a writer overwrote the shared `validate-osint.ps1` with a hardcoded file list; a uniquely named generic validator was restored and used for final validation. One out-of-domain wiki link was converted to path text during writing.
- **Known issues:** no commands or Python were executed on live services; all output is illustrative and code is `NOT_TESTED`. Several IP, reporting and tool notes fall below the 3000-word target and are recorded as DEFERRED. Tool maintenance status, API limits and time-sensitive provider features need rechecking.
- **Remaining work:** spot-check tool flags and provider features in a lab; deepen the short IP and reporting notes in a later editorial pass.

---

## 2026-11-27 — Digital Forensics gap-filling pass

- **Action:** Reviewed the completed `09-Digital-Forensics/` module against the expanded learning objectives. No existing note was overwritten or deleted. Added only topics that were absent and upgraded the lab contract.
- **Files created:** 16 notes across seven modules.
  - `Chain-of-Custody/BLAKE2-and-BLAKE3.md`.
  - `Forensics-Fundamentals/NIST-OSAC-and-INTERPOL-Guidance.md`.
  - `Evidence-Collection/Evidence-Classification.md`.
  - `Disk-Forensics/Guymager.md` and `Disk-Forensics/ewf-tools.md`.
  - `File-System-Analysis/Virtual-Disk-Formats.md`, `Swap-Space.md`, `NTFS-Secure-and-Recycle-Bin.md`, `NTFS-Data-Runs-and-Reparse-Points.md`, `Time-Machine-Artifacts.md`.
  - `Memory-Forensics/AVML-and-DumpIt.md`.
  - `Network-Forensics/Arkime.md` and `DNS-over-HTTPS-and-DNS-over-TLS.md`.
  - `Forensics-Tools/Hash-Utilities.md`, `Timeline-Utilities.md`, `Metadata-Parsers.md`.
- **Files updated:** all 60 lab notes received five missing H2 sections with category-specific text: `## Objective`, `## Prerequisites`, `## Safety Requirements`, `## Verification`, and `## Troubleshooting`. `LEARNING-PLAN.md` and `README.md` counts changed from 420 to 436 and the lab contract from 26 to 31 sections. `ISSUES.md` records the gap-filling results. Root `MEMORY.md` updated with the new totals and pass record.
- **Research performed:** Verified GNU coreutils hash utilities, Microsoft `Get-FileHash`, ExifTool, Guymager manuals, libewf manuals, AVML repository, Arkime documentation, RFC 8484 and RFC 7858, NIST OSAC, Python `hashlib` BLAKE2 parameters, BLAKE3 README, and QEMU disk image formats. DumpIt, Guymager upstream, INTERPOL and ENFSI pages could not be verified and are labelled as such in the notes.
- **Validation performed:** structural validation 436/436 clean; 436 planned paths exist; 436/436 unique basenames; all 397 Mermaid diagrams rendered with mermaid-cli 12.2.0; all 60 labs verified to contain the 31 required sections; all 436 tracker rows COMPLETED. About 1,492,000 words, 4,336 code blocks and 3,349 reference entries.
- **Known issues:** no commands were executed; all new examples are `NOT_TESTED`. Several new tool notes rely on official pages that were fetched, but a few upstream facts remain unverified and are labelled. All output is illustrative.
- **Remaining work:** spot-check new tool commands and unverified upstream facts in a lab; deepen the short Log Analysis notes and labs noted in `ISSUES.md`.

---

## 2026-11-27 — Digital Forensics series completed

- **Action:** Built the complete Digital Forensics textbook series in `09-Digital-Forensics/` for a Computer Science student. The module was empty at the start (ten pre-existing directories and a 0-byte README); no existing notes were overwritten. Research used direct official page fetches because web search returned HTTP 402.
- **Files created:** 420 substantive notes plus `LEARNING-PLAN.md`, `PROGRESS.md`, `README.md`, and `ISSUES.md`.
  - `Forensics-Fundamentals/` — 29 notes: evidence qualities, scientific method, hypothesis development, lifecycle, ethics, and 4 labs.
  - `Chain-of-Custody/` — 32 notes: identifiers, hashing, transfers, storage, audit trails, custody failures, 7 reusable templates, and 5 labs.
  - `Evidence-Collection/` — 32 notes: order of volatility, live and dead acquisition, write blockers, verification, contamination, and 6 labs.
  - `Disk-Forensics/` — 40 notes: HDD and SSD architecture, MBR, GPT, images, carving, TRIM, encryption, and 7 labs.
  - `File-System-Analysis/` — 57 notes: FAT, exFAT, NTFS, ReFS, ext2/3/4, XFS, Btrfs, HFS+, APFS, ISO 9660, UDF, network file systems, deep NTFS/ext4/APFS internals, and 7 labs.
  - `Memory-Forensics/` — 48 notes: memory architecture, artifacts, Volatility 3, and 7 labs.
  - `Network-Forensics/` — 44 notes: captures, protocol analysis, session reconstruction, tools, and 6 labs.
  - `Log-Analysis/` — 36 notes: Linux and Windows logs, Sysmon, auditd, correlation, and 6 labs.
  - `Mobile-Forensics/` — 52 notes: Android and iOS architecture, artifacts, backups, limits, and 6 labs.
  - `Forensics-Tools/` — 50 notes: disk, memory, network, log, mobile and file-analysis tool references, plus 6 comparison labs.
- **Files updated:** `PROGRESS.md` from 420 NOT_STARTED rows to 420 COMPLETED rows with validation labels; `LEARNING-PLAN.md` completion checklist; `ISSUES.md` with final findings; root `MEMORY.md` with series structure, standards status, progress and known issues.
- **Research performed:** Fetched NIST SP 800-86 (August 2006), NIST SP 800-101 Rev. 1 (May 2014) and Volatility 3 documentation directly. Writers additionally verified RFC 3227, ISO/IEC 27037, FIPS 180-4 and 202, Windows event IDs, SQLite WAL behavior, Apple Platform Security, ALEAPP/iLEAPP, hashdeep, Chainsaw, EvtxECmd, and tool maintenance status for Rekall and Andriller.
- **Validation performed:** structural validation 420/420 clean (frontmatter, key-idea callouts, references with access dates, language-tagged code fences, resolving Obsidian links, Mermaid grammar, 26-section lab order). All 378 Mermaid diagrams rendered successfully with mermaid-cli 12.2.0 (378/378, no errors). All 420 planned paths exist; 420/420 basenames unique inside the domain. About 1,420,000 words, 4,112 fenced code blocks and 3,192 reference entries. Validation was local; no external validation agents were used.
- **Problems found and fixed:** `Journaling.md` was skipped at a writer boundary and written centrally with ext4 JBD2 and NTFS `$LogFile` internals. Duplicate `Memory-Acquisition.md` basename resolved by renaming the memory note to `Memory-Acquisition-Workflow.md` and updating 10 inbound links and the tracker row. Several category-name wiki links were corrected to path text during writing.
- **Known issues:** no commands were executed on live systems or evidence; all output is illustrative and code validation is `NOT_TESTED`. Several Log Analysis notes and labs, and a few Memory and File-System notes, fall below the word target; recorded as DEFERRED. Dataset licenses and vendor tool specifics need lab verification. Some vendor pages return non-2xx to automated clients.
- **Remaining work:** spot-check tool versions, dataset licenses and evidence-integrity procedures in a lab; deepen the short Log Analysis notes and labs in a later editorial pass.

---

## 2026-11-26 — Penetration Testing series completed

- **Action:** Built the complete Penetration Testing textbook series in `08-Penetration-Testing/` for a Computer Science student. The module was empty at the start (ten pre-existing directories and a 0-byte README); no existing notes were overwritten. Research used direct official page fetches because web search returned HTTP 402.
- **Files created:** 331 substantive notes plus `LEARNING-PLAN.md`, `PROGRESS.md`, `README.md`, and `ISSUES.md`.
  - `Methodology/` — 30 notes: test types, black/white/gray box, internal and external, network/web/API/mobile/cloud/wireless/physical, red versus blue versus purple, lifecycle, pre-engagement, evidence, risk, retesting, ethics.
  - `Rules-of-Engagement/` — 27 notes: authorization, scope and exclusions, test windows, allowed and prohibited activity, third parties, cloud restrictions, DoS limits, social engineering and physical authorization, data and credential handling, emergency stop, incident handling, plus seven reusable templates.
  - `Reconnaissance/` — 28 notes: OSINT, DNS records, WHOIS, subdomains, certificate transparency, search operators, fingerprinting, cloud assets, attack surface mapping, and tool usage.
  - `Enumeration/` — 36 notes: port states, TCP and UDP, version detection, banners, SMB, NetBIOS, LDAP, SNMP, SSH, FTP, SMTP, HTTP, databases, NFS, RPC, Windows domain, Active Directory, Linux, cloud, and tools.
  - `Vulnerability-Analysis/` — 31 notes: CVE, CWE, CAPEC, CVSS v4.0, EPSS, CISA KEV, scanning, manual verification, prioritization, dependency and configuration weaknesses, and tools.
  - `Exploitation/` — 35 notes: exploit theory, memory corruption and mitigations, controlled web validation, and tools.
  - `Privilege-Escalation/` — 32 notes: Linux and Windows privilege models, misconfigurations, Active Directory, containers, detection, hardening, and tools.
  - `Post-Exploitation/` — 22 notes: access validation, environment and trust analysis, exposure assessment, evidence, impact, cleanup, and defense.
  - `Reporting/` — 33 notes: findings, severity, CVSS, impact, evidence, remediation, disclosure, and nine templates.
  - `Practice-Scenarios/` — 57 notes: 45 scenarios in 12 folders plus 12 separate solution notes.
- **Files updated:** `PROGRESS.md` from 331 NOT_STARTED rows to 331 COMPLETED rows with explicit validation labels; `LEARNING-PLAN.md` completion checklist; `ISSUES.md` with final findings; root `MEMORY.md` with series structure, verified standards, progress and known issues.
- **Research performed:** Fetched FIRST CVSS v4.0 and CISA KEV pages directly. Verified CVSS-B/BT/BE/BTE, Attack Requirements, passive and active UI, retired Scope, split system impacts, Threat group, and Supplemental metrics. Writers additionally verified FIRST TLP v2.0, AWS and Microsoft testing policies, Nmap, Juice Shop, DVWA, Greenbone, PortSwigger Academy, enum4linux-ng, PEASS-ng and Seatbelt pages.
- **Validation performed:** structural validation 331/331 clean (frontmatter, key-idea callouts, references with access dates, language-tagged code fences, resolving Obsidian links, Mermaid grammar, 24-section scenario order). All 327 Mermaid diagrams rendered successfully with mermaid-cli 12.2.0 (327/327, no errors). All 331 planned paths exist; 331/331 basenames are unique inside the domain. About 1,058,000 words, 2,900 fenced code blocks and 2,608 reference entries. Validation was local; no external validation agents were used.
- **Problems found and fixed:** six notes (five in Exploitation and `Vulnerability-Classification.md`) claimed A03:2025 Injection and one claimed A07:2025 Identification and Authentication Failures; all corrected to A05:2025 Injection and A07:2025 Authentication Failures. The Reporting `Remediation-Recommendations.md` duplicated a Vulnerability-Analysis note name; renamed to `Remediation-in-Reports.md` and 13 inbound links plus the tracker row updated. Fifteen scenario notes used `### References`; converted to `## References`. Several category-name wiki links were converted to path text.
- **Known issues:** no commands were executed on live systems; all output is illustrative and code validation is `NOT_TESTED`. Methodology notes average 1,821 words, below the word target, and some reporting templates sit just below the floor; both recorded as DEFERRED. Reference URLs were curated, and some were live-checked; CISA and NVD return HTTP 403 to automated clients.
- **Remaining work:** spot-check version-specific commands, platform licensing and reference URLs in a lab; deepen the Methodology notes and shortest templates in a later editorial pass.

---

## 2026-11-26 — Web Security series completed

- **Action:** Built the complete Web Security textbook series in `07-Web-Security/` for a Computer Science undergraduate. The module was empty at the start (seven pre-existing directories and a 0-byte README); no existing notes were overwritten. Web search returned HTTP 402, so standards were verified by fetching official OWASP pages directly.
- **Files created:** 470 substantive notes plus `LEARNING-PLAN.md`, `PROGRESS.md`, `README.md`, and `ISSUES.md`.
  - `Web-Fundamentals/` — 77 notes: Internet versus Web, client-server architecture, proxies, CDNs, DNS, the full browser request journey, HTTP versions and internals, HTTPS and TLS 1.2/1.3, certificate validation, application layers, browser rendering and storage.
  - `Common-Vulnerabilities/` — 99 notes: SQL injection variants, NoSQL, OS command, LDAP, XPath, XML, SSTI, CRLF, log injection, XSS classes and defenses, CSRF, SSRF, file and path flaws, broken authentication, access control, deserialization and parsers, and other web risks.
  - `OWASP-Top-10/` — 17 notes: all ten verified 2025 categories, the 2021-to-2025 comparison, ASVS, WSTG, Cheat Sheet Series, SAMM, and the API Security Top 10 2023 overview.
  - `Authentication-Security/` — 71 notes: password hashing, salting and peppering, session lifecycle, JWT, opaque tokens, OAuth 2.0 and OpenID Connect, passkeys, WebAuthn, TOTP and authentication testing.
  - `API-Security/` — 71 notes: REST, RPC, SOAP, gRPC, OpenAPI, object and function level authorization, the verified API Top 10 2023 categories, GraphQL, gateways, mTLS, inventory and API testing.
  - `Browser-Security/` — 63 notes: renderer processes, site isolation, Same-Origin Policy, CORS preflight and misconfiguration, CSP, storage and cookies, browser attacks, and security headers.
  - `Practical-Labs/` — 72 labs in 12 categories. Every lab has the 20 required H2 sections in exact order.
- **Files updated:** `PROGRESS.md` from 470 NOT_STARTED rows to 470 COMPLETED rows with date 2026-11-26; `LEARNING-PLAN.md` completion checklist; `ISSUES.md` with final findings; root `MEMORY.md` with series structure, verified standards, progress and known issues.
- **Research performed:** Fetched the official OWASP Top 10 project page, the 2025 release index and the 2025 Introduction, plus the OWASP API Security Top 10 page. Confirmed A01 Broken Access Control, A02 Security Misconfiguration, A03 Software Supply Chain Failures, A04 Cryptographic Failures, A05 Injection, A06 Insecure Design, A07 Authentication Failures, A08 Software or Data Integrity Failures, A09 Security Logging and Alerting Failures, A10 Mishandling of Exceptional Conditions. Confirmed SSRF was rolled into A01:2025 and that API Security Top 10 2023 is current. One writer live-checked 97 reference URLs and replaced six dead links.
- **Validation performed:** structural validation 470/470 clean (frontmatter, key-idea callouts, references with access dates, language-tagged code fences, resolving Obsidian links, Mermaid grammar, lab section order). All 490 Mermaid diagrams rendered successfully with mermaid-cli 12.2.0 (490/490, no errors). All 470 planned paths exist; 470/470 basenames are unique inside the domain. About 1,383,000 words total. Validation was local; no external validation agents were used.
- **Problems found and fixed:** four broken wiki links in `API-Security/` corrected by the writers; duplicate `Security-Headers-Lab.md` basename resolved by renaming the browser lab to `Security-Headers-Enforcement-Lab.md` and updating its title, inbound link and tracker row.
- **Known issues:** no commands were executed on live systems; all output is illustrative. Some notes carry a repeated review appendix added to reach the word floor, and a few notes sit just below the word target; both are recorded as DEFERRED. Version-sensitive framework, browser and tool behaviour needs checking on target systems. Web search was unavailable (HTTP 402) during research.
- **Remaining work:** spot-check version-specific snippets and browser policy in a lab, and vary the repeated review appendices in a later editorial pass.

---

## 2026-11-25 — Operating System Security series completed

- **Action:** Built the complete Operating System Security textbook series in `06-Operating-System-Security/` for a Computer Science undergraduate. The module was empty at the start (seven pre-existing directories and a 0-byte README); no existing notes were overwritten.
- **Files created:** 344 substantive notes plus `LEARNING-PLAN.md`, `PROGRESS.md`, `README.md`, and `ISSUES.md`.
  - `Access-Control/` — 52 notes: AAA, access-control matrix, reference monitor, DAC/MAC/RBAC/ABAC, least privilege, Linux users and file permissions, SUID/SGID/capabilities, Windows tokens/SIDs/descriptors, SELinux and AppArmor.
  - `Boot-Security/` — 42 notes: BIOS/UEFI, boot loaders, Secure Boot key hierarchy, TPM 2.0, measured and trusted boot, BitLocker, bootkits and firmware threats.
  - `Linux-Security/` — 47 notes: kernel security architecture, LSM, capabilities, namespaces, cgroups, seccomp, SELinux, AppArmor, PAM, Netfilter, audit subsystem, hardening.
  - `Memory-Protection/` — 49 notes: MMU and paging, ASLR/DEP/NX, stack and heap corruption, sanitizers, CFI, shadow stacks, CET and pointer authentication.
  - `Process-Security/` — 42 notes: process lifecycle, scheduling, credentials, namespaces and Job Objects, injection concepts, monitoring and incident-response telemetry.
  - `Windows-Security/` — 53 notes: NT architecture, executive managers, authentication stack, access tokens and integrity levels, UAC, Defender, Credential Guard, event logging and baselines.
  - `Practical-Labs/` — 59 labs in seven categories: Access Control, Boot Security, Linux Security, Memory Protection, Process Security, Windows Security, Security Auditing and Troubleshooting. Every lab has the 18 required H2 sections in exact order.
- **Files updated:** `PROGRESS.md` from 344 NOT_STARTED rows to 344 COMPLETED rows with date 2026-11-25; `ISSUES.md` with final findings; root `MEMORY.md` with series structure, progress and known issues.
- **Validation performed:** structural validation 344/344 clean (frontmatter, key-idea callouts, references with access dates, language-tagged code fences, resolving Obsidian links, Mermaid grammar, lab section order and presence). All 336 Mermaid diagrams rendered successfully with mermaid-cli 12.2.0 (336/336, no errors). All 344 basenames are unique inside the domain and all 344 planned files exist. Roughly 827,000 words total. Validation was local; no external validation agents were used.
- **Problems found and fixed:** three `[[I/O-Manager]]` links retargeted to `I-O-Manager.md`; `[[NIST SP 800-53 Rev. 5]]` and `[[MITRE ATT&CK T1059]]` converted to plain text; the concept note `ASLR-Verification-Lab.md` renamed to `ASLR-Verification.md` to remove a duplicate basename shared with a lab, with six inbound links and the plan/tracker entries updated. A tracker path typo (`I/O-Manager.md`) was corrected.
- **Known issues:** no commands were executed on live systems; all output is illustrative. The Windows chapter averages 1,537 words and labs average 2,026 words, below the aspirational depth targets; recorded as DEFERRED. Reference URLs were curated from primary sources but not individually re-fetched. No diagram was opened in a live Obsidian instance.
- **Remaining work:** spot-check version-sensitive commands and event/PCR values on target systems and deepen the shortest Windows notes and labs in a later editorial pass.

---

## 2026-11-25 — Linux and Ethical Hacking Tools series completed

- **Final validation:** all 433 Mermaid diagrams render successfully with mermaid-cli 12.2.0 (433/433, 0 failures) after fixing invalid flowchart node syntax in nine Tool-Usage-Templates notes. Structural validation 655/655 clean. `ISSUES.md` records 17 issue classes with statuses.

- **Action:** Completed and validated `05-Linux-and-Ethical-Hacking-Tools/` after earlier writing agents stopped at the provider free-usage limit. No domain was restarted; the existing 647 clean notes were preserved.
- **Files created manually:** `Reconnaissance-Tools/IP-Range-Discovery.md` plus seven `Wireless-Tools/Aircrack-ng/` notes: `Wordlist-Based-Auditing.md`, `WPA2-Security.md`, `WPA3-Limitations.md`, `Troubleshooting-Aircrack.md`, `Driver-Compatibility.md`, `Monitor-Mode-Problems.md`, `Capture-Quality.md`.
- **Files updated mechanically:** 29 Web Security Tool notes with duplicate `## Where to go next` headings; 17 Burp notes with remaining duplicate headings; `IP-Range-Discovery.md` (bold removal); `Aircrack-ng-Overview.md` (unnumbered References); targeted link, fence and Mermaid fixes in 10 notes.
- **Files created:** `ISSUES.md` with 14 issue classes and statuses; root `MEMORY.md` updated; `PROGRESS.md` updated to 655/655.
- **Validation performed:** structural validation 655/655 clean (frontmatter, callouts, references, code fences, links, Mermaid grammar, lab sections where applicable). Local quality scan produced 78 findings; representative samples confirmed all are false positives (the word "placeholder" in prose, `## References` inside template examples, SNMP OIDs matching an IPv4 regex, illustrative DHCP address). Documentation of these is in `ISSUES.md`.
- **Problems found:** seven read-only validation subagents plus the final wireless writer failed with provider free-usage limits and produced no findings; all validation was performed locally instead. One note had a numbered References heading; one had bold markup; 46 notes had duplicate adjacent headings across two passes.
- **Remaining work:** live command execution and live Mermaid rendering for this domain; version-specific command syntax should be checked on target systems.

---

## 2026-11-24/25 — Cryptography learning series completed

- **Action:** Built the complete Cryptography textbook series inside `04-Cryptography/` for a Computer Science undergraduate, with mathematical foundations first and advanced cryptographic engineering last.
- **Files created:** 440 substantive notes (438 planned plus two comparison notes added during writing) plus `LEARNING-PLAN.md`, `PROGRESS.md`, and `README.md`.
  - `Cryptography-Fundamentals/` — 58 notes: 35 concepts and 23 mathematics topics.
  - `Symmetric-Cryptography/` — 56 notes: classical ciphers, DES/3DES, AES internals, ChaCha20, modes, AEAD, and library implementations.
  - `Asymmetric-Cryptography/` — 63 notes: RSA, Diffie-Hellman, ECC, signatures, and NIST post-quantum standards.
  - `Hashing-and-MAC/` — 49 notes: hash constructions and algorithms, MACs, password hashing, and KDFs.
  - `Cryptographic-Protocols/` — 52 notes: protocol design, TLS 1.3 at message level, and other security protocols.
  - `Cryptographic-Attacks/` — 61 notes: classical, statistical, implementation, protocol, and advanced cryptanalysis.
  - `Practical-Implementations/` — 101 notes/labs across Python, C, OpenSSL, Key-Management, File-Encryption, Protocol-Implementation, Cryptanalysis-Labs, and Testing-and-Validation.
- **Files updated:** root `MEMORY.md` with series structure, standards findings, and remaining issues; `LEARNING-PLAN.md` and `README.md` with the revised note count and RFC 9846.
- **Research performed:** Primary sources included NIST FIPS 197/180-4/202/186-5/203/204/205, NIST SP 800-38A/C/D/E, 800-56B, 800-63B, 800-107, 800-22, RFCs 2104, 3748, 4086, 4231, 4493, 5116, 5280, 5869, 6070, 7748, 8017, 8032, 8439, 8446, 8447, 9106, 9325, 9580, 9700, 9846, 9954, and official Python `cryptography`, `argon2-cffi`, OpenSSL, and IACR/Crossref records. A standards update was verified directly with RFC Editor: RFC 9846 (July 2026) obsoletes RFC 8446 as the TLS 1.3 specification; RFC 9954 hybrid key exchange is Informational.
- **Code and mathematical validation:** Multiple writers executed Python against `cryptography` 50.0.0 and verified official vectors including FIPS 197 AES-128/192/256, RFC 4231 HMAC, RFC 4493 CMAC, RFC 5869 HKDF, RFC 6070 PBKDF2, RFC 7748 X25519, RFC 8032 Ed25519, RFC 8439 ChaCha20-Poly1305, RFC 9106 Argon2id, and NIST GCM cases. Toy RSA, ECC point arithmetic, ECDSA values, and AES round traces were independently recomputed. Four academic references lacking URLs were corrected with DOIs resolved through Crossref.
- **Validation results:** 440/440 notes pass structural validation: frontmatter, key-idea callouts, References with access dates, language-tagged code fences, no highlighting or bold, resolving internal links, LaTeX presence, and the 20-section lab structure where applicable. All 248 Mermaid diagrams rendered successfully with mermaid-cli 12.2.0 (248/248, 0 failures).
- **Problems found and fixed:** a PowerShell helper name collided with `Get-History` while generating PROGRESS.md (corrected); validator regex and lab-classification bugs (corrected); 30 files with bare code fences or bogus wiki links (mechanically corrected); four references without URLs (DOIs added); RFC 8446 current-spec claims corrected to RFC 9846 across 35 TLS notes.
- **Known issues:** no C code or OpenSSL CLI commands were executed (no toolchain available); most lab scripts were not run end to end; Mermaid diagrams were structurally checked before rendering; several notes are below the aspirational word-count target. Earlier networking and network-security notes still cite RFC 8446 as current and need a future maintenance pass.
- **Remaining work:** spot-check version-sensitive CLI syntax and any dead reference URLs in a browser; reconcile RFC 9846 in the earlier networking and network-security domains.

---

## 2026-11-24 — Network Security learning series completed (with agent status check)

- **Action:** Built the complete Network Security textbook series in `03-Network-Security/`, then performed a mid-task orchestration status check, recovered two stalled tasks, and finished validation.
- **Files created:** 308 substantive notes plus `LEARNING-PLAN.md`, `PROGRESS.md`, `README.md`, and `TASK_TRACKER.md`.
  - `Security-Fundamentals/` — 25 notes on objectives, CIA in networks, threat modelling, trust boundaries, zones, segmentation, zero trust, north-south/east-west traffic, NAC, monitoring, standards.
  - `Network-Attacks/` — 75 notes on reconnaissance, spoofing and poisoning, MITM, sniffing, session hijacking, SYN/UDP/ICMP floods, reflection and amplification, protocol abuse, credential attacks, and advanced threats. Every attack note includes detection and mitigation.
  - `Network-Defenses/` — 83 notes on defence architecture, firewalls (iptables, nftables, UFW, Windows Defender Firewall, Cisco ACLs, pfSense), IDS/IPS (Snort, Suricata, Zeek), secure protocols (IPsec, WireGuard, OpenVPN, DoH, DoT, SNMPv3, RPKI), monitoring, and Python automation.
  - `Wireless-Security/` — 64 notes on 802.11 architecture and bands, WEP through WPA3, the WPA2 four-way handshake, 802.1X/EAP/RADIUS, PMF, OWE, wireless attacks and defences, and seven authorized-use tools.
  - `Practical-Labs/` — 61 labs in 9 categories: Packet Analysis 11, Network Reconnaissance 6, Network Attacks 7, Firewall Configuration 8, IDS/IPS 7, Network Monitoring 6, Wireless Security 7, Python Network Security 7, Network Defense Architecture 2. All labs use the 22-section structure.
- **Files updated:** root `MEMORY.md` with the new series structure and design decisions; `03-Network-Security/TASK_TRACKER.md` with the agent ledger; `PROGRESS.md` with 308/308 completion.
- **Research performed:** Primary sources throughout — IETF RFCs (791, 793, 826, 1034/1035, 2131, 4301–4309, 4861, 5247, 6419, 7858, 8110, 8484, 2865, 3579, 3748, 5216), IEEE 802.11/802.1X/802.11w, NIST SP 800-41r1/800-94/800-207/800-153, CISA, MITRE ATT&CK, Cisco IOS, Microsoft Learn, Wireshark, Nmap, Suricata, Zeek, Scapy, hostapd/wpa_supplicant, and Wi-Fi Alliance documentation. Writers verified version-sensitive RFC details and corrected an assignment error: OWE is RFC 8110, not RFC 8134.
- **Validation results:** 308/308 notes pass frontmatter, key-idea callout, references with access dates, balanced language-tagged code fences, no highlighting, minimal bold, and resolving Obsidian links. All 61 labs have the 22 required H2 sections in the exact order. `TASK_TRACKER.md` records independent validation of output from agents that did not report completion.
- **Problems found and fixed:** One writer's regex produced 114 literal `[[\1]]` links across 21 fundamentals notes; the same agent was asked to correct them and re-verify. Two agents stalled with 6 files each missing; their tails were reassigned to completed agents rather than restarting them. Five broken links to directory names or nonexistent notes were corrected. One over-bold note was cleaned up.
- **Known issues:** No command was executed on live hardware or networks; all output is illustrative. Several packet-analysis labs reference prepared PCAP/XML assets that the learner must supply. Some notes are shorter than the nominal word target because writers prioritised required content over padding. OWE RFC citation corrected to RFC 8110.
- **Finalization (2026-11-24):** `FINAL_PROJECT_REPORT.md` generated with per-note statuses: 308 PASS, 0 NEEDS_REVISION, 0 INCOMPLETE, 0 FAIL. First Mermaid render found 18 failures out of 291; all defects and proposed corrections were recorded in report section 5 before edits, then fixed in 23 files (semicolons inside diagram text, three-participant `Note over`, invalid `Note over` in a flowchart). Re-render: 291/291 PASS. Final structural validation: 308/308 clean. `TASK_TRACKER.md` records all tasks COMPLETED.
- **Remaining work:** Spot-check version-specific CLI syntax and rolling documentation URLs in a browser. Prepare any learner-supplied PCAP/XML assets before running the packet-analysis labs.

---

## 2026-11-23 — System Security learning series completed

- **Action:** Built the complete System Security textbook series inside `02-System-Security/` for a Computer Science undergraduate with basic programming knowledge.
- **Files created:** 239 substantive Markdown notes, roughly 491,000 words total:
  - Module 1 `System-Security-Fundamentals/` — 27 notes on the hardware/firmware/OS/application/user stack, six security objectives, principles, risk terminology, threat modeling, trust boundaries, controls, policies, architecture, lifecycle, and assessment.
  - Module 2 `System-Hardening/` — 25 notes covering a repeatable hardening methodology, Linux and Windows commands and services, permissions, firewall, SSH, logging, boot security, disk encryption, backups, CIS benchmarks, and automation.
  - Module 3 `Secure-Configuration/` — 27 notes with real `sshd_config`, sudoers, PAM, sysctl, nftables/ufw, Windows Local Security Policy/Registry/Defender Firewall, nginx, Apache, and PostgreSQL examples, each with insecure and secure variants.
  - Module 4 `Patch-Management/` — 26 notes covering the full patch lifecycle, APT/DNF/RPM/dpkg/PowerShell commands, emergency patching, EOL systems, compliance, a sample patch inventory, and a sample patch status report.
  - Module 5 `Vulnerability-Management/` — 25 notes covering lifecycle, scanning modes, validation, CVE/CVSS/CWE/CPE/EPSS/KEV, risk-based prioritisation, remediation, acceptance, a sample assessment report, and automation.
  - Module 6 `Endpoint-Security/` — 30 notes covering endpoint architecture, antivirus and anti-malware, EDR/XDR, HIDS, host firewalls, application and device control, four detection methods, ransomware and rootkit defence, Windows Defender, Sysmon, and incident response.
  - Module 7 `Application-Security/` — 33 notes covering secure SDLC, requirements, design, threat modeling, secure coding, SAST/DAST/SCA/IAST, dependency and secret scanning, input/output handling, and the major vulnerability classes with vulnerable and corrected code.
  - Module 8 `Practical-Labs/` — 46 labs in 9 categories (Linux Hardening 9, Windows Hardening 8, Secure Configuration 2, Patch Management 5, Vulnerability Assessment 7, Endpoint Security 2, Application Security 6, Security Auditing 2, Automation 5). Each lab has all 20 required sections.
  - `02-System-Security/LEARNING-PLAN.md`, `PROGRESS.md`, and `README.md`.
- **Files updated:** root `MEMORY.md` with the new series structure, de-duplication decisions, and caveats. Root `LOG.md` initialized earlier in the session; this entry appended.
- **Research performed:** Primary sources used throughout: NIST SP 800-12r1, 800-30r1, 800-37r2, 800-53r5, 800-61r2, 800-63B/63-4, 800-83r1, 800-115, 800-160, 800-207 and CSF 2.0; CIS Benchmarks and CIS Controls v8; Microsoft Learn (Defender, Sysmon, WUfB, PowerShell, BitLocker, WDAC); OWASP Top 10, ASVS, WSTG, API Top 10 and Cheat Sheets; MITRE ATT&CK/CVE/CVSS/CWE; FIRST EPSS; CISA KEV; ITU/IETF RFCs; Ubuntu, RHEL, nginx, Apache, PostgreSQL, Nmap, Trivy, Lynis, and OSV official documentation. Writers fetched and verified key version-sensitive pages, replaced dead links, and corrected broken citations before delivery.
- **Validation results:** Automated structural validation: 239/239 notes pass frontmatter fields (including type and status), key-idea callout, `## References` with access dates, balanced language-tagged code fences, no highlighting, minimal bold, and resolving Obsidian links. All 239 note names are unique; no empty files. All 46 labs have the 20 required H2 sections in the exact order. Plan, README, and PROGRESS link checks pass (the four cross-domain targets exist in the networking vault). `PROGRESS.md` shows 239/239 completed.
- **Problems found and fixed:** Several `[[...]]` links to empty domain directories or non-existent notes were converted to accurate links or plain path text by writers before delivery; a validator false positive on Bash `[[ ]]` syntax and inline code was corrected in the validation script; one over-bold note was corrected by its writer.
- **Known issues:** No command was executed live and no output was captured; all command output is illustrative. Module 3 notes are dense rather than long. Three reference URLs return HTTP 403 to automated clients. The EPSS API example uses a documented legacy endpoint. All 187 Mermaid diagrams were extracted and rendered successfully with mermaid-cli 12.2.0 (187/187).
- **Remaining work:** Spot-check version-sensitive commands on your own lab images; verify the three bot-blocked reference URLs in a browser; confirm the current FIRST EPSS API endpoint before building automation.

---

## 2026-11-23 — Dedicated TLS and DTLS notes added

- **Action:** Wrote two dedicated security-protocol notes and integrated them into the Networking Fundamentals series. This followed updates to root `AGENTS.md` requiring super-detailed, longer but to-the-point, beginner-friendly explanations with intermediate-to-advanced technical deep dives.
- **Files created:**
  - `01-Networking-Fundamentals/Protocols/TLS.md` (~6900 words). Covers the problem TLS solves, the three security goals, version history from SSL 2.0 to TLS 1.3, architecture, record layer fields and key usage limits, TLS 1.2 and TLS 1.3 handshakes with sequence diagrams, HelloRetryRequest, PSK resumption and 0-RTT risks, X.509 chains and validation, key exchange and HKDF key schedule, cipher suites, extensions, alerts, a defensive catalogue of notable attacks, a hardening checklist with annotated nginx configuration, OpenSSL/curl/Wireshark inspection, common misconceptions, and references.
  - `01-Networking-Fundamentals/Protocols/DTLS.md` (~3900 words). Covers why TLS fails over datagrams, version history, real use cases, the QUIC distinction, record layer differences including epoch, explicit sequence numbers, unified header and record number encryption, cookie exchange in 1.2 and 1.3, handshake fragmentation and flights, retransmission and ACKs, anti-replay windows, AEAD limits, security considerations, Wireshark and command-line inspection, a troubleshooting table, a TLS versus DTLS comparison, and references.
- **Files updated:**
  - `01-Networking-Fundamentals/LEARNING-PLAN.md` — Module 03 expanded from 25 to 27 notes with the two new security protocols and a note explaining why they are included; module count table updated.
  - `01-Networking-Fundamentals/README.md` — security protocol section added to the Module 03 navigation list.
  - `01-Networking-Fundamentals/PROGRESS.md` — two new rows added; Module 03 count 25 to 27; series total 134 to 136, all completed.
  - Eight existing protocol notes (`TCP.md`, `TCP-vs-UDP.md`, `TCP-Three-Way-Handshake.md`, `TCP-Connection-Termination.md`, `TCP-Flow-Control.md`, `TCP-Retransmission.md`, `HTTPS.md`, `HTTP.md`) — `[[TLS]]` links restored now that the note exists; `[[DTLS]]` links added where relevant. `UDP.md` also links to both.
  - Root `MEMORY.md` — note counts, expansion rationale, and current caveats updated.
- **Research performed:** RFC 8446 (TLS 1.3), RFC 9147 (DTLS 1.3), RFC 9325 (BCP 195 secure-use recommendations), and RFC 6347 (DTLS 1.2) fetched directly from RFC Editor and used as primary sources. Version numbers, record fields, alert codes, key usage limits, cookie exchange mechanisms, and the DTLS 1.3 unified header bits were checked against those texts. TLS downgrade sentinel and CCM_8 restrictions were stated only where supported by the cited standards.
- **Validation results:** Full structural revalidation across the domain: 136/136 notes pass frontmatter, summary callout, references, no highlighting, minimal bold, balanced language-tagged code fences, word counts, and resolving Obsidian links. One stray `[[FTPS]]` link in the new TLS note was found and converted to plain text. Both new notes include multiple Mermaid diagrams with balanced blocks.
- **Known issues:** TLS and DTLS standards evolve; post-quantum hybrid key exchange and Encrypted Client Hello were described as developing areas rather than fixed recommendations. Mermaid diagrams and CLI examples were not executed or rendered in a live environment beyond syntax checking.

---

## 2026-11-23 — Networking Fundamentals series: all 134 notes written and validated

- **Action:** Completed the full Networking Fundamentals learning series across all six modules.
- **Modules completed:**
  - Module 01: Network Basics — 20 notes.
  - Module 02: Network Models — 14 notes.
  - Module 03: Protocols — 25 notes (8 transport, 12 application, 5 network/supporting).
  - Module 04: Addressing and Routing — 27 notes.
  - Module 05: Network Services — 13 notes.
  - Module 06: Practical Labs — 35 notes (14 Wireshark, 11 Packet Tracer, 10 Network Exercises).
- **Files created:** 134 substantive Markdown notes in `01-Networking-Fundamentals/`, distributed across the six module directories and three lab subdirectories. No placeholder or empty notes.
- **Files updated:**
  - `01-Networking-Fundamentals/PROGRESS.md` — all 134 topics marked `COMPLETED` with research and validation complete; summary shows 134/134.
  - `01-Networking-Fundamentals/LEARNING-PLAN.md` — cross-domain table converted from broken wiki links to accurate domain identifiers; two dead reference URLs replaced.
  - `01-Networking-Fundamentals/README.md` — dead ISO reference URL replaced with the verified ITU-T X.200 link.
  - Several notes across modules — unresolved `[[TLS]]`, cross-domain-directory, and malformed `[[RFC 2132]]` links converted to plain text or accurate references; a redundant TLS parenthetical in `TCP.md` cleaned up.
  - `MEMORY.md` (root) — progress status and known issues updated.
- **Research performed:** Primary-source citations used throughout, including RFC Editor documents (RFC 791, 793, 768, 826, 792, 1122, 1918, 2328, 4271, 4861, 5905, 9110, 9051 and others), ITU-T X.200, IANA registries, IEEE 802 standards, Cisco IOS documentation, Wireshark documentation, and man-pages. Writers verified version-sensitive RFCs and port assignments directly; several incorrect citations were caught and replaced before completion (wrong ISO standard page, a 404 Cisco OSI article, a wrong NTP RFC citation, and numeric-ID IEEE links pointing to unrelated standards).
- **Validation results:**
  - Automated structural check on all 134 notes: 134/134 pass frontmatter fields, summary callout, `## References` section, no `==highlighting==`, minimal bold, balanced language-tagged code fences, word-count threshold, and resolving Obsidian links.
  - All 35 lab files contain the eight required sections in order; all 10 exercise files contain Questions and a separate Solutions section.
  - Mermaid blocks checked for balanced `subgraph`/`end`; the routing module's 12 diagrams were additionally rendered successfully with mermaid-cli 12.2.0.
  - All `[[...]]` targets resolve to notes that exist or are intentionally planned in `LEARNING-PLAN.md`.
  - Subnetting, CIDR, VLSM, and host-count arithmetic was recomputed programmatically by the writers; several faulty worked examples were corrected before delivery.
- **Known issues:** Mermaid diagrams were not opened in a live Obsidian instance outside the routing module. Vendor CLI examples were not executed on live hardware or in Packet Tracer; output formatting can vary by version. No dedicated TLS note exists, so TLS is covered within HTTPS, SSH, and related notes rather than as a standalone topic.

---

## 2026-11-23 — Networking Fundamentals series: planning and setup

- **Action:** Initial inspection of the vault and creation of the learning-series plan and tracking records for `01-Networking-Fundamentals/`.
- **Inspection performed:**
  - Read root `AGENTS.md`, `MEMORY.md`, `LOG.md`, and `01-Networking-Fundamentals/README.md`.
  - Listed the complete vault tree. Confirmed all required directories already existed, including `Network-Basics/`, `Network-Models/`, `Protocols/`, `Addressing-and-Routing/`, `Network-Services/`, and `Practical-Labs/` with its `Wireshark/`, `Packet-Tracer/`, and `Network-Exercises/` subdirectories.
  - Confirmed every Markdown file in the vault was 0 bytes. No existing useful content was found, and no duplicate notes existed.
- **Files created:**
  - `01-Networking-Fundamentals/LEARNING-PLAN.md` — learning objectives, prerequisites, module sequence, Mermaid dependency maps, note creation checklist, lab sequence, cross-domain connections, and completion criteria.
  - `01-Networking-Fundamentals/PROGRESS.md` — status tracker for all 134 planned notes plus project records and a summary table.
  - `01-Networking-Fundamentals/README.md` — full navigation index for all six modules and project records.
  - `MEMORY.md` (root) — initialized with vault state, architecture decisions, documentation conventions, and known issues.
  - `LOG.md` (root) — initialized with this entry.
- **Research performed:** Technical topic inventory and dependency analysis for the six-module sequence. Verified the module structure against the task requirements before writing. Confirmed that ARP, ICMP, IGMP, and IPv6 Neighbor Discovery do not use TCP/UDP ports and adjusted the plan accordingly.
- **Validation results:** Plan reviewed for missing prerequisites (binary arithmetic added) and duplicate content (ARP primary note assigned to `Protocols/`, link planned from `Addressing-and-Routing/`). Dependency map checked against the module order.
- **Known issues:** Note authoring was delegated to parallel writers and was still in progress at the time of this entry. Individual notes have not yet been validated. This entry does not claim that any note has been completed.
