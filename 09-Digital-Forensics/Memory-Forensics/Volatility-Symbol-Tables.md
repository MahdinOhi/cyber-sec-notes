---
title: Volatility Symbol Tables
aliases:
  - Volatility ISF Files
  - Volatility Symbols
tags:
  - digital-forensics
  - memory-forensics
  - volatility
  - symbols
type: architecture
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Memory Forensics
difficulty: advanced
---

# Volatility Symbol Tables

> [!info]+ Key idea
>
> A symbol table tells Volatility how to interpret the bytes in an image. Volatility 3 stores symbols and types in JSON Intermediate Symbol Format files. Windows tables are matched by a PDB identifier, while Linux and macOS tables are matched by an exact banner string. Without the right table, output can be empty, unreadable, or confidently wrong.

## Introduction

A raw memory image contains bytes, not named structures. The operating system knows that a certain offset holds a process identifier and another offset holds a timestamp. Volatility needs the same knowledge. It gets that knowledge from symbol tables. This note explains what symbol tables contain, how Volatility finds them, how they are built for each operating system family, and how an analyst verifies that the right table was used. See [[Volatility-Profiles-and-Symbols]] for the historical contrast with Volatility 2 profiles and [[Volatility-Architecture]] for the place of symbols in the context.

> [!warning]+ Symbol mismatch is a silent risk
>
> A wrong symbol table can produce values that look reasonable. Record the symbol source, identifier, and match status for every analysis run. Never present output as verified when the symbol match is uncertain.

## Depth 1 — Fundamentals

### What a symbol table contains

Most compiled programs produce debugging information that describes their structures. A symbol is usually an address paired with a template. A template describes a structure's size, members, offsets, and possibly the meaning of enumerated values. A symbol table is a collection of these symbols and types.

Volatility 3 uses the naming convention `module!symbol`. This prevents collisions between symbols from different modules. The older Volatility 2 profile placed all symbols in one namespace and could not separate modules cleanly. The modern convention is one reason Volatility 3 supports more complex operating systems.

### Intermediate Symbol Format

Volatility reads symbols from JSON files called Intermediate Symbol Format (ISF) files. The format is a common intermediary between Windows PDB (Program Database) files, Linux DWARF (Debugging With Arbitrary Record Format) files, and the framework's internal Python representation. A single format lets the framework consume debugging data from several toolchains.

ISF files may be stored as plain `.json`, compressed as `.json.gz` or `.json.xz`, or bundled in ZIP archives. Volatility decompresses them when used. It also caches their contents, compressed, in the user's home directory under `.cache/volatility3`, or under `$XDG_CACHE_HOME/volatility3` when that environment variable is set. The cache directory cannot currently be changed through configuration.

### Where symbol files live

By default, symbol files live under the `volatility3/symbols` directory. Operating system subdirectories such as `windows`, `linux`, and `mac` hold the relevant files. The symbols directory is configurable within the framework and can usually be set in the user interface. Volatility maintains a cache that maps an identifier for each file to its filename. Automagic updates this cache during standard runs. A first run with many new files can take time, but it can be interrupted safely and restarted.

### Two identification models

Windows and Linux/macOS use different identifiers.

- Windows: the framework reads a PDB GUID and age from the image. It searches local symbol files for metadata matching that identifier. If none matches, it may download the PDB from Microsoft's symbol server and convert it.
- Linux and macOS: the framework reads an operating system banner string. The banner in the ISF file must match the banner in the image exactly, including compilation details.

The exact-match rule for Linux is deliberate. Different kernel configurations produce different structure layouts. A generic table would reduce accuracy and limit the structures plugins can rely on. Volatility does not provide a simple way to force a mismatched file to match.

## Depth 2 — Technical internals

### The symbol space and modules

A context can store one symbol space. A symbol space can hold many symbol tables. A module binds a translation layer to a symbol table and a module offset. Most plugins request a module through a `ModuleRequirement`; automagic supplies the layer, the symbol table name, and the offset.

This design matters because a single image may need several tables. A Windows image has kernel symbols plus possible user-space module symbols. A Linux image has kernel symbols tied to one exact banner. Keeping them in one symbol space with `module!symbol` names avoids collisions.

```mermaid
flowchart TD
  IMG["Memory image"] --> AM["Automagic reads identifiers"]
  AM --> GUID["Windows PDB GUID and age"]
  AM --> BAN["Linux or macOS banner string"]
  GUID --> SEARCH["Search local symbols directory"]
  BAN --> SEARCH
  SEARCH --> HIT{"Exact match found"}
  HIT -->|No| BUILD["Convert debug file or download PDB"]
  HIT -->|Yes| LOAD["Load ISF JSON into symbol space"]
  BUILD --> LOAD
  LOAD --> MOD["Module binds layer and symbols"]
  MOD --> PLUGIN["Plugin reads typed objects"]
```

The diagram shows the two identifier paths converging on the symbol search. A match loads an ISF file into the symbol space. A miss triggers conversion or download before loading. The resulting module is what the plugin uses. An analyst who sees an unsatisfied requirement should inspect which path failed.

### Windows symbol tables

For Windows, Volatility accepts a string made from the PDB GUID and age. It searches files under the configured symbol directories in the `windows` subdirectory. Any file with matching metadata is used. If no file matches, the framework downloads the PDB from Microsoft's symbol server and converts it to JSON.

A table can also be built manually from an appropriate PDB file. The primary tool is `pdbconv.py`, which ships with Volatility 3. The documented invocation sets `PYTHONPATH` to the repository root unless the library is installed in the system path or a virtual environment.

```bash
# Purpose: convert a Windows PDB file into an ISF JSON symbol table.
# Installation: Volatility 3 source tree and an appropriate PDB file.
# Privileges: normal user; write access to the symbols directory.
# Syntax documented by the project:
PYTHONPATH="." python volatility3/framework/symbols/windows/pdbconv.py
```

The command reads debugger information and writes JSON. Expected output depends on the tool's flags and version; check `--help` in the installed build before use. Common errors include a missing `PYTHONPATH`, an incompatible PDB, and a full disk. The resulting file belongs under the `windows` subdirectory of the symbols directory. Record the PDB source, GUID, age, and conversion command in the case notes.

### Linux and macOS symbol tables

Linux and macOS share an identification mechanism. Generated ISF files contain an identifying banner string. Automagic detects the banner in the image and uses the cache to find the matching file. Filenames do not matter because the cache maps banner strings to files.

The source of the information is a kernel with debugging symbols. Most distributions ship a stripped standard kernel and place debugging information in a separate package that must be installed or downloaded. The tool `dwarf2json` converts a DWARF file from the debug kernel into an ISF JSON file. The documented workflow is:

1. Run the documented `banners` plugin on the image to learn the exact banner.
2. Locate the debug kernel that matches that banner.
3. Clone or update `dwarf2json` and build it if the source changed.
4. Run `dwarf2json linux --elf [debug kernel] > [kernel name].json`; for macOS use `mac` instead of `linux`.
5. Copy the JSON file into `[symbols directory]/linux` or `[symbols directory]/mac`.

```bash
# Purpose: convert a Linux debug kernel into an ISF symbol table.
# Installation: Go toolchain and the dwarf2json repository.
# Privileges: normal user; read the debug kernel, write the JSON file.
git clone https://github.com/volatilityfoundation/dwarf2json
cd dwarf2json
go build
./dwarf2json linux --elf /symbols/vmlinuz-debug > /symbols/volatility3/symbols/linux/kernel-custom.json
```

Expected output is a JSON file. If the banner in the image differs by even a compilation detail, automagic will not match it. This is intentional. Common errors include using a debug kernel from a different build, a missing System.map, and a JSON file placed in the wrong directory. The project provides `stock-linux-json.py` as example code for building JSON from URLs for a debug package and System.map. System.map is recommended for completeness, although DWARF data often contains the needed symbol offsets.

The documented `isfinfo` plugin lists the ISF files Volatility knows about and the banner strings they search for. It can be slow when many files are present. Use it to confirm that a newly added file is visible.

### Cache behavior

Volatility caches decompressed symbol content and an identifier-to-filename mapping. The cache lives under the user's home directory and cannot currently be relocated. If a large number of new symbol files are detected, cache update may take time. Interrupting is safe. After files are cached, later runs are faster. In a shared laboratory, each user has a separate cache, so symbol availability may differ between accounts even when the symbols directory is shared.

## Depth 3 — Forensic analysis

### What a symbol table lets an investigator observe

A symbol table makes named fields readable. With the correct table, a process structure yields an identifier, a name, and timestamps. With the wrong table, those fields may point at unrelated bytes. The plugin output itself does not reveal that the table was wrong. The analyst must verify the match independently.

### Artifact creation and storage

Symbol tables are created outside the memory image, usually during software compilation and packaging. They are stored as JSON files in a symbols directory and cached in the user's home directory. The image contains only identifiers such as a PDB GUID and age or a banner string. The table and the image meet during automagic.

### Recovery method

Recovery means matching the image identifier to a table, loading the table into the symbol space, and binding it to a translation layer as a module. Plugins then construct objects from templates at known offsets. If the match fails, requirements remain unsatisfied and the plugin does not run.

### Reliability

Reliability is highest when the table was produced from the exact build that produced the image. Windows tables derived from the image's own PDB identifier are strong. Linux tables require an exact banner match; the documentation states that a generic table is not accepted and that it may be impossible to find the right symbols for an old image. macOS has fewer kernels and one distribution, which makes matching easier.

### Supported conclusions

A correct symbol table supports conclusions about named fields. It does not prove that the operating system structures themselves were not altered after capture. Nor does it validate the acquisition method. Symbol correctness is one link in a chain that also includes evidence integrity and acquisition documentation.

### Alternative explanations

When output is missing or odd, alternatives include a missing symbol table, a mismatched banner, an incomplete symbol cache, an unreadable page, and a deliberately altered structure. Distinguish these by checking verbose output and the `isfinfo` listing before concluding that an artifact is absent.

## Depth 4 — Practical implementation

### Inspecting an ISF file with Python

The following script reads the metadata section of an ISF JSON file and prints identifying fields. It helps verify that a downloaded or generated file is visible and well formed. Validation status: NOT_TESTED.

```python
import json
from pathlib import Path

path = Path("/symbols/volatility3/symbols/linux/kernel-custom.json")

with path.open("r", encoding="utf-8") as handle:
    data = json.load(handle)

metadata = data.get("metadata", {})
for key in ("name", "producer", "os", "arch", "type", "classes", "banners"):
    if key in metadata:
        value = metadata[key]
        if isinstance(value, list):
            print(f"{key}: {len(value)} entries")
            for item in value[:3]:
                print("  ", item)
        else:
            print(f"{key}: {value}")
```

The objective is a quick check of file structure and identifiers. Dependencies are the Python standard library. Installation is not required beyond placing the JSON file on disk. The script reads only; it writes nothing. Key functions are `json.load()` and `Path.open()`. Expected output is a list of metadata keys and values, including banner strings for Linux and macOS files. An error such as `JSONDecodeError` means the file is corrupt or compressed without decompression; Volatility handles compressed files itself, but this simple script does not. A limitation is that metadata keys vary by producer version, so missing keys are not necessarily errors. Evidence integrity is unaffected because the script does not write to the evidence or symbol source directories.

### Verifying a banner match

```bash
# Purpose: list banner strings recorded in available ISF files.
# Installation: Volatility 3 with configured symbols directory.
# Privileges: read-only.
# Confirm the exact plugin name in vol -l for the installed build.
vol isfinfo
```

Expected output is a listing of known ISF files and their banner strings for Linux and macOS. A missing file indicates it is outside the configured symbols directory or that the cache needs updating. Do not edit the cache by hand; place the file correctly and rerun.

### Building a symbol manifest

Record the following for each case: image identifier and hash, operating system family, PDB GUID and age or banner string, ISF filename and hash, symbol source URL or package name, conversion tool and version, conversion command, and match status. This manifest turns a hidden dependency into reviewable documentation.

```json
{
  "image_id": "MEM-0002",
  "image_sha256": "<recorded from case manifest>",
  "os_family": "linux",
  "banner": "<recorded from banners plugin>",
  "isf_file": "kernel-custom.json",
  "isf_sha256": "<recorded from case manifest>",
  "symbol_source": "<distribution debug package>",
  "conversion_tool": "dwarf2json",
  "match_status": "verified"
}
```

The JSON block is a template, not captured output. Fill placeholders from real records. Expected use is inclusion in the case documentation set. Do not leave placeholder text in a final report.

## Depth 5 — Advanced topics

### Automating symbol acquisition

A laboratory can script the download of debug packages and conversion to ISF JSON. Keep the script versioned and record every input. Verify package signatures where the distribution provides them. Never let a script overwrite an existing table silently; store tables by identifier and hash.

### Cross-version analysis

Analyzing multiple images from the same fleet often requires several symbol tables. Organize files under the operating system subdirectory and rely on the identifier cache rather than descriptive filenames. Maintain a fleet inventory that maps builds to banner strings or PDB identifiers. This reduces the temptation to force a near match.

### Encrypted and stripped kernels

A stripped kernel without a matching debug package cannot be analyzed reliably. Encryption may prevent reading the banner or the structures. In these cases, state the limitation explicitly. Do not substitute a table from a different build to obtain output; plausible output from wrong offsets is worse than a clear failure.

### Anti-forensic considerations

An attacker generally does not alter compiler-generated debugging data, but can alter kernel structures that symbols describe. A symbol match does not rule out structure tampering. Combine symbol verification with structural consistency checks such as comparing process list and process tree output.

### Research and contribution

When a needed table does not exist, building it from an exact debug kernel is a useful contribution. Test the resulting file against a synthetic image with known processes. Document the tool versions and the exact banner. Share the file only when licensing permits redistribution. Keep research tables clearly labeled in the symbols directory.

## Common mistakes

- Using a symbol table from a nearby kernel version because the banner almost matches.
- Assuming filenames matter for Linux matching; the banner mapping is what counts.
- Forgetting that the cache lives in the user's home directory.
- Treating an empty plugin result as proof that no artifact exists.
- Omitting the symbol source from case documentation.
- Placing a JSON file outside the configured symbols directory.

## Worked example: preparing a Linux symbol table

An analyst has a Linux image and needs `linux.pslist` output. The first run fails with an unsatisfied requirement. The analyst runs the documented `banners` helper and records the banner string verbatim, including the compiler and build date. That string is the only reliable key to the right symbol table.

The analyst locates the distribution's debugging package for that exact kernel build. Most distributions ship the standard kernel without debugging information, so the ordinary package is not enough. The debug kernel is installed or downloaded from the distribution's own repository, and its signature is verified where the distribution provides one. The analyst builds `dwarf2json` from its repository, converts the ELF (Executable and Linkable Format) file to JSON, and places the result in the `linux` subdirectory of the symbols directory.

Running the documented `isfinfo` helper confirms that the new file is known and shows which banner it matches. The banner must match exactly. If the build date differs by one detail, the framework will not use the file. The analyst then reruns the plugin and preserves both the failed and successful logs. The symbol manifest records the debug package name, the conversion command, the tool version, and the hash of the JSON file.

## Worked example: a Windows symbol download

A Windows image produces a PDB GUID and age during automagic. No local symbol file matches. The framework can download the PDB from Microsoft's symbol server and convert it to JSON. The analyst records that a download occurred and keeps a copy of the source identifier. If the environment has no internet access, the analyst obtains the PDB through an approved offline channel and converts it with `pdbconv.py`.

The converted file goes under the `windows` subdirectory. The analyst verifies that the file metadata matches the image identifier before continuing. A metadata mismatch means the wrong PDB was supplied. The run is stopped, not patched. This discipline matters because a wrong Windows table can still produce rows with plausible values.

## Cache behavior in practice

The symbol cache lives in the user's home directory. Two analysts on the same machine may have different cache states even when they share a symbols directory. A first run over a large symbol collection can take time while the identifier mapping is built. The official documentation says the update can be interrupted safely and restarted without repeating the work, as long as the files stay in the same location.

The cache location cannot currently be changed through configuration. This is a practical constraint for shared laboratory machines and for environments that forbid writing to user home directories. Plan for it before the case begins rather than during an outage. If a symbol file is moved after caching, the mapping may need to be rebuilt. Keep symbol files in a stable location for the life of the case.

## Common symbol failures and responses

- No match for a Linux banner: the debug package is missing or from a different build. Obtain the exact package. Do not relax the match.
- No match for a Windows identifier: the local table is absent and download is unavailable. Obtain the exact PDB.
- Slow first run: the identifier cache is being built. Wait or interrupt safely and restart.
- Plugin returns empty output with no error: confirm the symbol table actually loaded using verbose output and the symbol inventory.
- Values look plausible but wrong: verify the symbol match before considering tampering.
- JSON file not visible: confirm it is under the correct operating system subdirectory and that the symbols directory is configured.

Each response preserves the original run record. An analyst never overwrites a failed run with a successful one, because the failed run documents why the symbol work was needed.

## Reviewer checklist

A reviewer should confirm the following from the record.

1. The image identifier was recorded from the image, not assumed from a filename.
2. The ISF file hash and source were recorded.
3. The conversion tool and version were recorded where conversion was needed.
4. The match status was stated explicitly.
5. Verbose output showing the selected symbol table was preserved.
6. No near match was forced to obtain output.
7. Derived output stays outside the evidence area.

This checklist turns a hidden dependency into an auditable fact. It also makes a failed analysis defensible: an image without exact symbols is a limitation, not an examiner error.

## Frequently asked questions

### What exactly is an ISF file?

It is a JSON Intermediate Symbol Format file that holds symbols and type definitions derived from debugging information. It acts as a common format between Windows Program Database files, Linux DWARF files, and the framework's internal Python objects. Volatility can read plain JSON, compressed JSON, and ZIP archives containing symbol files.

### Why must a Linux banner match exactly?

Different kernel configurations change structure layouts. A version number alone does not identify a layout. The banner can include compilation time and compiler version. Accepting a near match would risk reading fields from the wrong offsets, so the framework requires an exact match.

### Where does Volatility cache symbols?

Compressed symbol content is cached under the user's home directory in `.cache/volatility3`, or under `$XDG_CACHE_HOME/volatility3` when that variable is set. The cache directory cannot currently be changed. A mapping cache links identifiers to filenames and is updated by automagic.

### Can I rename a symbol file?

For Windows, the framework searches file metadata rather than relying on the filename. For Linux and macOS, the cache maps banner strings to files, so filenames are also flexible. Keep files in the correct operating system subdirectory and in a stable location so that the cache remains valid.

### What if no symbol table matches?

Stop. Record the identifier and the searched sources. Obtain the exact debugging package or Program Database file. Do not substitute a nearby build. An unmatched image is a documented limitation, not a failed analyst.

### Does a symbol match prove the image is authentic?

No. It proves that a table describing a specific build was selected. It says nothing about how the image was collected or whether structures were altered before capture. Keep symbol verification separate from acquisition verification.

### Why is `isfinfo` sometimes slow?

It lists every ISF file known to the framework and, for Linux and macOS, the banner strings they match. A large symbol directory makes this take time. The result is worth preserving because it documents what was available at the time of the analysis.

### Should I build symbol tables during the case?

Only if the exact debug source is available and the conversion is documented. Record the tool, version, command, input file, and output hash. Testing against a synthetic image with known structures is good practice before relying on a newly built table.

### Verification before reliance

A symbol file is a technical dependency that must be verified before output is relied upon. Verification has three parts: the identifier came from the image, the file metadata matches that identifier, and the framework reported loading that file. Verbose output supplies the third part. Record all three. If only the first two are present, the analysis is still reviewable but less certain.

### Keeping symbol records with output

Store the symbol manifest beside the derived output it enabled. A reviewer who opens a process export should find the symbol source and match status without hunting through other files. This habit also prevents a common error: reusing an output file after the symbol table was replaced. Label superseded runs clearly and keep them.

## Summary

Symbol tables are the bridge between raw bytes and named structures. Volatility 3 stores them as JSON ISF files, finds them through a cache, and matches Windows images by PDB identifier and Linux or macOS images by exact banner. The correct table is a precondition for reliable output. Record the table, its source, and the match status for every run, and state uncertainty when a match cannot be confirmed.

## References

- [Creating New Symbol Tables](https://volatility3.readthedocs.io/en/latest/symbol-tables.html) — Volatility Foundation. Accessed 2026-11-27.
- [Volatility 3 Basics](https://volatility3.readthedocs.io/en/latest/basics.html) — Volatility Foundation. Accessed 2026-11-27.
- [Volatility 3 Documentation](https://volatility3.readthedocs.io/en/latest/) — Volatility Foundation. Accessed 2026-11-27.
- [dwarf2json repository](https://github.com/volatilityfoundation/dwarf2json) — Volatility Foundation. Accessed 2026-11-27.
- [stock-linux-json.py](https://github.com/volatilityfoundation/volatility3/blob/develop/development/stock-linux-json.py) — Volatility Foundation. Accessed 2026-11-27.
- [Linux Getting Started Tutorial](https://volatility3.readthedocs.io/en/latest/getting-started-linux-tutorial.html) — Volatility Foundation. Accessed 2026-11-27.
- [NIST SP 800-86](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Historical guidance. Accessed 2026-11-27.
- [Python 3 Documentation](https://docs.python.org/3/) — Python Software Foundation. Accessed 2026-11-27.
