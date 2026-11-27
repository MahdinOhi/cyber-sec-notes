---
title: Reverse Image Search Lab
aliases:
  - Visual Search Lab
tags:
  - osint
  - image-osint
  - lab
  - visual-search
type: lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Reverse Image Search Lab

> [!info]+ Key idea
>
> This lab searches for copies of a synthetic image you publish yourself. It compares results from several visual services and records each result with a URL and a time. The exercise produces source records, not claims about private people.

## Objective

By the end of this lab, the reader can:

1. publish a synthetic image on a page they control,
2. run the same image through at least two visual search services,
3. classify results as exact, near, or similar matches,
4. record results in a consistent format, and
5. write a short assessment that separates earliest found from absolute origin.

The lab uses owned material and public services. It does not investigate any person.

## Difficulty

Beginner. No programming is required for the main workflow. A short optional Python example is provided for local hashing.

## Prerequisites

- A synthetic image created in an earlier lab, or a new simple diagram.
- A web page you control where the image can be published, such as a personal test site or a temporary documentation page.
- A browser with a dedicated research profile.
- Access to Google Lens, Bing Visual Search, and TinEye through their public interfaces.
- Familiarity with `[[Reverse-Image-Search]]` and `[[Source-Documentation]]`.

## Required Tools

| Tool | Purpose | Status |
|---|---|---|
| Google Lens | Visual search and object leads | Current consumer service |
| Bing Visual Search | Visual search and landmark leads | Current consumer service |
| TinEye | Exact copy tracking | Current commercial service |
| Shell or Python | Compute a file hash | Local |
| Text editor | Record observations | Local |

No API key is needed for the manual workflow. The archived Bing Visual Search API is not used. Check current service terms before any automated work.

## Environment Setup

Prepare a simple diagram with Pillow, or use the image from `[[EXIF-Extraction-Lab]]`.

```python
from PIL import Image, ImageDraw

img = Image.new("RGB", (800, 400), color="white")
draw = ImageDraw.Draw(img)
draw.rectangle((60, 60, 740, 340), outline="black", width=4)
draw.text((120, 140), "OSINT LAB DIAGRAM", fill="black")
draw.text((120, 200), "Synthetic public test image", fill="black")
img.save("visual_lab.png")
print("wrote visual_lab.png")
```

`Image.new` creates a blank image. `ImageDraw.Draw` provides drawing methods. `save` writes a PNG. Input is literal drawing commands. Output is one local file. Limits: the diagram has no natural features, so visual similarity results will be few.

Publish the image on a page you control. Record the exact page address and the publication time. Wait until the page is reachable from the public web. Indexing may take time; a fresh page may not appear in visual search at all.

Compute a hash before uploading:

```bash
sha256sum visual_lab.png
```

On Windows PowerShell:

```powershell
Get-FileHash -Algorithm SHA256 -Path .\visual_lab.png
```

Expected output is a hash and a path. Save it in the record.

## Scope and Authorization

The only image is the synthetic diagram created in this lab. The only page is one the reader controls. The search services are public tools used through their normal interfaces. No private person, private document, or third-party system is investigated.

> [!warning]+ Boundary
>
> Do not search for images of private individuals. Do not upload screenshots that contain personal data, credentials, or internal names. Use a research browser profile, not a personal account. Respect each service's terms and rate limits.

## Procedure

1. Confirm the published page is reachable and record its address.
2. Record the hash of the local image.
3. Run Google Lens with the uploaded file. Record the result groups shown.
4. Open each candidate page from Lens. Record the address, title, date shown, and time of observation.
5. Run Bing Visual Search with the same file. Record the same fields.
6. Run TinEye with the same file. Record the match count shown and the same fields.
7. Classify each result as exact, near, or similar.
8. Note any result that adds a caption or claim not present on the published page.
9. Compare the three result sets. Mark agreement and conflict.
10. Write one assessment using the words "earliest copy found" and a confidence word.

Use a new record for each service. Do not merge results before recording the source of each one.

## Commands and Code

The manual workflow uses browser controls, not shell commands. The Google help page documents upload, drag and drop, paste image address, and right-click Lens in Chrome. Bing's official page documents drag and drop, photo capture, paste, and browse. TinEye documents upload and URL search.

For a repeatable local record, use a small Python structure:

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class SearchObservation:
    service: str
    searched_hash: str
    search_utc: str
    result_url: str
    match_type: str
    page_claim: str

rows = [
    SearchObservation(
        service="Google Lens",
        searched_hash="replace-with-actual-hash",
        search_utc="2026-11-27T12:00:00Z",
        result_url="https://osint-lab.example/gallery",
        match_type="exact",
        page_claim="Public lab gallery",
    )
]

for row in rows:
    print(row)
```

The dataclass fixes the fields. The hash is a placeholder, not a real value. The domain is reserved for documentation. Output is one record line. Limits: the script does not contact any service. Code validation is NOT_TESTED in this environment.

An optional local similarity check uses a difference hash:

```python
from PIL import Image

def dhash(path: str) -> str:
    with Image.open(path) as img:
        gray = img.convert("L").resize((9, 8))
        px = list(gray.getdata())
    bits = []
    for row in range(8):
        for col in range(8):
            bits.append("1" if px[row * 9 + col] > px[row * 9 + col + 1] else "0")
    return f"{int(''.join(bits), 2):016x}"

print(dhash("visual_lab.png"))
```

`convert` makes grayscale. `resize` reduces the image to a small grid. The loop compares neighbouring pixels. Input is one local file. Output is a short hash. Limits: this compares local files only. It cannot find webpages and is not a production matching method. Code validation is NOT_TESTED.

## Expected Output

The reader should produce:

- one hash for the searched file,
- three sets of source records, one per service,
- a match type next to each result,
- a note when a service returned no results,
- a comparison of agreement and conflict between services,
- one short assessment with a confidence word.

Live search results are not reproduced here. They depend on indexing and would be fabricated if invented. An empty result set is a valid result. Record it as "no results observed on this date", not as proof that no copy exists.

## Interpretation

Classify results before interpreting them.

- Exact: the same visible image, even if the file size differs.
- Near: a crop, a slight edit, or a different compression.
- Similar: a different picture that looks related.

Write three categories of statement.

1. Observed fact: "TinEye returned two pages with the same diagram."
2. Source claim: "One page says the diagram was made in 2026."
3. Analytical assessment: "The earliest copy found was the test page, with moderate confidence."

The last statement must include the search date. Index gaps mean an older copy may exist. [[Visual-Source-Verification]] explains how to extend the chain. [[Reverse-Image-Search]] explains why services return different sets.

Common interpretation errors include calling a similar image a copy, treating a repost date as a creation date, and counting many copies as independent corroboration. [[Source-Reliability]] explains independence.

### Recording a No-Result Service

A service that returns no results is not a failed service. It is a service whose index had no match for that input on that day. Record the service name, the search time, the input hash, and the exact message shown. If the interface shows a result count, record zero as a value. If it shows no count, write "no count displayed".

Do not write "the image is unique" or "the image was never published". Those claims require complete knowledge of the web. The service has an incomplete index. [[Reverse-Image-Search]] explains how indexing and matching work. A negative result is a coverage statement, not a history.

### Comparing Result Sets Across Services

Write one table per service before making a combined table. A combined table that loses the service name is hard to audit. Keep a source identifier for each row. Mark agreement when two services return the same page. Mark conflict when only one service returns a page. Conflict is not an error; it reflects different indexes and ranking.

When a page appears in only one service, open it anyway. It may be the most useful lead. A narrow service can find a page that a broad service buries. [[TinEye]] is useful for exact copies. [[Google-Lens]] and [[Bing-Visual-Search]] add different result groups. The combined table should show which service produced each item.

### Extending the Exercise Safely

A safe extension is to publish a slightly cropped version of the diagram on a second page you control and search again. Mark the new results as near matches. Record the crop in the notes. This shows how visual matching handles a changed file.

Another extension is to archive the published page before searching and then compare the archived image with the live one. [[Internet-Archive]] explains the method. Do not repeat searches rapidly or automate them. Public visual search services have terms and rate limits. [[Tool-Limits-and-API-Costs]] explains why request volume must be bounded.


### A Final Comparison Prompt

Before finishing, write one paragraph that compares the most useful lead with the least useful result from your three services. Say what made one useful and the other misleading. Include the match type and the service name. This forces a judgment about relevance rather than a simple count of results. It also creates a short record of the reasoning that can be reviewed later.


### Closing Reflection

Write two final sentences. The first names the most useful lead across the three services. The second names the gap that limits your conclusion. Keeping this reflection short prevents it from replacing the detailed records above. It simply states what the records mean.


### One More Check

Before closing the notebook, confirm that the hash of the uploaded file matches the hash in the record. A service may return results for a different file if a wrong path was selected. A recorded hash makes that error visible.


## Limitations

- Indexing can take days. A newly published page may not appear.
- Each service indexes a different subset of the web.
- A service may return no results even when copies exist.
- Similar results can be unrelated images.
- Interfaces change. Record what was seen on the day, not what an old guide says.
- The local difference hash cannot find pages.
- No private or third-party target was used, so the lab does not test real-world scope decisions.

## Cleanup

1. Keep the source records for the next lab.
2. Delete the published test page if it is no longer needed.
3. Remove any downloaded copies of the image that are not part of the lab.
4. Delete browser downloads created by the search sessions.
5. Close the research profile. Do not use it for personal browsing.
6. Do not delete the local original if the next lab needs it.

## Review Questions

1. Why record a hash before uploading an image?
2. Why can two services return different result sets?
3. What does an empty result set mean?
4. Why is "earliest copy found" better than "original"?
5. How do you distinguish an exact match from a similar image?
6. Why should a repost date not be treated as a creation date?
7. What would raise confidence in your assessment?

## References

- [Search with an image on Google — Google Search Help](https://support.google.com/websearch/answer/1325808) — Google. Accessed 2026-11-27.
- [Bing Visual Search](https://www.bing.com/visualsearch) — Microsoft. Accessed 2026-11-27.
- [TinEye Reverse Image Search](https://tineye.com/) — TinEye. Accessed 2026-11-27.
- [Pillow documentation](https://pillow.readthedocs.io/) — Pillow contributors. Accessed 2026-11-27.
- [ExifTool documentation](https://exiftool.org/) — Phil Harvey. Accessed 2026-11-27.
- [Internet Archive](https://archive.org/) — Internet Archive. Accessed 2026-11-27.
- [RFC 3912 — WHOIS Protocol Specification](https://www.rfc-editor.org/rfc/rfc3912) — IETF. Accessed 2026-11-27.
