---
title: Android Application Sandbox
aliases:
  - Android App Sandbox
  - Android UID Isolation
tags:
  - digital-forensics
  - mobile-forensics
  - android
  - sandbox
type: architecture
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Android and iOS Depth
difficulty: intermediate
---

# Android Application Sandbox

> [!info]+ Key idea
>
> Android gives each application its own Linux user identity. The kernel uses that identity to keep one application's files and memory away from every other application. For an examiner, the sandbox explains why application data is isolated and why ordinary shell access often cannot read it.

> [!warning]+ Evidence integrity rule
>
> Preserve the original device or image. Analyze a verified working copy. Record the device identifier, acquisition method, tool name and version, timezones, and every transfer. A matching hash supports integrity. It does not prove authenticity or correct collection.

---

## 1. Fundamentals: What the Application Sandbox Is

The Android application sandbox is a set of kernel-enforced boundaries around each application. Every installed application runs as a distinct Linux user. Linux identifies users with a number called a User Identifier (UID). Files carry the UID of the user that created them. The kernel allows the owner UID to read those files and blocks other UIDs. This simple rule is the heart of the sandbox.

The sandbox exists because mobile devices hold sensitive data. A photo application, a banking application, and a game may all run on one phone. Without separation, any of them could read the data of the others. The sandbox prevents that. It also protects the operating system from applications, because system files have different owners and SELinux contexts.

For an examiner, the sandbox is both a help and a limit. It is a help because it explains the clean structure of application data directories. Each package has its own directory under `/data/data`. It is a limit because the shell account used by the Android Debug Bridge (ADB) is not the owner of those files. On a standard device, `adb shell` cannot read application private data. An examiner must obtain a logical backup, use a privileged method on a test device, or rely on an image with keys to see that data.

### 1.1 Core terminology

| Term | Meaning |
|---|---|
| UID | User Identifier, the kernel number that identifies an owner |
| GID | Group Identifier, a number that identifies a group of users |
| Package name | The unique identifier of an Android application, such as `com.example.app` |
| Process | A running instance of a program with its own memory |
| Address space | The private memory region assigned to a process |
| Zygote | The system process that starts application processes |
| Domain | An SELinux label applied to a process |
| Context | An SELinux label applied to a file or process |
| Private data directory | The folder where an application stores its own files |
| Shared UID | A configuration that lets related applications share one UID |

### 1.2 A simple example

Imagine two applications named `com.example.notes` and `com.example.camera`. During installation the system assigns UID 10085 to the notes application and UID 10086 to the camera application. The notes application creates a database file owned by 10085. When the camera application tries to open that file, the kernel checks the owner. The owner is 10085, the caller is 10086, and the permission bits do not grant access. The kernel returns a permission error. The sandbox has worked.

Now imagine an examiner connects the phone to a workstation and runs `adb shell`. The shell runs as UID 2000, which is neither 10085 nor 10086. When the shell tries to list `/data/data/com.example.notes`, the kernel again denies access. The examiner sees a permission error. This is not a tool failure. It is the sandbox doing its job.

### 1.3 Why the sandbox matters in forensics

The sandbox shapes every mobile examination plan. It tells the examiner which acquisition method can reach which data. A backup may include application files if the application allowed backup. A physical image may contain the files but encrypted. A root shell on a test device can read them but changes the device state. Each option has a consequence that must be recorded.

The sandbox also shapes interpretation. A file in an application's private directory was created by code running under that application's UID. That is a strong link to the application. It is not a strong link to a specific person. The same application may run in the background. Keep those two conclusions separate.

### 1.4 Evolution of the sandbox

The UID model has been present since early Android. SELinux was added later to cover gaps that UID separation alone could not close. Runtime permissions added user-controlled gates for sensors and media. Scoped storage changed how applications reach shared media. Each change added a layer rather than replacing the base. A device from any era still uses UID separation. The extra layers decide what else applies.

### 1.5 Three misconceptions to avoid

First, the sandbox is not the same as a permission. A permission grants a resource; the sandbox limits the reach of a process. An application can hold the location permission and still be unable to read another application's database. Second, the sandbox is not encryption. owner rules decide who can open a file while it is running; encryption decides whether raw bytes are readable at all. Third, the sandbox is not perfect concealment. A backup or a cloud sync can lawfully export data that the sandbox protects locally. Keep these three ideas separate in reasoning and in writing.

### 1.6 A second simple example

Consider a messaging application that stores messages in a SQLite database. The database is owned by the messaging UID. A wallpaper application runs under a different UID and cannot open it. If the messaging application grants a content provider to a contact widget, the widget may read selected fields through a controlled interface. The interface is an explicit sharing path. It does not expose the whole database. An examiner who finds shared records should look for the content provider that exposed them rather than assuming a sandbox failure.

---

## 2. Technical Internals: How Isolation Is Built

### 2.1 UID assignment at install time

When the package manager installs an application, it allocates a UID from a dedicated range. Application UIDs are separate from system UIDs and shell UIDs. The assignment is stored in package metadata. It stays with the application until it is uninstalled. If the application is removed and reinstalled, it may receive a different UID. This matters because files left behind by the old installation carry the old UID and may become unreadable to the new one.

Some applications share a UID. This happens when they are signed with the same certificate and declare a shared UID in their manifests. Shared UID applications can read each other's files. That is an intentional exception to normal isolation. An examiner should check for it when two applications appear to share data.

### 2.2 Process isolation and the Zygote

Android starts applications through a special process called the Zygote (a process that preloads common libraries and forks to create new application processes). When an application launches, the Zygote forks itself. The child process receives a new UID and a new address space. Because it inherited preloaded libraries, startup is fast. Because it is a separate process, it cannot read another application's memory.

Each process also gets a private heap and stack. The kernel maps memory so that virtual addresses in one process point to different physical memory than the same addresses in another process. This is virtual memory isolation. It is described further in `06-Operating-System-Security/`. An examiner who captures a process dump from one application should not expect it to contain another application's data.

### 2.3 File permissions and directory structure

The private data directory follows the path `/data/data/<package_name>/`. Common subdirectories include `databases` for SQLite files, `shared_prefs` for XML preference files, `files` for general data, and `cache` for temporary data. Each directory and file is owned by the application UID. The directory mode is typically set so only the owner can enter and read.

The diagram below shows how package names, UIDs, and directories connect.

```mermaid
flowchart TD
  PM["Package manager installs application"] --> UID["Assign unique UID"]
  UID --> PROC["Application process runs as UID"]
  UID --> DIR["Create /data/data/package directory"]
  DIR --> DB["databases folder with SQLite files"]
  DIR --> PREFS["shared_prefs folder with XML files"]
  DIR --> CACHE["cache folder with temporary files"]
  PROC --> SE["SELinux domain assigned to process"]
  DIR --> SEF["SELinux context assigned to files"]
  SE --> POLICY["SELinux policy controls access"]
  SEF --> POLICY
```

The diagram shows parallel branches. The UID controls file ownership. SELinux adds a second control on both the process and its files. An access is allowed only when both the owner rule and the policy permit it. This is why becoming root does not automatically grant access on a modern device.

### 2.4 SELinux domains for applications

SELinux assigns application processes to domains such as `untrusted_app`. System components run in different domains. The policy contains rules that deny `untrusted_app` access to most system files and to other applications' data. The policy also contains `neverallow` rules that forbid even privileged domains from granting certain access. This closes the gap that root access would otherwise open. More detail is in [[Android-SELinux]].

### 2.5 Isolated processes and services

An application can request an isolated process for a component. An isolated process has no permissions of its own and runs in a restricted domain. It is used for handling untrusted content such as web data. For an examiner, an isolated process means that artifacts created by that component may live in a separate area and may be deleted quickly. Volatile evidence from these processes is easy to lose.

### 2.6 Multi-user and profile separation

Each Android user account has its own UID range. Work profiles add another boundary. Application data for a work profile appears under a different path than personal data. The package name may be identical in both profiles. An examiner must record which profile is in scope. A logical acquisition of one profile does not automatically include another. [[Mobile-Device-Management]] explains how work profiles are administered.

### 2.7 Backups as a controlled exception

Android backups are a deliberate exception to strict sandboxing. If an application allows backup, its private data can be packaged into a backup file. The backup agent runs with the application's identity and writes a compressed archive. On modern Android, auto backup and key-value backup follow different rules. The examiner should treat a backup as an authorized view of application data, not as a bypass. See [[Android-Backup-Formats]] for the archive structure.

### 2.8 The access decision step by step

When a process opens a file, the kernel runs several checks in order. Understanding the order helps an examiner explain why an access succeeded or failed.

1. The process presents its UID and GID to the kernel.
2. The kernel reads the file's owner and mode bits.
3. If owner rules allow the access, the kernel then asks SELinux whether the process domain may access the file context.
4. If SELinux denies the access, the operation fails even though owner rules allowed it.
5. If both allow it, the file is opened and a handle is returned.

The practical result is that the strictest layer wins. A root process passes step three but still fails step four when policy forbids it. A shell process fails step two before policy is even consulted. The sequence diagram below shows the flow.

```mermaid
sequenceDiagram
  participant APP as Application process
  participant KERN as Linux kernel
  participant SEL as SELinux policy
  participant FILE as Private data file
  APP->>KERN: Open file request
  KERN->>KERN: Check UID and mode bits
  KERN->>SEL: Ask domain to context rule
  SEL-->>KERN: Allow or deny
  KERN-->>APP: Handle or permission error
  KERN->>FILE: Read when allowed
```

The diagram shows that both checks happen before the file is read. An examiner who sees a permission error should record which layer produced it when the system provides that detail. The message text is an observation. It is not proof of a particular root cause unless corroborated.

### 2.9 Shared storage and media boundaries

Not all data sits in private directories. Shared media lives in paths presented to applications through a media store. Scoped storage restricts how applications write there and requires them to use system interfaces for other applications' media. This changes the forensic picture. An examiner may find media in a shared location even though the creating application's private directory is empty. The presence of shared media does not identify the creating application without additional metadata such as EXIF (image metadata) fields or media store records.

---

## 3. Forensic Analysis: Reading the Sandbox

### 3.1 Observable evidence

On a device where the examiner has legitimate privileged access, the owners of application files can be observed directly. The command `ls -l` prints UID and GID. The command `id` prints the current identity. Package metadata can be queried with `pm list packages -U` on some builds. Each output is an observation.

- Observation: a database file is owned by UID 10085 and the shell UID is 2000.
- Interpretation: the shell cannot read the file through normal owner permissions.
- Assumption to avoid: assuming the file is encrypted because it cannot be read. It may simply be owner-protected.

### 3.2 Artifact creation and storage

Application data is created whenever the application writes state. Databases hold structured records. Preference files hold settings. Cache files hold temporary copies. The sandbox keeps these together under the package directory. A deletion inside the application may remove the database row but leave a Write-Ahead Log (WAL, a file that records changes before they are merged into the database). WAL files are important artifacts and are covered in [[Android-Application-Databases]].

### 3.3 Supported conclusions

From file ownership an examiner can support a narrow conclusion. A file owned by UID 10085 was created by code running with that UID. If package metadata maps 10085 to `com.example.notes`, the file is associated with that package. The conclusion is about the package, not the person. State the mapping and the source of the mapping.

A second supported conclusion concerns scope. If a work profile exists and the data path belongs to the work profile, the artifact belongs to corporate scope. If the authorization covers only personal data, stop and seek direction.

### 3.4 Unsupported conclusions and alternatives

File ownership does not prove when a file was created or who initiated the action. Timestamps can be changed by the application or by a clock change. A file in a cache directory does not prove that a user viewed the content. A shared UID does not prove that both applications were actively used. List these alternatives in the report.

Another trap is assuming that absence means deletion. If the shell cannot read a directory, it cannot list its contents. An empty listing may mean "no files" or "no permission." Record the exact error. Only a method with legitimate access can distinguish the two.

### 3.5 Reliability, limitations, and correlation

Ownership data is reliable when read from a verified image or a controlled device. It is less reliable when read from a device that may have been modified. Correlate UID mappings with package metadata from at least one other source. When sources disagree, record both. The sandbox itself is a stable concept, but its implementation varies by Android version and vendor.

### 3.6 A worked artifact table

| Artifact | Path pattern | Owner | Meaning | Limit |
|---|---|---|---|---|
| SQLite database | `/data/data/pkg/databases/*.db` | App UID | Structured application records | May be encrypted by the app |
| Preference file | `/data/data/pkg/shared_prefs/*.xml` | App UID | Settings and small values | May hold tokens |
| Cache file | `/data/data/pkg/cache/` | App UID | Temporary copies | Often deleted |
| Package metadata | `/data/system/packages.xml` | System | UID to package mapping | Needs privileged read |
| WAL file | `/data/data/pkg/databases/*.db-wal` | App UID | Unmerged database changes | Volatile under deletion |

### 3.7 A worked interpretation

An examiner finds a preference file owned by UID 10085 containing a token value. Package metadata maps 10085 to `com.example.notes`. The examiner records three statements. Observation: the file exists with that owner and value. Interpretation: the file was written by code running as the notes application. Uncertainty: the token may be valid, expired, or copied from another source. The examiner does not state that a person logged in at a particular time. That would require a server log or an application event record.

### 3.8 Documentation checklist for sandbox work

Record the package name, assigned UID, the path examined, the owner and mode bits, the SELinux context where available, the acquisition method, and the exact command used. Record whether the device was a personal or work profile. Record any permission error verbatim. Keep the observation, the interpretation, and the uncertainty in separate fields so a reviewer can see the reasoning.

---

## 4. Practical Implementation: Observing Isolation

The commands below are for an authorized emulator or test device. Output shown is illustrative. Validation status is `NOT_TESTED` because the author did not execute them.

### 4.1 Checking identity and package UIDs

```bash
adb shell id
adb shell pm list packages -U
adb shell ls -l /data/data
```

`id` prints the shell identity. `pm list packages -U` prints package names with their UIDs where supported. `ls -l /data/data` lists application directories with owners, but usually fails on a standard device. Expected output on a non-root device is a permission error for the last command. Interpretation: the error confirms that the sandbox blocks the shell. Common errors: `Permission denied` is expected, not a bug. Limitation: some builds hide the `-U` option.

### 4.2 Using run-as on a debuggable application

On a debug build, `run-as` lets a developer inspect an application's own data. It only works for applications marked debuggable.

```bash
adb shell run-as com.example.app ls -la files
```

Purpose: read a debuggable application's data without root. Privileges: the application must be debuggable and the shell must be authorized. Expected output: a directory listing of the application's files. Interpretation: this is a development feature, not a general acquisition method. Limitations: release applications are not debuggable, and using this on a production device is out of scope. Defensive relevance: developers should never ship debuggable builds.

### 4.3 Parsing a UID map with Python

Objective: build a package-to-UID table from a `pm list packages -U` dump. Dependencies: Python 3.10 or later, standard library.

```python
# NOT_TESTED - illustrative example for an authorized lab
import json
import sys
from pathlib import Path

source = Path(sys.argv[1])
out = Path(sys.argv[2])
mapping = {}
for line in source.read_text(encoding="utf-8").splitlines():
    if not line.startswith("package:"):
        continue
    fields = line.split()
    name = fields[0].split(":", 1)[1]
    uid = fields[1].split(":", 1)[1] if len(fields) > 1 else "unknown"
    mapping[uid] = name
out.parent.mkdir(parents=True, exist_ok=True)
out.write_text(json.dumps(mapping, indent=2, sort_keys=True), encoding="utf-8")
print(f"mapped {len(mapping)} UIDs")
```

The parser reads each `package:` line, extracts the name and UID, and writes a JSON map. Execution: `python3 uidmap.py packages.txt lab_output/uidmap.json`. Expected output is a count. Interpretation: the map links a file owner to a package name in later analysis. Error handling: lines without a UID are recorded as unknown. Evidence integrity: write output only to a working directory. Limitation: the format depends on the Android build.

### 4.4 Recording a permission error safely

When a command fails, capture the error text into the triage folder rather than discarding it. A permission error is a useful observation about the sandbox. Use `2>` redirection to write standard error to a file, and record the command line and time in the notes. Do not retry with elevated privileges on evidence you are not authorized to modify.

### 4.5 A backup-based view of application data

On a device you control, an authorized backup can expose application files that the shell cannot read. The command below creates a backup of one package into a file in the working directory. It is deprecated on recent Android versions and may produce an empty archive. Use it only on a test device.

```bash
adb backup -f lab_output/example.ab -noapk com.example.app
```

Purpose: create a logical view of one application's data. Syntax: `-f` sets the output file, `-noapk` excludes the installation package, and the final argument is the package name. Privileges: the device must be unlocked and the user must approve the backup prompt. Expected output: a file beginning with the `ANDROID BACKUP` header. Interpretation: the archive contains a tar stream that may be compressed and encrypted. Errors: an empty file means the application disallowed backup or the command is unsupported. Limitation: this is not a full file system image and does not capture volatile state. Defensive relevance: developers should assume backup content can leave the device and avoid storing secrets in backups.

### 4.6 Extracting a backup archive for review

A `.ab` file usually starts with a header followed by a compressed tar stream. A small Python script can strip the header and decompress the remainder into a working directory.

```python
# NOT_TESTED - illustrative example for an authorized lab
import gzip
import io
import sys
import tarfile
from pathlib import Path

data = Path(sys.argv[1]).read_bytes()
marker = b"\n"
pos = data.find(marker, data.find(b"ANDROID BACKUP")) + 1
body = data[pos:]
if body[:2] == b"\x1f\x8b":
    body = gzip.decompress(body)
out = Path(sys.argv[2])
out.mkdir(parents=True, exist_ok=True)
with tarfile.open(fileobj=io.BytesIO(body), mode="r:") as tar:
    tar.extractall(out, filter="data")
print("extracted backup into", out)
```

The script locates the header, decompresses gzip data when present, and extracts the tar stream. Execution: `python3 unpack_ab.py example.ab lab_output/unpacked`. Expected output: a directory tree with application files. Error handling: a missing header or encrypted backup causes a clear failure. Evidence integrity: the source `.ab` file is read-only input. Limitation: encrypted backups cannot be unpacked without the password, and that case is out of scope here.

---

## 5. Advanced: Isolation Under Real Conditions

### 5.1 Automation of sandbox triage

A scripted triage collects identity, package UIDs, and the list of users for every device in a case. Store each capture with the device serial and a hash. Compare results across devices to find shared UIDs or unexpected profiles. Automation reduces missed steps but never replaces reading the output.

### 5.2 Timeline and cross-source correlation

Sandbox artifacts carry timestamps. Database rows may hold time values in UTC or in epoch seconds. Preference files are written when settings change. WAL files record recent transactions. Combine these with file system timestamps and package installation records. Convert everything to one timezone and keep the original values. Correlation between a permission grant record and a database write can support a sequence of events, but it cannot prove who acted.

### 5.3 Encrypted evidence and the sandbox

On a device with file-based encryption, some application files are encrypted with credentials-protected keys. The sandbox still applies after decryption. An examiner who obtains a backup may see clear data without seeing the raw encrypted blocks. Keep the two views separate in the report. State which acquisition route produced each artifact.

### 5.4 Anti-forensic indicators

Unusual UID ownership, a shared UID between unrelated packages, or a debuggable release build may indicate tampering. Each also has a legitimate explanation. A developer may enable debugging. A vendor may share UIDs between components. Record the observation, list the explanations, and avoid a conclusion from the indicator alone.

### 5.5 Large-scale and research considerations

At scale, sandbox maps help answer questions such as which applications hold a given permission. Scripts can join UID maps with permission lists. Research continues into how new storage models change the location of application data. Keep the map as a living artifact and update it when the device set changes.

### 5.6 A case-style scenario

An authorized examination of a company test device asks whether a notes application held a saved draft. The examiner first maps UIDs to packages. The shell cannot read the private directory, so the examiner obtains an authorized logical backup of that package. The backup contains a SQLite database and a preference file. The examiner hashes both, works on copies, and queries the database for a draft table. The finding states that a draft record exists in the application data. It does not state who wrote it or when a person saw it. The scope excluded cloud records, so the examiner notes that a cloud copy may exist outside the examination. This scenario shows how sandbox knowledge shapes method, finding, and limitation.

### 5.7 Future changes to watch

Storage models continue to change. Scoped storage already moved media away from direct paths. Private compute and isolated services may move sensitive processing into areas that ordinary acquisition cannot see. The constant is that the kernel still enforces identity boundaries. An examiner who understands the UID model can adapt to new paths. An examiner who memorizes paths alone will struggle when they change.

> [!note]+ Key limitation
>
> The sandbox is a boundary, not a challenge to defeat. Never bypass a lock screen or extract another person's private application data. All examples here assume an emulator or a test device you control.

---

## References

- [Android Application Sandbox](https://source.android.com/docs/security/app-sandbox) — Android Open Source Project. Accessed 2026-11-27.
- [Android Security Overview](https://source.android.com/docs/security) — Android Open Source Project. Accessed 2026-11-27.
- [Android SELinux](https://source.android.com/docs/security/selinux) — Android Open Source Project. Accessed 2026-11-27.
- [Application Fundamentals](https://developer.android.com/guide/topics/fundamentals) — Android Developers. Accessed 2026-11-27.
- [Android Debug Bridge](https://developer.android.com/tools/adb) — Android Developers. Accessed 2026-11-27.
- [NIST SP 800-101 Rev. 1, Guidelines on Mobile Device Forensics](https://csrc.nist.gov/pubs/sp/800/101/r1/final) — NIST. May 2014. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [SWGDE Digital Evidence Guidance](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
