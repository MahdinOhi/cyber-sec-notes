---
title: iLEAPP
aliases:
  - iOS Logs Events And Plists Parser
  - iOS LEAPP
tags:
  - digital-forensics
  - mobile-forensics
  - tool
  - ios
  - artifact-parser
type: tool
category: mobile-forensics
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# iLEAPP

> [!info]+ Key idea
>
> iLEAPP is an iOS and iPadOS artefact parser that converts an extraction or backup into HTML, TSV, timeline, KML, and LAVA reports. In forensics it produces structured leads from a working copy while the acquisition method and device lock state define the limits of the evidence.

## 1. Fundamentals

### Definition and purpose

iLEAPP stands for iOS Logs, Events, And Plists Parser. It is part of the LEAPP family maintained by Alexis Brignoni and contributors under the MIT licence. The tool parses iOS and iPadOS extractions and produces reports. The documented support range covers iOS and iPadOS 11 through current versions.

The tool reads artefacts such as call logs, messages, contacts, Safari history, location data, health data, Wi-Fi information, and application databases. Each artefact is a module that declares file paths and a processing function. Reports are emitted in several formats so that an analyst can read tables, build timelines, and plot locations.

iLEAPP is a parser, not an acquisition tool. It cannot unlock a device or bypass [[iOS-Data-Protection]]. It consumes an extraction made by a lawful and documented method. The quality of the report depends on that extraction. See [[iOS-Backups]] and [[Logical-Acquisition-Mobile]].

### Why the tool exists

iOS stores evidence in SQLite databases, property list files, binary plists, and compressed archives inside app sandboxes. Manual review is slow and error prone. iLEAPP automates path discovery and conversion, then produces a consistent report with source paths.

The LEAPP family shares a module architecture. A contributor can add support for a new app without rewriting the framework. The artefact list is published at leapps.org/artifacts and should be consulted for the deployed version. Coverage changes over time, so the tool version and module set belong in the case record.

### Terminology defined at first use

- Plist: a property list file used by Apple operating systems for structured configuration and data.
- SQLite: an embedded database format common in iOS applications. See [[SQLite-Forensics]].
- iTunes or Finder backup: a backup created through Apple's tooling, with hashed filenames when not encrypted with a known structure.
- LAVA: the LEAPP Analytic Viewing Application report format.
- Unified Log: the modern macOS and iOS logging system parsed by bundled helpers.
- KML: Keyhole Markup Language for geographic display.
- Working copy: a verified duplicate of evidence. See [[Original-vs-Forensic-Image-vs-Working-Copy]].

### Supported operating systems and evidence formats

Pre-built releases exist for Windows x64 and ARM, macOS Intel and Apple Silicon, and Linux x64 and ARM. From source, the tool needs Python 3.11 to 3.15 and tkinter for the GUI on Linux. Official AppImages are built on Ubuntu 22.04 and need glibc 2.35 or newer.

| Input type | Flag | Notes |
|---|---|---|
| Filesystem folder | `-t fs` | Files with normal names and paths |
| ZIP archive | `-t zip` | Common extraction format |
| TAR or TAR.XZ | `-t tar` | Compressed TAR is expanded once into the report folder |
| GZIP archive | `-t gz` | Compressed archive |
| iTunes or Finder backup | `-t itunes` | Hashed paths; supports encrypted backups with a password |
| Single file | `-t file` | One artefact file |
| Raw image | `-t raw` | Disk and VM images read in place |

The `itunes` input type is important because Apple backups rename files using hashes. iLEAPP resolves those names through the backup manifest. An encrypted backup requires `--itunes_password` on the CLI or a GUI prompt. Record how the password was obtained and handled.

### A simple example

An examiner has an authorised encrypted iTunes backup from a test device. They copy the backup folder to a working directory and hash it. They run iLEAPP with `-t itunes` and pass the password by a documented option. They review call logs in the HTML report and verify one call against the source SQLite database with [[SQLite-Browser]]. The original backup is unchanged.

## 2. Technical internals

### Architecture and components

iLEAPP follows the shared LEAPP design. Modules are loaded dynamically and matched against the input file set. The diagram shows the report path.

```mermaid
flowchart TD
  A["iOS extraction or backup working copy"] --> B["Input reader"]
  B --> C["File index and backup name resolution"]
  C --> D["Artefact modules"]
  D --> E["Path pattern matches"]
  E --> F["Processing functions"]
  F --> G["SQLite and plist helpers"]
  G --> H["Rows and typed headers"]
  H --> I["HTML TSV timeline KML and LAVA writers"]
  I --> J["Report output directory"]
  F --> K["Run log"]
```

The input reader presents files. For backups, a name resolution step maps hashed filenames to logical paths. Modules declare paths and processing functions. Helpers read SQLite databases and plist files, convert timestamps, and check media. Typed headers control rendering. Writers produce the report formats. The run log records which files were read.

### Modules and output control

Each module has an `__artifacts_v2__` block and decorated functions. The block defines name, description, author, creation and update dates, requirements, category, notes, paths, output types, and an icon. Output types can be `standard`, `all`, or a list such as `html`, `tsv`, `timeline`, `lava`, and `kml`.

The CLI supports profiles and case data files. `-m` loads a `.ilprofile` to limit which modules run. `-d` loads a `.lcasedata` file. `-p` writes all artefact search paths to `path_list.txt`, which is useful for confirming what the tool will look for. `-c` starts a wizard to create a profile or case data file.

`--html_row_limit` controls when a large artefact table is omitted from HTML and pointed to LAVA or TSV instead. The default is 50000; setting it to 0 writes every table. Record this choice, because an analyst reading only HTML may miss a large artefact entirely.

### Installation and dependencies

Pre-built releases are recommended. Each release includes `SHA256SUMS.txt` for verification. On Linux, use the AppImage or install a native package where available. From source, clone the repository, create a virtual environment, and install `requirements.txt`. Running the Unified Log parser from source requires an additional fetch step documented by the project.

### Interface

iLEAPP has a GUI and a CLI. Starting the binary without arguments opens the GUI. Supplying arguments runs the CLI.

| Argument | Meaning | Notes |
|---|---|---|
| `-t` | Input type | Required for a parse run |
| `-i` / `--input_path` | Input path | File or folder |
| `-o` / `--output_path` | Output folder | Must already exist |
| `-w` / `--wrap_text` | Disable text wrapping | Presentation only |
| `-m` / `--load_profile` | Profile file | Limits modules |
| `-d` / `--load_case_data` | Case data file | Adds saved configuration |
| `--custom_output_folder` | Report folder name | Organisation only |
| `--custom_artifacts_path` | Extra module folder | Record any custom modules |
| `--html_row_limit` | Row limit for HTML tables | Default 50000 |
| `--itunes_password` | Backup password | Handle securely |
| `-p` / `--artifact_paths` | Write path list | Standalone mode; no `-t`, `-i`, or `-o` |
| `-c` / `--create_profile_casedata` | Profile wizard | Standalone mode |

### Evidence integrity behaviour

iLEAPP processes data locally. The project privacy policy states that no information is transferred to networked systems unless the user requests it. Create the output folder before the run; the tool writes a new report subfolder there.

A report is derived evidence. The backup or extraction remains the source. Record its hash, the tool version, input type, module profile, row limit, and password handling method. Never store a password in a case note.

## 3. Forensic analysis

### Observable evidence

Report rows show timestamps, identifiers, names, message content, paths, and source files. The source path is the link back to evidence. For backup input, the logical path may differ from the physical hashed filename; the run log helps connect them.

Interpretation follows. A message row is an observation from a database. Attributing it to a person requires device ownership, account identifiers, and corroboration. A location entry is an observation from an app; it does not prove physical presence without independent support. See [[Location-Artifacts]] and [[Contacts]].

### Artifact creation and storage location

iOS artefacts are created by the operating system and applications inside sandboxes. Many are SQLite databases with WAL files. Others are plists, binary plists, or files inside backups. Path patterns vary by iOS version and app version. See [[iOS-SQLite-Artifacts]] and [[iOS-Application-Sandbox]].

iLEAPP creates reports and logs, not system artefacts. The extraction method is a separate part of the evidence record. A backup may reflect a different point in time than the device's current state.

### Supported and unsupported conclusions

Supported conclusions include which artefacts were present in the supplied extraction, which rows modules extracted, and what the source files contained. iLEAPP supports analysis of iOS 11 through current versions as documented at the time of writing, but individual modules may have narrower coverage.

Unsupported conclusions include complete device history, user identity, and intent. A backup can omit data protected by encryption or not included by the backup process. Deleted records may not be present. Encrypted app data may be unreadable. See [[Mobile-Forensic-Limitations]] and [[iOS-Data-Protection]].

### Reliability and limitations

- Backup files use hashed names; resolution depends on manifest integrity.
- Encrypted backups need the correct password.
- Module coverage changes with releases and app updates.
- WAL files may contain recent data not merged into the main database.
- The HTML row limit can hide large tables.
- Raw image support depends on filesystem and encryption compatibility.
- AppImages require a sufficiently new glibc on Linux.

### Correlation

Correlate iLEAPP with [[ALEAPP]] when both Android and iOS devices are in scope. Use [[SQLite-Browser]] to verify database rows. Compare call and message artefacts with [[Mobile-Backups]] records and network logs. Build a normalised timeline using [[Mobile-Timestamp-Lab]] methods and [[Timezones]] guidance.

### Alternative explanations

A message timestamp can reflect server time, device time, or a timezone conversion. A missing app database can result from backup exclusions or app sandbox rules. An unexpected contact can come from a restored backup. State these alternatives and identify the evidence that would resolve them.

## 4. Practical implementation

### Preparing an authorised workspace

Use a synthetic or authorised backup. Create the output folder before running. Validation status: NOT_TESTED; commands checked against official documentation but not executed here.

```bash
mkdir -p /case/evidence/ios /case/output/ileapp
cp -R ./backup/. /case/evidence/ios/
sha256sum /case/evidence/ios/Manifest.db > /case/output/ileapp/backup-hash.txt
ileapp -t itunes -i /case/evidence/ios -o /case/output/ileapp --itunes_password "$IOS_BACKUP_PASSWORD"
```

The copy places the backup in a working directory. `sha256sum` records the manifest hash. The final command parses the backup. The password is read from an environment variable so that it is not written into shell history. Expected output is a console log with module activity and an HTML report in the output folder. Exact artefact counts depend on the dataset.

### Writing the artefact path list

```bash
ileapp -p
```

This standalone mode writes `path_list.txt` in the current directory. Review it to see which paths the installed modules will search. Run it in a working directory, not in the evidence folder.

### Parsing a raw image

```bash
ileapp -t raw -i /case/evidence/ios/test.E01 -o /case/output/ileapp-raw
```

`-t raw` reads an image in place. Encrypted images require documented key options. A volume that cannot be opened is reported and not searched. Record that limitation.

### Interpreting output

Illustrative report columns, not captured output:

```text
Date,From,To,Message,Source File
```

Verify at least one row against the source database. In an iTunes backup, use the run log and manifest to connect the logical path to the stored file. Record the verification result.

### Common errors and troubleshooting

| Symptom | Likely cause | Response |
|---|---|---|
| Output folder error | Folder does not exist | Create it before the run |
| Backup password rejected | Wrong password or unsupported encryption | Confirm password and backup format |
| Few artefacts found | Narrow profile or backup exclusions | Check profile and backup contents |
| Large tables missing from HTML | `--html_row_limit` default | Review LAVA and TSV outputs |
| AppImage will not start | glibc older than 2.35 | Use a compatible distribution or source run |

### Validation procedure

Record tool version, input hash, output hash, input type, profile, row limit, and password handling method. Verify three rows against source files. Confirm that the run log lists expected artefact paths. Archive the report and log.

## 5. Advanced techniques

### Automation

```bash
#!/usr/bin/env bash
set -euo pipefail
IN=/case/evidence/ios
OUT=/case/output/ileapp
ileapp -t itunes -i "$IN" -o "$OUT" --itunes_password "$IOS_BACKUP_PASSWORD" > "$OUT/run.log" 2>&1
sha256sum "$IN"/Manifest.db "$OUT"/index.html > "$OUT/hashes.txt"
```

The script captures a run log and hashes key files. It uses an environment variable for the password. Validation status: NOT_TESTED.

### Profiles and case data

Profiles limit modules to a known set. Use them for repeatable triage across several devices. Case data files carry saved selections. Freeze and hash these files, because a changed profile changes the report scope.

### Encrypted evidence

iLEAPP supports encrypted iTunes backups and some encrypted image formats with supplied credentials. It does not defeat device passcodes or Secure Enclave protections. See [[Secure-Enclave]] and [[iOS-Data-Protection]]. Record the exact source of any key or password.

### Cross-device correlation

Compare iLEAPP results with [[ALEAPP]] from the same subject's Android device. Shared accounts, conversation threads, and cloud sync can explain matching content. Differences may reflect sync timing. See [[Mobile-Cloud-Synchronization]].

### Anti-forensic indicators

Cleared tables, missing databases, and unusual timestamps can indicate manipulation. They can also result from app updates, restores, or backup settings. Check WAL files and database freelist pages with [[SQLite-Forensics]] before concluding. See [[Mobile-Forensic-Limitations]].

## Related notes

- [[ALEAPP]] —the Android counterpart in the LEAPP family.
- [[SQLite-Browser]] —verification of source databases.
- [[iOS-Backups]] —backup structure and hashed filenames.
- [[Autopsy-Mobile-Artifacts]] —another mobile analysis workflow.
- [[iOS-SQLite-Artifacts]], [[Secure-Enclave]], [[Mobile-Forensic-Limitations]].

### Worked example: verifying a backup artefact

This example focuses on an encrypted iTunes or Finder backup. The question is whether a generated call log entry can be verified when file names inside the backup are hashed. The analyst uses a copy of the backup and an authorised password held by the laboratory.

The first step is acquisition documentation. The analyst records the backup folder path, its hash, the iOS version of the source device, and the method used to obtain the password. They create an empty output folder and run iLEAPP with `-t itunes`. The command includes `--itunes_password` supplied from an environment variable so that the secret is not stored in shell history or case notes.

The second step is name resolution. Apple backups store files under hashed names recorded in a manifest. iLEAPP resolves these names through the manifest. The analyst uses `-p` in a separate working directory to write the artefact path list and confirms that the expected call database path is covered by a module. If the path is not covered, the tool cannot report the artefact even if the file exists.

| Check | Tool or file | Expected reasoning |
|---|---|---|
| Backup integrity | Manifest hash | Confirms the supplied copy |
| Password source | Case record | Shows lawful handling |
| Path coverage | `path_list.txt` | Defines what modules can see |
| Row verification | [[SQLite-Browser]] on source DB | Confirms report values |
| Time interpretation | Module documentation | Defines conversion assumptions |

The third step is row verification. The analyst opens the source database from the resolved path and runs a query on the call table. They compare the number, date, and duration with the iLEAPP report. If a row is missing, they check whether the backup excluded that application or whether the WAL companion file was present. A missing row is not proof that the call did not occur.

The fourth step is time. iOS call timestamps may be stored as seconds relative to a reference date or as Unix values. The module documentation states the conversion. The analyst records it and compares with a second artefact where possible. They do not claim that the call happened at the reported time without considering clock and timezone. See [[Timezones]] and [[Mobile-Timestamp-Lab]].

The finding separates the parts. Observation: the database contains a row with the stated number and duration, and iLEAPP reported it. Interpretation: the device stored a record of that call. Assumption: the device owner made or received the call at that moment. The last part needs independent support. A report that skips this separation overstates mobile evidence.

The analyst closes by recording the tool version, module profile, row limit, and export hash. These settings define what the report contains. If another examiner repeats the work with different settings, different artefact counts are expected and must be explained rather than treated as an error.

### Common errors in backup parsing

The most frequent iLEAPP error is expecting a backup to contain everything on the device. Backups exclude some application data by design. A second error is mishandling the password. It must be supplied through an authorised source and should be passed by environment variable or a prompt, not written into a command history or case note. A third error is reading only the HTML report. Large tables may be diverted to LAVA or TSV by the row limit.

| Error | Symptom | Correction |
|---|---|---|
| Backup assumed complete | Missing app categories | Record backup scope |
| Password in command history | Secret exposure | Use environment variable |
| HTML only reviewed | Large tables absent | Check LAVA and TSV |
| Wrong input type | Few or no artefacts | Use `itunes` for backups |
| WAL not collected | Recent rows missing | Copy companion files |

A fourth error is treating a hashed backup path as a device path. Apple backups rename files. The logical path in the report is resolved through the manifest. Record that resolution step when verifying a row.

A case checklist:

1. Record backup source, device model, and iOS version.
2. Hash the backup folder and manifest.
3. Record how the password was obtained and handled.
4. Create the output folder before running.
5. Run with `-t itunes` and the appropriate password option.
6. Record profile, row limit, and tool version.
7. Verify three rows against source databases.
8. Archive report, log, and hashes.

Consider an encrypted backup where the password is known but one application's data is still absent. The absence is not a parser failure. The application may have opted out of backup. The correct report says that the backup did not include that application's data. It does not say that the device had no such data. See [[iOS-Backups]] and [[Mobile-Forensic-Limitations]].

## References

- [iLEAPP GitHub Repository](https://github.com/abrignoni/iLEAPP) — Alexis Brignoni and contributors. Accessed 2026-11-27.
- [LEAPPs Releases](https://leapps.org/releases) — LEAPPs Project. Accessed 2026-11-27.
- [LEAPPs Artifact List](https://leapps.org/artifacts) — LEAPPs Project. Accessed 2026-11-27.
- [ALEAPP GitHub Repository](https://github.com/abrignoni/ALEAPP) — Alexis Brignoni and contributors. Accessed 2026-11-27.
- [NIST SP 800-101 Rev. 1, Guidelines on Mobile Device Forensics](https://csrc.nist.gov/pubs/sp/800/101/r1/final) — NIST. May 2014. Accessed 2026-11-27.
- [Apple iTunes Backup Documentation](https://support.apple.com/en-us/102623) — Apple. Accessed 2026-11-27.
- [SQLite Documentation](https://www.sqlite.org/docs.html) — SQLite Consortium. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
