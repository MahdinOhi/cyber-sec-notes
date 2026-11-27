---
title: Evidence Sealing
aliases:
  - Tamper-Evident Seals
  - Seal Records
tags:
  - digital-forensics
  - chain-of-custody
  - sealing
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Evidence Sealing

> [!info]+ Key idea
>
> A seal closes a container and records who closed it, when, and with which numbered seal. A seal shows whether the container was opened; it does not prove the contents are genuine or that the bits inside are unchanged.

## 1. Fundamentals: what sealing means

Sealing is the act of closing a container in a way that shows later opening. The seal is a physical device or mark with a unique number. The number is recorded in the custody record. A reviewer compares the seal number and its appearance at each handover.

Sealing serves two purposes. It deters casual opening because opening will be visible. It documents a boundary: the item was inside a container closed by a named person at a stated time. The second purpose is stronger than the first. Even if a seal is carefully replaced, the record still shows which seal number was expected.

A beginner example: a drive goes into a plastic evidence bag. The examiner writes identifier `EX2026-EV-0025` on the bag and attaches seal `SEAL-0025` across the closure. The collection record states both numbers and the time. At each transfer, the custodian checks that the seal number matches and that the seal appears intact. If examination is needed, the custodian records the seal break, removes the item, and applies a new seal with a new number after the examination. Both seals appear in the record.

### Seal, seal record, and container

These three terms are different. The seal is the physical device. The seal record is the written entry with the number, time, person, and reason. The container is the bag, box, or case that holds the item. A container may be resealed many times. Each seal receives a new number and a new record. The item identifier stays the same.

## 2. Technical internals: seal types and lifecycle

The table below compares common seal types. Availability and local rules decide which type is used.

| Seal type | How it shows opening | Typical use | Limit |
|---|---|---|---|
| Numbered adhesive seal | Tears or shows void text when removed | Evidence bags | Can be peeled by a determined person |
| Tamper-evident tape | Leaves a visible pattern on removal | Boxes and envelopes | Needs a clear photograph of the original pattern |
| Plastic cable seal | Must be cut to open | Large items and pallets | Cutting tools can defeat it |
| Metal seal | Requires tools to remove | High-value items | Adds handling risk |
| Wax or imprint seal | Breaks the imprint | Historical practice | Less common now |

### Lifecycle of a seal

The diagram shows the states of a seal from issue to closure. Each transition needs a record.

```mermaid
stateDiagram-v2
  [*] --> Issued: Take numbered seal from register
  Issued --> Applied: Close container and record time
  Applied --> Intact: Check at each transfer
  Intact --> Broken: Authorized opening for examination
  Broken --> Replaced: Apply new numbered seal
  Replaced --> Intact: Record new number and check
  Intact --> Closed: Final disposition with seal noted
  Closed --> [*]
```

The diagram shows that a broken seal is not a failure by itself. A seal is expected to be broken when an item is examined. The failure is an unrecorded break. The new seal must have a new number, and the record must link old and new.

### Fields in a seal record

A seal record contains the item identifier, the seal number, the container description, the action (applied, checked, broken, replaced), the time with timezone, the person, the reason, and the observed condition. A brief note may add a photograph reference. Signatures or system acknowledgements complete the entry.

Condition must be written as observation. Examples are "intact, number legible" and "seal cut at the lower edge". Avoid writing "tampered with" in a condition field. That is an interpretation requiring support. If tampering is suspected, write the observation and move the interpretation to the analysis with alternative explanations.

### Seal registers

Seals should come from a controlled register. The register records which numbers were issued to whom and when. Gaps in the register are visible. A seal number that appears in a case but not in the register needs explanation. A register can be a bound book or a database. Electronic registers should log changes.

A seal number should be unique and not reused. Reuse makes it impossible to tell which closure a record refers to. When a seal is broken, mark it spent in the register. Do not return it to the pool.

## 3. Forensic analysis: reading seal evidence

A seal observation is an observation about a container. It shows what the custodian saw at a moment. It does not prove that the container was never opened. A person with access to both the container and replacement seals could open and reseal it. Good procedure reduces this risk by controlling seal stock and requiring two people for sensitive handovers.

Interpretation depends on agreement between sources. If the seal number at return matches the number at issue and the seal appears intact, the reviewer may interpret that no recorded opening occurred. If the transfer record also shows a continuous custodian, the interpretation is stronger. If the item was issued for examination, the reviewer expects a break record and a new seal number.

A matching hash supports integrity of the bits inside the container after hashing. It does not prove authenticity or correct collection. A perfectly sealed bag containing the wrong drive remains the wrong drive. The seal protects the chain; it does not validate the collection.

Alternative explanations should be listed for seal problems. A broken seal with no break record may mean an unrecorded opening or a forgotten entry. A different seal number may mean an authorized reseal whose record was misfiled. A torn adhesive seal may mean normal handling or deliberate removal. The reviewer should inspect the container, the photographs, the register, and the transfer log before choosing.

### Worked scenario: a seal broken during examination

An analyst receives a sealed bag with seal `SEAL-0031`. The record states the seal was intact at issue. The analyst opens the bag to remove the drive for imaging. The analyst cuts the seal and writes a break note with the time and reason. After imaging, the drive is returned to the bag and sealed with `SEAL-0044`. The record links the old and new numbers.

A reviewer later sees two seal numbers for one item. The reviewer reads the break note and confirms the sequence. The reviewer checks the register and sees that `SEAL-0044` was issued to the analyst on the stated date. The reviewer concludes that the reseal was documented.

Now consider the variant where the analyst forgot the break note. The reviewer sees `SEAL-0031` at issue and `SEAL-0044` at return with no explanation. The reviewer cannot tell whether the bag was opened once with a missed note or opened several times. The analyst may write a late note describing the event. The reviewer treats it as a late explanation and says so. A hash comparison of the image supports integrity of the data; it does not explain the seal sequence.

The lesson is that resealing must be recorded at the moment. A new seal number without a linked break record looks like an unexplained change.

## 4. Practical implementation: checking seal numbers

The Python example below checks that a seal number follows a simple format and that a reseal entry refers to an earlier number. It uses fictional values.

Objective: catch seal register errors before they become unexplained gaps.

Dependencies: Python 3 and the standard library.

```python
def valid_seal_number(value):
    text = str(value)
    return text.startswith("SEAL-") and text[5:].isdigit() and len(text) == 9

def check_seal_sequence(entries):
    problems = []
    previous = None
    for number, entry in enumerate(entries, start=1):
        seal = entry.get("seal_number", "")
        if not valid_seal_number(seal):
            problems.append(f"entry {number}: bad seal number {seal!r}")
        if entry.get("action") == "Broken" and previous is None:
            problems.append(f"entry {number}: break with no earlier seal")
        if entry.get("action") == "Replaced" and not previous:
            problems.append(f"entry {number}: replacement with no old number")
        previous = seal
    return problems

if __name__ == "__main__":
    sample = [
        {"seal_number": "SEAL-0031", "action": "Applied"},
        {"seal_number": "SEAL-0031", "action": "Broken"},
        {"seal_number": "SEAL-0044", "action": "Replaced"},
    ]
    found = check_seal_sequence(sample)
    print("Seal sequence looks consistent" if not found else "\n".join(found))
```

Code structure: `valid_seal_number` checks a prefix and four digits. `check_seal_sequence` walks entries in order and flags a break without an earlier seal or a replacement without a previous number. The main block supplies a fictional sequence that passes.

Execution: save as `check_seals.py` and run `python check_seals.py`. Expected output is `Seal sequence looks consistent`. Interpretation: the sequence is internally plausible. This is not proof that the physical seal was intact.

Error handling: a missing key produces an empty string and a reported error. Limitation: the script cannot inspect a physical seal or verify a signature. It checks data shape only. Validation status: NOT_TESTED.

Evidence integrity implication: run the check on a copy of the register. Do not let a script rewrite the original seal record. A format check supports documentation quality; it does not prove physical integrity.

## 5. Advanced practice: sealing in complex settings

Large cases use many seals. A controlled register with unique numbers is essential. Barcodes reduce transcription errors. Photographs of each seal at issue and return preserve its appearance. A reviewer can compare the photographs years later.

Sealing digital evidence is a metaphor. An image cannot be sealed physically. Instead, the image is hashed and the hash is recorded. Access controls replace the container. Some teams write a hash to a signed record to make later change visible. This protects the record, not the image. The image is protected by read-only storage and access control.

Cross-site shipments add customs and courier handling. The seal may be inspected by a third party. The record should state who inspected it and what was observed. A replacement seal by a third party needs its own number and record.

Encrypted devices may be sealed while locked. The seal documents the device; it says nothing about the data. The report must keep the limitation. See [[Evidence-Transportation]] and [[Evidence-Storage]].

Research topics include seals with embedded sensors and digital seals for files. These tools add signals but do not replace the record. The core rule is unchanged: record who closed the container, with which number, and when.

## Further depth: common sealing errors

Writers of custody records make the same sealing mistakes repeatedly. The first is applying a seal before recording the item identifier. The number then belongs to an unnamed container. Apply the label first, then the seal, and record both together.

The second is using a seal from an uncontrolled supply. If anyone can take a numbered seal, the register cannot show who used it. Keep seal stock with the custodian and issue numbers in sequence.

The third is failing to photograph the seal. A written description of "intact" is weak if a dispute arises. A photograph taken at issue gives a reader a baseline. Take a second photograph at return if condition matters.

The fourth is resealing without a new number. Reusing the old seal or writing the old number on a new seal breaks the link between record and object. Always issue a fresh number and link it to the old one.

The fifth is treating a broken seal as proof of tampering. A break may be authorized. The record must state the reason. If no reason was recorded, write that the reason is unknown rather than inventing one.

## Seal control in practice

A seal is useful only if its supply is controlled. Keep numbered seals with the custodian. Issue them in sequence and record each issue. When a seal is applied, link its number to the item identifier in the case record. When it is broken, mark it spent in the register. A number that appears in two cases is a serious error.

Seal numbers should be legible in a photograph. Write the number on the container as well as on the seal when the design allows it. If the seal itself tears when removed, the photograph preserves the number that was present at issue. A reviewer can compare the two.

Avoid storing seal stock where any analyst can take it. If seals are freely available, a person with access to a container could open it and apply a new seal. The register would still show a number, but the chain would be weaker. Controlled stock and two-person checks for sensitive items reduce this risk.

Physical handling can damage a seal without opening the container. A torn adhesive seal may result from a rough transit. The record should describe what was observed. The interpretation of that observation belongs in the analysis with alternative explanations. Do not write a conclusion in the condition field.

## Worked case: a seal stock discrepancy

A reviewer audits a seal register and finds that number `SEAL-0060` is recorded as issued to a case, but the case file shows `SEAL-0061`. Both numbers appear elsewhere in the register. The reviewer does not assume misconduct.

First, the reviewer checks the physical bag. The seal on the bag reads `SEAL-0061`. The photograph at collection shows the same number. The reviewer concludes that the case file is consistent with the object. The register entry for `SEAL-0060` is the problem.

Second, the reviewer asks the custodian about the entry. The custodian recalls writing the wrong number when issuing the seal. The register has a correction note written later. The reviewer checks the note's date and confirms it was written before the audit.

Third, the reviewer records the finding. The case chain is supported by the bag, the photograph, and the case record. The register had a transcription error that was corrected. The reviewer states this plainly and does not claim that the seal was replaced. A hash of the contained image supports integrity of the data. It does not resolve the seal number discrepancy; the physical sources did.

## Review checklist for seal records

Use these questions when you review a seal entry.

1. Is the seal number unique? A number used in two cases breaks the link between record and object.
2. Does the register show the issue? A seal that appears in a case but not in the register needs explanation.
3. Is the item identifier linked? The seal number should appear with the item identifier in the same record.
4. Was the seal photographed? A photograph at issue gives a reviewer a baseline for comparison.
5. Is condition written as observation? Write "intact" or "cut at lower edge". Leave conclusions for analysis.
6. Is every break recorded? An authorized opening should have a break note with time and reason.
7. Does a reseal use a new number? Reusing the old number breaks the sequence. Link old and new numbers in the record.
8. Are stock controls in place? Seals should not be freely available to anyone who handles evidence.
9. Are third-party inspections documented? A customs or agency inspection may break a seal. Preserve any notice.
10. Is the seal record kept after disposition? It may be the only surviving link to the container.

## Working with photographs

A photograph of a seal should show the number and the closure in one frame. If the number is small, take a second close-up. Record which photograph belongs to which seal number. Keep the original photograph unchanged and store a copy with the case file.

Photographs are observations. They show what the camera captured at that moment. They do not prove that the seal was never replaced before the photograph. A reviewer combines the photograph with the register and the transfer record.

If a seal condition is disputed, compare the issue photograph with the return photograph. Look for the number, the pattern on tamper-evident tape, and any damage. Describe what is visible. Do not claim intent. Alternative explanations include rough handling and authorized inspection.

A hash of the image file can support integrity of the photograph. It says nothing about the physical seal. Keep the two claims separate in the report.

## Review questions

1. Why does a reseal require a new seal number?
2. What is the difference between a seal and a seal record?
3. How should condition be written in a seal record?
4. What should a receiver do when a seal number differs from dispatch?
5. Why does a photograph of a seal support review but not prove authenticity?

A photograph shows what the camera captured. It supports a comparison with a later photograph. It does not prove that the seal was never replaced before the image was taken.

## Common misconceptions

| Misconception | Correction |
|---|---|
| A broken seal proves tampering | It shows opening; an authorized examination also breaks seals. |
| A seal proves the contents are genuine | It documents the container; source checks establish the contents. |
| A hash is a digital seal | A hash supports integrity; it does not control access or prove authenticity. |
| Seal numbers can be reused | Every closure needs a fresh, unique number. |
| Condition may be written as a conclusion | Write observations and keep interpretation separate. |

## Summary

Close containers with numbered seals and record the number, time, person, and reason. Record every break and reseal with a new number. Check seals at each handover. A seal shows whether a container was opened; a matching hash supports integrity of bits. Neither proves authenticity or correct collection. Describe uncertainty and preserve photographs of seal condition.

## References

- [ISO/IEC 27037:2012: Guidelines for identification, collection, acquisition and preservation of digital evidence](https://www.iso.org/standard/44381.html) — ISO/IEC. 2012. Accessed 2026-11-27.
- [NIST SP 800-86: Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [NIST FIPS 180-4: Secure Hash Standard](https://csrc.nist.gov/pubs/fips/180-4/final) — NIST. August 2015. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5: Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/r5/final) — NIST. September 2020. Accessed 2026-11-27.
- [Python documentation: str — String methods](https://docs.python.org/3/library/stdtypes.html#string-methods) — Python Software Foundation. Accessed 2026-11-27.
