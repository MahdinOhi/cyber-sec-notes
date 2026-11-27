---
title: SQLite Backup Lab
aliases:
  - Mobile SQLite from Prepared Backup
tags:
  - digital-forensics
  - mobile-forensics
  - sqlite
  - lab
type: lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Module 09 Mobile Forensics
difficulty: intermediate
---

# SQLite Backup Lab

> [!info]+ Key idea
>
> In this lab you work from a prepared synthetic backup, locate a database through the manifest, copy it into a working folder, and query it read-only. You will practice schema export, time conversion, and the habit of separating stored values from conclusions about people.

> [!warning]+ Scope warning
>
> Use only the prepared synthetic backup or one you create yourself. Do not access a real person's backup. Never write to the original backup or to a database copy you intend to preserve.

## Lab Title

SQLite Backup Lab: locating, copying, and querying a database from a prepared synthetic mobile backup, with WAL handling and time conversion.


## Objective

The objective of this lab is to practice sqlite backup on a prepared evidence set. The learner applies the documented procedure, records each step, and explains what the result supports. Completion requires the expected evidence artifacts and a written statement of limitations.

## Difficulty

Intermediate. You should be comfortable with a terminal and basic SQL. No prior mobile forensics experience is required.

## Estimated Completion Time

120 to 150 minutes. The time covers backup verification, manifest parsing, database copy, schema export, querying, time conversion, and the report.

The manifest database in this lab has a simple schema. A real backup may have more tables and more fields. Inspect the table list before writing a query. A query written from memory may fail on the version you have. A failed query is an observation to record, not a reason to guess at the data. Record the exact query text beside the result so another examiner can repeat it.

A database copy is a working artifact. It must be hashed before and after analysis. A change in its hash means the copy was modified, even if the change looks harmless. A query tool that creates a journal file beside the database has changed the working folder. Confirm that the journal appeared in the working directory and not in the original backup. This check is easy to forget and important to document.

## Learning Objectives

After finishing this lab you can:

1. Verify a prepared backup and record its hash.
2. Use a manifest to map a hashed file to an original path.
3. Copy a database and its WAL into a working folder without altering the original.
4. Export a schema before querying rows.
5. Convert stored time values and keep the originals.
6. State what a row supports and what it does not support about a person.
7. Explain how cloud sync can change the interpretation of a local row.

A database is only as reliable as the copy you query. In this lab you copy the database and its WAL into a working folder before running any query. That order matters. A query run inside the original folder may create a journal file and change the evidence. A query run on a complete working copy gives the same answer without that risk.

Write down the file identifier from the manifest before you copy. The identifier is the only reliable way to find a hashed file in the backup. A file picked by size or by a guessed name may be the wrong artifact. Record the identifier, the original path, and the hash of the copy in one row. That row becomes the link between the backup and every finding you write later.

A query result is only as good as the copy it came from. Before writing a finding, confirm that the working database hash matches the value you recorded when you copied it. If the hash changed, the copy was modified. Stop and recopy from the original. A changed working copy can produce rows that never existed in the backup.

Record the manifest file identifier beside the copied file name. Without that link, another examiner cannot tell which hashed file produced your export. The identifier, the original path, and the hash belong in one row. That row is the trail from evidence to finding.


## Prerequisites

Basic mobile platform concepts. Read `[[Mobile-Device-Architecture]]` before starting.

## Background Scenario

A training academy provides a synthetic backup folder that represents a device owned by a fictional test account. Your task is to find an application database, describe what it stores, and produce one careful finding. You do not have a physical device and you do not have cloud records. The limitations of that scope are part of the exercise.

> [!note]+ Fictional scenario
>
> The academy, the case number, and the test account are invented. All records in the backup are generated. No real personal data is present.

## Evidence Description

The evidence is a folder in a local backup format. It contains a metadata plist, a status plist, a manifest, and several hashed files. One hashed file is a SQLite database for a generated notes application. Another is a preference plist. A WAL file is present for the database. A few unrelated hashed files represent other application data.

The evidence has these properties:

- Backup type: local, unencrypted, synthetic.
- Database: one generated SQLite file with a notes table.
- WAL: present, small, containing recent generated rows.
- Time values: stored as Unix epoch seconds in one column and as a text string in another.
- Status: read-only after initial verification.

## Evidence Identifiers

Use a fixed identifier scheme.

| Field | Example | Meaning |
|---|---|---|
| Case number | `CASE-2026-TRAIN-11` | The exercise as a whole |
| Item number | `E-1101` | The prepared backup folder |
| Sub-item | `E-1101-01` | The database file inside it |
| Full reference | `CASE-2026-TRAIN-11/E-1101/E-1101-01` | Unique across the lab |

Record the backup folder hash and the database hash separately. The identifier stays fixed even if a file is copied or renamed.

## Authorization and Scope

The academy brief grants authorization. The scope covers one prepared synthetic backup and the derived files you create. Permitted actions are verification, manifest parsing, copying, read-only querying, time conversion, and reporting. The scope excludes cloud services, real devices, and any account other than the fictional test account.

Do not attempt to recover a password. Do not query any file that the manifest does not map to the notes application. If you need another file for context, record the reason before opening it. The scope also excludes any account other than the fictional test account. If a value in the database names a different account, note it and stop rather than expanding the search.

## Required Software

- The prepared synthetic backup folder.
- SQLite command-line tool or a SQLite browser.
- Python 3.10 or later with the standard library.
- A plist reader such as `plutil` or a Python plist library.
- A hash tool.
- A text editor.

All tools are available without a paid licence.

## Tool Versions

Record observed versions.

| Tool | Baseline | Check command |
|---|---|---|
| SQLite CLI | 3.40 or later | `sqlite3 --version` |
| Python | 3.10 or later | `python3 --version` |
| `plutil` or plist library | Current | Tool help |
| Hash tool | Coreutils or PowerShell | `sha256sum --version` |

Query output formatting changes between versions. Record what you actually ran.

## Lab Architecture

The diagram shows the evidence flow.

```mermaid
flowchart TD
  BAK["Synthetic backup folder"] --> VER["Verify and hash"]
  VER --> MAN["Read manifest mapping"]
  MAN --> COPY["Copy database and WAL to working folder"]
  COPY --> SCH["Export schema"]
  SCH --> QRY["Read-only queries"]
  QRY --> TIME["Convert time values"]
  TIME --> FIND["Finding with limitations"]
```

The diagram shows that the backup is never modified. Every query runs on a copy. The finding is the last step, after the evidence is understood.

## Dataset Source

The dataset is prepared by the academy for this exercise. It is generated from synthetic source data and contains no real personal information. If your instructor asks you to create the backup yourself, record the creation command and the source file hash. No third-party dataset is used.

## Dataset Licensing Information

The synthetic backup is supplied for educational use in this course. It carries no third-party personal data restrictions. The SQLite library is in the public domain. The Python standard library is distributed under its own licence. Do not redistribute the backup outside the course without permission.

## Setup Instructions

1. Create `lab_original`, `lab_working`, and `lab_output` folders in a dedicated lab directory.
2. Copy the prepared backup folder into `lab_original` and set it read-only.
3. Hash the backup folder contents and record the digests.
4. Read the metadata plist and the status plist. Record device identity, iOS version, completion state, and encryption state.
5. Query the manifest for the notes application domain.
6. Record the file identifier and original path of the database, the WAL, and the preference plist.

Do not open the database from inside `lab_original`. The first query must run on a working copy. If a tool insists on creating a journal file beside its input, that is another reason to work on the copy. Record the path of every file the tool creates. A tool that writes into the original folder has violated the preservation rule even if the database itself appears unchanged.


## Safety Requirements

Use the isolated lab network and the supplied synthetic evidence. Do not connect the lab to a production network. Do not run commands on the host or on a device that contains private data. Keep the original evidence read-only and analyze only the verified working copy. Replace placeholder paths, hashes and versions with values observed in your lab. Use an emulator, test device or synthetic backup. Never bypass a lock on a personal device.

## Evidence Preservation Instructions

Treat the backup folder as original evidence. Never modify a file inside it. Copy the database, its WAL, and the preference plist into `lab_working` using the file identifiers from the manifest. Hash each copy and compare with the source file. Record both hashes. Store query output and parsed tables in `lab_output`. A change to any original file invalidates the exercise.

## Step-by-Step Procedure

1. Verify the backup and record its state.
2. Parse the manifest and locate the notes application files.
3. Copy the database and WAL into `lab_working`.
4. Export the schema to `lab_output`.
5. Query the notes table and export rows.
6. Convert the epoch column to UTC and keep the original value.
7. Read the preference plist and record its keys.
8. Write one finding with observation, interpretation, and uncertainty in separate parts.

Perform the steps in order. The schema export comes before row queries so the column meanings are documented first.

## Commands and Code

The following commands are illustrative. Validation status is `NOT_TESTED`.

```bash
plutil -p lab_original/backup/Info.plist
plutil -p lab_original/backup/Status.plist
sqlite3 lab_original/backup/Manifest.db \
  "SELECT fileID, domain, relativePath FROM Files WHERE domain LIKE '%notes%';"
cp lab_original/backup/<fileID-db> lab_working/notes.db
cp lab_original/backup/<fileID-wal> lab_working/notes.db-wal
sqlite3 -readonly lab_working/notes.db ".schema" > lab_output/schema.txt
sqlite3 -readonly -header -csv lab_working/notes.db \
  "SELECT * FROM notes LIMIT 20;" > lab_output/notes_rows.csv
sha256sum lab_output/* > lab_output/manifest.sha256
```

Purpose: read metadata, find files, copy them, export schema, query rows, and hash output. The placeholder `<fileID-db>` must be replaced with the identifier from your manifest. Expected output is metadata text, manifest rows, a schema file, a CSV file, and a hash manifest. Errors: a wrong file identifier copies the wrong file. A query on a plain `cp` copy may miss WAL rows.

A Python export that converts time values:

```python
# NOT_TESTED - illustrative example for an authorized lab
import csv
import datetime
import sqlite3
import sys
from pathlib import Path

db = Path(sys.argv[1])
out = Path(sys.argv[2])
conn = sqlite3.connect(f"file:{db}?mode=ro", uri=True)
conn.row_factory = sqlite3.Row
rows = conn.execute("SELECT * FROM notes LIMIT 100").fetchall()
cols = list(rows[0].keys()) if rows else []
if "created" in cols:
    cols.append("created_utc")
with out.open("w", newline="", encoding="utf-8") as handle:
    writer = csv.DictWriter(handle, fieldnames=cols)
    writer.writeheader()
    for row in rows:
        item = dict(row)
        if "created" in item and item["created"]:
            stamp = int(item["created"])
            item["created_utc"] = datetime.datetime.fromtimestamp(
                stamp, datetime.timezone.utc).isoformat()
        writer.writerow(item)
conn.close()
print(f"exported {len(rows)} rows")
```

The script opens the database read-only, exports rows, and adds a UTC column. Execution: `python3 export_notes.py lab_working/notes.db lab_output/notes_export.csv`. Expected output is a count. Error handling: a bad time value raises an error in this simple version. Evidence integrity: read-only access, output only in `lab_output`. Limitation: the epoch assumption must be verified against a generated record you know.

## Expected Output

You should see a metadata summary, a manifest row naming the database and WAL, a schema text file, a CSV of note rows with an added UTC column, a preference key list, and a hash manifest. The number of rows depends on the prepared backup. The WAL should contain at least one row that is not in the main database when read alone. Confirm this by comparing two exports.

## Technical Explanation

A backup stores files under hashed names. The manifest is the only reliable map to original paths. Copying by file identifier avoids guesses. A WAL holds changes not yet merged into the main database. Copying only the database may omit the newest rows. Opening the database read-only prevents changes to the working copy.

Time values are stored by the application. A Unix epoch value is seconds from 1970. The conversion to UTC is a derived value. It must be recorded beside the original. The device clock may have been wrong, so a converted value is not proof of a real event time.

A second column in this database holds a text date. Text dates are easier to read but still need a timezone. A string without a timezone is ambiguous. Record it exactly and note that you did not assume a timezone. Comparing the text date with the epoch column can reveal the convention the application used. If the two disagree, report both rather than choosing one silently.

The preference plist is a separate source. A key in that file may describe a setting chosen by a user or a default written by the application. Do not treat a preference as proof of a choice without a record of how it was set. Read it beside the database rows and describe it as configuration.

## Evidence Interpretation

Observation: the manifest maps a hashed file to the notes database. Observation: the notes table contains rows with text and time values. Observation: a WAL file was present and copied. Interpretation: the application stored those notes in the backup state. Uncertainty: the backup was made at a specific time and may omit later changes. The rows may have been generated by a test process. A cloud sync source was outside scope.

Write the finding at the level of the backup. Say that the backup contained a database with those rows. Do not say that a person wrote the notes at a particular time. That claim would need independent evidence.

A good report structure for this lab has three labelled paragraphs. The first lists observations with their sources and hashes. The second states what those observations support about the device and the application. The third lists what was not tested and what alternative explanations remain. A reader can then see the boundary of the finding. This structure is more useful than a single paragraph that mixes all three kinds of statement.

Include the schema in the report appendix. A reviewer who can see the columns can judge whether the query captured the fields you claim to describe. Include the exact query text as well. A query that selects only some rows or columns can change what the finding appears to say. Recording it removes that ambiguity.

## Alternative Explanations

A row may have been generated by a test script rather than typed by a user. A time value may reflect a device clock that was set incorrectly. A missing row may have been deleted before backup or excluded from backup. A preference value may be a default rather than a chosen setting. List each explanation and state which ones the setup record rules out.

## Validation Procedure

Confirm the backup folder hash matches the value recorded at setup. Confirm that no original file changed. Confirm that the working database hash was recorded before and after querying. Compare an export made with the WAL against one made without it and record the difference. Confirm that the CSV contains both original and converted time values. Confirm that every output file appears in the hash manifest. Record each check result.

A useful extra check is to count rows in the schema-connected table and compare the count with the CSV row count. A difference may mean the query used a limit or that a tool skipped a row. Investigate before writing the finding. Another check is to confirm that the copied WAL file has the same size and hash as the source. These small checks protect against quiet errors that are easy to miss in a large export.


## Verification

Verify the evidence identifier, source hash, acquisition method and tool version before analysis. Recalculate the working-copy hash and compare it with the recorded value. Confirm that output artifacts were written to the working directory and not to the evidence image. Record each command and its observed output. A successful lab produces the expected output and a consistent evidence trail.

## Limitations

The lab covers one synthetic database. Real applications use more complex schemas and may encrypt values. The backup is unencrypted, so no password handling is exercised. Cloud records are outside scope. The epoch format is known from the setup record; in a real case it would have to be verified. The backup reflects one point in time. It cannot show records that were deleted earlier or created later. The application schema in this lab is simple and may not represent real messaging or call databases. A real case would also require consideration of sync sources and encryption. Record these limits in the report even if they seem obvious.


## Troubleshooting

If a backup is encrypted, record the lock state and stop rather than attempting recovery. Missing application data often means it was never included in the backup. Verify the tool supports the installed OS version.

## Cleanup Instructions

Keep the backup hash record, the schema, the exports, and the report. Delete temporary comparison files that are no longer needed. Do not modify or delete the original backup folder. If the backup was supplied by the academy, keep it available for review. Remove any values copied into notes if they are not needed for the finding.

## Review Questions

1. Why is the manifest needed to identify a hashed file?
2. Why must the WAL be copied with the database?
3. What does a row support, and what does it not support about a person?
4. Why keep the original time value beside the converted value?
5. How could cloud sync change the interpretation of a local row?
6. Why open the database read-only?
7. Name two reasons a row might be absent from the backup.

## References

- [SQLite Documentation](https://www.sqlite.org/docs.html) — SQLite Project. Accessed 2026-11-27.
- [SQLite Write-Ahead Logging](https://www.sqlite.org/wal.html) — SQLite Project. Accessed 2026-11-27.
- [Apple Platform Security](https://support.apple.com/guide/security/welcome/web) — Apple. Accessed 2026-11-27.
- [Back up and restore your iPhone](https://support.apple.com/en-us/108935) — Apple. Accessed 2026-11-27.
- [NIST SP 800-101 Rev. 1, Guidelines on Mobile Device Forensics](https://csrc.nist.gov/pubs/sp/800/101/r1/final) — NIST. May 2014. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [SWGDE Digital Evidence Guidance](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
