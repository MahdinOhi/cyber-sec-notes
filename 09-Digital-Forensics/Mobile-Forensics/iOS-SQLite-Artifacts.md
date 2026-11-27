---
title: iOS SQLite Artifacts
aliases:
  - iOS SQLite Databases
  - iOS Database Forensics
tags:
  - digital-forensics
  - mobile-forensics
  - ios
  - sqlite
type: architecture
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Android and iOS Depth
difficulty: advanced
---

# iOS SQLite Artifacts

> [!info]+ Key idea
>
> iOS applications store structured records in SQLite databases inside their containers. Common artifacts include messages, calls, contacts, location, and browsing data. For an examiner, these databases hold the most detailed user-level facts in a backup, but their values must be interpreted as application records rather than proof of actions.

> [!warning]+ Evidence integrity rule
>
> Preserve the original evidence. Analyze a verified working copy. Record the evidence identifier, hashes, tool names and versions, timezones, and every transfer. A matching hash supports integrity. It does not prove authenticity or correct collection.

---

## 1. Fundamentals: SQLite on iOS

SQLite is a small relational database engine that stores a whole database in one file. iOS applications use it widely because it needs no server. A database holds tables with rows and columns. The table definitions form a schema. The schema tells an examiner what kind of data the application records. Rows hold the actual records.

iOS databases appear in backups and in file system images. In a backup they are found through the manifest, as described in [[iOS-Backups]]. In an image they sit inside application containers, as described in [[iOS-Application-Sandbox]]. An examiner copies a database into a working directory and queries it with a SQLite tool. The database must never be opened for writing.

Common artifact categories include messaging, calls, contacts, location, browsing, and application-specific data. Each category has a schema designed by the application developer or Apple. Schemas change between versions. An examiner should read the schema of the actual database rather than rely on a remembered table name.

An iOS database is a single file that contains a complete relational store. It needs no server and no separate index structure outside the file. That is why it suits a mobile device. An examiner can copy one file and query it on a workstation. The copy must be read-only, and the query must not change the file. A working copy that changes during analysis undermines the record.

The schema is the first thing to read. It lists the tables and columns chosen by the developer. It tells the examiner what the application decided to record. An empty table is still meaningful because it shows an intended data category. The rows then show what was actually stored. A report should include the schema so a reviewer can check the fields that were queried. Without it, a reader must trust the examiner's description of the columns.

Rows are application records. They are not direct observations of the world. A message row shows that the application stored text. A call row shows that it recorded an event. A location row shows that it stored coordinates. None of these identifies a person who acted. Sync can place a row on a device that never created it. The report should state that possibility beside the finding.

Before converting a time value, identify its format from the schema and from sample rows. A column named date may hold seconds, milliseconds, or text. A wrong conversion produces a plausible but wrong date. Compare a known value with the two candidate formats and record the test. Keep both the original and the converted value in the export. This is the only way a reviewer can check your work.

A database in a backup is reached through the manifest. The manifest gives the hashed name and the original path. Copy the file into a working folder under a readable name and record both. Never open the database inside the backup folder. A query tool may create a journal beside its input. That journal would change the evidence if the input were the original file.

The WAL file belongs with the database. Recent changes may live in the WAL and not yet be merged into the main file. An export that ignores the WAL can miss the newest rows. Copy both files and hash both. Note the WAL size in the report so a reviewer knows whether it was significant.

### 1.1 Core terminology

| Term | Meaning |
|---|---|
| SQLite database | A single file holding tables and indexes |
| Schema | The definition of tables and columns |
| Table | A set of rows with named columns |
| WAL | Write-Ahead Log holding changes before merge |
| plist | Property list, a structured file used for settings |
| Epoch | A reference time from which timestamps are counted |
| Column | One field in a table |
| Row | One record in a table |
| Query | A request for rows from a database |

### 1.2 A simple example

A messages database contains a table with rows for each conversation and message. Each row has columns for text, direction, and a timestamp. An examiner opens a copy of the database and reads the schema. Then the examiner selects a few rows. The rows show what the application stored. They do not show who typed the text or when a person read it. That distinction is essential.

A second example involves a call history database. A row records a number and a time. The row shows that the application recorded a call event. It does not prove who made the call or that the call was answered. Additional records would be needed.

### 1.3 Why SQLite artifacts matter

Databases give the most detailed view of application activity on iOS. They can show sequences of events, stored content, and metadata. They also carry risks. Values may be encoded, timestamps may use different epochs, and rows may be synced from other devices. An examiner who understands these risks can write careful findings.

### 1.4 Relationship to other sources

A database is one source among several. Keychain items from [[iOS-Keychain]] may explain an account. Container files from [[iOS-Application-Sandbox]] may explain configuration. Provider records may explain sync. Correlate these sources without merging them. Each source keeps its own collection record and hash. A finding should name the source that supports each part of the statement.

---

## 2. Technical Internals: Database Files and Time

### 2.1 Finding databases in a backup

Databases appear in the backup under hashed names. The manifest maps them to original paths such as `AppDomain/com.example.app/Library/Application Support/`. An examiner should search the manifest for paths ending in `.db`, `.sqlite`, or similar extensions. Some databases have no extension. Inspect the file type when the name is unclear. Record the original path from the manifest.

### 2.2 Reading the schema

The `sqlite_master` table holds the schema. A query against it lists every table and its definition. An examiner should export the schema before querying rows. The schema is a stable artifact that can be included in the report. It also helps interpret column names and value types.

### 2.3 Write-Ahead Logs

Some databases use a WAL file. Recent changes may live in the WAL rather than the main database. An examiner should copy the database and its WAL together. A copy of only the main file may omit the newest rows. Record the presence and size of a WAL file.

### 2.4 Time formats

iOS databases use several time formats. Some use seconds from the Unix epoch. Some use seconds from the Apple epoch, which starts at a different reference date. Some store a text string. An examiner must identify the format by comparing values with a known event. A wrong epoch produces a wildly wrong date. Record the conversion rule and the original value.

### 2.5 Encoding and opaque values

Applications may encode values before storing them. A value that looks like random bytes may be an encoded string or a binary plist. An examiner should report such a value as opaque unless the encoding is known from a trusted source. Guessing at encoded content risks a false finding.

The diagram below shows the path from a backup to a database finding.

```mermaid
flowchart TD
  BAK["Authorized backup"] --> MAN["Manifest maps hashed names"]
  MAN --> DBF["Database file in working copy"]
  DBF --> SCH["Read schema from sqlite_master"]
  SCH --> QRY["Query selected tables"]
  QRY --> VAL["Original values"]
  VAL --> CONV["Convert time values"]
  CONV --> FIND["Finding with limitations"]
```

The diagram separates the raw file, the schema, the values, and the interpretation. Each step must be recorded. A finding that skips a step is hard to defend.

### 2.6 Free pages and deleted rows

Deleted rows may leave fragments in free pages. Recovery is uncertain and may produce incomplete records. An examiner should treat such fragments as possible remnants. Confirm any claim with live rows or another source.

### 2.7 Database integrity and copies

Open databases read-only. Use a URI with `mode=ro` in Python or the SQLite tool's read-only option. Work on a copy. Record the file hash before and after analysis. A database that changes during analysis indicates that the working copy was not isolated.

---

## 3. Forensic Analysis: From Rows to Findings

### 3.1 Observable evidence

Observations include the original path, file hash, schema, row counts, and sample values. Each observation keeps its source.

- Observation: a table contains a row with a text value and an epoch number.
- Interpretation: the application stored that text and number.
- Assumption to avoid: assuming the number records when a person acted.

### 3.2 Artifact creation and storage

Rows are created and modified by application logic. Sync can insert rows that originated elsewhere. A backup captures rows that exist and are eligible at backup time. Deleted rows may not appear. Record the backup time.

### 3.3 Supported conclusions

From a row the examiner can support a claim that the application stored that value. From a schema the examiner can describe recorded fields. From a time value the examiner can describe a stored timestamp. None proves a person's action.

### 3.4 Unsupported conclusions and alternatives

A message row does not prove who typed the text. A location row does not prove that the device was at that place. A call row does not prove who held the phone. Alternative explanations include sync, test data, and application generation. List alternatives.

### 3.5 Reliability and limitations

Database analysis depends on a correct schema reading and time conversion. A partial copy may miss WAL changes. Correlate with other sources. Record tool versions and rules used.

### 3.6 Correlation with other evidence

Correlate message rows with Keychain account items. Correlate location rows with media metadata where in scope. Correlate call rows with provider records where lawful. Each source must be documented separately.

### 3.7 Worked example

An examiner finds a database with a call table. A row has a number and an epoch value. The examiner converts the value to a date in the report timezone and keeps the original. The finding states that the application recorded a call with that number and value. The examiner does not state who made the call. The report notes that provider records were outside scope.

### 3.8 Documentation checklist

Record the manifest path, file hash, WAL presence, schema export, query text, row counts, original values, conversion rule, timezone, tool name and version, and analysis time. Keep raw query output with the working copy. Add the backup date and the original path from the manifest so the database can be traced to its source. Record the tool's read-only mode explicitly. If a value could not be decoded, note that fact beside the value.

---

## 4. Practical Implementation: Querying Databases

The commands below are for an authorized backup you created. Output shown is illustrative. Validation status is `NOT_TESTED`.

### 4.1 Listing tables and schema

```bash
sqlite3 lab_output/messages.db ".tables"
sqlite3 lab_output/messages.db "SELECT name, sql FROM sqlite_master WHERE type='table';"
```

The first command lists tables. The second prints their definitions. Expected output is text. Interpretation: the schema describes recorded fields. Errors: a locked file fails. Limitations: a missing WAL may hide recent rows. Work on a copy.

### 4.2 Selecting rows

```bash
sqlite3 -header -csv lab_output/messages.db "SELECT * FROM message LIMIT 10;" > lab_output/messages_sample.csv
```

This exports ten rows to CSV. Expected output is a CSV file. Interpretation: each row is a stored record. Errors: a wrong table name fails. Limitations: values may be encoded. Hash the output.

### 4.3 A Python read-only query with time conversion

Objective: export rows with both original and converted time values. Dependencies: Python 3.10 or later, standard library.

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
rows = conn.execute("SELECT * FROM message LIMIT 100").fetchall()
fields = list(rows[0].keys()) if rows else []
if "date" in fields:
    fields += ["date_utc"]
with out.open("w", newline="", encoding="utf-8") as handle:
    writer = csv.DictWriter(handle, fieldnames=fields)
    writer.writeheader()
    for row in rows:
        item = dict(row)
        if "date" in item and item["date"]:
            try:
                value = int(item["date"])
                item["date_utc"] = datetime.datetime.fromtimestamp(
                    value, datetime.timezone.utc).isoformat()
            except (ValueError, OverflowError):
                item["date_utc"] = "unconvertible"
        writer.writerow(item)
conn.close()
print(f"exported {len(rows)} rows")
```

The script opens the database read-only, exports rows, and adds a UTC conversion when a `date` column exists. Execution: `python3 ios_query.py messages.db lab_output/messages.csv`. Expected output is a count. Interpretation: the CSV contains original and derived values. Error handling: bad time values are marked unconvertible. Evidence integrity: read-only access. Limitation: the epoch assumption must be verified for the actual database.

### 4.4 Verifying the time epoch

Before trusting a conversion, compare a known event with the stored value. If a message was sent on a known date, compute the expected epoch for both the Unix and Apple references. See which matches. Record the test and the result. Do not assume an epoch from another database. A value in milliseconds will also differ from one in seconds by a large factor. Check both the reference and the unit.

---

## 5. Advanced: Database Evidence at Scale

### 5.1 Automation of database export

A script can find all databases in a backup, export schemas, and sample rows. Store raw outputs separately from derived tables. Automation helps large backups. Review each database in scope.

### 5.2 Timeline construction

Database time values can be placed on a timeline with file timestamps and other artifacts. Convert all values to one timezone and keep originals. A database value records what the application stored. It does not prove a person's action.

### 5.3 Cross-source correlation

Correlate rows with Keychain items, container files, and provider records. Agreement strengthens a finding. Disagreement may result from sync or deletion. Document each source.

### 5.4 Encrypted evidence

Some databases are encrypted by the application. An examiner may see the file but not the values. Do not attempt to defeat encryption. Record the limitation.

### 5.5 Anti-forensic indicators

An unusually small database or many free pages may indicate clearing. Each has a legitimate explanation. Report observations and alternatives.

### 5.6 Large-scale processing

Fleet backups can be processed with the same export script. Store each export with the backup hash. Derived tables are analytical output. Keep raw data untouched.

### 5.7 Research considerations

Schemas and time formats change with iOS versions. Verify behavior on the version in the case. Treat new claims as hypotheses until tested.

### 5.8 Final caution

A database row is an application record. It is not a person's action. Keep the chain from file to row to finding explicit. A reader should see the manifest path, the schema, the query, and the conversion before reading the interpretation. Anything less invites a claim that the evidence does not support.

### 5.9 Common artifact categories

Messaging databases hold conversations and message records. Call databases hold call events. Contact databases hold stored contacts. Location databases hold coordinates and place records. Browsing databases hold history and cookies. Each category has a schema that changes between versions. An examiner should describe the schema observed rather than rely on a remembered layout. The category tells the examiner what kind of data to expect. It does not prove that a row was created by a user.

### 5.10 The problem of sync

A row in a local database may have been synced from another device. This is common with messages, contacts, and browsing history. An examiner should consider sync before attributing a row to the device. Provider records obtained through lawful process may show the sync source. Keep that record separate. Without it, state that the row was stored locally but its origin is unknown.

### 5.11 Interpreting deleted data

A deleted row may leave a fragment in a free page. Such a fragment is weak evidence. It may be incomplete or belong to an older schema. An examiner should confirm any claim with live rows or another source. Report a fragment as a possible remnant with explicit uncertainty. Never present a carved fragment as a complete record.

### 5.12 A case-style scenario

An authorized backup contains a messages database. The schema lists a table with message text and a time column. The examiner exports rows with original and converted values after verifying the epoch. The finding states that the database contained those rows. The examiner does not state who wrote the messages or when a person read them. The report notes that sync records were outside scope and that a WAL file was present and copied.

### 5.13 Final integrity reminder

Preserve the backup, work on copies, open databases read-only, and hash all outputs. Record the schema, queries, and conversion rules. Separate what the database stored from what the examiner inferred.

### 5.14 Exporting the schema as evidence

The schema is a stable artifact that should be exported before any row query. A tool can write each table definition into a text file. Hash that file and include it in the working folder. A schema lets another examiner see which columns existed at analysis time. It also helps when a later database version changes. A report that describes a table without including the schema asks the reader to trust the description. Including the export makes the finding verifiable.

### 5.15 Reading column names carefully

Column names are chosen by the developer. They may be abbreviations or internal names that do not match the displayed interface. An examiner should not assume that a column named `date` is always a creation time. It may be a modification time or an internal value. Compare sample values with known events before interpreting a column. Record the exact column name in the finding. If the meaning is uncertain, say so rather than assigning a friendly label.

### 5.16 Verifying time conversion with two references

iOS time values may use the Unix epoch or the Apple epoch. The difference is large, so a wrong choice produces an impossible date. An examiner can test both against a known event. Compute the expected value for each reference and compare with the stored number. The matching reference is the one to use. Record the test values in the notes. Apply the same rule to every column in the same database only after checking that column. Different columns may use different conventions.

### 5.17 Handling opaque and encoded values

A value that is not readable text may be encoded. Common encodings include binary property lists and compact binary formats. An examiner should first check whether a trusted tool can decode the value. If the encoding is unknown, report the value as opaque bytes. Do not guess at its meaning. A guess can turn a neutral record into a false claim. Record the hex value and its length so another examiner can revisit it.

### 5.18 The effect of application updates

An update may add a table, rename a column, or change how a value is stored. Rows created before the update may use the old format. An examiner who sees two formats in one table should check the installed version and look for a migration record. Do not discard rows in an unfamiliar format. Report them and describe the difference. Correlate with the build version recorded in the backup metadata.

### 5.19 Correlating with cloud records

Messages, contacts, and browsing data often sync to cloud services. A local row may have originated on another device. A provider record obtained through lawful process may show the origin and time. Keep the provider record separate from the local database. State which source produced each statement. Do not describe a synced row as created on the examined device without supporting evidence.

### 5.20 Working with WAL files

A WAL file holds changes not yet merged into the main database. An examiner should copy it with the database and place both in the working folder. Opening the database while the WAL is present lets the tool see the newest rows. If the WAL is missing, note that recent changes may be absent. Never delete a WAL file from a working copy. Hash it and record its size.

### 5.21 Reporting a database finding

A clear finding names the original path from the manifest, the file hash, the WAL state, the schema export, the query, and the rows selected. It states the original time values and the conversion rule. It then gives the interpretation and the limitations. It does not claim a person's action without a separate source. This structure lets a reviewer check each step.

### 5.22 A second worked example

An authorized backup contains a location database. The schema has a table with latitude, longitude, and a time column in Apple epoch seconds. The examiner verifies the epoch against a known event and converts the values. The finding states that the application stored those coordinates with those converted times. The examiner does not state that the device was physically present. The report notes that the data may have been synced and that no provider records were in scope.

### 5.14a Free-page carving and its uncertainty

A database page marked free may still contain bytes from a deleted row. A raw scan can find text fragments in such pages. The result is uncertain because the bytes may be partial, overwritten, or from an older schema. An examiner should label any carved fragment as a possible remnant. Confirm it against live rows or another source before using it. Report the method and the exact offset. Do not present a carved string as a complete record with a reliable time.

### 5.14b Database names and what they suggest

File names such as `call_history.db` or `sms.db` are useful leads. They are chosen by the developer and may not describe the full content. A database with a generic name may hold the most important records. An examiner should inspect the manifest paths and the schemas of all databases in scope rather than selecting by name alone. Record why each database was examined. This prevents missing artifacts stored under an unexpected name.

### 5.14c Counting rows and why counts change

A row count depends on the copy and the tool. A copy without the WAL may show fewer rows. A tool that cannot read a table may report zero. A database with free pages may hold rows not visible in the active table. An examiner should report counts with the file hash, WAL state, and tool version. Comparing counts across different copies without those details leads to false conclusions about deletion or activity.

### 5.23 Final integrity reminder

Preserve the backup, work on copies, open databases read-only, and hash all outputs. Record the manifest mapping, the schema, the queries, and the conversion rules. Keep observation, interpretation, and uncertainty in separate fields.

> [!note]+ Key limitation
>
> Analyze only backups you created or received through lawful authorization. Never bypass encryption or access another person's private data. All examples here assume a test backup you created.

---

## References

- [SQLite Documentation](https://www.sqlite.org/docs.html) — SQLite Project. Accessed 2026-11-27.
- [SQLite Write-Ahead Logging](https://www.sqlite.org/wal.html) — SQLite Project. Accessed 2026-11-27.
- [Apple Platform Security](https://support.apple.com/guide/security/welcome/web) — Apple. Accessed 2026-11-27.
- [Data Protection Overview](https://support.apple.com/guide/security/data-protection-overview-secf6276da5a/web) — Apple. Accessed 2026-11-27.
- [About Backups](https://support.apple.com/en-us/108935) — Apple. Accessed 2026-11-27.
- [NIST SP 800-101 Rev. 1, Guidelines on Mobile Device Forensics](https://csrc.nist.gov/pubs/sp/800/101/r1/final) — NIST. May 2014. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [SWGDE Digital Evidence Guidance](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
