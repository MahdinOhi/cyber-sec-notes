---
title: Hash Manifest Lab
aliases:
  - Evidence Hash Manifest Lab
tags:
  - digital-forensics
  - chain-of-custody
  - hashing
  - lab
type: lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Module 02 Chain of Custody
difficulty: beginner
---

# Hash Manifest Lab

> [!info]+ Key idea
>
> A hash manifest is a table that binds each evidence identifier to a cryptographic digest. In this lab you build a manifest for a set of synthetic files, then use it to detect an intentional change in a working copy without touching the originals.

## Lab Title

Hash Manifest Lab: creating and using a SHA-256 manifest for a multi-file evidence set.


## Objective

The objective of this lab is to practice hash manifest on a prepared evidence set. The learner applies the documented procedure, records each step, and explains what the result supports. Completion requires the expected evidence artifacts and a written statement of limitations.

## Difficulty

Beginner to intermediate. You should be comfortable with a terminal and basic Python. No prior hash-tool experience is assumed.

## Estimated Completion Time

120 to 150 minutes. The time covers generating synthetic files, building the manifest by two methods, testing detection, and writing the report.

## Learning Objectives

After finishing this lab you can:

1. Define a hash manifest and explain its role in custody records.
2. Generate a manifest with a standard command-line tool and with Python.
3. Record the required metadata beside each hash value.
4. Verify a set of files against a manifest and interpret the result.
5. Explain why the manifest must be stored separately from the evidence.
6. Distinguish an integrity failure from a wrong-item failure.
7. Describe how a manifest supports but does not replace other custody controls.


## Prerequisites

Understanding of digital evidence and integrity. Read `[[Evidence-Integrity]]` and the hashing notes before starting.

## Background Scenario

An academy exercise gives you a folder of twelve synthetic files that represent items seized from a training server. Your task is to hash every file and produce one manifest that another examiner can use later. A second examiner will change one file in a working copy and ask you to detect the change using only the manifest.

The exercise is invented. The files contain generated text only. No real private data exists in the set. You work in an isolated virtual machine. You never hash a real user's files in this lab.

The manifest is a bridge between [[Cryptographic-Hashing]] and [[Chain-of-Custody-Documentation]]. A hash alone is a number. A manifest attaches that number to an identifier, a path, a size, a tool, and a time. Without those fields, the number is hard to use later.

> [!warning]+ Scope warning
>
> Generate the synthetic files yourself. Do not point these commands at your home directory, a shared folder, or any real case data. Hash only the lab folder you create.

## Evidence Description

The evidence set is twelve small text files. Each file contains three invented lines. File names follow the pattern `item_01.txt` through `item_12.txt`. Each file receives an identifier `E-0001-01` through `E-0001-12`.

The set has these properties:

- Item count: twelve files.
- Format: UTF-8 text.
- Size: roughly 120 to 200 bytes per file.
- Storage: `~/forensics_lab/lab_original/manifest_set/`.
- Status: read-only after initial creation.

The originals stay in `lab_original`. A duplicate set goes into `lab_working` for the detection test. The manifest goes into `lab_output`. No file is ever opened for writing in the original directory after hashing.

## Evidence Identifiers

The manifest uses a three-part reference for each file.

| Field | Example | Meaning |
|---|---|---|
| Case number | `CASE-2026-TRAIN-02` | The exercise as a whole. |
| Item number | `E-0001` | The folder that holds the set. |
| Sub-item number | `E-0001-01` | One file inside the folder. |
| Full reference | `CASE-2026-TRAIN-02/E-0001/E-0001-01` | Unique across the case. |

The manifest also records a sequence number so rows stay in a stable order. Row order matters when a human reads the file. It does not affect the hash values.

Do not use a file name as the identifier in the manifest. File names can be duplicated or changed. The identifier is assigned by the process and stays fixed. This rule comes from [[Evidence-Identification-CoC]] and from the identifier lab in this folder.

## Authorization and Scope

The academy grants authorization through the exercise brief. The scope covers twelve generated text files in one virtual machine. The permitted actions are file creation, hashing, copying, manifest writing, and a controlled modification of one working-copy file.

The controlled modification is allowed only in `lab_working`. It is not allowed in `lab_original`. This is a deliberate exception to the "never modify evidence" rule, applied to a synthetic copy so that you can learn detection. The original evidence remains untouched.

Stop the lab if any original file changes. Record the event and notify the coordinator before continuing.

## Required Software

- Ubuntu 24.04 virtual machine, isolated from the network after setup.
- Coreutils: `sha256sum`, `cp`, `mkdir`, `chmod`, `seq`.
- Python 3.11 or later with the standard library.
- A text editor such as `nano`.
- Optional: `jq` for reading JSON manifests in a terminal.

All tools are standard on a Linux system. No paid license is required.

## Tool Versions

Record observed versions in your notes. Use the table as a target baseline, not as a source of facts about your machine.

| Tool | Baseline version | Check command |
|---|---|---|
| Ubuntu | 24.04 LTS | `cat /etc/os-release` |
| `sha256sum` | coreutils 9.x | `sha256sum --version` |
| Python | 3.11 or later | `python3 --version` |
| `jq` | 1.6 or later | `jq --version` |

Version differences rarely change SHA-256 output. They can change option syntax and output formatting. Record what you actually ran.

## Lab Architecture

The lab uses three directories and two flows. The first flow builds the manifest from originals. The second flow tests detection on working copies.

```mermaid
flowchart TD
 A["Generate 12 synthetic files"] --> B["lab_original"]
 B["lab_original"] --> C["sha256sum or Python hasher"]
 C["sha256sum or Python hasher"] --> D["manifest in lab_output"]
 B["lab_original"] --> E["copy to lab_working"]
 E["copy to lab_working"] --> F["change one working file"]
 D["manifest in lab_output"] --> G["verify working set against manifest"]
 G["verify working set against manifest"] --> H["one mismatch reported"]
```

The diagram shows that both flows start from the same original set. The manifest records the original state. The verification step compares the changed working set to that record. The mismatch is the teaching result.

## Dataset Source

You generate the dataset inside the lab with a small shell loop. The content is invented and has no third-party origin. This avoids licensing concerns and guarantees no real private data.

If a coordinator supplies a public synthetic corpus instead, record its source URL and license in the case notes before hashing. Digital Corpora and NIST CFReDS describe synthetic images suitable for later practice. This lab does not require them.

## Dataset Licensing Information

The generated files are your own work. The academy assigns them a permissive training license that permits copying, hashing, and local modification of working copies. The license does not permit publishing real data, and no real data is present.

Write one line in your notes: "Synthetic files generated by the learner under a permissive training license. No third-party content." That line records the license requirement for the lab. For any future public corpus, replace it with the corpus's actual license after checking the source page. Do not assume a dataset is redistributable.

## Setup Instructions

1. Create the directory tree.

```bash
mkdir -p ~/forensics_lab/lab_original/manifest_set ~/forensics_lab/lab_working ~/forensics_lab/lab_output
```

Purpose: prepare separate locations. Expected output is empty. No privileges are required.

2. Generate twelve synthetic files with a loop.

```bash
for n in $(seq -w 1 12); do
  printf 'Training set CASE-2026-TRAIN-02.\nSynthetic item %s.\nNo real data.\n' "$n" \
    > ~/forensics_lab/lab_original/manifest_set/item_$n.txt
done
```

Purpose: create twelve text files named `item_01.txt` through `item_12.txt`. The `seq -w 1 12` command emits zero-padded numbers. The `printf` command writes three invented lines to each file. Expected output is empty. Limitation: the `>` redirect overwrites a file if it already exists, so run this only in a fresh directory.

3. Protect the originals.

```bash
chmod -R a-w ~/forensics_lab/lab_original/manifest_set
```

Purpose: remove write permission recursively. Expected output is empty. This is a guard, not a storage-level write blocker. See [[Software-Write-Blockers]] for the real mechanism.

4. Copy the set into the working directory.

```bash
cp -a ~/forensics_lab/lab_original/manifest_set ~/forensics_lab/lab_working/manifest_set_test
```

Purpose: make a test copy. The `-a` flag preserves mode, ownership, and timestamps where possible. Expected output is empty.


## Safety Requirements

Use the isolated lab network and the supplied synthetic evidence. Do not connect the lab to a production network. Do not run commands on the host or on a device that contains private data. Keep the original evidence read-only and analyze only the verified working copy. Replace placeholder paths, hashes and versions with values observed in your lab. Never alter a hash manifest after creation; create a new record if a correction is needed.

## Evidence Preservation Instructions

Preserve the originals before building the manifest.

- Hash the originals first. Build the manifest from that baseline.
- Keep the manifest in `lab_output`, never inside the evidence folder. A manifest stored with the evidence can be changed along with it.
- After creation, do not open an original file for writing. Do not rename or move it.
- Use the working copy for the detection test. Restore from the original if you need a clean test set.
- Record timezone, date, tool name, tool version, algorithm, and collector in the manifest header or case notes.

The rule about storing the manifest separately is practical. If a file and its hash live in the same writable folder, an attacker or a careless user could change both. A separate output directory, ideally on different media, makes that harder. See [[Evidence-Storage]] for storage controls.

> [!important]+ Integrity limit
>
> A manifest that matches a file set supports integrity at the time of verification. It does not prove the files were relevant, complete, or authentic. Completeness requires a documented collection scope. Authenticity requires linkage to a source.

## Step-by-Step Procedure

1. Write the case header in your notes: case number, item number, collector, date, time, timezone, tool versions.
2. Hash all twelve originals with `sha256sum` and save the output to `lab_output`.
3. Add metadata columns to the manifest using a Python script.
4. Inspect the manifest and confirm it has twelve data rows.
5. Compute a hash of the manifest file itself and record it. This is a hash of a derived record, not of evidence.
6. Change one file in `lab_working/manifest_set_test` by appending a single word.
7. Verify the working set against the manifest. Expect one mismatch.
8. Identify the mismatched file by its identifier, not only by its name.
9. Write an interpretation that separates the observed mismatch from possible causes.
10. Restore the clean working set from the originals if you want a second practice run.

## Commands and Code

Hash all originals into a manifest. Validation label for command syntax: standard coreutils. Output shown is illustrative.

```bash
cd ~/forensics_lab/lab_original/manifest_set
sha256sum item_*.txt > ~/forensics_lab/lab_output/raw_hashes.txt
```

Purpose: compute SHA-256 digests for all files and write them to one text file. The `item_*.txt` pattern expands to all twelve files in sorted order. Expected output is empty on screen. Expected file content is twelve lines, each with a 64-character digest, two spaces, and a file name. Limitation: the default output uses relative file names. If you move the manifest, the paths no longer point to the files. For a portable manifest use absolute paths or store the base directory in the header.

Build a richer JSON manifest with Python. Validation label: `NOT_TESTED`.

```python
#!/usr/bin/env python3
"""Build a JSON hash manifest with custody metadata.

Objective: produce a manifest that binds identifiers, paths, sizes, and
SHA-256 values, with a header describing the collection context.
Dependencies: Python 3.11 or later, standard library only.
Installation: no extra packages.
"""
import hashlib
import json
from datetime import datetime, timezone
from pathlib import Path

BASE = Path.home() / "forensics_lab" / "lab_original" / "manifest_set"
OUTPUT = Path.home() / "forensics_lab" / "lab_output" / "E-0001_manifest.json"
CASE = "CASE-2026-TRAIN-02"
ITEM = "E-0001"
CHUNK = 65536


def digest(path: Path) -> str:
    """Return the SHA-256 digest of a file read in fixed blocks."""
    hasher = hashlib.sha256()
    with path.open("rb") as handle:
        for block in iter(lambda: handle.read(CHUNK), b""):
            hasher.update(block)
    return hasher.hexdigest()


def main() -> None:
    """Write a manifest with a header and one record per file."""
    files = sorted(BASE.glob("item_*.txt"))
    header = {
        "case_number": CASE,
        "item_number": ITEM,
        "collector": "learner",
        "collection_date": "2026-11-27",
        "collection_time_utc": datetime.now(timezone.utc).isoformat(),
        "timezone": "UTC+00:00",
        "acquisition_method": "synthetic file generation in isolated VM",
        "tool_name": "Python hashlib",
        "tool_version": "Python 3.11 standard library",
        "hash_algorithm": "sha256",
        "verification_status": "baseline_recorded",
        "storage_location": str(BASE),
    }
    records = []
    for index, path in enumerate(files, start=1):
        records.append({
            "sequence": index,
            "full_reference": f"{CASE}/{ITEM}/E-0001-{index:02d}",
            "file_name": path.name,
            "size_bytes": path.stat().st_size,
            "hash_value": digest(path),
        })
    payload = {"header": header, "records": records}
    OUTPUT.write_text(json.dumps(payload, indent=2) + "\n", encoding="utf-8")


if __name__ == "__main__":
    main()
```

Structure and key functions: `digest` reads in 64 KiB blocks and returns a hexadecimal string. `main` collects metadata into a header dictionary and iterates over sorted files to build records. The full reference uses zero-padded sub-item numbers. Execution: run `python3 build_manifest.py`. Expected output is a new JSON file. Interpretation: each record is one row of custody data. Error handling: a missing source file raises an error. Evidence-integrity implications: the script only reads the original directory and writes to `lab_output`. Limitations: no digital signature, no schema validation, and no detection of extra files that are not in the manifest. A real tool would also flag unexpected files. See [[Hash-Verification]] for verification logic.

Change one working file to simulate a later alteration.

```bash
printf 'changed\n' >> ~/forensics_lab/lab_working/manifest_set_test/item_07.txt
```

Purpose: append one line to a working copy. Expected output is empty. This writes only to the working directory. Limitation: this step is a controlled lab action. Never append to original evidence.

Verify the working set against the raw manifest.

```bash
cd ~/forensics_lab/lab_working/manifest_set_test
sha256sum -c ~/forensics_lab/lab_output/raw_hashes.txt
```

Purpose: recompute digests and compare with recorded values. Expected output: eleven lines ending in `OK` and one line ending in `FAILED` for `item_07.txt`. Interpretation: the failed line identifies a file whose bytes differ from the baseline. The command does not say why. Privileges: none. Common error: `FAILED open or read` means the path in the manifest does not resolve from the current directory, which is why this step changes into the working folder first.

## Expected Output

- `raw_hashes.txt` contains twelve lines with 64-character digests.
- The JSON manifest contains a header and twelve records.
- Verification of the untouched originals produces twelve `OK` lines.
- Verification of the working set produces eleven `OK` lines and one `FAILED` line.
- Your notes record the case header, both methods, and the mismatch identifier.

All digest values are illustrative because each learner generates slightly different text. Do not copy example digests into your report.

## Technical Explanation

A manifest turns isolated hash values into a usable record. The hash function itself is simple: it reads bytes and produces a fixed-length digest. The custody value comes from the surrounding fields. An identifier links the digest to an item. A size gives a quick sanity check. A tool name and version make the computation reproducible. A date and timezone anchor it in time. A storage location tells a reviewer where to find the item.

SHA-256 belongs to the SHA-2 family specified in FIPS 180-4. It produces 256 bits. The chance that two different inputs produce the same digest is negligible for practical evidence work. That statement is about collision resistance, not about authenticity. An attacker who controls a file can compute its hash and place that hash in a manifest. A hash chain is only as trustworthy as the process that recorded the first entry.

The two methods in this lab teach different lessons. `sha256sum` is fast and standard. It writes a simple text format that `-c` can read. The Python script shows how the same computation fits into a structured record. It also shows the reading pattern: open in binary mode, read fixed blocks, update the hash object. That pattern matters for large images where loading the whole file into memory is impossible.

Storing the manifest separately is a control against a common failure. If evidence and its hash sit in the same folder, changing the evidence and updating the hash takes the same effort. Separate storage, restricted access, and an audit trail raise that cost. These ideas connect to [[Digital-Evidence-Audit-Trails]] and to the transfer controls in [[Evidence-Transfer]].

## Evidence Interpretation

Observation: "Verification reported `FAILED` for `E-0001-07` in the working set. All other sub-items reported `OK`." This is measured output.

Interpretation: "At least one byte in the working copy of `E-0001-07` differs from the bytes recorded in the baseline manifest." This is supported. It is limited to the working copy.

Unsupported conclusion: "Someone deliberately altered the file." The lab author altered it, but the verification output alone does not show intent or actor. In a real case, intent requires separate evidence. Do not record it here.

Assumption to avoid: "The original is authentic because the manifest matched it." The manifest was built from the originals. A self-reference of that kind is expected. It proves consistency, not authenticity.

## Alternative Explanations

For the single `FAILED` result, plausible explanations include:

- The intended lab change. This is the correct explanation in this exercise.
- A wrong working directory. `sha256sum -c` resolves paths relative to the current directory. A mismatch in location can produce `FAILED open or read` rather than a digest mismatch.
- A copy that failed partway. The working copy might be incomplete rather than altered. Compare file sizes as a second check.
- Encoding or line-ending conversion. A tool that rewrites text can change byte sequences without changing visible words.
- A manifest built from the wrong folder. If the baseline came from the working set, the detection result would reverse.

For a set where every file matches, alternative explanations still exist. Both sets could have been generated from the same source after the manifest was written. The manifest could describe a different item set that happens to share names. These are reasons to keep collection notes alongside the manifest.

## Validation Procedure

1. Confirm the manifest has exactly twelve records. Run `python3 -m json.tool E-0001_manifest.json` and count rows, or use `jq '.records | length'`.
2. Re-verify the untouched originals against `raw_hashes.txt`. Expect twelve `OK` lines.
3. Confirm the mismatch is limited to the working copy by hashing the original `item_07.txt` again and comparing with the manifest.
4. Confirm the manifest file itself has a recorded hash in your notes.
5. Confirm the original directory still lacks write permission.
6. Confirm all wiki links in your notes point to notes in this domain inventory. Use path text for other domains.

Record each check result as pass or fail. Do not mark the lab complete if a check fails.


## Verification

Verify the evidence identifier, source hash, acquisition method and tool version before analysis. Recalculate the working-copy hash and compare it with the recorded value. Confirm that output artifacts were written to the working directory and not to the evidence image. Record each command and its observed output. A successful lab produces the expected output and a consistent evidence trail.

## Limitations

This lab uses small text files. It does not test multi-gigabyte images, partial reads, or damaged media. It does not cover hash algorithms other than SHA-256, and it does not cover collision attacks, which are not realistic for this algorithm in a training exercise.

The manifest has no signature. Anyone who can write to `lab_output` can change it. A production system adds access control, an append-only log, and often a digital signature. This lab teaches the data model, not the full control set.

Detection is limited to files listed in the manifest. A new file added to the working set would not appear in `sha256sum -c` output. A complete verification also checks for unexpected files by listing the directory and comparing with the manifest. That step is left as an exercise.


## Troubleshooting

A hash mismatch means the copy is not verified. Stop analysis, preserve both hashes, and document the discrepancy. A missing identifier means the chain is broken; create a corrective record that references the original entry.

## Cleanup Instructions

1. Keep the manifest, raw hash file, and notes. They are the derived output of the lab.
2. Leave the original set read-only. Do not delete it if you plan to repeat the verification exercise.
3. Restore the clean working copy by copying the original set over the test folder only if you want a fresh run. Do not restore into `lab_original`.
4. Do not upload any lab file to a public service. The files are synthetic, but the habit of keeping evidence local is part of the discipline.
5. Shut down the virtual machine cleanly.

No destructive command is required. The controlled modification affected only a synthetic working copy.

## Review Questions

1. Why must the manifest record a tool name and version beside the hash value?
2. What extra information does a JSON manifest provide over a plain `sha256sum` output file?
3. Why should the manifest be stored outside the evidence directory?
4. What does a `FAILED open or read` message mean, and how does it differ from a digest mismatch?
5. Name three alternative explanations for a digest mismatch.
6. Why does a self-consistent manifest not prove authenticity?
7. What check would reveal a file added after the manifest was created?

## References

- [Guidelines for Evidence Collection and Archiving (RFC 3227)](https://www.rfc-editor.org/rfc/rfc3227) — D. Brezinski and T. Killalea, IETF. February 2002. Accessed 2026-11-27.
- [NIST SP 800-86: Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Historical guidance. Accessed 2026-11-27.
- [ISO/IEC 27037:2012: Guidelines for identification, collection, acquisition and preservation of digital evidence](https://www.iso.org/standard/44381.html) — ISO/IEC. 2012. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
