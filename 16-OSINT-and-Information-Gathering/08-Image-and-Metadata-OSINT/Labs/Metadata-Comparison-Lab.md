---
title: Metadata Comparison Lab
aliases:
  - Image Metadata Comparison Lab
tags:
  - osint
  - image-osint
  - lab
  - metadata
type: lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Metadata Comparison Lab

> [!info]+ Key idea
>
> This lab compares metadata in three versions of one synthetic image. The aim is to see which fields survive copying, editing, and recompression. Differences are recorded as observations, not as evidence of wrongdoing.

## Objective

By the end of this lab, the reader can:

1. produce three variants of an owned image,
2. compare their metadata with ExifTool,
3. compute and compare hashes,
4. explain which changes are expected, and
5. write a short table that distinguishes observed differences from interpretations.

The lab builds on `[[EXIF-Extraction-Lab]]`. It uses only files the reader creates.

## Difficulty

Beginner to intermediate. The reader should be able to run commands from the previous lab and edit a short Python script.

## Prerequisites

- Completion of `[[EXIF-Extraction-Lab]]` or equivalent setup.
- ExifTool installed and verified.
- Python 3.11 or newer with Pillow installed.
- A lab folder containing `lab_image.png`.
- Basic understanding of the terms EXIF, IPTC, and XMP from `[[Image-Metadata-Overview]]`.

## Required Tools

| Tool | Purpose |
|---|---|
| ExifTool | List and compare metadata across files |
| Python with Pillow | Create a resized and recompressed variant |
| Shell or PowerShell | Hash files and copy files |
| Text editor | Record observations |

All work is local. No account or network service is required after installation.

## Environment Setup

Create three files in the lab folder. The first is the original from the previous lab. Create the second with a simple copy. Create the third by resizing and saving with Pillow.

```python
from PIL import Image

with Image.open("lab_image.png") as img:
    smaller = img.resize((320, 240))
    smaller.save("lab_resized.jpg", quality=80)

print("wrote lab_resized.jpg")
```

`resize` changes the pixel dimensions. `save` with a `.jpg` extension writes a JPEG file. The `quality` parameter controls JPEG compression. Input is the local PNG. Output is a new JPEG. Limits: conversion can drop metadata that the target format cannot store.

Create the copy with the shell:

```bash
cp lab_image.png lab_copy.png
```

On Windows PowerShell:

```powershell
Copy-Item .\lab_image.png .\lab_copy.png
```

Confirm that three files exist. Do not modify the original after this point.

## Scope and Authorization

The three files are owned by the reader. No external target is involved. The comparison is a file-format exercise. It does not test a website, a service, or a third party.

> [!warning]+ Boundary
>
> Use only synthetic or owned images. Do not compare personal photographs of other people. Do not upload any variant to a public service.

## Procedure

1. Compute a hash for each of the three files.
2. List all metadata for each file with ExifTool.
3. Compare the original with the copy.
4. Compare the original with the resized JPEG.
5. Select the date, software, and description fields and note which files contain them.
6. Write a table with one row per field and one column per file.
7. For each difference, write one expected explanation.
8. Write one sentence about what a difference would mean in a real investigation.
9. Keep the original unchanged for later labs.

The order matters. Hash first, then read. If a tool writes to a file, the hash will change and the record must be updated.

## Commands and Code

Hash all three files:

```bash
sha256sum lab_image.png lab_copy.png lab_resized.jpg
```

On Windows PowerShell:

```powershell
Get-FileHash -Algorithm SHA256 -Path .\lab_image.png, .\lab_copy.png, .\lab_resized.jpg
```

Expected output is one hash per file. The copy should match the original if no write occurred. The resized JPEG should have a different hash because its bytes differ.

List metadata for each file:

```bash
exiftool -a -u -g1 lab_image.png lab_copy.png lab_resized.jpg
```

Expected output groups results by file name. The copy should show the same tags as the original. The JPEG may show fewer tags. Missing tags produce no lines.

Compare the original with the copy:

```bash
exiftool lab_image.png -diff lab_copy.png --system:all -e
```

Compare the original with the JPEG:

```bash
exiftool lab_image.png -diff lab_resized.jpg --system:all -e
```

The diff output uses `<` for the first file and `>` for the second. Common errors: a path with spaces needs quotes; an unsupported format produces a warning. Limits: ExifTool compares metadata fields, not visual content.

A Python check of file sizes and dimensions:

```python
from PIL import Image
import os

for path in ("lab_image.png", "lab_copy.png", "lab_resized.jpg"):
    with Image.open(path) as img:
        size = img.size
    print(f"{path}: {size[0]}x{size[1]}, {os.path.getsize(path)} bytes")
```

`Image.open` reads the file header. `os.path.getsize` returns bytes on disk. Input is three local paths. Output is a short line per file. Limits: the script does not read metadata. Code validation is NOT_TESTED in this environment.

## Expected Output

The reader should observe:

- two identical hashes for the original and the copy,
- one different hash for the resized JPEG,
- identical metadata lists for the original and the copy,
- a reduced or different metadata list for the JPEG,
- a diff view that highlights the fields that changed or disappeared,
- dimensions of 640 by 480 for the first two files and 320 by 240 for the JPEG.

Exact values depend on the tool versions and the earlier lab. An empty diff between the original and the copy is expected. A non-empty diff there would mean a write occurred and should be explained. No captured output is printed here because it must be produced locally.

## Interpretation

Use a table like this one, filled from the observed output:

| Field | Original | Copy | Resized JPEG | Explanation |
|---|---|---|---|---|
| Description | present | present | absent or present | Format conversion may drop text fields |
| DateTimeOriginal | present | present | absent or present | Conversion may not carry EXIF into JPEG |
| FileSize | value | same or different | different | Resizing changes bytes |

Write three categories of statement.

1. Observed fact: "The resized JPEG has no Artist tag."
2. Source claim: "A field describes when the image was made." This is a claim about meaning, not a measurement.
3. Analytical assessment: "The tag disappeared during conversion." This is a judgment based on the comparison.

For every difference, list at least one expected explanation. Conversion, recompression, and tool settings are ordinary explanations. A difference between owned files in a lab is not suspicious. In a real investigation, the same difference would need a source chain before any stronger claim. [[Metadata-Removal]] explains how platforms remove data. [[Image-Authenticity]] explains why absence is not proof.

### Why Conversion Drops Fields

When Pillow saves a resized JPEG, it writes a new file structure. It does not copy every field from the source PNG. Some formats cannot hold certain tag groups. Some fields require explicit copying. This is why a field can disappear without any deliberate removal. The same thing happens when a messaging application recompresses an image before sending it.

Write the format name next to each result in the comparison table. "Field absent in JPEG produced by Pillow" is a precise observation. "Field deleted" is not precise, because the tool did not necessarily delete a field that existed in the new file. Precision matters when the same pattern appears in real material. [[Metadata-Removal]] explains platform behaviour in more depth.

### Building a Complete Comparison Table

A useful table has one row per field and one column per file. Include a row for the hash and a row for the dimensions. Include a row for each tag that mattered to the question. Add a final column for the ordinary explanation. A table without the explanation column invites interpretation without evidence.

When a field is present with different values, copy both values exactly. Do not round dates or rewrite text. A date that differs by one second can matter. A software value can identify the tool that wrote the file. Record the tool version used in the lab so a reviewer can tell whether the field came from the lab or an earlier step.

### Extending the Exercise Safely

Create a third variant by taking a screenshot of the image and saving the screenshot as a PNG. Compare its metadata with the original. The screenshot will have different file tags and may lose all embedded EXIF fields. This shows why a screenshot is a weak source for metadata claims.

Another extension is to copy tags from the original to the resized JPEG with ExifTool's `-tagsFromFile` option, then compare again. Work on a copy and keep the backup. Record the command exactly. This demonstrates that fields can be added after the fact, which is a reason to corroborate metadata with an independent source. [[Image-Authenticity]] explains the wider assessment.


### A Final Comparison Prompt

Before finishing, write one paragraph that answers a single question: which observed difference was most likely to be misunderstood by a beginner? Choose a difference such as a missing field or a changed date. Explain the observation, the ordinary explanation, and the claim that the difference cannot support. This paragraph turns a mechanical comparison into an analytical exercise. It also gives the reader a short piece of writing that can be reviewed by a classmate.


### Closing Reflection

Write two final sentences. The first names the metadata difference that surprised you most. The second names the ordinary explanation you found. A short reflection makes the format exercise into a learning record. Keep it inside this section so the fourteen section order stays unchanged.


### One More Check

Before closing the notebook, confirm that the file hash in the record matches the file you analysed. A later comparison is only meaningful when the bytes are known. If a write changed the file, record the new hash and note the change.


### Final Record Check

Check that the source record contains three hashes, three file names, one tool version, and one command per result. A record with only the diff output is incomplete because a reviewer cannot tell which files were compared. Add the query time to the record as well. These small fields turn an exercise into a repeatable observation that another student can verify on the same files.


## Limitations

- Only three variants are tested; other formats behave differently.
- Pillow may write a different set of tags than a camera or a phone.
- A JPEG produced by Pillow does not represent every JPEG encoder.
- ExifTool may show composite tags that are calculated rather than stored.
- Hashes identify bytes, not meaning.
- The lab does not test a social media upload. Uploading owned images to a platform is not necessary for this exercise.
- No external source or archive was consulted.

## Cleanup

1. Keep the original file and its hash record.
2. Delete `lab_copy.png` if the next lab does not need it.
3. Keep `lab_resized.jpg` for a visual comparison exercise only if useful.
4. Delete any `_original` backup files created by ExifTool after recording their presence.
5. Do not upload any variant to a public service.
6. Close the terminal. No accounts or cloud resources were created.

## Review Questions

1. Why did the copy have the same hash as the original?
2. Why did the resized JPEG have a different hash?
3. Which fields survived conversion in your run?
4. What is an ordinary explanation for a missing tag?
5. Why is a diff view more useful than two separate lists?
6. How would you record a field that appears in one file but not another?
7. What claim cannot be supported by a metadata difference alone?

## References

- [ExifTool documentation](https://exiftool.org/) — Phil Harvey. Accessed 2026-11-27.
- [Pillow documentation](https://pillow.readthedocs.io/) — Pillow contributors. Accessed 2026-11-27.
- [Python 3 documentation — os.path](https://docs.python.org/3/library/os.path.html) — Python Software Foundation. Accessed 2026-11-27.
- [EXIF specification overview — CIPA](https://www.cipa.jp/std/documents/e/DC-008-Translation-2025-E.pdf) — Camera & Imaging Products Association. Accessed 2026-11-27.
- [C2PA specifications](https://c2pa.org/specifications/) — Coalition for Content Provenance and Authenticity. Accessed 2026-11-27.
- [NIST Media Forensics resources](https://www.nist.gov/programs-projects/media-forensics) — NIST. Accessed 2026-11-27.
