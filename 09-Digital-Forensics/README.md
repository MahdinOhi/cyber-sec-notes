---
title: Digital Forensics
aliases:
  - Digital Forensics Domain
tags:
  - digital-forensics
  - index
type: index
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Digital Forensics

A detailed technical knowledge base about preserving, acquiring, examining, and interpreting digital evidence. The series covers investigative principles, chain of custody, acquisition, disk and file-system analysis, memory forensics, network forensics, log analysis, mobile forensics, and forensic tools.

> [!info]+ Start here
>
> Read [[LEARNING-PLAN]] for the roadmap and [[PROGRESS]] for live status. Begin with [[Introduction-to-Digital-Forensics]] and [[Digital-Forensic-Investigation-Lifecycle]].

> [!warning]+ Evidence integrity
>
> Preserve original evidence. Analyze verified working copies. Record identifiers, hashes, tools, versions, timezones, and transfers. Never modify original evidence during analysis.

> [!important]+ Authorization and privacy
>
> Examine evidence you own or have explicit authorization to examine. Use synthetic datasets when possible. Do not access another person's device or account without permission. Do not publish personal information from forensic datasets.

---

## Module Navigation

| Module | Directory | Notes | Focus |
|---|---|---:|---|
| 01 | `Forensics-Fundamentals/` | 30 | Principles, evidence quality, lifecycle, ethics |
| 02 | `Chain-of-Custody/` | 33 | Custody, hashing, templates, labs |
| 03 | `Evidence-Collection/` | 33 | Volatility, acquisition, write blockers |
| 04 | `Disk-Forensics/` | 42 | HDD, SSD, partitions, images, recovery |
| 05 | `File-System-Analysis/` | 62 | FAT, NTFS, ext4, APFS and related systems |
| 06 | `Memory-Forensics/` | 49 | Memory structures, artifacts, Volatility 3 |
| 07 | `Network-Forensics/` | 46 | Packets, protocols, sessions, tools |
| 08 | `Log-Analysis/` | 36 | Linux and Windows logs, correlation |
| 09 | `Mobile-Forensics/` | 52 | Android, iOS, backups, limitations |
| 10 | `Forensics-Tools/` | 53 | Tool reference and tool-comparison labs |

---

## Recommended Learning Sequence

1. Forensics Fundamentals.
2. Chain of Custody.
3. Evidence Collection.
4. Disk Forensics and File-System Analysis.
5. Memory Forensics.
6. Network Forensics and Log Analysis.
7. Mobile Forensics.
8. Forensics Tools.

Complete the lab group inside each category before moving to the next module.

---

## Important Notes

- [[Digital-Forensic-Investigation-Lifecycle]] — investigation phases.
- [[Evidence-Handling-Workflow]] is covered in the learning plan and chain-of-custody notes.
- [[Cryptographic-Hashing]] — integrity mechanism.
- [[Order-of-Volatility]] — collection priority and its limits.
- [[NTFS-Master-File-Table]] and [[ext4-Inodes-and-Extents]] — file-system internals.
- [[Volatility-3]] — memory analysis framework.
- [[Timeline-Reconstruction]] — cross-source timelines.
- [[Mobile-Forensic-Limitations]] — acquisition boundaries.

---

## Prerequisite Modules

- `01-Networking-Fundamentals/`, `02-System-Security/`, `03-Network-Security/`, `04-Cryptography/`.
- `05-Linux-and-Ethical-Hacking-Tools/`, `06-Operating-System-Security/`, `07-Web-Security/`, `08-Penetration-Testing/`.

---

## Tools and Datasets

Use Autopsy, The Sleuth Kit, FTK Imager, Volatility 3, Wireshark, TShark, Zeek, Scapy, Suricata, Hayabusa, Chainsaw, Plaso, ALEAPP, iLEAPP, ADB, and SQLite Browser inside isolated labs.

Use NIST CFReDS, Digital Corpora, DFRWS challenges, Volatility sample images, public PCAP datasets, and synthetic logs. Verify current availability, version, and license before use.

---

## Progress

See [[PROGRESS]] for the status of all 436 notes. See [[ISSUES]] for unresolved issues and items requiring manual review.
