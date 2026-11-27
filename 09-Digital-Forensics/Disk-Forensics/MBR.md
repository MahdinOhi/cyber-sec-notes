---
title: MBR
aliases:
  - Master Boot Record
  - DOS Partition Table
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

# MBR

> [!info]+ Key idea
>
> The Master Boot Record is a 512 byte sector at the start of a disk that holds boot code, four partition entries, and a two byte signature. It is the oldest partition scheme and still appears on legacy disks and as a protective structure on GPT disks.

The Master Boot Record, or MBR, is one of the most examined structures in disk forensics. It sits at logical block 0 and defines how the disk is divided. Its fields reveal the partition layout and, in some cases, the boot process. Its limitations also explain why some disks cannot be interpreted with old tools. This note opens the structure byte by byte and explains what an examiner can and cannot conclude from it.

The note follows the five-level structure of the module. It begins with the layout and purpose of the MBR. It then explains each field, the boot process, and the extended partition chain. The forensic sections cover deleted entries, boot code, and supported conclusions. The practical section gives read-only commands and a parser. The advanced section covers protective and hybrid MBRs, bootkits, and disk signature correlation.

## 1. Fundamentals: The Master Boot Record

### 1.1 Definition and location

The Master Boot Record is the first 512 byte sector of a disk in the MBR partitioning scheme. It contains three parts: bootstrap code, a partition table, and a boot signature. The bootstrap code occupies the first 446 bytes. The partition table occupies the next 64 bytes. The last two bytes hold the signature 55 AA, written in little endian order.

The MBR is read by firmware during boot on legacy systems. The firmware loads the sector into memory and transfers control to the boot code. The boot code finds an active partition and loads its boot sector. The operating system then starts. Even on modern systems, the first sector may still contain a protective MBR that dates from the GPT scheme.

### 1.2 The structure at a glance

The following diagram shows the MBR layout as a sequence of regions within one sector. It is a byte map, not a physical drawing.

```mermaid
flowchart TD
  A["Bytes 0 to 445 bootstrap code"] --> B["Bytes 446 to 461 partition entry 1"]
  B --> C["Bytes 462 to 477 partition entry 2"]
  C --> D["Bytes 478 to 493 partition entry 3"]
  D --> E["Bytes 494 to 509 partition entry 4"]
  E --> F["Bytes 510 and 511 boot signature 55 AA"]
```

The diagram shows why offsets matter. The partition table begins at byte 446. Each entry is 16 bytes. The signature occupies the final two bytes. An examiner who parses these bytes in the wrong order will misread the table. The boot code region is large enough to hold a small program, which is why bootkits can hide there.

### 1.3 Purpose and importance

The MBR has two jobs. It describes the partitions and it starts the boot process. The partition description is the part that matters most in forensics. It tells the examiner how many primary partitions existed and where each began. The boot code can also matter, because unusual code in the first 446 bytes may indicate a bootkit or a custom bootloader.

The MBR is small and fragile. It has no checksum, so damage is not detected automatically. A corrupt entry may be silent. A overwritten boot sector can prevent booting without changing the partition data. The examiner preserves the original MBR bytes and works only on copies.

### 1.4 Limitations of the scheme

The MBR scheme has three major limits. It supports only four primary partitions. It uses 32 bit fields for starting LBA and sector count, which caps addressable space at about 2 tebibytes with 512 byte blocks. It provides no checksum. The extended partition scheme works around the partition count, but it adds complexity. GPT was designed to remove these limits.

> [!note]+ Observation and interpretation
>
> Finding four valid partition entries in an MBR is an observation. Saying that the disk had exactly four partitions overall is an interpretation that ignores the possibility of logical drives inside an extended partition.

### 1.5 A short history of the MBR

The MBR format was introduced with early personal computers. It was designed when disks were measured in megabytes and four partitions seemed generous. The 512 byte sector size and the 16 byte entry were chosen to fit the hardware and software of the time. Later growth in disk capacity pushed the design past its limits, which led to the extended partition scheme and finally to GPT.

This history explains the odd fields that examiners see today. CHS addressing reflects the geometry of early disks. The active flag reflects a simple boot process where one partition was chosen. The lack of a checksum reflects an era when accidental corruption was the main concern, not deliberate modification. Understanding the original design makes the limitations easier to remember.

The same history explains why MBR remains common in embedded systems and older industrial machines. These devices may never need a large disk or UEFI boot, so there was no reason to change. An examiner who finds MBR on a modern looking device should not assume it is old hardware. The partition scheme tells only what the system was designed to use, not when it was manufactured.

### 1.6 The MBR in modern systems

Even on modern computers, the first sector often still exists. On a UEFI system with GPT, it contains a protective MBR. On a legacy system, it contains real boot code and entries. On a disk that was converted from MBR to GPT, remnants of old entries may remain in unused parts of the sector. An examiner records what is present rather than assuming a modern disk has no MBR.

A disk may also be read through a USB enclosure whose bridge presents a different view. The enclosure may hide or translate the first sector. An examiner who sees an unexpected MBR should consider the acquisition path. The tool and connection method are part of the evidence chain.

## 2. Technical Internals: Fields and Boot Behaviour

### 2.1 Partition entry fields

Each 16 byte partition entry contains the following fields. A status byte at offset 0 marks the partition as active or inactive. A three byte starting CHS address occupies offsets 1 to 3. A one byte partition type occupies offset 4. A three byte ending CHS address occupies offsets 5 to 7. A four byte starting LBA occupies offsets 8 to 11. A four byte sector count occupies offsets 12 to 15.

The multi byte numbers are stored in little endian order, meaning the least significant byte comes first. An examiner who reads them as big endian will get meaningless values. The active flag is normally 0x80 for active and 0x00 for inactive. Other values are invalid but may appear in damaged tables.

### 2.2 Partition type codes

The type byte hints at the intended contents. Common values include 0x07 for NTFS or exFAT, 0x0B and 0x0C for FAT32, 0x83 for Linux file systems, 0x82 for Linux swap, and 0xEE for a protective GPT entry. The type is a convention, not a guarantee. A partition marked 0x07 may contain something else. The examiner validates the contents with a file system signature.

### 2.3 CHS fields and clamping

The CHS fields are legacy. They use 10 bits for cylinder, 8 bits for head, and 6 bits for sector. They cannot describe large partitions. Tools often fill them with maximum values, a practice called clamping. An examiner should use the LBA fields for all arithmetic and treat CHS fields as historical metadata. See [[Disk-Geometry]].

### 2.4 The disk signature

At byte offset 440, an MBR may contain a four byte disk signature. Windows uses this value to identify the disk in registry data under the MountedDevices key. The signature can link a disk to a system configuration. It is not unique in a global sense and can be changed. An examiner who finds a signature in the MBR can search Windows registry hives for matching values as a correlation step. See `06-Operating-System-Security/` for registry background.

### 2.5 The legacy boot process

On a legacy BIOS system, the boot process has several steps. The firmware selects a boot device and loads its MBR. The boot code scans the four entries for one marked active. It loads the boot sector of that partition. The partition boot code then loads the operating system bootloader. Each step passes control to the next. A failure at any step prevents boot.

This process explains why a bootkit can hide in the MBR. Code in the first 446 bytes runs before the operating system and can influence what loads next. An examiner who suspects a bootkit compares the boot code with a known clean sample. A difference is a finding, but it does not prove malice by itself. Custom bootloaders and recovery tools also change this region.

### 2.6 Extended boot records

An extended partition is described in one of the four MBR entries. Inside it, a chain of Extended Boot Records, or EBRs, describes logical drives. Each EBR is a boot sector with two partition entries. The first points to the logical drive's data area. The second points to the next EBR. The chain ends when the second entry is zero.

Following the chain requires reading each EBR at a calculated offset. A broken link hides all later drives. A forensic image may contain an extended partition whose chain was damaged. Partition recovery involves rebuilding the chain in a working copy. See [[Partition-Recovery]].

### 2.7 Protective and hybrid MBRs

A GPT disk often contains a protective MBR at LBA 0. It has one entry of type 0xEE covering the whole disk. Its purpose is to stop MBR tools from treating the disk as unpartitioned. A hybrid MBR combines GPT with a small number of MBR entries so that legacy systems can boot. Hybrid layouts are fragile and can lead to conflicting views of the disk.

An examiner must recognise the difference. A single 0xEE entry means the real partitions are in GPT. A hybrid MBR means both tables claim partitions, and the examiner must document both. Treating a protective entry as a user partition is a common error.

### 2.8 An entry map in table form

The table below summarises the fields of one 16 byte entry. Keeping the offsets in view helps prevent parsing errors. Each entry is interpreted independently, and an unused entry is usually identified by a zero type and zero starting LBA.

| Offset in entry | Size | Field | Notes |
|---|---|---|---|
| 0 | 1 byte | Status | 0x80 means active |
| 1 | 3 bytes | Starting CHS | Legacy, often clamped |
| 4 | 1 byte | Partition type | Hint only |
| 5 | 3 bytes | Ending CHS | Legacy, often clamped |
| 8 | 4 bytes | Starting LBA | Little endian, authoritative |
| 12 | 4 bytes | Sector count | Little endian, authoritative |

The examiner reads the two LBA fields first because they drive offset calculations. The status and type fields add context. The CHS fields are recorded but not used for arithmetic. This order of work reduces errors when a tool output disagrees with a manual parse.

## 3. Forensic Analysis: What the MBR Shows

### 3.1 Observable facts

The MBR shows the boot code bytes, the four entries with their fields, the disk signature, and the signature bytes. These are direct observations. Each can be recorded without interpretation. A hash of the boot code region lets another examiner compare it later.

The MBR does not show history. It cannot prove that a partition was deleted unless remnants of an older entry survive elsewhere. It cannot prove when it was written. Timestamps in file systems are a separate source with their own limits.

### 3.2 Deleted partition entries

Deleting a partition in many tools zeroes its MBR entry. The data area remains. An examiner may find a file system signature at an offset with no matching entry. This is consistent with a deleted partition. It is also consistent with a partition that was never registered or a damaged entry. The examiner checks for old table remnants and validates with file system structures.

### 3.3 Boot code as evidence

Unusual boot code may indicate a bootloader, a recovery environment, or a bootkit. The examiner compares the bytes with reference samples for the operating system and version. A match supports a statement about the type of code. A mismatch supports further investigation, not a conclusion of malicious intent. Alternative explanations include a custom configuration and a damaged sector.

### 3.4 Supported and unsupported conclusions

| Observation | Supported conclusion | Unsupported conclusion |
|---|---|---|
| Signature 55 AA present | The sector ends with a classic boot signature | The partition table is valid |
| Entry type 0x07 | The entry declares an NTFS or exFAT type | The partition contains NTFS |
| Active flag 0x80 on entry 1 | Entry 1 is marked active | The system always booted from it |
| Boot code differs from reference | The code is not the reference version | Malware caused the difference |

The table shows the repeated pattern. Fields are facts. Their meaning is an interpretation that needs support.

### 3.5 Alternative explanations

A zeroed entry may mean deletion, damage, or an unused slot. A damaged signature may mean a bad sector or an overwritten boot loader. A mismatched boot code may mean a different operating system version. A mismatched disk signature may mean the disk was cloned. The examiner lists these alternatives and uses other evidence to narrow them.

### 3.6 Correlation with the operating system

The MBR becomes more useful when combined with OS evidence. A disk signature can be matched to registry data. An active partition can be compared with boot configuration files. A declared partition type can be checked against file system metadata. Agreement supports a statement about the system's configuration. Disagreement signals change or damage. See `06-Operating-System-Security/` for OS artifacts.

### 3.7 Sector counts and partition size checks

The sector count in an entry, multiplied by the logical sector size, gives the partition size in bytes. Starting LBA plus sector count gives the end of the partition. The examiner checks that these values fall within the image size. A partition that extends past the end of the image suggests a truncated acquisition or a damaged table. A partition that starts before the first usable LBA suggests a bad entry.

A file system inside the partition records its own size. If the file system expects more space than the entry provides, the partition may have been resized. If it expects less, the partition may have been extended. A mismatch is a finding that needs explanation. The MBR field and the file system record are two sources that should agree under normal conditions.

## 4. Practical Implementation: Reading the MBR

### 4.1 Lab only rule

All commands below assume a prepared image or a disposable lab disk. Do not write to evidence. Use a write blocker for physical devices. Write output to a separate working directory.

> [!warning]+ Safety boundary
>
> Tools that write boot code can render a disk unbootable. Use only read-only modes. Never repair an MBR on evidence.

### 4.2 Hexadecimal dump of the first sector

The `xxd` utility displays bytes as hexadecimal. It is read-only on a file.

```bash
# Purpose: inspect the first 512 bytes of a lab image.
# Install: vim-common provides xxd on many Linux systems.
# Syntax: xxd -l 512 <image>
xxd -l 512 lab.raw
```

Expected output is a hex dump. Interpretation looks for partition entries starting at byte 446 and the signature at bytes 510 and 511. A common error is assuming the table begins at the start of the sector. The limitation is that container formats add a header, shifting all offsets.

### 4.3 A Python MBR parser

This example parses the MBR and prints the boot code hash and the four entries. It is read-only.

```python
# Objective: parse the MBR of a raw image and print key fields.
# Dependencies: Python 3 standard library only.
# Install: use the system Python 3 package.
from pathlib import Path
import hashlib
import struct

with Path("lab.raw").open("rb") as handle:
    sector = handle.read(512)

print("boot code sha256:", hashlib.sha256(sector[:446]).hexdigest())
print("disk signature:", sector[440:444].hex())
print("boot signature:", sector[510:512].hex())

for index in range(4):
    entry = sector[446 + index * 16:462 + index * 16]
    status = entry[0]
    part_type = entry[4]
    start_lba, count = struct.unpack_from("<II", entry, 8)
    print(index, "status", hex(status), "type", hex(part_type),
          "start", start_lba, "count", count)
```

The code hashes the first 446 bytes for comparison with reference samples. It prints the disk signature and the entries. Error handling should catch `FileNotFoundError` and short reads. The evidence-integrity implication is that the image is opened read only. Validation status: NOT_TESTED.

### 4.4 Listing MBR partitions with fdisk

```bash
# Purpose: display MBR partitions from a lab image read-only.
# Install: util-linux provides fdisk.
# Syntax: fdisk -l <image>
fdisk -l lab.raw
```

Expected output shows the DOS disklabel and partition starts. Interpretation uses LBA values. A common error is entering interactive mode. The limitation is that extended chains may be summarised rather than fully expanded.

### 4.5 Windows boot configuration inspection

On a lab Windows system, PowerShell can read boot configuration without changing it.

```powershell
# Purpose: display firmware and boot configuration on a lab system.
# Install: built into modern Windows PowerShell.
bcdedit /enum firmware
```

Expected output lists firmware boot entries on UEFI systems. Interpretation compares entries with the partitions found in the image. A common error is running without elevation. The limitation is that this reflects the running system, not a forensic image.

## 5. Advanced: Bootkits and Signature Correlation

### 5.1 Bootkit indicators

A bootkit modifies boot code to gain control before the operating system loads. In an MBR image, this may appear as boot code that does not match known samples. It may also appear as unusual code that reads additional sectors before handing off. An examiner compares the boot code hash with reference values for the expected operating system and version. A mismatch supports further analysis, such as disassembling the code.

Disassembly is specialist work. The examiner should not claim malicious behaviour from a hash difference alone. Recovery tools, dual boot configurations, and custom bootloaders can also change the region. The finding is recorded as unusual boot code with alternatives listed.

### 5.2 Disk signature correlation

Windows stores disk signatures in the MountedDevices registry key. A matched signature supports a statement that the disk was known to that Windows installation. It does not prove when it was connected or who connected it. Cloning a disk copies the signature, so multiple disks may share it. The examiner records the signature from the MBR, searches registry hives, and states the limitation.

### 5.3 Hybrid MBR conflicts

A hybrid MBR can present different partition views to different systems. An examiner may see an MBR entry that overlaps a GPT partition. This is a finding that requires documenting both views. The correct approach is to list each table separately and explain the overlap. A conclusion that one view is genuine requires evidence about which system used the disk. The image alone may not decide it.

### 5.4 Damaged MBR recovery

A damaged MBR may be reconstructed from an image of a similar disk or from partition signatures in the data area. Reconstruction is an interpretation. The examiner preserves the original bytes and records every inferred value. A reconstructed MBR must be labelled as derived evidence, not original evidence. The working copy used for reconstruction must never replace the evidence image. See [[Partition-Recovery]].

### 5.5 Large scale MBR inventory

When many legacy images are processed, a script can extract MBR fields for every image. The output should include the boot code hash, disk signature, entries, and signature validity. This inventory helps flag unusual images for deeper review. Automation must record the tool version and preserve the raw MBR bytes for verification. A flagged result is a prompt for analysis, not a conclusion.

### 5.6 Research and standards

MBR is a legacy structure, but old evidence remains. Examiners rely on official specifications, vendor documentation, and professional guidance. NIST SP 800-86 from August 2006 is old and should be read as historical guidance. SWGDE and ENFSI publish practice guidance, and DFRWS publishes research. Verify claims about a specific implementation against current official documentation.

### 5.7 Preserving the boot code region

Because boot code is small and easy to overwrite, the examiner should hash it as early as possible. The hash of bytes 0 through 445 can be compared with reference values and with a later image of the same disk. A change between two images is a strong finding because the region should not change during normal use. The examiner records both hashes and states the time each image was taken.

A change may result from an operating system update, a bootloader installation, or malware. The hash difference alone does not decide which. The examiner compares code bytes, looks for tool artifacts, and checks other evidence. The region is preserved in the evidence image, and any disassembly is performed on a working copy.

### 5.8 Boot code and evidence integrity

The MBR demonstrates why hashes must be scoped carefully. A hash of the whole image detects any change to any byte. A hash of the boot code region detects a change to that specific area. Both are useful, and neither proves authenticity. A report should state exactly what was hashed. A reader who knows the scope can decide how much weight to give the result. This practice applies to every region an examiner chooses to hash.

## 6. Common Mistakes and Misconceptions

- Reading multi byte fields in the wrong endian order.
- Treating partition types as proof of file system contents.
- Using CHS fields for offset arithmetic.
- Ignoring the extended partition chain.
- Treating a protective MBR entry as a real partition.
- Claiming malware from a boot code hash difference alone.
- Repairing an MBR on evidence instead of a working copy.

## 7. How This Note Fits the Module

This note explains the MBR. [[GPT]] describes the newer scheme, and [[Partition-Tables]] compares them. [[Disk-Geometry]] explains CHS fields. [[EFI-System-Partition]] covers the boot partition on GPT disks. [[Partition-Recovery]] covers damaged tables. [[Hidden-Data]] covers boot code areas.

## 8. Summary

The Master Boot Record is a 512 byte sector containing boot code, four partition entries, and a signature. Each entry has status, CHS fields, a type byte, a starting LBA, and a sector count. The scheme is limited to four primary partitions and about 2 tebibytes. Extended boot records add logical drives. The MBR shows current layout and boot code, not history. The examiner reads fields carefully, validates with file system signatures, and records alternatives before drawing conclusions.

The MBR also illustrates a broader lesson. A structure can be both evidence and instruction. Its bytes describe the disk, and its boot code controls what happens when the disk starts. That dual role makes it sensitive to change and valuable as evidence. The examiner treats it as data to be preserved, hashes it early, and analyses only a copy. This approach applies to any structure that has the power to affect a system when it is read.

## References

- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) - National Institute of Standards and Technology. August 2006. Historical guidance. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) - Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [ENFSI](https://enfsi.eu/) - European Network of Forensic Science Institutes. Accessed 2026-11-27.
- [DFRWS](https://dfrws.org/) - Digital Forensics Research Workshop. Accessed 2026-11-27.
- [UEFI Specification](https://uefi.org/specifications) - Unified Extensible Firmware Interface Forum. Accessed 2026-11-27.
- [Linux fdisk man page](https://man7.org/linux/man-pages/man8/fdisk.8.html) - Linux man-pages project. Accessed 2026-11-27.
- [The Sleuth Kit Documentation](https://www.sleuthkit.org/sleuthkit/docs.php) - Brian Carrier. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) - National Institute of Standards and Technology. Accessed 2026-11-27.
