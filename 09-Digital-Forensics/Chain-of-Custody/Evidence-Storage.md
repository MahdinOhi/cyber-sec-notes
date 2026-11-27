---
title: Evidence Storage
aliases:
  - Evidence Storage Records
  - Secure Evidence Storage
tags:
  - digital-forensics
  - chain-of-custody
  - storage
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Evidence Storage

> [!info]+ Key idea
>
> Evidence storage keeps an item safe, located, and accounted for between hands. A storage record states where the item is, who controls the area, and when it was placed, accessed, and removed.

## 1. Fundamentals: what storage means in custody

Storage is the state in which an item is held when no examiner is actively using it. It is not passive. A stored item still has a custodian, a location, and a record. Storage begins when the item is accepted and ends when it is issued, transferred, returned to an owner, or disposed of.

The goals of storage are simple. Keep the item physically safe. Keep it in the stated location. Prevent unrecorded access. Preserve the seal and the hash baseline. Make the item findable when a reviewer asks for it. Each goal has a matching record.

A beginner example: a sealed evidence bag is placed on shelf A in a locked room. The storage record states identifier `EX2026-EV-0021`, shelf A, bag `SEAL-0021`, time `2026-11-27T11:00:00Z`, and the name of the custodian who accepted it. The room log shows who entered. When an analyst signs the bag out, the record gains an issue time and the analyst's role label. When the bag returns, a return time and seal check are added. The item is never "just on a shelf"; it is always in a documented state.

### Storage for physical and digital items

Physical items need space, containers, and environmental control. Digital copies need a secure file system, access control, and backup. Both need records. A forensic image stored on a server is still evidence. It needs an identifier, a location, a hash, and an access log. See [[Evidence-Access-Control]].

Original evidence and working copies should be stored separately. The original is preserved with minimal handling. Working copies live in an analysis area where they may be opened by analysts. Mixing them invites accidental modification of the original. See [[Digital-Evidence-Integrity-CoC]].

## 2. Technical internals: storage records and environments

A storage record contains the fields below. Each field supports a review question.

| Field | Review question it answers |
|---|---|
| Evidence identifier | Which item is this? |
| Storage location | Where is it now? |
| Container or seal number | Is the container the one recorded at collection? |
| Acceptance time | When did storage begin? |
| Accepting custodian | Who took responsibility? |
| Environmental notes | Were conditions suitable? |
| Access restrictions | Who is allowed to enter or retrieve? |
| Issue and return entries | Has the item left storage, and did it come back? |
| Hash reference | Which baseline value applies? |
| Status | Is the item stored, issued, or disposed? |

### Storage states

An item moves through a small set of states. The diagram below shows them and the transitions that require records.

```mermaid
stateDiagram-v2
  [*] --> Accepted: Intake and seal check
  Accepted --> Stored: Place in location
  Stored --> Issued: Sign out to analyst
  Issued --> Stored: Sign in with seal check
  Stored --> Transferred: Ship to another site
  Stored --> Returned: Release to owner
  Stored --> Disposed: Authorized destruction
  Returned --> [*]
  Disposed --> [*]
```

The diagram shows that Stored is the centre. Most paths return to it. A reviewer expects every Issued state to be followed by a Stored entry. If an item remains Issued in the record for weeks, the reviewer asks where it is.

### Physical environment

A storage area should be locked and access-controlled. Only named custodians should enter without escorted permission. A log records entries, or an electronic system records badge events. Temperature and humidity should stay within a range suitable for the media. Magnetic media and optical discs tolerate different conditions from flash storage. Water, dust, and direct sunlight should be avoided.

Containers matter. Use sealed bags or boxes that show opening. Record the container identifier and link it to the item identifier. Do not store two unlabelled items in one container. If a container holds several items, list them all in the container record.

### Digital storage

Digital evidence requires a different environment. Use a directory structure based on case and item identifier. Set file permissions so that only the custodian and designated analysts can read the original image. Store the hash manifest outside the evidence directory. Keep at least one separate copy of the manifest in the case file. Backups must be protected with the same access rules; a backup with weak permissions defeats the control.

Write-once media (storage that cannot be rewritten) is useful for long-term retention of images and records. It does not remove the need for access logs. A person can still read or copy the data, and reading should be recorded.

### Retention

Retention means how long an item is kept. The period depends on local rules, case type, and legal holds (an instruction to preserve material for a pending matter). The storage record should state the retention date or the rule that sets it. Dispose of an item only with authorization and a final record. See [[Evidence-Return-and-Disposal]].

## 3. Forensic analysis: reading storage records

A storage record is an observation about location and control. It shows that a custodian accepted an item at a stated time and placed it in a stated location. It does not prove that no one entered the room or opened the container unless entry logs and seal checks support that statement.

Interpretation should combine records. If the room log shows no entry between acceptance and issue, and the seal was intact at issue, the reviewer may interpret that the item was not accessed in that interval. If the hash of the stored image still matches the baseline, the reviewer may interpret that the bits were unchanged. Each statement needs its own source. A seal says nothing about digital bits; a hash says nothing about who entered the room.

A matching hash supports integrity after hashing. It does not prove authenticity or correct collection. A correctly stored image of the wrong drive remains the wrong drive. Storage protects what it receives; it cannot validate the collection step.

Alternative explanations belong in the analysis. A missing return entry may mean a form was lost or the item was never returned. A changed seal number may mean a replacement seal after an inspection or an unrecorded opening. An access log with no matching storage entry may mean a person entered the room for another reason. The reviewer should seek the badge log, the container log, and the case file before concluding.

### Worked scenario: an item with no return entry

A reviewer checks a case file six months after collection. The storage card for `EX2026-EV-0021` shows acceptance on shelf A and an issue to an analyst on 2026-11-28. There is no return entry. The case report states that the drive was examined and returned to storage.

The reviewer treats the report as a claim, not as proof. The reviewer checks the sign-out book and finds a return time written on a separate page. The reviewer checks the seal log and finds that seal `SEAL-0021` was recorded as intact on that date. The reviewer writes a note that links these sources to the storage card and states that the storage card was not updated at the time.

The chain is now explained but not perfect. The reviewer can say that supporting records indicate a return on the stated date. The reviewer cannot say that the storage card recorded it contemporaneously. The note must be clear about this difference. A later reader should see both the gap and the evidence used to address it.

The scenario shows why storage records should be updated at the moment of action. A correct entry made later is still a late entry. It is better than silence, but it requires explanation.

## 4. Practical implementation: querying storage records

A small SQLite (a lightweight relational database built into Python) table can hold storage entries. The example below creates the table, inserts fictional entries, and selects items that are still issued.

Objective: find items whose status is `Issued` and that have no return entry.

Dependencies: Python 3 with the standard library module `sqlite3`. No installation is needed.

```python
import sqlite3

SCHEMA = """
CREATE TABLE IF NOT EXISTS storage_records (
    evidence_id TEXT PRIMARY KEY,
    location TEXT NOT NULL,
    seal_number TEXT,
    accepted_utc TEXT NOT NULL,
    custodian TEXT NOT NULL,
    status TEXT NOT NULL,
    return_utc TEXT
);
"""

def open_db(path="storage.db"):
    connection = sqlite3.connect(path)
    connection.execute(SCHEMA)
    connection.commit()
    return connection

def add_record(connection, record):
    connection.execute(
        "INSERT OR REPLACE INTO storage_records "
        "(evidence_id, location, seal_number, accepted_utc, "
        "custodian, status, return_utc) VALUES (?, ?, ?, ?, ?, ?, ?)",
        (record["evidence_id"], record["location"], record["seal_number"],
         record["accepted_utc"], record["custodian"], record["status"],
         record.get("return_utc")),
    )
    connection.commit()

def issued_items(connection):
    cursor = connection.execute(
        "SELECT evidence_id, location, custodian FROM storage_records "
        "WHERE status = ? ORDER BY evidence_id", ("Issued",)
    )
    return cursor.fetchall()

if __name__ == "__main__":
    db = open_db()
    add_record(db, {"evidence_id": "EX2026-EV-0021",
                    "location": "Shelf A", "seal_number": "SEAL-0021",
                    "accepted_utc": "2026-11-27T11:00:00Z",
                    "custodian": "Storage custodian (fictional role)",
                    "status": "Stored"})
    add_record(db, {"evidence_id": "EX2026-EV-0022",
                    "location": "Analysis room", "seal_number": "SEAL-0022",
                    "accepted_utc": "2026-11-27T12:00:00Z",
                    "custodian": "Analyst 1 (fictional role)",
                    "status": "Issued"})
    for item in issued_items(db):
        print("Open issue:", item)
    db.close()
```

Code structure: `SCHEMA` declares one row per item with a primary key on the identifier. `open_db` creates the database if needed. `add_record` uses parameter placeholders rather than string concatenation, which avoids errors with unusual text. `issued_items` selects only rows with status `Issued`. The main block inserts two fictional records and prints open issues.

Execution: save as `storage_query.py` and run `python storage_query.py`. Expected output is one line beginning `Open issue:` followed by a tuple for `EX2026-EV-0022`. Interpretation: that item needs attention because it has no return recorded in this table.

Error handling: `INSERT OR REPLACE` will overwrite an existing row for the same identifier. In a real register that is unsafe because it can destroy history; use append-only event tables instead. Limitation: the script does not validate times or check seal numbers against another source. It is a demonstration. Validation status: NOT_TESTED.

Evidence integrity implication: a query reads records. It should run on a copy of a production register. The register itself must keep an audit trail of inserts and changes.

## 5. Advanced practice: storage at scale

Large laboratories store thousands of images. Manual shelf cards cannot track them. Systems use barcodes, controlled cabinets, and databases that enforce issue and return entries. Each movement writes an audit event. The system also records who changed a storage record, so a silent edit is visible.

Long-term retention adds media concerns. Magnetic and optical media may degrade. Flash storage may lose charge over long periods. A retention plan includes periodic integrity checks: recompute hashes and compare them with the baseline. A change triggers an investigation. Record each check as an access event.

Encryption at rest protects stored evidence if media is lost. It also creates key management duties. The key must be available for authorized examination and protected from unauthorized use. The chain does not change; the storage record should state that the item is encrypted and that the key is held separately.

Cross-site storage needs a clear custodian at each location. A central register can show the current site. Transfers between sites use shipping records. See [[Evidence-Transportation]].

Research topics include write-once storage for records and automated environmental monitoring. These improve preservation but do not replace the storage record. The core rule stays: state where the item is and who controls it.

## Environmental and media considerations

Storage conditions affect the media that hold evidence. A record of those conditions helps a reviewer decide whether degradation is plausible.

1. Magnetic media are sensitive to strong magnetic fields and moisture. Keep them away from motors, transformers, and damp rooms.
2. Optical discs are sensitive to scratches and direct sunlight. Store them in cases and handle them by the edge.
3. Flash storage can lose data over long periods if it is unpowered. A periodic integrity check is more useful than an assumption of permanence.
4. Paper records need a dry, stable environment. Water damage can destroy the only copy of a signature.
5. Containers should resist tampering and show it when opened. Record the seal identifier with the storage entry.
6. Environmental monitoring equipment should have its own log. A temperature record is evidence about the room, not about the item's contents.

When media degrade, the examiner may observe read errors. That observation is not proof of tampering. Alternative explanations include manufacturing defects, age, and improper handling before collection. The report should state what was observed and what remains uncertain.

### Historical and professional context

Evidence rooms originally relied on locks, shelf cards, and a property clerk. Digital evidence added secure file systems and controlled repositories. ISO/IEC 27037 includes preservation in its guidance. NIST SP 800-53 describes access control and audit logging that support a controlled storage area. NIST SP 800-88 Rev. 1 addresses sanitization when an item reaches final disposition. These publications are guidance rather than a single universal form. The local procedure decides the exact record layout.

## Auditing a storage area

A storage audit tests whether the records and the physical state agree. It is a routine activity, not an accusation. A well-run laboratory audits storage on a fixed schedule and records the result.

The audit begins with the register. The auditor selects a sample of items and checks each location entry against the shelf or container. An item that cannot be found is a finding. The auditor records the identifier, the expected location, the time, and the fact that the item was not located. The auditor does not guess what happened. A later search may show that the item was in another room with a wrong location entry. That correction is recorded separately.

The audit then checks seals. A seal number that differs from the record needs an explanation. A seal that appears cut or replaced is observed and photographed. The auditor writes the observation, not a conclusion about who acted. Alternative explanations include an authorized inspection and an unrecorded access.

The audit also checks the digital side. The auditor computes hashes of stored images and compares them with the baseline values. A match supports integrity of the stored data at that moment. A mismatch starts an investigation. The mismatch may come from a wrong baseline entry, a different file, or a real change. The auditor records all three possibilities and gathers the tool log before deciding.

Finally, the audit checks outstanding issues. An item with status `Issued` and no return entry is flagged. The auditor looks for a return time in the sign-out book or the access system. If one is found, a note links it to the storage record. If not, the gap remains in the report.

## Preserving records about storage

Storage records are themselves evidence. They should be stored separately from the items they describe. Paper cards go into a case file with controlled access. Electronic records go into a system that logs every change. A record that can be edited without a trace is a weak record.

Retention of storage records should outlast retention of many items. When an item is returned or destroyed, someone may later ask where it was and who held it. The storage record is the answer. Dispose of storage records only under an authorized schedule. See [[Evidence-Return-and-Disposal]].

Backups of storage records need the same protection as the originals. A backup with public read access undermines the access control on the live system. Encrypt backups if they leave the controlled area and record where the keys are held. A reviewer should be able to locate a historical storage entry years later without relying on one person's memory.

## Storage review checklist

A monthly review keeps storage records honest. Pick a sample of items and check each location, seal, status, and hash baseline. Write the result. A sample that passes supports that the records are maintained. A sample that fails starts a question.

The checklist should include items that are marked issued. An issued item with no return entry is the most common finding. Check the sign-out book and the access system for a return time. If one exists, write a note linking it to the storage record. If not, record the gap.

Check environmental logs if the room has monitoring. A temperature excursion may explain media errors. It does not explain a missing item. Keep the two questions separate.

Finally, check that records are backed up and that the backups are protected. A backup with weak permissions undermines the controls on the live register. Record where backups are held and who can read them.

## Common misconceptions

| Misconception | Correction |
|---|---|
| Storage is passive | A stored item still has a custodian and a record. |
| A locked room removes the need for access logs | Access still needs to be recorded. |
| A hash proves the seal was intact | A hash covers bits; a seal observation covers the container. |
| Backups need no access control | Backups carry the same evidence and need the same control. |
| Retention can be decided informally | Use local rules and legal holds, and record the basis. |

## Summary

Accept items into a defined storage state with a record of location, seal, time, and custodian. Keep originals separate from working copies. Control physical and digital access. Update issue and return entries at the moment of action. A matching hash supports integrity after hashing; it does not prove authenticity or correct collection. Review storage records against access logs and seal records, and describe gaps honestly.

## References

- [ISO/IEC 27037:2012: Guidelines for identification, collection, acquisition and preservation of digital evidence](https://www.iso.org/standard/44381.html) — ISO/IEC. 2012. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5: Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/r5/final) — NIST. September 2020. Accessed 2026-11-27.
- [NIST SP 800-88 Rev. 1: Guidelines for Media Sanitization](https://csrc.nist.gov/pubs/sp/800/88/r1/final) — NIST. September 2014. Accessed 2026-11-27.
- [NIST FIPS 180-4: Secure Hash Standard](https://csrc.nist.gov/pubs/fips/180-4/final) — NIST. August 2015. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [Python documentation: sqlite3 — DB-API 2.0 interface for SQLite databases](https://docs.python.org/3/library/sqlite3.html) — Python Software Foundation. Accessed 2026-11-27.
- [NIST SP 800-92: Guide to Computer Security Log Management](https://csrc.nist.gov/pubs/sp/800/92/final) — NIST. September 2006. Accessed 2026-11-27.
