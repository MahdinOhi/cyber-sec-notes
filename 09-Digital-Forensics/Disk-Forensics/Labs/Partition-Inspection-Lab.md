---
title: Partition Inspection Lab
aliases:
  - MBR and GPT Inspection Lab
tags:
  - digital-forensics
  - disk-forensics
  - lab
  - partitions
type: lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: disk-forensics
difficulty: intermediate
---

# Partition Inspection Lab

> [!info]+ Key idea
>
> A partition table is the map of a disk. Inspect it on a working copy, record every field, and understand that a deleted partition entry does not mean the data inside the partition is gone.

## Lab Title

Partition Inspection Lab, Module 04 Lab 3. This lab examines Master Boot Record (MBR) and GUID Partition Table (GPT) structures on a disposable disk image.


## Objective

The objective of this lab is to practice partition inspection on a prepared evidence set. The learner applies the documented procedure, records each step, and explains what the result supports. Completion requires the expected evidence artifacts and a written statement of limitations.

## Difficulty

Intermediate. The learner should be comfortable with hexadecimal notation and Linux command-line tools. Prior imaging experience from [[Disk-Image-Creation-Lab]] is useful.

## Estimated Completion Time

90 to 120 minutes. This includes creating two test layouts, inspecting both, and documenting the results.

## Learning Objectives

After finishing this lab, the learner can:

1. Describe the role of a partition table.
2. Identify MBR partition entries and their type bytes.
3. Identify GPT headers, partition entries, and the backup header.
4. Use `fdisk`, `sfdisk`, and `gdisk` in read-only mode on an image.
5. Explain the difference between a partition entry and the data inside a partition.
6. Recognize signs of a deleted or damaged partition entry.
7. Record partition geometry with offsets in bytes and sectors.


## Prerequisites

Basic storage concepts and partition structure. Read `[[Storage-Device-Fundamentals]]` and `[[MBR]]` before starting.

## Background Scenario

A training image arrives with a report that one partition is missing. The examiner must determine whether the partition was deleted from the table, overwritten, or never created. The examiner works only on a working copy of the image. The original image stays read-only.

> [!warning]+ Authorized environment only
>
> Create and inspect only loopback files or disposable media that you own. Do not run partition editing commands on a disk that contains data you need. All commands in this lab target a file, not a physical device.

The scenario is fictional. All identifiers and values are synthetic.

## Evidence Description

The lab uses two synthetic disk images. The first is a 64 MiB image with an MBR partition table and one FAT16-style partition entry. The second is a 128 MiB image with a GPT partition table, a small EFI System Partition (ESP), and one data partition. Both images are created with standard tools on loopback files.

The images contain no real personal data. They hold only generated text files created inside the lab.

## Evidence Identifiers

| Identifier | Example value (illustrative) | Purpose |
|---|---|---|
| Case number | `LAB-04-PART-2026-001` | Groups records |
| Image A | `MBR-TEST.dd` | Names the MBR image |
| Image B | `GPT-TEST.dd` | Names the GPT image |
| Working copies | `MBR-work.dd`, `GPT-work.dd` | Names examined copies |
| Evidence item | `EVD-02`, `EVD-03` | Refers to each source image |
| Examiner | Learner initials | Records the inspector |
| Inspection time | Local time with timezone | Places the check in time |

Use real filenames and times in the report. Illustrative names must never appear as evidence identifiers in a real case.

## Authorization and Scope

The authorization covers the two synthetic images and their working copies. The examiner may read all sectors and record all partition fields. The examiner may create new synthetic images for practice. The examiner may not modify the baseline images. The examiner may not inspect partitions on other connected disks.

The examination question is: describe the partition layout and determine whether partition entries appear intact, deleted, or inconsistent. The lab does not recover file content in depth. Recovery is covered in [[Deleted-File-Recovery-Lab]] and [[File-Carving-Lab]].

## Required Software

- Linux host with `util-linux` for `fdisk`, `sfdisk`, and `losetup`.
- `gdisk` from the `gptfdisk` package for GPT inspection.
- `xxd` or `hexdump` for byte-level inspection.
- `dd` from `coreutils`.
- A text editor.

All packages are available in common Linux repositories. No commercial license is required.

## Tool Versions

Record the versions before inspection.

```bash
fdisk --version
sfdisk --version
gdisk --version
xxd --version | head -n 1
```

Expected output is one version line per tool. Values are host-specific. Write them into `partition-record/tools.txt`. Version details matter because partition tools change how they display alignment and units.

## Lab Architecture

The lab builds two images, then inspects them through read-only commands. A loopback device gives the tools a block-device interface without touching physical media.

```mermaid
flowchart TD
  A["Create sparse loopback file"] --> B["Write partition table with fdisk or gdisk"]
  B --> C["Copy baseline image to working copy"]
  C --> D["Attach working copy as loop device"]
  D --> E["Inspect with fdisk, sfdisk, gdisk"]
  E --> F["Inspect raw bytes with xxd"]
  F --> G["Record offsets, sizes, and types"]
  G --> H["Detach loop device"]
```

Each step reads or creates files in the case directory. The loop device is a software layer that maps a file to a block device. Detaching it at the end prevents accidental later writes.

## Dataset Source

The dataset is generated entirely by the learner with `truncate`, `dd`, `fdisk`, and `gdisk`. It contains synthetic text files created inside the lab. No external dataset is required.

For extra practice, the learner may use a public training image from Digital Corpora at `https://digitalcorpora.org/`, after verifying the current license and terms on the official site. This lab does not depend on that source.

## Dataset Licensing Information

The generated images are original synthetic material. The learner may release them under CC0 1.0 Universal for this exercise. Any third-party image keeps its own license and source record. Do not redistribute a downloaded image without checking its terms. Record the source page and access date for any third-party dataset used.

## Setup Instructions

1. Create `case-LAB-04-PART-2026-001` with subdirectories `originals`, `working`, `partition-record`, and `output`.
2. Create a sparse 64 MiB file named `originals/MBR-TEST.dd`.
3. Use `fdisk` on the loopback file to create an MBR table with one primary partition of 32 MiB.
4. Create a sparse 128 MiB file named `originals/GPT-TEST.dd`.
5. Use `gdisk` on that file to create a GPT table with a 16 MiB EFI System Partition and a 96 MiB data partition.
6. Copy both originals into `working/`. The working copies are the only files that tools will mount.
7. Attach each working copy with `losetup -fP --show` and record the assigned loop device names.
8. Add synthetic text files to a file system inside the partitions if desired, then unmount before inspection.

> [!important]+ Work on copies
>
> Partition tools can write to their target even in interactive mode. Always pass a working copy as the target. Keep the originals read-only with `chmod 444`.


## Safety Requirements

Use the isolated lab network and the supplied synthetic evidence. Do not connect the lab to a production network. Do not run commands on the host or on a device that contains private data. Keep the original evidence read-only and analyze only the verified working copy. Replace placeholder paths, hashes and versions with values observed in your lab. Confirm the exact device path before any imaging command. Never image the host disk.

## Evidence Preservation Instructions

Set both original images to read-only after creation. Verify with `ls -l`. Keep the working copies writable but clearly named. Never run a repair or file-system check on an original.

When a tool opens an image read-only, add the read-only option if the tool supports it. For `fdisk`, the `-l` option lists partitions without writing. For `gdisk`, the `-l` option does the same. Interactive mode can write the table on exit if changes were made, so prefer list mode for inspection.

Record the hash of each original image before inspection. Recompute after inspection to confirm no writes occurred.

## Step-by-Step Procedure

1. Confirm the original images are read-only and hashed.
2. Attach the MBR working copy as a loop device.
3. List its partition table with `fdisk -l`.
4. Display detailed entries with `sfdisk -d`.
5. Inspect the first 512 bytes with `xxd` and locate the partition entry area starting at byte offset 446.
6. Identify the boot signature at bytes 510 and 511.
7. Detach the loop device.
8. Attach the GPT working copy.
9. List the table with `gdisk -l`.
10. Display partition GUIDs, starting and ending sectors, and type codes.
11. Inspect the protective MBR at the start of the GPT image.
12. Inspect the backup GPT header near the end of the image.
13. Record all values in `partition-record/layout.txt`.
14. Rehash the original images and confirm no change.

## Commands and Code

Commands below are illustrative and not executed for this document. Validation status: NOT_TESTED. Replace filenames with your own.

```bash
# Create sparse images
truncate -s 64M originals/MBR-TEST.dd
truncate -s 128M originals/GPT-TEST.dd
```

Purpose: allocate sparse files of the requested sizes. A sparse file occupies little physical space until data is written. Expected output is none. Check with `ls -lh`, which shows apparent size, and `du -h`, which shows allocated space.

```bash
# Create an MBR partition table interactively
sudo fdisk originals/MBR-TEST.dd
```

Purpose: open the image in the partition editor. Use `g` to create a new empty MBR table, `n` to add a partition, accept defaults, `w` to write, and `q` to quit without changes. Administrative privileges may not be needed for a file, but some systems require them. Expected output is an interactive menu. Errors such as "Device contains a valid ext4 signature" mean an older layout exists; confirm before writing on a disposable image.

```bash
# Create a GPT partition table interactively
sudo gdisk originals/GPT-TEST.dd
```

Purpose: create GPT structures. Use `o` to create a new empty GUID Partition Table, `n` to add partitions, enter the hexadecimal type code `ef00` for an EFI System Partition, and `w` to write. Expected output is an interactive menu with partition summaries.

```bash
# List partitions read-only
fdisk -l working/MBR-TEST.dd
gdisk -l working/GPT-TEST.dd
sfdisk -d working/MBR-TEST.dd
```

Purpose: display partition information without writing. `fdisk -l` shows devices, sizes, and partition types. `gdisk -l` shows the GPT table and the GUIDs. `sfdisk -d` dumps the table in a script-friendly format. Expected output is a structured listing. A "Permission denied" error means the file is not readable by the current user.

```bash
# Inspect the first 512 bytes of the MBR image
xxd -l 512 working/MBR-TEST.dd
```

Purpose: view the boot sector in hexadecimal. The four 16-byte partition entries begin at byte offset 446. The boot signature occupies bytes 510 and 511 and should read `55 aa` in little-endian display. Expected output is 32 lines of hex. A zero-filled entry means no partition is defined in that slot.

```bash
# Inspect GPT structures
xxd -l 512 working/GPT-TEST.dd
xxd -s -512 -l 512 working/GPT-TEST.dd
```

Purpose: view the protective MBR at the start and the backup GPT header at the end. A negative seek counts backward from the end of the file. Expected output is two hex dumps. The string `EFI PART` appears in a GPT header and can be found with `grep` on a text extraction.

```bash
# Attach and detach loop devices safely
sudo losetup -fP --show working/MBR-TEST.dd
sudo losetup -d /dev/loop0
```

Purpose: map a file to a block device and later release it. The `-P` option scans partitions. Expected output is the assigned loop device path. A "device is busy" error on detach means a mount or process still holds it; unmount first.

A short Python parser can display the four MBR partition entries without external libraries.

```python
# Parse MBR partition entries from a raw image. NOT_TESTED.
import struct
from pathlib import Path

image = Path("working/MBR-TEST.dd")
with image.open("rb") as handle:
    handle.seek(446)
    table = handle.read(64)

for index in range(4):
    entry = table[index * 16:(index + 1) * 16]
    status = entry[0]
    part_type = entry[4]
    start_lba, sector_count = struct.unpack_from("<II", entry, 8)
    print(index + 1, hex(status), hex(part_type), start_lba, sector_count)
```

Objective: read the four 16-byte entries and print their fields. Dependencies: Python 3 standard library. Installation: system Python is sufficient. Structure: seek to byte 446, read 64 bytes, then unpack each entry with little-endian 32-bit integers. Key functions: `struct.unpack_from` reads binary integers at an offset. Execution: run from the case directory. Expected output: four lines with status, type byte, starting logical block address (LBA), and sector count. Error handling: a short read produces fewer entries; check length before unpacking. Evidence integrity: the file opens in read-only mode `rb`. Limitations: the parser does not interpret extended partitions or type codes.

## Expected Output

The learner should see one MBR entry with a type byte and a starting LBA, two GPT entries with type GUIDs, and a boot signature of `55 aa`. Illustrative listing, not captured output:

```text
Device        Boot Start   End Sectors Size Id Type
MBR-TEST.dd1        2048  67583   65536  32M 83 Linux
```

```text
Number Start (sector) End (sector) Size Code Name
1      2048             34815      16.0 MiB EF00 EFI System
2      34816            262143     111.0 MiB 8300 Linux filesystem
```

The values depend on the tool version and the exact partitions created. Do not treat these numbers as fixed. Record the actual output from the lab host.

## Technical Explanation

A partition table divides a disk into regions that operating systems treat as separate volumes. The MBR scheme stores four 16-byte entries in the first 512-byte sector. Each entry holds a boot flag, a partition type byte, a starting sector, a sector count, and legacy cylinder-head-sector values. MBR supports disks up to about 2 TiB with 512-byte sectors.

The GPT scheme stores a header at logical block address 1 and an array of 128-byte entries immediately after it. A backup header and backup entry array sit at the end of the disk. GPT uses 64-bit LBAs and stores a unique GUID for the disk and for each partition type. A protective MBR at LBA 0 marks the whole disk as one unknown partition so that older tools do not overwrite the GPT.

A partition entry is a description, not the data. Deleting an entry removes the description. The bytes inside the former partition usually remain until something overwrites them. That distinction is central to partition recovery.

Logical block addressing numbers sectors from zero. To convert an LBA to a byte offset, multiply by the sector size, usually 512 bytes. A partition starting at LBA 2048 begins at byte 1048576. Recording both the LBA and the byte offset prevents confusion.

Aligning partitions to 1 MiB boundaries is common practice. It improves performance on advanced format drives and matches the expectations of boot loaders. An unaligned partition is not invalid, but it may indicate a manually crafted or older layout.

## Evidence Interpretation

Observation: one MBR entry has type byte 0x83 and starts at LBA 2048. Interpretation: the entry describes a Linux-type partition with standard alignment. Supported conclusion: a partition entry exists. Unsupported conclusion: a valid file system is present. The entry only describes space.

Observation: a GPT image has a primary header and a backup header with matching GUIDs. Interpretation: the GPT structures are consistent. Supported conclusion: the table appears intact at the byte level. Unsupported conclusion: the file systems inside the partitions are undamaged.

Observation: an MBR slot is all zeros. Interpretation: no partition is defined in that slot. Alternative explanation: a partition was deleted from the table, or the slot was never used. The bytes beyond the table can help distinguish these cases, but the table alone cannot.

Observation: the backup GPT header differs from the primary. Interpretation: one copy may be damaged or stale. Record both values and avoid choosing one automatically. The operating system may prefer one copy based on its own rules.

Observation: a protective MBR reports one partition covering the whole disk. Interpretation: this is normal for GPT, not an error. Treating it as a single large partition would be a mistake.

## Alternative Explanations

A missing partition entry can result from a deliberate deletion, a disk initialization, a damaged sector, or a tool that wrote a new table over the old one. These cases produce similar table output. Look at the surrounding unallocated space for residual file-system structures before concluding which occurred.

A partition type byte does not guarantee the file system inside. Type bytes are hints. A partition marked as Linux may contain NTFS, and a partition marked as FAT may contain arbitrary data. Identify the file system by its own structures, not by the type field alone.

A GPT with a valid backup but an invalid primary header can still be mounted by some operating systems. The reverse also occurs. Availability of a volume therefore does not prove both headers are healthy.

A tool that displays a partition as unallocated may be reading a cached table rather than the image. Detach and reattach the loop device after changes, or inspect the raw bytes directly.

## Validation Procedure

1. Confirm the original images are read-only and their hashes are unchanged after inspection.
2. Confirm `fdisk -l` and `sfdisk -d` agree on the MBR partition start and size.
3. Confirm `gdisk -l` lists both GPT partitions and the disk GUID.
4. Confirm `xxd` shows `55 aa` at the end of the MBR sector.
5. Confirm a GPT header contains the ASCII marker `EFI PART`.
6. Convert each starting LBA to a byte offset and record it.
7. Confirm the loop devices are detached at the end.
8. Ask a second learner to verify the recorded values against the tool output.


## Verification

Verify the evidence identifier, source hash, acquisition method and tool version before analysis. Recalculate the working-copy hash and compare it with the recorded value. Confirm that output artifacts were written to the working directory and not to the evidence image. Record each command and its observed output. A successful lab produces the expected output and a consistent evidence trail.

## Limitations

This lab uses small synthetic images. Large disks use different alignment and may have >4 KiB physical sectors. Extended and logical partitions in MBR are not covered in detail. Dynamic disks, software RAID, and logical volume managers add another layer that this lab does not model.

Partition tools display units differently across versions. Sizes shown in mebibytes may not match decimal megabytes. Record sectors and bytes to avoid ambiguity.

The lab does not cover hardware write blockers or damaged media. Real casework may require a different acquisition approach before inspection.


## Troubleshooting

If the device path is wrong, stop before running any imaging command. A short image usually means a read error; record it and acquire again into a new file. A hash mismatch invalidates the working copy.

## Cleanup Instructions

1. Unmount any mounted partitions from the loop devices.
2. Detach all loop devices with `losetup -d`.
3. Leave the original images read-only in the case directory.
4. Delete working copies only if instructed; keep them for later labs if needed.
5. Save the layout record and tool versions in `partition-record`.
6. Record cleanup time and performer in the case log.

## Review Questions

1. How many partition entries does a standard MBR table hold, and where do they start in the sector?
2. What is the purpose of a protective MBR on a GPT disk?
3. Why does deleting a partition entry not erase the data inside the partition?
4. How do you convert an LBA to a byte offset?
5. Why should type codes not be treated as proof of the file system type?
6. What does a boot signature of `55 aa` indicate?

## References

- [UEFI Specification, GPT partition table format](https://uefi.org/specs/UEFI/2.10/05_GUID_Partition_Table_Format.html) — UEFI Forum. Accessed 2026-11-27.
- [util-linux fdisk manual](https://www.man7.org/linux/man-pages/man8/fdisk.8.html) — Linux man-pages project. Accessed 2026-11-27.
- [GPT fdisk documentation](https://www.rodsbooks.com/gdisk/) — Roderick W. Smith. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
- [OSDev Wiki: Master Boot Record](https://wiki.osdev.org/MBR_(x86)) — OSDev community. Accessed 2026-11-27.
