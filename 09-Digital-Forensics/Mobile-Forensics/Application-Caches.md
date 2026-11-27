---
title: Application Caches
aliases:
  - Mobile Cache Forensics
  - Cache Artifacts on Mobile Devices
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

# Application Caches

> [!info]+ Key idea
>
> Caches hold temporary copies of content such as images, web responses, keyboard words, and recent items. A cache record shows that software processed content, not that a person viewed it, and caches are often excluded from backups and removed by storage pressure.

Caches are the working memory of applications on disk. They make apps faster. They also preserve traces that other artifacts do not. A cached image may survive after the original file is gone. A keyboard cache may hold a word that was typed. A web cache may hold a page resource. A cached resource may be fetched by a background process. This note explains cache types and the rules for interpreting them. Related notes in this domain include [[Application-Data]], [[Mobile-Browser-Artifacts]], and [[Media-Files]].

## Fundamentals

### Definition and Purpose

A cache is a store of temporary data created to speed up future operations. Applications cache network responses, decoded images, compiled code, and recent values. The operating system manages some caches. Applications manage others.

The forensic value of a cache is that it may retain content after the primary record is removed. The limitation is that the cache was created by software, often without a direct user action.

### Why Caches Matter

Caches can answer narrow questions. Was a resource fetched? Was an image rendered? Was a word typed? Was a document opened? These are useful supporting facts.

Caches cannot answer broader questions by themselves. A cached image does not prove that a person saw it. A typed word does not prove that it was sent. A compiled code cache does not prove that a user launched the application at a particular time.

### Evolution of Mobile Caches

Early phones had little storage and small caches. An application might keep a few temporary files. There were no large image caches or learned word databases.

Smartphones changed this. High resolution screens encouraged applications to cache decoded images. Network applications cached responses to reduce data use. Keyboards began to learn words. Operating systems added thumbnail services and recent item lists. A modern phone can hold thousands of cache files.

Backup systems responded by excluding caches. A backup is meant to preserve user data, not performance data. This choice creates a forensic gap. An examiner who relies on a backup will see few caches. A file system extraction is needed to study them.

SP 800-101 Revision 1, published in May 2014, describes caches only briefly. It remains the published NIST guide. Current application behavior requires current documentation and validated parsers.

### Cache Volume and Retention

A cache directory can grow large. Applications set their own limits. Some keep entries until storage pressure triggers eviction. Others remove entries after a fixed time. A large cache does not necessarily mean heavy use. It may mean that eviction has not run.

A small cache does not necessarily mean light use. It may mean that a cleanup ran recently. The examiner avoids inferring intensity of use from cache size.

### Key Terms

- Cache eviction is the removal of cache entries to free space.
- HTTP cache stores web responses such as images and scripts.
- Image cache stores decoded or resized images.
- Keyboard cache stores words and phrases learned from typing.
- Clipboard holds recently copied content.
- Recent items list stores references to recently opened documents.
- WebKit cache is the cache used by Safari and web views.
- Thumbnail cache stores small preview images.
- Compiled cache holds optimized code produced by a runtime.

### Scope Within This Domain

This note covers caches as forensic artifacts. It does not repeat the file system structures in [[Mobile-File-Systems]] or the browser schemas in [[Mobile-Browser-Artifacts]]. Use those notes for detail. Cross-domain topics belong to `07-Web-Security/` and are referenced by path only. The focus here is the cache record: what created it, where it lives, and what it supports.

### Cache Categories

| Category | Typical content | Forensic value |
|---|---|---|
| Network cache | Web responses and API results | Shows a resource was fetched |
| Image cache | Decoded or resized images | Shows an image was rendered |
| Keyboard cache | Learned words | Shows text was typed on the device |
| Clipboard | Copied text or image | Shows a copy operation occurred |
| Recent items | File or document references | Shows an application opened an item |
| Compiled cache | Runtime optimized code | Shows code was processed, not user action |

## Technical Internals

### Where Caches Live

Android application caches usually appear in a `cache` directory under the application data path. iOS applications use `Library/Caches` and `tmp`. WebKit caches may be in system or application locations. The operating system may also keep shared cache areas.

Backup rules often exclude caches. iOS backups exclude most cache directories. Android Auto Backup may exclude configured paths. A local backup may therefore contain no cache evidence even when the device has plenty.

### HTTP and Web Caches

A browser or application may store web responses. The cache may hold headers and bodies. An index may map a URL to a cached entry. The response headers may include a server date and a cache expiry.

A cached response supports the conclusion that the application fetched or stored that resource. It does not prove that a user saw it. A page may fetch many resources automatically.

### HTTP Cache Details

An HTTP cache entry may include request and response headers and a body. The headers may describe the content type, the server date, a cache control policy, and an expiry. An index may map a URL to one or more stored files.

The server date in a header is supplied by the remote service. The file system timestamp is written by the device. The application may also store its own time. These three values can differ. The examiner labels each by source.

A cached response can be incomplete. A range request may store only part of a resource. A failed response may be cached as an error. A cached entry with no body may still show that a request was made.

### Image Caches and Thumbnails

Applications cache decoded images to avoid repeated work. A messaging application may keep a thumbnail of an image that was displayed. A gallery application may keep thumbnails for scrolling. A social application may cache profile pictures.

A thumbnail is a derived image. Its hash differs from the original. It supports the conclusion that the application rendered the image at some point. It does not prove that a person viewed it.

### Keyboard Cache

Mobile keyboards may learn words from typing. A learned word may be stored in a database or cache file. The word may be a name, a passphrase fragment, or a common phrase.

A learned word supports the conclusion that the keyboard stored that text. It does not prove that the word was sent in a message. A user may type and delete. An application may insert text programmatically.

### Keyboard Cache Details

A keyboard cache may be stored in a database with a learned word and a timestamp. Some keyboards also store frequency counts or context. A word learned from one application may be suggested in another.

The cache can contain fragments. A user may type a word and delete it. The keyboard may still learn it. A word may be inserted by autofill from a contact or a password manager. The examiner reports the stored word and its source, not an assumption about authorship.

Keyboard caches are sensitive. They may contain names, addresses, and passphrase fragments. An examiner must handle them within authorization and avoid including unnecessary content in a report.

### Clipboard and Recent Items

The clipboard holds content that was copied. It may contain text, an image, or a link. The clipboard is often replaced quickly. A cached clipboard snapshot may survive longer than the live clipboard.

A recent items list references documents opened by an application. The reference may be a path, a URI, or an identifier. The target file may be absent. A recent item supports the conclusion that the application recorded a reference. It does not prove that a person read the document.

### Clipboard Details

A clipboard may hold text, an image, or a link. The live clipboard is volatile and changes on the next copy operation. Some applications keep a history of copied items. That history is a cache-like artifact.

A clipboard snapshot supports the conclusion that content was copied at some time. It does not prove that the content was pasted or sent. A copied item may come from a web page, another application, or a generated value. The examiner reports the source application when known.

### Recent Items Details

A recent items list may store a URI rather than a path. The URI may include a scheme that identifies the source application. The target may be a cloud file that is no longer local. A recent item supports the conclusion that an application recorded a reference. It does not prove that the file was opened by a person.

Some recent item stores keep a count or a last opened time. These fields are often written by the application. A count may reflect previews or background indexing. The examiner avoids treating a count as a number of human reads.

### Compiled Caches

ART on Android and JavaScript engines use compiled caches. These files hold optimized code. They can show that a component was processed. They do not show when a user opened an application.

### Cache Eviction and Lifetime

Caches are managed automatically. An application may clear its cache. The operating system may remove cached files when storage is low. Cache entries may have expiry rules.

A missing cache is not evidence of deliberate removal. It may be normal cleanup. The examiner states this limit when a cache is absent.

A cache entry may be rewritten with new content while keeping the same file name. A file system timestamp then reflects the rewrite. The older content may be gone. A history of cache writes is not normally kept.

A hashed cache file name may be derived from the URL or content. A name that looks random may still encode information. The examiner does not assume a naming rule without documentation. A guessed rule can produce false links.

### Cache Indexes

Many caches include an index. The index maps a logical key, such as a URL or asset identifier, to stored files. The index may be a SQLite database, a property list, or a custom binary file. An examiner reads the index to attach meaning to hashed files.

An index can be stale. A cached file may exist without an index entry. An index entry may reference a file that was evicted. Both cases occur in normal operation. The examiner reports the mismatch without concluding that data was hidden.

### Compiled Caches in Detail

ART compiles application bytecode into optimized code. Some of that code is stored in cache files. A JavaScript engine used by a browser may store compiled scripts. These files can show that code was processed on the device.

They do not show when a user opened the application. A background service may trigger compilation. An update may recompile code. The examiner treats compiled caches as software state, not user activity evidence.

## Forensic Analysis

### Observable Evidence

Cache evidence includes file paths, file hashes, embedded URLs, thumbnails, learned words, clipboard snapshots, and recent item references. Each is an observation with a limit.

A cached URL shows a stored address. A thumbnail shows a derived image. A learned word shows keyboard state.

A cache entry may be created by a background task while the screen is off. This is common with prefetching and sync. An examiner must not equate cache creation with user presence. The same entry may be refreshed many times without any user action.

### Reliability of Derived Content

A cached image that is byte-identical to an original file is strong evidence of a relationship. A cached image that is visually similar is weaker. A thumbnail that is heavily resized may not be comparable at all. The examiner states the comparison method and its limits.

### Documentation Requirements

A cache finding should include the source path, the application identifier, the file hash, the collection method, and the comparison method used for derived content. A learned word should be reported with its database and field. A cached URL should be reported with the cache index that supplied it.

### Artifact Creation

A network library creates response caches. An image library creates thumbnails. The keyboard service creates learned words. The operating system creates recent item records. The writer affects meaning.

### Supported and Unsupported Conclusions

A cached image supports the conclusion that the application stored a derived image. It does not prove that a user saw it. A learned word supports the conclusion that the keyboard stored the text. It does not prove that a person typed it in a particular conversation.

Alternative explanations include automatic prefetch, programmatic text insertion, cache synchronization, and restore from backup. The examiner states them when they cannot be excluded.

### Reliability and Correlation

A cache file with a matching hash to an original is strong evidence of derived content. A cache file with a visual match is weaker. A learned word is state, not action. A recent item reference is a record, not a file.

Correlation improves findings. A cached thumbnail can be compared with a media file. A cached URL can be compared with a browser history row. A learned word can be compared with a message body. Each source remains separate.

### A Worked Interpretation

Consider a synthetic case. A messaging application cache contains a thumbnail. The message database contains a row with an attachment link. The media index contains a file with no matching thumbnail hash.

Observation one: a thumbnail exists in the cache. Observation two: a message row references an attachment. Observation three: a media file exists. Interpretation: the application rendered an image related to the message. The thumbnail is derived from some image.

Assumption: the thumbnail was generated from the media file. This requires a visual or hash comparison. If the thumbnail has been resized, a hash match will fail. The examiner reports a visual match with explicit limitation.

Now consider a learned word in the keyboard cache that matches a word in the message body. This supports the conclusion that the keyboard stored that word. It does not prove that the word was typed for that message. It may have been learned earlier.

### Cache Timing

A cache file timestamp may indicate when the application wrote the entry. It may also reflect a restore or a copy. A cache entry can be rewritten without new content. A cache timestamp is weaker evidence than a database row with a documented event field.

### Command Notes

The inventory script counts files by extension. Hashed cache files often have no extension. They will appear under `no extension`. This is not an error. It is a clue that a hash-based cache is present.

The SQL example reads learned words. The epoch must be documented before conversion. A word added long ago may have a timestamp that reflects a device restore. The query reads live rows only.

## Practical Implementation

### Lab Environment

Use a synthetic cache folder from a training exercise. The following examples do not contact a device.

### Example: Inventorying a Synthetic Cache Folder

```python
from pathlib import Path
from collections import Counter

root = Path.home() / "mobile-lab" / "caches" / "working"
target = Path.home() / "mobile-lab" / "caches" / "derived" / "cache-inventory.txt"

types = Counter()
for path in root.rglob("*"):
    if path.is_file():
        types[path.suffix.lower()] += 1

lines = [f"{ext or 'no extension'}: {count}" for ext, count in sorted(types.items())]
target.write_text("\n".join(lines) + "\n", encoding="utf-8")
print("\n".join(lines))
```

Objective: the script counts cache files by extension. Dependencies are the Python standard library. Expected output is one line per extension. Interpretation: a file type does not identify the application that created it. Error handling: a missing folder raises `FileNotFoundError`. Limitations: hashed cache files may have no extension.

Validation status: NOT_TESTED.

### Example: Querying a Synthetic Keyboard Cache

```sql
SELECT word, date_added
FROM learned_words
ORDER BY date_added DESC
LIMIT 20;
```

Purpose: the query returns the twenty most recently added learned words. Installation: use a SQLite client on a working copy. Expected output: word rows with a numeric time. Interpretation: the time may use a platform-specific epoch. A learned word is state, not a sent message. Limitations: the query reads live rows only.

Validation status: NOT_TESTED.

### Validation Exercise

Create a synthetic cache folder with a known image, a known learned word database, and a few hashed files. Run the inventory script and confirm the counts. Run the SQL query and confirm the known word appears. Record the tool versions. This exercise validates the workflow before casework.

### Location Details by Platform

Android cache directories appear under `/data/user/<id>/<package>/cache` and may also appear in app-specific external storage. iOS cache directories appear under `Library/Caches` inside the container and in `tmp`. System WebKit caches may be outside application containers.

A backup may restore a directory structure without cache files. A file system extraction includes cache files if access and keys permit. The examiner records which folders were present in the collection. A missing cache folder is a collection limit, not proof that no cache existed.

## Advanced Topics and Limitations

### Backups and Caches

Most backups exclude cache files by design. An examiner who collects only a backup will miss cache evidence. A file system extraction from an unlocked device is needed. The report states that caches were not collected when only a backup was available.

### Anti-Forensic Indicators

Indicators include an empty cache directory where one is expected, a keyboard cache with no learned words, and recent item lists with gaps. Each has benign explanations such as a fresh device, cache clearing by the user, or storage pressure. Report observations and alternatives.

### Cross-Source Correlation

Useful comparisons include the following.

- A cached thumbnail and a media file with matching visual content.
- A cached URL and a browser history row.
- A learned word and a message body.
- A recent item reference and the target file.
- A cached API response and an application database row.

Each comparison uses hashes where possible. A visual match is labelled as such. A mismatch is an observation, not proof of tampering. Caches may be stale or partial.

### Large-Scale Processing

A case may contain hundreds of thousands of cache files. A practical workflow hashes every file, groups duplicates, identifies image and text types, and extracts embedded URLs. Output is stored in a common schema with source path, application identifier, file type, hash, and derived values. The original cache folder remains unchanged.

Duplicate detection helps. A thumbnail repeated across several applications may come from the same source image. The examiner records the paths separately. A duplicate is a relationship, not a single event.

### Cloud Caches

Some applications keep a local cache of cloud content. A cloud document may have a local cached copy that is older than the service version. A cached copy supports the conclusion that the application held that content at some time. It does not show the current cloud state.

A cache entry may be a placeholder that points to a cloud asset. The file size may be small. The examiner records the placeholder state and does not treat it as complete content.

### Privacy and Legal Boundaries

Keyboard caches, clipboard snapshots, and recent items can reveal private text. Use synthetic data in training. Do not examine another person's cache data without lawful authority. Include only relevant content in reports. The vault does not provide instructions for unauthorized access.

### Limits to State

- The acquisition method may have excluded cache directories.
- Caches change constantly and may be cleared automatically.
- A cache record shows processing, not human viewing.
- The examples are synthetic and were not executed for this note.

### Final Review Checklist

A cache finding should include the source path, the application identifier, the file hash, the cache index entry when present, and the collection method. A derived thumbnail must be labelled as derived. A learned word must be reported as keyboard state.

A cache record shows that software processed content. It is not proof that a person viewed it. Keep that limit beside the finding.

### Common Student Errors

The first error is treating a cache timestamp as a user action time. A background task can write it. The second error is assuming that a missing cache means no activity. Backup rules often exclude caches entirely. The third error is comparing a resized thumbnail to an original by hash and reporting no relationship. A visual match needs its own limitation statement.

### Closing Practice Note

Caches are supporting witnesses. They can corroborate a message, a photograph, or a browsing record. They rarely stand alone. The examiner uses them to add context and states clearly where the context ends.

### One More Distinction

A cache file and its index entry may describe different times. The index may be updated when a request is made. The file may be written later. Report both times with their sources. A single merged time hides the sequence.

### Closing Reflection

Caches are traces of software behavior. They are useful when they corroborate another source. They are weak when used alone. The examiner gives them a supporting role and states that role in the report.

### Practice Reminder

Collect caches from a file system extraction, not a backup. Backups exclude them by design. If only a backup is available, state that caches were not collected. An absent cache in that case proves nothing about device activity.

### Final Note on Tool Versions

Cache formats are application specific and change with releases. A parser validated on one version may miss entries on another. Record the application version and parser version. A zero result from an unvalidated parser is not a finding.

### Final Note on Collection Order

Caches change faster than most artifacts. Collect them early when a file system extraction is planned. A device left connected may rewrite them during examination. Record the collection time and the state of the device at that moment.

### Closing Note

A cache is a trace of processing. It is not a record of attention. Keep that distinction in every cache finding.

### Closing Note on Labels

Label every cache artifact as a cache. A thumbnail is not an original. A learned word is not a sent message. A cached URL is not a confirmed visit. The label is short and prevents a large error.

## Summary

Caches preserve temporary traces of network fetches, image rendering, typing, and recent use. They are valuable supporting evidence but are weak proof of human action. An examiner records the source path, treats derived images as derived, and states the limits created by eviction and backup exclusions.

The practical rule is to treat a cache as a supporting witness. It can corroborate another artifact. It rarely carries the weight of the main record by itself.

## References

- [Android Developers: Data and file storage overview](https://developer.android.com/training/data-storage) — Google. Accessed 2026-11-27.
- [Apple Developer documentation](https://developer.apple.com/documentation/) — Apple. Accessed 2026-11-27.
- [Chromium project documentation](https://www.chromium.org/developers/design-documents/) — Chromium contributors. Accessed 2026-11-27.
- [SQLite documentation](https://www.sqlite.org/docs.html) — SQLite Consortium. Accessed 2026-11-27.
- [ALEAPP: Android Logs Events And Protobuf Parser](https://github.com/abrignoni/ALEAPP) — Abrignoni and contributors. Accessed 2026-11-27.
- [iLEAPP: iOS Logs, Events, And Plist Parser](https://github.com/abrignoni/iLEAPP) — Abrignoni and contributors. Accessed 2026-11-27.
- [NIST SP 800-101 Rev. 1, Guidelines on Mobile Device Forensics](https://csrc.nist.gov/pubs/sp/800/101/r1/final) — NIST. May 2014. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
