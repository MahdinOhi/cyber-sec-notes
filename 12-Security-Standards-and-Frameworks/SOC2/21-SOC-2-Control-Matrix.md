---
title: SOC 2 Control Matrix
module: Security Standards and Frameworks
category: SOC 2
difficulty: Intermediate
tags:
  - soc-2
  - control-matrix
  - traceability
  - criteria
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - AICPA & CIMA public materials
  - NIST SP 800-53 Rev. 5
---

# SOC 2 Control Matrix

> [!info]+ Key idea
>
> A control matrix links criteria to risks, controls, owners, and evidence. It makes traceability visible. Auditors and internal teams use it to find gaps before fieldwork.

> [!warning]+ Verification limitation
>
> Official AICPA article paths returned HTTP 404 during research. No specific Trust Services Criteria revision or publication year is asserted as verified. The matrix structure is explained here in original words.

## Introduction

A control program can become a pile of documents. Policies live in one place. Tickets live in another. Risk registers sit in a spreadsheet. Without a map, no one can tell whether each criterion is covered.

The control matrix is that map. It is a table that traces each selected criterion to the risk it addresses, the control that reduces the risk, the person who owns the control, and the evidence that shows operation.

A good matrix is short enough to read and detailed enough to test. It is a working tool, not a decoration.

This note explains how to build and maintain a matrix. It uses fictional data and a small Python validation example.

## Why Traceability Matters

Traceability means the ability to follow a line from a goal to proof. In SOC 2, the line runs from criterion to evidence.

Traceability helps three groups. The organization uses it to manage controls. The auditor uses it to plan tests. The customer uses the report that results from it.

A gap in the line is easy to see in a matrix. A criterion with no control is a gap. A control with no evidence is a gap. A control with no owner is a gap.

> [!important]+ The matrix is not the audit
>
> A matrix is an internal tool. It supports the examination. It does not replace the system description, the auditor's work, or the report.

## Required Fields

A practical matrix includes the following columns:

- Criterion reference. A short label for the selected criterion.
- Category. Security, availability, processing integrity, confidentiality, or privacy.
- Risk identifier. A link to the risk register.
- Risk statement. A short description of the failure mode.
- Control identifier. A unique label for the control.
- Control description. The action, owner role, and frequency.
- Control type. Preventive, detective, corrective, manual, or automated.
- Owner. The named person or role.
- Evidence type. The record that shows operation.
- Evidence location. Where the record is stored.
- Test method. How the auditor or internal reviewer checks it.
- Status. Active, planned, or retired.
- Last reviewed. The date of the latest review.

The field list can be shortened for small organizations. The core fields are criterion, risk, control, owner, and evidence.

## The Traceability Diagram

The diagram below shows the line of traceability. It is an analytical illustration for learning.

```mermaid
flowchart TD
  A["Criterion"] --> B["Risk"]
  B --> C["Control"]
  C --> D["Owner"]
  C --> E["Evidence"]
  E --> F["Location"]
  C --> G["Test method"]
  G --> H["Auditor sample"]
  H --> I["Finding or pass"]
  I --> J["Matrix update"]
  J --> A
```

Read the diagram as a chain. A criterion points to a risk. The risk points to a control. The control has an owner, evidence, and a test method. Evidence has a location. The test method supports an auditor sample. The result feeds back into the matrix. That feedback keeps the matrix current.

## Building the Matrix

Build the matrix after scope and risk assessment. The sequence matters.

1. List the selected criteria. Include Common Criteria areas and the five categories in scope.
2. Add risks from the risk register. Link each risk to one or more criteria.
3. Choose controls for each risk. One control may cover several risks. One risk may need several controls.
4. Name an owner for each control.
5. Name the evidence and its location.
6. Define the test method.
7. Set a review date.
8. Review the matrix for gaps.

The review looks for empty cells. An empty criterion cell means a gap. An empty evidence cell means the control cannot be tested.

## Sample Matrix Rows

The table below shows fictional rows for a SaaS provider. These are learning examples, not requirements.

| Criterion label | Category | Risk | Control | Type | Owner | Evidence | Location |
|---|---|---|---|---|---|---|---|
| CC-risk | Common | No current risk register | Review risk register twice yearly | Detective manual | Jordan Lee | Dated review minutes | Knowledge base |
| CC-monitor | Common | Control failures unnoticed | Hold monthly control meeting | Detective manual | Priya Raman | Meeting minutes | Knowledge base |
| C-access | Security | Former staff retain access | Disable account within one business day | Preventive manual | IT manager | Offboarding ticket | TrackPoint |
| C-mfa | Security | Stolen credential used | Require MFA for all administrators | Preventive automated | Security lead | Identity configuration export | Identity platform |
| A-monitor | Availability | Outage detected late | Check endpoint every minute and alert | Detective automated | Ops lead | Alert and response records | PulseView |
| A-backup | Availability | Backup cannot be restored | Run quarterly restore test | Corrective manual | Ops lead | Restore result record | TrackPoint |
| PI-recon | Processing integrity | Wrong totals published | Reconcile row counts and sums nightly | Detective automated | Data lead | Reconciliation log | Data platform |
| C-conf | Confidentiality | Key never rotated | Rotate keys every 90 days | Preventive automated | Security lead | Rotation record | KeyVault |

Each row is testable. The auditor can ask for the named evidence and inspect it.

## Control Density

Control density means the number of controls per criterion. Too few controls leave gaps. Too many controls create noise.

A single criterion may need several controls. A risk may be addressed by a preventive control and a detective control. For example, MFA prevents stolen credential use. Alerting detects unusual login patterns. Both support the same goal.

A single control may cover several criteria. An access review supports security and confidentiality. The matrix can note multiple criterion labels in one row. Some teams prefer one row per link. Both work if the structure is consistent.

> [!note]+ Avoid duplicate controls
>
> Two teams may create similar controls. The matrix reveals duplication. Merge them where possible. Duplicate controls waste effort and confuse evidence collection.

## Python Matrix Validator

The script below checks a fictional CSV matrix for empty core fields. It is a simple pre-audit check.

Purpose: find rows with missing criterion, control, owner, or evidence.

Prerequisites: Python 3. Dependencies: standard library only. Installation: no third-party packages are needed.

```python
import csv

REQUIRED = ["criterion", "risk", "control", "owner", "evidence"]

with open("fictional_control_matrix.csv", newline="", encoding="utf-8") as handle:
    rows = list(csv.DictReader(handle))

issues = []
for line, row in enumerate(rows, start=2):
    blanks = [field for field in REQUIRED if not row.get(field, "").strip()]
    if blanks:
        issues.append((line, row.get("control_id", "unknown"), blanks))

if issues:
    for line, control_id, blanks in issues:
        print(f"Line {line}, {control_id}: blank {', '.join(blanks)}")
else:
    print(f"Checked {len(rows)} controls. No core fields are blank.")
```

Explanation: the script reads a CSV file, checks five core fields in every row, and reports blanks with a line number. Output is plain text, one issue per line.

Expected output format: `Line 6, C-014: blank owner` or a success message. The exact output depends on the input. This code is NOT_TESTED and output is illustrative.

Error handling: a missing file raises a file error. A missing column produces an empty value. A production version should check the header.

Security considerations: the file contains fictional data. Do not include personal information in a matrix that is widely shared.

Limitations: the script checks presence only. It cannot judge whether a control is suitable. Human review remains essential.

Testing method: create three rows, one complete and two with blank fields. Confirm the script reports only the incomplete rows.

## Maintaining the Matrix

The matrix should change when the system changes. A new feature may add a risk. A retired tool may remove a control.

A practical maintenance rhythm includes the following:

- Monthly review of evidence gaps.
- Quarterly review with control owners.
- Annual review with management approval.
- Immediate update after a major change or incident.

Changes should be version controlled. A change log with dates and reasons supports governance. See [[24-Change-Management-Evidence]].

## Common Mistakes and Misconceptions

The first mistake is copying a matrix from another company. Controls must fit the system.

The second mistake is listing only technical controls. Management and monitoring controls matter too.

The third mistake is vague control text. A control statement should name an action and a frequency.

The fourth mistake is omitting evidence location. The auditor will still ask, and time is lost.

The fifth mistake is treating the matrix as static. A stale matrix misleads.

The sixth mistake is asserting an unverified criteria label. Use the report's own basis. See [[20-SOC-2-Limitations]].

## Practical Example With Fictional Data

Northstar Analytics, LLC is a fictional SaaS provider. It selects security and availability. Its fictional compliance manager, Priya Raman, builds a matrix with 22 controls.

She uses the fields listed above. Each control has a unique identifier from C-001 to C-022. The matrix links to fourteen risks in a fictional risk register.

Priya runs the validator each month. In month four, it reports that control C-011 has no evidence location. She finds that the record is stored in a new folder. She updates the matrix and the evidence register.

Harbor Assurance Group, LLP is the fictional auditor. The auditor uses the matrix to plan samples. The clear links reduce follow-up questions. This example is fictional and for learning only.

## Relationship to Other Concepts

Risk assessment feeds the matrix. See [[17-SOC-2-Risk-Assessment-and-Control-Design]].

The evidence register complements the matrix. See [[22-SOC-2-Evidence-Register]].

The lab [[Control-Matrix-Lab]] provides a hands-on exercise.

## Limitations

This note explains matrix design in original words. It does not reproduce official standards. It does not assert an unverified revision label. The Python example is NOT_TESTED. The fictional example uses invented companies and tools. Readers should confirm needs with their auditor.

## Summary

A control matrix links criteria, risks, controls, owners, and evidence. It makes traceability visible. Build it after scope and risk assessment. Review it monthly and after major changes. A simple validation script finds blank fields. Human review still decides whether controls are suitable.

## Extended Matrix Fields

A richer matrix may include the control type, the frequency, the automation level, the last review date, and the next test date. These fields help planning.

Control type describes preventive, detective, or corrective. Frequency describes how often the control runs. Automation level describes whether a tool or a person performs it.

The last review date shows freshness. The next test date shows scheduling.

A matrix with these fields supports monthly reviews. A matrix with only five columns still works. Start simple and add fields when needed.

## Building the Matrix With Owners

Ownership is the most common gap. A control without an owner will drift.

Assign owners by role rather than by person where possible. A role survives staff changes. A named person may leave.

Record a backup owner. A primary owner may be unavailable during a review.

Ask each owner to confirm the control. A confirmation record adds credibility.

Review ownership after reorganizations. A role may change hands.

## Matrix Maintenance Rhythm

Monthly. Check evidence links and status.

Quarterly. Review with owners. Confirm controls still fit.

Annually. Review with management. Approve the matrix.

After change. Update immediately when a system or vendor changes.

Each review should produce minutes. The minutes become governance evidence.

## Common Matrix Errors

A criterion with no control. A control with no owner. A control with no evidence. A control with no risk link. A stale status. A duplicate control.

Each error has a simple fix. The matrix makes it visible.

## Summary Revisited

A control matrix links criteria, risks, controls, owners, and evidence. It makes traceability visible. Build it after scope and risk assessment. Review it monthly and after major changes. A script finds blank fields. People judge suitability.

## More Matrix Use Cases

An auditor uses the matrix to plan. The auditor sees which controls address which criteria. The auditor selects samples.

A control owner uses the matrix to understand duties. The owner sees the action, frequency, and evidence.

Management uses the matrix to see coverage. A blank cell is a gap.

A customer does not normally see the matrix. The report summarizes it.

## More Mapping Notes

One control may cover several criteria. An access review supports security and confidentiality. The matrix can list both.

One criterion may need several controls. Preventive and detective controls often pair.

A control with no risk link may be unnecessary. A risk with no control needs a response.

The mapping is analytical. It does not create official equivalence with other frameworks.

## More Maintenance Notes

A monthly review catches empty fields. A quarterly review checks relevance. An annual review gets approval.

A change log records updates. A version number helps.

After an incident, update the matrix. The incident may reveal a missing risk.

## More Script Notes

The validator checks five core fields. It reports blanks. It does not judge suitability.

Create a test CSV with complete and incomplete rows. Confirm the output. The sample code is NOT_TESTED.

## Summary Revisited

A control matrix links criteria, risks, controls, owners, and evidence. It makes traceability visible. Review it monthly and after change. A script finds blanks. People judge quality.

## More Practical Rows

A risk of former staff access links to an offboarding control. Evidence is a disable ticket.

A risk of unapproved change links to a change approval control. Evidence is a ticket with approval.

A risk of failed restore links to a restore test. Evidence is a test record.

A risk of missed availability commitment links to monitoring. Evidence is an uptime report.

A risk of wrong totals links to reconciliation. Evidence is a reconciliation log.

Each row is short. Each row is testable.

## More on Control Types

Preventive controls stop problems. Detective controls find them. Corrective controls restore.

A preventive control without a detective partner may fail silently. Pair them.

An automated control is consistent. A manual control adds judgment. Both are useful.

## More on Governance

Management should approve the matrix. Approval shows ownership of the program.

A review meeting should check gaps. Minutes record decisions.

## More Framework Notes

NIST SP 800-53 Rev. 5 can supply control ideas. NIST CSF 2.0 can organize the program. CIS Controls v8.1 can provide a baseline. These sources help design controls.

The mapping is analytical. It is not official equivalence. The SOC 2 examination uses its own criteria.

## More Quality Checks

Read each control statement aloud. Does it name an action? Does it name a frequency? Does it name evidence?

Ask the owner to explain it. Understanding matters more than wording.

Check that the risk still exists. A control for a retired risk is noise.

## More Version Notes

A matrix should have a version and a date. Changes should be logged.

A customer does not normally receive the matrix. The report summarizes it.

## More Worked Rows

Row one. Criterion: access control. Risk: former staff retain access. Control: disable account within one business day. Owner: IT manager. Evidence: offboarding ticket.

Row two. Criterion: change control. Risk: unapproved deployment. Control: approval before deployment. Owner: operations lead. Evidence: change ticket.

Row three. Criterion: availability. Risk: undetected outage. Control: endpoint check every minute. Owner: operations lead. Evidence: alert record.

Row four. Criterion: confidentiality. Risk: keys never rotated. Control: rotate every 90 days. Owner: security lead. Evidence: rotation record.

Each row follows the same pattern. The pattern is the point of the matrix.

## More on Criteria Labels

Use short labels. Avoid copying long text. A label such as C-access is easy to use.

A reader should understand what the label means. A legend helps.

Do not assert a criteria edition from memory. Use the report's basis.

## More on Status

Active means the control is in use. Planned means it is not ready. Retired means it no longer applies.

A planned control should not be treated as evidence. A retired control should not appear in the current period.

## More Maintenance Details

A matrix should be approved by management. Approval shows that the program is owned.

A review meeting should check each row. Ask the owner if the control still fits. Ask if evidence exists.

A change log should record updates. Include the date, the person, and the reason.

After a significant incident, add any missing risk. A real event often reveals a blind spot.

## More on Customer Relevance

A customer does not see the matrix. The report is the public-facing output.

A customer can still ask questions. A provider that can answer with a matrix is prepared.

## Final Review Checklist

Criterion present. Risk linked. Control described. Owner named. Evidence named. Status active. Last review recorded.

A matrix that passes this check supports the examination. A matrix that fails should be fixed before fieldwork.

## Final Note

A matrix is a working document. It should be short enough that an owner can read it. It should be detailed enough that an auditor can plan from it. Both goals are possible with a small set of fields and regular review.

## References

- [AICPA & CIMA](https://www.aicpa-cima.com/) — AICPA & CIMA. Article paths returned HTTP 404 during research on 2026-11-27. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final) — NIST. Accessed 2026-11-27.
- [NIST SP 800-30 Rev. 1](https://csrc.nist.gov/publications/detail/sp/800-30/rev-1/final) — NIST. Accessed 2026-11-27.
- [ISACA](https://www.isaca.org/) — ISACA. Accessed 2026-11-27.
- [CISA](https://www.cisa.gov/) — CISA. Accessed 2026-11-27.
- [The Institute of Internal Auditors](https://www.theiia.org/) — IIA. Accessed 2026-11-27.
