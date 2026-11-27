---
title: Gap Assessment Case Study
module: Security Standards and Frameworks
category: Security Compliance
difficulty: Advanced
tags:
  - security-compliance
  - gap-assessment
  - case-study
  - risk-scoring
  - fictional-data
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://www.nist.gov/cyberframework
  - https://www.cisecurity.org/controls/v8-1
  - https://www.iso.org/standard/27001
---

# Gap Assessment Case Study

This note follows the fictional Meridian DataWorks team through a gap assessment. It shows how the team defined the target, scored risk, found gaps, and turned them into a prioritized list. Every number and event is fictional. The scoring method is an analytical teaching tool.

> [!info]+ Key idea
>
> A gap assessment compares the current state with a defined target. It produces a list of differences ranked by risk. The target must be a specific framework version or profile. Without a version, the word "gap" has no meaning.

## What the team wanted to know

In January 2026, Meridian's board asked three questions.

1. Are we ready for the SOC 2 Type II window that opens in March?
2. Which ISO/IEC 27001 areas are weakest?
3. Which gaps create the most risk to customer data?

The compliance lead translated these into a gap assessment with three targets: the SOC 2 Trust Services Criteria in scope, the ISMS requirements of ISO/IEC 27001, and the company's own risk appetite. NIST CSF 2.0 was used as a structuring lens. CIS Controls v8.1 was used to describe technical safeguards.

> [!note]+ Version discipline
>
> CIS Controls v8.1, NIST CSF 2.0, and PCI DSS v4.0.1 were verified from official pages on 2026-11-27. ISO and AICPA editions require manual verification because their pages blocked automated fetches. The assessment recorded this limitation on its cover page.

## Step 1: define current and target states

The team used four status values for each control.

- Implemented. The control operates and has evidence.
- Partially implemented. Some parts operate, or coverage is incomplete.
- Not implemented. No operating control exists.
- Not applicable. The control does not apply, with a recorded reason.

The target state was "implemented" for all controls in scope. For ISO, the target also included management system elements such as internal audit and management review. Those are not technical controls.

Meridian's fictional starting counts:

| Status | Count | Share |
|---|---:|---:|
| Implemented | 19 | 50 percent |
| Partially implemented | 12 | 32 percent |
| Not implemented | 5 | 13 percent |
| Not applicable | 2 | 5 percent |

The 17 controls that were partial or not implemented became the gap list. The two not-applicable items had written justifications. An unexplained "not applicable" is a gap in disguise.

## Step 2: score risk

The team used a simple 5 by 5 matrix. Likelihood and impact were each scored 1 to 5. Risk score was the product, giving 1 to 25. The bands were:

- 1 to 4: low.
- 5 to 9: moderate.
- 10 to 16: high.
- 17 to 25: critical.

The scale is an analytical teaching tool. It is not a NIST or ISO requirement. The organization must define its own scale and apply it consistently.

Likelihood questions:

- How accessible is the weakness to an attacker or an error?
- How often could it be exploited?
- How many systems or people are exposed?

Impact questions:

- Would customer data be exposed?
- Would a contractual obligation be breached?
- Would operations stop?
- Would a report or certificate be affected?

### Example scoring

Finding F-2026-03, the leaver access delay, was scored with likelihood 4 and impact 3, giving 12, high. The weakness was reachable by any terminated employee with knowledge of the system. The impact was limited to the analytics platform but involved customer data.

A vendor review backlog, F-2026-09, was scored likelihood 2 and impact 4, giving 8, moderate. The likelihood was lower because no incident had occurred. The impact was higher because a vendor could hold sensitive data.

> [!important]+ Inherent and residual
>
> The first score is inherent risk, before considering the control. After a remediation, the team rescored residual risk. A gap is not closed when the ticket closes. It closes when residual risk falls within appetite.

## Step 3: the assessment workflow

```mermaid
flowchart TD
  A["Set target version and scope"] --> B["Collect current-state evidence"]
  B --> C["Score each control status"]
  C --> D["Score inherent risk per gap"]
  D --> E["Identify quick wins"]
  E --> F["Group gaps by root cause"]
  F --> G["Rank by risk and effort"]
  G --> H["Assign owners and dates"]
  H --> I["Publish gap register"]
  I --> J["Feed into remediation plan"]
  J --> K["Rescore residual risk after fixes"]
  K --> C
```

The loop back to scoring matters. Risk is not static. A fix changes the score. A new system can create a new gap.

## Step 4: find gaps

The team found five clusters of gaps.

1. Access management. Late leaver removal and incomplete quarterly access reviews.
2. Change management. Three of 25 sampled changes lacked approval evidence.
3. Backup and recovery. The first-quarter restore test had no written result.
4. Vendor management. Two of 14 vendors had overdue reviews.
5. Evidence discipline. Several items lacked timestamps or source identifiers.

Clustering by cause revealed that clusters 1, 2, and 5 shared a theme: processes existed but were not enforced by systems. Cluster 3 was a documentation gap. Cluster 4 was a prioritization gap.

## Step 5: quick wins and effort

The team plotted each gap by risk and effort. Quick wins were high risk and low effort. They went first.

| Gap | Risk | Effort | Classification |
|---|---:|---|---|
| Late leaver removal | 12 | Medium | Priority one |
| Missing change approvals | 16 | Medium | Priority one |
| Undocumented restore test | 8 | Low | Quick win |
| Vendor review backlog | 8 | Medium | Scheduled |
| Evidence metadata gap | 6 | Low | Quick win |

The missing change approvals scored highest because an unapproved change could affect the whole platform. The restore test was a quick win because the team simply needed to document a test that had already happened.

> [!warning]+ Do not rank by effort alone
>
> A low-effort gap with low risk is not a priority. A high-risk gap with high effort still needs a plan and an owner. Effort changes sequence, not importance.

## Gap register example

```csv
gap_id,description,target,c_status,likelihood,impact,score,owner,due,status
G-2026-01,Leaver removal exceeds 5 days,Implemented,Partial,4,3,12,Marcus Hale,2026-03-31,Open
G-2026-02,Change approval evidence missing,Implemented,Partial,4,4,16,Leah Chen,2026-03-15,Open
G-2026-03,No Q1 restore test record,Implemented,Not implemented,2,4,8,Leah Chen,2026-02-28,Closed
G-2026-04,Vendor reviews overdue,Implemented,Partial,2,4,8,Daniel Okafor,2026-06-30,Open
G-2026-05,Evidence metadata incomplete,Implemented,Partial,2,3,6,Daniel Okafor,2026-03-10,Closed
```

Fictional data. Field names must be checked before analysis. A misspelled header breaks a script even when the data looks correct.

## Practical: scoring a register with Python

The script below reads a fictional gap register and prints gaps above a threshold. It uses the standard library.

Purpose: turn a scored register into a prioritized list. Prerequisites: Python 3.8 or later and a CSV file. Dependencies: none. No secrets are used.

```python
# gap_priority.py
# Fictional data. NOT_TESTED unless executed locally.
import csv

THRESHOLD = 10


def load(path):
    with open(path, newline="", encoding="utf-8") as handle:
        return list(csv.DictReader(handle))


def priority(rows, threshold=THRESHOLD):
    active = [row for row in rows if row["status"] == "Open"]
    high = [row for row in active if int(row["score"]) >= threshold]
    return sorted(high, key=lambda row: int(row["score"]), reverse=True)


if __name__ == "__main__":
    for row in priority(load("gaps.csv")):
        print(f"{row['gap_id']} score={row['score']} owner={row['owner']}")
```

Expected output format: one line per high-priority open gap, ordered by score. With the register above, G-2026-02 appears before G-2026-01. This output is illustrative and was not produced by execution. Error handling: a non-numeric score raises `ValueError`. A missing file raises `FileNotFoundError`. Security considerations: fictional data only. Limitations: the script ignores effort, dependencies, and residual risk. Testing method: run with the CSV above and confirm two lines in descending score order. Validation status: NOT_TESTED.

## Connecting gaps to frameworks

Each gap linked to several requirements. The team used the crosswalk from [[32-Control-Mapping-Case-Study]] to avoid duplicate work.

- G-2026-01 linked to CIS Control 5 and Control 6 themes, a Protect function outcome in NIST CSF 2.0, an access control topic in ISO/IEC 27001, and a Common Criteria access area in SOC 2.
- G-2026-02 linked to a secure configuration theme, a Protect function outcome, an operations topic, and PCI DSS Requirement 12 for policy.
- G-2026-05 linked to an audit log theme and PCI DSS Requirement 10.

The links were navigation aids. The team did not claim that one fix satisfied every requirement in full. The master matrix in [[49-Master-Cross-Framework-Matrix]] shows the same principle at scale.

## Common mistakes in gap assessment

- Comparing to a framework without a version.
- Treating "not applicable" as a conclusion rather than a claim needing evidence.
- Scoring impact without considering the data involved.
- Ranking by the loudest stakeholder.
- Closing a gap when a ticket closes instead of when risk falls.
- Ignoring gaps in management system elements such as internal audit.
- Forgetting to rescore after a change in scope.

## Advanced topics

- Target profiles. NIST CSF 2.0 profiles describe a current and a target state. A gap assessment is the difference between them. Meridian used a lightweight profile for its internal view.
- Capability maturity. Some assessments rate maturity levels rather than binary status. A control can exist but be inconsistent.
- Dependency mapping. One fix can unblock several gaps. Sequence work by dependency.
- Uncertainty. Record confidence with each status. A low-confidence "implemented" is a candidate for testing.
- Continuous gap assessment. Automated tests can update status daily. The human judgment of applicability still needs review.

## Summary

A gap assessment needs a defined target, an evidence-based current state, a scoring method, and a published register. Meridian scored 17 gaps, grouped them into five clusters, and prioritized by risk and effort. Gaps fed directly into the remediation plan. Scores changed after fixes. The method is analytical and fictional, but the discipline of versioning, scoring, and rescore is transferable. See [[34-Remediation-Planning-Case-Study]] for what happened next.

### The likelihood scale in detail

Meridian wrote a five-point likelihood scale before scoring. A scale without descriptions produces inconsistent scores.

| Score | Description | Example |
|---|---|---|
| 1 | Rare. Requires unusual conditions | A misconfiguration in a rarely used test system |
| 2 | Unlikely. Possible but not expected this year | A vendor review missed by one week |
| 3 | Possible. Could happen in a normal year | A patch missed on a non-internet host |
| 4 | Likely. Expected without a control | A leaver account left active |
| 5 | Almost certain. Happens routinely | An unapproved change in a busy release week |

The descriptions matter more than the numbers. A scorer who reads "leaver account left active" and assigns 2 must explain why. Meridian requires a one-line reason for any score outside the description band.

### The impact scale in detail

| Score | Description | Example |
|---|---|---|
| 1 | Negligible. No data or service effect | A missing label on an internal document |
| 2 | Minor. Small rework, no data exposure | A ticket without a second approver |
| 3 | Moderate. Limited data or service effect | A former staff account with access to non-sensitive data |
| 4 | Major. Sensitive data or service disruption | A critical unpatched internet host |
| 5 | Severe. Wide data exposure or extended outage | Loss of the production database |

Impact is about consequence, not effort. A cheap fix can address a severe impact. The team must not lower impact because the fix is easy.

### Worked scoring of all gaps

The table shows the full fictional scoring set. It uses the scales above.

| Gap | Likelihood | Impact | Inherent | Band |
|---|---:|---:|---:|---|
| G-2026-01 Leaver removal | 4 | 3 | 12 | High |
| G-2026-02 Change approvals | 4 | 4 | 16 | High |
| G-2026-03 Restore test record | 2 | 4 | 8 | Moderate |
| G-2026-04 Vendor reviews | 2 | 4 | 8 | Moderate |
| G-2026-05 Evidence metadata | 2 | 3 | 6 | Moderate |
| G-2026-06 Encryption waiver expired | 3 | 4 | 12 | High |
| G-2026-07 MFA gap on legacy system | 5 | 4 | 20 | Critical |
| G-2026-08 Network diagram stale | 3 | 2 | 6 | Moderate |
| G-2026-09 Backup retention undefined | 2 | 3 | 6 | Moderate |
| G-2026-10 Training completion low | 4 | 2 | 8 | Moderate |
| G-2026-11 Incident contact list stale | 3 | 3 | 9 | Moderate |
| G-2026-12 Patch cadence undefined | 4 | 4 | 16 | High |
| G-2026-13 Public bucket created by script | 3 | 5 | 15 | High |
| G-2026-14 SoA not reviewed | 2 | 3 | 6 | Moderate |
| G-2026-15 Log review infrequent | 3 | 4 | 12 | High |
| G-2026-16 Internal audit plan missing | 2 | 3 | 6 | Moderate |
| G-2026-17 Management review notes absent | 2 | 3 | 6 | Moderate |

Fictional data. The critical item was the legacy MFA gap. It became R-06 in [[34-Remediation-Planning-Case-Study]] after the waiver reached its expiry.

### Defining the target per framework

A gap assessment has no meaning without a target. Meridian wrote a target statement for each framework.

- SOC 2: all controls in scope for the Security criterion must be implemented and evidenced for the full observation window.
- ISO/IEC 27001: management system clauses must operate, and the SoA must record every Annex A decision. Edition to be verified manually.
- PCI DSS v4.0.1: all applicable requirements for the CDE must be in place, with SAQ, AOC, and ASV artifacts.
- NIST CSF 2.0: current profile outcomes must be met where the internal control catalog maps to them.
- CIS Controls v8.1: IG1 safeguards must be implemented, with selected IG2 safeguards for sensitive data.

> [!note]+ Internal targets versus external requirements
>
> The SOC 2, ISO, and PCI targets come from obligations. The CSF and CIS targets are internal decisions. Do not describe the internal ones as legal requirements.

### Interview guide for assessors

Assessors used a standard set of questions for each control. Standard questions reduce variance between interviewers.

1. What is the intended outcome of this control?
2. Who owns it?
3. How does it operate on a normal day?
4. What evidence does it produce?
5. What happened the last time it failed?
6. How would you know if it stopped working?
7. Which frameworks does it support?

Question 5 often revealed more than the evidence. For the vendor review control, the owner said the last failure was two quarters ago. That admission matched the backlog found in the ticket system.

### Scoring bias and how to reduce it

- Recency bias. A recent incident raises likelihood. Fix by using the written scale.
- Effort bias. An easy fix lowers the score. Fix by scoring impact independently.
- Authority bias. A senior person's opinion dominates. Fix by collecting scores before the meeting.
- Framework bias. A control linked to a contract is scored higher. Fix by separating obligation from impact.

Meridian collected scores in a form before the review meeting. The meeting then discussed disagreements only. That reduced the time spent arguing and improved consistency.

### Detailed practical: a banding function

The script below assigns a band to a score. It uses the standard library.

```python
# banding.py
# Fictional data. NOT_TESTED unless executed locally.
BANDS = [(17, "Critical"), (10, "High"), (5, "Moderate"), (1, "Low")]


def band(score):
    for threshold, name in BANDS:
        if score >= threshold:
            return name
    return "Unknown"


if __name__ == "__main__":
    for value in [20, 16, 12, 8, 6, 3]:
        print(f"{value}: {band(value)}")
```

Purpose: apply one banding rule across all assessments. Prerequisites: Python 3.8 or later. Dependencies: none. No secrets. Expected output format: one line per value with its band. With the values above, the bands are Critical, High, High, Moderate, Moderate, and Low. This output is illustrative and was not produced by execution. Error handling: a score below 1 returns `Unknown`. A production version should reject invalid input. Security considerations: fictional data only. Limitations: the thresholds are an organizational choice, not a standard requirement. Testing method: pass 17 and confirm `Critical`. Validation status: NOT_TESTED.

### Assessment outputs

A gap assessment produces four artifacts.

1. The gap register with scores and owners.
2. A target statement per framework.
3. A list of explicit "not applicable" items with reasons.
4. A short executive summary with the top five gaps.

The executive summary is not the register. It is one page. Meridian's summary named the legacy MFA gap, the change approval gap, and the vendor backlog as the top three. The board could act on that page.

### Common assessment errors continued

- Scoring controls rather than risks. A control status is not a risk score.
- Treating a framework requirement as automatically applicable. Applicability needs a reason.
- Using last year's scores after a scope change.
- Failing to record who scored what.
- Closing the assessment when the register is published. The register must be rescored after fixes.

### From gap register to decision

A gap register is not a decision document. Meridian converted the top items into decisions at the steering committee. Each decision had one of four outcomes.

1. Fix. Assign an owner, a date, and a verification method.
2. Accept. Record residual risk, a compensating control, an expiry, and an approver.
3. Defer. Record why the item can wait and when it will be revisited.
4. Transfer. Move the risk to a supplier through a contract, with evidence of the supplier's control.

The four outcomes are exhaustive for a gap that cannot be ignored. A fifth outcome, "ignore," is not acceptable. An ignored gap remains on the register with a score. Hiding it does not remove the risk.

The committee took these decisions in February 2026. Thirteen gaps became fixes. Two became time-limited acceptances. One was transferred to a supplier. One was deferred to the next quarter with a named review date. The decisions are fictional.

### Evidence for each status

A status must be supported. Meridian required one evidence item per status claim.

| Status | Required evidence |
|---|---|
| Implemented | A test result covering the period and population |
| Partially implemented | A test result plus a list of uncovered items |
| Not implemented | An interview note plus a search of the control repository |
| Not applicable | A written reason with an approver |

The "not applicable" row is the most important. A team can declare anything out of scope to make an assessment look clean. Requiring an approver and a reason converts a claim into a record. Meridian had two not-applicable items. One was physical access to a data centre because the company used a cloud provider. The other was a payment card control that applied only to a different service model. Both were reviewed by the CISO.

### Interview notes as evidence

Interview notes are weak evidence of operation but useful evidence of applicability. An assessor asked the platform lead whether a control applied to demo environments. The answer revealed that demo used the same identity provider. The control applied there too. That changed the population from one environment to three.

Record interviews with four fields: date, interviewer, interviewee, and a summary in the interviewee's words where possible. Do not write "the interviewee confirmed compliance." Write the question and the answer. A reader who disagrees with a conclusion can check the raw material.

### Rescoring after remediation

Rescoring is not a clerical task. The team repeats the scoring with the same scales after verification. A score that does not fall means the fix did not touch the cause. R-03 in [[34-Remediation-Planning-Case-Study]] kept a residual score of 6 because the vendor backlog was reduced but not eliminated. The team did not claim success. It scheduled another review.

Meridian stores every score with a date. A trend of scores is more informative than a single value. A rising score in one area can be caused by a scope change. The narrative must say so.

### Detailed practical: applicability check

The script below checks fictional applicability records for missing reasons. It uses the standard library.

```python
# applicability.py
# Fictional data. NOT_TESTED unless executed locally.
import json


def check(rows):
    issues = []
    for row in rows:
        identifier = row.get("control_id", "NO_ID")
        if row.get("status") == "Not applicable":
            if not row.get("reason"):
                issues.append(f"{identifier}: missing reason")
            if not row.get("approver"):
                issues.append(f"{identifier}: missing approver")
    return issues


if __name__ == "__main__":
    with open("applicability.json", encoding="utf-8") as handle:
        rows = json.load(handle)
    problems = check(rows)
    print("\n".join(problems) if problems else "OK")
```

Purpose: block unexplained exclusions. Prerequisites: Python 3.8 or later and a JSON file. Dependencies: none. No secrets. Expected output format: one line per issue or `OK`. This output is illustrative and was not produced by execution. Error handling: invalid JSON raises `JSONDecodeError`. Missing files raise `FileNotFoundError`. Security considerations: internal fictional data only. Limitations: the script cannot judge whether a reason is valid. Testing method: add a not-applicable row without an approver and confirm an issue line. Validation status: NOT_TESTED.

### A closing caveat

The scores in this case are fictional teaching values. The 5 by 5 scale is an internal decision, not a requirement from NIST or ISO. A real organization must define its own scale, document the descriptions, and apply them consistently. The value of the case is the sequence: define a target, gather evidence, score, assign owners, and rescoring after remediation.

## References

- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) — NIST. Accessed 2026-11-27. Profiles and Informative References used as structural guidance.
- [CIS Controls v8.1](https://www.cisecurity.org/controls/v8-1) — Center for Internet Security. Accessed 2026-11-27.
- [ISO 27001 official page](https://www.iso.org/standard/27001) — ISO. Automated fetch returned HTTP 403 on 2026-11-27. Manual verification required. Accessed 2026-11-27.
- [PCI SSC Document Library](https://www.pcisecuritystandards.org/document_library/) — PCI Security Standards Council. Accessed 2026-11-27.
- [AICPA CIMA](https://www.aicpa-cima.com/) — AICPA CIMA. Article paths returned HTTP 404 on 2026-11-27. Manual verification required. Accessed 2026-11-27.
