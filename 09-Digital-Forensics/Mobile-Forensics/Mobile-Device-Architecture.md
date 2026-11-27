---
title: Mobile Device Architecture
aliases:
  - Smartphone Hardware Architecture
  - Mobile Hardware Fundamentals
tags:
  - digital-forensics
  - mobile-forensics
  - architecture
type: architecture
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Module 09
difficulty: beginner
---

# Mobile Device Architecture

> [!info]+ Key idea
>
> A mobile device is a system of cooperating processors, memory, storage, radios, and sensors under a single operating system. Each component creates or holds different evidence, and hardware security decides which of those records an examiner can actually read.

To understand mobile forensics, you must first understand the machine. A phone looks like a single object, but it behaves like a small network of computers inside one case. The application processor runs the operating system. A baseband processor runs the cellular modem. A secure processor protects secrets. Sensors stream data into applications. Storage holds both the operating system and a large amount of user data. This note describes those parts, how they connect, and what each part means for an examination. Details that belong to a specific operating system are left to [[Android-Architecture]] and [[iOS-Architecture]].

## Fundamentals

### What Counts as a Mobile Device

In forensics, a mobile device is a portable computing device with its own operating system, persistent storage, and at least one wireless interface. The category includes smartphones, tablets, some wearables, and feature phones. The NIST mobile forensics guide uses a broad definition because the field changes quickly. What matters is not the shape of the device. What matters is that it stores data, runs software, and connects to networks.

A modern smartphone has several properties that shape an examination.

- It has a unique identity at several layers, including an International Mobile Equipment Identity, shortened to IMEI, and hardware serial numbers.
- It stores user data in non-volatile memory that keeps content without power.
- It uses a passcode or biometric to control access.
- It connects to cellular networks, Wi-Fi networks, Bluetooth devices, and sometimes satellite services.
- It runs applications from more than one source.

### Why Hardware Knowledge Matters

An examiner who does not understand hardware cannot explain acquisition limits. Consider a common case. A tool reports that it could not extract a message database. The reason may be that the device was locked, that the file is encrypted with a key unavailable before first unlock, that the application stores data only in cloud sync, or that the storage chip cannot be read without a proprietary controller. Each reason points to a different hardware or system fact. Without that knowledge, the examiner cannot report the limit accurately.

Hardware knowledge also prevents mistakes. Removing a storage chip from a modern phone often destroys the only copy of data that could be recovered, because the chip is paired with a controller key. Attempting physical methods on hardware you do not understand can turn a difficult case into an impossible one. The rule is simple. Preserve first, learn the hardware, then choose a method.

### Core Terminology

The following terms are used throughout the module.

- System on a Chip, shortened to SoC, is a single integrated circuit that contains the CPU, graphics processor, memory controller, and several specialized blocks.
- CPU is the central processing unit that runs general instructions.
- RAM is volatile memory used for running code and active data.
- Non-volatile storage keeps data when power is removed.
- eMMC is an embedded storage standard that combines flash memory and a controller in one package.
- UFS is a newer high-speed embedded storage standard used in many recent phones.
- Baseband is the processor and firmware that handle cellular communication.
- Trusted execution environment, shortened to TEE, is an isolated area that runs sensitive code away from the main operating system.
- Secure Enclave is Apple's dedicated security coprocessor.
- Firmware is low-level software stored in the device that controls hardware.
- Bootloader is the code that starts the operating system.

### Device Categories

Different device categories present different forensic problems.

| Category | Typical storage | Typical security | Forensic note |
|---|---|---|---|
| Feature phone | Small flash memory | Simple PIN or no lock | Vendor tools often read contacts and messages directly |
| Smartphone | eMMC or UFS, tens to hundreds of gigabytes | Hardware-backed encryption, secure boot | Most modern casework involves this category |
| Tablet | eMMC or UFS | Similar to smartphone | Often has more app data and cloud sync |
| Wearable | Small flash, paired to phone | Paired-device security | Data may live on the phone, in the watch, or in both |
| Rugged or industrial device | eMMC, sometimes removable storage | Varies widely | Documentation is often poor; vendor support matters |

The exam question is always the same. Where is the data, what protects it, and what interface can reach it?

## Technical Internals

### System on a Chip

The SoC is the center of the device. It integrates several blocks.

- One or more CPU cores run the operating system and applications. Modern designs use a mix of high-performance and high-efficiency cores.
- A graphics processing unit handles image rendering and some computation.
- A memory controller manages RAM.
- A neural or signal processor handles camera processing, speech, and machine learning tasks.
- Hardware accelerators handle video encoding, cryptography, and image processing.
- Security blocks provide secure boot, key storage, and random number generation.

The SoC matters to forensics because many security decisions happen inside it. Keys may be generated and stored in hardware blocks that never expose the raw key bytes to the operating system. This is why software acquisition cannot always recover keys. The examiner may successfully copy every file and still be unable to decrypt them.

### Memory Hierarchy

A phone uses several kinds of memory.

1. Processor registers hold values currently in use.
2. Cache memory holds recently used instructions and data near the CPU.
3. RAM holds the operating system kernel, running processes, and file caches.
4. Non-volatile storage holds the operating system, applications, and user data.

RAM is volatile. It is lost when power is removed. It is also the source of powerful evidence. Encryption keys, decrypted file pages, running process data, and network connections can exist in RAM. This is why the After First Unlock state matters. When a device has been unlocked, some keys remain in memory even when the screen is off. A power cycle destroys them.

Forensic acquisition of phone RAM is far harder than acquisition of computer RAM. There is no standard memory port. Specialized tools may use a debug interface or a kernel module. On production devices, those interfaces are usually locked. Most casework therefore treats RAM as unavailable and relies on storage and backups.

### Non-Volatile Storage

Modern phones use flash storage. Flash memory stores data in cells that must be erased before they can be rewritten. A flash translation layer maps logical addresses used by the operating system to physical locations in the memory chips. This mapping exists because flash cells wear out and cannot be overwritten in place.

Three consequences follow.

- Wear leveling spreads writes across the chip. A logical address does not map to a fixed physical cell over time.
- Garbage collection reclaims blocks that contain stale data. Old copies of data may disappear without any application deleting them.
- TRIM tells the storage controller that certain logical blocks are no longer in use. The controller can erase them early.

These behaviors limit deleted data recovery. On a magnetic disk, a deleted file may remain in place until overwritten. On flash storage, the controller may erase it quickly. This topic is examined further in [[Mobile-Storage]].

eMMC and UFS both include a controller. The controller handles error correction, bad block management, and the mapping layer. Some devices pair the storage chip with a key held elsewhere in the SoC. Removing the chip and reading it in a generic reader then produces encrypted or unusable output. This is one reason physical acquisition is much less useful on modern devices than it was on older ones.

### The Baseband Processor

The cellular modem is a separate processor with its own firmware and memory. It handles radio signals, SIM functions, and call setup. It connects to the application processor through a bus. From the main operating system's point of view, the modem is a device that responds to commands.

The baseband creates evidence that the operating system may not store. Call setup records, cell identity, signal measurements, and SIM identifiers can exist in modem memory or logs. Some of these values can be queried from the operating system with diagnostic commands. Others are only available through vendor tools or provider records.

The baseband also creates forensic limits. A phone may be able to connect to a cellular network even when the application processor is locked. The reverse is also true. An examiner who isolates a device in a Faraday bag prevents new network records from being created, but also stops legitimate sync that might preserve evidence.

### Secure Processing and Keys

Modern devices include an isolated security environment. On Apple devices this is the Secure Enclave. On Android devices it is a trusted execution environment, sometimes with additional hardware called StrongBox. These environments run code that the main operating system cannot inspect. They hold keys, enforce passcode rate limits, and perform biometric matching.

The forensic consequence is that certain operations cannot be performed by copying files. To unlock a key, the secure processor must receive the passcode or the result of a successful biometric match. An examiner with a forensic image but no passcode cannot ask the secure processor to perform that operation. This is examined in detail in [[Secure-Enclave]] and [[Android-Keystore]].

### Sensors and Radios

A phone contains many sensors.

- A GPS receiver computes position from satellite signals.
- Wi-Fi and Bluetooth radios discover nearby devices and access points.
- An accelerometer measures acceleration and orientation.
- A gyroscope measures rotation.
- A barometer measures air pressure.
- A microphone and camera capture audio and video.
- A light sensor and proximity sensor support screen behavior.

Applications read these sensors through operating system interfaces. The resulting records may be stored in app databases, system logs, or cloud services. A location artifact, for example, may come from GPS, from a Wi-Fi access point map, or from a cell identifier. The examiner must identify the source before interpreting the value. [[Location-Artifacts]] covers this in detail.

### SIM, Identity, and Network Registers

A cellular device holds identity at several layers. The Subscriber Identity Module, shortened to SIM, contains an integrated circuit card identifier and an international mobile subscriber identity, shortened to IMSI. The device itself contains an IMEI. The operating system may also report a vendor serial number and a Bluetooth address. These identifiers are not interchangeable.

The SIM can hold contacts and short messages on some older devices. On modern devices it mainly holds identity and authentication data. When an examiner removes a SIM, the device may lose access to the cellular network and create new log entries. Removing or inserting a SIM is therefore a state change that must be recorded.

Network registers are another source. A service provider may hold records of which IMEI and IMSI were used for a call or data session. These records live outside the device and require a separate legal process. They can corroborate a device identity, but they cannot prove who held the device at that time.

A common misconception is that the IMEI printed on a label always matches the value reported by the operating system. It usually does, but the operating system value can be modified on some devices or emulators. The examiner records both sources separately and does not merge them without explanation.

### Boot Chain and Trust

A modern phone starts through a chain of verified code. Read-only boot firmware verifies a bootloader signature. The bootloader verifies the operating system image. Each stage passes control only after verification succeeds. This is secure boot.

Apple devices use a related process with additional checks. The operating system cannot simply be replaced on a device that has never been unlocked for development, because the boot chain requires signed components. Android devices vary by vendor. Some allow an unlockable bootloader, while others restrict it.

Forensic importance is high. Acquisition tools that need a custom recovery or a modified operating system may require unlocking the bootloader. Unlocking usually wipes user data. That is unacceptable for evidence. An examiner must know whether a proposed method changes the device state before using it. A method that requires a wipe belongs in a lab exercise on a disposable test device, never on evidence.

### Operating System Layers

Above the hardware, both major platforms use layers.

1. The kernel manages processes, memory, files, and device drivers.
2. Hardware abstraction layers or kernel interfaces give higher layers a consistent view of the hardware.
3. Runtime libraries provide common functions such as SQLite, graphics, and cryptography.
4. The application framework exposes services to applications.
5. Applications store data in private areas and communicate through defined interfaces.

This layered design explains why an extraction can be partial. A logical acquisition reads what the framework exposes. A file system acquisition reads files. A physical acquisition reads blocks. Each layer reveals a different view of the same device. None is automatically complete.

### Data Flow Example

Consider a single photograph taken with the camera application.

1. The camera sensor produces raw image data.
2. The image processor converts it into a compressed image file.
3. The application writes the file to shared media storage.
4. The application inserts a row into a media database with a timestamp and location.
5. A backup or sync service may copy the file and database row to a cloud account.
6. A thumbnail may be generated and stored in a cache.

An examiner can find that photograph in at least five places. Each place has a different timestamp meaning and a different level of reliability. This example is the pattern behind most mobile artifacts.

## Forensic Analysis

### Observable Evidence by Component

Each hardware component contributes different evidence.

| Component | Evidence it can provide | Common limit |
|---|---|---|
| Application processor | Running processes, app data in memory, decrypted pages | Volatile; often unavailable on production devices |
| RAM | Keys, decrypted data, active connections | Lost on power cycle; hard to acquire |
| Storage chip | Files, databases, logs, deleted remnants | Encrypted; wear leveling limits recovery |
| Baseband | Cell identifiers, call setup, SIM data | Vendor-specific; provider records often needed |
| Secure processor | Key operations, passcode attempt limits | Cannot read raw keys; requires passcode or match |
| Sensors | Location, motion, environment records | Source must be identified before interpretation |
| Radios | Wi-Fi access points, paired Bluetooth devices | Lists may reflect environment, not user action |

The examiner uses this table to decide which source can answer a question. If the question is whether a device was in a city, storage artifacts and provider records are more useful than an accelerometer reading. If the question is whether a file was opened, cache metadata and application logs are more useful than the file itself.

### Artifact Creation and Location

Hardware events become artifacts through software. A cellular connection creates baseband records and may create an operating system log entry. A GPS fix creates a location record in a system service and may be copied into an application database. A Wi-Fi scan creates a list of access points that may be stored for location assistance.

The storage location determines recovery. System-level records often live in protected partitions that a logical acquisition cannot reach. Application records live in private directories that require either a backup or elevated file access. Cloud copies live outside the device entirely.

### Supported Conclusions

Hardware facts support narrow conclusions.

- An IMEI in a device settings record shows what identifier the operating system reported for that device.
- A baseband log entry with a cell identifier shows that the modem observed that cell at that time.
- A secure boot record shows that a boot stage passed verification. It does not prove that no software was modified later.
- A paired Bluetooth address in a settings database shows a pairing record. It does not prove that a specific person paired the devices.

Alternative explanations must be stated. An IMEI can be spoofed in software. A cell identifier can be recorded while the device is stationary and the network changes towers. A pairing record can be restored from a backup.

### Reliability and Correlation

Hardware-derived records vary in reliability. A serial number burned into a chip is more reliable than a settings value that an application can write. A cryptographic boot measurement is stronger than a log line. A GPS coordinate from a dedicated receiver with a clear sky view is more precise than a Wi-Fi-based estimate.

Correlation improves conclusions. A call record in the operating system, a baseband call setup record, and a provider call detail record together support a stronger finding than any one of them. A location history entry, a photograph coordinate, and a cell tower record together support a stronger location finding. Each source must remain separately documented.

## Practical Implementation

### Lab Environment

Use an Android emulator with a synthetic profile, or a personal test device that contains no private data. The commands below only read public properties and do not alter the device. They require the Android Debug Bridge, shortened to ADB, which is described in detail in `09-Digital-Forensics/Mobile-Forensics/Android-Debug-Bridge.md` from this domain's inventory.

### Example: Recording Device Properties

The following Bash example uses ADB to read non-sensitive device properties from an authorized test device. It writes the output to a working folder.

```bash
#!/usr/bin/env bash
# Authorized lab device only. Read-only property queries.
set -euo pipefail

work="$HOME/mobile-lab/architecture"
mkdir -p "$work"

adb devices -l > "$work/adb-devices.txt"
adb shell getprop ro.product.model > "$work/model.txt"
adb shell getprop ro.build.version.release > "$work/os-version.txt"
adb shell getprop ro.product.cpu.abi > "$work/cpu-abi.txt"
adb shell getprop ro.boot.bootloader > "$work/bootloader.txt"

cat "$work/model.txt" "$work/os-version.txt" "$work/cpu-abi.txt"
```

Purpose: the script records the device identity and OS version before any acquisition. Installation: install Android Studio platform tools, then confirm that `adb` is on the path. Syntax: `adb shell getprop <name>` reads one system property. Privileges: no root access is needed. Expected output: one value per file, such as a model name, an OS version number, and a CPU architecture string. Interpretation: these values decide which tools and methods are available. Errors: an empty response means the property is not defined on that device. An `unauthorized` message means USB debugging was not approved on the test device.

Limitations: properties are reported by the operating system and can be changed by a vendor build. They are not a substitute for a physical serial number. Defensive relevance: recording the OS version allows the examiner to select the correct parser and to report limits accurately.

Validation status: NOT_TESTED.

### Example: Inventorying Filesystem Roots

The following Python example reads a synthetic text inventory of top-level directories and reports which paths are present. It does not contact a device.

```python
from pathlib import Path

source = Path.home() / "mobile-lab" / "architecture" / "root-listing.txt"
lines = source.read_text(encoding="utf-8").splitlines()
known = {"/system", "/vendor", "/data", "/boot", "/cache", "/sdcard"}

present = sorted({line.strip() for line in lines if line.strip() in known})
missing = sorted(known - set(present))

print("Present roots:", ", ".join(present) if present else "none")
print("Not observed:", ", ".join(missing) if missing else "none")
```

The objective is to compare an observed directory listing with expected Android root directories. Dependencies are the Python standard library only. Expected output is two lines listing present and absent roots. Interpretation: an absent root may be merged into a dynamic partition on newer Android versions, or the extraction may be incomplete. It does not prove that the directory does not exist on the device. Error handling: a missing input file raises `FileNotFoundError`. Limitations: the script checks names only, not contents or permissions.

Validation status: NOT_TESTED.

### A Minimal Hardware Record

Every examination should begin with a short hardware record. The following text shows the fields to capture. The values are fictional and are shown only as a format example.

```text
Evidence ID: MOB-HW-0007
Device model: SYNTHETIC-TEST-PHONE
Reported OS version: SYNTHETIC-1.0
Reported IMEI: 000000000000000
SIM present: not recorded in this lab exercise
Lock state at collection: unlocked test device
Network state: airplane mode
Collection method: read-only property queries
Tool and version: adb, lab build
Hash of property output: recorded in derived/hashes.sha256
```

Purpose: this record lets a second examiner repeat the work. It also shows which facts came from the device and which came from the examiner. Installation: none. Expected output is a plain text file in the original evidence folder. Interpretation: each field is an observation, not a conclusion. Limitations: the reported IMEI is not verified against a physical label. Defensive relevance: recording the lock and network state explains later changes in the device.

Validation status: NOT_TESTED.

## Advanced Topics and Limitations

### Hardware Variants and Dynamic Partitions

Recent Android devices often use dynamic partitions. Several logical partitions share one physical super partition. The boundaries are described in metadata rather than in a fixed partition table. This complicates file system acquisition because a raw copy of one logical partition requires understanding the metadata. Details are covered in [[Android-Partitions]].

Apple devices use a different model. The operating system is in a sealed system volume, while user data is in a separate volume. The sealed design limits modification and affects which keys protect which files. Details are covered in [[iOS-Architecture]].

### Cross-Component Correlation

Advanced examinations correlate hardware-level and software-level records. Examples include the following.

- Matching a baseband cell identifier to a location estimate stored by a mapping application.
- Matching a boot record to an operating system update timestamp.
- Matching a USB connection record in the operating system to a charging or transfer event.
- Matching a Wi-Fi access point list to a later location history entry.

Every match must be documented with both source files and their hashes. A match is a hypothesis supported by two observations, not a single merged fact.

### Emerging Techniques

Two trends affect hardware-based analysis. First, more devices integrate security into the main SoC, with no separate security chip that an examiner could reason about independently. Second, more user data moves to cloud services, so the local hardware becomes a cache rather than the primary record. Both trends push practice toward logical acquisition, backup parsing, and provider records.

Research in this area often uses public challenge images and emulators. Before recommending a dataset, check its licence and confirm that it does not contain real private data. NIST CFReDS and Digital Corpora are useful starting points. Verify the licence for each dataset before use.

### Limits to State

The examiner must state the following hardware-related limits when they apply.

- The storage is encrypted and raw blocks are not interpretable.
- The secure processor did not expose keys because the device was in a locked state.
- RAM was not acquired, so memory-resident keys and processes are unknown.
- The baseband records were not acquired, so cellular observations rely on provider records.
- The device model uses dynamic partitions or a sealed volume, so partition-level views are logical rather than physical.
- Sensor records were produced by applications and reflect application logic, not direct hardware truth.

## Summary

Mobile device architecture explains where evidence lives and why acquisition methods have limits. The SoC, RAM, storage, baseband, secure processor, and sensors each hold different records. Secure boot and hardware key storage prevent many low-level acquisition methods from working on current devices. An examiner uses this knowledge to choose a method, document a limit, and interpret an artifact correctly. The next notes move from hardware to the operating systems that organize it.

## References

- [NIST SP 800-101 Rev. 1, Guidelines on Mobile Device Forensics](https://csrc.nist.gov/pubs/sp/800/101/r1/final) — NIST. May 2014. Accessed 2026-11-27.
- [Apple Platform Security](https://support.apple.com/guide/security/welcome/web) — Apple. August 2026 edition. Accessed 2026-11-27.
- [Android Open Source Project](https://source.android.com/) — Google. Accessed 2026-11-27.
- [Android Developers: Back up user data](https://developer.android.com/guide/topics/data/backup) — Google. Accessed 2026-11-27.
- [Android Debug Bridge documentation](https://developer.android.com/studio/command-line/adb) — Google. Accessed 2026-11-27.
- [JEDEC UFS standard overview](https://www.jedec.org/standards-documents/technology-focus-areas/embedded-storage/universal-flash-storage-ufs) — JEDEC. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
