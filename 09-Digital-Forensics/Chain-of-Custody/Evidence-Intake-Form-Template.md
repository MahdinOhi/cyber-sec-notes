---
title: Evidence Intake Form Template
aliases:
  - Intake Form Template
  - Evidence Receipt Template
tags:
  - digital-forensics
  - chain-of-custody
  - template
type: template
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Evidence Intake Form Template

> [!info]+ Key idea
>
> Use this form when an item first enters controlled storage. It records what the custodian received, from whom, in what condition, and under which identifier. Copy the reusable text, replace each bracketed field, and keep the completed form with the case file.

## 1. Purpose and when to use it

An intake form records the moment an item moves from the collector to the storage custodian. It is different from the collection record. The collection record describes acquisition at the source; the intake form confirms receipt in storage. Both are needed because they document different hands.

Use this form when an item arrives in the evidence room or digital repository. Use a separate form for each item. If several items arrive in one container, create one form per item and list the container on each. Do not use this form for a later examination issue; use [[Chain-of-Custody-Log-Template]] for that.

The form creates a check. The custodian compares the label, the form, and the register. If they disagree, the handover stops until the difference is explained. This check prevents most mixed-item errors.

## 2. How to use the template

1. Copy the reusable text into a new document named with the case reference and item identifier.
2. Fill every bracketed field. If a field does not apply, write "not applicable" with a short reason.
3. Read the identifier on the label and compare it with the register.
4. Inspect the container and seal. Record the seal number and its observed condition.
5. Record the time in UTC, or include the timezone offset. State the clock source.
6. Both parties sign or acknowledge. Keep the original in the case file.

Write observations in condition fields. "Case scratched at lower left" is an observation. "Suspicious device" is an interpretation. Keep interpretations out of the intake form.

## 3. Field guide

| Field | What to write | Common mistake |
|---|---|---|
| Case reference | The case code from the register | Using a short name instead of the code |
| Evidence identifier | The assigned item code | Copying a filename |
| Item description | Make, model, colour, capacity, visible features | Writing a conclusion |
| Category | Storage, mobile, document, data set, other | Leaving blank |
| Container and seal | Container type and seal number | Omitting the seal number |
| Received from | Collector role or named person | Writing only a department |
| Received by | Custodian role | Leaving blank |
| Receipt time | UTC time with clock source | Local time without a zone |
| Source location | Place the item came from | Guessing a location |
| Condition observed | Visible state and power state | Writing a suspicion |
| Hash algorithm and value | Algorithm and baseline from collection | Copying a placeholder |
| Verification status | Whether the hash was checked | Assuming it was checked |
| Storage location | Shelf, room, or repository path | Writing "somewhere safe" |
| Discrepancies | Any difference found at intake | Hiding a mismatch |

## 4. Reusable template text

Copy the block below. Replace each bracketed field. Do not leave the brackets in the completed form.

```text
EVIDENCE INTAKE FORM

Case reference: [CASE REFERENCE]
Evidence identifier: [ITEM ID]
Form number: [SEQUENTIAL FORM NUMBER]

Item description: [MAKE, MODEL, COLOUR, CAPACITY, VISIBLE FEATURES]
Category: [STORAGE / MOBILE / DOCUMENT / DATA SET / OTHER]
Container type: [BAG / BOX / CASE / DIGITAL REPOSITORY]
Seal number: [NUMBER OR NOT APPLICABLE]
Seal condition observed: [OBSERVATION]

Received from: [COLLECTOR ROLE OR NAME]
Received by: [CUSTODIAN ROLE OR NAME]
Receipt time UTC: [YYYY-MM-DDTHH:MM:SSZ]
Clock source: [LAB CLOCK / SERVER CLOCK / OTHER]
Source location: [PLACE OR SYSTEM]

Condition observed: [VISIBLE STATE, POWER STATE, DAMAGE]
Photographs taken: [YES / NO / REFERENCE]
Hash algorithm: [ALGORITHM NAME]
Hash value from collection record: [VALUE]
Verification status: [MATCHED / NOT CHECKED / MISMATCH - SEE NOTE]
Storage location: [SHELF, ROOM, OR REPOSITORY PATH]

Discrepancies at intake: [NONE / DESCRIPTION]
Correction note reference: [NONE / NOTE NUMBER]

Collector acknowledgement: [SIGNATURE OR SYSTEM ACKNOWLEDGEMENT]
Custodian acknowledgement: [SIGNATURE OR SYSTEM ACKNOWLEDGEMENT]
```

## 5. Clearly marked fictional example

The example below is entirely fictional. Names are role labels. The hash value is an illustrative placeholder, not a real hash. No real person or organization appears.

```text
EVIDENCE INTAKE FORM

Case reference: EX2026
Evidence identifier: EX2026-EV-0101
Form number: INTAKE-0007

Item description: Fictional 1 TB storage drive, grey case, no visible label
Category: STORAGE
Container type: BAG
Seal number: SEAL-0101
Seal condition observed: Intact, number legible

Received from: Examiner 1 (fictional role)
Received by: Storage custodian (fictional role)
Receipt time UTC: 2026-11-27T11:20:00Z
Clock source: Laboratory clock synchronized to UTC
Source location: Training lab bench 2

Condition observed: Case scratched at lower left, device powered off
Photographs taken: YES, reference PHOTO-EX2026-0101-A
Hash algorithm: SHA-256
Hash value from collection record: ILLUSTRATIVE-SHA256-PLACEHOLDER-0101
Verification status: NOT CHECKED
Storage location: Shelf A, cabinet 1

Discrepancies at intake: NONE
Correction note reference: NONE

Collector acknowledgement: Acknowledged by Examiner 1 (fictional role)
Custodian acknowledgement: Acknowledged by Storage custodian (fictional role)
```

The example shows a form with no discrepancy. In training, also practise a form with a mismatch: write the original entry, describe the difference, and point to a correction note. Never silently change the identifier or the hash.

## 6. Validation checks

Before filing the form, confirm that:

1. The identifier matches the label, the register, and the collection record.
2. Every field has a value or a reason for being empty.
3. The time includes a timezone or is stated in UTC.
4. The condition field contains observations only.
5. The hash value is a real value copied from the collection record, not a placeholder.
6. Both acknowledgements are present.
7. The storage location is specific enough for another person to find the item.

A matching hash supports integrity after collection. It does not prove authenticity or correct collection. The intake form does not change that rule. It documents receipt.

## 7. Common mistakes

| Mistake | Effect | Fix |
|---|---|---|
| Filling the form at the end of the day | Details are lost | Write at the handover |
| Using a placeholder hash | Verification has no baseline | Copy the real value from the record |
| Writing "sealed and fine" | Condition is not observable | Describe what you saw |
| Omitting the seal number | Container history is unclear | Record the number |
| Accepting a mismatched identifier | Records split into two chains | Stop and resolve before accepting |

## 8. Related templates

- [[Evidence-Identification-Label-Template]] for the code on the item.
- [[Chain-of-Custody-Log-Template]] for later transfers.
- [[Evidence-Storage-Record-Template]] for the storage entry created from this form.
- [[Evidence-Integrity-Verification-Report-Template]] for checking the baseline recorded here.

## Review in practice

An intake form is reviewed twice. The custodian reviews it at the moment of acceptance. A second reviewer checks it before the case file closes. The first review catches obvious errors. The second review catches omissions that only become visible later.

During the second review, compare the form with the collection record. The source location, the collector role, the condition, and the hash value should agree. If they differ, write a note. Do not change the form. A difference between two records is a fact that a reviewer should see.

Practise the review with fictional forms in a training folder. Create one form with a missing seal number and one with a placeholder hash. Find both. This exercise builds the habit of reading each field rather than scanning for a signature.

A matching hash supports integrity of the data after collection. It does not prove authenticity or correct collection. The intake form supports the handover claim. It does not replace the collection record.

## Quick reference

| Situation | Field to check first |
|---|---|
| Item arrives in storage | Evidence identifier on label |
| Seal looks different | Seal number and condition |
| Time is local | Timezone or UTC conversion |
| Hash field is blank | Verification status |
| Two forms for one item | Register entry |

Keep this table beside the form when you fill it. It reminds the custodian of the fields that most often cause later questions. A form that passes these checks is not guaranteed accurate. It is at least readable.

## References

- [ISO/IEC 27037:2012: Guidelines for identification, collection, acquisition and preservation of digital evidence](https://www.iso.org/standard/44381.html) — ISO/IEC. 2012. Accessed 2026-11-27.
- [NIST SP 800-86: Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [NIST FIPS 180-4: Secure Hash Standard](https://csrc.nist.gov/pubs/fips/180-4/final) — NIST. August 2015. Accessed 2026-11-27.
- [NIST SP 800-101 Rev. 1: Guidelines on Mobile Device Forensics](https://csrc.nist.gov/pubs/sp/800/101/r1/final) — NIST. May 2014. Accessed 2026-11-27.
- [NIST SP 800-92: Guide to Computer Security Log Management](https://csrc.nist.gov/pubs/sp/800/92/final) — NIST. September 2006. Accessed 2026-11-27.
