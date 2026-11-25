---
title: /etc/group
aliases:
  - etc-group
  - Group Database
tags:
  - operating-system-security
  - access-control
  - linux
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# /etc/group

> [!info]+ Key idea
>
> `/etc/group` is the local database that defines groups, their numeric group IDs, and their members. Group membership supplies the supplementary group list in a process, which the kernel uses to select group permission bits.

## Introduction and purpose

Groups make permissions manageable. Instead of granting a right to each user, an administrator grants it to a group and adds users to that group. The local definition of those groups lives in `/etc/group`. The file is world readable because programs need to resolve group names and memberships.

The file is only one source of group data. A system may also use LDAP or SSSD through the name service switch. In that case, some groups exist only in a directory. Understanding both the file format and the lookup process is necessary to diagnose group related permission problems. See [[Linux-Users-and-Groups]].

## Depth level 1: fundamentals

### The four fields

Each line has four colon separated fields.

1. Group name.
2. Group password placeholder, usually `x` or empty.
3. Numeric group ID (GID).
4. Comma separated list of member user names.

A line might look like `developers:x:1002:alice,bob`. Treat this as an illustration; real names and IDs vary.

### Primary and supplementary groups

A user's primary group is recorded in `/etc/passwd`, not in `/etc/group`. A supplementary group is recorded in the member list of a group line. When a user logs in, the system collects both and attaches them to the process credentials. See [[Linux-UID-and-GID]].

### Group passwords

The second field is a legacy feature. Group passwords allowed a user to join a group temporarily by supplying a password. This is rarely used and is usually disabled. Modern systems leave the field as a placeholder. Do not rely on group passwords as a security control.

## Depth level 2: technical internals

### How membership is gathered

At login, the system looks up the user's primary GID in `/etc/passwd` and then scans group sources for lines listing the user as a member. The result is a list of supplementary GIDs stored in the process credentials. The kernel uses this list on every permission check. See [[Process-Credentials-Linux]].

The group database is not consulted during the check itself. Changing `/etc/group` does not alter an existing process. A new login is required. This explains why adding a user to a group appears to have no effect until they sign out and back in.

### Group ID resolution

Programs call library functions such as `getgrnam` and `getgrgid` to translate between names and IDs. These functions consult the sources listed in `/etc/nsswitch.conf`. A group that exists only in a directory will not appear in `/etc/group`, but programs can still resolve it.

```mermaid
flowchart TD
    A["User logs in"] --> B["Read primary GID from passwd entry"]
    B --> C["Scan group sources for member entries"]
    C --> D["Build supplementary GID list"]
    D --> E["Store list in process credentials"]
    E --> F["Kernel uses list for permission checks"]
```

The diagram shows why group membership is a snapshot. Steps B through D happen at login; step F uses the stored result.

### Special groups

Some groups grant powerful capabilities by convention. The sudo or wheel group permits elevation. The adm group often allows reading system logs. Device groups such as disk or dialout grant access to hardware. Membership in these groups should be audited as carefully as administrative rights. See [[Sudo-Architecture]].

## Depth level 3: security analysis

### Privilege creep through groups

Users collect group memberships over time. A person who moved departments may retain access to the old team's files. This is privilege creep. Review group membership against current roles and remove stale entries. See [[Least-Privilege]].

### Unauthorised membership changes

An attacker who can modify `/etc/group` can join a privileged group. Protect the file with root ownership and appropriate mode, and audit changes. Adding a user to the sudo group is equivalent to granting administrative power on many systems.

### Empty or duplicate GIDs

Multiple groups can share a GID, which makes name resolution ambiguous and complicates audits. An empty member list is normal for a group used only as an owner. Unexpected duplicates deserve investigation.

### Detection

Audit rules that watch `/etc/group` with write and attribute permissions catch changes. Windows equivalents include monitoring membership in privileged groups. Alert on additions to sudo, wheel, or device groups. See [[Access-Control-Auditing]].

## Depth level 4: practical implementation

Use a disposable Linux lab. These commands inspect group data; modification commands should stay in the lab.

### Inspecting groups

```bash
# Show all groups with name, GID, and members
cut -d: -f1,3,4 /etc/group

# Find groups that contain a specific user
grep -w alice /etc/group

# Show group memberships by name for the current user
groups

# Show numeric and named groups for the current user
id
```

- `cut -d: -f1,3,4` prints name, GID, and member list.
- `grep -w alice /etc/group` finds lines where alice appears as a whole word. This catches supplementary memberships but not the primary group, which is in passwd.
- `groups` lists the current user's group names.
- `id` shows numeric GIDs and names.

Expected output is a list of groups. A common error is assuming `grep` finds the primary group; it does not. Check `/etc/passwd` for that. See [[etc-passwd]].

### Managing group membership

```bash
# Create a group and add a user
sudo groupadd projectlab
sudo usermod -aG projectlab alice

# Show the result in the group file
grep '^projectlab:' /etc/group

# Show the user's groups after a new login
id alice
```

- `groupadd projectlab` creates the group.
- `usermod -aG projectlab alice` appends alice to the supplementary group. The `-a` flag must accompany `-G`; otherwise other memberships are replaced.
- `grep '^projectlab:'` shows the member list.
- `id alice` verifies the membership. An already running session may not show the new group.

Expected output includes alice in the member list and in the `id` output after a fresh login. Common errors include a missing group or omitting `-a`. Keep these commands in the lab. See [[Linux-Users-and-Groups]].

## Depth level 5: advanced topics

### Directory backed groups

In large environments, groups are defined in a directory and resolved through SSSD or LDAP. The member list may not appear in `/etc/group` at all. Nested groups are possible: a group may contain another group as a member. Some systems expand nested groups at login; others do not. Test the behaviour of your environment before relying on nested membership.

### Group ownership of files

A file's owning group affects access through the group permission bits. The set-group-ID bit on a directory causes new files to inherit the directory's group. This is a common way to manage shared project directories. See [[SGID]].

### Effective group ID and supplementary groups

Permission checks use the effective GID and all supplementary GIDs. Rights are not combined across owner, group, and other triples, but they are combined across all matching group entries in an access control list. See [[POSIX-ACLs]].

### Auditing group changes

Record membership changes with the identity of the administrator who made them. A change to a privileged group should trigger an alert and a ticket. Periodic recertification confirms that each member still needs the right. See [[Accounting-and-Auditing]].

## Worked example: diagnosing a group permission failure

A user can read a file but expects to write it. Check `id` to list the user's effective GID and supplementary groups. Check `ls -ln` on the file to see its numeric owning group. If the user's group list does not include the file's group, the group bits do not apply and the others bits decide. Look at `/etc/group` to see whether the user is listed. If the membership was just added, start a new login session. Finally check `getfacl` in case an access control list overrides the mode bits. See [[Linux-File-Permissions]].

## Field reference table

| Field | Example | Meaning | Security note |
|---|---|---|---|
| Name | developers | Group name | Used in rules and displays |
| Password | x | Legacy group password | Usually unused |
| GID | 1002 | Numeric group identity | Used by kernel |
| Members | alice,bob | Supplementary members | Grants group rights |

## Groups in authentication and authorization

Groups serve two distinct roles. In authentication and session setup, group membership is collected into the process credential list. In authorization, that list is compared with file group ownership and access control list entries. Confusing the two leads to errors. A user may be listed in a group in `/etc/group` yet not have the group in a running process, because the process started before the membership was added. The authorization check uses the credential list, not the file it came from. See [[Process-Credentials-Linux]].

Group membership also affects privileged tools. Sudo rules can apply to groups, so adding a user to a sudo group effectively grants administrative power. Device groups such as disk, tape, or dialout grant access to hardware nodes whose file modes are set for the group. Membership in these groups is equivalent to a powerful right and should be reviewed as such. See [[Sudo-Architecture]] and [[Least-Privilege]].

## Nested groups and directory sources

Local `/etc/group` entries cannot contain another group as a member. Directory services can. A user may belong to a group that is a member of another group, and the effective list depends on whether the system expands nesting at login. Some systems do, some do not, and caching can delay the effect. Before relying on nested groups for access, test with a real login and `id`. Do not assume that a nested membership grants a right until you have observed it in a token. See the name service switch discussion in [[Linux-Users-and-Groups]].

## Auditing group changes

Record the administrator identity, the group, the member added or removed, and the reason. Group membership changes are high value events because one edit can affect many objects. Alert on additions to privileged groups and on changes outside a maintenance window. Review membership quarterly even without alerts. A stale member who changed role months ago is invisible to event monitoring but visible to a periodic review. See [[Access-Control-Auditing]].

## Worked example: a shared project group

A team needs a shared directory where every member can read files and only creators can delete them. The administrator creates a group, adds the members, sets the directory group with `chgrp`, sets mode 2770 so that new files inherit the group, and adds the sticky bit with `chmod 1770` so members cannot delete each other's files. Members set a umask of 007 so new files are group writable. When a new member joins, adding them to the group is enough; no file permissions change. When a member leaves, removing them from the group ends their access after their next login. This is a routine use of group membership to express a policy. See [[SGID]] and [[Sticky-Bit]].

## Comparison with Windows groups

Linux stores group membership in `/etc/group` or a directory service and resolves it to numeric GIDs at login. Windows stores group membership in SIDs held in an access token. Both freeze membership at logon, so a change needs a new session on either platform. Linux groups are used for file modes and access control lists; Windows groups appear in access control entries and user rights assignment. A group that grants administrative power exists on both: sudo and wheel on Linux, Administrators on Windows. See [[Windows-SIDs]] and [[Sudo-Architecture]].





## Applied practice

The best way to make the ideas in /etc/group stick is to observe them in a disposable lab. Use a virtual machine with a snapshot you can restore, and never practise on a host you depend on. Record what you see before you change anything, because the first question in any investigation is what the configuration was at the time of the failure.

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

Directory backed groups may not appear in the local file and may expand nesting differently.

This limitation does not make the mechanism useless. It defines the job it can do and the jobs that must be handled elsewhere. A secure design assumes each layer has a gap and places an independent control beside it. When you review a system, name the gap explicitly and identify the control that covers it. If no control covers it, record that as a finding rather than assuming some other layer will catch the problem.

The same habit helps during troubleshooting. A refusal may come from the layer you are inspecting or from an adjacent one. Check the adjacent controls before you widen a rule, because a broad rule applied to the wrong layer creates exposure without fixing the denial.

### Related notes

- [[etc-passwd]] covers a related part of the same decision and is worth reading next.
- [[etc-shadow]] covers a related part of the same decision and is worth reading next.
- [[Linux-Users-and-Groups]] covers a related part of the same decision and is worth reading next.
- [[SGID]] covers a related part of the same decision and is worth reading next.

Read the related notes in sequence when you first meet this subject. On a second pass, use them as a checklist: each one asks a question that this note may not answer.

### Final checks

1. Can you state the subject side and the object side of the decision in your own words?
2. Can you name the layer that makes the final allow or deny decision?
3. Can you list one command that inspects the current configuration without changing it?
4. Can you describe one way the mechanism can be bypassed or misconfigured?
5. Can you name the log record that would prove a decision was made?

If any answer is uncertain, return to the internals section and work through the flow again before moving on.

## Scenario review

Group membership is collected once at login and then used for many later decisions.

Work through the following short cases. Each one asks you to apply the rules from this note rather than repeat a definition. Write your answer in one or two sentences, then check it against the relevant section.

### Case 1

A user is just added to a group; explain why the running session lacks the right.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

### Case 2

A group is deleted but files keep its GID; describe the symptom.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

### Case 3

A group grants device access; explain why membership is a privilege.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

## Review questions and key terms

### Key terms

- Primary group: the group recorded in a user account entry
- Supplementary group: a group listed in a group member field
- GID: numeric group identity used by the kernel
- Name service switch: configuration that orders sources for name lookup
- Nested group: a group that contains another group in a directory
- Privilege creep: accumulation of rights that are no longer needed

### Review questions

1. Where is a user primary group recorded?
2. Why does a group change require a new login session?
3. Which groups grant rights equivalent to administrative power?
4. How do nested groups behave differently across systems?
5. What should a group membership change record contain?

Answering these questions without looking back is a good test of understanding. If an answer is uncertain, revisit the corresponding section before moving to the next note.

## Common mistakes and misconceptions

- Looking for a user's primary group in `/etc/group`. It is in `/etc/passwd`.
- Using `usermod -G` without `-a`, which removes other memberships.
- Expecting a group change to affect a running process.
- Trusting group passwords as a security mechanism.

## Summary

`/etc/group` defines group names, GIDs, and supplementary members. Login collects the primary group from passwd and supplementary groups from this file, then stores the GID list in process credentials. Membership changes need a new session. Audit additions to privileged groups and review stale membership.

## References

- [group(5) — Linux manual page](https://man7.org/linux/man-pages/man5/group.5.html) — Linux man-pages project. Accessed 2026-11-25.
- [Linux kernel documentation: UIDs and GIDs](https://www.kernel.org/doc/html/latest/admin-guide/uids-gids.html) — Linux Kernel Organization. Accessed 2026-11-25.
- [nsswitch.conf(5) — Linux manual page](https://man7.org/linux/man-pages/man5/nsswitch.conf.5.html) — Linux man-pages project. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5, AC-2](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
- [[Linux-Users-and-Groups]] and [[SGID]].
