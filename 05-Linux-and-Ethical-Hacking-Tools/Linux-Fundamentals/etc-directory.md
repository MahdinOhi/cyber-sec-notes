---
title: etc Directory
aliases:
  - /etc
  - etcetera Directory
  - System Configuration Directory
tags:
  - linux
  - filesystem
  - fhs
  - configuration
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# etc Directory

> [!info]+ Key idea
>
> `/etc` is the directory where host-specific system configuration lives: the files that decide which users exist, how services behave, how the network is configured, and how the machine boots. Because it holds sensitive files such as `/etc/shadow`, its permissions and change history are a primary concern for both administrators and security analysts.

## Introduction

The name `/etc` comes from the Latin *et cetera*, meaning "and the rest". It is one of the oldest Unix directories and, despite the vague name, it has a precise role under the Filesystem Hierarchy Standard: it holds configuration files that are local to one machine and are not shareable. A program installed from a package typically places its default settings in `/usr/share`, but the administrator's changes go in `/etc`. This separation means a package upgrade can replace program files without overwriting your custom configuration.

This note explains what kinds of files belong in `/etc`, why the directory is structured the way it is, how the most important files work, and how to inspect and protect them. It connects closely to the user and permission notes in this domain, especially [[Filesystem-Permissions]], [[Ownership]], and [[SUID]], because many `/etc` files depend on correct ownership and modes.

## What Belongs in /etc

The FHS defines `/etc` as containing host-specific configuration. "Host-specific" means the file is not meant to be copied unchanged to another computer. Examples include the machine's hostname, network interface settings, and local accounts. The standard also allows subdirectories for complex software, and it requires a few specific ones:

- `/etc/opt` holds configuration for software installed in `/opt`.
- `/etc/skel` holds skeleton files copied into a new user's home directory when the account is created.
- `/etc/X11` holds configuration for the X Window System where that is installed.

Some directories that historically lived in `/etc` have moved. `/etc/init.d` was the traditional location of System V init scripts; on systemd systems it may remain as a compatibility shim while the real unit files live in `/etc/systemd/system` and `/usr/lib/systemd/system`.

The table lists common files and directories you will encounter on Ubuntu 24.04 or Kali 2025.x.

| Path | Purpose |
|---|---|
| `/etc/passwd` | Local user account database, world-readable |
| `/etc/shadow` | Password hashes and ageing data, root-only |
| `/etc/group` | Local group definitions |
| `/etc/gshadow` | Group passwords and administrators |
| `/etc/sudoers` | Rules for who may run which commands as root |
| `/etc/fstab` | Static filesystem mount table |
| `/etc/hostname` | The machine's name |
| `/etc/hosts` | Static hostname to IP mapping |
| `/etc/resolv.conf` | DNS resolver settings, often generated |
| `/etc/ssh/` | SSH server and client configuration and host keys |
| `/etc/apt/` | Package manager sources and preferences |
| `/etc/systemd/` | Service unit overrides and system configuration |
| `/etc/ssl/` | Certificate authorities and SSL configuration |
| `/etc/security/` | PAM and limits configuration |
| `/etc/login.defs` | Defaults for user creation and password ageing |
| `/etc/profile` | System-wide shell environment for login shells |

## Why /etc Is Not Shareable

The FHS classifies data along two axes: shareable versus non-shareable, and static versus variable. `/etc` is non-shareable and mostly static. It is non-shareable because it contains information unique to one machine, such as the root password hash and the SSH host private keys. If you copied `/etc` from one server to another, you would clone identities and keys, which is usually a security problem.

It is mostly static because changes come from administrator action rather than from running programs. That said, some files in `/etc` are updated automatically: `/etc/resolv.conf` is commonly managed by NetworkManager or systemd-resolved, and package managers write new configuration files during upgrades. The distinction is one of intent, not an absolute rule.

This classification explains why `/etc` is a small, writable partition with careful backup requirements, while `/usr` can be shared read-only across many machines. See [[usr-directory]] for the contrast.

## Configuration File Conventions

Many `/etc` files follow a simple text format: one directive per line, with comments beginning with `#`. This design lets administrators edit files with a text editor and lets programs parse them with simple libraries. Common conventions include:

- Key and value pairs separated by whitespace or an equals sign, as in `GRUB_DEFAULT=0`.
- Colon-delimited fields, as in `/etc/passwd` where seven fields are separated by colons.
- Include directives that pull in extra files from a subdirectory, as with `/etc/sudoers.d/` and `/etc/apt/sources.list.d/`. This makes it possible for packages to add configuration without editing a single shared file.

Before editing a configuration file, make a backup and check the documentation for its exact syntax. A typo in `/etc/fstab` or `/etc/sudoers` can prevent the machine from booting or lock you out of administration. Always use `visudo` to edit sudo rules because it checks syntax before saving.

> [!tip]+ Use the package manager's config tools
>
> On Debian-based systems, `sudo dpkg-reconfigure package-name` can regenerate configuration safely. On systemd systems, `systemctl cat service-name` shows the effective unit configuration including overrides, which is easier than guessing which file wins.

## Deep Dive: The Account Files

Three files in `/etc` define local identity, and understanding them is essential for permission and security work.

### /etc/passwd

This file is world-readable and has seven colon-separated fields: username, password placeholder, user ID, primary group ID, home directory, and login shell. The second field is usually `x`, meaning the real hash is stored in the shadow file. A user with an empty password field and no shadow entry can be a serious vulnerability. The full field layout and history are covered in the planned note on the passwd-File in `05-Linux-and-Ethical-Hacking-Tools/Linux-Fundamentals/`.

### /etc/shadow

This file stores password hashes, account expiry, and ageing information. It is owned by root and typically has mode `640` with group `shadow`, or `600` on some distributions. Ordinary users cannot read it, which prevents offline password guessing. Any world-readable or group-readable shadow file should be treated as an incident. See [[Ownership]] for how ownership and group membership control access.

### /etc/group and /etc/gshadow

These define groups, their members, and group administrative data. Group membership affects file access and is a common way to grant controlled privileges. See [[Ownership]] and the planned Group-Management note.

Inspect the relevant metadata with:

```bash
stat -c '%a %U %G %n' /etc/passwd /etc/shadow /etc/sudoers
```

The `-c` option chooses the output format: octal mode, owner, group, and name. Expected results on a typical Ubuntu system are `644 root root /etc/passwd`, `640 root shadow /etc/shadow`, and `440 root root /etc/sudoers`. Actual modes vary by distribution; the important point is that shadow and sudoers are not writable by ordinary users.

## Practical: Inspecting /etc Safely

The following commands are read-only and reveal the configuration landscape.

List the directory with types:

```bash
ls -la /etc | less
```

Piping into `less` makes a long listing readable. Press `q` to quit.

Find files in `/etc` that are writable by group or other users:

```bash
sudo find /etc -type f -perm /022 -ls 2>/dev/null
```

The `-perm /022` syntax matches files with any of the group-write or other-write bits set. This is a useful hardening audit because world-writable configuration files can be modified by an attacker to persist or escalate. The detailed behaviour of `find -perm` is explained in [[Filesystem-Permissions]].

Check for recently modified configuration files:

```bash
sudo find /etc -type f -mtime -7 -printf '%TY-%Tm-%Td %p\n' | sort
```

The `-mtime -7` selects files modified in the last seven days, and `-printf` prints the modification date and path. Unexpected recent changes may indicate an administrator's work or an intrusion.

Inspect DNS and host configuration:

```bash
cat /etc/resolv.conf /etc/hosts /etc/hostname
```

On many systems `/etc/resolv.conf` is a symbolic link to a file managed elsewhere. Confirm with `ls -l /etc/resolv.conf`. This is an example of a configuration file that is generated rather than edited directly.

Verify sudo configuration syntax without applying it:

```bash
sudo visudo -c
```

The `-c` option checks all sudoers files for syntax errors. Use it after any change to sudo rules.

Track changes with version control in a lab:

```bash
sudo apt install etckeeper
sudo etckeeper init
cd /etc && sudo git status
```

Etckeeper initialises a Git repository in `/etc` and commits changes automatically when packages are installed. This gives you a history of configuration changes, which is valuable for troubleshooting and forensics. Install it only in a lab or on a system where you intend to manage configuration this way.

> [!warning]+ Edit with care
>
> Never edit `/etc/shadow`, `/etc/sudoers`, or boot-related files with a casual text editor while learning. Use `visudo` for sudoers, take a snapshot first, and keep a recovery shell available. All commands shown above are read-only except the optional etckeeper installation.

## Security Analysis

`/etc` is a high-value target because changing one file can change the security of the whole machine.

- Account manipulation. An attacker who can write `/etc/passwd` can add a user with user ID 0, creating a backdoor administrator account. Correct ownership and mode prevent this.
- Password hash theft. Read access to `/etc/shadow` enables offline cracking. Password storage and cracking are covered in the planned Password-and-Credential-Tools domain and in `04-Cryptography/`.
- Privilege escalation rules. A writable `/etc/sudoers` or a malicious file in `/etc/sudoers.d/` can grant root to an attacker. Auditing those files is a standard post-exploitation detection step.
- SSH host keys. Private keys in `/etc/ssh/` identify the server to clients. Theft allows impersonation, and regeneration causes trust warnings. Permissions should be `600` for private keys.
- Path hijacking. If `/etc/ld.so.preload` is writable, an attacker can force a shared library to load into every dynamically linked process, a powerful persistence technique.
- Configuration drift. Untracked changes to service configuration can reintroduce vulnerabilities. Tools such as etckeeper, configuration management, and file-integrity monitoring address this.

Detection engineering for `/etc` focuses on file-integrity monitoring with tools such as AIDE or the audit framework, and on alerting for writes to sensitive files by processes other than the package manager. Remediation starts with restoring correct ownership and permissions, rotating any exposed credentials, and reviewing change history.

> [!important]+ Read access is also a finding
>
> A world-readable shadow file or SSH private key is a vulnerability even if no attacker has acted yet. Treat permissions on `/etc` as a control, not just a detail.

## Advanced Topics

### Generated configuration and the /run connection

Some files in `/etc` are generated at boot from data in `/run`, which is a temporary filesystem described in [[run-directory]]. `/etc/resolv.conf` is the classic example: systemd-resolved may place the live file in `/run/systemd/resolve/stub-resolv.conf` and link `/etc/resolv.conf` to it. To change DNS settings persistently, configure the generating service rather than editing the symlink target by hand.

### Drop-in directories

Systemd and many daemons use drop-in directories such as `/etc/systemd/system/service.d/`. A file in such a directory overrides part of the main unit without replacing it. This is why `systemctl cat` is the reliable way to see effective configuration: it merges the main unit with all drop-ins in order. Attackers who gain write access to a drop-in directory can alter service behaviour, so these directories deserve the same protection as the main configuration files.

### Configuration management at scale

On fleets of machines, administrators do not edit `/etc` by hand. Tools such as Ansible, Puppet, and Chef enforce desired configuration, while images bake a known `/etc` into each deployment. Immutable-infrastructure approaches go further and make `/etc` part of a read-only image, changing it only by rebuilding. These patterns reduce drift and make audits meaningful.

## Common Misconceptions

- "`/etc` is where executables live." Executables live in `/bin` and `/usr/bin`; `/etc` holds their configuration.
- "Everything in `/etc` is static." Some files, such as `/etc/resolv.conf`, are regenerated at runtime.
- "`/etc/passwd` contains passwords." It contains account metadata; hashes are in `/etc/shadow`.
- "Copying `/etc` to a new machine is a quick clone." It duplicates host identity and secrets and is usually a security mistake.

## Worked Example: Adding a Service Setting Safely

A common administrative task is changing how a service behaves without editing its package-managed configuration. Systemd's drop-in mechanism makes this clean. Suppose you want a service to use a private temporary directory. Create a drop-in directory and file:

```bash
sudo mkdir -p /etc/systemd/system/myservice.service.d
sudo tee /etc/systemd/system/myservice.service.d/override.conf > /dev/null <<'EOF'
[Service]
PrivateTmp=yes
UMask=0077
EOF
sudo systemctl daemon-reload
sudo systemctl cat myservice.service
sudo systemctl restart myservice.service
```

`systemctl cat` merges the main unit file with every drop-in in order, which is the reliable way to see the effective configuration. `daemon-reload` tells systemd to reread unit files after a change. Restarting the service applies the new settings; a reload may not be enough if the unit changed.

The same pattern appears elsewhere. SSH configuration uses files under `/etc/ssh/sshd_config.d/`, sudo uses `/etc/sudoers.d/`, and apt uses `/etc/apt/sources.list.d/`. In each case, drop-ins avoid editing a single shared file that a package upgrade might replace. Always check the main file for an `Include` directive to confirm that drop-ins are read and in what order.

## Configuration Backups and Change Control

Because `/etc` is both critical and mutable, tracking changes is worthwhile. Etckeeper automates this by placing `/etc` under Git and committing when packages are installed or files are edited.

```bash
sudo apt install etckeeper
sudo etckeeper init
sudo etckeeper commit 'baseline before lab changes'
cd /etc && sudo git log --oneline | head -n 10
```

After making a change, inspect the difference before committing:

```bash
cd /etc && sudo git diff
```

If a change breaks the system, a previous commit gives you a precise point to restore from. In a lab you can revert a single file with `sudo git checkout <commit> -- path/to/file`, then commit the revert. On production systems, follow your organisation's change-control process rather than reverting ad hoc.

Two cautions apply. The Git repository in `/etc` contains sensitive files, so restrict access to its metadata. And a backup of `/etc` is not a full system backup: it does not include application data in `/var/lib` or user data in `/home`.

## Troubleshooting Configuration Problems

Configuration errors have a useful property: most services provide a syntax-check command that does not start the daemon.

```bash
sudo visudo -c
sudo sshd -t
sudo nginx -t 2>/dev/null
systemd-analyze verify /etc/systemd/system/myservice.service 2>/dev/null
```

Run these after every edit and before restarting a service. A syntax error discovered at restart time can leave a remote machine unreachable, so keep an existing session open when changing network or SSH configuration.

When a service starts but behaves unexpectedly, check the effective configuration rather than the file you edited. `systemctl cat` handles systemd drop-ins, `sshd -T` prints the effective SSH settings, and `apache2ctl -S` or `httpd -S` shows virtual host configuration. A value in a later drop-in may override the one you changed.

Finally, use the journal to see what happened at startup:

```bash
journalctl -u myservice.service --since '10 minutes ago' --no-pager
journalctl -b -1 --no-pager | tail -n 30
```

The first command targets one service; the second reads the previous boot, which helps after a failure that prevented a successful login. If logs are missing, check whether persistent journald storage is enabled, as described in [[var-directory]].

## Summary

`/etc` is the host-specific configuration directory at the heart of Linux administration. Its files define accounts, privileges, network settings, and service behaviour, so correct ownership and permissions are essential. Read-only inspection with `stat`, `find -perm`, and configuration checks gives you a clear picture of the system, while integrity monitoring and change history protect against unauthorised modification. The directory's non-shareable nature explains why it is kept separate from the shareable, static `/usr` tree.

## References

- [Filesystem Hierarchy Standard 3.0 — /etc](https://refspecs.linuxfoundation.org/FHS_3.0/fhs/ch03s09.html) — Linux Foundation, 2015. Accessed 2026-11-25.
- [man page: passwd(5)](https://man7.org/linux/man-pages/man5/passwd.5.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [man page: shadow(5)](https://man7.org/linux/man-pages/man5/shadow.5.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [man page: sudoers(5)](https://man7.org/linux/man-pages/man5/sudoers.5.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [systemd Documentation — systemctl](https://www.freedesktop.org/software/systemd/man/latest/systemctl.html) — freedesktop.org, current. Accessed 2026-11-25.
- [Etckeeper documentation](https://etckeeper.branchable.com/) — Joey Hess and contributors, current. Accessed 2026-11-25.
- [Ubuntu Server Documentation — Network configuration](https://documentation.ubuntu.com/server/) — Canonical, current. Accessed 2026-11-25.
