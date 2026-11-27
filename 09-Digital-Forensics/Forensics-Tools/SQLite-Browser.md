---
title: SQLite-Browser
aliases:
  - DB Browser for SQLite
  - SQLite Browser Forensic Verification
tags:
  - digital-forensics
  - mobile-forensics
  - tool
  - sqlite
  - database
type: tool
category: mobile-forensics
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# SQLite-Browser

> [!info]+ Key idea
>
> DB Browser for SQLite is a graphical tool for opening, querying, and exporting SQLite databases. In forensics it verifies rows reported by parsers on a working copy, and it must be used carefully because opening a database can create journal files or alter metadata.

## 1. Fundamentals

### Definition and purpose

DB Browser for SQLite, often called SQLite Browser, is an open-source graphical application for viewing and editing SQLite database files. It lets an examiner browse tables, run SQL queries, inspect indexes and schemas, and export data.

In forensic work the primary purpose is verification. A parser such as [[ALEAPP]] or [[iLEAPP]] reports rows from a database. SQLite Browser lets the examiner open the source database and confirm those rows with a direct query. That step turns a derived row into a verified observation.

The tool can also edit data. In casework, editing is almost always wrong. Open a working copy only, and prefer read-only modes where the application offers them. See [[SQLite-Forensics]] for the underlying file format and artefact semantics.

### Why the tool exists

SQLite is the most common database format in mobile and desktop applications. Command-line `sqlite3` is powerful but hard for a beginner to explore. A graphical browser shows the schema, table list, and rows in a structured way. It makes it much easier to understand how an application stores evidence.

The tool also helps expose hidden context. A message table may reference a separate contact table through an identifier. Browsing both tables in one application supports that check. The examiner still records the SQL used, because a query is an analytical step that must be repeatable.

### Terminology defined at first use

- SQLite: a lightweight embedded relational database stored in a single file.
- Table: a structured set of rows and columns in a database.
- Schema: the definition of tables, columns, indexes, and triggers.
- SQL: Structured Query Language, used to query and modify databases.
- SELECT: the SQL statement that reads rows without changing them.
- WAL: write-ahead log, a companion file that holds recent transactions.
- Journal: a rollback file used by SQLite during transactions.
- Working copy: a verified duplicate of evidence. See [[Original-vs-Forensic-Image-vs-Working-Copy]].

### Supported operating systems and evidence formats

DB Browser for SQLite runs on Windows, macOS, and Linux. It opens standard SQLite database files. It can also open encrypted databases only if an appropriate extension or driver is available and authorised keys are supplied. It does not natively parse Apple or Android proprietary encryption.

| Evidence type | Support | Notes |
|---|---|---|
| SQLite database file | Native | Primary case use |
| WAL and SHM companion files | Used by SQLite when present beside the database | Must be copied together |
| Journal file | Used for rollback | Can hold evidence of recent writes |
| Encrypted SQLite | Depends on extension and key | Do not attempt bypass |
| Backup database from mobile device | Native | Hash before opening |

### A simple example

An analyst receives a chat database extracted from an authorised Android test device. They copy the database together with its `-wal` and `-shm` files into a working folder and hash all three. They open the copy in SQLite Browser, browse the messages table, and run a SELECT for one conversation. They compare the result with [[ALEAPP]] output and record the query.

## 2. Technical internals

### Architecture and components

SQLite Browser is a graphical front end to the SQLite library. The diagram shows the read path and its risk.

```mermaid
flowchart TD
  A["Database working copy"] --> B["SQLite library"]
  B --> C["Schema reader"]
  B --> D["Query engine"]
  C --> E["Table and structure views"]
  D --> F["Result grid"]
  F --> G["Export to CSV or SQL"]
  B --> H["Journal or WAL files"]
  H --> I["Possible metadata changes"]
  I --> J["Integrity risk if used on original evidence"]
```

The application uses the SQLite library to read the database. Schema and query results appear in views. Exports create derived files. The database engine may create journal or WAL files and update header fields during normal access. That is why the original evidence must never be opened directly.

### Database structure and forensic relevance

A SQLite file has a header, pages, and a schema table. Rows are stored in b-tree pages. Free pages can hold deleted content. The WAL file holds committed transactions not yet merged into the main database. An examiner who copies only the main database may miss recent evidence.

Timestamps in mobile databases are often stored as integers, such as Unix epoch milliseconds or microseconds, or as Apple absolute seconds. There is no universal rule. The application schema and the parser module determine conversion. Record the conversion method. See [[Mobile-Timestamp-Lab]].

### Installation and dependencies

Download the installer or package from the official project site. No separate SQLite installation is normally required because the library is bundled. Optional extensions provide encryption support. On Linux, install the distribution package where available.

Record the application version. Query behaviour and export options can change between versions. For casework, freeze the version for the duration of the case.

### Interface

SQLite Browser has several tabs.

| Tab | Purpose | Forensic use |
|---|---|---|
| Database Structure | Tables, indexes, triggers, views | Understand schema |
| Browse Data | View table rows | Quick inspection |
| Execute SQL | Run queries | Repeatable verification |
| Db Information | File metadata and integrity checks | Document database state |
| Export | Write CSV, SQL, or JSON | Derived output |

### Important controls

The `Execute SQL` tab is the most important for reproducibility. Save the exact query in the case notes. The `Browse Data` tab is useful for exploration but is not a repeatable record unless the filter is recorded.

Read-only or immutable opening modes may be available depending on version and platform. Use them where possible. If not available, copy the database and verify that the source hash is unchanged.

### Evidence integrity behaviour

Opening a SQLite database can create `-journal`, `-wal`, or `-shm` files and can change header values. That is normal database behaviour. It is acceptable on a working copy and unacceptable on original evidence.

Hash the database and its companion files before and after the review. If the working copy changed, that is expected; record it. If the original evidence changed, stop and report the incident. An export from SQLite Browser is derived output.

## 3. Forensic analysis

### Observable evidence

Rows shown in the result grid are observations from the database file. The schema is an observation about how the application stored data. The presence of a WAL file is an observation about recent transactions.

Interpretation follows. A row with a given timestamp and body is an observation. Calling it a message sent by a specific person requires account mapping and device attribution. A deleted fragment in a free page needs careful validation before it is reported.

### Artifact creation and storage location

Databases are created by applications on the device or computer. They reside in app data directories, backup folders, or extracted evidence trees. SQLite Browser creates no application artefacts. It creates exports and possibly journal files in the working directory.

### Supported and unsupported conclusions

Supported conclusions include which rows exist in the supplied database, what the schema defines, and whether parser output matches the source. An integrity check can show structural consistency, but it does not prove authenticity.

Unsupported conclusions include complete message history, authorship, and exact event time without a validated conversion and clock assessment. Deleted rows may be unrecoverable. Encrypted databases may be unreadable. See [[Mobile-Forensic-Limitations]].

### Reliability and limitations

- Copying only the main database can omit WAL content.
- Query results depend on the query; record it exactly.
- The graphical grid can truncate long values.
- Free page content is not shown in normal browsing.
- Encryption requires an authorised extension and key.
- The tool can modify a working copy through normal SQLite behaviour.

### Correlation

Use SQLite Browser to verify rows from [[ALEAPP]], [[iLEAPP]], [[Autopsy-Mobile-Artifacts]], and application parsers. Combine verified rows with [[Plaso]] timelines and [[Hayabusa]] events where the same host or device is in scope. See [[Event-Correlation]].

### Alternative explanations

A row missing from a query can result from a filter, a different table, or a WAL that was not copied. A timestamp mismatch can result from conversion assumptions. A journal file can result from normal application activity rather than deliberate deletion. State these alternatives.

## 4. Practical implementation

### Preparing a working copy

Copy the database with companion files. Validation status: NOT_TESTED; commands are documented shell operations but were not executed here.

```bash
mkdir -p /case/working/sqlite /case/output/sqlite
cp ./chat.db ./chat.db-wal ./chat.db-shm /case/working/sqlite/ 2>/dev/null || true
sha256sum /case/working/sqlite/* > /case/output/sqlite/pre-review-hashes.txt
```

The copy includes WAL and SHM files when present. The `|| true` prevents failure when a companion file does not exist. Hashes record the state before opening. Never run this against the original evidence folder.

### Browsing the schema

Open the working copy in SQLite Browser. Select the Database Structure tab. Record the table names and the columns of the table of interest. If a table name is unclear, inspect the schema SQL rather than guessing.

### Running a verification query

```sql
SELECT rowid, timestamp, sender, body
FROM messages
WHERE sender = 'LAB_USER'
ORDER BY timestamp;
```

This query reads rows for one sender and orders them by the stored timestamp value. `SELECT` does not modify the database. Record the exact query, the table name, and the result count. If timestamps are integers, do not present them as human times until the conversion is validated.

### Exporting a result

Use the export function to write the result set to CSV in the output directory. Then hash the export.

```bash
sha256sum /case/output/sqlite/messages.csv
```

The export is derived output. It must not be confused with the source database.

### Illustrative result grid

```text
rowid,timestamp,sender,body
1,1766707200000,LAB_USER,test message
```

This is illustrative, not captured output. Real values must come from the evidence. The integer timestamp requires a documented conversion before interpretation.

### Common errors and troubleshooting

| Symptom | Likely cause | Response |
|---|---|---|
| "Database is locked" | Another application holds the file | Close the other process; use a working copy |
| Missing recent rows | WAL not copied with database | Recopy all companion files |
| Query returns no rows | Wrong table, column, or value | Inspect schema and avoid guessing |
| Values truncated | Grid display width | Export to CSV or use a query with full fields |
| Source hash changed after review | Database wrote to original | Stop and record an integrity incident |

### Validation procedure

Record application version, source database hash, companion file hashes, queries used, and export hashes. Repeat a query on a second working copy and compare results. Verify three rows against parser output. Archive the query text with the case record.

## 5. Advanced techniques

### Analysing WAL files

A WAL file can contain rows not yet merged into the main database. Copy the database and WAL together. Compare query results with and without the WAL present, and record the difference. Do not delete the WAL; SQLite uses it for consistency.

### Deleted data

Normal browsing does not show deleted rows. Specialised SQLite carving tools can inspect free pages, but results are lower confidence. Treat recovered fragments as leads. Verify with file-system artefacts where possible. See [[File-Carving]].

### Cross-tool verification

Run the same query logic in the command-line `sqlite3` tool and compare with SQLite Browser. Agreement increases confidence in the result. Disagreement usually comes from different database copies or WAL handling.

### Automation

```bash
#!/usr/bin/env bash
set -euo pipefail
DB=/case/working/sqlite/chat.db
OUT=/case/output/sqlite
sqlite3 "$DB" "SELECT rowid,timestamp,sender,body FROM messages ORDER BY timestamp;" > "$OUT/messages.tsv"
sha256sum "$DB" "$OUT/messages.tsv" > "$OUT/hashes.txt"
```

This script runs a read-only query and hashes the database and output. It is useful when many databases must be processed. Validation status: NOT_TESTED.

### Large databases

Large chat databases can make the grid slow. Use targeted queries with indexes where available. Export only the rows relevant to the investigation. Record the query and the row count so that the scope is clear.

## Related notes

- [[SQLite-Forensics]] —underlying database format and artefact semantics.
- [[ALEAPP]] —Android parser whose rows can be verified.
- [[iLEAPP]] —iOS parser whose rows can be verified.
- [[Mobile-Databases]], [[Android-Application-Databases]], [[iOS-SQLite-Artifacts]].
- [[File-Carving]] —recovering data outside normal database views.

### Building a verification record

A graphical database viewer produces no automatic audit trail. The examiner must create one. This section describes a repeatable verification record for a SQLite database.

Begin with the file set. A SQLite database may have companion files: a write-ahead log with suffix `-wal` and a shared memory file with suffix `-shm`. Copy all of them together. Hashing only the main database can miss recent committed transactions held in the WAL. Record the hash of each file and the time of copying.

Next, record the application version and the query. A query is an analytical step. It defines which rows were seen. Write the exact SQL into the case notes, including the table name and any WHERE clause. A future reader should be able to run the same query on the same copy. The `Execute SQL` tab is therefore preferable to an undocumented filter in the Browse Data view.

| Record element | Why it is needed | Failure mode without it |
|---|---|---|
| File hashes | Fixes the exact copy analysed | Cannot show the database was unchanged |
| Companion files | Captures recent transactions | Missing rows with no explanation |
| Tool version | Fixes decoding behaviour | Different results on re-run |
| Exact query | Defines scope of observation | Reader cannot reproduce |
| Row count | Measures coverage | Silent omissions |
| Export hash | Fixes the derived output | Cannot verify the report |

The third step is comparison. Run the query on a second working copy or with the command-line `sqlite3` tool. Compare row counts and a sample of values. Agreement supports the observation. Disagreement usually comes from a different copy or a WAL that was not present. Investigate before deciding that one tool is wrong.

The fourth step is interpretation. A row in a message table is an observation about stored data. It does not establish that a person sent the message at the displayed time. Timestamp columns often store integers. The conversion to a human time depends on the application's convention and the device clock. Record both. See [[Mobile-Timestamp-Lab]].

The final step is reporting. State that the rows were verified in a working copy with a recorded query. State that the verification covers the queried rows only. State that no claim is made about rows outside the query or about authorship. This protects the finding from overinterpretation.

### Working with damaged databases

A corrupted database may still contain readable pages. SQLite Browser can sometimes show tables while failing on others. Record each failure. Do not repair the database in place; work on a copy. If recovery is needed, specialised tools can extract pages, but recovered rows are lower confidence and must be labelled as such.

A database with a valid header is not necessarily complete. A truncation can remove later pages while leaving the header intact. Compare the file size with an expected baseline where one exists. Use [[File-Signature-Tools]] to confirm the header and [[Hex-Editors]] to inspect the boundary if needed.

### Common mistakes when viewing databases

The first mistake is opening the original database instead of a copy. SQLite can write journal files during normal reads. The second mistake is copying only the main database and leaving the WAL behind. Recent committed rows may be missing. The third mistake is using the Browse Data view without recording the filter. A future reader cannot reproduce an undocumented filter. The fourth mistake is presenting an integer timestamp as a human time without documenting the conversion.

| Mistake | Consequence | Correction |
|---|---|---|
| Open original file | Possible metadata change | Open working copy |
| WAL not copied | Missing rows | Copy all companion files |
| Filter not recorded | Not reproducible | Use Execute SQL and save query |
| Raw time presented as human time | Wrong timeline | Record conversion and timezone |
| Grid treated as complete | Truncated values | Export to CSV |

A fifth mistake is assuming that a consistent-looking database is complete. A truncated file can still open and show early tables. Compare file size with an expected baseline where one exists.

A review checklist:

1. Copy database with `-wal` and `-shm` files.
2. Hash all copied files.
3. Record application and tool versions.
4. Inspect the schema before querying.
5. Write the exact SELECT statement into notes.
6. Record the row count.
7. Export results to a case output directory and hash them.
8. Re-hash the working copy at the end.

Consider a chat database where the main file shows fifty rows and the WAL contains ten more. An examiner who copied only the main file reports fifty messages. A second examiner copies all files and reports sixty. The difference is not a parser defect. It is a collection scope difference. Record it as such. See [[SQLite-Forensics]].

## References

- [DB Browser for SQLite](https://sqlitebrowser.org/) — DB Browser for SQLite Project. Accessed 2026-11-27.
- [SQLite Documentation](https://www.sqlite.org/docs.html) — SQLite Consortium. Accessed 2026-11-27.
- [SQLite Write-Ahead Log](https://www.sqlite.org/wal.html) — SQLite Consortium. Accessed 2026-11-27.
- [ALEAPP GitHub Repository](https://github.com/abrignoni/ALEAPP) — Alexis Brignoni and contributors. Accessed 2026-11-27.
- [iLEAPP GitHub Repository](https://github.com/abrignoni/iLEAPP) — Alexis Brignoni and contributors. Accessed 2026-11-27.
- [NIST SP 800-101 Rev. 1, Guidelines on Mobile Device Forensics](https://csrc.nist.gov/pubs/sp/800/101/r1/final) — NIST. May 2014; modern-device limits apply. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
