---
title: Logical Acquisition
aliases:
  - Logical Evidence Acquisition
  - File-Level Acquisition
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

# Logical Acquisition

> [!info]+ Key idea
>
> Logical acquisition collects files and structures as an operating system or application presents them. It is faster and often works on encrypted devices, but it usually misses deleted data and hidden areas that a physical image would preserve.

## 1. Fundamentals: what logical means

Logical acquisition works at the file and application level. Instead of reading sectors, the collector asks the system for files, directories, messages, or database records. The output is a set of files or an export produced by an application programming interface.

A simple example is copying a user's Documents folder. The file manager presents files and directories, and the copy captures them. It does not capture deleted files in unallocated space. It does not capture file slack or hidden partitions. It captures what the operating system is willing to show.

Logical acquisition is common in mobile forensics. A logical extraction of a phone may produce contacts, messages, call logs, and media through a device protocol or a backup mechanism. This can work on a device whose storage is encrypted, because the operating system decrypts data for its own APIs. The collector receives plaintext without needing the raw key. That is a major practical advantage.

The method is also common in cloud collection. An export from a provider gives records the account can access. There is no device to image. The export is logical because it reflects the service's view. See [[Cloud-Evidence-Collection]].

Logical acquisition is not a substitute for physical acquisition. The two answer different questions. A logical copy is useful when visible, decrypted content is the goal and time is limited. A physical copy is needed when deleted data, slack space, or hidden structures matter. See [[Physical-Acquisition]].

The term "logical" describes the view, not the truth. The operating system may be compromised and may present a false view. A collector states that limit rather than treating the export as a complete record.

## 2. Technical internals: mechanisms and outputs

Logical acquisition mechanisms fall into three groups.

File-level copy reads files through the operating system's file system interface. A backup utility, a file manager, or a script copies visible files. Metadata such as modification time may be preserved, but access times can change during the read. RFC 3227 warns against tools that update access times on all files.

Application export asks an application to produce its data. A messaging application may export a database or a readable report. A browser may export history. A cloud service may export account data through an API. The export format is defined by the application, not by the forensic process. The collector records the application version and the exact query.

Device protocol extraction asks a phone or tablet for specific data classes through a supported interface. On Android, a debugging bridge can copy files from accessible storage. The availability of this interface depends on device settings and lock state. NIST SP 800-101 Rev. 1, May 2014, discusses mobile acquisition categories but predates modern devices.

The diagram shows where logical acquisition sits relative to the system stack.

```mermaid
flowchart TD
 A["Application data"] --> B["Operating system file system"]
 B["Operating system file system"] --> C["Logical acquisition tool"]
 C["Logical acquisition tool"] --> D["Files or export"]
 E["Disk sectors or flash pages"] --> F["Physical acquisition tool"]
 F["Physical acquisition tool"] --> G["Bitstream image"]
 D["Files or export"] --> H["Verified derived evidence"]
 G["Bitstream image"] --> H["Verified derived evidence"]
```

The two paths start at different layers. The logical path goes through the operating system and captures the presented view. The physical path bypasses that view and captures storage bytes. Both end as derived evidence with hashes and records.

Verification for logical acquisition works at the output level. The collector hashes each exported file and records the count and size totals. There is no source hash of the whole device to compare, because the device was not read as a whole. That is a substantive limit, not a missing step. A reviewer cannot use a hash to show that a logical export is complete.

Metadata matters more in logical acquisition. Because the file set is the evidence, the record must state the source path, the tool, the application version, the export query, and the time. Without these, an export is a folder of files with unclear origin. See [[Evidence-Collection-Documentation]].

## 3. Forensic analysis: supported claims and alternatives

A logical export supports a claim about what the system presented at export time. A message in an export shows that the application made that record available. A file in a copy shows that the operating system exposed that path. These are observations about the presented view.

It does not prove that no other records existed. A deleted message may be absent from the export but present in the application database or in unallocated space. A hidden file may be excluded by the tool. A malicious application may present altered data through its own interface. The collector states these limits.

It does not prove authenticity of content. A message shown in an export can be edited, fabricated, or imported from a backup. Provenance requires additional evidence such as provider records, device identifiers, and correlation with other artifacts. State that clearly in findings.

Alternative explanations are important for logical results. An empty folder may mean no data, a permission problem, a wrong account, a failed export, or a tool version that does not support the data class. A missing message may mean deletion, a date filter in the query, or a sync delay. A timestamp may reflect the export time rather than the original event time. Do not treat the export as a complete history.

Clock handling follows the general rule. RFC 3227 asks collectors to note the difference between the system clock and UTC and to label each timestamp. Application timestamps may use local time, UTC, or a provider-specific format. Convert them explicitly when building a timeline. Never treat a timestamp as proof of a person's action.

## 4. Practical implementation: file-level logical copy

The examples below are for an authorized disposable Linux virtual machine. Validation label: standard utilities; output illustrative.

Copy a visible directory while preserving metadata.

```bash
mkdir -p ~/forensics_lab/logical_output
cp -a ~/forensics_lab/lab_source/documents ~/forensics_lab/logical_output/
```

Purpose: copy visible files and directories. The `-a` flag preserves mode, ownership, and timestamps where possible. Expected output is empty. Limitation: the copy does not include deleted files or unallocated space. It may update access times on the source depending on mount options.

List the exported files and count them.

```bash
find ~/forensics_lab/logical_output/documents -type f | sort > ~/forensics_lab/logical_output/file_list.txt
wc -l ~/forensics_lab/logical_output/file_list.txt
```

Purpose: create an inventory of the export. `find -type f` lists regular files. `wc -l` counts lines. Expected output is one count. Interpretation: the count describes the export, not the source device.

Hash each exported file with Python. Validation label: `NOT_TESTED`.

```python
#!/usr/bin/env python3
"""Hash every file in a logical export and write a manifest."""
import hashlib
import json
from pathlib import Path

EXPORT = Path.home() / "forensics_lab" / "logical_output" / "documents"
MANIFEST = Path.home() / "forensics_lab" / "logical_output" / "logical_manifest.json"
BLOCK = 65536


def digest(path: Path) -> str:
    """Return the SHA-256 digest of a file read in binary blocks."""
    hasher = hashlib.sha256()
    with path.open("rb") as handle:
        for block in iter(lambda: handle.read(BLOCK), b""):
            hasher.update(block)
    return hasher.hexdigest()


def main() -> None:
    """Write one record per exported file."""
    records = [
        {
            "relative_path": str(path.relative_to(EXPORT)),
            "size_bytes": path.stat().st_size,
            "hash_algorithm": "sha256",
            "hash_value": digest(path),
        }
        for path in sorted(EXPORT.rglob("*"))
        if path.is_file()
    ]
    MANIFEST.write_text(json.dumps(records, indent=2) + "\n", encoding="utf-8")


if __name__ == "__main__":
    main()
```

Objective: bind each exported file to a hash. Dependencies: Python 3.11 standard library. Installation: none. Structure: `digest` reads in blocks; `main` walks the export and writes records. Execution: `python3 logical_manifest.py`. Expected output: a JSON array. Error handling: an empty export produces an empty array. Evidence-integrity implications: the export is opened read-only. Limitations: no source device hash, no completeness proof, and no tool version field. Add those in the case notes.

For a mobile logical example in an authorized lab, a debugging bridge file copy may be used. This requires explicit authorization and a test device.

```bash
adb devices
adb pull /sdcard/Download/ /home/learner/forensics_lab/logical_output/phone_downloads/
```

Purpose: list connected test devices and copy accessible media. Expected output: a device line and transfer progress. Limitation: availability depends on device settings and lock state. This is a lab-only example. Do not use it on a device you do not own or are not authorized to examine.

## 5. Advanced topics: encrypted devices, backups, and completeness

Logical acquisition is often the only practical route on an encrypted device. The operating system decrypts data for its own interfaces, so an API export can yield readable records. The collector records that the result depends on the device being unlocked at collection time. A locked device may produce nothing. NIST SP 800-101 Rev. 1, May 2014, is the published guide, with the stated limit that it predates modern devices.

Backups are a special logical source. A cloud or local backup may contain an older copy of data that no longer exists on the device. The backup is a derived artifact with its own provenance. The collector records the account, backup date, and export method. A hash of the backup file supports integrity of the file, not of the original device state.

Application-level extraction can recover more than a file copy. A database export may include records that the application presents but that are not exposed as ordinary files. The schema and export logic become part of the provenance. A change in application version can change the export format, so record the version.

Completeness is the central advanced concern. Logical acquisition has no natural source hash that proves a complete copy. The collector compensates with counts, checksums per file, inventory cross-checks, and explicit scope statements. A reviewer should be able to see what was requested and what was returned. If a query asked for messages in a date range, the record states the range and the record count.

Anti-forensics affects logical views. An application may hide records, a device may present a decoy profile, or a malicious process may filter API results. A collector who suspects this records the limitation and seeks corroboration from a physical image, a provider export, or another device. Do not claim that a logical export is exhaustive.

### Backup-based logical collection

A backup is a logical source with its own provenance. It may contain files that no longer exist on the original device, or older versions of a file that was changed. A mobile cloud backup may include messages, contacts, and application data that a direct device export cannot show. A server backup may hold a log that rotated off the live system.

The collector records the account, the backup date, the provider, and the export method. A backup is a derived artifact. Its hash supports integrity of the exported file, not of the original device state at the time the backup was made. The time the backup was created comes from provider records and may use a different timezone than the local system.

Backups create an alternative explanation for any artifact. A file in a backup may be an older version, a copy from another device, or a record imported from elsewhere. Do not treat a backup item as proof of what existed on a specific device at a specific time. Correlate with device records and other evidence before drawing that conclusion.

### Application API exports

An application programming interface export asks a service to return records the account can access. The collector records the provider, account identifier, query parameters, time range, and the exact time of the export. The application version and interface version matter because they define the format. A change in either can change field names and record counts.

The export is the presented view. It may omit records the account cannot access, records deleted before the query, or records outside the requested range. A count and a checksum per record help show what was returned. A reviewer should be able to re-run the query and compare the result, though the service may have changed in the meantime.

API exports are common in cloud cases. See [[Cloud-Evidence-Collection]] for the wider workflow. The hash of the export file supports integrity of that file. It does not establish that the provider's database was unchanged or that the export was complete. Those depend on the query and the provider's retention behavior.

### Checking completeness and documenting limits

Logical acquisition has no natural source hash. There is no single byte sequence on the device that corresponds to the export. Completeness is therefore assessed by other means: a file count, a size total, a list of requested data classes, and a statement of what was excluded. A query that requested a date range should state that range.

A useful practice is to export twice and compare counts. Two exports at different times may legitimately differ if new records arrived. A difference in the opposite direction may indicate a retention change or a query error. Record the comparison rather than discarding one export.

The finding must state the limit plainly. "The export contained 412 messages within the requested range" is an observation. "The device held 412 messages" is a broader claim the export cannot support. An alternative explanation for missing data includes deletion, a filter in the query, a sync delay, or a permission restriction. State these when the result matters.

### Tool trust and contamination

Logical tools read through the operating system or application. A compromised system can present a false view. RFC 3227 warns against trusting programs on the system and recommends prepared tools on read-only media. A collector who suspects manipulation records that risk and seeks corroboration from a physical image or a provider export.

File-level copies may change access times on the source. RFC 3227 warns specifically against tools that update access times across the system. If such a change occurs, the record states it. A small metadata change is preferable to losing the content, but it must not be hidden.

### Data classes commonly collected

Logical collection usually targets named classes. On a computer these include user documents, browser history, email stores, chat databases, and application configuration. On a mobile device they include contacts, messages, call logs, media, and application data. In a cloud service they include account records, audit events, object listings, and exported databases. Each class should be listed in the record with the tool or query that produced it.

A class list does not guarantee completeness. A messaging application may store data in several databases. A browser may keep history in more than one profile. A cloud service may expose an event through one endpoint and a record through another. The collector records what was requested and what was returned, then states any known gaps.

Application version matters because it defines where data lives and how it is formatted. A change between versions can move a database or rename a field. Record the version before export. The memory forensics module at `06-Memory-Forensics/` also covers application artifacts, but from the memory side.

### Chain of custody for exports

A logical export is derived evidence. It receives an identifier, a hash per file, a collector, a UTC timestamp, a timezone, a tool name and version, and a storage location. The source device or account receives its own reference. The export record links the two. A reviewer can then trace a file back to the collection event.

Transfers apply to exports as well as to devices. If an export is handed to another examiner, the transfer entry records the role change, the time, the reason, and a hash verification at handover. See [[Evidence-Transfer]]. A folder shared on a network drive without a transfer entry is a custody defect even if the files hash correctly.

Working copies follow the same rule as for images. Analyze a copy of the export, not the export itself. This is especially important for database files, which a viewer may modify by creating lock or journal files. The reference export stays unchanged.

### Failure cases

A common failure is an empty export caused by a permission problem. The record should state the account used and the permissions observed. An empty result is not proof that no data existed. Another failure is a partial export that stops at a size limit. Compare the file count with the expected count from the application where possible.

A third failure is a wrong date filter. A query that requests the wrong range returns records that look plausible but miss the event. State the range in the record so a reviewer can spot the error. A fourth is a conversion that changes line endings or encoding. Hash the raw export before any conversion and record both values.

A final failure is treating the export as a complete device image. A logical export cannot support claims about deleted data or unallocated space. A finding that needs those must rely on a physical acquisition. See [[Physical-Acquisition]] for that method.

## Summary

Logical acquisition captures the presented view of files and applications. It is fast and can work on encrypted devices, but it misses deleted data and cannot prove completeness. Verification works at the output level with per-file hashes and counts. Findings must separate the presented view from claims about what really existed. The workflow connects to [[Physical-Acquisition]], [[Bitstream-Acquisition]], and [[Forensic-Acquisition-Verification]].

## References

- [Guidelines for Evidence Collection and Archiving (RFC 3227)](https://www.rfc-editor.org/rfc/rfc3227) — D. Brezinski and T. Killalea, IETF. February 2002. Accessed 2026-11-27.
- [ISO/IEC 27037:2012: Guidelines for identification, collection, acquisition and preservation of digital evidence](https://www.iso.org/standard/44381.html) — ISO/IEC. 2012. Accessed 2026-11-27.
- [NIST SP 800-86: Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Historical guidance. Accessed 2026-11-27.
- [NIST SP 800-101 Rev. 1: Guidelines on Mobile Device Forensics](https://csrc.nist.gov/pubs/sp/800/101/r1/final) — NIST. May 2014. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
