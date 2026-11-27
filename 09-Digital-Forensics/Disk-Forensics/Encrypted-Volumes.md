---
title: Encrypted Volumes
aliases:
  - Encrypted Disk Volumes
  - Forensic Analysis of Encrypted Volumes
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

# Encrypted Volumes

> [!info]+ Key idea
>
> An encrypted volume stores data in a form that cannot be read without a key. The examiner can still observe its outer structure and document the limits, but file content, deleted remnants, and carving depend on obtaining the key.

Encryption changes what disk forensics can answer. With a key, an examiner decrypts a working copy and analyses it like any other volume. Without a key, the volume appears as high entropy bytes, and most file based methods fail. This note explains what remains observable and how an examiner should report encrypted evidence.

The note follows the five-level structure of the module. It begins with the types of encrypted volumes and the basic effect of encryption. It then explains headers, key derivation, and the difference between full disk and file based encryption. The forensic sections cover supported conclusions and alternatives. The practical section gives safe detection commands. The advanced section covers key recovery limits, memory evidence, and reporting.

## 1. Fundamentals: What an Encrypted Volume Is

### 1.1 Definition and purpose

An encrypted volume is a storage area whose contents are transformed with a cryptographic algorithm so that they cannot be read without a key. The transformation is reversible with the correct key. The purpose is confidentiality. A person who obtains the disk without the key cannot read the files.

For forensics, encryption creates a boundary. The image can still be acquired and hashed. The bytes are still present. But the bytes no longer reveal file boundaries, names, or content. The examiner must decide what claims remain possible.

### 1.2 Types of encrypted volumes

Several forms exist. A full disk encrypts the whole device. A partition encrypts one volume. A container is a file that holds an encrypted file system. File based encryption protects individual files. Each form leaves different outer evidence.

| Form | What is encrypted | What may remain visible |
|---|---|---|
| Full disk encryption | All logical blocks except a small boot area | Boot code, partition layout |
| Encrypted partition | One volume's blocks | Partition table, other partitions |
| Encrypted container | A file on a file system | Container file, size, timestamps |
| File based encryption | Individual files | File names, sometimes sizes |

The table shows why detection differs. A full disk may reveal only boot structures. A container may look like one large file. File based encryption may leave names visible.

### 1.3 What encryption does to forensic methods

Carving depends on file signatures. Encrypted bytes have no signatures. Deleted data recovery depends on old content remaining in free space. Encrypted free space is ciphertext. Timeline work depends on metadata. Encrypted metadata is unreadable. Nearly every method in this module loses its input when the volume is encrypted.

```mermaid
flowchart TD
  A["Encrypted volume image"] --> B["Outer structure observable"]
  A --> C["Content not observable without key"]
  B --> D["Document presence and layout"]
  C --> E["Need key or decrypted copy"]
  E --> F["Analysis with normal methods"]
```

The diagram shows the boundary. The outer structure can be documented. Content analysis waits for a key. An examiner should not cross that boundary in a report.

### 1.4 Common implementations

Common implementations include BitLocker on Windows, LUKS on Linux, and FileVault on macOS. Self encrypting drives perform encryption in the device controller. Many use a master key stored in encrypted form and unlocked by a user password, a key file, or a hardware module. The exact mechanism varies. The examiner records the detected implementation rather than guessing.

> [!note]+ Observation and interpretation
>
> High entropy across a volume supports the statement that the bytes look random. It does not prove encryption by itself. Compressed data and random padding can look similar.

### 1.5 A short history of disk encryption

Disk encryption began in specialist environments such as government and banking. Early systems protected whole tapes or disks with hardware. Software based encryption appeared later and became common on laptops, where theft was a major risk. Operating systems then integrated encryption into normal installation. The history explains why an examiner may find old proprietary schemes alongside modern standards. Each requires its own documentation.

### 1.6 Why encryption changes the question

Before encryption, an examiner asks what files existed. After encryption without a key, the question becomes what can be observed about the volume. The shift is fundamental. A report that says no files were found may be read as no files existed. The correct statement is that file content could not be examined. This small wording change prevents a serious misunderstanding.

### 1.7 Encryption and the order of volatility

Encryption interacts with the order of volatility. A key may exist in memory while a volume is mounted. It may disappear when the system powers down. An incident responder must decide whether to capture memory first. That decision is documented and justified by the case goal. The general volatility guidance is in `03-Evidence-Collection/`. Memory collection is in `06-Memory-Forensics/`.

### 1.8 Scope and authorization

Examining encrypted evidence may require passwords or recovery keys. The examiner uses only keys obtained through authorized means. A key volunteered by a user, held by an organization, or recovered from memory has a different provenance. Each is recorded. A key obtained outside the scope of the investigation cannot be used simply because it works.

## 2. Technical Internals: Headers and Keys

### 2.1 Encryption headers

Many formats place a header at the start of the encrypted area. The header may identify the format, the algorithm, the key derivation method, and a salt. A salt is random data used with a password to derive a key. The header is usually not encrypted because the system needs it to start decryption. An examiner can read the header and identify the scheme.

### 2.2 Key derivation

A password is not used directly as an encryption key. A key derivation function stretches the password with a salt and many iterations to produce a key. This makes guessing slower. The examiner can sometimes test a known password against the header. A large-scale password search is a specialised activity with legal and resource limits. It belongs in a separate workflow, not routine analysis.

### 2.3 Master keys and wrapped keys

Many systems encrypt data with a master key. The master key is itself encrypted, or wrapped, under a user key. This lets the system change a user password without re-encrypting all data. It also means a recovered master key can decrypt the whole volume. An examiner who finds a key in memory or a recovery file may unlock the volume.

### 2.4 Boot areas and self encrypting drives

A full disk encrypted system needs unencrypted code to start. A small boot partition or boot sector often remains readable. A self encrypting drive may authenticate before exposing plaintext. Without authentication, the logical image contains ciphertext. The examiner can document the boot area and the presence of encryption.

### 2.5 Decrypted working copies

When a key is available, the examiner decrypts into a separate working copy. The original image stays unchanged. The decrypted copy is a derived evidence product with its own hash and record. All normal analysis happens on that copy. The report states which image was decrypted and with which key source.

### 2.6 Encryption at rest and in transit

This note concerns encryption at rest, meaning stored data. Encryption in transit protects network traffic and is covered in `07-Network-Forensics/`. The two are different. A volume may be encrypted at rest while its files are sent in plaintext over a network. The examiner keeps the contexts separate.

### 2.7 Why headers are left readable

A system needs to know how to decrypt a volume before it has the key. The format description must therefore be readable. This is why headers, salts, and algorithm identifiers often remain in plaintext. They are configuration, not content. An examiner can identify the scheme without learning anything about the files. A claim about file names cannot come from a header.

### 2.8 Unencrypted fragments

Some systems leave small unencrypted areas for boot code, recovery tools, or compatibility. These areas may reveal the operating system, the volume layout, or a recovery identifier. They may also contain a wrapped key. An examiner records what is visible there. A fragment of boot code is a fact. It does not prove that any particular file was stored on the volume.

### 2.9 The role of salts and iteration counts

A salt makes each derived key unique even when two users choose the same password. An iteration count makes derivation slow. An examiner can read these values from a header. They describe the work needed to test a password. They do not reveal the password. A report should not treat a high iteration count as evidence of a strong password. It is a property of the configuration.

### 2.10 Multiple key slots

Some formats allow several keys to unlock the same volume. A change in one user's credentials does not require re-encrypting the data. The examiner may find several wrapped keys in the header. Each slot may correspond to a different user or recovery method. The existence of several slots does not identify who used the volume. It describes configuration.

## 3. Forensic Analysis: Working at the Boundary

### 3.1 Observable evidence

Without a key, the examiner observes the volume's size, layout, header, entropy, and any unencrypted areas. Partition types, file names in an unencrypted boot area, and device identifiers may remain. These facts support statements about the presence and configuration of encryption. They do not reveal file content.

### 3.2 Supported and unsupported conclusions

| Observation | Supported conclusion | Unsupported conclusion |
|---|---|---|
| Recognised encryption header | The volume uses that format | The password is known to a person |
| High entropy across volume | Bytes appear random | Encryption definitely caused it |
| Unencrypted boot partition present | Boot code exists there | The whole disk is unencrypted |
| Decrypted copy matches expectations | The key worked on this copy | The key was the only possible one |

The table shows the narrow claims that encrypted evidence supports.

### 3.3 Alternative explanations

High entropy may come from compression, random data, or encryption. A missing file system may reflect damage rather than encryption. A header may be a remnant of a removed encrypted volume. The examiner lists alternatives and checks headers and configuration. Uncertainty is stated when the evidence cannot decide.

### 3.4 Where keys may be found

Keys may appear in memory images, hibernation files, recovery files, configuration data, or backups. An organisation may hold a recovery key. A user may provide a password voluntarily. Each source has its own collection rules and limitations. A memory artifact is evidence of a key at a moment, not proof of who knew it. See `06-Memory-Forensics/`.

### 3.5 Correlation with other sources

Encrypted volumes become more informative when other sources agree. A memory image may contain a mounted path. A log may show an unlock event. A backup may hold a plaintext copy. Agreement raises confidence in the state of the system. Disagreement signals change. The examiner records each source separately.

### 3.6 Reporting encrypted evidence

A report states the detected format, the observable structures, the hash of the image, the key status, and the limits. It says plainly that content was not examined if no key was available. It does not imply that missing content means no content existed. This honesty protects the report.

### 3.7 What a decrypted copy permits

With a working key, the examiner decrypts a copy and applies all normal methods. File system parsing, carving, timeline work, and deleted data recovery become possible again. The decrypted copy is a new evidence product. Its creation is recorded with the tool and key source. A finding from that copy is a finding about decrypted content. The report should say so.

### 3.8 Wrong keys and partial decryption

A wrong key may produce bytes that look plausible but are incorrect. Most formats include checks that reject a wrong key. An examiner validates the decrypted copy with known structures. A file system that parses and a superblock that is consistent support a correct key. A copy that fails these checks is not used. A claim about content requires a validated decryption.

### 3.9 Encrypted deleted data

Deleted data recovery inside an encrypted volume has two stages. First the volume is decrypted. Then normal recovery methods apply. The encryption itself does not preserve or destroy deleted data. The underlying device behaviour still decides. An SSD may have trimmed the old pages before imaging. An HDD may still hold them. See [[Deleted-Data-Recovery]].

### 3.10 Time information on encrypted volumes

File system timestamps are unreadable without the key. A decrypted copy restores them, with the usual limits about clocks and timezones. An examiner should not use outer metadata times as a substitute. A container file's modification time describes the file on the host, not the content inside. The two are different evidence layers.

## 4. Practical Implementation: Detecting Encryption

### 4.1 Lab only rule

All commands below assume a prepared image or a disposable lab disk. Do not try passwords against evidence outside the authorized procedure. Write output to a separate working directory.

> [!warning]+ Safety boundary
>
> Guessing passwords or modifying encrypted headers can destroy the only chance of decryption. Use documented methods and lab assets for practice.

### 4.2 Hashing an encrypted image

```bash
# Purpose: hash a prepared encrypted volume image.
# Install: coreutils provides sha256sum.
sha256sum encrypted.raw
```

Expected output is a hash. Interpretation compares with the acquisition record. A common error is assuming the hash proves the content can be read. The limitation is that a hash covers bytes, not meaning.

### 4.3 Checking partition layout

```bash
# Purpose: list partitions in a prepared encrypted image.
# Install: util-linux provides fdisk.
fdisk -l encrypted.raw
```

Expected output shows partitions. An encrypted volume may appear as a single unknown partition. Interpretation records the layout. A common error is treating an unknown type as corrupt. The limitation is that partition types are hints. See [[Partition-Tables]].

### 4.4 A Python entropy estimate

```python
# Objective: estimate Shannon entropy of a region in an encrypted image.
# Dependencies: Python 3 standard library only.
import math
from collections import Counter
from pathlib import Path

def entropy(path: str, offset: int, length: int) -> float:
    """Return entropy in bits per byte for a byte range."""
    with Path(path).open("rb") as handle:
        handle.seek(offset)
        data = handle.read(length)
    counts = Counter(data)
    total = len(data)
    if total == 0:
        return 0.0
    return -sum((n / total) * math.log2(n / total) for n in counts.values())

print(round(entropy("encrypted.raw", 0, 65536), 3))
```

Entropy near the maximum is consistent with random looking bytes. It does not prove encryption. Error handling should catch `OSError`. Validation status: NOT_TESTED.

### 4.5 Searching for a header string

```bash
# Purpose: search for a known encryption header marker in an image.
grep -aob 'LUKS' encrypted.raw
```

A match is a lead. Interpretation checks the surrounding bytes and the partition layout. A common error is treating a text match as a valid header. The limitation is that a header string can appear in unrelated data.

### 4.6 Windows volume information

```powershell
# Purpose: report volume information on a lab system.
Get-Volume | Select-Object DriveLetter,FileSystem,HealthStatus
```

Expected output lists volumes. Interpretation notes that encrypted volumes may report a recognised file system when unlocked. A common error is assuming a healthy status means readable content. The limitation is that the command reflects the current system state.

### 4.7 Checking entropy across offsets

A single high entropy sample is weak evidence. A better check samples several offsets. The following example reports entropy for four regions of a small lab image.

```python
# Objective: compare entropy at several offsets in an encrypted image.
# Dependencies: Python 3 standard library only.
import math
from collections import Counter
from pathlib import Path

def sample_entropy(path: str, offset: int, length: int = 8192) -> float:
    """Return entropy for one byte range."""
    with Path(path).open("rb") as handle:
        handle.seek(offset)
        data = handle.read(length)
    counts = Counter(data)
    total = len(data) if data else 1
    return -sum((n / total) * math.log2(n / total) for n in counts.values())

for offset in (0, 1048576, 2097152, 3145728):
    print(offset, round(sample_entropy("encrypted.raw", offset), 3))
```

Consistently high values are consistent with encryption or compression. Error handling should catch `OSError`. Validation status: NOT_TESTED.

### 4.8 Preserving the encrypted image

An encrypted image should be stored and hashed like any other image. Decryption must never write into it. The working copy receives a distinct name and hash. The report states both. This separation matters because a decrypted copy can be recreated with a different key or tool. The encrypted image is the preserved evidence.

### 4.9 Documenting a failed decryption

A failed decryption is a fact. The examiner records the tool, version, key source, and error result. The image remains unchanged. A second attempt with another key is a separate event with its own record. A failed attempt does not prove that the volume is unencrypted or that no key exists. It shows that a particular key did not work with a particular tool.

## 5. Advanced: Key Recovery and Reporting

### 5.1 Password recovery limits

A key derived from a password can sometimes be tested against a header. The success rate depends on password strength and available time. Large searches need specialised hardware and a clear legal basis. An examiner should not attempt this outside an authorized procedure. A failed search does not prove that no key exists.

### 5.2 Memory based key recovery

Encryption keys may reside in memory while a volume is mounted. A memory image captured at the right time may contain them. The examiner uses memory forensics tools to locate candidate keys. This is specialist work. See `06-Memory-Forensics/`. A key found in memory supports a statement about system state, not about who used it.

### 5.3 Self encrypting drives

A self encrypting drive encrypts data in the controller. The host sees ciphertext until authentication. The drive may support multiple key slots. An examiner records the model and the observed state. Recovery depends on the authentication method. Chip level access does not bypass the controller easily. See [[Full-Disk-Encryption]].

### 5.4 Decrypted copies and integrity

A decrypted working copy is derived evidence. Its hash is recorded. The examiner analyses that copy and reports findings from it. The original encrypted image remains unchanged. A reader can then tell which findings came from decrypted content. This separation is important because the same image can decrypt differently with a wrong key.

### 5.5 Large scale encrypted evidence

Fleet cases with encrypted devices need careful triage. The examiner records which devices are encrypted before investing analysis time. A manifest tracks key availability and decryption status. Work queues separate images that can be analysed from those that cannot. Automation must not attempt password searches outside policy.

### 5.6 Research and standards

Encryption evolves quickly. Examiners rely on official format documentation, vendor guidance, and professional practice. NIST SP 800-86 from August 2006 is old and should be read as historical guidance. SWGDE and ENFSI publish practice guidance, and DFRWS publishes research. Verify format details against current official documentation.

### 5.7 Training with synthetic encrypted volumes

A learner can create an encrypted volume in a virtual machine, record the password, and image the disk. The exercise shows how the image looks without the key and how a decrypted working copy changes the analysis. Use only synthetic data and disposable disks. Record the password in the lab notes, not in the report. This practice builds intuition for the boundary that encryption creates.

## 6. Common Mistakes and Misconceptions

- Treating high entropy as proof of encryption.
- Assuming a hash of an encrypted image proves readable content.
- Analysing the original image instead of a decrypted working copy.
- Claiming that no key exists because one search failed.
- Ignoring unencrypted boot areas that reveal configuration.
- Reporting missing content as absence of content.
- Blending memory and disk evidence without naming each source.

## 7. How This Note Fits the Module

This note introduces encrypted volumes. [[Full-Disk-Encryption]], [[BitLocker]], and [[LUKS]] cover specific schemes. [[Disk-Forensic-Limitations]] covers the boundaries. [[File-Carving]] and [[Deleted-Data-Recovery]] explain why encryption blocks those methods. Memory key recovery is in `06-Memory-Forensics/`.

## 8. Summary

Encrypted volumes hide content behind a key. The examiner can still observe the outer structure, headers, entropy, and unencrypted areas. Content analysis requires a key and a decrypted working copy. Findings from encrypted evidence must stay at the layer actually observed. Missing content does not mean content never existed. Reports state the format, key status, and limits plainly.

The practice of examining encrypted evidence is a lesson in honesty. A tool output can be perfect and still say little about the case question. The examiner reports what the evidence supports and leaves the rest open. That discipline keeps the work useful when a key appears later.

## Practical Reflections on Encrypted Evidence

Encrypted evidence teaches the limits of a forensic method. A perfect image can be preserved and verified and still reveal almost nothing about content. The examiner should not treat this as failure. Documenting the presence of encryption, its format, and the absence of a key is a useful result. It tells the reader what questions can and cannot be answered from the evidence.

The most important habit is to distinguish layers. Header bytes, outer layout, entropy measurements, and decrypted content are different products. Each supports a different claim. A report that names the layer for each finding lets a reader follow the reasoning. A report that blends them invites a mistaken conclusion about files that were never examined.

Key provenance deserves the same care as evidence provenance. A password provided by a person, a recovery key held by an organisation, and a key recovered from memory have different histories. Each should be recorded. The key is not the evidence. It is a tool that makes a derived copy readable. The copy, not the key, is what the report analyses.

A final point concerns scope creep. An encrypted volume may contain data outside the case question. The examiner applies the same scope limits as with any other volume. A decrypted copy is not a licence to explore everything. Findings outside scope are noted without analysis. This restraint is especially important when decryption makes a large amount of personal data readable at once.

The examiner should also state what the image covered before discussing content. A logical image may omit hidden device areas. A container exported from a cloud platform is not a physical disk. These facts shape what a negative result means. A short scope statement at the start of the report helps a reader interpret everything that follows. It is a small addition that prevents a large misunderstanding about what was and was not examined.

Key handling deserves one more note. A key is a tool for creating a readable copy, not evidence of a person's knowledge. A key found in memory describes a running system. A key from escrow describes an organizational process. A key provided by a user is a statement by that person. Each has its own provenance. The report names the source so a reader can judge what the decryption supports.

## References

- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) - National Institute of Standards and Technology. August 2006. Historical guidance. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) - Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [ENFSI](https://enfsi.eu/) - European Network of Forensic Science Institutes. Accessed 2026-11-27.
- [DFRWS](https://dfrws.org/) - Digital Forensics Research Workshop. Accessed 2026-11-27.
- [NIST SP 800-57, Recommendation for Key Management](https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final) - National Institute of Standards and Technology. Accessed 2026-11-27.
- [The Sleuth Kit Documentation](https://www.sleuthkit.org/sleuthkit/docs.php) - Brian Carrier. Accessed 2026-11-27.
- [Linux dm-crypt documentation](https://gitlab.com/cryptsetup/cryptsetup) - Cryptsetup project. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) - National Institute of Standards and Technology. Accessed 2026-11-27.
