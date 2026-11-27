---
title: Android Architecture
aliases:
  - Android OS Architecture
  - Android Stack
tags:
  - digital-forensics
  - mobile-forensics
  - android
  - architecture
type: architecture
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Module 09
difficulty: intermediate
---

# Android Architecture

> [!info]+ Key idea
>
> Android is a layered system built on the Linux kernel, with hardware abstraction, native libraries, a runtime, an application framework, and isolated applications. Each layer creates different artifacts, and the permission model decides which files an examiner can reach through a logical acquisition.

Android is an open source operating system based on the Linux kernel. The Android Open Source Project, shortened to AOSP, maintains the core code. Vendors add drivers, services, and applications. This layering explains both the evidence available on an Android device and the difficulty of acquiring it. A logical acquisition sees what the framework exposes. A file system acquisition sees files that the kernel can read. A physical acquisition sees encrypted blocks. None of these views is the whole device.

This note explains the Android stack, its process model, and its storage layout. The security model is developed further in `09-Digital-Forensics/Mobile-Forensics/Android-Security-Architecture.md` and `09-Digital-Forensics/Mobile-Forensics/Android-Application-Sandbox.md` from this domain's inventory.

## Fundamentals

### Definition and Purpose

Android's architecture has one main design goal. It lets many hardware vendors run the same application model while keeping applications separated from each other. The system achieves this with layers. Each layer provides services to the layer above it and hides the details of the layer below it.

For forensics, the layered design matters because an artifact's visibility depends on the layer that created it. A setting written by the framework may appear in a system database. A token cached by an application may appear only in that application's private directory. A driver log may appear only in kernel memory. The examiner must know which layer holds the record.

### Key Terms

- Linux kernel is the core that manages processes, memory, files, and devices.
- Hardware Abstraction Layer, shortened to HAL, is a standard interface between the framework and vendor hardware code.
- Android Runtime, shortened to ART, executes application code.
- Framework is the set of Java and Kotlin services available to applications.
- Binder is the interprocess communication mechanism used by Android.
- Zygote is the process that forks new application processes.
- UID is a Unix user identifier. Android assigns a unique UID to each installed application.
- SELinux is a mandatory access control system that limits what processes can do.
- APK is an Android application package file.
- DEX file is the compiled bytecode format executed by ART.

### Common Misconceptions

Three misconceptions slow down new examiners. The first is that Android is Linux in the same sense as a desktop distribution. The kernel is Linux, but the user space, permission model, and application runtime are Android-specific. A desktop Linux tool may not work, and a desktop path may not exist. The second misconception is that root access is required for every useful acquisition. A logical acquisition through backups and content providers can recover substantial data without elevated access. The third misconception is that a file system image contains everything. Network records, cloud sync state, and kernel memory are outside a file system image.

A related misconception concerns the word sandbox. On desktop systems, a sandbox is often a single application boundary. On Android, isolation is enforced by Unix UIDs, file permissions, SELinux policy, and framework permissions together. Removing one control does not automatically remove the others.

### Evolution

Early Android versions used the Dalvik virtual machine and a simpler permission model. Applications were isolated by UID, but platform controls were less strict. Android 5.0 introduced ART and replaced Dalvik. Android 6.0 introduced runtime permissions, so the user grants dangerous permissions while an app runs. Android 7.0 introduced file-based encryption. Android 8.0 introduced Project Treble, which separates vendor code from the framework with a stable interface. Android 10 and later added scoped storage, which limits direct access to shared media. Android 12 and later added stricter rules for background activity and exported components.

Each change affects forensics. Runtime permissions mean that a granted permission becomes a state stored by the system. File-based encryption means that some files are available before first unlock and others are not. Scoped storage means that an application may keep media in a private area rather than in a shared folder. An examiner must record the OS version before interpreting a path.

## Technical Internals

### The Layered Stack

The following diagram shows the main layers of the Android stack and the forensic views that can reach them.

```mermaid
flowchart TD
  APP["Applications"] --> FW["Application Framework"]
  FW --> RT["Android Runtime and native libraries"]
  RT --> HAL["Hardware Abstraction Layer"]
  HAL --> KERNEL["Linux Kernel"]
  KERNEL --> HW["Physical Hardware"]
  BINDER["Binder IPC"] --> FW
  STORAGE["User Data Partitions"] --> KERNEL
  VIEW1["Logical acquisition"] --> FW
  VIEW2["File system acquisition"] --> KERNEL
  VIEW3["Physical acquisition"] --> HW
```

The diagram reads from top to bottom on the left side. Applications call the framework. The framework uses the runtime and native libraries. Those use HAL interfaces, which use the kernel, which drives hardware. Binder is shown separately because it connects processes across the framework rather than sitting in a single vertical chain. User data partitions are reached through the kernel. On the right side, the three forensic views reach different layers. A logical acquisition normally stops at the framework. A file system acquisition reaches files through the kernel. A physical acquisition targets hardware blocks, which are usually encrypted.

### Linux Kernel

The kernel provides the foundation. It manages process scheduling, virtual memory, file systems, networking, and device drivers. It enforces Unix-style permissions and also enforces SELinux policy. Android uses a Linux kernel variant with additions such as a low memory killer, binder support, and wakelocks.

The kernel creates forensic artifacts. Kernel logs, sometimes available through `dmesg` or a log buffer, record driver events and some security decisions. Process lists and memory maps describe running applications. File system metadata such as inodes and timestamps is maintained by the kernel. Most of these artifacts are volatile or require elevated access.

### Hardware Abstraction Layer

The HAL defines standard interfaces for camera, audio, sensors, Wi-Fi, and other hardware. Vendors implement those interfaces. Project Treble moved HAL implementations behind a stable interface so that the framework could be updated without rewriting vendor code.

HAL processes run as separate processes in many Android versions. They communicate with the framework through Binder. This matters because a sensor or camera service may run in a process that is not part of the application. An artifact may be created in the HAL process and copied into app storage later.

### Native Libraries and Android Runtime

Android includes native libraries for graphics, media, SQLite, SSL, and other functions. Many applications use SQLite through a system library. The same library version is shared across apps, which is why SQLite artifacts have consistent file formats.

ART runs application bytecode. It compiles DEX code into native instructions, either at install time or during use. ART produces artifacts such as compiled code caches, profile information, and class indexes. These files live under application data paths or in system directories. They are useful for establishing which application components existed, but they do not normally show user actions.

### Application Framework and System Services

The framework exposes services to applications. Important services for forensics include the following.

- Activity Manager manages application lifecycle and process state.
- Package Manager tracks installed packages and their metadata.
- Content Providers expose structured data such as contacts and media.
- Location Manager provides location from GPS, network, and fused sources.
- Notification Manager holds notification records.
- Connectivity Service tracks network state.

System services run in dedicated processes. Many keep state in memory and write selected records to disk. A `dumpsys` query can expose that state on an authorized device. The output is a snapshot of the running system, not a stored file. It must be captured and hashed as analytical output.

### Network and Connectivity Stack

The networking stack is another layered area. Applications use high-level APIs for HTTP and socket communication. Those APIs use native libraries, which use the kernel networking subsystem, which uses device drivers for Wi-Fi, cellular, or Bluetooth. Android also maintains VPN and DNS configuration through system services.

Connectivity creates forensic artifacts at several levels. A Wi-Fi access point name may be stored in a system configuration file. A DNS resolver may be recorded in network settings. A HTTP request may be logged by an application. A TLS connection may leave only an IP address and a server name in a log. The examiner must not assume that a complete web page is stored. Often it is not.

Bluetooth pairing records and nearby device lists are stored by the system Bluetooth service. These records show that a device was paired or discovered. They do not prove which person performed the pairing. The baseband and radio layers may hold additional records that require provider access.

### Settings and Provider Storage

Framework services store state in a small number of system databases and XML files. Settings values live in files under the system user data area. Contacts and media are exposed through content providers and stored in databases with well-known names. The exact paths have changed across Android versions, which is why a parser must be version aware.

Application preferences are commonly stored as XML files in a `shared_prefs` directory. These files hold small values such as a flag for a completed wizard or a saved display name. They are easy to read but easy to change. An examiner treats a preference value as a state report, not as proof of a user action.

Content providers are a structured bridge between an application and its data. A messaging application may expose a provider that the system uses for notifications or search indexing. A logical acquisition through a content provider can return rows that a file listing would not reach. It can also return only a filtered subset. The examiner records the query used, because a different query can produce different output.

### Binder and Process Isolation

Binder is the main interprocess communication system. An application that asks the location service for a position sends a Binder transaction. The service checks the caller's identity and permissions before responding. Binder also passes file descriptors and shared memory handles.

Each application runs in its own process with its own UID. The kernel enforces separation. One application cannot normally read another application's files. This is the application sandbox. It is examined in `09-Digital-Forensics/Mobile-Forensics/Android-Application-Sandbox.md`.

The Zygote process starts at boot and preloads common framework classes. When a new application starts, the system asks Zygote to fork a child process. Forking is fast because the child inherits preloaded memory. The forensic consequence is that many application processes share a common ancestor, which can matter in memory analysis.

### Boot Process

Android boots through several stages.

1. Read-only boot firmware verifies and starts the bootloader.
2. The bootloader verifies the boot image and starts the kernel.
3. The kernel mounts partitions and starts initial services.
4. The system server starts core framework services.
5. Zygote starts and begins forking application processes.
6. The launcher application appears.

Verified boot checks signatures at several stages. If verification fails, the device may refuse to boot or show a warning. An examiner must not unlock the bootloader on evidence, because unlocking normally wipes user data.

### Storage Layout

The user data partition holds application data and media. Key paths include the following.

- `/data/data/<package>` holds private application files on older layouts.
- `/data/user/0/<package>` is the modern path for the primary user.
- `/sdcard` and `/storage/emulated/0` present shared external storage.
- `/system`, `/vendor`, and `/product` hold read-only system and vendor code.
- `/cache` holds temporary system data.
- `/metadata` holds metadata used by encryption and boot.

On newer devices, several partitions are logical partitions inside a super partition. Details are covered in [[Android-Partitions]].

Android supports multiple users and work profiles. The primary user has user identifier zero. Additional users and work profiles have other numeric identifiers. Their application data lives under separate paths such as `/data/user/10/<package>`. A listing that only checks `/data/data` can miss an entire profile. This is a common error in student examinations. The examiner enumerates users through the system service and records each identifier.

Shared storage is presented through a media store database rather than through direct paths on recent versions. An application that writes a photograph may appear in the media store with a path that does not match the physical file location. The examiner compares the database row with the file itself and records both. A mismatch can indicate a restore, a migration, or a stale row.

Within an application directory, common subdirectories include the following.

- `databases` for SQLite files.
- `shared_prefs` for XML preference files.
- `files` for general application files.
- `cache` for temporary files.
- `code_cache` for compiled code.

## Forensic Analysis

### Observable Evidence

Android produces a wide range of artifacts.

- Installed package lists include package names, version codes, install times, and signing certificates.
- Application databases store messages, calls, contacts, and app-specific content.
- Preference files store settings and small values.
- Media stores hold images, video, and audio with associated databases.
- System settings hold device configuration and some user preferences.
- Log buffers hold recent system and application messages.
- Usage statistics record when applications were opened.

Each artifact has a creation mechanism. A package install record is created by the Package Manager. A message row is created by an application. A log line is created by a process at runtime. The examiner records the mechanism when known.

### Visibility by Acquisition Method

| Artifact type | Logical acquisition | File system acquisition | Physical acquisition |
|---|---|---|---|
| Installed package list | Available | Available | Available only if storage is decrypted |
| App private database | Usually not available without backup or root | Available if keys are available | Encrypted blocks only |
| Shared media | Available | Available | Available only if decrypted |
| Kernel log buffer | Sometimes available through commands | Rarely stored on disk | Not available |
| Deleted database rows | Rarely | Sometimes from free pages | Rarely on flash storage |
| Partition metadata | Partially through settings | Available | Available but may be encrypted |

The table shows why file system acquisition is valuable when it is possible. It also shows why encryption can make even a physical copy useless.

### Interpretation Rules

An examiner follows three rules when interpreting Android artifacts.

1. Identify the source. State which service or application wrote the record.
2. Identify the time basis. State the epoch, unit, and timezone of each timestamp.
3. Identify alternatives. List at least one other explanation for the record.

Consider a package install time. It may record the original install, an update, or a restore from backup. Without a second source, the examiner cannot say when the user first installed the application. Consider a message row. It may have been sent from the device, received from a network, or restored from a backup. The database alone may not distinguish these cases.

### Log Sources and Their Limits

Android has several log sources. The main log buffer holds application messages written through the logging API. The system buffer holds messages from system components. The kernel buffer holds driver and kernel messages. Crash reports are written to files when an application terminates unexpectedly. Usage statistics are kept by system services.

Each source has a limit. Log buffers are circular and overwrite old entries. An application can write a misleading message. Crash reports describe a failure, not necessarily malicious behavior. Usage statistics may be reset or may reflect a restored device. An examiner uses logs to support a timeline, not to establish a fact in isolation.

When logs are collected through a running device, the output is a snapshot. It must be saved to the derived folder, hashed, and time stamped with the collection time. The examiner records whether the device clock was correct at collection, because log timestamps come from that clock.

### Reliability and Correlation

System-generated records are generally more reliable than application-generated records. A package signing certificate is difficult for an application to change. A message display name is easy to change. A location timestamp from the system Location Manager is more reliable than a time typed into a note application.

Correlation across sources increases confidence. A package install record can be compared with a backup manifest. A message row can be compared with a notification record. A media file can be compared with a cloud sync entry. Each comparison must preserve the individual sources.

## Practical Implementation

### Lab Environment

Use an Android emulator or a personal test device with USB debugging enabled. All commands below are read-only. They do not bypass security and do not access private data on a real device.

### Example: Recording Package Inventory

```bash
#!/usr/bin/env bash
# Authorized lab device only. Read-only package inventory.
set -euo pipefail

work="$HOME/mobile-lab/android-arch"
mkdir -p "$work"

adb shell pm list packages -3 > "$work/third-party-packages.txt"
adb shell dumpsys package > "$work/package-dump.txt"
adb shell getprop ro.build.version.release > "$work/os-version.txt"

wc -l "$work/third-party-packages.txt"
head -n 5 "$work/third-party-packages.txt"
```

Purpose: the script records installed third-party packages and a full package service dump. Installation: install Android platform tools and enable USB debugging on the test device. Syntax: `pm list packages -3` lists packages installed by the user. Privileges: no root is required. Expected output: the count and the first five package lines, each beginning with `package:`. Interpretation: the list shows what was installed at query time. Errors: an empty list may be normal on a fresh emulator. Limitations: the dump is volatile output and is not a stored artifact. It must be saved and hashed immediately.

Validation status: NOT_TESTED.

### Example: Parsing a Synthetic Package Dump

```python
from pathlib import Path

source = Path.home() / "mobile-lab" / "android-arch" / "third-party-packages.txt"
target = Path.home() / "mobile-lab" / "android-arch" / "package-names.txt"

names = []
for line in source.read_text(encoding="utf-8").splitlines():
    if line.startswith("package:"):
        names.append(line.split(":", 1)[1].strip())

target.write_text("\n".join(sorted(names)) + "\n", encoding="utf-8")
print(f"Parsed {len(names)} package names")
```

The objective is to convert a command dump into a clean list. Dependencies are the Python standard library. Expected output is a line with the parsed count. Interpretation: the list is derived from volatile output and must be labelled as such. Error handling: a missing file raises `FileNotFoundError`. Limitations: the parser assumes one package per line and does not validate package name syntax.

Validation status: NOT_TESTED.

### Example: Querying a Synthetic Application Database

On an authorized lab device with an unlocked bootloader and a disposable profile, an examiner may copy a synthetic database into the working folder. The following SQL reads metadata and message rows.

```sql
SELECT name, type FROM sqlite_master WHERE type = 'table' ORDER BY name;

SELECT date, address, body
FROM messages
ORDER BY date ASC
LIMIT 20;
```

Purpose: the first statement lists tables. The second reads a small number of message rows. Installation: use any SQLite client that opens a copy of the database. Privileges: none on the working copy. Expected output: a table list and up to twenty rows with a numeric date field, an address, and a body. Interpretation: the numeric date must be converted with a documented epoch and unit. Errors: a missing table indicates a different application version or an incomplete copy. Limitations: the query reads only live rows. Deleted rows require free page analysis.

Validation status: NOT_TESTED.

### A Validation Checklist

Before relying on an Android artifact, the examiner asks the following questions.

1. Which layer created the record?
2. Which acquisition method retrieved it?
3. Was the device locked, and had it been unlocked since boot?
4. What is the OS version and build number?
5. What epoch, unit, and timezone does each timestamp use?
6. Can the record be produced by sync or restore rather than on-device action?
7. Is there a second independent source for the same event?

This checklist is not a form to fill in mechanically. It is a way to keep observation, interpretation, and assumption separate. A finding that survives all seven questions is stronger than one that does not.

## Advanced Topics and Limitations

### Dynamic Partitions and A/B Slots

Many recent devices use dynamic partitions inside a super partition. Logical partitions such as system, vendor, and product are sized from metadata. A/B slot schemes keep two copies of the operating system so updates can fall back to the previous version. An examiner may find two boot or system images with different build dates. This does not prove that both were used. The active slot must be read from boot metadata.

### ART and Runtime Artifacts

ART produces compiled code and profile data. These files can show that a component was executed or optimized. They do not normally show when a user opened an application. Interpreting them as usage evidence is a common mistake.

### Scoped Storage

Scoped storage limits an application's direct access to shared storage. Media may be stored in an app-specific directory that a simple `/sdcard` listing does not show. An examiner should search the whole user data area rather than relying on shared media paths alone.

### Anti-Forensic Indicators

Indicators include a missing package list where one is expected, truncated logs, unusual gaps in database row identifiers, and a device that reports a build date newer than the artifacts it holds. Each indicator has benign explanations. Report them as observations that require corroboration.

### Work Profiles and Device Management

A work profile creates a second container for applications and data. The profile has its own application directories, its own encryption keys in some configurations, and its own policy settings. An examiner who finds only the personal profile may miss relevant records. Device management software can add another layer of policy, including remote wipe capability. Remote wipe is a real risk during acquisition, so network isolation is often considered before collection.

### Limits to State

- The acquisition method determined which layers were visible.
- The OS version determined the path layout and available interfaces.
- The device lock state and encryption determined whether private files were readable.
- Volatile dumps were captured as analytical output and are not stored device artifacts.
- Dynamic partitions and A/B slots may mean that a partition copy is logical rather than physical.
- Application-generated records may reflect sync or restore rather than on-device action.

### Final Review Questions

Before closing an Android case, ask these questions again. Did the acquisition reach the layer that holds the artifact? Did the OS version change the path layout? Did encryption or lock state limit the view? Did a volatile dump get labelled as derived output? A careful answer to each question prevents the most common reporting errors.

### One More Distinction

An application framework service can write a record on behalf of an application. A location row written by the system Location Manager is not the same as a row written by the application itself. Both are stored evidence. They answer different questions about who requested the data. State the writer when the schema allows it.

## Summary

Android architecture is a stack from the Linux kernel to isolated applications. The framework, runtime, HAL, and Binder create and move data between layers. Forensically, each layer exposes different artifacts and a different acquisition view. An examiner records the OS version and method, interprets timestamps carefully, and states the limits created by encryption, permissions, and volatile state.

## References

- [Android Open Source Project](https://source.android.com/) — Google. Accessed 2026-11-27.
- [Android Developers: Back up user data](https://developer.android.com/guide/topics/data/backup) — Google. Accessed 2026-11-27.
- [Android Debug Bridge documentation](https://developer.android.com/studio/command-line/adb) — Google. Accessed 2026-11-27.
- [NIST SP 800-101 Rev. 1, Guidelines on Mobile Device Forensics](https://csrc.nist.gov/pubs/sp/800/101/r1/final) — NIST. May 2014. Accessed 2026-11-27.
- [SQLite documentation](https://www.sqlite.org/docs.html) — SQLite Consortium. Accessed 2026-11-27.
- [ALEAPP: Android Logs Events And Protobuf Parser](https://github.com/abrignoni/ALEAPP) — Abrignoni and contributors. Accessed 2026-11-27.
- [Apple Platform Security](https://support.apple.com/guide/security/welcome/web) — Apple. August 2026 edition. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
