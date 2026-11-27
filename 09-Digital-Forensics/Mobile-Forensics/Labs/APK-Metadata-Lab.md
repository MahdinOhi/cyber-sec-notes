---
title: APK Metadata Lab
aliases:
  - Android APK Inspection Lab
tags:
  - digital-forensics
  - mobile-forensics
  - android
  - apk
  - lab
type: lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Module 09 Mobile Forensics
difficulty: intermediate
---

# APK Metadata Lab

> [!info]+ Key idea
>
> In this lab you inspect a generated Android package without installing it. You will record its hash, archive contents, manifest fields, declared permissions, signing certificate, and DEX files. The exercise shows how much an examiner can learn from a static file and where the limits of self-declared data begin.

> [!warning]+ Scope warning
>
> Analyze only an APK you built yourself or obtained from an authorized dataset. Respect the licence of any third-party sample. Do not reverse engineer software in violation of its terms.

## Lab Title

APK Metadata Lab: static inspection of a generated Android package and comparison with a modified working copy.


## Objective

The objective of this lab is to practice apk metadata on a prepared evidence set. The learner applies the documented procedure, records each step, and explains what the result supports. Completion requires the expected evidence artifacts and a written statement of limitations.

## Difficulty

Intermediate. You should be comfortable with a terminal, ZIP archives, and basic Python.

## Estimated Completion Time

120 to 150 minutes. The time covers building a sample APK, static inspection, a controlled comparison, interpretation, and the report.

Static inspection has a clear place in an examination. It can be done before any device is touched. It does not change the evidence. It gives the examiner identity facts and a set of questions to ask of the device. A package name found in an APK can be compared with a package list from a handset. A certificate fingerprint can be compared with a published build. A declared permission can be compared with the grant state recorded by the system. Each comparison is a test, not a conclusion.

Write the comparison as a table with columns for field, baseline value, working value, and result. Add a note for any field that a tool could not read. A blank cell is not the same as an empty value. It may mean the tool failed. Record that distinction. This table becomes the backbone of the finding.

## Learning Objectives

After finishing this lab you can:

1. Describe the internal layout of an APK archive.
2. Extract identity fields from a binary manifest with a proper tool.
3. Compare a signing certificate with a reference value.
4. Inventory DEX files and native libraries.
5. Explain why manifest fields are self-declared.
6. Detect a difference between two APKs without claiming tampering from a difference alone.
7. Record hashes and tool versions for every observation.

Static inspection is safe because it reads a file without installing it. That makes it a good first step in any package examination. It also means the results are limited to what the file declares and contains. An APK cannot tell you whether the application was used, which permissions were granted, or whether it was opened. Those questions need device evidence. Keep them on a separate list for later.

The comparison in this lab uses a working copy that you change deliberately. That is why you know the cause of the difference. In a real case you would not have that knowledge. You would have two files and a set of observed differences. Your report would then list the differences and the possible explanations without choosing one. This lab teaches the method by giving you the answer privately and asking you to write the finding without relying on it.

Write the comparison table by hand rather than letting a tool decide what matters. A tool may report dozens of fields. Your table should contain only the fields you examined and understood. An unread field belongs in the table with a note. A field you did not examine should not appear at all. This keeps the finding honest about its own coverage.


## Prerequisites

Basic mobile platform concepts. Read `[[Mobile-Device-Architecture]]` before starting.

## Background Scenario

A training academy supplies a generated Android application package. You act as an examiner who must describe the package before any device work begins. You hash the file, list its contents, read the manifest, record the certificate fingerprint, and compare it with a second package that has one changed resource. You then write findings that stay within the evidence.

> [!note]+ Fictional scenario
>
> The academy, the application, and both packages are invented. The packages are built by you from generated source. No real publisher or real user is involved.

## Evidence Description

The evidence set has two files:

- `app_v1.apk`: the baseline package built from generated source.
- `app_v2.apk`: a working copy with one generated resource string changed.

Both files are small. Each contains a binary manifest, one DEX file, a resource table, a signature block, and no native libraries. The files are synthetic and contain no real personal data. The working copy is created only to teach comparison. It is not evidence in a real case.

## Evidence Identifiers

Use a fixed identifier for each package.

| Field | Example | Meaning |
|---|---|---|
| Case number | `CASE-2026-TRAIN-10` | The exercise as a whole |
| Item number | `E-1001` | The baseline package |
| Sub-item | `E-1001-01` | The modified working copy |
| Full reference | `CASE-2026-TRAIN-10/E-1001/E-1001-01` | Unique across the lab |

Record the file name and SHA-256 hash beside each identifier. The identifier stays fixed even if the file is renamed.

## Authorization and Scope

The academy brief grants authorization. The scope covers the two generated APKs in your lab folder. Permitted actions are archiving, extraction, manifest parsing, signature inspection, hashing, and comparison. The scope excludes any application installed on a real device, any third-party publisher, and any network lookup of a real application. Do not install the packages on a phone during this lab.

## Required Software

- Android SDK build tools providing `aapt` or `aapt2`.
- Java Development Kit providing `keytool`.
- A ZIP tool such as `unzip` or 7-Zip.
- Python 3.10 or later with the standard library.
- A text editor and a hash tool.

All tools are available without a paid licence. If you cannot build an APK, ask the coordinator for a generated sample with a documented source and licence.

## Tool Versions

Record observed versions in your notes.

| Tool | Baseline | Check command |
|---|---|---|
| `aapt2` | Current build tools | `aapt2 version` |
| `keytool` | Current JDK | `keytool -version` |
| `unzip` | 6.x | `unzip -v` |
| Python | 3.10 or later | `python3 --version` |

Output formatting changes between versions. Record what you actually ran.

## Lab Architecture

The diagram shows the flow of the exercise.

```mermaid
flowchart TD
  SRC["Generated source files"] --> BUILD["Build step"]
  BUILD --> V1["app_v1.apk baseline"]
  V1 --> V2["app_v2.apk modified copy"]
  V1 --> HASH["Hash and inventory"]
  V2 --> HASH
  HASH --> AAPT["Manifest and permissions"]
  HASH --> SIG["Certificate fingerprint"]
  AAPT --> REPORT["Findings with limitations"]
  SIG --> REPORT
```

The diagram shows that both packages enter the same workflow. Derived outputs go to a working folder. The original packages stay read-only.

## Dataset Source

The dataset is self-generated. You build two packages from source you create for the lab. No third-party APK is required. If you use a published sample, record the source URL, publisher, version, and licence before analysis. Do not download an APK from an untrusted site.

## Dataset Licensing Information

The generated packages are your own work for this exercise and carry no third-party restrictions. The Android build tools are distributed under their own licence terms. Use them within those terms. The certificate you generate is a test certificate with no production value. Never use a real publisher's signing key in this lab.

## Setup Instructions

1. Create a lab folder with `lab_original`, `lab_working`, and `lab_output` subfolders.
2. Generate a minimal Android application from a template. Use a package name such as `com.example.training.apklab`.
3. Add one generated string resource and one generated activity.
4. Build a debug or release package with your test key and place it in `lab_original`.
5. Copy it to `lab_working` and change one generated resource string with an approved edit method, then rebuild.
6. Record both build commands and both source file hashes.
7. Record the exact time and timezone for each build.

Do not use a published application as a shortcut. The whole point of the lab is that you know what the packages contain. If the build fails, record the error and correct the generated source. Do not switch to a downloaded sample without recording its source and licence. The dataset section of this lab assumes self-generated material.


## Safety Requirements

Use the isolated lab network and the supplied synthetic evidence. Do not connect the lab to a production network. Do not run commands on the host or on a device that contains private data. Keep the original evidence read-only and analyze only the verified working copy. Replace placeholder paths, hashes and versions with values observed in your lab. Use an emulator, test device or synthetic backup. Never bypass a lock on a personal device.

## Evidence Preservation Instructions

Place both APKs in `lab_original` and set them read-only after hashing. Work only on copies in `lab_working`. Never edit an original. If a tool writes beside its input, copy the APK into `lab_working` first and run the tool there. Record the source path and hash of every extracted entry. Store all parsed tables and command output in `lab_output`. A change to an original invalidates the exercise. If you suspect a change, compare the current hash with the recorded value and stop the lab before continuing.

## Step-by-Step Procedure

1. Hash both APKs and record the digests.
2. List the archive entries of each package and compare the lists.
3. Extract the manifest and certificate into `lab_output`.
4. Parse the manifest for package name, version, SDK levels, and permissions.
5. Print the certificate fingerprint for each package.
6. List DEX files and native libraries.
7. Compare the two packages field by field and record each difference.
8. Write findings with explicit limitations.

Perform the steps in order. Hashing comes first so a later change is detectable. The comparison comes last so it uses complete observations.

Record the command line beside each output file. A manifest summary without its command is hard to defend later. Write the exact tool name and version in the same note. If you edit a generated resource between builds, record the edit command. These small notes turn a set of observations into a repeatable process. Another examiner should be able to reproduce your table from the notes alone.

## Commands and Code

The following commands are illustrative. Validation status is `NOT_TESTED`.

```bash
sha256sum lab_original/app_v1.apk lab_original/app_v2.apk
unzip -l lab_original/app_v1.apk
unzip -p lab_original/app_v1.apk AndroidManifest.xml > lab_output/manifest_v1.bin
unzip -p lab_original/app_v1.apk META-INF/CERT.RSA > lab_output/cert_v1.rsa
aapt2 dump badging lab_original/app_v1.apk | head -40
aapt2 dump permissions lab_original/app_v1.apk
keytool -printcert -file lab_output/cert_v1.rsa
```

Purpose: hash, list, extract, parse, and verify. Expected output is a hash line, an archive listing, a manifest summary, a permission list, and a certificate summary. Errors: a missing build tools path stops `aapt2`. A non-ZIP file stops `unzip`. Limitations: `aapt2` output differs from `aapt`. Record which tool you used.

A Python inventory script:

```python
# NOT_TESTED - illustrative example for an authorized lab
import csv
import hashlib
import sys
import zipfile
from pathlib import Path

apk = Path(sys.argv[1])
out = Path(sys.argv[2])
digest = hashlib.sha256(apk.read_bytes()).hexdigest()
with zipfile.ZipFile(apk) as archive, out.open("w", newline="", encoding="utf-8") as handle:
    writer = csv.writer(handle)
    writer.writerow(["apk", "apk_sha256"])
    writer.writerow([apk.name, digest])
    writer.writerow(["entry", "size", "compressed"])
    for info in archive.infolist():
        writer.writerow([info.filename, info.file_size, info.compress_size])
print("inventory written")
```

The script hashes the package and writes one row per archive entry. Execution: `python3 apk_inventory.py lab_original/app_v1.apk lab_output/inv_v1.csv`. Expected output is a confirmation. Error handling: a bad archive raises a clear error. Evidence integrity: read-only input. Limitation: the script does not parse manifest content.

## Expected Output

You should see two distinct hashes, two archive listings, two manifest summaries, two permission lists, and two certificate summaries. The two certificates should be identical if you rebuilt with the same test key. The archive listings should differ in at least one resource-related entry because of the changed string. The manifest package name and version should be identical. The permission lists should be identical.

A difference in the certificate is a finding to investigate, not a conclusion of tampering. A different build key explains it.

The permission lists should match because you did not change the source manifest between builds. If they differ, stop and check the build records. A permission difference in a controlled build means something changed outside the planned edit. Record the difference and investigate before writing a finding. In a real case you would not have build records, so a permission difference would remain an observation with several possible explanations.

The two hashes should differ because even a single changed resource alters the archive bytes. A matching hash between two files that you know are different would indicate a tool or file handling error. Check the paths you hashed. This is a useful integrity lesson because it shows that a hash detects byte changes without saying what changed.

## Technical Explanation

An APK is a ZIP archive. Its manifest is binary XML, which is why a text editor cannot read it. `aapt2` parses that format into readable fields. Those fields are written by the developer, so they are self-declared. The signature block is stronger evidence because the signature covers the archive contents. A certificate fingerprint identifies the signing key. A self-signed test key proves consistency, not the identity of a publisher.

DEX files hold compiled code. Their count and hashes help compare builds. Native libraries, if present, broaden capability. A difference in a resource string changes the archive but does not change what the application claims in its manifest. This is why field-by-field comparison matters.

A hash covers the whole file. It tells you that two files differ, but not which part differs. A field-by-field comparison narrows the difference. An archive listing shows which entries changed in size. A manifest summary shows whether declared identity changed. A certificate fingerprint shows whether the signing key changed. Together, these observations describe the difference without guessing at intent.

The resource table and compiled resources are part of the archive. A changed string may alter one resource entry. The DEX file should stay the same if no code changed. Confirming that gives a clean explanation: the code is unchanged and only a resource differs. If the DEX file also changed, the build process did more than you intended. Record that observation and investigate.

## Evidence Interpretation

State observations first. The baseline hash differs from the working copy hash. The manifest package name is the same in both. The certificate fingerprint is the same in both. One resource entry differs in size or content. Interpretation: the two packages are different builds of the same declared package, signed with the same test key. Uncertainty: the difference may be only the generated string you changed, based on your build record. A reviewer who lacks that record would need more analysis.

Do not state that one package is malicious. A difference is a fact. Malice is a conclusion that needs intent evidence, which this lab does not provide.

Write a short comparison table with one row per field. Include the file hash, file size, package name, version code, SDK levels, permission list, certificate fingerprint, DEX count, DEX hashes, and native library list. Mark each row as same or different. Add a note for any field that a tool could not read. A reader can then see exactly what was compared. This table is derived output and should be hashed with the other working files.

## Alternative Explanations

A different hash may result from a rebuild with a different tool version. A different certificate may result from a different signing key used for a test build. A missing entry may result from a build option. A permission difference may result from a source change. List each explanation and state which ones your build records rule out. This practice keeps a finding from outrunning the evidence.

## Validation Procedure

Confirm that both original hashes match the values recorded at creation. Confirm that `lab_original` contains no extracted files. Confirm that every extracted entry in `lab_output` has a recorded source. Recompute one entry hash from the original archive and compare. Confirm that the comparison table lists every field you examined. If a check fails, correct the working folder and repeat the affected step. Record the outcome of each check, including the ones that pass. A validation section that lists only failures leaves a reviewer unsure what was actually confirmed.


## Verification

Verify the evidence identifier, source hash, acquisition method and tool version before analysis. Recalculate the working-copy hash and compare it with the recorded value. Confirm that output artifacts were written to the working directory and not to the evidence image. Record each command and its observed output. A successful lab produces the expected output and a consistent evidence trail.

## Limitations

Static analysis cannot show what an application did at runtime. It cannot show whether a declared permission was granted. It cannot show whether code paths executed. The generated application is simple and has no native libraries, so that part of the workflow is not exercised. Certificate identity is self-signed and has no publisher meaning. Tool output changes between Android build tool versions.

Another limit is that the manifest describes what the developer declared, not what the installed system allowed. A permission may be declared and never granted. A component may be declared and never used. A version string may not match the code if the build was misconfigured. Treat each manifest field as a claim in the file. The certificate is a stronger anchor because it covers the bytes. Even then, a self-signed key proves only that the same key signed both packages.


## Troubleshooting

If a backup is encrypted, record the lock state and stop rather than attempting recovery. Missing application data often means it was never included in the backup. Verify the tool supports the installed OS version.

## Cleanup Instructions

Keep both APKs and the report in your lab archive. Delete extracted files that contain no needed information. Do not delete the manifest summaries or the certificate summaries; they are part of the derived record. If you used a published sample, record its licence before cleanup. Never remove entries from `lab_original`.

## Review Questions

1. Why is the manifest not readable with a text editor?
2. Which field is self-declared, and which field covers the archive contents?
3. What does a matching certificate fingerprint support?
4. Why does a hash difference not prove tampering?
5. What can DEX file hashes tell you about two builds?
6. Name two reasons a permission list might differ between builds.
7. What runtime questions cannot be answered by static inspection?

## References

- [APK Format and Manifest](https://developer.android.com/guide/topics/manifest/manifest-intro) — Android Developers. Accessed 2026-11-27.
- [aapt2](https://developer.android.com/tools/aapt2) — Android Developers. Accessed 2026-11-27.
- [App Signing](https://developer.android.com/studio/publish/app-signing) — Android Developers. Accessed 2026-11-27.
- [DEX Format](https://source.android.com/docs/core/runtime/dex-format) — Android Open Source Project. Accessed 2026-11-27.
- [NIST SP 800-101 Rev. 1, Guidelines on Mobile Device Forensics](https://csrc.nist.gov/pubs/sp/800/101/r1/final) — NIST. May 2014. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [SWGDE Digital Evidence Guidance](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
