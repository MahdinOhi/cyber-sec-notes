---
title: iOS Backup Structure Lab
aliases:
  - iOS Backup Folder Analysis Lab
tags:
  - digital-forensics
  - mobile-forensics
  - ios
  - backups
  - lab
type: lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Module 09 Mobile Forensics
difficulty: intermediate
---

# iOS Backup Structure Lab

> [!info]+ Key idea
>
> In this lab you examine the structure of a prepared synthetic iOS backup. You will read the metadata plists, parse the manifest, map hashed names to original paths, and preserve the backup while producing derived output. The exercise shows why the manifest is the key to a backup and why a backup is not a full image.

> [!warning]+ Scope warning
>
> Use only the prepared synthetic backup or one you create yourself. Do not access a real person's backup. Never guess a backup password or modify the original backup folder.

## Lab Title

iOS Backup Structure Lab: verifying a synthetic backup, reading its metadata, and mapping hashed file names through the manifest.


## Objective

The objective of this lab is to practice ios backup structure on a prepared evidence set. The learner applies the documented procedure, records each step, and explains what the result supports. Completion requires the expected evidence artifacts and a written statement of limitations.

## Difficulty

Intermediate. You should be comfortable with structured files, a terminal, and basic Python or SQL.

## Estimated Completion Time

120 to 150 minutes. The time covers verification, metadata reading, manifest parsing, path mapping, hashing, interpretation, and the report.

The structure of a backup is a map, not a conclusion. Knowing which files sit under which domains lets an examiner find artifacts. It does not tell the examiner what those artifacts mean. This lab stops at structure. Later labs in this section work with the databases and plists you locate here. Keeping the two stages separate is deliberate. A report that mixes them tends to state more than the structure supports.

A useful rule is to record every file identifier and its original path before opening any file. The identifier is how you find the file in the backup folder. The path is how you identify the application. Both belong in the mapping table. A copied file without either field is hard to trace later. Hash the copy and compare it with the source. These small records make the derived output defensible.

## Learning Objectives

After finishing this lab you can:

1. Identify the main metadata files in a local iOS backup.
2. Read device identity and backup state from plists.
3. Detect the manifest format and query it correctly.
4. Map a hashed file name to an original path.
5. Explain why hashed names are normal and not evidence of hiding.
6. Describe what a backup excludes and what that means for a finding.
7. Write a report that keeps the backup separate from derived output.

Before you begin, write down what a backup can and cannot show. It can show files that were eligible at the moment of backup. It cannot show deleted files, excluded caches, or the live state of the device. It cannot show events that happened after the backup. This short list guides every later statement. A finding that ignores it will overstate what the evidence supports.

The metadata plists are the first source to read. They establish which device produced the backup and whether the backup completed. An incomplete backup may still contain useful files, but its scope is uncertain. The status plist also tells you whether the backup was encrypted. An encrypted backup needs a password supplied through an authorized channel. This lab uses an unencrypted synthetic backup so that no password handling is required.

The purpose of this lab is structure, not interpretation. You will find where files sit and how the manifest names them. You will not decide what the files mean. That separation is deliberate because it prevents a common error. An examiner who starts interpreting a file before identifying its owner can attribute it to the wrong application.

Work through the metadata in a fixed order. Read the info plist first to learn which device produced the backup. Read the status plist next to learn whether the backup completed and whether it was encrypted. Then check the top-level files to detect the manifest format. A backup from an older iOS version may use a plist manifest instead of a database. Using the wrong parser produces an empty result that looks like an empty backup. Record the format you detected.

A hashed file name in the backup is derived from the original path. You cannot reverse it. The manifest is the map. Record the file identifier and the original path together for every file you copy. The pair is what makes the derived output traceable to the backup.


## Prerequisites

Basic mobile platform concepts. Read `[[Mobile-Device-Architecture]]` before starting.

## Background Scenario

A training academy supplies a synthetic local backup folder. You act as an examiner who must describe the backup before any deeper artifact analysis. You verify the folder, read the metadata, parse the manifest, and map a few files to their applications. You then write a short report with explicit limits. You do not have the device or cloud records.

> [!note]+ Fictional scenario
>
> The academy, the case number, the device, and the applications are invented. All contents are generated. No real personal data is present.

## Evidence Description

The evidence is a folder in a local backup layout. It contains an info plist, a status plist, a manifest database, a keychain-style file, and several hashed files grouped under two-character prefixes. The manifest maps hashed names to original paths for a generated messaging application and a generated notes application.

The evidence has these properties:

- Backup type: local, unencrypted, synthetic.
- Metadata: info plist and status plist present.
- Manifest: SQLite database in a modern format.
- Files: six hashed files across two application domains.
- Status: read-only after initial verification.

## Evidence Identifiers

Use a fixed identifier scheme.

| Field | Example | Meaning |
|---|---|---|
| Case number | `CASE-2026-TRAIN-14` | The exercise as a whole |
| Item number | `E-1401` | The synthetic backup folder |
| Sub-item | `E-1401-01` | One mapped file |
| Full reference | `CASE-2026-TRAIN-14/E-1401/E-1401-01` | Unique across the lab |

Record the backup folder hash, the metadata file hashes, and each mapped file hash. Identifiers stay fixed when files are copied.

## Authorization and Scope

The academy brief grants authorization. The scope covers the prepared backup and derived output. Permitted actions are verification, metadata reading, manifest parsing, copying mapped files, hashing, and reporting. The scope excludes the device, iCloud, real accounts, and any password recovery.

Do not attempt to read the keychain-style file. Do not open files from domains outside the two generated applications without recording the reason. If the metadata names an unexpected account, note it and stop. The keychain-style file is recorded as an opaque artifact. Its presence is an observation. Reading its contents is outside this lab.

## Required Software

- The prepared synthetic backup folder.
- A plist reader such as `plutil` or a Python plist library.
- SQLite command-line tool.
- Python 3.10 or later with the standard library.
- A hash tool and a text editor.

All tools are available without a paid licence.

## Tool Versions

Record observed versions.

| Tool | Baseline | Check command |
|---|---|---|
| SQLite CLI | 3.40 or later | `sqlite3 --version` |
| Python | 3.10 or later | `python3 --version` |
| `plutil` or plist library | Current | Tool help |
| Hash tool | Coreutils or PowerShell | `sha256sum --version` |

Manifest schemas differ between iOS versions. Record the schema you observe.

## Lab Architecture

The diagram shows the workflow.

```mermaid
flowchart TD
  BAK["Synthetic backup folder"] --> VER["Verify and hash"]
  VER --> META["Read info and status plists"]
  VER --> MAN["Detect manifest format"]
  MAN --> QRY["Query domains and paths"]
  QRY --> COPY["Copy mapped files to working folder"]
  COPY --> MAP["Mapping table with hashes"]
  MAP --> FIND["Finding with limits"]
```

The diagram shows that the backup is read-only throughout. All derived output goes to a working folder. The finding is built from the mapping table and the metadata.

## Dataset Source

The dataset is prepared by the academy from generated source data. It contains no real personal information. If you create the backup yourself, record the creation script and its hash. No third-party dataset is used.

## Dataset Licensing Information

The synthetic backup is supplied for educational use in this course and carries no third-party personal data restrictions. SQLite is in the public domain. Do not redistribute the evidence set outside the course without permission.

## Setup Instructions

1. Create `lab_original`, `lab_working`, and `lab_output` folders.
2. Copy the backup into `lab_original` and set it read-only.
3. Hash every file and record the digests in a manifest.
4. Read the info plist and record the device identity, product type, and iOS version.
5. Read the status plist and record completion and encryption state.
6. List the top-level files and identify the manifest format.
7. Open the manifest read-only and list its tables.

Record each step with a time. Do not open the keychain-style file. If a tool writes beside its input, copy the metadata files into the working folder first. A manifest query should be read-only. Confirm that by checking that the manifest hash is unchanged after the query. These habits are small but they protect the backup from accidental modification.


## Safety Requirements

Use the isolated lab network and the supplied synthetic evidence. Do not connect the lab to a production network. Do not run commands on the host or on a device that contains private data. Keep the original evidence read-only and analyze only the verified working copy. Replace placeholder paths, hashes and versions with values observed in your lab. Use an emulator, test device or synthetic backup. Never bypass a lock on a personal device.

## Evidence Preservation Instructions

Preserve the backup folder as original evidence. Never modify a file inside it. Copy mapped files into `lab_working` using the file identifier from the manifest. Hash each copy and compare with the source. Store metadata dumps and mapping tables in `lab_output`. A change to an original invalidates the exercise.

## Step-by-Step Procedure

1. Verify the backup and record hashes.
2. Read the metadata plists and record the device and backup state.
3. Detect the manifest format and list its tables.
4. Query domains and file counts.
5. Select the two generated application domains.
6. Query file identifiers and original paths for those domains.
7. Copy the mapped files into `lab_working` under readable names.
8. Build a mapping table with source identifier, original path, copied path, and hashes.
9. Write a finding that describes the backup structure and its limits.

Perform the steps in order. Verification comes first so later changes are detectable.

## Commands and Code

The following commands are illustrative. Validation status is `NOT_TESTED`.

```bash
find lab_original/backup -type f -print0 | sort -z | xargs -0 sha256sum > lab_output/backup_hashes.sha256
plutil -p lab_original/backup/Info.plist > lab_output/info.txt
plutil -p lab_original/backup/Status.plist > lab_output/status.txt
sqlite3 lab_original/backup/Manifest.db ".tables"
sqlite3 lab_original/backup/Manifest.db \
  "SELECT domain, count(*) FROM Files GROUP BY domain ORDER BY domain;"
sqlite3 lab_original/backup/Manifest.db \
  "SELECT fileID, domain, relativePath FROM Files WHERE domain LIKE '%training%';"
```

Purpose: hash, read metadata, detect the manifest, and list domains and paths. Expected output is a hash manifest, two metadata dumps, a table list, domain counts, and mapped paths. Errors: a missing manifest means an older format. A wrong table name fails. Limitations: queries depend on the observed schema.

A Python mapping script:

```python
# NOT_TESTED - illustrative example for an authorized lab
import csv
import hashlib
import shutil
import sqlite3
import sys
from pathlib import Path

backup = Path(sys.argv[1])
working = Path(sys.argv[2])
out = Path(sys.argv[3])
db = backup / "Manifest.db"
conn = sqlite3.connect(f"file:{db}?mode=ro", uri=True)
rows = conn.execute(
    "SELECT fileID, domain, relativePath FROM Files WHERE domain LIKE ? LIMIT 50",
    ("%training%",),
).fetchall()
mapping = []
for file_id, domain, path in rows:
    source = backup / file_id[:2] / file_id
    if not source.exists():
        continue
    target = working / Path(path).name
    shutil.copy2(source, target)
    digest = hashlib.sha256(source.read_bytes()).hexdigest()
    mapping.append((file_id, domain, path, target.name, digest))
conn.close()
with out.open("w", newline="", encoding="utf-8") as handle:
    writer = csv.writer(handle)
    writer.writerow(["fileID", "domain", "originalPath", "copiedName", "sha256"])
    writer.writerows(mapping)
print(f"mapped {len(mapping)} files")
```

The script queries the manifest and copies mapped files into the working folder. Execution: `python3 map_backup.py lab_original/backup lab_working lab_output/mapping.csv`. Expected output is a count. Interpretation: the mapping table links hashed names to paths and hashes. Error handling: missing source files are skipped and should be reported. Evidence integrity: the manifest is opened read-only; output goes only to working folders. Limitation: the path construction uses the file name only, which is sufficient for this synthetic lab but not for all cases.

## Expected Output

You should see a backup hash manifest, two metadata dumps, a table list, a domain inventory, a mapping table, and a written finding. The status plist should show an unencrypted completed backup. The manifest should map at least four hashed files to the two generated domains. Each copied file should have a hash matching its source.

## Technical Explanation

A local backup stores files under hashed names. The hash is derived from the original path, so an examiner cannot reverse it. The manifest is the only reliable map. It also records the domain of each file, which usually corresponds to an application bundle identifier. The info plist describes the device. The status plist describes the backup process.

A backup is a selected copy, not an image. It excludes caches and some protected files. A file absent from the backup may still have existed on the device. The keychain-style file holds wrapped items and is out of scope. Hashed names are normal and are not evidence of concealment.

The two-character directory prefixes in the backup are derived from the hash. They spread files across folders so that a large backup is manageable. An examiner should not treat the prefix as a category. Files from one application may sit under many prefixes. Query the manifest rather than browsing by prefix.

The manifest may also record a file size and a modification time. Those values come from the device file system. They are useful for cross-checking a copied file. A copied file whose size differs from the manifest entry may be incomplete. Record any mismatch. Do not assume the modification time records when a person created the file. It records a file system event.

## Evidence Interpretation

Observation: the info plist reports a device model and iOS version. Observation: the status plist reports an unencrypted completed backup. Observation: the manifest maps four files to two generated domains. Interpretation: the backup contains files from those applications. Uncertainty: the backup excludes some file types, and the device itself was not examined.

Write the finding at the backup level. Say that the backup contained mapped files for those domains. Do not say that a person created the files. Do not say that the device contained no other data. Both claims would exceed the evidence.

A useful report layout has a short summary followed by three sections. The first section lists the metadata facts with their source plists. The second describes the manifest format and the mapping results. The third states the interpretation and the limitations. Include the mapping table as an appendix. A reader can then check any statement against a row in that table.

The mapping table is derived output. It does not replace the backup. Hash it and keep it with the metadata dumps. If you later discover a mapping error, you can rebuild the table from the original manifest without touching the evidence. This is the practical reason for keeping original and derived data separate.

## Alternative Explanations

A missing file may have been excluded from backup. A domain may belong to an extension rather than the main application. A copied file may have been synced from another device. A status flag may reflect a backup that later changed. List these explanations and state what your metadata shows about each.

## Validation Procedure

Confirm the backup hash manifest matches the setup record. Confirm that no original file changed. Confirm that every copied file hash matches its source. Confirm that the manifest was opened read-only. Confirm that the mapping table lists a domain and original path for every copied file. Confirm that the keychain-style file was not opened. Confirm that all derived output appears in a hash manifest. Record each check result.

An additional check is to compare the domain inventory with the domains named in the finding. A domain that appears in the finding should appear in the inventory. Another check is to confirm that the file count in the mapping table matches the number of files you copied into `lab_working`. A mismatch means a copy failed or a row was skipped. In the Python script, skipped files are not reported in the count. Review the source paths for skipped files and record why each was skipped.


## Verification

Verify the evidence identifier, source hash, acquisition method and tool version before analysis. Recalculate the working-copy hash and compare it with the recorded value. Confirm that output artifacts were written to the working directory and not to the evidence image. Record each command and its observed output. A successful lab produces the expected output and a consistent evidence trail.

## Limitations

The backup is synthetic and unencrypted. No password handling is exercised. The manifest format is a modern one; older formats need a different parser. The device and cloud records are outside scope. The backup reflects one point in time. The mapping script uses file names only, which works here but not in all cases.

A real backup may contain thousands of files and many domains. Manual browsing becomes impossible. A script is necessary, but it must be tested on the manifest format in the case. A parser that supports only one format may return no rows on another. A zero result should trigger a format check, not a conclusion that the backup is empty. Record the format you detected and the tool version used to parse it.


## Troubleshooting

If a backup is encrypted, record the lock state and stop rather than attempting recovery. Missing application data often means it was never included in the backup. Verify the tool supports the installed OS version.

## Cleanup Instructions

Keep the hash manifest, metadata dumps, mapping table, and report. Delete temporary copies that are no longer needed. Do not modify the original backup. If the academy supplied the backup, keep it available for review. Remove any values copied into personal notes.

## Review Questions

1. Why can a hashed file name not be reversed?
2. Which plist describes the device, and which describes the backup state?
3. What is a domain in the manifest?
4. Why is a backup not a complete image?
5. Why was the keychain-style file left unread?
6. What does a mapping table let a reviewer verify?
7. Name two reasons a file may be absent from a backup.

## References

- [Back up and restore your iPhone](https://support.apple.com/en-us/108935) — Apple. Accessed 2026-11-27.
- [Apple Platform Security](https://support.apple.com/guide/security/welcome/web) — Apple. Accessed 2026-11-27.
- [Keychain Data Protection](https://support.apple.com/guide/security/keychain-data-protection-secb0694df1a/web) — Apple. Accessed 2026-11-27.
- [SQLite Documentation](https://www.sqlite.org/docs.html) — SQLite Project. Accessed 2026-11-27.
- [NIST SP 800-101 Rev. 1, Guidelines on Mobile Device Forensics](https://csrc.nist.gov/pubs/sp/800/101/r1/final) — NIST. May 2014. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [SWGDE Digital Evidence Guidance](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
