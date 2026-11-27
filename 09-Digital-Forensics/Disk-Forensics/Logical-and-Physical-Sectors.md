---
title: Logical and Physical Sectors
aliases:
  - Logical Sectors vs Physical Sectors
  - Logical Block Addressing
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

# Logical and Physical Sectors

> [!info]+ Key idea
>
> A logical sector is the unit of data that the host addresses, while a physical sector is what the device actually stores. Modern drives often expose 512 byte logical blocks over 4096 byte physical sectors, and confusing the two causes alignment errors and wrong offset calculations during analysis.

The words sector and block appear throughout disk forensics. They are often used as if they mean the same thing, but the distinction matters. A physical sector is a real region on the storage medium. A logical sector, more precisely a logical block, is a numbered unit that the host asks for. The device translates between them. This note explains both layers and the forensic consequences of the gap between them.

The note follows the five-level structure of the module. It begins with definitions and the history of addressing. It then explains sector formats, 512 byte emulation, and alignment. The forensic section shows how address assumptions affect offsets, carving, and image interpretation. The practical section gives safe commands and code. The advanced section covers protection information, variable block sizes, and the limits of address based reasoning.

## 1. Fundamentals: Sectors and Addresses

### 1.1 Definition of a sector

A sector is a fixed size unit of storage that a device can read or write. The word comes from magnetic disks, where a sector is a wedge shaped part of a track. In modern use it often means the smallest unit the host can address through a read or write command. On most devices that unit is 512 bytes or 4096 bytes.

A logical block address, or LBA, is a number that identifies one such unit. Numbering starts at zero and increases by one for each block. The device translates each LBA into a physical location. The host never needs to know where the bytes physically sit. This abstraction is called logical block addressing, and it replaced older geometry based addressing.

### 1.2 Cylinder head sector addressing

Before logical block addressing, software described a location with three numbers: cylinder, head, and sector, often shortened to CHS. A cylinder was a stack of tracks at the same radius. A head number selected a platter surface. A sector number selected a position on the track. The numbers were limited by the number of bits available in commands, which caused capacity barriers.

Logical block addressing solved the problem by using a single increasing number. The device firmware converts that number into cylinder, head, and sector internally, or into a flash page location. CHS survives in some boot structures and legacy tools. An examiner may see CHS values in an MBR partition table even though the operating system uses LBAs. See [[MBR]] and [[Disk-Geometry]].

### 1.3 Logical and physical sector sizes

For decades the logical sector size was 512 bytes. Newer drives use physical sectors of 4096 bytes. To keep compatibility with software that assumes 512 byte blocks, many drives offer 512 byte emulation, written as 512e. The drive physically works with 4096 byte sectors but presents eight 512 byte logical blocks to the host. A drive that exposes 4096 byte logical blocks directly is called 4Kn, meaning native 4096 byte blocks.

The difference matters because a host write of one 512 byte logical block on a 512e drive requires the device to read a full 4096 byte physical sector, change part of it, and write it back. The device also needs to keep track of which parts are valid. This internal read modify write cycle is invisible to the host but affects performance and behaviour.

### 1.4 Why the distinction matters to forensics

An examiner uses sector and block numbers to calculate byte offsets. If the image uses 512 byte logical blocks, LBA 2048 begins at byte 2048 multiplied by 512. If a tool assumes 4096 byte blocks, the same LBA maps to a different offset. A wrong assumption shifts every subsequent calculation. Partition boundaries, boot sectors, and carved files all land at wrong positions.

The examiner records the logical sector size before doing offset arithmetic. When a 512e drive is imaged through its logical interface, the image contains 512 byte blocks. The physical 4096 byte sector size is not visible in the image. A tool that inspects the raw image will see the logical layout, not the device's internal sectors.

> [!note]+ Observation and interpretation
>
> Observing that a volume begins at LBA 2048 is a fact. Converting that to a byte offset requires knowing the logical block size. The conversion is a calculation based on an assumption, not a direct observation.

### 1.5 A short history of sector sizes

The 512 byte sector size was not inevitable. Early magnetic disks used many different sizes, and some systems addressed individual words rather than sectors. The 512 byte convention became widespread because it balanced storage overhead with the needs of early file systems and boot code. It was then copied into interfaces and standards, which made it difficult to change.

When drive capacity grew, engineers wanted larger sectors to improve error correction and reduce overhead. The industry introduced 4096 byte physical sectors but kept 512 byte logical blocks for compatibility. This transition is still in progress. An examiner working across devices from different years may encounter native 512 byte drives, 512e drives, and 4Kn drives in the same case. Recording the size for each device avoids a class of calculation errors.

### 1.6 Blocks in file systems and memory

The word block also appears in file system and memory contexts. A file system block is the unit of allocation within a file system, commonly 1024, 2048, or 4096 bytes. It is chosen when the file system is created and is recorded in its superblock. A memory page is a unit of virtual memory, commonly 4096 bytes. None of these must equal the device logical sector size.

This matters because a tool may report a block number in file system terms while another tool reports an LBA in device terms. The examiner must know which layer a number belongs to before converting it. A file system block number can be translated to an LBA using the file system's geometry, but the two number spaces are not the same. See `05-File-System-Analysis/` for file system allocation units.

## 2. Technical Internals: Sector Structure and Alignment

### 2.1 Classic magnetic sector layout

A classic magnetic sector had several parts. A header or address field identified the track and sector. A data field held the user bytes. Error correction codes followed the data so the drive could repair small read errors. Gaps separated the fields to allow timing variation between rotations. The user saw only the data field. The other parts were consumed by the drive.

Modern drives keep the idea of error correction and addressing but no longer expose the old physical layout. A logical image contains user data bytes only. Sector headers and error correction codes are not present in a normal logical image. This is why an image is not the same as a physical copy of the platter surface.

### 2.2 The 512 byte convention

The 512 byte size became a standard because it matched early disk formats and software assumptions. Boot code, partition tables, and many file system structures were designed around it. A Master Boot Record occupies one 512 byte sector. A GUID Partition Table header occupies LBA 1, and its partition entries occupy following sectors. Changing the logical block size would break these assumptions, which is why emulation exists.

The convention also shapes carving tools. Many signatures are searched at sector boundaries. A tool that assumes 512 byte alignment may miss a file that begins at an unaligned offset. The examiner should understand the assumption behind each tool result.

### 2.3 Advanced format and 4096 byte physical sectors

Advanced format drives use 4096 byte physical sectors. The larger sector improves error correction efficiency and increases capacity, because less space is spent on headers and gaps. For compatibility, most consumer drives translate to 512 byte logical blocks. Enterprise drives may expose native 4096 byte blocks.

```mermaid
flowchart TD
  HOST["Host writes LBA 1000 of 512 bytes"] --> TRANS["512e translation layer"]
  TRANS --> READ["Read full 4096 byte physical sector"]
  READ --> MERGE["Merge changed 512 byte part"]
  MERGE --> WRITE["Write physical sector back"]
  WRITE --> MAP["Update internal validity map"]
```

The diagram shows why a small host write is expensive on a 512e drive. The device must read the whole physical sector, merge the change, write it back, and remember which parts are current. An examiner who assumes that a single 512 byte write touched only 512 physical bytes is wrong. The physical footprint is a full 4096 byte sector.

### 2.4 Partition alignment

Partition alignment describes where a partition starts relative to physical sector boundaries. If a partition begins at an LBA that is not a multiple of the physical sector size in logical blocks, file system writes may straddle two physical sectors. On a 512e drive with 4096 byte physical sectors, a partition starting at LBA 63 is misaligned because 63 is not a multiple of eight. Modern tools align partitions to LBA 2048, which is a multiple of both 8 and 2048.

Misalignment affects performance and can affect forensic interpretation. A write that the file system considers one block may touch two physical sectors. The device may relocate parts of the write. The logical view still looks normal. The examiner records the partition start LBA and checks whether it is aligned. See [[Partition-Tables]].

### 2.5 Logical block size reporting

The logical and physical block sizes can be queried through device commands. On Linux, the `lsblk` command reports both values in the `LOGICAL` and `PHYSICAL` columns. On an image file, the examiner cannot query the original device. The size must come from acquisition notes or from structures inside the image. Some file systems record a block size, but that is a file system block, not necessarily a device sector.

The examiner must not confuse these three sizes: device logical sector, device physical sector, and file system block. They are set by different layers and may differ. A clear record prevents wrong conversions.

### 2.6 Error correction and stored bytes

A magnetic sector historically included error correction bytes that were not part of the user data. Modern drives still compute error correction but store it internally. When the host reads a logical block, it receives only the user bytes. The error correction information is consumed by the controller. A logical image therefore does not include error correction codes for each sector.

This has a forensic consequence. A bit error in the image reflects a value the controller could not repair, not raw magnetic noise. The examiner cannot use the image to study the physical quality of the medium. Self monitoring data is a separate source for that question. The image is a record of the host view, which is the correct basis for file system analysis.

## 3. Forensic Analysis: Offsets, Evidence, and Limits

### 3.1 Offset arithmetic

Most disk analysis depends on converting addresses to byte offsets. The basic formula is offset equals LBA multiplied by logical sector size. For a 512 byte logical image, LBA 2048 is at byte 1048576. For a 4096 byte logical image, the same LBA is at byte 8388608. The examiner states the sector size used for every conversion.

Errors in this step propagate. A partition table entry that points to LBA 2048 will appear at the wrong byte if the size is wrong. A carved file located at a byte offset will be reported at the wrong LBA. Cross checking with known structures, such as the partition table or boot sector, helps catch the error.

### 3.2 Evidence at sector boundaries

Many forensic structures sit at fixed LBAs. A protective MBR occupies LBA 0. A GPT header occupies LBA 1. A file system superblock or boot sector may occupy a known LBA near the partition start. Examiners check these locations early to confirm that the image is complete and correctly interpreted.

If the image begins with a boot signature and valid partition entries, the LBA 0 assumption is supported. If the first bytes look like random data, the image may be encrypted, offset, or damaged. Each possibility has a different response. The examiner does not guess. The examiner tests the assumption against known structures.

### 3.3 Supported and unsupported conclusions

| Observation | Supported conclusion | Unsupported conclusion |
|---|---|---|
| Boot signature at bytes 510 and 511 | The first 512 bytes contain an MBR style signature | That the partition table is valid |
| Partition starts at LBA 2048 | The partition entry records that start | That the device physical sector is 4096 bytes |
| Logical size reported as 512 | The host exposed 512 byte blocks | That the physical medium uses 512 byte sectors |
| File signature at a byte offset | A file like structure begins there | That a file system created it at that location |

The table shows how a correct observation can still lead to an unsupported claim. Device facts and image facts belong to different layers.

### 3.4 Alternative explanations for unexpected layouts

An unexpected layout may have several causes. The image may be from a device with a non standard logical block size. The acquisition may have applied an offset. The disk may use a protective MBR that looks like one large partition. The partition table may be damaged. The examiner lists these alternatives and checks known structures to narrow them. When uncertainty remains, it is stated.

### 3.5 Correlation with file system and partition evidence

Logical sector assumptions can be checked against higher layers. A partition table entry gives a start LBA. A file system superblock at that LBA should contain a valid signature. If the signature appears at the expected byte offset, the sector size assumption is supported. If it appears at twice the expected offset, the assumption may be wrong. This cross layer check is a reliable way to validate offset arithmetic before deeper analysis.

### 3.6 An illustrative offset error

Consider an image from an unknown device. An examiner assumes 512 byte logical blocks and checks the partition table at byte offset 446 of the first sector. The entries look invalid. The same table is then examined assuming 4096 byte logical blocks. The structures appear at four times the byte offset and still do not fit. A third possibility is that the image has an offset prefix, such as a header added by an acquisition tool. Checking the file signature and the tool documentation resolves the question.

This example is illustrative, not captured output. It shows why an examiner verifies assumptions instead of accepting the first result. A single wrong assumption can make valid data look corrupt. The habit of cross checking known structures protects the analysis from that error.

## 4. Practical Implementation: Safe Sector Inspection

### 4.1 Lab only rule

All commands below assume a prepared image or a disposable lab disk. Do not write to evidence. Use a write blocker for physical devices. Write output to a separate working directory.

> [!warning]+ Safety boundary
>
> Commands that read sectors are safe when used on images. Commands that write sectors can destroy data. Never run a write command against evidence.

### 4.2 Reading block sizes on a lab device

The `lsblk` command reports logical and physical block sizes. It is read-only.

```bash
# Purpose: report logical and physical sector sizes of a lab device.
# Install: util-linux provides lsblk.
# Syntax: lsblk -o NAME,LOGICAL,PHYSICAL /dev/sdX
lsblk -o NAME,LOGICAL,PHYSICAL /dev/sdX
```

Expected output shows two numbers. A common result is 512 logical and 4096 physical, which indicates a 512e drive. Interpretation records both values. A common error is reading the values from a partition rather than the whole device. The limitation is that USB bridges may report incorrect values.

### 4.3 Extracting a sector read-only with dd

The `dd` utility can copy a single sector from an image to standard output. The following example is read-only with respect to the image.

```bash
# Purpose: print the first 512 bytes of an image as hexadecimal.
# Install: coreutils provides dd and xxd on most Linux systems.
# Syntax: dd if=<image> bs=512 count=1 status=none | xxd
dd if=lab.raw bs=512 count=1 status=none | xxd
```

The `if` flag names the input file. The `bs` flag sets the block size to 512. The `count` flag limits the copy to one block. The `status=none` flag suppresses progress text. Expected output is a hex dump of the first sector. Interpretation looks for the `55 aa` signature at the end. A common error is reversing input and output files, which would overwrite the image. Always check the `if` and `of` flags before pressing enter. See [[Disk-Imaging]] for safe acquisition.

### 4.4 A Python LBA to offset converter

This example converts logical block addresses to byte offsets with an explicit sector size. It is read-only.

```python
# Objective: convert LBAs to byte offsets with a stated sector size.
# Dependencies: Python 3 standard library only.
# Install: use the system Python 3 package.

def lba_to_offset(lba: int, logical_sector_size: int) -> int:
    """Return the byte offset of a logical block address."""
    if lba < 0:
        raise ValueError("LBA cannot be negative")
    if logical_sector_size not in (512, 4096):
        raise ValueError("unexpected logical sector size")
    return lba * logical_sector_size

for lba in (0, 1, 2048):
    print(lba, lba_to_offset(lba, 512))
```

The function validates both inputs before multiplying. Error handling uses exceptions for invalid values. The evidence-integrity implication is that the function performs no input or output beyond printing. Validation status: NOT_TESTED.

### 4.5 PowerShell byte offset calculation

On a lab Windows system, PowerShell can perform the same conversion.

```powershell
# Purpose: convert an LBA to a byte offset with a stated sector size.
# Install: built into Windows PowerShell.
$Lba = 2048
$SectorSize = 512
"Offset: $($Lba * $SectorSize)"
```

Expected output is the decimal byte offset. Interpretation uses the result to seek in an image. A common error is using the physical sector size instead of the logical one. The limitation is that the command does not inspect any device; it only performs arithmetic.

## 5. Advanced: Protection Information and Variable Blocks

### 5.1 Sector protection information

Enterprise storage may use extra bytes per sector for protection information, often called data integrity field or data integrity extension. A 512 byte data field becomes 520 bytes with eight extra bytes, or 528 bytes with sixteen. The extra bytes hold a checksum, a logical block guard, and a reference tag. The host or device checks them to detect misdirected writes and corrupted data.

A forensic image taken through a host interface normally contains only the 512 byte data fields. The protection bytes are stripped. An examiner who reads raw sectors from enterprise media may see 520 or 528 byte blocks. The block size must be confirmed before parsing. This is uncommon in consumer casework but relevant in server environments.

### 5.2 Variable and large block sizes

Some modern devices support variable block sizes or large blocks beyond 4096 bytes. Object storage interfaces may expose even larger units. The logical block interface adapts, but the examiner must record what the device actually reported. An assumption of 512 bytes is no longer safe in every case. The acquisition tool's documentation should state the block size it used.

### 5.3 Device encryption and sector view

A self encrypting drive may encrypt each logical block independently with a tweak that depends on its address. The host sees plaintext with the key and random data without it. The logical sector structure survives because encryption does not change block boundaries. An examiner can still identify partition structures at expected LBAs if the key is available. Without the key, the same LBAs contain high entropy data. See [[Encrypted-Volumes]].

### 5.4 The limit of address based reasoning

Logical addresses describe the host's view at a point in time. They do not describe physical history. On an SSD, the same LBA may have been stored in many physical pages. On an HDD, remapping may have moved a logical block to a spare area. An examiner cannot infer when data was written from its logical address alone. Timestamps in file system metadata are a different source and have their own limits.

### 5.5 Research and standards

Block sizes and addressing standards continue to evolve. Examiners rely on official interface specifications, vendor documentation, and professional guidance. NIST SP 800-86 from August 2006 is old and should be read as historical guidance. SWGDE and ENFSI publish practice guidance, and DFRWS publishes research. Verify block size claims against current official documentation for the device family.

### 5.6 Offset prefixes and image containers

Some forensic image formats add a header before the raw disk bytes. An examiner who opens such a file as a raw image will find the partition table at an unexpected offset. The correct approach is to use a tool that understands the format, or to identify the header and add its length to every offset. A raw image has no such header. The distinction between raw and container formats is covered in [[Raw-Images]], [[E01-Expert-Witness-Format]], and [[AFF-and-AFF4-Concepts]].

The examiner records whether an image is raw or contained, and notes any offset applied during analysis. A carved file found at a byte offset in a container must be reported in the coordinate system of the disk, not the file, so that another examiner can find it. Converting between the two is a simple addition, but only if the header length is known. This is another place where a documented assumption matters.

## 6. Common Mistakes and Misconceptions

- Confusing logical sector size with physical sector size.
- Confusing device sectors with file system blocks.
- Assuming every logical sector is 512 bytes.
- Forgetting that a 512e write touches a full 4096 byte physical sector.
- Reversing input and output files in a `dd` command.
- Treating a partition start LBA as proof of a physical sector size.
- Inferring write time from a logical address.

## 7. How This Note Fits the Module

This note explains addressing units. [[Sector-Size]] covers sector size transitions in more depth. [[Disk-Geometry]] explains the historical geometry layer. [[Partition-Tables]], [[MBR]], and [[GPT]] use LBAs to define partitions. [[File-Carving]] depends on correct offset assumptions. [[Hidden-Data]] covers areas outside the reported address range.

## 8. Summary

A logical sector is a numbered unit that the host addresses. A physical sector is what the device stores. Most modern drives expose 512 byte logical blocks over 4096 byte physical sectors. The translation affects writes, alignment, and performance. For forensics, the logical sector size is required for every offset calculation. The examiner records it, cross checks known structures, and avoids claims that go beyond the host view. Logical addresses do not reveal physical history or write time.

A final practical point concerns reporting. When a report states a byte offset, it should also state the logical sector size and the address used to derive it. A reader who knows both can recalculate the value without guessing. When a report states a physical sector size, it should name the source of that value, such as an acquisition record. These small details make the difference between a finding that can be checked and one that must be trusted. The discipline of stating assumptions is more important than the arithmetic itself.

## References

- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) - National Institute of Standards and Technology. August 2006. Historical guidance. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) - Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [ENFSI](https://enfsi.eu/) - European Network of Forensic Science Institutes. Accessed 2026-11-27.
- [DFRWS](https://dfrws.org/) - Digital Forensics Research Workshop. Accessed 2026-11-27.
- [Linux lsblk man page](https://man7.org/linux/man-pages/man8/lsblk.8.html) - Linux man-pages project. Accessed 2026-11-27.
- [GNU dd invocation](https://www.gnu.org/software/coreutils/manual/html_node/dd-invocation.html) - GNU Project. Accessed 2026-11-27.
- [The Sleuth Kit Documentation](https://www.sleuthkit.org/sleuthkit/docs.php) - Brian Carrier. Accessed 2026-11-27.
- [ATA Storage Interface Specifications](https://www.t13.org/) - INCITS Technical Committee T13. Accessed 2026-11-27.
