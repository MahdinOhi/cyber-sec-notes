---
title: Timestamp Analysis Lab
aliases:
  - File Timestamp Interpretation Lab
tags:
  - digital-forensics
  - file-system-analysis
  - timestamps
  - lab
type: lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: File System Analysis Labs
difficulty: intermediate
---

# Timestamp Analysis Lab

> [!info]+ Key idea
>
> In this lab you compare NTFS and ext4 timestamps, convert FILETIME values to UTC, and test how timestamps change under ordinary operations. You will learn to report times as file system records, not as proof of human action.

---

## Lab Title

Comparative NTFS and ext4 Timestamp Interpretation


## Objective

The objective of this lab is to practice timestamp analysis on a prepared evidence set. The learner applies the documented procedure, records each step, and explains what the result supports. Completion requires the expected evidence artifacts and a written statement of limitations.

## Difficulty

Intermediate. You need basic shell skills and the ability to read a Python script. You should have completed the NTFS Metadata Lab and the ext4 Metadata Lab.

## Estimated Completion Time

Three to four hours. Add time for timezone configuration and for a second conversion tool.

## Learning Objectives

After completing this lab you can:

1. Create synthetic files with known timestamps on an ext4 image.
2. Create synthetic files on an NTFS image and extract eight timestamps.
3. Convert Windows FILETIME values to UTC with a documented formula.
4. Convert Unix epoch seconds to UTC and explain the difference.
5. Show that timestamps change under ordinary file operations.
6. Explain why access time is unreliable on many systems.
7. Estimate clock drift from an independent time source.
8. Write a finding that states observation, interpretation, and assumption separately.


## Prerequisites

Understanding of files, directories and metadata. Read `[[File-System-Fundamentals]]` before starting.

## Background Scenario

A training organization asks you to examine two synthetic images. One uses ext4 and one uses NTFS. The exercise asks you to report the timestamps of selected files, convert them to UTC, and explain what the values do and do not support. The organization also asks you to demonstrate, on synthetic files only, that timestamps can be changed by ordinary commands.

No real personal data is involved. You must not use these techniques on original evidence.

## Evidence Description

The evidence consists of two small raw images. The ext4 image contains files created with `touch -d` using fixed times. The NTFS image contains files created with `printf`. Each image has one modified file and one deleted file.

The ext4 inode stores access, change, modification, deletion, and creation times. The NTFS record stores four timestamps in `$STANDARD_INFORMATION` and four in `$FILE_NAME`. The two sets change under different operations.

Both images are synthetic teaching artifacts. They do not represent a real investigation.

## Evidence Identifiers

| Field | Example value |
|---|---|
| Case identifier | CASE-FSA-2026-005 |
| Evidence identifier ext4 | EV-FSA-2026-005-EXT4TS |
| Evidence identifier NTFS | EV-FSA-2026-005-NTFSTS |
| Original location | `/cases/CASE-FSA-2026-005/original/` |
| Working copy location | `/cases/CASE-FSA-2026-005/working/` |
| Output location | `/cases/CASE-FSA-2026-005/output/` |
| Collector | Learner name or pseudonym |
| Collection date and time | Record local time and UTC |
| Timezone of lab system | Record offset from UTC |
| Acquisition method | Locally generated synthetic images |
| Hash algorithm | SHA-256 |
| Hash values | Record both images after creation |
| Verification status | Record after verification |

## Authorization and Scope

Use only a disposable virtual machine and synthetic files. Do not change timestamps on evidence, on shared files, or on any system file. The `touch -d` command in this lab is used only on files you create inside the lab directory. Its purpose is to demonstrate mutability, not to conceal anything.

The scope is timestamp interpretation. You are not asked to attribute actions to people, to analyze memory, or to reconstruct a full case timeline.

## Required Software

1. Linux virtual machine with `e2fsprogs`, `ntfs-3g`, and The Sleuth Kit.
2. `touch`, `stat`, `date`, and `sha256sum`.
3. Python 3.9 or newer.
4. A text editor.
5. A configured timezone on the lab system. Record it with `timedatectl` or `date`.

## Tool Versions

| Tool | Command to check | Example output | Your recorded version |
|---|---|---|---|
| Linux kernel | `uname -r` | 6.1.0 | Record |
| `touch` | `touch --version` | 9.1 | Record |
| `stat` | `stat --version` | 9.1 | Record |
| `istat` | `istat -V` | 4.12.0 | Record |
| `debugfs` | `debugfs -V` | 1.47.0 | Record |
| Python | `python3 --version` | 3.11.2 | Record |

## Lab Architecture

```mermaid
flowchart TD
  A["Create synthetic files with fixed times"] --> B["Build ext4 and NTFS images"]
  B --> C["Hash originals"]
  C --> D["Verified working copies"]
  D --> E["Read ext4 inode times"]
  D --> F["Read NTFS SI and FN times"]
  E --> G["Convert to UTC"]
  F --> G
  G --> H["Compare tools and fields"]
  H --> I["Write interpretation table"]
```

The diagram shows two image types feeding a common conversion and comparison stage. Every conclusion is tied to a recorded source.

## Dataset Source

The datasets are synthetic images and files created locally in this lab. Times are set with `touch -d` on files inside the lab directory. No third-party dataset or real personal data is used.

Public training images are available from NIST CFReDS and Digital Corpora. Verify licensing before use. Do not substitute them for the synthetic images in this exercise.

## Dataset Licensing Information

The images and files are original synthetic data generated by the learner. No external personal data or copyrighted content is included. The learner controls their use. Tool licenses are separate. Verify current terms on official project pages.

## Setup Instructions

1. Record case identifiers, timezones, and tool versions.
2. Create case directories and a command log.
3. Build an ext4 image and create files with fixed timestamps.
4. Build an NTFS image and create files with short text content.
5. Modify one file and delete one file in each image.
6. Unmount both images and hash them.
7. Create working copies and verify hashes.
8. Read timestamps from both images with at least two tools.
9. Convert raw values to UTC with Python.
10. Write the interpretation table.

Validation status for all code is `NOT_TESTED`. Output shown is illustrative and not captured.


## Safety Requirements

Use the isolated lab network and the supplied synthetic evidence. Do not connect the lab to a production network. Do not run commands on the host or on a device that contains private data. Keep the original evidence read-only and analyze only the verified working copy. Replace placeholder paths, hashes and versions with values observed in your lab. Mount evidence images read-only with `norecovery` where the tool supports it.

## Evidence Preservation Instructions

After unmounting, treat both images as evidence. Never mount them read-write and never change timestamps in the original directory. The `touch -d` demonstration must happen only on synthetic files during setup and only inside the lab mount. Copy the images to the working directory before analysis.

Record the timezone of the lab system. A filename that shows local time and a tool that shows UTC can appear to disagree by exactly the timezone offset.

## Step-by-Step Procedure

1. Record identifiers and timezones.
2. Create the ext4 image with fixed file times.
3. Create the NTFS image with short text files.
4. Create a modified file and a deleted file in each image.
5. Unmount, hash, and copy both images.
6. Use `debugfs` and `istat` to read ext4 times.
7. Use `istat` to read NTFS SI and FN times.
8. Convert FILETIME values with Python.
9. Convert Unix epoch seconds with Python.
10. Compare values across tools and explain differences.
11. Write a finding with observation, interpretation, and assumption columns.

## Commands and Code

Create the ext4 image with fixed times.

```bash
mkdir -p /cases/CASE-FSA-2026-005/{original,working,output}
cd /cases/CASE-FSA-2026-005/original
dd if=/dev/zero of=ts_ext4.img bs=1M count=64 status=none
mkfs.ext4 -q -b 4096 -I 256 ts_ext4.img
mkdir -p /mnt/ts_ext4
mount -o loop ts_ext4.img /mnt/ts_ext4
printf 'fixed time file\n' > /mnt/ts_ext4/fixed.txt
touch -d '2026-01-15 10:00:00 UTC' /mnt/ts_ext4/fixed.txt
printf 'modified file\n' > /mnt/ts_ext4/modified.txt
printf 'removed file\n' > /mnt/ts_ext4/removed.txt
rm /mnt/ts_ext4/removed.txt
umount /mnt/ts_ext4
```

Purpose: `touch -d` sets the access and modification times of a synthetic lab file to a fixed value. This demonstrates that timestamps are mutable. It is used only on lab data.

Privileges: root or `sudo` for mount operations. Expected output is silent. Errors include an invalid date format and insufficient privileges.

Create the NTFS image.

```bash
cd /cases/CASE-FSA-2026-005/original
dd if=/dev/zero of=ts_ntfs.img bs=1M count=64 status=none
mkfs.ntfs -f ts_ntfs.img
mkdir -p /mnt/ts_ntfs
mount -o loop ts_ntfs.img /mnt/ts_ntfs
printf 'ntfs fixed content\n' > /mnt/ts_ntfs/fixed.txt
printf 'ntfs modified content\n' > /mnt/ts_ntfs/modified.txt
printf 'ntfs removed content\n' > /mnt/ts_ntfs/removed.txt
rm /mnt/ts_ntfs/removed.txt
umount /mnt/ts_ntfs
```

Purpose: create an NTFS image with a deleted file. Expected output is silent.

Preserve and read times.

```bash
cd /cases/CASE-FSA-2026-005/original
sha256sum ts_ext4.img ts_ntfs.img | tee /cases/CASE-FSA-2026-005/output/original.sha256
cp ts_ext4.img /cases/CASE-FSA-2026-005/working/
cp ts_ntfs.img /cases/CASE-FSA-2026-005/working/

debugfs -r -R 'stat <12>' /cases/CASE-FSA-2026-005/working/ts_ext4.img > /cases/CASE-FSA-2026-005/output/ext4_inode.txt
istat /cases/CASE-FSA-2026-005/working/ts_ext4.img 12 > /cases/CASE-FSA-2026-005/output/ext4_istat.txt
istat /cases/CASE-FSA-2026-005/working/ts_ntfs.img 16 > /cases/CASE-FSA-2026-005/output/ntfs_istat.txt
```

Purpose: hash, copy, and read timestamps. Replace inode and record numbers with values found by `fls`.

Convert raw values with Python.

```python
# Objective: convert FILETIME ticks and Unix seconds to UTC
# Dependencies: Python 3.9 or newer, standard library only
# Validation status: NOT_TESTED
from datetime import datetime, timezone

EPOCH_DIFFERENCE = 11644473600

def filetime_to_utc(raw):
    ticks = int.from_bytes(raw, "little") if isinstance(raw, bytes) else raw
    seconds = ticks // 10_000_000 - EPOCH_DIFFERENCE
    return datetime.fromtimestamp(seconds, tz=timezone.utc)

def unix_to_utc(seconds):
    return datetime.fromtimestamp(int(seconds), tz=timezone.utc)

sample_filetime = bytes.fromhex("00 80 1B 2C 9E 1D D8 01")
sample_unix = 1768459200

print("FILETIME:", filetime_to_utc(sample_filetime).isoformat())
print("Unix:", unix_to_utc(sample_unix).isoformat())
```

The first function divides ticks by ten million and subtracts the seconds between 1601 and 1970. The second converts Unix epoch seconds. Interpretation: compare with tool output. If the difference equals your timezone offset, the tool displayed local time.

Error handling is minimal. A production script should reject impossible dates. Evidence integrity: the code performs arithmetic only. Limitation: sample values are illustrative and not captured.

## Expected Output

The following values are illustrative and were not captured from a real run.

```text
FILETIME: 2026-01-15T10:00:00+00:00
Unix: 2026-01-15T10:00:00+00:00
```

`debugfs stat` output shows four times and, with 256-byte inodes, a creation time. `istat` on the NTFS image shows `SI` times and `FN` times separately. The values may differ by seconds or by hours if a tool displays local time.

## Technical Explanation

NTFS stores a FILETIME as a 64-bit count of 100-nanosecond intervals since 1 January 1601. ext4 stores Unix epoch seconds, with nanosecond and creation fields in 256-byte inodes. Both are stored in UTC. Tools may display local time based on the analysis system timezone.

NTFS has eight timestamps because `$STANDARD_INFORMATION` and `$FILE_NAME` keep separate sets. A move between directories can change `$FILE_NAME` times. A content write changes `$STANDARD_INFORMATION` modification time. ext4 has an explicit deletion time in the inode. NTFS does not store deletion time in the record.

Access time is unreliable. Many systems update it with a delay or not at all. A read operation may not change it. The examiner should treat access time as a weak indicator.

Clock drift is the difference between the system clock and true time. An examiner can estimate drift by comparing file times with a log event whose time comes from a reliable server. The estimate is a range, not an exact correction.

### Extended Notes on Timestamp Handling

Record both raw and converted values. A raw FILETIME value is a 64-bit integer. A raw ext4 time is a 32-bit Unix second value. A converted value is a human-readable UTC string. If you keep only the converted string, a later reviewer cannot check your arithmetic or correct a timezone mistake. Use a table with three columns: source, raw value, and UTC value.

The `stat` command on a live file shows times in the local timezone of the lab system. The same file read from an image with `istat` may show a different display. A difference equal to the timezone offset is a display issue, not a data difference. A difference that is not a whole timezone offset may indicate clock drift or a parser difference.

Creation time is not available on every file system configuration. ext4 stores it in 256-byte inodes. With 128-byte inodes it is absent. NTFS stores a creation time in both attribute sets, but that value can be changed. An examiner should not treat creation time as the earliest true time without corroboration.

NTFS access time is updated inconsistently. Some systems delay the update by an hour. Some disable it. An access time that equals the creation time is common on a newly created file that was written but not read. An access time later than modification may show a read, or it may show a delayed update from an earlier operation. The examiner should use the wording consistent with a read event rather than claiming a specific read time.

Deletion time exists in ext4 but not in NTFS records. For NTFS, the deletion event must be inferred from the in-use flag and from journal records. An examiner who reports a deletion time from an NTFS record is mistaken. The record's MFT change time describes the last metadata change before deletion, not the deletion itself.

Clock drift affects every timestamp on a system. In this lab you know the setup times, so you can measure the difference between the intended time and the recorded time. In a real case, use a reliable external source. A domain controller or a network time server gives a reference. Report the offset as a range because the exact moment of an event within a log entry is unknown.

### The Mutability Demonstration

The `touch -d` command changed timestamps on synthetic lab files. This demonstrates that timestamps are written by software and can be set by software. It does not demonstrate malicious behaviour. In a real examination, a set of uniform round timestamps may come from a backup restore, a synchronization tool, or a deliberate change. The examiner needs independent evidence before choosing an explanation.

Never run a timestamp-changing command on evidence or on a working copy that you intend to analyze. If you need to demonstrate mutability, create a separate throwaway file in a separate directory. Record that the demonstration used synthetic data only.

## Evidence Interpretation

| Statement | Category | Basis |
|---|---|---|
| NTFS record has two sets of four times | Observation | `istat` output |
| SI and FN times differ | Observation | Recorded values |
| The file was moved or metadata changed | Interpretation | Different update rules |
| A person moved the file at that time | Assumption | Identity not recorded |
| ext4 inode has a deletion time | Observation | `debugfs` output |
| The file was deleted at that exact second | Interpretation | Clock accuracy not verified |

Report raw values, source attribute, conversion method, and timezone. Do not claim that a timestamp proves human action.

## Alternative Explanations

Different NTFS time sets can result from a move, a copy, a restore, or timestamp manipulation. A fixed ext4 time can result from `touch -d` in setup or from a preserved time after a copy. A time that appears in the future can result from clock misconfiguration or from a malformed value. A mismatch between tools can result from timezone handling rather than corruption.

The `touch -d` command was used only on synthetic lab files. In a real examination, changed timestamps would have many possible causes and would require external evidence.

### Reporting Checklist

A timestamp finding must include four columns for every event. The first column is the source, such as NTFS `$STANDARD_INFORMATION` or ext4 inode modification time. The second column is the raw value in the format recorded by the tool. The third column is the UTC conversion. The fourth column is the confidence in the absolute time. Confidence is lower when the clock is unverified.

Record the timezone of the lab system and the timezone of any tool that displayed local time. A tool that does not state its timezone should be noted as ambiguous. A converted value from such a tool should be treated as an estimate.

State which timestamps are weak indicators. NTFS access time is weak because many systems delay or disable updates. NTFS `$FILE_NAME` times are tied to the name and can change on a move. ext4 creation time is available only with 256-byte inodes. A deletion time in ext4 records a file system event, not a person's action.

The limitations section should mention that the setup used `touch -d` on synthetic files. This means the fixed times were written by a command. In a real case, a fixed or uniform time may have many causes. The examiner cannot infer the cause from the value alone.

## Validation Procedure

1. Confirm that both original hashes are unchanged after analysis.
2. Confirm that working copy hashes match the originals.
3. Confirm that Python conversion matches one tool's UTC output.
4. Confirm that any difference equals the recorded timezone offset.
5. Confirm that NTFS SI and FN values are reported separately.
6. Confirm that ext4 creation time is present or record its absence.
7. Confirm that deleted inodes show a deletion time.
8. Record tool versions and timezone source.

A matching hash supports integrity. It does not prove authenticity.


## Verification

Verify the evidence identifier, source hash, acquisition method and tool version before analysis. Recalculate the working-copy hash and compare it with the recorded value. Confirm that output artifacts were written to the working directory and not to the evidence image. Record each command and its observed output. A successful lab produces the expected output and a consistent evidence trail.

## Limitations

Timestamps depend on the system clock. Resolution claimed by a field is not the same as real precision. Last access time is often unreliable. Deletion time exists in ext4 but not in NTFS records. The images are synthetic and small. All output shown is illustrative and labelled `NOT_TESTED`.


## Troubleshooting

If a parser reports an unsupported feature, record the tool version and use a second parser. Missing metadata does not prove the file was never present. Timezone errors often invert event order; normalize to UTC.

## Cleanup Instructions

1. Confirm no loop device remains attached.
2. Keep both original images and the hash manifest.
3. Archive conversion scripts and reports under the output directory.
4. Remove empty mount points.
5. Record the end time of the lab.
6. Do not delete case records.

## Review Questions

1. What is the base date of a Windows FILETIME?
2. Why does NTFS have eight timestamps?
3. Which ext4 field records deletion time?
4. Why is access time a weak indicator?
5. What is clock drift and how can it be estimated?
6. Why must you record the timezone of the analysis system?
7. Why does a timestamp not prove who acted?

## References

- [FILETIME structure](https://learn.microsoft.com/en-us/windows/win32/api/minwinbase/ns-minwinbase-filetime) — Microsoft Learn. Accessed 2026-11-27.
- [ext4 Data Structures and Algorithms](https://docs.kernel.org/filesystems/ext4/index.html) — Linux Kernel Documentation. Accessed 2026-11-27.
- [The Sleuth Kit Documentation](https://www.sleuthkit.org/sleuthkit/docs.php) — The Sleuth Kit Project. Accessed 2026-11-27.
- [File System Forensic Analysis](https://www.pearson.com/store/p/file-system-forensic-analysis/P100000104126) — Brian Carrier. Addison-Wesley. 2005. Accessed 2026-11-27.
- [NIST SP 800-86: Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
