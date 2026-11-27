---
title: Volatile vs Non-Volatile Evidence
aliases:
  - Volatile and Non-Volatile Evidence
  - Order of Volatility Basics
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

# Volatile vs Non-Volatile Evidence

> [!info]+ Key idea
>
> Volatile evidence disappears when power is removed or when time passes; non-volatile evidence survives on storage. Collection priority follows fragility: capture the most fragile sources first, while documenting every change the collection itself causes.

A running computer holds information that will never be written to disk. A disk holds information that may remain for years. The difference decides what an examiner collects first. If the machine is powered off before memory is captured, those running details are gone. If the disk is imaged carelessly, stable evidence may be altered. This note explains the split and the practical rule that follows.

## 1. Fundamentals: The Two Categories

### 1.1 Definitions

Volatile evidence is data that requires power or continuous activity to exist. Random access memory (RAM) is the main example. It holds running processes, open network connections, encryption keys, unsaved documents, and command history. When power is removed, the data fades. Some contents may persist briefly, but reliance on that is unsafe.

Non-volatile evidence is data that persists without power. Files on a hard disk drive, solid-state drive, memory card, or optical disc are non-volatile. So are many logs once written to storage. Non-volatile does not mean permanent. Files can be deleted, overwritten, rotated, or encrypted.

A third, middle group is often useful. Network captures, flow records, and remote logs may be stable once saved but may exist only briefly at their source. They are not memory, and they are not local storage. Treating them as a separate category improves planning.

### 1.2 Examples by category

| Volatile | Middle group | Non-volatile |
|---|---|---|
| Running process list | Packet capture buffer | Saved disk image |
| Network connections in memory | Router flow cache | Log file on disk |
| Encryption keys in RAM | Un-exported cloud record | Document on solid-state drive |
| Unsaved editor buffer | Volatile device table | Backup tape |
| Shell command history in memory | Live response output | Application database |

The table shows that the same kind of information can appear in different categories at different times. A connection exists in memory while active, may appear in a flow record, and may later appear in a log file on disk.

### 1.3 The order of volatility

The order of volatility is a priority list for collection. The most fragile sources are collected first. A common order is:

1. CPU registers and cache contents, which change constantly.
2. Memory contents, including process and network state.
3. Network connections and routing tables.
4. System logs and process information that may be overwritten.
5. File systems and other stored data.
6. Archived media and remote backups.

The exact order depends on the case. RFC 3227, published in 2002, discusses this principle for evidence collection and archiving. It is old guidance but the underlying logic remains useful.

> [!note]+ A planning question
>
> Ask what will be lost if the system is powered off now. Anything on that list belongs near the front of the collection plan.

### 1.4 Diagram of volatility

```mermaid
flowchart TD
  A["Most fragile: CPU state"] --> B["Memory contents"]
  B --> C["Network state"]
  C --> D["Live logs and process data"]
  D --> E["Stored file systems"]
  E --> F["Archived and remote records"]
```

The diagram reads from most fragile to most stable. An arrow means "collect this after the previous source when both are needed." It does not mean that later sources are unimportant.

## 2. Technical Internals: Why Volatility Happens

### 2.1 Memory behavior

Dynamic random access memory stores each bit as a charge in a capacitor. The charge leaks and must be refreshed continuously. Power loss stops the refresh, so contents decay. Modern memory may retain patterns for seconds or minutes in cold conditions, but this is not a reliable collection method. Examiners capture memory while the system runs.

Memory contains structures that operating systems maintain. On Windows and Linux these include process lists, process trees, loaded modules, and network sockets. Volatility 3 reads these structures from an image. Verified plugins include `windows.pslist`, `windows.pstree`, `windows.hashdump`, `linux.pslist`, `linux.pstree`, `linux.bash`, `linux.malfind`, `mac.pslist`, and `mac.ifconfig`. The tool uses memory layers, symbol tables, and translation layers to locate data.

### 2.2 Storage behavior

Storage devices keep bits without power. Hard disk drives use magnetic states. Solid-state drives use flash cells controlled by a controller. Logically deleted data may remain until the space is reused. On solid-state drives, TRIM and wear leveling can make deleted data unrecoverable sooner than on magnetic disks.

Because storage persists, examiners can image it after memory collection. The image is usually bit-for-bit, meaning every sector is copied, including unused space. A write blocker prevents the source from receiving write commands during imaging.

### 2.3 The cost of collection

Live collection changes the system. A memory acquisition tool occupies memory, creates processes, and may write temporary files. This is called the footprint of the tool. The change is usually small and acceptable, but it must be recorded. An examiner records tool name, version, start and end time, and observed effects.

Dead acquisition, performed after power off, avoids these changes but loses volatile data. The choice is a trade-off, not a right answer. The surrounding modules treat acquisition methods in detail.

### 2.4 Time as a source of loss

Even non-volatile data changes over time. Logs rotate. Applications clean caches. Synchronization tools overwrite files. A cloud provider may apply retention limits. Volatility is therefore not only about power. It is also about the time until a source is overwritten.

## 3. Forensic Analysis: Reasoning About Fragile Evidence

### 3.1 Observation, interpretation, assumption

A memory image shows an open network connection to a remote address at the moment of capture.

- Observation. The memory artifact records a connection structure with that address.
- Interpretation. The system had an established connection at capture time.
- Assumption. A particular application created the connection.

The third statement needs process correlation. Even the second depends on the parser correctly interpreting the structure. Volatility 3 requires matching symbol tables, and a wrong symbol table can produce wrong results. The examiner records the profile or symbol source.

### 3.2 What volatile evidence supports

Memory can support strong statements about the state of a system at a specific moment. It can show which processes ran, which modules were loaded, which connections existed, and what command lines were present. It can reveal encryption keys that allow storage decryption. It cannot show what happened before capture unless the data remains in memory structures.

### 3.3 What volatile evidence cannot support

A memory image is a snapshot. It cannot prove that a process ran continuously. It cannot prove who sat at the keyboard. It cannot show actions that occurred after capture. It may contain stale data left by terminated processes. Alternative explanations must be considered.

### 3.4 Non-volatile evidence limits

Stored data can be copied and hashed, which makes it attractive. But it may be incomplete. Deleted files may be gone. Logs may be missing. Timestamps reflect recorded system values. Strong findings combine stored evidence with volatile evidence where possible.

> [!important]+ Time and attribution
>
> Never claim that a timestamp proves when a person acted. State the timezone, the clock source, and any drift estimate. Attribution to a person needs more than a file or connection record.

## 4. Practical Implementation: Planning a Volatile Capture

### 4.1 Objective

Write a collection plan for a synthetic scenario. The plan demonstrates priority ordering without executing any acquisition on a real system.

### 4.2 Environment

A lab virtual machine that the reader owns. No production system is used. Commands below are illustrative and must be adapted with authorization.

### 4.3 A sample plan in structured text

```text
case: SYN-2026-001
authorization: lab virtual machine owned by the examiner
priority_1: record system time, timezone, and clock source
priority_2: capture volatile memory with a documented tool and version
priority_3: record live network connections and process list
priority_4: export current logs with configuration details
priority_5: power off and acquire bit-for-bit disk image with write blocker
priority_6: verify image hash and create a working copy
record: tool names, versions, start and end times, operator, hashes
handling: preserve original evidence; analyze only the verified working copy
```

Purpose. Convert the order of volatility into an executable checklist.

Structure. Priorities follow fragility. The final two lines enforce documentation and working-copy separation. Expected output. A written plan, not a tool result. Interpretation. The plan is a hypothesis about what must be collected. It should be revised if the scenario changes.

Limitations. The plan contains no real hashes or tool versions. Fill those during execution. Evidence-integrity implications. Recording time settings before capture prevents later confusion about timestamps.

### 4.4 A read-only time check

```bash
date -u +'%Y-%m-%dT%H:%M:%SZ'
timedatectl status
```

Purpose. Record Coordinated Universal Time (UTC) and the system's time configuration. `date -u` prints UTC. `timedatectl` shows timezone and synchronization status on many Linux systems.

Expected output. A UTC timestamp and a status block. Interpretation. These values describe the system clock at the start of collection. They do not prove the clock is accurate. Errors. `timedatectl` is absent on some systems. Limitations. If the clock was wrong, all timestamps from the system may be shifted.

### 4.5 Memory artifact inspection example

```bash
vol -f memory.raw windows.pslist
```

Purpose. List processes from a memory image with Volatility 3. Dependencies. Volatility 3 and matching symbol tables. Privileges. Read access to the image only.

Expected output. A table of process identifiers, parent identifiers, image names, and timestamps. Interpretation. Each row is a parsed structure from the image. It describes state at capture time. Errors. A missing or wrong symbol table causes parsing failures. Limitations. Plugin names are version-specific. Do not assume a Volatility 2 plugin exists in Volatility 3.

Validation status: NOT_TESTED. Commands were not executed in this writing environment. Output is described, not captured.

## 5. Advanced: Fragile Evidence at Scale

### 5.1 Multiple systems

When many systems are involved, collection teams work in parallel. Each team follows the same priority order and uses the same recording template. Time synchronization across systems becomes critical. A central log server may provide a more reliable clock than individual hosts.

### 5.2 Encrypted systems

Encryption raises the value of memory. Keys may exist in RAM even when storage is encrypted. Losing memory can mean losing access to all stored data. Lock state and operating system version affect what is possible. The mobile module explains these limits.

### 5.3 Cloud and remote evidence

Remote services have their own volatility. An ephemeral container may vanish in minutes. Provider logs may rotate on a fixed schedule. The examiner requests preservation quickly and records the request time. There is no local memory to capture.

### 5.4 Tool footprint and documentation

Advanced practice measures the tool's footprint where feasible. A small, recorded change is defensible. An undocumented change is not. The collection module treats this in depth.

## 6. Common Mistakes and Misconceptions

- Powering off a running system before capturing memory.
- Assuming solid-state deleted data lasts as long as magnetic disk data.
- Treating a memory snapshot as a full history of a process.
- Forgetting to record timezone and clock settings.
- Using a plugin name from an older tool version.
- Believing that a hash of a memory image proves correct acquisition.

## 7. Relationship to Other Notes

[[Types-of-Digital-Evidence]] classifies evidence by source. [[Digital-Evidence-Characteristics]] explains mutability and context. [[Digital-Forensic-Investigation-Lifecycle]] places collection in the workflow. [[Digital-Evidence-Preservation]] and the collection module cover acquisition methods and write blockers. [[Limitations-of-Digital-Forensics]] collects the boundaries.

## 8. Summary

Volatile evidence vanishes; non-volatile evidence persists but still changes. Collect in order of fragility, starting with memory and network state before stored data. Record every tool, version, time, and change. Analyze copies, never originals. State the limits of a snapshot and never turn a timestamp into a claim about a person.

## 9. Worked Scenario: Two Responses, Two Outcomes

### 9.1 The same incident twice

A training exercise presents the same synthetic incident to two teams. A workstation shows an unfamiliar process. One team powers it off immediately and images the disk. The other team captures memory before isolation and then images the disk. Both teams answer the same question: was the unfamiliar process running, and what connections did it have?

The comparison shows why the order of volatility matters in practice.

### 9.2 Team A: power off first

Team A records the time and then disconnects power. The disk is imaged with a write blocker and verified by hash. The examiner finds an executable file with an unfamiliar name and a log entry that mentions a process start. The disk image is clean and well documented.

The finding is limited. The executable exists, which is an observation. The log entry suggests a process start, which is an interpretation. The team cannot say what connections the process had, because that information existed only in memory. They cannot say whether the process was still running at the time of shutdown. The report states that volatile evidence was not captured.

### 9.3 Team B: memory first

Team B records time, timezone, and clock status. A memory image is captured with a documented tool version. The team notes the tool's footprint, then isolates the host and images the disk. The examiner uses Volatility 3 with matching symbol tables and verified plugins such as `windows.pslist` and `windows.pstree` to list processes and their parent relationships.

Observation. The memory image contains a process object with the unfamiliar name and a recorded parent. Interpretation. The process existed at capture time and had that parent. Assumption. The process was malicious. The team does not make the third statement without further evidence.

### 9.4 Connections and correlation

Team B also examines network structures in memory with a documented plugin. An open connection is recorded with a remote address. The disk image contains an executable whose hash matches the process path in memory. The log entry found by Team A also exists here. Correlation across memory, disk, and log raises support for the statement that this process ran during the window.

### 9.5 Alternative explanations

Both teams consider alternatives. The process may be legitimate software with an unusual name. It may have been started by a management tool. It may have been a short-lived child of a service. Team B can test these using parent relationships and connection metadata. Team A cannot, because those structures were lost. The difference is not skill. It is the order of collection.

### 9.6 Time handling

Both teams convert local timestamps to Coordinated Universal Time (UTC) and record the source timezone. Team A notes that clock accuracy was not verified. Team B records the same limitation. Neither team claims that a timestamp proves a person's action. This consistency shows that good reasoning applies regardless of which evidence was captured.

### 9.7 Findings compared

Team A reports the existence of a file and a log entry, with the explicit limit that no memory was captured. Team B reports a running process, its parent, and a connection, with the explicit limit that the capture is a single moment. Team B's finding is stronger about state at a moment. Team A's finding is still honest and useful for the question it can answer.

### 9.8 Trade-offs

Capturing memory took several minutes. During that time, the workstation remained connected. If the incident had involved active destruction of data, the delay might have been unacceptable. The playbook would then have allowed isolation first, with the decision recorded. Readiness means deciding this in advance, not improvising under pressure.

### 9.9 Lessons

Volatile evidence disappears. Non-volatile evidence persists but may be incomplete. Collection order determines which questions can be answered. Capture memory before power off when the situation allows. Record tool versions, times, timezones, and any footprint. Analyze working copies. State the limits of a snapshot and never turn a timestamp into a claim about a person.

## 10. Volatility Self-Check

1. List three artifacts that disappear at power off.
2. Why is a saved packet capture not as fragile as a live network connection?
3. What is the trade-off when capturing memory during an active incident?
4. Why do solid-state drives reduce the window for deleted-file recovery?
5. What must be recorded alongside a memory image hash?
6. Why is a memory snapshot not a process history?

Process objects, connection structures, and encryption keys in memory disappear at power off. A saved capture is stable once written, while a live connection continues to change and may vanish. Capturing memory takes time and changes the system slightly, so the footprint and decision must be recorded. Solid-state drives use TRIM and wear leveling, which can discard deleted data quickly. A memory hash should be accompanied by tool name and version, start and end time, operator, timezone, and observed effects. A snapshot shows state at one moment; it does not show what happened before or after.

### 10.1 Closing point

Order of collection is a practical expression of respect for evidence. Take what vanishes first, document what you changed, and analyze only verified copies. The rest is interpretation.

## References

- [RFC 3227, Guidelines for Evidence Collection and Archiving](https://www.rfc-editor.org/rfc/rfc3227) — Internet Engineering Task Force. February 2002. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — National Institute of Standards and Technology. August 2006. Historical guidance. Accessed 2026-11-27.
- [Volatility 3 Documentation](https://volatility3.readthedocs.io/en/latest/) — Volatility Foundation. Accessed 2026-11-27.
- [NIST SP 800-61 Rev. 2, Computer Security Incident Handling Guide](https://csrc.nist.gov/pubs/sp/800/61/r2/final) — National Institute of Standards and Technology. August 2012. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [ENFSI](https://enfsi.eu/) — European Network of Forensic Science Institutes. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
