---
title: Sudo Auditing Lab
aliases:
  - Sudo Auditing Lab
  - Sudo Configuration Review Lab
tags:
  - operating-system-security
  - access-control
  - linux
  - lab
type: lab
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Sudo Auditing Lab

> [!info]+ Key idea
>
> Sudo lets a normal user run a command as another account, usually root. This lab shows how sudo rules are written, how to review them safely, how its logging works, and how to spot configurations that grant more power than intended.

## Title and Objective

This lab is called Sudo Auditing Lab. The objective is to understand how sudo evaluates rules and how to audit those rules in an isolated virtual machine. You will read `/etc/sudoers` and the files in `/etc/sudoers.d`, use `sudo -l` to see your own rights, apply a narrow rule, and inspect the log entries sudo writes. You will never edit the live sudoers file without a syntax check first.

The theory behind this lab is in [[Sudo-Architecture]] and [[Sudo-Architecture-OS]]. It relates to [[Linux-Users-and-Groups-Lab]].

## Difficulty

Intermediate. You should understand users, groups, and file permissions from the earlier access-control labs.

## Learning Outcomes

After you finish this lab you can:

1. Explain the structure of a sudoers rule and the meaning of `ALL=(ALL:ALL) ALL`.
2. Use `sudo -l` to list the rights of the current user.
3. Apply a narrow command-specific rule with `visudo -c` validation.
4. Locate sudo log entries and explain what they record.
5. Identify common sudoers mistakes that cause privilege escalation.

## Prerequisites

- An Ubuntu 24.04 LTS virtual machine named `sudo-vm` with a snapshot named `sudo-clean`.
- A working `sudo` installation and console access.
- Two test accounts created in the lab.
- The concept notes [[Sudo-Architecture]] and [[Linux-Users-and-Groups]].

## Required Tools

- One Ubuntu 24.04 LTS virtual machine, `sudo-vm`.
- The `sudo` package, including `visudo` and `sudo -l`.
- Shell tools: `cat`, `grep`, `id`, `journalctl`, and `ls`.
- A text editor, with `nano` available as a `visudo` alternative.
- A hypervisor with snapshot support.

## Lab Environment

You work on the VM itself but change only a dedicated file in `/etc/sudoers.d`. You keep a root console open throughout. Take the `sudo-clean` snapshot before any change. The two test accounts are `labop` and `labauditor`, both created for this lab only.

The diagram shows the path from a user command to the final decision and log entry.

```mermaid
flowchart TD
    A["User runs sudo command"] --> B["Sudo reads sudoers rules"]
    B --> C["Rule matches user and host"]
    C --> D["Rule matches the command"]
    D --> E["User authenticates with password"]
    E --> F["Command runs as target user"]
    F --> G["Event written to the log"]
    C --> H["No match, access denied"]
    D --> H
```

Sudo checks context first, then the exact command, then authentication. Every step is a chance to grant too much if the rule is written loosely.

## Initial Configuration

Confirm the sudo version, save a baseline of the rules, and create the test accounts.

```bash
# Purpose: record the starting sudo configuration and version.
sudo --version
sudo -l
ls -la /etc/sudoers.d
sudo cp -a /etc/sudoers.d ~/sudoers-baseline

# Purpose: create two throwaway accounts for rule testing.
sudo useradd -m -s /bin/bash labop
sudo useradd -m -s /bin/bash labauditor
sudo passwd labop
sudo passwd labauditor
```

`sudo -l` lists the rights of the current user and may ask for a password. `cp -a` preserves the directory structure as a baseline. The `useradd` and `passwd` steps create accounts with throwaway passwords. Run these while logged in as your normal administrative account.

If `sudo -l` says the user is not in the sudoers file, use the VM console as root to add your account before starting. If a test account exists, remove it with `sudo userdel -r` first.

## Safety Requirements

> [!warning]+ Keep a root session open
>
> Keep a root console or a root shell open for the entire lab. A broken sudoers rule can lock out administrative access. Validate with `visudo -c` before relying on any new rule. Never edit `/etc/sudoers` directly with a text editor; always use `visudo` or a checked drop-in file. Take the `sudo-clean` snapshot before changes.

- Work only in `sudo-vm`, never on the host or a shared server.
- Create rules only for the test accounts `labop` and `labauditor`.
- Never grant `ALL` to a test account except as a deliberately bad example that you remove immediately.
- Restore the snapshot if you lose sudo access instead of experimenting further.

## Step-by-Step Procedure

1. Record the baseline and create test accounts as shown above.
2. Run `sudo -l` as your own account and read every line.
3. Inspect `/etc/sudoers` and `/etc/sudoers.d` without editing them. Identify the group that grants sudo on Ubuntu.
4. Switch to `labop` and run `sudo -l`; confirm the account has no rights.
5. As root, create a drop-in file in `/etc/sudoers.d` granting `labop` permission to run only `/usr/bin/id`.
6. Validate with `visudo -c` and check file permissions with `stat`.
7. Switch to `labop` again and run `sudo -l`; compare with step 4.
8. Run the allowed command with `sudo`, then try a denied command and observe the refusal.
9. Inspect the log with `journalctl` and identify the user, command, and result.
10. Introduce a deliberately bad rule in a separate drop-in file, validate, observe the error, and delete it.
11. Remove the rule file, verify the baseline, and restore the snapshot.

## Commands and Scripts

A safe drop-in file grants one command. Save it as `/etc/sudoers.d/labop-narrow` using `visudo` to edit a temporary file and then install it.

```text
# Authorized lab use only, inside sudo-vm.
# Allow labop to run exactly one command as root.
labop ALL=(root) /usr/bin/id
```

To create it safely, run the following as root.

```bash
# Purpose: edit and validate a drop-in rule before installing it.
visudo -f /etc/sudoers.d/labop-narrow
visudo -c
stat -c '%a %U %G %n' /etc/sudoers.d/labop-narrow
```

`visudo -f` edits a specific file with syntax checking on save. `visudo -c` checks all sudoers files and reports parse errors. Drop-in files should be mode 440 owned by root, which `visudo` sets correctly.

| Command | Purpose | Key options | Privileges | Expected output and errors |
|---|---|---|---|---|
| `sudo -l` | List the current user's sudo rights | `-l` list, `-lU USER` lists another user | User, may prompt for a password | A list of rules or `user is not in the sudoers file` |
| `sudo --version` | Show version and compile options | None | User | Version lines and build details |
| `visudo -c` | Check syntax of all sudoers files | `-c` check only, `-f FILE` edits one file | root | `parsed OK` and `All sudoers files parsed successfully` |
| `visudo -f FILE` | Safely edit a sudoers file | `-f` selects the file | root | Opens the editor; reports syntax errors on save |
| `sudo /usr/bin/id` | Run an allowed command as root | None | User listed in a rule | The id output of root |
| `sudo /usr/bin/whoami` | Try a command that is not allowed | None | User | `Sorry, user labop is not allowed to execute ... as root` |
| `journalctl -t sudo` | Show sudo log entries from the journal | `-t` filters by tag, `-n` limits lines | User or `sudo` | Lines containing `sudo:` with user and command |
| `grep -R labop /etc/sudoers*` | Search rules for a user | `-R` recurses | User | Matching rule lines |
| `stat -c '%a %U %G' FILE` | Check drop-in file mode and owner | `-c` selects the format | User | `440 root root` for a correct drop-in |

A deliberately bad rule for the validation exercise goes in a separate file. Never leave it in place.

```text
# Bad example used only to demonstrate visudo validation.
labauditor ALL=(ALL) this is not a valid command list
```

Create it with `visudo -f /etc/sudoers.d/labauditor-bad`, observe that `visudo` refuses to write the broken syntax, and then remove the file with `sudo rm -f`.

## Expected Output

Illustrative `sudo -l` output for an administrative user on Ubuntu:

```text
User labadmin may run the following commands on sudo-vm:
    (ALL : ALL) ALL
```

Illustrative `sudo -l` output for `labop` before any rule:

```text
User labop is not in the sudoers file. This incident will be reported.
```

Illustrative output after installing the narrow rule:

```text
User labop may run the following commands on sudo-vm:
    (root) /usr/bin/id
```

Illustrative output of `sudo -c` validation:

```text
parsed ok: /etc/sudoers
parsed ok: /etc/sudoers.d/labop-narrow
All sudoers files parsed successfully
```

Illustrative log entry from `journalctl -t sudo`:

```text
sudo: labop : TTY=pts/1 ; PWD=/home/labop ; USER=root ; COMMAND=/usr/bin/id
```

The log records who ran the command, from which terminal, in which directory, as which target user, and the exact command. All output here is illustrative; your terminal and paths will differ.

## Technical Explanation

Sudo reads rules from `/etc/sudoers` and each file in `/etc/sudoers.d`. A rule has the form `who where=(whom) what`. The `who` part names a user or group, where a percent sign prefix means a group. The `where` part is a host, and `ALL` means any host. The parenthesised part names the target user and group. The final part is a command list. The common rule `ALL=(ALL:ALL) ALL` therefore means any user on any host may run any command as any user and group.

Drop-in files are preferred over editing the main file because they are easier to review and remove. Files with dots or tildes in their names are ignored, which is useful for backups. Sudo requires strict permissions on these files, normally mode 440 owned by root, and refuses to use a file with loose permissions.

When a user runs sudo, the tool checks rules in a defined order. Later matching rules can override earlier ones, so a broad rule at the end can undo a careful narrow rule. Sudo then authenticates the user by default, caches the credential for a short period, and executes the command through a helper. The execve of the command is what actually changes identity.

Logging is a core security feature. Sudo writes to syslog or the systemd journal with the tag `sudo`, including the user, working directory, terminal, target user, and command. This gives an audit trail even when the command itself leaves no trace. Remote logging sends these entries to a central server so a compromised host cannot erase them.

## Security Analysis

A sudoers audit looks for excess privilege. Broad rules such as `ALL=(ALL) ALL` on many accounts defeat the purpose of separate users. Rules that allow a shell, an editor, or an interpreter are effectively equivalent to full root, because those programs can spawn other commands. A rule allowing `vi` or `python` is not narrow even though it names one binary.

Wildcards and paths are another source of mistakes. A rule for `/usr/bin/foo *` allows arbitrary arguments to `foo`, which may be dangerous if `foo` interprets them as filenames or commands. A command specified by a relative path is risky because a user who can write the working directory may replace it. Always use absolute paths.

Detection uses log review. Search journal or syslog for sudo entries involving sensitive commands, for failed attempts, and for use of `sudo -s` or `sudo su`, which open a root shell. Alert on sudo use outside normal hours or from unexpected accounts. See [[Suspicious-Login-Analysis-Lab]] for related log work.

Mitigation follows least privilege. Grant a small command list, use `NOPASSWD` only where automation truly needs it, and set a short credential timeout with the `timestamp_timeout` option. Keep drop-in files small and review them on a schedule. A limitation is that sudo controls command execution, not what a permitted program does internally, so program bugs remain a separate risk.

## Verification

- `sudo -l` as `labop` shows only `(root) /usr/bin/id` after the rule is installed.
- `sudo /usr/bin/id` as `labop` prints root's UID, GID, and groups.
- `sudo /usr/bin/whoami` as `labop` is refused with the not-allowed message.
- `visudo -c` prints `All sudoers files parsed successfully`.
- `journalctl -t sudo -n 5` shows the allowed and denied attempts with the command name.
- After removing `/etc/sudoers.d/labop-narrow`, `sudo -l` as `labop` returns the not-in-sudoers message again.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `visudo` reports a syntax error | Typo or invalid command list | Read the reported line and correct it before saving |
| Sudo ignores a drop-in file | File name contains a dot or tilde, or mode is wrong | Rename without special characters and set mode 440 with `sudo chmod 440` |
| `labop` is still denied after adding the rule | Rule installed in the wrong file or wrong username | Check with `grep -R labop /etc/sudoers*` and `visudo -c` |
| The allowed command still fails | Relative path or wrong target user | Use the absolute path and confirm the rule target with `sudo -l` |
| Log entries are missing | Journal not queried with the right tag | Use `journalctl -t sudo` and check `sudo` logging settings |
| Locked out after a bad rule | Root access unavailable | Use the VM console as root or restore the `sudo-clean` snapshot |

## Cleanup

1. Remove the drop-in rules with `sudo rm -f /etc/sudoers.d/labop-narrow /etc/sudoers.d/labauditor-bad`.
2. Run `visudo -c` and confirm all files parse.
3. Delete the test accounts with `sudo userdel -r labop` and `sudo userdel -r labauditor`.
4. Remove the baseline copy with `rm -rf ~/sudoers-baseline`.
5. Compare `/etc/sudoers.d` with the baseline and confirm it is empty or unchanged.
6. Shut down `sudo-vm` and restore the `sudo-clean` snapshot.

## Review Questions

1. What does each part of `labop ALL=(root) /usr/bin/id` mean?
2. Why is a rule that allows an editor effectively equivalent to full root?
3. Why does sudo require strict file permissions on drop-in files?
4. What information does a sudo log entry record?
5. Why can a broad rule later in the file undo a narrow rule added earlier?

## References

- [sudoers(5) — Linux man-pages project](https://man7.org/linux/man-pages/man5/sudoers.5.html), current. Accessed 2026-11-25.
- [sudo(8) — Linux man-pages project](https://man7.org/linux/man-pages/man8/sudo.8.html), current. Accessed 2026-11-25.
- [visudo(8) — Linux man-pages project](https://man7.org/linux/man-pages/man8/visudo.8.html), current. Accessed 2026-11-25.
- [Sudo main website and manual — Sudo Project](https://www.sudo.ws/), current. Accessed 2026-11-25.
- [Ubuntu Server Documentation: Sudo — Canonical](https://documentation.ubuntu.com/server/how-to/security/sudo/), current. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5, Access Control family — NIST](https://doi.org/10.6028/NIST.SP.800-53r5), 2020. Accessed 2026-11-25.
