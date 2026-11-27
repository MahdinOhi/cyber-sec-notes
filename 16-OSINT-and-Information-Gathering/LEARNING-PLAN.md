---
title: OSINT and Information Gathering Learning Plan
aliases:
  - OSINT Learning Plan
tags:
  - osint
  - learning-plan
type: index
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# OSINT and Information Gathering Learning Plan

This plan builds a beginner-to-intermediate OSINT textbook in `16-OSINT-and-Information-Gathering/`. It starts with investigative principles and ends with professional reporting and operational security.

> [!info]+ Key idea
>
> Open-Source Intelligence (OSINT) is intelligence produced from publicly available information. Collection is only one step. The researcher must verify sources, correlate facts, assess confidence, and document uncertainty.

> [!warning]+ Boundaries
>
> Use public, synthetic, owned, or explicitly authorized material. Do not harass, stalk, doxx, or impersonate people. Do not collect private information, credentials, or access accounts without authorization. Respect rate limits, robots.txt, and service terms.

> [!note]+ Initial state
>
> The target directory did not exist when this work began. It was created from the supplied structure. See [[ISSUES]] for the record.

---

## 1. Learning Objectives

After this series, the reader can:

1. Explain the OSINT lifecycle and define intelligence requirements.
2. Construct Google search queries with basic and advanced operators.
3. Compare search engines and archived content.
4. Investigate domains through registration data, DNS, certificates, and web archives.
5. Interpret IP ownership, ASN data, geolocation, and reputation indicators.
6. Analyze public social media, email, and username information within ethical limits.
7. Extract and verify image metadata.
8. Use common OSINT tools and interpret their output.
9. Write an OSINT report with source records, confidence levels, and limitations.
10. Apply operational security and privacy protection during research.

---

## 2. Prerequisites

- Basic programming in Python.
- Basic networking: DNS, IP, TCP, TLS.
- Basic cybersecurity concepts.
- Familiarity with the command line.

Related vault modules: `01-Networking-Fundamentals/`, `03-Network-Security/`, `05-Linux-and-Ethical-Hacking-Tools/`, `08-Penetration-Testing/`, `09-Digital-Forensics/`, `12-Security-Standards-and-Frameworks/`. Use path text for cross-module links. Do not duplicate their explanations.

---

## 3. Complete Roadmap

```mermaid
flowchart TD
  A["OSINT Fundamentals"] --> B["Google Dorking"]
  B --> C["Search Engine OSINT"]
  C --> D["Domain and Website OSINT"]
  C --> E["IP and Network OSINT"]
  D --> F["Social Media OSINT"]
  E --> F
  F --> G["Email and Username OSINT"]
  F --> H["Image and Metadata OSINT"]
  D --> I["OSINT Tools"]
  E --> I
  G --> I
  H --> I
  I --> J["Reporting and Operational Security"]
```

---

## 4. Topic Dependencies

```mermaid
flowchart TD
  REQ["Intelligence Requirements"] --> PLAN["Collection Planning"]
  PLAN --> SRC["Public Source Collection"]
  SRC --> VER["Source Verification"]
  VER --> CORR["Data Correlation"]
  CORR --> CONF["Confidence Assessment"]
  CONF --> REPORT["Reporting"]
  OPSEC["Operational Security"] --> PLAN
  OPSEC --> SRC
  ETHICS["Legal and Ethical Boundaries"] --> SRC
```

---

## 5. OSINT Lifecycle

```mermaid
flowchart TD
  A["Define research question"] --> B["Plan collection"]
  B --> C["Collect from public sources"]
  C --> D["Record source and timestamp"]
  D --> E["Verify source reliability"]
  E --> F["Correlate with other sources"]
  F --> G["Assess confidence"]
  G --> H["Write findings and limitations"]
  H --> I["Archive evidence"]
```

---

## 6. Collection Workflow

```mermaid
flowchart TD
  A["Passive collection"] --> B["Search engines and archives"]
  B --> C["Domain and DNS records"]
  C --> D{"More detail needed"}
  D -->|Yes| E["Authorized direct interaction"]
  D -->|No| F["Verification"]
  E --> F
  F --> G["Corroboration"]
```

Passive collection leaves little or no direct trace on a target. Direct interaction can reveal that an investigator is looking. Use it only inside scope.

---

## 7. Source Verification

```mermaid
flowchart TD
  A["Source claim"] --> B["Identify original source"]
  B --> C["Check publication date"]
  C --> D["Check author and reputation"]
  D --> E["Find independent corroboration"]
  E --> F{"Agreement"}
  F -->|Yes| G["Corroborated finding"]
  F -->|No| H["Record conflict and uncertainty"]
```

---

## 8. Domain Investigation

```mermaid
flowchart TD
  A["Domain name"] --> B["Registration and RDAP"]
  B --> C["DNS records"]
  C --> D["Subdomain discovery"]
  D --> E["Certificate Transparency"]
  E --> F["Certificate inspection"]
  F --> G["Web archive and site metadata"]
  G --> H["Correlated domain profile"]
```

---

## 9. DNS Resolution

```mermaid
flowchart TD
  A["Application requests name"] --> B["Stub resolver"]
  B --> C["Recursive resolver"]
  C --> D["Root servers"]
  D --> E["Top-level domain servers"]
  E --> F["Authoritative name servers"]
  F --> G["A, AAAA, MX, TXT, or CNAME answer"]
```

---

## 10. Certificate Transparency

```mermaid
flowchart TD
  A["CA issues certificate"] --> B["Submit to CT log"]
  B --> C["Log returns signed certificate timestamp"]
  C --> D["Certificate included in log"]
  D --> E["Monitors query log"]
  E --> F["Investigator finds certificate for domain"]
```

CT logs show certificates issued for a domain. They do not prove that a host is currently live.

---

## 11. Public IP Intelligence

```mermaid
flowchart TD
  A["IP address"] --> B["Regional Internet Registry"]
  B --> C["ASN and prefix"]
  C --> D["Reverse DNS and passive DNS"]
  D --> E["Geolocation providers"]
  E --> F["Reputation sources"]
  F --> G["Correlated assessment with limits"]
```

A reputation flag is an indicator. It is not proof of malicious activity. Geolocation is approximate and often wrong at city level.

---

## 12. Image Verification

```mermaid
flowchart TD
  A["Image file"] --> B["Extract EXIF, IPTC, XMP"]
  B --> C["Check GPS and timestamps"]
  C --> D["Reverse image search"]
  D --> E["Compare with known sources"]
  E --> F["Assess authenticity and limits"]
```

Metadata can be absent, stripped, altered, or forged. Treat it as a lead, not proof.

---

## 13. Evidence Correlation and Reporting

```mermaid
flowchart TD
  A["Observation one"] --> C["Correlation table"]
  B["Observation two"] --> C
  C --> D["Corroborated findings"]
  D --> E["Confidence rating"]
  E --> F["Report with limitations"]
```

---

## 14. Module Structure and Counts

Total planned notes: **234** plus this plan, `PROGRESS.md`, `ISSUES.md`, and `README.md`. `PROGRESS.md` is authoritative.

| Module | Directory | Notes | Focus |
|---|---|---:|---|
| 1 | `01-OSINT-Fundamentals/` | 27 | Principles, lifecycle, ethics, OPSEC |
| 2 | `02-Google-Dorking/` | 28 | Basic and advanced operators, search mechanics |
| 3 | `03-Search-Engine-OSINT/` | 21 | Search engines, archives, verification |
| 4 | `04-Domain-and-Website-OSINT/` | 32 | WHOIS, RDAP, DNS, TLS, CT, web metadata |
| 5 | `05-IP-and-Network-OSINT/` | 27 | IPs, ASN, BGP, geolocation, reputation |
| 6 | `06-Social-Media-OSINT/` | 18 | Public profiles, posts, verification, ethics |
| 7 | `07-Email-and-Username-OSINT/` | 17 | Email structure, SPF/DKIM/DMARC, usernames |
| 8 | `08-Image-and-Metadata-OSINT/` | 24 | EXIF, IPTC, XMP, reverse search, verification |
| 9 | `09-OSINT-Tools/` | 17 | Tool reference and maintenance status |
| 10 | `10-Reporting-and-Operational-Security/` | 23 | Reporting, confidence, OPSEC, template |

Each module has a `Labs/` directory. There are 35 practical labs in total.

---

## 15. Recommended Learning Sequence

1. Module 1, then its three labs.
2. Module 2, then its four labs.
3. Module 3 and Module 4, then their labs.
4. Module 5, then its labs.
5. Modules 6, 7 and 8, then their labs.
6. Module 9, then its labs.
7. Module 10 and its final report lab.

Do not skip the verification and ethics notes. They apply to every later module.

---

## 16. Required Tools and Environments

| Area | Tools |
|---|---|
| Search | Google, Bing, DuckDuckGo, Internet Archive |
| Domain and DNS | `whois`, `dig`, `nslookup`, `host`, `curl`, `openssl`, crt.sh |
| Network | Regional Internet Registries, BGPtools, AbuseIPDB, VirusTotal, GreyNoise |
| Images | ExifTool, Google Lens, Bing Visual Search, TinEye, OpenStreetMap, Python Pillow |
| Automation | Python 3.11+, `requests`, `dnspython`, `Pillow` |
| OSINT tools | theHarvester, Amass, SpiderFoot, Maltego, Recon-ng, Sherlock, Shodan, Censys |

Use a dedicated browser profile or container for research. Keep research accounts separate from personal accounts.

---

## 17. Lab Requirements

Every lab must contain these 14 sections in order:

1. `## Objective`
2. `## Difficulty`
3. `## Prerequisites`
4. `## Required Tools`
5. `## Environment Setup`
6. `## Scope and Authorization`
7. `## Procedure`
8. `## Commands and Code`
9. `## Expected Output`
10. `## Interpretation`
11. `## Limitations`
12. `## Cleanup`
13. `## Review Questions`
14. `## References`

Use public, synthetic, owned, or authorized targets only. Record source URLs and timestamps. Do not target private individuals.

---

## 18. Writing Conventions

- Short direct sentences, active voice, one idea per sentence.
- Explain abbreviations at first use.
- YAML frontmatter with `title`, `aliases`, `tags`, `type`, `status`, `created`, `updated`.
- One H1 and a `> [!info]+ Key idea` callout followed by `>`.
- No `==highlighting==`. Minimal bold.
- Language identifiers on every code block, with explanation.
- `## References` with `Accessed 2026-11-27`.
- Mermaid node IDs with quoted labels and no semicolons.
- Separate observed facts, source claims, corroborated findings, assessments, and assumptions.

---

## 19. Completion Criteria

- [x] All 234 notes exist with non-empty content.
- [x] All ten modules have substantial notes.
- [x] Google Dorking covers basic and advanced operators.
- [x] Verification, correlation, and confidence are explained.
- [x] Domain, IP, social, email and image OSINT are covered.
- [x] Python examples and 35 labs are present.
- [x] Diagrams are valid.
- [x] Internal links resolve or are documented.
- [x] Privacy and authorization guidance appears in practical notes.
- [x] PROGRESS.md and root records are updated.

---

## 20. Final Assessment

1. Define a research question and collection plan.
2. Build a multi-operator Google query and interpret results.
3. Investigate an authorized domain with DNS and certificate data.
4. Assess IP ownership and explain geolocation uncertainty.
5. Verify a public claim with two independent sources.
6. Extract image metadata and explain why it may be missing.
7. Use one OSINT tool and critique its output.
8. Write a report with confidence levels and limitations.

---

## 21. References

- [Google Search Central documentation](https://developers.google.com/search/docs) — Google. Accessed 2026-11-27.
- [RFC 1035 — Domain names](https://www.rfc-editor.org/rfc/rfc1035) — IETF. Accessed 2026-11-27.
- [RFC 7484 — RDAP](https://www.rfc-editor.org/rfc/rfc7484) — IETF. Accessed 2026-11-27.
- [ICANN](https://www.icann.org/) — ICANN. Accessed 2026-11-27.
- [RIPE NCC](https://www.ripe.net/) — RIPE NCC. Accessed 2026-11-27.
- [Certificate Transparency](https://certificate.transparency.dev/) — CT project. Accessed 2026-11-27.
- [ExifTool](https://exiftool.org/) — Phil Harvey. Accessed 2026-11-27.
