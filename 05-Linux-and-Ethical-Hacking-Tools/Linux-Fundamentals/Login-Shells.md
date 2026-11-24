---
title: Login Shells on Linux
aliases:
  - Login Shell
  - nologin Shell
tags:
  - linux
  - shell
  - identity
  - access-control
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Login Shells on Linux

> [!info]+ Key idea
>
> A user's login shell is the program started when the account authenticates interactively. It is recorded in `/etc/passwd`, and setting it to a non-interactive program such as `/usr/sbin/nologin` is the standard way to prevent an account from being used for interactive login while still allowing it to own files and run services.

## Introduction and purpose

When you log into a Linux system at a console or over SSH, the login process reads your passwd entry and starts the program named in the seventh field. That program is your login shell. For most human users it is bash, zsh, or fish, which provide an interactive command interpreter. For system accounts it is often `/usr/sbin/nologin` or `/bin/false`, which refuse interactive use.

The login shell matters for three reasons. First, it defines what a user can do after authenticating; a restricted shell can limit available commands. Second, it is a security control: changing a service account's shell to a real interactive shell turns a harmless daemon identity into a potential login account. Third, it affects the environment, because a login shell reads different startup files from a non-login shell, which in turn affects PATH, aliases, and other settings.

Login shells connect to [[Shells]], [[Bash]], [[Zsh]], [[passwd-File]], [[Users]], and [[User-Creation]]. The distinction between login and non-login shells also affects how [[Environment-Variables-Linux]] and [[PATH]] are configured.

## What makes a shell a "login" shell

A login shell is started with its first argument set to a single hyphen, or with a flag such as `--login`. The shell then reads a different set of startup files. For bash, a login shell reads `/etc/profile` and then the first available of `~/.bash_profile`, `~/.bash_login`, or `~/.profile`. A non-login interactive shell reads `~/.bashrc` instead. This is why a change to `.bashrc` may appear to have no effect after a fresh login if the account uses `.profile`, and why adding a PATH entry in the wrong file causes confusion.

The login process itself is handled by programs such as `login`, `sshd`, or a display manager. They authenticate the user, set up the initial environment, change to the user's home directory, and then execute the shell. When the shell exits, the session ends. In the case of SSH, the daemon may instead be given a specific command to run, in which case no interactive shell is started even though the account has one.

The term "login shell" is therefore slightly ambiguous. It can mean the shell configured in `/etc/passwd`, or it can mean a shell instance started in login mode. Both meanings are used in documentation, and context determines which is meant.

## Common login shell values

The following table summarises the values typically found in the shell field of `/etc/passwd`.

| Value | Meaning | Typical use |
|---|---|---|
| `/bin/bash` | GNU Bash, interactive | Normal users on Ubuntu and many servers |
| `/bin/zsh` | Z shell, interactive | Users who prefer zsh features |
| `/bin/sh` | POSIX shell, often a symlink | Minimal environments and some default accounts |
| `/usr/sbin/nologin` | Prints a message and exits | Service accounts on Debian and Ubuntu |
| `/bin/false` | Exits immediately with failure | Service accounts on RHEL and older systems |
| `/usr/bin/passwd` | Runs a single command | Restricted accounts that may only change a password |
| `/bin/rbash` | Restricted bash | Strongly limited accounts, often bypassable |

The `nologin` program prints a polite message such as "This account is currently not available" and then exits. The `false` program exits silently with a non-zero status. Both prevent interactive login. The distinction is mostly cosmetic, though `nologin` gives a clearer user experience.

A restricted shell such as `rbash` limits commands, but it is notoriously easy to escape if any available program can spawn a shell or write files. It should not be relied on as a security boundary; use proper authorization controls instead. This is a recurring theme in [[Privilege-Escalation-Misconfigurations]].

## Practical: inspecting and changing login shells

The following assumes Ubuntu 24.04 or Kali 2025.x. Output is illustrative.

View your current shell:

```bash
echo $SHELL
```

Illustrative output:

```text
/bin/bash
```

Note that `SHELL` is an environment variable inherited from the login process; it reflects the configured shell but may not be the shell actually running if you have started another one. To see the running shell, use `ps -p $$ -o comm=`.

View a user's configured shell:

```bash
getent passwd alice
```

The seventh colon-separated field is the shell.

Change your own shell:

```bash
chsh -s /bin/zsh
```

The `chsh` command updates the shell field in `/etc/passwd`. It may prompt for your password. The change takes effect at the next login.

Change another user's shell as root:

```bash
sudo chsh -s /usr/sbin/nologin svc_backup
```

Alternatively, `usermod -s` does the same:

```bash
sudo usermod -s /usr/sbin/nologin svc_backup
```

List available shells:

```bash
cat /etc/shells
```

Illustrative output:

```text
/bin/sh
/bin/bash
/usr/bin/bash
/bin/rbash
/usr/bin/rbash
/usr/bin/zsh
/bin/zsh
/usr/sbin/nologin
```

On many systems, `chsh` refuses a shell that is not listed in `/etc/shells`. This file is a safety check to prevent a user from setting a shell to an arbitrary program, though root can override it.

Find accounts with interactive shells:

```bash
awk -F: '$7 !~ /nologin|false/ {print $1, $3, $7}' /etc/passwd
```

This is a standard audit command for answering "which accounts could a person log into?"

Find system accounts with an interactive shell:

```bash
awk -F: '$3 < 1000 && $7 !~ /nologin|false/ {print $1, $3, $7}' /etc/passwd
```

Any output here deserves review, because a system account with a real shell is unusual and may indicate tampering or a misconfigured service.

> [!warning]+ Authorized use only
>
> Change login shells only on a local lab VM or an authorized system. Before changing a user's shell to nologin, confirm no service depends on that account for an interactive session. Use dummy accounts for practice.

## Login shells versus non-login shells in practice

The difference between login and non-login shells becomes visible when examining the environment. A login shell reads system-wide profile files, so it typically has a richer PATH and more exported variables. A non-login shell reads only the interactive startup file such as `.bashrc`.

You can demonstrate the difference in a lab:

```bash
bash --login -c 'echo "$PATH"'
bash -c 'echo "$PATH"'
```

Illustrative output might differ between the two lines if profile files modify PATH. This is why a command that works in a fresh login session may fail in a script or cron job, which runs with a minimal environment and no login shell.

SSH provides another example. Running `ssh user@host` starts an interactive login shell, so profile files are read. Running `ssh user@host 'command'` executes the command directly through the user's shell without login startup files in many configurations, which can lead to different PATH values. This distinction is a common source of automation failures and is related to [[Command-Execution]].

For administrators, the practical rule is to put environment settings that must apply everywhere in `/etc/environment` or in the service manager configuration, not only in a shell startup file. Shell startup files apply only to shells, not to all processes.

## Security analysis

The login shell is a security-relevant account attribute. Attack patterns include:

- Changing a service account's shell to `/bin/bash` so it can be used for interactive access after the service is compromised.
- Adding a new account with UID 0 and a real shell as a persistence mechanism.
- Setting a shell to a custom program that captures credentials or provides a backdoor.
- Using a restricted shell believing it provides strong confinement, when it can be escaped.
- Forgetting to set nologin on newly created service accounts, leaving an unnecessary login path.

Detection commands:

```bash
awk -F: '$7 !~ /nologin|false/ {print $1, $3, $7}' /etc/passwd
awk -F: '$3 == 0 && $7 !~ /bash|sh/ {print $1, $7}' /etc/passwd
ls -l /bin/bash /usr/sbin/nologin /bin/false
grep -R 'shell' /etc/passwd /etc/default/useradd
```

The first lists accounts with interactive shells and should be compared against an authorized list. The second flags a root account with an unusual shell. The third verifies that shell binaries have expected ownership and permissions; a world-writable shell binary would be catastrophic. The fourth reviews defaults used when accounts are created.

Remediation for an inappropriate shell is to set it to `/usr/sbin/nologin` with `chsh` or `usermod`. If the account is a UID 0 duplicate, treat it as a compromise indicator and investigate before removal. Audit watches on `/etc/passwd` and `/etc/shadow`, as described in [[Users]], detect changes. [[Privilege-Escalation-Misconfigurations]] covers the broader set of account-based attacks.

## Advanced: restricted shells and alternatives

Restricted shells such as `rbash` attempt to limit what a user can do by disallowing commands with slashes, changing directories, redirecting output, and modifying PATH or SHELL. They are configured by invoking bash with the `-r` option or by using `/bin/rbash` as the login shell. On paper this creates a limited environment. In practice, almost any program that can spawn a sub-shell or write a file can escape the restrictions. Editors, pagers, scripting languages, and even some pagers with shell escape features break the confinement. Restricted shells should therefore be treated as a convenience, not a security boundary.

Stronger alternatives exist. A forced command in SSH, configured with the `command=` option in `authorized_keys`, can restrict a key to a single operation, which is useful for automated transfers. Containers can provide a confined environment with limited filesystem and network access. SELinux or AppArmor can confine a user's processes regardless of which shell they run. These approaches enforce policy in the kernel rather than in a program that the user can influence.

Another advanced area is the interaction between login shells and systemd. The `pam_systemd` module registers the session and creates a cgroup, as described in [[PAM]]. A shell started without PAM, for example by `su` in some configurations, may not create a proper systemd session, which affects tools such as `loginctl` and `systemd-run --user`. This is an increasingly relevant detail on modern distributions.

Finally, note that a login shell is not required for an account to be useful. Daemons, cron jobs, and services run programs directly without a login shell. Setting nologin on a service account does not stop the service; it only stops interactive login. This is a key point that reassures administrators who worry about breaking a daemon by changing its shell.

## Startup files in detail

The login or non-login status of a shell determines which configuration files are read, and this has practical consequences for PATH, prompts, and aliases. For bash the sequence is as follows.

A login shell reads `/etc/profile` first, which sets system-wide defaults and then sources scripts in `/etc/profile.d/`. It then looks for `~/.bash_profile`, `~/.bash_login`, and `~/.profile`, reading only the first one it finds. Most distributions provide `~/.profile`, which in turn sources `~/.bashrc` for interactive shells. This chaining is why editing `~/.bashrc` often does affect login sessions on Ubuntu.

A non-login interactive shell reads `/etc/bash.bashrc` where present and then `~/.bashrc`. It does not read the profile files. A non-interactive shell, such as one started by a script with `#!/bin/bash`, reads neither unless the `BASH_ENV` variable points to a file. This is why environment variables exported in `.bashrc` are absent in cron jobs and automation.

Zsh uses a different set, including `/etc/zsh/zshenv`, `~/.zshenv`, `/etc/zsh/zprofile`, `~/.zprofile`, `/etc/zsh/zshrc`, and `~/.zshrc`. The pattern is similar: environment setup belongs in profile files, while interactive settings such as aliases and prompts belong in rc files. [[Zsh]] covers these details.

The practical rule is to place environment variables that must apply to all sessions in `/etc/environment` or in systemd configuration, place shell-specific environment settings in a profile file, and place interactive-only settings such as aliases in an rc file. Getting this wrong produces the classic symptom of a command that works interactively but fails in a script.

## Common login shell errors

`chsh: /usr/bin/fish is an unavailable shell` means the shell is not listed in `/etc/shells`. Install the shell first or add its path to that file as root, understanding that this allows any user to select it.

`chsh: Permission denied` when run as a normal user usually means the system requires root for shell changes or that the user is trying to set a shell below UID 1000 without permission.

A user whose session closes immediately after login often has a shell field pointing to a program that exits, such as `/bin/false`, or to a nonexistent path. Check the seventh field of their passwd entry.

A user who reports that their aliases or PATH additions are missing is probably running a non-login shell or a different shell from the one they edited configuration for. Check `echo $SHELL` and `ps -p $$ -o comm=` to see the configured and running shells.

## Shell selection and system defaults

The default shell for new accounts is controlled by `/etc/default/useradd` on Debian-based systems and by `/etc/login.defs` or package defaults on RHEL-based ones. Checking `useradd -D` before creating accounts reveals what will be assigned if `-s` is omitted, which avoids the surprise of discovering that new users received `/bin/sh` instead of bash. For consistency across a fleet, specify the shell explicitly in every provisioning rule rather than relying on distribution defaults.

The file `/etc/shells` serves two purposes: it documents the shells considered valid on the system, and it is used by `chsh` and some FTP daemons to reject other values. It is not a security boundary, because root can write any program name into a passwd entry. Nevertheless, keeping it accurate helps tools behave predictably and makes an unusual shell easier to spot during an audit.

## Common mistakes and misconceptions

Thinking that `/bin/false` and `/usr/sbin/nologin` are interchangeable is mostly true in effect, but nologin gives a clearer message and is the Debian convention.

Assuming a restricted shell is a strong security control is wrong; it is easily escaped.

Changing a shell and expecting the change to affect an already-running session is wrong; it applies at the next login.

Forgetting that cron jobs and services do not need a login shell means setting nologin does not break them.

Putting PATH changes only in `.bashrc` and expecting them in a login session or SSH command can fail depending on which startup files are read.

## Summary

The login shell is the program started when a user authenticates interactively and is recorded in `/etc/passwd`. Interactive shells such as bash read profile files and provide a command interpreter, while nologin and false prevent interactive use for service accounts. Login and non-login shells read different startup files, which affects environment and PATH. Auditing shell values and avoiding reliance on restricted shells are important defensive habits.

## References

- [passwd(5) — Linux manual page](https://man7.org/linux/man-pages/man5/passwd.5.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [chsh(1) — Linux manual page](https://man7.org/linux/man-pages/man1/chsh.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [bash(1) — Linux manual page](https://man7.org/linux/man-pages/man1/bash.1.html) — Free Software Foundation, current. Accessed 2026-11-25.
- [nologin(8) — Linux manual page](https://man7.org/linux/man-pages/man8/nologin.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [ssh(1) — Linux manual page](https://man7.org/linux/man-pages/man1/ssh.1.html) — OpenBSD project, current. Accessed 2026-11-25.
- [Debian Wiki — Login shell configuration](https://wiki.debian.org/Shell) — Debian community, current. Accessed 2026-11-25.
