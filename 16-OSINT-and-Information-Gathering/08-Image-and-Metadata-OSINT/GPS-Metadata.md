---
title: GPS Metadata
aliases:
  - Geotagging Metadata
  - EXIF GPS
tags:
  - osint
  - images
  - geolocation
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# GPS Metadata

> [!info]+ Key idea
>
> EXIF can store latitude, longitude, altitude, and time in a GPS directory. A coordinate is a lead for verification. It is not proof that the photographer stood at that point, and it must never be used to locate a private person.

Many phones and some cameras write location data into images. This is called geotagging. The data is stored in the GPS image file directory of the EXIF block. It can be precise to a few metres, or wrong by kilometres. Understanding how it is written helps a researcher judge its value.

This note uses images you create in a controlled setting. It does not identify or locate private individuals. Any coordinate in an example is synthetic or comes from a reserved documentation context.

## Fundamentals

### What the GPS directory contains

The GPS directory holds fields such as latitude, longitude, altitude, a time stamp, a date, a map datum, and satellite information. Some cameras also record direction of travel or image direction. A phone may record the altitude from a barometer or from GPS. A camera with no GPS receiver writes no GPS directory.

Latitude and longitude are stored as rational numbers. A reference field says whether the latitude is north or south and whether the longitude is east or west. Altitude has a reference field that says whether the value is above or below sea level. The map datum names the coordinate system. Most consumer devices use WGS-84.

### How a device gets a position

A device can obtain a position in several ways.

- Satellite positioning uses signals from navigation satellites. It can be accurate outdoors with a clear sky.
- Assisted positioning uses network data to speed up the first fix. It may use a coarse network location.
- Wi-Fi positioning uses nearby access points. It can be accurate in cities.
- Cell positioning uses the serving tower. It can be very coarse.
- Manual geotagging adds coordinates later, often from a map.

The source is usually not recorded in the EXIF fields. A coordinate may look precise but come from a coarse source. That is one reason a coordinate can mislead.

> [!warning]+ Never use GPS metadata to locate a private person
>
> A coordinate from an image can reveal a home or a workplace. Do not use it to find someone. Do not publish it. Use only images you created or an authorised test set.

```mermaid
flowchart TD
  A["Position source"] --> B["Satellite assisted WiFi or cell"]
  B --> C["Device writes GPS IFD"]
  C --> D["Latitude longitude and altitude"]
  C --> E["Time stamp and date"]
  D --> F["Lead for verification"]
  E --> F
  F --> G["Corroborate with visible landmarks"]
```

The diagram shows the path from a position source to a lead. The final step is corroboration. The source of the position is usually unknown from the file alone.

## Technical Internals

### Latitude and longitude fields

The latitude tag holds three rationals. They represent degrees, minutes, and seconds. The latitude reference tag holds `N` or `S`. The longitude tag holds three rationals in the same format. The longitude reference tag holds `E` or `W`.

A decimal degree value is computed as degrees plus minutes divided by sixty plus seconds divided by three thousand six hundred. A south or west reference makes the result negative. A parser that ignores the reference produces a point in the wrong hemisphere. A parser that assumes degrees and minutes are already decimal produces a point far away.

Altitude is a single rational. The altitude reference is zero for above sea level and one for below sea level. A negative altitude with reference one means below sea level. A missing altitude is normal.

### Time and date fields

The GPS time stamp holds hours, minutes, and seconds as three rationals. It is expressed in Coordinated Universal Time. The GPS date stamp is an ASCII string in the form `YYYY:MM:DD`. The two fields must be combined to form a full time. A file may contain a camera local time in the Exif directory and a UTC time in the GPS directory. They can differ by the timezone offset, or they can conflict because a clock was wrong.

A device with a poor clock may write an incorrect time. A photo taken soon after a device was reset may have a date from the factory default. Check the time against another source before treating it as reliable.

### Map datum and accuracy

The map datum field names the coordinate reference system. WGS-84 is the global system used by satellite navigation. A different datum can shift a coordinate. A conversion between datums is needed when comparing with a map that uses another system. Most public maps accept WGS-84 values directly.

Accuracy depends on conditions. An open sky gives the best result. Tall buildings, canopies, and indoor spaces degrade it. Assisted and network positions can be much less accurate. The EXIF fields do not state the accuracy. A coordinate with six decimal places can still be wrong by hundreds of metres.

### Direction and motion fields

Some devices write image direction, which is the direction the camera pointed. Others write track, which is the direction of motion. A reference field says whether the value is true or magnetic north. Magnetic north changes over time. A value based on magnetic north needs correction before comparison with a map.

These fields are rare in ordinary photos. When present, they can help reconstruct a sequence. They can also be copied or wrong. Record them as claims.

## Verification and Analysis

### What a coordinate proves

A coordinate proves that a file contains a GPS field with those values. It does not prove that the camera was at that point. The field may come from a network estimate. It may have been added later. It may belong to a thumbnail rather than the main image. It may have been copied from another file.

A precise coordinate is not the same as an accurate coordinate. The number of decimal places reflects formatting, not measurement quality. Write the coordinate as observed. Do not round it away in the record. Then state the accuracy as unknown unless you have evidence.

### Why GPS metadata can be missing

A platform may strip GPS fields on upload. A messaging app may re-encode the image. A user may disable location services. A camera may have no GPS receiver. A screenshot has no GPS. A downloaded copy may have been processed. Absence is common and not suspicious.

A file may have GPS in a sidecar rather than embedded. If the sidecar is lost, the coordinate disappears. Keep the original and the sidecar together when provenance matters.

### Why GPS metadata can be modified

A user can edit GPS fields with free tools. An editor may geotag a set of images automatically. A publishing system may rewrite coordinates. A person can copy coordinates from a different photo. All of these are ordinary actions. A modified coordinate is not proof of deception.

Deliberate manipulation also exists. A person can insert a coordinate that supports a false claim. A person can strip GPS and add a new value. The presence of a field does not make it trustworthy. Corroborate before using it.

### Corroboration

Compare the coordinate with visible content. A coastline, a mountain, or a street sign can support or contradict it. Compare with a published caption. Compare with an event location if the image is from a public event. Use a map service to view the point, but do not treat the map as proof of the scene.

Useful cross-checks include the time of day and the direction of shadows, the weather in a public record, and a landmark identified from the image. Each is an independent source. Agreement raises confidence. One strong contradiction should stop a confident claim.

### Confidence and ethics

High confidence requires agreement between the coordinate and at least one independent source. Medium confidence applies to a coordinate from an unprocessed original with a plausible scene. Low confidence applies to a coordinate from a processed file or one with no corroboration.

Never report a coordinate for a private person's home. If a test image happens to contain a real coordinate, treat it as out of scope. Delete it from the notebook. Use synthetic coordinates in all labs.

## Practical Implementation

### Objective

Convert synthetic rational values to decimal degrees and record a synthetic coordinate. No real location is used.

### Dependencies and installation

Use Python 3.11 and the standard library. ExifTool is optional for reading real fields from a test image.

### Converting rational coordinates

```python
def rational_to_float(value):
    numerator, denominator = value
    return numerator / denominator

def dms_to_decimal(dms, ref):
    degrees = rational_to_float(dms[0])
    minutes = rational_to_float(dms[1])
    seconds = rational_to_float(dms[2])
    result = degrees + minutes / 60.0 + seconds / 3600.0
    return -result if ref in ("S", "W") else result

lat = dms_to_decimal(((40, 1), (42, 1), (51, 1)), "N")
lon = dms_to_decimal(((74, 1), (3, 1), (2, 1)), "W")
print(f"{lat:.6f}, {lon:.6f}")
```

The code converts degrees, minutes, and seconds from rational pairs. A south or west reference makes the value negative. The sample values are synthetic. The output is illustrative and the code is labelled NOT_TESTED.

A wrong denominator or a swapped tag produces a large error. Check that the latitude reference was used before accepting the sign. Compare the result with a rough expectation before plotting it.

### Reading GPS tags with ExifTool

```bash
exiftool -a -G1 -s -GPS:all ./synthetic-lab.jpg
```

The command prints all GPS tags with groups. The expected output may be empty for a generated image. That is a valid result. The command is a syntax example and is labelled NOT_TESTED.

### Observation table

| Field | Value | Status |
|---|---|---|
| Latitude reference | N | Synthetic |
| Latitude decimal | computed locally | Derived |
| Longitude reference | W | Synthetic |
| Map datum | not present | Unknown |
| Accuracy | unknown | Not recorded by file |

The table separates synthetic input from derived output. Accuracy stays unknown because the file does not record it. A claim about precision would not be supported.

## Advanced Considerations

### Automation limits

A script can extract coordinates from many images. It cannot judge accuracy. A useful collector stores the raw rationals, the references, and the decimal conversion. It also stores the tool and version. Do not plot a private person's locations. Use a synthetic dataset for practice.

### Researcher privacy and OPSEC

Viewing a coordinate on a public map may reveal your interest to that service. Use a research profile. Do not enter a home address. Do not upload a private image to a geotagging service. Keep research separate from personal accounts.

### Defensive use

A photographer can disable location services when privacy matters. A phone may allow per-app location control. A user can strip GPS fields before publishing. Keep a private original if provenance is needed. Publish a clean copy. Check the published copy after upload because a platform may add its own fields.

### Legal and ethical limits

Location data can be highly sensitive. Do not use EXIF to find where someone lives. Do not publish a coordinate linked to a private person. If the work concerns a public event, keep the claim at the event level. Follow the boundaries in `01-OSINT-Fundamentals/Legal-and-Ethical-Boundaries.md`.

### Connecting to the rest of the domain

GPS metadata is part of [[EXIF]]. It relates to [[Timestamp-Analysis-Image]] because the GPS time must be combined with the GPS date. [[Metadata-Removal]] explains how to strip it. [[Camera-Information]] covers the device fields. Geolocation verification is covered in `08-Image-and-Metadata-OSINT/Geolocation-Verification.md`.

### The GPS tag set

The GPS directory contains a defined set of tags. A few are common. The version tag identifies the GPS standard version. The latitude and longitude tags hold position values. Their reference tags hold direction letters. The altitude tag and its reference hold height. The time stamp and date stamp hold the UTC time. The map datum tag names the coordinate system.

Less common tags include satellites, status, measurement mode, dilution of precision, speed, track, image direction, and destination coordinates. A survey device may write many of them. A phone usually writes only a subset. A researcher should not assume that a missing tag means the device lacks the capability. The device may simply not write it.

The direction tags deserve care. Image direction describes where the camera pointed. Track describes where the device moved. A reference field says whether the value is true north or magnetic north. Magnetic north differs from true north by an angle that changes by location and year. A comparison with a map needs the correct reference.

### Worked conversion and error analysis

A student reads a synthetic latitude reference of `S` with degrees forty, minutes fifteen, and seconds zero. The decimal value is negative forty point two five. A second student forgets the reference and writes positive forty point two five. The two points are more than eighty degrees apart. The error is obvious when the sign is checked.

A different error comes from a mixed-up denominator. If a rational is stored as forty over one and the parser divides one by forty, the result is near zero. A student should check that degrees are the largest component. A rough sanity check prevents a bad coordinate from entering the notebook.

A third error comes from the datum. A coordinate recorded in a local datum may be shifted when plotted on a WGS-84 map. The shift is usually small but can matter for a precise claim. Record the datum field and state whether a conversion was performed. If the field is missing, say that the datum is unknown.

### Why geotagging sources differ

A phone with a clear sky may use satellite positioning. A phone indoors may fall back to Wi-Fi or cell data. A camera with a separate GPS logger may write coordinates from that device. A laptop editor may geotag a folder from a track file. A publishing system may add a city-level location from an upload IP address.

Each source produces a different kind of value. Satellite data can be metre-level. Cell data can be kilometre-level. A city from an upload address is an estimate of the network, not the scene. The EXIF fields rarely say which source was used. A coordinate that looks precise may have a coarse origin.

A geotagging workflow can also attach a cached position. A device may hold the last known fix and write it to a photo taken later elsewhere. This produces a coordinate that is plausible but wrong. Corroborate with visible landmarks before accepting it.

### Common mistakes and corrections

The first mistake is treating decimal places as accuracy. The second is ignoring the reference letters. The third is assuming that the map datum is WGS-84 when the field is absent. The fourth is using a coordinate to locate a private person. The fifth is reporting a coordinate from a processed copy as if it came from the camera.

Correct the first by stating accuracy as unknown. Correct the second with a checked conversion. Correct the third by naming the datum as unknown. Correct the fourth by refusing the inference. Correct the fifth by naming the file version examined. A sixth mistake is plotting a coordinate before checking that the latitude and longitude tags were not swapped. Some tools label them clearly. A raw parser must use the tag numbers.

### Recording a coordinate claim

A notebook entry for a coordinate should contain six fields. Record the raw latitude tag values and the reference. Record the raw longitude tag values and the reference. Record the decimal conversion. Record the altitude and its reference if present. Record the date and UTC time if present. Record the map datum.

Add a seventh field for the accuracy assessment. If no accuracy information exists, write unknown. Add an eighth field for corroboration. Name the independent source that supports or contradicts the point. A coordinate with no corroboration stays a lead.

This structure prevents a common failure. A student may copy a decimal coordinate into a report and lose the reference letters. A later reader cannot tell whether the value was north or south. Keeping the raw values makes the entry reproducible.

### The relationship to timestamp analysis

GPS time is written in UTC. The camera local time in the Exif directory may use a different zone. The two can differ by a whole day near midnight. A student who compares them without accounting for the offset may think the clock is wrong. Check the timezone first.

Some newer files include offset fields that state the local time offset from UTC. Those fields help resolve the difference. When they are absent, the offset must be inferred from context. Infer it cautiously. A wrong assumption about timezone can move an event to the wrong day. State the assumed offset in the notebook so that a later reader can test a different one. A coordinate without corroboration should stay in the lead column. It becomes a finding only when a second source supports it. That boundary protects both the analyst and the subject of the research. It also keeps the report honest, because a lead is written as a lead and not promoted by hope. A final practical check is to compare the coordinate with the visible horizon. A coastline, a ridge line, or a distinctive building can contradict a point quickly. That check uses the image itself as an independent source. It does not require a paid service. Record what the landmark shows and how certain the identification is. If the landmark is not certain, say so. A confident claim about an uncertain landmark is a common error.

## References

- [ExifTool GPS Tag Names](https://exiftool.org/TagNames/GPS.html)

## References

- [ExifTool GPS Tag Names](https://exiftool.org/TagNames/GPS.html) — Phil Harvey. 2026. Accessed 2026-11-27.
- [CIPA standards page](https://www.cipa.jp/std/documents/e.html) — Camera & Imaging Products Association. 2026. Accessed 2026-11-27.
- [Open Geospatial Consortium — WGS 84](https://www.ogc.org/standards/) — OGC. 2026. Accessed 2026-11-27.
- [ITU T.81 — JPEG standard](https://www.w3.org/Graphics/JPEG/itu-t81.pdf) — ITU-T. 1992. Accessed 2026-11-27.
- [Pillow documentation](https://pillow.readthedocs.io/) — Pillow project. 2026. Accessed 2026-11-27.
- [RFC 3629 — UTF-8](https://www.rfc-editor.org/rfc/rfc3629) — IETF. 2003. Accessed 2026-11-27.
