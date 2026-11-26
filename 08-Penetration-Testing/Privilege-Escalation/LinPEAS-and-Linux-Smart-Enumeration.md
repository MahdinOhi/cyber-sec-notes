---
title: LinPEAS and Linux Smart Enumeration
aliases:
  - LinPEAS and LSE
  - Linux Privilege Escalation Enumeration Scripts
tags:
  - penetration-testing
  - privilege-escalation
  - tools
  - linux
type: tool
status: reviewed
category: Privilege Escalation Tools
difficulty: intermediate
created: 2026-11-26
updated: 2026-11-26
---

# LinPEAS and Linux Smart Enumeration

> [!info]+ Key idea
>
> LinPEAS and Linux Smart Enumeration automate read-only local checks and highlight likely privilege paths. Their output is a lead list. Every highlighted item must be verified with native commands before it becomes a finding.

> [!warning]+ Authorization boundary
>
> Run these scripts only in an authorized lab or under explicit rules of engagement. They create files and process activity and may trigger endpoint alerts. Do not run them on production hosts.

> [!note]+ Validation label
>
> NOT_TESTED. Commands, flags, and output descriptions are illustrative and were not executed on a live host.

Automated scripts speed up the collection phase of privilege analysis. LinPEAS is part of the PEASS suite. Linux Smart Enumeration, often shortened to LSE, is a shell script with verbosity levels. Both collect identity, process, permission, schedule, service, network, and configuration facts. This note explains what each checks, how to interpret the output, and where the tools are misleading. [[Linux-Native-Enumeration-Commands]] covers the underlying commands. [[Linux-Privilege-Escalation]] is the practical hub.

## 1. Fundamentals

### What LinPEAS is

LinPEAS is a Linux privilege escalation Awesome Script. It is a shell script that runs many checks and colorizes results by likelihood. It reports system information, user and group data, environment variables, sudo rules, SUID and SGID files, capabilities, scheduled jobs, service configuration, network information, and interesting files. The project provides releases and parsers for structured output. The tool is intended for authorized testing and education.

### What Linux Smart Enumeration is

Linux Smart Enumeration is a shell script that performs similar collection with verbosity levels. A low level produces a short summary. Higher levels add detail and more checks. The script groups findings by category and uses color to show importance. It is designed for penetration testing and capture-the-flag labs. The project is maintained as an open-source repository.

### Why use both

They overlap but are not identical. LinPEAS tends to produce a broad report with confidence colors. LSE emphasizes progressive detail through verbosity levels. Running both in a lab can reveal different check sets. A tester should not treat agreement between them as proof. Agreement is a reason to verify. Disagreement is a reason to investigate both.

### Read-only nature and limits

Both scripts are primarily read-only. They may create temporary files and spawn processes. They do not, by themselves, escalate privilege. They also do not prove that a highlighted item is usable. A color-coded result is a probability statement from heuristic rules. It is not evidence of a boundary crossing.

## 2. Core theory

### Check categories

Both tools generally cover the following categories:

- System information. Distribution, kernel, architecture, hostname, and uptime.
- Identity. Current user, identifiers, groups, and account files.
- Delegation. sudo rules and other privileged command paths.
- File permissions. World-writable files, SUID and SGID binaries, capabilities, and access control lists.
- Schedules. Cron tables, cron directories, and systemd timers.
- Services. Running processes, service units, and configuration.
- Environment. PATH, exported variables, and shell history.
- Network. Interfaces, listeners, and routing where permitted.
- Interesting files. Configuration, keys, and files with sensitive names.

Each category maps to a note in this module. A script result should be followed by the native command for that category.

### Confidence colors

LinPEAS uses colors to express confidence. A high-confidence result is more likely to be a real path, but not guaranteed. A low-confidence result may be important in a specific environment. A tester who filters only on the highest color can miss a chain that depends on a low-confidence link. Read the whole report and apply judgment.

### Verbosity levels in LSE

LSE uses a numeric verbosity argument. A low level gives a compact overview suitable for a first pass. A higher level shows more checks and more context. A tester can start low and increase only where needed. Higher verbosity produces more output and more artifacts. Record the level used so the run can be reproduced.

### False positives

Common false positives include expected SUID binaries, world-writable shared directories, service accounts with normal privileges, and configuration files with harmless content. A tool cannot know the role of a host. A tester must compare against a baseline and identify the privileged consumer. [[Permission-Misconfigurations]] explains the decision method.

### False negatives

A tool may miss a path because a check is not implemented, a command is missing, a filesystem is skipped, or a directory is inaccessible. A clean report is not proof of a clean host. Native commands remain necessary. A tester should document which categories were covered and which could not be checked.

## 3. Technical internals

### Illustrative LinPEAS usage

```bash
# Illustrative lab-only commands. NOT_TESTED.
curl -fsSL -o /tmp/linpeas.sh <official-release-url>
chmod +x /tmp/linpeas.sh
./linpeas.sh > /tmp/linpeas-output.txt 2>&1
```

Purpose: download a script from an official release, make it executable, and capture output. Installation: obtain the script from the official project release in an authorized lab. Syntax: run the script from a writable lab directory. Privileges: designed to run as a standard user, with more checks available when run as root in the lab. Flags depend on the current release; read the project documentation rather than guessing. Expected output is a long colorized report, which becomes plain text when redirected. Interpretation follows the category list above. Common errors include a missing download tool, a network policy blocking the fetch, and a terminal that does not render colors. Limitations include skipped filesystems and permissions. Defensive relevance: the same facts are visible to a defender using native commands, so monitoring should focus on the act of running a broad collection script.

### Illustrative LSE usage

```bash
# Illustrative lab-only commands. NOT_TESTED.
curl -fsSL -o /tmp/lse.sh <official-repository-url>
chmod +x /tmp/lse.sh
./lse.sh -l 1 > /tmp/lse-level1.txt 2>&1
./lse.sh -l 2 > /tmp/lse-level2.txt 2>&1
```

Purpose: fetch LSE and run it at two verbosity levels. The `-l` flag selects the level. Expected output is a shorter first report and a longer second report. Interpretation compares the two and focuses on new items at the higher level. Common errors include an unsupported flag in a different version; check the repository documentation. Limitations include environment-specific checks that fail silently.

### Reading the output

A practical method has four passes. First, read the system and identity summary to understand context. Second, read the high-confidence sections and write a hypothesis for each. Third, read low-confidence sections for chain links. Fourth, compare with native command output. A result that cannot be reproduced with a native command is not verified. [[Linux-Native-Enumeration-Commands]] lists those commands.

### Safe lab workflow

Run the script in a disposable machine with a snapshot. Capture output to a lab file. Do not copy the script to a shared location. Do not run automatic exploitation features if a tool offers them; this module uses only collection. After analysis, delete the script and output from the lab or keep them in the approved evidence folder. Restore the snapshot.

## 4. Practical implementation

### Lab preparation

Use a deliberately vulnerable Linux virtual machine. Create a fictional standard account. Take a snapshot. Confirm that the machine is isolated. Record authorization for running local collection scripts.

### Step-by-step workflow

1. Record native baseline facts first.
2. Run LinPEAS and capture output.
3. Run LSE at a low verbosity level and capture output.
4. Increase verbosity only where needed.
5. Build a worksheet of highlighted items.
6. Verify each item with native commands.
7. Reject false positives with a recorded reason.
8. Validate confirmed candidates with harmless lab markers.
9. Restore the snapshot and remove artifacts.

### Expected output and interpretation

Expected output is a long report for LinPEAS and a structured report for LSE. A verified finding needs a native command result and a privileged consumer. A highlighted SUID binary without a redirectable feature is rejected. A highlighted writable directory without a privileged consumer is rejected. Interpretation must state the rejection reason.

### Common errors

- Treating a color as proof.
- Running the script before recording a native baseline.
- Using an unofficial download source.
- Running at high verbosity on a large host and losing useful lines in noise.
- Leaving scripts in a shared directory.

## 5. Advanced practice

### Extended theory: automation and evidence quality

Automation increases coverage but reduces context. A script sees a file mode; it does not see that the file is part of a deployment pipeline. A script sees a group; it does not see that the group is used only by a monitoring agent. Evidence quality comes from combining automation with native verification and a stated hypothesis. A report should never cite a tool color as evidence. Cite the command output and the configuration line.

### Extended workshop: interpreting a sample section

A LinPEAS report highlights a file with `cap_setuid=ep` in a custom directory. The tester records the path, runs `getcap` on it, checks ownership and directory permissions, and reads documentation. If the program needs the capability and the directory is protected, the item is rejected. If the program does not need it and the directory is writable, the tester forms a hypothesis and validates with a harmless marker. [[Linux-Capabilities-PE]] covers the method.

An LSE report at higher verbosity shows a cron entry that calls a script by bare name. The tester reads the cron PATH with native commands and resolves the command. If a writable directory appears first, the item is a candidate. [[PATH-Hijacking]] covers the chain.

### Extended workshop: practice questions

1. Explain why a tool color is not evidence.
2. State two false positives common in these tools.
3. Explain why a native baseline comes before automation.
4. Describe how verbosity changes an LSE run.
5. Explain how a clean tool report can still miss a path.
6. State what evidence is required to confirm a highlighted item.

### Extended workshop: reporting checklist

Include the tool and version, the flags used, the categories covered, the highlighted items, the native verification for each, the rejected items with reasons, and the validated findings. State that the scripts ran in an authorized lab. Do not cite tool colors as evidence.

## Extended study guide

### Glossary of tool terms

A collection script runs many read-only checks in sequence. A heuristic is a rule that estimates likelihood rather than proving a fact. A confidence color communicates a heuristic's estimate. A verbosity level controls how much detail a script prints. A category is a group of related checks. A baseline is the expected state of a host. A false positive is a highlighted item that is not a usable path. A false negative is a missed path. A native command is an operating system tool used for verification. A hypothesis is a one-sentence statement of the trust relationship. An artifact is a file or process created by the tool. Evidence is the verified output that supports a finding. A snapshot is the restorable lab state.

### Questions and answers

1. Why run a native baseline first? It gives context and makes tool output easier to judge.

2. Why is a high-confidence color not proof? The color comes from heuristics that cannot know the host's role.

3. What categories do both tools cover? Identity, permissions, delegation, schedules, services, environment, network, and interesting files.

4. How does LSE verbosity help? A low level gives a compact first pass and a higher level adds detail where needed.

5. What is a common false positive? An expected SUID binary or a world-writable shared directory with no privileged consumer.

6. Why can a clean report still miss a path? A check may be absent, blocked by permissions, or skipped on a filesystem.

7. Why verify with native commands? Native output is reproducible and specific to the configuration.

8. Why record rejected items? A reviewer needs to know the candidate was considered and why it failed.

9. Why avoid automatic exploitation features? This module validates with harmless markers and stays inside the lab boundary.

10. What should be cleaned up? Scripts, output files, temporary artifacts, and the lab snapshot state.

### Troubleshooting matrix

| Symptom | Likely cause | Safe response |
|---|---|---|
| Script will not run | Missing interpreter or execute bit | Check lab setup, do not force |
| Download blocked | Lab network policy | Use an approved lab copy |
| Output truncated | Terminal or redirect issue | Capture to a lab file |
| Colors missing | Redirected output | Read plain text sections |
| Check failed | Command unavailable in distribution | Note the gap and use native tool |

### Cross-reference map

Native Linux commands are covered in [[Linux-Native-Enumeration-Commands]]. The practical hub is [[Linux-Privilege-Escalation]]. Capabilities are covered in [[Linux-Capabilities-PE]]. SUID analysis is covered in [[SUID-and-SGID-PE]]. Schedules are covered in [[Cron-and-Scheduled-Tasks-Linux]]. The Windows equivalents are covered in [[WinPEAS-and-Seatbelt]]. Use the check category as the common key across these notes.

### Reporting checklist

Include the tool name and version, the flags or verbosity level used, the check categories covered, the highlighted items, the native verification output for each, the rejected items with reasons, and the validated findings. State that the scripts ran in an authorized lab and that artifacts were removed. Do not cite tool colors as evidence in a finding.

## Detection

Running a broad local collection script creates a burst of process and file activity. Detection signals include a shell spawning many enumeration commands in a short period, reads of sensitive configuration files by a user who does not normally read them, and a new script file in a temporary directory. Central logging and process lineage help identify the pattern. Baseline administrative tooling first. [[Privilege-Escalation-Detection]] covers rule design.

## Hardening

Hardening is not directed at the tool but at the paths it reveals. Apply the controls in [[Mitigation-and-Hardening-PE]]. Reduce the number of interesting items so a real anomaly stands out. Keep a baseline of expected SUID files, capabilities, and scheduled jobs. Review it after software changes. A smaller attack surface also reduces the value of automated enumeration.

## Cleanup

Delete downloaded scripts and output files from the lab. Remove temporary artifacts. Restore the snapshot. Confirm that no script remains in a shared directory. Keep only approved evidence. Report any artifact that could not be removed.

## Summary

LinPEAS and Linux Smart Enumeration automate local collection and highlight likely paths. Use them after a native baseline. Read all categories, verify every highlighted item with native commands, and reject false positives with reasons. Run only in an authorized lab and clean up afterward.

## Extended laboratory workbook

### Purpose of this workbook

This section turns the guidance in this note into a repeatable study routine for LinPEAS and Linux Smart Enumeration. The routine works on Linux and uses only the native commands described above. It assumes an authorized lab with a snapshot and fictional accounts. It adds no new technique. It shows how to organize observation so that a finding is reproducible. The three ideas to keep in mind are confidence color, verbosity level, and find. Each appears in the worked observation below.

A student often reads a note and understands each section, then struggles when facing a real host. The difficulty is not the commands. It is deciding which facts matter. This workbook closes that gap by giving a fixed sequence. Record the identity first. Record the configuration second. Record the permissions third. Only then form a hypothesis. The order prevents the common mistake of finding an interesting value and assuming it is a path before checking who can reach it.

### Terms to revisit

- confidence color: the starting fact that gives the rest of the analysis context.
- verbosity level: the condition that makes a configuration meaningful rather than merely unusual.
- native verification: the property that decides whether a control still applies after a change.
- Baseline: the expected state of a host before any test action.
- Consumer: the privileged process that reads or executes an object.
- Trust chain: the sequence of inputs a privileged process consumes.
- Hypothesis: one sentence joining an identity, a writable input, and a consumer.
- Marker: a harmless file or value used to prove an effect.
- Snapshot: the restorable state of the lab machine.
- Evidence: the verified output that supports a conclusion.

### Questions and answers

1. What should be recorded before any other command? The identity and the environment. Use whoami and note the exact output.
2. Why is a baseline useful? It separates normal configuration from a deviation that matters.
3. How do you identify the privileged consumer? Read process and configuration listings with getcap and follow the path they name.
4. What does find add to the analysis? It shows metadata that a single listing cannot provide, such as structure or permissions.
5. When is a configuration interesting? When a less privileged identity can influence it and a privileged process consumes it.
6. Why write a hypothesis before testing? It forces the reason for the test to be explicit and prevents aimless action.
7. Why use a marker instead of a real payload? A marker proves the effect without exposing data or changing systems outside the lab.
8. What is a rejected candidate? An item that was considered and ruled out with a recorded reason.
9. Why restore the snapshot? It returns the lab to its known state and prevents later tests from inheriting earlier changes.
10. What belongs in evidence? The exact commands, the relevant output lines, timestamps, and the interpretation.

### Worked observation

In the lab, A script highlighted a capability-bearing binary, and native capability and ownership checks showed it was expected. The tester recorded the identity before the action, read the configuration that named the consumer, and checked who could write the relevant input. The hypothesis was written in one sentence before any change was made. The harmless marker was created only after the hypothesis was complete. The result was classified by the identity observed after the action rather than by the name of the command used. This sequence is the same on both platforms. It is the reason the note starts with observation and ends with cleanup.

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

- [PEASS-ng, Privilege Escalation Awesome Scripts SUITE](https://github.com/peass-ng/PEASS-ng) — PEASS-ng contributors. Current master. Accessed 2026-11-26.
- [linPEAS directory in PEASS-ng](https://github.com/peass-ng/PEASS-ng/tree/master/linPEAS) — PEASS-ng contributors. Accessed 2026-11-26.
- [Linux Smart Enumeration](https://github.com/diego-treitos/linux-smart-enumeration) — diego-treitos. Current master. Accessed 2026-11-26.
- [credentials(7) — Linux manual page](https://man7.org/linux/man-pages/man7/credentials.7.html) — Linux man-pages project. Accessed 2026-11-26.
- [NIST SP 800-115, Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. 2008. Accessed 2026-11-26.
- [MITRE ATT&CK, Privilege Escalation Tactic TA0004](https://attack.mitre.org/tactics/TA0004/) — MITRE. Updated 2026. Accessed 2026-11-26.
