---
title: Android Application Databases
aliases:
  - Android App Databases
  - Android SQLite Artifacts
tags:
  - digital-forensics
  - mobile-forensics
  - android
  - sqlite
type: architecture
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Android and iOS Depth
difficulty: intermediate
---

# Android Application Databases

> [!info]+ Key idea
>
> Most Android applications store structured data in SQLite databases inside their private directories. Shared preferences store settings in small XML files. For an examiner, these files are the richest source of application-level facts, but they are owner-protected and may be encrypted by the application.

> [!warning]+ Evidence integrity rule
>
> Preserve the original evidence. Analyze a verified working copy. Record the evidence identifier, hashes, tool names and versions, timezones, and every transfer. A matching hash supports integrity. It does not prove authenticity or correct collection.

---

## 1. Fundamentals: How Applications Store Data

An Android application needs to keep data between launches. It may store a user's settings, cached records, message history, or application state. Android offers several storage options. Structured data usually goes into a SQLite database. Simple key-value settings go into shared preference files. Raw files go into the application's private file directory. Temporary data goes into a cache directory. Each option creates different artifacts for the examiner.

SQLite is a small, self-contained relational database engine. It stores an entire database in one file. Applications use it because it needs no server and works well on mobile devices. The database file has a defined format with tables, indexes, and a schema. An examiner can open a copy with a SQLite browser and query the tables. The structure itself is evidence of what the application chose to record.

Shared preferences are XML files that hold small values such as a setting or a token. They are easy to read once access is available. They often contain useful artifacts such as the last logged-in account or a flag that a feature was enabled. An examiner should collect them beside the databases.

Every database file should be recorded with its full path, size, owner, and hash before any query is written. This simple step makes the later analysis traceable and protects the original data from accidental change.

### 1.1 Core terminology

| Term | Meaning |
|---|---|
| SQLite | A self-contained relational database stored in one file |
| Schema | The definition of tables and columns in a database |
| Table | A set of rows with named columns |
| Row | One record in a table |
| WAL | Write-Ahead Log, a file holding changes before they are merged |
| Journal | A rollback file used to protect database integrity |
| Shared preference | An XML file holding key-value settings |
| Content provider | An interface that lets an application share data |
| Cursor | A result set returned by a database query |

### 1.2 A simple example

A notes application stores each note as a row in a table with columns for title, body, and a time value. The database file sits in `databases/notes.db`. The application also stores a preference file with a setting for dark mode. An examiner who can read these files finds notes and a setting. The rows show what the application stored. They do not show who typed the text or when a person read it. That distinction is essential.

When the application writes a new note, SQLite may record the change in a WAL file before merging it into the main database. If the application is stopped before the merge, the WAL file may contain the newest record. An examiner who reads only the main database may miss it. Collect all files in the directory, including WAL and journal files.

### 1.3 Why databases matter in forensics

Application databases often hold the most meaningful user-level artifacts on a phone. Messages, contacts, call records, location points, and browsing history are stored in databases. The schema reveals what the application considered important. Rows reveal recorded events. Timestamps support timelines. But databases are also fragile evidence. They can be modified by the application, encrypted by the developer, or partially written at acquisition time.

### 1.4 Storage location and the sandbox

Databases live under `/data/data/<package>/databases/`. The sandbox protects them, as explained in [[Android-Application-Sandbox]]. A standard shell cannot read them. An examiner obtains them through an authorized backup, a privileged acquisition on a test device, or an image with keys. Each route has a different scope and a different set of limits. Record the route used. A route that works on one Android version may fail on another, so verify the method on a controlled device before relying on it in a case. State in the report that the database was obtained through that route rather than implying direct access to the device storage.

---

## 2. Technical Internals: SQLite Files and Behavior

### 2.1 Database file structure

A SQLite database file begins with a header that identifies the format and page size. The rest of the file is organized into pages. Pages hold table data, index data, and the schema. The examiner does not need to parse pages manually. A SQLite library or browser handles this. Understanding the structure helps explain why a database may be partially written or why a deleted row may leave residue in a free page.

### 2.2 Write-Ahead Logging

In WAL mode, changes are appended to a `-wal` file. Readers see a consistent view by combining the main database with the WAL. A checkpoint merges the WAL into the main database. Until then the newest changes live in the WAL. An examiner must copy the database and its WAL together. Copying only the `.db` file can lose recent records. Record the WAL size and the presence of a `-shm` shared memory file.

### 2.3 Rollback journals

In rollback journal mode, SQLite writes the original pages to a journal before changing the database. If a transaction fails, the journal restores the original state. A leftover journal file may indicate an interrupted transaction. An examiner can sometimes recover intended changes from a journal. Treat this as a specialised technique and document it carefully.

### 2.4 Free pages and deleted records

When a row is deleted, SQLite may mark space as free without erasing the bytes. A raw scan of the database file may find fragments of deleted records. Recovery is uncertain because the space may be reused. An examiner should report such fragments as possible remnants, not confirmed records. Carving from a database is less reliable than reading live rows.

### 2.5 Timestamps in databases

Applications store time in several forms. Common forms include Unix epoch seconds or milliseconds, ISO text strings, and platform-specific formats. The column name does not guarantee the format. An examiner must inspect sample values and compare them with known events. Timezones matter. A value in UTC must be converted for the report and the original preserved. Clock drift on the device can shift values. Never claim that a timestamp proves when a person acted.

### 2.6 Shared preferences XML

Shared preferences are stored as XML files with a map of keys to values. Values may be strings, numbers, booleans, or sets. Some applications store encoded values. A preference file is small and easy to parse. It often holds a flag that changes during use, such as a first-run marker. An examiner should hash the file and record its path and owner.

The diagram below shows how application data is organised and where it sits.

```mermaid
flowchart TD
  APP["Application process"] --> DB["databases folder"]
  APP --> PREFS["shared_prefs folder"]
  APP --> FILES["files folder"]
  APP --> CACHE["cache folder"]
  DB --> MAIN["notes.db main database"]
  DB --> WAL["notes.db-wal changes"]
  DB --> SHM["notes.db-shm shared memory"]
  MAIN --> TABLE["Tables and schema"]
  PREFS --> XML["Key value XML file"]
  CACHE --> TEMP["Temporary copies"]
```

The diagram shows that a database is a set of files, not one file. Collecting the whole directory preserves the WAL and shared memory files. The cache folder holds temporary copies that may be deleted quickly.

### 2.7 Content providers

A content provider lets an application expose selected data to other applications. A provider may allow reads, writes, or both. Data reached through a provider is still stored in the underlying database. An examiner who finds shared records should identify the provider that exposed them. This explains how another application could hold a copy. It does not imply a sandbox failure.

### 2.8 Application-level encryption

Some applications encrypt their databases. The keys may be stored in the Android Keystore or derived from a user passphrase. An examiner may recover the database file but not its contents. The presence of encryption is an observation. The inability to read is a limitation. Do not attempt to defeat application encryption on evidence. See [[Android-Keystore]] for key storage concepts. An encrypted database may still reveal its file name, size, and modification time. These facts can support a finding that the application stored data without revealing the data itself.

---

## 3. Forensic Analysis: Working with Application Data

### 3.1 Observable evidence

Observations include file paths, sizes, owners, hashes, file types, WAL presence, schema definitions, row counts, and sample values. Each observation must keep its source. A schema is a fact about the file. A row is a fact stored by the application. Recording the source beside each value prevents a reader from mistaking an application record for an independent fact.

- Observation: `notes.db` contains a table named `notes` with a column `created_at`.
- Interpretation: the application recorded a creation time for notes.
- Assumption to avoid: assuming the time is accurate or set by a user.

### 3.2 Artifact creation and storage

Rows are created when the application writes data. Preferences change when settings change. WAL files grow during writes and shrink after checkpoints. Cache files appear and disappear. The examiner should capture files in a consistent order and hash them immediately. Volatile files should be captured first.

### 3.3 Supported conclusions

From a row the examiner can support a claim that the application stored that value. From a schema the examiner can describe the kinds of data the application records. From a preference file the examiner can describe a stored setting. None of these proves a person's action without additional evidence. State the claim at the application level.

### 3.4 Unsupported conclusions and alternatives

A stored note does not prove who wrote it. A location record does not prove that the device was at that place, because the value may have been entered manually or synced. A timestamp does not prove an action time. Alternative explanations include sync from cloud, test data, and background generation. List them.

### 3.5 Reliability and limitations

Database files copied while the application is running may be inconsistent. A WAL file may not be captured. An application may encrypt values. A tool may misread a custom timestamp format. Correlate with another source where possible. Record the acquisition method and any inconsistency.

### 3.6 Correlation with other evidence

Compare database rows with media files, log records, and cloud records where in scope. Agreement strengthens a finding. Disagreement needs an explanation, such as a sync delay or a deleted local copy. Each source must be independently documented.

### 3.7 Worked example

An examiner finds a messages database with a row containing text and an epoch timestamp. The application is a test messaging app on an authorized device. The examiner states that the database contains the text and the timestamp value. The interpretation is that the application recorded a message. The examiner does not state who sent it. A cloud record might show the sender but is outside scope. This limitation is written beside the finding.

### 3.8 Documentation checklist

Record the package name, full file path, file size, hash, owner, acquisition route, WAL presence, schema summary, tool name and version, and capture time in two timezones. Keep the raw copy and the query output together. Hash both.

---

## 4. Practical Implementation: Querying Databases

The commands below are for an authorized emulator or test device. Output shown is illustrative. Validation status is `NOT_TESTED`.

### 4.1 Copying a database set

```bash
adb shell run-as com.example.app tar -cf - databases shared_prefs > lab_output/appdata.tar
cd lab_output && tar -xf appdata.tar
```

`run-as` works only for debuggable applications on a test device. The `tar` command bundles the data folders into a stream that is written to the working directory. Expected output is an archive that expands into two folders. Interpretation: this is a controlled view of one application's data. Errors: a release build is not debuggable. Limitations: this is not a full image.

### 4.2 Inspecting a database with sqlite3

```bash
sqlite3 lab_output/databases/notes.db ".tables"
sqlite3 lab_output/databases/notes.db "SELECT name, sql FROM sqlite_master WHERE type='table';"
sqlite3 lab_output/databases/notes.db "SELECT * FROM notes LIMIT 5;"
```

The first command lists tables. The second prints the schema. The third prints sample rows. Expected output is text tables. Interpretation: the schema describes recorded fields. Errors: a locked or malformed file produces an error. Limitations: the WAL file is needed for the latest changes. Work on a copy.

### 4.3 A Python query script

Objective: export selected rows to CSV without modifying the database. Dependencies: Python 3.10 or later, standard library `sqlite3`.

```python
# NOT_TESTED - illustrative example for an authorized lab
import csv
import sqlite3
import sys
from pathlib import Path

database = Path(sys.argv[1])
out = Path(sys.argv[2])
uri = f"file:{database}?mode=ro"
conn = sqlite3.connect(uri, uri=True)
conn.row_factory = sqlite3.Row
cursor = conn.execute("SELECT * FROM notes LIMIT 100")
rows = [dict(row) for row in cursor]
columns = list(rows[0].keys()) if rows else []
with out.open("w", newline="", encoding="utf-8") as handle:
    writer = csv.DictWriter(handle, fieldnames=columns)
    writer.writeheader()
    writer.writerows(rows)
conn.close()
print(f"exported {len(rows)} rows")
```

The URI with `mode=ro` opens the database read-only. Expected output is a count. Interpretation: the CSV is derived output. Error handling: a missing table raises an error. Evidence integrity: the database is never written. Limitation: the script assumes a table named `notes`.

### 4.4 Parsing a preference file

```python
# NOT_TESTED - illustrative example for an authorized lab
import xml.etree.ElementTree as ET
import sys
from pathlib import Path

root = ET.parse(sys.argv[1]).getroot()
for item in root.iter("string"):
    print(item.get("name"), "=", item.text)
```

This script prints string values from a preference XML file. Execution: `python3 prefs.py lab_output/shared_prefs/settings.xml`. Expected output is name and value pairs. Interpretation: values are stored settings, not proof of user action. Error handling: malformed XML raises a parse error. Limitation: other value types are not printed.

### 4.5 Preserving the WAL

Copy the `.db`, `.db-wal`, and `.db-shm` files together into the working directory. Open the `.db` copy with the WAL present so the tool can read recent changes. Record the presence and size of each file. Never delete a WAL file from a working copy.

---

## 5. Advanced: Analysis Under Real Conditions

### 5.1 Automation of database collection

A script can collect all database and preference files for a set of packages into a structured folder with a manifest. Each file is hashed at capture. The manifest links the file to its package and path. Automation reduces the chance of missing a WAL file. It does not replace review of each database.

### 5.2 Timeline construction

Rows may carry timestamps in different formats. Convert each to a common timezone and keep the original value. Place rows on a timeline with file system timestamps and other artifacts. A row timestamp records when the application stored the value. It does not prove when a person acted. Label each event with its source.

### 5.3 Cross-source correlation

Correlate database rows with media files, location data, and cloud records where lawful. Agreement raises confidence. Disagreement may result from sync timing or deletion. Keep each source separate and document the correlation method.

### 5.4 Encrypted evidence

An application database may be encrypted at the file level or at the value level. An examiner may see the file and schema but not the values. Record the observation and the limitation. Do not attempt to recover keys from evidence. Key storage concepts are in [[Android-Keystore]].

### 5.5 Anti-forensic indicators

An unusually small database, a missing WAL, or a recently modified preference file may indicate clearing or reset. Each has a legitimate explanation, such as an application update. Report observations and alternatives.

### 5.6 Large-scale processing

Case-scale analysis benefits from a standard export format. Export schemas and selected rows into a database that supports queries across applications. Keep raw copies in controlled storage. Derived exports are analytical output.

### 5.7 Research considerations

Database formats and storage models change with Android versions. Scoped storage changes where files appear. Test tools against a controlled device before relying on results. Treat new format claims as hypotheses until verified. Keep notes on which tool versions read which schema versions so that a past export can be reproduced.

### 5.8 Final caution

A database records what an application stored. It does not record a person's intent. Keep observation, interpretation, and uncertainty separate in every finding. A row is a fact about a file. A pattern across rows is an interpretation. A claim about a person is a further step that needs evidence from outside the database. Mark each step clearly so a reviewer can follow the chain.

### 5.9 Choosing a collection method

The collection method decides what an examiner can see. An authorized backup may include application databases when the application allows backup. A privileged shell on a test device can copy the whole directory. A physical image may contain the raw files but encrypted. Each method has a different effect on the device and a different scope. Record the method before analyzing any file. Do not switch methods silently. If a second method is needed, document why and record the additional artifacts it produced.

A backup may not include files that the application marked as excluded from backup. A privileged copy may capture a WAL that a backup omits. An image may capture deleted pages that a logical copy never sees. These differences explain why two methods can produce different row counts. Neither result is automatically wrong. Report each method with its output.

### 5.10 Understanding schema as evidence

The schema of a database is a statement by the application developer about what the application records. A table named `messages` with columns for sender, body, and time tells the examiner the application tracks those fields. An empty table is still meaningful. It shows that the application was designed to record that data even if no rows exist. An examiner should export the schema as a separate artifact and describe it in the report. This is safer than relying on a screenshot of a query tool.

Schema changes across versions can explain missing columns. An application update may add a table or rename a column. If database rows seem to lack expected fields, check the installed version and the schema. Do not conclude that data was deleted simply because a column is absent.

### 5.11 Handling inconsistent copies

A database copied while an application is running may be inconsistent. The main file may show one state while the WAL holds newer changes. A tool that opens only the main file will miss those changes. An examiner should copy all related files at once and hash them together. If the application is running, note that the snapshot may not represent a settled state. Where a consistent copy is required, use a method that the application or operating system supports for consistent backup. Describe the method in the report.

### 5.12 Time values and their traps

Application time values are a common source of error. Some store seconds since the Unix epoch. Some store milliseconds. Some store a text string that includes a timezone. Some store a relative value that the application converts at display time. An examiner should inspect several values and test them against a known event. A value that looks like seconds may actually be milliseconds, producing a date far in the future. Record the conversion rule and show a sample calculation. Keep the original value in the export.

Clock drift affects all time values on the device. A device clock that was wrong when a row was written will produce a wrong timestamp. Compare with network time or provider records where in scope. Never state that a timestamp proves when a person acted. State that the application recorded the value at that time according to the device clock.

### 5.13 A worked interpretation

An examiner examines an authorized test device and finds a database with a table of location records. Each row has a latitude, a longitude, and an integer time value. The examiner first converts the integer to a date and checks it against the device timezone. The rows span two days. The examiner states that the application stored location coordinates with those recorded times. The interpretation is that the application recorded location data. The examiner does not state that the device was physically at those coordinates. A location can be entered manually or received from another source. The report lists these alternatives and notes that no cloud records were in scope.

### 5.14 Reporting structure

A clear database finding has four parts. First, identify the artifact with package name, path, and hash. Second, describe the schema relevant to the finding. Third, present the rows or values with their original form and converted form. Fourth, state the interpretation and the limitations. Keep the original query output in the working folder so another examiner can repeat it. Hash the query output as derived evidence.

### 5.14a Free pages and residual data

SQLite reuses space when rows are deleted. The bytes may remain in a free page until new data overwrites them. An examiner can sometimes find fragments of deleted rows by scanning raw bytes. This is a specialised technique with a high risk of error. A fragment may be incomplete or may belong to an older version of the table. Report such a fragment as a possible remnant and never as a confirmed record. Confirm any claim with live rows or an independent source. Respect the integrity rule by working only on a copy.

### 5.14b Preference files as supporting evidence

Preference files are small but often contain the key that explains a database value. A flag may show that a feature was enabled. A stored account name may link a database row to a service. A first-run marker may show when the application was initialised. Read preference values beside database rows rather than in isolation. A preference file can also change after acquisition if the device is live. Capture it early and hash it. Treat an encoded value as unknown until the encoding is documented by the application or by a trusted source.

### 5.15 Common errors to avoid

Three errors appear often. The first is copying only the main database file and ignoring the WAL. The second is treating a stored value as a fact about the world rather than a fact about what the application stored. The third is converting timestamps without recording the timezone and the original value. Each error can be avoided by a fixed collection and reporting procedure. Make the procedure part of the lab routine. A fourth error is forgetting that an application may sync data from a cloud service. A local row may have originated elsewhere.

> [!note]+ Key limitation
>
> Analyze only data from authorized devices or synthetic datasets. Never bypass application encryption or access another person's private data. All examples here assume a test device you control.

---

## References

- [SQLite Documentation](https://www.sqlite.org/docs.html) — SQLite Project. Accessed 2026-11-27.
- [SQLite Write-Ahead Logging](https://www.sqlite.org/wal.html) — SQLite Project. Accessed 2026-11-27.
- [Android Data Storage](https://developer.android.com/training/data-storage) — Android Developers. Accessed 2026-11-27.
- [Android Application Sandbox](https://source.android.com/docs/security/app-sandbox) — Android Open Source Project. Accessed 2026-11-27.
- [Android Keystore System](https://developer.android.com/privacy-and-security/keystore) — Android Developers. Accessed 2026-11-27.
- [NIST SP 800-101 Rev. 1, Guidelines on Mobile Device Forensics](https://csrc.nist.gov/pubs/sp/800/101/r1/final) — NIST. May 2014. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [SWGDE Digital Evidence Guidance](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
