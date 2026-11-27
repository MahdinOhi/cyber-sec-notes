---
title: Android Device Encryption
aliases:
  - Android FDE and FBE
  - Android Data Encryption
tags:
  - digital-forensics
  - mobile-forensics
  - android
  - encryption
type: architecture
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Android and iOS Depth
difficulty: advanced
---

# Android Device Encryption

> [!info]+ Key idea
>
> Android protects user data at rest with full disk encryption on older devices and file-based encryption on newer ones. The scheme and the lock state decide whether acquired bytes are readable. For an examiner, encryption is the main technical limit on mobile acquisition.

> [!warning]+ Evidence integrity rule
>
> Preserve the original device or image. Analyze a verified working copy. Record the device identifier, acquisition method, tool name and version, timezones, and every transfer. A matching hash supports integrity. It does not prove authenticity or correct collection.

---

## 1. Fundamentals: Why Android Encrypts Data

A phone contains sensitive information. If the device is lost or stolen, the data should not be readable by whoever holds it. Android answers this with encryption at rest. Encryption transforms data into unreadable bytes unless a key is available. The key is derived from the device passcode and protected by hardware. Without the passcode, raw storage is not useful.

Android has used two main schemes. Full disk encryption (FDE) protects the whole user data partition with one key. File-based encryption (FBE) protects individual files with different keys. FBE supports direct boot, where the device can start limited functions before the user enters a passcode. It also supports separate protection for credential-encrypted and device-encrypted data.

For an examiner, the scheme matters at every step. A physical image of an FDE device yields one encrypted region. A physical image of an FBE device yields files with different encryption states. A logical acquisition through the operating system may return clear files because the system unlocks them. The method and the lock state decide what is seen.

Encryption is usually the single most important fact to establish at the start of a mobile examination. It decides whether a physical image will contain readable files or only random-looking blocks. It also explains why a logical acquisition may produce useful artifacts when a physical image does not. Record the scheme and the lock state before choosing an acquisition method. A wrong assumption at this stage wastes time later and can lead to a misleading report.

The passcode is not a key that an examiner can derive from the encrypted bytes. It is an input to a hardware-protected derivation process. This is why an image alone cannot be unlocked offline. Keep the fact as a technical limit rather than a challenge. State what was readable and what was not.

### 1.1 Core terminology

| Term | Meaning |
|---|---|
| FDE | Full Disk Encryption, one key for the whole data partition |
| FBE | File-Based Encryption, separate keys for files or directories |
| CE | Credential Encrypted, requiring the user passcode |
| DE | Device Encrypted, available without user credentials |
| Direct boot | A state where limited apps run before unlock |
| Key derivation | Computing a key from a passcode and stored parameters |
| TEE | Trusted Execution Environment, isolated secure hardware |
| Keymaster | The hardware abstraction that manages cryptographic keys |
| Metadata encryption | Encryption of file names and metadata |
| Block | The unit of data encrypted by the storage layer |

### 1.2 A simple example

Consider a device with FDE. The user enters a passcode at boot. The system derives a key and unlocks the data partition. Applications then read files normally. If an examiner images the storage while the device is off, the image contains encrypted blocks. Without the passcode, the blocks cannot be interpreted. A logical acquisition while the device is unlocked returns clear files because the operating system decrypts them. The two acquisitions describe the same device but answer different questions.

Consider a device with FBE. Some files are credential encrypted and unavailable until unlock. Others are device encrypted and available during direct boot. An examiner may see a partial view before unlock. After unlock, more files become visible. The two views differ because of key availability, not because files were added.

### 1.3 Why the scheme changed

FDE required the passcode before the device could load user data. This delayed alarms and basic functions after a reboot. FBE was introduced to allow direct boot and stronger separation. It also changed acquisition. An examiner can sometimes collect device-encrypted data from a device that has not been unlocked. Credential-encrypted data still requires the passcode. Understanding the distinction prevents a false conclusion that a device has no data.

### 1.4 Encryption and the boot chain

Encryption keys are protected by hardware. The boot chain verifies the operating system before releasing keys. A locked bootloader with verified boot supports a claim that the trusted system handled key derivation. An unlocked bootloader changes the trust model. An examiner should record the boot state beside the encryption state. The two facts together explain what protections were active. A device with an unlocked bootloader may still encrypt data, but the trust in the code handling the passcode is different. State both facts rather than inferring one from the other.

---

## 2. Technical Internals: How Encryption Works

### 2.1 Full disk encryption

Under FDE the data partition is encrypted as a block device. The system uses a master key and encrypts each sector. The master key is stored in an encrypted form that requires the passcode. At boot the user enters the passcode and the system derives the key. Until then the partition is unreadable. FDE was the standard on many devices in the mid 2010s.

For an examiner, FDE has a simple consequence. The data partition is either unlocked or not. A live unlocked device can present clear files through the operating system. A dead device yields encrypted blocks. There is no partial view of individual files.

### 2.2 File-based encryption

Under FBE each file or directory is associated with an encryption key. Android uses two classes. Credential encrypted keys require the user passcode. Device encrypted keys are available after boot without user credentials. The system stores keys in key files protected by hardware. Direct boot uses device-encrypted data to run essential functions before unlock.

FBE creates a layered view. An examiner may access device-encrypted paths before unlock. After unlock, credential-encrypted paths appear. The presence of both classes means that a "no data" finding from a locked device is not reliable.

### 2.3 Key derivation and hardware protection

The passcode is not used directly as an encryption key. The system derives a key through a function that mixes the passcode with stored parameters and a hardware-bound secret. This makes offline guessing harder. The derivation often runs inside the Trusted Execution Environment. An examiner cannot extract the hardware secret through ordinary acquisition. This is a design limit, not a tool problem.

### 2.4 Keystore and Keymaster

Keystore is the system service that stores keys. Keymaster is the component that talks to secure hardware. Keys may be generated in hardware and never exported. Applications use them through interfaces. An examiner may find key blobs but not raw keys. See [[Android-Keystore]] and [[Secure-Enclave]] for related detail.

### 2.5 Metadata encryption

Some devices encrypt file names and directory metadata in addition to file content. This limits what an examiner can learn from raw storage. Even the directory structure may be unreadable without keys. An image may show a set of encrypted blocks with no meaningful names. Record this as an observation and state the limitation.

### 2.6 Crypto footer and metadata

FDE devices store encryption metadata in a footer or header region. It records the encryption scheme and parameters. An examiner can sometimes read this metadata from an image even without the key. It supports a claim about which scheme was in use. It does not reveal the passcode.

The diagram below shows the difference between the two schemes.

```mermaid
flowchart TD
  PASS["User passcode"] --> KDF["Key derivation in secure hardware"]
  KDF --> KEYS["Derived keys"]
  KEYS --> FDE["FDE master key"]
  KEYS --> CE["Credential encrypted keys"]
  KEYS --> DE["Device encrypted keys"]
  FDE --> ALL["Whole data partition"]
  CE --> USERFILES["User and app files"]
  DE --> BOOTFILES["Direct boot files"]
  BOOTFILES --> UNLOCK["Available before unlock"]
  USERFILES --> LOCKED["Available after unlock"]
```

The diagram shows that FDE protects everything with one key while FBE separates files by class. The locked and unlocked availability explains why an examiner sees different views at different times.

### 2.7 Determining the scheme

An examiner can determine the scheme from device properties, the build documentation, and encryption metadata in an image. Commands such as `getprop` may report the encryption state on a device where access is permitted. An image may show a crypto footer or FBE key files. Record the source of the determination. Do not infer the scheme from the Android version alone, because vendors vary.

### 2.8 Interaction with acquisition methods

Physical acquisition captures storage bytes. Logical acquisition captures the operating system view. On an encrypted device these differ sharply. A physical image may be unreadable while a logical acquisition returns files. An examiner should choose the method that matches the question and document why. A logical acquisition is not a bypass; it uses the operating system's authorized unlocked state. A host-based backup is another logical route with its own limits. Record which route produced each artifact and never merge the results into one undifferentiated file set.

---

## 3. Forensic Analysis: Encryption as Evidence

### 3.1 Observable evidence

Observable facts include the reported encryption state, the scheme, the boot state, the presence of a crypto footer or key files, and which paths were readable during acquisition. Each is an observation with a source.

- Observation: device properties report file-based encryption and the device is locked.
- Interpretation: credential-encrypted files are not available through the operating system.
- Assumption to avoid: assuming the device has no user data.

### 3.2 Artifact creation and storage

Encryption metadata is created when the device is set up or when the passcode changes. Keys are protected by hardware. Encrypted data is stored in the data partition. An examiner can collect metadata from an image. Keys are generally not collectable. Record what was observed and what was not.

### 3.3 Supported conclusions

From encryption metadata the examiner can support a claim about the scheme in use. From the lock state the examiner can support a claim about which classes were accessible. From a physical image the examiner can support a claim that raw bytes were encrypted. Each claim is about technical state.

### 3.4 Unsupported conclusions and alternatives

An encrypted partition does not prove that data was hidden deliberately. It is a default device feature. An unreadable file does not prove that the file contains evidence. A locked device does not prove that no data exists. List alternatives and state uncertainty.

### 3.5 Reliability and limitations

Encryption state reported by the system is reliable when corroborated by image metadata. A device can be modified, so treat a single property as a claim. Lock state can change between acquisition steps. Record it at each step. The passcode is outside the examination unless explicit lawful authority covers it.

### 3.6 Correlation with other evidence

Correlate encryption state with boot state, build fingerprint, and acquisition method. Correlate file availability with application data findings. Agreement strengthens a finding. Disagreement may reflect a change in lock state or a vendor implementation. Document each source.

### 3.7 Worked example

An examiner images an authorized test device that is locked. The image shows encrypted blocks and FBE metadata. A logical acquisition of the same device performed earlier returned public media files. The examiner reports that the image contained encrypted data and that the logical view contained public files. The examiner does not claim that application data was absent. The report notes that credential-encrypted paths were not available and were outside the acquisition.

### 3.8 Documentation checklist

Record the device serial, Android version, build fingerprint, boot state, encryption scheme, lock state at each step, acquisition method, image hash, and the source of each determination. Note which paths were readable and which were not. Record any error verbatim. Keep the report at the technical level. Add the tool versions used to inspect the image and the exact commands run. This lets another examiner repeat the determination without touching the original evidence.

---

## 4. Practical Implementation: Determining Encryption State

The commands below are for an authorized emulator or test device. Output shown is illustrative. Validation status is `NOT_TESTED`.

### 4.1 Reading encryption properties

```bash
adb shell getprop ro.crypto.state
adb shell getprop ro.crypto.type
adb shell getprop ro.boot.verifiedbootstate
```

The first property reports whether encryption is enabled. The second, where present, reports the type. The third reports the verified boot state. Expected output is short values. Interpretation: these are system reports. Errors: a property may be absent on some builds. Limitations: values vary by vendor. Corroborate with an image.

### 4.2 Inspecting an image for encryption metadata

```bash
mmls android_image.img
fsstat -o 2048 android_image.img
strings -n 8 android_image.img | grep -i -m 20 "crypto\|fbe\|footer"
```

`mmls` lists partitions. `fsstat` reports file system details. The `strings` pipeline looks for readable markers related to encryption. Expected output is partition data and possible marker strings. Interpretation: markers support a claim about the scheme. Errors: encrypted data yields few readable strings. Limitations: `strings` is a clue, not proof. Use documented parsers where available.

### 4.3 A Python check for a crypto footer marker

Objective: search a raw image for a known marker string and report offsets. Dependencies: Python 3.10 or later, standard library.

```python
# NOT_TESTED - illustrative example for an authorized lab
import sys
from pathlib import Path

image = Path(sys.argv[1])
marker = bytes.fromhex(sys.argv[2])
data = image.read_bytes()
positions = []
start = 0
while True:
    pos = data.find(marker, start)
    if pos == -1:
        break
    positions.append(pos)
    start = pos + 1
print(f"found {len(positions)} marker occurrences")
for pos in positions[:20]:
    print(hex(pos))
```

The script reads an image and finds all byte offsets of a supplied marker. Execution: `python3 find_marker.py image.img 64617461`. Expected output is a count and offsets. Interpretation: offsets are observations to correlate with the partition map. Error handling: an empty marker fails clearly. Evidence integrity: the image is read-only input. Limitation: a marker alone does not prove a scheme or a key.

### 4.4 Documenting a negative result

When no encryption metadata is found, write "no encryption marker was observed in the examined regions with the stated tool." Do not write "the device is unencrypted." A marker may be outside the searched range or in an undocumented format. State the method and the searched range. Repeat the check with a second tool when one is available and record the result. Agreement between tools raises confidence but still does not prove the absence of encryption.

---

## 5. Advanced: Encryption Limits and Key Management

### 5.1 Automation of encryption triage

A triage script can capture encryption properties, boot state, and partition metadata for every device. Store each with a hash. Aggregation supports questions about which devices use which scheme. Keep raw captures separate from parsed summaries.

### 5.2 Timeline construction

Encryption metadata may include creation or change times. Place these on a timeline with device setup and passcode changes if records exist. Convert to one timezone and keep originals. A metadata time is a system event, not a user action. State that distinction.

### 5.3 Cross-source correlation

Correlate encryption state with build fingerprint, boot state, and acquisition results. Correlate readable paths with application data findings. Agreement strengthens a finding. Disagreement may reflect vendor behavior. Document each source.

### 5.4 Encrypted evidence and lawful limits

An examiner may not have the passcode. Guessing or bypassing it is outside the authorized scope in this course. Work with the data that authorized methods produce. Record what could not be read. If another lawful channel, such as a provider record, is in scope, treat it as a separate source.

### 5.5 Anti-forensic indicators

An unexpected encryption state, a disabled verified boot, or missing metadata deserves attention. Each has a legitimate explanation. A device may be a development model. Report observations and alternatives.

### 5.6 Large-scale processing

At scale, encryption state determines how much effort each device needs. Store the scheme and lock state in the triage database. Devices with readable views can be processed first. Devices with encrypted views may need a different authorization path. Keep the decision record.

### 5.7 Research considerations

Encryption schemes change with Android releases and hardware. Research examines key derivation, hardware protections, and acquisition limits. Keep current with official documentation. Treat new claims as hypotheses until tested on a controlled device.

### 5.8 Final caution

Encryption is a technical limit. It is not evidence of wrongdoing and not a challenge to bypass. Write findings at the level the available data supports. A reader should be able to see which bytes were read, which were encrypted, and which source produced each statement.

### 5.9 Full disk encryption internals

Under FDE the system creates a master key when the device is first set up. That key encrypts the data partition. The master key itself is stored in an encrypted form protected by the passcode and hardware. When the user enters the passcode, the system derives a key and decrypts the master key. Only then can the data partition be mounted. An examiner who obtains an image without this process sees blocks that appear random. The encryption metadata describes the algorithm and parameters but does not contain the master key.

### 5.10 File-based encryption classes

FBE separates data into classes. Credential encrypted data requires the user passcode. Device encrypted data is available after boot without the passcode. This separation lets the device run essential services before unlock. It also means an examiner may see a partial file tree on a locked device. The visible files are not a complete picture. Record which classes were accessible and note that other classes may exist but be unreadable.

### 5.11 Direct boot and its artifacts

Direct boot allows selected applications to run before unlock. These applications use device-encrypted storage. They may create logs and small databases in that area. An examiner can sometimes collect these artifacts from a device that has not been unlocked. The artifacts show that a service ran. They do not show that the user interacted with it. State this limit clearly.

### 5.12 Hardware binding and its effect

Keys derived with hardware binding cannot be reproduced on another device. This means an examiner cannot move an encrypted image to a workstation and unlock it with the passcode alone. The secure hardware must participate. This is a deliberate security property. It also means that an acquisition method which captures raw bytes does not capture the ability to decrypt them. Report the limitation as a property of the system.

### 5.13 A case-style scenario

An authorized examination receives a powered-off test device and a logical collection performed while the device was unlocked. The physical image shows encrypted blocks and FBE metadata. The logical collection contains public media and application files for packages in scope. The examiner reports both sources separately. The report states that the physical image was encrypted and that the logical view contained clear files. It does not claim that the logical view was complete. It notes that the passcode was not used and that credential-encrypted paths were available only during the earlier unlocked collection.

### 5.14 Final integrity reminder

Encryption findings must be tied to the state at acquisition. Record the lock state, the scheme, the boot state, and the method. Hash all captures. Keep the original device or image untouched. Write findings that separate observation from interpretation.

### 5.15 Determining the scheme from an image

When device properties are unavailable, an examiner can look at the image itself. FDE devices often show a small metadata region at the end or beginning of the user data partition. FBE devices may show separate key directories and no single crypto footer. The partition size and file system type can also be clues. Each clue is weak on its own. Combine several and record the tool used for each. If the evidence is ambiguous, state that the scheme could not be determined rather than guessing. A wrong scheme in the report will mislead every later reader.

### 5.16 Why a hash match does not unlock data

An examiner may hash an encrypted image and compare it with a reference. A match supports integrity of the copy. It does not provide the key. Encryption and integrity are separate properties. A matching hash tells a reviewer that the bits are unchanged. It says nothing about whether the bits are readable. Keep these two ideas apart in the report. This is a common source of confusion for readers who see a hash and assume the data is accessible.

### 5.17 Cloud and service evidence

Some data protected on the device exists in cloud services. A provider record obtained through lawful process is a separate evidence source. It does not come from the encrypted partition. An examiner should keep the two channels distinct and describe each with its own collection record. A cloud record may fill a gap left by encryption, but it must not be described as device evidence. State the source of every artifact.

### 5.18 Changes to encryption state

Encryption state can change during the life of a device. A user may set a passcode after a period without one. An update may migrate a device from FDE to FBE. A factory reset creates new keys. An examiner who sees an encryption state at acquisition should not assume it was the same earlier. Look for setup records or update records where in scope. If none exist, state that the history is unknown.

### 5.14a Encryption metadata as a version clue

Encryption metadata can help identify the Android generation of a device. FDE metadata suggests an older setup or a device upgraded from an older release. FBE metadata suggests a newer setup. The clue is soft because vendors update devices differently. An examiner should combine it with the build fingerprint and installed package metadata. A report should say "the metadata was consistent with FBE" rather than "the device ran a specific Android version." This wording keeps the claim within the evidence.

### 5.14b Working with a locked device

A locked device presents a narrow view. The examiner can record the lock state, the reported encryption state, and any public artifacts that the operating system exposes. The examiner should not attempt to infer passcode content or repeatedly guess it. Repeated attempts may trigger device protections and change state. If access requires the passcode, the correct path is to seek explicit authorization or another lawful source. Document the decision and the time.

### 5.19 Reporting the limit clearly

A good encryption finding says what was attempted, what was observed, and what could not be read. It names the scheme and the source of that determination. It lists the paths or partitions that were inaccessible. It avoids claiming that data was absent. It also avoids claiming that encryption proves wrongdoing. This clarity lets a reviewer understand the boundary of the examination and decide whether another lawful source is needed.

> [!note]+ Key limitation
>
> Do not attempt to bypass a passcode or extract hardware-bound keys. Work only on authorized devices and images. All examples here assume an emulator or a test device you control.

---

## References

- [File-Based Encryption](https://source.android.com/docs/security/encryption/file-based) — Android Open Source Project. Accessed 2026-11-27.
- [Full Disk Encryption](https://source.android.com/docs/security/encryption/full-disk) — Android Open Source Project. Accessed 2026-11-27.
- [Android Keystore System](https://developer.android.com/privacy-and-security/keystore) — Android Developers. Accessed 2026-11-27.
- [Android Verified Boot](https://source.android.com/docs/security/verifiedboot) — Android Open Source Project. Accessed 2026-11-27.
- [Android Direct Boot](https://developer.android.com/training/articles/direct-boot) — Android Developers. Accessed 2026-11-27.
- [NIST SP 800-101 Rev. 1, Guidelines on Mobile Device Forensics](https://csrc.nist.gov/pubs/sp/800/101/r1/final) — NIST. May 2014. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [SWGDE Digital Evidence Guidance](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
