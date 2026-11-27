---
title: Mobile Browser Artifacts
aliases:
  - Mobile Browsing Forensics
  - Browser History Forensics on Mobile
tags:
  - digital-forensics
  - mobile-forensics
  - browsers
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Module 09
difficulty: intermediate
---

# Mobile Browser Artifacts

> [!info]+ Key idea
>
> Mobile browsers record history, cookies, cache entries, bookmarks, downloads, and form values in databases and cache directories. An examiner can recover a list of visited URLs, but a history row does not prove that a person read the page or typed the address.

Browsers are among the most informative applications on a phone. They keep a record of where the device has been on the web. That record can support an investigation, but it is easy to misinterpret. A URL in a history database may come from a link fetch, a redirect, a background sync, or a restored tab. This note explains where browser artifacts live and how to interpret them carefully. Related notes in this domain include [[Application-Data]], [[SQLite-Forensics]], and [[Application-Caches]].

## Fundamentals

### Definition and Purpose

A browser artifact is any record created by a web browser that reflects browsing activity or state. Common artifacts include history rows, cookies, cached page content, bookmarks, download records, and autocomplete values.

Browsers create these records for performance and convenience. History makes the back button and suggestions work. Cookies keep a user signed in. Cache avoids downloading an image twice. Autocomplete saves typing. Each of these features leaves evidence.

### Why Browser Artifacts Matter

Browser evidence can answer several questions. Which sites were visited? When was a page opened? Was a file downloaded? Was a search term entered? What account was used? The answers help reconstruct activity.

Browser evidence is also noisy. Modern pages load resources from many domains. A history row may record an advertisement domain that the user never saw. A redirect may create multiple rows for one intentional visit. A cached resource may be fetched by a background process. The examiner separates observation from interpretation.

### Evolution of Mobile Browsing Artifacts

Early mobile browsers kept a simple list of visited addresses. There were few third-party resources on a page, so a history entry usually matched a deliberate navigation. Acquisition tools could read that list with little effort.

Modern pages are different. A single page load may fetch dozens of resources from other domains. Browsers record some of those fetches. They also prefetch pages that a user may never open. They restore tabs after a restart. They sync history across devices. As a result, a modern history database contains many rows that do not represent a deliberate choice by the user.

SP 800-101 Revision 1, published in May 2014, describes browsers only at a general level. It remains the published NIST guide, but current practice requires current browser-specific documentation and validation. The student should treat every mapping of a transition value to a meaning as version-specific until verified.

### Key Terms

- URL is a Uniform Resource Locator, the address of a web resource.
- History is a record of visited addresses.
- Cookie is a small piece of data stored by a site in the browser.
- Cache is stored page content used to speed up later visits.
- Bookmark is a saved address.
- Download record describes a file retrieved from the web.
- Referrer is the address of the page that linked to another page.
- Redirect is an automatic transfer from one address to another.
- WebKit is the browser engine used by Safari and several other browsers.
- Chromium is the open source project behind Chrome and many other browsers.

### Browser Families on Mobile

| Browser family | Engine | Where artifacts live |
|---|---|---|
| Safari on iOS | WebKit | System history database and app cache paths |
| Chrome on Android and iOS | Chromium or WebKit on iOS | Profile directories with history databases |
| Firefox on Android | GeckoView | Profile directories with its own database layout |
| In-app browsers | Platform web view | Application container cache and databases |

In-app browsers are often overlooked. A link opened inside a social application may not appear in the main browser history. It may leave records inside that application's container. The examiner checks installed applications when a browser history is missing an expected site.

## Technical Internals

### Browser Architecture

A browser has several components. The user interface manages tabs and navigation. The engine parses HTML and runs scripts. The network stack fetches resources. The storage layer writes history, cookies, and cache. Each component can create records.

On iOS, Safari uses system-provided stores shared with other applications that use WebKit. On Android, Chrome keeps data in a profile directory under the application data area. Firefox uses its own profile format. A parser must match the browser family and version.

### History Stores

History is commonly stored in SQLite. A typical schema includes a table of URLs with an identifier, the address, a title, visit count, and timestamps. A separate table holds individual visits with a URL identifier, a visit time, and a transition type. A transition type describes how the visit happened, such as a typed address, a link click, or a redirect.

A query joining the two tables can show addresses with visit times. The transition type is important. A typed visit supports a stronger conclusion about intentional navigation than a redirect. Even a typed entry does not prove who typed it.

Safari history on iOS has used databases with names that include history terms. Chrome on Android uses a history database in its profile. Exact paths have changed. The examiner records the path that matched.

### History Schema in Detail

A Chromium-style history database typically separates addresses from visits. The addresses table holds one row per unique URL. It may include the last visit time, a visit count, a typed count, and a title. The visits table holds one row per visit. It includes a reference to the URL, the visit time, and a transition code.

The separation matters. A URL with a high visit count shows that the browser recorded many visits. It does not show when they happened. The visits table supplies times. A title stored in the addresses table may have changed since the earliest visit because the page changed its title.

Transition codes are numbers with bit fields. A code may combine a core type with qualifiers. A parser must decode the value according to the browser version. An examiner should not invent meanings for a number. Validate against a synthetic session with known navigation types.

Safari history stores have used different column names and time bases. Some values use the Mac absolute time format that counts seconds from the year 2001. A query that assumes Unix seconds will produce a wrong date. Record the browser and version with every converted timestamp.

### Cookies

Cookies are stored in a database or structured file. A cookie record typically includes a name, value, domain, path, creation time, and expiry time. Cookies can show that a browser had a session with a service. They do not show what the user did in that session.

Cookie values may be opaque tokens. An examiner should not treat a token as a password or assume it proves identity. A token may be refreshed, copied from another device, or restored from a backup.

### Cache Artifacts

Browsers cache images, scripts, style sheets, and sometimes whole page content. Cache files often have hashed names. An index may map a URL to a cached file. The presence of a cached image supports the conclusion that the resource was fetched. It does not prove that the user saw it.

Cache directories are often excluded from backups. A local backup may therefore contain history but no cached content. A file system extraction from an unlocked device includes more.

### Cookie and Cache Details

A cookie record has a domain and path scope. A cookie set by a top-level site may apply to subdomains. A third-party cookie may be set by an advertising domain embedded in a page. Its presence in the cookie store does not mean the user visited that domain directly.

Cookie creation and expiry times come from the browser and the server. A cookie with a future expiry may have been set long ago with a long lifetime. A cookie with no expiry is a session cookie and may be removed when the browser closes. An examiner must not read an expiry time as the time of use.

Cache indexes map a URL to one or more stored files. A cached response may include headers with a date. The header date is supplied by the server and may not match the device clock. A cache file's file system timestamp may reflect when the browser wrote the cache entry, not when the content was created. Three different times can therefore describe one cached object.

### Bookmarks and Downloads

Bookmark records include an address, a title, a folder, and timestamps. A bookmark supports the conclusion that the browser stored a saved address. It does not show when a person decided to save it if the timestamp was changed by sync.

Download records include a source address, a destination path, a size, and a start or end time. A download record supports the conclusion that the browser wrote a file. It does not prove that the file was opened. The file itself may be absent if it was removed.

### Download Records in Detail

A download record usually includes the source URL, the target file name, the total size, the bytes received, a start time, and an end time. The browser writes the record when the download begins and updates it as data arrives. A completed download has a final state. An interrupted download may remain with a partial size.

The record supports the conclusion that the browser managed a transfer. It does not prove that the file was opened, kept, or seen by a person. The destination path may have been changed by the user after the download. The file may have been removed while the record remains. An examiner compares the record with the file when the file is available.

### Form Values and Autocomplete

Browsers may store form values such as search terms, names, and email addresses. Autocomplete data is particularly sensitive. A search term in a suggestion table supports the conclusion that the browser stored that text. It does not prove that the user submitted a search. The text may have been typed and then edited.

### Profiles, Tabs, and Session State

Browsers organize data into profiles. A profile holds its own history, cookies, and settings. Most phones have one profile, but a work profile or a second browser may add another. An examiner enumerates profiles before concluding that a history is complete.

Session and tab state is stored separately from history. A restored tab may contain a URL that was not visited recently. An open tab record shows that the browser intended to restore a page. It does not prove that the page was displayed at collection time.

Some browsers keep a "top sites" or "frequently visited" database. These are derived views built from history. They should not be counted as independent evidence. They are analytical output created by the browser itself.

### Synchronization

Browser data can sync across devices through a vendor account. A history row on one device may have originated on another. Sync can also restore rows that were removed locally. The examiner treats sync as an alternative explanation and looks for sync metadata when available.

## Forensic Analysis

### Observable Evidence

Browser evidence includes URLs, titles, visit times, visit counts, transition types, cookies, cached resources, bookmarks, and download records. Each is an observation.

A title may be supplied by the page and changed by the site owner. A visit time comes from the device clock and may be wrong. A visit count accumulates over time and does not identify individual sessions.

### Artifact Creation

A history row is created when the engine records a navigation. A redirect may create more than one row. A page that loads third-party resources may create rows for those domains. A sync process may insert rows from another device. The examiner identifies the mechanism when possible.

### Supported and Unsupported Conclusions

A visit row with a transition type of typed link supports the conclusion that the browser recorded a navigation classified as typed. It does not prove that a specific person typed the address. A cached image supports the conclusion that the resource was fetched. It does not prove that the user viewed it.

Alternative explanations include redirects, prefetching, link scanning by security software, sync from another device, and restore from backup. The examiner states them when they cannot be excluded.

### Reliability and Correlation

A bookmark folder name is chosen by the user or by a sync service. A bookmark URL may change when a site redirects. A bookmark timestamp may reflect import rather than creation. An examiner reports the fields without assigning intent.

A history row from a working copy is evidence of the working copy's content. The original collection must be hashed before query. If a query triggers a checkpoint, the working copy changes. That change is acceptable only on the duplicate.

A transition type written by the browser is more reliable than a page title supplied by a website. A download record with a file size is stronger than a cache fragment. A bookmark folder name is user-controlled.

Correlation improves findings. A history row can be compared with a cached resource and a network log. A download record can be compared with the downloaded file hash. A search term can be compared with a browser suggestion record and a page title. Each source remains separate.

### A Worked Interpretation

Consider a synthetic Chrome history database. Three rows share the same second. The first has a typed transition. The second is a redirect to the same site with a different path. The third is a resource fetch from an advertising domain.

Observation: three rows exist with those transition values. Interpretation: the browser recorded one navigation classified as typed, one redirect, and one resource fetch. Assumption: the user intentionally visited one site. This is supported but not proven by the typed transition.

Alternative explanations include a link that redirected to the same page, a script that triggered navigation, and a restored tab. The advertising row is not evidence that the user visited that advertiser. It is evidence that the browser fetched a resource from it.

Now consider that the same three rows also appear in a cloud sync export with later timestamps. The cloud timestamps may reflect upload time. They do not change the local interpretation. The examiner writes two source sections.

### Search Terms

Search terms may appear in a history URL, a form value table, or a suggestion database. A term embedded in a URL supports the conclusion that the browser recorded a URL containing that text. It does not prove the user submitted the search. Autocomplete may store text that was typed but never submitted.

An examiner reports the exact source. "Found in a history URL" and "found in an autocomplete table" are different statements with different meanings.

## Practical Implementation

### Lab Environment

Use a synthetic browser history database. The following examples do not contact a device.

### Example: Joining Synthetic History Tables

```sql
SELECT urls.url, urls.title, visits.visit_time, visits.transition
FROM visits
JOIN urls ON visits.url = urls.id
ORDER BY visits.visit_time ASC
LIMIT 25;
```

Purpose: the query joins visits to addresses and returns the earliest twenty-five rows. Installation: use a SQLite client on a working copy. Privileges: none. Expected output: rows with an address, a title, a numeric time, and a transition value. Interpretation: the numeric time needs a documented conversion. The transition value needs a documented mapping. Errors: a missing table means the schema belongs to a different browser version. Limitations: the query reads live rows only.

Validation status: NOT_TESTED.

### Example: Counting Visits by Domain

```python
import sqlite3
from urllib.parse import urlparse
from pathlib import Path

db = Path.home() / "mobile-lab" / "browser" / "working" / "History.db"
connection = sqlite3.connect(f"file:{db}?mode=ro", uri=True)

domains = {}
for (url,) in connection.execute("SELECT url FROM urls"):
    host = urlparse(url).netloc
    domains[host] = domains.get(host, 0) + 1
connection.close()

for host, count in sorted(domains.items(), key=lambda item: -item[1])[:10]:
    print(f"{host}: {count}")
```

Objective: the script counts addresses by host. Dependencies are the Python standard library. Expected output is up to ten host lines with counts. Interpretation: counts describe stored URLs, not user attention. Errors: malformed URLs produce an empty host. Limitations: the script does not convert timestamps or handle deleted rows.

Validation status: NOT_TESTED.

### Command Notes

The SQL example uses a join on an identifier column. A join can duplicate rows if the relationship is not one-to-one. The examiner checks for duplicates before counting visits. The Python example uses a read-only connection and a URL parser. A malformed URL produces an empty host, which the script counts as a domain. A production script should skip or flag those rows.

Both examples read live rows. They do not recover deleted visits. A separate page-level tool is needed for that. The query and the code must be saved with the output so that a second examiner can reproduce the result.

Validation uses a synthetic browsing session. Open a small set of known pages in a lab browser, including one redirect. Close the browser. Extract the history database. Run both examples and confirm that the known pages appear with the expected hosts. Record any missing rows. This exercise teaches that a browser may not record every navigation.

## Advanced Topics and Limitations

### Private Browsing

Private modes reduce local history storage. They do not necessarily prevent all records. A browser may still create cache entries, DNS records, or metadata. An examiner who finds no history must not conclude that no browsing occurred. The report states that private mode may explain the absence.

### Cloud and Sync Evidence

A browser account may sync history across devices. A provider export may contain records absent from the phone. Cloud records have their own timestamps and integrity requirements. Treat them as a separate source.

### In-App Browsers and Web Views

Many applications display web content inside the application process. A social application may open a link in its own web view instead of the main browser. The resulting history may be stored in the application container rather than the browser profile. An examiner who checks only the main browser will miss it.

A web view may share cookies with the system on some configurations and keep separate storage on others. The examiner records which application held the record. A URL found in a social application container supports the conclusion that the application rendered or stored that address. It does not prove that the main browser was used.

### Cross-Device Correlation

A browser account can sync history, bookmarks, and open tabs across devices. A row on the phone may have been created on a laptop. The local timestamp may record the sync time rather than the original visit. A cloud export can help distinguish these cases, but its timestamps also need interpretation.

A useful approach is to compare URL sets across sources. A URL present on all devices may reflect sync. A URL present only on one device may reflect a local visit or a partial sync. Neither pattern is conclusive without sync metadata.

### Anti-Forensic Indicators

Unusual gaps in visit identifiers, a history database with no rows but a large cache, and transition values that do not match page content can indicate clearing or automated activity. Each has benign explanations. Report as observations.

### Legal and Privacy Boundaries

Browser history can reveal intimate details. An examiner must work within authorization. A lab exercise must use synthetic pages or a personal test device. Do not examine another person's browsing history without lawful authority. Do not attempt to bypass a browser's private mode or account protection on a device you do not own.

The same boundary applies to cloud sync records. A browser account belongs to a person. Access requires the proper legal process. The vault does not provide instructions for unauthorized account access.

### Large-Scale Processing

A case with many devices may produce millions of history rows. A practical workflow stores each visit in a common schema with source path, browser, URL, host, stored time, converted time, and transition meaning. Host counts and domain lists become derived indexes. The original databases stay unchanged.

### Limits to State

- The acquisition method may have excluded cache directories.
- In-app browsers may hold relevant records in other containers.
- Sync can introduce rows from other devices.
- Private mode may reduce local storage.
- The examples are synthetic and were not executed for this note.

### Final Review Checklist

A browser finding should name the browser and version, the profile or container, the database path, the transition mapping, and the timestamp rule. It should state whether cache files were collected. It should state whether sync was possible on the account.

A visit row is a record of navigation as classified by the browser. It is not a record of attention. Keep those two ideas separate in the report.

### Common Student Errors

The first error is counting third-party resource rows as visits. A page load may create many rows for domains the user never chose. The second error is assuming that a private mode left no trace. Cache, DNS, and notification records may remain. The third error is ignoring in-app browsers. A link opened inside a social application may not appear in the main browser at all.

### One More Distinction

A page title stored in a history table is supplied by the website. It may change after the visit. A title captured at collection time is not the title the user saw at visit time. Report it as a stored title.

### Practice Reminder

Browser evidence changes quickly. A device that stays connected may add rows during examination. Record the collection time and isolate the device when appropriate. A timeline built from browser rows must state that later syncs may have added values after collection.

### Final Note on Tool Versions

Browser schemas change with each release. A parser validated on one version may silently skip tables on another. Record the browser version and the parser version. A zero result from an unvalidated parser is not a finding.

### Final Note on Scope

This note covers local browser artifacts. It does not cover network captures or server logs, which belong to `07-Network-Forensics/` and `08-Log-Analysis/`. Use path text for those references. A browser row and a network log can be correlated, but each source is interpreted by its own rules.

### Closing Note

A browser history is a list of records, not a diary. Read it as a technical artifact and the findings stay accurate.

## Summary

Mobile browsers leave history, cookies, cache, bookmarks, downloads, and form values. These records are useful but noisy because redirects, prefetching, sync, and in-app browsers create artifacts without a deliberate user choice. An examiner reads the schema, documents transition meanings and timestamps, and states alternative explanations.

The most reliable browser finding is usually a narrow one. A specific address was recorded in a specific database with a specific transition value at a specific stored time. A broad claim about intent requires support from outside the browser.

## References

- [Chromium project documentation](https://www.chromium.org/developers/design-documents/) — Chromium contributors. Accessed 2026-11-27.
- [Apple Safari documentation](https://developer.apple.com/documentation/safariservices) — Apple. Accessed 2026-11-27.
- [SQLite documentation](https://www.sqlite.org/docs.html) — SQLite Consortium. Accessed 2026-11-27.
- [ALEAPP: Android Logs Events And Protobuf Parser](https://github.com/abrignoni/ALEAPP) — Abrignoni and contributors. Accessed 2026-11-27.
- [iLEAPP: iOS Logs, Events, And Plist Parser](https://github.com/abrignoni/iLEAPP) — Abrignoni and contributors. Accessed 2026-11-27.
- [NIST SP 800-101 Rev. 1, Guidelines on Mobile Device Forensics](https://csrc.nist.gov/pubs/sp/800/101/r1/final) — NIST. May 2014. Accessed 2026-11-27.
- [MDN Web Docs: HTTP cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Cookies) — MDN contributors. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
