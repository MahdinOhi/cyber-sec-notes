---
title: Data Retention OSINT
aliases:
  - OSINT Retention Policy
  - Retention and Deletion
tags:
  - osint
  - process
  - privacy
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Data Retention OSINT

> [!info]+ Key idea
>
> Keep research material only as long as the question needs it. A retention schedule states what is kept, where, for how long, and how it is deleted.

This note explains retention for OSINT work. Examples use synthetic records and an owned lab domain. No personal data is kept.

## Fundamentals

### Definition

Retention is the practice of keeping records for a defined period and deleting them afterwards. A retention schedule is the rule that sets the period. Deletion is the action that ends it.

Retention is not the same as preservation. Preservation keeps evidence intact for review. Retention decides how long that evidence exists.

### Why retention matters

- Privacy: unnecessary data is a risk. Shorter retention reduces it.
- Security: stored research material can reveal what an organisation knows.
- Cost: large collections need storage and management.
- Accuracy: old data is easy to misapply to current questions.
- Accountability: a clear rule is easier to defend than an ad hoc habit.

### Retention schedule fields

A schedule states: data category, purpose, storage location, retention period, deletion method, and owner.

| Category | Purpose | Period | Owner |
|---|---|---|---|
| Source records | Review of findings | 90 days after report | Project lead |
| Stored captures | Verification of quotes | 30 days after report | Project lead |
| Final report | Decision record | Per organisational policy | Owner |
| OPSEC notes | Process review | 30 days after report | Project lead |

Periods here are illustrative for a student lab. Real organisations set periods from law, contracts, and policy.

### Legal hold

A legal hold pauses deletion when material may be needed for a legal matter. If a hold exists, follow it. Do not delete material under hold. Record the hold reference in the retention log. For learning labs, no hold normally applies.

### Safe defaults

Use the shortest period that still allows review. Store the least data. Keep final findings longer than raw captures when a decision record is needed. Delete raw material first.

## Technical Internals

### Retention lifecycle

```mermaid
flowchart TD
  C["Create record"] --> S["Store in research area"]
  S --> T{"Retention date reached"}
  T -->|No| U["Keep with limited access"]
  T -->|Yes| H{"Legal hold active"}
  H -->|Yes| K["Keep and log hold"]
  H -->|No| D["Delete and log deletion"]
  D --> V["Verify deletion"]
```

The hold check comes after the date check. A hold overrides the schedule. Verification closes the loop so deletion is not only assumed.

### Storage tiers

Use two tiers for a small project.

- Active tier: current source records and working copies, access limited to the team.
- Archive tier: final report and hash index, kept longer, read-only.

Raw captures belong in the active tier and are deleted early. Findings belong in the archive tier.

### Deletion methods

Deleting a file from a folder is not always secure deletion. On managed systems, follow the organisation's deletion process. For cloud storage, check how deletion and backups work. Record what was deleted and when. If a hash index remains, note that the index records a file that no longer exists.

### Retention tags

Attach retention metadata to each record: category, created date, retention days, and deletion due date. A script can list items due for deletion. This is simpler than relying on memory.

### Backups and copies

Copies in exports, chat messages, and screenshots escape the retention schedule. Keep distribution narrow. Do not paste raw records into personal channels. When deleting, include working copies and temporary files.

## Verification and Analysis

### Reviewing a retention schedule

Ask five questions.

1. Is each data category assigned an owner?
2. Is the period justified by the purpose?
3. Is the storage location known?
4. Is there a deletion method?
5. Is deletion logged?

Missing answers create orphaned data.

### Auditing deletion

After a deletion run, list the expected items and confirm each is gone. Keep the deletion log outside the deleted set. A hash index may remain as a record of what existed, with a note that the file was removed.

### Handling legal holds

If a hold appears, log the reference and the affected categories. Pause deletion for those categories only. Keep other categories on schedule. When the hold ends, resume and log the change.

### Privacy link

Retention is a privacy control. Shorter retention reduces exposure to personal data that arrived by accident. If a source returned personal data, exclude it at collection; if it was already stored, delete it at review. See [[Privacy-Protection-OSINT]].

## Practical Implementation

### Retention tags in Python

Objective: attach retention dates to records and list items due for deletion.

Dependencies: Python 3.11 or newer, standard library only. No network access. Synthetic dates.

```python
from dataclasses import dataclass
from datetime import date, timedelta

@dataclass(frozen=True)
class RetainedItem:
    item_id: str
    category: str
    created: date
    retention_days: int

    def due(self) -> date:
        return self.created + timedelta(days=self.retention_days)

    def overdue(self, today: date) -> bool:
        return self.due() <= today

items = [
    RetainedItem("SR-001", "source record", date(2026, 11, 1), 90),
    RetainedItem("CAP-001", "capture", date(2026, 11, 1), 30),
]

today = date(2026, 12, 5)
for item in items:
    print(item.item_id, item.due(), "overdue:", item.overdue(today))
```

Key functions: `due` computes the deletion date from creation plus the period. `overdue` compares with a given day so the check is deterministic.

Expected output: two lines with due dates and overdue status. On 2026-12-05 the capture is overdue and the source record is not. Code validation is NOT_TESTED.

Common errors: using the report date instead of the creation date. Limits: the script does not delete files. It only reports due items.

### Retention log in text

```text
Category: source records
Created: 2026-11-01
Retention: 90 days
Due: 2026-01-30
Owner: project lead
Location: research-01/records
Deletion: remove folder and working copies, keep hash index with removal note
Hold: none
Deletion confirmed: <fill after real deletion>
```

Explain the fields: Owner assigns responsibility. Location makes deletion possible. Deletion names the method. Hold records whether deletion is paused. Do not write a confirmation until deletion actually happened.

## Advanced Practice

### Programme-level retention

A repeated programme keeps final reports and hash indexes longer than raw data. Each cycle gets a new folder with its own due date. A schedule review each quarter lists due items and holds. This keeps storage stable over time.

### Automation limits

Automation can list due items and log deletions. It cannot decide whether a legal hold applies. Keep human sign-off before deleting anything.

### OPSEC connection

Old research material can reveal past interests. Deleting it on schedule protects the investigator and the organisation. Keep the distribution list short and delete copies in shared channels as part of cleanup.

### Enterprise self-audit

An organisation running self-audits should set retention in its OSINT policy. Source records support review; final reports support decisions. Raw captures have the shortest life. This matches both privacy goals and operational needs.

### Research findings

Privacy guidance consistently identifies storage limitation as a core principle. In OSINT practice, the same rule reduces harm: material that no longer serves the question should not remain available for misuse.

## Common Mistakes

- Keeping everything indefinitely.
- Deleting the report but keeping raw copies everywhere.
- Ignoring a legal hold.
- Assuming a folder deletion removed all copies.
- Writing a deletion confirmation before deletion.
- Keeping personal data past its purpose.

## Key Takeaways

1. Retention decides how long records exist; preservation keeps them intact.
2. A schedule states category, purpose, location, period, method, and owner.
3. Legal holds override deletion.
4. Delete raw captures before final findings.
5. Log deletion only after it happens.

## Setting a Retention Schedule for a Lab Project

This walkthrough sets retention for one synthetic project. No live data is involved. The decisions are written before collection.

### Step one: list what the project creates

Write every artefact the project will produce.

- source records in JSON Lines
- working copies of synthetic captures
- the hash index
- the OPSEC and privacy notes
- the findings report
- temporary files from scripts

A category that is not listed cannot be scheduled. Listing first prevents orphaned files.

### Step two: assign a purpose to each

Source records support review of findings. Captures support verification of quotes. The hash index supports integrity checks. OPSEC notes support process review. The report supports the decision. Temporary files support nothing after the script ends.

Purpose drives period. An artefact with no purpose after the report should be deleted at report acceptance.

### Step three: set periods

| Category | Period | Trigger |
|---|---|---|
| Source records | 90 days | After report acceptance |
| Captures | 30 days | After report acceptance |
| Hash index | 180 days | After report acceptance |
| OPSEC and privacy notes | 30 days | After report acceptance |
| Findings report | Per owner policy | Acceptance |
| Temporary files | End of session | Session close |

These numbers are illustrative for a lab. A real organisation sets them from law, contract, and policy. The important part is that each category has one number and one trigger.

### Step four: name storage locations

Write the folder for each category. Source records and captures live in the research folder with limited access. The report lives in the owner's folder. Temporary files live in a session folder that is emptied at close. A category with no named location cannot be deleted reliably.

### Step five: name the owner

Assign one owner per category. For a lab, the student owns all categories except the report, which the lab owner keeps. An owner is the person who confirms deletion, not necessarily the person who performs it.

### Step six: write the deletion method

For each category, say how deletion happens. "Remove the folder and all working copies; keep the hash index with a removal note." If storage offers object locking or backup copies, check how those are handled. A deletion that leaves hidden copies is not complete.

### Step seven: handle holds

Write one line: "No legal hold applies to this lab project." If a hold appears, log the reference and pause deletion for the affected categories. Resume when the hold ends and log that too.

### Step eight: verify and log

At the due date, list the expected items, delete them, then list the folder again. Write the confirmation after the check. Keep the deletion log outside the deleted set. A hash index entry for a removed file gets a note such as "source removed after retention".

### What the schedule achieves

The schedule lets a reviewer answer three questions quickly. What do we keep? Why? When does it go away? Those answers protect privacy, reduce storage, and prevent old records from being reused for current claims.

## Questions Beginners Ask

Can retention be shorter than the review period? No. Keep records until review ends. Set the trigger after acceptance, not before.

Should I keep everything for a year just in case? No. "Just in case" is not a purpose. Define the decision that needs the record.

Do hashes count as personal data? A hash of a document that contains personal data can still be linked. Keep hash indexes under the same access limits.

What if a file is in two folders? Delete both. Keep a list of copy locations in the retention log.

Can I keep the report longer than the records? Yes. Reports are decision records; raw records support review. Different purposes, different periods.

Who confirms deletion? The named owner, after the action. Never pre-fill a confirmation.

Does deleting a file remove provider logs? No. Provider logs are outside the project schedule. Do not claim they were deleted.

## Practice Exercises

1. List six artefacts from a synthetic project and assign purpose, location, owner, and period to each.
2. Compute the due date for three items with different retention days from a fixed creation date.
3. Write a deletion log entry with a verification line, using a future date and no confirmation yet.

Invent all values. Do not collect live data.

## Retention Decisions in Practice

This section follows retention through a whole project and explains the decisions a reviewer will ask about.

### What stays and what goes

A reviewer expects a short answer. Source records stay long enough to support review. Captures go early because they are the largest and most sensitive category. The hash index stays longer because it records what existed without holding the content. The report stays under the owner's policy because it is the decision record. Temporary files go at session close.

Write that pattern as one paragraph in the plan. A table alone can be read too quickly; the paragraph explains why the order matters.

### The retention register

Keep a register with one row per category. Columns: category, purpose, location, owner, created, period, due date, deletion method, confirmation. Fill the first seven before collection. Fill confirmation after deletion. An empty confirmation cell on a past due date is a finding.

For a small lab, five rows are enough. More rows mean more work at deletion time and more chances to miss a folder.

### Handling copies

Copies are the hardest part. A capture saved to a report folder, a screenshot pasted into a message, and a JSON export all sit outside the main schedule. At creation, limit where copies may go. At deletion, search those locations. Keep a short list of known copy locations in the register. A retention rule that covers only the main folder is not a retention rule.

### Legal hold in practice

A hold is rare in a lab but common in real work. If one appears, write the reference, the date, and the categories affected. Pause deletion only for those categories. Continue deleting unrelated material. When the hold ends, restart the clock and record the new due dates. Never delete under hold, and never use a hold as a reason to keep everything.

### Verification of deletion

After deletion, list the folder again. Confirm that each item in the due list is gone. Write the confirmation with a time and the name of the person who checked. Keep this log outside the deleted set. If backups exist, note whether they are in scope. Do not claim that provider-side logs were deleted.

### Reviewing the schedule

Once a year or per cycle, ask whether each purpose still exists. A category whose purpose ended should be deleted; a category whose purpose grew may need a longer period. Record the change with a reason. A schedule that is never reviewed becomes habit rather than policy.

### A Short Example Register

```text
Category: source records
Purpose: review of findings
Location: research-01/records
Owner: lab-student
Created: 2026-11-01
Period: 90 days
Due: 2027-01-30
Method: delete folder and working copies
Confirmation: <fill after deletion>
```

Repeat this block for each category. The format is plain text so it can live beside the plan in any editor.

## Retention Questions a Reviewer Asks

A reviewer asks where each category lives. If you cannot name the folder, deletion cannot be verified. A reviewer asks who owns the decision to delete. If the answer is "the team", nobody is accountable. A reviewer asks what happens to copies. If the answer is unknown, the schedule is incomplete.

A reviewer also asks why the period is what it is. "We always kept it a year" is not a reason. Link the period to a purpose and a decision. A report may need to stay for an audit; working copies do not.

Answer these four questions in the retention section of the plan. Four short lines remove most deletion problems. At deletion time, follow the lines exactly and write the confirmation. If a line turns out to be wrong, change the schedule first and then act. Acting first and documenting later defeats the purpose.

## Closing Note

Retention is a decision made at creation and carried through to deletion. Name the category, the purpose, the location, the owner, and the date. At the date, delete and confirm. A schedule with four short lines per category is enough for a lab and prevents years of forgotten material.

Keep the retention log with the plan, not with the deleted data. A reviewer who opens an old project should see both the schedule and the confirmation. Without the log, a deleted file looks like a lost file.

Write the deletion confirmation in plain language. State what was deleted, from where, by whom, and when. Four short fields are enough. If a copy remains somewhere, say where and why. Honest partial deletion is easier to manage than an assumed complete one.

A retention rule that nobody can find is not a rule. Put it in the plan and in the folder index. Review it when the project closes, not when storage runs out.

Deletion is a normal end to a project, not a sign that the work failed. Records served their purpose and can go. The report and the decision remain with the owner.

Set the deletion date when the record is created. A date chosen later is usually chosen too late.

Keep the retention register with the plan. Both belong to the same single decision.

## References

- [Regulation (EU) 2016/679 — General Data Protection Regulation](https://eur-lex.europa.eu/eli/reg/2016/679/oj) — European Union. Accessed 2026-11-27.
- [European Data Protection Board](https://www.edpb.europa.eu/) — EDPB. Accessed 2026-11-27.
- [NIST SP 800-86 — Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. Accessed 2026-11-27.
- [NIST FIPS 180-4 — Secure Hash Standard](https://csrc.nist.gov/pubs/fips/180-4/final) — NIST. Accessed 2026-11-27.
- [Python 3 documentation — datetime](https://docs.python.org/3/library/datetime.html) — Python Software Foundation. Accessed 2026-11-27.
- [Internet Archive](https://archive.org/) — Internet Archive. Accessed 2026-11-27.
- [CISA — Cybersecurity and Infrastructure Security Agency](https://www.cisa.gov/) — CISA. Accessed 2026-11-27.
