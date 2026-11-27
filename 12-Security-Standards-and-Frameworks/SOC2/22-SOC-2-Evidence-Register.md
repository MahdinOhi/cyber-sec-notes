---
title: SOC 2 Evidence Register
module: Security Standards and Frameworks
category: SOC 2
difficulty: Intermediate
tags:
  - soc-2
  - evidence-register
  - audit-evidence
  - traceability
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - AICPA & CIMA public materials
  - ISACA assurance guidance
---

# SOC 2 Evidence Register

> [!info]+ Key idea
>
> An evidence register is a catalog that maps controls to stored records. It tells an auditor where proof lives. It also reveals gaps in coverage across the examination period.

> [!warning]+ Verification limitation
>
> Official AICPA article paths returned HTTP 404 during research. No specific Trust Services Criteria revision or publication year is asserted as verified. Register design is explained here in original words.

## Introduction

An audit request can arrive as a long list. The auditor asks for access reviews, change tickets, backup tests, and vendor reports. Without a catalog, finding these records takes days. With a catalog, the coordinator looks them up quickly.

An evidence register is that catalog. It does not contain the records themselves. It points to them. A good register names the control, the record type, the source system, the storage location, the owner, and the dates covered.

The register also supports internal review. A monthly scan of the register shows which controls have fresh evidence and which have gone quiet.

This note explains how to build and use a register. It uses fictional data and a small Python example.

## Register Versus Repository

Two terms are easy to mix up.

A repository is where records are stored. It may be a folder, a ticket system, or a document platform.

A register is the index of those records. It points to each location.

A repository without a register is hard to search. A register without a repository is a list of empty promises. Both are needed.

> [!note]+ Keep the index current
>
> A register that points to an old folder is worse than no register. Review links and paths each month.

## Required Fields

A practical register includes these columns:

- Evidence identifier. A unique label such as EV-014.
- Control identifier. A link to the control matrix.
- Evidence title. A short human-readable name.
- Evidence type. Ticket, log export, report, minute, configuration export, or certificate.
- Source system. Where the record originated.
- Owner. The person responsible for the record.
- Created date. When the record was produced.
- Period start and period end. The interval the record covers.
- Storage location. A path, a ticket query, or a system link.
- Format. File type or export format.
- Retention date. When the record may be deleted.
- Hash. Optional value used to detect changes.
- Review status. Reviewed, pending, or missing.

The core fields are identifier, control link, owner, location, and dates.

## The Register Lifecycle

The diagram below shows how evidence moves into the register. It is an analytical illustration for learning.

```mermaid
flowchart TD
  A["Control performed"] --> B["Record created in source system"]
  B --> C["Export or link captured"]
  C --> D["Register entry added"]
  D --> E["Monthly completeness review"]
  E --> F["Gap identified"]
  F --> G["Owner notified"]
  G --> H["Evidence added or gap explained"]
  H --> E
  E --> I["Auditor request satisfied"]
```

Read the flow from top to bottom. A control runs. A record appears in a source system. The team captures an export or link. A register entry is added. Monthly review checks completeness. Gaps are assigned. The loop repeats until requests are satisfied.

## Source Systems

Common source systems include the following:

- Ticket platforms for changes, incidents, and onboarding.
- Identity platforms for user lists and authentication settings.
- Monitoring tools for alerts and uptime reports.
- Backup tools for job results and restore tests.
- Vulnerability scanners for findings and remediation.
- Version control for policies and code.
- Training platforms for completion records.
- Shared drives for minutes and approvals.

Each source should have a named administrator. Retention settings belong to the source. A short setting can destroy evidence before the audit. Configure retention at the start of the period.

## Storage Design

A clear folder structure helps. A practical pattern uses one top folder per examination period. Inside it, create one folder per category or control family. Use consistent file names.

A file name may include the evidence identifier, the control identifier, and the date. For example, `EV-014_C-011_access-review_2026-03.csv` is clear. Avoid spaces and special characters where possible.

Access to the evidence store should be limited. Evidence may contain sensitive details. A read-only copy for the auditor reduces accidental changes.

A hash value supports integrity. A hash is a computed value that changes when a file changes. Record the hash at export time.

## Coverage Analysis

Coverage analysis asks whether evidence spans the period. A control performed monthly needs records across all months. A control performed quarterly needs one record per quarter.

A register entry should state the period covered. A gap appears when dates do not line up. A monthly control with entries only for January and February has a gap from March onward.

Coverage analysis is more useful than simple counts. Twelve records from the same week do not cover a year.

## Python Coverage Example

The script below reads a fictional CSV register and reports controls with sparse month coverage. It is a planning aid.

Purpose: find controls with evidence in fewer than three distinct months.

Prerequisites: Python 3. Dependencies: standard library only. Installation: no third-party packages are needed.

```python
import csv
from collections import defaultdict

by_control = defaultdict(set)

with open("fictional_evidence.csv", newline="", encoding="utf-8") as handle:
    for row in csv.DictReader(handle):
        created = row.get("created_date", "")
        if len(created) >= 7:
            month = created[:7]
            by_control[row["control_id"]].add(month)

for control_id, months in sorted(by_control.items()):
    if len(months) < 3:
        print(f"{control_id}: evidence in {len(months)} month(s): {', '.join(sorted(months))}")
```

Explanation: the script groups evidence rows by control and collects distinct year-month values. It prints controls with fewer than three months. The output format is one line per control.

Expected output format: `C-011: evidence in 1 month(s): 2026-03`. This code is NOT_TESTED and output is illustrative.

Error handling: a missing file raises a file error. A malformed date is skipped by the length check. A production version should parse dates properly.

Security considerations: the script reads local fictional data. It does not hardcode secrets. Avoid real personal data in the sample file.

Limitations: the script counts distinct months only. It cannot judge whether evidence is valid. A weekly control may need more detail.

Testing method: create rows for two controls, one with four months and one with one month. Confirm only the sparse control prints.

## Auditor Requests

When the auditor sends a request list, the coordinator uses the register to gather records. Each request should be acknowledged. Each response should list what was provided.

If a record is missing, the response should say so. Honesty protects credibility. A missing record becomes a finding. A fabricated record is a serious problem. See [[19-SOC-2-Examination-and-Remediation]].

The response log is itself useful evidence. It shows that the organization responded fully and on time.

## Common Mistakes and Misconceptions

The first mistake is storing only screenshots. An export with metadata is stronger.

The second mistake is short retention. Evidence disappears before the audit.

The third mistake is a register that is not reviewed. Links rot and gaps grow.

The fourth mistake is confusing the register with the evidence. The register is an index.

The fifth mistake is collecting evidence only at year end. Gaps cannot be repaired honestly.

The sixth mistake is placing personal information in a widely shared register. Use identifiers instead.

## Practical Example With Fictional Data

Northstar Analytics, LLC is a fictional SaaS provider. It prepares for a Type 2 examination with a twelve-month period.

Its fictional compliance manager, Priya Raman, builds a register called Evault. It has 180 entries across 22 controls. Each entry names a source system, an owner, a storage path, and a date range.

Priya runs the coverage script each month. In month five, it reports that control C-011 has evidence in only one month. She finds that the quarterly review records were stored in a personal folder and never added to the register. She moves them into the controlled store and updates the entries.

Harbor Assurance Group, LLP is the fictional auditor. The auditor requests records for C-011. Priya provides them from the register within a day. This example is fictional and for learning only.

## Relationship to Other Concepts

The control matrix defines which evidence is needed. See [[21-SOC-2-Control-Matrix]].

Policy and evidence collection explains record quality. See [[18-SOC-2-Policy-and-Evidence-Collection]].

Specific evidence topics appear in [[23-Access-Review-Evidence]], [[24-Change-Management-Evidence]], [[25-Incident-Response-Evidence]], and [[26-Backup-Verification-Evidence]].

The lab [[Evidence-Workflow-Lab]] exercises this workflow.

## Limitations

This note explains register design in original words. It does not reproduce official standards. It does not assert an unverified revision label. The Python example is NOT_TESTED. The fictional example uses invented companies and tools. Readers should confirm needs with their auditor.

## Summary

An evidence register indexes records by control, owner, location, and dates. It speeds auditor requests and reveals coverage gaps. Pair it with a controlled repository and retention settings. Review monthly. A small script can flag sparse coverage, but human review still judges quality.

## Extended Register Fields

A register may include the evidence format, the retention date, a hash, and a review status. These fields improve control.

Format names the file type. An export is better than a screenshot.

Retention date shows when the record may be deleted. It should be after the audit.

A hash detects changes. Record it at export time.

Review status shows whether someone checked the record. Pending is different from reviewed.

## Storage Structure

Use one top folder per period. Inside, create folders by control family. Use consistent file names with identifiers and dates.

Avoid spaces and special characters. A predictable name is easy to search.

Limit access. Evidence may contain sensitive details.

Keep a read-only copy for the auditor. A change to evidence damages credibility.

## More Coverage Checks

Check distinct months. Check distinct quarters. Check that each recurring control has records at the right frequency. Check that no source stops early. Check that every entry has a location.

A script can check presence. A person must check meaning.

## More Auditor Request Tips

Acknowledge each request. Provide a list with the response. Mark missing items honestly. Do not fabricate. Track follow-ups.

## Summary Revisited

An evidence register indexes records by control, owner, location, and dates. It speeds requests and reveals gaps. Pair it with a controlled repository. Review monthly. A script flags sparse coverage. People judge quality.

## More Register Use Cases

The coordinator uses the register to answer auditor requests. The control owner uses it to find past records. Management uses it to see coverage.

A reviewer uses it to spot gaps. A control with one month of evidence is a warning.

An auditor does not rely on the register alone. The auditor inspects the underlying records.

## More Source Notes

A ticket system should export cleanly. A monitoring tool should retain data. A backup tool should keep results. A knowledge base should version documents.

A source with short retention is a risk. Extend it before the period.

A source with no export is a problem. Find another way to capture the record.

## More Storage Notes

Use consistent names. Include identifiers and dates. Avoid special characters.

Limit access. Evidence may contain sensitive details.

Keep a read-only copy. A change after export damages integrity.

## More Script Notes

The coverage script groups by control and month. It flags sparse coverage. It does not judge evidence quality.

Test it with two controls. One with several months. One with one month. Confirm only the sparse one prints. The sample is NOT_TESTED.

## Summary Revisited

An evidence register indexes records by control, owner, location, and dates. It speeds requests and reveals gaps. Pair it with a controlled repository. Review monthly.

## More Practical Entries

An access review entry names the control, the source, the owner, the date, and the folder.

A change ticket entry does the same.

A restore test entry does the same.

An alert record entry does the same.

A vendor review entry does the same.

Each entry should point to one record or a small set. A vague pointer is a gap.

## More on Coverage

A monthly control needs monthly entries. A quarterly control needs quarterly entries.

A control with entries only at the start of the period has a gap.

A control with no entries has a serious gap.

A gap should be logged with a reason. A late record should carry its actual date.

## More on Review

Review the register monthly. Ask owners for missing entries. Update locations. Confirm retention.

A short script can check presence. A person must check meaning.

## More on Auditor Handoff

Provide the register with the request response. Mark what was provided. Note missing items.

A clean register makes fieldwork faster. It does not replace testing.

## More Linking Notes

A register entry should link to a control. It should link to a location. It should name an owner.

A link to a control lets the auditor find related evidence. A link to a location lets the auditor open the record.

A broken link is a gap. Review links monthly.

## More Retention Notes

Set retention in the source. Verify it before the period. Extend before expiry.

A record that disappears mid-period cannot be recovered. A register entry with a dead path is a finding.

## More Human Review

A script checks presence. A person checks meaning.

Open a sample record. Does it match the control? Is the date right? Is the owner named?

A record that fails should be flagged. The owner should fix it.

## More Handoff Notes

Provide the register with the response. Mark each request as answered. Note missing items.

A clean handoff speeds fieldwork. It does not replace testing.

## More Worked Entries

Entry one. Access review for the first quarter. Control C-003. Source: identity platform. Owner: security lead. Date: March 31. Location: evidence/access/q1.csv.

Entry two. Change ticket for a release. Control C-005. Source: ticket system. Owner: operations lead. Date: May 14. Location: evidence/change/ch-042.csv.

Entry three. Restore test. Control C-011. Source: backup tool. Owner: operations lead. Date: June 21. Location: evidence/restore/q2.txt.

Each entry is specific. An auditor can open it.

## More on Missing Items

A missing record should be noted. Do not leave a blank location. Write "missing" and add a reason.

A missing item may become a finding. Honesty protects the engagement.

A fabricated record is never acceptable.

## More on Format

Prefer exports over screenshots. An export carries metadata. A screenshot may be edited.

Use common formats. CSV and text are easy to read. A proprietary format may not open later.

## More on Access

Limit access to the evidence store. Evidence may contain sensitive details.

Log access where practical. A controlled store protects integrity.

## More on Coverage Dates

A register entry should say what interval the record covers. A single date may not be enough.

A monthly report covers one month. A quarterly review covers one quarter. An annual review covers a year.

Coverage dates help the auditor see gaps. A missing quarter is visible.

## More on Review Status

Status values may be pending, reviewed, and missing. A pending entry needs attention.

A reviewed entry should name the reviewer. The date should follow creation.

A missing entry should name the reason. Honesty matters.

## More on Source Owners

Each source should have an administrator. The administrator controls retention and export.

A provider should record the administrator in the register. Questions can then be routed quickly.

## More on Training

Owners should know how to add entries. A short guide helps.

A new owner should be trained during handoff.

## Final Review Checklist

Every control has an entry. Every entry has an owner. Every entry has a location. Coverage spans the period. Missing items are explained. Review status is current.

A register that passes this check makes the audit smoother. It does not replace the records it points to.

## Extended Practical Scenario

Northstar Analytics, LLC is a fictional SaaS provider. Priya Raman is its fictional compliance manager. She maintains a register called Evault with 180 entries.

Each entry names a control, a source, an owner, a date range, and a location. Sources include TrackPoint for tickets, PulseView for alerts, and KeyVault for rotation records.

Priya reviews the register each month. She runs a small script that flags sparse coverage. In month five, it reports that control C-011 has evidence in only one month. She finds that quarterly review records were stored in a personal folder. She moves them into the controlled store and updates the entries.

When Harbor Assurance Group, LLP sends the request list, Priya uses the register to gather records. Each response is logged. Missing items are marked honestly. The fieldwork proceeds without avoidable delay.

The scenario shows that a register is routine work. It is not a last-minute artifact.

## Extended Script Explanation

The coverage script from this note groups evidence rows by control and by year-month. It uses a dictionary that maps each control to a set of months. A complete record has a date in the form used by the script. A malformed date is skipped.

The script prints controls with fewer than two distinct months. That threshold is a teaching choice. A monthly control should have more months. A quarterly control may have fewer. A reviewer should adjust the threshold to the control frequency.

The script checks structure only. It cannot open the file at the location. It cannot judge whether the record is genuine. A human must do that.

Error handling in a production version should validate the header and parse dates properly. It should report clear messages. The sample uses fictional data and has no secrets.

## Final Note

A register is an index. Its value comes from accuracy. A stale register is worse than none. Review it monthly.

## References

- [AICPA & CIMA](https://www.aicpa-cima.com/) — AICPA & CIMA. Article paths returned HTTP 404 during research on 2026-11-27. Accessed 2026-11-27.
- [ISACA](https://www.isaca.org/) — ISACA. Accessed 2026-11-27.
- [The Institute of Internal Auditors](https://www.theiia.org/) — IIA. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final) — NIST. Accessed 2026-11-27.
- [CISA](https://www.cisa.gov/) — CISA. Accessed 2026-11-27.
- [NIST SP 800-61 Rev. 2](https://csrc.nist.gov/publications/detail/sp/800-61/rev-2/final) — NIST. Accessed 2026-11-27.
