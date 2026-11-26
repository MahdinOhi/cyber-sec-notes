---
title: Retesting Reports
aliases:
  - Retest Reports
  - Remediation Verification Reports
tags:
  - penetration-testing
  - reporting
  - retesting
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Reporting
difficulty: intermediate
---

# Retesting Reports

> [!info]+ Key idea
>
> A retesting report records whether each original finding is fixed, still present, or not retested. It reuses the original reproduction steps, captures fresh evidence, and states a clear status for every item.

> [!warning]+ Authorization boundary
>
> Retest only systems and findings covered by a new or extended authorization. All examples are fictional. Do not assume the original scope still applies after remediation; confirm the boundary before any new test action.

---

## 1. What a retesting report is

A retesting report is a document that verifies the outcome of remediation. It follows an original assessment. The client fixes findings, then the tester checks each one under agreed conditions. The report records the result.

A retest is not a full new penetration test unless the client asks for one. It is a targeted verification of known findings. It may also close coverage gaps that were recorded as limitations, if the missing access is now available. See [[Testing-Limitations]].

The retest report has several jobs. It gives the client a clear closed or open status for each finding. It provides evidence for audits. It identifies fixes that did not work, including cases where the symptom moved to another endpoint. It records any new finding discovered during verification. See [[Findings-Structure]] and [[Quality-Checklist]].

The retest must use the original reproduction steps. Changing the steps destroys comparability. If the environment changed so much that the steps no longer apply, the report explains the change and defines an equivalent check. See [[Reproduction-Steps]].

> [!note]+ Terminology note
>
> A common status set is Verified Fixed, Still Present, Partially Fixed, Not Retested, and New Finding. Use a fixed status set so that every finding gets the same treatment. Define each status in the report.

---

## 2. Depth level 1: fundamentals in practice

A beginner can run and report a retest in five steps.

1. Confirm authorization and scope for the retest.
2. List every original finding with its identifier and severity.
3. Reuse the original reproduction steps without changes.
4. Capture fresh evidence for each result.
5. Assign a status and write a short explanation.

Imagine a fictional retest with four findings from an earlier engagement. PT-2026-001 is retested with two lab accounts and now returns an authorization error, so its status is Verified Fixed. PT-2026-002 is retested and the response header is present, so it is Verified Fixed. PT-2026-003 is retested and the verbose error still appears, so it is Still Present. PT-2026-004 was excluded from the retest window, so it is Not Retested. That is a complete retest report at the fundamentals level.

Notice that each status has evidence and a reason. "Verified Fixed" without a description of the test is weak. "Still Present" without fresh evidence is a claim. The report records what was done.

A beginner might assume a retest is a quick formality. It is not. A fix can be incomplete. A configuration change can be reverted. A code fix can cover one endpoint but not another. The retest is where the report proves its value.

> [!important]+ Fresh evidence only
>
> Do not reuse the original screenshot as proof of a retest. Capture new evidence with a new identifier and a new timestamp. The original evidence stays as the baseline. See [[Evidence-and-Screenshots]].

---

## 3. Depth level 2: core theory and mechanisms

A retest is a comparison experiment against a known baseline.

```mermaid
flowchart TD
  A["Original finding"] --> B["Original evidence"]
  A --> C["Original reproduction steps"]
  C --> D["Retest under new authorization"]
  D --> E["Fresh evidence"]
  E --> F["Compare with baseline"]
  F --> G["Status assigned"]
  G --> H["Verified Fixed"]
  G --> I["Still Present"]
  G --> J["Partially Fixed"]
  G --> K["Not Retested"]
  G --> L["New Finding"]
```

The diagram shows that the baseline and the new evidence are compared. The status comes from that comparison. A retest can also discover a new finding, which is reported separately with a new identifier. See [[Retest-Report-Template]].

Three mechanisms make retest reports reliable. The first is step reuse. The same procedure distinguishes a real fix from a different test. The second is fresh evidence. New captures prove the current state. The third is honest status. A finding that cannot be retested must be marked Not Retested, not quietly dropped.

Retest reports also handle limitations. If the original report said authenticated testing was impossible and credentials are now provided, the retest can close that gap. The report states that the limitation is addressed and records any new findings from the expanded coverage. See [[Testing-Limitations]].

Prioritization may change after remediation. A finding that was low priority may become the highest remaining risk once others are closed. The retest report can include an updated order. See [[Risk-Prioritization-Report]].

> [!note]+ Severity after remediation
>
> Do not silently change the original severity. If a fix reduces impact, the original finding keeps its original rating and the retest records the new observed state. If a new finding emerges, it receives its own vector and score. See [[CVSS-Scoring-in-Reports]].

---

## 4. Depth level 3: technical internals

Several details make a retest report technically sound.

Authorization. Confirm that a new written authorization or an extension covers the retest. A retest is a new activity, even if it is narrower. Record the authorization reference in the report. See [[Authorization-and-Written-Permission]] in Module 02.

Identifier mapping. Every original identifier must appear in the retest report. A missing identifier is a gap. Use a table with original ID, status, and new evidence ID.

Step fidelity. Copy the original reproduction steps verbatim. If an account name or a lab value changed, note the change in a separate line rather than editing the steps. This preserves comparability.

Evidence naming. Use a distinct prefix for retest evidence, such as `RT-2026-001-evidence-01.png`. This prevents confusion with the original evidence. State the capture date.

Status definitions. Define each status in the report. Verified Fixed means the reproduction steps no longer produce the original result. Still Present means they do. Partially Fixed means the original result is gone but a related weakness remains. Not Retested means no check was performed. New Finding means additional evidence revealed a separate weakness.

Partial fixes. A common failure is fixing one endpoint but not others. The retest should check the adjacent paths listed in the original recommendation. If related endpoints remain vulnerable, describe this as Partially Fixed or record a new finding. See [[Remediation-in-Reports]].

Scope changes. If the environment changed, such as a new version or a different network layout, state it. A retest against a changed system may need adjusted steps. Explain the adjustment and why it is equivalent.

Retest scoring. If a finding is Still Present, its original score usually stands. If a new finding is discovered, score it with its own CVSS v4.0 vector and label. Do not average scores across findings.

> [!warning]+ Do not claim a fix without evidence
>
> A statement from the client that a fix was deployed is not retest evidence. Verify the behavior yourself under authorization and capture fresh proof.

---

## 5. Depth level 4: practical implementation

A tester can assemble a retest report from the original finding set. The following fictional example is labeled illustrative and contains no real data.

```text
RETEST REPORT - Fictional example only

Authorization: Northwind Labs request NL-2026-18, approved 2026-11-24.
Original report: NL-2026-14, delivered 2026-11-14.
Retest window: 2026-11-25.

Status definitions: Verified Fixed, Still Present, Partially Fixed,
Not Retested, New Finding.

| Original ID | Original severity | Status | Evidence |
|-------------|-------------------|--------|----------|
| PT-2026-001 | High | Verified Fixed | RT-2026-001-evidence-01.txt |
| PT-2026-002 | Medium | Verified Fixed | RT-2026-002-evidence-01.png |
| PT-2026-003 | Low | Still Present | RT-2026-003-evidence-01.txt |
| PT-2026-004 | Low | Not Retested | None |

PT-2026-001 detail:
The original reproduction steps were repeated with two lab accounts.
Step 4 now returns an authorization error. Fresh evidence confirms the
change. Status: Verified Fixed.

PT-2026-003 detail:
The original steps were repeated. The verbose error still discloses the
internal path. Fresh evidence captured 2026-11-25 confirms the finding
remains. Status: Still Present. Same CVSS-B vector as the original
finding.

PT-2026-004 detail:
No retest was performed because the host was outside the retest window.
Status: Not Retested. The original finding remains open.

New findings: none.

Limitations closed: the original report noted that no API test token
was available. A token was supplied for the retest and the authenticated
check was performed.
```

The objective is a clear status for every original finding. There are no code dependencies. To use the format, replace fictional identifiers and dates with verified ones. Expected result: the client can see exactly what is closed and what remains. A common error is to omit a Not Retested item. Limitation: a short window may prevent full verification. Defensive relevance: operations teams can use the report to update their remediation tracker.

A small script can check that every original identifier appears in the retest report.

```python
# Purpose: confirm no original finding was omitted from a retest.
# Environment: local folder. Status: NOT_TESTED.

from pathlib import Path
import re

originals = {"PT-2026-001", "PT-2026-002", "PT-2026-003", "PT-2026-004"}
text = Path("retest-report.md").read_text(encoding="utf-8")
found = set(re.findall(r"PT-2026-\d{3}", text))
print("Missing IDs:", sorted(originals - found) or "none")
```

The objective is completeness, not scoring. The dependency is the Python standard library. Run it in a folder containing `retest-report.md`. Expected output is an empty list. A common error is an identifier variant with a different year. Limitation: the check does not verify evidence. Security implication: keep the report access-controlled.

> [!note]+ Validation label
>
> The script is marked NOT_TESTED because it was not executed for this note.

---

## 6. Depth level 5: advanced practice

Mature retest programs add structure and feedback.

State tracking. Each finding carries a lifecycle state from draft through closed. The retest updates that state and records the date. This supports program-level metrics.

Aggregated retest reports. Large engagements may involve several retest rounds. A consolidated view shows which findings closed in which round and how many attempts were needed. This reveals fix quality.

Regression checks. A retest should check that remediation did not introduce a new weakness. If a fix changes a service, basic validation around that service is appropriate within scope. Record any new finding separately.

Automation. Where safe, the original proof script is rerun with new evidence. Keep the human-readable steps authoritative. See [[Proof-of-Concept]].

Evidence comparison. Some reports present the original and retest evidence side by side. This makes the change obvious to a reviewer. Keep both files with stable identifiers.

Program learning. If a finding closes and later reappears, investigate whether the root cause was addressed. Feed this into future remediation advice. See [[Root-Cause-Analysis]].

> [!important]+ A retest is evidence of change
>
> The retest report does not restate the original report. It documents what changed since then. Keep it short, precise, and complete.

---

## 7. Common mistakes and how to avoid them

- Reusing original evidence. Fix: capture fresh evidence.
- Changing reproduction steps. Fix: copy them verbatim.
- Omitting a Not Retested finding. Fix: list every original identifier.
- Claiming a fix based on a client statement. Fix: verify under authorization.
- Silently changing the original severity. Fix: keep the original rating.
- Forgetting to close limitations. Fix: record which gaps were addressed.
- Missing new findings. Fix: report them with new identifiers.

---

## 8. How this note connects to the rest of Module 09

This note works with [[Retest-Report-Template]], [[Findings-Structure]], [[Reproduction-Steps]], [[Evidence-and-Screenshots]], [[Testing-Limitations]], [[Risk-Prioritization-Report]], and [[Quality-Checklist]]. Lifecycle context is in [[Retesting-and-Remediation-Verification]] in Module 01.

---

## 9. Worked example: a retest with mixed outcomes

The following fictional scenario shows how a retest is documented. All values are fictional.

The original report contained four findings. PT-2026-001 was High, PT-2026-002 was Medium, PT-2026-003 was Low, and PT-2026-004 was Low. The client deploys fixes for the first three and asks for verification under a new authorization. The retest window is one day.

The tester confirms the new authorization before any action. The retest report records the original report identifier, the new request reference, the approval date, and the window. This is important because a retest is a new activity even though it is narrow.

For PT-2026-001, the tester repeats the original four steps verbatim with two lab accounts. Step three now returns an authorization error instead of the other user's record. The tester captures a fresh response file with a retest identifier. The status is Verified Fixed. The reason states the new observed result.

For PT-2026-002, the tester repeats the original steps and confirms that the response header is present. A fresh screenshot is captured. The status is Verified Fixed.

For PT-2026-003, the tester repeats the original steps and the verbose error still appears. Fresh evidence is captured. The status is Still Present. The original CVSS (Common Vulnerability Scoring System) v4.0 vector and score remain unchanged because the finding itself was not fixed.

PT-2026-004 is outside the retest window. The tester does not touch it. The status is Not Retested. The report says it remains open from the original engagement.

The tester then closes a limitation. The original report said no API token was supplied. A token was provided for the retest, so the authenticated check was performed. The report states that this limitation is closed. A second limitation, the absence of an administrative role, remains open and is carried forward.

No new finding was discovered. The updated priority section says that PT-2026-003 is now the highest remaining open item, while keeping its original Low severity. The conclusion avoids an absolute claim and asks the client to schedule a further retest for the two open items.

---

## 10. Retest quality checks

A retest report should pass the following checks before delivery.

Authorization. A new or extended authorization exists and is referenced. The window is stated. See [[Authorization-and-Written-Permission]] in Module 02.

Completeness. Every original identifier appears exactly once in the results table. A script can compare the two sets. A missing identifier is a blocker.

Step fidelity. The original reproduction steps are reused verbatim. Any environment change is recorded as a separate note. The retest does not quietly substitute an easier check.

Fresh evidence. Each retested finding has a new artifact with a retest identifier and a new timestamp. Original evidence is never reused as proof of a retest. See [[Evidence-and-Screenshots]].

Status discipline. Only defined statuses are used. Each status has a reason. A client statement that a fix was deployed is not evidence; the tester must verify the behavior.

Severity integrity. Original severities are unchanged. A new finding gets a new identifier and its own vector. Scores are not averaged across findings. See [[CVSS-Scoring-in-Reports]].

Limitations. Closed limitations are marked closed with the reason. Remaining limitations are carried forward. New limitations discovered during retest are recorded. See [[Testing-Limitations]].

Conclusion. The conclusion states what was verified and what remains. It does not say the system is secure or fully remediated. It asks for the next decision. See [[Executive-Summary]] and [[Quality-Checklist]].

---

## 11. Quick reference for retest reports

A retest report must contain every original identifier exactly once. This is the first check and the most important. A missing identifier means the client cannot tell whether that finding was verified. Use a short script to compare the original and retest sets, then read the report yourself.

Use only the defined statuses. Verified Fixed, Still Present, Partially Fixed, Not Retested, and New Finding are enough for most engagements. Define them at the top. A new status invented mid-report creates confusion. A status without a reason is incomplete.

Fresh evidence is mandatory. Original evidence is the baseline, not proof of the retest. Every retested finding gets a new artifact with a retest prefix and a new timestamp. The two artifacts are compared. See [[Evidence-and-Screenshots]].

Do not change original severities. If a finding is Still Present, its original vector and score stand. If a fix reduces observed impact, record the new observation in the detail but keep the original rating as the baseline. A new weakness receives a new identifier and its own vector. See [[CVSS-Scoring-in-Reports]].

Close or carry forward limitations. If credentials were supplied for the retest, state that the earlier gap is closed and record what was newly tested. If the gap remains, carry it forward. A retest that silently ignores old limitations overstates coverage. See [[Testing-Limitations]].

Keep the conclusion factual. State how many findings were checked, how many are fixed, and what remains open. Ask for the next decision. Avoid absolute claims such as "fully remediated" or "secure." A retest verifies a defined set under defined conditions, nothing more. See [[Executive-Summary]] and [[Quality-Checklist]].

---

## Final reminder

A retest report documents change. It does not restate the original assessment. List every original identifier, reuse the original steps, capture fresh evidence, assign a defined status with a reason, close or carry forward limitations, and avoid absolute claims. Regenerate any summary that reflects finding status. A retest verifies a defined set under defined conditions and nothing more. See [[Retest-Report-Template]] and [[Quality-Checklist]].

One more practical check is worth adding to the review. Compare the evidence dates in the original report with those in the retest report. If the retest artifact carries the original date, it was reused by mistake. If the retest date falls outside the retest window, the artifact belongs to a different activity. Both errors are easy to make when many files share a naming pattern, and both destroy the value of the verification. A short script can list dates, but a human should confirm that each artifact matches its stated purpose. See [[Evidence-and-Screenshots]].

---

## One last consideration

Keep the retest report separate from the original report. Do not overwrite the original finding set with new statuses. The original report remains the baseline, and the retest report is the change record. Together they show what was found, what was fixed, and what remains. This separation matters for audits and for future testers who need to understand the history of a finding.

---

## References

- [NIST Special Publication 800-115, Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST, 2008. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-26.
- [CVSS v4.0 Specification Document, version 1.2](https://www.first.org/cvss/v4.0/specification-document) — FIRST. Accessed 2026-11-26.
- [Penetration Testing Execution Standard](https://www.pentest-standard.org/) — PTES contributors. Accessed 2026-11-26.
- [CISA Known Exploited Vulnerabilities Catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) — CISA. Accessed 2026-11-26.
- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE. Accessed 2026-11-26.
