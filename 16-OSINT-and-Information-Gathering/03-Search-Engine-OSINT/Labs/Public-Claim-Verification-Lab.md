---
title: Public Claim Verification Lab
aliases:
  - Claim Verification Lab
tags:
  - osint
  - search-engine-osint
  - lab
  - verification
type: lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Public Claim Verification Lab

> [!info]+ Key idea
>
> In this lab you take one narrow public claim, trace it to its original publisher, test whether corroboration is independent, and write a finding with a confidence rating and explicit limits.

> [!warning]+ Ethics boundary
>
> Use the synthetic source set supplied here or sources you own. Do not build a claim file about a private individual. Do not collect personal data, credentials, or private documents during this exercise.

## Objective

Verify one specific claim about an organization using a structured source record. Classify each source as primary, official secondary, independent secondary, copy, or card. Decide which sources can corroborate the claim and which cannot. Assign a confidence rating with a reason, then write a short finding that separates observation, source claim, corroborated finding, and analytical assessment.

By the end of the lab you can:

1. Turn a broad question into one narrow, checkable claim.
2. Build a source record with dates and publishers.
3. Detect copies and shared upstream sources.
4. Assign confidence with a stated reason.
5. Write a finding that does not overstate the evidence.

## Difficulty

Intermediate. The lab is reasoning-heavy rather than tool-heavy. You need a text editor and careful reading. No live searching is required if you use the synthetic set.

## Prerequisites

- Read [[Search-Result-Verification]] and [[Search-Engine-Biases]].
- Read [[Structured-Search-Workflow]] for the evidence record format.
- Read [[Public-Document-Discovery]] for primary sources.
- Understand the five evidence categories: observed fact, source claim, corroborated finding, analytical assessment, and unverified assumption.

## Required Tools

- A text editor for the source table and finding.
- Optional: a browser for searching an owned or authorized public source set.
- Optional: Python 3.11 or later for the corroboration-count step.

## Environment Setup

Create a lab folder with two files: `source-table.md` and `finding.md`. Copy the header below into the source table.

```text
LAB: Public Claim Verification
Claim under test: <one narrow statement>
Question ID: RQ1
Access date: 2026-11-27
Evidence categories: observed fact, source claim, corroborated finding, assessment, assumption
```

Write the claim as one sentence with a subject, a fact, and a date where relevant. A claim such as "the foundation is trustworthy" cannot be verified in this lab. A claim such as "the foundation's public page states that the policy was published on 2026-10-14" can be checked.

## Scope and Authorization

The default source set in this lab is synthetic. It describes fictional documents on reserved domains and contains no real personal data. If you choose to use live sources, restrict them to a domain you own or a public organizational source you are authorized to research. Do not include private individuals. Do not collect personal information that the claim does not require. Do not contact or interact with any source beyond reading it.

## Procedure

1. Write one narrow claim under test.
2. Read each supplied source description and record its publisher, date, and URL.
3. Label each source type: primary, official secondary, independent secondary, copy, or card.
4. Record the exact text that supports or contradicts the claim.
5. Identify which sources share an upstream origin.
6. Decide which sources are independent for this specific claim.
7. Assign a confidence rating with a one-line reason.
8. Write a finding using the four evidence categories.
9. List what the evidence cannot establish.
10. Archive both files with access times.

The procedure is shown below.

```mermaid
flowchart TD
  A["Narrow claim under test"] --> B["Record each source"]
  B --> C["Classify source type"]
  C --> D["Identify shared upstream origin"]
  D --> E["Decide independence"]
  E --> F["Assign confidence with reason"]
  F --> G["Write finding with limits"]
  G --> H["Archive source table and finding"]
```

The decision at E is the core of the lab. A source count is not a corroboration count. Two sources that repeat one press release are one source for the underlying claim.

### Synthetic source set

The following items are invented training data. They are not real pages and must not be cited as real sources.

```text
S1 — Primary page
Publisher: Example Foundation, official domain example.com
Displayed text: "Release policy published 2026-10-14."
Page metadata date: 2026-10-14
Type: primary

S2 — News report
Publisher: Example News, domain example.org
Text: "The foundation published its release policy on 2026-10-14, according to its website."
Publication date: 2026-10-15
Type: independent secondary if the newsroom read the page itself

S3 — Forum copy
Publisher: Example Forum, domain example.net
Text: copy of the S1 sentence with no attribution
Publication date: 2026-10-20
Type: copy

S4 — Archived page
Provider: an archive service
Capture timestamp: 2025-06-01T12:00:00Z
Displayed text: "Release policy published 2025-04-10."
Type: historical capture of a primary page
```

Use this set as supplied, or replace it with sources you are authorized to examine. If you replace it, keep the same source types so the reasoning exercise stays intact.

## Commands and Code

The lab is primarily a reasoning exercise. The optional Python step counts distinct publishers among sources you marked as supporting the claim. It does not search the web and it uses only synthetic data. Code is marked NOT_TESTED.

```python
sources = [
    {"id": "S1", "publisher": "Example Foundation", "supports": True, "independent": True},
    {"id": "S2", "publisher": "Example News", "supports": True, "independent": True},
    {"id": "S3", "publisher": "Example Forum", "supports": True, "independent": False},
    {"id": "S4", "publisher": "Example Foundation", "supports": False, "independent": True},
]

supporting = [s for s in sources if s["supports"]]
independent_support = [s for s in supporting if s["independent"]]
publishers = {s["publisher"] for s in independent_support}

print("Supporting sources:", len(supporting))
print("Independent supporting sources:", len(independent_support))
print("Distinct independent publishers:", len(publishers))
print("Publisher names:", sorted(publishers))
```

The list contains synthetic source records. The first comprehension keeps sources that support the claim. The second keeps only those marked independent. The set comprehension counts distinct publishers, which is a better corroboration measure than a raw source count. `S3` is excluded because it is a copy. `S4` is excluded because it does not support the claim.

Illustrative output looks like the following.

```text
Supporting sources: 3
Independent supporting sources: 2
Distinct independent publishers: 2
Publisher names: ['Example Foundation', 'Example News']
```

The output shows why raw counts mislead. Three sources support the claim, but one is a copy. Two independent publishers support it. Whether those two are genuinely independent depends on whether the newsroom read the page itself or repeated another report; record that judgment with a reason.

If you prefer a plain-text table, use this structure in `source-table.md`.

```text
ID | Publisher | Date | Type | Supports claim | Independent | Exact text
```

Fill one row per source. Leave the independence cell blank until you have traced the upstream origin.

## Expected Output

Your outputs are a completed source table and a short finding. The finding must include at least one observed fact, one source claim, one corroborated finding or a statement that corroboration was not found, one analytical assessment, and one list of limits.

Illustrative finding based only on the synthetic set:

```text
Observed fact: S1 displayed the text "Release policy published 2026-10-14" with a metadata date of 2026-10-14.
Source claim: The foundation states that the policy was published on 2026-10-14.
Corroborated finding: A second publisher, Example News, reported the same date on 2026-10-15. If the newsroom read the official page directly, this is independent corroboration of the reported date.
Analytical assessment: Confidence is medium-high for the statement that the foundation published a page carrying that date, because a primary page and one potentially independent report agree.
Limits: The exact moment of publication is not proven. A page metadata date can differ from an editorial decision. S4 shows an earlier version with a different date, so the page changed at some point between the 2025 capture and the 2026 state. S3 is a copy and adds no support.
```

Your finding must use sources you actually examined. Do not present the synthetic example as a real investigation.

## Interpretation

### Why the level of the claim matters

Verification is always verification of a specific statement. A broad claim such as "the foundation is reliable" cannot be settled with four source records. A narrow claim such as "the foundation's page displayed this date at this access time" can be. Choosing the narrow version is not a trick. It is the only way to match evidence to conclusion.

Notice how S4 changes the question without disproving the claim. It shows that an older page carried a different date. The current page may still say what you recorded. The correct finding describes both states and leaves the interval between them undefined. A researcher who ignored S4 would write a simpler but less accurate report.

Also notice that the confidence rating applies to one statement only. Medium-high confidence in the reported date says nothing about the policy's effectiveness or about the foundation's motives. When you write confidence, name the statement in the same sentence. A reader should never have to guess what the rating covers. [[Structured-Search-Workflow]] gives the evidence record format that keeps this alignment visible.

The key judgment is independence. S2 is independent only if the newsroom obtained the date from its own reading of the official page. If S2 merely repeated a wire story that also supplied S1, the two are one source. Record the reason for your decision instead of writing a bare yes or no.

S4 complicates the claim. It shows an earlier dated text. This does not disprove the 2026 date; it shows that the page changed between two observed states. [[Archived-Content]] explains how to write that comparison without guessing the edit date. A careful finding says the page carried a different date in a 2025 capture.

Notice the level of the claim. The evidence supports "the foundation's page stated a date." It does not support "the policy was actually published at that instant" without a publication log. Keeping the claim at the level the evidence supports is the main skill in this lab. [[Search-Result-Verification]] gives the general rule.

Confidence should match the evidence. Two independent publishers support the reported date, so medium-high is reasonable for the statement about what was published. A claim about the underlying event would need a different kind of evidence. Always state what the rating applies to.

## Limitations

One more caveat belongs here. The lab checks whether sources support a statement; it does not check whether the organization's statement was true. A primary page is authoritative about what the organization said. It is not authoritative about the underlying event. To verify the event itself you would need a different kind of evidence, such as a dated record from a regulator or a second organization's primary account. [[Public-Document-Discovery]] describes those sources. Keeping the finding at the level of what was stated is what makes the exercise honest.

The default source set is synthetic, so no real verification occurred. If you use live sources, result sets change over time and pages may be updated. Source types are judgments, not facts. A newsroom's method may be unclear, so independence may remain uncertain. Archived captures show crawl events, not publication times. The Python count is a simple heuristic and cannot detect subtle upstream sharing. Do not present this lab output as an intelligence product about a real organization.

## Cleanup

Close any browser tabs used for authorized sources. Delete temporary downloads that contain unexpected personal data; do not copy them into your notes. Keep `source-table.md` and `finding.md` in the lab folder as a record of the exercise. Do not publish the synthetic finding as a real report.

## Review Questions

1. Why is a copy not independent corroboration?
2. What extra fact would you need to call S2 genuinely independent of S1?
3. How does S4 change the claim, and how does it not change it?
4. What is the difference between a source claim and a corroborated finding?
5. Why should confidence name the exact statement it applies to?
6. If all sources trace to one press release, what is the correct source count?

## References

- [Verification Handbook](https://verificationhandbook.com/) — European Journalism Centre. Accessed 2026-11-27.
- [Google Search Central documentation](https://developers.google.com/search/docs) — Google. Accessed 2026-11-27.
- [Wayback Machine](https://web.archive.org/) — Internet Archive. Accessed 2026-11-27.
- [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110) — IETF. Accessed 2026-11-27.
- [RFC 3339 — Date and Time on the Internet](https://www.rfc-editor.org/rfc/rfc3339) — IETF. Accessed 2026-11-27.
- [DuckDuckGo help pages](https://duckduckgo.com/duckduckgo-help-pages/) — DuckDuckGo. Accessed 2026-11-27.
