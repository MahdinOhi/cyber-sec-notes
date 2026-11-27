---
title: Disk Geometry
aliases:
  - CHS Geometry
  - Disk Cylinder Head Sector
tags:
  - digital-forensics
  - disk-forensics
  - addressing
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Storage Fundamentals
difficulty: intermediate
---

# Disk Geometry

> [!info]+ Key idea
>
> Disk geometry is the historical description of a disk as cylinders, heads, and sectors. Modern systems use logical block addressing and hide the geometry, but old CHS values survive in boot records and partition tables, where they can be wrong or deliberately misleading.

The word geometry refers to the shape of a magnetic disk and the numbers used to locate data on it. Early software had to know how many cylinders, heads, and sectors a drive had. Those numbers appear in boot records and partition tables even though modern operating systems no longer rely on them. This note explains the geometry model, why it was replaced, and how an examiner should treat CHS values found in evidence.

The note follows the five-level structure of the module. It begins with the basic geometry concepts and their limits. It then explains how logical block addressing replaced geometry and how translation works. The forensic sections cover CHS values in partition tables, inconsistent geometry, and supported conclusions. The practical section gives read-only commands and calculations. The advanced section covers hidden areas, virtual geometry, and research limits.

## 1. Fundamentals: Cylinders, Heads, and Sectors

### 1.1 The geometry model

A magnetic hard disk has one or more platters. Each platter has two surfaces, and each surface has a read and write head. A track is a circular path on one surface. A cylinder is the set of tracks at the same radius on all surfaces. A sector is a portion of a track. The geometry of a drive is described by three numbers: the number of cylinders, the number of heads, and the number of sectors per track. These are abbreviated as CHS, for cylinder, head, sector.

To locate data with CHS, software names a cylinder, a head, and a sector. The cylinder selects a radius, the head selects a surface, and the sector selects a position along the track. This model matched the physical layout of early drives closely. It let software choose the head and track without moving the arm unnecessarily.

### 1.2 How CHS addressing worked

A CHS address was packed into a few bytes. Traditional BIOS interfaces used a 10 bit cylinder number, an 8 bit head number, and a 6 bit sector number. Sector numbering started at one, not zero. The maximum values were 1023 cylinders, 255 heads, and 63 sectors per track. With 512 byte sectors, this produced a capacity ceiling of about 504 mebibytes, often rounded to 528 megabytes in marketing material.

This limit became a real barrier as drives grew. A series of translations and extensions raised the ceiling, but each change introduced new confusion about which geometry the operating system and BIOS agreed on. Geometry mismatches caused data loss and boot failures. The industry eventually moved to logical block addressing.

### 1.3 Logical block addressing

Logical block addressing, or LBA, numbers sectors from zero upward as a single linear sequence. The host asks for block number N, and the device translates that number into a physical location. The translation hides cylinders, heads, and sectors. LBA removed the capacity barriers of CHS and simplified software. A 48 bit LBA can address about 128 petabytes with 512 byte blocks.

The host no longer needs to know the true geometry. It still may receive geometry values from the device through identification commands, and those values may be translated to fit BIOS limits. An examiner must understand that reported geometry is a compatibility fiction in many cases, not a physical description.

### 1.4 Zone bit recording

Early drives had the same number of sectors on every track. This wasted space because outer tracks are longer than inner tracks. Zone bit recording divides the disk into zones and gives outer zones more sectors per track. The device translates LBAs into the correct cylinder, head, and sector using a zone table. The host sees a uniform sequence of blocks.

Zone bit recording means that geometry is not uniform across the disk. The number of sectors per track depends on the zone. A CHS address cannot be converted to an LBA with a single fixed formula on such a drive. The conversion requires the zone table, which is internal to the device. This is one more reason CHS values in software are approximate. See [[HDD-Architecture]].

> [!note]+ Observation and interpretation
>
> A partition table that records a CHS start of cylinder 1023 is an observation. It does not prove that the partition actually begins at that physical location. Modern systems often clamp CHS fields to maximum values and rely on LBA instead.

### 1.5 Interleaving and physical layout

Early disks rotated at a fixed speed while the host could only transfer data so quickly. Manufacturers used interleaving to arrange sectors so that consecutive logical sectors did not pass under the head before the controller was ready. A sector numbering scheme could skip positions physically to allow time between reads. The logical order therefore differed from the physical order around the track.

Modern drives buffer data and no longer need this trick, but the historical practice explains why logical order never matched physical order exactly. An examiner cannot assume that LBA 100 lies immediately after LBA 99 on the platter. The controller's translation tables decide the mapping. Interleaving is another reason geometry belongs to the device layer, not the host layer.

### 1.6 Geometry in forensic reporting

A forensic report should describe geometry values as recorded fields. It should not present them as physical facts unless device documentation supports that claim. A typical careful statement says that the MBR partition entry records a starting CHS and a starting LBA, and that analysis used the LBA value. This wording lets another examiner reproduce the work without accepting an unsupported physical claim. Reports that skip this distinction can mislead readers who assume CHS means physical location.

## 2. Technical Internals: Translation and Limits

### 2.1 The translation process

When a host asks for LBA N on a magnetic drive, the controller converts N into a physical address. It first determines which zone contains N, then derives the cylinder, head, and sector within that zone. The mapping may also account for spare sectors and remapped blocks. The host never sees these steps. A logical image contains the bytes returned for each LBA, not the physical coordinates.

```mermaid
flowchart TD
  LBA["Host requests LBA N"] --> ZONE["Controller finds zone"]
  ZONE --> GEO["Controller computes cylinder head sector"]
  GEO --> REMAP["Controller checks remap table"]
  REMAP --> HEAD["Head moves to track"]
  HEAD --> READ["Sector passes under head and is read"]
```

The diagram shows the path from logical address to bytes. The zone step and remap step are hidden from the host. They explain why physical position cannot be inferred from an LBA alone. On an SSD, the translation goes to a flash page rather than a track, which is even further from the CHS model.

### 2.2 BIOS geometry and its limits

The basic input output system, or BIOS, originally used CHS addressing to boot from a disk. BIOS geometry could differ from the physical geometry of the drive. To support larger disks, BIOS services offered translated geometry that reported fewer cylinders and more heads. The operating system and BIOS had to agree on the translation. If they disagreed, partition offsets were interpreted differently.

This history explains odd geometry values such as 255 heads. A real drive never had 255 heads. The value was chosen to fit within BIOS limits while covering the full capacity through translation. An examiner who sees 255 heads in a partition table should treat it as a compatibility value, not a physical count.

### 2.3 The capacity barriers

Several capacity barriers followed from CHS limits. The 504 mebibyte barrier came from 1024 cylinders, 16 heads, and 63 sectors. Extended CHS and LBA translation pushed the limit higher. A 2.1 gigabyte barrier came from a 24 bit sector count. A 8.4 gigabyte barrier came from another BIOS limit. Each barrier led to new conventions, and some disks were formatted with geometry that exploited a particular translation.

Old disks from these eras may have partitions whose CHS values reflect the workaround used at the time. An examiner working with legacy evidence should record the reported geometry and avoid converting CHS values with a naive formula. The LBA values are more reliable.

### 2.4 Geometry in partition tables

A classic Master Boot Record stores partition entries with both CHS and LBA values. Each entry has a starting CHS, an ending CHS, a starting LBA, and a sector count. Modern tools use the LBA values. The CHS values are often set to maximum numbers because the partition exceeds CHS range. The operating system may ignore them entirely.

This arrangement creates a forensic trap. A tool that reads CHS values and ignores LBA may report a wrong partition boundary. A tool that uses LBA will be correct. The examiner should know which field a tool uses. See [[MBR]] for the full structure of the partition table.

### 2.5 Geometry in GPT systems

A GUID Partition Table disk usually contains a protective MBR at LBA 0. The protective MBR has one partition entry that covers the whole disk or the whole addressable range. Its CHS fields are typically set to maximum values. The real partition information is in the GPT, which uses 64 bit LBAs and does not use CHS at all. An examiner who sees a single large partition in the MBR of a GPT disk should recognise the protective entry and not treat it as a real partition. See [[GPT]].

### 2.6 Physical geometry versus reported geometry

The physical geometry of a modern drive is known only to the manufacturer. It includes the number of platters, tracks per zone, and sectors per track in each zone. The reported geometry through identification commands is a compatibility view. The two may differ substantially. An examiner cannot reconstruct physical layout from reported values. Any conclusion that requires physical position must be supported by device documentation or specialist methods.

### 2.7 Why geometry values can be clamped

A CHS field has a limited range. When a partition extends beyond the largest CHS address, the operating system cannot represent its end in the field. Tools typically write the maximum value, such as cylinder 1023, head 254, sector 63. This is called clamping. The LBA fields hold the true values. A partition table with clamped CHS fields is therefore normal on large disks.

Clamping also applies to the starting CHS when a partition begins beyond the CHS range. The start LBA remains accurate. An examiner who converts the clamped CHS value to an LBA will get a wrong answer. The correct method is to ignore the CHS field and use the LBA. This is a frequent source of error when older tools are used on modern images.

## 3. Forensic Analysis: Geometry as Evidence

### 3.1 What geometry values show

Geometry values in boot records and partition tables show how a system described its disk at the time the structure was written. They can reveal that a legacy translation was in use. They can reveal that a partition exceeded CHS range and the fields were clamped. They can reveal that a protective MBR belongs to a GPT disk. Each of these is a statement about the structure, not about physical layout.

### 3.2 Inconsistent CHS and LBA values

It is common for CHS and LBA values in the same partition entry to disagree. A partition that starts at LBA 2048 may have a CHS start that translates to a different LBA. This is normal when the CHS fields have been clamped or computed under a different translation. The disagreement is not evidence of tampering by itself.

To decide whether tampering occurred, the examiner looks for other signs. A partition table with valid LBA values but nonsensical CHS values may simply reflect modern tooling. A partition table where both fields point to different plausible locations needs further investigation. File system signatures at the candidate offsets can show which field matches reality. The examiner states the observation and lists alternatives.

### 3.3 Supported and unsupported conclusions

| Observation | Supported conclusion | Unsupported conclusion |
|---|---|---|
| CHS head field reads 255 | The structure uses a translated geometry value | The drive physically had 255 heads |
| CHS fields clamped to maximum | The partition likely exceeds CHS range | The partition table was deliberately altered |
| Protective MBR with one large entry | The disk likely uses GPT | The single entry is a real user partition |
| LBA and CHS values disagree | The fields were written under different rules | One field proves fraud |

The table shows the pattern used throughout this module. Each observation supports a narrow statement. Broader claims require more evidence.

### 3.4 Alternative explanations for odd geometry

Odd geometry has several benign explanations. Legacy BIOS translation may be in use. A modern partitioning tool may have filled CHS fields with defaults. A virtual disk may present synthetic geometry. A disk may have been moved between systems with different BIOS settings. The examiner considers these before suggesting deliberate manipulation.

### 3.5 Correlation with file system structures

The most reliable way to validate a partition start is to look for a file system signature at the byte offset implied by the LBA value. If the signature is present, the LBA field is consistent with the file system. If not, the examiner checks the CHS derived offset and considers a container header or damage. This cross layer check turns geometry from a source of confusion into a useful validation tool. File system structures are covered in `05-File-System-Analysis/`.

### 3.6 Geometry and the limits of physical claims

Because modern geometry is translated, an examiner should avoid claims about physical positions. A statement such as "the file was stored on the outer tracks" cannot be supported from an image. A statement such as "the partition entry records LBA 2048" can be supported. The difference is the layer of observation. Reports should stay at the layer that was actually examined.

### 3.7 Recognizing a protective MBR

A protective MBR has a distinctive pattern. It contains a single partition entry with a type value that indicates a GUID Partition Table, and the entry starts at LBA 1 and covers nearly the whole disk. The boot code area is usually empty or contains a generic stub. An examiner who sees this pattern should conclude that the disk uses GPT and then read the GPT header at LBA 1. Treating the protective entry as a user partition would produce a false picture of the disk layout.

The CHS fields in a protective MBR are usually clamped to maximum values. They carry no useful information about the GPT partitions. The 64 bit LBA fields in the GPT are the authoritative source. This is a clear example of geometry becoming a legacy placeholder while newer structures carry the real data. See [[GPT]] for the full layout.

## 4. Practical Implementation: Geometry Inspection

### 4.1 Lab only rule

All commands below assume a prepared image or a disposable lab disk. Do not write to evidence. Use a write blocker for physical devices. Write output to a separate working directory.

> [!warning]+ Safety boundary
>
> Geometry values in an image are data. Changing drive geometry on a physical device can make data inaccessible. Never attempt it on evidence.

### 4.2 Listing geometry with fdisk

The `fdisk` list command shows disklabel type and partition starts. It is read-only.

```bash
# Purpose: display partition table and geometry information from a lab image.
# Install: util-linux provides fdisk.
# Syntax: fdisk -l <image>
fdisk -l lab.raw
```

Expected output includes the disk label type, size, heads, sectors per track, and cylinders for DOS labels, followed by partitions with start and end sectors. Interpretation uses the LBA values, not the CHS values, for offset calculations. A common error is treating the printed heads and sectors as physical facts. The limitation is that modern GPT disks may hide the protective MBR details in some output modes.

### 4.3 A Python CHS to LBA calculation

This example converts a CHS triple to an LBA using a stated geometry. It is illustrative and read-only.

```python
# Objective: convert a CHS address to an LBA with a stated geometry.
# Dependencies: Python 3 standard library only.
# Install: use the system Python 3 package.

def chs_to_lba(c: int, h: int, s: int, heads: int, sectors: int) -> int:
    """Convert cylinder, head, sector to LBA under a fixed geometry."""
    if not (0 <= h < heads and 1 <= s <= sectors):
        raise ValueError("CHS value outside geometry")
    return (c * heads + h) * sectors + (s - 1)

print(chs_to_lba(0, 0, 1, 255, 63))
print(chs_to_lba(0, 0, 2048, 255, 63))
```

The function validates the head and sector ranges. Sector numbering starts at one, so the formula subtracts one. The second call uses a sector value beyond the geometry and raises an error, illustrating why CHS cannot express large LBAs. Error handling uses exceptions. The evidence-integrity implication is that the function only computes values. Validation status: NOT_TESTED.

### 4.4 Reading partition entries in Python

This example reads the first MBR partition entry from an image and prints its fields. It is read-only.

```python
# Objective: parse the first MBR partition entry from a raw image.
# Dependencies: Python 3 standard library only.
# Install: use the system Python 3 package.
from pathlib import Path
import struct

with Path("lab.raw").open("rb") as handle:
    sector = handle.read(512)
entry = sector[446:462]
status = entry[0]
start_chs = entry[1:4]
part_type = entry[4]
end_chs = entry[5:8]
start_lba, count = struct.unpack_from("<II", entry, 8)
print("status", status, "type", hex(part_type))
print("start CHS", start_chs.hex(), "end CHS", end_chs.hex())
print("start LBA", start_lba, "sector count", count)
```

The partition entry begins at byte offset 446 in a 512 byte boot sector. The starting LBA and sector count are stored as little endian 32 bit integers. The CHS fields are three bytes each. Interpretation prefers the LBA values. Error handling should catch `FileNotFoundError` and short reads. Validation status: NOT_TESTED.

### 4.5 Windows partition offset listing

On a lab Windows system, PowerShell can list partition offsets.

```powershell
# Purpose: list partition offsets and sizes on a lab disk.
# Install: built into modern Windows PowerShell.
Get-Partition -DiskNumber 0 |
  Select-Object PartitionNumber,Offset,Size
```

Expected output shows byte offsets. Interpretation divides offsets by the logical sector size to obtain LBAs. A common error is forgetting that offsets are in bytes. The limitation is that virtual disks may present synthetic geometry.

## 5. Advanced: Hidden Areas and Virtual Geometry

### 5.1 Host protected areas and geometry

A host protected area, or HPA, hides a region at the end of a drive by reporting a smaller capacity. The drive still physically contains the hidden region. A logical image taken through the normal interface does not include it. Detecting an HPA requires comparing reported capacity with native capacity using documented read-only commands. A device configuration overlay, or DCO, can also change reported geometry. Changing either on evidence is dangerous. See [[Hidden-Data]].

### 5.2 Virtual disk geometry

Virtual disks present geometry chosen by the hypervisor or the image format. A virtual machine may see 255 heads and 63 sectors per track even though no physical disk has those values. The virtual disk file may be raw or in a container format with metadata. The examiner records the virtual disk format and the guest reported geometry. Physical host layout is not observable from the guest image.

### 5.3 Geometry in legacy evidence

Legacy disks may have been formatted under unusual translations. An examiner may encounter partitions that start at CHS values that do not match the LBA under any simple geometry. The correct approach is to trust the LBA field and validate with file system signatures. The CHS values are recorded as historical data. A claim about the original BIOS settings requires independent evidence, such as configuration notes.

### 5.4 SSDs and the geometry fiction

An SSD has no cylinders, heads, or tracks. It still reports geometry values through compatibility commands because legacy software expects them. The values are entirely synthetic. A forensic conclusion based on those values would be meaningless. The examiner records that the device is an SSD and treats CHS data as a compatibility artifact only. See [[SSD-Architecture]].

### 5.5 Research and standards

Geometry standards are legacy topics, but old evidence remains. Examiners rely on interface specifications, vendor documentation, and professional guidance. NIST SP 800-86 from August 2006 is old and should be read as historical guidance. SWGDE and ENFSI publish practice guidance, and DFRWS publishes research. Verify claims about a specific legacy device against current official documentation.

### 5.6 Reporting geometry limits

A report that discusses geometry should state whether the values came from an image structure or from a device query. It should state that reported geometry may be translated and that physical layout is not implied. This short statement prevents a reader from drawing physical conclusions from compatibility numbers. It is a small but important application of the rule that findings must stay within the layer of observation.

### 5.7 Geometry and imaging completeness

A reported geometry can help check whether an acquisition is complete. The number of logical blocks reported by the device, multiplied by the logical block size, gives the expected image size. If the image is smaller, sectors are missing. If it is larger, a container header may be present. This check uses the logical block count rather than CHS values, which are too limited on large disks. Recording the expected size at acquisition time makes the check possible later, when the original device is no longer available.

## 6. Common Mistakes and Misconceptions

- Treating reported heads and sectors as physical facts.
- Using CHS values instead of LBA for offset calculations.
- Believing that a CHS and LBA mismatch proves tampering.
- Misreading a protective MBR entry as a user partition.
- Assuming sectors are numbered from zero in CHS.
- Making physical position claims from logical addresses.
- Ignoring hidden areas when comparing reported and native capacity.

## 7. How This Note Fits the Module

This note explains the geometry layer. [[Logical-and-Physical-Sectors]] and [[Sector-Size]] cover addressing units. [[MBR]] and [[Partition-Tables]] contain CHS fields. [[GPT]] uses LBAs only. [[Hidden-Data]] covers areas outside reported capacity. Cross-domain background on legacy hardware appears in `02-System-Security/`.

## 8. Summary

Disk geometry describes a magnetic disk as cylinders, heads, and sectors. CHS addressing had capacity limits that led to translation schemes and eventually to logical block addressing. Modern reported geometry is a compatibility view, not a physical description. Partition tables still contain CHS fields, often clamped or inconsistent with LBA values. The examiner uses LBA values for arithmetic, validates with file system signatures, and avoids claims about physical position. Geometry is useful as historical evidence, not as a map of the medium.

For practical work, the main habit is to record geometry fields exactly as they appear and then state which field was used for any calculation. A CHS value that looks strange is recorded rather than silently corrected. A later examiner can then decide whether the value reflects clamping, a legacy translation, or a genuine anomaly. Preserving the raw field keeps the evidence available even when the current interpretation changes.

## References

- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) - National Institute of Standards and Technology. August 2006. Historical guidance. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) - Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [ENFSI](https://enfsi.eu/) - European Network of Forensic Science Institutes. Accessed 2026-11-27.
- [DFRWS](https://dfrws.org/) - Digital Forensics Research Workshop. Accessed 2026-11-27.
- [Linux fdisk man page](https://man7.org/linux/man-pages/man8/fdisk.8.html) - Linux man-pages project. Accessed 2026-11-27.
- [The Sleuth Kit Documentation](https://www.sleuthkit.org/sleuthkit/docs.php) - Brian Carrier. Accessed 2026-11-27.
- [ATA Storage Interface Specifications](https://www.t13.org/) - INCITS Technical Committee T13. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) - National Institute of Standards and Technology. Accessed 2026-11-27.
