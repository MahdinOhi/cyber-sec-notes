---
title: Literature Review Template
module: References and Resources
category: Research Papers
resource_type: template
difficulty: Beginner
status: ACTIVE
last_verified: 2026-11-27
tags:
  - literature-review
  - research-method
  - template
  - verification
url: https://www.prisma-statement.org/
related_modules:
  - 13-Security-Research-and-Case-Studies
  - 15-References-and-Resources
---

# Literature Review Template

> [!info]+ Key idea
>
> This template turns a broad research interest into a repeatable review. It fixes the question, the search, the screening rules, and the extraction fields before reading begins, so the result can be checked and repeated.

> [!warning]+ Scope
>
> This template supports a structured narrative or scoping review. It does not replace a registered systematic review protocol. For a formal review, follow the official PRISMA guidance linked at the end.

---

## 1. Purpose

A literature review answers a question by collecting and organizing what has already been published. It is not a list of summaries. A good review makes a claim about the state of a field. That claim is supported by a described search and a consistent reading method.

This template gives a structure that a learner can copy into a new note. It is designed for cybersecurity topics, where sources are split across conferences, journals, standards, and preprints. The template forces the reader to state the source type of each item. That matters because a preprint and a peer-reviewed paper do not carry the same weight.

Use this template when starting a project, writing a background section, or checking whether an idea is new. Do not use it when a single paper needs to be understood. For that case, read the relevant paper summary in this folder, such as `[[Paper-ATT-CK-Framework]]`.

---

## 2. Prepare Before Searching

Write the following items before opening a search engine. If these items are missing, the review will drift.

1. Research question. State it in one sentence. Name the subject, the comparison or outcome, and the context.
2. Purpose. Say whether the review is explanatory, descriptive, or gap-finding.
3. Audience. Say who will read the result.
4. Scope limits. State the time window, the languages, and the source types.
5. Exclusions. State what is out of scope, such as vendor blogs, opinion pieces, or non-English work.
6. Output. State what the finished review will contain.

A useful question has boundaries. A question such as "What is known about malware?" is too broad. A question such as "Which evaluation datasets are used for Android malware detection papers between 2018 and 2025?" can be answered.

> [!note]+ Own guidance
>
> The rules in this section are the vault author's guidance. They are not quoted from a standard. The official PRISMA guidance is the authority for formal systematic reviews.

---

## 3. Review Workflow

```mermaid
flowchart TD
  A["Write the research question"] --> B["Define inclusion and exclusion rules"]
  B --> C["Choose databases and search strings"]
  C --> D["Collect candidate records"]
  D --> E["Remove duplicates"]
  E --> F["Screen titles and abstracts"]
  F --> G["Screen full texts"]
  G --> H["Extract data into a fixed form"]
  H --> I["Synthesize and write"]
```

Each step leaves a record. A review that cannot show its records cannot be repeated. The decision to exclude an item must be explainable. If a paper is excluded because it is a preprint, that rule must be stated in advance and applied consistently.

---

## 4. Search Strategy

List every source that will be searched. For cybersecurity, a practical set includes an academic index, a publisher index, and an open repository. Crossref, OpenAlex, IEEE Xplore, ACM Digital Library, USENIX, and arXiv are common choices. Each has different coverage. A search that uses only one source will miss work.

Record the exact search string. Include the date of the search. Include filters such as year range and language. Keep a copy of the result list with the query that produced it.

A search string should use controlled terms where possible. If a field uses several names for the same idea, include the variants. For example, a search for intrusion detection may also need anomaly detection and security information and event management. Keep a short note explaining why each term was included.

> [!warning]+ Do not rely on a single search tool
>
> Web search results change over time and may be incomplete. Use official indexes and record the query. In this vault, general web search returned HTTP 402 during verification, so official APIs and publisher pages were used instead.

---

## 5. Inclusion and Exclusion Rules

Write rules as short testable statements.

- Include items published within the stated time window.
- Include peer-reviewed papers and clearly labeled preprints, but record which is which.
- Include standards and technical reports only when the question calls for them.
- Exclude items whose full text cannot be obtained from an official or open source.
- Exclude duplicate versions of the same work. Keep the most complete version.
- Exclude items that mention the topic only in passing.

Apply the rules to every candidate. If a rule changes during the review, record the change and the reason. A rule that changes silently makes the result unreliable.

---

## 6. Screening Record

Use a small table to track screening. The numbers are placeholders in this template. A real review replaces them with actual counts.

| Stage | Count | Note |
|---|---:|---|
| Records found | not set | Sum of all searches |
| Duplicates removed | not set | Record the method used |
| Titles screened | not set | State who screened |
| Abstracts screened | not set | State the exclusion reasons |
| Full texts read | not set | Record unavailable texts |
| Items included | not set | Final set |

> [!note]+ Illustrative only
>
> The table contains no fabricated results. Every value is a placeholder. A finished review must fill the table from its own records.

---

## 7. Data Extraction Form

The extraction form is the most important part of the template. It forces consistency across papers. Use the same fields for every item.

| Field | What to record |
|---|---|
| Identifier | Title, authors, year, DOI or arXiv ID |
| Source type | Peer-reviewed paper, preprint, standard, or report |
| Research question | The question the paper asks |
| Method | Experiment, survey, case study, design, or analysis |
| Data | Dataset name, size, provenance, and access |
| Metrics | Measures used and why |
| Main result | One sentence, in the authors' terms |
| Limitation | Stated or observed limitation |
| Relevance | How this item answers your question |

Keep author claims separate from your own notes. A good format is two columns: "Reported by the authors" and "My analysis". This habit prevents a reader from accidentally adopting another paper's conclusion as their own.

---

## 8. Synthesis

Synthesis is where a review becomes more than a list. Group the included items by a meaningful dimension. Possible dimensions include method, dataset, threat model, deployment setting, or publication year.

1. Name each group. Use neutral labels.
2. Describe what the group has in common.
3. Compare the groups. State where they disagree.
4. Identify patterns. A pattern is a finding that appears across several studies.
5. Identify contradictions. A contradiction is a finding that conflicts with another under comparable conditions.
6. State the confidence of each conclusion. A conclusion based on one study is weak.

Use `[[Paper-Comparison-Matrix]]` for step three. Use `[[Research-Gap-Analysis-Template]]` when the synthesis points to missing work.

---

## 9. Writing Structure

A review note in this vault should follow this order.

1. Question and purpose.
2. Scope and source types.
3. Search and screening record.
4. Extraction fields used.
5. Results of the synthesis, grouped by dimension.
6. Limitations of the review itself.
7. References with official URLs.

Keep paragraphs short. Use tables for comparisons. Do not turn the whole review into bullets. The vault rules in `AGENTS.md` require enough explanation for a beginner to follow the reasoning.

---

## 10. Quality Checks

Before saving, check the following.

- Every included item has a verified identifier.
- No title, author, year, DOI, or URL was invented.
- Peer-reviewed work and preprints are labeled differently.
- The search string and date are recorded.
- Exclusion reasons are recorded.
- Author claims are separated from your analysis.
- The synthesis makes a claim that goes beyond a list.
- Internal links point to notes in this domain's inventory.
- Other module folders are referenced by path text.

---

## 11. Common Mistakes

A first mistake is starting to read before defining the question. The result is a collection of interesting but unrelated papers. A second mistake is treating all sources as equal. A blog post and a peer-reviewed paper are different evidence. A third mistake is citation chasing without a record. Following references is useful, but each new item must enter the same screening process.

A fourth mistake is hiding failed searches. If a database returned no results, record that. It tells the reader something about the field. A fifth mistake is writing a review that only confirms the expected answer. Include work that disagrees.

---

## 12. Relation to Vault Notes

This template connects to the other support notes in this folder. `[[Citation-Management-Guide]]` explains how to store the identifiers. `[[DOI-Lookup-with-Python]]` shows how to retrieve metadata. `[[CSV-Paper-Inventory]]` shows how to build the screening table. `[[Evaluation-Metric-Reference]]` helps when comparing metrics across papers.

The folder `13-Security-Research-and-Case-Studies/` is referenced by path because it belongs to another module. It is the main consumer of a finished review.

---

## Worked Example With Synthetic Input

The following example shows how the template is used. All identifiers are placeholders. Nothing in this example is a real paper.

1. Question: "Which evaluation datasets appear in papers about Android malware detection from 2018 to 2025?"
2. Purpose: descriptive. The goal is a catalog, not a new defense.
3. Scope: peer-reviewed papers and preprints. Standards are excluded.
4. Search: one academic index, one publisher index, and one open repository. The exact strings and the search date are recorded.
5. Screening: duplicates are removed first. Titles and abstracts are screened against the question. Full texts are read for the shortlist.
6. Extraction: each paper yields its dataset name, version, size, labeling method, and any stated limitations.
7. Synthesis: papers are grouped by dataset. Groups are compared by labeling method and collection period.
8. Result: a table of datasets with a short paragraph about where evidence is concentrated.
9. Limitation: the review covers only the stated sources and time window.

> [!note]+ Illustrative only
>
> This example contains no real citation. A finished review replaces every placeholder with a verified identifier.

### What the example teaches

The example shows why the question comes first. If the question had been "how good are Android malware detectors?", the extraction form would need accuracy, threat model, and baselines. The dataset question needs provenance and labeling. The same search can serve both questions, but the reading is different. This is why the template puts the question before the search.

It also shows why the screening record matters. A reader who reports only the final set of papers hides the decisions that produced it. A review with a screening table can be challenged and improved. A review without one cannot.

---

## Maintenance Cycle

A review note is not finished when it is saved. The following cycle keeps it useful.

1. Record the date of the last search in the note.
2. Recheck the search every six to twelve months for active topics.
3. When a new paper appears, add it through the same screening rules. Do not add it only because it agrees with the existing result.
4. When a cited work is corrected or retracted, update the note and record the change.
5. When a preprint becomes peer-reviewed, change its source type and keep the old identifier as a related record.
6. Keep the screening table current. Add rows rather than rewriting old counts.
7. Reverify URLs. A landing page that returns an error should be marked `BROKEN` or `REVIEW_REQUIRED`.

The vault folder `13-Security-Research-and-Case-Studies/` is referenced by path because it belongs to another module. Notes in this domain are linked with `[[Note Name]]`.

---

## References

- [PRISMA statement](https://www.prisma-statement.org/) — PRISMA. Accessed 2026-11-27.
- [Crossref REST API documentation](https://www.crossref.org/documentation/retrieve-metadata/rest-api/) — Crossref. Accessed 2026-11-27.
- [OpenAlex](https://openalex.org/) — OurResearch. Accessed 2026-11-27.
- [arXiv API help](https://info.arxiv.org/help/api/index.html) — arXiv. Accessed 2026-11-27.
