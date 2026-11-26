---
title: Technical Findings Report Template
aliases:
  - Technical Findings Template
tags:
  - penetration-testing
  - reporting
  - template
  - technical
type: template
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Reporting
difficulty: beginner
---

# Technical Findings Report Template

> [!info]+ Key idea
>
> This template collects complete technical findings for an engineering audience. It provides a summary index, full finding blocks, an evidence index, and a consistency check. The reusable text is generic; the example is fictional.

> [!warning]+ Authorization boundary
>
> Use only findings from authorized work. The example is fictional. Redact tokens, keys, personal data, and internal details outside scope before distribution.

---

## How to use this template

1. Keep one source file per finding using [[Vulnerability-Finding-Template]].
2. Build the index from those files so identifiers and titles match.
3. Insert the full blocks below, or link to the finding files if the report is digital.
4. Generate severity counts from the finding set.
5. Confirm each score has a vector and a nomenclature label.
6. Review with [[Quality-Checklist]] and [[Final-Report-Review]].

Writing guidance is in [[Technical-Summary]], [[Findings-Structure]], and [[CVSS-Scoring-in-Reports]].

---

## Reusable technical structure

```text
TECHNICAL FINDINGS REPORT - [engagement name]

1. DOCUMENT CONTROL
Version: [draft / final]
Date: [YYYY-MM-DD]
Classification: [confidential handling instruction]
Author: [tester or team]
Reviewer: [independent reviewer]

2. TECHNICAL SUMMARY
[Short orientation for engineers. State the assets tested, the box
model, the tool classes, and the phases performed. List finding counts.
Name the method standards used.]

| Severity | Count | Finding IDs |
|----------|-------|-------------|
| Critical | [n] | [IDs] |
| High | [n] | [IDs] |
| Medium | [n] | [IDs] |
| Low | [n] | [IDs] |

3. FINDINGS INDEX
| ID | Title | Severity | Score label | Asset | Status |
[Generate this table from the finding files. Do not retype titles.]

4. FULL FINDINGS
[Insert one complete finding block per weakness in priority order.
Each block contains: Finding ID, Title, Severity, CVSS vector and score,
Affected asset, Affected endpoint or component, Description, Technical
explanation, Root cause, Preconditions, Reproduction steps, Evidence,
Impact, Likelihood, Remediation, References, Retest status.]

5. REJECTED OBSERVATIONS
[Short list of scanner results that were investigated and not confirmed,
with the reason for rejection. These are not findings and get no score.]

6. ROOT CAUSE THEMES
[Group findings by shared cause. Name the control change that would
close each group.]

7. EVIDENCE INDEX
| Evidence ID | Finding ID | Type | Asset | Date | Caption |
[Reference controlled storage location, not raw content.]

8. CONSISTENCY CHECK
[Confirm that summary counts match the index, identifiers match across
sections, all scores have vectors and labels, and all evidence exists.]

9. REFERENCES
[Real sources with organization, URL, version or date, and access date.]
```

---

## Section guidance

Document control. Record version and reviewer. This makes it clear which version is authoritative. See [[Final-Report-Review]].

Technical summary. Write for engineers. Name assets and tool classes, but do not reproduce tool manuals. Module 05 tool notes are referenced with path text. See [[Technical-Summary]].

Findings index. Generate it from the finding files. A hand-typed index drifts out of sync with the full findings. See [[Report-Writing-Workflow]].

Full findings. Keep the exact field set from [[Vulnerability-Finding-Template]]. Do not omit preconditions or "not demonstrated" lines.

Rejected observations. Recording them shows rigor and prevents a future tester from repeating the investigation. They are not findings. See [[Testing-Limitations]].

Root cause themes. Grouping findings by cause helps the client fix shared controls. See [[Root-Cause-Analysis]].

Evidence index. A table is appropriate here. Each row carries an identifier, finding reference, asset, date, and caption. See [[Evidence-and-Screenshots]].

Consistency check. Run mechanical checks before review. See [[Quality-Checklist]].

---

## Fictional example — not a real report

The following excerpt shows the intended structure. All values are fictional.

```text
TECHNICAL FINDINGS REPORT - Northwind Labs lab assessment (fictional)

1. DOCUMENT CONTROL
Version: final 1.0
Date: 2026-11-14
Classification: confidential, need to know
Author: lab instructor
Reviewer: independent lab reviewer

2. TECHNICAL SUMMARY
The assessment covered LAB-WEB-01 and LAB-API-01 on an internal lab
network with a gray-box model. Work included service enumeration,
endpoint mapping, request analysis, and controlled validation. Tool
classes included a network scanner, an intercepting proxy, and evidence
capture tooling. Full tool documentation is in Module 05. Methods
followed NIST SP 800-115 and the OWASP Web Security Testing Guide.

| Severity | Count | Finding IDs |
|----------|-------|-------------|
| Critical | 0 | none |
| High | 1 | PT-2026-001 |
| Medium | 2 | PT-2026-002, PT-2026-003 |
| Low | 1 | PT-2026-004 |

3. FINDINGS INDEX
| ID | Title | Severity | Label | Asset | Status |
|----|-------|----------|-------|-------|--------|
| PT-2026-001 | Cross-customer record access | High | CVSS-B | LAB-API-01 | open |
| PT-2026-002 | Stored script in feedback | Medium | CVSS-B | LAB-WEB-01 | open |
| PT-2026-003 | Reflected input in search | Medium | CVSS-B | LAB-WEB-01 | open |
| PT-2026-004 | Verbose error message | Low | CVSS-B | LAB-WEB-01 | open |

4. FULL FINDINGS
[PT-2026-001 block with all required fields, including the vector
CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N and
score 7.1 CVSS-B. The remaining blocks follow the same structure.]

5. REJECTED OBSERVATIONS
- Scanner alert for an outdated library on LAB-WEB-01. Manual version
  check showed the patched build. Rejected as a false positive.
- Alert for an open database port on LAB-DB-01. Host was outside scope
  and was not touched. Recorded only as an observation.

6. ROOT CAUSE THEMES
- Missing server-side ownership check: PT-2026-001.
- Missing context-aware output encoding: PT-2026-002, PT-2026-003.
- Insecure default configuration: PT-2026-004.

7. EVIDENCE INDEX
| Evidence ID | Finding | Type | Asset | Date | Caption |
|-------------|---------|------|-------|------|---------|
| PT-2026-001-evidence-01.txt | PT-2026-001 | text | LAB-API-01 | 2026-11-11 | Redacted response showing one other-user record |
| PT-2026-002-evidence-01.png | PT-2026-002 | image | LAB-WEB-01 | 2026-11-12 | Rendered marker in feedback view |

8. CONSISTENCY CHECK
Counts match the finding index. All four findings have vectors and
labels. All referenced evidence files exist and are redacted. No
out-of-scope asset appears in a finding.

9. REFERENCES
NIST SP 800-115, OWASP Web Security Testing Guide, OWASP Top 10 2025,
FIRST CVSS v4.0 specification. All accessed 2026-11-26.
```

Explain the example in the text: the index and full findings use the same titles, the rejected observations show verification, and the consistency check records what was validated.

---

## Common mistakes

- Retyping titles instead of generating the index.
- Omitting rejected observations.
- Showing a score without its vector and label.
- Missing evidence files.
- Including raw tool manuals instead of path references.
- Leaving the consistency check blank.
- Publishing unredacted evidence.

---

## Customizing this template

This template is built around one rule: the finding files are the source of truth. The index, the counts, and the evidence references are generated from them. If a tester types the index by hand, it will eventually disagree with the full findings. Generate it instead. A short script can read finding files and produce the table, but the principle matters more than the script.

The rejected observations section is often skipped. It should not be. A scanner result that was investigated and dismissed is useful information. It shows that the tester verified rather than copied. It also prevents a future tester from repeating the same investigation. Give each rejected observation a short reason. Do not assign a severity or a CVSS (Common Vulnerability Scoring System) vector, because it is not a finding. See [[Testing-Limitations]].

The evidence index is a table because it supports comparison. Each row names the artifact, the finding, the type, the asset, the date, and a short caption. It points to controlled storage. It does not embed raw content. A reviewer can open the artifact and confirm the caption. See [[Evidence-and-Screenshots]].

## Walkthrough of the fictional excerpt

The fictional report starts with document control. Version, date, classification, author, and reviewer are recorded. The technical summary names two assets, the box model, the phases, the tool classes, and the standards. The severity table gives counts and identifiers generated from finding files.

The findings index lists four findings with titles, severities, labels, assets, and statuses. The full findings section is abbreviated in the example. In a real report, each block contains all fields from [[Vulnerability-Finding-Template]]. The rejected observations section shows one false positive and one out-of-scope alert. This demonstrates that the tester separated analysis from reporting.

The root cause themes group findings by shared controls. The evidence index shows two artifacts with captions. The consistency check states what was validated: counts, vectors, evidence, and scope. The references list real sources with an access date. A reviewer can work through the document in the order presented and confirm each claim. See [[Final-Report-Review]].

## Final reminder

Do not paste tool manuals into the report. Reference the relevant module with path text such as `05-Linux-and-Ethical-Hacking-Tools/`. Do not include raw credential values in evidence. Use placeholders. If a block is not applicable, remove it rather than leaving an empty heading. Keep the finding fields intact, because they are what makes each finding reproducible. See [[Quality-Checklist]] and [[Report-Writing-Workflow]].

---

## Final reminder

Generate the index and counts from finding files. Keep rejected observations separate from findings. Reference tool documentation by path text instead of duplicating it. Redact all captures. Run the consistency check before review and fix any mismatch at its source rather than in the summary. See [[Report-Writing-Workflow]] and [[Quality-Checklist]].

---

## References

- [NIST Special Publication 800-115, Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST, 2008. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-26.
- [CVSS v4.0 Specification Document, version 1.2](https://www.first.org/cvss/v4.0/specification-document) — FIRST. Accessed 2026-11-26.
- [CVSS v4.0 Calculator](https://www.first.org/cvss/calculator/4.0) — FIRST. Accessed 2026-11-26.
- [MITRE CWE](https://cwe.mitre.org/) — MITRE. Accessed 2026-11-26.
- [CISA Known Exploited Vulnerabilities Catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) — CISA. Accessed 2026-11-26.
