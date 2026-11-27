---
title: References and Resources Learning Plan
aliases:
  - References Learning Plan
tags:
  - references
  - learning-plan
type: index
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# References and Resources Learning Plan

This plan builds a curated reference library in `15-References-and-Resources/`. The library supports every other module in the vault. It is not a bookmark list. Each resource note explains what the resource provides, how to use it, and which vault modules it supports.

> [!info]+ Key idea
>
> A good reference library separates verified facts from assumptions. Record the official source, version, access model, and verification date. Mark anything unchecked as `UNVERIFIED`.

> [!warning]+ Quality rule
>
> Do not invent books, courses, papers, URLs, DOI values, or publication dates. Do not provide pirated books or papers. Do not copy copyrighted material. Respect API rate limits and service terms.

---

## 1. Learning Objectives

After using this library, the reader can:

1. Find authoritative documentation for a security topic.
2. Choose a book or course that matches a learning goal.
3. Use cheat sheets during authorized practical work.
4. Find and interpret RFCs with correct status information.
5. Locate peer-reviewed research and distinguish it from preprints.
6. Evaluate a source critically.
7. Map a resource to the vault module it supports.
8. Automate metadata lookup and link checking.

---

## 2. Folder Structure

Total planned notes: **280** plus four tracker files.

| Folder | Notes | Purpose |
|---|---:|---|
| `Books/` | 37 | Curated books and study guides |
| `Cheat-Sheets/` | 82 | Practical command and concept references plus safe scripts |
| `Courses/` | 25 | Free and paid courses with learning guides |
| `Documentation/` | 52 | Official documentation indexes, RFC library, automation |
| `Research-Papers/` | 25 | Paper summaries, research templates, metadata scripts |
| `Useful-Links/` | 31 | Curated organizations, advisories, threat intel, datasets |
| `Websites/` | 25 | Technical website directory and reviews |
| Root | 3 | Master index, module mapping, quality framework |

---

## 3. Resource Workflow

```mermaid
flowchart TD
  A["Identify a resource need"] --> B["Find an official or reputable source"]
  B --> C["Verify URL and metadata"]
  C --> D{"Verified"}
  D -->|No| E["Mark UNVERIFIED or REVIEW_REQUIRED"]
  D -->|Yes| F["Write a resource note"]
  F --> G["Map to vault modules"]
  G --> H["Record verification date"]
  H --> I["Add to category index"]
```

---

## 4. Resource Quality Framework

Use these status values:

- `ACTIVE` — verified reachable and currently maintained.
- `MAINTAINED` — verified and actively updated.
- `OUTDATED` — still reachable but superseded.
- `ARCHIVED` — preserved but no longer updated.
- `BROKEN` — URL failed verification.
- `UNVERIFIED` — not checked.
- `REVIEW_REQUIRED` — needs human judgment.

Evaluate authority, accuracy, relevance, technical depth, currency, transparency, and reproducibility. Distinguish primary sources, secondary sources, tertiary sources, peer-reviewed work, preprints, vendor documentation, community tutorials, and personal opinions.

---

## 5. Book Workflow

```mermaid
flowchart TD
  A["Learning goal"] --> B["Choose book category"]
  B --> C["Check publisher page"]
  C --> D["Record edition, year, ISBN"]
  D --> E["Assess prerequisites and depth"]
  E --> F["Write resource note"]
  F --> G["Link to vault modules"]
```

For each book record title, author, publisher, edition, year, ISBN when available, official publisher page, difficulty, prerequisites, topics, technical depth, exercises, languages, relevant modules, strengths, limitations, and reading order. Never invent metadata. Prefer official publisher pages.

---

## 6. Cheat Sheet Workflow

Cheat sheets support practical work. Each must include topic, purpose, prerequisites, commands, syntax, parameters, examples, output format, common errors, troubleshooting, security considerations, and official references. Explain every command. Use tables for command summaries. Use code blocks with language identifiers. Scripts must use synthetic data and authorized local labs only.

---

## 7. Course Workflow

Record course name, provider, official URL, difficulty, prerequisites, topics, labs, languages, duration when available, price or access model, certificate availability, verification date, related modules, and learning order. Clearly distinguish free, paid, subscription, and audit-only access. Do not invent duration or price. State `not verified` when unknown.

---

## 8. Documentation and RFC Workflow

```mermaid
flowchart TD
  A["Official documentation source"] --> B["Identify main sections"]
  B --> C["Find practical starting pages"]
  C --> D["Record version and audience"]
  D --> E["Link to vault modules"]
  E --> F["Verify on a later date"]
```

For RFCs record number, title, publication date, status, obsoletes/updates relationships, official RFC Editor URL, technical purpose, and relevant modules. Never assume an old RFC is current. Distinguish Proposed Standard, Internet Standard, Informational, Experimental, and Historic.

---

## 9. Research Workflow

Prioritize IEEE Xplore, ACM Digital Library, SpringerLink, ScienceDirect, USENIX, NDSS, ACM CCS, IEEE S&P, USENIX Security, RAID, arXiv, OpenAlex, Crossref, Semantic Scholar, and Google Scholar. Distinguish peer-reviewed publications from preprints. Never invent DOIs. Prefer open-access versions from official repositories. Summaries must be original writing with clear separation between author claims and own analysis.

---

## 10. Technical Guides

This module contains practical scripts. Place them in the folder where they are used.

- `Documentation/`: RFC metadata parser, documentation index generator, URL availability checker, duplicate-link detector.
- `Research-Papers/`: DOI lookup, BibTeX parsing, CSV inventory, JSON metadata storage.
- `Useful-Links/`: URL checker, broken-link report, metadata validator.
- `Cheat-Sheets/`: safe local-lab scripts for scanning, log parsing, hashing, inventory, header checks, DNS lookup, and CSV reports.

Every substantial script must state purpose, prerequisites, dependencies, installation, complete code, explanation, execution, output format, error handling, security considerations, API limits, limitations, and testing method. Use environment variables for keys. Do not claim execution without evidence.

---

## 11. Vault Module Mapping

The `00-Master-Resource-Index.md` and `Resource-to-Module-Mapping.md` connect resources to real vault folders. Use actual folder names. Do not link to modules that do not exist.

---

## 12. Completion Criteria

- [x] All seven folders have a working index.
- [x] Major resources have detailed notes.
- [x] Resource status and verification dates are recorded.
- [x] RFC numbers and status are verified.
- [x] Research metadata is not invented.
- [x] Technical guides and scripts are present.
- [x] Internal links resolve.
- [x] Master index and module mapping exist.
- [x] PROGRESS.md and root records are updated.

---

## 13. References

- [RFC Editor](https://www.rfc-editor.org/) — IETF. Accessed 2026-11-27.
- [NIST](https://www.nist.gov/) — NIST. Accessed 2026-11-27.
- [OWASP](https://owasp.org/) — OWASP. Accessed 2026-11-27.
- [Crossref](https://www.crossref.org/) — Crossref. Accessed 2026-11-27.
- [OpenAlex](https://openalex.org/) — OurResearch. Accessed 2026-11-27.
