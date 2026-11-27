---
title: Andriller-Historical
aliases:
  - Andriller CE
  - Andriller Historical Tool
tags:
  - digital-forensics
  - mobile-forensics
  - tool
  - android
  - historical-tool
type: tool
category: mobile-forensics
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Andriller-Historical

> [!info]+ Key idea
>
> Andriller is an older Android forensic utility that extracted and decoded data from Android devices through ADB and backups. Its upstream repository shows no recent development, so this note presents it as a historical tool for understanding legacy workflows, not as a current recommendation.

## 1. Fundamentals

### Definition and purpose

Andriller Community Edition is a Windows-focused utility that combines Android extraction and decoding in one graphical program. The project is hosted by `den4uk` on GitHub under the MIT licence. Its description states that it performs read-only, forensically sound, non-destructive acquisition from Android devices.

The tool could extract data from non-rooted devices through the Android backup mechanism, and from rooted devices through a root ADB daemon, recovery mode, or a superuser binary. It parsed folder structures, tarballs, and `backup.ab` files. It included decoders for Android application databases and reported results in HTML and Excel formats.

This note is deliberately labelled historical. The upstream repository showed its last commit activity in 2022 at the time of writing, and it states Python requirements of 3.6 to 3.10. Modern Android versions, modern Python versions, and current device security models have moved on. Treat Andriller as a study example and as a tool for old test devices only. See [[Mobile-Forensic-Limitations]].

### Why the tool existed

Early Android forensic work had few integrated tools. A practitioner needed to run ADB commands, unpack backups, and query SQLite databases separately. Andriller combined those steps behind a GUI. It also provided app decoders at a time when few tools understood third-party database schemas.

That combination made it popular for teaching and for small casework. It also created a dependency risk: when Android changed backup behaviour and security models, the tool could not keep up. The lesson is general. A forensic tool must be validated against the operating system version in the case.

### Terminology defined at first use

- ADB: Android Debug Bridge, a command-line tool for communicating with an Android device. See [[ADB-Tool]].
- Android backup: a `.ab` file produced by the Android backup service, sometimes only partially populated.
- Root: privileged access on an Android device, which changes the device state and is not neutral acquisition.
- Decoder: a routine that interprets an app's database and produces report rows.
- Tarball: an archive created by `tar`, often used for NANDroid backups.
- WAL: write-ahead log, a SQLite companion file holding recent changes.
- Working copy: a verified duplicate of evidence. See [[Original-vs-Forensic-Image-vs-Working-Copy]].

### Supported operating systems and evidence formats

The upstream README describes Windows use with Python 3.6 to 3.10, 64-bit recommended. It also lists Linux and macOS installation paths for ADB and tkinter. The Windows distribution included ADB. A Python virtual environment was recommended but not required.

| Evidence type | Support in the historical tool | Current relevance |
|---|---|---|
| Android backup `.ab` | Unpack and decode | Limited on modern devices |
| Root ADB extraction | Extraction through a root daemon | Changes device state; generally unsuitable now |
| Tarball from custom recovery | Parse folder structure | Legacy devices only |
| App databases | Selected decoders | Superseded by [[ALEAPP]] modules |
| WhatsApp encrypted archives | Decryption with the correct key file | Legacy format versions |
| Screen capture | Device display capture | Not an acquisition method |

### A historically typical example

An examiner in the 2010s connected a test device with USB debugging enabled, ran Andriller from a Windows laptop, and selected an application decoder. The tool produced an HTML report of messages. A modern examiner can reproduce the learning goal with a current tool and an authorised emulator instead of relying on the old utility.

## 2. Technical internals

### Architecture and components

Andriller combined a GUI, ADB orchestration, backup unpacking, and decoders. The diagram describes the historical workflow, not a current recommendation.

```mermaid
flowchart TD
  A["Authorised test Android device"] --> B["ADB connection"]
  B --> C["Backup or root extraction"]
  C --> D["Archive or folder working copy"]
  D --> E["Backup unpacker"]
  E --> F["File tree"]
  F --> G["Application decoders"]
  G --> H["HTML and Excel reports"]
  B --> I["Screen capture"]
```

ADB provided the channel. The tool then requested a backup or used root access. The resulting archive was unpacked into a file tree. Decoders read application databases and wrote reports. Because the tool depended on ADB and backup behaviour, changes in Android directly broke parts of the workflow.

### Extraction mechanisms

Non-rooted extraction used the Android backup path. Android's backup service changed over time, and many applications now opt out or restrict what is backed up. A backup may therefore contain far less than the device holds. This is a critical limitation: a report built from a backup shows only backup contents.

Rooted extraction used a root ADB daemon, recovery mode, or a superuser binary. Root access changes the device and may alter evidence. It should not be used on evidence whose integrity must be preserved. In a teaching laboratory on a disposable device it can demonstrate acquisition concepts, but [[Autopsy-Mobile-Artifacts]] and [[ADB-Tool]] describe safer current approaches.

### Decoders and reports

Decoders were written for specific application database schemas. They read SQLite files and produced HTML or Excel output. A decoder was useful only for the app version it was written for. App updates change schemas, so report absence is not evidence absence. Verify any result against the raw database with [[SQLite-Browser]].

### Installation and dependencies (historical)

The documented steps were to create a Python virtual environment, activate it, and run `pip install andriller -U`. ADB and `python3-tk` were listed as system dependencies. On Ubuntu, `android-tools-adb` and `python3-tk` were used. On macOS, Homebrew installed Android platform tools. Windows included ADB.

These steps are recorded for understanding legacy documentation. Do not run them on a case machine. Python 3.6 to 3.10 is out of support, which increases risk.

### Interface

Andriller used a graphical interface with buttons for extraction, backup unpacking, and decoder selection. It also exposed a Python module entry point. A GUI is convenient for teaching but harder to audit than a command line. Record the exact options chosen if a legacy tool is used for demonstration.

### Evidence integrity behaviour

The tool claimed read-only, non-destructive acquisition for backup-based extraction. Root-based methods are not neutral. Modern best practice is to preserve the device state, document the lock state, acquire by a validated method, and analyse a working copy. See [[Mobile-Evidence-Acquisition]].

## 3. Forensic analysis

### Observable evidence

Historical Andriller reports showed decoded rows from application databases. Those rows were observations from the backup or extracted tree. They were not direct observations of the live device.

Interpretation required the same care as any parser output. A message row had to be tied to an account, a device, and a time. Time zone and clock issues remained. See [[Mobile-Timestamp-Lab]].

### Artifact creation and storage location

Artefacts were created by Android applications in their sandboxed data directories. The tool read them from a backup or extracted folder. It did not create device artefacts. Its own artefacts were reports and temporary unpacked folders.

### Supported and unsupported conclusions

A historical report could support statements about the contents of the supplied backup. It could not support statements about complete device activity, because backups are partial and app decoders are version-specific.

Unsupported conclusions include user intent, full message history, and exact event timing. Root extraction could alter the device, which weakens integrity claims. See [[Android-Application-Sandbox]] and [[Android-Data-Partitions]].

### Reliability and limitations

- Upstream project shows no recent maintenance.
- Python dependency versions are old.
- Android backup coverage is limited on modern devices.
- Root access changes device state.
- Decoders cover specific old app versions.
- GUI-driven work is harder to reproduce.

### Correlation

For a modern examination, replace Andriller with [[ALEAPP]] for Android artefacts, [[ADB-Tool]] for documented logical collection, and [[SQLite-Browser]] for verification. Correlate with [[Plaso]] timelines and [[iOS-Backups]]-style backup analysis where cross-device questions exist.

### Alternative explanations

A missing message in an old Andriller report can mean the app was excluded from backup, the decoder did not support the app version, or the record was deleted. A timestamp shift can mean timezone handling in the decoder. State these alternatives.

## 4. Practical implementation

### Safe laboratory approach

Use an Android emulator or a disposable test device. Do not connect a case device. Create a separate workspace for any legacy experiment. Validation status: NOT_TESTED; historical commands are reproduced from the upstream README and were not executed.

```bash
python3 -m venv andriller-env
source andriller-env/bin/activate
python -m pip install andriller -U
python -m andriller
```

These lines create a virtual environment, install the historical package, and start the GUI. They are for a disposable laboratory only. The old Python requirement means the install may fail on a modern interpreter.

### Verifying a legacy backup

```bash
file backup.ab
sha256sum backup.ab
python3 -c "print(open('backup.ab','rb').read(24))"
```

`file` identifies the file type. `sha256sum` records the hash. The Python one-liner prints the first 24 bytes of the Android backup header for inspection in a laboratory. Do not infer content from the header alone; unpack with a documented tool.

### Illustrative report fields

```text
Contact,Number,Date,Message
```

These fields illustrate a decoded report. They are not captured output. Verify each row against the source database.

### Common errors and troubleshooting

| Symptom | Likely cause | Response |
|---|---|---|
| Install fails | Python version too new or too old | Use a disposable legacy environment or skip the tool |
| ADB device not found | Debugging disabled or driver missing | Check laboratory device settings |
| Empty report | App excluded from backup or decoder mismatch | Use a current parser and a better acquisition |
| Root step fails | Modern device security | Stop; do not attempt to bypass protections |
| Decoder output looks wrong | Schema changed | Verify with [[SQLite-Browser]] and write a limitation |

### Validation procedure

For any legacy comparison, record the tool version, Android version, device model, acquisition method, input hash, and output hash. Compare against a current parser on the same synthetic extraction. Treat differences as evidence of coverage change, not as errors in one tool without further testing.

## 5. Advanced techniques

### Legacy migration study

Run Andriller and [[ALEAPP]] on the same synthetic backup in a laboratory. Compare artefact categories and timestamps. Document which artefacts the old tool found and what the new tool adds. This teaches tool validation without relying on an unsupported utility.

### Understanding backup limits

Inspect Android backup manifest rules to see which applications allowed backup. An absent app database is often a backup policy result. Use [[Android-Backup-Formats]] for the structure. See [[Mobile-Forensic-Limitations]].

### Anti-forensic indicators

Older reports cannot show modern anti-forensic behaviour. For current work, look for cleared databases, WAL anomalies, and inconsistent timestamps with [[SQLite-Forensics]] and [[ALEAPP]]. Do not infer absence of activity from an old decoder's empty report.

### Research value

Historical tools remain useful for teaching how forensic tooling evolves. The key lesson is that parser coverage, operating system security, and acquisition method determine what evidence can exist. Record versions and limitations in every report.

## Related notes

- [[ALEAPP]] —current Android artefact parser.
- [[ADB-Tool]] —current Android Debug Bridge workflows.
- [[SQLite-Browser]] —database verification.
- [[Autopsy-Mobile-Artifacts]] —current graphical mobile analysis.
- [[Mobile-Forensic-Limitations]], [[Android-Backup-Formats]], [[Android-Device-Encryption]].

### Why the historical label matters

A tool note that presents an unsupported utility as current is dangerous. This section explains the reasoning behind the historical label so that a reader can apply the same judgement to any tool.

The upstream repository for Andriller shows a short development history and no recent commits at the time of writing. Its stated Python requirement stops at version 3.10, while current Python releases are newer. Its ADB dependency and Android backup assumptions reflect an older Android security model. These are not cosmetic issues. Each one changes what the tool can acquire and whether it can run at all.

A modern examiner should treat four factors when deciding whether a tool is fit for use. First, maintenance: are bugs fixed and is the tool tested against current operating systems? Second, acquisition model: does the method still work with current device security? Third, decoder coverage: do the application schemas it understands still exist? Fourth, admissibility: can the examiner explain the method clearly in a report? Andriller scores poorly on the first three for modern devices.

| Factor | Andriller situation | Modern alternative |
|---|---|---|
| Maintenance | Upstream activity ended around 2022 | [[ALEAPP]] is actively developed |
| Python support | Up to 3.10 | Current LEAPP releases need 3.11 or newer |
| Backup coverage | Older Android backup behaviour | Modern logical and file-system methods |
| App decoders | Version-specific legacy schemas | Community artefact modules |
| Root extraction | Changes device state | Avoid for evidence; use documented acquisition |

The correct use of Andriller today is educational. A student can read its feature list to understand how early mobile tools worked: ADB connection, backup unpacking, app decoding, and HTML reports. That understanding helps when reviewing old case files that were produced with the tool. An old report remains a historical record. Its rows should be re-verified where the source data still exists.

A second lesson concerns root access. The tool documented extraction through a root daemon, recovery mode, or a superuser binary. Root access changes the device. In modern practice an examiner records lock state and uses an acquisition method that does not alter evidence unless the change is authorised and justified. See [[Mobile-Evidence-Acquisition]] and [[Android-Device-Encryption]].

A third lesson concerns decoders. A decoder maps a database schema to report columns. App updates change schemas silently. A tool that once produced a full chat report may later produce nothing. This failure mode is not unique to Andriller. It applies to every artefact parser and is why [[SQLite-Browser]] verification remains necessary.

When writing about a historical tool, state the date of the assessment, the evidence for the maintenance claim, and the consequences for casework. Do not say simply that the tool is obsolete. Say what it cannot do and what to use instead. That is more useful to a reader who encounters an old report.

### Laboratory comparison exercise

A safe exercise is to compare a legacy backup report with a current parser on the same synthetic backup. Use a disposable device or emulator. Generate a small number of messages with generated content. Produce a backup with the documented Android tooling. Run the current parser on a copy. If a legacy tool is available in a controlled environment, record its output only as a historical comparison.

The comparison table should include artefact category, row count, timestamp format, and source path. Differences are expected. Record them without deciding in advance which tool is better. The purpose is to demonstrate that parser coverage is a variable, not a constant. See [[Mobile-Forensic-Limitations]].

### Assessing an old report produced by Andriller

An old Andriller report can still be useful, but only if its provenance is understood. The first question is what source it consumed. A report built from an Android backup reflects backup contents, not the whole device. The second question is which decoder produced each table. Decoders were tied to application versions. The third question is whether any raw acquisition still exists. Without raw data, verification is limited to the report itself.

| Question | Why it matters | If the answer is unknown |
|---|---|---|
| Source extraction | Defines coverage | Report coverage as unknown |
| Decoder version | Defines schema mapping | Treat rows as unverified |
| Acquisition method | Affects integrity claim | State the uncertainty |
| Timestamps | Time conversion may be old | Do not assign confident times |
| Root used | Changes device state | State the limitation |

A report that used root extraction changed the device. That does not make every row false, but it weakens claims about pristine state. Record it. A report that used a backup is limited by backup rules. Record that too.

When reviewing an old report:

1. Identify the tool version and invocation date.
2. Identify the source extraction and its hash if available.
3. List the report artefacts and their decoders.
4. Check whether raw files still exist.
5. Re-parse available raw files with [[ALEAPP]].
6. Compare artefact categories and row counts.
7. Write a short provenance assessment.
8. Preserve the old report unchanged.

Consider a 2016 report listing chat messages from an app that has since changed its database schema. A current parser may find fewer rows, not because the messages disappeared but because the schema changed. The comparison teaches that parser coverage is time-dependent. The old report remains a record of what that tool saw at that time. See [[Mobile-Forensic-Limitations]].

### Final assessment rule

When deciding whether to use any tool, ask three questions in order. Does it still run on the available platform? Does its acquisition model work with the device version in the case? Can you explain its output in a report without relying on undocumented behaviour? If any answer is no, the tool belongs in a historical note rather than the case workflow. Andriller fails the second and third questions for modern devices. Its value here is as a studied example of how mobile tooling has changed and how old reports should be read.

A reader who encounters an Andriller report should preserve it unchanged, record its date and version, and re-verify surviving raw data with a current parser. That is the practical use of this note. See [[ALEAPP]] and [[Mobile-Forensic-Limitations]].

## References

- [Andriller GitHub Repository](https://github.com/den4uk/andriller) — den4uk. Accessed 2026-11-27.
- [Android Debug Bridge Documentation](https://developer.android.com/tools/adb) — Google. Accessed 2026-11-27.
- [Android Backup and Restore Overview](https://developer.android.com/guide/topics/data/backup) — Google. Accessed 2026-11-27.
- [ALEAPP GitHub Repository](https://github.com/abrignoni/ALEAPP) — Alexis Brignoni and contributors. Accessed 2026-11-27.
- [NIST SP 800-101 Rev. 1, Guidelines on Mobile Device Forensics](https://csrc.nist.gov/pubs/sp/800/101/r1/final) — NIST. May 2014; modern-device limits apply. Accessed 2026-11-27.
- [SQLite Documentation](https://www.sqlite.org/docs.html) — SQLite Consortium. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
