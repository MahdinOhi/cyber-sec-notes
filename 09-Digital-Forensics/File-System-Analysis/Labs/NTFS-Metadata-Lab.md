---
title: NTFS Metadata Lab
aliases:
  - NTFS Metadata Examination Lab
tags:
  - digital-forensics
  - file-system-analysis
  - ntfs
  - lab
type: lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: File System Analysis Labs
difficulty: intermediate
---

# NTFS Metadata Lab

> [!info]+ Key idea
>
> In this lab you create a synthetic NTFS image, preserve it, and examine its metadata files. You will read the boot sector, the Master File Table, the cluster bitmap, and the change journal using a verified working copy.

---

## Lab Title

NTFS Metadata Examination Using a Synthetic Forensic Image


## Objective

The objective of this lab is to practice ntfs metadata on a prepared evidence set. The learner applies the documented procedure, records each step, and explains what the result supports. Completion requires the expected evidence artifacts and a written statement of limitations.

## Difficulty

Intermediate. You need basic Linux command-line skills and a conceptual understanding of NTFS metadata. No prior forensic case experience is required.

## Estimated Completion Time

Three to four hours for a first completion. Allow an extra hour for tool installation and for repeating the examination with a second parser.

## Learning Objectives

After completing this lab you can:

1. Create a synthetic NTFS image in an isolated laboratory environment.
2. Preserve an original image with identifiers, hashes, and a documented working copy.
3. Explain the roles of `$MFT`, `$MFTMirr`, `$Bitmap`, `$Boot`, and `$UsnJrnl`.
4. Read BIOS Parameter Block values and calculate the byte offset of MFT record 0.
5. Enumerate allocated and deleted file names from an MFT parse.
6. Extract a raw MFT record and validate its signature and fixup array.
7. Separate observation, interpretation, and assumption in a short finding.
8. Record limitations and alternative explanations for each conclusion.


## Prerequisites

Understanding of files, directories and metadata. Read `[[File-System-Fundamentals]]` before starting.

## Background Scenario

A training organization supplies a small NTFS image as part of an authorized exercise. The image contains a few documents created by a script. The exercise asks you to identify the file system layout, list the files, and report which metadata files support your conclusions. The image contains no real personal data. All names and content are synthetic.

You are the examiner. You must not modify the supplied image. You must create a working copy and perform every command against that copy. Your output is a short technical note with a hash manifest and a structured interpretation.

## Evidence Description

The evidence is a raw disk image containing one NTFS volume. It is a synthetic image created in this lab. The volume contains a root directory with a text file, a subdirectory with two text files, and one file that the setup script deletes before acquisition. The image is small enough to fit in a few megabytes.

The image contains standard NTFS metadata files. These include `$MFT`, `$MFTMirr`, `$LogFile`, `$Volume`, `$Bitmap`, `$Boot`, and `$UsnJrnl` if the journal was enabled by the tool. The presence of `$UsnJrnl` depends on the laboratory system. Record its presence or absence rather than assuming it exists.

The image represents a snapshot. It does not prove what happened on any real system. It is a teaching artifact.

## Evidence Identifiers

Record the following identifiers in your notes before you begin. Replace the example values with your own recorded values.

| Field | Example value |
|---|---|
| Case identifier | CASE-FSA-2026-001 |
| Evidence identifier | EV-FSA-2026-001-NTFS |
| Image file name | ntfs_synthetic.img |
| Original location | `/cases/CASE-FSA-2026-001/original/` |
| Working copy location | `/cases/CASE-FSA-2026-001/working/` |
| Output location | `/cases/CASE-FSA-2026-001/output/` |
| Collector | Learner name or pseudonym |
| Collection date and time | Record local time and UTC |
| Timezone of collector | Record offset from UTC |
| Acquisition method | Locally generated synthetic image |
| Hash algorithm | SHA-256 |
| Hash value | Record after creation |
| Verification status | Record after first and second hash |

## Authorization and Scope

This lab uses only a disposable virtual machine or a local laboratory directory. You do not need permission from another person because you create the evidence yourself. Do not point any command at a real disk, a shared drive, or a system volume. Do not mount the original image read-write. Do not run repair utilities on the original image.

The scope is limited to metadata examination. You are not asked to recover deleted content in this lab, to decrypt anything, or to analyze memory or network evidence. If you want to extend the exercise, create a second synthetic image rather than modifying this one.

## Required Software

1. A Linux virtual machine with at least 2 GB of free disk space.
2. `ntfs-3g` tools for creating an NTFS file system.
3. The Sleuth Kit (TSK) for `fsstat`, `fls`, `istat`, and `icat`.
4. `xxd` or another hex viewer.
5. `sha256sum` for hashing.
6. Python 3.9 or newer for small parsing scripts.
7. A text editor for notes.

Install tools from the distribution package repository. On Debian or Ubuntu, use `sudo apt install ntfs-3g sleuthkit xxd python3`. On Fedora, use the corresponding `dnf` package names. Record your distribution and version.

## Tool Versions

Record the actual versions on your system in the table below. The example column is illustrative and must not be copied into a report as fact.

| Tool | Command to check | Example output | Your recorded version |
|---|---|---|---|
| Linux kernel | `uname -r` | 6.1.0 | Record |
| `mkfs.ntfs` | `mkfs.ntfs -V` | 2022.10.3 | Record |
| `fsstat` | `fsstat -V` | 4.12.0 | Record |
| `fls` | `fls -V` | 4.12.0 | Record |
| `istat` | `istat -V` | 4.12.0 | Record |
| `icat` | `icat -V` | 4.12.0 | Record |
| Python | `python3 --version` | 3.11.2 | Record |
| `sha256sum` | `sha256sum --version` | 9.1 | Record |

## Lab Architecture

```mermaid
flowchart TD
  A["Create synthetic files in lab directory"] --> B["Build raw NTFS image"]
  B --> C["Mount image read-write during setup only"]
  C --> D["Create test files and delete one"]
  D --> E["Unmount image"]
  E --> F["Hash original image"]
  F --> G["Create verified working copy"]
  G --> H["Parse with fsstat"]
  G --> I["List names with fls"]
  G --> J["Read records with istat"]
  G --> K["Extract raw records with icat"]
  H --> L["Write notes and hash manifest"]
  I --> L
  J --> L
  K --> L
```

The diagram shows that the image is mounted only during setup. After setup it is hashed, copied, and examined read-only. All analysis output goes to a separate directory.

## Dataset Source

The dataset is a synthetic NTFS image created locally in this lab. The steps in `Setup Instructions` generate the image from empty files and short text strings. No third-party dataset, real personal data, or copyrighted content is used.

If you want to compare your results with a public dataset, NIST CFReDS and Digital Corpora provide training images. Verify availability, licensing, and redistribution terms on their official pages before downloading. Do not substitute a public dataset for the synthetic one in the core exercise.

## Dataset Licensing Information

The synthetic dataset is original material generated by the learner. The learner controls its use. No external personal data, licensed software output, or copyrighted document is included in the dataset.

Tool licenses are separate from the dataset. The Sleuth Kit, ntfs-3g, and Python are open-source projects with their own license terms. Verify current terms on official project pages before redistributing any tool or derived output. This lab does not grant rights to third-party data.

## Setup Instructions

Perform these steps in the laboratory virtual machine. Use a directory that contains no real data.

1. Create the case directories.
2. Create an empty image file of 64 megabytes with `dd`.
3. Format the image with `mkfs.ntfs`.
4. Mount the image through a loop device with `mount`.
5. Create a text file at the root and two files in a subdirectory.
6. Delete one file with `rm`.
7. Unmount the image.
8. Hash the original image and record the value.
9. Copy the image to the working directory.
10. Hash the working copy and compare the two values.

Validation status for all code in this lab is `NOT_TESTED`. The commands are reference syntax written for a teaching environment. Output shown later is illustrative and was not captured from a real run.


## Safety Requirements

Use the isolated lab network and the supplied synthetic evidence. Do not connect the lab to a production network. Do not run commands on the host or on a device that contains private data. Keep the original evidence read-only and analyze only the verified working copy. Replace placeholder paths, hashes and versions with values observed in your lab. Mount evidence images read-only with `norecovery` where the tool supports it.

## Evidence Preservation Instructions

The original image is evidence from the moment it is created. After the final `umount`, never mount it read-write and never run a parser that writes to it. Create the working copy with `cp` and verify the hash before analysis. Record every command in a command log.

A matching hash supports integrity of the copy. It does not prove authenticity or correct collection. In this lab the collection is synthetic and controlled, but the discipline is the same as in a real case.

If a command fails, do not repair the original. Make a new working copy from the original and repeat the step.

## Step-by-Step Procedure

1. Create the case directory structure and a command log.
2. Generate the raw image and format it as NTFS.
3. Mount the image, create the synthetic files, delete one file, and unmount.
4. Hash the original image twice and record both values.
5. Copy the image to the working directory and verify the copy hash.
6. Run `fsstat` on the working copy and record the boot sector fields.
7. Calculate the byte offset of `$MFT` from the recorded cluster number.
8. Run `fls` with the deleted-entry flag and list all names.
9. Choose one allocated record and one deleted record.
10. Run `istat` on both and record the timestamps and flags.
11. Extract record 0 and record 6 with `icat`.
12. Parse the first record header with Python and validate the signature.
13. Write a short finding that separates observation, interpretation, and assumption.

## Commands and Code

The following commands create the image. They act only on the laboratory directory.

```bash
mkdir -p /cases/CASE-FSA-2026-001/{original,working,output}
cd /cases/CASE-FSA-2026-001/original
dd if=/dev/zero of=ntfs_synthetic.img bs=1M count=64 status=none
mkfs.ntfs -f ntfs_synthetic.img
mkdir -p /mnt/ntfs_lab
mount -o loop ntfs_synthetic.img /mnt/ntfs_lab
printf 'synthetic root file\n' > /mnt/ntfs_lab/root_note.txt
mkdir -p /mnt/ntfs_lab/subdir
printf 'synthetic first file\n' > /mnt/ntfs_lab/subdir/first.txt
printf 'synthetic second file\n' > /mnt/ntfs_lab/subdir/second.txt
rm /mnt/ntfs_lab/subdir/second.txt
umount /mnt/ntfs_lab
```

Purpose: build a small NTFS volume with a known set of files. `dd` writes zeros into a 64 megabyte file. `mkfs.ntfs` formats it. The `-f` flag forces formatting of a file rather than a device. `mount -o loop` attaches the file as a loop device. The `printf` commands write short synthetic text. `rm` deletes one file. `umount` releases the image.

Privileges: root or `sudo` is needed for `mount`, `umount`, and usually `mkfs.ntfs`. Options: `bs=1M count=64` sets image size. `status=none` suppresses progress output. Expected output is mostly silent. Errors include an already mounted loop device and insufficient privileges.

Next, preserve and analyze the image.

```bash
cd /cases/CASE-FSA-2026-001/original
sha256sum ntfs_synthetic.img | tee /cases/CASE-FSA-2026-001/output/original.sha256
cp ntfs_synthetic.img /cases/CASE-FSA-2026-001/working/ntfs_working.img
sha256sum /cases/CASE-FSA-2026-001/working/ntfs_working.img

fsstat /cases/CASE-FSA-2026-001/working/ntfs_working.img > /cases/CASE-FSA-2026-001/output/fsstat.txt
fls -r -p -d /cases/CASE-FSA-2026-001/working/ntfs_working.img > /cases/CASE-FSA-2026-001/output/fls_all.txt
istat /cases/CASE-FSA-2026-001/working/ntfs_working.img 4 > /cases/CASE-FSA-2026-001/output/istat_4.txt
icat /cases/CASE-FSA-2026-001/working/ntfs_working.img 0 > /cases/CASE-FSA-2026-001/output/mft_raw.bin
```

Purpose: record hashes and parse metadata. `sha256sum` produces a hash. `cp` creates the working copy. `fsstat` prints volume layout. `fls` lists names with `-r` recursion, `-p` full paths, and `-d` deleted entries. `istat` prints one record. `icat` extracts the raw MFT file.

Expected output: two identical SHA-256 values, a volume report, a name list, a record report, and a binary MFT file. Interpretation: compare the two hashes. If they differ, stop and make a new working copy.

A Python example validates a record header from the extracted MFT.

```python
# Objective: validate the signature and fixups of MFT record 0
# Dependencies: Python 3.9 or newer, standard library only
# Validation status: NOT_TESTED
import struct
from pathlib import Path

path = Path("/cases/CASE-FSA-2026-001/output/mft_raw.bin")
data = path.read_bytes()
record = data[0:1024]

signature = record[0:4]
usa_offset, usa_count = struct.unpack_from("<HH", record, 4)
flags = struct.unpack_from("<H", record, 22)[0]
used = struct.unpack_from("<I", record, 24)[0]

print("signature:", signature)
print("usa_offset:", usa_offset, "usa_count:", usa_count)
print("flags:", hex(flags))
print("used_size:", used)
```

The code reads 1024 bytes and unpacks header fields. `struct.unpack_from` reads little-endian values at fixed offsets. Interpretation: `signature` should be `FILE`. `flags` bit 0 should be set for record 0. `used` should not exceed 1024. Error handling is minimal. Evidence integrity: the script reads a derived file.

## Expected Output

The following values are illustrative. They were not captured from a real run. Your values will differ.

The `sha256sum` command produces two lines with 64 hexadecimal characters each. The values should be identical. If they are not, the working copy is invalid.

The `fsstat` output includes lines similar to the following text.

```text
File System Type: NTFS
Sector Size: 512
Cluster Size: 4096
MFT Cluster: 2048
MFTMirr Cluster: 16
Clusters per MFT Record: -10
```

The `fls` output includes lines similar to the following text. An asterisk marks a deleted entry.

```text
5: /
16: /root_note.txt
17: /subdir/
18: /subdir/first.txt
* 19: /subdir/second.txt
```

The Python script prints `signature: b'FILE'`, a fixup offset and count, a flags value with bit 0 set, and a used size below 1024.

## Technical Explanation

NTFS stores metadata in the Master File Table. `$MFT` is record 0 and describes the table itself. `$MFTMirr` is record 1 and holds copies of the first four records. `$Bitmap` is record 6 and marks allocated clusters. `$Boot` is record 7 and contains the boot sector. The boot sector gives the cluster address of `$MFT`. To convert a cluster number to a byte offset, multiply by sectors per cluster and bytes per sector.

`fsstat` reads the boot sector and reports these values. `fls` walks the directory index and reports names, including entries marked deleted. `istat` prints the attributes of one record. `icat` extracts raw bytes. The Python script validates that the extracted bytes form a real MFT record by checking the signature and fixup fields.

Deletion in NTFS clears the in-use flag and index status. It does not erase the record. This is why `fls` with `-d` can show a name that no longer appears in a directory listing.

### Extended Notes on Tool Output

Read `fsstat` output in a fixed order. First confirm the sector size and cluster size. Then confirm the MFT and mirror cluster numbers. Then read the clusters-per-record field and apply signed interpretation. A wrong value in any of these fields will change every later calculation. Record the raw values in your notes before recording derived byte offsets.

When `fls` prints a line with an asterisk, the asterisk is a tool convention for a deleted entry. It is not a Windows artifact. Record the tool name and version next to any statement that relies on the asterisk. The record number before the path is the MFT record number. A number such as `42-128-3` may carry additional fields depending on the tool. Use the first number as the record number and keep the rest in the notes.

`istat` reports timestamps in a display format. Your Python script reports raw header fields. They are not the same kind of value. Do not compare a local-time string with a raw flag field. Compare like with like. If you need to compare times, convert both to UTC and record the conversion.

A working copy differs from the original by definition. The hash match shows that the copy is identical at the moment of copying. After that, the two diverge because analysis changes access metadata on the copy and not on the original. This is why all analysis happens on the copy.

## Evidence Interpretation

Keep observation, interpretation, and assumption separate. Use a table like the following in your notes.

| Statement | Category | Basis |
|---|---|---|
| `fls` reports record 19 with a leading asterisk | Observation | Tool output from working copy |
| Record 19 was no longer allocated at acquisition | Interpretation | NTFS clears the in-use flag on deletion |
| A user deliberately deleted the file | Assumption | Not supported by metadata alone |
| Boot sector reports MFT cluster 2048 | Observation | `fsstat` output |
| The MFT starts at byte offset 8388608 | Interpretation | Calculated from cluster size and sector size |

Do not claim that a timestamp proves when a person acted. Timestamps record file system events. They depend on the system clock.

## Alternative Explanations

A deleted entry can result from the `rm` command in setup, from a failed create, or from a tool that created a temporary file. A name in a deleted record does not prove intentional hiding. A mismatch between two tools can result from parser differences rather than evidence corruption. A missing `$UsnJrnl` can result from the journal being disabled on the laboratory system.

If the boot sector and `fsstat` disagree, check whether the image contains a whole disk with a partition offset. If the record signature is not `FILE`, check whether you extracted from the correct offset.

## Validation Procedure

1. Compare the hash of the original image before and after all analysis. They must match.
2. Compare the hash of the working copy with the original. They must match.
3. Confirm that `fls` and `istat` agree on the record number of the deleted entry.
4. Confirm that record 0 has signature `FILE` and valid fixups.
5. Confirm that the calculated MFT byte offset lands on a valid `FILE` signature.
6. Run a second parser if available and record any disagreement.
7. Record every validation result with the tool name and version.

A matching hash supports integrity. It does not prove authenticity or correct collection.


## Verification

Verify the evidence identifier, source hash, acquisition method and tool version before analysis. Recalculate the working-copy hash and compare it with the recorded value. Confirm that output artifacts were written to the working directory and not to the evidence image. Record each command and its observed output. A successful lab produces the expected output and a consistent evidence trail.

## Limitations

The image is synthetic and small. It does not show fragmentation, heavy record reuse, or encryption. On a real solid-state drive, deleted records may be lost quickly because of TRIM. Live acquisition can change metadata. The tools used here may not support newer NTFS features. Output shown in this note is illustrative and was not captured from the lab image.


## Troubleshooting

If a parser reports an unsupported feature, record the tool version and use a second parser. Missing metadata does not prove the file was never present. Timezone errors often invert event order; normalize to UTC.

## Cleanup Instructions

1. Confirm that no loop device is still attached with `losetup -a`.
2. Keep the original image and its hash manifest.
3. Archive derived output under the output directory.
4. Delete temporary mount points with `rmdir /mnt/ntfs_lab` if empty.
5. Do not delete case records. Record the end time of the lab.
6. If the virtual machine is disposable, shut it down after saving notes.

## Review Questions

1. Why is `$MFT` described as a file inside its own table?
2. What does the in-use flag tell you, and what does it not tell you?
3. How do you convert an MFT cluster number to a byte offset?
4. Why must the original image never be mounted read-write?
5. What is the difference between an observation and an interpretation in your notes?
6. Why does a matching hash not prove that a file was collected correctly?
7. What alternative explanations exist for a deleted entry?

## References

- [NTFS Overview](https://learn.microsoft.com/en-us/windows-server/storage/file-server/ntfs-overview) — Microsoft Learn. Accessed 2026-11-27.
- [The Sleuth Kit Documentation](https://www.sleuthkit.org/sleuthkit/docs.php) — The Sleuth Kit Project. Accessed 2026-11-27.
- [File System Forensic Analysis](https://www.pearson.com/store/p/file-system-forensic-analysis/P100000104126) — Brian Carrier. Addison-Wesley. 2005. Accessed 2026-11-27.
- [NIST SP 800-86: Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
