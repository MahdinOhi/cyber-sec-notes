---
title: Administrative Session Logging
module: Identity and Access Management
category: Privileged Access Management
difficulty: advanced
tags:
  - privileged-access-management
  - logging
  - session-recording
  - audit
  - implementation
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - Microsoft Learn
  - NIST
  - CISA
---

# Administrative Session Logging

> [!info]+ Key idea
>
> Administrative session logging records what privileged users do, not merely that they signed in. Complete logs provide accountability, support investigations, and deter misuse. The key design rule is that the log must be beyond the control of the administrator being recorded.

> [!warning]+ Authorized practice only
>
> All examples use local lab hosts and synthetic accounts such as `alice` and `lab_admin`. Do not record real user sessions or capture sensitive data without a lawful basis and organizational approval.

## Introduction

Authentication logs answer "who signed in". They do not answer "what did they change". For privileged access, the second question matters more. A domain administrator can create accounts, change permissions, and disable controls. If only sign-in events are recorded, an investigator cannot reconstruct the damage.

Administrative session logging closes that gap. It captures commands, process activity, and in some cases a full session recording. It supports three goals:

- Accountability: privileged users know their actions are recorded.
- Detection: unusual commands can trigger alerts.
- Investigation: after an incident, investigators can reconstruct what happened.

This note covers what to log, where to store it, implementation on Linux and Windows, session recording, and privacy considerations. Related controls are in [[25-Command-Auditing|Command Auditing]], [[11-Session-Recording|Session Recording]], and [[19-Session-Establishment-and-Monitoring|Session Establishment and Monitoring]].

## What to Log

A useful administrative log records:

- Identity: who performed the action, including the original user and any account they switched to.
- Time: synchronized timestamps with a consistent time zone.
- Host: the source and target systems.
- Action: the command or operation executed.
- Outcome: success or failure, and any resulting object changes.
- Context: session identifier, process identifier, and parent process.

Command text can contain secrets. Logging must redact passwords, tokens, and keys before storage. This is a security requirement, not an afterthought.

```mermaid
flowchart TD
  A["Privileged action occurs"] --> B["Local logging agent captures event"]
  B --> C["Redact secrets from command text"]
  C --> D["Forward to central collector"]
  D --> E["Store in write-once or restricted store"]
  E --> F["Alert on suspicious patterns"]
  E --> G["Investigator queries history"]
```

The diagram shows two important steps. Redaction happens before storage, and forwarding happens quickly so the local attacker cannot delete evidence. The central store must be write-once or otherwise protected from modification by the administrators being logged.

## Architecture

### Local Collection

- Linux: auditd, shell history with timestamps, sudo logs, and systemd journal.
- Windows: Security event log, PowerShell transcription, Sysmon, and enhanced auditing.

### Central Collection

Forward events to a SIEM or log platform. Use a dedicated service account with only the rights needed to write logs. Do not let Tier 0 administrators edit the log store from their daily accounts.

### Retention

Define retention by policy and compliance needs. Longer retention costs more but may be required for investigations. Synchronize time with a reliable source so events from different systems can be correlated.

## Linux Implementation

### sudo Logging

sudo logs every invocation by default through syslog or journald. See [[35-Linux-Sudo-Configuration|Linux Sudo Configuration]] for configuration. Add `log_host`, `log_year`, and `loglinelen=0` to improve records. For full input and output capture, enable I/O logging through `sudo_logsrvd` or the `log_input` and `log_output` defaults, after testing in a lab.

```bash
# Purpose: display recent sudo events from the journal.
# Prerequisites: systemd journal on a lab host.
# Security: read-only; no secrets in output unless sudo logged them.
journalctl -t sudo --since "yesterday" --no-pager
```

Explanation: the command filters journal entries tagged sudo. Expected output is a list of invocations with user, command, and time. Limitations: systems without systemd need syslog files. Code validation: `NOT_TESTED`.

### auditd Rules

auditd records system calls. A simple lab rule watches changes to the sudoers directory.

```text
# /etc/audit/rules.d/lab_admin.rules
-w /etc/sudoers.d -p wa -k lab_sudoers_change
```

Explanation: `-w` sets a watch on the directory, `-p wa` watches writes and attribute changes, and `-k` assigns a key for searching. Expected result: changes to the directory produce audit events tagged with that key. Apply with `augenrules --load` and verify with `ausearch -k lab_sudoers_change`. Limitations: rules must be tuned to avoid high volume. Code validation: `NOT_TESTED`.

### Shell History with Timestamps

```bash
# Purpose: enable timestamped shell history for lab admin accounts.
# Prerequisites: bash on a lab host.
# Security: history can contain sensitive commands; protect file permissions.
export HISTTIMEFORMAT='%F %T '
export HISTSIZE=10000
export HISTFILESIZE=20000
```

Explanation: `HISTTIMEFORMAT` adds dates and times to history entries. The size variables increase retention. Expected result: `history` shows timestamps. Limitations: history is user-controlled and can be edited or disabled by a compromised user, so it is a supplement, not a primary control. Code validation: `NOT_TESTED`.

## Windows Implementation

### PowerShell Transcription

PowerShell transcription records all input and output of a session to a file. Enable it through Group Policy for administrative accounts in a lab.

```powershell
# Purpose: start a transcript for an administrative lab session.
# Prerequisites: PowerShell on a lab host; writable transcript path.
# Security: transcripts may capture secrets; store them with restricted access.
Start-Transcript -Path "C:\LabLogs\transcript_$(Get-Date -Format yyyyMMdd_HHmmss).txt"
Get-Date
Stop-Transcript
```

Explanation: `Start-Transcript` begins recording to a timestamped file. The `Get-Date` line is a sample command. `Stop-Transcript` ends recording. Expected output is a message confirming the transcript path and a stop message. Common errors include a path that does not exist or insufficient rights. Security consideration: protect the transcript directory so recorded users cannot edit it. Code validation: `NOT_TESTED`.

### Advanced Audit Policy

Enable these audit subcategories through Group Policy in a lab:

- Audit account management, to record account and group changes.
- Audit logon and logoff, to record sessions.
- Audit process creation, to record commands.
- Audit directory service access, to record object changes.

Enable Sysmon with a configuration that records process creation, process access, and network connections. Forward the Sysmon channel to the central collector. See [[25-Command-Auditing|Command Auditing]] for event analysis examples.

### Event Forwarding

Use Windows Event Forwarding or an agent to send events to a collector. Configure the collector so the source administrators cannot stop forwarding without generating an alert. A stopped forwarder is itself an indicator of compromise.

## Session Recording

Session recording captures a full view of an administrative session, including screen output. It is stronger than command logging because it shows what the user saw and did.

Recording is typically done through a privileged access gateway or a session manager. See [[10-Session-Manager|Session Manager]], [[11-Session-Recording|Session Recording]], and [[12-Privileged-Access-Gateway|Privileged Access Gateway]].

Considerations:

- Recordings can be large. Plan storage and retention.
- Recordings may contain sensitive data displayed on screen. Restrict access to the recordings.
- Recording can affect performance. Test in a lab.
- Notify users according to policy and law.

## Detection Examples

### Example: Alerting on Account Creation

This Splunk-style search looks for security event 4720, which records account creation. It is illustrative and uses no real data.

```text
index=windows EventCode=4720
| where TargetUserName NOT IN ("lab_provisioning")
| stats count by SubjectUserName, TargetUserName
```

Explanation: the search filters account creation events and excludes an approved lab provisioning account. It counts creations by actor and new account. Expected output is a short table for review. Limitations: legitimate onboarding produces these events; correlate with change records. Code validation: `NOT_TESTED`.

### Example: Correlating sudo with Subsequent Changes

```text
sudo command executed by lab_admin on host H
  within 5 minutes of
group membership change on host H
```

Explanation: this is a rule concept rather than executable code. It links a privileged command to a subsequent change on the same host. Expected result is a short list of correlated events. Limitations: timing windows need tuning. Code validation: `NOT_TESTED`.

## Privacy and Legal Considerations

Session logging can capture personal data and secrets. Before enabling it:

- Define the purpose and scope in policy.
- Notify affected users where required.
- Restrict access to logs and recordings.
- Redact secrets before storage.
- Set a retention period and delete data after it expires.
- Involve legal and human resources where workplace monitoring rules apply.

> [!important]+ Log what is needed
>
> Collecting everything is not a strategy. Excessive collection raises privacy risk and storage cost without improving detection. Define the questions the log must answer, then collect the minimum data that answers them.

## Common Mistakes and Misconceptions

- Logging only sign-in events and calling it session logging.
- Storing logs on the same host the administrator controls.
- Forgetting to redact secrets from command text.
- Allowing recorded users to delete their own transcripts.
- Never testing that forwarding works.
- Treating shell history as authoritative evidence. It is user-controlled.

## Relationship to Other Controls

This note implements command auditing in [[25-Command-Auditing|Command Auditing]] and session recording in [[11-Session-Recording|Session Recording]]. It depends on session establishment controls in [[19-Session-Establishment-and-Monitoring|Session Establishment and Monitoring]] and gateway controls in [[12-Privileged-Access-Gateway|Privileged Access Gateway]]. sudo logging is configured in [[35-Linux-Sudo-Configuration|Linux Sudo Configuration]] and Windows account controls in [[36-Windows-Privileged-Account-Management|Windows Privileged Account Management]]. The lab is [[Admin-Session-Logging-Lab|Admin Session Logging Lab]].

## A Log Data Model

A consistent data model makes logs useful across platforms. Every privileged action record should carry a time, an actor, a target, an action, an outcome, a source, and a session identifier. The actor should distinguish the original user from any account they switched to. The target should identify the object or system changed. The action should describe what was attempted. The outcome should state success or failure. The source should include the host and address. The session identifier links related events.

When this model is consistent, an analyst can query across Linux and Windows without learning two different schemas. A SIEM can normalize events into this shape. When the model is inconsistent, correlation becomes manual and slow.

Add context where available: the process that performed the action, its parent process, and the command line. This is what lets you distinguish a legitimate administrative tool from an unusual script. Be careful to redact secrets from command lines before storage.

## Linux Logging Sources Compared

Linux offers several sources with different strengths. The systemd journal collects messages from services, including sudo. It is easy to query with `journalctl`. Syslog files such as `/var/log/auth.log` provide similar information on systems without systemd. auditd records kernel-level events and is good for watching files and system calls. Shell history is convenient but user-controlled, so it is a supplement rather than evidence.

Use sudo logs for attribution of elevated commands. Use auditd watches for changes to sensitive configuration files. Use process telemetry from an endpoint agent for behavior that neither sudo nor auditd describes well. Combine the sources by timestamp and host.

The limitation of sudo logs is that they record the requested command, not everything the command did. The limitation of auditd is volume and complexity. The limitation of shell history is that a compromised user can edit it. Understanding these limits prevents over-reliance on one source.

## Windows Logging Sources Compared

Windows security events cover logons, account management, and process creation when auditing is enabled. Event 4624 records logons, 4720 records account creation, and 4732 records security-enabled group membership changes. Enable the corresponding audit subcategories through policy; without them, the events do not exist.

Sysmon adds process creation, process access, and network connection events with more detail than the default security log. PowerShell transcription captures the full text of a PowerShell session, including output. Script block logging records the content of PowerShell scripts that run.

Use security events for the broad timeline, Sysmon for process behavior, and transcripts for the detail of administrative sessions. Forward all three. Do not rely on transcripts alone, because they depend on PowerShell being used and correctly configured.

## Central Collector Design

The collector is the trust boundary for logging. Administrators who are being recorded must not be able to delete or modify the records. Use a dedicated service account to forward events. Store records in an append-only or write-once store where policy allows. Restrict read access to the security team and to authorized investigators.

Design for loss. If a host stops forwarding, the collector should alert. A stopped forwarder is a high-priority indicator because an attacker may disable logging before acting. Monitor the last event time per host and alert when it exceeds an expected interval.

Synchronize time across all hosts. Events from different systems can be correlated only if their timestamps are comparable. Use a reliable time source and record the time zone in the log format.

## Redaction Patterns

Logs can become a leak source. Command lines may contain passwords passed as arguments. Transcripts may display tokens. Application output may print connection strings. Redact these values before storage.

Build a set of patterns for known secret formats and for assignment syntax such as `password=` or `token=`. Replace matched values with a marker. Review a sample of logs after enabling redaction to confirm that secrets are gone and that useful context remains. Over-redaction can make logs useless; under-redaction creates a new exposure.

Avoid logging secrets in the first place. Design commands and scripts to read secrets from a vault at runtime rather than accepting them as arguments. This removes the value from the log before redaction is needed.

## Retention and Legal Considerations

Retention is a balance. Longer retention supports investigations of slow attacks but costs storage and increases privacy exposure. Define retention by policy and by applicable law. Apply the same period to all related sources so an investigator can find a complete timeline.

Notify users according to policy before enabling recording. Define who may access recordings and under what conditions. Keep an access log for the log store itself, because an investigator who views a recording is also performing a sensitive action. Delete recordings at the end of retention.

## Detection Engineering Examples

Build detections that combine sources. A sudo command that changes user accounts followed by a new account appearing is stronger than either event alone. A PowerShell script block containing an encoded command followed by a network connection from that process is suspicious. A logon by a privileged account from a workstation that never hosts that account is suspicious even without a second signal.

Write each detection with a clear purpose, a data requirement, a tuning note, and a response action. Test it with a controlled lab exercise. Record false positives and tune. A rule with no documented response is noise.

## Measuring Coverage

Measure whether logging reaches the systems that matter. Track the percentage of Tier 0, Tier 1, and Tier 2 hosts forwarding events. Track the percentage of administrative accounts with behavior baselines. Track the median time from event generation to availability in the SIEM. Track the number of detection rules tested in the last quarter.

These metrics reveal gaps. A high percentage for Tier 2 and a low percentage for Tier 0 is a serious inversion because Tier 0 hosts hold the most valuable credentials. Fix coverage before adding more rules.

## Extended Discussion

Logging programs fail in predictable ways. The first failure is collection without forwarding. Events exist on the host but are lost when the host is compromised or repaired. The second failure is forwarding without alerting. Records arrive but nobody looks at them until an incident is already over. The third failure is alerting without response. A rule fires, but no one owns the alert. A useful program addresses all three.

Consider the question of what to record. More data is not automatically better. A log that contains every command but no identity context is hard to use. A log that contains identity, time, host, action, and outcome answers most investigation questions. Add process and parent process when you can, because these distinguish a tool from an unknown script. Redact secrets before storage so the log does not become a new exposure.

Consider retention again in the context of slow attacks. An attacker may dwell for weeks before acting. If logs are kept for only a few days, the early stages are gone. Choose retention based on how far back an investigation may need to look, balanced against privacy and cost. Apply the same period to related sources so a timeline can be reconstructed.

Consider the integrity of the log store. Administrators who are recorded must not be able to edit the records. Use a dedicated forwarding identity, restrict write access, and alert on gaps. If the platform supports write-once storage, use it. An attacker who disables forwarding often does so before the visible action, so a gap is a valuable lead.

Consider cross-platform correlation. A single incident may touch a Linux host, a Windows server, and a cloud console. A normalized data model lets an analyst follow the timeline. Without it, the analyst must learn three query languages under pressure. Define the model before deploying collectors.

Consider testing. Generate a known privileged action in the lab and confirm it appears in the collector within the expected time. Then disable forwarding and confirm that an alert fires. A logging program that has never been tested is a collection of assumptions.

## Extended Lab Scenario

Add a second synthetic user in the lab and have that user run a denied sudo command. Compare the journal entry with the successful entry from the first user. Note which fields differ. Then create a transcript on the Windows host that includes a command with a placeholder secret value such as `EXAMPLE_ONLY`, and confirm that the value appears in the transcript. Discuss how a real secret would be exposed and what redaction would be needed.

Export a few journal lines to a text file and run the Python analyzer. Change one command name and run it again. Observe how the ranking changes. This practice makes the analyst comfortable with turning raw logs into a summary.

Finally, write a one-page detection specification with the following fields: name, purpose, data sources, condition, window, false positive note, and response action. Use the privileged-command-followed-by-account-creation idea. This is the bridge between collecting logs and using them.


## Final Review Points

A logging program answers questions after an incident. The questions are predictable: who elevated, what did they run, what changed, and where did it happen. Design the collection around those questions and avoid collecting data that does not help answer them. Every extra field is a storage cost and a potential privacy exposure.

Three properties make logs useful: attribution to an individual rather than a shared account, durability in a store the subject cannot edit, and synchronized time so events from different systems can be ordered. If any of these is missing, an investigation becomes an exercise in inference rather than evidence.

Redaction belongs in the design, not in a later cleanup. Command lines and transcripts can contain passwords and tokens. Prefer designs where secrets are never passed as arguments. Where that is not possible, redact before storage and verify the result by reading a sample.

Test the program end to end. Generate a known action, confirm it reaches the collector, disable forwarding and confirm an alert, then restore it. Review coverage by tier before adding more rules, because missing Tier 0 telemetry is a greater gap than a missing correlation rule.


A final lab hint: compare the timestamp on a sudo journal entry with the timestamp on the corresponding Windows transcript or security event after you synchronize the two lab hosts. If they differ, work out why before you trust any cross-platform correlation. Clock drift is a small detail that can mislead an investigation completely, because an event order that appears obvious may be wrong. Record the offset you observe and the method you used to correct it. This practice belongs in every logging program, and it is much easier to learn on two disposable lab hosts than during a real incident when the timeline matters.

Consider the difference between evidence and noise one final time. A log entry becomes evidence when it can answer a question that matters. Ask what question each collected source answers before you add it. Sudo logs answer which elevated command ran. Auditd watches answer whether a protected file changed. Transcripts answer what an administrator saw and typed. Security events answer which accounts and groups changed. When a source answers no clear question, it is probably noise. Reduce it or remove it. When two sources answer the same question with different fidelity, keep the more reliable one as primary and the other as corroboration. This habit keeps a logging program manageable and makes an investigation faster, because the analyst knows which source to query first for each question.

## Summary

Administrative session logging records privileged actions with identity, time, host, command, and outcome. Collect locally, redact secrets, forward to a protected central store, and alert on suspicious patterns. Use sudo logs and auditd on Linux, and Security events, PowerShell transcription, and Sysmon on Windows. Recordings add fidelity but require careful privacy handling.

## References

- [NIST SP 800-53 Rev. 5: AU-3 Content of Audit Records](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — NIST. Accessed 2026-11-27.
- [Microsoft: Audit policy recommendations](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/audit-policy-recommendations) — Microsoft. Accessed 2026-11-27.
- [Microsoft: PowerShell transcription](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_transcripts) — Microsoft. Accessed 2026-11-27.
- [Microsoft: Sysmon](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) — Microsoft. Accessed 2026-11-27.
- [Linux auditd documentation](https://man7.org/linux/man-pages/man8/auditd.8.html) — Linux man-pages project. Accessed 2026-11-27.
- [CISA: Secure by Design guidance](https://www.cisa.gov/securebydesign) — CISA. Accessed 2026-11-27.
