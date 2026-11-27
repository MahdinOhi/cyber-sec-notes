---
title: Evidence Identification in Chain of Custody
aliases:
  - Evidence Identification CoC
  - Evidence ID Assignment
tags:
  - digital-forensics
  - chain-of-custody
  - evidence-identification
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Evidence Identification in Chain of Custody

> [!info]+ Key idea
>
> Evidence identification gives each item a unique, permanent label and records what the item is, where it came from, and who collected it. Without a reliable identifier, no later record can be linked to the right item.

## 1. Fundamentals: what identification means

Identification is the act of naming an item so that it can be distinguished from every other item in a case. The result is an evidence identifier (a short code assigned to one item) plus a description. Identification happens once, near the start of custody, and the identifier then travels with the item through every record.

A common mistake is to treat a filename as an identifier. A filename is not unique across folders or systems, and it can be changed easily. A serial number is better for hardware, but not every item has one, and two devices can share a model name. For these reasons, examiners assign an identifier rather than relying on a name already present.

Identification serves three basic needs. First, it lets a reviewer connect a transfer record, a hash, and a report to the same item. Second, it prevents two similar items from being confused. Third, it supports a clear inventory (a list of all items in a case).

A beginner example: an examiner collects two identical phones. Both have the same model and similar scratches. The examiner labels one `EX2026-EV-0001` and the other `EX2026-EV-0002`. The record for each phone includes its own IMEI (International Mobile Equipment Identity, a unique device number), the time of collection, and the collector. Later, a hash of a backup from phone `0002` can be tied to that phone alone. Without identifiers, the two sets of records would merge into confusion.

### Terms used in identification

| Term | Meaning |
|---|---|
| Evidence identifier | Code that names one item and no other |
| Case reference | Code that names the investigation |
| Item description | Words that describe the object or data set |
| Source | Place or system from which the item came |
| Provenance | The documented origin and history of an item |
| Inventory | Complete list of items with their identifiers |
| Sub-identifier | Code for a copy or derivative linked to a parent item |

Provenance deserves emphasis. Provenance means the recorded origin of an item and the chain of custody that follows. An identifier supports provenance but does not create it alone. The record must also state where the item came from and who collected it.

## 2. Technical internals: designing identifiers and recording attributes

A good identifier follows rules. It is unique within the case. It is permanent; it does not change when the item moves. It is short enough to write on a label and type into a form. It is unambiguous when read aloud. It does not encode secret information, because labels are visible.

Common patterns include a case code plus a sequence, such as `EX2026-EV-0001`. Another pattern adds a type letter, such as `EX2026-EV-0001-HW` for hardware and `EX2026-EV-0002-DS` for a data set. Sub-identifiers link derivatives: `EX2026-EV-0001-IMG` for a forensic image and `EX2026-EV-0001-WC` for a working copy. The prefix tells a reader that these items belong together.

Identifiers should be generated from one source. If two examiners create their own numbers, duplicates appear. A central register, even a simple spreadsheet with a locked column, avoids this. Systems that generate identifiers at scale use a database sequence or a unique random value. Random values reduce collision risk but are harder to copy by hand.

### Attributes recorded at identification

Identification is more than a code. The record captures attributes that describe the item at the moment of collection. The table below lists the core attributes and the reason for each.

| Attribute | Example | Reason |
|---|---|---|
| Identifier | `EX2026-EV-0001` | Links all later records |
| Case reference | `EX2026` | Groups items in one investigation |
| Category | Hardware, storage, document, data set | Helps sorting and handling rules |
| Description | Fictional phone, 128 GB, blue case | Distinguishes similar objects |
| Serial or unique device number | Fictional value `SN-TRAIN-0001` | Independent check of identity |
| Source location | Lab bench 3 | Establishes provenance |
| Source custodian | Role label, not a real name | Records who released the item |
| Collector | Role label | Assigns responsibility |
| Date and time with timezone | `2026-11-27T09:15:00Z` | Orders events |
| Condition | Visible wear, power state | Separates existing from caused state |
| Acquisition method | Logical, physical, or bitstream | Explains what was captured |
| Tool and version | Training tool v1.0 | Supports repeatability |
| Initial hash value | SHA-256 of the item or image | Supports later integrity check |

Condition deserves care. Write what is observed: "screen cracked", "device powered on", "case scratched". Do not write a conclusion such as "tampered with". An observation is a fact a reader can check. A conclusion is an interpretation that needs support. If an examiner suspects tampering, that statement belongs in the analysis section with alternative explanations.

Source custodian and collector should be recorded as roles when training material is used. Real investigations use names, but no real personal information belongs in this vault. Fictional role labels such as "Examiner 1 (fictional)" keep examples safe.

### Time handling at identification

The recorded time should include a timezone. UTC is a good default because it avoids daylight saving ambiguity. The record should also name the clock source. A time taken from a phone, a time taken from a laptop, and a time taken from a wall clock may differ. Clock drift (a clock running fast or slow) is common. A recorded time is the time shown by the chosen clock. It is not proof of when a person acted. File timestamps inside the item are separate observations about the file system.

## 3. Forensic analysis: what identification supports and what it does not

Identification supports traceability. A reviewer can gather every record that carries the identifier and read them in order. This is an observation about documentation. From it, a reviewer may interpret that the records belong to one item. That interpretation assumes the identifier was written correctly at each step. A typo breaks the link. This is why labels should be checked against records at every transfer.

Identification does not prove that the correct item was selected. Consider an examiner who records a phone's identifier correctly but takes it from the wrong table. The records are consistent, yet provenance is wrong. The examiner must confirm source with a second method, such as a photograph of the scene, a seal number, or a serial number check. A matching hash later cannot repair a wrong source. A matching hash supports integrity after collection; it does not prove authenticity or correct collection.

Identification also does not prove that the description is complete. A device may have hidden damage or an unrecorded accessory. The examiner should write "no other items observed" only if that was checked. Uncertainty should be explicit.

Alternative explanations matter when identification conflicts appear. If two items share an identifier, possibilities include a duplicated label, a typing error in a form, or two items genuinely mixed. The examiner should examine physical labels and the source log to decide. If a serial number does not match the description, possibilities include a wrong record entry or a replaced component. The report should state which explanation is supported and which remains open.

Reliability of identification depends on the discipline of the first record. Later checks cannot fully compensate for a vague description. This is why identification is treated as a distinct step, not as a line in a transfer form.

### Linking items through a case inventory

A case inventory lists every item with its identifier and status. Status values may include collected, stored, issued, examined, returned, and disposed. The inventory gives a reviewer a single view of the case. It also reveals gaps: an item with status "issued" and no return record needs attention. See [[Chain-of-Custody-Documentation]] for the wider document set.

## 4. Practical implementation: generating an inventory

The Python example below builds a case inventory from a list of item dictionaries and writes a CSV file. It also assigns the next identifier in sequence. It is a complete, self-contained script suitable for a training lab.

Objective: assign sequential identifiers and produce an inventory file that can be checked and shared.

Dependencies: Python 3 and the standard library. No installation is needed.

```python
import csv
from datetime import datetime, timezone

CASE_CODE = "EX2026"

def next_identifier(case_code, index):
    return f"{case_code}-EV-{index:04d}"

def build_inventory(items, case_code=CASE_CODE):
    collected_at = datetime.now(timezone.utc).isoformat()
    inventory = []
    for index, item in enumerate(items, start=1):
        inventory.append({
            "evidence_id": next_identifier(case_code, index),
            "case_reference": case_code,
            "category": item["category"],
            "description": item["description"],
            "source": item["source"],
            "collector": item["collector"],
            "collected_utc": collected_at,
            "condition": item.get("condition", "not recorded"),
            "hash_algorithm": item.get("hash_algorithm", "SHA-256"),
            "hash_value": item.get("hash_value", "not recorded"),
            "status": "collected",
        })
    return inventory

def write_inventory(inventory, path):
    fields = ["evidence_id", "case_reference", "category", "description",
              "source", "collector", "collected_utc", "condition",
              "hash_algorithm", "hash_value", "status"]
    with open(path, "w", newline="", encoding="utf-8") as handle:
        writer = csv.DictWriter(handle, fieldnames=fields)
        writer.writeheader()
        writer.writerows(inventory)

if __name__ == "__main__":
    sample_items = [
        {"category": "storage", "description": "Fictional USB drive",
         "source": "Lab bench 3", "collector": "Examiner 1 (fictional)",
         "condition": "Case scratched"},
        {"category": "mobile", "description": "Fictional phone, blue case",
         "source": "Lab bench 4", "collector": "Examiner 1 (fictional)",
         "condition": "Powered on"},
    ]
    rows = build_inventory(sample_items)
    write_inventory(rows, "inventory.csv")
    for row in rows:
        print(row["evidence_id"], row["category"])
```

Code structure: `next_identifier` formats a case code and a four-digit sequence. `build_inventory` adds a UTC collection time once for the batch and fills each item with defaults for missing fields. `write_inventory` declares the column order explicitly so that the file is stable. The main block creates fictional sample items and prints the assigned identifiers.

Execution: save as `make_inventory.py` and run `python make_inventory.py` in a working directory. Expected output is two lines, `EX2026-EV-0001 storage` and `EX2026-EV-0002 mobile`, plus a new `inventory.csv` file. Interpretation: the CSV becomes the first record of the case inventory. Copy it into the case file and protect it from change.

Error handling: a missing key such as `category` raises `KeyError` and stops the script. This is useful because an incomplete item should not receive an identifier. Limitation: the script assumes one collector for the whole batch. If items come from different sources at different times, `collected_utc` must be set per item. The script does not check for duplicate identifiers across earlier batches; use a central register for that. Validation status: NOT_TESTED.

Evidence integrity implication: sample hash values are placeholders in the demonstration. Never place invented values in a real inventory. Generate hashes from the actual files with a trusted tool and record the real output.

## 5. Advanced practice: identification at scale and across domains

Large cases may include thousands of items. Manual identifiers fail at that size. Systems use database sequences, and items are registered through a barcode or radio frequency tag. The identifier remains the same from scene to report. The physical label and the digital record must be checked against each other at every hand.

Identification across domains needs care. A disk image, a memory image, a packet capture, and a cloud export are different forms. Each receives its own identifier and hash. The report must link them to a common case reference. Related notes include [[Digital-Evidence-Integrity-CoC]] and [[Evidence-Labeling]].

Encrypted and cloud evidence challenge the idea of a physical item. A cloud export is a set of files produced by a provider. The identifier names that export, not the underlying account. The record should state the provider, the export method, and the account reference using path text such as `cloud provider records`. Do not move full explanations from other domains into this note.

Anti-forensic indicators may affect identification. A device with removed labels or a reformatted serial area needs a descriptive identifier based on observed features. Write the observation and avoid guessing the original identity.

Research topics include automatic identification from device metadata and the reliability of serial numbers as unique keys. These tools help but do not replace the examiner's check of source and condition. The core rule stays simple: one item, one identifier, one first record.

## Worked scenario: two phones from one bench

A training exercise places two identical phones on one bench. Both have the same model, the same colour, and no visible serial number on the outer case. The examiner must identify them without mixing their records.

Step one is to separate the items physically. The examiner places each phone in its own tray and keeps the trays apart. Step two is to assign identifiers in a single register. The first tray becomes `EX2026-EV-0003` and the second becomes `EX2026-EV-0004`. Step three is to photograph each tray with its identifier written on a card. The photograph shows which phone received which code. Step four is to record attributes: the case colour is recorded as "blue" for the first and "blue" for the second, so colour does not distinguish them. The examiner records "no visible serial on outer case" as an observation.

Step five is to check the device identity through the operating system or a tool that reads the device identifier. This check produces a value for each phone. The values are recorded in the respective records. Step six is to hash the logical acquisition (a copy of the data accessible through the device interface) of each phone. Each hash goes into the matching record. The examiner never moves a cable or a phone between trays while records are being written.

A reviewer later receives four documents: the register, the two intake forms, and the two hash records. Because the identifiers are consistent, the reviewer can group them. Because the photographs show the trays, the reviewer can see how the codes were assigned. Because the device identifier values differ, the reviewer has an independent check.

Now consider the failure mode. If the examiner had written both forms after the acquisitions, the codes might be swapped. The hashes would still match the files, but the files would belong to the wrong phones. This is the key limit of identification. A hash supports integrity of the recorded data; it does not prove that the data came from the item named in the form. Correct collection depends on step-by-step documentation at the moment of action.

### Historical development

Early property systems relied on a description written by hand and a tag tied to the object. Digital investigations added serial-based identification for hardware and hash-based identification for data. Modern systems combine both: an assigned identifier for the case, a device identifier for the hardware, and a hash for the data. The assigned identifier remains the anchor because it does not depend on a manufacturer or a file name.

### Checking identification during intake

Identification is not complete until a second person checks it. Intake is the point where the collector hands the item and its first records to the storage custodian. The custodian reads the identifier on the label, the identifier on the form, and the identifier in the register. All three must agree. The custodian also checks the description and the condition against the item in front of them. If anything differs, the handover stops until the record is corrected.

This check catches the most common identification errors. A digit may be transposed. A form may be filled for the wrong item. A label may have been attached to a similar device. None of these errors is visible in a hash comparison, because each hash correctly describes the file that was hashed. Only the physical and documentary check reveals the mismatch.

The intake check should be recorded. A short entry stating that identifier, label, and register agreed is enough. If a correction was needed, the entry describes it. This practice links identification to the transfer process described in [[Evidence-Transfer]] and to the wider set of forms in [[Chain-of-Custody-Documentation]].

## Common misconceptions

| Misconception | Correction |
|---|---|
| A filename is an identifier | Filenames change and repeat; assign a unique code. |
| A serial number is always unique and present | Many items lack one; use an assigned identifier. |
| Identification proves the right item was taken | It names the item; source checks support correctness. |
| The hash can be added later | Record it at identification so later comparisons have a baseline. |
| Similar items can share one record | Each item needs its own identifier and attributes. |

## Summary

Assign a unique, permanent identifier at the first record. Capture description, source, collector, time with timezone, condition, method, tool, and initial hash. Keep identifiers in one register and link sub-identifiers to a parent. Identification supports traceability, but it does not prove correct collection. State uncertainty and keep records separate from the item. A second person should check the identifier, label, and register at intake. This small check prevents most mixed-item errors before they spread through the case records.

## References

- [ISO/IEC 27037:2012: Guidelines for identification, collection, acquisition and preservation of digital evidence](https://www.iso.org/standard/44381.html) — ISO/IEC. 2012. Accessed 2026-11-27.
- [NIST SP 800-86: Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [NIST SP 800-101 Rev. 1: Guidelines on Mobile Device Forensics](https://csrc.nist.gov/pubs/sp/800/101/r1/final) — NIST. May 2014. Accessed 2026-11-27.
- [NIST FIPS 180-4: Secure Hash Standard](https://csrc.nist.gov/pubs/fips/180-4/final) — NIST. August 2015. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [Python documentation: csv — CSV File Reading and Writing](https://docs.python.org/3/library/csv.html) — Python Software Foundation. Accessed 2026-11-27.
- [Python documentation: datetime — Basic date and time types](https://docs.python.org/3/library/datetime.html) — Python Software Foundation. Accessed 2026-11-27.
- [RFC 3161: Time-Stamp Protocol](https://www.rfc-editor.org/rfc/rfc3161) — Internet Engineering Task Force. August 2001. Accessed 2026-11-27.
