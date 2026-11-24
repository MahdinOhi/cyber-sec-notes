---
title: Umask
aliases:
  - User File Creation Mode Mask
  - umask value
  - 0022
tags:
  - linux
  - filesystem
  - permissions
  - shell
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Umask

> [!info]+ Key idea
>
> The umask is a per-process value that removes permission bits from newly created files and directories. A typical umask of `022` turns requested mode `666` into `644` for files and `777` into `755` for directories.

## Introduction

When a program creates a file, it asks the kernel for an initial mode. A text editor might request `666`, meaning read and write for everyone, and a directory creation might request `777`, meaning full access for everyone. Those defaults would be far too open, so Linux applies a user file creation mode mask, shortened to umask, which strips bits from the request before the inode is created.

The umask is one of the quiet defaults that shape the security of a system. A user with umask `022` creates world-readable files; a user with umask `077` creates private files. A server that runs services with a loose umask may expose generated credentials, while one with a strict umask may break group collaboration that expects group-write files.

This note explains how the umask calculation works, how to view and set it, where it is configured for shells, login sessions, and services, and how it interacts with [[SGID]] directories and [[ACLs]]. It builds on [[Filesystem-Permissions]] and connects to [[home-directory]] and [[etc-directory]].

## How the Calculation Works

The kernel applies the umask with a bitwise operation:

```text
resulting mode = requested mode AND NOT umask
```

In octal, this is easy to compute digit by digit. A umask digit tells you which bits to clear:

- Umask digit 0 clears nothing.
- Umask digit 1 clears execute.
- Umask digit 2 clears write.
- Umask digit 3 clears write and execute.
- Umask digit 4 clears read.
- Umask digit 5 clears read and execute.
- Umask digit 6 clears read and write.
- Umask digit 7 clears everything.

Common examples:

| Umask | File mode from 666 | Directory mode from 777 | Effect |
|---|---|---|---|
| `022` | `644` | `755` | Others can read, not write |
| `002` | `664` | `775` | Group can write, useful for collaboration |
| `077` | `600` | `700` | Private to owner |
| `027` | `640` | `750` | Group can read, others cannot |
| `000` | `666` | `777` | No restriction, rarely appropriate |

Notice that files never become executable by creation under normal circumstances, because the typical request is `666` with no execute bits. To make a file executable you must explicitly use `chmod +x`. Directories, by contrast, are requested with `777` and need execute for traversal, so they end up with `755` or similar.

> [!note]+ Why the file request is 666
>
> The mode `666` asks for read and write for all classes but no execute. The umask then removes what the policy does not allow. The executable bit is added deliberately by tools that create programs or scripts.

## Viewing and Setting the Umask

View the current umask:

```bash
umask
umask -S
```

The first form prints the octal value such as `0022`, and `-S` prints a symbolic form such as `u=rwx,g=rx,o=rx`. Set it by passing an octal value:

```bash
umask 077
touch private.txt
mkdir privatedir
stat -c '%a %n' private.txt privatedir
```

Expected results are `600` for the file and `700` for the directory. Restore the previous value afterwards:

```bash
umask 022
```

The umask is a property of the shell process and is inherited by child processes. Changing it in one terminal does not affect other terminals or the wider system unless it is set in a configuration file that new sessions read.

> [!warning]+ Temporary changes are local
>
> A `umask` command in a shell affects only that shell and its future children. It does not change files that already exist and does not affect other users. Use configuration files for persistent policy.

## Where the Umask Is Configured

Different session types get their umask from different places.

### Login shells

For Bash login shells, the umask is commonly set in `/etc/profile` or in files under `/etc/profile.d/`, and users can override it in `~/.profile` or `~/.bash_profile`. These files are described in [[etc-directory]] and [[home-directory]]. Inspect them:

```bash
grep -R 'umask' /etc/profile /etc/profile.d ~/.profile ~/.bashrc 2>/dev/null
```

On many Debian-based systems the default is set indirectly through `/etc/login.defs` with a `UMASK` directive, and PAM applies it at login using `pam_umask`. On systems with systemd, a login manager may apply a default from its own configuration. This variety is why the same user can see different umasks in a console login, an SSH session, and a graphical desktop session.

### PAM

The `pam_umask` module reads the umask from `/etc/login.defs`, from a user's GECOS field, or from a `umask=` parameter in PAM configuration. PAM is covered in the planned PAM note in `05-Linux-and-Ethical-Hacking-Tools/Linux-Fundamentals/`.

### Systemd services

Systemd provides a `Umask=` directive in unit files. A service that handles secrets should set a restrictive umask explicitly:

```ini
[Service]
UMask=0077
ExecStart=/usr/local/bin/my-service
```

Check a service's effective configuration with:

```bash
systemctl show -p UMask ssh.service 2>/dev/null
```

The value may be shown in octal or symbolic form. Setting `UMask=0000` in a service is a security smell, because generated files will be world-readable and writable unless the application sets modes itself.

### Sudo

Sudo can enforce a umask for commands it runs through the `umask` setting in `/etc/sudoers`, as discussed in [[etc-directory]]. This prevents a privileged command from creating files that are more open than the policy allows.

## Practical: Observing the Umask

The following commands are safe in a lab directory.

Compare file modes under two umasks:

```bash
mkdir -p ~/lab-umask && cd ~/lab-umask
umask 022; touch open.txt; mkdir opendir
umask 077; touch closed.txt; mkdir closeddir
stat -c '%a %A %n' open.txt closed.txt opendir closeddir
```

The results show `644` versus `600` and `755` versus `700`.

Observe inheritance from a parent process:

```bash
(umask 027; bash -c 'umask; touch child.txt; stat -c "%a %n" child.txt')
```

The subshell sets the umask, and the child Bash inherits it. This demonstrates that the umask is process state passed to children.

Check several session types:

```bash
umask
sudo umask
su -c 'umask' 2>/dev/null
```

These may differ because each session reads different configuration. In a lab, this is a useful way to understand why files created by different mechanisms have different modes.

Check a running process's umask through procfs:

```bash
grep '^Umask' /proc/self/status
```

Procfs exposes the umask as part of process status, as described in [[proc-directory]]. This is a reliable way to confirm the value inside a process.

> [!tip]+ Use a restrictive umask for secrets
>
> Scripts that generate keys, tokens, or configuration containing credentials should set `umask 077` before writing them. The alternative is to create files with explicit restrictive modes using `mktemp` or `os.open`, as described in [[tmp-directory]].

## Umask, Setgid Directories, and ACLs

In a shared directory with the setgid bit, described in [[SGID]], a umask of `002` produces group-writable files, which lets team members edit each other's work. A umask of `022` produces group-readable but not group-writable files, which breaks that workflow. This is why collaboration setups usually combine three pieces:

- Setgid on the directory for inherited group ownership.
- A umask of `002` for group-write permission.
- Optionally a default ACL, described in [[ACLs]], for finer-grained inherited access.

The order of operations matters. The kernel applies the umask to the requested mode at creation, then the filesystem applies inherited ACL entries. The displayed mode can therefore be misleading, and `getfacl` is the authoritative check.

## Security Analysis

The umask is a simple but meaningful control.

- Secrets exposure. A loose umask such as `000` or `002` can cause generated credentials to be readable by other users. This is a common finding in service configurations and cron jobs.
- Group collaboration. A strict umask such as `077` can silently break workflows that rely on group-writable files. The fix is usually a deliberate `002` in the relevant context, not a global loosening.
- Privileged automation. A script run as root with umask `022` creates world-readable files. If those files contain configuration or temporary secrets, that is a vulnerability. Set `umask 077` at the top of privileged scripts.
- Inconsistent defaults. Different session types may apply different umasks, making behaviour hard to predict. Document the policy and verify with `/proc/<pid>/status`.
- Interaction with special bits. The umask applies only to newly created files and directories; it does not change existing modes or special bits. See [[Special-Permissions]].

Detection engineering can include checking service units for weak `UMask=` values and scanning for sensitive files with overly broad modes. Remediation includes setting a restrictive umask in the relevant configuration, tightening modes on existing files with `chmod`, and rotating any secrets that may have been exposed.

## Advanced Topics

### The umask syscall and process inheritance

The `umask()` system call sets the mask for the calling process. Shells expose it with the `umask` builtin. Child processes inherit the value, which is why a single setting at the top of a script affects everything it creates. Libraries such as Python's `os.umask` provide the same capability.

### Umask and mkdir modes

Directory creation requests mode `777`, so the umask must leave execute bits for traversal. A umask of `077` produces `700`, which is private but functional. A umask of `777` would produce a directory with no permissions at all, effectively unusable even by its owner. This illustrates why extremely restrictive umasks can be self-defeating.

### Default ACLs overriding expectations

When a default ACL exists on a directory, the effective permissions of new files may grant more access than the umask alone suggests. Always use `getfacl` when a shared directory is involved, as described in [[ACLs]].

### Umask in containers and CI

Container images and CI runners sometimes set unusual umasks. A build step that produces artifacts with restrictive modes may break a later step running as a different user. Conversely, a permissive umask may expose credentials in build logs or caches. Set the umask explicitly in automation rather than relying on the base image.

## Common Misconceptions

- "The umask adds permissions." It only removes bits from requests.
- "Changing the umask fixes existing files." It affects only newly created objects; use `chmod` for existing ones.
- "Files created by default are executable." They are not, because the request is `666`.
- "The umask is the same in every session." It depends on shell, PAM, systemd, and sudo configuration.
- "A umask of 000 is never used." It exists but is almost always inappropriate outside a controlled environment.

## Worked Example: Umask Across Session Types

A user can see different umasks depending on how they log in. This lab exercise makes the causes visible.

```bash
echo "interactive shell: $(umask)"
su -c 'echo "su shell: $(umask)"' 2>/dev/null
sudo bash -c 'echo "sudo shell: $(umask)"'
systemctl show -p UMask ssh.service 2>/dev/null
grep -R 'umask' /etc/profile /etc/profile.d /etc/login.defs ~/.profile 2>/dev/null | head -n 20
```

Each line has a different source. An interactive shell reads profile files. `su` may apply PAM settings. `sudo` can enforce a umask from sudoers. A service uses its unit's `UMask=` directive. When a file appears with unexpected permissions, identify which session created it before changing a global setting.

Create files in each context to observe the result:

```bash
umask 022; touch /tmp/lab-umask-022
sudo bash -c 'umask 077; touch /tmp/lab-umask-sudo'
stat -c '%a %U %n' /tmp/lab-umask-022 /tmp/lab-umask-sudo
rm -f /tmp/lab-umask-022 /tmp/lab-umask-sudo
```

The root-created file with umask `077` is private to root. A service using the same umask would produce private files, which is often exactly what is wanted for generated keys.

## Umask and Secret Handling

Generated credentials are a common source of exposure. A configuration script that writes an API token with default permissions may create a world-readable file if the umask is permissive. Two defences work together:

```bash
umask 077
token_file=$(mktemp /tmp/token.XXXXXXXX)
printf 'dummy-token-value' > "$token_file"
stat -c '%a %n' "$token_file"
rm -f "$token_file"
```

The umask ensures restrictive defaults for everything the script creates, and `mktemp` ensures an unpredictable name with mode `600` from the moment of creation. See [[tmp-directory]] for why the atomic step matters. In Python, `os.umask(0o077)` at the start of a script has the same effect for subsequent file creation.

For a service, set `UMask=0077` in the unit as described in [[Umask]]. Verify with `systemctl show -p UMask` and by inspecting a file the service created. If a daemon already created files with loose modes, changing the umask does not fix them; use `chmod` on the existing files too.

## Troubleshooting Umask Issues

If group members cannot edit files created by a colleague, the umask is a likely cause. A value of `022` removes group write. Use `002` in the relevant session or configure a default ACL, as described in [[ACLs]] and [[SGID]].

If files are unexpectedly private, check for a umask of `077` in a profile, PAM configuration, or service unit. A restrictive value can be as disruptive as a loose one.

If the umask changes between terminals, compare shell startup files. Login shells and non-login shells read different files, so a setting in `~/.bash_profile` may affect one but not the other. This is covered in the planned Bash and Login-Shells notes.

Finally, remember that the umask does not affect files created by a different user or copied with a tool that sets modes explicitly. `cp -p` preserves the source mode rather than applying the umask, and `install -m` sets a requested mode directly. Use `stat` to verify the actual result.

## Umask and New Directories

Directory creation requests mode `777`, so the umask determines whether others can traverse new directories. A umask of `077` produces `700`, which is private and functional. A umask of `027` produces `750`, allowing a group to traverse but denying others. A umask of `002` produces `775`, which supports group collaboration.

```bash
for mask in 022 027 077 002; do
  (umask "$mask"; mkdir -p "dir-$mask"; stat -c "$mask -> %a %n" "dir-$mask")
done
```

This loop creates four directories with different umasks and shows the results. Clean them up with `rmdir dir-*` afterwards. Notice that directory modes always retain execute for the owner, because a directory without owner execute cannot be used even by its creator.

## Umask in Cron and Automation

Scheduled jobs and services do not read your interactive shell profile. Their umask comes from the service manager or from the cron daemon's environment. If a cron job creates files that are more open than expected, set the umask explicitly in the job or script.

```bash
crontab -l 2>/dev/null
grep -R 'UMASK' /etc/crontab /etc/cron.d 2>/dev/null
```

A line in a crontab can set `UMASK=077` before jobs run. In a systemd service, use `UMask=0077` in the unit as described in [[Umask]]. In a Bash script, call `umask 077` at the top. These three contexts cover most automation.

Verify by inspecting a file the job created:

```bash
stat -c '%a %U %n' /path/to/generated-file
```

If the mode is broader than intended, find which context created it and fix that context rather than changing files after the fact. Future runs would otherwise recreate the problem.

## Umask Misconceptions in Practice

The umask is a mask, not a mode. A umask of `022` does not mean files will have mode `022`; it means bits `022` are removed from requests. The resulting mode depends on what the application requested, which is why a tool using `install -m` or `os.open` with an explicit mode can ignore the umask.

Also, the umask does not retroactively fix existing files. Changing it in a profile affects only future creations in that session. Use `chmod` for existing files and include the change in your remediation plan if secrets were exposed, as described in [[Filesystem-Security]].

## Summary

The umask removes permission bits from newly created files and directories, turning common requests of `666` and `777` into modes such as `644`, `755`, `600`, or `700`. It is process state inherited by children and configured through shell profiles, PAM, systemd units, and sudo. Combined with setgid directories and ACLs, it determines how shared and private files behave, and a weak umask is a recognised way that secrets become exposed.

## References

- [man page: umask(2)](https://man7.org/linux/man-pages/man2/umask.2.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Bash Reference Manual — umask](https://www.gnu.org/software/bash/manual/bash.html#index-umask) — Free Software Foundation, current. Accessed 2026-11-25.
- [systemd Documentation — systemd.exec UMask](https://www.freedesktop.org/software/systemd/man/latest/systemd.exec.html) — freedesktop.org, current. Accessed 2026-11-25.
- [Linux-PAM Documentation — pam_umask](http://www.linux-pam.org/Linux-PAM-html/sag-pam_umask.html) — Linux-PAM project, current. Accessed 2026-11-25.
- [man page: login.defs(5)](https://man7.org/linux/man-pages/man5/login.defs.5.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [man page: proc(5)](https://man7.org/linux/man-pages/man5/proc.5.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [man page: acl(5)](https://man7.org/linux/man-pages/man5/acl.5.html) — Linux man-pages project, current. Accessed 2026-11-25.
