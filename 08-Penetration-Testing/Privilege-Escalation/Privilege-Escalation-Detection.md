---
title: Privilege Escalation Detection
aliases:
  - Detecting Privilege Escalation
  - Privilege Escalation Detection Engineering
tags:
  - penetration-testing
  - detection
  - blue-team
type: concept
status: reviewed
category: Privilege Escalation Concepts
difficulty: advanced
created: 2026-11-26
updated: 2026-11-26
---

# Privilege Escalation Detection

> [!info]+ Key idea
>
> Detection watches for the behavior of a boundary crossing, not just for a known tool. Useful signals combine identity change, process lineage, configuration change, and access to trusted inputs.

> [!warning]+ Authorization boundary
>
> Test detections only in a lab with synthetic events. Do not disable monitoring on real systems, do not delete logs, and do not probe a production security operations center.

> [!note]+ Validation label
>
> NOT_TESTED. Rules, event names, and output shapes are illustrative and were not executed on a live host.

Detection is the defensive counterpart of this module. Every escalation path leaves traces. A process changes identity, a privileged process spawns an unexpected child, a configuration file changes, or a library loads from an unusual location. The challenge is to separate those traces from normal administration. This note explains the signal categories, how to design rules on Linux and Windows, how to validate them in a lab, and how to measure false positives. It supports purple-team work described in `08-Penetration-Testing/Methodology/`. [[Mitigation-and-Hardening-PE]] covers the controls that reduce the number of paths to detect.

## 1. Fundamentals

### What detection tries to answer

A detection rule answers a question about behavior. Did a low-privileged process acquire a high privilege context? Did a privileged process execute a file from a writable directory? Did a service definition change outside a maintenance window? A good rule maps to a specific boundary and a specific observable event. A vague rule that alerts on all administrative activity creates noise.

### Signal categories

- Identity change. A token or credential changes from one level to another.
- Process lineage. A privileged process starts from an unexpected parent.
- Configuration change. A control plane file changes, such as sudoers, a unit, a service key, or a task definition.
- File and library access. A privileged process reads or loads a file from a user-writable path.
- Account activity. A new account, a group membership change, or off-hours use of a service account.
- Kernel and container events. A module load, a syscall pattern, or a container started with weak isolation.

### Why central logging matters

An attacker who reaches administrative privilege can edit local logs. A detection that depends only on local records can be erased. Central collection sends events to a system the host cannot change. It also allows correlation across hosts. In a lab, simulate central collection even on a single machine so the habit is correct.

### Blue-team and purple-team context

Blue teams monitor and respond. Purple teams test detection with controlled adversary emulation. This module supports both by explaining the offense. A purple-team exercise should use a lab, synthetic identities, and a defined rule set. The tester records whether each rule fired and how long it took. `Methodology/` notes in this domain cover team models.

## 2. Core theory

### Signals versus noise

A signal is meaningful only relative to a baseline. Sudo use by an administrator at 09:00 is normal. Sudo use from a web server process at 03:00 is notable. A service binary change during a patch window is normal. The same change at an odd hour is notable. Detection engineering begins with baselining, not with rule writing.

### Correlation across sources

A single event is weak. A sequence is strong. A file becomes world-writable, then a privileged process executes it, then a new file appears in a protected directory. Each event alone may be benign. Together they describe a path. A detection pipeline correlates events by host, time, user, and process identifier. The tester should design rules that join at least two sources where possible.

### Detection on Linux

Linux sources include `auditd` events, system logs, shell history in some deployments, and file integrity monitoring. Useful audit rules watch changes to `/etc/sudoers`, cron directories, systemd unit directories, and set-user-ID bits. Execution events can show the effective user identifier and the parent process. `auditd` rules use system call names such as `execve`, `chmod`, and `chown`. A rule that flags every `execve` is too broad. A rule that flags a set-user-ID binary executed by a standard user is useful.

### Detection on Windows

Windows sources include Security event logs, Sysmon, PowerShell logging, and endpoint telemetry. Sysmon process creation events include the process path, command line, user, and parent process. Image load events include the library path. Registry events can show changes to service keys. Task scheduler logs show task registration. A useful rule joins a service key change with a service start. Another joins a user-writable module path with a privileged process.

### Measuring quality

A detection has four practical measures: true positives, false positives, missed events, and time to alert. A lab exercise can measure all four by running a known set of scenarios and comparing alerts. A rule that misses a path needs adjustment. A rule with many false positives needs a tighter condition or an exception for known administrative tools.

## 3. Technical internals

### Illustrative auditd rules on Linux

```text
# Illustrative lab-only audit rules. NOT_TESTED.
-w /etc/sudoers -p wa -k priv_esc
-w /etc/sudoers.d/ -p wa -k priv_esc
-w /etc/cron.d/ -p wa -k priv_esc
-w /etc/systemd/system/ -p wa -k priv_esc
-a always,exit -F arch=b64 -S chmod,fchmod -k priv_esc_mode
```

The `-w` form watches a file or directory for write and attribute changes. `-p wa` selects write and attribute permissions. `-k` assigns a key for searching. The `-a` form adds a system call rule for mode changes. Expected result in the lab is an audit record when a watched file changes. Interpretation requires correlating the event with a process identifier. Limitations include high volume on busy hosts and differences between architectures. Record the rule set used so the lab can be reproduced.

### Illustrative Sysmon configuration ideas on Windows

```xml
<!-- Illustrative lab-only Sysmon event filter concept. NOT_TESTED. -->
<RuleGroup name="PrivilegeEscalation" groupRelation="or">
  <ProcessCreate onmatch="include">
    <Image condition="contains">LabStub</Image>
  </ProcessCreate>
</RuleGroup>
```

The concept is to include process creation events that match a lab marker. A production rule would use behavior conditions instead of a marker name. Expected result is an event when the stub runs. Interpretation uses the parent process and user fields. Limitations include the need for a tested configuration and the volume of events on a busy host. Do not deploy an untested configuration to production.

### Querying collected events

```powershell
# Illustrative commands. NOT_TESTED on a live host.
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4688} -MaxEvents 50
Get-WinEvent -FilterHashtable @{LogName='Microsoft-Windows-Sysmon/Operational'; Id=1} -MaxEvents 50
```

`Get-WinEvent` reads event logs with a filter. Identifier 4688 is process creation in the Security log. Identifier 1 is process creation in Sysmon. Expected output is event records. Interpretation focuses on the user, parent, and command line. Common errors include a disabled audit policy and a missing Sysmon channel. Record both.

```bash
# Illustrative commands. NOT_TESTED on a live host.
ausearch -k priv_esc
aureport -k
```

`ausearch` finds records by key. `aureport` summarizes keyed events. Expected output is audit records. Interpretation correlates timestamps with the lab actions.

### Safe lab validation

Generate synthetic events with harmless actions. Change a mode on a lab file, create a lab scheduled task, run a harmless stub under a lab account, and observe which rules fire. Record the time between action and alert. Do not disable monitoring to test gaps, and do not delete logs. Restore the lab state after the exercise.

## 4. Practical implementation

### Lab preparation

Use a Linux and a Windows virtual machine with local logging and a collector simulator. Install auditd on Linux and Sysmon on Windows in the lab. Snapshot both machines. Define a single fictional account for synthetic actions. Record a baseline period with no test actions.

### Step-by-step workflow

1. Record the baseline event volume.
2. Deploy a small set of illustrative rules in the lab.
3. Perform one harmless action per path class.
4. Query events and record which rules fired.
5. Note missed events and false positives.
6. Tighten conditions and repeat.
7. Record time to alert and restore snapshots.

### Expected output and interpretation

Expected output is a list of events with timestamps. A good rule fires on the intended action and not during the baseline. A missed event may be caused by a disabled policy, a wrong event identifier, or a condition that did not match. Interpretation must state which condition failed. A finding is not a detection rule; the rule is a separate engineering artifact.

### Common errors

- Writing a rule without a baseline.
- Depending only on local logs.
- Using a marker name in a production rule.
- Ignoring event volume and performance.
- Disabling a control to test a gap.

## 5. Advanced practice

### Extended theory: behavior versus indicator

An indicator is a specific artifact such as a file name or a path. Behavior is a pattern such as a privileged process spawning a shell from a user-writable directory. Indicators change quickly. Behaviors persist. A detection program should prefer behavior conditions and use indicators only as supporting context. A lab exercise can show this by changing the stub name and observing that a behavior rule still fires while a name rule does not.

### Extended workshop: mapping rules to notes

Each escalation note suggests signals. [[Sudo-Misconfigurations]] suggests sudo policy changes. [[Cron-and-Scheduled-Tasks-Linux]] suggests schedule file changes. [[SUID-and-SGID-PE]] suggests new mode bits. [[Windows-Services-PE]] suggests service binary changes. [[Unquoted-Service-Paths]] suggests new executables at prefix locations. [[DLL-Search-Order-Issues]] suggests module loads from writable folders. [[Active-Directory-Privilege-Escalation-Concepts]] suggests directory permission changes. [[Container-Privilege-Boundaries]] suggests runtime configuration drift. A detection engineer can turn these into a rule backlog.

### Extended workshop: practice questions

1. Explain why a baseline comes before rule writing.
2. Identify two signals for a service binary change.
3. Explain why correlation beats a single event.
4. Describe how to measure false positives in a lab.
5. Explain why central logging matters after elevated access.
6. State what evidence a detection test should record.

### Extended workshop: reporting checklist

A detection test report includes the rule, the data source, the baseline volume, the synthetic action, the observed event, the time to alert, false positives, missed events, and the tuning decision. State that monitoring was not disabled and logs were not deleted. State that the test used a lab.

## Extended study guide

### Glossary of detection terms

A signal is an observable event that may indicate activity. A baseline is the normal pattern of activity on a host. Noise is activity that produces alerts without indicating a problem. Correlation joins events by time, host, user, or process. A rule is a condition that produces an alert. A true positive is a correct alert. A false positive is an alert on benign activity. A missed event is activity that should have alerted but did not. Time to alert is the delay between the action and the alert. Central logging stores events on a system the host cannot alter. Adversary emulation is a controlled test of detection. Tuning adjusts a rule to improve quality. A data source is the log or telemetry feed a rule uses.

### Questions and answers

1. Why is a baseline required? Without it, a tester cannot tell normal activity from suspicious activity.

2. Why is correlation stronger than a single event? A sequence of events can describe a boundary crossing that no single event proves.

3. What makes a behavior rule better than an indicator rule? Behavior persists when file names and paths change.

4. Why is central logging important? A host with elevated access can edit local logs.

5. What should a lab test record for each rule? The action, the event, the time to alert, false positives, and missed events.

6. Why should monitoring never be disabled during a test? Disabling it would invalidate the test and could violate the engagement rules.

7. What is a false positive in this context? An alert caused by benign administrative activity.

8. How can a rule be tuned? By adding a condition, an exception for a known tool, or a time window.

9. Why do event formats change? System updates can change log fields and paths.

10. What is the output of detection engineering? A measured rule set, not a claim of complete coverage.

### Troubleshooting matrix

| Symptom | Likely cause | Safe response |
|---|---|---|
| No event generated | Audit policy disabled | Enable in lab and retest |
| Too many alerts | Rule too broad | Add conditions and exceptions |
| Event missing fields | Version difference | Record field names from the lab |
| Times do not align | Clock skew | Check time synchronization |
| Rule fires after restore | Leftover test artifact | Remove artifact and retest |

### Cross-reference map

Host escalation paths are covered in [[Linux-Privilege-Escalation]] and [[Windows-Privilege-Escalation]]. Detection mapping to sudo is covered in [[Sudo-Misconfigurations]]. Service changes are covered in [[Windows-Services-PE]] and [[Service-Misconfigurations-Linux]]. Library loads are covered in [[DLL-Search-Order-Issues]]. Directory changes are covered in [[Active-Directory-Privilege-Escalation-Concepts]]. Prevention is covered in [[Mitigation-and-Hardening-PE]]. Use the boundary class as the common key across these notes.

### Reporting checklist

Include the rule, the data source, the baseline volume, the synthetic action, the observed event with fields, the time to alert, false positives, missed events, and the tuning decision. State that monitoring was not disabled and logs were not deleted. State that the test ran in a lab. Separate detection gaps from prevention gaps in the conclusions.

## Detection

The lab validates detection by generating synthetic events and comparing them with the rules. This self-reference is intentional: detection engineering follows the same cycle as any other test. Plan, execute, observe, tune, retest. The output is a rule set with measured quality, not a claim of perfect coverage.

## Hardening

Detection cannot replace hardening. Keep logs enabled and centralized. Protect the collector from the hosts it monitors. Use time synchronization so correlation is reliable. Review rules after system updates because event formats and paths change. Archive logs according to policy. [[Mitigation-and-Hardening-PE]] covers preventive controls.

## Cleanup

Remove synthetic files, tasks, and stub binaries. Restore auditd and Sysmon configurations from the snapshot. Confirm that no monitoring component was left disabled. Keep only approved evidence. Report any gaps that could not be tested.

## Summary

Detection watches behavior around a privilege boundary. Start with a baseline, choose signals that map to specific paths, correlate across sources, and measure quality in a lab. Use central logging so a host with elevated access cannot erase evidence. Tune rules and restore the lab afterward.

## Extended laboratory workbook

### Purpose of this workbook

This section turns the guidance in this note into a repeatable study routine for privilege escalation detection. The routine works on Linux and Windows and uses only the native commands described above. It assumes an authorized lab with a snapshot and fictional accounts. It adds no new technique. It shows how to organize observation so that a finding is reproducible. The three ideas to keep in mind are baseline, correlation, and whoami /all. Each appears in the worked observation below.

A student often reads a note and understands each section, then struggles when facing a real host. The difficulty is not the commands. It is deciding which facts matter. This workbook closes that gap by giving a fixed sequence. Record the identity first. Record the configuration second. Record the permissions third. Only then form a hypothesis. The order prevents the common mistake of finding an interesting value and assuming it is a path before checking who can reach it.

### Terms to revisit

- baseline: the starting fact that gives the rest of the analysis context.
- correlation: the condition that makes a configuration meaningful rather than merely unusual.
- false positive: the property that decides whether a control still applies after a change.
- Baseline: the expected state of a host before any test action.
- Consumer: the privileged process that reads or executes an object.
- Trust chain: the sequence of inputs a privileged process consumes.
- Hypothesis: one sentence joining an identity, a writable input, and a consumer.
- Marker: a harmless file or value used to prove an effect.
- Snapshot: the restorable state of the lab machine.
- Evidence: the verified output that supports a conclusion.

### Questions and answers

1. What should be recorded before any other command? The identity and the environment. Use ausearch and note the exact output.
2. Why is a baseline useful? It separates normal configuration from a deviation that matters.
3. How do you identify the privileged consumer? Read process and configuration listings with Get-WinEvent and follow the path they name.
4. What does whoami /all add to the analysis? It shows metadata that a single listing cannot provide, such as structure or permissions.
5. When is a configuration interesting? When a less privileged identity can influence it and a privileged process consumes it.
6. Why write a hypothesis before testing? It forces the reason for the test to be explicit and prevents aimless action.
7. Why use a marker instead of a real payload? A marker proves the effect without exposing data or changing systems outside the lab.
8. What is a rejected candidate? An item that was considered and ruled out with a recorded reason.
9. Why restore the snapshot? It returns the lab to its known state and prevents later tests from inheriting earlier changes.
10. What belongs in evidence? The exact commands, the relevant output lines, timestamps, and the interpretation.

### Worked observation

In the lab, A lab file became world-writable and was then executed by a privileged process, and the two events were correlated into one alert. The tester recorded the identity before the action, read the configuration that named the consumer, and checked who could write the relevant input. The hypothesis was written in one sentence before any change was made. The harmless marker was created only after the hypothesis was complete. The result was classified by the identity observed after the action rather than by the name of the command used. This sequence is the same on both platforms. It is the reason the note starts with observation and ends with cleanup.

### Troubleshooting matrix

| Observation | Likely explanation | Safe response |
|---|---|---|
| Command returns nothing | Configuration absent on this build | Record the exact command and the empty result |
| Access denied | Restricted object or missing right | Record as a limitation, do not bypass |
| Result differs from expectation | Stale state or wrong context | Check identity and re-read the source |
| Marker not created | Consumer did not run | Check the trigger and the input path |
| Effect appears without a test | Another process created the artifact | Re-run with timestamps and stop if unclear |

### Cross-references

The practical hub is [[Linux-Privilege-Escalation]] for Linux work and [[Windows-Privilege-Escalation]] for Windows work. Identity background is in [[User-and-Group-Enumeration-PE]]. Defense is in [[Mitigation-and-Hardening-PE]] and detection in [[Privilege-Escalation-Detection]]. Follow the specific mechanism in the related note rather than repeating its explanation here.

### Reporting checklist

Include the exact commands, the output lines that matter, the identity before and after, the configuration that named the consumer, the permission evidence, the marker result, and the restoration confirmation. State the platform and version. Record rejected candidates with reasons. Do not present a tool highlight as evidence. State that the lab was authorized and disposable.

### Self-check exercise

Repeat the observation once without the workbook, then compare the result with the sequence above. Note any step you skipped and what consequence it had. If the conclusion changed after a step was added, the skipped step was important. Keep this comparison in the study notes, not in the engagement report. The goal is a habit that produces reproducible findings under time pressure.

## References

- [NIST SP 800-115, Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. 2008. Accessed 2026-11-26.
- [auditd(8) — Linux manual page](https://man7.org/linux/man-pages/man8/auditd.8.html) — Linux man-pages project. Accessed 2026-11-26.
- [Sysmon — Windows Sysinternals](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) — Microsoft. Accessed 2026-11-26.
- [Process Creation event 4688 — Windows documentation](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4688) — Microsoft. Accessed 2026-11-26.
- [Get-WinEvent — PowerShell documentation](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.diagnostics/get-winevent) — Microsoft. Accessed 2026-11-26.
- [MITRE ATT&CK, Privilege Escalation Tactic TA0004](https://attack.mitre.org/tactics/TA0004/) — MITRE. Updated 2026. Accessed 2026-11-26.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security. Accessed 2026-11-26.
