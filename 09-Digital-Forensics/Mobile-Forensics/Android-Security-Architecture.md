---
title: Android Security Architecture
aliases:
  - Android Security Model
  - Android Platform Security Overview
tags:
  - digital-forensics
  - mobile-forensics
  - android
  - security-architecture
type: architecture
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Android and iOS Depth
difficulty: intermediate
---

# Android Security Architecture

> [!info]+ Key idea
>
> Android security is a stack of defenses that starts in the Linux kernel and ends in application permissions. Each layer limits what the layer above it can do. For an examiner, this stack explains why some data is visible after acquisition and why other data stays protected by the lock state.

> [!warning]+ Evidence integrity rule
>
> Preserve the original device or image. Analyze a verified working copy. Record the device identifier, acquisition method, tool name and version, timezones, and every transfer. A matching hash supports integrity. It does not prove authenticity or correct collection.

---

## 1. Fundamentals: What Android Security Architecture Means

Android is a mobile operating system built on the Linux kernel. The Android Open Source Project (AOSP, the publicly available source code of Android) defines its security model. The model has one central goal. It separates applications from each other and from the operating system. This separation is called defense in depth (multiple independent layers of protection).

Defense in depth means that if one layer fails, another layer still limits harm. Android applies this idea at every level. The bootloader checks the operating system before it starts. The kernel isolates processes. A mandatory access control system limits what each process can touch. Each application runs as a distinct Linux user. Permissions gate access to sensitive data and hardware. Cryptography protects data at rest.

An examiner needs this model because acquisition methods map to these layers. A logical acquisition through the Android Debug Bridge (ADB, a command-line tool that talks to a device) sees what the shell account can see. A physical image may contain encrypted bytes that cannot be read without the key. The lock state and the device's encryption scheme decide which artifacts are recoverable. Understanding the architecture lets the examiner predict these limits before they spend time on a dead end.

### 1.1 Core terminology

| Term | Meaning |
|---|---|
| AOSP | Android Open Source Project, the public source of Android |
| Linux kernel | The core of the operating system that manages processes, memory, and hardware |
| Userspace | The area where applications run, outside the kernel |
| Process isolation | The rule that one process cannot read another process's memory |
| UID | User Identifier, a number the kernel uses to identify a user or application |
| MAC | Mandatory Access Control, a policy that even root must follow |
| SELinux | Security-Enhanced Linux, the MAC system used by Android |
| Permission | A rule that grants an application access to a protected resource |
| Verified boot | A check that the operating system has not been tampered with |
| TEE | Trusted Execution Environment, an isolated secure area of the processor |
| Keystore | A system service that stores cryptographic keys |

### 1.2 A simple example

Consider a photo application and a notes application installed on one phone. Both run at the same time. The photo application cannot read the notes application's private files. The kernel enforces this because the two applications run under different UIDs. SELinux adds a second rule. Even if the photo application found a way to become root, the SELinux policy would still block access to the notes application's data domain. This double barrier is the practical meaning of defense in depth.

Now consider the same phone after a factory reset. The data partition is wiped and encrypted with a new key. The bootloader has not changed and still enforces verified boot. An examiner who images the storage sees encrypted blocks. Without the passcode and the hardware-backed key, the blocks stay unreadable. The security architecture, not the imaging tool, sets the limit.

### 1.3 Why the architecture exists

Early mobile systems let applications read almost everything. Android was designed in the late 2000s to avoid that problem. It reused the Linux security model, which was already well studied. It added a permission model that asks the user before granting dangerous access. Over time it added full disk encryption, then file-based encryption, then stronger verified boot. Each change responded to a real weakness. The history matters because devices in a case can span many Android versions, and each version changes what an examiner can recover.

### 1.4 History and evolution of the security model

Android releases have added security controls in stages. The table below is a simplified guide. Exact behavior depends on the device vendor and the build. Always verify against the device in the case rather than relying on the table alone.

| Period | Security change | Forensic consequence |
|---|---|---|
| Early releases | Basic Linux UID separation and install-time permissions | Application data separated by UID; permissions fixed at install |
| Middle 2010s | SELinux enforcing mode and full disk encryption introduced | Access control stronger; raw data encrypted at rest |
| Later 2010s | Runtime permissions and file-based encryption | User approval recorded; per-file keys and direct boot appear |
| Recent releases | Scoped storage, stronger verified boot, private compute | Media access changes; more artifacts hidden from ordinary shell |

Runtime permissions changed the record that an examiner can find. Before runtime permissions, granting a permission was an install decision. After runtime permissions, the system keeps a record of when a permission was granted and by which package. File-based encryption changed acquisition because keys are tied to the lock state and to individual files. Scoped storage changed where application files appear. A note that lists only "Android" without a version is therefore incomplete.

### 1.5 Terminology that is easy to confuse

Three pairs of terms cause frequent mistakes. First, authentication and authorization are different. Authentication proves who or what something is. Authorization decides what it may do. A device passcode authenticates the user. A permission authorizes an application. Second, encryption and access control are different. Encryption hides bytes from someone who reads storage directly. Access control blocks a process at runtime. Third, a sandbox and a permission are different. A sandbox limits where a process can reach. A permission grants a specific resource. An examiner who mixes these terms will write a confusing report.

---

## 2. Technical Internals: The Layers of the Stack

Android security is easiest to understand as a stack. The diagram below shows the main layers and the direction of trust. Each layer depends on the one below it.

```mermaid
flowchart TD
  HW["Hardware root of trust"] --> BOOT["Bootloader and verified boot"]
  BOOT --> KERNEL["Linux kernel"]
  KERNEL --> HAL["Hardware Abstraction Layer"]
  HAL --> NATIVE["Native daemons and libraries"]
  NATIVE --> RUNTIME["Android Runtime ART"]
  RUNTIME --> FRAMEWORK["Java and Kotlin framework APIs"]
  FRAMEWORK --> APPS["User applications"]
  SEL["SELinux policy"] --> KERNEL
  UID["UID isolation"] --> KERNEL
  PERM["Permission model"] --> FRAMEWORK
  KEY["Keystore and TEE"] --> NATIVE
```

In this diagram the arrow means "builds on." The hardware root of trust is a key burned into the chip. The bootloader uses it to verify the next stage. The kernel enforces process isolation and UID separation. SELinux policy is loaded into the kernel and applies to every process. The permission model lives higher, in the framework that applications call. The Keystore and the Trusted Execution Environment sit near the native layer because they provide cryptographic services to the rest of the stack.

### 2.1 Boot chain and verified boot

When an Android device powers on, the bootloader runs first. Verified boot checks each stage before handing control to the next one. The check uses a cryptographic signature. If a stage has been modified, the device either refuses to boot or shows a warning, depending on its state. A locked bootloader enforces the check strictly. An unlocked bootloader allows a modified operating system and usually wipes user data for safety.

For forensics, the boot state matters. A locked bootloader with verified boot supports a claim that the operating system was the vendor's version. An unlocked device may run custom software that changes artifact behavior. Record the bootloader state and the Android version as part of the evidence record. Do not assume the operating system is genuine from its appearance alone.

### 2.2 Kernel, UID isolation, and process separation

The Linux kernel assigns each installed application a unique UID when it is installed. The UID is a number, usually in the range starting near 10000. Files created by an application carry its UID as owner. The kernel blocks another UID from reading those files. This is the application sandbox at its most basic level. A deeper treatment appears in [[Android-Application-Sandbox]].

Processes also get separate address spaces (private regions of memory). One process cannot read another's memory through normal methods. The Zygote process starts new application processes by forking (copying) itself, which keeps startup fast while preserving separation. The result is that data in one application's memory is not directly visible to another.

### 2.3 SELinux mandatory access control

Discretionary access control (DAC) is the owner-based model Linux uses by default. Root can override DAC. Android adds SELinux, a mandatory access control system that root cannot override. SELinux assigns every process and every file a security context. A policy says which process contexts may access which file contexts. Android has used SELinux in enforcing mode since the middle of the 2010s. Details are covered in [[Android-SELinux]].

### 2.4 The permission model

Applications declare permissions in their manifest (a file that describes the application to the system). Android groups permissions by protection level. Normal permissions are granted automatically. Dangerous permissions need user approval at runtime on modern versions. Signature permissions are granted only to applications signed with the same key as the system. The permission model is explained in [[Android-Permissions]].

### 2.5 Runtime and application framework

Applications run on the Android Runtime (ART, the engine that executes application code). ART replaced the earlier Dalvik virtual machine. It uses DEX bytecode (a compact format for compiled application code). The application framework exposes high-level services such as location, camera, and contacts. Each service checks the caller's permission before returning data. This is where the permission model meets the application.

### 2.6 Cryptography at rest

Modern Android uses file-based encryption (FBE, encryption applied to individual files with separate keys). Earlier versions used full disk encryption (FDE, one key for the whole data partition). Keys are protected by the device passcode and hardware. The two schemes are covered in [[Android-Device-Encryption]]. An examiner must know which scheme a device uses because it decides whether a logical acquisition can read file content.

### 2.7 Multi-user and work profiles

Android supports multiple users on one device. Each user gets a separate UID range and a separate data tree. A work profile is a managed secondary profile that keeps corporate applications apart from personal ones. The device owner or a Mobile Device Management (MDM, software that administers devices) service controls the work profile. For an examiner this means one device can hold several distinct data sets. A logical acquisition of the primary user may miss the work profile entirely. Record the list of users before acquisition and decide the scope with the authorizing authority.

### 2.8 Boot states and what they mean

Verified boot reports a state that describes the trust level of the loaded system. The common states are described below.

| State | Meaning | Interpretation limit |
|---|---|---|
| Green | Bootloader locked and verified boot passed | Supports a claim that the vendor operating system loaded |
| Yellow | Bootloader locked with a warning shown | A custom key or unverified image may be present |
| Orange | Bootloader unlocked | Any operating system can load; integrity is not assured |

The state is an observation. It does not prove that no malware exists. A device with a green state can still contain a malicious application. A device with an orange state may simply belong to a developer. Keep the interpretation narrow.

### 2.9 Keystore and Keymaster

The Android Keystore is a system service that lets applications store cryptographic keys. Keys can be generated inside hardware when the device supports it. The Keymaster is the hardware abstraction layer component that talks to the secure hardware. A key generated in hardware cannot be exported as raw bytes. This design protects credentials but also limits acquisition. An examiner may recover ciphertext without the key. Refer to [[Android-Keystore]] and [[Secure-Enclave]] for the key storage details on the two platforms.

---

## 3. Forensic Analysis: What the Architecture Reveals and Hides

### 3.1 Observable evidence

An examiner can observe several architecture facts directly. On a device unlocked for debugging, `adb shell getprop` reports the Android version, build fingerprint, and bootloader state. The command `adb shell getenforce` reports whether SELinux is enforcing. `adb shell id` reports the current UID and groups. These are observations, not interpretations.

- Observation: `getenforce` returns `Enforcing`.
- Interpretation: SELinux policy is active and applies to all processes.
- Assumption to avoid: assuming the policy is the vendor's default without checking the build fingerprint.

### 3.2 Artifact creation and storage location

The architecture decides where artifacts live. Application private data is stored under `/data/data/<package_name>/`. Shared media lives in `/sdcard` paths. System configuration lives in `/system` and `/vendor`, which are read-only on modern devices. Logs are held in a circular buffer in kernel memory and are volatile. Each location has different acquisition rules. [[Android-Data-Partitions]] explains the partitions in detail.

### 3.3 Supported conclusions

From architecture facts an examiner can support narrow conclusions. A locked bootloader with a matching build fingerprint supports a claim that the operating system matches the vendor release. An enforcing SELinux state supports a claim that the standard access controls were active. Encrypted userdata supports a claim that raw blocks are not directly interpretable. Each conclusion must be stated with the version and the observation that supports it.

### 3.4 Unsupported conclusions and alternatives

The architecture alone cannot prove who used the device or when a file was created. A file under an application's data directory does not prove that the user opened that application. It may have been created by a background service. A matching hash of a system partition does not prove the device was never modified, only that the partition matches a reference at the time of acquisition. State these limits explicitly.

Alternative explanations matter. A dangerous permission that is granted may have been approved by the user, set by a device administrator, or granted by a development tool. An unlocked bootloader may be the owner's choice for legitimate development. Record all plausible explanations and rank them by the evidence that supports each.

### 3.5 Reliability and correlation

Architecture facts are reliable when collected with a documented tool and version. They become stronger when correlated with other sources. A reported Android version should match the build fingerprint and the installed package metadata. A reported encryption state should match the presence of encryption metadata in the partition. Cross-source agreement raises confidence. Disagreement demands an explanation before any conclusion is written.

### 3.6 Mapping layers to artifacts

An examiner can use the stack as a checklist. The table below maps a layer to the artifacts it typically exposes and the acquisition method that reaches them.

| Layer | Typical artifacts | Acquisition route | Main limitation |
|---|---|---|---|
| Boot and system | Build fingerprint, installed system applications | Logical shell or image | Read-only on modern devices |
| Kernel | Logs, process list, mount points | Live shell | Volatile after power off |
| SELinux | Policy state, contexts | Live shell | Policy differs by build |
| Application UID | Private databases, preferences | Root or backup only | Blocked without privilege |
| Permission model | Grant records, permission state | Package metadata | User may change later |
| Encryption | Encrypted blocks, key metadata | Physical image | Key may be unavailable |

The table is a planning aid, not a guarantee. A device with an unlocked bootloader and a custom recovery may expose more layers. A device with hardware-backed keys may expose fewer. Test the assumptions in the lab before relying on them in a case.

### 3.7 A short worked observation

An examiner connects an authorized test device and records these observations. The build fingerprint matches a published vendor image. The verified boot state is green. SELinux is enforcing. The shell UID is a shell account, not root. The device reports file-based encryption. From these facts the examiner supports one conclusion: the standard vendor security stack was active at the time of acquisition. The examiner does not conclude that no user data was modified. That would require artifact-level analysis. The examiner also does not conclude that the passcode is unknown. That is outside the observation.

### 3.8 Documentation checklist

For each device, record the serial number, the Android release, the full build fingerprint, the bootloader state, the SELinux state, the list of users, the encryption scheme, the ADB authorization state, and the tool versions used. Note the timezone set on the device and the timezone of the workstation. Record whether the clock was synchronized. This checklist turns a scattered set of commands into a defensible record.

---

## 4. Practical Implementation: Observing the Architecture

The commands below are for an authorized emulator or test device only. Do not run them on a device you do not own or administer. The output shown is illustrative. Validation status is `NOT_TESTED` because the commands were not executed by the author.

### 4.1 Reading build properties with ADB

Purpose: collect the device identity and version before any acquisition. Installation: install Android Platform Tools from the official developer site and add it to your path. Syntax and privileges: no root is needed for read-only properties.

```bash
adb devices
adb shell getprop ro.build.version.release
adb shell getprop ro.build.fingerprint
adb shell getprop ro.boot.verifiedbootstate
adb shell getenforce
```

The first line lists connected authorized devices. The second prints the Android release version. The third prints the full build fingerprint. The fourth reports the verified boot state, often `green` for a locked verified boot. The fifth reports the SELinux state. Expected output is short single-line values. Interpretation: treat each value as an observation to record, not a conclusion. Common errors include `device offline` (reconnect USB and reauthorize) and `command not found` (ADB not on the path). Limitations: a compromised device can report false properties, so correlate with the image.

### 4.2 Listing users and permissions

```bash
adb shell id
adb shell pm list users
adb shell pm list permissions -d -g
```

`id` shows the current UID and group memberships. `pm list users` shows multi-user profiles, which matter because each profile has a separate data area. `pm list permissions -d -g` lists dangerous permissions grouped by permission group. On a non-root shell these commands return summary data. They reveal the security model in action without touching application private files.

### 4.3 A small Python parser for property dumps

Objective: turn a property dump into a structured record. Dependencies: Python 3.10 or later, standard library only. The code reads a text file produced by `adb shell getprop` and writes a JSON file in a separate output directory.

```python
# NOT_TESTED - illustrative example for an authorized lab
import json
import sys
from pathlib import Path

source = Path(sys.argv[1])
destination = Path(sys.argv[2])
properties = {}
for line in source.read_text(encoding="utf-8").splitlines():
    if "[" not in line or "]" not in line:
        continue
    key = line[line.index("[") + 1:line.index("]")]
    rest = line[line.index("]") + 1:]
    if "[" in rest and "]" in rest:
        value = rest[rest.index("[") + 1:rest.index("]")]
        properties[key] = value
destination.parent.mkdir(parents=True, exist_ok=True)
destination.write_text(json.dumps(properties, indent=2), encoding="utf-8")
print(f"parsed {len(properties)} properties")
```

Key functions: `read_text` loads the dump, the slice operations extract the brackets used by `getprop`, and `json.dumps` writes a stable record. Execution: `python3 parse_props.py props.txt lab_output/props.json`. Expected output is a count line. Interpretation: the JSON becomes a reviewable observation artifact. Error handling: the script skips malformed lines and fails clearly if arguments are missing. Evidence-integrity implication: the source file must be a working copy, and the script must never write into the evidence directory. Limitation: the parser assumes the `getprop` bracket format and will not parse other formats.

### 4.4 Collecting a triage bundle

A triage bundle is one folder that holds all read-only observations for a device. A Bash script can create it. The script below makes a directory per device serial, captures several commands, and writes a manifest of the captured files. It writes only inside the output directory.

```bash
# NOT_TESTED - illustrative example for an authorized lab
SERIAL=$(adb get-serialno)
OUT="lab_output/$SERIAL"
mkdir -p "$OUT"
adb shell getprop > "$OUT/props.txt"
adb shell getenforce > "$OUT/selinux.txt"
adb shell id > "$OUT/identity.txt"
adb shell pm list users > "$OUT/users.txt"
sha256sum "$OUT"/* > "$OUT/manifest.sha256"
```

Purpose: preserve a repeatable set of observations. Syntax: each `adb shell` line writes one artifact. `sha256sum` produces a hash manifest. Expected output: no terminal output except errors; files appear in the output directory. Interpretation: the manifest binds each observation file to a digest. Errors: `adb get-serialno` fails if no device is connected. Limitations: this captures properties only, not application data. Defensive relevance: the same script helps an administrator audit fleet state.

### 4.5 Handling conflicting observations

Sometimes two commands disagree. A build property may report one Android version while a package reports a different API level. Do not hide the conflict. Record both values, the commands, and the time. Form two hypotheses and test each with an independent source such as the installed package metadata or a factory image. If the conflict remains, state the uncertainty in the report. A clean-looking conclusion built on conflicting inputs is worse than an honest unresolved item.

---

## 5. Advanced: Automation, Correlation, and Emerging Limits

### 5.1 Automating architecture triage

An examiner with many devices can automate the read-only checks. A script can run `adb` commands, capture each output, hash the captured text, and write a manifest. This turns a manual checklist into a repeatable process. The script must record the tool version and the device serial with every result. Automation does not remove the need to read the output. It only makes collection consistent.

### 5.2 Cross-source correlation

Architecture facts become powerful when combined with other evidence. A build fingerprint can be compared with a published factory image to see whether the operating system matches. A bootloader state can be compared with a warranty or repair record. An encryption state can be compared with the presence of a lock screen in a screenshot. Each comparison is a test of a hypothesis. Record the result and the confidence.

### 5.3 Encrypted and cloud evidence

Modern devices split evidence between the handset and cloud services. A device may show no local artifact for a message that exists in a cloud backup. Architecture limits on the device do not apply to provider records obtained through legal process. Keep the two channels separate in the report. Do not present a cloud record as if it came from the handset.

### 5.4 Anti-forensic indicators

An examiner should watch for signs that the security layers were changed. An unlocked bootloader, a custom recovery, an installed root manager, or a debug build are all observable indicators. Each has a legitimate explanation and a suspicious one. Report the observation and list both. Never treat an indicator alone as proof of wrongdoing.

### 5.5 Large-scale processing and research

Fleets of devices can be triaged with the same property checks. The results feed a database that supports queries such as "which devices run an unsupported version." Research continues on how new hardware protections change acquisition. Keep current by reading vendor security documentation and peer-reviewed work. Treat vendor marketing claims as hypotheses until verified.

### 5.6 Building a timeline from architecture facts

Architecture facts usually anchor the ends of a timeline rather than fill the middle. The build fingerprint dates the operating system. Package metadata dates application installation. Permission grant records may carry a timestamp. Combine these with file timestamps from the data partition. Always convert to a single timezone and record the original values. Never claim that a timestamp proves when a person acted. It records when a system event occurred.

### 5.7 Emerging hardware protections

Newer devices add isolated execution environments for sensitive code and restrict direct memory access from peripherals. These protections reduce what a physical acquisition can see. They also create new artifacts, such as records of secure operations, that may be visible through logs. An examiner should expect the balance to keep shifting toward cloud and service-provider evidence. The practical response is to document device limits early and to preserve provider records through lawful channels when they are in scope.

> [!note]+ Key limitation
>
> The architecture explains limits. It does not bypass them. Never attempt to defeat a lock screen, extract another person's keys, or access private data without explicit authorization. All examples here use an emulator or a test device you control.

---

## References

- [Android Security Overview](https://source.android.com/docs/security) — Android Open Source Project. Accessed 2026-11-27.
- [Android Application Sandbox](https://source.android.com/docs/security/app-sandbox) — Android Open Source Project. Accessed 2026-11-27.
- [Android Verified Boot](https://source.android.com/docs/security/verifiedboot) — Android Open Source Project. Accessed 2026-11-27.
- [Android SELinux](https://source.android.com/docs/security/selinux) — Android Open Source Project. Accessed 2026-11-27.
- [Android Debug Bridge](https://developer.android.com/tools/adb) — Android Developers. Accessed 2026-11-27.
- [File-Based Encryption](https://source.android.com/docs/security/encryption/file-based) — Android Open Source Project. Accessed 2026-11-27.
- [NIST SP 800-101 Rev. 1, Guidelines on Mobile Device Forensics](https://csrc.nist.gov/pubs/sp/800/101/r1/final) — NIST. May 2014. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
