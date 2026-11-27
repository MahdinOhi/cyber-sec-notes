---
title: EXIF Extraction Lab
aliases:
  - EXIF Lab
tags:
  - osint
  - image-osint
  - lab
  - exif
type: lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# EXIF Extraction Lab

> [!info]+ Key idea
>
> This lab extracts metadata from an image you create yourself. The goal is to see which fields exist, how tools display them, and why absence is common. No private material or third-party system is involved.

## Objective

By the end of this lab, the reader can:

1. create a small synthetic image with known metadata,
2. read that metadata with ExifTool and with Python,
3. record a hash of the original file,
4. distinguish file tags from camera tags, and
5. write a short source record that separates facts from assumptions.

The lab focuses on method, not on the values in any one image. The exact output depends on the image and the tool version. Do not copy expected values from this note into a report.

## Difficulty

Beginner. The reader needs basic command-line skills and the ability to install one package. No prior forensics experience is required.

## Prerequisites

- A computer with Python 3.11 or newer.
- A terminal application.
- An internet connection for installation only.
- Basic familiarity with files and folders.
- Permission to create files in a lab folder.
- Understanding of `[[EXIF]]` and `[[Image-Metadata-Overview]]` is helpful but not required.

## Required Tools

| Tool | Purpose | Source |
|---|---|---|
| ExifTool | Read and compare metadata in many file formats | https://exiftool.org/ |
| Python 3.11+ | Run a small local parsing script | https://www.python.org/ |
| Pillow | Read EXIF blocks from images in Python | https://pillow.readthedocs.io/ |
| Shell or PowerShell | Compute hashes and run tools | Operating system |

All tools are used locally on files the reader creates. No account is needed.

## Environment Setup

Create a folder for the lab, for example `osint-exif-lab`. Work only inside this folder.

Install Pillow with the package manager:

```bash
python -m pip install Pillow
```

On Windows PowerShell the same command works if Python is on the path:

```powershell
python -m pip install Pillow
```

Install ExifTool from the official site. The Windows download includes a bundled Perl interpreter. Rename `exiftool(-k).exe` to `exiftool.exe` and place it on the path. On macOS and Linux, follow the official installation instructions. Verify the installation:

```bash
exiftool -ver
```

Expected output is a version number. The current release at the time of writing is 13.64, dated 16 November 2026. A different version is acceptable; record the version used.

Create a synthetic image with Pillow so the lab does not depend on a camera or a downloaded picture:

```python
from PIL import Image, PngImagePlugin

info = PngImagePlugin.PngInfo()
info.add_text("Description", "Synthetic OSINT lab image")
info.add_text("Software", "Lab generator 1.0")

img = Image.new("RGB", (640, 480), color="navy")
img.save("lab_image.png", pnginfo=info)
print("wrote lab_image.png")
```

`PngInfo` stores text metadata in a PNG file. `Image.new` creates a solid-colour image. `save` writes the file with the text fields. Input is literal values in the script. Output is one PNG file. Limits: PNG text is not EXIF. The next step adds EXIF with ExifTool so both formats can be studied.

Add EXIF-style tags with ExifTool:

```bash
exiftool -EXIF:Artist='Lab Owner' -EXIF:Software='Lab Generator' -EXIF:DateTimeOriginal='2026:11:27 12:00:00' lab_image.png
```

The `=` sign writes a value. ExifTool backs up the original as `lab_image.png_original`. Keep that backup for the comparison step. Code validation for all commands in this lab is NOT_TESTED in this environment.

## Scope and Authorization

The only target is the synthetic image created in this lab. The reader owns every file. No website, account, or third-party system is contacted. No camera metadata from a personal photo is needed.

> [!warning]+ Boundary
>
> Do not use personal photographs, screenshots of private documents, or images of other people. Do not upload any lab file to a public service. Keep all analysis local.

## Procedure

1. Confirm that `lab_image.png` exists in the lab folder.
2. Compute a hash of the original file and save the value in a text record.
3. Display all metadata with ExifTool in grouped form.
4. Display selected tags only.
5. Copy the file to a second name named `lab_copy.png`.
6. Add a different date to the copy.
7. Compare the original and the copy with the ExifTool difference option.
8. Read the original with the Python Pillow script.
9. Write a short record with observed facts, source claims, and assumptions.
10. Close the lab by removing test files or keeping them in the folder for the next lab.

Work in this order. The hash in step two identifies the exact bytes examined later. If the file changes, the hash changes.

## Commands and Code

Hash the file with the shell:

```bash
sha256sum lab_image.png
```

On Windows PowerShell:

```powershell
Get-FileHash -Algorithm SHA256 -Path .\lab_image.png
```

Expected output is a hash value and a path. Save both in a text file named `source_record.txt`.

List all metadata:

```bash
exiftool -a -u -g1 lab_image.png
```

The `-a` option shows duplicate tags. The `-u` option shows unknown tags. The `-g1` option groups output by location, such as `File`, `PNG`, and `EXIF`. Expected output is a list of tag names and values. Some fields may be absent. That is normal.

Select only the fields of interest:

```bash
exiftool -FileName -FileSize -ImageSize -Artist -Software -DateTimeOriginal lab_image.png
```
Expected output is a short list. A missing tag produces no line.

Create the copy and change one value:

```bash
cp lab_image.png lab_copy.png
exiftool -EXIF:DateTimeOriginal='2026:11:28 09:30:00' lab_copy.png
```

On Windows PowerShell:

```powershell
Copy-Item .\lab_image.png .\lab_copy.png
exiftool -EXIF:DateTimeOriginal='2026:11:28 09:30:00' lab_copy.png
```

Compare the two files:

```bash
exiftool lab_image.png -diff lab_copy.png --system:all -e
```

The `-diff` option shows differences. `--system:all` removes file-system tags from the comparison. `-e` ignores composite tags. Expected output marks values from the first file with `<` and values from the second with `>`. The original backup can also be compared with the edited file.

Read the EXIF block in Python:

```python
from PIL import Image, ExifTags

with Image.open("lab_image.png") as img:
    exif = img.getexif()

print(f"tag count: {len(exif)}")
for tag_id, value in exif.items():
    name = ExifTags.TAGS.get(tag_id, str(tag_id))
    print(f"{name}: {value}")
```

`getexif` returns the EXIF block. `ExifTags.TAGS` maps numeric identifiers to readable names. Input is the local PNG. Output is a tag count and a list. Limits: Pillow reads a subset of what ExifTool reads. It does not read every maker note or XMP field.

Common errors: a missing Pillow installation raises an import error; a wrong path raises a file-not-found error; ExifTool may warn when writing to an unsupported format. If a write fails, use a JPEG copy instead of a PNG.

## Expected Output

The reader should see a small set of results:

- one hash value for the original file,
- a grouped metadata list containing the `Description` and `Software` PNG text fields,
- EXIF fields for Artist, Software, and DateTimeOriginal if the write succeeded,
- a diff view showing the changed DateTimeOriginal value,
- a Python output with a tag count and a list of EXIF tags.

The exact tag names and counts depend on the tool version and the file format. Do not assume that a tag will appear. An empty EXIF block after a failed write is a valid lab result. Mark it as an observation and continue.

No captured output is reproduced here. Inventing a hash or a tag list would be false evidence. The reader must generate the values locally.

## Interpretation

Answer these questions from the observed output.

1. Which tags came from the image generator, and which came from ExifTool?
2. Which fields describe the file, and which describe the claimed scene?
3. Did the diff command show only the changed date, or other differences too?
4. Why are PNG text fields not the same as EXIF fields?
5. What would a missing tag mean in a real investigation?

Write findings in three categories. An observed fact is "ExifTool printed a DateTimeOriginal tag with this value." A source claim is "The value describes when the image was made." An analytical assessment is "The value is reliable because I set it myself in this lab." In a real investigation, the third claim would need evidence. Here it is known because the reader controlled the creation step.

The lab shows why metadata is a lead. The date can be set by a tool in seconds. A timestamp alone cannot establish when a scene existed. [[Timestamp-Analysis-Image]] explains this in more detail. [[EXIF]] explains the tag structure.

### Reading the Tag Groups Carefully

ExifTool output is grouped. A File group tag such as FileName or FileSize describes the container on disk. An EXIF group tag such as DateTimeOriginal describes what a device or tool wrote into the image. These are different kinds of statement. A FileModifyDate can change when a file is copied, while DateTimeOriginal stays the same. A beginner often compares these two fields and assumes that one is false. In most cases the difference is normal file handling.

When reading grouped output, write the full tag name in the record. Include the group when two tags share a name. `File:ModifyDate` and `EXIF:ModifyDate` are not the same field. The `-g1` option makes this visible. The `-s` option shows stable tag names instead of descriptions that can change with language settings. Use names in scripts and descriptions in prose.

A missing tag is an observation. Write "no GPS group tags observed" rather than "the image has no location". The first statement is what the tool showed. The second is a conclusion about the world that the file alone cannot support. [[GPS-Metadata]] explains how coordinates are stored and why they may be absent.

### Why the Backup Matters

ExifTool preserves the original file by adding `_original` to the name when it writes. This is a safety feature. It means a lab can compare the state before and after a write. It also means a folder can contain two files with similar names. If the wrong file is hashed or compared, the record will be wrong.

Keep a simple inventory of file names in the lab notes. Write which file is the original, which is the edited copy, and which is the automatic backup. If a write is repeated, ExifTool may not overwrite an existing backup. Check the file list before the second write. This small habit prevents a common source of confusion in later labs.

### Extending the Exercise Safely

A useful extension is to create a JPEG copy and repeat the read. The PNG text fields will not appear in the same way. Compare the two outputs and write one paragraph about format differences. This is safe because every file is synthetic.

Another extension is to add a GPS field with a coordinate from a public map and then read it back with `-GPS:all`. Use a public landmark, never a private address. Write the coordinate source in the record. This shows how easy it is to place a coordinate in a file, and therefore why a coordinate alone cannot prove where a scene was captured. [[Geolocation-Verification]] covers the verification side.


## Limitations

- The image is synthetic, so it has no camera sensor, lens, or GPS receiver.
- PNG and JPEG store metadata differently; results will differ between formats.
- ExifTool and Pillow read different subsets of tags.
- A write operation may change the file structure even when only one value is intended.
- The backup file created by ExifTool must be tracked or it will confuse later comparisons.
- The hash identifies bytes, not truth. It proves only which file was examined.
- No reverse image search or external source was used. This lab covers file metadata only.

## Cleanup

1. Keep `lab_image.png` and its hash record for the next lab.
2. Delete `lab_copy.png` if it is no longer needed.
3. Keep or delete the `_original` backup. Note the choice in the record.
4. Remove `source_record.txt` only after copying the hash into the next lab record.
5. Do not upload any lab file to a public service.
6. Close the terminal. No cloud resource was created, so no account cleanup is needed.

## Review Questions

1. Why compute a hash before reading metadata?
2. What is the difference between a File group tag and an EXIF group tag?
3. Why can a date field be set to any value by a tool?
4. What does an empty EXIF block tell you, and what does it not tell you?
5. Why is ExifTool's backup behaviour useful in a lab?
6. Which tool read more tags in your run, and how do you know?
7. How would you record a missing tag in a source record?

## References

- [ExifTool documentation](https://exiftool.org/) — Phil Harvey. Accessed 2026-11-27.
- [Pillow documentation](https://pillow.readthedocs.io/) — Pillow contributors. Accessed 2026-11-27.
- [Python 3 documentation — hashlib](https://docs.python.org/3/library/hashlib.html) — Python Software Foundation. Accessed 2026-11-27.
- [EXIF specification overview — CIPA](https://www.cipa.jp/std/documents/e/DC-008-Translation-2025-E.pdf) — Camera & Imaging Products Association. Accessed 2026-11-27.
- [RFC 3912 — WHOIS Protocol Specification](https://www.rfc-editor.org/rfc/rfc3912) — IETF. Accessed 2026-11-27.
- [NIST Media Forensics resources](https://www.nist.gov/programs-projects/media-forensics) — NIST. Accessed 2026-11-27.
