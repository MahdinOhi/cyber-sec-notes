---
title: Windows Service Solution
aliases:
  - Windows Service Walkthrough
tags:
  - penetration-testing
  - solution
  - privilege-escalation
  - windows
type: solution
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Solutions
difficulty: intermediate
---

# Windows Service Solution

> [!info]+ Key idea
> This walkthrough reviews Windows service permissions in an authorized lab using read-only commands and explains an unquoted path issue without executing or modifying anything.

> [!warning]+ Authorized labs only
> Perform every action in this note on personal virtual machines, isolated lab networks, CTF platforms, or systems with written permission. Technical reachability never equals authorization. Do not scan, exploit, or alter public systems or third-party infrastructure.

> [!note]+ Platform availability
> Verify availability, account rules, and licensing for every named tool or lab platform before use.

## Scenario Recap

This solution matches [[Windows-Service-Scenario]]. The learner had to review Windows service configuration on a lab member server and identify a misconfiguration. The scenario asked for service enumeration, permission review, interpretation of the service account and binary path, and a finding. It prohibited starting or stopping services and any directory modification.

The lab host is `192.168.56.30`, a Windows Server joined to `lab.local`. The attacker workstation is `192.168.56.10`. Only the named host is in scope. Confirm isolation and snapshots before starting.

## Prerequisites and Lab Setup

You need a Windows management machine with PowerShell and the instructor supplied read only lab account. The cmdlets `Get-Service`, `Get-CimInstance`, and `Get-Acl` are available by default. Record the PowerShell version. Read the cmdlet help before using it.

Read [[Windows-Services-PE]], [[Unquoted-Service-Paths]], and [[Windows-Security-Token-Model]] before starting. You should know that a service runs in a specific account context and that the path to its executable is resolved by the service control manager. A path with spaces that is not quoted can be ambiguous.

## Validation Approach

The method lists services, selects candidates, reads their configuration, and interprets the binary path and permissions. Every command is read only. The diagram shows the flow.

```mermaid
flowchart TD
  A["List services"] --> B["Select non-default service"]
  B --> C["Read binary path and account"]
  C --> D["Check path quoting and ACLs"]
  D --> E["Explain the boundary"]
  E --> F["Write finding and restore"]
```

Do not start, stop, or restart a service. Do not write a file into a program directory. The lab uses a marker service so analysis is enough.

## Step 1: List services read-only

### Why this step

A service list gives the candidate set. Use `Get-Service` to list services and their status. Focus on services that are not part of the default operating system set. In the lab the instructor placed a marker service with a clear name.

### Command

```powershell
Get-Service | Where-Object { $_.Name -like 'lab*' } | Select-Object Name,Status,StartType
```

### Illustrative output (NOT_TESTED)

```text
Name        Status  StartType
----        ------  ---------
labhelper   Running Automatic
```

### Interpretation

The marker service is running and starts automatically. Record the name and status. Do not change the start type. A running service is the relevant configuration for this exercise.

### Common errors and limits

If the filter returns nothing, confirm you are connected to the correct member server. Do not broaden the search beyond the activity list.

## Step 2: Read the binary path and account

### Why this step

The binary path and service account determine the security meaning. Use Windows Management Instrumentation through `Get-CimInstance` to read the path. This is a read only query.

### Command

```powershell
Get-CimInstance Win32_Service -Filter "Name='labhelper'" | Select-Object Name,PathName,StartName
```

### Illustrative output (NOT_TESTED)

```text
Name      PathName                                   StartName
----      --------                                   ---------
labhelper C:\Program Files\Lab Tools\labhelper.exe    LocalSystem
```

### Interpretation

The path contains spaces and is not enclosed in quotes. The service runs as LocalSystem, a highly privileged built in account. These two facts together form the finding. Record both exactly.

### Common errors and limits

A service account of LocalSystem does not by itself mean a vulnerability. The unquoted path is the configuration concern because path resolution may be ambiguous.

## Step 3: Check directory permissions read-only

### Why this step

An unquoted path is more serious when an attacker can write into a directory in the path. Use `Get-Acl` to read permissions on the parent directories. Do not create a file to test writability.

### Command

```powershell
Get-Acl 'C:\Program Files\Lab Tools' | Select-Object -ExpandProperty Access | Format-Table IdentityReference,FileSystemRights,AccessControlType
```

### Illustrative output (NOT_TESTED)

```text
IdentityReference   FileSystemRights   AccessControlType
-----------------   ----------------   -----------------
BUILTIN\Users       ReadAndExecute     Allow
BUILTIN\Administrators FullControl     Allow
```

### Interpretation

Ordinary users have read and execute rights only. They cannot write into the directory. This reduces the practical impact of the unquoted path in this lab. Record that writability was inferred from the ACL, not tested by writing a file.

### Common errors and limits

If Users had write access, the impact would be higher. Do not assume either result. Read the ACL.

## Step 4: Explain the boundary safely

### Why this step

An unquoted service path can cause the service control manager to try several executable locations when the path contains spaces. If an attacker could write into one of those locations, a service running as LocalSystem could execute attacker controlled code. In this lab that write is not permitted, so the finding is configuration exposure.

### Command

```text
Written record created in the lab notebook
```

### Illustrative output (NOT_TESTED)

```text
Boundary: service context LocalSystem versus ordinary user.
Precondition: ability to write into a path component.
Observation: unquoted path with spaces.
Not demonstrated: execution or file write.
```

### Interpretation

State the boundary, the precondition, and the observation. Do not claim code execution. The report describes what the configuration allows under a stated precondition. This is the standard approach in [[Demonstrating-Access-vs-Impact]].

### Common errors and limits

Do not place a test executable in the path. That would change the environment and exceed the activity list.

## Consolidated Command Reference

| Step | Command | Purpose | Key flags |
|---|---|---|---|
| 1 | `Get-Service` | List services | `Where-Object` filter |
| 2 | `Get-CimInstance Win32_Service` | Read path and account | `-Filter` |
| 3 | `Get-Acl` | Read directory permissions | `-ExpandProperty` |
| 4 | written statement | Explain boundary | none |

Keep one evidence file per command. Redact any account detail that the letter protects.

## Findings and Severity

Write one finding for the unquoted service path. Include the affected host, the precondition that a user can write into a path component, the observation of the unquoted path, the impact if the precondition holds, the evidence reference, and a CVSS v4.0 Base vector with justification.

Note in the finding that the current ACL does not grant write access to ordinary users. This context lowers the practical severity. Do not inflate the score by ignoring the ACL.

## Evidence and Reporting

Capture PowerShell output to named files with `Out-File`. Write interpretation notes with command, target, time, and meaning. The report contains scope, a service table, an ACL table, findings, and limitations.

State that no service was started or stopped and no file was written. State that permissions were read from the ACL rather than tested. Read [[Windows-Services-PE]] and [[WinPEAS-and-Seatbelt]] for broader tool knowledge.

## Remediation and Verification

Recommend enclosing the service binary path in quotes. Verify after remediation with the same `Get-CimInstance` command and confirm the PathName value includes quotes. If the vendor does not support quoting, recommend restricting write permissions on all path components and verify with `Get-Acl`.

Verification is read only and repeatable. Do not restart the service as part of verification unless the letter explicitly allows it.

## Cleanup

Log off the management machine. The instructor restores the snapshot. Record snapshot name and time. Do not clear event logs. Confirm the switch is internal only and write the cleanup note.

## Common Pitfalls

Treating LocalSystem as a finding by itself is the most common mistake. Ignoring the ACL is the second. Writing a test file to prove an unquoted path is the third and is prohibited. Restarting a service to observe behavior is the fourth.

Learners also use broad automated scripts that read far beyond the activity list. Native commands are enough here. Finally, some learners forget to record the service account.

## Discussion Questions

1. Why does a path with spaces and no quotes create ambiguity?
2. How does the ACL change the severity of an unquoted path finding?
3. Why should you not write a test file into the program directory?
4. What is the role of LocalSystem in the impact statement?
5. How would you verify the fix without restarting the service?

## Why the Method Works

A Windows service review assessment works because each observation narrows the next question. You start with an authorization boundary, then collect facts, then interpret those facts, and only then decide what to report. The target `192.168.56.30` is in a lab, so every fact you collect is reproducible. In a real engagement the same order protects the client from unnecessary traffic and protects you from claims you cannot support.

The first principle is that a tool output is not a conclusion. Nmap, a proxy, or a directory query returns data shaped by its own logic. A scanner may report a finding because a version string matched a rule. A proxy may show a request because the browser sent it. Your job is to state what the tool observed, compare it with a second source, and then decide whether a finding exists. This habit is the difference between a list of tool output and a professional assessment.

The second principle is that order creates evidence. A service list identifies candidates, a configuration query reveals the binary path and account, and an ACL read shows whether the precondition for abuse exists. When you follow that order, a reviewer can retrace your reasoning. When you skip a step, the report contains gaps that the reader must fill with assumptions. Assumptions are not evidence.

The third principle is that the smallest sufficient action is the best action. In the lab you can repeat a command, but in a real engagement every request creates logs and may affect service. A narrow query that answers the question is better than a broad sweep that produces noise. Prefer focused commands, record them precisely, and stop when the question is answered.

These three principles explain why this walkthrough uses native commands and read only checks. The lab is deliberately designed so you never need credential access, destructive payloads, or out of scope activity to reach a correct conclusion. If you feel that a step requires one of those, you have chosen the wrong method rather than found a necessary action.

## Command Flags in Detail

Before you run a command you should be able to explain every flag. The table below lists the flags used most often in this walkthrough. Keep a similar table in your own notebook and add a row for any new flag you use.

| Flag | Meaning and why it matters |
|---|---|
| `Where-Object` | Filter the service list |
| `-Filter` | Select one service record |
| `-ExpandProperty` | Print the access entries of an ACL |

Read the manual page for each tool before relying on its output. A flag that is harmless in one context can be intrusive in another. For example, a version probe sends extra packets and a broad port range increases scan time. In the lab these effects are small. On a production network they may matter.

LocalSystem as a service account is common and not a finding by itself. An unquoted path matters only when a writable path component exists. Do not assume write access.

Another detail is output format. Tools change their output between releases. Record the tool version with every evidence set. If a reviewer runs a newer version and sees different formatting, the version record explains the difference. Never rewrite captured output to make it look cleaner. Put interpretation in a separate note instead.

Finally, remember that a command is evidence only when it is tied to a target and a time. Write the full command line, the target address, and the session time into the activity log. A command without those details cannot be reproduced by a reviewer.

## Troubleshooting and False Signals

Things will not always go as expected. The lab may be misconfigured, a service may be stopped, or a tool may return an unfamiliar error. The correct response is to record the observation and investigate within the activity list. Do not guess and do not broaden the scope.

If the filter returns nothing, confirm the server and the service name. If the ACL output is long, select the relevant identity rows. If a service is stopped, record the status and do not start it.

A false signal is a result that looks meaningful but is not. A repeated banner line is not two findings. A refused query is not an empty result. A service name from a port number is not proof of software. A default route is not proof of internet access. Each of these errors turns a careful assessment into a misleading report. When you see one of these patterns, write what actually happened instead of what you expected.

Another common source of error is state drift between sessions. If you split the assessment across two days, the lab may have been reset. Compare the current output with your earlier baseline before continuing. If they disagree, restore the documented snapshot and repeat the observation. Record that you did so.

When a command fails, capture the error. Do not suppress standard error in evidence files. An error message often explains the failure and becomes part of the interpretation. A clean looking evidence file that hides a failure is worse than a messy one that tells the truth.

## Defensive View and Retest

Every technique in this walkthrough has a defensive counterpart. Understanding that side helps you write recommendations that an administrator can actually apply.

Quote service paths, restrict write permissions on program directories, and review services that run with high privilege. Change auditing on service configuration can reveal modifications.

A good recommendation names three things. It names the affected asset, the change that removes the risk, and a read only check that proves the change worked. Without the asset the owner cannot find it. Without the change the note is advice rather than a task. Without the check nobody can verify completion.

The retest is a separate authorized activity. Even in a lab you should write a short retest note that lists the checks you will repeat. A retest uses the same harmless commands as the original assessment. It does not use new access or new payloads. After quoting the path, the same configuration query should show quotes. After tightening an ACL, the same Get-Acl command should show the new rights.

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
- Is the activity log complete for the Windows service review work on `192.168.56.30`?
- Does the limitations section match what the evidence actually shows?

If any answer is no, fix the package before delivering the report. A single uncited claim can cause a reviewer to doubt the whole assessment. A small, clean evidence set is stronger than a large folder of unexplained output.

Keep the original captured files unchanged. If you need to annotate, write a separate interpretation note. If you need to redact a value, create a redacted copy and keep the original inside the lab. This preserves the chain of custody for the Windows service review observations.

## Worked Severity Example

Severity is where many learners overstate results. Use a fixed routine. First state the affected asset. Second state the precondition. Third state the observation. Fourth state the impact. Only then choose a CVSS v4.0 Base vector.

An unquoted path finding has a precondition that a user can write into a path component and an observation that the path contains unquoted spaces. The ACL shows whether the precondition holds. Impact must reflect both facts.

Remember the current CVSS v4.0 rules. Attack Requirements is a Base metric. User Interaction uses Passive or Active values. Scope is retired, and impact is split between the vulnerable system and subsequent systems. Do not reuse a vector from an older report without checking it against the current specification.

Write the justification in words next to the vector. A vector alone does not tell a reader why each metric was chosen. If a metric depends on a lab condition that would not exist in production, say so. Business context is separate from the technical score. A low severity finding on a critical business system may deserve earlier attention than a medium finding on an isolated test host.

This routine keeps the Windows service review findings proportional. It also makes them useful. An administrator can read the precondition and understand exactly when the issue matters. That is more valuable than a dramatic label with no supporting detail.

## Cross-References

- Matching scenario: [[Windows-Service-Scenario]]
- Concepts: [[Windows-Services-PE]], [[Unquoted-Service-Paths]], [[Windows-Security-Token-Model]]
- Tools: [[Windows-Native-Enumeration-Commands]], [[WinPEAS-and-Seatbelt]]

## References

- [Active Directory Domain Services Overview](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/virtual-dc/active-directory-domain-services-overview) - Microsoft. Accessed 2026-11-26.
- [NIST Special Publication 800-115, Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) - NIST. 2008. Accessed 2026-11-26.
- [CVSS v4.0 Specification](https://www.first.org/cvss/v4.0/) - FIRST. 2023. Accessed 2026-11-26.
- [MITRE ATT&CK Framework](https://attack.mitre.org/) - MITRE. Accessed 2026-11-26.
- [MITRE CWE](https://cwe.mitre.org/) - MITRE. Accessed 2026-11-26.
