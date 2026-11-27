---
title: Hash Verification Lab
aliases:
  - Evidence Hash Verification Lab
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
difficulty: intermediate
---

# Hash Verification Lab

> [!info]+ Key idea
>
> Verification is the act of recomputing a stored hash and comparing it with a recorded value. In this lab you verify synthetic evidence with three tools, then diagnose a deliberate mismatch using a structured decision process.

## Lab Title

Hash Verification Lab: recomputing and comparing SHA-256 values across tools, with mismatch diagnosis.


## Objective

The objective of this lab is to practice hash verification on a prepared evidence set. The learner applies the documented procedure, records each step, and explains what the result supports. Completion requires the expected evidence artifacts and a written statement of limitations.

## Difficulty

Intermediate. You should know how to run terminal commands and read a JSON file. The lab adds structured reasoning about failure cases.

## Estimated Completion Time

120 to 150 minutes. The time covers three-tool comparison, a mismatch exercise, and a written finding.

## Learning Objectives

After finishing this lab you can:

1. State the difference between hashing and verification.
2. Verify a file with `sha256sum`, Python, and OpenSSL.
3. Explain why independent tools should produce the same digest for the same bytes.
4. Diagnose a mismatch without assuming a cause.
5. Separate observation, interpretation, and assumption in a verification finding.
6. Describe the limits of hash verification for authenticity and correctness of collection.
7. Record a verification result with all required custody fields.


## Prerequisites

Understanding of digital evidence and integrity. Read `[[Evidence-Integrity]]` and the hashing notes before starting.

## Background Scenario

A training case has reached the verification stage. A synthetic evidence file was hashed at collection. You now hold a working copy and the recorded digest. Your assignment is to confirm that the working copy still matches the recorded value, then to investigate a second file whose recorded value does not match.

The case is fictional. The files are generated text with no real private data. You work in an isolated virtual machine. The exercise mirrors the verification discipline in [[Hash-Verification]] and the integrity limits in [[Digital-Evidence-Integrity-CoC]].

The key lesson is that verification is a comparison, not a proof. A match tells you the bytes agree under one algorithm at two moments. It does not tell you who touched the file, whether the first hash described the right item, or whether the file was authentic when collected.

> [!warning]+ Scope warning
>
> Use only the synthetic files you create here. Do not verify hashes on real evidence as a learning exercise. Do not change any original file in the lab.

## Evidence Description

You create two synthetic files.

- `verify_ok.txt`: three invented lines. Its working copy matches the baseline.
- `verify_changed.txt`: three invented lines at baseline. Its working copy receives one extra word.

Each file has an identifier:

- `E-0002-01` for `verify_ok.txt`.
- `E-0002-02` for `verify_changed.txt`.

Both belong to case `CASE-2026-TRAIN-03` and item `E-0002`. The baseline files live in `lab_original`. Working copies live in `lab_working`. The recorded digests live in `lab_output/baseline.json`. The setup keeps all four roles distinct as required by [[Original-vs-Forensic-Image-vs-Working-Copy]].

## Evidence Identifiers

Use the full reference `CASE-2026-TRAIN-03/E-0002/E-0002-01` and `CASE-2026-TRAIN-03/E-0002/E-0002-02` in every note. Record the short identifier beside the hash value in the baseline file.

A verification record must connect four things: the identifier, the algorithm, the recorded value, and the recomputed value. If any one is missing, the result cannot be reviewed. For example, a digest without an algorithm name is ambiguous because SHA-256 and SHA3-256 both produce 64 hexadecimal characters.

The identifier scheme is neutral. It does not say "clean file" or "altered file". Those are conclusions that come after verification. Naming a file by a conclusion at collection time biases the record.

## Authorization and Scope

The academy grants authorization through the exercise brief. The scope covers two generated files in one virtual machine. Permitted actions are generation, hashing with three tools, copying, one controlled edit to a working copy, and writing a verification report.

The controlled edit is authorized only on `lab_working/verify_changed.txt`. It is a lab simulation of a later change. It is not a model for handling real evidence. On real evidence, an unexpected change is reported, not reproduced.

Stop if an original file changes. Record the event and ask the coordinator before continuing.

## Required Software

- Ubuntu 24.04 virtual machine, isolated after setup.
- Coreutils with `sha256sum`.
- Python 3.11 or later with `hashlib`.
- OpenSSL command-line tool, version 3.x.
- A text editor such as `nano`.
- Optional: `jq` for JSON inspection.

All tools are standard or open source. OpenSSL is installed on most Linux distributions. If it is missing, install it from the distribution package manager before the lab starts. Do not install from an unverified source.

## Tool Versions

Record observed versions. Use the table as a baseline only.

| Tool | Baseline version | Check command |
|---|---|---|
| `sha256sum` | coreutils 9.x | `sha256sum --version` |
| Python | 3.11 or later | `python3 --version` |
| OpenSSL | 3.x | `openssl version` |
| Ubuntu | 24.04 LTS | `cat /etc/os-release` |

Tool version is part of the verification record because command syntax changes between releases. The digest algorithm itself is stable, so the same bytes should produce the same value in all three tools.

## Lab Architecture

The lab has one baseline flow and one verification flow.

```mermaid
flowchart TD
 A["Create two synthetic originals"] --> B["Hash with three tools"]
 B["Hash with three tools"] --> C["baseline.json in lab_output"]
 A["Create two synthetic originals"] --> D["Copy to lab_working"]
 D["Copy to lab_working"] --> E["Edit one working file"]
 C["baseline.json in lab_output"] --> F["Recompute and compare"]
 E["Edit one working file"] --> F["Recompute and compare"]
 F["Recompute and compare"] --> G["File 01 OK"]
 F["Recompute and compare"] --> H["File 02 mismatch"]
```

The diagram shows that both files pass through the same three-tool baseline. The only difference is the later edit to one working copy. That design makes the mismatch easy to attribute while still teaching the general decision process.

## Dataset Source

The dataset is generated by you with a text editor or a shell loop. It has no external source and no third-party content. This choice keeps licensing simple and guarantees no real private data.

For later practice, a coordinator may provide a synthetic corpus from a public project. Digital Corpora and NIST CFReDS describe such corpora. Record the exact source and license before using them. This lab does not depend on any external dataset.

## Dataset Licensing Information

The generated files are your own work under a permissive training license. The license permits local hashing, copying, and the controlled edit of a working copy. It does not cover publication of real data, and no real data is present.

Record in your notes: "Synthetic training files created by the learner. Permissive training use. No third-party content." This satisfies the dataset license requirement. If you substitute a public corpus, record that corpus's own license after checking its source page. Never assume that a downloadable image is free to redistribute.

## Setup Instructions

1. Create directories.

```bash
mkdir -p ~/forensics_lab/lab_original/verify_set ~/forensics_lab/lab_working/verify_set ~/forensics_lab/lab_output
```

Expected output is empty.

2. Create the two original files.

```bash
printf 'Case CASE-2026-TRAIN-03.\nSynthetic file verify_ok.\nNo real data.\n' \
  > ~/forensics_lab/lab_original/verify_set/verify_ok.txt
printf 'Case CASE-2026-TRAIN-03.\nSynthetic file verify_changed.\nNo real data.\n' \
  > ~/forensics_lab/lab_original/verify_set/verify_changed.txt
```

Expected output is empty. Each `printf` writes three invented lines.

3. Protect the originals and copy to the working directory.

```bash
chmod a-w ~/forensics_lab/lab_original/verify_set/*.txt
cp -a ~/forensics_lab/lab_original/verify_set/. ~/forensics_lab/lab_working/verify_set/
```

Expected output is empty. The `a-w` flag removes write permission. The `cp -a` command preserves metadata and copies the directory contents.

4. Record tool versions in your notes before hashing. This order matters because the record describes the tools used for the baseline.


## Safety Requirements

Use the isolated lab network and the supplied synthetic evidence. Do not connect the lab to a production network. Do not run commands on the host or on a device that contains private data. Keep the original evidence read-only and analyze only the verified working copy. Replace placeholder paths, hashes and versions with values observed in your lab. Never alter a hash manifest after creation; create a new record if a correction is needed.

## Evidence Preservation Instructions

- Hash originals before any copy is made.
- Keep the baseline file in `lab_output`, outside the evidence tree.
- Do not edit originals after baseline creation.
- Use working copies for the mismatch exercise.
- Record collector, date, time, timezone, algorithm, tool name, tool version, and storage location with each baseline value.
- Treat the baseline JSON as derived output. Hash it once and record that hash in your notes so you can detect later changes to the record itself.

These rules follow RFC 3227, which recommends generating checksums without altering the evidence and keeping a documented chain of custody. See [[Evidence-Sealing]] for the physical equivalent of a sealed baseline.

## Step-by-Step Procedure

1. Write the case header in your notes.
2. Hash `verify_ok.txt` and `verify_changed.txt` with `sha256sum`. Record both values.
3. Hash both files with Python `hashlib`. Confirm the values match step 2.
4. Hash both files with OpenSSL `dgst -sha256`. Confirm the values match step 2.
5. Write `baseline.json` in `lab_output` with identifier, algorithm, value, and context fields.
6. Hash `baseline.json` and record that value in your notes.
7. Append one word to `lab_working/verify_set/verify_changed.txt`.
8. Recompute both working hashes and compare with the baseline.
9. Diagnose the mismatch using the decision list in the alternative explanations section.
10. Write a finding that separates observation, interpretation, and assumption.

## Commands and Code

Hash with `sha256sum`. Standard coreutils syntax. Illustrative output.

```bash
cd ~/forensics_lab/lab_original/verify_set
sha256sum verify_ok.txt verify_changed.txt
```

Expected output is two lines, each with a 64-character digest and a file name. Interpretation: these are baseline values. Limitation: output uses relative names.

Hash with Python. Validation label: `NOT_TESTED`.

```python
#!/usr/bin/env python3
"""Print SHA-256 digests for two synthetic files."""
import hashlib
from pathlib import Path

BASE = Path.home() / "forensics_lab" / "lab_original" / "verify_set"


def digest(path: Path) -> str:
    """Hash a file in binary chunks and return a hexadecimal digest."""
    hasher = hashlib.sha256()
    with path.open("rb") as handle:
        for block in iter(lambda: handle.read(65536), b""):
            hasher.update(block)
    return hasher.hexdigest()


for name in ("verify_ok.txt", "verify_changed.txt"):
    path = BASE / name
    print(f"{digest(path)}  {name}")
```

Objective: produce digests that can be compared with `sha256sum`. Dependencies: Python 3.11 standard library. Execution: `python3 verify_hashes.py`. Expected output: two lines in the same format as `sha256sum`. Error handling: a missing file raises an error. Integrity implication: the script opens files read-only. Limitation: it does not verify against a stored baseline by itself.

Hash with OpenSSL. Standard OpenSSL syntax.

```bash
cd ~/forensics_lab/lab_original/verify_set
openssl dgst -sha256 verify_ok.txt verify_changed.txt
```

Purpose: compute digests with an independent implementation. The `-sha256` flag selects the algorithm. Expected output: two lines with the label `SHA256` and a 64-character digest. Interpretation: values should match the first two methods. Limitation: output format differs from `sha256sum`, so compare the digest strings, not the whole line.

Create the baseline record with Python. Validation label: `NOT_TESTED`.

```python
#!/usr/bin/env python3
"""Write a baseline JSON record for two synthetic files."""
import hashlib
import json
from pathlib import Path

BASE = Path.home() / "forensics_lab" / "lab_original" / "verify_set"
OUTPUT = Path.home() / "forensics_lab" / "lab_output" / "baseline.json"


def digest(path: Path) -> str:
    """Return the SHA-256 digest of a file."""
    hasher = hashlib.sha256()
    with path.open("rb") as handle:
        for block in iter(lambda: handle.read(65536), b""):
            hasher.update(block)
    return hasher.hexdigest()


def main() -> None:
    """Build and write the baseline record."""
    records = [
        {
            "full_reference": "CASE-2026-TRAIN-03/E-0002/E-0002-01",
            "file_name": "verify_ok.txt",
            "hash_algorithm": "sha256",
            "recorded_value": digest(BASE / "verify_ok.txt"),
            "verification_status": "baseline_recorded",
        },
        {
            "full_reference": "CASE-2026-TRAIN-03/E-0002/E-0002-02",
            "file_name": "verify_changed.txt",
            "hash_algorithm": "sha256",
            "recorded_value": digest(BASE / "verify_changed.txt"),
            "verification_status": "baseline_recorded",
        },
    ]
    header = {
        "case_number": "CASE-2026-TRAIN-03",
        "item_number": "E-0002",
        "collector": "learner",
        "date": "2026-11-27",
        "timezone": "UTC+00:00",
        "acquisition_method": "synthetic generation in isolated VM",
        "storage_location": str(BASE),
    }
    OUTPUT.write_text(
        json.dumps({"header": header, "records": records}, indent=2) + "\n",
        encoding="utf-8",
    )


if __name__ == "__main__":
    main()
```

Expected output is a new `baseline.json`. Interpretation: this file is the comparison standard for the next step. Limitation: no signature, no schema check, and no detection of extra files.

Apply the controlled change.

```bash
printf 'lab_change\n' >> ~/forensics_lab/lab_working/verify_set/verify_changed.txt
```

This writes only to the working copy. Expected output is empty.

Verify with a small comparison script. Validation label: `NOT_TESTED`.

```python
#!/usr/bin/env python3
"""Compare working-copy digests with a recorded baseline."""
import hashlib
import json
from pathlib import Path

BASELINE = Path.home() / "forensics_lab" / "lab_output" / "baseline.json"
WORKING = Path.home() / "forensics_lab" / "lab_working" / "verify_set"


def digest(path: Path) -> str:
    """Return the SHA-256 digest of a file."""
    hasher = hashlib.sha256()
    with path.open("rb") as handle:
        for block in iter(lambda: handle.read(65536), b""):
            hasher.update(block)
    return hasher.hexdigest()


def main() -> None:
    """Print a match result for every baseline record."""
    data = json.loads(BASELINE.read_text(encoding="utf-8"))
    for record in data["records"]:
        path = WORKING / record["file_name"]
        actual = digest(path)
        status = "MATCH" if actual == record["recorded_value"] else "MISMATCH"
        print(f"{record['full_reference']}: {status}")


if __name__ == "__main__":
    main()
```

Expected output: one `MATCH` line for `E-0002-01` and one `MISMATCH` line for `E-0002-02`. Interpretation: the mismatch is a fact about the working copy relative to the baseline. Error handling: a missing working file raises an error. Limitation: the script does not explain the cause.

## Expected Output

- All three tools produce the same digest for each original file.
- `baseline.json` contains a header and two records.
- The hash of `baseline.json` is recorded in your notes.
- The comparison script reports one `MATCH` and one `MISMATCH`.
- Your finding names the mismatched identifier and states what the result does not prove.

Digest strings are illustrative because each learner generates slightly different content. Do not reuse example digests.

## Technical Explanation

Hashing and verification are different activities. Hashing computes a digest from bytes. Verification recomputes a digest and compares it with a stored value. The first produces data. The second produces a decision. A verification result is only as good as the stored value and the record around it.

Independent implementations are useful because a bug in one tool can be exposed by another. `sha256sum`, Python `hashlib`, and OpenSSL `dgst` all implement the same published algorithm. For identical bytes they should agree. If they disagree, suspect a command error, a wrong file, or an unusual implementation, not a random hash failure. Recording tool versions makes the comparison reproducible.

A mismatch has a narrow meaning. It says the recomputed digest differs from the recorded digest under the chosen algorithm. It does not say which byte changed, when the change happened, or who caused it. A hash is a one-way summary. It cannot be reversed to show the original bytes. Finding the difference requires comparing the two byte sequences with a tool such as `cmp`, which is outside this lab's scope.

The baseline file is derived evidence. It is not the evidence itself. It needs its own integrity record. Hashing the baseline and recording that value in your notes is a small but important control. It lets you notice later changes to the record. A production system would go further and use an append-only log with signatures, as discussed in [[Digital-Evidence-Audit-Trails]].

Timezone discipline matters here. RFC 3227 asks collectors to note the difference between the system clock and UTC and to state whether each timestamp is local or UTC. A verification record that says only "10:15" is ambiguous. Write "10:15 UTC+00:00" or the measured offset. Clock drift can also shift timestamps; do not treat file times as proof of when a person acted.

## Evidence Interpretation

Observation: "Recomputed SHA-256 for `E-0002-02` in the working copy differed from the value in `baseline.json`. `E-0002-01` matched." This is measured.

Interpretation: "The working copy of `E-0002-02` no longer has the byte sequence recorded at baseline." This is supported by the observation.

Unsupported conclusion: "The file was tampered with by an unauthorized person." The lab author made a controlled change. In a real case, tampering requires evidence of intent and actor. Do not record it.

Assumption to avoid: "The baseline value was correct because three tools agreed." Three tools agreeing shows that the same bytes were read by all three. It does not show that the correct file was selected at collection. Correct selection comes from the collection record and scope description.

## Alternative Explanations

Use this decision list when a mismatch appears. Work through it in order instead of jumping to a cause.

- Wrong path. The script may have read a different file. Confirm the full path in the output.
- Wrong baseline record. The identifier may point to the wrong row. Confirm the full reference, not just the file name.
- Controlled lab change. In this exercise this is the intended cause for `E-0002-02`.
- Incomplete copy. Compare file sizes. A short copy produces a different digest.
- Text conversion. A line-ending or encoding change alters bytes without changing visible words.
- Baseline written from the wrong directory. If the baseline came from the working set, the result would differ in a different way.
- Algorithm mismatch. A recorded SHA-256 value compared with a SHA3-256 computation will differ. Confirm the algorithm field.

If all files match, do not conclude that nothing happened. The baseline could have been created after a change, or a new file could exist that is not in the baseline. A complete check also lists the directory and compares the file inventory.

## Validation Procedure

1. Run `python3 -m json.tool baseline.json` and confirm valid JSON.
2. Confirm three-tool agreement by comparing the three digest strings for each original.
3. Re-hash `baseline.json` and compare with the value in your notes.
4. Confirm originals are still read-only with `stat -c '%A %n' FILE`.
5. Confirm the mismatch is limited to the working copy by hashing the original `verify_changed.txt` and comparing with the baseline.
6. Confirm the finding separates observation, interpretation, and assumption in three labeled paragraphs.
7. Confirm every wiki link resolves to a note in this domain inventory; use path text for other domains.

Mark each check pass or fail. Resolve failures before reporting completion.


## Verification

Verify the evidence identifier, source hash, acquisition method and tool version before analysis. Recalculate the working-copy hash and compare it with the recorded value. Confirm that output artifacts were written to the working directory and not to the evidence image. Record each command and its observed output. A successful lab produces the expected output and a consistent evidence trail.

## Limitations

This lab uses small text files and one algorithm. It does not test SHA-1, SHA3, BLAKE2, or signature verification. It does not test collision behavior, which is not a practical concern for SHA-256 in a training lab. It does not test a full disk image, where read errors and bad sectors add their own failure modes.

The comparison script does not localize the changed byte. It reports only that a difference exists. A byte-level diff is a separate skill. The lab also does not address encrypted evidence, where hashes can still be computed but may describe ciphertext rather than meaningful content. See [[Encrypted-Volumes]] in the disk forensics module for that context.

The three-tool agreement is encouraging but not a universal validation. A systematic error, such as hashing the same wrong file three times, would still produce agreement. Tool agreement addresses implementation, not selection.


## Troubleshooting

A hash mismatch means the copy is not verified. Stop analysis, preserve both hashes, and document the discrepancy. A missing identifier means the chain is broken; create a corrective record that references the original entry.

## Cleanup Instructions

1. Keep `baseline.json`, your notes, and the finding. They are the derived output.
2. Leave the originals in place and read-only.
3. Delete or reset the changed working copy only after you have recorded the mismatch result. Use a fresh copy from the originals if you want a second run.
4. Do not move lab files to a shared drive or cloud storage.
5. Shut down the virtual machine cleanly.

No destructive action touches original evidence. The only change was to a synthetic working copy.

## Review Questions

1. Define verification in one sentence and contrast it with hashing.
2. Why should three independent tools produce the same digest for the same bytes?
3. What does a mismatch prove, and what does it not prove?
4. List four explanations for a mismatch before considering intent.
5. Why does the baseline file need its own hash record?
6. How should a timestamp be written so it is not ambiguous?
7. Why does agreement among tools not prove that the correct file was collected?

## References

- [Guidelines for Evidence Collection and Archiving (RFC 3227)](https://www.rfc-editor.org/rfc/rfc3227) — D. Brezinski and T. Killalea, IETF. February 2002. Accessed 2026-11-27.
- [NIST SP 800-86: Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Historical guidance. Accessed 2026-11-27.
- [ISO/IEC 27037:2012: Guidelines for identification, collection, acquisition and preservation of digital evidence](https://www.iso.org/standard/44381.html) — ISO/IEC. 2012. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
