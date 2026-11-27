---
title: Flash Storage
aliases:
  - Flash Memory
  - NAND Flash Storage
tags:
  - digital-forensics
  - disk-forensics
  - hardware
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Storage Fundamentals
difficulty: intermediate
---

# Flash Storage

> [!info]+ Key idea
>
> Flash storage keeps bits as electrical charge trapped in transistor cells. The need to erase whole blocks before rewriting pages shapes device behaviour, limits deleted data recovery, and makes raw flash evidence harder to interpret than magnetic data.

Flash memory is the medium inside solid state drives, memory cards, and USB drives. To understand why an SSD behaves as it does, an examiner must understand the medium itself. Flash stores bits as charge, moves data instead of overwriting it, and wears with each erase. These facts explain TRIM, wear leveling, garbage collection, and the short life of deleted evidence.

This note explains flash from the cell upward. It starts with the basic storage unit and the difference between NOR and NAND flash. It then covers how pages and blocks are programmed and erased, how multiple bits per cell are represented, and how error correction keeps data readable. The forensic sections explain what can and cannot be observed. The practical section shows safe ways to inspect flash based images. The advanced section covers charge decay, raw NAND access, and research limits.

## 1. Fundamentals: The Flash Cell

### 1.1 Definition and purpose

Flash memory is a non-volatile memory technology that stores data as electrical charge in a special transistor. Non-volatile means the data remains when power is removed. The charge sits in an isolated region of the transistor, so it does not leak away quickly under normal conditions. A flash memory cell can be programmed, read, and erased many times.

The purpose of flash is compact, solid state storage with no moving parts. It replaced magnetic disks in portable devices because it is small, quiet, fast, and resistant to shock. Its weakness is that erasing is slow and wears the medium. Device controllers hide that weakness with careful management.

### 1.2 The floating gate transistor

The classic flash cell is a floating gate transistor. A floating gate is a conductive region surrounded by an insulator. It is electrically isolated, so charge placed on it stays there for years. To program the cell, a voltage pushes electrons onto the floating gate. To erase it, a voltage pulls electrons off. The amount of charge changes the voltage at which the transistor turns on. Reading the cell means measuring that voltage.

Some modern flash uses charge trapping layers instead of a floating gate. The principle is similar. Charge is stored in an isolated region and shifts the transistor threshold. The examiner does not see this physics directly. The controller translates charge levels into bits and presents bytes through the logical interface.

### 1.3 NOR and NAND flash

Two main flash architectures exist. NOR flash allows random access to individual bytes and is used for code storage in many devices. NAND flash is organized in pages and blocks and is used for mass storage. NAND is denser and cheaper per bit but does not allow arbitrary byte access. Solid state drives, memory cards, and USB drives use NAND flash.

The distinction matters because the forensic tools for a storage device assume page and block access. A tool that reads a file from an SSD never addresses a single cell. It asks for logical blocks, and the controller reads whole pages internally. The cell level view is several layers below what the examiner normally sees.

### 1.4 Program, read, and erase

Flash has three basic operations. Programming adds charge to selected cells and is done a page at a time. Reading senses the charge level and is also done a page at a time. Erasing removes charge and must be done a whole block at a time. A block must usually be erased before any page in it can be programmed again.

This asymmetry is the most important fact about flash. It means new data cannot simply overwrite old data in place. The controller writes new data to an erased page and marks the old page stale. Later it erases the block containing stale pages. This cycle of writing elsewhere and erasing later is the root of the forensic effects covered in this module.

### 1.5 Bits per cell and threshold levels

A cell can store one bit by using two charge levels. It can store two bits with four levels, three bits with eight levels, and four bits with sixteen levels. The more levels there are, the closer together they sit. Reading becomes slower and more error prone. Programming must be more precise. This is why single level cell flash is fastest and most durable, while quad level cell flash is cheapest and least durable.

The names are common in device documentation. SLC means one bit, MLC means two, TLC means three, and QLC means four. A drive may use part of its flash in SLC mode as a cache even if the main storage is TLC or QLC. An examiner records the cell type when it is known because it affects endurance and error behaviour. See [[SSD-Architecture]] for the device level view.

### 1.6 Why flash matters to forensics

A magnetic disk keeps a bit until it is overwritten. Flash keeps a bit until the block is erased, and erasure is controlled by the device controller. Deleting a file may trigger a TRIM command, which marks pages invalid and makes them candidates for erasure. Garbage collection may erase them minutes later. Wear leveling may copy other data over their physical location. The old bits are gone in a way that ordinary tools cannot reverse.

This is the core reason deleted recovery is not always possible. It is not a tool limitation. It is a property of the medium. An examiner must treat flash evidence as time sensitive. See [[SSD-TRIM]], [[Garbage-Collection]], and [[Deleted-Data-Recovery]].

> [!note]+ Observation and interpretation
>
> Reading clean free space on a flash image is an observation. Saying that TRIM erased the old file is an interpretation. Secure erase, a fresh installation, and a region that never held data can produce the same observation.

### 1.7 A short history of flash memory

Flash memory was invented in the 1980s and was first used in small amounts for firmware and code storage. NOR flash dominated early use because it allowed random byte access. NAND flash appeared as a denser alternative for mass storage. As process sizes shrank, NAND became the medium of choice for memory cards and then for solid state drives. The shift from planar cells to stacked three dimensional cells allowed capacity to keep growing after flat scaling became difficult.

The history explains why flash retains some older conventions. Pages and blocks reflect the physics of the medium, not the file system above it. The logical block interface was borrowed from magnetic disks so that existing software would work without change. An examiner therefore sees a magnetic disk abstraction layered over a flash physical reality. Much of the difficulty of flash forensics comes from that mismatch.

## 2. Technical Internals: Cells, Pages, and Blocks

### 2.1 The hierarchy of flash storage

Flash is organized hierarchically. A cell stores one or more bits. A page is a group of cells that is programmed and read together, commonly a few kilobytes. A block is a group of pages that is erased together, commonly hundreds of kilobytes or a few megabytes. A plane contains several blocks, a die contains several planes, and a package contains several dies. Channels let a controller access several packages in parallel.

```mermaid
flowchart TD
  CELL["Cell stores charge levels"] --> PAGE["Pages group cells for read and program"]
  PAGE --> BLOCK["Blocks group pages for erase"]
  BLOCK --> PLANE["Planes group blocks"]
  PLANE --> DIE["Dies group planes"]
  DIE --> PKG["Packages group dies"]
  PKG --> CH["Channels connect packages to controller"]
```

The diagram shows the hierarchy from cell to channel. Each level adds structure and hides detail from the level above. The host sees logical blocks at the top. The examiner works at that level most of the time. Chip level recovery works at the package and die level and requires specialist equipment.

### 2.2 How programming works

Programming applies a carefully controlled voltage to the cell. Electrons move through the insulator into the storage region. The controller verifies the resulting charge level after each step. For multi level cells, programming is iterative because the target level must be precise. The process is slower than reading. It also causes a small amount of wear each time.

Because a page must be erased before it is programmed, the controller cannot change a few bytes in place. If the host writes a small amount of data to a logical block, the controller reads the full page, combines the change, writes a fresh page, and marks the old page stale. The host sees the change at the same logical address. The physical story is different.

### 2.3 How erasing works

Erasing applies a strong voltage to a whole block, pulling charge from all cells. The erase operation is much slower than programming and causes more wear. Each block has a limited number of program and erase cycles. The controller tracks those cycles and moves data away from blocks that are wearing out. This is wear leveling. See [[Wear-Leveling]].

An erased block does not necessarily read as all ones at the raw cell level. Charge levels vary, and the controller uses error correction to interpret them. When the host reads a logical block that has never been written, the controller returns a consistent pattern, often zeros, even though the physical cells may be in mixed states. The examiner sees the logical pattern, not the raw charge.

### 2.4 Error correction

Charge levels drift with time, temperature, and repeated reads. The controller stores error correction codes with each page. When reading, it checks the code and repairs small errors. Stronger codes consume more storage but tolerate more drift. Modern controllers use sophisticated codes such as low density parity check. If errors exceed the code's ability, the page is unreadable and the controller may mark the block bad.

For forensics, error correction matters in two ways. First, the logical image contains corrected data, not raw cell readings. Second, chip level recovery must reproduce the controller's error correction to make sense of raw pages. A raw dump of flash often looks noisy. It is not directly a file system image.

### 2.5 Read disturb and data retention

Repeatedly reading a page can slightly disturb neighbouring cells, a phenomenon called read disturb. The controller tracks reads and rewrites affected blocks when needed. Charge can also leak slowly over time, especially at high temperature or in worn cells. Data retention is the ability of the medium to hold charge without power. Manufacturers specify retention periods under defined conditions.

These effects matter in long term storage and in evidence that has been held for years. A drive stored in a warm environment may lose charge faster. The controller repairs what it can when the drive is powered on. An examiner should not assume that an old image is identical to the state at seizure. The gap between physical and logical evidence grows with time and heat.

### 2.6 Planar and three dimensional NAND

Early NAND used cells arranged flat on the chip surface, called planar NAND. Modern three dimensional NAND stacks layers vertically to increase density. The physics of reading and writing remains similar, but the cell structures differ. Error rates and wear behaviour vary by generation and vendor. An examiner should rely on current vendor documentation for specific claims rather than assuming that all flash behaves alike.

The move to stacked cells also changed how channels and dies are arranged. A single package may contain many dies, and the controller interleaves operations across them. The logical block interface hides this parallelism completely. A write that looks small to the host may touch several physical dies. This is one more reason that logical addresses cannot be mapped to physical locations without the controller's mapping table.

## 3. Forensic Analysis: Flash Evidence and Its Limits

### 3.1 What the examiner can observe

Through a logical image, the examiner observes the bytes the controller returned at acquisition time. This includes allocated files, metadata, free space content, and hidden areas that the controller exposes. The examiner can also observe device facts such as model, firmware, and reported features. The raw charge in cells is not visible.

This boundary is important. A statement about a file is a statement about logical bytes. A statement about when a physical page was erased is not supported by a logical image. The examiner stays within the layer that was actually examined.

### 3.2 Why deleted recovery fails on flash

Deleted recovery needs old bytes. Flash removes old bytes through three paths. TRIM marks pages invalid at the host's request. Garbage collection erases blocks containing invalid pages. Wear leveling copies valid data and frees old blocks for reuse. Once a block is erased, the charge pattern that represented the old data is gone. No ordinary tool can reconstruct it.

There is a second obstacle. Even before erasure, the old page may no longer be mapped. The logical image shows only pages the controller currently maps. An unmapped page is invisible through the interface. The examiner cannot read it without chip level access. This is another reason the logical image is not a complete physical record.

### 3.3 Observed patterns and their meaning

Certain patterns in an image may hint at flash behaviour. A free area that reads as a uniform value may reflect TRIM or secure erase. A region that contains unrelated old fragments may reflect delayed garbage collection. A file that appears intact despite deletion suggests that the controller had not yet erased its pages. Each pattern supports a limited conclusion.

| Observation | Supported conclusion | Unsupported conclusion |
|---|---|---|
| Free area reads as uniform value | The logical view holds a uniform value | That TRIM specifically caused it |
| Deleted file still readable | The pages were still mapped at image time | That the controller never trimmed them |
| High wear indicator reported | The device reports significant use | That a particular file was overwritten |
| Raw chip dump shows valid pages | Raw data can be read with specialist methods | That a logical image would show the same bytes |

The table reinforces the rule that the layer of observation limits the conclusion.

### 3.4 Alternative explanations and uncertainty

Uniform free space has several explanations. TRIM may have run. A secure erase command may have wiped the drive. The operating system may have written zeros during a cleanup. The region may never have held data. The examiner lists these alternatives and uses other evidence to narrow them. If logs show TRIM enabled and deletion near the image time, TRIM is more likely, but certainty still requires device level confirmation.

### 3.5 Correlation with other sources

Flash evidence is strongest when it agrees with file system records and logs. A deleted directory entry plus clean free space is consistent with trim and erase. A deleted entry plus readable content is consistent with delayed erasure. A log showing a sanitize command plus a uniformly empty image is consistent with secure erase. Agreement raises confidence. Disagreement signals that one layer changed after the fact.

### 3.6 The boundary between logical and physical evidence

A logical image and a raw flash dump are different evidence products. The logical image contains the bytes the controller exposed through its interface. It is reproducible with standard tools and is the normal basis for analysis. A raw flash dump contains cell data from the chips. It may include unmapped pages, stale copies, and error correction codes. It is not directly usable as a file system image.

The distinction matters for reporting. A finding based on a logical image should not be described as a statement about the physical medium. A finding based on a raw dump must explain how the dump was decoded and what assumptions were used. Mixing the two layers produces claims that cannot be checked. The examiner labels each product and states which one supports each conclusion.

## 4. Practical Implementation: Working with Flash Images

### 4.1 Lab only rule

All commands below assume a prepared flash image or a disposable lab device. Do not run commands that may issue TRIM or discard against evidence. Keep the original image read only. Write derived output to a separate directory.

> [!warning]+ Safety boundary
>
> Enabling discard or running a secure erase on evidence destroys data. Use only lab hardware for any experiment that changes device state.

### 4.2 Confirming read-only access

The `file` and `sha256sum` commands confirm the image type and support integrity checks. They are read-only.

```bash
# Purpose: identify the image type and compute a hash for integrity records.
# Install: coreutils provides file and sha256sum on most Linux systems.
# Syntax: file <image>; sha256sum <image>
file lab_ssd.raw
sha256sum lab_ssd.raw
```

Expected output is a file type description and a hexadecimal hash. Interpretation compares the hash with the value recorded at acquisition. A common error is hashing the working copy instead of the image. The limitation is that a matching hash says nothing about authenticity. See [[Disk-Image-Verification]].

### 4.3 Checking partition layout read-only

The `fdisk` list command shows the partition table without writing.

```bash
# Purpose: list partitions in a flash image read-only.
# Install: util-linux provides fdisk.
# Syntax: fdisk -l <image>
fdisk -l lab_ssd.raw
```

Expected output lists the label type and partitions. Interpretation checks that the layout matches acquisition notes. A common error is ignoring a protective GPT MBR, which can look like a single partition covering the disk. The limitation is that the table reflects the logical view only.

### 4.4 A Python page aligned reader

This example reads a block aligned region from an image and reports basic statistics. It is read-only.

```python
# Objective: read a page aligned region from a flash image and summarise it.
# Dependencies: Python 3 standard library only.
# Install: use the system Python 3 package.
from pathlib import Path

def summarise_region(path: str, offset: int, length: int) -> dict:
    """Return byte count, zero count, and unique byte count for a region."""
    with Path(path).open("rb") as handle:
        handle.seek(offset)
        data = handle.read(length)
    return {
        "bytes": len(data),
        "zeros": data.count(0),
        "unique_values": len(set(data)),
    }

print(summarise_region("lab_ssd.raw", 4096, 8192))
```

The function opens the image read only and reads a region aligned to a 4096 byte boundary. The result is a simple summary, not proof of any device behaviour. Error handling should catch `FileNotFoundError` and `OSError`. The evidence-integrity implication is that the script never writes. Validation status: NOT_TESTED.

### 4.5 PowerShell hash of an image

On a lab Windows system, the following command hashes a file read-only.

```powershell
# Purpose: compute a SHA-256 hash of a lab image file.
# Install: built into modern Windows PowerShell.
# Syntax: Get-FileHash -Algorithm SHA256 <path>
Get-FileHash -Algorithm SHA256 .\lab_ssd.raw
```

Expected output is a hash and path. Interpretation compares it with the recorded value. A common error is hashing a mounted volume instead of the image file. The limitation is that the hash covers only the file as stored, not the source device.

## 5. Advanced: Raw Flash and Research Boundaries

### 5.1 Chip off techniques

When a device cannot be read through its interface, a laboratory may remove the flash chips and read them directly with a programmer. This is called chip off acquisition. It can recover data from damaged controllers and may expose pages that the FTL no longer maps. The result is a raw dump that must be reassembled using the controller's mapping and error correction. This is specialist work. It is slow, risky to the device, and outside routine casework.

### 5.2 Reconstructing the mapping table

A raw flash dump does not arrange pages in logical order. The examiner must find the mapping table, which records which physical page holds each logical address. The table may be stored in several copies and protected by checksums. Error correction must be applied before pages are usable. Even then, stale copies of pages may conflict with current ones. Choosing the correct copy requires understanding the controller's versioning rules. This is an active research area.

### 5.3 Charge decay and long term evidence

Charge leaks slowly from flash cells. Leakage increases with temperature and with the number of program and erase cycles. A drive that has been stored for years may have pages that the controller can no longer correct. An image taken later may differ from the state at seizure. The examiner records storage conditions when known and states the limitation. A report should not claim that an image is a perfect snapshot of a device from years earlier.

### 5.4 Secure erase and sanitize effects

ATA Secure Erase and NVMe Sanitize are commands designed to remove all user data. On a properly implemented drive, they erase spare areas as well as mapped blocks. After such a command, neither logical recovery nor chip level recovery should succeed. An examiner may see a drive that reads as uniformly empty. The interpretation that a sanitize occurred needs support from logs or other artifacts. A fresh drive looks similar. See [[Anti-Forensic-Concepts]].

### 5.5 Large scale processing of flash evidence

Fleet cases may involve many flash devices. Each must be imaged promptly because deleted data decays with use. Automation should record device model, firmware, reported features, image hash, and acquisition time. Devices that support discard should not be mounted read write. Work queues must track completion so that no device is left unprocessed. Results should be written to a separate output store, never to the evidence image.

### 5.6 Research and professional guidance

Flash technology evolves quickly. Cell structures, error correction, and controller algorithms change between generations. Examiners rely on vendor documentation, standards, peer reviewed research, and professional guidance. NIST SP 800-86 from August 2006 is old and should be read as historical guidance. SWGDE and ENFSI publish practice guidance, and DFRWS publishes research. Verify any claim about a specific drive against current official sources.

## 6. Common Mistakes and Misconceptions

- Treating flash like magnetic storage when reasoning about deleted data.
- Assuming an erased block physically reads as a uniform value at the cell level.
- Believing that a logical image includes unmapped or spare pages.
- Running discard or secure erase commands on evidence.
- Ignoring error correction when discussing raw flash data.
- Claiming that chip level recovery is routine.
- Forgetting that charge decays over time, especially in warm storage.

## 7. How This Note Fits the Module

This note explains the medium. [[SSD-Architecture]] describes the device built from it. [[Logical-and-Physical-Sectors]] and [[Sector-Size]] explain the addressing layer above. [[SSD-TRIM]], [[Wear-Leveling]], and [[Garbage-Collection]] explain controller processes. [[Deleted-Data-Recovery]] explains the limits of recovery. [[Encrypted-Volumes]] covers encryption at the device level. Cross-domain background on memory technology appears in `06-Memory-Forensics/`.

## 8. Summary

Flash memory stores bits as charge in isolated transistor regions. Cells form pages that can be read and programmed, and pages form blocks that must be erased together. Multi level cells pack more bits but are less robust. Error correction repairs drift, and wear leveling spreads erase cycles. The controller hides this complexity behind logical blocks. For forensics, the key consequence is that deleted data can vanish through TRIM, garbage collection, and unmapping. The examiner works at the logical layer, records limits, and treats flash evidence as time sensitive.

## References

- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) - National Institute of Standards and Technology. August 2006. Historical guidance. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) - Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [ENFSI](https://enfsi.eu/) - European Network of Forensic Science Institutes. Accessed 2026-11-27.
- [DFRWS](https://dfrws.org/) - Digital Forensics Research Workshop. Accessed 2026-11-27.
- [NAND Flash Technology Overview](https://www.micron.com/about/our-innovation/technology) - Micron Technology. Accessed 2026-11-27.
- [The Sleuth Kit Documentation](https://www.sleuthkit.org/sleuthkit/docs.php) - Brian Carrier. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) - National Institute of Standards and Technology. Accessed 2026-11-27.
- [Open NAND Flash Interface Specification](https://www.onfi.org/specifications) - ONFI. Accessed 2026-11-27.
