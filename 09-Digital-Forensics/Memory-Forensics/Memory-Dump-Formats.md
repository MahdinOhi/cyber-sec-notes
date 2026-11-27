---
title: Memory Dump Formats
aliases:
  - Memory Image Formats
  - RAM Dump Formats
tags:
  - digital-forensics
  - memory-forensics
  - acquisition
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Memory Architecture
difficulty: intermediate
---

# Memory Dump Formats

> [!info]+ Key idea
>
> A memory capture can be stored in several formats, from plain raw images to containers that carry metadata and compression. The format decides what a tool can read, what context travels with the bytes, and which validation steps remain possible.

After acquisition, memory must be written to a file. The choice of format is not cosmetic. A raw file is simple but holds no context. A container format can record acquisition time, tool version, and integrity data, but it adds structure that a tool must understand. Crash dumps, hibernation files, and virtual machine snapshots are formats with different origins and different meanings. This note compares the formats an examiner meets, explains how to recognize and validate them, and states what each format supports or prevents. It follows [[Memory-Acquisition-Workflow]] and precedes the operating-system architecture notes.

## 1. Fundamentals: What a Dump Format Is

### 1.1 A working definition

A memory dump format is the way captured memory bytes are stored in a file. At minimum a format defines the order of bytes and how to find each part of memory. Some formats add a header with metadata such as the image size, acquisition time, tool name, and operating system. Others add compression, checksums, or sections for different kinds of data.

The examiner distinguishes the container from the content. The container is the file structure. The content is the memory bytes. A tool must first understand the container, then decode the content using symbol data. Confusing the two leads to errors such as hashing only part of a file or treating metadata as evidence of activity.

### 1.2 Why the format matters

Format affects four practical things. First, analysis tools support only some formats; a raw file is broadly supported while a proprietary container may not be. Second, metadata in a container helps reproduce the acquisition and supports validation. Third, compression changes how hashes are computed and whether a tool can stream the image. Fourth, some formats encode gaps and reserved regions, which affects whether an examiner can tell what was captured.

A raw image is often the safest choice for long-term preservation because it is simple and widely readable. A container may be better for immediate casework because of its metadata. Many examiners keep both: store the original in the format captured, and convert a working copy to raw for broad tool support if needed.

### 1.3 A simple analogy

Think of shipping books. A raw image is a stack of pages wrapped in plain paper. A container is a labeled crate with a manifest. Both hold the same pages, but the crate tells you who packed it and when. A crate can also be damaged in ways that a plain wrap cannot, and a label can be wrong. The examiner checks the label against the contents.

### 1.4 Core terminology

- A raw image is a file that holds memory bytes in sequence with no header.
- A container format is a file with a header and structured sections that hold data and metadata.
- Compression reduces file size by encoding repeated patterns.
- A checksum is a short value used to detect accidental change.
- A cryptographic hash such as SHA-256 detects any change with very high confidence.
- A crash dump is a file written by the operating system when it stops unexpectedly.
- A hibernation file holds memory written when a system sleeps.
- A snapshot is a virtual machine file that may include memory and device state.

> [!note]+ Hash what you mean
>
> A hash of a compressed container covers the container file. A hash of the decoded raw bytes covers the content. These are different values and must be labeled differently in records.

## 2. Technical Internals: The Main Format Families

### 2.1 Raw images

A raw image is the simplest format. It is a sequence of bytes copied from physical memory, usually in increasing physical address order. There is no header, so the examiner must record size, architecture, operating system, and acquisition details separately. Raw images work with nearly every analysis framework and are easy to hash and stream.

Limitations matter. A raw image does not say which regions were skipped. If a tool mapped only part of memory, the file looks complete. The examiner relies on the acquisition record and on content checks such as firmware markers. Raw images can also be very large, which strains storage and processing.

### 2.2 Expert Witness Format and AFF4

The Expert Witness Format (EWF), often seen with the `.E01` extension, is a container used widely in digital forensics. It stores data in chunks with checksums and can hold metadata such as case number, examiner name, and acquisition notes. AFF4 is another container format designed for forensic images with flexible metadata. Both formats support compression and integrity fields.

For memory, these containers are less common than raw images because some analysis tools expect raw bytes. They remain useful when an organization standardizes on a forensic imaging format for all evidence. The examiner must confirm that the analysis tool can read the container and record whether hashing covers the container or the decoded stream.

### 2.3 Tool-specific formats

Some acquisition tools write their own formats. A Linux module may write a raw stream with a small header that describes memory ranges. A crash dump has a header that identifies the operating system and the layout of the dump. A hibernation file has a compressed structure specific to the operating system. A virtual machine snapshot may store memory in a vendor-defined file with other state.

Tool-specific formats require a matching parser. The examiner should keep the tool and version with the image, because a format may change between versions. When a format is poorly documented, converting a working copy to raw is often safer than relying on an unofficial parser. The original is never converted; only a working copy is.

### 2.4 Crash dumps and hibernation files

A crash dump is written when a system halts because of a fault. It may contain all of physical memory or a subset, depending on settings. It carries timestamps and system information in its header. A hibernation file is written when a system enters sleep so that work can be restored. It contains memory, usually compressed and with a header that describes the mapping.

These are dead acquisition sources. They capture a state from an earlier moment, which may be exactly what an investigation needs or may be stale. They are collected from disk like ordinary files, so normal disk imaging integrity rules apply. Analysis tools can often convert them into a usable image, but the conversion is a processing step that must be documented and labeled as derived evidence.

### 2.5 Paging files and swap areas

A paging file holds private pages that were moved out of RAM. It is not a memory image, but it extends what memory analysis can recover. On Windows it is usually `pagefile.sys`; on Linux it may be a swap partition or file. The format is operating-system-specific and changes between versions. Reconstructing which virtual address a page belongs to requires version-specific structures. An examiner should acquire paging files as separate evidence and state their collection time.

### 2.6 Format recognition and validation

Before parsing, an examiner confirms what the file claims to be. Tools such as `file` on Linux can identify common headers. A raw image has no signature, so identification relies on size and content. Validation steps include checking that the file size is plausible for the reported memory, hashing the file, and confirming that an analysis tool can detect the operating system from it.

The following diagram shows how a captured file travels through format handling to analysis. Each branch changes what metadata is available.

```mermaid
flowchart TD
  A["Acquired memory file"] --> B{"Container or raw"}
  B -->|Raw| C["Bytes in physical order"]
  B -->|Container| D["Read header and sections"]
  D --> E["Decode or decompress content"]
  C --> F["Compute content hash"]
  E --> F
  F --> G["Operating system detection"]
  G --> H["Symbol matching"]
  H --> I["Artifact analysis"]
```

The diagram shows that container formats add a decode step before hashing content. That step is a transformation and must be documented. Operating system detection and symbol matching decide which structures can be decoded. A failure at G or H means the image cannot be analyzed with the chosen symbols, not that the image is invalid.

## 3. Forensic Analysis: Choosing and Interpreting Formats

### 3.1 Observable evidence

At the format level the examiner observes the file size, header bytes where present, declared operating system, and any metadata fields. These are facts about the file. A header that says a capture was taken at a given time is a claim stored in the file, not proof of that time. A checksum inside a container detects accidental change in a chunk, but it is not a substitute for a case-level hash.

### 3.2 Artifact creation and storage

The acquisition tool creates the file and its metadata. Crash dumps and hibernation files are created by the operating system, not by the examiner's tool, which gives them a different provenance. Paging files are managed continuously by the operating system and change during use. Each source therefore needs its own identifier and hash, collected at its own time.

### 3.3 Recovery methods and reliability

Recovery for raw images is straightforward. For containers, the examiner uses a parser that understands the format. For crash dumps and hibernation files, a conversion tool produces an image that a general framework can read. Reliability depends on the parser and on format documentation. An unofficial parser may misinterpret sections. Prefer documented formats and record the parser version.

### 3.4 Supported and unsupported conclusions

An examiner can conclude that a file has a given size, hash, and declared metadata. The examiner cannot prove that a header's timestamp is accurate, cannot prove that a container's metadata was not altered, and cannot claim that a converted image is identical to the original source. A converted working copy is derived evidence with a documented transformation.

### 3.5 Alternative explanations

A crash dump may be old, a hibernation file may predate the incident, and a paging file may hold stale pages. A container's metadata may reflect the collector's system clock rather than the target's. A raw image of unexpected size may reflect a tool that skipped regions rather than a smaller installed memory. List these alternatives before inferring tampering.

### 3.6 Correlation

Format metadata should be checked against acquisition notes and system inventory. A declared operating system should match the build found in the image. A declared capture time should match the collector's log and the system clock record. Paging and hibernation sources should be placed on the timeline with their own collection times. [[Memory-Acquisition-Workflow]] and [[Memory-Timeline-Analysis]] provide the surrounding workflow.

## 4. Practical Implementation: Identifying and Hashing a Capture

### 4.1 Objective and dependencies

The goal is to identify a memory file's type, compute hashes, and prepare a working copy in a separate directory. The example uses Linux command-line tools and Python standard library. The input is an authorized laboratory capture with no personal data.

Identifying the file:

```bash
file /lab/capture/mem.raw
ls -lh /lab/capture/mem.raw
sha256sum /lab/capture/mem.raw
```

The `file` command inspects the first bytes and reports a likely type. For a raw image it usually reports data, because there is no signature. The listing shows size. The hash command prints a SHA-256 value. Expected output is a type line, a size line, and a hash line. Interpretation: a data type plus a plausible size is consistent with a raw image but does not prove it. A limitation is that `file` cannot validate memory content.

### 4.2 Hashing container and content separately

This Python script computes a container hash and a content hash for a file that has a simple header of fixed length. It is illustrative: the header length must come from the format specification for the actual container.

```python
from pathlib import Path
import hashlib

path = Path("/lab/capture/mem.e01")
header_len = 0  # set from the documented format specification

container = hashlib.sha256()
content = hashlib.sha256()
with path.open("rb") as handle:
    head = handle.read(header_len)
    container.update(head)
    for chunk in iter(lambda: handle.read(1024 * 1024), b""):
        container.update(chunk)
        content.update(chunk)

print("container_sha256", container.hexdigest())
print("content_sha256", content.hexdigest())
```

The script streams the file once, hashing the whole file for the container value and the body after the header for the content value. Expected output is two hashes. Interpretation: the container hash validates the file; the content hash validates the decoded memory stream. Validation label: `NOT_TESTED`. Limitations: a real container may need decompression and multiple sections, so this simplified example must not be used as a production parser.

### 4.3 Creating a verified working copy

A working copy is made with a tool that preserves bytes and then verified by hash:

```bash
cp /lab/capture/mem.raw /lab/work/mem.raw
sha256sum /lab/capture/mem.raw /lab/work/mem.raw
```

The first command copies the image to a separate working directory. The second prints both hashes for comparison. Expected output is two identical hashes. Interpretation: a match supports that the copy is byte-for-byte identical. Evidence integrity is preserved because the original is never opened for writing. Store the original read only.

## 5. Advanced: Compression, Conversion, and Long-Term Care

### 5.1 Compression trade-offs

Compression reduces storage and speeds transfer, but it adds a decoding step and can make random access slower. A compressed container may also hide the exact byte layout of memory, which complicates validation. For long-term preservation, an uncompressed raw copy is easier to verify and read in the future. If compression is needed, record the algorithm and tool version and keep a way to decode it.

### 5.2 Conversion and derived evidence

Converting a crash dump or hibernation file to a raw image is a transformation. The output is derived evidence, not raw evidence. Record the input hash, converter name and version, command used, output hash, and any warnings. Never overwrite the input. Preserve the converter so the transformation can be repeated.

### 5.3 Encryption and protected formats

Some dumps are encrypted by the operating system or by a tool. A key may be required to parse them. An encrypted dump needs its key handling documented, and the key itself may be sensitive evidence. If the key is unavailable, state that the image cannot be analyzed rather than attempting to bypass protection outside authorization.

### 5.4 Virtual machine formats and snapshots

Virtual machine snapshots may store memory, CPU state, and device state in several files. The memory file may be raw, compressed, or vendor-specific. A tool must know the virtual hardware and guest operating system to interpret it. Record the hypervisor name and version, the snapshot time, and whether the guest was running. Capturing through the hypervisor and capturing inside the guest produce different images with different side effects.

### 5.5 Research and format care

Formats change as tools evolve. An examiner should keep copies of the tools and documentation used at acquisition, because a format may be unreadable in a future tool version. Archives should include the image, its hash, the acquisition record, and the parser. Research into format durability favors simple, well-documented formats over proprietary ones.

## Summary

A memory dump format defines how captured bytes are stored and what context travels with them. Raw images are simple and broadly supported but hold no metadata. Containers add metadata and integrity fields but require a parser. Crash dumps, hibernation files, paging files, and snapshots are distinct sources with their own provenance and times. Hash the container and the content as separate values, and treat any converted image as derived evidence. The next notes describe the Windows and Linux architectures that give these bytes meaning.

## References

- [The Art of Memory Forensics](https://www.wiley.com/en-us/The+Art+of+Memory+Forensics-p-9781118825098) — Ligh, Case, Levy, and Richard. Wiley. 2014. Accessed 2026-11-27.
- [LiME Documentation](https://github.com/504ensicsLabs/LiME) — 504ensics Labs. Accessed 2026-11-27.
- [EWF Expert Witness Format Documentation](https://www.loc.gov/preservation/digital/formats/fdd/fdd000146.shtml) — Library of Congress. Accessed 2026-11-27.
- [AFF4 Documentation](https://github.com/afflib/afflib) — AFFLIB Project. Accessed 2026-11-27.
- [Volatility 3 Documentation](https://volatility3.readthedocs.io/en/latest/) — Volatility Foundation. Accessed 2026-11-27.
- [NIST SP 800-86](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
