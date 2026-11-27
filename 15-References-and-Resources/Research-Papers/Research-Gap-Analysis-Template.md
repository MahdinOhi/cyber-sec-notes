---
title: Research Gap Analysis Template
module: References and Resources
category: Research Papers
resource_type: template
difficulty: Intermediate
status: ACTIVE
last_verified: 2026-11-27
tags:
  - research-gap
  - research-method
  - template
  - literature-review
url: https://openalex.org/
related_modules:
  - 13-Security-Research-and-Case-Studies
  - 15-References-and-Resources
---

# Research Gap Analysis Template

> [!info]+ Key idea
>
> This template turns a set of observations about prior work into a clear statement of what is missing. It separates a real gap from a topic that simply interests the reader, and it checks that the proposed question is answerable.

> [!warning]+ A gap is not a complaint
>
> Saying that earlier work is imperfect is easy. A research gap must name a specific missing piece, show that the literature does not fill it, and state how a new study could fill it.

---

## 1. Purpose

A gap analysis is the bridge between reading and proposing. A literature review describes what exists. A gap analysis says what does not exist and why that absence matters. The output is a research question that a reader can defend.

This template is designed for cybersecurity research, where gaps often come from narrow datasets, old platforms, or missing attacker models. The template forces the reader to state the evidence for a gap. Without evidence, a gap statement is only a guess.

Use this template after `[[Literature-Review-Template]]` and `[[Paper-Comparison-Matrix]]`. Those two notes produce the material that a gap analysis consumes.

---

## 2. Types of Research Gaps

A gap can appear in several places. Naming the type makes the statement sharper.

| Gap type | Description | Example question shape |
|---|---|---|
| Knowledge gap | A fact or relationship has not been measured | Has X been measured in setting Y |
| Method gap | Existing methods cannot handle the case | Can method M be adapted to condition C |
| Data gap | No suitable dataset exists | Can a dataset with property P be built |
| Population gap | A group or device type is not studied | Does result R hold for device class D |
| Context gap | A result was shown in one environment only | Does R transfer from lab to production |
| Contradiction gap | Studies disagree under comparable conditions | Why do studies A and B disagree |
| Time gap | The world changed after the studies | Does R still hold under current conditions |

> [!note]+ Illustrative only
>
> The example shapes are generic. They are not claims about any specific paper in this folder.

---

## 3. Workflow

```mermaid
flowchart TD
  A["Start with a research interest"] --> B["Collect relevant papers"]
  B --> C["Map existing work by dimension"]
  C --> D["Locate missing cells or contradictions"]
  D --> E["State a candidate gap"]
  E --> F["Check that the gap is not already filled"]
  F --> G["Test whether the gap is answerable"]
  G --> H["Write the research question"]
```

The check at node F is essential. A gap often disappears once the reader finds a paper in a different venue. Search more than one index. Include standards and technical reports when the topic is applied.

---

## 4. Evidence for a Gap

A gap statement needs at least three pieces of evidence.

1. A statement about what prior work covers. Cite specific papers.
2. A statement about what prior work does not cover. Show the boundary.
3. A statement about why the absence matters. Connect it to a practical or theoretical need.

A weak gap statement has only the second piece. For example, "no study has examined X" is weak unless the reader shows that studies of related topics exist and that X is important.

Use a short table to hold the evidence.

| Evidence item | Source | What it shows |
|---|---|---|
| Coverage | Paper identifier | What is already studied |
| Boundary | Paper identifier | Where the study stops |
| Need | Official report or verified source | Why the missing case matters |
| Confirmation | Search record | That no other study fills the gap |

Every identifier in this table must come from a verified record. Do not invent a citation to make a gap look real.

---

## 5. Stating the Gap

Use a fixed sentence pattern for the first draft.

"Prior work has studied [topic] in [setting] using [method]. However, [specific missing element] has not been examined. This matters because [consequence]. We therefore ask [question]."

Each bracket must be filled with something specific. If a bracket cannot be filled, the gap is not ready.

### Refining the statement

A good gap statement is narrow enough to test. Compare the following.

- Too broad: "There is a lack of research on malware detection."
- Better: "Published detector evaluations rely on datasets with known family imbalance, and few report performance on newly appearing families."

The second statement names a subject, a problem, and a measurable consequence. It can be turned into a question.

---

## 6. Testing Answerability

A gap is useful only if a study can address it. Ask the following.

1. Can data be obtained legally and ethically?
2. Can the needed equipment or access be arranged?
3. Is the question small enough for the available time?
4. Is there a clear measure of success?
5. Would an answer change a decision or a design?
6. Does the question respect the ethical rules in `AGENTS.md`?

If the answer to any of the first three is no, narrow the question. If the answer to the fifth is no, the gap may be interesting but not useful.

Use `[[Evaluation-Metric-Reference]]` to choose a measure. Use `[[Methodology-Comparison]]` to select a method that fits the question.

---

## 7. Common Failure Modes

A first failure is the novelty trap. The reader declares a gap because no paper has the same title. Titles are not evidence. Search the concepts, not only the words.

A second failure is the invented gap. This happens when a reader wants a project and works backward to justify it. The evidence table prevents this. Fill it honestly, including searches that found no support for the claimed gap.

A third failure is the unfillable gap. Some gaps exist because the required data cannot be collected. A researcher can still study why the data is unavailable, but that is a different question.

A fourth failure is the stale gap. A gap statement based on a review from 2016 may have been filled in 2020. Check publication dates and search forward from the review. This matters for topics such as digital forensics and machine learning, both represented in this folder.

---

## 8. Connecting to This Vault

The following notes in this folder support a gap analysis.

- `[[Paper-Digital-Forensics-Challenges]]` explicitly outlines future research areas. It is a source of candidate gaps, but each candidate must be rechecked because the paper is from 2016.
- `[[Paper-Threat-Intelligence-Review]]` frames a field and points to later chapters. It helps define coverage.
- `[[Paper-ATT-CK-Framework]]` names open issues in three areas. Those are candidate gaps, stated by the authors.
- `[[Paper-Malware-Detection-ML]]` shows that a studied problem can change when the adversary adapts. This supports contradiction and time gaps.

A note in `13-Security-Research-and-Case-Studies/` is referenced by path because it belongs to another module.

---

## 9. Template Skeleton

Copy this block into a new note and replace every placeholder.

```text
# Gap Analysis: [topic]

## Interest
[One sentence describing the starting interest]

## Coverage found
[Summarize what prior work studies, with verified identifiers]

## Boundary found
[State where prior work stops]

## Candidate gap
[Type: knowledge, method, data, population, context, contradiction, time]
[One precise sentence naming the missing element]

## Evidence
[Table with coverage, boundary, need, and confirmation rows]

## Why it matters
[Practical or theoretical consequence]

## Answerability check
[Six questions from section 6, each answered]

## Research question
[One sentence]

## Next step
[Which method and metrics will be used]
```

The block is plain text because it is a skeleton, not executable code. A finished note must replace every bracket.

---

## 10. Quality Checks

- Every cited identifier is verified.
- The gap type is named.
- Evidence includes a search record.
- The consequence is stated.
- Answerability is checked.
- The research question is one sentence.
- Author claims are separated from the reader's analysis.
- The note does not claim novelty without a fresh search.

---

## Worked Example With a Synthetic Topic

The example below shows how a broad interest becomes a gap statement. The topic is generic. No paper is cited.

1. Interest: "I want to study detection of malicious behavior in connected devices."
2. Narrowed interest: "I want to study whether published detectors are evaluated on devices from more than one manufacturer."
3. Coverage: suppose verified studies evaluate detectors on a single vendor platform. Each identifier would be listed here.
4. Boundary: the studies report results on that platform and do not discuss cross-vendor transfer.
5. Need: a device ecosystem has multiple vendors with different hardware and software stacks.
6. Confirmation: a search of two indexes and one repository finds no study that fills the boundary.
7. Gap statement: "Prior work evaluates detectors on single-vendor platforms. Cross-vendor generalization has not been measured. This matters because a detector that works on one platform may fail on another."
8. Question: "How much does detection performance change when a model trained on one vendor's devices is tested on another's?"
9. Answerability: data from two vendors must be obtainable under clear terms. The ethical rules in `AGENTS.md` apply.
10. Next step: choose a method and metrics with `[[Methodology-Comparison]]` and `[[Evaluation-Metric-Reference]]`.

> [!warning]+ Illustrative only
>
> This example is a training exercise. The coverage and confirmation steps are described in words, not backed by real citations. A real gap analysis must fill them with verified records.

### Why the example works

The interest starts broad and becomes narrow. The gap names a missing measurement rather than a general lack of research. The question is answerable with data that could exist. The consequence is concrete. These four properties separate a useful gap from a vague complaint.

The example also shows that confirmation is a search result, not a feeling. A student must record where they searched and what they found. If the search is incomplete, the gap claim is weak.

---

## Review Cycle

A gap statement should be rechecked before a project starts and again before results are published. Work that was missing at the start may appear during the study. When that happens, the gap statement must be updated. A project that quietly changes its justification is hard to defend.

Use the following short checklist at each review point.

- Are all cited identifiers still verified?
- Has a new study filled the gap?
- Has a new dataset made the question easier to answer?
- Are the publication statuses still correct?
- Is the question still answerable with available resources?
- Does the stated consequence still matter?

Notes in this domain are linked with `[[Note Name]]`. The folder `13-Security-Research-and-Case-Studies/` is referenced by path because it belongs to another module.

---

## References

- [OpenAlex](https://openalex.org/) — OurResearch. Accessed 2026-11-27.
- [Crossref REST API documentation](https://www.crossref.org/documentation/retrieve-metadata/rest-api/) — Crossref. Accessed 2026-11-27.
- [PRISMA statement](https://www.prisma-statement.org/) — PRISMA. Accessed 2026-11-27.
