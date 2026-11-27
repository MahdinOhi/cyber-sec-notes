---
title: Introduction to Evidence Collection
aliases:
  - Digital Evidence Collection
  - Evidence Acquisition Overview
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

# Introduction to Evidence Collection

> [!info]+ Key idea
>
> Evidence collection is the disciplined act of locating, preserving, and acquiring digital evidence while recording every step. It turns a running system or a stored device into a set of verified files that an examiner can study without touching the original.

> [!warning]+ Evidence integrity rule
>
> Never modify original evidence. Acquire a verified copy, hash the original and the copy, and analyze only working copies. A matching hash supports integrity. It does not prove authenticity or correct collection by itself.

## 1. Fundamentals: what collection means and why it exists

Evidence collection is the phase of an investigation where a practitioner finds potential evidence and captures it in a form that can be examined later. It sits between identification and analysis in the investigation lifecycle. The output of collection is not a conclusion. The output is a set of acquired items, each with an identifier, a hash, a tool record, and a custody entry.

The need for a distinct collection phase comes from a simple problem. Digital evidence is easy to change. Opening a file can update an access time. Running a program can write temporary data. Pulling a power cable can destroy memory contents. A careless first action can alter the very facts the investigation needs. Collection exists to control those first actions.

A useful mental model is to treat evidence as a chain of containers. The original item is the source. A forensic image is a bit-for-bit copy of that source. A working copy is a duplicate of the image used for examination. Derived evidence, such as a carved file or a decoded log, comes from the working copy. Analytical output, such as a timeline or a report, comes last. Each container is a different object with a different purpose. Confusing them is one of the most common errors in the field. See [[Original-vs-Forensic-Image-vs-Working-Copy]] for a detailed treatment.

Collection has four goals. First, find all relevant sources. Second, capture them with minimal change. Third, verify that the capture is complete and unchanged. Fourth, document who did what, when, where, and with which tool. These goals match the guidance in ISO/IEC 27037:2012, which groups the handling of digital evidence into identification, collection, acquisition, and preservation.

Beginners often ask why a copy is not enough. Consider a disk that holds a deleted file. An operating system sees free space where the file used to be. A forensic image preserves the raw bytes in that free space. A normal file copy would skip it. That is why collection uses imaging tools rather than file managers. The same logic applies to memory, where a process list captured by a trusted tool is only one view of a system that may be lying through a rootkit.

The collection phase also sets the boundaries of the later analysis. If a collector does not capture a server's memory, no later analyst can examine that memory. If a collector forgets a network device, its logs are gone after reboot. Collection decisions therefore limit what the investigation can ever know. That is why prioritization, covered in [[Evidence-Prioritization]], matters as much as technique.

## 2. Technical internals: the layers a collector works with

A computer stores state in several layers, and each layer needs a different collection method. At the top are applications and their files. Below them are the operating system's logical structures, such as file systems and journals. Below those are raw storage sectors. Separate from storage is volatile state: central processing unit registers, caches, process tables, network stacks, and random access memory. Network traffic forms another layer that exists only in transit or in captured files.

RFC 3227, "Guidelines for Evidence Collection and Archiving," published in February 2002, describes the order of volatility. It tells the collector to proceed from volatile to less volatile data. Its example order begins with registers and cache, then routing tables, address resolution protocol caches, process tables, kernel statistics, and memory, followed by temporary file systems, disk, remote logging data, physical configuration, and archival media. This list is a principle rather than a rigid script. Modern systems add cloud records, mobile devices, and virtual machines that do not fit neatly into the 2002 list. See [[Order-of-Volatility]] for the modern treatment and its limits.

The technical boundary between live and dead acquisition follows from these layers. A live acquisition happens while the system is running. It can capture memory, active connections, and process state. A dead acquisition happens after the system is powered off, usually by imaging storage with a write blocker. A write blocker is hardware or software that permits read commands but blocks write commands to the evidence device. It prevents the operating system from changing the device during imaging. See [[Write-Blockers]] and [[Live-vs-Dead-Acquisition]].

Within storage acquisition, three modes appear repeatedly. Physical acquisition copies every accessible sector of a device. Logical acquisition copies files and logical structures as the operating system presents them. Bitstream acquisition is a physical copy at the bit level, preserving slack space, unallocated space, and deleted data. These modes are not synonyms. A logical copy of a phone may capture messages but not the raw partition that holds deleted records. See [[Physical-Acquisition]], [[Logical-Acquisition]], and [[Bitstream-Acquisition]].

Verification closes the loop. A collector computes a cryptographic hash of the source and of the image. SHA-256 is common. If the values match, the image is a faithful copy of the bytes read. If they differ, the collector records a failure and investigates. Verification does not measure completeness in a semantic sense. An image of the wrong disk can hash perfectly. Completeness comes from scope documentation and device identifiers. See [[Forensic-Acquisition-Verification]].

The diagram below shows the collection flow and where verification sits.

```mermaid
flowchart TD
 A["Identify potential sources"] --> B["Prioritize by volatility and relevance"]
 B["Prioritize by volatility and relevance"] --> C["Preserve the scene and record context"]
 C["Preserve the scene and record context"] --> D["Acquire volatile data"]
 D["Acquire volatile data"] --> E["Acquire storage with write protection"]
 E["Acquire storage with write protection"] --> F["Compute source and image hashes"]
 F["Compute source and image hashes"] --> G{"Hashes match"}
 G{"Hashes match"} -->|No|H["Record failure and reacquire"]
 G{"Hashes match"} -->|Yes|I["Store verified image"]
 I["Store verified image"] --> J["Create working copy for analysis"]
```

The decision point at `Hashes match` is the key control. A failed match is not a small inconvenience. It is a signal that the collection may be unreliable. The branch back to reacquisition is deliberate. Analysts must never proceed on an unverified image.

## 3. Forensic analysis: what collection can and cannot support

A collector produces evidence; an analyst interprets it. Keeping those roles clear prevents a common error: treating a collection artifact as a conclusion. A timestamp in an image is an observed value. Saying a person acted at that time is an interpretation that requires timezone handling, clock drift checks, and corroboration. The style guide and the learning plan both require observation, interpretation, and assumption to stay separate.

What can collection support? It can show that a device was imaged at a stated time with a stated tool and that the image matched the source hash. It can show that a process list was captured before the system was powered off. It can show that a network capture began at a given time and covered a given interface. These are claims about the collection process.

What can collection not support? It cannot prove that the imaged device was the device used in an incident unless linkage evidence exists, such as a serial number recorded at the scene. It cannot prove that a file's modification time reflects a person's action. It cannot prove that a image is complete when relevant data lived on a remote server that was never collected. It cannot recover data that the device never stored or that was overwritten beyond recovery.

Alternative explanations must accompany strong claims. A hash mismatch may mean evidence changed, but it may also mean the wrong file was hashed or a text conversion occurred. A process list may omit a hidden process if a kernel-level rootkit altered the system call output. A disk image may contain no deleted file because the drive was a solid-state device with TRIM enabled. Each of these alternatives should be stated when the corresponding finding is made.

Contamination is another analysis concern. Collection tools write to the system they examine unless they are run from trusted media or configured for read-only operation. RFC 3227 warns against trusting programs on the system and advises running collection tools from protected media. It also warns that disconnecting a system from the network can trigger a deadman switch that destroys evidence. These are not theoretical cautions. They shape the order of operations in every live response.

The relationship between collection and analysis is also a timing relationship. RFC 3227 says that when faced with a choice between collection and analysis, collection comes first. This is why an examiner does not browse files on a live system to "see what is there" before imaging. Browsing changes access times and may create temporary artifacts. Capture first, analyze on a copy later.

## 4. Practical implementation: read-only workflows and small examples

Practical collection work follows read-only input workflows. The evidence device is opened for reading. Derived output is written to a separate directory or a separate disk. Commands should be simple enough that another person can repeat them from notes.

Hash a synthetic evidence file on Linux. This command is standard coreutils syntax. Output shown in notes should be labelled illustrative.

```bash
sha256sum /mnt/evidence/item_01.bin > /mnt/output/collection_hashes.txt
```

The `sha256sum` program computes a 256-bit digest. The `>` redirect writes the result to the output directory. No privileges are required if the evidence mount is readable. Expected output on screen is empty; the file holds one line with the digest and path. Limitation: the command does not prove the mount is read-only. Check the mount options before relying on it.

On Windows, PowerShell provides a comparable command.

```powershell
Get-FileHash -Algorithm SHA256 -Path E:\Evidence\item_01.bin |
  Select-Object -ExpandProperty Hash
```

`Get-FileHash` reads the file and prints the hash. `-Algorithm SHA256` selects the algorithm. Expected output is a 64-character hexadecimal string. Limitation: the command reads a file, not a whole disk. Disk imaging on Windows uses dedicated tools such as FTK Imager.

A small Python pattern for hashing large files in blocks appears below. Validation label: `NOT_TESTED`.

```python
#!/usr/bin/env python3
"""Hash a file in fixed blocks using the Python standard library."""
import hashlib
from pathlib import Path

BLOCK_SIZE = 65536


def sha256_file(path: Path) -> str:
    """Return the SHA-256 digest of a file read in binary blocks."""
    hasher = hashlib.sha256()
    with path.open("rb") as handle:
        for block in iter(lambda: handle.read(BLOCK_SIZE), b""):
            hasher.update(block)
    return hasher.hexdigest()


if __name__ == "__main__":
    target = Path("/mnt/evidence/item_01.bin")
    print(sha256_file(target))
```

Objective: compute a digest without loading the whole file into memory. Dependencies: Python 3.11 standard library. Installation: none. Structure: the helper opens the file in binary read mode and feeds blocks to a hash object. Execution: `python3 sha256_file.py`. Expected output is one 64-character string. Error handling: an unreadable file raises a permission error. Evidence-integrity implications: the script never writes to the evidence path. Limitations: no tool version is recorded by the script, so the collector must record it in notes.

Collection documentation ties the commands to a case. At minimum record: evidence identifier, source, collector, date, time, timezone, acquisition method, tool name and version, hash algorithm and value, verification status, storage location, transfer history, and examination history. This field set is repeated across the chain-of-custody notes such as [[Evidence-Collection-Records]] and [[Chain-of-Custody-Documentation]].

## 5. Advanced topics: scale, encryption, cloud, and anti-forensics

Large environments change collection practice. An incident may affect hundreds of endpoints. Manual imaging does not scale. Teams use remote collection agents that capture triage data, memory, and selected files over a controlled channel. The collector must still record scope, tool version, and verification for each endpoint. Remote work introduces a new risk: the collection channel itself can be attacked or misconfigured. See [[Remote-Evidence-Collection]].

Encryption changes what a hash means. A hash of an encrypted volume describes ciphertext. It supports integrity of the ciphertext but says nothing about the plaintext until the volume is unlocked. A collector may capture an encrypted image that no analyst can read without a key. Modern guidance, such as NIST SP 800-101 Rev. 1 for mobile devices, emphasizes the limits created by encryption and lock state. Key material in memory may be the only route to the data, which raises the priority of live acquisition.

Cloud evidence is not a disk. It lives in provider systems under an organization's account and is subject to retention policies, legal processes, and shared responsibility. A collector exports records through provider tools or application programming interfaces. The hash of an export file supports integrity of that export, not of the provider's original database. Provenance and API query details become part of the record. See [[Cloud-Evidence-Collection]].

Anti-forensics is the deliberate attempt to frustrate collection. It includes log clearing, timestomping (changing file timestamps), file wiping, and disabling collection tools. A collector who assumes normal behavior may miss these signs. RFC 3227 notes that modern rootkits can defeat trusted tools through loadable kernel modules. A careful collector compares multiple sources and records disagreement rather than trusting one view.

Virtualization adds another layer. A virtual machine is a set of files on a host. Its memory may be a host file. Snapshots change the state of the disk image. Acquiring a running virtual machine may involve a hypervisor-level snapshot that captures memory and disk together. The collector must document the hypervisor version and the snapshot method. Failure to do so can produce an image that mixes states.

Automation is useful but dangerous when unverified. Scripts speed up collection and reduce typing errors. They also hide steps from the operator. A script that silently skips a device or overwrites a log is worse than a slow manual process. Every automated collector should print what it did, record tool versions, and fail loudly on error. That principle applies to the small Python examples in this note and to enterprise tooling.

### Where collection fits in the wider investigation

Collection does not exist by itself. It is one phase in a lifecycle that begins with preparation and ends with reporting and review. Preparation happens before any incident. It includes writing procedures, acquiring tools, testing them, training staff, and defining the legal and policy boundaries within which collection may occur. RFC 3227 recommends preparing tool sets in advance for each operating system that an organization manages. A team that builds a toolkit during an incident wastes time and increases the chance of error.

When an incident is declared, identification and prioritization turn the prepared capability into a work plan. Collection then executes that plan. Examination and analysis follow on working copies. Reporting communicates what the evidence supports. Review checks whether the methods were sound and whether the conclusions are justified. Each phase hands a product to the next. Collection hands over verified images, hashes, and records. If that handover is weak, every later phase inherits the weakness.

The handoff to analysis has a specific structure. The analyst receives an image identifier, a hash value, a tool record, and a scope statement. The analyst then creates a working copy and records its identifier and hash. The original image is not modified. This separation is described in [[Original-vs-Forensic-Image-vs-Working-Copy]] and is a practical rule, not a formality. It allows a reviewer years later to repeat the analysis on the same bytes.

Preparation also defines roles. A collector performs acquisition. An examiner performs analysis. A reviewer checks the work. Separating roles reduces the chance that one person's assumptions carry unquestioned from collection to conclusion. Small teams may combine roles, but the record should still show which function was performed at each step.

### Four common misconceptions about collection

The first misconception is that imaging is analysis. Imaging copies bytes. Analysis interprets them. An image that hashes correctly may still contain no relevant artifact. A collector who begins interpreting at the scene risks changing the system and recording a conclusion before the evidence is preserved. RFC 3227 states the rule directly: collect first, analyze later.

The second misconception is that a matching hash proves authenticity. It does not. It proves byte equality under one algorithm at two moments. An attacker can compute a hash for a file they created. A collector can hash the wrong device perfectly. Authenticity requires linkage to a source and a documented process. This limit is repeated throughout the vault because it is frequently overread.

The third misconception is that powering off a system preserves it. Power-off destroys memory, connections, and any key held in volatile state. It can also trigger shutdown scripts that delete files. RFC 3227 warns against shutting down before collection is complete. The correct sequence depends on the system, but shutdown is never a neutral first step.

The fourth misconception is that one tool fits every source. A disk, a phone, a cloud account, and a running server need different methods. A tool chosen for convenience can miss deleted data, ignore cloud records, or alter a live system. Tool selection follows the source and the question, not the other way around. See [[Evidence-Prioritization]] for the decision framework.

A related misconception is that more collection is always better. Collecting beyond scope can expose private data and create legal problems. RFC 3227 says to err on the side of collecting more when in doubt, but it also says not to intrude on privacy without strong justification. Both sentences matter. The resolution is a written scope that says what is in scope and why.

## Summary

Evidence collection turns sources into verified files. It starts with identification and prioritization, follows the order of volatility, and uses acquisition methods matched to each layer. Write protection, hashing, and documentation are the controls that make the result defensible. The collector records what was done and avoids conclusions that the evidence cannot support. Later modules build on this foundation with disk, file system, memory, network, log, and mobile analysis.

## References

- [Guidelines for Evidence Collection and Archiving (RFC 3227)](https://www.rfc-editor.org/rfc/rfc3227) — D. Brezinski and T. Killalea, IETF. February 2002. Accessed 2026-11-27.
- [ISO/IEC 27037:2012: Guidelines for identification, collection, acquisition and preservation of digital evidence](https://www.iso.org/standard/44381.html) — ISO/IEC. 2012. Accessed 2026-11-27.
- [NIST SP 800-86: Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Historical guidance. Accessed 2026-11-27.
- [NIST SP 800-101 Rev. 1: Guidelines on Mobile Device Forensics](https://csrc.nist.gov/pubs/sp/800/101/r1/final) — NIST. May 2014. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
