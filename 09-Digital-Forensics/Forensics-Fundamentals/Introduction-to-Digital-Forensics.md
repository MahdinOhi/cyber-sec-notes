---
title: Introduction to Digital Forensics
aliases:
  - Digital Forensics Basics
  - Forensics Introduction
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

# Introduction to Digital Forensics

> [!info]+ Key idea
>
> Digital forensics is the disciplined process of preserving, examining, and interpreting digital evidence so that findings can be trusted. It applies the scientific method to data and keeps observation separate from interpretation.

Digital forensics answers questions about past events using digital data. A person who practices it is called a digital forensic examiner or investigator. The work matters because digital data now records a large part of human activity. Messages, documents, photographs, financial records, navigation data, and system logs all leave traces. When a dispute, crime, or security incident occurs, those traces may be the best available record of what happened.

The subject is often misunderstood. Some people think forensics means recovering deleted files. Recovery is only one small part. The larger goal is to produce findings that another qualified person can check and that a court or manager can rely on. To reach that goal, the examiner protects the original evidence, works on verified copies, records every step, tests ideas against the data, and states clearly what the data does and does not show.

This note gives the map of the discipline. Later notes in this module fill in each part. Related modules cover custody, collection, disks, file systems, memory, networks, logs, mobile devices, and tools.

## 1. Fundamentals: What the Discipline Is

### 1.1 A working definition

Digital forensics is the application of scientific principles and documented methods to identify, preserve, collect, examine, analyze, and report on digital evidence. The phrase "scientific principles" carries real weight. It means the examiner forms ideas, tests them against observable data, and allows the data to disprove those ideas. It does not mean the examiner starts with a conclusion and searches for supporting fragments.

The definition contains several verbs that are easy to blur. Each one has a distinct meaning in practice:

- Identification decides which data sources may hold relevant information.
- Preservation keeps those sources from changing.
- Collection creates a defensible copy of the data.
- Examination makes the data visible and organizes it.
- Analysis interprets the organized data to answer a question.
- Reporting communicates the findings and their limits.

The distinction between examination and analysis is important and often ignored. Examination answers "what is present." Analysis answers "what does it mean." A tool that lists file names performs examination. A statement that a file was created by a specific process at a specific time is analysis and must be supported. See [[Forensic-Examination-vs-Analysis]] for the detailed treatment.

> [!note]+ Why the verbs matter
>
> Mixing these steps causes errors. If an examiner analyzes data before preserving it, the analysis may change the evidence. If an examiner reports an interpretation as if it were an observation, the reader cannot tell how strong the finding is.

### 1.2 Purpose and importance

Digital forensics serves several purposes at once. It supports criminal investigations by reconstructing events. It supports incident response by determining how a system was compromised and what the attacker touched. It supports civil disputes through electronic discovery. It supports compliance work by showing that records existed at a given time. It supports safety investigations when software or hardware fails.

Each purpose changes the standard of proof and the audience. A police investigation may end in court, where rules of admissibility apply. An internal investigation may end in a human resources decision, where the same data can be interpreted with more flexibility but still needs accuracy. A security incident report may be read by engineers who need speed more than legal perfection. The examiner must know which setting applies before choosing methods.

The growth of the field follows the growth of digital storage. Early cases involved floppy disks and mainframe tapes. Modern cases involve terabyte disks, cloud services, encrypted phones, and volatile memory. The methods have expanded with the data, but the core rule has not changed: protect the original, document the process, and limit conclusions to what the evidence supports.

### 1.3 Core terminology

New learners meet many terms at once. The following list defines the most common ones in plain language. Each term reappears in dedicated notes later in this module.

- Evidence is data or an object that may help answer a question.
- Digital evidence is evidence stored or transmitted in binary form.
- An artifact is a data object created by a process, often as a side effect. A web browser cache file is an artifact of browsing.
- Integrity means the evidence has not changed in an undocumented way.
- Authenticity means the evidence is what it claims to be.
- Reliability means the method or source can be trusted to produce consistent results.
- Relevance means the evidence has a logical connection to the question.
- Admissibility means a court or tribunal permits the evidence to be used.
- Forensic soundness is the overall quality of the process, from collection through reporting.
- A working copy is a verified duplicate used for examination, never the original.
- A hash is a fixed-length value computed from data, used to detect change.

These five evidence qualities deserve special attention. They are treated one by one in [[Evidence-Integrity]], [[Evidence-Authenticity]], [[Evidence-Reliability]], [[Evidence-Relevance]], and [[Evidence-Admissibility]]. A matching hash is often presented as proof of everything, but it is not. It supports integrity only. It says nothing by itself about authenticity or correct collection.

> [!warning]+ Common mistake
>
> Do not treat a matching hash as proof that evidence is genuine. A hash compares two pieces of data. It cannot tell who created the data or whether the collector followed procedure.

### 1.4 A simple example

Imagine a small office where a shared computer was used after hours. The question is whether a specific document was opened during that time. The investigator does not start by guessing. The investigator identifies likely sources: the operating system's recent-file records, the application's own history file, and any audit log that was enabled. Each source is preserved. A copy is made and hashed. The copy is examined with a tool that reads the records. The examiner observes values, then interprets them, then states uncertainty. The final answer might be that the document appears in a recent-file record with a timestamp, but that the timestamp reflects local system time and cannot prove which person was present. That answer is honest and useful. A claim that a named person opened the document would go beyond the data.

## 2. Technical Internals: How Digital Evidence Exists

### 2.1 Data is layered

Digital evidence is never a single flat thing. It exists in layers, and each layer adds meaning and risk. At the lowest level, storage holds bits. Above that, file systems organize bits into files and directories. Above that, applications create records such as databases and logs. Above that, users act through interfaces. An examiner may work at any layer, but must know which layer a statement belongs to.

Consider a text message on a phone. At the storage layer it is bytes in a database page. At the file system layer it is part of a file with metadata. At the application layer it is a message with a sender, recipient, and time. At the user layer it is a conversation. A finding such as "this message was sent" is an application-layer interpretation supported by storage-layer data. If the examiner ignores the layering, errors follow, such as reading a database timestamp as the true time of sending without considering timezone or clock settings.

### 2.2 Volatility changes the plan

Some evidence disappears when power is removed. Random access memory (RAM) holds running processes, network connections, encryption keys, and unsaved data. This is volatile evidence. Data on a disk is non-volatile and survives power loss, but it can still change through normal use. The order of collection therefore matters. Investigators collect the most fragile sources first. This idea is called the order of volatility, and it is described in detail in [[Volatile-vs-Non-Volatile-Evidence]] and in the collection module.

Network captures and system logs sit between these extremes. They may be overwritten by rotation, or they may be stored elsewhere and remain stable. The examiner decides priority based on how quickly each source can change. RFC 3227, an older but still useful guidance document, discusses this ordering.

### 2.3 Copies, images, and derived data

Forensic work depends on careful naming of data products. The following table separates them. Keeping the names distinct prevents contamination.

| Data product | What it is | How it may be used |
|---|---|---|
| Original evidence | The source as first encountered | Preserved, not analyzed directly |
| Forensic image | A bit-for-bit copy of the source | Verified, then used as the basis for copies |
| Verified working copy | A duplicate of the image with a checked hash | Examined and analyzed |
| Derived evidence | Data extracted from a working copy | Examined with its own provenance record |
| Analytical output | Charts, timelines, and reports | Presented as interpretation, not raw evidence |

A forensic image captures every sector, including unused space. A logical copy captures only selected files. The choice affects what can be recovered later. If an examiner makes only a logical copy and later needs deleted data, the opportunity is lost. The collection module covers acquisition methods in depth.

### 2.4 Tool behavior and its limits

Every forensic tool transforms data. A parser reads bytes and produces a view. A viewer decodes a format and renders it. A timeline tool sorts timestamps into order. Each transformation can introduce assumptions. A tool may ignore a field it does not understand, may apply a default timezone, or may follow only one of several possible record structures.

Because of this, the examiner must record the tool name and version. A result produced by one version may differ from another. A tool that is maintained today may be obsolete tomorrow. The tools module distinguishes current tools from historical ones. In this module the practical examples use simple, stable commands so that the focus stays on method rather than on a particular product.

## 3. Forensic Analysis: Observation, Interpretation, Assumption

### 3.1 The three buckets

Good forensic writing separates three kinds of statement. This habit is the single most important skill in the discipline.

- Observation is a fact directly visible in the data. "The file record contains the value 2026-11-20 14:32:10 in the modification field" is an observation.
- Interpretation is a meaning inferred from observations. "The file was modified during the afternoon" is an interpretation.
- Assumption is something taken as true without direct support. "The user was at the keyboard" is an assumption unless other evidence supports it.

An examiner may use assumptions, but must label them. Unlabeled assumptions are the main source of overclaiming. In reports, a short section that lists assumptions makes the reasoning transparent. See [[Forensic-Hypothesis-Development]] for the method of turning ideas into tests.

### 3.2 Alternative explanations

A single artifact usually supports more than one story. A file with a recent modification time may have been edited by a person, by a background service, by a synchronization tool, or by an operating system update. A network connection to an unfamiliar address may be legitimate software, a malicious process, or a misconfigured service.

The examiner's job is not to pick the most exciting explanation. It is to compare explanations against the available data and say which ones remain possible. This practice is sometimes called abductive reasoning or inference to the best explanation. It is central to forensic soundness, which is covered in [[Forensic-Soundness]]. A finding is stronger when the examiner has actively looked for explanations that would disprove it.

### 3.3 Correlation across sources

One source rarely proves a claim. Correlating independent sources raises confidence. A recent-file entry gains weight if an application log records the same document at the same second and a memory image shows the application running. Each source has its own failure modes. A timestamp may reflect a wrong clock. A log may be incomplete. Correlation does not remove those limits, but it exposes them.

> [!important]+ Forensic limitation
>
> Timestamps do not prove that a person acted. They record what a system recorded, in that system's timezone, with that system's clock accuracy. Clock drift, manual changes, and timezone conversion can move them. Always state these limits.

### 3.4 What cannot be concluded

Digital forensics has hard limits. It cannot recover data that was never recorded. It cannot reliably read data that has been strongly encrypted without a key. It cannot identify a person from a device alone. It cannot prove intent from a file's existence. It cannot reconstruct events that left no trace. Stating these limits is not weakness. It is what makes the work trustworthy. A full discussion appears in [[Limitations-of-Digital-Forensics]].

## 4. Practical Implementation: A First Read-Only Workflow

### 4.1 Objective and environment

This example builds a tiny evidence inventory for a synthetic text file. It uses only the shell and standard utilities. The goal is to demonstrate observation and documentation, not to perform a real acquisition. The input file is created inside a disposable lab directory. No original evidence is touched.

### 4.2 Dependencies and installation

The commands require a Linux or macOS shell with `shasum` or `sha256sum`, and Python 3 for the manifest script. On most Linux distributions no installation is needed. On Windows, PowerShell's `Get-FileHash` provides the same function. Verify versions before relying on results.

### 4.3 Commands with explanation

```bash
mkdir -p ~/forensics-lab/case-001/evidence ~/forensics-lab/case-001/work
printf 'synthetic sample content\n' > ~/forensics-lab/case-001/evidence/sample.txt
sha256sum ~/forensics-lab/case-001/evidence/sample.txt
```

Purpose. The first line creates separate evidence and work directories. The second creates a synthetic sample. The third computes a SHA-256 value.

Syntax and flags. `mkdir -p` creates parent directories without error if they exist. `sha256sum` takes one or more file paths and prints a hexadecimal digest followed by the path. No special privileges are required for files the user owns.

Expected output. One line containing a 64-character hexadecimal digest and the full path. Interpretation. This value is a baseline for later comparison. It does not prove the file is genuine. It only allows change detection.

Errors and limits. If `sha256sum` is missing, use `shasum -a 256` on macOS. If the file changes between two hash runs, the digests differ and the examiner must stop and document the change.

### 4.4 A small manifest script

```python
from __future__ import annotations

import hashlib
from datetime import datetime, timezone
from pathlib import Path

EVIDENCE = Path.home() / "forensics-lab" / "case-001" / "evidence"
OUTPUT = Path.home() / "forensics-lab" / "case-001" / "work" / "manifest.txt"


def sha256_file(path: Path) -> str:
    digest = hashlib.sha256()
    with path.open("rb") as handle:
        for chunk in iter(lambda: handle.read(65536), b""):
            digest.update(chunk)
    return digest.hexdigest()


def main() -> None:
    rows = []
    for path in sorted(EVIDENCE.iterdir()):
        if path.is_file():
            rows.append(f"{path.name}\t{sha256_file(path)}")
    stamp = datetime.now(timezone.utc).isoformat()
    OUTPUT.write_text(f"generated_utc={stamp}\n" + "\n".join(rows) + "\n")


if __name__ == "__main__":
    main()
```

Objective. Produce a simple manifest that records file names and hashes with a generation time in Coordinated Universal Time (UTC).

Dependencies. Python 3 standard library only. Structure. `sha256_file` streams the file in 64 kilobyte chunks, so memory use stays low even for large files. `main` walks the evidence directory, computes each digest, and writes a text manifest into the separate work directory.

Execution. Run `python3 manifest.py` from any directory. Expected output is a file named `manifest.txt` containing a UTC timestamp and one tab-separated row per file. Interpretation. Each row is an observation. The claim that the manifest is complete is an interpretation that depends on the directory being fully readable.

Error handling. If a file cannot be opened, the script raises an exception and stops. In real work, catch the error, record it, and continue only with a documented exception. Evidence-integrity implications. The script reads files only. It never writes into the evidence directory. Limitations. It records no chain of custody, no tool version, and no timezone of the source system. A real manifest needs those fields.

Validation status: NOT_TESTED. The code above has not been executed in this writing environment. Output shown is described, not captured.

## 5. Advanced: Where the Discipline Is Moving

### 5.1 Scale and automation

Modern cases can involve hundreds of disks or cloud exports measured in terabytes. Manual examination cannot keep pace. Examiners use scripts to parse many images, normalize timestamps, and flag unusual records. Automation must preserve the same documentation as manual work. A script is a tool and needs a version, input list, and log. Deterministic output matters: running the same script on the same input should produce the same result.

### 5.2 Cross-source correlation

Advanced work joins disk, memory, network, and log evidence into a single timeline. Each source uses a different clock and a different notion of time. Normalizing to UTC is necessary but not sufficient. Clock drift must be estimated using known reference events. Correlation often reveals gaps, and gaps are findings in themselves. The log and network modules develop these methods.

### 5.3 Encryption and cloud evidence

Encryption changes what forensics can answer. With a key, an examiner can read plaintext. Without a key, only metadata may remain. Cloud services add another boundary. The examiner often receives exported records rather than a disk image, so the provider's export process becomes part of the evidence chain. Jurisdiction and terms of service also matter. These topics appear in the disk, mobile, and collection modules.

### 5.4 Anti-forensic indicators

Some actors try to reduce traces. They clear logs, overwrite files, change timestamps, or use encryption. Examiners look for the side effects of those actions, such as gaps in logs, inconsistent metadata, or tools left on disk. The presence of an anti-forensic action is an interpretation, not a certainty. A missing log may result from a configuration error instead.

### 5.5 Research and professional practice

The field maintains standards and best-practice documents from organizations such as the Scientific Working Group on Digital Evidence (SWGDE) and the European Network of Forensic Science Institutes (ENFSI). NIST SP 800-86, published in August 2006, is still listed as final but is old. Treat it as historical guidance that explains how forensic techniques fit into incident response, not as a current statement of best practice. Newer specialist guides and laboratory procedures take precedence where they apply.

## 6. Common Mistakes and Misconceptions

- Believing that a hash proves authenticity. It proves only that two data sets match at the byte level.
- Analyzing original evidence. Always analyze a verified working copy.
- Reporting an assumption as a fact. Label assumptions and list alternatives.
- Ignoring timezone and clock drift. State how time was handled.
- Using one tool's output without understanding its assumptions. Record tool name and version.
- Claiming that a timestamp identifies a person. It records a system event, not a person.
- Forgetting to record failures. A failed acquisition is a finding and must be documented.

## 7. How This Note Fits the Module

The module begins with principles and evidence quality. [[Digital-Forensic-Investigation-Lifecycle]] shows the phases in order. [[Forensic-Soundness]] explains what makes a process defensible. [[Scientific-Method-in-Digital-Investigations]] and [[Forensic-Hypothesis-Development]] explain how to test ideas. The evidence quality notes define integrity, authenticity, reliability, relevance, and admissibility. [[Forensic-Examination-vs-Analysis]] separates the two activities, [[Forensic-Reporting]] covers communication, and [[Limitations-of-Digital-Forensics]] collects the boundaries. The four labs at the end let the reader practise planning, identifying sources, forming hypotheses, and building an inventory.

## 8. Summary

Digital forensics turns digital data into findings that can be checked. Its strength comes from method, not from tools. Preserve the original, work on verified copies, document every action, test competing explanations, and write findings with explicit limits. Keep observation, interpretation, and assumption in separate columns of the mind. That discipline protects the investigator, the subject of the investigation, and the person who reads the report.

## References

- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — National Institute of Standards and Technology. August 2006. Historical guidance. Accessed 2026-11-27.
- [NIST SP 800-61 Rev. 2, Computer Security Incident Handling Guide](https://csrc.nist.gov/pubs/sp/800/61/r2/final) — National Institute of Standards and Technology. August 2012. Accessed 2026-11-27.
- [RFC 3227, Guidelines for Evidence Collection and Archiving](https://www.rfc-editor.org/rfc/rfc3227) — Internet Engineering Task Force. February 2002. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [ENFSI](https://enfsi.eu/) — European Network of Forensic Science Institutes. Accessed 2026-11-27.
- [DFRWS](https://dfrws.org/) — Digital Forensics Research Workshop. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
