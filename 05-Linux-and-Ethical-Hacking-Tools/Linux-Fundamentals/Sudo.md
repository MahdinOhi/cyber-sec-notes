---
title: Sudo
aliases:
  - sudo
  - Superuser Do
tags:
  - linux
  - privilege
  - authorization
  - access-control
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Sudo

> [!info]+ Key idea
>
> Sudo is an authorization tool that lets an ordinary user run specific commands with another user's privileges, usually root's, after authenticating with their own password. It replaces direct root login with attributable, policy-controlled, logged privilege use.

## Introduction and purpose

Typing `sudo` before a command is one of the first things a Linux learner sees, but the mechanism behind it is subtle. Sudo is not a way of becoming root in the way that logging in as root is. Instead, it is a controlled Elevation of privilege: a normal user asks a trusted helper to execute a command as root, the helper checks a policy, optionally asks for the user's own password, and then runs the command with the target privileges. The user never learns root's password, and the system records exactly who requested what.

This distinction between authentication and authorization is central. With direct root login, authentication proves you are root and authorization is unlimited. With sudo, you authenticate as yourself, proving you are `alice`, and then a separate authorization decision in `/etc/sudoers` decides whether alice may run the requested command as root. Two different decisions are involved, and keeping them separate prevents common misunderstandings about account security.

Sudo was created in the 1980s to address the problem of sharing the root password. If several administrators know root's password, it is hard to change, impossible to attribute actions to individuals, and difficult to revoke one person's access. Sudo lets each administrator use their own password and gives fine-grained control over which commands they may run. It is now a core component of Linux administration and is present by default on Ubuntu, Debian, Kali, RHEL, and nearly every other distribution.

Sudo relates closely to [[Root-User]], [[sudoers-File]], [[PAM]], and [[Privilege-Escalation-Misconfigurations]].

## How sudo works internally

Sudo is a setuid root program. Its binary is owned by root and has the setuid bit set, which means that when any user runs it, the process's effective UID becomes 0. This is the mechanism that lets an unprivileged user perform privileged work; the elevation does not come from the user but from the trusted binary. Setuid is explained in [[SUID]].

The flow is as follows:

1. The user runs `sudo command`.
2. The sudo binary starts with effective UID 0 because of its setuid bit, while its real UID remains the user's.
3. Sudo reads its configuration from `/etc/sudoers` and files in `/etc/sudoers.d`, determines whether the user is allowed to run the command, and may consult PAM for authentication.
4. If a password is required, sudo asks for the user's password, not root's. It authenticates through PAM using the user's account.
5. On success, sudo records the event and forks a child process. The child calls `setuid` and `setgid` to adopt the target user (root by default), then uses `execve` to replace itself with the requested command.
6. The parent sudo process waits for the child and then exits with the child's status.

Because the child's effective UID is 0, the command has root's powers. Because the real UID is also set to 0 for the child, the command sees a full root environment. Sudo deliberately sets up the credential set this way so that programs behave as they would under a genuine root login.

The following diagram shows the flow. Labels are quoted to protect special characters, and no semicolons are used.

```mermaid
flowchart TD
    U["User runs sudo command"] --> S["sudo starts with effective UID 0 from setuid bit"]
    S --> P["Read sudoers policy"]
    P --> D{"Allowed?"}
    D -- No --> X["Deny and log the attempt"]
    D -- Yes --> A["Authenticate the user through PAM"]
    A --> T{"Password correct?"}
    T -- No --> X
    T -- Yes --> L["Log the approved command"]
    L --> F["Fork a child process"]
    F --> C["Child calls setuid and execve to run command as root"]
    C --> R["Return the child exit status to the shell"]
```

The important insight is that sudo is a policy gate guarded by a setuid binary. Anything that lets an untrusted user influence that policy, or lets them run a command the policy did not intend, is a privilege-escalation issue. That is why the configuration file must be edited with great care, as discussed below.

## Authentication versus authorization in sudo

It is worth stating the two decisions precisely, because this is where many learners go wrong.

Authentication answers "are you really alice?" Sudo normally asks for alice's password and verifies it through the PAM `sudo` service. If the password is correct, authentication succeeds. This does not by itself grant any privilege.

Authorization answers "is alice allowed to run this command as root?" Sudo answers this from `/etc/sudoers`, matching the invoking user, the host, the target user, and the command. If the rule permits it, authorization succeeds. A user can authenticate successfully and still be denied because no rule matches.

This is also why the `NOPASSWD` tag is dangerous. It skips the authentication step but leaves authorization intact. If a broad command list is paired with `NOPASSWD`, anyone who gains access to that account can immediately run root commands without knowing any password.

## Practical: using sudo

The following assumes Ubuntu 24.04 or Kali 2025.x. Output is illustrative.

To run one command as root:

```bash
sudo apt update
```

The shell prompts for the invoking user's password, then runs `apt` with root privileges. The prompt is usually "password for alice:" which reinforces that it is your password, not root's.

To start an interactive login shell as root:

```bash
sudo -i
```

This produces a shell with root's home directory and a clean environment. It is preferable to `su -` for administration because the audit trail names the original user.

To run a command as a different user:

```bash
sudo -u www-data id
```

Illustrative output:

```text
uid=33(www-data) gid=33(www-data) groups=33(www-data)
```

The `-u` flag selects the target user. This is useful for testing service accounts.

To see what privileges your account has:

```bash
sudo -l
```

Illustrative output:

```text
User alice may run the following commands on labvm:
    (ALL : ALL) ALL
```

This is the single best first command when assessing a sudo configuration, both for administrators and for a penetration tester working in an authorized lab. It reveals whether broad privileges are available.

To drop and refresh the cached authentication:

```bash
sudo -k
```

This invalidates the timestamp cache so the next sudo call asks for a password again. By default sudo remembers successful authentication for a short period, typically 15 minutes, across terminals of the same session.

To edit the configuration safely:

```bash
sudo visudo
```

`visudo` is the only correct way to edit `/etc/sudoers`. It locks the file against concurrent edits, checks the syntax before saving, and refuses to install a broken file. Editing the file directly with a text editor risks a syntax error that locks everyone out of administrative access, with no way to fix it without rebooting into recovery mode. This is a critical safety rule.

## sudoers syntax in brief

A typical line in `/etc/sudoers` looks like:

```text
alice   ALL=(ALL:ALL) ALL
```

Reading left to right, it means: user alice, on any host, may run as any target user and any target group, any command. The general form is:

```text
user host=(runas_user:runas_group) command
```

A group is referenced with a leading percent sign:

```text
%sudo   ALL=(ALL:ALL) ALL
```

This grants the rule to every member of the sudo group, which is the default on Ubuntu. On RHEL the equivalent group is `wheel`.

A narrower rule might be:

```text
%ops ALL=(root) /usr/bin/systemctl restart nginx, /usr/bin/systemctl status nginx
```

This lets the ops group restart and inspect only the nginx service. Note that the command paths must be absolute; sudo does not resolve them through PATH, because a relative name would allow a user to substitute a malicious program earlier in their own PATH. The full syntax and advanced options are covered in [[sudoers-File]].

> [!warning]+ Authorized use only
>
> Practise sudo configuration only on a local lab VM or an authorized system. Test rules in a second root shell that you keep open, so a broken rule does not lock you out. Never use real production credentials in labs.

## Security analysis

Sudo's attack surface includes:

- Overly broad rules, especially `(ALL:ALL) ALL` for many users, which effectively makes them root.
- `NOPASSWD` on powerful commands, which removes the authentication gate.
- Wildcards in command specifications, which can sometimes be bypassed by passing unexpected arguments.
- Commands that allow shell escape, such as editors, pagers, or interpreters. Granting `sudo vim` or `sudo python` is effectively granting root because those programs can spawn a shell.
- A writable sudoers file or a writable file in `/etc/sudoers.d`, which lets an attacker insert a rule.
- Sudo version vulnerabilities that allow local privilege escalation.

Detection steps in an authorized audit:

```bash
sudo -l
grep -r 'NOPASSWD' /etc/sudoers /etc/sudoers.d/
ls -l /etc/sudoers /etc/sudoers.d/
sudo grep -h 'sudo:' /var/log/auth.log
```

The first shows your own effective rules. The second finds passwordless grants. The third checks file ownership and modes. The fourth reviews sudo log entries on Debian; on RHEL use `/var/log/secure`. Each approved sudo command is logged with the invoking user, target user, working directory, and command, which is what makes sudo valuable for accountability.

Remediation for a broad rule is to replace it with specific commands using absolute paths and explicit arguments, remove `NOPASSWD` except where genuinely required for automation, and restrict membership of privileged groups. Because sudo logs are central to detection, ensure they are forwarded to a central log server so a compromised root cannot erase local evidence. [[Privilege-Escalation-Misconfigurations]] covers related issues such as writable service files and SUID binaries.

## Advanced: LDAP, timestamps, and plugins

Sudo can retrieve rules from LDAP or SSSD, which centralizes policy in large environments. The `sudoers` NSS module and SSSD's sudo responder handle this. Caching means rule changes may take time to propagate.

The timestamp cache can be configured per user or globally. Options in sudoers include `timestamp_timeout`, `timestamp_type`, and `tty_tickets`. Enabling `tty_tickets` ties the cache to a specific terminal, so a new terminal requires a fresh password, which limits abuse of an unlocked session.

Sudo supports plugins through its API. The policy plugin decides authorization, the authentication plugin handles credential checks, and the I/O logging plugin can record entire sessions. Session recording is powerful for audit but generates sensitive data that must be protected. It is used in regulated environments to reconstruct administrative actions.

Another advanced topic is `sudoedit`, which lets a user edit a file as themselves while the file is written as root. It avoids granting a full editor running as root and is the safe way to let administrators modify protected configuration files. Invoked as `sudo -e filename`, it copies the file to a temporary location, opens the editor as the user, and copies the result back with root privileges after validation.

## Common sudo error messages

Recognising sudo's errors helps both troubleshooting and security analysis.

`alice is not in the sudoers file. This incident will be reported.` means no rule matched the invoking user. The message is logged, which is useful for detecting probing. It is deliberate that sudo says "is not in the sudoers file" rather than simply "denied", because the list of sudo users is not secret.

`Sorry, try again.` means the password was incorrect or the account could not be authenticated through PAM. Repeated occurrences in logs may indicate a brute-force attempt against a user's password, even though the target is the user account rather than root directly.

`sudo: command not found` usually means the requested command does not exist, but it can also indicate that `secure_path` in sudoers excludes the directory containing it. Since sudo resets the environment, a command that works in your shell may not be found under sudo. Use the absolute path to confirm.

`sudo: a terminal is required to read the password` occurs when sudo is invoked from a context without a terminal, such as a cron job or a pipeline, and a password is required. Automation should either use `NOPASSWD` on a tightly scoped rule or authenticate in a way that does not require an interactive prompt.

`sudo: parse error in /etc/sudoers near line N` is the error that `visudo` is designed to prevent. If it appears after a manual edit, restore from backup or use recovery mode. This is exactly why the safety procedure in [[sudoers-File]] insists on keeping a root shell open during edits.

## Sudo and audit compliance

Many compliance frameworks require that privileged actions be attributable to individuals. Sudo supports this by logging the invoking user, the target user, the working directory, the terminal, and the exact command. When administrators use personal accounts and sudo rather than a shared root account, an auditor can reconstruct who performed a change. This is one of the main reasons organisations mandate sudo even on small systems.

To make the logs useful, they must be protected. By default sudo writes through syslog to `/var/log/auth.log` on Debian or `/var/log/secure` on RHEL. A compromised root user could delete these local files, so forwarding them to a central log server is important. Adding a dedicated `logfile` in sudoers creates a second copy. Where stronger assurance is needed, `log_input` and `log_output` capture the session contents, as discussed in [[sudoers-File]].

Sudo also supports I/O plugin modules that can stream session data to an external service. This is used in privileged access management products that record administrative sessions for later review. The trade-off is storage cost and the sensitivity of the captured data, which may include passwords typed into the session.

## Common mistakes and misconceptions

Thinking sudo asks for root's password is wrong. It asks for the invoking user's password.

Editing `/etc/sudoers` with a normal editor is dangerous. Always use `visudo`.

Granting `sudo vim` or `sudo bash` as a "limited" permission is not limited at all; those tools can spawn a root shell.

Using relative command paths in sudoers is unsafe because of PATH manipulation. Always use absolute paths.

Assuming `NOPASSWD` is harmless because authorization still applies is wrong; it removes the only credential check and is dangerous on accounts that could be compromised.

## Summary

Sudo is a setuid-root authorization gateway that lets named users run controlled commands with elevated privileges while authenticating with their own credentials. Its power comes from `/etc/sudoers`, which must be edited with `visudo`, and its value for security lies in fine-grained rules and detailed logs. Auditing sudo rules and logs is central to both administration and detection of privilege abuse.

## References

- [sudo(8) — Linux manual page](https://man7.org/linux/man-pages/man8/sudo.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [sudoers(5) — Linux manual page](https://man7.org/linux/man-pages/man5/sudoers.5.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [visudo(8) — Linux manual page](https://man7.org/linux/man-pages/man8/visudo.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Sudo official website and documentation](https://www.sudo.ws/) — Todd C. Miller and sudo contributors, current. Accessed 2026-11-25.
- [Ubuntu Server documentation — Sudo](https://documentation.ubuntu.com/server/how-to/security/sudo/) — Canonical, current. Accessed 2026-11-25.
- [MITRE ATT&CK — Sudo and Sudo Caching, T1548.003](https://attack.mitre.org/techniques/T1548/003/) — MITRE, current. Accessed 2026-11-25.
