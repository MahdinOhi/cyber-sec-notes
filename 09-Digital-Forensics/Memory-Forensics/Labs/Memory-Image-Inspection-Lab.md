---
title: Memory Image Inspection Lab
aliases:
  - Volatility Image Inspection Lab
tags:
  - digital-forensics
  - memory-forensics
  - lab
  - inspection
type: lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Memory Forensics
difficulty: beginner
---

# Memory Image Inspection Lab

> [!info]+ Key idea
>
> Before running analysis plugins, inspect the container, confirm the hash, and learn which identifiers the image carries. This lab builds a repeatable inspection record that tells you whether Volatility 3 can read the image and which symbol table family it needs.

## Lab Title

Memory Image Inspection and Symbol Readiness Check.


## Objective

The objective of this lab is to practice memory image inspection on a prepared evidence set. The learner applies the documented procedure, records each step, and explains what the result supports. Completion requires the expected evidence artifacts and a written statement of limitations.

## Difficulty

Beginner. The learner needs basic command-line skills. No prior Volatility plugin experience is required.

## Estimated Completion Time

Two to three hours, including time to read the resulting documentation.

## Learning Objectives

After completing this lab, the learner can:

1. Identify a memory image container from file metadata and headers.
2. Verify the image hash against an existing acquisition record.
3. Use read-only inspection tools without modifying evidence.
4. Determine the operating system family and identifier needed for symbol matching.
5. Confirm that Volatility 3 can read the image container.
6. Write an inspection record that separates observation from interpretation.
7. Explain why a readable file is not the same as an analyzable image.


## Prerequisites

Basic operating-system memory concepts. Read `[[RAM-Architecture]]` and `[[Virtual-Memory]]` before starting.

## Background Scenario

A verified working copy of a memory image has been handed to you with an acquisition record. Before attempting process or network analysis, the supervisor asks for an inspection report. The report must answer three questions: is this the file described in the acquisition record, what container format does it use, and does the local Volatility installation have the symbol information needed to analyze it? The image comes from a disposable training machine and contains only synthetic data.

## Evidence Description

The evidence is a working copy of a memory image produced in the Memory Acquisition Lab. It may be a flat raw capture or a structured container such as LiME (Linux Memory Extractor) format. The acquisition record supplies the expected SHA-256 value, image identifier, operating system family, and collector information.

The inspection produces derived data: hashes, file type descriptions, header bytes, banner strings, plugin lists, and symbol inventories. None of these modify the image.

## Evidence Identifiers

| Identifier | Meaning | Example value |
|---|---|---|
| Case identifier | Unique case reference | `LAB-MEM-2026-001` |
| Evidence identifier | Unique item reference | `MEM-0001` |
| Working copy filename | File inspected | `mem-0001.lime` |
| Expected SHA-256 | From acquisition record | `<copied from record>` |
| Observed SHA-256 | Calculated in this lab | `<recorded in inspection>` |
| Operating system family | From case record | `linux` |
| Timezone | Timezone for all times | `UTC` |

Use the values from your own acquisition record. The examples are templates only.

## Authorization and Scope

> [!warning]+ Authorized environment only
>
> Inspect only a working copy you are authorized to examine. Do not run inspection tools against original evidence. Do not modify the image or write output into the evidence directory.

Scope boundaries:

- In scope: the working copy, its metadata, and derived inspection records.
- Out of scope: the original image, the source virtual machine, and any system other than the authorized lab.
- Stop condition: if the observed hash differs from the expected hash, stop and report the mismatch. Do not continue analysis of that copy.

## Required Software

- A working copy of a memory image from an authorized acquisition.
- The `file` utility or equivalent file-type tool.
- A hashing utility such as `sha256sum`.
- A hexadecimal viewer such as `xxd` or `hexdump`.
- Optional: `strings` for a quick view of readable text.
- Volatility 3 with a configured symbols directory.
- Python 3 for a structured inspection report.

## Tool Versions

Record exact versions. The table is a template.

| Tool | Version field | Where recorded |
|---|---|---|
| `file` | `<from file --version>` | Inspection record |
| `sha256sum` | `<from --version>` | Inspection record |
| `xxd` | `<from -v>` | Inspection record |
| Volatility 3 | `<from vol --version>` | Inspection record |
| Python | `<from python --version>` | Script manifest |

Do not report a version you did not observe. If a tool lacks a version flag, record the package source.

## Lab Architecture

```mermaid
flowchart TD
  REC["Acquisition record with expected hash"] --> WC["Verified working copy"]
  WC --> HASH["Recalculate SHA-256"]
  HASH --> CMP{"Hash matches record"}
  CMP -->|No| STOP["Stop and report mismatch"]
  CMP -->|Yes| FILE["Identify file type and header"]
  FILE --> VOL["Ask Volatility for plugin list"]
  VOL --> ID["Read image identifiers"]
  ID --> SYM["Check local symbol inventory"]
  SYM --> RPT["Write inspection report"]
```

The diagram shows that hash verification gates all other steps. File identification and Volatility checks follow only after the copy is confirmed. Symbol readiness is the final question. Each product is derived output stored in the analysis directory.

## Dataset Source

Use the working copy created in the Memory Acquisition Lab. Its source is a disposable virtual machine with synthetic data created by the learner. If a course-supplied image is used instead, record the exact source URL, dataset name, and the license statement found on the dataset page. Do not assume licensing terms. Verify the specific dataset item.

## Dataset Licensing Information

Learner-created synthetic data carries no third-party license constraints for this exercise. Keep the image within the course and remove generated credentials before sharing.

For external datasets, check the source page. NIST CFReDS and Digital Corpora publish item-level information; Volatility Foundation sample images may have usage conditions. Record the exact license wording and retrieval date. This note does not assert a license for any external dataset.

## Setup Instructions

1. Obtain the working copy and its acquisition record.
2. Create an `analysis` directory for this lab that is separate from the evidence directory.
3. Confirm read access to the working copy and write access to the analysis directory.
4. Record the current date, time, and timezone.
5. Confirm Volatility 3 starts and record its version.
6. Confirm the symbols directory location in the installed configuration.


## Safety Requirements

Use the isolated lab network and the supplied synthetic evidence. Do not connect the lab to a production network. Do not run commands on the host or on a device that contains private data. Keep the original evidence read-only and analyze only the verified working copy. Replace placeholder paths, hashes and versions with values observed in your lab. Acquire memory only from an authorized test VM. Record any visible impact on the guest.

## Evidence Preservation Instructions

1. Read the expected hash from the acquisition record before touching the image.
2. Calculate the observed hash without opening the image for writing.
3. Compare values and document the result.
4. Keep all inspection output in the analysis directory.
5. Do not extract files from the image into the evidence directory.
6. Do not change permissions on the original image.
7. If a hash mismatch appears, preserve the copy unchanged and report it.

## Step-by-Step Procedure

1. Copy the expected hash from the acquisition record into the inspection report template.
2. Calculate the observed SHA-256 of the working copy.
3. Compare the two values and record the result.
4. Identify the file type with the file-type utility.
5. Display the first bytes of the image with a hexadecimal viewer.
6. Optionally search for readable strings and record only that the search was performed; do not treat strings as proof of a specific artifact without context.
7. Ask Volatility 3 for its plugin list and confirm it starts.
8. Use the documented helper plugins, if available in the installed build, to learn the image banner and the available symbol files.
9. Determine which symbol family is needed and whether a matching file exists locally.
10. Write the inspection report with observation and interpretation in separate paragraphs.

## Commands and Code

```bash
# Purpose: calculate the observed hash of the working copy.
# Installation: coreutils on Linux.
# Privileges: read access to the working copy.
sha256sum /cases/LAB-MEM-2026-001/working/mem-0001.lime > /cases/LAB-MEM-2026-001/analysis/observed.sha256
```

Expected output is a digest and filename written to the report file. Compare it manually with the acquisition record. A permission error means the working copy is not readable.

```bash
# Purpose: identify the container format from file metadata.
# Installation: file utility.
# Privileges: none.
file /cases/LAB-MEM-2026-001/working/mem-0001.lime

# Purpose: show the first 128 bytes as hexadecimal and text.
# Installation: xxd or hexdump.
# Privileges: none.
xxd -l 128 /cases/LAB-MEM-2026-001/working/mem-0001.lime > /cases/LAB-MEM-2026-001/analysis/header.hex
```

The `file` command reports a description based on magic bytes and structure. The `xxd` command writes a header view. Do not infer operating system identity from a few header bytes alone. The header helps identify the acquisition container format. An error indicates a missing utility or an unreadable path.

```bash
# Purpose: confirm Volatility starts and list installed plugins.
vol --version
vol -l > /cases/LAB-MEM-2026-001/analysis/plugin_list.txt
```

Confirm the exact version and list flags in `vol --help`. Expected output is a version string and a grouped plugin list. If the command fails, fix the installation before continuing.

```bash
# Purpose: read image banner and list known symbol files.
# Installation: Volatility 3 with symbols directory configured.
# Privileges: read-only.
# Confirm these helper plugin names in vol -l for the installed build.
vol -f /cases/LAB-MEM-2026-001/working/mem-0001.lime banners > /cases/LAB-MEM-2026-001/analysis/banners.txt
vol isfinfo > /cases/LAB-MEM-2026-001/analysis/isfinfo.txt
```

The documented helper names are `banners` and `isfinfo`. They come from official documentation accessed on 2026-11-27. If absent locally, use the installed plugin list. Expected output is a banner string and a symbol inventory. A slow `isfinfo` run is normal when many symbol files exist. Do not interrupt the symbol cache update unless necessary; it is safe to restart.

```python
import csv
import json
from pathlib import Path

analysis = Path("/cases/LAB-MEM-2026-001/analysis")
report = analysis / "inspection_summary.json"

expected = (analysis.parent / "original" / "mem-0001.sha256")
observed = analysis / "observed.sha256"

def read_digest(path):
    text = path.read_text(encoding="utf-8").strip()
    return text.split()[0] if text else ""

summary = {
    "evidence_id": "MEM-0001",
    "expected_sha256": read_digest(expected),
    "observed_sha256": read_digest(observed),
}
summary["hash_match"] = summary["expected_sha256"] == summary["observed_sha256"]

plugin_list = analysis / "plugin_list.txt"
summary["plugin_count"] = len([line for line in plugin_list.read_text(encoding="utf-8").splitlines() if line.strip()])

report.write_text(json.dumps(summary, indent=2) + "\n", encoding="utf-8")
print(json.dumps(summary, indent=2))
```

Validation status: NOT_TESTED. The objective is a structured summary built from files produced by the commands above. Dependencies are Python standard library. The script reads derived files and writes only to the analysis directory. Key functions are `Path.read_text()` and `json.dumps()`. Expected output is a small JSON object with a hash match flag and a plugin count. An error means a prerequisite command did not run. A limitation is that digest comparison here is textual; it assumes the hash files are well formed. It verifies copy consistency only.

## Expected Output

The learner should produce:

1. An observed SHA-256 value and a documented match result.
2. A file type description and a saved hexadecimal header view.
3. A Volatility version string and a plugin list file.
4. A banner string or a documented reason why none was obtained.
5. A symbol inventory file or a documented reason why none was obtained.
6. A JSON inspection summary.

All values must come from the learner's own run. The identifiers and paths shown here are templates, not captured observations.

## Technical Explanation

### What inspection can and cannot establish

Inspection answers narrow questions about a file. It can establish that a file exists, that its hash matches a prior record, that its header has a recognizable structure, and that a framework can read it. It cannot establish that the capture is complete, that the system was in a trustworthy state, or that the image contains a particular artifact. Those questions require plugin analysis and corroboration.

This distinction is important because a readable file invites overconfidence. A file utility can describe a container without knowing anything about the operating system inside it. A hexadecimal header can show a magic value without proving that all pages were captured. A plugin list can show that Volatility starts without proving that a symbol table matches. Each check answers one question and no more.

### Container formats and data layers

A raw image presents physical bytes in a simple sequence. A structured container includes headers that map physical address ranges to offsets in the file. Volatility implements this knowledge in a data layer. The data layer translates an address in its own space into a file offset. A translation layer above it maps virtual addresses to physical addresses. Inspection of the container helps an analyst predict which layers automagic will create.

If the container is unsupported, the framework may fail before any plugin runs. The response is to document the failure and check the installed build for supported formats using the documented helper plugin. Do not assume that a file with a familiar extension is supported. Format support depends on framework code, not on a filename.

### Identifier semantics

A banner string is produced by the operating system at build time. It can include the kernel version, compilation time, and compiler version. An exact match is required because structure layouts can change between builds that share a version number. Reading the banner verbatim is therefore a technical requirement, not a documentation nicety. Copying it by hand introduces typos; redirect plugin output to a file instead.

Windows identifiers work differently. The Program Database (PDB) GUID and age identify the debugging file for a specific build. A local Intermediate Symbol Format (ISF) file must carry matching metadata. If a download occurs, record that fact. An offline laboratory must obtain the exact PDB through an approved channel. A near match must be rejected.

### Symbol inventory checks

The documented `isfinfo` helper lists the ISF files Volatility knows about and the banner strings they search for. A symbol file that is present on disk but outside the configured symbols directory will not appear. A file whose banner differs by a compilation detail will appear but will not match the image. Both conditions explain a failed analysis, and both are visible in the inventory.

The symbol cache maps identifiers to filenames and lives in the user's home directory. A cache built under one account is not shared with another account. This can make two analysts see different behavior on the same machine. Record the cache location when investigating a symbol issue.

A memory image is a file that represents system memory through a container format. A raw image stores physical bytes directly. A LiME (Linux Memory Extractor) file includes headers that describe chunks, so the data layer must parse structure before translating addresses. File-type tools inspect magic bytes and layout. They identify the container, not the operating system state inside it.

Hash verification is the first check because every later step assumes the copy matches the acquisition record. A mismatch invalidates the chain of reasoning. It does not by itself prove tampering; copy errors and storage faults are common alternatives.

Volatility helper plugins reveal identifiers that the framework uses for symbol matching. Windows images carry a PDB GUID and age. Linux and macOS images carry a banner string that must match an Intermediate Symbol Format (ISF) file exactly. A readable file with no matching symbol table cannot produce reliable plugin output. Inspection therefore determines readiness, not results.

## Evidence Interpretation

Observation: the observed hash equals the expected hash; the file utility reported a container type; Volatility listed plugins; a banner or identifier was recorded. Interpretation: the working copy is intact and the framework can read the container; symbol readiness depends on the identifier check. Assumption: the image contains the state described in the acquisition record. That assumption rests on acquisition documentation, not on inspection alone.

If no banner is obtained, state that plainly. Do not infer an operating system from a filename. If the symbol inventory lacks a match, the correct next step is to obtain the exact symbol table, not to force a near match.

## Alternative Explanations

- A hash mismatch may come from a partial copy, a wrong path, or a changed file. It is not proof of tampering.
- A file type description may be generic for some containers. It does not guarantee Volatility support.
- A banner string may be absent because the image is encrypted, truncated, or from an unsupported build.
- An empty plugin list may indicate an installation problem rather than a missing capability.
- Readable strings in an image may come from unrelated pages and do not prove that a program ran.

## Validation Procedure

1. Confirm the hash match result is recorded and signed by the collector.
2. Confirm the header file was produced from the working copy path.
3. Confirm the plugin list contains operating system namespaces such as `windows.`, `linux.`, or `mac.`.
4. Confirm the banner or identifier was recorded verbatim.
5. Confirm the symbol inventory was checked against that identifier.
6. Have a second learner recalculate the hash and compare.
7. Confirm all derived files are in the analysis directory and none are in the evidence directory.


## Verification

Verify the evidence identifier, source hash, acquisition method and tool version before analysis. Recalculate the working-copy hash and compare it with the recorded value. Confirm that output artifacts were written to the working directory and not to the evidence image. Record each command and its observed output. A successful lab produces the expected output and a consistent evidence trail.

## Limitations

- File type identification is heuristic and can be ambiguous.
- Helper plugin names depend on the installed build and may change.
- A banner match does not verify acquisition correctness.
- Inspection does not prove that required pages are present in the image.
- The lab uses synthetic data and does not cover encrypted containers.
- No plugin analysis is performed in this lab; readiness is the only conclusion.


## Troubleshooting

If no symbols load, record the image build and create or obtain matching symbols. A missing process may have exited before capture. Plugin names change between Volatility versions; confirm them against installed help output.

## Cleanup Instructions

1. Keep the working copy and all derived inspection files.
2. Do not delete the acquisition record or the inspection report.
3. Remove temporary files created by the hexadecimal viewer outside the analysis directory.
4. Leave the original image unchanged in evidence storage.
5. If the image was course-supplied, keep the license record with it.

## Review Questions

1. Why is hash verification performed before any other inspection step?
2. What does a file type tool tell you, and what does it not tell you?
3. What identifier does a Linux image carry for symbol matching?
4. Why must a banner match exactly?
5. What is the difference between a readable image and an analyzable image?
6. Name two alternative explanations for a hash mismatch.

## References

- [Volatility 3 Documentation](https://volatility3.readthedocs.io/en/latest/) — Volatility Foundation. Accessed 2026-11-27.
- [Volatility 3 Basics](https://volatility3.readthedocs.io/en/latest/basics.html) — Volatility Foundation. Accessed 2026-11-27.
- [Creating New Symbol Tables](https://volatility3.readthedocs.io/en/latest/symbol-tables.html) — Volatility Foundation. Accessed 2026-11-27.
- [Linux Getting Started Tutorial](https://volatility3.readthedocs.io/en/latest/getting-started-linux-tutorial.html) — Volatility Foundation. Accessed 2026-11-27.
- [NIST SP 800-86](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Historical guidance. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
- [Python 3 Documentation](https://docs.python.org/3/) — Python Software Foundation. Accessed 2026-11-27.
