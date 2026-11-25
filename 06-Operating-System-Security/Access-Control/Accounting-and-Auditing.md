---
title: Accounting and Auditing
aliases:
  - Accounting and Auditing
  - Audit Logging
tags:
  - operating-system-security
  - access-control
  - auditing
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Accounting and Auditing

> [!info]+ Key idea
>
> Accounting records who did what and when, and auditing examines those records to find misuse or prove compliance. Without trustworthy logs, an access-control system cannot explain a breach or hold anyone accountable.

## Introduction and purpose

A decision to allow or deny is only half the story. A secure system also records the decision. Accounting, sometimes called auditing in operating system literature, is the generation of a reliable trail of security-relevant events. Auditing is the later examination of that trail. Together they turn access control from a silent mechanism into an accountable process.

Logs serve several goals. They help an administrator detect an attack in progress. They support investigation after an incident. They demonstrate compliance with regulations. They also deter misuse, because users know actions are recorded. Each goal places demands on the log: it must be complete, accurate, tamper-evident, and retained long enough.

> [!note]+ AAA revisited
>
> Authentication proves identity, authorization decides access, and accounting records the result. The three services are often deployed together but implemented separately. See [[Access-Control-Fundamentals]].

## Depth level 1: fundamentals

### What makes a good audit record

A useful record answers several questions: when the event happened, which user and process caused it, what object was involved, what operation was attempted, and what the outcome was. A record that omits the subject or the outcome is much less useful during an investigation.

### Events worth recording

Security-relevant events include logons and logoffs, failed access attempts, changes to accounts and groups, changes to permissions, use of elevated rights, starting and stopping of services, and changes to security policy. Successful privileged actions matter as much as failures because they show what an attacker achieved after guessing a password.

### Log integrity

If an attacker can edit the log, the log proves nothing. Systems protect logs through file permissions, append-only storage, cryptographic chaining, or forwarding to a separate server. The strongest designs send events to an external collector as soon as they occur so that a compromised host cannot rewrite history.

## Depth level 2: technical internals

### Linux audit subsystem

Linux includes an audit subsystem in the kernel. An administrator loads rules with `auditctl`, and the kernel emits records that the `auditd` daemon writes to disk. Rules can watch a file path, a system call, or a user. Each record carries fields such as the audit user ID (`auid`), the effective user ID (`uid`), the process ID, and the result of the operation. The `auid` preserves the original login identity even after a user switches accounts, which is essential for tracing who did what. See [[Process-Credentials-Linux]].

PAM also records authentication events through the system log. On many distributions these appear in `/var/log/auth.log` or `/var/log/secure`. The audit subsystem and the system log serve different purposes: audit records are structured and policy driven, while system logs are broader and human readable.

### Windows event logging

Windows records security events in the Security event log. Authentication events have well-known identifiers: 4624 for a successful logon and 4625 for a failed logon. Object access events, such as 4663, appear only when auditing is enabled on the object through its SACL. See [[SACL-and-Auditing]].

Sysmon, a Microsoft Sysinternals tool, adds detailed process, network, and file events. It writes to its own event log and is widely used for detection. PowerShell logging can record script blocks and module activity, which is important because attackers often use PowerShell to live off the land. See `06-Windows-Security/` in this vault.

### The audit pipeline

```mermaid
flowchart TD
    A["Security relevant event occurs"] --> B["Kernel or subsystem creates record"]
    B --> C["Local audit daemon or event log service receives record"]
    C --> D{"Forwarding configured"}
    D -->|Yes| E["Send to central collector"]
    D -->|No| F["Write to local log file"]
    E --> G["Index and retain"]
    F --> G
    G --> H["Analyst searches or alerts on record"]
```

The most important design choice is where the record is stored. A local log can be erased by an attacker with administrator rights. A forwarded copy on a separate system is much harder to destroy.

## Depth level 3: security analysis

### Threats to accounting

- Log tampering, where an attacker edits or deletes records to hide activity.
- Log flooding, where an attacker generates huge numbers of events to bury evidence or fill storage.
- Gaps in coverage, where security-relevant actions are not logged at all.
- Clock manipulation, where timestamps are changed to confuse timeline analysis.
- Credentialed noise, where legitimate administrative activity makes alerts hard to distinguish from attacks.

### Root causes of weak auditing

Weak auditing usually comes from default settings that log too little, from rules that were never updated when the system changed, or from logs that are collected but never reviewed. A log that nobody reads has no deterrent or detective value. Establish a review schedule and automate what can be automated.

### Detection value

Audit data is the raw material for detection rules. A rule may look for many failed logons followed by a success, a new privileged group member, or a process started from an unusual directory. The quality of the rule depends on the quality of the events. Test rules with simulated activity in a lab so you know they fire. See [[Access-Control-Auditing]].

### Privacy and scope

Collecting everything is not always appropriate. Logs may contain personal data. Define what is needed, restrict access to the log, and set a retention period that balances investigation needs against privacy. Document the policy so that users and administrators know the boundaries.

## Depth level 4: practical implementation

Use a disposable Linux lab and a Windows evaluation virtual machine. Querying logs is read-only.

### Linux audit queries

```bash
# Show the current audit rules
sudo auditctl -l

# Search audit records for a specific user
sudo ausearch -ua alice

# Produce a summary report of audit events
sudo aureport --summary
```

- `auditctl -l` lists loaded audit rules. The `-l` flag means list. It requires root rights because rules are kernel state.
- `ausearch -ua alice` searches records by audit user name. The `-ua` flag selects the audit user. Without a selector, it prints all recent records.
- `aureport --summary` produces aggregated counts by event type. The `--summary` flag keeps output short.

Expected output for `auditctl -l` is a list of rules or the message that no rules are loaded, which is common on a fresh lab machine. `ausearch` prints records in a field format such as `type=USER_AUTH msg=audit(...)`. Each field has a documented meaning. See the audit documentation for field definitions.

### Windows event queries

```powershell
# Show recent failed logon events
Get-WinEvent -FilterHashtable @{ LogName = 'Security'; Id = 4625 } -MaxEvents 5

# Export a copy of the Security log for offline analysis
wevtutil epl Security C:\Lab\Security.evtx
```

- `Get-WinEvent` reads event logs. The hash table selects the Security log and event ID 4625. `-MaxEvents 5` limits the result.
- `wevtutil epl` exports a log. The first argument is the log name and the second is the destination path. This command requires administrator rights.

Expected output from `Get-WinEvent` is a table with a time, ID, and provider. Reading the Security log may be denied for a normal user; use an elevated shell inside your lab. The exported file can be opened in Event Viewer on another machine, which is useful for analysis without touching the original.

## Depth level 5: advanced topics

### Centralised logging and SIEM

A security information and event management system collects logs from many hosts, normalises them, and applies correlation rules. Correlation connects events across systems, such as a logon on one host followed by a file access on another. The challenge is volume and clock accuracy. Synchronise clocks with a reliable time source so that timelines are trustworthy.

### Tamper-evident logging

Advanced systems use hash chains: each log record includes a hash of the previous record. Changing an old record breaks the chain. More elaborate designs use digital signatures or append-only storage in trusted hardware. These measures do not prevent deletion of the whole log, so forwarding remains essential.

### Audit performance

Detailed auditing costs CPU and disk space. Auditing every file read on a busy server can flood storage and slow the system. Choose rules that capture security-relevant changes rather than everything. Test the volume in a lab before enabling a rule in production. Linux and Windows both allow filtering by user or object to keep volume manageable.

### Compliance frameworks

Standards such as NIST SP 800-53 require audit records, protection of log data, and review. CIS benchmarks give concrete settings for Linux and Windows. Mapping your rules to a framework helps demonstrate compliance and reveals gaps. See `12-Security-Standards-and-Frameworks/` in this vault.

## Audit sources compared

Different log sources answer different questions. A complete investigation often needs several of them together.

| Source | Platform | Best for | Gap |
|---|---|---|---|
| Kernel audit subsystem | Linux | System calls, file access, policy changes | Requires rule configuration |
| PAM and auth logs | Linux | Logons and authentication failures | Limited object-level detail |
| Security event log | Windows | Logons, account changes, object access | Object access needs SACL rules |
| Sysmon | Windows | Process creation, network, file activity | Must be installed and configured |
| PowerShell logs | Windows | Script content and command activity | Can be disabled by an attacker |
| Application logs | Both | Business-level actions | Trust depends on the application |

Treat each source as one view of the event, not the whole truth. Correlating them gives a fuller picture. For example, a Windows Security log entry for a logon combined with a Sysmon process event shows not only that a user signed in but which program they started.

## Log formats and parsing

Linux audit records use a key-value format, for example `type=SYSCALL msg=audit(1234.567:89) uid=1000 auid=1000 exe=/usr/bin/cat`. Each field has a documented meaning. The `msg` field contains a timestamp and a serial number. Windows events are structured records with an integer ID, a provider name, and named properties. Tools such as `Get-WinEvent` expose those properties as objects, which makes filtering straightforward.

Parsing matters because a human cannot scan millions of lines. Convert logs into a structured form, normalise timestamps to a single time zone, and keep a consistent field vocabulary. A common mistake is to rely on a raw text search that misses records with a slightly different wording.

## Retention and legal considerations

How long logs are kept depends on regulation, incident response needs, and storage cost. Many frameworks suggest at least a year, with longer retention for security records. Define the period in policy and enforce it automatically. Protect archived logs with access controls and integrity checks. When an incident occurs, preserve a copy before anyone edits or clears the active log. Document the chain of custody if the record may be used in a legal proceeding.

## Building a minimal audit rule set

A small, focused rule set is more useful than a huge untested one. The following Linux example watches changes to the user database and records every use of the sudo command. Study each option before adapting it to a lab.

```bash
# Watch the password file for writes and attribute changes
sudo auditctl -w /etc/passwd -p wa -k identity_change

# Record all executions of sudo by attaching a rule to its path
sudo auditctl -w /usr/bin/sudo -p x -k sudo_use

# Show the rules you just loaded
sudo auditctl -l
```

- `-w /etc/passwd` adds a watch on that path.
- `-p wa` selects the permissions to watch: write and attribute change. Other letters are `r` for read and `x` for execute.
- `-k identity_change` attaches a label, called a key, so you can find the records later with `ausearch -k identity_change`.
- The second rule watches `sudo` for execution with `-p x`.

Expected output of `auditctl -l` is the two rules in a readable form. Running `sudo auditctl -w` requires root rights. Rules loaded this way disappear at reboot; to make them permanent, place them in `/etc/audit/rules.d/`. Test in a lab first, because an overly broad watch can fill the disk quickly. See the audit documentation for the full option list and [[Access-Control-Auditing]] for an audit workflow.

## Worked example: investigating a logon burst

Imagine an alert reports many failed logons on a lab server. A structured approach avoids jumping to conclusions.

1. Establish the time window. Convert the alert timestamps to a single time zone and note the exact start and end.
2. Count the failures by account. On Windows, filter Security event ID 4625 and group by the target user name. On Linux, use `ausearch` or the auth log and count user names.
3. Identify the source. Record the source network address or terminal for each failure. Many failures from one address suggest guessing; failures spread across many addresses may be a misconfigured client.
4. Look for a success. Search for event ID 4624 or a successful authentication record from the same source after the failures. A success after a burst is a strong sign that a password was guessed.
5. Trace what followed. Check process creation, new group memberships, and access to sensitive files from that account in the following hours.
6. Preserve evidence. Export the relevant logs to a secure location before making changes to the host.

Each step produces a record in your investigation notes. The value of accounting is that it turns a vague suspicion into a sequence you can verify. Without the records, the best you can do is guess.

## Threat model in detail

Understanding how logs are attacked helps you design better controls. Consider each threat and its countermeasure.

Log tampering is the direct attack. An administrator can usually edit or delete local logs because they control the machine. The countermeasure is to forward records to a collector on another system as soon as they are produced, and to restrict who can access the collector. Cryptographic chaining detects edits to archived records, but only if the verifier holds an independent copy of the chain.

Log flooding aims to exhaust storage or hide a meaningful event in noise. An attacker generates far more events than expected. The countermeasure is rate limiting at the source, sufficient storage, and alerts based on patterns rather than single records. Monitor disk use on log servers and alert when it rises quickly.

Gaps in coverage are silent failures. A rule was never written, was removed during troubleshooting, or does not apply to a new subsystem. The countermeasure is a documented baseline of required events and a periodic test that deliberately generates each event and confirms it appears. A rule that is not tested is only a hope.

Clock manipulation undermines timelines. If one host's clock is wrong, events appear out of order and correlation fails. Synchronise all hosts to a reliable time source and record the time zone in each log entry. Preserve the original timestamps during export.

Noise from legitimate administration makes detection hard. A busy administrator generates many privileged events. The countermeasure is to correlate with change records so that expected work is distinguished from unexpected work. This is why change management and logging reinforce each other.

## Common mistakes and misconceptions

- Logging only failures and missing successful privileged actions.
- Keeping logs only on the machine an attacker can compromise.
- Collecting logs without ever reviewing them.
- Assuming timestamps agree across systems when clocks were never synchronised.

## Summary

Accounting records security events; auditing examines them. Linux uses the kernel audit subsystem and `auditd`; Windows uses the Security event log and optionally Sysmon. Records must include subject, object, operation, and outcome. Forward logs to a separate collector, tune rules to limit volume, and review them regularly. A record that is complete but never examined protects nobody, so tie every rule to a person or an automated alert that will actually act on it.

## References

- [Linux audit documentation](https://www.kernel.org/doc/html/latest/admin-guide/audit.html) — Linux Kernel Organization. Accessed 2026-11-25.
- [auditctl(8) — Linux manual page](https://man7.org/linux/man-pages/man8/auditctl.8.html) — Linux man-pages project. Accessed 2026-11-25.
- [Microsoft Learn: Windows event logs](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/wevtutil) — Microsoft. Accessed 2026-11-25.
- [Microsoft Learn: Sysmon](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) — Microsoft. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5, AU family](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
- [[SACL-and-Auditing]]
