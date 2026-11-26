---
title: SMB Enumeration Solution
aliases:
  - SMB Enumeration Walkthrough
tags:
  - penetration-testing
  - solution
  - enumeration
  - smb
type: solution
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Solutions
difficulty: intermediate
---

# SMB Enumeration Solution

> [!info]+ Key idea
> This walkthrough shows how to enumerate SMB in an authorized lab, interpret share and user output, and separate confirmed facts from null-session noise.

> [!warning]+ Authorized labs only
> Perform every action in this note on personal virtual machines, isolated lab networks, CTF platforms, or systems with written permission. Technical reachability never equals authorization. Do not scan, exploit, or alter public systems or third-party infrastructure.

> [!note]+ Platform availability
> Verify availability, account rules, and licensing for every named tool or lab platform before use.

## Scenario Recap

This solution matches [[SMB-Enumeration-Scenario]]. The learner had to enumerate SMB services on lab hosts with written authorization. The scenario asked for port confirmation, share listing, null session checks, and a service inventory. It did not ask for exploitation or credential use. Read the scenario before continuing because its scope governs every command here.

The lab uses `192.168.56.0/24`. The attacker workstation is `192.168.56.10`. The in-scope host is `192.168.56.30`. All other addresses are out of scope. Confirm isolation and record snapshot names before starting.

## Prerequisites and Lab Setup

You need Nmap, `smbclient`, and `enum4linux-ng` on the attacker workstation. Install them from official sources. Record versions with `nmap --version` and `smbclient --version`. Read the help for each tool. In particular, understand what `-L` does in `smbclient` and what `-N` does.

The `-L` flag lists shares on a host. The `-N` flag suppresses the password prompt, which produces a null session attempt. A null session is an unauthenticated connection. In a lab it is authorized by the letter. On a real network it would require explicit permission. Never use a guessed password.

Write the target address in the activity log and confirm it against the letter. A single host is easier to control than a range.

## Validation Approach

The walkthrough moves from port confirmation to share listing to detailed enumeration. Each step produces one kind of evidence. The diagram shows the sequence.

```mermaid
flowchart TD
  A["Confirm SMB port 445"] --> B["List shares with null session"]
  B --> C["Run enum4linux-ng all checks"]
  C --> D["Classify each result"]
  D --> E["Verify ambiguous lines"]
  E --> F["Write the service inventory"]
```

Classification is the key step. A result is confirmed, refused, or ambiguous. A refused result is not an empty directory. An ambiguous result is not a finding. Record all three categories in the notebook.

## Step 1: Confirm the SMB port

### Why this step

Before enumerating a protocol you must confirm the service is present. A port scan on port 445 gives a quick check. The `-sV` flag reads the banner. This avoids wasting time on a host that does not offer SMB.

### Command

```bash
nmap -sV -sT -p 139,445 192.168.56.30
```

### Illustrative output (NOT_TESTED)

```text
PORT    STATE SERVICE      VERSION
139/tcp open  netbios-ssn  Samba smbd
445/tcp open  microsoft-ds Samba smbd 4.x
```

### Interpretation

Both SMB related ports are open. The service strings identify a Samba implementation. Record the versions. If port 445 were closed and 139 open, SMB might still work over NetBIOS, so you would adjust the following commands. If both were filtered, stop enumeration and record the result.

### Common errors and limits

A version string from a banner can be changed. Treat it as a clue and verify with a second source when it matters.

## Step 2: List shares with a null session

### Why this step

A share list shows which resources the service exposes to an unauthenticated observer. The `-L` flag lists shares and `-N` suppresses the password prompt. This is a read only operation. It does not open or copy files.

### Command

```bash
smbclient -L //192.168.56.30 -N
```

### Illustrative output (NOT_TESTED)

```text
Sharename   Type      Comment
---------   ----      -------
labdata     Disk      Lab share
IPC$        IPC       IPC service
Anonymous login successful
```

### Interpretation

The output shows a disk share named labdata and the standard IPC share. The line about anonymous login confirms the null session worked. You can record the share list as confirmed. Do not connect to the share or list its files unless the letter allows it.

### Common errors and limits

If the command returns access denied, the null session failed. Record that as a hardening observation. A failure is not proof that no shares exist.

## Step 3: Run detailed enumeration

### Why this step

Detailed enumeration collects users, groups, and machine information in one pass. The `-A` flag in enum4linux-ng requests all checks that do not need credentials. The tool prints many sections, so redirect output to a file and search within it. This keeps the terminal readable and preserves the raw data.

### Command

```bash
enum4linux-ng -A 192.168.56.30 | tee enum4linux-labhost.txt
```

### Illustrative output (NOT_TESTED)

```text
[+] Server: LABHOST
[+] Share: labdata
[-] User list: Access denied
[+] Workgroup: LAB
```

### Interpretation

The output mixes successful and failed checks. The server name, share, and workgroup are confirmed. The user list failed. Record the failure as refused. Do not write that there are no users. The tool simply could not list them anonymously.

### Common errors and limits

Large output often contains repeated lines. Do not treat repetition as multiple findings. Record each unique piece of information once.

## Step 4: Classify every result

### Why this step

Classification turns raw output into usable facts. Use `grep` to find lines about users, shares, and groups in the saved file. Then write three lists in the notebook. This step prevents a refused check from being read as an empty result.

### Command

```bash
grep -i -E 'user|share|group|denied' enum4linux-labhost.txt
```

### Illustrative output (NOT_TESTED)

```text
[+] Share: labdata
[-] User list: Access denied
[+] Workgroup: LAB
```

### Interpretation

The filtered output matches the earlier interpretation. You can now mark share and workgroup as confirmed and user list as refused. Each line in your classification table should carry the tool name and the target address.

### Common errors and limits

Searching with broad terms can match comments and headers. Read each matched line in context before classifying it.

## Step 5: Verify a confirmed share independently

### Why this step

Independent verification raises confidence. If two tools show the same share, the observation is stable. A repeat of `smbclient -L` is enough. You do not need to connect to the share to verify its existence.

### Command

```bash
smbclient -L //192.168.56.30 -N 2>/dev/null | grep labdata
```

### Illustrative output (NOT_TESTED)

```text
labdata     Disk      Lab share
```

### Interpretation

The repeat confirms the share name. Record that the share was confirmed by two observations. The report can state the share exists and is visible anonymously. It cannot state what files are inside, because that was not observed.

### Common errors and limits

Do not use `2>/dev/null` to hide errors in evidence capture. It is used here only to keep the illustrative output clean. In your evidence, keep stderr so a reviewer can see failures.

## Consolidated Command Reference

| Step | Command | Purpose | Key flags |
|---|---|---|---|
| 1 | `nmap -sV -sT -p 139,445 <target>` | Confirm SMB | `-sV` version |
| 2 | `smbclient -L //<target> -N` | List shares anonymously | `-L` list, `-N` no password |
| 3 | `enum4linux-ng -A <target>` | Broad domain enumeration | `-A` all safe checks |
| 4 | `grep -i -E ... <file>` | Filter saved output | `-i` case insensitive |
| 5 | repeat `smbclient -L` | Verify a share | none |

Use this table in your notebook to check that every reported fact has a command behind it.

## Findings and Severity

SMB enumeration usually produces exposure findings. A share visible to an anonymous user is information disclosure. A null session that succeeds is a configuration weakness. A refused user list is a positive control and is not a finding.

Write each finding with an affected asset, a precondition, an observation, an impact, and an evidence reference. For a null session the precondition is network access to port 445. The impact is that share names are disclosed before authentication. If you assign a CVSS v4.0 Base vector, use current metric names and write a justification. Read [[CVSS-v4.0]] first.

## Evidence and Reporting

Capture output with `tee` into named files such as `smb-shares-labhost.txt`. Keep stderr in the file so failures are visible. Write an interpretation note that names the command, target, and time. Do not edit the raw file.

The report contains a scope section, a port table, a share table, and findings. The share table lists share name, type, visibility, and evidence file. State in limitations that no files were opened or copied and that no credential was used. This keeps the report inside the authorized activity.

## Remediation and Verification

For an anonymous share finding, recommend restricting share permissions and disabling null sessions where the platform supports it. Verify after remediation with the same `smbclient -L //<target> -N` command and confirm the share is no longer listed or the login is denied.

For a verbose banner, recommend hiding the version string. Verify with the same Nmap command. Keep verification read only and repeatable.

## Cleanup

Close SMB sessions and stop tools. The instructor restores the snapshot. Record the snapshot name and time. Do not clear logs. Confirm the lab switch is internal only and write the cleanup note.

## Common Pitfalls

Treating access denied as an empty result is the most common mistake. Guessing a password is the second and is prohibited. Reading files from a share without authorization is the third. Writing a finding from a single tool output is the fourth. Using broad grep patterns without reading context is the fifth.

Learners also forget to keep stderr in evidence, which hides the reason a check failed. Keep it.

## Discussion Questions

1. Why is a null session check done only with written permission?
2. What is the difference between a refused result and an empty result?
3. Why do you need two sources for a confirmed share?
4. How does a verbose SMB banner help an attacker and what is the proportional fix?
5. What would you do if the target exposed only port 139?

## Why the Method Works

A SMB enumeration assessment works because each observation narrows the next question. You start with an authorization boundary, then collect facts, then interpret those facts, and only then decide what to report. The target `192.168.56.30` is in a lab, so every fact you collect is reproducible. In a real engagement the same order protects the client from unnecessary traffic and protects you from claims you cannot support.

The first principle is that a tool output is not a conclusion. Nmap, a proxy, or a directory query returns data shaped by its own logic. A scanner may report a finding because a version string matched a rule. A proxy may show a request because the browser sent it. Your job is to state what the tool observed, compare it with a second source, and then decide whether a finding exists. This habit is the difference between a list of tool output and a professional assessment.

The second principle is that order creates evidence. Port confirmation proves SMB is present, a null session shows what is visible before authentication, and detailed enumeration adds machine and workgroup data. When you follow that order, a reviewer can retrace your reasoning. When you skip a step, the report contains gaps that the reader must fill with assumptions. Assumptions are not evidence.

The third principle is that the smallest sufficient action is the best action. In the lab you can repeat a command, but in a real engagement every request creates logs and may affect service. A narrow query that answers the question is better than a broad sweep that produces noise. Prefer focused commands, record them precisely, and stop when the question is answered.

These three principles explain why this walkthrough uses native commands and read only checks. The lab is deliberately designed so you never need credential access, destructive payloads, or out of scope activity to reach a correct conclusion. If you feel that a step requires one of those, you have chosen the wrong method rather than found a necessary action.

## Command Flags in Detail

Before you run a command you should be able to explain every flag. The table below lists the flags used most often in this walkthrough. Keep a similar table in your own notebook and add a row for any new flag you use.

| Flag | Meaning and why it matters |
|---|---|
| `-L` | List shares on a host |
| `-N` | Suppress the password prompt to attempt a null session |
| `-A` | Request all enumeration checks that need no credentials |
| `-i` | Case insensitive search in saved output |

Read the manual page for each tool before relying on its output. A flag that is harmless in one context can be intrusive in another. For example, a version probe sends extra packets and a broad port range increases scan time. In the lab these effects are small. On a production network they may matter.

A user list that returns access denied is a refusal, not an empty directory. A share named IPC$ is a standard administrative share and is not a finding by itself. Record each category separately.

Another detail is output format. Tools change their output between releases. Record the tool version with every evidence set. If a reviewer runs a newer version and sees different formatting, the version record explains the difference. Never rewrite captured output to make it look cleaner. Put interpretation in a separate note instead.

Finally, remember that a command is evidence only when it is tied to a target and a time. Write the full command line, the target address, and the session time into the activity log. A command without those details cannot be reproduced by a reviewer.

## Troubleshooting and False Signals

Things will not always go as expected. The lab may be misconfigured, a service may be stopped, or a tool may return an unfamiliar error. The correct response is to record the observation and investigate within the activity list. Do not guess and do not broaden the scope.

If the null session fails, record the error and continue with other checks. If the tool output is very long, save it to a file and search within it. If a machine name conflicts with DNS, record both values.

A false signal is a result that looks meaningful but is not. A repeated banner line is not two findings. A refused query is not an empty result. A service name from a port number is not proof of software. A default route is not proof of internet access. Each of these errors turns a careful assessment into a misleading report. When you see one of these patterns, write what actually happened instead of what you expected.

Another common source of error is state drift between sessions. If you split the assessment across two days, the lab may have been reset. Compare the current output with your earlier baseline before continuing. If they disagree, restore the documented snapshot and repeat the observation. Record that you did so.

When a command fails, capture the error. Do not suppress standard error in evidence files. An error message often explains the failure and becomes part of the interpretation. A clean looking evidence file that hides a failure is worse than a messy one that tells the truth.

## Defensive View and Retest

Every technique in this walkthrough has a defensive counterpart. Understanding that side helps you write recommendations that an administrator can actually apply.

Restricting anonymous access and removing unnecessary shares reduces exposure. Administrator logs can show repeated share enumeration attempts. A defender can compare share access records with the documented baseline.

A good recommendation names three things. It names the affected asset, the change that removes the risk, and a read only check that proves the change worked. Without the asset the owner cannot find it. Without the change the note is advice rather than a task. Without the check nobody can verify completion.

The retest is a separate authorized activity. Even in a lab you should write a short retest note that lists the checks you will repeat. A retest uses the same harmless commands as the original assessment. It does not use new access or new payloads. After a null session is disabled, the same smbclient command should return access denied. After a share is removed, the same listing should no longer show it.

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
- Is the activity log complete for the SMB enumeration work on `192.168.56.30`?
- Does the limitations section match what the evidence actually shows?

If any answer is no, fix the package before delivering the report. A single uncited claim can cause a reviewer to doubt the whole assessment. A small, clean evidence set is stronger than a large folder of unexplained output.

Keep the original captured files unchanged. If you need to annotate, write a separate interpretation note. If you need to redact a value, create a redacted copy and keep the original inside the lab. This preserves the chain of custody for the SMB enumeration observations.

## Worked Severity Example

Severity is where many learners overstate results. Use a fixed routine. First state the affected asset. Second state the precondition. Third state the observation. Fourth state the impact. Only then choose a CVSS v4.0 Base vector.

A share visible to an anonymous user has a precondition of network access to port 445 and an observation that the share name is returned. The impact is disclosure of resource names. That is an exposure finding, not proof that files were read.

Remember the current CVSS v4.0 rules. Attack Requirements is a Base metric. User Interaction uses Passive or Active values. Scope is retired, and impact is split between the vulnerable system and subsequent systems. Do not reuse a vector from an older report without checking it against the current specification.

Write the justification in words next to the vector. A vector alone does not tell a reader why each metric was chosen. If a metric depends on a lab condition that would not exist in production, say so. Business context is separate from the technical score. A low severity finding on a critical business system may deserve earlier attention than a medium finding on an isolated test host.

This routine keeps the SMB enumeration findings proportional. It also makes them useful. An administrator can read the precondition and understand exactly when the issue matters. That is more valuable than a dramatic label with no supporting detail.

## Cross-References

- Matching scenario: [[SMB-Enumeration-Scenario]]
- Protocol detail: [[SMB-Enumeration]], [[NetBIOS-Enumeration]]
- Tools: [[smbclient-and-enum4linux-ng]], [[Nmap-for-Enumeration]]
- Quality: [[Manual-Vulnerability-Verification]]

## References

- [Nmap Reference Guide](https://nmap.org/book/man.html) - Nmap Project. Accessed 2026-11-26.
- [NIST Special Publication 800-115, Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) - NIST. 2008. Accessed 2026-11-26.
- [MITRE ATT&CK T1046: Network Service Discovery](https://attack.mitre.org/techniques/T1046/) - MITRE. Accessed 2026-11-26.
- [CVSS v4.0 Specification](https://www.first.org/cvss/v4.0/) - FIRST. 2023. Accessed 2026-11-26.
- [Linux man-pages Project](https://www.kernel.org/doc/man-pages/) - Linux Kernel Organization. Accessed 2026-11-26.
