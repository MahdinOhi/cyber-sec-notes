---
title: NIST SP 800-86 Forensics in Incident Response
module: Security Standards and Frameworks
category: NIST
difficulty: advanced
tags:
  - nist
  - sp-800-86
  - forensics
  - incident-response
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://csrc.nist.gov/pubs/sp/800/86/final
---

# NIST SP 800-86 Forensics in Incident Response

> [!info]+ Key idea
>
> NIST SP 800-86 is a 2006 guide that explains how forensic techniques support incident response. It presents an information technology view of forensics and remains useful as historical guidance, but it is not a current authoritative standard for legal evidence handling.

> [!warning]+ Historical guidance
>
> SP 800-86 was published in August 2006 and has no later revision on NIST CSRC as of 2026-11-27. Present it as historical guidance. Do not rely on it alone for courtroom evidence rules or current legal obligations. Consult legal counsel and current forensic standards for real cases.

## Introduction

Incident response asks what happened, how it happened, and what to do next. Answering those questions often requires evidence from systems and networks. Digital forensics is the discipline of collecting, examining, analyzing, and reporting on that evidence.

SP 800-86, titled *Guide to Integrating Forensic Techniques into Incident Response*, was published in August 2006. It was written by NIST and contractor authors. The publication describes forensics from an information technology view rather than a law enforcement view. It was intended to help organizations investigate security incidents and troubleshoot operational problems.

The document explicitly says it is not an all-inclusive step-by-step guide for a digital forensic investigation and is not legal advice. It advises readers to consult management and legal counsel about applicable laws before applying the recommended practices. That caution is still relevant.

This note explains the concepts and process described in SP 800-86, identifies its limitations, and provides a safe synthetic example. It does not reproduce the publication text. The current incident response publication is described in [[24-SP-800-61-Incident-Response]]. Dedicated forensic practice is covered in the `09-Digital-Forensics/` directory of this vault by path reference rather than duplication.

## Why forensics supports incident response

Incident response teams make decisions under time pressure. They must decide whether to isolate a host, which accounts to disable, and whether data was taken. Those decisions are better when based on evidence rather than assumption.

Forensics contributes in four ways. It establishes scope by identifying affected systems and data. It supports root cause analysis by showing how entry occurred. It preserves evidence for possible legal or regulatory use. It produces a defensible timeline that can be reviewed later.

Forensics also has limits. It cannot recover data that was never recorded. Deleted data may be unrecoverable on modern storage systems. Encryption can prevent access without keys. Cloud environments may not expose low-level artefacts. A forensic conclusion should state what the evidence supports and what remains unknown.

## The four-phase forensic process

The publication organizes forensic work into four phases. The phases are similar to those in many forensic models.

```mermaid
flowchart TD
  A["Collection"] --> B["Examination"]
  B --> C["Analysis"]
  C --> D["Reporting"]
  D --> E["Findings returned to incident response"]
  E --> A
```

The diagram shows a loop because findings often require more collection. An analyst who discovers a suspicious file may need to collect additional logs from another system.

### Collection

Collection is the acquisition of data from identified sources. The goal is to obtain complete, unaltered evidence. Investigators document the source, the time, the method, and the person who collected it.

Collection planning matters. Investigators decide which systems to image, which logs to export, and whether to capture volatile data. Volatile data is information that disappears when power is lost, such as running processes and network connections.

Order of volatility is a key concept. More volatile data should be collected first. A typical order places CPU registers and running processes at the highest priority, followed by network connections, memory, file system data, and finally archival media. The exact order depends on the platform.

The publication discusses both live collection and static collection. Live collection captures volatile data while the system runs. Static collection captures storage media after the system is powered down. Each approach has trade-offs. Live collection changes the system state. Static collection loses volatile data.

### Examination

Examination makes collected data visible. Investigators search for relevant artefacts, recover deleted material where possible, and reduce large data sets to manageable subsets.

Examination techniques include keyword searches, file signature analysis, timeline creation, and recovery of deleted files. Investigators must avoid altering the original evidence. Working copies are used so that the original image remains unchanged.

### Analysis

Analysis interprets the examined data. Investigators ask whether artefacts support a hypothesis about the incident. They correlate events from multiple sources to build a timeline.

Analysis should consider alternative explanations. A strange file might be legitimate software rather than malware. A login from an unusual location might be a traveling employee. Good analysis states the competing hypotheses and explains why one is preferred.

### Reporting

Reporting communicates the results. A report should state the question asked, the sources examined, the methods used, the findings, the limitations, and the confidence in each conclusion.

Reports should be readable by both technical and non-technical audiences. Executives need a clear summary. Reviewers need enough detail to reproduce the work.

## Common data sources

The publication identifies several categories of data sources. Each has different value and different limitations.

Files include documents, executables, configuration files, and logs stored on disk. File metadata such as timestamps can be useful. Timestamps can also be altered by an attacker.

Operating systems provide artefacts such as event logs, registry data, scheduled tasks, and account information. These artefacts reveal configuration changes and user activity.

Network traffic provides connection records, DNS queries, and payload data where available. Full packet capture is rarely retained for long periods. Flow records are more common.

Applications provide their own logs and data stores. Web servers, databases, and identity systems often hold the most relevant evidence for an incident.

> [!note]+ Evidence source selection
>
> Do not collect everything by default. Define the question first, then identify the sources likely to answer it. Excessive collection increases cost, storage needs, and privacy risk.

## Chain of custody

Chain of custody is the documented record of who handled evidence, when, and why. It protects the integrity of evidence and supports its admissibility in legal proceedings.

A basic chain of custody record includes a unique evidence identifier, a description, the collector's name, the collection time, the location, a hash value, and every subsequent transfer. Each transfer records the receiving person, the time, and the purpose.

A cryptographic hash is a fixed-length value computed from data. A change to the data produces a different hash. Common hash algorithms include SHA-256. Hashing does not prove that the original data was correct. It proves that the copy has not changed since the hash was recorded.

Storage matters. Evidence should be kept in a controlled location with restricted access and environmental protection. Access should be logged.

## Python evidence hash example

The script below computes a SHA-256 hash for a synthetic evidence file and writes a chain of custody record. It does not modify the source file.

Purpose: demonstrate repeatable hashing and record keeping for a lab exercise.

Prerequisites: Python 3.9 or later. No third-party packages.

Installation: save as `evidence_hash.py`. Create a synthetic text file named `sample_evidence.txt` in the same directory.

```python
# evidence_hash.py
# Illustrative chain of custody helper. Synthetic data only.
# Code validation: NOT_TESTED (not executed).

import hashlib
import json
from datetime import datetime, timezone
from pathlib import Path

def sha256_file(path: Path) -> str:
    """Compute the SHA-256 hash of a file in streaming mode."""
    digest = hashlib.sha256()
    with path.open("rb") as handle:
        for chunk in iter(lambda: handle.read(65536), b""):
            digest.update(chunk)
    return digest.hexdigest()

def make_record(path: Path, collector: str) -> dict:
    """Build a synthetic chain of custody record."""
    return {
        "evidence_id": "EV-SYN-001",
        "file_name": path.name,
        "collector": collector,
        "collected_utc": datetime.now(timezone.utc).isoformat(),
        "sha256": sha256_file(path),
        "notes": "Synthetic lab sample, not real evidence",
    }

if __name__ == "__main__":
    sample = Path("sample_evidence.txt")
    if not sample.exists():
        print("Create sample_evidence.txt first")
    else:
        record = make_record(sample, "lab-student")
        print(json.dumps(record, indent=2))
```

Explanation:

- `sha256_file` reads the file in chunks. Streaming avoids loading large images into memory.
- `make_record` creates a dictionary with an identifier, a collector, a timestamp, and the hash.
- The evidence identifier and collector name are synthetic. Real cases require real identification.
- The script only reads the file. It never writes to the source.

Execution: `python evidence_hash.py` from a directory containing the sample file.

Expected output format: a JSON object containing the evidence identifier, file name, collector, timestamp, SHA-256 value, and a note. The output is illustrative and was not executed.

Error handling: a missing file produces a friendly message. A permission error should be reported to the user. A production tool should log the error.

Security considerations: use this only with synthetic or authorized files. Do not collect real evidence without legal authority and organizational approval.

Limitations: the script records one collection event. A full chain of custody needs every transfer. The timestamp comes from the local clock and may need synchronization.

Testing method: hash the same file twice and confirm identical values. Change one byte and confirm the hash changes.

## Limitations of SP 800-86

The publication is old. It was written before widespread cloud computing, modern endpoint detection platforms, and current encryption practices. Its device examples and operating system references reflect 2006 technology.

The document itself says it is not a complete investigation guide. It presents technologies and potential uses rather than mandatory procedures. Readers should not treat its suggestions as legal requirements.

Evidence law varies by jurisdiction. Rules about collection, privacy, and admissibility change. For real incidents, organizations should work with legal counsel and follow current forensic standards.

> [!warning]+ Authorized environments only
>
> Practice forensic collection only on systems you own or are explicitly authorized to examine. Never image a system belonging to another person or organization without permission.

## Common mistakes

The first mistake is collecting data before defining the question. Unfocused collection wastes time and can expose private data unrelated to the incident.

The second mistake is analyzing the original evidence. Always work from a verified copy so that the original remains unchanged.

The third mistake is omitting timestamps or ownership from evidence records. A hash without context is difficult to use later.

The fourth mistake is treating a hash as proof of authenticity. It proves consistency after collection, not that the source was trustworthy at collection time.

The fifth mistake is ignoring volatile data. Waiting hours before collecting a live system loses memory and connection state.

## Advanced considerations

### Memory analysis

Memory can contain running processes, encryption keys, and network connections that are absent from disk. Acquiring memory is intrusive and changes system state. It should be performed by trained staff under documented procedures.

### Cloud forensics

Cloud providers control much of the underlying infrastructure. Investigators usually rely on provider logs, snapshots, and APIs. Evidence retention windows may be short. Organizations should configure logging before an incident occurs.

### Timeline correlation

A timeline combines events from multiple sources into a common sequence. Clock differences can mislead analysts. Normalize timestamps to a standard time zone and record clock skew where known.

### Relation to current incident response

SP 800-86 is a supporting discipline for incident response. The current incident response publication, [[24-SP-800-61-Incident-Response]], places forensic work inside a broader risk management profile. Findings from forensics should update risk assessments and control selections.

## Historical context and modern limits

SP 800-86 was published in August 2006. That date matters. The document was written before cloud computing became common, before modern endpoint detection platforms, and before widespread full disk encryption.

The publication describes forensics from an information technology view. It presents technologies and possible uses rather than mandatory procedures. It explicitly says it is not a complete investigation guide and is not legal advice. That honesty should be preserved when teaching from it.

A modern reader will notice gaps. The document's discussion of storage media reflects spinning disks rather than solid-state drives. Its discussion of network capture assumes networks that the organization controls. It does not address containers, serverless functions, or provider-managed evidence.

Those gaps do not make the publication useless. The four-phase process is still a useful mental model. The idea of order of volatility still applies. Chain of custody is as important as ever. What changes is the detail of how evidence is obtained.

The right way to use SP 800-86 is as background. Pair it with current incident response guidance, current forensic standards, and legal advice. State clearly when a procedure comes from 2006 and may need adaptation.

## Volatile data and collection order in detail

Volatile data is information that changes or disappears quickly. The general rule is to collect the most volatile data first because collection itself changes the system.

Running processes are highly volatile. They show what software was active at the moment of collection. A malicious process may exist only in memory and leave little trace on disk.

Network connections are also volatile. An established connection to an unknown external address can reveal command and control activity. That information disappears when the connection closes.

Memory contains more than processes. It can hold encryption keys, injected code, and recently used data. Acquiring memory is intrusive and requires care.

File system data is less volatile. Files and metadata persist after power loss. Timestamps can be altered, but the data usually remains.

Archival media is the least volatile. Backups and long-term storage may hold older versions of important files. They are useful for comparison.

The practical implication is that a responder who powers off a system immediately loses information. The decision to isolate a host must weigh the value of volatile data against the need to stop damage. Document the decision either way.

## Working with evidence ethically

Forensic work creates ethical obligations. Evidence may contain personal data about people who are not involved in an incident. Collection should be limited to what is needed for the question being asked.

Authorization is the first requirement. Examine only systems you own or are explicitly authorized to examine. A lab exercise should use synthetic data. Real investigations require a defined legal and organizational basis.

Integrity is the second requirement. Work from copies. Record hashes. Document every transfer. A single undocumented handoff can undermine confidence in the evidence.

Confidentiality is the third requirement. Store evidence in a controlled location. Restrict access. Define retention and deletion rules.

Honesty is the fourth requirement. Analysis should consider alternative explanations. A report should state limitations and uncertainty. An analyst who overstates a conclusion damages the credibility of the whole investigation.

## Questions a reviewer is likely to ask

A reviewer examining a forensic support process will ask the following questions.

What question was the collection intended to answer? The answer should be specific.

Who authorized collection of each source? The answer should reference approval.

How was the order of volatility handled? The answer should explain what was collected first and why.

How is evidence integrity recorded? The answer should include hashes and a custody log.

How were originals protected? The answer should describe working copies.

What limitations are stated in the report? The answer should name missing sources or time gaps.

A process that answers these questions shows discipline. One that cannot answer them may produce interesting analysis that is not defensible.

## A synthetic collection exercise

The following exercise shows the process in a safe setting. It uses only a local virtual machine and synthetic files.

### Scenario

Northwind Labs suspects that a test account on an isolated lab host was misused. The host is a virtual machine with a synthetic text file and a small log file. No real user data is present.

### Plan the question

The question is narrow. Did a process on the lab host access the synthetic file at a specific time? A narrow question limits collection and protects privacy.

### Collect in order of volatility

The responder captures running processes first. Next, the responder captures active network connections. Then the responder exports the relevant log file. Finally, the responder takes a snapshot of the virtual disk. Each artefact receives an evidence identifier and a hash.

### Preserve the originals

The responder does not analyze the original snapshot. A working copy is made. All examination occurs on the copy. The original snapshot remains in a controlled folder.

### Examine and analyze

The responder searches the working copy for the file name and reviews the exported log. A timeline is created from timestamps. The analysis considers an alternative explanation, such as a scheduled backup job.

### Report

The report states the question, the sources, the methods, and the finding. It states that the evidence shows access by a specific process at a specific time. It also states that the log did not capture the full session, so the conclusion is limited.

### Reflect on the process

The exercise shows why the order of volatility matters and why working copies are essential. It also shows how limitations are recorded. The report is honest about what the evidence cannot prove.

> [!warning]+ Keep this exercise local
>
> Do not apply this exercise to a system you do not own. Do not copy real logs or real user files into a training lab. Use only synthetic data.

## Ten practical rules for safe forensic exercises

The following rules are a summary of the safe practice described in this note. They apply to labs and training, not to real investigations.

1. Define the question before collecting anything. A narrow question limits collection and protects privacy.
2. Confirm authorization in writing. Ownership of a system does not always imply authority to collect all data on it.
3. Collect volatile data first. Processes and connections disappear quickly.
4. Record the collector, the time, and the method for every artefact.
5. Compute a hash for each artefact before analysis.
6. Work from copies. Never analyze the original evidence.
7. Store originals in a controlled location with restricted access.
8. Record every transfer in a custody log.
9. Write limitations in the report. State what the evidence does not show.
10. Consider alternative explanations before concluding.

These rules are not unique to SP 800-86. They are common to disciplined forensic practice. The publication's contribution is to connect them to incident response rather than treating forensics as a separate specialty.

A beginner often wants to skip documentation and focus on tools. That is a mistake. A tool can find an artefact. Only documentation makes the finding useful to someone else.

Another beginner mistake is to collect entire disks without a question. Full images consume storage and may include unrelated personal data. Collect what the question requires. Expand collection deliberately if analysis shows a reason.

The final rule is to know when to stop. An investigation that continues without a question becomes a fishing expedition. State the hypothesis, test it, and report the result.

## Study path and next steps

Read the current incident response publication in [[24-SP-800-61-Incident-Response]] first. It explains where forensic work fits today. Then read this note for the historical process. Dedicated forensic practice is in the `09-Digital-Forensics/` directory, referenced by path text.

The risk context is in [[20-SP-800-30-Risk-Assessments]]. Evidence handling also supports control assessment in [[23-SP-800-53A-Assessments]]. Continuous monitoring in [[28-SP-800-137-Continuous-Monitoring]] supplies logs that investigators rely on.

A useful self-check is to list four data sources named in SP 800-86 and state one limitation of each. The answer should mention that timestamps can be altered, that packet capture is rarely retained, and that applications keep their own logs.

A second check is to explain why volatile data is collected first. The answer should describe information that disappears when power is lost.

A third check is to explain what a hash proves and what it does not prove. It proves that a copy has not changed since hashing. It does not prove that the original was authentic at collection.

Finally, explain why this note labels SP 800-86 as historical. The answer should mention the 2006 publication date and the changes in technology since then.

## Final reminder

SP 800-86 remains useful for learning the shape of forensic work. It does not settle legal questions. For any real case, combine current technical practice with advice from legal counsel and with the policies of the organization.

## Summary

SP 800-86 is a historical NIST guide from 2006 that integrates forensic techniques into incident response. It describes collection, examination, analysis, and reporting, and it identifies files, operating systems, network traffic, and applications as evidence sources. It explains volatile data and chain of custody. It remains educational, but readers must not treat it as a current legal or technical authority for real investigations.

## References

- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST CSRC. Accessed 2026-11-27.
- [NIST SP 800-61 Rev. 3, Incident Response Recommendations and Considerations for Cybersecurity Risk Management](https://csrc.nist.gov/pubs/sp/800/61/r3/final) — NIST CSRC. Accessed 2026-11-27.
- [NIST SP 800-61 Rev. 2, Computer Security Incident Handling Guide (withdrawn)](https://csrc.nist.gov/pubs/sp/800/61/r2/final) — NIST CSRC. Accessed 2026-11-27.
- [NIST CSRC Forensics topic page](https://csrc.nist.gov/topics/applications/forensics) — NIST CSRC. Accessed 2026-11-27.
- [NIST Computer Security Incident Response Team](https://csrc.nist.gov/projects/incident-response) — NIST CSRC. Accessed 2026-11-27.
