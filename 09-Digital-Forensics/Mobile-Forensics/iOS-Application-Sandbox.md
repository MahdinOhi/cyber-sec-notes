---
title: iOS Application Sandbox
aliases:
  - iOS App Sandbox
  - iOS Container Security
tags:
  - digital-forensics
  - mobile-forensics
  - ios
  - sandbox
type: architecture
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Android and iOS Depth
difficulty: intermediate
---

# iOS Application Sandbox

> [!info]+ Key idea
>
> The iOS sandbox confines each application to its own container and limits the system resources it can reach. For an examiner, the container explains how backup files map to applications and why one application's data is not visible to another.

> [!warning]+ Evidence integrity rule
>
> Preserve the original evidence. Analyze a verified working copy. Record the evidence identifier, hashes, tool names and versions, timezones, and every transfer. A matching hash supports integrity. It does not prove authenticity or correct collection.

---

## 1. Fundamentals: The iOS Container Model

iOS gives each application a private area called a container. The application can read and write files inside its container. It cannot read another application's container. The kernel enforces this boundary. The container holds the application bundle, its data, and its caches in separate subdirectories. This design is the application sandbox.

The sandbox exists to protect users from malicious or flawed applications. Without it, an application could read the data of every other application. It also protects the operating system from applications. Sandbox rules limit access to hardware, network, and system services. An application can request entitlements that grant extra access, but the system controls those grants.

For an examiner, the container model is the map of iOS application data. A backup presents each application's data in a directory whose name is a hash. The manifest maps that hash to the application's bundle identifier. An examiner who understands this mapping can find the data for a specific application. The sandbox also explains why a logical acquisition cannot simply list all files on the device.

A container is created when an application is installed. It stays with that application until removal. Files written by the application carry the container's identity through their original paths in a backup. An examiner uses those paths to attribute a file to an application. The attribution is a statement about ownership of a file, not about a person. Keep those two ideas apart.

Applications from one developer may share a group container. This is an intentional exception to single-application storage. A group container explains why two applications can hold the same file. An examiner should identify the group before assuming that both applications created the content. The group identifier is a configuration fact. It does not identify a person.

Hashed names in a backup are normal. They are derived from the original path by the backup process. An examiner should never try to guess a path from a hash. The manifest is the reliable map. A hashed name is not evidence that someone tried to hide a file. It is a storage convention.

Record the bundle identifier exactly as the manifest reports it. A display name may change between versions, but the identifier is the stable link between a container, a manifest entry, and a management record. Use the identifier in every finding that attributes a file to an application.

### 1.1 Core terminology

| Term | Meaning |
|---|---|
| Container | The private directory set assigned to an application |
| Bundle | The directory holding the application's executable and resources |
| Bundle identifier | The unique name of an application, such as `com.example.app` |
| Data container | The directory holding files created by the application |
| Entitlement | A signed permission that enables a protected capability |
| Sandbox profile | The rule set applied to an application process |
| Group container | A shared directory for applications in one group |
| Manifest | The backup file that maps hashed paths to original paths |

### 1.2 A simple example

A notes application has bundle identifier `com.example.notes`. Its data container holds a SQLite database. A weather application cannot read that database. When an examiner inspects a backup, the database appears under a directory named with a hash. The manifest maps that hash to `com.example.notes`. The examiner can then report that the database belongs to the notes application. The report cannot say who wrote the notes.

A second example involves a shared group. Two applications from one developer may share a group container. Both can read a file in that container. An examiner who finds the file in a backup should identify the group. This explains why two applications appear to hold the same data.

### 1.3 Why the sandbox matters in forensics

The sandbox defines ownership of data. It tells the examiner which application created a file. It also limits what a logical acquisition can see. A backup includes only data that the system allows to be backed up. Some files are excluded. An examiner should not treat a backup as a complete view of an application's container. The boundary is a system design feature, not an obstacle created by the examiner. Report it as a limitation of the method.

### 1.4 Evolution of the model

The iOS sandbox has been present since the first versions. Apple has expanded it over time with entitlements, group containers, and tighter controls on background activity. Data protection classes were added to encrypt files by class. Each change affects what an examiner can see. Identify the iOS version before applying a procedure from an older guide. A backup format from one generation may map files differently from another, so the manifest must be read with a tool that supports that version.

---

## 2. Technical Internals: Containers and Rules

### 2.1 Container structure

An application container has three main parts. The bundle directory holds the application code and resources. The data directory holds files created by the application. The cache directory holds temporary data. A backup usually includes the data directory and may include selected parts of the bundle. Cache files are often excluded.

### 2.2 Sandbox enforcement

The kernel applies a sandbox profile to each application process. The profile limits file system paths, system calls, and service access. An application cannot escape the container through ordinary interfaces. Entitlements can add specific capabilities, such as access to a shared group or to a hardware service. The profile is part of the operating system and is not a user setting.

### 2.3 Backup path mapping

In a backup, file names are hashed. The manifest maps each hashed name to its original relative path. The original path includes the container directory and the application bundle identifier. An examiner should read the manifest before interpreting any hashed file. A hashed name alone has no meaning.

The diagram below shows how a container appears in a backup.

```mermaid
flowchart TD
  APP["Application bundle identifier"] --> CONT["Data container directory"]
  CONT --> DB["SQLite database"]
  CONT --> PREFS["Preference plist files"]
  CONT --> CACHE["Cache files excluded from backup"]
  CONT --> GROUP["Optional group container"]
  DB --> HASH["Hashed file name in backup"]
  HASH --> MAN["Manifest maps hash to original path"]
  MAN --> IDENT["Examiner identifies owning application"]
```

The diagram shows that the manifest is the bridge between a hashed backup file and an application. Cache files are often absent. A group container can hold data reached by more than one application.

### 2.4 Data protection and file attributes

Files in a container carry a protection class attribute. The class decides when the file key is available. An examiner reading a backup may see the attribute in metadata. A file whose class required the device to be unlocked may be absent from a backup made while locked. Record the lock state with the backup.

### 2.5 Preferences and property lists

Applications store settings in property list files. These are structured files in XML or binary format. An examiner can read them with a plist tool. They often contain useful settings such as a last used account or a feature flag. A preference file is a fact about stored configuration, not proof of a person's action.

### 2.6 Group containers and app extensions

App extensions are small components that belong to an application family. They may run in a separate process but share a group container. An examiner can find data written by an extension in that container. The group identifier links the files to the application family. This explains how data can appear outside the main application container.

### 2.7 Exclusions from backup

Files marked as excluded from backup do not appear in a backup. They may still exist on the device. An examiner should state that a finding is about the backup. A missing file does not prove that the application never stored it. Another authorized source may contain it. Common exclusions include caches and large temporary files. Record which file types are excluded on the iOS version in the case so the limitation is specific.

---

## 3. Forensic Analysis: Mapping Containers

### 3.1 Observable evidence

Observations include container paths, bundle identifiers, file hashes, protection classes, preference keys, and manifest mappings. Each observation must keep its source.

- Observation: the manifest maps a hashed directory to `com.example.notes`.
- Interpretation: the files in that directory belong to the notes application.
- Assumption to avoid: assuming that all files ever created by the application are present.

### 3.2 Artifact creation and storage

Files are created in containers when applications run. Group containers hold data shared across an application family. Caches hold temporary copies. A backup captures a subset at a point in time. Record the backup method and time.

### 3.3 Supported conclusions

From a manifest mapping the examiner can support a claim about which application owned a file. From a preference key the examiner can describe a stored setting. From a protection class the examiner can describe key availability. None of these proves a person's action.

### 3.4 Unsupported conclusions and alternatives

A file in a container does not prove manual use. A group file may have been written by an extension. A missing cache file may result from backup exclusion. List alternatives.

### 3.5 Reliability and limitations

Manifest mapping is reliable when the backup is complete. A partial backup may omit entries. A tool may misread a binary plist. Correlate with other artifacts. Record tool versions.

### 3.6 Correlation with other evidence

Correlate container files with Keychain items from [[iOS-Keychain]] and databases from [[iOS-SQLite-Artifacts]]. Correlate bundle identifiers with MDM application lists from [[Mobile-Device-Management]]. Each source must be documented.

### 3.7 Worked example

An examiner finds a database in a backup. The manifest maps it to `com.example.notes`. The examiner reports that the backup contained a database belonging to that application. The examiner does not state who wrote the notes. The report notes that backup exclusions may mean other files are absent.

### 3.8 Documentation checklist

Record the backup hash, the bundle identifier, the original path from the manifest, the hashed path, the file hash, the protection class where available, and the tool version. Keep the raw manifest and the parsed mapping together. Record the backup type and the lock state at creation. Add the iOS version from the backup metadata so that exclusions and protection classes can be interpreted correctly.

---

## 4. Practical Implementation: Reading Containers

The commands below are for an authorized backup you created. Output shown is illustrative. Validation status is `NOT_TESTED`.

### 4.1 Reading the manifest

```bash
plutil -p backup_folder/Manifest.plist | head -40
sqlite3 backup_folder/Manifest.db "SELECT domain, relativePath FROM Files LIMIT 20;"
```

The first command reads the manifest plist. The second queries the manifest database for domains and paths. Expected output is a list of application domains and paths. Interpretation: the domain often corresponds to a bundle identifier. Errors: a missing manifest means an incomplete backup. Limitations: older backups use a different format.

### 4.2 Reading a preference plist

```bash
plutil -p backup_folder/AppDomain/com.example.app/Library/Preferences/com.example.app.plist
```

Expected output is a set of keys and values. Interpretation: these are stored settings. Errors: binary plists require a plist tool. Limitations: a value may be encoded by the application.

### 4.3 A Python manifest mapper

Objective: list domains and paths from a manifest database. Dependencies: Python 3.10 or later, standard library `sqlite3`.

```python
# NOT_TESTED - illustrative example for an authorized lab
import sqlite3
import sys
from pathlib import Path

db = Path(sys.argv[1]) / "Manifest.db"
conn = sqlite3.connect(f"file:{db}?mode=ro", uri=True)
for domain, path in conn.execute("SELECT domain, relativePath FROM Files LIMIT 50"):
    print(domain, "|", path)
conn.close()
```

The script opens the manifest read-only and prints domain and path pairs. Execution: `python3 manifest_map.py backup_folder`. Expected output is mapped paths. Interpretation: the domain identifies the application. Error handling: a missing table fails clearly. Evidence integrity: read-only access. Limitation: schema differs across iOS versions.

### 4.4 Working on copies

Never modify a backup in place. Copy it into a working directory and parse the copy. Hash the original before work begins. Store derived maps and tables separately. If a tool requires write access to a database, let it write to the copy only. Record the command and the tool version so the mapping can be reproduced. A backup is often the only evidence of an application's state, so protecting it is essential.

---

## 5. Advanced: Sandbox Evidence at Scale

### 5.1 Automation of container mapping

A script can parse the manifest, group files by domain, and produce a per-application inventory. Store the raw manifest and the derived table separately. Automation helps large backups. Review each application domain that is in scope.

### 5.2 Timeline construction

File timestamps in containers and plist dates can be placed on a timeline. Convert to one timezone and keep originals. A file timestamp records a file event. It does not prove a user action. Label each event with its source.

### 5.3 Cross-source correlation

Correlate container files with Keychain items and databases. Correlate bundle identifiers with management records. Agreement strengthens a finding. Disagreement may result from sync or backup timing.

### 5.4 Encrypted evidence

Files may be encrypted by protection class or by the application. A backup may omit files that were not accessible. Record what was collected and what could not be read. Do not attempt to defeat encryption.

### 5.5 Anti-forensic indicators

A container with few files, a missing group container, or an unusual bundle identifier deserves attention. Each has a legitimate explanation. Report observations and alternatives.

### 5.6 Large-scale processing

Fleet backups can be mapped with the same script. Store each derived inventory with the backup hash. Derived tables are analytical output. Keep raw backups untouched.

### 5.7 Research considerations

Container layouts change with iOS releases. Verify tool support on the version in the case. Treat new claims as hypotheses until tested.

### 5.8 Final caution

A container identifies an application. It does not identify a person. Keep each step of the reasoning visible. A report should show how a hashed file was mapped to a bundle identifier and what that mapping supports. It should then stop before claiming anything about a user without further evidence.

### 5.9 Bundle identifiers as anchors

A bundle identifier is the most useful anchor in iOS application analysis. It connects the container, the manifest, preference files, and management records. An examiner should record the exact identifier as reported, including case. Two identifiers that differ only in case are different names. Use the identifier to group artifacts rather than relying on a display name, which can change between versions.

### 5.10 Understanding group containers

A group container is shared by applications in the same group. It holds data that more than one application needs. An examiner who finds a group container should list the bundle identifiers that belong to it. The group identifier is a configuration fact. It explains shared access but does not prove that every member application used the data. Report the sharing capability, not a specific action.

### 5.11 Backup exclusions and their effect

Apple marks some files as excluded from backup. Caches and large temporary files are common examples. A backup therefore gives a partial view of a container. An examiner should not write that an application stored no data because a file type is missing from a backup. State that the file type is excluded from backup and that the backup cannot answer the question.

### 5.12 A case-style scenario

An authorized backup contains a database mapped to a notes application and a preference file with a last used account value. The examiner reports both as artifacts from that application. The examiner does not state who used the application. The report notes that caches are excluded from backups and that a physical image was not in scope. This keeps the finding inside the evidence.

### 5.13 Final integrity reminder

Preserve the backup, work on copies, hash outputs, and record the manifest mapping method. Separate what the manifest says from what the examiner inferred. State clearly when a file type was not available.

### 5.14 The three container locations in detail

A full installation creates more than one directory for an application. The bundle directory holds the signed executable and resources. It is installed by the system and is normally read-only to the application. The data directory holds documents, databases, and preferences created during use. The cache directory holds temporary files that the system may delete when storage is low. An examiner who understands these roles can predict which files a backup will include. Data files are usually included. Cache files are usually excluded. Bundle resources may be included as a small set of metadata files. Treating all three locations alike leads to wrong conclusions about what is missing.

### 5.15 Reading the manifest safely

The manifest is the key to a backup. It maps hashed file names to original paths and records file metadata such as size and modification time. An examiner should parse it read-only and keep the raw file unchanged. Different iOS versions use different manifest formats. A tool built for one version may fail on another. Record the iOS version from the backup metadata beside the manifest output. If a tool reports no files, check the format before concluding that the backup is empty.

The manifest may also record the domain of each file. A domain often corresponds to an application bundle identifier. Group containers appear under different domain names. An examiner should list all domains and group them before selecting the ones in scope. This prevents missing data that sits under a group domain rather than the main application domain.

### 5.16 Entitlements and their forensic meaning

An entitlement is a signed permission embedded in the application. It enables a specific capability, such as access to a group container, the camera, or a background mode. An examiner who reads entitlements gains a list of capabilities the application was allowed to use. The entitlement is a configuration fact. It does not prove that the capability was used. An application may hold a camera entitlement and never open the camera. Pair the entitlement with artifact evidence before making a stronger claim.

### 5.17 App extensions and where they write data

App extensions run as separate processes but belong to an application family. They often write into a shared group container. An examiner who finds an unfamiliar file in a group container should consider an extension as the source. The extension has its own bundle identifier. Record both the extension identifier and the group identifier. This explains how data reached the container without the main application being active. It does not identify a person.

### 5.18 Backup scope and its limits

A backup is created by a defined process. It collects files that the system marks as eligible. It does not collect everything on the device. Files excluded from backup, files in protected classes that are unavailable at backup time, and files deleted before backup will be absent. An examiner should describe findings as backup contents. If the question requires deleted files or excluded caches, the backup cannot answer it. State that plainly and consider another authorized source.

### 5.19 Preference files as evidence

Preference files are property lists that hold application settings. A key may store the last account used, a display setting, or a flag that a feature was enabled. These files are small but can be informative. An examiner should read them with a plist tool and record the exact keys and values. A value may be encoded by the application, in which case it should be reported as an opaque value. Do not guess at encoded content. Pair a preference with a database row where possible.

### 5.20 Working with hashed paths

Every file in a modern backup has a hashed name. The hash is derived from the original path. An examiner should never try to infer the original path from the hash. Use the manifest instead. Record both the hashed path and the original path in the notes. This lets another examiner locate the same file. Hashed names are normal and are not evidence of an attempt to hide data.

### 5.21 Cross-application data movement

An application can receive data from another application through a sharing interface. The receiving application then stores its own copy in its container. An examiner who finds similar files in two containers should consider sharing rather than assuming both applications created the content. The sharing interface is an explicit path. It does not imply a sandbox failure. Record the observation and describe the possible routes.

### 5.22 A second worked example

An authorized backup contains a group container with a database. The manifest maps the container to a group identifier shared by two applications. One application has a camera entitlement. The database contains image metadata. The examiner reports that the backup contained the database in the group container and that the group was shared by two applications. The examiner does not state that a person took a photo. The entitlement shows capability, not use. The report lists the two applications and the group identifier as configuration facts.

### 5.18a The role of the media directory

Some shared media appears under a path presented to users as photos or files. Applications reach it through system interfaces rather than direct paths. An examiner may find media records in a backup even when the application's data container has no media files. The media path is a shared area with its own metadata database. Record the source of each media file. A file in shared media does not identify the application that created it without metadata or a system record.

### 5.18b Consequences of backup timing

A backup taken at one moment may not represent earlier states. An application may have stored a file and then deleted it before backup. A preference may have changed. A group container may have been cleared. An examiner should record the backup time and describe findings as the state at that time. A timeline built from backup contents cannot reach events earlier than the oldest surviving file. State that limit when writing conclusions about activity.

### 5.23 Final reporting guidance

A sandbox finding should name the bundle identifier, the original path, the hashed path, and the source of the mapping. It should state whether the file came from a data container, a group container, or a bundle. It should describe the interpretation and the limits. A reader should be able to follow the path from a hashed backup file to an application name without guessing.

> [!note]+ Key limitation
>
> Analyze only backups and devices you are authorized to examine. Do not attempt to escape a sandbox or access another person's private data. All examples here assume an authorized backup you created.

---

## References

- [App Security Overview](https://support.apple.com/guide/security/app-security-overview-sec58d6a6051/web) — Apple. Accessed 2026-11-27.
- [Apple Platform Security](https://support.apple.com/guide/security/welcome/web) — Apple. Accessed 2026-11-27.
- [Data Protection Overview](https://support.apple.com/guide/security/data-protection-overview-secf6276da5a/web) — Apple. Accessed 2026-11-27.
- [App Groups](https://developer.apple.com/documentation/bundleresources/entitlements/com_apple_security_application-groups) — Apple Developer. Accessed 2026-11-27.
- [About Backups](https://support.apple.com/en-us/108935) — Apple. Accessed 2026-11-27.
- [NIST SP 800-101 Rev. 1, Guidelines on Mobile Device Forensics](https://csrc.nist.gov/pubs/sp/800/101/r1/final) — NIST. May 2014. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [SWGDE Digital Evidence Guidance](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
