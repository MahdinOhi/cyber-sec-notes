---
title: The sudoers File
aliases:
  - sudoers
  - /etc/sudoers
tags:
  - linux
  - privilege
  - authorization
  - configuration
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# The sudoers File

> [!info]+ Key idea
>
> `/etc/sudoers` is the policy file that decides which users may run which commands as which target users. It must be edited only with `visudo`, which validates syntax and locks the file, because a single mistake can remove all administrative access to a system.

## Introduction and purpose

Sudo, described in [[Sudo]], is useless without a policy. That policy lives in `/etc/sudoers` and in optional files under `/etc/sudoers.d`. The file specifies who may run what, on which host, as which user, and under what conditions. It also controls global options such as logging, the authentication timestamp, and which environment variables are preserved.

The file has a reputation for being fragile, and with reason. Sudo parses it strictly, and a syntax error can cause every subsequent sudo call to fail, including attempts to fix the error. The standard mitigation is to use `visudo`, which locks the file against simultaneous edits and runs a syntax check before committing changes. Understanding the syntax well enough to write narrow, correct rules is an important administrative skill and a key part of privilege management.

The sudoers file relates directly to [[Sudo]], [[Root-User]], [[Groups]], and [[Privilege-Escalation-Misconfigurations]]. Its default content differs between distributions: Ubuntu grants broad rights to the `sudo` group, while RHEL grants them to `wheel`.

## Basic syntax

The core rule format is:

```text
user host=(runas_user:runas_group) command
```

Each part has a specific meaning:

- user: the invoking user or a group prefixed with `%`. The special word `ALL` matches anyone.
- host: the hostname on which the rule applies. `ALL` means any host, which is typical on a single machine.
- runas_user: the target user the command may be run as, enclosed in parentheses. `ALL` means any user; omitting it defaults to root.
- runas_group: the target group, after a colon inside the parentheses. `ALL` means any group.
- command: the allowed command, which must be an absolute path. Multiple commands are separated by commas.

A typical Ubuntu rule:

```text
%sudo   ALL=(ALL:ALL) ALL
```

This grants members of the `sudo` group the right to run any command as any user or group on any host. It is why adding a user to that group, as described in [[Groups]], gives full administrative access.

A narrower rule for an operations team:

```text
%ops ALL=(root) /usr/bin/systemctl restart nginx, /usr/bin/systemctl status nginx
```

This permits only two exact command lines. The paths are absolute because sudo does not search PATH when matching commands; this is a deliberate defence against PATH manipulation. If a rule used `systemctl` rather than `/usr/bin/systemctl`, a user could place a fake `systemctl` in a directory they control and have sudo execute it as root.

Defaults lines set global behaviour. Common examples:

```text
Defaults        env_reset
Defaults        secure_path="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"
Defaults        timestamp_timeout=15
Defaults        logfile="/var/log/sudo.log"
```

`env_reset` clears the environment of variables that could influence programs, `secure_path` defines the PATH used inside sudo, `timestamp_timeout` sets how long authentication is cached in minutes, and `logfile` adds a dedicated sudo log beyond syslog. A value of `timestamp_timeout=0` forces a password for every sudo command, which is stricter but slower.

## Aliases and organization

For larger policies, sudoers supports aliases that group users, hosts, commands, and run-as identities:

```text
User_Alias ADMINS = alice, bob
Host_Alias WEBSERVERS = web1, web2
Cmnd_Alias SERVICES = /usr/bin/systemctl restart nginx, /usr/bin/systemctl restart apache2
Runas_Alias OP = root

ADMINS WEBSERVERS=(OP) SERVICES
```

This makes policies readable and easier to audit. Command aliases can also be negated with `!` to exclude specific commands:

```text
Cmnd_Alias SHELLS = /bin/sh, /bin/bash, /usr/bin/python3
%junior ALL=(ALL) ALL, !SHELLS
```

However, negation is difficult to get right because many programs can spawn shells indirectly. Editors, pagers, and interpreters are all escape routes, so a "no shell" rule is weaker than it looks. The safe approach is to grant only the specific commands needed, rather than granting everything and trying to subtract dangerous cases. This is a classic least-privilege mistake and is revisited in [[Privilege-Escalation-Misconfigurations]].

Drop-in files in `/etc/sudoers.d/` are the preferred way to add rules without touching the main file. The main sudoers file normally ends with:

```text
@includedir /etc/sudoers.d
```

Files in that directory should be created with mode 440 and no dots in their names, because sudo ignores files whose names contain a dot. To create a rule safely:

```bash
sudo visudo -f /etc/sudoers.d/ops
```

This opens the drop-in file with the same validation and locking as the main file.

## Practical: editing and verifying rules

The following assumes Ubuntu 24.04 or Kali 2025.x.

To open the main file safely:

```bash
sudo visudo
```

`visudo` uses the editor selected by the `VISUAL` or `EDITOR` environment variable, falling back to a system default. On Ubuntu it commonly opens nano; on RHEL it opens vi. To choose explicitly:

```bash
sudo EDITOR=vim visudo
```

To check the current syntax without editing:

```bash
sudo visudo -c
```

Illustrative output:

```text
/etc/sudoers: parsed OK
```

This is a useful verification step after any change and can be included in a configuration-management check.

To see the effective rules for your account:

```bash
sudo -l
```

Illustrative output:

```text
User alice may run the following commands on labvm:
    (ALL : ALL) ALL
```

To see the rules for another user (requires root):

```bash
sudo -l -U bob
```

To inspect drop-in files:

```bash
ls -la /etc/sudoers.d/
```

Each file should be owned by root and not writable by group or others. A world-writable file in this directory is a critical privilege-escalation vulnerability.

> [!warning]+ Authorized use only
>
> Practise sudoers changes only on a local lab VM or an authorized system. Keep a second root shell open while editing, and always run `visudo -c` before closing it. A broken sudoers file can require recovery-mode access to repair. Use dummy accounts and never apply lab rules to production.

## Visudo safety in detail

`visudo` provides three protections. First, it acquires an exclusive lock on the file, preventing two administrators from overwriting each other's changes. Second, it edits a temporary copy and only replaces the real file if parsing succeeds. Third, it reports the specific line number of a syntax error, so mistakes can be corrected quickly.

The practical safety procedure is:

1. Open a second terminal and start a root shell with `sudo -i`, and leave it open.
2. Run `sudo visudo` in the first terminal and make the change.
3. Use `visudo -c` to verify, and `sudo -l -U <user>` to confirm the intended result.
4. Test the new rule from the affected user's account before closing the root shell.
5. Only then close the root shell.

This procedure costs little and prevents the common disaster of locking oneself out. It is especially important when editing over SSH, where a broken sudoers file may leave no way to administer the machine remotely.

## Security analysis

The sudoers file is a direct privilege policy, so its attack surface is significant:

- Broad `ALL` rules that give more power than needed.
- `NOPASSWD` tags that remove authentication, particularly on commands that can spawn shells.
- Wildcards that match more than intended. For example, a rule allowing `/usr/bin/vim /etc/services *` may be bypassed with unexpected arguments.
- Negated command lists that appear restrictive but leave escape routes.
- Relative command paths, which are unsafe because of PATH manipulation, although sudo mostly requires absolute paths and will warn.
- Writable sudoers files or drop-ins, which let an attacker insert a rule.
- Environment-preservation options that allow variables such as LD_PRELOAD to affect the elevated command.

Detection steps:

```bash
sudo visudo -c
grep -R 'NOPASSWD\|ALL=(ALL' /etc/sudoers /etc/sudoers.d/
ls -l /etc/sudoers /etc/sudoers.d/
sudo grep 'sudo:' /var/log/auth.log
```

The second command lists rules that grant passwordless or broad access; each should be justified. The third verifies ownership and modes. The fourth reviews sudo activity. On RHEL systems the log is `/var/log/secure`. Because sudo logs the invoking user, target user, and command, it provides strong accountability when rules are narrow.

Remediation for a broad rule is to replace it with specific commands, remove `NOPASSWD` unless required by automation, and use dedicated groups with narrow rules. Remediation for a writable file is to correct ownership and permissions immediately and investigate how it happened. Where possible, store sudoers rules in configuration management so drift is detected automatically.

## Advanced: LDAP rules, I/O logging, and policy auditing

Sudo can fetch rules from LDAP or SSSD in large environments. The `sudoers` NSS module handles lookups, and caching applies. This centralizes policy but adds a dependency on the directory service; administrators usually keep a local break-glass rule so administration is possible when the directory is unavailable.

The `log_input` and `log_output` options capture what a sudo command reads and writes. This can reconstruct an entire interactive session for audit, but it produces sensitive data that must be encrypted and access-controlled. It is used in regulated environments and for high-privilege roles.

Sudo's `sudoedit` feature, invoked with `sudo -e`, is safer than granting an editor running as root. It copies a file to a temporary location, lets the user edit it with their own privileges, and writes the result back as root. A rule can therefore allow editing one configuration file without granting a general-purpose editor with root rights.

An often overlooked option is `authenticate`, which controls whether a command requires a password at all, and `pwfeedback`, which shows asterisks while typing. Enabling `pwfeedback` improves usability but leaks the password length. Another is `requiretty` or its inverse, which historically required a real terminal; disabling it allows sudo from non-interactive contexts such as cron or CI, which is useful for automation but broadens the contexts in which a stolen credential can be used.

For auditing, compare the live sudoers configuration against an approved baseline in version control. A diff review catches unauthorized additions more reliably than manual inspection, and it fits naturally into a configuration-management workflow.

## Historical background

Sudo was created in 1980 by Bob Coggeshall and Cliff Spencer at the State University of New York at Buffalo, at a time when Unix systems were shared among many users and the root password was a shared secret. The original motivation was exactly the problem that still applies: sharing one administrative password destroys accountability and makes access hard to revoke. The tool was later rewritten and maintained by Todd C. Miller, whose stewardship continues through the sudo project.

Over time sudo gained features that reflect changing security needs: command aliases for readable policy, LDAP support for centralization, input and output logging for audit, and plugins that extend the policy and authentication engines. The `/etc/sudoers.d` drop-in directory was introduced to let packages add rules without editing the main file, reducing conflicts during upgrades. Understanding this evolution explains why the file has both simple rules and an elaborate defaults and alias system.

Alternatives exist. `doas`, from OpenBSD, is a smaller and simpler tool with a less complex policy language. Polkit handles authorization for desktop and system services through D-Bus rather than shell commands. Some organisations use privileged access management products that issue time-limited credentials. Sudo remains the dominant tool on Linux because of its maturity, flexibility, and ubiquity.

## Common sudoers error messages

`sudo: parse error in /etc/sudoers near line N` indicates a syntax problem. The line number points to the offending rule. This is the error that `visudo` catches before saving, so it should rarely appear if the safety procedure is followed.

`sudo: no valid sudoers sources found, quitting` means sudo could not read any policy file. This can happen if `/etc/sudoers` is missing, has wrong permissions, or if an included directory cannot be read. It is a serious condition that requires recovery-mode access.

`alice is not in the sudoers file. This incident will be reported.` means no rule matched. Check the invoking user's exact name and group memberships with `id`, remembering that new group memberships require a new session.

`sudo: sorry, you are not allowed to preserve the environment` occurs when a rule does not permit the requested environment variables, often with `sudo -E`. This is a deliberate restriction because environment variables can influence privileged programs.

`sudo: effective uid is not 0` usually means the sudo binary's setuid bit is missing or the filesystem was mounted with `nosuid`. Since sudo relies entirely on setuid root to elevate privileges, removing that bit disables it. Check with `ls -l /usr/bin/sudo`, which should show `-rwsr-xr-x`.

## Relationship to PAM and group membership

Sudo does not verify passwords itself. It calls PAM through the `sudo` service file in `/etc/pam.d`, which is why the shared authentication policy applies to sudo as it does to login and SSH. If PAM is configured to enforce retry limits or password ageing, those controls affect sudo authentication too. This connection is described in [[PAM]].

Group membership is the other common way sudo rules are assigned. The default Ubuntu rule grants rights to the `sudo` group, so adding a user to that group is equivalent to giving them full administrative access. The group list is captured at session start, meaning a newly added member must log out and back in before `sudo` works. This catches many learners by surprise. [[Groups]] covers the underlying mechanism.

Because sudo authorization depends on user names, group names, and command paths, anything that changes those mappings can affect the policy. Renaming a user, renaming a group, or moving a binary can silently break a rule or, worse, cause a rule to match a different program. After such changes, re-run `sudo -l` and `visudo -c` to confirm the intended behaviour.

## Common mistakes and misconceptions

Editing `/etc/sudoers` with a normal editor instead of `visudo` risks a syntax error that locks out administration.

Granting an editor or interpreter as a "limited" command is not limited, because those tools can spawn a root shell.

Using `NOPASSWD` on a broad command list removes the only credential check.

Relying on negated commands for security is fragile; allowlists are safer than denylists.

Forgetting that group changes require a new login session means a newly added sudo group member may find that `sudo` still denies them until they reconnect.

## Summary

The sudoers file is the policy engine behind sudo, defining who may run which commands as which identities. Correct syntax, absolute command paths, narrow allowlists, and careful use of `NOPASSWD` are essential. Always edit with `visudo`, verify with `visudo -c`, and review the file and its logs regularly as part of privilege auditing.

## References

- [sudoers(5) — Linux manual page](https://man7.org/linux/man-pages/man5/sudoers.5.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [visudo(8) — Linux manual page](https://man7.org/linux/man-pages/man8/visudo.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [sudo(8) — Linux manual page](https://man7.org/linux/man-pages/man8/sudo.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Sudo official website and documentation](https://www.sudo.ws/) — Todd C. Miller and sudo contributors, current. Accessed 2026-11-25.
- [Ubuntu Server documentation — Sudo](https://documentation.ubuntu.com/server/how-to/security/sudo/) — Canonical, current. Accessed 2026-11-25.
- [MITRE ATT&CK — Sudo and Sudo Caching, T1548.003](https://attack.mitre.org/techniques/T1548/003/) — MITRE, current. Accessed 2026-11-25.
