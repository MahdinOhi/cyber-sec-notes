---
title: Mobile Storage
aliases:
  - Mobile Flash Storage
  - Smartphone Storage Fundamentals
tags:
  - digital-forensics
  - mobile-forensics
  - storage
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Module 09
difficulty: intermediate
---

# Mobile Storage

> [!info]+ Key idea
>
> Mobile devices store data in flash memory managed by a controller that hides the physical location of each logical block. Wear leveling, garbage collection, and TRIM make deleted data recovery far less reliable than on magnetic disks, and hardware keys often make raw storage unreadable.

Storage is the physical home of almost all non-volatile evidence on a phone. It holds the operating system, applications, databases, media, logs, and encryption metadata. Understanding how it works explains two things that surprise new examiners. First, a file that was deleted may already be gone at the physical level. Second, a bit-for-bit copy of the storage may be useless because the bytes are encrypted. This note describes flash storage, the controller layer, file system interaction, and the forensic consequences. File system structures are covered in [[Mobile-File-Systems]] and encryption in [[Encryption-Mobile]].

## Fundamentals

### Definition and Purpose

Mobile storage is non-volatile memory inside a mobile device that keeps data when power is removed. Most devices use NAND flash memory. The storage is packaged with a controller that manages the flash. The operating system sees a block device with logical addresses. It does not see the physical flash cells.

This separation of logical and physical addresses is the key fact. The operating system writes to logical block addresses. The controller translates each logical address to a physical page. The translation can change over time even when the logical address stays the same.

### Why Storage Knowledge Matters

An examiner who treats phone storage like a hard disk will make errors. On a hard disk, overwriting a file often leaves an older copy in place until the same sector is reused. On flash storage, the controller may erase old copies during normal operation. Recovering deleted photographs from a phone is therefore much less reliable than recovering them from a desktop hard disk.

Storage knowledge also explains acquisition limits. A physical copy of the storage chip can be made in a laboratory, but if the chip is paired with a key held in the processor, the copy is ciphertext. Knowing this before the attempt avoids wasted effort and avoids damaging evidence.

### Historical Background

Early mobile phones used small amounts of NOR or NAND flash with a simple controller. Contacts, calls, and messages were stored in vendor-specific formats. An examiner could often read the whole chip and find deleted records. The storage was small enough that a complete copy was practical.

Smartphones increased storage capacity by orders of magnitude. eMMC became common because it packaged flash and a controller behind a standard interface. The controller brought wear leveling and garbage collection, which improved reliability but changed the forensic picture. Deleted data became less durable.

The next change was encryption. Full disk encryption appeared first, followed by file-based encryption on Android and per-file Data Protection on iOS. The storage chip no longer held interpretable user data by itself. Acquisition shifted from physical copies to logical and backup methods. SP 800-101 Revision 1, published in 2014, describes a world in transition. It is still the published NIST guide, but modern devices require additional current sources.

A student should read this history as a warning. A method described in an old article may have been correct for its time and useless today. Always match the method to the device model and OS version.

### Key Terms

- NAND flash is a type of non-volatile memory that stores data in cells arranged in pages and blocks.
- Page is the smallest unit that can be programmed in flash memory.
- Block is a group of pages and is the smallest unit that can be erased.
- Flash translation layer, shortened to FTL, maps logical block addresses to physical pages.
- Wear leveling spreads writes across blocks to extend the life of the memory.
- Garbage collection reclaims blocks that contain stale pages.
- TRIM is a command that tells the controller that logical blocks are no longer in use.
- eMMC is an embedded storage standard that packages flash and a controller together.
- UFS is a newer high-speed embedded storage standard.
- Raw image is a file that contains the bytes of storage in order.
- Unallocated space is storage that the file system does not currently assign to a file.

### Storage Types in Mobile Devices

| Storage type | Where it appears | Forensic relevance |
|---|---|---|
| eMMC | Older and mid-range phones | Controller behavior limits deleted data recovery |
| UFS | Many current phones | Faster, still uses a translation layer |
| Removable microSD | Some phones and cameras | Can be imaged separately with a write blocker |
| Embedded flash on wearable | Watches and small devices | Often paired with the host device |
| RAM | All devices | Volatile; holds keys and decrypted pages |

Removable media is the easiest case. A microSD card can be removed, write blocked, and imaged with standard disk tools. Embedded storage is harder because it is soldered and controlled by the device.

## Technical Internals

### NAND Flash Organization

NAND flash stores bits in transistor cells. Cells are grouped into pages, and pages are grouped into blocks. A common page size is a few kilobytes, and a block contains many pages. The exact geometry depends on the chip.

Flash has three important properties.

1. A page can be programmed only when it is erased.
2. Erasure happens at block granularity, not page granularity.
3. Each block can be erased only a limited number of times before it wears out.

These properties force the controller to use indirect mapping. When the operating system updates a logical block, the controller writes the new data to a different physical page. It marks the old page as stale. Later, garbage collection copies the valid pages out of a block and erases the whole block.

### The Flash Translation Layer

The FTL maintains a map from logical addresses to physical pages. The map itself is stored on the flash and updated as data changes. When a logical block is written, the FTL allocates a fresh physical page and updates the map. The old physical page becomes stale.

Forensic consequence: a logical block image does not show the history of writes to that logical address. The history may exist as stale pages until garbage collection removes them. Because the examiner cannot see the FTL map outside the device, a physical dump of raw NAND may not be reassembled into a meaningful file system without the controller's mapping data.

### Wear Leveling

Wear leveling prevents a few blocks from wearing out faster than others. Dynamic wear leveling uses blocks that are free. Static wear leveling also moves cold data that rarely changes, so that heavily used blocks can rest. The controller decides when to move data.

A file that never changes may therefore be moved to a new physical location. An examiner who expects a fixed physical address will not find it. Wear leveling also means that an old copy of a file may survive in a block that the file system no longer references, but only until garbage collection reclaims it.

### Garbage Collection and TRIM

Garbage collection runs when the controller needs free blocks. It identifies blocks with stale pages, copies the remaining valid pages elsewhere, and erases the block. This can happen during normal use, often when the device is idle and charging.

TRIM is a command from the operating system. It tells the controller which logical blocks the file system no longer needs. The controller can then erase those blocks early. TRIM improves performance and extends life. It also destroys deleted data quickly. On many modern devices, a deleted photograph may be unrecoverable within hours or days.

The examiner must not promise deleted data recovery on flash storage. The correct statement is that recovery depends on controller behavior, elapsed time, and device activity, and that it may be impossible.

### eMMC and UFS Controllers

eMMC and UFS are standard interfaces. Both include a controller and flash in one package. The host operating system sends commands to the controller and reads logical blocks. The controller hides the flash details.

Modern devices may bind the storage to the processor. A hardware key can be used to encrypt data before it reaches the flash. Reading the chip in an external reader then produces encrypted bytes. This is a major reason physical acquisition has declined in importance.

### Comparison with Desktop Storage

Desktop solid-state drives and phone storage share the same underlying technology, but they differ in packaging and control.

| Property | Desktop SSD | Phone eMMC or UFS |
|---|---|---|
| Interface | SATA, NVMe, or PCIe | Embedded bus standard |
| Controller visibility | Often exposes standard health commands | Vendor-specific or hidden |
| Encryption | Optional software or controller encryption | Usually enabled by default with device keys |
| Physical removal | Straightforward | Soldered and often paired |
| TRIM behavior | Standard command support | Controlled by the device stack |

The forensic consequence is that desktop imaging habits do not transfer directly. A write blocker works on a removable card but not on a soldered chip. A controller health command on a desktop SSD may have no equivalent on a phone. The examiner matches the tool to the interface.

### Interaction with File Systems

The file system organizes logical blocks into files and directories. Android commonly uses ext4 or F2FS for user data. iOS uses APFS. The file system writes metadata such as inodes, allocation bitmaps, and journals. Those structures are described in [[Mobile-File-Systems]].

The file system and the controller have different views. The file system believes a deleted file's blocks are free. The controller may already have erased the physical pages, or may still hold stale copies. The examiner cannot observe the controller view through normal interfaces. This gap explains why file carving on a phone often produces fewer results than on a disk image.

### File System Metadata and Its Meaning

The file system writes metadata that survives normal use. Common structures include allocation tables or bitmaps that mark which blocks are in use, inode-like records that hold size and timestamps, and journals that record recent changes. On ext4, block groups and inode tables organize metadata. On APFS, objects and checkpoints serve a similar role.

Each structure has a forensic meaning and a limit. An allocation bitmap shows current assignment, not past assignment. An inode timestamp shows when the file system updated a field, not necessarily when a user acted. A journal records a transaction that the file system performed, not the reason for it. An examiner who reads these structures must keep the recorded value separate from the human story.

Metadata is also volatile in a practical sense. A file system may delay writes to improve performance. A sudden power loss can leave metadata inconsistent with file data. The examiner records the acquisition method and whether the device was powered on, because those facts affect which metadata views are available.

### Device Health and Wear Reporting

Some devices expose storage health information through vendor interfaces or diagnostic commands. Reported values may include erase counts, bad block counts, and estimated remaining life. These are controller reports, not direct measurements of flash cells.

A high erase count can indicate heavy use. It does not show what data was written. A low count does not prove that data was not removed, because wear leveling distributes writes. Health reporting is useful as context for a storage condition, not as evidence of user behavior.

### Encryption at the Storage Layer

Most modern devices encrypt user data. There are two broad models.

- Full disk encryption protects the whole user data partition with one key.
- File-based encryption protects different files with different keys.

Android moved toward file-based encryption from Android 7.0. iOS uses per-file keys through Data Protection. In both cases, the encryption happens above the storage controller. A raw copy of the storage therefore contains ciphertext. The key material lives in a secure processor or in a keybag unlocked by the passcode.

The forensic view has three levels.

1. Raw storage bytes are ciphertext and are not interpretable.
2. A decrypted logical block view may be obtained when the operating system is unlocked.
3. A file-level view may be obtained through a backup or logical acquisition.

Each level loses some low-level information but gains interpretable content. The examiner records which level was collected.

### Partitions and Logical Volumes

The storage is divided into partitions. Android devices commonly have boot, system, vendor, data, cache, and recovery partitions. Newer devices use a super partition with dynamic logical partitions. iOS devices use APFS containers with separate system and user data volumes.

Partition boundaries are metadata. On a logical acquisition those boundaries are reported by the operating system. On a raw image they must be parsed. Encryption can hide the content while leaving the partition table visible.

## Forensic Analysis

### Observable Evidence

Storage-level evidence includes the following.

- Partition layout and sizes.
- File system type and metadata.
- Allocated and unallocated space.
- Deleted file remnants in free space.
- File system journals and logs.
- Encryption metadata such as keybags or footers.
- Wear indicators reported by device health interfaces.

Most of these are visible only in a decrypted view. A physical image of encrypted storage still shows partition boundaries and perhaps a small unencrypted region for boot code.

### Deleted Data Recovery

Deleted data recovery on flash storage is uncertain. The process usually follows these steps.

1. Acquire a decrypted image or file set.
2. Identify unallocated space from file system metadata.
3. Carve for file signatures in that space.
4. Verify each candidate against the file format and content.
5. Report only verified results with a clear limitation statement.

Carving finds data by header and footer patterns. It does not restore file names or original paths unless those are embedded in the file. A carved photograph may have an EXIF header with a date, but the date belongs to the camera record, not necessarily to the deletion event.

Alternative explanations for carved data include normal application cleanup, cache eviction, and backup restore. The examiner does not conclude that a user deliberately deleted a file simply because it appears in unallocated space.

### A Detailed Carving Workflow

When a decrypted image is available, a careful carving workflow reduces false positives.

1. Record the image identifier and hash before analysis.
2. Identify the file system and its unallocated ranges.
3. Run signature-based carving against those ranges.
4. Group candidate files by type and size.
5. Validate each candidate by parsing its internal structure.
6. Extract embedded metadata such as EXIF or creation identifiers.
7. Compare candidates with database records from the same extraction.
8. Record each candidate with its source offset and validation status.
9. Write the results to the derived folder and hash the result file.

Each step produces a record. A candidate that cannot be parsed should be labelled as unverified. It should not be presented as a recovered photograph. A candidate with a valid structure but no matching database row may still be genuine, because database rows can be removed independently.

### A Case Pattern

Consider a synthetic training case. A test device contains a photograph that the user deletes through the gallery application. A file system extraction taken one hour later may still contain the image bytes in unallocated space. A second extraction taken one week later may not, because garbage collection ran while the device was charging. Neither result is surprising. The difference is normal storage behavior. The examiner reports what was present at each collection time and does not conclude that one result proves deliberate concealment.

### Supported Conclusions

Storage evidence supports narrow conclusions.

- A partition table shows how the device organized storage at collection time.
- A journal entry shows that the file system recorded an operation. It does not prove who initiated it.
- A carved file shows that bytes matching a format existed in unallocated space. It does not prove when the file was created or deleted.
- A keybag shows that encryption metadata exists. It does not prove that a particular passcode was used.

### Reliability and Correlation

File system metadata is more reliable than carved content. A journal is written by the file system with a consistent structure. A carved file has no structural context. Correlating a carved photograph with a media database row can raise confidence, but the two may come from different generations of the same file.

Wear leveling reduces the reliability of physical location evidence. A physical address in a raw dump is not a stable identifier for a file. Do not use it as such.

## Practical Implementation

### Lab Environment

All examples in this section use synthetic files on a workstation. They do not connect to a device. Use a disposable folder under `mobile-lab`.

### Example: Inspecting a Synthetic Raw Image

```bash
#!/usr/bin/env bash
# Synthetic image only. No device access.
set -euo pipefail

img="$HOME/mobile-lab/storage/synthetic.img"
work="$HOME/mobile-lab/storage/derived"
mkdir -p "$work"

printf 'SYNTHETIC-FLASH-IMAGE\n' > "$img"
dd if=/dev/zero bs=1024 count=64 >> "$img" 2>/dev/null

file "$img" > "$work/image-type.txt"
sha256sum "$img" > "$work/image-hash.sha256"
stat -c '%s bytes' "$img" > "$work/image-size.txt"

cat "$work/image-type.txt" "$work/image-size.txt" "$work/image-hash.sha256"
```

Purpose: the script builds a small synthetic image and records its type, size, and hash. Installation: standard Unix utilities are required. On Windows, use a lab virtual machine. Syntax: `dd` appends zero bytes to the file. Privileges: none. Expected output: a file type line, a size line, and a SHA-256 line. Interpretation: these facts describe the synthetic file only. Errors: if `dd` is unavailable, the script fails and nothing is trusted. Limitations: the synthetic image has no partition table or file system. It is a formatting example, not a realistic phone image.

Validation status: NOT_TESTED.

### Example: Finding Zero-Filled Regions

```python
from pathlib import Path

source = Path.home() / "mobile-lab" / "storage" / "synthetic.img"
data = source.read_bytes()
block = 4096
zero_blocks = sum(
    1 for offset in range(0, len(data), block)
    if not any(data[offset:offset + block])
)
print(f"Zero-filled blocks: {zero_blocks}")
```

Objective: count blocks that contain only zero bytes. Dependencies are the Python standard library. Expected output is a single count. Interpretation: in a real decrypted image, long zero regions may indicate unused space, but they may also indicate encryption artifacts or sparse storage. The code does not distinguish these cases. Error handling: a missing file raises `FileNotFoundError`. Limitations: the block size is chosen arbitrarily and may not match the device page size.

Validation status: NOT_TESTED.

### Choosing Between Logical and Physical Methods

Storage behavior guides method selection. When the device is unlocked and a supported interface exists, a logical or file system acquisition is usually the best choice. It produces interpretable files with original names and paths. When the device is damaged or the interface fails, physical methods may be considered, but encryption usually limits the result. Before attempting a destructive method, the examiner asks three questions.

1. Is the original device preserved if this method fails?
2. Can the result be interpreted without keys held by the device?
3. Is the method validated on equivalent test hardware?

If any answer is no, the method belongs in a research lab, not on evidence.

### Command Notes

The `dd` command copies bytes and must be used with care. The arguments in the example are `if` for input file, `of` for output file, `bs` for block size, and `count` for the number of blocks. Reversing `if` and `of` on real evidence can overwrite data, so lab rules require a second person to check any `dd` command before execution against evidence. The example uses a synthetic file and appends zeros, so it cannot damage evidence.

The `file` command reports a file type by reading header bytes. It does not validate content. A file that reports as data may still contain a valid image with an unusual header. The `sha256sum` command computes a SHA-256 digest. A digest recorded before analysis and again after analysis supports integrity. It does not prove that the original collection was correct.

Common errors include a permission denied message when writing to the work folder, and a missing utility when the lab system does not provide `dd` or `file`. Both stop the workflow. The examiner fixes the environment and reruns from the beginning rather than continuing with partial output.

## Advanced Topics and Limitations

### Chip-Off and Its Limits

Chip-off removes the storage package and reads it in an external programmer. It can recover data from damaged devices when the interface cannot be used. On modern phones, it is often defeated by hardware encryption and by pairing between the storage and the processor. It is also destructive to the original device. Use it only on disposable lab hardware or with explicit authorization and a documented risk assessment.

### Large-Scale Processing

A laboratory may process hundreds of devices. Storage images are large, and repeated carving is expensive. Common optimizations include hashing blocks to identify duplicate data, indexing file types, and running artifact parsers in parallel. All derived indexes must be labelled and stored separately from the original images.

### Image Formats and Sparse Storage

A raw image stores every byte of the addressable range. A sparse image stores only allocated regions and reconstructs zero-filled gaps when read. Sparse formats save space on laboratory systems. The examiner records the format, because a hash computed over a sparse file and a hash computed over its expanded form are different values.

Mobile acquisitions often produce archives rather than raw images. A file system extraction may be a TAR or ZIP archive. A logical acquisition may be a set of files in folders. These formats preserve file paths and metadata but not unallocated space. An examiner must not describe an archive as a bit-for-bit image.

### Anti-Forensic Indicators

A device that reports little free space but few files may have active caching. A device with an unusually high erase count may have been heavily used or may have had data removed. These are hypotheses. They require corroboration from application data and cloud records.

### Limits to State

- Raw storage may be encrypted and therefore unreadable.
- Flash translation hides physical locations from the operating system.
- TRIM and garbage collection may have removed deleted data before collection.
- Carved files lack original names and paths unless the format embeds them.
- The synthetic examples are illustrative and were not executed for this note.
- Partition and volume metadata may be logical rather than physical on dynamic layouts.

## Summary

Storage analysis rewards patience and precise language. The examiner describes what a tool returned, identifies the layer that produced it, and refuses to infer more than the bytes support. This habit matters most when a result is empty, because an empty result may mean either that an event did not happen or that the collection method could not see it.

Mobile storage is flash memory behind a translation layer. Logical addresses move across physical pages because of wear leveling and garbage collection. TRIM can erase deleted data quickly. Encryption above the controller makes raw copies unreadable without keys. An examiner works from decrypted views when possible, treats carved data cautiously, and states these limits in every report.

## References

- [NIST SP 800-101 Rev. 1, Guidelines on Mobile Device Forensics](https://csrc.nist.gov/pubs/sp/800/101/r1/final) — NIST. May 2014. Accessed 2026-11-27.
- [Apple Platform Security](https://support.apple.com/guide/security/welcome/web) — Apple. August 2026 edition. Accessed 2026-11-27.
- [Android Open Source Project](https://source.android.com/) — Google. Accessed 2026-11-27.
- [JEDEC UFS standard overview](https://www.jedec.org/standards-documents/technology-focus-areas/embedded-storage/universal-flash-storage-ufs) — JEDEC. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [The Sleuth Kit documentation](https://www.sleuthkit.org/sleuthkit/documentation.php) — Brian Carrier and The Sleuth Kit contributors. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
