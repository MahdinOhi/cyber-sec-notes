---
title: Media Files
aliases:
  - Mobile Photo and Video Forensics
  - Media Artifacts on Mobile Devices
tags:
  - digital-forensics
  - mobile-forensics
  - artifacts
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Module 09
difficulty: intermediate
---

# Media Files

> [!info]+ Key idea
>
> Media files carry evidence both in their bytes and in the databases that index them. An examiner compares the image, its embedded metadata, its thumbnail, and its media database row, because each source answers a different question and none proves who took the picture.

Photographs and videos are common evidence on phones. They can show a place, an object, or an event. They also carry metadata such as camera model, timestamps, and coordinates. Modern devices add thumbnails, derived copies, and cloud placeholders. This note explains how media files are stored and how to interpret them. Related notes in this domain include [[Location-Artifacts]], [[Application-Caches]], and [[Mobile-Cloud-Synchronization]].

## Fundamentals

### Definition and Purpose

A media file is a digital file that contains an image, video, or audio recording. Common formats include JPEG, HEIC, PNG, MP4, and MOV. A media file may contain embedded metadata that describes the device and the conditions of capture.

Media files are created by cameras, downloaded from applications, or received in messages. The operating system indexes them so that gallery applications can show them. That index is a separate artifact.

### Why Media Files Matter

Media evidence can answer several questions. What did a device capture? When was a file created? Does a file contain location coordinates? Was a photograph edited? Was a file downloaded from a message or taken by the camera? The examiner answers these questions from separate sources.

Media evidence is also easy to overstate. An embedded coordinate may be wrong. A timestamp may be from a server. A thumbnail may survive after the original is gone. A photograph may have been received from another person.

### Evolution of Mobile Media Storage

Early camera phones stored a small number of JPEG files in a single folder. There were no derived thumbnails, no cloud sync, and little metadata beyond a timestamp. An examiner could list the files and be reasonably confident that they were taken on that device.

Smartphones added media indexes and background processing. The operating system generated thumbnails for fast gallery scrolling. Applications recompressed images before sending them. Cloud services began to sync entire photo libraries. A single photograph could exist as an original, a thumbnail, a message attachment, a cloud asset, and a placeholder.

The forensic result is that a media file is no longer a single object. It is a family of related artifacts. The examiner groups them by content and source rather than treating each file as independent.

### Key Terms

- EXIF means Exchangeable Image File Format, metadata embedded in images.
- HEIC is a high-efficiency image container used by Apple devices.
- Thumbnail is a small derived image used for previews.
- Media store is a database that indexes media files on Android.
- Photo library database is the iOS index of photographs and videos.
- Live Photo is an Apple format that pairs a still image with a short video.
- Geotag is a coordinate embedded in a file.
- Placeholder is a cloud reference with little or no local content.
- Transcode is a converted copy of the original media.

### Format Characteristics

| Format | Typical source | Metadata behavior |
|---|---|---|
| JPEG | Camera, messaging, download | Supports EXIF fields |
| HEIC | Apple camera | Uses a container with different metadata handling |
| PNG | Screenshot, download | Limited EXIF support |
| MP4 | Video recording, download | Container metadata and streams |
| MOV | Apple video recording | Container metadata and streams |

The format helps identify origin but does not prove it. A JPEG can be created by an application. A PNG can be downloaded from the web. The examiner combines format with path and index data.

### Media Storage Locations

| Platform | Typical location | Index |
|---|---|---|
| Android camera | Shared media or app-specific media directory | Media store database |
| iOS camera | Photo library asset directories | Photo library database |
| Messaging apps | Application container or shared cache | Application database |
| Social applications | Application cache directories | Application database |
| Cloud sync | Placeholder files or downloaded copies | Sync database |

An examiner checks both file storage and indexes. A file missing from one may appear in the other.

## Technical Internals

### Image and Video Formats

JPEG stores a compressed image and optional metadata segments. HEIC stores an image in a container with different compression. PNG is common for screenshots. MP4 and MOV are containers for video and audio streams.

Screenshots are important because they are created by the operating system rather than the camera. A screenshot may lack EXIF camera data. Its file name and directory often indicate its origin. The examiner records the source application when known.

A Live Photo contains a still image and a short video linked by identifiers. An examiner who exports only the still image loses the video component. The linked files must be collected together.

### Embedded Metadata

EXIF fields may include the camera make and model, the original capture time, a digitized time, a modification time, GPS coordinates, orientation, and exposure settings. Software applications can change or remove these fields. A field value is a claim stored in the file, not a verified fact.

GPS coordinates in EXIF may be written by the camera or added later by an application. A map application may tag a photograph with an estimated location. The examiner identifies the source of a coordinate when possible. A coordinate from an application estimate is weaker than one from a GPS receiver.

Time fields in EXIF may use local time without a timezone. The examiner records that limitation. A photograph with a local time and no offset cannot be placed precisely on a UTC timeline.

### Android MediaStore in Detail

The Android media store exposes media files through a content provider. Rows may include an identifier, a path, a display name, a MIME type, a size, a date added, a date modified, width, height, and latitude and longitude. The values are written by the media scanner.

The media scanner runs when files are added or when storage is mounted. A row may lag behind the file. A file created by an application may not be indexed immediately. A row may remain after a file is deleted. The examiner compares the file set with the index and records differences.

Scoped storage changed where applications can write media. An application may keep media in an app-specific directory that the media store still indexes. A listing of shared folders alone is not complete. The examiner queries the index and lists files separately.

### iOS Photo Library in Detail

iOS stores photos and videos in a library that combines files and a database. The database holds asset records with identifiers, creation values, and references to one or more resource files. A resource may be the original, a thumbnail, or a transcoded version.

A backup may contain the photo library database and resource files under hashed names. The manifest maps them to original paths. A file system extraction from an unlocked device can show the directory structure.

An asset may be marked as synced from iCloud. Its full content may not be present locally. A placeholder asset supports the conclusion that the library references a cloud item. It does not show the image content.

### Thumbnails and Derived Copies

Operating systems and applications generate thumbnails. They may be stored in cache directories or inside databases. A thumbnail can survive after the original file is deleted. A thumbnail supports the conclusion that an image was rendered by the application. It does not prove that a person viewed it.

Derived copies may be resized, compressed, or transcoded. A shared photograph may be recompressed by a messaging application. Its hash will differ from the original. Hash comparison alone will not link them. The examiner compares visual content and metadata with explicit limitations.

### Media Indexes

Android's media store holds rows with a path, title, MIME type, date fields, and dimensions. The underlying file may be in shared storage or an app-specific directory. A row in the index may remain after the file is deleted.

iOS photo library databases hold asset records with identifiers, creation values, and references to resource files. Backup files may be stored under hashed names. The manifest resolves paths. A photo library database may contain entries for cloud assets whose content is not local.

An index row is a record created by the system. It supports the conclusion that the system indexed an asset. It does not prove that the file was captured on that device.

An index may store coordinates separately from the file. A coordinate in an index may be added by a service using nearby Wi-Fi access points. A coordinate in EXIF may be written by the camera. The examiner reads both and states which source supplied each value. A disagreement is an observation, not proof of editing.

### File Names and Directories

Camera applications use predictable naming patterns. A file name may include a date and time or a sequence number. A directory such as DCIM is common on Android. iOS uses asset directories with identifiers rather than descriptive names.

A file name is a weak indicator. Users and applications can rename files. A name with a date may be generated by the device clock, which may be wrong. An examiner reports the name and the path as observed values. The file hash and metadata carry more weight.

### Cloud Placeholders

A cloud photo service may keep only a small placeholder on the device. The placeholder may contain a thumbnail but not full resolution content. A file listing can show that an asset is referenced without showing its content. The examiner records the placeholder state and does not treat it as a complete photograph.

### Deleted Media

A deleted photograph may remain in free space until overwritten. On flash storage, TRIM may clear it quickly. Recovery depends on the file system and the elapsed time. A carved photograph supports the conclusion that matching bytes existed in unallocated space. It does not show when the file was created or deleted.

A deleted row in a media index is separate from the file. The row may be recovered while the file is gone. The file may be recovered while the row is gone. Each source is reported separately.

## Forensic Analysis

### Observable Evidence

Media evidence includes file bytes, file names, paths, hashes, embedded metadata, thumbnails, index rows, and cloud references. Each is an observation with a limit.

A file hash identifies exact bytes. An embedded timestamp is a claim in the file. An index timestamp is a claim in the database. A thumbnail is a derived image.

### Artifact Creation

A camera application writes the file and the index row. A messaging application may write a recompressed copy and its own database row. A sync service may write a placeholder. The writer affects interpretation.

### Editing and Recompression

An image can be edited inside a gallery application. Many editors save a new file and keep the original. A copy may share visual content but have a different hash and different metadata. An examiner groups these by content and records each file separately.

Messaging applications often recompress images. A received image may differ from the sender's original. Its EXIF block may be stripped. A hash match to the original will fail. The examiner reports that the received file is a derived copy. A visual comparison can support a relationship but not byte identity.

### Supported and Unsupported Conclusions

A JPEG file with an EXIF coordinate supports the conclusion that the file contains that coordinate. It does not prove that the device was at the coordinate at the capture time. A media store row with a date supports the conclusion that the index holds that value. It does not prove that a person took the photograph.

Alternative explanations include receive from another person, copy from a backup, cloud sync, and metadata editing. The examiner states them when they cannot be excluded.

### Reliability and Correlation

A hash match between a device file and a backup file is strong evidence that the bytes are identical. A visual match between a thumbnail and an original is weaker. An EXIF camera model is supplied by the file and may be changed. A system index row is structural.

A file system timestamp describes the file's metadata record. It may change when a file is copied, restored, or synced. An embedded EXIF time may describe the capture. A cloud upload time may describe a transfer. The examiner labels each time by its source rather than merging them into one event time.

Correlation improves findings. A file can be compared with its index row, its thumbnail, a message attachment link, and a cloud record. Each source remains separate.

### A Worked Interpretation

Consider a synthetic case. A JPEG file is found in a camera folder. Its EXIF block contains a coordinate and a local time. The media index has a row for the same file with a different date. A thumbnail exists in a cache directory. A cloud export contains an asset with a later timestamp.

Observation one: the file contains a coordinate and a local time. Observation two: the index holds a different date for the path. Observation three: a thumbnail exists. Observation four: the cloud asset has a later time.

Interpretation: the file, index, thumbnail, and cloud asset are related records about the same content. The differences in time may reflect index creation, cloud upload, and timezone handling. The coordinate is a value embedded in the file.

Assumption: the device was at that coordinate when the photograph was taken. This requires support. The file may have been received from another device with the coordinate intact. The EXIF time may have been edited. The examiner reports the coordinate as an embedded value and lists alternatives.

### Video and Audio Specifics

Video files carry metadata such as duration, frame rate, and creation time. A video may contain audio with its own metadata. A Live Photo pairs a still image and a short video, and both must be collected. A video recovered without its companion still image is incomplete.

Voice recordings and audio notes may appear in application containers. Their file names may be generic. The application database usually supplies the meaningful title and timestamp. The examiner reads the database before interpreting the file.

## Practical Implementation

### Lab Environment

Use synthetic images created for training. The following examples use Pillow, a widely used Python imaging library. Install it in a lab virtual environment before use.

### Example: Extracting Synthetic EXIF Metadata

```python
from pathlib import Path
from PIL import Image, ExifTags

source = Path.home() / "mobile-lab" / "media" / "synthetic.jpg"
image = Image.open(source)
exif = image.getexif()

for tag, value in exif.items():
    name = ExifTags.TAGS.get(tag, tag)
    print(f"{name}: {value}")
```

Purpose: the script prints embedded metadata from a synthetic image. Installation: `python -m pip install Pillow` in the lab environment. Expected output: labelled metadata fields such as a model or date. Interpretation: each value is a claim stored in the file. Errors: an unsupported file raises an exception. Limitations: the script does not decode GPS structures or timezones.

Validation status: NOT_TESTED.

### Example: Hashing a Synthetic Media Set

```bash
#!/usr/bin/env bash
# Synthetic media folder only.
set -euo pipefail

folder="$HOME/mobile-lab/media/working"
out="$HOME/mobile-lab/media/derived/media-hashes.sha256"
mkdir -p "$(dirname "$out")"

find "$folder" -type f -print0 | sort -z | xargs -0 sha256sum > "$out"
wc -l "$out"
```

Purpose: the script creates a hash manifest for a media folder. Syntax: `find` lists files, `sort` orders them, and `xargs` passes them to `sha256sum`. Privileges: none. Expected output: a line count equal to the number of files. Interpretation: a manifest supports integrity after collection. It does not prove authenticity. Errors: a folder with no files produces an empty manifest. Limitations: file names are included in the hash output, so renaming changes the manifest.

Validation status: NOT_TESTED.

### Command Notes

The Pillow script prints every EXIF tag it finds. Many tags have no forensic value. The examiner selects relevant fields and records the tag names. A GPS tag may need a second conversion step because coordinates are stored as rationals with references. The script does not perform that conversion.

The Bash script uses `find` and `xargs` with null separators so that spaces in file names do not break the command. `sort -z` orders the list for repeatability. `sha256sum` computes digests. A hash manifest supports integrity after collection. It does not prove that the files were collected correctly in the first place.

A validation exercise uses a synthetic image with known metadata. Run the script and confirm that the known fields appear. Run the manifest twice and confirm that the digests are identical. Record the Pillow version used.

## Advanced Topics and Limitations

### Chain of Custody for Media

Record the file path, hash, size, and collection time for each media file. When a file is exported from a tool, record the tool and version. An exported thumbnail is derived output and must be labelled. Do not overwrite the original with an edited copy.

### Screenshots

A screenshot is created by the operating system at the user's request or by an application. It usually has a distinctive file name and directory. It may lack camera EXIF data. Its file timestamp may reflect when the screen was captured.

A screenshot supports the conclusion that the device rendered the captured content at some time. It does not prove that the content was true. A screenshot of a message may show text that was later edited. A screenshot of a map may show a search result rather than a location. The examiner treats screenshots as representations, not as primary records.

### Cross-Source Correlation

Useful pairs include a media file and its index row, a thumbnail and its original, a message attachment and its file, and a local asset and a cloud record. Each comparison uses hashes where possible and visual comparison where hashes differ.

### Documentation Requirements

A media finding should include the source path, the file hash, the file size, the embedded metadata fields read, the tool and version used to read them, and the index row that matched. A derived thumbnail must be labelled as derived. A cloud asset must be recorded as a separate source.

A coordinate must be recorded with its source. An EXIF coordinate and a media store coordinate may differ. Both are reported. The examiner does not average them or choose one without support.

### Privacy and Legal Boundaries

Media files can contain intimate images of people who did not consent to collection. An examiner must work within authorization. A training exercise must use synthetic images. Do not examine another person's photo library without lawful authority. Cloud assets require the proper legal process. The vault does not provide instructions for unauthorized account access.

### Anti-Forensic Indicators

Indicators include a media index with no files, files with stripped metadata, and many thumbnails with no originals. Each has benign explanations such as cloud offload, application cleanup, or export. The examiner reports observations and alternatives without asserting intent.

### Limits to State

- TRIM may have removed deleted media before collection.
- Cloud placeholders may not contain full content.
- Embedded metadata can be edited or stripped.
- The examples are synthetic and were not executed for this note.

### Final Review Checklist

A media finding should include the file path, hash, size, tool used for metadata, and the metadata fields read. It should include the index row that matched and the accuracy of any coordinate. A thumbnail must be labelled as derived. A cloud asset must be labelled as a separate source.

A file that contains a coordinate is not proof of where a person was. Keep that limit beside the finding.

### Common Student Errors

The first error is treating an embedded EXIF time as a verified capture time. The field can be edited. The second error is comparing a recompressed image by hash and reporting no match. A derived copy will have different bytes. The third error is treating a cloud placeholder as a full image. The placeholder may contain only a thumbnail.

### Closing Note on Evidence Handling

Media is often the most sensitive evidence in a case. Export only what the case requires. Label every derived thumbnail. Keep originals separate from exports. Record the tool and version used for every metadata read. A small, well documented set of images is more useful than a large undocumented export.

### One More Distinction

A file hash and a visual match are different claims. A hash match means identical bytes. A visual match means similar appearance. A recompressed image can satisfy the second and not the first. Use the right claim for the comparison you performed.

### Closing Reflection

Media evidence often feels more powerful than it is. A photograph can show a scene. It cannot show who held the camera. A coordinate can show a place. It cannot show a person. The examiner keeps the observation and the interpretation apart, even when the picture is clear.

### Practice Reminder

Export media only for the needs of the case. Label each export with its source path and hash. Keep original files separate from exports. A derived thumbnail is analytical output and must never be presented as the camera original.

### Final Note on Tool Versions

Metadata readers differ. One tool may decode a tag that another ignores. Record the reader and its version. A negative metadata result is meaningful only if the tool supports the file format and the tag.

### Final Note on Corroboration

A media file gains strength when the same content appears in a device extraction, a backup, and a cloud export. It loses strength when only a cache thumbnail remains. The examiner states which sources hold the content and which hold only a derivative.

### Closing Note on Originals

The original file is the anchor. Every thumbnail, export, and cloud copy is measured against it. Keep the original hash in the case record and refer to it in every media finding.

### Closing Note on Derivatives

Record every derivative. A thumbnail, a recompressed copy, and a transcoded video are separate artifacts. They may support the same content claim, but they are not the original. A report that lists them without labels invites the reader to treat them as camera originals.

### Closing Note on Place

A coordinate in a photograph is a claim stored in a file. It is not a measurement made by the examiner. Report it as a field value and list its possible sources.

### Closing Note on Handling

Use working copies for every metadata read. Some tools rewrite files when they open them. The original hash must match at the end of the examination.

## Summary

Media evidence comes from files, embedded metadata, thumbnails, and indexes. Each source answers a different question. An examiner hashes the originals, reads metadata with documented tools, compares derived copies carefully, and states the limits of coordinates and timestamps.

The strongest media finding is often a hash match between two collections. The weakest is a story about where the subject was. Keep the two kinds of statement apart and the report stays defensible.

## References

- [ExifTool documentation](https://exiftool.org/) — Phil Harvey. Accessed 2026-11-27.
- [Pillow documentation](https://pillow.readthedocs.io/) — Pillow contributors. Accessed 2026-11-27.
- [Apple Developer: Photos framework](https://developer.apple.com/documentation/photos) — Apple. Accessed 2026-11-27.
- [Android Developers: MediaStore](https://developer.android.com/reference/android/provider/MediaStore) — Google. Accessed 2026-11-27.
- [Apple Platform Security](https://support.apple.com/guide/security/welcome/web) — Apple. August 2026 edition. Accessed 2026-11-27.
- [NIST SP 800-101 Rev. 1, Guidelines on Mobile Device Forensics](https://csrc.nist.gov/pubs/sp/800/101/r1/final) — NIST. May 2014. Accessed 2026-11-27.
- [iLEAPP: iOS Logs, Events, And Plist Parser](https://github.com/abrignoni/iLEAPP) — Abrignoni and contributors. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
