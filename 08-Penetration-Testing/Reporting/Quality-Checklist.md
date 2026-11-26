---
title: Quality Checklist
aliases:
  - Report Quality Checklist
  - Finding Review Checklist
tags:
  - penetration-testing
  - reporting
  - quality
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Reporting
difficulty: beginner
---

# Quality Checklist

> [!info]+ Key idea
>
> A quality checklist is a short set of checks applied to every report and finding. It makes quality repeatable. It catches missing evidence, wrong scores, weak reproduction steps, and unclear impact before delivery.

> [!warning]+ Authorization boundary
>
> Use the checklist on reports from authorized work only. All examples are fictional. A passing checklist does not prove that a report is truthful; it proves that the expected checks were performed.

---

## 1. What a quality checklist is

A quality checklist is a list of criteria that a report must meet. It is used by the author during writing and by the reviewer before delivery. It converts a vague idea of "good quality" into concrete checks.

The checklist in this module covers six areas: structure, accuracy, evidence, scoring, communication, and safety. Structure checks that sections and fields exist. Accuracy checks that claims match evidence. Evidence checks that artifacts exist and are labeled. Scoring checks that vectors and labels are correct. Communication checks that summaries and tone serve the reader. Safety checks that secrets, personal data, and scope boundaries are respected. See [[Final-Report-Review]].

A checklist is not a scoring game. Ten out of ten checks passing does not make a report good if a central claim is wrong. The checklist catches common failures; human judgment still matters. See [[Introduction-to-Penetration-Testing-Reports]].

Checklists are useful because they reduce reliance on memory. Under deadline pressure, people skip steps. A written list keeps the process steady. See [[Report-Writing-Workflow]].

> [!note]+ Terminology note
>
> A pass or fail checklist gives a binary result per item. A severity-ranked issue log records how bad each failure is. Use both: the checklist for coverage, the issue log for action. See [[Final-Report-Review]].

---

## 2. Depth level 1: fundamentals in practice

A beginner can use a short checklist with twelve items.

1. One clear H1 title and a short key idea at the top.
2. Scope names the authorized assets and exclusions.
3. Methodology states the phases and standards used.
4. Limitations are listed with consequences.
5. Every finding has all required fields.
6. Every finding has a specific title and affected asset.
7. Reproduction steps are numbered and include starting conditions.
8. Evidence exists, is captioned, and is redacted.
9. Every score has a CVSS v4.0 vector and label.
10. Impact covers both technical and business views.
11. Remediation is specific and includes verification.
12. References are real and have access dates.

Imagine a fictional report checked against this list. The reviewer finds that item 8 fails because one evidence file is missing. The reviewer finds that item 9 fails because one score has no vector. Both are blockers. The author fixes them and the reviewer checks again. That is checklist use at the fundamentals level.

A second example: a report passes all twelve items but the executive summary says "six findings" while the list has five. This shows why the checklist must be combined with cross-section consistency checks. See [[Executive-Summary]].

A third example: a report has excellent technical findings but uses blameful language. The checklist's communication area catches this. Neutral wording is part of quality. See [[Vulnerability-Description]].

> [!important]+ Use the checklist twice
>
> Run it once as the author before sending the draft for review, and once as the reviewer. The author catches obvious gaps; the reviewer catches what the author missed.

---

## 3. Depth level 2: core theory and mechanisms

A checklist works by externalizing quality criteria.

```mermaid
flowchart TD
  A["Draft report"] --> B["Structure checks"]
  B --> C["Accuracy checks"]
  C --> D["Evidence checks"]
  D --> E["Scoring checks"]
  E --> F["Communication checks"]
  F --> G["Safety checks"]
  G --> H["Failed items"]
  H --> I["Issue log"]
  I --> J["Fixes"]
  J --> K["Recheck"]
  K --> L["Delivery"]
```

The diagram shows the checklist as a sequence of gates. A report passes through each area. Failed items become issues. Fixes lead to a recheck. Only then does delivery happen. See [[Final-Report-Review]].

Three mechanisms make a checklist effective. The first is specificity. "Evidence is present" is checkable. "Evidence is good" is not. The second is ordering. Mechanical checks come first because they are fast. Judgment checks come later. The third is recording. A completed checklist is kept with the engagement record so quality is traceable.

The checklist also has an educational role. A beginner who uses it repeatedly learns what good reporting looks like. Over time, the checks become habits. See [[Report-Writing-Workflow]].

Checklists should be updated when recurring failures appear. If many reports miss the CVSS label, the checklist is not wrong, but the team may add an automated check. See [[CVSS-Scoring-in-Reports]].

> [!note]+ Different reports, same core
>
> A network report, a web report, and an API report use the same core checklist. Each template in this module adds a few domain-specific items. The core never changes. See [[Vulnerability-Finding-Template]].

---

## 4. Depth level 3: technical internals

Each checklist area has detailed criteria.

Structure. Confirm one H1 title. Confirm a key idea callout near the top where the vault style requires it. Confirm logical H2 and H3 headings. Confirm that no required section is empty. Confirm the references section is at the end. Confirm YAML (YAML Ain't Markup Language, a data format used for frontmatter) frontmatter has correct dates and type when the note belongs to this vault. See [[Findings-Structure]].

Accuracy. Confirm each finding is verified, not a scanner guess. Confirm that the description, root cause, and impact agree with each other. Confirm that the summary counts match the finding list. Confirm that no out-of-scope asset appears. Confirm that limitations are honest. See [[Vulnerability-Description]] and [[Testing-Limitations]].

Evidence. Open each artifact. Confirm the file exists and is readable. Confirm the caption states the asset, date, and meaning. Confirm redaction. Confirm retest evidence has a new identifier. Confirm no invented output remains. See [[Evidence-and-Screenshots]].

Scoring. For each finding, confirm the vector is pasted into the FIRST calculator and the score matches. Confirm the label is CVSS-B, CVSS-BT, CVSS-BE, or CVSS-BTE. Confirm all eleven Base metrics appear in order. Confirm there is no Scope metric from v3.1. Confirm the qualitative band matches the score. See [[CVSS-Scoring-in-Reports]].

Communication. Confirm the executive summary speaks to a decision maker. Confirm the technical summary names assets and identifiers. Confirm tone is neutral. Confirm business impact is bounded. Confirm next steps are clear. See [[Executive-Summary]] and [[Technical-Summary]].

Safety. Confirm no password, token, key, or personal data appears. Confirm evidence is redacted. Confirm proofs are harmless. Confirm disclosure rules were followed for third-party flaws. Confirm the report contains only authorized work. See [[Proof-of-Concept]] and [[Responsible-Disclosure]].

Consistency. Confirm finding identifiers match across summary, findings, evidence names, and retest. Confirm asset names match the scope section. Confirm severity counts match. Confirm reference dates are present. See [[References-in-Reports]].

> [!warning]+ A checklist cannot verify honesty
>
> If a tester invented evidence, a checklist that only checks file presence will pass. Reviewers must open artifacts and ask whether they actually show the claim. Truth is a human judgment.

---

## 5. Depth level 4: practical implementation

A tester can keep the checklist as a markdown file with checkboxes. The following fictional example is labeled illustrative and contains no real data.

```text
QUALITY CHECKLIST - Fictional engagement NL-2026-14

Structure
- [x] One H1 title and key idea
- [x] Scope with assets and exclusions
- [x] Methodology with phases and standards
- [x] Limitations with consequences
- [x] References at end with access dates

Findings
- [x] All required fields present in every finding
- [ ] PT-2026-003 missing Evidence field
- [x] Reproduction steps numbered
- [x] Root cause deeper than description

Scoring
- [x] All vectors contain eleven Base metrics
- [ ] PT-2026-005 has score but no vector

Evidence
- [x] All referenced files exist
- [x] All captions name asset and date
- [x] Secrets and personal data redacted

Communication
- [x] Executive summary has decision-focused language
- [x] Technical summary names assets and IDs
- [x] Tone neutral

Safety
- [x] Only authorized assets in report
- [x] Proofs are harmless
- [x] No third-party disclosure pending
```

The objective is a visible record of what passed and what failed. There are no code dependencies. To use it, copy the list into each engagement folder and mark each item while writing. Expected result: two unchecked items become blockers for review. A common error is marking items complete without checking. Limitation: the list does not measure writing quality on its own. Defensive relevance: a completed checklist shows that a process was followed.

A small script can count unchecked items.

```python
# Purpose: count unchecked checklist items.
# Environment: local folder. Status: NOT_TESTED.

from pathlib import Path

lines = Path("quality-checklist.md").read_text(encoding="utf-8").splitlines()
unchecked = [line for line in lines if line.strip().startswith("- [ ]")]
print("Open checklist items:", len(unchecked))
for line in unchecked:
    print(line.strip())
```

The objective is a delivery gate. The dependency is the Python standard library. Run it in a folder containing `quality-checklist.md`. Expected output is zero open items before delivery. A common error is a different checkbox syntax. Limitation: the script cannot judge whether a checked item is true. Security implication: keep the checklist with engagement records.

> [!note]+ Validation label
>
> The script is marked NOT_TESTED because it was not executed for this note.

---

## 6. Depth level 5: advanced practice

Mature teams treat the checklist as a controlled artifact.

Versioned checklist. The checklist has a version number and an owner. Changes are reviewed. This prevents different testers from using different standards.

Automated gates. A pipeline checks mechanical items: field presence, vector syntax, identifier consistency, checkbox status, and reference dates. Human reviewers focus on accuracy and tone. See [[Final-Report-Review]].

Per-template extensions. The core checklist stays constant. Each of the nine templates adds domain items, such as API route coverage for an API report or segmentation checks for an internal infrastructure report. See [[API-Report-Template]] and [[Internal-Infrastructure-Report-Template]].

Retest checklist. The same core applies to retest reports with added items: all original identifiers present, fresh evidence, statuses defined, and limitations closed. See [[Retest-Report-Template]].

Metrics. Teams track which checklist items fail most often. This reveals training needs and template weaknesses. If many reports miss vectors, the template can put the vector field earlier.

Audit evidence. A completed checklist with an issue log shows that quality control happened. This can matter when a report is reviewed externally. See [[Client-Presentation]].

> [!important+] The checklist is a floor, not a ceiling
>
> Passing every item means the report meets minimum standards. Excellent reporting also requires judgment, clarity, and honesty. Use the checklist without treating it as a substitute for thinking.

---

## 7. Common mistakes and how to avoid them

- Marking items complete without checking. Fix: open each artifact.
- Using a different checklist for each tester. Fix: version one core checklist.
- Ignoring failed items. Fix: log them as blockers.
- Treating a pass as proof of truth. Fix: verify evidence manually.
- Forgetting the summary consistency check. Fix: compare counts with findings.
- Skipping safety checks. Fix: search for secrets and personal data.
- Not keeping the completed checklist. Fix: store it with engagement records.

---

## 8. How this note connects to the rest of Module 09

This note is used by [[Final-Report-Review]], [[Report-Writing-Workflow]], [[Introduction-to-Penetration-Testing-Reports]], and every template in this module, starting with [[Vulnerability-Finding-Template]]. It draws on [[CVSS-Scoring-in-Reports]], [[Evidence-and-Screenshots]], [[Executive-Summary]], and [[Responsible-Disclosure]].

---

## 9. Worked example: a checklist applied to two findings

The following fictional scenario shows how the checklist is used in practice. All values are fictional.

A tester finishes a draft with two findings and runs the checklist as the author. For PT-2026-001, structure checks pass: the title names the weakness and component, the description names the observed and expected behavior, and the root cause points to a changeable control. Evidence checks pass: the referenced text file exists, the caption names LAB-API-01 and the date, and the session token is redacted. Scoring checks pass: the vector contains eleven Base metrics in order, the score matches the calculator, the label is CVSS-B, and the band is High. Communication checks pass: impact is split into technical and business views and bounded by what was demonstrated. Safety checks pass: the proof is harmless and no personal data appears.

For PT-2026-002, the checklist fails three items. The reproduction steps are bullets rather than numbered actions. The score has no vector. The evidence artifact has no caption. The tester fixes all three before sending the draft for review.

The reviewer runs the checklist again. Both findings now pass the individual checks. The reviewer then performs cross-section checks. The executive summary says two findings and the index has two. Finding titles match across the summary, index, and full blocks. All asset names match the scope section. All reference entries have access dates. The reviewer opens every evidence file and confirms that each shows the claim in its caption.

The reviewer records one non-blocker: one caption uses a different date format. The author fixes it while waiting for the final check. No blockers remain. The completed checklist and issue log are stored with the engagement records. See [[Final-Report-Review]].

---

## 10. Turning the checklist into a habit

A checklist helps most when it is used consistently.

Use it early. Run it on each finding as soon as the finding is drafted. A defect caught at that moment takes seconds to fix. A defect caught after the summaries are written takes much longer. See [[Report-Writing-Workflow]].

Use it again at review. The author catches obvious gaps. The reviewer sees what the author missed. Both passes use the same checklist so the criteria stay consistent.

Keep it short. A checklist with fifty items will be skipped. The core list in this note has twelve items plus the detailed checks by area. A team can add a few domain items per template, but the core stays stable.

Make mechanical checks automatic. Field presence, vector syntax, identifier consistency, and reference dates can be checked by a script. This leaves human attention for accuracy, root cause quality, and bounded impact. See [[CVSS-Scoring-in-Reports]].

Label blockers clearly. A missing evidence file is a blocker. A style preference is not. A report should not be held for a non-blocker when a real blocker is open. See [[Final-Report-Review]].

Record the result. Store the completed checklist with the report. It shows that a process was followed and gives the team data about recurring failures. If many reports fail the same item, change the template or add training.

Do not confuse passing with truth. A checklist cannot detect invented evidence or a false claim that is consistently written everywhere. It is a net that catches common mistakes, not a substitute for honest work. See [[Evidence-and-Screenshots]] and [[Responsible-Disclosure]].

---

## 12. Checklist summary table

The following table condenses the core checks into one view. Use it as a reminder, not as a replacement for opening the artifacts.

| Area | Question that must be answered yes |
|------|-------------------------------------|
| Structure | Is there one title, a key idea, and a references section? |
| Scope | Are in-scope assets and exclusions named from the agreement? |
| Findings | Does every finding have all required fields? |
| Evidence | Does every artifact exist, open, and carry a caption? |
| Scoring | Does every score have a vector, a label, and the correct band? |
| Reproduction | Are steps numbered with starting conditions and a secure result? |
| Cause | Is the root cause deeper than the description and changeable? |
| Impact | Are technical and business impact separated and bounded? |
| Remediation | Is there a specific fix and a verification method? |
| Safety | Are secrets and personal data removed from text and artifacts? |
| Consistency | Do counts, titles, identifiers, and asset names match? |
| References | Are sources real and dated with the access date? |

A failed structure check usually means the document is incomplete. A failed evidence or scoring check is a blocker. A failed consistency check usually means a summary was not regenerated after a finding changed. A failed safety check is always a blocker. See [[Final-Report-Review]].

Run the table once as the author and once as the reviewer. Keep the completed version with the engagement records. Review the failures across engagements to find recurring weaknesses in templates and training. See [[Report-Writing-Workflow]].

A checklist is a floor. It catches common failures and leaves room for judgment. It cannot detect a false claim that is written consistently everywhere. That is why opening artifacts and asking awkward questions remains necessary. See [[Evidence-and-Screenshots]] and [[Professional-Ethics-and-Legal-Responsibilities]] in Module 01.

---

## Final reminder

Use the checklist early, use it again at review, and keep the completed version. Make mechanical checks automatic and reserve human attention for accuracy and bounded impact. Label blockers clearly. Passing every item means the report meets a minimum standard, not that every claim is true. Open artifacts and ask awkward questions anyway. See [[Final-Report-Review]] and [[Evidence-and-Screenshots]].

A checklist also teaches. A beginner who uses it repeatedly learns what a complete finding looks like without memorizing a long list. Over time the checks become habits, and the report improves before the checklist is even opened. That is the goal: a culture where quality is built in rather than inspected at the end. See [[Report-Writing-Workflow]] and [[Professional-Ethics-and-Legal-Responsibilities]] in Module 01.

---

## One last consideration

Keep the checklist visible while writing, not in a folder that is opened once at the end. A short list beside the finding template turns quality into a daily habit. A beginner gains confidence from knowing exactly what a complete finding looks like. An experienced tester gains speed because nothing is left to memory.

A checklist is only as good as the honesty of the person using it. Marking an item complete without opening the artifact defeats the purpose. Take the extra minute. The report is the lasting output of the engagement, and a small error in it can mislead a decision maker for years.

---

## References

- [NIST Special Publication 800-115, Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST, 2008. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-26.
- [CVSS v4.0 Specification Document, version 1.2](https://www.first.org/cvss/v4.0/specification-document) — FIRST. Accessed 2026-11-26.
- [CVSS v4.0 Calculator](https://www.first.org/cvss/calculator/4.0) — FIRST. Accessed 2026-11-26.
- [CISA Known Exploited Vulnerabilities Catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) — CISA. Accessed 2026-11-26.
- [Exploit Prediction Scoring System](https://www.first.org/epss/) — FIRST. Accessed 2026-11-26.
- [Penetration Testing Execution Standard](https://www.pentest-standard.org/) — PTES contributors. Accessed 2026-11-26.
