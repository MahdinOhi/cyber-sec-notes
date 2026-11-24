---
title: run Directory
aliases:
  - /run
  - Runtime Data Directory
tags:
  - linux
  - filesystem
  - fhs
  - systemd
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# run Directory

> [!info]+ Key idea
>
> `/run` is a temporary filesystem that holds data relevant only to the current boot: PID files, sockets, locks, and per-user runtime directories. It is cleared on reboot, which makes it fast, self-cleaning, and a natural boundary between volatile state and persistent data.

## Introduction

Some data matters only while the machine is running. A daemon's process ID file, a socket that clients connect to, and a lock that prevents two instances of a service from starting are all useless after a reboot and potentially misleading if left behind. The Filesystem Hierarchy Standard introduced `/run` to give this volatile data a defined home.

Before `/run` existed, such files were scattered in `/var/run` and `/var/lock`. Modern systems keep those names as symbolic links so old software continues to work, while the real data lives in `/run`. This note explains what belongs in `/run`, how it is implemented as a tmpfs, how per-user runtime directories work, and what security considerations apply. It connects to [[var-directory]] for persistent data, [[tmp-directory]] for other temporary space, and [[Mounting]] for the tmpfs concept.

## What Belongs in /run

The FHS describes `/run` as holding data that is relevant to applications during a boot cycle. Typical contents include:

- Process identification files, usually with a `.pid` suffix, that record the PID of a running daemon.
- Unix domain sockets used for communication between processes.
- Lock files that coordinate access to shared resources.
- Runtime configuration generated at boot, such as resolved DNS settings.
- Per-user runtime directories under `/run/user/<uid>`.
- Mount points and state for services such as systemd, udev, and cryptsetup.

Inspect it:

```bash
ls -la /run
find /run -maxdepth 2 -type f -name '*.pid' -printf '%p\n' 2>/dev/null | head -n 20
```

The `/var/run` and `/var/lock` compatibility links can be confirmed with:

```bash
ls -ld /var/run /var/lock
readlink -f /var/run
```

On a typical system both resolve into `/run`, which means writing to `/var/run/foo.pid` actually writes to `/run/foo.pid`. Scripts that assume these are real directories still work.

> [!note]+ Why not just use /tmp
>
> `/tmp` is world-writable and shared by all users, which is unsuitable for trusted service state such as sockets and PID files. `/run` is owned by root and structured, so a regular user cannot replace a daemon's socket. That difference is the main reason for the separate directory.

## /run as a tmpfs

On almost all systems `/run` is a tmpfs, a filesystem stored in memory rather than on disk. Verify it:

```bash
df -hT /run
findmnt /run
```

The type is `tmpfs`, and the contents vanish when the machine reboots or the filesystem is unmounted. This has several useful consequences:

- Stale PID files and sockets cannot survive a reboot and mislead services on the next boot.
- Access is fast because no disk I/O is involved.
- The filesystem has a size limit, often a fraction of RAM, so it cannot grow without bound.
- Sensitive runtime material is not written to disk, which reduces exposure.

A tmpfs still consumes memory, so a process that writes a very large file into `/run` can push the system toward memory pressure. This is a less common problem than disk exhaustion in `/var`, but it is worth remembering when sizing systems.

## Per-User Runtime Directories

Systemd creates a directory at `/run/user/<uid>` for each logged-in user, owned by that user with mode `700`. The XDG Base Directory Specification calls this `XDG_RUNTIME_DIR`, and applications use it for user-level sockets and state. Check yours:

```bash
echo "$XDG_RUNTIME_DIR"
ls -ld /run/user/$(id -u)
```

A typical path is `/run/user/1000` for the first ordinary user. Applications such as pipewire, dbus, and browser helpers place their sockets here. Because the directory is private to the user and removed at logout, it is a safer place than `/tmp` for user-level communication.

The XDG specification is described in [[home-directory]], and the relationship with other temporary directories is discussed in [[tmp-directory]].

## PID Files and Their Risks

A PID file contains the numeric process ID of a running daemon. Other tools read it to signal or query the daemon. The pattern is simple but has a security flaw: if an attacker can write to the PID file, they can replace the number with that of a process the attacker chooses, causing a privileged tool to signal the wrong process.

Defences include:

- Keeping `/run` root-owned so ordinary users cannot write service PID files.
- Verifying that the PID in the file corresponds to the expected executable before acting on it.
- Using newer interfaces that avoid PID files entirely, such as systemd's service management.

Inspect a PID file pattern:

```bash
sudo find /run -type f -name '*.pid' -printf '%m %u %g %p\n' 2>/dev/null | head -n 20
```

Look for PID files that are writable by users other than root. Those deserve investigation.

## Practical: Inspecting /run

The following commands are read-only.

Show the mount and its usage:

```bash
findmnt /run
df -h /run
```

List sockets and their owners:

```bash
sudo find /run -type s -printf '%m %u %g %p\n' 2>/dev/null | head -n 20
```

Unix domain sockets are the `s` file type. Their permissions decide which users can connect, which is why `/run` is structured carefully.

Find files modified recently:

```bash
sudo find /run -type f -mmin -10 -printf '%TH:%TM %p\n' 2>/dev/null | sort
```

This reveals active changes and helps identify what is starting or restarting.

Check systemd's runtime state:

```bash
ls -la /run/systemd
systemctl status systemd-tmpfiles-setup --no-pager 2>/dev/null | head -n 10
```

The `systemd-tmpfiles-setup` service creates and cleans up volatile directories according to configuration in `/usr/lib/tmpfiles.d/` and `/etc/tmpfiles.d/`. This is the mechanism that establishes `/run/user/<uid>` at login and cleans it later.

> [!warning+] Inspection only
>
> Do not delete files from `/run` on a live system. A removed socket or PID file can break a running service until it is restarted. The commands above only read data.

## Security Analysis

`/run` is a trusted area for volatile service state, which gives it security relevance.

- Socket permissions. A world-writable Unix socket may allow any user to talk to a privileged service. Services should set restrictive modes and authenticate clients where needed.
- PID file tampering. As described above, writable PID files can redirect signals to unintended processes.
- Runtime credentials. Some services place temporary keys or authentication tokens in `/run`. Because tmpfs is memory-backed, these are not written to disk, but they are still readable by users with sufficient permissions.
- Per-user isolation. The `700` mode on `/run/user/<uid>` is important. A wider mode would let other users access sockets and state belonging to the user.
- Reboot hygiene. Because the contents vanish at boot, `/run` cannot be used to hide persistent malware. Attackers therefore pair runtime components with persistence elsewhere, such as startup files in [[home-directory]] or services configured through [[etc-directory]].
- Container runtime state. Container engines place socket files such as `/run/containerd/containerd.sock` in `/run`. Access to that socket often grants powerful control over containers, so its permissions are effectively a privilege boundary.

Detection engineering includes alerting on unexpected writes to `/run`, checking socket and PID file permissions, and monitoring access to container engine sockets. Remediation includes tightening modes, restarting affected services, and reviewing which users or groups can reach privileged sockets.

## Advanced Topics

### tmpfiles.d and lifecycle management

Systemd's tmpfiles mechanism creates, removes, and sets permissions on volatile and temporary files according to declarative configuration. A line in a `tmpfiles.d` file can create a directory with a specific mode and owner at boot, or remove old files by age. This is why `/run/user/<uid>` appears automatically and why `/tmp` and `/var/tmp` are cleaned. Understanding this mechanism prevents administrators from writing fragile custom cleanup scripts.

### /run and the mount namespace

Because `/run` is a mount point, a process in a different mount namespace may see a different `/run`. Containers typically have their own `/run`, which isolates their sockets from the host. A bind mount of the host's container engine socket into a container is a common privilege escalation path in loosely configured environments. Mount namespaces are covered in [[Root-Directory]] and [[Mounting]].

### Comparison with /dev/shm

`/dev/shm` is another tmpfs, focused on shared memory and POSIX shared memory objects. It is world-writable with the sticky bit, similar to `/tmp`, while `/run` is root-controlled. Applications that need large shared memory use `/dev/shm`; applications that need trusted service state use `/run`. Both are volatile and consume RAM. See [[dev-directory]].

## Common Misconceptions

- "`/run` is the same as `/var/run`." The latter is now a symbolic link to the former.
- "`/run` files are backed up." They are volatile and disappear at reboot by design.
- "Any user can write service sockets there." `/run` itself is root-owned; only specific subdirectories are delegated to users.
- "Clearing `/run` is a safe general cleanup step." It can break running services, so it should be left to the system's lifecycle management.

## Worked Example: Seeing Runtime State Disappear

A short lab exercise makes the volatile nature of `/run` clear.

```bash
echo 'lab marker' > /run/lab-marker.txt
stat -c '%n %s bytes inode %i' /run/lab-marker.txt
cat /run/lab-marker.txt
findmnt /run
```

The file exists now and reports a path under `/run`. Because `/run` is a tmpfs, the data lives in memory. On a reboot it will be gone. Do not reboot a shared machine just to observe this; use a disposable virtual machine if you want to confirm it directly.

Create a user-level runtime file and observe its private directory:

```bash
printf 'XDG_RUNTIME_DIR=%s\n' "$XDG_RUNTIME_DIR"
ls -ld /run/user/$(id -u)
echo test > "$XDG_RUNTIME_DIR/lab.sock.name"
ls -l "$XDG_RUNTIME_DIR"
rm -f "$XDG_RUNTIME_DIR/lab.sock.name"
```

The directory is owned by you with mode `700`, which prevents other users from accessing your sockets. This is why applications place session buses and helpers there rather than in `/tmp`. See [[home-directory]] for the XDG specification.

> [!warning]+ Do not remove runtime directories manually
>
> Deleting `/run/user/<uid>` while a session is active can break desktop services. Let the system manage these directories through systemd-tmpfiles and the login manager.

## Runtime Files and Services

Services use `/run` for sockets, PID files, and generated configuration. Inspect a running system:

```bash
sudo find /run -maxdepth 3 \( -type s -o -name '*.pid' \) -printf '%y %m %u %p\n' 2>/dev/null | head -n 30
systemctl status systemd-tmpfiles-setup --no-pager 2>/dev/null | head -n 12
```

A Unix socket's mode decides which clients may connect. A PID file should be writable only by the service account or root, as described in [[run-directory]]. If you find a PID file writable by a broader set of users, investigate, because it can be used to redirect signals.

Systemd services can be given private runtime directories with `RuntimeDirectory=` in a unit:

```ini
[Service]
RuntimeDirectory=myapp
RuntimeDirectoryMode=0700
UMask=0077
ExecStart=/usr/local/bin/myapp
```

This creates `/run/myapp` with the specified mode at service start and removes it at stop. It is cleaner than having the application create the directory itself, because systemd handles lifecycle and cleanup. Check the result with `systemctl cat` and `findmnt -T /run/myapp`.

## Troubleshooting /run Problems

If a service cannot create its socket, check whether the parent directory exists and is owned by the service user. A stale socket left by an earlier instance can block startup; verify that no process is using it with `sudo lsof /run/service.sock` before removing it.

If a service reports that its PID file is invalid, check whether the file was written by a different user or whether the process ID has been recycled. Prefer service management through systemd rather than raw PID files where possible.

If disk tools report that `/run` is full, remember that it is a tmpfs with a size limit. Removing large files there frees memory, but the real fix is to find which service wrote them, using `lsof +D /run` as described in [[tmp-directory]].

Finally, if a path under `/run` appears in `/etc/fstab` or application configuration, it will not survive a reboot. Persistent configuration must live in `/etc`, and persistent data in `/var`, as explained in [[Linux-Filesystem-Hierarchy]].

## Runtime Directories in Service Design

A well-designed service declares its runtime needs rather than guessing paths. Systemd provides several directives for this purpose, and understanding them helps you read unit files confidently.

```ini
[Service]
RuntimeDirectory=myapp
RuntimeDirectoryMode=0750
StateDirectory=myapp
StateDirectoryMode=0750
CacheDirectory=myapp
UMask=0027
ExecStart=/usr/local/bin/myapp
```

`RuntimeDirectory` creates a directory under `/run`, which is volatile. `StateDirectory` creates one under `/var/lib`, which persists. `CacheDirectory` creates one under `/var/cache`, which can be cleared. Choosing the right one is a design decision: a socket belongs in runtime state, a database belongs in state, and downloadable artifacts belong in cache.

Verify the result in a lab:

```bash
systemctl daemon-reload
sudo systemctl restart myapp.service
findmnt -T /run/myapp
stat -c '%a %U %G %n' /run/myapp /var/lib/myapp /var/cache/myapp 2>/dev/null
```

The mount type for `/run/myapp` should be tmpfs, while the state and cache directories should be on the root filesystem or another persistent mount.

> [!warning]+ Restarting services in a lab
>
> Restarting a service interrupts it. Do this only in a disposable virtual machine and confirm that no other work depends on the service.

## Worked Example: Following a Socket

Unix domain sockets are a common reason a service uses `/run`. The following commands show how a socket is created, who owns it, and how a client reaches it.

```bash
sudo find /run -maxdepth 3 -type s -printf '%m %u %g %p\n' 2>/dev/null | head -n 20
ss -xl 2>/dev/null | head -n 20
sudo lsof -U 2>/dev/null | head -n 20
```

`ss -xl` lists UNIX sockets and `lsof -U` shows which processes have them open. Compare the path with the file permissions. A socket with mode `666` allows any user to connect, which may be intended for a user service but is dangerous for an administrative control socket.

If a client reports that the socket is missing, check whether the service is running and whether the client and server see the same mount namespace. In containers, a socket created in one namespace is not visible in another unless the path is bind-mounted, as described in [[Mounting]].

## Troubleshooting Volatile State

A service that works after installation but fails after a reboot is often relying on state that should have been persistent. Check whether the service writes configuration or data into `/run` and expects it to survive. Configuration belongs in `/etc` and data in `/var/lib`, as described in [[Linux-Filesystem-Hierarchy]].

A service that fails to start because its runtime directory is missing may need a `RuntimeDirectory=` directive or a tmpfiles configuration file. Inspect the service unit with `systemctl cat` and the tmpfiles configuration under `/etc/tmpfiles.d/`.

A permission error on a runtime file may arise because the service runs as a different user after an update. Check the user in the unit file and the ownership with `stat`. Fix both together, because changing only the directory owner leaves files created earlier with the wrong owner.

## Summary

`/run` is a tmpfs-backed directory for data that matters only during the current boot: PID files, sockets, locks, generated configuration, and per-user runtime directories. It replaces the older `/var/run` and `/var/lock` locations and is cleaned automatically at reboot. Its root-owned structure and private per-user directories make it a trusted alternative to world-writable `/tmp`, with socket permissions and PID file integrity as the main security concerns.

## References

- [Filesystem Hierarchy Standard 3.0 — /run](https://refspecs.linuxfoundation.org/FHS_3.0/fhs/ch03s15.html) — Linux Foundation, 2015. Accessed 2026-11-25.
- [systemd Documentation — systemd-tmpfiles](https://www.freedesktop.org/software/systemd/man/latest/systemd-tmpfiles.html) — freedesktop.org, current. Accessed 2026-11-25.
- [XDG Base Directory Specification](https://specifications.freedesktop.org/basedir-spec/basedir-spec-latest.html) — freedesktop.org, current. Accessed 2026-11-25.
- [Linux Kernel Documentation — tmpfs](https://docs.kernel.org/filesystems/tmpfs.html) — The Linux Kernel Organization, current. Accessed 2026-11-25.
- [man page: hier(7)](https://man7.org/linux/man-pages/man7/hier.7.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [systemd Documentation — socket units](https://www.freedesktop.org/software/systemd/man/latest/systemd.socket.html) — freedesktop.org, current. Accessed 2026-11-25.
- [MITRE ATT&CK — Hijack Execution Flow](https://attack.mitre.org/techniques/T1574/) — MITRE, current. Accessed 2026-11-25.
