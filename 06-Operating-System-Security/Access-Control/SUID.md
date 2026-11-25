---
title: SUID
aliases:
  - SUID
  - Set User ID
tags:
  - operating-system-security
  - access-control
  - linux
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# SUID

> [!info]+ Key idea
>
> The set-user-ID bit makes an executable run with the effective user ID of the file's owner instead of the caller. It enables legitimate privilege elevation for tools such as `passwd`, but a flaw in a set-user-ID program can give an attacker the owner's power.

## Introduction and purpose

Some tasks need privilege that ordinary users should not have all the time. Changing your own password requires writing to `/etc/shadow`, which only root can write. Instead of making the whole session root, Linux lets a carefully written program run as root only while it performs that task. The set-user-ID bit, usually shortened to SUID, provides this.

When a user executes a file with the SUID bit set, the kernel changes the process effective user ID to the file's owner. The real user ID remains the caller, so the program can still identify who launched it. This is a controlled elevation, and it is one of the most powerful and most dangerous features of Unix permissions. See [[Linux-UID-and-GID]] and [[Process-Credentials-Linux]].

> [!warning]+ High value target
>
> A SUID binary owned by root runs with full power. Any bug that lets the caller influence a command, a path, or a memory write can become a privilege escalation. Inventory and review every SUID program. See [[Privilege-Escalation-AC]].

## Depth level 1: fundamentals

### What the bit changes

Normally a process effective UID equals the caller's UID. With SUID, the effective UID becomes the file owner's UID during execution. The saved set-user ID records the original effective UID so the program can switch back. The real UID stays as the caller. This lets a privileged program temporarily drop rights and restore them later.

### Where you see it

A long listing shows an `s` in the owner execute position instead of `x`, for example `-rwsr-xr-x`. If the owner execute bit is absent, an uppercase `S` appears, which is a misconfiguration. In octal notation the bit is 4000, so a mode of 4755 sets SUID on a world executable file.

### Familiar examples

The `passwd` command is typically SUID root so it can update the shadow file. The `sudo` command is typically SUID root so it can start a command as another user. Some system utilities use it to access protected devices. See [[Sudo-Architecture]] and [[etc-shadow]].

## Depth level 2: technical internals

### The exec transition

When a process calls `exec` on a file, the kernel builds new credentials. It checks the file mode for the SUID bit. If present and the file has an owner, the effective UID is set to that owner. The saved set-user ID is set to the new effective UID. The real UID is unchanged. See [[Process-Credentials-Linux]].

```mermaid
flowchart TD
    A["User executes a SUID file"] --> B["Kernel reads file owner and mode"]
    B --> C{"SUID bit set"}
    C -->|No| D["Effective UID stays as caller"]
    C -->|Yes| E["Effective UID becomes file owner"]
    E --> F["Saved set-user ID records owner"]
    F --> G["Real UID remains caller"]
    G --> H["Program runs with elevated effective rights"]
```

The separation of real and effective IDs is what allows a privileged program to verify who launched it while still using elevated rights.

### How the kernel checks permissions

Permission checks during the program's execution use the effective UID. A file owned by root with mode 600 is readable by a SUID root program because its effective UID is 0. The same file is not readable by the caller outside the program. This is exactly the intended elevation.

### Dropping privileges safely

A well written SUID program performs its privileged task early, then permanently drops privileges before handling untrusted input. It may call `setuid` to set all UIDs to the real user, or use capabilities to retain only what is needed. Once dropped, the privileges cannot be regained unless the saved set-user ID was preserved. See [[Linux-Capabilities]].

## Depth level 3: security analysis

### Common vulnerability classes

Several bug classes turn SUID into escalation.

- Path injection: the program uses a path supplied by the user without validating it, so a privileged write goes to an unintended file.
- Environment inheritance: variables such as `LD_PRELOAD` or `LD_LIBRARY_PATH` can change which library a program loads, though modern loaders ignore them for SUID binaries.
- Race conditions: the program checks then acts on a path that changes in between. See [[Complete-Mediation]].
- Shell invocation: the program calls a shell with user controlled input, allowing extra commands.
- Memory corruption: a buffer overflow in a root owned binary can execute code as root. See `04-Memory-Protection/` in this vault.

### Vulnerable patterns to avoid

A SUID shell script is dangerous because the interpreter may be influenced by environment variables. A SUID program that writes to a file whose path comes from a user is dangerous because of symbolic link attacks. A SUID program that keeps root rights while processing complex input exposes a large attack surface. The defensive rule is to minimise privileged code and drop rights early.

### Discovery by attackers

After gaining a foothold, attackers look for SUID binaries, especially unusual ones. A custom SUID program in a home directory is a common finding. Defenders should do the same inventory and remove unnecessary bits. See [[Privilege-Escalation-AC]].

### Detection

Audit rules can record execution of SUID programs and changes to the SUID bit. File integrity monitoring detects a new SUID file. Alert on a SUID binary appearing in a user writable directory. See [[Access-Control-Auditing]].

## Depth level 4: practical implementation

Use a disposable Linux lab. The following commands inspect SUID files and demonstrate the bit on a harmless local copy.

### Finding SUID files

```bash
# Find SUID files owned by root across the file system
find / -perm -4000 -user root -type f 2>/dev/null | head -n 30

# Show details of a known SUID program
ls -l /usr/bin/passwd

# Show SUID files in a specific lab directory
find /opt/lab -perm -4000 -type f -ls
```

- `find / -perm -4000` matches files with the SUID bit set. The leading dash means the bit must be present. `-user root` filters to root owned files, and `-type f` selects regular files.
- `2>/dev/null` hides permission errors from directories the user cannot read.
- `head -n 30` limits output.
- `ls -l /usr/bin/passwd` shows the mode with an `s` in the owner execute position.
- `find /opt/lab -perm -4000 -type f -ls` prints details of lab SUID files.

Expected output is a list of system binaries such as `passwd`, `sudo`, and `mount`. Exact names vary by distribution. No special rights are needed to search, though some directories will be skipped.

### Setting and clearing the bit safely

```bash
# Copy a harmless program into the lab
cp /bin/echo /opt/lab/suid-demo

# Set owner root and the SUID bit
sudo chown root:root /opt/lab/suid-demo
sudo chmod u+s /opt/lab/suid-demo

# Confirm the mode
ls -l /opt/lab/suid-demo

# Clear the bit after the demonstration
sudo chmod u-s /opt/lab/suid-demo
```

- `cp /bin/echo` copies a simple program.
- `chown root:root` sets the owner.
- `chmod u+s` sets the SUID bit using symbolic notation. The equivalent octal form is `chmod 4755`.
- `chmod u-s` clears it.

Expected output after setting is a mode such as `-rwsr-xr-x`. Keep this strictly in a disposable lab. Never create a SUID copy of a shell or interpreter. See [[SUID]] related reading in [[SGID]].

## Depth level 5: advanced topics

### SUID and file capabilities

Modern Linux supports file capabilities as a finer alternative. Instead of granting full root rights, a file can carry a single capability such as binding a low port. This reduces the damage if the program is compromised. See [[Linux-Capabilities]].

### Filesystem restrictions

Some file systems can be mounted with the `nosuid` option, which ignores SUID bits on that mount. This is a common hardening measure for directories writable by users, such as home directories or removable media. Check mount options when auditing.

### Container considerations

Containers often drop SUID binaries or run with a restricted capability set. A SUID root binary inside a user namespace maps to an unprivileged host UID, so its power is limited. Nevertheless, SUID inside a container can still affect other processes in the same container. See `03-Linux-Security/` in this vault.

### Formal review of SUID programs

Safety critical systems review each SUID program line by line. They verify that it validates all input, uses absolute paths, drops privileges early, and avoids environment dependent behaviour. This is expensive but justified for programs that run with full privilege.

## Worked example: auditing SUID binaries

An administrator wants to review SUID programs on a lab host. Run `find / -perm -4000 -type f 2>/dev/null` and save the list. Compare with an approved baseline. For each unexpected entry, identify the owner, check whether the file is writable by others, and determine whether the bit is justified. A root owned SUID file in a user writable directory is especially dangerous because a user could replace it. Remove the bit with `chmod u-s` after confirming the program does not need it. Document each decision. See [[Privilege-Escalation-AC]].

## SUID versus related bits

| Bit | Octal | On a file | On a directory |
|---|---|---|---|
| SUID | 4000 | Run as file owner | Ignored |
| SGID | 2000 | Run as file group | Inherit group on new files |
| Sticky | 1000 | Ignored | Restrict deletion to owner |

## Common mistakes and misconceptions

- Creating a SUID shell or script for convenience.
- Assuming a SUID program is safe because it is small.
- Ignoring SUID files outside standard system paths.
- Forgetting that a mount option such as nosuid disables the bit.

## Summary

The set-user-ID bit runs a program with the effective UID of its owner. It enables tools like `passwd` and `sudo` but turns any flaw in those programs into privilege escalation. Inventory SUID files, prefer file capabilities, drop privileges early, and mount user writable directories with nosuid.




## Applied practice

The best way to make the ideas in SUID stick is to observe them in a disposable lab. Use a virtual machine with a snapshot you can restore, and never practise on a host you depend on. Record what you see before you change anything, because the first question in any investigation is what the configuration was at the time of the failure.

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

A small flaw in a privileged program can expose everything its owner can do.

This limitation does not make the mechanism useless. It defines the job it can do and the jobs that must be handled elsewhere. A secure design assumes each layer has a gap and places an independent control beside it. When you review a system, name the gap explicitly and identify the control that covers it. If no control covers it, record that as a finding rather than assuming some other layer will catch the problem.

The same habit helps during troubleshooting. A refusal may come from the layer you are inspecting or from an adjacent one. Check the adjacent controls before you widen a rule, because a broad rule applied to the wrong layer creates exposure without fixing the denial.

### Related notes

- [[SGID]] covers a related part of the same decision and is worth reading next.
- [[Linux-Capabilities]] covers a related part of the same decision and is worth reading next.
- [[Process-Credentials-Linux]] covers a related part of the same decision and is worth reading next.
- [[Privilege-Escalation-AC]] covers a related part of the same decision and is worth reading next.

Read the related notes in sequence when you first meet this subject. On a second pass, use them as a checklist: each one asks a question that this note may not answer.

### Final checks

1. Can you state the subject side and the object side of the decision in your own words?
2. Can you name the layer that makes the final allow or deny decision?
3. Can you list one command that inspects the current configuration without changing it?
4. Can you describe one way the mechanism can be bypassed or misconfigured?
5. Can you name the log record that would prove a decision was made?

If any answer is uncertain, return to the internals section and work through the flow again before moving on.

## Scenario review

A controlled elevation becomes a powerful weapon when the elevated program trusts untrusted input.

Work through the following short cases. Each one asks you to apply the rules from this note rather than repeat a definition. Write your answer in one or two sentences, then check it against the relevant section.

### Case 1

A root owned set-user-ID binary writes to a user chosen path; describe the risk.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

### Case 2

A SUID shell is found in a home directory; describe the response.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

### Case 3

A program needs one privileged action; describe the capability alternative.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

## References

- [setuid(2) — Linux manual page](https://man7.org/linux/man-pages/man2/setuid.2.html) — Linux man-pages project. Accessed 2026-11-25.
- [credentials(7) — Linux manual page](https://man7.org/linux/man-pages/man7/credentials.7.html) — Linux man-pages project. Accessed 2026-11-25.
- [chmod(1) — Linux manual page](https://man7.org/linux/man-pages/man1/chmod.1.html) — Linux man-pages project. Accessed 2026-11-25.
- [MITRE ATT&CK: Setuid and Setgid](https://attack.mitre.org/techniques/T1548/003/) — MITRE. Accessed 2026-11-25.
- [[Process-Credentials-Linux]] and [[Privilege-Escalation-AC]].
