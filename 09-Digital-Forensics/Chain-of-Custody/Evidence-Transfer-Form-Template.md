---
title: Evidence Transfer Form Template
aliases:
  - Transfer Form Template
  - Custody Handover Form
tags:
  - digital-forensics
  - chain-of-custody
  - template
type: template
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Evidence Transfer Form Template

> [!info]+ Key idea
>
> Use this form for a single handover of an item. It records both custodians, the time, the reason, and the condition at the moment of transfer. The form becomes one link in the chain recorded by [[Chain-of-Custody-Log-Template]].

## 1. Purpose and when to use it

A transfer form documents one change of custodian. Use it whenever an item moves from one responsible party to another, including a storage issue, a return, a shipment, or a logical handover of a digital copy. Use a new form for every handover. A form that covers several hands hides the sequence.

The form is completed before the item moves. Both parties read the identifier and check the seal or file. Both acknowledge the entry. If a condition differs from the previous record, the difference is written here and explained.

For a physical shipment, attach the tracking reference. For a digital copy, name the source path, destination path, and accounts. A hash comparison may support integrity of a digital copy, but it does not replace the custody record. See [[Evidence-Transfer]].

## 2. How to use the template

1. Start a new form from the reusable text.
2. Fill the case reference and item identifier.
3. Name the releasing custodian and the receiving custodian.
4. Record the time in UTC and the clock source.
5. State the reason for the handover.
6. Inspect and record the seal number and condition.
7. For digital items, record paths and accounts.
8. Both parties acknowledge. Add the form number to the custody log.

If a field is wrong after signing, do not erase it. Add a correction block that names the original value and the source of the correction.

## 3. Field guide

| Field | What to write | Common mistake |
|---|---|---|
| Transfer number | Sequential form number | Reusing a number |
| Evidence identifier | Code from the register | Writing a file name |
| From custodian | Role releasing the item | Leaving blank |
| To custodian | Role receiving the item | Naming only one party |
| Time UTC | Handover time with zone | Local time without offset |
| Reason | Issue, return, shipment, analysis | Vague reason |
| Location | Where the handover occurred | Omitting the place |
| Seal number | Number observed at handover | Assuming it is unchanged |
| Seal condition | Observation of the seal | Writing a conclusion |
| Hash reference | Baseline record used | No link to baseline |
| Tracking reference | Carrier or transfer reference | Leaving blank for a shipment |
| Digital paths | Source and destination for a copy | Not naming the account |
| Discrepancy | Any difference from previous entry | Hiding a mismatch |
| Correction | Reference to a correction note | Silent edit |

## 4. Reusable template text

Copy the block below for one handover.

```text
EVIDENCE TRANSFER FORM

Transfer number: [SEQUENTIAL NUMBER]
Case reference: [CASE REFERENCE]
Evidence identifier: [ITEM ID]

From custodian: [ROLE OR NAME]
To custodian: [ROLE OR NAME]
Handover time UTC: [YYYY-MM-DDTHH:MM:SSZ]
Clock source: [LAB CLOCK / SERVER CLOCK / OTHER]
Reason for transfer: [SHORT REASON]
Location of handover: [ROOM OR SYSTEM]

Container type: [BAG / BOX / CASE / DIGITAL COPY]
Seal number observed: [NUMBER / NOT APPLICABLE]
Seal condition observed: [OBSERVATION / NOT APPLICABLE]
Hash record reference: [BASELINE RECORD NUMBER / NOT APPLICABLE]
Tracking reference: [NUMBER / NOT APPLICABLE]
Digital source path: [PATH / NOT APPLICABLE]
Digital destination path: [PATH / NOT APPLICABLE]
Account used: [ACCOUNT / NOT APPLICABLE]

Discrepancy from previous record: [NONE / DESCRIPTION]
Correction note reference: [NONE / NOTE NUMBER]

Releasing custodian acknowledgement: [SIGNATURE OR SYSTEM ID]
Receiving custodian acknowledgement: [SIGNATURE OR SYSTEM ID]
```

## 5. Clearly marked fictional example

The example below is entirely fictional. All identifiers and role labels are illustrative.

```text
EVIDENCE TRANSFER FORM

Transfer number: TRANSFER-0005
Case reference: EX2026
Evidence identifier: EX2026-EV-0104

From custodian: Storage custodian (fictional role)
To custodian: Analyst 1 (fictional role)
Handover time UTC: 2026-11-28T09:10:00Z
Clock source: Laboratory clock synchronized to UTC
Reason for transfer: Examination of verified working copy
Location of handover: Analysis room A

Container type: BAG
Seal number observed: SEAL-0104
Seal condition observed: Intact, number legible
Hash record reference: VERIFY-EX2026-0104
Tracking reference: Not applicable
Digital source path: Not applicable
Digital destination path: Not applicable
Account used: Not applicable

Discrepancy from previous record: NONE
Correction note reference: NONE

Releasing custodian acknowledgement: Storage custodian (fictional role)
Receiving custodian acknowledgement: Analyst 1 (fictional role)
```

Second fictional example for a digital copy:

```text
Transfer number: TRANSFER-0006
Case reference: EX2026
Evidence identifier: EX2026-EV-0104-IMG
From custodian: Analyst 1 (fictional role)
To custodian: Reviewer 1 (fictional role)
Handover time UTC: 2026-11-28T14:30:00Z
Clock source: Repository server clock
Reason for transfer: Peer review of image
Location of handover: Digital repository
Container type: DIGITAL COPY
Seal number observed: Not applicable
Seal condition observed: Not applicable
Hash record reference: VERIFY-EX2026-0104
Digital source path: /repository/case_ex2026/images/
Digital destination path: /repository/case_ex2026/review/
Account used: reviewer-role (fictional)
```

The second example shows that a digital handover still names two custodians. A hash comparison may confirm the copy, but the transfer form shows who held it.

## 6. Validation checks

Before filing the form, confirm that:

1. Both custodians are named and acknowledged.
2. The identifier matches the label and the register.
3. The time includes a timezone or is stated in UTC.
4. The seal condition is an observation.
5. Any discrepancy is described, not hidden.
6. The reference to the custody log entry is recorded.
7. For digital copies, paths and accounts are complete.

A matching hash supports integrity of the data after hashing. It does not prove authenticity or correct collection. It does not prove that the right item was handed over. The two custodians check that at the handover.

## 7. Common mistakes

| Mistake | Effect | Fix |
|---|---|---|
| Completing the form after the move | Details rely on memory | Write before the item moves |
| One signature only | Custody is not jointly acknowledged | Get both |
| Omitting seal condition | Container history is weak | Record what you observed |
| Backdating a missed form | Creates a false contemporaneous record | Mark it as a late entry |
| Forgetting the log entry | Sequence has a gap | Add the entry immediately |

## 8. Related templates

- [[Chain-of-Custody-Log-Template]] for the sequence that includes this handover.
- [[Evidence-Access-Log-Template]] for interactions during the receiving custodian's period.
- [[Evidence-Integrity-Verification-Report-Template]] for the baseline referenced here.
- [[Evidence-Transportation]] for shipment-specific records.

## Review in practice

Review a transfer form while the handover is still fresh in memory. Both parties should read the identifier from the label and from the form. They should check the seal together. A form signed without this check is weaker than one signed after it.

For a digital handover, both parties should confirm the path and the account. A reviewer later cannot see a folder being handed over. The form is the only record of the event. A hash comparison may support integrity of the copy, but it does not show who held it.

Keep the form linked to the custody log. The log gives the sequence; the form gives the detail. A form with no log entry is easy to overlook. A log entry with no form is hard to question.

When a discrepancy is found, record it before signing if possible. If it is found later, add a correction note with a date. Never overwrite the original handover entry. See [[Evidence-Handling-Errors]] for correction practice.

A matching hash supports integrity after hashing. It does not prove authenticity or correct collection. The transfer form shows custody, and custody must be recorded at the moment of handover.

## Quick reference

| Handover type | Extra field to complete |
|---|---|
| Storage issue | Receiving analyst role and reason |
| Storage return | Seal condition on arrival |
| Inter-site shipment | Tracking reference |
| Digital copy | Source path, destination path, account |
| Corrected handover | Correction note reference |

Use one form per handover. A form that covers several hands hides the sequence. Keep the form number in the custody log so a reviewer can find it. A matching hash supports integrity of a digital copy. It does not prove who held it.

## References

- [ISO/IEC 27037:2012: Guidelines for identification, collection, acquisition and preservation of digital evidence](https://www.iso.org/standard/44381.html) — ISO/IEC. 2012. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5: Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/r5/final) — NIST. September 2020. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [NIST FIPS 180-4: Secure Hash Standard](https://csrc.nist.gov/pubs/fips/180-4/final) — NIST. August 2015. Accessed 2026-11-27.
- [NIST SP 800-92: Guide to Computer Security Log Management](https://csrc.nist.gov/pubs/sp/800/92/final) — NIST. September 2006. Accessed 2026-11-27.
