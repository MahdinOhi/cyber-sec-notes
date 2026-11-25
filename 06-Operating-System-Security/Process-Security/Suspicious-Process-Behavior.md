---
title: Suspicious Process Behavior
aliases:
  - Suspicious Process Behavior
tags:
  - operating-system-security
  - process-security
  - detection
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Suspicious Process Behavior

> [!info]+ Key idea
>
> Suspicious process behaviour is a deviation from what a program normally does. Detection compares process attributes and actions against a baseline, then combines several weak signals into a meaningful pattern.

## Introduction

A process name alone tells an analyst very little. A program called `powershell.exe` may be an administrator managing a system or an attacker running a script. The difference lies in behaviour: who launched it, what arguments it received, what it connected to, and what it changed.

This note explains how to think about process behaviour from a defensive point of view. It covers common suspicious patterns, the importance of baselines, correlation across event types, and the limits of behavioural rules. It avoids claiming that any single pattern is proof of malice. All examples are conceptual or use harmless lab activity.

Related notes cover [[Process-Tree-Analysis]], [[EDR-Telemetry]], [[Process-Masquerading]], and [[Suspicious-Process-Python]].

## Categories of Suspicious Behaviour

Behavioural signals fall into several categories.

Unusual creation context. A process starts from an unexpected parent, an unusual directory, or an unexpected user. A document viewer spawning a command shell is a classic example. See [[Parent-and-Child-Processes]].

Unusual command line. A system utility receives arguments that do not match its role. Encoded commands, long strings of obfuscated text, and references to remote addresses are common signs. See [[Windows-Process-PowerShell]].

Unexpected network activity. A process that normally never connects to the internet opens a connection to an unfamiliar destination. Network telemetry is often the clearest behavioural signal.

Unexpected filesystem changes. A process writes to a startup directory, a browser extension folder, or a system directory where it has no business writing. See [[Privilege-Escalation-Process]].

Process manipulation. A process opens handles to other processes, injects code, or modifies memory. See [[Process-Injection-Concepts]].

Timing and lifecycle anomalies. A process appears and disappears within seconds, runs at an unusual hour, or restarts repeatedly after termination. See [[Process-States-and-Lifecycle-OS]].

Credential and identity changes. A process enables a sensitive privilege, changes its token, or gains administrative integrity without an explanation. See [[Windows-Access-Tokens-Process]].

## Why Baselines Matter

A rule that flags every command shell is useless because administrators need command shells. A rule that flags a command shell launched by a document viewer is useful because that chain is rare in most environments. The quality of a behavioural rule depends on knowing what is normal for the environment.

Baselines should include:

- Which processes normally run on each role of machine.
- Which parents normally launch which children.
- Which command-line patterns are common for administrative tools.
- Which network destinations are expected for each application.
- Which directories each application writes to.

Build the baseline from clean systems and review it with the people who manage those systems. A baseline created without operational input often flags legitimate maintenance as suspicious.

> [!note]+
>
> A behavioural rule is a hypothesis about normality. It must be tested against clean traffic before deployment, just as any other detection logic.

## The Behaviour Correlation Diagram

```mermaid
flowchart TD
    A["Process creation event"] --> B["Command line"]
    A --> C["Parent and user"]
    B --> D["Behaviour score"]
    C --> D
    E["Network event"] --> D
    F["File event"] --> D
    G["Memory or handle event"] --> D
    D --> H["Below threshold"]
    D --> I["Above threshold"]
    I --> J["Alert with context"]
```

The diagram shows that several weak signals combine into one score. A single unusual field may not cross the threshold. Several together do. This is how modern detection reduces false positives while keeping sensitivity.

## Common Suspicious Patterns

Living off the land. An attacker uses trusted system tools such as PowerShell, `cmd.exe`, `wscript`, or `bash` instead of custom malware. The process name is legitimate; the arguments and sequence are not. Detection relies on command-line analysis and parentage. See the MITRE ATT&CK T1059 reference at the end of this note.

Encoded commands. A command line containing a long base64 string or a compressed payload is difficult for a human to read. That is precisely why attackers use it. Defenders can decode the string in a sandbox, but should never execute it.

Persistence actions. A process writes to a startup folder, registers a scheduled task, or creates a service. These are normal during software installation and suspicious at other times. Correlate with the installer context.

Discovery commands. A process enumerates users, groups, network shares, or running services in a short sequence. This often precedes lateral movement. A single query is harmless; a rapid sequence is a pattern.

Unusual parent for a network tool. A text editor or spreadsheet launching a tool that opens sockets is suspicious because those programs have no legitimate reason to do so.

Short-lived processes. Malware that starts a helper, performs one action, and exits may appear only briefly. Event logs are essential because a live process listing will miss it.

## Practical Inspection

Linux, list processes with command lines and parents:

```bash
ps -eo pid,ppid,user,lstart,args --sort=start_time | tail -30
```

`ps -eo` selects all processes with chosen columns. `lstart` shows the start time and `args` shows the full command line. Sorting by start time and taking the last thirty entries highlights recently started processes. The expected output is a table. No privilege is needed for your own processes; other users' command lines are usually visible.

Windows, list processes with command lines:

```powershell
Get-CimInstance Win32_Process |
    Select-Object ProcessId, ParentProcessId, Name, CommandLine |
    Format-Table -Wrap -AutoSize
```

This reads process data through Windows Management Instrumentation and prints command lines. The expected output is a table. Some entries may be empty for protected processes. See [[Windows-Process-PowerShell]].

To watch creation events on Linux with audit:

```bash
sudo auditctl -a always,exit -F arch=b64 -S execve
sudo ausearch -sc execve -i | tail -20
```

The first command installs a rule; the second shows interpreted records. Root privilege is required. Clean up the rule when finished.

## Detection Engineering Advice

Start with high-confidence patterns. A rare parent-child pair combined with a suspicious command line produces few false positives. Build outward to weaker signals as data quality improves.

Use severity tiers. A single weak signal should produce a low-priority record. A chain of several signals should produce an alert. This avoids alert fatigue.

Include context in the alert. An analyst needs the process name, path, hash, parent, user, command line, and related network or file events in one place. Sending only the rule name wastes analyst time.

Allow legitimate exceptions. Administrative scripts and deployment tools generate suspicious-looking behaviour. Tag them by signer or hash rather than by name so an attacker cannot reuse the exception.

Test after changes. Software updates and new deployment tools change behaviour. Review baselines on a fixed schedule.

## Mitigation

Mitigation reduces the chance that suspicious behaviour succeeds even if it starts.

Apply least privilege so a compromised process cannot reach sensitive resources. See [[Process-Permissions]].

Use application control to block unapproved executables. This stops many suspicious chains before they begin.

Restrict scripting where possible. Constrained language mode for PowerShell and script-block logging reduce the value of living-off-the-land techniques.

Segment networks so a process cannot reach every destination. Network controls complement process monitoring.

Keep endpoint agents tamper-resistant so an attacker cannot stop the telemetry source. See [[Protected-Processes]].

## Common Mistakes and Misconceptions

Suspicious is not malicious. Many legitimate actions look odd out of context. Corroborate before concluding.

A quiet process is not necessarily safe. An attacker can remain idle for a long time. Absence of alerts is not proof of absence of compromise.

CPU usage is a weak signal. A malicious process may use little CPU. Combine it with input and output and network activity. See [[Scheduling-OS]].

## Advanced Perspective

Modern detection platforms score behaviour using graphs rather than flat rules. Nodes represent processes, files, registry keys, and network destinations. Edges represent events. An analyst explores the graph around an alert and sees the whole sequence. This approach handles the fact that no single event is conclusive.

Machine learning is used to cluster rare behaviour, but it works best as a prioritisation tool rather than an automatic judge. A model trained on one environment often performs poorly in another. Rule-based logic remains useful for well-understood patterns.

The mains limitation is visibility. If telemetry does not include command lines, network destinations, or memory events, no amount of analytics recovers them. Collection design comes before detection design. See [[EDR-Telemetry]] and [[Process-Monitoring-Architecture]].

## Historical Background

Early anti-virus products relied on signatures: a known malicious file had a recognisable byte pattern. That worked while malware was static. Attackers responded with packers and generators that changed the bytes while keeping the behaviour. Defenders added heuristic analysis, which looked at what a program did rather than how it was written.

Endpoint detection products extended this to process behaviour across the whole machine. They collected creation events, command lines, module loads, network connections, and file changes, then correlated them. This shift made living-off-the-land techniques visible, because the tool was legitimate but the sequence was not.

Modern platforms add cloud correlation. A behaviour that is rare on one machine may be part of a campaign across many machines. Central analysis turns weak local signals into strong fleet-wide evidence.

## Common Mistakes and Misconceptions

A single suspicious field is not a conclusion. Administrative tools often have strange command lines. Combine fields before escalating.

A clean baseline today may be wrong tomorrow. Software updates and new tools change behaviour. Review baselines on a schedule.

An alert without context is hard to act on. Include the process, parent, user, command line, and related events in one record.

Silence is not safety. An attacker who stops activity after initial access may remain undetected for a long time. Combine behavioural alerts with periodic threat hunting.

## Additional Lab Exercise

In an isolated Windows virtual machine with Sysmon installed, perform harmless administrative actions: open PowerShell, list users, list network shares, and start Notepad. Record the events generated. Then act as an analyst: identify which events a detection rule would flag and what context would be needed to decide they are benign. Write a short rule description that would avoid flagging this activity while still catching a document viewer launching the same commands.

## Defensive Checklist

- Collect process creation with path, hash, parent, user, and command line.
- Collect network and file events tied to process identifiers.
- Build baselines with input from system owners.
- Score several weak signals rather than alerting on one.
- Include full context in every alert.
- Tag legitimate administrative tools by hash, not just name.
- Review baselines and exceptions after software changes.

## Behavioural Signals by Source

Different telemetry sources reveal different aspects of behaviour. Understanding the source helps an analyst judge reliability.

Process creation events give identity, parent, command line, and hash. They are high quality because the kernel records them at creation time and the data is hard for user code to alter afterward. This is the most reliable source for attribution.

Network events give destination addresses, ports, and timing. They are strong signals of intent but can be noisy in environments with many cloud services. Correlate with the process identifier so the connection is attributed correctly.

File events give paths and operations. They reveal persistence and data access. A file event without the responsible process identifier is much less useful, which is why endpoint agents include it.

Registry events on Windows reveal configuration changes and persistence. Many are legitimate, so context matters.

Memory and handle events reveal concealment techniques such as injection. They are the least noisy because few legitimate programs need them, but they require kernel-level collection.

## Scoring and Triage

A practical scoring scheme assigns weights to signals. A rare parent-child pair might score one point; an encoded command line two points; an outbound connection to an unknown destination two points; a write to a startup folder three points. An alert fires when the total crosses a threshold.

Weights should reflect the environment. In a development network, a compiler spawning many children is normal and should score zero. In an office, the same chain may be unusual. Store the scoring rules with the baseline they depend on, and review both together.

Triage should present the chain in time order. An analyst can then follow the story: what started, what it launched, what it connected to, and what it changed. A flat list of unrelated events forces the analyst to reconstruct the story manually and slows response.

## Working with Analysts

Detection rules are written for people. An alert that reaches an analyst with only a rule name forces them to gather context manually. Include the chain, the baseline comparison, and a suggested next step in the alert itself.

Collect feedback on false positives. When an analyst marks an alert as benign, record why. That feedback is the best source for improving baselines and weights. A rule that generates many benign alerts should be rewritten rather than suppressed globally.

Document the intent of each rule. A short description of what behaviour the rule targets and what legitimate activity it may catch helps the next person tune it. Rules without documentation become impossible to maintain.

## Defensive Checklist

- Verify that process creation telemetry includes command lines and hashes.
- Ensure network and file events carry a process identifier.
- Baseline each machine role with the people who manage it.
- Score combinations of weak signals rather than single fields.
- Present alerts with the full event chain in time order.
- Tag legitimate tools by hash and document the reason.
- Review exceptions and baselines when software changes.
- Hunt periodically for quiet compromises that produced no alert.

## Final Note on Scope

The exercises in this note use harmless administrative activity in an isolated virtual machine. The aim is to practise interpreting events, not to build evasion techniques. Keep all experiments inside a lab you control. Record what you observed and compare it with the baseline you built, since that comparison is the core skill of behavioural detection.

## Summary

Suspicious process behaviour is a deviation from an environment's baseline. Patterns include unusual parents, command lines, network connections, file writes, process manipulation, timing anomalies, and identity changes. Combine several weak signals into a scored alert and include full context. Build baselines with operational input, apply least privilege and application control, and keep agents tamper-resistant. Remember that suspicious is not the same as malicious, and that detection quality depends on collection quality.

## References

- [MITRE ATT&CK: T1059 Command and Scripting Interpreter](https://attack.mitre.org/techniques/T1059/) — MITRE. Accessed 2026-11-25.
- [MITRE ATT&CK: T1036 Masquerading](https://attack.mitre.org/techniques/T1036/) — MITRE. Accessed 2026-11-25.
- [Sysmon — Microsoft Learn](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) — Microsoft. Accessed 2026-11-25.
- [Get-CimInstance — Microsoft Learn](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-ciminstance) — Microsoft. Accessed 2026-11-25.
- [ps(1) — Linux manual page](https://man7.org/linux/man-pages/man1/ps.1.html) — Linux man-pages project. Accessed 2026-11-25.
- [auditctl(8) — Linux manual page](https://man7.org/linux/man-pages/man8/auditctl.8.html) — Linux man-pages project. Accessed 2026-11-25.
- [Windows Defender Application Control — Microsoft Learn](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/) — Microsoft. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5, SI-4 Information System Monitoring](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
