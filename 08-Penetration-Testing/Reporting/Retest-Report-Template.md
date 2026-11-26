---
title: Retest Report Template
aliases:
  - Remediation Verification Report Template
tags:
  - penetration-testing
  - reporting
  - template
  - retest
type: template
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Reporting
difficulty: beginner
---

# Retest Report Template

> [!info]+ Key idea
>
> This template records whether each original finding is fixed, still present, partially fixed, or not retested. It reuses the original steps, requires fresh evidence, and states a clear status for every identifier. The example is fictional.

> [!warning]+ Authorization boundary
>
> Retest only under a new or extended authorization. The example is fictional. Do not reuse original evidence, do not change reproduction steps silently, and do not test assets outside the retest scope.

---

## How to use this template

1. Confirm the retest authorization and window before any action.
2. List every original finding identifier from the original report.
3. Copy the original reproduction steps verbatim.
4. Capture fresh evidence with a retest identifier.
5. Assign one status per finding and write a short reason.
6. Review with [[Quality-Checklist]] before delivery.

Guidance is in [[Retesting-Reports]], [[Reproduction-Steps]], and [[Evidence-and-Screenshots]]. Lifecycle context is in [[Retesting-and-Remediation-Verification]] in Module 01.

---

## Reusable retest structure

```text
RETTEST REPORT - [engagement name]

1. DOCUMENT CONTROL
Version: [draft / final]
Date: [YYYY-MM-DD]
Original report: [identifier and delivery date]
Retest authorization: [request reference and approval date]
Retest window: [dates]
Classification: [confidential handling instruction]

2. RETTEST SUMMARY
[Short section. State which findings were retested, how many are now
verified fixed, how many remain open, and any new findings. Name the
original report and the retest scope. State any limitation.]

3. STATUS DEFINITIONS
Verified Fixed: original steps no longer produce the original result.
Still Present: original steps still produce the original result.
Partially Fixed: the original result changed but a related weakness
  remains.
Not Retested: no check was performed in this window.
New Finding: a separate weakness was discovered during verification.

4. RESULTS TABLE
| Original ID | Original severity | Status | Fresh evidence ID | Reason |
[Every original identifier must appear exactly once.]

5. DETAILED RESULTS
[For each original finding, write a short block:
- Original ID and title
- Reproduction steps reused verbatim
- Change note if the environment changed
- Fresh evidence identifier and caption
- Observed result
- Status and reason]

6. LIMITATIONS CLOSED OR CARRIED FORWARD
[State which original limitations were addressed, for example by
supplying credentials. List limitations that remain.]

7. NEW FINDINGS
[Insert a full finding block using the Vulnerability Finding Template
for each new weakness, with a new identifier and its own CVSS v4.0
vector.]

8. UPDATED PRIORITIES
[If the remaining set changes the fix order, state the new order and
the reason. Keep original severities unchanged.]

9. EVIDENCE INDEX
| Evidence ID | Finding ID | Type | Asset | Date | Caption |

10. CONCLUSION
[One short paragraph stating the overall result and what the client
should do next. Avoid absolute claims such as "fully remedinated."]

11. REFERENCES
[Real sources with organization, URL, and access date.]
```

---

## Section guidance

Document control. Record both the original report and the retest authorization. A retest is a new activity and needs its own permission. See [[Testing-Limitations]].

Status definitions. Define statuses once so every finding is treated the same. Do not invent a new status mid-report.

Results table. Include every original identifier. Use a script to confirm none is missing. See [[Retesting-Reports]].

Detailed results. Reuse the original reproduction steps verbatim. If the environment changed, explain the equivalent check. Capture fresh evidence. See [[Reproduction-Steps]] and [[Evidence-and-Screenshots]].

Limitations. A retest can close an original limitation if access is now available. Record that explicitly. Carry forward gaps that remain. See [[Testing-Limitations]].

New findings. Give each new weakness a new identifier and a complete finding block. Do not fold a new issue into an original finding. See [[Vulnerability-Finding-Template]].

Updated priorities. Closing high-severity findings changes the relative order of the remainder. State the new order and why. See [[Risk-Prioritization-Report]].

Conclusion. Keep it short and factual. Do not claim that a system is secure. State what was verified and what remains. See [[Executive-Summary]].

---

## Fictional example — not a real report

The following excerpt shows the intended style. All values are fictional.

```text
RETTEST REPORT - Northwind Labs lab assessment (fictional)

1. DOCUMENT CONTROL
Version: final 1.0
Date: 2026-11-26
Original report: NL-2026-14, delivered 2026-11-14
Retest authorization: request NL-2026-18, approved 2026-11-24
Retest window: 2026-11-25
Classification: confidential, need to know

2. RETTEST SUMMARY
Northwind Labs requested verification of four findings from the earlier
lab assessment. Three findings were retested and one was outside the
retest window. Two are now Verified Fixed, one is Still Present, and one
is Not Retested. No new finding was identified. The original report
remains the baseline.

3. STATUS DEFINITIONS
Verified Fixed: original steps no longer produce the original result.
Still Present: original steps still produce the original result.
Partially Fixed: the original result changed but a related weakness
  remains.
Not Retested: no check was performed in this window.
New Finding: a separate weakness was discovered during verification.

4. RESULTS TABLE
| Original ID | Severity | Status | Evidence | Reason |
|-------------|----------|--------|----------|--------|
| PT-2026-001 | High | Verified Fixed | RT-2026-001-evidence-01.txt | Authorization error now returned |
| PT-2026-002 | Medium | Verified Fixed | RT-2026-002-evidence-01.png | Header now present |
| PT-2026-003 | Low | Still Present | RT-2026-003-evidence-01.txt | Verbose error unchanged |
| PT-2026-004 | Low | Not Retested | none | Host outside retest window |

5. DETAILED RESULTS
PT-2026-001 - Cross-customer record access in the order endpoint
Original steps were repeated with two lab accounts. Step 3 now returns
an authorization error for the second account. The first account can
still read its own record. Fresh evidence captured 2026-11-25. Status:
Verified Fixed.

PT-2026-003 - Verbose error message
Original steps were repeated. The response still discloses the internal
path. Fresh evidence captured 2026-11-25. Status: Still Present. The
original CVSS-B vector and score remain unchanged.

6. LIMITATIONS CLOSED OR CARRIED FORWARD
Closed: the original report noted that no API test token was supplied.
A token was provided for the retest and the authenticated check was
performed.
Carried forward: no administrative role was available in either test.

7. NEW FINDINGS
None.

8. UPDATED PRIORITIES
With PT-2026-001 and PT-2026-002 closed, PT-2026-003 is now the highest
remaining open finding. Its original Low severity is unchanged.

9. EVIDENCE INDEX
| Evidence ID | Finding | Type | Asset | Date |
|-------------|---------|------|-------|------|
| RT-2026-001-evidence-01.txt | PT-2026-001 | text | LAB-API-01 | 2026-11-25 |
| RT-2026-002-evidence-01.png | PT-2026-002 | image | LAB-WEB-01 | 2026-11-25 |
| RT-2026-003-evidence-01.txt | PT-2026-003 | text | LAB-WEB-01 | 2026-11-25 |

10. CONCLUSION
Three of four original findings were checked. Two are verified fixed and
one remains open. PT-2026-004 was not retested and remains open. The
client should schedule a further retest for the remaining items once a
window is agreed.

11. REFERENCES
NIST SP 800-115, FIRST CVSS v4.0 specification, OWASP Web Security
Testing Guide. All accessed 2026-11-26.
```

Explain the example in the text: it lists every original identifier, uses fresh retest evidence, closes a limitation, and avoids an absolute security claim.

---

## Common mistakes

- Reusing original evidence as retest proof.
- Changing reproduction steps without a note.
- Omitting a Not Retested finding.
- Claiming a fix based on a client statement.
- Silently changing the original severity.
- Forgetting to close or carry forward limitations.
- Writing "fully remediated" when items remain open.

---

## Customizing this template

A retest report is deliberately narrow. It does not restate the original methodology or repeat every finding in full. It records the verification of a known set. The only exceptions are a new finding discovered during verification or a limitation that was closed. Both get their own short sections.

The authorization line is not optional. A retest is a new activity with a new window and a new permission. If the original authorization has expired, stop and request a new one. Record the new reference in document control. This protects both the tester and the client. See [[Authorization-and-Written-Permission]] in Module 02.

Status discipline makes or breaks a retest report. Define the statuses once and apply them uniformly. A client statement that a fix was deployed is not evidence. The tester must repeat the original steps and observe a new result. If the steps no longer apply because the environment changed, write an equivalent check and explain it. Never quietly change the steps to make the result look better. See [[Reproduction-Steps]].

## Walkthrough of the fictional example

The fictional report references the original report and a new authorization. The summary states that three of four findings were retested, two are fixed, one remains, and one was out of the window. The status definitions appear before the results table so the reader knows what each label means.

The results table includes all four original identifiers. Each row has a severity, a status, an evidence identifier, and a short reason. The detailed results repeat the original steps verbatim for the first finding and state the new result. For the finding that remains, the original CVSS (Common Vulnerability Scoring System) v4.0 vector is kept. The limitations section closes the missing-token gap and carries forward the missing administrative role.

The conclusion states the counts and asks for a further retest. It does not claim that the system is secure. The evidence index uses retest identifiers, so no one can confuse new evidence with the baseline. A reviewer can compare the two sets directly. See [[Evidence-and-Screenshots]].

## Final reminder

Keep original severities unchanged. A fix may change what is observed, but the original rating described the original finding. If a new weakness appears, give it a new identifier and a complete finding block with its own vector. Regenerate any summary that reflects finding status. See [[Quality-Checklist]] and [[Risk-Prioritization-Report]].

---

## References

- [NIST Special Publication 800-115, Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST, 2008. Accessed 2026-11-26.
- [CVSS v4.0 Specification Document, version 1.2](https://www.first.org/cvss/v4.0/specification-document) — FIRST. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-26.
- [Penetration Testing Execution Standard](https://www.pentest-standard.org/) — PTES contributors. Accessed 2026-11-26.
- [CISA Known Exploited Vulnerabilities Catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) — CISA. Accessed 2026-11-26.
- [Exploit Prediction Scoring System](https://www.first.org/epss/) — FIRST. Accessed 2026-11-26.
