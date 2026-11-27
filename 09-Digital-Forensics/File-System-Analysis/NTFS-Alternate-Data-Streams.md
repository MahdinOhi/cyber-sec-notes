---
title: NTFS Alternate Data Streams
aliases:
  - NTFS ADS Internals
  - Named Data Attributes
tags:
  - digital-forensics
  - file-system-analysis
  - ntfs
type: architecture
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: NTFS ext4 APFS Internals
difficulty: advanced
---

# NTFS Alternate Data Streams

> [!info]+ Key idea
>
> An alternate data stream (ADS) is a second `$DATA` attribute inside an MFT record. It holds data under a name that a normal directory listing does not show, so ADS is both a legitimate NTFS feature and a common hiding place.

> [!warning]+ Evidence integrity rule
>
> Preserve the original evidence. Analyze a verified working copy. Do not run streaming tools on original media. Live tools can update access times and metadata.

---

## 1. Fundamentals: More Than One Data Attribute

NTFS allows a file to have several `$DATA` attributes. The unnamed attribute holds the main content that users see. Every named `$DATA` attribute holds an alternate data stream. A stream has its own name, size, timestamp behaviour, and allocation state. It can be resident inside the MFT record or non-resident with its own data runs.

This feature was designed for compatibility with other file systems that support multiple forks (separate data parts of one file). Windows uses ADS for legitimate purposes. Browsers store a mark-of-the-web stream that records where a downloaded file came from. Some applications store thumbnails or metadata in streams. Attackers use the same mechanism because a standard file listing shows only the main stream.

The general concept of alternate data streams is covered in [[Alternate-Data-Streams]]. This note focuses on the NTFS internal structure, the forensic artefacts, and the recovery workflow.

### 1.1 Why ADS matters to an examiner

ADS affects four forensic questions. First, what data is actually present on the volume? A file with a hidden stream contains more bytes than its displayed size. Second, did a download carry a mark of the web? That stream can show that a file came from an external source. Third, did an attacker hide a payload? A small executable in a stream can run through specific Windows interfaces. Fourth, did a delete remove all streams? Deleting the main file removes its streams, but carved records may still reveal stream names and content.

### 1.2 Terminology

| Term | Meaning |
|---|---|
| `$DATA` attribute | Attribute type 0x80 that holds file content |
| Unnamed stream | The default `$DATA` attribute, shown in normal listings |
| Named stream | A `$DATA` attribute with a name in its header |
| Mark of the web | A stream named `Zone.Identifier` written by browsers |
| Stream size | Size of one stream, independent of other streams |
| Resident stream | Stream value stored inside the MFT record |
| Non-resident stream | Stream value stored in clusters described by data runs |

### 1.3 A simple example

A text file named `report.txt` has a main stream of 80 bytes. Its MFT record contains an unnamed `$DATA` attribute of 80 bytes. The same file also has a named stream called `notes` of 30 bytes. The record contains a second `$DATA` attribute with the name `notes`. Windows Explorer shows one file of 80 bytes. A tool that enumerates streams shows two data attributes and a total of 110 bytes. If the main stream is deleted but the record survives, the examiner can still recover the named stream.

---

## 2. Technical Internals

### 2.1 Where streams live

A stream is not a separate file in the directory tree. It is an attribute inside the file's MFT record. If the stream is small, its bytes are resident in the record. If it is large, the attribute header contains a run list pointing to clusters. Each named stream has its own instance number, so a parser can distinguish several `$DATA` attributes.

The record's used size includes all stream attributes. A file with many streams can overflow a single record. NTFS then uses an `$ATTRIBUTE_LIST` and extension records. The base record keeps the name and the attribute list. Streams may live in extension records. An examiner who parses only the base record will miss them.

### 2.2 Stream naming rules

A stream name is stored as Unicode in the attribute header. The name length is in characters and the name offset points to the name bytes. Names can contain spaces and unusual characters. A stream name can be up to 255 characters in most implementations. A stream cannot have the same name as the main stream, and the main stream has no name at all.

The full syntax used by Windows to address a stream is `filename:streamname`. Tools that accept this syntax require the examiner to know the exact name. A wrong name produces an error or an empty file. The examiner should first enumerate names from the MFT rather than guessing.

### 2.3 Resident and non-resident streams

```mermaid
flowchart TD
  REC["MFT record"] --> MAIN["Unnamed $DATA"]
  REC --> NAMED["Named $DATA stream"]
  MAIN --> MRES["Resident value or run list"]
  NAMED --> NRES["Resident value or run list"]
  MRES --> CLUSTERS["Volume clusters"]
  NRES --> CLUSTERS
  REC --> ALIST["$ATTRIBUTE_LIST"]
  ALIST --> EXT["Extension record holds more streams"]
```

The diagram shows a record with a main stream and a named stream. Each stream can be resident or non-resident. An attribute list can point to extension records that hold additional streams.

### 2.4 Stream metadata

A named `$DATA` attribute carries flags for compression, encryption, and sparseness. Its non-resident header carries allocated size, real size, and initialized size. A sparse stream has runs with zero offsets. A compressed stream uses compression units. These fields matter because the displayed size of a file may not include the stream's allocated space.

NTFS does not give a stream its own set of timestamps in the attribute. Stream operations update the `$STANDARD_INFORMATION` timestamps of the owning file. Some operations also update the `$FILE_NAME` timestamps and the USN journal. The USN journal can record a `STREAM_CHANGE` reason, which is one of the few direct indicators that a stream changed.

### 2.5 Mark of the web

When a browser downloads a file, Windows may write a stream named `Zone.Identifier`. Its content is a short text block with a zone number and source information. Zone 3 usually indicates an internet source. This stream is legitimate and common. Its absence does not prove that a file was created locally, because many transfer methods do not write it and security tools may remove it.

An examiner should extract and hash the stream, then record its exact text. The stream is evidence of a download marker, not proof of the site or the person. Alternative explanations for its presence include a file copied from another downloaded file and a preserved stream after a move.

### 2.6 Streams in the USN journal and log

Stream changes can produce USN records with a `STREAM_CHANGE` reason or named data flags. `$LogFile` may contain transaction fragments that include the stream name and attribute header. These sources help when the MFT record has been reused. A stream name found in a carved record can be matched with a USN record to establish that the stream existed at a given change.

---

## 3. Forensic Analysis of NTFS Streams

### 3.1 Observable evidence

An examiner can observe the number of `$DATA` attributes in a record, their names, instance numbers, resident values, run lists, allocated sizes, and flags. The examiner can also observe stream-related USN records and log fragments. These are observations about the working copy.

### 3.2 Artifact creation and storage

Streams are created when an application writes data using the stream syntax. The MFT record grows, or an extension record is allocated. Clusters are allocated for non-resident streams. Deleting the file clears the record and frees all stream clusters. The bytes may remain until reused.

A common mistake is to assume that the file size reported by a directory listing includes streams. It does not. Another mistake is to assume that a file with no visible stream in Windows Explorer has none. Specialized enumeration is required.

### 3.3 Recovery methods

Recovery begins with attribute enumeration. A parser walks the attribute chain of every record and lists all `$DATA` attributes with names. For each stream, the examiner records size, resident status, and hash. Resident streams are copied directly from the record. Non-resident streams are rebuilt from run lists. Extension records are followed through `$ATTRIBUTE_LIST`.

For deleted files, the examiner repeats this on not-in-use records. Carved records may reveal stream names even when the main file name is gone. USN records with stream-related reasons can be correlated by file reference.

### 3.4 Supported conclusions

A named `$DATA` attribute supports the conclusion that a stream with that name existed. A `Zone.Identifier` stream supports the conclusion that a download marker was present. A non-resident stream with a run list supports the conclusion that data was stored in clusters. A `STREAM_CHANGE` USN record supports the conclusion that NTFS recorded a stream change. A stream hash matching a known executable supports the conclusion that identical bytes were present.

### 3.5 Unsupported conclusions

A stream does not prove intent. A `Zone.Identifier` stream does not prove the exact source URL. A stream name that looks suspicious does not prove malicious behaviour. A stream hash does not prove who placed it there. A missing stream does not prove that one never existed, because deletion and record reuse remove streams.

### 3.6 Alternative explanations

A named stream may be application metadata, a browser marker, an antivirus quarantine label, or a hidden payload. A stream with executable content may be a legitimate installer component. A stream name found in a carved record may belong to an older file in the same record slot. Each alternative should be checked against file content, path, and other artefacts.

### 3.7 Reliability and limitations

Attribute enumeration is reliable when fixups validate and when the attribute list is followed. Limitations include extension records that are missing, streams whose run lists are damaged, and tools that list only the first stream. On solid-state drives, non-resident stream content may be lost quickly after deletion. Resident streams may survive longer because they live in the MFT record.

### 3.8 Correlation

Correlate stream names with USN records, stream hashes with known file databases, and stream content with registry or prefetch artefacts. Correlate a `Zone.Identifier` stream with browser history and with the file's modification time. Report each correlation as an observation plus an interpretation.

---

## 4. Practical Implementation

### 4.1 Environment

Use a Linux laboratory system with The Sleuth Kit and Python. All commands are reference syntax. Validation status for all code is `NOT_TESTED`. Output is illustrative and not captured.

### 4.2 Enumerating streams with icat

```bash
# Purpose: list all streams of a file by record number
fls -r -p /cases/CASE-0001/working/ntfs.img > /cases/CASE-0001/output/fls_all.txt

# Purpose: extract the named stream "notes" from record 42
icat -n notes /cases/CASE-0001/working/ntfs.img 42 > /cases/CASE-0001/output/stream_notes.bin

# Purpose: hash the extracted stream
sha256sum /cases/CASE-0001/output/stream_notes.bin
```

Expected illustrative output is a SHA-256 value. Interpretation: compare the hash with known files or threat intelligence. Errors include a wrong stream name and an extension record that was not followed. Limitation: `icat` needs the exact stream name.

### 4.3 Enumerating stream names from raw attributes

```python
# Objective: list all named DATA attributes in one MFT record
# Dependencies: Python 3.9 or newer, standard library only
# Validation status: NOT_TESTED
import struct
from pathlib import Path

IMAGE = Path("/cases/CASE-0001/working/ntfs.img")
RECORD_SIZE = 1024
TARGET = 42

with IMAGE.open("rb") as handle:
    handle.seek(TARGET * RECORD_SIZE)
    record = handle.read(RECORD_SIZE)

first = struct.unpack_from("<H", record, 20)[0]
used = struct.unpack_from("<I", record, 24)[0]
offset = first
streams = []

while offset + 16 <= used:
    attr_type, attr_len = struct.unpack_from("<II", record, offset)
    if attr_len < 16 or offset + attr_len > used:
        break
    name_len = record[offset + 9]
    name_off = struct.unpack_from("<H", record, offset + 10)[0]
    instance = struct.unpack_from("<H", record, offset + 14)[0]
    if attr_type == 0x80 and name_len:
        start = offset + name_off
        name = record[start:start + 2 * name_len].decode("utf-16-le", errors="replace")
        if record[offset + 8] == 0:
            value_len = struct.unpack_from("<I", record, offset + 16)[0]
            streams.append((name, instance, "resident", value_len))
        else:
            real_size = struct.unpack_from("<Q", record, offset + 40)[0]
            streams.append((name, instance, "non-resident", real_size))
    if attr_type == 0xFFFFFFFF:
        break
    offset += attr_len

for stream in streams:
    print(stream)
```

The script walks the attribute chain and selects type 0x80 with a nonempty name. For resident streams it reads the value length at offset 16. For non-resident streams it reads the real size at offset 40. Interpretation: each row is one stream. Multiple rows show multiple streams.

Error handling stops on invalid lengths. A production script should log the offset and continue where possible. Evidence integrity: the image is read only. Limitation: the script does not follow extension records.

### 4.4 Windows live enumeration for comparison

```powershell
# Purpose: list streams on a disposable lab file
# Use only on lab data, not on evidence
Get-Item -Path D:\lab\report.txt -Stream *
```

Expected illustrative output lists `$DATA` and any named streams with lengths. Interpretation: compare with the image-based result. Differences can come from time passing between acquisitions or from tools that create their own streams. Limitation: a live query reflects current state and can update access times.

---

## 5. Advanced Analysis

### 5.1 Automation at scale

A large examination should enumerate streams for every record and store them in a table keyed by file reference. The table should include the stream name, instance, resident flag, size, hash, and raw attribute hash. Streams with executable hashes can be matched against known-good and known-bad sets. Streams with unusual names can be ranked for review, but ranking must not be reported as proof of malicious intent.

Automation must follow extension records. A parser that only reads the base record will undercount streams. It must also handle Unicode names and names with control characters.

### 5.2 Timeline construction

Streams do not carry their own timestamps. Timeline evidence comes from the owning file's `$STANDARD_INFORMATION` times and from USN records with stream reasons. A change to a stream updates the file's modification time. The examiner should label stream events as inferred from the parent file and journal rather than directly timestamped.

### 5.3 Cross-source correlation

Correlate a stream hash with process execution artefacts such as prefetch or registry run keys. Correlate a `Zone.Identifier` stream with browser history. Correlate stream names with USN `STREAM_CHANGE` records. A stream found in the MFT, in the journal, and in an execution artefact is much stronger evidence than one source alone.

### 5.4 Encrypted and compressed streams

Encrypted File System encryption applies to the file's data, including streams. An encrypted stream cannot be read without keys. BitLocker protects the whole volume. Compressed and sparse streams have run lists that differ from simple contiguous mappings. The examiner should not equate allocated size with logical size for such streams.

### 5.5 Anti-forensic indicators

Indicators include streams with random-looking names, streams holding executable code, streams on files that should not have them, stream names present in USN records but absent from current records, and a high ratio of stream data to main data. These patterns can also come from legitimate software. A baseline from a similar clean system is essential before claiming suspicious behaviour.

### 5.6 Research and emerging work

Research focuses on stream recovery from carved records, classification of mark-of-the-web formats across Windows versions, and correlation between stream writes and execution artefacts. New applications introduce new stream names, so reference lists need regular review. Deterministic enumeration should remain the standard. Heuristic scoring is a triage aid only.

---

### Worked Example: A File With Three Data Attributes

This example is illustrative. The examiner parses MFT record 77. The header validates. The used size is 640 bytes. The attribute chain contains one `$STANDARD_INFORMATION`, one `$FILE_NAME`, and three `$DATA` attributes. The first `$DATA` has no name. Its resident value length is 84 bytes. The second `$DATA` has name length 14 characters and name `Zone.Identifier`. Its resident value is 63 bytes. The third `$DATA` has name length 5 and name `notes`. It is non-resident, with a run list of two extents and a real size of 18,432 bytes.

The examiner records each stream in a table with its name, instance number, resident flag, size, and hash. The unnamed stream is the main content. `Zone.Identifier` is a browser marker. Its text includes a zone number, typically zone 3 for an internet download. The examiner extracts and hashes it. The `notes` stream is non-resident. The examiner decodes the run list and reads the referenced clusters from the working copy. The reconstructed stream is hashed.

Interpretation: the file object has three data forks. The main file is small. The browser marker suggests that a download tool wrote zone information. The `notes` stream holds additional content that a normal directory listing would not show. The examiner does not claim that a person hid the stream. An application could have created it. The report lists both possibilities.

The examiner then checks `$UsnJrnl`. A record with file reference 77 has reason `STREAM_CHANGE`. Its timestamp is close to the `$STANDARD_INFORMATION` modification time. This supports the conclusion that a stream changed at that point in the change sequence. The examiner records the timezone and states that the clock was not independently verified.

Finally, the examiner looks for the file's name in a directory index. The name in the index matches the `$FILE_NAME` attribute. This places the object in a directory. If the parent reference were broken, the examiner would report an unknown path instead.

### Streams in Deleted Records

When a file is deleted, NTFS clears the in-use flag. All `$DATA` attributes remain in the record until reuse. A deleted record with a named stream is therefore a rich source. The examiner can recover the stream name and, if resident, the stream content. If non-resident, the run list may still point to clusters that are free and unchanged.

Carved records can also contain streams. A record found in unallocated space with a valid fixup array and an `$ATTRIBUTE_LIST` may be an extension record holding only streams. The examiner should follow the base reference. If the base record is gone, the streams can still be reported as attributes of an unknown file. A name in a stream is not a file name. The distinction matters in reports.

### Legitimate Uses and Risk of Misinterpretation

Alternate data streams are used by many legitimate features. Browsers write zone identifiers. Some applications store icon or preview data. Security tools may attach labels. Cloud sync clients may store metadata. A stream with a name that looks unusual is not automatically malicious.

Risk comes from quick interpretation. A stream holding a small text marker may be a download record. A stream holding executable bytes may be an installer component. An examiner should extract the bytes, hash them, and look for context in logs, registry settings, and process artifacts. Intent must come from independent evidence. The stream alone cannot supply it.

### Limitations of Stream Enumeration

Some tools list only the first `$DATA` attribute. Some tools show stream names but not sizes. A tool that reads only the base record will miss streams in extension records. A tool that uses live Windows interfaces can change access times. The examiner should use a parser that walks all attributes and follows `$ATTRIBUTE_LIST`, and should record the tool version. A second tool should be used for cross-checking when available.

### Attribute Fields Used in Stream Analysis

The table below lists the fields an examiner reads in a named `$DATA` attribute. Each field is an observation. The interpretation comes later.

| Field | Location | Use | Limit |
|---|---|---|---|
| Type code | Attribute offset 0 | Identifies `$DATA` as 0x80 | Other attributes can share a name-like value |
| Length | Attribute offset 4 | Walks the attribute chain | Bad length stops parsing |
| Non-resident flag | Attribute offset 8 | Selects resident or run-list form | Wrong flag breaks decoding |
| Name length | Attribute offset 9 | Shows that a stream is named | Zero means main stream |
| Name offset | Attribute offset 10 | Locates the name | Must stay inside attribute length |
| Flags | Attribute offset 12 | Shows compression or encryption | Not all flags are documented for all versions |
| Instance | Attribute offset 14 | Distinguishes multiple streams | Instance numbers can be reused after deletion |
| Value length | Resident offset 16 | Gives stream size for resident data | Value follows at value offset |
| Real size | Non-resident offset 40 | Gives logical stream size | May differ from allocated size |
| Data run offset | Non-resident offset 32 | Locates the run list | Must stay inside attribute length |

A parser should validate the name offset against the attribute length before decoding. A name that extends beyond the attribute is damage or a false positive. The examiner should record the error and continue to the next attribute where possible.

### Worked Example: A Stream in an Extension Record

A base MFT record contains `$STANDARD_INFORMATION`, `$FILE_NAME`, and `$ATTRIBUTE_LIST`. It has no `$DATA` attribute. A parser that stops at the base record would report that the file has no content. The examiner reads the attribute list and finds an entry with type 0x80 and an instance of 3. The entry carries a file reference to extension record 300.

The examiner resolves record 300. It has a nonzero base reference pointing back to the base record. Its attributes include a named `$DATA` with name `payload`. The stream is non-resident with a run list of four extents. The examiner decodes the runs and extracts the content into the output directory. The content is hashed.

Interpretation: the file has a named stream stored in an extension record. The examiner does not claim that the stream was hidden by a person. An application may have written it. The examiner records the base reference as proof that the extension belongs to the base object.

This example shows why stream enumeration must follow `$ATTRIBUTE_LIST`. A tool that ignores extension records will undercount streams. The examiner should cross-check with a second tool and record any difference.

### Streams and the Mark of the Web

A downloaded file may carry a stream named `Zone.Identifier`. The stream is usually short text. It may include a zone number and source information. Zone 3 commonly indicates an internet source. The stream is written by Windows or by an application that handles downloads.

The examiner should extract the stream and record its exact bytes. A hash supports verification. The stream is evidence of a download marker, not proof of a specific site or person. A file copied from another downloaded file may retain the stream. A security tool may remove it. Its absence does not prove local creation.

### Streams in Carved Records

A carved record with a valid signature and fixups may contain named streams. The examiner should decode the full attribute chain. If the record is an extension, the base reference tells where to look. If the base record is gone, the stream can still be reported as an attribute of an unknown object. The stream name is not a file name. This distinction matters in the report.

Carved stream content is less reliable than content from an allocated record. The run list may point to clusters that were reused. Resident stream content in a carved record is more reliable because it is inside the record. The examiner should state which case applies.

### Detection and Defensive Relevance

Alternate data streams are legitimate. Antivirus products, browsers, and sync clients use them. Defensive tools can enumerate streams on live systems, but live enumeration can change access times. A forensic image is preferred. On a working copy, the examiner can list every named `$DATA` attribute without changing the source.

A detection rule based only on stream presence will produce many false positives. A better rule looks for unusual stream names, streams with executable content, or streams on file types that should not have them. Even then, the result is a lead. The examiner must validate content and look for context in logs and registry data.

### Reporting Structure

An ADS finding should list the file name, record number, stream name, instance, resident or non-resident state, size, and hash. It should state the source of each value. It should then give the interpretation and the alternatives. A statement that a stream existed is supported by the attribute. A statement that a person hid data is not supported without independent evidence.

## References

- [File System Forensic Analysis](https://www.pearson.com/store/p/file-system-forensic-analysis/P100000104126) — Brian Carrier. Addison-Wesley. 2005. Accessed 2026-11-27.
- [NTFS Overview](https://learn.microsoft.com/en-us/windows-server/storage/file-server/ntfs-overview) — Microsoft Learn. Accessed 2026-11-27.
- [Mark of the Web and Zone.Identifier](https://learn.microsoft.com/en-us/windows/win32/api/wininet/nf-wininet-internetgetzonefromurla) — Microsoft Learn. Accessed 2026-11-27.
- [USN_RECORD_V2 structure](https://learn.microsoft.com/en-us/windows/win32/api/winioctl/ns-winioctl-usn_record_v2) — Microsoft Learn. Accessed 2026-11-27.
- [The Sleuth Kit Documentation](https://www.sleuthkit.org/sleuthkit/docs.php) — The Sleuth Kit Project. Accessed 2026-11-27.
- [NIST SP 800-86: Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
