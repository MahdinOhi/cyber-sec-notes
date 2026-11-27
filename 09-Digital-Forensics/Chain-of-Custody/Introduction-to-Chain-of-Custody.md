---
title: Introduction to Chain of Custody
aliases:
  - CoC Introduction
  - Custody Basics
tags:
  - digital-forensics
  - chain-of-custody
  - evidence-integrity
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Introduction to Chain of Custody

> [!info]+ Key idea
>
> Chain of custody is the documented, chronological record of who controlled an item of evidence, when, where, and why, from first identification to final disposition. It lets a reviewer trace every hand of the evidence and see whether the item changed along the way.

## 1. Fundamentals: what chain of custody means

Chain of custody (CoC) is a written and time-ordered history of possession and handling of an item of evidence. The word "chain" means a series of linked records. Each link connects one custodian (a person or system responsible for an item) to the next. The word "custody" means responsibility for control and safekeeping. A complete chain starts when an examiner first identifies an item and ends when the item is returned, archived, or destroyed.

The chain exists to answer three questions. First, what is the item? Second, who had it at each moment? Third, did the item change between moments? A reviewer who can answer these questions can decide whether to trust the item as evidence. A reviewer who cannot answer them may reject the item or give it less weight.

Digital evidence makes these questions harder than physical evidence. A physical object has a unique location and can be locked in a box. A digital file is a sequence of bits (binary digits, the zeros and ones that computers store). Bits can be copied exactly, moved across networks, and changed without visible marks. A person cannot see a copied hard drive by looking at it. For this reason, custody of digital evidence depends on records and numbers, not only on physical possession.

The basic idea is simple. An examiner gives each item a unique identifier (a short code that names one item and no other). The examiner records the item's source, condition, and hash value (a fixed-length number computed from the item's contents). Every later action is written down: who accessed the item, when, with which tool, and what changed. When the item moves from one person to another, both people sign a transfer record (a document that records a change of custodian). The collection of these records is the chain.

A beginner example helps. Imagine a USB drive collected from a server room. The examiner labels the drive "EV-0001". The examiner photographs the drive, notes that the case is scratched, writes the date and time with the timezone, and computes a SHA-256 hash (Secure Hash Algorithm with 256-bit output, a numbering method for data). The drive goes into a sealed evidence bag with a seal number. A log records that the drive moved from the collection room to the storage room at a stated time. Later, an analyst signs the drive out, makes a working copy, signs it back in, and records the hash of the copy. Each step is a link. The chain tells the whole story.

### How custody practice developed

Custody practice began with physical objects. Police forces used property rooms and signed logs to show who held a weapon, a document, or a bag of material. The rules were practical: label the object, seal it, write down each hand, and keep the record with the object. Courts came to expect these records when an object was offered as evidence.

Digital evidence inherited these rules but exposed their limits. A hard drive can be copied in minutes, and a copy can be identical to the original at the bit level. Physical sealing alone cannot show which copy is being examined. Practitioners added hash values to the record set. A hash turns the contents of a digital item into a number that can be written in a log and compared later. This addition made it possible to speak about the integrity of bits, not only the possession of a box.

Standards then formalised the practice. NIST SP 800-86 describes preservation and documentation as parts of incident response. ISO/IEC 27037 gives guidance for identification, collection, acquisition, and preservation of digital evidence. These publications are historical guidance in the case of SP 800-86 and should be read with an awareness of their dates. They do not remove the need for local procedure. They show that the ideas of identification, documentation, and integrity are widely accepted.

## 2. Technical internals: the structure of a custody record

A custody record is not a single document. It is a set of linked fields that together describe an item and its history. Different organizations use different forms, but the underlying fields are the same. The table below lists the fields that a sound record contains.

| Field | What it captures | Why it matters |
|---|---|---|
| Unique identifier | A code assigned to one item only | Prevents confusion between similar items |
| Description | Make, model, serial number, capacity, colour | Identifies the physical object |
| Source | Where and from whom the item came | Establishes provenance (origin) |
| Collector | Person who first took control | Assigns responsibility |
| Date and time with timezone | When collection happened | Orders events and supports timelines |
| Location | Physical or logical place of collection | Supports context and repeatability |
| Acquisition method | Logical, physical, or bitstream method | Explains what was captured |
| Tool name and version | Software and version used | Allows repeatability and validation |
| Hash algorithm and value | Number computed from the item | Detects later change |
| Condition | Visible state, damage, power state | Distinguishes pre-existing from caused change |
| Storage location | Room, shelf, container, or system path | Locates the item for review |
| Transfer history | Every change of custodian | Shows continuous control |
| Access and examination history | Every later interaction | Shows who did what and when |
| Disposition | Return, archive, or destruction with date | Closes the chain |

Two ideas make these fields work together. The first is the unique identifier. Every record about an item refers to the same identifier. This lets a reviewer gather all records for one item from a paper file, a spreadsheet, or an evidence management system (a database application that tracks evidence). The second is the hash value. The hash recorded at collection is compared with a hash computed later. A difference means the item changed. An equal value means the item was unchanged since the hash was computed.

A good identifier has four properties. It is unique, so two items never share it. It is permanent, so the identifier does not change when the item moves. It is readable, so a person can copy it without error. It is persistent, so it survives across forms, systems, and years. Case numbers, sequential item numbers, and codes that include a year are common patterns. Random long codes are harder to copy but reduce collision risk in large systems. The identifier should appear on the physical label, the digital record, and the report.

### Distinguishing the forms of an item

The table below separates the forms that appear in one case. Confusing them is a common source of error in custody documentation.

| Form | How it is made | Custody requirement |
|---|---|---|
| Original evidence | Collected from the scene or source | Preserved, sealed, minimal handling |
| Forensic image | Bit-for-bit copy of storage | Hashed and verified against the original |
| Verified working copy | Copy of the image used for analysis | Hashed, logged in and out by the analyst |
| Derived evidence | Data extracted from a working copy | Linked to the source item and tool version |
| Analytical output | Report, chart, or timeline | Linked to the data and method used |

Each form needs its own identifier or a sub-identifier of the parent item. For example, `EX2026-EV-0001` may be the original drive, `EX2026-EV-0001-IMG` the image, and `EX2026-EV-0001-WC` the working copy. The prefix shows the relationship. The hash of the working copy may differ from the hash of the whole image if the working copy is a single extracted file. The record must say what was hashed.

Time handling deserves special care. A custody record should state the timezone and the source of the clock. Coordinated Universal Time (UTC, the primary time standard) is a good choice for records because it avoids daylight saving changes. The recorded time is the time on the instrument that made the record. It is not proof of when a person acted. File timestamps (metadata values that operating systems attach to files) depend on system clocks, which can drift (run fast or slow) or be set incorrectly. A reviewer must treat a file timestamp as an observation about the file system, not as a statement about human action.

Digital evidence also exists in several forms that must stay separate. The original evidence is the item as collected. A forensic image is a bit-for-bit copy of storage. A verified working copy is a copy whose hash matches the source and that analysts examine. Derived evidence is data extracted from a working copy, such as a decoded log. Analytical output is a report or chart produced from analysis. These forms are not interchangeable. A working copy may be examined; the original should be preserved. Linking each form to the item identifier keeps the lineage clear.

The diagram below shows the lifecycle of an item and the records created at each stage. Each node is a state; each arrow is an action that must be recorded.

```mermaid
flowchart TD
  A["Identify item"] --> B["Assign unique identifier"]
  B --> C["Record source and condition"]
  C --> D["Compute and record hash"]
  D --> E["Seal and store original"]
  E --> F["Create verified working copy"]
  F --> G["Examine working copy"]
  G --> H["Log access and results"]
  H --> I["Transfer or return item"]
  I --> J["Record final disposition"]
```

The diagram shows that recording is not a separate phase. Every transition creates a record. If a transition happens without a record, the chain has a gap. A gap does not prove that evidence was altered, but it removes the documentation that would show it was not altered.

## 3. Forensic analysis: what a chain of custody shows and what it does not

Forensic analysis requires a clear separation between observation, interpretation, and assumption. An observation is what the records state. An interpretation is what the reviewer concludes from the records. An assumption is something the reviewer accepts without proof. Keeping these separate prevents overclaiming.

A sound chain of custody supports several observations. It shows that an item had an identifier from collection onward. It shows that named custodians held the item at recorded times. It shows that a hash was computed at collection and compared later. It shows that transfers were acknowledged by both parties. These are statements about documentation.

From these observations, a reviewer may interpret that the item was controlled and that no recorded change occurred. This interpretation is only as strong as the records. A missing signature, an unlabeled time, or an unrecorded access weakens it. The reviewer should say which records are missing rather than assume they never existed.

A chain of custody does not prove authenticity (that the item is genuinely what it claims to be). Consider a drive collected from the wrong workstation. The chain may be perfect for the wrong drive. Every hash may match, and every transfer may be signed. The collection step was still wrong. This is why the style rule is stated plainly: a matching hash supports integrity, but it does not prove authenticity or correct collection. Integrity means the item was not changed after the hash was computed. Authenticity means the item is what the records say it is. Correct collection means the right item was taken from the right place using a suitable method. Hashing addresses only the first of these.

A chain of custody also does not prove that the source system was trustworthy. If a computer's clock was wrong, file timestamps in the image will be wrong even though the image hash matches. If an attacker altered a log before collection, the image preserves the altered log faithfully. The chain documents handling of the image after collection; it says nothing about events before collection.

Reliability depends on completeness and honesty. A complete record set allows a second person to retrace the handling. An incomplete set leaves questions. Honesty matters because a person who controls both the evidence and its records could alter both. Organizations reduce this risk with separation of duties (different people perform collection, storage, and review), access logs, and read-only storage for records.

Alternative explanations should be stated explicitly. A hash mismatch may mean the item changed. It may also mean the wrong hash was copied into the record, the wrong algorithm was used, or a different file was hashed. A gap in the log may mean an unrecorded access. It may also mean the form was lost or the entry was filed elsewhere. The reviewer should list these possibilities and state what evidence would distinguish them. Uncertainty should be written down, not hidden.

## 4. Practical implementation: creating the first records

The first practical task is to compute a hash and write a minimal record. The example below uses the `sha256sum` command, available in most Linux distributions and in Git for Windows.

Purpose: compute the SHA-256 hash of a file so the value can be recorded and compared later.

Installation: on Debian or Ubuntu, install the core utilities package with `sudo apt install coreutils`. On macOS, `shasum -a 256` provides the same function. On Windows, Git Bash includes `sha256sum`, and PowerShell offers `Get-FileHash -Algorithm SHA256`.

Syntax and example:

```bash
cd /lab/evidence
sha256sum EV-0001.bin > EV-0001.sha256
cat EV-0001.sha256
```

Expected output is one line containing a 64-character hexadecimal (base-16) hash followed by two spaces and the filename. Interpretation: the hash is a number that changes if any bit of the file changes. Store the `.sha256` file with the record, not inside the evidence directory that is being hashed.

Common errors include hashing the wrong path, hashing a file while it is still being written, and copying the hash without the filename. Limitations: `sha256sum` reads the file as it exists at that moment. It does not verify that the file came from the stated source. It does not prove authenticity or correct collection.

A minimal record can be written in YAML (a human-readable data format). The example below uses fictional values only.

```yaml
evidence_id: EV-0001
description: "USB flash drive, fictional lab item"
source: "Training lab bench 3"
collector: "Examiner 1 (fictional)"
collected_utc: "2026-11-27T09:15:00Z"
timezone: "UTC"
location: "Lab room A"
acquisition_method: "Logical acquisition of files"
tool: "forensic_copy_training v1.0"
hash_algorithm: "SHA-256"
hash_value: "illustrative-64-hex-placeholder"
condition: "Case scratched, no visible damage to connector"
storage_location: "Shelf A, sealed bag SEAL-0001"
```

The placeholder hash is not a real value. Never write an invented hash into a real record. A record with a placeholder is a template, not evidence documentation.

PowerShell users can compute the same value with a built-in command. The example below uses fictional filenames.

```powershell
Get-FileHash -Algorithm SHA256 -Path "C:\Lab\Evidence\EV-0001.bin" | Format-List
```

Purpose: compute a SHA-256 hash from a file on Windows without installing extra software. Syntax: `Get-FileHash` accepts a path and an algorithm. Options: `-Algorithm` selects SHA256, SHA1, or MD5; SHA256 is the recommended choice. Expected output is an object with `Algorithm`, `Hash`, and `Path` fields. Interpretation: record the `Hash` value in the custody record. Common errors include using a relative path that resolves to a different folder and hashing a file that another process is writing. Limitations: the command reports the hash of the file at that instant. It does not verify the source of the file.

The next step is to give an item an identifier. A small Python function can build one from a case number and a sequence. This is a helper, not a complete evidence system.

```python
def make_evidence_id(case_code: str, sequence: int) -> str:
    return f"{case_code}-EV-{sequence:04d}"

print(make_evidence_id("EX2026", 1))
```

The function formats the sequence as four digits so that identifiers sort in order. Expected output is `EX2026-EV-0001`. The limitation is that a single sequence can repeat if two people generate identifiers at the same time. In practice, identifiers come from a central system that guarantees uniqueness.

## 5. Advanced practice: custody at scale

A single case with one or two items can be managed with paper forms. Larger investigations need automation. A batch script can hash hundreds of files and write a manifest (a table of filenames and hashes). A database can store records and enforce that every transition has a custodian and a timestamp. An evidence management system can assign identifiers, control access, and produce an audit trail automatically.

Time synchronization matters at scale. Network Time Protocol (NTP, a method for synchronizing computer clocks over a network) keeps instrument clocks close to a common standard. Records should state the clock source. When several sites work on one case, UTC removes ambiguity from daylight saving changes.

Read-only storage and write-once media (storage that cannot be rewritten) protect the records themselves. Digital signatures (a cryptographic method that detects changes to a document) can seal a record set. RFC 3161 time stamps provide a trusted third-party time record. These tools help, but they do not remove the need for clear procedure.

Cross-source correlation becomes important when evidence comes from disks, memory, network captures, and cloud exports. Each source needs its own identifier and hash, and the report must link them. Related notes include [[Digital-Evidence-Integrity-CoC]], [[Evidence-Management-Systems]], and [[Digital-Evidence-Audit-Trails]].

Encrypted evidence adds a limit. An examiner can hash and store an encrypted volume, but may not be able to examine its contents without a key. The chain still documents possession of the encrypted item. The report must state that the contents were not examined. Anti-forensic indicators (actions taken to hide or destroy data) should be recorded as observations, with interpretation kept separate.

For advanced study, examine how laboratories implement separation of duties and how audit logs are protected from the people they monitor. Research questions include the reliability of distributed logs and the handling of evidence held by cloud providers. These topics extend the basic chain without changing its core rule: every hand must be recorded.

## Common misconceptions

| Misconception | Correction |
|---|---|
| Chain of custody proves authenticity | It documents handling. A perfect chain can attach to a wrongly collected item. |
| A matching hash is enough | A hash supports integrity after collection. It does not prove correct collection. |
| File timestamps show when a person acted | They show clock values in a file system. Clocks drift and can be set wrongly. |
| Copies do not need custody | Every copy used in examination needs an identifier, hash, and access record. |
| One person may do every step | Separation of duties reduces the risk of unrecorded or biased handling. |

## Putting it together

Start with a unique identifier and a hash. Record source, time, tool, and condition. Log every transfer and access. Keep original evidence separate from working copies. State what the records show, and state what they cannot show. A chain of custody is not a formality. It is the evidence that the evidence was handled properly.

## References

- [NIST SP 800-86: Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [NIST SP 800-101 Rev. 1: Guidelines on Mobile Device Forensics](https://csrc.nist.gov/pubs/sp/800/101/r1/final) — NIST. May 2014. Accessed 2026-11-27.
- [ISO/IEC 27037:2012: Guidelines for identification, collection, acquisition and preservation of digital evidence](https://www.iso.org/standard/44381.html) — ISO/IEC. 2012. Accessed 2026-11-27.
- [NIST FIPS 180-4: Secure Hash Standard](https://csrc.nist.gov/pubs/fips/180-4/final) — NIST. August 2015. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [NIST SP 800-92: Guide to Computer Security Log Management](https://csrc.nist.gov/pubs/sp/800/92/final) — NIST. September 2006. Accessed 2026-11-27.
- [RFC 3161: Time-Stamp Protocol](https://www.rfc-editor.org/rfc/rfc3161) — Internet Engineering Task Force. August 2001. Accessed 2026-11-27.
- [NIST SP 800-88 Rev. 1: Guidelines for Media Sanitization](https://csrc.nist.gov/pubs/sp/800/88/r1/final) — NIST. September 2014. Accessed 2026-11-27.
