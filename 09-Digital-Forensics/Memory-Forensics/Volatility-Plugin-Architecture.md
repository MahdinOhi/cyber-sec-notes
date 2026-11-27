---
title: Volatility Plugin Architecture
aliases:
  - Volatility Plugin Design
  - Volatility PluginInterface
tags:
  - digital-forensics
  - memory-forensics
  - volatility
  - plugins
type: architecture
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Memory Forensics
difficulty: advanced
---

# Volatility Plugin Architecture

> [!info]+ Key idea
>
> A Volatility 3 plugin is a class that declares requirements, reads objects from a context, and returns a TreeGrid. Requirements let automagic and the user interface supply layers, symbols, and filters. The uniform result contract is what makes plugins reusable, scriptable, and comparable across operating systems.

## Introduction

Plugins are the analysis surface of Volatility 3. Everything below them (layers, symbols, templates, objects) exists so that a plugin can ask a focused question. This note explains how plugins are discovered, configured, executed, and reused. It also explains how to read plugin output as an analyst and how to write a small plugin or automation script. Read [[Volatility-Architecture]] first for the overall context and [[Volatility-Output-Interpretation]] for result interpretation.

> [!warning]+ Scope of plugin development
>
> Custom plugins in this vault are for authorized laboratory images. Do not write code that modifies evidence. Derived output belongs in a separate analysis directory.

## Depth 1 — Fundamentals

### The role of a plugin

The official documentation defines a plugin as the means of requesting data from the user interface and then carrying out a specific analysis on a context. The context contains whatever symbol tables and memory layers are available. Communication between the interface and the framework happens through the configuration tree. After running, the plugin returns a TreeGrid.

This definition has four consequences.

1. A plugin never opens the image file directly.
2. A plugin asks for the layers and symbols it needs through requirements.
3. A plugin does not know whether a human, a command line, or a web interface called it.
4. A plugin returns typed columns, not formatted text.

### Plugin discovery

Volatility finds plugins by importing files under its plugin directories and using any class that inherits from `PluginInterface`. Plugins are grouped by namespace such as `windows.`, `linux.`, and `mac.`. The command `vol -l` lists the plugins in the installed build. Because discovery depends on installed code, a plugin name from a tutorial may not exist locally. Always verify with the installed build.

Verified plugin names in this vault include `windows.pslist`, `windows.pstree`, `windows.hashdump`, `linux.pslist`, `linux.pstree`, `linux.bash`, `linux.malfind`, `linux.ip.Addr`, `linux.ip.Link`, `mac.pslist`, `mac.pstree`, and `mac.ifconfig`. Each name maps to a class that follows the architecture described here.

### The three parts of a plugin

Every conventional plugin has three parts.

- `get_requirements()` is a class method that declares what the plugin needs. It can be called before an instance exists.
- `run()` is the entry point. It takes no direct parameters; inputs come from configuration, and the context is supplied at initialization.
- A generator does the main processing and yields rows for the TreeGrid.

A plugin may also declare `_version` and `_required_framework_version` as tuples. These support semantic version checks when one plugin reuses another.

### A minimal skeleton

The following skeleton shows the shape without implementing an analysis. Validation status: NOT_TESTED. It is a teaching outline, not a runnable plugin.

```python
from volatility3.framework import interfaces, renderers
from volatility3.framework.configuration import requirements

class ExamplePlugin(interfaces.plugins.PluginInterface):
    _version = (1, 0, 0)
    _required_framework_version = (2, 0, 0)

    @classmethod
    def get_requirements(cls):
        return [
            requirements.ModuleRequirement(
                name="kernel",
                description="Kernel module for the target image",
                architectures=["Intel32", "Intel64"],
            ),
        ]

    def run(self):
        return renderers.TreeGrid(
            [("PID", int), ("Name", str)],
            self._generator(),
        )

    def _generator(self):
        # Real plugins read objects from the context here.
        yield (0, (0, "example"))
```

The class inherits from `PluginInterface`. The requirement asks for a kernel module. `run()` declares two columns and points to a generator. The generator yields a tuple with an indentation level and the column values. A real plugin replaces the placeholder with object reads and exception handling.

## Depth 2 — Technical internals

### Requirements in detail

Requirements are declarations of configuration values. The framework and the user interface use them to build command-line options and to decide which automagic to run. Common types include the following.

- `ModuleRequirement` asks for a module, which binds a translation layer to a symbol table at a module offset. It has subrequirements for a translation layer and a symbol table.
- `TranslationLayerRequirement` asks for a layer of a given architecture. The value stored in configuration is the layer's name.
- `SymbolTableRequirement` asks for a symbol table, usually populated as a sibling of a layer by automagic.
- `ListRequirement` accepts a list of values such as process identifiers to include. The `optional` flag allows the plugin to run without it.
- `PluginRequirement` declares reuse of another plugin's code and a compatible version. It does not consume configuration data.
- `VersionRequirement` checks that a framework or component version is acceptable.

The official documentation notes that layer names are dynamic. Plugin code must read the name from configuration, not guess it. This rule prevents errors when a context already contains layers from a previous step.

```mermaid
flowchart TD
  UI["User interface"] --> CFG["Configuration tree"]
  P["Plugin get_requirements"] --> CFG
  AM["Automagic"] --> CFG
  CFG --> LAYER["Layer value"]
  CFG --> SYMBOL["Symbol table value"]
  CFG --> FILTER["Optional filter value"]
  LAYER --> RUN["Plugin run"]
  SYMBOL --> RUN
  FILTER --> RUN
  RUN --> TG["TreeGrid"]
  TG --> R["Renderer: text CSV JSON SQLite"]
```

The diagram shows that the configuration tree is the meeting point for the interface, the plugin, and automagic. The plugin declares needs, automagic fills what it can, and the user interface supplies the rest. `run()` reads the final values and produces a TreeGrid. The renderer sees only typed columns.

### The run method and TreeGrid

`run()` returns an unpopulated TreeGrid that names columns and their types. Simple types are integers, strings, bytes, floats, and booleans. Format hints such as hexadecimal display tell the interface how a value should be shown, but do not guarantee a particular presentation. The generator supplies rows lazily, which keeps memory use low for large images.

A TreeGrid row is a tuple. The first element is an indentation level used by tree-style output such as `pstree`. The remaining elements are the column values in declared order. A reviewer who understands this contract can parse exported output without guessing at separators in formatted text.

### Missing-value markers

Renderers define special values for absent data. These are part of the framework's safety design.

| Marker | Meaning | Analytical consequence |
|---|---|---|
| Unreadable | Bytes could not be read from a layer | The page may be missing, swapped, or protected |
| Unparsable | Bytes were read but could not be interpreted | Structure layout may not match the symbols |
| NotApplicable | The field does not make sense for this row | Normal for some row types |
| NotAvailable | The value cannot be provided in this run | Better symbols or a newer plugin may supply it |

These markers must survive into reports. Replacing them with blank cells hides a limitation. When a plugin outputs a marker, state what it means before drawing a conclusion.

### Reusing plugin code

Plugins can expose class methods that other plugins call. The official simple-plugin guide uses `PsList` as an example: it provides a class method to list processes and a class method to create a process identifier filter. A consumer plugin passes a context, layer name, symbol table, and optional filter explicitly because the code must be portable. This pattern avoids duplicating traversal logic and keeps enumeration consistent across plugins.

Version requirements protect this reuse. Semantic versioning means a compatible major version and a minor version at least as high as the declared one. A plugin that depends on another plugin's class methods should declare the minimum version it needs.

### Automagic interaction

Automagic runs before a plugin to populate the context. The command-line interface selects automagic based on the plugin namespace. Linux plugins receive Linux-specific automagic and Windows plugins receive Windows-specific automagic. A library consumer can enable or disable automagic, which makes a script deterministic when it supplies its own layer and symbols.

Automagic does not decide which plugin answers the investigative question. That remains an analyst decision described in [[Volatility-Plugin-Selection]].

## Depth 3 — Forensic analysis

### Observation source of each plugin

Each verified plugin reads a defined source.

- `windows.pslist`, `linux.pslist`, `mac.pslist`: kernel process or task tracking structures.
- `windows.pstree`, `linux.pstree`, `mac.pstree`: parent relationship fields in those structures.
- `windows.hashdump`: hash material in sampled registry data.
- `linux.bash`: shell history structures in process memory.
- `linux.malfind`: page protection and header patterns in process address spaces.
- `linux.ip.Addr`, `linux.ip.Link`, `mac.ifconfig`: kernel interface configuration structures.

An analyst should be able to name the source for every row in a report. This is what separates observation from interpretation.

### Artifact creation and storage

Kernel tracking structures are created by operating system operations such as process creation and scheduling. Shell history is created by user-space programs. Interface configuration is created by boot and network management. All of these reside in volatile memory and are captured only if the acquisition includes the relevant pages. The plugin reads the captured copy, not the original running system.

### Reliability

Reliability depends on matching symbols, captured pages, and unaltered structures. A wrong symbol table can produce values that look valid but come from the wrong offsets. A missing page yields an unreadable marker. An attacker who removes a process from the tracking list will not appear in a list plugin. Therefore a plugin result is evidence about the captured kernel view, not proof of total system state.

### Supported conclusions

A process row supports a statement that a structure for that process was present in the sampled view. A tree row supports a statement about the recorded parent. A hash row supports a statement that hash material was present. None of these prove a person's identity or intent. Identity attribution needs separate evidence such as account records or logs.

### Alternative explanations

- A missing process may have exited, been unlinked, or never been captured.
- An unusual parent relationship may be normal for a service manager or container runtime.
- A suspicious region may be legitimate application behavior.
- A shell history entry may be stale or synthesized.

State alternatives in the same section as the finding. Do not relegate them to a footnote.

## Depth 4 — Practical implementation

### Inspecting a plugin's requirements in Python

The library workflow documented by the project lets a script discover a plugin's requirements before running it. The documented sequence is: create a context, determine which plugins are available, determine what configuration a plugin requires, set that configuration in the context, use automagic to complete the configuration, run the plugin, and render the TreeGrid.

This vault does not provide a copy-paste code block for that sequence. Import paths and helper names vary between Volatility 3 releases, and an unverified snippet would be presented as runnable code when it is not. Consult `using-as-a-library.html` for the installed version and adapt the example there. Record the version and the exact script in the case manifest. This restraint is deliberate: untested code must not be presented as working code.

### A safe pattern for processing TreeGrid-derived CSV

The following script is fully runnable with the Python standard library. It reads a plugin export, counts missing-value markers, and writes a summary to a new file in the analysis directory. Validation status: NOT_TESTED against a real export.

```python
import csv
from pathlib import Path

analysis = Path("/cases/MEM-0003/analysis")
source = analysis / "pslist.csv"
target = analysis / "pslist_quality.txt"

markers = {"Unreadable", "Unparsable", "NotApplicable", "NotAvailable"}
counts = {name: 0 for name in markers}
rows = 0

with source.open(newline="", encoding="utf-8") as handle:
    for row in csv.DictReader(handle):
        rows += 1
        for value in row.values():
            text = str(value)
            for name in markers:
                if name.lower() in text.lower():
                    counts[name] += 1

with target.open("w", encoding="utf-8") as handle:
    handle.write(f"rows: {rows}\n")
    for name, count in counts.items():
        handle.write(f"{name}: {count}\n")
```

The objective is a data-quality check. Dependencies are the Python standard library. The script reads the export and writes only to the analysis directory. Key functions are `csv.DictReader` and `Path.open`. Expected output is a small text file with row count and marker counts. Error handling is intentionally simple; a missing file raises an exception that the analyst investigates. The evidence-integrity implication is that derived output stays separate from evidence. A limitation is that marker text may be rendered differently by different interfaces, so the substring check must be adapted after inspecting real output.

### Verifying reused plugin versions

When a custom plugin calls another plugin's class methods, verify the version at load time. Semantic version checks prevent silent breakage after an upgrade. Record both versions in the run manifest. If a version check fails, stop the analysis and resolve the mismatch rather than forcing the run.

## Depth 5 — Advanced topics

### Writing scanners

The documentation describes scanners such as `BytesScanner` and `RegExScanner`. A scanner is primed with data and applied to a layer through its `scan()` method. Scanning is useful when a structure cannot be reached by following pointers, for example when an attacker has unlinked it. A scanner plugin still returns a TreeGrid, so its output participates in the same post-processing pipeline.

### Writing translation layers and templates

Advanced contributors can add translation layers for new capture formats or templates for new structures. A translation layer must implement mapping from one layer to another and declare its dependencies. A template must describe structure size, members, and offsets. Both require deep knowledge of the target architecture and thorough testing against synthetic images. Keep experimental code in a separate branch and label results as research.

### Automating plugin sets

A batch runner executes a fixed list of plugins across many images. Build the list from verified names for the installed build. For each image, record the hash, symbol source, plugin version, and output path. Store results in SQLite so that later queries can join process, tree, and network rows by image identifier. Do not treat a batch result as reviewed until a human checks the missing-value markers and ambiguous rows.

### Cross-source correlation

Plugin output gains strength when combined with other sources. A process name can be matched with a file on disk. A shell history entry can be matched with a file timestamp. Network configuration can be matched with a packet capture. Use a normalized timeline in Coordinated Universal Time and document each source's clock. [[Memory-Disk-Correlation-Lab]] walks through this pattern.

### Anti-forensic indicators

An attacker can target the structures plugins rely on. Compare list and tree output for the same image. If a tree shows a parent that the list does not show, investigate the enumeration source. If history plugins return no rows while other evidence shows shell use, consider clearing or capture gaps. Report the possibility rather than asserting tampering without corroboration.

## Common mistakes

- Copying plugin code without checking the installed framework version.
- Hard-coding layer names instead of reading them from configuration.
- Replacing missing-value markers with zeros or blanks.
- Skipping version checks when reusing another plugin's methods.
- Assuming a plugin's output is complete because it returned rows.
- Writing derived output into the evidence directory.

## Worked example: from requirement to row

Trace a single row from `windows.pslist` back through the plugin architecture. The analyst supplies an image path. The command line builds a configuration tree entry for the image location. The plugin's `get_requirements()` declares a module requirement with an architecture filter. Automagic satisfies it by creating a data layer, an Intel translation layer, and a symbol table, then binding them into a module whose name is written into configuration. The plugin's `run()` reads that name from configuration; it does not assume a fixed name.

The generator calls a reusable process enumeration class method, passing the context, the module name, and an optional filter. That method walks the kernel's process list and constructs objects. Each object reads its fields once. If a field cannot be read, the generator emits a missing-value marker rather than a guess. The generator yields a tuple with an indentation level and typed values. The TreeGrid declares the columns, and the renderer writes them.

Every arrow in that chain is a place where something can fail. A requirement can remain unsatisfied. A layer name can be read incorrectly by custom code. An object read can raise an exception that the generator must catch. A column type can reject a value that was not cast correctly. Understanding the architecture turns a mysterious empty output into a specific troubleshooting step.

## Worked example: composing two plugins

Suppose an analyst wants a report combining process identifiers with parent identifiers. The simplest approach is to run `windows.pslist` and `windows.pstree` and join their exports in Python. Both plugins traverse related kernel structures through the same context, so their agreement is meaningful. A disagreement is a lead that the captured structures are inconsistent.

A more integrated approach writes a new plugin that declares a plugin requirement on the enumeration class with a minimum version. The new plugin calls the class method directly with an explicit context and module name. Because the code is portable, it accepts parameters instead of reading a configuration it does not own. The version check prevents the new plugin from calling a method whose signature changed. Both approaches are valid; the first preserves raw outputs for review, while the second reduces duplicate traversal.

## Design rules for safe custom plugins

A laboratory plugin should follow a few rules.

1. Read every layer and symbol name from configuration. Never hard-code a name.
2. Catch specific exceptions for unreadable offsets and emit framework missing-value markers.
3. Declare the minimum framework version and the minimum version of any reused plugin.
4. Return a TreeGrid with stable column names and correct types.
5. Do not write files from the plugin itself unless the interface supports file output; write derived output to the analysis directory from the calling script instead.
6. Test against a synthetic image with known processes before using the plugin on case data.
7. Record the plugin source, version, and test result in the case manifest.

These rules are not bureaucracy. Each one prevents a class of error that would otherwise appear as a plausible but wrong row.

## How to read a column definition

A TreeGrid column is declared as a name and a type. Simple types are integers, strings, bytes, floats, and booleans. A format hint can request hexadecimal presentation. The hint is advice to the renderer, not a guarantee; a web interface may choose a different presentation. Analysts should therefore record both the raw value and the displayed form when a field matters.

The indentation level is not a column in every renderer. Tree-shaped plugins use it to encode hierarchy. A CSV export may include it as a leading column or drop it. Before interpreting `windows.pstree`, `linux.pstree`, or `mac.pstree` output from CSV, confirm whether hierarchy survived the export. If it did not, reconstruct it from parent identifiers and document the reconstruction.

## Reviewer checklist for plugin work

A reviewer should be able to answer the following from the record.

- Which plugin names were run, and were they confirmed in `vol -l` for that build?
- What framework version and plugin version were recorded?
- Which requirements were declared, and how were they satisfied?
- Were filters applied during the run or during post-processing?
- Were missing-value markers preserved?
- Was any custom plugin tested against a synthetic image?
- Was derived output kept separate from evidence?

A missing answer does not prove the analysis is wrong, but it leaves the result unverifiable. In forensic work, an unverifiable result is weaker than a narrow result with a clear record.

## Frequently asked questions

### Why does `get_requirements()` exist as a class method?

The framework must know what a plugin needs before it creates an instance. A class method can be called during discovery and configuration building. It declares module, layer, symbol, filter, and version requirements without depending on instance state. This is why the interface and automagic can prepare the context before `run()` is called.

### What is a module requirement?

A module requirement asks for a bound combination of a translation layer, a symbol table, and a module offset. Most plugins request a module rather than assembling these pieces directly. Automagic supplies the module name and writes it into configuration. Plugin code should read that name from configuration rather than guessing it.

### Why does `run()` take no parameters?

Inputs come from the configuration tree and the context is supplied at initialization. This keeps the plugin interface uniform across command-line, web, and library use. A caller sets configuration values; the plugin reads them. The result is a TreeGrid that any renderer can format.

### What does a version requirement protect?

It protects plugin composition. When one plugin calls another plugin's class methods, a mismatched version can change a signature or a return type. Semantic version checks catch this before the run. Record both versions in the case manifest.

### Are missing-value markers errors?

No. They are deliberate safety values. An unreadable value means bytes could not be read. An unparsable value means bytes could not be interpreted. Not applicable means the field does not fit the row. Not available means a future run with better symbols might supply it. Each marker is evidence of a limitation.

### Can a plugin write files?

The documentation describes file output support for plugins, but simplest practice is to keep file writing in the calling script and direct it to an analysis directory. This keeps evidence read-only and makes output paths explicit. Never write derived output into the evidence directory.

### What is a scanner and when is it useful?

A scanner searches bytes in a layer without following pointers. It is useful when a structure has been unlinked from the list a plugin follows. A scanner produces candidates that need validation. Treat scan results as leads, not conclusions.

### Can I trust a plugin I have not tested?

No. Test any new or custom plugin against a synthetic image with known content. Record the plugin source, version, and test result. Untested code should be labeled, and its output should not be reported as verified.

### Reading a plugin's source safely

A learner may open a plugin file to learn which structure it reads. Do this as documentation work, not as evidence work. Read the requirement declarations first, then the column definitions, then the generator's exception handling. Do not copy code into a case script without version checks and testing. Record the framework version of the source you read, because interfaces change.

### Uniformity as a review aid

Because every plugin returns a TreeGrid, a reviewer can apply the same checks across plugins: header, types, missing-value markers, and source. Without that uniformity, each plugin would need a custom reading method and review would be slower. The architecture therefore supports forensic quality, not just software convenience. Keep this in mind when tempted to write a plugin that returns a custom format.

### One last check before reporting

Ask whether every value in the finding can be traced to a TreeGrid column produced by a named plugin. If a value came from a hand calculation or an assumed default, label it as an analytical product. The architecture separates the plugin's observation from everything an analyst adds on top. Keeping that separation visible is the final responsibility of the examiner.

## Summary

The plugin architecture is deliberately uniform. Requirements declare inputs, automagic and the interface fill them, `run()` returns a TreeGrid, and renderers format the result. Missing-value markers preserve uncertainty. Reusable class methods and version checks allow safe composition. An analyst who understands this design can interpret output more carefully and automate repeatable workflows without fabricating evidence.

## References

- [Volatility 3 Documentation](https://volatility3.readthedocs.io/en/latest/) — Volatility Foundation. Accessed 2026-11-27.
- [How to Write a Simple Plugin](https://volatility3.readthedocs.io/en/latest/simple-plugin.html) — Volatility Foundation. Accessed 2026-11-27.
- [Writing more advanced Plugins](https://volatility3.readthedocs.io/en/latest/complex-plugin.html) — Volatility Foundation. Accessed 2026-11-27.
- [Using Volatility 3 as a Library](https://volatility3.readthedocs.io/en/latest/using-as-a-library.html) — Volatility Foundation. Accessed 2026-11-27.
- [Volatility 3 Basics](https://volatility3.readthedocs.io/en/latest/basics.html) — Volatility Foundation. Accessed 2026-11-27.
- [Changes between Volatility 2 and Volatility 3](https://volatility3.readthedocs.io/en/latest/vol2to3.html) — Volatility Foundation. Accessed 2026-11-27.
- [Volatility 3 source repository](https://github.com/volatilityfoundation/volatility3) — Volatility Foundation. Accessed 2026-11-27.
- [Python 3 Documentation](https://docs.python.org/3/) — Python Software Foundation. Accessed 2026-11-27.
