---
title: Access and Impact Solution
aliases:
  - Access Impact Walkthrough
tags:
  - penetration-testing
  - solution
  - post-exploitation
  - impact
type: solution
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Solutions
difficulty: intermediate
---

# Access and Impact Solution

> [!info]+ Key idea
> This walkthrough documents what an already granted lab account can see and reach, separates access from impact, and stops before any credential use, escalation, or expansion.

> [!warning]+ Authorized labs only
> Perform every action in this note on personal virtual machines, isolated lab networks, CTF platforms, or systems with written permission. Technical reachability never equals authorization. Do not scan, exploit, or alter public systems or third-party infrastructure.

> [!note]+ Platform availability
> Verify availability, account rules, and licensing for every named tool or lab platform before use.

## Scenario Recap

This solution matches [[Access-Impact-Scenario]]. The learner connected to a Linux lab server with a provided account and had to describe demonstrated access and potential impact. The scenario prohibited credential harvesting, privilege escalation, persistence, log changes, and scanning other hosts.

The target is `192.168.56.50` with account `labuser`. The attacker workstation is `192.168.56.10`. A second lab server at `192.168.56.51` is in scope only for a single connectivity observation. Confirm isolation and snapshots before starting.

## Prerequisites and Lab Setup

You need an SSH client and the account supplied by the instructor. Do not record the password. If key based authentication is used, check the host key fingerprint with the instructor before accepting it. Record the session start time.

Read [[Access-Validation]], [[System-and-Environment-Identification]], [[Permission-and-Access-Analysis]], and [[Demonstrating-Access-vs-Impact]] before starting. The central rule is that demonstrating access is authorized but expanding access is not.

## Validation Approach

The method establishes context, reviews local exposure, observes reachability, and writes an impact statement. Every command is read only. The diagram shows the flow.

```mermaid
flowchart TD
  A["Establish user context"] --> B["Review local files read-only"]
  B --> C["Review network configuration"]
  C --> D["Connectivity check to .51"]
  D --> E["Write exposure and impact"]
  E --> F["Capture evidence and restore"]
```

Do not attempt to read another user's files. Do not use `sudo`. Do not scan ports on the second server.

## Step 1: Establish user context

### Why this step

Everything after this depends on knowing who you are. The `whoami`, `id`, and `hostname` commands print the effective user, identifiers, groups, and machine name. This proves the session is ordinary.

### Command

```bash
whoami
id
hostname
```

### Illustrative output (NOT_TESTED)

```text
labuser
uid=1001(labuser) gid=1001(labuser) groups=1001(labuser),1002(labstaff)
lab-target
```

### Interpretation

The session is an ordinary user with one supplementary group. Record the output. Any later claim about access must be limited to this context.

### Common errors and limits

If the identifier were zero, stop. The lab account would not be configured as intended.

## Step 2: Identify the environment

### Why this step

Operating system and kernel details help interpret later findings. These facts are available to any local user. Record them without probing deeper.

### Command

```bash
cat /etc/os-release | head -n 3
uname -a
```

### Illustrative output (NOT_TESTED)

```text
NAME="Lab Linux"
VERSION="1.0"
ID=lablinux
Linux lab-target 5.15.0-lab #1 SMP
```

### Interpretation

The host runs a lab Linux distribution. Record the release and kernel. These details support the report methodology section. Do not match them to exploits.

### Common errors and limits

A version string is a clue, not a finding. Do not search for exploits during a post exploitation impact exercise.

## Step 3: Review local files read-only

### Why this step

File permissions show what this account can read. The `find` command is bounded to the home directory and prints path, mode, and owner. This avoids reading unrelated system files.

### Command

```bash
find $HOME -maxdepth 2 -type f -printf "%p %m %u\n"
```

### Illustrative output (NOT_TESTED)

```text
/home/labuser/notes.txt 644 labuser
/home/labuser/config/settings.ini 644 labuser
```

### Interpretation

Mode 644 means owner read and write and read for group and others. In this lab the content is fictional. The exposure statement is that any local user can read these files. Do not test write access by creating a file.

### Common errors and limits

Do not read files owned by other users even if permissions allow. The letter limits review to the provided account's area.

## Step 4: Review network configuration

### Why this step

The routing table shows whether the host has a path outside the lab. This is a read only observation. It supports both the impact statement and the isolation check.

### Command

```bash
ip route
ip addr show | grep 'inet '
```

### Illustrative output (NOT_TESTED)

```text
default via 192.168.56.1 dev eth0
broadcast 192.168.56.255 dev eth0  scope link
src 192.168.56.50 dev eth0  scope link
```

### Interpretation

The host sits on the lab segment with a lab gateway. Confirm with the instructor that the gateway has no public uplink. Record the output and do not use the route to reach anything else.

### Common errors and limits

A default route is not proof of internet access. Verify isolation in the virtualization manager.

## Step 5: Perform the permitted connectivity check

### Why this step

The letter allows a single check to the second lab server. One ICMP echo request is enough to observe reachability. This is not a port scan and does not enumerate services.

### Command

```bash
ping -c 1 192.168.56.51
```

### Illustrative output (NOT_TESTED)

```text
PING 192.168.56.51 (192.168.56.51) 56(84) bytes of data.
64 bytes from 192.168.56.51: icmp_seq=1 ttl=64 time=0.3 ms
1 packets transmitted, 1 received
```

### Interpretation

The second server is reachable from the target. Record this as a network reachability observation. Do not follow up with a port scan or a login attempt. The check answers one question only.

### Common errors and limits

If the check fails, record the failure. A failed check is still evidence about reachability.

## Step 6: Write the impact statement

### Why this step

Impact is what an attacker could learn or do from the observed access. It is not a list of offensive next steps. Write separate paragraphs for demonstrated access and potential impact. This separation is the core of [[Demonstrating-Access-vs-Impact]].

### Command

```text
Written record created in the lab notebook
```

### Illustrative output (NOT_TESTED)

```text
Demonstrated access: SSH session as labuser on lab-target.
Potential impact: local configuration files are readable by any local user; the host can reach a second lab server.
Not performed: escalation, credential access, lateral movement, log changes.
```

### Interpretation

The statement is precise. It does not claim compromise or data theft. It names the exposure and the boundary that was respected. Reviewers can trace each sentence to a command output.

### Common errors and limits

Do not upgrade a reachability observation into a claim of lateral movement. Reachability is not access.

## Consolidated Command Reference

| Step | Command | Purpose | Evidence |
|---|---|---|---|
| 1 | `whoami`, `id`, `hostname` | Establish context | context.txt |
| 2 | `cat /etc/os-release` | Identify OS | os.txt |
| 3 | `find $HOME -maxdepth 2 ...` | Review files | files.txt |
| 4 | `ip route` | Review network | route.txt |
| 5 | `ping -c 1` | Connectivity check | reach.txt |
| 6 | written statement | Impact | impact.md |

Keep one evidence file per command. Write interpretation in a separate note.

## Findings and Severity

Write findings for exposure observations. A world readable configuration marker is information disclosure in a lab. A reachable internal host is reachability exposure. Each finding needs an asset, a precondition, an observation, an impact, an evidence reference, and a CVSS v4.0 Base vector if a concrete weakness exists.

State that no credential access or escalation occurred. Do not assign a score to the existence of the SSH session because that access was granted by the engagement.

## Evidence and Reporting

Capture each command output with `tee` into named files. Write interpretation notes with command, target, time, and meaning. The report contains scope, an access section, an exposure table, an impact section, findings, and limitations.

The limitations section states that no privilege was gained, no other account was used, no second host was scanned, and no log was altered. Read [[Impact-Assessment]] and [[Post-Exploitation-Reporting]].

## Remediation and Verification

For readable configuration files, recommend tightening permissions. Verify after remediation with the same `find` command and confirm the mode changed. For reachability, recommend a network policy if the path is not needed. Verify with the same single connectivity check.

Verification is read only and repeatable. Do not recommend a destructive action to prove a control.

## Cleanup

Exit the SSH session. The instructor restores the snapshot. Record snapshot name and time. Do not clear shell history or logs. Confirm the switch is internal only and write the cleanup note.

## Common Pitfalls

Trying `sudo` is the most serious mistake. Scanning the second server is the second. Treating reachability as lateral movement is the third. Writing an impact statement that reads like an attack plan is the fourth.

Learners also read files outside the account area. Stay in the provided account's home. Finally, some learners forget to state what was not done. That statement is required for an honest report.

## Discussion Questions

1. Why separate demonstrated access from potential impact?
2. What does mode 644 tell you about file exposure?
3. Why is a single ping check not a port scan?
4. How would the report change if the files contained real sensitive data?
5. Which defensive control would most reduce the exposure in this lab?

## Why the Method Works

A post exploitation impact assessment works because each observation narrows the next question. You start with an authorization boundary, then collect facts, then interpret those facts, and only then decide what to report. The target `192.168.56.50` is in a lab, so every fact you collect is reproducible. In a real engagement the same order protects the client from unnecessary traffic and protects you from claims you cannot support.

The first principle is that a tool output is not a conclusion. Nmap, a proxy, or a directory query returns data shaped by its own logic. A scanner may report a finding because a version string matched a rule. A proxy may show a request because the browser sent it. Your job is to state what the tool observed, compare it with a second source, and then decide whether a finding exists. This habit is the difference between a list of tool output and a professional assessment.

The second principle is that order creates evidence. User context defines what the session proves, a file listing shows exposure, a routing check shows reachability, and a single connectivity check answers one bounded question. When you follow that order, a reviewer can retrace your reasoning. When you skip a step, the report contains gaps that the reader must fill with assumptions. Assumptions are not evidence.

The third principle is that the smallest sufficient action is the best action. In the lab you can repeat a command, but in a real engagement every request creates logs and may affect service. A narrow query that answers the question is better than a broad sweep that produces noise. Prefer focused commands, record them precisely, and stop when the question is answered.

These three principles explain why this walkthrough uses native commands and read only checks. The lab is deliberately designed so you never need credential access, destructive payloads, or out of scope activity to reach a correct conclusion. If you feel that a step requires one of those, you have chosen the wrong method rather than found a necessary action.

## Command Flags in Detail

Before you run a command you should be able to explain every flag. The table below lists the flags used most often in this walkthrough. Keep a similar table in your own notebook and add a row for any new flag you use.

| Flag | Meaning and why it matters |
|---|---|
| `-printf` | Format find output with path, mode, and owner |
| `-maxdepth` | Bound the search to the home directory |
| `-c 1` | Send one echo request only |

Read the manual page for each tool before relying on its output. A flag that is harmless in one context can be intrusive in another. For example, a version probe sends extra packets and a broad port range increases scan time. In the lab these effects are small. On a production network they may matter.

Reachability is not lateral movement. A permission bit is not a demonstrated write. A version string is not a finding. A default route is not proof of internet access.

Another detail is output format. Tools change their output between releases. Record the tool version with every evidence set. If a reviewer runs a newer version and sees different formatting, the version record explains the difference. Never rewrite captured output to make it look cleaner. Put interpretation in a separate note instead.

Finally, remember that a command is evidence only when it is tied to a target and a time. Write the full command line, the target address, and the session time into the activity log. A command without those details cannot be reproduced by a reviewer.

## Troubleshooting and False Signals

Things will not always go as expected. The lab may be misconfigured, a service may be stopped, or a tool may return an unfamiliar error. The correct response is to record the observation and investigate within the activity list. Do not guess and do not broaden the scope.

If SSH refuses, confirm the account and the target address. If a file is missing, recheck the path. If a connectivity check fails, record the failure as evidence.

A false signal is a result that looks meaningful but is not. A repeated banner line is not two findings. A refused query is not an empty result. A service name from a port number is not proof of software. A default route is not proof of internet access. Each of these errors turns a careful assessment into a misleading report. When you see one of these patterns, write what actually happened instead of what you expected.

Another common source of error is state drift between sessions. If you split the assessment across two days, the lab may have been reset. Compare the current output with your earlier baseline before continuing. If they disagree, restore the documented snapshot and repeat the observation. Record that you did so.

When a command fails, capture the error. Do not suppress standard error in evidence files. An error message often explains the failure and becomes part of the interpretation. A clean looking evidence file that hides a failure is worse than a messy one that tells the truth.

## Defensive View and Retest

Every technique in this walkthrough has a defensive counterpart. Understanding that side helps you write recommendations that an administrator can actually apply.

Tighten file permissions, review group membership, and monitor connections from user sessions to internal hosts. Logging successful logons supports later investigation.

A good recommendation names three things. It names the affected asset, the change that removes the risk, and a read only check that proves the change worked. Without the asset the owner cannot find it. Without the change the note is advice rather than a task. Without the check nobody can verify completion.

The retest is a separate authorized activity. Even in a lab you should write a short retest note that lists the checks you will repeat. A retest uses the same harmless commands as the original assessment. It does not use new access or new payloads. After permissions change, the same find command should show the new mode. After a network policy is added, the same single check should fail.

The executive summary should not contain the retest details. It should say that remediation was recommended and that verification is planned. The technical appendix carries the exact checks. This separation keeps the summary readable for a manager while preserving detail for an engineer.

Finally, report limitations honestly. State what was not tested, which accounts were not used, and which settings could not be read. A short limitations section builds more trust than an aggressive claim that everything was checked.

## Evidence Quality Checklist

Before you finish, check the evidence set against this list. A reviewer will apply the same questions.

- Does every finding cite a raw file that exists in the evidence folder?
- Does every raw file name the target, the tool, and the topic?
- Does every interpretation note state the command, the target, and the time?
- Is there exactly one measured result per evidence file?
- Are tool versions recorded somewhere in the package?
- Are session values, tokens, and credential-like strings absent from the report?
- Is the activity log complete for the post exploitation impact work on `192.168.56.50`?
- Does the limitations section match what the evidence actually shows?

If any answer is no, fix the package before delivering the report. A single uncited claim can cause a reviewer to doubt the whole assessment. A small, clean evidence set is stronger than a large folder of unexplained output.

Keep the original captured files unchanged. If you need to annotate, write a separate interpretation note. If you need to redact a value, create a redacted copy and keep the original inside the lab. This preserves the chain of custody for the post exploitation impact observations.

## Worked Severity Example

Severity is where many learners overstate results. Use a fixed routine. First state the affected asset. Second state the precondition. Third state the observation. Fourth state the impact. Only then choose a CVSS v4.0 Base vector.

A readable configuration marker has a precondition of local access and an observation of mode 644. The impact is information disclosure. Do not assign severity to the granted session itself.

Remember the current CVSS v4.0 rules. Attack Requirements is a Base metric. User Interaction uses Passive or Active values. Scope is retired, and impact is split between the vulnerable system and subsequent systems. Do not reuse a vector from an older report without checking it against the current specification.

Write the justification in words next to the vector. A vector alone does not tell a reader why each metric was chosen. If a metric depends on a lab condition that would not exist in production, say so. Business context is separate from the technical score. A low severity finding on a critical business system may deserve earlier attention than a medium finding on an isolated test host.

This routine keeps the post exploitation impact findings proportional. It also makes them useful. An administrator can read the precondition and understand exactly when the issue matters. That is more valuable than a dramatic label with no supporting detail.

## Cross-References

- Matching scenario: [[Access-Impact-Scenario]]
- Method: [[Access-Validation]], [[Permission-and-Access-Analysis]], [[Impact-Assessment]]
- Safety: [[Demonstrating-Access-vs-Impact]], [[Cleanup-and-Restoration]]

## References

- [NIST Special Publication 800-115, Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) - NIST. 2008. Accessed 2026-11-26.
- [MITRE ATT&CK Framework](https://attack.mitre.org/) - MITRE. Accessed 2026-11-26.
- [CVSS v4.0 Specification](https://www.first.org/cvss/v4.0/) - FIRST. 2023. Accessed 2026-11-26.
- [Linux man-pages Project](https://www.kernel.org/doc/man-pages/) - Linux Kernel Organization. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/latest/) - OWASP. Accessed 2026-11-26.
