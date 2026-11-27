---
title: Image Inconsistency Lab
aliases:
  - Visual Inconsistency Lab
tags:
  - osint
  - image-osint
  - lab
  - verification
type: lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Image Inconsistency Lab

> [!info]+ Key idea
>
> This lab creates a synthetic image with a deliberate inconsistency. The reader finds the conflict between visible content and metadata, then writes a cautious assessment. The aim is to practise describing clues without making accusations.

## Objective

By the end of this lab, the reader can:

1. create a synthetic scene with a known inconsistency,
2. list observed clues before naming a problem,
3. compare visible text with metadata fields,
4. propose at least two ordinary explanations for each clue, and
5. write a finding with a confidence word and limits.

The lab is a controlled exercise. The inconsistency is introduced by the reader, so the answer is known.

## Difficulty

Intermediate. The reader should be comfortable with the previous two labs and with running short Python scripts.

## Prerequisites

- Python 3.11 or newer with Pillow installed.
- ExifTool installed and verified.
- A lab folder for synthetic files.
- Understanding of `[[Image-Manipulation-Indicators]]` and `[[Timestamp-Analysis-Image]]`.

## Required Tools

| Tool | Purpose |
|---|---|
| Python and Pillow | Create a synthetic scene with drawn clues |
| ExifTool | Write and read metadata fields |
| Shell or PowerShell | Compute hashes |
| Text editor | Write the observation record |

No network access is needed after installation. No account is required.

## Environment Setup

Create a synthetic scene with two shadows pointing in different directions and a caption with a date. The inconsistency is deliberate and owned by the reader.

```python
from PIL import Image, ImageDraw

img = Image.new("RGB", (800, 500), color="white")
draw = ImageDraw.Draw(img)

# Ground line.
draw.line((50, 400, 750, 400), fill="black", width=3)

# Two upright poles.
draw.line((200, 250, 200, 400), fill="black", width=6)
draw.line((600, 250, 600, 400), fill="black", width=6)

# Shadow from the left pole points right, shadow from the right pole points left.
draw.line((200, 400, 320, 400), fill="gray", width=10)
draw.line((600, 400, 480, 400), fill="gray", width=10)

draw.text((200, 50), "SYNTHETIC LAB SCENE", fill="black")
draw.text((200, 90), "Caption: public event, 2026-11-27", fill="black")

img.save("inconsistency_scene.png")
print("wrote inconsistency_scene.png")
```

`ImageDraw.Draw` creates drawing methods. `line` draws the ground, the poles, and the two shadows. `text` adds the caption. Input is literal drawing commands. Output is one PNG file. Limits: this is a diagram, not a photograph. It represents a clue type, not a real lighting scene.

Add metadata that conflicts with the caption:

```bash
exiftool -EXIF:Artist='Lab Owner' -EXIF:DateTimeOriginal='2025:06:01 08:00:00' -EXIF:Software='Lab Generator' inconsistency_scene.png
```

Expected result is a file with a visible 2026 caption and a metadata date in 2025. ExifTool may create a backup named `inconsistency_scene.png_original`. Note its presence.

Hash the final file:

```bash
sha256sum inconsistency_scene.png
```

On Windows PowerShell:

```powershell
Get-FileHash -Algorithm SHA256 -Path .\inconsistency_scene.png
```

Expected output is a hash and a path. Save both. Code validation for all commands in this lab is NOT_TESTED in this environment.

## Scope and Authorization

The scene is synthetic and owned by the reader. The inconsistency is intentionally created. No real event, public figure, or private person is involved. No external service is contacted.

> [!warning]+ Boundary
>
> Do not apply this lab's language to real people. A clue in a real image supports a question about the image, not an accusation about a person. Use public-interest material only for real assessments.

## Procedure

1. Confirm the file exists and record its hash.
2. View the image and list visible clues without interpreting them.
3. Read all metadata with ExifTool.
4. Write down the exact caption text and the exact date fields.
5. Identify the conflicting date as an observed fact.
6. List at least two ordinary explanations for the conflict.
7. List at least two ordinary explanations for the shadow directions.
8. Decide which explanations can be tested with the owned file.
9. Write a finding with a confidence word and a list of limits.
10. State clearly that the inconsistency was introduced by the reader.

Do not skip step six. Listing ordinary explanations is what separates analysis from suspicion.

## Commands and Code

List all metadata:

```bash
exiftool -a -u -g1 inconsistency_scene.png
```

Expected output includes a grouped list of tags. The DateTimeOriginal field should show the value written in setup. Software and Artist should also appear if the write succeeded.

Select only the date fields:

```bash
exiftool -FileModifyDate -DateTimeOriginal -CreateDate -ModifyDate inconsistency_scene.png
```

Expected output is a short list. FileModifyDate is a file-system field. DateTimeOriginal is an EXIF field. They describe different things and often differ. Common errors: a field may be absent; a write to an unsupported format may fail. Limits: ExifTool reports stored values. It does not decide which value is correct.

A Python check of visible text and metadata dates:

```python
from PIL import Image, ExifTags

with Image.open("inconsistency_scene.png") as img:
    exif = img.getexif()

for tag_id, value in exif.items():
    name = ExifTags.TAGS.get(tag_id, str(tag_id))
    if "Date" in name or "Time" in name:
        print(f"{name}: {value}")

print("Visible caption was written by the lab script: 2026-11-27")
```

`getexif` returns the EXIF block. The filter prints date and time fields. The final line is a statement written by the lab, not data read from the image. That distinction matters in a report. Input is one local file. Output is a short list. Limits: Pillow reads fewer tags than ExifTool. Code validation is NOT_TESTED.

## Expected Output

The reader should observe:

- a hash for the examined file,
- a visible caption containing 2026-11-27,
- a DateTimeOriginal value containing 2025:06:01,
- a difference between at least two date fields,
- two drawn shadows pointing in different directions,
- a short finding with a confidence word.

No captured terminal output is reproduced here. The reader must generate it locally. The inconsistency is known because the reader created it. A real investigation would not have that advantage.

## Interpretation

Write the observation record in four categories.

1. Observed fact: "The caption contains 2026-11-27. The EXIF DateTimeOriginal field contains 2025:06:01."
2. Source claim: "The caption describes a public event on the 2026 date."
3. Corroborated finding: "None. Only one synthetic file was examined."
4. Analytical assessment: "The file contains conflicting date information introduced by the lab setup; confidence high for the conflict, not for any real event."

For the shadows, write an observation first: "Two drawn shadows point in opposite directions." Then list ordinary explanations for a real photograph: two light sources, a curved reflector, a composite scene, or a drawing. In this lab the explanation is known: the lines were drawn by the script. In real work, that certainty is absent.

Use confidence carefully. High confidence is justified for the conflict because the reader created it. Low confidence would be justified for any claim about a real place or event. [[Image-Authenticity]] explains the wider assessment. [[Image-Manipulation-Indicators]] explains why a visual clue is a question, not a verdict. [[Source-Reliability]] explains why one file is not corroboration.

> [!important]+ Known answer, careful language
>
> Even though the reader knows the inconsistency was intentional, write the finding in the same form used for real work. This builds the habit of separating observation from interpretation.

### Writing About a Known Answer

The lab has a known answer because the reader created the conflict. This is an advantage for learning but a risk for habits. It is tempting to skip the ordinary explanations and write the answer immediately. Do not do that. Write the observation first. Write at least two ordinary explanations. Then say which explanation is correct in this lab and why.

In real work there is no known answer. The analyst has only the file, the sources, and the limits. Practising the full form on a synthetic file builds the habit that transfers. [[Image-Authenticity]] gives the four statement categories used across the domain. [[Image-Manipulation-Indicators]] explains why indicators are questions rather than verdicts.

### From Lab to Real Assessment

A real assessment adds steps that this lab omits. The analyst finds other copies of the public image, checks an archive of the source page, compares landmarks with public maps, and looks for independent reports. Each step can change the interpretation. A date conflict in one file may be explained by an earlier copy with different metadata. A shadow mismatch may be explained by a second light source in the original scene.

Write each additional check as a row in the record. If a check cannot be done, write why. A report that lists missing checks is stronger than one that silently omits them. [[Limitations-Reporting]] in `10-Reporting-and-Operational-Security/` of the wider vault gives the reporting structure; use path text for that module.

### Extending the Exercise Safely

Create a second synthetic image with no inconsistency. Run the same observation process on it. The result should be a finding that says no conflict was observed in the checked fields. This is useful practice because students often expect every exercise to reveal a problem. A clean result is a valid result.

Another extension is to add a provenance-style text field with Pillow and then read it with ExifTool. Note that a self-written text field is not a signed provenance record. It is only a label. [[ExifTool-Tool]] describes what the tool can and cannot read. Keep all work local and synthetic.


### A Final Assessment Prompt

Before finishing, write one paragraph that states what a real investigator could and could not conclude from the same file if the cause were unknown. Separate the file observation from the possible explanations. End with the confidence word you would use and one sentence explaining it. This is the point of the lab. The technical finding is less important than the discipline of writing about it.


### Closing Reflection

Write two final sentences. The first names the strongest observation in your record. The second names the limitation that most reduces confidence. Keep them short. A closing reflection forces a choice about what matters. It also makes the report easier to read for someone who skips to the end.


### One More Check

Before closing the notebook, confirm that the file hash in the record matches the file you analysed. A mismatch means the notes describe a different copy. Fix the record before moving on.


## Limitations

- The scene is a drawing, not a photograph. Real lighting is more complex.
- The conflict was added with ExifTool. A real field conflict can have many causes.
- Only one file was examined. No second copy was available for comparison.
- No visual search or archive was used.
- A hash identifies bytes, not truth.
- The lab does not cover synthetic media detection models.
- The exact tag set depends on the ExifTool version and file format.

## Cleanup

1. Keep the observation record as a writing exercise.
2. Delete the synthetic scene if no longer needed.
3. Delete the `_original` backup after noting that ExifTool created it.
4. Remove downloaded files from earlier labs that are not needed.
5. Do not upload the scene to any public service.
6. Close the terminal. No accounts or cloud resources were created.

## Review Questions

1. Why list visible clues before naming a problem?
2. What is the difference between a caption claim and a metadata value?
3. Give two ordinary explanations for conflicting dates in a real image.
4. Give two ordinary explanations for inconsistent shadows in a real photograph.
5. Why is one file not corroboration?
6. How would you lower or raise confidence in a real assessment?
7. What claim does the file hash support, and what claim does it not support?

## References

- [ExifTool documentation](https://exiftool.org/) — Phil Harvey. Accessed 2026-11-27.
- [Pillow documentation](https://pillow.readthedocs.io/) — Pillow contributors. Accessed 2026-11-27.
- [C2PA specifications](https://c2pa.org/specifications/) — Coalition for Content Provenance and Authenticity. Accessed 2026-11-27.
- [NIST Media Forensics resources](https://www.nist.gov/programs-projects/media-forensics) — NIST. Accessed 2026-11-27.
- [Internet Archive](https://archive.org/) — Internet Archive. Accessed 2026-11-27.
- [RFC 3912 — WHOIS Protocol Specification](https://www.rfc-editor.org/rfc/rfc3912) — IETF. Accessed 2026-11-27.
- [Pillow ImageDraw documentation](https://pillow.readthedocs.io/en/stable/reference/ImageDraw.html) — Pillow contributors. Accessed 2026-11-27.
