---
title: Mobile Artifact Lab
aliases:
  - Cross Source Mobile Artifact Lab
tags:
  - digital-forensics
  - mobile-forensics
  - artifacts
  - lab
type: lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Module 09 Mobile Forensics
difficulty: intermediate
---

# Mobile Artifact Lab

> [!info]+ Key idea
>
> In this lab you examine several synthetic mobile artifacts together. You will work from a prepared backup and an emulator capture, link artifacts to their applications, and write a finding that correlates sources without merging them into one unsupported story.

> [!warning]+ Scope warning
>
> Use only the prepared synthetic backup and the emulator you create. Do not use a real person's device, backup, or cloud account. Do not attempt to bypass a lock or extract private data from a device you do not control.

## Lab Title

Mobile Artifact Lab: correlating application databases, preference files, and media metadata from a synthetic mobile evidence set.


## Objective

The objective of this lab is to practice mobile artifact on a prepared evidence set. The learner applies the documented procedure, records each step, and explains what the result supports. Completion requires the expected evidence artifacts and a written statement of limitations.

## Difficulty

Intermediate. You should be comfortable with manifest parsing, SQLite queries, and structured notes.

## Estimated Completion Time

150 to 180 minutes. The time covers verification, artifact inventory, per-application analysis, correlation, and the report.

Correlation is a disciplined way of placing facts beside each other. It is not a story. Each artifact in this lab has an owner, a path, a hash, and a meaning. The correlation table records those fields. The finding then states which statements are supported by more than one source. A statement supported by two sources is stronger than one supported by one. A statement supported by none is a hypothesis and should be labelled as such.

A common error is to let a strong source carry a weak claim. A package list reliably shows that an application was installed. It does not reliably show that a person used it. If a finding says that a person used the application, the package list has been asked to support more than it can. Check each sentence in your report against the source column of the table. This takes a few minutes and prevents a serious reporting error.

Time is another column worth adding. Each source was created at a different moment. The backup reflects one state and the ADB capture another. A difference between them may come from the time gap. Record both times in the table so a reviewer can judge that possibility.

## Learning Objectives

After finishing this lab you can:

1. Inventory artifacts from a synthetic backup by application and type.
2. Link a hashed backup file to an application through the manifest.
3. Describe artifact creation, storage location, and recovery method for each type.
4. Correlate artifacts across sources while keeping each source separate.
5. Distinguish capability from use in a finding.
6. Give alternative explanations for a pattern of artifacts.
7. Write a report that separates observation, interpretation, and uncertainty.

A multi-source lab tests a habit that single-source exercises do not. It is tempting to build a smooth narrative when several artifacts seem to agree. The safer method is to list each artifact with its own source first. Only after that list is complete should you write the correlation paragraph. This order keeps you from shaping the inventory to fit a story you already like.

Write each statement in the correlation table with a source tag. For example, write "the messages database contains" rather than "the data shows." A source tag lets a reviewer check a claim against a specific file. It also shows when a claim has only one source. A claim with one source is not wrong, but it is weaker than one with two. Say so in the finding.

The images in this lab carry generated metadata. In a real case, image metadata can be edited or stripped. A value in an image header is a claim inside a file, not an independent measurement. Record where the metadata came from and what it may have passed through. This limitation belongs beside any finding that uses it.

The inventory step protects you from a narrow view. If you go straight to the most obvious database, you may miss a preference file or a media record that changes the interpretation. List every file in the selected domain first. Record its identifier, original path, and hash. Then decide which files to open and why. A reviewer can see the selection and judge whether it was reasonable.

Do not let a familiar file name decide importance. A generic name may hold the most relevant rows. Read the schema and the keys before deciding. Record the reason for each file you open. This turns a selection into a documented decision rather than a guess.


## Prerequisites

Basic mobile platform concepts. Read `[[Mobile-Device-Architecture]]` before starting.

## Background Scenario

A training academy supplies a synthetic backup and asks you to determine what a generated messaging application stored. The set contains a messages database, a preference plist, a Keychain-style token file, and two generated images with metadata. You also have a short ADB capture from an emulator that produced the data. Your task is to describe the artifacts and correlate them without claiming more than the evidence supports.

> [!note]+ Fictional scenario
>
> The academy, the case number, the device, and the application are invented. Every record is generated. No real person's communication is present.

## Evidence Description

The evidence set contains four artifact groups:

- A messages database with rows for generated text and time values.
- A preference plist with a last used account key.
- A token file representing a stored credential in wrapped form.
- Two generated images with embedded generated metadata.

Each group is stored under a hashed name in the backup. The manifest maps each to an original path. The ADB capture contains a package list and a property dump from the emulator. The evidence is read-only after verification.

## Evidence Identifiers

Use a fixed identifier scheme.

| Field | Example | Meaning |
|---|---|---|
| Case number | `CASE-2026-TRAIN-12` | The exercise as a whole |
| Item number | `E-1201` | The synthetic backup |
| Sub-item | `E-1201-01` | One artifact group |
| Full reference | `CASE-2026-TRAIN-12/E-1201/E-1201-01` | Unique across the lab |

Record the backup hash, the manifest hash, and the hash of every copied artifact. Identifiers do not change when files are copied.

## Authorization and Scope

The academy brief grants authorization. The scope covers the prepared backup and the emulator capture. Permitted actions are verification, manifest parsing, read-only queries, metadata reading, and correlation. The scope excludes cloud services, real devices, and any account other than the fictional test account.

Do not attempt to unwrap the token file. Recording an opaque artifact is a valid result. It tells a reviewer that the backup contained a wrapped credential and that no unauthorized step was taken to read it. Do not query applications outside the generated messaging application without recording the reason. If an artifact names an unexpected account, note it and stop.

## Required Software

- The prepared synthetic backup and ADB capture.
- SQLite command-line tool.
- A plist reader.
- A hash tool.
- Python 3.10 or later with the standard library.
- An image metadata reader supplied by the academy or a standard tool.

All tools are available without a paid licence.

## Tool Versions

Record observed versions.

| Tool | Baseline | Check command |
|---|---|---|
| SQLite CLI | 3.40 or later | `sqlite3 --version` |
| Python | 3.10 or later | `python3 --version` |
| Hash tool | Coreutils or PowerShell | `sha256sum --version` |
| Image metadata tool | As supplied | Tool help |

Output changes between versions. Record what you actually ran.

## Lab Architecture

The diagram shows the correlation flow.

```mermaid
flowchart TD
  BAK["Synthetic backup"] --> MAN["Manifest mapping"]
  ADB["ADB capture"] --> PKG["Package list"]
  MAN --> MSG["Messages database"]
  MAN --> PREF["Preference plist"]
  MAN --> TOK["Wrapped token file"]
  MAN --> IMG["Generated images with metadata"]
  MSG --> TABLE["Correlation table"]
  PREF --> TABLE
  TOK --> TABLE
  IMG --> TABLE
  PKG --> TABLE
  TABLE --> FIND["Finding with limits"]
```

The diagram shows that all artifacts feed one correlation table. The table is derived output. Each source keeps its own hash and path.

## Dataset Source

The dataset is prepared by the academy from generated source data. It contains no real personal information. If you create the set yourself, record the generation script and its hash. No third-party dataset is used.

## Dataset Licensing Information

The synthetic evidence is supplied for educational use in this course and carries no third-party personal data restrictions. SQLite is in the public domain. Any tool supplied by the academy carries its own licence. Do not redistribute the evidence set outside the course without permission.

## Setup Instructions

1. Create `lab_original`, `lab_working`, and `lab_output` folders.
2. Copy the backup and the ADB capture into `lab_original` and set them read-only.
3. Hash every file and record the digests.
4. Read the metadata plist and record the device identity and iOS version.
5. Parse the manifest and list all domains with file counts.
6. Select the generated messaging domain and record its files with original paths.
7. Copy those files into `lab_working` under readable names.

Record each action with a time. Do not open any database inside `lab_original`.


## Safety Requirements

Use the isolated lab network and the supplied synthetic evidence. Do not connect the lab to a production network. Do not run commands on the host or on a device that contains private data. Keep the original evidence read-only and analyze only the verified working copy. Replace placeholder paths, hashes and versions with values observed in your lab. Use an emulator, test device or synthetic backup. Never bypass a lock on a personal device.

## Evidence Preservation Instructions

Preserve the original backup and capture. Work only on copies. Hash each copy and compare with the source. Store queries, exports, and the correlation table in `lab_output`. Never write derived data into `lab_original`. If a tool creates a journal beside a database, confirm that it is in the working folder. A change to an original invalidates the exercise.

## Step-by-Step Procedure

1. Verify the evidence and record hashes.
2. Inventory domains and select the generated application.
3. Copy the database, plist, token file, and images into `lab_working`.
4. Export the database schema and selected rows.
5. Read the preference plist keys and values.
6. Record the token file as an opaque artifact; do not unwrap it.
7. Read image metadata and record only generated fields.
8. Build a correlation table with one row per artifact and columns for source, path, hash, time, and supported statement.
9. Write a finding with observation, interpretation, and uncertainty separated.

Perform the steps in order. Inventory comes before analysis so nothing is overlooked. Record the exact command used for each step. If you skip a step, write why. A report that claims a complete examination should be able to show the inventory that supports that claim. A missing inventory is a gap that a reviewer will notice.

## Commands and Code

The following commands are illustrative. Validation status is `NOT_TESTED`.

```bash
sqlite3 lab_original/backup/Manifest.db \
  "SELECT domain, count(*) FROM Files GROUP BY domain ORDER BY domain;"
sqlite3 lab_original/backup/Manifest.db \
  "SELECT fileID, relativePath FROM Files WHERE domain LIKE '%messaging%';"
cp lab_original/backup/<fileID-msg> lab_working/messages.db
cp lab_original/backup/<fileID-plist> lab_working/prefs.plist
sqlite3 -readonly lab_working/messages.db ".schema" > lab_output/schema.txt
sqlite3 -readonly -header -csv lab_working/messages.db \
  "SELECT * FROM message LIMIT 20;" > lab_output/messages.csv
plutil -p lab_working/prefs.plist > lab_output/prefs.txt
sha256sum lab_output/* > lab_output/manifest.sha256
```

Purpose: inventory domains, find files, copy them, export schema and rows, read preferences, and hash output. Replace the file identifier placeholders with values from your manifest. Expected output is domain counts, manifest rows, a schema, a CSV, a preference dump, and a hash manifest. Errors: a wrong identifier copies the wrong artifact.

A Python correlation table builder:

```python
# NOT_TESTED - illustrative example for an authorized lab
import csv
import hashlib
import sys
from pathlib import Path

working = Path(sys.argv[1])
out = Path(sys.argv[2])
rows = []
for path in sorted(working.iterdir()):
    if path.is_file():
        digest = hashlib.sha256(path.read_bytes()).hexdigest()
        rows.append((path.name, str(path), digest, "statement recorded in report"))
with out.open("w", newline="", encoding="utf-8") as handle:
    writer = csv.writer(handle)
    writer.writerow(["artifact", "source_path", "sha256", "supported_statement"])
    writer.writerows(rows)
print(f"wrote {len(rows)} correlation rows")
```

The script lists working files with hashes and a placeholder for the supported statement. Execution: `python3 correlate.py lab_working lab_output/correlation.csv`. Fill the statement column by hand after analysis. Evidence integrity: read-only input. Limitation: the script cannot interpret artifacts.

## Expected Output

You should see a domain inventory, a list of files for the generated application, a schema, a CSV of message rows, a preference dump, and a correlation table with one row per artifact. The token file should remain opaque. The image metadata should contain only generated values. The package list from the ADB capture should include the generated application.

## Technical Explanation

Artifacts are created by application code and stored in containers. A backup captures eligible files under hashed names. The manifest maps those names to paths. Correlation means placing artifacts beside each other and noting which statements each supports. It does not mean merging them into one narrative. A preference key may explain configuration. A token file may explain capability. A message row shows stored content. None of them proves who acted.

The package list is a system-level observation from the emulator. It supports a claim that the application was installed. It does not support a claim about when it was used. The token file is wrapped and deliberately unreadable without authorized keys. Record it as an opaque artifact.

Correlation also has a time dimension. The backup was made at one time and the ADB capture at another. An artifact present in one and absent from the other may reflect the time gap. It may also reflect a difference in scope. Record the time of each source before interpreting a difference. A table with a source time column makes this visible to a reviewer.

The image metadata in this lab is generated by the setup script. In a real case, metadata comes from a camera or an editing tool. It may be changed by either. Never treat image metadata alone as proof of where or when a photo was taken. Record the source of the metadata and the limits of that source.

## Evidence Interpretation

Observation: the manifest maps a database to the generated messaging domain. Observation: the database contains rows with text and time values. Observation: the preference file contains a last used account key. Observation: the token file exists but is wrapped. Interpretation: the application stored messages and configuration. Uncertainty: the backup reflects one state, the account value may be a default, and cloud records were outside scope.

Write one finding per artifact group and one short correlation paragraph. Each finding should name the source path and hash. The correlation paragraph should state what agreement exists across sources. It should also list what remains untested.

An example of careful correlation reads like this. The database contains generated message rows. The preference file contains an account key. The package list names the same application. These three facts agree on the application. They do not agree on who used it or when. The token file shows that a credential was stored but not what it unlocked. The images carry generated metadata that matches the exercise source. The correlation paragraph should stop there and list the missing sources.

Resist the temptation to write a story that connects every artifact. A story is a hypothesis. A forensic report states what each source supports and where the sources stop. If you have a hypothesis, label it as such and list what would test it. This discipline is what makes a report useful to a reviewer who was not present.

## Alternative Explanations

Message rows may be generated by a test script. The account key may be a default set during installation. The token file may be a placeholder created for the lab. Image metadata may be written by a generation tool rather than a camera. A package list may include an application that was never opened. List these explanations and state which ones the setup record rules out.

## Validation Procedure

Confirm the backup hash matches the setup record. Confirm that no original file changed. Confirm that every copied artifact hash matches its source. Confirm the schema was exported before the row query. Confirm that the token file was not unwrapped. Confirm that the correlation table has one row per artifact and that each supported statement is written by hand. Record all check results.

A further check is to confirm that each supported statement names its source. A statement that says only "the data shows" is too vague. Rewrite it as "the messages database contains" or "the package list reports." This makes the table auditable. Another check is to compare the domain list from the manifest with the artifact list in the report. Any domain in the report should appear in the manifest. These checks catch the most common reporting errors in a multi-source lab.


## Verification

Verify the evidence identifier, source hash, acquisition method and tool version before analysis. Recalculate the working-copy hash and compare it with the recorded value. Confirm that output artifacts were written to the working directory and not to the evidence image. Record each command and its observed output. A successful lab produces the expected output and a consistent evidence trail.

## Limitations

The evidence is synthetic and simple. Real devices add encryption, sync, and complex schemas. The token file is not analysed. The ADB capture is a short snapshot. Image metadata is generated rather than captured from a camera. No cloud records are in scope. The backup reflects one point in time.

Real cases also involve multiple applications that share data through group containers and content providers. This lab uses one application so that the correlation is clear. When several applications hold similar records, the examiner must identify the sharing route before attributing creation to one application. Add that consideration to your report as a limitation of the simplified lab.


## Troubleshooting

If a backup is encrypted, record the lock state and stop rather than attempting recovery. Missing application data often means it was never included in the backup. Verify the tool supports the installed OS version.

## Cleanup Instructions

Keep the original hash record, the schema, the exports, the correlation table, and the report. Delete temporary copies that are no longer needed. Do not modify the original backup or capture. If the academy supplied the set, keep it available for review. Remove any values copied into personal notes.

## Review Questions

1. What does a message row support, and what does it not support?
2. Why is the token file recorded as opaque?
3. How does the manifest help correlate artifacts?
4. Why keep the correlation table separate from the finding?
5. Name two alternative explanations for a preference value.
6. What does the package list from ADB support?
7. Why is cloud scope a limitation in this lab?

## References

- [Apple Platform Security](https://support.apple.com/guide/security/welcome/web) — Apple. Accessed 2026-11-27.
- [App Security Overview](https://support.apple.com/guide/security/app-security-overview-sec58d6a6051/web) — Apple. Accessed 2026-11-27.
- [SQLite Documentation](https://www.sqlite.org/docs.html) — SQLite Project. Accessed 2026-11-27.
- [Android Debug Bridge](https://developer.android.com/tools/adb) — Android Developers. Accessed 2026-11-27.
- [NIST SP 800-101 Rev. 1, Guidelines on Mobile Device Forensics](https://csrc.nist.gov/pubs/sp/800/101/r1/final) — NIST. May 2014. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [SWGDE Digital Evidence Guidance](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
