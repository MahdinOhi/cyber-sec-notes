---
title: Disk Image Creation Lab
aliases:
  - Forensic Disk Imaging Lab
tags:
  - digital-forensics
  - disk-forensics
  - lab
  - imaging
type: lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: disk-forensics
difficulty: intermediate
---

# Disk Image Creation Lab

> [!info]+ Key idea
>
> A forensic disk image is a bit-for-bit copy of a storage device. Create the image from a write-protected source, record the tool and hash, and never write to the original media.

## Lab Title

Disk Image Creation Lab, Module 04 Lab 1. This lab produces a verified raw forensic image of a disposable storage device or a loopback file that stands in for one.


## Objective

The objective of this lab is to practice disk image creation on a prepared evidence set. The learner applies the documented procedure, records each step, and explains what the result supports. Completion requires the expected evidence artifacts and a written statement of limitations.

## Difficulty

Intermediate. The learner needs basic Linux command-line skills and a working understanding of hexadecimal notation. No prior imaging experience is required.

## Estimated Completion Time

90 to 120 minutes for the first run. This includes setup, acquisition, hashing, documentation, and review. A repeat run on prepared media takes about 45 minutes.

## Learning Objectives

After finishing this lab, the learner can:

1. Explain why a bitstream image differs from a file copy.
2. Prepare disposable media with synthetic data without touching original evidence.
3. Acquire a raw image using a documented, read-only workflow.
4. Calculate and record cryptographic hashes of the source and the image.
5. Maintain separation between original media, forensic image, and working copy.
6. Write an acquisition record that another examiner can review.
7. State what a matching hash does and does not prove.


## Prerequisites

Basic storage concepts and partition structure. Read `[[Storage-Device-Fundamentals]]` and `[[MBR]]` before starting.

## Background Scenario

A small organization suspects that a workstation used by a volunteer administrator contains files that were deleted during an incident. The organization owns the workstation and the disk. A written authorization names the disk serializer and permits imaging. The examiner must produce one forensic image that can be analyzed later without ever modifying the source disk.

> [!warning]+ Authorized environment only
>
> Perform this lab only on media that you own or media for which you hold written permission. Never image a disk that belongs to another person without explicit authorization. Do not use this lab on a production system.

The scenario is fictional. All names, identifiers, and data in this lab are synthetic. No real personal information appears anywhere in the exercise.

## Evidence Description

The evidence is a small storage device. It may be a USB flash drive of at least 4 GB or a loopback file created on the lab host. The device contains a single partition with a synthetic File Allocation Table (FAT) or Extended File System version 4 (ext4) file system. Synthetic text files, a small bitmap image, and one deliberately deleted file are placed on the device before acquisition.

The device is disposable. That means it holds no data of value outside the lab. The device is not the only copy of anything important. The examiner may read it many times and may overwrite it during cleanup.

## Evidence Identifiers

Assign identifiers before touching the device. Use the following scheme:

| Identifier | Example value (illustrative) | Purpose |
|---|---|---|
| Case number | `LAB-04-IMG-2026-001` | Links all records to this exercise |
| Evidence item | `EVD-01` | Names the physical or virtual device |
| Source identifier | Serial number from the device label, or loopback filename | Distinguishes this device from others |
| Image identifier | `IMG-01-RAW` | Names the acquired image file |
| Working copy identifier | `WORK-01` | Names the copy used for examination |
| Examiner | Learner name or initials | Records who handled the evidence |
| Acquisition date and time | Local time with timezone offset | Places the acquisition in time |

Record the real values in a text file inside the case directory. The example values above are illustrative only. Do not copy them into a real report.

## Authorization and Scope

The scope is limited to the disposable device named in the case record. The examiner may read every block of that device. The examiner may not write to the device. The examiner may not image any other device connected to the lab host. The examiner may not connect the device to a network share or copy data from it to a cloud service.

A written authorization statement must exist before the lab starts. The statement names the device, the owner, the examiner, the permitted actions, and the date range. For a personal lab, the learner writes a short statement that declares ownership of the media and permission to image it.

The examination question is narrow: produce a complete, verifiable image and document the acquisition. This lab does not analyze file-system artifacts in depth. Analysis belongs to later labs such as [[File-Carving-Lab]] and [[Deleted-File-Recovery-Lab]].

## Required Software

Install the following on a Linux lab host. A virtual machine is acceptable.

- A Linux distribution with the `coreutils` package, which supplies `dd`.
- `dcfldd` or `dc3dd`, optional forensic variants of `dd` that can hash while imaging.
- `sha256sum` from `coreutils`, or `openssl dgst -sha256`.
- `fdisk` or `lsblk` for device enumeration.
- A text editor such as `nano` or `vim`.
- A separate destination disk with more free space than the source device.

Installation commands appear in the Commands and Code section. All packages are common in distribution repositories. No commercial license is required for this lab.

## Tool Versions

Record the exact version of every tool on the day of the lab. Do not rely on remembered versions. Example commands appear below. The output shown is illustrative and must be replaced with real output from the lab host.

- `dd --version` reports the coreutils version.
- `dcfldd -V` or `dcfldd --version` reports the forensic variant version.
- `sha256sum --version` reports the hash tool version.
- `uname -a` reports the kernel and host details.

Write each result into the acquisition record. A version string is part of reproducibility. If a tool later changes behavior, the record explains why two acquisitions differ.

## Lab Architecture

The workflow has four stages. The source device stays read-only throughout. The image is created on a separate destination disk. A working copy is derived from the image, and all examination happens on that copy.

```mermaid
flowchart TD
  A["Identify and record source device"] --> B["Verify no writes to source"]
  B --> C["Acquire raw image with dd"]
  C --> D["Hash source and image"]
  D --> E{"Hashes match"}
  E -->|No| F["Record failure and reacquire"]
  E -->|Yes| G["Store verified image"]
  G --> H["Derive working copy"]
  H --> I["Analyze working copy only"]
```

The diagram shows a one-way flow. Nothing points back to the source device. That design prevents accidental writes. The decision node checks integrity before the image enters storage. If hashes differ, the examiner repeats acquisition and investigates the cause. The examiner never "fixes" a mismatched image by editing it.

## Dataset Source

The primary dataset is generated by the learner. Create it on the disposable device with ordinary file operations. The dataset contains only synthetic strings and a generated bitmap. No third-party data is required.

For additional practice, the learner may download a public test image from the NIST Computer Forensics Reference Data Sets (CFReDS) project at `https://www.cfreds.nist.gov/`. Verify the current terms and license on that official page before download. Do not assume that a public download is redistributable. This lab does not depend on that external dataset.

## Dataset Licensing Information

The learner-generated dataset is original synthetic material. The learner creates it and may state that it is released under CC0 1.0 Universal, a public-domain dedication, for the purpose of this exercise. That statement applies only to the data the learner creates.

Third-party datasets keep their own licenses. If the learner uses a NIST CFReDS image, the learner must read and follow the terms published by NIST on the official site. Do not republish third-party images as your own work. Do not mix licensed datasets into the learner-generated case without recording the source and license of each item.

## Setup Instructions

1. Create a case directory on the destination disk. Use a clear name such as `case-LAB-04-IMG-2026-001`.
2. Inside it, create four subdirectories: `original-record`, `images`, `working`, and `output`.
3. Insert the disposable USB device. Do not mount it for writing.
4. Identify the device path with `lsblk`. The path usually looks like `/dev/sdb`. Confirm the size and model match the labeled device.
5. If using a loopback file instead of physical media, create a sparse file of 256 MiB with `truncate -s 256M ~/case/loop-01.img`, attach it with `losetup -fP`, and use the resulting `/dev/loopN` path as the source.
6. Write synthetic files to the device only if you are creating the dataset yourself. Mount it read-write during dataset creation, then unmount it before acquisition. Never mount the source read-write after acquisition begins.
7. Record the device path, size, model, and serial in `original-record/source.txt`.

> [!important]+ Confirm the device path twice
>
> Imaging the wrong device can destroy data. Compare the size, model, and serial of the target path with the physical device before running any imaging command. On a loopback file, confirm the filename and size.


## Safety Requirements

Use the isolated lab network and the supplied synthetic evidence. Do not connect the lab to a production network. Do not run commands on the host or on a device that contains private data. Keep the original evidence read-only and analyze only the verified working copy. Replace placeholder paths, hashes and versions with values observed in your lab. Confirm the exact device path before any imaging command. Never image the host disk.

## Evidence Preservation Instructions

Preserve the source before acquisition. Keep the device disconnected from networks. Do not open files from it. Do not run file-system repair tools on it. Do not mount it read-write.

Record the source hash before imaging if the device is a file. For physical media, the destination image hash is the practical integrity record, because reading a physical device through an operating system does not always produce a stable whole-device hash on every platform. Note that limitation in the record.

Store the image on a separate disk. Set the image file to read-only after acquisition with `chmod 444`. Keep the original device in a static bag or a safe location. Log every person who handles either item.

Separate the four categories of data at all times:

- Original evidence: the physical device or loopback file.
- Forensic image: the bitstream copy in `images/`.
- Working copy: a duplicate in `working/` used for examination.
- Analytical output: reports and extracted files in `output/`.

Never analyze the original. Never edit the forensic image. Use the working copy for every tool that writes temporary data.

## Step-by-Step Procedure

1. Create the case directory structure described in Setup Instructions.
2. Record tool versions and host details in `original-record/tools.txt`.
3. Enumerate devices with `lsblk -o NAME,SIZE,MODEL,SERIAL`. Copy the output into the record.
4. Verify the source is unmounted. Run `findmnt` and confirm no mount point references the source path.
5. Calculate a preliminary hash of the source file if the source is a loopback file. Record the value.
6. Acquire the image with `dd`, using a block size of 4 MiB and the `noerror` and `sync` options. Direct output to `images/IMG-01-RAW.dd`.
7. When acquisition finishes, calculate the SHA-256 hash of the image.
8. Compare the source hash and image hash. For a loopback file they should match. Record the comparison result.
9. Set the image file read-only.
10. Create a working copy from the image with `cp --reflink=auto` or a plain `cp` if reflink is unavailable. Hash the working copy and record it.
11. Write the acquisition record with the evidence identifier, source, collector, date, time, timezone, method, tool, version, hash algorithm, hash value, verification status, and storage location.
12. Review the record for missing fields before closing the case.

## Commands and Code

The following commands are illustrative. They have not been run on the lab host for this document. Validation status: NOT_TESTED. Replace device paths with the real path confirmed on your system.

```bash
# Install optional forensic imaging tools on Debian or Ubuntu
sudo apt-get update
sudo apt-get install -y coreutils dcfldd fdisk
```

Purpose: install the imaging and hashing utilities. Installation requires administrative privileges. Syntax follows the standard package manager form. Expected output is a package installation log. If a package is unavailable, use the distribution's own package manager or rely on `dd` from `coreutils`.

```bash
# Create case directories
mkdir -p case-LAB-04-IMG-2026-001/{original-record,images,working,output}
cd case-LAB-04-IMG-2026-001
```

Purpose: create an organized case folder. No special privileges are needed. Expected output is none on success. A permission error means the destination disk is not writable.

```bash
# Record tool versions and device details
dd --version | head -n 1 > original-record/tools.txt
sha256sum --version | head -n 1 >> original-record/tools.txt
lsblk -o NAME,SIZE,MODEL,SERIAL > original-record/devices.txt
uname -a >> original-record/tools.txt
```

Purpose: capture reproducible environment details. The `head -n 1` option keeps only the first version line. Redirection writes to the case record. Check the files after running them. If `lsblk` omits the serial field on a virtual device, record the loopback filename instead.

```bash
# Confirm the source is not mounted
findmnt
```

Purpose: list current mounts. Examine the output for the source device path. If the source appears, unmount it with `sudo umount /dev/sdb1` before imaging. Mounting the source read-write during acquisition risks contaminating the evidence.

```bash
# Acquire a raw image (replace /dev/sdb with the confirmed source)
sudo dd if=/dev/sdb of=images/IMG-01-RAW.dd bs=4M status=progress conv=noerror,sync
```

Purpose: copy every block of the source into a raw image. `if` names the input device. `of` names the output file. `bs=4M` sets the block size to 4 MiB. `status=progress` reports progress. `conv=noerror,sync` tells `dd` to continue after read errors and pad short reads so block alignment is preserved. Administrative privileges are usually required to read a block device. Expected output is a progress line that ends with a record count. A "Permission denied" error means privileges or group membership are missing. A "No such file" error means the device path is wrong.

```bash
# Hash the image
sha256sum images/IMG-01-RAW.dd | tee original-record/image.sha256
```

Purpose: compute the SHA-256 (Secure Hash Algorithm 256-bit) digest of the image. `tee` both prints and saves the result. Expected output is a 64-character hexadecimal digest followed by the filename. Compare this value with the source digest when the source is a file.

```bash
# For a loopback-file source, compare source and image hashes
sha256sum ~/case/loop-01.img images/IMG-01-RAW.dd
```

Purpose: verify that the image matches the source. Both lines should show the same digest. If they differ, stop and reacquire. Do not edit the image to force a match.

```bash
# Protect the image and derive a working copy
chmod 444 images/IMG-01-RAW.dd
cp images/IMG-01-RAW.dd working/IMG-01-RAW-work.dd
sha256sum working/IMG-01-RAW-work.dd > original-record/working.sha256
```

Purpose: make the image read-only and create a separate examination copy. Expected output is none on success. The working copy hash should equal the image hash at the moment of creation. Later writes to the working copy will change that hash, which is expected.

A Python helper can assemble the acquisition record from the values gathered above. The example below uses only the standard library.

```python
# Build a simple acquisition record. NOT_TESTED.
from datetime import datetime, timezone
from pathlib import Path

case = {
    "case_number": "LAB-04-IMG-2026-001",
    "evidence_item": "EVD-01",
    "collector": "Lab learner",
    "acquired_utc": datetime.now(timezone.utc).isoformat(),
    "method": "bitstream image with dd",
    "tool": "dd",
    "hash_algorithm": "SHA-256",
    "verification_status": "pending review",
    "storage_location": "images/IMG-01-RAW.dd",
}

lines = [f"{key}: {value}" for key, value in case.items()]
Path("original-record/acquisition.txt").write_text("\n".join(lines) + "\n")
print("\n".join(lines))
```

Objective: produce a consistent text record. Dependencies: Python 3 and the standard library only. Installation: use the system Python package. Structure: a dictionary holds the required fields, a list comprehension formats them, and `write_text` stores them. Key functions: `datetime.now(timezone.utc)` records a timezone-aware time. Execution: run from the case directory. Expected output: the record printed to screen and saved to disk. Error handling: a missing directory raises `FileNotFoundError`, so create directories first. Evidence integrity: the script only writes to the record directory. Limitations: it does not parse tool output automatically; the learner must enter verified values.

## Expected Output

The learner should observe four concrete results. First, the acquisition command finishes with a record count. Second, the image file size equals the source device size in bytes. Third, the source and image SHA-256 digests match when the source is a file. Fourth, the acquisition record contains every required field.

Illustrative text only, not captured output:

```text
1048576+0 records in
1048576+0 records out
268435456 bytes (268 MB, 256 MiB) copied, 0.9 s, 298 MB/s
```

```text
3f7a...c91d  /home/learner/case/loop-01.img
3f7a...c91d  /home/learner/case/images/IMG-01-RAW.dd
```

The digests above are placeholders. Never paste illustrative digests into a real record. A hash that differs from the source is a failure signal, not a formatting problem.

## Technical Explanation

A file copy reads named files through a file system. A bitstream image reads raw blocks from a device. The image therefore includes boot sectors, partition tables, unused space, deleted file remnants, and file-system metadata. Those regions are exactly where forensic artifacts live. A file copy loses them.

The `dd` utility reads from an input and writes to an output in blocks. The `bs` parameter controls block size. A larger block size reduces the number of system calls and usually increases speed. The `conv=noerror,sync` pair handles bad blocks. Without `sync`, a short read can shift later data and corrupt alignment. With `sync`, the short block is padded with zeros so subsequent blocks stay in place.

Hashing uses a cryptographic function that maps arbitrary data to a fixed-length digest. SHA-256 produces 256 bits, shown as 64 hexadecimal characters. A change of one bit in the input changes the digest completely. That property makes the digest useful for detecting change.

A matching digest supports one narrow claim: the image bytes equal the source bytes at the time both were read. It does not prove that the source was authentic. It does not prove that the collection procedure was correct. It does not prove that no evidence was lost before acquisition. Those claims require separate documentation and reasoning.

The working copy exists because some tools write temporary files or update access metadata. Examining the image directly can change it. Examining a copy keeps the image stable. The copy is disposable and can be recreated from the image at any time.

## Evidence Interpretation

Observation: the image file size matches the device size. Interpretation: the acquisition reached the end of the device. Unsupported conclusion: the device contained no hidden regions. Host-protected areas and device firmware are not visible through ordinary block reads.

Observation: the digests match for a loopback source. Interpretation: no byte changed between the two reads. Alternative explanation: both reads came from the same cached page and did not exercise the underlying storage. That is acceptable for a synthetic lab file but worth noting in a real case.

Observation: the acquisition log reports read errors. Interpretation: some sectors could not be read. Supported conclusion: the image contains zeros or padding where those sectors should be. Unsupported conclusion: the missing sectors contained no evidence. Record the error count and continue only if the method permits it.

Keep observation, interpretation, and assumption in separate paragraphs in the case record. That habit prevents a later reader from mistaking a guess for a finding.

## Alternative Explanations

A size match can also occur when a device reports a larger size than it physically holds. Some counterfeit flash devices do this. The image then contains repeated or padded data. Verify the device model and capacity with the operating system and the physical label.

A hash mismatch can occur because the source changed during acquisition. On a live system, background processes write to disk constantly. That is why dead acquisition with write protection is preferred for stored evidence. A mismatch can also come from a wrong device path, a destination disk that ran out of space, or a hashing command pointed at the wrong file.

Matching hashes do not rule out substitution before the first hash was taken. If an attacker replaced the device before collection, both source and image are consistent but irrelevant to the question. The chain of custody record addresses that risk, not the hash.

## Validation Procedure

1. Compare the image byte count with the source byte count using `stat -c %s`.
2. Confirm the two SHA-256 digests are identical for a file source.
3. Confirm the image file is read-only with `ls -l images/IMG-01-RAW.dd`.
4. Confirm the working copy hash equals the image hash immediately after creation.
5. Confirm the acquisition record lists all required fields.
6. Open the first 512 bytes of the image with `xxd -l 512` and verify the image is not empty.
7. Ask a second person to repeat steps 1 to 5 and sign the review.

Document each check as pass or fail with the observed value. Do not write "verified" without a value.


## Verification

Verify the evidence identifier, source hash, acquisition method and tool version before analysis. Recalculate the working-copy hash and compare it with the recorded value. Confirm that output artifacts were written to the working directory and not to the evidence image. Record each command and its observed output. A successful lab produces the expected output and a consistent evidence trail.

## Limitations

Physical media may contain host-protected areas that `dd` cannot read. Hardware write blockers are not used in this lab. A software-only workflow depends on the operating system honoring read-only mounts. Solid-state drives with TRIM (a command that tells the drive to discard unused blocks) may have already discarded deleted data before acquisition.

The lab uses a synthetic dataset. Real casework introduces encryption, damaged media, and legal constraints that this exercise does not model. The hash protects integrity after acquisition, not before it.


## Troubleshooting

If the device path is wrong, stop before running any imaging command. A short image usually means a read error; record it and acquire again into a new file. A hash mismatch invalidates the working copy.

## Cleanup Instructions

1. Close all tools and leave no mounted file systems from the case.
2. Keep the image and records in the case directory for the next lab.
3. If the source is a loopback file, detach it with `sudo losetup -d /dev/loopN`.
4. If the source is physical media, label it as lab media and store it separately from real evidence.
5. Delete only the synthetic working copy if instructed. Never delete the forensic image until the case is closed.
6. Record cleanup actions in the case log with a date and time.

## Review Questions

1. Why does a bitstream image preserve evidence that a file copy loses?
2. What does `conv=noerror,sync` change in the acquisition result?
3. What claim does a matching hash support, and what claims does it not support?
4. Why is the working copy created from the image rather than from the original device?
5. Name three events that could produce a hash mismatch.
6. Why must tool versions be recorded during acquisition?

## References

- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [SWGDE Best Practices for Forensic Imaging](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [GNU Coreutils Manual: dd invocation](https://www.gnu.org/software/coreutils/manual/html_node/dd-invocation.html) — Free Software Foundation. Accessed 2026-11-27.
- [NIST Computer Forensics Reference Data Sets](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
- [The Sleuth Kit Wiki: Image File Formats](https://wiki.sleuthkit.org/index.php?title=Image_File_Formats) — The Sleuth Kit community. Accessed 2026-11-27.
