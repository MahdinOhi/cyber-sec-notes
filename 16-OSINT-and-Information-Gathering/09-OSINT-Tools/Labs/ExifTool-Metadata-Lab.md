---
title: "ExifTool Metadata Lab"
aliases:
  - ExifTool Practical
  - Image Metadata Extraction Lab
tags:
  - osint
  - tools
  - lab
  - exiftool
  - metadata
type: lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# ExifTool Metadata Lab

> [!info]+ Key idea
>
> In this lab you use ExifTool to read metadata from images you created or that were supplied for the exercise. You learn to record each tag as an observed fact, to treat GPS and timestamp values as leads rather than proof, and to write a careful authenticity assessment.

ExifTool reads embedded metadata. It does not verify that the metadata is true. This lab builds on [[ExifTool-Tool]] and connects to [[EXIF]], [[GPS-Metadata]], [[Timestamp-Analysis-Image]], and [[Image-Authenticity]].

> [!warning]+ Do not identify private people
>
> Use only images you created, synthetic images, or images supplied with permission for the exercise. Do not try to identify or locate a private individual from a photograph. Do not publish GPS coordinates of a person's home. If an image contains personal metadata, redact it before it leaves the lab.

## Objective

By the end of this lab you will be able to do five things. First, install ExifTool and confirm its version. Second, extract all metadata from a synthetic or owned image. Third, isolate GPS and timestamp tags. Fourth, export metadata to JSON and hash the source image and the export. Fifth, write a source record and an authenticity assessment that separates fact from claim.

The lab keeps the image set small so every tag can be reviewed.

## Difficulty

Beginner. You need basic command-line skills. No programming is required for the core exercise. An optional Python section reads the ExifTool JSON output.

Estimated time: 45 to 75 minutes.

## Prerequisites

Confirm the following.

1. ExifTool is installed from the official site at https://exiftool.org/. It is a Perl program and runs on Linux, macOS, and Windows.
2. You have at least one image you created or that is clearly authorised for the exercise. A phone photo you took yourself works well.
3. You have a second image with metadata removed, so you can compare the two. You can create one in the lab.
4. You work in a dedicated folder that is separate from personal photo libraries.
5. You have an evidence file ready to record the tool version, file name, and UTC observation time.

Do not use images of other people without permission.

## Required Tools

| Tool | Purpose | Notes |
|---|---|---|
| ExifTool | Read, write, and export metadata | https://exiftool.org/ |
| A terminal | Run commands | Bash or PowerShell |
| A text editor | Evidence notes | Any editor works |
| Python 3 standard library | Optional JSON parsing | `json`, `hashlib` |
| A synthetic or owned image | Practice target | Created by you or supplied with permission |

## Environment Setup

On Debian or Ubuntu, ExifTool is often available as a package.

```bash
sudo apt-get update
sudo apt-get install libimage-exiftool-perl
exiftool -ver
```

On macOS with Homebrew:

```bash
brew install exiftool
exiftool -ver
```

On Windows, download the distribution from the official site, extract it, and run `exiftool.exe -ver` from that folder. The exact command depends on where you placed the file. Record the version printed by `-ver`.

Create a lab folder and copy your authorised image into it.

```bash
mkdir -p ~/osint-lab/evidence/exiftool
cp ~/my-lab-photo.jpg ~/osint-lab/evidence/exiftool/source.jpg
```

Use a copy. Never edit the only copy of an original image during an exercise.

## Scope and Authorization

Write a scope statement with four parts.

1. Target: the image files named in your lab folder.
2. Activity: read metadata with ExifTool and create a derivative copy with metadata removed.
3. Forbidden activity: identifying people, mapping a private residence, searching for the image owner online, and publishing coordinates.
4. Stop condition: stop if the image turns out to show a private person or a sensitive location, and replace it with a synthetic image.

> [!important+] Owned material keeps the lab safe
>
> Because you created the image, every tag is known or explainable. That makes it a good place to learn what a tag means before you examine metadata in any other context. See [[Legal-and-Ethical-Boundaries]].

## Procedure

1. Write the research question: "Which metadata tags are present in my owned image, and what can each tag prove?"
2. Record UTC time, ExifTool version, file name, and file size.
3. Hash the original image and record the digest.
4. Run ExifTool with all tags in grouped format and save the text output.
5. Export the same metadata to JSON and hash that export.
6. Filter for GPS tags and for date and time tags.
7. Create a derivative copy with metadata removed and confirm the removal.
8. Create a source record for each retained tag. Classify a tag as an observed fact about file contents.
9. Write an authenticity assessment with confidence. Include at least one reason metadata can be absent or wrong.
10. Archive or delete files according to your retention rule.

Keep the original untouched. All work happens on copies.

## Commands and Code

### Read all metadata in grouped format

Objective: see every tag with its group name.

Dependencies: ExifTool installed and an authorised image.

```bash
exiftool -a -u -g1 ~/osint-lab/evidence/exiftool/source.jpg
```

Flag meanings: `-a` shows duplicate tags, `-u` shows unknown tags, and `-g1` groups tags by their first-level family such as EXIF or GPS. The output is a list of tag names and values. If a value looks like a date, record it exactly as shown. Do not normalise it until after you have saved the raw line.

### Export metadata to JSON

```bash
exiftool -j ~/osint-lab/evidence/exiftool/source.jpg > ~/osint-lab/evidence/exiftool/metadata.json
```

The `-j` flag writes JSON. Redirecting to a file keeps a stable copy. Record the UTC time of export.

### Filter GPS and date tags

```bash
exiftool -GPS* -DateTime* -CreateDate -ModifyDate ~/osint-lab/evidence/exiftool/source.jpg
```

This prints only the tags whose names match the patterns. On Windows PowerShell, quote the wildcard pattern so the shell does not expand it. If nothing prints, record that no matching tags were present. Absence is a result.

### Hash the image and the export

```bash
sha256sum ~/osint-lab/evidence/exiftool/source.jpg ~/osint-lab/evidence/exiftool/metadata.json
```

Record both digests. See [[Hashing-Collected-Files]].

### Create a metadata-free derivative

```bash
exiftool -all= -o ~/osint-lab/evidence/exiftool/clean.jpg ~/osint-lab/evidence/exiftool/source.jpg
```

The `-all=` option removes metadata. The `-o` option writes a new file and leaves the source untouched. Confirm the result.

```bash
exiftool ~/osint-lab/evidence/exiftool/clean.jpg
```

Expected result: few or no tags. Some formats keep a minimal set of structural fields. That is normal.

### Parse the JSON export with Python

Objective: list tag names and values from the export.

Dependencies: Python 3.9 or newer, standard library only, no network access.

```python
import json
from pathlib import Path

path = Path.home() / "osint-lab" / "evidence" / "exiftool" / "metadata.json"
data = json.loads(path.read_text(encoding="utf-8"))[0]

for key, value in sorted(data.items()):
    if key.startswith("GPS") or "Date" in key or key == "FileName":
        print(f"{key}: {value}")
```

Key functions: `json.loads` parses the export, and indexing `[0]` selects the first image record. The loop prints only GPS, date, and file name fields. Adjust the filter for your file. Input: your JSON export. Output: a short tag list. Common errors: an empty file if the redirect failed, and a JSON array with more than one image. Limit: this script does not validate any value and does not prove the photo was taken where GPS says.

## Expected Output

Produce five artefacts.

1. A scope statement and an evidence file with version, file name, size, and UTC time.
2. A grouped text output of all tags.
3. A JSON export with its digest.
4. A source record table for retained tags.
5. An authenticity assessment with confidence and a limitation statement.

The tag table should use this shape. Values are illustrative structure only.

| Field | Meaning |
|---|---|
| Record ID | Stable identifier such as SR-EX-001 |
| Tag name | Exact ExifTool tag name |
| Value | Exact value as printed |
| Group | EXIF, GPS, IPTC, XMP, or other |
| Observed UTC | When you read it |
| Evidence class | observed fact about file contents |
| Interpretation | what the tag could and could not prove |

A careful assessment might read: "The file contains a GPS tag and a creation date. Confidence low that the photo was taken at that place and time, because metadata can be edited, stripped, or inherited from another file." All output shown here is illustrative and NOT_TESTED in this environment. Real tags and digests must come from your own image.

## Interpretation

A tag printed by ExifTool is an observed fact about the file. It proves that the file contains that value. It does not prove that the value describes reality. This is the central lesson of the lab.

A GPS coordinate is a source claim made by the file. It becomes a corroborated finding only when an independent source agrees, such as a landmark visible in the image or a second file from the same camera with consistent data. See [[Geolocation-Verification]] and [[Corroboration-Reporting]].

A timestamp is a claim about when something happened. Clocks can be wrong, time zones can be missing, and software can rewrite dates during export. Compare the creation date with the modify date and record any mismatch. See [[Timestamp-Analysis-Image]].

An analytical assessment might say: "Two files from the same owned camera show consistent date and time fields. Confidence moderate for file-level consistency, low for real-world location." An alternative explanation is that a photo editor copied tags from a template.

An unverified assumption would be: "The photo was definitely taken at the GPS coordinate." Do not write that. See [[Image-Authenticity]] and [[Analytical-Assessments]].

## Limitations

Metadata can be absent, stripped, altered, or forged. Many messaging apps remove it on upload. Social platforms recompress images and discard tags. A camera clock may be set incorrectly. A file may carry tags copied from another file.

ExifTool reads what is in the file. It does not detect a sophisticated edit by itself. It does not prove authorship. It does not verify a location. See [[Image-Manipulation-Indicators]] for the wider problem.

The derivative copy shows removal, but it does not show that every viewer ignores remaining structural fields. The lab uses one image, so it cannot establish a pattern.

Privacy is a real limit. GPS tags can reveal a home or workplace. Do not share raw exports that contain them. See [[Metadata-Leakage-OSINT]].

One more limit is worth stating in the report. A single owned image cannot establish how common a tag is or how other cameras behave. It shows one example. If you want a pattern, collect several owned images with the same tool and record each one as a separate evidence record with its own digest. That is a different, larger exercise. State in the lab report that your conclusion applies to the one file you examined.

## Cleanup

1. Keep the original image unchanged and store it in its original location.
2. Archive or delete the lab copies, exports, and derivative file per your retention rule.
3. Remove any GPS-bearing export from shared folders or sync services.
4. Close the research profile if you used one.
5. Record the ExifTool version and any surprises in your notebook.

## Review Questions

1. What does a GPS tag prove, and what does it not prove?
2. Why is a tag an observed fact about a file but only a claim about the world?
3. What would count as independent corroboration for a creation date?
4. Why did you hash both the image and the export?
5. Name two ways metadata can be absent from an image.
6. What alternative explanation did you write in your assessment?
7. Why must you not identify a person from the practice image?

## References

- [ExifTool](https://exiftool.org/) — Phil Harvey. Accessed 2026-11-27.
- [ExifTool documentation](https://exiftool.org/exiftool_pod.html) — Phil Harvey. Accessed 2026-11-27.
- [ExifTool tag names documentation](https://exiftool.org/TagNames/) — Phil Harvey. Accessed 2026-11-27.
- [CIPA DC-008 / Exif standard information](https://www.cipa.jp/std/documents/e/DC-008-Translation-2019-E.pdf) — Camera & Imaging Products Association. Accessed 2026-11-27.
- [Python 3 documentation — json](https://docs.python.org/3/library/json.html) — Python Software Foundation. Accessed 2026-11-27.
- [Python 3 documentation — hashlib](https://docs.python.org/3/library/hashlib.html) — Python Software Foundation. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final) — NIST. Accessed 2026-11-27.
- [RFC 1035 — Domain names — implementation and specification](https://www.rfc-editor.org/rfc/rfc1035) — IETF. Accessed 2026-11-27.
