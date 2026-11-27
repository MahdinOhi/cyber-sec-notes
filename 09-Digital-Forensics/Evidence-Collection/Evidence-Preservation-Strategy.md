---
title: Evidence Preservation Strategy
aliases:
  - Preservation Strategy
  - Digital Evidence Preservation Plan
tags:
  - digital-forensics
  - evidence-collection
  - preservation
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Collection Concepts and Workflows
---

# Evidence Preservation Strategy

An evidence preservation strategy is a plan for protecting evidence from loss or change from identification through long-term storage. It turns the preservation principle into repeatable actions.

> [!info]+ Key idea
>
> Preserve the most volatile evidence first, keep originals untouched, store verified copies, and record every step. A strategy works only when each step is assigned and checked.

Preservation relates to [[Digital-Evidence-Preservation]], [[Evidence-Preservation]], and [[Order-of-Volatility]]. This note explains how to plan preservation across an investigation.

```mermaid
flowchart TD
  VOL["Collect volatile evidence first"] --> ISO["Isolate sources"]
  ISO --> ORIG["Preserve originals unchanged"]
  ORIG --> IMG["Create verified images"]
  IMG --> WC["Analyze verified working copies"]
  WC --> CHECK["Schedule periodic hash checks"]
```

The diagram shows the preservation order. Volatile collection comes first, and integrity checks continue after analysis.

---

## Fundamentals

### Goals of preservation

A preservation strategy aims to:

- Capture volatile data before it disappears.
- Prevent changes to original evidence.
- Keep copies accurate and accessible.
- Maintain a defensible record of custody.
- Support analysis without touching originals.

### The preservation hierarchy

A useful hierarchy is:

1. Original evidence: never modified.
2. Forensic image: verified exact copy of the original.
3. Verified working copy: copy used for analysis.
4. Derived evidence: files and artifacts extracted during analysis.
5. Analytical output: reports and findings.

See [[Original-vs-Forensic-Image-vs-Working-Copy]]. Each level has its own integrity record.

### Preservation vs collection

Collection is the act of acquiring data. Preservation is the ongoing protection of that data. Collection ends; preservation continues for the life of the case and often beyond. [[Evidence-Storage]] in the chain of custody domain covers storage practice.

### Legal hold and retention

A legal hold is an instruction to preserve data that would otherwise be deleted. Apply it early to mailboxes, logs, backups, and cloud data. Record the hold identifier and scope. Retention policies may delete evidence if not suspended. [[Log-Retention]] in the log analysis domain explains retention effects by path text.

---

## Technical internals

### Prioritization by volatility

A strategy ranks sources by how quickly they change:

1. CPU registers and process state in a running system.
2. Memory and network connections.
3. File system metadata and temporary files.
4. Logs that rotate.
5. Disk images and static files.
6. Backups and long-term archives.

This is the order of volatility described in [[Order-of-Volatility]]. Collect the most volatile first unless authorization or risk says otherwise.

### Isolation and static period

Isolation reduces change. Methods include:

- Disconnecting network cables for a powered-off device.
- Airplane mode or Faraday bags for mobile devices.
- Powering off a system only after volatile collection, because power-off loses memory.
- Stopping services only when authorized and documented.

Every isolation action has side effects. Record them. See [[Mobile-Evidence-Acquisition]] and [[Live-vs-Dead-Acquisition]].

### Storage design

Preservation storage should include:

- A dedicated evidence volume separate from analysis work.
- Access control with named accounts.
- Redundancy such as a redundant array of independent disks (RAID) or backup copies.
- Write-once or immutable media where available.
- Environmental protection for physical media.
- Regular integrity checks with hashes.

[[Evidence-Access-Control]] and [[Evidence-Storage]] describe custody controls.

### Verification schedule

Hashes should be checked:

- At acquisition.
- After transfer.
- Before analysis.
- After analysis.
- Periodically during long-term storage.

A scheduled check detects bit rot or unauthorized change. Record each result.

### Documentation throughout

The strategy must assign who records what. Every transfer, access, and examination needs an entry. [[Evidence-Collection-Documentation]] lists the required fields.

---

## Forensic analysis

### Observable evidence

Observable evidence in a preservation strategy includes hashes, access logs, storage records, and transfer entries. These facts show how evidence was protected.

### Artifacts of preservation

Preservation creates artifacts: manifests, logs, sealed containers, and backup copies. These are process records, not evidence of the incident. Keep them with the case.

### Supported and unsupported conclusions

A strategy with matching hashes and complete records supports the statement that evidence was preserved after collection. It does not prove the evidence was correct before collection. State that limit.

### Alternative explanations

A hash change may mean storage failure rather than tampering. A missing access log may be a logging gap. Offer alternatives before assigning cause.

### Reliability and correlation

Reliability comes from consistent execution and independent review. Correlate storage records with hash logs and transfer forms. [[Chain-of-Custody-Failures]] describes what happens when records break.

---

## Practical implementation

The following examples are illustrative and were not executed. Validation status: `NOT_TESTED`.

### Creating a hashed evidence manifest

```bash
# Hash each file in an evidence directory and write a manifest.
sha256sum /evidence/CASE-20261127/* \
  > /records/CASE-20261127/manifest.sha256
```

Purpose: record integrity for all evidence files. Installation: GNU coreutils. Expected output: a manifest with hash and path per line. Interpretation: store the manifest separately and protect it. Limitation: a manifest does not prove completeness of the original acquisition.

### Verifying stored evidence

```bash
# Check stored evidence against its manifest.
sha256sum -c /records/CASE-20261127/manifest.sha256
```

Purpose: detect change during storage. Expected output: `OK` for each file. Interpretation: any `FAILED` requires investigation. Limitation: the manifest must be trustworthy.

### Scheduling a periodic check

```python
"""
Objective: build a simple preservation checklist for a case.
Dependencies: Python 3.11+ standard library.
Installation: none required.
Validation status: NOT_TESTED. Illustrative example.
"""
steps = [
    "identify sources",
    "apply legal hold",
    "collect volatile data",
    "acquire images through write blocker",
    "compute and record hashes",
    "store originals in evidence volume",
    "create verified working copies",
    "record every transfer",
    "re-verify hashes before and after analysis",
]
for number, step in enumerate(steps, 1):
    print(f"{number}. {step}")
```

Structure: the script prints a checklist. Limitations: a checklist is a reminder, not proof that steps were performed.

### Preservation record excerpt

```yaml
case_id: "CASE-20261127"
legal_hold_id: "illustrative"
sources:
  - "lab SSD"
  - "lab network capture"
  - "lab cloud export"
originals_location: "/evidence/CASE-20261127/originals"
working_location: "/work/case-20261127"
verification_schedule: "acquisition, transfer, pre-analysis, post-analysis, monthly"
access_control: "named accounts only"
last_verification_utc: "illustrative"
```

---

## Advanced

### Automating integrity monitoring

A script can re-hash files on a schedule and report changes. Keep it read-only on evidence and write only to a records directory.

```python
"""
Objective: compare current hashes with a stored manifest dictionary.
Dependencies: Python 3.11+ standard library.
Installation: none required.
Validation status: NOT_TESTED. Illustrative example.
"""
stored = {"image.raw": "placeholder-a", "capture.pcap": "placeholder-b"}
current = {"image.raw": "placeholder-a", "capture.pcap": "placeholder-c"}
for name, value in current.items():
    status = "OK" if stored.get(name) == value else "CHANGED"
    print(f"{name}: {status}")
```

Limitations: values here are placeholders; a production tool must compute real hashes.

### Cloud preservation

Cloud data needs legal hold, export, and provider metadata. Retention windows are short. See [[Cloud-Evidence-Collection]]. Preserve exports and record the time range and region.

### Encrypted evidence

If evidence is encrypted, preserve the ciphertext and any keys lawfully obtained. Record that contents cannot be examined until decrypted. Do not claim analysis of data that remains encrypted. [[Full-Disk-Encryption]] covers encryption effects.

### Anti-forensic indicators

Shortened retention, disabled logging, or deleted backups may indicate deliberate obstruction or routine policy. Record these as observations with alternatives.

### Cross-source correlation

A strategy should preserve sources together so they can be correlated later. Store disk images, memory images, captures, and logs under one case record with synchronized UTC times. [[Event-Correlation]] offers methods by path text.

---

## Summary

A preservation strategy ranks sources by volatility, isolates them, protects originals, verifies copies, and records every step. Apply legal holds early, schedule hash checks, and keep originals separate from working copies.

## Building and Maintaining a Preservation Plan

A preservation plan turns principles into assigned tasks. This section describes how to build one and keep it current.

### Plan components

A plan names the sources, the order of collection, the method for each source, the tools and versions, the storage locations, the integrity checks, the people responsible, and the review schedule. It also names the legal authority and the scope. Without an assigned person, a task may be assumed to be someone else's job. Without a schedule, periodic hash checks never happen. Write the plan early and update it as new sources are identified.

### Roles

Assign a collector, a custodian, an examiner, and a reviewer. The collector performs acquisition and writes the collection record. The custodian controls storage, sealing, and transfers. The examiner analyzes working copies. The reviewer checks records and hashes. One person may hold several roles in a small lab, but the roles must still be named. Separation reduces the chance that a single mistake goes unnoticed. See [[Evidence-Access-Control]].

### Storage tiers

Use at least two tiers. The original tier holds originals and forensic images in read-only storage with strict access control. The working tier holds copies for analysis. Derived evidence and reports form a third logical tier with their own records. Keep tiers in separate directories or volumes so that a tool cannot overwrite an original by mistake. Record the location of each item in the case record.

### Schedule of integrity checks

Check hashes at acquisition, after each transfer, before analysis, after analysis, and periodically during storage. The period depends on the storage medium and the case; a monthly check is a reasonable lab default. Record each check with a UTC time and result. A change triggers an investigation, not an automatic rewrite of the manifest. See [[Forensic-Acquisition-Verification]].

### Legal hold integration

When a hold is possible, apply it before collection and record the identifier. Map each source to the hold scope. Some sources may be outside the hold; state that explicitly. If a source has short retention, collect it first. Review the hold when the scope changes. A hold that is not monitored can lapse without anyone noticing.

### A worked preservation plan

A lab case names three sources: a virtual disk, a network capture, and a synthetic cloud export. The plan ranks the capture as most volatile, then the disk state, then the cloud export with a short retention. The collector isolates the lab segment, captures traffic, hashes the file, and stores it read-only. The disk is imaged through a validated blocker, hashed, and stored. The cloud export is retrieved from supplied local files, hashed, and stored. The custodian records transfers. The examiner creates working copies and verifies each. The reviewer checks all records. A monthly hash check is scheduled. Every item has an identifier and a location. That level of detail makes the plan usable.

### Maintaining the plan

Review the plan when a source is added, a tool changes, a transfer occurs, or an error is found. Update it with dated entries. Do not replace the plan silently; keep earlier versions so the history is visible. At case close, confirm that every item in the plan has a record, a hash, and a storage location. Any gap is stated in the final report.

### Limits

A plan cannot prevent every loss. Provider outages, hardware failure, and human error remain possible. The value of a plan is that it makes losses visible and gives a recorded response. State in the report that preservation covers what the records show, not every conceivable event.

## Key Terms and Guided Review

### Glossary

Access control is the set of rules that decides who may view or change evidence. Named accounts and logs support it.

Backup is a secondary copy used for recovery. It must be integrity-checked like the primary copy.

Custodian is the person responsible for storage, sealing, and transfers. The role is named in the plan.

Evidence tier is a storage level, such as original, working, or derived. Tiers are kept separate to prevent accidental writes.

Hash schedule is the set of times when integrity is rechecked: acquisition, transfer, before analysis, after analysis, and periodically.

Immutable storage is storage that cannot be altered after writing. It is useful for originals where available.

Legal hold is an instruction to preserve data from deletion. Apply it early and record the identifier and scope.

Preservation plan is the written assignment of sources, methods, roles, storage, checks, and schedule.

Redundancy is the use of multiple copies or storage devices to reduce loss risk. Each copy needs its own integrity record.

Retention is how long data is kept. Short retention requires early collection and a hold where possible.

Review is the periodic check that the plan is being followed. It checks records, hashes, and locations.

Role separation is the assignment of collector, custodian, examiner, and reviewer roles. It reduces undetected mistakes.

Sealing is physical containment with a label. It records who accessed an item.

Storage tier is a logical or physical location for a category of evidence. Keep originals separate from working copies.

Working copy is a duplicate used for analysis. It can be discarded and recreated from an image.

### Guided review questions

Question one: what is preserved first and why? Guidance: the most volatile evidence, because it will disappear soonest. This is the order of volatility.

Question two: why name roles in a preservation plan? Guidance: so every task has an owner. Unassigned tasks are often assumed to be someone else's job.

Question three: how often should hashes be rechecked? Guidance: at acquisition, after transfers, before and after analysis, and periodically during storage. Record each result.

Question four: why keep storage tiers separate? Guidance: so a tool cannot overwrite an original by mistake and so the integrity meaning of each item is clear.

Question five: what should happen when a hash changes during storage? Guidance: investigate; do not automatically rewrite the manifest. The change may be corruption or unauthorized access.

Question six: what does a legal hold require? Guidance: early application, a recorded identifier and scope, and monitoring so it does not lapse.

Question seven: what can a plan not prevent? Guidance: provider outages, hardware failure, and human error. Its value is making losses visible and recorded.

## Extended Preservation Plan Template in Practice

A preservation plan is only useful when it is written down and followed. This section expands the plan components into a working template with guidance for each part.

### Scope statement

Begin with one paragraph naming the case, the legal authority, the systems or items in scope, and the time window of interest. The scope statement prevents later disagreement about whether a source should have been collected. If the scope changes, add a dated update rather than rewriting the paragraph.

### Source inventory

List each source with an identifier, location, type, owner, and expected volatility. Volatility is the likelihood that data will change or disappear. Rank the list so the most volatile source is collected first. For a lab case this might be a network capture, then a running system's memory, then a disk, then a synthetic cloud export with a short retention.

### Method assignment

For each source, state the acquisition method and why. Live collection is chosen when volatile data matters more than the risk of change. Dead collection through a write blocker is chosen for storage media. Supported exports are chosen for cloud sources. Record the tool and version that will be used, and update the entry if the tool changes.

### Role assignment

Name the collector, custodian, examiner, and reviewer for each source. In a small lab one person may hold several roles, but the roles must still be named. A task with no name is a task nobody owns. Record contact details where the lab requires them.

### Preservation controls

List the controls for each source: write protection, isolation, legal hold, access control, and sealing. State which control applies and why. A network capture has no write blocker but needs a documented filter and a hash. A mobile device needs isolation and lock-state recording. A cloud source needs a hold and a metadata record.

### Integrity schedule

Write the schedule explicitly: hash at acquisition, after each transfer, before analysis, after analysis, and monthly during storage. Assign each check to a role. A schedule without an owner is a wish. Record the result of every check with a UTC time.

### Storage map

List the location of each storage tier. Name the volume or container, not just a directory path. State who can access it and how access is logged. Keep originals and images separate from working copies. Keep backups in a different location and integrity-check them as well.

### Legal hold register

For each source under hold, record the hold identifier, scope, date applied, and the person who applied it. Set a review date so the hold does not lapse unnoticed. If a source is not covered by a hold, say so and collect it early.

### Review and update

Review the plan at each phase change and after any error. Add dated updates. Do not replace the plan silently; earlier versions explain why decisions were made. At case close, check that every source in the inventory has an identifier, a method record, a hash, a storage location, and an examination history.

### Worked plan summary

A lab case with three sources produces a plan of roughly two pages. It names the collector and reviewer, ranks the network capture first, assigns a validated blocker to the disk, records local synthetic files for the cloud export, sets a monthly hash check, and maps originals to one volume and working copies to another. Every statement is concrete. A reviewer reading the plan can tell what should have happened and compare it with what the records show. That comparison is the purpose of a preservation plan: it makes both success and failure visible.

### Closing note

A preservation plan is a living document. It is written before collection, updated as sources are found, reviewed at each phase change, and checked at case close. Its purpose is not to guarantee that nothing can go wrong. Its purpose is to make the intended handling explicit so that any departure is visible and recordable. That visibility is what allows another examiner to trust the work without taking it on faith.

### Final review prompts

At case close, compare the plan with the records. Every source in the inventory should have an identifier, a method, a hash, a storage location, and a verification history. Every role should have a named person. Every scheduled hash check should have a dated result or an explanation for why it was missed. A plan that exists only in memory is not a plan; a plan that exists on paper and is followed is evidence of disciplined work.

## References

- [NIST SP 800-86 Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [SWGDE Best Practices for Computer Forensics](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [ENFSI Guidelines on Best Practice for Forensic Science Providers](https://enfsi.eu/) — European Network of Forensic Science Institutes. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
