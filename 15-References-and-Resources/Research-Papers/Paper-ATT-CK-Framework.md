---
title: Paper Summary - MITRE ATT&CK State of the Art and Way Forward
module: References and Resources
category: Research Papers
resource_type: paper-summary
difficulty: Intermediate
status: ACTIVE
last_verified: 2026-11-27
tags:
  - research-paper
  - threat-intelligence
  - attack-framework
  - survey
  - preprint
url: https://arxiv.org/abs/2308.14016
related_modules:
  - 13-Security-Research-and-Case-Studies
  - 03-Network-Security
  - 15-References-and-Resources
---

# Paper Summary: MITRE ATT&CK State of the Art and Way Forward

> [!info]+ Key idea
>
> This paper reviews more than fifty research works that use the MITRE ATT&CK framework. It groups them by use case, application scenario, method, and use of extra data, then names open problems for ATT&CK, risk analysis, and cyber threat intelligence.

> [!note]+ Source type
>
> This is a preprint posted on arXiv. The arXiv record was checked on 2026-11-27. No journal reference or DOI was listed in that record, so this note does not claim peer-reviewed publication. Read the full text only from the official arXiv entry linked at the end.

---

## Paper Information

| Field | Verified value |
|---|---|
| Title | MITRE ATT&CK: State of the Art and Way Forward |
| Authors | Bader Al-Sada, Alireza Sadighian, Gabriele Oligeri |
| Year | 2023 |
| Posting date | 27 August 2023, according to the arXiv record |
| Venue | Not stated in the arXiv record; treated as a preprint |
| DOI | Not listed in the arXiv record |
| Identifier | arXiv:2308.14016v1 |
| Publication type | Preprint, not confirmed as peer-reviewed |
| Verification source | arXiv API record, checked 2026-11-27 |
| Status in this vault | ACTIVE |

The table contains only fields that were confirmed. Empty or absent fields are written as `Not stated` rather than filled with a guess. This matters because a survey about ATT&CK is easy to misattribute. The name MITRE appears in the title, but MITRE is not listed as an author in the verified record. The authors are three researchers whose names appear in the arXiv metadata.

---

## Research Motivation

The ATT&CK framework is a public knowledge base of adversary behavior. ATT&CK stands for Adversarial Tactics, Techniques, and Common Knowledge. It describes what an adversary tries to achieve (tactics) and how the adversary achieves it (techniques). A technique is a concrete method, such as phishing for initial access or dumping credentials for collection. The framework is built from real-world observations, and it is organized into matrices that map techniques to tactics.

The paper's motivation is stated in its abstract. The authors say that ATT&CK has been used as a foundation for threat modelling in government, academia, and industry. Threat modelling, in this context, means building a structured description of how an attacker operates so that defenses can be planned against specific behaviors rather than against vague fears. The authors then state that, to their knowledge, no earlier work had collected and studied the whole body of research that uses ATT&CK.

This motivation is important for a learner. A framework can become popular faster than the evidence about how it is used. Practitioners may cite ATT&CK because it is familiar, not because it was applied carefully. Researchers may use ATT&CK matrices as labels without checking whether the mapping is sound. A survey that collects and classifies that work gives the community a mirror. It shows what people actually do with the framework.

The wider motivation also comes from the problem of comparability. When one team uses ATT&CK to label alerts and another team uses it to plan red-team exercises, both claim to use the same framework. Yet their goals, data, and methods differ. Without a classification of the literature, a reader cannot tell which results transfer to which setting. The paper addresses that gap by organizing existing contributions.

> [!note]+ Own analysis
>
> The paragraphs above explain why a literature survey of a framework is useful. They are the vault author's analysis of the stated motivation. They are not quoted from the paper, and they do not add factual claims about the paper's experiments.

---

## Core Contributions

The abstract states three contributions. These are the author claims, reported as the authors present them.

First, the authors say they select and inspect more than fifty major research contributions. The word "major" is their qualifier. The abstract does not list the selection criteria in full, so a reader should check the full paper before treating the set as complete or representative.

Second, the authors say they conduct a detailed analysis of the methodology and objectives of those contributions in relation to ATT&CK. This means they look at both why a paper uses the framework and how the paper uses it. The distinction matters. A paper that maps malware samples to techniques has a different design from a paper that asks analysts to rate the clarity of technique names.

Third, the authors say they provide a categorization of the identified papers. The categories named in the abstract are use cases, application scenarios, adopted methodologies, and the use of additional data. The phrase "additional data" means data beyond the ATT&CK framework itself, such as logs, threat reports, vulnerability records, or incident case files.

Finally, the authors say they discuss open issues and future research directions. The abstract names three areas: the ATT&CK framework itself, risk analysis, and cyber-threat intelligence at large.

### What the contributions mean for a reader

A categorization is not a ranking. The paper, as described by its abstract, does not claim that one use of ATT&CK is correct and another is wrong. It claims that uses can be grouped. That is a modest but useful contribution. A student who understands the groups can ask better questions of any new paper: which use case is this? Which scenario? Which method? What extra data does it need?

The focus on additional data is especially valuable. A framework is a structure, not a source of measurements. To produce a result, a researcher must feed the structure with observations. Those observations come from somewhere, and their quality determines the quality of the result. A survey that tracks which extra data sets are used helps the reader see where evidence is thin.

---

## Technical Methodology

The abstract gives a high-level method but not the full protocol. The authors say they select and inspect contributions, analyze their methodology and objectives, and categorize them. The vault does not invent further steps. This section explains what each named step involves in general research practice and marks the boundary between what the paper states and what the reader must verify.

1. Selection of contributions. A survey must define which papers are in scope. Common criteria include a time window, a list of venues, a search string, and a rule for excluding duplicates. The abstract says more than fifty contributions were selected. It does not give the search string. A careful reader checks the full paper for the search protocol and the inclusion rules.
2. Inspection of methodology and objectives. This step records what each paper tried to do and how it tried to do it. In an ATT&CK context, objectives might include detection engineering, adversary emulation, alert labeling, or risk assessment. Methods might include case studies, experiments with log data, expert interviews, or mapping exercises.
3. Categorization. The four named dimensions become the axes of the classification. A paper can appear under more than one axis. For example, a study of detection rules may be a use case, may apply to an enterprise scenario, may use a rule-generation method, and may rely on extra telemetry.
4. Discussion of open issues. The final step moves from description to interpretation. The authors say they identify open issues and future directions in three areas.

```mermaid
flowchart TD
  A["Collect research works that mention ATT&CK"] --> B["Apply inclusion and exclusion rules"]
  B --> C["Record each objective"]
  C --> D["Record each method"]
  D --> E["Note any additional data used"]
  E --> F["Group the works by four dimensions"]
  F --> G["Discuss open issues and future work"]
```

The diagram shows the workflow described by the abstract. It does not add unpublished detail. The first two nodes represent a selection stage; the middle nodes represent the recording stage; the last two nodes represent synthesis. A reader can use the same shape when conducting a small literature review with `[[Literature-Review-Template]]`.

### A caution about survey method

A survey is a secondary source. It reports what other papers say. It does not independently verify every result of those papers. When a survey says that a method works, the claim is inherited from the original study. The reader should follow the citation to the original paper before relying on the result. This rule applies to this paper as much as to any other survey. See `[[Citation-Management-Guide]]` for keeping track of primary and secondary sources.

---

## Results

The abstract does not report numerical results. It reports the outcome of the review as a set of organized findings and a discussion of open issues. The vault therefore makes no claim about counts per category, effect sizes, or performance numbers. The result that can be stated safely is that the authors produced a classification of more than fifty works along four dimensions and identified future directions in three areas.

> [!warning]+ Do not invent numbers
>
> A summary must not turn "more than fifty contributions" into an exact count. It must not assign percentages to categories that are not given in the verified source. If a reader needs those values, the full paper must be consulted and the values then recorded with a new verification date.

### Author claims in the abstract

The authors say that no previous work had, to their knowledge, devoted itself to a comprehensive collection and study of ATT&CK research. This is a claim about the literature, and the phrase "to the best of our knowledge" is a hedge. The vault reports it as their claim, not as an established fact.

The authors say the categorization covers use cases, application scenarios, methodologies, and additional data. They say the discussion covers open issues in ATT&CK, risk analysis, and cyber threat intelligence.

### Own analysis of the result

A classification result is useful when it changes how a reader searches. After reading this survey, a student should be able to place a new ATT&CK paper into the four dimensions quickly. If a paper does not fit, that is a signal. It may use a framework in a way the survey did not anticipate, or it may be outside the survey's scope. Either way, the classification has done useful work.

---

## Limitations

### Limitations visible from the verified record

The verified arXiv record does not list a journal reference or DOI. The work is therefore treated as a preprint. Preprints have not necessarily passed peer review. The reader should not describe this paper as peer-reviewed in another document.

The abstract is short and does not give the full selection protocol. A survey that does not show its search string and inclusion rules cannot be fully reproduced from the abstract alone. The vault does not claim that the full paper lacks these details. It only says the abstract does not supply them.

### Own analysis of likely limitations

Every survey of a popular framework faces the same risks. The first risk is time. A survey published in 2023 reflects the literature available before that date. ATT&CK and the research around it keep changing, so a 2026 reader must treat the classification as a snapshot. The second risk is coverage. Work published in non-English venues, in industry reports, or behind paywalls may be missed. The third risk is classification bias. Once a researcher chooses four dimensions, unusual papers are forced into them or dropped.

A fourth risk is the gap between framework use and framework validation. A paper can use ATT&CK correctly as a label set without testing whether the labels are accurate. A survey of usage can accidentally give the impression that frequency of use equals correctness of use. The reader should separate the two questions.

---

## Research Opportunities

The paper names open issues in three areas. The vault does not expand those into specific named projects, because the abstract does not. The following opportunities are the vault author's own analysis, built from the general problems that a survey of this kind exposes.

1. Reproducible mapping studies. A researcher can publish the exact procedure used to map an observation to a technique. This turns a subjective judgment into a repeatable step. It also allows disagreement between analysts to be measured.
2. Coverage measurement. A researcher can ask which tactics and techniques are well represented in public datasets and which are rare. Rare techniques are where detection research is weakest.
3. Version-aware research. ATT&CK changes over time. A study that uses a technique identifier should record the framework version. A version-aware survey could show how the literature tracks framework updates.
4. Cross-domain transfer. A method developed for enterprise logs may not transfer to industrial control systems. A study can test which parts of an ATT&CK-based method are domain-independent.
5. Risk analysis integration. The abstract mentions risk analysis as an open area. A concrete project could connect technique-level observations to an organization's risk register and test whether the connection changes decisions.

Each of these opportunities can be turned into a research question with `[[Research-Gap-Analysis-Template]]`.

---

## Related Work

The paper itself is related to three other notes in this folder.

- `[[Paper-Threat-Intelligence-Review]]` covers the broader field of cyber threat intelligence. The ATT&CK survey names threat intelligence as one of its open-issue areas, so the two notes form a natural pair.
- `[[Paper-CVSS-Metrics]]` deals with vulnerability scoring. Both ATT&CK and CVSS are structured ways of describing security facts, but they answer different questions. ATT&CK describes adversary behavior. CVSS describes vulnerability severity.
- `[[Paper-Intrusion-Detection-Survey]]` is another survey. Comparing the two helps a reader learn how survey design changes the result. Use `[[Paper-Comparison-Matrix]]` for that exercise.

The framework itself is documented by MITRE, not by this paper. A reader who needs the authoritative definition should consult the official MITRE ATT&CK website rather than a secondary summary. This vault keeps the distinction clear: MITRE publishes the framework; the authors of this paper study how researchers use it.

---

## Practical Use in This Vault

A learner can use this note in three ways. First, treat it as an example of a survey abstract. Read the abstract, list the contributions, and then check whether the list is supported by the wording. This is a small exercise in critical reading. Second, use the four classification dimensions as questions when reading any ATT&CK-based paper in `13-Security-Research-and-Case-Studies/`. Third, note the verification lesson. A popular framework does not guarantee that every paper about it has verified metadata.

The related vault folders are referenced by path, not by internal link, because they belong to other modules. The notes inside this folder are linked with `[[Note Name]]` because they are in the same domain inventory.

---

## Reading Guide for the Full Paper

The verified abstract gives a map but not the detail. A reader who opens the full text should ask the following questions. Each question targets a specific claim made in the abstract, so the answer can be checked directly.

1. What exact inclusion and exclusion rules selected the "more than fifty" contributions? A survey without explicit rules may reflect the authors' reading habits rather than the field.
2. What time window covers the selected works? A survey posted in 2023 may stop much earlier, which changes how a 2026 reader should use it.
3. How are the four dimensions defined? The abstract names use cases, application scenarios, methodologies, and additional data. The full text must say what counts as a use case and what counts as a scenario.
4. Can one paper occupy several categories? The answer affects how totals are counted. A paper that appears in three groups cannot be added to a single total without double counting.
5. What additional data sources recur? If most works use the same log corpus, the apparent breadth of the field is narrower than it looks.
6. Does the analysis judge quality or only describe? A survey that describes without evaluating cannot tell a reader which method is better.
7. Which ATT&CK version does the work assume? Technique identifiers and names change between releases. A mapping made against one version may not match another.
8. What open issues belong to each of the three named areas? The abstract groups framework, risk analysis, and threat intelligence together. The full text should separate them.
9. Are the authors' "to the best of our knowledge" claims supported by a documented search? This phrase is a hedge, not evidence.
10. Does the survey cite primary papers for each claim about a method? A secondary summary should be traceable back to the original study.

> [!note]+ Own guidance
>
> These questions are written by the vault author. They are a reading aid. They do not assert that the full paper fails any check.

### Context for a 2026 reader

A survey of a framework is a snapshot. ATT&CK changes as new adversary behavior is observed. A reader in 2026 should expect the framework to have more techniques and more structured domains than a 2023 survey could cover. That does not make the survey wrong. It means the classification must be applied to the version the reader is using.

There is also a difference between studying a framework and validating it. The paper's title says "State of the Art and Way Forward", which suggests both description and agenda. A reader should separate the two. Description can be checked against the cited works. An agenda is a judgment and can be debated.

For practical work, the most durable part of this paper is the four-dimensional question set. A student can apply it to any new ATT&CK paper even if the classifications themselves age. That is why this summary keeps the dimensions in the core contributions section rather than in a temporary list of findings.

---

## References

- [MITRE ATT&CK: State of the Art and Way Forward, arXiv:2308.14016](https://arxiv.org/abs/2308.14016) — Al-Sada, Sadighian, Oligeri. Accessed 2026-11-27.
- [arXiv API record for 2308.14016](https://export.arxiv.org/api/query?id_list=2308.14016) — arXiv. Accessed 2026-11-27.
- [MITRE ATT&CK official website](https://attack.mitre.org/) — The MITRE Corporation. Accessed 2026-11-27.
