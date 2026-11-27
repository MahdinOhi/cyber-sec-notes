---
title: Evidence Identifier Lab
aliases:
  - Evidence Identifier Assignment Lab
tags:
  - digital-forensics
  - chain-of-custody
  - lab
type: lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Module 02 Chain of Custody
difficulty: beginner
---

# Evidence Identifier Lab

> [!info]+ Key idea
>
> An evidence identifier is a unique label that follows one item from collection to disposal. In this lab you create synthetic evidence, assign stable identifiers, and record the first entries in a custody record without changing the original files.

## Lab Title

Evidence Identifier Lab: assigning and recording unique identifiers for digital evidence in an authorized laboratory.


## Objective

The objective of this lab is to practice evidence identifier on a prepared evidence set. The learner applies the documented procedure, records each step, and explains what the result supports. Completion requires the expected evidence artifacts and a written statement of limitations.

## Difficulty

Beginner. You need basic command-line skill and the ability to read a hexadecimal hash. No prior forensic tool experience is assumed.

## Estimated Completion Time

90 to 120 minutes. The time covers setup, identifier assignment, hash capture, documentation, and the review questions.

## Learning Objectives

After finishing this lab you can:

1. Explain why a unique evidence identifier matters more than a file name.
2. Assign an identifier that is unique, stable, and meaningful inside one case.
3. Record the required minimum fields for an evidence item.
4. Distinguish the original item, a forensic image, and a working copy by identifier.
5. Calculate and record a cryptographic hash of a synthetic evidence file.
6. Explain why a matching hash supports integrity but does not prove authenticity.
7. Describe how a poor identifier can break the chain of custody.


## Prerequisites

Understanding of digital evidence and integrity. Read `[[Evidence-Integrity]]` and the hashing notes before starting.

## Background Scenario

A training academy runs a practice exercise. A fictional administrator named Alex is accused of copying a confidential document from a training server onto a USB flash drive. You are the evidence technician. Your job is not to decide guilt. Your job is to receive one synthetic USB drive, identify it uniquely, and start a custody record that another examiner can trust.

The drive contains only files that the academy generated for training. No real personal data is present. The accusation is invented. You work in an isolated virtual machine with no network access. You never plug a real drive into a real computer during this exercise.

The exercise tests a simple idea from [[Purpose-of-Chain-of-Custody]]: a court or reviewer must be able to follow one item from the moment it is found to the moment it is returned or destroyed. A file name such as `report.docx` cannot do that. Many files share that name. A device model cannot do that. Many devices share a model. Only a case-unique identifier can do that.

> [!warning]+ Scope warning
>
> Work only with the synthetic files you create in this lab. Do not collect evidence from a real system, a shared drive, or a colleague's device. Do not connect any physical USB device to a production machine.

## Evidence Description

The evidence item is one synthetic file that represents the contents of a training USB drive. You create it yourself in the lab directory. It is a plain text file with three lines of invented content. Because you create it, you know exactly what it contains and you avoid real private data.

The item has these properties:

- File name: `usb_training_note.txt`.
- Content: three invented lines about a fictional training exercise.
- Size: a few hundred bytes.
- Format: UTF-8 text.
- Storage: the lab working directory inside an isolated virtual machine.

The file is the "original evidence" for this exercise. In a real case the original would be the physical USB drive. Here the file stands in for the drive. You will not edit it again after you hash it. All later work happens on a copy.

## Evidence Identifiers

You will use three identifiers in this lab. Each one has a distinct job.

| Identifier | Example value | Purpose |
|---|---|---|
| Case number | `CASE-2026-TRAIN-01` | Groups all items in one exercise. |
| Evidence item number | `E-0001` | Identifies one physical or logical item uniquely. |
| Sub-item number | `E-0001-01` | Identifies one file inside the item. |

The case number is assigned by the exercise coordinator. You assign the evidence item number when you receive the item. You assign sub-item numbers when you list the files inside it. The full reference for your first file is `CASE-2026-TRAIN-01/E-0001/E-0001-01`.

A good identifier has four traits. It is unique inside the case. It is stable, so nobody renames it later. It is short, so it fits on a label and in a log. It is neutral, so it does not state a conclusion such as "stolen file". The last point matters. An identifier that says "stolen document" records an opinion as if it were a fact. See [[Evidence-Labeling]] for the labeling rules that build on this step.

## Authorization and Scope

Authorization is granted by the training academy through the exercise instructions. The scope is one synthetic file inside one isolated virtual machine. The authorization covers hashing, copying, and documenting that file. It does not cover any other system, any real account, or any network capture.

The rules of the exercise match the ethical boundary in the learning plan. Acceptable environments include personal virtual machines and intentionally vulnerable labs. This lab uses a personal virtual machine. No real person's data is involved.

You must stop if the file changes without your action. An unexpected change means the scope is no longer controlled. Record the event and ask the coordinator before continuing.

## Required Software

You need the following software. Install it before the lab begins.

- A Linux virtual machine such as Ubuntu 24.04, with no network access needed after setup.
- A terminal emulator.
- Coreutils providing `sha256sum`, `stat`, `cp`, and `mkdir`.
- Python 3.11 or later for a small hashing script.
- A plain-text editor such as `nano` or `vim`.
- Optional: `exiftool` for viewing metadata, if your coordinator supplies it.

All tools are standard or open source. You do not need a commercial forensic license for this lab.

## Tool Versions

Record the exact versions you use. Version information is part of the audit trail because tool behavior can change between releases.

| Tool | Version used in this lab | How to check |
|---|---|---|
| Ubuntu | 24.04 LTS | `cat /etc/os-release` |
| `sha256sum` | part of coreutils 9.x | `sha256sum --version` |
| Python | 3.11 or later | `python3 --version` |
| `nano` | 7.x | `nano --version` |

Write the observed versions into your notes. Do not copy the table values as facts if your machine reports something different. The table records the intended baseline only.

## Lab Architecture

The lab uses one virtual machine and one directory tree. The tree separates original evidence from derived output. This separation is the core lesson of [[Original-vs-Forensic-Image-vs-Working-Copy]].

```mermaid
flowchart TD
 A["Isolated Linux VM"] --> B["lab_original directory"]
 A["Isolated Linux VM"] --> C["lab_working directory"]
 A["Isolated Linux VM"] --> D["lab_output directory"]
 B["lab_original directory"] --> E["synthetic original file"]
 C["lab_working directory"] --> F["working copy for practice"]
 D["lab_output directory"] --> G["hash manifest and notes"]
 E["synthetic original file"] --> H["read only after hashing"]
 F["working copy for practice"] --> I["safe to modify"]
```

In the diagram, `lab_original` holds the item you will not change. `lab_working` holds a copy you may open and edit. `lab_output` holds your manifest and notes. Keeping these three apart prevents an accidental edit from reaching the original.

## Dataset Source

The dataset is created by you inside the lab. It is not downloaded from a public case. You generate three lines of invented text with a text editor. This choice removes licensing risk and removes any chance of handling real private data.

If your coordinator instead supplies a synthetic corpus, the source must be named in the case notes before work starts. The academy uses its own generated corpus for this exercise. Public synthetic corpora such as those described by Digital Corpora are suitable for later practice, but this lab does not depend on them.

## Dataset Licensing Information

You own the synthetic file you create, so you control its license. For this exercise the academy places the generated file under a permissive training license. That license allows copying and hashing inside the lab. It does not grant any right to publish real data, because no real data is present.

Record the licensing statement in your notes as one line: "Synthetic training file created by the learner. No third-party data. Permissive training use only." This line satisfies the requirement to document dataset source and license. If you use a public corpus later, record that corpus's own license instead. Do not assume a corpus is free to redistribute. Check the source page.

## Setup Instructions

Follow these steps inside the virtual machine.

1. Create the three directories.

```bash
mkdir -p ~/forensics_lab/lab_original ~/forensics_lab/lab_working ~/forensics_lab/lab_output
```

This command makes the directory tree. The `-p` flag creates parent directories as needed and does nothing if a directory already exists. No privileges are required. Expected output is empty. No errors should appear.

2. Create the synthetic original file with a text editor.

```bash
nano ~/forensics_lab/lab_original/usb_training_note.txt
```

Type exactly three invented lines, then save. Example text appears below. The text is fictional and contains no real personal information.

```text
Training exercise CASE-2026-TRAIN-01.
This note is synthetic and contains no real data.
Prepared for the evidence identifier laboratory.
```

The editor opens an empty buffer. You type the three lines and save with the editor's save command. Expected result is a new file in `lab_original`.

3. Confirm the file exists and view its size.

```bash
stat -c '%n %s bytes' ~/forensics_lab/lab_original/usb_training_note.txt
```

The `-c` flag selects the output format. `%n` prints the file name and `%s` prints the size in bytes. Expected output is one line with the path and a size of a few hundred bytes. If you see "No such file or directory", you saved in the wrong path.

4. Make the original read-only.

```bash
chmod a-w ~/forensics_lab/lab_original/usb_training_note.txt
```

The `a-w` flag removes write permission from all users. This is a guard against accidental editing. It is not a write blocker in the forensic sense. A true write blocker prevents writes at the storage layer; see [[Write-Blockers]] for that distinction. Expected output is empty.


## Safety Requirements

Use the isolated lab network and the supplied synthetic evidence. Do not connect the lab to a production network. Do not run commands on the host or on a device that contains private data. Keep the original evidence read-only and analyze only the verified working copy. Replace placeholder paths, hashes and versions with values observed in your lab. Never alter a hash manifest after creation; create a new record if a correction is needed.

## Evidence Preservation Instructions

Preservation starts before analysis. Follow these rules for the whole lab.

- Do not open the original file in an editor after hashing it. Opening alone does not change content, but the habit keeps the item clean.
- Do not move, rename, or delete the original file. Its identifier depends on its name and path staying stable.
- Copy the original once into `lab_working` and perform every later exercise on that copy.
- Hash the original before any copy is made and again after the copy is made. The two hashes must match.
- Record the hash algorithm, the hash value, the tool version, the collector name, the date, and the timezone.

The preservation rule mirrors RFC 3227, which tells the collector to make a bit-level copy and to avoid doing forensic analysis on the evidence copy. This lab uses a single file instead of a whole disk, but the same rule applies.

> [!important]+ Hash meaning
>
> A matching hash supports integrity. It does not prove authenticity. It does not prove the file was collected correctly. It only shows that the bytes you compare are the same under the same algorithm. See [[Hash-Verification]] for the full limits.

## Step-by-Step Procedure

1. Assign the case number and item number. Write `CASE-2026-TRAIN-01` and `E-0001` at the top of your notes.

2. Record the collection context. Write the date, the local time, the timezone offset, your name as collector, and the virtual machine name. Example: "2026-11-27, 10:15 UTC+00:00, collector: learner, host: forensics-vm-01".

3. Hash the original file with SHA-256.

4. Copy the original into the working directory.

5. Hash the copy and compare it with the original hash.

6. Assign a sub-item number `E-0001-01` to the file and write the full reference into your notes.

7. Create a manifest in `lab_output` that records the identifier, path, size, algorithm, hash value, and verification status.

8. Verify the manifest by re-reading the file and recomputing the hash from the manifest instructions.

9. Write a short custody entry that states who held the item, where it was stored, and that no transfer occurred yet.

10. Answer the review questions using your own notes, not the example values.

## Commands and Code

This section gives the commands and a small Python script. The validation label for the script is `NOT_TESTED` in this document. The commands are standard coreutils syntax. Output shown is illustrative, not captured from a live run.

Hash the original file:

```bash
sha256sum ~/forensics_lab/lab_original/usb_training_note.txt
```

Purpose: compute the SHA-256 digest of the original file. Installation: coreutils is present on Ubuntu by default. Syntax: `sha256sum FILE`. Privileges: none. Options used: none. Expected output is one line with a 64-character hexadecimal digest followed by the path. Interpretation: store that digest as the baseline value. Compatibility note: some systems spell the command `shasum -a 256`.

Copy the file into the working directory:

```bash
cp -p ~/forensics_lab/lab_original/usb_training_note.txt ~/forensics_lab/lab_working/E-0001-01_copy.txt
```

Purpose: make the working copy. The `-p` flag preserves modification time, access time, and mode where the filesystem allows it. Privileges: none. Expected output is empty. Limitation: `-p` does not guarantee identical access time on every filesystem, and it does not copy extended attributes in all cases. For this synthetic text file the content is what matters.

Hash the working copy:

```bash
sha256sum ~/forensics_lab/lab_working/E-0001-01_copy.txt
```

Purpose: compute the copy's digest for comparison. Expected output is one line with a digest. Interpretation: the digest must equal the original digest. If it differs, stop and investigate before continuing.

Python script to build a manifest. Validation label: `NOT_TESTED`.

```python
#!/usr/bin/env python3
"""Create a simple evidence manifest for a synthetic lab file.

Objective: record an identifier, size, algorithm, and SHA-256 value in a
JSON file that can be re-read for verification.
Dependencies: Python 3.11 or later, standard library only.
Installation: no extra packages are needed.
"""
import hashlib
import json
from pathlib import Path

ORIGINAL = Path.home() / "forensics_lab" / "lab_original" / "usb_training_note.txt"
OUTPUT = Path.home() / "forensics_lab" / "lab_output" / "E-0001_manifest.json"
CHUNK = 65536


def digest_file(path: Path, algorithm: str = "sha256") -> str:
    """Return the hexadecimal digest of a file, read in fixed chunks."""
    hasher = hashlib.new(algorithm)
    with path.open("rb") as handle:
        while True:
            block = handle.read(CHUNK)
            if not block:
                break
            hasher.update(block)
    return hasher.hexdigest()


def main() -> None:
    """Build and write the manifest record."""
    record = {
        "case_number": "CASE-2026-TRAIN-01",
        "evidence_id": "E-0001",
        "sub_item_id": "E-0001-01",
        "source_path": str(ORIGINAL),
        "size_bytes": ORIGINAL.stat().st_size,
        "hash_algorithm": "sha256",
        "hash_value": digest_file(ORIGINAL),
        "verification_status": "baseline_recorded",
        "collector": "learner",
        "collection_date": "2026-11-27",
        "timezone": "UTC+00:00",
    }
    OUTPUT.parent.mkdir(parents=True, exist_ok=True)
    OUTPUT.write_text(json.dumps(record, indent=2) + "\n", encoding="utf-8")


if __name__ == "__main__":
    main()
```

Structure and key functions: `digest_file` opens the file in binary read mode and feeds fixed 64 KiB blocks to a hash object. Reading in blocks avoids loading a large file into memory. `main` builds a dictionary of required fields and writes it as JSON. Execution: run `python3 E-0001_manifest.py` from any directory. Expected output is a new file named `E-0001_manifest.json` in `lab_output`. Interpretation: the JSON is a derived record, not evidence. Error handling: the script raises an error if the source path is missing; it does not overwrite the original. Evidence-integrity implications: the script only reads the original and writes to a separate directory. Limitations: the script does not validate the JSON schema, does not sign the record, and does not verify a second hash. It is a teaching example, not a production custody system. See [[Evidence-Collection-Records]] for the fuller field set used in practice.

## Expected Output

You should see these results. All values are illustrative because each learner creates slightly different file content.

- The `stat` command prints one line with the file name and a byte count near 150.
- The first `sha256sum` prints one 64-character digest and the original path.
- The copy command prints nothing on success.
- The second `sha256sum` prints a digest identical to the first.
- The Python script creates `E-0001_manifest.json` with nine or more fields.
- Your notes contain the case number, item number, sub-item number, date, time, timezone, collector, algorithm, digest, and storage path.

If the two digests differ, do not proceed. Record the difference as an observed fact. List possible causes in the alternative explanations section of your notes.

## Technical Explanation

A file name is a label chosen by a user or application. It can be duplicated, changed, or removed without changing the underlying bytes. An evidence identifier is different. It is assigned by the custody process and is meant to stay fixed for the life of the case. That is why the identifier, not the file name, appears on every log entry.

SHA-256 is a member of the SHA-2 family defined in FIPS 180-4. It produces a 256-bit value, shown as 64 hexadecimal characters. The hash function maps input bytes to a fixed-length output. A small change in the input produces a very different output. This property makes the hash a useful integrity check.

The check works by comparison. You compute a hash at collection time and again at a later time. If the values match, the bytes are unchanged under that algorithm. If they differ, something changed. The comparison cannot tell you what changed or why. It cannot tell you who changed it. It cannot tell you whether the first hash was taken from the correct item. Those are separate questions answered by notes, tools, and testimony.

The lab separates directories to control risk. The original directory holds the item. The working directory holds the copy. The output directory holds derived records. This structure makes it obvious which file may be edited. A reviewer can also see that the manifest was written after the original hash, not before.

The identifier hierarchy supports scaling. One case may have many items. One item may hold many files. A three-level scheme such as case/item/sub-item gives each file a unique reference without long strings. The same idea appears in [[Evidence-Identification-CoC]] and in the intake templates documented in [[Evidence-Intake-Form-Template]].

## Evidence Interpretation

Separate three kinds of statements in your notes.

Observation: "The SHA-256 value of `usb_training_note.txt` was `X` at 10:15 UTC+00:00 on 2026-11-27. The working copy produced the same value `X`." This is a fact you measured.

Interpretation: "The bytes of the working copy match the bytes of the original at the time of hashing." This is a conclusion supported by the observation. It is narrow. It says nothing about who created the file.

Assumption: "The file on the drive is the file Alex copied." This is not supported. You created the file yourself. In a real case you would need linkage evidence, such as a device serial number, a acquisition log, or witness testimony, before making that claim. Record it as an assumption or leave it out.

This separation is required by the style guide and by [[Scientific-Method-in-Digital-Investigations]]. A finding that blends observation and assumption is weak. A finding that states each layer clearly can be tested by another examiner.

## Alternative Explanations

If the two hashes differ, several explanations are possible. Do not pick one without evidence.

- The copy command targeted the wrong path. The digest would then describe a different file. Check the paths in your notes.
- The original file was edited between the two hashes. Check file modification time and any editor history.
- The file system reported a different byte order or normalization. Plain UTF-8 text is unlikely to do this, but encoding conversion can change bytes.
- The tool version differs from the recorded version. Different tools should still produce the same SHA-256 for the same bytes, but a miswritten command can compute a different value.
- The manifest was created from the copy rather than the original. The recorded field would then describe the wrong item.

If the hashes match, alternative explanations still exist. A match does not rule out that both files were created from the same synthetic source after the fact. It does not rule out a wrong item being collected in the first place. State these limits in your report.

## Validation Procedure

Perform these checks before you finish.

1. Re-run `sha256sum` on the original and compare with the value in the manifest.
2. Confirm the original file permission still lacks write access. Run `stat -c '%A %n' FILE` and check that no `w` appears.
3. Confirm the manifest is valid JSON by running `python3 -m json.tool E-0001_manifest.json`. The tool prints the formatted JSON if valid.
4. Confirm your notes contain all required fields: identifier, source, collector, date, time, timezone, acquisition method, tool name and version, hash algorithm and value, verification status, and storage location.
5. Confirm all wiki links in your notes point to notes in this domain inventory. Use path text for other domains.

Each check is a small assertion. If any check fails, fix the record and re-run the check. Do not claim the lab is complete while a check fails.


## Verification

Verify the evidence identifier, source hash, acquisition method and tool version before analysis. Recalculate the working-copy hash and compare it with the recorded value. Confirm that output artifacts were written to the working directory and not to the evidence image. Record each command and its observed output. A successful lab produces the expected output and a consistent evidence trail.

## Limitations

This lab uses a single text file, not a whole disk. It does not exercise write blockers, partition tables, or deleted data. It does not test hash collisions, which are not practical for SHA-256 in this setting. It does not test a real transfer between people. It does not teach admissibility law, which varies by jurisdiction.

The Python script is a teaching example. It has no authentication, no signature, and no append-only log. A real evidence management system adds those controls. See [[Evidence-Management-Systems]] for the wider context.

The identifier scheme works for one case. Multiple concurrent cases need a scheme that includes a case prefix assigned by a central register. Without that, two investigators could both create `E-0001` and confuse the records.


## Troubleshooting

A hash mismatch means the copy is not verified. Stop analysis, preserve both hashes, and document the discrepancy. A missing identifier means the chain is broken; create a corrective record that references the original entry.

## Cleanup Instructions

1. Keep the lab directory for your own study. Do not delete the manifest or notes.
2. If the academy asks you to close the exercise, move the original and manifest into an archive folder under your home directory and record the new storage path in the notes.
3. Remove the working copy only after you confirm the manifest references the original, not the copy.
4. Do not copy any lab file to a shared location or cloud service. The files are synthetic, but the habit matters.
5. Shut down the virtual machine cleanly. Do not suspend it mid-write.

No destructive command is needed. The safe cleanup is to leave synthetic data in place and document where it sits.

## Review Questions

1. Why is a case-unique identifier more reliable than a file name for custody records?
2. Name three fields that must be recorded when an item is first collected.
3. What does a matching SHA-256 value prove, and what does it not prove?
4. Why should the working copy live in a different directory from the original?
5. Give two alternative explanations for a mismatched hash.
6. How would you change the identifier scheme if your case had 500 items and 3 investigators?
7. Which statement in your notes was an interpretation rather than an observation, and why?

## References

- [Guidelines for Evidence Collection and Archiving (RFC 3227)](https://www.rfc-editor.org/rfc/rfc3227) — D. Brezinski and T. Killalea, IETF. February 2002. Accessed 2026-11-27.
- [NIST SP 800-86: Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Historical guidance. Accessed 2026-11-27.
- [ISO/IEC 27037:2012: Guidelines for identification, collection, acquisition and preservation of digital evidence](https://www.iso.org/standard/44381.html) — ISO/IEC. 2012. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
