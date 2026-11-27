---
title: Disk Imaging
aliases:
  - Forensic Disk Imaging
  - Bitstream Imaging Workflow
tags:
  - digital-forensics
  - disk-forensics
  - acquisition
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Images and Recovery
difficulty: intermediate
---

# Disk Imaging

> [!info]+ Key idea
>
> Disk imaging is the process of creating a bit-for-bit copy of a storage device while preventing writes to the original. The image becomes evidence, and every later examination runs on a verified working copy of that image.

Disk imaging is the bridge between a physical device and all later analysis. If the image is incomplete or changed, every finding that follows is weakened. The process is therefore governed by strict habits: identify the device, block writes, copy every sector, verify with a hash, and record each step. This note explains those habits and the reasons behind them.

The note follows the five-level structure of the module. It begins with the purpose and products of imaging. It then explains write blocking, acquisition methods, and verification. The forensic sections cover what an image does and does not contain, and how to report limitations. The practical section gives safe commands on prepared images and disposable lab disks. The advanced section covers failing media, encrypted devices, and large scale workflows.

## 1. Fundamentals: What Imaging Produces

### 1.1 Definition and purpose

Disk imaging is the creation of a file that contains the contents of a storage device sector by sector. The copy is called a forensic image or bitstream image. It includes allocated files, deleted remnants, free space, slack space, and boot structures. A logical copy, by contrast, contains only files that the operating system exposes. Imaging exists to preserve the whole logical view of the device before analysis begins.

The purpose is preservation. A device changes when it is used. Booting an operating system writes logs and updates metadata. Mounting a file system may change journal state. An image freezes the state at a known moment so that later work cannot affect it. The examiner works on a copy of the image, not on the device and not on the image itself.

### 1.2 The evidence products

A disk case produces several distinct products. The original evidence is the physical device. The forensic image is the bit-for-bit copy. The working copy is a duplicate of the image used for analysis. Derived evidence includes carved files, extracted records, and parsed structures. Analytical output is the report written by the examiner.

```mermaid
flowchart TD
  A["Original evidence device"] --> B["Write blocked connection"]
  B --> C["Forensic image with hash"]
  C --> D["Verified working copy"]
  D --> E["Derived evidence and reports"]
  C --> F["Hash verification record"]
```

The diagram shows the flow from device to report. The write blocker sits between the device and the imaging tool. The image is hashed and verified. The working copy branches off for analysis. Derived evidence comes from the working copy, never from the original. Each arrow represents a transfer that must be recorded with time, tool, and operator.

### 1.3 Write blocking

A write blocker is hardware or software that prevents write commands from reaching the evidence device. A hardware write blocker sits between the device and the examiner's computer. It allows read commands and blocks write commands. A software write blocker uses operating system settings to mount a device read-only. Hardware blockers are generally preferred because they act below the operating system.

Write blocking matters because many normal actions write to a disk. Connecting a device may update metadata. Mounting a file system may replay a journal. Automatic operating system features may write labels or indexes. A write blocker stops these actions at the interface. See `03-Evidence-Collection/` for the general treatment of write blockers.

### 1.4 Physical and logical acquisition

Physical acquisition copies the device through its logical block interface, sector by sector. It captures everything the device exposes as logical blocks. Logical acquisition copies files and directories through a file system driver. Physical acquisition is the default for forensics because it includes areas that no file system currently uses.

A third method, sometimes called chip level acquisition, reads flash memory directly. It is specialist work and is not routine. An examiner should state which method was used. A logical acquisition cannot support claims about unallocated space because it never read those blocks.

> [!note]+ Observation and interpretation
>
> A verified image supports the statement that the working copy matches the image at the byte level. It does not prove that the image captured every physical area of the device or that the device was collected correctly.

### 1.5 Why images are preferred over logical copies

A logical copy contains only the files that an operating system exposes. It misses deleted files, file system metadata that the driver hides, and data in unallocated space. An image contains those areas because it copies logical blocks directly, without asking the file system for files. This difference decides what an examiner can investigate later.

Consider a case where a file was deleted. A logical copy will not contain it because the file system no longer lists it. An image may contain its old blocks if they have not been overwritten. The examiner can then carve the file from the image. The same logic applies to hidden data in free space. An image is therefore the standard product for forensic work, even when it is larger and slower to create.

### 1.6 The role of the acquisition record

The acquisition record travels with the image. It identifies the device, the collector, the method, the tool, the hash, and the storage location. Without it, an image is a file with no context. A court or manager cannot tell where it came from or whether it was changed. The examiner treats the record as part of the evidence, not as paperwork.

The record also protects the examiner. If a question arises months later about which tool was used, the answer is in the record. If a hash is disputed, the algorithm and value are recorded. If another examiner repeats the work, the record tells them what to expect. Good records turn a technical process into a defensible one.

### 1.7 Image storage and retention

Images are stored on reliable media separate from the evidence device. Access is controlled, and a hash manifest supports periodic integrity checks. A storage system that reports errors should be investigated before it is trusted with an image. Retention rules depend on the case and jurisdiction. The examiner follows the organization's policy and records where each image is held.

A copy of the image may be made for backup. Each copy receives its own identifier and hash record. A reader should be able to tell which copy was analysed. Keeping the primary image read-only and duplicating it for backup prevents accidental modification.

## 2. Technical Internals: The Acquisition Process

### 2.1 Preparation

Before imaging, the examiner records the device identifier, model, serial number, capacity, interface, and condition. The evidence log captures the date, time, timezone, collector, and case identifier. The examiner prepares a destination with enough free space and confirms that the imaging tool is trusted and its version is recorded. A write blocker is tested with a known lab disk before use.

Preparation also includes deciding how to handle the device. A dead acquisition works with the device powered off and connected through a write blocker. A live acquisition reads a running system. The choice affects volatile data and device state. The general order of volatility is covered in `03-Evidence-Collection/`.

### 2.2 The imaging step

The imaging tool reads logical blocks in sequence and writes them into an image file. Most tools compute a cryptographic hash while reading. The tool records read errors and retries according to its configuration. The examiner monitors progress and records any interruption. A failed acquisition is not reused. It is documented and repeated.

```bash
# Purpose: create a raw forensic image of a lab disk with a hash recorded.
# Install: dc3dd or dcfldd forensic imaging tools.
# Privileges: root or sudo required for device access.
# Syntax: sudo dc3dd if=/dev/sdX of=/cases/lab01/evidence.raw hash=sha256
sudo dc3dd if=/dev/sdX of=/cases/lab01/evidence.raw hash=sha256
```

The `if` flag names the source device. The `of` flag names the destination image. The `hash=sha256` option computes a hash during imaging. The destination must be on a separate disk with enough capacity. Expected output includes progress and a final hash. A common error is reversing source and destination, which would destroy evidence. The examiner checks the command before execution. This command is for a disposable lab disk only.

### 2.3 Verification

After imaging, the examiner computes the hash of the source and the image and compares them. A match supports the statement that the copy is byte identical to what the device exposed. The hash value, algorithm, tool, and version are recorded. If the values differ, the image is not accepted. The examiner investigates the cause and reacquires.

A second verification step checks image size against the expected capacity. The number of logical blocks multiplied by the logical block size should equal the image size. A mismatch suggests a partial copy or a container header. See [[Disk-Image-Verification]].

### 2.4 Image formats

The image may be stored in several formats. A raw image contains only disk bytes. The Expert Witness Format, or E01, stores data in chunks with metadata and an optional compressed stream. AFF4 is a newer format with a flexible metadata model. The format affects size, compression, and tool support. The image bytes may be identical across formats, but the container differs. See [[Raw-Images]], [[E01-Expert-Witness-Format]], and [[AFF-and-AFF4-Concepts]].

### 2.5 Working copies

After verification, the examiner creates a working copy. All parsing, carving, and mounting happens on the working copy. The verified image is stored read-only. If a working copy becomes contaminated, it is discarded and a new one is made from the image. This discipline makes the work repeatable. A report states which working copy was analysed and how it was created.

### 2.6 Documentation

The acquisition record includes the device identifier, source, collector, date and time with timezone, method, tool name and version, hash algorithm and value, verification result, storage location, and transfer history. A missing field makes the record harder to defend. The examiner records failures as well as successes. A failed attempt is a fact that belongs in the case record.

### 2.7 Tool trust and validation

An imaging tool must be trusted before it is used on evidence. Trust comes from testing on known lab disks, checking that the output matches independent tools, and keeping the tool version fixed for the case. An examiner should not use an untested tool on evidence simply because it is convenient. A tool error discovered after acquisition may require reimaging, which may not be possible if the device is no longer available.

Validation includes checking that the tool handles the device's logical block size correctly. A tool that assumes 512 byte blocks on a 4Kn device will produce an image with wrong offsets. Testing on a lab image with known structures catches this. The result of the validation is recorded with the tool version. See [[Sector-Size]].

### 2.8 Handling interruptions

An acquisition can be interrupted by power loss, a cable fault, or a software error. The image produced by an interrupted run is incomplete. It must be labelled as such and not used as if it were complete. The examiner records the reason and repeats the acquisition if possible. A partial image may still have limited value if the missing range is known, but it must be described with the gap.

The examiner monitors the process when practical. A progress display and an error log help detect a problem early. Automation can alert the operator when the read rate drops or errors appear. The goal is to know exactly which blocks were captured.

## 3. Forensic Analysis: What an Image Means

### 3.1 What the image contains

A physical image contains the logical blocks that the device exposed at acquisition time. This includes allocated files, deleted remnants, free space, slack space, boot structures, and partition tables. It does not include areas hidden by device firmware, spare flash pages that the controller no longer maps, or data that has already been erased by TRIM.

This boundary is important. An image is a faithful copy of the host view, not a complete physical record. An examiner who says "the image contains everything on the disk" overstates the result. The correct statement is that the image contains every logical block the device exposed.

### 3.2 Supported and unsupported conclusions

| Observation | Supported conclusion | Unsupported conclusion |
|---|---|---|
| Source and image hashes match | The image matches the device's logical view | The device was collected lawfully |
| Image size matches capacity | The acquisition appears complete | No hidden areas exist |
| Working copy hash matches image | The copy was not changed | The image was authentic |
| Read errors logged | Some blocks returned errors | A specific file was lost |

Each row separates a strong technical fact from a broader claim. A matching hash supports integrity, not authenticity or correct collection.

### 3.3 Alternative explanations for read errors

Read errors may result from a damaged sector, a failing controller, a bad connection, or a write blocker issue. On an SSD, an error may reflect remapping. The examiner records the error count and positions. A second acquisition with a different connection may help. If errors persist, the image is labelled partial and the gaps are recorded. No conclusion is drawn about the content of unreadable blocks.

### 3.4 Live versus dead imaging

A live image captures a running system. It may include volatile state that a dead image misses. It also changes the device because the operating system continues to write. A dead image avoids ongoing writes but loses volatile state. Neither is universally better. The choice depends on the case goal and must be documented. A report should state which method was used and what it implies.

### 3.5 Correlation with other records

An image becomes stronger when its acquisition record agrees with other evidence. A device serial number in the log should match the device label. A hash in the manifest should match the image. A time in the log should fit the chain of custody. Agreement supports the record. Disagreement signals an error that must be explained before the image is relied on.

### 3.6 Separate original, image, copy, and output

A common error is to treat the image and the working copy as interchangeable. They have different roles. The image is the preserved product. The working copy is the one that may be changed by analysis. Derived evidence, such as a carved file, is a third product with its own integrity status. Analytical output, such as a report, is a fourth.

When a carved file is extracted, its hash is recorded. The report states the image that it came from and the offset. A reader can then trace it back. If the working copy was contaminated, the examiner returns to the verified image and makes a new copy. This separation keeps a mistake in one product from affecting the others.

### 3.7 The limits of verification

Verification with a hash is powerful but narrow. It shows that two byte sequences match. It does not show that the right device was imaged, that the collection was lawful, or that the device had not changed before acquisition. A fresh device and a wiped device both hash cleanly. The examiner states what verification established and stops there. Any broader claim needs independent evidence.

### 3.8 Time and the state of the device

The image reflects the device at a moment. After that moment, the device may change. An examiner who images a running system captures its state at that instant, including whatever writes had completed. A second image taken later may differ. The report states the acquisition time and timezone. A reader can then decide how the state fits the timeline of the case.

## 4. Practical Implementation: Imaging on a Lab Image

### 4.1 Lab only rule

Every command below assumes a prepared image or a disposable lab disk. Never image a device that holds real data. Never reverse source and destination. Write output to a separate working directory.

> [!warning]+ Safety boundary
>
> A reversed `if` and `of` in an imaging command can overwrite the evidence. Read the command twice and confirm device paths before execution.

### 4.2 Verifying a raw image

The `sha256sum` command computes a hash. It is read-only on the image.

```bash
# Purpose: compute and display the SHA-256 hash of a lab image.
# Install: coreutils provides sha256sum.
# Syntax: sha256sum <image>
sha256sum /cases/lab01/evidence.raw
```

Expected output is a hash followed by the file path. Interpretation compares it with the value in the acquisition record. A common error is hashing a working copy instead of the image. The limitation is that a hash detects change, not incorrect collection.

### 4.3 Checking image size

The `stat` command reports exact byte size. It is read-only.

```bash
# Purpose: report the exact byte size of a lab image.
# Install: coreutils provides stat.
# Syntax: stat -c '%s' <image>
stat -c '%s' /cases/lab01/evidence.raw
```

Expected output is a decimal byte count. Interpretation compares it with reported device capacity multiplied by logical block size. A common error is comparing decimal capacity with binary capacity. The limitation is that a container format adds header bytes.

### 4.4 A Python image integrity checker

This example hashes an image in chunks and reports the value. It is read-only.

```python
# Objective: compute a SHA-256 hash of a raw image in chunks.
# Dependencies: Python 3 standard library only.
# Install: use the system Python 3 package.
import hashlib
from pathlib import Path

def hash_image(path: str) -> str:
    """Return the SHA-256 hex digest of a file."""
    digest = hashlib.sha256()
    with Path(path).open("rb") as handle:
        for chunk in iter(lambda: handle.read(1024 * 1024), b""):
            digest.update(chunk)
    return digest.hexdigest()

print(hash_image("/cases/lab01/evidence.raw"))
```

The function reads one mebibyte at a time, which avoids loading a large image into memory. Error handling should catch `FileNotFoundError` and `OSError`. The evidence-integrity implication is that the file is opened read only. Validation status: NOT_TESTED.

### 4.5 PowerShell hash check

On a lab Windows system, PowerShell can hash an image read-only.

```powershell
# Purpose: compute a SHA-256 hash of a lab image file.
# Install: built into modern Windows PowerShell.
Get-FileHash -Algorithm SHA256 .\evidence.raw
```

Expected output is a hash and path. Interpretation compares with the acquisition record. A common error is hashing a mounted volume rather than the image file. The limitation is that the hash covers only the stored file.

## 5. Advanced: Difficult Acquisition Cases

### 5.1 Failing media

A failing disk may return read errors or become unreadable during imaging. The examiner limits retries, uses a tool that logs errors, and records each attempt. A common approach is to image clean areas first and then attempt difficult blocks with controlled settings. The error log becomes part of the case record. A partial image is labelled clearly. This work belongs to a trained operator with spare hardware.

### 5.2 Encrypted devices

A self encrypting drive may return encrypted bytes without the key. The image still preserves those bytes, but analysis is limited. Some devices have a small unencrypted boot area. The examiner records the presence of encryption and does not claim to have read file content. See [[Encrypted-Volumes]] and [[Full-Disk-Encryption]].

### 5.3 SSD state and timing

An SSD may change internally while connected. TRIM and garbage collection can erase deleted data. The examiner images promptly and records whether the device was live. A clean shutdown before imaging may allow maintenance to finish, which can reduce deleted data. The choice is documented. See [[SSD-TRIM]] and [[Garbage-Collection]].

### 5.4 Large scale imaging

Fleet acquisitions require strict tracking. Each device needs an identifier, a write blocked connection, an image, a hash, and a record of storage location. Automation helps but must log tool versions and per device results. A queue that tracks every device prevents omissions. Images are stored on media separate from the devices. Verification happens before a device is returned to service.

### 5.5 Research and standards

Imaging practice is supported by professional guidance and research. NIST SP 800-86 from August 2006 is old and should be read as historical guidance. SWGDE and ENFSI publish practice guidance, and DFRWS publishes research. Trusted image sets from NIST CFReDS and Digital Corpora let learners practise. Verify dataset licensing before use.

### 5.6 Reporting the acquisition

A report should state the device identifier, the method, the tool and version, the hash algorithm and value, the verification result, and any errors. It should state that analysis was performed on a working copy. It should not claim that the image proves authenticity. This short section lets another examiner judge the reliability of everything that follows.

### 5.7 Imaging virtual and cloud storage

A virtual disk can be imaged by copying its file while the virtual machine is off. The image then represents the virtual disk's logical blocks, not the physical host blocks. A snapshot taken from a running virtual machine may include memory state and may differ from a powered off copy. The examiner records the method.

Cloud volumes are usually acquired through a provider export or a snapshot. The examiner does not control the physical device and cannot use a write blocker. The provider's process becomes part of the evidence chain. The report states that the image came from an export and names the platform and API used. Claims about physical storage are not supported by such an image.

## 6. Common Mistakes and Misconceptions

- Reversing source and destination in an imaging command.
- Imaging evidence without a write blocker.
- Analysing the image instead of a working copy.
- Treating a matching hash as proof of authenticity.
- Ignoring read errors or failing to log them.
- Assuming an image captures hidden firmware areas.
- Forgetting to record tool versions and timezones.

## 7. How This Note Fits the Module

This note explains imaging. [[Bitstream-Images]], [[Raw-Images]], [[E01-Expert-Witness-Format]], and [[AFF-and-AFF4-Concepts]] cover formats. [[Disk-Image-Verification]] covers integrity checks. [[Deleted-Data-Recovery]] and [[File-Carving]] use the image. [[Disk-Forensic-Limitations]] covers the boundaries. Acquisition workflow is in `03-Evidence-Collection/`.

## 8. Summary

Disk imaging creates a bit-for-bit copy of the logical view of a device. The original is protected by a write blocker, the image is hashed and verified, and all analysis happens on a working copy. The image includes free space, slack space, and deleted remnants that a logical copy would miss. It does not include firmware hidden areas or data already erased. The examiner records every step, labels partial images, and states the limits of a hash. Careful imaging makes every later finding reproducible.

## Practical Reflections on Imaging

A final consideration is the human factor. The most careful imaging procedure fails if the operator rushes the documentation. A missing device identifier, an unrecorded timezone, or an unlogged tool version can weaken an otherwise perfect image. The examiner should slow down at the points where facts are recorded. Those few minutes protect many hours of analysis. Imaging is not only a technical task. It is a record keeping task performed under time pressure, and the record is what makes the technical result useful.

The choice between live and dead acquisition deserves the same care. A live image may preserve volatile state that disappears on shutdown. A dead image avoids writes from a running operating system. Neither is universally right. The examiner states the goal, chooses the method, and records the reason. A reader can then understand why the image looks the way it does. This transparency is more valuable than a claim that one method is always best.

## References

- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) - National Institute of Standards and Technology. August 2006. Historical guidance. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) - Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [ENFSI](https://enfsi.eu/) - European Network of Forensic Science Institutes. Accessed 2026-11-27.
- [DFRWS](https://dfrws.org/) - Digital Forensics Research Workshop. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) - National Institute of Standards and Technology. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) - Digital Corpora Project. Accessed 2026-11-27.
- [dc3dd documentation](https://SourceForge.net/p/dc3dd/) - dc3dd project. Accessed 2026-11-27.
- [The Sleuth Kit Documentation](https://www.sleuthkit.org/sleuthkit/docs.php) - Brian Carrier. Accessed 2026-11-27.
