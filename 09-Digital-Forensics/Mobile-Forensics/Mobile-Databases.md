---
title: Mobile Databases
aliases:
  - Mobile Application Databases
  - Smartphone Database Forensics
tags:
  - digital-forensics
  - mobile-forensics
  - databases
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Module 09
difficulty: intermediate
---

# Mobile Databases

> [!info]+ Key idea
>
> Most mobile artifacts live in databases, and SQLite is the dominant format on both Android and iOS. An examiner must understand schemas, timestamps, journals, and write-ahead logs before a row can be turned into a careful forensic finding.

A phone contains dozens of databases. Messages, calls, contacts, browsing history, media indexes, location records, and application content are usually stored as rows in structured tables. The database is the interface between application behavior and forensic evidence. This note explains the database types used on mobile devices, how to discover a schema, and how to interpret rows without overclaiming. Low-level SQLite file structure is covered in [[SQLite-Forensics]].

## Fundamentals

### Definition and Purpose

A mobile database is a structured store used by an operating system or application to keep records that can be queried. Databases provide efficient insert, update, and search operations. They also provide transactional guarantees, which means a set of changes is recorded completely or not at all.

For forensics, databases are valuable because they preserve relationships. A message row can reference a conversation row. A media row can reference a file path. A call row can reference a contact. These relationships let an examiner reconstruct context.

### Why Database Knowledge Matters

An examiner who treats a database as a text file will miss evidence. The rows are stored in pages with a binary format. Deleted rows may remain in free space. Recent changes may live in a write-ahead log rather than in the main file. Timestamps may be stored as integers in several units.

Database knowledge also prevents incorrect tool use. A tool that reads only live rows will not recover deleted content. A tool that ignores a write-ahead log will miss recent transactions. A tool that assumes a timestamp is Unix seconds may produce a date centuries away.

### History of Mobile Databases

Early phones kept records in vendor-specific binary files. A contacts list might be a fixed-size array. A message store might be a flat sequence of records. There was no standard query language, and each vendor tool had its own reader.

The adoption of SQLite changed this. SQLite is a small library with a stable file format and a SQL interface. It needs no server and little memory. Those properties fit mobile devices. Android exposed SQLite through its framework. iOS applications adopted it directly or through Core Data. As a result, an examiner can use one set of concepts across two platforms.

The file format has been stable, but journaling has changed. Older databases used rollback journals. Newer ones often use WAL mode. The SQLite project documented WAL starting with version 3.7.0 in 2010. The examiner must handle both modes because applications choose their own settings.

### Key Terms

- Schema is the definition of tables, columns, indexes, and relationships.
- Table is a set of rows with named columns.
- Row is one record in a table.
- Primary key is a column that uniquely identifies a row.
- Foreign key is a column that references a row in another table.
- Index is a structure that speeds up queries.
- Transaction is a group of changes treated as one operation.
- Journal is a file that supports rollback in SQLite.
- Write-Ahead Log, shortened to WAL, is a file that holds committed changes before they are copied into the main database.
- Free page is a page no longer used by live data.

### Scope Within This Domain

This note covers databases as evidence sources. It does not repeat the byte-level format of SQLite pages. That topic is in [[SQLite-Forensics]]. It does not repeat encryption concepts from `04-Cryptography/`. Use path text for those cross-domain references. The goal here is to make the examiner comfortable with schemas, queries, and interpretation, so that the deeper format note has a clear purpose.

### Database Types on Mobile Devices

| Database system | Where it appears | Forensic note |
|---|---|---|
| SQLite | Android system and apps, iOS apps | Dominant format; widely supported |
| Core Data store | iOS applications | Often backed by SQLite with a generated schema |
| Realm | Some third-party apps | Separate file format and parser |
| Property list | iOS settings | Structured but not a relational database |
| Shared preferences XML | Android settings | Key-value store, not relational |
| LevelDB | Some browser and app caches | Key-value store with log files |

An examiner identifies the format before choosing a tool. A SQLite parser will not read a Realm file. The file signature and directory context help.

## Technical Internals

### Relational Concepts for Beginners

A relational database stores data in tables. Each table has columns with names and types. Each row is one record. A primary key identifies a row. A foreign key points to a row in another table.

Consider a simplified messaging schema. A `conversations` table may hold a conversation identifier and a participant name. A `messages` table may hold a message identifier, a conversation identifier, a body, and a date. The conversation identifier in the messages table is a foreign key. A join query can combine the two tables to show a name with each message.

Joins are useful but must be handled carefully. If a participant name changed, the current value in the conversations table may not be the name that was displayed when the message was sent. The database stores the current state, not the history of display names. An examiner who reports a name should say which table supplied it.

Indexes speed up queries but also store copies of values. An index may retain a value that was removed from the main table. This can be useful for verification but can also mislead. A value in an index is still a database record, not proof of an event.

### SQLite Structure in Brief

A SQLite database is stored in one main file. The file is divided into fixed-size pages. The first page contains a header. Other pages hold B-tree structures for tables and indexes, overflow content, and free space. A schema table named `sqlite_master` records the definitions of tables and indexes.

SQLite supports transactions. In rollback mode, changes are written to a rollback journal and then into the database. In WAL mode, committed changes are appended to a separate file named with the `-wal` suffix. A checkpoint copies WAL content back into the main database. A shared memory file named with the `-shm` suffix supports readers.

The forensic implication is that a database is more than one file. An acquisition that copies only the main file may miss recent committed changes. The examiner collects the main file, the `-wal` file, and the `-journal` file together when present.

### Schema Discovery

The first query against an unknown database should be schema discovery.

```sql
SELECT type, name, tbl_name, sql
FROM sqlite_master
ORDER BY type, name;
```

This returns tables, indexes, views, and triggers with their creation statements. The creation statement shows column names and types. From it, the examiner decides which tables hold relevant records.

A second useful query counts rows.

```sql
SELECT name FROM sqlite_master WHERE type = 'table';
```

The examiner runs a count on each table of interest. A zero count may mean the table is empty, the application never used it, or the extraction incomplete. The count is recorded with the source path.

### Android System Databases

Android exposes several structured data stores through content providers.

- Call log records hold a number, call type, duration, and date.
- SMS and MMS records hold an address, body, date, and thread identifier.
- Contacts records hold names, phone numbers, and account metadata.
- Media store records hold paths, titles, dates, and dimensions.

The exact database names and columns vary across Android versions. A version-aware parser checks several candidate paths. The examiner records which path matched. A content provider query returns a view that may hide internal columns. A file extraction of the database may show more.

### iOS Databases and Core Data

iOS applications often use Core Data, a framework that maps objects to a SQLite store. The resulting file has a generated schema. Table names often include entity names and relationship tables with cryptic names. Column names may be short abbreviations.

A Core Data store may include a `Z_` prefix on table names and columns. Deleted rows may remain in free pages. The examiner uses a tool that understands the schema or builds a mapping from the store metadata. Guessing column meanings from abbreviations is risky. Validate against synthetic data with known values.

Some iOS databases are shared system stores. Call history, messages, contacts, and media indexes are common examples. Their paths have changed across versions. A backup may contain them with hashed names resolved through the manifest.

### Core Data Stores in Depth

Core Data is an object persistence framework on iOS. The developer defines entities and relationships. The framework maps them to a SQLite store. The resulting schema is generated and may not be obvious.

Common patterns include a table for each entity, with column names derived from properties. Relationships may become separate tables with two foreign key columns. Internal columns may hold type information or primary keys. Some stores include a metadata table that records the model version.

An examiner should avoid inventing meanings for abbreviated columns. A column named `ZDT` might be a date, but a guess is not a finding. Validation with a synthetic store created from a known model is the safe approach. A tool that supports Core Data can map entity names to tables. Record the tool version because mappings can change.

Deleted Core Data rows may remain in free pages. Recovery requires tools that understand the page layout. A generic string search may find fragments without context. A recovered fragment should be labelled unverified unless it can be parsed as a complete row.

### Timestamps in Databases

Mobile databases use several timestamp conventions.

- Unix seconds count from 1 January 1970.
- Unix milliseconds multiply seconds by one thousand.
- Unix microseconds multiply seconds by one million.
- Apple Cocoa seconds count from 1 January 2001.
- Some columns hold a local time string with a timezone offset.

The examiner identifies the unit from the value magnitude and from documentation. A value around 1.7 billion is likely Unix seconds for a recent date. A value around 1.7 trillion is likely milliseconds. A value around 700 million may be Cocoa seconds. Magnitude is a clue, not proof. Validate with a synthetic record of known time.

Timezone handling matters. A database may store UTC and display local time. A report must state the conversion rule.

### WAL and Journal Files

SQLite documentation states that in WAL mode the database file remains unchanged while new transactions are appended to the WAL file. A commit is recorded by appending a commit marker. Readers use the WAL to find the latest version of each page. A checkpoint copies the WAL content into the main database.

The WAL file is part of the persistent state. If a database is separated from its WAL file, committed transactions may be lost or the database may be inconsistent. The examiner copies all three related files. Opening the copy on a forensic workstation may trigger a checkpoint that changes the main file. For this reason, the examiner works on a duplicate and hashes the original collection before any query.

SQLite version 3.22.0 and later can read a WAL-mode database on read-only media under certain conditions. The examiner does not rely on this. A working copy in a controlled folder is safer.

### Backup and Extraction Interaction

Backups and logical acquisitions change what an examiner sees. A backup copies a database file as it existed at backup time. It may not include a WAL file. If the WAL held recent commits, the backed-up database may lack those rows. This is a normal consequence of how backups work.

A logical query through a content provider returns a view defined by the provider. It may omit internal columns, filter rows, or present a sorted result. The examiner records the query and the tool. A different query can return a different set.

A file system extraction copies the files as stored. It is the most complete local view when access and keys permit. It may still miss cloud-only records. The examiner never treats one method as the whole truth.

### Database Encryption

Some applications encrypt their databases. A common approach uses SQLite Encryption Extension or a custom wrapper. A SQLite parser will report that the file is not a database. The examiner records the signature and looks for key material in the application data or key store. Without lawful access to the key, the content is unavailable.

## Forensic Analysis

### Observable Evidence

Database evidence includes schemas, row counts, row values, relationships, timestamps, and transaction remnants. Each is an observation with a limited meaning.

A schema shows what the application chose to store. A row shows a record that the application wrote. A relationship shows a link the application recorded. None of these proves a human action.

### Artifact Creation

Rows are created by application code. A message row may be inserted when a message is sent or received. A media row may be inserted when an indexer sees a file. A location row may be inserted by a background service. The examiner identifies the writer when possible.

Writers matter because they affect meaning. A row written by a sync service may reflect a remote event. A row written by a user interface action may reflect a local choice. The same table can contain both.

### Recovering Deleted Rows

Deleted rows may remain in free pages or in unallocated space within the database file. Recovery requires carving and validation. A recovered row may have an incomplete structure. The examiner verifies that the values are plausible and that the row belongs to the expected schema.

A recovered row supports the conclusion that the application once stored those values. It does not show when the row was deleted or who deleted it. TRIM and database compaction may remove remnants quickly.

### Supported and Unsupported Conclusions

A row with a timestamp supports the conclusion that the application recorded that value. It does not prove that the event occurred at that local time. A thread identifier supports the conclusion that the application grouped rows. It does not prove that the user read the thread.

Alternative explanations include sync, restore, application update, clock error, and automated events. The examiner lists them when they cannot be excluded.

### Database Naming and Discovery

Database file names are clues, not guarantees. An Android application may use `messages.db`, `chat.db`, or a name with no meaning. An iOS Core Data store may use the entity model name. A backup stores files under hashed names, so discovery depends on the manifest.

A practical discovery workflow follows these steps.

1. List all files with common database extensions.
2. Check file signatures to find databases with unusual extensions.
3. Record the path and hash of each candidate.
4. Open a working copy and read `sqlite_master`.
5. Identify tables that match known artifact patterns.
6. Validate the schema against a synthetic sample or tool documentation.

A candidate that is not SQLite should be set aside for a different parser. A candidate that reports no tables may be empty, encrypted, or damaged. Each case needs a recorded explanation.

### Correlation

Correlation across databases strengthens findings. A message row can be compared with a notification record. A call row can be compared with a contact record and a provider record. A media row can be compared with the file hash. Each source remains separate.

### A Worked Interpretation with Two Tables

Consider a synthetic iOS messaging store. A table named `ZMESSAGE` has columns for text, date, and a relationship to a conversation. A table named `ZCONVERSATION` has a column for a display name.

Observation one: a row in `ZMESSAGE` contains text and a numeric date. Observation two: the related row in `ZCONVERSATION` contains a display name. Interpretation: the application recorded that text with that date in a conversation linked to that display name. This is supported by the schema and by validation against a synthetic store.

Assumption: the user typed the text. This is not supported by the database alone. Alternative explanations include a push notification, a sync from another device, a restore from backup, and automated content inserted by an extension.

Now consider that the date converts to a local evening time. The examiner does not state that the user was awake at that time. The device clock may be wrong. The timestamp may be from a remote server. The display name may have been changed after the message was stored. Each of these alternatives is written in the report.

### Selecting a Query

The query should match the question. A count answers how many rows exist. A join answers how rows relate. An ordered query answers which rows are earliest or latest. A query against a single table avoids unintended filtering.

The examiner saves the exact query with the output. A result without its query is not repeatable. When a tool generates the query, the tool name and version are recorded.

## Practical Implementation

### Lab Environment

Use a synthetic SQLite database created for training. The examples below open the copy in read-only mode.

### Example: Read-Only Schema and Row Count

```python
import sqlite3
from pathlib import Path

db = Path.home() / "mobile-lab" / "databases" / "messages.db"
uri = f"file:{db}?mode=ro"

connection = sqlite3.connect(uri, uri=True)
tables = [row[0] for row in connection.execute(
    "SELECT name FROM sqlite_master WHERE type = 'table' ORDER BY name"
)]
for table in tables:
    count = connection.execute(f'SELECT COUNT(*) FROM "{table}"').fetchone()[0]
    print(f"{table}: {count} rows")
connection.close()
```

Purpose: the script lists tables and row counts without writing to the copy. Dependencies are the Python standard library. Installation: none. Privileges: read access to the working copy. Expected output: one line per table with a count. Interpretation: counts describe the live tables only. Errors: a database that is encrypted raises an error. Limitations: dynamic table names are inserted into SQL after being read from the schema; production code should escape them carefully.

Validation status: NOT_TESTED.

### Example: Converting a Timestamp

```python
from datetime import datetime, timezone

value = 1700000000
converted = datetime.fromtimestamp(value, tz=timezone.utc)
print(converted.isoformat())
```

Objective: the script converts Unix seconds to UTC. Expected output is an ISO formatted UTC timestamp. Interpretation: the result is a conversion of an integer, not proof of an event time. Error handling: out-of-range values raise an exception. Limitations: the code assumes Unix seconds. A millisecond value would produce a far future date. Validate the unit first.

Validation status: NOT_TESTED.

### Command Notes

The Python schema query uses `mode=ro` to prevent writes to the evidence copy. A read-only connection is important because opening a database can trigger recovery or checkpoint operations. Those operations change the file. The examiner hashes the collected file before the first query and confirms that the hash is unchanged afterwards.

Dynamic table names in a query must come from the schema, not from user input. In a lab script the risk is low. In casework, a malformed name can cause an error or an unintended query. A production script should validate each name against a list of allowed characters.

The timestamp example uses the UTC timezone explicitly. A local timezone would need a documented offset. The ISO output includes the UTC designator. A report should state that the value is a conversion of a stored integer.

## Advanced Topics and Limitations

### Working with WAL Files

When a WAL file is present, copy it with the main database. Query a duplicate. Record whether the WAL was consumed during the query. A checkpoint on the working copy changes the copy but not the original collection. The hash of the original collection must remain unchanged.

### Free Page and Carving Analysis

A SQLite page becomes free when rows are deleted and the database reorganizes. The bytes may remain until the page is reused. Tools can scan free pages for row-like structures. The examiner treats each result as unverified until it is parsed against the schema.

Carving has limits. A row may be partial. A value may be split across pages. An index may hold a value that no longer appears in a table. A carved timestamp may belong to a different row. Correlation with live rows and with other artifacts helps but does not remove uncertainty.

WAL files are another source of recent content. A transaction that was committed but not checkpointed exists only in the WAL. An examiner who copies only the main database will miss it. Including the WAL is a collection requirement, not an optional enhancement.

### Automation

A case may contain hundreds of databases. A practical workflow inventories all files with `.db`, `.sqlite`, and `.sqlite3` extensions, identifies their schemas, and applies the appropriate parser. Results are written to a common schema with source path, table, row identifier, timestamp, and value. The output is derived and must be labelled.

### Limits to State

- The acquisition may not have included WAL or journal files.
- Deleted rows may be absent because of compaction or TRIM.
- Timestamps require a documented unit and timezone.
- Encrypted databases cannot be parsed without lawful key access.
- The examples are synthetic and were not executed for this note.

### Final Review Checklist

A database finding should carry its context. Record the source path and hash. Record the application version and schema. Record the query text and the tool version. Record the timestamp unit and the timezone used in conversion. Record whether WAL or journal files were collected. Record whether any row was recovered from free space and how it was validated.

A finding without those fields may still be correct, but it cannot be checked by another examiner. The goal of documentation is not volume. It is repeatability. A short section with the right six fields is better than a long section that omits them.

### Common Student Errors

Three errors appear often in training. The first is treating a row count as a measure of activity. A count measures stored rows. The second is assuming that the newest timestamp is the most recent event. A sync process can write old records with new file times. The third is reporting a converted timestamp without its original value. A reader needs both to check the conversion.

### One More Distinction

An index value and a table value may disagree after an update. The index may be rebuilt later than the table write. A disagreement is not corruption. It is a snapshot of two structures at slightly different moments. Report both.

## Summary

Mobile databases turn application behavior into structured rows. SQLite dominates, but Core Data, Realm, and key-value stores also appear. An examiner discovers the schema, handles related journal and WAL files, converts timestamps with documented rules, and keeps observations separate from interpretations.

The safest working rule is to query a copy, save the query, and preserve the original bytes. Databases are active structures. A query can change them. A hash recorded before and after the examination shows whether that happened, and any change must be explained.

## References

- [SQLite documentation](https://www.sqlite.org/docs.html) — SQLite Consortium. Accessed 2026-11-27.
- [SQLite Write-Ahead Logging](https://www.sqlite.org/wal.html) — SQLite Consortium. Accessed 2026-11-27.
- [Android Developers: Data and file storage overview](https://developer.android.com/training/data-storage) — Google. Accessed 2026-11-27.
- [Apple Developer documentation](https://developer.apple.com/documentation/) — Apple. Accessed 2026-11-27.
- [ALEAPP: Android Logs Events And Protobuf Parser](https://github.com/abrignoni/ALEAPP) — Abrignoni and contributors. Accessed 2026-11-27.
- [iLEAPP: iOS Logs, Events, And Plist Parser](https://github.com/abrignoni/iLEAPP) — Abrignoni and contributors. Accessed 2026-11-27.
- [NIST SP 800-101 Rev. 1, Guidelines on Mobile Device Forensics](https://csrc.nist.gov/pubs/sp/800/101/r1/final) — NIST. May 2014. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
