---
title: Android SELinux
aliases:
  - Android Mandatory Access Control
  - Android SELinux Policy
tags:
  - digital-forensics
  - mobile-forensics
  - android
  - selinux
type: architecture
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Android and iOS Depth
difficulty: advanced
---

# Android SELinux

> [!info]+ Key idea
>
> SELinux is a mandatory access control system in the Android kernel that limits every process, including privileged ones. It assigns labels to processes and files and applies a policy that root cannot override. For an examiner, SELinux explains why some access fails even with elevated privilege and where denial records may appear.

> [!warning]+ Evidence integrity rule
>
> Preserve the original device or image. Analyze a verified working copy. Record the device identifier, acquisition method, tool name and version, timezones, and every transfer. A matching hash supports integrity. It does not prove authenticity or correct collection.

---

## 1. Fundamentals: What SELinux Is

SELinux stands for Security-Enhanced Linux. It is a mandatory access control (MAC) system built into the Linux kernel. Mandatory access control means the rules are set by the system and cannot be changed by ordinary users or even by root at runtime. This is different from the usual owner-based model, called discretionary access control (DAC), where the owner of a file decides who may read it and root can override that decision.

Android adopted SELinux to close a specific gap. Under DAC alone, a process that gains root can read any file. That makes a single application flaw catastrophic. With SELinux, the process still runs in a labelled domain, and the policy decides what that domain may touch. A compromised application that becomes root remains trapped in its domain. This is a central part of Android defense in depth.

For an examiner, SELinux matters in three ways. First, it explains why a privileged shell may still fail to read a file. Second, its state is an observable property of the device. Third, its denials are recorded in logs and can show that something tried to access a protected resource. Each of these must be interpreted carefully. A denial does not prove malice, and the absence of a denial does not prove safety.

### 1.1 Core terminology

| Term | Meaning |
|---|---|
| MAC | Mandatory Access Control, rules fixed by policy |
| DAC | Discretionary Access Control, owner-based rules |
| Context | A label applied to a process or file |
| Domain | The context of a process |
| Type | The context of a file or object |
| Policy | The rule set that decides allowed accesses |
| Enforcing | Mode where denials are blocked and logged |
| Permissive | Mode where denials are logged but not blocked |
| neverallow | A policy rule that forbids certain grants entirely |
| avc | Access Vector Cache, the kernel component that checks and caches decisions |

### 1.2 A simple example

Consider an application process running in the domain `untrusted_app`. It tries to open a file labelled with the type `app_data_file` that belongs to another application. The kernel checks the policy. The policy has no rule allowing `untrusted_app` to read that type. The access is denied and an access vector cache (avc) message is written to the log. The process receives a permission error. Even if the process had root, the same denial would occur.

Now consider a system service running in a different domain. The policy may allow that domain to read the same file because the service has a legitimate need. The decision depends on the domain, not on the person using the device. This is why an examiner should record domain labels when possible.

### 1.3 Why the system exists

SELinux was developed in the early 2000s to strengthen Linux against flaws in privileged programs. Android adopted it because mobile devices face untrusted applications. The transition was gradual. It ran in permissive mode during early versions and moved to enforcing mode later. Many devices now enforce it for all processes. A device in permissive mode still logs denials but allows the access. That difference is critical when interpreting a log.

### 1.4 Common misconceptions

The first misconception is that SELinux replaces permissions. It does not. Permissions control access to system resources at the framework level. SELinux controls access at the kernel level. Both apply. The second misconception is that a denial proves an attack. Denials occur during normal operation when an application tries an action the policy forbids. The third misconception is that permissive mode means no security. It means logging without blocking. State the mode before interpreting any denial.

---

## 2. Technical Internals: Policy and Labels

### 2.1 Context structure

A SELinux context has four parts: user, role, type, and range. Android uses the type part most heavily. A context looks like `u:r:untrusted_app:s0`. Here `u` is the user, `r` is the role, `untrusted_app` is the type used as the domain, and `s0` is the range. Files carry contexts such as `u:object_r:app_data_file:s0`. The kernel compares the process domain with the object type when an access is attempted.

### 2.2 How a decision is made

When a process requests an access, the kernel consults the access vector cache. If the decision is cached, it is applied immediately. If not, the policy engine computes it. The decision is allow or deny. In enforcing mode a deny blocks the operation and writes a log entry. In permissive mode a deny is logged but the operation proceeds. The diagram shows the flow.

```mermaid
flowchart TD
  P["Labelled process makes access request"] --> AV["Access vector cache check"]
  AV --> HIT{"Decision cached"}
  HIT -->|Yes| APPLY["Apply cached decision"]
  HIT -->|No| ENG["Policy engine computes decision"]
  ENG --> ALLOW{"Allowed"}
  ALLOW -->|Yes| OK["Access proceeds"]
  ALLOW -->|No| MODE{"Current mode"}
  MODE -->|Enforcing| DENY["Access blocked and logged"]
  MODE -->|Permissive| LOG["Access allowed and logged"]
```

The diagram separates the cache check from the policy computation. It also shows that the mode decides what happens after a deny. An examiner who finds an avc message must check the mode before claiming that the access was blocked.

### 2.3 Policy rules and neverallow

A policy rule states that a source domain may perform an operation on a target type. For example, a rule may allow a camera service domain to read camera device files. Rules are compiled into a binary policy loaded at boot. The `neverallow` statement forbids a rule from being added at all. It prevents a vendor from accidentally granting dangerous access. This makes the policy harder to weaken silently.

### 2.4 Domains for applications and services

Android defines many domains. Applications normally run in `untrusted_app`. System services run in specialised domains such as those for the camera, media, and package manager. Each domain has a narrow set of allowed operations. The principle is least privilege: a component gets only the access it needs. An examiner can sometimes infer a process's role from its domain label.

### 2.5 File labelling

Files receive contexts at build time through file context rules and at runtime through type inheritance. When an application creates a file in its data directory, the file inherits the type `app_data_file`. The label persists with the file. On an image, extended attributes may carry the label. Reading those attributes requires a file system that supports them and a tool that can display them. The labels are part of the file metadata and can be recorded as observations.

### 2.6 init and property contexts

The Android init process starts services and applies policy. It sets the domain of each service according to the policy. Android properties also carry contexts. A process must have permission to set a given property. This matters because properties control system behavior. An examiner who sees an avc denial involving a property should record the property name and the domain.

### 2.7 Permissive versus enforcing in practice

A device can be enforcing globally while specific domains remain permissive for debugging. This is called per-domain permissive. A denial in a permissive domain is logged but allowed. An examiner should check both global mode and per-domain mode when available. The command `getenforce` shows the global mode. Detailed policy tools can show per-domain states on a device you control.

### 2.8 Relationship to other layers

SELinux works alongside UID isolation and permissions. UID rules decide owner-based access. SELinux decides policy-based access. Permissions decide framework resource access. All three must allow an operation. See [[Android-Security-Architecture]] and [[Android-Application-Sandbox]] for the other layers. Treating them as alternatives leads to wrong conclusions.

---

## 3. Forensic Analysis: Using SELinux Observations

### 3.1 Observable evidence

The examiner can observe the enforcing state, process domains, and file contexts. Commands such as `getenforce`, `ps -Z`, and `ls -Z` return these values where permitted. Logs may contain avc messages. Each is an observation with a source and a time.

- Observation: `getenforce` returns `Enforcing`.
- Interpretation: policy denials are blocked at the kernel level.
- Assumption to avoid: assuming every domain is enforcing without checking per-domain state.

### 3.2 Artifact creation and storage

Avc denials are written to the kernel log buffer. That buffer is circular and volatile. It may be lost on reboot. Some devices also write denials to persistent log files through the logging service. An examiner should capture logs early. File contexts are stored as extended attributes on the file system and persist in an image. Both sources are useful but answer different questions.

### 3.3 Supported conclusions

From an enforcing state the examiner can support a claim that kernel policy was active. From a domain label the examiner can associate a process with a system role. From an avc denial the examiner can support a claim that an access was attempted and denied. None of these proves who initiated the attempt. State the system-level claim only.

### 3.4 Unsupported conclusions and alternatives

A denial does not prove an attack. Normal applications generate denials when they try optional features. A high volume of denials may indicate a bug rather than malice. The absence of a denial does not prove that an action did not happen. The access may have been allowed by policy. Alternative explanations for a denial include a misconfigured application, a developer build, a policy change, and an actual intrusion. List them.

### 3.5 Reliability and limitations

Enforcing state is reliable when read with a documented command. Logs are less reliable because they are volatile and may be cleared. File contexts depend on file system support. A device that has been modified may run a custom policy. Correlate the observed state with the build fingerprint. When sources disagree, record the disagreement.

### 3.6 Correlation with other evidence

An avc denial becomes more meaningful when paired with a process list and a timestamp. If the denied domain belongs to an unexpected process, the finding is stronger. If the target type belongs to sensitive data, the examiner can describe the attempted access. Pair the denial with application data and network records where in scope. Each source must be independently documented.

### 3.7 Worked example

On an authorized test device an examiner captures `getenforce` as `Enforcing`. The log shows an avc denial where `untrusted_app` tried to read a file of type `tee_device`. The examiner states that a process in the untrusted application domain attempted to access a type associated with secure hardware and was blocked. The examiner does not state that an attacker tried to extract keys. That would need evidence of intent. The report lists a benign explanation, such as an application probing hardware support.

### 3.8 Documentation checklist

Record the global enforcing mode, any per-domain permissive state, the domain and type labels observed, the avc message text, the log source, the capture time in two timezones, the device serial, and the tool version. Record whether the log was volatile. Keep observed messages separate from interpretation. Store raw log captures with hashes.

---

## 4. Practical Implementation: SELinux Commands and Logs

The commands below are for an authorized emulator or test device. Output shown is illustrative. Validation status is `NOT_TESTED`.

### 4.1 Checking state and labels

```bash
adb shell getenforce
adb shell ps -Z
adb shell ls -Z /data/data
```

`getenforce` prints `Enforcing` or `Permissive`. `ps -Z` prints processes with domains. `ls -Z` prints files with contexts where permitted. Expected output is one state word and labelled listings. Interpretation: the state applies globally; labels identify domains and types. Errors: `ls -Z` often fails on a standard shell. Limitations: output format varies by Android version.

### 4.2 Reading denial logs

```bash
adb shell logcat -d -b kernel | grep avc
adb logcat -d | grep avc
```

The first command reads the kernel buffer. The second reads the main buffer. `grep avc` selects denial messages. Expected output is lines containing `avc: denied`. Interpretation: each line records an attempted access. Errors: an empty buffer means no captured messages, not no events. Limitations: the buffer is circular and volatile.

### 4.3 Parsing avc messages with Python

Objective: extract structured fields from avc denial lines. Dependencies: Python 3.10 or later, standard library.

```python
# NOT_TESTED - illustrative example for an authorized lab
import csv
import re
import sys
from pathlib import Path

source = Path(sys.argv[1])
out = Path(sys.argv[2])
pattern = re.compile(r"avc: denied \{ (\w+) \} for .* scontext=(\S+) tcontext=(\S+) tclass=(\S+)")
rows = []
for line in source.read_text(encoding="utf-8", errors="replace").splitlines():
    match = pattern.search(line)
    if match:
        rows.append(match.groups())
with out.open("w", newline="", encoding="utf-8") as handle:
    writer = csv.writer(handle)
    writer.writerow(["operation", "source_context", "target_context", "class"])
    writer.writerows(rows)
print(f"parsed {len(rows)} avc denials")
```

The regular expression extracts the operation, source context, target context, and class. Execution: `python3 avc_parse.py logcat.txt lab_output/avc.csv`. Expected output is a count. Interpretation: the CSV supports grouping by domain. Error handling: unmatched lines are skipped. Evidence integrity: log capture is read-only input. Limitation: avc message format changes across versions, so verify the pattern against actual output.

### 4.4 Capturing policy details on a test device

A device you control may provide tools to inspect policy. The `sepolicy` utilities can check rules and neverallow statements. Use them to understand why a denial occurred. Never treat a tool's explanation as proof of what happened on the device. It explains the policy, not the event. Record the tool version with the result.

### 4.5 Avoiding state changes

Do not switch enforcing mode or load a policy on evidence. Changing SELinux mode changes device behavior and may alter artifacts. Keep all SELinux work read-only. If a test requires a mode change, perform it on a separate disposable device and record the change.

---

## 5. Advanced: SELinux at Scale and Over Time

### 5.1 Automation of state collection

A triage script can capture enforcing mode, process domains, and denial logs for every device. Store each with the serial and a hash. Aggregate the results to find devices in permissive mode or domains with unusual denials. Automation ensures the checks are performed consistently. It does not remove the need to read each result.

### 5.2 Timeline placement

Avc messages carry kernel log timestamps. Place them on a timeline with process starts and application events. Convert values to one timezone. Record the original values. A denial timestamp records when the kernel logged the attempt. It does not record when a person decided to attempt it.

### 5.3 Cross-source correlation

Correlate denials with process listings and file contexts. A denial naming a domain that matches a running process links the event to a component. A target type that matches a sensitive file describes the attempted resource. Add network or application data where in scope. Each link must be documented with its own source.

### 5.4 Encrypted evidence and labels

File contexts may remain visible in an image even when file content is encrypted. This lets an examiner map the structure of protected areas without reading content. Use that map to plan acquisition. Do not claim that a labelled file contains particular data. The label describes type, not content.

### 5.5 Anti-forensic indicators

A device running a custom policy, a permissive domain where one is unexpected, or a high volume of denials around sensitive types deserves attention. Each also has a benign explanation. A developer build may be permissive. A new application may generate denials during setup. Report the observation and list the explanations.

### 5.6 Large-scale processing

Fleet analysis can compare enforcing states and policy fingerprints across many devices. Differences may indicate custom builds. Store the policy version with each device record. When a device differs from the fleet baseline, investigate rather than assume compromise.

### 5.7 Research considerations

SELinux policy changes with Android releases and vendor customisations. Research focuses on how policy weaknesses are exploited and how denials can be used as evidence. Keep current with official documentation. Treat any new behavioral claim as a hypothesis until tested on the device version in the case.

### 5.8 Final caution

A denial is a kernel event, not a confession. An enforcing state is a configuration, not a guarantee of safety. Write findings at the level the evidence supports. When the evidence is a log line, describe the log line.

### 5.9 A worked denial analysis walkthrough

Consider a captured avc line from an authorized test device. The message names the operation `read`, the source context `u:r:untrusted_app:s0`, the target context `u:object_r:app_data_file:s0`, and the class `file`. The examiner works through the line in order. First, the source context identifies a process in the untrusted application domain. This domain is used by ordinary applications. Second, the operation is a read on a file object. Third, the target type is the generic application data type. Fourth, the policy did not contain an allow rule for this combination, so the access vector cache produced a deny.

The examiner then asks what the target type implies. The generic application data type is used for many applications, so the label alone does not identify the owning package. The examiner needs the file path or the UID to narrow it. If the path is under a particular package directory, the interpretation becomes specific. If the path is unknown, the examiner must keep the finding at the type level. This is a good example of how a log line gives a fact but not a complete story.

The examiner next checks the mode. The global state is enforcing, so the access was blocked. If the state had been permissive, the access would have proceeded despite the log line. The examiner records both the message and the mode in the same finding. Without the mode, a reader could wrongly assume the data was protected. Finally, the examiner lists explanations. An ordinary application may have tried to read a file left by a removed application. A developer build may include probing code. Only with additional artifacts could the examiner choose among them.

### 5.10 Policy fingerprinting and version control

A compiled SELinux policy is a stable artifact for a given build. An examiner can record a fingerprint of the policy file where access is permitted. Comparing that fingerprint with a reference image supports a claim that the policy matched the vendor release. A mismatch does not prove tampering. Vendors update policy between builds, and a device may carry a carrier variant. The fingerprint should be reported together with the build fingerprint and the device model. Never present a policy mismatch as proof of modification without a trusted reference for the exact variant.

### 5.11 Managed devices and policy exceptions

A device under Mobile Device Management may carry additional policy through a device owner or profile owner. Management can set restrictions that interact with SELinux domains. An examiner should ask whether the device was supervised or enrolled before interpreting a denial. A restriction applied by policy is a normal administrative action, not an intrusion. [[Mobile-Device-Management]] describes the enrollment model. The same caution applies to work profiles, where a secondary profile may have different labels and rules.

### 5.12 Common mistakes in reporting

Three mistakes are common in reports that mention SELinux. The first is writing that a denial proves an attack. It does not. The second is writing that enforcing mode prevents all unauthorised access. It does not; policy may allow the access, and other layers may fail. The third is treating a permissive domain as a global permissive device. Check both. A careful report names the exact message, the exact mode, the domain, the type, and the limitations. It then states what the evidence supports and what it does not.

### 5.13 When logs are missing

An examiner often finds no denial logs. This may mean no denials occurred, that the buffer was cleared, that the device rebooted, or that logging was disabled. Do not write "no unauthorised access occurred" from an empty log. Write "no denial messages were observed in the captured buffers," and name the buffers and the capture method. This phrasing is accurate and defensible. It also tells a reviewer what would be needed to strengthen the finding.

### 5.14 Reading the fields of a denial line

A denial line contains several fields, and each has a distinct meaning. The `denied` set lists the permissions that were refused, such as `read` or `write`. The `scontext` field gives the source context, which identifies the acting process. The `tcontext` field gives the target context, which identifies the object. The `tclass` field gives the object class, such as `file`, `dir`, or `property_service`. An examiner should record all four fields verbatim before interpreting any of them.

Some messages also include a `path` field or an `inode` number. These are valuable because they move the finding from a type-level statement to a specific object. If the path is present, record it as an observation. Check that the path matches the target type. A mismatch may indicate a parsing error or a misleading message. If the path is absent, keep the finding at the type level.

The timestamp on the log line belongs to the kernel log, not necessarily to the exact moment of the attempt. Log buffers may carry delays. Treat the timestamp as approximate. Convert it using the device timezone and record both the original and converted values. Avoid using a denial timestamp to make a precise claim about the order of events unless other sources agree.

### 5.15 SELinux and application data recovery

An examiner planning acquisition uses labels to predict obstacles. File types under application data directories often remain labelled even when content is encrypted. The label tells the examiner that the file belongs to application data, but it does not reveal the application. The UID or the directory path supplies that link. Combining the label with the UID map from [[Android-Application-Sandbox]] gives a clearer picture of which packages hold data in an image.

When a tool reports that it cannot read a file, the SELinux context can help explain why. A tool running in a shell domain may be denied by policy even with a readable owner mode. The correct response is to choose an acquisition method that is in scope and documented, not to weaken the policy. Changing the policy on the evidence would alter the state the examiner is trying to describe. Record the limitation instead.

### 5.16 A short case scenario

An authorized examination asks whether a device blocked access to secure hardware. The examiner captures the enforcing mode, a process listing with domains, and the kernel log. The log shows a denial for a process in the untrusted application domain against the type associated with a hardware interface. The examiner reports that a process in that domain attempted the access and was blocked. The report lists the exact fields. It then states two alternative explanations: an application probing hardware support, or code attempting to reach protected material. No further evidence distinguishes them, so the finding stays at that level. The examiner notes that a full image with keys might reveal more but was outside the authorization.

> [!note]+ Key limitation
>
> Never change policy, switch modes, or bypass access controls on evidence. All examples here assume an emulator or a test device you control.

---

## References

- [Android SELinux](https://source.android.com/docs/security/selinux) — Android Open Source Project. Accessed 2026-11-27.
- [SELinux in Android](https://source.android.com/docs/security/selinux/implement) — Android Open Source Project. Accessed 2026-11-27.
- [Android Security Overview](https://source.android.com/docs/security) — Android Open Source Project. Accessed 2026-11-27.
- [Android Application Sandbox](https://source.android.com/docs/security/app-sandbox) — Android Open Source Project. Accessed 2026-11-27.
- [SELinux Project Documentation](https://selinuxproject.org/page/Main_Page) — SELinux Project. Accessed 2026-11-27.
- [NIST SP 800-101 Rev. 1, Guidelines on Mobile Device Forensics](https://csrc.nist.gov/pubs/sp/800/101/r1/final) — NIST. May 2014. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [SWGDE Digital Evidence Guidance](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
