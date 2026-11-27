---
title: OpenStreetMap OSINT
aliases:
  - OSM OSINT
  - OpenStreetMap Verification
tags:
  - osint
  - image-osint
  - geolocation
  - maps
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# OpenStreetMap OSINT

> [!info]+ Key idea
>
> OpenStreetMap is a public, volunteer-built map database. In OSINT it helps check place claims, find named public features, and compare a scene with mapped streets and landmarks. Map data is a source with limits, not an independent proof of a scene.

This note explains how to query public map data, how to interpret it, and how to keep location work within ethical bounds. It uses public places only. It does not locate private homes or individuals.

## Fundamentals

### Definition

OpenStreetMap, often shortened to OSM, is a free geographic database created by volunteers around the world. It records roads, paths, buildings, public amenities, place names, and many other features. The data is published under an open licence.

OSINT uses OSM for three main jobs:

1. Check whether a visible landmark exists at the claimed place.
2. Find named features near a coordinate from image metadata.
3. Compare road layout and street names with a visible scene.

### Why a volunteer map is useful

A volunteer map often contains details that commercial maps omit, such as footpaths, small public squares, and community buildings. It also exposes the raw data through public interfaces. A researcher can query named features directly rather than relying only on a visual map.

The same strength creates a limit. Data quality varies by region. A busy city centre may be mapped in detail while a rural area is sparse. Features can be old. Names can change. [[Geolocation-Verification]] explains how map evidence fits into a wider place assessment.

> [!warning]+ Boundary
>
> Use OSM for public places and public features. Do not use it to find or publish the home address of a private person. Do not combine map data with personal posts to track movements. Respect the licence and attribute the data.

### Key terms

| Term | Plain meaning |
|---|---|
| Node | A point with coordinates, often carrying tags such as a name. |
| Way | A line or closed shape made from nodes, such as a road or a building outline. |
| Tag | A key and value pair that describes a feature. |
| Overpass API | A public interface for querying OSM data with a query language. |
| Reverse geocoding | Finding named features near a coordinate. |
| Attribution | Credit given to the data source as the licence requires. |

## Technical Internals

### How Overpass queries work

The Overpass API accepts a query in a small language. A typical query asks for nodes or ways inside a radius or a bounding box, filtered by a tag. The response is commonly JSON.

A bounding box uses four numbers in this order: south latitude, west longitude, north latitude, east longitude. A radius query uses a centre point and a distance in metres.

A query has three parts in practice:

1. an output statement such as `[out:json]`,
2. a selector such as `node` or `way` with a filter, and
3. an output action such as `out 20;`.

The query language uses semicolons internally. That is a property of Overpass, not of this note's diagrams. Mermaid diagrams in this vault never use semicolons.

### A simple query example

```bash
curl -sS -G 'https://overpass-api.de/api/interpreter' \
  --data-urlencode 'data=[out:json];node(around:200,51.5074,-0.1278)[name];out 20;'
```

The query requests named nodes within 200 metres of a coordinate and limits output to 20 results. Expected output is a JSON object with an `elements` array. Each element may contain coordinates and a `tags` object with a `name` field.

Common errors: a malformed query returns an error message in the response; a timeout means the public server was busy; an empty array means no matching node in that radius. Use one request at a time and follow the service limits documented by the project.

### Parsing the response

```python
import json
import urllib.parse
import urllib.request

query = '[out:json];node(around:200,51.5074,-0.1278)[name];out 20;'
url = "https://overpass-api.de/api/interpreter?" + urllib.parse.urlencode({"data": query})

with urllib.request.urlopen(url, timeout=30) as response:
    data = json.load(response)

for element in data.get("elements", []):
    tags = element.get("tags", {})
    name = tags.get("name", "unnamed feature")
    kind = tags.get("amenity", tags.get("railway", tags.get("tourism", "unspecified")))
    print(f"{name} | {kind} | {element.get('lat')}, {element.get('lon')}")
```

`urlencode` prepares the query for transport. `json.load` parses the response. The loop prints a name, a feature type, and coordinates. Input is a fixed query. Output is a short list of features. Limits: no retry, no pagination, and no check of data freshness. Code validation is NOT_TESTED in this environment.

### Comparing map data with an image

A map does not show the visual appearance of a building. It shows that a named feature exists at a coordinate. The researcher must compare shape, position, and orientation with a reference photo or another public image source. [[Public-Landmark-ID]] explains how to compare unique features. [[Geolocation-Verification]] gives the wider place workflow.

A useful check is relative position. If a station is mapped north of a square, the image should show the square in that direction when the viewpoint is known. If the map and image disagree, record the conflict. The viewpoint may be misread, or the map may be wrong.

### A verification flow

```mermaid
flowchart TD
  A["State the place claim"] --> B["Read image metadata for coordinates"]
  B --> C["List visible named features"]
  C --> D["Query OSM for features near candidate point"]
  D --> E["Compare map layout with the scene"]
  E --> F{"Layout agrees"}
  F -->|Yes| G["Record map evidence with source and date"]
  F -->|No| H["Revise hypothesis or record conflict"]
```

The diagram shows a loop, not a straight line. A failed comparison sends the researcher back to the hypothesis. Keeping failed attempts in the notes shows that alternatives were tested.

## Verification and Analysis

### Four statement types

1. Observed fact: "The Overpass query returned a node named 'Central Station' near the candidate coordinate."
2. Source claim: "The post says the picture shows that station."
3. Corroborated finding: "A public photo shows the same roof shape at the mapped station."
4. Analytical assessment: "The place match is supported, with moderate confidence."

The map result is an observation about map data. It is not a photograph of the scene.

### Reliability and freshness

OSM is strong for the existence of mapped features in well-covered areas. It is weak for exact current appearance and for places with sparse coverage. Check the timestamp of the map object when available. A feature last edited years ago may have changed. Record the query date because data can be updated.

### Independence

A map and a public photo can both derive from the same source. If a tourism page and the map both list a name, they may not be independent. For a strong finding, use sources with different origins: a map, an official page, and an independent photo.

### Attribution and licence

OpenStreetMap data is available under an open licence that requires attribution. Include the attribution in the report when map data is used. Keep the query and the retrieval date so a reviewer can repeat it. [[Source-Documentation]] explains the record format.

> [!important+] Map match is a place indicator
>
> A mapped feature does not prove who was present, when a picture was taken, or what happened there. Identity and event claims need separate evidence and authorisation.

## Practical Implementation

### Prepare a candidate point

Objective: test whether a public landmark is mapped near a coordinate.

Prerequisites: `curl`, a browser, and a candidate coordinate from a public source. Do not use coordinates that point to a private residence.

1. Write the candidate coordinate and its source.
2. Choose a radius appropriate to the claim, such as 200 metres for a station entrance.
3. Run one Overpass query for named nodes.
4. Save the raw JSON response.
5. List the returned names and feature types.
6. Compare with visible signs or structures in the image.
7. Record the query, the time, and the attribution.

Expected output is a JSON file and a short list. Live results are not reproduced here because they depend on current data.

### Use a bounding box when a radius is too small

```bash
curl -sS -G 'https://overpass-api.de/api/interpreter' \
  --data-urlencode 'data=[out:json];way["railway"="station"](51.50,-0.13,51.51,-0.11);out 10;'
```

This query asks for station ways inside a bounding box. It returns up to 10 results. Expected output is JSON with way elements and tags. Common errors: a bounding box with reversed coordinates returns no results; a large box can time out. Limits: the query checks only one tag type.

### Record map evidence

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class MapEvidence:
    query: str
    retrieved_utc: str
    feature_name: str
    feature_type: str
    latitude: float
    longitude: float
    source: str

item = MapEvidence(
    query="node(around:200,51.5074,-0.1278)[name]",
    retrieved_utc="2026-11-27T12:00:00Z",
    feature_name="Synthetic public square",
    feature_type="public amenity",
    latitude=51.5074,
    longitude=-0.1278,
    source="OpenStreetMap contributors, ODbL",
)

print(item)
```

The dataclass stores a repeatable map observation. Output is one record line. Limits: the script does not fetch data and does not verify the feature name. Code validation is NOT_TESTED. The example name is synthetic.

## Advanced Practice

### Multi-source workflows

Combine map queries with visual search, metadata, and archives. [[Reverse-Image-Search]] can find a captioned copy. [[EXIF]] can provide coordinates. [[Internet-Archive]] can show an older page describing the place. A correlation table maps each claim to a source and records conflicts.

### Automation limits

Public Overpass servers have limits on query size and frequency. Use a targeted query, one request at a time, and an official mirror if a project documents one. Do not build a scraper that walks a city. Cache responses with a retrieval time, and refresh only when the question requires it.

### Operational security and privacy

Map queries about public features are low risk. Queries about private addresses are not acceptable. Do not combine OSM data with personal social posts. Use a research profile for web requests. [[Privacy-Protection-OSINT]] explains data minimisation.

### Enterprise self-audit

An organisation can check how its public facilities appear in OSM. Wrong names or missing entrances can be corrected through the project's normal contribution process. This is a useful defensive task and stays within public data.

### Research context

Public-interest research uses maps to ground place claims. Report the query, the retrieval time, and the attribution. [[Visual-Source-Verification]] explains how map evidence fits into a source chain.

## Background and Data Model

OpenStreetMap began as a volunteer effort to create a free map of the world. Contributors add roads, paths, buildings, public amenities, and place names. The data is published under an open licence that requires attribution. For OSINT, the combination of public availability and raw data access is valuable. A researcher can query the database directly instead of reading a rendered map.

The basic objects are nodes, ways, and relations. A node is a point. A way is an ordered list of nodes that can form a line or an area. A relation groups objects, for example a bus route or a boundary. Tags describe objects as key and value pairs. A node with a name tag and an amenity tag may be a public station or a café.

## Worked Example: Checking a Public Square

Objective: test whether a named public square exists near a candidate coordinate.

1. Write the candidate coordinate and its source.
2. Choose a search radius appropriate to the claim. A square entrance may need 100 to 200 metres.
3. Run one Overpass query for named nodes in that radius.
4. Save the raw JSON response.
5. List the returned names and feature types.
6. Compare the names with signs visible in the image.
7. Run a second query for ways with a relevant tag, such as a pedestrian area.
8. Write a table with query, retrieval time, feature, and agreement.
9. State whether the map evidence supports, weakens, or does not affect the claim.

Expected output is one saved response and a short table. Live results are not reproduced here. An empty result is valid and means no matching object was found in that query, not that no square exists.

## Query Patterns

| Goal | Query shape | Limit |
|---|---|---|
| Named points near a coordinate | `node(around:RADIUS,LAT,LON)[name]` | Misses unnamed features |
| Features in a box | `node["amenity"](S,W,N,E)` | Large boxes can time out |
| Ways of a type | `way["railway"="station"](S,W,N,E)` | Depends on contributor tagging |
| A specific name | `node["name"="Exact Name"]` | Spelling variants are missed |
| Features with a partial name | `node["name"~"Station",i]` | Regular expressions are case-sensitive unless marked |

Use one query at a time. Follow the public service limits. Record the exact query string in the source record so another person can repeat it. The Overpass Language Guide documents the syntax. Do not copy a query from an old tutorial without testing it.

## Deeper Notes on Data Quality

Map data quality varies. Dense urban areas often have detailed coverage. Rural areas may have only major roads. A feature may be mapped with an old name. A building may have been demolished. A newly opened station may be missing. Each gap changes what an empty result means.

Check timestamps when the object exposes them. Record the retrieval date even when timestamps are absent. If a claim depends on a precise name, find a second source such as an official transport page. [[Public-Landmark-ID]] explains how to compare a mapped name with a pictured structure.

## Licensing and Attribution

OpenStreetMap data carries an attribution requirement. Include the attribution in any report or figure that uses the data. Keep the query string and time with the figure. If a map image is exported, follow the project's current attribution guidance. Attribution is not decoration. It is part of the source record and lets a reader identify the dataset version in use.

## Automation and Privacy

Public Overpass servers are shared resources. Do not run large or repeated queries. Use a targeted query and an official mirror if one is documented for the task. Cache responses with a retrieval time rather than querying again. Do not query private residences or combine map features with personal posts. [[Privacy-Protection-OSINT]] explains data minimisation.

## Self-Check Questions

1. What object types did your query return?
2. What did an empty result mean in your test?
3. How did you record the query and time?
4. Which adjacent features supported the place claim?
5. Why is a map name not visual confirmation?
6. How did you handle attribution?
7. What second source did you use for an important name?


## Additional Notes and Practice

A map query returns objects that match a filter. It does not return everything near a point. If the filter asks for named nodes, unnamed features are invisible. If the filter asks for one tag, features with different tags are invisible. This is why an empty result must be described with the query. "No named nodes in the 200 metre query" is a precise statement. "Nothing is there" is not.

Coordinates from a camera are a starting point, not a verified location. A device can write a stale position. A repost can carry coordinates added by another tool. A screenshot of a map has coordinates in the scene, not in the file. Compare the coordinate with at least one visible landmark before using it. [[GPS-Metadata]] explains the storage format. [[Geolocation-Verification]] explains the broader check.

Map data changes. A contributor may add a new name or correct an old one. Record the retrieval time and keep the raw response. If a finding depends on a name, check an official source as well. Attribution is part of this record. It identifies the dataset and the licence under which it was used.

Practice task: pick a public square you know and write a query that returns its name. Then change the radius and repeat once. Compare the two result sets. Write one sentence about what the larger radius added and one about why the smaller radius was useful. This shows why query design affects conclusions. [[Tool-Limits-and-API-Costs]] explains why the number of queries should stay small.


## Closing Practice Notes

A map query is a question with a narrow scope. The filter decides what can appear. A query for named nodes cannot return unnamed paths. A query for one tag cannot return a different tag. Write the query next to the result so a reviewer knows what the question was. An empty answer is meaningful only in the context of that question.

Map evidence supports a place claim but does not confirm an appearance. A named square can exist at a coordinate. The image may still show a different square with the same name elsewhere. Two sources with different origins are needed before confidence rises. [[Public-Landmark-ID]] explains how to compare the visible structure with a reference image.

Attribution is part of the evidence record. It identifies the dataset and the licence. Keep it with any exported figure. A map figure without attribution is harder to audit and may breach the licence. [[Source-Documentation]] gives the wider record format.

| Query choice | Effect | Record note |
|---|---|---|
| Small radius | Few, relevant objects | State the radius |
| Large radius | More objects, more noise | State why it was used |
| Name filter | Only named features | State the name or pattern |
| Tag filter | Only one feature class | State the tag |

Practice task: run two queries with different radii against a public square. Write a short comparison that names what each query could and could not show. Add the attribution line. Do not query private addresses. [[Privacy-Protection-OSINT]] explains the boundary.


## Common Mistakes

- Treating a map entry as visual confirmation.
- Ignoring sparse coverage or old map data.
- Using a radius so large that the result is meaningless.
- Forgetting the required attribution.
- Querying a private residence during practice.
- Reporting a place match as an identity claim.

## Key Takeaways

1. OpenStreetMap provides public, queryable geographic data.
2. Overpass queries return features, not photographs.
3. Compare map layout with visible clues before accepting a match.
4. Record the query, time, and attribution.
5. Keep the work on public places and state confidence clearly.

## References

- [OpenStreetMap Overpass API](https://wiki.openstreetmap.org/wiki/Overpass_API) — OpenStreetMap contributors. Accessed 2026-11-27.
- [Overpass API Language Guide](https://wiki.openstreetmap.org/wiki/Overpass_API/Language_Guide) — OpenStreetMap contributors. Accessed 2026-11-27.
- [OpenStreetMap licence and attribution](https://www.openstreetmap.org/copyright) — OpenStreetMap contributors. Accessed 2026-11-27.
- [ExifTool documentation](https://exiftool.org/) — Phil Harvey. Accessed 2026-11-27.
- [Pillow documentation](https://pillow.readthedocs.io/) — Pillow contributors. Accessed 2026-11-27.
- [Search with an image on Google — Google Search Help](https://support.google.com/websearch/answer/1325808) — Google. Accessed 2026-11-27.
- [RFC 3912 — WHOIS Protocol Specification](https://www.rfc-editor.org/rfc/rfc3912) — IETF. Accessed 2026-11-27.
