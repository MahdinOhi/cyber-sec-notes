---
title: E01 Expert Witness Format
aliases:
  - Expert Witness Format
  - EnCase E01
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

# E01 Expert Witness Format

> [!info]+ Key idea
>
> The Expert Witness Format, commonly called E01, stores a forensic image in compressed blocks with per block checks, case metadata, and a stored hash of the evidence. It is widely supported and lets an examiner verify both the whole image and individual chunks.

E01 is one of the most common forensic image formats. It was introduced with EnCase and has become a de facto standard. Unlike a raw image, an E01 file carries metadata and integrity information inside the container. This note explains the structure, the verification process, and the limits of what the format proves.

The note follows the five-level structure of the module. It begins with the purpose and contents of E01. It then describes sections, blocks, compression, and hashes. The forensic sections cover verification, metadata, and supported conclusions. The practical section gives read-only commands with open source tools. The advanced section covers segmentation, damaged blocks, and format comparison.

## 1. Fundamentals: What E01 Provides

### 1.1 Definition and purpose

The Expert Witness Format is a container format for forensic disk images. It stores the disk bytes in chunks, adds a checksum to each chunk, records case metadata, and stores a hash of the original evidence. The common file extension is `.E01`. Larger acquisitions can be split across `.E01`, `.E02`, and later segments.

The purpose is to make an image both compact and verifiable. Compression reduces storage needs. Per block checks help locate corruption. Metadata keeps case details with the data. The stored hash supports integrity verification without a separate manifest, although a separate record is still recommended.

### 1.2 What the file contains

An E01 file contains several kinds of information. It contains the disk bytes in sequence. It contains a header with a signature and metadata fields. It contains a table of block descriptors with offsets and checksums. It contains a section with the hash of the evidence. It may contain a section recording read errors.

```mermaid
flowchart TD
  A["E01 file header with signature"] --> B["Case metadata section"]
  B --> C["Block descriptor table"]
  C --> D["Compressed data blocks"]
  D --> E["Error section if any"]
  E --> F["Done section with evidence hash"]
```

The diagram shows the logical flow through an E01 file. The header identifies the format. Metadata describes the case. The descriptor table lists each block. Data blocks hold the compressed bytes. An error section records bad sectors. The done section records the hash. An examiner uses tools that decode this structure rather than parsing it by hand.

### 1.3 Metadata fields

E01 can store case information such as case name, examiner name, description, acquisition date, evidence number, and notes. These fields are entered at acquisition time. They travel with the image. An examiner should check them against the acquisition record. A mismatch may reflect a data entry error or a later change. Metadata is helpful context but is not proof of integrity.

### 1.4 Compression

E01 typically compresses data with a lossless algorithm. Lossless means the decoded bytes are identical to the original. Compression is applied per block, so a corrupt block affects only that chunk. Highly compressible data, such as long runs of zeros, shrinks greatly. Random or encrypted data does not compress well. The examiner records the compression setting used.

> [!note]+ Observation and interpretation
>
> A stored hash in an E01 file supports a statement about integrity when it matches a computed hash. It does not prove that the acquisition method was correct or that the image contains hidden device areas.

### 1.5 A brief history of E01

E01 was created as part of the EnCase forensic suite when there was no open standard for forensic images. Raw images were simple but carried no metadata and no error information. The new format added compression, case details, and per block verification. It became widely used because EnCase was widely used. Other vendors added support, and open source tools later documented and implemented the format.

The history explains why E01 has both strengths and quirks. It was designed before modern hash algorithms were common, so MD5 appears in older files. It was designed around 512 byte sectors, so block sizes are often expressed in sectors. An examiner who understands this background can read older images without assuming they are defective.

### 1.6 Why compression matters in practice

A disk image of a modern drive can be very large. Compression reduces the storage needed and the time to copy an image between systems. Long runs of zeros compress extremely well, which is common in new or lightly used disks. Encrypted and compressed file content does not compress further. The examiner records the compression level because it affects file size but not decoded content.

Compression is lossless, so the decoded bytes match the source. A failure in the compressed stream affects the affected block. This is why per block checks are useful. An examiner who sees a verification failure can identify the sector range and decide whether the rest of the image is usable.

### 1.7 Metadata as contextual evidence

The metadata fields in E01 are entered by the person acquiring the image. They can be useful in a case, but they are self reported. A case name or examiner name does not prove who performed the acquisition. The acquisition record and the chain of custody are the authoritative sources. The examiner compares the two and records any disagreement. A typo in metadata is common and does not necessarily indicate tampering.

## 2. Technical Internals: Sections and Verification

### 2.1 File structure

An E01 file begins with a signature that identifies the format. It contains sections, each with a type identifier and length. Common section types include a header section, a volume section, a data section, an error section, and a done section. The data section holds block descriptors followed by compressed data. The done section holds the MD5 hash of the acquired evidence.

The examiner does not usually parse these bytes manually. Tools such as `ewfinfo` read the structure and report its fields. Knowing the structure still matters because it explains where integrity information lives and why a damaged block does not necessarily corrupt the whole image.

### 2.2 Block descriptors

Disk bytes are stored in fixed size chunks. A common setting is 64 sectors per chunk, which is 32 kilobytes with 512 byte sectors. Each chunk has a descriptor that records its checksum, the number of sectors, the starting sector, and the compressed size. The checksum is a cyclic redundancy check over the chunk. A tool verifies each chunk when reading it.

This design has a forensic advantage. If one block is corrupted, the examiner can identify the affected sector range. A raw image would show a hash mismatch for the whole file without locating the problem. Per block checks make E01 useful for long term storage.

### 2.3 The stored hash

The done section stores an MD5 hash of the evidence. Some implementations also support SHA-256. The examiner computes the hash of the decoded data and compares it with the stored value. A match supports the statement that the decoded bytes match what was acquired. The algorithm matters because MD5 is weaker than SHA-256. A report should name the algorithm.

The stored hash is inside the file. A person who edits the file could also edit the hash. A separate hash manifest created at acquisition provides independent support. The examiner keeps both. Agreement between them is stronger than either alone.

### 2.4 Error recording

If the imaging tool encounters a read error, it records the sector range in an error section. The affected chunk may contain placeholder bytes. An examiner reads the error section before analysis. A claim about the content of an unreadable range is not supported. The error record also explains why the image may differ from a later acquisition.

### 2.5 Verification tools

Open source tools from the libewf project support E01. `ewfinfo` displays metadata. `ewfverify` checks block checksums and the stored hash. `ewfmount` mounts the image read-only through a FUSE layer. `ewfacquire` creates images on lab disks. Each tool records its version. The examiner uses read-only operations on evidence images.

### 2.6 Segmentation

Large acquisitions can be stored in several files. The first is `.E01`, followed by `.E02`, `.E03`, and so on. Tools read them as one logical image when the names follow the expected pattern. A missing segment makes the image incomplete. The examiner records all segment names and verifies the set as a whole.

### 2.7 How block verification works

When a tool reads an E01 image, it decompresses each block and recomputes the checksum stored in the descriptor. A match shows that the block was not corrupted since acquisition. A mismatch shows that the block bytes no longer match the descriptor. The tool reports the sector range so the examiner can assess the impact. A single failed block may affect only 32 kilobytes of disk data.

This fine grained check is more informative than a whole file hash. A whole file hash tells you that something changed. A block check tells you where. The examiner records both. A block failure may result from storage decay rather than deliberate change. The cause cannot be determined from the check alone.

### 2.8 Hash algorithms in E01

Older E01 files commonly store an MD5 hash of the evidence. Newer tools may store SHA-256 as well. A report should state which algorithm is present. If only MD5 is stored, the examiner computes a stronger hash from the decoded data and records it separately. A match on MD5 still supports integrity, but a second algorithm gives better long term assurance.

The stored hash covers the decoded disk bytes, not the container file. Hashing the E01 file itself produces a different value. Both values are useful. The container hash detects changes to metadata and compression. The decoded hash detects changes to the evidence bytes.

### 2.9 Reading the error section

The error section records sectors that the imaging tool could not read. An examiner reads it before interpreting free space or deleted data. A range listed as unreadable cannot support a claim about its content. If a carved file spans that range, the file is incomplete. The error section also helps explain differences between two images of the same device. A second acquisition might read some of the previously failed sectors.

## 3. Forensic Analysis: Integrity and Interpretation

### 3.1 Observable facts

From an E01 image, the examiner observes the decoded disk bytes. From the container, the examiner observes the metadata fields, block checksums, error section, and stored hash. These are separate facts. A valid block checksum says the chunk matches its recorded check value. A matching evidence hash says the decoded data matches the stored value. Neither proves authenticity.

### 3.2 Verification results and meaning

Verification can produce several outcomes. All block checks and the stored hash match. A block check fails but the hash matches, which is unusual and suggests a metadata problem. The stored hash does not match, which suggests change or a wrong comparison. An error section lists unreadable sectors. Each outcome has a different response. The examiner records the exact result.

### 3.3 Supported and unsupported conclusions

| Observation | Supported conclusion | Unsupported conclusion |
|---|---|---|
| Stored hash matches computed hash | Decoded bytes match the recorded hash | The acquisition was lawful |
| Block checksum valid | That chunk matches its check value | The chunk is authentic |
| Metadata lists an examiner name | The field contains that name | That person performed the acquisition |
| Error section lists sectors | The tool recorded read errors there | What those sectors contained |

The table shows the usual boundary. Format level checks support technical statements about the file. They do not prove provenance or content.

### 3.4 Alternative explanations

A hash mismatch may result from a changed file, a wrong algorithm, a damaged segment, or a comparison against the wrong image. A metadata mismatch may result from a typing error or a later edit. An error section may reflect a failing disk, a poor connection, or a tool setting. The examiner lists alternatives and checks the acquisition record.

### 3.5 Correlation with the acquisition record

The acquisition record supplies the device identifier, time, tool version, and hash. The E01 metadata supplies fields entered at acquisition. A comparison between them can reveal errors. A hash in the manifest should match the stored hash. Agreement supports the record. Disagreement must be explained before the image is relied on.

### 3.6 Reporting E01 evidence

A report states the image file names, format version, compression setting, metadata fields of interest, hash algorithm and value, verification result, and any error sections. It states that analysis used a working copy. A reader can then judge the integrity of the image and reproduce the verification.

### 3.7 Separate metadata claims from byte claims

A metadata field is a claim entered by a tool operator. A decoded disk byte is data read from the device. They belong to different evidence layers. A report should not use a metadata field to prove a fact about the disk. For example, a description that says "laptop evidence" does not prove that the source was a laptop. The device identifier in the acquisition record supports that statement. Keeping the layers separate prevents a small annotation from becoming an unsupported finding.

### 3.8 What verification does not cover

E01 verification covers the container and its stored checks. It does not cover the physical device before acquisition. It does not prove that the write blocker worked. It does not prove that hidden device areas were captured. It does not prove that the person named in metadata performed the work. These are separate questions answered by records, procedures, and other evidence. A report should state what verification established and stop there.

### 3.9 Working copies from E01

The examiner creates a working copy by exporting or mounting the image. An export produces a raw file that can be hashed. A mount produces a virtual view that must not be written. In both cases the original E01 remains unchanged. If a working copy is contaminated, it is discarded. A new copy is created from the verified image. This habit is the same as for raw images.

## 4. Practical Implementation: E01 Tools

### 4.1 Lab only rule

All commands below assume a prepared E01 image. Do not acquire evidence with untested tools. Output goes to a separate working directory.

> [!warning]+ Safety boundary
>
> Mounting an image read-write can change derived data. Use read-only options and work on copies.

### 4.2 Displaying metadata

```bash
# Purpose: display metadata from a prepared E01 image.
# Install: libewf tools package.
# Syntax: ewfinfo <image.E01>
ewfinfo evidence.E01
```

Expected output includes case name, examiner, description, acquisition date, compression, and sector count. Interpretation compares fields with the acquisition record. A common error is reading only the first segment of a set. The limitation is that metadata is self reported by the tool that created the image.

### 4.3 Verifying the image

```bash
# Purpose: verify block checksums and stored hash of a prepared E01 image.
# Install: libewf tools package.
# Syntax: ewfverify <image.E01>
ewfverify evidence.E01
```

Expected output reports progress and a final result for the hash. Interpretation looks for a match. A common error is verifying a partial segment set. The limitation is that a match does not prove authenticity.

### 4.4 Mounting read-only

```bash
# Purpose: mount a prepared E01 image read-only through FUSE.
# Install: libewf tools and FUSE support.
# Syntax: ewfmount <image.E01> <mountpoint>
ewfmount evidence.E01 /mnt/ewf
```

Expected result is a virtual raw file under the mount point that tools can read. Interpretation uses that file as the decoded image. A common error is mounting without proper FUSE permissions. The limitation is that the mount is a view, not a copy. Validation status: NOT_TESTED.

### 4.5 Exporting to raw

```bash
# Purpose: export a prepared E01 image to a raw working file.
# Install: libewf tools package.
# Syntax: ewfexport -t <output.raw> <image.E01>
ewfexport -t /cases/work/evidence.raw evidence.E01
```

Expected output is a raw file with decoded disk bytes. The examiner hashes it and compares with the acquisition hash. A common error is exporting only one segment. The limitation is that the export is a derivative product with its own record.

### 4.6 Windows access

EnCase and other commercial tools read E01 natively. On a lab Windows system, PowerShell can hash the E01 file itself.

```powershell
# Purpose: hash an E01 container file on a lab Windows system.
Get-FileHash -Algorithm SHA256 .\evidence.E01
```

Expected output is a hash of the container file. Interpretation differs from hashing decoded disk bytes. A report should state which was hashed.

### 4.7 A Python check of the file signature

This example reads the first bytes of an E01 file and reports whether they match the expected signature. It is read-only.

```python
# Objective: check the signature at the start of an E01 file.
# Dependencies: Python 3 standard library only.
from pathlib import Path

with Path("evidence.E01").open("rb") as handle:
    prefix = handle.read(16)
print("prefix bytes:", prefix)
print("looks like E01:", prefix.startswith(b"EVF"))
```

The first bytes of an E01 file contain a signature beginning with `EVF`. A True result is consistent with the format but does not prove that the file is complete or valid. Error handling should catch `FileNotFoundError`. Validation status: NOT_TESTED.

## 5. Advanced: Segmentation and Comparison

### 5.1 Damaged or incomplete segments

A missing segment makes an E01 set incomplete. A damaged block affects only its sector range. The examiner identifies the gap from the error section or from verification output. A claim about the missing bytes is not supported. A new acquisition from the device may be needed if the device is still available.

### 5.2 E01 with encrypted evidence

An encrypted disk can be stored in E01 like any other device. The container is valid and verifies, but the decoded bytes are encrypted. The examiner can report the integrity of the container and the presence of high entropy data. Content analysis requires the key. See [[Encrypted-Volumes]].

### 5.3 Comparison with raw and AFF4

E01 offers metadata and per block checks. Raw offers simplicity and direct offsets. AFF4 offers a flexible metadata model and multiple streams. The choice depends on workflow and tool support. An examiner may keep a raw reference copy and use E01 for daily work. Format choice does not change the decoded disk bytes.

### 5.4 Large scale E01 workflows

Fleet acquisitions produce many E01 sets. Automation verifies each set and records metadata, hash, and errors. A queue tracks segment completeness. Flagged sets are reviewed manually. The tool version is recorded for every verification. Results are written to a separate store.

### 5.5 Research and standards

E01 is widely used but originated as a vendor format. Open source documentation and tools support it. NIST SP 800-86 from August 2006 is old and should be read as historical guidance. SWGDE and ENFSI publish practice guidance, and DFRWS publishes research. Verify tool behaviour against current documentation.

### 5.6 Reporting container integrity separately

A report should distinguish the hash of the container file from the hash of the decoded evidence. These are different values that answer different questions. The container hash shows whether the file changed. The decoded hash shows whether the disk bytes match the acquisition. Stating both prevents confusion and helps a reviewer verify each claim.

### 5.7 Verification in long term storage

Images may be stored for years. Storage media decay, file system errors, or incomplete backups can change a file. Periodic verification detects this. For E01, a tool can check block checksums and the stored hash. Results are recorded with dates. A failure triggers investigation and restoration from another copy. A raw reference copy provides an independent check. Long term verification is part of evidence preservation, not an optional task.

### 5.8 Choosing E01 for a case

E01 is a good choice when compression, metadata, and per block checks are useful. It is less convenient when an examiner needs direct byte offsets in a script, because the container must be decoded first. Many tools hide this difference. The examiner chooses based on the workflow and records the choice. Keeping a raw reference copy avoids dependence on a single vendor format.

### 5.9 Evidence naming and segment order

Segment order matters when an E01 set is split. Tools generally expect `.E01` before `.E02` and so on. A renamed segment can break the chain. The examiner keeps the original names and records them in the acquisition log. If files must be copied, the names are preserved. A verification run over the complete set confirms that no segment is missing. A set with a missing segment is labelled incomplete and is not used for conclusions that depend on the absent range.

## 6. Common Mistakes and Misconceptions

- Comparing a container file hash with a decoded evidence hash.
- Verifying only the first segment of a set.
- Treating metadata fields as proof of who acquired the image.
- Believing compression changes the decoded bytes.
- Ignoring the error section.
- Assuming a stored hash proves authenticity.
- Forgetting to record the tool version.

## 7. How This Note Fits the Module

This note explains E01. [[Bitstream-Images]] and [[Raw-Images]] cover the underlying data. [[AFF-and-AFF4-Concepts]] covers another container. [[Disk-Image-Verification]] covers integrity practices. [[File-Carving]] works on decoded data.

## 8. Summary

E01 stores forensic images in compressed blocks with per block checks, case metadata, an error section, and a stored evidence hash. It is compact and widely supported. Verification checks both block checksums and the stored hash. These checks support technical statements about integrity, not provenance or authenticity. The examiner records metadata, hash algorithm, verification result, and errors, and states whether a container hash or decoded hash was used.

The format is best understood as a durable container for a bitstream image. It adds convenience and checks around the same disk bytes found in a raw file. Those additions help detect change and locate damage. They do not replace the acquisition record or the working copy discipline. A careful examiner uses the format's strengths while staying clear about what its checks can and cannot establish.

## Practical Reflections on E01

E01 illustrates a useful trade-off. A container adds compression, metadata, and block checks, but it also adds a decoding step. The examiner gains storage efficiency and better damage localisation. The cost is that offsets in the container file no longer match disk addresses directly. A report should name both the container hash and the decoded evidence hash so a reader does not confuse them.

The per block checks are the format's strongest practical feature. A whole file hash can only say that something changed. A block check says where. That difference helps an examiner decide whether an image is still usable after a storage error. A single damaged chunk does not necessarily invalidate the rest of the case. The error section and the verification log turn that observation into a defensible statement.

Segmentation adds one more habit. A set of E01 files is complete only when every segment is present in order. A renamed or missing segment can make an image look damaged when it is merely incomplete. The examiner records the full list of file names and verifies the set as a unit. Automation can check segment order, but a human should confirm the result. A missing segment is not a reason to guess about the bytes it would have held. It is a reason to locate the segment or document its absence.

## References

- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) - National Institute of Standards and Technology. August 2006. Historical guidance. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) - Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [ENFSI](https://enfsi.eu/) - European Network of Forensic Science Institutes. Accessed 2026-11-27.
- [DFRWS](https://dfrws.org/) - Digital Forensics Research Workshop. Accessed 2026-11-27.
- [libewf documentation](https://github.com/libyal/libewf) - Joachim Metz. Accessed 2026-11-27.
- [The Sleuth Kit Documentation](https://www.sleuthkit.org/sleuthkit/docs.php) - Brian Carrier. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) - National Institute of Standards and Technology. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) - Digital Corpora Project. Accessed 2026-11-27.
