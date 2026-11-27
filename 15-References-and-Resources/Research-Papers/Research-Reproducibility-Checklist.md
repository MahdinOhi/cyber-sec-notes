---
title: Research Reproducibility Checklist
module: References and Resources
category: Research Papers
resource_type: checklist
difficulty: Intermediate
status: ACTIVE
last_verified: 2026-11-27
tags:
  - reproducibility
  - research-method
  - checklist
  - artifacts
url: https://zenodo.org/
related_modules:
  - 13-Security-Research-and-Case-Studies
  - 15-References-and-Resources
---

# Research Reproducibility Checklist

> [!info]+ Key idea
>
> This checklist tests whether a reported result can be reproduced. It separates reproducibility of computation from reproducibility of the full study, and it records what is missing when an answer is no.

> [!warning]+ A no is a finding
>
> If an artifact, dataset, or procedure is unavailable, record that clearly. Do not assume the authors had a reason. Missing information limits what a reader can conclude.

---

## 1. Purpose

A result is reproducible when an independent reader can obtain the same outcome from the same inputs and procedure. Security research often fails this test. Datasets may be private, code may be unavailable, and thresholds may be omitted.

This checklist gives a fixed set of questions. Use it when reading a paper, when planning your own study, or when deciding whether to rely on a reported number.

Two related terms should be defined. Reproducibility here means obtaining the same result with the same data and code. Replicability means obtaining a similar result with new data or a new setting. The two are different claims. A paper can be reproducible and still not generalize.

---

## 2. Checklist Structure

The checklist has six groups. Each group ends with a short judgment.

1. Source verification.
2. Data availability.
3. Code and artifacts.
4. Procedure detail.
5. Environment detail.
6. Reporting and uncertainty.

---

## 3. Source Verification

- Is the paper's title, author list, year, and venue verified from an official source?
- Is the publication type stated, including whether it is a preprint?
- Is a DOI or arXiv identifier present and copied exactly?
- Is the official landing page reachable?
- Is there a retraction, correction, or updated version?

> [!note]+ Vault rule
>
> If the source metadata is not verified, stop. The result cannot be checked reliably. See `[[Paper-StackGuard]]`, which is marked UNVERIFIED for exactly this reason.

---

## 4. Data Availability

- Is the dataset named exactly?
- Is a version or release date given?
- Is there an official landing page?
- Is the license stated?
- Is access open, registered, or restricted?
- Is the collection method described?
- Are labels and ground truth described?
- Is the train and test split described?
- Are near-duplicates handled?
- Is a checksum or archive provided?

Use `[[Dataset-Catalog]]` to store the answers. A dataset without provenance is a major limitation even if the code is public.

---

## 5. Code and Artifacts

- Is the code available?
- Is it in an official repository or an author repository?
- Is a version tag or commit recorded?
- Is a dependency list provided?
- Is a build or install procedure provided?
- Are configuration files included?
- Are random seeds fixed or recorded?
- Are generated artifacts available?
- Is a license provided for the code?

A repository link is not enough if the commit is unknown. Code changes over time. A result reported in 2020 may not match the current repository state.

---

## 6. Procedure Detail

- Is the experimental design described?
- Are variables and controls named?
- Are thresholds and parameters given?
- Are preprocessing steps described?
- Are exclusions explained?
- Are failed runs reported?
- Is the analysis procedure described well enough to repeat?
- Are manual judgments documented?

Use `[[Methodology-Comparison]]` to record these fields across several studies.

---

## 7. Environment Detail

- Is the operating system and version given?
- Is the hardware or virtual machine configuration given?
- Are library and tool versions given?
- Is the network configuration given when relevant?
- Is the time period of data collection given?
- Are security settings that affect the result described?

Environment details matter in memory-corruption and isolation research. A result on one architecture may not hold on another. This is explicit in `[[Paper-ROP-Security]]`, whose title limits the work to x86, and in `[[Paper-Sandbox-Isolation]]`, which targets native x86 code.

---

## 8. Reporting and Uncertainty

- Are all metrics defined?
- Are class balances reported?
- Are confidence intervals or repeated runs reported?
- Are baselines included?
- Are negative results reported?
- Are limitations stated?
- Are author claims separated from interpretation?
- Are all cited works verifiable?

Use `[[Evaluation-Metric-Reference]]` when checking metric definitions. Use `[[Citation-Management-Guide]]` when checking citations.

---

## 9. Recording the Outcome

Use a compact table for each paper checked.

| Group | Result | Evidence or gap |
|---|---|---|
| Source verification | pass or fail | Identifier and verification date |
| Data availability | pass, partial, or fail | Landing page and license |
| Code and artifacts | pass, partial, or fail | Repository and commit |
| Procedure detail | pass, partial, or fail | Missing parameters |
| Environment detail | pass, partial, or fail | Missing versions |
| Reporting | pass, partial, or fail | Missing uncertainty |

> [!note]+ Illustrative only
>
> The table is a form. It contains no claim about any specific paper. Fill it from the full text and official artifact pages.

---

## 10. Overall Judgment

Use one of the following levels.

- Reproducible: code, data, procedure, and environment are available and consistent.
- Partially reproducible: most inputs are available, but one important element is missing.
- Not reproducible from the paper: a required input is absent or restricted.
- Not assessable from the summary: only an abstract or metadata was reviewed.

The last level is important for this folder. Several paper summaries here were written from verified metadata and abstracts. Those notes must not claim a reproducibility judgment beyond "not assessable from the summary". A reader who examines the full text can update the record.

---

## 11. Worked Examples in This Folder

- `[[Paper-Privacy-Preserving-ML]]` mentions an implementation and experiments in its abstract. The verified record does not include a repository. The checklist result from this summary alone is "not assessable from the summary".
- `[[Paper-Malware-Detection-ML]]` names 26 attacks and two datasets in its abstract but not the dataset names. Data availability cannot be judged from the summary.
- `[[Paper-CVSS-Metrics]]` depends on scraped web pages. A reproducibility check must ask whether the scraped text snapshot was archived. Pages change over time.
- `[[Paper-Sandbox-Isolation]]` is a systems paper. A check must ask whether the verifier and runtime components were released.

These examples show how the checklist turns a short abstract into precise questions. They do not assert that the papers failed.

---

## 12. Relation to Your Own Work

When you run a study, use the same checklist before publishing a note in this vault.

1. Use synthetic or authorized data only.
2. Record the exact version of every tool.
3. Keep configuration files with the note or in a documented location.
4. Record random seeds and parameters.
5. Write down exclusions and failed attempts.
6. State the license for any data or code you release.
7. Avoid embedding secrets or API keys. Use environment variables as shown in `[[DOI-Lookup-with-Python]]`.

The folder `13-Security-Research-and-Case-Studies/` is referenced by path because it belongs to another module.

---

## 13. Quality Checks

- Each group has a recorded result.
- Missing items are stated plainly.
- No judgment is made from an abstract alone.
- Publication type is stated.
- Data and code licenses are recorded.
- The final level uses one of the four defined labels.
- The note records the date of the check.

---

## Worked Judgment Exercise

The following exercise shows how the checklist produces a judgment. The paper is a placeholder. No real source is described.

A reader finds a paper with a verified DOI and a clear abstract. The official page is reachable. The abstract mentions experiments. The reader checks the full text and finds the following.

- The dataset is named, but no version or landing page is given.
- The code is not linked.
- Thresholds are given in a table.
- Hardware and software versions are not stated.
- Metrics are defined, and a baseline is included.
- No repeated runs or uncertainty measures are reported.

The judgment follows from the groups. Source verification passes. Data availability is partial. Code and artifacts fail. Procedure detail is partial. Environment detail fails. Reporting is partial. The overall level is "partially reproducible" at best, because the missing dataset version and code prevent exact repetition.

> [!warning]+ Illustrative only
>
> This exercise is not a finding about any real paper. Do not cite it.

### Turning the judgment into a note

Write the result in short prose. State which inputs are missing. State what conclusion remains supported. State what conclusion cannot be drawn. For the example above, the paper can support a claim that the idea was tested by its authors. It cannot support a claim that an independent reader obtained the same numbers.

A common mistake is to treat a failed reproducibility check as proof that the result is false. It is not. It is a statement about the evidence available to the reader. The distinction matters in a learning vault, where the goal is to understand claims rather than to win arguments.

---

## Maintained Record Format

Keep one short record per checked paper in the following form.

```text
Paper identifier: not set
Check date: not set
Source verification: not set
Data availability: not set
Code and artifacts: not set
Procedure detail: not set
Environment detail: not set
Reporting and uncertainty: not set
Overall level: not assessable from the summary
Missing items: not set
```

The block is plain text because it is a form. Fill it from the full text and official artifact pages only. If you read only an abstract, write "not assessable from the summary" and stop.

---

## Review Cycle

Recheck a record when a repository appears, when a dataset is released, or when a correction is published. Keep the old judgment with its date. A change from "not reproducible" to "reproducible" is useful history. It shows how open practices improve a field.

Notes in this domain are linked with `[[Note Name]]`. The folder `13-Security-Research-and-Case-Studies/` is referenced by path because it belongs to another module.

---

## Note on Honest Judgments

A reproducibility judgment describes evidence, not truth. A paper marked "not reproducible from the paper" may still contain a correct result. A paper marked "reproducible" may contain a flawed design. The checklist measures whether an independent reader can repeat the work, not whether the work answers the right question. `[[Methodology-Comparison]]` covers the second issue.

Keep that separation in every note. It avoids unfair conclusions and it keeps the vault focused on what can be checked.

> [!note]+ Own guidance
>
> This note is written by the vault author.

---

## References

- [Zenodo](https://zenodo.org/) — CERN and OpenAIRE. Accessed 2026-11-27.
- [arXiv API help](https://info.arxiv.org/help/api/index.html) — arXiv. Accessed 2026-11-27.
- [Crossref REST API documentation](https://www.crossref.org/documentation/retrieve-metadata/rest-api/) — Crossref. Accessed 2026-11-27.
