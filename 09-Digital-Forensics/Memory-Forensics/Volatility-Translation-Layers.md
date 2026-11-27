---
title: Volatility Translation Layers
aliases:
  - Volatility Address Translation
  - Volatility Virtual Address Mapping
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

# Volatility Translation Layers

> [!info]+ Key idea
>
> A translation layer turns a virtual address into one or more chunks of data in lower layers. It walks the page tables using a directory table base discovered by automagic. When a page is swapped or missing, the layer reports the gap instead of inventing bytes.

## Introduction

Programs see virtual addresses. A memory capture stores physical pages and file-format headers. Translation layers connect the two. This note explains the mapping operation, the page table walk, the role of the directory table base, and the way Volatility handles swap and gaps. It builds on [[Page-Tables]], [[Virtual-Memory]], and [[Volatility-Layer-Architecture]]. The practical consequence is simple: an analyst who understands translation can explain why a plugin value is unreadable and why two processes can show the same virtual address with different contents.

> [!warning]+ Analysis is read-only
>
> Translation layers read a working copy. Do not attach a layer to original evidence, and do not write derived output into the evidence directory.

## Depth 1 — Fundamentals

### Virtual and physical addresses

A virtual address is the address a program uses. A physical address is a location in the system's memory. The processor uses a map, held in page tables, to translate one into the other. The operating system maintains a different map for each process, plus a kernel map that is visible across processes.

Volatility must reconstruct these maps from a static image. It does this by finding the directory table base (the root of the page table hierarchy) and applying the architecture's translation rules. The result is a translation layer.

### What a translation layer does

A translation layer accepts a virtual address and a length. It returns an ordered list of mapped chunks. Each chunk records the original offset, the translated offset, the original size, the translated size, and the lower layer that holds the data. If part of the range cannot be mapped, an exception is raised unless the caller sets `ignore_errors` to true.

This chunk model matters because virtual pages are not necessarily contiguous in physical memory or in a capture file. A single logical read can span several pages that live in different places. Volatility gathers and combines them so that a plugin sees a continuous block.

### The worked example from the documentation

The official basics documentation gives a small example with an operating system map and two process maps. In that example, virtual address 1 maps to physical address 9 in the operating system map, to 12 in process one, and to 10 in process two. Physical address 2 is shared by the operating system and both processes. This illustrates three properties.

1. The same virtual address number can mean different physical bytes in different maps.
2. Part of the operating system appears at the same virtual address in every process.
3. Shared memory exists when two maps point to the same physical page.

Volatility's automagic usually creates a kernel virtual layer from the operating system map. Process-specific layers can be created when a plugin needs user-space addresses.

```mermaid
flowchart TD
  V["Virtual address 1"] --> OS["Operating system map: physical 9"]
  V --> P1["Process one map: physical 12"]
  V --> P2["Process two map: physical 10"]
  OS --> PH["Shared physical page 2 visible in all maps"]
  P1 --> PH
  P2 --> PH
```

The diagram shows one virtual address entering three maps. Each map produces a different physical location, except for the shared page. An analyst must know which map a plugin used before interpreting an address.

### Translation layers versus Volatility 2 address spaces

Volatility 2 used address spaces that stacked linearly. Volatility 3 uses translation layers that form a graph. A layer may have several lower layers, which allows swap integration. This change is not cosmetic: it determines how a missing page is handled. In a strict stack, a missing lower page breaks the chain. In a graph, the layer can route the request to a different dependency.

## Depth 2 — Technical internals

### The page table walk

For Intel architectures, translation follows a hierarchy of tables. The directory table base identifies the root. The virtual address is split into fields that index successive levels. The final entry points to a physical page frame. An offset within the page selects the exact byte.

Volatility implements this algorithm in code rather than relying on the processor, because the image is a static file. The framework reads the page table entries from the capture, follows pointers, and computes the physical address. Each read is itself a layer read, so a single object access can cause several lower-level reads. Volatility 3 reduces cost by reading object data once at construction.

> [!note]+ No invented offsets
>
> This vault does not publish hard-coded page table offsets or structure sizes. These values depend on architecture and build. Consult the framework source and official architecture manuals for exact definitions.

### Kernel address space layout randomization

Modern operating systems randomize where the kernel is loaded. A fixed offset from an older build will point at unrelated bytes. Volatility handles this by locating the kernel module using symbol information and image data, then computing addresses relative to the actual module location in that image. This is why a correct symbol table is a precondition for translation. See [[Volatility-Symbol-Tables]].

### Directory table base discovery

Automagic searches the image for a valid directory table base. A candidate is accepted when it produces sensible mappings for known kernel symbols. Multiple candidates can exist, especially in multi-processor systems or images with stale state. Verbose output can show which base was chosen. If a wrong base is chosen, translation produces garbage that may still look like data.

### Swap and multiple dependencies

A translation layer can declare several dependencies. When the page table entry indicates that a page is swapped, the layer routes the physical address to the page file data layer. If no page file was collected, the read raises an exception. The plugin then emits a missing-value marker such as unreadable. This is a capture limitation, not a plugin defect.

```mermaid
flowchart TD
  A["Plugin requests virtual address"] --> B["Translation layer walks page tables"]
  B --> C{"Page present in capture"}
  C -->|Yes| D["Route to capture data layer"]
  C -->|No, swapped| E{"Page file available"}
  E -->|Yes| F["Route to page file data layer"]
  E -->|No| G["Raise unreadable condition"]
  D --> H["Return ordered chunks"]
  F --> H
  G --> I["Plugin emits unreadable marker"]
```

The diagram shows the decision points in a read. A present page goes to the capture. A swapped page goes to the page file if one exists. Otherwise the read fails cleanly. The clean failure is important: it prevents fabricated bytes from entering analytical output.

### The mapping method

`layer.mapping(offset, length, ignore_errors)` is the explicit form of translation. It returns chunks that describe how the requested range was satisfied. An analyst can use it to audit a translation: how many chunks were returned, which lower layers supplied them, and whether any chunk has a translated size different from its original size. A difference can indicate a compressed or sparse container format.

`layer.read(offset, length)` is the convenience form. It performs mapping internally and returns bytes. Most plugins use `read()` through objects rather than calling `mapping()` directly.

### Scanning a layer

Data layers support `scan()` with a scanner object such as `BytesScanner` or `RegExScanner`. Scanning does not rely on translation from a virtual address. It searches the bytes available in the layer. This is useful when a structure has been unlinked from the map that a list plugin follows. Scanning can find candidate structures that the kernel view no longer reports.

## Depth 3 — Forensic analysis

### What translation lets an investigator observe

Correct translation makes named structures readable through a symbol table. A process structure, a shell history buffer, or an interface configuration object becomes accessible. Without translation, the bytes exist but cannot be located reliably.

### Artifact creation and storage

Page tables are created and updated by the operating system as processes allocate and free memory. They are volatile structures. The capture records them only if the relevant pages were present. Swap files store evicted pages on disk. Volatility combines the two views through the layer graph.

### Recovery method

Recovery is a chain: identify architecture, locate the kernel module, find a directory table base, build a translation layer, match symbols, construct objects, read members. Each link has a failure mode. A reviewer should be able to follow the chain from a reported value back to its layer and offset.

### Reliability

Reliability depends on the map, the symbols, and the capture. A wrong base, a mismatched symbol table, or an incomplete capture can all produce wrong values. The framework's missing-value markers help with missing data but cannot detect a wrong-but-plausible map. Cross-checking with a second source is the only practical defense.

### Supported conclusions

A translated read supports a statement about bytes at a physical location in the captured image. It does not prove that the bytes belonged to a live process at the moment of capture, nor that the process was visible to the operating system. For example, a removed process may leave readable structures that no list plugin reports.

### Alternative explanations

- An unreadable field may be swapped, uncaptured, or pointed at an invalid address.
- Two processes showing the same virtual address may be sharing memory, or the analyst may have used the wrong map.
- A strange value may come from a symbol mismatch or from deliberate structure tampering.

## Depth 4 — Practical implementation

### Exposing translation details in a run

Use verbose output and preserve the log. The log is derived output and belongs in the analysis directory.

```bash
# Purpose: run a Linux plugin with verbose logging to capture layer choices.
# Installation: Volatility 3 and matching Linux symbol table.
# Privileges: read-only on the working copy.
vol -v -f /cases/MEM-0005/working/mem.raw linux.pslist > /cases/MEM-0005/analysis/pslist.txt 2> /cases/MEM-0005/analysis/pslist.log
```

Expected output is a process table and a log containing automagic decisions. Look for the selected layer and symbol table names. If the run fails with an unsatisfied requirement, the log shows whether the failure was a missing symbol table or a missing layer. Do not rerun with different symbols until the original command and log are preserved.

### Auditing mapping chunks with Python

The script below models the chunk concept using a simple JSON structure produced by an analyst who recorded mapping results. It does not call Volatility internals, so it cannot be mistaken for captured tool output. Validation status: NOT_TESTED.

```python
import json
from pathlib import Path

chunks_path = Path("/cases/MEM-0005/analysis/mapping_chunks.json")
with chunks_path.open("r", encoding="utf-8") as handle:
    chunks = json.load(handle)

total_original = sum(item["original_size"] for item in chunks)
total_translated = sum(item["translated_size"] for item in chunks)
layers = sorted({item["lower_layer"] for item in chunks})

print("chunk count:", len(chunks))
print("original bytes:", total_original)
print("translated bytes:", total_translated)
print("lower layers:", ", ".join(layers))
if total_original != total_translated:
    print("NOTE: sizes differ; inspect container format behavior")
```

The objective is to summarize a recorded translation. Dependencies are the Python standard library. Installation is not needed. The script reads only. Key functions are `json.load()`, `sum()`, and set comprehension. Expected output is a short summary. A `FileNotFoundError` means the analyst did not record the mapping. A limitation is that the script verifies nothing about correctness; it only organizes recorded values. The JSON input is a template that must be filled from a real run, not invented.

### A template for recorded mapping chunks

```json
[
  {
    "original_offset": "<virtual address from the run>",
    "translated_offset": "<physical or file address from the run>",
    "original_size": "<byte count from the run>",
    "translated_size": "<byte count from the run>",
    "lower_layer": "<layer name from verbose log>"
  }
]
```

This is a schema, not captured output. Replace placeholders with values observed in a real analysis. Never leave placeholders in a final report.

## Depth 5 — Advanced topics

### Process-specific layers

A kernel virtual layer is not enough to read user-space buffers. A plugin that needs a process address space must build a layer for that process using its directory table base. This introduces more failure modes: the process may have exited, its page tables may be partly missing, or its base may be stale. Record which process context was used for each user-space read.

### Multi-image comparison

Two images from the same host can be analyzed in separate contexts. A plugin that requests two layers can compare them. Translation state may differ between images because of address randomization, so compare named objects rather than raw addresses. Normalize timestamps to Coordinated Universal Time before any comparison.

### Performance and caching

A page table walk can require several lower-level reads. The cache of symbol files does not cache translated addresses, so repeated analysis of large images remains expensive. Volatility 3 reads object data once to reduce cost. For batch work, preserve structured output so that new questions can be answered from the exports rather than by re-running every plugin.

### Encrypted pages and hibernation images

A hibernation image may store compressed or encrypted pages. The data layer must understand the container, and the translation layer must still find valid page table entries. If encryption prevents access, report the limitation. Do not attempt to reconstruct missing bytes from guesswork.

### Anti-forensic indicators

An attacker can manipulate page table entries or remove a process from a tracking list. A translated read that succeeds through a manual process layer may reveal data that a list plugin omits. Treat such disagreement as a lead. Corroborate with disk artifacts and logs before drawing a conclusion.

## Common mistakes

- Assuming a virtual address maps to the same physical address in every process.
- Treating an unreadable marker as evidence that an artifact never existed.
- Ignoring whether a page file was collected.
- Substituting a different symbol table to make a translation succeed.
- Publishing fixed offsets without verifying the build.
- Omitting the directory table base or layer name from the run record.

## Worked example: one read, several chunks

An analyst asks a plugin to read 512 bytes from a virtual address in a process. The address sits near the end of a page, so the range crosses a page boundary. The translation layer walks the page tables for the first page and obtains a physical address. It walks them again for the second page and obtains a different physical address. The two physical pages are not adjacent in the capture file. The layer returns two chunks: the first covering the tail of the first page, the second covering the head of the next. Each chunk records the original offset, the translated offset, the original size, the translated size, and the lower layer.

The read method combines the chunks into a continuous buffer for the plugin. The plugin never knows that two pages were involved. If the second page had been swapped out and no page file was available, the mapping would raise an exception unless the caller requested partial results. The plugin would then emit a missing-value marker. Understanding chunking explains why a single logical read can be expensive and why partial values are possible.

## Worked example: the same address in two processes

A lab creates two processes that each map virtual address 0x400000 to different physical pages. The plugin reads a string from that address in each process context. The results differ. This is normal: virtual addresses are private to a process map. The operating system also maps part of the kernel into every process at the same virtual addresses, which is why the kernel view is consistent across contexts.

The analyst records which process context supplied each value. Reporting the address without the context is meaningless. A finding that says "address 0x400000 contained a string" is incomplete. A finding that says "in the context of process identifier 1234, virtual address 0x400000 resolved to a page in the capture containing a string" is precise and reviewable.

## Diagnosing a failed translation

When a plugin reports an unreadable value, a disciplined diagnosis follows the chain.

1. Confirm the image family and that the correct namespace plugin was used.
2. Confirm the symbol table matched, because a wrong table can point to the wrong structure and therefore the wrong pointer.
3. Check verbose output for the selected directory table base and layer name.
4. Check whether a page file was available and whether the needed page was swapped.
5. Check whether the pointer itself was plausibly invalid, which may indicate a stale or altered structure.
6. Record which of these explanations is supported and which remains uncertain.

Stopping at "the plugin could not read it" loses information. Each step produces a different statement about the image, and only one of them may support a conclusion about tampering.

## Kernel map versus process map

Automagic normally builds a kernel virtual layer because most verified plugins read kernel structures. A plugin that needs a user-space buffer must build a layer for that process using its own directory table base. This introduces extra failure modes. The process may have exited before capture. Its page tables may be partly missing. Its base may be stale. The analyst records the process identifier used for the layer so that a reviewer can judge the result.

The distinction also matters for interpretation. A value read through the kernel map describes kernel-visible state. A value read through a process map describes what that process could see. Conflating the two can lead to incorrect claims about where data lived.

## Translation and timelines

Memory timestamps are numeric values in structures reached through translation. If translation is wrong, a timestamp may come from the wrong field. Before a timestamp enters a timeline, verify the symbol match and the object that supplied it. Normalize to Coordinated Universal Time, keep the raw value, and note clock drift. A timeline built from unverified translated values looks orderly but can be misleading.

## Reviewer checklist

A reviewer should confirm the following from the record.

1. The directory table base or layer selection was captured in verbose output.
2. The symbol table used for translation was recorded and matched.
3. Auxiliary sources such as page files are listed and hashed.
4. Unreadable markers were not replaced with zeros.
5. Process-specific reads name the process context used.
6. No hard-coded offset from a different build was used.
7. Timestamps entering a timeline were normalized with a documented rule.

These checks make translation an auditable part of the analysis rather than an invisible implementation detail.

## Frequently asked questions

### Why does the same virtual address show different data in two processes?

Each process has its own map, held in page tables. The virtual address is an index into that map. Two maps can send the same index to different physical pages. A portion of the operating system is mapped at the same virtual addresses in every process, which is why the kernel view is consistent. Always name the process context when reporting a user-space address.

### What is a directory table base?

It is the physical address of the root of the page table hierarchy for a map. The translation layer uses it to walk the tables. Automagic searches for a plausible base and validates it against known structures. A wrong base produces wrong translations that may still look like data, so record the chosen value from verbose output.

### How does swap affect a read?

A page table entry can indicate that a page is on disk. The translation layer routes the request to the page file data layer when one is available. Without a page file, the read fails and the plugin emits a missing-value marker. Both results are correct for their inputs; record which auxiliary files were collected.

### What does `mapping()` return?

An ordered list of non-overlapping chunks. Each chunk records the original offset, translated offset, original size, translated size, and lower layer. The list can contain several entries when a range crosses page boundaries or when lower layers use different container formats.

### Why is object data read once?

Volatility 2 re-read data on each access, which supported live analysis but caused repeated translations. Volatility 3 reads object data at construction and keeps it static. This is deterministic for a static image. If changed data is needed, the analyst reconstructs the object.

### Can a scan replace a page table walk?

No. Scanning searches bytes in a layer without using the map. It can find structures that a list plugin misses, but it produces candidates that need validation. A scan and a translated read are complementary, not interchangeable.

### What should I do when a value looks plausible but wrong?

Verify the symbol table first, then the directory table base, then the capture completeness. A wrong-but-plausible value is more dangerous than a clean failure because it can enter a report unnoticed. Corroborate with a second source before concluding.

### Do timestamps depend on translation?

Yes, indirectly. A timestamp is a field in a structure reached through translation. A wrong map or a wrong symbol table can read the wrong field. Verify translation and symbols before a timestamp enters a timeline, and keep raw values with the normalized ones.

### Recording translation decisions

A translation decision is an analytical fact. When automagic selects a directory table base, creates a layer, and matches a symbol table, those choices become part of the case record. Verbose output is the usual source. The analyst copies the layer name, symbol table name, and base value into the manifest. Without them, a reviewer cannot tell whether two runs used the same map.

### Common failure signatures

A clean failure reports an unsatisfied requirement. A partial failure produces rows with unreadable markers. A silent failure produces plausible rows with wrong values. The third is the most dangerous. It is detected by symbol verification and corroboration, not by reading the table. Analysts should treat a suspiciously tidy output from an unverified symbol match as unresolved.

### Relationship to acquisition

Translation cannot recover pages that were never captured. A correct map and a correct symbol table still produce gaps if the acquisition missed physical memory. The analyst records the acquisition method and any auxiliary page file. When a region is unreadable, the first question is whether the page was collected at all. This keeps acquisition limitations separate from analysis errors.

### Concluding practice note

When a translated value matters to a finding, write down the map that produced it. Name the process context or the kernel view, the identifier source, and the symbol table. Add a sentence about pages that were not available. This short paragraph is often the difference between an observation that a reviewer can trust and a number that appears without explanation. Translation is the mechanism behind nearly every memory artifact, so documenting it is part of documenting the evidence.

### Note on precision

Recording a virtual address without its map is like recording a street address without a city. The number alone does not identify a location. In memory analysis, the map is supplied by a process context or by the kernel view. Write it down with the address. This small habit prevents an entire class of ambiguous findings.

## Summary

Translation layers turn virtual addresses into ordered chunks from lower layers. They walk page tables using a directory table base found by automagic, route swapped pages to a page file when available, and report clean failures when pages are missing. This design keeps fabricated bytes out of output. Record the layer, symbol table, and mapping decisions for every run, and state uncertainty when translation cannot be confirmed.

## References

- [Volatility 3 Basics](https://volatility3.readthedocs.io/en/latest/basics.html) — Volatility Foundation. Accessed 2026-11-27.
- [Volatility 3 Documentation](https://volatility3.readthedocs.io/en/latest/) — Volatility Foundation. Accessed 2026-11-27.
- [Changes between Volatility 2 and Volatility 3](https://volatility3.readthedocs.io/en/latest/vol2to3.html) — Volatility Foundation. Accessed 2026-11-27.
- [Writing more advanced Plugins](https://volatility3.readthedocs.io/en/latest/complex-plugin.html) — Volatility Foundation. Accessed 2026-11-27.
- [Volatility 3 source repository](https://github.com/volatilityfoundation/volatility3) — Volatility Foundation. Accessed 2026-11-27.
- [Linux kernel documentation on memory management](https://www.kernel.org/doc/html/latest/) — Linux Kernel Organization. Accessed 2026-11-27.
- [NIST SP 800-86](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Historical guidance. Accessed 2026-11-27.
