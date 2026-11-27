---
title: Dataset Catalog Template
module: References and Resources
category: Research Papers
resource_type: template
difficulty: Intermediate
status: ACTIVE
last_verified: 2026-11-27
tags:
  - dataset
  - research-method
  - catalog
  - template
url: https://zenodo.org/
related_modules:
  - 13-Security-Research-and-Case-Studies
  - 09-Digital-Forensics
  - 10-Malware-Analysis
---

# Dataset Catalog Template

> [!info]+ Key idea
>
> This template records what a research dataset contains, where it came from, how it is licensed, and which threats to validity it carries. A dataset without provenance and access terms is not a reliable basis for comparison.

> [!warning]+ No unauthorized data
>
> Record only datasets that can be obtained legally. Do not catalog leaked data, stolen data, or samples hosted without permission. Use synthetic or intentionally vulnerable data for local labs.

---

## 1. Purpose

Security research depends on datasets. Detection rates, forensics tools, and machine-learning models are all judged against data. Yet datasets are often described only by name. Two papers that use the same dataset name may use different splits, versions, or labeling rules.

A dataset catalog fixes that problem. It gives each dataset a consistent record. The record includes provenance, collection method, labeling, licensing, and known limitations. A reader can then judge whether a reported result is meaningful.

Use this template when a project needs to select a dataset, when comparing results across papers, or when documenting a dataset that you produced. It supports the paper summaries in this folder, especially `[[Paper-Malware-Detection-ML]]` and `[[Paper-Intrusion-Detection-Survey]]`.

---

## 2. Core Fields

Record the following fields for each dataset.

| Field | What to write |
|---|---|
| Name and version | Exact name and version string from the official source |
| Official URL | Landing page or repository, verified by fetch |
| Publisher or maintainer | Organization or author responsible |
| Year | Year of release or last update |
| Purpose | What problem the dataset was built for |
| Data type | Files, network flows, logs, images, text, or memory images |
| Collection method | How the data was gathered |
| Collection period | When the data was gathered |
| Environment | Lab, production, synthetic, or public service |
| Size | Number of records and total size, with units |
| Classes or labels | Label names and how labels were assigned |
| Ground truth | Source of truth and confidence in it |
| License | Usage terms from the official source |
| Access | Open, registration required, or restricted |
| Known issues | Documented problems or biases |
| Related papers | Verified identifiers of papers that use it |
| My assessment | Suitability for your question |

> [!important]+ Verify the landing page
>
> A dataset URL must be fetched and checked. A mirror is not a primary source. If the official page cannot be reached, mark the URL as `not verified` and set the catalog entry to `REVIEW_REQUIRED`.

---

## 3. Catalog Workflow

```mermaid
flowchart TD
  A["Identify a candidate dataset"] --> B["Find the official landing page"]
  B --> C["Verify the URL and metadata"]
  C --> D{"Confirmed"}
  D -->|No| E["Mark not verified and REVIEW_REQUIRED"]
  D -->|Yes| F["Record provenance and license"]
  F --> G["Record labels and ground truth"]
  G --> H["Record known issues"]
  H --> I["Rate suitability for the question"]
```

The decision node protects the catalog. A dataset with unknown provenance can still be discussed, but it must not be treated as verified.

---

## 4. Provenance

Provenance means the origin and history of the data. A catalog entry should answer these questions.

1. Who collected the data?
2. Why was it collected?
3. What equipment or service produced it?
4. Over what period was it collected?
5. How was it transformed before release?
6. Who has updated it since release?

A dataset collected in a lab has different value from one collected on a production network. A lab dataset may be clean but narrow. A production dataset may be realistic but noisy. Neither is better in all cases. The catalog records the difference.

---

## 5. Labels and Ground Truth

Ground truth is the reference answer used for evaluation. In malware detection, ground truth may come from antivirus verdicts. In intrusion detection, it may come from a labeled attack simulation. In forensics, it may come from a known scenario.

Record how the labels were made. A label derived from one antivirus engine is weaker than a label agreed on by several independent sources. A label produced by a simulated attack is precise but may not represent real attacker behavior.

Watch for temporal bias. If benign data is collected in one period and malicious data in another, a model may learn the difference in time rather than the difference in behavior. Record collection periods so that this risk is visible.

Watch for family imbalance. A dataset dominated by one malware family will reward models that recognize that family. A reader should check whether results are reported per family. This issue is discussed in the abstract of "Dataset Bias in Android Malware Detection", which is not summarized in this folder and should not be cited here without a dedicated verified note.

---

## 6. License and Access

Record the license exactly as stated on the official page. Do not rewrite a license into a simpler phrase that changes its meaning. If no license is stated, write "not stated". Absence of a license is not permission to use the data.

Record access conditions. Open access means anyone can download. Registration may be required. Restricted access may require an agreement. A dataset that cannot be shared limits reproducibility. Note that in the assessment field.

> [!note]+ Own guidance
>
> This section is general research guidance written by the vault author. It is not legal advice. A reader with a legal question should consult the official license and their organization.

---

## 7. Template Entry

The block below is a skeleton. All values are placeholders.

```text
Name and version: not set
Official URL: not set
Publisher or maintainer: not set
Year: not set
Purpose: not set
Data type: not set
Collection method: not set
Collection period: not set
Environment: not set
Size: not set
Classes or labels: not set
Ground truth: not set
License: not stated
Access: not set
Known issues: not set
Related papers: not set
My assessment: not set
```

The block is plain text because it is a form, not executable code. Fill it from verified sources only.

---

## 8. Rating Suitability

Rate a dataset against your question, not in absolute terms. Use a short rubric.

| Level | Meaning |
|---|---|
| Suitable | Provenance, labels, and license are clear and match the question |
| Usable with caution | One important field is unclear or the setting differs |
| Unsuitable | Ground truth or license is missing, or the data does not match the question |

State the reason with the rating. A rating without a reason is not useful.

A dataset may be suitable for one question and unsuitable for another. A lab network dataset may be suitable for teaching and unsuitable for claims about production networks. The catalog should record both judgments when both uses are planned.

---

## 9. Relation to Papers in This Folder

- `[[Paper-Malware-Detection-ML]]` uses two practical datasets according to its abstract. The abstract does not name them. The catalog must not guess the names. Read the full paper first.
- `[[Paper-Intrusion-Detection-Survey]]` reviews approaches that depend on datasets. Its abstract does not name a dataset.
- `[[Paper-Digital-Forensics-Challenges]]` identifies storage and analysis problems that are partly dataset problems.
- `[[Paper-CVSS-Metrics]]` uses text from NVD and referenced web pages. A catalog entry for that source would record the web pages as a changing corpus with reproducibility risks.

The folders `09-Digital-Forensics/` and `10-Malware-Analysis/` are referenced by path because they belong to other modules.

---

## 10. Quality Checks

- The official URL was fetched.
- Name and version are copied exactly.
- License is copied exactly or marked not stated.
- Labels and ground truth are described.
- Known issues are recorded, not hidden.
- Related papers use verified identifiers.
- The suitability rating has a reason.
- No unauthorized dataset is cataloged.
- The entry date is recorded.

---

## 11. Limitations of a Catalog

A catalog is a snapshot. Datasets change. Links rot. Licenses change. Record the date of each check. A catalog entry older than a year should be rechecked before it is used in a report.

A catalog also cannot replace reading the dataset documentation. The fields are a summary. Details such as feature semantics and collection tools live in the official documentation and must be consulted there.

---

## Worked Catalog Entry With Synthetic Values

The following entry shows how the fields are used. Every value is a placeholder. No dataset is described.

```text
Name and version: Synthetic Corpus v1
Official URL: not set
Publisher or maintainer: not set
Year: not set
Purpose: teaching exercise
Data type: synthetic log records
Collection method: generated by a local script
Collection period: not set
Environment: isolated lab
Size: not set
Classes or labels: not set
Ground truth: generated by the same script
License: not stated
Access: local only
Known issues: not representative of real networks
Related papers: not set
My assessment: suitable for teaching, unsuitable for performance claims
```

The entry shows an important pattern. A dataset can be excellent for one purpose and unsuitable for another. Synthetic logs are safe and repeatable. They are not evidence about production networks. The rating field captures that distinction.

### What to do with missing fields

A missing field is not an invitation to guess. Write `not set` or `not stated` and continue. If the license is missing, treat the dataset as unusable in a report until the term is confirmed. If the collection method is missing, treat any result from the dataset as weak. If ground truth is missing, treat the dataset as unsuitable for supervised evaluation.

> [!note]+ Illustrative only
>
> This entry is a training example. It is not a real dataset and must not be cited.

---

## Review Cycle

A dataset catalog entry should be rechecked at least once a year for active datasets.

1. Fetch the official URL again.
2. Compare the current version with the recorded version.
3. Recheck the license text. Terms can change.
4. Look for a newer release or a correction notice.
5. Check whether papers in this folder now cite a different version.
6. Update the suitability rating if the data changed.

When an official page cannot be reached, set the URL to `not verified` and change the status to `REVIEW_REQUIRED`. Do not replace it with a mirror without checking who operates the mirror.

The folders `09-Digital-Forensics/` and `10-Malware-Analysis/` are referenced by path because they belong to other modules. Notes in this domain are linked with `[[Note Name]]`.

---

## References

- [Zenodo](https://zenodo.org/) — CERN and OpenAIRE. Accessed 2026-11-27.
- [National Vulnerability Database](https://nvd.nist.gov/) — NIST. Accessed 2026-11-27.
- [OpenAlex](https://openalex.org/) — OurResearch. Accessed 2026-11-27.
