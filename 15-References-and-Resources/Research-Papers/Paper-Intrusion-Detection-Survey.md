---
title: Paper Summary - A Review of Federated Learning in Intrusion Detection Systems for IoT
module: References and Resources
category: Research Papers
resource_type: paper-summary
difficulty: Intermediate
status: ACTIVE
last_verified: 2026-11-27
tags:
  - research-paper
  - intrusion-detection
  - federated-learning
  - internet-of-things
  - preprint
  - review
url: https://arxiv.org/abs/2204.12443
related_modules:
  - 13-Security-Research-and-Case-Studies
  - 03-Network-Security
  - 15-References-and-Resources
---

# Paper Summary: A Review of Federated Learning in Intrusion Detection Systems for IoT

> [!info]+ Key idea
>
> This review describes both intrusion detection and federated learning, then groups current work that combines them. It highlights limits in existing studies and points to future directions, with a focus on the privacy and communication costs of centralized training.

> [!note]+ Source type
>
> This is a preprint on arXiv. The arXiv record was checked on 2026-11-27. It lists no journal reference and no DOI, and its comment says it was sent for publication. This note does not claim that peer review was completed. Read the full text from the official arXiv entry.

---

## Paper Information

| Field | Verified value |
|---|---|
| Title | A review of Federated Learning in Intrusion Detection Systems for IoT |
| Authors | Aitor Belenguer, Javier Navaridas, Jose A. Pascual |
| Year | 2022 |
| Posting date | 26 April 2022 for version 1, according to the arXiv record |
| Latest checked version | v2, updated 29 April 2022 |
| Venue | Not confirmed; the arXiv comment mentions a journal special issue submission |
| DOI | Not listed in the arXiv record |
| Identifier | arXiv:2204.12443v2 |
| Publication type | Preprint review article, peer review not confirmed |
| Verification source | arXiv API record, checked 2026-11-27 |
| Status in this vault | ACTIVE |

The word "review" in the title indicates a secondary source. It reports and categorizes other studies. It is not a new experiment by the authors. A learner should follow the citations to reach primary work.

---

## Background Needed Before Reading

An intrusion detection system is shortened to IDS. It is a tool that watches activity and looks for signs of attack. Some systems use signatures, which are patterns of known malicious behavior. Others use anomalies, which are deviations from a learned baseline. Modern systems often apply machine learning to classify network events.

IoT means Internet of Things. These are devices such as sensors, cameras, and controllers that connect to a network. Many have limited processing power and memory. That matters because a large detection model may be too expensive to run on the device itself.

Federated learning is a training method where several participants keep their data locally and share only model updates. A central coordinator combines the updates into a shared model. The intent is to avoid collecting raw data in one place. This can help privacy and reduce communication of large datasets. The abbreviation FL is common.

> [!note]+ Own analysis
>
> These definitions are written by the vault author for a beginner. They are not quotations from the paper. The paper's own abstract states that both technologies are described in detail, which the vault reports in the next section.

---

## Research Motivation

The abstract states a clear chain of motivation. Intrusion detection systems are becoming intelligent systems that analyze data to find anomalies. Deep learning makes more complex and effective models possible. But training those models can be computationally infeasible on most IoT devices.

Current approaches rely on powerful centralized servers. Those servers receive data from all parties. The abstract names three problems with that pattern. It violates basic privacy constraints. It affects response times. It raises operational costs because of large communication overheads.

Federated learning is presented as a response. Different agents collaboratively train a shared model without exposing their training data and without a compute-heavy central infrastructure. The paper then asks how federated learning has been applied to intrusion detection, and what limits remain.

This motivation is a good example of applied research framing. The authors do not propose that federated learning is always better. They identify a specific mismatch between model training needs and device constraints, then study whether the proposed technique fits.

---

## Core Contributions

The abstract lists the following contributions as author claims.

1. The paper describes intrusion detection and federated learning in detail.
2. It reviews and categorizes current scientific progress where the two fields meet.
3. It highlights limitations present in recent work.
4. It presents future directions for the technology.

The abstract also says the paper is nine pages with three figures and one table. That is a format detail, not a result.

### What a review contributes

A review contributes organization rather than a new dataset. Its value depends on scope and on how it groups the literature. A good review lets a reader answer three questions quickly. Which problems have been studied? Which methods have been tried? Which gaps remain? The abstract says this paper addresses all three.

Because the paper is a preprint, its categorization should be treated as a snapshot. A 2026 reader should check whether newer work has changed the picture. Use `[[Research-Gap-Analysis-Template]]` when extending a review.

---

## Technical Methodology

The abstract supports a description of the review process but not a full protocol. The vault does not invent search strings, venue lists, or counts of included papers.

1. Define the two fields. The authors describe intrusion detection and federated learning so that the review is readable by someone familiar with only one of them.
2. Collect work at the intersection. The review covers studies that apply federated learning to intrusion detection.
3. Categorize the work. The abstract says current progress is reviewed and categorized. It does not name the categories in the verified record.
4. Identify limitations. The authors report limitations in recent works.
5. State future directions. The final step proposes where the field should go.

```mermaid
flowchart TD
  A["Describe intrusion detection"] --> B["Describe federated learning"]
  B --> C["Collect work combining both"]
  C --> D["Categorize the collected studies"]
  D --> E["Identify limitations"]
  E --> F["Propose future directions"]
```

The diagram shows the review workflow described by the abstract. It does not add steps that are not stated. The reader can reuse this shape in `[[Literature-Review-Template]]`.

### General method cautions for a review

A review must state how papers were found. Without a search string and inclusion rules, the collection may be incomplete. A review must also separate the claims of the studies it cites from its own judgment. When this paper says a limitation exists, the reader should check whether the limitation was stated by the original authors or inferred by the reviewers.

Another caution concerns terminology. Federated learning has many variants. Some differ in how updates are aggregated. Others differ in how clients are selected. A review that groups them too coarsely can hide important differences. See `[[Methodology-Comparison]]` for a template that forces the distinctions to be explicit.

---

## Results

The verified abstract reports no numeric results. It reports that both technologies are described in detail, that progress is reviewed and categorized, that limitations are highlighted, and that future directions are presented. The vault does not claim a number of papers reviewed or a taxonomy size.

> [!warning]+ No invented counts
>
> Do not write "the paper reviews N studies" unless N comes from the full text. The abstract does not give N. The same rule applies to dataset names and accuracy figures cited inside the review.

### Author claims

The authors claim that limitations exist in recent works and that future directions can be drawn from them. This is a synthesis claim, not an experiment.

### Own analysis

The most useful result of a review is often the list of limitations. A single experiment shows what worked in one setting. A review can show what failed across many settings. For a learner, that is a stronger signal about where research effort is needed.

A second observation is about privacy. Federated learning keeps raw data local, but model updates can still leak information. A review of this field should include that risk. If the full paper discusses it, the reader will find the detail there. The vault does not assume the discussion exists.

---

## Limitations

### From the verified record

The work is a preprint. No journal reference or DOI was listed in the checked arXiv record. The comment says it was sent for publication, which does not confirm acceptance or review. The publication status must be checked again before formal citation.

### Own analysis of likely limitations

A first limit is speed of change. Federated learning and IoT detection both evolve quickly. A 2022 review may miss newer aggregation methods and newer attack datasets.

A second limit is scope. A review limited to one application area may not transfer to industrial control systems, mobile devices, or cloud environments. The title names IoT specifically.

A third limit is the difference between proposal and deployment. Many papers in this area evaluate on public datasets. Fewer test on real devices with real resource constraints. A reader should look for that distinction in the full paper.

A fourth limit is evaluation consistency. Studies in the review may use different datasets and metrics. A comparison that ignores those differences can be misleading. See `[[Evaluation-Metric-Reference]]`.

---

## Research Opportunities

The following ideas are the vault author's own analysis. They are not attributed to the authors.

1. Standardized benchmarks. Evaluate federated intrusion detection on a shared dataset with a shared split and a shared metric.
2. Device-level cost measurement. Report memory, energy, and training time on actual IoT hardware rather than on a server.
3. Privacy of updates. Test whether model updates leak information about a participant's local data and measure the protection that aggregation provides.
4. Robust aggregation. Study how the system behaves when some participants are malicious or unreliable.
5. Communication efficiency. Measure how much data is exchanged and how the system behaves on slow links.
6. Concept drift. Test whether the shared model adapts when attack patterns change over time.

Each idea can be turned into a plan with `[[Research-Gap-Analysis-Template]]`.

---

## Related Work

- `[[Paper-Malware-Detection-ML]]` also applies machine learning to security and studies adversarial behavior. The two notes show that a learned detector has its own attack surface.
- `[[Paper-Privacy-Preserving-ML]]` covers formal privacy for learning. It complements the privacy claims of federated learning.
- `[[Paper-Threat-Intelligence-Review]]` is another review in the same folder. Comparing the two helps a reader learn how topic scope changes a review.

The vault folder `03-Network-Security/` is referenced by path because it belongs to another module. Notes inside this folder are linked with `[[Note Name]]`.

---

## Practical Use in This Vault

A learner can use this note in three ways. First, use it as an example of a review of an emerging topic. Second, use it to understand why centralized data collection is problematic in IoT settings. Third, use the future directions as a source of project ideas for `13-Security-Research-and-Case-Studies/`.

When citing the paper, write "the authors review and categorize work on federated learning for intrusion detection" and state that the source is a preprint. Do not describe it as a peer-reviewed survey.

---

## Reading Guide for the Full Paper

The abstract gives the structure but not the categories. A reader should extract the following from the full text.

1. How were the reviewed studies collected? A review without a search protocol may miss work.
2. What categories are used to group the studies? The abstract says the work is categorized but does not name the groups.
3. Does the review distinguish simulation from real-device evaluation? That distinction changes the strength of a result.
4. Which datasets recur across the studies? Shared datasets make comparison easier but can hide shared biases.
5. Are privacy claims about federated learning examined critically? Model updates can still leak information.
6. Which aggregation methods are covered? Different methods give different robustness and privacy properties.
7. Are malicious participants considered? A review of a distributed method should address insider risk.
8. What limitations are attributed to the original authors, and which are the reviewers' own? The two must be labeled separately.
9. Are future directions tied to specific evidence? A direction based on one paper is weaker than one based on several.
10. Does the review state its own publication status clearly? The checked record shows a preprint with a submission comment.

> [!note]+ Own guidance
>
> These questions are written by the vault author. They are a reading aid.

### Context for a 2026 reader

Federated learning moved quickly after 2022. A reader should treat this review as a map of an early stage of the field. Newer work may address many of the limitations the authors found. That does not reduce the value of the review. It makes it a useful baseline for a before-and-after comparison.

The broader lesson is about the cost of centralization. A centralized detector can see all data, which is useful for accuracy. It also creates privacy and communication costs. Federated learning trades some central visibility for local control. The trade is not free, and a good study measures both sides.

For this vault, the note also demonstrates how to describe a preprint honestly. The arXiv comment mentions a submission to a journal special issue. That is not confirmation of acceptance. The vault therefore labels the work as a preprint review. This is the same rule applied to other preprints in the folder, such as `[[Paper-ATT-CK-Framework]]`.

---

## Additional Context on Review Quality

A review of an emerging topic has a special duty to define its terms. Federated learning has many variants, and intrusion detection has many deployment settings. A review that blends them can produce conclusions that apply to none of them. A reader should check whether the paper keeps the variants separate or treats them as one technique.

The abstract names three problems with centralized training: privacy, response time, and communication cost. These problems have different solutions. Privacy may be addressed by keeping data local. Response time may be addressed by moving inference closer to the device. Communication cost may be addressed by compressing updates. A study that solves one does not automatically solve the others. The vault author's analysis here is a reminder to read claims at that level of detail.

For a learner, the review is also a source of questions rather than answers. The future directions section can be mined with `[[Research-Gap-Analysis-Template]]`. Each direction must be rechecked against newer literature before it is treated as an open problem. A gap that was open in 2022 may be closed now.

> [!note]+ Own analysis
>
> This section is written by the vault author. It does not add claims to the authors' review.

---

## References

- [A review of Federated Learning in Intrusion Detection Systems for IoT, arXiv:2204.12443](https://arxiv.org/abs/2204.12443) — Belenguer, Navaridas, Pascual. Accessed 2026-11-27.
- [arXiv API record for 2204.12443](https://export.arxiv.org/api/query?id_list=2204.12443) — arXiv. Accessed 2026-11-27.
- [NIST — Internet of Things baseline](https://www.nist.gov/programs-projects/nist-cybersecurity-iot-program) — NIST. Accessed 2026-11-27.
