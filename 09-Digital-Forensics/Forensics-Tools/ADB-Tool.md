---
title: ADB-Tool
aliases:
  - Android Debug Bridge Tool
  - adb Command Reference
tags:
  - digital-forensics
  - mobile-forensics
  - tool
  - android
  - command-line
type: tool
category: mobile-forensics
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# ADB-Tool

> [!info]+ Key idea
>
> Android Debug Bridge is the command-line channel between a computer and an Android device. In forensics it supports documented logical collection from authorised devices, but enabling debugging and copying files can change device state and must be recorded.

## 1. Fundamentals

### Definition and purpose

ADB stands for Android Debug Bridge. It is part of the Android SDK Platform Tools published by Google. It has three parts: a client on the computer, a server that manages connections, and a daemon on the device. Together they allow commands, file transfer, and shell access.

In forensics, ADB is used for limited logical acquisition and for communication with a device under controlled conditions. Common actions include listing connected devices, pulling files, and inspecting installed packages. It is not a full forensic acquisition tool and it does not bypass a lock screen or device encryption. See [[Android-Debug-Bridge]] for the conceptual treatment.

### Why the tool exists

Android devices do not expose a general file share by default. ADB provides a supported developer channel for installing applications, debugging, and transferring files. That same channel is useful to examiners when USB debugging is enabled and the device trusts the computer.

The tool exists for development, not forensics. That origin matters. Commands can change state, and the device logs the connection. An examiner must understand each command before using it and must prefer read-only operations on evidence.

### Terminology defined at first use

- Client: the `adb` program started on the computer.
- Server: the background process that manages device connections.
- Daemon: `adbd`, the process running on the device.
- USB debugging: a developer option that allows ADB access over USB.
- Authorisation: the device prompt that trusts a computer key.
- Pull: copy a file from the device to the computer.
- Push: copy a file from the computer to the device; generally avoid in casework.
- Shell: a command interpreter on the device.
- Working copy: a verified duplicate of evidence. See [[Original-vs-Forensic-Image-vs-Working-Copy]].

### Supported operating systems and evidence formats

The `adb` client runs on Windows, macOS, and Linux. The device must have ADB access enabled and, on modern Android, must authorise the host computer. Platform Tools versions matter because protocol changes can break old device support.

| Operation | Forensic value | Caution |
|---|---|---|
| `adb devices` | Confirm connection and state | `unauthorized` means no access |
| `adb pull` | Copy files from device to working folder | Changes access metadata on the device |
| `adb shell` with read-only commands | Inspect packages and settings | Shell activity is logged on the device |
| `adb backup` | Legacy backup extraction | Deprecated and incomplete on modern Android |
| `adb shell dumpsys` | Read system state | Output is volatile and version-specific |

### A simple example

An examiner has an authorised test device with USB debugging already enabled. They connect it, run `adb devices` to confirm it is listed as `device`, and pull a known application database into a working folder. They hash the pulled file and parse it with [[SQLite-Browser]] and [[ALEAPP]]. They record that USB debugging was enabled before the session and that no push or install commands were used.

## 2. Technical internals

### Architecture and components

ADB has a client-server-device structure. The diagram shows the path of a command.

```mermaid
flowchart TD
  A["Examiner command line"] --> B["adb client"]
  B --> C["adb server on host"]
  C --> D["USB or network transport"]
  D --> E["adbd daemon on device"]
  E --> F["Android service or file system"]
  F --> G["Command output or copied file"]
  G --> H["Working directory on examiner computer"]
```

The client sends a command to the server. The server chooses a transport and talks to the daemon. The daemon executes the request through Android services or the file system. Output returns to the examiner's computer. Each step can leave traces on the device, including connection records and access times.

### Authorisation and privilege model

Modern Android requires the user to authorise a computer key before ADB commands run. Without authorisation, `adb devices` shows `unauthorized`. A locked device may not allow authorisation. This is a security control, not an obstacle to be bypassed.

ADB shell access runs as the shell user, not root. It can read some files and call some services. Access to app data directories is normally denied unless the device is rooted or the app is debuggable. Root access changes the device and should not be used on evidence. See [[Android-Application-Sandbox]].

### Installation and dependencies

Install Android SDK Platform Tools from the official Google page. Extract the package and add its folder to the PATH, or call the binary by full path. A USB driver may be needed on Windows. Verify the download from the official source.

On the device, USB debugging must be enabled in developer options. On modern devices, the correct USB mode must be selected. These actions change device settings and must be recorded. For casework, prefer a device that was already configured, or document the change as part of acquisition.

### Interface

ADB is a command-line tool. There is no forensic graphical interface in the platform tools.

| Command | Purpose | Forensic note |
|---|---|---|
| `adb devices -l` | List connected devices and state | First command in every session |
| `adb pull <remote> <local>` | Copy a file or folder to the computer | Read operation on the device; record paths |
| `adb shell pm list packages` | List installed packages | Volatile view of installed apps |
| `adb shell dumpsys <service>` | Read service state | Output can be large and version-specific |
| `adb backup` | Legacy backup request | Deprecated; do not rely on for modern devices |
| `adb logcat -d` | Dump device logs | Logs rotate; capture early |

### Important options

`adb pull -p` preserves file timestamps and mode where the platform supports it. This is useful for evidence handling. `adb -s <serial>` targets a specific device when several are connected. `adb connect <host>:<port>` uses network transport, which has different security and logging implications and should be avoided unless authorised.

### Evidence integrity behaviour

ADB is not a neutral acquisition channel. Enabling USB debugging changes settings. Authorising a host stores a key on the device. Pulling files can update access metadata. ADB commands are recorded in device logs. Record all of this in the acquisition notes.

A hash of a pulled file confirms the copy's integrity after transfer. It does not prove that the file was complete or unchanged on the device. See [[Mobile-Evidence-Acquisition]].

## 3. Forensic analysis

### Observable evidence

Files pulled through ADB are observations from the device at the time of transfer. Package lists and `dumpsys` output are observations of system state at that moment. They are volatile and may not persist.

Interpretation follows. A package name is an observation. Calling it malicious requires research and corroboration. A pulled database row is an observation from that file. It does not prove that the device was the only source of the data. See [[Android-Application-Databases]].

### Artifact creation and storage location

Device artefacts are created by Android and apps. Common locations include `/data/data/<package>/databases`, `/sdcard/DCIM`, and system settings databases. ADB shell access to `/data/data` is normally restricted without root. Pulled files should be stored in a working folder with a hash manifest.

ADB itself creates host artefacts: the server process, a key pair in the user's `.android` folder, and shell history. These are not evidence from the device but may matter for reproducibility.

### Supported and unsupported conclusions

Supported conclusions include which files were accessible through ADB at the time, what their hashes were, and what system state commands returned. ADB supports targeted logical collection.

Unsupported conclusions include full file-system coverage, deleted file recovery, and access to protected app data. ADB cannot recover data that the operating system does not expose. See [[Mobile-Forensic-Limitations]].

### Reliability and limitations

- Access depends on USB debugging and host authorisation.
- App data is restricted without root or debuggable apps.
- `adb backup` is deprecated and often incomplete.
- Shell commands vary by Android version and vendor.
- Network ADB exposes the device to additional risk.
- Command activity is logged on the device.

### Correlation

Pulled databases are best parsed with [[ALEAPP]], [[SQLite-Browser]], and [[Autopsy-Mobile-Artifacts]]. Compare package lists with application artefacts. Correlate device logs from `logcat` with app activity times. Use [[Plaso]] for a broader timeline where possible.

### Alternative explanations

A file that cannot be pulled may be protected by sandbox rules rather than absent. An empty `adb backup` can result from app opt-out. A strange package name can be a system component. State these alternatives before concluding.

## 4. Practical implementation

### Preparing an authorised workspace

Use a laboratory device. Create a working directory and hash manifest. Validation status: NOT_TESTED; commands are documented ADB syntax but were not executed here.

```bash
mkdir -p /case/evidence/android /case/output/adb
adb devices -l
adb -s <serial> pull -p /sdcard/DCIM /case/evidence/android/DCIM
sha256sum /case/evidence/android/DCIM/* > /case/output/adb/pulled-hashes.txt
```

`adb devices -l` lists devices and their state. `pull -p` copies files while preserving timestamps where supported. `sha256sum` records hashes. Replace `<serial>` with the actual device identifier. Do not use wildcards on paths you have not inspected.

### Inspecting installed packages

```bash
adb -s <serial> shell pm list packages -3
```

`-3` lists third-party packages. Expected output is one package name per line. Exact names depend on the device and are not invented here. Save the output to a file in the case output directory.

### Capturing volatile logs

```bash
adb -s <serial> logcat -d > /case/output/adb/logcat.txt
```

`-d` dumps the current log buffer and exits. Capture this early because logs rotate. Treat the output as volatile state. Record the capture time.

### Illustrative device state

```text
List of devices attached
emulator-5554	device
```

This is illustrative output showing a connected device in `device` state. A real `un authorized` state means access is not granted; do not attempt to bypass it.

### Common errors and troubleshooting

| Symptom | Likely cause | Response |
|---|---|---|
| `unauthorized` in device list | Host key not accepted | Stop; record the state and seek authorisation |
| `device not found` | Driver, cable, or debugging disabled | Check laboratory setup |
| `permission denied` on app data | Sandbox restriction | Do not bypass; use a lawful acquisition method |
| Empty backup file | Deprecated or restricted backup | Use [[ALEAPP]] on a proper extraction |
| Pulled timestamps wrong | `-p` not used or platform limitation | Record the limitation |

### Validation procedure

Record platform tools version, device model, OS version, serial, USB debugging state, host authorisation state, commands used, and hashes of pulled files. Compare pulled files with an independent extraction where available.

## 5. Advanced techniques

### Scripted collection

```bash
#!/usr/bin/env bash
set -euo pipefail
SERIAL=<serial>
OUT=/case/output/adb
adb -s "$SERIAL" shell pm list packages -3 > "$OUT/packages.txt"
adb -s "$SERIAL" logcat -d > "$OUT/logcat.txt"
adb -s "$SERIAL" pull -p /sdcard/DCIM "$OUT/DCIM" > "$OUT/pull.log" 2>&1
sha256sum "$OUT/packages.txt" "$OUT/logcat.txt" > "$OUT/hashes.txt"
```

The script captures package state, logs, and media, then hashes text outputs. It performs no push or install. Validation status: NOT_TESTED.

### Working with an emulator

An Android emulator is ideal for learning ADB. It can be reset to a snapshot, and data is synthetic. Practice `devices`, `pull`, and `shell` there before touching a real device. See [[Android-Emulator-Lab]].

### Cross-tool workflow

Pull targeted files with ADB, then parse them with [[ALEAPP]] and [[SQLite-Browser]]. Add the working folder to [[Autopsy-Mobile-Artifacts]] for a graphical review. Record that the collection was logical and limited.

### Locked devices

ADB cannot access a device that is locked and not authorised. Modern Android uses gatekeeper and secure hardware. Do not attempt to defeat these controls outside a lawful context. See [[Android-Device-Encryption]] and [[Secure-Enclave]].

### Anti-forensic indicators

Unexpected authorisation keys, unusual installed packages, or cleared logs can be relevant. They can also result from normal use. Correlate with app artefacts before concluding. See [[Log-Tampering-Indicators]] and [[Mobile-Forensic-Limitations]].

## Related notes

- [[Android-Debug-Bridge]] —conceptual treatment of ADB.
- [[ALEAPP]] —parse pulled Android artefacts.
- [[SQLite-Browser]] —verify pulled databases.
- [[Autopsy-Mobile-Artifacts]] —graphical review of extractions.
- [[Android-Application-Sandbox]], [[Logical-Acquisition-Mobile]].

### Reading ADB output carefully

ADB output looks authoritative because it comes directly from the device. It is still a view through a specific channel with defined limits. This section describes how to evaluate common ADB results.

The device state line is the first control. A device listed as `offline` or `unauthorized` has not granted access. Commands run in that state either fail or return nothing useful. Do not attempt to bypass authorisation. Record the state and the time observed. If access is later granted, record what changed and who authorised it.

A package list is a view of installed packages available to the shell user at that moment. It can omit system components depending on flags and can include packages that are installed but unused. A package name does not establish that an application was opened. To link a package to activity, examine its databases and logs with [[ALEAPP]] or [[SQLite-Browser]].

| ADB result | Observation | Common overinterpretation |
|---|---|---|
| `device` state | Host is authorised | Device data is fully accessible |
| Package list | Packages visible to shell | All user activity is known |
| `logcat -d` | Current log buffer contents | Complete historical log |
| Pulled file | Copy of an exposed file | The original is unchanged in every respect |
| Backup file | Data the backup service exposed | Full application data |

The log buffer is especially easy to overread. Android rotates logs. A `logcat -d` dump shows what remains at that moment. It is not a complete record of the device. Capture it early, record the capture time, and treat gaps as expected. See [[Log-Rotation]] for the general concept.

File transfer also needs care. `adb pull` reads files exposed to the shell user. Access to app-private directories is normally denied. A failed pull usually reflects sandbox rules rather than a missing file. Root access would change the device and should not be used on evidence. See [[Android-Application-Sandbox]].

Timestamps on pulled files can change through normal access. Using `-p` preserves timestamps where the platform supports it, but it is not a guarantee. Record the platform tools version and the exact command. Compare with the extraction's own metadata where available.

### Safe emulator workflow

An emulator is the best place to learn ADB. Create a snapshot before each exercise. Use generated contacts, messages, and media. Practice the three core commands: list devices, list packages, and pull a file. After each exercise, reset to the snapshot so that the next run starts from a known state.

The workflow teaches an important habit: record the command and its output even when nothing interesting happens. A negative result is only meaningful when the command, device state, and scope are known. A later case with a real device demands the same discipline. See [[Android-Emulator-Lab]].

### Common ADB mistakes in examinations

The first mistake is treating `device` state as full data access. Authorisation only permits the commands that Android exposes to the shell user. The second mistake is using push or install commands during an examination. They change the device. The third mistake is capturing `logcat` late. The buffer rotates and older entries disappear. The fourth mistake is concluding that a file does not exist because `pull` failed. Sandbox rules are the usual cause.

| Command habit | Risk | Better habit |
|---|---|---|
| Ignore device state | Commands fail silently | Run `adb devices -l` first |
| Use push or install | Device changes | Read-only commands only |
| Capture logs late | Missing entries | Capture early with `-d` |
| Treat permission denied as absence | Wrong conclusion | Record sandbox limit |
| Use network ADB casually | Extra exposure | Prefer authorised USB |

A fifth mistake is recording only the command and not the platform tools version. Protocol behaviour changes between versions. Record the version with the case notes.

A session checklist:

1. Confirm authority and record device identifiers.
2. Record platform tools version and host OS.
3. Run `adb devices -l` and record the state.
4. Capture volatile logs early.
5. Pull only identified files into a working folder.
6. Hash pulled files.
7. Record every failed command and its message.
8. Confirm that no push or install command was used.

Consider a device where the shell user cannot read an application database. The examiner reports that the database was not accessible through ADB. They do not report that the application had no data. If the case requires that data, a different authorised acquisition method is needed. See [[Android-Application-Sandbox]] and [[File-System-Acquisition-Mobile]].

### Final assessment rule

ADB is a channel, not an acquisition method with guaranteed coverage. A finding based on ADB output should always name the device state, the platform tools version, the exact commands, and what could not be accessed. A pulled file supports a statement about the copy. A failed pull supports a statement about access limits, not about absence. If the case needs protected application data, ADB alone is not the answer. Record the limit and select an authorised acquisition method that fits the question. See [[Logical-Acquisition-Mobile]] and [[Android-Application-Sandbox]].

## References

- [Android Debug Bridge Documentation](https://developer.android.com/tools/adb) — Google. Accessed 2026-11-27.
- [Android SDK Platform Tools Release Notes](https://developer.android.com/tools/releases/platform-tools) — Google. Accessed 2026-11-27.
- [Android Backup and Restore Overview](https://developer.android.com/guide/topics/data/backup) — Google. Accessed 2026-11-27.
- [NIST SP 800-101 Rev. 1, Guidelines on Mobile Device Forensics](https://csrc.nist.gov/pubs/sp/800/101/r1/final) — NIST. May 2014; modern-device limits apply. Accessed 2026-11-27.
- [Android Security Overview](https://source.android.com/docs/security/overview/overview) — Google. Accessed 2026-11-27.
- [ALEAPP GitHub Repository](https://github.com/abrignoni/ALEAPP) — Alexis Brignoni and contributors. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
