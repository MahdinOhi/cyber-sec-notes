---
title: Hex-Editors
aliases:
  - Hex Editor
  - 010 Editor
  - HxD
  - xxd
tags:
  - digital-forensics
  - evidence-analysis
  - tool
  - binary-analysis
type: tool
category: evidence-analysis
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Hex-Editors

> [!info]+ Key idea
>
> A hex editor displays the raw bytes of a file and lets an analyst inspect or change them. In forensics it is used on a working copy to verify structures, view headers, and confirm strings, and editing must never be performed on original evidence.

## 1. Fundamentals

### Definition and purpose

A hex editor is a program that shows file content as hexadecimal bytes alongside an ASCII representation. It allows navigation by offset, selection of byte ranges, and comparison of files. Some editors include templates, search, and byte-level editing.

In forensic work the primary purpose is inspection. An examiner uses a hex editor to view a file signature, confirm a string at a reported offset, inspect a header, or compare two files byte by byte. Editing is sometimes useful in a laboratory to create a controlled test file, but it is not part of evidence examination.

Common tools include HxD on Windows, 010 Editor on several platforms, Hex Fiend on macOS, and command-line `xxd` on Linux and macOS. This note covers the category rather than one product.

### Why the tool exists

High-level parsers present decoded fields. They can hide the underlying bytes and make assumptions. A hex editor gives direct access to those bytes. That is essential when a parser output is surprising, a file header is damaged, or an exact byte sequence must be verified.

The tool is also a teaching aid. A beginner can see how a PNG signature, a PE header, or a SQLite header appears in a file. That concrete view builds understanding of file formats. See [[Magic-Bytes]] and [[File-Signatures]].

### Terminology defined at first use

- Byte: eight bits, shown as two hexadecimal digits.
- Offset: the position of a byte in a file, usually shown in hexadecimal.
- Hexadecimal: base-16 notation using digits 0-9 and letters A-F.
- ASCII pane: the area showing printable interpretation of bytes.
- Signature or magic bytes: a byte sequence at the start of a file that indicates its format.
- Template: a structured layout definition applied by some editors to decode fields.
- Carving: recovering data by signature rather than by file-system metadata. See [[File-Carving]].
- Working copy: a verified duplicate of evidence. See [[Original-vs-Forensic-Image-vs-Working-Copy]].

### Supported operating systems and evidence formats

Hex editors exist for all major platforms. They operate on raw bytes, so any file can be opened. Large forensic images may exceed the practical capacity of a graphical editor; command-line tools or specialised viewers are better for those.

| Tool | Platform | Notable feature |
|---|---|---|
| HxD | Windows | Fast large-file viewing and comparison |
| 010 Editor | Windows, macOS, Linux | Binary templates for structured formats |
| Hex Fiend | macOS | Native macOS interface |
| `xxd` | Linux, macOS, Windows ports | Command-line hex dump and reverse |
| `od` | Unix-like systems | Standard octal and hex dump utility |

### A simple example

A strings utility reports a URL at offset `0x1a40`. An examiner opens the file in a hex editor, jumps to that offset, and confirms the bytes. They also inspect the first bytes of the file to check the signature. They record the offset and signature in the case notes. No bytes are changed.

## 2. Technical internals

### How a hex editor works

A hex editor reads a byte stream and maps offsets to displayed rows. Each row typically shows 16 bytes. The ASCII pane maps byte values to printable characters and uses a placeholder for non-printable bytes. Search functions scan for byte sequences or text.

The diagram shows the verification path used in forensics.

```mermaid
flowchart TD
  A["File working copy"] --> B["Byte stream reader"]
  B --> C["Offset to row mapping"]
  C --> D["Hex and ASCII panes"]
  E["Reported offset from strings or YARA"] --> F["Jump to offset"]
  F --> D
  D --> G["Visual confirmation"]
  G --> H["Case note with offset and bytes"]
  B --> I["Signature check at offset zero"]
```

The reader and mapping produce the view. An offset from another tool drives a jump. The analyst confirms the bytes visually and records the observation. A signature check at offset zero is a separate common step.

### Templates and structures

Advanced editors apply templates that describe a binary structure. A template can label fields in a PNG header or a PE file. Templates are interpretive aids maintained by tool vendors or communities. Verify template results against official format documentation before relying on them.

### Installation and dependencies

Install a graphical editor from the vendor site, or use `xxd` from the system package manager. Record the tool and version in the case notes. Some editors store configuration in user profiles; that is not case evidence.

### Interface

Most graphical hex editors share these areas.

| Area | Purpose | Forensic note |
|---|---|---|
| Hex pane | Byte values by offset | Primary view |
| ASCII pane | Printable interpretation | Can mislead for binary data |
| Offset field or goto | Jump to position | Use offsets from other tools |
| Search | Find bytes or text | Record the search pattern |
| Compare | Compare two files | Useful for before and after copies |
| Template pane | Structured fields | Verify against specification |

### Important controls

Use read-only mode where available. Keep edits disabled on evidence copies. If a comparison is needed, open two working copies side by side. Record the exact byte range examined.

### Evidence integrity behaviour

Opening a file in a hex editor normally does not change it. Saving after an edit does. Some editors create temporary files or update metadata. Work on a working copy and hash before and after. Never open original evidence in an editable mode.

## 3. Forensic analysis

### Observable evidence

Bytes at an offset are observations. A signature at offset zero is an observation about the file header. A confirmed string is an observation about printable bytes at a location.

Interpretation follows. A PNG signature supports the statement that the file begins with PNG magic bytes. It does not prove that the rest of the file is a valid image. A string near a URL does not prove that the URL was used. See [[File-Signatures]].

### Artifact creation and storage location

The bytes belong to files created by systems and applications. The editor creates no system artefacts. It may create temporary files on the examiner's machine. Those are not evidence.

### Supported and unsupported conclusions

Supported conclusions include exact byte values, offsets, and header patterns. Unsupported conclusions include file validity beyond the checked bytes, authorship, and timing. A truncated or damaged file can still have a valid signature.

### Reliability and limitations

- ASCII pane can misrepresent binary bytes.
- Large files can be slow in graphical editors.
- Templates can be wrong or outdated.
- A signature check is shallow; deeper validation needs a parser.
- Editing is irreversible unless a backup exists.
- Offsets may differ between tools if a header is skipped.

### Correlation

Use a hex editor to verify output from [[Strings-Utilities]], [[YARA]], [[ExifTool]], and [[File-Signature-Tools]]. Compare parsed fields with raw bytes when a disagreement appears. See [[File-Carving]] for signature-based recovery.

### Alternative explanations

A mismatch between a parser and raw bytes can result from a parser assumption, an unusual format variant, or damage. A suspicious header can result from a legitimate new format. State alternatives before concluding.

## 4. Practical implementation

### Preparing an authorised workspace

Copy the file into a working directory and hash it. Validation status: NOT_TESTED; commands checked against documented behaviour but not executed here.

```bash
mkdir -p /case/output/hex
cp ./unknown.bin /case/working/unknown.bin
sha256sum /case/working/unknown.bin > /case/output/hex/input-hash.txt
xxd -l 64 -g 1 /case/working/unknown.bin
```

`xxd -l 64` shows the first 64 bytes. `-g 1` groups bytes singly. Expected output is a hex dump with offsets and ASCII. Exact bytes depend on the file and are not invented here.

### Jumping to a reported offset

In the graphical editor, open the working copy, use the goto or offset field, enter the hexadecimal offset reported by [[Strings-Utilities]], and inspect the bytes. Record the offset and the visible string. Confirm that the bytes match the tool output.

### Comparing two files

Use the compare function on two working copies. This can show which bytes changed after a parser run or between two suspect files. Record the byte ranges and the hash of each file. Do not infer cause from a difference alone.

### Illustrative hex dump

```text
00000000: 89 50 4e 47 0d 0a 1a 0a 00 00 00 0d 49 48 44 52  .PNG........IHDR
```

This is the standard PNG signature and header start. It is illustrative format knowledge, not captured case output. A real file must be read from evidence.

### Common errors and troubleshooting

| Symptom | Likely cause | Response |
|---|---|---|
| File will not open | Size limit or permission | Use a command-line dump for large files |
| ASCII pane looks garbled | Binary data or encoding mismatch | Read the hex pane instead |
| Offset seems wrong | Tool skips header or displays decimal | Confirm offset base |
| Template fields look wrong | Outdated template | Check the format specification |
| File changed after save | Edit performed | Restore from evidence and record incident |

### Validation procedure

Record editor name and version, input hash, offsets inspected, and any output hash. Verify three reported offsets from another tool. Confirm that the source hash is unchanged after a read-only session.

## 5. Advanced techniques

### Laboratory file creation

Use a disposable copy to modify bytes and observe how a parser reacts. This teaches format structure without touching evidence. Create a manifest for the synthetic files so that changes are controlled.

### Signature verification workflow

Check the first bytes of every unknown file before choosing a parser. Combine with [[File-Signature-Tools]] for automated identification. Record both the observed bytes and the tool's identification. Agreement increases confidence.

### Memory image inspection

Large memory images are better handled with dedicated tooling. Use [[Volatility-3]] to locate an artefact and a hex viewer on an extracted range for byte-level confirmation. See [[Memory-Strings]].

### Cross-tool agreement

When [[YARA]] reports a match at an offset, confirm the bytes in the editor. When [[ExifTool]] reports a tag, inspect the metadata block if needed. Agreement across tools supports an observation. Disagreement requires explanation.

### Reporting

Describe observations precisely: "bytes at offset 0x1a40 matched the ASCII string shown by the strings utility". Avoid saying that the bytes prove an action. See [[Forensic-Reporting]].

## Related notes

- [[File-Signature-Tools]] —automated format identification.
- [[Strings-Utilities]] —source of offsets to verify.
- [[YARA]] —pattern matches to confirm.
- [[File-Carving]], [[Magic-Bytes]], [[Memory-Strings]].

### A byte-level verification protocol

A hex editor is a precision instrument. This section defines a protocol that makes its use repeatable and defensible.

Step one is preparation. Copy the target into a working directory and hash it. Confirm that the editor is in read-only mode where the option exists. Some editors write configuration or temporary files near the target; keep the working directory separate from evidence.

Step two is navigation by offset. Use offsets reported by other tools rather than scrolling. Record the source of each offset. A strings utility reports the position of a printable run; a YARA rule reports a match position; a parser may report a field location. Offsets from different tools may use different bases, so confirm whether they are decimal or hexadecimal.

Step three is context reading. Read at least one row before and after the target bytes. A byte pattern in a header has a different meaning from the same pattern in a payload. If a template is available, use it as a hint but verify field boundaries against a format specification.

| Verification target | Source of offset | Confirmation step |
|---|---|---|
| Printable string | [[Strings-Utilities]] | Check bytes at offset |
| Rule match | [[YARA]] | Compare exact byte sequence |
| File signature | [[File-Signature-Tools]] | Check first bytes of file |
| Database field | [[SQLite-Browser]] | Locate value in raw page |
| Metadata tag | [[ExifTool]] | Inspect metadata block |

Step four is documentation. Record the editor name and version, the target file hash, each offset, and the bytes observed. A short table is clearer than prose. State whether the source hash was unchanged after the session.

Step five is interpretation. Bytes at an offset support a statement about file content. They do not prove that an application used those bytes or that a person created them. See [[Magic-Bytes]] and [[File-Signatures]].

### Comparing two files

A comparison view is useful for showing exactly which bytes differ between two copies. Use it on working copies only. Record both hashes and the byte ranges of differences. A difference can result from a deliberate edit, a parser write, or a normal application update. Identify which process created each copy before attributing the change.

A common teaching exercise is to generate a file, copy it, modify one byte in the copy, and compare. This demonstrates that even a single-byte change alters the cryptographic hash. It also shows that a hex editor reveals where the change occurred while the hash only reveals that one happened.

### Working with large files

Graphical editors can struggle with large forensic images. Use a command-line dump for targeted ranges and record the exact range command. A hex view of a 64-byte range is often enough to verify a header or a string. Avoid loading an entire multi-gigabyte image into a graphical editor unless the tool is designed for it.

### Safety rules

Never save after editing an evidence copy. Keep a separate synthetic file for any byte-level experiment. Do not use an editor to repair evidence, even when a file appears damaged. Repair belongs in a documented recovery workflow on a copy, with its own hash and limitations. See [[File-Carving]].

### Common hex review mistakes

The first mistake is editing a working copy and then reporting it as unchanged. A hex editor makes editing easy. Keep a clean copy and hash before and after. The second mistake is trusting the ASCII pane for binary values. Many byte values are not printable and are represented by placeholders. The third mistake is using a template without checking the format specification. Templates are convenience layers maintained by other people.

| Mistake | Effect | Correction |
|---|---|---|
| Edit then report unchanged | Integrity failure | Hash and keep clean copy |
| ASCII pane trusted | Wrong byte values | Read hex pane |
| Template trusted blindly | Wrong field boundaries | Check specification |
| Decimal and hex confused | Wrong offset | Record offset base |
| Large image loaded fully | Tool instability | Use targeted ranges |

A fourth mistake is reporting a signature match as file validity. A header can be intact while the body is truncated. Use a format-specific parser after the byte check.

A hex review checklist:

1. Hash the working copy.
2. Confirm read-only mode where available.
3. Record the source of each offset.
4. Inspect context around the target bytes.
5. Record the exact byte sequence.
6. Verify with a second tool where possible.
7. Re-hash the file at the end.
8. Never save an edit to evidence.

Consider a file whose header says PNG but whose body ends after twenty bytes. The hex editor confirms the signature and the early end of data. The report says the file begins with a PNG signature and appears truncated. It does not say the file is a valid image. See [[File-Signature-Tools]].

### Final assessment rule

A hex editor gives direct access to bytes, and that directness is both its strength and its risk. Use it to confirm what another tool reported: a signature, a string, a rule match, or a field value. Record the offset, the byte sequence, the source of the offset, and the hash of the file before and after the session. Never edit evidence. Never save a change to a working copy and then describe it as unchanged. When those rules are followed, byte-level review is one of the strongest verification steps available. See [[File-Signatures]] and [[Magic-Bytes]].

### One more verification scenario

Consider a parser that reports a timestamp field at a stated offset. An analyst opens a working copy, jumps to the offset, and reads the raw bytes. The bytes match the reported value after accounting for byte order. The observation supports the statement that the value is stored at that location. It does not show when the system wrote the value or whether the application interpreted it correctly. The analyst records the offset, the bytes, the byte-order assumption, and the parser version. That record allows another examiner to repeat the check. See [[File-Timestamps]] and [[YARA]].

### Keeping the record complete

A byte-level observation is easy to forget in a long report because it feels small. Record it anyway. An offset, a byte sequence, and a source hash take only a few lines but give another examiner a precise point of comparison. Without them, the statement that a header was checked cannot be repeated.

The same applies to negative checks. If a template failed to decode a structure, record the failure and the editor version. A later version may succeed, and the difference is informative. If a file could not be opened because it was too large, record that too and note the command-line dump that was used instead. These details show the path the examination took. They also prevent a reader from assuming that more was verified than actually was. See [[Forensic-Reporting]].

## References

- [HxD Hex Editor](https://mh-nexus.de/en/hxd/) — Maël Hörz. Accessed 2026-11-27.
- [010 Editor](https://www.sweetscape.com/010editor/) — SweetScape Software. Accessed 2026-11-27.
- [Hex Fiend](https://hexfiend.com/) — Hex Fiend Project. Accessed 2026-11-27.
- [xxd Manual](https://man7.org/linux/man-pages/man1/xxd.1.html) — Linux man-pages project. Accessed 2026-11-27.
- [PNG Specification](https://www.w3.org/TR/PNG/) — W3C. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006, historical guidance. Accessed 2026-11-27.
