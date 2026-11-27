---
title: Evidence Management Systems
aliases:
  - Evidence Management System
  - Custody Register Systems
tags:
  - digital-forensics
  - chain-of-custody
  - systems
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Evidence Management Systems

> [!info]+ Key idea
>
> An evidence management system is a database application that assigns identifiers, enforces workflow rules, controls access, and writes an audit trail. It can strengthen a chain of custody, but only if its own records are protected and its rules are followed.

## 1. Fundamentals: what the system does

An evidence management system (often shortened to EMS or LEMS, a laboratory evidence management system) records items and their history in one place. It replaces paper cards and spreadsheets with a controlled register. Its main jobs are identifier assignment, field validation, workflow control, access control, and audit logging.

The system does not replace the examiner. It records what people enter. If a collector enters a wrong source, the system may still accept it. A system that enforces required fields can catch missing data, but it cannot check truth. The examiner remains responsible for accurate observations.

A beginner example: a collector opens a case in the system and adds an item. The system assigns `EX2026-EV-0090` automatically. It requires a description, source, collector, time, and hash before saving. When the item is issued, the system requires a receiving custodian and records the time. The return entry closes the issue. A reviewer later searches by identifier and sees the whole history.

### Benefits and risks

| Benefit | How it is achieved | Risk |
|---|---|---|
| Unique identifiers | Central sequence | Identifier reuse after a database restore |
| Required fields | Validation rules | Users enter placeholders to pass validation |
| Workflow control | Allowed state transitions | Rules do not match real practice |
| Audit trail | Automatic event logging | Logs can be edited by administrators |
| Search | Indexed records | Wrong identifier breaks the search |

## 2. Technical internals: architecture and workflow

A typical system has a data store, an application layer, an interface, and an audit store. The data store holds items and events. The application layer enforces rules. The interface is used by collectors, custodians, analysts, and reviewers. The audit store records changes and is protected from ordinary users.

The diagram shows the layers and the flow of an event. Each layer has a distinct job.

```mermaid
flowchart TD
  A["User action in interface"] --> B["Application validates fields"]
  B --> C["Data store writes item event"]
  C --> D["Audit store writes change record"]
  D --> E["Notification to custodian"]
  B --> F{"Validation passes"}
  F -->|No| G["Reject and show reason"]
```

The audit store is written after the data store. A failure between the two writes can leave an event without an audit record. Systems handle this with transactions (a group of operations treated as one unit). A reviewer should know whether the system uses them.

### State transitions

An item moves through states such as `Collected`, `Stored`, `Issued`, `Examined`, `Returned`, `Transferred`, and `Disposed`. The system should allow only sensible transitions. A disposed item should not be issued. An issued item should not be marked stored without a return entry. These rules prevent many custody failures.

Required fields depend on the transition. An issue entry needs a receiving custodian and time. A return entry needs a seal check. A disposition needs an authority reference. The system should refuse to save if a field is missing.

### Roles

Roles mirror the custody roles described in [[Evidence-Access-Control]]. A collector creates items. A custodian manages storage and transfers. An analyst reads working copies and writes examination records. A reviewer reads everything but changes nothing. An administrator manages the system but should not edit audit records.

## 3. Forensic analysis: trusting the system

A system record is an observation about what the system stored. It shows that a user action produced an entry at a time. It does not prove that the physical item matched the entry. A wrong source typed at collection remains in the system unless someone checks it.

Interpretation uses the audit trail. If the register shows an issue, the audit trail shows the user and time, and the access log shows a file read, the reviewer may interpret that the analyst accessed the item. If a hash comparison also matches, the reviewer may interpret that the data was unchanged. Each claim has a source.

A matching hash supports integrity of the data. It does not prove authenticity or correct collection. It also does not prove that the system rules were followed. The audit trail covers that question.

Alternative explanations should be listed. A missing audit record may mean a failed write or a deleted entry. A state that appears impossible may mean a rule change. A user who appears in two places at once may mean a shared account. The reviewer should check configuration history and account records.

### Worked scenario: an impossible transition

A reviewer sees that item `EX2026-EV-0095` changed from `Disposed` back to `Stored`. The rule set should not allow that transition. The reviewer checks the audit trail and finds an administrator edit made during a database migration.

The administrator kept a note. The migration restored an older copy of one table, which reintroduced the item. The administrator corrected the state and recorded the event. The reviewer writes a note that describes the migration, the accidental restoration, and the correction. The item's disposition certificate is checked again and remains valid.

The conclusion is limited to the records. The reviewer states that the system showed an impossible transition caused by a migration and that the physical item had already been disposed of. A hash of the stored image supports integrity of the data in the case file. It does not explain the database event.

The lesson is that system records need their own audit trail. A register that can be silently restored is a weak register.

## 4. Practical implementation: validating state transitions

The Python example below defines a small state machine and rejects invalid transitions. It shows how a system enforces workflow rules.

Objective: prevent impossible custody states in a training register.

Dependencies: Python 3 and the standard library.

```python
ALLOWED = {
    "Collected": {"Stored"},
    "Stored": {"Issued", "Transferred", "Returned", "Disposed"},
    "Issued": {"Stored"},
    "Transferred": {"Stored"},
    "Returned": set(),
    "Disposed": set(),
}

class CustodyError(Exception):
    pass

def transition(current, next_state):
    if current not in ALLOWED:
        raise CustodyError(f"unknown state: {current}")
    if next_state not in ALLOWED[current]:
        raise CustodyError(f"invalid transition: {current} to {next_state}")
    return next_state

if __name__ == "__main__":
    state = "Collected"
    for target in ("Stored", "Issued", "Stored", "Disposed"):
        state = transition(state, target)
        print("Now:", state)
```

Code structure: `ALLOWED` maps each state to the states that may follow it. `transition` checks both states and raises `CustodyError` on an invalid move. The main block walks a valid sequence and prints each new state.

Execution: save as `state_check.py` and run `python state_check.py`. Expected output is four lines ending with `Now: Disposed`. Interpretation: the sequence is valid under the defined rules. Changing `Disposed` back to `Stored` would raise an error.

Error handling: the custom exception makes failures explicit. Limitation: the script does not persist state or record an audit event. A real system must do both. Validation status: NOT_TESTED.

Evidence integrity implication: workflow validation protects records from impossible states. It does not prove that the physical item is in the stated state. A hash comparison and a physical check are separate controls.

## 5. Advanced practice: systems at scale

Large laboratories integrate the register with badge systems, tool logs, and storage cabinets. An issue event can unlock a cabinet. A return event can lock it. Automation reduces missed entries but creates dependencies. Each integration should have its own audit events.

Cloud systems may be hosted outside the laboratory. The provider's own logs become part of the evidence. Export them on a schedule and hash the exports. Record the provider's retention settings.

Data migration is a risk, as the worked scenario showed. Before a migration, export the register and hash the export. After migration, compare record counts and sample entries. Write a migration report. A migration without a report leaves a gap in the audit trail.

Research topics include distributed ledgers for custody records and cryptographic audit trails. These may improve tamper evidence. They do not replace the named custodian. See [[Digital-Evidence-Audit-Trails]] and [[Chain-of-Custody-Documentation]].

## Further depth: evaluating a system

Ask four questions before you trust a system's output. First, can every event be traced to an actor and a time? Second, can records be changed without an audit entry? Third, does the system enforce the actual procedure? Fourth, can records be exported in a readable format?

If the answer to any question is no, record the limitation. A system that cannot export plain text may become unreadable in the future. A system that allows silent edits produces weak evidence. A system whose rules do not match practice will be bypassed by users.

Test the system with a fictional case. Create an item, issue it, return it, and close it. Read the audit trail and confirm that each step appears. Try an invalid transition and confirm that it is rejected. Record the test result in the lab documentation.

Finally, keep paper or exported copies of critical records. A system failure should not destroy the chain. Store the copies with the same access control as the live system. A matching hash between an export and the source record supports that the export is complete. It does not prove authenticity or correct collection.

## System evaluation in detail

A reviewer should test a system before relying on its records. The following checks are practical in a training environment with fictional data.

1. Identifier uniqueness. Create two items and confirm that the system does not allow the same code. Try to reuse a code after a restore and see what happens.
2. Required fields. Attempt to save an item without a source. Confirm that the system rejects it and explains why.
3. State rules. Try an invalid transition such as issuing a disposed item. Confirm rejection.
4. Audit coverage. Read the audit trail after each test action. Confirm that the actor, time, and object appear.
5. Edit protection. Attempt to change an audit entry with an analyst account. Confirm denial.
6. Export. Export a case record to a plain text or CSV format and confirm that it can be read without the application.
7. Time source. Record the clock source used by the system and compare it with the laboratory clock.
8. Role mapping. List the people assigned to each role and confirm that the list matches the case team.
9. Backup. Confirm that backups exist and that they carry the same access restrictions as the live system.
10. Migration history. Look for a migration report. A migration without a report is a gap in the audit trail.

## Worked scenario: a register with silent edits

A reviewer examines a storage record and sees that the location changed from shelf A to shelf B. The audit trail has no edit event for the change. The system appears to allow silent edits.

The reviewer checks the system configuration and finds that a maintenance script updated the table directly during a routine cleanup. The script wrote to the data table but not to the audit store. The administrator provides the script log.

The reviewer writes a note. The note states that the location changed, that no audit event was generated, and that the script log supplies the reason. The report treats the location field as weak evidence for that period. A hash of the stored image supports integrity of the data. It does not show where the physical item was.

The corrective action is to route all changes through the application layer and to add a test that compares data events with audit events. The change date is recorded. See [[Digital-Evidence-Audit-Trails]] for the audit side and [[Evidence-Storage]] for location records.

## Additional worked examples

Example one concerns a field that accepted a placeholder. The system required a hash value but did not check its format. An examiner typed `pending`. The record saved. Months later, a reviewer treated the field as a hash. The examiner wrote a note with the real value from the tool log. The system rule was changed to reject values that do not match the expected length. The change date was recorded.

Example two concerns a restored backup. A database restore brought back an older version of one table. Item statuses reverted. The administrator detected the problem by comparing record counts with a daily report. A migration note recorded the event. The reviewer wrote that statuses were unreliable for that period. Hash baselines were unaffected because they were stored in a separate table.

Example three concerns an integration with a badge system. The system automatically wrote a custody event when a badge opened the storage room. A reviewer compared these events with the manual log. One badge event had no manual entry. The custodian had entered the room to check environmental readings, not to handle evidence. The reviewer recorded that the badge event was unrelated to custody. The automated event remained in the log with the explanation.

Example four concerns an export used as evidence. The system exported a case record to CSV. A reviewer hashed the export and compared it with a hash recorded at export time. The match supported integrity of the export. It did not prove that the underlying database was correct. The audit trail and the original records carried that claim.

Example five concerns a role change. An analyst was promoted to custodian. The system granted new permissions but did not revoke the old ones for two days. A reviewer noticed that the account held two roles at once. The administrator supplied the change log. The reviewer stated that the overlap was brief and documented. No conclusion about evidence handling was drawn from it.

Each example shows that a system produces records that need interpretation. Automation reduces clerical error but introduces configuration risk. A matching hash supports integrity of exported data. It does not prove that the system enforced its rules. See [[Evidence-Management-Systems]] within this domain and [[Digital-Evidence-Audit-Trails]] for the audit side.

## Review questions

1. Name four jobs of an evidence management system.
2. Why does required-field validation not guarantee a truthful record?
3. What should happen after a database migration?
4. Why must audit records be protected from administrators?
5. How would you test whether a system enforces its workflow rules?

A good answer to the fifth question describes a fictional test: create an item, attempt an invalid transition, confirm rejection, and read the audit trail. Record the test result with a date.

## The limits of automation

A system can enforce fields, states, and access rules. It cannot verify that the collector looked at the right source. It cannot confirm that a seal was intact unless someone enters that observation. It cannot decide whether a timestamp is meaningful. These tasks remain human.

Automation also changes the kinds of failure that appear. A wrong rule can reject valid work. A failed write can leave an event without an audit record. A restore can revert statuses. Each of these has appeared in practice. A reviewer should ask what the system did, not assume that it did what the procedure says.

A matching hash supports integrity of exported data. It does not prove that the system enforced its rules. The audit trail and configuration records carry that claim. See [[Digital-Evidence-Audit-Trails]].

## Final note on the human role

A system is a tool for recording custody. It does not perform the custody. People still collect, seal, check, and transfer items. The system records what they enter. A clean screen is not proof of a clean process. Read the audit trail and the source records before you trust a status.

A matching hash supports integrity of exported data. It does not prove authenticity or correct collection. It does not prove that the system rules matched the real procedure. Keep the test results and migration reports in the case file so a reviewer can judge the system as well as the item. A register is only as trustworthy as the written rules, the people, and the audit trail behind it.

## Common misconceptions

| Misconception | Correction |
|---|---|
| A system guarantees accurate records | It records what users enter. |
| Audit logs can be edited by administrators | They must be protected from all powerful roles. |
| Workflow rules remove custody failures | Rules help, but bypasses and migrations occur. |
| A hash proves the system was correct | It covers data, not procedure. |
| Cloud hosting removes local duties | Provider logs and exports need their own records. |

## Review questions

1. Name four jobs of an evidence management system.
2. Why does required-field validation not guarantee truth?
3. What should happen after a database migration?
4. Why must administrators not edit audit records?
5. How would you test whether a system enforces procedure?

## Summary

Use a system to assign identifiers, enforce fields and states, control access, and write audit events. Protect its audit trail and export records in readable form. Test the system and record migrations. A matching hash supports integrity of data; it does not prove authenticity or correct collection. The system supports the chain but does not replace the examiner's checks.

## References

- [NIST SP 800-53 Rev. 5: Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/r5/final) — NIST. September 2020. Accessed 2026-11-27.
- [ISO/IEC 27037:2012: Guidelines for identification, collection, acquisition and preservation of digital evidence](https://www.iso.org/standard/44381.html) — ISO/IEC. 2012. Accessed 2026-11-27.
- [NIST SP 800-92: Guide to Computer Security Log Management](https://csrc.nist.gov/pubs/sp/800/92/final) — NIST. September 2006. Accessed 2026-11-27.
- [NIST SP 800-86: Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [Python documentation: exceptions — Built-in exceptions](https://docs.python.org/3/library/exceptions.html) — Python Software Foundation. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
