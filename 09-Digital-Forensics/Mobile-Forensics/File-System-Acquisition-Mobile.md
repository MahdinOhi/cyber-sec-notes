---
title: File System Acquisition on Mobile Devices
aliases:
  - Mobile File System Extraction
  - Full File System Acquisition
tags:
  - digital-forensics
  - mobile-forensics
  - acquisition
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Module 09
difficulty: advanced
---

# File System Acquisition on Mobile Devices

> [!info]+ Key idea
>
> File system acquisition copies the files of a mobile file system, including private application data that logical methods miss. It requires sufficient access and available keys, and it still does not provide raw blocks, deleted data, or unallocated space.

A file system acquisition sits between logical and physical methods. It is more complete than a backup because it reaches private application directories. It is less complete than a physical image because it does not preserve raw storage. On modern devices, encryption is the main barrier. This note explains the access paths and limits. See [[Logical-Acquisition-Mobile]] and [[Physical-Acquisition-Mobile]] for the adjacent methods.

## Fundamentals

### Definition and Purpose

File system acquisition is the process of copying files from the device's file system with their paths and metadata. The result is a tree of files, often stored in an archive. It may include application databases, preference files, caches, and system configuration.

The purpose is to obtain a broad view of user and application data. It is used when a logical acquisition is too narrow and a physical acquisition is impossible or unnecessary.

### When to Use It

File system acquisition is useful when the following conditions hold.

- The device is unlocked or keys are otherwise available.
- The tool can obtain elevated file access on that device and OS version.
- The evidence needed is in private application directories.
- A working copy can be created without altering the original.

It is not appropriate when a method requires unlocking the bootloader or wiping user data on evidence.

### Key Terms

- Full file system extraction copies all readable files from user data areas.
- Elevated access means running with more privileges than a normal application.
- Agent is software that runs on the device and returns files.
- Archive is a container such as TAR or ZIP that holds the file set.
- Path preservation means keeping original directory names in the output.
- Metadata includes file times, ownership, and permissions where available.

### Comparison of Methods

| Method | Private app files | Deleted data | Raw blocks | Typical barrier |
|---|---|---|---|---|
| Logical | Limited | No | No | Interface coverage |
| File system | Yes if access and keys permit | No or rare | No | Privileges and encryption |
| Physical | Yes if decrypted | Sometimes | Yes | Hardware encryption |

## Technical Internals

### Access Paths on Android

On a userdebug or engineering build, the debug bridge daemon may offer elevated access. On a standard production build, it does not. A device that has been rooted by its owner can grant elevated access. An examiner must not root evidence. Rooting changes the device and may invalidate the acquisition.

Some tools use an agent that exploits a supported debug feature. The agent runs with elevated privileges and streams files to the workstation. The method must be validated on equivalent hardware. Installing an agent changes the device. That change is documented.

A file pull from a running device returns files as the operating system sees them. If the device is locked and file-based encryption is active, some directories may be unreadable. The examiner records which paths failed.

### Access Paths on iOS

iOS file system acquisition typically requires an unlocked device and a supported interface. Tools may use a paired relationship and a service that returns files. The device state determines which protected files are readable. After first unlock, more classes are available than before first unlock.

The extracted file set may contain application containers, system databases, and media. Paths are preserved. A backup is not a file system acquisition because it uses hashed names and filtering.

### Partition and Volume Scope

A file system acquisition may cover only the user data partition. System and vendor partitions may be omitted. The examiner records which partitions were included. A missing system partition means the report cannot say anything about installed system components.

On Android devices with dynamic partitions, a logical partition is a constructed view. The examiner records the metadata used to reconstruct it. On iOS, the sealed system volume and the data volume may be collected separately.

### Metadata Preservation

A good extraction preserves file paths, sizes, modification times, and permissions. Some tools also preserve access times and ownership. A tool that changes file times during collection reduces forensic value. Validation on a synthetic file set shows which fields survive.

The examiner hashes the output archive or folder. A manifest of individual file hashes is more useful because it supports later verification of each artifact.

### Encryption and Keys

Encryption determines success. A file system acquisition performed on an unlocked device can use the keys held in memory. A file system acquisition performed on a device that reboots may fail. The examiner records the lock state at the start and end.

If the storage is encrypted with a key not available to the operating system, the files cannot be read. A physical copy would not help. This is the central limit on modern devices.

## Forensic Analysis

### Observable Evidence

File system evidence includes private application databases, preference files, caches, logs, and media. These are more complete than a backup view.

A file in the extraction shows that the file was readable at collection time. It does not prove that the file was created then. A cache in the extraction shows that software stored it. It does not prove human viewing.

### Coverage Statements

A coverage statement lists the partitions, users, and application directories included. It also lists what was attempted but not collected. A missing directory may be excluded by encryption, permissions, or a tool limitation. The examiner does not guess which.

### Supported and Unsupported Conclusions

A private database in the extraction supports the conclusion that the file existed and was readable. It does not prove that the device held no other copies. A missing file does not prove it was never present.

### Reliability and Correlation

File paths and hashes are structural. Database content is application-controlled. A hash match with a backup is strong. A correlation with a cloud export is useful but separate.

## Practical Implementation

### Lab Environment

Use a personal test device with elevated access enabled. The following commands are for a disposable lab device only.

### Example: Pulling a Synthetic Application Directory

```bash
#!/usr/bin/env bash
# Disposable lab device only. Verify authorization before running.
set -euo pipefail

pkg="com.example.synthetic"
work="$HOME/mobile-lab/fs-acq/working"
mkdir -p "$work"

adb devices -l > "$work/device-list.txt"
adb shell "test -d /data/user/0/$pkg && echo present || echo absent" > "$work/app-presence.txt"
adb pull "/data/user/0/$pkg" "$work/app-data" || true

cat "$work/app-presence.txt"
```

Purpose: the script checks for and pulls a synthetic application directory. Syntax: `adb pull` copies a path. Privileges: elevated access is required on a normal device. Expected output: `present` or `absent`. Errors: a permission denied result is common without elevated access. Limitations: this does not capture deleted data or raw blocks. Never use on evidence.

Validation status: NOT_TESTED.

### Example: Creating a File Manifest

```python
import hashlib
from pathlib import Path

root = Path.home() / "mobile-lab" / "fs-acq" / "working"
target = Path.home() / "mobile-lab" / "fs-acq" / "derived" / "manifest.tsv"
target.parent.mkdir(parents=True, exist_ok=True)

rows = []
for path in sorted(root.rglob("*")):
    if path.is_file():
        digest = hashlib.sha256(path.read_bytes()).hexdigest()
        rows.append(f"{digest}\t{path.stat().st_size}\t{path.relative_to(root)}")

target.write_text("\n".join(rows) + "\n", encoding="utf-8")
print(f"Manifest entries: {len(rows)}")
```

Objective: the script creates a TSV manifest of hash, size, and path. Expected output is an entry count. Interpretation: the manifest supports integrity. Error handling: a permission error stops the run. Limitations: the script reads files fully into memory.

Validation status: NOT_TESTED.

## Advanced Topics and Limitations

### Agent-Based Collection

An agent can stream selected files without copying the whole file system. It reduces data volume and may respect encryption through the operating system. The examiner must validate the agent and document that it was installed.

### Validation

Validate the method on a device with known files. Confirm that private application directories are present, that paths are preserved, and that hashes match. Record failed paths. A method that silently skips directories is not reliable.

### Limits to State

- The method required elevated access that may change the device.
- Deleted data and unallocated space were not collected.
- Encryption and lock state limited which files were readable.
- Partition coverage may have been partial.
- The examples are synthetic and were not executed for this note.

## Advanced Depth and Practice

### Evolution of File System Acquisition

Early acquisition tools could not read a smartphone file system. They used vendor protocols to request specific fields. The first general method came from engineers who modified the device to run a custom recovery. That approach could copy user data but wiped the device when the bootloader was unlocked.

The introduction of debug builds changed practice. A userdebug build could offer elevated access without modifying user data. An examiner could pull files through a supported daemon. This remains a lab technique. Production devices do not normally offer it.

Modern tools use agents and supported services. An agent can return a file tree without a custom recovery. It must be installed and is therefore a state change. The examiner weighs that change against the evidence value.

Encryption remains the boundary. Even with elevated access, a locked device may expose only a subset of files. A file system extraction is not a way around encryption. It is a way to use the access that encryption allows.

### Access Paths in Detail

A userdebug or engineering build gives the debug daemon root privileges. A production build does not. A device rooted by its owner may grant elevated access through a superuser application. An examiner must not root evidence. Any method that requires rooting belongs in a lab.

Agent-based methods run software on the device. The software may use a debug feature or a vendor API. It streams files to the workstation. The agent changes the device, so the method and its impact are documented.

iOS file system methods require an unlocked device and a paired relationship. The service returns files through a controlled interface. A locked device in Before First Unlock state exposes only a few paths. A device that reboots during acquisition loses access.

### File Tree Preservation

A file system extraction should preserve paths, directory structure, and metadata. A TAR archive preserves paths and mode bits. A ZIP archive may not preserve all metadata. The examiner records the container format.

Path preservation matters for interpretation. A database in an application directory is identified by its path. A flattened copy loses that information. A tool that flattens paths reduces forensic value.

Metadata preservation includes modification times, access times, and permissions. A tool that rewrites timestamps during collection corrupts the timeline. Validation on a synthetic file set reveals which fields survive.

### Partition and Volume Coverage

A file system extraction may cover only the user data partition. System, vendor, and boot partitions may be omitted. The examiner records which volumes were included. A report cannot describe the installed system from a user data only extraction.

Android dynamic partitions require metadata to reconstruct a logical volume. A tool that extracts a logical partition must record the metadata version. Otherwise a second examiner cannot reproduce the same boundaries.

iOS uses APFS containers with a sealed system volume and a data volume. An extraction may include one or both. The sealed volume holds operating system components. The data volume holds user artifacts.

### Encryption and Availability

A file system extraction performed on an unlocked device can use keys held in memory. A locked device that was unlocked after boot exposes more than one that was not. A reboot destroys the advantage.

A failed path is as important as a successful one. A directory that returns a permission error tells the examiner which classes were unavailable. Record failed paths with their error messages.

### Validation and Reporting

Validate the method on a device with known files. Confirm that private application directories appear. Confirm that paths and hashes match. Record failed paths. A method that silently skips directories is unreliable.

A report should name the access path, the tool and version, the device state, the volumes included, and the coverage limits. Each artifact is cited with its source path and hash.

### What File System Acquisition Misses

A file set is not a storage image. It does not include unallocated space. It does not include deleted file remnants unless the application database still holds free pages. It does not include raw boot code or partition metadata unless those files were copied separately.

A case that requires deleted data needs a different method or a clear limitation statement. A file system extraction may contain a database with free pages. Those pages are inside a live file, so they can be analysed. Unallocated space outside files is not present.

Cloud records are also outside a file set. A message that was deleted locally may survive in a service. The examiner uses a cloud export as a separate source.

### Agent Installation Impact

An agent occupies storage and runs a process. It may create logs. It may change a service state. These changes are small but real. The examiner records that an agent was installed and, where possible, the files it created.

On evidence, an agent should be used only when the method is validated and authorized. On a lab device, the impact can be measured by comparing before and after inventories. That measurement becomes the validation record.

### Working Copy Discipline

The output of a file system extraction is a collection of files. It should be treated as a forensic image for analysis purposes. All queries and parsers run against a working copy. The original extraction folder is hashed and preserved.

A tool that writes to its input must not be pointed at the original extraction. SQLite tools may checkpoint a WAL file. Image parsers may create cache files. Keep derived output in a separate directory.

### Common Student Errors

The first error is assuming that root access is available on every device. It is not. The second error is treating a file tree as a bit-for-bit image. It is not. The third error is ignoring failed paths. A permission error is evidence about availability, not a nuisance to suppress.

A fourth error is using a tool validated on an emulator on a physical device. Emulator builds often offer elevated access that production devices do not. The validation must use equivalent hardware.

### Documentation Template

A careful record reads as follows. "Method: agent based file system extraction. Access path: documented debug feature on a test build. Device state: unlocked at collection, time since boot recorded. Volumes included: user data only. Tool and version: recorded. Failed paths: listed in appendix. Output hashed before analysis. Coverage limit: raw storage, unallocated space, and system partitions not collected." This is repeatable.

### Multi-User and Work Profile Coverage

Android supports multiple users and work profiles. Each has application data under a different user identifier. A file system extraction that lists only user zero misses a work profile. The examiner enumerates users before collection and records each identifier.

A work profile may have its own encryption keys and policy settings. Device management may control it. A remote wipe policy may apply. The examiner records the management state.

iOS uses managed containers rather than Android-style user identifiers. A managed application may store data in a separate container. A list of installed applications should include managed ones.

### Application Data Depth

A file system extraction reaches private application directories. These include databases, preferences, caches, and files. The examiner uses the application identifier to map a directory to an application. A database schema identifies the artifact type.

A cache directory is often excluded from backups. A file system extraction includes it when access permits. Cache evidence supports a narrow conclusion about processing, not human viewing.

### Comparison with Cloud Evidence

A file system extraction is a local view at collection time. A cloud export is a service view over a longer period. A message present only in the cloud may have been deleted locally. A file present only locally may not have synced. The examiner compares hashes and records both sources.

### Scope Note

This note covers file system acquisition. Logical methods are in [[Logical-Acquisition-Mobile]]. Physical methods are in [[Physical-Acquisition-Mobile]]. Partition structures are in [[Android-Partitions]] and [[Mobile-File-Systems]]. Use those notes for detail.

### Final Review

Ask five questions of every file system extraction. What access path was used? What volumes were included? What was the device state? Which paths failed? What method was used to preserve metadata? A report without those answers is incomplete.

### Timing and Change During Collection

A file system extraction takes time. Files may change while it runs. A messaging database may receive a new row. A cache may be evicted. The examiner records the start and end times of the collection.

A device that stays connected may sync during collection. Network isolation limits this. The choice and its effect are recorded. A file extracted during a sync may be inconsistent. A database with a WAL file may need both files copied together.

### File Metadata Verification

After collection, compare the file count and total size with the device report if one exists. A large difference indicates a coverage problem. A small difference may reflect volatile files that were excluded by design.

Verify the hash of each extracted file against any manifest produced by the tool. A mismatch may indicate a transfer error. Record it and reacquire if possible. A matching hash supports integrity, not completeness.

### Closing Reflection

A file system extraction is a broad but bounded view. It reaches private application data that backups exclude. It does not reach raw storage. It depends on access and keys. The examiner states all three facts in the report.

### Practical Path Examples

On Android, a package directory may appear under `/data/user/0/<package>/`. Inside it, `databases` holds SQLite files, `shared_prefs` holds XML preferences, and `cache` holds temporary data. A second user has data under `/data/user/10/`. A work profile has another identifier.

On iOS, an application container uses a random directory name. The mapping to a bundle identifier comes from a system manifest. Inside the container, `Documents`, `Library/Preferences`, and `Library/Caches` hold different artifact classes. A backup may include the first two and omit the third.

These paths are examples, not guarantees. Vendor layouts and OS versions change. The examiner records the paths actually observed.

### Validation Exercise Detail

Create a test device with a synthetic application database, a preference file, and a cache file. Run the extraction. Confirm that all three appear with their original paths. Confirm that hashes match the source files. Record the tool version and the failed paths. Repeat after an OS update to detect schema changes.

### Final Review Questions

Which access path was used? Which volumes were included? What was the device state? Which paths failed? How was metadata preserved? A file system extraction without those answers is a pile of files.

### Closing Reflection

A file tree is not a storage image. It reaches private application data that backups exclude. It does not reach raw blocks. It depends on access and keys. State all three facts.

### Additional Practice Note

A failed path is useful evidence. A permission denied result on an application directory tells the reader that the interface could not reach it. A tool that silently skips such paths hides a coverage limit. Record each failure with its path and error message.

## Case Study: A Partial File Tree

An examiner performs a file system extraction on an unlocked synthetic device. The output contains user zero application directories. It does not contain a work profile that the device reports as enrolled. Several paths under user ten return permission errors.

The observations are the user list from the device, the directory tree in the output, and the failed paths. The interpretation is that the extraction covered only one profile. The assumption that the work profile had no data is not supported.

The examiner checks the tool documentation and finds that the access path does not enumerate additional users. A second method is used on a lab device to confirm. The report states that the work profile was not collected and that no conclusion is drawn about its content.

A second finding concerns a database with a write-ahead log. The log was collected with the database. The examiner queries a duplicate and records whether a checkpoint occurred. The original extraction hash remains unchanged.

This case shows that a broad method can still have narrow gaps. Coverage is discovered by comparing what the device reports with what the tool returned.

### Review Questions

Which access paths can reach private application data? Why must an examiner not root evidence? What metadata should a file tree preserve? How do dynamic partitions affect coverage? Why is a failed path useful evidence? Answering these questions confirms the method.

A student who can answer them will compare the device's reported users and volumes with the extraction output. That comparison is how coverage gaps are found.

### Final Note on Parsing

A parsed report is not the extraction. The extraction is the collection. The report is derived output produced by a tool with a version and possible defects. Keep both. Cite the extraction path for every finding and keep the report as a separate derived file.

### Final Note on Storage

A file system extraction can be large. Store it on verified media with a hash manifest. A working copy for analysis is separate. A derived report is separate again. The three categories must never be treated as interchangeable.

### Closing Note on Coverage

The output is what the method returned. It is not what the device held. Compare it with the device's own user and volume lists. Any difference is a coverage statement. A coverage statement is not a limitation to hide. It is the context that makes a negative finding correct.

### Closing Note on Preservation

The original device remains evidence after the extraction. Do not clean it, reset it, or return it to service until the case allows. The extraction is a copy. A second examiner may need a second copy. Preserving that option is part of the work.

### Final Note on Review

Before releasing a report, compare the extraction directory tree with the device report again. Confirm that the users, volumes, and applications of interest are present. A discovery made during review is a finding about coverage, not a detail to omit.

### Final Note on Scope Statements

A scope statement is not a footnote. It is part of the finding. Place it where a reader will see it before interpreting a missing artifact. A report that hides scope in an appendix invites the wrong conclusion.

### Final Note

Record the tool log with the extraction. A reader needs to know what ran and when.

## Summary

File system acquisition provides a broad view of files, including private application data. It requires access and keys, preserves paths and metadata, and excludes raw storage. An examiner records the access path, lock state, and coverage before interpreting the result.

## References

- [Android Debug Bridge documentation](https://developer.android.com/studio/command-line/adb) — Google. Accessed 2026-11-27.
- [Android Developers: Data and file storage overview](https://developer.android.com/training/data-storage) — Google. Accessed 2026-11-27.
- [Apple Platform Security](https://support.apple.com/guide/security/welcome/web) — Apple. August 2026 edition. Accessed 2026-11-27.
- [NIST SP 800-101 Rev. 1, Guidelines on Mobile Device Forensics](https://csrc.nist.gov/pubs/sp/800/101/r1/final) — NIST. May 2014. Accessed 2026-11-27.
- [ALEAPP: Android Logs Events And Protobuf Parser](https://github.com/abrignoni/ALEAPP) — Abrignoni and contributors. Accessed 2026-11-27.
- [iLEAPP: iOS Logs, Events, And Plist Parser](https://github.com/abrignoni/iLEAPP) — Abrignoni and contributors. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
