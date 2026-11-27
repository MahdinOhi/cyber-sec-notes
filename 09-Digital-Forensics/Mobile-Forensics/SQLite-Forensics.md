---
title: SQLite Forensics
aliases:
  - SQLite File Forensics
  - SQLite Artifact Analysis
tags:
  - digital-forensics
  - mobile-forensics
  - databases
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Module 09
difficulty: advanced
---

# SQLite Forensics

> [!info]+ Key idea
>
> SQLite stores rows in pages organized as B-trees, and deleted rows may remain in free space until reused. WAL and journal files hold transactions that are not yet in the main database, so an examiner must collect all related files and work on a copy before interpreting a record.

SQLite is the most common database format on mobile devices. It appears in Android system stores, iOS Core Data stores, and thousands of third-party applications. An examiner who understands SQLite can find artifacts that a simple query misses. This note explains the file layout, journaling modes, deleted data recovery, and careful interpretation. Broader database concepts are in [[Mobile-Databases]].

## Fundamentals

### Definition and Purpose

SQLite is a library that implements a self-contained SQL database in a single file. It needs no server process. It is widely used because it is small, reliable, and available on many platforms.

For forensics, SQLite matters because it preserves structure. A row has typed values. Tables relate to each other. A schema records the developer's intent. Even when content is deleted, page structures may retain evidence.

### Why SQLite Forensics Matters

A normal query reads only live rows. It cannot see deleted content. It cannot see transactions held in a write-ahead log if the examiner opened only the main file. It may convert a timestamp incorrectly if the unit is unknown.

SQLite forensics fills those gaps. The examiner learns to read the file as a structure and to verify what a tool reports. This is especially important when a case depends on a message that was deleted or a record that appears only in a WAL file.

### Historical Background

SQLite was released in 2000 as a small embedded database library. Its file format has remained stable, which is one reason it became popular. A database created years ago can often still be opened by a current version.

The main change over time has been journaling. Rollback journals were the default for many years. WAL mode was added in version 3.7.0 in 2010. WAL mode changed what a forensic examiner must collect. A database created in WAL mode may hold recent commits only in a separate file.

SQLite documentation also records a rare WAL-reset bug affecting versions 3.7.0 through 3.51.2, fixed in 3.51.3 in March 2026. The existence of such bugs is a reason to record the SQLite version used for examination. It is not a reason to distrust every result. Validation on synthetic data remains the practical control.

### Key Terms

- Page is the fixed-size unit of storage in a SQLite file.
- B-tree is the balanced tree structure used for tables and indexes.
- Cell is a record inside a page.
- Overflow page holds content too large for one page.
- Freelist is the set of pages not currently used by live data.
- Journal is a file used in rollback mode to restore a previous state.
- WAL is the write-ahead log used in WAL mode.
- Checkpoint is the process of copying WAL content into the main database.
- Varint is a variable-length integer encoding used in SQLite records.
- Schema table is `sqlite_master`, which stores definitions of tables and indexes.

### What an Examiner Can Learn

SQLite analysis can answer several questions.

- Which tables and columns did the application define?
- How many live rows are in each table?
- Do free pages contain rows that were deleted?
- Are recent transactions stored in a WAL file?
- What journal mode was in use at collection time?
- Are timestamps stored in seconds, milliseconds, or another unit?

Each answer is an observation. It does not by itself establish who acted or when a person acted.

## Technical Internals

### The Database File

A SQLite database file begins with a header. The header contains a magic string, the page size, journal mode indicators, and counters. The first byte sequence is a standard signature that tools use to identify the file.

The file is divided into pages. Page one contains the header. Other pages hold interior or leaf B-tree pages, overflow pages, or free pages. A table's rows are stored in a B-tree. An index is stored in another B-tree. The `sqlite_master` table is itself a table that describes all other objects.

A row is encoded as a record with a header and a body. The header describes column types and lengths. The body holds values. Integers use a compact varint encoding. Text and blobs may span overflow pages.

Forensic consequence: a row is not a line of text. A string search may find a value but not its column. Proper parsing needs the schema and the page structure.

### Page Structures in More Detail

An interior table B-tree page holds keys and pointers to child pages. A leaf table B-tree page holds the actual cells. Each cell contains a row identifier, the size of the record payload, and the record itself. Overflow pages hold payload bytes that do not fit in one page.

An index B-tree holds key values and row identifiers. An index can be used to find a row quickly. It can also preserve a value after the table row changes. An examiner who finds a value only in an index should not assume that the corresponding row still exists.

The page header records the number of cells and the start of the cell content area. Freeblocks inside a page record space that is no longer used. A deleted cell may leave a freeblock with intact bytes. A page-level tool can sometimes reconstruct the record from that space.

The free list is a chain of pages. The first free page holds a count and pointers. Other free pages may hold old content. A database that has never deleted rows may have an empty free list. A database that has been compacted may have a small free list even after heavy deletion.

### Journal Modes

SQLite's default transaction mechanism is a rollback journal. The original content is written to a separate journal file before the database is changed. A commit occurs when the journal is deleted. If a crash occurs, the journal is used to restore the prior state.

WAL mode inverts this. The original content stays in the database file. New content is appended to the WAL file. A commit is a marker appended to the WAL. A checkpoint later copies WAL content into the database. SQLite documentation states that WAL mode became available in version 3.7.0 in 2010.

The examiner collects the main file, the `-wal` file, and the `-shm` file when present. The SQLite documentation warns that a database separated from its WAL file may lose committed transactions or become inconsistent.

### WAL Frames and Checkpointing

A WAL file is made of frames. Each frame contains a page image and a header with a page number and a commit marker. A transaction may span several frames. A frame with a commit marker indicates that the transaction was committed.

A reader remembers the last valid commit marker at the start of a read transaction. That point is called the end mark. The reader then looks for the latest version of each page before that end mark. If the page is not in the WAL, the reader uses the main database file. This is why a WAL file must stay with its database file.

A checkpoint copies WAL pages into the main database. It can run while readers are active, but it must stop at a page that a reader is using. SQLite documentation notes that automatic checkpointing typically runs when the WAL reaches about 1000 pages. A long-running read transaction can prevent a checkpoint from completing, which makes the WAL grow.

Forensic consequence: the presence of a large WAL file is not suspicious by itself. It may reflect a long read transaction or a busy application. A WAL file that ends with an incomplete transaction may indicate an interrupted write or a crash. Neither proves user action.

### The Free List and Deleted Rows

When rows are deleted, pages may be added to the free list. The first page of the free list stores a count and pointers to other free pages. A free page may still contain the old row data.

Recovery requires scanning free pages for record structures that match the schema. A recovered row is unverified until it can be parsed with the expected column types. A partial row should not be reported as a complete record.

Database compaction or `VACUUM` removes free pages and rewrites the file. After that, deleted rows may be gone. TRIM on flash storage may also clear the bytes. The examiner does not promise recovery.

### Schema Discovery

The examiner reads the schema first.

```sql
SELECT type, name, tbl_name, sql
FROM sqlite_master
ORDER BY type, name;
```

The `sql` column contains the original creation statement. It shows column names, declared types, and constraints. From it, the examiner decides which columns hold timestamps and which hold identifiers.

A related query reports journal mode and page information.

```sql
PRAGMA journal_mode;
PRAGMA page_size;
PRAGMA page_count;
PRAGMA freelist_count;
```

These values describe the working copy. They may differ from the collection state if a query triggered a checkpoint. The examiner records the values observed on the original collection separately.

### Varints and Record Headers

SQLite uses a variable-length integer format. A varint uses one to nine bytes. Small values use fewer bytes. The encoding stores seven bits per byte and uses the high bit to indicate continuation. An examiner who reads a fixed-width integer from a record will misread values.

A record begins with a header size varint. The header then contains a serial type for each column. Serial types describe whether the value is null, an integer of a certain width, a float, text, a blob, or a constant. The body follows the header. Text and blob lengths are derived from the serial type.

This structure explains why a row cannot be interpreted without the schema. The serial types tell the parser how many bytes each value occupies. The schema tells the parser what the column means.

### Timestamp Storage

SQLite has no dedicated date type. Applications store time as integers, floats, or text. Common conventions include Unix seconds, Unix milliseconds, Unix microseconds, and Apple Cocoa seconds.

The examiner determines the unit from documentation and from magnitude. A value near 1.7 billion suggests Unix seconds for a recent date. A value near 1.7 trillion suggests milliseconds. Cocoa seconds count from the year 2001. Magnitude is a clue only. Validation with a synthetic record is required.

A timezone is a separate question. A database may store UTC. A report that presents local time must state the offset used.

### WAL-Specific Considerations

SQLite documentation records that WAL mode persists across database reopen. It also notes that read-only access to WAL databases was limited before version 3.22.0 of 2018. An examiner using an old SQLite build may fail to open a WAL-mode copy correctly.

The same documentation describes a WAL-reset bug affecting versions 3.7.0 through 3.51.2 in rare concurrent write and checkpoint conditions. It was fixed in version 3.51.3, released in March 2026, with backports for some earlier releases. This is a reason to use a current SQLite version for examination and to record that version. The bug is rare and does not excuse poor collection practice. It illustrates that database tools have defects like any other software.

### File Identification

A SQLite file begins with a fixed magic string. A tool that checks this signature can find databases with unusual or missing extensions. The check is a useful discovery step. It is not a validation of content, because part of the file may be encrypted or damaged.

A file that has the signature but fails to open may be inconsistent. Opening it on a copy may trigger recovery. The examiner records the original hash before that attempt. If recovery succeeds, the result is a recovered view, not the original file.

### Encryption

Some applications encrypt SQLite files. An encrypted file does not have the standard header. A SQLite tool reports that the file is not a database. The examiner records this result and does not guess at keys. Lawful key access is required.

## Forensic Analysis

### Observable Evidence

SQLite evidence includes the header, page count, freelist count, schema, live rows, free page remnants, WAL frames, and journal contents. Each observation has meaning and a limit.

A freelist count shows how many pages are currently free. It does not show what those pages contained. A WAL frame shows a committed change. It does not show who made the change. A schema shows developer intent. It does not show application behavior.

### Artifact Creation

Rows are created by application code through SQL statements. The database engine writes pages and maintains indexes. It does not know the meaning of the values. A message body is just text to SQLite.

The examiner identifies the application from the path or manifest. Then the schema gives meaning to columns. Only after that can a row be interpreted.

### Deleted Record Recovery

A careful recovery workflow follows these steps.

1. Hash the collected main file, WAL, and journal.
2. Work on a duplicate in the derived folder.
3. Read the schema from the duplicate.
4. Identify free pages.
5. Search free pages for record headers matching the schema.
6. Parse each candidate and check column types and ranges.
7. Compare candidates with live rows to avoid duplicates.
8. Record each verified candidate with its source offset.
9. Label unverified fragments as unverified.

A recovered row supports the conclusion that the application once stored those values. It does not show when or why the row was removed.

### Supported and Unsupported Conclusions

A live row supports the conclusion that the working copy contained that row at query time. It does not prove the event occurred at the stated time. A WAL frame supports the conclusion that a transaction was committed to the WAL. It does not prove the transaction was checkpointed.

Alternative explanations include sync, restore, clock error, application update, and automated insertion. The examiner states them when they cannot be excluded.

### Reliability and Correlation

Structural metadata from the database engine is more reliable than values typed by users. A schema definition is strong. A message body is user-controlled. A page checksum where available is structural. A display name is not.

Correlation with other artifacts improves findings. A message row can be compared with a notification record. A media row can be compared with the image file. A call row can be compared with provider records. Each source remains separate.

### A Worked Deletion Case

Consider a synthetic messaging database. It has 500 live rows and a free list of 40 pages. A page-level tool finds 15 candidate deleted rows in free pages. Twelve parse completely with the expected column types. Three are fragments.

The examiner reports twelve verified deleted rows and three unverified fragments. Each verified row is labelled as a record that once existed in the database. The examiner does not state when the rows were deleted. The free list count shows that pages were available, not that deletion was recent.

An alternative explanation is application cleanup. A messaging application may prune old rows automatically. A sync service may remove local copies after uploading. The examiner lists these alternatives. Only a separate record of a delete action could support a stronger conclusion.

### Choosing a Tool

A tool should be chosen for the question. A SQL query answers questions about live rows. A page-level viewer answers questions about structure. A carving tool answers questions about deleted content. A backup parser answers questions about a specific backup format.

Each tool changes state in some way. SQL queries may trigger recovery. Carving tools write reports. The examiner hashes the collection before tool use and keeps all output in the derived folder.

## Practical Implementation

### Lab Environment

Use a synthetic SQLite database created for training. Work on a copy in a derived folder. Record the hash of the collected file before the first query.

### Example: Safe Read-Only Inspection

```bash
#!/usr/bin/env bash
# Operates on a synthetic working copy only.
set -euo pipefail

db="$HOME/mobile-lab/sqlite/working/messages.db"
out="$HOME/mobile-lab/sqlite/derived"
mkdir -p "$out"

sqlite3 "$db" ".schema" > "$out/schema.txt"
sqlite3 "$db" "PRAGMA journal_mode; PRAGMA page_size; PRAGMA page_count; PRAGMA freelist_count;" > "$out/pragmas.txt"
sqlite3 "$db" "SELECT name FROM sqlite_master WHERE type='table';" > "$out/tables.txt"

cat "$out/pragmas.txt"
```

Purpose: the script records the schema, pragmas, and table list. Installation: install the SQLite command line tool. Privileges: read access to the working copy. Expected output: four pragma values such as `wal`, `4096`, a page count, and a free page count. Interpretation: these values describe the copy at query time. Errors: an encrypted file produces an error message. Limitations: opening the copy may trigger recovery. The original collection is not touched.

Validation status: NOT_TESTED.

### Example: Read-Only Python Access

```python
import sqlite3
from pathlib import Path

db = Path.home() / "mobile-lab" / "sqlite" / "working" / "messages.db"
connection = sqlite3.connect(f"file:{db}?mode=ro", uri=True)

for row in connection.execute(
    "SELECT date, body FROM messages ORDER BY date LIMIT 10"
):
    print(row)

connection.close()
```

Objective: the script reads ten rows from a synthetic table. Dependencies are the Python standard library. Expected output is ten tuples with a numeric date and text. Interpretation: the numeric date needs a documented conversion before use in a timeline. Error handling: a missing table raises an error. Limitations: the query reads live rows only.

Validation status: NOT_TESTED.

### Command Notes

The SQLite command line tool provides a shell for queries and metadata commands. The `.schema` command prints creation statements. The `PRAGMA` statements report settings and counts. A dot command is not SQL and must be used inside the shell, not in a Python query.

The `page_size` value is usually set when the database is created. The `page_count` value may change as the file grows. The `freelist_count` value shows free pages at query time. A change between two examinations may indicate new deletion or compaction, but it may also reflect a checkpoint. Record all three values with the query time.

The Python example uses a read-only URI. This prevents accidental writes from the connection itself. It does not prevent recovery performed by the SQLite library when opening an inconsistent database. A working copy is still required. The hash of the collected file must be checked after the query session.

Common errors include a locked database message, an encrypted file message, and a missing table message. A locked database on a working copy usually means another process has it open. Close the other process and rerun. An encrypted file requires a lawful key. A missing table means the schema is different from what the script expected.

## Advanced Topics and Limitations

### Page-Level Verification

A tool that claims to recover deleted rows should be validated. Create a synthetic database, insert known rows, delete some, and run the tool. Compare the results with the known content. Record false positives. A tool that reports many unverified fragments should be used with caution.

### Backup-Specific Considerations

A backup may contain a database file without its WAL. If the source device was actively writing when the backup was created, the backup may be missing recent commits. An examiner should not treat a backup database as a perfect snapshot of the device. The backup timestamp and the database's internal timestamps are separate observations.

An encrypted iOS backup may store the database bytes in decrypted form while protecting other records. The manifest maps hashed file names to original paths. The examiner uses the manifest to find the database and then applies SQLite analysis to a copy. The backup itself remains unchanged.

### Automation

A case may contain hundreds of databases. An automated workflow identifies SQLite signatures, copies related WAL and journal files, reads schemas, and applies version-aware parsers. Output uses a common schema with source path, table, row identifier, timestamp, and value. The output is derived evidence.

### Relation to Other Domains

Byte-level file system concepts belong to `05-File-System-Analysis/`. Encryption concepts belong to `04-Cryptography/`. This note keeps the SQLite-specific explanation in the mobile domain and points to those paths for background. Avoid duplicating those explanations here. The mobile question is always which artifact was collected, from which application, at which device state.

### Limits to State

- The collection may not include WAL or journal files.
- The database version used for examination must be recorded.
- Deleted rows may be absent because of compaction, reuse, or TRIM.
- Encrypted databases cannot be parsed without lawful key access.
- Timestamps require a documented unit and timezone.
- The examples are synthetic and were not executed for this note.

### Final Review Checklist

A SQLite finding should state the source files collected. List the main database, the WAL file, and the journal file with their hashes. State the SQLite version used for examination. State whether the main file hash changed after querying. If it did, explain the recovery or checkpoint that caused the change.

State whether the result came from a live row, a WAL frame, or a free page. Those three sources have different meanings. A live row is current state. A WAL frame is a committed change that may not be checkpointed. A free page remnant is historical and may be partial.

### Common Student Errors

Students often trust a string search. A string in a page is not a row. It may be an index value, a fragment, or a value from a deleted record. Parse the page structure before calling it evidence.

Students also forget the WAL. A query on a copied main file can return fewer rows than the application saw. Collect and preserve all related files. This is a collection issue, not an analysis refinement.

### One More Distinction

A page-level tool may report a deleted row that is already present in an index. Do not count it twice. Compare row identifiers and values across sources before reporting a total. A duplicate count can overstate the amount of communication in a case.

### Practice Reminder

Keep a copy of the original WAL file. A query on a working copy may checkpoint the WAL and rewrite the main database. The original collection must stay unchanged. If a check shows that it changed, stop and document the event before continuing.

### Final Note on Tool Versions

SQLite itself evolves. A tool built on an old library may not read a newer file correctly. Record the library version used for every examination. A result that cannot be reproduced with the same version is weak. Validation on synthetic data is the only practical control available to a laboratory.

## Summary

SQLite forensics looks beyond live rows. The file is a set of pages with B-trees, a schema, and a free list. WAL and journal files hold transaction state. An examiner collects all related files, works on a copy, verifies deleted records, and states the limits of each finding.

The central discipline is verification. A string found in a page is not yet a row. A row is not yet an event. An event is not yet a person's action. Each step needs its own support, and the report should show where the support stops.

## References

- [SQLite documentation](https://www.sqlite.org/docs.html) — SQLite Consortium. Accessed 2026-11-27.
- [SQLite Write-Ahead Logging](https://www.sqlite.org/wal.html) — SQLite Consortium. Accessed 2026-11-27.
- [SQLite file format documentation](https://www.sqlite.org/fileformat.html) — SQLite Consortium. Accessed 2026-11-27.
- [SQLite command line shell](https://www.sqlite.org/cli.html) — SQLite Consortium. Accessed 2026-11-27.
- [ALEAPP: Android Logs Events And Protobuf Parser](https://github.com/abrignoni/ALEAPP) — Abrignoni and contributors. Accessed 2026-11-27.
- [iLEAPP: iOS Logs, Events, And Plist Parser](https://github.com/abrignoni/iLEAPP) — Abrignoni and contributors. Accessed 2026-11-27.
- [NIST SP 800-101 Rev. 1, Guidelines on Mobile Device Forensics](https://csrc.nist.gov/pubs/sp/800/101/r1/final) — NIST. May 2014. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
