---
title: Digital Evidence
aliases:
  - Electronic Evidence
  - Binary Evidence
tags:
  - digital-forensics
  - fundamentals
  - principles
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Principles
difficulty: beginner
---

# Digital Evidence

> [!info]+ Key idea
>
> Digital evidence is information stored or transmitted as binary data that may help answer a question. It exists only with context: a device, a file system, a clock, and a process that created it. Without that context, the same bytes can support very different conclusions.

The phrase digital evidence appears in every forensic note, yet it is often used loosely. This note defines it carefully, explains how it is produced, and shows how to reason about it. The goal is to make the reader comfortable moving between the technical view (bytes in storage) and the investigative view (facts about events).

## 1. Fundamentals: Definition and Purpose

### 1.1 A working definition

Digital evidence is data in binary form that is relevant to an investigation or question. Binary form means the data is represented as bits, grouped into bytes and interpreted according to a format. The format may be a document, an image, a database record, a log line, a packet, or a memory structure.

The definition has two parts. First, the item must be digital. Second, it must have relevance. Relevance is a relationship to the question, not a property of the data alone. A log file is not automatically evidence. It becomes evidence when it bears on a question being asked. See [[Evidence-Relevance]].

### 1.2 What counts as digital evidence

The range is wide. Common examples include:

- Files on a disk, such as documents, images, and archives.
- File system metadata, such as names, sizes, and timestamps.
- Application records, such as browser history and chat databases.
- Operating system logs and audit records.
- Network captures and flow records.
- Memory contents, including running processes and connections.
- Cloud service exports and provider records.
- Mobile device artifacts, such as call logs and messages.

Each example has a different level of detail and a different failure mode. A browser history record may be deleted by cleanup software. A provider export may omit fields the examiner needs. A memory image captures a single moment.

### 1.3 Purpose in an investigation

Digital evidence answers questions about events. It can establish that a file existed, that a connection occurred, that an application ran, or that a record was changed. It rarely answers who acted without support from other sources. It cannot prove intent by itself. These boundaries are described in [[Limitations-of-Digital-Forensics]].

> [!note]+ Evidence versus artifact
>
> An artifact is a data object created as a side effect of a process. A thumbnail cache is an artifact of viewing an image. Artifacts often become evidence because they record activity that a user did not intentionally save.

## 2. Technical Internals: How Evidence Is Made

### 2.1 From action to bits

Every digital artifact begins with a process. A user opens a document. The operating system updates a recent-file list. The application writes a temporary file. The file system updates metadata. The storage device writes bytes to a location. Later, an examiner reads those bytes and interprets them. The chain from action to interpretation has many steps, and each step can distort the record.

This chain explains why context matters. A timestamp in a file record records what the file system wrote. It does not directly record the user action. The user action happened earlier, and the gap between them is unknown.

### 2.2 Encoding and representation

Bits gain meaning through encoding. Text may be stored in ASCII, UTF-8, or UTF-16. Numbers may be stored as integers or floating point values. Images and documents use documented formats. A forensic tool decodes bytes according to a format specification. If the format is unknown or proprietary, interpretation becomes uncertain.

Encoding matters for evidence because the same bytes can decode differently under different assumptions. A text string decoded as UTF-8 may appear different from the same bytes decoded as UTF-16. Examiners record which decoding was used.

### 2.3 Metadata and side data

Metadata is data about data. A photograph may contain camera settings and a recorded date. A document may contain an author field and revision history. A file system record contains timestamps and permissions. Metadata is often more useful than content because it records context that users do not edit directly.

Metadata can also be misleading. It can be copied from another file, changed by a tool, or set by a device with an incorrect clock. An examiner treats metadata as a claim made by a system, not as an unquestionable fact.

### 2.4 Storage locations

Evidence may be found in several places at once. The following table gives a simplified view.

| Location | Example | Typical limit |
|---|---|---|
| File content | A saved document | May not show who edited it |
| File system metadata | Modification time | Reflects recorded clock, not human action |
| Application database | Browser history | May be pruned by the application |
| Operating system log | Login event | Depends on logging configuration |
| Volatile memory | Running process list | Lost at power off |
| Remote service | Cloud audit record | Depends on provider retention |

### 2.5 Evidence products

As described in [[Introduction-to-Digital-Forensics]], the original evidence, forensic image, working copy, derived evidence, and analytical output are different products. Digital evidence in the strict sense is the original data or a verified copy of it. A chart that summarizes timestamps is analytical output, not evidence in the same sense. Keeping the categories separate prevents confusion in reports.

## 3. Forensic Analysis: Reading Evidence Carefully

### 3.1 Observation, interpretation, assumption

Consider a chat database record with a timestamp of 2026-11-20 09:15 in a field named `sent_at`.

- Observation. The database contains a row whose `sent_at` field holds that value.
- Interpretation. The application recorded the message as sent at that local time.
- Assumption. The sender typed the message at that moment.

Only the first statement is directly visible. The second requires knowledge of how the application writes the field. The third needs independent support, such as a server log or a witness. Reports should keep these in separate statements.

### 3.2 Reliability of sources

Not all evidence sources are equally dependable. Reliability depends on how the source is created and maintained. A system log written by a controlled process with synchronized time is more reliable than a file timestamp on a machine whose clock is known to drift. Reliability is the subject of [[Evidence-Reliability]].

### 3.3 Alternative explanations

A single artifact supports several stories. A document with a recent modification time may have been edited, copied, scanned by an antivirus tool, or touched by a synchronization service. A connection to an unfamiliar address may be a malicious process or a legitimate update service. The examiner compares explanations against all available data and states which remain possible.

### 3.4 Correlation

Correlation joins independent sources. If a recent-file record, an application log, and a memory image agree, confidence rises. If they disagree, the disagreement is itself important. It may indicate clock drift, a copied record, or an incomplete source. A timeline is a common way to display correlation. The file system and log modules develop timeline methods.

> [!important]+ Time handling
>
> Always state the timezone of a timestamp and whether it was converted to Coordinated Universal Time (UTC). Explain clock drift when it matters. Never claim that a timestamp proves when a person acted.

## 4. Practical Implementation: Inspecting Synthetic Evidence

### 4.1 Objective

Inspect a synthetic file and its metadata using read-only commands. Learn to label what each command shows.

### 4.2 Environment and dependencies

Use a disposable directory. Commands require a POSIX shell with `file`, `stat`, and `xxd`, or equivalent tools. On Windows, PowerShell alternatives are shown below. No installation is required on most Linux distributions.

### 4.3 Shell commands

```bash
printf 'Case 001 synthetic note\n' > evidence_note.txt
file evidence_note.txt
stat evidence_note.txt
xxd -l 64 evidence_note.txt
sha256sum evidence_note.txt
```

Purpose. `file` identifies a type from magic bytes. `stat` displays metadata. `xxd` shows the first 64 bytes in hexadecimal and ASCII. `sha256sum` computes a digest.

Syntax and options. `-l 64` limits `xxd` output to 64 bytes. `stat` without flags prints all available metadata. Expected output. A type description, a metadata block, a hex dump, and a 64-character digest.

Interpretation. The type description and metadata are observations produced by tools. The digest detects later change. It does not prove authenticity.

Errors and limits. `xxd` may be absent; use `od -A x -t x1z -N 64` instead. If `stat` shows a modification time, that value is recorded by the file system and depends on the system clock. Limitations. These commands do not show deleted data or memory artifacts.

### 4.4 PowerShell equivalent

```powershell
Set-Content -Path evidence_note.txt -Value 'Case 001 synthetic note'
Get-Item evidence_note.txt | Select-Object Name, Length, LastWriteTimeUtc
Get-FileHash -Algorithm SHA256 evidence_note.txt
```

Purpose. Create a synthetic file and display its name, length, UTC write time, and hash. `Get-FileHash` belongs to the PowerShell standard cmdlets, so no extra module is needed.

Expected output. A small table and a hash value. Interpretation. `LastWriteTimeUtc` is a file system value expressed in Coordinated Universal Time. It is not proof of human action. Limitations. PowerShell properties may be cached; use `Get-Item` fresh for each observation.

### 4.5 Validation label

NOT_TESTED. Commands were not executed in this writing environment. Outputs are described from documented tool behavior, not captured.

## 5. Advanced: Harder Evidence Environments

### 5.1 Encrypted evidence

Encryption turns readable data into apparent randomness without a key. The examiner may still see file sizes, names if not hidden, and access patterns. Metadata outside the encrypted container can remain useful. Reporting must state that content was not examined. The disk and mobile modules cover encrypted volumes and lock-state limits.

### 5.2 Cloud evidence

Cloud evidence is usually obtained through an export or an application programming interface. The examiner receives records shaped by the provider. Fields may be missing, and retention windows may have closed. The provider's process becomes part of the evidence history. Record the account, service, export method, and time of request.

### 5.3 Volatile evidence

Memory holds data that never reaches storage. Encryption keys, command lines, and network connections may exist only in RAM. Capturing memory changes the system slightly. The benefit usually outweighs the change, but the change must be documented. Volatility 3 provides current plugins for several operating systems.

### 5.4 Large-scale processing

At scale, examiners use scripts to parse and index evidence. Every script is a tool with assumptions. Version control, deterministic output, and logged inputs are essential. A result that cannot be reproduced is weak.

## 6. Common Mistakes and Misconceptions

- Calling any file evidence without stating the question it relates to.
- Treating a hash as proof of authenticity.
- Reading a timestamp as the exact time of a human action.
- Ignoring the format or decoding used by a tool.
- Mixing analytical output with original evidence in a report.
- Forgetting that a source may be incomplete because of retention or cleanup.

## 7. Relationship to Other Notes

[[Digital-Evidence-Characteristics]] expands on the properties of digital evidence. [[Types-of-Digital-Evidence]] and [[Volatile-vs-Non-Volatile-Evidence]] classify it. The five evidence quality notes define integrity, authenticity, reliability, relevance, and admissibility. [[Digital-Evidence-Preservation]] explains how to keep evidence unchanged.

## 8. Summary

Digital evidence is binary data with a question attached. It comes from processes, is shaped by formats and file systems, and is interpreted through tools with assumptions. To use it well, record context, separate observation from interpretation, consider alternative explanations, and state limits. The bytes are only the beginning.

## 9. Worked Scenario: A Synthetic Document Trail

### 9.1 Setting and question

A small training organization asks whether a file named `plan_note.txt` was present on a laboratory workstation during a defined window. All names, times, and devices in this scenario are invented. The question is narrow so that the reasoning stays visible. The examiner is not asked to identify a person and refuses to do so, because the available data cannot support that step.

The examination window runs from 09:00 to 17:00 local time on a single day. The workstation uses a local timezone setting that is recorded as UTC+03:00. The examiner writes this value in the case notes before touching any data. That simple act prevents a later mistake in which a local timestamp is compared directly with a timestamp from a central server in Coordinated Universal Time (UTC).

### 9.2 Sources identified

The examiner lists the sources that could hold relevant records:

- The file system on the workstation disk, including current files and file records.
- The recent-file list maintained by the desktop environment.
- The application history database of the text editor.
- The operating system audit log, if it was enabled.
- A central log server that collects authentication events.

The list is a plan, not a finding. It records where the examiner intends to look. Each source has a different failure mode. The file system may have deleted the file. The recent-file list may be cleared by cleanup software. The application database may use a version the parser does not support. The audit log may be disabled. The central server may have a different clock.

### 9.3 What was collected

The workstation is imaged as a verified working copy. A hash is computed and recorded with the tool name and version. The central log export is requested through the documented channel and saved with the request time. No original evidence is examined directly. The examiner writes down the timezone of the workstation and the timezone of the central server before beginning analysis.

### 9.4 Observations

The following statements come directly from the data:

- The working copy contains a file named `plan_note.txt` with a recorded modification value of 14:32:10 in local time.
- The recent-file list contains the same path with a value of 14:33:02 in local time.
- The editor history database contains one row that references the path.
- The central log export contains no event that mentions the file name.
- The audit log on the workstation contains no relevant file-access events.

Each statement is an observation. None of them says who acted. The absence of central log events is an observation about the export, not proof that no event occurred.

### 9.5 Interpretations

The examiner then interprets the observations. The file system record suggests that some process wrote to the file at the recorded time. The recent-file value suggests that the desktop environment recorded an access shortly afterward. The editor row suggests that the editor handled the file at some point. The combination is consistent with a document being opened or saved during the afternoon.

The word consistent is deliberate. It signals support without certainty. The examiner does not say the file was edited by a person, because the data do not show that.

### 9.6 Assumptions

The examiner writes a short list of assumptions that could easily creep into the report:

- That the workstation clock was accurate.
- That the recorded timezone of UTC+03:00 was correct at the time.
- That the central log export was complete.
- That the editor wrote its history row at the time of the action rather than at shutdown.

Each assumption is flagged. If any of them fails, the interpretation changes. For example, a wrong timezone setting would shift every local timestamp relative to the central server.

### 9.7 Alternative explanations

The examiner compares several explanations. The file may have been created and saved locally. It may have been copied from another system with preserved metadata. It may have been opened by a background tool such as a synchronization client. It may have been scanned by security software that updated metadata. Each explanation predicts different additional artifacts. The examiner looks for copy logs, process records, and editor artifacts. Some of those sources were not available, so several explanations remain possible.

### 9.8 Correlation and limits

Correlation is attempted by converting local values to Coordinated Universal Time and comparing them with the central log. The conversion places the file event at 11:32:10 UTC. No matching central event exists. This gap may mean that the central server did not collect file events at all, which is the most likely explanation given its configuration. The examiner checks the configuration record and confirms that file-access events were not among the collected sources. The gap is therefore explained by collection scope, not by an event that never happened.

The limitations are stated plainly. The audit log was disabled. The central export covers authentication only. Clock accuracy was not independently verified. The application version was not recorded, so the exact meaning of its history row is uncertain.

### 9.9 Finding written carefully

The finding reads as follows. The examined working copy contains a file with that name and a recorded local modification value. A recent-file entry and an editor record reference the same path. These records are consistent with the file being handled by the editor during the examined window. The data do not establish who handled the file, whether the action was a creation, an edit, or a copy, or the exact moment of a human action. Time values depend on the workstation clock and its timezone setting.

This finding is useful because it is precise about both support and boundaries.

### 9.10 Lessons

Three lessons stand out. First, a question framed narrowly produces a defensible answer. Second, absence of evidence must be traced to a collection gap before it is treated as evidence of absence. Third, the most important part of the analysis is the list of things the data cannot show. A report that omits that list invites the reader to supply assumptions of their own.

## References

- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — National Institute of Standards and Technology. August 2006. Historical guidance. Accessed 2026-11-27.
- [RFC 3227, Guidelines for Evidence Collection and Archiving](https://www.rfc-editor.org/rfc/rfc3227) — Internet Engineering Task Force. February 2002. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [ENFSI](https://enfsi.eu/) — European Network of Forensic Science Institutes. Accessed 2026-11-27.
- [The Sleuth Kit](https://www.sleuthkit.org/) — The Sleuth Kit Project. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
- [Volatility 3 Documentation](https://volatility3.readthedocs.io/en/latest/) — Volatility Foundation. Accessed 2026-11-27.
