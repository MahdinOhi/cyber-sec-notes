---
title: Android Backup Formats
aliases:
  - Android Backup File Format
  - adb backup Format
tags:
  - digital-forensics
  - mobile-forensics
  - android
  - backups
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Module 09
difficulty: advanced
---

# Android Backup Formats

> [!info]+ Key idea
>
> Android backups appear in several forms: a debug bridge backup stream, cloud Auto Backup sets, key-value backup data, and vendor tool formats. The debug bridge format is deprecated and often incomplete, so an examiner must identify the exact format before interpreting a backup.

Android has more backup formats than iOS because vendors and applications can add their own. A backup may be a stream produced by the Android Debug Bridge, a cloud dataset stored by a service, or a proprietary file from a vendor tool. Each has different coverage and encryption. This note explains the main formats and their forensic limits. General backup concepts are in [[Mobile-Backups]].

## Fundamentals

### Definition and Purpose

An Android backup format is the structure used to store backup data. The format defines how files, metadata, and encryption are arranged. An examiner needs the format to parse a backup without altering it.

Android provides backup services for users. Apps can participate through Auto Backup or key-value backup. A user or technician can also request a backup through the debug bridge. Vendors may add their own tools. The result is a range of formats with different coverage.

### Why Formats Matter

A parser built for one format will not read another. A debug bridge backup stream is not a ZIP archive. A cloud Auto Backup set is not a local folder of files. A vendor backup may be encrypted with a vendor key.

Format knowledge also explains negative results. A debug bridge backup may omit an application because the developer set `allowBackup` to false. That is a backup rule, not evidence that the application had no data.

### Key Terms

- adb backup is a command that requests a backup through the Android Debug Bridge.
- Auto Backup is a file-based backup service available from Android 6.0.
- Key-value backup is an older service that stores settings through a backup agent.
- allowBackup is an application manifest attribute that controls participation.
- Backup agent is application code that defines key-value backup content.
- Backup stream is the byte sequence produced by a backup tool.
- Tar archive is an uncompressed archive format often found inside a backup stream.
- Device-to-device transfer is a direct migration method between phones.

### Format Overview

| Format | Typical container | Coverage | Current status |
|---|---|---|---|
| adb backup stream | Custom header plus archive | User-selected applications | Deprecated and limited |
| Auto Backup | Cloud dataset | Most app files, up to a size limit | Current |
| Key-value backup | Service records | Settings from participating apps | Legacy but still documented |
| Vendor local backup | Vendor-specific | Varies | Device dependent |
| Device-to-device transfer | Proprietary | Selected data | Used for migration |

## Technical Internals

### The Debug Bridge Backup Stream

The `adb backup` command requests a backup from a connected device. The output is a stream with a custom header. Android Open Source Project documentation describes a magic string identifying an Android backup, followed by fields for a version number, a compression flag, and an encryption indicator. When no password is supplied, the archive body is typically a tar stream. When a password is supplied, the body is encrypted.

An examiner must not rely on byte offsets from memory. The header fields are documented in the platform source. A parser should be validated against a synthetic backup produced from a test device.

The archive body contains files from applications that allowed backup. File paths reflect application data directories. The stream may include a manifest with package names. A missing package means the backup did not include it, not that the application was absent.

### Application Participation

An application controls backup participation through its manifest. The `allowBackup` attribute can enable or disable backup. Developers may also define include and exclude rules. An application that disables backup will not appear in a debug bridge backup or Auto Backup dataset.

Android documentation states that Auto Backup is enabled by default for apps targeting Android 6.0 or higher and that apps can opt out. Auto Backup stores data in the user's Google Drive with a per-app size limit. Key-value backup uses the Android Backup Service with a smaller limit. These limits mean a cloud backup may be partial.

### Encryption in Android Backups

A debug bridge backup can be encrypted with a user supplied password. The encryption protects the archive body. A parser without the password cannot read the files. The examiner uses a lawful password when available and documents the limit otherwise.

Auto Backup data is protected by the service. Access through the service requires lawful process. The examiner does not attempt to bypass service controls.

### Cloud Auto Backup Datasets

A cloud Auto Backup dataset is not a simple archive. It is a set of records held by the service. An examiner may receive an export through legal process. The export may include file paths, timestamps, and content. Exact fields vary and must be documented from the export itself.

Cloud backup data may be older than the device state. It may include files from applications that are no longer installed. A package name in a cloud backup does not prove that the application is currently installed.

### Vendor Backup Formats

Manufacturers may provide local backup tools. These tools produce proprietary files. Some use ZIP or SQLite internally. Others use custom containers. Documentation is often limited. A tool that reads one vendor format may not read another.

A vendor backup may include more data than a debug bridge backup because it uses privileged interfaces. It may also include device configuration and system settings. The examiner records the tool name and version.

## Forensic Analysis

### Observable Evidence

Android backup evidence includes package lists, file paths, file content, manifest entries, and backup metadata. Each is an observation with a limit.

A package in a backup shows that the backup process included data from that package. It does not prove when the application was installed or used. A file timestamp inside a backup is a copied value.

### Interpretation Rules

An examiner follows four rules.

1. Identify the backup format before parsing.
2. Record the application manifest rules when known.
3. Treat missing packages as a coverage limit.
4. Keep backup times separate from artifact times.

### Supported and Unsupported Conclusions

A backed-up database with message rows supports the conclusion that the backup included those rows. It does not prove that the messages were created on that device at the stored times. A backup with no data from an application does not prove that the application was unused.

Alternative explanations include opt-out rules, size limits, cloud retention, and restore from an earlier set. The examiner states them when they cannot be excluded.

### Reliability and Correlation

Manifest entries are structural. File content is application-controlled. A hash match between a backup file and a device file is strong. A package list from a cloud export is weaker because it may include removed applications.

## Practical Implementation

### Lab Environment

Use a personal test device with no private data. The debug bridge backup example is for a disposable device only. The command is deprecated and may produce an empty backup on newer devices.

### Example: Requesting a Lab Backup

```bash
#!/usr/bin/env bash
# Disposable lab device only. Verify authorization before running.
set -euo pipefail

out="$HOME/mobile-lab/android-backups/lab.backup"
mkdir -p "$(dirname "$out")"

adb devices -l
adb backup -all -noapk -nosystem -f "$out"
ls -l "$out"
```

Purpose: the command requests a backup of user applications. Syntax: `-all` includes all apps that allow backup, `-noapk` omits packages, `-nosystem` omits system apps, and `-f` sets the output file. Privileges: USB debugging must be enabled on the test device. Expected output: a file with a backup header, or an empty file if no app participated. Errors: an unauthorized device produces a message on the device screen. Limitations: the command is deprecated and many applications opt out. Never use it on evidence.

Validation status: NOT_TESTED.

### Example: Checking the Backup Header

```python
from pathlib import Path

backup = Path.home() / "mobile-lab" / "android-backups" / "lab.backup"
head = backup.read_bytes()[:32]
print(repr(head))
```

Objective: the script prints the first bytes of a synthetic backup. Expected output starts with the Android backup magic string if the format is correct. Interpretation: a different prefix means the file is not this format. Error handling: a missing file raises `FileNotFoundError`. Limitations: the script does not parse fields or decrypt content. Do not infer more than the prefix.

Validation status: NOT_TESTED.

## Advanced Topics and Limitations

### Deprecation

The debug bridge backup command is deprecated. Modern devices and applications may not support it. An examiner must not assume that an empty result means no data. A current extraction method is preferred when available. Report the method and its limits.

### Cloud Evidence

Cloud backups require lawful process. An export may not include all categories. Retention policies may have removed older sets. The examiner records what was requested and what was received.

### Limits to State

- The backup format determines the parser.
- Application opt-out rules may omit data.
- Encrypted backups require lawful password access.
- Cloud exports depend on service retention.
- The examples are synthetic and were not executed for this note.

## Advanced Depth and Practice

### Evolution of Android Backup Services

Android 2.2 introduced key-value backup. Applications implemented a backup agent and declared it in the manifest. The data was small and intended for settings. The service stored records in the Android Backup Service with a small per application limit.

Android 6.0 introduced Auto Backup. It is file based and enabled by default for applications that target that version or later. It uploads files to the user's Google Drive account with a larger per application limit. A developer can opt out with a manifest attribute or define include and exclude rules. Android documentation states that Auto Backup includes most directories assigned to the application by the system.

Device to device transfer became another path. A user can move data directly between phones over a cable or wireless link. The transfer is not a backup file that an examiner can parse in the same way. It produces a restored device state.

The debug bridge backup path predates these services and is now deprecated. A modern device may return an empty file because applications opt out or the interface is disabled. An examiner must not treat that as an absence of data.

### Key-Value Backup in Detail

A key-value backup is defined by application code. The backup agent receives a stream and writes key-value pairs. The system batched requests from multiple applications and uploaded them periodically. Restoring happened when the application was installed.

Forensically, key-value data is small. It may contain settings, flags, and small tokens. It rarely contains messages or media. A parser for key-value backup data must understand the application's agent format. A generic SQLite parser will not help.

Because the agent defines content, a missing value may mean the developer never backed it up. That is a coverage limit, not evidence that the value did not exist on the device.

### Auto Backup in Detail

Auto Backup copies files from the application data directory. It shuts down the application during backup. That means the database files are in a stable state, which improves forensic value. The service may include a write-ahead log if the application left one.

Include and exclude rules are defined in XML. A developer can exclude a file by path. An examiner who finds a missing database should check whether the application excluded it. The manifest of the application may contain the rule.

Cloud storage of Auto Backup data means an examiner normally receives an export through legal process. The export is not the same as a local backup folder. Field names and structures must be documented from the export itself.

### Debug Bridge Format Details

The Android Open Source Project documents the backup stream format. It begins with a magic string that identifies an Android backup. A version field follows. A flag indicates whether the body is compressed. Another field indicates whether encryption is used. When no password is supplied, the body is typically a tar archive.

A parser should validate the magic string and version before attempting to read further. It should not assume a compression algorithm from memory. The parser records the version it supports and rejects unsupported versions. Validation against a synthetic backup is required.

An examiner should not publish byte offsets as fact without checking the current source. Format details can change. The vault describes the fields at a conceptual level and requires validation before reliance.

### Vendor Formats

Manufacturers may provide a local backup tool. The output may be a ZIP archive, a SQLite database, or a custom container. Some tools encrypt the output with a user password. The tool may use privileged interfaces to read more than a standard backup.

A vendor format is a separate evidence source. An examiner records the manufacturer, tool name, version, and options. A parser validated for one vendor should not be assumed to work for another. A negative result from an unsupported parser is not a finding.

### Advanced Interpretation

A backup package name does not prove current installation. A cloud backup can retain data from an application that was uninstalled. A device to device transfer can restore records that originated elsewhere. An examiner uses installation records from the device when available.

A file timestamp inside a backup is a copied value. The backup metadata date is a separate value. A timeline built from backup data must label both. A restored device may hold old internal timestamps under new file system timestamps.

### Validation and Reporting

Validate a parser on a synthetic backup with known files. Confirm that the magic string is recognized, that the archive is read, and that the known files appear. Record the parser version. A tool that fails should not be used on evidence.

A report should name the backup format, the creation method, the encryption state, the parser, and the coverage limits. It should list missing packages as coverage limits rather than as negative findings.

### Backup Exclusions and Coverage

An application controls its participation. The manifest attribute `allowBackup` can disable backup entirely. Auto Backup rules can exclude specific paths. A developer may also exclude files that contain sensitive data. These rules are legitimate design choices.

The examiner reads the application manifest when the APK is available. The manifest shows whether backup was enabled and what rules applied. This is stronger than guessing from the backup contents. An application that disables backup will not appear in a debug bridge backup or Auto Backup dataset.

A missing package in a cloud export may also reflect retention. A service may keep backups for a limited period. An older backup may have been removed by the service. The examiner states what date range was requested from the provider.

### Encryption of Debug Bridge Backups

When a password is supplied to the debug bridge backup command, the archive body is encrypted. A parser without the password cannot read the files. The examiner uses lawful disclosure when available. Guessing is not an acquisition method.

An unencrypted backup is not automatically trustworthy. The backup process ran on a device whose clock may be wrong. Files inside may be stale. The backup metadata is a better source for the device model and OS version than file contents.

### Cloud Export Handling

A cloud export may arrive as JSON, CSV, or a set of files. The examiner records the export date and the requested range. Each record should be linked to its source query. A hash of the export file is recorded before parsing.

A cloud export may contain records from multiple devices. A device identifier field may help. An examiner does not attribute a record to the collected phone without support. The account context belongs in the report.

### Common Student Errors

The first error is treating an empty debug bridge backup as proof of no data. Modern applications and devices often disable this path. The second error is reading a package list from a cloud backup as an installed application list. The third error is ignoring the application manifest. A manifest rule explains many gaps.

### Documentation Template

A careful record reads as follows. "Backup format: debug bridge stream, version recorded from header. Source: disposable lab device. Encryption: none. Parser and version: recorded in tool log. Packages included: listed in appendix. Coverage limit: applications with allowBackup disabled were not included. Output hash: recorded in derived manifest." The same structure applies to a cloud export with the format name changed.

### Scope Within This Domain

This note covers Android backup formats. It does not repeat the general backup concepts in [[Mobile-Backups]] or the cloud evidence process in [[Mobile-Cloud-Synchronization]]. Use those notes for background. Cross-domain topics such as cloud storage architecture belong to `07-Web-Security/` and are referenced by path only. The focus here is the container format and what it includes.

### Final Review

Ask four questions of every Android backup. What produced it? What format is it? What did the application rules allow? What parser was used? A backup without those answers is an unlabelled collection of bytes.

The format answer determines the tool. The rule answer determines the coverage statement. The parser answer determines whether the result can be repeated. All four belong in the report.

### Comparing Android and iOS Backups

Android backups are more varied than iOS backups. iOS has one dominant local format with a manifest and hashed files. Android has several services, a deprecated debug bridge stream, and vendor formats. An examiner cannot assume a single parsing workflow across both platforms.

Both platforms filter content. Both may encrypt. Both may omit caches. Both can produce partial datasets. The difference is in the structure and in the number of variable rules. A report should name the platform and the exact service used.

### Practical Handling Notes

Keep the original backup unchanged. Work on a copy. Hash the original before parsing. Record the parser output in a derived folder. A parsed report is analytical output, not original evidence.

When a backup is encrypted, store the password according to the case policy. Do not write it into the note itself. The vault does not store real credentials.

### Closing Reflection

A backup is a service view of a device. It is useful because it is accessible. It is limited because it is filtered. The examiner reads the rules before the data and states the rules in the report.

### Detailed Format Field Notes

The debug bridge header contains a magic string, a version, a compression flag, and an encryption flag. The magic string identifies the format. The version tells a parser which rules apply. The compression flag tells the parser whether to decompress the body. The encryption flag tells the parser whether a password is required.

An examiner should read these fields from the file, not from documentation alone. A parser that assumes a version may misread a newer file. A parser that ignores the compression flag may treat compressed bytes as a tar archive. Validation on a synthetic backup with known settings is the practical control.

The body of an unencrypted backup is typically a tar archive. A tar archive preserves file paths and metadata. A parser can list the paths without extracting every file. That is useful when the backup is large. The examiner records the list as derived output.

### File Selection in Auto Backup

Auto Backup includes most application files. A developer may exclude caches or large media. The rules are declared in an XML resource inside the application. An examiner with the application package can read those rules. A rule that excludes a directory explains its absence in the cloud dataset.

The service shuts down the application during backup. This produces a stable view of databases. It also means a backup may not include data written immediately before the backup started if the application could not flush it. The examiner treats the backup as a snapshot, not a perfect mirror.

### Restore and Migration Effects

A restored device may contain records from a backup made years earlier. The internal timestamps remain old. The file system timestamps reflect the restore. An examiner must not place the file system time in a timeline of user activity without noting the restore.

Device to device transfer can create a similar pattern. A message on the new phone may have been created on the old phone. The database row does not record that move. A cloud record may be the only source that shows the earlier device.

### Final Review Questions

What produced the backup? Which format fields were read? Which application rules applied? Which parser was used? A format analysis without those answers is incomplete.

### Closing Reflection

An Android backup is not one thing. It may be a debug stream, a cloud dataset, or a vendor file. Name the format before naming the findings.

## Case Study: An Empty Debug Bridge Backup

A student requests a debug bridge backup from a synthetic lab device. The command completes and produces a small file. The header shows the Android backup magic string. The body contains almost no files. The student is about to report that the device has no application data.

The examiner pauses and checks three things. First, the header fields show the version and that the body is not encrypted. Second, the package list from the device shows several installed applications. Third, the application manifests show that `allowBackup` is disabled for the applications of interest.

The finding changes. The backup is valid for the format and empty for the selected applications by rule. The report states the coverage limit. The examiner uses a different method to reach the application data.

This case shows why format knowledge matters. A valid file with an empty body is not a failed acquisition. It is a correct result for a narrow method.

### Review Questions

Which header fields identify an Android debug backup? Why is the debug bridge path deprecated? What does the `allowBackup` attribute control? How does Auto Backup differ from key-value backup? Why is a cloud export not the same as a local archive? Answering these questions confirms the format concepts.

A student who can answer them will identify the format before choosing a parser. That is the practical skill this note builds.

### Final Note on Tool Logs

Keep the tool log with the case record. It shows the command, the options, the version, and any error. A backup format finding is stronger when the tool log is available. A reader can see exactly how the file was read.

### Closing Note

Name the format before the parser. The parser is only as good as the format identification. A wrong format produces a wrong result with no error message.

## Summary

Android backup formats range from deprecated debug bridge streams to cloud datasets and vendor files. An examiner identifies the format, records the coverage limits, and treats a missing package as a possible opt-out rather than an absence of data.

## References

- [Android Developers: Back up user data](https://developer.android.com/guide/topics/data/backup) — Google. Accessed 2026-11-27.
- [Android Developers: Auto Backup for Apps](https://developer.android.com/guide/topics/data/autobackup) — Google. Accessed 2026-11-27.
- [Android Debug Bridge documentation](https://developer.android.com/studio/command-line/adb) — Google. Accessed 2026-11-27.
- [Android Open Source Project](https://source.android.com/) — Google. Accessed 2026-11-27.
- [NIST SP 800-101 Rev. 1, Guidelines on Mobile Device Forensics](https://csrc.nist.gov/pubs/sp/800/101/r1/final) — NIST. May 2014. Accessed 2026-11-27.
- [ALEAPP: Android Logs Events And Protobuf Parser](https://github.com/abrignoni/ALEAPP) — Abrignoni and contributors. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
