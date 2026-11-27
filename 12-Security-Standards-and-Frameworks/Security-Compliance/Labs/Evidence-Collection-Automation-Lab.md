---
title: Evidence Collection Automation Lab
module: Security Standards and Frameworks
category: Security Compliance
difficulty: Advanced
tags:
  - security-compliance
  - lab
  - audit-evidence
  - hashing
  - python
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://www.nist.gov/cyberframework
  - https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final
---

# Evidence Collection Automation Lab

This lab automates the collection of fictional audit evidence. The learner hashes source files, writes metadata records, and verifies integrity later. The data describes the fictional Meridian DataWorks organization.

> [!info]+ Key idea
>
> Automated evidence collection turns a manual scramble into a repeatable job. Each collected item gets metadata and a hash. A later check proves that the bytes did not change. It does not prove the source was honest.

## Lab Title

Automate evidence collection and integrity checks with Python.

## Objective

After this lab, the learner can:

1. Define an evidence register schema.
2. Compute a SHA-256 value for a file.
3. Write collection metadata to JSON.
4. Verify that a collected file is unchanged.
5. Explain what a hash proves and what it does not prove.

## Difficulty

Advanced. The learner needs Python file handling and basic cryptography vocabulary.

## Estimated Duration

110 minutes.

## Required Knowledge

- A hash function produces a fixed-length fingerprint of data.
- SHA-256 is a hash function that produces a 64-character hexadecimal value.
- Metadata describes a record: source, time, collector, and owner.
- Chain of custody records who held an item and when.
- Review [[26-Audit-Evidence-Quality]] before starting.

## Prerequisites

- Python 3.8 or later.
- A writable local folder.
- A text editor.
- No network access and no credentials are needed.

## Environment Setup

```bash
mkdir -p evidence-lab/source
cd evidence-lab
python --version
```

Purpose: create an isolated folder with a source subfolder. Prerequisites: shell and Python. Dependencies: none. Expected output: a Python version string. Error handling: use `python3` if needed. Security considerations: keep all files local. Limitations: this lab does not use a real evidence vault or WORM storage. Testing method: confirm both folders exist before continuing.

## Tools

| Tool | Purpose | Installation |
|---|---|---|
| Python 3.8+ | Hash and verify files | Official installer or package manager |
| Text editor | Create sample files and script | Any local editor |
| Terminal | Run the script | Built into the operating system |

The Python `hashlib` module is in the standard library. No third-party package is needed.

## Dataset or Sample Configuration

Create two fictional source files inside `source/`.

`source/access_review_2026-03.csv`:

```csv
user_id,reviewer,decision,review_date
u-1001,Leah Chen,keep,2026-03-31
u-1002,Leah Chen,revoke,2026-03-31
u-1003,Leah Chen,keep,2026-03-31
```

`source/change_2026-03.csv`:

```csv
change_id,approver,status
CH-001,Marcus Hale,approved
CH-002,Marcus Hale,approved
CH-003,Marcus Hale,pending
```

Fictional data only. The files stand in for evidence exported by a ticketing system.

## Step-by-Step Procedure

1. Create the folders as shown in Environment Setup.
2. Create the two sample CSV files inside `source/`.
3. Create `collect_evidence.py` from the next section.
4. Run the script in `record` mode for both files.
5. Open the generated JSON records and read the metadata.
6. Run the script in `verify` mode and confirm `MATCH`.
7. Change one byte in a source CSV.
8. Run verification again and confirm `MISMATCH`.
9. Restore the original file and confirm `MATCH`.
10. Explain why a mismatch requires investigation, not an accusation.

## Commands and Code

Create `collect_evidence.py`.

```python
# collect_evidence.py
# Fictional data. NOT_TESTED unless executed locally.
import hashlib
import json
import sys
from datetime import datetime, timezone
from pathlib import Path

REGISTRY = "evidence_registry.json"


def sha256_file(path):
    digest = hashlib.sha256()
    with open(path, "rb") as handle:
        for chunk in iter(lambda: handle.read(65536), b""):
            digest.update(chunk)
    return digest.hexdigest()


def load_registry():
    if not Path(REGISTRY).exists():
        return {}
    with open(REGISTRY, encoding="utf-8") as handle:
        return json.load(handle)


def save_registry(data):
    with open(REGISTRY, "w", encoding="utf-8") as handle:
        json.dump(data, handle, indent=2)


def record(file_path, evidence_id, requirement, source_system):
    data = load_registry()
    data[evidence_id] = {
        "file": file_path,
        "requirement": requirement,
        "source_system": source_system,
        "collected_at": datetime.now(timezone.utc).isoformat(),
        "collector": "local-lab-script",
        "sha256": sha256_file(file_path),
    }
    save_registry(data)
    return data[evidence_id]


def verify(evidence_id):
    data = load_registry()
    entry = data[evidence_id]
    return sha256_file(entry["file"]) == entry["sha256"]


if __name__ == "__main__":
    mode = sys.argv[1]
    if mode == "record":
        print(record(sys.argv[2], sys.argv[3], sys.argv[4], sys.argv[5]))
    elif mode == "verify":
        print("MATCH" if verify(sys.argv[2]) else "MISMATCH")
    else:
        raise SystemExit("Use 'record' or 'verify'")
```

Purpose: collect a file into a registry with metadata and a hash, then verify it. Prerequisites: Python 3.8 or later and the sample files. Dependencies: none. Installation: install Python from the official source. No secrets are used. The source files contain fictional identifiers only.

Run the collection:

```bash
python collect_evidence.py record source/access_review_2026-03.csv EV-2026-0001 "Access review" "fictional-ticketing"
python collect_evidence.py record source/change_2026-03.csv EV-2026-0002 "Change approval" "fictional-ticketing"
python collect_evidence.py verify EV-2026-0001
```

Expected output format: `record` mode prints a JSON object. `verify` mode prints `MATCH` or `MISMATCH`. This output is illustrative and was not produced by execution. Error handling: a missing file raises `FileNotFoundError`. Invalid JSON in the registry raises `JSONDecodeError`. An unknown evidence ID raises `KeyError`. A production version should catch these and report clearly. Security considerations: the registry is writable in this lab. In a real program, store it read-only or append-only so that an attacker cannot change the file and the hash together. Limitations: a hash proves byte integrity after collection. It does not prove the source system was correct at collection time. Testing method: change one byte in a source file, verify, and confirm `MISMATCH`. Validation status: NOT_TESTED.

## Expected Results

- Two entries appear in `evidence_registry.json`.
- Each entry has a file path, requirement, source system, timestamp, collector, and a 64-character SHA-256 value.
- Verification of an unchanged file prints `MATCH`.
- Verification after editing a byte prints `MISMATCH`.
- Restoring the original content prints `MATCH` again.

The exact hash values depend on the file bytes and are not shown. Do not treat any printed hash as a fixed expected value. A different editor or line ending produces a different hash.

## Technical Explanation

SHA-256 reads the file in chunks. Chunking allows large files to be hashed without loading them fully into memory. The same bytes always produce the same 64-character value. One changed byte produces a completely different value. That property is called avalanche. It makes accidental and deliberate changes visible.

Metadata makes the record usable. A hash without a source system and a timestamp is hard to interpret. The requirement field links the item to a test. The collector field says who or what gathered it. The timestamp anchors it in the audit period.

The registry is a simple stand-in for an evidence store. A mature store adds access control, append-only writes, retention rules, and a chain of custody log. Those features are described in [[26-Audit-Evidence-Quality]].

A mismatch has several causes. A file may have been edited. A line ending may have changed during transfer. The wrong file may have been named. The auditor must investigate before concluding that someone acted badly. This is the same discipline described in [[27-Audit-Findings-and-Corrective-Actions]].

### Extended technical notes on integrity

A hash function maps data of any size to a fixed-size value. SHA-256 produces 256 bits, shown as 64 hexadecimal characters. Three properties matter for evidence.

- Preimage resistance. Given a hash, it is hard to find data that produces it.
- Collision resistance. It is hard to find two different inputs with the same hash.
- Avalanche. A small change to input produces a large change in output.

For audit evidence, avalanche is the practical property. It makes a one-byte edit visible. Preimage and collision resistance matter less in a local lab, but they underpin the use of hashes in signatures and integrity systems.

A hash is not encryption. Anyone with the file can compute the hash. A hash does not hide content. Never store a secret in a file and assume a hash protects it.

### Why chunking matters

The script reads files in 64 KiB chunks. A log export may be gigabytes. Reading it fully into memory would fail or slow the machine. Chunking keeps memory use constant. The hash is computed progressively, so the result is the same as hashing the whole file at once.

A common error is to hash a text representation instead of raw bytes. Opening a file in text mode can change line endings. Always open in binary mode with `rb`. That is why the script uses `open(path, "rb")`.

### Chain of custody extension

The registry records who collected an item and when. It does not record later access. A fuller custody log adds an append-only list of actions.

```text
Custody log excerpt (fictional)
2026-04-02T09:15:00Z collect EV-2026-0001 by lab-script
2026-04-03T11:20:00Z read EV-2026-0001 by Sofia Reyes
2026-05-10T08:05:00Z reverify EV-2026-0001 by lab-script
```

Purpose: show that chain of custody is a sequence, not a single record. Prerequisites: none. No dependencies. No secrets. Expected output format: plain text lines. Error handling: a missing entry is a gap in the log. Security considerations: the log can reveal who accessed evidence. Restrict access. Limitations: a text log can be edited. Production systems use append-only storage. Testing method: add a fictional access line and confirm the sequence remains ordered. Validation status: NOT_TESTED.

### Verification in a pipeline

A mature program re-verifies stored evidence on a schedule. The script below checks every registry entry. It uses the standard library.

```python
# reverify.py
# Fictional data. NOT_TESTED unless executed locally.
import hashlib
import json


def digest(path):
    value = hashlib.sha256()
    with open(path, "rb") as handle:
        for chunk in iter(lambda: handle.read(65536), b""):
            value.update(chunk)
    return value.hexdigest()


def reverify(registry_path):
    with open(registry_path, encoding="utf-8") as handle:
        registry = json.load(handle)
    return {key: digest(entry["file"]) == entry["sha256"]
            for key, entry in registry.items()}


if __name__ == "__main__":
    print(reverify("evidence_registry.json"))
```

Purpose: detect storage corruption or unauthorized change over time. Prerequisites: Python 3.8 or later and a registry. Dependencies: none. No secrets. Expected output format: a dictionary of evidence identifiers to booleans. This output is illustrative and was not produced by execution. Error handling: a missing source file raises `FileNotFoundError`. Security considerations: run with read-only access. Limitations: the script does not investigate a mismatch. Testing method: edit a source file and confirm its value becomes false. Validation status: NOT_TESTED.

### Limits of this lab

The lab writes a registry in the same folder as the source files. Anyone who can edit one can edit both. That is acceptable for learning and unacceptable for audit. A real store separates the two and makes the registry append-only.

The lab also uses a fixed collector name. A real collector has its own identity with limited permissions. The identity appears in the registry. That allows an auditor to ask which collector gathered an item.

## Verification

1. Confirm both source files exist.
2. Run record mode for both files.
3. Open the registry and confirm two keys.
4. Confirm each hash is 64 hexadecimal characters.
5. Run verify mode for `EV-2026-0001` and confirm `MATCH`.
6. Edit one character in `access_review_2026-03.csv`.
7. Run verify again and confirm `MISMATCH`.
8. Restore the file and confirm `MATCH`.
9. Confirm no secrets were written to the registry.

## Troubleshooting

| Problem | Likely cause | Fix |
|---|---|---|
| `FileNotFoundError` | Wrong folder or file name | Check `source/` and the exact path |
| `KeyError` on evidence ID | Wrong ID passed to verify | List registry keys and use one exactly |
| `MISMATCH` after restore | Line ending changed | Copy the original bytes back, not retyped text |
| `JSONDecodeError` | Registry was edited by hand | Restore a valid JSON structure |
| Hash differs from a friend's | Different line endings or content | Compare bytes, not text |

## Security Considerations

The lab uses fictional data only. No credentials or personal data are used. In a real collection pipeline:

- Use a dedicated collector identity with read-only source access.
- Store the registry where the collector cannot rewrite old entries.
- Encrypt evidence at rest if it contains sensitive data.
- Record who accessed each item.
- Never hardcode tokens. Use environment variables or a secret manager.
- Dispose of evidence when retention ends.

Do not point the script at a production system without authorization. Do not collect more data than the audit needs.

## Cleanup

1. Restore both source files to their original content.
2. Delete `evidence-lab` if it is no longer needed.
3. Confirm no files were written outside the folder.
4. Confirm no credentials were used.

No system configuration changed. No network calls were made.

## Review Questions

1. What does a hash prove? What does it not prove?
2. Why does the registry need a source system and a timestamp?
3. What is the avalanche property and why is it useful here?
4. Why should the registry be append-only in a real system?
5. List three non-malicious causes of a `MISMATCH`.
6. Why should a collector have read-only access to source systems?
7. What retention decision applies to evidence after the audit period?
8. How does this lab support an external audit?

### Further practice

Create a third fictional source file with a different format, such as a JSON configuration export. Record it in the registry. Confirm that the hash is computed over raw bytes and that a text editor change produces a mismatch. This shows why binary mode is required.

Then add an `evidence_id` field to the source file itself and compare it with the registry key. If they differ, decide which one the auditor should trust. The correct answer is the registry, because it records collection time and collector. The source file can be edited later.

Finally, write a short chain-of-custody note for one item with three events: collection, read by an auditor, and re-verification. Use explicit timestamps. Explain why each event needs an actor. This exercise reinforces the record described in [[26-Audit-Evidence-Quality]].

### Final reflection

Write two sentences about the limits of the hash. It proves that bytes did not change after collection. It does not prove that the source system was honest or that the evidence is relevant. Those judgments belong to the auditor. Automation removes clerical error. It does not remove judgment. A strong evidence program uses both.

### Optional extension

Add a `requirement` field to each registry entry and print a count of items per requirement. Confirm that every requested requirement has at least one item. A requirement with no evidence is a gap that a hash cannot detect. The collector can report it, but only a human can decide what to do.

### Final note

Keep the registry and the source files in separate locations in any real deployment. The lab keeps them together only for convenience.

### Reminder

All files in this lab are fictional and contain no real personal data.

## References

- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) — NIST. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — NIST Computer Security Resource Center. Accessed 2026-11-27.
- [PCI SSC Document Library](https://www.pcisecuritystandards.org/document_library/) — PCI Security Standards Council. Accessed 2026-11-27.
- [ISO 27001 official page](https://www.iso.org/standard/27001) — ISO. Automated fetch returned HTTP 403 on 2026-11-27. Manual verification required. Accessed 2026-11-27.
- [CIS Controls v8.1](https://www.cisecurity.org/controls/v8-1) — Center for Internet Security. Accessed 2026-11-27.
