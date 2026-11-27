---
title: Volatility Layer Architecture
aliases:
  - Volatility Memory Layers
  - Volatility Data Layers
tags:
  - digital-forensics
  - memory-forensics
  - volatility
  - layers
type: architecture
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Memory Forensics
difficulty: advanced
---

# Volatility Layer Architecture

> [!info]+ Key idea
>
> Volatility 3 represents memory as a directed graph of layers. Data layers hold bytes from a capture file or a page file. Translation layers map addresses from one layer to another. A single read through the top layer walks the whole graph, which is why a plugin can ask for a virtual address without knowing the file layout.

## Introduction

The first problem in memory forensics is addressing. A program uses virtual addresses. The capture file stores bytes at offsets that reflect physical memory and file format details. Volatility solves this with layers. This note explains the layer graph, the difference between data and translation layers, how layers are named and stacked, and how to reason about unreadable data. See [[Virtual-Memory]], [[Page-Tables]], and [[Volatility-Translation-Layers]] for the underlying operating system concepts.

> [!warning]+ Evidence boundary
>
> Keep the original image read-only and hashed. All layer reads must target a verified working copy. Keep derived output outside the evidence directory.

## Depth 1 — Fundamentals

### What a layer is

The official documentation defines a memory layer as a body of data that can be accessed by requesting data at a specific address. Early computers addressed memory directly. Modern systems use paged memory and virtual addresses, so a map is needed to translate a virtual address into a physical address. Volatility works with these maps as long as it knows them.

There are two kinds of layer.

- A data layer contains bytes. A raw capture file or a LiME (Linux Memory Extractor) file is a data layer.
- A translation layer maps addresses from one layer onto another layer. An Intel paging layer maps virtual addresses to physical addresses.

The distinction matters because a translation layer does not store the bytes. It stores the rule for finding them.

### The layer graph

Volatility 3 represents mappings as a directed graph. End nodes are data layers. Internal nodes are translation layers. This is different from Volatility 2, where address spaces could only stack in a single line. A graph allows one translation layer to have several dependencies. For example, a virtual memory layer can route a physical address either to the capture file or to a swap file.

```mermaid
flowchart TD
  V["Kernel virtual layer"] -->|"physical address in capture"| RAW["Raw capture data layer"]
  V -->|"physical address swapped"| SWAP["Page file data layer"]
  RAW --> DISK[(Working copy on disk)]
  SWAP --> PF[(Page file)]
  P["Plugin"] -->|"read virtual address"| V
```

The diagram shows one translation layer with two dependencies. A read from the plugin enters the kernel virtual layer. The layer translates the virtual address to a physical address. It then decides which data layer holds that physical address. Each data layer finally translates an address into an offset in a file. Two readers asking for the same virtual address in different process contexts may reach different physical bytes.

### Layer names and the context

Layers live in a container inside the context. Each layer has a name. Names are dynamic and depend on what the context already contains. The official plugin guide warns that code must read the chosen name from configuration rather than guessing it. Automagic typically creates a primary data layer and a kernel virtual layer with generated names.

A plugin declares a `TranslationLayerRequirement` or a `ModuleRequirement`. Automagic or the user interface supplies a layer name. The plugin then reads through `self.context.layers[layer_name]`. This indirection is why a plugin works with different image formats without changes.

### Reading and mapping

Two methods are central.

- `layer.read(offset, length)` returns bytes. On a translation layer, the call performs translation automatically and gathers data from the correct lower layers.
- `layer.mapping(offset, length, ignore_errors)` returns an ordered list of non-overlapping chunks. Each chunk contains the original offset, translated offset, original size, translated size, and the lower layer. If a range cannot be mapped, an exception is raised unless `ignore_errors` is set.

A third method, `scan()`, searches a data layer with a scanner such as a byte scanner or a regular expression scanner. Scanning is useful when structures cannot be reached through pointers.

### Listing layers

The official documentation states that the list of layers supported by the framework can be found with the `frameworkinfo` plugin. Confirm the exact plugin name in `vol -l` for the installed build. Layer support depends on installed code and version.

```bash
# Purpose: show framework capabilities including supported layers.
# Installation: Volatility 3 in an activated environment.
# Privileges: none for this informational command.
vol frameworkinfo
```

Expected output is a report of framework components. If the plugin name is absent in the installed build, use `vol -l` and choose the equivalent informational plugin. Do not assume a Volatility 2 command name.

## Depth 2 — Technical internals

### Data layer mechanics

A data layer converts an address in its own space into a file offset. For a flat raw image, this may be a direct relationship. For a LiME (Linux Memory Extractor) file, the format contains headers that describe each memory chunk, so the layer must parse those headers to find the right offset. The documentation gives a worked example where a LiME file and a page file combine into one Intel virtual memory layer. Reading bytes from the top layer applies Intel translation, chooses the correct lower layer, and then applies the file format's own translation.

This chain explains three common observations.

1. A virtual address can map to several non-contiguous chunks.
2. A requested range can be partly unreadable if some pages were swapped out or not captured.
3. A captured page can appear at a file offset that has no simple relationship to its physical address.

### Translation layer mechanics

A translation layer implements an addressing algorithm. For Intel architectures, it walks page tables using a directory table base. For other architectures, it uses equivalent structures. A translation layer declares its dependencies so the framework knows which lower layers may supply data.

The worked example in the official documentation shows three maps: an operating system map, a process one map, and a process two map. All three can use the same virtual address numbers, but each maps them to different physical addresses. Part of the operating system appears at the same virtual location in every process. Two processes can also map a virtual address to the same physical page, which is how shared memory works. Volatility creates a kernel virtual layer for the operating system map and can create process-specific layers when needed.

### Layer dependencies and swap

Because a translation layer may have multiple dependencies, Volatility can combine a capture with a page file. When a virtual address resolves to a page that was swapped out, the translation layer routes the request to the page file data layer. If the page file was not collected, the read fails and the plugin reports an unreadable value. This is a realistic limitation rather than a tool error.

### Templates, objects, and layers

A template describes a structure. Constructing a template at an offset on a layer creates an object. Volatility 3 reads the data once at construction. In Volatility 2, objects re-read data on each access, which supported live analysis but caused repeated page table walks. The modern model is deterministic: the object reflects the captured bytes. A plugin that needs changed data must reconstruct the object.

Object metadata is kept in a read-only `vol()` dictionary. This includes the layer and offset. When debugging a wrong value, inspect the object's metadata to see which layer and offset supplied it.

### Layer creation by automagic

Automagic inspects the image, identifies the architecture, finds the kernel map, and creates the layers a plugin needs. The command-line interface chooses automagic by plugin namespace, so a Windows plugin does not search for Linux kernels. A library consumer can disable automagic and supply layers explicitly, which improves reproducibility.

```mermaid
flowchart TD
  A["Raw image supplied with -f"] --> B["Primary data layer created"]
  B --> C["Automagic inspects identifiers"]
  C --> D["Architecture and directory base found"]
  D --> E["Kernel virtual translation layer created"]
  E --> F["Symbol table matched"]
  F --> G["Module binds layer and symbols"]
  G --> H["Plugin reads objects"]
```

The diagram shows how a file argument becomes a usable object source. Each step depends on the previous one. If architecture detection fails, no virtual layer is created and the plugin reports an unsatisfied requirement. Verbose output shows where the chain stopped.

## Depth 3 — Forensic analysis

### What layers let an investigator observe

Layers determine which bytes a plugin can see. A process structure observed through the kernel virtual layer reflects the kernel's view at capture time. A user-space buffer requires a process-specific layer. If the needed layer was never created, the plugin cannot read the artifact.

### Artifact creation and storage

Layers themselves are analytical constructs. They do not create artifacts. The underlying data comes from the acquisition tool, which captured physical pages and possibly headers. The page file, if collected, stores pages evicted from RAM. Understanding this distinction prevents an investigator from treating a layer as a source of new evidence.

### Recovery method

Recovery through a layer is a read operation. No plugin writes to the image. A structure is recovered when the layer graph can translate its virtual address and the required pages are present. Recovery fails when a page is missing, swapped without a page file, protected, or deliberately corrupted.

### Reliability

Reliability depends on the correctness of the map and the completeness of the capture. A wrong directory table base produces a wrong map. An incomplete capture produces gaps. A symbol mismatch can cause the wrong structure size to be read. These failure modes can coexist. The analyst verifies each one separately.

### Supported conclusions

A successful read supports a statement about bytes in the captured image at the translated physical offset. It does not prove that the bytes were untouched before capture or that they represent a live process at the exact capture instant. When a value matters, corroborate it with another source.

### Alternative explanations

An unreadable field may mean a swapped page, an uncaptured page, a bad symbol table, or a deliberately invalid pointer. A readable but strange value may mean a structure layout mismatch or tampering. Distinguish these using verbose logs, symbol verification, and cross-plugin comparison.

## Depth 4 — Practical implementation

### Recording the layer configuration

Because layer names are dynamic, a case manifest should record the effective configuration. Use verbose output to capture the chosen layer names and symbol table names.

```bash
# Purpose: run a plugin with verbose logging to expose layer and symbol choices.
# Installation: Volatility 3 in an activated environment.
# Privileges: read-only on the working copy.
vol -v -f /cases/MEM-0004/working/mem.raw windows.pslist > /cases/MEM-0004/analysis/pslist.txt 2> /cases/MEM-0004/analysis/pslist.log
```

Expected output is a process table on standard output and diagnostic messages in the log file. Inspect the log for the layer name and symbol table name. Preserve the log as derived output. Common errors include a missing image path and an unreadable file. If the log shows an unsatisfied translation layer requirement, the architecture could not be determined.

### A read-only mapping audit with Python

The following script does not use the Volatility API. Instead, it audits a manifest of derived records and checks that every entry names a layer and a symbol table. This is a documentation-quality check that works without installed Volatility internals. Validation status: NOT_TESTED.

```python
import json
from pathlib import Path

manifest = Path("/cases/MEM-0004/analysis/run_manifest.json")
with manifest.open("r", encoding="utf-8") as handle:
    runs = json.load(handle)

for run in runs:
    missing = []
    for key in ("image_id", "plugin", "layer", "symbol_table", "output_path"):
        if not run.get(key):
            missing.append(key)
    status = "OK" if not missing else "MISSING: " + ", ".join(missing)
    print(run.get("plugin", "unknown"), status)
```

The objective is to catch runs where layer or symbol information was not recorded. Dependencies are the Python standard library. The script reads only. Key functions are `json.load()` and dictionary access. Expected output is one status line per run. An error means the manifest file is missing or malformed. A limitation is that the check verifies presence, not correctness; the values must still be reviewed.

### Interpreting unreadable values

When a plugin prints an unreadable or not-applicable marker, consult the layer chain. Ask which layer would have supplied the value, whether a page file was available, and whether the field makes sense for the row type. Record the answer. Do not substitute a plausible value.

## Depth 5 — Advanced topics

### Multiple images in one context

A plugin can request two layers to compare images or compute statistics. This is useful for difference analysis between a clean baseline and an incident image. Keep each image in its own data layer and record both hashes. Never merge images into one file; that would destroy provenance.

### Custom data layers

A laboratory can add a data layer for a new capture format. The layer must translate addresses in its own space into file offsets and implement the standard read and scan interface. Test it against a synthetic image with known content. Label results as research until the layer is reviewed.

### Performance

Each object read may trigger several lower-layer reads and page table walks. Volatility 3 reads object data once to reduce this cost. Large images still benefit from a warm symbol cache and an output directory on fast storage. Avoid running many plugins in parallel against one image if disk contention becomes severe.

### Encrypted evidence and hibernation files

Some captures come from hibernation files or hypervisor snapshots rather than a direct RAM dump. The data layer must understand the container format. Encryption can prevent access to the contents even when the file is readable. State the limitation rather than forcing an analysis.

### Anti-forensic indicators

An attacker can remove a process from the map that Volatility uses, but the underlying pages may remain. Scanning a data layer can sometimes find structures that a list plugin misses. Disagreement between a scan and a list is a lead. It is not proof of concealment without corroboration.

## Common mistakes

- Assuming physical address equals file offset for all formats.
- Forgetting that layer names are dynamic and must be read from configuration.
- Treating an unreadable value as a zero.
- Combining a capture with a page file without recording both sources.
- Assuming a layer graph proves the acquisition was correct.
- Writing logs or output into the evidence directory.

## Worked example: reading a field through the graph

An analyst reads a process name from a Windows image. The plugin constructs a process object in the kernel virtual layer at a virtual address obtained from the process list. The object's name field is a pointer to a string buffer. Following that pointer triggers another read in the same virtual layer. The translation layer splits the virtual address into page table indices, reads the page table entries from the capture data layer, computes a physical address, and decides which data layer holds it. If the physical page is in the capture, the data layer parses the container header and reads the bytes at the correct file offset. The plugin receives a string and places it in a column.

Three failure points are visible in this example. The pointer may be invalid, the page may be swapped out, or the container header may describe a chunk that was not captured. In each case the framework raises an exception or emits a missing-value marker. It does not return a made-up string. The analyst records which failure occurred by reading verbose output and the plugin's row markers.

## Worked example: capture plus page file

A Linux image was acquired with a page file collected alongside it. The analyst configures both files for the same context. Automagic creates a data layer for each. The Intel translation layer declares both as dependencies. When a process field points to a swapped page, the translation layer routes the physical address to the page file data layer. The plugin returns a complete value.

A second analyst analyzes the same capture without the page file. The same field now produces an unreadable marker. Both results are correct for their inputs. The difference is a documentation problem if it is not recorded. The analyst must state which auxiliary files were available and which layer supplied each value. This is why the layer graph is more useful than a flat stack: it makes multiple sources explicit rather than silently assuming a single file.

## Layer names and why they are dynamic

Layer names are generated at runtime. A name may include a suffix when another layer with the same base name already exists in the context. Code that guesses a name can accidentally read from the wrong layer. The official plugin guide warns about this and instructs plugin authors to read the name from configuration.

The same warning applies to manual scripts. A script that assumes the primary layer has a fixed name will fail when automagic chooses differently. A robust script prints the layer names from verbose output, stores them in the run manifest, and uses those exact strings for any follow-up work. This habit also helps a reviewer who must reconstruct the analysis later.

## Comparing layers with address spaces

The older model treated address spaces as a linear stack. Each space wrapped the one below it, so a read traveled through a fixed sequence. That model could not naturally express a choice between two lower sources. The graph model allows a translation layer to have several dependencies and to decide per address which one applies.

The practical benefit appears with swap. In a stack, a missing lower page breaks the whole chain. In a graph, the same virtual address can be satisfied from either the capture or the page file. The graph also supports comparing two images in one context, because each image can have its own data layer without colliding with the other. These capabilities are architectural, not cosmetic, and they explain why Volatility 3 handles modern captures more gracefully.

## Scanning when the map is incomplete

A list plugin follows pointers from known structures. If an attacker unlinks a structure, the list will not reach it. A scanner searches bytes in a data layer without relying on the map. The framework supports scanner objects such as byte scanners and regular expression scanners, applied through the layer's scan method.

Scanning is not a magic replacement for enumeration. It can produce candidate structures that require validation, and it can miss structures whose bytes were altered. Results from scanning should be recorded as leads and corroborated. Because a scanner works on a data layer, it can find data even when the virtual map is incomplete. This is one reason analysts keep both a layer-aware and a byte-level view of the same image.

## Reviewer checklist

A reviewer should confirm the following.

1. The image path used by every command points to a working copy.
2. Verbose output identifying layer names was preserved.
3. Auxiliary data sources such as page files are listed with their own hashes.
4. No plugin result was produced by guessing a layer name.
5. Unreadable values were explained in terms of the layer chain where possible.
6. Derived output and logs are outside the evidence directory.
7. Any scan-based result is labeled as a lead.

These checks convert an abstract architecture into an audit trail. They also make limitations understandable: a missing page is a property of the layer chain, not a defect in the operating system or an absence of activity.

## Frequently asked questions

### What is the difference between a data layer and a translation layer?

A data layer holds bytes and translates an address in its own space into a file offset. A translation layer maps an address from a higher layer to an address in a lower layer. Translation layers do not store the bytes. They store the rule for finding them.

### Why is the layer model a graph rather than a stack?

Volatility 2 address spaces stacked linearly. Volatility 3 layers form a directed graph, so a translation layer can have several dependencies. This allows a capture file and a page file to serve the same virtual layer, with the choice made per address.

### How do I know which layers were created?

Run plugins with verbose output and preserve the log. The documented `frameworkinfo` helper reports framework capabilities including supported layers; confirm its name in the installed build. Layer names are dynamic, so record the exact strings from the log.

### Does a layer read modify the image?

No. Layers provide read-only access to a working copy. An analyst who points a layer at original evidence has made a process error, not a tooling choice. Keep evidence read-only and hashed.

### Why can one virtual read produce several chunks?

Virtual pages need not be adjacent in physical memory or in a capture file. The mapping method returns ordered, non-overlapping chunks that describe each piece. The read method combines them for the plugin. This is why a single logical read can be expensive.

### What happens when a page is missing?

A read raises an exception, or returns a partial result if the caller allows it. The plugin emits a missing-value marker. It does not invent bytes. The analyst records the marker and checks whether a page file was available.

### Can I compare two images in one context?

Yes, with care. Each image gets its own data layer, and a plugin can request two layers. Do not merge images into a single file because that destroys provenance. Record both hashes and both layer names.

### Are layers evidence?

Layers are analytical constructs built on evidence. The evidence is the acquired file. The layer is the method used to address it. Confusing the two leads to reports that describe tooling rather than observed state.

### A short glossary for reviewers

A data layer holds bytes. A translation layer maps addresses. A dependency is a lower layer that a translation layer may use. A module binds a layer, a symbol table, and an offset. A context holds all of these plus configuration. A plugin requests a module and returns a TreeGrid. Reviewers who know these six terms can follow most troubleshooting discussions without reading framework source code.

### Why the layer record matters later

A case may be reviewed months after the analysis. Files move, tools upgrade, and symbol caches change. The layer record is what lets a reviewer reconstruct which view of the image produced a value. Keep it with the command manifest and the plugin list. A result without a layer record is harder to defend, even when the output is correct.

### Final perspective

A layer is not a copy of memory. It is a method for asking the capture for bytes at an address. Different layers can answer the same address differently, which is correct because different processes have different maps. The analyst who remembers this will report the context alongside every address-based observation and will avoid treating a virtual address as a unique identifier.

## Summary

Layers are the addressing foundation of Volatility 3. Data layers hold bytes, translation layers map addresses, and the graph between them allows multiple dependencies such as capture files and page files. Reads through the top layer hide the complexity but also hide failure modes. Record layer and symbol choices, preserve verbose logs, and treat unreadable values as meaningful evidence of a limitation. Continue with [[Volatility-Translation-Layers]] for the mapping mechanics.

## References

- [Volatility 3 Basics](https://volatility3.readthedocs.io/en/latest/basics.html) — Volatility Foundation. Accessed 2026-11-27.
- [Volatility 3 Documentation](https://volatility3.readthedocs.io/en/latest/) — Volatility Foundation. Accessed 2026-11-27.
- [Changes between Volatility 2 and Volatility 3](https://volatility3.readthedocs.io/en/latest/vol2to3.html) — Volatility Foundation. Accessed 2026-11-27.
- [How to Write a Simple Plugin](https://volatility3.readthedocs.io/en/latest/simple-plugin.html) — Volatility Foundation. Accessed 2026-11-27.
- [Volatility 3 source repository](https://github.com/volatilityfoundation/volatility3) — Volatility Foundation. Accessed 2026-11-27.
- [Linux kernel documentation on memory management](https://www.kernel.org/doc/html/latest/) — Linux Kernel Organization. Accessed 2026-11-27.
- [NIST SP 800-86](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Historical guidance. Accessed 2026-11-27.
