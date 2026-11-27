---
title: Autopsy Documentation
module: References and Resources
category: Tool Documentation
resource_type: official-documentation
difficulty: Beginner to Intermediate
status: ACTIVE
last_verified: 2026-11-27
tags:
  - references
  - official-documentation
  - autopsy
  - digital-forensics
  - sleuthkit
url: https://github.com/sleuthkit/autopsy
related_modules:
  - "09-Digital-Forensics"
  - "10-Malware-Analysis"
  - "13-Security-Research-and-Case-Studies"
  - "14-Practical-Labs-and-CTFs"
  - "15-References-and-Resources"
---

# Autopsy Documentation

> [!info]+ Key idea
>
> Autopsy is a digital forensics platform built on The Sleuth Kit. This note records the official project sources, explains where documentation lives, and identifies the analysis features most useful in a lab.

> [!warning]+ Documentation link limitation
>
> The commonly cited vendor path `https://www.autopsy.com/support/documentation/` returned HTTP 404 on 2026-11-27. The official vendor home page and the official project repository were reached. The project documentation is best approached through the repository and the official site rather than that stale path.

## Introduction

Autopsy is a graphical digital forensics tool. It analyses disk images and file systems, runs ingest modules, and presents results through a case interface. It is built on The Sleuth Kit, a collection of command-line forensic tools. Autopsy is maintained by Basis Technology with an open-source project repository.

A learner meets Autopsy in `09-Digital-Forensics`. It is used to examine evidence images, recover deleted files, search keywords, review web artifacts, and produce reports. This note explains where the official material lives and how to approach it.

## Reference record

| Field | Value |
|---|---|
| Official organization | Basis Technology and The Sleuth Kit project |
| Documentation name | Autopsy documentation, project wiki and repository, The Sleuth Kit documentation |
| Official URL | https://github.com/sleuthkit/autopsy |
| Purpose | Document case creation, ingest modules, artifact analysis, and reporting |
| Main sections | Case management, data sources, ingest modules, artifact analysis, timelines, keyword search, reporting |
| Important technical topics | Disk images, file systems, hashing, deleted files, web artifacts, registry analysis, reports |
| Version information | Autopsy releases have version numbers; check the official site and repository for current details |
| Target audience | Forensics students, incident responders, law enforcement learners, lab builders |
| Recommended starting point | Official project repository and the getting started material linked from it |
| Related vault modules | `09-Digital-Forensics`, `10-Malware-Analysis`, `13-Security-Research-and-Case-Studies`, `14-Practical-Labs-and-CTFs`, `15-References-and-Resources` |
| Known limitations | A vendor documentation path returned 404; some wiki links redirect to the repository; evidence handling rules are essential |
| Last verified | 2026-11-27 |

## Official sources and their roles

Three official addresses matter. The vendor home page at `https://www.autopsy.com/` was reached successfully. The project repository at `https://github.com/sleuthkit/autopsy` was also reached. The project site at `https://www.sleuthkit.org/autopsy/` was reached as well.

The wiki address `https://github.com/sleuthkit/autopsy/wiki` redirected to the repository during verification. A learner should not treat that redirect as a broken project. It reflects a documentation move. The repository contains current documentation links and release information.

The stale vendor documentation path returned a not-found response. This note records that outcome so a learner does not waste time on it. If the path begins working again, update the status with a new verification date.

## Main documentation areas

### Case management

A case is the container for an investigation. The documentation explains how to create a case, add a data source, and store case data. A learner should keep case data on a dedicated analysis drive and record the original image hash.

### Data sources

A data source can be a disk image, a directory, or a logical file set. The documentation explains supported formats and how to add them. A learner should work on a copy of an evidence image, never the original.

### Ingest modules

Ingest modules process data automatically when a source is added. Modules can index files, hash files, parse web artifacts, and examine operating system structures. The documentation explains what each module does. A learner should enable modules deliberately, because a broad ingest can take a long time.

### Analysis views

Autopsy presents results in views such as file analysis, keyword search, timeline, and artifacts. The documentation explains each view. A learner can filter results by file type, date, or artifact category.

### Reporting

The reporting function produces a record of findings. The documentation explains how to generate a report. A learner should treat the report as a starting point and add reasoning and limitations.

## Important technical topics

### Evidence integrity

The first rule of forensics is to preserve the original. Autopsy documentation explains how data sources are handled. The learner must record a hash before analysis and work on a copy. This rule appears throughout `09-Digital-Forensics`.

### Hashing and known files

Hash sets let Autopsy identify known system files and flag files of interest. The documentation explains how hash databases are used. A learner should understand that a hash match identifies identical data, not intent.

### Deleted file recovery

File system analysis can reveal entries for deleted files. The documentation explains the relevant views and their limits. Recovery depends on whether the underlying data still exists. A learner must state that limitation in a report.

### Web and operating system artifacts

Ingest modules parse browser history, downloads, and operating system structures. The documentation lists the artifact types. These artifacts provide context, but a timestamp alone does not prove who performed an action.

### Timelines

Timeline views arrange events by time. The documentation explains how to filter and interpret them. A learner should be careful about time zones and clock changes.

## Navigating the documentation

The following diagram shows a safe route from an evidence image to a documented finding.

```mermaid
flowchart TD
  A["Lab evidence image"] --> B["Open the official project repository"]
  B --> C["Find current documentation links"]
  C --> D["Create a case"]
  D --> E["Hash the image and add a copy"]
  E --> F["Select ingest modules"]
  F --> G["Review analysis views"]
  G --> H["Generate a report"]
  H --> I["Record limitations"]
```

The hashing step comes before ingest. The final step reminds the learner that a tool result is not a conclusion.

A practical sequence for a learner using a lab image looks like this. Open the official project site and repository. Find the current getting started material. Create a case. Add a copy of the image. Record its hash. Run a small set of ingest modules. Review one artifact category.

```text
https://www.autopsy.com/
https://github.com/sleuthkit/autopsy
https://www.sleuthkit.org/autopsy/
```

The stale documentation path is deliberately excluded from the workflow and recorded in the limitation note.

## Important pages for practical implementation

| Page | What it gives you | When to use it |
|---|---|---|
| Vendor home | Product information | Checking current product details |
| Project repository | Source and documentation links | Finding current documentation |
| Project site | Overview of Autopsy and The Sleuth Kit | Background |
| Case documentation | Case creation steps | First lab session |
| Ingest module documentation | Module behaviour | Configuring analysis |
| Artifact documentation | Parsed artifact types | Interpreting results |
| Reporting documentation | Report generation | Writing up findings |

> [!warning+] Legal and ethical boundary
>
> Analyse only images you own or are authorized to examine. Personal devices may contain sensitive data. Keep lab images synthetic whenever possible.

## Practical example

A learner wants to confirm how a hash set flags known files. Read the hashing documentation. Create a case in the lab. Add a copy of a synthetic image. Run the hashing ingest module. Review one match and one non-match. Record the result and the image hash. No output is fabricated because it depends on the sample.

```text
1. Read the hashing documentation
2. Create a case
3. Add a copy of a synthetic image
4. Run one ingest module
5. Record the observation
```

The documentation explains the feature. The lab supplies the evidence.

## Target audience and prerequisites

Autopsy documentation suits learners with basic file system knowledge. A beginner should study `09-Digital-Forensics` fundamentals first. Understanding partitions, file systems, and hashes makes the tool much easier to use.

## Reliability and limitations

The official sources are reliable for product information and current documentation links. The stale vendor documentation path is an observed limitation. Wiki redirects also reflect moving documentation. Record the final address you used.

Autopsy does not replace forensic reasoning. A tool output is a lead. The analyst must explain what the artifact means and what it does not prove. Evidence handling rules remain the analyst's responsibility.

## Recommended starting point

Open the official project repository and follow its current documentation links. Create a case with a synthetic image. Record the image hash before ingest. Run one module and review one artifact. That exercise covers the core workflow.

For memory analysis, read `[[Volatility-Documentation]]`. For rule-based detection, read `[[YARA-Documentation]]`.

## Related vault notes

- [[Volatility-Documentation]] — memory forensics that complements disk analysis.
- [[YARA-Documentation]] — rules used to identify files of interest.
- [[00-Documentation-Index]] — the entry point for this folder.

Use path text for modules outside this domain. Write `09-Digital-Forensics/` as a folder reference rather than an Obsidian wiki link.

## Questions learners ask

Where is the documentation now? The official repository is the reliable starting point. A vendor documentation path returned 404 on the verification date.

Can I analyse a real device image? Only with authorization. Use synthetic images for learning.

Does a hash match prove a file is malicious? No. It proves the data is identical to a known entry. Interpretation is still required.

## Common mistakes

The first mistake is using the stale vendor documentation path. It returned a not-found response during verification. The official repository is the reliable source for current documentation links. Record the path you actually used.

The second mistake is analysing an original evidence image. Work on a copy and record a hash before analysis. The case documentation explains how data sources are added. The analyst remains responsible for integrity.

The third mistake is enabling every ingest module by default. A broad ingest can take a long time and produce noise. Choose modules that match the question. Document which modules you ran.

The fourth mistake is treating an artifact as a conclusion. A browser history entry shows that a resource was visited. It does not prove who performed the action. Report what the artifact shows and what it does not show.

## Practice plan

A learner can use a short cycle. Create a case with a synthetic image. Record the image hash. Add the image as a data source. Enable one ingest module. Review one artifact category. Write a short note describing the finding and its limitation.

For forensics study, use this order. Start with file analysis and hashing. Move to keyword search. Then review web artifacts and operating system structures. Finish with timelines and reporting. Each step adds an analysis method.

For comparison, read `[[Volatility-Documentation]]`. A disk image and a memory image capture different evidence. A learner who understands both can choose the right source for a question.

Use synthetic lab images wherever possible. Keep case data on a dedicated analysis drive. Close the case cleanly so the records remain organized.

## Deep dive: four areas of the tool

### Case data

A case holds all investigation data. The documentation explains where case data is stored and how it relates to the original evidence. A learner should keep case data on a dedicated drive. The original image stays unchanged.

Recording the image hash before ingest is mandatory. The hash lets you prove that the evidence was not altered. A learner should include the hash in every note.

### Ingest modules

Ingest modules process data automatically. Some index files for search. Some compute hashes. Others parse specific artifact types. The documentation describes each module. A learner should choose modules that match the question rather than enabling everything.

A broad ingest can take a long time. It can also produce results that distract from the question. Record which modules were enabled so the analysis can be repeated.

### Artifact interpretation

An artifact is a structured record parsed from the image. Browser history, downloads, and operating system structures are common examples. The documentation lists the artifact types. A learner should read the field definitions before interpreting a value.

An artifact shows what was recorded. It does not prove who acted. State that limitation in reports.

### Reporting

The reporting function collects findings. A learner should treat the generated report as a starting point. Add reasoning, limitations, and the hash record. A report without interpretation is a data dump.

Pair disk findings with `[[Volatility-Documentation]]` for memory evidence. Pair file identification with `[[YARA-Documentation]]`.

## Verification record and scope

Four official addresses were checked on 2026-11-27. The vendor home page, the official repository, and The Sleuth Kit project page were reached. The commonly cited vendor documentation path returned a not-found response. That result is recorded as a limitation.

Verification here means the addresses were reached or failed as described. It does not mean every documentation page in the repository was rechecked. A learner should follow the current links from the repository.

No Autopsy version is asserted in this note. The project publishes releases with different features. A learner should check the installed version and open documentation that matches it.

The documentation describes the tool. It does not provide legal authority to examine an image. Only analyse images you own or are authorized to examine. Keep evidence handling records with every case.

The tool does not replace forensic reasoning. An artifact is a lead. The analyst explains what it shows and what it does not show. `[[Volatility-Documentation]]` provides the memory-side companion workflow.

## Scope and limitations

The tool analyses data sources. It does not give legal authority. Only examine images you own or are authorized to examine. Keep a written record of that authorization with the case.

Case data is distinct from evidence. The original image stays unchanged. A learner records a hash before ingest and works on a copy. This rule appears throughout `09-Digital-Forensics`.

Ingest modules automate interpretation. A module can misparse an artifact or miss one entirely. A learner should verify an important finding by another method. Record which modules produced the result.

Artifacts have limits. A browser history entry shows a record, not the person who caused it. Timestamps depend on system clocks. State these limitations in the report.

The documentation moved over time. The repository is the reliable entry point. The stale vendor documentation path returned a not-found response during verification. If it begins working again, update the note with a new date.

## Final note on study order

Begin with case creation and hashing. They establish the evidence discipline that everything else depends on. Then add a data source and run one ingest module. Review one artifact category before adding another.

Keep case notes separate from tool output. The tool shows parsed values. The analyst writes the interpretation and the limitations. A report that contains only tool output is incomplete.

Use synthetic images for learning. A real case carries legal and privacy duties that are outside a lab exercise. When the lab ends, close the case and record where the data is stored.

## References

- [Autopsy project repository](https://github.com/sleuthkit/autopsy) — The Sleuth Kit project. Accessed 2026-11-27.
- [Autopsy vendor home](https://www.autopsy.com/) — Basis Technology. Accessed 2026-11-27.
- [The Sleuth Kit Autopsy page](https://www.sleuthkit.org/autopsy/) — The Sleuth Kit project. Accessed 2026-11-27.
- [Stale vendor documentation path](https://www.autopsy.com/support/documentation/) — returned HTTP 404 on 2026-11-27; recorded as a limitation.
