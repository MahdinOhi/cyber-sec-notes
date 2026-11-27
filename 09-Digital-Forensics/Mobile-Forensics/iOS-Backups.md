---
title: iOS Backups
aliases:
  - iTunes Backup Forensics
  - iOS Backup Analysis
tags:
  - digital-forensics
  - mobile-forensics
  - ios
  - backups
type: architecture
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Android and iOS Depth
difficulty: intermediate
---

# iOS Backups

> [!info]+ Key idea
>
> An iOS backup is a structured copy of selected device data stored on a computer or in iCloud. It contains application files with hashed names and several metadata files that describe the device and the backup. For an examiner, a backup is often the richest lawful source of iOS artifacts.

> [!warning]+ Evidence integrity rule
>
> Preserve the original evidence. Analyze a verified working copy. Record the evidence identifier, hashes, tool names and versions, timezones, and every transfer. A matching hash supports integrity. It does not prove authenticity or correct collection.

---

## 1. Fundamentals: What an iOS Backup Is

An iOS backup is a copy of data from a device. It is created when a user backs up a phone to a computer through Finder or iTunes, or to iCloud. The backup contains application data, settings, messages, photos metadata, and other artifacts. It does not contain the operating system or a complete copy of the file system. It is a logical backup, not an image.

A local backup is stored in a folder on the computer. Files inside have hashed names. Several metadata files describe the backup: an info file with device details, a manifest that maps hashed names to original paths, a status file, and a Keychain file. An examiner uses the manifest to identify which application owns each file. Without the manifest, the folder is hard to interpret.

Backups may be encrypted or unencrypted. An encrypted backup can contain more artifacts, including Keychain items, but requires a password to read. An examiner must never guess that password. Only a password supplied through authorized channels may be used. Record the encryption state and the source of any password.

A backup is created by a defined process at a point in time. It copies files that the operating system marks as eligible. Some files are excluded by design, and some protected files may be unavailable when the backup is made. An examiner should therefore describe every result as a backup finding. A file that is absent from a backup may still exist on the device. A file that is present may have been synced from elsewhere.

Local backups and iCloud backups are different sources. A local backup lives on a computer and can be hashed and preserved as a folder. An iCloud backup is obtained from a provider through lawful process. Each needs its own collection record. An examiner should not merge the two into one artifact set. State which source produced every artifact in the report.

The backup date is not the date of the events inside it. It is the date the backup was made. A file in the backup may have been created much earlier. A timeline must keep those two kinds of date apart. Record the backup date as a separate field and label each file time with its source. This prevents a reader from treating the backup moment as the event moment.

Read the status plist before any file analysis. It tells you whether the backup completed and whether it was encrypted. An incomplete backup has an uncertain scope. An encrypted backup may need a password supplied through an authorized channel. Both facts shape what the artifacts can support.

### 1.1 Core terminology

| Term | Meaning |
|---|---|
| Local backup | A backup stored on a computer |
| iCloud backup | A backup stored in Apple's cloud service |
| Manifest | The file that maps hashed names to original paths |
| Info plist | A metadata file describing the device and backup |
| Status plist | A file describing backup state and completion |
| Hashed name | The file name derived from the original path |
| Encrypted backup | A backup protected by a password |
| Domain | The application or system area a file belongs to |
| Keychain file | The file holding wrapped Keychain items |

### 1.2 A simple example

A user backs up a phone to a computer. The backup folder contains hundreds of files with names like `3a7f...`. The manifest maps one of them to `AppDomain/com.example.notes/Documents/notes.db`. An examiner reads the manifest and identifies the file as the notes database. The info plist gives the iOS version and the backup date. The examiner records these facts before examining the database.

A second example involves iCloud. The user's photos are synced to iCloud. A local backup may contain only metadata for those photos. An examiner should not conclude that the images were never on the device. The backup excludes some content by design.

### 1.3 Why backups matter in forensics

Backups are often the first evidence source in an iOS case. They are created through a normal user process, so they do not require bypassing device security. They contain structured application data that an examiner can parse. They also have clear limitations. They reflect the state at backup time, they exclude some files, and they may be encrypted. Understanding these limits is essential.

### 1.4 History of backup formats

Backup formats have changed across iOS versions. Older backups used a plist-based manifest. Newer backups use a SQLite manifest database. An examiner should detect the format before choosing a parser. Tools that support only one format may fail on the other. Record the iOS version from the info plist beside the tool version. A parser that returns no files may be reading the wrong format rather than an empty backup.

---

## 2. Technical Internals: Backup Structure

### 2.1 Folder layout

A local backup folder contains several top-level files and many subdirectories. Files are grouped by a two-character prefix of the hash. The main metadata files are `Info.plist`, `Status.plist`, `Manifest.plist`, and `Manifest.db`. The Keychain file has a distinct name. Each file in the backup is stored under its hashed name.

### 2.2 Info and Status plists

The Info plist records the device name, iOS version, serial number, product type, and backup date. The Status plist records whether the backup completed and whether it is encrypted. An examiner should read these first. They establish the identity and the scope of the backup. A backup that did not complete may be incomplete.

### 2.3 The manifest

The manifest maps hashed file names to original paths. It also records file metadata such as size and modification time. In modern backups the manifest is a SQLite database with a table of files. An examiner queries it to find files by domain or path. The manifest is the bridge between an unreadable hash and a meaningful path.

The diagram below shows the structure of a backup folder.

```mermaid
flowchart TD
  FOLDER["Backup folder"] --> INFO["Info plist with device details"]
  FOLDER --> STATUS["Status plist with state"]
  FOLDER --> MANIFEST["Manifest mapping hashes to paths"]
  FOLDER --> KEYCHAIN["Keychain file with wrapped items"]
  FOLDER --> HASHED["Hashed file directories"]
  MANIFEST --> DOMAIN["Domain per application"]
  DOMAIN --> APPFILE["Application database or plist"]
  HASHED --> APPFILE
```

The diagram shows that metadata files and hashed files sit together. The manifest connects them. An examiner should read the metadata before interpreting any hashed file.

### 2.4 Hashed file names

File names are derived from the original path. An examiner cannot reverse the hash. The manifest must be used. Record both the hashed name and the original path in the notes. A hashed name is normal and is not evidence of hiding.

### 2.5 Domains and applications

The domain field usually contains the application bundle identifier for application files. System files have different domains. Group containers appear as separate domains. An examiner should list all domains and select those in scope. This prevents missing data stored under a group domain.

### 2.6 Encryption and item coverage

An encrypted backup includes more data than an unencrypted one. Keychain items and some protected files need the password. An examiner should record whether the backup is encrypted. If a password is available through an authorized channel, use it. Otherwise report what could not be read.

### 2.7 iCloud backups

An iCloud backup has a different structure and is stored by the provider. An examiner usually obtains it through a lawful provider request. Treat it as a separate source with its own collection record. Do not describe provider material as a local backup artifact. A file in an iCloud backup may have originated on another device in the same account.

---

## 3. Forensic Analysis: Reading a Backup

### 3.1 Observable evidence

Observations include the backup folder hash, device identity from the info plist, completion state, encryption state, manifest entries, and file hashes. Each must keep its source.

- Observation: the manifest maps a hashed file to a notes application database.
- Interpretation: the backup contains a database from that application.
- Assumption to avoid: assuming that all of the application's files are in the backup.

### 3.2 Artifact creation and storage

The backup is created by a user or a management process at a point in time. It captures eligible files. It excludes caches and some protected data. An image or a later backup may contain different artifacts. Record the backup time.

### 3.3 Supported conclusions

From a manifest entry the examiner can support a claim about which file belonged to which application. From the info plist the examiner can describe the device. From a database row the examiner can describe what the application stored. None of these proves a person's action.

### 3.4 Unsupported conclusions and alternatives

A backup does not prove when a person used an application. An absent file may have been excluded or deleted. A file in a backup may have been synced from another device. List alternatives.

### 3.5 Reliability and limitations

A complete backup with a supported manifest is reliable. A partial backup may omit entries. An encrypted backup may limit what can be read. Correlate with other sources. Record tool versions and failures.

### 3.6 Correlation with other evidence

Correlate backup databases with Keychain items from [[iOS-Keychain]] and container files from [[iOS-Application-Sandbox]]. Correlate device identity with MDM records from [[Mobile-Device-Management]]. Keep each source separate.

### 3.7 Worked example

An examiner receives an authorized backup folder. The info plist gives the device model and iOS version. The manifest maps a hashed file to a messages database. The examiner reports the device identity and the presence of that database. The examiner does not state who wrote the messages. The report notes that the backup was unencrypted and that some Keychain items may be absent.

### 3.8 Documentation checklist

Record the folder path and hash, the device identity, iOS version, backup date, completion state, encryption state, manifest format, tool name and version, and every query run. Keep the original folder in read-only storage and parse a copy. Record the source of the backup and the authority under which it was obtained. Add the exact manifest queries so another examiner can reproduce the file list.

---

## 4. Practical Implementation: Parsing a Backup

The commands below are for an authorized backup you created. Output shown is illustrative. Validation status is `NOT_TESTED`.

### 4.1 Reading backup metadata

```bash
plutil -p backup_folder/Info.plist
plutil -p backup_folder/Status.plist
```

Expected output is a set of keys and values. Interpretation: these describe the device and backup state. Errors: a missing file means an incomplete backup. Limitations: plist formats differ by version.

### 4.2 Querying the manifest

```bash
sqlite3 backup_folder/Manifest.db ".tables"
sqlite3 backup_folder/Manifest.db "SELECT domain, relativePath FROM Files WHERE relativePath LIKE '%notes%' LIMIT 20;"
```

The first command lists tables. The second finds files whose path contains a word. Expected output is domain and path pairs. Interpretation: these identify files in the backup. Errors: an older backup has no Manifest.db. Limitations: queries must match the actual schema.

### 4.3 A Python backup inventory

Objective: list files for one application domain. Dependencies: Python 3.10 or later, standard library `sqlite3`.

```python
# NOT_TESTED - illustrative example for an authorized lab
import sys
from pathlib import Path
import sqlite3

backup = Path(sys.argv[1])
domain_filter = sys.argv[2]
db = backup / "Manifest.db"
conn = sqlite3.connect(f"file:{db}?mode=ro", uri=True)
rows = conn.execute(
    "SELECT fileID, relativePath FROM Files WHERE domain = ? LIMIT 100",
    (domain_filter,),
).fetchall()
for file_id, path in rows:
    print(file_id, "|", path)
conn.close()
```

The script opens the manifest read-only and prints file IDs and paths for one domain. Execution: `python3 backup_inventory.py backup_folder AppDomain-com.example.notes`. Expected output is pairs of IDs and paths. Interpretation: the file ID locates the hashed file in the backup. Error handling: a missing table fails clearly. Evidence integrity: read-only input. Limitation: domain names differ by iOS version.

### 4.4 Hashing a backup folder

```bash
find backup_folder -type f -print0 | sort -z | xargs -0 sha256sum > lab_output/backup_manifest.sha256
```

This produces a hash for every file. Expected output is a manifest file. Interpretation: it binds the backup contents to digests. Errors: a permission failure skips files. Limitations: the manifest is derived output. Work on a copy.

---

## 5. Advanced: Backup Evidence in Practice

### 5.1 Automation of backup triage

A script can read metadata, list domains, and hash every file. Store raw output and derived tables separately. Automation makes large backups manageable. Review each domain in scope.

### 5.2 Timeline construction

Backups contain file modification times, plist dates, and database values. Convert to one timezone and keep originals. A backup date records when the backup was made. It does not record when a file was created. Label each event with its source.

### 5.3 Cross-source correlation

Correlate backup files with Keychain items and cloud records where lawful. Correlate device identity with management records. Agreement strengthens a finding. Disagreement may reflect sync timing or a different backup time.

### 5.4 Encrypted evidence

Encrypted backups need a password supplied through an authorized channel. Do not attempt recovery. Record what could not be read. An unencrypted backup may omit Keychain items.

### 5.5 Anti-forensic indicators

An incomplete backup, a missing manifest, or an unusual status flag deserves attention. Each has a legitimate explanation, such as an interrupted sync. Report observations and alternatives.

### 5.6 Large-scale processing

Fleet backups can be inventoried with the same script. Store each backup with a hash and a metadata summary. Derived tables are analytical output. Keep raw folders untouched.

### 5.7 Research considerations

Backup formats change with iOS releases. Verify parser support on the version in the case. Treat new claims as hypotheses until tested on a controlled backup.

### 5.8 Final caution

A backup reflects a state at a time. It is not a complete history. Write findings at the backup level and state the limits. Identify the source, the date, and the format for every backup used. Do not let a reader assume that a single backup represents everything the device ever contained.

### 5.9 Local versus iCloud backups

A local backup lives on a computer and can be hashed and preserved as a folder. An iCloud backup lives with a provider and is obtained through a lawful process. The two have different structures and different collection records. An examiner should not merge them into one artifact set. A file found in both sources may have been created once and included in both. State the source of each copy.

### 5.10 Why the manifest is essential

The manifest is the only reliable way to map a hashed name to an original path. An examiner should preserve it with the backup and hash it separately. If the manifest is missing, the backup may still contain files but their ownership is unknown. Report that limitation. Do not try to guess ownership from file names or sizes. A guess is not evidence.

### 5.11 Backup timing and state

A backup captures eligible files at one moment. Files created after that moment are absent. Files deleted before that moment are absent. An examiner should record the backup date and describe findings as the state at that time. A timeline based on a backup cannot reach earlier events unless files carry their own dates. State that boundary in the report.

### 5.12 A case-style scenario

An authorized local backup is received. The status plist shows a completed unencrypted backup. The manifest maps a hashed file to a messages database. The examiner reports the device identity, the backup date, and the presence of the database. The examiner does not claim that a person wrote a message at a particular time. The report notes that the backup was unencrypted and that Keychain coverage may be limited.

### 5.13 Final integrity reminder

Preserve the backup folder, work on copies, hash all outputs, and record each query. Keep raw metadata beside parsed tables. Separate what the manifest says from what the examiner inferred.

### 5.14 Reading the Status plist in detail

The Status plist contains fields that describe the backup process. It may report whether the backup finished, whether it was encrypted, and when it began and ended. An examiner should read every field and record the exact values. A backup marked as incomplete may still contain useful files, but its scope is uncertain. A backup marked as encrypted requires a password for full access. These facts should appear near the top of the report because they shape everything that follows. A reader who reaches a finding without knowing the backup state cannot judge its weight.

### 5.15 Device identity from the Info plist

The Info plist is the primary source of device identity in a local backup. It may include the device name, product type, iOS version, serial number, and a unique device identifier. An examiner should record these values verbatim and note the field names. The device name is chosen by the user and may change. The product type and serial number are hardware facts. An ownership claim needs a separate record such as an asset register. Do not assign a person from a device name alone.

### 5.16 The manifest database schema

A modern manifest is a SQLite database. The `Files` table holds one row per file with a file identifier, a domain, a relative path, and flags. The file identifier is the hashed name used in the backup folder. The relative path is the original location on the device. An examiner can query by domain to find all files for one application. The schema may change between iOS versions, so inspect it with a table listing query before writing complex queries. Record the schema version observed.

### 5.17 Domains and where to look

Domains group files by origin. Application files usually appear under a domain that begins with `AppDomain` and includes the bundle identifier. System files appear under different domains. Group containers may appear under a group domain rather than an application domain. An examiner should list all domains and their file counts before choosing which to examine. This step prevents missing data that sits outside the obvious application domain.

### 5.18 Working with hashed files safely

A hashed file in a backup has no readable name. The examiner locates it by the file identifier from the manifest. Copy the file into a working directory under its original path so that later analysis is clear. Preserve the hashed name in the notes as the source. Hash the file before and after copying. Never rename files in the original backup folder. A clear working structure makes a large backup reviewable by another examiner.

### 5.19 Backup completeness and exclusions

Apple excludes some categories from backups. Caches, temporary files, and some system databases are common examples. Files protected by classes that were unavailable at backup time may also be absent. An examiner should describe the backup as a selected copy, not a mirror. When a question needs excluded data, the backup cannot answer it. State that clearly and consider another authorized source. A finding based on a backup should say that the artifact was present in the backup.

### 5.20 Encrypted backups and access

An encrypted backup can contain more artifacts than an unencrypted one. It also requires a password. The password is sensitive and must be supplied through an authorized channel. An examiner should record that a password was supplied, by whom, and when, without recording the value. Any decrypted output should be stored with restricted access. If no password is available, report what could not be read. Never attempt to recover an unknown password from evidence.

### 5.21 Parsing older manifest formats

Older iOS backups used a plist manifest rather than a SQLite database. An examiner should detect the format by listing the top-level files. A plist manifest is read with a plist library. A SQLite manifest is queried with a database tool. Using the wrong parser produces errors or empty results. Record the detected format and the tool version. If a tool supports only one format, state that limitation rather than treating a parse failure as an empty backup.

### 5.22 iCloud backup acquisition

An iCloud backup is obtained through a lawful provider process. It arrives as a set of files with its own structure and a collection record. An examiner should keep it separate from local backups. A file in iCloud may have been created on a different device. State the source of each artifact. Do not describe provider material as if it came from the handset.

### 5.23 A second worked example

An examiner receives two backups of the same test device made one month apart. The later backup contains a database that the earlier one lacks. The examiner reports that the database appears in the later backup and not in the earlier one. The interpretation is that the file was present at the later backup time and not eligible or present at the earlier time. The examiner does not claim that a person created the file in the intervening period. That would need file dates or other records. The report lists both backup dates and hashes.

### 5.18a Preserving provenance of derived files

When an examiner copies a hashed file to a readable path, the new file is derived output. Record the original file identifier, the manifest path, the copy path, and both hashes. Do this for every file that leaves the backup folder. A reviewer can then trace each artifact back to the original backup. Without this record, a derived file may be mistaken for original evidence. The same rule applies to exported database rows and parsed plist values.

### 5.18b Multiple backups of one device

A device may have several backups made at different times. Each is a separate snapshot with its own metadata and hash. Keep them in separate folders and never merge them. Comparing snapshots can show which files appeared, changed, or disappeared. A difference is an observation about the backups. It is not proof of a user action between them. Record the dates and states of both backups before drawing any comparison.

### 5.24 Final reporting guidance

A backup finding should begin with the backup identity, date, completion state, and encryption state. It should then describe the manifest mapping and the artifacts found. It should state the interpretation and the limits. A reader should be able to tell which backup produced each artifact and what could not be examined. This structure is essential when several sources exist in one case.

> [!note]+ Key limitation
>
> Analyze only backups you created or received through lawful authorization. Never guess a backup password or access another person's data. All examples here assume a test backup you created.

---

## References

- [Back up and restore your iPhone](https://support.apple.com/en-us/108935) — Apple. Accessed 2026-11-27.
- [Apple Platform Security](https://support.apple.com/guide/security/welcome/web) — Apple. Accessed 2026-11-27.
- [Keychain Data Protection](https://support.apple.com/guide/security/keychain-data-protection-secb0694df1a/web) — Apple. Accessed 2026-11-27.
- [iCloud Backup](https://support.apple.com/en-us/108347) — Apple. Accessed 2026-11-27.
- [SQLite Documentation](https://www.sqlite.org/docs.html) — SQLite Project. Accessed 2026-11-27.
- [NIST SP 800-101 Rev. 1, Guidelines on Mobile Device Forensics](https://csrc.nist.gov/pubs/sp/800/101/r1/final) — NIST. May 2014. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [SWGDE Digital Evidence Guidance](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
