---
title: Full Disk Encryption
aliases:
  - FDE
  - Whole Disk Encryption
tags:
  - digital-forensics
  - disk-forensics
  - encryption
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Encryption and Limitations
difficulty: intermediate
---

# Full Disk Encryption

> [!info]+ Key idea
>
> Full disk encryption protects every logical block of a storage device, usually with authentication before the operating system starts. An image made while the disk is locked contains ciphertext, while an image made while it is unlocked may contain readable data.

Full disk encryption, or FDE, is common on laptops and increasingly on desktops and servers. It changes the forensic problem at the most basic level. A locked disk yields an image of encrypted bytes. An unlocked disk may yield a readable view. The state of the disk at acquisition often decides what can be examined.

This note explains how FDE works, what remains visible, and how acquisition state affects the result. It covers pre-boot authentication, boot areas, keys, and common implementation choices. The forensic sections separate observation from interpretation. The practical section gives safe detection steps. The advanced section covers memory keys, self encrypting drives, and reporting.

## 1. Fundamentals: Protecting the Whole Disk

### 1.1 Definition and purpose

Full disk encryption is the encryption of all user data on a storage device. Boot code and a small metadata area usually remain unencrypted so the system can start. The purpose is to protect data when a device is lost or stolen. A person who takes the disk cannot read files without authentication.

For forensics, FDE sets a boundary. An image of a locked disk is valid evidence but not readable content. An image of an unlocked disk may be readable. The examiner must know the state at acquisition and record it.

### 1.2 What remains visible

Even with FDE, some structures remain readable. A small boot partition or boot sector contains code. A partition table may be visible. A header may describe the encryption format. Device identifiers remain. These facts support a statement about the presence and configuration of encryption. They do not reveal file content.

```mermaid
flowchart TD
  A["Full disk encrypted device"] --> B["Unencrypted boot area"]
  A --> C["Partition table remnants"]
  A --> D["Encrypted data blocks"]
  D --> E["Locked image contains ciphertext"]
  E --> F["Key required for content"]
  B --> G["Boot configuration observable"]
```

The diagram separates the small visible area from the encrypted bulk. An examiner can document the boot configuration. The data blocks require a key. A report should not move from one layer to the other without saying so.

### 1.3 Pre-boot authentication

FDE systems usually require authentication before the operating system loads. The user enters a password, a PIN, or inserts a key device. The boot code uses this input to unlock the master key. Once unlocked, the operating system reads plaintext transparently. The user may not notice that encryption is active.

This matters for acquisition. A running system is likely unlocked. A powered off system is locked. An examiner who shuts down a running system may lose access. The decision must be made with the case goal in mind and documented.

### 1.4 Common implementations

Common FDE systems include BitLocker, LUKS, FileVault, and VeraCrypt. Some devices use self encrypting drive behaviour through the controller. Each implementation has its own header, key model, and recovery options. An examiner identifies the implementation from visible structures and records it. See [[BitLocker]] and [[LUKS]].

> [!note]+ Observation and interpretation
>
> An unencrypted boot partition and high entropy data support the statement that FDE is likely present. They do not prove which user authenticated or when.

### 1.5 A brief history of full disk encryption

Full disk encryption began in government and military systems where portable media were a serious risk. Early products were expensive and slow. As processors gained dedicated encryption instructions, software FDE became practical on ordinary computers. Operating system vendors then built it into their products. The history explains why an examiner may encounter both old third party schemes and modern integrated ones. Each needs its own documented method.

### 1.6 Why FDE differs from file encryption

File encryption protects selected files. The file system remains readable, so names, directories, and free space structures are visible. FDE protects the whole data area. Even the file system is encrypted. This difference decides which forensic methods remain possible. With file encryption, an examiner can still analyse directories and unallocated space. With FDE, those structures are hidden until the volume is unlocked. See [[Encrypted-Volumes]].

### 1.7 The threat model

FDE is designed mainly for the case where a device is lost or stolen while powered off. It protects data at rest. It does not protect a running, unlocked system from a user with access. An attacker who obtains an unlocked laptop can read files. An examiner should not assume that encryption means the data was inaccessible to everyone. The case context decides what is plausible.

### 1.8 Acquisition state as evidence

The locked or unlocked state at acquisition is a fact with consequences. If the system was running, it was likely unlocked. If it was powered off, it was likely locked. The examiner records how the device was found. A change made by the examiner, such as a shutdown, is also recorded. This timeline of decisions helps a reader understand why the image looks the way it does.

## 2. Technical Internals: Keys and Sectors

### 2.1 Master keys and wrapped keys

FDE systems encrypt data with a master key. The master key is stored in encrypted form, wrapped under one or more user keys. A user password unlocks a wrapped key, which unlocks the master key. This design lets administrators change credentials or add recovery keys without re-encrypting the whole disk.

### 2.2 Per sector tweaks

Encrypting every sector with the same key and method would reveal patterns. Identical plaintext blocks would produce identical ciphertext. Modern systems use a tweak that depends on the sector address. A common mode is XTS, which uses the address as part of the encryption. The result is that two identical plaintext sectors encrypt differently at different addresses. An examiner cannot compare ciphertext blocks to infer content.

### 2.3 The boot area

A boot partition holds the loader and configuration needed before the operating system starts. It is often FAT formatted and visible. On a UEFI system, it may be an EFI System Partition. The boot area may contain recovery keys, configuration files, or identifiers. An examiner reads it carefully and records its contents. See [[EFI-System-Partition]].

### 2.4 Locked and unlocked states

In the locked state, reads through the interface return ciphertext. In the unlocked state, the same reads return plaintext. The bytes on the media may not change between states. The difference is whether the controller or software transforms them. An image taken at one state differs from an image taken at the other. The report states which state applied.

### 2.5 Hibernation and sleep

A hibernating system writes memory to disk. That memory may contain encryption keys. A hibernation file on an encrypted volume may itself be encrypted. A sleeping system keeps keys in memory. An examiner must decide how to handle these states before powering a device off. The decision is documented.

### 2.6 Authentication factors and hardware

Authentication may use a password, a PIN, a USB key, a smart card, or a hardware module such as a Trusted Platform Module. A TPM can hold a key and release it only when the boot state matches expectations. An examiner records the observed authentication method. A claim about who knew a credential needs other evidence.

### 2.7 Why tweaks matter

A tweak makes each sector's encryption depend on its address. Without a tweak, an attacker could compare encrypted blocks and detect patterns. Two identical documents would produce identical ciphertext at different addresses. A tweak prevents that. For forensics, it means ciphertext cannot be compared across sectors to find duplicates. An examiner should not expect encrypted blocks to reveal structure.

### 2.8 Boot code integrity

The code that unlocks the disk runs before the operating system. If that code is changed, it could capture a password. Secure Boot and measured boot try to prevent or record such changes. An examiner may check boot component hashes against known values. A mismatch is a lead, not proof of compromise. Legitimate updates also change boot code. See [[EFI-System-Partition]].

### 2.9 Unlocked but encrypted media

An unlocked system still stores encrypted bytes on the media. The transformation happens as data moves between the media and memory. An image taken through the operating system after unlock returns plaintext. An image taken through a low level path may still return ciphertext. The examiner records the path used. Two images of the same device can differ for this reason.

### 2.10 Recovery and escrow mechanisms

FDE systems often provide a recovery key or escrow path. A recovery key may be printed, stored in a directory service, or held by a vendor. The existence of a recovery path does not mean it was used. The examiner records the source of any key. A key from escrow is evidence about the organization's configuration, not about a user's action.

## 3. Forensic Analysis: State and Conclusions

### 3.1 Observable evidence

An examiner can observe the boot area, partition layout, headers, and entropy. If the system is running and unlocked, mounted volumes and file system structures may be visible. Each observation belongs to a state. A report should state the state when each fact was collected.

### 3.2 Supported and unsupported conclusions

| Observation | Supported conclusion | Unsupported conclusion |
|---|---|---|
| High entropy in data area | Data area looks random | No files exist on the disk |
| Unencrypted boot partition | Boot code is readable | Encryption is disabled |
| Unlocked volume at acquisition | Content was readable then | A specific user unlocked it |
| Recovery key present in boot area | A key artifact exists there | It was used in this case |

The table shows the narrow claims that encrypted evidence supports.

### 3.3 Alternative explanations

High entropy may result from compression, random data, or encryption. A readable boot area does not mean the data area is readable. A recovery file may be unused. A mounted volume may have been unlocked by an automated process. The examiner lists alternatives before drawing conclusions.

### 3.4 Acquisition decisions

An unlocked system may be acquired live to capture readable data and memory. A locked system may be imaged as ciphertext. Each choice has consequences. A live acquisition changes the device through ongoing writes. A dead acquisition preserves state but loses keys in memory. The examiner records the choice and its reason. General acquisition guidance is in `03-Evidence-Collection/`.

### 3.5 Correlation with memory and logs

Memory may contain a master key or a mounted path. Logs may record unlock events. Boot configuration may show which volume was used. Agreement across sources supports a statement about the state of the system. Disagreement signals a change. See `06-Memory-Forensics/` and `08-Log-Analysis/`.

### 3.6 Reporting FDE evidence

A report states the implementation, the visible structures, the acquisition state, the key status, and the hash of the image. It says whether content was examined. It avoids implying that encrypted bytes mean no data. This clarity makes the report useful even when decryption is not possible.

### 3.7 Live acquisition of an unlocked system

A live acquisition of an unlocked system can capture readable files and memory. It also changes the device because the operating system continues to write. The examiner weighs the value of readable content against the risk of change. The choice is recorded. A working copy is made and hashed. The original encrypted image remains preserved.

### 3.8 Dead acquisition of a locked system

A dead acquisition avoids ongoing writes. On a locked FDE system, it yields ciphertext. That image is still valuable. It can be hashed, preserved, and examined later if a key becomes available. An examiner should not discard such an image simply because it cannot be read now. Encryption can be solved later; a missing image cannot be recovered.

### 3.9 Decryption as a separate step

Decryption is a distinct processing step with its own tool, version, key, and result. The examiner records it separately from acquisition. A decrypted working copy is derived evidence. A reader can then see that the original image was preserved and the readable copy was created from it. This separation supports both integrity and reproducibility.

### 3.10 Cold boot considerations

Research has shown that memory contents can persist briefly after power loss. A cold boot attack attempts to recover keys from memory. It is a specialist technique with practical limits and legal considerations. An examiner should not treat it as routine. The mention here explains why powering off a system can matter. See [[Disk-Forensic-Limitations]].

### 3.11 Encrypted volumes in virtual machines

A virtual machine may use host based encryption. The guest file system may be unencrypted while the host file is encrypted. An examiner who images the virtual disk file sees plaintext. An examiner who images the host sees ciphertext. The report states which layer was acquired. Virtualization background is in `06-Operating-System-Security/`.

### 3.12 Encryption and backups

Backups may contain plaintext copies of encrypted data. A backup taken while a system was unlocked may bypass the need for a key. An examiner should check backup systems when a volume is locked. The backup is a separate evidence source with its own chain of custody. A match between backup and encrypted volume supports a statement about content, not about who created it.

## 4. Practical Implementation: Safe Detection

### 4.1 Lab only rule

All commands below assume a prepared image or a disposable lab disk. Do not change encryption settings on evidence. Do not attempt password guesses outside the authorized procedure.

> [!warning]+ Safety boundary
>
> Suspending or powering off an unlocked system may destroy the only chance to read its content. Decide the acquisition method before acting.

### 4.2 Listing partitions

```bash
# Purpose: list partitions in a prepared FDE image.
# Install: util-linux provides fdisk.
fdisk -l encrypted.raw
```

Expected output shows partitions, often including a small boot partition. Interpretation identifies a possible boot area. A common error is treating an unknown partition type as corrupt. The limitation is that types are hints.

### 4.3 Inspecting a boot partition

```bash
# Purpose: display the first bytes of an extracted boot partition.
# Install: xxd from vim-common.
xxd -l 512 boot.raw
```

Expected output is a hex dump. Interpretation looks for recognizable boot structures. A common error is assuming the boot area contains user files. The limitation is that a hex dump does not identify an operating system by itself.

### 4.4 A Python entropy check

```python
# Objective: estimate entropy of data and boot regions in an FDE image.
# Dependencies: Python 3 standard library only.
import math
from collections import Counter
from pathlib import Path

def entropy(data: bytes) -> float:
    counts = Counter(data)
    total = len(data) if data else 1
    return -sum((n / total) * math.log2(n / total) for n in counts.values())

with Path("encrypted.raw").open("rb") as handle:
    data = handle.read(65536)
print("entropy:", round(entropy(data), 3))
```

High entropy is consistent with encryption but not unique to it. Error handling should catch `OSError`. Validation status: NOT_TESTED.

### 4.5 Windows encryption status

```powershell
# Purpose: report BitLocker status on a lab system.
Get-BitLockerVolume | Select-Object MountPoint,ProtectionStatus
```

Expected output lists volumes and protection status. Interpretation records the observed state. A common error is running without elevation. The limitation is that the command reflects the current system, not an image.

### 4.6 Entropy comparison between boot and data areas

A useful check compares the boot area with the data area. The following example reports entropy for two ranges of a small lab image.

```python
# Objective: compare entropy in boot and data regions of an FDE image.
# Dependencies: Python 3 standard library only.
import math
from collections import Counter
from pathlib import Path

def region_entropy(data: bytes) -> float:
    counts = Counter(data)
    total = len(data) if data else 1
    return -sum((n / total) * math.log2(n / total) for n in counts.values())

with Path("encrypted.raw").open("rb") as handle:
    boot = handle.read(65536)
    handle.seek(1048576)
    data = handle.read(65536)
print("boot:", round(region_entropy(boot), 3))
print("data:", round(region_entropy(data), 3))
```

A higher data entropy is consistent with encryption. It is not proof. Error handling should catch `OSError`. Validation status: NOT_TESTED.

### 4.7 Recording the acquisition state

The examiner records whether the device was locked, unlocked, running, or powered off at acquisition. The exact method is described. A screenshot or tool log supports the record when available. This state information is as important as the hash because it explains what the image contains.

### 4.8 Verifying a decrypted copy

After decryption, the examiner checks that the copy contains expected structures. A partition table and file system signature should be readable. A hash of the decrypted copy is recorded. A copy that fails these checks is not used. A validated copy supports content analysis. An unvalidated copy is a failed processing attempt that must be documented.

## 5. Advanced: Memory Keys and Hardware

### 5.1 Memory based key recovery

An unlocked FDE system holds keys in memory. A memory image may contain them. The examiner uses memory forensics to find candidate keys and tests them against the encrypted volume. This is specialist work that requires careful evidence handling. A key found in memory supports a statement about system state. See `06-Memory-Forensics/`.

### 5.2 Self encrypting drives

A self encrypting drive performs encryption in the controller. The host sees ciphertext until the drive authenticates. The key may be tied to a password stored in the drive's metadata area. An examiner records the drive model and observed state. Chip level access does not necessarily bypass the controller. See [[Encrypted-Volumes]].

### 5.3 TPM and measured boot

A Trusted Platform Module can protect a key and release it only when boot measurements match. Secure Boot checks signatures of boot components. An examiner may need to document the platform configuration. A match between boot state and key release supports a statement about configuration. It does not identify a person.

### 5.4 Recovery keys and escrow

Organizations may escrow recovery keys. An examiner can request the key through the proper authority. The request and receipt are recorded. A key obtained from escrow has a different provenance from one typed by a user. The report states the source.

### 5.5 Large scale encrypted fleets

A fleet case needs triage. The examiner records encryption status per device and routes locked devices to a separate workflow. A manifest tracks key availability. Work queues distinguish images that can be analysed from those that cannot. Automation must not attempt password searches outside policy.

### 5.6 Research and standards

FDE implementations change. Examiners rely on vendor documentation, format specifications, and professional guidance. NIST SP 800-86 from August 2006 is old and should be read as historical guidance. SWGDE and ENFSI publish practice guidance, and DFRWS publishes research. Verify implementation details against current official sources.

### 5.7 Pre-boot environment artifacts

The pre-boot environment may leave files or configuration on an unencrypted partition. Bootloaders, drivers, and configuration files can reveal the encryption product and version. An examiner can use this to select the right decryption workflow. A version mismatch between boot code and recovered metadata may indicate an update. The finding describes configuration, not user behaviour.

### 5.8 Multi boot and encryption

A system with several operating systems may encrypt only some partitions. One boot path may be locked while another is readable. An examiner should map every boot entry before deciding which partitions need keys. Boot configuration and the EFI System Partition provide this map. A claim that the whole disk is encrypted requires checking each volume.

### 5.9 Training with a disposable encrypted disk

A learner can enable FDE in a virtual machine, record the recovery key, and image the disk in both locked and unlocked states. Comparing the images shows what the state changes. Use only synthetic data and a disposable environment. Keep the recovery key in the lab record. This exercise makes the abstract boundary between locked and unlocked concrete.

### 5.10 Scope when decrypting

A decrypted copy may expose a large amount of data. The examiner applies the same scope limits as before. A finding outside the authorization is noted but not explored. Decryption changes readability, not the rules of the investigation. This reminder keeps a powerful step within its proper boundary.

## 6. Common Mistakes and Misconceptions

- Powering off an unlocked system without considering key loss.
- Treating high entropy as proof of encryption.
- Assuming a visible boot area means the data is readable.
- Claiming that encrypted bytes prove no files existed.
- Ignoring memory as a source of keys.
- Blending state observations from locked and unlocked acquisitions.
- Using a recovery key without recording its provenance.

## 7. How This Note Fits the Module

This note explains full disk encryption. [[Encrypted-Volumes]] introduces the topic. [[BitLocker]] and [[LUKS]] cover specific systems. [[Disk-Forensic-Limitations]] covers boundaries. [[EFI-System-Partition]] covers the boot area. Memory key recovery is in `06-Memory-Forensics/`.

## 8. Summary

Full disk encryption protects all data blocks except a small boot area. A locked disk yields ciphertext, while an unlocked disk may yield readable data. The examiner records the state at acquisition and the visible structures. Content claims require a key and a decrypted working copy. Memory, logs, and configuration may support key recovery. Reports stay within the layer observed and avoid claiming that encrypted bytes mean no data.

A preserved encrypted image has lasting value. A key found later can turn it into a readable case, but only if the image was kept with its hash and record. This is the practical reason to preserve evidence that cannot yet be analysed.

## Practical Reflections on Full Disk Encryption

FDE turns acquisition into a decision problem. The examiner must choose between a live image that is readable but changes the system, and a dead image that is stable but locked. Neither choice is wrong. Each answers a different question. The report should name the choice and the reason so a reader understands what the evidence can support.

The existence of an encrypted image is not a dead end. It can be hashed, preserved, and examined later. A key may become available through an organization, a user, or memory analysis years after collection. An image that was discarded cannot be recovered. This is why examiners preserve encrypted evidence even when they cannot read it immediately.

The boundary between layers is especially important here. Boot code, headers, entropy measurements, and decrypted content are four different kinds of evidence. Each supports a different statement. A report that keeps them separate remains accurate when a key changes the picture later. A report that blends them can become wrong without any new evidence appearing.

The examiner should also state what the acquisition covered. A logical image of a virtual disk may show plaintext even when the host encrypted the physical storage. An image of a locked laptop may show only ciphertext. These two cases are easy to confuse if the report does not name the layer. A few careful words at the start make the rest of the report readable.

FDE also teaches that activation is not the same as configuration. A device may support encryption without having it enabled. A policy may enable it automatically. An examiner reports what was observed. A claim that a particular person enabled protection needs independent evidence. This distinction protects the report from an inference about intent.

## References

- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) - National Institute of Standards and Technology. August 2006. Historical guidance. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) - Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [ENFSI](https://enfsi.eu/) - European Network of Forensic Science Institutes. Accessed 2026-11-27.
- [DFRWS](https://dfrws.org/) - Digital Forensics Research Workshop. Accessed 2026-11-27.
- [NIST SP 800-57, Recommendation for Key Management](https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final) - National Institute of Standards and Technology. Accessed 2026-11-27.
- [UEFI Specification](https://uefi.org/specifications) - Unified Extensible Firmware Interface Forum. Accessed 2026-11-27.
- [Linux dm-crypt documentation](https://gitlab.com/cryptsetup/cryptsetup) - Cryptsetup project. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) - National Institute of Standards and Technology. Accessed 2026-11-27.
