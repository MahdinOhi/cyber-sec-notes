---
title: EFI System Partition
aliases:
  - ESP
  - EFI Boot Partition
tags:
  - digital-forensics
  - disk-forensics
  - boot
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Storage Fundamentals
difficulty: intermediate
---

# EFI System Partition

> [!info]+ Key idea
>
> The EFI System Partition is a small FAT formatted partition that holds boot applications and firmware configuration. Because firmware reads it before the operating system starts, it can reveal boot configuration, dual boot setups, and boot level malware.

The EFI System Partition, or ESP, is the place where a UEFI system stores the programs that start an operating system. It is small, usually formatted with a FAT file system, and given a specific partition type. For forensics, it is valuable because it records the boot configuration of a system and may hold evidence of bootkits or multiple installed operating systems.

This note explains the ESP and its role in the boot process. It starts with the purpose and location of the partition. It then describes the typical file layout, boot applications, and firmware variables. The forensic sections cover boot configuration evidence and its limits. The practical section gives safe ways to inspect an ESP. The advanced section covers Secure Boot, measured boot, and boot level malware.

## 1. Fundamentals: The Boot Partition

### 1.1 Definition and purpose

The EFI System Partition is a partition that contains boot loaders, device drivers, and configuration files used by firmware based on the Unified Extensible Firmware Interface, or UEFI. Firmware looks for this partition when the computer starts. It loads an EFI application from the partition, and that application starts the operating system.

The purpose of the ESP is to separate firmware visible boot code from the operating system's own files. This lets firmware start different operating systems without understanding their file systems. It also provides a standard location for boot applications from multiple vendors.

### 1.2 Location and size

On a GPT disk, the ESP has a specific partition type GUID. On an MBR disk that supports UEFI, it may use type byte 0xEF. The partition is commonly between 100 and 500 megabytes, though larger sizes appear. It is usually formatted with a FAT file system, often FAT32. The FAT format is chosen because firmware can read it with a simple driver. See `05-File-System-Analysis/` for FAT internals.

An examiner identifies the ESP by its partition type and by its contents. A FAT partition with an `EFI` directory and `.efi` files is consistent with an ESP. The type field is a hint, and the contents confirm it.

### 1.3 The UEFI boot process

The boot process has several steps. Firmware runs a power on self test. It reads non-volatile boot variables that list boot entries. Each entry names an EFI application and its path on the ESP. Firmware loads that application. The application may present a menu or directly start an operating system loader. The operating system then takes control.

The fallback path uses a fixed file name. On an x86-64 system, firmware may load `EFI\BOOT\BOOTX64.EFI` from the ESP when no valid boot entry exists. This fallback is important because removable drives and new installations use it. An examiner who finds that file can infer a standard boot path.

```mermaid
flowchart TD
  A["Firmware power on self test"] --> B["Read boot variables"]
  B --> C["Locate EFI System Partition"]
  C --> D["Load EFI application from ESP"]
  D --> E["Operating system loader starts"]
  E --> F["Operating system takes control"]
```

The diagram shows the path from power on to operating system. The ESP appears in the middle, between firmware and the loader. Evidence in the ESP therefore reflects the boot configuration, not the running system's file activity.

### 1.4 Typical contents

A typical ESP contains an `EFI` directory with subdirectories for each installed operating system or vendor. Each subdirectory holds `.efi` applications, fonts, and configuration files. A Microsoft Windows installation usually has an `EFI\Microsoft\Boot` directory with a boot application and a Boot Configuration Data file. A Linux installation may have a directory for the distribution's bootloader. A firmware vendor may keep driver files in a separate directory.

The file names and directories are useful clues. A boot application from an unexpected vendor may indicate a dual boot setup or a bootkit. A recent file in the ESP may reflect an operating system update. Timestamps in the ESP record file system events, not human actions. See `05-File-System-Analysis/` for timestamp semantics.

> [!note]+ Observation and interpretation
>
> Finding two operating system loader directories in the ESP supports the statement that two bootloaders are present. It does not prove that a person dual booted the system intentionally or that both systems were used.

### 1.5 Legacy BIOS versus UEFI boot

A legacy BIOS system boots by loading the Master Boot Record and transferring control to boot code in the first sector. A UEFI system boots by reading firmware variables and loading an EFI application from the ESP. The two models leave different evidence. A legacy disk has boot code in the MBR. A UEFI disk has an ESP with EFI applications.

A disk may contain structures from both models. A converted installation may keep an MBR boot sector while also carrying an ESP. An examiner records both and avoids assuming that one model was used in a particular boot. Firmware settings and boot logs are better evidence of the boot path than disk structures alone.

Some firmware supports a compatibility module that allows legacy boot on a UEFI system. When that module is enabled, the system may boot through the MBR even though the disk has an ESP. A report should therefore describe the structures found and state that the actual boot path was not determined from the disk alone. This is a small but useful limits statement.

### 1.6 The ESP as a small file system

Although the ESP is small, it is a complete file system. It has directory entries, allocation structures, and file data. A FAT file system stores metadata in directory entries and allocation tables. Deleting a file removes its directory entry mark but may leave the data. An examiner can carve deleted EFI applications from the data area.

The small size makes analysis quick but also means that space is reused rapidly. An update to a boot loader may overwrite the previous version's data area. Recovery of deleted boot applications is therefore time sensitive, just as on other file systems. The examiner images the disk promptly and analyses a working copy.

## 2. Technical Internals: Files and Firmware Variables

### 2.1 EFI applications

An EFI application is an executable file in a format defined by the UEFI specification. It has a portable executable style structure with a specific subsystem value. Bootloaders, firmware utilities, and some malware are EFI applications. The file extension is commonly `.efi`. Firmware can load and execute these files before an operating system starts.

An examiner can inspect an EFI application's headers to identify its type and producer. A signed application carries a digital signature that firmware may check under Secure Boot. An unsigned or altered application may indicate a custom bootloader or a bootkit. Header inspection is a fact. A claim of malice requires more evidence.

### 2.2 Boot Configuration Data

On Windows systems, the ESP contains a Boot Configuration Data file, often called BCD. It describes the installed Windows installations and the boot options. UEFI firmware variables may point to the Windows boot application, which then reads the BCD. An examiner can parse the BCD to learn which operating systems were configured and what boot options existed.

The BCD is a registry style hive, not a plain text file. Specialist tools parse it. The information reflects configuration at the time the file was written. It does not prove that a listed system was actually booted. Boot logs and event records provide additional evidence. See `08-Log-Analysis/` for event sources.

### 2.3 UEFI boot variables

Firmware stores boot entries in non-volatile variables. The BootOrder variable lists the order in which entries are tried. Each BootXXXX variable contains a path to an EFI application and a description. An examiner can read these variables from a live system with tools such as `efibootmgr` on Linux or firmware utilities in Windows.

The variables are stored in firmware, not on the ESP. They may be captured separately as evidence. A variable that points to an unusual path is a finding. It does not prove that the path was used in a particular boot. The variables can be changed through the firmware interface or by a running operating system with sufficient privileges.

### 2.4 Secure Boot and keys

Secure Boot is a UEFI feature that checks the signature of an EFI application before loading it. Firmware holds a set of trusted keys and a database of allowed and forbidden signatures. The allowed database is often called `db`, and the forbidden database is called `dbx`. An application with a signature in `dbx` should not load.

The keys and databases are stored in firmware variables, not in the ESP. An examiner may capture them along with boot variables. Revoked signatures in `dbx` show which bootloaders were considered unsafe at the time of capture. The presence of a revoked bootloader file in the ESP is a finding that needs careful interpretation.

### 2.5 The FAT file system connection

Because the ESP is FAT formatted, standard FAT analysis applies. Directory entries, allocation tables, and file data can be examined with file system tools. Deleted EFI applications may be recoverable from the FAT structure. Slack space may hold fragments of older boot applications. The examiner uses the same methods as for any FAT volume. See `05-File-System-Analysis/`.

### 2.6 Mounting the ESP safely

The ESP should never be mounted read-write on evidence. On a lab image, the partition can be extracted to a separate file and mounted read-only with the `ro` option. This prevents the operating system from writing metadata such as access times. Any analysis output goes to a separate working directory. The original image stays unchanged.

### 2.7 Common directory layouts

A Windows ESP typically contains `EFI\Microsoft\Boot` with a boot application and a BCD file. A Linux distribution may use `EFI\debian`, `EFI\ubuntu`, or a similar directory named after the distribution. Apple systems use their own layout. Firmware vendors may place driver files under `EFI\Tools` or a vendor directory. A fallback application lives at `EFI\BOOT\BOOTX64.EFI` on x86-64 systems.

An examiner who recognises these layouts can describe what is present. A directory that does not match a known vendor is unusual, not automatically malicious. The application header and signature provide more information. The examiner records the full path of every EFI application found.

### 2.8 Timestamps in the ESP

File timestamps in the ESP follow the FAT file system rules. A creation time, modification time, and access date may be recorded. These values reflect file system events under the clock of the system that wrote them. They do not identify a person. A modification time on a boot application may reflect an operating system update. An access date may change when firmware reads the file.

Timezone handling matters when a timestamp is reported. FAT stores local time in many implementations, so the examiner states the timezone assumption. Clock drift can shift values. A report should say that a timestamp records a file system event and that human interpretation requires other evidence.

## 3. Forensic Analysis: Boot Evidence and Limits

### 3.1 Observable evidence in the ESP

The examiner can observe the partition type, the FAT structures, the directory tree, the EFI applications, their headers and hashes, the BCD contents, and file timestamps. These are facts about the image at acquisition time. Boot variables, if captured separately, add facts about firmware configuration.

The ESP does not show every boot. It shows the configured boot applications and configuration. A system may have booted from a USB device or a network source without leaving a file in the ESP. Claims about actual boot events require logs or other records.

### 3.2 Multi boot and unusual applications

Multiple loader directories support a statement that multiple bootloaders are present. An unusual `.efi` file supports the statement that an unusual boot application exists. Neither proves intent. Legitimate reasons include dual boot installations, recovery tools, manufacturing images, and firmware utilities. The examiner checks file metadata, signatures, and references in boot variables before interpreting.

### 3.3 Deleted EFI applications

A deleted EFI application may remain in FAT directory entries or data areas. Recovery is possible if the space has not been reused. A recovered application can be hashed and compared with known samples. Finding a deleted boot application supports the statement that such a file once existed in the partition. It does not prove that it was executed. Execution evidence may appear in logs or firmware variables.

### 3.4 Supported and unsupported conclusions

| Observation | Supported conclusion | Unsupported conclusion |
|---|---|---|
| ESP type GUID present | A partition is marked as an ESP | It was used to boot |
| Two loader directories | Two bootloaders are present | A specific person configured dual boot |
| Unsigned EFI application | The file lacks a signature | It is malicious |
| Boot variable points to a path | Firmware configuration names that path | The path was used in the last boot |

The table follows the module pattern. Structural facts are strong. Claims about use and intent are weak without corroboration.

### 3.5 Alternative explanations

An unusual boot application may be a recovery tool, a vendor utility, a custom configuration, or malware. A boot variable pointing to a removable path may reflect a temporary boot from USB. A deleted EFI file may result from an update rather than concealment. The examiner lists these alternatives and checks other evidence. Uncertainty is stated.

### 3.6 Correlation across sources

The ESP is strongest when combined with other sources. A boot application hash can be compared with a known operating system version. Boot variables can be compared with the paths in the ESP. Event logs may show boot related activity. Firmware logs, where available, may record boot attempts. Agreement raises confidence. Disagreement signals configuration change or incomplete evidence.

### 3.7 BCD evidence and its limits

The Boot Configuration Data file records the operating systems available at boot and the options applied to them. An examiner can learn the path to the Windows system directory, the description of each boot entry, and settings such as test signing mode. A BCD entry that refers to a deleted installation supports the statement that the configuration was not fully cleaned up. It does not prove when the installation was removed.

The BCD is written by operating system tools, often during updates or installation. A modification time on the BCD may reflect such an event. The examiner parses the hive with a specialist tool and records the tool version. Raw bytes are preserved in the image. Any interpretation is tied to the configuration state, not to a person.

## 4. Practical Implementation: Inspecting an ESP

### 4.1 Lab only rule

All commands below assume a prepared image or a disposable lab disk. Do not mount evidence read-write. Do not change firmware settings on a system that holds evidence. Write output to a separate working directory.

> [!warning]+ Safety boundary
>
> Changing boot variables or Secure Boot settings can prevent a system from starting. Perform such changes only on lab hardware.

### 4.2 Extracting the ESP with mmls

The `mmls` tool from The Sleuth Kit lists partitions in an image. It is read-only.

```bash
# Purpose: list partitions in a lab image to find the ESP.
# Install: The Sleuth Kit (mmls).
# Syntax: mmls <image>
mmls lab.raw
```

Expected output lists partition slots with start and end sectors and descriptions. An ESP may be labelled with an EFI System description. Interpretation records the start sector for extraction. A common error is using the wrong slot for a hybrid layout. The limitation is that some tools may not recognise every partition type.

### 4.3 Listing boot variables on a lab Linux system

The `efibootmgr` tool displays UEFI boot variables. It is read-only without flags that change settings.

```bash
# Purpose: display UEFI boot entries on a lab system.
# Install: efibootmgr package.
# Privileges: root or sudo required.
# Syntax: sudo efibootmgr -v
sudo efibootmgr -v
```

Expected output lists BootOrder and individual entries with paths. Interpretation compares paths with files in the ESP. A common error is running on a system without UEFI support. The limitation is that the output reflects current firmware state, not historical boots.

### 4.4 A Python directory listing of an extracted ESP

This example lists files in an extracted ESP directory and records their sizes. It is read-only.

```python
# Objective: list files in an extracted EFI System Partition directory.
# Dependencies: Python 3 standard library only.
# Install: use the system Python 3 package.
from pathlib import Path

root = Path("esp_extract")
for path in sorted(root.rglob("*")):
    if path.is_file():
        print(path.relative_to(root), path.stat().st_size)
```

The `rglob` call walks the directory tree recursively. Only file sizes are read. Error handling should catch `OSError` for unreadable entries. The evidence-integrity implication is that the extracted directory is a working copy, not the evidence. Validation status: NOT_TESTED.

### 4.5 PowerShell firmware type check

On a lab Windows system, PowerShell can report firmware type.

```powershell
# Purpose: report whether a lab Windows system uses UEFI firmware.
# Install: built into modern Windows PowerShell.
$env:firmware_type
```

Expected output is `UEFI` or `Legacy`. Interpretation helps decide whether an ESP is expected. A common error is assuming that a disk with GPT always boots in UEFI mode on the system being examined. The limitation is that the command reflects the running system only.

## 5. Advanced: Boot Malware and Measured Boot

### 5.1 Bootkit indicators

A bootkit modifies boot code to gain control before the operating system loads. In the ESP, this may appear as an unfamiliar EFI application, a modified loader, or a boot variable pointing to an unexpected path. An examiner hashes EFI applications and compares them with known samples. A discrepancy supports further analysis, not a conclusion by itself.

Legitimate explanations include custom bootloaders, recovery tools, and firmware updates. The examiner examines file metadata, digital signatures, and references in boot configuration. Disassembly of an EFI application is specialist work and is performed on a working copy.

### 5.2 Secure Boot revocation

The `dbx` database lists forbidden signatures. An EFI application signed with a revoked certificate should not load. An examiner who finds a revoked bootloader file in the ESP can report that the file is present. A claim that it was blocked requires evidence that Secure Boot was enabled and that firmware enforced it. Firmware settings and boot logs provide that evidence. Revocation lists change over time, so the date of capture matters.

### 5.3 Measured boot and the TPM

A Trusted Platform Module, or TPM, can record measurements of boot components in platform configuration registers. Measured boot records what loaded without necessarily blocking it. An examiner with access to TPM event logs may compare measurements with the files in the ESP. A mismatch may indicate an unexpected boot component. This is advanced work that requires platform specific tooling and careful handling of the evidence chain.

### 5.4 ESP on removable media

A removable drive may contain an ESP with a fallback boot application. Such a drive can boot a computer without changing the internal disk. An examiner who finds an ESP on a USB device should record its paths and hashes. The device may have been used for legitimate recovery or for booting an alternate operating system. The case context decides how the finding is interpreted.

### 5.5 Large scale boot inventory

Automation can collect ESP file hashes and boot variables from many systems. The inventory should record device identifiers, partition types, file paths, hashes, boot variable paths, and Secure Boot state. Changes between collections can reveal updates or unexpected boot components. Automation must not change firmware settings and must record the tool version.

### 5.6 Research and standards

The ESP is defined in the UEFI specification. Examiners rely on that specification, vendor documentation, and professional guidance. NIST SP 800-86 from August 2006 is old and should be read as historical guidance. SWGDE and ENFSI publish practice guidance, and DFRWS publishes research. Verify claims against the current specification.

### 5.7 Capturing firmware variables as evidence

Boot variables and Secure Boot databases live in firmware, not on the disk. An examiner who needs them must capture them through a documented method and record the tool, version, and time. The capture should be read-only. On a lab system, commands such as `efibootmgr -v` display entries without changing them. On Windows, firmware utilities or PowerShell cmdlets can report Secure Boot state.

A variable capture is a separate evidence product from the disk image. It has its own integrity record and hash. A report should distinguish a value read from firmware from a file read from the ESP. Mixing the two layers would make the evidence chain unclear. The firmware state may also change after capture, so the time of collection matters.

### 5.8 ESP evidence in incident response

During incident response, the ESP can be examined to check whether a boot component changed. A hash comparison against a known good baseline is a fast way to flag changes. A baseline must be collected from a trusted state, and its integrity must be protected. Without a baseline, the examiner relies on vendor samples and file metadata. Both approaches have limits. A changed boot application is a lead, not proof of compromise. The response team correlates the finding with memory, logs, and process evidence before acting.

## 6. Common Mistakes and Misconceptions

- Believing that the presence of an ESP proves a system booted from it.
- Treating a partition type as proof of contents.
- Mounting the ESP read-write on evidence.
- Claiming that an unsigned application is malicious without further evidence.
- Ignoring boot variables because they are stored in firmware.
- Assuming that firmware logs record every boot attempt.
- Forgetting that timestamps record file system events, not human actions.

## 7. How This Note Fits the Module

This note explains the boot partition. [[GPT]] and [[MBR]] define the type values that mark an ESP. [[Partition-Tables]] compares the schemes. [[Hidden-Data]] covers boot areas outside partitions. FAT internals are in `05-File-System-Analysis/`. Boot logs are in `08-Log-Analysis/`. Firmware and OS configuration are in `06-Operating-System-Security/`.

## 8. Summary

The EFI System Partition holds the boot applications used by UEFI firmware. It is FAT formatted and marked with a specific partition type. Its files include loader applications, vendor directories, and boot configuration data. Firmware boot variables name the applications that firmware may load. The examiner observes files, hashes, configuration, and variables, but avoids claims about actual boot events or intent. Bootkits and Secure Boot revocation are advanced topics that require corroboration from other sources.

A practical closing rule is to keep the disk view and the firmware view separate in notes and reports. A path found in a file belongs to the ESP. A path found in a boot variable belongs to firmware configuration. When the two match, the examiner can say so. When they differ, the difference is recorded as a finding. Treating them as one source would hide the fact that they were collected in different ways and could change independently.

## References

- [UEFI Specification](https://uefi.org/specifications) - Unified Extensible Firmware Interface Forum. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) - National Institute of Standards and Technology. August 2006. Historical guidance. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) - Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [ENFSI](https://enfsi.eu/) - European Network of Forensic Science Institutes. Accessed 2026-11-27.
- [DFRWS](https://dfrws.org/) - Digital Forensics Research Workshop. Accessed 2026-11-27.
- [The Sleuth Kit Documentation](https://www.sleuthkit.org/sleuthkit/docs.php) - Brian Carrier. Accessed 2026-11-27.
- [efibootmgr documentation](https://linux.die.net/man/8/efibootmgr) - Linux man-pages project. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) - National Institute of Standards and Technology. Accessed 2026-11-27.
