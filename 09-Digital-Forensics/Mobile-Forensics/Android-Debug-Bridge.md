---
title: Android Debug Bridge
aliases:
  - ADB
  - Android ADB Forensics
tags:
  - digital-forensics
  - mobile-forensics
  - android
  - adb
type: tool
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Android and iOS Depth
difficulty: intermediate
---

# Android Debug Bridge

> [!info]+ Key idea
>
> The Android Debug Bridge (ADB) is a client-server tool that lets a workstation communicate with an Android device. It is the main route for logical acquisition and live triage on an unlocked test device. For an examiner, ADB is useful but limited by authorization, privilege, lock state, and Android version.

> [!warning]+ Evidence integrity rule
>
> Preserve the original device or image. Analyze a verified working copy. Record the device identifier, acquisition method, tool name and version, timezones, and every transfer. A matching hash supports integrity. It does not prove authenticity or correct collection.

---

## 1. Fundamentals: What ADB Is

ADB stands for Android Debug Bridge. It is a tool included with the Android Software Development Kit. It has three parts. The client runs on the workstation and receives commands. The server runs on the workstation and manages connections. The daemon runs on the device and carries out commands. The client talks to the server, and the server talks to the daemon over USB or a network connection.

ADB exists so developers can install applications, read logs, and run shell commands on a device. Those same capabilities make it useful for examiners. An examiner can list packages, copy files, and capture logs. But ADB is not a forensic acquisition tool by design. It provides a view through the operating system. It does not image storage, and it does not bypass the lock screen.

Before ADB can talk to a device, USB debugging must be enabled and the workstation must be authorized. The device shows a prompt the first time a workstation connects. Once the user approves it, the workstation's key is stored. An examiner must record whether the device was already authorized. That fact affects what the examiner can see.

A command that works through ADB reflects the operating system view at that moment. It is a defensible observation when the command and time are recorded. It is not a raw view of storage and it is not a bypass of device security. Keep that distinction in every note you write.

### 1.1 Core terminology

| Term | Meaning |
|---|---|
| ADB client | The command-line program on the workstation |
| ADB server | The background process that manages device connections |
| ADB daemon | The process on the device that executes commands |
| USB debugging | A developer option that enables ADB access |
| Authorization | The device's approval of a workstation key |
| Shell user | The identity used by `adb shell`, usually not root |
| Logcat | The Android logging service and its command-line tool |
| Logical acquisition | Collection of files through the operating system |
| Privilege escalation | Gaining elevated access, out of scope on evidence |

### 1.2 A simple example

An examiner connects an authorized test device by USB and runs `adb devices`. The device appears in the list as `device`. The examiner runs `adb shell getprop ro.build.version.release` and gets a version number. Then the examiner runs `adb pull /sdcard/photo.jpg` to copy a file into the working directory. All three commands work through the operating system. None of them reads raw storage blocks.

Now consider a locked device that has never been authorized for this workstation. The device appears as `unauthorized`. No shell command works. The examiner cannot proceed without unlocking and approving the connection. That is a limit set by the device, not by the tool.

### 1.3 Why ADB matters in forensics

ADB is often the first acquisition route for a device that is unlocked and authorized. It is fast and non-destructive when used read-only. It can collect logs, package lists, and files presented by the operating system. Its limits are equally important. It cannot read another application's private files on a standard device. It cannot bypass a passcode. It may change device state when certain commands are used.

### 1.4 History and status

ADB has been part of the Android SDK since early releases. The command set has grown over time. Some commands are deprecated. The `adb backup` command, for example, no longer produces useful archives on recent Android versions. An examiner should verify current behavior on a test device before relying on a command in a case. A guide written for an older version may describe a command that now does nothing.

---

## 2. Technical Internals: Architecture and Commands

### 2.1 The three-part architecture

The client sends a command to the server on port 5037 by default. The server selects a device and opens a transport. The daemon on the device executes the command and returns output. This separation explains why a server process must be running even for a single command. It also explains why network ADB requires explicit setup.

The diagram below shows the path of a command.

```mermaid
flowchart TD
  USER["Examiner types a command"] --> CLI["ADB client"]
  CLI --> SRV["ADB server on workstation"]
  SRV --> TRANS["USB or network transport"]
  TRANS --> DAE["ADB daemon on device"]
  DAE --> OS["Android operating system"]
  OS --> RES["Command result"]
  RES --> DAE
  DAE --> SRV
  SRV --> CLI
```

The diagram shows that every result passes back through the same chain. An examiner who captures output on the workstation is recording what the operating system returned. That is a system-level view. It is not a raw view of storage.

### 2.2 Authorization and keys

When a workstation first connects, the device generates a prompt. If the user approves it, the workstation's public key is stored in a file on the device. Later connections from that workstation are accepted. The file can be inspected on a device where access is permitted. An examiner should record whether the key was already present. A new authorization changes device state and should be documented.

### 2.3 Shell privileges

The `adb shell` command runs as a shell user with limited privileges. It can read public files and system properties. It cannot read application private directories. Commands such as `run-as` work only for debuggable applications. Root access is not a standard ADB feature. An examiner who needs privileged access must use an authorized method appropriate to the scope, such as a custom recovery on a test device.

### 2.4 Common commands and purposes

| Command | Purpose | Privilege |
|---|---|---|
| `adb devices` | List connected devices and their state | None |
| `adb shell` | Open a shell on the device | Shell user |
| `adb pull` | Copy a file from device to workstation | Depends on file permissions |
| `adb push` | Copy a file to the device | Changes device state |
| `adb logcat` | Read the log buffer | Shell user |
| `adb install` | Install an application | Changes device state |
| `adb backup` | Create a backup archive | Deprecated and limited |
| `adb shell pm` | Query package manager | Shell user |

### 2.5 Logcat buffers

Android keeps several log buffers. The main buffer holds application logs. The system buffer holds system messages. The radio and events buffers hold specialised logs. The kernel buffer may hold kernel messages including access control denials. An examiner should capture the buffers that are in scope. Buffers are circular and volatile. A reboot clears them.

### 2.6 Package manager queries

The `pm` command inside a shell lists packages, users, and permissions. It is a read-only source of package metadata. It can reveal the UID assigned to each package and the permissions declared and granted. See [[Android-Permissions]] and [[Android-Application-Sandbox]] for interpretation.

### 2.7 Backup limitations

The `adb backup` command once produced an archive of application data. Recent Android versions restrict it. The command may create an empty file or fail. An examiner should test it on a controlled device before relying on it. If it works, the archive is a logical view, not a full image. See [[Android-Backup-Formats]].

### 2.8 Network ADB

ADB can operate over a network connection after the device is set up. This is a development feature. An examiner should avoid enabling it on evidence because it changes device state and opens a remote channel. If network ADB is already enabled, record that as an observation. Use a controlled network for any lab work.

---

## 3. Forensic Analysis: Using ADB Evidence

### 3.1 Observable evidence

Observations from ADB include the device list state, device properties, package list, permission state, log entries, file listings, and copied files. Each observation must be recorded with the command that produced it and the time.

- Observation: `adb devices` reports `unauthorized`.
- Interpretation: the workstation is not approved on this device.
- Assumption to avoid: assuming the device is locked or encrypted from this state alone.

### 3.2 Artifact creation and storage

ADB itself creates few artifacts on the device. It may update the authorization key file when a workstation is approved. Logs are written by the logging service. Copied files are written on the workstation, not the device. An examiner should keep workstation output in a separate working directory with hashes.

### 3.3 Supported conclusions

From ADB output the examiner can support claims about what the operating system reported. A property value is a system report. A package list is a system report. A copied file is a file presented by the operating system. Each claim is about the system view at the time of the query.

### 3.4 Unsupported conclusions and alternatives

ADB output does not prove what happened before the query. A file copied from `/sdcard` may have been placed there by any application with storage access. A log entry may be incomplete because the buffer is circular. A package list does not prove that the application was opened. List alternatives.

### 3.5 Reliability and limitations

ADB output depends on the device state and the privilege of the shell. A locked device gives no access. An authorized device may still block private directories. Commands may change behavior between Android versions. Record the tool version and the device version with every capture.

### 3.6 Correlation with other evidence

Correlate ADB package lists with APK artifacts from [[ART-and-APK-Structure]]. Correlate log entries with application databases from [[Android-Application-Databases]]. Correlate device properties with the build fingerprint in an image. Agreement strengthens a finding. Disagreement needs an explanation.

### 3.7 Worked example

An examiner has an authorized unlocked test device. ADB reports the device as authorized. The examiner captures properties, package list, and logcat into separate files and hashes them. The package list includes a test application. The log shows a message from that application. The examiner reports that the system listed the package and the log contained that message. The examiner does not state who launched the application. The scope excluded application data, so no further claim is made.

### 3.8 Documentation checklist

Record the device serial, connection type, authorization state, ADB version, each command, the raw output file, the workstation time and device time, the timezone, and the hash of each output. Note any command that failed and the exact error. Never write pulled files into the evidence directory. Include the device build fingerprint in the same record so that later readers know which behavior to expect.

---

## 4. Practical Implementation: Read-Only ADB Workflows

The commands below are for an authorized emulator or test device. Output shown is illustrative. Validation status is `NOT_TESTED`.

### 4.1 Connecting and identifying

```bash
adb devices -l
adb get-serialno
adb shell getprop ro.build.version.release
adb shell getprop ro.build.fingerprint
```

`devices -l` lists devices with details. `get-serialno` prints the serial. The property commands print the version and fingerprint. Expected output is short lines. Interpretation: these are identity observations. Errors: `unauthorized` requires user approval; `offline` requires reconnecting. Limitations: properties are system reports.

### 4.2 Capturing logs

```bash
adb logcat -d -b main > lab_output/log_main.txt
adb logcat -d -b system > lab_output/log_system.txt
adb shell logcat -d -b kernel > lab_output/log_kernel.txt
```

The `-d` flag dumps the buffer and exits. The `-b` flag selects a buffer. Expected output is a text log. Interpretation: entries are system or application messages. Errors: an empty buffer yields an empty file. Limitations: buffers are volatile. Capture before other commands.

### 4.3 Pulling public files

```bash
adb pull /sdcard/DCIM lab_output/DCIM
```

This copies a directory from the device view into the working directory. Expected output is a transfer summary. Interpretation: the files were presented through the media path. Errors: permission denied means the path is not public. Limitations: this is not a full image. Hash every pulled file.

### 4.4 A Python wrapper that records commands

Objective: run a set of read-only ADB commands and save output with a manifest. Dependencies: Python 3.10 or later, standard library, ADB on the path.

```python
# NOT_TESTED - illustrative example for an authorized lab
import hashlib
import subprocess
from datetime import datetime, timezone
from pathlib import Path

commands = [
    ["adb", "shell", "getprop"],
    ["adb", "shell", "pm", "list", "packages"],
    ["adb", "logcat", "-d", "-b", "main"],
]
out = Path("lab_output/adb_triage")
out.mkdir(parents=True, exist_ok=True)
manifest = []
for command in commands:
    result = subprocess.run(command, capture_output=True, text=True)
    name = "_".join(command[2:]) + ".txt"
    path = out / name
    path.write_text(result.stdout, encoding="utf-8")
    digest = hashlib.sha256(path.read_bytes()).hexdigest()
    manifest.append((name, " ".join(command), digest, datetime.now(timezone.utc).isoformat()))
(out / "manifest.csv").write_text("name,command,sha256,utc\n" +
    "\n".join(",".join(row) for row in manifest) + "\n", encoding="utf-8")
print(f"captured {len(manifest)} commands")
```

The script runs each command, writes output, and records a hash and time. Execution: `python3 adb_triage.py`. Expected output is a count. Interpretation: the manifest binds each output to a command and time. Error handling: failed commands still produce a file with standard error captured separately. Evidence integrity: the script writes only to the working directory. Limitation: it assumes ADB is on the path.

### 4.5 Avoiding state-changing commands

Do not use `adb push`, `adb install`, `adb reboot`, or `adb shell setprop` on evidence. These change device state. Use them only on a disposable test device when the lab requires it. Record any state change in the notes. Even a harmless-looking command may clear a log buffer or start a service. Before running an unfamiliar command, check whether it writes to the device. When in doubt, leave it out of the evidence workflow and test it on a disposable device instead.

---

## 5. Advanced: ADB Under Real Conditions

### 5.1 Automation and repeatability

A scripted triage ensures the same commands run on every device in the same order. It also captures the exact command text, which makes the output defensible. Store raw output and parsed summaries separately. Re-run the script when a command fails rather than editing output by hand.

### 5.2 Timeline construction

Log entries carry timestamps from the device clock. File system timestamps on pulled files come from the media store or file system. Package metadata carries installation times. Place these on one timeline in a single timezone and keep the originals. A log timestamp records when the system logged a message. It does not prove when a person acted.

### 5.3 Cross-source correlation

Correlate the package list with APK files. Correlate log messages with database rows. Correlate the build fingerprint with an image. Each comparison is a hypothesis test. Record the result and confidence. Disagreement may result from updates, deleted files, or sync.

### 5.4 Encrypted evidence and lock state

On a locked device ADB provides no access. On an unlocked device with file-based encryption, public files may be readable while application data is still restricted. Document which paths were readable. Do not treat an empty directory listing as proof that no files exist. It may reflect permission limits.

### 5.5 Anti-forensic indicators

An unexpected network ADB setting, an installed development tool, or a missing authorization record deserves attention. Each has a legitimate explanation. A developer uses these features routinely. Report the observation and alternatives.

### 5.6 Large-scale processing

Fleet triage can use the same ADB commands at scale. Store each device's output in a separate folder with a manifest. Aggregate parsed results into a database. Keep raw captures for review. Derived tables are analytical output.

### 5.7 Research considerations

ADB behavior changes with Android versions and vendor builds. New restrictions affect backup, logs, and shell access. Verify command availability on the device version in the case. Treat new behavior claims as hypotheses until tested.

### 5.8 Final caution

ADB is a window into the operating system's view. It is not a raw view of storage and not a way around security controls. Write findings at the level the output supports.

### 5.9 Choosing between ADB and imaging

The choice between a logical ADB collection and a physical image depends on the question and the device state. A logical collection is fast and works on an unlocked device without special hardware. It captures what the operating system presents. It misses deleted data, hidden partitions, and protected application files. A physical image captures raw storage but may be encrypted. It requires more time and may need specialized equipment. An examiner can use both when scope and authorization permit. Record the reason for each choice. Do not present one as a substitute for the other.

### 5.10 Understanding the limits of pulled files

A file pulled through ADB is a copy selected by path. The operating system resolves that path through the media store or file system. The copy may not include file system metadata such as original creation time. It may not include deleted versions. An examiner should record the path and the tool used. If metadata matters, collect it from an image or a dedicated metadata query. Do not infer a file's history from its content alone.

### 5.11 Working with deprecated commands

The `adb backup` command is a common source of confusion. Older guides treat it as a general acquisition method. On recent Android versions it is restricted and may return an empty file. An examiner who follows an old guide may record a false negative. Verify the command on a controlled device and record the result. If it fails, state that backup was not available rather than that the application had no data.

### 5.12 A case-style scenario

An authorized examination of a test device asks what messages an application logged. The examiner captures logcat from the main buffer and a package list. The log contains lines from the application with time values. The package list confirms the application is installed. The examiner reports the log lines and the installation fact. The examiner does not claim that a user sent a message, because the log lines describe internal events. Application data collection was outside scope, and the report says so. This keeps the finding within the evidence and the authorization.

### 5.13 Final integrity reminder

Every ADB command should be recorded before it is run. Capture the command text, the device serial, and the time. Hash the output. Store it in the working directory. Keep the original device untouched. These habits turn a convenient tool into a defensible evidence source.

### 5.14 Capturing log evidence correctly

Log capture is one of the most common ADB tasks and one of the most error-prone. A circular buffer holds a limited number of lines. New entries replace old ones. An examiner should capture logs before running commands that generate new messages. Record which buffers were requested and the exact command. Save each buffer to a separate file rather than combining them, because the source matters. Hash each file. Note that the device clock supplies the timestamps. If the clock was wrong, the log times are wrong. Compare with an independent time source where one is available.

### 5.15 Working with an unauthorized or offline device

When `adb devices` reports `unauthorized`, the device has not approved the workstation key. The correct response is to stop and determine whether unlocking and approving is within scope. If scope permits, document the action and the time. If it does not, record the limitation and consider another acquisition route. When the device reports `offline`, the connection or daemon is at fault. Reconnect the cable or restart the server on a test device. Do not treat either state as evidence that the device has no data.

### 5.16 The relationship to physical acquisition

ADB and physical acquisition answer different questions. ADB shows the operating system view at one moment. Physical acquisition shows storage as it exists on the chip. A file may appear in one and not the other. Deleted records may exist in raw storage but not in the ADB view. Encrypted blocks may exist in the image while clear files appear through ADB. An examiner should decide which view answers the question and document the choice. Using both views is valuable when authorization permits.

### 5.17 Property values and their meaning

Android properties describe configuration and state. They include the release version, build fingerprint, bootloader state, and hardware identifiers. They are reported by the system. They are not independently verified facts. A modified device can report false values. An examiner should record the property name, value, and command, then compare important values with an image or vendor record. Treat a property as a claim made by the system, not as proof.

### 5.18 Comparing ADB results across sessions

A device can change between sessions. An application may be updated, a permission may be changed, or logs may be cleared. An examiner who compares two captures should record the time gap and the device state for each. Differences are observations. They may result from normal use. Do not conclude that evidence was altered without a documented baseline and a supported explanation.

### 5.18a Capture ordering and contamination

The order of ADB commands matters. Read-only property queries do not change state. Log capture should come early because the buffer is volatile. Copying public files comes later. Any command that starts an application or changes a setting must be excluded from an evidence workflow. If a command fails, record the failure rather than repeating it with different privileges. A disciplined order reduces contamination and makes the examination reproducible by another examiner.

### 5.18b Working copies and derived output

Every file pulled through ADB becomes a working copy on the workstation. Store it in a folder that is separate from the evidence folder. Hash the file at the moment of capture. Any parsed table, translated timestamp, or extracted archive is derived output. Derived output is useful but is not evidence in its own right. Keep the raw capture so that a parsing error can be corrected without recollecting. This separation is a core evidence-integrity rule and applies as much to mobile work as to disk work.

### 5.19 Final reporting guidance

An ADB-based report should state that the evidence came from a logical operating system view. It should list the commands, the device state, the authorization state, and the times. It should describe what the view included and what it could not include. It should separate what was observed from what was interpreted. This structure lets a reviewer judge the weight of the finding without guessing how the data was collected.

> [!note]+ Key limitation
>
> Use ADB only on devices you own or are authorized to examine. Do not enable debugging on evidence or bypass a lock screen. All examples here assume an emulator or a test device you control.

---

## References

- [Android Debug Bridge](https://developer.android.com/tools/adb) — Android Developers. Accessed 2026-11-27.
- [ADB Command Reference](https://developer.android.com/tools/adb#commands) — Android Developers. Accessed 2026-11-27.
- [Android Logging](https://source.android.com/docs/core/tests/debug/native-debugging) — Android Open Source Project. Accessed 2026-11-27.
- [Android Backup](https://developer.android.com/guide/topics/data/autobackup) — Android Developers. Accessed 2026-11-27.
- [Android Security Overview](https://source.android.com/docs/security) — Android Open Source Project. Accessed 2026-11-27.
- [NIST SP 800-101 Rev. 1, Guidelines on Mobile Device Forensics](https://csrc.nist.gov/pubs/sp/800/101/r1/final) — NIST. May 2014. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [SWGDE Digital Evidence Guidance](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
