---
title: Least Privilege
aliases:
  - Least Privilege
  - Principle of Least Privilege
tags:
  - operating-system-security
  - access-control
  - principles
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Least Privilege

> [!info]+ Key idea
>
> The principle of least privilege says that every subject should receive only the rights it needs to do its job, and only for as long as it needs them. Limiting rights limits the damage caused by mistakes, bugs, and compromise.

## Introduction and purpose

Security incidents are inevitable. The question is how much damage one incident can cause. Least privilege is the practice of keeping that damage small. A web service that needs to read one configuration file should not run as root. A user who needs to edit documents should not have administrative rights for daily work. An administrator who needs to restart a service should not be able to read every file on the system.

The principle applies to people, processes, and code. It is one of the oldest and most widely accepted ideas in security, appearing in Saltzer and Schroeder's classic design principles. It is also one of the hardest to apply, because convenience constantly pushes in the other direction.

> [!note]+ Least privilege and least authority
>
> Least privilege is usually discussed with users and accounts. Least authority is the same idea applied to program components, often through capabilities. The two terms describe one principle at different scopes. See [[Capability-Based-Access-Control]].

## Depth level 1: fundamentals

### What counts as a privilege

A privilege is any authority that lets a subject do something ordinary subjects cannot. Examples include reading a protected file, binding a low numbered network port, shutting down the system, loading a driver, or changing another user's password. Rights inherited from group membership count, as do Linux capabilities and Windows token privileges. See [[Linux-Capabilities]] and [[Windows-Privileges]].

### Need to know and need to do

Two rules help decide what is needed. Need to know limits reading to data required for a task. Need to do limits actions to those required for a task. A backup service needs to read many files but may not need to change them. A database account may need to insert records but not delete tables. Expressing the rule in terms of tasks makes it easier to defend during review.

### Time limits

Rights should also be time limited. A standing administrative account is a permanent target. Just in time elevation grants rights after approval and removes them after a short window. This reduces the value of stealing credentials.

## Depth level 2: technical internals

### Linux mechanisms

Linux supports least privilege through several features. Users can be denied root rights for daily work and use sudo for specific commands. Sudo rules can restrict which commands a user may run and as which account. See [[Sudo-Architecture]]. Processes can drop capabilities after startup, so a service that needs to bind a low port can give up all other privileges. See [[Linux-Capabilities]]. File modes and access control lists limit what an account can read. See [[Linux-File-Permissions]].

A daemon can also change its credentials at startup. It may start as root to bind a port, then switch to an unprivileged user ID before serving requests. This is a classic pattern and is supported by system calls that change user and group IDs. See [[Process-Credentials-Linux]].

### Windows mechanisms

Windows supports least privilege through standard user accounts, UAC, and restricted groups. UAC keeps administrators running with a standard token for ordinary work and elevates only when approved. See [[UAC]]. Services can run under dedicated accounts with a minimal set of rights, configured through user rights assignment. See [[User-Rights-Assignment]]. Token privileges can be individually disabled so that an accidental action cannot use them. See [[Windows-Privileges]].

```mermaid
flowchart TD
    A["Process starts with needed rights"] --> B["Perform startup tasks requiring privilege"]
    B --> C["Drop unneeded capabilities or privileges"]
    C --> D["Run main loop with reduced authority"]
    D --> E{"Task needs extra right"}
    E -->|No| D
    E -->|Yes| F["Request narrow elevation with approval"]
    F --> G["Use right and return to reduced authority"]
```

The flow shows the ideal lifecycle. The important detail is that elevation is narrow in both scope and time, and the process returns to reduced authority afterwards.

## Depth level 3: security analysis

### Damage limitation

If a process with minimal rights is compromised, the attacker inherits only those rights. A process running as a dedicated service account with read access to one directory cannot read user home directories or change system files. This is the practical value of least privilege: it turns a potential full compromise into a contained one. See [[Privilege-Escalation-AC]].

### Privilege creep

Over time, users accumulate rights. They change roles, join projects, and receive temporary elevations that are never removed. This is privilege creep. The defence is periodic recertification: a manager confirms each right, and unneeded rights are removed. Automate the report so that review is based on data rather than memory.

### Usability tradeoff

Strict least privilege increases friction. Users must approve elevations, and administrators must define narrow rules. The tradeoff is real, but it can be managed by elevating only for specific tasks and by making the approved path convenient. Security controls that are too painful are often bypassed, so usability matters.

### Detection

Monitor the use of elevated rights. A user who suddenly runs many sudo commands or a service that requests privileges it never used before deserves investigation. Log both the request and the outcome. See [[Access-Control-Auditing]].

## Depth level 4: practical implementation

Use a disposable Linux lab and a Windows evaluation virtual machine.

### Linux examples

```bash
# Show what the current user may run through sudo
sudo -l

# Run a single command as another user through sudo
sudo -u backup /usr/bin/rsync -a /srv/data/ /mnt/backup/

# Show capabilities of a process so unneeded ones can be identified
getpcaps $$
```

- `sudo -l` lists the current user's sudo rules. It is informative and changes nothing.
- `sudo -u backup` runs the command as user backup. The `-u` flag selects the target user. The command here is an illustrative backup copy; do not run it on a real host.
- `getpcaps $$` prints capabilities of the current shell. Use it to understand what a process can do before dropping rights.

Expected output for `sudo -l` is a list of commands or a message that the user is not allowed. A common error is a rule that allows a command with broad wildcards, which weakens least privilege because shell arguments may be abused. See [[Sudo-Architecture]].

### Windows examples

```powershell
# Show privileges that are present but disabled in the current token
whoami /priv

# Show the group membership that grants administrative rights
whoami /groups | Select-String -Pattern 'Administrators|Integrity'

# Start a process with reduced rights from an elevated shell
runas /trustlevel:0x20000 "notepad.exe"
```

- `whoami /priv` lists token privileges and their state. Disabled privileges are a form of least privilege because they are not active until enabled.
- `whoami /groups` shows group membership. `Select-String` filters lines of interest.
- `runas /trustlevel:0x20000` starts a program at a basic user trust level from an elevated shell. The hexadecimal value selects the trust level. This is a lab demonstration of reduced authority.

Expected output includes a privilege table and group lines. The `runas` command starts Notepad; closing it returns to the shell. See [[UAC]].

## Depth level 5: advanced topics

### Just in time and just enough access

Just in time access grants rights for a short approved window. Just enough access limits the exact rights granted. Together they replace standing privilege. Implementation usually involves an approval workflow, a time limited group membership or token, and automatic removal. Auditing must record the request, the approver, and the actions taken during the window.

### Capabilities and fine grained authority

Linux capabilities demonstrate least privilege at the process level. A program that binds a low port can hold only the capability for that operation, with no general root rights. Some programs drop capabilities after startup. This pattern is difficult with user IDs alone because changing identity affects all rights at once. See [[Linux-Capabilities]].

### Sandboxes and containers

Containers apply least privilege at a coarser level. A container receives a limited set of capabilities, a restricted file system view, and resource limits. Removing unnecessary capabilities is a standard hardening step. See [[Application-Sandboxing]] and `03-Linux-Security/` in this vault.

### Measurement

You can measure least privilege by listing the rights each subject actually uses and comparing them with the rights it holds. Any right never used is a candidate for removal. Trace tools and audit logs provide the usage data. This turns the principle from a slogan into a measurable control.

## Worked example: a backup service

A backup service needs to read a data directory and write to a backup volume. A careless configuration runs it as root. A careful design creates a dedicated account, grants read on the data directory and write on the backup volume only, and gives the service no login shell. On Linux this uses a system user, mode bits or ACLs, and possibly one capability if a privileged port is needed. On Windows it uses a service account with log on as a service right and DACLs limited to the two locations. If the service is compromised, the attacker reaches only those two locations. That is least privilege in practice.

## Comparison with related principles

| Principle | Focus | Relationship |
|---|---|---|
| Least privilege | Limit rights | The core rule |
| Separation of duties | Split powerful actions | Prevents one subject from acting alone |
| Default deny | Block unless allowed | Makes the rule set fail closed |
| Complete mediation | Check every access | Ensures the rule is applied |
| Defence in depth | Layer controls | Limits the effect of one failure |

## Measuring privilege

The principle becomes actionable when you measure it. For each subject, list the rights it holds and the rights it actually used over a representative period. The difference is the privilege surplus. A large surplus is a risk because any bug in that subject can use rights that serve no purpose. Trace tools, audit records, and access logs provide the usage data. Review the surplus quarterly and remove rights that have no recent legitimate use, with a documented exception for rarely used administrative tasks.

Measure at three levels. At the account level, look at group memberships and administrative rights. At the process level, look at capabilities, token privileges, and integrity levels. At the code level, look at the authority each component holds and whether it is attenuated before being passed on. A strong design has small surpluses at all three levels.

## Least privilege for automation

Automated jobs are often over privileged because nobody reviews them. A backup script may run as root because that was easiest. A deployment job may hold administrative credentials. Reduce these by giving each job a dedicated account, limiting it to the files and commands it needs, and using short lived credentials where possible. On Linux this may be a sudo rule with fixed arguments and no password where the job is non interactive. On Windows it may be a managed service account with a minimal DACL. See [[Sudo-Architecture]] and [[User-Rights-Assignment]].

Automation also benefits from time limits. A credential used by a job can be restricted to a window and to a source address. A token issued for a single task expires afterwards. These measures reduce the value of a leak and make abuse easier to spot. See [[Capability-Based-Access-Control]].

## Balancing usability

Strict privilege limits create friction. Users request more approvals and administrators spend more time defining rules. The answer is not to abandon the principle but to make the narrow path convenient. Predefined tasks, clear approval workflows, and good documentation reduce the temptation to grant broad rights. A control that users routinely work around is weaker than a narrower control that they follow. See [[Separation-of-Duties]].



## Scenario review

The value of a control is measured by the damage it prevents when something goes wrong.

Work through the following short cases. Each one asks you to apply the rules from this note rather than repeat a definition. Write your answer in one or two sentences, then check it against the relevant section.

### Case 1

A service runs as root for one privileged action; describe a narrower design.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

### Case 2

A user has rights from three old projects; describe the recertification.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

### Case 3

A temporary elevation is never removed; explain the risk.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

## Review questions and key terms

### Key terms

- Need to know: limiting reading to data required for a task
- Need to do: limiting actions to those required for a task
- Privilege surplus: rights held but not used over a period
- Just in time access: rights granted for a short approved window
- Least authority: the same principle applied to program components
- Recertification: periodic confirmation that each right is still needed

### Review questions

1. How do need to know and need to do differ?
2. How do you measure privilege surplus?
3. Why are standing administrative accounts a risk?
4. How does least privilege apply to automation?
5. Why does usability matter when setting privilege limits?

Answering these questions without looking back is a good test of understanding. If an answer is uncertain, revisit the corresponding section before moving to the next note.

## Common mistakes and misconceptions

- Giving a service root rights because setup was easier, with a promise to tighten later.
- Granting broad group membership instead of a narrow rule.
- Forgetting that disabled privileges can be enabled by code running in the process.
- Removing rights without testing, which can break legitimate work.

## Summary

Least privilege limits each subject to the rights it needs, for the time it needs them. Linux uses sudo rules, capabilities, and file permissions; Windows uses standard users, UAC, service accounts, and disabled token privileges. Measure actual rights against used rights, recertify regularly, and use time limited elevation for rare powerful tasks.

## References

- [Saltzer, J. H. and Schroeder, M. D. — The Protection of Information in Computer Systems (1975)](https://doi.org/10.1109/PROC.1975.9939) — IEEE. Accessed 2026-11-25.
- [sudoers(5) — Linux manual page](https://man7.org/linux/man-pages/man5/sudoers.5.html) — Linux man-pages project. Accessed 2026-11-25.
- [Microsoft Learn: UAC](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/user-account-control/) — Microsoft. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5, AC-6](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
- [[Sudo-Architecture]] and [[UAC]].
