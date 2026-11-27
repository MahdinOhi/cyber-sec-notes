---
title: Evidence Transfer
aliases:
  - Evidence Transfer Records
  - Custody Handover
tags:
  - digital-forensics
  - chain-of-custody
  - transfer
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Evidence Transfer

> [!info]+ Key idea
>
> A transfer moves custody of an item from one custodian to another and creates a signed record of the handover. Continuous custody depends on every transfer being recorded at the moment it happens by both parties.

## 1. Fundamentals: what transfer means

Transfer is the act of handing control of an item from one custodian to another. The custodian is the person or system responsible for the item at that moment. A transfer may be physical, such as moving a sealed drive from storage to an analyst. It may be logical, such as granting access to a forensic image stored on a server. Both need records.

The transfer record is the link between two custody periods. It names the item, the releasing custodian, the receiving custodian, the time, the reason, and the condition of the item or seal at the handover. Both parties acknowledge the record. Acknowledgement means they confirm that the item and the record agree.

A beginner example: an analyst needs to examine a stored drive. The storage custodian reads out identifier `EX2026-EV-0015`, checks the seal number, and shows the bag to the analyst. The analyst checks the identifier against the form. Both write the date and time, the reason "examination", and the seal condition "intact". Both sign. The analyst now holds the item. When the examination ends, a second transfer returns the item to storage. The two transfers bracket the examination period.

Transfers matter because custody gaps are where evidence becomes doubtful. If an item is unaccounted for between two records, a reviewer cannot tell who held it. A gap does not prove alteration. It removes the documentation that would show no alteration occurred.

### Types of transfer

| Type | Description | Record requirement |
|---|---|---|
| Physical handover | Item moves from person to person | Both parties sign, time and condition recorded |
| Storage issue | Item leaves storage for examination | Sign-out entry with expected return |
| Storage return | Item returns after examination | Sign-in entry with seal check |
| Inter-site shipment | Item sent through a courier | Shipping and receipt records |
| Logical access | Access granted to a digital copy | Access log entry with account and time |
| Ownership return | Item returned to its owner | Final disposition record |

## 2. Technical internals: the transfer record and its checks

A transfer record contains fixed fields. The table below lists them and the reason for each.

| Field | Purpose |
|---|---|
| Evidence identifier | Links the transfer to the correct item |
| Case reference | Groups the transfer with the case |
| Releasing custodian | Names the party giving up control |
| Receiving custodian | Names the party taking control |
| Date and time with timezone | Orders the handover in the chain |
| Reason | Explains why custody moved |
| Location | States where the handover happened |
| Condition or seal status | Shows whether the item appeared unchanged |
| Hash reference | Points to the baseline integrity value |
| Method of verification | States how identity was checked |
| Signatures or acknowledgements | Shows both parties agreed |
| Notes | Records any exception or correction |

### The handover procedure

A sound handover follows a fixed order. The releasing custodian presents the item and its label. The receiving custodian reads the identifier. Both compare it with the register and the transfer form. The seal or container is inspected and its number recorded. If a hash is relevant to the handover, the stored image hash is compared with the baseline. Both parties then sign and state the time. Only after those steps does the item move.

Physical handover and logical access differ in one respect. In a physical handover, both parties can see the item. In logical access, the receiving party may only receive a file or an account permission. The log must then name the exact file or system path and the account. A hash of the file can be compared at both ends if the system allows it.

### Sequence of a custody period

The diagram below shows a complete custody period from storage issue to return. Each message corresponds to a record.

```mermaid
sequenceDiagram
  participant S as Storage custodian
  participant A as Analyst
  S->>A: Issue item with identifier and seal number
  A->>S: Acknowledge receipt and condition
  Note over A: Examine verified working copy
  A->>S: Return item with seal check
  S->>A: Acknowledge return and log time
```

The sequence shows that examination happens between two transfers. The note uses two participants, as required by the diagram grammar. A reviewer reads this sequence and expects three records: issue, access during examination, and return. Missing any one of them weakens the chain. See [[Evidence-Access-Control]] for the access record itself.

### Time and overlap

Times must be ordered. A return cannot precede its issue. Overlapping assignments, where two records claim the same item at the same time, are a warning sign. They may be a typing error or a real custody conflict. The record should be corrected with an explanatory note, not silently rewritten. Use UTC or include a timezone offset. State the clock source when the clock matters.

## 3. Forensic analysis: what a transfer record shows

A transfer record is an observation about a documented handover. It shows that two named parties stated that an item moved at a stated time. It does not prove that no one else touched the item between the two signed moments. It does not prove that the item was not opened and re-sealed by a person who also had access to the forms.

Interpretation is limited to what the records and other sources support. If the seal number in the return record matches the issue record and the seal is described as intact, the reviewer may interpret that no recorded opening occurred. If the hash of the stored image still matches the baseline, the reviewer may interpret that the bits were unchanged after collection. These are separate statements. A seal observation concerns the container; a hash comparison concerns the data.

A matching hash supports integrity after hashing. It does not prove authenticity or correct collection. A drive transferred perfectly from storage to analyst is still the wrong drive if collection was wrong. The transfer record cannot repair that earlier error.

Alternative explanations should be written when a transfer looks irregular. A signed return with no issue could mean a lost issue form or an item that was never formally issued. A seal number change could mean a replacement seal after an inspection, or an unrecorded opening. A time that precedes the issue could mean a clock error. The reviewer should seek the tool log, the sign-out book, and the storage camera record if available, then state which explanation is supported.

### Worked scenario: an unrecorded handover

An analyst needs a second opinion on a drive. The analyst hands the sealed bag to a colleague in the same room and asks for a quick check. No transfer form is written. The colleague examines the bag label, returns it ten minutes later, and the analyst continues work. Neither person thinks the step needs recording.

A month later, a reviewer reads the chain. The issue record shows the drive with the analyst. The return record shows the drive back in storage. The access log shows activity during the examination. Nothing in the records mentions the colleague. The reviewer cannot tell whether the colleague held the item or what was done during those ten minutes.

The analyst is asked to explain. The honest answer is that a handover happened without a record. The analyst writes a note describing the event, the date, the colleague's role label, and the reason. The note states that no transfer form was created at the time. This does not recreate a contemporaneous record. It adds a late explanation, and the reviewer treats it as such.

The correct practice would have been a short transfer record for ten minutes of custody. The lesson is that custody follows possession, not importance. A brief handover still transfers control. The rule is simple: if the item changes hands, write it down at that moment.

## 4. Practical implementation: generating a transfer record

The Python example below builds a transfer record from field values, appends it to a CSV log, and prints a summary. It uses only fictional role labels.

Objective: create a consistent transfer entry and append it to a log without overwriting earlier entries.

Dependencies: Python 3 and the standard library. No installation is needed.

```python
import csv
import os
from datetime import datetime, timezone

FIELDS = ["evidence_id", "case_reference", "from_custodian",
          "to_custodian", "time_utc", "reason", "location",
          "seal_number", "seal_condition", "notes"]

def make_transfer(evidence_id, case_reference, from_role, to_role,
                  reason, location, seal_number, seal_condition,
                  notes=""):
    return {
        "evidence_id": evidence_id,
        "case_reference": case_reference,
        "from_custodian": from_role,
        "to_custodian": to_role,
        "time_utc": datetime.now(timezone.utc).isoformat(),
        "reason": reason,
        "location": location,
        "seal_number": seal_number,
        "seal_condition": seal_condition,
        "notes": notes,
    }

def append_transfer(record, path="transfer_log.csv"):
    exists = os.path.isfile(path)
    with open(path, "a", newline="", encoding="utf-8") as handle:
        writer = csv.DictWriter(handle, fieldnames=FIELDS)
        if not exists:
            writer.writeheader()
        writer.writerow(record)
    return path

if __name__ == "__main__":
    entry = make_transfer(
        "EX2026-EV-0015", "EX2026",
        "Storage custodian (fictional role)",
        "Analyst 1 (fictional role)",
        "Examination", "Lab room A", "SEAL-0015", "Intact",
    )
    append_transfer(entry)
    print("Logged", entry["evidence_id"], entry["time_utc"])
```

Code structure: `FIELDS` fixes the column order so that every row has the same shape. `make_transfer` fills the fields and records the current UTC time with an explicit offset. `append_transfer` opens the log in append mode, writes a header only if the file did not exist, and adds one row. The main block uses fictional roles and prints the identifier and time.

Execution: save as `make_transfer.py` and run `python make_transfer.py`. Expected output is a line such as `Logged EX2026-EV-0015 2026-11-27T14:02:00+00:00`. Interpretation: a new row now exists in `transfer_log.csv`. The row is the transfer record; keep it in the case file.

Error handling: append mode protects earlier rows from being overwritten by a later run. A permission error stops the script. Limitation: the script does not capture real signatures and does not verify the seal. It records what the operator types. It also assumes one log file for all items; a large case needs a register that enforces uniqueness. Validation status: NOT_TESTED.

Evidence integrity implication: a transfer record is a document, not a hash check. Generate it at the moment of handover. Do not backdate entries. If a correction is needed, append a new note that refers to the original entry.

## 5. Advanced practice: transfers in complex environments

Inter-site transfers add shipping records and receipt confirmations. The package should be tracked, and the tracking number belongs in the record. The receiving site checks the seal on arrival and records its condition. A courier is not a custodian in the forensic sense unless the courier has control of the item; if the courier does, that control must be recorded.

Logical transfers are common in modern labs. An image may be copied to an analysis server without moving any physical object. The transfer record then names the source path, the destination path, and the account used. A hash of the destination file confirms that the copy is complete. The hash supports integrity of the copy; it does not prove that the right source was selected.

Cloud evidence challenges the idea of a handover. Data may remain with a provider while the investigator receives an export. The record names the export, not the underlying account. The provider's own logs are separate evidence and need their own identifiers.

Automated systems generate transfer records when a user checks an item in or out. This reduces missed entries but creates a dependency on the system's audit trail. The system's records must be protected from the people they monitor. See [[Evidence-Management-Systems]] and [[Digital-Evidence-Audit-Trails]].

Research topics include tamper-evident digital transfer logs and the use of time stamps from a trusted source. These improve confidence in the record's timing. They do not remove the need for both parties to check the item at the handover.

## Special transfer situations

Some transfers need extra fields. Recognizing them prevents a simple form from hiding an important fact.

1. Transfer through a third party. If a courier or another agency holds the item, record that party as custodian and state the authority for the handover. The receiving site records receipt and seal condition.
2. Partial transfer. If only a copy moves, the record must name the copy and its identifier. The original stays in its existing state and location.
3. Emergency transfer. If an item must move quickly, write the essential fields at the moment and complete the remaining fields as soon as possible with a note explaining the delay.
4. Transfer of encrypted items. Record that the item is encrypted and that keys moved separately. Do not write key material in the transfer record.
5. Transfer during examination. If an item leaves the analyst temporarily, write a short handover entry. Custody follows possession, not the length of time.
6. Corrected transfer. If a field was wrong, append a correction that names the original entry. Never erase the original value.

Each situation keeps the same core rule: name the item, both custodians, the time, the reason, and the condition.

### Historical and professional context

Signed handover records come from physical evidence rooms where a property clerk logged each release and return. Digital labs kept the practice and added logical access records when images moved onto servers. ISO/IEC 27037 treats preservation as a continuing activity, which includes controlled handovers. NIST SP 800-53 includes access control and audit logging as security controls that support this work. SWGDE guidance emphasises that the examiner must be able to justify each step. None of these sources removes the need for a local procedure; they explain why the procedure exists.

## Transfer discipline in practice

A transfer record is easy to write badly and hard to repair. The following habits keep it useful.

Write the entry before the item moves, not after. Both parties should see the same field values at the same moment. If the entry is written after the handover, one party may rely on memory and the other may disagree. A signature then confirms a document that was not checked at the time.

Read the identifier aloud. This sounds trivial, but it catches transposed digits and similar codes. The receiving custodian should read the label and then read the form. If the two differ, stop the transfer. Resolve the difference with the register and any collection photograph. A transfer made under an uncertain identifier creates two problems instead of one.

Record the condition of the seal or container. A seal that is described as intact at issue and intact at return supports the statement that the container was not opened in between. A seal whose number changed needs an explanation. The explanation may be a replacement seal after an authorized inspection. It may also be an unrecorded opening. The record should state what was observed, not which explanation the custodian prefers.

Keep issue and return entries together. A reviewer should be able to find both from one item identifier. Systems that store issue records in one table and return records in another make review harder but not impossible. The register should link them.

## Reviewing a transfer chain

A reviewer reads a transfer chain with three questions. First, is every handover represented? Second, are the times ordered and complete? Third, do the condition notes agree across consecutive entries?

To answer the first question, the reviewer lists every custodian named in the case and asks when each held the item. A period with no custodian is a gap. A period with two custodians is an overlap. Both need an explanation. The explanation may be a missing form or a genuine error. The reviewer does not decide that misconduct occurred; the reviewer states what the records show.

To answer the second question, the reviewer places the entries on a line in time order. A return that appears before its issue is impossible and indicates a typing error or a clock problem. A time without a timezone cannot be placed reliably against another time. The reviewer notes this limitation.

To answer the third question, the reviewer compares seal numbers and condition notes from one entry to the next. A change demands support. The support may be an inspection note, a photograph, or a second custodian's statement. If no support exists, the reviewer writes that the reason for the change is unknown.

A hash comparison is a separate check. It tells the reviewer whether the stored image changed between two points. It does not tell the reviewer who held the item. The transfer chain and the hash record answer different questions, and a report should keep them separate. A perfect hash match cannot compensate for a missing transfer entry, and a complete transfer chain cannot prove that the bits are unchanged.

## Common misconceptions

| Misconception | Correction |
|---|---|
| Short handovers need no record | Any change of control needs a transfer entry. |
| A hash check replaces a transfer record | A hash covers bits; the record shows who held the item. |
| The courier can sign as custodian without a record | Control must be named and recorded. |
| Backdating a missed entry fixes the gap | Add a late note that states when it was written. |
| Logical copies need no transfer | Name the file, path, and account for digital handovers. |

## Summary

Record every handover at the moment it happens. Name both custodians, the time with timezone, the reason, the location, and the seal condition. Use UTC and keep times ordered. Correct errors with notes. A matching hash supports integrity after collection; it does not prove authenticity or correct collection. A transfer record shows custody, and custody must never be assumed.

## References

- [ISO/IEC 27037:2012: Guidelines for identification, collection, acquisition and preservation of digital evidence](https://www.iso.org/standard/44381.html) — ISO/IEC. 2012. Accessed 2026-11-27.
- [NIST SP 800-86: Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5: Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/r5/final) — NIST. September 2020. Accessed 2026-11-27.
- [NIST FIPS 180-4: Secure Hash Standard](https://csrc.nist.gov/pubs/fips/180-4/final) — NIST. August 2015. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [Python documentation: csv — CSV File Reading and Writing](https://docs.python.org/3/library/csv.html) — Python Software Foundation. Accessed 2026-11-27.
- [Python documentation: datetime — Basic date and time types](https://docs.python.org/3/library/datetime.html) — Python Software Foundation. Accessed 2026-11-27.
- [RFC 3161: Time-Stamp Protocol](https://www.rfc-editor.org/rfc/rfc3161) — Internet Engineering Task Force. August 2001. Accessed 2026-11-27.
