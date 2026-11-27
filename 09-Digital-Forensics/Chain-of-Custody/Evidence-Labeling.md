---
title: Evidence Labeling
aliases:
  - Evidence Labels
  - Labeling Digital Evidence
tags:
  - digital-forensics
  - chain-of-custody
  - evidence-identification
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Evidence Labeling

> [!info]+ Key idea
>
> A label places the evidence identifier and key facts on the item or its container so that the record and the object stay linked. Labels must be durable, unambiguous, and matched to the written record at every hand.

## 1. Fundamentals: what labeling means

Labeling is the act of attaching identifying information to an item or its container. The information normally includes the evidence identifier, the case reference, the date, and the collector. A label turns an abstract record into something a person can see and check. Without a label, a reviewer must trust memory or a loose tag to connect a form to an object.

Labels serve four purposes. They identify the item at a glance. They deter casual substitution because the identifier is visible. They support transfer checks, because both parties can read the same code. They preserve context when the item is photographed or stored.

A beginner example: a storage drive is collected. The examiner writes `EX2026-EV-0001` on a label and attaches it to the drive case, not to the connector. The same code appears on the intake form, the hash record, and the storage log. When an analyst signs the drive out, the analyst reads the label and confirms it matches the form. Later, a report references the same code. The label is the visible thread through all the records.

Labeling applies to digital items too. A forensic image is not a physical object, so the label becomes a file name, a metadata field, or an entry in a manifest (a table of items and hashes). The principle is unchanged: the identifier must travel with the data. A reader who opens a file six months later should be able to tell which case item it belongs to without asking anyone. That is the practical test of a good label. It is also the reason labels should be created at the moment of collection rather than added when a report is written.

### Physical and digital labels compared

| Aspect | Physical label | Digital label |
|---|---|---|
| Medium | Adhesive tag, marker, or bag print | File name, metadata, manifest entry |
| Durability | Affected by handling and environment | Affected by copying and renaming |
| Visibility | Seen without tools | Seen with a file manager or tool |
| Risk | Falls off or becomes illegible | Changed by a user or a script |
| Check method | Read and compare with form | Hash and compare with record |

Neither form is sufficient alone. A physical label can fall off. A digital label can be renamed. Good practice uses both: a physical label on the container and a digital identifier inside the records.

## 2. Technical internals: what a label contains and how it is made

A label should contain only information that is stable and safe to expose. The core fields are the evidence identifier, the case reference, the collection date in UTC, and a short description. A serial number may be added if verified. A seal number appears on the seal rather than the label, and the two are linked in the record.

Avoid information that changes. Do not put the current custodian on a permanent label, because custody changes. Do not put an analytical conclusion on a label, because conclusions develop later. Do not put sensitive personal information in training examples. Use role labels and fictional identifiers.

### Label materials and methods

Adhesive labels should use an adhesive suited to the surface and temperature. A label on a cold drive may peel when the drive warms. Ink should be permanent and resistant to water. A marker can smear, so a printed label is preferred when available. The label should not cover a serial number, a vent, or a connector.

Tamper-evident labels (labels that show visible damage when removed) add a check. They are related to seals but are not the same. A tamper-evident label shows that someone tried to open a container. A seal records that a container was closed by a named person at a named time. See [[Evidence-Sealing]] for the seal workflow.

For small items, use a bag or container label rather than a label on the item. For large items, attach the label to a stable part of the object. Photograph the label in place. The photograph becomes part of the record and shows the condition of the label at collection.

### Digital labeling mechanisms

A digital label can be implemented in three ways. First, the file name can contain the identifier, such as `EX2026-EV-0001-IMG.raw`. This is convenient but fragile because renaming is easy. Second, metadata fields in a container format can hold the identifier. Some forensic image formats include case information and examiner notes. Third, a manifest file can map identifiers to file names and hashes. The manifest is the most robust because it is separate from the data and can be hashed itself.

A manifest should record the identifier, the file name, the algorithm, the hash value, the size in bytes, and the time the entry was made. A reviewer uses the manifest to confirm that the labelled file is the one recorded in the case. Because the manifest is separate, it must also be protected. Store it in the case file and compute its own hash.

### The labeling workflow

The diagram below shows where labeling happens in the collection process. Each step produces something that a reviewer can check.

```mermaid
flowchart TD
  A["Identify item"] --> B["Assign evidence identifier"]
  B --> C["Write physical or container label"]
  C --> D["Photograph label and item"]
  D --> E["Write digital identifier in record"]
  E --> F["Compute hash of item or image"]
  F --> G["Add entry to manifest"]
  G --> H["Verify label matches record"]
```

The final step is often skipped. Verification means reading the label and comparing it with the record before sealing or transfer. A label that does not match the form must be corrected before the item moves. Correction should itself be recorded, because a changed label raises a question.

## 3. Forensic analysis: what a label shows and what it does not

A label is an observation. It shows that a code was attached to an item at some time. It does not show who attached it unless the record says so. It does not prove that the item inside a container is the item described. A sealed bag may contain the wrong drive even when the label is correct. The examiner checks the serial number and description during intake to reduce this risk.

Interpretation must be limited. From a photograph of a label, an examiner may interpret that the label was present at collection. The examiner may not conclude that the label was never changed. A label can be replaced. The record of label changes and the tamper-evident features support stronger statements.

Labels do not prove authenticity or correct collection. A perfectly labelled drive taken from the wrong workstation remains the wrong drive. A matching hash supports integrity after hashing; it does not prove that the label was attached to the right item. Source documentation, photographs, and serial checks carry that burden.

Alternative explanations for label problems should be listed. An illegible label may mean wear, water damage, or a marking error. A missing label may mean it fell off or was never applied. A label with a different identifier may mean a mislabelled item or a corrected record that was not reflected on the container. The examiner should inspect the case file and photographs before choosing an explanation.

Reliability improves when labels are checked at each transfer. Both custodians read the label and the form. This is a small step that catches many errors. It also creates a shared memory of the handover.

### Common labeling defects

| Defect | Effect | Detection |
|---|---|---|
| Identifier written incorrectly | Records cannot be linked | Compare with the register |
| Label falls off | Item becomes anonymous | Check during storage review |
| Label covers a serial number | Independent identity check lost | Inspect before labeling |
| Only a file name used | Renaming breaks the link | Check the manifest |
| Conclusion written on label | Bias introduced | Review label content rules |

## 4. Practical implementation: generating label text

The Python example below creates consistent label text from item data. Consistency reduces copying errors. The script prints label text to the screen and writes a text file that can be sent to a printer.

Objective: produce a label with stable fields and no personal data.

Dependencies: Python 3 and the standard library only.

```python
from datetime import datetime, timezone

CASE_CODE = "EX2026"

def make_label_text(evidence_id, description, collector_role):
    stamp = datetime.now(timezone.utc).strftime("%Y-%m-%d %H:%M UTC")
    return "\n".join([
        f"CASE: {CASE_CODE}",
        f"EVIDENCE ID: {evidence_id}",
        f"ITEM: {description}",
        f"COLLECTED: {stamp}",
        f"COLLECTOR: {collector_role}",
    ])

def write_label_file(label_text, evidence_id, folder="labels"):
    import os
    os.makedirs(folder, exist_ok=True)
    path = os.path.join(folder, f"{evidence_id}_label.txt")
    with open(path, "w", encoding="utf-8") as handle:
        handle.write(label_text + "\n")
    return path

if __name__ == "__main__":
    text = make_label_text("EX2026-EV-0001", "Fictional USB drive",
                           "Examiner 1 (fictional)")
    print(text)
    print("Saved to", write_label_file(text, "EX2026-EV-0001"))
```

Code structure: `make_label_text` builds five lines in a fixed order. `strftime` formats the current UTC time as year, month, day, hour, and minute. `write_label_file` creates a folder if needed and writes the text to a file named from the identifier. The main block uses fictional values and prints the result.

Execution: save as `make_label.py` and run `python make_label.py`. Expected output is a five-line label followed by a saved path such as `labels/EX2026-EV-0001_label.txt`. Interpretation: the printed text can be transferred to a printed adhesive label. The saved file becomes part of the case documentation.

Error handling: the script does not validate the identifier. An empty value would produce a useless label. In a real system, validate against the register before printing. Limitations: the label text does not include a barcode or a seal number. A printed label still requires a human check against the form. Validation status: NOT_TESTED.

Evidence integrity implication: the label file is derived output. It should not replace the intake record. Keep it in the case file and protect it from change. Never print a label from an unverified identifier.

## 5. Advanced practice: labeling many items and derived data

Large cases need batch labeling. A register can export label text for hundreds of items. Barcodes or quick response codes (two-dimensional codes that store text) reduce typing errors at transfer. The code should encode the identifier only, not sensitive data. A scanner then fills the transfer form automatically.

Derived data needs its own labeling. An image, a working copy, and an extracted log each receive a sub-identifier. The manifest links each file name to its hash. If a working copy is renamed during analysis, the manifest still points to the original label. The analyst must record the new name if a copy is made for a tool.

Cross-domain evidence adds complexity. A packet capture from `07-Network-Forensics/` or a memory image from `06-Memory-Forensics/` uses the same labeling rules. The identifier belongs to this domain's chain; the content is analysed elsewhere. Do not repeat full explanations from those domains here.

Encrypted evidence limits what a label can say. An examiner may label a device as "encrypted, contents not examined". This is an observation about the examiner's access, not a claim about the data. Write it plainly.

Research topics include durable labels for brittle media and machine-readable labels that survive copying. These improvements help but do not replace the check between label and record. The rule remains: the code on the object must match the code in the record.

## Worked scenario: a label mismatch at transfer

A training exercise creates a deliberate mismatch at a transfer point. A sealed bag carries label `EX2026-EV-0005`. The transfer form presented by the receiving custodian lists `EX2026-EV-0006`. Both records describe a fictional storage drive. The two custodians pause before accepting the handover.

They follow a fixed check. First, they read both codes aloud. Second, they compare the short description on the label with the description on the form. Third, they consult the case register, which shows that `0005` is the drive and `0006` is a phone collected on the same day. Fourth, they inspect the photograph taken at collection. The photograph shows the drive with code `0005`. The evidence supports the conclusion that the form contains a typing error.

The custodians do not simply cross out `0006` and write `0005`. They record the problem in the transfer form. They write the original entry, the corrected entry, the reason, and the time. Both sign the correction. The item moves under the corrected identifier only after the register and photograph agree. A copy of the note goes into the case file.

The scenario shows why labeling and records must be checked together. A label alone could not resolve the conflict, because a label could have been attached wrongly. The form alone could not resolve it, because a form could contain a typo. The register and the photograph provided independent support. The correction remained visible rather than being hidden.

Alternative explanations were considered. The bag might have contained the phone despite the label. The photograph might have been filed in the wrong case. The register might have been updated incorrectly. The custodians checked the physical contents of the bag against the photograph and confirmed the drive. They recorded that the phone remained in its own container with label `0006`.

A reviewer can now trace both items. The mismatch note explains the correction and prevents a later reader from assuming that the identifiers were always consistent. The hash records were not touched. A matching hash for the drive supports integrity after collection; it does not show which label was attached at the moment of collection. The physical check and photograph carry that part of the proof.

### Label storage and archival

Labels and their photographs belong in the case file. Keep a copy of the label text in electronic form so that a faded physical label can be compared with the original. When an item is returned or disposed of, the label record remains. It may be the only surviving link between the item and the case. Store it with the final disposition record and protect it from change.

### Labeling in live acquisition

Live acquisition (collection from a running system) creates a special labeling problem. The data exists in memory and in temporary files that may disappear when power is removed. The examiner cannot attach a physical label to a process or a memory segment. Instead, the identifier is written into the acquisition log before the tool runs. The tool output file then receives a name containing that identifier. A hash is computed immediately after acquisition and recorded against the same identifier.

Timing matters in this setting. Because the source changes while the tool runs, the hash describes the captured output, not a static original. The record should say that the acquisition was live and that the image is a snapshot at the recorded time. A reviewer must not treat a live image as a bit-for-bit copy of a powered-off disk. The label tells the reader which case item the output belongs to; the method note tells the reader how it was captured. Both are needed to avoid overclaiming.

### Labels and privacy

A label is visible to anyone who handles the item. It should not contain personal information that is not necessary for identification. In a training vault, use role labels and fictional identifiers only. In a real case, follow local privacy rules. If a label must contain a reference to a person, keep the reference minimal and record the full detail in the protected case file.

## Common misconceptions

| Misconception | Correction |
|---|---|
| A file name is a label | It can be renamed; use a manifest and an identifier. |
| The label proves the item is genuine | It identifies the item; source checks support genuineness. |
| One label is enough for an image and a working copy | Each form needs a linked identifier. |
| Permanent labels should include the analyst's name | Custody changes; keep the name in the log. |
| A label can be corrected silently | Record the correction so the change is visible. |

### Review questions

1. Why is a file name a weak label for a forensic image?
2. Which fields belong on a permanent label, and which belong only in the log?
3. How does a manifest support labeling of derived files?
4. What should two custodians do when a label and a transfer form disagree?

## Summary

Label the item or container with a stable identifier and a few fixed fields. Photograph the label in place. Use digital labels through a manifest, not only a file name. Check the label against the record at every transfer. A label supports identification; it does not prove authenticity or correct collection. Keep the label record after the item is returned or disposed of, because it may be the only remaining visible link to the original case file.

## References

- [ISO/IEC 27037:2012: Guidelines for identification, collection, acquisition and preservation of digital evidence](https://www.iso.org/standard/44381.html) — ISO/IEC. 2012. Accessed 2026-11-27.
- [NIST SP 800-86: Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [NIST FIPS 180-4: Secure Hash Standard](https://csrc.nist.gov/pubs/fips/180-4/final) — NIST. August 2015. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [NIST SP 800-101 Rev. 1: Guidelines on Mobile Device Forensics](https://csrc.nist.gov/pubs/sp/800/101/r1/final) — NIST. May 2014. Accessed 2026-11-27.
- [Python documentation: datetime — Basic date and time types](https://docs.python.org/3/library/datetime.html) — Python Software Foundation. Accessed 2026-11-27.
- [NIST SP 800-92: Guide to Computer Security Log Management](https://csrc.nist.gov/pubs/sp/800/92/final) — NIST. September 2006. Accessed 2026-11-27.
