---
title: Logical Acquisition on Mobile Devices
aliases:
  - Mobile Logical Acquisition
  - Logical Extraction Mobile
tags:
  - digital-forensics
  - mobile-forensics
  - acquisition
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Module 09
difficulty: intermediate
---

# Logical Acquisition on Mobile Devices

> [!info]+ Key idea
>
> Logical acquisition reads data that the operating system exposes through supported interfaces. It works on locked devices in some conditions and produces interpretable files, but it does not recover deleted data, hidden partitions, or raw encrypted blocks.

Logical acquisition is the most common mobile acquisition method today. It uses supported interfaces such as the Android Debug Bridge, content providers, backup services, and vendor tools. It is less invasive than physical acquisition and more likely to work on modern encrypted devices. This note explains the workflow, its evidence, and its limits. Related notes include [[File-System-Acquisition-Mobile]], [[Physical-Acquisition-Mobile]], and [[Mobile-Backups]].

## Fundamentals

### Definition and Purpose

Logical acquisition is the process of copying data through an operating system interface. The interface returns files or records as the system chooses to expose them. The examiner receives a set of files, a database export, or a report.

The purpose is to obtain interpretable evidence without bypassing device security. A logical acquisition can work on a device that would resist a raw storage copy. It preserves the original device when performed carefully.

### When to Use Logical Acquisition

Logical acquisition is preferred when the following conditions hold.

- The device is supported by the tool and OS version.
- The device is unlocked or a lawful backup password is available.
- The evidence needed is in application data or shared media.
- The original device must remain unchanged.
- Time and equipment for physical methods are unavailable.

It is not suitable when deleted data or unallocated space is required.

### Key Terms

- Interface is a supported way to request data from the operating system.
- Content provider is an Android component that exposes structured data.
- Backup service is a system service that produces a filtered copy.
- Agent is software that runs on the device and returns selected files.
- Snapshot is the state returned at query time.
- Derived output is data produced by a tool rather than copied from storage.
- Coverage is the set of artifact types a method can reach.

### Acquisition Paths

| Path | Interface | Requires unlock | Coverage |
|---|---|---|---|
| Android debug bridge file pull | adb shell or sync | Usually yes for private data | Selected files |
| Android content provider query | Provider API | Depends on permission | Structured records |
| iOS local backup | Finder or iTunes backup service | Password may suffice | Selected files |
| Vendor logical tool | Vendor interface | Varies | Tool defined |
| Management agent | MDM or enterprise API | Depends on enrolment | Policy defined |

## Technical Internals

### The Acquisition Workflow

The following diagram shows the main acquisition paths and the decision points that lead to a logical acquisition.

```mermaid
flowchart TD
  START["Document device state"] --> LOCK{"Device accessible"}
  LOCK -->|No| BACKUP["Attempt lawful backup"]
  LOCK -->|Yes| METHOD{"Choose method"}
  METHOD -->|Supported interface| LOGICAL["Logical acquisition"]
  METHOD -->|Elevated file access| FS["File system acquisition"]
  METHOD -->|Raw storage required| PHYS["Physical acquisition"]
  BACKUP --> LOGICAL
  LOGICAL --> VERIFY["Hash and verify output"]
  FS --> VERIFY
  PHYS --> VERIFY
  VERIFY --> REPORT["Document coverage and limits"]
```

The diagram starts with documentation of the device state. If the device is not accessible, a lawful backup may still be possible. If it is accessible, the examiner chooses a method based on the question and the device. Logical acquisition uses a supported interface. File system acquisition uses elevated file access. Physical acquisition targets raw storage. All paths converge on verification and reporting. The right side is not a ranking. A method is chosen for a reason, and the reason belongs in the report.

### Android Debug Bridge

The Android Debug Bridge, shortened to ADB, is a command line tool that communicates with a device through a daemon. It supports file transfer, shell commands, and package queries. A device must have USB debugging enabled and the connection must be authorized on the test device.

On a production device, ADB runs with normal application privileges. It cannot read another application's private files. On a userdebug build or a rooted lab device, elevated access may be available. The examiner must distinguish these cases in the record.

A file pull copies the bytes returned by the interface. It does not recover deleted rows. It does not include unallocated space. The output is a set of files in the working folder.

### Content Providers

Android content providers expose structured data such as contacts, media, and call logs. A query returns rows through a defined interface. The examiner records the query and the provider URI. A content provider may filter rows or hide internal columns. The result is a view, not the underlying database.

### iOS Backup as Logical Acquisition

A local iOS backup is a logical acquisition. The backup service reads files through the operating system and writes them into a backup folder. The examiner parses the manifest to resolve hashed names. The result contains selected files and databases. It does not contain caches, system partitions, or unallocated space.

### Vendor Tools and Agents

A vendor tool may use a supported interface or install an agent. An agent can return more files than a standard backup. It also changes the device by installing software. That change must be documented. An agent should be used only when the method is validated and authorized.

### Volatile Output

Some logical output is a snapshot of running state. A process list or a settings dump is not a stored file. It must be saved and hashed immediately. The report must label it as volatile output. A later examiner cannot reproduce it from the device.

## Forensic Analysis

### Observable Evidence

Logical acquisition returns files, database rows, settings values, and metadata. Each is an observation with a limit.

A file in the output was exposed by the interface. It does not prove that no other files existed. A row from a provider query is a view. It does not prove that the underlying table had no other rows.

### Coverage and Gaps

Coverage depends on the interface. A backup excludes caches. A provider query exposes only defined columns. A file pull reaches only paths the process can read. The examiner writes a coverage statement listing what was collected and what was not.

A negative result must be interpreted through coverage. An application database absent from a backup may be excluded by rule. A message row absent from a provider query may be filtered by the provider.

### Supported and Unsupported Conclusions

A logical acquisition containing a message database supports the conclusion that the interface returned that database. It does not prove that the device had no other message stores. A file with a timestamp supports the conclusion that the file held that value. It does not prove when a person acted.

### Reliability and Correlation

Structural metadata from the backup service is reliable. Application content is user-controlled. A volatile dump is a snapshot. A hash match between a logical file and a file from another method is strong evidence of identity.

## Practical Implementation

### Lab Environment

Use a personal test device with no private data. The following commands are read-only on the test device.

### Example: Pulling a Synthetic File Set

```bash
#!/usr/bin/env bash
# Authorized lab device only.
set -euo pipefail

work="$HOME/mobile-lab/logical/working"
mkdir -p "$work"

adb devices -l > "$work/device-list.txt"
adb shell pm list packages -3 > "$work/packages.txt"
adb pull /sdcard/DCIM "$work/DCIM" || true

find "$work" -type f | wc -l
```

Purpose: the script records device identity, packages, and shared media. Syntax: `adb pull` copies a path from the device. Privileges: no root is required for shared media. Expected output: a file count. Errors: an unauthorized device produces a message. Limitations: the pull reaches shared storage only. It does not include private application data.

Validation status: NOT_TESTED.

### Example: Hashing the Output

```python
import hashlib
from pathlib import Path

root = Path.home() / "mobile-lab" / "logical" / "working"
target = Path.home() / "mobile-lab" / "logical" / "derived" / "hashes.sha256"
target.parent.mkdir(parents=True, exist_ok=True)

lines = []
for path in sorted(root.rglob("*")):
    if path.is_file():
        digest = hashlib.sha256(path.read_bytes()).hexdigest()
        lines.append(f"{digest}  {path.relative_to(root)}")

target.write_text("\n".join(lines) + "\n", encoding="utf-8")
print(f"Hashed {len(lines)} files")
```

Objective: the script hashes every collected file. Expected output is a count and a manifest file. Interpretation: a manifest supports integrity after collection. Error handling: a permission error stops the run. Limitations: the script reads each file fully into memory, which may be slow for large media.

Validation status: NOT_TESTED.

## Advanced Topics and Limitations

### Lock State

A locked device may still permit a backup. An unlocked device usually permits more logical methods. A device that reboots during acquisition can lose access. Record state at the start and end.

### Combining Methods

A logical acquisition can be combined with a cloud export. The two sources cover different gaps. Each is documented separately. A combined timeline must label each entry with its source.

### Limits to State

- The method returned only what the interface exposed.
- Deleted data and unallocated space were not collected.
- Volatile output was saved as analytical data.
- Lock state and OS version limited coverage.
- The examples are synthetic and were not executed for this note.

## Advanced Depth and Practice

### Evolution of Logical Acquisition

Early mobile acquisition was mostly logical. A vendor cable tool requested a fixed set of fields from a feature phone. The tool returned contacts, calls, and messages. There was no raw storage access and no file system view.

Smartphones required richer interfaces. Android exposed content providers and a debug bridge. Apple exposed a backup service. Tools adapted by reading those interfaces. The result was more data but still a filtered view.

Encryption changed the balance. Physical acquisition declined because raw storage became ciphertext. Logical acquisition became the primary method. A logical method works because the operating system can decrypt content for authorized processes. The examiner inherits that access but not the keys.

### Interface Coverage in Detail

A file pull through a debug bridge returns bytes for a path. It does not include deleted data or unallocated space. It may not include private application directories on a production device. A content provider query returns rows defined by the provider. It may filter or rename columns.

A backup service returns files according to rules. It excludes caches and may encrypt. A vendor tool may use a privileged interface and return more. An agent may stream selected files. Each interface has a scope that must be written in the report.

A useful coverage statement lists the interfaces used and the artifact types each returned. It also lists artifact types that were not collected. A reader can then judge a negative result.

### Android Debug Bridge Details

The debug bridge consists of a client on the workstation, a server process, and a daemon on the device. A connection must be authorized on the device. USB debugging must be enabled. A device that shows an authorization prompt requires action by the device owner.

On a production build, the daemon runs as a normal user. It cannot read other applications' private files. On a userdebug or engineering build, elevated access may be available. The examiner records the build type. A method that works on a lab build may fail on evidence.

Common commands include listing devices, listing packages, pulling files, and reading properties. Each command returns volatile output. Save and hash that output immediately.

### Content Provider Queries

A content provider defines a URI and a set of columns. A query returns rows through the provider's logic. The provider may apply permissions. It may return a subset of the underlying database. The query string belongs in the report.

A provider query is useful for contacts, calls, messages, and media. It is less useful for application-specific data that has no provider. A file system extraction reaches those stores when access permits.

### iOS Backup as a Logical Path

A local iOS backup is a logical acquisition. The backup service reads files through the operating system and writes them with hashed names. The examiner uses the manifest to resolve paths. The backup excludes caches and may be encrypted.

An encrypted backup requires a lawful password. Without it, a parser may list files but not read protected content. The examiner documents the limit. The backup date is not the event date.

### Agent-Based Logical Collection

An agent runs on the device and returns selected files. It may use a privileged interface or a supported service. Installing the agent changes the device. The change must be documented and authorized.

An agent is useful when a standard backup is too narrow. It can target specific application directories. The examiner validates the agent on a disposable device and records the version.

### Volatile Output Handling

A process list, a settings dump, or a property listing is not a stored artifact. It exists only because the tool asked for it. The output must be saved and hashed. The report labels it as volatile output captured at a stated time.

A later examiner cannot reproduce volatile output from the device. The saved file is the only record. Its integrity matters as much as a copied database.

### Validation and Reporting

Validate a logical method on a device with known content. Confirm that the expected files appear. Record failed paths. A method that silently skips directories is unreliable.

A report should name the interface, the tool and version, the device state, the query or command, and the coverage limits. Each artifact is cited with its source path.

### What Logical Acquisition Cannot See

A logical method has structural blind spots. It does not see deleted rows in free pages. It does not see unallocated space. It does not see hidden partitions. It does not see data in RAM unless the tool explicitly captures it. It does not see a file that the interface filters.

These blind spots matter when the case question concerns deletion or concealment. An examiner who needs deleted data must use a different method or report the limit. A logical result cannot be stretched to answer a question it was never able to answer.

A cloud service may hold records that the interface never exposed. A device that syncs may show only recent rows. The logical view and the cloud view must be compared separately.

### Device State and Method Choice

A locked device that has never been unlocked since boot exposes little through supported interfaces. A locked device that was unlocked after boot exposes more. An unlocked device exposes the most. A reboot moves the device backwards.

The examiner records the state before choosing a method. A backup may be the only option for a locked device with a lawful password. A file system method may work on an unlocked device. A physical method is rarely useful on a modern encrypted device.

### Lockout and Network Isolation

A device that receives notifications may change state during acquisition. Network isolation limits that change. A Faraday bag blocks signals but may hide the screen and heat the device. Airplane mode requires interaction and changes a setting. Each choice is recorded.

A device may be subject to remote wipe through management software. Isolation reduces that risk. The examiner does not assume that isolation is always appropriate. The decision belongs in the case plan.

### Common Student Errors

The first error is treating a logical file set as a complete device copy. It is not. The second error is forgetting to save volatile command output. A process list displayed in a terminal is lost when the terminal closes. The third error is using a method validated on a lab build on a production device without checking.

A fourth error is pulling from shared storage only. Private application data is often the richest source. A logical method that cannot reach it has a narrow coverage statement.

### Documentation Template

A careful record reads as follows. "Method: debug bridge file pull and package listing. Interface: standard user daemon, no elevated access. Device state: unlocked, time since boot recorded. Commands and queries: listed in appendix. Tool version: recorded. Output hashed before analysis. Coverage limit: private application directories not reachable through this interface; deleted data and unallocated space not collected." This is repeatable and honest.

### Comparison with Adjacent Methods

Logical acquisition, file system acquisition, and physical acquisition answer different questions. Logical acquisition is safe and supported but narrow. File system acquisition is broad but needs access and keys. Physical acquisition is raw but usually encrypted.

A case may use more than one. A backup may provide decrypted records from a locked device. A file system extraction from another unlocked device may provide caches. A cloud export may provide deleted messages. The examiner labels each source and does not merge them without explanation.

### Correlation Across Logical Sources

Two logical sources can be compared by hash. A file from a backup and a file from a debug bridge pull with the same hash are the same bytes. A difference may reflect a different time or a different interface view. The examiner records both.

A row from a content provider can be compared with a row from a backed-up database. The provider may show a filtered view. The database may show more columns. Both are observations. Neither is automatically complete.

### Scope Note

This note covers logical acquisition concepts and the required workflow diagram. File system methods are in [[File-System-Acquisition-Mobile]]. Physical methods are in [[Physical-Acquisition-Mobile]]. Backup formats are in [[Android-Backup-Formats]] and [[iOS-Backup-Formats]]. Use those notes rather than repeating their content.

### Final Review

Ask five questions of every logical acquisition. What interface was used? What was the device state? What command or query was recorded? What coverage limits apply? Was volatile output saved and hashed? A method without those answers is not repeatable.

### Evidence Integrity in Logical Acquisition

The original device is evidence. A logical method should not change it. Reading properties and pulling files are normally read-only. Installing an agent is not. Rebooting is not. Changing airplane mode is not. Each state change must be recorded with its reason.

The output is a set of files or a report. It must be hashed. A hash manifest of individual files is more useful than a single archive hash because it allows later verification. The working folder is separate from the original evidence record.

A matching hash supports integrity. It does not prove that the interface returned a complete view. Coverage is a separate question from integrity.

### Practical Command Notes

The `adb devices -l` command lists connected devices and their state. An `unauthorized` entry means the device has not approved the connection. A `device` entry means the connection is ready. An `offline` entry means the daemon is not responding.

The `adb pull` command copies a path from the device. A permission error means the daemon lacks access. On a production build, private application directories produce this error. The examiner records it rather than trying to guess another path.

A `pm list packages` command returns installed package names. A package list from a running device reflects current state. A cloud backup package list may reflect an earlier state. They are different sources.

### Final Review Questions

Which interface was used? What was the device state? Which command or query was recorded? What coverage limits apply? Was volatile output saved and hashed? A logical acquisition without those answers is not repeatable.

### Closing Reflection

A logical method is safe and supported, but it is a view. The examiner names the view. A file pulled through an interface is evidence that the interface returned it. It is not evidence that no other file existed.

### Additional Practice Note

A student may be tempted to compare a logical output with a backup and treat the union as complete. The union of two filtered views is still filtered. Each view has its own rules. The report should keep them separate and describe the combination as a correlation, not a complete image.

## Case Study: A Locked Device and a Content Provider

A synthetic device is locked but was unlocked earlier in the day. An examiner uses a logical method. A content provider query returns call rows. An attempt to pull an application database fails with a permission error.

The observations are the device state, the query string, the returned call rows, and the failed path. The interpretation is that the interface exposed call history but could not reach private application storage. The assumption that the messaging application had no data is not supported.

Alternative explanations for the failed path include a production build without elevated access and an application directory that does not exist. The examiner checks the package list and the build type. The report states the coverage limit for private application data.

A backup is then collected as a second source. It contains the messaging database. The two sources are reported separately with their own times. The case shows that a logical result is a view through one interface, not a statement about the whole device.

### Review Questions

Which interfaces support logical acquisition on Android? Why does a content provider return a view rather than a whole table? How does a local iOS backup qualify as logical acquisition? Why must volatile output be saved and hashed? What coverage limits apply to every logical method? Answering these questions confirms the workflow.

A student who can answer them will write a coverage statement next to every negative result. That is the habit that keeps a logical examination honest.

### Final Note on Documentation

A logical acquisition is defined by its commands and queries. Save them verbatim. A paraphrase can hide a filter. A reader who has the exact command can repeat the collection on a lab device and compare the result.

### Final Note on Device Interaction

Every interaction with a live device is a potential state change. A tap can unlock a screen. A button press can wake a camera. A connection prompt can alter a setting. The examiner interacts only as needed and records each action. This is why the case plan lists the exact commands before work begins.

### Closing Note on Method Choice

The least invasive method that answers the question is the right method. A logical acquisition often answers it. When it does not, say why and move to the next method. A method log that shows that sequence is a sign of disciplined work.

### Final Note on Evidence Separation

The original device, the logical output, and the parsed report are three different things. Keep them in separate folders. Hash the output. Label the report as derived. A reader who sees them together can trace each finding back to the collection.

### Final Note on Repetition

A repeatable method is more valuable than a clever one. The exact command, the device state, and the tool version are enough for a second examiner to try again. Clever steps that are not recorded cannot be repeated.

## Summary

Logical acquisition reads data through supported interfaces. It is safe, repeatable, and often the only working method on modern devices. Its weakness is coverage. An examiner records the interface, the query, the state, and the gaps in every report.

## References

- [Android Debug Bridge documentation](https://developer.android.com/studio/command-line/adb) — Google. Accessed 2026-11-27.
- [Android Developers: Content providers](https://developer.android.com/guide/topics/providers/content-providers) — Google. Accessed 2026-11-27.
- [Apple Platform Security](https://support.apple.com/guide/security/welcome/web) — Apple. August 2026 edition. Accessed 2026-11-27.
- [NIST SP 800-101 Rev. 1, Guidelines on Mobile Device Forensics](https://csrc.nist.gov/pubs/sp/800/101/r1/final) — NIST. May 2014. Accessed 2026-11-27.
- [iLEAPP: iOS Logs, Events, And Plist Parser](https://github.com/abrignoni/iLEAPP) — Abrignoni and contributors. Accessed 2026-11-27.
- [ALEAPP: Android Logs Events And Protobuf Parser](https://github.com/abrignoni/ALEAPP) — Abrignoni and contributors. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
