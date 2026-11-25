---
title: Privilege Escalation AC
aliases:
  - Privilege Escalation AC
  - Access Control Privilege Escalation
tags:
  - operating-system-security
  - access-control
  - advanced
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Privilege Escalation AC

> [!info]+ Key idea
>
> Privilege escalation is the act of gaining rights beyond those assigned. In access-control terms, it means crossing from a small matrix row to a larger one, usually by abusing a privileged program, a weak permission, or a flaw in the check itself.

## Introduction and purpose

Access control defines a boundary. Privilege escalation is the set of techniques that cross it. Studying it is essential for defenders because it shows how a small foothold becomes a full compromise. Everything in this chapter contributes: weak file modes, set-user-ID binaries, token privileges, stale group membership, and misordered DACLs can all be stepping stones.

The topic is taught here only for authorized labs and defensive understanding. Use virtual machines, intentionally vulnerable applications, and systems you own. Do not apply these techniques to real systems without explicit permission. See the safety guidance in the root `AGENTS.md`.

> [!note+] Two directions
>
> Vertical escalation moves from a normal user to a higher level, such as root or Administrator. Horizontal escalation moves to another account at the same level, such as a different user's files. Both matter.

## Depth level 1: fundamentals

### Common starting points

An attacker usually starts with limited access: a user account, a compromised service, or a shell from an exploited application. From there they look for a path to more rights. The path may be a misconfiguration, a trusted program that can be influenced, or a vulnerability in the kernel. See [[Least-Privilege]].

### What attackers look for

On Linux they look for set-user-ID binaries, writable paths used by privileged programs, sudo rules with wildcards, capabilities on unexpected files, and cron jobs with weak permissions. On Windows they look for services with weak DACLs, accounts with powerful privileges, scheduled tasks, unquoted service paths, and token manipulation opportunities. See [[SUID]], [[Sudo-Architecture]], and [[Windows-Privileges]].

### Categories of causes

Causes fall into a few groups: excessive rights, flawed privileged helpers, weak configuration, and software vulnerabilities. Each has a different defence. Excessive rights are fixed by least privilege; flawed helpers by careful code; weak configuration by hardening; vulnerabilities by patching and memory protections.

## Depth level 2: technical internals

### Linux paths

A set-user-ID root program runs with effective UID 0. If it lets the caller choose a path or an environment variable, the caller can redirect its privileged actions. A sudo rule with a wildcard may allow an option that executes a shell. A capability such as CAP_DAC_OVERRIDE can bypass file checks. A world writable directory referenced by a root cron job can be used to replace a script. See [[SUID]] and [[Complete-Mediation]].

```mermaid
flowchart TD
    A["Attacker has low privilege shell"] --> B["Enumerate privileged binaries and rules"]
    B --> C["Find a weak privileged path"]
    C --> D{"Can input influence privileged action"}
    D -->|No| B
    D -->|Yes| E["Trigger action with attacker input"]
    E --> F["Gain higher identity or right"]
```

The diagram captures the general pattern. The defensive answer is to remove every branch that lets untrusted input influence a privileged action.

### Windows paths

A service running as LocalSystem with a weak DACL can be reconfigured by a standard user to run attacker code. A token with SeDebugPrivilege can open a privileged process. A group membership that grants local administrator rights can be activated through UAC. A scheduled task stored in a writable location can be replaced. See [[User-Rights-Assignment]] and [[UAC]].

### Kernel level escalation

A vulnerability in a driver or kernel component can give user code kernel mode execution. This bypasses all access-control layers because the attacker becomes the monitor. Defences include driver signing, patching, memory protections, and reducing the kernel attack surface. See `04-Memory-Protection/` and `06-Windows-Security/` in this vault.

## Depth level 3: security analysis

### Impact

The impact depends on the rights gained. Root or SYSTEM gives full control of the host. A domain administrator account gives control across the network. A service account may give access to backup data or other systems. Lateral movement often follows escalation. See [[Access-Control-Matrix]] for a way to measure the expanded row.

### Root causes in access-control terms

Most escalation is a failure of least privilege, complete mediation, or correct policy. A program has more rights than it needs. A check is missing on a path. A rule is broader than intended. Fixing the root cause is better than blocking one technique. See [[Default-Deny]].

### Detection

Look for the enumeration and the action. Enumeration commands produce distinctive process and command line patterns. The action produces new processes, new accounts, changed group memberships, or access to sensitive files. Centralised logs and endpoint telemetry are essential. See [[Accounting-and-Auditing]].

### Mitigation layers

Use least privilege for users and services. Remove unnecessary set-user-ID and set-group-ID bits. Restrict sudo rules. Patch the kernel and drivers. Apply mandatory controls such as SELinux, AppArmor, or integrity levels. Monitor privileged activity. No single layer is enough. See [[MAC]].

## Depth level 4: practical implementation

These commands are defensive audits in a lab. They identify common escalation paths so you can remove them.

### Linux defensive audit

```bash
# List set-user-ID files owned by root
find / -perm -4000 -user root -type f 2>/dev/null | head -n 30

# List world writable directories without the sticky bit
find / -xdev -type d -perm -0002 ! -perm -1000 2>/dev/null | head -n 20

# Files with unexpected capabilities
getcap -r / 2>/dev/null | head -n 30

# Review sudo rules for the current user
sudo -l
```

- `find -perm -4000` finds SUID files. `-user root` restricts to root owned.
- `-perm -0002 ! -perm -1000` finds world writable directories lacking the sticky bit.
- `getcap -r /` lists file capabilities recursively.
- `sudo -l` lists effective sudo rules.

Expected output is a list of paths and rules to review, not to exploit. No special rights are needed for most searches. See [[SUID]] and [[Sticky-Bit]].

### Windows defensive audit

```powershell
# List local administrators
Get-LocalGroupMember -Group 'Administrators'

# Show privileged accounts and current token state
whoami /priv
whoami /groups | Select-String -Pattern 'Administrators|Mandatory Level'

# Show service DACLs that might allow configuration changes
Get-Service | Select-Object -First 10 Name, StartName
```

- `Get-LocalGroupMember` lists members of the local Administrators group.
- `whoami /priv` and `whoami /groups` show privileges, groups, and integrity.
- `Get-Service` lists services and their accounts. `Select-Object` prints ten rows.

Expected output is a set of lists to review against an approved baseline. Reading group membership may need elevation depending on policy. See [[Windows-Privileges]].

## Depth level 5: advanced topics

### Attack path chaining

Escalation often chains several small weaknesses: a writable directory leads to a replaced script, which runs as a service, which holds a privilege, which opens a protected process. Each step on its own may seem minor. Defenders should map chains rather than fix isolated findings. See [[Access-Control-Matrix]].

### Container escape

A container escape is escalation from container root to host rights. Causes include privileged containers, mounted host sockets, shared namespaces, and kernel flaws. Hardening removes unnecessary capabilities, avoids privileged mode, and applies mandatory profiles. See `03-Linux-Security/` in this vault.

### Kernel attack surface

Drivers and kernel modules run with full privilege. A flaw in a driver can be triggered from user mode. Reducing the number of loaded drivers, signing requirements, and exploit mitigations all reduce this surface. See `04-Memory-Protection/` in this vault.

### Adversary emulation

Red teams emulate escalation techniques to test detection. The output should be a list of gaps and fixes, not just a success message. Every emulation in a lab should produce a detection rule and a hardening action. See [[Access-Control-Auditing]].

## Worked example: reviewing a sudo rule

A sudo rule allows a team to run a backup command with a wildcard path. An administrator reviews the command's options and finds one that can write to arbitrary files. The rule is narrowed to the exact arguments needed. They test that the allowed use still works and that the abused option is denied. The sudo log confirms both outcomes. This is a defensive escalation review. See [[Sudo-Architecture]].

## Classification of escalation sources

| Source | Linux example | Windows example | Primary fix |
|---|---|---|---|
| Excessive rights | SUID root binary | Service as SYSTEM | Least privilege |
| Weak rule | sudo wildcard | Broad DACL | Narrow policy |
| Flawed helper | Path injection | Unquoted service path | Validate input |
| Kernel flaw | Driver bug | Driver bug | Patch and sign |

## Common mistakes and misconceptions

- Treating escalation as a single technique rather than a chain.
- Fixing one symptom while leaving the root cause.
- Running privileged audits on a production host without a plan.
- Ignoring service and scheduled task accounts in reviews.

## Summary

Privilege escalation crosses the access-control boundary from a small set of rights to a larger one. Common sources are excessive rights, flawed privileged helpers, weak rules, and kernel flaws. Defenders map attack paths, apply least privilege, remove weak configurations, patch, and monitor privileged activity.




## Applied practice

The best way to make the ideas in Privilege Escalation AC stick is to observe them in a disposable lab. Use a virtual machine with a snapshot you can restore, and never practise on a host you depend on. Record what you see before you change anything, because the first question in any investigation is what the configuration was at the time of the failure.

Start with a read only pass. Run the inspection commands from the practical section and save their output. Compare the output with the explanation in the internals section. If a field or a column does not match what the text described, find out why before continuing. A difference is often a distribution choice or a policy setting, and understanding it prevents a wrong conclusion later.

Next make one small change and observe the effect. Change one setting, run the same inspection command again, and describe the difference in a sentence. Then attempt an operation that should still succeed and one that should now fail. Testing both outcomes is important: a configuration change that fixes a denial while silently granting too much is worse than the original problem. Write down the expected result before you run the test so that you cannot reinterpret an unexpected outcome afterwards.

Finally check the audit trail. A security control that cannot explain its decisions is hard to trust. Find the log record for the change and for the allowed and denied operations. Confirm that the record contains the subject, the object, and the outcome. If it does not, note the gap and decide whether a rule needs to be added. This closes the loop between configuration, enforcement, and accountability.

When you finish, restore the snapshot and run the inspection commands one more time. The environment should match the starting state. If it does not, the difference is a reminder that a lab change can persist in ways that are not obvious. Keeping the lab reproducible is what allows you to repeat an experiment when an answer is uncertain.

### Questions to answer after the lab

1. Which value changed, and which command showed the change?
2. What operation was still allowed after the change, and why?
3. What operation was denied, and which layer produced the denial?
4. Which log entry recorded the event, and did it include the subject identity?
5. What would you check first if the same symptom appeared on a different host?

Answering these in writing turns a hands on exercise into knowledge you can reuse. A short lab notebook with one page per topic is enough. Review it before an exam or a real incident, because the commands and the reasoning fade faster than the general idea.

## Limits and cross references

### Where this mechanism falls short

New techniques appear regularly, so a clean audit today is not a permanent guarantee.

This limitation does not make the mechanism useless. It defines the job it can do and the jobs that must be handled elsewhere. A secure design assumes each layer has a gap and places an independent control beside it. When you review a system, name the gap explicitly and identify the control that covers it. If no control covers it, record that as a finding rather than assuming some other layer will catch the problem.

The same habit helps during troubleshooting. A refusal may come from the layer you are inspecting or from an adjacent one. Check the adjacent controls before you widen a rule, because a broad rule applied to the wrong layer creates exposure without fixing the denial.

### Related notes

- [[Least-Privilege]] covers a related part of the same decision and is worth reading next.
- [[SUID]] covers a related part of the same decision and is worth reading next.
- [[DACL-and-ACE]] covers a related part of the same decision and is worth reading next.
- [[Access-Control-Auditing]] covers a related part of the same decision and is worth reading next.

Read the related notes in sequence when you first meet this subject. On a second pass, use them as a checklist: each one asks a question that this note may not answer.

### Final checks

1. Can you state the subject side and the object side of the decision in your own words?
2. Can you name the layer that makes the final allow or deny decision?
3. Can you list one command that inspects the current configuration without changing it?
4. Can you describe one way the mechanism can be bypassed or misconfigured?
5. Can you name the log record that would prove a decision was made?

If any answer is uncertain, return to the internals section and work through the flow again before moving on.

## Scenario review

Escalation is the study of how a small set of rights becomes a large one.

Work through the following short cases. Each one asks you to apply the rules from this note rather than repeat a definition. Write your answer in one or two sentences, then check it against the relevant section.

### Case 1

A writable directory is used by a root cron job; describe the chain.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

### Case 2

A service has a weak DACL and runs as SYSTEM; describe the finding.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

### Case 3

An audit reveals a sudo wildcard; describe the narrowing.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

## References

- [MITRE ATT&CK: Privilege Escalation](https://attack.mitre.org/tactics/TA0004/) — MITRE. Accessed 2026-11-25.
- [MITRE ATT&CK: Setuid and Setgid](https://attack.mitre.org/techniques/T1548/003/) — MITRE. Accessed 2026-11-25.
- [Microsoft Learn: Least privilege](https://learn.microsoft.com/en-us/security/compass/privilege-access-control) — Microsoft. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5, AC-6](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
- [[Least-Privilege]] and [[SUID]].
