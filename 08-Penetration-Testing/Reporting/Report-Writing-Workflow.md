---
title: Report Writing Workflow
aliases:
  - Reporting Workflow
  - Report Production Process
tags:
  - penetration-testing
  - reporting
  - workflow
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Reporting
difficulty: beginner
---

# Report Writing Workflow

> [!info]+ Key idea
>
> Report writing starts during the test, not after it. A steady workflow captures evidence, drafts findings while facts are fresh, assigns severity, builds summaries, reviews, delivers, and supports retest. Each step has a clear input and output.

> [!warning]+ Authorization boundary
>
> The workflow applies only to authorized assessments. All examples are fictional. Never write a finding from work outside scope, and never publish a draft containing real secrets or personal data.

---

## 1. What the report writing workflow is

The report writing workflow is the sequence of activities that turns test work into a delivered report. It is not a one-time writing session. It begins during pre-engagement and ends after retest.

The workflow matters because reports fail when writing is left to the end. A tester who waits until the last day forgets exact commands, loses timestamps, and cannot find evidence. Findings become vague. Summaries contain wrong counts. Review becomes a rescue operation. See [[Evidence-Collection]] in Module 01.

A good workflow has small, steady steps. The tester keeps a finding file for each verified weakness. Each file is filled as evidence is captured. Severity is calculated while the context is fresh. The executive and technical summaries are written last, after the finding set is stable. See [[Findings-Structure]], [[Executive-Summary]], and [[Technical-Summary]].

The workflow also includes review and delivery. A second person checks the draft. Issues are fixed. The report is delivered through the agreed channel. After remediation, a retest report closes the loop. See [[Final-Report-Review]] and [[Retesting-Reports]].

> [!note]+ Terminology note
>
> A deliverable is a document formally handed to the client. A draft is a working version not yet approved. Marking a document clearly as draft prevents confusion about its status.

---

## 2. Depth level 1: fundamentals in practice

A beginner can follow eight steps.

1. Read the rules of engagement and extract the scope into the report skeleton.
2. Prepare a finding file template with all required fields.
3. During testing, capture evidence with stable identifiers and captions.
4. When a weakness is verified, open a finding and fill the fields immediately.
5. Calculate the CVSS (Common Vulnerability Scoring System) v4.0 score with the official calculator and record the vector.
6. After testing, normalize finding titles, identifiers, and severity counts.
7. Write the executive summary and technical summary from the final finding set.
8. Review, correct, deliver, and keep the retest path open.

Imagine a fictional five-day lab engagement. On day one, the tester prepares a scope section from the signed agreement and creates a folder for findings. On day two, a weakness is verified and finding PT-2026-001 is opened with steps and evidence. On day three, another finding is added. On day four, scores are calculated. On day five, the tester writes the summaries and asks a colleague to review. Two blockers are fixed before delivery. That is the workflow at the fundamentals level.

Notice that writing is distributed across the engagement. This is the key habit. A small amount of writing each day is easier than a large amount at the end.

A beginner might ask what order the report sections should be written. A practical order is scope, methodology, findings, limitations, technical summary, executive summary, references, and review notes. The executive summary comes late because it depends on the findings. See [[Scope-and-Methodology-Report]] and [[Testing-Limitations]].

> [!important]+ Write while the evidence is fresh
>
> A finding written minutes after discovery contains exact detail. A finding written three days later contains guesses. Protect the quality of the report by writing early.

---

## 3. Depth level 2: core theory and mechanisms

The workflow is a pipeline with feedback loops.

```mermaid
flowchart TD
  A["Rules of engagement"] --> B["Report skeleton"]
  B --> C["Evidence capture during test"]
  C --> D["Finding drafted immediately"]
  D --> E["Score with vector"]
  E --> F["Findings normalized"]
  F --> G["Technical summary"]
  F --> H["Executive summary"]
  G --> I["Review"]
  H --> I
  I --> J["Delivery"]
  J --> K["Remediation"]
  K --> L["Retest report"]
  L --> M["Findings updated"]
  M --> F
```

The diagram shows the main pipeline and the loop from retest back to findings. A retest can change a finding's status, which may require an updated summary. See [[Retesting-Reports]].

Three mechanisms make the workflow reliable. The first is single source of truth. The finding files are authoritative. Summaries are generated from them. If a finding changes, the summaries are regenerated. The second is status tracking. Each finding moves through draft, verified, reviewed, delivered, and retested. The third is stable identifiers. An identifier never changes, so a finding can be traced through every stage. See [[Findings-Structure]].

The workflow also manages rework. When review finds an error, the author fixes the finding file first, then regenerates the summaries. Fixing only the summary leaves the report inconsistent. This is why the single source of truth matters. See [[Final-Report-Review]].

Automation can support the workflow. Scripts can count severities, check field presence, verify identifiers, and validate vectors. They cannot judge whether a root cause is correct. Keep automation at the mechanical level. See [[Quality-Checklist]].

> [!note]+ Draft status matters
>
> Label a document as draft until review is complete. A draft shown to the wrong audience can cause confusion or premature action. This is especially important for critical findings.

---

## 4. Depth level 3: technical internals

Several technical practices keep the workflow consistent.

Report skeleton. Create the folder and file structure before testing. A typical structure contains a report file, a findings folder, an evidence folder, and a references file. The skeleton includes the scope section copied from the rules of engagement. See [[Scope-and-Methodology-Report]].

Finding identifiers. Use a format such as PT-YYYY-NNN. Allocate them in sequence. Never reuse one. The identifier appears in the finding file, the evidence names, the summaries, the review log, and the retest report. See [[Findings-Structure]].

Evidence naming. Use the finding identifier plus a sequence number, such as `PT-2026-001-evidence-01.txt`. Retest evidence uses a distinct prefix, such as `RT-2026-001-evidence-01.txt`. See [[Evidence-and-Screenshots]].

Severity records. Store the vector string, the score, and the label together. Do not store only the number. A score without a vector must be recalculated later. See [[CVSS-Scoring-in-Reports]].

Version control. Keep drafts under a simple version scheme. Mark the delivered version. If a correction is issued after delivery, create a new version with a change note. This prevents two different reports circulating.

Redaction pass. Perform a dedicated redaction pass before review. Search for common secret patterns and personal data. Check evidence files as well as text. See [[Evidence-and-Screenshots]].

Consistency pass. Compare the executive summary counts with the finding list. Compare finding titles across sections. Compare scope statements. These checks are mechanical but catch many errors. See [[Executive-Summary]] and [[Technical-Summary]].

Delivery record. Record when and how the report was delivered, to whom, and under what access controls. This supports later discussions about what was known and when. See [[Client-Presentation]].

> [!warning]+ Do not let the report out of sync
>
> If a finding is changed after summaries are written, regenerate the summaries. A stale count in an executive summary is a common and embarrassing error.

---

## 5. Depth level 4: practical implementation

A tester can use a small script to generate a severity count from finding files. The following example is labeled illustrative.

```python
# Purpose: count severities from finding files and print a summary line.
# Environment: local findings folder. Status: NOT_TESTED.

from pathlib import Path
from collections import Counter

counts = Counter()
for path in Path("findings").glob("PT-*.md"):
    text = path.read_text(encoding="utf-8")
    for level in ("Critical", "High", "Medium", "Low", "None"):
        if f"Severity: {level}" in text:
            counts[level] += 1
            break

print("Confirmed findings:", sum(counts.values()))
for level in ("Critical", "High", "Medium", "Low", "None"):
    print(f"{level}: {counts[level]}")
```

The objective is to keep the executive summary counts accurate. The dependency is the Python standard library. Run it in a folder containing a `findings` directory. Expected output is a total and one line per severity band. A common error is inconsistent field spelling in finding files. Limitation: the script counts text, not truth. A finding with a wrong severity field is counted wrongly. Security implication: keep the folder access-controlled.

A second practical tool is a status table for findings.

| Stage | Owner | Input | Output |
|---|---|---|---|
| Scope draft | Tester | Signed ROE | Scope section |
| Finding draft | Tester | Evidence | Finding file |
| Scoring | Tester | Facts | Vector and score |
| Summary | Tester | Final findings | Executive and technical summaries |
| Review | Reviewer | Full draft | Issue log |
| Delivery | Lead | Approved report | Delivery record |
| Retest | Tester | Fixes | Retest report |

Explain the table in the text: each stage has one owner and one output. This prevents the common problem where nobody knows who owns the final summary.

> [!note]+ Validation label
>
> The script is marked NOT_TESTED because it was not executed for this note.

---

## 6. Depth level 5: advanced practice

Mature reporting teams industrialize the workflow.

Templates as code. Report templates are stored in version control with the scripts that validate them. A change to a template is reviewed like any other code change. This keeps the nine templates in this module consistent.

Pipeline automation. A build step checks field presence, vector syntax, wiki links, and reference dates before a report is marked ready. Human review still decides accuracy. See [[Quality-Checklist]].

Single-source publishing. The finding files are the source, and the report is generated from them. Summaries, indexes, and severity charts are produced automatically. This eliminates stale counts.

Parallel drafting. On large engagements, several testers write findings at once. A style lead normalizes titles, vocabulary, and severity reasoning. The workflow defines who owns the merge.

Confidentiality controls. Drafts are stored in encrypted, access-controlled spaces. Evidence files are separated from the narrative. Access is revoked after delivery. See [[Data-Handling-and-Privacy]] in Module 02.

Continuous improvement. After each engagement, the team records what the review found. Common issues feed template changes and training. This is how a reporting workflow improves over time. See [[Final-Report-Review]].

> [!important]+ The workflow is the quality system
>
> A good writer with a bad workflow still produces inconsistent reports. A steady workflow with evidence, single source of truth, and review produces reliable work. Build the workflow once and follow it.

---

## 7. Common mistakes and how to avoid them

- Writing the whole report at the end. Fix: draft findings during testing.
- Generating summaries before findings are final. Fix: write summaries last.
- Changing a finding without updating the summary. Fix: regenerate from the source.
- Reusing an identifier. Fix: allocate unique identifiers.
- Losing evidence. Fix: name and store evidence at capture time.
- Publishing unredacted drafts. Fix: run a redaction pass.
- Skipping the delivery record. Fix: log who received what and when.

---

## 8. How this note connects to the rest of Module 09

This note connects [[Scope-and-Methodology-Report]], [[Findings-Structure]], [[Evidence-and-Screenshots]], [[CVSS-Scoring-in-Reports]], [[Executive-Summary]], [[Technical-Summary]], [[Quality-Checklist]], [[Final-Report-Review]], [[Client-Presentation]], and [[Retesting-Reports]]. Lifecycle context is in [[Reporting-in-Penetration-Testing]] and [[Evidence-Collection]] in Module 01.

---

## 9. Worked example: one finding through the whole workflow

The following fictional scenario traces a single finding through the reporting process. All values are fictional.

On day one of a lab engagement, the tester creates the report skeleton. The scope section is copied from the signed agreement. A findings folder and an evidence folder are created. A finding template with all required fields is saved as a blank example.

On day two, the tester verifies a cross-user access issue on LAB-API-01. The response is captured as a text file named PT-2026-001-evidence-01.txt. The tester opens a finding file with identifier PT-2026-001 and fills the asset, endpoint, description, preconditions, and reproduction steps while the details are fresh. The root cause is written as inferred because source code was not available. The "not demonstrated" line records what the proof did not show.

On day three, the tester scores the finding. The facts are mapped to CVSS (Common Vulnerability Scoring System) v4.0 Base metrics, the vector is pasted into the FIRST calculator, and the score, label, and vector are stored together. The tester does not store only the number.

On day four, two more findings are added. Their titles are copied into a findings index generated from the finding files. The tester checks that each identifier appears in the evidence names. A small script flags a mismatch caused by a typo, and the tester corrects it.

On day five, the tester writes the limitations, the technical summary, and finally the executive summary. The summary counts are generated from the finding files. The tester writes the business consequence in plain language and asks for decisions.

The draft goes to an independent reviewer. The reviewer opens the evidence, pastes the vector into the calculator, and checks the summary counts. One blocker is found: the executive summary says three findings while the index has four. The author regenerates the counts and the reviewer confirms the fix. The report is marked final and delivered with a record of who received it.

Weeks later, a retest changes the finding status to Verified Fixed. The finding file is updated, and the summary is regenerated from the finding set so it reflects the new status. The retest report carries fresh evidence. The loop is closed.

---

## 10. Workflow discipline and common failure points

The workflow fails in predictable places.

Late writing. When all writing is delayed to the final day, details are lost and evidence is hard to find. The fix is to write a finding as soon as it is verified. A small daily writing habit is enough.

Multiple sources of truth. When the summary is typed independently of the finding files, counts drift and titles diverge. The fix is to generate summaries from the finding files. A finding change must be followed by a summary regeneration.

Identifier drift. When a finding is renamed or reused, traceability breaks. The fix is to allocate unique identifiers at the start and never change them.

Evidence loss. When evidence is saved without a stable name, the report cannot reference it. The fix is a naming convention based on the finding identifier and a manifest. See [[Evidence-and-Screenshots]].

Redaction gaps. When redaction is left to the end, secrets can appear in several places. The fix is a dedicated redaction pass before review, covering both text and artifacts. See [[Quality-Checklist]].

Unreviewed delivery. When a draft is delivered because time ran out, errors reach the client. The fix is to schedule review in the engagement plan. See [[Final-Report-Review]].

Forgotten retest. When remediation happens but no retest is planned, findings never close. The fix is to include a retest option in the delivery memo and keep the original steps ready. See [[Retesting-Reports]].

A mature workflow makes the right action the easy action. Templates, scripts, and checklists support it, but the tester still owns the judgment. Use [[Quality-Checklist]] at every stage.

---

## 11. Workflow checklist at a glance

Before testing. Create the report skeleton. Copy scope from the signed agreement. Create the findings, evidence, and references folders. Prepare a blank finding template with all required fields. Assign identifiers in advance or allocate them in sequence.

During testing. Capture evidence with stable names. Write each finding as soon as it is verified. Record scores with vectors and labels. Note rejected observations. Record limitations as they appear, with consequences and alternatives. Keep a simple activity log so dates and actions can be reconstructed.

After testing. Normalize finding titles and identifiers. Generate the findings index from the finding files. Write limitations, technical summary, and executive summary in that order. Run a redaction pass. Check that summary counts match the index.

Before delivery. Send the draft to an independent reviewer. Fix blockers. Regenerate summaries whenever a finding changes. Mark the report final with a version number. Deliver through the agreed channel and record who received it. See [[Final-Report-Review]].

After remediation. Confirm authorization for the retest. Reuse the original steps. Capture fresh evidence. Assign statuses and update finding states. Regenerate the summary so it reflects the new statuses. See [[Retesting-Reports]].

Throughout. Keep one source of truth. The finding files are authoritative. Everything else is generated from them. This single habit prevents most consistency errors. A tool can help, but the tester owns the judgment. See [[Quality-Checklist]].

A workflow is a quality system. Follow it even for a small lab report, because the habits transfer to large engagements. See [[Introduction-to-Penetration-Testing-Reports]].

---

## Final reminder

The workflow is the quality system. Write findings while the evidence is fresh. Generate summaries from finding files. Redact before review. Review before delivery. Retest under new authorization and regenerate summaries after status changes. Follow the workflow even for a small lab report, because the habits transfer to larger engagements. See [[Quality-Checklist]] and [[Final-Report-Review]].

One last habit is worth keeping. At the end of each engagement, write a short note about what the review found. Which fields were missing most often? Which summaries needed correction? Which evidence names were confusing? Feed those observations into the template and the checklist. A workflow that learns from its own failures becomes more reliable with every engagement. A workflow that does not will repeat the same mistakes. The stage table earlier in this note gives the stage-by-stage view, and [[Retesting-Reports]] describes the closing loop.

---

## One last consideration

A workflow should be light enough to follow under pressure. If it needs a complex tool before writing can start, testers will bypass it. A folder, a checklist, and a calculator are enough for most engagements. Add automation only when a repeated check proves worth the effort. The goal is a report that is accurate and reproducible, not an elaborate process.

A workflow only works when every stage has an owner. Assign the author, the reviewer, and the person who records delivery before the engagement starts. If nobody owns the delivery record, it will be forgotten. If nobody owns the summary, it will be written from memory. Clear ownership is a small investment that prevents most process failures.

---

## References

- [NIST Special Publication 800-115, Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST, 2008. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-26.
- [CVSS v4.0 Specification Document, version 1.2](https://www.first.org/cvss/v4.0/specification-document) — FIRST. Accessed 2026-11-26.
- [Penetration Testing Execution Standard](https://www.pentest-standard.org/) — PTES contributors. Accessed 2026-11-26.
- [CISA Known Exploited Vulnerabilities Catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) — CISA. Accessed 2026-11-26.
- [Exploit Prediction Scoring System](https://www.first.org/epss/) — FIRST. Accessed 2026-11-26.
