---
title: Evidence Inventory Lab
aliases:
  - Lab: Evidence Inventory
tags:
  - digital-forensics
  - lab
  - fundamentals
type: lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Labs
difficulty: beginner
---

# Evidence Inventory Lab

> [!info]+ Key idea
>
> This lab builds an evidence inventory from simulated items. Each entry records an identifier, source, collector, time, timezone, method, tool version, hash, verification status, storage location, and transfer history. The inventory is the record that connects a finding back to its source.

## Lab Title

Evidence Inventory Lab. This lab practises the documentation that supports integrity and authenticity. The learner creates a set of simulated evidence items, hashes them, records required fields, and verifies a working copy. The output is an inventory file and a verification record.


## Objective

The objective of this lab is to practice evidence inventory on a prepared evidence set. The learner applies the documented procedure, records each step, and explains what the result supports. Completion requires the expected evidence artifacts and a written statement of limitations.

## Difficulty

Beginner. The learner needs a command line and a text editor. No acquisition tool is required. Reading [[Forensic-Documentation]] and [[Evidence-Integrity]] first is helpful.

## Estimated Completion Time

Ninety minutes. This includes setup, inventory construction, hash verification, and review questions.

## Learning Objectives

After completing this lab, the learner can:

1. Assign unique evidence identifiers.
2. Record the required custody fields for each item.
3. Compute and verify a hash with a recorded algorithm.
4. Separate original evidence, images, working copies, and derived data.
5. Store hash records separately from the data they describe.
6. Explain why a hash supports integrity but not authenticity.
7. Describe a transfer with time, operator, and purpose.
8. Detect and report a hash mismatch without guessing its cause.

The objectives focus on records. A learner who produces a hash but cannot describe its limits has not met them.

A useful final test is to hand the inventory to another person and ask where the document file came from. If that person cannot answer without further explanation, the inventory is incomplete. The same test works for every field. An inventory that requires the collector to be present to explain it has failed its purpose.


## Prerequisites

Basic computer and file-system concepts. Read the introduction notes in `Forensics-Fundamentals/` before starting.

## Background Scenario

A training organization supplies three simulated items for a small case. The first is a text file representing a document. The second is a small binary file representing a disk image. The third is a log export. The learner acts as the collector and later as the examiner.

The question is narrow. Does the document file contain a specific synthetic phrase, and does the log export reference the same file name? The learner does not need to answer the question fully. The lab focuses on building the inventory that would support such an answer.

All names, times, and content are invented. No real personal information appears.

The learner should notice that the question is deliberately small. A narrow question makes it possible to decide which fields matter and why. If the question were broad, almost every field would seem necessary and the exercise would lose its focus. The discipline of narrowing a question is part of planning, not just analysis.

## Evidence Description

The three items are created by the setup script. Each has a distinct role.

- A text document representing original evidence.
- A binary file representing a forensic image.
- A log export representing derived evidence from a remote service.

The learner also creates a working copy from the image. The inventory must list all four products with distinct identifiers. Treating the working copy as if it were the original is the main error this lab is designed to prevent.

Notice that the log export is labeled derived evidence. It was not obtained from the workstation. In a real case, a remote export would carry additional fields such as the service, account, request method, and request time. Those fields belong in the inventory because the provider's process is part of the provenance.

## Evidence Identifiers

| Identifier | Product | Role |
|---|---|---|
| E-SYN-101 | Document file | Original evidence |
| E-SYN-102 | Image file | Forensic image |
| E-SYN-103 | Log export | Derived evidence |
| E-SYN-104 | Working copy | Copy made from image |
| R-SYN-001 | Hash manifest | Record |

Identifiers are assigned for the lab. A real case would also record physical serial numbers and logical volume identifiers where available.

Consistency matters more than style. A learner may choose any clear identifier scheme, but the same label must appear on every record. Changing from E-SYN-102 to image.raw halfway through the case creates two names for one item. A reviewer cannot then be sure whether a finding refers to the image or to another file. Write the identifier once and reuse it everywhere.

## Authorization and Scope

The authority reference is synthetic. The scope covers the three simulated items and the stated question. It permits read-only examination and creation of working copies. It excludes all other data.

The learner should record the scope before creating the inventory. A collector who does not know the scope cannot decide what to label. The authority record is stored in the records directory at setup.

The scope also defines what is excluded. An exclusion is not the same as a missing record. Writing excluded=all other data tells a reviewer that other items were deliberately left out. Without that statement, a reader may assume the collector examined everything available.

## Required Software

- A POSIX shell or Windows PowerShell.
- Python 3 standard library.
- A plain text editor.
- `sha256sum` or an equivalent hashing tool.

All tools should be available before starting. No administrator privileges are needed for the simulated files.

## Tool Versions

| Tool | Version used in this lab | Purpose |
|---|---|---|
| Python 3 | 3.10 or later | Generate the inventory |
| sha256sum | Any current version | Compute and verify digests |
| POSIX shell | Any current version | Create directories and files |
| PowerShell | 7 or later, optional | Windows alternative |

Record actual versions on the lab machine in the work directory. A version recorded from memory is likely to be wrong. Write it down at the time of hashing, and include the command used to obtain it. This small habit is what makes a result reproducible months later.

The learner should also note that a hash value is only meaningful when paired with its algorithm name. A SHA-256 value cannot be compared with a value produced by another algorithm. The inventory records both fields for each item. This seems obvious in a lab and is easy to forget in a busy case.

## Lab Architecture

The lab uses four directories. Originals, images, derived data, and records are kept apart. This structure mirrors the separation required in real work.

```mermaid
flowchart TD
  A["Lab root"] --> B["original simulated evidence"]
  A --> C["images verified copy"]
  A --> D["work working copy and inventory"]
  A --> E["records manifest and scope"]
  B --> F["hash baseline"]
  C --> F
  F --> E
  D --> G["inventory.md"]
```

The diagram shows that hash records flow into the records directory. Data products never merge into a single folder.

The working directory holds both the working copy and the log export. In a larger case these would receive separate subdirectories. The principle is that a routine examination step should never require writing into an evidence or image directory. If the learner finds themselves doing that, the directory layout is wrong.

## Dataset Source

All data are generated by the setup script. The document contains a synthetic phrase. The image is a small file of invented bytes. The log export is a single invented line. No external dataset is downloaded.

Because the learner creates the data, provenance is complete. This makes the lab a safe place to practise inventory discipline before working with shared images.

Real training images from public repositories carry their own provenance. The source, licence, and any known modifications belong in the inventory. A learner who skips those fields on a public image will also skip them on a real case. The habit is formed here.

## Dataset Licensing Information

The dataset is original to this lab. The learner may copy, read, and delete it within the lab. No third-party licence applies. If a public dataset is substituted, the source and licence must be recorded in the inventory.

## Setup Instructions

1. Create the lab directories.

```bash
mkdir -p inventory-lab/original inventory-lab/images inventory-lab/work inventory-lab/records
```

2. Create the three simulated items.

```bash
printf 'synthetic phrase: inventory demonstration\n' > inventory-lab/original/document.txt
head -c 4096 /dev/zero > inventory-lab/images/case001.raw
printf '2026-11-20T11:00:00+00:00 reference=document.txt\n' > inventory-lab/work/log_export.txt
```

3. Record the authority and scope.

```bash
printf 'authority=SYN-AUTH-2026-004\nscope=three simulated items\nexcluded=all other data\n' > inventory-lab/records/scope.txt
```

4. Confirm creation.

```bash
ls -l inventory-lab/original inventory-lab/images inventory-lab/work
```


## Safety Requirements

Use the isolated lab network and the supplied synthetic evidence. Do not connect the lab to a production network. Do not run commands on the host or on a device that contains private data. Keep the original evidence read-only and analyze only the verified working copy. Replace placeholder paths, hashes and versions with values observed in your lab. Use only the synthetic scenario supplied with the lab.

## Evidence Preservation Instructions

Compute a baseline hash for each item before any examination. Store the manifest in records.

```bash
sha256sum inventory-lab/original/document.txt inventory-lab/images/case001.raw inventory-lab/work/log_export.txt > inventory-lab/records/manifest.sha256
sha256sum -c inventory-lab/records/manifest.sha256
```

The check should report OK for all three files. Interpretation: the digests support integrity at that moment. They do not prove authenticity or correct collection.

Create the working copy from the image and verify it.

```bash
cp inventory-lab/images/case001.raw inventory-lab/work/working_copy.raw
sha256sum inventory-lab/work/working_copy.raw
```

The digest should match the image. Do not use the original document as a working copy.

If the digest does not match, stop. Do not proceed with examination and do not overwrite the copy. Check the path used in the copy command, the algorithm setting, and whether the source file changed. Record the mismatch and its investigation in the records directory. A mismatch is a question to answer, not a minor inconvenience to ignore.

## Step-by-Step Procedure

1. Assign identifiers to all four data products.
2. Write the source description for each product.
3. Record collector, date, time, and timezone for each.
4. Record the acquisition or creation method.
5. Record the tool name and version used for hashing.
6. Record the hash algorithm and value.
7. Record verification status.
8. Record the storage location.
9. Record transfer history with time, operator, and purpose.
10. Generate the inventory file and review it for missing fields.

Step nine is often forgotten. A working copy created from an image is a transfer. It should be recorded with time and purpose, even though the data never left the lab.

Time entries should include timezone and use a consistent format. A bare local time can be read in several ways. Coordinated Universal Time is preferred for comparison. The learner should also record whether the clock was verified. This habit appears again in timeline work, where an unverified clock can shift an entire sequence of events.

## Commands and Code

The script below generates an inventory from structured entries.

```python
from __future__ import annotations

from dataclasses import dataclass
from pathlib import Path

OUTPUT = Path("inventory-lab/work/inventory.md")


@dataclass(frozen=True)
class Item:
    identifier: str
    product: str
    source: str
    method: str
    algorithm: str
    value: str
    location: str
    status: str


def render(items: list[Item]) -> str:
    header = "# Evidence inventory\n\nAll entries are synthetic.\n\n"
    rows = ["| id | product | source | method | hash | location | status |",
            "|---|---|---|---|---|---|---|"]
    for item in items:
        rows.append(
            f"| {item.identifier} | {item.product} | {item.source} | "
            f"{item.method} | {item.algorithm}:{item.value} | "
            f"{item.location} | {item.status} |"
        )
    return header + "\n".join(rows) + "\n"


if __name__ == "__main__":
    placeholder = "replace_with_real_digest"
    items = [
        Item("E-SYN-101", "original", "document.txt", "created by setup",
             "sha256", placeholder, "inventory-lab/original", "verified"),
        Item("E-SYN-102", "image", "case001.raw", "created by setup",
             "sha256", placeholder, "inventory-lab/images", "verified"),
        Item("E-SYN-103", "derived", "log_export.txt", "created by setup",
             "sha256", placeholder, "inventory-lab/work", "verified"),
        Item("E-SYN-104", "working copy", "case001.raw", "copied from image",
             "sha256", placeholder, "inventory-lab/work", "verified"),
    ]
    OUTPUT.write_text(render(items), encoding="utf-8")
    print(OUTPUT)
```

Purpose. Produce a table with the required inventory fields. Structure. A frozen dataclass holds each item. `render` builds Markdown. Expected output. A path to the inventory file. Interpretation. Placeholder values must be replaced with real digests before the inventory is used.

Error handling. No user input. Limitations. The script does not record collector, time, timezone, or transfer history. The learner adds those fields manually.

Validation status: NOT_TESTED. The script was not executed in this writing environment.

## Expected Output

The learner should produce an inventory, a manifest, and a scope record. Illustrative content follows. This is example text, not captured tool output.

```text
E-SYN-102 | image | case001.raw | created by setup | sha256:<digest> | inventory-lab/images | verified
E-SYN-104 | working copy | case001.raw | copied from image | sha256:<digest> | inventory-lab/work | verified
```

The hash check should report OK for all three baseline files. The working copy digest should match the image digest. All outputs are records. None is a forensic finding about the synthetic case question.

A hash value is meaningless without the algorithm name. A SHA-256 value cannot be compared with an MD5 value. The inventory records both fields for every item. This seems obvious in a lab and is surprisingly easy to forget in a busy case.

## Technical Explanation

An inventory is a set of claims about identity and handling. Each field answers a question a reviewer will ask. Which item? Where did it come from? Who handled it? When? With what method? Was it verified? Where is it now? A missing field leaves a gap.

Hashing supports integrity by detecting change. It does not establish authenticity. A forged file can be hashed perfectly. The learner should write this limitation into the inventory notes.

Separation of products prevents contamination. The original is preserved. The image is verified. The working copy is used for examination. Derived data carries its own identifier. A single folder containing all four would make accidental substitution likely.

## Evidence Interpretation

- Observation. Four products have distinct identifiers and locations.
- Interpretation. The products are separated in the inventory.
- Assumption. The copy came from the image named in the record.

The third statement is supported by the recorded method and matching digests. It is not proven by the hash alone. The record is what makes the claim defensible.

## Alternative Explanations

A digest mismatch could mean alteration, a wrong path, a different algorithm, or a transcription error. The learner should investigate these in order before considering tampering. A missing field might be an oversight rather than a deliberate omission. The inventory should be corrected with a visible amendment, not silently rewritten.

## Validation Procedure

1. Confirm the baseline hash check reports OK for all three items.
2. Confirm the working copy digest matches the image digest.
3. Confirm all four products have identifiers.
4. Confirm the manifest is stored in records, not with the data.
5. Confirm the inventory names the algorithm with each value.
6. Confirm placeholders have been replaced.
7. Confirm transfer history includes time, operator, and purpose.

If a check fails, amend the work output and rerun validation. Record amendments with a date.

A final validation is to remove the collector from the exercise and ask whether the inventory still makes sense. The record should name an operator or role for every action. If it says only that something was copied, the operator field is missing. This check catches records that describe actions without attributing them.


## Verification

Verify the evidence identifier, source hash, acquisition method and tool version before analysis. Recalculate the working-copy hash and compare it with the recorded value. Confirm that output artifacts were written to the working directory and not to the evidence image. Record each command and its observed output. A successful lab produces the expected output and a consistent evidence trail.

## Limitations

The lab uses simulated files and does not acquire real evidence. It does not practise write blocking or memory capture. Real cases add physical identifiers, seals, legal authority, and long chains of transfer. The hash algorithm used here is SHA-256; a real case might use another and must record it. Tool versions in the table are examples.


## Troubleshooting

If an evidence type is unclear, re-read the definition and state the observation before the interpretation. If the report lacks a limitation, add one rather than strengthening the conclusion.

## Cleanup Instructions

Delete the lab directory when finished.

```bash
rm -rf inventory-lab
```

Confirm removal. Do not run this command against any other directory. Cleanup applies only to this synthetic lab; real evidence is retained under policy.

## Review Questions

1. What fields must an evidence inventory record?
2. Why is a hash not proof of authenticity?
3. Why must the working copy have a separate identifier?
4. What is the purpose of storing the manifest in records?
5. How should a hash mismatch be investigated?
6. Why record a transfer inside the same lab?
7. What is the difference between derived evidence and analytical output?
8. Why should amendments be visible?

Use [[Evidence-Integrity]] and [[Forensic-Documentation]] to check your answers. A complete answer states both a rule and a reason.

As a final exercise, write a short paragraph explaining what the inventory does not prove. It does not prove that the document was authentic. It does not prove that the log export was complete. It does not prove that the collector followed every organizational policy. Those limits are not defects in the inventory. They are the boundaries of what an inventory can show. A reviewer who sees that paragraph knows the learner understands the difference between a record and a guarantee.

Also consider what would happen if the manifest were stored in the same directory as the original files. Anyone who changed a file could change its recorded hash at the same time. The separation of records from data is therefore a control, not a convenience. Apply the same rule to the scope record and to the case notes. Records that describe evidence should live where they cannot be silently altered with it.

## References

- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — National Institute of Standards and Technology. August 2006. Historical guidance. Accessed 2026-11-27.
- [RFC 3227, Guidelines for Evidence Collection and Archiving](https://www.rfc-editor.org/rfc/rfc3227) — Internet Engineering Task Force. February 2002. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [ENFSI](https://enfsi.eu/) — European Network of Forensic Science Institutes. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/feb2023) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
