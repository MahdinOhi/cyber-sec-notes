---
title: SSD Architecture
aliases:
  - Solid State Drive Architecture
  - Flash Drive Architecture
tags:
  - digital-forensics
  - disk-forensics
  - hardware
type: architecture
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Storage Fundamentals
difficulty: intermediate
---

# SSD Architecture

> [!info]+ Key idea
>
> A solid state drive stores data in flash memory and hides a changing physical layout behind a stable list of logical blocks. Because the controller moves and erases data in the background, deleted evidence can disappear far faster on an SSD than on a magnetic disk.

The solid state drive, or SSD, has replaced the magnetic disk in most laptops and many servers. It has no moving parts. It stores data as electrical charge in flash memory cells and uses a controller to manage where that data lives. The design gives fast access and good shock resistance, but it changes the forensic rules. An examiner who treats an SSD like a small HDD will make wrong assumptions about deleted data.

This note opens the SSD so those assumptions can be corrected. It explains the parts of a drive, the structure of flash memory, and the translation layer that maps logical addresses to physical pages. The forensic sections explain why deleted recovery often fails and what can still be observed. The practical section gives safe inspection commands on lab devices. The advanced section covers over-provisioning, power loss protection, and large-scale handling.

## 1. Fundamentals: The Parts of a Solid State Drive

### 1.1 Definition and purpose

A solid state drive is a non-volatile storage device that uses flash memory instead of rotating platters. Flash memory keeps its charge without power. A controller runs firmware that accepts host commands, manages the flash, and presents a logical block interface. The host sees the same kind of addressable blocks that it sees on a magnetic disk.

The purpose of the design is speed, durability, and low power use. Because there are no moving parts, an SSD can access data in microseconds rather than milliseconds. It can also tolerate vibration and shock. These benefits come with a cost: the controller must work hard to make flash behave like a simple block device. That work is the source of most forensic complexity.

### 1.2 Main components

An SSD contains several parts.

- NAND flash packages hold the memory cells that store data.
- The controller is a processor that runs the flash translation layer and manages commands.
- Dynamic random access memory, or DRAM, caches mapping tables and recent data on many drives.
- Power loss protection components, such as capacitors, appear on some enterprise drives to flush caches safely.
- A printed circuit board connects the parts.
- The interface, such as SATA or NVMe, connects the drive to the host.

The diagram below shows the flow of data through these parts. It is a logical architecture view, not a board layout.

```mermaid
flowchart TD
  HOST["Host computer"] --> IFC["SATA or NVMe interface"]
  IFC --> CTRL["SSD controller"]
  CTRL --> DRAM["DRAM cache and mapping table"]
  CTRL --> FTL["Flash translation layer"]
  FTL --> CHAN["Flash channels"]
  CHAN --> PKG["NAND flash packages"]
  PKG --> CELL["Flash cells in pages and blocks"]
  CTRL --> PLP["Power loss protection on some drives"]
```

In the diagram, commands enter through the interface and reach the controller. The controller uses DRAM to cache mapping information. The flash translation layer decides which physical pages hold each logical block. Flash channels allow parallel access to several packages. The power loss protection circuit is optional and appears mainly on higher end drives. The examiner sees the host side of this diagram only. Everything from the controller inward is hidden.

### 1.3 How flash memory is organized

Flash memory has a hierarchy. A cell is the smallest unit and stores one or more bits. A group of cells forms a page, commonly a few kilobytes. A group of pages forms a block, commonly hundreds of kilobytes or a few megabytes. Several blocks form a plane, and several planes form a die. Several dies are packaged into one chip.

The key rule of flash is asymmetric. A page can be read or programmed, but a block must be erased before any page in it can be programmed again. Programming is slower than reading, and erasing is slower still. Each erase adds a little wear. A block can tolerate only a limited number of program and erase cycles before it becomes unreliable. This rule drives almost every behaviour of an SSD. See [[Flash-Storage]] for the cell physics.

### 1.4 Bits per cell

Cells are classified by how many bits they store. Single level cell, or SLC, stores one bit per cell and is the most reliable and durable. Multi level cell, or MLC, stores two bits. Triple level cell, or TLC, stores three. Quad level cell, or QLC, stores four. As the number of bits per cell rises, the charge levels become closer together. Reading becomes harder, endurance falls, and error correction becomes more important.

Many consumer drives use TLC or QLC but reserve a portion of them in SLC mode for fast writes. This is called an SLC cache. When the cache fills, write speed drops sharply. For forensics, the cache matters because recent writes may sit in a fast area before being folded into the main flash. The logical view is consistent, but the physical history is complex.

### 1.5 Interfaces and form factors

SSDs use several interfaces. SATA drives use the same interface as magnetic drives and are limited by its bandwidth. NVMe drives use the PCI Express bus and a queue based protocol designed for flash. M.2 is a small card form factor that often carries NVMe drives. mSATA and U.2 are other forms. USB enclosures hold flash drives with a bridge chip that may translate commands.

The interface affects acquisition. NVMe drives may be soldered to the motherboard or installed on a card. A write blocker must support the interface. An examiner records the interface and form factor before choosing tools. See [[Storage-Device-Fundamentals]] for the wider comparison.

### 1.6 Why the design matters to forensics

A magnetic disk keeps bits until they are overwritten. An SSD usually does not overwrite in place. When new data arrives for a logical address, the controller writes it to a fresh page and marks the old page as stale. The stale page stays until garbage collection erases its whole block. TRIM commands can tell the controller that a logical address is no longer needed, allowing the controller to erase it sooner. Wearing leveling moves cold data to different blocks over time.

Together these processes mean that the physical evidence of an older file may vanish without any visible write from the host. The examiner cannot rely on the assumption that free space holds old data. This is the central forensic difference between SSDs and HDDs. See [[SSD-TRIM]], [[Garbage-Collection]], and [[Wear-Leveling]].

> [!note]+ Observation and interpretation
>
> Observing that a drive is an SSD supports the possibility that deleted data is gone. It does not prove that a specific file was erased. The examiner looks for TRIM state, free space patterns, and file system records before drawing a conclusion.

### 1.7 Endurance and its forensic meaning

Endurance describes how much data a drive can write before blocks wear out. It is often expressed in terabytes written, or TBW, or in drive writes per day. A consumer drive with TLC flash may have a lower rating than an enterprise drive with more over-provisioning. Endurance does not limit how much data an examiner can read. It describes the history of writes the drive was designed to handle.

Some drives expose a wear percentage or a media wearout indicator through self monitoring data. An examiner may record this value as a device fact. A high wear value suggests extensive use, but it does not identify which files were written or who wrote them. It also does not prove that data is missing. The value supports a statement about the device, not about a person or a file.

## 2. Technical Internals: The Flash Translation Layer

### 2.1 The mapping table

The flash translation layer, or FTL, maps logical block addresses to physical page addresses. The mapping may be page granular or block granular. A fine grained map gives flexibility but needs more memory. A coarse map saves memory but moves more data. The controller keeps the map in DRAM and stores it in flash for persistence after power loss.

When the host writes to a logical address, the FTL finds a free page, programs the new data, and updates the map. The old page becomes stale. The host sees the new data at the same logical address. The old data is still physically present until the block is erased. A logical image captures the new data. It does not capture the stale page, because the FTL no longer maps it.

### 2.2 Garbage collection

Garbage collection is the process of reclaiming blocks that contain stale pages. The controller chooses a block, copies the pages that are still valid into a new block, and erases the old block. This happens in the background and is not visible to the host. It requires free blocks to work with. The drive keeps a reserve of free blocks, called over-provisioning, so that garbage collection can continue.

The forensic effect is that stale pages are erased at a time chosen by the controller, not by the host. A file deleted minutes ago may survive, while a file deleted hours ago may be gone. The examiner cannot predict the timing from the logical view. See [[Garbage-Collection]].

### 2.3 TRIM and the unmap command

TRIM is a command that tells the drive which logical blocks the host no longer needs. The operating system sends it after a file is deleted or after free space is discarded. The drive may then mark the corresponding physical pages as invalid and erase them during garbage collection. The SCSI equivalent is called UNMAP, and the NVMe equivalent is the Dataset Management command.

TRIM does not guarantee immediate erasure. The drive decides when to erase. Some drives erase quickly, others slowly, and some ignore TRIM in certain conditions. A forensic examiner cannot assume that TRIM worked from the fact that it was enabled. The effect must be observed in the image. See [[SSD-TRIM]].

### 2.4 Wear leveling

Wear leveling spreads program and erase cycles across all blocks so that no single block wears out early. Dynamic wear leveling uses blocks that hold changing data. Static wear leveling also moves data that rarely changes, so that cold blocks take their share of wear. The controller copies data from a heavily used block to a less used one and updates the map.

The forensic effect is that a logical address may have been stored in many physical locations over time. Old copies may remain in blocks that are not currently mapped. They are invisible through the logical interface. Specialist chip level techniques may read them, but they are not routine casework. See [[Wear-Leveling]].

### 2.5 Bad block management and error correction

Flash blocks wear out and develop defective cells. The controller tracks bad blocks and stops using them. It also uses error correction codes to repair bits that drift. When a block exceeds a threshold, its data is moved and the block is retired. These actions are invisible to the host. The host sees a stable set of logical blocks for the life of the drive.

For forensics, bad block management means that a read error reported by the host may reflect the controller's decision, not the raw state of the cells. A drive that reports clean reads may still have retired blocks holding inaccessible old data. The examiner states that the image reflects the logical view at acquisition time.

### 2.6 Power loss protection and caching

Many SSDs cache mapping updates and user data in DRAM. If power is lost before the cache is flushed, the mapping table may be inconsistent. Enterprise drives often include capacitors or a battery that keeps the controller alive long enough to write the map to flash. Consumer drives usually do not. A sudden power loss can therefore change what a later image contains.

This matters when interpreting differences between a live acquisition and a dead acquisition. A live image reads through the operating system and may include cached data. A dead image reads only what reached flash. The examiner records the method and treats differences as expected behaviour rather than evidence of tampering.

## 3. Forensic Analysis: What an SSD Shows

### 3.1 Observable evidence on an SSD image

An SSD image contains the logical blocks that the controller exposed at acquisition time. Within those blocks, an examiner can observe allocated files, metadata, deleted entries, and free space content. The difference from an HDD is in free space. It is more likely to be empty or to contain unrelated old data because of TRIM and garbage collection.

The examiner also observes device level facts such as model, firmware, and reported support for TRIM. These facts shape interpretation but do not prove what happened to a specific file.

### 3.2 Why deleted recovery often fails on an SSD

Deleted recovery depends on old bytes remaining in storage. On an SSD, three processes remove them. TRIM tells the controller that the blocks are free. Garbage collection erases the blocks that contain stale pages. Wear leveling moves data and can leave the old location unmapped. Once a block is erased, the charge pattern is gone and ordinary tools cannot read the old bits.

This is the main reason deleted recovery is not always possible. It is not a failure of the examiner or the tool. It follows from the medium. The correct response is to acquire the image quickly, preserve it, and then examine what remains. The examiner never promises recovery before checking. See [[Deleted-Data-Recovery]] and [[Disk-Forensic-Limitations]].

### 3.3 Supported and unsupported conclusions

| Observation | Supported conclusion | Unsupported conclusion |
|---|---|---|
| Free space reads as zeros | The logical view currently holds zeros there | That TRIM was the cause |
| File entry marked deleted | The file system marked it deleted | That a person deleted it intentionally |
| Drive reports TRIM support | The controller can accept TRIM | That every deletion was trimmed |
| Old fragment found in free space | A copy once existed in the logical view | That it was never moved by wear leveling |

The table shows the need for care. A zero filled region has several causes. TRIM support does not prove TRIM use. A fragment in free space may be a relocated copy rather than the original write.

### 3.4 Alternative explanations

When old data is missing from an SSD, the explanations include TRIM, garbage collection, secure erase, a fresh installation that reused the space, and a drive that never stored the data in that region. The examiner lists these alternatives. If the operating system logs show that TRIM was enabled and the deletion occurred while the drive was online, TRIM becomes more likely. Even then, certainty is not justified unless the drive's own behaviour confirms it.

### 3.5 Correlation across layers

A strong case correlates the file system view with the device view. If a directory entry is marked deleted and the corresponding logical blocks read as zeros, the observations are consistent with a trim and erase path. If the blocks still hold content, the observations are consistent with a pointer only deletion and delayed garbage collection. Log evidence about TRIM settings adds a third source. Agreement raises confidence, while disagreement signals a change that needs explanation.

### 3.6 Timing and the loss of evidence

The chance of recovering deleted data from an SSD falls with time and use. After a deletion, the drive may continue to run for hours or days. Each idle period gives garbage collection time to erase stale pages. Each new write consumes free blocks and may trigger further erasure. An examiner who arrives late may find clean free space where data once existed.

This timing effect has a practical consequence. When an SSD is part of a live case, preservation should happen as early as possible. Shutting the system down cleanly may allow queued maintenance to finish, which can erase data. A decision to image live or dead must be made with the case goals in mind and documented. The general guidance on volatility appears in `03-Evidence-Collection/`. Whatever the choice, the examiner records it and avoids claiming that the result is complete in a physical sense.

## 4. Practical Implementation: Safe SSD Inspection

### 4.1 Lab only rule

Every command below assumes a disposable lab SSD or a prepared image. Never run configuration commands on evidence. Use a write blocker for physical devices. Record the device identifier before and after each step.

> [!warning]+ Safety boundary
>
> SSD commands can change settings or trigger maintenance. Run them only on lab hardware. If the target may be evidence, stop and use a documented read-only workflow.

### 4.2 Listing non-rotational devices

The `lsblk` command reports rotational status. It is read-only.

```bash
# Purpose: list block devices and identify non-rotational ones.
# Install: util-linux provides lsblk.
# Syntax: lsblk -o NAME,MODEL,SIZE,ROTA,TRAN
lsblk -o NAME,MODEL,SIZE,ROTA,TRAN
```

Expected output shows `ROTA` as 0 for an SSD in most cases. Interpretation uses the transport column to distinguish SATA from NVMe. A common error is trusting the rotational flag for a hybrid device. The limitation is that the flag is a kernel hint, not a guarantee of the medium.

### 4.3 Reading NVMe controller information

The `nvme` command line tool reads controller identification. The `id-ctrl` subcommand is read-only.

```bash
# Purpose: read identification data from a lab NVMe device.
# Install: nvme-cli package.
# Privileges: root or sudo required.
# Syntax: sudo nvme id-ctrl /dev/nvme0
sudo nvme id-ctrl /dev/nvme0
```

Expected output includes model number, serial number, firmware revision, and supported features. Interpretation records these values for the evidence log. A common error is using the namespace device instead of the controller device. The limitation is that the output does not reveal physical page locations or wear details beyond exposed fields.

### 4.4 Checking TRIM support on Linux

The following command reads the discard or TRIM support reported by the kernel for a lab device.

```bash
# Purpose: check whether the kernel reports discard support for a lab device.
# Install: util-linux provides lsblk.
# Syntax: lsblk -o NAME,DISC-GRAN,DISC-MAX /dev/sdX
lsblk -o NAME,DISC-GRAN,DISC-MAX /dev/sdX
```

Expected output shows granularity and maximum discard size. Nonzero values indicate that the device advertises discard support. Interpretation must stay narrow. Support does not prove that TRIM was enabled or used in the past. The limitation is that the value reflects the current kernel view, not historical behaviour.

### 4.5 A Python free space sampler

This example reads a range of logical blocks from a raw SSD image and counts zero bytes. It is read-only.

```python
# Objective: sample free space bytes in a raw SSD image.
# Dependencies: Python 3 standard library only.
# Install: use the system Python 3 package.
from pathlib import Path

def zero_ratio(path: str, offset: int, length: int) -> float:
    """Return the fraction of zero bytes in a byte range."""
    with Path(path).open("rb") as handle:
        handle.seek(offset)
        data = handle.read(length)
    if not data:
        return 0.0
    return data.count(0) / len(data)

ratio = zero_ratio("lab_ssd.raw", 1048576, 1048576)
print("zero byte ratio:", round(ratio, 4))
```

The function opens the image read only, seeks to an offset, and reads a sample. The ratio of zero bytes may hint at trimming or wiping, but it does not prove the cause. Error handling should catch `FileNotFoundError` and `OSError`. The evidence-integrity implication is that no write occurs. Validation status: NOT_TESTED.

## 5. Advanced: Deeper SSD Topics

### 5.1 Over-provisioning

Over-provisioning is spare capacity reserved by the manufacturer and not exposed as logical blocks. It gives the controller room for garbage collection, bad block replacement, and wear leveling. A drive with more over-provisioning usually performs better and lasts longer. From a forensic view, over-provisioning is invisible through a logical image. Old data may sit in spare blocks that the host cannot address. Chip level access would be needed to read them, which is outside routine practice.

### 5.2 SLC cache behaviour

Many consumer drives use part of their TLC or QLC flash as a fast SLC cache. Recent writes land there, and the controller later folds them into the denser main area. During the fold, data is copied and the old pages become stale. An examiner who assumes that a logical block maps to one fixed physical page will misread this behaviour. The cache also means that write performance changes with drive state, which can affect acquisition time.

### 5.3 Secure erase and sanitize

Modern SSDs support commands such as ATA Secure Erase and NVMe Sanitize. These tell the controller to erase all user data, including spare areas in many implementations. After a proper secure erase, logical recovery is not possible. An examiner may observe a drive that reads as uniformly empty. The interpretation that a secure erase occurred is supported only if other evidence, such as tool logs, agrees. A fresh drive and a wiped drive can look similar in a logical image. See [[Anti-Forensic-Concepts]].

### 5.4 Encryption on SSDs

Many SSDs support self encrypting drive behaviour. Data is encrypted on the fly with a key managed by the drive. Without the key, the logical image reads as random data. Some drives implement this through the ATA security model or the TCG Opal standard. The examiner can often detect that encryption is present from the device behaviour or from a small unencrypted area. Recovery of content then depends on obtaining the key. See [[Encrypted-Volumes]] and [[Full-Disk-Encryption]].

### 5.5 Large-scale SSD handling

Fleet acquisitions may involve hundreds of SSDs. Each needs identification, write blocked connection, imaging, and hashing. Because SSDs can alter data internally, the examiner should image each device promptly and avoid unnecessary power cycles. Automation must record tool versions and per device results. A device that fails imaging is flagged and retried with a documented method. Completeness checks verify that the image size matches the reported capacity.

### 5.6 Research and current guidance

SSD behaviour continues to change. New namespaces, zone based designs, and controller features appear regularly. Examiners rely on vendor documentation, standards bodies, peer reviewed research, and professional guidance. NIST SP 800-86 from August 2006 is old and should be read as historical guidance. SWGDE and ENFSI publish practice guidance, and DFRWS publishes research. Claims about a specific drive should be verified against current official documentation.

## 6. Common Mistakes and Misconceptions

- Assuming deleted data persists on an SSD as it does on a magnetic disk.
- Treating TRIM support as proof that TRIM ran.
- Believing that a logical image includes spare or over-provisioned blocks.
- Running drive commands on evidence instead of a lab disk.
- Ignoring the effect of power loss on cached mapping data.
- Claiming that a specific physical page held a specific file.
- Forgetting that secure erase can make a drive look freshly empty.

## 7. How This Note Fits the Module

This note explains the flash device. [[HDD-Architecture]] describes the magnetic alternative. [[Flash-Storage]] opens the cell physics. [[SSD-TRIM]], [[Wear-Leveling]], and [[Garbage-Collection]] explain the processes that erase and move data. [[Deleted-Data-Recovery]] explains why recovery fails. [[Encrypted-Volumes]] and [[Full-Disk-Encryption]] cover self encrypting drives. Cross-domain background appears in `02-System-Security/`.

## 8. Summary

A solid state drive uses flash memory and a translation layer to present a stable logical block interface. Cells form pages, pages form blocks, and blocks wear with each erase. The controller maps logical addresses to physical pages, moves data for wear leveling, and reclaims stale pages through garbage collection. TRIM can accelerate erasure. These behaviours explain why deleted recovery often fails on SSDs. The examiner images quickly, preserves the image, records device facts, and limits conclusions to what the logical view supports.

## References

- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) - National Institute of Standards and Technology. August 2006. Historical guidance. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) - Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [ENFSI](https://enfsi.eu/) - European Network of Forensic Science Institutes. Accessed 2026-11-27.
- [DFRWS](https://dfrws.org/) - Digital Forensics Research Workshop. Accessed 2026-11-27.
- [NVM Express Specification](https://nvmexpress.org/specifications/) - NVM Express Inc. Accessed 2026-11-27.
- [nvme-cli Documentation](https://github.com/linux-nvme/nvme-cli) - Linux NVMe project. Accessed 2026-11-27.
- [The Sleuth Kit Documentation](https://www.sleuthkit.org/sleuthkit/docs.php) - Brian Carrier. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) - National Institute of Standards and Technology. Accessed 2026-11-27.
