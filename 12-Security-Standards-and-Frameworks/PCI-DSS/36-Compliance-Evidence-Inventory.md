---
title: Compliance Evidence Inventory
module: Security Standards and Frameworks
category: PCI DSS
difficulty: Intermediate
tags:
  - pci-dss
  - evidence
  - audit-readiness
  - inventory
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - PCI SSC Document Library (PCI DSS v4.0.1)
  - NIST SP 800-137
---

# Compliance Evidence Inventory

> [!info]+ Key idea
>
> A compliance evidence inventory is a controlled index of the artifacts that prove controls operate. It maps each applicable requirement to a named owner, a current artifact, and a verification date so evidence can be found and trusted.

> [!warning]+ Copyright and scope note
>
> This note explains PCI DSS concepts in original words. It does not reproduce the standard text. Consult the official PCI DSS v4.0.1 document for exact requirement wording and applicability.

## Introduction

Compliance claims need evidence. A policy document proves intent. A configuration export, a scan report, a review record, or an alert record shows that the control actually operates. In a payment environment, evidence is scattered across firewalls, servers, ticketing systems, training platforms, and shared drives. Without an index, an assessor waits while the team searches, and the team often finds stale artifacts.

An evidence inventory solves this. It is a register that links requirements to artifacts and records ownership, dates, and status. It is not a replacement for the artifacts. It is the map that makes them usable.

This note explains how to build and maintain the inventory. It connects to [[28-SAQ-ROC-and-AOC]] for validation and to the practical exercise in `PCI-DSS/Labs/Evidence-Register-Lab.md`.

## Historical background

Audit evidence was once assembled in the weeks before an assessment. Teams copied files into a folder and hoped nothing was missing. The approach failed when evidence had to be current and traceable. Programs shifted to continuous collection with a maintained index.

Payment compliance followed the same path. As requirements became more detailed, the number of artifacts grew. A simple list of requirement numbers and file paths was not enough; reviewers needed dates, owners, and status. The evidence inventory became a small control system in its own right.

## Core concepts

- Artifact. A file or record that supports a compliance claim.
- Evidence reference. A stable identifier for an artifact, such as a path or a ticket number.
- Owner. The person accountable for the artifact's accuracy and currency.
- Currency. The degree to which an artifact reflects the current state.
- Requirement mapping. The link between an artifact and the requirement it supports.
- Control statement. A short description of what the control does, written in original words.
- Status. Whether the evidence is current, stale, missing, or not applicable.
- Chain of custody. A record of who handled evidence and when, important for sensitive records.

> [!important]+ One artifact can support many requirements
>
> A firewall export may support network security, segmentation, and access control claims. Map it to each requirement it genuinely supports rather than duplicating the file.

## Categories of evidence

Evidence falls into several families. Grouping the inventory this way makes gaps easier to see.

- Governance. Policies, standards, role definitions, risk assessments, and management review records.
- Architecture. Scope statements, network diagrams, data flow diagrams, and asset inventories.
- Configuration. Hardening standards, configuration exports, build images, and change records.
- Identity and access. Account lists, access review records, multi-factor authentication settings, and termination records.
- Cryptography. Key inventories, rotation records, cipher configuration, and certificate inventories.
- Logging. Log policies, collector configuration, review records, alert rules, and retention settings.
- Vulnerability management. Scan reports, remediation records, exception approvals, and penetration test reports.
- Development. Training records, code review records, build logs, test reports, and dependency scans.
- Physical. Badge records, visitor logs, and terminal inventory.
- Validation. SAQ, ROC, AOC, and assessor correspondence.

## Inventory structure

A useful register has a small set of fields.

- Evidence identifier. A stable code such as `EV-0142`.
- Control statement. What the control does, in original words.
- Requirement reference. The applicable requirement or theme.
- Artifact type. Policy, export, report, record, or screenshot.
- Location. The controlled path or system where the artifact lives.
- Owner. A named person or role.
- Created date. When the artifact was produced.
- Valid through. When it becomes stale.
- Status. Current, stale, missing, or not applicable.
- Last verified. The date someone checked the artifact.

Keep the register in a controlled location. It describes the security architecture and should not be public.

## Lifecycle of an evidence item

```mermaid
flowchart TD
    A["Control operates"] --> B["Artifact produced"]
    B --> C["Assign identifier and owner"]
    C --> D["Map to requirement"]
    D --> E["Set valid-through date"]
    E --> F{"Still current"}
    F -->|"Yes"| G["Keep in inventory"]
    F -->|"No"| H["Refresh or mark stale"]
    H --> B
    G --> I["Verify periodically"]
    I --> F
```

The diagram shows evidence as a living item. An artifact is produced by an operating control, registered, mapped, dated, and periodically verified. When it becomes stale, it is refreshed. A stale artifact left in the register is a risk because someone may rely on it.

## Currency and verification

Currency depends on the artifact type. A policy may be valid for a year. A firewall export may be valid until the next rule change. A scan report may be valid until the next scan. A training record may be valid for a fixed period.

Set the valid-through date when the artifact is registered. Schedule a check before expiry. A dashboard that shows items expiring in the next thirty days is a simple and effective tool. Treat an expired item as a gap until refreshed.

Verification is different from presence. An artifact exists, but does it still describe the environment? A configuration export from before a migration may be readable but wrong. Record a last-verified date and the name of the verifier.

## A Python evidence inventory

The following script reads a synthetic evidence register and reports stale items. It is illustrative and NOT_TESTED.

```python
import csv
from datetime import date
from pathlib import Path

# Synthetic evidence inventory checker.
REGISTER = Path("synthetic_evidence.csv")
TODAY = date(2026, 11, 27)

with REGISTER.open(newline="", encoding="utf-8") as handle:
    for row in csv.DictReader(handle):
        valid_through = date.fromisoformat(row["valid_through"])
        if valid_through < TODAY:
            print(f"STALE {row['evidence_id']} owner={row['owner']}")
```

Purpose: list evidence items whose valid-through date has passed. Prerequisites: Python 3.9 or newer. Dependencies: none. Installation: none. Input format: CSV with `evidence_id`, `owner`, and `valid_through` columns using ISO dates. Execution: `python evidence_inventory.py` with the CSV present. Expected output: one `STALE` line per expired item. Error handling: malformed dates raise `ValueError`; add validation in production. Security considerations: the register is sensitive architecture data. Limitations: the script checks dates only, not accuracy. Testing method: create synthetic rows with one past and one future date and confirm only the past row prints.

## Mapping workflow in detail

Mapping is the work of deciding which artifact supports which requirement. Do it once carefully, then maintain it.

1. List applicable requirements. Start from the scope statement and remove requirements that genuinely do not apply, with a reason.
2. Write a control statement for each. State what the organization does in original words.
3. Identify the artifact that proves the control. Choose the most direct artifact available.
4. Check currency. Confirm the artifact covers the current period and the current systems.
5. Assign an owner and a valid-through date.
6. Record the reference and the location.
7. Verify with a second person. A fresh reviewer often spots a mismapped artifact.

A requirement may have several artifacts. A control statement backed by a policy, a configuration export, and a review record is stronger than one backed by a screenshot. Record all three and mark the primary one.

Avoid vague references such as "security folder." Use a stable identifier and a controlled path. If an artifact lives in a ticketing system, record the ticket number. If it lives in a document repository, record the document identifier.

## Worked example: a readiness gap

A fictional merchant prepares for assessment and runs a completeness check. The register shows that requirement themes for logging have a policy and a collector configuration but no review records. The last review record is eleven months old and marked stale.

The compliance owner asks the security team for daily review records from the past three months. The team finds that reviews happened but were recorded in a shift notebook rather than the ticket system. The owner creates a formal record for each review, links it to the requirement, and sets a valid-through date. A second person verifies that the dates and reviewers match the notebook.

The gap is closed before fieldwork. The lesson is that evidence often exists in an informal form. The inventory requires it to be findable, attributable, and current.

## Automation and dashboards

A small script can check dates and missing fields, as shown earlier. A fuller tool can scan the artifact store and confirm that referenced paths still exist. It can produce a dashboard with counts of current, stale, and missing items grouped by evidence family.

Dashboards should drive action. Assign stale items to owners with a due date. Review the dashboard in the monthly security meeting. A dashboard nobody acts on is decoration.

Keep automation simple at first. A CSV register and a scheduled script are enough for many environments. Move to a dedicated platform only when the register outgrows the simple tool.

## Sensitive evidence handling

Some artifacts contain sensitive information. A penetration test report may describe exploitable flaws. A configuration export may include internal addresses. An access review may list account names. Store these with restricted access and track who opens them.

Never place real cardholder data in an evidence artifact. If an artifact accidentally contains a card-shaped value, quarantine it, replace it with a synthetic version, and record the correction. Describe data by type rather than value in reports.

Chain of custody matters for incident-related evidence. Record who collected the artifact, when, from where, and who accessed it afterward. The digital forensics domain covers this discipline in detail.

## Assessment readiness

Before an assessment, run a completeness check. For each applicable requirement, confirm at least one current artifact exists. List gaps and close them. Print the inventory and give it to the assessor at kickoff. A well-organized index sets a professional tone and speeds fieldwork.

During fieldwork, log every request from the assessor and how it was answered. If a requested artifact does not exist, record it as a gap. After the assessment, update the inventory with new artifacts and lessons learned.

## Failure modes and limitations

- Registering artifacts without owners.
- Leaving stale items in place.
- Storing artifacts in personal folders that disappear when staff leave.
- Duplicating files until nobody knows which is authoritative.
- Treating a screenshot as sufficient without context.
- Losing the register when the compliance owner changes.
- Including sensitive data in evidence.

An inventory proves that evidence exists and is current. It does not prove the control works. Sampling and testing remain necessary.

## Common mistakes

- Building the inventory only before an assessment.
- Using free-text paths that break when files move.
- Omitting the valid-through date.
- Assigning ownership to a committee.
- Keeping failed reports out of the register.
- Failing to verify artifact accuracy.

## Evidence families in detail

Each family has its own currency rules and common gaps.

- Governance artifacts go stale when a policy is superseded. Keep the version history and mark the active version.
- Architecture artifacts go stale when systems change. Tie updates to change control so a new server triggers a diagram update.
- Configuration artifacts go stale at the next configuration change. Record the change identifier in the artifact name.
- Identity artifacts go stale quickly because accounts change daily. Use a generated report with a current timestamp rather than a static export.
- Cryptography artifacts go stale at rotation. Link the inventory to the key lifecycle.
- Logging artifacts are continuous. The artifact is the review record, not the log itself.
- Vulnerability artifacts go stale at the next scan. Keep both failed and passing reports.
- Development artifacts go stale when the pipeline or application changes. Keep version-tagged evidence.
- Physical artifacts go stale when badge systems or terminals change.
- Validation artifacts go stale at the next assessment cycle.

Understanding these rules prevents the common mistake of treating all evidence as equally permanent.

## Common mistakes in detail

- Registering an artifact without a valid-through date.
- Using personal storage locations that vanish when staff leave.
- Keeping several versions without marking the authoritative one.
- Treating a screenshot as evidence without a date or context.
- Mapping one artifact to a requirement it does not actually support.
- Failing to verify that a referenced path still exists.
- Excluding failed reports from the register because they look bad.
- Rebuilding the register from scratch each year instead of maintaining it.

## Integration with the compliance calendar

Tie the inventory to a calendar of recurring activities. Quarterly scans, semiannual segmentation tests, annual penetration tests, access reviews, training, and policy reviews each produce artifacts on a known schedule. When an activity completes, its artifact is registered. When it is late, the calendar shows the gap.

This integration turns evidence collection from a scramble into a by-product of normal work. The compliance owner reviews the calendar monthly and chases overdue items. Management receives a short status report. The result is a program that stays ready throughout the year.

## Case: assessment week

A fictional service provider receives an assessor's evidence request list. The compliance owner opens the inventory and filters by requirement. Each request maps to an artifact identifier and a controlled location. Four requests cannot be mapped.

The first is a training record for a new employee. The training platform has the record, but the inventory was not updated. The owner registers it with a valid-through date. The second is a segmentation test report from six months ago. It exists in the ticketing system and is registered. The third is a configuration standard that was replaced last month. The owner marks the old version superseded and links the active version. The fourth is a vendor attestation that never arrived. The owner opens a gap with the vendor and a due date.

By day three, all but the vendor attestation are resolved. The assessor receives the evidence with a short index. The final report notes the vendor gap as a finding with a remediation plan. The case shows how an inventory turns a chaotic week into a manageable process.

## Common mistakes in assessment use

- Giving the assessor the inventory without the artifacts.
- Pointing to a folder instead of a specific artifact.
- Including stale items without marking them.
- Hiding failed reports.
- Letting one person answer every question without checking records.
- Failing to log assessor requests and responses.

## Glossary and operating principles

An artifact is a record that supports a claim. A register is the index of artifacts. A control statement describes what the organization does in original words. A mapping links a statement to an artifact. An owner is accountable for the artifact. Currency means the artifact reflects the current state. A valid-through date marks when it becomes stale. Status describes whether it is current, stale, missing, or not applicable. A verifier checks accuracy. A chain of custody records handling.

Four principles guide the inventory. First, every row needs an owner and a date. Second, reference a specific artifact, not a folder. Third, keep failed reports because they show discovery and remediation. Fourth, automate mechanical checks and leave accuracy to people.

Maintain a short change log for the register itself. Record when a row was added, updated, or retired and why. The log helps a new compliance owner understand why an artifact was chosen.

## Review questions with model answers

Why does an artifact need a valid-through date? A policy, an export, and a scan report age at different rates. Without a date nobody knows whether an artifact still describes the current environment.

Why reference a specific artifact rather than a folder? A folder contains many versions. An assessor who is told to look in a folder may find an outdated file and lose confidence in the register.

Why keep failed reports? They show that issues were discovered and remediated. A final passing report without history is weak evidence of an operating program.

Why automate mechanical checks? Presence and date checks are repetitive and reliable for a script. Accuracy requires human judgement and should be recorded separately.

Why assign a named owner? A committee cannot be held accountable. A named person can refresh an artifact and answer questions about it.

Why review the inventory between assessments? Evidence decays continuously. A register checked only once a year will contain stale items for most of the year.

Why does the entity's role matter? A merchant and a service provider have different obligations and artifacts. A register copied from another organization will map to the wrong requirements.

What does the inventory not prove? It proves that evidence exists and is current. It does not prove that the control works. Sampling and testing remain necessary.

## Study checklist

Confirm that you can define artifact, register, control statement, mapping, owner, currency, and status. Explain why a specific reference is stronger than a folder path. Name two things a date checker cannot verify. Describe why failed reports are kept. State how the entity's role affects the register.

Work through a gap. A requirement theme has a policy but no operational record. The policy states that logs are reviewed daily. No review records exist. The gap is real even though the policy is correct. The remediation is to start recording reviews and register the first record. Writing another policy does not close the gap.

A second gap concerns currency. A firewall export is registered with a valid-through date of next month. Last week a rule changed. The artifact is current by date but stale in substance. The fix is to re-export after the change and update the register. This example shows why dates and verification are separate fields.

A third gap concerns ownership. An artifact has no owner. When a question arises, nobody can answer it. Assign an owner before treating the row as complete. An unowned artifact is effectively missing.

## Final notes

Keep the field names stable across cycles. Changing a column name breaks the script and the history. Version the register format when a change is truly needed. Record the format version in the register header so a reader knows which rules apply.

Run the stale check on a fixed schedule, such as the first working day of every calendar month. Put the output in the compliance calendar with a named owner. A check that is run occasionally will find problems only occasionally. Keep both the output and the date in the calendar entry. Add a column to the register for the last date the stale check actually ran. This small record shows that monitoring is continuous rather than a reaction to an upcoming assessment deadline. It also gives the next owner a clear starting point when responsibilities change hands, so a departure does not become an evidence gap that is discovered only during the busy onsite fieldwork stage of a compliance assessment.

The inventory is a living document with a small set of habits behind it. Register an artifact as soon as it is produced. Give it an owner and a date. Check it before the date passes. Keep the older version when you replace it. These four habits prevent most evidence gaps.

A common mistake is to treat the register as the evidence. It is only the index. If an assessor asks how a control operates, the answer must come from the artifact and from the people who operate the control. The register tells them where to look.

Keep the register independent of any single person. Store it in a controlled shared location with a documented backup. When the compliance owner changes, the successor should be able to find every artifact within minutes. Test this by asking a colleague to locate three artifacts without help.

## Summary

Build a controlled register that maps requirements to artifacts with owners, locations, dates, and status. Treat evidence as a living item with a valid-through date and periodic verification. Handle sensitive artifacts carefully and keep the register current between assessments.

## References

- [PCI SSC Document Library](https://www.pcisecuritystandards.org/document_library/) — PCI Security Standards Council. Accessed 2026-11-27.
- [NIST SP 800-137, Information Security Continuous Monitoring](https://csrc.nist.gov/pubs/sp/800/137/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [PCI SSC guidance documents](https://www.pcisecuritystandards.org/documents/) — PCI Security Standards Council. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5, CA-7 Continuous Monitoring](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [NIST SP 800-18 Rev. 1, Guide for Developing Security Plans](https://csrc.nist.gov/pubs/sp/800/18/r1/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/) — OWASP Foundation. Accessed 2026-11-27.
