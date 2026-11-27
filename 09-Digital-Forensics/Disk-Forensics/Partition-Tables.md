---
title: Partition Tables
aliases:
  - Disk Partition Tables
  - Partition Table Fundamentals
tags:
  - digital-forensics
  - disk-forensics
  - partitions
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Storage Fundamentals
difficulty: intermediate
---

# Partition Tables

> [!info]+ Key idea
>
> A partition table is a small structure that divides a disk into independent regions. It tells an examiner where each partition begins and ends, and it is the first structure parsed in almost every disk examination.

A partition table is the map of a disk. Without it, an operating system would see a single unorganized stream of blocks. The table records divisions called partitions, each of which can hold a file system or another special purpose structure. For forensics, the partition table shows the layout at the time of imaging and guides every later step. A mistake here puts all subsequent analysis at the wrong offset.

This note explains what partition tables do, where they live, and how the two dominant schemes differ. It covers MBR and GPT at a conceptual level and prepares for the dedicated notes on each. The forensic section shows what a table can and cannot prove. The practical section gives read-only inspection commands. The advanced section covers nested partitions, dynamic disks, and damaged tables.

## 1. Fundamentals: What a Partition Table Is

### 1.1 Definition and purpose

A partition is a contiguous range of logical blocks that the operating system treats as a separate storage unit. A partition table is a structure that records those ranges. It lives near the beginning of the disk, where firmware can find it during boot. Each entry records a start, a length, and a type that hints at the contents.

The purpose of partitioning is separation. Different partitions can hold different operating systems, different file systems, or special structures such as boot code and recovery data. Separation lets one part of the disk be formatted or repaired without affecting the others. It also lets an examiner analyse each region with the appropriate file system tool.

### 1.2 Where the table lives

Most partition tables are stored at the start of the disk. A classic Master Boot Record occupies logical block 0. A GUID Partition Table header occupies logical block 1, with partition entries in the following blocks. Some disks also keep a backup copy at the end. Boot firmware reads the primary table, and the operating system reads it again after starting.

The location matters because an image must begin at the true start of the disk for the table to be found. If an acquisition tool added a header or started at a non zero block, the table appears at an unexpected offset. Checking for a valid table at LBA 0 or LBA 1 is an early step in any examination. See [[Raw-Images]] for container headers.

### 1.3 The two dominant schemes

Two partition table schemes are common. The Master Boot Record, or MBR, is the older scheme. It uses 32 bit fields for starts and lengths and supports up to four primary partitions, with an extended partition mechanism for more. The GUID Partition Table, or GPT, is the newer scheme. It uses 64 bit fields, supports many partitions, and stores a CRC checksum and a backup copy.

| Property | MBR | GPT |
|---|---|---|
| Maximum addressable disk | About 2 tebibytes with 512 byte blocks | About 8 zebibytes with 512 byte blocks |
| Primary partition limit | Four | Typically 128 by default |
| Checksum | None in classic MBR | CRC32 in header and entries |
| Backup copy | None by default | At end of disk |
| Unique identifiers | Disk signature is optional | GUIDs for disk and partitions |
| Compatibility | Universal | Requires EFI or hybrid support |

The table gives a quick comparison. An examiner can often identify the scheme from the first few sectors. A 55 AA signature at the end of LBA 0 suggests MBR or a protective MBR. The ASCII string `EFI PART` at the start of LBA 1 confirms GPT. See [[MBR]] and [[GPT]] for the detailed structures.

### 1.4 Partition types

A partition entry includes a type value. The type hints at what the partition contains, such as a Windows file system, a Linux file system, swap space, or an EFI System Partition. The type is a hint, not proof. A partition can be formatted with a different file system than its type suggests. An examiner must validate the contents rather than trust the label.

MBR uses a one byte type code. GPT uses a 16 byte globally unique identifier, or GUID, for the partition type. Both schemes also have a unique identifier for the partition itself in GPT. The distinction between a type identifier and an instance identifier matters. Many partitions share the same type GUID, but each has its own unique partition GUID.

### 1.5 Why partitions matter to forensics

A partition table defines the boundaries of analysis. A file system parser must be given the correct start offset. A carved file found outside every partition lies in unpartitioned space and may be old data or hidden content. A partition that is marked empty but contains data may be a deleted partition or a hidden volume. The examiner reads the table first and then tests it against the contents.

> [!note]+ Observation and interpretation
>
> A partition entry that records a certain start LBA is an observation. Saying that the partition once held a particular file system is an interpretation that requires a signature check at that offset.

### 1.6 Primary, extended, and logical partitions

The MBR scheme distinguishes primary and logical partitions. A primary partition is described directly in the MBR table. An extended partition is a primary partition that acts as a container for logical drives. Each logical drive is described by a boot sector inside the extended area. The chain of boot sectors forms a linked list. This design was introduced because four primary partitions were not enough for growing disks.

An examiner working with an MBR image must follow the extended chain to list all accessible partitions. A tool that only reads the primary table reports incomplete results. Following the chain requires parsing boot sectors at calculated offsets and checking that each link is valid. A broken link ends the chain and hides later drives. Partition recovery may involve repairing the link in a working copy, never in the evidence image.

### 1.7 Partition tables and boot

A computer's firmware reads the partition table to find bootable code. On a legacy BIOS system, the MBR boot code transfers control to a bootable partition marked active. On a UEFI system, firmware reads the GPT and looks for an EFI System Partition containing boot applications. The partition layout therefore reflects boot design. An examiner can learn which firmware model a system used from the presence of an ESP or from an active MBR partition.

This observation has limits. A disk moved between machines may carry partitions from both boot models. A system may boot in one mode while retaining structures from another. The examiner records what the table shows and avoids claiming how a system booted without firmware evidence.

## 2. Technical Internals: Structure and Behaviour

### 2.1 The Master Boot Record layout

A classic MBR is one 512 byte sector. The first part contains boot code. Starting at byte 446 are four partition entries of 16 bytes each. The last two bytes are the boot signature 55 AA. Each entry contains a status byte, a starting CHS address, a type byte, an ending CHS address, a 32 bit starting LBA, and a 32 bit sector count.

The 32 bit fields limit MBR disks to about 2 tebibytes with 512 byte blocks. The CHS fields are legacy and often clamped to maximum values. Boot code in the first 446 bytes may be real bootstrap code or a generic stub. An examiner records the signature, the entries, and the boot code hash if it appears unusual. See [[MBR]].

### 2.2 Extended and logical partitions

Because MBR supports only four primary partitions, an extended partition scheme was developed. An extended partition contains a linked list of logical drives. Each logical drive has its own boot sector with a partition entry pointing to the next. The examiner must follow the chain to find all logical partitions. A broken link hides the remaining partitions.

For forensics, this means an MBR disk may have more than four accessible partitions. A tool that reads only the primary table will miss the logical drives. The examiner verifies the count by checking for file system signatures at the expected offsets. Partition recovery often involves rebuilding this chain. See [[Partition-Recovery]].

### 2.3 The GUID Partition Table layout

A GPT disk begins with a protective MBR at LBA 0. The protective entry has a type that indicates GPT and covers the whole disk or the addressable range. Its purpose is to stop older MBR tools from treating the disk as unpartitioned and overwriting it. The GPT header at LBA 1 records the disk GUID, the location of the partition entry array, the number of entries, the entry size, and a CRC32 checksum. Partition entries follow, commonly 128 entries of 128 bytes each. A backup header and entry array sit at the end of the disk.

The 64 bit LBA fields allow very large disks. The checksums let the examiner detect damage. The disk GUID and partition GUIDs provide stable identifiers that remain meaningful when device paths change. See [[GPT]].

```mermaid
flowchart TD
  L0["LBA 0 protective MBR"] --> L1["LBA 1 GPT header"]
  L1 --> ENTRIES["Following LBAs partition entry array"]
  ENTRIES --> DATA["Partition data areas"]
  DATA --> END["End of disk backup GPT"]
```

The diagram shows the order of structures on a GPT disk. The examiner starts at LBA 0, confirms the protective MBR, reads the header at LBA 1, then parses the entry array. The backup at the end can be compared with the primary copy. A mismatch may indicate damage or deliberate change.

### 2.4 The EFI System Partition

A GPT disk used for booting usually contains an EFI System Partition, or ESP. It holds boot loaders, drivers, and configuration files for the Extensible Firmware Interface. The partition is commonly formatted with a FAT based file system and has a specific GPT type GUID. An examiner can find boot related evidence there, including boot applications and recent boot entries. See [[EFI-System-Partition]].

### 2.5 Partition alignment and boundaries

Partition start and end LBAs define byte offsets through the logical sector size. A partition that starts at LBA 2048 begins at byte 1048576 on a 512 byte logical disk. File system metadata usually sits at the start of the partition. Checking for a signature there validates the table. Boundaries also matter for carving, because a file that spans a partition boundary is unusual and may indicate a hidden layout.

### 2.6 Partition identifiers and the OS

Operating systems identify partitions by several means. Linux uses device paths and universally unique identifiers, or UUIDs, stored in file system metadata. Windows uses volume GUIDs and drive letters. GPT adds partition GUIDs at the table level. These identifiers help an examiner relate a partition to a system configuration, but they can be changed. They do not prove ownership or authorship.

### 2.7 GPT backup and checksums

The GPT stores a backup header and a backup copy of the partition entry array at the end of the disk. The header contains a CRC32 checksum over the header itself and another over the entry array. During boot, firmware can use the backup if the primary copy is damaged. An examiner compares the two copies to detect changes. If the primary and backup disagree, one has been altered or damaged.

A checksum detects accidental or deliberate change, but it does not prove that the value is original. A person who edits the table can recompute the checksum. The examiner treats a valid checksum as internal consistency, not authenticity. The comparison between copies is more informative because an attacker would need to edit both. Even that can be done, so other evidence is still needed.

## 3. Forensic Analysis: Reading the Map

### 3.1 What the table shows

A partition table shows the layout at imaging time. It lists how many partitions were visible, where they began, how large they were, and what type was declared. It may show unallocated gaps. It may show a partition that is marked active or bootable. Each of these is a fact about the structure.

The table does not show history. It cannot reveal that a partition was deleted last week unless remnants of an older table remain. It cannot show what a partition contained before it was formatted. Those questions require file system analysis, carved remnants, or other sources.

### 3.2 Deleted and modified partitions

Deleting a partition often removes or zeroes its table entry while leaving the data area intact. The examiner may find a file system signature at an offset with no matching partition entry. This is consistent with a deleted partition. Other explanations include a partition that was never registered, a damaged entry, or data written outside any partition. The examiner lists alternatives and checks for old table remnants.

Modifying a partition table can change offsets without changing data. A partition that appears smaller than its file system expects may have been resized. A partition that starts at a different LBA may have been moved. File system metadata can confirm the true size. A mismatch between table and file system is a finding that needs explanation.

### 3.3 Supported and unsupported conclusions

| Observation | Supported conclusion | Unsupported conclusion |
|---|---|---|
| Four MBR entries with valid starts | The table records four primary partitions | That no other partitions ever existed |
| GPT header checksum valid | The header is internally consistent | That it was not recently written |
| File system signature at partition start | A file system structure exists there | That the declared partition type is correct |
| Unallocated gap between partitions | No partition currently covers that range | That the gap always existed |

The table shows the usual boundary. Consistency is not authenticity, and current state is not history.

### 3.4 Alternative explanations

A missing partition entry may result from deletion, damage, a failed write, or a different partitioning scheme. A checksum mismatch may result from a corrupted sector, a deliberate edit, or a backup copy that is newer than the primary. A gap may be intentional alignment space or the remnant of a deleted partition. The examiner tests these possibilities against backup structures and file system evidence.

### 3.5 Correlation with boot data and file systems

Partition evidence is stronger when several sources agree. An EFI System Partition declared in GPT should contain boot files. A Windows partition should contain a recognised file system signature. A boot configuration file may list the partitions used at startup. Agreement across these sources supports a statement about the current layout. Disagreement signals change or damage. The file system details appear in `05-File-System-Analysis/`.

### 3.6 Reporting partition evidence

A report should list the scheme, the entries with start and end LBAs, the declared types, and the identifiers. It should state which validation checks were performed. It should separate the observation of an entry from the interpretation of its contents. A conclusion that a partition was deleted needs evidence beyond an empty entry. Clear reporting makes the layout reproducible.

### 3.7 Unpartitioned space as evidence

Space outside every partition is not empty in the forensic sense. It may hold old file system structures from a deleted partition, boot code remnants, or data written deliberately outside the table. An examiner scans this space for signatures and recognizable content. A file system signature in unpartitioned space supports the statement that such a structure exists there. It does not prove that a partition was deleted rather than never created.

Unpartitioned gaps are common for alignment. The first megabyte of many disks is left free by modern partition tools. A gap at the start of a disk is therefore often normal. A gap in the middle of the used range deserves more attention because it may reflect a removed partition. The examiner records the size and position of every gap before interpreting it.

## 4. Practical Implementation: Inspecting Tables

### 4.1 Lab only rule

All commands below assume a prepared image or a disposable lab disk. Do not write to evidence. Use a write blocker for physical devices. Write output to a separate working directory.

> [!warning]+ Safety boundary
>
> Partition editing tools can destroy data with a single command. Use only read-only modes and only on lab images.

### 4.2 Listing partitions with fdisk

The `fdisk` list command is read-only.

```bash
# Purpose: display the partition table of a lab image.
# Install: util-linux provides fdisk.
# Syntax: fdisk -l <image>
fdisk -l lab.raw
```

Expected output shows the disk label, size, and partitions with start and end sectors. Interpretation uses the LBA values. A common error is entering the interactive mode and accidentally writing a changed table. The `-l` flag prevents that. The limitation is that some output hides extended partition chain details.

### 4.3 A Python MBR entry parser

This example prints the four MBR partition entries from a raw image. It is read-only.

```python
# Objective: parse and print MBR partition entries from a raw image.
# Dependencies: Python 3 standard library only.
# Install: use the system Python 3 package.
from pathlib import Path
import struct

with Path("lab.raw").open("rb") as handle:
    sector = handle.read(512)

for index in range(4):
    entry = sector[446 + index * 16:462 + index * 16]
    part_type = entry[4]
    start_lba, count = struct.unpack_from("<II", entry, 8)
    print(index, "type", hex(part_type), "start", start_lba, "count", count)
```

The entries begin at byte 446 and are 16 bytes each. The starting LBA and count are little endian 32 bit values. An entry with zero type and zero start is usually unused. Error handling should catch `FileNotFoundError` and short reads. The evidence-integrity implication is that the file is opened read only. Validation status: NOT_TESTED.

### 4.4 Checking the GPT magic

This example looks for the GPT header signature at LBA 1. It is read-only.

```python
# Objective: check for a GPT header signature in an image.
# Dependencies: Python 3 standard library only.
# Install: use the system Python 3 package.
from pathlib import Path

with Path("lab.raw").open("rb") as handle:
    handle.seek(512)
    magic = handle.read(8)
print("GPT header present:", magic == b"EFI PART")
```

The GPT header begins with the eight byte string `EFI PART`. A True result confirms a GPT signature at that offset under a 512 byte logical size. It does not prove that the checksum is valid. Error handling should catch `FileNotFoundError`. Validation status: NOT_TESTED.

### 4.5 Windows partition listing

PowerShell can list partitions read-only.

```powershell
# Purpose: list partitions on a lab disk with offsets and sizes.
# Install: built into modern Windows PowerShell.
Get-Partition -DiskNumber 0 |
  Select-Object PartitionNumber,Type,Offset,Size,GptType
```

Expected output includes partition types and byte offsets. Interpretation divides offsets by the logical sector size to obtain LBAs. A common error is running without elevation. The limitation is that the type strings are Windows friendly labels and may not match raw codes exactly.

## 5. Advanced: Nested and Damaged Structures

### 5.1 Dynamic disks and software RAID

Windows dynamic disks store volume information in a database at the end of the disk rather than only in the partition table. A simple MBR parser will not reveal the volume layout. Software RAID arrays may span several disks, with stripes or mirrors that must be assembled before file system analysis. An examiner records the disk signatures and member order. Specialist tools reconstruct the volume. See [[Partition-Recovery]].

### 5.2 Nested and container partitions

A partition may contain another partition table. This occurs in virtual disk files stored inside a host partition, in disk images embedded in other files, and in some encryption schemes. The examiner should recognise that a partition is not necessarily the final boundary. A file system signature may appear only after another layer is parsed. Each layer must be documented.

### 5.3 Damaged partition tables

A damaged table can result from bad sectors, a failed write, or deliberate alteration. GPT has an advantage because it stores a backup copy and checksums. MBR has no checksum, so damage is harder to detect. The examiner looks for file system signatures at plausible offsets and may reconstruct entries. Reconstruction is an interpretation and must be labelled as such. The original table bytes are preserved in the report.

### 5.4 Hidden partitions and gaps

A partition entry can be removed while the data remains. A gap in the table may therefore hold a file system. An examiner scans unpartitioned space for signatures. Finding one supports the statement that a file system structure exists in the gap. Saying that someone deliberately hid it requires more evidence. An aligned gap may simply be reserved space. See [[Hidden-Data]].

### 5.5 Large scale partition inventory

In a large case, each image needs a partition inventory. Automation records the scheme, entries, offsets, types, identifiers, and validation results. A work queue verifies that every partition has been examined or deliberately skipped with a reason. A partition with an unknown type should be flagged, not ignored. Missing a partition in a large case is a common error that automation can prevent.

### 5.6 Research and standards

Partition standards are stable but implementations vary. Examiners rely on official specifications, vendor documentation, and professional guidance. NIST SP 800-86 from August 2006 is old and should be read as historical guidance. SWGDE and ENFSI publish practice guidance, and DFRWS publishes research. Verify claims about a specific implementation against current official documentation.

An examiner should also record the tool used to read the table. Tools differ in how they display extended chains, protective entries, and unknown types. A result that disagrees with another tool is not necessarily wrong. The difference may come from the interpretation rules each tool applies. Recording the tool name and version lets another examiner reproduce the view.

## 6. Common Mistakes and Misconceptions

- Trusting a partition type as proof of its contents.
- Using CHS values for offset calculations.
- Ignoring the extended partition chain on MBR disks.
- Treating a protective MBR entry as a real user partition.
- Believing that an empty entry proves a partition never existed.
- Assuming a valid checksum proves authenticity.
- Forgetting that a partition may contain another partition table.

## 7. How This Note Fits the Module

This note introduces partition tables. [[MBR]] and [[GPT]] give detailed structures, and [[EFI-System-Partition]] covers the boot partition. [[Disk-Geometry]] explains CHS fields. [[Partition-Recovery]] covers damaged and deleted tables. [[Hidden-Data]] covers gaps and hidden volumes. File system structures are in `05-File-System-Analysis/`.

## 8. Summary

A partition table divides a disk into independent regions and is the first structure parsed in an examination. MBR uses 32 bit fields and four primary entries, while GPT uses 64 bit fields, checksums, and a backup copy. Partition types are hints, not proof of contents. The examiner validates entries with file system signatures, uses LBA values for arithmetic, and separates current layout from history. Deleted, damaged, and nested tables require careful interpretation and explicit alternatives.

## References

- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) - National Institute of Standards and Technology. August 2006. Historical guidance. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) - Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [ENFSI](https://enfsi.eu/) - European Network of Forensic Science Institutes. Accessed 2026-11-27.
- [DFRWS](https://dfrws.org/) - Digital Forensics Research Workshop. Accessed 2026-11-27.
- [UEFI Specification](https://uefi.org/specifications) - Unified Extensible Firmware Interface Forum. Accessed 2026-11-27.
- [Linux fdisk man page](https://man7.org/linux/man-pages/man8/fdisk.8.html) - Linux man-pages project. Accessed 2026-11-27.
- [The Sleuth Kit Documentation](https://www.sleuthkit.org/sleuthkit/docs.php) - Brian Carrier. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) - National Institute of Standards and Technology. Accessed 2026-11-27.
