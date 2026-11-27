---
title: Application Data
aliases:
  - Mobile Application Data
  - App Data Forensics
tags:
  - digital-forensics
  - mobile-forensics
  - applications
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Module 09
difficulty: intermediate
---

# Application Data

> [!info]+ Key idea
>
> Mobile applications keep most user evidence in private data directories using SQLite databases, property lists, XML preferences, and cache files. The operating system sandbox hides these files from other apps, so the acquisition method decides which application data an examiner can see.

Application data is the richest source of evidence on a modern phone. Calls, messages, photographs, notes, browsing, health records, and app-specific content are created by applications. The operating system stores that data in private directories with structured formats. Understanding those directories and formats is the key to finding artifacts.

This note gives a platform-independent view of application data. Android-specific structures are in `09-Digital-Forensics/Mobile-Forensics/Android-Application-Databases.md` and `09-Digital-Forensics/Mobile-Forensics/Android-Application-Sandbox.md`. iOS-specific structures are in `09-Digital-Forensics/Mobile-Forensics/iOS-SQLite-Artifacts.md` and `09-Digital-Forensics/Mobile-Forensics/iOS-Application-Sandbox.md`. Related artifact notes in this domain include [[Call-Logs]], [[SMS-and-Messaging-Artifacts]], and [[Application-Caches]].

## Fundamentals

### Definition and Purpose

Application data is any file or record created or managed by an installed application. It includes user-generated content, settings, credentials, caches, and databases. The operating system keeps each application's data separate from others.

The separation exists for security and stability. An application should not read another application's messages. A crash in one application should not corrupt another's data. The same separation creates a forensic boundary. A logical acquisition sees only what the operating system exposes. A file system acquisition sees private files when it has sufficient access and keys.

### Why Application Data Matters

Most forensic questions concern user activity. Who sent a message? What page was visited? When was a photograph taken? The answers live in application data, not in the kernel. A message row in a database can provide the text, a timestamp, and a participant identifier. A preference file can show a setting. A cache file can show that a document was rendered.

Application data is also fragile. Applications update their schemas. Users clear caches. Cloud sync can remove local copies. An examiner must record the application version and the acquisition time.

### Evolution of Application Data Storage

Early mobile applications kept data in a few simple files. A contacts application stored a list. A messaging application stored messages in a flat file. There were few third-party applications, and the operating system exposed little structure.

Smartphones changed this. Applications became complex, and the amount of data grew. SQLite became the default choice for structured records because it is reliable, compact, and available on both platforms. Settings moved into XML and property lists. Media moved into shared stores. Caches grew as applications began to download content.

The next change was cloud sync. Many applications now keep only a local cache of records that also exist in a service. A messaging application may store recent messages locally and the full history in the cloud. A note application may keep an index locally and the content in a service. This shift means that application data on a device is no longer a complete record of the user's activity.

SP 800-101 Revision 1, published in May 2014, describes application data at a general level. It remains the published NIST guide, but modern application ecosystems require current documentation and validated parsers.

### Key Terms

- Package name is the Android identifier for an application.
- Bundle identifier is the iOS identifier for an application.
- Container is the iOS directory assigned to an application.
- Shared preferences is an Android XML key-value store.
- Property list, shortened to plist, is an iOS structured settings file.
- Database is a structured store, commonly SQLite.
- Cache is temporary data kept for performance.
- App group is a mechanism that lets related iOS applications share a container.
- Content provider is an Android interface that exposes structured application data.
- Token is a credential issued by a service and stored by an application.

### Data Categories

Application data falls into several categories.

| Category | Typical format | Forensic value |
|---|---|---|
| User content | SQLite rows, media files | Direct evidence of communication or creation |
| Settings | XML or plist | State and configuration, not action |
| Credentials | Keychain, keystore, tokens | Account linkage, limited content |
| Cache | Images, HTML, compiled data | Evidence of rendering or prior access |
| Logs | Text files | Operational context |
| Sync metadata | Databases and plists | Timing of cloud interaction |

Each category has a different reliability. User content may be user-controlled. Settings are state records. Cache files show that content was processed, not that a user read it.

This note stays at the level of data organization. Byte-level file formats belong to other domains of the vault. Use `05-File-System-Analysis/` for file system structures and `04-Cryptography/` for encryption concepts. Cross-domain references use path text only. The focus here is the exam question: which application created this record, where does it live, and what does it allow us to say?

## Technical Internals

### Android Application Directories

Android assigns a unique UID to each installed application. Its private data lives under a path that includes the user identifier and package name. Common paths include `/data/user/0/<package>/` and, on older layouts, `/data/data/<package>/`.

Inside that directory, the following subdirectories are common.

- `databases` holds SQLite files and their journals.
- `shared_prefs` holds XML preference files.
- `files` holds application-managed files.
- `cache` holds temporary data.
- `code_cache` holds optimized code.
- `no_backup` holds files excluded from backup.

Additional users and work profiles have data under `/data/user/<id>/`. Shared external storage appears under `/sdcard` or through a media store. An application may keep files in an app-specific external directory that is removed when the application is uninstalled.

### Android Content Providers and the Media Store

A content provider is an Android component that exposes structured data to other applications and to the system. Contacts, media, and calendar data are commonly exposed this way. A provider defines a URI and a set of columns. A caller with the right permission can query it.

For forensics, providers matter because they offer a logical view of data that may also exist as files. A query through the media store can return paths, titles, dates, and dimensions. The underlying files may be in several directories. A query is a snapshot and must be saved with the query string.

Scoped storage changed how applications write shared media. Recent Android versions encourage app-specific media directories and use the media store as the public interface. An examiner who only lists `/sdcard/DCIM` may miss media owned by an application. A full user data listing is needed.

### iOS Application Containers

iOS applications live in containers with random directory names. The mapping from bundle identifier to container is stored in a system manifest. A backup contains a manifest that maps hashed file names to domain and relative path.

Inside a container, common directories include the following.

- `Documents` holds user-created content and is usually backed up.
- `Library/Preferences` holds property lists.
- `Library/Application Support` holds databases and support files.
- `Library/Caches` holds temporary content and is usually excluded from backup.
- `tmp` holds short-lived files.

An app group allows two applications from the same developer to share a container. Shared containers are a common location for extension data, such as a keyboard extension or a share extension.

### iOS App Groups and Extensions

An iOS application can declare an app group. Applications and extensions in the same group can share a container directory. Common uses include a share extension that receives content from another application, a keyboard extension that stores learned words, and a widget that reads cached data.

The forensic consequence is that evidence may sit outside the main application container. An examiner who finds a message in a share extension container should not assume the message originated there. The extension received it from another application. The original may be in a different container or only in a cloud service.

Extensions also create logs and small preferences. These files can help explain how content moved between applications. They rarely identify a person. An examiner records the bundle identifier of each extension found.

### Structured Formats

Applications use several formats.

- SQLite is the most common database format. It stores tables, indexes, and metadata in pages. Details are in [[SQLite-Forensics]].
- XML preference files store key-value pairs. Android shared preferences use this format.
- Property lists store structured values on iOS. They may be XML or binary.
- Protocol buffers are a compact binary serialization used by some applications and system services. A parser needs the schema.
- Realm is a mobile database used by some applications. It has its own file format.
- JSON is used for configuration, network responses, and cached data.

An examiner cannot assume that every database is SQLite. The file signature and the application documentation identify the format. A parser that supports SQLite only will skip other stores.

### Common Schema Patterns

Many applications use similar table designs. Recognizing a pattern helps the examiner ask the right questions.

- A messages table often holds an identifier, a participant, a body, a direction flag, and one or more timestamps.
- A call table often holds a number, a duration, a type, and a timestamp.
- A media table often holds a path, a title, a creation value, and coordinates.
- A events table often holds a name, a start value, an end value, and a source.
- A settings table often holds a key and a value with no timestamp.

In each case, the schema describes what the application chose to store. It does not describe who entered the data. A direction flag of incoming means the application recorded an incoming item. It does not prove the network event occurred at the stored time. A coordinate column may hold the device's estimate or a value supplied by a user.

Some applications store values as blobs or encoded strings. A parser must decode them using documented rules. Guessing at an encoding can produce false content. The examiner validates decoding against synthetic data with known values.

### Application Lifecycle and Data Creation

Applications create data in response to events. A message arrives and a row is inserted. A photograph is taken and a file is written. A setting changes and a preference file is updated. A web page loads and a cached image is stored.

The lifecycle also removes data. Applications clear caches under storage pressure. Users delete conversations. The operating system may remove app data on uninstall. Background services may compact databases. Each of these events changes the evidence available at collection time.

### Backup and Sync Rules

Backup systems include some application files and exclude others. Android Auto Backup includes most files in an application directory by default, but applications can exclude paths. iOS backups include `Documents` and `Library/Preferences` but exclude most cache files. An application developer can mark a file as excluded from backup.

Cloud sync is different. An application may upload selected records to a service without including them in a device backup. A message app may sync messages to a cloud account while keeping only recent rows locally. The examiner therefore treats device data, local backup, and cloud export as three sources.

### A Data Flow Example

Consider a note application.

1. The user types a note. The application writes a row into its SQLite database.
2. The application writes a thumbnail into a cache directory.
3. The application records a "last opened" value in preferences.
4. A backup copies the database and preferences but omits the thumbnail.
5. A sync service uploads the note to a cloud account.
6. The user deletes the note. The database row is removed. The cloud copy remains.

An examiner may find the note in the cloud and the backup but not on the device. That pattern is normal. It does not prove that the user hid the note. The examiner reports each source separately.

## Forensic Analysis

### Mapping Files to Applications

The first analytical step is mapping. A file path or hashed name must be associated with an application. On Android, the package name is often in the path. On iOS, the manifest resolves a bundle identifier. When neither is available, the examiner uses database schemas and embedded metadata.

Mapping produces an observation. "This database belongs to application X" is a conclusion based on path and schema. It should be supported by documentation or by a known tool signature. A guess is not acceptable.

### Artifact Creation and Location

Application artifacts are created by normal code paths. A database row is written by the application. A preference value is written by a settings API. A cache file is written by a network or image library. The examiner identifies the mechanism when possible.

Location determines recovery. Private application files require file system access or a backup. Content provider data may be available through a logical query. Shared media may be visible in a simple listing. System manifests are usually available only in a fuller extraction.

### Interpretation Rules

Application data must be interpreted carefully.

1. A value written by an application is a state record.
2. A timestamp in a row may reflect local time, sync time, or restore time.
3. A cache file shows processing, not necessarily human viewing.
4. A token shows that an account was linked, not that it was used at a given time.
5. A deleted row does not prove deliberate deletion.

Alternative explanations are required. A note missing from the device may have been deleted, excluded from the extraction, synced only to cloud, or never created on that device.

### Data Quality Checks

Before interpreting a record, check its quality. A row with an empty body may be a placeholder. A timestamp of zero may mean "not set" rather than the epoch. A path that points to a cloud placeholder may not correspond to local content. A duplicated row may result from sync rather than two separate events.

Quality checks are observations. A row that fails a check is not necessarily false. It is a record that needs a different explanation. The examiner records the check result.

### Reliability and Correlation

Structured records with stable schemas are more reliable than loose files. A database row from a documented application schema is strong. A thumbnail in a cache has weaker meaning because many processes can create it.

Correlation improves findings. A note in a cloud export can be compared with a backup row. A message row can be compared with a notification record. A photograph can be compared with a media database entry. Each comparison preserves sources.

### A Worked Interpretation

Consider a synthetic messaging application. An examiner finds a database in an application directory. The database has a table with 200 rows. Each row has a timestamp, a participant, a body, and a status flag.

Observation: the database contains 200 rows with those fields. The file hash and path are recorded. Interpretation: the rows are message records created by that application, based on the schema and path. This is supported if the schema matches documented or tool-validated structure. Assumption: the device owner wrote the outgoing messages. This requires independent support.

Alternative explanations for the rows include restore from backup, sync from another device, and import from a third-party tool. The status flag may indicate delivery state reported by a service, not actual receipt by a person. The examiner writes these alternatives in the report.

Now suppose a second database in the same application contains 50 rows and is named with an archive suffix. The examiner does not assume the 50 rows are older. The archive may be a cache, a migration leftover, or an active store. File timestamps and schema content must decide.

### Method Selection

The acquisition method controls which application data is visible.

- A backup includes files that the backup rules allow. It may decrypt protected content.
- A logical query returns data through a content provider or supported interface.
- A file system extraction returns private files when access and keys permit.
- A cloud export returns records stored by a service.
- A physical copy returns encrypted blocks on a modern device.

The examiner chooses a method based on the device state and the question. A locked device may permit only a backup through a lawful password. An unlocked device may permit a full file system extraction. A cloud export may answer a question that the device cannot.

## Practical Implementation

### Lab Environment

Use an emulator or synthetic application data created for training. The following examples do not contact a device and do not contain real private data.

### Example: Inventorying Application Directories

```python
from pathlib import Path

root = Path.home() / "mobile-lab" / "app-data" / "data"
target = Path.home() / "mobile-lab" / "app-data" / "app-inventory.txt"

rows = []
for app_dir in sorted(root.iterdir()):
    if not app_dir.is_dir():
        continue
    files = [p for p in app_dir.rglob("*") if p.is_file()]
    rows.append(f"{app_dir.name}\t{len(files)} files")

target.write_text("\n".join(rows) + "\n", encoding="utf-8")
print("\n".join(rows))
```

Purpose: the script counts files per application directory. Dependencies are the Python standard library. Installation: none. Expected output is one line per application with a name and count. Interpretation: the count describes the extraction, not the whole device. Errors: a missing root directory raises `FileNotFoundError`. Limitations: the script does not identify file types or validate application names.

Validation status: NOT_TESTED.

### Example: Querying a Synthetic Preferences File

```python
import plistlib
from pathlib import Path

source = Path.home() / "mobile-lab" / "app-data" / "com.example.test.plist"
with source.open("rb") as handle:
    settings = plistlib.load(handle)

for key in sorted(settings):
    print(f"{key} = {settings[key]!r}")
```

Objective: the script prints keys and values from a synthetic property list. Expected output is one line per key. Interpretation: each value is a setting recorded by the application. A setting does not prove when the user changed it. Error handling: an invalid property list raises an exception. Limitations: binary values may need a second parser.

Validation status: NOT_TESTED.

### Command Notes

The inventory script walks every file under the application root. On a large extraction this can be slow. It also follows no symbolic links by default, which avoids loops. A path with restricted permissions may raise an error. The script does not catch that error, so a partial run stops. This is deliberate. A partial list should not be treated as a complete list.

The property list script reads bytes and parses structured data. It handles both XML and binary property lists. A file that is not a property list raises an exception. That exception is useful information. It tells the examiner that the assumed format was wrong. Do not suppress it and continue with an empty result.

Both scripts write derived files into the same root folder as the input. In casework, derived output must go to a separate folder. The lab example uses a simplified layout for clarity.

## Advanced Topics and Limitations

### Credential and Token Storage

Applications often store tokens rather than passwords. A token is a credential issued by a service after a successful login. It may allow the application to access an account without asking the user again. Tokens appear in preferences, databases, keychains, and keystores.

A token shows that an account was linked to the application at some point. It does not prove that the account was used at a particular time. Tokens can be refreshed, revoked, copied during a restore, or synced through a cloud keychain. The examiner reports the presence of a token as a state observation.

Sensitive credentials are stored in protected facilities. iOS uses the keychain. Android uses the Keystore system, sometimes backed by hardware. A file system extraction may show that a credential exists without exposing its value. The examiner does not attempt to recover plaintext secrets without lawful authority.

### Multi-User and Work Profiles

Android work profiles create a second application data area under a different user identifier. An examiner who checks only user zero will miss work applications. iOS uses a different model with managed containers. In both cases, the examiner enumerates all profiles before concluding that an application was not installed.

### Application Version and Schema Changes

An application update can add, remove, or rename tables. A parser written for one version may fail silently on another. The examiner records the application version and validates the parser against a synthetic database from that version.

### Anti-Forensic Indicators

Indicators include application directories with no databases where one is expected, databases with unusual gaps in row identifiers, and cache directories that have been emptied. Each has benign explanations such as update, uninstall, or storage pressure. Report as observations.

### Large-Scale Parsing

A case may involve dozens of applications. Manual examination does not scale. Tools such as ALEAPP for Android and iLEAPP for iOS run many artifact modules over an extraction. ALEAPP accepts a folder, ZIP, TAR, or raw image. iLEAPP accepts a folder, ZIP, TAR, gzip file, backup folder, or single file. Both produce HTML, TSV, and timeline output.

A tool result is derived output. The examiner records the tool name, version, input type, modules run, and output location. A negative result from a tool is not proof that an artifact does not exist. Validate the tool on a synthetic extraction with known content.

When writing custom parsers, store output in a common schema with fields for source path, artifact type, timestamp, and value. Preserve the original value next to the converted one. Keep each parser idempotent so that a rerun produces the same result.

### Validation Notes

A training workflow should be verified before reliance. Create a synthetic application directory with a known database, preference file, and cache file. Run the inventory script and confirm the file counts. Run the property list script and confirm the values. If a tool is used, confirm that it reports the known records. Record the validation result in the lab notes.

### Limits to State

- The acquisition method determined which application directories were visible.
- Backup rules excluded some files by design.
- Cloud sync may hold records absent from the device.
- Application schemas depend on the installed version.
- The examples are synthetic and were not executed for this note.

### Closing Practice Note

When two sources disagree, keep both. A preference value and a database row may reflect different moments. A cloud record and a local row may reflect different devices. Merging them too early hides the evidence that explains the difference.

### One More Distinction

An application preference and an application database may hold different versions of the same setting. The preference may be a cache of a value stored in the database. Report both fields with their paths. A single value chosen from the two may be wrong.

## Summary

Application data holds the user records that most investigations need. Android stores it in package directories, and iOS stores it in containers resolved through manifests. SQLite, XML, property lists, and caches each carry different meaning. An examiner maps files to applications, records versions and methods, and states the limits created by backup rules, sync, and encryption.

The most important habit is to keep the source next to the finding. A row without its database path, a setting without its preference file, and a cache file without its application identifier are weak observations. With those details attached, the same record becomes repeatable and useful.

## References

- [Android Developers: Data and file storage overview](https://developer.android.com/training/data-storage) — Google. Accessed 2026-11-27.
- [Android Developers: Back up user data](https://developer.android.com/guide/topics/data/backup) — Google. Accessed 2026-11-27.
- [Apple Developer documentation](https://developer.apple.com/documentation/) — Apple. Accessed 2026-11-27.
- [Apple Platform Security](https://support.apple.com/guide/security/welcome/web) — Apple. August 2026 edition. Accessed 2026-11-27.
- [SQLite documentation](https://www.sqlite.org/docs.html) — SQLite Consortium. Accessed 2026-11-27.
- [ALEAPP: Android Logs Events And Protobuf Parser](https://github.com/abrignoni/ALEAPP) — Abrignoni and contributors. Accessed 2026-11-27.
- [iLEAPP: iOS Logs, Events, And Plist Parser](https://github.com/abrignoni/iLEAPP) — Abrignoni and contributors. Accessed 2026-11-27.
- [NIST SP 800-101 Rev. 1, Guidelines on Mobile Device Forensics](https://csrc.nist.gov/pubs/sp/800/101/r1/final) — NIST. May 2014. Accessed 2026-11-27.
