---
title: ALEAPP
aliases:
  - Android Logs Events And Protobuf Parser
  - Android LEAPP
tags:
  - digital-forensics
  - mobile-forensics
  - tool
  - android
  - artifact-parser
type: tool
category: mobile-forensics
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# ALEAPP

> [!info]+ Key idea
>
> ALEAPP is an Android artefact parser that turns an extraction into HTML, TSV, timeline, KML, and LAVA reports. In forensics it reads a working copy of an Android extraction and produces leads that must be verified against the source files and the device acquisition record.

## 1. Fundamentals

### Definition and purpose

ALEAPP stands for Android Logs, Events And Protobuf Parser. It is part of the LEAPP family of tools maintained by Alexis Brignoni and contributors. The code is released under the MIT licence. Pre-built releases exist for Windows, macOS, and Linux, so a Python installation is not required for routine use.

The tool parses Android extractions and produces reports. Artefacts include call logs, messages, contacts, browser history, Wi-Fi settings, location data, application databases, and many app-specific artefacts. Each artefact is implemented as a module that knows which file paths to look for and how to convert values into report rows.

In forensic practice, ALEAPP is a parser, not an acquisition tool. It does not unlock a device or extract data by itself. It consumes an extraction made by a documented method. The acquisition method determines what ALEAPP can see. See [[Logical-Acquisition-Mobile]] and [[File-System-Acquisition-Mobile]].

### Why the tool exists

Android stores useful evidence in SQLite databases, XML files, plists, and protobuf-encoded files across many application sandboxes. A responder cannot manually inspect hundreds of app databases. ALEAPP automates the search for known artefact paths and produces a consistent report.

The modular design matters. New applications appear constantly. A contributor can add a module that describes one app's database without changing the whole tool. The project publishes an artefact list at leapps.org/artifacts. Coverage changes with every release, so the version and module set must be recorded.

### Terminology defined at first use

- Artefact module: a Python file that defines file paths and a processing function for one artefact type.
- Extraction: a collection of files from a device, normally a ZIP, TAR, folder, or forensic image.
- SQLite: a lightweight embedded database format common in mobile applications. See [[SQLite-Forensics]].
- Protobuf: a binary serialisation format used by some applications for structured data.
- LAVA: the LEAPP Analytic Viewing Application, a report format produced by the LEAPP family.
- TSV: tab-separated values, a simple table export.
- KML: Keyhole Markup Language, used to display geographic data in mapping tools.
- Working copy: a verified duplicate of evidence. See [[Original-vs-Forensic-Image-vs-Working-Copy]].

### Supported operating systems and evidence formats

The pre-built releases cover Windows x64 and ARM, macOS Intel and Apple Silicon, and Linux x64 and ARM as AppImage, DEB, or RPM packages. Running from source needs Python 3.11 or later and the listed dependencies. On Linux, tkinter must be installed for the GUI.

| Input type | Flag | Notes |
|---|---|---|
| ZIP archive | `-t zip` | Common extraction format |
| TAR or TAR.XZ archive | `-t tar` | Compressed tar is expanded once into the report folder |
| GZIP archive | `-t gz` | Compressed single archive |
| Filesystem folder | `-t fs` | Folder with normal paths and names |
| Raw forensic image | `-t raw` | Reads disk and VM image formats in place, no mounting |
| Logical evidence file | `-t raw` or GUI detection | `.L01`, `.Lx01`, and `.ad1` read as files they hold |

Raw input supports a wide range of image and volume formats including E01, Ex01, AFF, AFF4, DMG, VHD, VHDX, VMDK, QCOW2, and common filesystem types. Encrypted images can be opened with supplied passwords, keys, or recovery passwords where the format supports it. These capabilities do not bypass device encryption that requires a lock state or hardware key.

### A simple example

An analyst receives a logical extraction ZIP from an authorised Android test device. They copy it to a working directory, hash it, create an empty output folder, and run ALEAPP in command-line mode. They open the HTML report, find a chat database artefact, and verify the rows by querying the source SQLite database with [[SQLite-Browser]]. The extraction is unchanged.

## 2. Technical internals

### Architecture and components

ALEAPP loads artefact modules at run time, matches their path patterns against the extraction, and writes several report formats. The diagram shows the flow.

```mermaid
flowchart TD
  A["Android extraction working copy"] --> B["Input reader"]
  B --> C["File index"]
  C --> D["Artefact module loader"]
  D --> E["Path pattern matching"]
  E --> F["Module processing functions"]
  F --> G["Headers and row data"]
  G --> H["HTML TSV timeline KML and LAVA writers"]
  H --> I["Report output directory"]
  F --> J["Run log with paths and timing"]
```

The input reader presents files without changing them. The file index allows modules to find files by pattern. Modules declare their paths and processing functions. The decorator writes matching output types. The run log records which files were read and how long each step took.

### Module structure

Each module has an `__artifacts_v2__` dictionary at the top and one function per artefact decorated with `@artifact_processor`. The dictionary holds the artefact name, description, author, dates, category, notes, path patterns, and output types. The key must match the decorated function name. The processing function receives a context object with the files that matched its patterns. It returns column headers, a list of row tuples, and the source path.

Helpers in `scripts/ilapfuncs.py` provide file finding, SQLite access, media checks, and timestamp conversion. A module can request HTML, TSV, timeline, LAVA, and KML output. Header tuples can declare a type such as `datetime`, `date`, `phonenumber`, or `media`, which changes rendering.

Time conversion is a critical forensic step. Android timestamps may be Unix epoch milliseconds, microseconds, or other forms. A wrong conversion produces a plausible but wrong time. The module author must state the source format. The analyst must confirm that time zone handling is recorded. See [[Mobile-Timestamp-Lab]] and [[Timezones]].

### Installation and dependencies

The recommended installation is a pre-built release. Each release includes a `SHA256SUMS.txt` file so that the download can be verified. On Windows, extract the portable ZIP and run `aleapp.exe`. On Linux, run the AppImage or install the DEB or RPM. On macOS, open the application or link the binary to the PATH.

From source, install Python 3.11 or later, clone the repository, create a virtual environment, and run `pip install -r requirements.txt`. The project also provides a helper script for the exact locked dependency chain used in releases. Tkinter is needed for the GUI on Linux.

### Interface

ALEAPP has both a GUI and a CLI. Starting the program without arguments opens the GUI. Supplying arguments runs the CLI. The GUI lets the analyst choose input type, source path, output folder, and modules.

| Argument | Meaning | Notes |
|---|---|---|
| `-t` | Input type | `zip`, `tar`, `fs`, `gz`, `raw` |
| `-i` | Input path | File or folder |
| `-o` | Output path | Must already exist |
| `--image_password_file` | Password file for an encrypted image | Use with authorised keys only |
| `--image_password_env` | Password from environment variable | Avoids shell history exposure |
| `--bitlocker_key` | BitLocker key | Repeatable |
| `--signal_recovery_key_file` | Signal backup recovery key | Held in memory for the run |

### Important options and behaviour

The output folder must exist before the run. ALEAPP writes a new report subfolder inside it. A compressed TAR is expanded once into the report folder before parsing, so the run needs free space; the copy is deleted at the end and the run log records the time.

Raw input reads a disk image in place. It does not mount the image and does not need administrator rights. It searches supported volumes directly and reads only the files requested by artefacts. That design reduces writes to the working copy, but the analyst still hashes input and output.

### Evidence integrity behaviour

ALEAPP processes a working copy locally. Its privacy policy states that it does not transfer information to networked systems unless the user requests it. Keep the machine offline for casework where policy requires it. Record the input hash, output hash, tool version, modules used, and time zone behaviour.

A report is derived evidence. It is not the extraction. Never treat an ALEAPP row as a replacement for the source database. Verify important rows with [[SQLite-Browser]] or a direct query.

## 3. Forensic analysis

### Observable evidence

An ALEAPP report shows artefact rows with columns such as timestamps, names, identifiers, message bodies, paths, and source file names. The source path column is essential. It tells which file in the extraction produced the row.

Interpretation follows. A chat row is an observation from a database. Saying who sent a message requires understanding the app's schema, account identifiers, and device ownership. A location row shows coordinates recorded by an app; it does not prove that the person was there without corroboration. See [[Location-Artifacts]].

### Artifact creation and storage location

Android artefacts are created by the operating system and applications inside sandboxed app data directories. Many are SQLite databases with write-ahead log files. Others are XML preferences, cache files, or protobuf blobs. Path patterns in modules reflect these locations and vary by Android version and app version. See [[Android-Application-Databases]] and [[Android-Application-Sandbox]].

ALEAPP does not create these artefacts. It creates reports and logs. The source extraction may come from ADB backup, logical acquisition, file-system acquisition, or an image. The acquisition method is part of the evidence record.

### Supported and unsupported conclusions

Supported conclusions include which artefact files were present in the supplied extraction, which rows the modules extracted, and which source paths supported each row. App-specific modules can show messages, calls, contacts, and browsing entries within the limits of the database.

Unsupported conclusions include complete device history, user identity, and intent. A logical extraction omits files that the method cannot reach. Deleted records may not be present. Encrypted app data may be inaccessible. The absence of an artefact in the report often means the extraction did not include it, not that the activity never occurred. See [[Mobile-Forensic-Limitations]].

### Reliability and limitations

- Module coverage depends on version and app updates.
- Path patterns may miss data stored in non-standard locations.
- Timestamp conversion depends on the module's stated source format.
- WAL (write-ahead log) files can hold recent data not yet merged into the main database.
- Encrypted backups or app databases may be reported as absent.
- Raw image support depends on filesystem and encryption compatibility.

### Correlation

Correlate ALEAPP chat and call artefacts with [[iLEAPP]] results from a paired iOS device, with network logs from [[Zeek]], and with timeline data from [[Plaso]]. Use [[SQLite-Forensics]] to verify database rows. Build a timeline with [[Mobile-Timestamp-Lab]] methods and normalise all times to UTC.

### Alternative explanations

A message with an unexpected timestamp can result from time zone conversion, clock correction, or server-provided time. A missing app database can result from an incomplete extraction or Android's app sandbox restrictions. A recovered artefact can come from a backup rather than the current device state. State these alternatives in the finding.

## 4. Practical implementation

### Preparing an authorised workspace

Use a synthetic or authorised extraction. Create separate input and output folders. Validation status: NOT_TESTED; commands checked against official documentation but not executed here.

```bash
mkdir -p /case/evidence/android /case/output/aleapp
cp ./extraction.zip /case/evidence/android/
sha256sum /case/evidence/android/extraction.zip > /case/output/aleapp/input-hash.txt
python aleapp.py -t zip -i /case/evidence/android/extraction.zip -o /case/output/aleapp
```

The first lines create directories and copy the extraction. `sha256sum` records the input hash. The final command parses the ZIP and writes reports into the existing output folder. Expected output is a console log listing modules, matched files, and elapsed time. Exact artefact counts depend on the dataset.

### Running the GUI

```bash
python aleappGUI.py
```

The GUI opens a window. Select the input type, the extraction path, and an existing output folder. Choose modules if a narrow run is needed. Record the selected modules in the case notes. The GUI is useful for learning; the CLI is better for repeatable casework.

### Parsing a raw image

```bash
python aleapp.py -t raw -i /case/evidence/android/test.img -o /case/output/aleapp-raw
```

`-t raw` reads the image in place without mounting. It requires no administrator rights. Use only an authorised image. Encrypted images require the appropriate password or key, supplied by documented options. A failed decryption is reported and that volume is not searched.

### Interpreting output

Illustrative report columns, not captured output:

```text
Timestamp,Sender,Recipient,Body,Source File
```

A row is an observation from a source file. Verify the source path exists in the extraction. For a SQLite source, open the database with [[SQLite-Browser]] and run a SELECT on the same table. Record whether the row matches.

### Common errors and troubleshooting

| Symptom | Likely cause | Response |
|---|---|---|
| Output folder error | Folder does not exist | Create it before the run |
| No artefact rows | Extraction lacks expected paths or modules disabled | Check the extraction tree and module selection |
| Raw image not read | Unsupported format or encryption | Verify format and supply authorised keys |
| Wrong timestamps | Module time conversion or timezone | Check module documentation and source values |
| Dependency error from source run | Python version or requirements mismatch | Use the release build or the locked dependency script |

### Validation procedure

Record tool version, input hash, output hash, module list, and time zone settings. Verify three artefact rows against source files. Check that the run log names the expected source paths. Archive the report with the case record.

## 5. Advanced techniques

### Automation

```bash
#!/usr/bin/env bash
set -euo pipefail
IN=/case/evidence/android/extraction.zip
OUT=/case/output/aleapp
python aleapp.py -t zip -i "$IN" -o "$OUT" > "$OUT/run.log" 2>&1
sha256sum "$IN" "$OUT"/index.html > "$OUT/hashes.txt"
```

The script captures console output and hashes input and report. It writes only to the output directory. Validation status: NOT_TESTED.

### Large extractions

For large extractions, use profiles or case data files to limit modules. Keep free space in the output folder for TAR expansion. Review the run log for modules that timed out or failed. A partial run must be labelled as partial in the report.

### Encrypted evidence

ALEAPP can open some encrypted images with passwords, recovery passwords, keys, or certificates. Device-level encryption that depends on the lock state cannot be bypassed by a parser. Record exactly which keys were used and how they were obtained. See [[Encryption-Mobile]] and [[Android-Device-Encryption]].

### Cross-device correlation

A subject may use both Android and iOS devices. Run ALEAPP and [[iLEAPP]] on their respective extractions, then compare accounts, conversation identifiers, and timestamps. Agreement across devices strengthens a finding. Differences may reflect sync delays. See [[Mobile-Cloud-Synchronization]].

### Anti-forensic indicators

Missing app databases, cleared chat tables, and unusual file timestamps can indicate removal or manipulation. They can also result from normal app updates and backup restore. Check database freelist pages and WAL files with [[SQLite-Forensics]] before concluding. See [[Mobile-Forensic-Limitations]].

## Related notes

- [[iLEAPP]] —the iOS counterpart in the LEAPP family.
- [[SQLite-Browser]] —verification of source databases behind report rows.
- [[ADB-Tool]] —one source of Android extractions.
- [[Autopsy-Mobile-Artifacts]] —another mobile artefact workflow.
- [[SQLite-Forensics]], [[Android-Application-Databases]], [[Mobile-Forensic-Limitations]].

### Worked example: verifying a message artefact

This example shows how to turn a parser row into a supported observation. The question is whether a generated chat message exists in an authorised Android extraction and what the report can say about it. The analyst runs ALEAPP on a copy of the extraction and opens the HTML report.

The first check is provenance. The report row includes a source file path. The analyst confirms that the path exists in the extraction tree and that the extraction hash matches the working copy record. If the source path is absent, the row may come from a cached intermediate file or a previous report; it must not be treated as current evidence.

The second check is the database. The analyst copies the source database and its companion files into a verification folder and opens the copy with [[SQLite-Browser]]. They run a SELECT on the table named in the ALEAPP module documentation. They compare the message body, participant identifier, and stored timestamp value with the report row. Agreement supports the statement that the report reflects the database.

| Field | Observation supported | Additional step needed |
|---|---|---|
| Message body | Text present in a database row | None for presence |
| Participant ID | Identifier stored in the row | Map identifier to an account |
| Stored timestamp | Integer value in the row | Validate conversion and clock |
| Source path | File that supplied the row | Confirm it belongs to the extraction |
| Deleted flag | Row state in the database | Corroborate with WAL or free pages |

The third check is time. ALEAPP modules convert stored values using documented formats. The analyst records the module name and its conversion assumption. They compare the converted time with the device's recorded timezone and with another artefact such as a call log. A difference can indicate clock correction, server time, or a wrong conversion. It is recorded as uncertainty, not ignored.

The conclusion is written in three parts. Observation: the message text and identifier exist in the source database and appear in the report. Interpretation: the device participated in that conversation. Assumption: a specific person wrote the message. The third part requires device attribution and account ownership evidence. See [[SMS-and-Messaging-Artifacts]] and [[Mobile-Forensic-Limitations]].

The analyst also checks one negative case. They search the report for a message known to be absent from the synthetic extraction. If it is absent, that is consistent but not proof of perfect coverage. A module may not support the relevant app version. The report states that coverage is limited to the modules that ran successfully in the recorded tool version.

## References

- [ALEAPP GitHub Repository](https://github.com/abrignoni/ALEAPP) — Alexis Brignoni and contributors. Accessed 2026-11-27.
- [LEAPPs Releases](https://leapps.org/releases) — LEAPPs Project. Accessed 2026-11-27.
- [LEAPPs Artifact List](https://leapps.org/artifacts) — LEAPPs Project. Accessed 2026-11-27.
- [iLEAPP GitHub Repository](https://github.com/abrignoni/iLEAPP) — Alexis Brignoni and contributors. Accessed 2026-11-27.
- [NIST SP 800-101 Rev. 1, Guidelines on Mobile Device Forensics](https://csrc.nist.gov/pubs/sp/800/101/r1/final) — NIST. May 2014. Accessed 2026-11-27.
- [Android Debug Bridge Documentation](https://developer.android.com/tools/adb) — Google. Accessed 2026-11-27.
- [SQLite Documentation](https://www.sqlite.org/docs.html) — SQLite Consortium. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
