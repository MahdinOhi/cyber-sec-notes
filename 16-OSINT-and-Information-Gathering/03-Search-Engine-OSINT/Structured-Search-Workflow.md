---
title: Structured Search Workflow
aliases:
  - Structured Search Investigation
  - Search Investigation Workflow
tags:
  - osint
  - search-engine-osint
  - workflow
  - methodology
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Structured Search Workflow

> [!info]+ Key idea
>
> A structured workflow turns a question into a recorded chain of collection, verification, and reporting. The record matters as much as the finding because it lets another analyst check your reasoning.

> [!warning]+ Ethics boundary
>
> Use the workflow only for public, owned, synthetic, or authorized questions. Never structure a investigation around finding private data, credentials, or vulnerable third-party systems. Do not target private individuals.

## Fundamentals: what structure adds

A structured search workflow is a fixed sequence of steps for answering a question with public web sources. It starts with a requirement and ends with a report and an evidence record. Its purpose is not to make collection faster. Its purpose is to make the result repeatable, checkable, and appropriately cautious.

Unstructured searching fails in predictable ways. The researcher drifts from the question, collects interesting but irrelevant pages, forgets which query produced which result, and promotes a source claim into a conclusion. A structure prevents each of those failures by assigning a place to every decision.

The steps are:

1. Define the intelligence requirement.
2. Write a research question and subquestions.
3. Plan collection sources and stopping criteria.
4. Collect candidates with recorded queries.
5. Verify each source with a fixed ladder.
6. Correlate and assess confidence.
7. Write findings, limitations, and an evidence record.
8. Archive the evidence for later review.

Intelligence requirement means a statement of what the requester needs to know and why. The fundamentals module covers requirements in `01-OSINT-Fundamentals/Intelligence-Requirements.md` (path text, other module). This note applies the idea to search work: a requirement becomes one question with a clear scope.

Consider an authorized example. A requester asks when a foundation published a public policy. The requirement is framed as a date and a source. The research question is "What date did the foundation publish its 2026 release policy, and which primary source states it?" Subquestions cover the exact URL, an independent report, and any amendment. The plan names the engines and document repositories. The stopping criterion is "primary document found and date corroborated by one independent source." Once that is met, collection stops. The report states the date with confidence and limits, and the evidence record holds every query and source.

Stopping criteria are the most overlooked part. Without them, collection continues until the researcher feels satisfied, which is not a reliable standard. Define in advance what evidence would be enough and what would make you stop and report uncertainty. That decision protects both time and accuracy.

## Technical internals: the workflow as a pipeline

The diagram below shows the pipeline with its feedback loops.

```mermaid
flowchart TD
  A["Intelligence requirement"] --> B["Research question and subquestions"]
  B --> C["Collection plan and stopping criteria"]
  C --> D["Collect candidates with recorded queries"]
  D --> E["Verify each source"]
  E --> F["Correlate findings"]
  F --> G{"Question answered"}
  G -->|No| H["Refine question and plan"]
  H --> D
  G -->|Yes| I["Assess confidence"]
  I --> J["Write report and evidence record"]
  J --> K["Archive evidence"]
```

The loop from G back to H is essential. A question is often too broad or too narrow on the first attempt. Returning to the plan is a normal part of the work, not a failure. Record each iteration so the report can explain how the question changed. [[Multi-Engine-Workflow]] supplies the collection technique used at step D, and [[Search-Result-Verification]] supplies the ladder used at step E.

Each step produces an artifact. The requirement produces a scope note. The question produces a query list. The plan produces a source list and stopping criteria. Collection produces a result record. Verification produces a source record with confidence. Correlation produces a findings table. Reporting produces the final text and an evidence file. Keeping artifacts separate makes the chain auditable.

The evidence record is a structured table. Suggested columns are:

| Field | Purpose |
|---|---|
| Record ID | A short unique label for the item |
| Query ID | Links the item to the query that found it |
| Result URL | The exact URL displayed by the engine |
| Final URL | The address after redirects |
| Publisher | The organization that created the content |
| Source type | Primary, official secondary, independent, copy, or card |
| Observation | What you directly saw |
| Claim | What the source asserted |
| Corroboration | Independent support, or none found |
| Confidence | Rating with a reason |
| Limits | What the item cannot establish |
| Access time | Date and time with time zone |

This format extends the source record in [[Search-Result-Verification]] by linking each item to a query. [[Search-Query-Documentation]] defines the query record that the Query ID points to. Together they form a complete audit trail.

Hypothesis handling deserves a place in the structure. Write an initial expectation if you have one, then actively look for evidence against it. This is not a requirement to be neutral about ethics; it is a guard against confirmation bias. If the evidence contradicts the expectation, record the change. [[Search-Engine-Biases]] covers bias in the tools; hypothesis discipline covers bias in the researcher.

## Verification, reliability, and analysis

Verification inside the workflow is not a single action. It happens at collection, at source review, and again at correlation. Three checks keep it consistent:

- Collection check: did this result come from a recorded query under recorded conditions?
- Source check: is this the original publisher, and did I read the claim in context?
- Correlation check: is the corroborating source independent in publisher and collection method?

A source that fails any check is still useful as a lead but cannot carry a finding. Mark it as unverified and keep it in the record. Deleting failed sources hides the path you took and makes the report harder to audit.

Confidence assessment uses the evidence record. A finding with a primary source and one independent corroboration earns higher confidence than a finding with one copy. The reason matters more than the label. Write "high confidence: primary document on the official domain, date corroborated by an independent news report from a different newsroom." That sentence explains itself.

Correlation should be done in a table, not in prose. Put sources on rows and attributes on columns such as date, author, claim, scope, and timestamp type. Read down each column to see agreement and conflict. This is the same technique used for timelines in [[Archived-Content]] and for conflicts in [[Search-Result-Verification]].

Limitations are part of the analysis, not an appendix. For each finding, ask what the evidence cannot establish. A primary document proves what the organization stated, not that the statement was accurate. A news report proves that a newsroom reported something, not that the event happened exactly as described. An archive capture proves a crawl event, not a publication time. Writing these limits is what separates analysis from assertion.

The diagram below shows how evidence categories feed a final assessment.

```mermaid
flowchart TD
  A["Observed facts from results"] --> D["Correlation table"]
  B["Verified source claims"] --> D
  C["Archive and document evidence"] --> D
  D --> E["Agreement and conflict review"]
  E --> F["Confidence rating with reason"]
  F --> G["Findings with limitations"]
  G --> H["Report and evidence record"]
```

Each input keeps its category. The correlation table does not erase differences; it displays them. The confidence rating at F is a judgment, and the report must show the evidence that supports it.

## Practical implementation: a worked structure

Use a dedicated research browser profile and a local evidence file. Work only with public, owned, synthetic, or authorized material.

1. Write the requirement in one sentence.
2. Write one main question and up to three subquestions.
3. List the engines and repositories you will use.
4. Define stopping criteria in one sentence.
5. Write the canonical query and condition line.
6. Collect results and save each to the evidence record.
7. Verify each source with the ladder.
8. Fill the correlation table and assign confidence.
9. Write findings with limitations.
10. Archive the record and query notes.

A filled example for a synthetic exercise follows.

```text
Requirement: Establish the public publication date of the example foundation 2026 release policy.
Question: What date does the foundation's own page state, and which independent source corroborates it?
Subquestion 1: Is there an amendment to the policy?
Subquestion 2: Did a news outlet report the announcement?
Sources: Google, Bing, the foundation's official domain, one news archive.
Stopping criteria: primary document located, date read on the page, one independent corroboration found.
```

The requirement and question are narrow. The sources are named. The stopping criteria define success. This short plan prevents the most common failure: collecting broadly without knowing what would be enough.

The Python example below writes an evidence record to CSV from entries you supply. It does not search or collect anything. Code is marked NOT_TESTED; it is a structure demonstration.

```python
import csv

records = [
    {
        "record_id": "S1",
        "query_id": "Q1",
        "result_url": "https://example.com/docs/policy.pdf",
        "source_type": "primary",
        "claim": "Policy dated 2026-10-14",
        "corroboration": "news report from a different newsroom",
        "confidence": "high",
        "access_time": "2026-11-27T10:15:00Z",
    }
]

fields = list(records[0].keys())
with open("evidence-record.csv", "w", newline="", encoding="utf-8") as handle:
    writer = csv.DictWriter(handle, fieldnames=fields)
    writer.writeheader()
    writer.writerows(records)

print("Wrote", len(records), "records")
```

`csv.DictWriter` writes one row per record using the dictionary keys as headers. `newline=""` avoids blank lines on some systems. `encoding="utf-8"` keeps text portable. The record shown is illustrative and uses a reserved domain. In real work, fill every field from observations; never invent a corroboration or a confidence reason.

Illustrative output looks like the following.

```text
Wrote 1 records
```

Common errors include missing keys in later records, which `DictWriter` flags, and file permission problems. Keep the evidence file with the report so the audit trail survives.

## Advanced: iteration, scale, and OPSEC

Iteration is where structure pays off. When the evidence contradicts the question, refine the question and record why. When the stopping criteria cannot be met, report that explicitly: "primary source not located; finding limited to a single secondary report." A clean, honest stop is better than an endless search that produces no defensible conclusion.

At scale, use a query register with stable IDs and a source register with stable IDs. Link them with the Query ID column. Keep one folder per question with the plan, query log, evidence record, and report. This makes a later review possible months after the work. [[Search-Query-Documentation]] gives the query record format.

Automation should support the structure, not replace it. Scripts can normalize URLs, deduplicate results, and write CSV records. They cannot decide whether a source is primary or whether corroboration is independent. Keep those decisions human and record the reasoning. [[Multi-Engine-Workflow]] shows the collection side that feeds this structure.

Operational security is part of the plan. Searches reveal interests, so use a dedicated profile, separate accounts, and fixed settings. Do not log into personal services during research. [[Search-Engine-Privacy]] covers the implications. Document the research conditions so the work can be repeated under the same limits.

Final limitations: the structure cannot create evidence that does not exist publicly, it cannot remove bias from the tools, and it cannot prove that a source is truthful. It can only make the path from question to conclusion visible. That visibility is the point. A colleague who can follow your record can agree, disagree, or extend the work without guessing.

## Worked example: from requirement to report

This example uses an owned or reserved documentation domain. It follows the full workflow so the relationship between artifacts is visible.

The requirement from the requester is one sentence: establish what the foundation's own public page says about the date of its release policy. The scope is public organizational material. Private individuals are out of scope.

The main question asks for the date and the primary source. Two subquestions ask whether an amendment exists and whether a different publisher reported the announcement. The collection plan names three general engines, the organization's document library, and one archive. The stopping criterion is: primary page located, date read on that page, and one independent report checked.

Query Q1 combines the organization name with an exact phrase. It is run in three engines under fixed conditions. Two result URLs are retained as S1 and S2. Query Q2 restricts to the official domain and finds a PDF, retained as S3. Query Q3 searches the exact phrase without a domain restriction and finds a news article, retained as S4.

Each source receives a record. S1 is the official announcement and is primary. S2 is a copy on a partner domain and carries no independent weight. S3 is a PDF from the same publisher. S4 is a secondary report from a different newsroom that names S1 as its source. The evidence record links each source to its Query ID, so the path from question to source is visible.

Correlation shows that S1, S3, and S4 agree on the date. The archive check finds an older capture with a different date. This does not contradict the current finding; it shows that the page changed. The report records the current stated date and notes the earlier capture separately.

The finding uses four labeled parts. An observed fact records what the page displayed at access time. A source claim records the organization's statement. A corroborated finding records the newsroom's independent report. An analytical assessment assigns medium-high confidence to the statement about what the page said, and explicitly withholds judgment about the underlying event date.

The limits section names what the evidence cannot establish: exact publication time, why the page changed, and whether the policy took effect as stated. The evidence record and query log are archived with the report. [[Search-Query-Documentation]] provides the query format, and [[Search-Result-Verification]] provides the classification ladder.

## Common mistakes in structured work

The first mistake is writing the question after collecting. The question defines what is relevant. Collecting first produces a pile of interesting pages and no answer.

The second is setting no stopping criterion. Without one, collection continues until the researcher feels tired. That is not a defensible standard. Define what evidence is enough before starting.

The third is merging artifacts. Keep the query log, source record, and findings table separate. Mixing them makes it impossible to tell which claim came from which page.

The fourth is treating the plan as fixed. When evidence changes the question, revise it and assign a new question ID. Record the revision. Iteration is normal; silent iteration is not.

The fifth is skipping the limits section. Limits are part of the analysis. A finding without limits invites the reader to assume more than the evidence supports.

The sixth is assigning confidence without a reason. The reason is the substantive part. State which sources support the claim and how they are independent.

The seventh is keeping the record only in memory. Write it down at the time of collection. [[Multi-Engine-Workflow]] and [[Archived-Content]] depend on the same discipline.

## Additional depth: why artifacts stay separate

A structured workflow produces several artifacts because each answers a different question. The requirement states what the requester needs. The question states what you will try to establish. The query log states what you did. The source record states what you found and verified. The findings table states how the sources relate. The report states the conclusion and its limits. Mixing these into one running narrative makes it impossible to audit any one of them.

Consider a reviewer who doubts a finding. With separate artifacts, the reviewer follows the finding to a source ID, the source to a query ID, and the query to the conditions and access time. Each step is short and checkable. With a single narrative, the reviewer must reread everything and guess which sentence supports which claim. The extra files are not bureaucracy; they are the shortest path to an answer.

Stopping criteria deserve special emphasis because they are easy to skip. Write them before collection, in one sentence. A criterion such as "primary source found and date corroborated" is testable. A criterion such as "when I feel confident" is not. If you cannot meet the criterion, stop anyway and report why. An honest partial answer is more useful than an endless search. [[Search-Result-Verification]] explains how to label a single-source claim.

Iteration must be recorded. When a question changes, create a new question ID and link new queries to it. Keep the old queries in the register. This shows how the investigation evolved and prevents an early broad search from being mistaken for a later narrow one. [[Search-Query-Documentation]] gives the ID scheme.

Limits belong with findings, not in a separate appendix. Each finding should say what the evidence cannot establish. A primary page proves what the organization stated, not that the statement was accurate. An archive capture proves a crawl event, not a publication time. These limits are part of the analysis. [[Archived-Content]] gives the historical example.

Finally, the workflow does not remove bias from the tools. It makes bias visible by recording conditions and requiring disconfirming searches. [[Search-Engine-Biases]] covers that discipline. What the workflow can guarantee is visibility: another analyst can see the path from question to conclusion and decide whether to agree.

## Closing perspective

Structure is a habit of writing things down before they become convenient to forget. The plan, the query log, the source record, and the findings table each take a minute to fill in. That minute is what turns a search session into an investigation that someone else can check.

The workflow also makes uncertainty visible. When stopping criteria are not met, the report says so. When sources conflict, the table shows the conflict. When confidence is low, the reason is written beside the rating. None of these outcomes is a failure. They are the honest products of a method that does not promise more than the evidence provides.

Finally, the structure does not make the work mechanical. Judgment is still required at every step: which question is worth asking, which source is original, which corroboration is independent. [[Search-Result-Verification]] and [[Search-Engine-Biases]] supply the checks. The record simply makes those judgments inspectable.

## Key takeaways

- Start with a requirement, a narrow question, and stopping criteria.
- Keep an artifact for every step so the chain is auditable.
- Apply the same verification ladder to every source.
- Correlate in a table and write confidence with a reason.
- Record limitations with each finding, not in a separate afterthought.

## References

- [Verification Handbook](https://verificationhandbook.com/) — European Journalism Centre. Accessed 2026-11-27.
- [Google Search Central documentation](https://developers.google.com/search/docs) — Google. Accessed 2026-11-27.
- [DuckDuckGo help pages](https://duckduckgo.com/duckduckgo-help-pages/) — DuckDuckGo. Accessed 2026-11-27.
- [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110) — IETF. Accessed 2026-11-27.
- [Internet Archive](https://archive.org/) — Internet Archive. Accessed 2026-11-27.
- [Common Crawl](https://commoncrawl.org/) — Common Crawl. Accessed 2026-11-27.
