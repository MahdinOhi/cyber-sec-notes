---
title: AFF and AFF4 Concepts
aliases:
  - Advanced Forensic Format
  - AFF4 Volume
tags:
  - digital-forensics
  - disk-forensics
  - image-formats
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Images and Recovery
difficulty: advanced
---

# AFF and AFF4 Concepts

> [!info]+ Key idea
>
> AFF4 is an open forensic container format that stores several data streams and their metadata in one volume. It uses a flexible descriptive model, supports compression and hashing, and can hold more than one evidence item in a single file.

The Advanced Forensic Format version 4, or AFF4, was designed as an open alternative to vendor specific image formats. It separates the data from the description of that data. A single AFF4 volume can hold a disk image, its hashes, metadata, and other related streams. This note explains the concepts behind AFF and AFF4 and how the format compares with raw and E01.

The note follows the five-level structure of the module. It begins with the goals and basic objects of AFF4. It then explains streams, volumes, metadata, and integrity. The forensic sections cover what the format supports and what an examiner must still record. The practical section gives cautious, read-only examples. The advanced section covers multiple streams, logical evidence, and format comparison.

## 1. Fundamentals: AFF4 Goals and Objects

### 1.1 Definition and purpose

AFF4 is an open specification for storing forensic evidence. It defines a container that can hold one or more streams of data. A stream is a named sequence of bytes, such as the contents of a disk image. Metadata describes each stream and the relationships between streams. The format is designed to be extensible, so new metadata types can be added without changing the basic structure.

The purpose is to provide a flexible, tool independent container. Unlike raw images, AFF4 carries metadata. Unlike older vendor formats, it is openly specified. An examiner can use tools from different sources to read the same volume.

### 1.2 Streams and volumes

A stream is the basic unit of data in AFF4. A disk image is stored as a stream of bytes. A hash of that image can be stored as another stream. Metadata records can be stored as further streams. A volume is the container that holds all of these streams together. The idea is similar to an archive that holds several files, but with forensic semantics.

```mermaid
flowchart TD
  A["AFF4 volume"] --> B["Disk image data stream"]
  A --> C["Hash stream for disk data"]
  A --> D["Metadata stream describing evidence"]
  A --> E["Optional additional streams"]
  B --> F["Analysis working copy"]
  C --> G["Integrity verification"]
  D --> H["Provenance documentation"]
```

The diagram shows one volume containing several streams. The disk data supports analysis. The hash stream supports verification. The metadata stream documents the evidence. Additional streams may hold related information. Keeping them together reduces the chance that a hash becomes separated from its data.

### 1.3 Metadata model

AFF4 uses a descriptive model based on named properties and relationships. Metadata records state facts such as the size of a stream, the hash algorithm used, the time of acquisition, and the identity of the examiner. Because the model is extensible, tools can add properties without breaking other readers. A report should state which properties were present and which tool read them.

### 1.4 Relation to earlier AFF

The original Advanced Forensic Format introduced ideas such as separate metadata and compressed data. AFF4 refined those ideas and added a more formal model. Older AFF files may still be encountered. An examiner should record the exact format version rather than assuming that every AFF file is AFF4. Tool support varies between versions.

### 1.5 Why AFF4 matters to forensics

AFF4 addresses a practical problem. A disk image usually travels with separate notes, hashes, and logs. These can become separated. AFF4 allows some of that context to travel inside the container. It also allows multiple evidence items to be stored together. For large cases with many related artifacts, this can simplify handling.

> [!note]+ Observation and interpretation
>
> A hash stream in an AFF4 volume supports a statement about the bytes it describes. It does not prove that the acquisition method was correct or that the metadata entries are truthful.

### 1.6 The design goal of separation

The central design idea in AFF4 is separation. The bytes of evidence are kept separate from the description of those bytes. A stream holds data. Metadata holds facts about the stream. A hash holds a compact value derived from the stream. This separation means a tool can replace one part without destroying the others. It also means an examiner can state exactly which layer supports a finding.

Separation has a forensic benefit. A metadata entry can be revised if a typing error is found, without changing the evidence bytes. A hash can be recomputed with a stronger algorithm and stored as an additional stream. The original data stream stays untouched. This is consistent with the broader rule that original evidence and derived products must remain distinct.

### 1.7 Open specification and interoperability

An open specification allows different tools to read and write the same format. This matters for long term evidence storage. A proprietary format may become difficult to read if a vendor changes or discontinues a product. An open format can be implemented by anyone. The examiner still records the tool used, because implementations may differ in details.

Interoperability is not automatic. Two tools may write the same format with different metadata properties. A reader may ignore properties it does not understand. The examiner verifies that the tool used for reading reports the streams and hashes expected from the acquisition. A mismatch is investigated before analysis continues.

### 1.8 Where AFF4 fits in a case

AFF4 is one option among several. A case may use raw images for acquisition, E01 for compressed working copies, and AFF4 to group related streams. The examiner chooses the format that fits the workflow and records the choice. The format does not determine what evidence is admissible. That depends on the method, the records, and the applicable rules.

## 2. Technical Internals: Storage and Integrity

### 2.1 Data streams

The primary stream in a disk image AFF4 volume contains the decoded disk bytes in logical order. Offsets inside the stream map to logical block addresses in the same way as a raw image. A tool reads the stream directly or exports it to a raw file. The examiner records the logical block size from the acquisition record because the stream itself does not reveal it.

### 2.2 Compression

AFF4 can store data compressed. Compression is lossless, so the decoded stream matches the source bytes. A compressed stream may be split into chunks, each with integrity information. The examiner records the compression setting. A change in compression does not change the decoded bytes but does change the container file size and hash.

### 2.3 Hash streams

AFF4 can store hashes alongside data. A hash stream may record a SHA-256 or MD5 value for a data stream. Verification recomputes the hash from the data and compares it. A match supports integrity of the bytes. The examiner also keeps an external hash record. Independent values are stronger than a single self reported value.

### 2.4 Multiple evidence items

A single AFF4 volume can hold several streams. A case might store a disk image, a memory image, and logs in one container. Each stream has its own metadata and hash. This organisation is useful when the examiner wants to keep related items together. The report must identify each stream by name and describe which one was analysed.

### 2.5 Logical evidence in AFF4-L

A related form called AFF4-L is designed for logical evidence, such as selected files and directories. It is not a full bitstream image. An examiner must not treat a logical AFF4 container as if it contained unallocated space. The type of evidence is stated in the report. This distinction matters because only physical images support free space analysis.

### 2.6 Tool support

AFF4 is supported by a smaller set of tools than raw or E01. Open source libraries exist for reading and writing AFF4 volumes. The examiner should test the tool on a known lab image before relying on it for evidence. The exact library version is recorded. If a tool cannot read a volume, a raw export may still be possible with another implementation.

### 2.7 Naming and addressing streams

Streams in an AFF4 volume are identified by names or uniform resource identifiers. A name may indicate the type of evidence, such as a disk image or a hash. An examiner records the exact stream identifier used in analysis. A report that says "the image" is less useful than one that names the stream. This precision matters when a volume holds several streams.

### 2.8 Integrity across layers

Integrity can be checked at several levels. The container file can be hashed. Each stream can be hashed. Individual chunks within a stream may have checks. These values answer different questions. A container hash detects change to the file. A stream hash detects change to the decoded data. A chunk check localises damage. A careful examiner records all available levels and states which were verified.

### 2.9 Exporting a stream

An examiner usually exports a data stream to a raw working file before analysis. The export must be complete and in order. The examiner hashes the export and compares it with the stored stream hash. A match supports the statement that the export is faithful. The export is then treated as a working copy. The original volume remains unchanged.

### 2.10 Metadata time fields

Metadata may include acquisition time and other time values. These are entered by a tool or operator. They are not the same as file system timestamps inside the evidence. A report should state their source. Timezone information should be recorded. A claim about when a person acted cannot rest on a metadata field alone.

## 3. Forensic Analysis: Strengths and Limits

### 3.1 Observable facts

From an AFF4 volume, the examiner observes the stream names, sizes, metadata properties, hashes, and decoded bytes. These are facts about the container. The decoded bytes support disk analysis. The hashes support integrity checks. The metadata supplies context. Each layer is reported separately.

### 3.2 Supported and unsupported conclusions

| Observation | Supported conclusion | Unsupported conclusion |
|---|---|---|
| Hash stream matches computed hash | Decoded bytes match the stored hash | The acquisition was lawful |
| Metadata lists an acquisition date | The field contains that value | The event occurred at that time |
| Volume holds several streams | Several data items are stored together | They were all collected at once |
| Decoded stream has a valid file system | A file system structure exists | The source was a physical disk |

The table shows that the format adds context but does not remove the need for careful interpretation.

### 3.3 Alternative explanations

A metadata mismatch may reflect a typing error, a later edit, or a tool difference. A hash mismatch may reflect a changed file or a comparison against the wrong stream. A missing stream may reflect an incomplete export. The examiner lists alternatives and checks the acquisition record. Uncertainty is stated.

### 3.4 Correlation with records

The external acquisition record remains authoritative. It supplies device identity, tool version, time, and storage location. AFF4 metadata is compared with it. Agreement supports the record. Disagreement must be explained. A volume without an external record is difficult to defend because its metadata is self reported.

### 3.5 Reporting AFF4 evidence

A report states the volume file name, the streams used, their sizes and hashes, the metadata properties of interest, the tool and version, and the verification result. It states that analysis used a working copy exported from a stream. A reader can then identify exactly which data was examined.

### 3.6 Evidence layers in one container

AFF4 places several evidence layers in one file. The data stream is the primary evidence. The hash stream is derived evidence. The metadata stream is contextual data. A report should not treat these as interchangeable. A hash derived from data can change if a stronger algorithm is added, but the data does not change. A metadata field can be corrected without affecting the data. Keeping the layers distinct prevents circular reasoning.

### 3.7 Limits of self described integrity

A container that includes its own hash is convenient but not self authenticating. A person who can edit the container can also edit the hash. Independent verification requires a hash recorded outside the container at acquisition time. The examiner keeps a manifest with the volume hash and stream hashes. Agreement between the manifest and the container is stronger than the container alone. This is the same principle applied to E01.

### 3.8 When AFF4 is not suitable

AFF4 may not be the best choice when every tool in a workflow expects raw images, or when an organization has no tested AFF4 reader. It is also unsuitable when an examiner mistakes a logical AFF4-L container for a full disk image. The examiner checks tool support before acquisition. A raw reference copy avoids dependence on a single container implementation.

## 4. Practical Implementation: Cautious AFF4 Inspection

### 4.1 Lab only rule

All commands below assume a prepared AFF4 volume or a synthetic test volume. Do not write to evidence. Use tools that have been tested on lab data. Output goes to a separate working directory.

> [!warning]+ Safety boundary
>
> Tool support for AFF4 varies. An untested tool may misread a stream. Validate on a synthetic volume before using it on case data.

### 4.2 File type identification

```bash
# Purpose: identify the file type of a prepared AFF4 volume.
# Install: file is part of coreutils on most Linux systems.
file evidence.aff4
```

Expected output is a file type description. Interpretation uses the acquisition record to confirm the format. A common error is assuming the extension guarantees the format. The limitation is that identification alone does not validate the container.

### 4.3 Hashing the container

```bash
# Purpose: hash a prepared AFF4 container file.
# Install: coreutils provides sha256sum.
sha256sum evidence.aff4
```

Expected output is a hash of the container file. Interpretation compares it with the recorded container hash. This is different from hashing a decoded stream. A report should name which was hashed.

### 4.4 A Python stream hash check

This example hashes a decoded stream that has already been exported to a raw file. It is read-only.

```python
# Objective: hash a decoded stream that was exported from an AFF4 volume.
# Dependencies: Python 3 standard library only.
import hashlib
from pathlib import Path

def hash_file(path: str) -> str:
    """Return the SHA-256 digest of a file in chunks."""
    digest = hashlib.sha256()
    with Path(path).open("rb") as handle:
        for chunk in iter(lambda: handle.read(1048576), b""):
            digest.update(chunk)
    return digest.hexdigest()

print(hash_file("/cases/work/decoded_stream.raw"))
```

The function reads in chunks so large streams are handled safely. Error handling should catch `FileNotFoundError`. The evidence-integrity implication is that the export is a working product. Validation status: NOT_TESTED.

### 4.5 Windows container hash

```powershell
# Purpose: hash a prepared AFF4 container on a lab Windows system.
Get-FileHash -Algorithm SHA256 .\evidence.aff4
```

Expected output is a hash. Interpretation compares with the record. A common error is treating the container hash as a disk hash. The limitation is that Windows tools may not read the AFF4 structure natively.

### 4.6 Recording a verification result

A verification result should name the volume, the stream, the algorithm, the stored value, the computed value, the tool, and the version. It should state the time of verification. A simple statement that verification passed is less useful because a reviewer cannot reproduce it. The result is stored as part of the case record. If verification fails, the exact mismatch is recorded.

### 4.7 Working from an export

The usual analysis path is to export a stream to a raw working file. The export receives its own identifier and hash. All parsing and carving happen on that file. The original volume is preserved. If a mistake contaminates the export, a new one is made. This separation mirrors the rule used for raw and E01 images.

## 5. Advanced: Multi Stream Cases and Format Choice

### 5.1 Managing multiple streams

A volume with several streams needs careful documentation. The examiner lists each stream name, type, size, and hash. A report identifies which stream was used for each finding. A reader can then trace a carved file back to a specific stream. This discipline prevents confusion when a case contains disk, memory, and log streams in one container.

### 5.2 Damaged volumes

A damaged AFF4 volume may lose one stream while others remain readable. The examiner verifies each stream separately. A missing stream is reported. A claim about its content is not supported. If the source device is still available, reacquisition may be possible. Otherwise the limitation is recorded.

### 5.3 Encryption and AFF4

AFF4 may support encryption of stored streams. An encrypted stream cannot be analysed without the key. The examiner records the presence of encryption and the fact that verification may require the key. The container hash still detects changes to the stored file. Content claims require decryption. See [[Encrypted-Volumes]].

### 5.4 Format comparison in practice

Raw images offer simplicity and universal support. E01 offers compression, metadata, and block checks. AFF4 offers an open model with multiple streams. The choice depends on case needs and tool availability. An examiner may keep a raw reference copy and use a container for workflow. Format choice does not change the decoded disk bytes, but it changes how they are accessed.

### 5.5 Large scale use

Automation can verify streams and record metadata across many volumes. The tool version is logged for each run. A queue tracks which streams have been processed. Flagged volumes are reviewed manually. Because tool support is narrower, the examiner confirms that the chosen library works on the case files before starting a large batch.

### 5.6 Research and standards

AFF4 is defined by an open specification and supporting documentation. Examiners rely on that specification, peer reviewed work, and professional guidance. NIST SP 800-86 from August 2006 is old and should be read as historical guidance. SWGDE and ENFSI publish practice guidance, and DFRWS publishes research. Verify tool behaviour against current documentation.

### 5.7 Validation before case use

Because tool support varies, validation is essential. The examiner creates a small synthetic volume, exports its stream, and checks that the decoded bytes match the expected data. The hash stream is verified. Metadata fields are read back. The tool version is recorded. Only after these checks does the tool get used on evidence. A tool that fails validation is replaced. This step is small compared with the cost of analysing a misread image.

### 5.8 Long term preservation

An open format helps long term preservation, but it is not sufficient. The examiner keeps documentation of the tools used, the stream layout, and the hashes. Periodic checks confirm that the volume still reads and that stream hashes still match. A raw export provides a fallback if no AFF4 reader remains available. These habits apply to every forensic format.

### 5.9 Evidence grouping and case boundaries

Grouping several streams in one volume is convenient, but it can blur case boundaries. A disk image from one device and a memory image from another should remain separately identified even if they share a container. The examiner records the source of each stream. A finding that uses two streams should name both. This keeps the evidence chain clear when a volume holds many items.

### 5.10 Documenting unsupported properties

An AFF4 reader may encounter metadata properties it does not understand. These should be recorded rather than discarded. A property that seems irrelevant today may matter later. The examiner preserves the raw volume so another tool can read it. A report states that some properties were not interpreted. This is a small but honest limits statement.

## 6. Common Mistakes and Misconceptions

- Treating a logical AFF4-L container as a bitstream image.
- Assuming the extension guarantees the format.
- Comparing a container hash with a decoded stream hash.
- Believing metadata proves who acquired the evidence.
- Ignoring streams that are present in a volume.
- Using an untested tool on case data.
- Assuming wide tool support equivalent to raw images.

## 7. How This Note Fits the Module

This note explains AFF4. [[Bitstream-Images]] and [[Raw-Images]] cover the underlying data. [[E01-Expert-Witness-Format]] covers the other common container. [[Disk-Image-Verification]] covers integrity. [[Encrypted-Volumes]] covers encrypted streams.

## 8. Summary

AFF4 is an open container format that stores multiple streams with metadata and hashes in one volume. It supports lossless compression and extensible descriptions. A disk image stream decodes to the same bytes as a raw image. Verification compares computed hashes with stored hashes. The format adds context but does not prove authenticity. The examiner records stream names, hashes, metadata, and tool versions, and keeps a raw reference copy where practical.

The main lesson of AFF4 is that a container can organise evidence without changing it. Streams, metadata, and hashes are separate layers. Each supports a different kind of statement. An examiner who keeps those layers clear gains the benefits of the format without overstating what it proves. Validation and an external record remain necessary whatever format is chosen.

## Practical Reflections on AFF4

AFF4 is best understood as an organising tool. It does not change the evidence bytes. It groups data, hashes, and descriptions so they travel together. That organisation is valuable in a case with many related images. It is less valuable when a workflow depends on tools that cannot read the format. The examiner chooses accordingly and records the choice.

The separation of layers is the lasting lesson. A data stream, a hash stream, and a metadata stream answer different questions. A finding should name the layer it came from. A metadata field is a claim entered by a person. A hash stream is a derived value. The disk bytes are the evidence. Keeping these apart avoids the mistake of treating a convenient container feature as proof of a fact about the case.

Long term readability also deserves attention. An open specification helps, but it does not guarantee that a tool will exist in ten years. A raw export stored alongside the volume provides a fallback. Periodic verification confirms that both remain readable. These habits are unglamorous, but they are what makes evidence survive a long case.

The examiner should also record which tool read the volume during analysis. Implementations can differ in how they expose metadata and streams. A second tool that reports a different stream name has not necessarily found different evidence. It may simply use another label. Recording the tool makes the report reproducible by someone with the same setup. When a case depends on a particular stream, the report names it exactly and gives its hash. That precision matters more than the format chosen.

A final practical note concerns training. A learner should build a small volume, export its stream, and verify the hash before using AFF4 on case material. The exercise reveals how metadata and data are stored apart. It also shows what happens when a tool cannot read a property. This small investment in practice prevents confusion later.

## References

- [AFF4 Specification](https://www.aff4.org/) - AFF4 Project. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) - National Institute of Standards and Technology. August 2006. Historical guidance. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) - Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [ENFSI](https://enfsi.eu/) - European Network of Forensic Science Institutes. Accessed 2026-11-27.
- [DFRWS](https://dfrws.org/) - Digital Forensics Research Workshop. Accessed 2026-11-27.
- [Brian Carrier's AFF4 work](https://www.sleuthkit.org/) - Brian Carrier. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) - National Institute of Standards and Technology. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) - Digital Corpora Project. Accessed 2026-11-27.
