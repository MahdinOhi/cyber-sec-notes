---
title: Mobile Backups
aliases:
  - Smartphone Backups
  - Backup Forensics on Mobile
tags:
  - digital-forensics
  - mobile-forensics
  - backups
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Module 09
difficulty: intermediate
---

# Mobile Backups

> [!info]+ Key idea
>
> A mobile backup is a filtered, decrypted view of selected device data created by the operating system or a vendor tool. It is often the most accessible evidence source on a locked device, but it is not a raw copy and it does not contain everything that was on the device.

Backups are the most common source of mobile evidence in casework. They are easier to obtain than a file system extraction and can work on a device that is locked, if a lawful password is available. They also have clear limits. Backup rules exclude some files. Backup timestamps describe the backup operation, not the user's actions. This note explains backup concepts. Format details belong to [[Android-Backup-Formats]] and [[iOS-Backup-Formats]].

## Fundamentals

### Definition and Purpose

A mobile backup is a copy of selected data from a device, created by the operating system or a vendor application. The backup is stored outside the device, on a computer or in a cloud account. Its purpose is to let a user restore data after loss or upgrade.

For forensics, a backup is a useful source because it is produced through supported interfaces. The backup process can read protected files while the device is unlocked. The resulting backup may contain decrypted records even when the raw storage would be unreadable.

### Why Backups Matter

Backups can provide evidence when the device is locked, damaged, or unavailable. A local backup made before the device was lost may contain the messages and photographs of interest. A cloud backup may contain older records that were removed from the device.

Backups also create interpretation problems. A backup may include a record that was synced from another device. It may omit an application's data because the developer excluded it. It may contain a database without its write-ahead log. The examiner must understand these limits before drawing conclusions.

### Key Terms

- Local backup is stored on a computer or external drive.
- Cloud backup is stored in a service account.
- Encrypted backup protects its contents with a user password.
- Manifest is a database that maps stored file names to original paths.
- Backup set is the collection of files and metadata that make one backup.
- Incremental backup stores only changes since an earlier backup.
- Full backup stores all selected data at one time.
- Backup exclusion is a rule that prevents a file from being included.

### Backup Types

| Type | Created by | Storage | Forensic note |
|---|---|---|---|
| iOS local backup | Finder or iTunes | Computer | Uses hashed names and a manifest |
| iOS cloud backup | iCloud | Vendor cloud | Requires lawful account access |
| Android Auto Backup | Operating system | Vendor cloud | File based, with exclusions |
| Android key-value backup | Application agent | Vendor service | Small settings data |
| adb backup | Debug bridge tool | Computer | Deprecated and often incomplete |
| Vendor suite backup | Manufacturer tool | Computer or cloud | Format varies by vendor |

## Technical Internals

### How a Backup Is Created

The backup process runs as a system service. It reads files through the operating system and applies backup rules. It then writes the data into a backup structure. Some platforms hash file names. Some store original paths. Both record metadata such as file size and modification time.

The process may run while the device is locked. Files protected by strong classes may be unavailable. Files that were readable at the time can be decrypted and included. The backup therefore reflects the state of keys at backup time.

### What Is Included

Operating systems include most user-created files and application databases. They exclude caches, temporary files, and paths marked by developers. iOS excludes most `Library/Caches`. Android Auto Backup includes most application files by default but allows exclusions.

A backup is not a file system image. It does not contain unallocated space, deleted file remnants, or system partitions. It usually does not contain the encryption keys for the device itself. An examiner who needs those must use a different acquisition method.

### Backup Metadata

A backup set includes metadata. iOS backups include a property list with device information and a manifest database. Android cloud backups include metadata held by the service. Local tool backups may include a small manifest.

Metadata helps the examiner establish provenance. It may show the device model, the OS version, the backup creation time, and whether encryption was enabled. These values are observations. They do not prove that the device held the same data at another time.

### Encryption of Backups

A backup may be unencrypted or encrypted with a password. An encrypted backup protects more data than an unencrypted one. On iOS, enabling backup encryption causes keychain items and some other records to be protected. Without the lawful password, a parser may list files but not decrypt their contents.

The examiner never attempts to guess or bypass a backup password. The correct action is to document the limit and seek lawful access.

### Backup Timing and Change

A backup is a snapshot. It reflects data at the time the backup process read each file. Files may change while the backup runs. A long backup may contain a mix of states. The examiner records the backup time and the file timestamps inside it.

Multiple backups of the same device may exist. Comparing them can show change. Each backup remains a separate source. A difference between two backups does not prove when a user acted.

## Forensic Analysis

### Observable Evidence

Backup evidence includes included files, manifest entries, device metadata, encryption status, and backup timestamps. Each is an observation with a limit.

A manifest entry shows that a file was included. It does not show when the file was created on the device. A backup timestamp shows when the backup was made. It does not show when a user performed the recorded action.

### Artifact Creation

The operating system creates backup files. Applications do not normally create them. That makes backup metadata more reliable than application content. A manifest is a structural record. A message body inside a backed-up database is application content.

### Supported and Unsupported Conclusions

A backup containing a message row supports the conclusion that the backup process included that row. It does not prove that the message was created at the stored time. A backup that lacks an application's data does not prove that the application was not used. The application may have been excluded from backup.

Alternative explanations include restore from an earlier backup, cloud sync, and exclusion rules. The examiner states them when they cannot be excluded.

### Reliability and Correlation

A hash match between a backup file and a device file is strong evidence of identity. A manifest entry is structural. A file timestamp inside a backup is a copied value.

Correlation across backups and cloud exports improves findings. A file present in several sources with matching hashes is well supported. A file present only in one backup needs a more cautious statement.

## Practical Implementation

### Lab Environment

Use a synthetic backup folder created for training. The following examples do not contact a device.

### Example: Listing a Synthetic Backup Folder

```bash
#!/usr/bin/env bash
# Synthetic backup folder only.
set -euo pipefail

backup="$HOME/mobile-lab/backups/synthetic"
out="$HOME/mobile-lab/backups/derived"
mkdir -p "$out"

find "$backup" -type f | wc -l > "$out/file-count.txt"
du -sh "$backup" > "$out/backup-size.txt"
find "$backup" -maxdepth 1 -type f -printf '%f\n' | sort > "$out/top-level.txt"

cat "$out/file-count.txt" "$out/backup-size.txt"
```

Purpose: the script records basic backup properties. Syntax: `find` lists files, `wc -l` counts them, and `du -sh` reports size. Privileges: none. Expected output: a count and a size. Interpretation: these values describe the synthetic backup. Errors: a missing folder stops the script. Limitations: the script does not parse the manifest or verify hashes.

Validation status: NOT_TESTED.

### Example: Reading Synthetic Backup Metadata

```python
import plistlib
from pathlib import Path

info = Path.home() / "mobile-lab" / "backups" / "synthetic" / "Info.plist"
with info.open("rb") as handle:
    data = plistlib.load(handle)

for key in ("BackupVersion", "ProductVersion", "ProductType", "LastBackupDate"):
    print(f"{key}: {data.get(key, 'not present')}")
```

Objective: the script reads backup metadata from a synthetic property list. Dependencies are the Python standard library. Expected output is four labelled values. Interpretation: a backup date is the time of backup. It is not the time of the events stored inside. Error handling: an invalid property list raises an exception. Limitations: field names vary across platforms.

Validation status: NOT_TESTED.

## Advanced Topics and Limitations

### Multiple Backups

A case may include several backups from different dates. An examiner compares them to identify change. A file that appears only in the newer backup may have been created or restored. A file that disappears may have been deleted or excluded. The examiner does not choose one explanation without support.

### Restore Artifacts

A device restored from a backup may contain records with old internal timestamps and new file system timestamps. This is a common source of timeline confusion. The examiner reads both and states the restore as a possible explanation.

### Limits to State

- A backup is a filtered view, not a raw image.
- Backup rules excluded some files by design.
- Encrypted backups require lawful password access for full parsing.
- Backup times are not event times.
- The examples are synthetic and were not executed for this note.

## Advanced Depth and Practice

### Historical Development of Mobile Backups

Early phones had no backup service. Contacts and messages lived only on the device or on a SIM card. A user who lost a phone lost the data. The first backup mechanisms were vendor desktop tools that read a fixed set of fields over a cable. They were proprietary and covered little.

Smartphones introduced full backup services. Apple provided a local backup through iTunes and later Finder, and a cloud backup through iCloud. Android provided key-value backup and later Auto Backup. These services copied application files rather than fixed fields. They also introduced filtering rules, because not every file should be restored to a new phone.

The forensic community quickly recognized the value of backups. A backup could be parsed on an examiner's workstation without interacting with a locked device. Tool support grew. Today a backup is often the first artifact requested when a phone is unavailable or locked.

SP 800-101 Revision 1, published in May 2014, describes backups as an acquisition category. It remains the published NIST guide, but it predates current encryption and cloud protection models. Use current vendor documentation for format details.

### Why Backup Evidence Differs from Device Evidence

A backup is created by a process that reads through the operating system. That process applies rules. It selects files, skips caches, and may decrypt protected content. The resulting set is therefore a user-data view at a moment in time.

A device extraction reads storage or files as they exist at collection time. It may include caches and system files that backups exclude. It may also be blocked by encryption that the backup service could bypass.

Neither source is complete. A backup can contain a message row that a file system extraction lacks because the device was locked. A file system extraction can contain a cache that the backup omitted by rule. The examiner uses both and labels each.

### Comparing Backup Sources

| Property | Local backup | Cloud backup | Vendor tool backup |
|---|---|---|---|
| Created by | Finder or iTunes, OS service | Vendor service | Manufacturer software |
| Access requirement | Computer and lawful password | Lawful account access | Vendor tool and device |
| Format visibility | Documented structure | Provider defined | Proprietary |
| Typical gap | Caches excluded | Retention and settings | Tool coverage |

A case may include more than one of these. Compare them by hash where possible. A file present in the local backup but not the cloud backup may reflect a different backup date or a setting. It is not proof of deletion.

### Backup Timing in Detail

A backup runs over a period. The metadata date usually records when it began or completed. Individual files carry timestamps copied from the device. Those timestamps may predate the backup by years.

A restore creates another timing problem. A device restored from a backup contains records with old internal timestamps and new file system timestamps. An examiner who reports only the file system time may place the record at the restore date. Report both values and name the restore as an alternative explanation.

### Coverage Statements for Backups

A backup coverage statement should answer the following questions.

1. Was the backup local or cloud?
2. Was it encrypted, and was a lawful password available?
3. Which metadata file established the device model and version?
4. Which exclusion rules applied to the applications of interest?
5. Were caches included or excluded?
6. Was a WAL file included with each database?

A statement that omits these points leaves the reader unable to judge a negative result.

### Validation of Backup Parsing

Validate a backup parser on a synthetic backup with known content. Create a test device with a known message, a known call, and a known photograph. Make a backup. Confirm that the parser reports those records. Record the parser name and version.

A parser that reports many records is not necessarily correct. Confirm that the values match the known content. A parser that reports zero records on a known backup is not acceptable.

### Common Student Errors

The first error is treating the backup date as the event date. The second is assuming that a missing application means the application was never installed. Backup rules and size limits explain many absences. The third error is ignoring encryption. An encrypted backup yields fewer readable records without a lawful password.

### Documentation Requirements

Record the backup folder path and hash before parsing. Record the metadata values that establish device identity. Record the parser name, version, and options. Record each artifact with the path from the manifest. Keep all output in a derived folder.

### Scope Note

This note covers backup concepts. Format details belong to [[Android-Backup-Formats]] and [[iOS-Backup-Formats]]. Cloud records belong to [[Mobile-Cloud-Synchronization]]. Use those notes rather than duplicating their content here.

### Android Backup Behavior in Detail

Android provides several backup paths. Auto Backup is file based and enabled by default for applications that target recent versions. It uploads files to the user's cloud account. The service includes most files in the application data directory, but a developer can exclude paths. The service also has a per application size limit, so a large media set may be partial.

Key-value backup is older. An application implements a backup agent that defines exactly what settings to store. The data is small and intended for preferences, not content. A device may contain both Auto Backup data and key-value data for the same application.

The debug bridge backup path is deprecated. Many applications opt out through the manifest. An examiner who uses it must report the opt-out possibility. A debug bridge backup is not a substitute for a validated extraction.

A local vendor backup may include more than either service. Vendors use privileged interfaces and may store device settings, call records, and media. The format is proprietary. An examiner records the tool name and version. A backup from one vendor tool is not readable by another without documentation.

### iOS Backup Behavior in Detail

A local iOS backup has a stable structure. Files are stored under hashed names. A manifest database maps each hash to a domain and relative path. Metadata property lists record device identity and backup state. This consistency makes local backups easier to parse than Android backups.

An encrypted iOS backup uses a user password. The encryption covers file contents and keychain items. When encryption is enabled, more data is protected. iLEAPP documentation states that encrypted iTunes backups are supported and that the password can be supplied on the command line or through the graphical interface. An examiner without the lawful password documents the limit.

An iCloud backup is a cloud service. The local structure is not available. A provider export has a different format and must be documented from its own contents. The export may omit categories protected by advanced data protection settings.

### Artifact Recovery from Backups

Backups are strong sources for specific artifact types. Messages, calls, contacts, photographs, browser history, and application databases are commonly present. Caches and temporary files are usually absent. System logs and boot records are not present.

An examiner begins by reading the backup metadata. The device model and OS version decide which parsers to use. The manifest then identifies candidate files. Each candidate is copied to a working folder before parsing. The original backup remains unchanged.

A database recovered from a backup may include a write-ahead log. The examiner collects related files together. A query on the working copy may checkpoint the log. The original backup must be hashed before analysis and checked afterward.

### Multiple Backup Comparison

When several backups exist, compare them in a structured way.

1. List each backup with its identifier and metadata date.
2. Compare manifest entries by domain and relative path.
3. Compare file hashes for common paths.
4. Identify files that appear only in one backup.
5. For each difference, list at least two explanations.
6. Record the comparison output as derived evidence.

A file that appears only in the newest backup may have been created, restored, or synced. A file that disappears may have been deleted, excluded, or moved to a different backup set. The comparison narrows the question. It does not answer it alone.

### Legal and Ethical Boundaries

A backup may contain the entire private life of a person. An examiner must work within authorization. A training backup must be synthetic or created from a personal test device. Do not parse another person's backup without lawful authority. A cloud account requires the proper legal process.

The same boundary applies to backup passwords. An examiner does not guess or bypass a password. Lawful disclosure is the correct route. When it is unavailable, the report states that protected content was not examined.

### Reporting Example

A careful backup finding reads as follows. "The local backup identifier MOB-BK-0002 was created on 2026-11-20 at 09:15 UTC as reported by its metadata file. The manifest listed a messaging database for the bundle identifier of the test application. The database was copied to the working folder, hashed, and queried. The query returned three message rows with stored values as listed in the appendix. The backup date is the backup operation time, not the message time. Cache directories were excluded by backup rules and were not examined."

That paragraph states the source, the method, the observation, and the limit. A second examiner can repeat the work from it.

### Backup Integrity and Verification

A backup is a collection of many files. Integrity verification works at two levels. The whole backup folder can be hashed as a manifest of paths and digests. Individual files can be hashed as they are extracted for analysis. Both levels are useful.

A manifest created before parsing lets a second examiner confirm that the backup did not change. A manifest of extracted files lets the examiner confirm that the working copy matches the backup content. A difference is not always corruption. A parser may create derived files inside the working folder. Keep derived output in a separate directory so that the manifest remains meaningful.

A matching hash supports integrity. It does not prove that the backup was collected correctly in the first place. The collection record must state the source, the method, and the operator.

### Backup Artifact Correlation

A backup finding becomes stronger when it agrees with another source. A message row in a backup can be compared with a notification record on the device. A photograph in a backup can be compared with a cloud asset. A call row can be compared with a provider record. Each comparison uses the source path and hash where possible.

A disagreement needs an explanation. A backup may be older than the device. A cloud record may come from another device. A row may have been restored. The examiner lists these alternatives rather than choosing one.

### Emerging Practice

Backup parsing tools continue to add artifact modules. ALEAPP and iLEAPP are examples in this domain's inventory. Both accept multiple input types and produce structured reports. A tool result is derived output. Record the tool name, version, and modules run.

Automation is useful when several backups must be processed. A common schema with fields for source, artifact type, timestamp, and value allows comparison. The original backups stay unchanged. The comparison output is derived and labelled.

### Final Review Questions

What created the backup? What does the metadata say about the device? Which files did the rules allow? Which parser produced the report? A backup finding without those answers is incomplete.

### Closing Reflection

A backup is a service view of a device. It is accessible and filtered. The examiner reads the rules first and the data second. The report names the source and the limit in the same paragraph.

## Case Study: Two Backups of One Device

A laboratory creates two backups of a synthetic device. The first is made on Monday. The second is made on Friday. The Monday backup contains a note database with three rows. The Friday backup contains the same database with five rows. A photograph present on Monday is absent on Friday.

The observations are the two backup identifiers, their metadata dates, and the manifest entries. The interpretation is that the backup set changed between the two dates. The note database gained two rows. The photograph is no longer included. The assumption that the user deleted the photograph is not supported.

Alternative explanations include a changed backup setting, an application exclusion rule, a cloud offload, and a device restore. The examiner compares hashes for the rows that appear in both backups. A matching hash supports identity. A missing file is reported as a coverage difference between the two backups.

This exercise teaches the main backup lesson. A backup is a view at a time. A change between views is evidence of change in the view, not proof of a human decision.

### Review Questions

Why is a backup not a raw image? What does the backup metadata establish? How can exclusion rules explain a missing artifact? Why must a backup date be kept separate from an artifact date? What is the forensic value of comparing two backups? Answering these questions confirms understanding of the backup concept.

A student who can answer them will not report a filtered view as a complete device. That is the central skill in this note.

### Final Note

The backup is a source, not the whole case. Use it with the device, the cloud, and the documentation. The report should make clear which source supplied each fact.

## Summary

Mobile backups are accessible, filtered views of device data. They are valuable on locked devices and can contain decrypted records. An examiner records the backup type, encryption status, and metadata, and states the limits created by exclusions and timing.

## References

- [Android Developers: Back up user data](https://developer.android.com/guide/topics/data/backup) — Google. Accessed 2026-11-27.
- [Apple Support: Back up or restore your iPhone](https://support.apple.com/en-us/108346) — Apple. Accessed 2026-11-27.
- [Apple Platform Security: iCloud Backup security](https://support.apple.com/guide/security/icloud-backup-security/web) — Apple. August 2026 edition. Accessed 2026-11-27.
- [NIST SP 800-101 Rev. 1, Guidelines on Mobile Device Forensics](https://csrc.nist.gov/pubs/sp/800/101/r1/final) — NIST. May 2014. Accessed 2026-11-27.
- [iLEAPP: iOS Logs, Events, And Plist Parser](https://github.com/abrignoni/iLEAPP) — Abrignoni and contributors. Accessed 2026-11-27.
- [SQLite documentation](https://www.sqlite.org/docs.html) — SQLite Consortium. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
