---
title: Android Data Partitions
aliases:
  - Android Partition Layout
  - Android /data /system /vendor
tags:
  - digital-forensics
  - mobile-forensics
  - android
  - partitions
type: architecture
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Android and iOS Depth
difficulty: advanced
---

# Android Data Partitions

> [!info]+ Key idea
>
> Android stores the operating system, vendor code, and user data in separate partitions. System partitions are usually read-only, while user data is writable and encrypted. For an examiner, the partition map decides where artifacts live and which parts of an image can be read.

> [!warning]+ Evidence integrity rule
>
> Preserve the original device or image. Analyze a verified working copy. Record the device identifier, acquisition method, tool name and version, timezones, and every transfer. A matching hash supports integrity. It does not prove authenticity or correct collection.

---

## 1. Fundamentals: Why Android Uses Partitions

A partition is a distinct region of storage that the operating system treats as a separate file system. Android uses several partitions because different data has different needs. The operating system must be protected from user changes. Vendor drivers must match the hardware. User data must be writable and protected by encryption. Recovery software must be available even if the main system fails. Separating these into partitions makes each goal easier to achieve.

For an examiner, the partition map is the first thing to establish. It tells where to look for artifacts. Application data lives in the user data partition. System applications and configuration live in the system partition. Driver binaries live in the vendor partition. A logical acquisition through a shell may see only part of this map. A physical image may contain all of it, with some parts encrypted.

Partitions also carry version and integrity information. A build fingerprint describes the system partition. A boot image contains the kernel and a ramdisk. A/B devices keep two copies of the system so updates can be applied safely. Each of these details affects how an examiner interprets an image.

### 1.1 Core terminology

| Term | Meaning |
|---|---|
| Partition | A separate storage region with its own file system |
| /system | The partition holding the Android operating system |
| /vendor | The partition holding hardware-specific code |
| /data | The partition holding user and application data |
| /boot | The partition with the kernel and ramdisk |
| /recovery | The partition with recovery software |
| Dynamic partition | A partition allocated inside a super partition |
| A/B update | A scheme with two slots for seamless updates |
| FBE | File-based encryption, per-file keys for user data |
| Mount point | The path where a partition appears in the file tree |

### 1.2 A simple example

Consider a device with a 128 gigabyte storage chip. The system partition occupies a few gigabytes and is read-only. The vendor partition holds drivers. The boot partition holds the kernel. The user data partition occupies most of the space and holds every application and file. An examiner who images the whole chip gets all of these regions. An examiner who uses a shell gets a view of the mounted file tree, which may hide raw partitions.

On a modern device the user data partition is encrypted. The system partition is not. This means an examiner can often hash the system partition to verify it matches a factory image, while the user data partition remains unreadable without keys. The two outcomes are independent. One supports an integrity check; the other sets a limit on content analysis.

### 1.3 Why the layout evolved

Early Android devices used fixed partitions with a small system area. As operating systems grew, vendors needed more flexibility. Dynamic partitions were introduced to allocate space for system, vendor, and product images inside a single super partition. A/B updates added two slots so an update could be written to the inactive slot and activated at boot. These changes mean that a modern device may not match the simple partition list of an older textbook. Always inspect the actual device.

### 1.4 Partition roles in forensics

Each partition answers a different question. The boot partition tells which kernel and ramdisk are present. The system partition tells which Android version and preinstalled applications are present. The vendor partition tells which hardware support is present. The data partition tells what the user and applications stored. The cache partition may hold temporary update files. An examiner chooses partitions based on the questions in scope.

---

## 2. Technical Internals: The Partition Map

### 2.1 Common partitions

The table below lists common partitions and their typical contents. The exact list varies by vendor and Android version.

| Partition | Typical content | Writable |
|---|---|---|
| `/boot` | Kernel, ramdisk, boot configuration | Normally read-only |
| `/system` | Android framework, system applications | Read-only on modern devices |
| `/vendor` | Hardware-specific drivers and HAL modules | Read-only |
| `/product` | Product-specific applications and configuration | Read-only |
| `/data` | User data, application data, settings | Writable and encrypted |
| `/cache` | Temporary files and update data | Writable |
| `/recovery` | Recovery operating system | Read-only |
| `/metadata` | Encryption metadata and merge state | Special |
| `/super` | Container for dynamic partitions | Special |

### 2.2 The system partition

The system partition holds the Android framework, system applications, and default configuration. It is mounted read-only on modern devices. Verified boot protects it from modification. Its build fingerprint is one of the most useful identity facts an examiner can collect. A hash of the system partition can be compared with a published factory image. A match supports a claim that the partition matches that image at the time of acquisition.

### 2.3 The vendor partition

The vendor partition holds hardware abstraction layer modules and drivers. It is separate from the system partition so vendors can update drivers independently. It is normally read-only and covered by verified boot. For an examiner it helps identify the exact device variant. Two devices with the same Android version can have different vendor partitions.

### 2.4 The data partition

The data partition holds user data and application data. It is writable and encrypted on modern devices. Its structure includes `/data/data/` for application private files, `/data/media/` for user media presented as `/sdcard`, and `/data/system/` for system configuration. It also holds package metadata and credential records. Because it is encrypted, a physical image may not reveal its content without keys. File-based encryption applies keys per file or per directory, which creates a layered access model.

### 2.5 Dynamic partitions and the super partition

Dynamic partitions are logical partitions allocated inside a super partition. The system, vendor, and product images may live inside the super partition rather than as fixed physical regions. This allows the device to allocate space at update time. An examiner who looks for a fixed system partition may not find it as a separate physical region. Partition inspection tools must understand the dynamic layout. Record the dynamic partition metadata and the slot state.

### 2.6 A/B slots

Many devices have two slots, named `a` and `b`. One slot is active and the other holds the update or the previous version. Partitions may be named with a suffix, such as `system_a` and `system_b`. An examiner must record which slot is active. An artifact found in the inactive slot may belong to a previous operating system version. That is a legitimate explanation for version differences.

The diagram below shows the relationship between physical storage and logical partitions.

```mermaid
flowchart TD
  CHIP["Storage chip"] --> SUPER["Super partition"]
  CHIP --> DATA["Data partition encrypted"]
  CHIP --> BOOT["Boot partition slot a and b"]
  CHIP --> META["Metadata partition"]
  SUPER --> SYS["Logical system partition"]
  SUPER --> VEN["Logical vendor partition"]
  SUPER --> PROD["Logical product partition"]
  DATA --> APP["/data/data application directories"]
  DATA --> MEDIA["/data/media user media"]
  DATA --> SYSCONF["/data/system configuration"]
```

The diagram separates physical regions from logical partitions. The super partition holds several logical system images. The data partition holds all user content. The metadata partition supports encryption and update state. An examiner should map both layers before deciding what an image contains.

### 2.7 Mount points and the merged view

An operating system presents partitions as directories in one file tree. A partition is mounted at a path such as `/system` or `/data`. A shell that lists `/` sees the merged view, not the partition boundaries. To see the boundaries, an examiner uses partition tables and mount information. The distinction matters because a file path alone does not say which partition holds it.

### 2.8 Wear and trimming on flash storage

Mobile devices use flash storage. Deleted data may be removed by trim operations, which tell the storage controller that blocks are no longer needed. Wear leveling spreads writes across the chip. These behaviors limit recovery of deleted files from the data partition. An examiner should not assume that deleted data can be carved from a mobile image as on a hard disk. See `04-Disk-Forensics/` and `05-File-System-Analysis/` for the underlying concepts.

---

## 3. Forensic Analysis: Interpreting Partition Evidence

### 3.1 Observable evidence

Observable partition facts include the partition table, partition names and sizes, file system types, mount points, slot state, and whether each partition is encrypted. Commands such as `lsblk`, `df`, and `mount` reveal parts of this on a device where access is permitted. Image tools reveal the table directly. Each observation must be recorded with its source.

- Observation: the active slot is `a` and `system_a` is present.
- Interpretation: slot `a` holds the running system image.
- Assumption to avoid: assuming slot `b` is empty or unused.

### 3.2 Artifact creation and storage

System artifacts are created by the vendor and updated through official updates. Vendor artifacts are created for the hardware. Data artifacts are created by the user and applications. Cache artifacts are created by the system during operations. Each has a different expected lifetime. System and vendor artifacts are stable between updates. Data artifacts change constantly. Cache artifacts are volatile.

### 3.3 Supported conclusions

A hash match between the system partition and a published image supports a claim that the partition matched that image. An active slot observation supports a claim about the running system. A read-only mount supports a claim that the partition was mounted read-only at the time of the query. Each claim is about the device state at acquisition.

### 3.4 Unsupported conclusions and alternatives

A system partition hash match does not prove that no application data was modified. An inactive slot may hold an older version, not a failed update. An encrypted data partition does not prove that hidden files exist. Alternative explanations for version differences include pending updates, vendor variants, and sideloaded system images. List them.

### 3.5 Reliability and limitations

Partition tables are reliable when read from an image with a documented tool. Live mount information is a snapshot. Dynamic partition metadata can change during updates. Encryption hides content but not necessarily structure. Correlate partition facts with build properties and package metadata. Record disagreements.

### 3.6 Correlation with other evidence

Correlate the active slot with the reported build fingerprint. Correlate the data partition structure with application directories from [[Android-Application-Sandbox]]. Correlate encryption state with [[Android-Device-Encryption]]. Agreement across sources raises confidence. Disagreement needs an explanation before a finding is written.

### 3.7 Worked example

An examiner images an authorized test device. The partition table shows two slots. The active slot is `a`. The system partition for slot `a` hashes to the same value as a published factory image for that model. The data partition is encrypted. The examiner reports three findings. First, the active system partition matched the reference image. Second, the data partition was encrypted. Third, the inactive slot was not examined because it was outside scope. The examiner does not claim that the device was never modified, only that the active system partition matched the reference.

### 3.8 Documentation checklist

Record the device model, serial, active slot, full partition table with names, sizes, and file system types, mount points, encryption state per partition, the tool name and version, the image hash, and the acquisition time in two timezones. Note which partitions were acquired and which were not. Record every read error verbatim.

---

## 4. Practical Implementation: Inspecting Partitions

The commands below are for an authorized emulator or test device. Output shown is illustrative. Validation status is `NOT_TESTED`.

### 4.1 Listing partitions from a shell

```bash
adb shell lsblk
adb shell df -h
adb shell mount
adb shell getprop ro.boot.slot_suffix
```

`lsblk` lists block devices. `df -h` shows file system sizes. `mount` shows mounted partitions. The last command reports the active slot where supported. Expected output is a set of device names and mount points. Interpretation: these describe the live view. Errors: options vary by build. Limitations: a standard shell may hide raw block devices.

### 4.2 Inspecting a raw image

```bash
mmls android_image.img
fsstat -o 2048 android_image.img
fls -o 2048 android_image.img
```

Purpose: read the partition table and file system metadata from an image. Installation: The Sleuth Kit. Syntax: `mmls` prints the partition table, `fsstat` prints file system information, and `fls` lists files. The offset value depends on the image layout. Expected output is a table of partitions and directory entries. Interpretation: these are read-only observations. Errors: a wrong offset produces invalid results. Limitations: encrypted partitions show no meaningful file names.

### 4.3 A Python partition table summary

Objective: parse a simple `mmls` text output into a table. Dependencies: Python 3.10 or later, standard library.

```python
# NOT_TESTED - illustrative example for an authorized lab
import csv
import re
import sys
from pathlib import Path

source = Path(sys.argv[1])
out = Path(sys.argv[2])
rows = []
for line in source.read_text(encoding="utf-8").splitlines():
    match = re.match(r"\s*(\d+)\s+(\S+)\s+(\S+)\s+(\d+)\s+(\d+)\s+(\d+)\s+(.*)", line)
    if match:
        rows.append(match.groups())
with out.open("w", newline="", encoding="utf-8") as handle:
    writer = csv.writer(handle)
    writer.writerow(["slot", "start", "end", "sectors", "description"])
    for row in rows:
        writer.writerow([row[0], row[3], row[4], row[5], row[6]])
print(f"parsed {len(rows)} partition rows")
```

The script uses a regular expression to extract numeric fields from `mmls` output. Execution: `python3 part_summary.py mmls.txt lab_output/partitions.csv`. Expected output is a count. Interpretation: the CSV aids review. Error handling: unmatched lines are skipped. Evidence integrity: the text capture is read-only input. Limitation: the pattern depends on `mmls` formatting and must be checked.

### 4.4 Verifying a system partition hash

```bash
sha256sum system_a.img > lab_output/system_hash.txt
```

Purpose: bind the system partition image to a digest. Syntax: `sha256sum` prints the hash and path. Expected output is one line. Interpretation: compare the digest with a published reference for the same model and build. Errors: a wrong file produces a mismatch. Limitations: a match supports integrity of the copy, not authenticity of the device. Store the output in the working directory.

### 4.5 Avoiding writes to mounted partitions

Never mount an evidence image read-write. Use a write blocker or a read-only loop mount where the tool supports it. Work on a verified copy. Record the mount command and options. A write to a system or data partition changes the evidence and can invalidate the acquisition.

---

## 5. Advanced: Complex Layouts and Limits

### 5.1 Automation of partition triage

A script can capture the partition table, mount list, slot state, and build properties for each device. Store each capture with a hash. Aggregation supports questions about layout variants across a fleet. Automation ensures consistency, but every result still needs review.

### 5.2 Timeline construction

Partition timestamps include file system creation times and update times. These anchor the operating system history. Place them on a timeline with package installation times and application data times. Convert to one timezone and keep originals. A file system creation time may reflect a factory image or a service replacement. State the uncertainty.

### 5.3 Cross-source correlation

Correlate the active slot and build fingerprint with vendor documentation. Correlate data partition structure with application data paths. Correlate encryption state with the presence of a lock screen in other evidence. Each comparison is a hypothesis test. Record the result and the confidence.

### 5.4 Encrypted evidence

A physical image of an encrypted data partition yields encrypted blocks. An examiner can still record partition size, encryption metadata, and structure. A logical acquisition may yield clear files through the operating system. Keep these views separate. Do not describe encrypted blocks as if they were files.

### 5.5 Anti-forensic indicators

An unexpected partition, a custom recovery, an inactive slot with a different build, or a missing verified boot state deserves attention. Each has a legitimate explanation. A developer may add partitions. A carrier may ship different slots. Report observations and alternatives.

### 5.6 Large-scale processing

Fleet analysis can compare partition layouts and hashes. Differences flag devices that need individual review. Store the raw partition table capture with each device record. Derived summaries are analytical output.

### 5.7 Research considerations

Partition layouts change as devices adopt dynamic partitions and new update schemes. Verify tools against the device version before relying on them. Treat new layout claims as hypotheses until tested on a controlled device. Keep a record of which tool versions understood which layouts so a past result can be re-evaluated later.

### 5.8 Final caution

A partition map describes storage structure. It does not describe user actions. Write findings at the structure level and keep interpretation separate. A partition name tells an examiner where to look. It does not tell who put a file there or why. The chain from structure to content to person must be built with separate evidence at each step. Record the partition facts in a table and keep the interpretation in a separate paragraph so the two never blur together.

### 5.9 The boot partition in detail

The boot partition contains the Linux kernel and a ramdisk. The ramdisk holds files needed early in the boot process, including the initial file system and recovery instructions. On many devices the boot partition also carries signing information verified by the bootloader. An examiner who can read the boot partition can hash it and compare it with a published boot image. A match supports a claim that the boot components match that release. A difference may reflect a custom recovery, an unlocked device, or a vendor variant. Each of these has a legitimate context, so the report should describe the difference without assuming wrongdoing.

The ramdisk may contain scripts that run at boot. These scripts can reveal configuration such as which partitions are mounted and which services start. They are part of the operating system, not user data. An examiner should not treat a boot script as evidence of a user action. It describes how the device starts.

### 5.10 The cache and metadata partitions

The cache partition holds temporary data used by updates and recovery. It is writable and may contain logs from update attempts. Because it is temporary, its contents are unreliable as a history. A file in cache may be old or newly written. The metadata partition holds encryption metadata and update state. It is small but important. It may contain the state that tells the device which slot is active and whether an update is pending. An examiner records its presence and size but should not expect user artifacts there.

### 5.11 User media and the sdcard view

Users often think of their files as living on an SD card. On most modern phones there is no removable card. The path presented as `/sdcard` is actually a view of the data partition under `/data/media/`. The media store provides a database of file metadata. An examiner can find media files in the data partition image and metadata in a separate database. The two sources should be correlated. A file may exist without a media store record if it was copied directly. A media store record may exist after the file was deleted. Neither source alone is definitive.

### 5.12 Read-only mounts and verification

Modern Android mounts system and vendor partitions read-only. This supports verified boot because the running system cannot be changed by ordinary processes. An examiner who observes a read-only mount can state that the partition was mounted that way at query time. This is a snapshot. A device with a custom build may mount it differently. Correlate the mount option with the bootloader state and build fingerprint. Do not conclude that the partition can never be written.

### 5.13 A worked partition comparison

An examiner has an authorized image of a test device and a published factory image for the same model. The partition tables match in names and sizes. The system partition hash matches the reference. The vendor partition hash differs. The examiner investigates and finds that the published reference is for a different carrier variant. The vendor partition legitimately differs between variants. The report states that the system partition matched and the vendor partition differed, then explains the carrier variant with a source. The examiner does not report an integrity failure. This example shows why a mismatch must be investigated before interpretation.

### 5.14 Limitations of physical imaging on mobile devices

Physical imaging of a mobile device differs from disk imaging. The storage is inside the device and may not be directly accessible. Acquisition may require a vendor interface or a special mode. The flash controller may hide physical blocks through wear leveling. Encryption may make the recovered bytes unreadable. An examiner should document the acquisition method and its limits rather than assume a bit-for-bit copy of user data. A matching hash of the acquired image supports integrity of that image. It does not guarantee that all logical data was captured.

### 5.14a File system types across partitions

Partitions may use different file systems. Older devices used YAFFS or ext4 for user data. Newer devices commonly use F2FS (Flash-Friendly File System) for the data partition because it suits flash storage. System partitions may use ext4 or a read-only image format. An examiner must identify the file system before choosing a parser. Using a tool built for ext4 on an F2FS partition will produce errors or misleading results. Record the detected file system type and the tool used to detect it. If a tool cannot parse the file system, state that limitation and do not infer content from raw bytes.

### 5.14b The product and odm partitions

Some devices add a product partition and an odm partition. The product partition holds applications and configuration specific to a product line. The odm partition holds changes made by the original design manufacturer. These partitions allow one system image to serve several hardware variants. An examiner who sees unfamiliar partitions should record them and look up the vendor documentation before assigning a role. Guessing the purpose of a partition from its name alone is unsafe. The role can be confirmed by listing its contents and comparing with vendor documentation.

### 5.15 Reporting structure

A clear partition report has four parts. First, list the acquisition method and image hash. Second, present the partition table with names, sizes, and file systems. Third, state the active slot and the encryption state of each partition. Fourth, give findings with explicit limitations. Keep observations in a table and interpretations in prose. Do not mix them. This structure lets a reviewer see exactly what was observed and how each conclusion was reached.

> [!note]+ Key limitation
>
> Inspect only devices you own or are authorized to examine. Never modify partitions on evidence. All examples here assume an emulator or a test device you control.

---

## References

- [Android Partition Layout](https://source.android.com/docs/core/ota/modular-system) — Android Open Source Project. Accessed 2026-11-27.
- [Dynamic Partitions](https://source.android.com/docs/core/ota/dynamic-partitions) — Android Open Source Project. Accessed 2026-11-27.
- [Android Verified Boot](https://source.android.com/docs/security/verifiedboot) — Android Open Source Project. Accessed 2026-11-27.
- [File-Based Encryption](https://source.android.com/docs/security/encryption/file-based) — Android Open Source Project. Accessed 2026-11-27.
- [The Sleuth Kit Documentation](https://www.sleuthkit.org/sleuthkit/docs.php) — Sleuth Kit Project. Accessed 2026-11-27.
- [NIST SP 800-101 Rev. 1, Guidelines on Mobile Device Forensics](https://csrc.nist.gov/pubs/sp/800/101/r1/final) — NIST. May 2014. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [SWGDE Digital Evidence Guidance](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
