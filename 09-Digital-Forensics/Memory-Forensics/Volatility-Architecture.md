---
title: Volatility Architecture
aliases:
  - Volatility Framework Architecture
  - Volatility 3 Architecture
tags:
  - digital-forensics
  - memory-forensics
  - volatility
  - architecture
type: architecture
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Memory Forensics
difficulty: advanced
---

# Volatility Architecture

> [!info]+ Key idea
>
> Volatility 3 is a library first and a command-line tool second. A single object called a context holds memory layers, symbol tables, and configuration. Plugins read objects through that context and return results as a TreeGrid. Understanding this design explains what automagic does, why symbol files matter, and how to interpret plugin output critically.

## Introduction

Volatility is an open-source memory forensics framework. Investigators use it to examine a copy of a system's random access memory (RAM). The framework turns raw bytes into named operating system structures such as processes, threads, network sockets, and command history. This note explains the architecture of Volatility 3 (the current major version at the time of writing). It builds on the memory concepts in [[Introduction-to-Memory-Forensics]], [[Virtual-Memory]], and [[Process-Address-Spaces]].

The framework changed substantially between Volatility 2 and Volatility 3. Volatility 2 centered on profiles and linearly stacked address spaces. Volatility 3 centers on a context, a graph of layers, symbol tables, and plugins that return a common result type. A reader who learned Volatility 2 must not assume that a familiar plugin name still works. Check the plugin list of the installed version before running anything. This note follows the official Volatility 3 documentation and flags where behavior differs from the older version.

> [!warning]+ Do not analyze original evidence
>
> Run every Volatility command against a verified working copy of a memory image. Keep the original image read-only and hashed. Store derived output in a separate directory. A matching hash supports integrity but does not prove authenticity or correct collection.

## The Volatility analysis workflow

The diagram below shows the end-to-end workflow that this note and the related [[Volatility-Plugin-Selection]] and [[Volatility-Output-Interpretation]] notes use. Each stage has a distinct output. Keeping stage outputs separate makes the analysis repeatable and reviewable.

```mermaid
flowchart TD
  A["Identify the question and authorization"] --> B["Acquire memory with a documented tool"]
  B --> C["Hash and preserve the original image"]
  C --> D["Create and verify a working copy"]
  D --> E["Identify the operating system and build symbol tables"]
  E --> F["Run automagic to populate the context"]
  F --> G["Select plugins that answer the question"]
  G --> H["Run plugins and save structured output"]
  H --> I["Interpret output as observation or interpretation"]
  I --> J["Correlate with disk and network evidence"]
  J --> K["Document findings, limits, and alternatives"]
```

The workflow starts with a question and authorization, not with a tool. Acquisition and hashing come next. Symbol table preparation often decides whether an image can be analyzed at all, especially for Linux and macOS. Automagic then attempts to fill the context automatically. The investigator selects plugins, saves structured output, and separates observation from interpretation. Correlation and documentation close the loop. The final stage is where forensic discipline matters most: an artifact supports a conclusion only when its reliability and alternatives are understood.

## Depth 1 — Fundamentals

### What the framework does

A memory image is a flat file of bytes. Those bytes are meaningful only when an investigator knows the operating system, the kernel version, the memory layout, and the structures the kernel uses. Volatility supplies that knowledge in four parts.

1. Memory layers turn a requested address into bytes from the image.
2. Symbol tables describe the layout of kernel structures and the addresses of global variables.
3. Templates and objects let the framework read a structure at a specific offset.
4. Plugins ask questions using those objects and format the answers.

The context is the container that holds layers, symbols, and configuration. The official documentation calls the context a container for all the layers and tables necessary to conduct memory analysis. A plugin receives a context and never opens the image file directly. This separation is the key architectural idea.

### Why the design exists

Memory analysis has two hard problems. First, addresses seen by a program are virtual. They must be translated to offsets in the capture file. Second, structure layouts change between operating system builds. A field that sits at one offset in one kernel build may sit elsewhere in another. Volatility solves the first problem with translation layers and the second with symbol tables. Plugins stay relatively simple because both problems are handled below them.

### A small vocabulary

- Layer: a body of data accessed by address. A data layer holds bytes. A translation layer maps an address from one layer to another.
- Template: a description of a structure's size, members, and offsets, with no data attached.
- Object: a template instantiated at an offset on a layer. Reading a member reads data from the image.
- Symbol: usually an address paired with a template. A symbol can refer to either part independently.
- Symbol table: a collection of symbols and types, stored in a JSON Intermediate Symbol Format (ISF) file.
- Plugin: a class that declares requirements, runs an analysis, and returns a TreeGrid.
- TreeGrid: the common result structure with named columns, typed values, and an indentation level for trees.
- Automagic: setup code that inspects the image and fills the context before a plugin runs.
- Configuration tree: the shared store of options used by the context, layers, plugins, and automagic.

### A first command

The command line interface is the usual entry point. The exact flags depend on the installed version, so check the help output first.

```bash
# Purpose: list the plugins available in the installed Volatility 3 build.
# Installation: pip install volatility3, or use the official standalone executable.
# Privileges: none for analysis of a working copy.
# Syntax: vol -l  (the flag may be -l or --list in your build; check vol --help)
vol -l
```

The output is a list of plugin names grouped by namespace, such as `windows.`, `linux.`, and `mac.`. Verified plugin names used in this vault include `windows.pslist`, `windows.pstree`, `windows.hashdump`, `linux.pslist`, `linux.pstree`, `linux.bash`, `linux.malfind`, `linux.ip.Addr`, `linux.ip.Link`, `mac.pslist`, `mac.pstree`, and `mac.ifconfig`. A plugin name is not portable across major versions. A Volatility 2 name such as `pslist` without a namespace is not a Volatility 3 command.

Common errors at this stage include a missing Python environment, a missing symbol directory, and misspelled plugin names. The expected result is a long list of names. If the list contains only generic framework plugins, the operating system plugins were not loaded. Check the installation path and the `volatility3/symbols` directory.

## Depth 2 — Technical internals

### The context

Volatility 3 was designed as a library. All state needed to run a plugin at a given time is held in an object derived from `ContextInterface`. The context contains two core components: layers of data and available symbols. It also holds the configuration tree and a collection of modules. A module binds a translation layer to a symbol table and a module offset.

This design has two practical consequences. First, a plugin can be reused inside another plugin or in a script because it does not own global state. Second, an image analyzed twice with different symbol tables produces different contexts. The context, not the image file alone, defines the analysis.

```mermaid
flowchart TD
  CTX["Context"] --> LAYERS["Layer container"]
  CTX --> SYMBOLS["Symbol space"]
  CTX --> CONFIG["Configuration tree"]
  CTX --> MODULES["Module container"]
  LAYERS --> DATA["Data layer: raw image"]
  LAYERS --> TRANS["Translation layer: kernel virtual"]
  TRANS --> DATA
  SYMBOLS --> ST["Symbol tables: ISF JSON"]
  MODULES --> BIND["Module binds layer and symbols"]
  BIND --> TRANS
  BIND --> ST
```

In the diagram, the context sits above four children. The layer container holds a directed graph whose end nodes are data layers and whose internal nodes are translation layers. The symbol space holds as many symbol tables as needed. The configuration tree carries options. The module container binds a layer, a symbol table, and an offset. A plugin normally asks for one module rather than assembling these pieces by hand.

### Memory layers and the layer graph

A memory layer is accessed by requesting data at a specific address. At the lowest level, data comes from a physical medium such as a capture file. Volatility represents layers as a directed graph. End nodes are data layers. Internal nodes are translation layers. A translation layer can have several dependencies, which allows a page file and a raw capture to combine into one virtual memory view.

Volatility 2 used address spaces that stacked linearly, one on top of another. The graph model is more general. For example, an Intel translation layer can map a virtual address to a physical address, then route that physical address either to the capture layer or to a swap layer. Calling `read()` on the top layer performs the whole chain automatically.

The mapping method is central. Calling `layer.mapping(offset, length, ignore_errors)` returns a list of non-overlapping chunks in order. Each chunk records the original offset, the translated offset, the original size, the translated size, and the lower layer. If part of the range cannot be mapped, an exception is raised unless `ignore_errors` is true. An investigator who understands `mapping()` can explain why a plugin sometimes prints an unreadable value for a structure field.

### Templates and objects

A template describes a structure without data: its size, its members, the offset of each member, and possibly the meaning of enumerated values. Applying a template at an offset on a layer constructs an object. In Volatility 3, object data is read once at construction time and then stays static. Volatility 2 re-read data on each access, which helped live analysis but cost performance and produced inconsistent snapshots. Volatility 3 requires an object to be reconstructed if changed data is needed.

Objects inherit from Python types. An integer object is a Python integer, so ordinary arithmetic and comparisons work naturally. Volatility-specific metadata such as the layer and offset lives in a read-only `vol()` dictionary. This detail matters when writing custom plugins or processing output in Python.

### Symbol tables

Most compiled programs carry debugging information that defines structure templates and global symbol addresses. Volatility reads a JSON ISF file that acts as an intermediary between Windows Program Database (PDB) files, Linux DWARF files, and the framework's internal Python types. The naming convention is `module!symbol`, which avoids the collisions of the older single-namespace profile system.

Symbol files can be plain `.json`, or compressed as `.json.gz` or `.json.xz`. Volatility decompresses them on use and caches content under the user's home directory in `.cache/volatility3`, or under `$XDG_CACHE_HOME/volatility3` when that variable is set. By default, symbol files live under `volatility3/symbols`. The directory is configurable in the framework and usually can be set in the user interface. ZIP archives are also searched.

For Windows, the framework identifies a symbol table from the PDB GUID and age recorded in the image. If no matching local table exists, Volatility may download the PDB from Microsoft's symbol server and convert it. For Linux and macOS, the identifier is the operating system banner string. The banner must match exactly, including compilation details. A generic table is not accepted as a substitute, because different kernel configurations produce different structures. This is why [[Volatility-Symbol-Tables]] and [[Volatility-Profiles-and-Symbols]] matter so much in practice.

### Plugins, requirements, and TreeGrid

A plugin is a class that inherits from `PluginInterface`. Volatility discovers plugins by importing files under plugin directories and finding classes that inherit from that interface. A plugin declares requirements as class methods. Common requirement types include a module requirement, a translation layer requirement, a symbol table requirement, a list requirement for filters, and a plugin requirement for reusing another plugin's code. Version requirements ensure that reused code has a compatible interface.

The `run()` method takes no direct parameters. Inputs come from the configuration tree, and the context is provided at initialization. `run()` returns a TreeGrid that declares column names and types and is populated by a generator. Column types are simple Python types plus format hints such as hexadecimal display. The generator yields tuples of an indentation level and the column values.

Every plugin returns a TreeGrid regardless of the user interface. Command-line renderers can display text, write SQLite databases, or write CSV. Web interfaces can emit JSON. An arrow or parquet renderer exists but needs an extra dependency and is not shipped in the standalone executable. This uniform result type is what makes Python post-processing straightforward.

### Automagic and the configuration tree

Automagic performs repetitive setup that is easy to get wrong. It can take a raw image, locate the kernel's memory map, create a kernel virtual translation layer, and supply an accurate symbol table. Automagic is modular and can be enabled or disabled by a library consumer. By default, the command-line interface chooses automagic based on the plugin requested, so Linux plugins receive Linux-specific automagic and Windows plugins receive Windows-specific automagic.

The configuration tree is the communication channel between the caller and the framework. Layers, plugins, and automagic use it to declare what they need and to receive values. Because layer names are dynamic, plugin code must read the chosen name from configuration rather than guessing it. This rule prevents subtle bugs when an image already contains layers with predictable names.

> [!note]+ Automagic is an aid, not proof
>
> Automagic chooses a plausible configuration. It does not verify that the chosen symbol table matches the investigative question. Record which symbols were used and verify them when a result will be relied upon.

## Depth 3 — Forensic analysis

### What is observable

Volatility plugins expose kernel-managed structures at the moment of capture. For example, `windows.pslist` and `linux.pslist` enumerate processes, `windows.pstree` and `linux.pstree` expose parent-child relationships, `windows.hashdump` extracts password hashes from the sampled registry hives, `linux.bash` reads shell history structures, `linux.malfind` reports suspicious memory regions, and `linux.ip.Addr`, `linux.ip.Link`, and `mac.ifconfig` expose network configuration. Each plugin observes a specific data source. The observation is limited to what that source contained at capture time.

### Artifact creation and storage location

Process lists come from kernel scheduling structures. Process trees come from parent pointers in those structures. Shell history comes from memory allocated by the shell process. Network configuration comes from kernel interface structures. Suspicious-region plugins examine page protections and executable headers in process address spaces. Understanding the source lets an investigator predict how an artifact was created and where it lived.

### Recovery method and reliability

Recovery means reading structures through the layer graph using the correct symbols. Reliability depends on three things: the image must contain the relevant pages, the symbol table must match the kernel, and the structures must not have been deliberately altered. A process that exited before capture may leave stale structures. A rootkit may unlink a process from the enumeration source. Therefore a process list is evidence of what the kernel tracked at capture time, not a complete census of everything that ever ran.

### Supported and unsupported conclusions

Supported conclusions are narrow. A process entry supports the statement that a structure for that process existed in the sampled kernel state. A parent identifier supports a statement about the recorded parent relationship. An extracted hash supports a statement about data present in the sampled hive. These statements do not prove who ran a command, when a person acted, or that the data was not modified before capture.

Unsupported conclusions include claims about exact human actions based only on timestamps, claims that a missing process never existed, and claims that a network address proves attribution. Clock drift and timezone settings affect timestamps. Address translation and network address translation affect addresses. Alternative explanations must be stated explicitly.

### Correlation

Correlation turns isolated observations into a stronger finding. A process observed in memory can be compared with a program file on disk. A shell command can be compared with a file timestamp. A network address can be compared with a packet capture. [[Memory-Disk-Correlation-Lab]] demonstrates this pattern. Each comparison must record which source supplied which fact and where disagreement remains.

## Depth 4 — Practical implementation

### Running plugins safely

Use a working copy, an output directory, and a recorded command line. The `-f` flag supplies the image file in most Volatility 3 builds. Global flags such as verbosity control logging. Plugin-specific flags appear after the plugin name. Always check `vol --help` and the plugin's help in the installed build before relying on a flag.

```bash
# Purpose: enumerate Windows processes from a verified working copy.
# Installation: Volatility 3 installed in a virtual environment.
# Privileges: read access to the working copy only.
# Output: text table on stdout; redirect into an analysis directory.
vol -f /cases/MEM-0001/working/mem.raw windows.pslist > /cases/MEM-0001/analysis/pslist.txt
```

Expected output is a table with columns such as a process identifier, a parent identifier, an image name, and timestamps. Column names and types can change between builds. Do not hard-code column positions in downstream scripts without checking the header of the actual run. If the command reports unsatisfied requirements, the automagic could not find a matching layer or symbol table. Use verbose output to see which requirement failed.

```bash
# Purpose: enumerate Linux processes and save structured output for parsing.
vol -f /cases/MEM-0002/working/mem.raw -r csv linux.pslist > /cases/MEM-0002/analysis/pslist.csv
```

The `-r` flag selects a renderer in many builds; verify the exact syntax in the installed version. Comma-separated output works well with Python's `csv` module. Text output is easier to read but harder to parse reliably.

### Processing output with Python

The following script reads a CSV export and reports duplicate process identifiers. It illustrates a common validation step. Validation status: NOT_TESTED. Run it on a real export after checking the header names in your build.

```python
import csv
from collections import Counter

path = "/cases/MEM-0001/analysis/pslist.csv"

with open(path, newline="", encoding="utf-8") as handle:
    rows = list(csv.DictReader(handle))

print("rows:", len(rows))
print("columns:", list(rows[0].keys()) if rows else [])

# Column names differ between Volatility builds. Adjust the key after inspection.
pid_key = "PID"
counts = Counter(row.get(pid_key, "") for row in rows)
duplicates = [pid for pid, count in counts.items() if pid and count > 1]
print("duplicate PID values:", duplicates)
```

The script opens the file read-only and prints diagnostics. It does not modify evidence. The objective is a quick consistency check. Dependencies are the Python standard library only. Key functions are `csv.DictReader` and `collections.Counter`. Expected output is a row count, a column list, and any duplicated identifiers. Error handling is minimal on purpose; a missing file raises an exception that the analyst investigates. A limitation is that duplicate identifiers do not by themselves prove malicious activity, because process identifiers can be reused after exit.

### Using Volatility as a library

The official documentation describes a library workflow: create a context, determine available plugins, determine required configuration options, set configuration, run automagic, run the plugin, then render the TreeGrid. This workflow supports automation across many images. It also makes the analyst's choices explicit in code, which improves reproducibility. A script that sets `automagic` to false and supplies a layer and symbol table by name is more deterministic than one that relies on automatic detection.

## Depth 5 — Advanced topics

### Automation and scale

Large caseloads benefit from a runner that executes a fixed plugin set over many images and writes each result to a structured store. Use a manifest that records image identifier, hash, plugin name, plugin version, framework version, symbol source, and output path. Store results separately from evidence. Build the runner so that a failed image does not stop the batch.

### Cross-source correlation

Memory findings become more useful when combined with disk and network sources. For example, an extracted hash from `windows.hashdump` can be compared with account data from a disk image, and network configuration from `linux.ip.Addr` can be compared with a packet capture. Use a common timeline with documented timezone handling. Never let a timestamp from one clock silently overwrite another.

### Anti-forensic indicators

An attacker can unlink a process from a kernel list, tamper with structure fields, or clear shell history. Volatility plugins that rely on a single enumeration source can miss such changes. Compare multiple sources where the installed build supports it. Treat disagreement between sources as a lead, not a conclusion. Document the possibility that the capture itself was incomplete.

### Encrypted and cloud evidence

Memory capture from a virtual machine may be stored in a hypervisor snapshot or a cloud provider's export format. The layer graph can combine several data sources, but the analyst must still verify that the capture represents the intended system at the intended time. Encryption can limit what a plugin can read. A symbol table mismatch can produce misleading values that look plausible.

### Research and emerging techniques

The framework is open source and actively developed. New plugins and renderers appear over time. When a result matters, consult the official documentation for the installed version and record the version. Contribute a symbol table or plugin only after testing against a documented synthetic image. Keep research findings separate from case findings.

## Common mistakes and misconceptions

- Assuming a Volatility 2 plugin name works in Volatility 3. Always list plugins in the installed build.
- Treating automagic output as verified. Record the symbol source and check it.
- Analyzing the original image instead of a working copy.
- Reading a timestamp as proof of a person's action.
- Ignoring unreadable or not-applicable result values. These values convey a real limitation.
- Hard-coding column positions in a parser. Column sets vary by build and plugin.
- Concluding that a process is absent because one list did not show it.

## Worked example: tracing one process row through the architecture

A concrete example makes the architecture easier to hold in mind. Assume an analyst runs `windows.pslist` against a working copy of a Windows image and receives a row containing a process identifier, a parent identifier, an image name, and two time values. The following chain produced that row.

1. The command line parsed `-f` and the plugin name into the configuration tree.
2. The plugin's `get_requirements()` declared a module requirement with Intel architectures.
3. Windows-specific automagic read the image, found a PDB identifier, and matched an Intermediate Symbol Format (ISF) file.
4. A data layer was created for the capture file. An Intel translation layer was created above it using a directory table base found in the image.
5. A module bound the translation layer to the symbol table at the kernel's offset.
6. The plugin's generator followed the kernel's process list, constructing an object for each entry.
7. Each object read its fields once from the layer graph. Missing or unreadable fields became special markers.
8. The generator yielded rows with an indentation level of zero and typed column values.
9. The TreeGrid was rendered as a text table on the terminal.

Every value in the report can be traced back through this chain. If a cell looks wrong, the analyst asks which step failed. A wrong identifier suggests step three. A missing page suggests step six. A mislabeled column suggests step nine. This is why architecture knowledge is practical rather than theoretical.

## Worked example: a symbol mismatch

Consider a second image where the same command returns rows, but every time value looks implausible. The plugin ran, so requirements were satisfied. The failure is not a crash; it is a wrong interpretation of bytes. The likely cause is a symbol table that matched a nearby build rather than the exact build. The framework read a field at an offset that belongs to a different member.

The correct response is to stop reporting values, return to the identifier, obtain the exact Program Database (PDB) file, rebuild the ISF table, and rerun from the preserved command manifest. The first output must be retained as derived evidence with a note that it was superseded. Never delete an earlier run simply because it looks wrong; the record of the error explains why the final result is trusted.

## Worked example: reusing a plugin

A third scenario shows why the library design matters. Suppose an analyst wants a report that lists processes and their parent identifiers in one file. Instead of writing new low-level code, the analyst runs `windows.pslist` and `windows.pstree` and joins their outputs by identifier in Python. Both plugins read related structures through the same context. Their agreement is more informative than either alone, because disagreement would reveal an enumeration inconsistency.

If the analyst instead writes a custom plugin, the documented pattern is to call the process enumeration plugin's class method from the new plugin's generator and declare a plugin requirement with a compatible version. The same context and the same module are passed explicitly. This avoids duplicating traversal logic and prevents two plugins from disagreeing because they implemented the walk differently.

## Reviewer checklist

A reviewer who did not run the commands should still be able to evaluate the work. Ask the following questions.

1. Is the image identifier and hash recorded, and was the analysis run on a working copy?
2. Is the Volatility version recorded, and was the plugin list captured from that build?
3. Is the symbol source recorded, and is the match status stated?
4. Are the exact commands and output paths preserved?
5. Are unreadable and not-applicable values preserved rather than replaced?
6. Are observation, interpretation, and assumption in separate paragraphs?
7. Are alternative explanations listed for each important finding?
8. Is derived output stored outside the evidence directory?
9. Are timestamps normalized with a documented timezone and clock-drift caveat?
10. Can a second analyst reproduce the result from the record?

If any answer is no, the analysis is incomplete even if the plugin output looks clean. Architecture knowledge supports each of these checks because it explains what the framework did and what it could not do.

## Summary

Volatility 3 separates concerns. Layers handle addresses. Symbol tables handle structure layouts. Templates and objects read structures. Plugins ask questions and return TreeGrids. Automagic fills the context, and the configuration tree carries options. This architecture explains both the power and the limits of the tool. A careful investigator records the context, verifies symbols, preserves evidence, and interprets output with explicit alternatives. The companion notes [[Volatility-Layer-Architecture]], [[Volatility-Translation-Layers]], [[Volatility-Plugin-Architecture]], and [[Volatility-Output-Interpretation]] expand each part.

## References

- [Volatility 3 Documentation](https://volatility3.readthedocs.io/en/latest/) — Volatility Foundation. Accessed 2026-11-27.
- [Volatility 3 Basics](https://volatility3.readthedocs.io/en/latest/basics.html) — Volatility Foundation. Accessed 2026-11-27.
- [Changes between Volatility 2 and Volatility 3](https://volatility3.readthedocs.io/en/latest/vol2to3.html) — Volatility Foundation. Accessed 2026-11-27.
- [Volatility 3 source repository](https://github.com/volatilityfoundation/volatility3) — Volatility Foundation. Accessed 2026-11-27.
- [Creating New Symbol Tables](https://volatility3.readthedocs.io/en/latest/symbol-tables.html) — Volatility Foundation. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Historical guidance. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [Python 3 Documentation](https://docs.python.org/3/) — Python Software Foundation. Accessed 2026-11-27.
