---
title: Autopsy-Mobile-Artifacts
aliases:
  - Autopsy Mobile Ingest Modules
  - Autopsy Android and iOS Artefacts
tags:
  - digital-forensics
  - mobile-forensics
  - tool
  - autopsy
  - artifact-parser
type: tool
category: mobile-forensics
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Autopsy-Mobile-Artifacts

> [!info]+ Key idea
>
> Autopsy processes mobile artefacts through ingest modules that read extracted file trees and databases from Android and iOS devices. In forensics it provides a graphical case workflow, but the evidence available is limited by the acquisition method and by the modules installed.

## 1. Fundamentals

### Definition and purpose

Autopsy is a graphical digital forensic platform built on The Sleuth Kit. This note covers its mobile artefact handling rather than its general disk workflow, which is described in [[Autopsy]]. Autopsy ingest modules can process Android and iOS extractions, including SQLite databases, plist files, browser artefacts, call logs, messages, and location data.

The purpose is to integrate mobile evidence into the same case environment as disk evidence. An examiner can add an extracted Android file system or an iOS backup as a data source, run ingest modules, and review results alongside filesystem artefacts from a computer. That integration supports cross-source correlation.

Autopsy is not an acquisition tool for locked modern phones. It consumes data acquired by other methods. The acquisition record determines what can be analysed. See [[Mobile-Evidence-Acquisition]].

### Why the tool exists

Mobile artefacts often need to be read beside computer artefacts. A chat message on a phone may relate to a browser download on a laptop. Keeping the two analyses in separate tools makes correlation harder. Autopsy brings them into one case database with one reporting interface.

The platform also provides a structured process: add a data source, choose ingest modules, review results, tag artefacts, and generate a report. That structure helps a beginner learn the forensic workflow. It also creates derived records that must be preserved with the case.

### Terminology defined at first use

- Ingest module: a plugin that processes a data source during ingestion and creates artefacts or reports.
- Data source: a disk image, a folder, or an extraction added to an Autopsy case.
- Artefact: a structured result produced by a module, such as a call record or browser entry.
- Blackboard artefact: Autopsy's internal representation of an artefact that can be displayed and reported.
- SQLite: an embedded database format common in mobile apps. See [[SQLite-Forensics]].
- Plist: an Apple property list file used for structured data.
- Working copy: a verified duplicate of evidence. See [[Original-vs-Forensic-Image-vs-Working-Copy]].

### Supported operating systems and evidence formats

Autopsy runs on Windows, Linux, and macOS through supported installers. It ingests disk images, local disks, and logical folders. Mobile support comes from modules and from the structure of the added data source.

| Data source | Typical acquisition | Autopsy use |
|---|---|---|
| Android file-system folder | File-system acquisition or image export | Add as a logical directory data source |
| Android image | Physical or logical image where supported | Add as an image data source |
| iOS backup folder | iTunes or Finder backup | Add as a logical directory; modules parse plists and databases |
| iOS file-system extraction | Jailbroken or supported method | Add as a logical directory or image |
| SQLite databases alone | Extracted files | Add as a folder and run database modules |

Coverage depends on module versions. Verify current module lists in the official documentation before planning a case.

### A simple example

An examiner acquires a logical extraction from an authorised Android test device. They create an Autopsy case, add the extraction folder as a data source, and select ingest modules for Android artefacts and SQLite databases. After ingestion, they review call records in the artefact tree, open a message artefact, and verify it against the source database with [[SQLite-Browser]]. The report is generated from tagged artefacts.

## 2. Technical internals

### Architecture and components

Autopsy combines a case database, ingest pipeline, and artefact viewer. The diagram shows the mobile path.

```mermaid
flowchart TD
  A["Mobile extraction working copy"] --> B["Add data source"]
  B --> C["Case database"]
  C --> D["Ingest module pipeline"]
  D --> E["File and database parsers"]
  E --> F["Blackboard artefacts"]
  F --> G["Artefact tree and viewer"]
  G --> H["Tagging and comments"]
  H --> I["Generated report"]
  D --> J["Ingest logs"]
```

The data source is registered in the case database. Ingest modules parse files and produce blackboard artefacts. The viewer displays them. Analyst tags and comments are stored in the case database. Ingest logs record module activity and errors.

### Ingest modules and artefact types

Modules process different artefact families. Common categories include Android calls, messages, contacts, browser history, Wi-Fi, and location data; iOS calls, messages, contacts, Safari, and backups; and generic SQLite and plist parsing. Exact module availability changes by release and by installed plugins.

A module reads files from the data source and creates artefacts with typed fields. The artefact viewer then displays those fields. This is useful because it gives consistent names to values from many apps. But the names are derived by the module. Always link back to the source file and offset or row where possible.

### Installation and dependencies

Install Autopsy from the official site. It bundles The Sleuth Kit and Java components needed for ingest. Additional modules may be installed separately. Record the Autopsy version and the list of installed ingest modules for each case.

Dependencies matter because mobile parsing often uses external libraries for SQLite, plist, and image formats. A missing library can cause a module to skip artefacts. Read ingest logs.

### Interface

Autopsy uses a graphical case interface.

| Area | Purpose | Forensic note |
|---|---|---|
| Case tree | Data sources and results | Organises the examination |
| Ingest wizard | Select modules | Module selection defines coverage |
| Artefact tree | Parsed artefact types | Derived results, not raw files |
| Content viewer | File and artefact details | Verify against source |
| Tag and comment tools | Analyst annotations | Stored in the case database |
| Report generator | Export findings | Derived output |

### Important settings

Choose modules deliberately rather than accepting all defaults. Some modules are slow and generate large result sets. Time zone settings affect displayed times. The keyword list and hash databases used during ingest must be recorded because they affect which files are flagged.

### Evidence integrity behaviour

Autopsy reads the added data source and writes case data to a separate case folder. It does not modify the source image or extraction folder when used correctly. Create the case on a working drive and add the working copy as the source. Record the source hash before ingestion.

An Autopsy report is analytical output. Its hash shows that the report has not changed. It does not prove that ingest was complete.

## 3. Forensic analysis

### Observable evidence

Artefacts shown in Autopsy are observations produced by modules from source files. A call artefact records values from a call database. A browser artefact records values from a history database. The source file path is the link back to evidence.

Interpretation is added through tags, comments, and the final report. A tag saying `interesting` is an analyst judgement. It is not a property of the artefact. Keep that separation in reporting.

### Artifact creation and storage location

Mobile artefacts are created by device operating systems and applications. Android app databases live in sandboxed data directories; iOS artefacts live in backups and app containers. Autopsy creates its own case database, blackboard artefacts, logs, and reports. These live in the case folder.

### Supported and unsupported conclusions

Supported conclusions include which artefacts modules produced from the supplied extraction and which source files supported them. Autopsy supports cross-source review of mobile and computer evidence in one case.

Unsupported conclusions include complete device history and certainty about user identity. Ingest modules only parse what is present in the data source. A module that failed is a coverage gap. See [[Mobile-Forensic-Limitations]].

### Reliability and limitations

- Module coverage changes between releases.
- Some artefacts require specific file paths or database schemas.
- Ingest errors can be buried in logs.
- Time display depends on configured time zone.
- A logical folder data source may omit deleted data and metadata found in an image.
- The case database is a processing artefact that must be preserved.

### Correlation

Autopsy is useful for correlating mobile artefacts with disk artefacts from [[Autopsy]] general processing, with [[Plaso]] timelines, and with [[Hayabusa]] logs. Use [[SQLite-Browser]] to verify database rows and [[ExifTool]] for media metadata. See [[Event-Correlation]] and [[Timeline-Reconstruction]].

### Alternative explanations

A missing artefact can mean it was never acquired, the module did not support it, or ingestion failed. A timestamp shift can mean time zone settings or source clock error. A decoded message can come from a restored backup rather than current device activity. State these alternatives.

## 4. Practical implementation

### Preparing an authorised workspace

Create a case on a working drive and keep the extraction copy separate. Validation status: NOT_TESTED; the workflow describes documented application behaviour but was not executed here.

```powershell
New-Item -ItemType Directory -Force -Path C:\case\working\android-extract
Copy-Item -Recurse .\extraction\. C:\case\working\android-extract\
Get-ChildItem C:\case\working\android-extract -Recurse -File |
  Get-FileHash -Algorithm SHA256 |
  Export-Csv C:\case\output\android-input-hashes.csv -NoTypeInformation
```

The copy places the extraction in a working folder. The hash manifest records input state. In Autopsy, create a new case and select this folder as a logical data source.

### Running ingest

In the ingest wizard, select modules relevant to Android or iOS artefacts. Record each selected module. After ingestion, open the ingest logs and read errors. If a module failed, document the failure and consider a second parser such as [[ALEAPP]] or [[iLEAPP]].

### Verifying an artefact

Select a call or message artefact in the artefact tree. Open its source file reference. Copy the source database into a separate verification folder and query it with [[SQLite-Browser]]. Compare the row values with the artefact display. Record agreement or discrepancy.

### Illustrative artefact fields

```text
Artefact Type,Source File,Timestamp,Name,Value
```

These fields illustrate an Autopsy artefact view. They are not captured output. Real fields depend on the module.

### Common errors and troubleshooting

| Symptom | Likely cause | Response |
|---|---|---|
| No mobile artefacts | Wrong data source type or modules not selected | Re-run ingest with the correct modules |
| Module errors in log | Missing dependency or unsupported schema | Read the log and use an independent parser |
| Times look shifted | Time zone setting | Record setting and compare with UTC sources |
| Case folder grows quickly | Broad ingest settings | Document settings; use targeted modules next time |
| Source folder changed | Accidental write to extraction | Stop and reacquire; record the incident |

### Validation procedure

Record Autopsy version, module list, data source path and hash, time zone setting, keyword lists, and hash sets. Verify three artefacts against source files. Archive the case folder and generated report.

## 5. Advanced techniques

### Combining mobile and computer evidence

Add both the phone extraction and the computer image to one case. Use common identifiers such as email accounts, usernames, and file names. Correlate a mobile message with a downloaded file on the computer. See [[Incident-Reconstruction]].

### Cross-tool comparison

Run [[ALEAPP]] or [[iLEAPP]] on the same extraction and compare artefact categories. Differences usually reflect module coverage and schema assumptions. Document differences rather than declaring one tool correct without testing.

### Encrypted extractions

Autopsy cannot bypass device encryption or passcodes. If an encrypted backup is supplied, decrypt it by a documented and authorised process before adding it to the case. Record key handling. See [[Encryption-Mobile]] and [[iOS-Data-Protection]].

### Large extractions

Ingest can take hours and fill storage. Use targeted modules when the investigative question is narrow. Keep case folders on a drive with enough space. Record the start and end time of ingestion.

### Reporting

Generate reports from tagged artefacts. Include the acquisition method and module limitations in the narrative. A report that omits limitations risks overstating what the mobile evidence shows. See [[Forensic-Reporting]].

## Related notes

- [[Autopsy]] —general Autopsy and disk analysis workflow.
- [[The-Sleuth-Kit]] —the underlying framework.
- [[ALEAPP]] —Android artefact parser for comparison.
- [[iLEAPP]] —iOS artefact parser for comparison.
- [[SQLite-Browser]] —database verification.
- [[Mobile-Forensic-Limitations]], [[Android-Application-Databases]], [[iOS-SQLite-Artifacts]].

### Integrating mobile and computer evidence

The main advantage of using Autopsy for mobile artefacts is integration. This section describes a structured way to use that advantage without losing the limits of each source.

The case begins with two data sources: a computer image and a mobile extraction folder. Each has its own acquisition record and hash. Adding both to one case does not merge their provenance. Keep a source label for every artefact in notes, even when the interface shows them in a combined tree. An artefact is still a product of the device that created it.

The ingest phase processes each source. Modules that work well on a disk image may be irrelevant to a mobile folder, and vice versa. Record which modules ran on which source. An ingest log that mixes the two is hard to interpret later. If a module fails on the mobile source, note the failure and consider a dedicated parser such as [[ALEAPP]] or [[iLEAPP]].

| Correlation question | Autopsy view | Independent verification |
|---|---|---|
| Did a file arrive on the computer from the phone? | File metadata in the computer image | [[ExifTool]] and [[Plaso]] timestamps |
| Does a mobile message mention that file? | Mobile artefact viewer | [[SQLite-Browser]] on source database |
| Do accounts match across sources? | Keyword search across case | Direct artefact inspection |
| Are times consistent? | Artefact timestamps | Timezone and clock assessment |

The analysis phase tests hypotheses. A hypothesis is a proposed relationship, such as "the file on the computer came from the phone". Evidence that supports it might include a matching hash, a message referencing the file name, and consistent times. Evidence against it might include a download record from a web source. Both directions should be recorded. See [[Incident-Reconstruction]].

Time handling deserves special care. A mobile artefact may use a timestamp from the device clock. A computer file may use a timestamp from a different clock. Comparing them without assessing drift can produce a false sequence. Normalise to UTC and state the assumption. See [[Clock-Synchronization]].

The report separates the sources. It says which artefact came from which data source and which module produced it. It states that ingest modules are parsers with coverage limits. It does not claim that the combined case is a complete picture of either device. See [[Mobile-Forensic-Limitations]] and [[Disk-Forensic-Limitations]].

### Handling ingest gaps

An ingest gap occurs when a module does not process an artefact that exists in the data source. The Autopsy log is the first place to look. Read error lines and counts. If a database was skipped, check whether the path matched the module's expected pattern. Mobile applications often change their data paths between versions.

A second cause is encryption. An encrypted app database cannot be parsed by a generic module. Do not interpret the empty result as absence of data. Record that the file was present but unreadable, and consider whether an authorised key exists. See [[Encryption-Mobile]].

A third cause is scope. A logical folder may omit files that a file-system acquisition would include. If the case requires those files, the correct response is to revisit acquisition, not to re-run the same ingest. State that limitation in the report.

### Common ingest mistakes

The first ingest mistake is adding a forensic image when the case actually needs a logical folder, or the reverse. The data source type affects how modules find files. The second mistake is accepting every available module without recording the selection. Module choice defines coverage. The third mistake is ignoring ingest errors. A module that failed silently produces an empty artefact tree that looks like a clean result.

| Mistake | Consequence | Correction |
|---|---|---|
| Wrong data source type | Modules find no files | Record and re-add source |
| Module set unrecorded | Result not reproducible | Save ingest settings |
| Errors ignored | False absence | Read ingest log |
| Source written to | Integrity incident | Add working copies only |
| Provenance lost | Mixed device origins | Label every artefact |

A fourth mistake is treating a combined case tree as proof that two sources relate. The tree is an interface convenience. Relationships must be established by matching identifiers and times with documented evidence.

An examination checklist:

1. Add only working copies as data sources.
2. Record source hashes.
3. Select modules deliberately and save the list.
4. Read ingest logs after processing.
5. Label artefacts with their source device.
6. Verify three artefacts against source files.
7. Normalise times before correlation.
8. Archive the case folder and generated report.

Consider a case where a mobile extraction and a laptop image are in one Autopsy case. A text string appears in both. The analyst concludes that the file moved from the phone to the laptop. That is a hypothesis. It needs a matching hash, a transfer record, or timeline support. The combined case makes the comparison easy; it does not make the conclusion true. See [[Incident-Reconstruction]].

### Final review point

The presence of an artefact in an Autopsy case means that a module produced it from a supplied data source. It does not mean the artefact was produced by the device at the displayed time, and it does not mean the data source was complete. A finding should name the data source, the module, and the verification step. When those three are recorded, another examiner can repeat the work. When they are missing, the artefact tree is only a display. Keep the case folder and the source hashes together so that the record survives a tool upgrade.

## References

- [Autopsy Digital Forensics Platform](https://www.autopsy.com/) — Basis Technology. Accessed 2026-11-27.
- [Autopsy User Guide](https://www.autopsy.com/support/documentation/) — Basis Technology. Accessed 2026-11-27.
- [The Sleuth Kit](https://www.sleuthkit.org/) — Brian Carrier and contributors. Accessed 2026-11-27.
- [NIST SP 800-101 Rev. 1, Guidelines on Mobile Device Forensics](https://csrc.nist.gov/pubs/sp/800/101/r1/final) — NIST. May 2014; modern-device limits apply. Accessed 2026-11-27.
- [SQLite Documentation](https://www.sqlite.org/docs.html) — SQLite Consortium. Accessed 2026-11-27.
- [ALEAPP GitHub Repository](https://github.com/abrignoni/ALEAPP) — Alexis Brignoni and contributors. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
