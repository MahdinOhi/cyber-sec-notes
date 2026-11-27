---
title: Log Rotation
aliases:
  - Log Rotation Policies
  - Log File Rollover
tags:
  - digital-forensics
  - log-analysis
  - concept
type: concept
category: log-analysis
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Log Rotation

> [!info]+ Key idea
>
> Log rotation moves current logs into numbered or dated archives and starts a fresh file. For forensics, rotation is both helpful and risky: it preserves older records in separate files, but it also splits sessions and can remove evidence when archives are pruned.

## 1. Fundamentals

### Definition and purpose

Log rotation is the process of closing a current log file and starting a new one. The closed file is renamed, compressed, moved, or deleted according to policy. Rotation prevents a single file from growing without limit and makes old records easier to archive.

The purposes are operational and forensic. Operationally, rotation controls disk use and keeps files manageable. Forensically, it determines where records live at a given time. An investigator who searches only the current file will miss records that were rotated earlier. A search that includes archives may find them, but must account for format changes and compression.

This note describes rotation mechanics and their forensic consequences. [[Log-Retention]] decides how long archives survive. [[Log-Integrity]] covers hashing and alteration of rotated files. [[Event-Records]] describes the records inside them.

### Why rotation creates forensic risk

Rotation creates boundaries in time. A session that spans a boundary is split across two files. A sequence number may restart. A timestamp format may change if the application was upgraded between rotations. An investigator who treats the files as one continuous stream may draw wrong conclusions.

The boundary itself can be informative. A burst of records immediately before rotation may reflect a scripted task scheduled at that time. A gap immediately after rotation may reflect a service that failed to reopen its file. Both patterns deserve note, but neither proves an incident without corroboration.

Rotation also creates deletion points. Many policies keep a fixed number of archives. When a new rotation occurs, the oldest archive is deleted. If an incident is discovered after that deletion, the relevant records are gone. The investigator must learn the policy and act quickly to preserve what remains.

The interval between rotations matters as much as the count. Daily rotation with fourteen archives covers about two weeks. Hourly rotation with twenty-four archives covers about one day. An incident discovered a month later may have no records at all under either policy, even though logging worked correctly throughout. Forwarding to a collector with a longer retention period is the usual mitigation. An investigator should ask whether such a collector exists before concluding that records were never written.

### Terminology defined at first use

- Active log: the file currently receiving records.
- Archive: a closed log file kept for later use.
- Rotation: the act of closing an active log and starting a new one.
- Pruning: deleting old archives under policy.
- Compression: encoding a file to reduce its size, commonly with gzip.
- Retention: the rule for how long records are kept.
- Rotation boundary: the moment at which a log is closed.

### A simple example

A web server rotates its access log each day at midnight. At 23:59 a request begins, and its response is written at 00:00 after rotation. The request line appears in yesterday's file and the completion record, if any, in today's file. An analyst who reads only today's file sees an incomplete transaction. One who reads both files and sorts by timestamp sees the full sequence.

## 2. Technical internals

### Rotation triggers

Rotation may be triggered by size, time, or an event. Size-based rotation starts a new file when a threshold is reached. Time-based rotation occurs daily, weekly, or monthly. Event-based rotation may follow a service restart or a configuration change. Some systems combine triggers, rotating on whichever occurs first.

```mermaid
flowchart TD
  A["Active log receives records"] --> B{"Rotation trigger"}
  B -->|Size reached| C["Close active file"]
  B -->|Time reached| C
  B -->|Service restart| C
  C --> D["Rename and compress archive"]
  D --> E["Create new active file"]
  E --> A
  D --> F["Prune oldest archive if policy requires"]
```

The diagram shows the rotation cycle. A trigger closes the active file, the file becomes an archive, and a new active file starts. Pruning may remove the oldest archive. Each step is an opportunity for evidence movement or loss. The investigator should record the trigger rules, the naming scheme, and the pruning rule for every log in scope.

Size-based rotation is harder to predict than time-based rotation. Under a busy workload, several rotations may occur in one hour. Under a quiet workload, a daily trigger may never be reached. An analyst cannot infer a time range from a filename alone. Reading the first and last records gives the actual range. This is especially important when a policy uses both triggers and whichever occurs first.

### Naming conventions

Archives may be numbered or dated. A numbered scheme such as `auth.log.1`, `auth.log.2.gz` makes recency clear but not calendar time. A dated scheme such as `access-2026-11-27.log.gz` makes time clear but requires careful sorting. Some tools combine both. An investigator should list all archive names and map them to time ranges before analysis.

Numbering can also restart after pruning or a service restart. A file called `auth.log.1` after a restart may be much newer than an older file still present under a different name. Sorting by filename can therefore misorder events. Sorting by record timestamp after parsing is safer, provided timestamps use a consistent format.

Compression changes the file format. A `.gz` file must be decompressed to a working directory before parsing. Decompression creates a derived file that must be hashed. The compressed file remains primary evidence and should never be modified in place.
 A parser that reads compressed input directly still performs a transformation internally.

A corrupted archive may decompress partially. The tool may write some records and then fail. An analyst should not treat the partial output as a complete file. Record the failure, keep the damaged archive, and check whether another copy exists. A partial decompression is a derived artifact whose incompleteness must be stated in the report.

### Rotation on Linux with logrotate

`logrotate` is a common Linux utility. Its configuration states how often to rotate, how many archives to keep, whether to compress, and whether to create a new file with specific permissions. A typical configuration may rotate daily, keep fourteen archives, and compress them.

The utility also supports a post-rotate command to signal a service to reopen its log file. If that command fails, the service may continue writing to the renamed archive. This creates a subtle forensic problem: records continue to appear in a file that appears to be closed. An investigator should check file timestamps and running processes.

A related issue is rotation without compression. Some policies rename a file but leave it uncompressed. The archive then looks like an active log with an old name. A parser that selects files by extension may miss it. An inventory based on directory listing rather than name pattern catches this case.

### Rotation in Windows and applications

Windows event logs use a different model. The event log service manages file size and can clear or archive records. Applications may rotate their own files independently. A single host can therefore have several rotation policies at once. The investigator should identify each policy rather than assuming one rule covers all logs.

Syslog collectors often rotate per client or per day. A collector may store thousands of archive files. Filenames may include a host name and a date. An investigator should build an index of archive names and time ranges before querying.

An important failure mode is the open file handle. If a service keeps writing to a file after it has been renamed, records continue to land in the archive. The active file then starts empty or incomplete. A forensic symptom is an archive whose modification time is much later than its name suggests. Checking running processes and file handles at acquisition helps confirm this. The records themselves are still valid; they are simply in an unexpected location.

### Rotation and sequence numbers

Some systems include a sequence number in each record. Rotation may reset the number or continue it. Both behaviours are valid. A reset at a boundary is expected; a reset in the middle of a file is suspicious. [[Log-Integrity]] explains how to assess sequence gaps.

## 3. Forensic analysis

### Observed evidence

Observations include the active file, the set of archives, their names, sizes, modification times, and compression states. The rotation configuration is also evidence, because it states what should exist. A difference between the expected and actual archive set is a lead.

A file named with a date is an observation about its name, not proof of the records inside it. An analyst should inspect the first and last record timestamps in each archive to verify the range. This check catches misnamed files and records written to an archive after rotation.

### Artifact creation and storage location

Decompressed files and merged tables are derived artifacts. They belong in a working directory and must be hashed. The original archives stay read-only in the evidence store. A merge that concatenates archives in the wrong order produces a timeline with events out of sequence. Sort by timestamp after merging, and keep a source-file column.

When archives are collected from several hosts, name the derived files with the host and time range. This prevents accidental mixing. [[Evidence-Identification-CoC]] explains how to label evidence items consistently.

### Recovery method

Recovery begins with a complete inventory of active and archived files. The analyst records each file's hash, then decompresses copies into the working directory. They parse each file and record the first and last timestamps. The files are then merged and sorted, with a column naming the source file.

Missing archives require investigation. Check backups, collector copies, and the rotation configuration. A gap may be pruning, a failed rotation, or deletion. [[Missing-Log-Analysis]] describes how to reason about absence.

### Supported and unsupported conclusions

Rotation evidence supports statements about which files existed at acquisition and what time ranges they covered. It does not prove that rotation occurred exactly as configured. A configuration may have been changed. A file may have been manually rotated.

A report should name the files examined and the time ranges covered. A claim about an event outside those ranges is unsupported unless another source covers that time.
 A claim about continuity across a boundary should account for the possibility of records written to the wrong file.

A concise way to present coverage is a table with one row per file: name, hash, first record time, last record time, and source host. This table becomes part of the method record. It also makes gaps obvious to a reviewer who may not read the full narrative.

### Alternative explanations and reliability

A missing archive may be pruned under policy, lost during a failed rotation, moved to offline storage, or deleted by an attacker. A record that appears in an unexpected file may be caused by a service that kept an open handle to the old file. Each explanation has a different signature in file timestamps and configuration history.

Offline storage is a common and benign cause of a missing archive. Some policies move archives to backup media after a short period. The files still exist but are not on the live system. An investigator should request them from the backup custodian and record the retrieval. Until then, the absence should be described as "not present in the live set", not as missing.

Reliability depends on complete collection. If one archive was missed, the timeline has a gap. An inventory that compares expected and actual files reduces this risk.

### Correlation

Correlation across rotation boundaries requires sorting by timestamp and joining by event keys. A transaction split across two files should be rejoined by a session or transaction identifier, not by filename. The source-file column remains useful after the join, because it shows where each part of the transaction was recorded.
 [[Event-Correlation]] describes the general method. [[Timestamp-Formats]] and [[Timezones]] cover the time conversion needed before sorting.

## 4. Practical implementation

### Acquisition principles

Collect the active log and all archives. Record filenames, sizes, hashes, and modification times. Record the rotation configuration. Decompress copies, never originals. Build an inventory of time ranges before merging. Sort merged records by converted time.

### Command examples

List log files with sizes and times.

```bash
ls -lh --time-style=long-iso /var/log/auth.log*
```

Purpose: inventory active and archived logs. Expected output: a list with sizes and timestamps. Interpretation: the modification time of an archive may show when it was closed. Limitations: the list does not show record time ranges.

Inspect a logrotate configuration.

```bash
cat /etc/logrotate.d/rsyslog
```

Purpose: read the rotation policy for a service. Expected output: directives such as daily, rotate, and compress. Interpretation: the policy states what should exist. Limitations: the running configuration may have been changed after the incident.

Decompress a copy into a working directory.

```bash
cp case01/auth.log.2.gz case01/derived/auth-2.gz
gunzip case01/derived/auth-2.gz
sha256sum case01/derived/auth-2
```

Purpose: create and hash a decompressed working copy. Expected output: the decompressed file and its hash. Interpretation: the derived file must be logged. Limitations: gunzip replaces the compressed copy by default, so copy first.

Merge archives and sort by timestamp with Python.

```python
import glob
import gzip

rows = []
for path in sorted(glob.glob("case01/derived/auth*")):
    opener = gzip.open if path.endswith(".gz") else open
    with opener(path, "rt", encoding="utf-8", errors="replace") as handle:
        first = None
        for line in handle:
            if line.strip():
                rows.append((line.split(maxsplit=1)[0], path, line.rstrip()))
                if first is None:
                    first = line.split(maxsplit=1)[0]
        print(path, "first field:", first)
rows.sort(key=lambda item: item[0])
with open("case01/derived/merged-auth.txt", "w", encoding="utf-8") as handle:
    for _, path, line in rows:
        handle.write(f"{path}\t{line}\n")
print("records:", len(rows))
```

Objective: merge active and archived logs and keep a source column. Dependencies: Python 3 standard library. Structure: each file is read, records are collected, and the result is sorted. Expected output: a first-field summary per file and a record count. Interpretation: sorting uses only the first field, which assumes it is a timestamp. Error handling: replacement characters avoid decode errors. Evidence implications: the merged file is derived and must be hashed. Limitations: different files may use different timestamp formats.

### Workflow summary

1. Identify every rotation policy in scope.
2. Inventory active logs and all archives with hashes.
3. Compare the inventory with the expected set from configuration.
4. Decompress copies into a working directory and hash them.
5. Determine the time range of each file from its records.
6. Merge and sort records, keeping a source-file column.
7. Investigate gaps and records outside expected ranges.
8. Report the files examined, their hashes, and their time coverage in a table.

A reviewer should be able to repeat the inventory from the notes alone and obtain the same set of files. Keep the rotation configuration, the directory listing, and the hash manifest together so that an expected file that is absent can be identified and explained.

## 5. Advanced techniques

### Automation and indexing

A collector with thousands of archives needs an index of file names, host names, and time ranges. Build the index from the records, not from filenames alone. Store the index as a derived artifact with a hash. A query can then select only the relevant archives.

The index should be rebuilt after any new collection, because a late archive may extend a known time range. Keep the index under version control with a timestamp. A reviewer can then see which version was used for a given analysis. This is a small but useful defence against confusion when a case is revisited months later.

### Large-scale processing

For very large sets, avoid decompressing everything. Select archives by name or index, decompress only those, and stream records rather than loading them. If a final count is needed, process the complete set. Sampling supports triage but not a completeness claim.

### Cloud rotation

Cloud providers rotate and expire logs according to service-specific rules. An investigator may need to export archives before analysis. Record the export parameters and the provider's retention setting. [[Cloud-Audit-Logs]] covers these sources.

### Anti-forensic indicators

An attacker may delete an archive, alter a record inside one, or force an early rotation. Signs include a missing file, a sequence gap at an unexpected boundary, and a file whose modification time contradicts its name. [[Log-Tampering-Indicators]] describes related analysis. A forced rotation may be legitimate, such as during a service restart. Check the change record before attributing it to an attacker.

### Interaction with retention

Rotation and retention interact. Rotation creates archives; retention deletes them. A short retention period can erase evidence before an investigation begins. An investigator should collect logs promptly and document the collection time. [[Log-Retention]] explains the policy side.

In practice, the two policies should be recorded together in the case notes. A rotation rule without a retention rule cannot tell the investigator what survived. A retention rule without a rotation rule cannot tell them how many files to expect. Only the combination describes the evidence that should be present at a given date. Record both the configured values and the observed files, because the two may differ after a policy change.


> [!important]+ Rotation rule
>
> Search every archive, not only the active file. Record each file's name, hash, and time range, and keep a source-file column in any merged table so that a reviewer can trace each event back to its file.

## References

- [logrotate documentation](https://github.com/logrotate/logrotate/blob/master/man/logrotate.8) — logrotate project. Accessed 2026-11-27.
- [NIST SP 800-92](https://csrc.nist.gov/pubs/sp/800/92/final) — NIST. September 2006. Historical guidance. Accessed 2026-11-27.
- [RFC 5424: The Syslog Protocol](https://www.rfc-editor.org/rfc/rfc5424) — IETF. Accessed 2026-11-27.
- [Microsoft Event Log documentation](https://learn.microsoft.com/en-us/windows/win32/eventlog/event-logging) — Microsoft. Accessed 2026-11-27.
- [Python documentation](https://docs.python.org/3/) — Python Software Foundation. Accessed 2026-11-27.
- [gzip documentation](https://www.gnu.org/software/gzip/manual/gzip.html) — GNU project. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [NIST SP 800-86](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Historical guidance. Accessed 2026-11-27.
