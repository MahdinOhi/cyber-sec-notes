---
title: XMP Metadata
aliases:
  - Extensible Metadata Platform
  - XMP Packet
tags:
  - osint
  - images
  - metadata
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# XMP Metadata

> [!info]+ Key idea
>
> XMP is a flexible metadata container that stores structured statements in an image file. It can hold camera data, editorial data, and custom fields. Its flexibility is useful for publishers and risky for investigators because values can conflict or be invented.

XMP stands for Extensible Metadata Platform. Adobe introduced it to give applications a common way to store metadata inside files. XMP uses RDF, a model for describing resources. It can carry standard fields and custom fields. Many cameras, editors, and publishing systems write XMP.

This note uses synthetic images and locally generated values. It does not identify or locate private individuals.

## Fundamentals

### What makes XMP different

EXIF is mainly camera-generated. IPTC is mainly editorial. XMP can hold both kinds of fields and more. It is a container rather than a fixed list. A software vendor can define a namespace and add fields. That is why editing applications often store their details in XMP.

A XMP packet is a block of XML embedded in the file. In a JPEG it usually lives in an APP1 segment with a namespace identifier. A large packet may be split into an extended XMP block across several segments. A parser must recombine those segments before reading the XML.

### Namespaces

A namespace is a URI that identifies a vocabulary. XMP groups properties by namespace.

- Dublin Core holds generic fields such as title, creator, and description.
- The XMP basic namespace holds fields such as rating and label.
- The XMP Media Management namespace holds document identifiers and derived-from links.
- The Photoshop namespace holds editing fields.
- The IPTC namespaces hold editorial fields.
- The EXIF namespace holds camera fields.
- Application namespaces hold fields from tools such as camera raw processors.

A property name is meaningful only inside its namespace. Two namespaces can contain a property with the same local name. Always record the full namespace of a field used as evidence.

> [!note]+ RDF in one sentence
>
> RDF describes statements with a subject, a predicate, and an object. In XMP, the file is the subject, the property is the predicate, and the value is the object.

```mermaid
flowchart TD
  A["Image file"] --> B["XMP APP1 packet"]
  B --> C["RDF XML structure"]
  C --> D["Dublin Core namespace"]
  C --> E["XMP Media Management"]
  C --> F["IPTC namespaces"]
  C --> G["Application namespaces"]
  D --> H["Structured metadata"]
  E --> H
  F --> H
  G --> H
```

The diagram shows one packet containing several namespaces. A tool may display only some of them. Read the full packet when precision matters.

## Technical Internals

### Packet structure

A XMP packet begins with a signature. The XML that follows contains an `x:xmpmeta` element and an RDF description. Properties appear as attributes or child elements. A simple title property belongs to the Dublin Core namespace. A document identifier property belongs to the media management namespace.

Extended XMP is used when the packet is too large for one JPEG segment. A standard packet holds the beginning. An extended packet holds the rest and carries a unique identifier. A parser uses that identifier to match the parts. A file with extended XMP may appear empty to a tool that reads only the first segment.

### Media management fields

The XMP Media Management namespace holds fields that describe the life of a document. DocumentID is a unique identifier for the document. InstanceID identifies a particular version. OriginalDocumentID points to the first version. DerivedFrom points to a source document. ModifyDate records an edit time.

These fields are useful for edit history. A chain of DerivedFrom values can show that an image was produced from another file. That is a lead. The fields are written by software and can be copied. A false chain is possible. Record the values as claims.

### Duplicate values and conflicts

A file may hold the same concept in EXIF, IPTC IIM, and XMP. A date may appear in three places with three values. This happens when an editor updates one form and not the others. It also happens when a tool writes both forms for compatibility.

A tool may choose one value as authoritative. ExifTool, for example, has rules about which group it reports first. A researcher should ask for all groups and record conflicts. A conflict is more informative than a single chosen value. It tells you that the file has a processing history.

### Custom fields

A vendor can define a namespace. A photo editor may store adjustment settings there. A publishing system may store an internal asset identifier. A custom field may be meaningful only inside one organisation. Treat an unknown field as an opaque value. Do not infer a meaning from the name alone.

Custom fields can be useful for correlation. Two files with the same internal asset identifier may come from one system. That is an assessment. The identifier may be a template value. Corroborate before using it.

## Verification and Analysis

### What a XMP value proves

A XMP value proves that a packet contains a statement. It does not prove that the statement is true. The packet may have been written by a camera, an editor, or a script. A media management identifier does not prove that the referenced document exists. A creator field does not prove authorship.

The strongest use of XMP is edit history. A DerivedFrom chain combined with file hashes and a known source can support a claim about versioning. The weakest use is a custom field with an unknown meaning.

### Missing and modified XMP

XMP is often removed by processing. A messaging app may drop it. A social platform may rewrite it. An editor may export without it. A tool that reads only the standard packet will miss extended XMP. Absence is common and not suspicious.

XMP is easy to edit with free tools. A field can be added or changed without touching the pixels. A copyright notice can be copied. A document identifier can be removed. Treat values accordingly.

### Reading conflicts

When fields conflict, list each value with its group and namespace. Then ask which tool wrote each one. A camera date in EXIF and a modify date in XMP can both be correct. They describe different events. A conflict is only a conflict when two fields claim the same concept.

Do not silently pick one. Write the conflict in the notebook. State which field you used and why. If you cannot decide, leave the claim unresolved.

### Confidence and privacy

Use high confidence for a literal field value you observed. Use medium confidence for a claim about edit history when several fields agree. Use low confidence for a meaning inferred from a custom namespace. Never use a people-related field to identify a private person. Keep the report scoped to the file.

## Practical Implementation

### Objective

Write a synthetic XMP packet to a test image and read it back. All values are fictional.

### Dependencies and installation

Install ExifTool. Use a copy of an image you created.

```bash
exiftool -XMP-dc:Title="Synthetic XMP title" \
         -XMP-dc:Creator="Lab Persona" \
         -XMP-xmpMM:DocumentID="lab-document-0001" \
         ./synthetic-lab.jpg
```

The command writes three XMP properties. The values are fictional. The command is labelled NOT_TESTED because it was not executed here. Use a backup if you intend to modify an existing file.

### Reading the packet

```bash
exiftool -a -G1 -s -XMP:all ./synthetic-lab.jpg
```

The command lists all XMP tags with groups. The expected result includes the three written values. The output is illustrative.

```bash
exiftool -XMP:all= ./synthetic-lab.jpg
```

The command removes XMP fields from the file. Use it only on a copy. Removal is covered in [[Metadata-Removal]].

### Parsing with Python

```python
from PIL import Image

img = Image.open("./synthetic-lab.jpg")
xmp = img.info.get("xmp")
print("XMP bytes present:", xmp is not None)
if xmp:
    print("length:", len(xmp))
```

The code checks whether Pillow exposes raw XMP bytes. It does not parse the RDF. The output is illustrative and the code is labelled NOT_TESTED. Use a dedicated XML parser if you need named fields.

### Observation table

| Field | Namespace | Value | Status |
|---|---|---|---|
| Title | Dublin Core | Synthetic XMP title | Written locally |
| Creator | Dublin Core | Lab Persona | Written locally |
| DocumentID | XMP Media Management | lab-document-0001 | Written locally |
| EXIF date conflict | none observed | not present | Unknown |

The table records namespace and status. A real exercise would replace written locally with observed.

## Advanced Considerations

### Automation limits

Bulk XMP parsing needs a real XML library. A regular expression is fragile because XML may be formatted in many ways. Namespaces make element names longer than they appear. A parser must handle extended XMP. Use a maintained library for production work and a synthetic dataset for practice.

### Researcher privacy and OPSEC

XMP can contain internal identifiers. Do not publish a report that exposes another party's asset management fields. Use synthetic values in labs. Do not upload private images to online analysers.

### Defensive use

A publisher can audit XMP before release. Check the creator and rights fields. Remove internal document identifiers if they should not be public. Confirm that EXIF and XMP dates agree. Keep a private original for provenance. Publish a cleaned copy.

### Legal and ethical limits

A rights statement in XMP is a claim. It does not replace a licence agreement. Do not assert ownership from a field alone. Do not use a document identifier to track a private person. Follow the boundaries in `01-OSINT-Fundamentals/Legal-and-Ethical-Boundaries.md`.

### Connecting to the rest of the domain

XMP relates to [[IPTC]] because IPTC fields are expressed in XMP. It relates to [[Timestamp-Analysis-Image]] through modify dates. [[Metadata-Removal]] explains how to strip it. [[ExifTool-OSINT]] covers the tool. [[Image-Metadata-Overview]] provides the file structure background.

### A simplified XMP packet

A simplified packet shows how statements are structured. The following XML is synthetic and is not taken from a real file.

```xml
<x:xmpmeta xmlns:x="adobe:ns:meta/">
  <rdf:RDF xmlns:rdf="http://www.w3.org/1999/02/22-rdf-syntax-ns#">
    <rdf:Description
      xmlns:dc="http://purl.org/dc/elements/1.1/"
      xmlns:xmpMM="http://ns.adobe.com/xap/1.0/mm/"
      dc:title="Synthetic XMP title"
      dc:creator="Lab Persona"
      xmpMM:DocumentID="lab-document-0001"/>
  </rdf:RDF>
</x:xmpmeta>
```

The packet declares namespaces and sets three properties. The `dc` prefix refers to Dublin Core. The `xmpMM` prefix refers to media management. The values are fictional. A real packet may be much longer and may use child elements instead of attributes. A parser must handle both forms.

The namespace URIs are identifiers. They are not web pages that must be fetched. A student should not try to open them as links. They tell a parser which vocabulary a property belongs to.

### Extended XMP in detail

A JPEG APP1 segment has a maximum practical size. When a XMP packet is larger, the first part goes into the standard segment. The remaining data goes into one or more extended segments. Each extended segment carries a 64-byte identifier. The standard packet includes that identifier so a parser can match the parts.

A tool that ignores extended segments will report only the beginning of the packet. It may show a title and miss the edit history. A student who sees a short XMP report should check whether extended XMP exists. ExifTool can report packet size and segment layout with verbose options.

Extended XMP can hold thumbnails and large custom structures. A thumbnail may include its own fields. Those fields describe the thumbnail, not the main image. Record the distinction. Treating a thumbnail property as a main image property is a common error.

### Edit history chains

The media management namespace records document identity. OriginalDocumentID points to the first document. DocumentID identifies the current document. InstanceID identifies a specific save. DerivedFrom names the source of the current version. A chain of these values can describe a sequence of edits.

A chain is a claim written by software. An editor may start a new document and copy the fields. A user may delete a link. A tool may write a new identifier on export. A chain that looks complete may still be incomplete. Corroborate with file hashes and a known source when the chain matters.

A chain is useful for a defensive audit of your own workflow. You can confirm that a published file came from an approved original. It is weaker as evidence about someone else. Do not assert that a person edited an image solely from a DerivedFrom value.

### A worked XMP interpretation

A student creates an image and writes a title, a creator, and a document identifier. They copy the file and edit the copy with a program that updates InstanceID. They read both files. The copy has a new InstanceID and a DerivedFrom value that points to the original identifier. The student records the chain as an observed field set.

They then strip XMP from a third copy. The chain disappears. The student writes that the third copy has no XMP chain. They do not say that no edit history exists. The original still has its fields. The claim stays with the file.

They finally add a custom namespace with a fictional internal identifier. A tool displays it. The student records it as an opaque custom field with no verified meaning. They do not guess what the identifier means. That restraint is the correct analytical behaviour.

### Common mistakes and corrections

The first mistake is treating a property name as self-explanatory. The namespace defines the meaning. The second is ignoring extended XMP. The third is treating a document identifier as proof of authorship. The fourth is using a people-related field to identify a private person. The fifth is assuming that EXIF and XMP dates must agree.

Correct the first by recording the namespace. Correct the second with a tool that reads segments. Correct the third by calling it a software claim. Correct the fourth by refusing the inference. Correct the fifth by listing each date with its group and explaining that they may describe different events. A sixth mistake is treating a namespace URI as a live web link. It is an identifier for a vocabulary, not a page to open.

### XMP in formats other than JPEG

XMP is not limited to JPEG. TIFF files may hold XMP in a dedicated tag. PNG files can carry XMP in an iTXt chunk. PDF documents can hold an XMP metadata stream. RAW files from cameras often include XMP alongside EXIF. A tool that reads one container may not read another.

A sidecar XMP file is a separate file that accompanies an image. RAW workflows often use sidecars so that edits do not alter the original file. If the image is copied without the sidecar, the metadata is lost. A researcher who receives only the image may never see the sidecar. Ask for the complete package when provenance matters.

A file may contain both embedded XMP and a sidecar. They can disagree. The embedded copy may be older. The sidecar may have been updated by a later edit. Record both if both are available. State which one you examined.

### Privacy in XMP fields

XMP can hold more identifying detail than EXIF. It may include a creator contact field, an event name, and a people-in-image list. These fields are typed by people and can be inaccurate. A creator field may be a company rather than an individual. A people field may be a captioning convention rather than a verified identification.

Do not use these fields to identify or locate a private person. When auditing your own files, remove fields you do not need before publishing. Keep the full version in a private archive. Publish a copy with a minimal metadata set. That practice reduces unwanted correlation.

### Tool behaviour and reporting

Different tools report XMP differently. Some show property names without namespaces. Some show raw XML. Some hide custom namespaces. A good report names the tool and the version. It states whether extended XMP was present. It lists the namespaces that contributed to a claim.

A simple comparison exercise is useful. Write the same title in XMP and in IPTC IIM. Read the file with two tools. Note which value each tool reports first. The difference is a reminder that tool output is a presentation choice. Record the underlying groups rather than trusting the first line of output. A careful examiner keeps the raw output as evidence and writes a short human-readable summary beside it. That way a later reader can check the summary against the original fields. It also makes conflicts visible instead of hiding them inside a tool's default view. A final check is to ask which namespace supplied each value used in a conclusion. A standard namespace carries more weight than an unknown custom one. Record that distinction beside the field. A second final habit is to check whether the XMP packet is stored in the image or in a sidecar. The two are not the same artefact. A published image without its sidecar may have lost the fields that mattered. Ask for the complete package when provenance is important. State in the report which copy was examined. That statement prevents a reader from assuming that a missing field was never written. A third habit is to compare XMP fields with EXIF fields before using a date. They may describe different events. A create date in XMP and an original date in EXIF can both be correct. Write each with its group and then decide which one answers the question. That small discipline avoids a false conflict and keeps the timeline honest. It also makes the report readable by someone who did not run the tool.

## References

- [Adobe XMP documentation](https://www.adobe.com/devnet/xmp.html)

## References

- [Adobe XMP documentation](https://www.adobe.com/devnet/xmp.html) — Adobe. 2026. Accessed 2026-11-27.
- [XMP Specification Part 1](https://opensource.adobe.com/dc-acrobat-sdk-docs/standards/xmp/) — Adobe. 2026. Accessed 2026-11-27.
- [W3C RDF 1.1 Concepts](https://www.w3.org/TR/rdf11-concepts/) — W3C. 2014. Accessed 2026-11-27.
- [ExifTool XMP Tag Names](https://exiftool.org/TagNames/XMP.html) — Phil Harvey. 2026. Accessed 2026-11-27.
- [IPTC Photo Metadata Standard](https://www.iptc.org/std/photometadata/specification/IPTC-PhotoMetadata) — IPTC. 2026. Accessed 2026-11-27.
- [Pillow documentation](https://pillow.readthedocs.io/) — Pillow project. 2026. Accessed 2026-11-27.
