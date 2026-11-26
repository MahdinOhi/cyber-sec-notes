---
title: Final Report Review
aliases:
  - Report Peer Review
  - Pre-Delivery Review
tags:
  - penetration-testing
  - reporting
  - quality
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Reporting
difficulty: intermediate
---

# Final Report Review

> [!info]+ Key idea
>
> Final report review is a structured quality check before delivery. A second person verifies accuracy, reproducibility, evidence, scoring, tone, and completeness. A report that has not been reviewed should not be sent.

> [!warning]+ Authorization boundary
>
> Review only reports based on authorized work. All examples are fictional. If a review discovers that an asset was outside scope or a claim lacks evidence, remove or correct it before delivery. Never ship a report you know is inaccurate.

---

## 1. What final report review is

Final report review is the last quality gate in the reporting process. The author finishes a draft, then a reviewer checks it against a defined standard. The reviewer is usually another tester or a team lead who was not the author.

The review has several goals. It confirms technical accuracy. It confirms that every finding has evidence and reproducible steps. It confirms that scores have vectors and correct labels. It confirms that scope, limitations, and redaction are handled. It confirms that the writing is clear and neutral. See [[Quality-Checklist]].

Final review is different from proofreading. Proofreading catches spelling and layout. Final review catches wrong claims, missing evidence, inconsistent identifiers, and unsupported conclusions. A report can be beautifully formatted and still be wrong. See [[Report-Writing-Workflow]].

The reviewer does not rewrite the report from scratch. The reviewer records issues, the author fixes them, and the reviewer confirms the fixes. This keeps ownership clear. The checklist in [[Quality-Checklist]] supports this process.

> [!note]+ Terminology note
>
> A blocker is an issue that must be fixed before delivery. A non-blocker is an improvement that can be addressed later if time is short. A review should label issues this way so the author knows what matters.

---

## 2. Depth level 1: fundamentals in practice

A beginner reviewer can check seven things.

1. Scope. Does the report name the authorized assets and exclusions?
2. Findings. Does every finding have all required fields?
3. Evidence. Does every claim point to a captured artifact?
4. Reproducibility. Can the steps be followed by someone else?
5. Scoring. Does every score have a vector and a label?
6. Redaction. Are secrets and personal data removed?
7. Consistency. Do identifiers, titles, and asset names match across sections?

Imagine a fictional draft with five findings. The reviewer finds that PT-2026-002 has no evidence file, PT-2026-003 uses a score without a vector, and the executive summary says "six findings" when there are five. All three are blockers. The author fixes them, and the reviewer checks again. That is final review at the fundamentals level.

A second example: the reviewer notices the phrase "the careless administrator" in a finding. That is a tone issue. The reviewer asks for neutral wording. This is a blocker in most professional contexts because blame is not evidence.

A third example: the reviewer sees a screenshot containing a real-looking email address. Even if fictional, the report should avoid realistic personal data. The author replaces it with a clearly fictional label.

Notice that review is concrete. It does not say "make it better." It names the exact line and the exact fix.

> [!important]+ Review protects the reader and the tester
>
> A mistake in a report can mislead a client, damage trust, or cause an incorrect fix. Review is not bureaucracy. It is the last chance to catch those mistakes.

---

## 3. Depth level 2: core theory and mechanisms

Review works as a systematic comparison between the report and its sources.

```mermaid
flowchart TD
  A["Draft report"] --> B["Check against scope"]
  B --> C["Check findings against evidence"]
  C --> D["Check scores against vectors"]
  D --> E["Check summary against findings"]
  E --> F["Check redaction and tone"]
  F --> G["Issue list with blockers"]
  G --> H["Author fixes"]
  H --> I["Reviewer confirms"]
  I --> J["Delivery"]
```

The diagram shows that each section is checked against a source of truth. Scope is checked against the rules of engagement. Findings are checked against evidence. Scores are checked against vectors. The summary is checked against findings. This is why review is systematic rather than a general read-through. See [[Scope-and-Methodology-Report]], [[Evidence-and-Screenshots]], and [[Executive-Summary]].

Three mechanisms make review effective. The first is independence. A reviewer who did not write the draft sees problems the author missed. The second is a written checklist. A checklist prevents the reviewer from skipping a category under time pressure. The third is a closed loop. Every issue gets a status: open, fixed, or accepted as non-blocker. The report is delivered only when no blockers remain.

Review also catches cross-section inconsistency. A finding title in the summary must match the finding. A severity count must match the finding list. An identifier in the retest section must exist in the original report. These checks are tedious but essential. See [[Technical-Summary]] and [[Retesting-Reports]].

There is a distinction between accuracy review and style review. Accuracy review asks whether claims are true. Style review asks whether the report is clear. Do both, but prioritize accuracy. A clear false statement is worse than an awkward true one.

> [!note]+ Two-pass method
>
> Many reviewers do two passes. The first pass checks structure and accuracy. The second pass checks language and presentation. Mixing the two causes reviewers to miss technical errors while focusing on wording.

---

## 4. Depth level 3: technical internals

Detailed review requires checking specific technical elements.

CVSS verification. For each finding, paste the vector into the FIRST calculator and confirm the score and band. Check the label: CVSS-B, CVSS-BT, CVSS-BE, or CVSS-BTE. Confirm that all eleven Base metrics are present and in order. Confirm that Scope from v3.1 is absent. See [[CVSS-Scoring-in-Reports]].

Evidence verification. Open every referenced file. Confirm it exists, is readable, and shows what the caption claims. Confirm redaction. Confirm the timestamp and asset are stated. Confirm that a retest uses fresh evidence. See [[Evidence-and-Screenshots]].

Reproduction verification. Read the steps and compare them with the evidence. If the steps say a parameter was changed, the evidence should show the change. If a step changed system state, a cleanup step should exist. See [[Reproduction-Steps]].

Root cause verification. Check that the root cause is deeper than the description and points to a changeable control. Check that remediation addresses the root cause. Check that inferred causes are labeled as inferred. See [[Root-Cause-Analysis]] and [[Remediation-in-Reports]].

Scope verification. Compare the report's asset list with the signed rules of engagement. Confirm that no out-of-scope asset appears. Confirm exclusions are stated. Confirm limitations are honest. See [[Scope-and-Methodology-Report]] and [[Testing-Limitations]].

Business impact verification. Check that impact statements are bounded by what was demonstrated. Remove invented financial figures and legal conclusions. See [[Business-Impact]].

Reference verification. Open every URL. Confirm that the source supports the claim. Confirm the edition and access date. Remove invented identifiers. See [[References-in-Reports]].

Tone verification. Look for blame, exaggeration, absolute claims, and humor. Replace them with neutral, specific statements. See [[Vulnerability-Description]].

> [!warning]+ A review is not a signature of truth
>
> A reviewer checks consistency and plausibility. The reviewer cannot verify every captured artifact from memory. If a claim seems doubtful, ask for the evidence rather than assuming it is correct.

---

## 5. Depth level 4: practical implementation

A reviewer can record issues in a simple table. The following fictional example is labeled illustrative and contains no real data.

```text
REVIEW ISSUE LOG - Fictional example only

| # | Section | Issue | Type | Status |
|---|---------|-------|------|--------|
| 1 | Executive summary | Says six findings, list has five | Blocker | Fixed |
| 2 | PT-2026-002 | Evidence file missing | Blocker | Fixed |
| 3 | PT-2026-003 | Score shown without vector | Blocker | Fixed |
| 4 | PT-2026-001 | Root cause restates description | Blocker | Fixed |
| 5 | PT-2026-004 | Tone assigns blame | Blocker | Fixed |
| 6 | All findings | Short caption style inconsistent | Non-blocker | Open |
| 7 | References | Two URLs not checked | Blocker | Fixed |
```

The objective is a traceable list of issues and outcomes. There are no code dependencies. To use the format, log each issue with its location and type. Expected result: all blockers closed before delivery. A common error is to mark an issue fixed without checking the corrected text. Limitation: the log does not measure report quality beyond the listed checks. Defensive relevance: an issue log is useful evidence that a review actually happened.

A small script can check that all blockers are closed.

```python
# Purpose: count open blockers in a review log.
# Environment: local folder. Status: NOT_TESTED.

from pathlib import Path

lines = Path("review-log.md").read_text(encoding="utf-8").splitlines()
open_blockers = [line for line in lines
                 if "Blocker" in line and "Fixed" not in line]
print("Open blockers:", len(open_blockers))
for line in open_blockers:
    print(line)
```

The objective is a delivery gate. The dependency is the Python standard library. Run it in a folder containing `review-log.md`. Expected output is zero open blockers. A common error is inconsistent status wording. Limitation: the check is textual. Security implication: keep review logs with the engagement records.

> [!note]+ Validation label
>
> The script is marked NOT_TESTED because it was not executed for this note.

---

## 6. Depth level 5: advanced practice

Mature teams formalize review.

Reviewer independence. The reviewer must not be the author. For high-risk reports, a second reviewer checks the most severe findings. This reduces correlated mistakes.

Review rubric. A written rubric defines blocker criteria. Examples include any finding without evidence, any score without a vector, any out-of-scope asset, and any unredacted secret. Consistent rubrics make reviews comparable.

Tool-assisted checks. Scripts can verify field presence, identifier consistency, vector syntax, and reference dates. These checks handle mechanical issues so the reviewer can focus on reasoning. See [[Quality-Checklist]].

Client-specific review. Some clients require legal or privacy review before delivery. The report team supplies the needed sections and answers questions. Record this step in the engagement log.

Version control. Reports go through drafts with clear version numbers. The delivered version is recorded. If corrections are needed after delivery, issue a revised version with a change note. See [[Client-Presentation]].

Post-delivery learning. Common review issues are collected and fed into training. If many drafts miss the same field, the template is improved. See [[Report-Writing-Workflow]].

> [!important+] Review is a professional duty
>
> A tester who delivers an unreviewed report risks misleading the client. Take the time to review. It is part of the work, not an optional extra.

---

## 7. Common mistakes and how to avoid them

- Reviewing only spelling. Fix: check accuracy first.
- Letting the author review their own work alone. Fix: use an independent reviewer.
- Marking issues fixed without verifying. Fix: read the corrected text.
- Skipping the summary check. Fix: compare counts and titles with findings.
- Ignoring redaction. Fix: open every artifact.
- Delivering with open blockers. Fix: hold delivery until closed.
- Hiding review issues. Fix: keep the log with engagement records.

---

## 8. How this note connects to the rest of Module 09

This note uses [[Quality-Checklist]], [[Report-Writing-Workflow]], [[Findings-Structure]], [[Evidence-and-Screenshots]], [[CVSS-Scoring-in-Reports]], [[Executive-Summary]], and [[Client-Presentation]].

---

## 9. Worked example: a review that caught four blockers

The following fictional scenario shows how an independent reviewer handles a draft. All values are fictional.

A tester submits a draft report with six findings. The reviewer starts with a mechanical pass. There is one H1 title. The key idea callout is present. Every code block has a language identifier. Mermaid diagrams use quoted node labels and contain no semicolons. Every wiki link resolves to a note in the domain inventory. Every reference ends with an access date. These checks are fast and catch nothing serious.

The reviewer then checks the executive summary against the findings index. The summary says six findings, but the index has five. The reviewer marks this as a blocker. The author regenerates the counts from the finding files and corrects the summary.

Next, the reviewer opens each evidence artifact. Four artifacts correspond to their captions. One artifact for PT-2026-003 is missing. The reviewer marks it as a blocker. The author locates the capture, redacts a token, saves it with the correct identifier, and updates the caption.

Next, the reviewer checks every CVSS (Common Vulnerability Scoring System) vector. Five scores match the calculator output. PT-2026-005 has a score but no vector. The reviewer marks it as a blocker. The author reconstructs the vector from the finding facts, recalculates the score, and records the label CVSS-B.

Next, the reviewer reads the root cause of PT-2026-001. It says "the developers made a mistake." The reviewer marks it as a blocker because it assigns blame and names no control. The author rewrites it as "the order handler does not perform a server-side ownership check."

The reviewer records two non-blockers. One finding has a title that is longer than the others. Two captions use different date formats. The author may fix these if time allows, but they do not hold delivery.

After fixes, the reviewer repeats the affected checks. All blockers are closed. The report is marked version final 1.0 and delivered through the agreed channel. The issue log is stored with the engagement records. See [[Quality-Checklist]].

---

## 10. Building a review culture

Review works best when it is expected rather than improvised.

Independence. The author does not approve their own work. A second person reads the report with fresh attention. For a high-risk engagement, a third person checks the most severe findings. Use a written rubric for consistency.

Written criteria. A rubric defines blockers. Common blockers include a finding without evidence, a score without a vector, an out-of-scope asset, an unredacted secret, and a summary that disagrees with the finding list. A rubric makes review consistent between engagements.

Two passes. The first pass checks structure and accuracy. The second pass checks language and presentation. Separating them prevents a reviewer from missing technical errors while polishing sentences.

Tool support. Scripts check field presence, identifier consistency, vector syntax, wiki links, and reference dates. Humans decide whether a root cause is correct and whether an impact statement is bounded. See [[Report-Writing-Workflow]].

Recorded outcomes. The issue log shows what was found and fixed. This is useful for audits and for training. If many drafts miss the same field, the template is improved rather than the reviewer blamed.

Time. Review needs time in the schedule. A tester who writes a draft an hour before delivery will not have a meaningful review. Plan the review window during pre-engagement. See [[Pre-engagement-Activities]] in Module 01.

Feedback. After delivery, collect questions from the client. If a section repeatedly causes confusion, rewrite it. This closes the loop between review and improvement. See [[Client-Presentation]].

A culture of review produces reports that survive scrutiny. A culture of speed produces reports that fail it. See [[Quality-Checklist]] and [[Professional-Ethics-and-Legal-Responsibilities]] in Module 01.

---

## 11. Review checklist at a glance

The reviewer works through the report in a fixed order. Structure first. Confirm one title, a key idea callout, logical headings, and a references section. Code blocks have language identifiers. Diagrams follow the grammar rules. Links resolve. Every reference has an access date.

Accuracy second. Compare the executive summary with the findings index. Compare titles across sections. Compare asset names with the scope section. Confirm that exclusions and limitations are stated. Ask whether any claim is stronger than its evidence.

Evidence third. Open every artifact. Confirm that it exists, is readable, is captioned with asset and date, and is redacted. Confirm that retest evidence is fresh. A referenced file that does not open is a blocker.

Scoring fourth. Paste every vector into the FIRST calculator. Confirm the score, the label, the metric order, and the qualitative band. A score without a vector is a blocker. See [[CVSS-Scoring-in-Reports]].

Impact and tone fifth. Confirm that technical and business impact are separated and bounded. Remove blame, exaggeration, absolute claims, and legal conclusions. Replace them with specific, neutral statements. See [[Business-Impact]] and [[Vulnerability-Description]].

Safety last. Search for secrets and personal data in both text and artifacts. Confirm that only authorized assets appear. Confirm that third-party disclosure was coordinated. See [[Responsible-Disclosure]].

Record every issue with a location and a type. Blockers hold delivery. Non-blockers can wait if time is short. After fixes, recheck the affected items rather than the whole report, but recheck the summary whenever a finding changes. Store the issue log with the engagement records. See [[Quality-Checklist]] and [[Report-Writing-Workflow]].

A review is complete when no blockers remain and the reviewer can say that the report reflects the evidence. Until then, it is a draft. Mark it clearly as such. See [[Client-Presentation]].

---

## Final reminder

Review is a professional duty, not an optional extra. A tester who delivers an unreviewed report risks misleading the client. Use an independent reviewer, a written rubric, and a closed issue log. Fix blockers before delivery and recheck the affected sections. Keep the completed checklist and issue log with the engagement records so quality is traceable. See [[Quality-Checklist]] and [[Report-Writing-Workflow]].

A final practical habit is to read the report once from the perspective of each audience. Read the executive summary as a manager. Read the technical summary as an engineer. Read the findings as a reviewer who has not seen the evidence. Each pass reveals a different class of problem. If all three passes are clean, the report is ready. If any pass raises a question, answer it in the text before delivery. This takes little time and prevents most post-delivery corrections. See [[Client-Presentation]].

---

## One last consideration

When time is short, reviewers are tempted to check only the highest severity findings. Resist that shortcut. A low severity finding with a wrong asset name can be just as damaging to trust as a high severity error. The same checks apply to every finding, and the effort is small when the report is well organized. Consistency of process is what makes review credible.

A review record is evidence of professional care. Keep it with the engagement files even when every issue was fixed. If a question arises later about what the report claimed, the issue log shows how the text was checked and corrected. That record protects the tester as much as the client, and it costs little to keep.

---

## References

- [NIST Special Publication 800-115, Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST, 2008. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-26.
- [CVSS v4.0 Specification Document, version 1.2](https://www.first.org/cvss/v4.0/specification-document) — FIRST. Accessed 2026-11-26.
- [CVSS v4.0 Calculator](https://www.first.org/cvss/calculator/4.0) — FIRST. Accessed 2026-11-26.
- [Penetration Testing Execution Standard](https://www.pentest-standard.org/) — PTES contributors. Accessed 2026-11-26.
- [CISA Known Exploited Vulnerabilities Catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) — CISA. Accessed 2026-11-26.
