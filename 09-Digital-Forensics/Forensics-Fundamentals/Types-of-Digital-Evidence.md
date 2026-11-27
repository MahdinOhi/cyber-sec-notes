---
title: Types of Digital Evidence
aliases:
  - Digital Evidence Types
  - Categories of Digital Evidence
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

# Types of Digital Evidence

> [!info]+ Key idea
>
> Digital evidence is grouped by where it is found and how it is created: storage, memory, network, logs, applications, mobile devices, and cloud services. Each type has different artifacts, different failure modes, and different rules for collection and interpretation.

An examiner who knows the types of digital evidence can plan a search. Without that map, the work becomes a random scan of files. This note organizes the main types, explains what each contains, and describes the questions each can and cannot answer. The classification is practical rather than legal. A single artifact may belong to more than one type.

## 1. Fundamentals: A Working Classification

### 1.1 Why classify

Classification helps in three ways. It guides collection priority because some types vanish quickly. It guides tool selection because different artifacts need different parsers. It guides interpretation because each type has known limitations.

The most useful split is by source. The main groups are:

- Storage evidence on disks and other media.
- Memory evidence in random access memory (RAM).
- Network evidence from captured traffic and flow records.
- Log evidence from operating systems and applications.
- Application evidence from databases, caches, and history files.
- Mobile evidence from phones and tablets.
- Cloud evidence from provider exports and records.

These groups overlap. A browser history file is storage evidence and application evidence. A packet capture is network evidence and storage evidence once saved. The classification is a thinking tool, not a rigid taxonomy.

### 1.2 A diagram of evidence sources

```mermaid
flowchart TD
  A["Digital evidence sources"] --> B["Storage media"]
  A --> C["Memory"]
  A --> D["Network"]
  A --> E["Logs"]
  A --> F["Applications"]
  A --> G["Mobile devices"]
  A --> H["Cloud services"]
  B --> I["Files and metadata"]
  C --> J["Processes and connections"]
  D --> K["Packets and flows"]
  E --> L["Events"]
  F --> M["Databases and caches"]
  G --> N["Messages and calls"]
  H --> O["Provider exports"]
```

The diagram shows seven sources and a representative artifact for each. It does not imply equal reliability. Memory and network evidence are fragile. Storage evidence is more stable but may be incomplete. Cloud evidence depends on provider retention.

### 1.3 Evidence versus artifact type

A type describes a source or format. An artifact is a specific object. For example, "operating system log" is a type; a particular login event is an artifact. Reports should name both. A finding that says a log was examined is weaker than one that names the file, the event identifier, and the tool.

## 2. Technical Internals: What Each Type Contains

### 2.1 Storage evidence

Storage evidence includes files and metadata on disks, solid-state drives, memory cards, and optical media. It contains documents, images, archives, executables, and the structures that track them. File systems such as NTFS, ext4, and APFS organize this data and record timestamps and permissions.

Storage evidence may include deleted data in unallocated space or slack space. Recovery depends on the medium and the time elapsed. Solid-state drives with TRIM and wear leveling reduce recovery chances. The disk and file system modules cover these structures.

### 2.2 Memory evidence

Memory evidence exists in RAM while a system runs. It includes process lists, process trees, loaded modules, network connections, command history, environment variables, and encryption keys. Volatility 3 is a current framework for memory analysis. Verified plugins include `windows.pslist`, `windows.pstree`, `windows.hashdump`, `linux.pslist`, `linux.pstree`, `linux.bash`, `linux.malfind`, `mac.pslist`, and `mac.ifconfig`.

Memory is volatile. It disappears at power off and changes continuously while the system runs. Acquisition must be planned and documented.

### 2.3 Network evidence

Network evidence includes full packet captures, flow records, and protocol metadata. A packet capture records traffic seen at a point in the network. A flow record summarizes a conversation without payload. Tools such as Wireshark, TShark, tcpdump, Zeek, and Suricata create or parse these records.

Network evidence is limited by capture placement. Traffic that never passes the sensor is not recorded. Encryption hides payload but leaves metadata such as addresses, ports, and timing. The network module covers these limits.

### 2.4 Log evidence

Logs are records of events written by operating systems, applications, and network devices. Common sources include Linux audit records, Windows Event Logs, Sysmon events, web server logs, and firewall logs. Logs depend on configuration. If logging was disabled or rotated, events may be missing.

Time handling is critical. Log timestamps may be local time or Coordinated Universal Time (UTC). Clock drift can shift events. The log module treats these problems.

### 2.5 Application evidence

Applications create their own records. Browsers store history, cookies, and caches. Messaging applications store databases. Editors keep recent-file lists and temporary files. These artifacts are often richer than logs because they reflect user-level actions.

Application artifacts change with versions. A parser built for one version may misread another. Examiners record application name and version when possible.

### 2.6 Mobile evidence

Mobile evidence includes messages, calls, contacts, application data, location records, and backups. Acquisition depends on lock state, operating system version, and encryption. NIST SP 800-101 Rev. 1, May 2014, is the published mobile forensics guide, but it predates modern devices. Treat it as a baseline with limits, not as a complete guide to current phones.

### 2.7 Cloud evidence

Cloud evidence arrives as an export or an application programming interface response. It may include account records, activity logs, files, and sharing settings. The provider controls retention and format. The examiner must describe what was requested and what was received.

## 3. Forensic Analysis: Choosing and Interpreting Types

### 3.1 Observation, interpretation, assumption

Suppose an investigator has a web server log and a packet capture from the same period.

- Observation. The log contains a request line at a recorded time. The capture contains packets with matching addresses.
- Interpretation. The request likely corresponds to the captured conversation.
- Assumption. The request came from a particular person.

The first statement is supported by two sources. The second is a correlation that depends on time and address agreement. The third needs additional evidence. Attribution from an address alone is weak because of network address translation and shared connections.

### 3.2 Which type answers which question

| Question | Best source | Main caveat |
|---|---|---|
| Did a file exist on a system? | Storage evidence | May have been deleted or copied |
| Was a process running? | Memory evidence | Capture is a single moment |
| Did a connection occur? | Network evidence | Sensor may not have seen it |
| Did an event occur on a host? | Log evidence | Logging may be incomplete |
| Did an application record an action? | Application evidence | Format changes with version |
| Did a phone hold a message? | Mobile evidence | Lock state and encryption limits |
| Did a provider hold a record? | Cloud evidence | Retention and export limits |

The table is a starting point. Strong findings usually combine several types.

### 3.3 Alternative explanations and gaps

Every type has gaps. A missing log event may mean no event, disabled logging, rotation, or deletion. A missing packet may mean no capture at that location. A missing file may mean deletion, relocation, or a file system that hides it from the tool. An empty application database may mean the application was never used or that data was cleared.

The examiner should ask what would have been recorded if a proposed explanation were true. If the expected record is absent, that weakens the explanation. If an unexpected record is present, that needs explanation too.

### 3.4 Preservation by type

Preservation steps differ. Storage is imaged with a write blocker. Memory is captured with a tool that records its own footprint. Network captures are stored with their capture filters and time base. Logs are exported with configuration details. Cloud records are requested through documented channels. Whatever the type, the original source is preserved and analysis occurs on copies or exports with recorded provenance.

> [!important]+ Integrity rule across types
>
> A hash supports integrity for a file or image. For a live capture or a provider export, also record the method, tool version, time, and operator. A hash alone cannot describe how the evidence was obtained.

## 4. Practical Implementation: A Type Inventory Script

### 4.1 Objective

Build a small inventory that classifies synthetic evidence items by type and records basic attributes. This teaches disciplined labeling.

### 4.2 Dependencies

Python 3 standard library. Disposable working directory. No evidence is read from real systems.

### 4.3 Code

```python
from __future__ import annotations

from dataclasses import dataclass


@dataclass(frozen=True)
class Item:
    item_id: str
    source_type: str
    artifact: str
    volatility: str


ITEMS = [
    Item("E-001", "storage", "document file", "non-volatile"),
    Item("E-002", "memory", "process list", "volatile"),
    Item("E-003", "network", "packet capture", "volatile unless saved"),
    Item("E-004", "log", "login event", "retention limited"),
    Item("E-005", "application", "browser history", "prune possible"),
    Item("E-006", "mobile", "message database", "lock dependent"),
    Item("E-007", "cloud", "provider export", "retention dependent"),
]


def table(items: list[Item]) -> str:
    header = "id | type | artifact | volatility"
    rows = [f"{i.item_id} | {i.source_type} | {i.artifact} | {i.volatility}" for i in items]
    return "\n".join([header, *rows])


if __name__ == "__main__":
    print(table(ITEMS))
```

Purpose. Produce a readable inventory that forces explicit type and volatility labels.

Structure. A frozen dataclass prevents accidental changes. The `table` function builds a text table. Expected output. A header plus seven rows. Interpretation. Each row is a plan statement, not evidence. It says where an examiner would look and how fragile the source is.

Error handling. No external input. Limitations. The table omits hashes, timestamps, and tool versions. A real inventory needs them. Evidence-integrity implications. Classification supports preservation planning but does not replace records.

Validation status: NOT_TESTED. Not executed in this writing environment.

### 4.4 Shell listing of log files

```bash
find /var/log -maxdepth 2 -type f -name '*.log' -print
```

Purpose. List log files in a typical Linux log directory. Privileges. Some files require elevated rights. Expected output. A list of paths. Interpretation. The list shows potential sources. It does not prove that the logs contain relevant events. Limitations. Rotation may have moved older logs into compressed archives. On a live system, reading files can update access metadata.

## 5. Advanced: Complex Evidence Environments

### 5.1 Correlation across types

Advanced cases combine sources. A memory image can show a process; a packet capture can show its traffic; a log can show a related event; a disk image can show the executable. Correlation increases confidence when independent sources agree. When they disagree, the examiner investigates clock drift, incomplete capture, or separate events that look similar.

### 5.2 Automation and normalization

Scripts parse many sources and normalize timestamps to Coordinated Universal Time (UTC). Normalization must record the original timezone and any drift estimate. Automated classification can mislabel files. A human should review the results.

### 5.3 Encrypted and cloud sources

Encryption hides content in storage, memory, and network evidence. Metadata may remain. Cloud exports may not include deleted items. Reports must say which layer was accessible and which was not.

### 5.4 Anti-forensic indicators

Cleared logs, truncated captures, and removed application databases may indicate deliberate action. They may also indicate routine cleanup. The examiner treats them as signs to investigate, not conclusions.

## 6. Common Mistakes and Misconceptions

- Assuming one type is enough to answer a question.
- Treating a flow record as if it contained payload.
- Ignoring log rotation and retention.
- Using an application parser without checking the version.
- Assuming a phone can be acquired in the same way regardless of lock state.
- Forgetting that a cloud export is shaped by the provider.

## 7. Relationship to Other Notes

[[Digital-Evidence]] defines evidence. [[Volatile-vs-Non-Volatile-Evidence]] splits types by fragility. [[Digital-Forensic-Investigation-Lifecycle]] places them in the workflow. [[Limitations-of-Digital-Forensics]] explains what each type cannot show. Later modules cover each type in depth.

## 8. Summary

Digital evidence comes from storage, memory, networks, logs, applications, mobile devices, and cloud services. Each type has different artifacts, fragility, and limits. Plan collection by type, preserve each with the correct method, and interpret findings through correlation rather than isolation. Always state what a type can and cannot prove.

## 9. Worked Scenario: Choosing Types for a Question

### 9.1 The question

A training scenario asks whether a specific command was run on a laboratory host during a short window. The examiner has limited time and must choose which evidence types to examine first. All data is synthetic.

The question is deliberately narrow. It does not ask who ran the command. It asks whether the host recorded the command. That framing keeps the analysis within the reach of technical evidence.

### 9.2 Candidate types

The examiner lists candidate sources. A shell history file on disk may contain the command. A process audit log may contain a command line. Memory may hold a shell buffer if the host is still running. A central log server may hold forwarded events. A network capture might show related traffic but is unlikely to show the command text.

Each type has a different fragility and a different chance of containing the answer. The examiner orders them by likely value and fragility. Memory comes first if the host is live, because it will disappear at power off. The audit log comes next because it may be rotated. Disk history is more stable. The network capture is last because it probably cannot answer the question directly.

### 9.3 Collection and notes

The examiner records the system time, timezone, and clock configuration. Memory is captured with a documented tool version. The audit log is exported before any configuration change. The disk is imaged for later examination. Each product receives an identifier and a hash where meaningful.

### 9.4 Observations

- The memory image contains a shell process structure.
- The process audit log contains an event with a command line field.
- The shell history file on disk contains the same text.
- The central server contains no matching event.
- The network capture contains traffic in the same window but no command text.

### 9.5 Interpretations

Three independent sources agree on the command text. That agreement raises support for the claim that the host recorded the command. The central server gap is investigated and traced to a forwarding rule that excluded process events. The gap is therefore a configuration fact, not evidence that the command did not occur.

The network capture cannot answer the question because command text is not present in the recorded protocol. This limitation is stated rather than treated as a contradiction.

### 9.6 Assumptions

The examiner flags assumptions. The clock may be wrong. The memory capture may have missed a short-lived process. The history file may have been written by a different shell session. The audit event may have been generated by an automated tool. None of these assumptions is used as a finding.

### 9.7 Alternative explanations

An automated deployment tool could have run the same command. The command text could have been copied from a script rather than typed. The history file could contain text from an earlier session that was later synchronized. The examiner checks process parentage in the memory image and event metadata in the audit log. These checks reduce but do not eliminate the alternatives.

### 9.8 Finding

The examined host recorded the command text in three sources: memory, audit log, and shell history. The values agree. The data do not identify the person who initiated the command or prove that it completed successfully. The central log gap is explained by forwarding configuration. The network capture did not contain command text.

### 9.9 Lessons

The scenario shows how to choose types. Start with the question, not with a favorite tool. Rank sources by fragility and by the chance that they contain the needed field. Treat agreement across independent types as support. Investigate gaps before calling them absence. State what each type cannot show.

## 10. Self-Check Questions

1. Why is memory examined before disk when the question concerns a running process?
2. A packet capture contains no credential text. Does that prove no credentials were used? Explain.
3. A log file is absent for a given day. List three explanations that do not involve an attacker.
4. Why might an application history row be weaker evidence than an operating system audit event for the same action?
5. What information must be recorded when an examiner receives a cloud export rather than a disk image?
6. How would you decide whether a flow record or a full packet capture is needed to answer a question?

Working through these questions builds the habit of matching evidence type to question. A weak answer usually comes from ignoring the failure mode of the chosen type. A strong answer names what the source can record, what it cannot record, and what would be needed to confirm the finding.

## 11. Final Classification Reminder

A final reminder for classification work: name the source, the artifact, and the limitation in the same sentence. Saying that a browser history entry exists is weaker than saying that a browser history entry from the examined working copy records a path with a value that depends on the application version. Precision at this level prevents most interpretation errors.

## References

- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — National Institute of Standards and Technology. August 2006. Historical guidance. Accessed 2026-11-27.
- [NIST SP 800-101 Rev. 1, Guidelines on Mobile Device Forensics](https://csrc.nist.gov/pubs/sp/800/101/r1/final) — National Institute of Standards and Technology. May 2014. Accessed 2026-11-27.
- [NIST SP 800-92, Guide to Computer Security Log Management](https://csrc.nist.gov/pubs/sp/800/92/final) — National Institute of Standards and Technology. September 2006. Accessed 2026-11-27.
- [Volatility 3 Documentation](https://volatility3.readthedocs.io/en/latest/) — Volatility Foundation. Accessed 2026-11-27.
- [Wireshark Documentation](https://www.wireshark.org/docs/) — Wireshark Foundation. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
