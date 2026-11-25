---
title: /etc/passwd
aliases:
  - etc-passwd
  - Password File
tags:
  - operating-system-security
  - access-control
  - linux
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# /etc/passwd

> [!info]+ Key idea
>
> `/etc/passwd` is the local account database that maps user names to numeric user IDs, primary group IDs, home directories, and login shells. Despite its name, it normally does not store password hashes; those live in `/etc/shadow`.

## Introduction and purpose

Every local Linux account has a line in `/etc/passwd`. The file is plain text and readable by all users, because many programs need to translate a numeric UID into a name. When `ls -l` prints an owner name, it reads this file. When a shell expands `~`, it reads the home directory field. The file is therefore a core part of identity handling.

The name is historical. Originally the file did contain hashed passwords. Modern systems moved the hashes to `/etc/shadow` so that any user cannot read them. The password field in `/etc/passwd` is now usually a placeholder. Understanding this history clears up a common misconception.

> [!note]+ World readable by design
>
> `/etc/passwd` typically has mode 644. That is not a mistake: name lookup must work for all users. No secret should be stored in it. See [[etc-shadow]] for where secrets live.

## Depth level 1: fundamentals

### The seven fields

Each line has seven fields separated by colons.

1. User name, used at login.
2. Password placeholder, often `x`.
3. Numeric user ID (UID).
4. Numeric primary group ID (GID).
5. General information or comment, often the full name.
6. Home directory path.
7. Login shell path.

A line might look like `alice:x:1001:1001:Alice Example:/home/alice:/bin/bash`. Treat this as an illustration of the format; actual values depend on the machine.

### Special values

A shell field of `/usr/sbin/nologin` or `/bin/false` prevents interactive login. An empty shell field may use a default. A home directory of `/nonexistent` is sometimes used for service accounts. A password field containing `x` means the hash is in the shadow file; a field beginning with `!` or `*` usually means the account cannot be logged into with a password.

### System and regular accounts

System accounts usually have low UIDs and no login shell. Regular users usually have UIDs of 1000 or higher and a real shell. The root account has UID 0. Recognising these patterns helps you spot an unusual entry.

## Depth level 2: technical internals

### How programs read the file

Programs do not usually open `/etc/passwd` directly. They call library functions such as `getpwnam` to look up a name or `getpwuid` to look up an ID. These functions consult the name service switch configuration, which lists sources in order. The default source is files, meaning `/etc/passwd`, but a system may use LDAP or SSSD. See [[Linux-Users-and-Groups]].

The kernel does not read the file during a permission check. It stores numeric IDs in process credentials. The file is used when a name must be resolved to a number at login, or when a number must be displayed as a name. See [[Process-Credentials-Linux]].

### Relationship to shadow and group

The account is split across files for security. `/etc/passwd` holds non-secret data. `/etc/shadow` holds the password hash and ageing fields, restricted to root. `/etc/group` holds group membership. A consistent account requires entries in the right files. See [[etc-shadow]] and [[etc-group]].

```mermaid
flowchart TD
    A["Login program receives a name"] --> B["Query name service for passwd entry"]
    B --> C["Get UID and primary GID"]
    C --> D["Read shadow entry for password hash"]
    D --> E["PAM verifies the secret"]
    E --> F["Read group database for supplementary groups"]
    F --> G["Create process credentials"]
```

The flow shows that passwd answers identity questions and shadow answers authentication questions. The two are consulted at different stages.

## Depth level 3: security analysis

### Unauthorised account creation

An attacker who can write to `/etc/passwd` can create a new account or change an existing UID. A new line with UID 0 creates another root account. A changed shell field can enable login for a service account. Protect the file with mode 644 and root ownership, and audit changes to it.

### Unexpected UID zero

Audit for every line whose third field is 0. Only root should normally appear. A second UID 0 account is a classic persistence technique. See [[Linux-UID-and-GID]].

### Stale accounts

Accounts for former employees or removed services often remain. They may still hold group memberships or authorized keys. Review the file periodically and lock or remove accounts that are no longer used. Compare with an authoritative list of approved accounts.

### Detection

Use file integrity monitoring or audit rules to watch the file. A rule such as `auditctl -w /etc/passwd -p wa -k identity_change` records writes and attribute changes. See [[Accounting-and-Auditing]] and [[Access-Control-Auditing]].

## Depth level 4: practical implementation

Use a disposable Linux lab. Reading the file is safe; editing it should be done with dedicated tools.

### Inspecting the file safely

```bash
# Show all local accounts with name, UID, GID, and shell
cut -d: -f1,3,4,7 /etc/passwd

# Show only accounts with UID 0
awk -F: '$3 == 0 {print $1, $3}' /etc/passwd

# Show accounts that have a real login shell
awk -F: '$7 !~ /(nologin|false)$/ {print $1, $7}' /etc/passwd
```

- `cut -d: -f1,3,4,7` splits on colons and prints name, UID, GID, and shell.
- `awk -F: '$3 == 0 {print $1, $3}'` prints lines whose third field equals zero. `-F:` sets the field separator.
- The second awk filters out shells ending in nologin or false, which reveals accounts able to log in interactively.

Expected output is a list of accounts. On a typical system you will see root plus system accounts and one or two regular users. No special rights are needed.

### Adding and modifying an account

```bash
# Create a user with a home directory and shell
sudo useradd -m -s /bin/bash alice

# Set the password, which writes to the shadow file
sudo passwd alice

# Change the login shell using a dedicated tool
sudo usermod -s /usr/sbin/nologin alice

# Verify the entry
grep '^alice:' /etc/passwd
```

- `useradd -m -s /bin/bash alice` creates the entry, home directory, and shell.
- `passwd alice` writes a hash to `/etc/shadow`.
- `usermod -s` changes the shell field. Using `usermod` is safer than editing the file by hand because it checks consistency.
- `grep '^alice:'` shows the resulting line.

Expected output is the new passwd line. Common errors include an existing user name or a shell path that does not exist. These commands change system state, so keep them in the lab. See [[etc-shadow]].

## Depth level 5: advanced topics

### Name service switch

The file `/etc/nsswitch.conf` controls lookup sources. A line beginning with `passwd:` might read `files systemd sss`, meaning the system checks local files, then systemd, then SSSD. The order matters: the first match wins. This design lets a machine keep a local root account while sourcing regular users from a directory.

### Consistency and locking

Because several programs may modify account data, utilities use locking to avoid conflicting writes. Editing the file directly with a text editor can bypass these safeguards. Use `vipw`, `useradd`, `usermod`, and `userdel` instead. `vipw` locks the file while editing and checks syntax on save.

### Account expiry and shadow

`/etc/passwd` does not hold expiry information. Password ageing and account locking are stored in `/etc/shadow`. A user may appear valid in passwd but be locked in shadow. Always check both when diagnosing a login failure. See [[etc-shadow]].

### Auditing best practice

Record the approved baseline of accounts and compare regularly. Alert on new UID 0 entries, changed shells for system accounts, and new accounts with home directories outside expected locations. Combine with monitoring of `/etc/group` for new privileged group members. See [[Linux-Users-and-Groups]].

## Worked example: finding a hidden root account

An administrator suspects a backdoor account. Run `awk -F: '$3 == 0 {print}' /etc/passwd`. The expected result is a single line for root. If a second line appears with a different name, investigate immediately: check its home directory, shell, last login time, and any SSH keys. Look at recent audit records for changes to the file. Remove the account only after preserving evidence. This is a direct use of the file format in incident response.

## Field reference table

| Field | Example | Meaning | Security note |
|---|---|---|---|
| Name | alice | Login name | Must be unique |
| Password | x | Pointer to shadow entry | Never store a hash here |
| UID | 1001 | Numeric identity | 0 is superuser |
| GID | 1001 | Primary group | Selects default group for files |
| Comment | Alice Example | Descriptive text | No security effect |
| Home | /home/alice | Home directory | Check for unexpected paths |
| Shell | /bin/bash | Login shell | nologin blocks interactive use |

## Name lookup and caching

Programs rarely open `/etc/passwd` directly. They call library functions that consult the name service switch configuration. The order of sources matters: the first source that returns a match wins. A typical order is files, then systemd, then a directory service. This lets a machine keep a local root entry while sourcing regular accounts from a central directory. It also means the same user name may resolve differently on two hosts if the source order differs.

Caching is used to survive temporary directory outages. A cached account entry may persist after the account has been removed from the directory. This affects access decisions indirectly: a process started from a cached identity will carry IDs that no longer appear in the authoritative store. When troubleshooting an identity problem, check both the configured sources and any cache. See [[Linux-Users-and-Groups]].

## Field level security review

A structured review of the file asks a question about each field. The name should be unique and follow a naming convention. The password field should be a placeholder such as x, never a hash. The UID should not be zero for any account other than root, and regular users should be in the expected numeric range. The primary GID should reference a group that exists. The comment field should not contain sensitive data because the file is world readable. The home directory should be in an expected location and should not point to a writable shared path. The shell should be a real shell only for accounts that need interactive use.

Each of these checks can be automated with a short script. The output is a list of lines that deviate from policy. Review each deviation rather than assuming it is wrong: a service account legitimately has a nologin shell and a home under a system path. Document approved exceptions so the next review does not repeat them. See [[Access-Control-Auditing]].

## Recovery considerations

Because the file is central to identity, a corrupt entry can prevent logins across the system. Keep a known good copy offline and use `vipw` for edits so that the file is locked and syntax is checked. If a system becomes unbootable because of a bad entry, recovery usually involves booting from external media and correcting the file. Full disk encryption and boot integrity protect against offline tampering, but they also make emergency recovery harder. Plan both. See `02-Boot-Security/` in this vault.





## Applied practice

The best way to make the ideas in /etc/passwd stick is to observe them in a disposable lab. Use a virtual machine with a snapshot you can restore, and never practise on a host you depend on. Record what you see before you change anything, because the first question in any investigation is what the configuration was at the time of the failure.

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

Central account sources can make a local line only one part of the identity picture.

This limitation does not make the mechanism useless. It defines the job it can do and the jobs that must be handled elsewhere. A secure design assumes each layer has a gap and places an independent control beside it. When you review a system, name the gap explicitly and identify the control that covers it. If no control covers it, record that as a finding rather than assuming some other layer will catch the problem.

The same habit helps during troubleshooting. A refusal may come from the layer you are inspecting or from an adjacent one. Check the adjacent controls before you widen a rule, because a broad rule applied to the wrong layer creates exposure without fixing the denial.

### Related notes

- [[etc-shadow]] covers a related part of the same decision and is worth reading next.
- [[etc-group]] covers a related part of the same decision and is worth reading next.
- [[Linux-UID-and-GID]] covers a related part of the same decision and is worth reading next.
- [[Linux-Users-and-Groups]] covers a related part of the same decision and is worth reading next.

Read the related notes in sequence when you first meet this subject. On a second pass, use them as a checklist: each one asks a question that this note may not answer.

### Final checks

1. Can you state the subject side and the object side of the decision in your own words?
2. Can you name the layer that makes the final allow or deny decision?
3. Can you list one command that inspects the current configuration without changing it?
4. Can you describe one way the mechanism can be bypassed or misconfigured?
5. Can you name the log record that would prove a decision was made?

If any answer is uncertain, return to the internals section and work through the flow again before moving on.

## Scenario review

Names are for people and numeric identifiers are for the kernel, and this file connects them.

Work through the following short cases. Each one asks you to apply the rules from this note rather than repeat a definition. Write your answer in one or two sentences, then check it against the relevant section.

### Case 1

A second account with UID zero appears; describe the investigation.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

### Case 2

An entry has a nologin shell; explain what it means for the account.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

### Case 3

A name cannot be resolved by a tool; list the sources to check.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

## Review questions and key terms

### Key terms

- UID: numeric user identity used by the kernel
- Primary GID: default group for files created by the user
- Login shell: program started for an interactive session
- Placeholder: the x in the password field that points to the shadow file
- Name service switch: configuration that orders account lookup sources
- vipw: a tool that edits the file with locking and syntax checks

### Review questions

1. What are the seven fields of a passwd line?
2. Why is the file world readable by design?
3. How do you find an unexpected account with UID zero?
4. Why should vipw be used instead of a text editor?
5. How does name service switch change account resolution?

Answering these questions without looking back is a good test of understanding. If an answer is uncertain, revisit the corresponding section before moving to the next note.

## Common mistakes and misconceptions

- Believing `/etc/passwd` stores password hashes on a modern system.
- Editing the file directly instead of using account tools.
- Ignoring a second account with UID 0.
- Assuming an account is usable without checking the shadow entry.

## Summary

`/etc/passwd` maps names to UIDs, primary GIDs, home directories, and shells in seven colon separated fields. It is world readable on purpose and holds no password hashes. Use account tools to modify it, audit changes, and check for unexpected UID 0 entries and login shells.

## References

- [passwd(5) — Linux manual page](https://man7.org/linux/man-pages/man5/passwd.5.html) — Linux man-pages project. Accessed 2026-11-25.
- [nsswitch.conf(5) — Linux manual page](https://man7.org/linux/man-pages/man5/nsswitch.conf.5.html) — Linux man-pages project. Accessed 2026-11-25.
- [Linux kernel documentation: UIDs and GIDs](https://www.kernel.org/doc/html/latest/admin-guide/uids-gids.html) — Linux Kernel Organization. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5, AC-2](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
- [[etc-shadow]] and [[Linux-Users-and-Groups]].
