---
title: Custody Error Lab
aliases:
  - Chain of Custody Error Detection Lab
tags:
  - digital-forensics
  - chain-of-custody
  - errors
  - lab
type: lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Module 02 Chain of Custody
difficulty: intermediate
---

# Custody Error Lab

> [!info]+ Key idea
>
> A custody error is a gap or inconsistency in the record of an item's handling. In this lab you inspect a deliberately flawed synthetic custody record, identify each defect, and document it without repairing the history or hiding the problem.

## Lab Title

Custody Error Lab: detecting and documenting defects in a synthetic chain-of-custody record.


## Objective

The objective of this lab is to practice custody error on a prepared evidence set. The learner applies the documented procedure, records each step, and explains what the result supports. Completion requires the expected evidence artifacts and a written statement of limitations.

## Difficulty

Intermediate. You should understand hashing and basic custody fields from the earlier labs in this folder. The challenge is reasoning about records, not running complex tools.

## Estimated Completion Time

120 to 150 minutes. The time covers setup, inspection of four seeded defects, an impact assessment, and a written findings report.

## Learning Objectives

After finishing this lab you can:

1. Define a custody error and distinguish it from an evidence change.
2. Detect a missing transfer entry, an ambiguous timezone, a hash mismatch, and an inconsistent identifier.
3. Explain how each defect affects the reliability of the record.
4. Document a defect without rewriting the history.
5. Separate observation from interpretation when reporting an error.
6. Describe how to prevent common custody defects.
7. State the limits of a record review for proving what actually happened.


## Prerequisites

Understanding of digital evidence and integrity. Read `[[Evidence-Integrity]]` and the hashing notes before starting.

## Background Scenario

A training coordinator gives you a synthetic custody package for review. The package contains a small evidence file, a baseline hash, and a transfer log. Unknown to you at the start, the package contains four seeded defects that are typical of real casework: one missing transfer entry, one timestamp without a timezone, one hash value that does not match the file, and one sub-item identifier that is inconsistent with the case scheme.

Your task is to audit the package and report each defect. You do not correct the log. You do not recalculate a value and quietly replace the recorded one. You report the defect, state what it means, and state what it does not mean.

> [!warning]+ Ethical boundary
>
> This lab teaches detection and documentation of errors. It does not teach how to hide, excuse, or falsify a custody record. Never alter a real record to make a defect disappear. Never backdate an entry. In a real case, report the defect to the responsible authority.

The case and all records are fictional. The file contains generated text only. You work in an isolated virtual machine.

## Evidence Description

The package contains:

- `audit_item.txt`: a synthetic text file with three invented lines.
- `baseline.json`: a record that claims a SHA-256 value for the file.
- `transfer_log.json`: a log with several custody entries.
- `case_notes.txt`: short notes written by the fictional collector.

The full reference should be `CASE-2026-TRAIN-05/E-0004/E-0004-01`. One entry in the log uses a different reference, which is one of the seeded defects.

The original file lives in `lab_original`. The package records live in `lab_output/review_package`. You create both during setup so you control the exact content. You never write to the original after setup.

## Evidence Identifiers

The correct identifier scheme uses three levels: case, item, sub-item. For this lab the correct full reference is `CASE-2026-TRAIN-05/E-0004/E-0004-01`.

One log entry will use `CASE-2026-TRAIN-05/E-0004/ITEM-01` instead. That is inconsistent because the sub-item field follows a different pattern. It may still refer to the same file, but a reviewer cannot be sure without more evidence. Record the inconsistency as observed. Do not silently normalize it.

Identifiers are neutral labels. A defect in an identifier is a record problem, not proof that the wrong file was handled. Keep that distinction throughout the lab.

## Authorization and Scope

The academy grants authorization through the exercise brief. The scope covers one generated file and three generated record files in one virtual machine. Permitted actions are generation, hashing, reading, comparison, and writing a findings report in `lab_output`.

The lab deliberately seeds defects in synthetic records. This is allowed because no real case relies on them. On real records, you must never introduce a defect. The authorization does not cover modifying a real log, backdating an entry, or changing a recorded hash to hide a mismatch.

Stop and report if you discover a defect that you did not seed during setup. An unexpected defect may mean the setup ran in the wrong directory.

## Required Software

- Ubuntu 24.04 virtual machine, isolated after setup.
- Coreutils: `sha256sum`, `mkdir`, `printf`, `chmod`, `stat`.
- Python 3.11 or later for reading and comparing JSON.
- A text editor such as `nano`.
- Optional: `jq` for manual JSON inspection.

No forensic suite is required. The lab is a record audit, not a disk examination.

## Tool Versions

Record observed versions in your notes. Use the table as a baseline.

| Tool | Baseline version | Check command |
|---|---|---|
| `sha256sum` | coreutils 9.x | `sha256sum --version` |
| Python | 3.11 or later | `python3 --version` |
| Ubuntu | 24.04 LTS | `cat /etc/os-release` |
| `jq` | 1.6 or later | `jq --version` |

The audit must state which tool computed the comparison hash. Without that, another reviewer cannot reproduce the check.

## Lab Architecture

The lab has a setup phase and an audit phase. Setup seeds the defects. Audit finds them.

```mermaid
flowchart TD
 A["Setup: create synthetic file and records"] --> B["Seed four record defects"]
 B["Seed four record defects"] --> C["Audit: hash and compare"]
 C["Audit: hash and compare"] --> D["Read log for gaps"]
 D["Read log for gaps"] --> E["Check timezone fields"]
 E["Check timezone fields"] --> F["Check identifier scheme"]
 F["Check identifier scheme"] --> G["Findings report in lab_output"]
```

The diagram separates creation from review. In real casework these phases are also separate. The person who collects evidence should not be the only person who reviews the record. Independence reduces the chance that a defect is overlooked.

## Dataset Source

The dataset is generated by you. You write the file and the records with a script. No external dataset is used, so there is no third-party license to manage.

For later practice, a coordinator may supply a synthetic case package from a public project. Record its source and license before use. This lab does not depend on public data.

## Dataset Licensing Information

All generated content is your own work under a permissive training license. The license permits local hashing, reading, and review. It does not cover real data, and none is present.

Record in your notes: "Synthetic audit package created by the learner. Permissive training use. No third-party content." This line satisfies the dataset source and license requirement. If you substitute a public corpus, record its actual license from the source page.

## Setup Instructions

1. Create directories.

```bash
mkdir -p ~/forensics_lab/lab_original/audit_case \
         ~/forensics_lab/lab_output/review_package
```

Expected output is empty.

2. Create the synthetic file.

```bash
printf 'Exercise CASE-2026-TRAIN-05.\nSynthetic audit item.\nNo real data.\n' \
  > ~/forensics_lab/lab_original/audit_case/audit_item.txt
chmod a-w ~/forensics_lab/lab_original/audit_case/audit_item.txt
```

Expected output is empty.

3. Compute the real hash and save it for the audit script.

```bash
sha256sum ~/forensics_lab/lab_original/audit_case/audit_item.txt
```

Record the printed digest. You will use it to seed the wrong-value defect.

4. Create the flawed baseline and log with a script. Validation label: `NOT_TESTED`.

```python
#!/usr/bin/env python3
"""Seed a synthetic custody package with four known record defects.

This script is for an authorized training lab only. It creates fictional
records. It never modifies real evidence and never hides a defect.
"""
import json
from pathlib import Path

ORIGINAL = (
    Path.home() / "forensics_lab" / "lab_original" / "audit_case" / "audit_item.txt"
)
OUT = Path.home() / "forensics_lab" / "lab_output" / "review_package"
REAL_HASH = "PLACEHOLDER_REPLACE_WITH_REAL_DIGEST"


def main() -> None:
    """Write a baseline and log with seeded defects."""
    OUT.mkdir(parents=True, exist_ok=True)
    size = ORIGINAL.stat().st_size

    baseline = {
        "full_reference": "CASE-2026-TRAIN-05/E-0004/E-0004-01",
        "file_name": "audit_item.txt",
        "size_bytes": size,
        "hash_algorithm": "sha256",
        "recorded_value": REAL_HASH[:-1] + "0",  # defect 3: wrong digest value
        "verification_status": "baseline_recorded",
    }
    (OUT / "baseline.json").write_text(
        json.dumps(baseline, indent=2) + "\n", encoding="utf-8"
    )

    log = [
        {
            "sequence": 1,
            "full_reference": "CASE-2026-TRAIN-05/E-0004/E-0004-01",
            "from_custodian": "none",
            "to_custodian": "Custodian A",
            "date": "2026-11-27",
            "time": "09:00",
            "timezone": "UTC+00:00",
            "reason": "collection",
            "location": "lab_original/audit_case",
        },
        {
            "sequence": 2,
            "full_reference": "CASE-2026-TRAIN-05/E-0004/ITEM-01",  # defect 4
            "from_custodian": "Custodian A",
            "to_custodian": "Custodian B",
            "date": "2026-11-27",
            "time": "10:30",
            "timezone": "",  # defect 2: missing timezone
            "reason": "examination",
            "location": "lab_transfer",
        },
        # defect 1: no sequence 3 for the return to Custodian A
    ]
    (OUT / "transfer_log.json").write_text(
        json.dumps(log, indent=2) + "\n", encoding="utf-8"
    )
    (OUT / "case_notes.txt").write_text(
        "Synthetic training package. No real data. Four record defects seeded.\n",
        encoding="utf-8",
    )


if __name__ == "__main__":
    main()
```

Objective: create a flawed but fictional record set. Dependencies and installation: Python 3.11 standard library only. Structure: `main` writes three files. Key detail: replace `PLACEHOLDER_REPLACE_WITH_REAL_DIGEST` with the digest from step 3 before running. Expected output: three files in `review_package`. Interpretation: these are derived records, not evidence. Error handling: a missing original raises an error. Integrity implication: the script reads the original but never writes to `lab_original`. Limitations: the seeded defects are obvious by design. Real defects are subtler.

> [!important]+ Framing
>
> Seeding defects is allowed only here because the records are fictional and the exercise is authorized. The purpose is to practice finding and reporting defects. Never seed or conceal a defect in a real case record.


## Safety Requirements

Use the isolated lab network and the supplied synthetic evidence. Do not connect the lab to a production network. Do not run commands on the host or on a device that contains private data. Keep the original evidence read-only and analyze only the verified working copy. Replace placeholder paths, hashes and versions with values observed in your lab. Never alter a hash manifest after creation; create a new record if a correction is needed.

## Evidence Preservation Instructions

- The original file is read-only after setup. Do not write to it.
- The review package is derived output. You may read it freely, but you must not edit it during the audit. Editing it would destroy the defects you are meant to find.
- Save your findings in a new file, not inside the review package.
- Record the tool name, version, date, time, and timezone when you compute the comparison hash.
- If you want a second practice run, regenerate the package from scratch rather than editing the current one.

A real audit preserves the record exactly as received. Any change made by the reviewer must be logged separately. See [[Evidence-Examination-Records]] for examination logging.

## Step-by-Step Procedure

1. Write the case header in your notes. Name the reviewer, date, time, timezone, and tool versions.
2. Compute the SHA-256 of `audit_item.txt` and record it as the audit value.
3. Compare the audit value with `recorded_value` in `baseline.json`. Record the result without changing the file.
4. Read `transfer_log.json` and list the sequence numbers present. Identify missing sequence numbers.
5. Check every `timezone` field. Flag empty or ambiguous values.
6. Check every `full_reference` field against the case scheme. Flag inconsistent patterns.
7. Check each entry for from-role, to-role, reason, and location. Note any additional gaps.
8. For each defect, write: the observed fact, the interpretation, the effect on reliability, and what the defect does not prove.
9. Write a short prevention note for each defect.
10. Hash your findings file and record the value in your notes.

## Commands and Code

Compute the comparison hash.

```bash
sha256sum ~/forensics_lab/lab_original/audit_case/audit_item.txt
```

Purpose: produce an independent hash for comparison. Expected output is one 64-character digest. Interpretation: this is the audit value. Limitation: it describes the current bytes of the original file, not the bytes at any earlier moment.

Audit script with Python. Validation label: `NOT_TESTED`.

```python
#!/usr/bin/env python3
"""Read a synthetic custody package and report record defects read-only.

This script does not modify the package. It prints findings for the reviewer.
"""
import hashlib
import json
from pathlib import Path

ORIGINAL = (
    Path.home() / "forensics_lab" / "lab_original" / "audit_case" / "audit_item.txt"
)
BASE = Path.home() / "forensics_lab" / "lab_output" / "review_package"
EXPECTED_PREFIX = "CASE-2026-TRAIN-05/E-0004/E-0004-"


def digest(path: Path) -> str:
    """Return the SHA-256 digest of a file read in binary blocks."""
    hasher = hashlib.sha256()
    with path.open("rb") as handle:
        for block in iter(lambda: handle.read(65536), b""):
            hasher.update(block)
    return hasher.hexdigest()


def main() -> None:
    """Print four classes of record defect."""
    baseline = json.loads((BASE / "baseline.json").read_text(encoding="utf-8"))
    log = json.loads((BASE / "transfer_log.json").read_text(encoding="utf-8"))
    current = digest(ORIGINAL)

    if baseline["recorded_value"] != current:
        print("DEFECT 3: recorded hash differs from recomputed hash")

    sequences = [entry["sequence"] for entry in log]
    if sequences != list(range(1, max(sequences) + 1)):
        print("DEFECT 1: transfer sequence has a gap")

    for entry in log:
        if not entry.get("timezone"):
            print(f"DEFECT 2: sequence {entry['sequence']} has no timezone")
        if not entry.get("full_reference", "").startswith(EXPECTED_PREFIX):
            print(f"DEFECT 4: sequence {entry['sequence']} has an inconsistent reference")


if __name__ == "__main__":
    main()
```

Structure and key functions: `digest` computes the comparison hash. `main` loads both JSON files and checks four conditions. Execution: `python3 audit_package.py`. Expected output: four lines naming the four defects. Interpretation: each line is a detected record problem. Error handling: malformed JSON raises an error. Integrity implication: the script opens all inputs read-only and writes nothing. Limitations: it checks only the four seeded classes. A real audit needs a fuller checklist, including signatures, access logs, and storage records. See [[Chain-of-Custody-Failures]] for the wider failure taxonomy.

Hash your findings file after writing it.

```bash
sha256sum ~/forensics_lab/lab_output/findings.txt
```

Expected output is one digest. Record it in your notes so later changes to the findings are visible.

## Expected Output

- The recomputed hash differs from `baseline.json` by a small change.
- The transfer log has entries 1 and 2 but no entry 3.
- Sequence 2 has an empty timezone field.
- Sequence 2 uses `ITEM-01` instead of the expected sub-item pattern.
- The audit script prints four defect lines.
- Your findings report contains four entries, each with observation, interpretation, effect, and limits.

The exact printed digest is illustrative because each learner creates slightly different content. Do not copy an example digest.

## Technical Explanation

Custody errors fall into two broad groups. The first group is gaps: a required event is missing from the record. A missing return transfer is a gap. The second group is inconsistencies: an entry exists but a field is wrong, ambiguous, or formatted differently. A missing timezone and an inconsistent identifier are inconsistencies. A hash mismatch can be either a record error or a real evidence change, so it needs careful wording.

The effect of a gap is that custody cannot be traced for part of the timeline. A reviewer cannot say who held the item during the unrecorded interval. The effect of an ambiguous timezone is that the exact time of an event cannot be compared with other records. If one log uses UTC and another uses local time without an offset, a timeline may be wrong by hours. RFC 3227 asks collectors to state the difference between the system clock and UTC and to label each timestamp.

The effect of an inconsistent identifier is doubt about which item the entry describes. It may be a harmless formatting slip, or it may refer to a different item. The record alone cannot decide. The correct response is to report the inconsistency and seek a source document, not to guess.

The effect of a hash mismatch is the most serious because it may mean the evidence changed. But it may also mean the baseline was recorded from the wrong file, the copy was incomplete, or a text conversion altered bytes. The hash result is an observation. "Evidence was altered" is one interpretation among several.

A review of records cannot prove what actually happened. It can only describe what the records say. That limit should appear in every finding. See [[Forensic-Soundness]] in the fundamentals module for the broader principle that conclusions must be supported by reproducible methods and complete records.

## Evidence Interpretation

For each defect, write three labeled statements.

Observation for defect 1: "The log contains events 1 and 2. No event 3 appears." Interpretation: "The record does not document the return of the item to Custodian A." Limit: "This does not prove the return did not happen. It proves only that no entry records it."

Observation for defect 2: "Sequence 2 has an empty timezone field." Interpretation: "The exact time of that handover cannot be placed on a UTC timeline from the record alone." Limit: "This does not prove the event occurred at the wrong time."

Observation for defect 3: "Recomputed SHA-256 differs from `recorded_value`." Interpretation: "The current bytes of the original differ from the bytes described in the baseline record." Limit: "This does not prove when or by whom the difference arose."

Observation for defect 4: "Sequence 2 uses `ITEM-01` while other entries use `E-0004-01`." Interpretation: "The entry does not follow the case identifier scheme." Limit: "This does not prove the wrong item was handled."

## Alternative Explanations

For the missing sequence 3, the return may have happened without a record, the record may have been lost, or the package may be incomplete. For the missing timezone, the collector may have assumed UTC, the tool may have dropped the field, or the entry may have been written by hand. For the hash mismatch, consider a wrong baseline file, an incomplete copy, a text conversion, or a real change. For the inconsistent identifier, consider a typing slip, a different scheme used by another custodian, or a reference to a different item.

For all four defects together, consider a broader explanation: the package was assembled carelessly for training. That is the correct explanation here. In a real case, carelessness would itself be a finding about the process, not a reason to ignore the defects.

Do not propose concealment as an explanation to act on. If a defect suggests deliberate misconduct, report it to the proper authority. Do not attempt to restore, backdate, or overwrite the record.

## Validation Procedure

1. Confirm the original file is still read-only with `stat -c '%A %n' FILE`.
2. Confirm the review package files are unchanged by hashing them and comparing with values you recorded before the audit.
3. Confirm the audit script printed four defect lines. If it printed fewer, check the seeded values.
4. Confirm each finding has observation, interpretation, effect, and limit sections.
5. Confirm no finding states a conclusion that the evidence does not support.
6. Confirm the findings file has its own recorded hash.
7. Confirm wiki links resolve to notes in this domain inventory. Use path text for other domains.

Resolve failed checks before reporting completion.


## Verification

Verify the evidence identifier, source hash, acquisition method and tool version before analysis. Recalculate the working-copy hash and compare it with the recorded value. Confirm that output artifacts were written to the working directory and not to the evidence image. Record each command and its observed output. A successful lab produces the expected output and a consistent evidence trail.

## Limitations

This lab uses four obvious defects in a tiny package. Real custody defects are often subtle, such as a one-hour timezone error, a signature missing from one page, or a storage record with an unclear location. The checklist in this lab is a starting point, not a complete audit method.

The lab does not test cryptographic signing, tamper-evident seals, or cross-organization transfers. It does not cover legal consequences, which depend on jurisdiction. It does not determine whether a defect makes evidence inadmissible. That is a legal question for the proper authority, not a forensic conclusion.

The audit script checks patterns, not meaning. A field can be present and correctly formatted yet still be wrong. Human review remains necessary.


## Troubleshooting

A hash mismatch means the copy is not verified. Stop analysis, preserve both hashes, and document the discrepancy. A missing identifier means the chain is broken; create a corrective record that references the original entry.

## Cleanup Instructions

1. Keep the review package exactly as received. Do not edit it.
2. Keep your findings file and its recorded hash.
3. Leave the original evidence read-only.
4. Do not publish any part of the package. It is synthetic, but the discipline of keeping case material local is part of the lesson.
5. Shut down the virtual machine cleanly.

If you want a second practice run, regenerate a fresh package from setup rather than resetting the current one. That preserves the first audit as a record.

## Review Questions

1. Define a custody error and give two examples from this lab.
2. How does a missing transfer entry differ from a hash mismatch in what it can prove?
3. Why is an empty timezone field more serious than it first appears?
4. What should you do when an identifier does not match the case scheme?
5. List four alternative explanations for a hash mismatch.
6. Why must a reviewer avoid editing the record under audit?
7. What does a record review prove, and what can it never prove?

## References

- [Guidelines for Evidence Collection and Archiving (RFC 3227)](https://www.rfc-editor.org/rfc/rfc3227) — D. Brezinski and T. Killalea, IETF. February 2002. Accessed 2026-11-27.
- [NIST SP 800-86: Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Historical guidance. Accessed 2026-11-27.
- [ISO/IEC 27037:2012: Guidelines for identification, collection, acquisition and preservation of digital evidence](https://www.iso.org/standard/44381.html) — ISO/IEC. 2012. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
