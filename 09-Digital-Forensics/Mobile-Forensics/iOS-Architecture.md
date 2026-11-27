---
title: iOS Architecture
aliases:
  - iOS System Architecture
  - iPhone Architecture
tags:
  - digital-forensics
  - mobile-forensics
  - ios
  - architecture
type: architecture
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Module 09
difficulty: intermediate
---

# iOS Architecture

> [!info]+ Key idea
>
> iOS is a closed system where hardware, boot code, kernel, and applications form a verified chain. User data is separated from a sealed operating system volume and protected by per-file keys, so the device's lock state decides how much an examiner can see.

iOS runs on iPhone, iPad, and several other Apple devices. Unlike Android, Apple controls both the hardware and the software. That control produces a consistent architecture across devices and a strong security boundary. For forensics, the result is mixed. Artifact locations are more predictable than on Android, but low-level acquisition is much harder. This note explains the iOS stack, the boot chain, the application model, and the data protection framework. Details of key handling belong to [[iOS-Data-Protection]] and the secure processor to [[Secure-Enclave]].

## Fundamentals

### Definition and Purpose

iOS is the operating system that runs Apple mobile devices. Its design goals are a controlled application environment, a verified boot process, and strong protection of user data. The system achieves these goals through code signing, sandboxing, a sealed system volume, and hardware-backed key management.

For an examiner, the architecture defines the boundary between what is stored and what is readable. A file may exist on the device but be encrypted with a key that is only available after the user unlocks the device. A logical acquisition through a backup may return that file in decrypted form because the backup process ran while the device was unlocked. A raw copy of storage may return only ciphertext. Understanding the architecture prevents the mistaken conclusion that a missing artifact never existed.

### Key Terms

- SoC is a system on a chip that integrates the processor, graphics, memory controller, and security hardware.
- Secure Enclave is a dedicated coprocessor that protects keys and performs sensitive operations.
- Boot ROM is immutable code that starts the boot chain.
- iBoot is the bootloader stage that verifies and loads the kernel.
- Kernel is the core of the operating system.
- Sandbox is the set of rules that limits an application's access to files and services.
- Entitlement is a signed permission that grants an application a specific capability.
- APFS is the Apple File System used on iOS devices.
- Data Protection is the per-file encryption framework used by iOS.
- Keybag is a structure that holds wrapped class keys.
- IPA is the package format for an iOS application.
- Property list, shortened to plist, is a structured file format used widely for settings and metadata.

### Device Families and Version Scope

iPhone and iPad share the same core architecture. Apple Watch and Apple Vision Pro use related systems with different interfaces. An examiner must record the exact model and OS version, because artifact paths and protection classes have changed over time.

Version differences matter in three ways. First, APFS replaced HFS-like structures for user data. Second, recent versions seal the system volume and deliver updates as a signed snapshot. Third, iCloud synchronization and Advanced Data Protection change where records live. A parser written for an older release may silently miss newer artifacts.

### Historical Background

Early iOS devices used a simpler file system and weaker encryption. A physical acquisition could recover deleted records from storage. As hardware improved, Apple introduced hardware keys, per-file encryption, and a sealed boot chain. Each generation reduced the value of raw storage copies and increased the value of logical acquisition and backups.

This history explains why older textbooks and forum posts describe methods that no longer work. A technique that relied on an unsigned bootloader or an unencrypted user partition may have been valid on an early device and impossible on a current one. The examiner must match the method to the exact model and iOS version. Record that match in the report.

The same history explains the NIST guide's limits. SP 800-101 Revision 1 was published in May 2014. It describes the forensic process well and remains the published guide, but it predates many current protections. Use it for process and supplement it with current Apple documentation and validated tool results.

### Common Misconceptions

A new examiner may assume that iOS is simply a restricted version of macOS. The two systems share components, but their boot rules, sandbox rules, and acquisition paths are different. Another misconception is that a backup contains every file on the device. A backup contains selected data and may omit application files that developers mark as excluded. A third misconception is that a passcode protects each file directly. In practice, a passcode participates in deriving keys that unlock a keybag, and the keybag holds class keys that wrap per-file keys.

## Technical Internals

### The iOS Security Architecture

The following diagram shows the main components of iOS security and the keys that connect them.

```mermaid
flowchart TD
  HW["Hardware and SoC"] --> ROM["Boot ROM"]
  ROM --> IB["iBoot bootloader"]
  IB --> KERNEL["Kernel"]
  KERNEL --> SANDBOX["Application Sandbox"]
  KERNEL --> APFS["APFS volumes"]
  ENCLAVE["Secure Enclave"] --> KEYS["Passcode and class keys"]
  KEYS --> APFS
  KEYS --> KEYCHAIN["Keychain"]
  SIGN["Code signing and entitlements"] --> SANDBOX
  BACKUP["Backup subsystem"] --> APFS
  ICLOUD["iCloud sync"] --> BACKUP
```

The diagram has two paths. The left path is the verified boot chain. Hardware starts the Boot ROM, which verifies iBoot, which verifies the kernel. The kernel maintains the application sandbox and mounts APFS volumes. The middle path is the key path. The Secure Enclave holds key material derived from the passcode and hardware. Those keys unlock class keys, which protect files in APFS and items in the keychain. The bottom path shows code signing and entitlements governing the sandbox, and the backup and iCloud subsystems reading from stored data. An examiner who collects a backup sees data that the backup subsystem could decrypt. An examiner who collects raw storage sees encrypted APFS blocks.

### Boot Chain and Secure Boot

The boot process begins in immutable Boot ROM code. That code verifies the signature of the next stage. Each stage verifies the next until the kernel is loaded. If a signature check fails, boot stops. This chain prevents an attacker from replacing the operating system with unsigned code.

The forensic consequence is strong. An examiner cannot install a custom recovery on evidence without changing the device. Some acquisition methods require a device to be unlocked for development or require a specific hardware generation. Those methods are inappropriate for evidence when they alter state. The examiner uses a laboratory device for such work and documents the method for evidence separately.

### Kernel and Userland

The iOS kernel is based on a Unix-style core with Apple modifications. It manages processes, virtual memory, networking, and file systems. It also enforces mandatory access control through the sandbox policy. Userland contains system daemons, frameworks, and applications.

System daemons create many forensic artifacts. Examples include the media daemon that maintains photo databases, the location daemon that stores location estimates, and the sync daemon that coordinates iCloud activity. Their files live in protected directories that a normal application cannot read. A backup may contain some of them. A full file system extraction contains more, if the keys are available.

### Application Structure and Sandbox

An iOS application is delivered as an IPA package. Inside it are the executable, resources, and a signature. At install time, the system verifies the signature and assigns entitlements. Entitlements define capabilities such as access to the camera, the keychain, or a shared app group.

Each application receives a container directory. By default, an application can read and write only inside its own container. It cannot read another application's container unless both belong to an app group with a shared container. The system places applications under a path that includes a random identifier, so path names do not contain the application name. An examiner maps identifiers to names through an installed application manifest or a backup manifest.

Inside a container, common directories include the following.

- `Documents` for user-created content that the application chooses to back up.
- `Library/Preferences` for property list settings.
- `Library/Caches` for temporary files that are usually excluded from backups.
- `Library/Application Support` for databases and support files.
- `tmp` for short-lived files that may be removed while the application is not running.

This layout explains why two acquisition methods return different results. A backup may include `Documents` and `Library/Preferences` but omit `Library/Caches`. A file system extraction includes both if the device is unlocked.

### Memory and Process Model

iOS runs system daemons and application processes under a single kernel. Each process has its own address space. The kernel enforces sandbox rules when a process asks to open a file or contact a service. Applications do not run as root, and they cannot load unsigned code.

Memory holds information that is not written to storage. Decrypted file pages, encryption keys, active connections, and application state can exist in RAM. When the device reboots, those values disappear. This is the technical reason that an After First Unlock device can yield more data than a Before First Unlock device. The keys needed to decrypt protected files are resident in memory after the first unlock.

There is no standard forensic memory port on an iPhone. Specialized laboratory methods exist for some hardware generations, but they are not routine casework. An examiner normally treats RAM as unavailable. The report states this limit when encryption or lock state prevented access.

### File System Paths and Bundle Identifiers

Applications are identified by a bundle identifier, such as a reverse domain string. The container directory uses a random identifier rather than the bundle identifier. An examiner resolves the mapping through a system manifest or a backup manifest. Skipping this step leads to mislabelled artifacts.

System databases live in protected directories. Call history, messages, contacts, and media indexes are common examples. Their exact paths changed across iOS versions. A version-aware parser checks several candidate paths and records which one matched. The examiner keeps that record because it shows why a parser returned data for one device and nothing for another.

### APFS and the Sealed System Volume

iOS uses APFS. The storage is divided into containers and volumes. One volume holds the operating system and is sealed, meaning its contents are verified and normally unchanged. A separate volume holds user data. Additional volumes may hold snapshots or updates.

The sealed design limits modification. It also helps the examiner. A file found in the sealed system volume likely came from the installed operating system. A file in the user data volume may have been created by a user or an application. The distinction is not proof of authorship, but it narrows interpretation.

APFS supports snapshots, which are read-only views of the file system at a point in time. Updates and backups can use snapshots. An examiner may encounter more than one snapshot and must label each with its source. A snapshot is not automatically a backup of user actions.

### Data Protection Overview

iOS encrypts each file with a per-file key. The per-file key is wrapped by a class key. Class keys are held in a keybag and are themselves protected by the user passcode and hardware keys. A protection class determines when a class key becomes available.

The practical classes are as follows.

- Complete Protection requires the device to be unlocked. These files are unavailable before first unlock.
- Protected Unless Open allows a file to remain accessible if an application had it open before first unlock.
- Protected After First Unlock becomes available after the first unlock following a reboot and stays available until reboot.
- No Protection is available at all times. It is used for limited system data.

The examiner records lock state and whether the device has been unlocked since reboot. Those two facts decide which classes are readable. Details are in [[iOS-Data-Protection]].

### Code Signing and Entitlements

Every executable must be signed by Apple or by a developer with an approved certificate. The system checks the signature before running code. Entitlements are included in the signature and cannot be added after signing. This design limits what an application can do.

Forensically, the signature and entitlement record show the declared capabilities of an application. They do not prove that the application used those capabilities. A location entitlement means the application could request location. It does not prove that it did.

### Sensors, Health, and Location Services

iOS centralizes sensor access through frameworks. Applications request location, motion, or health data through defined interfaces and entitlements. The system may cache results in databases that belong to the operating system rather than to the application. Location estimates, for example, can be retained in a system location database even when a particular application deleted its own copy.

Health data has additional protection and may be encrypted with a key that requires device unlock. An examiner should not assume that health records appear in a standard backup. Their presence depends on backup settings and protection settings. The same caution applies to messages that are synced through iCloud rather than stored locally.

### Backup and Sync Subsystems

iOS can create a local backup through Finder or iTunes, or a cloud backup through iCloud. The backup subsystem reads selected files from application containers and system databases. It writes them into a directory structure with hashed file names and a manifest database. A backup therefore represents a view of the device at backup time, filtered by what the subsystem chose to include.

Cloud sync is different from a backup. Sync services copy specific data types such as contacts, photos, notes, and messages. Sync may continue after a local backup was made. An examiner treats sync records as a separate source with its own timestamps.

## Forensic Analysis

### Observable Evidence

iOS devices provide the following evidence categories.

- Device identity such as model, iOS version, serial number, and UDID-like identifiers reported by tools.
- Installed application manifests with bundle identifiers and version strings.
- Call history, messages, and contacts in system databases.
- Photographs and videos with media databases and thumbnails.
- Location estimates from system services and applications.
- Browser history, cookies, and cache files.
- Property lists holding settings and state.
- Keychain items holding credentials and tokens.
- Backup manifests describing which files were backed up.

### Artifact Creation and Location

System databases are created by daemons. Application databases are created by applications inside their containers. Property lists are written by both. A message row, for example, may be written by the Messages application into a database in its container. The backup subsystem may then copy that database into a backup with a hashed name. The examiner finds the row through the manifest rather than through the original path.

This layering creates an important rule. The presence of a file in a backup proves that the backup subsystem included it. It does not prove when the file was created on the device. The file's internal timestamps and the backup timestamp are separate observations.

### Backup Manifest Structure

A Finder or iTunes backup stores files under hashed names. A database named `Manifest.db` holds a table that maps a file identifier to a domain, a relative path, and flags. A property list named `Info.plist` holds device metadata and backup settings. Another property list may hold the list of installed applications. The examiner uses the manifest to locate a file and then verifies the file hash against the manifest value when present.

The manifest is evidence of what the backup subsystem included. It is not evidence of which files existed on the device at every moment. A file can be excluded by rule, removed by cache cleanup, or added by a later backup. Comparing two backups from different dates can show change, but each backup remains a separate observation.

Encrypted backups add another layer. When encryption is enabled, some records that would otherwise be plaintext are protected, including keychain items. An examiner who has the lawful password can process an encrypted backup. Without it, the backup parser may still list files but cannot decrypt protected content. This limit is documented rather than worked around.

### Supported and Unsupported Conclusions

| Observation | Supported conclusion | Unsupported conclusion |
|---|---|---|
| A manifest lists a database for a known bundle identifier | The backup included that file for that app | The user opened the app at backup time |
| A call record has a timestamp and number | The system database holds that value | The user placed the call at that local time |
| A sealed volume has a build version | The installed system reports that version | No components were changed after installation |
| A keychain item exists for a service | A credential is stored for that service | The user entered the credential on this device |

Alternative explanations include restore from backup, device migration, cloud sync, and clock error. An examiner lists them when they cannot be excluded.

### Time Handling in iOS

iOS timestamps appear in several forms. Core Data stores some dates as seconds from the Unix epoch. Other records use seconds from the year 2001, which is the Cocoa epoch. Property lists may store a date as a real number with an absolute reference. Some database columns hold an integer with no documented epoch at all.

The examiner converts each timestamp with a documented rule and records the conversion. The resulting timeline is analytical output. A mismatch between two converted timestamps does not prove tampering. It may reflect a different epoch, a timezone offset, clock correction, or a restore operation. [[Mobile-Timestamp-Lab]] in this domain's inventory gives a structured exercise on this problem.

### Reliability and Correlation

Records written by system daemons are generally more reliable than values typed into an application. A backup manifest is a structural record created by the operating system. A display name in a message row is user-controlled. A sealed system version is a strong indicator of the installed operating system.

Correlation works across the backup, the device, and the cloud. A message in a local backup can be compared with a cloud sync record. A photograph can be compared with a thumbnail database and a cloud asset record. Each comparison preserves the sources separately.

## Practical Implementation

### Lab Environment

Use an iOS simulator for application structure work, or a synthetic backup folder created for training. The examples below do not connect to a real device and do not access private data.

### Example: Reading a Synthetic Backup Manifest

The following Python example opens a synthetic backup manifest database and lists the first few domain entries. The manifest is a SQLite database in real iOS backups.

```python
import sqlite3
from pathlib import Path

manifest = Path.home() / "mobile-lab" / "ios-arch" / "Manifest.db"
target = Path.home() / "mobile-lab" / "ios-arch" / "domains.txt"

connection = sqlite3.connect(f"file:{manifest}?mode=ro", uri=True)
rows = connection.execute(
    "SELECT DISTINCT domain FROM Files ORDER BY domain LIMIT 20"
).fetchall()
connection.close()

lines = [row[0] for row in rows]
target.write_text("\n".join(lines) + "\n", encoding="utf-8")
print("\n".join(lines))
```

Purpose: the code demonstrates a read-only query of a backup manifest. Installation: no third-party library is needed because Python includes SQLite support. Syntax: the `mode=ro` URI prevents writes to the evidence copy. Privileges: none beyond read access to the working copy. Expected output: up to twenty domain strings, such as an application bundle identifier or a system domain name. Interpretation: a domain identifies the source of a file. It does not prove when the file was created. Errors: a missing table indicates a malformed or different backup format. Limitations: the query reads the live tables only. Deleted manifest rows require separate analysis.

Validation status: NOT_TESTED.

### Example: Reading a Synthetic Property List

```python
import plistlib
from pathlib import Path

source = Path.home() / "mobile-lab" / "ios-arch" / "Info.plist"
with source.open("rb") as handle:
    info = plistlib.load(handle)

for key in ("BuildVersion", "ProductVersion", "ProductType"):
    print(f"{key}: {info.get(key, 'not present')}")
```

Purpose: the code reads device metadata from a synthetic property list. Dependencies are the Python standard library. Expected output is three labelled values. Interpretation: the product version and build version identify the installed system. The values do not prove that the device was updated at the backup time. Error handling: an invalid file raises an exception and must be logged. Limitations: property lists can be binary or XML. The `plistlib` module handles both.

Validation status: NOT_TESTED.

### Validating a Synthetic Backup Workflow

A training workflow should be verified before it is trusted. Use a synthetic backup created from a test device. Confirm that the manifest opens, that at least one domain resolves to a known application, and that a file hash matches the manifest value. If a parsing tool is used, record its name, version, and input type. Tools such as iLEAPP accept a backup folder directly and can prompt for a password when encryption is detected. A result from a tool is derived output and must be labelled as such.

Validation status for the examples above is NOT_TESTED. They are illustrative and must be executed in the lab before reliance.

## Advanced Topics and Limitations

### Lock States and Acquisition

A device in Before First Unlock state exposes only classes that need no passcode. A device in After First Unlock state exposes more. A device that is unlocked at collection exposes the most through backup and agent methods. A device that reboots during examination can drop back to Before First Unlock. This is why an examiner records not just locked or unlocked, but also the state since boot.

### Activation Lock and Device Management

Activation Lock ties a device to an Apple Account. It is a theft deterrent. It does not encrypt user data by itself, but it can prevent reuse of the device. Mobile device management can enforce passcode rules and remote wipe. Both create policy records that may appear in a backup or a management service. These records show configuration, not user behavior.

### Cloud Interaction

iCloud backup and sync create records outside the device. A local backup may be older than a cloud backup. A cloud record may survive deletion from the device. The examiner treats cloud evidence as a separate source and follows the applicable legal process. Never attempt to access another person's cloud account.

### Anti-Forensic Indicators

Unusual gaps in database row identifiers, missing expected domains in a manifest, and system logs that stop abruptly can indicate deliberate change. Each has benign explanations such as retention policy or application update. Report them as observations requiring corroboration.

### Limits to State

- The device model and OS version determined available acquisition methods.
- The lock state and time since boot determined which protection classes were readable.
- A backup is a filtered view, not a complete copy of the device.
- Raw storage is encrypted and is not interpretable without keys.
- Cloud records were not collected unless a separate documented process was used.
- Property list values and application rows are state records, not proof of user action.

## Summary

iOS architecture joins a verified boot chain, a sealed system volume, a strict application sandbox, and per-file encryption. Those features make artifact locations predictable but acquisition difficult. An examiner records model, version, and lock state, uses backups and logical methods where possible, and clearly states what encryption prevents. The following notes develop data protection, keychain behavior, and acquisition methods in detail.

## References

- [Apple Platform Security](https://support.apple.com/guide/security/welcome/web) — Apple. August 2026 edition. Accessed 2026-11-27.
- [Apple File System Reference](https://developer.apple.com/library/archive/documentation/FileManagement/Conceptual/APFS_Guide/Introduction/Introduction.html) — Apple. Accessed 2026-11-27.
- [NIST SP 800-101 Rev. 1, Guidelines on Mobile Device Forensics](https://csrc.nist.gov/pubs/sp/800/101/r1/final) — NIST. May 2014. Accessed 2026-11-27.
- [iLEAPP: iOS Logs, Events, And Plist Parser](https://github.com/abrignoni/iLEAPP) — Abrignoni and contributors. Accessed 2026-11-27.
- [SQLite documentation](https://www.sqlite.org/docs.html) — SQLite Consortium. Accessed 2026-11-27.
- [Apple Developer: App Sandbox](https://developer.apple.com/documentation/security/app-sandbox) — Apple. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
