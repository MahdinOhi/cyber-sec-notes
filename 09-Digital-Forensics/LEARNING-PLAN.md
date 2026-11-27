---
title: Digital Forensics Learning Plan
aliases:
  - Digital Forensics Roadmap
tags:
  - digital-forensics
  - learning-plan
type: index
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Digital Forensics Learning Plan

This plan builds a complete digital forensics textbook in `09-Digital-Forensics/`. It starts with investigative principles and evidence integrity. It ends with advanced artifact analysis and professional tool workflows.

> [!info]+ Key idea
>
> Digital forensics applies the scientific method to digital evidence. An investigator preserves evidence, examines verified copies, forms and tests hypotheses, and reports what the evidence supports. Observation, interpretation, and assumption must stay separate.

> [!warning]+ Evidence integrity rule
>
> Preserve original evidence. Analyze verified working copies. Record identifiers, hashes, tool names, versions, timezones, and every transfer. A cryptographic hash supports integrity. It does not prove authenticity or correct collection by itself.

---

## 1. Learning Objectives

After completing this series, the reader can:

1. Explain the digital forensic investigation lifecycle and each phase's output.
2. Maintain chain of custody with identifiers, hashes, records, and transfers.
3. Prioritize and acquire volatile and non-volatile evidence.
4. Explain disk and file-system structures and recover artifacts from them.
5. Acquire and analyze memory images with Volatility 3.
6. Analyze packet captures and reconstruct sessions.
7. Parse system logs and build correlated timelines.
8. Explain mobile acquisition limits caused by encryption and lock state.
9. Select forensic tools and interpret their output critically.
10. Document findings with explicit forensic limitations and alternative explanations.

---

## 2. Prerequisites

| Module | Required knowledge |
|---|---|
| `01-Networking-Fundamentals/` | DNS, TCP, UDP, IP, HTTP, TLS |
| `02-System-Security/` | Hardening, logging, configuration |
| `03-Network-Security/` | Traffic analysis, firewalls, attacks |
| `04-Cryptography/` | Hashing, certificates, encryption |
| `05-Linux-and-Ethical-Hacking-Tools/` | Command line, tcpdump, Wireshark |
| `06-Operating-System-Security/` | Processes, memory, access control |
| `07-Web-Security/` | HTTP, logs, browser artifacts |
| `08-Penetration-Testing/` | Evidence collection and reporting discipline |

Use path text for cross-domain references. Add forensic-specific depth instead of repeating foundational explanations.

---

## 3. Learning Roadmap

```mermaid
flowchart TD
  A["Forensics Fundamentals"] --> B["Chain of Custody"]
  B --> C["Evidence Collection"]
  C --> D["Disk Forensics"]
  D --> E["File System Analysis"]
  E --> F["Memory Forensics"]
  F --> G["Network Forensics"]
  G --> H["Log Analysis"]
  H --> I["Mobile Forensics"]
  I --> J["Forensics Tools"]
  A --> J
  C --> J
```

---

## 4. Topic Dependencies

```mermaid
flowchart TD
  HASH["Cryptographic Hashing"] --> COC["Chain of Custody"]
  COC --> ACQ["Evidence Acquisition"]
  ACQ --> DISK["Disk Analysis"]
  ACQ --> MEM["Memory Analysis"]
  ACQ --> NET["Network Analysis"]
  DISK --> FS["File System Analysis"]
  FS --> TL["Timeline Reconstruction"]
  MEM --> TL
  NET --> TL
  LOG["Log Analysis"] --> TL
  TL --> CORR["Cross-source Correlation"]
  MOB["Mobile Forensics"] --> CORR
  CORR --> REPORT["Forensic Reporting"]
```

---

## 5. Digital Forensic Investigation Lifecycle

```mermaid
flowchart TD
  A["Preparation and authorization"] --> B["Identification of evidence sources"]
  B --> C["Preservation and acquisition"]
  C --> D["Verification of integrity"]
  D --> E["Examination of working copies"]
  E --> F["Analysis and hypothesis testing"]
  F --> G["Documentation and reporting"]
  G --> H["Review and preservation of results"]
```

---

## 6. Evidence Handling Workflow

```mermaid
flowchart TD
  A["Assign evidence identifier"] --> B["Acquire with documented tool"]
  B --> C["Calculate source and image hashes"]
  C --> D{"Hashes match"}
  D -->|No| E["Record failure and reacquire"]
  D -->|Yes| F["Store verified image"]
  F --> G["Create working copy"]
  G --> H["Analyze working copy"]
  H --> I["Log every access and transfer"]
```

---

## 7. Categories and Note Counts

Total planned notes: **436** plus this plan, `PROGRESS.md`, `ISSUES.md`, and `README.md`. The per-category counts in `PROGRESS.md` are authoritative.

| Module | Directory | Notes | Focus |
|---|---|---:|---|
| 01 | `Forensics-Fundamentals/` | 30 | Principles, evidence quality, lifecycle, ethics |
| 02 | `Chain-of-Custody/` | 33 | Custody, hashing, 7 templates, 5 labs |
| 03 | `Evidence-Collection/` | 33 | Volatility, acquisition methods, write blockers, 6 labs |
| 04 | `Disk-Forensics/` | 42 | HDD, SSD, partitions, images, recovery, encryption, 7 labs |
| 05 | `File-System-Analysis/` | 62 | FAT, NTFS, ext4, APFS and other file systems, 7 labs |
| 06 | `Memory-Forensics/` | 49 | Memory architecture, artifacts, Volatility 3, 7 labs |
| 07 | `Network-Forensics/` | 46 | Packets, protocols, tools, correlation, 6 labs |
| 08 | `Log-Analysis/` | 36 | Linux and Windows logs, correlation, 6 labs |
| 09 | `Mobile-Forensics/` | 52 | Android, iOS, backups, limitations, 6 labs |
| 10 | `Forensics-Tools/` | 53 | Tool reference across all domains, 6 labs |

---

## 8. Module Descriptions

### 8.1 Forensics Fundamentals
Defines digital evidence and explains integrity, authenticity, reliability, relevance, admissibility, forensic soundness, the scientific method, hypothesis development, and the limits of digital evidence. Teaches the difference between acquisition, examination, analysis, and reporting.

### 8.2 Chain of Custody
Explains identification, labeling, transfer, storage, sealing, access control, hashing, verification, audit trails, and custody failures. Provides seven reusable templates and Python examples for hashing and manifests.

### 8.3 Evidence Collection
Explains the order of volatility and its limits, live versus dead acquisition, physical, logical, and bitstream acquisition, write blockers, verification, contamination, and acquisition documentation. Separates original evidence, forensic images, working copies, derived evidence, and analytical output.

### 8.4 Disk Forensics
Covers HDD and SSD architecture, sectors, MBR, GPT, EFI, image formats, deleted data, slack space, carving, TRIM, wear leveling, encryption, and anti-forensic indicators.

### 8.5 File-System Analysis
Covers file-system fundamentals and FAT, exFAT, NTFS, ReFS, ext2/3/4, XFS, Btrfs, HFS+, APFS, ISO 9660, UDF, and network file systems. Adds deep NTFS, ext4, and APFS internals, timestamp semantics, and timeline reconstruction.

### 8.6 Memory Forensics
Covers RAM and virtual memory, process address spaces, acquisition, dump formats, Windows and Linux memory structures, artifact analysis, and Volatility 3 architecture. Verified plugin names include `windows.pslist`, `windows.pstree`, `windows.hashdump`, `linux.pslist`, `linux.pstree`, `linux.bash`, `linux.malfind`, `mac.pslist`, and `mac.ifconfig`.

### 8.7 Network Forensics
Covers capture generation, PCAP and PCAPNG, TCP reconstruction, protocol analysis, TLS metadata, NAT and attribution limits, and tools such as Wireshark, TShark, tcpdump, Zeek, NetworkMiner, Scapy, and Suricata.

### 8.8 Log Analysis
Covers log formats, timezones, clock drift, integrity, rotation and retention, Linux and Windows sources, Sysmon, auditd, correlation, tampering indicators, and timeline reconstruction.

### 8.9 Mobile Forensics
Covers Android and iOS architecture, partitions, sandboxes, SQLite artifacts, backups, acquisition methods, encryption, Secure Enclave, Keystore, and the limits caused by lock state and OS version.

### 8.10 Forensics Tools
A technical reference for disk, memory, network, log, mobile, and file-analysis tools. Maintained and historical tools are clearly distinguished. Rekall and md5deep are presented as historical, not current recommendations.

---

## 9. Required Mermaid Diagrams

Use diagrams where they improve understanding. Required topics include:

- Investigation lifecycle, evidence handling, chain of custody, acquisition process, order of volatility.
- Disk imaging, MBR and GPT structures, HDD and SSD architecture.
- NTFS, ext4, and APFS architecture, file deletion and recovery.
- Memory acquisition, process memory layout, Volatility workflow.
- Packet capture, TCP session reconstruction, log correlation, timeline reconstruction.
- Android architecture, iOS security architecture, mobile acquisition, forensic tool workflow.

Use flowcharts for workflows, sequence diagrams for transfers, architecture diagrams for systems, and state diagrams for evidence status. Explain each diagram in surrounding text.

---

## 10. Lab Requirements

Every lab must contain these 31 sections in exact order:

1. `## Lab Title`
2. `## Objective`
3. `## Difficulty`
4. `## Estimated Completion Time`
5. `## Learning Objectives`
6. `## Prerequisites`
7. `## Background Scenario`
8. `## Evidence Description`
9. `## Evidence Identifiers`
10. `## Authorization and Scope`
11. `## Required Software`
12. `## Tool Versions`
13. `## Lab Architecture`
14. `## Dataset Source`
15. `## Dataset Licensing Information`
16. `## Setup Instructions`
17. `## Safety Requirements`
18. `## Evidence Preservation Instructions`
19. `## Step-by-Step Procedure`
20. `## Commands and Code`
21. `## Expected Output`
22. `## Technical Explanation`
23. `## Evidence Interpretation`
24. `## Alternative Explanations`
25. `## Validation Procedure`
26. `## Verification`
27. `## Limitations`
28. `## Troubleshooting`
29. `## Cleanup Instructions`
30. `## Review Questions`
31. `## References`

Use synthetic or authorized datasets. Never use real private personal data. Never modify original lab evidence. Record dataset source and license in every lab.

---

## 11. Tooling and Datasets

| Area | Tools or datasets |
|---|---|
| Disk and file system | Autopsy, The Sleuth Kit, FTK Imager, PhotoRec, TestDisk |
| Memory | Volatility 3, MemProcFS, LiME, WinPmem alternatives |
| Network | Wireshark, TShark, tcpdump, Zeek, NetworkMiner, Scapy, Suricata |
| Logs | Hayabusa, Chainsaw, EvtxECmd, Plaso, Timesketch, KAPE, Sysmon |
| Mobile | ALEAPP, iLEAPP, ADB, SQLite Browser |
| Datasets | NIST CFReDS, Digital Corpora, DFRWS challenges, Volatility samples, public PCAP sets, synthetic logs |

Verify current availability, version, and licensing before relying on any tool or dataset. Do not assume a dataset is free or redistributable.

---

## 12. Cross-Module Links

Use path text for other modules: `01-Networking-Fundamentals/`, `02-System-Security/`, `03-Network-Security/`, `04-Cryptography/`, `05-Linux-and-Ethical-Hacking-Tools/`, `06-Operating-System-Security/`, `07-Web-Security/`, `08-Penetration-Testing/`, `10-Malware-Analysis/`, `11-Identity-and-Access-Management/`, `12-Security-Standards-and-Frameworks/`, `13-Security-Research-and-Case-Studies/`.

---

## 13. Writing Conventions

- Use short direct sentences, active voice, and one idea per sentence.
- Explain abbreviations and terms at first use.
- Start notes with YAML frontmatter and one H1.
- Open notes with `> [!info]+ Key idea` followed by `>` on the next line.
- Never use `==highlighting==`. Minimize bold text.
- Give every code block a language identifier and explain it.
- Separate observation from interpretation in every forensic analysis section.
- Label untested output as illustrative. Never fabricate captured output.
- End substantive notes with `## References` and `Accessed 2026-11-27`.
- Use Mermaid node IDs with quoted labels and no semicolons.

---

## 14. Standards Status

Verified from official NIST pages on 2026-11-27:

- NIST SP 800-86, August 2006, is still listed as final. Treat it as historical guidance, not current practice.
- NIST SP 800-101 Rev. 1, May 2014, supersedes the 2007 version. It remains the published mobile forensics guide but predates modern devices.
- Volatility 3 documentation is current and uses memory layers, symbol tables, translation layers, and plugin namespaces such as `windows.` and `linux.`.

---

## 15. Completion Criteria

- [x] all 436 notes exist with non-empty content.
- [x] Every category has detailed documentation.
- [x] Investigation lifecycle, evidence handling, and chain-of-custody diagrams exist.
- [x] All 7 chain-of-custody templates exist.
- [x] Every lab has the 31 required sections in exact order.
- [x] Evidence integrity and working-copy separation appear in practical notes.
- [x] Code examples are labelled with validation status.
- [x] Mermaid diagrams use valid syntax.
- [x] Internal links resolve or are documented in ISSUES.md.
- [x] Dataset sources and licensing are recorded.
- [x] PROGRESS.md records accurate validation labels.
- [x] Root MEMORY.md and LOG.md are updated.

---

## 16. Final Assessment

1. Build an investigation plan with authorization and evidence inventory.
2. Create a hash manifest and verify a working copy.
3. Acquire and verify a forensic image of a disposable disk.
4. Analyze NTFS or ext4 artifacts and build a timeline.
5. Acquire a memory image and enumerate processes with Volatility 3.
6. Reconstruct a TCP session from a prepared PCAP.
7. Correlate a Windows event log with network evidence.
8. Explain mobile acquisition limits for a locked device.
9. Compare two forensic tools and document their limitations.
10. Write a finding that separates facts, interpretations, and uncertainty.

---

## 17. References

- [NIST SP 800-86](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [NIST SP 800-101 Rev. 1](https://csrc.nist.gov/pubs/sp/800/101/r1/final) — NIST. May 2014. Accessed 2026-11-27.
- [Volatility 3 Documentation](https://volatility3.readthedocs.io/en/latest/) — Volatility Foundation. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
