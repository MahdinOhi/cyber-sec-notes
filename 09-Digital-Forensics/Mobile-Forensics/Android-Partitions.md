---
title: Android Partitions
aliases:
  - Android Partition Layout
  - Android Dynamic Partitions
tags:
  - digital-forensics
  - mobile-forensics
  - android
  - storage
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Module 09
difficulty: intermediate
---

# Android Partitions

> [!info]+ Key idea
>
> Android storage is divided into named partitions such as boot, system, vendor, and userdata. Recent devices place several of them inside a super partition with dynamic logical partitions and use A/B slots for updates, so a partition name alone does not identify a fixed physical region.

Partition layout determines where evidence lives and which parts of a device an acquisition can reach. The userdata partition holds application data and media. The system and vendor partitions hold installed code. The boot partition holds the kernel and recovery image. Metadata and encryption structures may sit in small partitions that are easy to overlook. This note explains the Android partition model, including dynamic partitions and A/B slots, and the forensic consequences of each.

## Fundamentals

### Definition and Purpose

A partition is a contiguous region of storage that the operating system treats as a separate volume. A partition table records the boundaries and names. Each partition can hold a file system, raw data, or boot code.

Android uses partitions to separate concerns. System code is kept separate from user data so that updates can replace the operating system without touching user files. Vendor code is separated so that hardware support can be updated independently. A recovery partition provides a minimal environment for maintenance.

### Why Partition Knowledge Matters

An examiner needs partition knowledge for four reasons.

1. Artifact location. User data is in one partition, logs may be in another, and boot records in a third.
2. Method selection. An acquisition that copies only userdata will miss system and metadata partitions.
3. Interpretation. Two system images may exist because of A/B slots, not because of tampering.
4. Limits. Encryption metadata may live outside the partition that holds the encrypted files.

### History of the Android Partition Layout

Early Android devices used a small set of fixed partitions. A boot partition held the kernel. A system partition held the operating system. A userdata partition held everything the user created. A cache partition held temporary data. Recovery and misc partitions supported maintenance. The layout was simple enough that an examiner could image userdata and expect to find most artifacts.

As devices grew more complex, vendors added partitions. A vendor partition separated hardware support from the framework. A product partition held product-specific applications. A radio or modem partition held baseband firmware. Some devices added two boot partitions for redundant updates. These changes improved maintainability but reduced consistency between models.

The next change was A/B slotting. Updates could be written to an inactive slot and tested before the device switched. This removed the long installation pause but created two copies of bootable code. The final change was dynamic partitioning. Several read-only partitions moved into a shared super partition. Their sizes became metadata rather than geometry.

SP 800-101 Revision 1, published in May 2014, predates most of these changes. It remains the published NIST guide for mobile forensics and is still useful for process. An examiner must supplement it with current device documentation.

### Key Terms

- GPT is the GUID Partition Table, a standard way to describe partitions.
- Userdata is the partition that holds user and application data.
- Boot partition holds the kernel and initial boot image.
- Recovery partition holds a minimal recovery environment.
- Vendor partition holds vendor-provided hardware code.
- Super partition is a physical partition that contains dynamic logical partitions.
- Dynamic partition is a logical partition whose size is assigned from metadata.
- A/B slots are two sets of bootable partitions used for seamless updates.
- vbmeta is a partition that holds verified boot metadata.
- Block device is the operating system's representation of a storage region.

### Common Partition Names

| Partition | Typical content | Forensic value |
|---|---|---|
| boot | Kernel and boot image | Build version, boot configuration |
| init_boot | Newer devices, initial boot stage | Boot chain details |
| system | Android framework and system apps | Installed system components |
| vendor | Vendor HALs and drivers | Device-specific code |
| product | Product-specific apps and resources | Build configuration |
| userdata | User and app data | Primary artifact source |
| cache | Temporary system data | Logs and update remnants |
| recovery | Recovery environment | Recovery tool traces |
| misc | Boot control and charging state | Boot reason, update state |
| metadata | Encryption and filesystem metadata | Key-related structures |
| vbmeta | Verified boot metadata | Boot verification state |

Names vary by vendor. An examiner must read the device's own partition list rather than assume a standard set. A partition that appears on one model may be absent on another, and a familiar name may hold different content. The table is a vocabulary, not a map of any single device.

## Technical Internals

### Partition Tables and Block Devices

Android devices normally use GPT. The table sits near the start of storage and describes each partition with a name, type, and range of logical blocks. The operating system exposes partitions as block devices. On many devices, symbolic links under `/dev/block/by-name/` point to the correct block device for each name.

A logical acquisition through a running device may show these names. A raw image requires a parser that understands GPT. Because GPT includes a backup table at the end of storage, damage to the primary table may not destroy the layout.

### GPT Details Relevant to Mobile

GPT stores a protective MBR, a primary header, partition entries, and a backup header and entry table at the end of storage. Each entry holds a type GUID, a unique GUID, a starting logical block address, and an ending address. The partition name is stored as a UTF-16 string in the entry.

For forensics, three facts matter. First, the backup table can recover a layout when the primary table is damaged. Second, the name in the GPT entry may differ from the symbolic link name exposed by the operating system. Third, logical block addresses depend on the reported block size. A raw image reader that assumes the wrong block size will report wrong offsets.

An examiner should record the GPT entry values rather than relying only on names reported by a running device. This is especially important when the device uses dynamic partitions, where the super partition is the physical entry and the logical partitions are not in GPT at all.

### Static Partitions

Older devices use fixed partitions. Each partition has a fixed size assigned at build time. The userdata partition occupies the remaining space. This layout is simple to image. A copy of userdata contains most forensic artifacts, and a copy of boot or system shows the installed build.

Fixed partitions still vary across vendors. A device may include a radio partition, a modem partition, or vendor-specific regions. An examiner records the full layout before selecting partitions for acquisition.

### Dynamic Partitions and the Super Partition

Recent Android versions use dynamic partitions. A physical super partition contains several logical partitions. A metadata structure describes the names and sizes. System, vendor, product, and other read-only partitions may all live inside it.

This changes acquisition. A raw copy of the super partition is not the same as a copy of the system partition. The logical partition boundaries must be read from metadata. Some tools can reconstruct them. Others cannot. A tool that reports a missing system partition may simply not support dynamic partitions.

Dynamic partitions also allow resizing during updates. The size of a logical partition can change between builds. An examiner must not treat a size value as a constant across devices.

The metadata that describes dynamic partitions is itself structured. It records a sequence number, a list of groups, and a list of partitions with their names and extents. An extent is a range of blocks inside the super partition. A logical partition may have more than one extent. A tool that reconstructs the partition must use the metadata version that the device actually used, because an older metadata version may describe an older layout.

For forensic work, the safest approach is to acquire the entire super partition and preserve its metadata alongside it. Reconstructed logical partitions are then derived output. The examiner records the metadata version and the tool used. A second examiner can reproduce the same logical view from the preserved super image and metadata.

Dynamic partitions are commonly paired with A/B slotting. The logical partitions may exist in both slots with different content. The active slot decides which set the operating system mounted. An acquisition that extracts a logical partition by name without specifying the slot may collect the wrong copy.

### File System Types Across Partitions

Different partitions may use different file systems. Userdata commonly uses ext4 or F2FS. System partitions may use ext4 images, EROFS, or compressed read-only formats. Boot partitions often hold a raw image with a header rather than a conventional file system. Metadata partitions may hold structured binary data without a file system at all.

This variety affects tool selection. A generic file system parser can list userdata but may skip a boot image. A tool that reads raw images may extract a kernel image but not interpret the ramdisk. An examiner runs the right parser for each partition and records which parser was used. A negative result from the wrong parser is not evidence that the partition is empty.

Partition size also matters. Small partitions such as misc and metadata may hold only a few kilobytes of structured data. They are easy to omit from an acquisition focused on large partitions. Their content can still be decisive for boot state or encryption.

### A/B Slots and Seamless Updates

Many devices keep two bootable sets of partitions, commonly called slot A and slot B. During an update, the inactive slot receives the new code. After a successful boot, the inactive slot becomes active. The previous slot remains as a fallback.

Forensic consequences are important.

- Two boot or system images may exist with different build dates.
- The active slot must be read from boot control metadata before interpreting which build ran.
- An artifact in the inactive slot may be from an older operating system version.
- A failed update may leave one slot partially written.

The examiner records both slots and the active slot. A finding that ignores slot state may attribute an artifact to the wrong operating system version.

### Boot, Recovery, and Verified Boot

The boot partition contains the kernel and a ramdisk. The recovery partition contains a minimal environment used for updates and factory reset. Verified boot uses signed metadata in vbmeta to check the boot image and other partitions.

Unlocking the bootloader usually wipes userdata. That is why an examiner must not unlock the bootloader on evidence. A test device may be unlocked for research, but the original device must remain untouched.

Recovery partitions can hold logs from maintenance operations. A device that was factory reset may still show evidence of the reset in misc or recovery logs. Those records show that a reset occurred. They do not show who initiated it.

### Safety and Authorization

Partition work can damage a device. Writing to a boot or metadata partition can prevent the device from starting. Commands that read properties and list block devices are safe. Commands that flash, format, unlock, or reboot into recovery are not safe on evidence. Keep a clear separation in your notes between read-only observation and state-changing action. On a lab device, state changes are acceptable when they are part of a documented exercise. On evidence, they require explicit authorization and a risk assessment.

### Boot Control and Boot Reason

The misc partition and boot control metadata hold small values that describe boot state. Common values include the active slot, the number of boot attempts, and a flag indicating that the system should boot into recovery. After an update, the device may mark the new slot as successful only after it boots correctly. If it fails, the device may fall back to the old slot.

These values help answer narrow questions. A boot attempt counter can show that a slot failed repeatedly. A recovery flag can show that a recovery boot was requested. Neither value identifies a person. Both can be set by an automatic update process.

An examiner who finds a device in recovery mode should record that state before any interaction. Booting the device normally can clear flags and destroy the record. The original state is part of the evidence.

### Userdata and Encryption Metadata

The userdata partition holds application files, media, and system settings. On devices with full disk encryption, an encryption footer sits at the end of the partition and holds metadata about the encrypted state. On devices with file-based encryption, keys and policies are held in metadata areas and in the key store.

The metadata partition is small and easy to miss. It may hold file system metadata used by encryption. A collection that copies only userdata may still produce files that cannot be decrypted because related key material lives elsewhere. The examiner records whether metadata partitions were included.

### Overlay and Mounted Views

Android may present a combined view of several partitions at a single mount point. System directories can be overlaid with vendor or product directories. An acquisition that reads the mounted view sees the combination. An acquisition that reads each partition image sees the components separately.

Both views are valid. They answer different questions. The mounted view shows what applications saw. The partition view shows what storage held. The examiner states which view was collected.

## Forensic Analysis

### Observable Evidence

Partition-level evidence includes names, sizes, start offsets, file system types, labels, and boot slot state. These facts show how the device organized storage at collection time.

Artifact value varies by partition.

- Userdata holds the main evidence.
- System and vendor show the installed software.
- Boot and vbmeta show boot configuration and verification state.
- Misc may hold boot reason and update state.
- Cache may hold update packages and temporary logs.
- Metadata may hold encryption structures.

### Interpretation Rules

An examiner follows these rules.

1. Record the partition list from the device and from the image separately.
2. Note the active A/B slot.
3. Distinguish physical partitions from dynamic logical partitions.
4. State whether the acquisition copied whole partitions or only files.
5. Do not infer user action from a build version or boot reason.

### Supported and Unsupported Conclusions

A boot partition with build X shows that build X is present in that slot. It does not prove that the device was running build X at a given time unless the active slot is known. A cache partition with an update package shows that an update package was staged. It does not prove that the user chose to install it. A recovery log with a wipe entry shows that a wipe operation ran. It does not identify the person who started it.

Alternative explanations include automatic updates, carrier provisioning, device management policy, and factory servicing.

### Reliability and Correlation

Partition metadata written by the operating system is more reliable than application content. A GPT entry is structural. A boot reason in a small partition is written by boot control code. A cached update package is a file that could be copied from elsewhere.

Correlation helps. An active slot can be compared with a reported OS version. A build date in a system partition can be compared with an update log. A wipe record can be compared with the absence of userdata. Each source remains separate.

## Practical Implementation

### Lab Environment

Use an Android emulator or a personal test device. The commands below are read-only and do not change the device.

### Example: Listing Block Devices by Name

```bash
#!/usr/bin/env bash
# Authorized lab device only. Read-only partition listing.
set -euo pipefail

work="$HOME/mobile-lab/android-partitions"
mkdir -p "$work"

adb shell ls -l /dev/block/by-name/ > "$work/block-by-name.txt"
adb shell getprop ro.boot.slot_suffix > "$work/active-slot.txt"
adb shell getprop ro.build.version.release > "$work/os-version.txt"

cat "$work/active-slot.txt" "$work/os-version.txt"
head -n 10 "$work/block-by-name.txt"
```

Purpose: the script records named block devices and the active slot. Installation: install Android platform tools and enable USB debugging on the test device. Syntax: `ls -l` lists symbolic links, `getprop` reads a property. Privileges: no root is required, although some devices hide names without elevated access. Expected output: a slot suffix such as `_a` or `_b`, an OS version, and a list of symbolic links. Interpretation: the slot suffix identifies the active slot. Errors: a missing property may mean the device does not use A/B slots. Limitations: the listing shows names, not content. It does not prove that each partition was acquired.

Validation status: NOT_TESTED.

### Example: Parsing a Synthetic Partition Listing

```python
from pathlib import Path

source = Path.home() / "mobile-lab" / "android-partitions" / "block-by-name.txt"
target = Path.home() / "mobile-lab" / "android-partitions" / "partition-names.txt"

names = []
for line in source.read_text(encoding="utf-8").splitlines():
    parts = line.split()
    if len(parts) >= 2 and "/" in parts[-1]:
        names.append(parts[-2])

target.write_text("\n".join(sorted(set(names))) + "\n", encoding="utf-8")
print(f"Found {len(set(names))} partition names")
```

Objective: the script extracts partition names from a symbolic link listing. Dependencies are the Python standard library. Expected output is a count line and a text file of names. Interpretation: the names reflect what the running operating system exposed. They may omit dynamic partitions that are not mounted. Error handling: a missing file raises `FileNotFoundError`. Limitations: the parser assumes a specific `ls -l` layout and is not a robust tool for casework.

Validation status: NOT_TESTED.

### A Case Pattern: Two System Builds

Consider a synthetic case where an examiner images both boot slots. Slot A reports build version 14 with a build date in March. Slot B reports build version 14 with a build date in June. The active slot is A. A quick conclusion might be that the June update was never installed. The careful reading is different.

The June build was written to slot B during an update attempt. The device either did not switch slots or switched back after a failure. The operating system reported build A because A was active. Both observations are true. The examiner reports both builds, the active slot, and the uncertainty about why the switch did not occur.

Alternative explanations include a cancelled update, a failed verification, a device management policy, or an incomplete acquisition of boot control metadata. The examiner does not choose one without supporting records.

### Validation Notes

Validate a partition acquisition on a test device with a known layout. Confirm that the tool lists the same partitions as the device properties, that it reports the correct active slot, and that it preserves the metadata needed to interpret dynamic partitions. If the tool cannot read a partition, record that fact. A missing partition in a report is a limitation, not an empty partition.

### Command Notes

The `adb shell ls -l /dev/block/by-name/` command lists symbolic links. Each link points to a block device node. The link name is the partition name used by the device. A device that hides these links without elevated access will produce an error. In that case, the examiner records the error and uses a different documented method. Guessing block device paths is not acceptable.

The `getprop ro.boot.slot_suffix` command reads the active slot reported by the bootloader. Some devices report an empty value because they do not use A/B slots. An empty value is a valid observation. The examiner does not infer a slot from partition names alone.

Both commands are read-only. They do not modify the device. The output is volatile system state, so it is saved to the working folder and hashed immediately. A working folder is not a substitute for original evidence.

A complete case record states which partitions were copied, which were listed but not copied, and which could not be listed. This three-way distinction is more useful than a single statement that an acquisition succeeded. It also makes it possible to explain why a particular artifact was not found. A missing artifact may be absent from the device, present in a partition that was not copied, or present but encrypted.

## Advanced Topics and Limitations

### Imaging Dynamic Partitions

A laboratory image of a dynamic layout should preserve the super partition and its metadata. A tool that extracts logical partitions must record the metadata it used. Without that record, a second examiner cannot reproduce the boundaries. A logical partition image is derived data and must be labelled as such.

### Comparison with iOS Volumes

iOS does not expose the same partition names to an examiner. APFS uses containers and volumes instead. A sealed system volume holds the operating system, and a separate data volume holds user content. There is no direct equivalent of the Android vendor partition visible in normal acquisition. The comparison matters because a tool trained on Android concepts may look for partitions that do not exist on iOS.

Both platforms separate system code from user data. Both use a verified boot chain. Both keep encryption metadata outside the main user data area. The examiner applies the same reasoning about scope and state, even though the structures differ.

### Vendor Variations

Some vendors add partitions for modem firmware, trust zone code, or manufacturer services. Names are not standard. An examiner should never map a vendor partition to a generic role without documentation. A partition called `modem` may hold more than radio firmware. A partition called `cache` may hold vendor logs rather than generic cache data.

### Anti-Forensic Indicators

A mismatch between the reported active slot and the build reported by the operating system deserves investigation. A partition that is unexpectedly small may indicate a failed update. A missing metadata partition may indicate a deliberate change or an incomplete acquisition. These are hypotheses and require corroboration.

### Limits to State

- The partition list came from the running device or from a parser of a raw image.
- A/B slots may mean that more than one system build is present.
- Dynamic partitions are logical regions defined by metadata, not fixed physical regions.
- The acquisition may not have copied every partition.
- Encryption metadata outside userdata may be required to decrypt files.
- The examples are synthetic and were not executed for this note.

### Quick Review

Ask three questions of every partition. Is it physical or dynamic? Which A/B slot does it belong to? Was it copied or only listed? The answers determine what a negative finding means.

## Summary

Android partitions separate boot code, system software, vendor code, and user data. Fixed layouts are simple, while dynamic partitions and A/B slots require metadata to interpret. An examiner records the partition list, the active slot, and the acquisition scope before drawing conclusions. Metadata partitions must not be overlooked when encryption is present.

The central lesson is that a partition name is a label assigned by a particular device build. It is not a universal category. Record what the device reported, preserve the metadata that gives the label meaning, and describe any reconstruction as derived output. Doing so keeps the acquisition repeatable and the findings defensible.

## References

- [Android Open Source Project: Partitions and filesystems](https://source.android.com/docs/core/ota/modular-system) — Google. Accessed 2026-11-27.
- [Android Open Source Project: Dynamic partitions](https://source.android.com/docs/core/ota/dynamic-partitions) — Google. Accessed 2026-11-27.
- [Android Debug Bridge documentation](https://developer.android.com/studio/command-line/adb) — Google. Accessed 2026-11-27.
- [Android Open Source Project](https://source.android.com/) — Google. Accessed 2026-11-27.
- [NIST SP 800-101 Rev. 1, Guidelines on Mobile Device Forensics](https://csrc.nist.gov/pubs/sp/800/101/r1/final) — NIST. May 2014. Accessed 2026-11-27.
- [GPT specification background](https://uefi.org/specs/UEFI/2.10/05_GUID_Partition_Table_Format.html) — UEFI Forum. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
