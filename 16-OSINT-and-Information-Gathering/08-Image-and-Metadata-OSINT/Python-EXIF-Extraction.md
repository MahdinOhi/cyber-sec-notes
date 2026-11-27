---
title: Python EXIF Extraction
aliases:
  - EXIF Extraction with Python
  - Reading Image Metadata in Python
tags:
  - osint
  - images
  - python
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Python EXIF Extraction

> [!info]+ Key idea
>
> Python can extract EXIF with trusted libraries. Pillow is enough for basic tags. piexif and exifread help with nested directories and raw values. The code reads files you own and never proves that a metadata claim is true.

Python is useful when you need to process many images or build a repeatable workflow. Three libraries are common. Pillow is a general image library with basic EXIF access. piexif focuses on reading and writing EXIF. exifread reads EXIF without loading the image pixels.

This note uses synthetic images created locally. It does not collect private images or identify people.

## Fundamentals

### Choosing a library

Use Pillow when you need image format and size along with basic tags. Use piexif when you need nested directories and precise control over EXIF writing. Use exifread when you want a simple EXIF-only reader with tag identifiers.

A student does not need all three. Start with Pillow. Add another library when a task needs a field that Pillow does not expose. Record the library and version in the notebook. Library behaviour changes between releases.

> [!note]+ Parsing is not verification
>
> A library extracts what the file contains. It does not check whether a date or coordinate is correct.

```mermaid
flowchart TD
  A["Image file you own"] --> B["Pillow basic tags"]
  A --> C["piexif nested EXIF"]
  A --> D["exifread tag identifiers"]
  B --> E["Normalised record"]
  C --> E
  D --> E
  E --> F["Verification with external source"]
```

The diagram shows three parsing paths. They feed one record. Verification remains a separate step.

## Technical Internals

### Installation

Install libraries in a virtual environment.

```bash
python3 -m pip install Pillow piexif exifread
```

The command installs three packages. Use a virtual environment so the lab does not change the system Python. A minimal lab needs only Pillow.

On Windows, the same command works in an activated virtual environment. Use `py -m pip` if `python3` is not available.

### Pillow basics

Pillow opens an image with `Image.open`. The `getexif` method returns an EXIF object. The `ExifTags.TAGS` dictionary maps numeric tag identifiers to names. Nested directories such as the Exif IFD and GPS IFD need `get_ifd`.

```python
from PIL import Image, ExifTags

img = Image.open("./synthetic-lab.jpg")
exif = img.getexif()
for tag_id, value in exif.items():
    print(ExifTags.TAGS.get(tag_id, tag_id), value)
```

The code prints basic tags. The output is illustrative because no image was created here. The code is labelled NOT_TESTED. A generated image may produce no output.

### Nested IFDs with Pillow

```python
from PIL import Image, ExifTags

img = Image.open("./synthetic-lab.jpg")
exif = img.getexif()
for ifd_name in ("Exif", "GPSInfo"):
    key = getattr(ExifTags.IFD, ifd_name, None)
    if key is None:
        continue
    try:
        sub = exif.get_ifd(key)
    except (AttributeError, KeyError):
        continue
    for tag_id, value in sub.items():
        print(ifd_name, tag_id, value)
```

The code requests each nested directory. Older Pillow versions may not define all IFD keys. The `except` block handles that. The output is illustrative and labelled NOT_TESTED.

A key advantage of printing the numeric tag is that it survives library version changes. A name may be renamed. A number stays stable.

### piexif for precise EXIF access

```python
import piexif

exif_dict = piexif.load("./synthetic-lab.jpg")
gps = exif_dict.get("GPS", {})
for tag_id, value in gps.items():
    print(tag_id, value)
```

The code loads EXIF into a dictionary with sections such as `0th`, `Exif`, and `GPS`. It prints raw GPS values. The values are rationals stored as tuples. The output is illustrative and labelled NOT_TESTED.

piexif can also write EXIF. Writing changes the file. Work on a copy and record the original hash.

### exifread for tag identifiers

```python
import exifread

with open("./synthetic-lab.jpg", "rb") as handle:
    tags = exifread.process_file(handle)
for name, value in tags.items():
    print(name, value)
```

The code reads EXIF tags without decoding the full image. Tag names include the group, such as `EXIF DateTimeOriginal`. The output is illustrative and labelled NOT_TESTED.

### Converting a rational coordinate

```python
def rational_to_float(value):
    numerator, denominator = value
    return numerator / denominator

def dms_to_decimal(dms, ref):
    degrees, minutes, seconds = (rational_to_float(v) for v in dms)
    result = degrees + minutes / 60.0 + seconds / 3600.0
    return -result if ref in ("S", "W") else result

lat_ref = b"N"
lat_dms = ((40, 1), (42, 1), (51, 1))
print(f"{dms_to_decimal(lat_dms, lat_ref.decode()):.6f}")
```

The code converts a rational triple to decimal degrees. A reference of south or west makes the result negative. The values are synthetic. The output is illustrative and the code is labelled NOT_TESTED.

## Verification and Analysis

### What extracted values mean

An extracted value is a string or number from a file. It is an observation about the file. A date does not prove a capture event. A coordinate does not prove a position. A model does not prove ownership. Keep the claim at that level.

A normalized record should contain the raw value, the tag name, the group, and the library used. A converted value belongs in a separate field. That structure keeps derivation visible.

### Missing fields and library differences

A field may be missing because the file has no such tag. It may also be missing because the library does not expose it. A tool comparison helps. Read the file with two libraries. If one reports a field and the other does not, record the difference. Do not conclude that the field is absent from the file.

Pillow may expose XMP as raw bytes rather than named fields. piexif focuses on EXIF and may ignore XMP. exifread focuses on EXIF. Choose the tool for the question.

### Errors and limits

A file that is not an image raises an error in Pillow. A file with truncated metadata may produce partial tags. A decoder warning should be recorded, not ignored. A library may return bytes for one tag and text for another. Normalize carefully.

A parser does not validate a value. A date string may be malformed. A coordinate may have an invalid reference. A serial number may be a placeholder. Write a small validation step for any field used in a report.

### Confidence and ethics

High confidence applies to a literal value from a file you examined. Medium confidence applies to a derived value such as a decimal coordinate. Low confidence applies to any claim about a person. Never use extracted metadata to identify or locate a private person.

## Practical Implementation

### Objective

Build a small script that reads tags from an image you created and writes a structured record. No network access is required.

### Dependencies and installation

Install Pillow in a virtual environment.

```bash
python3 -m pip install Pillow
```

The command installs the library. Verify with a short import check.

```python
import PIL
print(PIL.__version__)
```

The code prints the installed version. The output is illustrative because the environment was not inspected here.

### A complete extraction script

```python
from PIL import Image, ExifTags
from pathlib import Path

def extract(path):
    """Return basic tags from an image you own."""
    result = {"file": Path(path).name}
    with Image.open(path) as img:
        result["format"] = img.format
        result["size"] = img.size
        exif = img.getexif()
        for tag_id, value in exif.items():
            name = ExifTags.TAGS.get(tag_id, str(tag_id))
            result[name] = value
    return result

record = extract("./synthetic-lab.jpg")
for key, value in record.items():
    print(key, value)
```

The code opens a local file, records format and size, and adds basic EXIF tags. It uses a context manager so the file closes. The output is illustrative because the file is not provided. The code is labelled NOT_TESTED.

### Expected output and errors

A generated PNG usually has no EXIF tags. The output then contains only file, format, and size. That is a valid result. A JPEG created by a camera may contain a long list.

Common errors include a missing file, a permission problem, and an unsupported format. Catch `FileNotFoundError` and `OSError` in production code. Record the exact error text.

### Observation table

| Field | Value | Type | Status |
|---|---|---|---|
| Format | PNG | Observed | From Pillow |
| Size | fixed by creator | Observed | From Pillow |
| EXIF tags | none expected | Observed | From getexif |
| Capture time | unknown | Derived absent | No field |

The table shows the difference between an observed field and an absent one.

## Advanced Considerations

### Automation limits

A script can process many files. It should store the library version, the raw values, and the file hash. JSON is a good output format. Process in batches and verify a sample by hand. Do not scrape images of private people to build a dataset.

### Researcher privacy and OPSEC

Parsing is local and does not reveal your interest to a third party. Uploading a file to a web service does. Use local libraries for sensitive work. Keep the lab directory separate from personal photos.

### Defensive use

A user can build a personal audit script. Check published copies for GPS and serial fields. Confirm that retained fields match the intended policy. Keep the original in a private archive. Run the audit again after any change to the publishing workflow.

### Legal and ethical limits

Do not use Python extraction to find a person's home. Do not publish coordinates from private images. Do not collect images from private accounts. Follow the boundaries in `01-OSINT-Fundamentals/Legal-and-Ethical-Boundaries.md`.

### Connecting to the rest of the domain

Python extraction relates to [[EXIF]], [[GPS-Metadata]], [[Camera-Information]], and [[Timestamp-Analysis-Image]]. [[ExifTool-OSINT]] covers the command-line alternative. [[Metadata-Removal]] covers cleaning copies.

### Library comparison

| Library | Strengths | Limits | Best use |
|---|---|---|---|
| Pillow | Format, size, basic tags | Nested access varies by version | General first pass |
| piexif | Full EXIF dictionary and writing | EXIF focus | Precise EXIF work |
| exifread | Tag identifiers and no pixel decode | Less format context | Quick EXIF survey |

The table helps choose one library. A student does not need all three. Start with Pillow. Move to piexif when nested tags matter. Use exifread when a simple tag list is enough.

A library's output is shaped by its design. Pillow may return bytes for a field. piexif returns tuples for rationals. exifread returns objects with a printable form. A normalisation layer is useful when comparing results from several libraries.

### Writing a structured JSON record

```python
import json
from pathlib import Path
from PIL import Image, ExifTags

def build_record(path):
    record = {"file": Path(path).name, "tags": {}}
    with Image.open(path) as img:
        record["format"] = img.format
        for tag_id, value in img.getexif().items():
            name = ExifTags.TAGS.get(tag_id, str(tag_id))
            record["tags"][name] = str(value)
    return record

record = build_record("./synthetic-lab.jpg")
Path("./notes/exif.json").write_text(
    json.dumps(record, indent=2), encoding="utf-8"
)
```

The code writes a JSON record for one file. It converts values to strings for portability. The output is illustrative because the file is not provided. The code is labelled NOT_TESTED.

A batch version loops over a directory. Store the file hash beside the tags. Record the library version at the top of the JSON. Keep the original files until the batch is verified.

### A worked extraction session

A student creates a synthetic image. They run the Pillow script. The record contains file name, format, size, and no EXIF tags. They add a fictional model tag with ExifTool and run the script again. The record now contains a model field. They add a synthetic GPS coordinate and use piexif to read the GPS dictionary. The raw values are tuples. They convert them with the rational function.

They compare the three records. Each change corresponds to an action they performed. That ground truth lets them confirm that the code reads what it should. They then strip the metadata from a copy and confirm that the record returns to the baseline. This sequence tests the workflow end to end.

They write a limitation statement. The code reads fields from files in the lab directory. It does not prove where the image was taken. It does not read sidecar files. It does not decode maker notes. A reader now knows exactly what the script covers.

### Common mistakes and corrections

The first mistake is assuming that a missing field means the file lacks it. The second is ignoring nested IFDs. The third is treating a rational tuple as a decimal value. The fourth is writing EXIF to an original file. The fifth is parsing an untrusted file with an unmaintained library.

Correct the first with a second library. Correct the second with `get_ifd`. Correct the third with an explicit conversion. Correct the fourth by copying first. Correct the fifth by using a trusted package and limiting input size. A sixth mistake is forgetting to record the library version. A seventh mistake is assuming that a dictionary key name is stable across versions. Use numeric identifiers in stored data and map them to names at display time.

### Handling rationals consistently

A rational value from piexif is a tuple of two integers. A value from Pillow may be an integer or a string. A normalisation function should accept both. It should return a float or a clearly labelled unknown. A division by zero must be handled. A malformed tuple should be reported rather than silently skipped.

A coordinate is three rationals. A student should check that all three exist before converting. A partial coordinate cannot be plotted. Record the missing component. A reference field must also be present. Without it, the sign of the value is unknown.

A date string needs a separate parser. The EXIF format uses colons in the date part. Use `strptime` with the exact pattern. Catch a value error and record the raw string. An unset clock may produce zeroes. Treat that as a distinct state rather than a date.

### Performance and safety

Reading a single image is fast. Reading thousands needs planning. Open and close each file. Do not hold every image in memory. Store results as you go. Limit the size of files you accept from an untrusted source. A huge image can exhaust memory.

Use maintained libraries from trusted sources. Do not implement an image parser by hand for real work. A hand-written parser is useful only as a teaching exercise on files you created. A malformed file can cause a custom parser to misread values. Record any warning from the library.

### Reporting a Python extraction result

A report should name the script, the library versions, and the input files. It should list the fields extracted with their numeric identifiers. It should show the conversion steps for derived values. It should state that no verification was performed by the script.

A short conclusion might say that the examined file contains a model field and no GPS directory. That is a precise statement. A conclusion that the photo was taken in a particular place is not supported. Keep the first form. It allows a reviewer to follow the method and reach the same result.

### Extending the script safely

A student may want to add more fields. Add one field at a time and test on a synthetic image. Record the tag identifier that supplies the field. A name from a dictionary may change between library versions. A numeric identifier is more stable.

A script that writes data should have a clear output path. Do not overwrite the input file. Use a separate `notes` directory. A relative path keeps the lab portable. An absolute path tied to one machine makes the script hard to reuse.

A small unit check is useful. Create an image with a known synthetic tag. Run the script. Confirm that the expected value appears. This is a self-check for non-trivial parsing logic. It takes a few minutes and prevents silent errors. Record the check result in the notebook.

### When to move back to a command-line tool

Python is best for repeatable batch work. A single urgent question is often faster with ExifTool. A one-line command can show groups and duplicates without writing code. A student should be comfortable with both. Use the command-line tool for exploration and Python for automation.

A workflow may combine them. Use ExifTool to discover which groups a file contains. Use Python to process those groups across a dataset. Record both steps. A report that names both tools is stronger than one that hides the discovery step. A final habit is to keep the raw output beside the parsed record. A library can change how it formats a value. The raw field lets a reviewer check the parsing later. It also makes an unexpected value visible before it is normalised away. A last reminder about scope: a script can only read what the file contains. It cannot verify a date, a place, or an author. It cannot read a sidecar that was not supplied. Write those limits in the report beside the results. A reviewer should be able to tell which statements came from the code and which came from another source. That clarity is the difference between a parsed field and a supported finding. A final exercise is useful for consolidation. Write a tiny record for one synthetic image with a known tag. Verify the value by hand with a command-line tool. If the two agree, the script is behaving as intended for that field. If they disagree, inspect the group names. A difference is often a matter of which directory a library read first. Resolve it before scaling the script to a batch. A checked script is more valuable than a clever one. Keep the check result in the notebook beside the script version. A future reader can then tell whether the code was ever validated.

## References

- [Pillow documentation](https://pillow.readthedocs.io/)

## References

- [Pillow documentation](https://pillow.readthedocs.io/) — Pillow project. 2026. Accessed 2026-11-27.
- [piexif documentation](https://github.com/hMatoba/Piexif) — hMatoba. 2026. Accessed 2026-11-27.
- [exifread documentation](https://github.com/ianare/exif-py) — exif-py project. 2026. Accessed 2026-11-27.
- [ExifTool documentation](https://exiftool.org/) — Phil Harvey. 2026. Accessed 2026-11-27.
- [CIPA standards page](https://www.cipa.jp/std/documents/e.html) — Camera & Imaging Products Association. 2026. Accessed 2026-11-27.
- [Python json documentation](https://docs.python.org/3/library/json.html) — Python Software Foundation. 2026. Accessed 2026-11-27.
