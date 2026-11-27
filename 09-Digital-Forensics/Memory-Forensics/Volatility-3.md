---
title: Volatility 3
aliases:
  - Volatility3
  - Vol 3
tags:
  - digital-forensics
  - memory-forensics
  - volatility
  - tool
type: tool
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Memory Forensics
difficulty: intermediate
---

# Volatility 3

> [!info]+ Key idea
>
> Volatility 3 is the current open-source memory forensics framework. It replaces profiles and stacked address spaces with symbol tables and a graph of memory layers. Use the plugin list of the installed build as the authority for plugin names, and never carry a Volatility 2 plugin name forward without checking.

## Introduction

This note is a practical reference for Volatility 3 itself: how to install it, how the command line is shaped, what the verified plugin names are, and how to read its behavior. The framework internals are covered in [[Volatility-Architecture]], [[Volatility-Layer-Architecture]], and [[Volatility-Plugin-Architecture]]. The acquisition step that produces the image is covered in [[Memory-Acquisition-Workflow]] and [[Memory-Dump-Formats]].

> [!warning]+ Authorized use only
>
> Analyze only images you are authorized to examine. Use a verified working copy. Record the image identifier, hash, tool version, plugin names, and every output path.

## Depth 1 — Fundamentals

### What Volatility 3 is

Volatility 3 is a framework for analyzing volatile memory captures. It is open source and maintained by the Volatility Foundation. The framework reads a raw or structured memory image and reconstructs operating system structures. Investigators use it to answer questions about processes, command history, network configuration, credentials, and suspicious memory regions.

The tool has two interfaces. The command-line interface is called `vol` in most installations. The Python package can also be imported as a library. The official documentation describes a library workflow for creating a context, selecting plugins, setting configuration, running automagic, running a plugin, and rendering results. Both interfaces use the same underlying framework.

### Why a new major version

Volatility 2 was widely used but had design limits. Profiles combined all symbol information into one Python file. Address spaces stacked in a single line. Objects re-read data on every access. Volatility 3 was designed as a library with independent components. It uses symbol tables from debugging formats, a graph of layers, and objects that read data once. These changes make results more reproducible and make new operating system support easier to add.

### Installation basics

Installation depends on the environment. A virtual environment keeps dependencies isolated and makes the version easy to record.

```bash
# Purpose: install Volatility 3 in an isolated Python environment.
# Installation: requires Python 3 and pip.
# Privileges: normal user; write access to the chosen virtual environment directory.
# Syntax: python -m venv <dir>; activate; pip install <package>
python -m venv /labs/venv-vol
source /labs/venv-vol/bin/activate
python -m pip install volatility3
vol --help
```

On Windows, activation uses a PowerShell script instead of `source`:

```powershell
# Purpose: activate the virtual environment on Windows PowerShell.
& C:\labs\venv-vol\Scripts\Activate.ps1
vol --help
```

Expected output from `vol --help` is a usage block listing global options and a short description. If the command is not found, the environment is not active or the package was installed elsewhere. A standalone executable also exists. It bundles dependencies but may not include optional renderers that need extra packages.

### Listing plugins

The plugin list is the authority for available commands. It is grouped by namespace.

```bash
# Purpose: list all plugins present in the installed build.
vol -l
```

The exact list flag can differ between builds. Check `vol --help` if `-l` is rejected. Verified plugin names used in this vault are listed in the next section. The official documentation also documents helper plugins such as `frameworkinfo`, `banners`, and `isfinfo`. These names come from the official documentation accessed on 2026-11-27; confirm them in the installed build before relying on them.

### Verified plugin names

The following names are verified from the style guide and official tutorials. Treat them as the safe set for this vault.

| Namespace | Plugin name | Question it answers |
|---|---|---|
| windows | `windows.pslist` | Which processes does the kernel list report? |
| windows | `windows.pstree` | What parent-child relationships are recorded? |
| windows | `windows.hashdump` | What password hashes are present in sampled registry data? |
| linux | `linux.pslist` | Which tasks does the kernel list report? |
| linux | `linux.pstree` | What parent-child relationships are recorded? |
| linux | `linux.bash` | What shell history structures are present? |
| linux | `linux.malfind` | Which regions show suspicious protection or headers? |
| linux | `linux.ip.Addr` | What addresses are assigned to interfaces? |
| linux | `linux.ip.Link` | What link-layer configuration is recorded? |
| mac | `mac.pslist` | Which processes does the kernel list report? |
| mac | `mac.pstree` | What parent-child relationships are recorded? |
| mac | `mac.ifconfig` | What network interface configuration is recorded? |

> [!important]+ No plugin name is assumed
>
> A Volatility 2 name such as `pslist`, `netstat`, or `dlllist` without an operating system namespace is not a verified Volatility 3 command. Do not claim a result from a plugin you did not run.

## Depth 2 — Technical internals

### Command line shape

A Volatility 3 command usually has the form shown below. The order of global options and the plugin name can vary slightly by build, so help output wins.

```bash
vol -f <image> [-v] [-r <renderer>] <plugin> [plugin options]
```

- `-f` supplies the location of the memory image.
- `-v` increases verbosity. Repeated use may increase the level further.
- `-r` selects an output renderer such as text, CSV, JSON, or SQLite in builds that support it.
- `<plugin>` is a namespaced plugin name from `vol -l`.
- Plugin options follow the plugin name and are specific to that plugin.

The global options populate the configuration tree. The plugin declares requirements, and automagic tries to satisfy them. If a requirement remains unsatisfied, the framework reports it instead of guessing. This is a safety feature: a wrong symbol table can yield plausible but incorrect structures.

### Namespaces

Plugins are grouped by operating system namespace. The prefix tells the framework which automagic and symbol convention to use. A Windows plugin expects a Windows symbol table identified by a PDB GUID and age. A Linux or macOS plugin expects a banner string match. Running a Linux plugin against a Windows image will fail or produce no useful rows because the wrong automagic runs.

### What happens during one command

The diagram below traces a single invocation. Each step maps to a framework component described in [[Volatility-Architecture]].

```mermaid
flowchart TD
  A["User enters vol command"] --> B["CLI builds configuration tree"]
  B --> C["Plugin declares requirements"]
  C --> D["Automagic inspects image"]
  D --> E["Layer created from image data"]
  E --> F["Symbol table matched to image"]
  F --> G["Plugin run reads objects"]
  G --> H["TreeGrid produced"]
  H --> I["Renderer writes text or CSV"]
```

The CLI builds the configuration tree first. The plugin then declares what it needs through `get_requirements()`. Automagic inspects the image and creates a layer and a matching symbol table. Only then does `run()` execute and produce a TreeGrid. The renderer has no knowledge of the analysis; it only formats typed columns. This pipeline explains why a symbol mismatch fails before output, and why output files have predictable structure.

### Image formats and data layers

Volatility 3 can read several capture formats through data layers. A raw capture is a flat sequence of physical bytes. LiME (Linux Memory Extractor) output includes a header that describes where each chunk belongs. Other formats may be produced by hypervisor snapshots or specialized tools. The layer that reads the file translates a physical address into a file offset. Translation layers then map virtual addresses onto those physical addresses.

The official basics documentation gives a worked example in which a raw memory image in LiME format and a page file combine into one Intel virtual memory layer. When the top layer is read, it first applies Intel address translation, then decides whether the physical address lives in the capture or the swap file, and finally applies the file format's own offset calculation. An analyst who understands this chain can explain why a region may be unreadable: a page may have been swapped out or never captured.

### Renderers and output contracts

Every plugin returns a TreeGrid with named columns and typed values. Renderers convert that structure into a presentation. The command-line renderer can print a table. Other renderers can write CSV, JSON, or SQLite. An arrow or parquet renderer exists but needs an optional dependency and is not part of the standalone executable.

TreeGrid values include special markers for missing data. An unreadable value means the bytes could not be read. An unparsable value means the bytes were read but could not be interpreted. A not-applicable value means the field does not make sense for that row. A not-available value means the information cannot be provided in this run but might be available later with better symbols. These markers are evidence of a limitation. Do not silently replace them with zero or empty strings in reports.

## Depth 3 — Forensic analysis

### What each verified plugin observes

`windows.pslist`, `linux.pslist`, and `mac.pslist` enumerate process or task structures from the kernel's tracking data. `windows.pstree`, `linux.pstree`, and `mac.pstree` read parent relationships from those structures. `windows.hashdump` reads hash material from registry-related memory data. `linux.bash` reads shell command history structures. `linux.malfind` examines memory ranges for protection and header patterns that may indicate injected code. `linux.ip.Addr` and `linux.ip.Link` read interface configuration, while `mac.ifconfig` does the same for macOS.

Each plugin has a single source. A process list is not a complete history of execution. A shell history structure is not a guarantee that a command completed. An interface address is not proof of ownership or geographic location. State the source of each observation in the report.

### Artifact creation

Kernel structures are created when processes start, threads are scheduled, sockets are configured, and modules load. User-space programs create shell history buffers. The operating system updates these structures continuously. A memory image captures one moment. The plugin reads the captured state, not the live state.

### Reliability and limitations

Reliability depends on symbol accuracy, page availability, and structure integrity. A symbol mismatch can shift field reads so that a timestamp or identifier comes from the wrong bytes. A missing page produces an unreadable marker. Deliberate tampering can remove an entry from the enumeration source. Kernel address space layout randomization changes where global symbols reside, which is why modern plugins rely on symbol tables rather than fixed offsets.

### Supported conclusions

A result supports a statement about captured state. For example, a row from `linux.bash` supports the statement that a history entry existed in memory at capture time. It does not prove which person entered the command, whether the command succeeded, or when the person acted. Timestamps need timezone and clock-drift context. Multiple sources must agree before a strong conclusion is written.

### Alternative explanations

Common alternatives include normal administrative activity, stale structures from exited processes, incomplete capture, and tooling error. When a suspicious region is reported, alternatives include legitimate just-in-time compilation, packed commercial software, and memory reuse. State these alternatives before concluding malicious behavior.

## Depth 4 — Practical implementation

### A complete Windows session

The following sequence assumes an authorized lab image and a verified working copy. Each command writes to a separate analysis directory.

```bash
# Purpose: run three verified Windows plugins and save separate outputs.
# Installation: volatility3 in an activated virtual environment.
# Privileges: read-only on the working copy.
# Expected output: three files containing tables or CSV rows.
mkdir -p /cases/MEM-0001/analysis
vol -f /cases/MEM-0001/working/mem.raw windows.pslist  -r csv > /cases/MEM-0001/analysis/pslist.csv
vol -f /cases/MEM-0001/working/mem.raw windows.pstree  -r csv > /cases/MEM-0001/analysis/pstree.csv
vol -f /cases/MEM-0001/working/mem.raw windows.hashdump -r csv > /cases/MEM-0001/analysis/hashdump.csv
```

Interpretation proceeds file by file. First check that each file has a header row and more than zero data rows. Then check whether timestamps are in a consistent timezone. Then compare process identifiers between the list and the tree. A disagreement is a lead to investigate, not an error to hide. The `-r csv` flag must be confirmed in the installed build; if unsupported, use text output and adapt the parser.

### A Linux session

```bash
# Purpose: enumerate Linux tasks, history, and network configuration.
vol -f /cases/MEM-0002/working/mem.raw linux.pslist   -r csv > /cases/MEM-0002/analysis/pslist.csv
vol -f /cases/MEM-0002/working/mem.raw linux.pstree   -r csv > /cases/MEM-0002/analysis/pstree.csv
vol -f /cases/MEM-0002/working/mem.raw linux.bash     -r csv > /cases/MEM-0002/analysis/bash.csv
vol -f /cases/MEM-0002/working/mem.raw linux.ip.Addr -r csv > /cases/MEM-0002/analysis/ip_addr.csv
vol -f /cases/MEM-0002/working/mem.raw linux.ip.Link -r csv > /cases/MEM-0002/analysis/ip_link.csv
vol -f /cases/MEM-0002/working/mem.raw linux.malfind -r csv > /cases/MEM-0002/analysis/malfind.csv
```

A Linux image needs an exact banner match. If automagic cannot find a symbol table, run the documented `banners` helper to read the banner string, then locate the matching kernel debugging package and convert it with `dwarf2json`. See [[Volatility-Symbol-Tables]] for details.

### Parsing results with Python

The script below reads several CSV exports and builds a simple count of rows per plugin. It also flags any file with no data rows. Validation status: NOT_TESTED. Adjust file names and column keys after inspecting real headers.

```python
import csv
from pathlib import Path

analysis = Path("/cases/MEM-0002/analysis")

for name in ["pslist", "pstree", "bash", "ip_addr", "ip_link", "malfind"]:
    path = analysis / f"{name}.csv"
    if not path.exists():
        print(name, "MISSING")
        continue
    with path.open(newline="", encoding="utf-8") as handle:
        rows = list(csv.DictReader(handle))
    status = "EMPTY" if not rows else f"{len(rows)} rows"
    print(f"{name}: {status}")
```

The objective is a fast completeness check before interpretation. Dependencies are the Python standard library. The key functions are `Path.exists()` and `csv.DictReader`. Expected output is one line per plugin. An empty file suggests a plugin failure, a symbol problem, or a genuinely absent artifact; these cases must be distinguished by reading the command's error output. The script is read-only with respect to evidence. Its main limitation is that row count says nothing about accuracy.

### Error handling

Common failures and responses:

- Command not found: activate the environment or use the full path to `vol`.
- Unsatisfied requirement: check symbols and image location; run with more verbosity.
- No rows: confirm the correct operating system namespace and a valid symbol table.
- Parser error: inspect the header; column names vary between builds.
- Renderer rejected: check `vol --help` for the supported renderer flag.

## Depth 5 — Advanced topics

### Reproducible runs

Record a command manifest for every case. Include the framework version from `vol --version` if available, the plugin list output, the image hash, the symbol source, and the exact command line. Re-running the same manifest should produce the same output. If it does not, investigate version drift or symbol cache changes.

### Using the library interface

Automation across many images benefits from the library workflow documented by the project. Create a context, find available plugins, inspect requirements, set configuration values, run automagic, run the plugin, and render the TreeGrid. Because the context is self-contained, several images can be processed in separate contexts in one process. Keep derived output in a structured store such as SQLite for later querying.

### Timeline construction

Volatility output can feed a timeline. Normalize each timestamp to Coordinated Universal Time (UTC), record the original timezone, and note clock drift uncertainty. Combine memory timestamps with file system timestamps documented in `05-File-System-Analysis/` only after documenting each source. A timeline is an analytical product, not original evidence.

### Anti-forensics

An attacker may clear shell history, unlink processes, or spoof structure fields. Cross-check `linux.bash` against disk-resident history files where available. Compare `windows.pslist` and `windows.pstree` for consistency. Treat a clean result with suspicion when other evidence suggests activity. Document the enumeration source used by each plugin so that a reviewer knows what an attacker could have altered.

### Performance

Large images make symbol cache creation and scanning slow. The symbol cache is stored in the user's home directory and can be reused. A first run that builds a large cache may be interrupted safely and restarted. Plan disk space for both the cache and derived outputs. Never place derived output inside the evidence directory.

## Common mistakes

- Assuming plugin names from tutorials written for Volatility 2.
- Running a Windows plugin on a Linux image, or the reverse.
- Ignoring unreadable and not-applicable values.
- Treating automagic success as symbol verification.
- Forgetting to record the tool version and plugin list.
- Writing output back into the evidence directory.

## Worked example: a Windows triage session

An analyst receives a working copy of a Windows image with an acquisition record. The first action is to record the tool version and the plugin list. The version string and the list both come from the installed build, not from a tutorial. The analyst then checks that the image hash in the record matches the working copy before running anything.

The first plugin is `windows.pslist`. The command uses `-f` for the image path and a structured renderer for output. Standard error goes to a separate log. The analyst reads the header of the export before forming any conclusion, because column names differ between builds. A row count of zero is not interpreted as an empty system; it triggers a check of the symbol match and the verbose log.

The second plugin is `windows.pstree`. The analyst compares parent identifiers with the first export. Agreement supports a statement about the recorded kernel view. Disagreement is logged as a lead. The third plugin is `windows.hashdump`. Because its output is sensitive, the analyst restricts access to the file and records who opened it. No hash is described as cracked or as belonging to a specific person without separate evidence.

The final product is a short note that lists the commands, the observed rows, the limitations, and the alternatives. The note does not claim that a person acted at a particular time. It states that the captured kernel view recorded certain structures.

## Worked example: a Linux image without symbols

A second case uses a Linux image. `vol -l` confirms that `linux.pslist` and `linux.malfind` are present. The first run fails with an unsatisfied requirement. The verbose log shows that no symbol table matched the image banner. The analyst runs the documented `banners` helper and records the exact string, including compilation details.

The next step is not to pick a similar kernel. The analyst locates the distribution's debugging package for that exact build, converts the DWARF (Debugging With Arbitrary Record Format) file with `dwarf2json`, and places the resulting JSON file under the `linux` symbol directory. Running the documented `isfinfo` helper confirms that the file is visible. The plugin is then rerun from the same working copy with the same command line. Both the failed and successful logs are preserved.

This example shows that tool competence includes knowing when not to produce output. A wrong symbol table yields plausible values that are harder to detect than a clean failure.

## Command flag discipline

Global flags and plugin flags are easy to mix up. The following rules reduce errors.

- Put global flags before the plugin name.
- Put plugin-specific flags after the plugin name.
- Confirm each flag with `vol --help` and the plugin's help output in the installed build.
- Do not copy a flag from a Volatility 2 command; the interfaces differ.
- Record the exact command line, including redirection, in the case notes.
- Keep standard output and standard error in separate files so that diagnostic messages are not lost.

A common mistake is to assume that a renderer flag is universally spelled the same way. If the installed build rejects it, use text output and adapt the parser rather than guessing another flag. The export format is an analytical convenience; the plugin result is what matters.

## Version drift and reproducibility

Frameworks change. A plugin name, a column name, or a renderer can change between releases. A case record should therefore include the version string captured at the time of the run. If a review happens months later, the reviewer can tell whether a different build could explain a discrepancy.

Reproducibility also depends on the symbol cache. Volatility caches symbol identifiers in the user's home directory. Two analysts using the same symbols directory but different user accounts may see different cache states. A first run can be slower while the cache is built. This does not change plugin output, but it can change timing and diagnostic messages. Record the cache location when a symbol problem is investigated.

## Practical limits of the command-line interface

The command-line interface is optimized for single-image work. It selects automagic by plugin namespace and does not let the user choose a different automagic stack from the command line in the same way a library consumer can. For large batches, a script that creates a context per image and sets configuration explicitly is more deterministic. The library workflow is documented by the project and should be adapted to the installed version rather than copied from an old example.

Another limit is that a plugin does not validate the investigative question. A correct plugin can answer the wrong question. Write the question down before choosing the plugin, and revisit it after reading the output. If the output does not answer the question, the failure is in selection, not necessarily in tooling.

## Frequently asked questions

### Does Volatility 3 need a profile for every image?

No. Volatility 3 replaced profiles with symbol tables. Windows tables are matched by a Program Database identifier found in the image. Linux and macOS tables are matched by an exact banner string. An analyst still needs the right symbol file, but the selection mechanism is different from the older profile workflow.

### Can I use a plugin name from an old tutorial?

Only after confirming it with `vol -l` in the installed build. A bare name without an operating system namespace is not a verified Volatility 3 command. A name from another major version may not exist at all. Record the plugin list in the case notes.

### Why did my plugin return no rows?

Possible causes include a wrong namespace, a missing or mismatched symbol table, an incomplete capture, or a genuinely absent artifact. Check verbose output before interpreting an empty result. An empty result is not proof that an activity never happened.

### What does the renderer change?

The renderer changes presentation, not analysis. Every plugin produces a TreeGrid. Text output is easy to read, while CSV or JSON output is easier to parse. Choose a renderer based on how the result will be used, and preserve the exact command.

### Is a standalone executable better than a Python installation?

Neither is better in all cases. The standalone executable is easy to deploy and bundles dependencies. It may not include optional renderers that need extra packages. A virtual environment makes the version explicit and easy to record. Use the option that supports reproducibility in your laboratory.

### Why is the symbol cache in my home directory?

The official documentation states that the cache location cannot currently be changed. It holds compressed symbol content and an identifier mapping. Two accounts on the same machine can have different cache states. Record the cache location when troubleshooting symbol problems.

### Can I analyze a page file with the image?

Yes, where the installed framework supports it. A translation layer can have several dependencies, so a virtual address can be satisfied from the capture or from a page file. Record both sources and their hashes. A missing page file often explains unreadable values.

### Does a successful run prove the acquisition was correct?

No. A successful run shows that the framework could read the container and find matching symbols. It does not establish that the image was collected from the intended system or that the original state was authentic. Acquisition records and hashes support those claims.

## Summary

Volatility 3 is a library-driven framework with namespaced plugins, symbol tables, a layer graph, and uniform TreeGrid output. Installation in a virtual environment, a recorded plugin list, and a verified working copy form the basis of sound practice. The verified plugin names in this note are the safe starting set. Always confirm names and flags in the installed build, and interpret every result as a statement about captured state with explicit alternatives.

## References

- [Volatility 3 Documentation](https://volatility3.readthedocs.io/en/latest/) — Volatility Foundation. Accessed 2026-11-27.
- [Volatility 3 Basics](https://volatility3.readthedocs.io/en/latest/basics.html) — Volatility Foundation. Accessed 2026-11-27.
- [Changes between Volatility 2 and Volatility 3](https://volatility3.readthedocs.io/en/latest/vol2to3.html) — Volatility Foundation. Accessed 2026-11-27.
- [Windows Getting Started Tutorial](https://volatility3.readthedocs.io/en/latest/getting-started-windows-tutorial.html) — Volatility Foundation. Accessed 2026-11-27.
- [Linux Getting Started Tutorial](https://volatility3.readthedocs.io/en/latest/getting-started-linux-tutorial.html) — Volatility Foundation. Accessed 2026-11-27.
- [macOS Getting Started Tutorial](https://volatility3.readthedocs.io/en/latest/getting-started-mac-tutorial.html) — Volatility Foundation. Accessed 2026-11-27.
- [Volatility 3 source repository](https://github.com/volatilityfoundation/volatility3) — Volatility Foundation. Accessed 2026-11-27.
- [NIST SP 800-86](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Historical guidance. Accessed 2026-11-27.
