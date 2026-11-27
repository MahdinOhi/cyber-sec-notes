---
title: Android Permissions
aliases:
  - Android Permission Model
  - Android Runtime Permissions
tags:
  - digital-forensics
  - mobile-forensics
  - android
  - permissions
type: architecture
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Android and iOS Depth
difficulty: intermediate
---

# Android Permissions

> [!info]+ Key idea
>
> Android permissions are rules that gate an application's access to protected data and hardware. Dangerous permissions need user approval at runtime on modern versions. For an examiner, permission state records both what an application was allowed to do and when the system granted that allowance.

> [!warning]+ Evidence integrity rule
>
> Preserve the original device or image. Analyze a verified working copy. Record the device identifier, acquisition method, tool name and version, timezones, and every transfer. A matching hash supports integrity. It does not prove authenticity or correct collection.

---

## 1. Fundamentals: What Permissions Are

An Android permission is a rule that controls access to a protected resource. The resource may be data, such as contacts or messages. It may be hardware, such as the camera or microphone. It may be a system capability, such as starting a service at boot. An application must declare the permissions it needs in its manifest. The system then decides whether to grant them.

Android uses permissions because the application sandbox alone is too coarse. The sandbox keeps applications apart, but it does not decide whether a single application may read the user's location. Permissions fill that gap. They give the user and the system a way to allow or deny specific sensitive actions.

For an examiner, permissions are valuable for two reasons. First, they show capability. An application that holds the SMS permission could read messages. Second, they show a recorded decision. On modern Android the system keeps a grant history with timestamps. That history can help place an application in a timeline. Neither fact proves that a person used the capability.

### 1.1 Core terminology

| Term | Meaning |
|---|---|
| Manifest | The file where an application declares its permissions and components |
| Protection level | The category that decides how a permission is granted |
| Normal permission | A low-risk permission granted automatically |
| Dangerous permission | A high-risk permission that needs user approval |
| Signature permission | A permission granted only to applications with a matching certificate |
| Permission group | A set of related permissions shown together to the user |
| Runtime permission | A permission granted while the application runs, not at install |
| Grant state | The current allow or deny decision for a permission |
| Install-time permission | A permission granted when the application is installed |
| App ops | A separate control layer that can block an already granted permission |

### 1.2 A simple example

A flashlight application declares the camera permission because the flashlight uses the camera hardware. On an older Android version, the user grants that permission at install time. The user cannot grant only part of it. On a modern version, the application asks when the user first opens the flashlight feature. The user can deny it and still use the rest of the application. The system records the grant decision. An examiner who later reads the permission state sees that camera was granted, but not necessarily that a photo was taken.

A second example involves SMS. A messaging application needs the SMS permission to read and send messages. That permission is dangerous. If an examiner finds it granted, the application had capability. To show actual use, the examiner needs application data such as a database or a system log. Capability and use are different claims.

### 1.3 Why permission design changed

Early Android granted all permissions at install time. Users accepted a long list without understanding it. Critics called this an all-or-nothing model. Android 6.0 introduced runtime permissions for dangerous permissions. Users could grant them one at a time while the application ran. Later versions added one-time grants, auto-revocation for unused applications, and approximate location. Each change gave the user more control and created new records for the examiner.

### 1.4 Permission state as evidence

Permission state is a system-level observation. It is stored outside the application's private directory. That makes it reachable through package manager queries on a non-root device. It also means it can change after acquisition if the device is live. Capture it early and record the capture time. A permission state is a snapshot, not a permanent fact.

### 1.5 Evolution of permission controls

Permission behavior has changed several times. The table below is a guide, not a substitute for checking the device version.

| Period | Change | Effect on evidence |
|---|---|---|
| Install-time model | All declared permissions granted at install | No per-permission decision record |
| Runtime model | Dangerous permissions granted during use | Grant state and grant time recorded |
| Grouped prompts | Related permissions presented together | One approval may cover several permissions |
| One-time and auto-revoke | Grants expire or end with the session | Current state may differ from past state |
| Privacy dashboard | Users can review and change grants | State can be changed shortly before acquisition |

The trend is toward more user control and more system records. More records help the examiner, but they also mean more states to interpret. A current denial may follow a recent user change rather than an original refusal. Always pair the observation with the capture time.

### 1.6 The difference between declared, requested, and granted

Three words are often confused. Declared means the application lists a permission in its manifest. Requested means the application asked the framework for it at runtime. Granted means the system allows it now. An application may declare a permission it never requests. It may request a permission the user denies. It may hold a grant it no longer uses. An examiner who writes "the application had access" from a declaration alone has overstated the evidence. State which of the three the observation supports.

---

## 2. Technical Internals: How Permissions Work

### 2.1 Declaration in the manifest

An application declares each permission with a `uses-permission` element in `AndroidManifest.xml`. The manifest is compiled into binary XML inside the APK (Android package file, a ZIP archive that holds an application). Custom permissions can also be defined by an application. The system reads the manifest during installation. A permission that is declared but not granted has no effect.

### 2.2 Protection levels and grant rules

The protection level decides how a permission is granted.

| Protection level | Grant rule | Example meaning |
|---|---|---|
| Normal | Granted automatically at install | Low risk to the user |
| Dangerous | Requires runtime user approval | Access to private data or costly hardware |
| Signature | Granted only to apps signed with the same certificate | System-level access |
| SignatureOrSystem | Granted to system apps or matching signatures | Legacy compatibility |

A permission group collects related dangerous permissions. When the user grants one permission in a group, the system may grant the others in that group. This behavior varies by Android version. An examiner must not assume that a grant shown for one permission means every permission in the group was granted. Read the individual states.

### 2.3 The runtime grant flow

The diagram below shows the sequence when an application requests a dangerous permission.

```mermaid
sequenceDiagram
  participant APP as Application
  participant FM as Framework permission service
  participant USR as User
  participant PM as Package manager
  APP->>FM: Check permission state
  FM-->>APP: Not granted
  APP->>FM: Request permission
  FM->>USR: Show permission dialog
  USR-->>FM: Allow or deny
  FM->>PM: Record grant decision
  FM-->>APP: Grant result
  APP->>FM: Access protected resource
```

The diagram shows that the framework, not the application, records the decision. The package manager stores the grant state. An examiner reading that store sees a system record. It is not a claim made by the application. That distinction strengthens the evidence.

### 2.4 Where grant state is stored

The system records runtime permissions in package metadata. On many builds the data lives in `/data/system/` files and in a permissions controller file. The exact path and format vary by version. An examiner should query the package manager rather than assume a path. Commands such as `pm dump <package>` can reveal granted permissions on a device where the shell has access. On a standard device, much of this data is owner-protected.

### 2.5 App ops as a second control

App ops is a separate control layer that can block an operation even when a permission is granted. A user or administrator can set an app op to deny access. For example, an application may hold the location permission while its app op denies location access. An examiner who reads only permission state will miss the block. Where available, app op state should be captured alongside permission state.

### 2.6 Auto-revocation and one-time grants

Newer Android versions can revoke permissions from applications that are unused for a period. They also support a one-time grant that ends when the application stops. These behaviors change what a current permission state means. A permission that is denied today may have been granted during the event under investigation. Absence of a grant is not proof that the capability was never available. Look for historical records or application-level logs.

### 2.7 Device administrator and profile owners

A Device Administrator or Device Owner can grant permissions silently on managed devices. Mobile Device Management software can set policies that bypass the normal user prompt. This is a legitimate administration path. An examiner should consider it when a permission appears granted with no user interaction. [[Mobile-Device-Management]] covers the management side.

### 2.8 Relationship to the sandbox

Permissions do not override the sandbox. An application with the storage permission still cannot read another application's private directory. Permissions open system-managed resources. The sandbox still controls direct file access. See [[Android-Application-Sandbox]] for the boundary rules. Keeping these two controls separate prevents a common reporting error.

### 2.9 The enforcement path in detail

When an application calls a protected API, the framework asks the permission service whether the caller holds the permission. The service checks the grant state for the caller's UID. If the grant exists, the call proceeds to the resource. If not, the framework raises a security error. Some resources check again at a lower layer, near the hardware abstraction. This double check reduces the chance that a bug in one layer exposes data.

For the examiner, the enforcement path explains why an artifact may be absent even with a grant. A resource may be unavailable because hardware is off, because a policy blocks it, or because the application never made the call. Permission state is one link in a chain, not the whole chain.

### 2.10 Custom permissions and signature checks

An application can define a custom permission with a protection level of signature. Only applications signed with the same certificate can hold it. This mechanism protects inter-application interfaces. An examiner who sees a custom permission should identify the defining package and its certificate. A shared certificate suggests a common publisher. It does not prove common ownership without additional business records.

### 2.11 app ops in practice

App ops tracks individual operations such as reading SMS or accessing location. A state can be set to allow, deny, or default. When set to deny, the operation is blocked even with a granted permission. The state can be changed by the user through settings or by a device policy. Capture app op state where the device exposes it. If it is unavailable, record that limitation rather than assuming the permission grant was effective.

---

## 3. Forensic Analysis: Interpreting Permission Evidence

### 3.1 Observable evidence

Permission observations come from the package manager and from system settings. The output lists package names and permission names with grant states. Some builds show a timestamp or a flags field. Each field is an observation.

- Observation: package `com.example.map` has `android.permission.ACCESS_FINE_LOCATION` granted.
- Interpretation: the application had capability to request precise location at the time of the query.
- Assumption to avoid: assuming the application recorded or transmitted a location.

### 3.2 Artifact creation and storage

Grant decisions are created when the user approves a prompt or when a policy grants a permission. The record lives in system metadata, not in the application's private files. This makes it more stable than application caches but still changeable by the system. Runtime changes such as auto-revocation create new states. An examiner should capture permission data before any live interaction with the device.

### 3.3 Supported conclusions

Permission state supports capability conclusions. It can also support a timeline conclusion when timestamps exist. A grant timestamp shows when the system recorded approval. It does not show when the user first considered the prompt. State the narrow claim. A strong report might say: "The system record shows the fine location permission was granted to this package on this date in this timezone." It would not say: "The user shared their location on this date."

### 3.4 Unsupported conclusions and alternatives

Permission state cannot prove use. Many application features go unused. It cannot prove intent. A user may grant a permission to make an application work. It cannot prove exclusivity. Another application may hold the same permission. Alternative explanations for a granted permission include user approval, device policy, a shared permission group, or a preinstalled system application. List plausible alternatives.

### 3.5 Reliability and limitations

Permission records are reliable when captured with a documented tool and version. They can be incomplete on non-root shells. Different Android versions store different fields. Auto-revocation can remove a grant that once existed. Correlate with application data and with any available system logs. When a tool reports no permission data, record that as "not observed," not "not granted."

### 3.6 Correlation with other artifacts

Permission state becomes more useful when combined with application data. A map application with location permission and a database of location points supports a stronger finding than permission alone. A camera application with camera permission and image files with timestamps supports a finding about image creation. Each added source must be independently documented. Correlation strengthens a finding; it does not turn capability into proof of a person's action.

### 3.7 A comparison table

| Question | Permission data alone | Permission plus application data |
|---|---|---|
| Could the app read messages? | Yes, if SMS permission granted | Yes |
| Did the app read messages? | Not established | Possible if message records exist in app data |
| Who approved access? | Not established | Still not established without a user record |
| When was access granted? | Sometimes from grant timestamp | Can be compared with record timestamps |
| Was access actually used? | Not established | Often supportable with usage artifacts |

### 3.8 Worked example

An examiner examines an authorized test device. The package manager shows that `com.example.notes` holds the storage permission. The application database contains a table of saved files. The examiner states two findings. First, the package held storage capability. Second, the application stored records of files. The examiner does not state that the user manually saved each file. The scope excluded cloud records, so the examiner adds a limitation noting that some files may exist only in cloud storage. Each statement stays inside the evidence.

### 3.9 Extended case study

A second case asks whether a map application could have recorded precise location. The examiner captures permission state, app op state, and the application database. The permission is granted, the app op is default, and the database contains location rows with epoch timestamps. The examiner forms three statements. Observation: the grant exists and rows exist. Interpretation: the application had capability and stored location data. Uncertainty: the rows may have been generated by a test or synced from another device. The examiner checks a device setting for a test mode and finds none. Confidence in the interpretation rises but does not become certainty. The report records the checks that were performed.

### 3.10 Documentation checklist

For every permission observation, record the device serial, the Android version, the exact command, the raw output file name, the capture time in two timezones, the tool version, and the hash of the output. Record whether the device was live or offline. Record any policy that could have set the grant. Keep declared, requested, and granted fields separate in the notes. This checklist makes the evidence reusable by another examiner.

---

## 4. Practical Implementation: Querying Permissions

The commands below are for an authorized emulator or test device. Output shown is illustrative. Validation status is `NOT_TESTED`.

### 4.1 Listing permissions

```bash
adb shell pm list permissions -g
adb shell pm list permissions -d -g
adb shell pm list packages -U
```

The first command lists all permissions grouped. The second lists dangerous permissions only. The third lists packages with UIDs. Expected output is plain text lines. Interpretation: these describe the device's permission vocabulary and installed packages. Errors: options differ by Android version. Limitation: this does not show which permissions are granted.

### 4.2 Checking grants for one package

```bash
adb shell pm dump com.example.app | grep -A 40 "grantedPermissions"
```

`pm dump` prints detailed package state. The `grep` selects the granted permissions block. Expected output is a list of granted permission names. Interpretation: each name is a current grant observation. Errors: the block name may differ by version. Limitation: on a standard shell, parts of the dump may be hidden.

### 4.3 Parsing a permission dump with Python

Objective: turn a `pm dump` text capture into a table of package and permission. Dependencies: Python 3.10 or later, standard library.

```python
# NOT_TESTED - illustrative example for an authorized lab
import csv
import re
import sys
from pathlib import Path

source = Path(sys.argv[1])
out = Path(sys.argv[2])
rows = []
package = "unknown"
for line in source.read_text(encoding="utf-8").splitlines():
    m = re.search(r"Package \[([^\]]+)\]", line)
    if m:
        package = m.group(1)
    if re.search(r"android\.permission\.", line):
        name = line.strip().split()[0]
        rows.append((package, name))
with out.open("w", newline="", encoding="utf-8") as handle:
    writer = csv.writer(handle)
    writer.writerow(["package", "permission"])
    writer.writerows(rows)
print(f"wrote {len(rows)} permission rows")
```

The script scans for package headers and permission names. Execution: `python3 perm_parse.py dump.txt lab_output/permissions.csv`. Expected output is a count. Interpretation: the CSV supports filtering by package. Error handling: unmatched lines are ignored. Evidence integrity: the dump is read-only input. Limitation: the regular expression assumes common `pm dump` formatting and should be checked against the actual device output.

### 4.4 Capturing evidence of the command itself

Record the exact command, the device serial, the workstation time, and the device time beside each capture. A permission list without its command and time is hard to defend later. Store the raw output and the parsed table together. Hash both. Never write derived tables into the evidence directory.

### 4.5 Handling a hidden or unavailable dump

If the shell cannot read permission state, do not infer it. Record the failure. Consider an authorized backup or a full image as alternate routes, each with its own scope and limits. A conclusion drawn from a guess is worse than an unresolved item. State that permission state was not observed.

### 4.6 Querying app ops on a test device

```bash
adb shell appops get com.example.app
```

Purpose: show per-operation states for one package. Privileges: the shell may read its own app ops and some others; full access needs elevated privilege. Expected output is a list of operation names with modes such as `allow`, `deny`, or `default`. Interpretation: a `deny` overrides a granted permission for that operation. Errors: the command may be hidden on some builds. Limitations: state can change at any time on a live device. Defensive relevance: administrators can spot applications blocked by policy.

### 4.7 Comparing two captures over time

A useful lab exercise captures permission state, waits, and captures again after changing one setting through the device interface. The two files are hashed and compared with `diff`. The difference shows exactly what changed. This teaches that permission state is a snapshot. It also provides a controlled example of how a grant record changes, which helps when interpreting real captures.

---

## 5. Advanced: Permission Evidence at Scale

### 5.1 Automation across devices

A fleet script can capture package lists and permission states for many devices. Each device gets a folder with raw output, a parsed table, and a hash manifest. Aggregation supports queries such as which applications hold dangerous permissions. Keep raw and derived data separate so a parsing bug can be corrected without reacquiring evidence.

### 5.2 Timeline construction

When grant timestamps exist, place them on a timeline with application installation, application data writes, and user events from other sources. Convert all values to one timezone and record the original. A grant timestamp is a system event. It is not a user action time. The timeline should label each event with its source and its reliability.

### 5.3 Cross-source correlation

Combine permission state with application databases, system logs, and cloud provider records where lawful and in scope. Agreement between sources raises confidence. Disagreement, such as a granted permission but no application record, needs an explanation. Possible explanations include unused capability, deleted records, or storage outside scope.

### 5.4 Encrypted evidence and permissions

Permission metadata is usually not protected by the same per-file keys as application data. An examiner may read permission state from an image even when application databases remain encrypted. This asymmetry is useful for scoping. It tells the examiner which applications are worth further effort. It does not by itself open encrypted data.

### 5.5 Anti-forensic indicators

An application that requests many dangerous permissions without a clear purpose may deserve attention. So may a permission granted to an unexpected package. Both are indicators only. Common legitimate explanations include a preinstalled utility, a device policy, or a permission group grant. Record the observation and the alternatives.

### 5.6 Research and changing behavior

Permission behavior changes with Android releases and vendor builds. One-time permissions, auto-revocation, and privacy dashboards all alter the record. Keep current by reading official documentation. Treat a behavior as verified only when it is confirmed on the device version in the case.

### 5.7 A final caution

Permissions describe capability and system decisions. They do not describe people. A report that moves from "permission granted" to "person did X" without an intervening artifact has made an unsupported leap. Keep the chain explicit and let the reader see each step.

### 5.8 Building a capability matrix

For a case with many applications, build a matrix with packages as rows and dangerous permissions as columns. Fill each cell with the observed grant state and the capture time. Add a column for app op overrides. The matrix makes capability comparisons fast and shows which applications deserve deeper artifact analysis. Keep the raw captures linked from each cell.

### 5.9 Common reporting errors

Three errors recur. The first is treating a declared permission as a grant. The second is treating a grant as proof of use. The third is ignoring a device policy that set the grant. Each error can be avoided by naming the source of each statement. Write "the manifest declares," "the system record shows granted," and "the database contains." These phrases keep the evidence chain visible.

### 5.10 Research directions

Researchers continue to study how privacy features change the forensic value of permission state. New interface controls, one-time grants, and cross-device permission sharing all affect the record. When a new behavior appears, test it on a device you control and record the method. Do not carry an assumption from an older Android version into a newer one without testing.

> [!note]+ Key limitation
>
> Never grant permissions or interact with a live device in a way that changes evidence unless the scope explicitly permits it and the change is documented. All examples here assume an emulator or a test device you control.

---

## References

- [Permissions on Android](https://developer.android.com/guide/topics/permissions/overview) — Android Developers. Accessed 2026-11-27.
- [Requesting Runtime Permissions](https://developer.android.com/training/permissions/requesting) — Android Developers. Accessed 2026-11-27.
- [Android Security Overview](https://source.android.com/docs/security) — Android Open Source Project. Accessed 2026-11-27.
- [Android Application Sandbox](https://source.android.com/docs/security/app-sandbox) — Android Open Source Project. Accessed 2026-11-27.
- [Package Manager](https://developer.android.com/reference/android/content/pm/PackageManager) — Android Developers. Accessed 2026-11-27.
- [NIST SP 800-101 Rev. 1, Guidelines on Mobile Device Forensics](https://csrc.nist.gov/pubs/sp/800/101/r1/final) — NIST. May 2014. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [SWGDE Digital Evidence Guidance](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
