---
title: Evidence Transfer Lab
aliases:
  - Evidence Custody Transfer Lab
tags:
  - digital-forensics
  - chain-of-custody
  - transfer
  - lab
type: lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Module 02 Chain of Custody
difficulty: beginner
---

# Evidence Transfer Lab

> [!info]+ Key idea
>
> A custody transfer is a handover of evidence from one named custodian to another, recorded at the moment it happens. In this lab you simulate two transfers of a synthetic item and keep a continuous log that shows who held it, when, and with what hash value.

## Lab Title

Evidence Transfer Lab: documenting handovers between custodians with hash verification.


## Objective

The objective of this lab is to practice evidence transfer on a prepared evidence set. The learner applies the documented procedure, records each step, and explains what the result supports. Completion requires the expected evidence artifacts and a written statement of limitations.

## Difficulty

Beginner. You need basic file commands and the ability to follow a numbered procedure. The lab is about records, not complex tooling.

## Estimated Completion Time

90 to 120 minutes. The time covers setup, two transfers, verification at each step, and the written custody log.

## Learning Objectives

After finishing this lab you can:

1. Explain what a custody transfer records and why it matters.
2. Name the minimum fields required on a transfer entry.
3. Perform a handover without changing the evidence.
4. Verify a hash at the moment of transfer.
5. Keep a continuous custody log across more than one custodian.
6. Explain how a missing transfer entry weakens the chain of custody.
7. Separate an observed handover from assumptions about the item's history.


## Prerequisites

Understanding of digital evidence and integrity. Read `[[Evidence-Integrity]]` and the hashing notes before starting.

## Background Scenario

A synthetic case moves through two handovers. The item is a small text file that stands in for a sealed evidence bag. The first custodian, referred to as Custodian A, collects the item and hashes it. Custodian A hands it to Custodian B for examination. Custodian B returns it to Custodian A for storage.

In a real case, a break in this record can raise doubts. A reviewer may ask who held the item between two timestamps, where it was stored, and whether it changed. The lab teaches the habit of recording each handover before it happens and verifying the hash at the handover point.

The case and both custodians are fictional. The file contains generated text only. You play both roles inside one virtual machine, but the record names the roles separately. That separation is the point.

> [!warning]+ Scope warning
>
> Use only the synthetic file you create. Do not transfer real files between real people as part of this exercise. Do not record real names or personal details in the log; use the fictional role labels.

## Evidence Description

The evidence item is one text file named `transfer_item.txt` with three invented lines. It represents a sealed digital item. Its identifier is `E-0003-01` within case `CASE-2026-TRAIN-04` and item `E-0003`.

Properties:

- Format: UTF-8 text.
- Size: roughly 130 bytes.
- Original location: `lab_original`.
- Travel location: a temporary `lab_transfer` folder used to represent the handover.
- Hash algorithm: SHA-256.

The item never changes content in this lab. The only thing that changes is custody. The hash at each handover must equal the baseline hash. If it does not, you stop and record the failure before proceeding.

## Evidence Identifiers

Every transfer entry must name the item by its full reference: `CASE-2026-TRAIN-04/E-0003/E-0003-01`. The file name alone is not enough because names can be copied. The role labels `Custodian A` and `Custodian B` stand in for named people in a real record. A real form uses full legal names and signatures.

The transfer entry uses a sequence number so entries stay ordered. Sequence 1 is collection by Custodian A. Sequence 2 is the handover to Custodian B. Sequence 3 is the return to Custodian A. Sequence numbers prevent a reviewer from reordering entries without noticing.

Do not include conclusions in an identifier. Do not call the item `suspicious_file`. Call it `E-0003-01`. The conclusion belongs in the analysis section, if the evidence supports one.

## Authorization and Scope

The academy grants authorization through the exercise brief. The scope covers one generated file in one virtual machine and three documented custody events. Permitted actions are file creation, hashing, copying into a transfer folder, and writing a transfer log.

The authorization does not cover real transfers, real signatures, or any external system. Role-play only. Never use a real person's name or identifier in the practice log.

Stop if the hash changes at a handover. Do not continue the exercise as if nothing happened. Record the observed failure and report it to the coordinator. This habit is more valuable than completing the lab.

## Required Software

- Ubuntu 24.04 virtual machine, isolated after setup.
- Coreutils: `sha256sum`, `cp`, `mkdir`, `chmod`, `stat`.
- Python 3.11 or later for a small log writer.
- A text editor such as `nano`.
- Optional: `jq` for reading the JSON transfer log.

No commercial tool is needed. The lab focuses on the record, not on specialized software.

## Tool Versions

Record observed versions in your notes. Use the table as a baseline.

| Tool | Baseline version | Check command |
|---|---|---|
| `sha256sum` | coreutils 9.x | `sha256sum --version` |
| Python | 3.11 or later | `python3 --version` |
| Ubuntu | 24.04 LTS | `cat /etc/os-release` |
| `jq` | 1.6 or later | `jq --version` |

Write the observed values into the case notes. The transfer record should identify the tool that produced each hash value.

## Lab Architecture

The lab uses one evidence directory, one transfer directory, and one log file. Each handover writes a new log entry.

```mermaid
flowchart TD
 A["lab_original evidence"] --> B["Sequence 1 collection by A"]
 B["Sequence 1 collection by A"] --> C["lab_transfer handover folder"]
 C["lab_transfer handover folder"] --> D["Sequence 2 transfer A to B"]
 D["Sequence 2 transfer A to B"] --> E["Sequence 3 return B to A"]
 B["Sequence 1 collection by A"] --> F["transfer_log.json"]
 D["Sequence 2 transfer A to B"] --> F["transfer_log.json"]
 E["Sequence 3 return B to A"] --> F["transfer_log.json"]
```

The diagram shows that every custody event writes to the same log. The evidence file stays in `lab_original` as the baseline. The transfer folder represents the location where a handover is confirmed. In a real case the item itself moves, not a copy. Here a copy keeps the original safe while still letting you practice the record. See [[Evidence-Transportation]] for the physical controls that apply outside a lab.

## Dataset Source

The file is generated by you with a text editor or `printf`. It has no external source. This keeps licensing simple and guarantees no real private data.

If a coordinator supplies a synthetic corpus for a later exercise, record the source and license before starting. This lab does not rely on any downloaded dataset.

## Dataset Licensing Information

The generated file is your own work under a permissive training license. The license permits local copying, hashing, and role-play transfer. It does not cover real data, and none is present.

Write in your notes: "Synthetic file created by the learner. Permissive training use. No third-party content." That line records the dataset source and license as required. For a public corpus substitute, check the corpus license at its source page and record it there instead.

## Setup Instructions

1. Create directories.

```bash
mkdir -p ~/forensics_lab/lab_original/transfer_case ~/forensics_lab/lab_transfer ~/forensics_lab/lab_output
```

Expected output is empty.

2. Create the synthetic item.

```bash
printf 'Exercise CASE-2026-TRAIN-04.\nSynthetic transfer item.\nNo real data.\n' \
  > ~/forensics_lab/lab_original/transfer_case/transfer_item.txt
```

Expected output is empty.

3. Protect the original and record its baseline hash.

```bash
chmod a-w ~/forensics_lab/lab_original/transfer_case/transfer_item.txt
sha256sum ~/forensics_lab/lab_original/transfer_case/transfer_item.txt
```

Expected output from the second command is one 64-character digest. Record it as the baseline.

4. Create the empty transfer log.

```bash
printf '[]\n' > ~/forensics_lab/lab_output/transfer_log.json
```

Expected output is empty. The file initially holds an empty JSON array.


## Safety Requirements

Use the isolated lab network and the supplied synthetic evidence. Do not connect the lab to a production network. Do not run commands on the host or on a device that contains private data. Keep the original evidence read-only and analyze only the verified working copy. Replace placeholder paths, hashes and versions with values observed in your lab. Never alter a hash manifest after creation; create a new record if a correction is needed.

## Evidence Preservation Instructions

- Hash the item before the first handover. The baseline is the reference for every later entry.
- Do not write to the original file at any point. The transfer folder holds copies used to represent handovers.
- Record each handover before the next one. Do not reconstruct the log at the end from memory.
- Record date, time, timezone, custodian names or roles, location, hash value, and reason for transfer.
- Keep the log in `lab_output`, separate from the evidence directory.
- Hash the log after each write and record that value in your notes.

The last rule is a small version of the audit trail described in [[Digital-Evidence-Audit-Trails]]. If the log changes without a new entry, the hash of the log will differ from the recorded value.

> [!important]+ Transfer principle
>
> A transfer record shows continuity of custody. It does not prove the item was authentic when collected. See [[Hash-Verification]] for the limits of a matching hash.

## Step-by-Step Procedure

1. Write the case header with case number, item number, collector, date, time, and timezone.
2. Create sequence 1: Custodian A collects the item. Record baseline hash, location, and role.
3. Copy the item into `lab_transfer` and verify its hash.
4. Create sequence 2: transfer from Custodian A to Custodian B. Record the reason as "examination". Verify hash at handover.
5. Copy the item back to the original-side folder and verify the hash.
6. Create sequence 3: return from Custodian B to Custodian A. Record reason as "storage". Verify hash at handover.
7. Hash the transfer log and record that value.
8. Review the log for gaps: every interval must have a named custodian and a location.
9. Write a short interpretation that separates the observed handovers from assumptions about the item's past.
10. Answer the review questions.

## Commands and Code

Copy and verify for a handover. Standard coreutils.

```bash
cp -p ~/forensics_lab/lab_original/transfer_case/transfer_item.txt \
      ~/forensics_lab/lab_transfer/transfer_item.txt
sha256sum ~/forensics_lab/lab_transfer/transfer_item.txt
```

Purpose: place a copy in the handover folder and verify its digest. `-p` preserves timestamps where the filesystem allows. Expected output: one digest line that matches the baseline. Limitation: this simulates a handover; a real transfer moves the sealed item, not a copy.

Append transfer entries with Python. Validation label: `NOT_TESTED`.

```python
#!/usr/bin/env python3
"""Append custody transfer entries to a JSON log.

Objective: keep a continuous, ordered record of handovers with hash checks.
Dependencies: Python 3.11 standard library.
Installation: no extra packages.
"""
import hashlib
import json
from pathlib import Path

LOG = Path.home() / "forensics_lab" / "lab_output" / "transfer_log.json"
ORIGINAL = (
    Path.home() / "forensics_lab" / "lab_original" / "transfer_case" / "transfer_item.txt"
)


def digest(path: Path) -> str:
    """Return the SHA-256 digest of a file."""
    hasher = hashlib.sha256()
    with path.open("rb") as handle:
        for block in iter(lambda: handle.read(65536), b""):
            hasher.update(block)
    return hasher.hexdigest()


def append(sequence: int, from_role: str, to_role: str, reason: str, location: str) -> None:
    """Add one transfer entry to the log."""
    entries = json.loads(LOG.read_text(encoding="utf-8"))
    entries.append({
        "sequence": sequence,
        "full_reference": "CASE-2026-TRAIN-04/E-0003/E-0003-01",
        "from_custodian": from_role,
        "to_custodian": to_role,
        "date": "2026-11-27",
        "timezone": "UTC+00:00",
        "reason": reason,
        "location": location,
        "hash_algorithm": "sha256",
        "hash_value": digest(ORIGINAL),
        "verification_status": "verified_at_handover",
    })
    LOG.write_text(json.dumps(entries, indent=2) + "\n", encoding="utf-8")


def main() -> None:
    """Write the three transfer events in this exercise."""
    append(1, "none", "Custodian A", "collection", "lab_original/transfer_case")
    append(2, "Custodian A", "Custodian B", "examination", "lab_transfer")
    append(3, "Custodian B", "Custodian A", "storage", "lab_original/transfer_case")


if __name__ == "__main__":
    main()
```

Structure and key functions: `digest` reads the file in binary blocks. `append` loads the current log, adds one entry, and writes it back. `main` calls `append` three times in order. Execution: `python3 transfer_log.py`. Expected output is a JSON array with three objects. Interpretation: each object is one custody event. Error handling: a malformed log raises a JSON error. Evidence-integrity implications: the script reads the original and writes only to `lab_output`. Limitations: the script does not prevent duplicate sequence numbers, does not enforce that hash values match, and does not sign entries. A production system uses an append-only store. See [[Chain-of-Custody-Log-Template]] for the human-readable form of this record.

Verify the log hash.

```bash
sha256sum ~/forensics_lab/lab_output/transfer_log.json
```

Expected output is one digest. Record it in your notes. Interpretation: a later change to the log will produce a different digest.

## Expected Output

- Baseline hash recorded before sequence 1.
- Working copy hash equals the baseline at every handover.
- `transfer_log.json` contains three entries with sequence numbers 1, 2, and 3.
- Each entry names a from-role, a to-role, a reason, a location, an algorithm, a value, and a verification status.
- The log hash is recorded in your notes.
- Your interpretation separates handover observations from assumptions about the item's earlier history.

All digest values are illustrative because each learner creates slightly different content.

## Technical Explanation

Chain of custody is continuity of control. A record must answer four questions for every period: who had the item, where it was, why it moved, and what state it was in. The state is captured with a hash. The other answers come from the log fields.

Sequence numbers matter because custody is an ordered process. A reviewer needs to see that collection happened before transfer and transfer happened before storage. Without sequence numbers, a log written later could be rearranged. With them, a gap or an out-of-order entry is visible.

Hash verification at a handover is a checkpoint. It does not prove the custodian did nothing. It shows that the bytes at the checkpoint match the bytes recorded earlier. If a custodian changed the item and then restored it exactly, the hash would still match. That is why the log also records access and storage. Hash and access records answer different questions.

The lab uses role labels instead of real names. A real transfer form requires full names, signatures, and often a witness. The fictional labels keep the exercise safe while preserving the structure. The transfer form template in [[Evidence-Transfer-Form-Template]] shows the full field set used in practice.

The return transfer in sequence 3 is as important as the first two. Custody does not end when examination finishes. The item must return to storage with a new entry. A common failure is to record the outgoing transfer but forget the return, leaving a gap that a reviewer will question. This failure is explored in [[Chain-of-Custody-Failures]].

## Evidence Interpretation

Observation: "The log contains three entries. Each hash value equals the baseline value recorded at collection." This is measured.

Interpretation: "The record shows continuous custody from Custodian A to Custodian B and back to Custodian A, with no observed change in the item's bytes at the recorded checkpoints." This is supported by the log and the hashes.

Unsupported conclusion: "No one accessed the item between checkpoints." The log records custody, not every possible access. A hidden access that leaves bytes unchanged would not appear.

Assumption to avoid: "The item was authentic when Custodian A collected it." The baseline hash describes the collected bytes. It does not establish where those bytes came from. That requires source documentation, which this lab does not provide.

## Alternative Explanations

If a handover hash differs from the baseline, consider:

- The wrong file was copied into the transfer folder. Check the path in the command.
- The copy was incomplete. Compare file sizes and re-copy from the original.
- A text conversion changed line endings or encoding. Use a binary-safe copy on real evidence.
- The baseline was recorded from a different file. Confirm the original path in the collection entry.
- The log entry was written before the verification finished. Check the timestamps in your notes.

If the log has a gap between sequence 1 and sequence 2, consider a missing entry, an entry written out of order, or a transfer that happened without a record. A gap is a custody defect even when hashes match. Do not fill a gap by guessing. Record that the interval is undocumented.

If the log hash differs from the recorded value, the log itself changed. That is a separate problem from the evidence changing. Both must be reported.

## Validation Procedure

1. Confirm `transfer_log.json` is valid JSON with `python3 -m json.tool`.
2. Confirm there are exactly three entries with sequence numbers 1, 2, and 3.
3. Confirm each entry has all required fields: reference, from, to, date, timezone, reason, location, algorithm, value, status.
4. Confirm every recorded hash equals the baseline hash.
5. Re-hash the log and compare with the value in your notes.
6. Confirm the original evidence is still read-only with `stat -c '%A %n' FILE`.
7. Confirm the interpretation section labels observation, interpretation, and assumption separately.
8. Confirm wiki links resolve to notes in this domain inventory. Use path text for other domains.

Resolve any failed check before you finish.


## Verification

Verify the evidence identifier, source hash, acquisition method and tool version before analysis. Recalculate the working-copy hash and compare it with the recorded value. Confirm that output artifacts were written to the working directory and not to the evidence image. Record each command and its observed output. A successful lab produces the expected output and a consistent evidence trail.

## Limitations

This lab simulates transfers with copies inside one machine. It does not test shipping, sealed containers, tamper-evident tape, or chain-of-custody across organizations. It does not test multiple custodians at once or a split of one item into sub-items. It does not cover legal requirements for signatures, which vary by jurisdiction.

The log writer does not enforce append-only behavior. A user with write access can edit past entries. A real evidence management system adds access control and an immutable audit trail. See [[Evidence-Management-Systems]] for that context.

The item is a small text file, so hashes compute instantly. A full disk image takes minutes to hours, and the handover procedure must account for that time. The record must show when the hash was computed and when the handover completed.


## Troubleshooting

A hash mismatch means the copy is not verified. Stop analysis, preserve both hashes, and document the discrepancy. A missing identifier means the chain is broken; create a corrective record that references the original entry.

## Cleanup Instructions

1. Keep the transfer log and notes. They are the derived output.
2. Leave the original evidence read-only in `lab_original`.
3. Remove the transfer-folder copy only after you have recorded all three entries. It is a synthetic copy.
4. Do not publish any lab file. The labels are fictional, but the habit of keeping records local matters.
5. Shut down the virtual machine cleanly.

No destructive action touches the original. The only writes were to derived records and synthetic copies.

## Review Questions

1. Name four fields that must appear on every transfer entry.
2. Why do transfer entries need sequence numbers?
3. What does a matching hash at a handover prove, and what does it not prove?
4. Why is the return transfer as important as the outgoing transfer?
5. How should you record an undocumented interval between two entries?
6. Give two explanations for a hash mismatch at a handover before considering misconduct.
7. Why does a hash of the transfer log matter if the evidence hash already matches?

## References

- [Guidelines for Evidence Collection and Archiving (RFC 3227)](https://www.rfc-editor.org/rfc/rfc3227) — D. Brezinski and T. Killalea, IETF. February 2002. Accessed 2026-11-27.
- [NIST SP 800-86: Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Historical guidance. Accessed 2026-11-27.
- [ISO/IEC 27037:2012: Guidelines for identification, collection, acquisition and preservation of digital evidence](https://www.iso.org/standard/44381.html) — ISO/IEC. 2012. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
