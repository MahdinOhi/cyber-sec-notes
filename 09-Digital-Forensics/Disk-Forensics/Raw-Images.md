---
title: Raw Images
aliases:
  - Raw Forensic Images
  - DD Images
tags:
  - digital-forensics
  - disk-forensics
  - image-formats
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Images and Recovery
difficulty: intermediate
---

# Raw Images

> [!info]+ Key idea
>
> A raw image is the simplest forensic image format. It contains the disk bytes in order with no header or metadata, so offsets map directly to logical block addresses but the examiner must record device details separately.

Raw images are the most basic and most widely supported image format. A raw image file contains the bytes of the device in logical order, starting with logical block 0. There is no container header, no compression, and no embedded metadata. That simplicity is both a strength and a weakness. Offsets are easy to calculate, but all context must live in the acquisition record.

This note explains the raw format, its structure, and how it compares with container formats. It covers size checks, offset calculations, and verification. The forensic sections describe supported conclusions and limitations. The practical section gives read-only commands on prepared images. The advanced section covers sparse files, split images, and virtual disk formats.

## 1. Fundamentals: The Raw Format

### 1.1 Definition

A raw image is a file whose bytes are exactly the logical blocks of the source device, in order. The first 512 or 4096 bytes correspond to logical block 0. The next block corresponds to logical block 1, and so on. The file has no header that describes the acquisition. Any metadata about the device must be kept in a separate record.

The format is sometimes called a dd image because the `dd` utility was historically used to create it. Other tools can produce the same byte layout. The important property is the absence of a container. A tool that reads a raw image can seek directly to an offset without decoding a header.

### 1.2 Why raw images are common

Raw images are common because almost every forensic tool can read them. They are simple to verify with a standard hash. They can be mounted read-only on many operating systems. They can be processed by scripts that seek to known offsets. Their simplicity makes them a good choice when tool compatibility matters more than file size.

The format is also the reference point for other formats. An Expert Witness Format or AFF4 image stores the same disk bytes inside a container. When those containers are decoded, the result is equivalent to a raw image. Understanding raw images therefore helps the examiner understand every format. See [[E01-Expert-Witness-Format]] and [[AFF-and-AFF4-Concepts]].

### 1.3 The absence of metadata

A raw image does not record the device model, serial number, acquisition time, tool, or hash. All of those facts must be written in the acquisition record. A raw image found without its record is a file with no context. Another examiner cannot tell where it came from or whether it is complete. The examiner treats the record as inseparable from the image.

```mermaid
flowchart TD
  A["Device logical blocks"] --> B["Raw image file with no header"]
  A --> C["Separate acquisition record"]
  B --> D["Direct offset calculation"]
  C --> E["Identity and integrity context"]
  D --> F["Analysis working copy"]
  E --> F
```

The diagram shows that a raw image and its record are two products that must be joined during analysis. The image supplies bytes. The record supplies identity and integrity. A finding that uses both is stronger than one that uses only the image.

### 1.4 Size and completeness

The expected size of a raw image is the number of logical blocks multiplied by the logical block size. An examiner can compute this from the device capacity recorded at acquisition. A match supports completeness. A smaller image suggests a partial acquisition. A larger image suggests an added header or a wrong unit conversion.

The examiner states the logical block size used in the calculation. A device reported as 1 terabyte may hold about 1,000,000,000,000 bytes, while an operating system may report about 931 gibibytes. Mixing decimal and binary units produces a false mismatch. See [[Sector-Size]].

> [!note]+ Observation and interpretation
>
> A raw image whose size matches the expected capacity supports the statement that the byte count is consistent. It does not prove that every block was read successfully or that the image is authentic.

### 1.5 Common file extensions and naming

Raw images often use extensions such as `.raw`, `.dd`, `.img`, or `.bin`. The extension does not guarantee the format. A file named `.img` may be a container, and a file named `.E01` is not raw. The examiner identifies the format from the acquisition record and from the file's first bytes, not from the name alone. A raw image begins with the first logical block of the device, which often contains a boot signature or partition structure.

Naming conventions help manage large cases. A name may include the case number, evidence identifier, and acquisition date. A hash may be stored in a separate manifest rather than in the name. Consistent naming reduces the chance of analysing the wrong image. The examiner records the exact file name in every report.

### 1.6 Advantages and disadvantages in practice

Raw images have clear advantages. They need no decoding library. Offsets are simple. Hashes can be computed by any tool. They can be read by scripts and by almost every forensic product. These properties make them useful as a reference copy that remains readable even if a vendor tool disappears.

The disadvantages are also clear. They are large because they store every byte, including long runs of zeros. They carry no metadata. A raw image must travel with its record or risk becoming anonymous data. An examiner may choose to keep a raw reference image and a compressed working container, gaining both durability and convenience.

### 1.7 Raw images in the evidence chain

A raw image is a transfer point. The device is imaged, the image is hashed and stored, and working copies are issued. Each step is recorded. If the image is copied to another storage medium, the copy is hashed and compared. A reader of the final report should be able to follow the image from device to analysis through the records. A raw image without this chain is difficult to defend.

## 2. Technical Internals: Offsets, Hashes, and Mounting

### 2.1 Direct offset mapping

In a raw image, byte offset equals logical block address multiplied by logical block size. LBA 2048 begins at byte 1048576 when the block size is 512. This direct mapping is the main advantage of the format. A script can seek to any structure with simple arithmetic. A container format would require the examiner to add a header offset or use a decoding library.

The mapping assumes that the image begins at logical block 0. If an acquisition started at a different address, all offsets shift. The examiner confirms that the first block contains the expected boot or partition structure before relying on the mapping.

### 2.2 Hash verification

A raw image can be hashed with any standard tool. The hash covers every byte in the file. The examiner compares it with the hash recorded at acquisition. A match shows that the file was not changed. The algorithm and value are recorded. A raw image has no internal checksum, so the external hash is the only integrity check.

### 2.3 Mounting raw images read-only

Many operating systems can mount a raw image as a loop device with the read-only option. This lets an examiner browse the file system with normal tools. The read-only option is essential. Without it, the operating system may write journal updates or access times into the image. The examiner mounts a working copy, never the verified image.

On Linux, the `mount` command with the `ro` and `loop` options can attach a raw image. The offset option is needed when the file system starts inside a partition. The offset is the partition start LBA multiplied by the logical block size. A wrong offset causes a mount failure or an error about an invalid file system.

### 2.4 Split raw images

Large images are sometimes split into parts to fit storage limits. Each part contains a range of disk bytes in order. A tool that understands split images can read them as one continuous stream. The examiner records the part names and order. A hash can be computed over the concatenation of parts. Splitting does not change the bytes, only their storage.

### 2.5 Sparse raw images

A sparse file lets the file system store long runs of zeros without allocating physical space. The logical bytes are still zeros when read. A raw image created as sparse may occupy little physical storage while appearing full size. A hash of the file reads the logical bytes and produces the same value as a non-sparse copy. The examiner records whether sparse storage was used because it affects physical storage planning.

### 2.6 Raw images and virtual disks

Some virtual disk formats store bytes in a raw layout. A raw virtual disk file may be identical in structure to a forensic raw image. A difference is that a virtual disk is used by a running machine and may be sparse or snapshotted. An examiner copies the file while the machine is off when possible. The report states that the source was a virtual disk file, not a physical device.

### 2.7 Verify the first block before calculating offsets

Before using direct offset arithmetic, the examiner checks the first block. A classic MBR ends with the bytes 55 AA. A GPT disk begins with a protective MBR at LBA 0 and a header with the string `EFI PART` at LBA 1. A device with an unusual logical block size places these structures at different byte offsets. A quick hex dump confirms which interpretation fits. This check prevents the common error of assuming a 512 byte block on a 4096 byte logical device.

### 2.8 Imaging tools that produce raw output

Several tools can produce raw images. The `dd` utility is general purpose and powerful but easy to misuse. Forensic variants such as dc3dd add progress reporting and integrated hashing. The `ddrescue` tool is designed for failing media and logs recoverable blocks. An examiner selects the tool based on the condition of the device and records the version. A tool designed for forensics is preferred on evidence because it logs errors.

### 2.9 Handling image errors

A raw image has no internal error log. The tool's output must be preserved as part of the record. If an error occurs, the examiner saves the log and describes the gap. A missing block in a raw image is indistinguishable from a block that was intentionally filled with a pattern unless the log explains it. This is one reason a container with metadata can be useful. The examiner keeps both the raw image and the tool log.

## 3. Forensic Analysis: Working With Raw Images

### 3.1 Observable facts

A raw image shows the disk bytes at acquisition time. The examiner observes partition tables, boot sectors, file system structures, allocated files, deleted remnants, and free space. The direct offset mapping makes these structures easy to locate if the block size is known.

The image does not show the device identity, acquisition time, or tool. Those facts come from the record. A report that uses the image must cite the record for any statement about identity or integrity.

### 3.2 Supported and unsupported conclusions

| Observation | Supported conclusion | Unsupported conclusion |
|---|---|---|
| GPT magic at byte 512 | A GPT signature exists at that offset | The image is from a specific device |
| Image hash matches record | The file was not changed since recording | The acquisition was correct |
| Image size matches capacity | Byte count is consistent | No read errors occurred |
| File system mounts read-only | A file system structure is present | The file system was healthy |

The table shows that raw images provide strong byte level facts and weak provenance facts. Provenance comes from records.

### 3.3 Alternative explanations

A raw image with an unexpected first block may have been taken with an offset, may contain a container header, or may start at a non zero address. A mount failure may result from a wrong offset, a damaged file system, or encryption. The examiner tests each explanation. A hex dump of the first sectors and a check of the recorded layout usually resolve the question.

### 3.4 Correlation with the acquisition record

The record supplies the device identifier, capacity, block size, hash, tool, and time. The examiner checks that the image matches each value. A mismatch is a finding that must be explained before analysis continues. A raw image without a record cannot be tied to a device with confidence. The examiner states that limitation.

### 3.5 Reporting raw images

A report states the file name, size, logical block size, hash algorithm and value, and the source device identifier from the record. It states that offsets were calculated from the start of the file. It describes the working copy used for analysis. This lets another examiner repeat the work with the same coordinates.

### 3.6 Evidence boundaries in a raw file

A raw image has no internal labels. Every byte is indistinguishable from every other byte until a tool interprets it. This is a strength because it avoids early assumptions. It is also a limitation because a reader cannot tell which parts of the file are partition tables, which are file data, and which are free space. The examiner supplies that interpretation and records the method. A finding should name both the byte offset and the structure it belongs to.

### 3.7 Working with unknown block sizes

When the logical block size is unknown, the examiner uses known structures to infer it. A boot signature at byte 510 supports a 512 byte block. A GPT magic at byte 4096 supports a 4096 byte logical block. A file system superblock at a known partition offset provides a third check. The examiner states the inferred size and the evidence for it. If the checks disagree, the image may have a header or be damaged. This is resolved before deeper analysis.

### 3.8 Raw images and deleted data

Because raw images preserve free space, they are the preferred input for deleted file recovery. The examiner can carve for file signatures across the whole file. On a magnetic disk, old content may remain until overwritten. On a solid state drive, TRIM may have removed it before acquisition. The raw format does not change this behaviour. It only preserves what the device exposed. See [[Deleted-Data-Recovery]] and [[File-Carving]].

## 4. Practical Implementation: Raw Image Inspection

### 4.1 Lab only rule

All commands below assume a prepared raw image. Do not write to evidence. Output goes to a separate working directory.

> [!warning]+ Safety boundary
>
> Mounting an image read-write can change it. Always pass the read-only option when mounting a working copy.

### 4.2 Identifying and hashing

```bash
# Purpose: identify and hash a prepared raw image.
# Install: file and sha256sum are part of coreutils.
file evidence.raw
sha256sum evidence.raw
```

Expected output is a file type description and a hash. Interpretation compares the hash with the acquisition record. A common error is hashing a symbolic link target that is not the image. The limitation is that a hash says nothing about provenance.

### 4.3 Inspecting the first sector

```bash
# Purpose: display the first 512 bytes of a prepared raw image.
# Install: xxd from vim-common.
xxd -l 512 evidence.raw
```

Expected output is a hex dump. Interpretation looks for a boot signature and partition entries. A common error is assuming that the dump shows the physical sector layout. The limitation is that it shows logical bytes only.

### 4.4 A Python raw offset reader

```python
# Objective: read bytes at a logical block address in a raw image.
# Dependencies: Python 3 standard library only.
from pathlib import Path

def read_at_lba(path: str, lba: int, size: int = 512) -> bytes:
    """Return one logical block from a raw image."""
    with Path(path).open("rb") as handle:
        handle.seek(lba * size)
        return handle.read(size)

block = read_at_lba("evidence.raw", 1)
print("bytes:", len(block))
print("starts with GPT magic:", block[:8] == b"EFI PART")
```

The function opens the image read only and seeks to the calculated offset. Error handling should catch `FileNotFoundError` and short reads. The evidence-integrity implication is that no write occurs. Validation status: NOT_TESTED.

### 4.5 Read-only mount on Linux

```bash
# Purpose: mount a partition from a prepared image read-only.
# Install: util-linux provides mount with loop support.
# Privileges: root or sudo required.
# Syntax: sudo mount -o ro,loop,offset=1048576 <image> /mnt/lab
sudo mount -o ro,loop,offset=1048576 evidence.raw /mnt/lab
```

The offset is the partition start LBA multiplied by 512. The `ro` flag prevents writes. Expected result is a read-only mounted file system at the mount point. A common error is a wrong offset, which causes a mount failure. The limitation is that mounting may still update in-memory state but cannot write to the working copy. Validation status: NOT_TESTED.

### 4.6 Windows image access

On Windows, a raw image can be read with forensic tools rather than mounted directly. PowerShell can hash the file.

```powershell
# Purpose: hash a prepared raw image on a lab Windows system.
Get-FileHash -Algorithm SHA256 .\evidence.raw
```

Expected output is a hash. Interpretation compares with the record. The limitation is that Windows does not natively mount raw disk images read-only without third-party tools.

### 4.7 A Python completeness check

This example checks whether an image size is a whole multiple of a stated logical block size. It is read-only.

```python
# Objective: check whether a raw image size fits a whole number of blocks.
# Dependencies: Python 3 standard library only.
from pathlib import Path

size = Path("evidence.raw").stat().st_size
for block_size in (512, 4096):
    whole, remainder = divmod(size, block_size)
    print(block_size, "blocks:", whole, "remainder:", remainder)
```

A remainder of zero is consistent with that block size. A nonzero remainder suggests a header or a wrong assumption. Error handling should catch `FileNotFoundError`. Validation status: NOT_TESTED.

## 5. Advanced: Split, Sparse, and Virtual Cases

### 5.1 Working with split images

A split raw image is a set of files that form one stream. The examiner uses a tool that understands the naming pattern or concatenates the parts in order. The concatenated stream can be hashed and treated as a raw image. The parts must be kept together and recorded. A missing part makes the image incomplete.

### 5.2 Sparse file implications

A sparse raw image may show a large logical size with a small physical size. A backup tool that ignores sparseness may expand it to full size, which is correct in logical terms. A hash of the expanded file should match the original. The examiner records both logical and physical sizes when sparse storage is used.

### 5.3 Raw images from virtual machines

A raw virtual disk file may be captured while the virtual machine is off. The examiner records the virtual disk format and the hypervisor. If the file is sparse, the same considerations apply. A snapshot taken while the machine runs captures a point in time that may include memory state. The examiner states which method was used.

### 5.4 Raw images and encryption

An encrypted device produces a raw image of encrypted bytes. The file structure is normal, but the content is not readable. The examiner can hash the image and document the presence of high entropy data. Some encryption schemes leave a small unencrypted boot area, which may be visible. See [[Encrypted-Volumes]].

### 5.5 Research and standards

Raw images are simple but still require careful practice. NIST SP 800-86 from August 2006 is old and should be read as historical guidance. SWGDE and ENFSI publish practice guidance, and DFRWS publishes research. Trusted image sets from NIST CFReDS and Digital Corpora support practice. Verify licensing before use.

### 5.6 Choosing raw versus container formats

The choice depends on the case. Raw images offer maximum compatibility and simple offsets. Containers offer metadata, compression, and error detection. An examiner may create both from the same source. The raw image is the reference copy. The container is used for workflow convenience. Both hashes are recorded.

### 5.7 Converting between formats

A container image can be exported to raw by decoding its data stream. The resulting raw image should be byte identical to the original disk view. The examiner hashes the export and compares it with the acquisition hash. A mismatch means the export is wrong or the container contains more than the disk bytes. Some formats allow gaps or multiple streams, so the examiner reads the format documentation before converting. The raw export becomes a derivative product with its own record.

### 5.8 Long term readability

A raw image is likely to remain readable for years because it needs no special software. A container format depends on tools that may change or disappear. This is one reason to keep a raw reference copy. Storage media, file systems, and checksums also change. A periodic integrity check confirms that the image still matches its hash. A report should state where the image is stored and how it can be verified.

## 6. Common Mistakes and Misconceptions

- Losing the acquisition record that gives the raw image its context.
- Assuming the image starts at logical block 0 without checking.
- Mounting an image read-write instead of read-only.
- Using the wrong offset when mounting a partition.
- Comparing decimal and binary capacities as if they were the same.
- Forgetting that sparse files have different logical and physical sizes.
- Believing a hash proves provenance.

## 7. How This Note Fits the Module

This note explains raw images. [[Bitstream-Images]] covers the acquisition concept. [[E01-Expert-Witness-Format]] and [[AFF-and-AFF4-Concepts]] cover container formats. [[Disk-Image-Verification]] covers integrity. [[File-Carving]] uses raw offsets. [[Disk-Forensic-Limitations]] covers the boundaries.

## 8. Summary

A raw image contains disk bytes in order with no header or metadata. Its strength is direct offset mapping and broad tool support. Its weakness is that provenance must be recorded separately. The examiner verifies size and hash, mounts only working copies read-only, and states the logical block size used for calculations. Split, sparse, and virtual cases need extra documentation. A raw image is a reference product that can support many later analyses when its record is preserved.

## Practical Reflections on Raw Images

Raw images reward careful naming and record keeping. Because the file carries no identity, every fact must live outside it. The examiner writes the device identifier, the hash, and the block size into the acquisition record. A raw image separated from that record is difficult to use. A container format hides this problem by carrying some metadata, but it introduces a different dependency on tool support. Neither approach removes the need for discipline.

The direct offset mapping of a raw image is its greatest convenience and its greatest risk. It makes scripts simple, but it also makes a wrong block size silently wrong. An examiner who assumes 512 byte blocks on a 4096 byte logical image will calculate every offset incorrectly. A quick check of known structures at the first sectors catches this before it spreads through the analysis. Small checks at the start prevent large errors later.

## References

- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) - National Institute of Standards and Technology. August 2006. Historical guidance. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) - Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [ENFSI](https://enfsi.eu/) - European Network of Forensic Science Institutes. Accessed 2026-11-27.
- [DFRWS](https://dfrws.org/) - Digital Forensics Research Workshop. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) - National Institute of Standards and Technology. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) - Digital Corpora Project. Accessed 2026-11-27.
- [The Sleuth Kit Documentation](https://www.sleuthkit.org/sleuthkit/docs.php) - Brian Carrier. Accessed 2026-11-27.
- [GNU dd invocation](https://www.gnu.org/software/coreutils/manual/html_node/dd-invocation.html) - GNU Project. Accessed 2026-11-27.
