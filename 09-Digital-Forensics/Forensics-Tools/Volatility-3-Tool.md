---
title: Volatility 3 Tool
aliases:
  - Volatility 3
  - vol
tags:
  - digital-forensics
  - forensics-tools
  - memory-forensics
  - volatility
type: tool
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Memory Tools
difficulty: advanced
---

# Volatility 3 Tool

> [!info]+ Key idea
>
> Volatility 3 is the current open-source memory forensics framework. Its layered architecture uses memory layers, symbol tables, and translation layers so that plugins can enumerate processes and artifacts from raw memory images without assuming a single operating-system layout.

This note follows five depth levels: fundamentals, technical internals, forensic analysis, practical implementation, and advanced usage. All example outputs are labeled illustrative. Code validation is NOT_TESTED because no commands were executed during writing.

> [!important]+ Plugin names are version-specific
>
> Use only plugin names verified for Volatility 3. Never assume that a Volatility 2 plugin name exists in Volatility 3. Verified names in this note come from the official documentation and include `windows.pslist`, `windows.pstree`, `windows.hashdump`, `linux.pslist`, `linux.pstree`, `linux.bash`, `linux.malfind`, `linux.ip.Addr`, `linux.ip.Link`, `mac.pslist`, `mac.pstree`, and `mac.ifconfig`.

---

## 1. Fundamentals: definition, purpose, and terminology

### Tool overview

Volatility 3 is a Python framework for analyzing volatile memory. It reads raw memory images and reconstructs operating-system structures such as process lists, process trees, network state, loaded modules, and command history. The Volatility Foundation maintains it as open source.

Volatility 3 is the current major version. Volatility 2 is older and uses a different architecture and plugin naming scheme. The two are not command-compatible. This note covers Volatility 3 only.

### Purpose and why it exists

Memory contains state that disk evidence does not. Running processes, network connections, injected code, and decrypted data can exist only in random access memory. Volatility 3 exists to turn a raw memory dump into structured views of that state.

Typical uses include:

- Enumerating processes and parent-child relationships.
- Detecting hidden or injected processes.
- Recovering command history and environment variables.
- Listing network addresses and interfaces.
- Extracting credential material where supported by plugins.
- Correlating memory artifacts with disk and network evidence.

### Importance in cybersecurity

Volatility 3 is the standard open memory-analysis platform. It is used in incident response, malware analysis, and research. Because it is scriptable and open source, its methods can be inspected and extended.

### Supported operating systems

Volatility 3 analyzes memory images from Windows, Linux, and macOS. The analyzing host can be Linux, macOS, or Windows with Python 3 installed. Operating-system support depends on available symbol tables.

### Supported evidence formats

Volatility 3 primarily reads raw physical memory images. Some workflows use additional formats:

| Input | Notes |
|---|---|
| Raw physical memory dump | Primary input |
| Raw dump with paired pagefile | Some plugins support separate layers |
| AFF4 images | Supported through community tooling in some setups |
| Crash dumps | Version and OS dependent |

Memory acquisition is covered in `06-Memory-Forensics/`. Acquisition tools include [[WinPmem-and-Alternatives]], [[LiME]], and [[MemProcFS]].

### Current status and licensing

Volatility 3 is maintained and current. It is distributed under an open-source license. The official documentation and repository are authoritative for plugin lists and configuration.

### Key terminology

- Layer: an abstraction that provides bytes, such as a physical layer or a virtual layer.
- Symbol table: a set of type definitions and constants for a specific operating-system build.
- Translation layer: a layer that maps virtual addresses to physical offsets.
- Plugin: a module that reconstructs a specific artifact.
- Renderer: the output format used by a plugin, such as a table or JSON.
- Offset: a memory address, often shown in hexadecimal.

---

## 2. Technical internals: architecture and data structures

### Layered architecture

Volatility 3 does not read memory as a flat file. It builds a stack of layers. The physical layer reads raw bytes. Translation layers map virtual addresses to physical offsets using page-table information. Symbols describe the structures the framework finds.

```mermaid
flowchart TD
  A["Raw memory image"] --> B["Physical memory layer"]
  B --> C["Symbol tables for OS build"]
  C --> D["Translation layer"]
  D --> E["Virtual address space"]
  E --> F["Plugin reads structures"]
  F --> G["Renderer produces table or JSON"]
```

The diagram shows how a plugin reaches a structure. Symbols tell the framework where structures live. The translation layer converts virtual addresses. The renderer formats the result. Each component can be inspected separately.

### Symbol tables

Volatility 3 uses symbol tables rather than the monolithic profiles of Volatility 2. A symbol table describes data types, structure offsets, and constants for an operating-system build. The framework can often find and download the correct table automatically. Offline systems require a local symbol bundle.

### Translation layers

Translation layers interpret page tables. They allow plugins to read virtual memory as the operating system saw it. Incorrect symbols or damaged page tables lead to failed translation and missing results.

### Plugin architecture

Plugins declare the layers and symbols they need. They walk kernel structures to reconstruct artifacts. Verified plugin names for this note are:

- Windows: `windows.pslist`, `windows.pstree`, `windows.hashdump`
- Linux: `linux.pslist`, `linux.pstree`, `linux.bash`, `linux.malfind`, `linux.ip.Addr`, `linux.ip.Link`
- macOS: `mac.pslist`, `mac.pstree`, `mac.ifconfig`

Other plugins exist. Confirm names with the installed version's plugin list.

### Output renderers

Renderers control how plugin output is displayed. Table output is common. JSON output supports automation. An examiner should keep raw plugin output and any parsed reports as separate derived artifacts.

---

## 3. Forensic analysis: evidence, artifacts, and interpretation

### Observable evidence

Volatility 3 exposes process lists, process trees, threads, modules, network addresses, interfaces, command history, and suspicious memory regions. Each result is reconstructed from structures in the image. A process entry is an observation about a structure at acquisition time.

### Recovery mechanisms

Recovery depends on walking kernel data structures. Process enumeration reads the process list or related structures. Command history reads shell structures. Network plugins read kernel networking state. Hidden processes may be missed if structures were manipulated.

### Supported conclusions

Reasonable conclusions include:

- A process entry with a given identifier and name existed in memory at acquisition time.
- A process tree shows a parent-child relationship recorded in memory.
- A network address was present in kernel state at acquisition time.
- A suspicious memory region has specific protection flags.

### Unsupported conclusions

Volatility 3 output alone does not prove:

- Who started a process.
- That a process was malicious.
- That a network connection was established by a specific person.
- That a hidden process did not exist.

### Alternative explanations and reliability

Process lists can be incomplete if kernel structures were altered. Command history can be stale or forged. Network state can change between acquisition and analysis. State alternatives and correlate with disk and network evidence.

### Correlation

Compare process entries with executable files on disk using [[Autopsy]] or [[The-Sleuth-Kit]]. Compare network addresses with packet captures in `07-Network-Forensics/`. Compare command history with logs in `08-Log-Analysis/`.

---

## 4. Practical implementation: installation, interface, and commands

### Installation and dependencies

Typical steps:

1. Install Python 3 on the analyzing host.
2. Clone the official Volatility 3 repository or install the package.
3. Install Python dependencies from the requirements file.
4. Confirm the version and list available plugins.
5. Prepare symbol tables for offline analysis if needed.

Dependencies are Python packages. The exact list is version-specific.

### Interface

Volatility 3 is command-line driven. There is no graphical interface. The user invokes the framework with an image path and a plugin name. Output is written to standard output or to files through a renderer option.

### Command-line options

Commonly used options include:

| Option | Purpose |
|---|---|
| `-f <image>` | Specify the memory image file |
| `-r <renderer>` | Select an output renderer, such as JSON |
| `-o <dir>` | Set an output directory where supported |
| `-v` | Increase verbosity |
| `--help` | Show help for the framework or a plugin |

Plugin-specific options vary. For example, some plugins accept a process identifier filter. Confirm available flags with the plugin help command.

### Practical example: enumerating processes

Objective: list processes from a Windows memory image and save the output.

Prerequisites: Volatility 3 installed, a raw memory image, and correct symbols available.

```bash
# Purpose: show framework help and the installed version.
python3 vol.py --help

# Purpose: list processes from a Windows memory image.
# Syntax: vol -f <image> <plugin>
python3 vol.py -f /evidence/mem.raw windows.pslist

# Purpose: list parent-child process relationships.
python3 vol.py -f /evidence/mem.raw windows.pstree

# Purpose: produce JSON output for automation.
python3 vol.py -f /evidence/mem.raw -r json windows.pslist > /cases/case001/pslist.json
```

The first command confirms the installation. The second and third run verified Windows plugins. The fourth writes JSON output to a case directory. The memory image is read only.

#### Example input

A raw Windows memory image named `mem.raw`, with matching symbol tables available locally or through the framework's symbol mechanism.

#### Expected output (illustrative, NOT_TESTED)

```text
PID    PPID   ImageFileName   Offset(V)          Threads  Handles  CreateTime
4      0      System          0x8d4c0a08         85       N/A      2026-11-27 08:00:00
1234   4      svchost.exe      0x8d51f340        12       N/A      2026-11-27 08:00:10
```

The values are illustrative placeholders. Never report them as captured output.

#### Output interpretation

Observation: two process entries were listed with identifiers and creation times. Interpretation: those structures existed in memory at acquisition time. Unsupported conclusion: the processes were benign or were started by a specific user.

#### Common errors

- Plugin not found: the name belongs to Volatility 2 or a different version. Check the plugin list.
- Symbol table missing: the framework cannot locate symbols for the build. Provide a local symbol file.
- Translation failure: page tables are damaged or the wrong symbols were selected.
- Empty output: the plugin found no matching structures, which is not proof that no artifacts existed.

#### Troubleshooting

Confirm the plugin name from the installed version. Verify the image is a raw physical dump. Supply correct symbols. Run a simple plugin such as `windows.pslist` before advanced plugins.

---

## 5. Advanced usage: automation, correlation, and limits

### Automation with JSON output

JSON renderers let scripts ingest plugin results. A pipeline can run several plugins, parse the JSON, and build a consolidated artifact table. Treat parsed output as further derived evidence and preserve the original plugin output.

### Timelines and cross-source correlation

Process creation times from memory can be combined with file timestamps from [[Autopsy]] and logs from `08-Log-Analysis/`. Network addresses from memory plugins can be compared with packet captures in `07-Network-Forensics/`. Timestamp correlation must account for timezone and clock drift.

### Linux and macOS examples

Verified Linux plugins include `linux.pslist`, `linux.pstree`, `linux.bash`, `linux.malfind`, `linux.ip.Addr`, and `linux.ip.Link`. Verified macOS plugins include `mac.pslist`, `mac.pstree`, and `mac.ifconfig`. Use the same invocation pattern with the appropriate plugin namespace.

```bash
# Purpose: enumerate Linux processes and shell command history.
python3 vol.py -f /evidence/linux_mem.raw linux.pslist
python3 vol.py -f /evidence/linux_mem.raw linux.bash

# Purpose: enumerate macOS network interface configuration.
python3 vol.py -f /evidence/mac_mem.raw mac.ifconfig
```

The first two commands target Linux structures. The third targets macOS network configuration. Plugin names must match the installed version.

### Large images and encrypted evidence

Large memory images require fast storage and adequate memory. Encrypted content appears as opaque bytes unless keys are available in memory and a plugin supports extraction. Anti-forensic techniques can alter structures, so absence of an artifact is weak evidence.

### Emerging techniques

The framework evolves with new plugins and symbol sources. Validate new plugins on synthetic images before casework. Cross-check important findings with [[MemProcFS]] or another independent tool.

---

## Evidence-integrity considerations

- Acquire memory with a documented tool and hash the image immediately.
- Record evidence identifier, source, collector, date, time, timezone, acquisition method, tool name and version, hash algorithm and value, verification status, storage location, transfer history, and examination history.
- Keep the original image, working copy, plugin output, and parsed reports separate.
- Do not modify the memory image during analysis.
- A matching hash supports integrity. It does not establish authenticity.
- Separate observation, interpretation, and assumption in every finding.
- State that memory is a point-in-time snapshot and that artifacts can change after acquisition.

---

## Limitations

- Plugin names and behavior change between versions.
- Symbols must match the target operating-system build.
- Hidden or manipulated structures can evade enumeration.
- Encrypted data is not automatically recovered.
- Acquisition itself alters memory state.
- Command history and timestamps can be forged or stale.

---

## Tool selection and comparative context

Volatility 3 is the primary open memory-analysis framework. It is not the only approach. Selection depends on the need for scripting, the operating system of the image, and the availability of symbols.

| Need | Better fit | Reason |
|---|---|---|
| Scriptable plugin analysis with verified names | Volatility 3 | Layered framework with JSON output |
| Interactive file-system exploration | [[MemProcFS]] | Mounts memory as a virtual file system |
| Acquiring memory on Windows | [[WinPmem-and-Alternatives]] | Acquisition, not analysis |
| Acquiring memory on Linux | [[LiME]] | Loadable kernel module |
| Reviewing historical reports | [[Rekall-Historical]] | Discontinued framework context |

Volatility 3 is strongest when the question maps to a known plugin. Process enumeration, process trees, and network state are well covered. It is less convenient for open-ended exploration where the examiner does not know which structure to look for.

A common mistake is carrying a Volatility 2 plugin name into Volatility 3. The two versions are not command-compatible. Always use names verified for Volatility 3, such as `windows.pslist`, `windows.pstree`, `windows.hashdump`, `linux.pslist`, `linux.pstree`, `linux.bash`, `linux.malfind`, `linux.ip.Addr`, `linux.ip.Link`, `mac.pslist`, `mac.pstree`, and `mac.ifconfig`.

Another mistake is ignoring symbol quality. A mismatched symbol table produces missing or wrong results. The framework can often locate symbols automatically, but offline systems need a local bundle. Record the symbol source in the case notes.

Licensing is not a constraint. Volatility 3 is open source. The cost is a command-line workflow and the need to understand layers and plugins.

---

## Additional worked example: comparing process list and process tree

Objective: compare `windows.pslist` and `windows.pstree` output to identify parent-child relationships.

Prerequisites: Volatility 3 installed, a raw Windows memory image, and matching symbols.

```bash
# Purpose: list processes in table form.
python3 vol.py -f /evidence/mem.raw windows.pslist \
  > /cases/case001/win_pslist.txt

# Purpose: show parent-child relationships.
python3 vol.py -f /evidence/mem.raw windows.pstree \
  > /cases/case001/win_pstree.txt

# Purpose: produce JSON for scripted comparison.
python3 vol.py -f /evidence/mem.raw -r json windows.pslist \
  > /cases/case001/win_pslist.json
```

The first command writes a process table. The second writes a tree. The third writes JSON. All three read the image only.

#### Example input

A raw Windows memory image containing a process whose parent is not visible in the simple process list.

#### Expected output (illustrative, NOT_TESTED)

```text
PID   PPID  ImageFileName   CreateTime
2244  1980  worker.exe      2026-11-27 09:31:12
```

The values are illustrative. Never report them as captured evidence.

#### Output interpretation

Observation: a process entry includes a parent identifier. Interpretation: the process tree recorded a parent relationship at acquisition time. Unsupported conclusion: the parent process launched the child with malicious intent. Process identifiers can be reused and structures can be altered.

#### Error handling

If `windows.pstree` shows a missing parent, the parent may have exited before acquisition. If the two outputs disagree, record the discrepancy and prefer the plugin whose structure is better understood for that operating system. Cross-check with [[MemProcFS]].

---

## Reporting and documentation checklist

Record the following for each Volatility 3 examination.

- The memory image path, size, and hash algorithm and value.
- The framework version and Python version.
- The exact plugin names used.
- The symbol table source and any identifier for the operating-system build.
- The renderer used for each run.
- The output path and hash of each plugin result.
- Whether translation failed for any plugin.
- Cross-checks with [[MemProcFS]] or another tool.
- Separation of observations, interpretations, and assumptions.
- Explicit statement that memory is a point-in-time snapshot.

This checklist supports reproducibility and limits overclaiming from memory artifacts.

---

## Common workflow sequence

A Volatility 3 examination follows a stable order. Verify the image hash. Confirm the framework version. Run a simple plugin such as `windows.pslist` to confirm that symbols and translation work. Expand to more specific plugins. Save output for every run. Correlate with disk and log evidence. Report findings with limitations.

Starting with a simple plugin is important. If process enumeration fails, more complex plugins will also fail. Diagnosing symbols and translation early saves time.

Memory evidence is volatile and point-in-time. A process absent from the image may have exited before acquisition. A network connection absent from memory may have been established after acquisition. Write findings in the language of "observed at acquisition time" rather than "occurred."

Anti-forensic activity is another reason for careful wording. Kernel structures can be manipulated to hide processes or modules. A plugin that walks a single list may miss a hidden entry. Other plugins use different structures and can reveal discrepancies. When two plugins disagree, the discrepancy is itself a finding that needs explanation, not an error to discard. Report both results and state which structure each plugin relies on where that is known.

Encrypted evidence also limits conclusions. An encrypted volume appears as opaque bytes unless keys are resident and a plugin supports extraction. Absence of readable content in a memory image does not prove that no encrypted data existed. Keep the original image so that future tools can be applied.

---

## Related notes

- [[Volatility-Architecture]] — framework architecture in the memory domain.
- [[Volatility-3]] — deeper treatment of the framework.
- [[MemProcFS]] — alternative memory-analysis approach.
- [[WinPmem-and-Alternatives]] — acquisition tools that produce images for Volatility.
- [[LiME]] — Linux acquisition module.
- [[Rekall-Historical]] — discontinued predecessor project.
- [[Evidence-Integrity]] — governing principles for derived output.

For topics outside this domain, use path text: `06-Operating-System-Security/`, `07-Network-Forensics/`, `08-Log-Analysis/`.

---

## References

- [Volatility 3 Documentation](https://volatility3.readthedocs.io/en/latest/) — Volatility Foundation. Accessed 2026-11-27.
- [Volatility 3 Source Repository](https://github.com/volatilityfoundation/volatility3) — Volatility Foundation. Accessed 2026-11-27.
- [Volatility Foundation](https://www.volatilityfoundation.org/) — Volatility Foundation. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Historical guidance. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
