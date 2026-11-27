---
title: Image Manipulation Indicators
aliases:
  - Photo Editing Indicators
  - Image Forensics Clues
tags:
  - osint
  - image-osint
  - verification
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Image Manipulation Indicators

> [!info]+ Key idea
>
> Manipulation indicators are clues that a picture may have been changed. Clues such as inconsistent shadows, mismatched compression, or confusing metadata raise questions. They do not prove manipulation on their own.

This note explains common indicators, why each one can mislead, and how to report a finding carefully. The examples are synthetic or public. The reader is not asked to investigate private individuals.

## Fundamentals

### Definition and scope

Image manipulation is any change made to a picture after capture. It includes cropping, colour adjustment, copying content from another image, removing content, and adding generated content. Not all manipulation is deceptive. News organisations crop pictures to fit a layout. A phone applies colour correction before saving. The OSINT question is whether a change alters the meaning of a claim.

An indicator is an observable detail that may relate to a change. Examples include a shadow with the wrong direction, a sharp edge inside a soft background, or two timestamps that disagree. Indicators are questions. A conclusion needs corroboration.

### Categories of change

- Global changes affect the whole image: brightness, contrast, colour balance, resizing, and compression.
- Local changes affect a region: cloning a sign, removing a person, or pasting an object.
- Structural changes affect the scene: mirroring an image or combining two exposures.
- Metadata changes affect the recorded description rather than the pixels: a modified date or a removed GPS field.

The categories overlap. A local edit can force a global recompression. A metadata change can travel with an otherwise unedited picture.

### Why indicators matter

Indicators help a researcher decide which questions to ask next. A suspicious shadow suggests checking other photos of the same scene. A mismatched metadata timestamp suggests checking the source page. Without indicators, an assessment has no direction. With indicators, the researcher can test a specific hypothesis.

> [!warning]+ Boundary
>
> Do not use indicators to accuse a person. Report a technical observation and its limits. If the material concerns private individuals, stop unless there is a clear public-interest question and explicit authorisation.

## Technical Internals

### Compression as a source of clues

JPEG compression works on small blocks of pixels. It stores each block with a quality setting. When an editor pastes a region from another JPEG, the pasted block may carry a different compression pattern. The surrounding area may then be compressed again. This can leave visible boundaries in an error-level view, which shows small differences between the image and a predicted version of it.

This method has limits. A camera already processes pixels before saving. A messaging application may recompress the entire file and hide local differences. A screenshot of a manipulated page has a uniform compression history. Analysts therefore use compression clues as one signal among several.

### Lighting, shadows, and reflections

Light follows physical rules. Shadows cast by the same light source should point in a consistent direction. The length of a shadow relates to the height of the object and the angle of the light. Reflections should show the same scene from a mirrored viewpoint.

Checks that often help:

- Compare shadow direction on several objects at similar depth.
- Look at contact points where an object meets the ground.
- Check whether a reflection contains the objects that should be visible.
- Consider perspective before calling a mismatch impossible.

Ordinary explanations are common. Multiple light sources exist. A reflective surface can be curved. A wide-angle lens distorts edges. A picture may be a composite of two moments with similar light. State these alternatives before suggesting manipulation.

### Geometry and perspective

Perspective gives clues about scale and position. Parallel lines converge at a vanishing point. Objects farther away appear smaller. A pasted object may have a different vanishing point from the scene. A mirrored image reverses text and signs.

A practical check is to read signs and text. Text reversed left to right often indicates a mirrored copy. Text with blurred edges inside a sharp scene may indicate a paste. Text recognition can help find candidates, but the original must be read by a person. [[Geolocation-Verification]] explains how signs can also support a place claim.

### Metadata consistency

Metadata describes the file. Useful fields include the camera model, the lens, the date and time, and GPS coordinates. Conflicts between fields raise questions.

| Conflict | Possible ordinary explanation |
|---|---|
| Create Date and Modify Date differ by hours | A timezone setting or a file copy |
| GPS position differs from the visible landmark | A wrong coordinates field or a repost with new metadata |
| Software field names an editing tool | Normal export from a phone or editor |
| No metadata at all | A messaging app or publishing platform stripped it |

A conflict is not proof. [[Timestamp-Analysis-Image]] explains timestamp fields in more detail. [[Metadata-Removal]] explains why absence is normal.

### Synthetic media

Generative systems can create or change pixels. Some leave clues such as unusual textures, inconsistent details at edges, or impossible anatomy. Detection tools trained on known generators can produce a score. The score transfers poorly when the generator, compression, or resolution changes. A high score is a signal to investigate, not a verdict. It is also a moving target, so any model name and version must be recorded with its result.

### A diagnostic flow

The diagram shows how an indicator becomes a limited finding. Each stage adds a check before a conclusion is written.

```mermaid
flowchart TD
  A["Observe a suspicious detail"] --> B["Describe it without interpretation"]
  B --> C["Check file metadata and copy history"]
  C --> D["Compare with other images of the same scene"]
  D --> E["Look for ordinary explanations"]
  E --> F{"Question remains"}
  F -->|Yes| G["Record indicator with low or moderate confidence"]
  F -->|No| H["Record ordinary explanation and close the question"]
```

The key step is the search for ordinary explanations. A researcher who skips it will produce many false alarms. The last two branches show that closing a question is a valid result.

## Verification and Analysis

### From observation to claim

Write the observation first. "The shadow under the sign points left, while the shadow under the pole points right." That is an observation. "The image was edited" is an assessment. The gap between them must be filled with checks and reasons.

Use four labels in the notes.

1. Observed fact: what can be seen or measured.
2. Source claim: what the publisher says about the image.
3. Corroborated finding: what independent sources support.
4. Analytical assessment: the cautious judgment.

### Testing an alternative explanation

For every indicator, list at least two ordinary explanations. A shadow mismatch may come from two light sources. A blur mismatch may come from lens depth of field. A date mismatch may come from timezone settings. Then look for evidence that favours one explanation. This habit is the difference between analysis and suspicion.

### Corroboration by other copies

Find other versions of the same public image through [[Reverse-Image-Search]]. Compare them. If the suspicious detail appears in all copies, it may be part of the original scene. If it appears only in one copy, that copy may have been changed. An earlier copy with a different caption may also explain the claim. Use archived versions of the source page where available; [[Internet-Archive]] covers that method.

### Confidence

Low confidence means one indicator with plausible ordinary explanations. Moderate confidence means several indicators that point the same way and no simple explanation. High confidence in a specific edit requires corroboration such as an earlier unedited copy or a reliable provenance record. Do not claim high confidence in deception from visual clues alone. [[Image-Authenticity]] gives the wider assessment frame.

> [!important]+ An indicator is not a verdict
>
> A technical clue can justify a question. It cannot justify an accusation. State what was observed, what was checked, what remains possible, and how confident the assessment is.

## Practical Implementation

### Prepare a local comparison set

Objective: collect two public copies of the same image and compare their metadata and visible properties.

Prerequisites: two versions of a public image you are authorised to examine, ExifTool, and a local folder. Do not collect private material.

```bash
exiftool -a -u -g1 copy_one.jpg
exiftool -a -u -g1 copy_two.jpg
exiftool copy_one.jpg -diff copy_two.jpg --system:all -e
```

The first two commands list all tags. The third shows differences. Expected output includes tag names with values and a diff view using `<` and `>` markers. Common errors: file paths with spaces need quotes; an unsupported file type may produce a warning. Limits: ExifTool reports metadata, not pixel history. A clean diff does not prove that pixels are unchanged.

Compute hashes so the copies can be identified later:

```bash
sha256sum copy_one.jpg copy_two.jpg
```

On Windows PowerShell:

```powershell
Get-FileHash -Algorithm SHA256 -Path .\copy_one.jpg, .\copy_two.jpg
```

Expected output is a hash for each file. Code validation is NOT_TESTED in this environment.

### Crop and zoom with a local script

Objective: enlarge a selected region so a detail can be inspected without changing the original file.

Dependencies: Python 3.11 or newer and Pillow. Install with `python -m pip install Pillow`.

```python
from PIL import Image

source = "copy_one.jpg"
with Image.open(source) as img:
    width, height = img.size
    # Crop the upper middle quarter of the picture.
    box = (width // 4, 0, width * 3 // 4, height // 2)
    region = img.crop(box)
    region = region.resize((region.width * 3, region.height * 3))
    region.save("detail_view.png")

print("wrote detail_view.png")
```

`crop` selects a rectangle. `resize` enlarges it for viewing. The original file is never written. Input is one local image. Output is a new PNG file. Limits: enlargement cannot create detail that is not present. It can make compression blocks easier to see. Code validation is NOT_TESTED.

### Record the indicator

Write a short record for each clue:

- A short description of the detail.
- The file hash of the copy examined.
- The tool or method used.
- Two ordinary explanations.
- What evidence would settle the question.
- Confidence and the reason for it.

[[Source-Documentation]] and [[Evidence-Preservation-OSINT]] explain the record format and hashing in more depth.

## Advanced Practice

### Multi-source workflows

Combine indicator work with visual search, metadata, and place checks. A shadow clue can be tested against other photos of the same landmark. A sign can be checked with [[Public-Landmark-ID]] and [[OpenStreetMap-OSINT]]. A date clue can be checked with [[Timestamp-Analysis-Image]] and an archive of the source. A correlation table then maps each question to evidence. Disagreement is recorded.

### Automation limits

Scripts can flag missing metadata, list date fields, and compare hashes. They cannot interpret a scene. Automated manipulation detectors produce scores that depend on training data and file handling. Keep model names, versions, and settings in the record. Do not batch-upload images to external detectors without permission. Respect service terms and rate limits.

### Operational security and privacy

Local analysis is the safest default. If a public image contains people who are not the subject of a public-interest question, do not enlarge faces or infer personal details. Use a dedicated research profile for any web search. Keep research accounts separate from personal accounts. [[Operational-Security-OSINT]] and [[Privacy-Protection-OSINT]] give the full practice.

### Enterprise self-audit

An organisation can inspect its own published images for accidental changes. Check that cropped versions still include required context. Check that metadata does not reveal internal names. Keep master files with hashes. This is defensive work with clear ownership.

### Common research findings

Two findings appear often in practice. First, most public images have no metadata because platforms remove it. Second, most apparent manipulation clues have ordinary explanations once other copies are found. These findings are reasons for caution, not reasons to skip the checks.

## Background: Approaches to Image Forensics

Image forensics developed in response to cheap digital editing. Early work focused on file structure and compression. Later work added physical reasoning about light and geometry. Recent work studies synthetic media. Each approach covers a different kind of change and each has a failure mode.

File-structure methods look at headers, metadata, and embedded structures. They can show that a file was written by an editor, but not that the scene is false. Compression methods look for pasted blocks. They can be defeated by full recompression. Physical methods look at shadows and reflections. They can be defeated by multiple light sources or unusual surfaces. Synthetic-media detectors produce scores that depend on training data. None of these methods is a final authority.

## Worked Example: A Synthetic Composite

Objective: practise indicator language on an image you create.

1. Create a simple scene with two shadows pointing in different directions.
2. Add a caption with a date.
3. Write a metadata date that differs from the caption.
4. View the image and list visible clues without interpretation.
5. Read metadata and write the exact field values.
6. List two ordinary explanations for each clue.
7. Write one finding about the conflict and one about the limits.
8. Record that the inconsistency was deliberately introduced.

The known answer in this exercise does not change the reporting form. The reader still writes observation, source claim, corroboration, and assessment. [[Image-Inconsistency-Lab]] gives the full lab procedure.

## Indicator Checklist

| Check | What to write | Ordinary explanation |
|---|---|---|
| Shadow direction | Direction for each object | Two light sources |
| Contact point | Whether objects meet the ground | Lens distortion |
| Reflection | Objects that should appear | Curved surface |
| Text edges | Sharp or blurred relative to scene | Depth of field |
| Date fields | Exact values for each field | Timezone or file copy |
| Compression blocks | Where boundaries appear | Platform recompression |
| Metadata absence | Which groups are missing | Publishing platform stripped it |

A checklist keeps the work consistent. It also prevents one dramatic clue from dominating the assessment. For each row, write both the observation and the ordinary explanation before drawing a conclusion.

## Deeper Notes on Synthetic Media Scores

A detection score is a model output. It depends on the generator, the resolution, the compression, and the training set. A score near a threshold is weak evidence. A high score still needs corroboration. Record the model name, version, and settings if a score is used. Do not publish a score as a percentage of truth.

The safest use of a detector is triage. It tells the researcher which images deserve more attention. It does not tell the researcher what to conclude. [[Image-Authenticity]] gives the wider frame.

## Self-Check Questions

1. Which indicator did you observe first?
2. What ordinary explanations did you list?
3. Why is a date conflict not proof of deception?
4. How did recompression affect your interpretation?
5. What did a detection score add, if used?
6. Why did you preserve the original file?
7. How did you state confidence?


## Additional Notes and Practice

The phrase "signs of editing" is too broad for a report. Replace it with a precise observation. A shadow direction is an observation. A mismatched compression pattern is an observation. A date field is an observation. Each one should be followed by the question it raises and the ordinary explanations that could answer it. This structure keeps the report from sliding into allegation.

One useful exercise is to reverse the order of analysis. Start with the conclusion "this picture is fake" and list what evidence would be required to support it. Most researchers find that the list is longer than the evidence they have. This is a good check on confidence. It also shows why low and moderate confidence are normal outcomes. [[Confidence-Levels]] explains the scale.

Compression clues deserve a specific warning. A tool that visualises error levels can produce striking patterns. Those patterns can come from a camera's own processing or from a social platform's recompression. A striking image is not a strong finding. Record the file history you know before interpreting the pattern. [[Metadata-Comparison-Lab]] shows how much a simple conversion can change a file.

Practice task: create two synthetic images, one with an intentional inconsistency and one without. Ask a classmate to list indicators without knowing which is which. Compare the lists. Discuss which indicators produced false alarms and which were genuinely useful. This exercise teaches that an indicator is a prompt for further work, not a verdict.


## Closing Practice Notes

An indicator is a question with a shape. A shadow, a blur, a date field, or a compression boundary all become useful only when the researcher writes what would settle the question. Without that second sentence, an indicator is just a suspicion. Write both sentences for every clue. This is the simplest way to keep a report honest.

Two kinds of error appear often. The first is overreading a single clue. The second is underreading a combination of weak clues. Three modest inconsistencies that point the same way can justify further work, even when each one has an ordinary explanation. Record the combination and the reasons, then choose a confidence word. [[Confidence-Levels]] gives the scale.

Use other copies to test a clue. A detail that appears in all public copies is probably part of the shared source. A detail that appears only in one copy may have been added there. [[Reverse-Image-Search]] finds the copies. [[Internet-Archive]] can show an earlier state of the page. Both are source work, not pixel work.

| Clue | Settling check | Possible result |
|---|---|---|
| Date conflict | Compare copies and archive | Older copy explains it |
| Shadow mismatch | Compare other photos of scene | Second light source |
| Compression boundary | Compare full-size file | Platform recompression |
| Mirror text | Search both orientations | Mirrored repost |

Practice task: fill the table for a synthetic image you create. Add one row where the check was not possible. Write a short assessment with a confidence word. [[Image-Inconsistency-Lab]] gives the full exercise.


## Common Mistakes

- Calling an indicator proof of editing.
- Ignoring multiple light sources and lens effects.
- Treating stripped metadata as suspicious by default.
- Trusting a detection score without recording the model version.
- Comparing a thumbnail with a full-size file and blaming the publisher.
- Reporting a conclusion before listing ordinary explanations.

## Key Takeaways

1. Indicators raise questions; they do not settle them.
2. Check pixels, metadata, and other copies together.
3. List ordinary explanations before assessing manipulation.
4. Preserve files and record hashes before analysis.
5. Report confidence in plain words with clear limits.

## References

- [ExifTool documentation](https://exiftool.org/) — Phil Harvey. Accessed 2026-11-27.
- [Pillow documentation](https://pillow.readthedocs.io/) — Pillow contributors. Accessed 2026-11-27.
- [C2PA specifications](https://c2pa.org/specifications/) — Coalition for Content Provenance and Authenticity. Accessed 2026-11-27.
- [NIST Media Forensics resources](https://www.nist.gov/programs-projects/media-forensics) — NIST. Accessed 2026-11-27.
- [OpenCV documentation](https://docs.opencv.org/4.x/) — OpenCV team. Accessed 2026-11-27.
- [TinEye Reverse Image Search](https://tineye.com/) — TinEye. Accessed 2026-11-27.
- [RFC 3912 — WHOIS Protocol Specification](https://www.rfc-editor.org/rfc/rfc3912) — IETF. Accessed 2026-11-27.
