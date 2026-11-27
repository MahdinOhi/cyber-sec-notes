---
title: Image Metadata Overview
aliases:
  - Metadata in Images
  - Image File Metadata
tags:
  - osint
  - images
  - metadata
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Image Metadata Overview

> [!info]+ Key idea
>
> An image file can carry data about itself. That data may include camera settings, dates, coordinates, copyright, and editing history. Metadata is a lead for verification, not proof of where or when an image was made.

A photograph is a file. Like most files, it has structure beyond the visible pixels. A JPEG file contains segments. Some segments hold the compressed image. Others hold descriptive information. That descriptive information is metadata. It can help a researcher understand an image. It can also mislead them.

This note introduces the three main metadata systems and explains how they fit together. It uses only images you create or synthetic test images. It does not identify or locate private individuals.

## Fundamentals

### What metadata is

Metadata is data about data. In an image, it describes the file, the capture, or the content. A camera may write the model name and the time. An editor may write a copyright string. A phone may write coordinates. A content management system may add keywords.

Metadata is stored inside the file in most cases. Some systems store it in a separate sidecar file. A sidecar travels beside the image and has a related name. If the two are separated, the metadata is lost. That is one reason metadata may be missing.

### The three main systems

Three standards dominate image metadata.

- EXIF, short for Exchangeable image file format, is mainly camera-generated. It holds technical capture data.
- IPTC metadata is mainly editorial. It holds creator, caption, keywords, and rights information.
- XMP, short for Extensible Metadata Platform, is a flexible container that can hold both EXIF-like and IPTC-like fields plus custom fields.

These systems can coexist in one file. A JPEG may have an EXIF block, an IPTC block, and an XMP packet. They may describe the same field with different values. When they disagree, none is automatically correct. Record the disagreement.

> [!note]+ Metadata is a lead
>
> A coordinate in a file is a claim made by whatever wrote the file. It may be accurate. It may be wrong. It may be removed. Treat it as a starting point for verification.

```mermaid
flowchart TD
  A["Image file"] --> B["Container structure"]
  B --> C["EXIF block"]
  B --> D["IPTC block"]
  B --> E["XMP packet"]
  C --> F["Camera settings and dates"]
  D --> G["Creator and editorial fields"]
  E --> H["Extensible fields"]
  F --> I["Leads for verification"]
  G --> I
  H --> I
```

The diagram shows three blocks that can live in one file. Each contributes different fields. The final step is verification, not acceptance.

### Why metadata matters in OSINT

Metadata supports four tasks.

1. Provenance. A date and a camera model can suggest where an image came from.
2. Verification. A timestamp can be compared with a public event timeline.
3. Correlation. A consistent camera or software signature can link images from one source.
4. Privacy. An investigator can learn what a published image reveals about its creator.

Each task has limits. Provenance is not authenticity. A timestamp can be changed. A camera model can be copied. A privacy finding about your own images is useful. The same finding about a private person must not be used to locate or expose them.

### What metadata does not contain

Metadata rarely contains a person's full identity. It may contain an artist name or a copyright string. Those fields are user supplied. They can be false. Metadata does not prove that the visible scene is real. It does not prove that an image was taken at the stated place. It does not prove who took it unless a trusted source confirms it.

## Technical Internals

### Container structure

A JPEG file is a sequence of markers. Each marker begins with a two-byte code. The SOI marker starts the file. The APP0 segment holds JFIF information. The APP1 segment often holds EXIF or XMP. APP13 may hold IPTC data. The SOS marker starts the compressed image data. The EOI marker ends the file.

An EXIF APP1 segment begins with an identifier string. A XMP APP1 segment begins with a namespace URI. A parser reads the identifier to decide how to interpret the segment. A file may contain several APP1 segments. A tool that reads only the first one may miss XMP.

PNG stores metadata in chunks. A tEXt chunk holds text. An iTXt chunk holds international text. An eXIf chunk can hold EXIF data. TIFF stores metadata in image file directories. These structural differences matter when choosing a tool.

### Tag architecture

EXIF uses tags identified by numbers. Tags are grouped into image file directories, often called IFDs. The IFD0 directory holds basic tags. The Exif IFD holds capture details. The GPS IFD holds location data. The Interoperability IFD holds format information. Maker notes are vendor-specific blocks that vary by manufacturer.

A tag has a data type and a count. Common types include ASCII, SHORT, LONG, and RATIONAL. A RATIONAL is two integers that form a fraction. GPS coordinates use rationals. A parser must convert them to decimal degrees before mapping.

IPTC uses records and datasets. A dataset number identifies a field. Dataset 2:25 holds keywords. Dataset 2:55 holds the creator. The older IPTC IIM structure is being replaced by IPTC Photo Metadata fields expressed in XMP. Both forms still appear in the wild.

XMP uses RDF, the Resource Description Framework. RDF describes statements as subject, predicate, and object. XMP groups statements into namespaces. A namespace is identified by a URI. Common namespaces include Dublin Core, Photoshop, TIFF, EXIF, and IPTC.

### Byte order

A TIFF-based structure must state its byte order. The marker `II` means little-endian. The marker `MM` means big-endian. A parser that ignores the marker will read numbers incorrectly. A coordinate may then appear thousands of kilometres away. This is a technical source of misleading metadata, distinct from deliberate alteration.

### Where metadata is written

Metadata enters a file at several points. A camera writes technical fields at capture. A phone may add GPS fields. An editing program writes software and edit dates. A publishing platform may strip some blocks and add others. A content management system may write XMP rights fields. Each stage can add, change, or remove data.

> [!warning]+ Do not locate private individuals
>
> Any exercise involving coordinates must use images you created or images from an explicitly authorised test set. Do not use metadata to identify or locate a private person.

## Verification and Analysis

### Why metadata can be missing

A file may have no metadata for several reasons.

- A platform stripped metadata on upload. Many social networks do this.
- A user saved an image by taking a screenshot. Screenshots usually have no EXIF.
- A messaging app re-encoded the image. Re-encoding often drops metadata blocks.
- An editor exported a flattened copy without metadata.
- The camera did not record the field. Many cameras have no GPS receiver.
- The file is a download that was processed by a server.

Missing metadata is not suspicious. It is common. Write that the file contains no EXIF rather than saying the image has no history.

### Why metadata can be modified

Fields can be changed by ordinary tools. An editor can set a date. A user can add a copyright string. A platform can rewrite XMP. A script can copy tags from another file. Modification is not always deceptive.

Deliberate manipulation also exists. A person can change a timestamp to match a claim. A person can insert coordinates from a different place. A person can strip all metadata and then add a false subset. The presence of a field does not make it trustworthy.

### Why metadata can be misleading

Several mechanisms produce false leads. A clock may be wrong. A timezone offset may be absent. A coordinate may reflect a stored photo from a different location. A camera may have its date reset after a battery change. A copied file may retain the metadata of the original scene while the visible image was edited.

A sidecar file may describe a different version of the image. A thumbnail embedded in a file may have its own metadata. A file may contain two conflicting dates in EXIF and XMP. Any of these can produce a confident but wrong conclusion.

### Corroboration and confidence

Use metadata as one source. Corroborate with an independent source. A date can be compared with a public event record. A camera model can be compared with a photographer's published equipment list. A location can be checked against visible landmarks in the image. The landmark check belongs in `08-Image-and-Metadata-OSINT/Geolocation-Verification.md` in this domain's structure.

Assign high confidence only when metadata and an independent source agree. Assign medium confidence to a single metadata value from a file you trust. Assign low confidence when the file has a history of processing or when fields conflict. Always state the alternative explanation.

## Practical Implementation

### Objective

Inspect a synthetic image you created and record its metadata in a structured note. No private image is used.

### Dependencies and installation

Use Python 3.11 and Pillow. Install it in a virtual environment.

```bash
python3 -m pip install Pillow
```

The command installs an image library. It does not read private files unless pointed at them. Use an image you created for the lab.

### Creating a synthetic test image

```python
from PIL import Image, ImageDraw

img = Image.new("RGB", (640, 480), "navy")
draw = ImageDraw.Draw(img)
draw.text((40, 40), "SYNTHETIC LAB IMAGE", fill="white")
img.save("./synthetic-lab.png")
print(img.size)
```

The code creates a plain image with a label and saves it as PNG. The output is illustrative because the code creates the file locally. The image contains no camera data. A PNG created this way usually has no EXIF. That is a valid observation.

### Reading basic metadata

```python
from PIL import Image

img = Image.open("./synthetic-lab.png")
print(img.format)
print(img.size)
print(img.info.get("exif"))
```

The code prints the container format, the pixel dimensions, and any raw EXIF bytes. For a generated PNG, the EXIF value is usually `None`. That does not mean the file is suspicious. It means the tool did not write camera fields.

### Recording observations

| Field | Value | Source | Status |
|---|---|---|---|
| Format | PNG | Pillow | Observed |
| Size | 640 by 480 | Pillow | Observed |
| EXIF | absent | Pillow | Observed |
| Capture date | unknown | none | Unknown |
| Location | unknown | none | Unknown |

The table separates observation from absence. An absent field is not a false claim. It is a record that no value was found.

## Advanced Considerations

### Automation limits

A script can scan thousands of images for tags. Interpretation remains manual. A file with no EXIF needs a different workflow from one with coordinates. A tool that reports only the first value in a tag may miss conflicting fields. Use a library that exposes raw structures when precision matters.

Bulk collection of images raises privacy concerns. Do not download images of private people. Do not scrape a social platform. Use a synthetic dataset or images you created.

### Researcher privacy and OPSEC

An image you upload to an online analyser may be stored by that service. Do not upload a private image. Use a synthetic copy. Keep research accounts separate from personal accounts. Record the tools and versions you used.

### Legal and ethical limits

Do not use metadata to find a person's home or workplace. Do not publish coordinates from an image of a private individual. If a finding concerns a public event or an organisation, keep the claim at the event level. Follow the boundaries in `01-OSINT-Fundamentals/Legal-and-Ethical-Boundaries.md`.

### Connecting to the rest of the domain

This note is the entry point for [[EXIF]], [[IPTC]], [[XMP]], [[GPS-Metadata]], [[Camera-Information]], [[Timestamp-Analysis-Image]], [[Metadata-Removal]], [[ExifTool-OSINT]], and [[Python-EXIF-Extraction]]. Verification and reverse search live in `08-Image-and-Metadata-OSINT/Verification and Sources`, which is outside this assignment. Cross-domain forensics background is in `09-Digital-Forensics/`.

### Walking through a JPEG segment layout

A JPEG file can be inspected without decoding the image. A hex viewer shows the marker sequence. The file starts with the bytes for SOI. It then contains APP segments. An APP1 segment that begins with the EXIF identifier holds EXIF. An APP1 segment that begins with an XMP namespace URI holds XMP. An APP13 segment may hold IPTC data. The SOS marker begins the compressed image stream, and EOI ends the file.

A student can write a small parser that lists marker codes and segment lengths. The parser does not need to understand image compression. It only reads two-byte codes and the length field that follows each marker. This exercise shows why a tool may find metadata that another tool misses. A parser that stops at the first APP1 will not see a second APP1 holding XMP.

Record the segment list in the notebook. A file with no metadata segments will show only JFIF and image data. That is a normal result for an exported or processed image. A file with several APP segments has more to examine. The presence of segments does not make their contents true.

### IPTC and XMP in more detail

IPTC began as a news industry standard for captions and credits. The older form is called IIM and uses records and datasets inside an application segment. The modern IPTC Photo Metadata Standard expresses the same concepts as XMP fields. Both forms still appear. A tool that reads only one form may report incomplete results.

XMP is a structured container defined by Adobe. It stores statements in RDF, which is a model for describing resources. Each statement belongs to a namespace. A namespace is a URI that identifies a vocabulary. Dublin Core holds generic fields such as title and creator. The IPTC namespace holds editorial fields. The EXIF namespace holds camera fields. A file may contain fields from several namespaces in one XMP packet.

The flexibility of XMP is useful and risky. A user can add a custom namespace with arbitrary fields. A tool may display those fields without explaining their origin. A researcher should record the namespace of any XMP field used as evidence. A field from an unknown namespace carries less weight than a standard field.

### Why everyday processing changes metadata

Most images are processed before they are published. A messaging app may resize the file. A social platform may re-encode it. An editor may export a flattened version. Each step can drop segments, add new fields, or rewrite dates.

Resizing usually removes EXIF and IPTC because the app writes a new file. Some apps preserve a subset. A platform may keep a copyright field for attribution while removing GPS. This selective behaviour explains why two copies of the same picture can have different metadata. The copy with fewer fields is not necessarily a later or less authentic version.

A screenshot creates a new image from pixels on a screen. It has no capture metadata. It can still be useful evidence of what was displayed, but it cannot support a claim about the original capture. Say that the file is a screenshot. Do not analyse it as if it were a camera original.

### A worked observation example

A student creates a test image with a phone or a camera in a controlled setting. They copy it to a computer. They record the file name, size, and hash before examining metadata. They read the EXIF block and note the model and date. They upload a copy to a test platform and download it again. They compare the two files.

The downloaded copy may have fewer fields. The student records which fields disappeared. They do not assume that the platform acted maliciously. They record the behaviour as an observation. The exercise teaches that metadata is a property of a particular file, not of a scene. A later copy may differ.

The student writes three sentences. The first states the fields in the original. The second states the fields in the copy. The third states what cannot be concluded from either. That short note is a complete metadata finding. A second lesson follows from the same exercise. The hash of the original and the hash of the copy differ because the bytes differ. A matching hash would support integrity of the file, not authenticity of the scene. That distinction belongs in any report that uses images as evidence. Record the hash of the exact file examined so that a later reader knows which version was analysed.

### Source reliability for metadata

Not all metadata sources are equal. A camera writes technical fields automatically. A user writes copyright and description fields manually. A platform writes processing fields automatically. A custom tool can write anything. When a field matters to a conclusion, ask who wrote it and when.

A useful three-level model follows. Automatic camera fields are stronger for technical details because the device produced them. Editorial fields are weaker because a person typed them. Custom or unknown fields are weakest because their origin is unclear. This model is a guide. A camera clock can still be wrong, and an editorial field can still be accurate. State the level and the reason in the notebook.

Corroboration raises confidence in any level. A camera date that matches an event page is stronger than the same date alone. A copyright field that matches an organisation's published licence is stronger than the field alone. Always name the corroborating source. A claim with no named source should stay a lead.

## References

- [ExifTool documentation](https://exiftool.org/) — Phil Harvey. 2026. Accessed 2026-11-27.
- [CIPA standards page](https://www.cipa.jp/std/documents/e.html) — Camera & Imaging Products Association. 2026. Accessed 2026-11-27.
- [IPTC Photo Metadata Standard](https://www.iptc.org/std/photometadata/specification/IPTC-PhotoMetadata) — IPTC. 2026. Accessed 2026-11-27.
- [Adobe XMP documentation](https://www.adobe.com/devnet/xmp.html) — Adobe. 2026. Accessed 2026-11-27.
- [ITU T.81 — JPEG standard](https://www.w3.org/Graphics/JPEG/itu-t81.pdf) — ITU-T. 1992. Accessed 2026-11-27.
- [Pillow documentation](https://pillow.readthedocs.io/) — Python Software Foundation. 2026. Accessed 2026-11-27.
- [RFC 3987 — Internationalized Resource Identifiers](https://www.rfc-editor.org/rfc/rfc3987) — IETF. 2005. Accessed 2026-11-27.
