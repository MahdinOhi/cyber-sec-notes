---
title: Bitstream Acquisition
aliases:
  - Bitstream Image Acquisition
  - Bit-for-Bit Acquisition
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

# Bitstream Acquisition

> [!info]+ Key idea
>
> Bitstream acquisition makes a bit-for-bit copy of every addressable unit of a storage device. It preserves unallocated space, slack space, and deleted data, and its result is verified by comparing the source hash with the image hash.

## 1. Fundamentals: what bit-for-bit means

A bitstream copy reproduces the bytes of a device in order. If the device exposes 512-byte sectors, the image contains every sector, including those the file system marks as free. The copy does not interpret files. It preserves the raw state so that an examiner can later apply file system knowledge to find both visible and deleted data.

This is the key difference from a logical copy. A logical copy asks the operating system for files. A bitstream copy asks the device for sectors. The first sees the present state of named files. The second sees the storage medium as a sequence of bytes. Deleted file content often remains in that sequence until it is overwritten. See [[Logical-Acquisition]].

Bitstream acquisition is the standard method for disk forensics. RFC 3227 recommends making a bit-level copy of the system's media and analyzing a copy of that evidence copy, because forensic analysis changes access times. ISO/IEC 27037:2012 groups acquisition and preservation as distinct activities that support this workflow.

The output of bitstream acquisition is an image. A raw image contains the bytes directly. Other formats add metadata, compression, or segmentation while preserving the same byte sequence after decoding. The disk forensics module covers the formats in detail at `04-Disk-Forensics/`, including raw and E01 images.

Bitstream acquisition does not mean the image is a perfect replica of every physical byte on a modern drive. A solid-state device translates logical addresses to physical pages and hides over-provisioned areas. The image reproduces the addressable logical space, not necessarily hidden physical storage. A collector states that limit.

> [!warning]+ Never modify the source
>
> Bitstream acquisition must be read-only. Attach a write blocker and write the image to separate media. An accidental write to the source destroys the evidence and can invalidate the case.

## 2. Technical internals: the imaging process

The imaging process has five parts.

Identification confirms which device is the target. Model, serial number, capacity, and interface are recorded. Device names such as `/dev/sdX` are not stable across boots, so identification must use stable attributes. See [[Evidence-Identification]].

Write protection prevents change. A hardware write blocker enforces read-only behavior below the operating system. A software blocker relies on mount options. Hardware is stronger. See [[Write-Blockers]].

Byte transfer reads every addressable unit. Tools such as `dd`, `dcfldd`, or dedicated forensic imagers stream bytes from the device to an image file. A block size such as 4 MiB balances speed and error handling. The `conv=noerror,sync` option continues past read errors and pads short reads so later offsets remain aligned.

Hash computation records state. SHA-256 is common. Hashing the source and the image gives a comparison point. Some forensics tools compute the hash during imaging and store it in the image metadata. See [[Cryptographic-Hashing]].

Verification compares values. A match supports integrity of the byte sequence at the time of hashing. A mismatch triggers investigation and reacquisition. See [[Forensic-Acquisition-Verification]].

The diagram shows the process with both hash inputs.

```mermaid
flowchart TD
 A["Identify device by serial"] --> B["Attach write blocker"]
 B["Attach write blocker"] --> C["Stream all addressable sectors"]
 C["Stream all addressable sectors"] --> D["Raw image on separate media"]
 A["Identify device by serial"] --> E["Hash source"]
 D["Raw image on separate media"] --> F["Hash image"]
 E["Hash source"] --> G{"Compare"}
 F["Hash image"] --> G{"Compare"}
 G{"Compare"} -->|Match|H["Store verified image"]
 G{"Compare"} -->|Mismatch|I["Record failure and reacquire"]
```

The source hash branch and image hash branch meet at the comparison. Both are independent measurements. A collector who skips the source hash has no reference for the image.

Read errors deserve special attention. A magnetic drive with bad sectors may fail on some blocks. The imaging tool records the error and pads the affected area. The resulting image is still useful, but the hash will not match a clean baseline if one exists. The record must state the error count and the affected ranges. Do not describe an image with read errors as clean.

Segmentation splits a large image into smaller files. This helps storage and transfer. The byte sequence is unchanged when the segments are reassembled in order. The record must state the segment size and count. Compression reduces storage use but requires decoding before analysis. A compressed image's hash describes the compressed file unless a tool computes a hash of the decoded stream. State which one was used.

## 3. Forensic analysis: supported claims and alternatives

A bitstream image supports a claim about the addressable bytes of the device at acquisition time. It can show deleted file content, slack space, and data in unallocated areas. It can show partition tables and boot structures that a logical copy would omit. These are observations about bytes and their locations.

It does not establish who created a file or when a person acted. Timestamps are metadata values subject to clock drift and manipulation. The file system analysis module at `05-File-System-Analysis/` covers timestamp semantics in depth. RFC 3227 asks collectors to record clock drift and label timestamps as UTC or local.

It does not prove that the device was the one involved in an incident. That link comes from serial numbers, scene photographs, and custody records. A perfect image of the wrong disk is technically excellent and legally irrelevant.

It does not prove completeness of physical storage on solid-state media. The standard interface exposes a logical address space. Hidden over-provisioned pages may contain stale data that no normal image captures. State that limit when the device is solid-state.

Alternative explanations accompany recovered artifacts. A deleted document in unallocated space may be an old version, a deliberate decoy, or a fragment from a temporary save. A string in slack space may reflect an earlier file in that cluster. A partition table anomaly may be a legitimate configuration rather than evidence of tampering. Correlation with file system metadata and other sources is required before drawing a conclusion.

A matching hash is a support, not a verdict. It shows byte equality between source and image under one algorithm. It does not prove authenticity, relevance, or correct collection. This limit is stated in the style guide and repeated across the vault.

## 4. Practical implementation: creating and verifying an image

The example uses a disposable lab device with a hardware write blocker. Validation label: standard Linux utilities; output illustrative.

Confirm the target device.

```bash
lsblk -o NAME,SIZE,MODEL,SERIAL,ROTA,RO
```

Purpose: show stable attributes and read-only status. Expected output is a table. Interpretation: match by model and serial. Limitation: `RO` reflects the kernel view, not the blocker itself.

Create the image.

```bash
sudo dd if=/dev/sdX of=/mnt/output/bitstream.raw bs=4M status=progress conv=noerror,sync
```

Purpose: copy every addressable block. The `if` value must be the evidence device and the `of` value must be on separate media. Expected output is progress and a final count. Limitation: `dd` has no safety check. Verify both paths before pressing Enter. Privileges: root is typically required.

Hash source and image.

```bash
sudo sha256sum /dev/sdX > /mnt/output/source_hash.txt
sha256sum /mnt/output/bitstream.raw > /mnt/output/image_hash.txt
```

Purpose: create comparison values. Expected output is written to files. Interpretation: the digests should be equal. Limitation: hashing a device reads every block and may take a long time.

A Python verification script is shown below. Validation label: `NOT_TESTED`.

```python
#!/usr/bin/env python3
"""Verify that a bitstream image matches a recorded source hash."""
import hashlib
import sys
from pathlib import Path

BLOCK = 65536
HASH_FILE = Path("/mnt/output/source_hash.txt")
IMAGE = Path("/mnt/output/bitstream.raw")


def digest(path: Path) -> str:
    """Return the SHA-256 digest of a file read in binary blocks."""
    hasher = hashlib.sha256()
    with path.open("rb") as handle:
        for block in iter(lambda: handle.read(BLOCK), b""):
            hasher.update(block)
    return hasher.hexdigest()


def main() -> int:
    """Compare recorded and computed digests, returning a status code."""
    recorded = HASH_FILE.read_text(encoding="utf-8").split()[0]
    computed = digest(IMAGE)
    if recorded == computed:
        print("status=MATCH")
        return 0
    print(f"status=MISMATCH\nrecorded={recorded}\ncomputed={computed}")
    return 1


if __name__ == "__main__":
    sys.exit(main())
```

Objective: verify an image read-only. Dependencies: Python 3.11 standard library. Installation: none. Structure: `digest` reads fixed blocks; `main` compares and returns a status code. Execution: `python3 verify_bitstream.py`. Expected output: `status=MATCH` on success. Error handling: mismatches return exit code 1, which a wrapper script can detect. Evidence-integrity implications: the image is opened read-only. Limitations: the script assumes SHA-256 and a specific hash-file layout. Record the algorithm and tool version in notes.

## 5. Advanced topics: format choice, bad sectors, and scale

Format choice affects verification semantics. A raw image is a direct byte stream, so hashing the file is equivalent to hashing the decoded stream. A segmented or compressed format stores the bytes with metadata. A hash of the container file is not the same as a hash of the decoded stream unless the tool computes the latter. Record which value was computed. The disk forensics module at `04-Disk-Forensics/` covers image formats in depth.

Bad sectors create partial images. A tool that continues past errors produces an image with padded gaps. This is usually better than stopping, because most of the device is preserved. But the record must state the error count. A hash will not match any clean baseline that existed before the damage. Do not hide the error to make the verification look clean.

Scale influences tool choice. Hardware imagers read faster and compute hashes during acquisition. They also log errors and device identifiers. For many devices, a documented queue and chain-of-custody entries matter as much as imaging speed. See [[Evidence-Prioritization]].

Encryption limits analysis but not acquisition. A bitstream image of an encrypted volume is still a valid copy of the ciphertext. A hash verifies the ciphertext. Without a key, file system analysis is impossible. Record that limit rather than implying the image failed.

Solid-state behavior remains the hardest conceptual limit. Wear leveling and TRIM change where data may exist. A bitstream image through the standard interface captures the logical view at one moment. It cannot expose pages the controller hides. A collector who needs chip-level access needs a specialist laboratory. Mention that as a limit, not as a routine step.

### Hash semantics by image format

The meaning of a hash depends on what was hashed. For a raw image, the file is the byte stream, so hashing the file gives the digest of the acquired data. For a segmented image, each segment has its own hash and the set has a combined value. For a compressed or container image, hashing the file gives the digest of the container. A tool may also compute the digest of the decoded stream and store it in metadata.

A finding should state the algorithm and the object. "SHA-256 of the raw image file" is clear. "SHA-256" alone is ambiguous. A reviewer who recomputes the wrong object will see a mismatch and may suspect tampering when the real cause is a format difference. This detail is a common source of false alarms.

Some tools store a hash in the image header at acquisition time. That value is useful only if the tool is trusted and the header is intact. Recomputing from the image independently is the stronger check. Both values can be recorded. If they differ, investigate before using the image.

### Handling read errors and bad sectors

A read error means the tool could not obtain bytes from a block. Continuing past the error with padding preserves the rest of the device and keeps offsets aligned. Stopping at the first error preserves less. The chosen behavior belongs in the acquisition record.

The record should include the number of errors, their addresses if available, and the tool setting used. A log file from the imaging tool should be preserved with the image. A later examiner who encounters a corrupted file at a specific offset can check whether that offset was a known read error. Without the log, the same corruption may be misread as evidence of tampering.

A hash computed over an image with padded gaps is still valid for the bytes that were read. It will differ from a hash of a clean acquisition if one existed. Do not discard the image because of errors. A partial image with documented gaps is often the only evidence available.

### Verification workflow in detail

Verification has three moments. At acquisition, hash the source device and the image. At storage, hash the stored image again and compare with the acquisition value. At each working copy creation, hash the copy and compare with the stored image. Three comparisons detect change at three different stages.

Each comparison is recorded with the tool name and version, the algorithm, the value, the timestamp in UTC, and the result. A table with columns for source, target, algorithm, value, and status works well. A reviewer can then see the chain of byte equality from device to working copy.

A mismatch at any stage stops the workflow. Reacquire from the source only if the source is still intact. If the source changed, record that observation. Never overwrite a failing image with a clean-looking one without documenting why. See [[Hash-Verification]] for the diagnostic approach.

### Verification and the chain of custody

Hashing verifies bytes. Custody verifies people and locations. Both are needed. An image with a perfect hash but no transfer record may have been handled by anyone. A custody log with no hash cannot show that the bytes stayed the same. The acquisition record combines both: identifier, source, collector, time, timezone, method, tool version, algorithm, hash, verification status, and storage location.

The image identifier links to the device identifier created during identification. The working copy identifier links to the image. That chain lets a reviewer trace any artifact back through the layers. See [[Chain-of-Custody-Documentation]] for the record structure.

### Bitstream acquisition in a lab exercise

A disposable lab device makes the method concrete. Attach the device through a write blocker, identify it by serial, check free space on the destination, image it with a recorded command, hash the source and the image, compare the values, and write a manifest. Then make a working copy and hash that too. Repeat the exercise with a second device and compare the two records. The differences are observations about devices, not conclusions about people.

A useful variation is to create a synthetic file, delete it, and image the device afterward. An examiner can then search the image for the file signature and recover a copy. The recovered file is derived evidence with its own hash. State in the notes that the file was created and deleted by the learner. That disclosure prevents a reviewer from misreading the artifact.

Another variation is to introduce a read error deliberately on a synthetic image file and observe how the tool handles it. Compare an image that stops at the error with one that pads and continues. The exercise shows why error behavior belongs in the record.

### Comparison with logical and physical modes

Logical acquisition copies files as presented. Bitstream acquisition copies addressable bytes. Physical acquisition is the broader category that includes bitstream copying and, in specialist settings, direct chip access. A bitstream image through the standard interface is physical in method but limited by what the interface exposes.

Each mode has a different verification story. A logical export is verified by per-file hashes and counts. A bitstream image is verified by a source hash and an image hash. A chip-level read is verified by hashes of the raw dump. A finding should name the mode so the reviewer knows which verification applies.

Mode also determines which conclusions are supported. Deleted data claims need a bitstream or deeper image. Claims about presented files can use a logical export. Claims about hidden physical pages need specialist access. Choosing the wrong mode does not produce a wrong hash; it produces evidence that cannot answer the question.

### Reporting the result

A bitstream acquisition report states the device reference, model, serial, capacity, interface, write blocker, imaging tool and version, configuration, source hash, image hash, algorithm, verification result, collector, date and time in UTC, timezone, and storage location. It states read errors and their handling. It states the identifier chain from device to image to working copy.

The interpretation section separates three statements. Observation: the computed digests matched. Interpretation: the image is a faithful copy of the addressable bytes read. Limit: the method cannot expose hidden physical storage or prove that the device was the one involved in an incident. Together these statements are accurate. Any one alone is incomplete.

Alternative explanations for a mismatch are listed before a conclusion. A different value may mean a changed source, an incomplete read, a wrong device, or different hash objects. The report states which explanation the available evidence supports and which remain possible. See [[Acquisition-Errors]] for the wider error set.

### Final check before analysis

Before any examination begins, confirm three things. The reference image hash matches the acquisition value. The working copy hash matches the reference image. The container format is understood, so a reviewer knows which byte sequence the hash describes. A failure in any of these stops the analysis until it is explained.

Record the check in the case notes with a UTC timestamp. A reviewer can then see that the chain from device to working copy was verified at a specific moment. A working copy that is later modified by analysis gets a new hash when a fresh copy is made. The reference image is never opened for routine work. This discipline is the same one used for disk images and described in [[Original-vs-Forensic-Image-vs-Working-Copy]].

## Summary

Bitstream acquisition produces a bit-for-bit copy of addressable storage. It preserves deleted data and slack space and is verified by comparing source and image hashes. Write protection, error logging, and separate output media are the core controls. The method cannot expose hidden physical storage or prove relevance, authenticity, or correct collection. The workflow connects to [[Physical-Acquisition]], [[Forensic-Disk-Imaging]], and [[Original-vs-Forensic-Image-vs-Working-Copy]].

## References

- [Guidelines for Evidence Collection and Archiving (RFC 3227)](https://www.rfc-editor.org/rfc/rfc3227) — D. Brezinski and T. Killalea, IETF. February 2002. Accessed 2026-11-27.
- [ISO/IEC 27037:2012: Guidelines for identification, collection, acquisition and preservation of digital evidence](https://www.iso.org/standard/44381.html) — ISO/IEC. 2012. Accessed 2026-11-27.
- [NIST SP 800-86: Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Historical guidance. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
