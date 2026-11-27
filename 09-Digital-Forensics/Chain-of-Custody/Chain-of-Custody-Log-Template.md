---
title: Chain of Custody Log Template
aliases:
  - Custody Log Template
  - Custody Timeline Template
tags:
  - digital-forensics
  - chain-of-custody
  - template
type: template
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Chain of Custody Log Template

> [!info]+ Key idea
>
> Use this log to record every hand of an item in time order. Each line names the item, the action, both custodians, the time, and the condition. The log is the spine of the chain because it shows continuous control.

## 1. Purpose and when to use it

A chain of custody log collects all custody events for one case in one sequence. It does not replace the individual forms. It is the index of hands: collection, intake, issue, return, transfer, examination, and disposition. A reviewer reads it to see who held an item at any moment.

Use one log per case and add a line for each event as it happens. If several items are involved, include the item identifier on every line. Do not write a line at the end of the day from memory. A late entry should be marked as late with the date it was written.

The log works with [[Evidence-Transfer-Form-Template]]. The transfer form gives detail for one handover; the log gives the sequence. Both use the same identifiers.

## 2. How to use the template

1. Create one log file or paper sheet per case.
2. Number each entry sequentially without gaps.
3. Record the event at the moment it occurs.
4. Use UTC times or include a timezone offset.
5. Name both custodians for a handover.
6. Record the condition or seal status at the handover.
7. If an entry is late, write "late entry" and the date of writing.
8. Never erase a line. Add a correction line that refers to it.

A reviewer should be able to pair each issue with a return. If a line shows an issue with no return, the log has an open period. Add a note explaining it or escalate the gap.

## 3. Field guide

| Field | What to write | Common mistake |
|---|---|---|
| Entry number | Next number in sequence | Restarting numbering |
| Evidence identifier | Item code from the register | Using a short name |
| Date and time UTC | Time of the event with zone | Local time without offset |
| Action | Collected, intake, issue, return, transfer, examined, disposed | Vague words like "handled" |
| From custodian | Role giving up control | Leaving blank |
| To custodian | Role taking control | Writing only one party |
| Reason | Why the action happened | Omitting the reason |
| Location | Room, shelf, or repository path | "Elsewhere" |
| Seal number and condition | Number and observation | Ignoring the seal |
| Reference | Form or report number | No link to detail |
| Late entry | Yes or no, with date | Silent late entry |
| Notes | Exception or correction | Hiding a problem |

## 4. Reusable template text

Copy the header and repeat the entry block for every event.

```text
CHAIN OF CUSTODY LOG
Case reference: [CASE REFERENCE]
Log owner: [CUSTODIAN ROLE]
Clock source: [LAB CLOCK / SERVER CLOCK / OTHER]

ENTRY [NUMBER]
Evidence identifier: [ITEM ID]
Date and time UTC: [YYYY-MM-DDTHH:MM:SSZ]
Action: [COLLECTED / INTAKE / ISSUE / RETURN / TRANSFER / EXAMINED / DISPOSED]
From custodian: [ROLE OR NAME / NOT APPLICABLE]
To custodian: [ROLE OR NAME / NOT APPLICABLE]
Reason: [SHORT REASON]
Location: [ROOM, SHELF, OR REPOSITORY PATH]
Seal number: [NUMBER / NOT APPLICABLE]
Seal condition observed: [OBSERVATION / NOT APPLICABLE]
Reference document: [FORM OR REPORT NUMBER]
Late entry: [NO / YES, WRITTEN ON YYYY-MM-DD]
Notes: [NONE / EXCEPTION DESCRIPTION]

Acknowledgement from: [SIGNATURE OR SYSTEM ID]
Acknowledgement to: [SIGNATURE OR SYSTEM ID]
```

Repeat the entry block. Keep the numbering continuous across the whole case.

## 5. Clearly marked fictional example

The example below is entirely fictional. Role labels are used throughout. All values are illustrative.

```text
CHAIN OF CUSTODY LOG
Case reference: EX2026
Log owner: Storage custodian (fictional role)
Clock source: Laboratory clock synchronized to UTC

ENTRY 1
Evidence identifier: EX2026-EV-0103
Date and time UTC: 2026-11-27T08:45:00Z
Action: COLLECTED
From custodian: Not applicable
To custodian: Examiner 1 (fictional role)
Reason: Authorized training exercise EX2026
Location: Training lab bench 1
Seal number: Not applicable
Seal condition observed: Not applicable
Reference document: COLLECT-0009
Late entry: No
Notes: Device powered off at collection
Acknowledgement from: Examiner 1 (fictional role)
Acknowledgement to: Examiner 1 (fictional role)

ENTRY 2
Evidence identifier: EX2026-EV-0103
Date and time UTC: 2026-11-27T11:30:00Z
Action: INTAKE
From custodian: Examiner 1 (fictional role)
To custodian: Storage custodian (fictional role)
Reason: Place item in controlled storage
Location: Shelf A, cabinet 1
Seal number: SEAL-0103
Seal condition observed: Intact, number legible
Reference document: INTAKE-0009
Late entry: No
Notes: None
Acknowledgement from: Examiner 1 (fictional role)
Acknowledgement to: Storage custodian (fictional role)

ENTRY 3
Evidence identifier: EX2026-EV-0103
Date and time UTC: 2026-11-28T09:10:00Z
Action: ISSUE
From custodian: Storage custodian (fictional role)
To custodian: Analyst 1 (fictional role)
Reason: Examination of verified working copy
Location: Analysis room A
Seal number: SEAL-0103
Seal condition observed: Intact
Reference document: TRANSFER-0004
Late entry: No
Notes: Working copy identifier EX2026-EV-0103-WC
Acknowledgement from: Storage custodian (fictional role)
Acknowledgement to: Analyst 1 (fictional role)
```

A complete log would continue with a return entry and a disposition entry. The fictional example stops at the issue to keep it short. In a real file the open period must be closed.

## 6. Validation checks

Before closing the case file, confirm that:

1. Entry numbers have no gaps.
2. Every issue has a matching return.
3. Times are ordered and include a timezone.
4. Each handover names two custodians.
5. Seal numbers agree across consecutive entries.
6. Every reference document exists in the file.
7. Late entries are marked with the date they were written.
8. Corrections refer to the original entry.

A matching hash supports integrity of the data. It does not prove authenticity or correct collection. It also does not close an open custody period in the log. Both records must be complete.

## 7. Common mistakes

| Mistake | Effect | Fix |
|---|---|---|
| Writing entries in batches | Times and details become unreliable | Write at the moment |
| Leaving the return blank | Open custody period | Add a return or explain the gap |
| Using one name for two roles | Attribution becomes unclear | Name both parties |
| Deleting a wrong line | Audit trail is broken | Add a correction entry |
| Missing reference documents | Reviewer cannot find detail | Link every entry |

## 8. Related templates

- [[Evidence-Transfer-Form-Template]] for the detail of one handover.
- [[Evidence-Access-Log-Template]] for interactions during examination.
- [[Evidence-Storage-Record-Template]] for the location history.
- [[Evidence-Intake-Form-Template]] for the first storage entry.

## Review in practice

A custody log is reviewed by tracing one item from first entry to last. Read the entries aloud in order. If a handover has only one name, ask who received the item. If an issue has no return, ask where the item is now. If a seal number changes, ask which note explains it.

The second review traces one time point across all items. Ask who held every item at that moment. This catches overlaps, where one person appears to hold two items in different places. An overlap may be a typing error. It may also be a real custody conflict.

Keep the log append-only. A correction is a new entry that refers to an earlier number. A reader should be able to see both the original value and the change. A log that is rewritten loses that history.

A matching hash supports integrity of the data. It does not prove authenticity or correct collection. It also does not close an open entry in the log. Both records must be complete before the file is closed.

## Quick reference

| Review question | Where to look |
|---|---|
| Who held the item on a date | Entries for that identifier |
| Is an issue closed | Matching return entry |
| Did the seal change | Seal fields on consecutive entries |
| Was an entry late | Late entry field |
| Where is the detail | Reference document field |

A log is a sequence, so order matters more than presentation. Number entries without gaps. A missing number is a question that must be answered. See [[Chain-of-Custody-Failures]] for how gaps affect the chain.

## References

- [ISO/IEC 27037:2012: Guidelines for identification, collection, acquisition and preservation of digital evidence](https://www.iso.org/standard/44381.html) — ISO/IEC. 2012. Accessed 2026-11-27.
- [NIST SP 800-92: Guide to Computer Security Log Management](https://csrc.nist.gov/pubs/sp/800/92/final) — NIST. September 2006. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [NIST FIPS 180-4: Secure Hash Standard](https://csrc.nist.gov/pubs/fips/180-4/final) — NIST. August 2015. Accessed 2026-11-27.
- [NIST SP 800-101 Rev. 1: Guidelines on Mobile Device Forensics](https://csrc.nist.gov/pubs/sp/800/101/r1/final) — NIST. May 2014. Accessed 2026-11-27.
