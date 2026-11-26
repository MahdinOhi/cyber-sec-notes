---
title: Horizontal vs Vertical Privilege Escalation
aliases:
  - Horizontal and Vertical Escalation
  - Privilege Escalation Types
tags:
  - penetration-testing
  - privilege-escalation
  - identity
type: concept
status: reviewed
category: Privilege Escalation Concepts
difficulty: beginner
created: 2026-11-26
updated: 2026-11-26
---

# Horizontal vs Vertical Privilege Escalation

> [!info]+ Key idea
>
> Horizontal escalation moves sideways to another identity at the same privilege level. Vertical escalation moves upward to a higher privilege level. The distinction changes what the tester looks for, what evidence proves, and what remediation removes the path.

> [!warning]+ Authorization boundary
>
> Use only an intentionally vulnerable local virtual machine, an isolated lab, a CTF target, or a system with written permission. Access to another account is not permission to use that account against real systems or real data.

> [!note]+ Validation label
>
> NOT_TESTED. Commands and output shapes in this note are illustrative and were not executed on a live host.

The two categories are the first classification a student learns, and for good reason. They separate two different security failures. Vertical escalation fails a boundary between trust levels. Horizontal escalation fails a boundary between peers. A password reused between two peer accounts enables horizontal movement. A writable service binary enables vertical movement. The controls that fix one do not always fix the other. This note explains both, shows how to recognize each, and gives a decision process that keeps the analysis precise.

## 1. Fundamentals

### Vertical escalation in simple terms

Vertical escalation occurs when a subject gains rights above its assigned level. A standard Linux user becoming root is vertical. A standard Windows user becoming an administrator or SYSTEM is vertical. A container process escaping to the host is vertical because it crosses into a stronger security context.

The key word is above. The tester starts with a lower trusted identity and ends with a higher trusted identity. Higher trust means more authority over objects, processes, and configuration. The kernel, a service, or a delegated command makes the transition possible.

### Horizontal escalation in simple terms

Horizontal escalation occurs when a subject gains the rights of a peer. Logging in as another standard user is horizontal. Reading another user's home directory through a permission error is horizontal. Using a token or session belonging to a colleague at the same level is horizontal.

The key word is peer. The trust level does not change. The identity does. Horizontal paths are easy to underestimate because they rarely produce dramatic output. Yet they often expose the data that makes a finding material, and they frequently create the foothold needed for a later vertical step.

### A concrete comparison

| Question | Horizontal | Vertical |
|---|---|---|
| What changes | Identity | Privilege level |
| Starting point | Standard user A | Standard user |
| Ending point | Standard user B | Administrator or root |
| Typical cause | Weak access control, shared secrets, exposed sessions | Misconfiguration, powerful token, kernel flaw |
| Typical evidence | Another user's file or session | Administrative command succeeds |
| Primary control | User isolation, unique credentials, session separation | Least privilege, patching, configuration hardening |

### Why both matter in a report

A vertical finding usually draws attention because it implies broad impact. A horizontal finding may be equally serious in a system that stores personal data in user home folders. A tester who reports only vertical paths can miss a real exposure. A tester who reports only horizontal paths can miss the more severe chain. Record both classes and describe how they connect.

## 2. Core theory

### Authority levels and peer sets

Model the host as a set of authority levels. At the bottom are unprivileged users. Above them are service accounts. Above those are administrators and root or SYSTEM. Inside each level are peers. A peer set is a group of identities with roughly equal authority.

Vertical movement crosses a level boundary. Horizontal movement stays inside a level. This model is simplified, because real systems have many partial levels. A Linux service account may have one capability that a standard user lacks. A Windows account may hold one powerful privilege without being an administrator. Partial levels are exactly where escalation research is productive.

### Mechanisms that produce vertical movement

Vertical paths share a pattern. A high-authority process performs work using data that a lower-authority subject can influence.

- Delegated execution. A sudo rule permits a command that can be abused to start another program. [[Sudo-Misconfigurations]] covers this.
- Scheduled execution. A cron job or scheduled task runs a script from a writable location. [[Cron-and-Scheduled-Tasks-Linux]] and [[Scheduled-Task-Misconfigurations-Windows]] cover this.
- Service execution. A service binary or configuration is writable by a standard user. [[Service-Misconfigurations-Linux]] and [[Windows-Services-PE]] cover this.
- Name resolution. A privileged process searches a path that includes a user-writable directory. [[PATH-Hijacking]], [[Unquoted-Service-Paths]], and [[DLL-Search-Order-Issues]] cover this.
- Capability or privilege assignment. A process holds a capability or token privilege that is stronger than intended. [[Linux-Capabilities-PE]] and [[Windows-Token-Privileges]] cover this.
- Kernel boundary failure. A flaw in kernel code lets a user process act as the kernel. [[Kernel-Vulnerabilities-PE]] covers this.

### Mechanisms that produce horizontal movement

Horizontal paths share a different pattern. A subject reaches an object owned by a peer because the access control is too loose or because the subject obtained the peer's identity material.

- File permissions. A home directory is readable by other users. [[Permission-Misconfigurations]] covers this.
- Shared credentials. Two accounts use the same password or key. This is a policy finding, not a technical exploit.
- Session reuse. A token, cookie, or ticket belonging to a peer is available on the same host. [[Credential-and-Secret-Exposure]] covers the lab-safe handling of such material.
- Group membership. A group grants access to data associated with peers. [[User-and-Group-Enumeration-PE]] covers enumeration.
- Active Directory delegation. A user has rights over another user's attributes. [[Active-Directory-Privilege-Escalation-Concepts]] covers the enterprise case.

### Where the categories overlap

The categories describe the result, not the technique. One technique can produce either result depending on the target. Reading `/etc/shadow` on Linux is vertical because the file is root-owned. Reading another user's SSH private key is horizontal if that user is a peer. Abusing a token privilege might produce SYSTEM, which is vertical, or might produce another user's context, which is horizontal.

A chain often mixes them. A tester moves horizontally to a user who belongs to a privileged group, then moves vertically using that group's rights. The report should label each step. Doing so makes the chain easier to defend: removing either step breaks it.

### Privilege level is not the same as impact

Impact depends on what the identity can reach. A low-privileged service account with access to a database may have more business impact than a local administrator on an isolated lab host. A tester should not rank findings solely by the identity reached. Combine privilege level with data exposure and reachability. Later reporting guidance in `08-Penetration-Testing/Reporting/` develops this idea.

## 3. Technical internals

### How Linux represents the level change

Linux attaches identifiers and capabilities to each process. The real user identifier identifies the owner. The effective user identifier controls most permission checks. The saved set-user identifier supports temporary changes. Supplementary groups add named memberships. Capabilities split root's authority into units such as `CAP_NET_RAW` and `CAP_DAC_OVERRIDE`. A set-user-ID program changes the effective identifier at execution time. A capability-bearing file grants a specific capability at execution time. [[Linux-Privilege-Model]] explains the transition in detail.

A vertical path on Linux changes effective user identifier to zero, adds a powerful capability, or causes a privileged process to act on user-controlled input. A horizontal path changes the effective user identifier to another non-zero user, or simply reads peer-owned objects. The commands `id`, `whoami`, and `cat /proc/self/status` show the current state. `getcap` and `getfacl` show file-level grants.

### How Windows represents the level change

Windows attaches an access token to each process. The token holds a user security identifier, group security identifiers, privileges, and an integrity level. A security descriptor on an object holds an owner, a discretionary access control list, and a system access control list. The access check compares token to descriptor. An access token with `SeDebugPrivilege` can open protected processes. An integrity level of High allows writes to Medium and Low objects under mandatory integrity control. [[Windows-Security-Token-Model]] explains the algorithm.

A vertical path on Windows obtains a token with stronger privileges or higher integrity. A horizontal path obtains a token for a peer account. `whoami /priv`, `whoami /groups`, and PowerShell `Get-Process -IncludeUserName` show relevant facts. `icacls` and `Get-Acl` show object permissions.

### Evidence that distinguishes the classes

For vertical escalation, the strongest evidence is a command that only a higher level can run, executed successfully from the original session, with the identity output captured before and after. For horizontal escalation, the strongest evidence is access to a peer-owned object or context, with ownership and identity output captured. Keep both outputs in the evidence file. A single screenshot without identity context is weak.

### The role of process lineage in classification

Process lineage can reveal which class occurred. If a low-privileged shell directly becomes root through a delegated command, the parent-child chain shows the shell and the privileged helper. If the shell starts a process as another standard user, the chain shows a different identity but no level change. Preserve `ps -ef` or `Get-CimInstance Win32_Process` output before and after validation.

## 4. Practical implementation

### Lab setup for both classes

Use two disposable virtual machines. The Linux lab has two standard accounts and one deliberately misconfigured delegated command. The Windows lab has two standard accounts and one scheduled task that references a writable script. Both machines are isolated and snapshotted. All accounts are fictional. No personal data is stored on them.

### Observing the starting identity

Linux lab commands:

```bash
# Illustrative commands. NOT_TESTED on a live host.
whoami
id
groups
sudo -l
```

Interpretation: `whoami` states the effective user name. `id` shows numeric identifiers and groups. `groups` lists group names. `sudo -l` lists delegated commands. A delegated entry that permits a command with an argument wildcard is a candidate for vertical movement, because some commands can spawn a shell through their own options.

Windows lab commands:

```powershell
# Illustrative commands. NOT_TESTED on a live host.
whoami /user
whoami /groups
whoami /priv
Get-LocalUser | Select-Object Name,Enabled
```

Interpretation: `whoami /user` prints the current security identifier. `whoami /groups` shows membership and integrity level. `whoami /priv` shows privileges and their state. `Get-LocalUser` lists accounts. A High integrity level in the groups output places the session above Medium in the integrity ordering, which is a vertical fact.

### Safe validation pattern

Use a marker file to prove access. On Linux, a harmless command might create an empty file in a directory that only the target identity can write. On Windows, a harmless command might write a text marker to a protected folder. The marker proves the boundary crossed without exposing data or changing production state.

The steps are:

1. Confirm the original identity output.
2. Confirm that the target object is not writable before the test.
3. Exercise the candidate path in the lab.
4. Confirm that the marker exists and record its metadata.
5. Record the identity output after the test.
6. Classify the result as horizontal or vertical using the identity level.
7. Restore the snapshot.

Do not use real credentials, do not copy real files, and do not expand to other hosts. If a path requires a credential you do not own in the lab, stop and record the limitation.

### A classification worksheet

| Step | Command or action | Identity before | Identity after | Class | Evidence file |
|---|---|---|---|---|---|
| Delegated command | `sudo -l` then lab-only command | `user_a` | `root` | Vertical | `ev-01.txt` |
| Peer file read | `cat /home/user_b/lab-marker` | `user_a` | `user_a` | Horizontal | `ev-02.txt` |
| Scheduled script | Lab marker in task script | `user_a` | `SYSTEM` | Vertical | `ev-03.txt` |

The worksheet forces evidence-based classification. A reader can reproduce each row from the evidence files.

### Common lab errors

- A delegated command requires a password that the tester does not have. Record this as a precondition that was not met, not as a failed exploit.
- A scheduled task runs only on a trigger that cannot be waited out. Use the lab run command if the rules of engagement permit it, or record the limitation.
- A permission change does not take effect until logout. Record the need for a new session.
- A tool is missing. Use the native command instead and note the difference.

## 5. Advanced practice

### Mixed chains in enterprise labs

In an authorized domain lab, a tester may find a user who can read another user's attributes through excessive delegation. That is horizontal. The same user may be able to add themselves to a group with administrative rights. That is vertical. The chain matters because the first step supplies the authority for the second. Document each step with its own evidence and remediation. A single combined finding hides which control failed.

### Across hosts

Horizontal movement across hosts is normally called lateral movement and belongs to `08-Penetration-Testing/Post-Exploitation/`. This module stops at the host boundary unless scope explicitly includes a domain. When a horizontal step stays inside one host, it belongs here. State the boundary in the report so the reader knows which phase a technique belongs to.

### Defense-in-depth reasoning

A defender can break vertical paths by reducing delegated rights and hardening privileged processes. A defender can break horizontal paths by isolating user data and enforcing unique credentials. Some controls help both. Application control restricts what any identity can execute. Patch management removes both kernel and service flaws. Logging detects both. When recommending remediation, prefer controls that break several paths at once.

### Misconceptions to correct

- A root shell is not the only vertical result. A single powerful capability or privilege also counts.
- A horizontal step is not harmless. It can expose data and create a stronger starting point.
- The names describe outcomes, not tools. Do not classify by the command used.
- A failed attempt is not proof of safety. It may be a precondition problem.

## Detection

Vertical detection watches level changes. Useful signals include a user process acquiring root or SYSTEM, a service starting an unexpected child, a new SUID or set-group-ID file, a change to sudoers or a service binary, and a privileged command executed from an unusual parent. On Linux, audit rules on `execve` and file attribute changes provide those signals. On Windows, Sysmon event ID 1 for process creation and event IDs for service configuration changes provide them.

Horizontal detection watches peer access. Useful signals include a user reading many peer home directories, repeated failed logons across accounts on one host, use of another account's session, and access to files with mismatched owner and reader. These signals are noisy in shared workstations, so correlate with time and with user behavior baselines. Central logging prevents a local administrator from erasing the only copy. [[Privilege-Escalation-Detection]] develops a full detection engineering workflow.

## Hardening

For vertical paths, remove unnecessary sudo rules, drop unused capabilities and token privileges, keep configuration and binaries in protected directories, quote and fully qualify paths, patch the kernel and services, and apply service sandboxing. For horizontal paths, set restrictive home directory modes, forbid credential reuse through policy, separate sessions, and review group membership and directory delegation. Use CIS benchmarks as a baseline and adapt them to the lab or production role. Verify each control by repeating the exact test that succeeded before. [[Mitigation-and-Hardening-PE]] collects the controls in one place.

## Cleanup

Delete marker files and temporary accounts. Restore permissions and configuration from the snapshot. Confirm that sudoers, scheduled tasks, and service definitions match the original state. Remove scripts copied into the lab. Keep evidence in the engagement folder only. Document any change that could not be reverted and escalate it according to the rules of engagement.

## Summary

Horizontal escalation changes identity within a level. Vertical escalation changes level. Record identity before and after, classify by the outcome, and validate only in an authorized lab. Chains often mix both classes, so document each step separately and recommend controls that break multiple links.

## Worked lab comparison

Two short lab cases show how the classification works in practice. Both use fictional accounts and a disposable virtual machine. Neither involves real data.

Case one is horizontal. A Linux lab host has accounts `lab_alice` and `lab_bob`, both standard users. The home directory of `lab_bob` has mode 0755 instead of the intended 0700. The tester works as `lab_alice`. The command `ls -ld /home/lab_bob` shows the loose mode. The command `cat /home/lab_bob/lab-marker` succeeds. Identity before and after is `lab_alice`. No authority level changed, so the class is horizontal. The root cause is a directory permission error. Hardening is a single `chmod 700` on the lab home directory. Detection is a periodic permission audit of home directories. The finding describes exposure of peer data, not administrative compromise.

Case two is vertical. A Windows lab host has a standard account `lab_user`. A lab service runs as LocalSystem. Its binary folder grants the Users group modify rights. The tester reads the service configuration with `Get-CimInstance Win32_Service` and sees a `PathName` in that folder. `icacls` confirms the grant. With a harmless marker binary placed in the lab folder and a service restart permitted by the rules of engagement, the marker is created by LocalSystem. Identity before is `lab_user`; the effective context after is LocalSystem. The class is vertical. Root cause is a folder access control error. Hardening removes the grant and protects the folder. Detection watches for service binary changes.

The two cases use similar commands but produce different conclusions. The difference is the identity level after the action. A reviewer should be able to reach the same conclusion from the evidence alone.

## Reporting the classification

A report section that mixes classes is hard to defend. Write one paragraph per step in a chain. State the actor identity before the step, the identity or object reached after the step, and the class. Then state the root cause for that step. For the two cases above, the statements would read: `lab_alice` read a peer-owned file because of a directory mode error, which is horizontal; `lab_user` caused a LocalSystem process to act because of a service folder access control error, which is vertical. Each statement names the control that failed.

Severity combines class with impact. A vertical step usually implies broader authority, but a horizontal step that exposes regulated data can be more serious in business terms. Do not assign severity from the class name alone. The reporting module later in this domain explains how to combine technical and business impact.

## Common misconceptions revisited

- A root shell is not required for vertical escalation. A single powerful capability or token privilege can be enough.
- Horizontal does not mean low impact. Peer data is often the most sensitive data on a host.
- The class is an outcome, not a technique. The same tool can produce either class.
- Failed attempts do not prove the absence of a path. Record the preconditions that were missing.
- A chain can change class halfway. Label every step.

## References

- [MITRE ATT&CK, Privilege Escalation Tactic TA0004](https://attack.mitre.org/tactics/TA0004/) — MITRE. Updated 2026. Accessed 2026-11-26.
- [NIST SP 800-115, Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. 2008. Accessed 2026-11-26.
- [credentials(7) — Linux manual page](https://man7.org/linux/man-pages/man7/credentials.7.html) — Linux man-pages project. Accessed 2026-11-26.
- [capabilities(7) — Linux manual page](https://man7.org/linux/man-pages/man7/capabilities.7.html) — Linux man-pages project. Accessed 2026-11-26.
- [Access tokens — Windows documentation](https://learn.microsoft.com/en-us/windows/win32/secauthz/access-tokens) — Microsoft. Accessed 2026-11-26.
- [Mandatory integrity control — Windows documentation](https://learn.microsoft.com/en-us/windows/win32/secauthz/mandatory-integrity-control) — Microsoft. Accessed 2026-11-26.
- [Sysmon — Windows Sysinternals](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) — Microsoft. Accessed 2026-11-26.
