---
title: ExifTool for OSINT
aliases:
  - ExifTool
  - Using ExifTool for Metadata
tags:
  - osint
  - images
  - tool
type: tool
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# ExifTool for OSINT

> [!info]+ Key idea
>
> ExifTool reads and writes metadata in many file formats. It is the first tool to reach for when examining an image. Its output is detailed, so the analyst must know which flags narrow the view and which flags change the file.

ExifTool is a free program written by Phil Harvey. It reads metadata from images, documents, audio, and video. It can also write and remove tags. For OSINT, its value is breadth and precision. It shows groups, duplicate tags, and raw values that simpler tools hide.

This note uses synthetic images and files you own. It does not examine private images belonging to others.

## Fundamentals

### What ExifTool does

ExifTool parses metadata blocks and prints tag names and values. It supports EXIF, IPTC, XMP, maker notes, and many other formats. It can output a short list, a full list with groups, JSON, or CSV. It can read a single file or a directory tree.

The tool does not verify the truth of a value. It reports what the file contains. A date is still a claim. A coordinate is still a lead. The analyst performs verification.

### Why it matters in OSINT

A researcher uses ExifTool for four tasks.

1. Survey. Find out which metadata groups a file contains.
2. Extract. Read specific fields such as a model, a date, or a coordinate.
3. Compare. Check whether two files share fields or conflict.
4. Clean. Remove fields from a copy before publication.

Each task needs different flags. A survey uses group and short flags. Extraction uses targeted tag names. Cleaning uses removal flags. Mixing them produces confusing output.

> [!warning]+ Writing changes files
>
> ExifTool can modify metadata. Work on copies. Use `-overwrite_original` only when you intend to replace the file. Keep an unchanged original for evidence.

```mermaid
flowchart TD
  A["Image file"] --> B["Survey with groups"]
  B --> C["Identify metadata blocks"]
  C --> D["Extract targeted tags"]
  D --> E["Compare or export"]
  E --> F["Verify with a second source"]
  A --> G["Work on a copy for cleaning"]
  G --> H["Strip selected fields"]
```

The diagram separates reading from writing. Reading supports analysis. Writing supports privacy. A file used as evidence should not be changed.

## Technical Internals

### Installation

ExifTool is available as a package on many systems.

```bash
sudo apt install libimage-exiftool-perl
```

The command installs the Perl package on Debian and Ubuntu. On macOS, Homebrew provides it.

```bash
brew install exiftool
```

On Windows, download the distribution from the official site and rename the executable to `exiftool.exe`. Add its directory to the path. Run `exiftool -ver` to confirm the version. Record the version in the notebook because tag support changes between releases.

### Output flags

Common flags include the following.

- No flags print a readable list of tags and values.
- `-a` allows duplicate tags to appear in the output.
- `-u` shows unknown tags as well as known ones.
- `-G1` prints the group name for each tag.
- `-s` keeps the output short by using tag names instead of descriptions.
- `-n` prints numeric values without description text.
- `-j` produces JSON.
- `-csv` produces comma-separated output.
- `-T` produces tab-separated output with a header.
- `-v` increases verbosity and shows structure.
- `-d` sets the date format for display.

A survey command combines several flags.

```bash
exiftool -a -u -G1 -s ./synthetic-lab.jpg
```

The command shows duplicates, unknown tags, groups, and short names. It is a syntax example and is labelled NOT_TESTED.

### Targeted extraction

A tag can be selected by name or group.

```bash
exiftool -EXIF:Make -EXIF:Model -EXIF:DateTimeOriginal -GPS:all ./synthetic-lab.jpg
```

The command prints the make, model, original date, and all GPS tags. The group prefix avoids ambiguity. The expected output may be empty for a generated image. The command is labelled NOT_TESTED.

JSON output supports further processing.

```bash
exiftool -j -GPS:all -EXIF:DateTimeOriginal ./synthetic-lab.jpg
```

The command produces a JSON array. A student can pipe it into a parser. The output is illustrative because no file was examined here.

### Writing and removing tags

```bash
exiftool -Artist="Lab Persona" -Copyright="Synthetic" ./synthetic-lab.jpg
```

The command writes two text fields. The values are fictional. A backup is recommended before writing.

```bash
exiftool -all= ./synthetic-lab-copy.jpg
```

The command removes all metadata from the copy. Use it on a file you own. The original stays unchanged.

### Batch and recursive use

```bash
exiftool -r -ext jpg -GPS:all ./lab-images
```

The command processes JPEG files in a directory tree. `-r` enables recursion. `-ext` limits the file extension. Use it on a synthetic dataset only. Add rate awareness if any external lookup is involved, though ExifTool itself works locally.

## Verification and Analysis

### Reading the output carefully

A line of ExifTool output contains a group, a tag, and a value. The group matters. A date in the EXIF group and a date in the XMP group can differ. A value with a plus sign may be a timezone offset. A tag name that appears twice means the file has duplicate fields.

Use `-a` when duplicates matter. Without it, ExifTool may show only the first value. A student who wants a complete picture should survey with `-a -G1` before extracting specific fields.

A value shown as a description may hide a raw number. Use `-n` to see the number. This is useful for orientation and rational values. Record both forms when the distinction matters.

### False positives and tool limits

ExifTool may show a maker note as raw bytes. That is not a missing field. It means the vendor format is not decoded. Another tool may decode more. State the tool and version.

A field may appear in a thumbnail rather than the main image. A verbose view with `-v` can reveal the structure. A student should not treat a thumbnail field as a main image field.

A tool can parse only what the file contains. A stripped image produces no tags. That result is an absence of metadata, not a statement about the scene. Say what was found and stop.

### Corroboration and confidence

Use ExifTool as one source. Corroborate important values with an independent source. A date can be checked against a public page. A model can be checked against a published equipment list. A coordinate can be checked against visible landmarks.

High confidence requires agreement. Medium confidence applies to a value from an unprocessed file with a known source. Low confidence applies to a value from a processed copy. Record the command used for each result.

## Practical Implementation

### Objective

Survey a synthetic image, extract selected tags, export JSON, and clean a copy. All files are created locally.

### Dependencies and installation

Install ExifTool from the official site or a package manager. Verify with the following command.

```bash
exiftool -ver
```

The command prints the installed version. The output is illustrative because no tool was run here. Record the version in the notebook.

### Survey command

```bash
exiftool -a -u -G1 -s ./synthetic-lab.jpg
```

The command lists all visible tags with groups. The expected result for a generated image is a short list or empty output. That is a valid observation.

### Targeted extraction command

```bash
exiftool -s -EXIF:DateTimeOriginal -EXIF:Make -EXIF:Model -GPS:all ./synthetic-lab.jpg
```

The command prints selected fields. The output may be empty. The command is labelled NOT_TESTED.

### Exporting JSON

```bash
exiftool -j -a -G1 -EXIF:all -GPS:all ./synthetic-lab.jpg > ./notes/metadata.json
```

The command writes JSON to a file. `-a` keeps duplicates. `-G1` adds group names. The redirect writes the output locally. The command is a syntax example and is labelled NOT_TESTED.

### Cleaning a copy

```bash
exiftool -all= -overwrite_original ./synthetic-lab-clean.jpg
```

The command removes all metadata from the clean copy and replaces that copy in place. The original is untouched. Use this only on a file you created for the lab. Verify the result with `exiftool ./synthetic-lab-clean.jpg`.

### Common errors

A command that returns no output may mean the file has no tags, or that the tag name is wrong. Check with the survey command first. A permission error means the file cannot be written. A corrupted file may produce a warning. Record the exact message.

## Advanced Conditions

### Automation limits

ExifTool is fast enough for moderate batches. A very large collection needs careful batching and storage planning. JSON output from thousands of files can be large. Process in chunks and record hashes. Do not scrape images from public platforms to build a dataset. Use synthetic or owned images.

A script that parses ExifTool output should use JSON rather than human-readable text. Text formatting can change. JSON keys are stable for a given version. Record the version with the dataset.

### Researcher privacy and OPSEC

Local analysis does not reveal your interest to a third party. Uploading an image to an online analyser does. Use ExifTool locally when the image is sensitive. Keep research files in a separate directory. Do not publish a notebook containing metadata from a private image.

### Defensive use

A photographer can use ExifTool to audit published copies. Check for GPS and serial fields. Confirm that the intended copyright notice remains. Verify the file after upload. A regular audit catches changes in platform behaviour.

### Legal and ethical limits

Do not use ExifTool to identify or locate a private person. Do not examine images from private accounts. Do not collect credentials or private documents. If a task involves an authorised dataset, stay within the written scope.

### Connecting to the rest of the domain

ExifTool relates to every metadata note in this section, especially [[EXIF]], [[GPS-Metadata]], [[Metadata-Removal]], and [[Python-EXIF-Extraction]]. It is also covered as a general tool in `09-OSINT-Tools/ExifTool-Tool.md`; that note belongs to another domain and is referenced here as path text.

### Finding tag names and groups

ExifTool has thousands of tag names. A student does not need to memorise them. The help options list them.

```bash
exiftool -list
exiftool -listw
```

The first command lists all tag names. The second lists writable tags. The output is long. Use a filter to narrow it. The commands are syntax examples and are labelled NOT_TESTED.

```bash
exiftool -list | Select-String "GPS"
```

The PowerShell pipeline filters the list for GPS tags. On Linux, use `grep GPS` instead. Filtering helps find the exact tag name before writing a command. A wrong tag name produces an error or no output.

A tag can be addressed with a group prefix. `EXIF:Make` refers to the EXIF group. `XMP-dc:Creator` refers to the Dublin Core namespace inside XMP. `GPS:GPSLatitude` refers to the GPS group. Using the group removes ambiguity when the same name appears in two blocks.

### Command comparison

| Goal | Command form | Why |
|---|---|---|
| Full survey | `exiftool -a -u -G1 -s FILE` | Shows duplicates and groups |
| Short list | `exiftool -s FILE` | Easier to read |
| Machine output | `exiftool -j FILE` | Feeds a parser |
| Selected tags | `exiftool -GROUP:Tag FILE` | Reduces noise |
| Raw numbers | `exiftool -n FILE` | Avoids descriptions |
| Directory tree | `exiftool -r -ext jpg DIR` | Batch reading |
| Remove all | `exiftool -all= FILE` | Cleans a copy |

The table is a quick reference. A student should record which form produced each finding. A survey result and a targeted result answer different questions.

### A worked examination session

A student creates a synthetic JPEG with a fictional model, a synthetic date, and a synthetic coordinate. They run the survey command. The output shows groups such as EXIF, GPS, and XMP. They extract the model and date with a targeted command. They export all GPS tags as JSON.

They then compare the JSON date with the GPS date stamp. The two agree on the date but differ on the timezone representation. They record that the EXIF date is local and the GPS date is UTC. They do not declare a conflict.

They verify with a second tool. A Python script using Pillow reports the model but not the GPS tags. They record that Pillow exposed fewer groups in their environment. That difference is a tool limitation, not a file problem. The final note names all three tools and their versions.

### Common mistakes and corrections

The first mistake is reading only the default output and missing duplicates. The second is writing to the original file. The third is assuming that an empty result means a corrupt file. The fourth is treating a description as a raw value. The fifth is using a tag name without a group when duplicates exist.

Correct the first with `-a`. Correct the second by copying first. Correct the third with a survey command. Correct the fourth with `-n`. Correct the fifth by adding the group prefix. A sixth mistake is forgetting the tool version. Record it with every batch. A seventh mistake is using a command that writes tags when the goal was only to read them. Check the command for a dash before the tag name. A missing dash can turn a query into a write.

### Working with JSON safely

JSON output is useful but needs care. A file with duplicate tags can produce arrays where a student expects a single value. A value may be a number, a string, or an object with nested fields. A parser should handle all three. Print the type when debugging.

A large batch can produce a JSON file that is difficult to open. Process in chunks. Store one file per image or write a JSON Lines file with one record per line. Record the tool version and the command in a sidecar note. A reader can then reproduce the dataset.

A hash of the output file helps detect later changes. Store it with the dataset. If a report cites a value from the JSON, the hash identifies the exact export used.

### Comparing ExifTool with Python libraries

ExifTool covers more formats and more tags than a basic Python library. It also has a mature writer. Python libraries integrate into a larger workflow and can be customised. A common pattern is to use ExifTool for a first survey and Python for repeatable processing.

When the two disagree, check the group and the tag name. A Python library may read a different group first. A tool may decode a maker note differently. Record both outputs rather than choosing one. A difference is a clue about the file's structure.

A student should not assume that one tool is always right. ExifTool may show a value that a library omits. A library may expose a raw value that ExifTool formats. The goal is a complete picture with named sources.

### Verification habits for a tool-based finding

A tool finding has three parts. The first is the command. The second is the output. The third is the interpretation. A notebook should keep all three. A command without output cannot be checked. Output without a command cannot be repeated. Interpretation without both is an opinion.

A useful review step is to rerun the command on the same file after a short interval. The output should be identical for a local file. A difference means the file changed or the tool version changed. Investigate before writing a conclusion.

A second review step is to ask what the command did not show. A default survey with no `-a` may hide duplicates. A targeted query may miss XMP. A JSON export may omit maker notes. Write one sentence about coverage in every finding. That sentence prevents a tool result from being read as a complete description of the file. A final practical point is documentation. Keep a short sheet with the commands used most often and the reason for each flag. A new learner can then repeat the survey without guessing. The sheet also exposes habits that should change, such as a command that writes when the goal was only to read. Review it after each lab. A final note on scope: ExifTool is a metadata tool, not an image authenticity tool. A clean bill of metadata health says nothing about whether the scene is real. A rich set of camera fields says nothing about who pressed the shutter. Keep those boundaries in every finding. Describe the tags, name the command, and stop. When a conclusion needs another source, go and find that source. That discipline turns tool output into defensible analysis and keeps the investigator inside the ethical boundaries of this domain. A final working habit is to save the exact command beside each exported result. A JSON file named for a file but with no command record is hard to interpret later. Add a small text note with the tool version, the flags, and the file hash. A reviewer can then repeat the export exactly. This takes a few seconds and saves a great deal of time when a result is questioned. It also makes a later comparison between two exports meaningful, because the commands and versions are known. Without that note, a difference between two files may be a tool change rather than a file change. Record the context as carefully as the output. That is the habit that separates a reproducible observation from a one-off result. When a finding is challenged, the note with the command and version is the first thing to produce. Keep it beside the file hash and the capture time.

## References

- [ExifTool documentation](https://exiftool.org/)

## References

- [ExifTool documentation](https://exiftool.org/) — Phil Harvey. 2026. Accessed 2026-11-27.
- [ExifTool Tag Names](https://exiftool.org/TagNames/) — Phil Harvey. 2026. Accessed 2026-11-27.
- [ExifTool FAQ](https://exiftool.org/faq.html) — Phil Harvey. 2026. Accessed 2026-11-27.
- [CIPA standards page](https://www.cipa.jp/std/documents/e.html) — Camera & Imaging Products Association. 2026. Accessed 2026-11-27.
- [IPTC Photo Metadata Standard](https://www.iptc.org/std/photometadata/specification/IPTC-PhotoMetadata) — IPTC. 2026. Accessed 2026-11-27.
- [Python json documentation](https://docs.python.org/3/library/json.html) — Python Software Foundation. 2026. Accessed 2026-11-27.
