---
title: File Carving
aliases:
  - Forensic Carving
  - Signature Based File Recovery
tags:
  - digital-forensics
  - disk-forensics
  - recovery
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Images and Recovery
difficulty: intermediate
---

# File Carving

> [!info]+ Key idea
>
> File carving recovers files from raw bytes by recognising their structure rather than reading file system records. It is useful when metadata is gone, but it depends on intact headers and data, so fragmentation and overwriting often limit the result.

File carving is a recovery technique that ignores the file system. Instead of following directory entries and allocation tables, a carving tool scans raw bytes for file signatures and extracts data based on the format of the file type. This lets an examiner recover files whose metadata was deleted or damaged.

This note explains how carving works, the role of signatures and structure, and the limits caused by fragmentation and overwriting. It covers validation of carved output and interpretation. The practical section gives safe commands. The advanced section covers advanced carving strategies, encrypted data, and automation.

## 1. Fundamentals: Carving Without Metadata

### 1.1 Definition and purpose

File carving is the process of extracting files from a raw data stream using knowledge of the file format. A tool searches for a header signature, estimates the file length, and copies the bytes. The tool does not need a directory entry. Carving is used when files were deleted, when a file system is damaged, or when data exists outside any file system.

The purpose is to recover content that the file system no longer describes. A carved file is a derived evidence product. Its integrity can be recorded with a hash, but its correctness depends on the carving method.

### 1.2 Signatures and structure

A signature is a byte pattern that identifies a file type. A JPEG image begins with a recognisable sequence. A portable document format file begins with a different sequence. A signature is a clue, not proof. Many signatures are short, so random data can match by chance. A good carver validates the internal structure of the file after finding a header.

```mermaid
flowchart TD
  A["Raw image bytes"] --> B["Scan for header signatures"]
  B --> C["Candidate offset found"]
  C --> D["Determine file length"]
  D --> E["Extract byte range"]
  E --> F["Validate file structure"]
  F --> G["Carved file accepted or rejected"]
```

The diagram shows the carving pipeline. A signature produces a candidate. Length estimation produces a byte range. Validation decides whether the result is a real file. Each step can fail. The examiner must understand where a failure occurred.

### 1.3 Header and footer carving

Some formats have both a header and a footer. A footer marks the end of the file. A carver can use the distance between them to set the length. This is more reliable than guessing. Other formats have no footer, so the tool relies on internal length fields. A damaged length field produces a truncated or oversized file.

### 1.4 When carving is used

Carving is used when a file was deleted and its metadata is gone. It is used when a partition was deleted and no file system parser can read the area. It is used on unallocated space and slack space. It is used on memory dumps and network captures where file data appears in a raw stream. Each case requires different validation.

### 1.5 Why carving has limits

Carving assumes that a file occupies a contiguous range of bytes. Many files are fragmented. When fragments are scattered, a carver can recover the first piece but not the rest. Overwriting can destroy parts of the file. A signature may be absent or damaged. Encrypted data has no recognisable structure. These limits are common, not exceptional. See [[Deleted-Data-Recovery]].

> [!note]+ Observation and interpretation
>
> A carved file with a valid structure supports the statement that content with that structure existed in the raw data. It does not prove who created it or when it was deleted.

### 1.6 A short history of carving

Early recovery tools were built for specific file types. They looked for a header and copied until a footer. As file formats grew more complex, tools added internal parsing. Research explored ways to reassemble fragmented files. Modern carvers combine signature scanning with format aware validation. The history explains why no single tool handles every format.

### 1.7 Carving compared with file system recovery

File system recovery follows metadata records. It can restore names, paths, and timestamps. Carving ignores metadata and recovers content. When metadata survives, file system recovery is usually better. When metadata is gone, carving is the alternative. An examiner often uses both methods and compares results. A carved file without a name is less informative than a recovered file with a full path.

### 1.8 Carving outside disk images

Carving is also used on memory dumps, page files, and network captures. A memory image may contain images or documents that were open. A network capture may contain transferred files. The same signature and validation ideas apply. The source is not a file system, so there is no allocation metadata. The report states the source stream and the byte range.

## 2. Technical Internals: Algorithms and Validation

### 2.1 Signature scanning

A carver scans the image byte by byte for known patterns. The scan may be limited to unallocated space or applied to the whole image. A short signature produces many false positives. A longer, more specific signature reduces them. The examiner records the signature set used. Different tools use different sets.

### 2.2 Length determination

After finding a header, the carver must decide how many bytes to extract. Some formats store a length inside the header. Others require scanning for a footer. Others need a maximum size setting. A wrong length produces an incomplete file or includes data from the next file. The examiner validates the result.

### 2.3 Fragmentation handling

Advanced carvers try to reassemble fragmented files. They may use internal structures such as chunk indexes in a JPEG or object offsets in a document. They may score candidate fragments by content continuity. Reassembly is imperfect. A report should state whether the carved file is contiguous or reassembled. See `05-File-System-Analysis/` for allocation concepts.

### 2.4 Validation techniques

Validation checks that a carved file is well formed. A JPEG can be opened by an image decoder. A document can be parsed by a library. A hash can be compared with a known file. A file that fails validation is labelled as a fragment or false positive. Validation is essential because carving produces many candidates.

### 2.5 File type diversity

Different file types need different carving rules. An image format may have a clear header and footer. A document format may be a container with internal files. A plain text file has no signature and must be found by content. An examiner uses several tools or a tool with a broad signature set. The limitation is that no tool covers every format.

### 2.6 Carving from compressed data

A compressed file found in raw data may need decompression before validation. The carver extracts the compressed bytes and then decompresses them into a working file. A failure in decompression suggests an incomplete portion. The examiner records both the compressed and decompressed hashes.

### 2.7 False positives

A false positive occurs when a signature match does not lead to a valid file. Short signatures create many false positives. A carver may produce thousands of candidates, most of which are invalid. Validation removes them. The examiner records how many candidates were reviewed. A high false positive rate does not mean the method is wrong. It means the signature is short.

### 2.8 Maximum size settings

A carver needs a maximum extraction size for formats without a footer. A small limit produces truncated files. A large limit may include bytes from other data. The examiner records the setting. A truncated file may still be valid if the format allows it. A file with extra bytes may fail validation. Adjusting the limit is a normal part of tuning a carve.

### 2.9 Common signature families

Image formats, document formats, archive formats, and media formats are commonly carved. Each has its own header pattern. An archive may contain other files inside it, so a carver can extract the archive and then parse it. A document format may be a container with internal streams. The examiner chooses signature families based on the case. A broad scan is slower and noisier.

### 2.10 Hash based carving

A carver can use known file hashes instead of signatures. It hashes fixed size windows of raw data and compares with a database. This works when a file is known in advance. It does not find unknown files. It is useful for filtering known system files. The examiner records the hash set and its source.

## 3. Forensic Analysis: Interpreting Carved Output

### 3.1 What a carved file proves

A valid carved file proves that content with that structure existed in the examined raw data. It does not prove that the file was ever allocated, that it had a particular name, or that a person created it. Those claims need metadata or other sources. The examiner states the source byte range and the validation method.

### 3.2 Supported and unsupported conclusions

| Observation | Supported conclusion | Unsupported conclusion |
|---|---|---|
| Valid JPEG carved at offset X | Image data existed at that offset | Who took the photograph |
| File hash matches a known file | Content matches the known file | That this was the only copy |
| Fragment with a header only | Part of that file type remained | The whole file was recoverable |
| Carved document contains a date | The content includes that date | The file was created then |

The table shows the narrow claims that carving supports.

### 3.3 Alternative explanations

A carved image may be a thumbnail, an autosave, or a cached copy. A carved document may be an older version. A fragment may come from a file that was moved. A failure to recover a file may result from overwriting, fragmentation, or encryption. The examiner lists alternatives and uses metadata and logs to narrow them.

### 3.4 Correlation with file system records

A carved file becomes stronger when a deleted directory entry lists the same name and size. A journal entry may show the deletion. A backup may contain an identical copy. Agreement raises confidence. Disagreement signals a different source. File system artifacts are in `05-File-System-Analysis/`.

### 3.5 Reporting carved files

A report states the tool and version, the signature set, the source byte range, the validation method, and the hash of each carved file. It states whether the file is complete or partial. It avoids claims about authorship and time. A reader can then reproduce the extraction.

### 3.6 Generated names and original names

Carvers usually generate names such as `f0001.jpg`. These names are not original file names. A report must not present them as evidence of what the file was called. If an original name is needed, the examiner looks for a deleted directory entry or other metadata. A carved file with a generated name supports a content claim only.

### 3.7 Partial success as a finding

A carved file that opens but lacks content is still a finding. It shows that part of a file type existed. The examiner describes what was recovered and what was missing. A partial image may show a header and a few rows. A partial document may contain a fragment of text. The claim stays within the recovered part.

### 3.8 Duplicate carved files

The same content may be carved many times from different offsets. This may reflect multiple copies or repeated signatures within one file. The examiner groups files by hash. A duplicate is recorded once with a list of offsets. A claim that multiple copies existed requires that each offset represents a separate remnant.

### 3.9 Semantic validation

Beyond structural checks, the examiner may consider whether the content makes sense. An image that decodes but is entirely blank may still be valid. A document that opens but has garbled text may be partially overwritten. Semantic validation supports a statement about usability. The examiner records what the file shows. A claim about the original file goes beyond the carved result.

### 3.10 Carving and metadata absence

A carved file has no path, owner, or timestamps from the file system. Internal metadata may survive, such as an embedded creation date in a photograph. The examiner treats internal values as content. The report states that file system metadata was not recovered. This clear statement prevents a reader from assuming the carved file carries full provenance.

## 4. Practical Implementation: Safe Carving

### 4.1 Lab only rule

All commands below assume a prepared image. Do not carve evidence directly. Output goes to a separate working directory. Validate each result.

> [!warning]+ Safety boundary
>
> Carving tools write many files. Never point the output directory at the evidence location.

### 4.2 PhotoRec

PhotoRec scans for many file signatures and writes recovered files.

```bash
# Purpose: carve files from a prepared image into a working directory.
# Install: testdisk package provides photorec.
# Syntax: photorec /d <output_dir> <image>
photorec /d /cases/work/carved evidence.raw
```

Expected output is a set of files with generated names. Interpretation requires validation. A common error is carving into the source directory. The limitation is that original names and metadata are not recovered. Validation status: NOT_TESTED.

### 4.3 Foremost

Foremost uses a configuration file of signatures and extracts files into an output directory.

```bash
# Purpose: carve files with a signature configuration.
# Install: foremost package.
# Syntax: foremost -i <image> -o <output_dir>
foremost -i evidence.raw -o /cases/work/foremost
```

Expected output includes carved files and an audit file. Interpretation uses the audit file to see which signatures matched. A common error is using a configuration with irrelevant signatures. The limitation is that foremost does not validate file structure deeply.

### 4.4 A Python signature scanner

This example searches for a JPEG start signature and extracts a byte range. It is read-only on the image.

```python
# Objective: find JPEG start signatures in a prepared image.
# Dependencies: Python 3 standard library only.
from pathlib import Path

SIG = b"\xff\xd8\xff"

def find_offsets(path: str, signature: bytes) -> list:
    """Return byte offsets of a signature in a file."""
    data = Path(path).read_bytes()
    offsets = []
    start = 0
    while True:
        pos = data.find(signature, start)
        if pos == -1:
            break
        offsets.append(pos)
        start = pos + 1
    return offsets

print(find_offsets("evidence.raw", SIG)[:20])
```

The function loads the whole image, so use small lab images. Error handling should catch `FileNotFoundError`. Validation status: NOT_TESTED.

### 4.5 Validating with file

```bash
# Purpose: identify the type of a carved file.
# Install: file is part of coreutils.
file /cases/work/carved/f0001.jpg
```

Expected output is a file type description. Interpretation checks that the detected type matches the extension. A common error is trusting the generated name. The limitation is that `file` uses limited magic checks.

### 4.6 Windows carving tools

On a lab Windows system, forensic suites provide carving. PowerShell can hash carved files.

```powershell
# Purpose: hash carved files in a working directory.
Get-ChildItem .\carved -File |
  ForEach-Object { Get-FileHash -Algorithm SHA256 $_.FullName }
```

Expected output is a list of hashes. Interpretation compares with known files. The limitation is that a hash of an incomplete file is not meaningful for matching.

### 4.7 A chunked scanner for large images

The Python example loads the whole image. This version reads in chunks so it works on larger lab images. It is read-only.

```python
# Objective: find a signature in a large image using bounded memory.
# Dependencies: Python 3 standard library only.
from pathlib import Path

def scan(path: str, signature: bytes, chunk: int = 1048576) -> list:
    """Return signature offsets using a sliding overlap."""
    hits = []
    base = 0
    overlap = b""
    with Path(path).open("rb") as handle:
        while True:
            data = overlap + handle.read(chunk)
            if not data:
                break
            start = 0
            while True:
                pos = data.find(signature, start)
                if pos == -1:
                    break
                hits.append(base + pos)
                start = pos + 1
            base += len(data) - len(overlap)
            overlap = data[-(len(signature) - 1):]
    return hits

print(scan("evidence.raw", b"\xff\xd8\xff")[:20])
```

Error handling should catch `FileNotFoundError`. Validation status: NOT_TESTED.

### 4.8 Extracting a candidate range

After finding an offset, the examiner can extract a candidate byte range with `dd`.

```bash
# Purpose: extract a candidate file range from a prepared image.
# Install: coreutils provides dd.
# Syntax: dd if=<image> of=<output> bs=1 skip=<offset> count=<length> status=none
dd if=evidence.raw of=/cases/work/candidate.jpg bs=1 skip=1048576 count=65536 status=none
```

The `skip` value is the byte offset. The `count` value is the maximum length. Expected output is a candidate file that must be validated. A common error is using a sector offset where a byte offset is needed. The limitation is that the length is a guess. Validation status: NOT_TESTED.

### 4.9 Recording the carve configuration

A carve run should have a record. It names the image, the tool, the version, the signature set, the maximum size, the output directory, and the time. The number of candidates and accepted files is recorded. A reader can then judge why a particular file was found. A carve without a record is difficult to reproduce.

## 5. Advanced: Fragment Reassembly and Scale

### 5.1 Fragment reassembly

Some carvers attempt to reassemble fragmented files. They look for internal structures that indicate order. A JPEG may contain markers that reference earlier chunks. A tool may score candidate fragments by byte patterns. Reassembly is a best effort. The report should state that a file was reassembled and how. See [[Deleted-Data-Recovery]].

### 5.2 Encrypted data and carving

Encrypted data has no recognisable signatures. Carving fails on raw encrypted bytes. With the key, the examiner decrypts a working copy and carves that. The decrypted copy is derived evidence. The report states that carving was performed on decrypted data. See [[Encrypted-Volumes]].

### 5.3 Solid state drives and carving

On an SSD, TRIM and garbage collection may remove file data before acquisition. Carving then finds nothing. The examiner records the device type and the limit. A lack of carved files does not prove that no files ever existed. See [[SSD-TRIM]].

### 5.4 Large scale carving

Scanning many images produces many candidates. The examiner uses automation with signature sets and validation rules. Each carved file is hashed and logged. Work queues track progress. Output goes to a separate store. Manual review focuses on validated candidates.

### 5.5 Research and standards

Carving research explores better fragmentation handling and file type support. NIST SP 800-86 from August 2006 is old and should be read as historical guidance. SWGDE and ENFSI publish practice guidance, and DFRWS publishes research. Trusted test images from NIST CFReDS and Digital Corpora support practice. Verify licensing before use.

### 5.6 Reporting tool behaviour

Tools change between versions. A report should record the tool version and signature set. A result that cannot be reproduced with the same version is difficult to defend. The examiner keeps the configuration with the case record. This is especially important when a custom signature set is used.

### 5.7 Validating with external viewers

A carved image should be opened in a viewer. A carved document should be opened in an office application in a safe environment. The application may repair errors, which changes the file. The examiner works on a copy. The validation result is recorded before any repair. A file that opens after repair was incomplete at the byte level.

### 5.8 Carving in a chain of custody

Carved files are derived evidence. They receive their own identifiers and hashes. The report links each to the source image and byte range. A reader can trace the file back to the image. The original image remains unchanged. This chain keeps a carved file distinct from the original evidence.

### 5.9 Testing carving methods

A learner can create a lab image, delete synthetic files, and carve them. The result teaches how fragmentation and reuse affect recovery. Use a virtual machine or disposable disk. Never experiment on a host with real data. Trusted training images from NIST CFReDS and Digital Corpora provide known material. Verify licensing before use.

### 5.10 Carving and file wrapping

Some file types wrap other data. An archive may contain many files. A document may embed images. A carved outer file can be parsed to extract inner files. The inner files are second order derived evidence. The report records the chain: image, carved archive, extracted inner file. Each step receives a hash. This keeps the evidence chain clear.

### 5.11 Limits of format knowledge

A carver can only find formats it knows. An unusual or proprietary format may be missed. A new format may appear after the tool was released. An examiner should state that the signature set was limited. A negative result means no known signature produced a valid file. It does not prove that no data of interest exists.

## 6. Common Mistakes and Misconceptions

- Treating a signature match as proof of a valid file.
- Believing carving recovers original file names.
- Assuming fragmented files can be fully recovered.
- Carving into the evidence location.
- Skipping validation of carved files.
- Claiming authorship or time from a carved file alone.
- Ignoring encryption before carving.

## 7. How This Note Fits the Module

This note explains carving. [[Unallocated-Space]] and [[Slack-Space]] describe the source areas. [[Deleted-Data-Recovery]] covers recovery. [[SSD-TRIM]] explains failure on flash. [[Encrypted-Volumes]] covers encrypted data. File signatures are in `05-File-System-Analysis/`.

## 8. Summary

File carving extracts files from raw bytes using signatures and format structure. It is useful when file system metadata is gone. A candidate is validated by checking internal structure. Limits include fragmentation, overwriting, absent signatures, and encryption. The examiner records tool versions, signature sets, byte ranges, and hashes. A carved file supports a statement about content, not authorship or time.

The discipline of carving is to treat every candidate as a hypothesis. A signature suggests a file. Validation tests the suggestion. A complete, well formed file is a strong result. A fragment is a weaker result with a narrower claim. A false positive is discarded. This cycle mirrors the scientific method used throughout forensics.

## Practical Reflections on Carving

Carving produces candidates, not conclusions. The tool finds a pattern and extracts bytes. The examiner validates the result and decides what it means. This division of labour is important. A carved file with a generated name tells you about content, not about a person. A report that respects that boundary stays accurate even when the case is contested.

The limits of carving are also practical. Fragmentation, overwriting, and encryption are common, not rare. A negative carve may reflect any of them. The examiner states the signature set and the range searched. A reader can then see what the search covered. A careful negative result is still evidence. It narrows the question even when it does not answer it.

Validation deserves as much attention as extraction. A file that opens after a viewer repairs errors was incomplete at the byte level. The examiner records the state before repair. A hash of the original carved bytes preserves that state. A hash of the repaired version describes a different file. Mixing the two can mislead a reader about what was actually recovered. This small distinction shows why carved files are treated as derived evidence with their own records.

## References

- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) - National Institute of Standards and Technology. August 2006. Historical guidance. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) - Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [ENFSI](https://enfsi.eu/) - European Network of Forensic Science Institutes. Accessed 2026-11-27.
- [DFRWS](https://dfrws.org/) - Digital Forensics Research Workshop. Accessed 2026-11-27.
- [PhotoRec Documentation](https://www.cgsecurity.org/wiki/PhotoRec) - Christophe Grenier. Accessed 2026-11-27.
- [Foremost documentation](https://linux.die.net/man/1/foremost) - Linux man-pages project. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) - National Institute of Standards and Technology. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) - Digital Corpora Project. Accessed 2026-11-27.
