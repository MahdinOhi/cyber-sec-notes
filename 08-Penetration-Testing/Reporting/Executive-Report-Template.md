---
title: Executive Report Template
aliases:
  - Executive Summary Template
tags:
  - penetration-testing
  - reporting
  - template
  - executive
type: template
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Reporting
difficulty: beginner
---

# Executive Report Template

> [!info]+ Key idea
>
> This template produces a short, decision-focused report for senior readers. It states what was tested, what risk was found, what it means for the organization, and what to do first. All placeholders are filled from verified findings; the example is fictional.

> [!warning]+ Authorization boundary
>
> Use only verified results from authorized work. The example is fictional. Do not include real personal data, credentials, or unsupported claims. The tester informs; the organization decides.

---

## How to use this template

1. Complete the technical findings first so the summary is based on a stable finding set.
2. Copy the reusable structure below.
3. Generate severity counts from the finding list, not from memory.
4. Translate each top finding into an organizational consequence.
5. State the boundary and limitations plainly.
6. Review with [[Quality-Checklist]] and [[Final-Report-Review]].

Writing guidance is in [[Executive-Summary]]. Priority inputs are in [[Risk-Prioritization-Report]] and [[Business-Impact]].

---

## Reusable executive structure

```text
EXECUTIVE REPORT - [organization and engagement name]

1. ENGAGEMENT CONTEXT
[Who requested the assessment, why, when it ran, and which business
services were examined. Two or three sentences.]

2. SCOPE IN PLAIN LANGUAGE
[Name the business services and environments tested. State the major
exclusions. Avoid addresses and technical identifiers here.]

3. RESULT OVERVIEW
[State the number of confirmed findings and the highest severity.
Mention that no critical finding was confirmed if that is true.]

| Severity | Count |
|----------|-------|
| Critical | [n] |
| High | [n] |
| Medium | [n] |
| Low | [n] |

4. WHAT THE RESULTS MEAN
[Translate the top findings into organizational consequences. Use two
or three short paragraphs. Cover privacy, operations, compliance,
reputation, or safety as relevant. State what was not demonstrated.]

5. TOP PRIORITIES
1. [Action for the highest priority finding, with identifier.]
2. [Second action.]
3. [Third action.]
[Name owners and dates only if the client agreed them.]

6. COVERAGE AND LIMITATIONS
[State what was not tested and why it matters. Do not hide a major gap.]

7. DECISIONS REQUESTED
[List the decisions the reader needs to make, such as approving a fix
window, supplying credentials for a follow-up test, or commissioning a
retest.]

8. NEXT STEPS
[State how remediation will be verified and when a retest can occur.]

9. CONTACT AND CONFIDENTIALITY
[Name the report owner and state how the document should be handled.]
```

---

## Section guidance

Engagement context. Keep it short. The reader needs to know why the test happened. See [[Scope-and-Methodology-Report]].

Result overview. Generate counts from the final finding list. Confirm they match the technical section. Do not use the word "secure" as a conclusion. See [[Technical-Summary]].

What the results mean. This is the core of the document. Use plain language. Describe plausible consequences, not certainties. If a proof was limited to one fictional record, say so. See [[Business-Impact]].

Top priorities. Limit the list to three or four items. Each item names a finding identifier and an action. Severity and priority are different; explain the ranking briefly. See [[Risk-Prioritization-Report]].

Coverage and limitations. A clean result with a hidden gap is misleading. State the gap in one or two sentences. See [[Testing-Limitations]].

Decisions requested. An executive report is more useful when it asks for something specific. List decisions, not technical tasks.

Confidentiality. State that the report contains sensitive security information and should be shared on a need-to-know basis. See [[Data-Handling-and-Privacy]] in Module 02.

---

## Fictional example — not a real report

The following example shows the intended tone. All values are fictional.

```text
EXECUTIVE REPORT - Northwind Labs customer portal (fictional)

1. ENGAGEMENT CONTEXT
Northwind Labs commissioned an assessment of its customer portal and
supporting API to understand whether customer records were protected.
Testing ran from 2026-11-09 to 2026-11-13 in a lab environment.

2. SCOPE IN PLAIN LANGUAGE
The customer portal and its order API were examined with a standard
user account. The finance network, the payment provider, and all
administrative functions were excluded.

3. RESULT OVERVIEW
The assessment confirmed six findings. One was rated High, four were
Medium, and one was Low. No Critical finding was confirmed.

| Severity | Count |
|----------|-------|
| Critical | 0 |
| High | 1 |
| Medium | 4 |
| Low | 1 |

4. WHAT THE RESULTS MEAN
The High finding, PT-2026-001, allowed a standard lab user to view an
order record belonging to another lab user. If a similar flaw exists
in a live environment with real accounts, customer order information
could be exposed. This may require a privacy review depending on the
data involved. The tester demonstrated one record in the lab and did
not extract data in bulk.

The Medium findings mainly concern configuration and error handling.
They do not by themselves show access to customer data, but they reduce
the margin of safety around the portal. No production system was
tested, so these conclusions apply only to the lab environment.

5. TOP PRIORITIES
1. Correct the object authorization flaw in the order handler
   (PT-2026-001) before the next release.
2. Review related API endpoints for the same ownership pattern.
3. Add a regression test that blocks cross-user access.

6. COVERAGE AND LIMITATIONS
Administrative functions were excluded and no partner role was
provided. The report therefore says nothing about those areas. The
finance network was not touched.

7. DECISIONS REQUESTED
Approve a fix window for the order handler. Confirm an owner for the
API review. Decide whether a follow-up test with a partner role is
needed.

8. NEXT STEPS
After fixes are deployed, a retest will repeat the original steps with
fresh evidence. Retest requires a new authorization.

9. CONTACT AND CONFIDENTIALITY
Report owner: lab instructor. This document contains sensitive
security information and should be shared only with authorized staff.
```

Explain the example in the text: it is short, avoids technical detail, bounds claims, and ends with decisions. It contains no real data.

---

## Common mistakes

- Copying technical findings into the executive report.
- Reporting counts that do not match the findings.
- Claiming a breach when only a lab proof was performed.
- Hiding exclusions.
- Inventing financial figures.
- Giving legal conclusions.
- Omitting a clear request for decisions.

---

## Customizing this template

The executive report is the shortest document in the set. Its length is a feature. A reader who wants more detail has the full report. Keep the executive version to a few pages and resist the urge to add technical color.

Use the client's own language for business functions. If the client calls the system "the customer portal," use that phrase. If the client refers to a service level target, use it only when supplied. Do not invent a revenue figure or a legal conclusion. A bounded statement with a clear source is more persuasive than a dramatic claim.

The decisions section is the part most often omitted. A report that describes risk without asking for anything leaves the reader unsure how to respond. Ask for specific decisions: approve a fix window, name an owner, supply credentials for a follow-up test, or commission a retest. The tester proposes; the organization decides. See [[Professional-Ethics-and-Legal-Responsibilities]] in Module 01.

## Walkthrough of the fictional example

The fictional example describes a lab portal assessment. The engagement context gives the reason and the dates. The scope section names the portal, the API, and the exclusions in business terms. The result overview gives counts from the finding list. The interpretation section explains the High finding, states the plausible privacy consequence, and bounds it with the fact that production was not tested.

The Medium findings are grouped into themes rather than listed individually. This keeps the section short. The action list has three items, each tied to a finding or a control change. The coverage section states the excluded finance network and the missing administrative role. The decisions section asks for a fix window, an owner, and a follow-up test. The closing section gives the report owner and a confidentiality note.

A reviewer checks three things. First, the counts match the finding list. Second, no claim is stronger than the lab evidence. Third, the exclusions are visible. The example passes all three. Notice that no HTTP parameter, tool name, or CVSS (Common Vulnerability Scoring System) vector appears. Those belong in the technical report. See [[Technical-Summary]].

## Final reminder

Write this document last. If a finding changes after the executive report is drafted, regenerate the counts and the interpretation. A stale count in a short document is very visible. Never present the fictional example as a real report. Replace every value with verified engagement data and redact all sensitive material. See [[Final-Report-Review]] and [[Quality-Checklist]].

---

## Final reminder

Keep this document short and decision-focused. Write it last so it reflects the verified finding set. Generate counts from the findings. State exclusions and limitations. Ask for specific decisions. Never include real personal data or an unsupported claim. The fictional example is a shape to copy, not a report to reuse. See [[Executive-Summary]] and [[Quality-Checklist]].

---

## References

- [NIST Special Publication 800-115, Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST, 2008. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-26.
- [CVSS v4.0 Specification Document, version 1.2](https://www.first.org/cvss/v4.0/specification-document) — FIRST. Accessed 2026-11-26.
- [CISA Known Exploited Vulnerabilities Catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) — CISA. Accessed 2026-11-26.
- [Exploit Prediction Scoring System](https://www.first.org/epss/) — FIRST. Accessed 2026-11-26.
- [NIST Special Publication 800-30, Guide for Conducting Risk Assessments](https://csrc.nist.gov/pubs/sp/800/30/r1/final) — NIST. Accessed 2026-11-26.
