---
title: Forensic Disk Imaging
aliases:
  - Disk Imaging for Forensics
  - Forensic Disk Acquisition
tags:
  - digital-forensics
  - evidence-collection
  - concept
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Module 03 Evidence Collection
difficulty: intermediate
---

# Forensic Disk Imaging

> [!info]+ Key idea
>
> Forensic disk imaging creates a verified, read-only copy of a storage device so that examination happens on a working copy. The image, its hash, and the acquisition record are the foundation of every later disk finding.

## 1. Fundamentals: why imaging comes before analysis

Disk imaging is the process of copying a storage device into a file or set of files that can be examined without touching the original. The image is a derived artifact. From it, an examiner makes a working copy and performs analysis. The original device is preserved.

The reason is straightforward. Examination changes evidence. Opening a file updates an access time. Running a search tool may create temporary files. A file system checker may write recovery metadata. RFC 3227 states this clearly: make a bit-level copy, then make a copy of that evidence copy for analysis, because analysis will almost certainly alter access times. Do not perform forensics on the evidence copy.

Imaging also solves a practical problem. A device may fail, be needed for another case, or be returned. The image preserves the state at acquisition time. Later examiners can re-examine it years afterward, provided the image and its hash are preserved.

The terms around imaging are easy to mix. The original device is the source. The forensic image is the verified copy. The working copy is a duplicate of the image used for analysis. Derived evidence includes carved files and decoded records. Analytical output includes timelines and reports. See [[Original-vs-Forensic-Image-vs-Working-Copy]].

Forensic imaging is not the same as a backup. A backup copies visible files for recovery. A forensic image copies addressable bytes for evidence. A backup may skip deleted data and system areas. An image preserves them. See [[Bitstream-Acquisition]] for the bit-level method.

ISO/IEC 27037:2012 treats acquisition as a distinct activity with guidelines for common situations. That framing supports the workflow described here.

## 2. Technical internals: workflow and formats

A sound imaging workflow has seven steps.

First, identify the device by stable attributes such as model and serial. Second, document the scene and the device state. Third, attach a write blocker. Fourth, select an image format and destination with enough space. Fifth, acquire the image while recording the tool name and version. Sixth, hash the source and the image. Seventh, store the image and write the acquisition record.

Write protection is the critical control. A hardware blocker sits below the operating system and rejects write commands. A software blocker uses mount options. Hardware is generally stronger. See [[Hardware-Write-Blockers]] and [[Software-Write-Blockers]].

Image formats fall into three families. A raw image is a direct byte stream with no wrapper. It is simple and widely compatible. A E01 image, also called the Expert Witness format, stores data in segments with metadata such as case number, examiner, and hashes. An AFF4 image is another forensic container format with metadata. The choice affects compatibility and verification semantics. The disk forensics module at `04-Disk-Forensics/` covers these formats in depth at `04-Disk-Forensics/Raw-Images.md` and `04-Disk-Forensics/E01-Expert-Witness-Format.md`.

Verification semantics differ by format. For a raw image, hashing the image file gives the digest of the byte stream. For a container format, hashing the container gives the digest of the container, not necessarily the decoded stream. A tool may compute a hash of the decoded data and store it in metadata. Record which value was computed. See [[Forensic-Acquisition-Verification]].

Destination media must be separate from the evidence device. Writing an image to the same physical disk would overwrite evidence. Check free space before starting. A multi-terabyte source may require a larger destination or segmentation.

The diagram shows the workflow.

```mermaid
flowchart TD
 A["Identify by serial and capacity"] --> B["Attach write blocker"]
 B["Attach write blocker"] --> C["Choose format and destination"]
 C["Choose format and destination"] --> D["Acquire image with tool"]
 D["Acquire image with tool"] --> E["Hash source and image"]
 E["Hash source and image"] --> F{"Compare hashes"}
 F{"Compare hashes"} -->|No|G["Record failure and reacquire"]
 F{"Compare hashes"} -->|Yes|H["Store image with metadata"]
 H["Store image with metadata"] --> I["Make working copy for analysis"]
```

The decision point is the control that separates a verified image from an unverified one. The working copy branch comes last.

## 3. Forensic analysis: supported claims and alternatives

An image supports statements about the bytes that were read from the device at acquisition time. If source and image hashes match, the image is a faithful copy of the addressable data. A working copy made from it can be analyzed repeatedly.

It does not prove that the image includes hidden physical storage on a solid-state device. It does not prove that the device was the correct source. It does not prove authenticity of any file inside it. Those claims need identification records, serial numbers, and artifact correlation.

Read errors are a common complication. A drive with bad sectors may produce an image with padded gaps. Most of the data is still useful. The record must state the error count and affected ranges. A later examiner who sees a hash mismatch needs to know whether the mismatch came from a read error or from a change.

Alternative explanations for a hash mismatch include an incomplete acquisition, a source that changed during imaging, a wrong source device, a misconfigured tool, and a text or format conversion. Investigate before reacquiring. A reacquisition without understanding the cause may repeat the same error.

Timestamps in an image are metadata values. They are not proof of when a person acted. RFC 3227 asks collectors to note clock drift and to label timestamps as UTC or local. Clock skew between systems can make correlated timelines misleading. The log analysis module at `08-Log-Analysis/` covers this in depth.

## 4. Practical implementation: imaging and verification

The examples use a disposable lab device with a hardware write blocker. Validation label: standard Linux utilities; output illustrative.

Check the device and destination.

```bash
lsblk -o NAME,SIZE,MODEL,SERIAL,ROTA,RO
df -h /mnt/output
```

Purpose: confirm the target and free space. Expected output is a device table and a disk usage table. Interpretation: the destination must have more free space than the source capacity. Limitation: `df` reports filesystem space, not physical media health.

Acquire a raw image with `dd`.

```bash
sudo dd if=/dev/sdX of=/mnt/output/disk.raw bs=4M status=progress conv=noerror,sync
```

Purpose: stream all addressable blocks to a raw image. `conv=noerror,sync` pads short reads to keep offsets aligned. Expected output is progress and a final count. Limitation: `dd` provides no write protection and no metadata. Verify the blocker and both paths before running. Privileges: root.

Compute and compare hashes.

```bash
sudo sha256sum /dev/sdX > /mnt/output/source_hash.txt
sha256sum /mnt/output/disk.raw > /mnt/output/image_hash.txt
diff <(cut -d' ' -f1 /mnt/output/source_hash.txt) \
     <(cut -d' ' -f1 /mnt/output/image_hash.txt)
```

Purpose: create and compare digests. Expected output from `diff` is empty on a match. Interpretation: a match supports integrity of the byte sequence. Limitation: the source hash reads the device a second time; if the device changed, the result differs.

A Python verification helper is shown below. Validation label: `NOT_TESTED`.

```python
#!/usr/bin/env python3
"""Verify a raw disk image against a recorded source hash."""
import hashlib
import sys
from pathlib import Path

BLOCK = 65536
SOURCE_HASH = Path("/mnt/output/source_hash.txt")
IMAGE = Path("/mnt/output/disk.raw")


def digest(path: Path) -> str:
    """Return the SHA-256 digest of a file read in binary blocks."""
    hasher = hashlib.sha256()
    with path.open("rb") as handle:
        for block in iter(lambda: handle.read(BLOCK), b""):
            hasher.update(block)
    return hasher.hexdigest()


def main() -> int:
    """Compare recorded and computed values and return a status code."""
    recorded = SOURCE_HASH.read_text(encoding="utf-8").split()[0]
    computed = digest(IMAGE)
    if recorded == computed:
        print("verification=MATCH")
        return 0
    print(f"verification=MISMATCH\nrecorded={recorded}\ncomputed={computed}")
    return 1


if __name__ == "__main__":
    sys.exit(main())
```

Objective: produce a repeatable verification result. Dependencies: Python 3.11 standard library. Installation: none. Structure: `digest` reads fixed blocks; `main` compares and returns a code. Execution: `python3 verify_disk.py`. Expected output: one status line on success. Error handling: mismatch returns exit code 1. Evidence-integrity implications: the image is opened read-only. Limitations: assumes SHA-256 and a specific hash-file format; does not record tool version. Add that in notes.

Commercial and open-source graphical tools can perform the same workflow with metadata support. FTK Imager and Guymager are examples. Record the tool name and version whatever tool is used. Do not assume a tool's default hash algorithm; check its settings.

## 5. Advanced topics: scale, damaged media, and encrypted disks

Large organizations image many devices. Hardware imagers with built-in hashing and logging speed the work and reduce operator error. A queue system tracks device identifiers, image identifiers, and custody status. The record requirements do not change with scale. Each image still has a source identifier, tool version, algorithm, hash, and verification status.

Damaged media requires care. A tool that stops on the first read error may produce an incomplete image. A tool that continues and pads errors produces a more useful image with documented gaps. The examiner must know which behavior was used and where the gaps are. Never hide read errors to make verification look clean.

Encrypted disks produce images of ciphertext. The image can be verified but not analyzed at the file system level without a key. A memory capture taken before power-off may preserve the key. This connects the imaging workflow to live acquisition in [[Live-vs-Dead-Acquisition]].

Solid-state drives add the flash translation layer as a limit. Wear leveling and TRIM mean the logical image may not include all stale physical copies. Record the drive model and any observed TRIM state. The disk forensics module at `04-Disk-Forensics/` covers these mechanisms.

Automation must remain auditable. A script that silently skips a device or overwrites a previous log is dangerous. Print every step, fail on error, and write output to unique paths. The examples in this note follow that pattern at a small scale.

### Tool selection and configuration

The tool must match the task and the operator's competence. A command-line utility such as `dd` is flexible but has no safety checks. A graphical forensic tool may add metadata, segment the image, and compute hashes automatically. A hardware imager reads faster and logs errors. Each option has a configuration that affects the result.

Record the configuration: block size, error handling behavior, hash algorithm, segment size, and whether metadata is written. A change in any of these can change the output or the hash semantics. A reviewer who knows the settings can reproduce the acquisition. A reviewer who does not know them may recompute the wrong value.

Tool trust matters as much as features. Use a tool from a prepared, read-only medium where possible. Record the tool name and version from the tool itself, not from memory. RFC 3227 advises preparing tool sets in advance and being able to testify to their authenticity and reliability.

Verify the destination before starting. A destination with insufficient space produces a truncated image. A destination on the evidence device can overwrite evidence. Check free space and mount points. Those few seconds of checking prevent unrecoverable errors.

### Documentation fields for an image

A complete image record contains more than the hash. It should state the case number, the device reference, the image reference, the device model and serial, the capacity, the write blocker used, the imaging tool and version, the configuration, the source hash, the image hash, the algorithm, the verification result, the date and time in UTC, the timezone, the collector, and the storage location. Add read error counts when present.

A short narrative adds context. One or two sentences describing the device state, any damage, and why this imaging method was chosen help a reviewer understand the decision. Do not replace fields with narrative. Both are needed.

The record should also name the working copy made from the image and its hash. That completes the chain from device to analysis. See [[Evidence-Collection-Documentation]] for the full field set and [[Original-vs-Forensic-Image-vs-Working-Copy]] for the container model.

### Common imaging errors and their meaning

A hash mismatch is the most serious result. It may mean the device changed during imaging, the image is incomplete, the wrong device was read, or the wrong hash object was compared. Record the observation and investigate before reacquiring. Do not replace the value to make the result look clean.

A final record count shorter than expected suggests a truncated image or read errors. Compare with the device capacity. A tool that reported errors should have a log. A count that looks normal but a hash that fails may point to a mid-read change.

A device name that changes between commands is a warning. Names such as `/dev/sdb` are assigned at boot and can shift. Match by model and serial every time. A wrong target can destroy evidence. This is why the earlier command example checks `lsblk` before imaging.

A missing write blocker indication is another warning. If the kernel reports the device as writable, verify the blocker physically. Do not assume a software setting is enough. Hardware write protection is the stronger control and should be recorded by make and model.

### Long-term use of an image

An image may be re-examined years later. Keep the raw image and its hash unchanged. Make a new working copy for each examination and record its identifier and hash. Software that could not parse the image in the past may work later. The preserved image makes that possible.

Store the image on common media and recheck its hash periodically. Media decay can change bytes without any human action. A periodic check detects that. Migration to new media requires a new hash and a custody entry. The old media is retained until the migration is verified.

### Imaging a virtual disk

A virtual disk is a file on a host. Imaging it is different from imaging a physical device. The collector records the hypervisor, the virtual machine name, the virtual disk path, the snapshot state, and whether the guest was running. A snapshot taken while the guest runs may capture memory and disk together. A powered-off guest leaves only the virtual disk file.

The virtual disk file is already a container. Its format may be a raw file, a dynamically allocated file, or a hypervisor-specific format. Hashing the file gives the digest of the container. If the tool can decode it, hashing the decoded stream gives a different useful value. State which value was computed. A reviewer who recomputes the other one will otherwise see a false mismatch.

Write protection works differently. A virtual disk file can be copied read-only from the host. The host copy is the acquisition. The original virtual disk is not written. The collector records the host path and the copy path. See [[Live-vs-Dead-Acquisition]] for the related decision.

### Verification across tools

A strong verification uses two independent tools. Compute the SHA-256 of the source with one tool and of the image with another, then compare. Agreement across implementations reduces the chance that a single tool bug produced the result. Record both tool names and versions. The digest algorithm is stable, so the values should match for the same bytes.

A mismatch after cross-tool verification is a real signal. Investigate before reacquiring. Possible causes include a wrong source, an incomplete image, a format difference, or a source that changed during acquisition. Do not choose the value that looks better. Record both and explain the difference.

A periodic recheck after storage detects later change. Hash the stored image again weeks or months later and compare with the acquisition value. Media decay and unauthorized access both produce a difference. The recheck is part of preservation, not a repeat of acquisition. See [[Evidence-Preservation]].

### Preparing the acquisition report

The report begins with identifiers: case, device, image, and working copy. It states the collector, date, time in UTC, and timezone. It lists the device model, serial, capacity, and interface. It names the write blocker, the imaging tool and version, the configuration, the hash algorithm, and both hash values. It states the verification result and any read errors.

The interpretation section is short. Observation: the digests matched. Interpretation: the image is a faithful copy of the addressable bytes. Limits: hidden physical areas, encryption, and device linkage are outside what the hash shows. Alternative explanations for a mismatch are listed when one occurs.

The record should state what was not collected. A device in scope but left for later is listed with the reason. That statement closes the acquisition phase and connects to the priority record in [[Evidence-Prioritization]]. A reviewer can then distinguish a deliberate deferral from an oversight.

### A note on tool output interpretation

A tool that prints "verification passed" has made a comparison. The examiner still interprets what that comparison means. A raw image verified against a source hash supports byte equality. A container image with a stored metadata hash supports consistency with what the tool recorded at acquisition. Those are different claims. Write the one the tool actually supports.

Illustrative output must be labelled as illustrative. A command example in a note is not captured evidence. If a learner runs it on a synthetic system, the resulting output belongs in that learner's lab notes with their own tool version and timestamp. Never copy an example digest into a case record. A fabricated value is worse than a missing one because it looks verified.

The same rule applies to tool screenshots and logs. A screenshot from a training system is a demonstration, not evidence in a case. Keep training material separate from case material. See [[Forensic-Documentation]] for the wider documentation principle.

## Summary

Forensic disk imaging produces a verified copy of a device for analysis on working copies. The workflow identifies the device, applies write protection, acquires an image, hashes source and image, and records the result. Read errors, encryption, and solid-state behavior are real limits. Findings must state those limits and keep observation separate from interpretation. The workflow connects to [[Bitstream-Acquisition]], [[Write-Blockers]], and [[Forensic-Acquisition-Verification]].

## References

- [Guidelines for Evidence Collection and Archiving (RFC 3227)](https://www.rfc-editor.org/rfc/rfc3227) — D. Brezinski and T. Killalea, IETF. February 2002. Accessed 2026-11-27.
- [ISO/IEC 27037:2012: Guidelines for identification, collection, acquisition and preservation of digital evidence](https://www.iso.org/standard/44381.html) — ISO/IEC. 2012. Accessed 2026-11-27.
- [NIST SP 800-86: Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Historical guidance. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
