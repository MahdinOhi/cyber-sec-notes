---
title: home Directory
aliases:
  - /home
  - User Home Directories
  - Home Folder
tags:
  - linux
  - filesystem
  - fhs
  - users
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# home Directory

> [!info]+ Key idea
>
> `/home` holds the personal directories of ordinary users, each named after its account, while the administrator's home is `/root`. These directories contain a user's documents, application settings, and credentials, so their permissions, encryption, and configuration files are a major part of endpoint security.

## Introduction

When a user logs in, the shell starts in that user's home directory. For an account named `alice` on a typical system, this is `/home/alice`. The home directory is the user's private workspace: it is where downloaded files go by default, where editors store preferences, and where tools such as SSH keep keys and configuration. The Filesystem Hierarchy Standard describes `/home` as shareable but variable data, meaning it can in principle live on a network server and its contents change constantly as users work.

This note explains how home directories are created and structured, how permissions separate users from one another, what the hidden dotfiles and XDG directories contain, and how attackers target them. It connects to [[Ownership]], [[Filesystem-Permissions]], and [[Umask]], because those mechanisms decide who can read a home directory's contents. It also connects to [[etc-directory]], since account defaults come from `/etc/skel` and `/etc/login.defs`.

## How Home Directories Are Created

A user account is defined in `/etc/passwd`, which records the home directory path as its sixth colon-separated field. When an administrator creates a user with `useradd` or `adduser`, the system:

1. Adds an entry to `/etc/passwd`, `/etc/shadow`, and `/etc/group`.
2. Creates the home directory at the path recorded in `/etc/passwd`.
3. Copies skeleton files from `/etc/skel` into it.
4. Sets ownership to the new user and their primary group.
5. Applies a default permission mode, commonly `755` or `750`, influenced by `/etc/login.defs` and the account's umask.

Inspect the account record and directory with:

```bash
getent passwd alice
ls -ld /home/alice
stat -c '%a %U %G %n' /home/alice
```

`getent` queries the system's name service switch, so it shows accounts from local files and from directory services such as LDAP. The expected home directory mode on Ubuntu is often `755`, meaning the owner can do everything while others can list and traverse. Some security policies prefer `700` so that other users cannot even see filenames. The trade-off is between privacy and convenience for shared workflows.

The skeleton directory supplies default dotfiles:

```bash
ls -la /etc/skel
```

Typical entries include `.bashrc`, `.profile`, and `.bash_logout`. An administrator can add a standard `.bashrc` or a company notice here so every new account starts with the same setup.

> [!note]+ Root is different
>
> The root user's home is `/root`, not `/home/root`, and its mode is typically `700`. It is kept outside `/home` so that ordinary users cannot even traverse it and so that it remains available if `/home` is a separate partition that fails to mount.

## What Lives in a Home Directory

A home directory mixes visible files with hidden configuration. Names beginning with a dot are hidden from a plain `ls`; use `ls -a` to see them. The important categories are:

- Documents and user data: files the user creates, downloads, or edits.
- Shell configuration: `.bashrc`, `.profile`, `.bash_history`, and `.zshrc` for users of the zsh shell.
- Application configuration: `.config/`, `.local/share/`, and application-specific directories such as `.mozilla/`.
- Credentials: `.ssh/` for SSH keys and known hosts, `.gnupg/` for keys, `.aws/` and `.kube/` for cloud and cluster credentials, and `.netrc` for stored logins.
- Cache: `.cache/` for disposable data that can be regenerated.
- Runtime data: sockets and PID files that may appear under `.local/run` or in the XDG runtime directory under `/run/user/<uid>`.

The following table shows common paths and why an analyst cares about them.

| Path | Contents | Security relevance |
|---|---|---|
| `~/.ssh/id_rsa`, `~/.ssh/id_ed25519` | Private SSH keys | Theft allows impersonation |
| `~/.ssh/authorized_keys` | Keys allowed to log in as this user | Modification grants persistent access |
| `~/.bash_history` | Recent commands | Reveals attacker activity or secrets in commands |
| `~/.config/` | Application settings | May contain tokens and API keys |
| `~/.aws/credentials` | Cloud access keys | Direct cloud compromise if leaked |
| `~/.gnupg/` | Private keys and trust store | Identity and signing material |
| `~/.local/share/` | Application data | May hold sensitive local databases |

## The XDG Base Directory Specification

Older Unix programs wrote configuration files directly into the home directory as dotfiles, which made homes cluttered and hard to back up. The XDG Base Directory Specification, maintained by freedesktop.org, defines standard locations so programs behave consistently:

- `XDG_CONFIG_HOME` defaults to `~/.config` for user configuration.
- `XDG_DATA_HOME` defaults to `~/.local/share` for user data.
- `XDG_CACHE_HOME` defaults to `~/.cache` for disposable cache.
- `XDG_STATE_HOME` defaults to `~/.local/state` for state that should persist but is not configuration.
- `XDG_RUNTIME_DIR` is set by the system to `/run/user/<uid>` for sockets and other short-lived runtime files.

These variables can be inspected with:

```bash
env | grep '^XDG_'
```

The specification matters for security because it tells you where to look for credentials and where cleanup should happen. It also explains why some files appear under `/run` rather than under the home directory: runtime files need a tmpfs that is private to the user and removed at logout. See [[run-directory]] for that side of the story.

## Permissions and Privacy Between Users

On a multi-user system, the central question is whether one user can read another's files. The home directory's mode decides whether others can traverse and list it, while each file's mode decides whether its contents are readable. Common patterns include:

- `755` on the home directory with `644` on documents: anyone can see filenames and read documents. This is convenient but not private.
- `700` on the home directory: no other ordinary user can enter. This is the safer default for shared machines.
- `770` with a shared group: a team can collaborate inside a group-owned directory.

Files created inside the home inherit permissions from the requested mode minus the user's umask. A umask of `022` produces `644` files and `755` directories; a umask of `077` produces `600` files and `700` directories. See [[Umask]] for the calculation and the planned User-Creation note for account defaults.

> [!important]+ SSH keys demand strict modes
>
> The SSH client refuses to use a private key that is readable by group or other users. A key with mode `644` produces an "UNPROTECTED PRIVATE KEY FILE" warning and is rejected. Set it to `600` with `chmod 600 ~/.ssh/id_ed25519`. The `.ssh` directory should be `700` and `authorized_keys` should be `600` or `644`.

## Practical: Inspecting Home Directories

The following commands are read-only unless stated otherwise. Run them in a lab with a test account such as `alice`.

List homes and their ownership:

```bash
ls -la /home
stat -c '%a %U %G %n' /home/*
```

Check for home directories writable by other users:

```bash
sudo find /home -maxdepth 2 -type d -perm /022 -ls 2>/dev/null
```

This finds directories with group-write or other-write bits set. A home directory writable by another user allows that user to plant files, including SSH configuration, in the victim's space.

Find files containing secrets by name pattern:

```bash
find /home/alice -maxdepth 3 -type f \( -name '*key*' -o -name '*secret*' -o -name '.netrc' \) -ls 2>/dev/null
```

This is a simple inventory step. In a real audit, use a dedicated secret scanner rather than relying on filenames alone.

Check SSH key permissions:

```bash
ls -l /home/alice/.ssh
stat -c '%a %n' /home/alice/.ssh/* 2>/dev/null
```

Verify SELinux or AppArmor context where applicable:

```bash
ls -Z /home/alice/.ssh 2>/dev/null
```

The `-Z` flag shows security labels on systems with SELinux. It is harmless to run where SELinux is absent; the output will be empty or unsupported. These mandatory access controls are covered in `05-Linux-and-Ethical-Hacking-Tools/Linux-Fundamentals/` notes on SELinux and AppArmor.

Create a test user in a lab to observe defaults:

```bash
sudo useradd -m -s /bin/bash testuser
sudo passwd testuser
sudo -u testuser bash -c 'umask; touch ~/probe; ls -l ~/probe'
```

The `-m` option tells `useradd` to create the home directory. The output shows the account's umask and the resulting file mode. Clean up after the exercise with `sudo userdel -r testuser`, which removes the account and its home directory. Only do this in a disposable lab VM.

> [!warning]+ Respect privacy and scope
>
> Inspecting other users' home directories is legitimate only on systems you own or are authorised to assess. In a workplace, policy and law may restrict access. Use test accounts in a lab for all exercises here.

## Security Analysis

Home directories are a rich target because they concentrate identity material.

- Credential theft. SSH private keys, cloud credentials, tokens in configuration files, and browser-stored passwords can all be read if file permissions are loose. A single user's home may unlock several other systems.
- Persistence through startup files. Shell files such as `.bashrc`, `.profile`, and desktop autostart entries run when a user logs in. An attacker with write access can add a command that re-establishes access.
- SSH authorized_keys. Adding a key to a user's `authorized_keys` grants passwordless login as that user, a common persistence technique. Monitoring this file is high value.
- History leakage. `.bash_history` may contain passwords typed as command arguments or API tokens pasted into commands. Encourage the use of environment variables or secret managers instead.
- Symlink attacks. If an attacker can write into a directory a privileged process trusts, they may replace a configuration file with a symbolic link to a sensitive target. See [[Symbolic-Links]] and [[tmp-directory]].
- Home directory encryption. Full-disk or home-directory encryption protects data at rest if a laptop is stolen. LUKS is covered in `05-Linux-and-Ethical-Hacking-Tools/Linux-Fundamentals/`. Note that encryption does not protect a running system from a logged-in attacker.

Detection engineering includes file-integrity monitoring of startup files and SSH keys, alerting on changes to `authorized_keys`, and auditing for world-readable private keys. Remediation includes tightening permissions, rotating exposed credentials, and moving secrets into a proper secret store.

## Advanced Topics

### Network home directories and automounting

Enterprises often place `/home` on a network file server using NFS or SMB, mounted on demand by the automounter. This lets a user log in to any workstation and see the same files. It also introduces risks: if the server is compromised, every home is exposed, and if client root maps to server root, privilege boundaries blur. Mount options and network filesystem security are discussed in [[Mounting]] and [[Filesystem-Types]].

### Quotas and disk limits

Because users can fill a shared filesystem, administrators set disk quotas per user or group. `quota`, `edquota`, and `xfs_quota` manage these limits, and `df -i` reveals inode exhaustion, which can occur when a user creates millions of tiny files. See [[Disk-Usage]].

### Home directories in containers and ephemeral systems

Containers often run without a persistent home, using a throwaway filesystem layer. Laptop users may have encrypted homes that are decrypted only at login. In both cases the security properties change: ephemeral homes reduce persistence for attackers, while encrypted homes protect against offline theft but not against live compromise.

### Dotfile hygiene

Because dotfiles are easy to overlook, they are a common place for sensitive data to accumulate. Review `~/.bashrc`, `~/.netrc`, `~/.gitconfig`, and cloud configuration periodically. A practical habit is to keep secrets out of files that may be synced or backed up to third-party services.

## Common Misconceptions

- "Home directories are always under `/home`." Root's home is `/root`, and some accounts use other paths such as `/var/lib/service`.
- "A hidden dotfile is secure." The leading dot only hides the name from a plain listing; it is not an access control.
- "`755` on a home means private." Others can list and traverse it; only file modes stop them reading contents.
- "Deleting a file from home removes it." It removes the directory entry; recovery tools may still find the data, and backups may retain it.

## Worked Example: Creating and Auditing an Account

Creating a user is a good way to see how home directories, ownership, and defaults fit together. The following sequence runs in a disposable lab VM.

```bash
sudo useradd -m -s /bin/bash -c 'Lab User' labuser
sudo passwd labuser
getent passwd labuser
ls -ld /home/labuser
sudo -u labuser bash -c 'umask; ls -la ~ | head'
```

The `-m` option creates the home directory, `-s` sets the login shell, and `-c` supplies a descriptive comment. `getent` shows the account record including the home path and numeric IDs. Listing the directory as the new user shows the skeleton files and the umask that will govern new files.

Set up SSH access for the test user with dummy keys only:

```bash
sudo -u labuser mkdir -m 700 -p /home/labuser/.ssh
sudo -u labuser bash -c 'echo "ssh-ed25519 AAA..." > /home/labuser/.ssh/authorized_keys'
sudo -u labuser chmod 600 /home/labuser/.ssh/authorized_keys
ls -ld /home/labuser/.ssh /home/labuser/.ssh/authorized_keys
```

The key text shown is a placeholder for a generated lab key, not a real credential. Generate one with `ssh-keygen` in the lab and substitute the public key. The permissions matter because the SSH server refuses to use an `authorized_keys` file that is writable by group or other users.

Audit the result with:

```bash
sudo find /home/labuser -maxdepth 3 -perm /022 -printf '%m %p\n' 2>/dev/null
stat -c '%a %U %G %n' /home/labuser /home/labuser/.ssh
```

Remove the account and its home when finished with `sudo userdel -r labuser`. Only do this in the lab.

## Home Directory Backup and Recovery

A home directory contains both irreplaceable user data and regenerable configuration. A sensible backup strategy distinguishes them. Documents and project files are irreplaceable and should be backed up regularly. Most dotfiles are configuration and can be restored from a version-controlled dotfile repository, which makes recovery faster and reduces backup size.

```bash
tar --exclude='./.cache' --exclude='./.local/share/Trash' -czf ~/home-backup.tgz -C ~ .
```

This creates a compressed archive while skipping cache and trash. Excluding too much can lose data, so list the exclusions explicitly and test restoration into a temporary directory:

```bash
mkdir -p /tmp/restore-test
tar -xzf ~/home-backup.tgz -C /tmp/restore-test
find /tmp/restore-test -maxdepth 2 -type f | head -n 20
```

Never rely on an archive that has not been restored at least once. If the home directory is encrypted, the backup must be encrypted too, and the key or passphrase must be stored separately from the backup medium.

## Troubleshooting Home Directory Access

Several distinct problems produce the same symptom of a user being unable to work in their home.

If a directory has the wrong owner, fix it with `sudo chown -R user:group /home/user`. This is common after copying files from another machine or restoring a backup as root.

If the mode is too restrictive, check each ancestor with `namei -l /home/user/path`. A parent without execute permission blocks traversal regardless of the target's mode.

If the filesystem is full or out of inodes, `df -h /home` and `df -i /home` reveal which. Cache directories under `~/.cache` are usually the cause and can be cleared safely, as described in [[Disk-Usage]].

If the home is on a network filesystem, a server outage or identity mapping mismatch may be the cause. Check mount state with `findmnt -T /home/user` and confirm that user IDs match on client and server.

If the shell reports that the home directory does not exist, check `/etc/passwd` with `getent passwd user`. An incorrect path there overrides any directory on disk.

## Summary

`/home` provides each ordinary user a personal workspace whose contents range from documents to high-value credentials. Creation defaults come from `/etc/passwd`, `/etc/skel`, and the umask, while the XDG specification organises configuration, data, cache, and runtime files. Correct permissions, especially on SSH material, and monitoring of startup files and keys are central to protecting both the user and the wider network.

## References

- [Filesystem Hierarchy Standard 3.0 — /home](https://refspecs.linuxfoundation.org/FHS_3.0/fhs/ch03s11.html) — Linux Foundation, 2015. Accessed 2026-11-25.
- [XDG Base Directory Specification](https://specifications.freedesktop.org/basedir-spec/basedir-spec-latest.html) — freedesktop.org, current. Accessed 2026-11-25.
- [man page: useradd(8)](https://man7.org/linux/man-pages/man8/useradd.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [OpenSSH documentation — ssh(1)](https://man.openbsd.org/ssh) — OpenBSD project, current. Accessed 2026-11-25.
- [man page: umask(2)](https://man7.org/linux/man-pages/man2/umask.2.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Ubuntu Server Documentation — User management](https://documentation.ubuntu.com/server/) — Canonical, current. Accessed 2026-11-25.
- [NIST SP 800-53 — Access Control family](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final) — NIST, 2020. Accessed 2026-11-25.
