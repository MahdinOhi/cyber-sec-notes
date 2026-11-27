---
title: Camera Information in Images
aliases:
  - Camera Metadata
  - Device Identification from EXIF
tags:
  - osint
  - images
  - metadata
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Camera Information in Images

> [!info]+ Key idea
>
> EXIF records the make, model, settings, and sometimes the serial number of a device. Those fields can describe a capture chain. They cannot prove who owned the device or took the photograph.

A camera original often contains a detailed description of the device and its settings. A researcher can read the make, model, lens, exposure, and software fields. The fields can support a verification step. They can also be copied, edited, or misleading.

This note uses synthetic images and authorised test data. It does not identify or locate private individuals.

## Fundamentals

### Device fields

EXIF stores several device-related fields.

- Make names the manufacturer.
- Model names the device.
- BodySerialNumber may identify a specific body, when present.
- LensMake, LensModel, and LensSerialNumber describe the lens.
- Software names the program that wrote or last saved the file.
- HostComputer may name a system used in processing.
- Artist and Copyright are user-supplied credit fields.

Not all cameras write all fields. A phone may write a model but no lens data. A compact camera may write no serial number. An edited file may carry a software field from the editor.

### Capture settings

EXIF also records how the image was made.

- ExposureTime is the shutter duration.
- FNumber is the aperture.
- ISOSpeedRatings describes sensor sensitivity.
- FocalLength records the lens setting.
- FocalLengthIn35mmFilm gives an equivalent for comparison.
- Flash records whether the flash fired.
- WhiteBalance and MeteringMode describe camera decisions.
- PixelXDimension and PixelYDimension record image size.

These fields describe a technical process. They do not describe a person. A recurring combination across images can suggest a habit. That is an assessment.

> [!note]+ A model name is not an owner
>
> A model field tells you which device model wrote the file. It does not prove that a named person owned that device.

```mermaid
flowchart TD
  A["Image file"] --> B["Device fields"]
  A --> C["Lens fields"]
  A --> D["Exposure fields"]
  A --> E["Software fields"]
  B --> F["Capture chain profile"]
  C --> F
  D --> F
  E --> F
  F --> G["Assessment with limits"]
```

The diagram shows four groups of fields. They combine into a profile. The profile remains an assessment.

## Technical Internals

### Identifier fields and privacy

A serial number is a strong identifier when it is genuine. It can link several images to one device. It can also reveal a device to a manufacturer or a service. A careful user removes it before publishing. A camera may write it by default.

CameraOwnerName is a field that some devices support. It may contain a personal name. That is user-supplied data. It should not be used to identify someone. The same applies to Artist, Copyright, and HostComputer. A workstation name can reveal an internal naming scheme.

A software field often changes on export. An edited image may name an editor rather than a camera. A web platform may rewrite it. A file that passes through several tools may carry the name of the last one only.

### Exposure values as rationals

ExposureTime and FNumber are stored as rationals. An exposure of 1/125 second is stored as a numerator of one and a denominator of one hundred twenty-five. FNumber may be stored as a value times ten. A tool usually converts these to readable values. A raw parser must apply the correct scaling.

ISOSpeedRatings is an integer. A high value suggests low light or a deliberate choice. A camera in automatic mode chooses the value. A photographer in manual mode chooses it. The metadata does not say which. Do not infer skill or intent from a number.

Focal length is a rational in millimetres. The equivalent field allows comparison across sensor sizes. A mismatch between the two can reveal a crop or a sensor characteristic. It is not proof of editing.

### Maker notes and lens data

Vendor-specific maker notes may hold more detail than standard tags. Lens serial numbers often live there. A general tool may not decode them. A vendor tool may decode more. Record the tool used and the fields it reported.

Lens data can be more distinctive than camera data. A photographer may use one lens for a series. Two images with the same lens serial number may come from the same kit. That is a lead. A copied maker note can create a false match. A firmware update can change values.

### Sensor and processing fields

Fields such as SensingMethod, ColorSpace, FileSource, and SceneType describe how the file was produced. A scanned image may have a FileSource value that indicates a scanner rather than a camera. That is a useful provenance clue. A screenshot will usually have none of these fields.

CustomRendered indicates whether the camera applied special processing. A value suggesting a custom mode can explain why colours or tones differ. It does not prove manipulation. It is a technical setting.

## Verification and Analysis

### What device fields prove

A device field proves that a file contains that value. If the file is an unprocessed camera original, the value probably came from that device. If the file was processed, the value may have been rewritten. A student should ask which copy they have.

A chain of consistent device fields across several images can suggest one capture chain. That is an assessment. Corroborate with a published equipment list or a known photo set. Do not claim ownership from a serial number alone.

### Why fields can be missing

A platform may strip metadata on upload. A messaging app may re-encode. An editor may export without metadata. A camera may not write a serial number. A screenshot has none. Missing fields are normal.

### Why fields can be modified

A user can edit any text field. An editor can change the software tag. A publishing system can add a copyright string. A script can copy tags between files. A stock image may carry a preset artist field. These changes are common and are not automatically deceptive.

A field can also be misleading without modification. A camera may write a default model string. A lens adapter may report no lens. A phone may report a generic device name. A cloned maker note can point to a different device.

### Corroboration and confidence

Compare device fields with the visual content. A wide-angle look with a long focal length tag needs an explanation. Compare with a published portfolio if the image is public. Compare with a known equipment list if one exists.

Use high confidence only for the literal fields observed. Use medium confidence for a capture-chain assessment when several fields agree. Use low confidence for any claim about a person. Never identify a private person from a serial number or an artist field.

## Practical Implementation

### Objective

Read device fields from a synthetic image and build a capture profile. Use locally created data.

### Dependencies and installation

Install ExifTool. Use a copy of an image you created.

```bash
exiftool -a -G1 -s -EXIF:Make -EXIF:Model \
        -EXIF:ExposureTime -EXIF:FNumber \
        -EXIF:ISOSpeedRatings -EXIF:FocalLength \
        -EXIF:Software ./synthetic-lab.jpg
```

The command prints selected device fields. The output may be empty for a generated image. That is a valid result. The command is a syntax example and is labelled NOT_TESTED.

### Parsing with Python

```python
from PIL import Image, ExifTags

img = Image.open("./synthetic-lab.jpg")
exif = img.getexif()
names = ExifTags.TAGS
for key in (0x010F, 0x0110, 0x829A, 0x829D, 0x8827, 0x920A):
    print(names.get(key, key), exif.get(key))
```

The code reads selected tags by their numeric identifiers. Missing tags return `None`. The output is illustrative and the code is labelled NOT_TESTED. A nested Exif IFD may be needed for some values. Use `get_ifd` when available.

### Profile table

| Field | Value | Group | Confidence |
|---|---|---|---|
| Make | absent | EXIF | Observed absence |
| Model | absent | EXIF | Observed absence |
| Software | synthetic editor | EXIF | Written locally |
| Artist | Lab Persona | IFD0 | User claim |

The table records absence as a result. A profile built from a single software field is weak. State that limitation.

## Advanced Considerations

### Automation limits

Bulk extraction of camera fields is easy. Interpretation is not. A script can group images by model. It cannot say whether the same person took them. Use a synthetic dataset for practice. Do not build a device profile for a private individual.

### Researcher privacy and OPSEC

A serial number is sensitive. Do not publish one from an image you do not own. Do not upload a private image to an online analyser. Use a research profile and local tools.

### Defensive use

A photographer can review device fields before publishing. Remove serial numbers and owner names. Check the artist and copyright fields. Keep an unmodified original in a private archive. Publish a cleaned copy. This reduces linkability without losing the private provenance record.

### Legal and ethical limits

Device data can be personal data when linked to a person. Do not use it to expose someone. Do not assert ownership or authorship from a field alone. Follow the boundaries in `01-OSINT-Fundamentals/Legal-and-Ethical-Boundaries.md`.

### Connecting to the rest of the domain

Camera information is part of [[EXIF]]. It relates to [[GPS-Metadata]] and [[Timestamp-Analysis-Image]]. [[Metadata-Removal]] explains how to strip identifiers. [[ExifTool-OSINT]] covers the tool.

### Exposure values in detail

Exposure is the product of shutter duration and aperture. A short shutter duration freezes motion. A small aperture increases depth of field. ISO describes sensor sensitivity. A camera in automatic mode balances the three. The EXIF fields record the result, not the reasoning.

Shutter duration is stored as a rational. A value of one over one hundred twenty-five is written as a fraction. A duration longer than one second may be stored with the numerator and denominator reversed by some implementations. A tool usually handles this. A student writing a parser should check the raw values.

Aperture is stored as a rational that may need scaling. An FNumber of five point six may be stored as fifty-six over ten. A tool converts it. A mismatch in conversion produces an implausible aperture such as fifty-six. A sanity check against typical values helps.

ISO values can be extended beyond the standard scale. A camera may write an integer that does not match a familiar step. That is not an error. It is a manufacturer convention. Record the raw value and the tool's display.

### Serial numbers and privacy

A body serial number can link images to one device. That can be useful in an authorised audit of your own camera. It can be harmful when applied to someone else. A service or a manufacturer may be able to associate a serial number with a customer. Do not publish a serial number from an image that belongs to another person.

CameraOwnerName is even more direct. It may contain a personal name. Some users fill it with a nickname. A nickname can still be a persistent identifier. Remove both fields before publishing an image if you do not intend to share them.

Lens serial numbers can be more identifying than body numbers. A photographer may keep a lens for years while changing bodies. A consistent lens identifier across a set of images suggests one kit. That is an assessment. It does not prove who used the kit.

### A worked capture-chain scenario

A student creates three images with one device and records the settings in a notebook. The device writes the same model and lens fields to all three. The student then copies one image through a messaging application. The copy loses the lens fields and gains a software tag from the application.

The student reads all three files. Two share a full capture profile. The third has a weaker profile. The student does not claim that the third came from a different camera. They record that processing removed fields. That conclusion is supported by ground truth from the notebook.

They then add a synthetic artist field to the first image. A tool reports it as a user claim. The student records it separately from the device fields. That separation prevents a user-supplied string from being read as a device fact.

### Common mistakes and corrections

The first mistake is treating a model field as a person. The second is trusting a serial number as proof of ownership. The third is ignoring the software tag when reconstructing a processing chain. The fourth is assuming that missing lens data means no lens was used. The fifth is inferring intent from an ISO value.

Correct the first by calling it a device claim. Correct the second by refusing the ownership inference. Correct the third by listing every software field found. Correct the fourth by saying that no lens field was found. Correct the fifth by noting that automatic mode can choose any value. A sixth mistake is assuming that a device field set is unique. Millions of devices share the same model string. Only a genuine serial number approaches uniqueness, and even that must be treated carefully.

### Sensor and file source fields

The sensing method field indicates how the image was captured. A direct photograph, a scanned print, and a generated image can produce different values. A scanned image may carry a file source value that points to a scanner. That is a useful provenance clue because it tells the reader that the file is a reproduction. A screenshot normally has no such field.

The scene type field may state whether the image is a direct photograph. A value that indicates a processed scene can explain why an image lacks camera detail. It is not proof of manipulation. It is a technical description written by software.

Pixel dimensions in EXIF may differ from the actual image dimensions. An editor may resize the pixels without updating the tag. A mismatch is a processing clue. Record both values. Do not treat the tag as the current size.

### Building a capture profile responsibly

A capture profile is a list of device fields that agree across a set of images. A student may build one for a set of synthetic images. The profile might include a model, a lens, a typical focal length, and a software tag. That profile is an assessment about the files, not about a person.

A profile becomes risky when it is linked to an identity. Do not attach a name to a device profile without explicit authorisation. Do not publish a profile that could expose someone's equipment and habits. Keep the work at the file level. State that the profile describes metadata values.

Corroboration can strengthen a profile. A published equipment list from the photographer is an independent source. A set of images from an official portfolio is another. Without such sources, the profile remains a technical observation. Say so.

### Worked field-by-field reading

A student reads a synthetic image. The make field is empty. The model field contains a fictional device name. The software field names a local editor. The artist field contains the persona name. The exposure fields contain values that were written by a script. The student records each field with its group.

They then classify the fields. Device fields are claims written by software. Artist is a user claim. Software is a processing claim. Exposure values are technical settings. They do not merge these categories. The final note says that the file was produced in a lab and carries synthetic values. That conclusion matches ground truth.

The exercise shows why field-by-field reading matters. A summary such as "the photo was taken with a fictional camera by the persona" would overstate the evidence. The file cannot prove who pressed the shutter. It only contains strings. A careful report names each group and each field. It separates a device claim from a user claim. It also names the tool used to read the file, because different tools decode different subsets of tags. That level of detail lets another reader repeat the observation without guessing about the method. A final check is to ask whether any field could identify a person. A serial number, an owner name, or a workstation name can do that. Remove such fields from a copy before publication. Keep the original in a private archive if provenance matters. That two-copy habit is the practical conclusion of this note. A related habit is to verify a publication copy after upload. A platform may add fields or remove fields without telling the user. Reading the downloaded file is the only reliable check. Record the date of that check and the tool used. If the platform changes its behaviour later, the record shows what was true at the time. Device fields are useful when they are read from a known file with a known history. They lose value when the reader does not know which version of the image they hold. A closing exercise is to compare two copies of the same synthetic image. One copy is the camera original. The other has passed through a local editor. Read both with the same tool. List the fields that changed. Explain each change with an action you performed. That exercise gives a concrete sense of how easily a device field can move between files. It also shows why a field set should never be treated as a stable identity without a known chain of custody.

## References

- [ExifTool EXIF Tag Names](https://exiftool.org/TagNames/EXIF.html)

## References

- [ExifTool EXIF Tag Names](https://exiftool.org/TagNames/EXIF.html) — Phil Harvey. 2026. Accessed 2026-11-27.
- [CIPA standards page](https://www.cipa.jp/std/documents/e.html) — Camera & Imaging Products Association. 2026. Accessed 2026-11-27.
- [Pillow documentation](https://pillow.readthedocs.io/) — Pillow project. 2026. Accessed 2026-11-27.
- [ITU T.81 — JPEG standard](https://www.w3.org/Graphics/JPEG/itu-t81.pdf) — ITU-T. 1992. Accessed 2026-11-27.
- [RFC 3987 — Internationalized Resource Identifiers](https://www.rfc-editor.org/rfc/rfc3987) — IETF. 2005. Accessed 2026-11-27.
