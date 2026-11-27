---
title: Evidence Preservation
aliases:
  - Digital Evidence Preservation
  - Preserving Digital Evidence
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

# Evidence Preservation

> [!info]+ Key idea
>
> Evidence preservation means protecting a source from change from the moment it is identified until it is acquired and verified. It combines isolation, write protection, hashing, sealing, and documentation so that later examination works on copies rather than the original.

> [!warning]+ Core rule
>
> Never modify original evidence. If a preservation action would write to the source, it is the wrong action. Use a write blocker, capture volatile data with trusted tools, and analyze verified working copies only.

## 1. Fundamentals: what preservation means

Preservation is the set of actions that keep evidence in the state in which it was found. It starts before acquisition and continues after acquisition through storage and examination. The word covers both physical items and digital data. A sealed evidence bag preserves a phone. A write-blocked image preserves a disk.

Preservation is not the same as acquisition. Acquisition creates a copy. Preservation prevents change to both the source and the copy. A collector who images a disk but leaves it writable has acquired data without preserving the source. A collector who hashes an image but stores it on an unmonitored shared drive has preserved bytes poorly.

The need for preservation follows from the fragility of digital data. Opening a file can change its access time. Booting an operating system can write logs and temporary files. Connecting a device can mount it and update metadata. These changes may be small, but they alter the evidence and can be challenged later.

ISO/IEC 27037:2012 groups identification, collection, acquisition, and preservation together as activities in the handling of digital evidence. The grouping shows that preservation is not a single step at the end. It is a property of the whole process.

The fundamentals module note [[Digital-Evidence-Preservation]] introduces the idea from the evidence-quality side. This note focuses on the operational controls used during collection. The related note [[Evidence-Preservation-Strategy]] covers planning across a whole case.

Preservation also protects the record. A hash manifest, a transfer log, and a storage entry are derived records that must be preserved along with the evidence. If the record changes without an entry, continuity is lost. That is why the output directory is kept separate from the evidence directory and why logs are hashed.

## 2. Technical internals: the control set

Preservation uses several controls, each addressing a different route of change.

Write blocking is the strongest control for storage. A hardware write blocker sits between the evidence device and the collection machine and permits read commands while rejecting write commands. A software write blocker uses operating system mechanisms to mount a device read-only. Hardware is generally stronger because it operates below the operating system. See [[Hardware-Write-Blockers]] and [[Software-Write-Blockers]].

Isolation limits external change. A device removed from a network cannot receive remote commands that wipe data. However, RFC 3227 warns that disconnecting a system can trigger a deadman switch that destroys evidence. Isolation must follow the order of volatility. Memory and connection state are captured before network isolation when the risk assessment allows it.

Hashing records state. A cryptographic hash of the source and of the image gives a comparison point. SHA-256 is common. A match supports integrity. A mismatch triggers investigation. The hash is not proof of authenticity and is not a substitute for a write blocker. See [[Cryptographic-Hashing]] and [[Hash-Verification]].

Sealing controls physical access. A tamper-evident seal on a device or media bag shows whether access occurred. The seal has a unique number recorded in the custody log. In a lab a directory permission can play a similar role, but it is weaker than a physical seal. See [[Evidence-Sealing]].

Access control records who can reach the evidence. Storage locations are restricted, and every access is logged. [[Evidence-Access-Control]] and [[Evidence-Storage]] describe these controls.

Environment control matters for physical media. Magnetic and optical media degrade with heat, humidity, and dust. A preserved drive stored in a hot car is not well preserved even if its hash once matched. This is a physical preservation concern that digital-only thinking misses.

The diagram shows how controls surround the source.

```mermaid
flowchart TD
 A["Evidence source"] --> B["Write blocker"]
 B["Write blocker"] --> C["Hash of source"]
 C["Hash of source"] --> D["Forensic image"]
 D["Forensic image"] --> E["Hash of image"]
 E["Hash of image"] --> F{"Values match"}
 F{"Values match"} -->|No|G["Record failure and reacquire"]
 F{"Values match"} -->|Yes|H["Seal and store image"]
 H["Seal and store image"] --> I["Working copy for analysis"]
 A["Evidence source"] --> J["Physical seal and access log"]
```

The diagram separates the source path from the derived path. The physical seal and access log apply to the source. The hash comparison and sealed storage apply to the image. Working copies come last. Mixing these paths is a common beginner error.

## 3. Forensic analysis: supported conclusions and alternatives

Preservation records support claims about process. A write blocker log can show that a device was mounted read-only. A hash pair can show that an image matched the source bytes at acquisition. A seal number can show that a container was intact when received. These are useful and defensible claims.

They do not prove that the source held relevant data. They do not prove that the hash was computed on the correct device. They do not prove that no one accessed the device before the first seal. Those questions need linkage evidence, scene records, and custody history.

A matching hash is often overread. It shows that two byte sequences are equal under one algorithm at two moments. It cannot show who created the bytes, when they were created, or whether they are authentic. This limit belongs in every finding that relies on a hash. The style guide states it directly: a matching hash supports integrity but does not establish authenticity or prove correct collection.

Alternative explanations accompany a failed hash. The image may be incomplete, the source may have changed after the first hash, a text conversion may have altered bytes, or the wrong file may have been hashed. A failure is a prompt to investigate, not a verdict.

Contamination deserves special attention. A collection tool that writes to the source can introduce artifacts that look like evidence. RFC 3227 warns against running programs from the system under examination and against tools that change access times on all files. It recommends prepared tool sets on read-only media. A collector who ignores this can create the very artifacts they later report.

Chain of custody and preservation are related but distinct. Custody records who held an item. Preservation describes how the item was protected. A perfect custody log does not repair a writable mount. A perfect write blocker does not repair a missing transfer entry. Both are needed. See [[Purpose-of-Chain-of-Custody]].

## 4. Practical implementation: read-only verification

A simple check on Linux confirms that a mount is read-only before hashing.

```bash
mount | grep ' /mnt/evidence '
```

Purpose: inspect mount options for the evidence path. Expected output is one line containing `ro` if the mount is read-only. Interpretation: the absence of `ro` does not prove writes occur, but it removes a strong control. Limitation: this checks a mount, not a hardware write blocker. Privileges: none for reading mount output.

Hash the source and the image, then compare.

```bash
sha256sum /mnt/evidence/source.bin > /mnt/output/source_hash.txt
sha256sum /mnt/output/forensic_image.bin > /mnt/output/image_hash.txt
diff <(cut -d' ' -f1 /mnt/output/source_hash.txt) \
     <(cut -d' ' -f1 /mnt/output/image_hash.txt)
```

The `diff` command compares the digest fields. Expected output is empty when the digests match. A difference prints the two values. Limitation: the commands assume both files are readable and that the output directory is separate from the evidence mount.

A Python check for large files is shown below. Validation label: `NOT_TESTED`.

```python
#!/usr/bin/env python3
"""Compare SHA-256 digests of two read-only inputs."""
import hashlib
from pathlib import Path

BLOCK = 65536


def digest(path: Path) -> str:
    """Return the SHA-256 digest of a file read in binary blocks."""
    hasher = hashlib.sha256()
    with path.open("rb") as handle:
        for block in iter(lambda: handle.read(BLOCK), b""):
            hasher.update(block)
    return hasher.hexdigest()


def main() -> None:
    """Verify that a forensic image matches its source."""
    source = Path("/mnt/evidence/source.bin")
    image = Path("/mnt/output/forensic_image.bin")
    source_hash = digest(source)
    image_hash = digest(image)
    status = "MATCH" if source_hash == image_hash else "MISMATCH"
    print(f"source={source_hash}")
    print(f"image={image_hash}")
    print(f"status={status}")


if __name__ == "__main__":
    main()
```

Objective: verify an image without modifying either input. Dependencies: Python 3.11 standard library. Installation: none. Structure: `digest` reads in fixed blocks; `main` compares two digests. Execution: `python3 verify_image.py`. Expected output: two hash lines and a status line. Error handling: missing files raise an error. Evidence-integrity implications: both inputs are opened in read mode. Limitations: no algorithm field in the output, no tool version recorded, and no detection of a wrong source. The collector records those in notes.

Documentation for preservation should include the identifier, source, collector, date, time, timezone, acquisition method, tool name and version, hash algorithm and value, verification status, storage location, and any seal number. See [[Evidence-Collection-Documentation]] for the full record.

## 5. Advanced topics: encryption, remote systems, and long-term storage

Encryption creates a preservation paradox. A locked device is easy to preserve because little changes, but its contents may be unreadable. An unlocked device may hold keys in memory, but preserving it requires capturing memory before power-off and then imaging storage. The collector must decide which state offers more value. NIST SP 800-101 Rev. 1, May 2014, discusses mobile device limits, though it predates modern hardware. State that limit when citing it.

Remote systems cannot be sealed physically. Preservation relies on access control, snapshots, and provider logs. A virtual machine snapshot may capture disk and memory together, but the snapshot itself becomes a new artifact that changes the hypervisor state. The collector records the hypervisor version and the snapshot settings. Cloud exports rely on provider application programming interfaces; the export query and account become part of provenance.

Long-term storage brings a different threat: media decay and format obsolescence. A preserved image stored on a format that cannot be read in ten years is not preserved in a useful sense. Good practice uses common media, checks stored hashes periodically, and migrates to new media with a logged hash verification. RFC 3227 recommends commonly used media for archiving rather than obscure formats.

Anti-forensics can defeat preservation controls. A malicious process may detect read-only mounting or a write blocker and trigger destructive behavior. RFC 3227 warns about deadman switches when isolating a system. A collector who suspects such behavior documents the risk and chooses the sequence accordingly. There is no universal answer; the decision depends on the incident and is recorded as a judgment.

Automation helps preserve consistency. A scripted collection records tool versions, hashes, and timestamps automatically. But automation must preserve the audit trail rather than hide it. A script that overwrites a previous log on a second run destroys evidence. Append-only output and unique run identifiers are safer designs. This principle applies to the small examples in this note and to enterprise tools.

### Preservation across the evidence lifecycle

Preservation begins before collection and continues after reporting. During preparation, the organization defines how evidence will be stored, who may access it, and how long it will be retained. Those decisions are policy, not improvised responses. A preserved image that no one is authorized to open is not useful. A preserved image that anyone can change is not reliable.

During acquisition, preservation is enforced by write blockers, trusted tools, separate output media, and hashing. During examination, it is enforced by working copies. An analyst never opens the verified image for routine analysis. The image remains the reference. During storage, it is enforced by access control, environmental control, and periodic integrity checks. A stored hash is rechecked at intervals to detect media decay or unauthorized change.

During transfer, preservation is enforced by custody records and sealing. During reporting, it is enforced by keeping the report as a derived record that can be traced to specific artifacts. At the end of the case, retention policy decides whether evidence is kept or disposed of. Disposal is a formal action with its own record. See [[Evidence-Return-and-Disposal]].

This lifecycle view prevents a common mistake: treating preservation as something that ends when the image is made. A perfect image stored in a writable shared folder for two years is poorly preserved. Preservation is a continuous property.

### Sealing and storage in practice

A physical seal is a numbered, tamper-evident marker applied to a container or port. The number is recorded in the custody log at the moment of sealing. A reviewer can later compare the seal number and its condition with the record. A broken or missing seal is an observed fact that requires explanation. It does not by itself prove tampering, because seals can fail or be removed through error.

In a laboratory, a read-only directory and a hash play a similar role. They are weaker than a physical seal because a user with sufficient privilege can change permissions. That is why high-value evidence uses both access control and audit logging. See [[Evidence-Access-Control]] for the control set.

Storage media should be common rather than obscure. RFC 3227 recommends commonly used media for archiving. An unusual format may become unreadable when the hardware that supports it disappears. Periodic rehashing detects bit rot. Migration to new media must itself be recorded with new hashes and a custody entry.

Location records matter. A storage entry should state the room, cabinet, shelf, or logical path where an item sits. "Somewhere in the lab" is not a storage record. The same applies to digital evidence stored on a server. The exact path, volume, and access group should be recorded.

### Handling failures and documenting them

Preservation controls can fail. A write blocker may be misconfigured. A hash may mismatch. A seal may be damaged. A storage drive may develop bad sectors. The correct response is to record the failure precisely and continue only under a documented decision.

A failure record states what was observed, when, by whom, and what was done next. It does not hide the failure or replace a value with a convenient one. If an image must be reacquired, the second acquisition gets its own identifier and hash. The first failed attempt remains in the record. A reviewer who sees two attempts can judge which one is reliable and why.

RFC 3227 asks collectors to be prepared to testify years later about every action. A failure that is documented at the time is defensible. A failure that is discovered later from a discrepancy is much harder to explain. This is why notes are written during the work, not reconstructed afterward.

Alternative explanations accompany failures. A hash mismatch may mean the source changed, the image is incomplete, or the wrong source was hashed. A damaged seal may mean tampering, handling error, or seal failure. State the alternatives and then state which one the available evidence supports. Do not present a preferred explanation as proven when the record does not establish it.

### Preserving derived records

Derived records need preservation too. A hash manifest, a transfer log, a priority worksheet, and a findings file are all evidence about the process. If they are stored in the same writable folder as the data they describe, a single change can alter both. Store them in a separate output directory and hash them at creation. Record the hash in the case notes.

An append-only design is stronger than an editable file. A log that only allows new entries prevents silent rewriting of history. A simple implementation writes each entry as a new line with a sequence number and a hash of the previous line. A change to an older line breaks the chain. Production evidence management systems use more elaborate versions of this idea. See [[Evidence-Management-Systems]].

A reviewer should be able to trace a finding back through derived records to an artifact and then to an image. That chain depends on identifiers in every record. A manifest that lists only file names cannot support the chain. A manifest that lists full references can.

### Practical note-taking discipline

Notes are a preservation control. RFC 3227 recommends detailed notes with dates and times, signed and dated where possible, and warns that a collector may have to testify years later. Write notes during the work rather than reconstructing them afterward. Memory fades and hindsight changes the story.

Use short, factual sentences. Record what was observed, what command was run, what output appeared, and what was done next. Separate observations from interpretations in the notes just as in the final report. A line such as "hash mismatch observed" is a fact. A line such as "someone tampered with the file" is a conclusion that the observation does not support.

Keep notes off evidence media. RFC 3227 says transcript output should not be written to media that is part of the evidence. A collection transcript written to the evidence disk contaminates the item it describes. Write to a separate output directory or a dedicated recording device.

Time discipline applies to notes as well as to data. State whether each time is UTC or local and note the clock difference. A note with "10:15" alone cannot be aligned with another system's log. A note with "10:15 UTC+00:00, system clock ahead by 3 minutes" can be evaluated.

## Summary

Preservation protects sources from change through write blocking, isolation, hashing, sealing, access control, and documentation. It precedes acquisition and continues through storage and examination. A matching hash supports integrity but does not prove authenticity. The workflow continues with [[Evidence-Contamination]], [[Forensic-Acquisition-Verification]], and the acquisition method notes.

## References

- [Guidelines for Evidence Collection and Archiving (RFC 3227)](https://www.rfc-editor.org/rfc/rfc3227) — D. Brezinski and T. Killalea, IETF. February 2002. Accessed 2026-11-27.
- [ISO/IEC 27037:2012: Guidelines for identification, collection, acquisition and preservation of digital evidence](https://www.iso.org/standard/44381.html) — ISO/IEC. 2012. Accessed 2026-11-27.
- [NIST SP 800-86: Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Historical guidance. Accessed 2026-11-27.
- [NIST SP 800-101 Rev. 1: Guidelines on Mobile Device Forensics](https://csrc.nist.gov/pubs/sp/800/101/r1/final) — NIST. May 2014. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
