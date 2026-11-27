---
title: LUKS
aliases:
  - Linux Unified Key Setup
  - LUKS Encrypted Volume
tags:
  - digital-forensics
  - disk-forensics
  - encryption
type: tool
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Encryption and Limitations
difficulty: intermediate
---

# LUKS

> [!info]+ Key idea
>
> LUKS is the standard Linux disk encryption format. Its readable header records the cipher, key derivation settings, and key slots, so an examiner can identify it and test a known passphrase without guessing the format.

LUKS, the Linux Unified Key Setup, is the common format for encrypted volumes on Linux. It stores a header in plaintext at the start of the encrypted device. The header describes the encryption and holds several wrapped copies of the master key. This structure makes LUKS relatively straightforward to identify and, with a passphrase, to decrypt.

This note explains the LUKS format, its key slots, and the forensic workflow around it. It covers LUKS1 and LUKS2, header handling, and passphrase testing. The practical section gives read-only commands on lab images. The advanced section covers detached headers, plain dm-crypt, memory keys, and reporting.

## 1. Fundamentals: The LUKS Format

### 1.1 Definition and purpose

LUKS is a specification for storing encryption metadata on a block device. It is implemented by the cryptsetup tool and the dm-crypt kernel subsystem. It provides a standard on-disk header so that different tools can read the same encrypted volume. The purpose is to make Linux disk encryption interoperable and manageable.

For forensics, the readable header is important. An examiner can identify the cipher, the key derivation function, and the number of key slots without a passphrase. The data remains encrypted until a slot is unlocked.

### 1.2 LUKS1 and LUKS2

Two major versions exist. LUKS1 uses a fixed binary header and traditionally supports eight key slots. LUKS2 uses a JSON based metadata area, supports more slots, and can use modern key derivation functions such as Argon2. An examiner identifies the version from the header. Tool support for both versions is common but should be verified.

### 1.3 The header

The header begins with a magic value that identifies LUKS. It records the version, cipher name, cipher mode, hash function, key derivation parameters, and a salt. It also stores the wrapped master keys for each active slot. The header is not encrypted because the system needs it before decryption. An examiner can parse it without a key.

```mermaid
flowchart TD
  A["LUKS device"] --> B["Plaintext header"]
  A --> C["Encrypted data area"]
  B --> D["Magic and version"]
  B --> E["Cipher parameters"]
  B --> F["Key slots with wrapped keys"]
  F --> G["Passphrase unlocks a slot"]
  G --> H["Master key decrypts data"]
```

The diagram shows the relationship. The header holds configuration and wrapped keys. A passphrase unlocks a slot. The master key then decrypts the data. An examiner should not confuse a slot's wrapped key with the master key.

### 1.4 Key slots

A key slot stores a wrapped copy of the master key. A passphrase or key file is processed with the recorded derivation function to produce a key that unlocks one slot. Several slots may be active, allowing multiple passphrases. An inactive slot is filled with a marker. The number of active slots is configuration, not proof of how many people knew a passphrase.

> [!note]+ Observation and interpretation
>
> Finding eight active slots supports the statement that eight keys were configured. It does not prove that eight people used the volume or that any slot was used recently.

### 1.5 A brief history of LUKS

LUKS1 was created to standardise Linux disk encryption. Before it, tools used incompatible formats. LUKS2 appeared later with a JSON metadata area, stronger derivation functions, and more slots. The history explains why an examiner may encounter both versions. The header identifies the version. A tool that supports only one version may misread the other. Recording the version avoids a wrong conclusion about the format.

### 1.6 Why the header matters in forensics

A readable header is unusual in encryption. Most formats hide as much as possible. LUKS exposes its configuration to make the system manageable. The examiner benefits because identification is quick and reliable. The header also records the derivation parameters. Those values explain how much work a passphrase test would require. They do not reveal the passphrase itself.

### 1.7 LUKS and Linux installation

Many Linux distributions offer LUKS encryption during installation. A user may accept it without understanding the details. An examiner should not treat the presence of LUKS as proof of deliberate setup by a particular person. Installation defaults and organizational policies are common explanations. The activation context belongs in the report only when evidence supports it.

### 1.8 Scope with decrypted volumes

A decrypted LUKS volume may contain a full Linux system. The examiner applies the case scope before analysis. A finding outside scope is noted without exploration. Decryption changes readability, not the rules of the investigation. This reminder matters because a decrypted root volume can expose a large amount of unrelated data.

## 2. Technical Internals: Keys and Mapping

### 2.1 The master key

The master key encrypts the data area. It is generated when the volume is created. It is wrapped separately for each key slot. A user passphrase never encrypts the data directly. This design allows passphrases to be changed without re-encrypting the whole volume. An examiner who recovers the master key can decrypt the volume regardless of the slots.

### 2.2 Key derivation

A passphrase is combined with a salt and processed through a key derivation function. LUKS1 commonly uses PBKDF2. LUKS2 may use Argon2, which is designed to resist hardware attacks. The header records the function and its parameters. An examiner can read these fields. They describe the work needed to test a passphrase. They do not reveal the passphrase.

### 2.3 The dm-crypt mapping

When a slot is unlocked, the kernel creates a device mapper target. The plaintext view appears under a name such as `/dev/mapper/name`. Reads to that device are decrypted. The underlying block device still holds ciphertext. An examiner who decrypts a working copy gets a plaintext block device that can be imaged or mounted read-only.

### 2.4 Detached headers

LUKS supports a detached header, where the metadata is stored separately from the data. The data device then begins with encrypted bytes and has no header. An examiner who finds high entropy data with no header should consider this possibility. The header may be on another device or in a file. Without it, decryption is much harder.

### 2.5 Plain dm-crypt

Plain dm-crypt mode encrypts data without a LUKS header. There are no key slots and no magic value. The examiner cannot identify it from a header. Detection relies on context, such as configuration files or high entropy data. Plain mode is less flexible and less common in general use. See [[Encrypted-Volumes]].

### 2.6 LUKS2 metadata areas

LUKS2 may store metadata in two areas for redundancy. JSON metadata describes the keyslots, digests, and segment layout. An examiner can compare the two copies. A difference may indicate damage or an update. The parser reports this. A valid copy supports a statement about configuration.

### 2.7 Slot states and markers

An active slot holds a wrapped key. An inactive slot is filled with a specific marker value. A tool can tell the two apart. An examiner records which slots are active. A slot that was disabled may still have remnants in a backup metadata copy. A remnant supports a statement about past configuration. It does not prove who used the slot.

### 2.8 Cipher and mode fields

The header names the cipher and mode. A common combination uses AES in XTS mode. The examiner records the exact value. A tool that does not support the mode will fail. A failed decryption with an unsupported tool does not prove that the passphrase is wrong. Tool compatibility should be checked before interpreting a failure.

### 2.9 Digests and integrity

LUKS2 stores digests that help verify metadata and key slots. A digest detects accidental change. It does not prove authenticity. A person who edits a header can recompute a digest. The examiner treats a valid digest as internal consistency. An external record of the header hash provides independent support.

### 2.10 Anti-forensic split

LUKS1 uses an anti-forensic information splitter. It stretches key material across many sectors to make key erasure harder. The header describes the splitter parameters. An examiner does not need to understand the implementation to identify it. The practical point is that deleting one slot may leave stretched remnants. Recovery of a removed slot may be possible with specialist work.

## 3. Forensic Analysis: Identification and Keys

### 3.1 Observable evidence

An examiner can observe the magic value, version, cipher, derivation parameters, salt, and key slots. These facts support a statement about LUKS configuration. They do not reveal content. A passphrase test is a separate step that either unlocks a slot or fails.

### 3.2 Supported and unsupported conclusions

| Observation | Supported conclusion | Unsupported conclusion |
|---|---|---|
| LUKS magic in header | The device uses LUKS | The passphrase is known |
| Eight active slots | Eight keys were configured | Eight people used the volume |
| Argon2 recorded | A modern derivation function was used | The passphrase is strong |
| Data area has high entropy | The area looks random | LUKS definitely caused it |

The table shows the narrow claims supported by header data.

### 3.3 Alternative explanations

High entropy may come from other encryption or compression. A missing header may reflect a detached header or plain dm-crypt. A failed passphrase test may reflect a wrong passphrase or a damaged slot. The examiner lists alternatives before drawing a conclusion.

### 3.4 Passphrase sources

A passphrase may be provided by a user, found in configuration, or recovered from memory. An organization may hold it. Each source has its own provenance. The examiner records where it came from and when. A passphrase found in a script describes configuration. It does not prove who used it.

### 3.5 Correlation with system configuration

Linux configuration may reference an encrypted volume by UUID. A crypttab entry or mount configuration may name the device. A log may record an unlock event. Agreement across sources supports a statement about the system's configuration. See `06-Operating-System-Security/` and `08-Log-Analysis/`.

### 3.6 Reporting LUKS evidence

A report states the detected version, cipher, derivation function, slot count, key source, and decryption result. It states the hash of the original image. It does not claim that a passphrase was known to a person simply because it worked. A working passphrase is evidence about a key, not about identity.

### 3.7 Acquisition state with LUKS

A running Linux system with a mounted LUKS volume is likely unlocked. A powered off system is likely locked. The examiner records how the device was found. Shutting down may lose a key held in kernel memory. Imaging a running system may change the disk through normal writes. The choice is documented.

### 3.8 Passphrase testing discipline

A known passphrase is tested on a working copy. The result is recorded with the tool and version. A failed test does not prove that no passphrase works. It proves that this passphrase did not unlock a slot with this tool. A second attempt with a different source is a separate event. The image remains unchanged.

### 3.9 Configuration clues

A crypttab entry may name the encrypted volume and its UUID. A mount configuration may show where it was used. A script may contain a key file path. These are system artifacts. They support statements about configuration. They do not identify a person. See `06-Operating-System-Security/`.

### 3.10 Decrypted working copies

A decrypted copy is created with cryptsetup and written to a separate location. It is hashed and recorded. All analysis happens there. The original encrypted image stays preserved. A reader can then separate findings from content from observations about the encrypted image.

### 3.11 Validation of decryption

A decrypted copy should show a valid partition table or file system. A copy that contains random bytes is not usable. A wrong passphrase usually fails before a mapping is created. A successful mapping with unreadable structures may indicate a header mismatch. The examiner validates before analysis. A failed validation is documented as a processing failure.

### 3.12 Live and dead acquisition choices

A live acquisition of an unlocked LUKS system may capture readable data and memory. It also changes the disk through ongoing writes. A dead acquisition preserves state but may lose the master key. The examiner records the choice. Both images can be valid evidence. They answer slightly different questions about the system.

## 4. Practical Implementation: Safe LUKS Inspection

### 4.1 Lab only rule

All commands below assume a prepared image or a disposable lab volume. Do not test passphrases against evidence outside the authorized procedure. Write output to a separate working directory.

> [!warning]+ Safety boundary
>
> Adding, removing, or changing key slots destroys the encrypted state. Use read-only inspection on evidence.

### 4.2 Dumping header information

```bash
# Purpose: display LUKS header parameters from a prepared image.
# Install: cryptsetup package.
# Syntax: cryptsetup luksDump <image>
cryptsetup luksDump encrypted.raw
```

Expected output shows version, cipher, derivation parameters, and slot states. Interpretation records each field. A common error is using this command on a device with writes enabled. The limitation is that the command does not test a passphrase.

### 4.3 Testing a passphrase on a working copy

```bash
# Purpose: test a known passphrase without unlocking the original device.
# Install: cryptsetup package.
# Syntax: cryptsetup luksOpen --test-passphrase <image>
cryptsetup luksOpen --test-passphrase encrypted.raw
```

Expected result is success or failure for a supplied passphrase. Interpretation treats success as evidence that the passphrase unlocks a slot. A common error is running against a live system device. The limitation is that success does not identify a person. Validation status: NOT_TESTED.

### 4.4 A Python magic check

```python
# Objective: check for the LUKS magic value in a prepared image.
# Dependencies: Python 3 standard library only.
from pathlib import Path

with Path("encrypted.raw").open("rb") as handle:
    magic = handle.read(6)
print("magic:", magic)
print("looks like LUKS:", magic == b"LUKS\xba\xbe")
```

The LUKS magic is a specific six byte sequence. A match supports identification. Error handling should catch `FileNotFoundError`. Validation status: NOT_TESTED.

### 4.5 Windows access

Windows does not natively read LUKS. An examiner uses a Linux lab system or a forensic suite. PowerShell can hash the image file.

```powershell
# Purpose: hash a prepared LUKS image on a lab Windows system.
Get-FileHash -Algorithm SHA256 .\encrypted.raw
```

Expected output is a hash. Interpretation compares with the acquisition record. The limitation is that the hash covers ciphertext.

### 4.6 Opening a working copy read-only

After a successful passphrase test, the examiner can open a mapping on a lab copy.

```bash
# Purpose: open a decrypted mapping on a prepared LUKS image.
# Install: cryptsetup package; root privileges required.
# Syntax: sudo cryptsetup luksOpen <image> <name>
sudo cryptsetup luksOpen /cases/work/encrypted.raw labluks
```

Expected result is a decrypted device under `/dev/mapper/labluks`. The examiner images or mounts that device read-only. A common error is opening the original evidence image. The limitation is that the mapping is a live view. Validation status: NOT_TESTED.

### 4.7 Entropy sampling of the data area

```python
# Objective: sample entropy at several offsets in a LUKS image.
# Dependencies: Python 3 standard library only.
import math
from collections import Counter
from pathlib import Path

def sample(data: bytes) -> float:
    counts = Counter(data)
    total = len(data) if data else 1
    return -sum((n / total) * math.log2(n / total) for n in counts.values())

with Path("encrypted.raw").open("rb") as handle:
    for offset in (4096, 1048576, 2097152):
        handle.seek(offset)
        print(offset, round(sample(handle.read(16384)), 3))
```

High values are consistent with encrypted data. Error handling should catch `OSError`. Validation status: NOT_TESTED.

### 4.8 Recording header output

The output of `luksDump` should be saved with the case record. It identifies the version, cipher, and slots at a point in time. A reader can compare it with a later dump. A difference shows that the header changed. The raw output is an observation. A conclusion about passphrases is an interpretation.

### 4.9 Detached header check

When data has high entropy but no magic value, the examiner checks for a detached header.

```bash
# Purpose: read header parameters from a separate header file.
# Install: cryptsetup package.
cryptsetup luksDump --header header.raw encrypted.raw
```

Expected output is the same kind of metadata as an integrated header. Interpretation confirms that the pair belongs together. A common error is using a header from another volume. A mismatch produces a failed unlock. Validation status: NOT_TESTED.

### 4.10 Documentation checklist

A LUKS case record should include the image hash, header magic and version, cipher, derivation function, active slots, key source, tool versions, decryption result, and validation result. It should state the acquisition state. These fields make the work reproducible. A missing field is a gap a reviewer will notice.

## 5. Advanced: Detached Headers and Memory Keys

### 5.1 Detached header cases

A detached header may be stored on a USB device or in a file. An examiner can use the `--header` option with cryptsetup to supply it. The header and data must both be preserved. A report states that a detached header was used. A data image without its header may be undecryptable.

### 5.2 Master key recovery from memory

An unlocked LUKS volume holds the master key in kernel memory. A memory image may contain it. A recovered master key can decrypt the volume without a slot passphrase. This is specialist work. See `06-Memory-Forensics/`. A key found in memory describes system state, not identity.

### 5.3 Damaged headers

If the header is damaged, the data may still be intact. A backup header from another copy may help. A rebuilt header is derived evidence. The examiner preserves the original bytes and labels the reconstruction. A claim about content requires validation after decryption. See [[Partition-Recovery]] for the parallel principle.

### 5.4 Large scale LUKS triage

Fleet cases with Linux systems need triage. The examiner records which images have LUKS headers and which have known passphrases. A manifest tracks decryption status. Work queues separate readable images from locked ones. Automation must not attempt passphrase searches outside policy.

### 5.5 Research and standards

LUKS evolves between versions. Examiners rely on the format specification, cryptsetup documentation, and professional guidance. NIST SP 800-86 from August 2006 is old and should be read as historical guidance. SWGDE and ENFSI publish practice guidance, and DFRWS publishes research. Verify version details against current official documentation.

### 5.6 Key files and passphrases

A LUKS slot may be unlocked by a passphrase or a key file. A key file is data stored on another device. An examiner who finds a key file should record its source and hash. A key file is evidence about configuration. It does not identify who used it. Testing it on a working copy is the correct approach.

### 5.7 Multiple volumes and UUIDs

A Linux system may contain several LUKS volumes. Each has a UUID recorded in the header and in configuration files. An examiner matches these values to map volumes to mount points. A mismatch may mean a disk was moved. The report states each UUID and its source. See [[Partition-Tables]] for partition identifiers.

### 5.8 Header backup and reconstruction

A header backup may be stored by an administrator. If the primary header is damaged, a backup can restore access. A rebuilt header is derived evidence. The examiner preserves the original bytes and labels the reconstruction. Decryption with a reconstructed header must be validated with file system structures. See [[Partition-Recovery]].

### 5.9 Training on a synthetic LUKS volume

A learner can create a LUKS volume in a disposable virtual machine, record the passphrase, and image the disk. The header is readable while the data is not. The learner tests the passphrase on a working copy and validates the decrypted volume. Use only synthetic data. Record the passphrase in the lab notes, not in a report.

### 5.10 Passphrase provenance

A passphrase may come from a user, a configuration file, a recovery process, or memory. Each source has a different history. The examiner records the source and the time. A passphrase found in a script describes system configuration. A passphrase provided by a person is a statement by that person. Neither proves who unlocked a volume at a particular time.

### 5.11 Preserving undecryptable images

A volume without a known passphrase is still evidence. It should be imaged, hashed, and stored with its header details. A future key or a better tool may make it readable. An image that was not preserved cannot help later. This is the same preservation rule applied to every other evidence type. A short record of the header fields costs little and guides any future attempt. It also tells a reviewer what was known at the time of acquisition. That context matters when a case is revisited years later. The header fields are a snapshot, not a permanent guarantee. A later dump should be compared with the first. Any difference is a finding in its own right and must be recorded with the tool version.

## 6. Common Mistakes and Misconceptions

- Treating a header as proof that a passphrase is known.
- Assuming slot count reveals how many people used a volume.
- Ignoring detached headers when data has no magic value.
- Testing passphrases on evidence instead of a working copy.
- Claiming that a passphrase identifies a person.
- Confusing a wrapped slot key with the master key.
- Forgetting that entropy alone does not prove LUKS.

## 7. How This Note Fits the Module

This note explains LUKS. [[Full-Disk-Encryption]] gives the general model. [[Encrypted-Volumes]] introduces encrypted evidence. [[BitLocker]] covers the Windows equivalent. [[Disk-Forensic-Limitations]] covers boundaries. Linux configuration is in `06-Operating-System-Security/`.

## 8. Summary

LUKS stores a readable header that identifies the cipher, derivation function, and key slots. A passphrase unlocks a slot and reveals the master key. The examiner can identify the format without a key and test a known passphrase on a working copy. Findings from the header describe configuration, not people. Decrypted content requires a validated working copy and a recorded key source.

The format illustrates a practical rule. Identification and access are different tasks. A header can be read without a key. Content needs one. Separating the two keeps the report accurate when only the first is possible.

## Practical Reflections on LUKS

LUKS shows how a readable header can help an examiner without revealing content. Identification is quick and reliable. The version, cipher, and slots are facts. Those facts guide the next step. A passphrase test is a separate action with its own result. Keeping identification and testing apart keeps the report clear.

The key hierarchy is worth remembering. A slot holds a wrapped key. A passphrase unlocks a slot. A master key decrypts data. Each layer supports a different statement. A report that says a slot was active describes configuration. A report that says content was examined requires a validated decrypted copy. The distinction prevents an overstatement.

Detached headers deserve an early check. High entropy data with no magic value may be LUKS with a separate header. The header may be on removable media or in a file. Finding it can change an undecryptable image into a readable one. The examiner records both products and their hashes.

## References

- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) - National Institute of Standards and Technology. August 2006. Historical guidance. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) - Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [ENFSI](https://enfsi.eu/) - European Network of Forensic Science Institutes. Accessed 2026-11-27.
- [DFRWS](https://dfrws.org/) - Digital Forensics Research Workshop. Accessed 2026-11-27.
- [cryptsetup documentation](https://gitlab.com/cryptsetup/cryptsetup) - Cryptsetup project. Accessed 2026-11-27.
- [LUKS format specification](https://gitlab.com/cryptsetup/LUKS2-docs) - Cryptsetup project. Accessed 2026-11-27.
- [Linux dm-crypt documentation](https://www.kernel.org/doc/html/latest/admin-guide/device-mapper/dm-crypt.html) - Linux kernel documentation. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) - National Institute of Standards and Technology. Accessed 2026-11-27.
