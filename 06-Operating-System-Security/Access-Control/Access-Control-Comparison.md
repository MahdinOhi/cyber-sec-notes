---
title: Access Control Comparison
aliases:
  - Access Control Comparison
  - Access Control Summary
tags:
  - operating-system-security
  - access-control
  - comparison
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Access Control Comparison

> [!info]+ Key idea
>
> Linux and Windows implement the same access-control ideas with different structures. Linux uses process credentials and file metadata; Windows uses access tokens and security descriptors. Understanding the mapping lets you move between the two systems without relearning the principles.

## Introduction and purpose

This note closes the chapter by comparing the models, mechanisms, and commands covered so far. The goal is not to declare one system better. It is to give you a map: when you meet a Windows access check, you should know which Linux idea it resembles, and when you read a Linux permission problem, you should know the Windows equivalent.

Comparison also reveals shared principles. Both systems place the decision in the kernel. Both use groups to scale policy. Both layer mandatory checks over discretionary ones. Both depend on correct configuration and auditing. See [[Access-Control-Fundamentals]] and [[Reference-Monitor]].

> [!note+] Use this as an index
>
> Each row links to a note with the full explanation. The tables here are for navigation and review, not a replacement for the detailed chapters.

## Depth level 1: models compared

### Four families

The classic families are discretionary, mandatory, role based, and attribute based control. Discretionary control puts the owner in charge. Mandatory control applies a central policy. Role based control inserts roles between users and rights. Attribute based control evaluates rules over properties of the request. See [[DAC]], [[MAC]], [[RBAC]], and [[ABAC]].

| Model | Decision basis | Strength | Weakness |
|---|---|---|---|
| DAC | Owner rules | Simple, familiar | Owner can over grant |
| MAC | Labels and policy | Strong isolation | Complex to manage |
| RBAC | Assigned role | Manageable at scale | Role creep |
| ABAC | Attributes and rules | Context aware | Hard to prove correct |

### Principles that cut across models

Least privilege, separation of duties, default deny, and complete mediation apply regardless of model. They are properties of a good design, not alternative models. See [[Least-Privilege]], [[Separation-of-Duties]], [[Default-Deny]], and [[Complete-Mediation]].

```mermaid
flowchart TD
    A["Models describe the rule form"] --> B["DAC MAC RBAC ABAC"]
    C["Principles describe rule quality"] --> D["Least privilege, default deny, complete mediation"]
    D --> E["Enforced by reference monitor in kernel"]
    B --> E
```

The diagram separates the form of the rules from their quality. A system can use any model and still violate the principles.

## Depth level 2: internals compared

### Subject and object

Linux represents a subject with process credentials: real and effective UIDs, GIDs, supplementary groups, and capabilities. It represents an object with file metadata and optional ACLs or labels. Windows represents a subject with an access token holding SIDs and privileges. It represents an object with a security descriptor holding a DACL, SACL, owner, and label. See [[Process-Credentials-Linux]], [[Windows-Access-Tokens]], and [[Security-Descriptors]].

### The decision steps

Both systems perform the same logical steps. They identify the subject, identify the object, apply a mandatory check, evaluate discretionary rules, and return a reference carrying the granted rights. See [[Authorization]].

| Step | Linux | Windows |
|---|---|---|
| Subject | Effective UID, GIDs, capabilities, label | Token SIDs, privileges, integrity |
| Object | Owner UID, GID, mode, ACL, label | Descriptor owner, DACL, SACL, label |
| Mandatory check | SELinux or AppArmor hook | Integrity level comparison |
| Discretionary check | Owner, group, other or POSIX ACL | Ordered DACL entries |
| Result | File descriptor or handle with rights | Handle with access mask |

### Identity storage

Linux account data lives in `/etc/passwd`, `/etc/shadow`, and `/etc/group` or a directory service. Windows local accounts live in the SAM database or in Active Directory. Both resolve names to numeric or structured identifiers at login, and both freeze parts of the identity in a token or credential set. See [[etc-passwd]], [[etc-shadow]], [[etc-group]], and [[Windows-SIDs]].

## Depth level 3: security compared

### Privilege mechanisms

Linux offers set-user-ID, set-group-ID, file capabilities, and sudo. Windows offers token privileges, user rights assignment, UAC, and elevated tokens. Each mechanism can be abused if it is broader than needed. See [[SUID]], [[Linux-Capabilities]], [[Sudo-Architecture]], [[Windows-Privileges]], and [[UAC]].

### Confinement

Linux uses SELinux and AppArmor for mandatory confinement. Windows uses integrity levels, restricted tokens, and AppContainer. Both support sandboxing of untrusted code such as browsers. See [[SELinux-Architecture]], [[AppArmor-Architecture]], [[Windows-Mandatory-Integrity-Control]], and [[Application-Sandboxing]].

### Failure modes

Weak permissions, stale accounts, privileged binaries with flaws, misordered rules, and unpatched kernel bugs are common on both. Escalation chains combine several. See [[Privilege-Escalation-AC]] and [[Access-Control-Auditing]].

## Depth level 4: commands compared

### Everyday inspection

| Task | Linux | Windows |
|---|---|---|
| Current identity | `id`, `whoami` | `whoami /user`, `whoami /groups` |
| Privileges | `getpcaps` | `whoami /priv` |
| Object metadata | `ls -l`, `getfacl`, `ls -Z` | `Get-Acl`, `icacls` |
| Elevated command | `sudo command` | Run as Administrator |
| Audit records | `ausearch`, `aureport` | `Get-WinEvent`, `wevtutil` |
| Mandatory state | `getenforce`, `aa-status` | Integrity SID in `whoami /groups` |

Every command in this table is explained in its own note. Use read only forms first and keep changes in a lab.

### Change commands

Linux uses `chmod`, `chown`, `chgrp`, `setfacl`, `setcap`, and `visudo`. Windows uses `icacls`, `Set-Acl`, `secedit`, and group policy. All can cause denial of service or exposure if applied wrongly. Snapshot the current state, change one object, and verify. See [[Linux-File-Permissions]] and [[NTFS-Permissions]].

## Depth level 5: advanced comparison

### Mandatory control philosophy

SELinux applies type enforcement across the whole system and default denies. Windows mandatory integrity control uses a single ordered level and mainly blocks writes up. AppArmor applies path based profiles only to confined programs. These are different points on a spectrum from coarse to fine and from optional to universal. See [[MAC]] and [[SELinux-Policy]].

### Policy management

Linux policy is often local files plus modules loaded into the kernel. Windows policy is centralised through group policy and directory services. Distributed environments favour central policy; small installations favour local control. Zero trust architectures push both toward continuous evaluation. See [[ABAC]].

### Performance and caching

Both systems cache decisions. Windows tokens snapshot group membership at logon. Linux security modules cache label decisions. Invalidation on policy change is essential. This is why a change in rights often needs a new session. See [[Windows-Access-Tokens]].

### Choosing controls

A practical design uses several layers: standard user accounts, least privilege, narrow object rules, mandatory confinement for high risk programs, strong authentication, and centralised auditing. No single layer is sufficient. The comparison shows that Linux and Windows give you different tools for the same defence in depth strategy.

## Final comparison table

| Area | Linux | Windows |
|---|---|---|
| Access model base | Owner, group, other | DACL with allow and deny |
| Subject identity | UIDs, GIDs, capabilities | SIDs, privileges, integrity |
| Mandatory layer | SELinux or AppArmor | Integrity levels and AppContainer |
| Elevation | sudo, set-user-ID | UAC, Run as Administrator |
| Audit | audit subsystem, auditd | Security log, SACL, Sysmon |
| Inheritance | Default ACL, SGID | Inherited ACEs |
| Special bits | SUID, SGID, sticky | Token flags and control flags |
| Configuration scale | Local files or directory | Group policy and directory |

## Authentication compared

Access control begins with identity, so a comparison is incomplete without the authentication layer. Linux uses PAM, a configurable stack of modules shared by login programs. Windows uses the Local Security Authority with authentication packages, Kerberos in domains, and NTLM in workgroups. Both resolve a presented identity to a security context that later checks use. See [[PAM-Architecture]] and [[Identification-and-Authentication]].

| Aspect | Linux | Windows |
|---|---|---|
| Framework | Pluggable authentication modules | Local Security Authority packages |
| Local credential store | Shadow file hashes | SAM database or directory |
| Network protocol | Often Kerberos through PAM | Kerberos in a domain |
| Multi factor support | PAM modules | Smart card, Windows Hello, certificates |
| Session result | Process credentials | Logon session and token |

The design difference is where policy lives. Linux spreads it across small files in `/etc/pam.d`, so an administrator can rearrange modules per service. Windows centralises it in protected subsystems and group policy. Neither is inherently stronger; configuration determines the result.

## Auditing compared

Both systems record security events, but the structures differ. Linux uses a kernel audit subsystem with rules loaded through `auditctl` and records written by `auditd`. Windows uses the Security event log, with SACL entries on objects to select which accesses are recorded, and Sysmon for process and network detail. See [[Accounting-and-Auditing]] and [[SACL-and-Auditing]].

A useful comparison is how each handles the original identity after elevation. Linux audit records an audit UID that preserves the login identity even when a set-user-ID program changes the effective UID. Windows records the user SID and, for impersonation, additional fields that identify the client. Both aim to answer who initiated an action, not only which identity performed it.

## Policy scope compared

Linux policy is often local: files under `/etc`, sudoers rules, and policy modules loaded into the kernel. Central management is available through directory services and configuration tools, but the default is a standalone machine. Windows policy is designed for central management from the start: group policy applies settings to many machines, and Active Directory holds accounts and groups. This shapes how each system is administered. A small lab is easier on Linux; a thousand managed desktops are easier with Windows group policy.

## Choosing a control set

A practical design does not depend on one mechanism. Use standard user accounts for daily work, narrow object rules, mandatory confinement for programs that process untrusted input, and centralised logging. On Linux that means file modes or ACLs, capabilities, SELinux or AppArmor, and the audit subsystem. On Windows it means groups and DACLs, UAC and privileges, integrity levels and AppContainer, and the Security log with Sysmon. The tools differ but the defence in depth strategy is identical.

## Worked comparison: a permission failure

A user cannot write to a shared file. On Linux the analyst checks the effective user ID and groups with `id`, the numeric owner and group with `ls -ln`, the mode with `stat`, and then `getfacl` and `ls -Z` for extra layers. One class of bits applies; rights do not combine across owner, group, and others. On Windows the analyst checks the token with `whoami /groups` and `whoami /priv`, then the descriptor with `Get-Acl` and its SDDL form. The DACL is walked in order, the integrity level is compared, and effective access is computed across all matching groups. The two investigations ask the same questions though the commands differ: which identity is active, which rules apply to the object, which mandatory layer might override, and what the decision was.

## Study path through the chapter

Readers moving between the two platforms benefit from a deliberate order. Start with [[Subjects-and-Objects]] and [[Permissions-and-Policies]] for the shared vocabulary. Then read the mechanism notes in pairs: [[Linux-File-Permissions]] with [[NTFS-Permissions]], [[Process-Credentials-Linux]] with [[Windows-Access-Tokens]], [[SUID]] and [[Linux-Capabilities]] with [[UAC]] and [[Windows-Privileges]], and [[SELinux-Architecture]] with [[Windows-Mandatory-Integrity-Control]]. Finish with [[Access-Control-Auditing]] and [[Privilege-Escalation-AC]], which apply the whole chapter. This pairing prevents the common mistake of learning one platform and assuming the other is a variation of it.

## Why the differences persist

The two systems grew from different histories. Unix was designed for time sharing and made ownership and simple modes the core idea, adding flexibility later through access control lists and security modules. Windows NT was designed with a uniform object manager and security descriptors from the start, carrying an ordered list of entries for every object. Neither design was an accident; each reflects the problems its designers faced. Understanding the history explains why certain concepts feel natural on one platform and awkward on the other. It also warns against importing a fix from one system without checking whether the underlying model supports it. A Windows style deny entry does not exist in POSIX access control lists, and a set-user-ID bit has no direct Windows equivalent.

## Common mistakes when translating between systems

- Assuming Windows deny entries behave like POSIX ACL entries.
- Expecting Linux group changes to work like Windows group changes. Both usually need a new session.
- Treating root and Administrator as identical in every respect.
- Skipping the mandatory layer because the discretionary rules look correct.

## Summary

Linux and Windows solve the same access-control problem with different structures. Linux compares credentials with file metadata; Windows compares tokens with descriptors. Models, principles, and failure modes are shared. Use the mapping in this note to move between platforms, and rely on the dedicated notes for detail. The differences persist for historical reasons, so do not assume a fix from one platform transfers unchanged to the other. When you investigate a failure, ask the same four questions on either system: which identity is active, which rules are attached to the object, which mandatory layer might override, and what decision was recorded. Pair the notes when you study, and test denial cases on both platforms rather than only the allowed path.


## Scenario review

Translation between platforms is the main skill this comparison is meant to build.

Work through the following short cases. Each one asks you to apply the rules from this note rather than repeat a definition. Write your answer in one or two sentences, then check it against the relevant section.

### Case 1

A denial occurs on Linux and the equivalent on Windows; compare which facts each investigation needs.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

### Case 2

A Windows deny rule is copied into a POSIX ACL; explain why it behaves differently.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

### Case 3

A new administrator must review both platforms; list the paired notes to read.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

## References

- [Linux kernel documentation](https://www.kernel.org/doc/html/latest/) — Linux Kernel Organization. Accessed 2026-11-25.
- [Microsoft Learn: Windows security](https://learn.microsoft.com/en-us/windows/security/) — Microsoft. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
- [MITRE ATT&CK: Privilege Escalation](https://attack.mitre.org/tactics/TA0004/) — MITRE. Accessed 2026-11-25.
- [[Access-Control-Fundamentals]] and [[Reference-Monitor]].
