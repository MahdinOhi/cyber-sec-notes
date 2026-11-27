---
title: Rekall Historical
aliases:
  - Rekall
  - Rekall Memory Forensic Framework
tags:
  - digital-forensics
  - forensics-tools
  - memory-forensics
  - historical
type: tool
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Memory Tools
difficulty: intermediate
---

# Rekall Historical

> [!info]+ Key idea
>
> Rekall was an open-source memory forensics framework forked from Volatility in 2013. The project is discontinued and its repository was archived in 2020, so it is presented here as historical context and not as a current recommendation.

This note follows five depth levels: fundamentals, technical internals, forensic analysis, practical implementation, and advanced usage. Outputs shown are illustrative. Code validation is NOT_TESTED because no commands were executed during writing.

> [!warning]+ Do not use for new casework
>
> Rekall is no longer maintained. Use [[Volatility-3-Tool]] or [[MemProcFS]] for current work. This note exists to explain historical tool names, artifacts, and migration issues that appear in older reports.

---

## 1. Fundamentals: definition, purpose, and terminology

### Tool overview

Rekall was a Python memory forensics framework descended from a modular branch of the Volatility project. It supported acquisition and analysis of memory images from Windows, Linux, and macOS. It introduced ideas that influenced later tools, including a library-oriented design and integration with remote live forensics.

The project is historical. The Google Rekall repository states that the project is no longer maintained and was archived by the owner on 18 October 2020. It is not a current tool and is not recommended for new investigations.

### Purpose and historical role

Rekall existed to improve modularity, performance, and usability in memory analysis. Its modular approach allowed physical memory analysis functionality to be used in GRR, a remote live forensics system. Rekall also maintained its own acquisition tooling, including the Windows driver that later became [[WinPmem-and-Alternatives]].

### Importance in cybersecurity today

Older reports and lab guides may reference Rekall plugin names and concepts. An investigator must recognize those references and translate them to current tools. Understanding Rekall helps when reviewing historical case files or academic material.

### Supported operating systems

The Rekall README listed support for Windows XP SP2 and SP3, Windows 7, Windows 8 and 8.1, Windows 10, Linux kernels from 2.6.24 onward, and macOS 10.7 through 10.12.x. These are historical claims from the project documentation, not current support statements.

### Supported evidence formats

Rekall worked primarily with raw physical memory images. It also provided acquisition tools for Windows, Linux, and macOS. Pagefile and profile information were used to support analysis. Modern formats and encryption behavior are not covered because the project ended before many current developments.

### Current status and licensing

Rekall is discontinued and archived. The repository remains available for study. It was distributed under open-source licenses. The README states that active development halted, core maintainers moved to other priorities, and GRR switched from Rekall to YARA-based capabilities.

### Key terminology

- Profile: a Rekall construct that described an operating-system build for analysis.
- Plugin: a module that reconstructed a specific memory artifact.
- GRR: a remote live forensics platform that once used Rekall components.
- WinPmem: the acquisition driver that began in Rekall and continued separately.
- Archived repository: a read-only repository preserved for reference.

---

## 2. Technical internals: architecture and data structures

### Historical architecture

Rekall used a profile-based model. A profile described kernel structures for a specific operating-system build. Plugins read structures from the image using the profile. The framework aimed to be more modular than Volatility 2, but interdependent in-memory structures and early design decisions limited full modularization.

```mermaid
flowchart TD
  A["Raw memory image"] --> B["Rekall profile"]
  B --> C["Address space layer"]
  C --> D["Structure definitions"]
  D --> E["Rekall plugins"]
  E --> F["Processes and artifacts"]
  F --> G["Historical report output"]
  G --> H["Migration to current tools"]
```

The diagram shows the historical analysis chain. The profile is central. Modern frameworks use symbol tables and translation layers instead. Migration means re-running analysis with a current tool, not converting old output.

### Profiles and symbols

Rekall profiles were build-specific. A mismatch between profile and image produced missing or incorrect results. Volatility 3 replaced this approach with symbol tables that can often be discovered automatically.

### Acquisition tooling

Rekall included acquisition tools for major operating systems. The Windows component was the origin of WinPmem. The Rekall README explicitly states that WinPmem continued as a separate project after Rekall ended.

### Why the project ended

The official README identifies several reasons: physical memory analysis is fragile and maintenance-heavy, growing RAM sizes and memory encryption make analysis harder, and no maintainer remained. These reasons are historically important because they explain the design of current tools.

---

## 3. Forensic analysis: evidence, artifacts, and interpretation

### Observable evidence

Rekall produced process lists, network artifacts, and other memory-derived structures. Those outputs remain in some historical reports. They are observations produced by an old tool under an old profile.

### Recovery mechanisms

Recovery depended on profile-driven structure parsing. Where the profile matched, results were useful. Where it did not, results were incomplete.

### Supported conclusions for historical reports

When reading an old Rekall report, an investigator can conclude:

- A tool named Rekall produced the listed output.
- The output reflects a profile and image available at the time.
- The output may be reproducible if the image and profile still exist.

### Unsupported conclusions

A historical Rekall report alone does not prove:

- That the output is correct under current understanding.
- That the profile matched the image.
- That the artifact still exists on current systems.
- That a current tool would produce identical output.

### Alternative explanations and reliability

Differences between Rekall and current tools can result from profile mismatches, structure changes, or different enumeration methods. Treat historical output as a lead and re-analyze the preserved image with a current tool when possible.

### Correlation

Translate Rekall findings into current tool terms. Compare process names with [[Volatility-3-Tool]] output. Compare network artifacts with captures in `07-Network-Forensics/`.

---

## 4. Practical implementation: installation, interface, and commands

### Historical installation

Rekall was installed as a Python package, commonly inside a virtual environment. Python 2 was typical. Windows installers also existed. Current systems may not support the old dependencies, so installation is generally impractical and unnecessary.

### Interface

Rekall was command-line driven. It also had a graphical interface in some distributions. Plugin names were historically lowercase, such as `pslist`.

### Historical command-line options and forms

The forms below are shown only for reading old documentation. They are not current recommendations.

| Form | Historical purpose |
|---|---|
| `rekall -f <image> pslist` | List processes |
| `rekall -f <image> pstree` | Show process tree |
| `rekall -f <image> connections` | Show network connections |

These names follow Rekall conventions. Do not assume they work in Volatility 3.

### Practical example: interpreting a historical report

Objective: translate a historical Rekall process listing into a current analysis plan.

Prerequisites: the old report, the preserved memory image if available, and a current analysis tool.

Procedure:

1. Record the report date, tool version, and profile name.
2. Extract process names and identifiers from the report.
3. Confirm the preserved image hash.
4. Run a current process-enumeration plugin with [[Volatility-3-Tool]].
5. Compare results and document differences.
6. Report current findings from the current tool, not from the old report.

```bash
# Purpose: hash a preserved memory image before re-analysis.
sha256sum /evidence/preserved_mem.raw

# Purpose: run a current Windows process enumeration plugin.
python3 vol.py -f /evidence/preserved_mem.raw windows.pslist
```

The first command records integrity. The second produces a current artifact. The old Rekall report is context, not the source of truth.

#### Example input

A 2016 report listing a process named `example.exe` from a Windows 7 image, with the original memory image preserved.

#### Expected output (illustrative, NOT_TESTED)

```text
PID   PPID  ImageFileName  CreateTime
812   4     example.exe    2016-05-02 10:15:22
```

The values are illustrative. A current tool may produce different fields or times.

#### Output interpretation

Observation: a current plugin lists a matching process name. Interpretation: the historical finding is partially reproducible. Unsupported conclusion: the exact historical timestamp is correct without timezone verification.

#### Common errors

- Old plugin name used in a current tool: plugin not found.
- Profile from Rekall supplied to Volatility 3: incompatible artifact.
- Image hash mismatch: the preserved image is not the analyzed image.

#### Troubleshooting

Confirm the image hash. Use current plugin names. Do not convert old profiles into current symbols manually. Rebuild the analysis from the preserved image.

---

## 5. Advanced usage: migration and research

### Migration checklist

When encountering Rekall in historical material:

1. Record the original tool version and profile.
2. Preserve and hash the original image if available.
3. Re-run analysis with [[Volatility-3-Tool]] using current plugins.
4. Compare artifacts and explain differences.
5. Label old output as historical, not current evidence.

### Research value

Rekall's documentation remains useful for understanding the evolution of memory forensics. Its discontinuation reasons describe limits that still matter, including memory encryption and maintenance burden.

### Cross-source correlation

Historical process and network findings can guide a fresh review of disk and log evidence. Use [[Autopsy]] for disk artifacts and `08-Log-Analysis/` sources for events.

### Encrypted evidence and anti-forensics

Rekall predates widespread memory encryption. Historical negative findings must not be treated as evidence that encryption or anti-forensics were absent.

### Emerging techniques

Current frameworks continue to evolve. Preserve original images so that new methods can be applied later. Do not rely on retired tools for new work.

---

## Evidence-integrity considerations

- Treat historical output as derived evidence from a retired tool.
- Record evidence identifier, source, collector, date, time, timezone, acquisition method, tool name and version, hash algorithm and value, verification status, storage location, transfer history, and examination history.
- Verify the preserved image hash before re-analysis.
- Keep old reports, images, and new output separate and clearly dated.
- A matching hash supports integrity. It does not establish authenticity.
- Separate observation, interpretation, and assumption when comparing old and new results.

---

## Limitations

- Discontinued and archived; no maintenance or support.
- Python 2 dependencies are obsolete.
- Profiles are incompatible with current symbol systems.
- Historical OS support does not cover modern systems.
- Old output must not be presented as current best practice.

---

## Tool selection and comparative context

Rekall is not a selection option for new work. It is presented here so that an examiner can recognize it in historical material and migrate findings safely. The table below compares it with current tools.

| Question | Rekall historical role | Current choice |
|---|---|---|
| Process enumeration | Profile-driven plugins | [[Volatility-3-Tool]] with verified plugins |
| Interactive memory browsing | Graphical interface in some builds | [[MemProcFS]] |
| Windows acquisition | Original WinPmem driver | [[WinPmem-and-Alternatives]] |
| Linux acquisition | Included acquisition tools | [[LiME]] |
| Remote live analysis | Used by GRR historically | Current remote tooling with modern frameworks |

The discontinuation notice in the official repository identifies several causes. Physical memory analysis is fragile and maintenance-heavy. Most physical memory analysis tools behave like kernel debuggers without full access to source and symbols. Growing RAM sizes and memory encryption make the problem harder. Core maintainers moved to other priorities, and GRR replaced Rekall with a YARA-based approach requiring less maintenance.

These reasons matter today. They explain why current frameworks emphasize symbol tables, layered address spaces, and plugins that can be tested independently. They also warn against assuming that a historical negative result is meaningful under current conditions.

Licensing was open source, and the repository remains available for study. It should not be installed for new casework. Python 2 dependencies are obsolete and may introduce security risk.

---

## Additional worked example: validating a historical finding

Objective: take a process name from a historical Rekall report and test it against a preserved memory image with a current tool.

Prerequisites: the historical report, a preserved raw memory image, a hash of that image, and Volatility 3 with appropriate symbols.

Procedure:

1. Record the report's date, tool version, and profile name.
2. Extract the process names and identifiers from the report.
3. Verify the preserved image hash against the acquisition record.
4. Run a current process-enumeration plugin.
5. Compare names, identifiers, and timestamps.
6. Document differences without assuming which result is correct.

```bash
# Purpose: confirm the preserved image matches the acquisition record.
sha256sum /evidence/preserved_mem.raw

# Purpose: run current Windows process enumeration.
python3 vol.py -f /evidence/preserved_mem.raw windows.pslist \
  > /cases/case001/current_pslist.txt

# Purpose: run current parent-child enumeration.
python3 vol.py -f /evidence/preserved_mem.raw windows.pstree \
  > /cases/case001/current_pstree.txt
```

The first command checks integrity. The second and third produce current artifacts. The historical report is context only.

#### Example input

A 2016 report listing a process named `example.exe` with a recorded profile, and a preserved raw Windows memory image.

#### Expected output (illustrative, NOT_TESTED)

```text
PID   PPID  ImageFileName  CreateTime
812   4     example.exe    2016-05-02 10:15:22
```

The values are illustrative. Never report them as captured evidence.

#### Output interpretation

Observation: the current plugin lists a process with the same name. Interpretation: the historical finding is partially reproducible. Unsupported conclusion: the historical creation time is correct without timezone verification.

#### Error handling

If the current plugin fails, confirm the image format and symbols before concluding that the historical report was wrong. If results differ, state that differences can arise from profile mismatch, different enumeration structures, or changes in the framework. Do not present one result as automatically superior without understanding the method.

---

## Reporting and documentation checklist

Record the following when historical Rekall material is used.

- The report date, author, tool version, and profile name.
- The preserved image path and hash.
- Confirmation that the image is the one referenced in the report.
- The current framework version and verified plugin names.
- The symbols used for current analysis.
- A side-by-side comparison of old and new artifacts.
- An explanation of differences where they occur.
- A clear statement that Rekall is discontinued.
- Separation of historical observation from current interpretation.
- A recommendation to rely on current tool output for new findings.

This checklist prevents retired tool output from being presented as current best practice.

---

## Common workflow sequence

Handling historical Rekall material follows a safe sequence. Identify the reference. Preserve and hash the image. Re-run analysis with a current framework. Compare results. Explain differences. Label historical output clearly. Write conclusions from current output. Preserve everything for review.

The goal is not to prove the old report wrong. It is to understand what the old tool observed and to place current findings on a firmer methodological basis.

Profile mismatch is the most common source of historical error. A Rekall profile encoded assumptions about a specific kernel build. If the profile did not match the image, plugins could read the wrong offsets and produce plausible but incorrect values. A current framework uses symbol tables that can often be discovered from the image itself. This is one concrete reason to prefer current output.

Terminology also changes. A plugin name in a Rekall report does not map directly to a Volatility 3 plugin. The concepts may be similar, but the command that produced the artifact is different. When translating a report, describe the artifact in plain language first, then identify the current plugin that reconstructs the same kind of object. This avoids false equivalence.

Finally, historical reports may contain acquisition details that are still useful. The exact tool, time, and method recorded in an old report can help assess the image's provenance. Keep that information even when the analysis output is superseded.

---

## Extended discussion: reading old memory reports safely

Historical memory reports deserve respect but not automatic acceptance. A report written with a discontinued tool can still contain useful observations. The problem is that the method used to produce those observations may not be reproducible today. An examiner reading such a report should ask four questions before using any finding.

First, what image was analyzed? If the report names an image but no hash survives, the link between the report and a preserved image is weak. If a hash exists, compare it with the preserved image. A match supports continuity but does not prove that the original acquisition was correct.

Second, what profile was used? A Rekall profile encoded assumptions about a kernel build. If it did not match the image, structure offsets could be wrong. The resulting output could look complete while being incorrect. A current framework reduces this risk through symbol discovery, but the historical risk remains.

Third, what plugin produced the artifact? Plugin names do not translate directly across frameworks. Describe the artifact in plain language before choosing a current plugin. A process list is a process list, but the command that produces it differs between Rekall, Volatility 3, and MemProcFS.

Fourth, what did the examiner conclude beyond the artifact? Old reports sometimes mix observation and interpretation. A statement that a process was "malicious" is an interpretation. A statement that a process entry existed is an observation. Keep them separate when summarizing historical material.

Memory encryption and anti-forensic techniques were less common when many Rekall reports were written. A negative finding from that period must not be read as evidence that encryption or hiding was absent. Current techniques can reveal different artifacts from the same preserved image, which is a strong reason to preserve images rather than relying on old reports.

The practical output of this review is a short migration note for the case. Record the old finding, the current test, the result, and the explanation for any difference. This note becomes part of the analytical record and shows that the examiner did not simply copy an old conclusion.

---

## Related notes

- [[Rekall-Historical]] — historical framework note in this module.
- [[Volatility-3-Tool]] — current replacement for analysis.
- [[WinPmem-and-Alternatives]] — acquisition tool that continued after Rekall.
- [[MemProcFS]] — current alternative analysis platform.
- [[Memory-Forensic-Limitations]] — limits of memory analysis.
- [[Evidence-Integrity]] — governing principles for derived evidence.

For topics outside this domain, use path text: `06-Operating-System-Security/`, `08-Log-Analysis/`.

---

## References

- [Google Rekall repository](https://github.com/google/rekall) — Rekall contributors. Archived 2020-10-18. Historical source. Accessed 2026-11-27.
- [Rekall discontinuation notice](https://github.com/google/rekall#rekall-discontinuation) — Rekall contributors. Historical source. Accessed 2026-11-27.
- [Velocidex WinPmem repository](https://github.com/Velocidex/WinPmem) — Velocidex and contributors. Accessed 2026-11-27.
- [Volatility 3 Documentation](https://volatility3.readthedocs.io/en/latest/) — Volatility Foundation. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Historical guidance. Accessed 2026-11-27.
