---
title: Geolocation Verification
aliases:
  - Photo Geolocation
  - Location Claim Verification
tags:
  - osint
  - image-osint
  - verification
  - geolocation
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Geolocation Verification

> [!info]+ Key idea
>
> Geolocation verification tests a place claim against visible clues, metadata, maps, and independent sources. It produces a supported location assessment with uncertainty. It never identifies or locates private individuals.

This note explains how place claims are checked from public images and public map data. It uses landmarks and public locations only. It does not ask the reader to find where a private person lives.

## Fundamentals

### Definition

Geolocation is the process of estimating where something is. In image OSINT, the question is usually narrow: does this picture show the claimed public place? A broader question, such as "where was this photo taken?", is harder. It requires more clues and more uncertainty.

Verification means testing the claim. A researcher gathers clues from the image, forms a hypothesis, and looks for evidence that could disprove it. A conclusion without a disproof attempt is weak.

### Types of location evidence

| Evidence | Example | Strength |
|---|---|---|
| GPS metadata | Coordinates in EXIF | Strong for camera position if intact, but editable |
| Readable sign | A street name on a public building | Strong when the sign is unique and confirmed on a map |
| Landmark | A public monument or station entrance | Strong when independently matched |
| Road layout | Lane markings and traffic side | Moderate; common across regions |
| Vegetation and terrain | A mountain profile | Moderate; needs a second clue |
| Weather and daylight | A public weather archive | Moderate; supports a date more than a place |
| Language and script | Text on a shop sign | Weak alone; common across regions |

No single clue should close the question. Two or three independent clues that agree produce a better assessment.

> [!warning]+ Boundary
>
> Work with public places, public landmarks, and public events. Do not use geolocation methods to locate a private home, track a person, or reveal someone's movements. A geolocation result is an indicator, not proof of identity or intent.

## Technical Internals

### How coordinates enter a file

A device with a Global Navigation Satellite System receiver, often called GPS, can write coordinates into image metadata. EXIF stores them as degrees, minutes, and seconds with references such as north or west. ExifTool can display these fields. See [[GPS-Metadata]].

Coordinates can be wrong for ordinary reasons. A device may use the last known position. A phone may record the location of a paired camera. A publishing platform may strip the fields. A file may be a screenshot of a map rather than a photograph. Always compare the coordinates with visible landmarks before accepting them.

### Reading the visible scene

A systematic read reduces mistakes.

1. List every readable word, including signs, plates, and shop names.
2. Note script, language, and number format.
3. Identify architecture types: roof shapes, windows, railings, and street furniture.
4. Note traffic patterns: which side of the road vehicles use.
5. Describe the terrain and vegetation.
6. Note the position of the sun or shadows and the likely time of day.
7. Note infrastructure such as tram lines, utility poles, and public transport signs.

Write only what is visible at this stage. Do not name a city yet. Naming too early anchors the analysis and makes later clues fit the guess.

### Map sources and their limits

OpenStreetMap is a public map database built by volunteers. Its Overpass API can query features such as named streets, stations, and public buildings. [[OpenStreetMap-OSINT]] explains the query method. Commercial map services provide street-level imagery in many regions, but coverage varies.

Map data can be old or incomplete. A building may have changed name. A street may have been renamed. A small place may be missing entirely. A match on a map is a hypothesis that still needs visual confirmation.

### A verification flow

The diagram shows the movement from a claim to an assessment. Each step can send the researcher back to an earlier step.

```mermaid
flowchart TD
  A["State the place claim"] --> B["Preserve image and hash it"]
  B --> C["Read metadata for coordinates"]
  C --> D["List visible clues without naming a place"]
  D --> E["Form a hypothesis about the public place"]
  E --> F["Test the hypothesis on maps and public photos"]
  F --> G{"Clues fit"}
  G -->|Yes| H["Write supported assessment with confidence"]
  G -->|No| I["Reject or revise the hypothesis"]
  I --> E
```

The loop matters. A hypothesis that fails a map check must be revised. Keeping the failed hypothesis in the notes is useful. It shows that alternatives were tested.

### Sun, shadow, and time

A shadow can support a time of day and a direction of view. The sun is in the southern sky for much of the northern hemisphere and in the northern sky for much of the southern hemisphere, though this changes with latitude and season. A shadow that contradicts the claimed orientation is a question, not a conclusion. Buildings and reflections can change the apparent direction. Public astronomy tools can compute sun position for a date and place, but they need a reliable date first.

## Verification and Analysis

### Four statement types

Keep the statement types separate in notes.

1. Observed fact: "A sign in the image reads 'Central Station'."
2. Source claim: "The post says this is Central Station in Springtown."
3. Corroborated finding: "Public photos of Springtown station show the same roof shape and sign position."
4. Analytical assessment: "The image probably shows Springtown station, with moderate confidence."

The third statement is the core. Corroboration must come from sources that do not copy each other.

### False positives

A chain café looks like every other chain café. A station sign may name a common station name in several cities. A mountain profile may match a distant ridge. A flag may appear in many regions. These are common false positives. Reduce them by looking for unique details: a combination of sign, architecture, and street layout that rarely occurs together.

### Confidence

High confidence needs a unique landmark plus independent visual confirmation and, if available, consistent coordinates. Moderate confidence needs several agreeing clues with no unique identifier. Low confidence means one or two weak clues. State confidence in words. [[Confidence-Levels]] defines a scale. [[Geolocation-Limitations]] in Module 5 explains why location estimates are uncertain in general.

> [!important]+ Location is not identity
>
> Matching a public place does not identify who took the picture or who was present. A geolocation result supports a place claim only. Identity claims need separate evidence and authorisation.

## Practical Implementation

### Prepare the image and metadata

Objective: extract coordinates from a local public image and note whether they fit the visible scene.

Dependencies: ExifTool, installed from the official distribution.

```bash
exiftool -GPS:all -CreateDate -Model lab_scene.jpg
```

Expected output lists GPS latitude, longitude, and reference fields if present, plus a camera model and a creation date. If no GPS tags exist, ExifTool prints nothing for them. That result is common and must be recorded as absence, not as a contradiction.

Convert a coordinate with Python when the source uses degrees, minutes, and seconds.

```python
def dms_to_decimal(degrees: float, minutes: float, seconds: float, ref: str) -> float:
    value = degrees + minutes / 60 + seconds / 3600
    return -value if ref in ("S", "W") else value

lat = dms_to_decimal(51, 30, 26.0, "N")
lon = dms_to_decimal(0, 7, 39.0, "W")
print(f"{lat:.6f}, {lon:.6f}")
```

The function converts one coordinate. The references N, S, E, and W determine the sign. Input is numeric values from an EXIF record. Output is a decimal coordinate pair. Limits: this does not verify the coordinate or reverse-geocode it. Code validation is NOT_TESTED in this environment.

### Query public map features

Objective: find named public features near a candidate coordinate with the OpenStreetMap Overpass API.

Dependencies: `curl` and network access. Use a single request and respect the service limits documented by OpenStreetMap.

```bash
curl -sS -G 'https://overpass-api.de/api/interpreter' \
  --data-urlencode 'data=[out:json];node(around:200,51.5074,-0.1278)[name];out 20;'
```

The query asks for named nodes within 200 metres of a coordinate and returns up to 20 results in JSON. Expected output is a JSON object with an `elements` array. Each element may contain a `tags` object with a `name` field. A public station or monument name near the point supports the hypothesis. An empty array means no named nodes in that small radius. It does not disprove the place.

Common errors: an invalid query returns an error message in the response; a timeout means the server was busy. Limits: radius in metres depends on the query; volunteer data may be incomplete. Use a second map source for confirmation.

### Visual comparison checklist

Write a comparison table for the claimed place.

| Clue in image | Public source | Agreement | Note |
|---|---|---|---|
| Roof shape | Public photo of the station | Yes | Same ridge and arches |
| Sign position | Street view image | Yes | Above the same entrance |
| Tram lines | Map feature | Partial | Line present, direction unclear |
| GPS metadata | EXIF | Absent | Platform stripped data |

A table makes uncertainty visible. Do not turn "partial" into "yes".

## Advanced Practice

### Multi-source workflows

Combine map data with visual search, archives, and public records. [[Reverse-Image-Search]] may find an older copy with a caption. [[Public-Landmark-ID]] gives a method for matching unique structures. [[Timestamp-Analysis-Image]] helps decide whether the scene and the claimed date fit. [[Internet-Archive]] can show whether a public page once described the place. Each source answers one part of the question.

### Automation limits

Automated reverse geocoding maps coordinates to place names. It returns the nearest known feature, which may be a road rather than the actual subject. It also depends on the same incomplete map data. Do not present a reverse-geocoded name as verified. Keep the query time and the data source in the record because map data changes.

### Operational security and privacy

Do not locate private homes or track individuals. Do not collect images of people at a private address. Use a dedicated research profile for map and search services. Follow the terms of each map provider and respect rate limits. [[Privacy-Protection-OSINT]] covers data minimisation.

### Enterprise self-audit

An organisation can check public photos of its own offices and facilities. The aim is to see which exterior and interior details are visible and whether any sensitive information appears in a sign or a window. This is defensive OSINT with clear ownership. Do not extend the check to the homes of staff.

### Research context

Geolocation assessments often appear in public-interest research about events and public infrastructure. Professional standards ask for source records, explicit confidence, and limits. A finding that cannot be corroborated should stay labelled as an assessment. [[Visual-Source-Verification]] explains how source records support the claim.

## Background: Methods and Their History

Geolocation from images began with visual clues such as signs and architecture. Metadata added a second channel when cameras started recording coordinates. Public maps and street-level imagery added a third. Modern workflows combine all three and treat none as final.

The discipline also learned from failure. Similar station designs, chain stores, and repeated monuments produced many wrong place claims. Analysts now look for unique combinations rather than single clues. They also write confidence in words and keep alternative hypotheses in the notes. [[Geolocation-Limitations]] in Module 5 explains why location estimates are uncertain in general.

## Worked Example: A Claimed Public Station

Objective: test a claimed location for a public station photograph.

1. Write the claim: place, feature, and date if present.
2. Preserve the image and read metadata for coordinates.
3. List visible clues: sign text, roof shape, platform layout, and adjacent buildings.
4. Form one candidate place and one alternative.
5. Query public map features near the candidate coordinate.
6. Compare the map layout with the visible scene.
7. Check an independent public photo from a different publisher.
8. Record agreement and conflict in a table.
9. Write confidence for the place and, separately, for the date.

No filled table is included here. A real exercise needs a real public image and real sources. Keeping an alternative candidate is what makes the test meaningful. If only one hypothesis is considered, the result is confirmation bias.

## Clue Weight Table

| Clue | Weight alone | Weight with a second clue |
|---|---|---|
| GPS metadata | Moderate | High when landmarks agree |
| Unique sign | High | High when confirmed on a map |
| Station design | Low | Moderate with a city clue |
| Road side | Low | Moderate with sign language |
| Vegetation | Low | Moderate with terrain shape |
| Sun direction | Low | Moderate with a date and orientation |

Weights are judgments, not measurements. A unique sign can be wrong if it names a nearby district. GPS metadata can be stale. Record why a clue was promoted or demoted in the assessment.

## Deeper Notes on Time and Orientation

A place claim can hide a time claim. A station may have been renamed. A building may have changed colour. A street may have been pedestrianised. If the image and the map disagree, ask whether they show different years. Archives can show the older state. [[Internet-Archive]] explains how to use them.

Orientation is another source of error. A camera facing north sees a different skyline from one facing south. A shadow can suggest orientation only when the date and approximate time are known. If either is unknown, do not use the shadow to reject a place. Write the uncertainty instead.

## Self-Check Questions

1. What exact place claim did you test?
2. Which clues were unique and which were common?
3. What alternative hypothesis did you consider?
4. How did you treat stale coordinates?
5. Did the map and the image show the same time period?
6. How did you record conflicts?
7. Why is place confidence separate from date confidence?


## Additional Notes and Practice

Place claims often arrive with an implicit time claim. "This is the station where the event happened" combines a place and an event. A researcher should split them before collecting evidence. The place can be tested with landmarks and maps. The event needs a separate source. If the event source is false, a correct place match does not rescue the claim. This split is one of the most useful habits in image verification.

Another common issue is scale. A wide shot can hide the unique detail that a close-up reveals. A close-up can remove the context that gives a landmark meaning. When only one framing is available, write down which kinds of clues are missing. A conclusion drawn from a single framing should carry lower confidence. [[Public-Landmark-ID]] explains how unique features reduce ambiguity.

Weather and daylight are supporting clues, not primary proof. A public weather archive can show that rain occurred in a city on a date. It cannot show that a specific picture was taken in that city on that date. Clouds and light can change over a short distance. Use these clues only after a place is established by stronger evidence, and write them as supporting, not decisive.

Practice task: choose a public landmark near you and write a place claim with a deliberately wrong date. Test the place with signs and map data. Then test the date with any public record you can find. Write two separate confidence statements. This exercise shows that a strong place result and a weak date result can coexist in the same report.


## Closing Practice Notes

A place claim becomes defensible when at least two independent clue families agree. A sign and a map entry are two families. A landmark and an independent public photo are two families. A coordinate alone is one family, and it is editable. Write the families in the record. A reader can then see whether the finding rests on a broad base or a single clue.

The word "probably" belongs in an assessment, not in an observation. Observations describe what was seen. Assessments weigh alternatives. Keep the two in separate paragraphs. When a clue disagrees, do not discard it. Put it in the conflict column and explain how it was weighed. [[Data-Correlation]] explains how to combine observations without hiding disagreement.

Public weather and sun data are supporting channels. They can strengthen a claim after a place is established. They cannot establish a place alone. A weather archive covers a region, and weather can vary within it. A sun position requires a reliable date and orientation. If either is missing, state that the check was not possible.

| Claim type | Best evidence | Weak evidence |
|---|---|---|
| Place | Unique sign plus map confirmation | Vegetation alone |
| Date | Dated primary page | Page layout style |
| Viewpoint | Landmark orientation | Shadow direction alone |
| Event | Independent report | Caption on one repost |

Practice task: write a place assessment with four rows like the table above. Add one alternative hypothesis and the reason it was rejected. State confidence in words. [[Confidence-Levels]] gives the scale used across the vault.


## Common Mistakes

- Naming a place before listing the clues.
- Treating coordinates as proof without a landmark check.
- Using one common chain or station name as a unique match.
- Ignoring that map data can be old or incomplete.
- Turning a partial match into a full match.
- Locating a private residence during practice.
- Reporting identity or intent from a place match.

## Key Takeaways

1. Test a place claim with visible clues, metadata, maps, and independent sources.
2. List clues before naming a place.
3. Check coordinates against the scene; do not trust them alone.
4. Record agreements and conflicts in a table.
5. Keep the work on public places and state confidence in plain words.

## References

- [OpenStreetMap Overpass API](https://wiki.openstreetmap.org/wiki/Overpass_API) — OpenStreetMap contributors. Accessed 2026-11-27.
- [ExifTool documentation](https://exiftool.org/) — Phil Harvey. Accessed 2026-11-27.
- [RFC 7484 — Finding the Authoritative Registration Data (RDAP) Service](https://www.rfc-editor.org/rfc/rfc7484) — IETF. Accessed 2026-11-27.
- [Pillow documentation](https://pillow.readthedocs.io/) — Pillow contributors. Accessed 2026-11-27.
- [Search with an image on Google — Google Search Help](https://support.google.com/websearch/answer/1325808) — Google. Accessed 2026-11-27.
- [Bing Visual Search](https://www.bing.com/visualsearch) — Microsoft. Accessed 2026-11-27.
- [NIST Media Forensics resources](https://www.nist.gov/programs-projects/media-forensics) — NIST. Accessed 2026-11-27.
