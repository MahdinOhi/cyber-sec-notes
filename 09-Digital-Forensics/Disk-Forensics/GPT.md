---
title: GPT
aliases:
  - GUID Partition Table
  - EFI Partition Table
tags:
  - digital-forensics
  - disk-forensics
  - partitions
type: architecture
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Storage Fundamentals
difficulty: intermediate
---

# GPT

> [!info]+ Key idea
>
> The GUID Partition Table is a modern partition scheme that uses 64 bit addresses, unique identifiers, checksums, and a backup copy. Those features let an examiner detect damage and compare two copies of the layout, but a valid checksum still does not prove authenticity.

The GUID Partition Table, or GPT, replaced the Master Boot Record for most modern systems. It removes the 2 tebibyte limit, supports many partitions, and includes integrity fields. For forensics, GPT is valuable because it stores redundant data and unique identifiers that can be compared and correlated. This note explains the layout and the limits of what it proves.

The note follows the five-level structure of the module. It begins with the parts of GPT and the fields that matter. It then explains the header, the entry array, and the backup copy. The forensic sections cover checksum comparison, deleted entries, and supported conclusions. The practical section gives read-only commands and a parser. The advanced section covers hybrid layouts, damaged tables, and correlation with firmware data.

## 1. Fundamentals: The GUID Partition Table

### 1.1 Definition and purpose

The GUID Partition Table is a partition scheme defined as part of the Unified Extensible Firmware Interface specification. It describes partitions using 64 bit logical block addresses and globally unique identifiers. The scheme was designed to overcome MBR limits and to provide integrity checking through checksums.

The purpose of GPT is to define a reliable disk layout for modern firmware. It supports very large disks, many partitions, and redundant metadata. An examiner benefits from the redundancy because a damaged primary table can be compared with a backup copy.

### 1.2 The parts of a GPT disk

A GPT disk contains several structures. LBA 0 holds a protective MBR. LBA 1 holds the GPT header. The following LBAs hold the partition entry array. The data partitions follow. At the end of the disk, a backup partition entry array and a backup GPT header mirror the primary structures.

```mermaid
flowchart TD
  A["LBA 0 protective MBR"] --> B["LBA 1 primary GPT header"]
  B --> C["LBAs 2 to 33 primary partition entries"]
  C --> D["Partition data area"]
  D --> E["Backup partition entries near end"]
  E --> F["Last LBA backup GPT header"]
```

The diagram shows the order of structures from the start to the end of the disk. The primary header points to the entry array. The backup header at the last LBA points to the backup array. An examiner reads the primary structures first and then compares them with the backup. A difference between the two is a finding that needs explanation.

### 1.3 The protective MBR

The protective MBR occupies LBA 0. It contains one partition entry of type 0xEE that covers the whole disk or the entire addressable range. Its purpose is to prevent older MBR aware tools from treating the disk as unpartitioned and offering to create a new table. The boot code in the protective MBR is usually a generic stub or empty.

An examiner recognises a protective MBR by the single 0xEE entry. This observation supports the conclusion that a GPT header should be present at LBA 1. It does not prove that the GPT is valid. The header and checksums must be checked separately. See [[MBR]].

### 1.4 Unique identifiers

GPT uses Globally Unique Identifiers, or GUIDs, in two ways. Each partition type has a GUID that indicates its intended purpose, such as an EFI System Partition or a Windows data partition. Each partition instance has its own unique GUID. The type may repeat across disks, but the instance identifier is generated when the partition is created.

These identifiers help an examiner relate a partition to system configuration data. For example, a boot configuration file may refer to a partition by its GUID. A match supports a statement about the configuration. The identifiers can be changed, so they are not proof of origin or ownership.

### 1.5 Why GPT matters to forensics

GPT provides three forensic advantages over MBR. It stores many more partitions. It uses 64 bit fields that work on large disks. It includes checksums and a backup copy, which let the examiner detect inconsistency. The main limitation is that a checksum detects change, not intent. A person who edits the table can recompute the checksum.

> [!note]+ Observation and interpretation
>
> A valid GPT header checksum is an observation about internal consistency. It does not prove that the header is original or that it was written by the operating system.

### 1.6 A short history of GPT

GPT was developed as part of the Extensible Firmware Interface work in the 1990s and later adopted by the Unified Extensible Firmware Interface Forum. It addressed the limits of the MBR scheme as disks grew past 2 tebibytes. Operating systems added support over time, and GPT eventually became the default for new installations on UEFI systems.

The history explains why GPT disks still contain an MBR at LBA 0. Compatibility with older tools was a design goal. It also explains hybrid MBRs, which were a temporary bridge for systems that could not boot from GPT natively. An examiner who understands this transition can interpret mixed structures without assuming that one is fraudulent.

The transition was gradual, so disks from the same period may use either scheme. A disk may have been converted from MBR to GPT without losing data. Conversion tools leave remnants that an examiner can sometimes recognise. Recording the scheme and any remnants helps explain how a disk was maintained over time, while avoiding claims about who performed the conversion.

### 1.7 GPT across operating systems

Different operating systems use GPT in slightly different ways. Windows creates several partitions for boot, recovery, and system data. Linux may create an EFI System Partition and a separate swap partition. macOS uses GPT with its own partition types. An examiner should consult current vendor documentation for the expected layout of the operating system in the case. A partition that looks unusual in one system may be normal in another.

The partition type GUID is the main clue. A known type GUID supports a statement about intended purpose. It does not prove what the partition currently contains. A partition marked for one operating system may have been reformatted. File system signature checks remain necessary.

## 2. Technical Internals: Header and Entries

### 2.1 The GPT header

The GPT header occupies LBA 1 by default. It begins with the ASCII string `EFI PART`, which examiners use as a magic value. The header records the GPT revision, its own size, a CRC32 checksum for itself, the current LBA, the backup LBA, the first and last usable LBAs, the disk GUID, the starting LBA of the partition entry array, the number of entries, the size of each entry, and a checksum of the entry array.

The first and last usable LBAs define the region available for partitions. The entry array normally begins at LBA 2. A default size of 128 entries at 128 bytes each occupies 16384 bytes, which is 32 sectors of 512 bytes. An examiner reads these fields before parsing entries.

### 2.2 Partition entry fields

Each partition entry is normally 128 bytes. It contains a partition type GUID, a unique partition GUID, a starting LBA, an ending LBA, a flags field, and a name encoded as UTF-16 characters. The starting and ending LBAs are 64 bit little endian values. The flags field may record that the partition is required for boot or that it contains no automatic mount entry.

An entry with a zero type GUID is unused. The name is a label chosen by the person or tool that created the partition. It is useful context but not proof of contents. The examiner validates a partition by checking for a file system signature at its start LBA.

### 2.3 The entry array

The entry array is a contiguous sequence of entries following the header. The header records its starting LBA and the number and size of entries. The array must be large enough to contain all declared entries. A checksum over the whole array is stored in the header. If a single byte in the array changes, the checksum no longer matches.

This is a useful forensic property. A mismatch indicates that the array changed after the checksum was computed, or that the sector is damaged. The examiner compares the primary and backup arrays to narrow the cause. A difference in only one copy suggests local damage or deliberate change to one copy.

### 2.4 The backup structures

The backup GPT header lives in the last LBA of the disk. It contains a pointer to the backup entry array, which sits immediately before it. The backup header has its own checksum and points to the primary header location. The two headers should agree on the disk GUID, usable LBA range, and entry array details.

A disagreement between primary and backup structures is a finding. Possible explanations include damage to one copy, an interrupted write, or deliberate alteration. Firmware may have used the backup to repair the primary during boot. The examiner records both copies and does not assume that one is correct.

### 2.5 Partition alignment and usable space

GPT disks commonly start the first partition at LBA 2048. This leaves one mebibyte of space at the start and aligns the partition to 4096 byte boundaries. The alignment improves performance and matches modern device sector sizes. The unallocated space before the first partition may contain remnants of older structures. An examiner scans it when the case requires. See [[Sector-Size]].

### 2.6 Reading the layout

The examiner reads the protective MBR, checks the GPT magic at LBA 1, reads the header fields, verifies both checksums, parses the entry array, and then compares with the backup copy. Each step produces facts. Validation with file system signatures at partition starts confirms that the entries correspond to real file systems. The whole sequence is reproducible by another examiner with the same image.

### 2.7 Checksums in detail

GPT uses a 32 bit cyclic redundancy check, or CRC32, in two places. One checksum covers the header bytes with the checksum field itself treated as zero. Another covers the entire partition entry array. The examiner recomputes both and compares them with the stored values. A match shows that the bytes are consistent with the stored checksum.

A CRC32 is designed to detect accidental change, not deliberate modification. A person who edits a table can compute a new checksum and store it. The examiner therefore treats a valid checksum as evidence of internal consistency only. The comparison with the backup copy is stronger because an attacker must edit both copies consistently. Even that does not prove authenticity, so other evidence is still needed.

### 2.8 Backup location arithmetic

The backup GPT header resides in the last logical block of the disk. Its backup entry array occupies the blocks immediately before it. The number of blocks depends on the entry count and entry size recorded in the header. An examiner calculates the expected backup location from image size and compares it with the pointer in the primary header. A mismatch may mean that the disk was resized after the table was written.

A disk enlarged after partitioning may have a backup header that is no longer in the final block. Firmware may move it on first boot. An examiner who finds the backup at an unexpected location should record the fact and consider resize as an explanation. This is a common case in virtual disks that were expanded.

## 3. Forensic Analysis: Integrity and Interpretation

### 3.1 Observable facts

A GPT image shows the protective MBR entry, the primary header fields, the entry array, and the backup structures. The examiner can compute both checksums and compare the two copies. These are observations. The result of a checksum calculation is a fact about the bytes as they exist in the image.

The table does not show who wrote the structures or when. A GUID may have been generated at install time or changed later. A name may reflect a user's choice or a default. These fields support limited statements about configuration.

### 3.2 Checksum mismatch and its meaning

A checksum mismatch has several explanations. A sector may be damaged. An interrupted write may have left a partial update. A tool may have edited an entry without updating the checksum. A person may have deliberately changed the table. The examiner compares primary and backup copies. If both have valid but different checksums, both may have been written at different times. If one is invalid, local damage or a partial edit is more likely.

The examiner does not conclude tampering from a mismatch alone. The alternative explanations are listed and tested against other evidence. A file system signature at the expected offset may show which layout matches the data.

### 3.3 Deleted partition entries

Deleting a GPT partition usually zeroes its type GUID. The unique GUID, LBA fields, and name may remain in the entry. The file system data area remains unchanged. An examiner can often infer a deleted partition from the remaining fields and from file system signatures in unpartitioned space. This supports a statement that a partition entry is no longer active. It does not prove who removed it or why. See [[Partition-Recovery]].

### 3.4 Supported and unsupported conclusions

| Observation | Supported conclusion | Unsupported conclusion |
|---|---|---|
| GPT magic at LBA 1 | A GPT header signature exists there | The header is authentic |
| Primary checksum valid | The header bytes match their checksum | No one edited the header |
| Primary and backup agree | The two copies are consistent | The layout was never changed |
| Entry type GUID zeroed | The entry is marked unused | A person deliberately hid the partition |

The table shows the limit of structural evidence. Consistency and redundancy help detection, not attribution.

### 3.5 Alternative explanations and uncertainty

When the primary and backup GPT disagree, the examiner considers damage, interrupted updates, firmware repair, and deliberate change. When a partition entry is unused, the examiner considers deletion, a reserved slot, and an incomplete creation. When a name looks unusual, the examiner considers user choice, tool defaults, and automated provisioning. Each alternative is recorded. Uncertainty is stated when the evidence cannot decide.

### 3.6 Correlation with firmware and OS data

GPT evidence becomes stronger with other sources. A boot configuration file may reference a partition GUID. A firmware boot entry may point to an EFI System Partition. Windows registry data may record GPT disk identifiers. Agreement across these sources supports a statement about the system's configuration at the time they were written. Disagreement signals change. See [[EFI-System-Partition]] and `06-Operating-System-Security/`.

### 3.7 Entry flags and their meaning

The flags field in a GPT entry carries bits with specific meanings. One bit marks a partition as required for the firmware to function. Another indicates that the operating system should not assign a drive letter or mount point automatically. An examiner can read these bits and relate them to boot behaviour. A flag that marks a partition as required supports a statement about how firmware was expected to treat it.

Flags are configuration, not proof of use. A partition marked required may not have been used in a particular boot. A flag can be changed without changing the data area. The examiner records the raw flag value and avoids broad claims. When a case depends on boot behaviour, firmware logs and boot configuration files provide additional evidence.

## 4. Practical Implementation: Reading GPT

### 4.1 Lab only rule

All commands below assume a prepared image or a disposable lab disk. Do not write to evidence. Use a write blocker for physical devices. Write output to a separate working directory.

> [!warning]+ Safety boundary
>
> Partition tools can rewrite tables. Use only list and read modes. Never repair a GPT on evidence.

### 4.2 Listing GPT partitions with fdisk

```bash
# Purpose: display GPT partitions from a lab image read-only.
# Install: util-linux provides fdisk.
# Syntax: fdisk -l <image>
fdisk -l lab.raw
```

Expected output shows a GPT disklabel and partitions with start and end sectors. Interpretation uses the printed LBAs. A common error is mistaking the protective MBR for the only partition. The limitation is that some output modes hide GUID values.

### 4.3 A Python GPT header parser

This example reads the primary GPT header and prints key fields. It is read-only.

```python
# Objective: read primary GPT header fields from a raw image.
# Dependencies: Python 3 standard library only.
# Install: use the system Python 3 package.
from pathlib import Path
import struct

with Path("lab.raw").open("rb") as handle:
    handle.seek(512)
    header = handle.read(92)

magic = header[:8]
revision, header_size = struct.unpack_from("<II", header, 8)
first_usable, last_usable = struct.unpack_from("<QQ", header, 40)
entries_lba, entry_count, entry_size = struct.unpack_from("<QII", header, 72)

print("magic:", magic)
print("revision:", hex(revision))
print("header size:", header_size)
print("usable LBA range:", first_usable, last_usable)
print("entries LBA:", entries_lba, "count:", entry_count, "size:", entry_size)
```

The header begins at LBA 1, which is byte 512 on a 512 byte logical disk. The magic is followed by revision and size fields. Usable LBA values are 64 bit. The entry array location follows. Error handling should catch `FileNotFoundError` and short reads. Validation status: NOT_TESTED.

### 4.4 Windows GPT partition listing

```powershell
# Purpose: list GPT partitions and their GUIDs on a lab disk.
# Install: built into modern Windows PowerShell.
Get-Partition -DiskNumber 0 |
  Select-Object PartitionNumber,Offset,Size,GptType,Guid
```

Expected output includes GPT type strings and partition GUIDs. Interpretation compares these with boot configuration data. A common error is running without elevation. The limitation is that type strings are friendly names rather than raw GUIDs.

### 4.5 Checking the protective MBR

This example checks the first MBR entry type from an image. It is read-only.

```python
# Objective: check whether the first MBR entry is a GPT protective entry.
# Dependencies: Python 3 standard library only.
# Install: use the system Python 3 package.
from pathlib import Path

with Path("lab.raw").open("rb") as handle:
    sector = handle.read(512)
first_type = sector[450]
print("first entry type:", hex(first_type))
print("protective:", first_type == 0xEE)
```

The first partition entry begins at byte 446, and its type byte is at offset 4 within the entry, which is byte 450 of the sector. A value of 0xEE is consistent with a protective MBR. Error handling should catch `FileNotFoundError`. Validation status: NOT_TESTED.

## 5. Advanced: Hybrid Layouts and Correlated Evidence

### 5.1 Hybrid MBR conflicts

A hybrid MBR contains both a protective style entry and real MBR entries. It allows legacy systems to boot from a GPT disk. The result is that two tables claim overlapping regions. An examiner must document both views and explain the overlap. A conclusion that one view is authoritative requires evidence about which firmware or operating system used the disk. The image alone may not decide.

### 5.2 Damaged GPT recovery

If the primary GPT is damaged, the backup copy at the end of the disk may be intact. An examiner can read it and reconstruct the layout. If both copies are damaged, partition starts may be inferred from file system signatures. Any reconstruction is derived evidence and must be labelled. The original bytes are preserved in the image and described in the report. See [[Partition-Recovery]].

### 5.3 Partition GUID correlation

Boot configuration data may store partition GUIDs. A match with a GPT entry supports a statement that the configuration refers to that partition. A mismatch may mean the configuration was written for a different disk or that the partition was recreated. The examiner records the exact GUIDs and the source of each value. Cloning can duplicate GUIDs, which weakens attribution.

### 5.4 GPT and self encrypting drives

A self encrypting drive may store GPT structures in encrypted form or leave a small unencrypted area for boot code. Without the key, the entry array may read as random bytes while the protective MBR remains visible. The examiner can detect that GPT is likely present but cannot read the entries. See [[Encrypted-Volumes]].

### 5.5 Large scale inventory

Automation can extract GPT fields from many images. The inventory should include the disk GUID, each entry's type and unique GUID, start and end LBAs, flags, names, and checksum status. A comparison of primary and backup copies flags inconsistencies. Flagged images are reviewed manually. Automation must record tool version and preserve raw structures.

### 5.6 Research and standards

GPT is defined in the UEFI specification. Examiners rely on that specification, vendor documentation, and professional guidance. NIST SP 800-86 from August 2006 is old and should be read as historical guidance. SWGDE and ENFSI publish practice guidance, and DFRWS publishes research. Verify claims against the current specification.

### 5.7 Preserving GPT evidence

The examiner preserves both copies of the GPT in the evidence image. Any checksum computation is performed on a working copy so that the image remains unchanged. The report records the header fields, entry fields, checksum results, and any differences between copies. A reader can then reproduce the analysis. If a table is reconstructed, the reconstruction is stored as derived evidence with a distinct name. These habits apply to every structured artifact in forensic work.

### 5.8 GPT on removable and virtual media

GPT can appear on removable drives and virtual disks, not only internal system disks. A removable drive formatted on a modern system may carry a GPT even though it will never boot an operating system. A virtual disk may present GPT structures chosen by the hypervisor. The examiner records the medium and avoids assuming that GPT always indicates a bootable system disk. The presence of an EFI System Partition is a stronger boot clue than the partition scheme alone.

## 6. Common Mistakes and Misconceptions

- Treating a protective MBR entry as a user partition.
- Assuming a valid checksum proves authenticity.
- Believing that agreement between copies proves no change ever occurred.
- Reading 64 bit LBA fields as 32 bit values.
- Trusting a partition name as proof of contents.
- Ignoring the backup structures when the primary is damaged.
- Claiming that a zeroed type GUID proves deliberate hiding.

## 7. How This Note Fits the Module

This note explains GPT. [[MBR]] covers the older scheme and the protective MBR. [[Partition-Tables]] compares both. [[EFI-System-Partition]] covers the boot partition. [[Partition-Recovery]] covers damaged tables. [[Encrypted-Volumes]] covers hidden entry arrays.

## 8. Summary

The GUID Partition Table uses a protective MBR, a primary header, an entry array, and backup structures at the end of the disk. It stores 64 bit addresses, partition type and instance GUIDs, flags, names, and checksums. The examiner reads the primary structures, verifies checksums, parses entries, and compares with the backup. Discrepancies are findings with several explanations. Consistency supports a statement about current layout, not authenticity or history.

The redundancy in GPT is a tool, not a guarantee. Two matching copies are easier to trust than one, but both can be written by the same process. An examiner who reports a finding from GPT should say which copy was read and whether the other agreed. That small statement tells the reader how much independent support the finding has. It also makes later changes in the image easier to detect.

## References

- [UEFI Specification](https://uefi.org/specifications) - Unified Extensible Firmware Interface Forum. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) - National Institute of Standards and Technology. August 2006. Historical guidance. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) - Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [ENFSI](https://enfsi.eu/) - European Network of Forensic Science Institutes. Accessed 2026-11-27.
- [DFRWS](https://dfrws.org/) - Digital Forensics Research Workshop. Accessed 2026-11-27.
- [Linux fdisk man page](https://man7.org/linux/man-pages/man8/fdisk.8.html) - Linux man-pages project. Accessed 2026-11-27.
- [The Sleuth Kit Documentation](https://www.sleuthkit.org/sleuthkit/docs.php) - Brian Carrier. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) - National Institute of Standards and Technology. Accessed 2026-11-27.
