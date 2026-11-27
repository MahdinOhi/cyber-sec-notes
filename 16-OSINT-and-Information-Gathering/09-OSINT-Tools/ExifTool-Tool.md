---
title: ExifTool Tool Reference
aliases:
  - ExifTool Reference
tags:
  - osint
  - tools
  - metadata
  - images
type: tool
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# ExifTool Tool Reference

> [!info]+ Key idea
>
> ExifTool is a mature command-line tool and Perl library for reading, writing, and editing metadata in many file types. It is the main tool for image metadata OSINT. Metadata is a lead, and the tool can change files, so preserve originals before writing.

This note is the tool reference. `[[ExifTool-OSINT]]` explains metadata analysis concepts. The version observed on the official site at the time of writing is 13.64, dated 16 November 2026.

## Purpose and Use Cases

### What the tool does

ExifTool reads and writes metadata in a wide range of formats. The official site lists EXIF, GPS, IPTC, XMP, JFIF, maker notes, C2PA JUMBF structures, GeoTIFF, ICC profiles, Photoshop IRB, ID3, and many others. It supports output formats including tab-delimited text, HTML, XML, and JSON.

The tool also compares two files, shifts dates, geotags images from track logs, renames files from metadata, extracts thumbnails, and computes hashes of image data for some file types.

### Typical use cases

- Read camera, GPS, and date fields from a public image.
- Compare two copies of an image to find metadata differences.
- Export metadata as JSON for a report or a script.
- Check whether a platform stripped metadata from an owned image.
- Remove metadata from images before publishing.

> [!warning]+ Preserve originals
>
> ExifTool backs up the original file when it writes by appending `_original`. Keep that backup. A write operation can change file structure, and removal is not complete for every format. Never practise on personal photographs of other people.

### Maintenance status at a glance

The official site lists a current release dated 16 November 2026. The forum is disabled because of automated traffic, but the tool and documentation are current. This is an actively maintained tool. See `[[Tool-Maintenance-Status]]`.

## Features

### Reading

- Tag selection by name, group, or wildcard.
- Duplicate tag display with `-a`.
- Unknown tags with `-u`.
- Grouped output with `-g` and `-G`.
- Machine-readable output with `-j` for JSON and `-csv`.
- Tag names with `-s` instead of descriptions.
- Verbose and HTML dump views with `-v` and `-htmlDump`.

### Writing

Writing uses an equals sign after a tag name. A value can be set, added, removed, or copied from another file. `-tagsFromFile` copies tags between files. ExifTool warns that it is not guaranteed to remove all metadata from every format.

### Comparison and hashing

The `-diff` option compares metadata between two files. The tool can also generate MD5, SHA256, and SHA512 hashes of image data for many file types. These hashes identify bytes, not truth.

## Architecture and Working Method

### Perl library plus application

ExifTool is a platform-independent Perl library with a command-line application. The Windows package includes a Perl interpreter. On macOS and Unix, Perl is normally already present. The tool parses file structures directly rather than decoding pixels.

### Tag groups

Tags are organised into families. Family 0 is information type, such as EXIF, IPTC, XMP, GPS, or File. Family 1 is specific location, such as IFD0, ExifIFD, or IPTC. A tag name can be prefixed by a group name, for example `EXIF:DateTimeOriginal`.

Group priorities matter when writing. ExifTool prioritises EXIF, then IPTC, then XMP when a tag name is valid in more than one group. A group name can force a specific destination.

### Reading flow

```mermaid
flowchart TD
  A["Operator selects files and tags"] --> B["ExifTool parses file structures"]
  B --> C["Tool collects tags by group"]
  C --> D["Tool applies print conversion"]
  D --> E["Output as text, JSON, XML, or CSV"]
  E --> F["Operator records values and absence"]
```

Print conversion turns raw values into readable text. The `-n` option disables it. A suffix of `#` disables conversion for one tag. Absence in the output means the tag was not found in the file, not that the value is false.

## Installation and Dependencies

### Official downloads

The official site provides a full Perl distribution, a Windows executable package, and a macOS package. The current Windows archives include Perl. Rename `exiftool(-k).exe` to `exiftool.exe` for command-line use. If the executable is moved, move the `exiftool_files` folder with it.

The macOS package installs the application and libraries in `/usr/local/bin`. The full distribution can be run directly without installation by calling the tool with its directory path.

### Verify the installation

```bash
exiftool -ver
```

Expected output is a version number. Record it with any lab work.

### Dependencies

- Perl 5.004 or later for the pure Perl version.
- Bundled Perl in the Windows package.
- No additional libraries for basic reading.

### Common installation errors

- A Windows executable with the default `-k` name does not behave as a command.
- A moved executable without its support folder fails to start.
- A long Windows path may fail on older versions; current versions address this.
- A package manager may install an older version. Check with `-ver`.

## Basic Usage

Read all metadata from one file:

```bash
exiftool lab_photo.jpg
```

Expected output is a list of tag descriptions and values. If the file has no metadata, only File group tags may appear.

Select specific tags:

```bash
exiftool -Make -Model -DateTimeOriginal -GPS:all lab_photo.jpg
```

Expected output contains only the selected fields. A missing tag produces no line.

Produce JSON:

```bash
exiftool -j lab_photo.jpg
```

Expected output is a JSON array with one object per file. Use it for scripts and reports.

## Commands and Options

| Option | Purpose |
|---|---|
| `-a` | Show duplicate tags. |
| `-u` | Show unknown tags. |
| `-g1` | Group output by specific location. |
| `-s` | Print tag names instead of descriptions. |
| `-n` | Disable print conversion. |
| `-f` | Force requested tags to appear even if absent. |
| `-j` | Write JSON output. |
| `-csv` | Write CSV output. |
| `-diff` | Compare two files. |
| `-a -u -g1` | Common detailed read combination. |
| `-tagsFromFile SRC` | Copy tags from a source file. |
| `-all=` | Delete all metadata. Use with care. |
| `-ext EXT` | Process files with a given extension. |
| `-if EXPR` | Process files conditionally. |
| `-p FORMAT` | Print a custom format. |

Options are numerous. Run `exiftool` with no arguments for the complete application documentation. Do not guess an option name.

Examples:

```bash
exiftool -a -u -g1 -s photo.jpg
exiftool photo.jpg -diff other.jpg --system:all -e
exiftool -j -G1 photo.jpg
```

The first command shows detailed grouped output with tag names. The second compares two files while excluding file-system tags and composite tags. The third writes grouped JSON.

## Output Interpretation

### Tag names and descriptions

Tag descriptions can change with language settings. Tag names are stable. Use `-s` to see names when writing scripts. For example, the description "Date/Time Original" corresponds to the tag name `DateTimeOriginal`.

### Composite tags

Composite tags are calculated from other tags. They may appear even when the underlying field is absent. Use `-e` to ignore them during a comparison. A composite value is derived, not stored.

### Missing data

No GPS tags means the file has no GPS tags in the parsed structures. It does not mean the camera lacked a receiver. Platforms commonly strip metadata. See `[[Metadata-Removal]]`.

### Writing caution

When ExifTool writes, it preserves the original with an `_original` suffix. For JPEG, removing all APP segments except Adobe APP14 effectively removes metadata. For other formats, removal is less complete. PDF metadata cannot be fully removed by this method. RAW images should not have all metadata removed because rendering information may be lost.

## Recommended Workflow

1. Preserve the original file and compute a hash.
2. Read all metadata with `-a -u -g1`.
3. Select and record the fields relevant to the question.
4. Compare copies with `-diff` when more than one version exists.
5. Export JSON for a structured record.
6. Corroborate any date or location claim with another source.
7. Never write to an evidence file in place. Work on a copy.
8. Record the tool version and the exact commands used.

## Limitations

- Metadata can be absent, stripped, or forged.
- Different file formats store different tag sets.
- Maker notes are vendor-specific and may be partially decoded.
- ExifTool reads metadata; it does not verify pixel authenticity.
- Removal is not complete for every format.
- Some writes can break compatibility with other software.
- A hash of image data is not a hash of the whole file unless the tool docs say so for that format.

## Privacy, Legal and Ethical Notes

Image metadata can contain coordinates and device identifiers. Do not publish such fields about private individuals. Work on owned or public material. Store metadata exports with restricted access and delete them on schedule. When preparing your own images for publication, remove metadata deliberately and verify the result. [[GPS-Metadata]] and [[Privacy-Protection-OSINT]] explain the risks.

## Common Mistakes

- Writing to the only copy of a file.
- Treating a timestamp as proof of when a scene occurred.
- Ignoring the `_original` backup and comparing the wrong file.
- Using tag descriptions in scripts instead of tag names.
- Assuming `-all=` removes everything from every format.
- Reporting a composite tag as a stored value.

## Tool History and Scope

ExifTool was created by Phil Harvey and has been developed over many years. The official site lists a current release dated 16 November 2026. The tool is a Perl library plus a command-line application. The Windows package includes Perl, so Windows users do not need a separate interpreter.

The scope is metadata, not image content. ExifTool can read EXIF, GPS, IPTC, XMP, maker notes, and many other structures. It can also read C2PA-related JUMBF structures in supported formats. It does not decide whether a photograph is authentic. That judgment belongs in [[Image-Authenticity]]. The tool also writes metadata, which makes preservation of the original file essential.

## Worked Metadata Review

Objective: review metadata in a public image you own.

1. Copy the image into a lab folder and compute a hash.
2. Run `exiftool -a -u -g1 <file>` and save the full output.
3. Run a selected-tag command for the fields that matter to the question.
4. Run `exiftool -j <file>` for a structured record.
5. Write which groups are present and which are absent.
6. Corroborate any date or coordinate with an independent source.
7. Record the tool version and the exact commands.

Expected output is a saved text record, a JSON file, and a short assessment. No captured output is included here because it depends on a real file. A placeholder file name is not evidence.

## Option Deep Dive

| Option | Why it matters in OSINT |
|---|---|
| `-a` | Duplicate tags can reveal multiple write events. |
| `-u` | Unknown tags may be vendor-specific. |
| `-g1` | Group names prevent confusion between similar tag names. |
| `-s` | Stable tag names are safer in scripts. |
| `-n` | Raw values avoid print conversion surprises. |
| `-f` | Forces absent requested tags to appear, making gaps explicit. |
| `-diff` | Shows differences between two copies. |
| `-ext` | Limits processing to chosen extensions in a directory tree. |
| `-if` | Processes files conditionally. |

A useful combination for review is `-a -u -g1 -s`. It shows detail with stable names. A useful combination for machine output is `-j -G1`. It gives grouped JSON. Keep both in the lab notes. Common errors include quoting problems on Windows and using a tag description where a tag name is required. Use `-s` to see names.

## Writing and Removal Cautions

ExifTool backs up the original when it writes. Keep the backup. For JPEG, removing all APP segments except Adobe APP14 effectively removes metadata. Other formats are less complete. PDF metadata is not fully removed. RAW formats should not have all metadata removed because rendering information may be lost. Write these limits in any note about privacy protection. [[Metadata-Removal]] covers the broader topic.

## Self-Check Questions

1. Which version did you record?
2. Which groups appeared in your output?
3. Which fields were absent, and how did you write that?
4. Why did you use stable tag names in the script?
5. What did `-diff` show between copies?
6. Why did you preserve the original file?
7. What claim could the metadata not support?


## Additional Notes and Practice

The tool's output can be shaped for different readers. A grouped detailed view is good for an analyst who needs to see every field. A JSON export is good for a script. A custom format with `-p` is good for a report table. Choose one for evidence and one for presentation. Keep the raw detailed view even when a short table is published.

A file can contain duplicate tags in different locations. The default output suppresses duplicates. The `-a` option shows all of them. Duplicate date fields are common when several tools have written to a file. Write each location in the record rather than choosing one. A later analyst can then decide which field is relevant.

Maker notes are vendor-specific. They can contain camera settings that other tools cannot read. They can also be partially decoded by ExifTool when a vendor changes a format. An unknown tag is still information. Write the group and tag name as shown. Do not guess what an unknown field means.

Practice task: read a synthetic image with both ExifTool and Pillow. List which fields each tool reported. Write one paragraph about the difference. Then create a JPEG copy and repeat the comparison. [[Python-EXIF-Extraction]] explains the Python side. Do not write to an evidence file during the exercise.


## Closing Practice Notes

ExifTool reads structures that other tools often miss. It also writes them. That double role is why preservation comes first. Hash the original, work on a copy, and keep the backup that ExifTool creates. A later reader must be able to tell which bytes were examined. [[Evidence-Preservation-OSINT]] explains why.

Use stable tag names in scripts. Descriptions can change with language settings. The `-s` option shows names. Use `-g1` to see groups. A tag in the File group describes the container. A tag in the EXIF group describes the embedded record. Mixing the two produces incorrect claims. [[EXIF]] explains the tag structure.

Metadata is a lead. A date can be written by any tool. A coordinate can be stale. An absent field is common after platform processing. Corroborate with an independent source before writing a claim. [[Image-Authenticity]] gives the wider assessment. Re-check the tool version before a new project with `[[Tool-Maintenance-Status]]`.

| Need | Option |
|---|---|
| Detailed read | `-a -u -g1` |
| Stable names | `-s` |
| Structured export | `-j` |
| Compare copies | `-diff` |

Practice task: read a synthetic image twice with different options. Write one paragraph on what the second read added. Never write to the only copy of a file.


## Key Takeaways

1. ExifTool is the main tool for reading and editing image metadata.
2. Use `-a -u -g1` for a detailed read and `-j` for structured output.
3. Preserve originals because writing changes files.
4. Metadata is a lead; corroborate dates and locations.
5. Check the official site for the current version and options.

## References

- [ExifTool official site and documentation](https://exiftool.org/) — Phil Harvey. Accessed 2026-11-27.
- [ExifTool tag names](https://exiftool.org/TagNames/) — Phil Harvey. Accessed 2026-11-27.
- [ExifTool FAQ](https://exiftool.org/faq.html) — Phil Harvey. Accessed 2026-11-27.
- [Pillow documentation](https://pillow.readthedocs.io/) — Pillow contributors. Accessed 2026-11-27.
- [C2PA specifications](https://c2pa.org/specifications/) — Coalition for Content Provenance and Authenticity. Accessed 2026-11-27.
- [RFC 3912 — WHOIS Protocol Specification](https://www.rfc-editor.org/rfc/rfc3912) — IETF. Accessed 2026-11-27.
- [NIST Media Forensics resources](https://www.nist.gov/programs-projects/media-forensics) — NIST. Accessed 2026-11-27.
