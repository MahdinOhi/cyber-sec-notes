---
title: Ghidra Documentation
module: References and Resources
category: Tool Documentation
resource_type: official-documentation
difficulty: Advanced
status: ACTIVE
last_verified: 2026-11-27
tags:
  - references
  - official-documentation
  - ghidra
  - reverse-engineering
  - software-analysis
url: https://github.com/NationalSecurityAgency/ghidra
related_modules:
  - "10-Malware-Analysis"
  - "13-Security-Research-and-Case-Studies"
  - "14-Practical-Labs-and-CTFs"
  - "15-References-and-Resources"
---

# Ghidra Documentation

> [!info]+ Key idea
>
> Ghidra is a software reverse engineering framework. Its documentation is distributed with the official project, including a beginner course and reference material. This note explains where to find it and which parts support malware analysis study.

> [!note+] Observed redirect
>
> The project address `https://ghidra-sre.org/` redirected to `https://github.com/NationalSecurityAgency/ghidra` during a direct fetch on 2026-11-27. The repository is the official source for documentation and releases.

## Introduction

Ghidra is a software reverse engineering suite that includes a disassembler, a decompiler, a graphical browser, and scripting support. It was released as open source by the National Security Agency and is maintained as a public project.

A learner meets Ghidra in `10-Malware-Analysis` and reverse engineering labs. It is used to inspect compiled programs, understand control flow, and read decompiled code. The documentation explains how to use the framework and where its limits are.

This note records the official sources and the documentation structure. It does not replace the Ghidra cheat sheet in `15-References-and-Resources/Cheat-Sheets/`.

## Reference record

| Field | Value |
|---|---|
| Official organization | National Security Agency and the Ghidra open-source community |
| Documentation name | Ghidra documentation, beginner course, and API reference |
| Official URL | https://github.com/NationalSecurityAgency/ghidra |
| Purpose | Document disassembly, decompilation, scripting, plugins, and headless analysis |
| Main sections | Beginner course, CodeBrowser guide, decompiler guide, scripting, headless analyzer, plugin development |
| Important technical topics | Disassembly, decompilation, data types, cross-references, scripts, analysis options, version tracking |
| Version information | Ghidra releases are listed in the official repository; read documentation for the matching release |
| Target audience | Malware analysts, reverse engineers, vulnerability researchers, advanced students |
| Recommended starting point | Beginner course in the official repository |
| Related vault modules | `10-Malware-Analysis`, `13-Security-Research-and-Case-Studies`, `14-Practical-Labs-and-CTFs`, `15-References-and-Resources` |
| Known limitations | Documentation is distributed in the repository; steep learning curve; decompilation is an approximation |
| Last verified | 2026-11-27 |

## Official sources

The project repository at `https://github.com/NationalSecurityAgency/ghidra` was fetched successfully on 2026-11-27. The older project address redirected there. The repository contains source code, release information, and documentation.

Ghidra documentation is not presented as a single hosted site. It is distributed in the repository under documentation directories. A learner should use the repository's documentation links rather than an unofficial mirror. The beginner course is the recommended entry point because it teaches the interface in a guided way.

## Main documentation areas

### Beginner course

The beginner course introduces the project window, importing a program, running initial analysis, and navigating the CodeBrowser. It explains the listing, the decompiler view, and symbol management. A learner should complete this before attempting independent analysis.

### CodeBrowser and decompiler

These guides explain the graphical interface. The listing shows assembly instructions. The decompiler produces a higher-level representation. The documentation explains how to navigate cross-references and rename symbols. A learner should understand that decompiled output is a reconstruction, not the original source code.

### Analysis options

Ghidra runs automatic analysis when a program is imported. The documentation explains the available analyzers. A learner can choose which analyzers to run. On large programs, a broad analysis may take a long time.

### Scripting

Ghidra supports scripts written in Java and Python. The documentation explains script locations, the API, and how to run a script. A learner should start with small scripts that list functions or rename symbols. Keep scripts in a lab directory and review them before running.

### Headless analyzer

The headless analyzer runs Ghidra without the graphical interface. The documentation explains command structure and options. It is useful for repeatable analysis of several samples.

### Version tracking and plugins

Version tracking compares two versions of a program. Plugin documentation explains how to extend the tool. These are advanced topics.

## Important technical topics

### Disassembly and decompilation

Disassembly translates machine code into assembly instructions. Decompilation attempts to produce a readable higher-level representation. The documentation explains both. A learner must treat decompiled output as a hypothesis. Compiler optimisations, stripped symbols, and obfuscation reduce accuracy.

### Data types and symbols

Ghidra lets an analyst define data types and rename symbols. The documentation explains how these changes improve readability. A learner should record why a symbol was renamed so the reasoning survives later review.

### Cross-references

Cross-references show where a function is called and where data is used. The documentation explains how to follow them. This is the main navigation method in CodeBrowser.

### Safe sample handling

Analyse samples in an isolated lab. Static analysis in Ghidra does not execute the sample, but sample files should still be stored carefully. Record hashes before analysis, as in `09-Digital-Forensics`.

```text
https://ghidra-sre.org/
https://github.com/NationalSecurityAgency/ghidra
```

The first address redirects to the second. Record the final address in your notes.

## Navigating the documentation

The following diagram shows the route from a sample to a documented result.

```mermaid
flowchart TD
  A["Lab sample"] --> B["Open the official repository"]
  B --> C["Find the beginner course"]
  C --> D["Import the sample"]
  D --> E["Run initial analysis"]
  E --> F["Open the listing and decompiler"]
  F --> G["Follow cross-references"]
  G --> H["Record findings and hash"]
```

The diagram starts with documentation, not with the tool. A learner who completes the beginner course first will navigate much faster. The final step records the sample hash and the findings.

A practical sequence for a learner studying a small program looks like this. Open the repository and find the beginner course. Import a local sample. Run initial analysis. Open the listing. Find the main function. Open the decompiler view. Rename one symbol. Record what changed.

```text
1. Read the beginner course section
2. Import a lab sample
3. Run initial analysis
4. Find one function
5. Compare listing and decompiler
6. Record the observation
```

No decompiled code is reproduced here. The output depends on the sample and the Ghidra version.

## Important pages for practical implementation

| Page | What it gives you | When to use it |
|---|---|---|
| Official repository | Releases and documentation links | Starting any task |
| Beginner course | Guided interface tour | First session |
| CodeBrowser guide | Listing and navigation | Program inspection |
| Decompiler guide | Higher-level view | Understanding logic |
| Scripting guide | Script API and execution | Automation |
| Headless analyzer guide | Command-line analysis | Repeatable work |
| Plugin documentation | Extension development | Advanced use |

> [!warning]+ Static analysis only
>
> Do not execute an unknown sample to "see what it does". Ghidra provides static analysis. Keep samples in an isolated lab and record hashes.

## Practical example

A learner wants to compare assembly with decompiled output for one function. Import a lab sample. Run analysis. Select a function in the listing. Open the decompiler. Identify one control flow decision in both views. Write one sentence explaining the difference in clarity.

```text
1. Import a sample in the lab
2. Run initial analysis
3. Select one function
4. Open both views
5. Record one observation
```

No code is fabricated. The sample supplies the content. The documentation explains how to navigate the views.

## Target audience and prerequisites

Ghidra documentation suits learners with programming and operating system knowledge. A beginner should understand basic assembly concepts and `02-System-Security` before starting. The beginner course reduces the learning curve but does not remove it.

## Reliability and limitations

The official repository is the reliable source for documentation and releases. Because documentation is distributed with the project, a learner must match the documents to the installed version. An old guide may describe an interface that has changed.

Decompilation is approximate. Ghidra cannot recover original variable names or exact source structure. A learner should state confidence levels in reports. Analysis of heavily obfuscated code may require manual work.

## Recommended starting point

Open the official repository and find the beginner course. Import a small sample you built yourself, so you know what the program does. Compare the listing and decompiler output. Record the hash and your observations. Only then analyse an unfamiliar lab sample.

For file detection, read `[[YARA-Documentation]]`. For system context, read `[[Volatility-Documentation]]`.

## Related vault notes

- [[YARA-Documentation]] — rule-based identification of samples.
- [[Volatility-Documentation]] — memory analysis that complements static reverse engineering.
- [[Autopsy-Documentation]] — disk forensics workflow for evidence handling.
- [[00-Documentation-Index]] — the entry point for this folder.

Use path text for modules outside this domain. Write `10-Malware-Analysis/` as a folder reference rather than an Obsidian wiki link.

## Questions learners ask

Where is the official documentation? In the project repository. The older project address redirects there.

Is decompiled code the original source? No. It is a reconstruction. Use it as a guide and verify against the listing.

Which scripting language should I learn first? Read the scripting documentation for your installed version. Start with a small script that lists functions.

## Common mistakes

The first mistake is using an old guide with a new release. The interface and scripting API change. Read documentation from the official repository that matches your installed version.

The second mistake is treating decompiled output as original source. It is a reconstruction. Compiler optimisations and stripped symbols reduce accuracy. A learner should verify important logic in the assembly listing.

The third mistake is renaming symbols without recording why. A name that looks clear today may be wrong after further analysis. Keep a short log of each rename and the evidence behind it.

The fourth mistake is executing an unknown sample to learn what it does. Ghidra supports static analysis. Run samples only in a controlled lab if execution is required for a separate reason.

## Practice plan

A learner should begin with a program they wrote themselves. Import it. Run analysis. Find the main function. Compare the listing with the decompiler view. This removes uncertainty about what the program does.

After that, use this order. Learn navigation and cross-references. Learn data types and symbol renaming. Read the scripting documentation and write a small script that lists functions. Then explore the headless analyzer for repeatable work. Finish with version tracking and plugins.

Pair the work with `[[YARA-Documentation]]`. Patterns found during reverse engineering can become detection rules. Pair evidence handling with `[[Autopsy-Documentation]]` and `[[Volatility-Documentation]]`.

Record the sample hash and the Ghidra version in every analysis note. Save the project so that decisions can be reviewed later.

## Deep dive: four areas of the framework

### The analysis pipeline

Importing a program creates a project. Initial analysis runs a set of analyzers that identify functions, instructions, and references. The documentation explains the analyzers. A learner can choose which ones to run. On a small self-written program, running all analyzers is fine. On a large sample, a narrow selection is faster.

The listing shows instructions. The decompiler shows a higher-level view. Both are available in CodeBrowser. A learner should switch between them often.

### Decompiler limits

The decompiler produces readable code from machine instructions. It cannot recover original names or comments. Compiler optimisations can make the output misleading. The documentation explains the settings that affect decompilation.

A learner should verify important logic in the listing. If a conclusion depends on a decompiled line, confirm it in the assembly. Record the confidence level in the analysis note.

### Scripting

The scripting documentation explains where scripts live and how to run them. A first script should do something small, such as listing functions. A learner should read the API pages for the classes the script uses. Keep scripts in a lab directory and review them before running.

Scripting is useful for repeatable work. It is not a substitute for understanding the program.

### Headless analysis

The headless analyzer runs without the graphical interface. The documentation explains command structure and options. It is useful when several samples need the same analysis. A learner should first master the graphical workflow, then automate it.

Record the sample hash and the Ghidra version in every analysis note. Pair pattern discovery with `[[YARA-Documentation]]`.

## Verification record and scope

The official project address was reached on 2026-11-27 and redirected to the repository recorded in the references. Verification here means the address was reached. It does not mean every documentation file in the repository was rechecked.

No Ghidra version is asserted in this note. Releases change the interface and scripting API. A learner should check the installed version and read documentation from the matching release.

The documentation is distributed with the project rather than hosted as a single site. A learner should follow links from the official repository instead of an unofficial mirror. The beginner course is the recommended entry point.

The framework performs static analysis. It does not require running the sample. Keep samples in an isolated lab and record a hash before analysis. Execution, when needed for a separate reason, requires its own controls.

Decompilation is approximate. The documentation explains the settings, but it cannot restore original source. A learner should verify important logic in the assembly listing and state confidence in the report.

## Scope and limitations

The framework provides static analysis. It does not execute the sample. A learner should keep samples in an isolated lab and record a hash before import. Execution, when required for a separate reason, needs its own controls.

Decompilation is an approximation. The output is readable but not original. Compiler optimisations and stripped symbols reduce accuracy. Verify important logic in the assembly listing and state confidence in the report.

Analysis depends on choices. The analyzers you enable, the data types you define, and the names you assign all affect the result. A learner should record those choices so another person can follow the work.

The documentation is distributed in the repository. A learner should use material matching the installed release. An old guide may describe a different interface.

For patterns discovered during analysis, use `[[YARA-Documentation]]`. For evidence handling, use `[[Autopsy-Documentation]]`. For runtime context, use `[[Volatility-Documentation]]`.

## Final note on study order

Begin with a program you wrote. You already know what it does, so any difference between your expectation and the analysis is a learning opportunity. Then move to a small lab sample.

Learn navigation before scripting. Cross-references and symbol renaming are the basic skills. Scripts automate those skills, but a script written before they are understood produces results you cannot interpret.

Write an analysis log. Record the sample hash, the version, each symbol you renamed, and why. The log makes the work reviewable and helps when you return to a sample weeks later.

## Closing note

The project repository is the single reliable place for releases and documentation links. A learner should return to it when the installed version changes.

Analysis is iterative. A name that seems correct today may change after more context is found. Keep the log and record why each decision was made.

## References

- [Ghidra official repository](https://github.com/NationalSecurityAgency/ghidra) — National Security Agency and Ghidra community. Accessed 2026-11-27.
- [Ghidra project address](https://ghidra-sre.org/) — Ghidra project. Redirected to the official repository on 2026-11-27.
