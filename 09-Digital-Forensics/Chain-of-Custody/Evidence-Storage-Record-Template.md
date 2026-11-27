---
title: Evidence Storage Record Template
aliases:
  - Storage Record Template
  - Evidence Location Record
tags:
  - digital-forensics
  - chain-of-custody
  - template
type: template
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Evidence Storage Record Template

> [!info]+ Key idea
>
> Use this record to state where an item is held, who controls the area, and when it was accepted, issued, and returned. It turns a physical location or repository path into a documented custody state.

## 1. Purpose and when to use it

A storage record answers the question "where is the item now?" Use it when an item is accepted into storage and update it on every issue and return. Create one record per item. If an item moves to a different shelf, add a movement entry rather than overwriting the original location.

The record also states the container and seal. A seal number that stays the same across issue and return supports the statement that the container was not opened. A change requires an explanation. See [[Evidence-Storage]] and [[Evidence-Sealing]].

For digital evidence, the storage location is a repository path. The record should name the path, the access group, and the hash baseline. A backup location belongs in the same record so a reviewer can find a historical copy.

## 2. How to use the template

1. Create the record at acceptance from the intake form.
2. Fill the identifier, location, container, and seal fields.
3. Record the acceptance time in UTC.
4. Add an issue entry when the item leaves storage.
5. Add a return entry when it comes back.
6. For a move within storage, add a movement entry with old and new locations.
7. Keep the record until final disposition.

Write condition as observation. "Seal intact, number legible" is an observation. "Clearly untampered" is an interpretation. Keep interpretations out of the record.

## 3. Field guide

| Field | What to write | Common mistake |
|---|---|---|
| Evidence identifier | Code from the register | Writing a description instead |
| Storage location | Shelf, cabinet, room, or repository path | "In storage" |
| Container | Bag, box, or digital repository | Omitting the container |
| Seal number | Number on the closure | Assuming it from memory |
| Accepted time | UTC time of acceptance | Local time without zone |
| Accepting custodian | Role responsible | Leaving blank |
| Access restriction | Who may enter or retrieve | "Everyone in the lab" |
| Hash reference | Baseline record | No link |
| Issue entries | Times and receiving roles | Missing return |
| Return entries | Times and seal check | Silent return |
| Movement entries | Old and new locations | Overwriting the old location |
| Retention rule | Rule or date for review | "Keep forever" |
| Status | Stored, issued, transferred, disposed | Stale status |

## 4. Reusable template text

Copy the header and add entries as events occur.

```text
EVIDENCE STORAGE RECORD

Case reference: [CASE REFERENCE]
Evidence identifier: [ITEM ID]
Container: [BAG / BOX / CASE / DIGITAL REPOSITORY]
Seal number at acceptance: [NUMBER / NOT APPLICABLE]
Accepted time UTC: [YYYY-MM-DDTHH:MM:SSZ]
Accepting custodian: [ROLE OR NAME]
Storage location: [SHELF, CABINET, ROOM, OR REPOSITORY PATH]
Access restriction: [NAMED ROLES]
Hash baseline reference: [RECORD NUMBER]
Retention rule: [RULE OR REVIEW DATE]
Current status: [STORED / ISSUED / TRANSFERRED / DISPOSED]

EVENT ENTRIES

Entry [NUMBER]
Date and time UTC: [YYYY-MM-DDTHH:MM:SSZ]
Event: [ACCEPTED / ISSUED / RETURNED / MOVED / VERIFIED / DISPOSED]
Location before: [LOCATION / NOT APPLICABLE]
Location after: [LOCATION / NOT APPLICABLE]
Seal number observed: [NUMBER / NOT APPLICABLE]
Seal condition observed: [OBSERVATION / NOT APPLICABLE]
Custodian or actor: [ROLE OR NAME]
Reference document: [FORM OR REPORT NUMBER]
Note: [SHORT OBSERVATION / NONE]

Add one block per event in time order.
```

## 5. Clearly marked fictional example

The example below is entirely fictional and uses role labels only.

```text
EVIDENCE STORAGE RECORD

Case reference: EX2026
Evidence identifier: EX2026-EV-0106
Container: BAG
Seal number at acceptance: SEAL-0106
Accepted time UTC: 2026-11-27T11:00:00Z
Accepting custodian: Storage custodian (fictional role)
Storage location: Shelf A, cabinet 1, room A
Access restriction: Storage custodian and named analysts only
Hash baseline reference: VERIFY-EX2026-0106
Retention rule: Review after case EX2026 closes
Current status: STORED

EVENT ENTRIES

Entry 1
Date and time UTC: 2026-11-27T11:00:00Z
Event: ACCEPTED
Location before: Not applicable
Location after: Shelf A, cabinet 1, room A
Seal number observed: SEAL-0106
Seal condition observed: Intact, number legible
Custodian or actor: Storage custodian (fictional role)
Reference document: INTAKE-0012
Note: Item received from Examiner 1 (fictional role)

Entry 2
Date and time UTC: 2026-11-28T09:10:00Z
Event: ISSUED
Location before: Shelf A, cabinet 1, room A
Location after: Analysis room A
Seal number observed: SEAL-0106
Seal condition observed: Intact
Custodian or actor: Analyst 1 (fictional role)
Reference document: TRANSFER-0008
Note: Working copy EX2026-EV-0106-WC used for examination

Entry 3
Date and time UTC: 2026-11-28T16:20:00Z
Event: RETURNED
Location before: Analysis room A
Location after: Shelf A, cabinet 1, room A
Seal number observed: SEAL-0106
Seal condition observed: Intact
Custodian or actor: Storage custodian (fictional role)
Reference document: TRANSFER-0009
Note: None
```

The fictional record shows three events and a current status of stored. A real record continues until disposition. Each event names a source document so a reviewer can find the detail.

## 6. Validation checks

Before accepting the record into the case file, confirm that:

1. The identifier matches the label and the register.
2. The location is specific enough for another person to find the item.
3. Every issue has a return.
4. Seal numbers agree across consecutive events.
5. Each event has a time with timezone.
6. The retention rule is written.
7. The current status matches the last event.
8. Backups are listed if digital copies exist.

A matching hash supports integrity of the data after hashing. It does not prove authenticity or correct collection. It does not show where the item is. The storage record carries that claim.

## 7. Common mistakes

| Mistake | Effect | Fix |
|---|---|---|
| Writing only the current location | History is lost | Add an event per move |
| Leaving an issue unclosed | Open custody period | Add a return event |
| Ignoring a seal change | Container history unclear | Record and explain it |
| Using a vague access group | Unauthorized people may enter | Name the roles |
| Omitting the retention rule | Disposal decisions lack authority | State the rule |

## 8. Related templates

- [[Evidence-Intake-Form-Template]] for the acceptance that starts this record.
- [[Chain-of-Custody-Log-Template]] for the sequence of custody events.
- [[Evidence-Transfer-Form-Template]] for issue and return detail.
- [[Evidence-Return-and-Disposal]] for closing the record.

## Review in practice

A storage record is reviewed by walking the path an item took. Start at acceptance and read each event in order. Check that every issue is followed by a return. Check that the seal number is the same across a custody period unless a note explains a change. Check that the current status matches the last event.

The physical review is separate. Go to the stated shelf or repository path and find the item. A record that cannot be matched to a location is weak. If the item is elsewhere, write a movement event with the old and new locations. Do not overwrite the earlier entry.

Digital storage needs the same discipline. Open the repository path and confirm that the file exists. Compute its hash and compare it with the baseline reference. A match supports integrity of the file. It does not prove that the path recorded weeks ago was accurate.

Long-term retention needs periodic review. Media degrade and systems change. A review at fixed intervals catches problems early. Record each review as an event. A matching hash supports integrity at that moment; it does not prove authenticity or correct collection.

## Quick reference

| Event | Entry to add |
|---|---|
| Acceptance | Accepted with location and seal |
| Issue | Issued with receiving role |
| Return | Returned with seal check |
| Move within storage | Moved with old and new location |
| Periodic check | Verified with hash reference |

The current status should match the last event. A record that says stored but ends with an issue is incomplete. A matching hash supports integrity of the digital file. It does not show where the physical item is.

## Field practice

In a training exercise, accept a fictional item into storage, issue it, return it, and move it to a second shelf. Write one event block for each step. Ask a second person to state the current location using only the record. If they cannot, make the location field more specific.

Repeat the exercise with a digital item in a repository folder. Record the path and the hash baseline. Compute the hash at the end and compare it with the baseline. Write the result as a verified event. A matching value supports integrity of the file. It does not prove authenticity or correct collection. It does not show that the physical location entry was accurate.

## References

- [ISO/IEC 27037:2012: Guidelines for identification, collection, acquisition and preservation of digital evidence](https://www.iso.org/standard/44381.html) — ISO/IEC. 2012. Accessed 2026-11-27.
- [NIST SP 800-88 Rev. 1: Guidelines for Media Sanitization](https://csrc.nist.gov/pubs/sp/800/88/r1/final) — NIST. September 2014. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [NIST FIPS 180-4: Secure Hash Standard](https://csrc.nist.gov/pubs/fips/180-4/final) — NIST. August 2015. Accessed 2026-11-27.
- [NIST SP 800-86: Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
