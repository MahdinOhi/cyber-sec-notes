---
title: Bitstream Images
aliases:
  - Bitstream Acquisition Images
  - Sector-by-Sector Images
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

# Bitstream Images

> [!info]+ Key idea
>
> A bitstream image is a copy of every logical block that a storage device exposes. It preserves deleted remnants, free space, and metadata that a logical file copy would omit, and it is the foundation for most disk forensic analysis.

A bitstream image, sometimes called a physical image or a sector by sector copy, captures the logical view of a device without interpreting files. The imaging tool reads blocks and writes bytes. It does not ask the file system which files exist. This simple behaviour is what makes the image forensically powerful.

This note explains what a bitstream image contains, how it differs from a logical copy, and what it cannot capture. It covers the acquisition process, the evidence products, and the verification steps. The forensic sections describe supported conclusions and alternatives. The practical section gives read-only commands on prepared images. The advanced section covers partial images, hidden areas, and encrypted devices.

## 1. Fundamentals: The Bitstream Concept

### 1.1 Definition

A bitstream image is a file that contains the bytes of every logical block on a storage device, in order. The first bytes of the image correspond to logical block 0. The last bytes correspond to the final logical block. The image preserves the exact arrangement of the device's logical view, including areas that no file currently uses.

The word bitstream is sometimes used loosely. Strictly, the image contains bytes, not individual bits. The important point is that nothing is filtered. The tool copies what the device returns for each address. No file system interpretation happens during acquisition.

### 1.2 What the image includes

A bitstream image includes several classes of data. It includes allocated file content. It includes file system metadata such as tables, directories, and journals. It includes deleted file remnants that remain in free space. It includes slack space at the end of allocated blocks. It includes partition tables, boot sectors, and hidden areas that the device exposes.

```mermaid
flowchart TD
  A["Device logical blocks"] --> B["Allocated file data"]
  A --> C["File system metadata"]
  A --> D["Unallocated space with remnants"]
  A --> E["Slack space"]
  A --> F["Boot and partition structures"]
  B --> G["Single bitstream image file"]
  C --> G
  D --> G
  E --> G
  F --> G
```

The diagram shows that many classes of data flow into one image file. An examiner later separates them with file system tools and carving. Because the image did not filter anything, the examiner can return to it and apply new methods as the case develops. A logical copy does not offer that flexibility.

### 1.3 Bitstream versus logical acquisition

A logical acquisition copies files and directories through a file system driver. It produces a set of files that the operating system can see. It is faster and smaller, but it omits deleted data, free space, and hidden metadata. A bitstream acquisition copies blocks without interpretation. It is slower and larger, but it preserves the whole logical view.

The choice affects what questions can be answered. A logical copy can answer what files were present at acquisition time. A bitstream image can also answer what remnants existed in free space. For most forensic cases, the bitstream image is the standard product. See `03-Evidence-Collection/` for the general comparison.

### 1.4 Why the image is evidence

The image is not just a working file. It is a preserved evidence product. Its hash is recorded at acquisition. It is stored read-only. Analysis happens on a working copy. A change to the image would undermine every finding derived from it. The examiner treats the image with the same care as the original device.

> [!note]+ Observation and interpretation
>
> An image that matches its recorded hash supports the statement that it was not changed since acquisition. It does not prove that the source device was preserved correctly before imaging.

### 1.5 A brief history of bitstream acquisition

Early forensic tools copied files one at a time. This reflected the tools available and the small disks of the time. Investigators soon realised that file copies missed deleted data and hidden areas. The practice shifted to copying the whole device at the block level. The term bitstream image came into use to describe a copy that preserves every addressable unit.

The shift changed what forensics could answer. Deleted file recovery, slack space analysis, and partition recovery all became possible. It also increased the size of evidence files, which drove the development of compression and container formats. Modern practice still rests on the same idea: copy everything the device exposes, then interpret later.

### 1.6 Why interpretation is delayed

A bitstream image is created without asking the file system what exists. This is deliberate. Any interpretation at acquisition time could introduce an assumption that later proves wrong. By copying raw blocks, the examiner preserves the data and keeps all interpretation for the analysis phase. A new tool or a new hypothesis can be applied to a working copy years later.

This separation also helps with encryption. If the examiner cannot determine the file system because blocks are encrypted, the image still preserves the bytes. A key found later may unlock the content. The image remains useful even when the initial analysis could not proceed.

### 1.7 Bitstream images and the chain of custody

The image is a transfer point in the chain of custody. The device is collected, the image is created, the image is stored, and working copies are issued. Each transfer is recorded with time, operator, and hash. A break in this chain makes the image harder to rely on. The examiner treats the image identifier as a key record that links all later analysis back to the device.

## 2. Technical Internals: Creating and Storing the Image

### 2.1 The acquisition path

The examiner connects the device through a write blocker. The imaging tool sends read commands for each logical block. The device returns bytes. The tool writes those bytes into an image file and computes a hash. The tool records the number of blocks read and any errors. The output is a raw or container image depending on the format chosen.

The device must remain stable during acquisition. A moving head on a magnetic disk may produce errors. A solid state drive may change internal mapping, but the logical view should remain consistent if the device is not being written. The examiner records whether the device was live or dead.

### 2.2 Image size and completeness

For a raw image, the expected size is the number of logical blocks multiplied by the logical block size. A 512 byte logical device with 1,000,000 blocks produces an image of 512,000,000 bytes. A mismatch suggests a partial acquisition or an added header. Container formats add metadata, so their file size differs from the device capacity. The examiner records the expected raw size separately. See [[Raw-Images]].

### 2.3 Raw and container storage

A bitstream image can be stored as a raw file or inside a container format. A raw file contains only disk bytes, in order. A container format wraps the same bytes with a header, metadata, and sometimes compression. The underlying disk bytes are the same when the container is decoded. The examiner states both the container format and the logical block size used inside it.

Common formats include raw, the Expert Witness Format, and AFF4. Each has different metadata support and tool compatibility. The choice does not change the logical bytes, but it changes how offsets are calculated when a tool reads the container file directly. See [[E01-Expert-Witness-Format]] and [[AFF-and-AFF4-Concepts]].

### 2.4 Compression and sparse storage

Some images are compressed to save space. Compression must be lossless, so that the decoded bytes match the source exactly. Raw images are not compressed. A sparse image stores repeated blocks, such as long runs of zeros, more efficiently. The examiner records whether compression or sparse storage was used. A decoded image should be verified against the source hash.

### 2.5 Hash computation during acquisition

Many tools compute a hash while reading the device. This hash covers the bytes as they were read. A second hash of the stored image should match. A difference means the image changed during or after writing. The examiner records the algorithm, commonly SHA-256 or MD5, and the value. A matching hash supports integrity but not authenticity.

### 2.6 Acquisition logs

The acquisition log records the device identifier, model, serial number, capacity, interface, tool name and version, hash, start and end time, timezone, and any errors. It is created during the acquisition, not reconstructed later. A log written from memory days later is less reliable. The examiner includes failed attempts.

### 2.7 Read errors and their handling

When a device returns a read error, the imaging tool records the logical address. Different tools respond differently. Some retry a fixed number of times, others skip the block and continue. The examiner chooses the behaviour before starting and records it. Unlimited retries on a failing disk can make the device worse. A controlled retry limit with a detailed log is preferred.

The resulting image contains a gap or a placeholder for the failed block. The examiner reports the number and addresses of failed blocks. No claim is made about their content. If a second acquisition succeeds, the second image is a separate evidence product. The two are compared, and the better copy is used for analysis with the reason recorded.

### 2.8 Image identifiers and manifests

Each image receives a unique identifier that links it to the case and device. A manifest lists the identifier, file name, hash, size, format, and storage location. The manifest is created at acquisition and checked after transfers. A working copy has its own identifier but records the source image. This structure lets an examiner trace any derived file back through the chain.

### 2.9 Verifying before and after analysis

The image hash is checked at acquisition and again before analysis begins. A mismatch at the second check means the image changed and must not be used. After analysis, the hash is checked again to confirm that the process did not affect the image. Working copies are hashed when created and when discarded. These checks are quick and prevent silent contamination.

## 3. Forensic Analysis: Strengths and Limits

### 3.1 What the examiner can observe

From a bitstream image, the examiner observes partition structures, boot sectors, file system metadata, allocated files, deleted entries, free space content, and slack space. The image supports many kinds of analysis because nothing was filtered. The examiner can apply new tools later without returning to the device.

The image does not show the physical medium. It does not include firmware hidden areas, spare flash pages that are no longer mapped, or data erased by TRIM before acquisition. A claim about those areas is outside the evidence.

### 3.2 Recovering deleted data

Deleted data recovery relies on old bytes remaining in the image. On a magnetic disk, deletion usually removes a pointer and leaves the content. The image captures that content. On a solid state drive, TRIM and garbage collection may have erased it before imaging. The image then shows clean free space. This is the main reason deleted recovery is not always possible. See [[Deleted-Data-Recovery]].

### 3.3 Supported and unsupported conclusions

| Observation | Supported conclusion | Unsupported conclusion |
|---|---|---|
| Old document text in free blocks | A copy existed in the logical view | Who wrote it or when |
| File system signature at partition start | A file system structure exists there | That the partition type is correct |
| Image hash matches acquisition hash | The image was not changed since acquisition | The device was lawfully collected |
| Uniform free space | The logical view holds a uniform value | That TRIM caused it |

The table shows the pattern repeated across the module. The image gives strong facts about bytes and weak facts about people.

### 3.4 Alternative explanations

Old content in free space may be a deleted file, an older version of a current file, or a fragment from a previous file system. Uniform free space may result from TRIM, secure erase, a cleanup tool, or a region never used. The examiner lists alternatives and uses file system metadata and logs to narrow them. Uncertainty is stated.

### 3.5 Correlation with file system records

A bitstream image is most powerful when raw content is correlated with file system records. A deleted directory entry that points to blocks still holding old content supports a recovery. A journal entry may place the deletion in time. Agreement across these sources raises confidence. The file system side is covered in `05-File-System-Analysis/`.

### 3.6 Partial images

A partial image lacks some blocks. The examiner records which ranges are missing and states that no conclusion can be drawn about them. A carved file found in the captured range is still useful. A file that spans a gap cannot be fully recovered. Labelling the image partial prevents a reader from assuming completeness.

### 3.7 Distinguishing image facts from device facts

An image fact is a statement about bytes in the image. A device fact is a statement about the physical device. The two are related but not identical. The image may contain a partition table at a known offset, which is an image fact. The device may have hidden firmware areas, which is a device fact that the image cannot show. A report that mixes the two levels can mislead.

The examiner labels each statement. "The image contains a GUID Partition Table header at LBA 1" is clear. "The disk had four partitions" is broader and should follow only after validation. This habit is a direct application of the rule that observation must stay separate from interpretation.

### 3.8 Why the image cannot prove when data was written

A bitstream image shows what bytes existed at acquisition time. It does not show when those bytes were written. Timestamps inside file systems provide time information, but they record system events under a system clock and can be changed. A raw block in free space carries no time at all. A claim about when a file was deleted therefore needs metadata, logs, or other sources. The image alone cannot supply it.

## 4. Practical Implementation: Working with Bitstream Images

### 4.1 Lab only rule

All commands below assume a prepared image. Do not write to evidence. Write output to a separate working directory.

> [!warning]+ Safety boundary
>
> Some commands can write if given the wrong flags. Check every command before execution and use prepared images only.

### 4.2 Confirming the image type

```bash
# Purpose: identify the file type of a prepared image.
# Install: file is part of coreutils on most Linux systems.
file evidence.raw
```

Expected output describes the file as data. Interpretation uses the acquisition record to confirm that it is a raw image. A common error is treating a container file as raw. The limitation is that `file` cannot validate forensic completeness.

### 4.3 Hashing the image

```bash
# Purpose: compute a SHA-256 hash of a prepared image.
# Install: coreutils provides sha256sum.
sha256sum evidence.raw
```

Expected output is a hash and path. Interpretation compares it with the recorded value. A common error is hashing a working copy. The limitation is that a hash says nothing about authenticity. See [[Disk-Image-Verification]].

### 4.4 A Python block reader

```python
# Objective: read and display one logical block from a raw image.
# Dependencies: Python 3 standard library only.
from pathlib import Path

def read_block(path: str, lba: int, block_size: int = 512) -> bytes:
    """Return one logical block from a raw image."""
    with Path(path).open("rb") as handle:
        handle.seek(lba * block_size)
        return handle.read(block_size)

data = read_block("evidence.raw", 0)
print("bytes:", len(data))
print("ends with boot signature:", data[-2:] == b"\x55\xaa")
```

The function computes the byte offset from the LBA and block size. Error handling should catch `FileNotFoundError` and short reads. The image is opened read only. Validation status: NOT_TESTED.

### 4.5 Windows hash

```powershell
# Purpose: hash a prepared image on a lab Windows system.
Get-FileHash -Algorithm SHA256 .\evidence.raw
```

Expected output is a hash. Interpretation compares with the acquisition record. A common error is hashing a mounted volume. The limitation is that only the file is covered.

### 4.6 Extracting a partition from an image

The `mmls` tool from The Sleuth Kit reports partition starts in sectors. An examiner can use that value with `dd` to extract a partition to a separate working file. The following example is read-only with respect to the image.

```bash
# Purpose: extract a partition from a prepared image into a working file.
# Install: The Sleuth Kit for mmls, coreutils for dd.
# Syntax: dd if=<image> of=<output> bs=512 skip=<start> count=<length> status=none
dd if=evidence.raw of=/cases/work/partition1.raw bs=512 skip=2048 count=204800 status=none
```

The `skip` value is the partition start in 512 byte sectors. The `count` value is the partition length in sectors. Both values must come from the partition table, not from guesswork. Expected output is a new file containing the partition bytes. A common error is reversing input and output. The limitation is that a wrong block size shifts the extracted range. Validation status: NOT_TESTED.

## 5. Advanced: Difficult Bitstream Cases

### 5.1 Hidden areas

A device may hide a region from the logical interface through a host protected area or device configuration overlay. A bitstream image taken through the normal interface does not include that region. Detecting it requires comparing reported capacity with native capacity. Acquisition of the full range needs a documented method. See [[Hidden-Data]].

### 5.2 Encrypted images

If a device encrypts all logical blocks, the bitstream image contains encrypted bytes. The structure of the image is unchanged, but the content is not readable. The examiner can still hash the image and document the presence of encryption. Analysis of file content requires the key. See [[Encrypted-Volumes]].

### 5.3 Damaged sectors

A read error leaves a gap or a substituted value in the image. The tool's error log records the address. The examiner reports the gap and avoids claims about its content. A second acquisition with different hardware may recover more. The two images are separate evidence products with separate hashes.

### 5.4 Large images and processing

Large images need efficient processing. Hashing and carving should be chunk based so memory use stays bounded. Work queues track progress. Output goes to a separate store. The examiner verifies that every block was processed. Automation must log tool versions and per image results.

### 5.5 Research and standards

Bitstream acquisition is supported by professional guidance and research. NIST SP 800-86 from August 2006 is old and should be read as historical guidance. SWGDE and ENFSI publish practice guidance, and DFRWS publishes research. Verify dataset licensing before using training images.

### 5.6 Reporting bitstream evidence

A report states the image format, logical block size, expected raw size, hash, and verification result. It states that analysis used a working copy. It describes any gaps or errors. It limits conclusions to the logical view captured by the image. This section tells the reader what the evidence can support.

### 5.7 Bitstream images of virtual machines

A virtual machine stores its disk in a file on a host. Copying that file while the virtual machine is off produces an image of the virtual disk's logical blocks. The host's file system and physical disk are not part of that image. A snapshot taken while the machine runs may include memory and device state and may not match a clean copy. The examiner records which method was used.

Virtual disk files may be sparse, meaning that unused areas are not physically stored. When copied, the sparse structure may be preserved or expanded. The extracted logical blocks are the same either way. The examiner records the format and verifies the hash of the decoded content. See `06-Operating-System-Security/` for virtualization background.

### 5.8 Retention and reuse of images

An image may be needed again years after a case closes. Retention policies define how long it is kept. The storage must remain readable and the hash manifest available. Periodic checks can detect media decay. When an image is reused for training or research, it should contain no real private data. Synthetic datasets from trusted sources are preferred. Verify licensing before redistribution.

### 5.9 Comparing images over time

Two images of the same device taken at different times can be compared. The comparison shows which logical blocks changed. A change may result from normal system use, an update, or a deliberate action. The comparison itself is a strong technical fact. The cause is an interpretation that needs other evidence. The examiner records the time of each image and the hash of each before comparing. Differences are reported as block ranges, not conclusions.

## 6. Common Mistakes and Misconceptions

- Assuming a bitstream image contains physical media beneath the logical interface.
- Confusing a container file size with the device capacity.
- Treating a matching hash as proof of authenticity.
- Analysing the image instead of a working copy.
- Ignoring read errors in the acquisition log.
- Claiming deleted data will be present on an SSD.
- Forgetting to record compression or sparse storage.

## 7. How This Note Fits the Module

This note explains bitstream images. [[Disk-Imaging]] covers the workflow. [[Raw-Images]], [[E01-Expert-Witness-Format]], and [[AFF-and-AFF4-Concepts]] cover formats. [[Disk-Image-Verification]] covers integrity. [[Deleted-Data-Recovery]] and [[File-Carving]] use the image. [[Disk-Forensic-Limitations]] covers the boundaries.

## 8. Summary

A bitstream image copies every logical block that a device exposes, preserving allocated data, metadata, free space, slack space, and boot structures. It differs from a logical copy by including areas that no file system currently uses. The image is an evidence product with its own hash and storage record. Analysis happens on a working copy. The image cannot show firmware hidden areas or data already erased. The examiner records format, size, hash, errors, and limits so that findings stay within what the evidence supports.

The value of a bitstream image grows over time. New tools and new questions can be applied to a working copy without touching the device. That is why acquisition discipline matters so much. A careful image taken once can support many later investigations. A careless image cannot be repaired after the evidence device is gone. The small cost of recording details at acquisition is far lower than the cost of an indefensible result later.

## Practical Reflections on Bitstream Images

A bitstream image is a promise that nothing was filtered. The examiner honours that promise by treating the image as a preserved product. Hashes, size checks, and error logs support the promise. Working copies keep analysis away from it. A case that follows these habits can return to the image years later with new tools and new questions. A case that does not may lose the chance to answer them.

The format chosen for storage does not change the underlying bytes. A raw file, an E01 container, and an AFF4 volume can all hold the same logical view. The examiner should be able to explain that equivalence in a report. A reader who understands it will not mistake container metadata for evidence from the device. Format knowledge is therefore part of accurate reporting, not just tool configuration.

## References

- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) - National Institute of Standards and Technology. August 2006. Historical guidance. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) - Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [ENFSI](https://enfsi.eu/) - European Network of Forensic Science Institutes. Accessed 2026-11-27.
- [DFRWS](https://dfrws.org/) - Digital Forensics Research Workshop. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) - National Institute of Standards and Technology. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) - Digital Corpora Project. Accessed 2026-11-27.
- [The Sleuth Kit Documentation](https://www.sleuthkit.org/sleuthkit/docs.php) - Brian Carrier. Accessed 2026-11-27.
- [dc3dd documentation](https://SourceForge.net/p/dc3dd/) - dc3dd project. Accessed 2026-11-27.
