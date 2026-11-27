---
title: "Screenshots in OSINT"
aliases:
  - Screenshots (OSINT)
  - Capturing Pages as Evidence
tags:
  - osint
  - reporting
  - evidence
  - screenshots
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Screenshots in OSINT

> [!info]+ Key idea
>
> A screenshot is evidence of what a screen showed at a moment, not proof that the underlying source was honest. Keep the original image unchanged, record the URL and UTC time beside it, and hash the file so a reviewer can trust the copy.

This note explains how to capture, record, and interpret screenshots in open-source work. It builds on [[Evidence-Records]] and links to [[URL-and-Timestamp-Records]], [[Hashing-Collected-Files]], and [[Image-Authenticity]]. Examples use owned pages and synthetic data. No private person is identified.

Screenshots are the most common evidence artefact in beginner reports. They are also the most misused. A cropped image with no URL or time proves very little. A complete capture with a record beside it is checkable.

## Fundamentals

### What a screenshot proves

A screenshot proves that a display showed certain content at a point in time. That is a narrow but useful claim. It does not prove that the page was accurate, that it was created on the date it displays, or that it is still available.

Think of a screenshot as a photograph of a window. It captures a view, not the whole building. The report must say what the view covered and what it left out. See [[Image-Authenticity]] for the broader problem.

### When to use a screenshot

Use a screenshot when the visual layout matters. Examples include a search result page, a social post with visible reactions, a chart, a registration page with a visible date, or an error message. A screenshot is less useful for content that can be stored as text, such as a DNS answer, because text is easier to search and compare.

For text-only material, save the raw response and record the URL. Use a screenshot as a supporting view, not as the only copy. See [[Source-Documentation-Reporting]].

### What a useful capture includes

A useful capture includes four things in the frame.

1. The full browser address bar, so the URL is visible.
2. The page title or a clear heading, so the reader knows which page it is.
3. The relevant content, with enough surrounding context to show where it appeared.
4. A visible clock or a recorded timestamp beside the file, so the time is not lost.

If the content is below the fold, capture the full page or use several frames and number them in order. A single partial view can mislead.

### A small example

You own a lab status page. You capture the full page with the address bar visible. In the evidence record you write the raw URL, the final URL, the observed UTC with an offset, the browser and version, and the digest of the PNG file. You then write a finding: "The lab page displayed this text at this time." That is an observed fact about a view. You do not claim the service was actually available.

## Technical Internals

### What happens in a capture

A screenshot is a raster image produced by the operating system or browser. It records pixels, not the underlying document. A full-page capture works by stitching several renders, which can duplicate headers or miss lazy-loaded content. Knowing this helps you read the result critically.

Some tools also save the page source or a web archive file beside the image. Keep those files. They are stronger primary artifacts because they contain structured content. See [[Cached-Content]] and [[Archived-Content]].

### Image formats and metadata

PNG is a good default for text because it is lossless. JPEG is smaller but can blur small text. Both can carry metadata. Your browser or tool may insert a creation time or software tag. That metadata is a claim about the capture, not proof of the page content. Read it with [[ExifTool-Tool]] if it matters, and record it separately. See [[EXIF]] and [[Metadata-Leakage-OSINT]].

### Hashing and file naming

Hash the original image at capture time and record the digest. Give the file a stable name that includes the evidence ID and the UTC date, for example `EV-004_2026-11-27_status.png`. Keep annotations in a separate file so the original stays untouched. See [[Hashing-Collected-Files]].

### Annotation without alteration

An annotated copy can highlight the relevant line. Make it a derivative, never a replacement. Store the original and the annotated copy side by side and label them. In the report, cite the original evidence ID and note that the annotated copy is a view of it.

### The capture flow

```mermaid
flowchart TD
  A["Set up research profile"] --> B["Open authorised page"]
  B --> C["Record raw and final URL"]
  C --> D["Record observed UTC"]
  D --> E["Capture full page with address bar"]
  E --> F["Save original image"]
  F --> G["Compute digest"]
  G --> H["Make derivative only if needed"]
  H --> I["Cite evidence ID in finding"]
```

The flow puts recording before capture and hashing after saving. A reviewer can reproduce the view or at least understand why the view cannot be reproduced.

## Verification and Analysis

### Classifying a screenshot

Apply the five evidence classes.

- An observed fact is what the image shows, recorded with a URL and time.
- A source claim is the statement displayed on the page.
- A corroborated finding requires an independent source supporting the same statement.
- An analytical assessment interprets the display with a confidence level.
- An unverified assumption would be a guess about who created the page or why.

A screenshot of a claim is not corroboration of the claim. One page saying something is one source. Another page copying the same text is not independent. See [[Corroboration-Reporting]] and [[False-Information-and-Disinformation]].

### Detecting a misleading capture

Ask five questions about any screenshot, including your own.

1. Is the address bar visible and complete?
2. Could this be a crop from a larger page that changes the meaning?
3. Is a date on the page the publication date or the display date?
4. Could this be a cached or archived view rather than the live page?
5. Does the image contain a timestamp, and does it match the evidence record?

A mismatched timestamp is a warning sign. It may be a device clock error or a deliberate edit. Record the discrepancy. See [[Image-Manipulation-Indicators]].

### Corroborating a captured view

Corroborate the underlying claim, not the pixels. If a page states a date, find a second independent source for that date. If a page shows a chart, find the raw data. The screenshot records the view; corroboration comes from elsewhere. See [[Source-Reliability-Reporting]].

### Limitations to state

State that the capture shows a view at a time. State whether it was full page or partial. State whether the page was live, cached, or archived. State that layout can change between devices. These limits keep the finding honest even when the image looks convincing. See [[Limitations-Reporting]].

## Practical Implementation

### Organise and hash captures

Objective: create a small register for screenshots with digests.

Dependencies: Python 3.11 or newer, standard library only. This example reads local files only and contacts no network service.

```python
from dataclasses import dataclass, asdict
from datetime import datetime, timezone
import hashlib
import json
from pathlib import Path

def sha256_file(path: Path) -> str:
    h = hashlib.sha256()
    with path.open("rb") as handle:
        for chunk in iter(lambda: handle.read(65536), b""):
            h.update(chunk)
    return h.hexdigest()

@dataclass
class Capture:
    evidence_id: str
    raw_url: str
    final_url: str
    observed_utc: str
    file_name: str
    digest: str
    view: str

work = Path.home() / "osint-lab" / "evidence" / "screenshots"
work.mkdir(parents=True, exist_ok=True)
sample = work / "EV-004_2026-11-27_status.png"
sample.write_bytes(b"synthetic placeholder bytes for lab capture")

record = Capture(
    evidence_id="EV-004",
    raw_url="https://osint-lab.example/status?view=full",
    final_url="https://osint-lab.example/status?view=full",
    observed_utc=datetime(2026, 11, 27, 13, 0, tzinfo=timezone.utc).isoformat(),
    file_name=sample.name,
    digest=sha256_file(sample),
    view="full page with address bar",
)
print(json.dumps(asdict(record), indent=2, sort_keys=True))
```

Key functions: `sha256_file` reads in chunks, `mkdir` creates the lab folder, and `json.dumps` writes a stable record. The sample content is synthetic placeholder bytes, so nothing is captured from a real page. Code validation for this example is NOT_TESTED in this environment.

Common errors: hashing an annotated copy instead of the original, and recording an observed time without a zone. Limit: this code does not take screenshots. It only registers files that you captured.

### Add an annotation as a derivative

Objective: produce a labelled copy without changing the original.

Dependencies: Pillow, an optional third-party library. Install with `python -m pip install Pillow` inside the research virtual environment.

```python
from PIL import Image, ImageDraw

original = Image.open(sample).convert("RGB")
annotated = original.copy()
draw = ImageDraw.Draw(annotated)
draw.text((10, 10), "EV-004 cropped view marker", fill=(255, 0, 0))
annotated.save(work / "EV-004_annotated.png")
print("original digest:", sha256_file(sample))
print("derivative digest:", sha256_file(work / "EV-004_annotated.png"))
```

The original is opened and converted only in memory, then copied. The text is drawn on the copy. Both digests are printed so the report can show that the files differ. If Pillow is not installed, skip this step rather than editing the original with another tool.

### Verify an original later

```python
print("MATCH" if sha256_file(sample) == record.digest else "CHANGED")
```

A CHANGED result means the file no longer matches the record. Investigate before using it. Do not overwrite the digest silently.

## Advanced Practice

### Full-page capture and screen recording

For long pages, a full-page capture helps, but stitching can distort fixed headers. Take several numbered frames instead and describe the order. For dynamic content such as a video or a changing counter, a screen recording is better. Record the start and end times, keep the original video, and hash it. A recording is still a view of a display, not proof of the source's accuracy.

### Capturing the page source too

Where terms allow, save the page source or a printed-to-PDF copy beside the screenshot. Structured content is searchable and can be hashed. Keep it as a separate evidence record with the same URL and time. Cite both. The screenshot shows layout; the source shows text.

### Visual search and reverse image checks

A screenshot may be reused elsewhere. Reverse image tools can find copies, but a match is an indicator, not proof of origin. Record the tool, the date, and the result as a separate source record. See [[Reverse-Image-Search]] and [[Google-Lens]].

### Automation limits

Automated screenshot tools are convenient but fragile. Pages load at different speeds, and content may not be ready. Always review the image before citing it. Bulk capture can violate terms and rate limits. Keep volume small and log each capture. See [[Search-Automation-Limits]].

### Operational security and privacy

A screenshot can contain your own account name, cookies, or notifications. Review the frame before saving and crop or redact a derivative if needed, while keeping the original restricted. Do not capture pages while signed into a personal account. Use a dedicated research profile. See [[Browser-Isolation]], [[Account-Separation]], and [[Investigator-OPSEC]].

### Enterprise self-audit

An organisation can capture its own public pages on a schedule, hash them, and compare digests over time. This shows drift without touching another party's systems. Store captures under the retention rule and restrict access. See [[Data-Retention-OSINT]].

### A worked capture and review sequence

A concrete sequence shows how the rules apply. The target is a page the student owns. The purpose is to record what the page displayed on a given day. The student opens the research profile and confirms no personal account is signed in. They open the exact URL, including the query string, and wait for the page to finish loading. They copy the address from the bar and note the final address if a redirect occurred. They record the observed UTC with a zone. See [[URL-and-Timestamp-Records]].

The capture includes the address bar and the page title. The relevant text is in the middle of a long page, so the student takes a full-page capture and then a second close view of the relevant section. The two files get separate evidence IDs. The full view shows context; the close view shows detail. Neither replaces the other. The student writes in the record which view is which. See [[Evidence-Records]].

The original PNG files are saved to the restricted folder and hashed. The student then creates an annotated derivative with a box around the relevant line. The derivative gets its own file name and digest. The report cites the original evidence ID and notes that an annotated view exists. See [[Hashing-Collected-Files]].

Before sharing, the student reviews the frames. The address bar is visible. No personal notification appears. The tab strip shows only the research page. ExifTool reports a creation time but no author name. The student decides the creation time is harmless and keeps it in the original, while the shared derivative has metadata removed. See [[Metadata-Leakage-OSINT]].

The finding is written carefully. It says the page displayed the recorded text at the recorded time. It does not say the statement on the page was true. It does not say the page is still available. Both limits appear in the entry. See [[Findings-Writing]].

A second sequence involves a search result page. The layout changes between devices and between accounts. The student records the profile, the sign-in state, and the exact query string. They capture the whole results list, not only the top hit. They state in the finding that this was a view from a signed-out research profile. A reviewer can then judge how much personalisation might have shaped the list. See [[Search-Engine-Privacy]] and [[Search-Engine-Biases]].

A third sequence involves an archived page. The capture shows an archive banner with a capture date. The student labels the source as an archive capture, not the live page. The observed UTC is today; the capture date is different. Both times are recorded. See [[Archived-Content]] and [[Internet-Archive]].

A fourth sequence shows a failure. The student captures a page while still signed into a personal account. The screenshot shows a greeting with their name. They delete the capture and take a new one in the research profile. They write a short note about the mistake because it changed which file was used. That transparency is better than quietly swapping files. See [[Browser-Isolation]] and [[Account-Separation]].

These sequences lead to a rule. Capture for a purpose, record the conditions, and write the finding at the level the image supports. A screenshot is strong evidence of a view. It is weak evidence of a fact about the world. Keeping that sentence in mind prevents most misuse. See [[Image-Authenticity]].

### When a recording is better than a still image

Some content changes during observation. A counter, a live feed, or an animated chart cannot be represented by one frame. A short screen recording is better. Record the start and end times, keep the original video, and hash it. Take one still frame as a convenient view and cite the recording as the primary evidence. A recording still shows a view of a display, so the same limits apply. Apply the capture rules above and use [[Timeline-Creation-OSINT]] for placing the recording in time.

### Final review of captures

Before adding a capture to the report, check six things. The address bar is visible. The page title or a clear heading is visible. The relevant content has enough surrounding context. The observed UTC is recorded beside the file. The original has a digest. Any annotation is a derivative, not the original.

Then check for leaks. Look at the tab strip, the bookmarks bar, and any notification area. Inspect the metadata with ExifTool. If the page is from an archive, label it as a capture. If the page was signed in, say so in the record. Those details tell a reviewer what the view represents. See [[Metadata-Leakage-OSINT]] and [[Browser-Isolation]].

Finally, write the finding at the level the image supports. It proves a view at a time. It does not prove that the underlying statement was true or that the page still exists. See [[Findings-Writing]] and [[Image-Authenticity]].

## Common Mistakes

- Cropping away the address bar.
- Annotating the only copy of an image.
- Treating a screenshot of a claim as corroboration.
- Forgetting to record the observed UTC time.
- Citing a cached view as a live page.
- Capturing while signed into a personal account.
- Including personal notifications in the frame.
- Assuming a date on the page is the publication date.

## Key Takeaways

1. A screenshot proves a view at a time, not the truth of the page.
2. Keep the original unchanged, hash it, and put annotations in a derivative.
3. Record the raw URL, final URL, observed UTC, and view type beside the image.
4. Corroborate the underlying claim with an independent source, not with more crops.
5. Use a research profile so the capture does not expose personal accounts.

## References

- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final) — NIST. Accessed 2026-11-27.
- [RFC 3339 — Date and Time on the Internet: Timestamps](https://www.rfc-editor.org/rfc/rfc3339) — IETF. Accessed 2026-11-27.
- [RFC 3986 — Uniform Resource Identifier (URI): Generic Syntax](https://www.rfc-editor.org/rfc/rfc3986) — IETF. Accessed 2026-11-27.
- [ExifTool](https://exiftool.org/) — Phil Harvey. Accessed 2026-11-27.
- [Python 3 documentation — hashlib](https://docs.python.org/3/library/hashlib.html) — Python Software Foundation. Accessed 2026-11-27.
- [Pillow documentation](https://pillow.readthedocs.io/) — Pillow contributors. Accessed 2026-11-27.
- [Internet Archive](https://archive.org/) — Internet Archive. Accessed 2026-11-27.
- [Google Search Central documentation](https://developers.google.com/search/docs) — Google. Accessed 2026-11-27.
