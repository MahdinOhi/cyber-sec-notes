---
title: HDD Architecture
aliases:
  - Hard Disk Drive Architecture
  - Magnetic Disk Architecture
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

# HDD Architecture

> [!info]+ Key idea
>
> A hard disk drive stores bits as magnetic patterns on spinning platters and reads them with heads that fly nanometres above the surface. Deleting a file usually removes a pointer rather than the bits, which is why magnetic disks often keep recoverable data long after deletion.

The hard disk drive, or HDD, was the dominant storage device for decades and is still common in desktops, servers, and archival systems. Its internals explain a set of forensic facts that do not hold for flash storage. Old data often remains on the platter until new data overwrites it. Physical position on the platter has meaning. A failing drive may remap areas in ways that leave traces. This note opens the device so an examiner can understand those effects.

The note follows the five-level structure of the module. It begins with the parts of a drive and the vocabulary used to describe them. It then explains tracks, sectors, recording methods, and the read and write path. The third level covers what the device reveals to an examiner and what conclusions are justified. The fourth level gives safe inspection commands on lab disks. The fifth level covers shingled recording, failing drives, and hidden areas.

## 1. Fundamentals: The Parts of a Hard Disk Drive

### 1.1 Definition and purpose

A hard disk drive is a non-volatile storage device that records data as magnetized patterns on one or more rigid rotating disks called platters. A spindle motor turns the platters at a constant speed. A movable arm carries read and write heads to the correct position. A controller board manages commands from the host and translates them into head movements and magnetic writes.

The purpose of the design is random access with high capacity at low cost. Random access means the drive can reach any block without reading all the blocks before it. The spinning platter makes this possible because the head can move to a track and wait for the desired sector to rotate underneath. The trade-off is mechanical complexity and vulnerability to shock.

### 1.2 Main components

A drive has several parts, each with a clear role.

- Platters are the circular disks coated with a magnetic layer. Data is stored on both surfaces of each platter.
- The spindle motor rotates the platters at a fixed speed, commonly 5400 or 7200 revolutions per minute in consumer drives.
- Read and write heads sense and change the magnetization of tiny regions. They are mounted at the ends of actuator arms.
- The actuator arm assembly moves the heads across the platter surface using a voice coil motor.
- The controller board holds the processor, memory, and firmware that manage commands, caching, and error correction.
- A buffer or cache, built from dynamic random access memory, holds recently used data and command queues.
- Servo information is written on the platter itself and tells the actuator where the heads are.

The following diagram shows how these parts relate. It is an architecture view, not a physical scale drawing.

```mermaid
flowchart TD
  HOST["Host computer"] --> IFC["Interface and controller board"]
  IFC --> CACHE["Buffer memory"]
  IFC --> DSP["Signal processor"]
  DSP --> PREAMP["Pre Amplifier"]
  PREAMP --> HEAD["Read and write heads"]
  HEAD --> PLATTER["Magnetic platters"]
  PLATTER --> SPINDLE["Spindle motor"]
  HEAD --> ACTUATOR["Actuator arm"]
  ACTUATOR --> SERVO["Servo information on platter"]
```

In the diagram, commands enter through the interface and controller. The signal processor shapes data going to the heads and interprets signals coming back. The heads interact with the platters. The spindle turns the platters, and the actuator positions the heads using servo feedback. An examiner who understands this path can see why a mechanical failure may affect only part of a drive, while a controller failure may affect the whole device.

### 1.3 Tracks, sectors, and cylinders

A track is one circular path on one platter surface. A cylinder is the set of tracks at the same radius across all platter surfaces. A sector is a wedge shaped portion of a track and is the smallest addressable unit. Early drives had the same number of sectors on every track. Modern drives use zone bit recording, which gives outer tracks more sectors because they are longer. This increases capacity without changing the logical interface.

The terms sector and block are often used loosely. A sector is a physical region on the media. A block is the unit addressed by the host through logical block addressing. On many drives one block equals one sector, but the two words describe different layers. See [[Logical-and-Physical-Sectors]] and [[Sector-Size]].

### 1.4 The head fly height

A spinning platter creates a thin cushion of air. The head rides on this cushion at a distance of a few nanometres. The gap is so small that a dust particle or a sudden shock can cause contact. Contact with the platter is called a head crash and can destroy data in the affected area. This is why a running drive must not be moved and why evidence drives are handled carefully. When the drive stops, the heads park in a safe area.

### 1.5 Why the design matters to forensics

The magnetic recording process leaves bits in place until something changes them. Deleting a file normally marks its space as free without erasing the bits. The data remains until the operating system writes new data over it. This is the physical basis of deleted file recovery on magnetic media. It also explains why an examiner should avoid using an evidence drive as a working system. Every write risks overwriting evidence.

> [!note]+ Observation and interpretation
>
> Finding old bytes in a free area is an observation. Saying that a file was deliberately deleted is an interpretation. Overwriting, disk cleanup, and normal file replacement can produce similar states.

### 1.6 Form factors and capacity ranges

HDDs appear in several physical sizes. A 3.5 inch drive is standard in desktop computers and servers. It typically uses more platters and offers higher capacity. A 2.5 inch drive is standard in laptops and fits smaller enclosures. Enterprise drives may use SAS interfaces and higher rotational speeds. External drives place a standard HDD inside a USB enclosure with a bridge circuit.

Capacity has grown from megabytes in early drives to many terabytes today. The growth comes from higher areal density, which is the number of bits stored per unit of platter area. More bits per square inch means more data on the same physical disk. It also means that each bit occupies a smaller magnetic region, which makes the read head more sensitive and error correction more important. The examiner records the exact capacity because it is used to verify that an image is complete.

## 2. Technical Internals: How Data Is Written and Read

### 2.1 The write path

When the host sends a write command, the controller receives a logical block address and the data bytes. The controller translates the address into a physical track and sector. The actuator moves the heads to the track. The drive waits for the target sector to rotate under the head. The write head then changes the magnetization of the medium in tiny regions that represent bits. Error correction codes are computed and stored with the data so that later reads can detect and fix small errors.

The translation from logical address to physical location uses a table kept in drive firmware and on the media. Bad areas are substituted with spare areas through remapping. The host never sees the substitution. It sees a clean list of logical blocks.

### 2.2 The read path

For a read, the controller again translates the logical address. The head senses changes in magnetization as the sector passes beneath it. The analogue signal is amplified and converted into digital bits. Error correction circuits check the bits and repair small problems. The corrected bytes are placed in the buffer and returned to the host. If the error correction cannot repair the data, the drive retries the read, possibly with different head settings. Repeated failure may cause the drive to remap the sector.

### 2.3 Recording technologies

Recording density has grown through several generations. Longitudinal recording laid bits along the plane of the platter. Perpendicular magnetic recording, or PMR, aligns bits vertically, allowing higher density. Shingled magnetic recording, or SMR, overlaps tracks like roof shingles and writes only in sequences to avoid disturbing neighbours. Heat-assisted magnetic recording, or HAMR, uses a laser to heat a tiny spot so that a very stable medium can be written.

Each technology changes the physical layout. SMR in particular complicates forensic reasoning because writes can cause the drive to relocate data in zones. The logical view remains stable, but the physical history is harder to reconstruct. See [[Disk-Geometry]] for the addressing conventions that sit above these methods.

### 2.4 Sector formats and 512 emulation

For decades a sector held 512 bytes of user data. Newer drives use sectors of 4096 bytes, called advanced format. To remain compatible with software that assumes 512 byte sectors, many drives offer 512 byte emulation, often written as 512e. The drive physically uses 4096 byte sectors but presents 512 byte logical blocks to the host. A read of one logical block requires reading and rewriting the full physical sector internally. A drive that exposes native 4096 byte blocks is called 4Kn.

This distinction matters during acquisition. An image taken through a 512e interface contains 512 byte logical blocks. A tool that assumes a physical sector size of 4096 may misread the layout. The examiner records the logical and physical sector sizes when available. See [[Sector-Size]] for the detailed treatment.

### 2.5 Caching and write ordering

The buffer holds data that has not yet reached the platter. The controller may reorder writes for efficiency, a practice called write reordering or tagged command queuing. If power fails, some writes may be lost while others succeed. The drive does not guarantee that the order on the media matches the order the host sent. A forensic conclusion that depends on write order must therefore be treated with care. The file system journal may be a better source of ordering information. See `05-File-System-Analysis/` for journal analysis.

### 2.6 Bad blocks and remapping

Drives develop defects over time. Factory defects are recorded before the drive ships. Grown defects appear during use. When a block fails, the controller remaps its logical address to a spare sector from a reserved pool. The remap is recorded in a defect table. The host still sees the original logical address. For forensics, this means the bytes returned for a logical address may come from a spare area, and the original physical location is no longer relevant. Evidence tied to physical position is unreliable on a drive that has remapped blocks.

## 3. Forensic Analysis: What the HDD Shows

### 3.1 Observable evidence on a magnetic disk

An examiner can observe several classes of evidence on an HDD image.

- Allocated file content that the file system currently tracks.
- Metadata records that describe file size, times, and location.
- Deleted file remnants still present in free space.
- Old fragments in slack space at the end of allocated blocks.
- Partition tables and boot records at the start of the disk.
- Patterns of remapped sectors reported by self monitoring data.
- Hidden areas outside the reported capacity.

Each class has a different strength. Current file content is strong evidence of current state. A fragment in slack space may be an older copy of a legitimate file. The examiner records the class before interpreting the content.

### 3.2 Why deleted recovery often works on an HDD

Deletion in most file systems is a logical act. The file system marks the space as free and removes a name from a directory. The bits stay on the platter. The operating system will overwrite them only when it needs the space. Until then, the data can be recovered by reading the raw blocks or by carving for file signatures. This is not a trick of the tool. It is a direct result of the physical design.

Recovery is not guaranteed. The more a drive has been used after deletion, the more likely the space has been reused. Fragmentation may scatter the file across many blocks, some of which have been overwritten. The examiner checks the free space before promising a result. See [[Deleted-Data-Recovery]] and [[File-Carving]].

### 3.3 Supported and unsupported conclusions

| Observation | Supported conclusion | Unsupported conclusion |
|---|---|---|
| Old document text found in free blocks | A copy once existed on the media | Who wrote it or when |
| A file entry marked deleted | The file system marked it deleted | That a person intentionally deleted it |
| High remapped sector count | The drive remapped failing areas | That remapping destroyed a specific file |
| 512e reported by the device | Logical blocks are 512 bytes with 4096 byte physical sectors | The exact physical location of a file |

The table shows how quickly a conclusion can outrun the evidence. A remapped sector count says nothing about a particular file. An exact physical location cannot be inferred from logical addresses alone.

### 3.4 Alternative explanations

When old data is missing, several explanations are possible. The space may have been overwritten by normal use. A disk cleanup tool may have wiped free space. The drive may have remapped the area. A head problem may have made the read unreliable. The examiner lists these alternatives and states which ones the observations favour. If a tool wrote zeros across free space, that fact may be visible as a uniform pattern, but the tool that caused it cannot be identified from the pattern alone.

### 3.5 Correlation with file system records

File system records add context to raw blocks. A deleted directory entry may point to blocks that still hold the old content. A journal entry may show when the deletion occurred. A backup may contain a copy of the file. Agreement across these sources raises confidence in a recovery. Disagreement signals that one record has changed. The file system notes in `05-File-System-Analysis/` cover these structures in depth.

### 3.6 Mechanical failure and evidence handling

A head crash can destroy a narrow band of a platter. The destroyed area may correspond to several logical blocks, which the drive later remaps. The examiner can observe read errors or missing data in that band. The interpretation that a crash caused the loss must consider other causes, such as deliberate wiping or a manufacturing defect. Physical signs on the drive, such as scraping on the platter, may support the crash explanation, but they must be documented by a qualified technician.

When a drive makes unusual sounds or reports read errors, the examiner should not keep powering it on. Each start adds risk. A failing drive is a case for a specialist with a controlled environment. The examiner documents the observed symptoms and the steps already taken. That record prevents others from repeating damaging actions.

## 4. Practical Implementation: Safe HDD Inspection

### 4.1 Working on lab disks only

All commands below assume a disposable lab disk or a prepared image. Never run them against evidence. A mistaken flag can change drive settings. Use a write blocker when a physical disk is involved, and record the device identifier before and after each step.

> [!warning]+ Safety boundary
>
> Some device tools can enable features or change settings. Check every flag before running a command. If the target may be evidence, stop and use a documented read-only procedure.

### 4.2 Reading identity and geometry

The `hdparm` command reads identification information from an ATA drive. The `-i` flag is read-only.

```bash
# Purpose: read model, serial, firmware, and geometry from a lab ATA drive.
# Install: hdparm package.
# Privileges: root or sudo required.
# Syntax: sudo hdparm -i /dev/sdX
sudo hdparm -i /dev/sdX
```

Expected output includes the model number, serial number, firmware revision, cylinder and sector counts, and cache size. Interpretation uses the model and firmware to understand the drive family. A common error is using the wrong device path, which may read a different disk. The limitation is that logical geometry no longer reflects physical layout on modern drives. This command does not reveal hidden areas.

### 4.3 Reading self monitoring data

The `smartctl` command reads self monitoring data. The `-a` flag prints all available attributes.

```bash
# Purpose: read self monitoring attributes from a lab drive.
# Install: smartmontools package.
# Privileges: root or sudo required.
# Syntax: sudo smartctl -a /dev/sdX
sudo smartctl -a /dev/sdX
```

Expected output includes a table of attributes such as power on hours, reallocated sector count, and current pending sector count. Interpretation treats these as the drive's own reported state. A common error is assuming that a passing result proves data integrity. It does not. The limitation is that attribute meanings vary by vendor and some counters can be reset. Defensive relevance lies in spotting drives at risk of failure before they are used for evidence acquisition.

### 4.4 Examining the first sector of an image

This Python example reads the first 512 bytes of a raw image and checks the boot signature. It is read-only.

```python
# Objective: inspect the first sector of a raw HDD image.
# Dependencies: Python 3 standard library only.
# Install: use the system Python 3 package.
from pathlib import Path

def first_sector(path: str) -> bytes:
    """Return the first 512 bytes of a file."""
    with Path(path).open("rb") as handle:
        return handle.read(512)

data = first_sector("lab_hdd.raw")
print("bytes:", len(data))
print("boot signature present:", data[510:512] == b"\x55\xaa")
print("partition table bytes nonzero:", any(data[446:510]))
```

The function opens the file in read binary mode and returns 512 bytes. The boot signature occupies the last two bytes of a classic boot sector. The partition table begins at byte offset 446. A nonzero result there suggests a partition table exists, but the table may still be invalid. Error handling should catch `FileNotFoundError` and `OSError`. The evidence-integrity implication is that the image is never written. Validation status: NOT_TESTED.

### 4.5 A PowerShell inventory of physical disks

On a lab Windows system, physical disks can be listed read-only.

```powershell
# Purpose: list physical disks and their properties on a lab host.
# Install: built into modern Windows PowerShell.
# Syntax: Get-PhysicalDisk | Format-Table FriendlyName,MediaType,Size,HealthStatus
Get-PhysicalDisk | Format-Table FriendlyName, MediaType, Size, HealthStatus
```

Expected output is a table. Interpretation matches the disk to the lab record. A common error is running without elevation. The limitation is that HealthStatus is a vendor reported value and does not guarantee data readability.

## 5. Advanced: Complex HDD Cases

### 5.1 Shingled magnetic recording zones

SMR drives write overlapping tracks in zones. A random write may require the drive to read a whole zone, modify it, and rewrite it. The device may buffer these changes in a cache and flush them later. For forensics, the concern is that the physical location of data may drift without any host action. The logical view still looks stable. An examiner should record whether a drive uses SMR when that information is available, because it affects theories about when data was rewritten.

### 5.2 Imaging a failing drive

A failing HDD may return read errors. Repeated attempts can make the drive worse. A careful workflow limits retries, uses a tool that supports error logging, and records every bad block. The examiner may choose to image the sectors that read cleanly first, then attempt difficult areas with controlled settings. The log of read errors becomes part of the case record. If the drive fails completely, the log explains what was recovered and what was not. This work belongs to a trained operator with spare hardware.

### 5.3 Hidden areas and configuration overlays

A host protected area, or HPA, hides a region at the end of the drive. A device configuration overlay, or DCO, can change the reported geometry. A normal logical image does not include hidden regions. Detection requires comparing reported capacity with native capacity using documented read-only commands. Any command that changes the overlay must be avoided on evidence. When a hidden area is found, its acquisition needs a tool that can address the full range and a documented justification. See [[Hidden-Data]].

### 5.4 Magnetic force microscopy

In specialist laboratories, magnetic force microscopy can image magnetic domains directly on a platter. It has been used in research to reconstruct overwritten data. The method is slow, expensive, and not part of routine casework. It is mentioned here so that the reader understands the difference between what is theoretically possible and what is practical. An examiner should not claim that overwritten data can be read with ordinary tools. See [[Disk-Forensic-Limitations]] for the boundary between research and practice.

### 5.5 Large capacity and long acquisition times

A large HDD may take many hours to image. The examiner must ensure a stable power supply, a cool environment, and an uninterrupted connection. A failed acquisition is recorded and repeated with a documented reason. Hash verification after the copy detects any change. Automation can manage progress, but the operator must confirm that every sector was read. A partial image has limited forensic value and must be labelled as such.

### 5.6 Servo information and self calibration

Servo information is written on the platters during manufacture and is used by the actuator to position the heads. It is not part of the host visible data area. The drive reads servo bursts continuously and adjusts the head position in a feedback loop. Some drives also perform self calibration at power on, adjusting head settings for temperature and wear. These processes are invisible to the host.

For forensics, servo information matters because it sits outside the logical address space. A logical image does not contain it. A change in servo patterns can cause read errors that look like data loss. The examiner cannot repair servo data with ordinary tools. A drive with servo damage needs specialist equipment. This is another example of a gap between the logical image and the physical device. It reinforces the rule that an image captures what the host could read, not everything the device physically holds.

## 6. Common Mistakes and Misconceptions

- Treating logical blocks as physical sectors on a 512e drive.
- Assuming deleted data always remains on a magnetic disk. Heavy use after deletion may overwrite it.
- Believing that the head touches the platter during normal operation.
- Running configuration commands on evidence instead of a lab disk.
- Trusting self monitoring data as proof of data integrity.
- Claiming that a physical location can be derived from a logical address.
- Ignoring the effect of caching and write reordering on event order.

## 7. How This Note Fits the Module

This note explains the magnetic device. [[SSD-Architecture]] and [[Flash-Storage]] describe the alternative design. [[Logical-and-Physical-Sectors]], [[Sector-Size]], and [[Disk-Geometry]] explain the addressing layers that sit above the media. [[Partition-Tables]], [[MBR]], and [[GPT]] explain how the disk is divided. [[Deleted-Data-Recovery]] and [[File-Carving]] use the fact that magnetic data persists. [[Hidden-Data]] and [[Disk-Forensic-Limitations]] cover advanced boundaries.

## 8. Summary

A hard disk drive stores bits on spinning platters with heads that fly just above the surface. Tracks, cylinders, and sectors describe the layout, while logical block addresses hide that layout from the host. Modern drives use advanced format sectors, caching, remapping, and sometimes shingled recording. Deletion usually leaves the bits in place, which makes recovery possible until the space is reused. The examiner records device facts, reads self monitoring data with care, avoids changing settings, and states clearly which conclusions the media supports.

## References

- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) - National Institute of Standards and Technology. August 2006. Historical guidance. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) - Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [ENFSI](https://enfsi.eu/) - European Network of Forensic Science Institutes. Accessed 2026-11-27.
- [DFRWS](https://dfrws.org/) - Digital Forensics Research Workshop. Accessed 2026-11-27.
- [The Sleuth Kit Documentation](https://www.sleuthkit.org/sleuthkit/docs.php) - Brian Carrier. Accessed 2026-11-27.
- [smartmontools Documentation](https://www.smartmontools.org/) - smartmontools project. Accessed 2026-11-27.
- [Linux hdparm man page](https://man7.org/linux/man-pages/man8/hdparm.8.html) - Linux man-pages project. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) - National Institute of Standards and Technology. Accessed 2026-11-27.
