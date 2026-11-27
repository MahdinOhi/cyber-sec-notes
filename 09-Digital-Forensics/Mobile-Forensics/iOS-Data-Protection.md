---
title: iOS Data Protection
aliases:
  - iOS Data Protection Classes
  - iOS File Encryption
tags:
  - digital-forensics
  - mobile-forensics
  - ios
  - encryption
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Module 09
difficulty: advanced
---

# iOS Data Protection

> [!info]+ Key idea
>
> iOS encrypts each file with its own key and wraps that key with a class key whose availability depends on the device lock state. This design means an examiner may see a file's name and metadata while being unable to read its contents, and a reboot can permanently change what is accessible.

Data Protection is Apple's per-file encryption framework. It is one of the main reasons iOS acquisition is difficult. Every file in user data is encrypted with a key unique to that file. That key is wrapped by a class key. The class key is held in a keybag and is unlocked only when the required conditions are met. Those conditions depend on the passcode, the hardware, and whether the device has been unlocked since boot.

This note explains the key hierarchy, the protection classes, and the forensic consequences of lock state. The secure processor is covered in [[Secure-Enclave]], keychain behavior in `09-Digital-Forensics/Mobile-Forensics/iOS-Keychain.md`, and the broader topic in [[Encryption-Mobile]].

## Fundamentals

### Definition and Purpose

Data Protection protects user files at rest. Its purpose is to limit access when a device is lost or stolen. A file that requires the passcode cannot be read by a tool that only has the storage bytes. A file that is available after first unlock can be read while the device is running, even if the screen is locked.

The framework is not the same as whole-disk encryption. Whole-disk encryption uses one key for the entire volume. Per-file encryption uses many keys, each tied to a protection class. This allows different files to have different availability rules.

### Why This Topic Is Central

Many forensic questions reduce to a single problem: can the examiner read the file? Data Protection answers that question. It explains why two collection methods on the same device return different sets of files. It explains why a backup may contain a message that a file system extraction does not. It explains why a device that is powered off and then powered on yields fewer artifacts than before.

The examiner who understands Data Protection can predict these differences and document them. The examiner who does not may report a missing artifact as evidence that an action never happened. That is an error with serious consequences. "Not collected" and "did not exist" are not the same statement.

### Key Terms

- Per-file key is a unique key generated for each file.
- Class key is a key shared by files in the same protection class.
- Keybag is a structure that holds wrapped class keys.
- Passcode is the user's lock code. It participates in key derivation.
- Protection class is the rule that decides when a class key is available.
- Secure Enclave is the coprocessor that handles passcode and key operations.
- Wrapped key is a key encrypted under another key.
- BFU means Before First Unlock, the state after boot but before the first successful unlock.
- AFU means After First Unlock, the state after at least one unlock since boot.

### Historical Development

Early iOS devices used simpler encryption. Later generations introduced hardware keys and per-file encryption. The addition of the Secure Enclave moved passcode handling and rate limiting into dedicated hardware. Recent devices also support additional protections for iCloud data.

The NIST mobile forensics guide, SP 800-101 Revision 1, was published in May 2014. It describes encryption as a general acquisition barrier. It does not detail modern per-file class behavior. Use it for process and use current Apple documentation for the technical rules.

Recent versions added further controls around iCloud and keychain recovery. These controls do not change the local file encryption model, but they change which records can be recovered from a cloud account. An examiner must treat the local device and the cloud account as distinct evidence sources with different rules.

### Common Misconceptions

A new examiner may think that entering the passcode decrypts the whole device. It does not. The passcode helps unlock keybags. Those keybags release class keys. Class keys unwrap per-file keys. Each file remains individually encrypted.

Another misconception is that a locked screen means the same thing as a rebooted device. A device that has been unlocked once since boot has keys in memory. A device that rebooted moments ago does not. Both may show the same locked screen. Their forensic accessibility is very different.

## Technical Internals

### The Key Hierarchy

The following diagram shows how keys connect from hardware to a file.

```mermaid
flowchart TD
  UID["Device hardware key"] --> SE["Secure Enclave"]
  PASS["User passcode"] --> KDF["Key derivation"]
  KDF --> SE
  SE --> KB["System keybag"]
  KB --> CK["Class keys"]
  CK --> PF["Per-file wrapped key"]
  PF --> FILE["Encrypted file"]
  META["File metadata and class"] --> FILE
```

The diagram reads from top to bottom. A hardware key is fused into the device. The passcode is combined with it through key derivation inside the Secure Enclave. The result unlocks the system keybag. The keybag holds class keys. A class key unwraps the per-file key recorded in the file's metadata. The per-file key decrypts the file. The file metadata stores which class applies, but the metadata alone does not reveal the content.

This hierarchy explains several forensic facts. Encrypted storage copied from the chip is useless without the keybag and class keys. A backup created while the device was unlocked can contain decrypted content because the backup process used the available keys. A device that reboots can lose the class keys that were in memory, making previously readable files unreadable.

### Protection Classes

Apple documents several data protection classes. The exact names have changed over time. The behavior can be summarized as follows.

| Class behavior | Availability | Typical content |
|---|---|---|
| Complete Protection | Only after unlock, locked again when device locks | Sensitive mail and credential data |
| Protected Unless Open | Available after first unlock for files already open | Files being transferred or synced |
| Protected After First Unlock | Available after first unlock until reboot | Most user application data |
| No Protection | Available at all times | Limited system data |

The class assignment is chosen by the application or system service when a file is created. A developer selects a class through an API. The class is stored in file metadata. Changing a class later requires rewriting the file or its metadata.

The forensic consequence is a direct mapping from lock state to readable files. A BFU device can expose only No Protection data and structural metadata. An AFU device can expose Protected After First Unlock data. An unlocked device can expose Complete Protection data.

### How a File Is Created Under Data Protection

When an application writes a new file, the system generates a per-file key. The file content is encrypted with that key. The key is wrapped with a class key chosen by the application. The wrapped key and the class identifier are stored in the file's metadata. The file is then written to APFS.

When another process opens the file, the system reads the metadata. If the required class key is available, the system unwraps the per-file key and decrypts content as it is read. If the class key is not available, the open fails. The application receives an error. It does not receive ciphertext.

This flow explains why a parser cannot simply decrypt a copied file with a single password. It needs the class key, which needs the keybag, which needs the passcode and hardware. It also explains why an acquisition performed through the operating system can succeed where a raw copy fails. The operating system performs the unwrapping at read time.

### The System Keybag

The system keybag holds the wrapped class keys. It is stored in a protected area of storage. To unlock it, the device derives a key from the passcode and the hardware identifier. The Secure Enclave enforces rate limits on passcode attempts.

Keybags also exist for backups and for cloud sync. A backup keybag may hold keys wrapped by a backup password. An iCloud keybag may hold keys synced through the user's account. Each keybag is a separate structure with its own protection rules. An examiner who collects a local backup must record whether it was encrypted and which keybag is present.

### What File Metadata Reveals

A file's metadata can be available before its contents. Metadata includes the file name, size, timestamps, protection class, and possibly the wrapped per-file key. An examiner may be able to list files on a BFU device without reading them.

This distinction is important for reporting. "The file exists" is a different finding from "the file contains a photograph." The first may be supported by metadata. The second requires the key. Conflating them is a common error.

### Relationship to the Keychain

The keychain stores small secrets such as passwords, tokens, and certificates. Keychain items have their own protection classes, similar in concept to file classes. A keychain item may be synchronized through iCloud Keychain or remain local.

An unencrypted backup may contain some keychain items in a form that a tool can read. An encrypted backup protects more of them. A file system extraction from an unlocked device may expose the keychain database, but individual items still require their own keys. Details belong to `09-Digital-Forensics/Mobile-Forensics/iOS-Keychain.md`.

### Passcode and Rate Limiting

The passcode is not stored as a plain value. It is combined with device-specific hardware material to derive keys. The Secure Enclave performs this operation and enforces limits on repeated attempts. Those limits slow down guessing and are a key part of the device's protection.

For forensics, rate limiting means that repeated passcode attempts are not a practical acquisition method. It also means that a device may enter a disabled state after too many failed attempts. An examiner must avoid actions that cause lockout. A locked device in a locked condition may still be acquired through a backup if a lawful password is available.

A longer alphanumeric passcode produces a stronger key than a short numeric one. This affects the security of data at rest but does not change the examiner's process. The examiner records whether a passcode was set, not its value, unless lawful access provides it.

### File Protection and Application Behavior

Application developers choose a protection class for each file. A sensitive token may be written with Complete Protection. A large media cache may be written with Protected After First Unlock so that background tasks can continue while the screen is locked. A developer who chooses a weak class increases exposure. A developer who chooses a strong class may break background sync.

From the examiner's point of view, class choice creates a pattern. Files belonging to one application may show mixed classes. This is normal. It does not indicate tampering. The examiner records the class distribution when available and uses it to explain why some files were readable and others were not.

Some applications store content in a database rather than in separate files. The database file has one protection class for the whole file. All rows inside it are protected equally. A backup or file system extraction either reads the database or does not. This is why a single unreadable database can remove an entire messaging history from an acquisition.

### Backup Implications

When iOS creates a backup, the backup process reads files through the operating system. If the device is unlocked, the process can decrypt protected files and write them into the backup. The backup then carries its own encryption rules.

A local backup may be unencrypted or encrypted with a user password. An encrypted backup protects keychain records and some other data that an unencrypted backup leaves readable. An iCloud backup is encrypted in transit and at rest with keys controlled by the service and the user's account.

The examiner records the backup type, whether encryption was enabled, and whether a password was available. A backup is not a raw copy of storage. It is a decrypted, filtered view created at a specific time.

## Forensic Analysis

### Observable Evidence

Data Protection evidence is mostly indirect. An examiner observes which files were collected, which were listed but unreadable, and which were absent. The pattern of availability can indicate the lock state at collection time.

Observable items include file names, sizes, timestamps, protection class values when exposed, keybag presence, and backup encryption status. Each is a separate observation. None proves a user action by itself.

A tool may report an artifact as empty because it could not read the underlying file. This is different from a database with zero rows. The examiner checks the source path and the collection method before accepting an empty result. When the file was unreadable, the report says so. When the file was readable and empty, the report says that instead. The two findings have different meanings.

### Lock State and Collection

The examiner records three facts about state.

1. Was the screen locked at collection?
2. Had the device been unlocked since it last powered on?
3. Was the device powered on throughout storage?

A device that is locked but AFU can yield more data than one that is unlocked in name only after a reboot. A device that reboots while in storage moves from AFU to BFU. Any action that might cause a reboot must be documented.

### Supported and Unsupported Conclusions

A file listed with Complete Protection but unreadable on a BFU device supports the conclusion that the file existed and was protected. It does not support a conclusion about its content. A file readable from a local backup supports the conclusion that the backup process could read it. It does not prove that the file was readable at every moment on the device.

Alternative explanations include restore from backup, iCloud sync, and a change of protection class by an application update. The examiner states these when they cannot be excluded.

### Reliability and Correlation

Structural records such as a keybag or a protection class value are more reliable than the content of a user file. A keybag is created by the operating system. A display name inside a file is user-controlled.

Correlation with a backup can increase confidence. A file present in both a device extraction and a backup with matching hash supports the conclusion that both sources hold the same bytes. A file present only in the backup may have been deleted from the device or excluded from the extraction.

## Practical Implementation

### Lab Environment

Use a synthetic backup folder and a synthetic metadata export. The examples below do not contact a device and do not handle real keys.

### Example: Mapping Protection Class Values

```python
import json
from pathlib import Path

source = Path.home() / "mobile-lab" / "data-protection" / "classes.json"
records = json.loads(source.read_text(encoding="utf-8"))

for item in records:
    path = item.get("path", "unknown")
    label = item.get("class_label", "unknown class")
    print(f"{path}: {label}")
```

Purpose: the script prints a synthetic class label for each record. Dependencies are the Python standard library. Installation: none. Expected output is one line per record with a path and a label. The input file must contain the labels as text. The code deliberately does not map numeric class values, because those values are an implementation detail that has changed between iOS versions. Interpretation: a class label describes an access rule, not the sensitivity or content of the file. Errors: a missing label prints `unknown class` rather than causing a failure. Limitations: the labels are supplied by the training data and must be validated against current Apple documentation before use in casework.

Validation status: NOT_TESTED.

### Example: Comparing Device and Backup File Lists

```python
from pathlib import Path

base = Path.home() / "mobile-lab" / "data-protection"
device = {line.strip() for line in (base / "device-files.txt").read_text(encoding="utf-8").splitlines()}
backup = {line.strip() for line in (base / "backup-files.txt").read_text(encoding="utf-8").splitlines()}

(base / "derived").mkdir(exist_ok=True)
(base / "derived" / "only-device.txt").write_text("\n".join(sorted(device - backup)) + "\n", encoding="utf-8")
(base / "derived" / "only-backup.txt").write_text("\n".join(sorted(backup - device)) + "\n", encoding="utf-8")

print("Device only:", len(device - backup))
print("Backup only:", len(backup - device))
```

Objective: the script compares two synthetic file lists. Expected output is two counts and two derived files. Interpretation: a file present only in the backup may have been excluded from the device extraction or removed from the device. A file present only on the device may have been excluded from the backup by rule. Neither case proves deletion by a user. Error handling: missing files raise `FileNotFoundError`. Limitations: the comparison uses paths, not hashes, so renamed files are not matched.

Validation status: NOT_TESTED.

### A Worked Interpretation

Consider a synthetic case. An examiner receives an iOS device in a locked state. A system query reports that the device booted two hours ago and has not been unlocked since. A file listing shows a messaging database with a known name. An attempt to copy the file fails.

The observations are these. The device is locked. It is in BFU. The file name is visible. The file content is not accessible. A correct report states that a file with that name exists and that its content could not be collected because the protection class required keys unavailable in BFU. The report does not state that the device contains no messages.

A later lawful unlock allows a backup. The backup contains the messaging database with readable rows. The second report states that the backup contained those rows and records the backup type and time. It does not claim that the messages were sent at the row timestamps without further support.

### Interaction with Acquisition Methods

Different acquisition methods interact differently with Data Protection.

- A logical acquisition through a backup reads files that the backup process can decrypt.
- A file system extraction from an unlocked device reads files whose class keys are available.
- A physical copy of storage reads ciphertext and cannot interpret files.
- A cloud export reads records stored by the service, independent of the device key hierarchy.

Each method produces a different view. The examiner never merges them into a single unqualified statement. The method is written next to every finding.

## Advanced Topics and Limitations

### Reboot Risk

A reboot moves an AFU device to BFU. Class keys held in memory are lost. An examiner may then be unable to collect files that were readable earlier. For this reason, an examiner documents the state before any action and avoids actions that could restart the device. If a reboot occurs, the event and its consequences are recorded.

### Encrypted Backups

An encrypted backup uses a password to wrap backup keys. Without the lawful password, a tool may list files but not decrypt protected content. The examiner does not attempt to guess or bypass the password. The correct action is to document the limit and request lawful access.

### Advanced Data Protection for iCloud

Apple offers an optional setting called Advanced Data Protection for iCloud. It extends end-to-end encryption to more categories of iCloud data. When enabled, some records that were previously available to the service provider become accessible only on the user's trusted devices. This has a direct forensic consequence. A provider export may contain fewer records for an account with the setting enabled.

The examiner does not assume that cloud records are available. The report states whether cloud evidence was requested, what was received, and what categories were absent. An absent category may reflect encryption, account settings, retention, or legal scope. These alternatives are documented rather than resolved by assumption.

### Keybag Variants

Several keybags can exist for one device. The system keybag holds class keys used for files. A backup keybag holds keys wrapped by a backup password. An iCloud keybag holds keys synced through the account. A managed keybag may exist on a supervised device.

Each keybag has its own protection and its own failure mode. A device extraction may unlock the system keybag while leaving a backup keybag locked. A backup may have its own password that is independent of the device passcode. An examiner who has lawful access to one does not automatically have access to the others.

### Cross-Source Correlation

Correlating a device extraction with a backup and a cloud export can reveal which artifacts survived. A message present in the cloud but absent on the device may have been deleted locally. A photograph present in the backup but absent on the device may have been removed after the backup. Each pattern has alternatives, including retention policy and sync conflict.

### Validation and Reporting

A laboratory exercise should verify the relationship between lock state and available files. Use a synthetic device profile. Collect a file list before unlock, after unlock, and after a documented reboot. Compare the three lists. The exercise demonstrates that the same device can yield different views at different times.

The report must record the state for each collection. A useful format is a short table with columns for collection identifier, time, timezone, lock state, time since boot, method, and number of files read. This table is analytical output. It belongs with the derived records, not with the original evidence.

### Limits to State

- The lock state and time since boot determined which classes were readable.
- Raw storage is encrypted and cannot be interpreted without keys.
- File metadata may be visible while content is not.
- A backup is a filtered, decrypted view and is not a raw image.
- An encrypted backup requires a lawful password for full parsing.
- The examples are synthetic and were not executed for this note.

### Review Checklist

A Data Protection section in a report should answer four questions. What was the lock state at collection? Had the device unlocked since boot? Which classes were readable? Which method made them readable? If any answer is missing, the section is incomplete.

The examiner also states what was not collected. A file that could not be read is different from a file that did not exist. The distinction is small in wording and large in meaning. Reread the report with that distinction in mind before release.

### One More Distinction

A file may be visible in a listing and still be unreadable. Visibility comes from metadata. Readability comes from the class key. The report should use two separate lines for those two observations. A reader who sees one line cannot tell which fact was established.

### Practice Reminder

Never reboot evidence to change its state. A reboot moves an After First Unlock device to Before First Unlock. The action cannot be undone. Record the state at the start and at the end of every session. If a reboot happens unexpectedly, document it and describe which files became unavailable.

## Summary

iOS Data Protection ties each file to a class key whose availability depends on the passcode and lock state. The key hierarchy runs from hardware through the Secure Enclave and keybag to a per-file key. An examiner records lock state, distinguishes metadata from content, and treats backups as separate sources. Encryption and reboot risk are limits to report, not obstacles to work around.

The practical rule is to write down what was readable, when it was readable, and which method made it readable. A statement that omits those three facts is incomplete. This rule protects the examiner from overclaiming and gives a second examiner enough detail to repeat the work.

## References

- [Apple Platform Security: Data Protection](https://support.apple.com/guide/security/data-protection-overview/web) — Apple. August 2026 edition. Accessed 2026-11-27.
- [Apple Platform Security](https://support.apple.com/guide/security/welcome/web) — Apple. August 2026 edition. Accessed 2026-11-27.
- [NIST SP 800-101 Rev. 1, Guidelines on Mobile Device Forensics](https://csrc.nist.gov/pubs/sp/800/101/r1/final) — NIST. May 2014. Accessed 2026-11-27.
- [iLEAPP: iOS Logs, Events, And Plist Parser](https://github.com/abrignoni/iLEAPP) — Abrignoni and contributors. Accessed 2026-11-27.
- [SQLite documentation](https://www.sqlite.org/docs.html) — SQLite Consortium. Accessed 2026-11-27.
- [Apple Developer documentation](https://developer.apple.com/documentation/) — Apple. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
