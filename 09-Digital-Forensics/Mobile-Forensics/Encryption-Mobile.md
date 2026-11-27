---
title: Encryption on Mobile Devices
aliases:
  - Mobile Device Encryption
  - Encryption and Mobile Forensics
tags:
  - digital-forensics
  - mobile-forensics
  - encryption
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Module 09
difficulty: advanced
---

# Encryption on Mobile Devices

> [!info]+ Key idea
>
> Modern phones encrypt user data by default using keys derived from the passcode and device hardware. An examiner can copy encrypted bytes but cannot interpret them without the keys, so lock state and OS version decide what evidence is available.

Encryption is the main barrier in mobile forensics. It affects every acquisition method. A logical backup may contain decrypted files because the operating system decrypted them during backup. A physical image may contain only ciphertext. This note explains the encryption models used by Android and iOS and their forensic consequences. Deep Apple key handling is in [[iOS-Data-Protection]] and hardware key storage in [[Secure-Enclave]] and [[Android-Keystore]].

## Fundamentals

### Definition and Purpose

Encryption is the transformation of data into an unreadable form using a key. Decryption restores the data with the correct key. Mobile devices encrypt user data to protect it when the device is lost or stolen.

The purpose is privacy and security. The forensic consequence is that copying bytes is not enough. The examiner needs keys, or a process that can use keys, to obtain readable content.

### Key Terms

- Plaintext is readable data before encryption.
- Ciphertext is unreadable data after encryption.
- Key is a value that controls encryption and decryption.
- Full disk encryption protects a whole partition with one key.
- File-based encryption protects files with different keys.
- Key derivation is the process of creating a key from a passcode and other inputs.
- Hardware key is a key generated or stored in device hardware.
- Wrapped key is a key encrypted under another key.
- At rest describes data stored on a device.
- In transit describes data moving over a network.

### Encryption Models

| Model | Scope | Forensic effect |
|---|---|---|
| Full disk encryption | Whole user data partition | All or nothing access after unlock |
| File-based encryption | Individual files or classes | Partial access by class |
| Per-file encryption | Each file has a key | Fine grained protection classes |
| Backup encryption | Backup contents | Separate password required |
| Cloud encryption | Service stored data | Provider and account controls |

## Technical Internals

### Full Disk Encryption

Full disk encryption uses one key to protect the user data partition. Before unlock, the partition is unreadable. After the user enters the passcode, the system derives the key and unlocks the partition. The key remains in memory until the device powers off.

This model is simple. Its forensic consequence is also simple. A device in Before First Unlock state yields little. A device in After First Unlock state may yield everything. A physical copy without the key is useless.

Android used full disk encryption on earlier versions. Newer versions moved to file-based encryption.

### File-Based Encryption

File-based encryption assigns different keys to different files. Android introduced it in Android 7.0. It separates credential encrypted storage, available after unlock, from device encrypted storage, available before unlock. This lets the device run services such as alarms and notifications before the user unlocks.

The forensic consequence is partial access. A locked device may expose device encrypted files while hiding credential encrypted files. The examiner records which storage areas were readable.

### Apple Data Protection

iOS uses a per-file key for each file. The per-file key is wrapped by a class key. Class keys are held in a keybag unlocked by the passcode and hardware. A protection class determines when the class key is available.

A device in Before First Unlock state exposes only classes that need no passcode. A device in After First Unlock state exposes more. A reboot returns the device to Before First Unlock. Details are in [[iOS-Data-Protection]].

### Hardware Keys and Secure Processing

Keys are often generated and stored in hardware. The Secure Enclave on Apple devices and the trusted execution environment or StrongBox on Android perform key operations that the main operating system cannot inspect. A passcode is combined with a hardware key to derive protection keys. Rate limiting prevents repeated guessing.

The forensic consequence is that an examiner cannot extract keys from a file copy. The hardware will not release them. Acquisition must use the unlocked operating system or a lawful key.

### Encryption Algorithms

Mobile devices commonly use the Advanced Encryption Standard, shortened to AES. Files may be encrypted in blocks with modes that provide integrity as well as confidentiality. The exact mode is implementation specific. The examiner does not need to implement the algorithm. The examiner needs to know that ciphertext without keys is not evidence of content.

### Encryption in Transit

Data moving between a device and a service is protected by transport protocols such as Transport Layer Security, shortened to TLS. A network capture may show connection metadata but not message content. The examiner treats network evidence as a separate source. Details belong to `07-Network-Forensics/`.

## Forensic Analysis

### Observable Evidence

Encryption evidence is mostly indirect. An examiner may observe that a partition is encrypted, that a device is in a locked state, that a backup is encrypted, or that a file is unreadable.

A ciphertext region supports the conclusion that bytes were stored. It does not reveal content. A lock state supports a conclusion about available keys, not about user actions.

### Method Selection

Encryption decides which method can work.

- A backup may succeed because the backup service decrypts files.
- A logical acquisition may succeed through supported interfaces.
- A file system extraction may succeed if keys are available.
- A physical acquisition usually returns ciphertext.

The examiner chooses the least invasive method that can answer the question.

### Supported and Unsupported Conclusions

A readable file from an unlocked device supports the conclusion that the file was readable at collection time. It does not prove that the file was created then. An encrypted backup supports the conclusion that a password is required. It does not prove that the password is unknown to the user.

### Reliability and Correlation

A hash of ciphertext supports integrity of the copy. It has no interpretive value. A decrypted file from a backup has content but reflects backup time. A file from a live extraction reflects collection time. Each is labelled.

## Practical Implementation

### Lab Environment

Use synthetic files only. The examples do not encrypt or decrypt real data.

### Example: Documenting Encryption State

```text
Evidence ID: MOB-ENC-0003
Device model: SYNTHETIC-TEST-DEVICE
OS version: SYNTHETIC-1.0
Lock state at collection: locked, not unlocked since boot
Backup type: local, encrypted flag unknown
Collection method: logical file export
Files readable: 42
Files listed but unreadable: 118
Tool and version: lab tool, version recorded in case log
```

Purpose: the record shows what was available and what was not. Expected output is a plain text file in the original folder. Interpretation: each line is an observation. Limitations: the encryption flag is unknown in this synthetic example. A real case must determine it from metadata.

Validation status: NOT_TESTED.

### Example: Checking a Synthetic Backup Flag

```python
import plistlib
from pathlib import Path

manifest = Path.home() / "mobile-lab" / "encryption" / "Manifest.plist"
with manifest.open("rb") as handle:
    data = plistlib.load(handle)

for key in sorted(data):
    if "crypt" in key.lower() or "password" in key.lower():
        print(f"{key}: {data[key]}")
```

Objective: the script prints encryption related fields from a synthetic property list. Expected output is zero or more labelled values. Interpretation: a missing field is not proof that encryption was absent. Check the backup documentation. Error handling: an invalid property list raises an exception. Limitations: field names vary by platform version.

Validation status: NOT_TESTED.

## Advanced Topics and Limitations

### Cloud Encryption

Cloud services encrypt stored data with keys controlled by the service and, in some configurations, by the user. An examiner receives records through lawful process. The records may be incomplete if advanced protection is enabled. State what was requested and received.

### Reboot Risk

A reboot can destroy access to keys held in memory. An examiner avoids actions that restart the device. If a reboot occurs, record it and describe which files became unavailable.

### Limits to State

- Ciphertext cannot be interpreted without lawful key access.
- Lock state and time since boot determined which files were readable.
- Backup encryption may require a separate password.
- Cloud exports depend on account settings and retention.
- The examples are synthetic and were not executed for this note.

## Advanced Depth and Practice

### Historical Development of Mobile Encryption

Early phones did not encrypt user data. A raw copy was readable. Forensics focused on file systems and deleted data. The shift began when devices started holding sensitive information such as email, payment data, and health records.

Full disk encryption appeared first. One key protected the whole user data partition. It was simple to describe and simple to report. A device was either locked and unreadable, or unlocked and readable.

File-based encryption followed. Different files could have different keys and availability rules. Android introduced it in Android 7.0. iOS used a per-file key model through Data Protection. These designs let background services work before unlock while keeping user content protected.

The current generation adds hardware isolation. Keys are generated and used inside secure hardware. The main operating system cannot read them. This is why a file copy is not enough.

### Full Disk Encryption in Detail

Full disk encryption uses one key for the user data partition. The key is derived from the passcode and device specific material. Before unlock, the partition appears as random bytes. After unlock, the key is held in memory and the partition is accessible.

A physical copy of the partition without the key is ciphertext. A device that reboots loses the key. A device that has been unlocked keeps it. The forensic consequence is an all-or-nothing state.

Older Android versions used this model. An examiner must record the OS version because the model changed. A method described for a full disk encrypted device may not apply to a file-based encrypted device.

### File-Based Encryption in Detail

File-based encryption assigns keys to file classes. Android separates credential encrypted storage from device encrypted storage. Credential encrypted files require the user passcode. Device encrypted files are available before unlock. Background services can use device encrypted files while user content stays protected.

The examiner may collect device encrypted files from a locked device and no credential encrypted files. This is a partial result. It does not mean that no user data exists.

Application keys in the Keystore are a separate layer. They may be bound to authentication. A key may require unlock before use. [[Android-Keystore]] covers that layer.

### Apple Data Protection in Detail

iOS encrypts each file with a per-file key. The key is wrapped by a class key. The class key is held in a keybag unlocked by the passcode and hardware. A protection class decides when the class key is available.

Complete Protection requires unlock. Protected After First Unlock becomes available after the first unlock and stays available until reboot. No Protection is available at all times. An examiner reads the lock state and time since boot to predict which files are readable.

A file's metadata may be visible while its content is not. The examiner separates the statement that a file exists from the statement that its content was read.

### Hardware Key Isolation

Secure hardware generates and stores keys. The main operating system requests operations but never sees raw key bytes. This applies to the Secure Enclave on Apple devices and the trusted execution environment or StrongBox on Android.

A key fused to a device cannot be used on another device. A storage chip removed from the phone cannot be decrypted elsewhere. This is why physical acquisition declined.

Rate limiting is part of the hardware. Failed passcode attempts cause delays. An examiner must not perform repeated attempts.

### Encryption Algorithms and Modes

Mobile devices commonly use AES. Files may be encrypted block by block with modes that provide integrity. The exact construction is implementation specific. An examiner does not need to implement the algorithm. The examiner needs to know that ciphertext without keys is not content.

A report should not speculates about algorithm strength. Record that encryption was present and that keys were unavailable.

### Encryption in Transit

Data moving over networks is protected by transport protocols. A network capture may show connection metadata but not content. The examiner treats network evidence as a separate source. Cross-domain details belong to `07-Network-Forensics/`.

### Validation and Reporting

Validate an encryption assessment on a synthetic image with known encrypted and unencrypted regions. Confirm that the tool identifies them correctly. Record the tool version.

A report should name the encryption model, the lock state, the key availability, and the consequence. An encrypted region is a finding. It is not a failed acquisition.

### Cloud Encryption Models

Cloud services encrypt stored data. Some encryption uses keys controlled by the service. Other categories use end-to-end encryption with keys on the user's devices. Apple's Advanced Data Protection extends end-to-end encryption to more categories.

A provider export under service-controlled encryption may contain readable records. Under end-to-end encryption, fewer categories are available. The examiner states what was requested and received. An absent category may reflect encryption settings, not an event.

A cloud account may include data from several devices. A record may originate from a device that was never collected. State the account context.

### Backup Encryption

A backup may have its own password. This is separate from the device passcode. An encrypted iOS backup protects keychain items and more content. An encrypted Android debug bridge backup protects the archive body.

An examiner with lawful password access can parse the backup. Without it, the parser may list files but not read protected content. Guessing is not acceptable. The report states the limit.

### Reboot and State Change

A reboot moves an After First Unlock device to Before First Unlock. Memory resident keys are lost. Files that were readable may become unreadable. The examiner avoids reboots and records any unexpected restart.

A device that powers off due to a dead battery has the same effect. Charging a device does not restore the keys. A passcode is required after a reboot.

### Common Student Errors

The first error is treating a physical image as a complete evidence source on a modern device. It is often ciphertext. The second error is assuming that a locked device has no readable data. Device encrypted files may be available. The third error is conflating the device passcode with a backup password. They are separate.

A fourth error is reporting that encryption proves a person's intent. Encryption is a default device setting. It does not show that a person chose it for a specific purpose.

### Documentation Template

A careful record reads as follows. "Encryption model: file based, as reported by the OS version. Lock state at collection: locked, unlocked since boot recorded. Readable classes: those available after first unlock. Physical image: acquired and hashed, user data region encrypted and not interpreted. Alternative source: lawful local backup requested. Coverage limit: credential encrypted files not collected from the device." This is repeatable.

### Key Derivation Concepts

A passcode is rarely used directly as an encryption key. It is combined with device specific material through a derivation process. The result unlocks a keybag or a class key. Rate limiting protects the passcode path.

A longer alphanumeric passcode produces more material than a short numeric one. This affects resistance to guessing. It does not change the examiner's process. The examiner records that a passcode was set, not its value.

A derived key may be refreshed when a passcode changes. Older encrypted data may be rewrapped. A backup made before the change may hold data wrapped with the older key. This explains some decryption failures on restored devices.

### Metadata Visibility

Encryption does not always hide everything. File names, sizes, and structure may be visible in some models. Content may be protected. On iOS, metadata may be available before first unlock while content needs a class key.

An examiner writes two separate findings. "The file exists with this name and size" is supported by metadata. "The file contains this text" requires content access. Keeping them apart prevents overclaiming.

### Acquisition Method by Encryption State

| State | Best method | Expected result |
|---|---|---|
| Locked, never unlocked | Lawful backup if password available | Selected decrypted files |
| Locked, unlocked since boot | File system or backup | More classes readable |
| Unlocked | File system extraction | Broad file set |
| Rebooted during case | Re-document state | Reduced availability |

The table is a guide, not a rule. Each device and tool combination must be validated.

### Scope Note

This note covers encryption concepts for mobile forensics. Apple Data Protection is in [[iOS-Data-Protection]]. Hardware key storage is in [[Secure-Enclave]] and [[Android-Keystore]]. Time and lock state are in [[Mobile-Authentication]]. Use those notes for depth.

### Final Review

Ask four questions of every encrypted case. What model applies? What was the lock state? What keys were available? Which source provided readable content? A report without those answers cannot explain why some artifacts are present and others are not.

### Encrypted Artifact Correlation

Encrypted evidence can still be correlated. A file name in metadata may match a file name in a backup. A partition size may match a reported device layout. A backup date may align with a cloud record. These are structural comparisons. They do not require reading content.

A hash match between two decrypted copies is strong. A hash of two ciphertext copies of the same plaintext will differ if different keys or nonces were used. An examiner must not expect ciphertext hashes to match.

### Anti-Forensic Considerations

Encryption is a normal device feature. It is not evidence of concealment by itself. A missing readable file may reflect lock state. A gap in a timeline may reflect a class that was unavailable. The examiner lists these explanations before suggesting deliberate action.

### Closing Reflection

Encryption is a boundary, not an obstacle to argue with. A careful examiner works inside it using lawful access and supported interfaces. The report states where the boundary was and what was collected on each side of it.

### Practical Verification Steps

When an encrypted image is received, verify the following in order. Confirm the image hash. Confirm the partition layout from the image. Identify readable regions. Identify encrypted regions. Record which tool made that determination and its version. Do not attempt decryption without lawful keys.

When a decrypted file set is received, confirm the source. A backup and a file system extraction have different implications. A backup reflects backup time. A file system extraction reflects collection time. Both may contain the same bytes with different context.

### Reporting an Encrypted Finding

A careful statement reads as follows. "The acquired image contains a user data region whose bytes are not interpretable. This is consistent with device encryption. No user content was recovered from this region. A lawful local backup was collected as an alternative source." The statement is short and complete.

### Validation Exercise

Create a synthetic file set with a labelled encrypted region. Run the identification tool. Confirm that it reports the encrypted region correctly. Record false positives. This exercise validates the tool before casework.

### Final Review Questions

Which encryption model applies? What was the lock state? Which keys were available? Which source provided readable content? A report without those answers cannot explain the evidence gap.

### Closing Reflection

Encryption is a boundary. Work inside it with lawful access and supported interfaces. State where the boundary was and what was collected on each side.

### Additional Practice Note

A student may believe that a decrypted file is the original. It is a view produced through keys available at collection time. It may be identical to the stored plaintext. It may also be reconstructed through a service. Name the source.

## Case Study: A Reboot During Examination

A synthetic device is collected in an unlocked state. A file system extraction reads a messaging database successfully. The device then reboots unexpectedly. A second attempt returns a directory listing but no readable database.

The observations are the state before the reboot, the successful first extraction, the reboot event with its time, and the failed second attempt. The interpretation is that the first extraction used keys resident in memory. The reboot removed those keys. The assumption that the database was deleted is not supported.

Alternative explanations include a tool failure and a changed path. The examiner checks the tool log and confirms that the path still exists. The encryption explanation is supported by the OS version and the documented protection model.

The report records four events with times. It states that the second result reflects a Before First Unlock state. A reader can see why two collections of the same device returned different files.

This case shows why state is evidence. A change in state can explain a change in results without any action by a person.

### Review Questions

How does full disk encryption differ from file-based encryption? Why does a reboot change availability? What does a physical copy of encrypted storage contain? Why is a backup password different from a device passcode? Why does cloud encryption limit a provider export? Answering these questions confirms the encryption model.

A student who can answer them will explain an evidence gap with a key state rather than with a guess. That is the practical outcome of this note.

### Final Note on Evidence Handling

An encrypted image and a decrypted file set are different evidence. Store them separately. Hash each. A decrypted set is derived through a process that used keys. The process belongs in the record beside the files.

### Final Note on Tool Validation

An encryption detection tool must be validated on a known image. A false positive can turn an ordinary file into an alleged ciphertext artifact. A false negative can hide a protection boundary. Record the validation result with the tool version.

### Closing Note on Skill

A student should be able to explain why a locked phone yields different files at different times. The answer is not that the phone changed its data. The answer is that key availability changed. Once that idea is clear, most mobile acquisition behavior becomes predictable.

### Final Note on Reporting

A statement that data was encrypted is a finding. A statement about what the encrypted data contained is not. Keep the two apart. A reader needs to know where the evidence stops.

### Final Note on Evidence Sources

A decrypted file came from a process that used keys. Name that process in the report. A backup, a file system extraction, and a cloud export use different paths. The content may match. The provenance does not.

### Final Note

Record the key state. It explains the evidence.

### Final Reminder

State the model and the key availability in the same paragraph as the finding.

## Summary

Encryption protects mobile data by default. Full disk, file-based, and per-file models create different access rules. An examiner works through interfaces that can use keys, records lock state, and reports ciphertext as a limit rather than a gap to work around.

## References

- [Apple Platform Security](https://support.apple.com/guide/security/welcome/web) — Apple. August 2026 edition. Accessed 2026-11-27.
- [Apple Platform Security: Data Protection](https://support.apple.com/guide/security/data-protection-overview/web) — Apple. August 2026 edition. Accessed 2026-11-27.
- [Android Open Source Project](https://source.android.com/) — Google. Accessed 2026-11-27.
- [NIST SP 800-101 Rev. 1, Guidelines on Mobile Device Forensics](https://csrc.nist.gov/pubs/sp/800/101/r1/final) — NIST. May 2014. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [SQLite documentation](https://www.sqlite.org/docs.html) — SQLite Consortium. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
