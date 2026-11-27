---
title: Paper Summary - CVSS Prediction from Open Source Intelligence Sources
module: References and Resources
category: Research Papers
resource_type: paper-summary
difficulty: Intermediate
status: ACTIVE
last_verified: 2026-11-27
tags:
  - research-paper
  - vulnerability-scoring
  - cvss
  - machine-learning
  - preprint
url: https://arxiv.org/abs/2210.02143
related_modules:
  - 13-Security-Research-and-Case-Studies
  - 12-Security-Standards-and-Frameworks
  - 15-References-and-Resources
---

# Paper Summary: Common Vulnerability Scoring System Prediction based on Open Source Intelligence Information Sources

> [!info]+ Key idea
>
> This paper asks whether machine learning can predict a CVSS vector from publicly available text linked from the National Vulnerability Database. The authors report that extra reference text had little overall influence, while their deep learning models outperformed earlier approaches.

> [!note]+ Source type
>
> This is a preprint posted on arXiv. The arXiv record was checked on 2026-11-27. No journal reference or DOI was listed, so this note does not claim peer-reviewed publication. Read the full text from the official arXiv entry linked at the end.

---

## Paper Information

| Field | Verified value |
|---|---|
| Title | Common Vulnerability Scoring System Prediction based on Open Source Intelligence Information Sources |
| Authors | Philipp Kuehn, David N. Relke, Christian Reuter |
| Year | 2022 |
| Posting date | 5 October 2022, according to the arXiv record |
| Venue | Not stated in the arXiv record; treated as a preprint |
| DOI | Not listed in the arXiv record |
| Identifier | arXiv:2210.02143v1 |
| Publication type | Preprint, not confirmed as peer-reviewed |
| Verification source | arXiv API record, checked 2026-11-27 |
| Status in this vault | ACTIVE |

The title is long and descriptive. It names the object being predicted (the CVSS vector), the input kind (open source intelligence information sources), and the method family implied by the word "based". Nothing in the verified record supports shortening the title to a different form. This note keeps it exact.

---

## Background Needed Before Reading

A reader new to this topic needs two definitions. CVSS is the Common Vulnerability Scoring System, an open standard for describing the severity of a software vulnerability. A CVSS vector is a compact string of metric values. The vector is turned into a score, usually on a scale from 0 to 10. The standard is maintained by FIRST (Forum of Incident Response and Security Teams). The official specifications are the primary source for metric definitions.

NVD is the National Vulnerability Database, a public catalog of vulnerability records maintained by NIST. An NVD entry contains a description, references, and often a CVSS vector. OSINT stands for open source intelligence. In this paper, the phrase refers to public web pages that are referenced from NVD entries.

The research problem follows from how CVSS vectors are produced. The abstract says that a new vulnerability's information is manually assessed by experts, and that this assessment takes time and expertise. As the number of published vulnerabilities rises, manual assessment becomes a bottleneck. A model that predicts a vector from text could reduce the delay.

> [!note]+ Own analysis
>
> The definitions in this section are background explanation written by the vault author. They are not quoted from the paper. The statement about manual assessment is drawn from the verified abstract.

---

## Research Motivation

The abstract states the motivation in a short chain. The number of new vulnerabilities keeps increasing. When a vulnerability is published, an expert manually assigns a CVSS vector and score from the available information. That work consumes time and requires skill. Earlier studies tried to predict vectors or scores from the text in databases such as NVD. Those studies used only the text stored in the database.

The paper asks a follow-up question. NVD entries contain links to external web pages. Those pages may hold richer technical detail than the short database description. Could text from those pages improve prediction? To answer that, the authors made the referenced pages available as text sources through web scraping. Web scraping means fetching web pages automatically and extracting their visible text.

This motivation connects to a practical security need. A vulnerability may be exploited before a score is assigned. A faster, even approximate, severity estimate can help an organization decide what to patch first. The estimate must be treated as a support tool, not as a replacement for expert judgment.

---

## Core Contributions

The abstract lists four contributions. These are the author claims as stated in the verified source.

1. The authors analyze publicly available web pages referenced in NVD and turn them into text sources through web scraping.
2. They implement and evaluate a deep learning method for predicting the CVSS vector.
3. They provide a classification of NVD reference texts based on suitability and crawlability. Suitability means how useful the text is for the task. Crawlability means how easily an automated tool can obtain it.
4. They report two findings. The overall influence of the additional texts was negligible. Their deep learning prediction models outperformed the state of the art.

### How to read these contributions

The fourth contribution is the most delicate. It contains both a negative result and a positive result. The negative result says that adding external text did not help much overall. The positive result says the model still beat earlier work. These two statements are not contradictory. They suggest that the model architecture or the training setup mattered more than the extra text.

That combination is useful for a learner. Research often produces mixed findings. A paper that reports both a null result and an improvement is more informative than one that reports only a success. The reader should keep the two claims separate when citing the work.

The classification of reference texts by suitability and crawlability is a data contribution. It is easy to overlook because it is not a model. Yet a crawler that cannot fetch a page cannot use its text. A taxonomy of which pages are fetchable and useful is practical engineering knowledge.

---

## Technical Methodology

The abstract supports a high-level description only. The vault does not invent hyperparameters, model names, or dataset sizes. This section explains the named steps and marks what must be checked in the full paper.

1. Identify NVD entries and their reference links. Each reference is a URL that NVD associates with a vulnerability.
2. Classify the reference texts. The authors say they classify them by suitability and crawlability. The verified abstract does not give the classes or the counts.
3. Scrape the usable pages. Text is extracted from pages that can be fetched automatically.
4. Build a prediction task. The input is text about a vulnerability. The output is a CVSS vector. A vector has several metric fields, so the task is closer to structured prediction than to a single number.
5. Train deep learning models. The authors say a deep learning based method was implemented and evaluated.
6. Compare with earlier work. The authors say their models outperformed the state of the art.

```mermaid
flowchart TD
  A["Read an NVD vulnerability record"] --> B["Collect the referenced web pages"]
  B --> C["Classify pages by suitability and crawlability"]
  C --> D["Extract text from usable pages"]
  D --> E["Train a deep learning model to predict the CVSS vector"]
  E --> F["Evaluate against earlier approaches"]
```

The diagram follows the sequence described by the abstract. It does not show internal model layers or numeric settings, because the verified source does not state them. A reader who needs those details should open the paper and then update this note if the details are important for a project.

### Method cautions

A prediction system inherits the biases of its labels. If CVSS vectors in the training data reflect the judgment of a small group of experts, the model learns those judgments. It does not learn a universal notion of severity. A second caution is temporal leakage. A vulnerability description published after the score was assigned can leak the answer into the input. A careful reader checks how the authors handled time when splitting data into training and test sets.

A third caution concerns scraping. Web pages change or disappear. A dataset built from scraped pages cannot be recreated exactly later unless the raw text is archived. This affects reproducibility. See `[[Research-Reproducibility-Checklist]]`.

---

## Results

The verified abstract reports two results in qualitative form. It says the overall influence of the additional texts was negligible. It says the deep learning models outperformed the state of the art. The vault does not attach numbers to either statement. No accuracy, error, or dataset size is reported in the verified record.

> [!warning]+ No fabricated metrics
>
> A summary must not invent a percentage improvement or a dataset size. The abstract gives neither. The reader who needs exact figures must consult the full paper and then record them with a fresh verification date.

### Author claims

The authors claim that the extra text from referenced pages had negligible overall influence. The word "overall" is important. It leaves room for cases where the extra text helped or hurt. The authors also claim that their deep learning prediction models outperformed earlier approaches.

### Own analysis

A negligible result for extra text is interesting because it challenges an intuitive assumption. More text seems like it should help. When it does not, one explanation is that the core signal is already present in the short NVD description. Another is that the extra text is noisy. A third is that the model cannot use long inputs well. The abstract does not choose among these explanations. A reader should look for the analysis in the full paper before accepting any one of them.

The result also has a practical consequence. If extra scraping does not improve prediction, then a simpler system that reads only the NVD description is cheaper and more stable. Simplicity is a virtue in security tooling because fewer moving parts means fewer failure modes.

---

## Limitations

### Visible from the verified record

The work is a preprint. The arXiv record lists no journal reference and no DOI. It cannot be cited as peer-reviewed on the basis of the checked metadata. The abstract also gives no quantitative results, so the strength of the improvement cannot be judged from the summary alone.

### Own analysis of further limits

A first limit is label quality. CVSS vectors are human assignments. A model trained on them reproduces human consistency and human disagreement. If the training labels are noisy, the ceiling on performance is low.

A second limit is version drift. CVSS has evolved through versions. A model trained on vectors from one version may not transfer to another. A reader should check which CVSS version or versions are used in the study. Since the abstract does not say, the vault does not assume one.

A third limit is the definition of state of the art. A comparison is only as fair as the baselines. Different papers use different datasets and splits. A reader should verify that the comparison uses the same data.

A fourth limit is scope. The paper predicts a vector from text. It does not decide whether a vulnerability is real, exploitable in a given environment, or being exploited in the wild. Severity scoring is only one input to a patch decision.

---

## Research Opportunities

The following ideas are the vault author's own analysis. They are not attributed to the paper's authors.

1. Version-aware prediction. Train and evaluate separately for each CVSS version, then test whether a model can adapt to a new version with few examples.
2. Calibration of predicted scores. A predicted severity should say how confident it is. A model that is wrong with high confidence is dangerous in a triage queue.
3. Temporal evaluation. Train on older vulnerabilities and test on newer ones. This measures whether the method works in the situation it is meant to support.
4. Source ablation. Compare models trained on different subsets of reference sources. The reported negligible overall effect may hide strong effects for particular source types.
5. Human-in-the-loop study. Measure whether a predicted vector helps an analyst make a faster or better decision, rather than only measuring agreement with past labels.
6. Reproducibility package. Publish the scraped text snapshot and the exact crawler configuration so that the classification of pages can be repeated.

A researcher can capture these ideas with `[[Research-Gap-Analysis-Template]]` and compare candidate methods with `[[Methodology-Comparison]]`.

---

## Related Work

- `[[Paper-ATT-CK-Framework]]` also studies a structured security framework. The two notes show a contrast. ATT&CK describes behavior; CVSS describes severity. Both depend on careful human labeling.
- `[[Paper-Malware-Detection-ML]]` applies machine learning to security. It also shows that a learned system can be attacked. A CVSS prediction model would face similar concerns if an attacker could influence the text it reads.
- `[[Paper-Threat-Intelligence-Review]]` covers the broader field that consumes vulnerability information.

The primary standards material for CVSS belongs in `12-Security-Standards-and-Frameworks/` and in the official FIRST specifications. This vault references those folders by path. It does not duplicate the standard here. A reader should treat FIRST as authoritative for metric definitions and this paper as a study about predicting those metrics.

---

## Practical Use in This Vault

This note supports three learning tasks. First, it is a compact example of a paper with a negative result. Students often expect research papers to report only success. Second, it shows why metadata verification matters. The title and author list are copied from the arXiv record, and the preprint status is stated. Third, it provides a bridge between vulnerability management and machine learning.

When using the result in a report, quote it cautiously. Write "the authors report a negligible overall influence of additional reference text" rather than "extra text does not help". The first sentence stays inside the evidence. The second overstates it.

---

## Reading Guide for the Full Paper

The abstract is compact. The following questions help a reader extract the detail that the summary deliberately leaves out.

1. Which CVSS version or versions label the training data? The abstract does not say. A model trained on one version may not transfer to another.
2. How were NVD reference URLs selected and filtered? The abstract says pages were classified by suitability and crawlability. The classes and counts belong in the full text.
3. What does crawlability mean operationally? A page that blocks automated requests is different from a page whose text is hard to parse.
4. How was the scraped text stored? Without an archived snapshot, the experiment cannot be repeated exactly. See `[[Research-Reproducibility-Checklist]]`.
5. What input representation feeds the deep learning model? The abstract says text is used, but not how it is tokenized or truncated.
6. What does the model predict: the full vector, individual metrics, or the final score? These are different tasks with different difficulty.
7. What are the baselines? The claim of outperforming the state of the art is only meaningful against clearly named earlier methods on the same data.
8. How was the data split? A random split can leak information across near-duplicate vulnerability descriptions. A temporal split better matches the intended use.
9. How is "negligible overall influence" measured? The word suggests an aggregate. It may hide strong effects for particular source types.
10. Were errors analyzed by metric? A model may predict some CVSS metric fields well and others poorly. An aggregate score can conceal that.

> [!note]+ Own guidance
>
> These questions are written by the vault author. They are not attributed to the paper's authors.

### Context for a 2026 reader

Vulnerability volume keeps rising, and scoring is a bottleneck. That makes prediction research practically interesting. At the same time, a predicted score is not an authoritative score. An organization that uses one for triage must understand the error rate and the cost of a wrong decision. A false low score can delay a critical patch.

The result about extra reference text has a second interpretation. It may say that the short NVD description already contains most of the signal. It may also say that current models are not good at using long noisy documents. The abstract does not distinguish these. A reader should look for an ablation study in the full paper.

One more caution concerns the word "open source intelligence". In security practice, that phrase has a broad meaning that includes many kinds of public collection. In this paper, the abstract ties it to web pages referenced by NVD. A reader should keep that narrow meaning when describing the work.

---

## References

- [Common Vulnerability Scoring System Prediction based on Open Source Intelligence Information Sources, arXiv:2210.02143](https://arxiv.org/abs/2210.02143) — Kuehn, Relke, Reuter. Accessed 2026-11-27.
- [arXiv API record for 2210.02143](https://export.arxiv.org/api/query?id_list=2210.02143) — arXiv. Accessed 2026-11-27.
- [FIRST — CVSS official specifications](https://www.first.org/cvss/) — Forum of Incident Response and Security Teams. Accessed 2026-11-27.
- [National Vulnerability Database](https://nvd.nist.gov/) — NIST. Accessed 2026-11-27.
