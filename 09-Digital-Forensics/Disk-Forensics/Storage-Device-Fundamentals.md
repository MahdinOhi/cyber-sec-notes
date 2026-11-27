---
title: Storage Device Fundamentals
aliases:
  - Storage Devices
  - Disk Device Basics
tags:
  - digital-forensics
  - disk-forensics
  - storage
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Storage Fundamentals
difficulty: beginner
---

# Storage Device Fundamentals

> [!info]+ Key idea
>
> A storage device is a system that keeps data when power is removed. Magnetic disks and flash drives hide their physical complexity behind a simple list of logical blocks, and that hidden layer decides what an examiner can and cannot recover.

Storage devices are the physical foundation of disk forensics. An examiner who understands only files will miss evidence that lives below the file system. An examiner who understands the device can explain why a deleted file survived on one drive and vanished on another. This note introduces the main device families, the interfaces that connect them, and the properties that matter to an investigation.

The note follows the five-level structure used across the module. It starts with definitions and vocabulary, moves into the internal design of magnetic and flash devices, explains how those designs shape forensic evidence, gives safe commands for inspecting devices, and finishes with advanced topics such as shingled recording, device firmware areas, and large-scale device handling.

## 1. Fundamentals: What a Storage Device Is

### 1.1 Definition and purpose

A storage device is a hardware component that records data and retains it without power. This property is called non-volatility. Non-volatility separates storage from memory. Random access memory, or RAM, is volatile and loses its contents when power stops. A storage device keeps data for years, which is why it is the main source of durable digital evidence.

The purpose of a storage device is to hold data that a computer can retrieve later. The computer does not care how the device works internally. It sends a command that says, in effect, "give me the bytes at address 5000," and the device returns those bytes. This simple contract is called the logical block interface. It is the single most important idea in disk forensics, because every image and every tool works through it.

### 1.2 The two main families

Modern storage divides into two families. The first is the magnetic hard disk drive, or HDD. It stores data as patterns of magnetization on spinning platters. The second is the solid state drive, or SSD. It stores data as electrical charge in flash memory cells. Both present the same logical block interface, but their internals are very different.

| Property | HDD | SSD |
|---|---|---|
| Storage medium | Magnetic platters | NAND flash cells |
| Moving parts | Spindle motor and head actuator | None |
| Access time | Milliseconds | Microseconds |
| Effect of deletion | Data often remains until overwritten | Data may be erased quickly by TRIM |
| Effect of physical shock | Vulnerable while running | More resistant |
| Typical capacity range | Large, cost effective per byte | Smaller per cost, but growing |
| Forensic recovery of deleted data | Often possible | Often limited |

The physical shock row matters because an operating HDD has heads flying nanometres above a platter, so a sudden movement can cause a head crash. An SSD has no moving parts and tolerates shock better. This matters when evidence is collected from a laptop that was dropped or from a device in a vehicle.

### 1.3 Common interfaces and form factors

The interface is the path between the device and the computer. Common interfaces include:

- SATA (Serial Advanced Technology Attachment), used in many consumer HDDs and SSDs.
- SAS (Serial Attached SCSI), used in enterprise storage.
- NVMe (Non-Volatile Memory Express), a protocol designed for flash over the PCI Express bus.
- USB (Universal Serial Bus), used for external and portable devices, with a translation layer inside the enclosure.
- SD and microSD cards, which use flash memory with their own controller.

Form factors describe the physical shape. A 3.5 inch drive is common in desktop computers. A 2.5 inch drive is common in laptops. M.2 is a small card that plugs directly into a motherboard slot and often uses NVMe. U.2 is a connector that carries NVMe to a 2.5 inch drive. An examiner records both the interface and the form factor because they determine the write blocker and cable needed during acquisition. See [[HDD-Architecture]] and [[SSD-Architecture]] for how the internals differ.

### 1.4 Capacity and its units

Storage capacity is measured in bytes. Device makers use decimal units: one kilobyte is 1000 bytes, one megabyte is one million bytes, and one terabyte is ten to the power of twelve bytes. Operating systems often use binary units: one kibibyte is 1024 bytes, one mebibyte is 1048576 bytes, and one tebibyte is 2 to the power of 40 bytes. A 1 terabyte drive therefore appears as roughly 931 gibibytes in many operating systems. An examiner must state which unit is used. A size mismatch in an acquisition log is often a unit mismatch, not a missing partition.

### 1.5 Why the device matters to forensics

The device decides three things that shape an investigation. First, it decides which bytes the logical interface exposes. Second, it decides how quickly deleted data disappears. Third, it decides whether hidden areas exist outside the normal address range. A magnetic disk may keep an old file for months. A modern SSD with TRIM enabled may make the same file unrecoverable within minutes. Neither behaviour is a defect. Both follow from the device design. See [[SSD-TRIM]] and [[Deleted-Data-Recovery]].

A fourth factor is the route between the examiner and the device. An internal drive connected directly to a motherboard behaves differently from the same drive inside a USB enclosure. The enclosure runs its own bridge firmware, which may translate commands, hide features, or add caching. This is why experienced examiners prefer a direct connection through a tested write blocker over a generic USB adapter. The extra hardware becomes part of the acquisition chain and must be recorded with its model and firmware.

### 1.6 A brief evolution of storage devices

Early computers used punched cards, paper tape, and magnetic tape. These media were sequential, meaning data had to be read in order. Random access storage arrived with magnetic drums and disks. A hard disk drive invented in the 1950s used removable platters and was the size of a refrigerator. Over decades the platters shrank while capacity grew. The interface moved from parallel ATA to SATA and then to NVMe. Flash memory began in removable cards and USB drives, then became the standard for laptops and mobile devices.

This history explains several forensic habits. The idea of a sector comes from magnetic disks. The idea of a cylinder and head comes from early geometry. The 512 byte sector size became a convention that persists even where it no longer reflects physical layout. Modern devices keep these old conventions so that operating systems continue to work. An examiner therefore sees a mix of old and new structures on the same device.

> [!note]+ Observation and interpretation
>
> Observing that a device is an SSD supports the interpretation that deleted data may be gone. It does not prove that any particular file was erased. The examiner checks for evidence of TRIM, overwriting, or reallocation before drawing a conclusion.

## 2. Technical Internals: How Devices Store and Retrieve Data

### 2.1 The logical block interface in detail

The logical block address, or LBA, is a number that identifies a block of data. Block 0 is the first addressable unit, block 1 the next, and so on. Each block holds a fixed number of bytes, commonly 512 or 4096. The device translates each LBA into a physical location. The computer never sees that translation.

```mermaid
flowchart TD
  OS["Operating system requests LBA 2048"] --> CTRL["Device controller"]
  CTRL --> MAP["Address translation"]
  MAP --> LOC["Physical location on media"]
  LOC --> DATA["Bytes returned to OS"]
```

The diagram shows the path of a read. The operating system names a logical address. The controller translates it. The media returns bytes. On an HDD the translation is almost direct. On an SSD the translation goes through a flash translation layer that may move data between physical pages. The examiner sees only the first and last steps of this path.

### 2.2 Magnetic storage internals

An HDD contains one or more platters, which are rigid circular disks coated with a thin magnetic layer. The platters spin at a constant speed, commonly 5400 or 7200 revolutions per minute. A spindle motor turns them. A head actuator arm moves read and write heads across the platter surface. The heads do not touch the platter. They fly a few nanometres above it on a cushion of air.

Data is written in concentric circles called tracks. A stack of tracks at the same radius across several platters is called a cylinder. Each track is divided into sectors, which are the smallest addressable units. Early drives used track geometry to address sectors, with numbers for cylinder, head, and sector. Modern drives use logical block addressing, which hides the geometry. See [[Disk-Geometry]] and [[Logical-and-Physical-Sectors]].

Recording density has grown through several technologies. Perpendicular magnetic recording, or PMR, stores bits vertically rather than along the plane of the platter. Shingled magnetic recording, or SMR, overlaps tracks like roof shingles to pack them tighter, at the cost of slower writes. Heat-assisted magnetic recording, or HAMR, uses a laser to heat the medium during writing so that smaller stable bits are possible. Each change alters how data is laid out but not the logical interface.

### 2.3 Flash storage internals

Flash memory stores data as charge in floating gate transistors. A single cell holds one or more bits. Single level cell, or SLC, stores one bit. Multi level cell, or MLC, stores two. Triple level cell, or TLC, stores three. Quad level cell, or QLC, stores four. More bits per cell lowers cost but reduces endurance and speed, because the charge levels are closer together and harder to distinguish.

Cells are grouped into pages, commonly a few kilobytes in size. Pages are grouped into blocks, commonly a few hundred kilobytes or megabytes. Flash has an important asymmetry. A page can be read or programmed, but an entire block must be erased before a page in it can be rewritten. Erasing a block also wears it slightly. Each block has a limited number of program and erase cycles.

A controller runs the flash translation layer, or FTL. The FTL maps logical block addresses to physical pages. When the operating system writes new data to a logical address, the FTL usually writes it to a fresh page and marks the old page as stale. It does not erase and rewrite the old page in place. This behaviour is called copy on write at the device level. It is the root of several forensic effects, including the survival of older copies and the action of garbage collection. See [[Flash-Storage]], [[Wear-Leveling]], and [[Garbage-Collection]].

### 2.4 Device firmware and hidden areas

A storage device runs its own firmware on an embedded controller. Firmware manages bad blocks, wear leveling, power loss, and the mapping table. Some devices reserve areas that the logical interface does not expose. A host protected area, or HPA, is a region hidden from the normal address range. A device configuration overlay, or DCO, can change the reported capacity. These areas may hold recovery software, manufacturer data, or deliberately hidden content.

An examiner cannot see a hidden area through a normal logical image. Detecting one requires commands that query the full native capacity and compare it with the reported capacity. This is a device-specific step and must be done carefully, because some commands can change the device configuration. It belongs in an advanced workflow with a trained operator. See [[Hidden-Data]] and [[Disk-Forensic-Limitations]].

### 2.5 Bad blocks and remapping

Both HDDs and SSDs develop defective areas. When the device encounters a bad block, it remaps the logical address to a spare area and records the change in an internal table. The remapping is invisible to the operating system. For forensics, this means a logical image may return data from a spare area rather than from the original physical location. The byte content is still what the computer saw, which is what the image is meant to capture. The physical location has changed, and any evidence tied to physical position is unreliable.

## 3. Forensic Analysis: Device Properties as Evidence

### 3.1 What a device reveals before imaging

Several facts are observable before any image is taken. The model and serial number identify the device. The firmware version may link it to a known issue. The reported capacity may differ from the native capacity. The interface and form factor determine the acquisition method. The presence of encryption can sometimes be inferred from the partition layout. Each fact is recorded in the evidence log.

These observations support limited conclusions. A model number supports a statement about the device family. A firmware version supports a statement about the code running on the controller. Neither supports a statement about who used the device. The examiner writes the fact and stops.

### 3.2 How device type shapes recovery

The choice of device changes the chance of recovering deleted data. On an HDD, deletion usually removes a pointer and leaves the bytes in place. Those bytes survive until the operating system reuses the space. Recovery is often possible. On an SSD, deletion may be followed by a TRIM command and later garbage collection. The controller may erase the physical pages. Recovery then fails, even though the file system looks unchanged to the user.

This is the main reason deleted recovery is not always possible. It is not a limitation of the tool. It is a property of the medium and the time that has passed. An examiner should never promise recovery. The correct approach is to image the device promptly, preserve the image, and then check what remains. See [[Deleted-Data-Recovery]] for a full explanation.

### 3.3 Observing TRIM and wear effects

Some effects can be observed through the logical interface. A region that should hold old data may instead read as all zeros or all ones. Repeated writes may produce a pattern of remapped addresses. The device may report a high wear indicator through self monitoring data. These are observations. The interpretation that TRIM caused the loss must account for other causes, such as secure erase, disk wiping software, or a fresh installation that overwrote the area.

Alternative explanations must be considered. A region of zeros may mean that the device never held data there, that a tool deliberately wiped it, or that garbage collection reused the pages. Without a baseline image taken before the event, the examiner cannot always tell which explanation is correct. Uncertainty is stated openly.

### 3.4 Correlation with file system evidence

Device evidence becomes stronger when it agrees with file system evidence. If a file system record shows a deletion and the underlying blocks now read as zeros, the two observations are consistent with an erase process. If the same blocks still contain the old bytes, the two observations are consistent with a pointer-only deletion. Agreement across layers raises confidence. Disagreement signals that one layer has changed and needs investigation. The file system side is covered in `05-File-System-Analysis/`.

### 3.5 Self monitoring data and its limits

Many devices expose self monitoring data, often called SMART (Self Monitoring, Analysis and Reporting Technology). It includes counters such as power on hours, power cycle count, reallocated sector count, and wear leveling count. An examiner can read these values from a lab device as supporting evidence. For example, a high reallocated sector count suggests that the device has remapped failing areas.

The limits are significant. Different vendors define attributes differently. Some counters can be reset. A healthy looking report does not prove that data is intact, and a failing report does not prove when failure began. SMART data supports a statement about the device's own reported state. It does not support a statement about the presence or absence of a particular file. The examiner records the raw values and the tool version, then states the limitation.

## 4. Practical Implementation: Safe Device Inspection

### 4.1 Working only on lab assets

Every command below assumes a disposable lab disk or a prepared image. Never attach or inspect a production disk with tools that may issue write commands. Use a write blocker whenever the physical device is involved. Record the device identifier before and after each step. Write all output to a separate working directory.

> [!warning]+ Safety boundary
>
> Some device inspection commands can change configuration. Do not run them on evidence. Use them on a lab disk whose loss would not matter, and only after confirming the device path.

### 4.2 Listing block devices on Linux

The `lsblk` command lists block devices and their properties. It is read-only.

```bash
# Purpose: list attached block devices and their basic properties.
# Install: util-linux provides lsblk on most Linux systems.
# Syntax: lsblk -o NAME,MODEL,SIZE,ROTA,TRAN
lsblk -o NAME,MODEL,SIZE,ROTA,TRAN
```

The `ROTA` column shows rotational status. A value of 1 means a magnetic disk, and 0 means a non-rotational device such as an SSD. The `TRAN` column shows the transport, such as sata or nvme. Expected output is one row per device. Interpretation focuses on matching the listed model and size with the evidence record. A common error is confusing a device with a partition; partitions appear as children under the device name. The limitation is that `ROTA` is a hint from the kernel, not a guarantee of the medium type. Some hybrid devices report unexpected values.

### 4.3 Querying device identity

The `hdparm` command can read identification data from an ATA device. The `-i` flag shows identification information and is read-only.

```bash
# Purpose: read identification data from a lab ATA device.
# Install: hdparm package.
# Privileges: root or sudo is usually required.
# Syntax: sudo hdparm -i /dev/sdX
sudo hdparm -i /dev/sdX
```

Replace `/dev/sdX` with the correct lab device path. Expected output includes model, serial number, firmware revision, and supported features. Interpretation uses the model and firmware to select the right acquisition method. Errors often mean the device is not ATA or the user lacks privileges. The limitation is that NVMe devices need a different tool, such as `nvme id-ctrl`. This command must never be run with flags that write or change settings on evidence.

### 4.4 Enumerating devices on Windows

PowerShell can list physical disks through the storage module. The command is read-only.

```powershell
# Purpose: list physical disks and their media type on a lab system.
# Install: built into modern Windows PowerShell.
# Syntax: Get-PhysicalDisk | Select-Object FriendlyName,MediaType,Size
Get-PhysicalDisk | Select-Object FriendlyName, MediaType, Size
```

Expected output is a table with device name, media type such as HDD or SSD, and size. Interpretation matches the device to the evidence record. A common error is running the command without an elevated shell, which may hide some details. The limitation is that the media type comes from the driver and may be wrong for unusual devices. Defensive relevance is limited, but the same inventory technique helps an administrator track assets.

### 4.5 A Python capacity comparison

This example reads the reported size of a disk image file and prints it in both decimal and binary units. It is read-only.

```python
# Objective: compare decimal and binary capacity reporting for an image.
# Dependencies: Python 3 standard library only.
# Install: use the system Python 3 package.
from pathlib import Path

path = Path("evidence.raw")
size = path.stat().st_size
print("bytes:", size)
print("decimal GB:", round(size / 1_000_000_000, 2))
print("binary GiB:", round(size / 1_073_741_824, 2))
```

The `stat().st_size` call returns the byte length of the file. The two printed values explain why a device labeled 1 TB appears as about 931 GiB. Error handling should catch `FileNotFoundError` if the image is missing. The evidence-integrity implication is that no write occurs. Validation status: NOT_TESTED.

## 5. Advanced: Device-Level Challenges

### 5.1 Shingled and host managed devices

Shingled magnetic recording overlaps tracks to increase density. Writing to one track can disturb a neighbouring track, so the device groups tracks into zones and rewrites whole zones when data changes. Some devices are host aware, meaning the operating system knows about zones. Others are host managed, meaning the host must follow strict write rules. For forensics, these designs complicate recovery because data may be relocated in ways that do not match simple overwrite models. An examiner records the recording technology when it is known.

### 5.2 Device firmware evidence

Firmware can leave traces. A firmware update may change the mapping algorithm or the behaviour of TRIM. Some devices keep logs of power cycles, hours of use, and temperature. These counters can support a statement about device usage, but they do not identify a person. They also have limits, because counters can be reset by some tools. The examiner treats them as supporting evidence only.

### 5.3 Hidden areas and acquisition gaps

A host protected area or device configuration overlay can hide data from a logical image. If an examiner suspects one, the documented approach is to compare reported capacity with native capacity using device-specific read-only queries, then acquire the full range with a tool that supports it. This is advanced work. It must use documented commands and a trained operator, because a mistaken configuration command can permanently change the device. When it cannot be done safely, the limitation is recorded in the report.

### 5.4 Large-scale device handling

Organizations may seize many devices at once. Each device needs a unique identifier, a write-blocked connection, a verified image, and a record of its condition. A tracking sheet or database records the device identifier, image name, hash, collector, date, time, timezone, and storage location. Automation helps, but the person in charge must verify that every device has a matching record. Missing links in a large seizure are hard to repair later.

### 5.5 Research and standards

Device behaviour changes as technology advances. New flash architectures, new interfaces, and new recording methods appear regularly. Examiners rely on vendor documentation, peer-reviewed research, and professional guidance. NIST SP 800-86 from August 2006 is still listed as final but is old. Treat it as historical guidance. SWGDE and ENFSI publish practice guidance, and DFRWS publishes research. Verify any claim about a specific device against current official documentation.

### 5.6 Power loss, caches, and volatile state

Both the operating system and the device keep data in caches. A write may sit in a cache before it reaches the media. If power is lost, that write may or may not be recorded. Devices with a battery backed cache or a power loss protection circuit can flush buffered writes safely. Cheaper devices may lose them. A forensic consequence is that the logical view after a sudden shutdown may differ from what a user expected to be saved.

This is one reason live acquisition and dead acquisition can produce different images of the same device. A live acquisition reads the cache state through the operating system. A dead acquisition reads only what reached the media. Neither is wrong. They answer slightly different questions. The examiner records which method was used and interprets differences accordingly. The general rule about the order of volatility is covered in `03-Evidence-Collection/`.

## 6. Common Mistakes and Misconceptions

- Assuming all devices behave like magnetic disks. Flash devices change data behind the logical interface.
- Confusing decimal and binary capacity units when comparing sizes.
- Trusting the rotational flag as proof of the medium type.
- Running device inspection commands on evidence instead of a lab disk.
- Believing a logical image captures hidden firmware areas.
- Claiming that a device model or firmware version identifies a user.
- Forgetting to record the interface, which may prevent later re-acquisition.

## 7. How This Note Fits the Module

This note introduces device families. [[HDD-Architecture]] and [[SSD-Architecture]] open the devices. [[Flash-Storage]] explains how flash bits are stored. [[Logical-and-Physical-Sectors]], [[Sector-Size]], and [[Disk-Geometry]] explain addressing. [[Partition-Tables]], [[MBR]], [[GPT]], and [[EFI-System-Partition]] explain organization. Later sections cover images, recovery, encryption, and limits. Cross-domain background on hardware appears in `02-System-Security/` and `06-Operating-System-Security/`.

## 8. Summary

A storage device presents a simple list of logical blocks while hiding a complex physical reality. Magnetic disks store bits on spinning platters and often preserve deleted data. Flash drives store charge in cells and may erase deleted data through TRIM and garbage collection. Interfaces and form factors determine how a device is connected and acquired. Hidden firmware areas and remapped blocks can create gaps between the logical image and the physical device. The examiner records device facts, limits conclusions to what those facts support, and treats device type as a key factor in recovery chances.

## References

- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) - National Institute of Standards and Technology. August 2006. Historical guidance. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) - Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [ENFSI](https://enfsi.eu/) - European Network of Forensic Science Institutes. Accessed 2026-11-27.
- [DFRWS](https://dfrws.org/) - Digital Forensics Research Workshop. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) - National Institute of Standards and Technology. Accessed 2026-11-27.
- [The Sleuth Kit Documentation](https://www.sleuthkit.org/sleuthkit/docs.php) - Brian Carrier. Accessed 2026-11-27.
- [Linux lsblk man page](https://man7.org/linux/man-pages/man8/lsblk.8.html) - Linux man-pages project. Accessed 2026-11-27.
- [NVM Express Specification](https://nvmexpress.org/specifications/) - NVM Express Inc. Accessed 2026-11-27.
