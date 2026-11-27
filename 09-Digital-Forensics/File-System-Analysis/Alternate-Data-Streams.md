---
title: Alternate Data Streams
aliases:
  - ADS
  - NTFS Alternate Data Streams
tags:
  - digital-forensics
  - file-system-analysis
  - ntfs
  - hidden-data
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: File System Analysis
difficulty: intermediate
---

# Alternate Data Streams

> [!info]+ Key idea
>
> An alternate data stream is a second body of data attached to a file name on NTFS. The default stream holds normal content. Named streams can hold metadata or hidden data. A stream is not proof of concealment by a person. Many ordinary Windows features create streams.

Alternate data streams (ADS) are one of the most discussed NTFS features in forensics. They are also one of the most misunderstood. A stream can hold a browser safety marker created by the operating system. It can also hold data placed there deliberately. The examiner must tell these apart by evidence, not by assumption.

This note builds on [[NTFS]], [[File-Attributes]], and [[Hidden-Data]] concepts. Stream-specific NTFS internals also appear in [[NTFS-Alternate-Data-Streams]] in the internals section.

---

## 1. Fundamentals

### 1.1 Definition

An alternate data stream is a named sequence of bytes associated with a file or directory on NTFS. Every file has an unnamed default stream. That default stream is what users see when they open the file in an ordinary application. A file can also have additional named streams.

The syntax for a stream name is the file name, a colon, and the stream name. For example, `notes.txt:hidden` refers to a stream named `hidden` attached to `notes.txt`.

### 1.2 Why streams exist

NTFS was designed to support different applications attaching different kinds of data to the same object. A file could hold its content in the default stream and a thumbnail in a named stream. A web download could carry a marker in a named stream without changing the file content.

The design is flexible. Flexibility also creates forensic complexity. Named streams are not shown by ordinary directory listings. They do not appear in File Explorer by default. An examiner must use specific tools to find them.

The same flexibility means that a stream can be ordinary or unusual. The tool reports bytes. The examiner decides meaning only after identifying the writer and comparing with other evidence.

### 1.3 Simple example

Consider a text file named `readme.txt`. The default stream contains the text. A named stream called `Zone.Identifier` may contain three lines written by Windows when the file came from the internet. Those lines include a zone number and a source uniform resource locator (URL).

A user opening `readme.txt` sees only the text. A tool that lists streams sees `readme.txt:Zone.Identifier`. The stream size is usually small, often under a few hundred bytes. Larger streams exist and are more likely to attract forensic attention because they carry meaningful content.

### 1.4 Terminology

The default stream is the unnamed `$DATA` attribute. It holds normal file content.

A named stream is another `$DATA` attribute with a name field.

A stream type is a name that Windows uses for a purpose. `Zone.Identifier` is the best-known example.

A marker of the web is a common name for the `Zone.Identifier` stream. It records that a file came from an untrusted zone.

### 1.5 Where streams appear

Streams are a feature of NTFS. They do not exist on FAT, exFAT, or ext file systems. A file copied to a non-NTFS volume loses its streams unless the copy method explicitly preserves them.

Windows 10 and later support streams on NTFS volumes. ReFS does not support named streams in the same way. Cloud sync clients may strip streams during upload and download.

### 1.6 Why streams matter in forensics

Streams matter for three reasons. First, they provide evidence of origin such as the zone marker. Second, they can hold content that a user or tool placed outside the default stream. Third, their absence can be as informative as their presence, because copying or uploading may remove them.

An examiner treats a stream as an artifact with several possible explanations. Concealment is one possibility. Ordinary system behavior is another.

---

## 2. Technical Internals

### 2.1 NTFS attribute structure

NTFS stores file data in attributes inside master file table records. An attribute has a type code, a length, and flags. The `$DATA` attribute type code is 0x80.

A small stream can be resident. A resident attribute stores its bytes inside the master file table record. A larger stream is non-resident. A non-resident attribute points to clusters in the data area through a mapping pairs array.

A file can have several `$DATA` attributes. The unnamed one is the default stream. Named ones are alternate streams. Each has its own allocation size, real size, and timestamps in some cases.

### 2.2 Stream naming rules

A stream name follows the file name after a colon. The stream name can contain spaces and some special characters. It cannot contain a backslash or a colon.

Windows APIs use the same colon syntax. Command-line tools must quote the path correctly. A colon in a path is interpreted as a stream separator on NTFS.

### 2.3 Zone.Identifier

The `Zone.Identifier` stream is created by Windows when a file is downloaded from an untrusted location. Applications that honor the marker may warn the user or block execution. The stream usually contains a header and fields such as a zone identifier and a referrer URL.

Zone values map to security zones. A common value indicates the internet zone. Another indicates the local machine zone. The exact mapping is defined by Windows.

The stream can be removed by user action or by tools that clean download markers. Its absence does not prove the file was created locally.

### 2.4 Other common streams

Windows creates streams for several purposes. A file may carry a stream with a friendly name used by shell features. A directory may hold a stream that records a view setting. Some applications store thumbnails or search properties in streams.

Antivirus tools and office applications may write their own streams. An examiner should identify the writing application before assigning meaning to a stream.

### 2.5 Stream lifetimes

Streams are created and deleted independently of the default stream. Deleting the file deletes all streams attached to its name. Copying the default stream alone loses them. Moving a file within the same NTFS volume usually preserves streams because the file record moves with them.

Some backup and archive formats preserve streams. Others do not. The examiner records the tool used for any copy or acquisition step.

### 2.6 Detection mechanisms

Tools find streams by reading the master file table. They look for multiple `$DATA` attributes in a record. This is more reliable than scanning the file system through normal application programming interfaces, because some APIs hide streams by default.

The Sleuth Kit can list and extract streams by attribute address. Windows PowerShell can list streams with the `Get-Item` command and the `-Stream` option. Sysinternals Streams is a dedicated tool.

### 2.7 Detection workflow

The diagram shows how an examiner moves from a file to a stream finding.

```mermaid
flowchart TD
  A["Parse NTFS master file table"] --> B["Find records with multiple data attributes"]
  B --> C["List stream names and sizes"]
  C --> D{"Stream is Zone.Identifier"}
  D -->|Yes| E["Record origin marker and URL"]
  D -->|No| F["Identify owning application or content"]
  F --> G{"Content meaningful"}
  G -->|Yes| H["Extract, hash, and inventory"]
  G -->|No| I["Record as unexplained stream"]
  E --> J["State alternatives and limits"]
  H --> J["State alternatives and limits"]
  I --> J["State alternatives and limits"]
```

The diagram keeps the common zone marker separate from other streams. A finding about origin is different from a finding about hidden content.

---

## 3. Forensic Analysis

### 3.1 Observation

An observation records the parent file, the stream name, the size, and the byte values or hash. Example: the file `report.pdf` has a named stream `Zone.Identifier` of this size containing this text.

The examiner also records the tool and the attribute address. Another examiner can then navigate to the same bytes.

### 3.2 Interpretation

Interpretation assigns meaning. A `Zone.Identifier` stream suggests that a Windows component marked the file as coming from an external zone. A large unnamed-name stream with executable content suggests data placed in a stream. A stream whose name matches an application may suggest that application wrote it.

Interpretation must not claim who placed the data. Streams are written by software. A person may have caused the software to act, but the stream alone does not establish that. Correlation with logs, process artifacts, or user accounts is required before any statement about a person.

### 3.3 Supported and unsupported conclusions

Supported conclusions include the following.

- This file record contains this named stream.
- The stream contains these bytes and has this hash.
- The stream matches a known system marker format.
- The stream is absent from this copy of the file.

Unsupported conclusions include the following.

- A person deliberately hid data in the stream.
- The file was downloaded by a named person.
- The stream was created at the exact displayed time.

### 3.4 Artifact creation

System streams are created by Windows components during downloads and shell operations. Application streams are created by software that chooses to use them. Both are normal behavior.

A stream may also be created by a tool that writes data outside the default content. That is a possible explanation for an unexplained stream. It is not the only explanation.

### 3.5 Reliability and limitations

Stream detection depends on parsing the master file table. If the record is damaged or reused, streams may be missed. Tools that use high-level Windows APIs may hide streams unless the correct flags are used.

Copying evidence to a non-NTFS medium destroys streams. Acquisition must preserve the NTFS structure. The examiner records the acquisition method and verifies that stream metadata was preserved. A verification step compares the number of stream-bearing records in the image with the number seen after acquisition. A mismatch means the acquisition method lost metadata.

### 3.6 Alternative explanations

An unexplained stream has several explanations. It may be an application property. It may be a downloaded-file marker from an unusual source. It may be data placed there by a user. It may be a leftover from a deleted parent file name that was reused.

A missing zone marker also has alternatives. The file may have been created locally. The marker may have been removed by a cleanup tool. The copy process may have stripped it.

### 3.7 Correlation

Stream findings combine with other evidence. A zone marker URL can be compared with browser history in `07-Web-Security/` resources. A stream creation time can be compared with a timeline from [[Timeline-Reconstruction]]. An unexpected executable stream can be compared with process artifacts in `06-Memory-Forensics/`. Use path text for other domains.

### 3.8 Common mistakes

The first mistake is treating every stream as malicious. The second is assuming a zone marker proves a download by a person. The third is copying evidence in a way that strips streams. The fourth is using a tool that hides streams. The fifth is claiming that a stream was created at a specific human event time.

### 3.9 Worked scenario

An examiner finds a text file with a named stream containing a block of compressed data. The stream name does not match a known application. The default stream is a short note.

The examiner records the observation and extracts the stream to a working directory. The stream is hashed. Decompression yields a set of configuration files.

The interpretation is limited. The stream contains data that was not visible in the default content. Possible explanations include an application cache, a deliberately placed archive, or a leftover from another tool. The examiner does not conclude that a person hid the data. Correlation with application logs and timeline events is required.

---

## 4. Practical Implementation

### 4.1 Windows command prompt

```cmd
dir /r C:\Lab\sample.txt
```

Purpose: list files and show alternate data streams. Installation: built into Windows. Syntax: `dir /r PATH`. Privileges: none. Expected output: the normal listing plus lines showing `FILE:STREAM:$DATA` and a size. Interpretation: each extra line is a named stream. Limitation: `dir /r` may not show every stream type. Use a command prompt in a lab directory.

### 4.2 PowerShell

```powershell
Get-Item -Path 'C:\Lab\sample.txt' -Stream * | Select-Object Stream, Length
```

Purpose: enumerate all streams of a file. Installation: built into PowerShell. Syntax: `Get-Item -Path PATH -Stream *`. Privileges: none. Expected output: a table of stream names and lengths. Interpretation: the `:$DATA` default stream is listed alongside named streams. Limitation: requires NTFS. On non-NTFS volumes the command fails.

### 4.3 Sysinternals Streams

```cmd
streams.exe -s C:\Lab
```

Purpose: scan a directory tree for named streams. Installation: download from the official Sysinternals site and record the version. Syntax: `streams.exe -s PATH`. `-s` recurses. Privileges: may need elevation for protected locations. Expected output: file paths with stream names and sizes. Interpretation: a finding is a lead. Limitation: the tool reports streams but does not interpret them.

### 4.4 Python: listing streams with The Sleuth Kit

The Sleuth Kit exposes streams as attributes. The `fls` command shows them with an attribute identifier.

```bash
# List files and stream attributes from an NTFS image
fls -r -o 2048 evidence.dd | findstr ':'
```

Purpose: highlight entries that contain stream names. Installation: The Sleuth Kit and a Windows command shell. Syntax: `fls -r -o OFFSET IMAGE | findstr ':'`. Privileges: none for image input. Expected output: lines with names containing colons. Interpretation: these are named streams recorded in the master file table. Limitation: text filtering can miss unusual names. Use the full `fls` output for review.

### 4.5 Python: reading a named stream

On Windows, Python can open a stream using the colon syntax. This example is for a lab file only.

```python
#!/usr/bin/env python3
"""Read a named stream from an NTFS file in a lab directory."""
from pathlib import Path

PATH = Path(r"C:\Lab\sample.txt:Zone.Identifier")

def main():
    data = PATH.read_bytes()
    print(f"stream_bytes={len(data)}")
    for line in data.splitlines():
        print(line.decode("utf-8", errors="replace"))

if __name__ == "__main__":
    main()
```

Objective: read the bytes of a named stream. Dependencies: Python 3 on Windows with NTFS. Installation: none. Structure: the path string includes the stream name after a colon. `read_bytes` returns the stream content. Execution: `python3 read_stream.py`. Expected output: a byte count and decoded lines shown as illustrative text. Interpretation: a zone marker contains a header and fields. Error handling: a missing stream raises an exception. Limitation: this works only on Windows with NTFS. Copying the file to another medium loses the stream. Do not use on evidence. Code validation: NOT_TESTED.

### 4.6 Python: hashing extracted streams

A hash ties each stream to exact bytes for the report.

```python
#!/usr/bin/env python3
"""Hash a set of extracted stream files."""
import hashlib
from pathlib import Path

SOURCE = Path("working/streams")
CHUNK = 1024 * 1024

def sha256_file(path):
    digest = hashlib.sha256()
    with path.open("rb") as handle:
        for block in iter(lambda: handle.read(CHUNK), b""):
            digest.update(block)
    return digest.hexdigest()

def main():
    for path in sorted(SOURCE.iterdir()):
        if path.is_file():
            print(sha256_file(path), path.name, path.stat().st_size)

if __name__ == "__main__":
    main()
```

Objective: produce a hash inventory of extracted streams. Dependencies: Python 3 standard library. Installation: none. Execution: `python3 hash_streams.py`. Expected output: hash, name, and size lines. Interpretation: a hash identifies bytes, not origin. Error handling: unreadable files stop the run. Limitation: extraction must already have preserved the stream. Code validation: NOT_TESTED.

---

## 5. Advanced Analysis

### 5.1 Automation at scale

A case image may hold thousands of stream-bearing files. A pipeline parses the master file table, extracts every named stream, hashes it, and classifies it by name and content. Known system streams are filtered. Unexplained streams go to review.

### 5.2 Cross-source correlation

A zone marker URL can be compared with browser artifacts in `07-Web-Security/`. A stream time can be compared with the super timeline. An unexpected stream with executable content can be compared with process and module artifacts in memory.

### 5.3 Anti-forensic indicators

Indicators include long streams with random content, stream names that mimic system markers, many files with identical stream content, and streams whose timestamps differ sharply from the parent. These are observations. They do not prove who created them.

### 5.4 Encrypted and cloud evidence

Cloud clients may strip streams during synchronization. An image taken from a synced folder may lack markers that existed on the original machine. Encrypted containers may hide streams entirely. The examiner records these limits.

A stream that survives a sync may be regenerated by the client on the new machine. Its timestamps may reflect the sync rather than the original write. Such a stream is still evidence, but it belongs in the timeline as a sync event.

### 5.5 Research and validation

Windows versions change stream behavior. A marker format may change. Examiners validate their tools with lab files whose streams are known. Validation results belong in the case record.

### 5.6 Reporting

A report states the parent file, stream name, size, bytes or hash, tool and version, and alternatives. It separates system markers from unexplained content. It never claims that a stream proves concealment by a person.

The method section of the report names the acquisition tool and version, the file system type, the stream enumeration tool, and the extraction method. It records whether the acquisition preserved NTFS metadata. Without that information, a reader cannot judge whether a negative stream finding means anything.

### 5.8 Worked scenario with alternatives

Consider a downloaded installer that carries a zone marker and a second named stream with a compressed payload. The default stream is the installer itself.

The examiner records both streams and hashes each. The zone marker is identified as a system-created origin marker. The compressed payload is extracted and identified as a configuration bundle.

The interpretation is limited. The zone marker suggests that a Windows component marked the file as coming from an external zone. The payload suggests that some software attached additional content. It does not show who attached it or why.

The alternatives are listed. The payload may be part of the installer package. It may be added by a download manager. It may be placed there deliberately. The examiner does not choose among them from the stream alone. Correlation with the installer behavior and timeline events is needed.

### 5.9 Limits of correlation

Streams rarely answer a question by themselves. They contribute to a broader picture. A zone marker without a matching browser record is weaker. A payload without a known writer is weaker. An unexplained stream whose creation time falls in a period of missing logs is harder to interpret.

The examiner states these limits explicitly. A reader should understand that a stream is one observation among many.

### 2.8 Stream size and allocation

Each stream has its own allocation size and real size. The allocation size is the space reserved on disk. The real size is the number of meaningful bytes. A small stream may be resident inside the master file table record, which means it occupies no separate clusters. A large stream is non-resident and uses cluster chains like a normal file.

Resident streams can survive in slack space or in an unused record after the parent is deleted. A tool that only looks at live files will miss them. A tool that parses raw records can still find them. This is one reason that image-level analysis is preferred over live system inspection.

### 2.9 Comparing streams with extended attributes

Alternate data streams and extended attributes solve similar problems on different systems. Both attach extra data to a file. Streams are a Windows NTFS feature accessed through a colon in the path. Extended attributes are a Linux and macOS feature accessed through separate system calls. See [[Extended-Attributes]].

The forensic implications differ. Copying a file between NTFS and ext may lose whichever metadata the destination does not support. An examiner who moves evidence between systems must record what was preserved and what was lost.

### 2.10 Stream timestamps

A named stream carries its own timestamps in its attribute header. These times can differ from the parent file times. A stream may be older than the parent if it was copied from another object. It may be newer if an application updated it later.

The examiner records stream times separately. They are recorded values subject to the same clock and timezone limits as any other timestamp. They do not prove when a person wrote the stream.

### 3.10 Reliability of stream findings

Stream findings depend on three conditions. The acquisition must preserve NTFS metadata. The tool must parse master file table attributes instead of relying on high-level APIs. The record must still contain the stream at the time of acquisition.

If any condition fails, a stream may be missed. A negative finding must therefore be stated as not observed with this tool and method. It must not be stated as no stream exists. This distinction protects the report from overclaiming.

### 4.7 Python: scanning an exported stream inventory

The Sleuth Kit can export a text listing of file records. This script reads such a listing and reports lines that contain a stream separator. It reads a prepared text file and writes nothing.

```python
#!/usr/bin/env python3
"""Find stream entries in a prepared Sleuth Kit listing."""
from pathlib import Path

LISTING = Path("reports/fls-output.txt")

def main():
    hits = []
    for number, line in enumerate(LISTING.read_text(
            encoding="utf-8", errors="replace").splitlines(), 1):
        if ":" in line and "$DATA" in line:
            hits.append((number, line.strip()))
    for number, line in hits:
        print(f"line {number}: {line}")
    print(f"total_stream_lines={len(hits)}")

if __name__ == "__main__":
    main()
```

Objective: highlight stream-bearing entries in an exported listing. Dependencies: Python 3 standard library. Installation: none. Structure: the script scans for a colon and the data attribute name. Execution: `python3 scan_stream_listing.py`. Expected output: matching lines and a count, shown as illustrative text. Interpretation: each hit is a lead that should be verified against the master file table record. Error handling: a missing file raises an exception. Limitation: text filtering is approximate and depends on tool output format. Code validation: NOT_TESTED.

### 4.8 Python: duplicate stream content

Identical stream content across files can indicate a common source such as a download marker or an application template.

```python
#!/usr/bin/env python3
"""Group extracted stream files by SHA-256."""
import hashlib
from collections import defaultdict
from pathlib import Path

SOURCE = Path("working/streams")
CHUNK = 1024 * 1024

def sha256_file(path):
    digest = hashlib.sha256()
    with path.open("rb") as handle:
        for block in iter(lambda: handle.read(CHUNK), b""):
            digest.update(block)
    return digest.hexdigest()

def main():
    groups = defaultdict(list)
    for path in sorted(SOURCE.rglob("*")):
        if path.is_file():
            groups[sha256_file(path)].append(str(path))
    for digest, paths in groups.items():
        if len(paths) > 1:
            print(digest, len(paths))

if __name__ == "__main__":
    main()
```

Objective: find identical stream content. Dependencies: Python 3 standard library. Installation: none. Execution: `python3 duplicate_streams.py`. Expected output: hash and count pairs. Interpretation: identical bytes do not prove a common writer. System markers naturally repeat. Code validation: NOT_TESTED.

### 5.7 Additional reporting considerations

A report on streams should answer four questions. What is the parent object? What is the stream name and size? What does the content contain? What tool and method found it?

The report then states alternatives. For a zone marker, alternatives include a genuine download, a copied marker, or a marker removed and recreated by a tool. For unexplained content, alternatives include an application cache, a deliberate placement, and a leftover from a reused record.

---

## Summary

Alternate data streams are named data attributes on NTFS. The default stream holds normal content. Named streams hold markers or other data. The `Zone.Identifier` stream is common and system-created. Streams require NTFS-aware acquisition and parsing. Detection alone does not prove concealment. Record the stream, hash its bytes, identify the writer where possible, and state alternatives.

---

## References

- [NIST SP 800-86](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [File System Forensic Analysis](https://www.sleuthkit.org/book/) — Brian Carrier. Addison-Wesley. Accessed 2026-11-27.
- [The Sleuth Kit Documentation](https://www.sleuthkit.org/sleuthkit/documentation.php) — Brian Carrier and contributors. Accessed 2026-11-27.
- [Microsoft Learn: Alternate Data Streams](https://learn.microsoft.com/en-us/windows/win32/fileio/file-streams) — Microsoft. Accessed 2026-11-27.
- [Sysinternals Streams](https://learn.microsoft.com/en-us/sysinternals/downloads/streams) — Microsoft. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
