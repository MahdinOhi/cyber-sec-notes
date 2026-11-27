---
title: Introduction to Disk Forensics
aliases:
  - Disk Forensics Basics
  - Storage Forensics Introduction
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

# Introduction to Disk Forensics

> [!info]+ Key idea
>
> Disk forensics is the study of persistent storage devices to find, preserve, and interpret data that survives after power is removed. It matters because most digital evidence rests on a disk at some point, and the way a disk stores data decides what an examiner can recover.

Disk forensics sits at the centre of most digital investigations. A computer may hold thousands of files, but they all live on a storage device at some level. When an incident happens, investigators usually want to know what was stored, when it was written, who had access, and whether anything was removed. The disk is often the only place where those answers remain after the memory is gone.

This note gives the map of the discipline. It explains what makes disk evidence different from memory or network evidence. It introduces the layers from the physical platter or flash cell up to the file that a user sees. It also sets the rules that keep the work defensible: preserve the original, work on a verified copy, and separate what is observed from what is interpreted.

The note uses a five-level structure. Level one covers fundamentals and vocabulary. Level two explains the technical internals of storage. Level three covers forensic analysis and what conclusions the evidence can support. Level four gives practical commands and code. Level five covers advanced topics such as encryption, anti-forensics, and large-scale processing. Later notes in this module expand each idea.

## 1. Fundamentals: What Disk Forensics Is

### 1.1 A working definition

Disk forensics is the application of scientific methods to storage devices in order to identify, preserve, examine, and interpret the data they hold. The word "disk" is used broadly. It covers traditional magnetic hard disk drives (HDDs), solid state drives (SSDs), removable flash media, and the logical storage that virtual machines use. The method does not change with the medium. The examiner protects the source, creates a defensible copy, examines the copy, and reports only what the data supports.

The phrase "scientific methods" is important. It means the examiner states a question, gathers evidence, forms possible explanations, and tests those explanations against the data. It does not mean the examiner starts with an accusation and looks for scraps that fit. A finding that cannot be checked by another qualified person is not a finding. It is an opinion.

Disk forensics differs from file system analysis, but the two overlap. Disk forensics looks at the storage device as a whole, including areas that no file system uses. File system analysis looks at the structures that organize files, such as tables, directories, and journals. This module covers the device and the space around files. The next module, `05-File-System-Analysis/`, covers the structures inside a file system. See [[Introduction-to-Disk-Forensics]] for the broader forensics context and [[Storage-Device-Fundamentals]] for the device types.

### 1.2 Why disks matter as evidence

Disks hold evidence because they are non-volatile. Non-volatile storage keeps data after power is removed. Random access memory (RAM) loses its contents when power stops. A disk keeps data for years. That makes a disk the most common source of durable digital evidence.

Several kinds of question are answered mainly from disks:

- What files existed on a system at a given time?
- When were files created, changed, or last accessed?
- Was a file deleted, and can its contents be recovered?
- What software was installed or run?
- Did a user hide data in unused areas of the device?
- Was an attempt made to erase or overwrite evidence?

Not all of these can be answered with equal confidence. A file name observed in a directory is strong evidence that the name existed. A claim about who created the file is much weaker. The examiner must grade each conclusion by the strength of its support.

> [!note]+ Observation and interpretation
>
> An observation is something the data directly shows, such as "a file named report.txt exists in unallocated space." An interpretation is a conclusion drawn from observations, such as "the user deleted report.txt." An assumption is something taken as true without proof, such as "only this user had the password." Keep the three separate in every report.

### 1.3 Core vocabulary

A beginner needs a small set of precise terms before reading deeper notes. Each term below is defined at first use throughout the module, but a short list helps.

- A sector is the smallest addressable unit of storage on a traditional disk, normally 512 bytes or 4096 bytes.
- A logical block address (LBA) is a number that identifies a sector or block to the computer, without referring to its physical position.
- A partition is a contiguous range of blocks that the operating system treats as a separate storage unit.
- A partition table is a small structure at the start of a disk that records where partitions begin and end.
- A file system is the set of rules and structures that maps files onto blocks.
- A forensic image is a bit-for-bit copy of a storage device, stored in a file.
- A working copy is a second copy of the image that the examiner analyses, leaving the image untouched.
- Unallocated space is storage that the file system currently marks as free.
- Slack space is the unused part of the last block of a file.
- Carving is the recovery of files by reading their content patterns rather than their file system records.
- A hash is a fixed-length value computed from data, used to detect change.

These terms are developed in detail in [[Logical-and-Physical-Sectors]], [[Partition-Tables]], [[Bitstream-Images]], [[Unallocated-Space]], [[Slack-Space]], and [[File-Carving]].

A second group of terms appears often in reports and is worth introducing here. A volume is a formatted storage unit that a file system can use, often the same as a partition but sometimes spanning several devices. A signature is a byte pattern that identifies a file type or a structure, such as the `0x55 0xAA` marker at the end of a boot sector. A header is the leading part of a file or structure that describes what follows. A metadata record is a structure that describes a file rather than holding its content. A segment is a chunk of a file that has been split across several places. Physical acquisition copies the device sector by sector, while logical acquisition copies the files that the operating system exposes. The difference matters because physical acquisition can capture data that the file system no longer lists. See [[Bitstream-Images]] and `03-Evidence-Collection/` for the acquisition methods.

### 1.4 The investigation lifecycle on a disk case

A disk case follows the same lifecycle as any forensic case, but with device-specific steps. The examiner first identifies the device and records its identifier, model, capacity, and condition. Then the examiner preserves the device, usually with a write blocker (a tool that prevents any write command from reaching the evidence). Next the examiner takes a forensic image and verifies it with a hash. All later work happens on a working copy of that image.

The lifecycle matters because a disk changes easily. Booting an operating system from an evidence disk writes logs and updates metadata. Mounting a file system may journal changes. Even a read operation can trigger internal maintenance on a solid state drive. The workflow exists to keep those changes away from the original evidence. See `03-Evidence-Collection/` for the general acquisition workflow and [[Disk-Imaging]] for the device-specific process.

The examiner also keeps distinct products apart. The original evidence is the device itself. The forensic image is the bit-for-bit copy. The working copy is a duplicate of the image used for analysis. Derived evidence includes carved files, extracted records, and reports. Analytical output is the interpretation written by the examiner. These products have different roles and different integrity status. A hash that verifies the working copy against the image says nothing about a carved file that was reconstructed from fragments. Labelling each product prevents confusion later, especially when another person reviews the case.

### 1.5 The role and limits of the examiner

An examiner works within a scope defined by authorization, law, and policy. That scope states which devices may be examined, which questions may be answered, and what may be reported. An examiner does not decide guilt or blame. The examiner reports what the data shows and what it does not show. A finding such as "a file with this name was present" is within scope. A finding such as "the accused placed it there" usually is not, because the data alone cannot identify a person.

This limit protects the subject of the investigation as well as the examiner. Digital artifacts are easy to overinterpret. A timestamp can be changed, a file can be copied, and a login can be shared. By stating exactly what the evidence supports, the examiner leaves judgements to the people who have the rest of the case. The habit also makes the report more useful. A reader can combine a careful finding with other evidence without having to undo an overstatement.

## 2. Technical Internals: The Storage Stack

### 2.1 Layers from hardware to file

A disk case is easier to understand as a stack of layers. Each layer adds structure and hides detail from the layer above.

```mermaid
flowchart TD
  USER["User application"] --> FS["File system layer"]
  FS --> LBA["Logical block address layer"]
  LBA --> FW["Device firmware layer"]
  FW --> MEDIA["Physical media layer"]
  MEDIA --> PLL["Platter or flash cells"]
```

The top layer is the user application, which asks for a file by name. The file system layer translates the name into a list of blocks. The logical block address layer numbers the blocks from zero upward. The device firmware maps each logical address to a physical location. The physical media layer is the magnetic platter or flash memory that holds the bits. An examiner can work at any layer, but each layer hides information from the ones above it. Recovery often means dropping down a layer.

### 2.2 The device interface

The computer talks to a storage device through a controller and an interface. Common interfaces include Serial Advanced Technology Attachment (SATA), Non-Volatile Memory Express (NVMe), Small Computer System Interface (SCSI), and Universal Serial Bus (USB) for external devices. The interface defines the commands that the computer sends, such as read, write, and trim. The device firmware translates those commands into physical actions.

This separation has a forensic consequence. The computer sees logical block addresses, not physical locations. The firmware decides where each logical block lives. On an HDD that mapping is mostly stable. On an SSD the mapping changes constantly because of wear leveling. The examiner normally sees only the logical view. The physical view may differ. See [[SSD-Architecture]] and [[Wear-Leveling]] for the details.

### 2.3 How a read reaches the platter or cell

When the computer requests logical block 1000, the device firmware looks up where that block physically resides. On an HDD it finds a track and sector on a platter, moves the head, and reads the magnetic signal. On an SSD it finds which flash page holds the data and reads the charge state of its cells. In both cases the device returns 512 or 4096 bytes to the requester. The requester has no idea where those bytes physically came from.

This illusion of a simple linear address space is the foundation of all disk forensics. An image taken through the logical interface captures what the computer could see. It may not capture data that the firmware has hidden, remapped, or marked for erasure. That gap explains why some recovery attempts fail. It also explains why examiners sometimes use specialized hardware that talks to the device controller directly.

The interface also defines the command set. ATA and SATA devices accept commands such as IDENTIFY DEVICE, READ SECTORS, and WRITE SECTORS. NVMe devices use a different queue-based command set but present the same logical block abstraction. SCSI commands appear on enterprise storage and on USB mass storage through a translation layer. One command deserves special attention on solid state devices: TRIM, or its SCSI equivalent UNMAP. TRIM tells the device that certain logical blocks no longer hold useful data. The device may then erase the underlying flash pages. The command is sent by the operating system when a file is deleted. The examiner does not send it, but its past effect may already be visible. See [[SSD-TRIM]] for the consequences.

Buffer caching adds another layer. Both the operating system and the device firmware keep recently used data in fast memory. A read may be served from a cache rather than from the media. During acquisition this is usually harmless for the logical view, because the cache holds a copy of the same bytes. During live acquisition it can cause a mismatch if the cache holds newer data than the media. The examiner records whether the device was live or dead at acquisition time so that this difference can be interpreted.

## 3. Forensic Analysis: What the Evidence Supports

### 3.1 Classes of observable evidence

Disk evidence falls into several classes, each with a different strength.

- Allocated file content is data that the file system currently tracks. It is the strongest and easiest evidence.
- Metadata records sizes, timestamps, permissions, and locations. It shows system events, not human actions.
- Deleted file remnants are content that the file system no longer tracks but that remains in storage.
- Unallocated space may hold old content that has not been overwritten.
- Slack space may hold remnants from previous, larger files.
- Partition and boot structures show how the disk was organized.
- Device firmware areas, such as the Host Protected Area (HPA), may hold hidden data.

An examiner records which class each item comes from. A string found in allocated content and the same string found in unallocated space have different meanings. The first is current data. The second may be an old copy.

### 3.2 Supported and unsupported conclusions

A core skill is knowing how far a finding can go. The table below shows examples.

| Observation | Supported conclusion | Unsupported conclusion |
|---|---|---|
| A file named notes.txt exists in a directory | The name existed in that directory | A specific person created it |
| A file record shows a deletion flag | The file system marked the entry as deleted | Who deleted it or why |
| Old text matches a known document in unallocated space | A copy of that content once existed there | When the copy was written |
| A partition table lists four partitions | The disk had that layout at image time | That the layout was never changed |
| Encryption headers are present | The volume is likely encrypted | The contents without a key |

Each unsupported conclusion needs extra evidence before it can be stated. A timestamp, for example, records a system event under a system clock. It does not prove when a person acted, and it can be changed. Timezone handling and clock drift must be stated whenever time is discussed.

### 3.3 Alternative explanations and uncertainty

Good forensic work lists alternative explanations. If a log file is missing, possibilities include deliberate deletion, a rotation policy, a disk failure, or a configuration error. If a file fragment is found in slack space, it may come from an older version of a legitimate file, not from a hidden document. The examiner states the alternatives and explains which ones the evidence favours, without claiming certainty that the data cannot provide.

Uncertainty is not weakness. It is accuracy. A report that says "the data is consistent with deletion, but normal cleanup cannot be excluded" is more trustworthy than one that says "the user deleted the file." The first can be checked. The second overstates the evidence.

### 3.4 Correlation across sources

Disk findings become stronger when they agree with other sources. A file timestamp that matches a log entry, a memory artifact, and a network record forms a chain. Each source has its own limitations, but agreement across independent sources raises confidence. Disagreement is also useful. It may reveal clock drift, a timezone error, or tampering. The advanced notes in this module and in `08-Log-Analysis/` and `06-Memory-Forensics/` return to correlation.

## 4. Practical Implementation: First Steps on a Safe Image

### 4.1 Using a prepared image only

All commands in this module assume a prepared forensic image or a disposable lab disk. Never run acquisition or recovery experiments on a host system that holds real data. Use a virtual machine with a synthetic disk, a training image from a trusted source, or a disk that has no valuable data. Keep every experiment read-only with respect to the original. Write derived output to a separate working directory.

> [!warning]+ Safety boundary
>
> Do not attach a write blocker incorrectly, mount an evidence image as read-write, or run recovery tools against a production disk. A single write can destroy evidence and break the chain of custody. If the target is not clearly a lab asset, stop.

### 4.2 Inspecting an image read-only

The following Bash commands inspect a raw image without changing it. They require the image file to exist in a working directory. They do not require root privileges for reading a file the user owns.

```bash
# Purpose: confirm the image file type and size before any analysis.
# Install: file and stat are part of coreutils on most Linux systems.
# Syntax: file <image>; stat -c '%n %s bytes' <image>
file evidence.raw
stat -c '%n %s bytes' evidence.raw

# Purpose: compute a SHA-256 hash to support later integrity checks.
# Install: sha256sum ships with coreutils.
sha256sum evidence.raw
```

The `file` command reports the detected data type. `stat` reports the exact byte size. The size should match the expected capacity of the source device, which is recorded in the acquisition log. `sha256sum` produces a 256-bit hash. This hash is written to the evidence record, not treated as proof of authenticity. A matching hash shows that two data sets are byte-identical. It does not prove that the image was collected correctly.

### 4.3 Listing partitions read-only

The `fdisk` utility can list a partition table from an image without modifying it. The `-l` flag means list only.

```bash
# Purpose: display the partition table of an image in a read-only way.
# Install: parted or util-linux provides fdisk.
# Syntax: fdisk -l <image>
fdisk -l evidence.raw
```

Expected output is a table with device or image name, size, label type (DOS or GPT), and a list of partitions with start and end sectors. Interpretation focuses on whether the label and partition ranges match the acquisition notes. Common errors include "unrecognised disk label," which means the table is damaged or the image offset is wrong. The limitation is that `fdisk` shows the logical view only. It cannot reveal data hidden by device firmware. See [[MBR]] and [[GPT]] for the structures it reads.

### 4.4 A Python check for image readability

This small Python example reads the first 512 bytes of an image and reports whether the MBR signature is present. It opens the file read-only.

```python
# Objective: check whether an image begins with a classic MBR signature.
# Dependencies: Python 3 standard library only.
# Install: use the system Python 3 package.
from pathlib import Path

def read_first_sector(path: str) -> bytes:
    """Return the first 512 bytes of a file opened read-only."""
    with Path(path).open("rb") as handle:
        return handle.read(512)

sector = read_first_sector("evidence.raw")
print("bytes read:", len(sector))
print("has MBR signature:", sector[510:512] == b"\x55\xaa")
```

The function opens the image with mode `rb`, which means read binary. It reads exactly 512 bytes. The last two bytes of a classic Master Boot Record are the signature `0x55 0xAA`. A True result is consistent with an MBR-style disk but does not prove that the partition table is valid. A False result may mean a GUID Partition Table (GPT) protective MBR, a damaged sector, or a non-disk file. Error handling should catch `FileNotFoundError` and `OSError`. The evidence-integrity implication is that the script never writes to the image. Validation status: NOT_TESTED.

## 5. Advanced: Scale, Encryption, and Anti-Forensics

### 5.1 Large-scale processing

Modern cases can involve many terabytes of storage. Examiners use automation to keep work repeatable. A typical pipeline hashes every image, verifies copies, extracts partitions, runs file system parsers, and writes results to a case database. Each step records its tool name, version, and parameters. Automation helps only when it is logged. An unlogged script that produces a report cannot be defended later.

Parallel processing speeds up hashing and carving, but it must preserve order and completeness. A work queue that tracks every sector or file prevents silent gaps. Results should be written to a separate output directory so that the original image is never a target.

### 5.2 Encrypted evidence

Full disk encryption changes what disk forensics can do. With the key, an examiner can decrypt a working copy and analyse it normally. Without the key, the image may look like random data, and only outer metadata remains. Some schemes leave a small unencrypted area for boot code, which shows that encryption is present but reveals no file content. The examiner can still document the presence of encryption, the algorithm if it is visible, and the limits it creates. See [[Encrypted-Volumes]] and [[Full-Disk-Encryption]].

### 5.3 Anti-forensic indicators

Some actors try to reduce traces. They may overwrite files, clear free space, alter timestamps, or hide data in firmware areas. The examiner looks for side effects: inconsistent metadata, gaps in logs, unusual tool files, or free space that is uniformly filled. The presence of an anti-forensic action is an interpretation, not a certainty. A wiped area may result from a legitimate secure-delete tool used by an administrator. Alternative explanations must be listed. See [[Anti-Forensic-Concepts]] and [[Disk-Forensic-Limitations]].

### 5.4 Solid state challenges

Solid state drives behave differently from magnetic disks. TRIM commands tell the drive that blocks are no longer in use. Garbage collection then erases those blocks in the background. Wear leveling spreads writes across the media. Together these processes can destroy deleted data quickly, sometimes before the examiner can image the device. This is why deleted recovery is not always possible. An examiner never assumes that old content remains on an SSD. See [[SSD-TRIM]], [[Garbage-Collection]], and [[Wear-Leveling]].

### 5.5 Research and professional practice

The field relies on standards and research. NIST SP 800-86, published in August 2006, is still listed as final but is old. Treat it as historical guidance that explains how forensic techniques fit into incident response. The Scientific Working Group on Digital Evidence (SWGDE) and the European Network of Forensic Science Institutes (ENFSI) publish practice guidance. The Digital Forensics Research Workshop (DFRWS) publishes peer-reviewed work. Trusted image sets from NIST CFReDS and Digital Corpora let learners practise on known data. Verify dataset licensing before using any set.

## 6. Common Mistakes and Misconceptions

- Believing that a disk image contains everything the device once held. It contains what the logical interface exposes at image time.
- Working on the original evidence instead of a verified working copy.
- Treating a hash as proof of authenticity. It proves only a byte-level match.
- Claiming that a timestamp identifies a person. It records a system event.
- Assuming deleted data can always be recovered. TRIM, overwriting, and reallocation often prevent it.
- Ignoring the difference between observation and interpretation.
- Forgetting to record tool versions and parameters, which makes the work hard to repeat.

## 7. How This Note Fits the Module

The module starts with device basics. [[Storage-Device-Fundamentals]] introduces HDDs and SSDs. [[HDD-Architecture]] and [[SSD-Architecture]] explain internal design, and [[Flash-Storage]] explains how flash cells store bits. [[Logical-and-Physical-Sectors]], [[Sector-Size]], and [[Disk-Geometry]] explain addressing. [[Partition-Tables]], [[MBR]], [[GPT]], and [[EFI-System-Partition]] explain disk organization. The Images and Recovery section covers imaging, formats, verification, and recovery. The Encryption and Limitations section covers encryption, TRIM, wear leveling, anti-forensics, and limits.

## 8. Summary

Disk forensics turns persistent storage into evidence that can be checked. The device presents a simple list of logical blocks, but the physical reality is more complex. The examiner protects the source, images it bit for bit, verifies the image, and analyses a separate working copy. Every finding is graded by its support, with observation, interpretation, and assumption kept apart. Deleted data may or may not remain, depending on the medium and the time since deletion. Encryption and anti-forensics set hard limits. Accuracy, not certainty, is the goal.

## References

- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) - National Institute of Standards and Technology. August 2006. Historical guidance. Accessed 2026-11-27.
- [RFC 3227, Guidelines for Evidence Collection and Archiving](https://www.rfc-editor.org/rfc/rfc3227) - Internet Engineering Task Force. February 2002. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) - Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [ENFSI](https://enfsi.eu/) - European Network of Forensic Science Institutes. Accessed 2026-11-27.
- [DFRWS](https://dfrws.org/) - Digital Forensics Research Workshop. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) - National Institute of Standards and Technology. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) - Digital Corpora Project. Accessed 2026-11-27.
- [The Sleuth Kit Documentation](https://www.sleuthkit.org/sleuthkit/docs.php) - Brian Carrier. Accessed 2026-11-27.
