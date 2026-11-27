---
title: Methodology Comparison Template
module: References and Resources
category: Research Papers
resource_type: template
difficulty: Intermediate
status: ACTIVE
last_verified: 2026-11-27
tags:
  - methodology
  - research-method
  - comparison
  - template
url: https://www.prisma-statement.org/
related_modules:
  - 13-Security-Research-and-Case-Studies
  - 15-References-and-Resources
---

# Methodology Comparison Template

> [!info]+ Key idea
>
> This template compares how studies were conducted, not only what they concluded. It records design, sampling, data collection, analysis, and threats to validity, so a reader can judge whether results are comparable.

> [!note]+ Method before result
>
> Two papers can report different results because they used different methods. Comparing the numbers first often leads to a wrong conclusion. Compare the design first.

---

## 1. Purpose

A methodology comparison answers the question: how did the studies reach their results? This is different from a paper comparison matrix, which covers questions, data, and outcomes together. The methodology comparison zooms in on the research design.

Use it when planning your own study, when explaining why two papers disagree, or when reviewing the evidence behind a security claim. It is especially useful in cybersecurity because many studies use public datasets with different collection methods. A metric that looks comparable may not be comparable at all.

The template supports experimental, observational, survey, and design research. It does not force every study into an experiment mold. A survey paper and a lab experiment have different valid methods.

---

## 2. Dimensions of Method

Use the following columns for every study.

| Dimension | Question |
|---|---|
| Design type | Experiment, case study, survey, design paper, proof, or simulation |
| Research question | What the method was meant to answer |
| Units of analysis | Files, packets, hosts, users, incidents, or papers |
| Sampling | How cases were selected |
| Data collection | How data was gathered and by whom |
| Environment | Lab, production, simulated, or public dataset |
| Independent variables | What the researchers changed |
| Dependent variables | What they measured |
| Controls | What was held constant or used as a baseline |
| Analysis procedure | Statistical test, thematic coding, proofs, or model training |
| Validation | Replication, cross-checking, peer review, or artifact release |
| Threats to validity | What could make the conclusion wrong |

> [!important+] Record absence honestly
>
> If a study does not describe a dimension, write "not stated". Do not infer a method from a result. An inferred method is an assumption, not evidence.

---

## 3. Design Types

A clear comparison needs a shared vocabulary. The following short definitions are written by the vault author.

- Experiment. The researcher changes one or more conditions and measures the effect under controlled settings.
- Case study. The researcher examines one case or a small set of cases in depth.
- Survey. The researcher collects a structured view of a field, often from papers or practitioners.
- Design paper. The researcher proposes a new mechanism and evaluates whether it works.
- Proof. The researcher establishes a statement through formal reasoning.
- Simulation. The researcher runs a model of a system rather than the system itself.

A paper can combine types. A design paper may include an experiment. Record the combination rather than choosing one label.

---

## 4. Workflow

```mermaid
flowchart TD
  A["Select studies with related questions"] --> B["Identify the design type of each"]
  B --> C["Extract units sampling and environment"]
  C --> D["Extract variables and controls"]
  D --> E["Extract analysis procedure"]
  E --> F["List threats to validity"]
  F --> G["Judge comparability"]
  G --> H["Write the comparison"]
```

The judgment at node G is the output. Two studies are comparable when their units, environment, and measures are similar enough that a difference in result can be attributed to the factor of interest.

---

## 5. Comparability Test

Before comparing results, answer these questions.

1. Do the studies use the same unit of analysis? A result per packet is not a result per incident.
2. Do they use the same environment? A lab result does not transfer to a busy network without checking.
3. Do they use the same sampling rule? A random sample and a convenience sample support different claims.
4. Do they use the same definition of the measured thing? Detection rate means different things when the ground truth differs.
5. Do they use the same baseline? An improvement over a weak baseline is a smaller claim than an improvement over a strong one.
6. Do they account for the same threats to validity? A study that ignores a major threat gives weaker evidence.

If any answer is no, state the limitation before comparing numbers. This rule prevents misleading conclusions.

---

## 6. Template Table

Use the following structure with real studies. All entries are placeholders.

| Study | Design | Units | Sampling | Environment | Variables | Analysis | Validation | Threats |
|---|---|---|---|---|---|---|---|---|
| Study A | not set | not set | not set | not set | not set | not set | not set | not set |
| Study B | not set | not set | not set | not set | not set | not set | not set | not set |

> [!note]+ Illustrative only
>
> No real study is described here. Replace the rows with verified studies from this folder or from `13-Security-Research-and-Case-Studies/`.

---

## 7. Threats to Validity

A methodology comparison is incomplete without a validity section. Use four categories.

| Category | Meaning | Example question |
|---|---|---|
| Construct validity | Are the measures really measuring the intended thing | Does the metric capture security impact |
| Internal validity | Did the design support the causal claim | Could another factor explain the result |
| External validity | Do results generalize beyond the setting | Does the result hold on other devices |
| Reliability | Would the study produce the same result again | Are artifacts and procedures available |

These categories are general research terms. They are not quoted from a specific paper in this folder. A learner should use them as prompts.

> [!warning+] Do not turn a threat into an accusation
>
> Listing a threat to validity does not prove a study is wrong. It describes the boundary of its claim. A fair comparison states both the strength and the boundary.

---

## 8. Worked Exercise in This Folder

A useful exercise compares the methods behind three notes.

- `[[Paper-Sandbox-Isolation]]` is a design paper about a sandbox for native code. Its method centers on a verifier and runtime constraints.
- `[[Paper-ASLR-Effectiveness]]` is an evaluation paper about a defense. Its method centers on measuring effectiveness under attacker models.
- `[[Paper-Malware-Detection-ML]]` is an experimental paper that studies attack and defense together. Its method centers on generated adversarial examples and detector evaluation.

A methodology table will show that these papers do not produce directly comparable numbers. The first proposes a mechanism. The second evaluates a mechanism. The third compares adaptive strategies. The prose after the table should say that clearly.

`[[Paper-StackGuard]]` must not be used as a source for method details because its status is UNVERIFIED.

---

## 9. Writing the Comparison

A finished note should follow this order.

1. State why the studies are being compared.
2. List the dimensions used.
3. Present the table.
4. Explain each major difference in a short paragraph.
5. Apply the comparability test.
6. List threats to validity for each study.
7. State what conclusion the comparison supports and what it does not support.

Avoid a closing sentence that ranks studies without evidence. A comparison is a tool for judgment, not a substitute for it.

---

## 10. Relation to Other Templates

- `[[Paper-Comparison-Matrix]]` compares papers broadly. This note compares methods specifically.
- `[[Evaluation-Metric-Reference]]` helps interpret the measures listed in the dependent variable column.
- `[[Dataset-Catalog]]` helps record the source and provenance of data.
- `[[Research-Reproducibility-Checklist]]` expands the validation column.

The folder `13-Security-Research-and-Case-Studies/` is referenced by path. Notes in this domain are linked with `[[Note Name]]`.

---

## 11. Quality Checks

- Each study identifier is verified.
- Design types use the shared vocabulary.
- Missing fields say "not stated".
- Variables and controls are recorded separately.
- The comparability test is answered explicitly.
- Four validity categories are considered.
- Author claims are separated from the reader's judgment.
- The note states what cannot be concluded.

---

## Worked Comparison With Synthetic Studies

The following example shows how the table is used. Study A, Study B, and Study C are placeholders. No real paper is described.

| Study | Design | Units | Sampling | Environment | Variables | Analysis | Validation | Threats |
|---|---|---|---|---|---|---|---|---|
| Study A | experiment | placeholder | not set | lab | not set | not set | not set | not set |
| Study B | case study | placeholder | not set | production | not set | not set | not set | not set |
| Study C | survey | placeholder | not set | published papers | not set | not set | not set | not set |

The three rows are not directly comparable. Study A controls conditions but may not represent a real environment. Study B is realistic but cannot isolate a cause. Study C summarizes other work and produces no new measurement. A comparison that ignores these differences would be misleading.

### Writing the result

A short comparison based on this table would say the following. Study A supports a claim about a mechanism under controlled conditions. Study B supports a claim about practice in one setting. Study C supports a claim about the state of the literature. The three claims answer different questions. A report should cite each for the question it answers.

> [!note]+ Illustrative only
>
> This example contains no real study. Do not cite it as evidence.

---

## Selecting a Method for Your Own Study

A methodology comparison is also a design tool. Use the following sequence when choosing a method.

1. Write the question in one sentence.
2. Decide whether the question asks what happens, how it happens, or how often it happens.
3. Choose a design that can answer that form of question.
4. Identify the unit of analysis. Record it before collecting data.
5. State how cases will be selected. A convenience sample must be labeled as such.
6. Define the variables and the baseline.
7. Choose the analysis procedure before looking at the results.
8. List the expected threats to validity and plan how to reduce them.
9. Decide what artifacts will be released so that another reader can repeat the work.
10. Record the ethical boundary, especially if the work touches real systems or personal data.

This sequence prevents a common mistake. Researchers sometimes collect data first and choose the analysis afterward. That makes it easy to find a pattern that supports a preferred answer. The vault rules in `AGENTS.md` require accuracy and transparency, so the design must come first.

---

## Maintenance Notes

Update the comparison when a cited study gains a peer-reviewed version, when new artifacts appear, or when a dataset changes. Keep earlier rows with a note rather than deleting them. A reader may need to know how the evidence changed over time.

Notes in this domain are linked with `[[Note Name]]`. The folder `13-Security-Research-and-Case-Studies/` is referenced by path because it belongs to another module.

---

## References

- [PRISMA statement](https://www.prisma-statement.org/) — PRISMA. Accessed 2026-11-27.
- [Crossref REST API documentation](https://www.crossref.org/documentation/retrieve-metadata/rest-api/) — Crossref. Accessed 2026-11-27.
- [OpenAlex](https://openalex.org/) — OurResearch. Accessed 2026-11-27.
