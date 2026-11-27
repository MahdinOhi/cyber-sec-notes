---
title: Time Machine Artifacts
aliases:
  - macOS Time Machine Forensics
  - APFS Snapshots and Backups
  - Local Snapshots
tags:
  - digital-forensics
  - file-system-analysis
  - macos
  - apfs
type: architecture
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: APFS and macOS Artifacts
difficulty: advanced
---

# Time Machine Artifacts

> [!info]+ Key idea
>
> Time Machine keeps historical copies of macOS data in dated backups and in APFS snapshots on the source volume. These artefacts can restore earlier file versions and deleted data. Their timestamps record backup events, not user actions, and their structure changed between HFS+ and APFS backups.

> [!warning]+ Evidence integrity rule
>
> Image the backup disk before using any Time Machine command. Some `tmutil` actions create or delete snapshots, so read-only mounting is preferred. Record hashes, volume identifiers, and the macOS version. See [[APFS-Copy-on-Write-and-Snapshots]] and [[APFS-Checkpoints]].

---

## 1. Fundamentals: backups and snapshots

### 1.1 What Time Machine does

Time Machine is the built-in backup feature of macOS. It copies user files, application data, and system configuration to a backup destination. The destination can be an external disk, a network volume, or a disk image. Since macOS 10.5, Time Machine has kept a series of dated backup sets. Since later versions, it also keeps local snapshots on APFS volumes when the backup disk is not attached.

A backup set is not a full copy every time. Unchanged files are shared with earlier sets. Changed files are written as new copies. The result is a chain of states where each dated entry shows the file system as it appeared at that backup point. This makes Time Machine useful when a file was modified or deleted: an earlier backup may still hold the previous version.

An APFS snapshot is a read-only point-in-time view of a volume. It captures the state at creation without duplicating data. Snapshots rely on copy-on-write, which means new writes go to new blocks and the snapshot keeps references to the old blocks. Time Machine uses snapshots both for local backups and, in newer macOS versions, for backups stored on the destination disk.

### 1.2 Two kinds of evidence

An examiner should keep two categories separate.

- Local snapshots live on the source Mac's APFS volume. They are named by Time Machine and can exist even when no backup disk is connected.
- Backup sets live on the destination volume. They are dated directories or APFS snapshots depending on the macOS version and destination format.

Both can contain the same file, but they are different artefacts with different creation mechanisms. A file in a local snapshot may reflect a state that was never copied to the external backup. A file in a backup set may be old because the backup disk was disconnected.

### 1.3 A simple example

A user deletes a document on Monday. The Mac creates a local snapshot on Sunday before the deletion and a Time Machine backup on Saturday. The examiner images the Mac and the backup disk. The Sunday snapshot may still contain the file. The Saturday backup certainly contains it. The examiner reports that the file existed in two historical states. The examiner does not claim that the user deleted it on Monday; that requires separate evidence.

### 1.4 Terminology

| Term | Meaning |
|---|---|
| Backup set | One dated state in a Time Machine backup |
| Local snapshot | Read-only APFS snapshot created on the source volume |
| Snapshot chain | Ordered set of snapshots that share unchanged data |
| Backup destination | Disk or network volume that stores backups |
| Copy-on-write | Write method that preserves old blocks for snapshots |
| Hard link | Extra directory entry pointing to the same data |
| Symlink | File that contains a path to another object |
| Extended attribute | Name-value metadata attached to a file |

---

## 2. Technical internals

### 2.1 APFS snapshot mechanics

APFS uses copy-on-write. When a file block is modified, APFS writes the new version to a free block and updates the file's extent record. The old block can remain as long as a snapshot references it. A snapshot records the state of the file system metadata at a point in time. It is read-only by design.

Snapshots are listed by `diskutil apfs listSnapshots` or by `tmutil listlocalsnapshots`. Time Machine local snapshots use names that begin with `com.apple.TimeMachine.` followed by a date and time. The exact string format depends on the macOS version, so the examiner should copy names from tool output rather than construct them.

A snapshot can be mounted read-only at a chosen path. This is the safest way to examine its contents. The mount exposes the file system as it existed at snapshot time, including files that were later deleted. Because the mount is read-only, it cannot change the underlying volume.

Snapshots are not permanent. macOS deletes old local snapshots under disk pressure. An examiner must acquire them early. This follows the order of volatility described in [[Order-of-Volatility]].

### 2.2 Time Machine backup structure

The on-disk structure changed across macOS releases.

On older HFS+ backups, the destination contained a top-level folder named `Backups.backupdb`. Inside it was a folder named for the computer, then dated folders with names such as `2026-11-27-143000`. Inside each dated folder were the backed-up volumes. A symlink named `latest` pointed to the most recent dated folder. Unchanged files were represented as hard links to earlier copies, so the same inode appeared under several dated folders.

On newer APFS backups, the destination holds an APFS container with backup volumes. Dated states are represented by snapshots and by a directory tree that uses hard links and symlinks for sharing. Apple changed details between macOS versions, so an examiner must list the volume and read the actual structure. Treat any remembered path as a hint, not a fact.

The diagram shows how a current state and historical states share unchanged data. New or changed blocks are written once and referenced by later snapshots.

```mermaid
flowchart TD
  A["Initial backup writes all blocks"] --> B["Snapshot one references block set A"]
  B --> C["File changes on source"]
  C --> D["Next backup writes new blocks"]
  D --> E["Snapshot two references old blocks plus new blocks"]
  E --> F["Deleted file remains in old snapshots"]
  F --> G["Examiner mounts snapshots read-only"]
```

The sharing of blocks explains why a backup disk can hold many dated states without using enormous space. It also explains why deleting a "latest" directory does not necessarily remove older data.

### 2.3 Backup metadata

Time Machine stores metadata that describes the backup chain and file history. Useful sources include the following.

- Dated directory or snapshot names, which encode backup creation times.
- Extended attributes on backed-up files, which may carry backup-related metadata.
- Hidden metadata files inside backup folders, which record volume and backup information.
- The macOS `backupd` process logs, which record backup start, end, and errors.
- Spotlight metadata on the source volume, which may contain additional file history.

Use `xattr -l` to list extended attributes and `mdls` to read Spotlight metadata. Record the raw output before interpreting it. A metadata value that looks like a timestamp must be identified and converted with the correct timezone.

### 2.4 Recovery mechanisms

Time Machine supports several recovery paths. Finder's Enter Time Machine interface restores files through a graphical timeline. The `tmutil restore` command restores a path from a specified backup. Migration Assistant can move a whole system from a backup to a new Mac. A Mac can start from a Time Machine backup by choosing it at boot, subject to startup security settings.

For forensic work, restoration is usually the wrong first step. Restoring writes into a destination and can overwrite current data. Mounting a backup snapshot read-only preserves both the backup and the current state. If restoration is necessary for validation, restore into a disposable lab volume and hash the result.

---

## 3. Forensic analysis: value and limits

### 3.1 Observation

An examiner lists local snapshots on an APFS volume and records three entries named `com.apple.TimeMachine.2026-11-27-090000`, `com.apple.TimeMachine.2026-11-27-120000`, and `com.apple.TimeMachine.2026-11-27-150000`. The examiner mounts the first snapshot read-only and finds a file that is absent from the current volume. These are observations about snapshot names and file presence.

### 3.2 Interpretation

The supported interpretation is that the file existed at the time represented by the first snapshot and is absent in the current view. Because snapshot names encode creation times, the file existed before the second and third snapshot points. The examiner cannot conclude when the file was created, who deleted it, or whether it was deleted deliberately.

### 3.3 Alternative explanations

- The file may have been moved rather than deleted.
- A later snapshot may have been pruned, so the true deletion point is unknown.
- The file may have been excluded from backup by a rule, so its absence from a backup does not prove its absence from the source.
- The backup disk may have been disconnected, so no backup captures the relevant period.
- The source Mac's clock may have been wrong, shifting every snapshot name.

### 3.4 Unsupported conclusions

- A snapshot timestamp does not prove when a person acted. It records when the snapshot was created.
- A file in an old backup does not prove that the user still had it at the time of interest.
- A missing file in a backup does not prove it never existed.
- The presence of an encrypted backup does not reveal its contents without lawful access to the key.

### 3.5 Forensic value

Time Machine artefacts help answer several questions.

- Recovering earlier versions of documents, databases, and configuration files.
- Recovering files deleted from the current volume.
- Establishing that a file existed before a given backup point.
- Finding application data that was later removed.
- Correlating backup cadence with system changes.

The value is highest when the backup disk was connected regularly and snapshots were not pruned. It is lowest when the Mac was used away from the backup destination.

### 3.6 Reliability and correlation

Snapshot names reflect the system clock. Record the clock setting and timezone from the image where possible. Correlate snapshot times with `backupd` log entries and file timestamps. See [[File-Timestamps]] and [[Timeline-Reconstruction]]. If the sources disagree, list each source with its own timestamp and state the disagreement.

Hard links in older backups mean that many dated paths point to the same data. A file appearing in several backup sets may be one physical copy. Do not multiply evidence by counting linked paths. Resolve inodes and record unique data objects.

---

## 4. Practical implementation: read-only examination

All commands and code are labelled `NOT_TESTED`. Output shown is illustrative. Run them on working copies in an authorised laboratory. Mounting a snapshot is read-only, but imaging the source first is still required.

### 4.1 List local snapshots

```bash
tmutil listlocalsnapshots /
diskutil apfs listSnapshots /dev/disk1s1
```

Purpose. The first command lists Time Machine local snapshots for the root volume. The second lists all APFS snapshots on a specified device. The device name is illustrative and must be read from `diskutil list`.

Expected output (illustrative). `tmutil` prints lines beginning with `com.apple.TimeMachine.`. `diskutil` prints a table with snapshot names, UUIDs, and creation dates. Record both outputs verbatim.

Errors. A "permission denied" error means the command needs elevated privileges. An empty list means no snapshots remain, which may be due to automatic pruning.

### 4.2 Mount a snapshot read-only

```bash
sudo mkdir -p /mnt/forensic-snapshot
sudo mount_apfs -s com.apple.TimeMachine.2026-11-27-090000 /dev/disk1s1 /mnt/forensic-snapshot
```

Purpose. `mount_apfs -s` mounts a named snapshot. The mount is read-only by design. The example name and device are illustrative; copy them from the listing.

Expected output is normally silent on success. `mount` alone can confirm the mount and will show `read-only`. A common error is a mismatched snapshot name or device. Cleanup requires `sudo umount /mnt/forensic-snapshot`.

Forensic relevance. The mounted path exposes files as they existed at snapshot time. Hash every extracted file into a working directory. Do not copy extracted files into the evidence store.

### 4.3 List backups on the destination

```bash
tmutil listbackups
tmutil latestbackup
tmutil compare /path/to/backup /path/to/other/backup
```

Purpose. `listbackups` shows dated backups on the current destination. `latestbackup` prints the most recent path. `compare` shows differences between two backup paths.

Expected output (illustrative). `listbackups` prints paths ending with a date-style directory name. `compare` prints added, removed, and changed files. These outputs are illustrative.

Limitation. These commands use the system's current Time Machine destination settings. On an evidence Mac, the settings may have changed. Read the destination volume directly when possible.

### 4.4 Read backup and spotlight metadata

```bash
xattr -l /mnt/forensic-snapshot/Users/alice/Documents/report.docx
mdls /mnt/forensic-snapshot/Users/alice/Documents/report.docx
log show --last 7d --predicate 'process == "backupd"' --style compact | head -n 50
```

Purpose. `xattr -l` lists extended attributes with values. `mdls` prints Spotlight metadata. `log show` reads the unified log; the predicate filters for the backup daemon. The `--last` window is illustrative and should match the case period.

Expected output (illustrative). `xattr` prints attribute names and short values. `mdls` prints keys such as `kMDItemFSCreationDate` and `kMDItemContentModificationDate`. The log prints timestamped lines with backup events.

Errors. `mdls` may return no metadata on a read-only snapshot because Spotlight indexing is disabled there. A missing `backupd` log means the window was wrong or logs were rotated.

### 4.5 Python: summarise snapshot names

Objective: extract date strings from snapshot names and sort them.

Dependencies: Python 3.8 or newer, standard library only.

Code labelled `NOT_TESTED`:

```python
import re
from pathlib import Path

names = [
    "com.apple.TimeMachine.2026-11-27-090000",
    "com.apple.TimeMachine.2026-11-27-120000",
    "com.apple.TimeMachine.2026-11-27-150000",
]

pattern = re.compile(r"^com\.apple\.TimeMachine\.(\d{4}-\d{2}-\d{2}-\d{6})$")
parsed = []
for name in names:
    match = pattern.match(name)
    if match:
        parsed.append((match.group(1), name))

for date_text, name in sorted(parsed):
    print(date_text, name)
```

Explanation. The regular expression anchors the expected name pattern and captures the date part. `sorted` orders the results as text, which works for the `YYYY-MM-DD-HHMMSS` form. A name that does not match is skipped, so an unfamiliar snapshot naming scheme will not appear.

Expected output (illustrative): three lines in ascending order. The names are illustrative and not captured from a real system.

Errors and limits. Snapshot names changed across macOS versions; a different pattern produces no results. The script does not convert to UTC and does not prove anything about user activity.

Evidence-integrity implication. The script uses only supplied strings. Its output is analytical output.

---

## 5. Advanced: automation, encryption, and scale

### 5.1 Automating snapshot acquisition

A case may involve many volumes and many snapshots. A script can call `diskutil apfs listSnapshots` for each volume, parse the names, and mount each snapshot in turn to a separate read-only path. Record the mount path, snapshot name, volume UUID, and hash of any extracted file. Keep the order of mounting in the notes. Never create a new snapshot with `tmutil localsnapshot` on evidence.

### 5.2 Building a version timeline

For each file of interest, list the versions found in each snapshot and backup set. Record the hash of every version. Sort by snapshot creation time, but label the time as a backup event. Add file modification times from each version as a separate column. The result shows a version history without claiming that a person performed each change.

### 5.3 Cross-source correlation

Correlate backup versions with other artefacts. A version that first appears after a known application installation may be related to that installation. A file removed from the current volume but present in a snapshot can be compared with event logs and the USN-style file system journal available on macOS. State each correlation as a hypothesis until supported by two independent sources.

### 5.4 Encrypted backups

Time Machine can encrypt backups with a password. APFS backup volumes can also be encrypted. Without the password or recovery key, the volumes appear as ciphertext and no file-level analysis is possible. Obtain the key lawfully and document its source. Decrypt to a derived working copy and hash that copy. FileVault on the source volume is a separate layer; source encryption does not imply backup encryption and vice versa.

### 5.5 Cloud and network destinations

Time Machine can back up to a network volume or, in newer macOS versions, to cloud-backed destinations. The examiner may need provider records rather than a local disk. Provider data is a different artefact class with its own retention and legal process. Do not treat provider metadata as identical to a local Time Machine backup.

### 5.6 Anti-forensic indicators

- Local snapshots pruned shortly before acquisition.
- Backup disk disconnected for a period of interest.
- Backup exclusion rules covering a specific folder.
- Restoration from an older backup overwriting current data.
- Clock changes that shift snapshot names.
- Encryption enabled without the key being available.

Each indicator needs corroboration. Pruning can be automatic, and exclusions can be ordinary configuration.

### 5.7 Limitations

- Snapshot names reflect local time and the system clock.
- Local snapshots are automatically deleted under disk pressure.
- Backup sets may be incomplete or missing.
- Symlinks in the backup tree can point to a `latest` path and mislead path analysis.
- Hard links mean multiple paths may share one data object.
- Older HFS+ backups and newer APFS backups have different layouts.
- Encrypted backups cannot be searched without a key.
- A backup event is not a user action.

### 5.8 Research status

Apple documents Time Machine and APFS concepts in support articles and the Apple File System Reference. The exact directory layout of Time Machine backups changed between HFS+ and APFS, and between macOS releases. Verify the structure on the evidence image. Check current `tmutil`, `diskutil`, and `mount_apfs` manual pages before relying on a flag, because command options change between macOS versions.

---

## References

- [Apple Support: Time Machine user guide](https://support.apple.com/guide/mac-help/time-machine-mh10182/mac) — Apple Inc. Accessed 2026-11-27.
- [Apple Support: Time Machine local snapshots](https://support.apple.com/en-us/102518) — Apple Inc. Accessed 2026-11-27.
- [Apple File System Reference](https://developer.apple.com/documentation/apfs) — Apple Inc. Accessed 2026-11-27.
- [tmutil manual page](https://ss64.com/osx/tmutil.html) — SS64 macOS reference. Accessed 2026-11-27.
- [diskutil manual page](https://ss64.com/osx/diskutil.html) — SS64 macOS reference. Accessed 2026-11-27.
- [Apple Developer: About APFS snapshots](https://developer.apple.com/documentation/apfs/apfs_snapshot) — Apple Inc. Accessed 2026-11-27.
- [Apple Platform Security: FileVault and backup encryption](https://support.apple.com/guide/security/filevault-overview-sec7c81d5570/web) — Apple Inc. Accessed 2026-11-27.
- [NIST SP 800-86: Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Historical guidance. Accessed 2026-11-27.
