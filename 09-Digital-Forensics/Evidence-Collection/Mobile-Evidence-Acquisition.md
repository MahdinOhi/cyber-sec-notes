---
title: Mobile Evidence Acquisition
aliases:
  - Acquiring Mobile Device Evidence
  - Mobile Device Acquisition
tags:
  - digital-forensics
  - evidence-collection
  - mobile-forensics
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Collection Concepts and Workflows
---

# Mobile Evidence Acquisition

Mobile evidence acquisition is the process of extracting data from phones, tablets, and their associated cloud services while preserving integrity. Mobile devices are harder to acquire than computers because they are locked, encrypted, always connected, and controlled by an operating system that limits raw access.

> [!info]+ Key idea
>
> Mobile acquisition depends heavily on lock state and encryption. Isolate the device, record its state before any action, and choose the least invasive method that can still answer the question.

The published guide is NIST SP 800-101 Rev. 1 (May 2014), which superseded the 2007 version. It remains the reference document but predates modern devices. Treat it as historical guidance and verify current device behavior. All acquisition must occur in an authorized lab with disposable or owned devices.

```mermaid
flowchart TD
  STATE["Record lock and power state"] --> LOCK{"Device unlocked"}
  LOCK -->|Yes| LOGICAL["Logical or file-system acquisition"]
  LOCK -->|No| PASS{"Passcode known"}
  PASS -->|Yes| SUPPORTED["Use passcode-supported method"]
  PASS -->|No| LIMIT["Document limit and consider cloud sources"]
```

The diagram shows how lock state drives method choice. Record the state before any action, because later actions may change it.

---

## Fundamentals

### What makes mobile acquisition different

A mobile device combines a computer, a radio, and a sensor suite in a sealed unit. Several properties affect collection:

- The device is usually locked with a personal identification number (PIN), password, biometric, or pattern.
- User data is encrypted at rest. On modern Apple iOS and Android devices, decryption keys are tied to the passcode and hardware.
- The device maintains radio connections (cellular, Wi-Fi, Bluetooth) that can modify data during collection.
- The operating system sandbox prevents one application from reading another application's raw files.
- Much data may exist only in a linked cloud account rather than on the device.

These properties mean that "image the disk" is rarely possible in the way it is for a laptop. See [[Live-vs-Dead-Acquisition]] for the general distinction.

### The role of lock state

Lock state is the single most important factor. A device that is unlocked and on gives the widest access. A device that is locked may give only limited logical data. A device that is powered off may require the passcode to decrypt anything. After a reboot, many devices enter a state where data is fully encrypted until first unlock. An examiner must record the state at the moment of seizure and avoid actions that change it.

### Acquisition levels

Acquisition methods form a ladder from least to most detailed:

- Manual acquisition. The examiner photographs screens or records what the device displays. It captures only visible content.
- Logical acquisition. The operating system's own interfaces export a structured subset of data, such as contacts, messages, and call logs. A backup is a form of logical acquisition.
- File-system acquisition. The examiner obtains a copy of the file system, including application data that logical tools may skip.
- Physical acquisition. The examiner copies the raw storage, including unallocated space. On modern encrypted devices this is often impossible without the passcode and device-specific support.

[[Logical-Acquisition-Mobile]], [[File-System-Acquisition-Mobile]], and [[Physical-Acquisition-Mobile]] in the mobile forensics domain describe these levels in depth.

### Isolation and radio control

A live device can receive messages that overwrite volatile records. To prevent remote changes, examiners use isolation:

- Airplane mode disables radios through the device interface.
- A Faraday bag or tent blocks radio signals externally.
- Bluetooth and Wi-Fi are disabled where the interface allows it.

Record which isolation method was used and when. A Faraday bag may also block Global Positioning System (GPS) signals and can affect the clock. Never place a device in isolation without documenting it, because isolation itself changes device state.

---

## Technical internals

### Android architecture relevant to acquisition

Android stores user data in partitions protected by the application sandbox. The user data partition holds application databases and files. Access options include:

- Android Debug Bridge (ADB), a command-line tool that talks to a device daemon. ADB works if USB debugging is enabled and the host is authorized.
- ADB backup, which can produce an archive of application data if backup is allowed.
- Recovery-mode procedures that copy partitions.
- Bootloader-level access, which may be locked or may wipe data when unlocked.

See [[Android-Architecture]], [[Android-Debug-Bridge]], and [[Android-Device-Encryption]]. Encryption on Android has evolved from full-disk encryption to file-based encryption. See [[Android-Data-Partitions]] and [[Encryption-Mobile]].

### iOS architecture relevant to acquisition

iOS uses a hardware-backed key hierarchy and data protection classes. Keys for protected data are derived from the user's passcode and the device's hardware identifier in the Secure Enclave. Practical consequences:

- A locked device may expose only unprotected data.
- A backup produced by the operating system or a forensic tool can contain more data if the passcode is known.
- An iTunes-style or Finder backup may be encrypted with a separate backup password.

See [[iOS-Architecture]], [[iOS-Data-Protection]], [[iOS-Keychain]], and [[iOS-Backups]].

### Backups as evidence

A backup is a structured copy of selected data. Android backup formats and iOS backup formats differ; see [[Android-Backup-Formats]] and [[iOS-Backup-Formats]]. A backup is a logical acquisition: it may omit deleted records, unallocated space, and some application data. It is still valuable because it is reproducible and often contains SQLite databases. [[SQLite-Forensics]] explains how to examine those databases. Preserve the original backup file and work on a copy.

### Cloud-linked data

Modern phones synchronize with cloud services. Data such as messages, photos, and backups may exist in the cloud but not locally. [[Mobile-Cloud-Synchronization]] covers this relationship. Cloud collection has its own rules; see [[Cloud-Evidence-Collection]]. Record whether the device was connected during acquisition, because sync can change both device and cloud state.

### Hash and metadata handling

Every acquired file receives a cryptographic hash. The hash is computed on the original acquired file, and analysis uses a verified copy. This separation is the same as in [[Original-vs-Forensic-Image-vs-Working-Copy]]. Record the tool name, version, device model, operating system version, serial number, lock state, isolation method, and acquisition time with timezone.

---

## Forensic analysis

### Observable evidence

Observable evidence includes the device identifiers reported by the tool, the list of extracted files, file hashes, timestamps embedded in records, and tool warnings. For example, a logical extraction may report that a particular application's database was present and parsed. That is an observation about the extraction.

### Artifact sources

Mobile artifacts come from application databases, caches, logs, and system settings. Common sources are call logs, short message service (SMS) databases, browser history, location caches, and media metadata. [[Call-Logs]], [[SMS-and-Messaging-Artifacts]], [[Location-Artifacts]], and [[Application-Caches]] describe these. Acquisition determines which sources are available. A logical extraction may miss a cache that a file-system acquisition would capture.

### Supported and unsupported conclusions

From an acquired database the examiner can report records that were present in the extracted copy. The examiner cannot claim that a record proves a person's physical location at a given time without addressing GPS accuracy, timezone, and clock drift. [[Mobile-Forensic-Limitations]] lists constraints. Never claim that a file timestamp proves when a person acted.

### Alternative explanations

A message record may be synchronized from a cloud service rather than created on the device. A photo's location may come from metadata copied from another file. A missing application database may reflect a tool limitation rather than absence of data. State these alternatives. When a tool reports "not extracted," treat that as "not extracted by this method," not "does not exist."

### Reliability and validation

Validate every extraction. Check that the reported device identifier matches the seized device. Confirm that file hashes are stable across a second read where possible. Use two independent tools when the result matters. Record tool versions because parsers change. [[Forensic-Acquisition-Verification]] describes verification practice.

---

## Practical implementation

The following commands are illustrative and were not executed. Validation status: `NOT_TESTED`. Use only on a disposable lab device or emulator.

### Recording device state with ADB

```bash
# Query a connected Android device for its model and operating system version.
adb devices
adb shell getprop ro.product.model
adb shell getprop ro.build.version.release
```

Purpose: document which device is connected. Installation: install the Android platform tools package. Syntax and options: `adb devices` lists connected devices and their state; `adb shell getprop` reads system properties. Privileges: USB debugging must be enabled and the host authorized on the device. Expected output: a device identifier such as `emulator-5554` and property values such as a model name and a version number. Interpretation: compare these with the evidence label. Errors: "device unauthorized" means debugging authorization was not granted. Limitation: these commands do not unlock the device or bypass encryption. Forensic relevance: record the output in the acquisition notes before any extraction.

### Pulling a logical subset

```bash
# Pull a specific application data directory from an emulator to a working folder.
adb exec-out run-as com.example.labapp \
  tar -cf - /data/data/com.example.labapp 2>/dev/null \
  > /work/mobile/logical/labapp.tar
```

Purpose: copy application data through a supported interface. Installation: ADB as above. Syntax: `run-as` switches to the application's user context on debuggable builds; `tar -cf -` streams an archive to standard output; the redirect writes it to the working directory. Privileges: the application must be debuggable, or the device must be rooted. Expected output: an archive file in `/work/mobile/logical/`. Interpretation: this is a logical subset, not a full image. Errors: "run-as: package not debuggable" means the method cannot be used. Limitation: `run-as` fails on production builds; a forensic tool or backup is then needed. Forensic relevance: never write to the device; all output goes to the working directory.

### Hashing the extraction

```bash
# Hash the extracted archive and record the result.
sha256sum /work/mobile/logical/labapp.tar \
  | tee /work/mobile/logical/labapp.tar.sha256
```

Purpose: preserve integrity evidence. Installation: GNU coreutils. Expected output: a hexadecimal SHA-256 value. Interpretation: store the value in the collection record; verify it before analysis begins. Limitation: the hash covers the archive, not the original device storage.

### Acquisition record excerpt

```yaml
evidence_id: MOB-20261127-001
device_model: "lab emulator, Pixel-like"
os_version: "illustrative"
serial: "emulator-5554"
lock_state_at_seizure: "unlocked"
isolation: "airplane mode enabled at 09:12 UTC"
method: "ADB logical pull"
tool: "adb 35.x"
hash_algorithm: "SHA-256"
hash_value: "illustrative-placeholder"
timezone: "UTC"
```

The hash value is a placeholder. Do not present invented values as real results.

---

## Advanced

### Automating an acquisition manifest

```python
"""
Objective: build a manifest for mobile extraction files.
Dependencies: Python 3.11+ standard library.
Installation: none required.
Validation status: NOT_TESTED. Illustrative example.
"""
import hashlib
from datetime import datetime, timezone
from pathlib import Path

WORK = Path("/work/mobile/logical")

def digest(path: Path) -> str:
    h = hashlib.sha256()
    with path.open("rb") as fh:
        for block in iter(lambda: fh.read(1 << 20), b""):
            h.update(block)
    return h.hexdigest()

rows = []
for item in sorted(WORK.glob("*.tar")):
    rows.append({
        "name": item.name,
        "bytes": item.stat().st_size,
        "sha256": digest(item),
        "utc": datetime.now(timezone.utc).isoformat(),
    })
for row in rows:
    print(f"{row['name']} {row['sha256']}")
```

Structure: the script scans a working folder for archives and hashes each. Key functions: `hashlib.sha256` and `Path.glob`. Error handling: unreadable files raise an exception that a production script should log. Limitations: this does not validate that the extraction was complete.

### Choosing a method under constraints

Use a decision process:

1. Record lock state and power state.
2. If the device is unlocked, prefer a logical or file-system acquisition that the state allows.
3. If locked but the passcode is known, consider a method that uses it.
4. If locked and the passcode is unknown, document the limit and consider cloud sources.
5. Isolate radios before any extraction that can be delayed.

### Encryption and key material

Modern devices tie decryption to hardware and passcodes. Physical acquisition may return encrypted bytes that cannot be interpreted. See [[Secure-Enclave]] and [[Android-Keystore]]. An examiner must state that encrypted data was collected but not decrypted, rather than implying it was analyzed.

### Anti-forensic indicators

Signs of deliberate obstruction include disabled USB debugging, unexpected factory reset, mismatched device identifiers, or tool warnings about an unverified bootloader. Record these as observations and consider alternative explanations such as ordinary user settings.

### Cross-source correlation

Correlate device records with [[Cloud-Audit-Logs]] and [[Mobile-Backups]]. A message present in the cloud but absent on the device may reflect sync settings or deletion. Build a timeline in UTC and record each source's timezone. See [[Timeline-Reconstruction-Logs]].

---

## Summary

Mobile acquisition is governed by lock state, encryption, and isolation. Prefer the least invasive method that can answer the question, preserve the original extraction, and analyze a verified copy. Report limits openly when the device or encryption prevents deeper access.

## Worked Acquisition Scenarios

Mobile outcomes depend on the device state. The three scenarios below show how the same principles lead to different methods. All are fictional lab cases. No real device or personal data is involved.

### Scenario one: unlocked Android lab device

An examiner receives an unlocked Android device in airplane mode. The goal is to collect application data. The examiner first photographs the screen and records the device model, operating system version, and lock state. ADB is connected through USB debugging, which was enabled before the device was received. The command `adb shell getprop` records properties. A logical pull copies a specific application directory to the working directory. The archive is hashed. The examiner notes that this is a logical subset, not a full image, and that deleting data from the original was not attempted. Because the device is unlocked, the method gives more data than a locked-device method would. The limitation is that unallocated space was not collected. Any conclusion about deleted records must be marked unsupported.

### Scenario two: locked device with a known passcode

An examiner receives a locked iOS device and the owner supplies the passcode in writing. The passcode is recorded in the authorization, not in the evidence file. The examiner decides whether to use it based on the method's support and the case question. If a backup method is chosen, the backup is written to the working directory and hashed. The backup is encrypted with a separate password if that option was used; the password is recorded with the case materials, not with the evidence. The examiner states that a backup is a logical acquisition and may omit deleted records. The passcode itself is not evidence of who used the device.

### Scenario three: locked device with an unknown passcode

An examiner receives a locked device with no passcode. The state is recorded. The examiner does not try to guess or bypass the passcode. Physical acquisition is likely unavailable on a modern encrypted device. The examiner documents the limit and considers cloud-linked sources, because messages and photos may exist in a synced account. Cloud collection needs separate authorization and must be recorded under its own identifier. See [[Cloud-Evidence-Collection]]. The report states which data was collected from the device and which from the cloud, and that no claim is made about data that could not be accessed.

### Common mistakes in mobile collection

Several mistakes recur. Connecting a device to a network before isolation can let messages arrive and overwrite volatile records. Recording the wrong device identifier can mix two devices in one case. Treating a backup as a full image leads to false claims about deleted data. Forgetting to record lock state makes the method choice unexplained. Using one working directory for two devices causes cross-case contamination. Each mistake has a simple control: isolate first, record identifiers, label the method, and use separate directories.

### Validation before reporting

Before reporting, confirm that the device identifier in the tool output matches the evidence label, that lock state was recorded, that isolation was documented, that every extracted file has a hash, and that the tool version is known. If a tool reported "not extracted," state that phrase rather than "not present." See [[Mobile-Forensic-Limitations]] for the broader limits.

## Key Terms and Guided Review

### Glossary

ADB stands for Android Debug Bridge. It is a command-line tool that communicates with a device daemon. It allows property queries and file pulls when USB debugging is enabled and the host is authorized. ADB does not bypass encryption or lock state.

Airplane mode is a device setting that disables cellular and wireless radios. Examiners use it to reduce remote changes during collection. It is not a perfect isolation method because some radios may remain active and the clock may be affected.

A backup is a structured copy of selected data produced by the device operating system or a tool. It is a logical acquisition. It may omit deleted records, unallocated space, and some application data.

Data protection is the Apple iOS system that ties decryption keys to the user passcode and hardware. Data in different protection classes becomes available at different states, such as after first unlock.

Faraday bag is a shielded container that blocks radio signals. It isolates a device from networks. It may also block positioning signals and affect clock behavior, so its use is recorded.

File-based encryption is an Android scheme that encrypts files with separate keys. It differs from full-disk encryption and affects when data becomes available after boot.

Logical acquisition is a method that exports a structured subset of data through supported interfaces. It is less complete than a file-system or physical acquisition but often reproducible.

Lock state describes whether a device is locked, unlocked, powered on, or powered off. It is the main factor in choosing a method and must be recorded before any action.

Physical acquisition is a method that copies raw storage, including unallocated space. On modern encrypted devices it is often unavailable without the passcode and device-specific support.

Rooting is the process of gaining privileged access on an Android device. It changes the device and may wipe data. It is not a neutral collection step and needs explicit authorization.

Secure Enclave is a hardware component in Apple devices that protects keys and performs cryptographic operations. Keys tied to it cannot be read directly by an examiner.

SIM stands for Subscriber Identity Module. It is a card that holds subscriber identity and may contain contacts or messages. It is collected and documented separately from the device.

SQLite is a lightweight database format used by many mobile applications. Parsing SQLite databases is a common source of artifacts. See `Mobile-Forensics/Mobile-Databases.md`.

USB debugging is an Android setting that allows ADB communication. If it is disabled, ADB methods are unavailable unless the device is unlocked and the setting is changed, which alters state.

Working copy is a duplicate of an acquired extraction used for analysis. The original extraction is hashed and stored read-only; the working copy may be modified by tools.

### Guided review questions

Question one: why is lock state recorded before any other action? Guidance: because it determines which methods are possible and later actions can change it. A wrong record makes the method choice unexplained.

Question two: why is a backup not a full image? Guidance: because it exports selected data through a supported interface. It does not include unallocated space and may omit deleted records. Claims about deleted data need a different method.

Question three: what does isolation prevent, and what side effects does it have? Guidance: it reduces remote changes from radios. It may affect positioning signals and clocks, so the method and time must be recorded.

Question four: why must "not extracted" not be reported as "not present"? Guidance: because the phrase describes a tool outcome, not the device state. Different tools or methods may extract the data.

Question five: when is cloud collection a reasonable alternative? Guidance: when data is synced but the device cannot be accessed, and separate authorization exists. The cloud source needs its own identifier and record.

Question six: why do modern devices resist physical acquisition? Guidance: because user data is encrypted with keys tied to the passcode and hardware. Raw bytes may be collected but cannot be interpreted without keys.

Question seven: how does a hash help in mobile acquisition? Guidance: it protects the extracted file from later change. It does not prove the extraction was complete or that the device was authentic.

## References

- [NIST SP 800-101 Rev. 1 Guidelines on Mobile Device Forensics](https://csrc.nist.gov/pubs/sp/800/101/r1/final) — NIST. May 2014. Accessed 2026-11-27.
- [SWGDE Best Practices for Mobile Phone Forensics](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [Android Debug Bridge documentation](https://developer.android.com/tools/adb) — Google. Accessed 2026-11-27.
- [Android Backup overview](https://developer.android.com/guide/topics/data/backup) — Google. Accessed 2026-11-27.
- [Apple iOS Security Guide](https://support.apple.com/guide/security/welcome/web) — Apple Inc. Accessed 2026-11-27.
- [iOS Data Protection overview](https://support.apple.com/guide/security/data-protection-overview/sec1f72e8e01/web) — Apple Inc. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
