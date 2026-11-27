---
title: Encrypted Volume Scenario Lab
aliases:
  - LUKS Encrypted Volume Lab
tags:
  - digital-forensics
  - disk-forensics
  - lab
  - encryption
type: lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: disk-forensics
difficulty: advanced
---

# Encrypted Volume Scenario Lab

> [!info]+ Key idea
>
> Encryption changes what an examiner can observe. An encrypted volume may still reveal its container and metadata outside the encrypted region, but file content and names inside remain unavailable without a valid key.

## Lab Title

Encrypted Volume Scenario Lab, Module 04 Lab 7. This lab compares an unencrypted image with a Linux Unified Key Setup (LUKS) encrypted image prepared by the learner.


## Objective

The objective of this lab is to practice encrypted volume scenario on a prepared evidence set. The learner applies the documented procedure, records each step, and explains what the result supports. Completion requires the expected evidence artifacts and a written statement of limitations.

## Difficulty

Advanced. The learner should understand partitions and hashing. Familiarity with [[Disk-Metadata-Lab]] is useful. No cryptography background is required beyond the basics of keys and passphrases.

## Estimated Completion Time

100 to 130 minutes. Includes image creation, encryption with a known passphrase, analysis of both images, and a limitation report.

## Learning Objectives

After finishing this lab, the learner can:

1. Explain what encryption hides and what it leaves visible.
2. Create a LUKS volume on disposable media with a known passphrase.
3. Detect a LUKS header from raw bytes and with `cryptsetup` in read-only mode.
4. Compare entropy and signature behavior between encrypted and plain images.
5. Open an encrypted volume only with a known key, on a working copy.
6. Document what can and cannot be concluded from an encrypted container.
7. Explain why encryption does not prove malicious intent.


## Prerequisites

Basic storage concepts and partition structure. Read `[[Storage-Device-Fundamentals]]` and `[[MBR]]` before starting.

## Background Scenario

Two synthetic images arrive in a training case. One holds plain files. The other holds a LUKS container protected by a passphrase supplied by the owner for the exercise. The examiner must describe both images, explain the limits of the analysis, and avoid treating encryption itself as evidence of wrongdoing.

> [!warning]+ Authorized environment only
>
> Create and examine only your own disposable encrypted images. Use only a passphrase you generated for this lab. Do not attempt to access encrypted volumes that belong to others. Do not use this lab to bypass access controls.

The scenario is fictional. The passphrase is synthetic and is stored in the lab record only for this exercise.

## Evidence Description

The evidence is two 128 MiB raw images. Image P contains an ext4 file system with synthetic text files. Image E contains a LUKS header followed by encrypted data holding the same synthetic text files. Both images have a GPT partition table so container metadata can be compared.

No real personal data, credentials, or confidential material appears in either image.

## Evidence Identifiers

| Identifier | Example value (illustrative) | Purpose |
|---|---|---|
| Case number | `LAB-04-ENC-2026-001` | Groups records |
| Plain image | `ENC-PLAIN.dd` | Names the unencrypted image |
| Encrypted image | `ENC-LUKS.dd` | Names the encrypted image |
| Passphrase record | `lab-passphrase.txt` | Stores the synthetic key for this lab |
| Working copies | `ENC-PLAIN-work.dd`, `ENC-LUKS-work.dd` | Names examined copies |
| Examiner | Learner initials | Records the operator |
| Analysis time | Local time with timezone | Places analysis in time |

Store the synthetic passphrase in the lab record, not inside the image. Treat it as a lab artifact, not as evidence.

## Authorization and Scope

The authorization covers the two synthetic images and their working copies. The examiner may read all bytes. The examiner may open the encrypted container only on a working copy and only with the supplied passphrase. The examiner may not attempt to recover a passphrase by guessing or by using password-cracking tools. The examiner may not write to either original image.

The examination question is: what is observable in each image, and how does encryption change the forensic conclusions? The lab does not investigate who set the passphrase or why encryption was used.

## Required Software

- Linux host with `cryptsetup` for LUKS operations.
- `dmsetup` for device-mapper inspection.
- `xxd`, `file`, `sha256sum`, and `dd`.
- `python3` with the standard library for an entropy check.
- `blkid` and `sgdisk` for container metadata.

All tools are open source and available in common distributions. No commercial license is required.

## Tool Versions

```bash
cryptsetup --version
dmsetup version
blkid -V
python3 --version
```

Purpose: record versions. Expected output is version information. Write it into `encryption-record/tools.txt`. LUKS header formats and default parameters change between releases, so version data is essential for reproducibility.

## Lab Architecture

The two images follow parallel paths. Only the encrypted path has a decryption step, and that step uses a known key on a copy.

```mermaid
flowchart TD
  A["Create two synthetic images"] --> B["Plain image analysis"]
  A --> C["Encrypt second image with LUKS"]
  C --> D["Detect LUKS header"]
  D --> E["Container metadata only"]
  E --> F["Open with known passphrase on copy"]
  F --> G["Analyze decrypted volume"]
  B --> H["Compare observations and limits"]
  G --> H
```

The arrow from header detection to container metadata shows that the examiner can still describe the container. The decryption step requires a key. If no key is available, the path stops at container metadata. That stop is a legitimate forensic result, not a failure.

## Dataset Source

The dataset is generated by the learner. Create text files with synthetic sentences, then write them into both a plain ext4 volume and a LUKS container. No external dataset is required.

For further practice, a learner may use public training images from Digital Corpora at `https://digitalcorpora.org/` after checking the current license and terms. This lab does not depend on that source.

## Dataset Licensing Information

The generated images and files are original synthetic material. The learner may release them under CC0 1.0 Universal for this exercise. Third-party images keep their own licenses. Record source and license for any downloaded material. Do not redistribute encrypted third-party images that may contain unknown content.

## Setup Instructions

1. Create `case-LAB-04-ENC-2026-001` with `images`, `working`, `encryption-record`, and `output` directories.
2. Create two 128 MiB sparse files with GPT partition tables and one data partition each.
3. Format the partition in the plain image with ext4 and write the synthetic files into it.
4. On the second image, create a LUKS container in the data partition with `cryptsetup luksFormat`. Use a synthetic passphrase generated for this lab and store it in `lab-passphrase.txt`.
5. Open the container with `cryptsetup luksOpen` on a loop device, format the mapped device with ext4, and copy the same synthetic files into it.
6. Close the container and unmount all loop devices.
7. Acquire raw images of both files into `images/` and set them read-only.
8. Copy both images into `working/`.
9. Record the LUKS version and cipher details from `cryptsetup luksDump` during creation, not during evidence analysis.

> [!important]+ Known key only
>
> The passphrase in this lab is created by the learner and supplied in the lab record. Never attempt to derive, guess, or brute-force a passphrase for any other volume. Encryption may be lawful and ordinary.


## Safety Requirements

Use the isolated lab network and the supplied synthetic evidence. Do not connect the lab to a production network. Do not run commands on the host or on a device that contains private data. Keep the original evidence read-only and analyze only the verified working copy. Replace placeholder paths, hashes and versions with values observed in your lab. Confirm the exact device path before any imaging command. Never image the host disk.

## Evidence Preservation Instructions

Set both original images read-only. Analyze only working copies. Opening a LUKS container with `luksOpen` creates a device-mapper mapping; it does not modify the image header when used normally, but it is still an action that must be recorded with a timestamp and command.

Do not write to the mapped device while examining the encrypted volume for the first time. If a file-system check or recovery action is needed, use a further copy of the decrypted view. Keep the mapping name unique to avoid conflicts with other labs.

Record the passphrase handling separately from evidence records. Note who knew it, when it was supplied, and how it was stored. A key is not part of the evidence image.

## Step-by-Step Procedure

1. Confirm both original images are read-only and hashed.
2. Inspect the plain image with `blkid` and record labels and identifiers.
3. Inspect the encrypted image with `blkid` and note that no ext4 identifier appears inside the partition.
4. Inspect raw bytes at the start of the encrypted partition with `xxd`. The ASCII marker `LUKS` should appear.
5. Run `cryptsetup isLuks` and `cryptsetup luksDump` on a working copy and record the version, cipher, key slots, and UUID.
6. Measure byte entropy over a sample of each partition with a Python script.
7. Open the encrypted working copy with the known passphrase.
8. Examine the decrypted volume with `blkid` and `fsstat`.
9. Compare the file lists from the plain image and the decrypted volume.
10. Close the mapping and write a report separating observation, interpretation, and limitation.

## Commands and Code

Commands below are illustrative and not executed for this document. Validation status: NOT_TESTED.

```bash
# Create a LUKS container on a disposable image partition
sudo cryptsetup luksFormat --type luks2 images/enc-part.dd
```

Purpose: initialize a LUKS container. `--type luks2` selects the LUKS version 2 format. The command prompts for confirmation and a passphrase. Expected output is a warning and confirmation prompt on first use. Use only a passphrase created for this lab. A "device is busy" error means the target is mounted; unmount it first.

```bash
# Open the container with the known passphrase
sudo cryptsetup luksOpen images/ENC-LUKS-work.dd lab0401
```

Purpose: map the encrypted volume to `/dev/mapper/lab0401` so the file system can be read. Expected output may be empty on success. A "No key available with this passphrase" result means the key is wrong; do not repeat with guessed keys in this lab.

```bash
# Show container metadata read-only
cryptsetup luksDump images/ENC-LUKS-work.dd
```

Purpose: display the LUKS header without unlocking. Expected output includes version, UUID, cipher name, key mode, and key slot status. Record these fields. The header is outside the encrypted payload and is visible to an examiner.

```bash
# Test whether a file or device is LUKS
cryptsetup isLuks images/ENC-LUKS-work.dd
echo $?
```

Purpose: check for a LUKS header. Exit status 0 means LUKS was detected; 1 means it was not. Expected output is the status number. This is a detection step, not an access step.

```bash
# Inspect raw bytes for the LUKS marker
xxd -l 64 images/ENC-LUKS-work.dd
```

Purpose: view the start of the container. The ASCII string `LUKS` appears in the header. Expected output is a short hex dump with the marker visible in the text column. An all-zero dump means the offset is wrong or the container is not at the start of the image.

```bash
# Close the mapping when finished
sudo cryptsetup luksClose lab0401
```

Purpose: remove the device-mapper mapping. Expected output is none. A "device is busy" error means a mount or process still uses it; unmount first.

The entropy script samples byte distribution. High entropy is consistent with encryption but is not proof of it.

```python
# Estimate Shannon entropy over the first megabyte of each partition. NOT_TESTED.
import math
from collections import Counter
from pathlib import Path

def entropy(path: Path, limit: int = 1024 * 1024) -> float:
    data = path.read_bytes()[:limit]
    counts = Counter(data)
    total = len(data)
    value = 0.0
    for count in counts.values():
        probability = count / total
        value -= probability * math.log2(probability)
    return value

for name in ("ENC-PLAIN-work.dd", "ENC-LUKS-work.dd"):
    print(name, round(entropy(Path("working") / name), 3))
```

Objective: compare byte randomness between two images. Dependencies: Python 3 standard library. Installation: system Python. Structure: a function counts byte values, computes Shannon entropy in bits per byte, and prints a rounded value. Key function: `math.log2` computes base-two logarithms. Execution: run from the case directory. Expected output: two numbers, with the encrypted image usually closer to 8.0. Error handling: an empty file causes division by zero; check file size first. Evidence integrity: input opens read-only. Limitations: entropy is a heuristic. Compressed files, random data, and some media also show high entropy. Low entropy does not prove the absence of encryption.

## Expected Output

The learner should see the `LUKS` marker, a LUKS header with version and cipher details, high entropy for the encrypted partition, and readable files after opening with the known passphrase. Illustrative values only, not captured output:

```text
LUKS header detected: yes
Version: 2
Cipher: aes-xts-plain64
Entropy plain: 4.1 bits/byte
Entropy encrypted: 7.9 bits/byte
```

Do not treat these numbers as measurements from your host. Record actual output and label untested values as illustrative.

## Technical Explanation

Full-disk or full-partition encryption transforms plaintext into data that appears random without a key. LUKS stores a header at the start of the container. The header describes the version, cipher, key derivation parameters, and key slots. The key slots hold encrypted copies of the master key. The master key decrypts the payload.

The header is not itself encrypted. An examiner can often detect a LUKS container, read its version, and see which key slots are used without knowing a passphrase. That information is metadata about the container. It does not reveal file names or content inside the encrypted region.

Entropy measures uncertainty in byte values. Random-looking encrypted data approaches eight bits per byte. Plain text and structured files are usually lower. Entropy is a screening signal, not a classification. Compressed archives and media files can also show high entropy.

Opening a LUKS container with a valid passphrase creates a device-mapper mapping. The mapping presents decrypted blocks to the operating system. File-system tools can then read the volume normally. The decrypted view is derived evidence. It must be documented as such and should be created from a working copy.

Encryption is common and lawful. It protects data at rest. Its presence does not prove concealment, obstruction, or wrongdoing. A forensic report should state that encryption limits the analysis and that no conclusion about intent follows from the technology alone.

If no key is available, the examiner stops at the container level. The honest report lists the container metadata, the detection method, and the unavailable content. It does not claim that the volume is empty or that it holds evidence. Absence of readable files is not evidence of absence.

## Evidence Interpretation

Observation: the encrypted image contains a LUKS header. Interpretation: a standard encrypted container is present. Supported conclusion: content in the payload cannot be read without a key. Unsupported conclusion: the container was created to hide evidence.

Observation: entropy is higher in the encrypted image. Interpretation: byte distribution is closer to random. Supported conclusion: the result is consistent with encryption. Alternative explanation: the partition may hold compressed or random data. The LUKS header resolves that ambiguity in this lab.

Observation: `cryptsetup luksDump` shows two key slots, one active. Interpretation: two slots exist and one holds a key. Supported conclusion: the container is configured with at least one usable key. Unsupported conclusion: only one person knows the passphrase. Keys can be shared, stored, or escrowed.

Observation: after opening, the file list matches the plain image. Interpretation: the known passphrase unlocked the expected content. Supported conclusion: the decrypted view corresponds to the synthetic dataset. Unsupported conclusion: the key belongs to a particular person.

Observation: the plain image shows a file-system UUID but the encrypted partition does not. Interpretation: the file-system superblock is inside the encrypted region. Supported conclusion: file-system metadata is hidden until unlock.

## Alternative Explanations

A LUKS header can be copied to another disk. Detection therefore does not prove that the header was generated on that physical device.

A container can be unlocked by a recovery key, an escrowed key, or a key held by an organization. Access with a key does not identify who supplied it. Record how the key was obtained.

A high-entropy region can be unused space filled with random data by a privacy tool that does not encrypt a file system. Entropy alone cannot distinguish these cases.

A failed unlock with the lab passphrase might come from a damaged header, a wrong key, or a header backed up elsewhere. Do not loop attempts. Record the result and stop, as required by the scope.

## Validation Procedure

1. Confirm both original images are read-only and hashes are unchanged.
2. Confirm `cryptsetup isLuks` agrees with the raw `LUKS` marker inspection.
3. Confirm `luksDump` fields were recorded before any unlock attempt.
4. Confirm the mapping was created from a working copy, not an original.
5. Confirm the entropy script read only the first megabyte and did not write output.
6. Confirm the decrypted file list matches the known synthetic dataset.
7. Confirm the mapping was closed at the end.
8. Confirm the report states that encryption does not imply intent.


## Verification

Verify the evidence identifier, source hash, acquisition method and tool version before analysis. Recalculate the working-copy hash and compare it with the recorded value. Confirm that output artifacts were written to the working directory and not to the evidence image. Record each command and its observed output. A successful lab produces the expected output and a consistent evidence trail.

## Limitations

This lab uses LUKS2 on a synthetic image. BitLocker (Microsoft Windows full-disk encryption), FileVault (Apple macOS encryption), and APFS encryption have different structures and limitations. Hardware-backed keys and secure enclaves are not covered.

The lab uses a known passphrase. Real cases often lack a key. The analysis path then stops at container metadata. The lab does not cover key recovery, password cracking, or evasion of access controls.

Entropy is a heuristic and can mislead. The small image size makes the sample fast but not representative of a large disk.

The decrypted view is derived evidence. It must not be treated as the original encrypted image. Any hash of the decrypted volume describes the decrypted view only.


## Troubleshooting

If the device path is wrong, stop before running any imaging command. A short image usually means a read error; record it and acquire again into a new file. A hash mismatch invalidates the working copy.

## Cleanup Instructions

1. Unmount any file system on the mapped device.
2. Close the LUKS mapping with `cryptsetup luksClose`.
3. Detach all loop devices.
4. Confirm both original images are read-only and unchanged.
5. Delete the synthetic passphrase file when the lab is closed, or store it according to lab policy.
6. Keep the analysis report in `encryption-record/`.
7. Record cleanup date and performer.

## Review Questions

1. Which LUKS fields are visible without a key?
2. Why is high entropy not proof of encryption?
3. What is the decrypted view, and why is it derived evidence?
4. What can be concluded when no key is available?
5. Why does encryption not prove malicious intent?
6. Why must the mapping be created from a working copy?

## References

- [cryptsetup LUKS documentation](https://gitlab.com/cryptsetup/cryptsetup/-/wikis/home) — cryptsetup project. Accessed 2026-11-27.
- [LUKS2 on-disk format specification](https://gitlab.com/cryptsetup/LUKS2-docs) — cryptsetup project. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [NIST SP 800-101 Rev. 1, Guidelines on Mobile Device Forensics](https://csrc.nist.gov/pubs/sp/800/101/r1/final) — NIST. May 2014. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
- [The Sleuth Kit documentation](https://www.sleuthkit.org/sleuthkit/docs.php) — The Sleuth Kit community. Accessed 2026-11-27.
