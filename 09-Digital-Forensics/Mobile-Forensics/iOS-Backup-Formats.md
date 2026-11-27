---
title: iOS Backup Formats
aliases:
  - iTunes Backup Format
  - iOS Backup Structure
tags:
  - digital-forensics
  - mobile-forensics
  - ios
  - backups
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Module 09
difficulty: advanced
---

# iOS Backup Formats

> [!info]+ Key idea
>
> An iOS local backup stores files under hashed names and uses a manifest database to map each hash back to a domain and relative path. Without the manifest, the backup is a folder of unreadable names; with it, an examiner can locate messages, calls, and application data from a locked device.

iOS backups are among the most useful evidence sources in mobile forensics. They are created through supported interfaces and can be parsed on an examiner's workstation. The format is consistent across devices, but encryption and exclusions create limits. This note explains the local backup structure. Cloud backups are covered in [[Mobile-Cloud-Synchronization]] and general concepts in [[Mobile-Backups]].

## Fundamentals

### Definition and Purpose

An iOS backup is a set of files and metadata created by Finder, iTunes, or iCloud. A local backup is stored on a computer. A cloud backup is stored in the service. The backup preserves selected user data so that it can be restored to a device.

For forensics, a local backup is valuable because the backup process reads data through the operating system. When the device was unlocked, the process could decrypt protected files. The resulting backup contains readable records even though the device storage is encrypted.

### Why the Format Matters

Backup files use hashed names. A file named with a forty character hexadecimal string gives no clue about its content. The manifest database holds the mapping. An examiner who skips the manifest will misidentify files.

The format also reveals exclusions. iOS backups exclude most cache files. They include `Documents` and preferences for many applications. An absent artifact may be excluded by rule rather than absent from the device.

### Key Terms

- iTunes backup is a local backup created through Finder or iTunes.
- Manifest.db is the SQLite database that maps hashed file names to paths.
- Info.plist is a property list with device and backup metadata.
- Manifest.plist is a property list with backup status and encryption information.
- Domain identifies the source of a file, often an application bundle identifier.
- Hash is a derived file name, commonly a SHA-1 value of the domain and relative path.
- Encrypted backup uses a user password to protect content.
- Keychain is a protected store for credentials and tokens.

### Backup Components

| Component | Purpose | Forensic use |
|---|---|---|
| Hashed file folders | Hold content under derived names | Files are read through manifest mapping |
| Manifest.db | Maps hashes to domains and paths | Locates known artifacts |
| Info.plist | Device and backup metadata | Establishes model, version, date |
| Manifest.plist | Backup status and encryption flags | Establishes encryption state |
| Status.plist | Backup completion state | Confirms a complete backup |

## Technical Internals

### Directory Structure

A local iOS backup contains a small number of metadata files and many subfolders. Each hashed file is placed in a two character subfolder derived from its hash. The structure spreads files across folders for efficiency.

The manifest database has a table that holds a file identifier, the domain, the relative path, flags, and the hash of the file content where present. A query can find all files for a given application domain. The domain may be an application bundle identifier or a system domain name.

Because the file names are hashed, an examiner cannot identify a database by name. The manifest must be read first. A tool such as iLEAPP accepts a backup folder directly as an input type and uses the manifest to resolve paths.

### Metadata Property Lists

Info.plist holds values such as the device product type, product version, build version, and the date of the backup. Manifest.plist holds backup information including encryption status. Status.plist records whether the backup completed.

These files are property lists. They may be XML or binary. Python's `plistlib` module handles both. The examiner records the tool and version used to read them. A value such as a backup date is a claim from the device, not a verified event time.

### Encryption

An encrypted iOS backup uses a password supplied by the user. The encryption protects file contents and keychain items. When encryption is enabled, more records are protected than in an unencrypted backup. iLEAPP documentation states that encrypted iTunes backups are supported and that the GUI prompts for a password when encryption is detected. The command line accepts a password option.

Without the lawful password, a parser may still list manifest entries but cannot decrypt protected content. The examiner documents the limit. Guessing or bypassing the password is not acceptable.

### Keychain in Backups

An unencrypted local backup may include some keychain items in a form that tools can read. An encrypted backup protects more of them. A keychain item in a backup supports the conclusion that a credential was stored at backup time. It does not prove when it was created or used.

### Exclusions and Coverage

iOS backups exclude most cache directories and temporary files. They include application `Documents` and preference files by default. A developer can mark a file as excluded from backup. A database in an application's `Library/Application Support` directory may or may not be included depending on rules.

A backup therefore provides a filtered view. It does not contain unallocated space, system partitions, or deleted file remnants. A file missing from a backup may exist on the device.

### Cloud Backup Format

An iCloud backup is stored by the service. The local hash and manifest structure is not directly available. An examiner receives records through lawful process. The export format is defined by the provider and may change. Each export must be documented from its own contents.

## Forensic Analysis

### Observable Evidence

iOS backup evidence includes manifest entries, hashed files, metadata property lists, and backup timestamps. Each is an observation with a limit.

A manifest entry shows that a file was included. It does not show when the file was created on the device. A backup date shows when the backup ran. It does not date the events inside.

### Artifact Creation

The backup service creates the backup structure. Applications create the file content. This separation helps interpretation. Manifest fields are structural. Message rows and photographs are application content.

### Supported and Unsupported Conclusions

A manifest entry for a known messaging database supports the conclusion that the backup included that database. It does not prove that the database was current at the backup time. A file hash match between two backups supports the conclusion that the bytes are identical.

Alternative explanations include restore from an earlier backup, cloud sync, and exclusion rules. The examiner states them when they cannot be excluded.

### Reliability and Correlation

Manifest entries and metadata are more reliable than application content. A hash match across backups is strong. A visual match between an exported thumbnail and a file is weaker. A backup timestamp is a structural value.

## Practical Implementation

### Lab Environment

Use a synthetic backup folder. The following examples do not contact a device.

### Example: Querying a Synthetic Manifest

```python
import sqlite3
from pathlib import Path

manifest = Path.home() / "mobile-lab" / "ios-backup" / "working" / "Manifest.db"
connection = sqlite3.connect(f"file:{manifest}?mode=ro", uri=True)

rows = connection.execute(
    "SELECT domain, relativePath FROM Files WHERE relativePath LIKE '%Messages%' LIMIT 10"
).fetchall()
connection.close()

for domain, path in rows:
    print(f"{domain} :: {path}")
```

Purpose: the script finds manifest entries mentioning messages. Expected output is up to ten domain and path pairs. Interpretation: the path is the original path from the device. The hashed file name is built from the domain and path. Errors: a missing table means the manifest format is different. Limitations: the query reads live rows only.

Validation status: NOT_TESTED.

### Example: Reading Backup Metadata

```python
import plistlib
from pathlib import Path

info = Path.home() / "mobile-lab" / "ios-backup" / "working" / "Info.plist"
with info.open("rb") as handle:
    data = plistlib.load(handle)

for key in ("ProductType", "ProductVersion", "BuildVersion"):
    print(f"{key}: {data.get(key, 'not present')}")
```

Objective: the script prints device metadata from a synthetic backup. Expected output is three labelled lines. Interpretation: the values describe the device at backup time. Error handling: an invalid property list raises an exception. Limitations: field names vary by version.

Validation status: NOT_TESTED.

## Advanced Topics and Limitations

### Multiple Backups

An examiner may have several backups from one device. Compare manifests and hashes to find change. Each backup remains a separate source. A file present in the oldest backup but not the newest may have been deleted or excluded. Both remain possible.

### Processing Tools

Tools such as iLEAPP accept a backup folder as input. Record the tool name, version, input type, and any password flag. A tool result is derived output. Keep the original backup unchanged.

### Limits to State

- The backup is a filtered view with cached files excluded.
- Encrypted backups require lawful password access.
- Hashed names require the manifest for interpretation.
- Cloud exports have a different format and require lawful process.
- The examples are synthetic and were not executed for this note.

## Advanced Depth and Practice

### Historical Development of iOS Backups

Early iOS backups stored files with their original names. A user could browse the backup folder and find a database by name. That changed when Apple moved to a hashed naming scheme. The new scheme protected file names and improved deduplication.

A modern local backup contains a manifest that maps hashed names to original paths. This change made manual browsing impossible but made parsing more reliable. A tool can resolve a bundle identifier to a set of files without guessing.

Encrypted backups were added to protect sensitive data. When encryption is enabled, keychain items and other records receive stronger protection. The change created a new forensic boundary. An examiner with an encrypted backup and no lawful password can list files but cannot read protected content.

### Manifest Structure in Detail

The manifest database is a SQLite file. Its main table holds a file identifier, a domain, a relative path, flags, and a file hash. The domain is often an application bundle identifier. System domains cover call history, messages, contacts, and media.

A query by domain returns all files for an application. A query by relative path returns a specific artifact across domains. The examiner uses both. The file identifier is used to locate the content file on disk. It is not the same as the file hash in the manifest.

The manifest can contain entries for files that are absent from the backup folder. A file may have been removed by cleanup. An entry without a file is still evidence that the backup included the path at some point.

### Metadata Property Lists in Detail

Info.plist holds device metadata. Fields include the product type, product version, build version, and a backup date. These values establish which parsers apply. A parser for an older iOS version may miss newer artifacts.

Manifest.plist holds backup status and encryption information. Status.plist indicates whether the backup completed. An incomplete backup may still contain useful files, but the examiner must state that the backup was incomplete.

Property lists may be XML or binary. Python's plistlib handles both. The examiner records the tool version. A value from a property list is a claim written by the device, not a verified fact.

### Encryption Behavior

An encrypted backup uses a user password. The password is not the device passcode. It may be set separately in Finder or iTunes. When encryption is enabled, more records are protected than in an unencrypted backup. Keychain items are a common example.

iLEAPP documentation states that encrypted iTunes backups are supported and that the password can be provided through the graphical interface or a command line option. An examiner without lawful password access documents the limit. Guessing is not acceptable.

An unencrypted backup is not a full device image. It still reflects backup rules. Caches are excluded. Application developers can mark files as excluded. A missing file may be excluded by rule.

### Multiple Backup Analysis

A case may include several backups of the same device. Each backup has its own identifier and metadata. Compare manifests by domain and relative path. Compare content files by hash. A file present in one backup and absent in another may have been created, deleted, or excluded.

A difference does not prove an event. A user may have changed a backup setting. A service may have removed an older backup. The examiner lists alternatives.

### Cloud Backup Differences

An iCloud backup is not a local folder. The examiner receives records through lawful process. The export format is defined by the provider. Advanced Data Protection may reduce the categories available in an export. State what was requested and received.

A cloud record may have originated on another device. The account context belongs in the report. A device identifier in the export may help, but it is still a record from a service.

### Validation and Reporting

Validate a parser on a synthetic backup with known files. Confirm that the manifest resolves to the expected paths. Confirm that the metadata values are read. Record the parser name, version, and input type.

A report should name the backup identifier, the input type, the parser, the encryption state, and the coverage limits. Each artifact is cited with its manifest domain and path. The original backup is hashed before analysis.

### Hashed File Names

A hashed name is derived from the domain and relative path. It is not the content hash. Two files with the same content but different paths have different names. Two versions of the same path at different times may have different names if the content changed.

The examiner resolves names through the manifest. A guessed mapping is not acceptable. A tool that reports a file by its hashed name without the domain and path is incomplete. The report should cite the manifest entry.

A hash in the manifest may represent the file content. Comparing it with a computed hash supports integrity. A mismatch may indicate a changed file or a parser error. Stop and document the mismatch before continuing.

### Keychain in a Backup

An unencrypted local backup may contain some keychain items in a readable form. An encrypted backup protects more of them. A keychain item supports the conclusion that a credential was stored at backup time. It does not show when it was created or used.

A token in a backup may be refreshed. An old token may no longer be valid. The examiner does not treat a stored credential as active access. A cloud record may corroborate an account but not a specific login event.

### Common Student Errors

The first error is browsing a backup folder by file name. Hashed names require the manifest. The second error is treating the backup date as the event date. The third error is assuming that an unencrypted backup contains everything. Exclusion rules still apply.

A fourth error is opening the original backup with a parser that writes to it. Always work on a copy. Hash the original before analysis and verify afterwards.

### Documentation Template

A careful record reads as follows. "Backup identifier MOB-IOS-0004. Input type: local backup folder. Manifest database parsed with tool version recorded in the tool log. Device metadata from Info.plist reports product type and version. Encryption flag from Manifest.plist recorded. Artifact cited by domain and relative path from Files table. Cache directories excluded by backup rules. Original backup hashed before analysis." This structure is repeatable and clear.

### Backup Selection Artifacts

The backup service itself creates artifacts. A device may keep a record of the last backup date. A computer may keep a backup folder with a specific name. A cloud service may keep a backup manifest. These records show that a backup occurred. They do not show what the user did with the device.

A backup created shortly before collection may reflect current state. A backup created months earlier may reflect a different device state. The examiner compares the backup date with the collection date and states the gap.

### Cross-Source Comparison

A local backup, a cloud export, and a device extraction each provide a view. Compare them by hash where possible. A row present in all three is well supported. A row present only in the cloud may have been deleted locally. A row present only on the device may be newer than the backup.

Each comparison is a derived analysis. Record the source identifiers and the comparison method. Do not merge the sources into a single unqualified statement.

### Scope Note

This note covers the local iOS backup format. Cloud backup behavior is in [[Mobile-Cloud-Synchronization]]. General backup concepts are in [[Mobile-Backups]]. The SQLite structures used by the manifest are described in [[SQLite-Forensics]]. Use those notes instead of duplicating their explanations.

### Final Review

Ask four questions of every iOS backup. What is its identifier and metadata date? Is it encrypted, and is lawful password access available? Does the manifest resolve the artifacts of interest? What exclusion rules applied? A backup that cannot answer those questions is not ready for interpretation.

### Handling Large Backups

A local backup can contain hundreds of thousands of files. Copying every file into a working folder may be unnecessary. A targeted approach reads the manifest first, identifies the domains of interest, and extracts only those files. The target files are hashed as they are extracted.

A targeted approach has a coverage limit. A domain not selected will not be examined. The examiner records the selection criteria. A full manifest listing is kept as derived output so that a second examiner can see what was available.

### Backup Password Handling

An encrypted backup password is a sensitive credential. It should be stored according to case policy and never written into the note itself. The parser receives it at runtime. The report states that a lawful password was used without recording the value.

A password that does not decrypt the backup is either wrong or belongs to a different backup. The examiner verifies the backup identifier before retrying. Repeated guessing is not acceptable.

### Practical Tool Notes

iLEAPP accepts an iTunes backup folder as an input type. The command line uses an input type flag and a password option for encrypted backups. The graphical interface detects encryption and prompts for a password. Record the tool version and the modules that ran.

ALEAPP is the Android counterpart and does not parse an iTunes backup. Using the wrong tool is a common student error. Read the tool documentation for supported input types before running an examination.

### Detailed Manifest Query Patterns

A useful first query lists distinct domains and counts files in each. It shows which applications and system services contributed to the backup. A second query finds files by a path fragment such as a message database name. A third query retrieves the file identifier for a known domain and path.

Each query is saved with the output. A result without its query cannot be reproduced. The examiner works on a copy of the manifest because SQLite may write to a file when opening it. A read-only connection is preferred, but the working copy remains necessary.

A manifest entry with flags should be interpreted carefully. Flags may indicate that a file is protected or that it came from a system domain. The meanings are documented by the platform. An examiner does not guess a flag meaning from a number.

### File Recovery from a Backup

A file is recovered by resolving its identifier to a path in the backup folder. The file is copied to the working folder and hashed. The computed hash is compared with the manifest value when present. A match supports integrity. A mismatch stops the workflow.

The recovered file may be a SQLite database. Open a duplicate to avoid changing the working copy. Collect related WAL files if the backup included them. A backup without a WAL file may lack recent commits.

### Closing Reflection

The manifest is the key to an iOS backup. Without it, the backup is a folder of opaque names. With it, the backup becomes a structured evidence source. Read the manifest first and cite it with every finding.

### Final Review Questions

What is the backup identifier? Which metadata established the device? Is the backup encrypted? Which manifest entries resolved the artifacts? A backup without those answers is a folder of opaque names.

### Closing Reflection

The manifest is the key to the format. Read it first. Cite it with every finding. The hashed file names are a storage detail, not an evidence problem once the mapping is known.

## Case Study: Locating a Message Database

An examiner receives a synthetic iOS local backup. The folder contains hundreds of files named with hexadecimal strings. A direct listing reveals nothing useful. The examiner reads the manifest first.

A query on the domain column shows a system domain for messages. A second query on the relative path finds a database file name. The file identifier from that row gives the hashed name on disk. The file is copied to the working folder and hashed. The computed hash matches the manifest value.

The database is opened on a duplicate. A query returns message rows with stored times. The examiner records that the times are values in the database, not the backup date. The metadata property list gives the backup date separately.

The report cites the manifest domain and path for every artifact. A reader can repeat the lookup. The hashed file name is included only as a technical detail. This is the difference between a parse and a guess.

### Review Questions

What role does Manifest.db play? What information comes from Info.plist? Why are file names hashed? How does an encrypted backup differ from an unencrypted one? Why is a cloud export a separate source? Answering these questions confirms the format concepts.

A student who can answer them will resolve paths through the manifest before naming any artifact. That habit prevents most errors in iOS backup examination.

### Final Note on File Identity

A hashed file name is an address, not a label. The manifest supplies the label. A report that cites only the hashed name asks the reader to trust a string with no meaning. Cite the domain and path from the manifest every time.

### Final Note on Working Copies

A SQLite manifest may be written to when opened. Always open a copy. The original backup is preserved unchanged. A hash before and after parsing shows whether that goal was met.

### Closing Note on Encryption

An encrypted backup is a different evidence source from an unencrypted one. The encryption flag in the metadata tells the reader which rules applied. A password obtained lawfully is used at parse time and is not written into the note.

### Closing Note on Scope

A backup is not a file system image. It is a service view. State that in the report before listing any artifact.

## Summary

iOS local backups use hashed file names and a manifest database to preserve original paths. Metadata property lists establish device and backup state. An examiner reads the manifest first, treats backup times separately from artifact times, and states the limits of encryption and exclusions.

## References

- [Apple Platform Security: iCloud Backup security](https://support.apple.com/guide/security/icloud-backup-security/web) — Apple. August 2026 edition. Accessed 2026-11-27.
- [Apple Support: Back up or restore your iPhone](https://support.apple.com/en-us/108346) — Apple. Accessed 2026-11-27.
- [iLEAPP: iOS Logs, Events, And Plist Parser](https://github.com/abrignoni/iLEAPP) — Abrignoni and contributors. Accessed 2026-11-27.
- [Apple Developer: Property List programming guide](https://developer.apple.com/library/archive/documentation/Cocoa/Conceptual/Plist/PLT_Programming_Guide/PLT_Programming_Guide.html) — Apple. Accessed 2026-11-27.
- [SQLite documentation](https://www.sqlite.org/docs.html) — SQLite Consortium. Accessed 2026-11-27.
- [NIST SP 800-101 Rev. 1, Guidelines on Mobile Device Forensics](https://csrc.nist.gov/pubs/sp/800/101/r1/final) — NIST. May 2014. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
