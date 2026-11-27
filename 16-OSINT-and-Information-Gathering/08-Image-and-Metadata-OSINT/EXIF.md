---
title: EXIF
aliases:
  - Exchangeable Image File Format
  - EXIF Metadata
tags:
  - osint
  - images
  - metadata
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# EXIF

> [!info]+ Key idea
>
> EXIF is the metadata system that cameras and phones use to record technical details about a photo. It lives inside the image file. It is useful for verification and risky as evidence because it can be absent, changed, or wrong.

EXIF stands for Exchangeable image file format. The standard is maintained by the Camera & Imaging Products Association. The current widely deployed family is EXIF 2.x. It builds on the TIFF/EP specification. EXIF defines how a camera records the make, model, date, exposure, orientation, and many other fields.

This note uses images you create or authorised test images. It does not use metadata to identify or locate private individuals.

## Fundamentals

### What EXIF records

EXIF fields fall into several groups.

- Identification fields include the camera make and model.
- Capture settings include exposure time, aperture, ISO, and focal length.
- Date and time fields record when the image was taken and digitised.
- Orientation tells a viewer how to rotate the image.
- GPS fields may record coordinates.
- Maker notes hold vendor-specific information.

An image may contain many fields or only a few. A compressed messaging image may contain almost none. A camera original may contain dozens.

### Why EXIF exists

Early digital cameras needed a way to share capture information with editing and printing software. EXIF provided a standard structure. It lets a program rotate a photo correctly, reproduce colours, and show shutter settings. The standard was not designed as forensic evidence. It was designed for interoperability. That design goal explains why fields are easy to edit.

### Where EXIF is stored

In a JPEG, EXIF usually lives in an APP1 segment. The segment begins with the identifier `Exif` followed by a null byte and then a TIFF header. The TIFF header states the byte order and points to the first image file directory. In a TIFF file, EXIF tags are part of the file's directory structure. In a PNG, an eXIf chunk can hold EXIF data.

A file may contain more than one metadata block. A XMP packet may duplicate an EXIF field. When the two disagree, record both. Do not choose one silently.

```mermaid
flowchart TD
  A["JPEG file"] --> B["APP1 EXIF segment"]
  B --> C["TIFF header and byte order"]
  C --> D["IFD0 basic tags"]
  D --> E["Exif IFD capture tags"]
  D --> F["GPS IFD location tags"]
  D --> G["Interoperability IFD"]
  E --> H["MakerNote vendor block"]
```

The diagram shows the directory layout. IFD0 points to the Exif and GPS directories. A tool must follow those pointers to read all fields. A parser that reads only IFD0 will miss the capture date.

## Technical Internals

### Tag numbers and types

EXIF tags are identified by hexadecimal numbers. The make tag is `0x010F`. The model tag is `0x0110`. The original date is `0x9003`. The GPS latitude tag is in the GPS IFD, not IFD0. A tool that displays tag names is easier to read, but a researcher should understand that names map to numbers.

Each tag has a type. ASCII stores text. SHORT and LONG store integers. RATIONAL stores a fraction as two integers. UNDEFINED stores raw bytes. Maker notes are usually UNDEFINED. A tool may show them as a hex block.

### Byte order and rationals

A TIFF header begins with `II` for little-endian or `MM` for big-endian. Every multi-byte value in the file uses that order. A parser that assumes the wrong order reads nonsense. Latitude and longitude are stored as three rationals. Each rational has a numerator and a denominator. The values represent degrees, minutes, and seconds.

A coordinate such as 40 degrees 42 minutes 51 seconds requires three rational values. Converting to decimal degrees is a separate step. A parser error in this conversion can place an image far from its true location. Always verify the conversion before using a coordinate.

### IFD structure

IFD0 holds basic tags such as make, model, orientation, software, artist, copyright, and the file change date. The Exif IFD is referenced by a pointer tag in IFD0. It holds exposure, date original, date digitised, lens information, and colour fields. The GPS IFD is referenced by another pointer. The Interoperability IFD is referenced from the Exif IFD.

A pointer is a tag whose value is an offset. A parser follows the offset to another directory. A file may contain tags in an unusual order. A tool must use the offsets rather than assuming a fixed layout.

### Maker notes

Maker notes are vendor-specific. They may hold lens serial numbers, shutter count, or custom settings. Their internal format changes between models. A general tool may show them as raw bytes. A vendor tool may decode more fields. A maker note may also contain a thumbnail image.

Maker notes are a rich source of leads but a poor source of firm claims. A field that looks like a serial number may be a firmware value. Record the tool used to decode it. If two tools disagree, say so.

### EXIF version differences

EXIF 2.2 and 2.3 are widely embedded. Later versions add fields such as offset time and improved sensor information. A camera may write a version string that does not match the fields present. A tool may not support the newest tags. State the EXIF version reported by the tool when precision matters.

## Verification and Analysis

### What an EXIF value proves

An EXIF value is a claim written by some software. If the file is a camera original and the chain of custody is known, the value is more reliable. If the file passed through a messaging app, a website, or an editor, the value may have been written or changed by that service.

A model name proves that a file claims a model. It does not prove that the camera exists or that the photographer owned it. A date proves that a field contains that date. It does not prove that the clock was correct.

### Missing EXIF

A file can lack EXIF because a platform stripped it, because the image was re-encoded, because it is a screenshot, or because the camera did not write it. Many web images have no EXIF. This is normal. Do not treat absence as evidence of manipulation.

A file may have EXIF but no GPS. Many cameras have no GPS receiver. A phone may have GPS disabled. A user may remove location fields while keeping camera fields. That is a privacy choice.

### Modified and misleading EXIF

Common modifications include changing a date, adding a copyright string, and copying tags from another image. Software may rewrite the software tag on export. A social platform may add its own fields. A file may contain a date that reflects editing rather than capture.

Misleading values can appear without intent. A camera clock may be set to the wrong year. A timezone offset may be absent. A downloaded image may retain the date of the original scan rather than the photo. A sidecar file may describe a different version. Each of these has a mundane explanation.

### Corroboration strategy

Compare EXIF with three independent sources. First, compare with visible content. A daylight scene with a night timestamp needs an explanation. Second, compare with a public timeline. An event photo should have a date consistent with the event. Third, compare with the publishing context. A page that states a date adds a source claim.

Assign confidence accordingly. High confidence requires agreement between EXIF and an independent source. Medium confidence applies to a single value from an unprocessed original. Low confidence applies to a value from a processed file or a conflicting set.

## Practical Implementation

### Objective

Inspect EXIF from a synthetic image and convert a synthetic rational value to a coordinate. All data is created locally.

### Dependencies and installation

Install Pillow and optionally ExifTool. Use a virtual environment.

```bash
python3 -m pip install Pillow
```

The command installs the Python image library. ExifTool is a separate program and is covered in [[ExifTool-OSINT]].

### Reading EXIF tags with Pillow

```python
from PIL import Image, ExifTags

img = Image.open("./synthetic-lab.jpg")
exif = img.getexif()
for tag_id, value in exif.items():
    name = ExifTags.TAGS.get(tag_id, tag_id)
    print(name, value)
```

The code opens a local JPEG and prints tag names and values. `getexif` returns the basic EXIF object. For a generated image, the result may be empty. The output is illustrative because no image was created here. The code is labelled NOT_TESTED.

Nested directories need a second step.

```python
from PIL import Image, ExifTags

img = Image.open("./synthetic-lab.jpg")
exif = img.getexif()
try:
    sub = exif.get_ifd(ExifTags.IFD.Exif)
except (AttributeError, KeyError):
    sub = {}
for tag_id, value in sub.items():
    print(ExifTags.TAGS.get(tag_id, tag_id), value)
```

The code requests the Exif IFD through `get_ifd`. Older Pillow versions may not support this call. The `except` block handles that case. The output is illustrative and labelled NOT_TESTED.

### Converting a rational to decimal

```python
def rational_to_float(value):
    """Convert a synthetic two-integer rational to a float."""
    numerator, denominator = value
    return numerator / denominator

def dms_to_decimal(degrees, minutes, seconds, ref):
    result = degrees + minutes / 60 + seconds / 3600
    return -result if ref in ("S", "W") else result

lat = dms_to_decimal(40, 42, 51, "N")
print(f"{lat:.5f}")
```

The code converts degrees, minutes, and seconds to decimal degrees. A south or west reference makes the value negative. The sample values are synthetic. The output is illustrative. The code is labelled NOT_TESTED.

### Reading with ExifTool

```bash
exiftool -a -G1 -s ./synthetic-lab.jpg
```

The command lists all tags with group names and short output. `-a` allows duplicate tags. `-G1` shows the group. `-s` keeps the format compact. The command is a syntax example and is labelled NOT_TESTED.

## Advanced Considerations

### Automation limits

Bulk EXIF extraction is simple. Bulk interpretation is not. A script can collect dates from thousands of files. It cannot tell which dates are correct. Use a synthetic dataset for practice. Do not collect images of private people. Cache results and respect rate limits on any service.

### Researcher privacy and OPSEC

An image uploaded to a public analyser may be retained. Use a synthetic image. Keep research accounts separate. Do not publish a notebook that contains a real image's metadata if the image belongs to someone else.

### Defensive use

A photographer can check EXIF before publishing. Remove location fields if they are not needed. Check that the date is correct. Review the artist and copyright fields. Keep an original in a private archive if the published copy is stripped. This is the self-audit side of the topic.

### Legal and ethical limits

Do not use EXIF to locate a private person. Do not publish coordinates from a personal image. If a task involves a public figure, keep the claim at the event level. Follow the boundaries in `01-OSINT-Fundamentals/Legal-and-Ethical-Boundaries.md`.

### Connecting to the rest of the domain

GPS fields are covered in [[GPS-Metadata]]. Camera fields are covered in [[Camera-Information]]. Date fields are covered in [[Timestamp-Analysis-Image]]. Removal is covered in [[Metadata-Removal]]. Tool work is in [[ExifTool-OSINT]] and [[Python-EXIF-Extraction]]. IPTC and XMP are covered in their own notes.

### Common IFD0 and Exif IFD fields

A table helps organise the fields that appear most often.

| Directory | Tag name | Typical value | Meaning |
|---|---|---|---|
| IFD0 | Make | camera manufacturer | Vendor identification |
| IFD0 | Model | camera model | Device identification |
| IFD0 | Orientation | 1 to 8 | Display rotation |
| IFD0 | Software | editor name | Processing tool |
| IFD0 | Artist | text | User-supplied credit |
| IFD0 | Copyright | text | User-supplied rights |
| Exif IFD | DateTimeOriginal | local time | Capture time |
| Exif IFD | ExposureTime | rational | Shutter duration |
| Exif IFD | FNumber | rational | Aperture |
| Exif IFD | ISOSpeedRatings | integer | Sensor sensitivity |
| Exif IFD | FocalLength | rational | Lens setting |

The table shows why a parser must follow pointers. The capture time is not in IFD0. A tool that reports only IFD0 will show the make and model but not the date.

Artist and copyright are user supplied. They are not verified by the camera. A field can be filled by an editor years after capture. Treat these two fields as claims, not facts. A date field is written by the camera but depends on the camera clock. That makes it stronger than artist but still not proof.

### Maker notes in more detail

A maker note is a block of vendor-specific data. It may contain focus settings, lens identifiers, shutter count, and proprietary fields. The internal layout differs between manufacturers and between models from one manufacturer. A general tool may show the block as raw bytes. A specialised tool may decode part of it.

A maker note can contain a thumbnail image. That thumbnail may have its own metadata. A student who sees a second set of fields should check whether they belong to the embedded thumbnail. Treating thumbnail fields as fields of the main image is a common error.

Maker note fields are useful for correlation. Two images with the same unusual internal value may come from the same device. That is an assessment, not proof. A firmware update can change values. A copied maker note can create a false match. Record the decoding tool and version.

### A worked EXIF interpretation

A student creates an image in a lab and records the camera settings in a notebook. They then read the EXIF from the file. The model field matches the device used. The date matches the lab session. The exposure values match the notebook. The student records these as corroborated observations.

They then copy the image through a messaging application and read the copy. The model field is gone. The date is gone. The student records that the fields were removed by processing. They do not claim that the copy is fake. They state that the copy carries less metadata.

They then edit the original with a program that changes the software tag. The software field now names the editor. The student records the change. This simple experiment shows three states of one image. It explains why an investigator must ask which copy they are examining.

### Common mistakes and corrections

The first mistake is treating an EXIF date as a verified capture time. The second is reading only IFD0. The third is assuming that a missing GPS field means the camera has no location ability. The fourth is trusting an artist field as a name. The fifth is ignoring duplicate tags when a file has both EXIF and XMP.

Correct the first by corroborating the date. Correct the second with a tool that shows groups. Correct the third by saying only that no GPS field was found. Correct the fourth by calling it a claim. Correct the fifth by recording both values and the conflict. A sixth mistake is assuming that a tag name is enough. The same tag can appear in more than one directory. Always note the group or directory alongside the tag name.

### Orientation and why it matters

The orientation tag records how the viewer should rotate the image. A phone may store the sensor data in one orientation and set the tag so that the display looks correct. A tool that ignores the tag shows a sideways image. A tool that applies it shows the intended view. The pixel data itself may not be rotated.

This matters for two reasons. First, a comparison of two copies may show different apparent rotation even though the pixels are the same. Second, an editor that rotates and saves the pixels may remove the orientation tag. A student who sees the tag disappear should not assume the image content changed. Check the dimensions. A rotated and re-saved image often swaps width and height.

Record the orientation tag in the notebook when it is present. If an image looks correct without applying the tag, note that. It suggests that some software already baked the rotation into the pixels. That is a processing history clue.

### Colour space and capture settings

The colour space tag tells a viewer how to interpret colour values. A common value is sRGB. A professional camera may write Adobe RGB. A mismatch can change the appearance of the image in different viewers. This is a display issue, not a claim about the scene. Do not use a colour space value as a strong identity clue.

Exposure time, aperture, and ISO describe how the camera captured the image. They can be consistent with a photographer's habits. A recurring combination across many images suggests a preferred style. That is an assessment. Many cameras choose these values automatically. A student should not infer a person from a setting without corroboration.

Focal length describes the lens setting. A long focal length suggests a telephoto lens. A short one suggests a wide angle. The visible perspective can corroborate that. A mismatch may indicate cropping after capture. Cropping changes the field of view without changing the recorded focal length. That is one more reason metadata and visible content can disagree. Record the discrepancy as an observation and offer cropping as one explanation among several. A final review question is whether the file is an original or a copy. The answer changes how much weight a field deserves. State it in the notebook before drawing a conclusion.

## References

- [CIPA standards page](https://www.cipa.jp/std/documents/e.html) — Camera & Imaging Products Association. 2026. Accessed 2026-11-27.
- [ExifTool EXIF Tag Names](https://exiftool.org/TagNames/EXIF.html) — Phil Harvey. 2026. Accessed 2026-11-27.
- [ITU T.81 — JPEG standard](https://www.w3.org/Graphics/JPEG/itu-t81.pdf) — ITU-T. 1992. Accessed 2026-11-27.
- [Pillow EXIF documentation](https://pillow.readthedocs.io/en/stable/reference/Image.html) — Pillow project. 2026. Accessed 2026-11-27.
- [ISO 12234-2 TIFF/EP](https://www.iso.org/standard/26528.html) — ISO. 2001. Accessed 2026-11-27.
- [RFC 3987 — Internationalized Resource Identifiers](https://www.rfc-editor.org/rfc/rfc3987) — IETF. 2005. Accessed 2026-11-27.
