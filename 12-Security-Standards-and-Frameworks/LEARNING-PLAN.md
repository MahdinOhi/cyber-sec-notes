---
title: Security Standards and Frameworks Learning Plan
aliases:
  - Standards and Frameworks Roadmap
tags:
  - security-standards
  - learning-plan
type: index
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Security Standards and Frameworks Learning Plan

This plan builds a beginner-to-advanced textbook on the standards, frameworks, and compliance systems used in security work. It explains why each framework exists, how it is structured, how organizations implement it, how auditors evaluate it, and how teams automate checks.

> [!info]+ Key idea
>
> A framework organizes security work. A standard states requirements. A control is a specific safeguard. Compliance means meeting defined requirements. Security is a broader outcome. Compliance does not guarantee security.

> [!important]+ Verified versions
>
> Verified from official sources on 2026-11-27: CIS Controls v8.1; MITRE ATT&CK v20.1 (released 2026-10-13); NIST Cybersecurity Framework 2.0; PCI DSS v4.0.1; OWASP Top 10 2025; OWASP API Security Top 10 2023. ISO and AICPA official pages blocked automated fetches. Their version claims are marked for manual verification in `ISSUES.md`.

---

## 1. Learning Objectives

After this module, the reader can:

1. Explain the purpose and architecture of each major framework.
2. Implement controls in Linux, Windows, cloud, and application environments.
3. Build risk registers, control matrices, and evidence records.
4. Map requirements between frameworks without claiming false equivalence.
5. Automate security and compliance checks with Python, Bash, and PowerShell.
6. Write audit-ready evidence and findings.
7. Explain what compliance does and does not prove.

---

## 2. Prerequisites

- Basic networking, operating systems, and programming.
- Familiarity with `01-Networking-Fundamentals/`, `02-System-Security/`, `03-Network-Security/`, `04-Cryptography/`, `05-Linux-and-Ethical-Hacking-Tools/`, `06-Operating-System-Security/`, `07-Web-Security/`, `08-Penetration-Testing/`, `09-Digital-Forensics/`, `10-Malware-Analysis/`, and `11-Identity-and-Access-Management/`.

Use path text for cross-module references. Do not duplicate their full explanations.

---

## 3. Learning Roadmap

```mermaid
flowchart TD
  A["CIS Controls"] --> B["ISO/IEC 27001"]
  A --> C["MITRE ATT&CK"]
  B --> D["NIST"]
  C --> D
  D --> E["OWASP"]
  E --> F["PCI DSS"]
  F --> G["Security Compliance"]
  G --> H["SOC 2"]
  G --> I["Cross-Framework Mapping"]
  H --> I
```

---

## 4. Topic Dependencies

```mermaid
flowchart TD
  CTRL["Control Concepts"] --> CIS["CIS Controls"]
  CTRL --> ISO["ISO 27001"]
  CTRL --> NIST["NIST SP 800-53"]
  RISK["Risk Management"] --> ISO
  RISK --> NIST
  RISK --> COMPLIANCE["Security Compliance"]
  THREAT["Adversary Behavior"] --> ATTACK["MITRE ATT&CK"]
  APP["Application Security"] --> OWASP
  PAY["Payment Security"] --> PCI
  CIS --> MAP["Cross-Framework Mapping"]
  ISO --> MAP
  ATTACK --> MAP
  NIST --> MAP
  OWASP --> MAP
  PCI --> MAP
  COMPLIANCE --> MAP
  MAP --> SOC["SOC 2"]
```

---

## 5. Categories and Counts

Total planned notes: **339** plus four tracker files. `PROGRESS.md` is authoritative.

| Category | Directory | Notes |
|---|---|---:|
| CIS Controls | `CIS-Controls/` | 39 |
| ISO/IEC 27001 | `ISO-27001/` | 44 |
| MITRE ATT&CK | `MITRE-ATT-CK/` | 40 |
| NIST | `NIST/` | 44 |
| OWASP | `OWASP/` | 47 |
| PCI DSS | `PCI-DSS/` | 40 |
| Security Compliance | `Security-Compliance/` | 53 |
| SOC 2 | `SOC2/` | 32 |

---

## 6. Module Descriptions

### 6.1 CIS Controls
Control fundamentals, v8.1 architecture, Safeguards, Implementation Groups, all 18 Controls, CIS Benchmarks, Level 1 and Level 2 recommendations, hardening, configuration drift, and 5 labs.

### 6.2 ISO/IEC 27001
ISO and IEC, ISMS, CIA, clauses 4–10, Annex A themes, risk assessment and treatment, Statement of Applicability, policies, evidence, internal audit, certification, and 5 labs. Requirements are explained in original words. Copyrighted text is not reproduced.

### 6.3 MITRE ATT&CK
Tactics, techniques, sub-techniques, procedures, matrices, identifiers, data components, STIX/TAXII, all 15 official Enterprise tactics in ATT&CK v20.1, detection engineering, Sigma rules, Navigator, STIX parsing with Python, coverage reports, limitations, and 4 labs. ATT&CK v20.1 is the verified current release.

### 6.4 NIST
NIST role, publication types, CSF 2.0 functions (Govern, Identify, Protect, Detect, Respond, Recover), Profiles and Tiers, RMF steps, SP 800-53 families and baselines, SP 800-53A, SP 800-30/37/61/63/86/115/137/171/207/218, FIPS 199/200, gap assessments, control matrices, and 4 labs.

### 6.5 OWASP
OWASP mission, secure development lifecycle, Top 10 2025 categories, 2021-to-2025 comparison, API Security Top 10 2023, ASVS, WSTG, Cheat Sheet Series, SAMM, Dependency-Check, ZAP, Juice Shop, WebGoat, Threat Dragon, MASVS, secure code examples, and 4 labs.

### 6.6 PCI DSS
Payment ecosystem, cardholder data, PCI SSC, v4.0.1 architecture, scope, requirements 1–12, testing procedures, CDE, segmentation, TLS and key management, logging, vulnerability management, SAQ/ROC/AOC, QSA and ASV, and 4 labs. Use synthetic data only.

### 6.7 Security Compliance
Governance, risk, legal and contractual requirements, policy templates, risk registers, audit evidence, continuous monitoring, a fictional organization case study, 15 cross-framework mapping notes, and 4 labs.

### 6.8 SOC 2
AICPA, SOC 1/2/3, Trust Services Criteria, Common Criteria, five categories, Type I and Type II, readiness, scope, system description, control design, evidence, examination, limitations, and 4 labs.

---

## 7. Required Diagrams

Create and explain diagrams for: CIS Controls architecture and implementation workflow; ISO 27001 ISMS, risk treatment and audit lifecycle; ATT&CK architecture and detection workflow; NIST CSF, RMF and control assessment; OWASP secure development lifecycle and web application architecture; PCI DSS CDE and segmentation; security compliance lifecycle, risk lifecycle and evidence lifecycle; SOC 2 examination; and cross-framework mapping.

Use flowcharts for workflows, sequence diagrams for processes, state diagrams for lifecycles, and architecture diagrams for structures. Explain each diagram in the surrounding text.

---

## 8. Practical Code Requirements

Use Python as the primary automation language, with Bash and PowerShell where appropriate. Use JSON, YAML, CSV and Markdown for structured data.

Cover: asset and software inventory; control status checks; evidence collectors; policy metadata validation; risk register analysis; framework mapping parsers; Linux and Windows configuration checks; TLS and password policy checks; file permission and audit logging checks; patch and vulnerability report parsing; ATT&CK STIX parsing and coverage reports; dependency scanning; security header checking; ZAP report parsing.

Every substantial code example must state purpose, dependencies, installation, complete code, explanation, execution, expected output format, error handling, security considerations, limitations, and a testing method. Never hardcode secrets. Use synthetic data. Do not claim execution without evidence.

---

## 9. Labs

Each category contains a `Labs/` folder. Every lab must include: lab title, objective, difficulty, estimated duration, required knowledge, prerequisites, environment setup, tools, dataset or sample configuration, step-by-step procedure, commands and code, expected results, explanation, verification, troubleshooting, security considerations, cleanup, review questions, and references.

Use local virtual machines, containers, synthetic datasets, and intentionally vulnerable applications. Never test systems without authorization.

---

## 10. Cross-Framework Mapping

Mapping is mandatory. `Security-Compliance/Cross-Framework-Mapping/` contains 15 notes and a master matrix. Cover CIS↔NIST CSF, CIS↔ISO 27001, CIS↔SP 800-53, ISO↔CSF, ISO↔SOC 2, CSF↔SOC 2, SP 800-53↔ISO, ASVS↔ISO, ASVS↔SP 800-53, PCI↔ISO, PCI↔SP 800-53, ATT&CK↔CSF, and ATT&CK↔CIS.

For each mapping explain why it is useful, which areas overlap, which requirements differ, which have no equivalent, how to interpret partial mappings, how to maintain the mapping, and how to avoid false equivalence. Label analytical interpretations clearly. Cite official mapping sources where one exists.

---

## 11. Writing Conventions

- Short direct sentences, active voice, one idea per sentence.
- Explain every acronym and technical term at first use.
- YAML frontmatter with title, module, category, difficulty, tags, status, created, updated, and sources where useful.
- One H1. Logical H2/H3. Callouts only when useful.
- No `==highlighting==`. Minimal bold.
- Language identifiers on every code block, with explanation.
- `## References` with official source URLs and `Accessed 2026-11-27`.
- Mermaid node IDs with quoted labels and no semicolons.
- Do not reproduce copyrighted standard text. Explain in original words.
- Distinguish mandatory requirements from implementation guidance.

---

## 12. Completion Criteria

- [x] All 339 notes exist with non-empty content.
- [x] Verified versions are recorded for every framework.
- [x] All major controls and requirements are covered.
- [x] Practical scripts and labs are present.
- [x] Cross-framework mapping matrix is complete.
- [x] Diagrams are valid.
- [x] Internal links resolve or are documented.
- [x] Copyright limits and version uncertainty are documented.
- [x] PROGRESS.md and root records are updated.

---

## 13. References

- [CIS Controls](https://www.cisecurity.org/controls) — Center for Internet Security. Accessed 2026-11-27.
- [CIS Controls v8.1](https://www.cisecurity.org/controls/v8-1) — CIS. Accessed 2026-11-27.
- [MITRE ATT&CK Version History](https://attack.mitre.org/resources/versions/) — MITRE. Accessed 2026-11-27.
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) — NIST. Accessed 2026-11-27.
- [PCI SSC Document Library](https://www.pcisecuritystandards.org/document_library/) — PCI SSC. Accessed 2026-11-27.
- [OWASP](https://owasp.org/) — OWASP Foundation. Accessed 2026-11-27.
- [ISO](https://www.iso.org/) — ISO. Automated fetch returned HTTP 403. Manual verification required.
- [AICPA CIMA](https://www.aicpa-cima.com/) — AICPA CIMA. Manual verification required.
