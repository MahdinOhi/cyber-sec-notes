---
title: Volatility Profiles and Symbols
aliases:
  - Volatility 2 Profiles vs Volatility 3 Symbols
  - Volatility Profile Migration
tags:
  - digital-forensics
  - memory-forensics
  - volatility
  - symbols
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Memory Forensics
difficulty: advanced
---

# Volatility Profiles and Symbols

> [!info]+ Key idea
>
> Volatility 2 used a single Python profile per image. Volatility 3 uses symbol tables stored in JSON and matched by build identifiers. The change removes namespace collisions, supports multiple modules, and makes exact matching a deliberate accuracy requirement. Old profile workflows do not transfer directly.

## Introduction

Many tutorials still teach Volatility 2 profiles. A student who applies that mental model to Volatility 3 will look for the wrong files and may trust the wrong output. This note explains what a profile was, what replaced it, how the identifiers work in each operating system family, and how to migrate a workflow safely. It complements [[Volatility-Symbol-Tables]] and [[Volatility-3]].

> [!warning]+ Historical guidance
>
> Volatility 2 is a historical tool in this vault. Use it only to understand old notes or old case records. New analysis uses Volatility 3 and verified plugin names from the installed build.

## Depth 1 — Fundamentals

### What a profile was

A Volatility 2 profile bundled the information needed to interpret one operating system build. It described structure layouts, offsets, and constants in a Python file using a format called vtypes. The investigator selected a profile for an image, often with a profile option, and all plugins used that one set of definitions.

The model had limits. All symbols lived in a single namespace, so names from different modules could collide. Special handling was needed for 32-bit programs running under Windows 64-bit compatibility support, often called WOW64. vtypes files were Python code, which made them less transferable to other tools.

### What replaced the profile

Volatility 3 uses symbol tables. A symbol table is a collection of symbols and types derived from debugging information and stored in a JSON Intermediate Symbol Format (ISF) file. Volatility reads these files directly and maps them into internal templates and objects. A symbol name follows the `module!symbol` convention, so symbols from different modules no longer collide.

The framework can hold many symbol tables in one symbol space inside a context. A module binds one translation layer to one symbol table and a module offset. A plugin asks for a module rather than selecting a global profile. This is the structural difference that enables multiple operating system modules in one analysis.

### Why exact matching matters

Structure layouts change between builds. A field that sits at one offset in a given kernel build may move in the next. Volatility 3 therefore matches identifiers strictly.

- Windows images carry a Program Database (PDB) GUID and age. A local symbol file must contain matching metadata.
- Linux and macOS images carry a banner string. The banner in the ISF file must match the image banner exactly, including compilation details.

The official documentation states that a generic table is not guaranteed to produce accurate results and is not accepted as a substitute. It also notes that it may be impossible to find the right symbols for an older Linux image. This is an accuracy feature, not a usability defect.

### A terminology map

| Volatility 2 idea | Volatility 3 idea | Practical effect |
|---|---|---|
| Profile | Symbol table or module | More than one table can exist in a context |
| vtypes Python definitions | JSON ISF files | Transferable, tool-independent format |
| Single symbol namespace | `module!symbol` names | Fewer collisions |
| Stacked address spaces | Graph of translation layers | Swap and multiple dependencies supported |
| Profile selection flag | Automagic identifier matching | Match is based on image data |
| Proxy objects re-read from image | Objects read once at construction | Deterministic snapshot |

## Depth 2 — Technical internals

### Windows identifiers

For Windows, Volatility accepts a string composed of the PDB GUID and age of the required PDB file. It searches all files under the configured symbol directories in the `windows` subdirectory. Files whose metadata matches the PDB name and GUID or age are used. If no local file matches, the framework may download the PDB from Microsoft's symbol server and convert it into JSON format.

A symbol table can be built manually from an appropriate PDB file with `pdbconv.py`, which ships with Volatility 3. The documented command sets `PYTHONPATH` to the repository root unless the library is installed in a system or virtual environment path. The output is an ISF JSON file placed under the windows symbol directory.

```bash
# Purpose: convert a Windows PDB into an ISF JSON symbol table.
# Installation: Volatility 3 source tree and matching PDB.
# Privileges: normal user; write to the symbols directory.
PYTHONPATH="." python volatility3/framework/symbols/windows/pdbconv.py
```

Check the tool's help in the installed build for input and output flags. Expected output is a JSON file. Common errors include a missing environment variable, a PDB from a different build, and a full disk. Record the GUID, age, PDB source, and conversion command.

### Linux and macOS identifiers

Linux and macOS share one mechanism. Generated ISF files contain the operating system banner. Automagic detects the banner string in the image and uses a cache to find the matching ISF file. Filenames do not matter because the cache maps banner strings to files.

The source is a kernel with debugging symbols. Most distributions strip the standard kernel and ship debugging information in a separate package. The tool `dwarf2json` converts a DWARF file into ISF JSON. The documented steps are: run the `banners` plugin on the image, find the matching debug kernel, build `dwarf2json`, convert the ELF file, and place the JSON under the appropriate symbol subdirectory. The project also provides example automation in `stock-linux-json.py`, and recommends a System.map for completeness.

```bash
# Purpose: convert a Linux debug kernel into an ISF JSON symbol table.
# Installation: Go toolchain and dwarf2json repository.
# Privileges: read debug kernel, write JSON to symbols directory.
./dwarf2json linux --elf /symbols/vmlinuz-debug > /symbols/volatility3/symbols/linux/kernel-exact.json
```

For macOS, replace `linux` with `mac` and place the file under the `mac` subdirectory. Expected output is a JSON file that automagic can match by banner. A banner that differs by compilation time or compiler version will not match.

```mermaid
flowchart TD
  A["Select analysis approach"] --> B{"Target version"}
  B -->|Volatility 2 historical| C["Find vtypes profile for exact build"]
  B -->|Volatility 3 current| D{"Operating system family"}
  D -->|Windows| E["Read PDB GUID and age"]
  D -->|Linux or macOS| F["Read exact banner string"]
  E --> G["Match or convert PDB to ISF JSON"]
  F --> H["Build ISF JSON with dwarf2json"]
  G --> I["Bind symbol table to layer as a module"]
  H --> I
  I --> J["Run plugin and record match status"]
```

The diagram separates the historical path from the current one. The current path splits by identifier type and converges on a module bound to a layer. The final step records match status, which is the documentation bridge between tooling and forensic reporting.

### Cache and storage

ISF files may be plain JSON or compressed with gzip or xz, and may be bundled in ZIP archives. Volatility decompresses them on use. It caches their contents under the user's home directory in `.cache/volatility3`, or under `$XDG_CACHE_HOME/volatility3` when set. The cache directory cannot currently be changed. A mapping cache links identifiers to filenames and is updated by automagic. A first run with many new files may be slow but can be interrupted safely.

### Object model differences

Volatility 2 wrapped native values in proxy objects that re-read data on each access. This supported live analysis but could make operation order matter. Volatility 3 objects inherit directly from Python types, so an integer object is a Python integer. Data is read once at construction and stays static. Volatility-specific metadata lives in a read-only `vol()` dictionary.

These differences matter when migrating scripts. A script written for proxy objects may rely on re-reading behavior that no longer exists. A value that changed between reads in Volatility 2 will be stable in Volatility 3, reflecting the captured image rather than a live system.

## Depth 3 — Forensic analysis

### What the symbol model lets an investigator observe

With the right table, plugins expose named fields: process identifiers, parent pointers, timestamps, interface addresses, and so on. With the wrong table, fields are read from wrong offsets. The output table looks the same in both cases. Verification of the symbol match is therefore an analytical step, not a setup detail.

### Artifact creation and storage

Profiles and ISF files are created from compiler-generated debugging data. They are stored outside the memory image. The image carries only an identifier. In Volatility 2 the investigator supplied the profile manually. In Volatility 3 automagic finds the table from the identifier. That shift reduces manual error but increases the importance of a complete symbol collection.

### Recovery method

Recovery means matching identifier to table, loading the table, binding it to a layer as a module, and reading objects. If the match fails, requirements remain unsatisfied. Verbose output shows which requirement failed. The documented `isfinfo` plugin lists known ISF files and their banner strings; it can be slow when many files exist.

### Reliability

A Windows table matched by GUID and age is strong because the identifier comes from the image itself. A Linux table must match an exact banner. A macOS table is easier to find because there are fewer kernels and one distribution. In all cases, a match confirms the table identity, not the integrity of the structures it describes.

### Supported conclusions

A matched table supports statements about named fields in the captured image. It does not prove acquisition correctness, absence of tampering, or human attribution. Keep symbol verification separate from the finding it enables.

### Alternative explanations

When a key field is odd or missing, alternatives include wrong symbol version, incomplete symbol cache, missing page, and structure tampering. Test these in order: confirm identifier, confirm file presence, confirm verbose log, then consider tampering.

## Depth 4 — Practical implementation

### Deciding which model an image needs

The first practical question is not which plugin to run. It is which framework version and operating system family apply to the case record. Old case notes may name a Volatility 2 profile. Do not convert that profile into a Volatility 3 symbol table; build a new table from debugging data instead.

### Verifying ISF metadata with Python

The script below prints metadata fields from an ISF file without interpreting the structures. It helps confirm that a file is present and carries an identifier. Validation status: NOT_TESTED.

```python
import json
from pathlib import Path

path = Path("/symbols/volatility3/symbols/windows/ntkrnlmp.json")
with path.open("r", encoding="utf-8") as handle:
    data = json.load(handle)

meta = data.get("metadata", {})
print("producer:", meta.get("producer", "not recorded"))
print("os:", meta.get("os", "not recorded"))
print("arch:", meta.get("arch", "not recorded"))
for key in ("classes", "banners"):
    value = meta.get(key, [])
    print(key, "entries:", len(value))
```

The objective is a presence and identity check. Dependencies are Python standard library. The script reads only. Key functions are `json.load()` and dictionary access. Expected output is a few metadata lines. A `JSONDecodeError` indicates a corrupt or compressed file; this simple script does not decompress, while Volatility does. A limitation is that metadata keys vary by producer version, so a missing key is not proof of a bad file. Evidence integrity is unaffected.

### Migrating a command workflow

A safe migration follows these steps.

1. Read the old case record and identify the operating system build and framework version.
2. Install Volatility 3 in a clean environment and record `vol --version` if available.
3. List plugins with `vol -l` and select a verified name from the installed build.
4. Determine the image identifier: PDB GUID and age for Windows, banner for Linux or macOS.
5. Obtain or build the matching ISF file and record its source and hash.
6. Run the plugin with verbose logging on a working copy.
7. Compare the new output with the old output only after confirming both symbol models.

Do not expect byte-for-byte identical tables between versions. Column names, types, and missing-value markers can differ.

### Recording a symbol manifest

```yaml
image_id: MEM-0006
os_family: windows
framework_version: "<record from vol --version>"
identifier_type: pdb_guid_age
identifier: "<record from verbose log>"
isf_file: ntkrnlmp.json
isf_sha256: "<record from case manifest>"
conversion_tool: pdbconv.py
match_status: verified
plugin: windows.pslist
```

This is a template, not captured output. Fill each placeholder from a real run. Keep this record with the derived output, not with the evidence.

## Depth 5 — Advanced tasks

### Multi-build fleets

Large environments contain many kernel builds. Maintain an inventory that maps build identifiers to ISF files. Organize files by operating system subdirectory and rely on the identifier cache rather than descriptive names. Verify that duplicate files do not carry conflicting metadata.

### Automation of table generation

A script can download debug packages, verify signatures, run `dwarf2json`, and place output in the correct directory. Version the script and record every input. Prevent silent overwrites by naming files with the identifier and hash. Test the pipeline against a synthetic image with a known banner.

### Research and old images

An old Linux image may have no available debug package. State this limitation clearly. Do not substitute a nearby build to obtain output. If research requires experimental symbols, label the result as research and keep it out of case findings.

### Encrypted evidence

Encryption can hide the identifier needed for matching. Without the identifier, automagic cannot select a table. Report the gap rather than guessing. A symbol mismatch combined with encryption produces high risk of incorrect interpretation.

### Anti-forensic indicators

An attacker rarely changes compiler-generated symbol data, but can alter structures described by it. A verified symbol match does not rule out tampering. Compare multiple enumeration sources where the installed build supports it, and document disagreement as a lead.

## Common mistakes

- Searching for a vtype profile when using Volatility 3.
- Assuming a near-match banner is good enough.
- Reusing a Volatility 2 script that expects proxy objects.
- Trusting output when match status was not recorded.
- Placing an ISF file in the wrong symbol subdirectory.
- Forgetting that Linux debug packages are often separate from the standard kernel package.

## Worked example: migrating an old case note

An old case note says that a Volatility 2 profile named for a specific Windows build was used to enumerate processes. A reviewer asks for the same analysis with Volatility 3. The analyst does not search for a converted profile. Instead, the analyst treats the old note as a source of context: operating system family, build information, and the date of the image.

The analyst installs Volatility 3, records the version, and lists plugins. The chosen name is `windows.pslist`. Automagic reads the PDB identifier from the image and either finds a matching ISF file or obtains the exact PDB. The analyst records the identifier and the symbol source. The old vtypes profile is kept as historical documentation but is not used by the new framework.

The two outputs are compared only after symbol verification. Differences in column names, ordering, or missing-value markers are expected. A difference in the set of processes is not expected and triggers investigation: it may reflect a different enumeration source, a capture gap, or a structure change between the two runs. The report states that the Volatility 2 result is historical and that the Volatility 3 result is the current analysis.

## Worked example: an old Linux image with no debug package

A Linux image has a banner that no longer appears in the distribution's repositories. The exact debug package is unavailable. The correct outcome is a documented limitation. The analyst records the banner, the searched repositories, and the conclusion that no exact table exists. No plugin output is produced.

A tempting shortcut is to use a table from a nearby build. That shortcut must be rejected. A nearby build can share most structure layouts while differing in one field, which produces output that looks correct except for the field that matters. The report states that analysis with Volatility 3 could not be completed because symbol matching failed, and recommends preserving the image for future work if symbols become available.

## What changes for scripts

A script written for Volatility 2 often assumes that a profile name is passed explicitly and that object values behave like proxy objects. Neither assumption holds in Volatility 3. The migration steps are:

1. Replace profile selection with symbol table preparation and identifier verification.
2. Replace bare plugin names with namespaced verified names.
3. Replace assumptions about re-read data with the expectation that objects are fixed at construction.
4. Replace direct use of proxy object behavior with ordinary Python types.
5. Preserve the old script as historical documentation, not as a runnable tool.

The migration is a rewrite of assumptions, not a mechanical rename. A reviewer should be able to see which assumptions changed and why.

## Choosing between historical and current tools

There are legitimate reasons to read old Volatility 2 notes. An old case file may need interpretation, or a historical method may explain why an artifact was collected. Running Volatility 2 on new evidence is not recommended in this vault. The current framework has better symbol handling and a more general layer model. If a historical tool is used for research, label the result as historical and keep it separate from case findings.

## Reviewer checklist

A reviewer should confirm the following.

1. The framework version was recorded and matches the workflow used.
2. No vtypes profile was treated as a Volatility 3 symbol table.
3. The image identifier was read from the image, not assumed.
4. The ISF file was built from an exact debug source.
5. Conversion tools and versions were recorded.
6. Match status was stated explicitly.
7. Any near-match attempt was rejected and documented.

These checks protect against the most dangerous failure in memory analysis: confident output from the wrong structure definitions.

## Frequently asked questions

### Is a Volatility 2 profile still useful?

Only as historical documentation. It can explain an old case note or an old method. It cannot be used by Volatility 3. Build a new symbol table from the exact debugging source for the image instead.

### What is vtypes?

It was the Python-based format used by Volatility 2 profiles to describe structures. Because it was executable Python, it was less transferable than a data format. Volatility 3 uses JSON Intermediate Symbol Format files, which can be consumed by other tools.

### Why did the namespace change?

Volatility 2 kept all symbols in one namespace, so names from different modules could collide. Volatility 3 uses `module!symbol` names. This lets a context hold many symbol tables without ambiguity.

### What identifier does Windows use?

The Program Database GUID and age. Volatility reads it from the image, searches local symbol files for matching metadata, and may download the PDB from Microsoft's symbol server if no local match exists. The PDB can also be converted manually with `pdbconv.py`.

### What identifier do Linux and macOS use?

The operating system banner. It is produced at build time and can include compilation details. The banner in the symbol file must match the image banner exactly. DWARF data from a matching debug kernel is converted with `dwarf2json`.

### Why can I not use a generic Linux table?

Because kernel configuration changes structure layouts. A generic table would reduce accuracy and limit the structures available to plugins. The framework deliberately refuses a near match. An old image with no available debug package is a real limitation.

### Do objects behave differently between versions?

Yes. Volatility 2 used proxy objects that re-read data on each access. Volatility 3 objects inherit from Python types and read data once at construction. A script migrated between versions must change its assumptions, not just its command names.

### What should a reviewer check first in a migrated case?

Confirm the framework version, the plugin name from that version's list, the symbol source and match status, and the preservation of the original output. Differences between old and new column sets are expected; differences in observed entities are not.

### Practical differences in naming

A Volatility 2 profile was often named after an operating system build and selected explicitly. A Volatility 3 symbol file is identified by metadata, and its filename is flexible. This difference surprises analysts who search for a specific filename. For Windows, search by Program Database GUID and age. For Linux and macOS, search by banner. The symbol inventory lists what the framework knows, which is more useful than a directory listing.

### What to keep from an old case

Keep the old profile name as historical context, not as a tool input. Keep the image and its original hash. Keep the old output and note that it was produced by a different framework. Record the old column names so that a comparison does not mistake a renamed column for a changed artifact. Finally, record which conclusions remain valid after the new analysis. A migration is a documentation exercise as much as a technical one.

### Why the object model change matters

A Volatility 2 proxy object could re-read data from the image on each access. That behavior helped when analyzing live memory that changed during a run. Volatility 3 reads once at construction. The captured image is static, so this is correct for forensics. It also means a script that expected a value to change between accesses will behave differently. Migration requires changing that assumption explicitly and documenting it.

### Decision table for a migrated workflow

| Situation | Correct action |
|---|---|
| Old note names a vtypes profile | Treat as historical context only |
| New image has Windows build data | Obtain PDB by GUID and age, convert to ISF |
| New image has Linux banner | Obtain exact debug kernel, convert with dwarf2json |
| No debug package exists | Document the limitation, do not force a near match |
| Old and new output columns differ | Record both, compare entities, not column positions |

This table captures the migration rules in a form that a reviewer can check quickly.

### Closing reminder for students

When you see a memory analysis result, ask one question before accepting it: which description of the operating system structures produced this value? In Volatility 2 the answer was a profile. In Volatility 3 it is a symbol table matched by an identifier from the image. The rest of the analysis rests on that answer. A student who forms this habit will spot symbol problems early and will avoid presenting plausible but wrong values as findings.

Keep a small migration note in your own study material. Record the old concept, the new concept, and one practical consequence for each pair: profile to symbol table, vtypes to JSON, stacked address space to layer graph, and proxy object to fixed object. Reviewing that note before a new case prevents old assumptions from slipping back in.

## Summary

Profiles and symbol tables solve the same problem in different ways. Volatility 2 used one Python profile and a single namespace. Volatility 3 uses JSON ISF tables, `module!symbol` names, and identifier-based matching. Windows tables match a PDB GUID and age; Linux and macOS tables match an exact banner. Migrating a workflow means rebuilding the symbol source, not converting the old profile. Record the identifier, table source, and match status for every run.

## References

- [Changes between Volatility 2 and Volatility 3](https://volatility3.readthedocs.io/en/latest/vol2to3.html) — Volatility Foundation. Accessed 2026-11-27.
- [Creating New Symbol Tables](https://volatility3.readthedocs.io/en/latest/symbol-tables.html) — Volatility Foundation. Accessed 2026-11-27.
- [Volatility 3 Basics](https://volatility3.readthedocs.io/en/latest/basics.html) — Volatility Foundation. Accessed 2026-11-27.
- [Volatility 3 Documentation](https://volatility3.readthedocs.io/en/latest/) — Volatility Foundation. Accessed 2026-11-27.
- [dwarf2json repository](https://github.com/volatilityfoundation/dwarf2json) — Volatility Foundation. Accessed 2026-11-27.
- [stock-linux-json.py](https://github.com/volatilityfoundation/volatility3/blob/develop/development/stock-linux-json.py) — Volatility Foundation. Accessed 2026-11-27.
- [Volatility Foundation](https://www.volatilityfoundation.org/) — Volatility Foundation. Accessed 2026-11-27.
- [NIST SP 800-86](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Historical guidance. Accessed 2026-11-27.
