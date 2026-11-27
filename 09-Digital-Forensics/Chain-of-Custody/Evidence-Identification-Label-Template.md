---
title: Evidence Identification Label Template
aliases:
  - Identification Label Template
  - Evidence Label Template
tags:
  - digital-forensics
  - chain-of-custody
  - template
type: template
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Evidence Identification Label Template

> [!info]+ Key idea
>
> Use this template to produce the visible label for an item or its container. The label carries a unique identifier and a few stable fields so that the object and its records stay linked at every hand.

## 1. Purpose and when to use it

A label makes the identifier visible. It lets a custodian read the code without opening a form. Use this template at the moment of identification, before the item is sealed or stored. Place the label on a stable part of the container. Do not cover a serial number, a vent, or a connector.

For small items, label the bag or box and place a duplicate inside. For digital items, use the same fields in a manifest entry rather than on a physical surface. See [[Evidence-Labeling]] for the underlying concept.

Keep the label short. A label that tries to hold the whole record becomes unreadable. The identifier, case reference, short description, date, and collector role are enough. Names of later custodians do not belong on a permanent label because custody changes.

## 2. How to use the template

1. Obtain the identifier from the register. Do not invent one.
2. Fill the fields in the order shown.
3. Print or write clearly with permanent ink.
4. Attach the label to the container or item.
5. Photograph the label in place. Store the photograph with the record.
6. Enter the same values in the label record in the case file.
7. Check that the label, the record, and the register agree.

If a label must be corrected, create a new label with a note. Do not obscure the old code. A reader must be able to see the history of the identifier.

## 3. Field guide

| Field | What to write | Limit |
|---|---|---|
| Case reference | Case code from the register | Maximum 20 characters |
| Evidence identifier | Unique item code | Maximum 24 characters |
| Item description | Short words that distinguish the item | One line |
| Collected UTC | Date and time in UTC | ISO 8601 form |
| Collector role | Role label or name | No personal detail in training |
| Container | Bag, box, case, or repository | Short word |
| Seal reference | Seal number if a seal is applied | Leave blank if not applicable |
| Notes | One short line only | Avoid conclusions |

Use UTC for the date and time. A local time without a zone cannot be compared with a time from another site. State the clock source in the record, not on the label.

## 4. Reusable template text

The block below is a plain-text label layout. Copy it and replace the bracketed fields. Print at a size that keeps the identifier legible.

```text
+------------------------------------------+
| CASE: [CASE REFERENCE]                   |
| EVIDENCE ID: [UNIQUE ITEM IDENTIFIER]    |
| ITEM: [SHORT DESCRIPTION]                |
| COLLECTED UTC: [YYYY-MM-DDTHH:MMZ]       |
| COLLECTOR: [ROLE OR NAME]                |
| CONTAINER: [BAG / BOX / CASE / REPO]     |
| SEAL: [NUMBER OR BLANK]                  |
| NOTE: [ONE SHORT LINE OR BLANK]          |
+------------------------------------------+
```

For a digital item, use the same fields as the first lines of a manifest entry:

```text
evidence_id: [UNIQUE ITEM IDENTIFIER]
case_reference: [CASE REFERENCE]
description: [SHORT DESCRIPTION]
collector_role: [ROLE OR NAME]
collected_utc: [YYYY-MM-DDTHH:MMZ]
```

## 5. Clearly marked fictional example

The example below is entirely fictional. Role labels replace names. All identifiers and values are illustrative.

```text
+------------------------------------------+
| CASE: EX2026                             |
| EVIDENCE ID: EX2026-EV-0102              |
| ITEM: Fictional phone, blue case         |
| COLLECTED UTC: 2026-11-27T09:40Z         |
| COLLECTOR: Examiner 1 (fictional)        |
| CONTAINER: BAG                           |
| SEAL: SEAL-0102                          |
| NOTE: Device powered on at collection    |
+------------------------------------------+
```

Digital label entry for the derived image of the same fictional item:

```text
evidence_id: EX2026-EV-0102-IMG
case_reference: EX2026
description: Forensic image of fictional phone
collector_role: Examiner 1 (fictional)
collected_utc: 2026-11-27T10:05Z
```

The sub-identifier `IMG` shows that the image belongs to the parent item. A reviewer can group them by the shared prefix.

## 6. Validation checks

Before applying the label, confirm that:

1. The identifier is unique in the register.
2. The label text matches the intake or collection record.
3. The description does not contain a conclusion.
4. The time is in UTC or includes a timezone offset.
5. The collector field names a role or person, not a vague department.
6. The label does not cover a serial number or a functional part.
7. A photograph will show the identifier clearly.

A matching hash supports integrity of the data after hashing. It does not prove authenticity or correct collection. A label supports identification. It does not prove that the item is genuine.

## 7. Common mistakes

| Mistake | Effect | Fix |
|---|---|---|
| Handwritten code with ambiguous digits | Records split | Print the identifier or check it twice |
| Label covering a serial number | Independent check lost | Move the label |
| Writing the analyst name on the label | Custody changes but label does not | Use a role in the log instead |
| Using only a file name for a digital item | Renaming breaks the link | Use a manifest entry |
| Reusing an identifier | Two items share a history | Assign a fresh code from the register |

## 8. Related templates

- [[Evidence-Intake-Form-Template]] for the form created from this label.
- [[Evidence-Storage-Record-Template]] for the location recorded against the label.
- [[Chain-of-Custody-Log-Template]] for transfers that repeat the identifier.

## Review in practice

Review a label in three ways. First, read it without opening the case file. If you cannot tell which item it belongs to, the label is too vague. Second, compare it with the register entry. The identifier must match exactly. Third, compare it with the photograph taken at collection. The photograph shows what the label looked like before handling.

A label that survives a case is a small but durable record. Keep the label text in electronic form as well. A faded adhesive label can be compared with the stored text. If the item is returned or disposed of, the label record remains in the file.

Practise with two similar items. Give each a distinct identifier and photograph both. Then ask a second person to match photographs to records. If they cannot, improve the label. This test is more useful than a checklist because it measures what a reader can actually do.

A matching hash supports integrity of the data after hashing. It does not prove authenticity or correct collection. The label supports identification of the object, nothing more.

## Quick reference

| Need | Action |
|---|---|
| Name a new item | Get a code from the register |
| Label a derived image | Add a sub-identifier to the parent code |
| Label a small item | Label the container and place a copy inside |
| Label a digital item | Use a manifest entry with the same fields |
| Correct a label | Add a new label and keep the old one visible |

This table is a reminder, not a procedure. The full steps are in section 2. A label that cannot be read at a handover has failed its purpose. Test readability with a second person before the case closes.

## Field practice

In a training exercise, write two labels for the same fictional item. Put one on the container and place one inside. Give them the same identifier. Ask a second person to match the container to the record using only the outside label. Then ask them to open the container and match the inside label. Both matches should succeed.

If either match fails, the label is too vague or the writing is unclear. Revise the template. This test is more useful than reading the label yourself, because you already know what it should say. A reviewer does not.

A matching hash supports integrity of the data after hashing. It does not prove authenticity or correct collection. The label supports identification of the object. Keep these claims separate in the report.

## Final reminder

A label is a link between an object and a record. It is not proof that the object is genuine. Keep the label legible, the identifier unique, and the photograph in the file. When in doubt, write more detail in the record rather than on the label.

## References

- [ISO/IEC 27037:2012: Guidelines for identification, collection, acquisition and preservation of digital evidence](https://www.iso.org/standard/44381.html) — ISO/IEC. 2012. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [NIST SP 800-86: Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [NIST FIPS 180-4: Secure Hash Standard](https://csrc.nist.gov/pubs/fips/180-4/final) — NIST. August 2015. Accessed 2026-11-27.
- [NIST SP 800-92: Guide to Computer Security Log Management](https://csrc.nist.gov/pubs/sp/800/92/final) — NIST. September 2006. Accessed 2026-11-27.
