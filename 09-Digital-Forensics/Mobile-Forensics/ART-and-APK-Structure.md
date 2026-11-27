---
title: ART and APK Structure
aliases:
  - Android Runtime and APK Format
  - Android Application Package Internals
tags:
  - digital-forensics
  - mobile-forensics
  - android
  - apk
type: architecture
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Android and iOS Depth
difficulty: advanced
---

# ART and APK Structure

> [!info]+ Key idea
>
> An APK is a ZIP archive that holds an Android application's code, resources, manifest, and signature. ART is the runtime that compiles and executes that code on the device. For an examiner, the APK gives version and identity facts before installation, while ART leaves compiled artifacts that reveal which code actually ran.

> [!warning]+ Evidence integrity rule
>
> Preserve the original evidence. Analyze a verified working copy. Record the evidence identifier, hashes, tool names and versions, timezones, and every transfer. A matching hash supports integrity. It does not prove authenticity or correct collection.

---

## 1. Fundamentals: APKs and the Runtime

An Android Package (APK) is the file format used to distribute and install an Android application. Technically it is a ZIP archive with a defined internal layout. It contains compiled code in DEX (Dalvik Executable) files, a binary manifest, compiled resources, native libraries, and a signature block. The APK is both a delivery format and an evidence source. An examiner can read its metadata without installing it.

The Android Runtime (ART) is the engine that runs application code. It replaced the older Dalvik virtual machine. ART compiles DEX bytecode into native instructions, either when the application is installed or during use. The compiled output is stored in files such as `.oat` and `.art` in the device's runtime directories. These files can reveal which application was compiled and, in some cases, when.

For an examiner the two topics connect through the application lifecycle. The APK describes what an application claims to be. ART artifacts describe what the device actually compiled and ran. Comparing the two can show gaps. An application installed outside the official store, a modified APK, or a sideloaded update may leave traces in both places.

### 1.1 Core terminology

| Term | Meaning |
|---|---|
| APK | Android Package, a ZIP archive containing an application |
| DEX | Dalvik Executable, the bytecode format used by Android |
| ART | Android Runtime, the engine that executes application code |
| AOT | Ahead-of-time compilation, compiling before execution |
| JIT | Just-in-time compilation, compiling during execution |
| OAT | The compiled output format produced by ART |
| Manifest | The binary XML file declaring components and permissions |
| resources.arsc | The compiled resource table |
| META-INF | The directory holding signature and certificate files |
| aapt | Android Asset Packaging Tool, used to inspect APK files |

### 1.2 A simple example

Consider a weather application downloaded as `weather.apk`. An examiner opens it with a ZIP tool and sees `classes.dex`, `AndroidManifest.xml`, `resources.arsc`, `META-INF/CERT.RSA`, and a `lib/` folder. The manifest declares the package name and version. The certificate identifies the signing key. The DEX file holds the code. None of this requires installing the application. It is a read-only inspection of a file.

After installation on a test device, ART compiles the DEX file into an OAT file in the runtime directory. The OAT file carries the package name and a compilation reason. An examiner who finds both the APK and the OAT file can compare version information. If they differ, the application may have been updated. The OAT file records the state of the installed code at the time of compilation.

### 1.3 Why APK analysis matters in forensics

APK analysis answers several questions before any device work begins. Which application is this? Who signed it? What version and what permissions does it declare? Does it contain native libraries that suggest extra capability? These answers shape the scope of the examination. They also help evaluate whether an application is legitimate or modified. A modified APK may carry a different signature from the published version.

### 1.4 History of the runtime

Early Android used the Dalvik virtual machine with just-in-time compilation. Each launch translated bytecode during execution. ART was introduced as a replacement and became the default runtime. It used ahead-of-time compilation to improve performance and battery life. Later versions combined AOT with JIT and profile-guided compilation. Each change altered the artifacts left on the device. An examiner should know which runtime model a device version used before interpreting compiled files.

### 1.5 The APK as a structured archive

Because an APK is a ZIP archive, standard ZIP tools can list and extract it. The internal structure is consistent across versions. The manifest is binary XML, not plain text, so a special tool is needed to read it. The resource table is also compiled. Signature files live under `META-INF`. Native libraries live under `lib/<architecture>/`. Understanding this layout lets an examiner navigate an APK without guesswork.

---

## 2. Technical Internals: Layout and Compilation

### 2.1 APK directory layout

A typical APK contains these entries. The exact set varies by application and build tool.

| Entry | Content | Forensic value |
|---|---|---|
| `AndroidManifest.xml` | Binary manifest with package, version, components, permissions | Identity and declared capability |
| `classes.dex` | Primary DEX file with compiled code | Code analysis and package identity |
| `classes2.dex` and higher | Additional DEX files for large applications | Same as primary DEX |
| `resources.arsc` | Compiled resource table | Application resources and strings |
| `res/` | Compiled layout, drawable, and value resources | Interface and embedded data |
| `META-INF/` | Signature certificate and manifest | Signing identity and integrity |
| `lib/` | Native shared libraries per architecture | Extra capability and third-party code |
| `assets/` | Raw files packaged by the developer | Uncompiled application data |

### 2.2 The binary manifest

The manifest is stored as binary XML with a string pool. Tools such as `aapt` parse it into readable form. It declares the package name, version code, version name, SDK levels, components, and permissions. Because it is compiled, a text editor cannot read it directly. An examiner who tries `cat` on the manifest will see binary data. That is expected, not corruption.

### 2.3 Signing and the certificate block

Every APK must be signed. The signature covers the contents of the archive. Android checks the signature during installation and update. The `META-INF` directory holds the certificate and signature files. The certificate identifies the signer but is usually self-signed, so it proves consistency rather than identity. An examiner can compare the certificate fingerprint with a published version. A mismatch is a strong indicator that the APK differs from the official build. It is not proof of malice by itself, because legitimate rebuilds exist.

### 2.4 DEX format and multidex

A DEX file holds class definitions, method definitions, and string data. It is designed for efficient execution on mobile devices. Large applications exceed the limits of one DEX file and use several, named `classes.dex`, `classes2.dex`, and so on. An examiner should list all DEX files and record their hashes. The string pool in a DEX file often contains URLs, endpoint names, and error messages that are useful for scoping.

### 2.5 ART compilation and OAT files

When an application is installed, ART may compile its DEX code into an OAT file. The OAT file contains machine code and metadata about the compilation. It lives in a runtime directory under `/data/dalvik-cache/` or a related path depending on the Android version. The compilation reason may be recorded as an install-time or a background compilation. An OAT file can persist after the source APK is removed. That makes it a useful artifact for showing that an application was present on the device.

The diagram below shows the path from APK to runtime artifacts.

```mermaid
flowchart TD
  APK["APK archive"] --> MAN["Binary manifest"]
  APK --> DEX["DEX files"]
  APK --> SIG["Signature in META-INF"]
  APK --> LIB["Native libraries"]
  DEX --> INSTALL["Installation on device"]
  INSTALL --> ART["ART compilation"]
  ART --> OAT["OAT compiled file"]
  ART --> PROFILE["Compilation profile"]
  OAT --> RUNTIME["Application execution"]
  MAN --> PERM["Declared permissions"]
```

The diagram separates static content in the APK from artifacts created on the device. The APK and its signature describe the package. The OAT file and profile are device-side evidence of compilation and use. An examiner should keep the two categories distinct in the report.

### 2.6 Profiles and JIT artifacts

Some Android versions use profile files to record which methods are used often. ART uses the profile to decide what to compile ahead of time. A profile file is device-side evidence that code paths were executed. It does not record who executed them. It also does not record exact times in a simple form. An examiner can use a profile as supporting evidence of use, with clear limitations.

### 2.7 Native libraries

An APK may include native shared libraries under `lib/`. These are compiled for specific processor architectures. They may implement performance-critical code or third-party components. Their presence broadens the application's capability. An examiner should list them and note any unusual names. A library name alone does not reveal its function. Strings and imports inside the library may help, but deeper analysis belongs in malware or reverse-engineering work.

---

## 3. Forensic Analysis: Reading APK and Runtime Evidence

### 3.1 Observable evidence

Static observations come from the APK file. They include the file hash, size, package name, version code, version name, signing certificate fingerprint, declared permissions, DEX count, and list of native libraries. Device-side observations come from ART artifacts. They include OAT file names, compilation reasons, and profile presence. Each observation has a source and a time.

- Observation: the APK declares package `com.example.weather` and version code 42.
- Interpretation: the file describes that package and version.
- Assumption to avoid: assuming the APK was installed on the device without an installation artifact.

### 3.2 Artifact creation and storage

The APK is created by the developer and distributed to the user. OAT files are created by ART during installation or background compilation. Profiles are created as the application runs. The storage locations differ. An APK may be in a download directory or a package cache. OAT files live in runtime directories. Profiles live beside them. Record the full path for every artifact.

### 3.3 Supported conclusions

From a certificate fingerprint the examiner can support a claim that an APK matches or differs from a published build. From an OAT file the examiner can support a claim that code for a package was compiled on the device. From a profile the examiner can support a claim that some code paths were used. None of these proves a person's action. State the claim at the artifact level.

### 3.4 Unsupported conclusions and alternatives

An APK in a download directory does not prove installation. An OAT file does not prove that the application was opened by a user. A compiled profile does not identify a person. Alternative explanations include automatic compilation after install, background updates, and test automation. List plausible alternatives before drawing a conclusion.

### 3.5 Reliability and limitations

APK metadata is reliable when read from a verified copy with a documented tool. The manifest is self-declared, so a modified APK can declare false values. The signature is stronger because it covers the archive. OAT files may be regenerated during updates, so they reflect a compilation state rather than the full history. Correlate with package metadata and application data.

### 3.6 Correlation with other evidence

Compare the APK version with the version recorded in package metadata. Compare the certificate with a published official sample. Compare OAT presence with the installation record. Agreement across sources supports a finding. Disagreement needs an explanation, such as an update, a sideload, or a rebuild. Keep each source separate in the notes.

### 3.7 Worked example

An examiner finds an APK named `weather.apk` in an authorized test device's download folder. The manifest declares version code 42. Package metadata on the device reports version code 43 for the same package. The examiner does not conclude tampering. Instead, the examiner states that the downloaded file is older than the installed version. A legitimate update explains the difference. The report notes that the APK was not the installed source.

### 3.8 Documentation checklist

Record the APK path, size, SHA-256 hash, package name, version code and name, certificate fingerprint, DEX file count, native library list, and the tool version used. For ART artifacts record the path, package name, compilation reason if visible, and timestamps. Keep the raw tool output and the parsed summary together. Hash both.

---

## 4. Practical Implementation: Inspecting an APK

The commands below are for an authorized lab using a sample APK that you own or that comes from an authorized dataset. Output shown is illustrative. Validation status is `NOT_TESTED`.

### 4.1 Listing archive contents

```bash
unzip -l sample.apk
unzip -p sample.apk AndroidManifest.xml > lab_output/manifest.bin
unzip -p sample.apk META-INF/CERT.RSA > lab_output/cert.rsa
```

`unzip -l` lists entries. `unzip -p` writes one entry to standard output, which is redirected into the working directory. Expected output is a list of archive entries and two extracted files. Interpretation: the entry list reveals DEX files, libraries, and the signature directory. Errors: a corrupt archive produces a ZIP error. Limitations: this does not parse binary XML.

### 4.2 Reading the manifest with aapt

```bash
aapt dump badging sample.apk | head -50
aapt dump permissions sample.apk
```

Purpose: convert the binary manifest to readable text. Installation: `aapt` ships with Android build tools. Syntax: `dump badging` prints general metadata, `dump permissions` prints declared permissions. Expected output includes package name, version codes, SDK levels, and permission names. Interpretation: these are self-declared values, not verified facts about behavior. Errors: a missing SDK path may prevent execution. Limitations: newer builds may require `aapt2`.

### 4.3 Verifying the signature

```bash
keytool -printcert -file lab_output/cert.rsa
```

`keytool` prints certificate details including the owner and fingerprint. Expected output is a certificate summary. Interpretation: the fingerprint can be compared with a published value. Errors: an unsupported certificate format fails. Limitations: a self-signed certificate proves consistency, not identity. Defensive relevance: developers should protect signing keys because the signature controls updates.

### 4.4 A Python inventory of APK contents

Objective: produce a CSV inventory of one APK. Dependencies: Python 3.10 or later, standard library.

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
rows = []
with zipfile.ZipFile(apk) as archive:
    for info in archive.infolist():
        rows.append((info.filename, info.file_size, info.compress_size))
with out.open("w", newline="", encoding="utf-8") as handle:
    writer = csv.writer(handle)
    writer.writerow(["apk_sha256", digest])
    writer.writerow(["entry", "uncompressed", "compressed"])
    writer.writerows(rows)
print("inventory written for", apk.name)
```

The script hashes the APK and lists every entry with sizes. Execution: `python3 apk_inventory.py sample.apk lab_output/apk_inventory.csv`. Expected output is a confirmation line. Interpretation: the inventory supports comparison with a published sample. Error handling: a non-ZIP file raises a clear error. Evidence integrity: the APK is read-only input. Limitation: the script does not parse the manifest or signature.

### 4.5 Inspecting ART artifacts on a test device

```bash
adb shell ls -l /data/dalvik-cache
adb shell ls -l /data/app/*/oat
```

These commands list compiled runtime files on a device where access is permitted. Expected output is a set of `.oat` or `.odex` files with owners and times. Interpretation: presence indicates compilation for an installed package. Errors: a standard shell may be denied. Limitations: paths differ by Android version. Never alter these files during acquisition.

---

## 5. Advanced: Correlation, Limits, and Scale

### 5.1 Automation across many APKs

An examiner with a folder of APKs can inventory all of them with a script. Each file gets a hash, a manifest summary, and a certificate fingerprint. Aggregation supports questions such as which applications share a signing certificate. Keep raw output separate from parsed tables so a parsing error can be fixed without re-extracting.

### 5.2 Timeline construction

APK files carry file system timestamps. OAT files carry compilation times. Profiles may carry use-related metadata. Package metadata carries installation and update times. Place all of these on a timeline in one timezone and keep the original values. A compilation time is a system event. It is not the time a person opened the application. State that distinction in the report.

### 5.3 Cross-source correlation

Correlate the APK certificate with a published official build. Correlate the manifest permissions with runtime permission state from [[Android-Permissions]]. Correlate OAT presence with [[Android-Application-Sandbox]] data directories. Agreement strengthens a finding. Disagreement points to an update, a sideload, or a modification. Each source must be documented independently.

### 5.4 Encrypted evidence

An APK in a download folder is often readable even when application data is encrypted. ART artifacts may also be readable. This gives the examiner a map of installed applications without exposing their data. Use the map to decide where deeper acquisition is worth the effort. Do not claim that a readable APK means readable application data.

### 5.5 Anti-forensic indicators

A certificate that differs from the official build, a debug build in production, an unusual native library, or an APK with excessive permissions deserves attention. Each also has a legitimate explanation. A developer may sideload a test build. An enterprise may repackage an application. Report observations and alternatives.

### 5.6 Large-scale processing

Fleet or case-scale processing benefits from a standard inventory format. Store hashes, manifest fields, and certificate fingerprints in a database. Query for shared certificates or unexpected versions. Keep the raw APKs in controlled storage with chain-of-custody records. Derived tables are analytical output, not evidence.

### 5.7 Research considerations

Build tools and runtime behavior change with Android releases. New DEX layouts, new compilation strategies, and new package formats appear. Verify tool compatibility with the sample before relying on output. Treat any new behavioral claim as a hypothesis until tested on a controlled device.

### 5.8 Final caution

An APK describes an application. ART artifacts describe compilation and use on a device. Neither describes a person directly. Keep the chain from observation to interpretation explicit, and write limitations beside every finding.

### 5.9 Understanding the install pipeline in detail

The path from an APK file to a running application has several stages, and each stage creates or changes artifacts. First, the package manager verifies the signature and parses the manifest. Second, it copies the APK into a package directory, often under `/data/app/`. Third, it creates the application's private data directory and assigns a UID. Fourth, ART compiles the DEX files into OAT files. Fifth, the system registers the application's components so they can be launched. An examiner who understands these stages can explain why a file appears in one place and a compiled artifact in another.

A sideloaded application follows the same pipeline but enters through a different route. The package manager may record the installer package name. That record can show whether the application came from a store, a file manager, or a command-line tool. It is a system-level observation. It does not prove who initiated the install. An enterprise device may install packages through a management agent, which is a legitimate path.

Updates change the picture. When an application is updated, the package manager replaces the APK and may recompile the code. Old OAT files may be removed. Private data usually survives the update if the signature matches. This means the data directory can contain records older than the current APK. An examiner should not assume that all application data was created by the current version.

### 5.10 Comparing an APK with a reference sample

A common task is to compare a questioned APK with a known published build. The comparison should proceed in a fixed order. First, compare the file hashes. A match ends the comparison quickly. Second, compare the certificate fingerprint. A different signer is a strong difference. Third, compare the manifest fields, including package name, version code, and declared permissions. Fourth, compare the list of archive entries and their sizes. Fifth, compare the DEX file hashes. Each step produces a recorded observation.

A difference at any step is not automatically suspicious. Different build tools produce different archive layouts. Localisation and configuration changes alter resources. A rebuild by the same developer may use a new certificate if the old key was replaced. The report should state exactly which fields differ and list explanations. A conclusion about modification requires a trusted reference for the exact variant and version.

### 5.11 The value of string data

DEX files and native libraries contain strings. These may include endpoint addresses, API names, error messages, and configuration values. For an examiner, strings help scope network evidence and identify third-party components. A string that looks like an address is a lead, not proof of communication. It may be unused code. Record the string and its source file. If network records are in scope, compare the string with observed connections. Keep the two sources separate.

String extraction has limits. Minimisation and obfuscation can remove or hide strings. A missing string does not prove that a capability is absent. Do not write "no network activity" from an empty string search. Write "no matching strings were observed in the files examined."

### 5.12 Profiles and the question of use

A compilation profile is often treated as evidence that an application was used. That treatment needs care. Profiles may be generated by background processes or by installation logic. They may be updated by the system without direct user interaction. A profile indicates that certain code paths were considered important enough to compile. It is supporting evidence of use, not proof of a user session. Pair it with application data records and system logs before making a stronger claim.

### 5.13 A short case scenario

An authorized examination asks whether a messaging application on a test device was a modified build. The examiner collects the installed APK from the package directory, hashes it, and reads the manifest. The package name and version match the published application. The certificate fingerprint does not. The examiner also finds an extra native library that is not in the published sample. The report states these observations. It interprets them as evidence that the installed package differs from the published build. It lists explanations, including an enterprise rebuild and a developer sideload. Without a policy record or an installation source record, the examiner does not claim malicious modification. The finding stays within what the files support.

### 5.14 Recording evidence integrity for APK work

Every APK and every extracted file should enter an evidence record. Record the source path, the collector, the date and time with timezone, the acquisition method, the tool name and version, the hash algorithm and value, and the storage location. Keep the original APK in read-only storage. Perform extraction and parsing in a working directory. When a tool produces a report, hash that report as derived output. This discipline matters because an APK is small and easy to replace. Without a hash, a reviewer cannot tell whether the file later changed.

### 5.15 Final caution on self-declared data

The manifest is written by the application developer. It declares what the application says it does. It is useful but self-declared. A permission declaration does not prove that the permission was granted, as explained in [[Android-Permissions]]. A version string does not prove that the code matches that version. The signature is stronger because it covers the archive contents. Use it as the anchor when comparing builds. Always label manifest fields as declared values in the report.

> [!note]+ Key limitation
>
> Analyze only APKs you own or that come from an authorized dataset. Do not reverse engineer software in violation of license terms. All examples here assume an authorized lab.

---

## References

- [Android Runtime](https://source.android.com/docs/core/runtime) — Android Open Source Project. Accessed 2026-11-27.
- [APK Format](https://developer.android.com/guide/topics/manifest/manifest-intro) — Android Developers. Accessed 2026-11-27.
- [aapt and aapt2](https://developer.android.com/tools/aapt2) — Android Developers. Accessed 2026-11-27.
- [DEX Format](https://source.android.com/docs/core/runtime/dex-format) — Android Open Source Project. Accessed 2026-11-27.
- [Android Application Signing](https://developer.android.com/studio/publish/app-signing) — Android Developers. Accessed 2026-11-27.
- [NIST SP 800-101 Rev. 1, Guidelines on Mobile Device Forensics](https://csrc.nist.gov/pubs/sp/800/101/r1/final) — NIST. May 2014. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [SWGDE Digital Evidence Guidance](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
