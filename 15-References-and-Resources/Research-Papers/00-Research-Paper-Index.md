---
title: Research Paper Library Index
module: References and Resources
category: Research Papers
resource_type: index
difficulty: Beginner
status: ACTIVE
last_verified: 2026-11-27
tags:
  - research-papers
  - index
  - references
  - verification
url: https://www.crossref.org/documentation/retrieve-metadata/rest-api/
related_modules:
  - 13-Security-Research-and-Case-Studies
  - 15-References-and-Resources
---

# Research Paper Library Index

This index is the entry point for the `15-References-and-Resources/Research-Papers/` folder. The folder holds three kinds of material. First, it holds original summaries of individual research papers. Second, it holds reusable templates for literature work. Third, it holds small scripts that help manage bibliographic metadata. Every note in the folder follows the writing rules in `AGENTS.md` and the mandatory style guide for this module.

> [!info]+ Key idea
>
> This library separates verified publication metadata from assumptions. A paper summary records only details that were checked against an official publisher page, a DOI record, an arXiv entry, or an author repository. Anything else is marked `not verified`.

> [!warning]+ No unauthorized copies
>
> This vault does not store pirated papers or copied paper text. Each summary links to an official landing page or an open repository. The reader must use those sources to read the full paper. Summaries here are original writing, not excerpts.

---

## 1. What This Library Is For

A student of cybersecurity meets research papers in three situations. The first situation is guided study. A course or a book recommends a paper, and the student needs a short map before reading it. The second situation is independent research. The student needs to know which papers are foundational and which are recent. The third situation is practical work. An engineer needs to know whether a documented attack or defense is supported by evidence.

This library serves all three situations. Each paper summary answers a fixed set of questions. What problem did the authors address? Why did the problem matter? What did they claim to contribute? How did they study the problem? What did they report? What is weak about the work? What could be studied next? Which other work relates to it? The questions are the same for every paper, so the reader can compare papers quickly.

The library also teaches research method. The templates show how to run a literature review, how to compare papers, how to find gaps, how to compare methodologies, how to catalog datasets, how to choose metrics, how to manage citations, and how to check reproducibility. The four scripts turn manual metadata work into repeatable local operations.

---

## 2. Verification Policy

Verification is the most important rule in this folder. A bibliography entry with a wrong year, a wrong DOI, or an invented author is worse than no entry at all. It misleads the reader and it breaks trust in the whole vault.

The following order is used when checking a paper.

1. Try the official publisher page first. Examples are ACM Digital Library, IEEE Xplore, SpringerLink, ScienceDirect, USENIX, and the publisher of a book chapter.
2. Try a DOI resolver next. A DOI (Digital Object Identifier, a persistent identifier for a scholarly object) resolves to the publisher record. Crossref metadata can confirm title, authors, venue, year, pages, and publication type.
3. Try arXiv when the paper is a preprint (a version of a paper posted before or instead of peer-reviewed publication). The arXiv API record gives the exact title, author list, posting date, comments, journal reference when present, and DOI when present.
4. Try an author repository only when the first three routes fail. An author repository is a personal or institutional page that hosts the author's own work.

If none of these routes confirms the metadata, the note writes `not verified` for the disputed fields and sets `status: UNVERIFIED` in the frontmatter. The note still explains the technical idea, but it labels that explanation as the vault author's own analysis. One paper in this library falls into that category. The reader should treat it as a learning aid and not as a verified citation.

> [!important]+ Peer-reviewed versus preprint
>
> A peer-reviewed paper has been evaluated by other researchers before publication. A preprint has not necessarily received that evaluation. Both can be useful. They must never be presented as the same kind of source. Every paper note in this folder states which category applies.

---

## 3. Complete Note Inventory

The table below lists all 25 notes in the folder. Paths are relative to `15-References-and-Resources/Research-Papers/`.

| Note | Type | Status | Main subject |
|---|---|---|---|
| `[[00-Research-Paper-Index]]` | Index | ACTIVE | Navigation and verification policy |
| `[[Paper-ATT-CK-Framework]]` | Paper summary | ACTIVE | Survey of work using the MITRE ATT&CK framework |
| `[[Paper-CVSS-Metrics]]` | Paper summary | ACTIVE | Predicting a vulnerability scoring vector from text |
| `[[Paper-ROP-Security]]` | Paper summary | ACTIVE | Return-into-libc without injected code |
| `[[Paper-StackGuard]]` | Paper summary | UNVERIFIED | Stack canary defense, metadata not confirmed |
| `[[Paper-ASLR-Effectiveness]]` | Paper summary | ACTIVE | Limits of address-space randomization |
| `[[Paper-Sandbox-Isolation]]` | Paper summary | ACTIVE | Native Client sandbox for untrusted code |
| `[[Paper-Intrusion-Detection-Survey]]` | Paper summary | ACTIVE | Review of federated learning for intrusion detection |
| `[[Paper-Malware-Detection-ML]]` | Paper summary | ACTIVE | Evasion and defense for learning-based malware detection |
| `[[Paper-Threat-Intelligence-Review]]` | Paper summary | ACTIVE | Challenges and opportunities in threat intelligence |
| `[[Paper-Digital-Forensics-Challenges]]` | Paper summary | ACTIVE | Evidence backlog and future research areas |
| `[[Paper-Web-Security-Analysis]]` | Paper summary | ACTIVE | Similarity hashing for web application crawling |
| `[[Paper-Privacy-Preserving-ML]]` | Paper summary | ACTIVE | Deep learning with differential privacy |
| `[[Literature-Review-Template]]` | Template | ACTIVE | Planning and writing a literature review |
| `[[Paper-Comparison-Matrix]]` | Template | ACTIVE | Structured side-by-side paper comparison |
| `[[Research-Gap-Analysis-Template]]` | Template | ACTIVE | Finding and stating research gaps |
| `[[Methodology-Comparison]]` | Template | ACTIVE | Comparing experimental methods |
| `[[Dataset-Catalog]]` | Template | ACTIVE | Describing and evaluating datasets |
| `[[Evaluation-Metric-Reference]]` | Template | ACTIVE | Choosing and interpreting metrics |
| `[[Citation-Management-Guide]]` | Guide | ACTIVE | Citation tools and reference hygiene |
| `[[Research-Reproducibility-Checklist]]` | Checklist | ACTIVE | Checking whether a result can be reproduced |
| `[[DOI-Lookup-with-Python]]` | Script guide | ACTIVE | Querying Crossref for metadata |
| `[[BibTeX-Parser]]` | Script guide | ACTIVE | Reading BibTeX files |
| `[[CSV-Paper-Inventory]]` | Script guide | ACTIVE | Building a paper inventory from CSV |
| `[[JSON-Metadata-Storage]]` | Script guide | ACTIVE | Storing paper metadata as JSON |

---

## 4. How the Notes Connect

The twelve paper summaries are grouped by subject. Memory-corruption defenses appear in `[[Paper-ROP-Security]]`, `[[Paper-StackGuard]]`, and `[[Paper-ASLR-Effectiveness]]`. Isolation appears in `[[Paper-Sandbox-Isolation]]`. Detection and analysis appear in `[[Paper-Intrusion-Detection-Survey]]`, `[[Paper-Malware-Detection-ML]]`, and `[[Paper-Web-Security-Analysis]]`. Strategic and process topics appear in `[[Paper-ATT-CK-Framework]]`, `[[Paper-Threat-Intelligence-Review]]`, `[[Paper-Digital-Forensics-Challenges]]`, and `[[Paper-CVSS-Metrics]]`. Privacy appears in `[[Paper-Privacy-Preserving-ML]]`.

The support notes are not tied to one paper. A reader can use `[[Literature-Review-Template]]` to plan a search, `[[Paper-Comparison-Matrix]]` to organize results, `[[Research-Gap-Analysis-Template]]` to state a problem, `[[Methodology-Comparison]]` to choose a method, `[[Dataset-Catalog]]` to record data sources, `[[Evaluation-Metric-Reference]]` to choose measures, `[[Citation-Management-Guide]]` to keep references clean, and `[[Research-Reproducibility-Checklist]]` to judge a claim.

The four script notes support the same workflow. `[[DOI-Lookup-with-Python]]` retrieves metadata. `[[BibTeX-Parser]]` reads existing reference files. `[[CSV-Paper-Inventory]]` produces a tabular inventory. `[[JSON-Metadata-Storage]]` writes structured records for later reuse.

```mermaid
flowchart TD
  A["Choose a research question"] --> B["Find candidate papers"]
  B --> C["Verify the metadata"]
  C --> D{"Confirmed by an official source"}
  D -->|No| E["Mark not verified and set status UNVERIFIED"]
  D -->|Yes| F["Write or update the summary"]
  F --> G["Link to related vault notes"]
  G --> H["Record the verification date"]
```

The diagram shows the path from a question to a saved note. The decision node is the quality gate. A paper that fails the gate is still kept, but it is labeled clearly. This prevents a weak source from looking like a verified one.

---

## 5. Suggested Reading Order

A beginner should start with the support notes before the paper summaries. The order below builds understanding step by step.

1. Read `[[Literature-Review-Template]]` to learn how a research question becomes a search.
2. Read `[[Paper-Comparison-Matrix]]` and `[[Evaluation-Metric-Reference]]` to learn how papers are compared.
3. Read `[[Paper-ROP-Security]]` and `[[Paper-ASLR-Effectiveness]]` for concrete attack and defense examples. These papers show how a defense can be bypassed, which is a useful lesson in critical reading.
4. Read `[[Paper-Sandbox-Isolation]]` for a defense that uses isolation rather than randomization.
5. Read `[[Paper-Malware-Detection-ML]]` for the idea that a learned defense can itself be attacked.
6. Read `[[Paper-ATT-CK-Framework]]` and `[[Paper-Threat-Intelligence-Review]]` for the strategic view.
7. Read `[[Paper-Digital-Forensics-Challenges]]` and `[[Paper-CVSS-Metrics]]` for process and measurement problems.
8. Read `[[Paper-Privacy-Preserving-ML]]` for the tension between data use and privacy.
9. Read `[[Paper-Intrusion-Detection-Survey]]` and `[[Paper-Web-Security-Analysis]]` for applied detection work.
10. Treat `[[Paper-StackGuard]]` as a reading exercise in verification, because its metadata could not be confirmed.

---

## 6. Relation to Other Vault Modules

This folder supports several other modules by path reference. It does not create links to folders that do not exist. The following modules are the main consumers.

- `13-Security-Research-and-Case-Studies/` uses these summaries when a case study needs a research basis.
- `09-Digital-Forensics/` uses `[[Paper-Digital-Forensics-Challenges]]`.
- `10-Malware-Analysis/` uses `[[Paper-Malware-Detection-ML]]`.
- `07-Web-Security/` uses `[[Paper-Web-Security-Analysis]]`.
- `03-Network-Security/` uses `[[Paper-Intrusion-Detection-Survey]]`.
- `04-Cryptography/` uses `[[Paper-Privacy-Preserving-ML]]`.
- `15-References-and-Resources/Documentation/` holds the RFC notes that complement these papers.

---

## 7. Maintenance Rules

When a new paper note is added, the following checks must pass. The title, author list, venue, year, and DOI must be copied from a verified source. The note must say whether the paper is peer-reviewed or a preprint. The `> [!info]+ Key idea` callout must appear near the top with a blank quote line after the heading. Every code block must carry a language identifier. Every Mermaid diagram must use node IDs with quoted labels and no semicolons. The `## References` section must list official URLs. The index table above must be updated. The status and verification date must be recorded.

If a DOI later resolves to a retraction or correction, the note must be updated. If a preprint later appears in a peer-reviewed venue, the note must change its publication type and add the journal reference. If a URL stops working, the status changes to `BROKEN` or `REVIEW_REQUIRED` and the date is kept.

---

## 8. Limitations of This Library

The library is a map, not a substitute for reading. A summary cannot replace the full paper. Tables, proofs, and appendices are not reproduced. Some notes rely on the abstract because the full text was not examined during writing. In those cases the note says so, and the reader should consult the verified source before citing details. The library also reflects one verification pass on 2026-11-27. Publication metadata changes over time, so a later reader should recheck DOIs and venue information.

---

## References

- [Crossref REST API documentation](https://www.crossref.org/documentation/retrieve-metadata/rest-api/) — Crossref. Accessed 2026-11-27.
- [arXiv API help](https://info.arxiv.org/help/api/index.html) — arXiv. Accessed 2026-11-27.
- [OpenAlex](https://openalex.org/) — OurResearch. Accessed 2026-11-27.
- [PRISMA statement](https://www.prisma-statement.org/) — PRISMA. Accessed 2026-11-27.
