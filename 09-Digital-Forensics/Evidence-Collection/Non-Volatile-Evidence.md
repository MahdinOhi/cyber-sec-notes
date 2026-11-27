---
title: Non-Volatile Evidence
aliases:
  - Non-Volatile Digital Evidence
  - Persistent Evidence
tags:
  - digital-forensics
  - evidence-collection
  - concept
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Module 03 Evidence Collection
difficulty: beginner
---

# Non-Volatile Evidence

> [!info]+ Key idea
>
> Non-volatile evidence persists without power. It includes hard drives, solid-state drives, removable media, optical discs, backups, and archived records, and it is usually acquired by imaging with write protection after volatile data is captured.

## 1. Fundamentals: what persists and why it matters

Non-volatile evidence is data that remains when a device is powered off. The main example is storage: magnetic hard disk drives, solid-state drives, universal serial bus drives, memory cards, optical discs, and tape. Firmware and read-only memory also persist, as do configuration files and account records held by a service.

Persistence makes this evidence attractive. It can be collected after a system is shut down. It can be imaged and hashed with well-understood tools. It often contains the artifacts that answer the investigation question: files, logs, browser history, database records, and deleted data in unallocated space.

Persistence does not mean permanence. A solid-state drive with TRIM enabled may discard deleted data quickly. A backup may be overwritten on a schedule. A cloud record may expire under a retention policy. Non-volatile simply means it does not require continuous power. The collection order still applies, but the time scale is longer than for memory. See [[Order-of-Volatility]].

RFC 3227 places disk below temporary file systems and above remote logging data in its example order. It recommends making a bit-level copy of the media and analyzing a copy of that evidence copy, because forensic analysis almost certainly changes access times. That advice shapes the whole acquisition workflow. See [[Bitstream-Acquisition]] and [[Forensic-Disk-Imaging]].

The fundamentals module note [[Volatile-vs-Non-Volatile-Evidence]] introduces the distinction from the evidence-quality side. This note focuses on the operational handling of persistent sources.

A beginner may assume non-volatile evidence is always on a local disk. Modern cases often place the relevant records elsewhere: a log server, a cloud account, a backup service, or a mobile sync. These are persistent but remote. Their acquisition method is an export or an application programming interface query, not a disk image. The hash then describes the export, not the provider's database.

## 2. Technical internals: storage families and their behavior

Magnetic hard disk drives store data on spinning platters. When a file is deleted, the operating system usually marks its space as free without erasing the bytes. Those bytes can often be recovered until new data overwrites them. Slack space, the unused part of the last cluster of a file, may hold remnants of earlier content. These properties make bitstream images valuable.

Solid-state drives store data in flash memory and use a flash translation layer to map logical addresses to physical pages. Two mechanisms change the forensic picture. TRIM tells the drive that certain blocks are no longer in use, allowing the controller to erase them. Wear leveling spreads writes across the device so that no single block wears out. As a result, deleted data may disappear faster than on a magnetic drive, and a logical image may not reveal all physical copies of data. These are limits, not reasons to skip imaging. See the disk forensics module at `04-Disk-Forensics/`.

Optical discs and tape are older but still appear in archives. They are read-only or append-only in many cases, which helps preservation. Their capacity and access speed shape the imaging method. Tape may require specialized hardware and a long read time.

Firmware and read-only memory hold code that persists across power cycles. They may contain configuration, device identifiers, or malicious modifications. Acquiring them usually requires specialized tools and carries a risk of damaging the device. This is a specialist area beyond routine collection.

Remote persistent sources include logs, backups, and cloud records. They live in systems the collector does not physically control. The acquisition mechanism is an authenticated export. The record must include the account, query, time range, and provider version because the export is derived from a service, not from a static file.

The diagram classifies persistent sources and their acquisition methods.

```mermaid
flowchart TD
 A["Non-volatile source"] --> B["Magnetic disk"]
 A["Non-volatile source"] --> C["Solid-state drive"]
 A["Non-volatile source"] --> D["Removable or optical media"]
 A["Non-volatile source"] --> E["Cloud or remote records"]
 B["Magnetic disk"] --> F["Bitstream image with write blocker"]
 C["Solid-state drive"] --> F["Bitstream image with write blocker"]
 D["Removable or optical media"] --> F["Bitstream image with write blocker"]
 E["Cloud or remote records"] --> G["Authenticated export with query record"]
 F["Bitstream image with write blocker"] --> H["Hash source and image"]
 G["Authenticated export with query record"] --> H["Hash source and image"]
```

The diagram shows that three local storage families share the same imaging path. Cloud records follow a different path because there is no device to attach to a write blocker. Both paths end at hash verification.

Write blockers are the key control for local storage. A hardware write blocker permits read commands but rejects writes. A software write blocker mounts a device read-only at the operating system level. Hardware acts below the operating system and is generally stronger. See [[Write-Blockers]].

Image formats matter for long-term use. A raw image contains the bytes with little metadata. A compressed or segmented format stores metadata and integrity values beside the data. The choice affects tool compatibility and verification. This vault covers the formats in the disk forensics module.

## 3. Forensic analysis: supported claims and limits

A bitstream image supports a claim about the bytes on the device at acquisition time. If the source hash and image hash match, the image is a faithful copy of the bytes read. It does not prove that every physical copy of data was read. Solid-state controllers may hold data in over-provisioned areas that no standard interface exposes. A collector states that limit rather than claiming the image contains everything.

Deleted data recovery is a common goal. On magnetic media, a deleted file may remain in unallocated space until overwritten. Finding it supports the statement that the bytes were present in unallocated space at acquisition time. It does not prove when the file was created, who deleted it, or whether the file was ever actually present as a named file. Timestamps found in metadata are subject to clock drift and manipulation. See the file system analysis module at `05-File-System-Analysis/` for timestamp semantics.

Alternative explanations must accompany artifact claims. A string in unallocated space may be a remnant of a deleted file, a fragment from an older version, a decoy placed deliberately, or random binary data that coincidentally matches. Correlation with other artifacts strengthens the claim but does not eliminate all alternatives.

Encryption is the largest limit. A full-disk encrypted volume appears as random bytes in an image. The image may be perfect and still unreadable. A hash of ciphertext supports integrity of the ciphertext only. Key material may exist in memory, which is why volatile capture can outrank imaging for encrypted systems. See the disk forensics module at `04-Disk-Forensics/`.

Cloud exports have their own limit. An export reflects the state of a service at query time under the permissions of the account used. It does not show records the provider deleted before the query or records outside the requested range. The query is part of the evidence's provenance and must be recorded.

## 4. Practical implementation: read-only imaging and hashing

The examples below are for a disposable lab device. Do not run them on a production disk. Validation label for commands: standard Linux utilities; output shown is illustrative.

List block devices to identify the target.

```bash
lsblk -o NAME,SIZE,MODEL,SERIAL,ROTA
```

Purpose: show device names, sizes, models, serial numbers, and rotational flags. `ROTA` marks magnetic disks with 1 and solid-state devices with 0. Privileges: none to list, root for detailed fields. Expected output is a table of devices. Interpretation: match the target by model and serial, not by device name alone. Limitation: device names can change after a reboot.

Image a device with `dd` while writing output to a separate directory.

```bash
sudo dd if=/dev/sdX of=/mnt/output/image.raw bs=4M status=progress conv=noerror,sync
```

Purpose: copy the device bit by bit. `if` names the input device and `of` names the output image. `bs=4M` sets the block size. `status=progress` prints progress. `conv=noerror,sync` continues past read errors and pads short reads. Expected output is progress lines and a final record count. Interpretation: a completed copy is a candidate image, not a verified image until hashed. Limitation: `dd` does not provide a write blocker. Attach a hardware write blocker or verify the mount is read-only first. A wrong `if` value can destroy data; verify the device twice.

Hash source and image.

```bash
sudo sha256sum /dev/sdX > /mnt/output/source_hash.txt
sha256sum /mnt/output/image.raw > /mnt/output/image_hash.txt
```

Purpose: produce digests for comparison. Hashing a device directly reads every block; this can take a long time. Expected output is written to two files. Interpretation: the digests should match. Limitation: if the device changed between imaging and hashing, the values will differ. Capture the source hash before or immediately after imaging according to local procedure.

A small Python comparison helper is shown below. Validation label: `NOT_TESTED`.

```python
#!/usr/bin/env python3
"""Compare a recorded source hash with a computed image hash."""
import hashlib
from pathlib import Path

BLOCK = 65536
RECORDED = Path("/mnt/output/source_hash.txt").read_text(encoding="utf-8").split()[0]
IMAGE = Path("/mnt/output/image.raw")


def digest(path: Path) -> str:
    """Return the SHA-256 digest of a file read in binary blocks."""
    hasher = hashlib.sha256()
    with path.open("rb") as handle:
        for block in iter(lambda: handle.read(BLOCK), b""):
            hasher.update(block)
    return hasher.hexdigest()


def main() -> None:
    """Print the verification result for the image."""
    actual = digest(IMAGE)
    status = "MATCH" if actual == RECORDED else "MISMATCH"
    print(f"recorded={RECORDED}")
    print(f"computed={actual}")
    print(f"status={status}")


if __name__ == "__main__":
    main()
```

Objective: verify an image without changing it. Dependencies: Python 3.11 standard library. Installation: none. Structure: `digest` reads in blocks and `main` compares with the recorded value. Execution: `python3 compare_image.py`. Expected output: three lines. Error handling: a malformed hash file raises an error. Evidence-integrity implications: the image is opened read-only. Limitations: the script assumes SHA-256 and a specific hash-file format. Record the algorithm and tool version in notes.

## 5. Advanced topics: scale, TRIM, and cross-source correlation

Large storage devices create time pressure. A multi-terabyte image can take hours, and hashing can take as long again. Teams use hardware imagers with built-in hashing, parallel processing, and verified workflows. The collector still records the device identifier, tool version, algorithm, and verification result for each image. Speed never removes the need for a verifiable record.

Solid-state behavior changes what "complete" means. TRIM can erase deleted data before imaging. Wear leveling can leave stale copies in physical pages not exposed by the logical interface. Encryption at the controller level can further limit access. A collector who needs deleted data from a solid-state drive should document the drive model, TRIM status if observable, and the fact that physical over-provisioned areas may be inaccessible. Do not claim completeness that the interface cannot provide.

Backup media and archives extend the time horizon. An old backup may contain a file deleted from the live system. Acquiring it requires locating the media, reading it with compatible hardware, and hashing the result. The chain of custody for an archive is often separate from the live case. Correlate by file hash and content rather than by path alone.

Cross-source correlation makes persistent evidence more powerful. A file hash from a disk image can be compared with a hash from a memory image. A log entry from a remote server can be compared with a file timestamp on disk. A cloud export can be compared with a local browser cache. Agreement supports a finding. Disagreement points to timezone errors, clock drift, or incomplete collection. See [[Evidence-Prioritization]] for how these sources were ordered.

Anti-forensics affects persistent evidence through wiping, encryption, and timestomping. A wiping tool may overwrite deleted data. A timestomp changes metadata timestamps. An encryption tool may render stored files unreadable. None of these are reliably detected from a single image. The collector records limitations and relies on correlation with logs and memory.

### Deleted data and slack space in practice

Deleted data is one of the main reasons to acquire persistent storage physically. When a file system deletes a file, it usually removes the directory reference and marks the data blocks as free. The bytes remain until new data overwrites them. An image that preserves those blocks allows an examiner to carve the file back. The carved file is derived evidence with its own hash and identifier.

Slack space is a smaller and often misunderstood source. A file system allocates space in fixed units. If a file is smaller than the unit, the unused portion of the last unit is slack space. It may contain remnants of an earlier file that occupied the same location. Slack space can hold fragments of documents, keys, or temporary data. Its content is often incomplete and must be interpreted carefully.

Recovery has limits. Partial overwriting can leave a fragment that is missing critical bytes. A carved file may open but contain corrupted data. File signatures help identify the type, but a signature match does not prove the content is intact. State the completeness of a carved artifact in the finding. The disk forensics module at `04-Disk-Forensics/` covers carving in depth.

Alternative explanations matter. A fragment in slack space may come from an older version of the file, from a different file that once used the block, or from deliberate placement. A string in unallocated space may be a remnant, a decoy, or coincidental binary data. Correlation with metadata and other artifacts is needed before drawing a conclusion.

### Choosing a storage acquisition method

The method follows the question. If the investigation needs visible files only and time is short, a logical acquisition may be enough. If deleted data, slack space, or hidden structures matter, a bitstream image is required. If the device is encrypted and unlocked, memory capture may be more valuable than storage imaging because the key lives in memory. See [[Logical-Acquisition]] and [[Live-vs-Dead-Acquisition]].

Device type also matters. A magnetic hard drive usually preserves deleted data until overwritten. A solid-state drive with TRIM may not. A mobile device may require a device-specific protocol and may refuse a raw read when locked. A cloud account has no device to attach to a write blocker. The collector matches the method to the source rather than forcing every source into a disk-imaging workflow.

Cost is a practical factor. A multi-terabyte image takes hours to acquire and hash. The collection plan must account for that time, especially when volatile sources are also waiting. Prioritization, covered in [[Evidence-Prioritization]], orders the work. A plan that images a large archive before capturing memory is usually wrong.

### Documenting media condition

The physical condition of a storage device is part of the acquisition record. Visible damage, unusual noises, heat, or a failing controller can affect the read result. Read errors during imaging are recorded with their count and affected ranges. A collector who reports a clean image while the tool logged hundreds of errors has produced a misleading record.

Environmental conditions also matter. Media stored in heat, humidity, or dust may degrade. A device recovered from water needs specialist handling before any read attempt. These are physical preservation concerns that a hash cannot address. Record the observed condition and any handling limitation.

Documentation should state the device model, serial, capacity, interface, rotational type, and the observed condition. It should state the imaging tool and version, the write blocker used, the hash algorithm and value, and the verification result. That set of fields lets another examiner reproduce the acquisition. See [[Evidence-Collection-Documentation]] for the full record.

### File systems and persistent structures

Persistent storage is organized by a file system. The file system defines how files are named, where metadata is stored, and what happens to data when a file is deleted. Common families include NTFS, ext4, APFS, and FAT. Each family stores timestamps and allocation records differently. An examiner who does not know the family may misread an artifact. The file system analysis module at `05-File-System-Analysis/` covers these structures in depth.

Metadata is persistent but not immutable. A change to a file's timestamp can be intentional or accidental. Clock drift on the system can shift times. A backup restore can bring back an older version with older metadata. A finding that treats a timestamp as a fact about a person's action is unsupported. State the observed value and the possible explanations.

Reserved and hidden areas also persist. A master boot record or GUID partition table describes the disk layout. A journal may hold recent file system changes. Unallocated space may hold deleted records. A logical copy usually omits some of these. A bitstream image preserves them. See [[Bitstream-Acquisition]].

### Cloud persistence and exports

Cloud records are persistent in a different sense. They survive power-off on the client because they live in provider systems. Their lifetime is governed by retention policy and account status. An object may be versioned, so an older copy remains after a newer one is written. A log may be exported only through an authenticated query.

The collector records the provider, account, region, time range, and query. The export file is hashed. That hash supports integrity of the export, not of the provider's database. A reviewer cannot rehash the database. Provenance therefore rests on the query record and the account used. See [[Cloud-Evidence-Collection]].

Cloud and local sources often disagree. A file may exist in a synced folder on disk but not in the cloud version, or the reverse. A timestamp may reflect upload time rather than creation time. Record the disagreement and treat it as a lead. Do not silently choose one source as correct.

## Summary

Non-volatile evidence persists without power and is acquired through write-blocked bitstream imaging or authenticated exports. It supports claims about bytes at acquisition time, not about actor, intent, or completeness beyond what the interface exposes. TRIM, wear leveling, encryption, and remote retention are important limits. The workflow connects to [[Physical-Acquisition]], [[Bitstream-Acquisition]], and [[Forensic-Disk-Imaging]].

## References

- [Guidelines for Evidence Collection and Archiving (RFC 3227)](https://www.rfc-editor.org/rfc/rfc3227) — D. Brezinski and T. Killalea, IETF. February 2002. Accessed 2026-11-27.
- [ISO/IEC 27037:2012: Guidelines for identification, collection, acquisition and preservation of digital evidence](https://www.iso.org/standard/44381.html) — ISO/IEC. 2012. Accessed 2026-11-27.
- [NIST SP 800-86: Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Historical guidance. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
