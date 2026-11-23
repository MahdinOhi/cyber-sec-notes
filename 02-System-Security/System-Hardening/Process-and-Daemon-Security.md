---
title: Process and Daemon Security
aliases:
  - Daemon Security
  - Process Hardening
  - Processes and /proc
tags:
  - system-security
  - hardening
  - processes
  - linux
  - windows
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Process and Daemon Security

> [!info]+ Key idea
>
> A service is only as safe as the process that implements it. Securing daemons means running them with the least privilege they need, isolating them from the rest of the host, and being able to inspect what is actually running. `ps` and `/proc` provide that visibility on Linux; Task Manager, PowerShell, and Sysinternals tools provide it on Windows.

## Processes, daemons, and why their design matters

A process is an instance of a program in execution, with its own memory, file descriptors, credentials, and security context. A daemon is a process that runs in the background without an interactive user, usually started and supervised by the operating system. The two words are often used interchangeably, but the security discussion focuses on long-running background processes because they are reachable by remote clients and often run with elevated privilege.

Consider a web server. It must bind a privileged port, read its configuration, and serve files. If it runs as root and a flaw lets an attacker execute code, that code is root and the whole host is lost. If it binds the port, drops to an unprivileged user, and is confined to a directory, the same flaw gives the attacker only the web server's narrow world. The difference is entirely in process design and configuration, not in the vulnerability itself.

This is an application of [[Principle-of-Least-Privilege]] at the process level and a concrete example of the constraint step in [[Attack-Surface-Reduction]].

## Unix process credentials

Every Linux process carries credentials that the kernel checks on each privileged operation. The important ones are:

- Real, effective, and saved user IDs (UID) and group IDs (GID). The effective UID decides most permission checks.
- Supplementary groups, which grant additional group permissions.
- Capabilities, which split root's power into about forty independent privileges, such as `CAP_NET_BIND_SERVICE` (bind ports below 1024) or `CAP_SYS_ADMIN` (broad administrative operations).
- The security context from a mandatory access control system such as SELinux or AppArmor.

A process started as root can deliberately reduce its privilege. Two common patterns are:

- Setuid-style dropping: after startup tasks such as binding a low port are complete, the process calls `setuid()` and `setgid()` to a dedicated unprivileged account, and clears supplementary groups. Forgetting to clear supplementary groups is a classic bug.
- Capability-based design: the process keeps only one or two capabilities, such as `CAP_NET_BIND_SERVICE`, and never becomes fully root. systemd's `AmbientCapabilities=` and `CapabilityBoundingSet=` directives support this.

> [!note]+ Why privilege dropping is not enough alone
>
> Dropping privileges at startup protects against later compromise, but a defect that lets an attacker act before the drop, or a bug in the drop itself, defeats it. Defense in depth adds a dedicated user, read-only filesystems where possible, `NoNewPrivileges`, seccomp filters, and a mandatory access control profile.

## Isolation concepts: chroot, namespaces, and containers

Isolation limits what a compromised process can see and touch. Three related concepts are worth distinguishing:

- A chroot changes the root directory seen by a process. Paths such as `/etc/passwd` now resolve inside the chroot. It is a filesystem boundary only; it does not restrict network access or system calls, and a root process inside a poorly built chroot can sometimes escape.
- A namespace virtualises a kernel resource so a process sees its own copy. Linux has namespaces for PIDs, network stacks, mount points, users, interprocess communication, UTS (hostname), and cgroups. A process in a new PID namespace believes it is PID 1; a process in a new network namespace sees only its own interfaces.
- A container combines namespaces, cgroups, a root filesystem, and usually a capability drop and a seccomp filter into a single isolated environment. It is not a virtual machine: all containers share the host kernel, so a kernel flaw can break the boundary.

For a hardened host, the practical advice is to run daemons as dedicated users, give them a minimal capability set, and prefer container or sandbox technologies when the application supports them. Docker and Podman lab usage is introduced in the learning plan's tool list.

On Windows, the equivalents include low-privileged service accounts, service isolation with virtual accounts, Job Objects for resource limits, and AppContainer or WDAC for restricting what code can run. Windows Defender Application Control and Microsoft Defender are introduced in [[Introduction-to-System-Hardening]] and covered in depth in Module 6.

## Inspecting processes on Linux with `ps`

`ps` (process status) reads process information from the kernel, mainly through `/proc`. It is the first tool to reach for when checking what is really running.

```bash
# Purpose: list every process with user, resource usage, and full command line.
# Syntax: ps [options]
# Privileges: none for the local system's processes; sudo reveals more detail for other users.
ps aux

# Tree view, useful for finding which parent started a suspicious child:
ps auxf

# Show threads as well as processes:
ps -eLf

# Select specific columns for scripting:
ps -eo pid,ppid,user,stat,comm,args --sort=-%cpu | head -20
```

Flag explanation:

- `a` includes processes belonging to other users, not just the current user.
- `u` adds the owning user, CPU and memory usage, and start time.
- `x` includes processes not attached to a terminal, which is where daemons live.
- `f` displays a forest (parent-child tree).
- `-e` selects every process; `-o` chooses output columns; `--sort=-%cpu` sorts by CPU usage descending.

Illustrative output:

```text
# Example output on Ubuntu 24.04 (illustrative)
USER   PID  PPID %CPU %MEM  STAT START   TIME COMMAND
root     1     0  0.0  0.4  Ss   09:10   0:02 /sbin/init splash
root   612     1  0.0  0.5  Ss   09:11   0:00 sshd: /usr/sbin/sshd -D
www-data 934  912  0.1  1.2  S    09:14   0:01 nginx: worker process
labsvc 1042    1  0.0  0.6  Ss   09:15   0:00 /usr/local/bin/lab-daemon
```

Reading the output like a security analyst:

- PID 1 is the init system (systemd), the ancestor of nearly everything.
- PID 612 is SSH running as root, which is normal because it needs to authenticate users before dropping to their identity.
- PID 934 is an nginx worker running as `www-data`, a low-privileged account, which is the desired design.
- PID 1042 runs as `labsvc`, a dedicated service account, which is also desirable.

The `STAT` column encodes state: `S` sleeping, `R` running, `D` uninterruptible sleep (often disk I/O), `Z` zombie, `T` stopped, and modifiers such as `s` session leader and `<` high priority. Unexpected processes, odd command lines, or a daemon running as root when it should not are investigation triggers.

Possible errors: in some minimal containers `ps` is missing; install the `procps` package. A process may disappear between listing and inspection because it was short-lived, which is why repeated sampling or audit logging is needed for detection.

Security implication: `ps` shows command lines, which can contain secrets passed as arguments, such as a database password in a `--password` flag. That is a reason to pass secrets through files or environment variables protected by permissions rather than command-line arguments.

Verification: after configuring a daemon to run as a dedicated user, `ps -eo user,comm | grep <daemon>` should show that user.

## Inspecting processes through `/proc`

`/proc` is a virtual filesystem that the kernel populates with information about processes and system state. It is not stored on disk; reading a file there asks the kernel for current data. Each process has a directory named after its PID.

```bash
# Purpose: inspect process 612 through the /proc filesystem.
# Privileges: own processes fully; root for other users' details.
sudo cat /proc/612/status      # name, state, UIDs, GIDs, capabilities
sudo ls -l /proc/612/fd        # open file descriptors, including sockets
sudo cat /proc/612/cmdline | tr '\0' ' '   # original command line, NUL-separated
sudo cat /proc/612/environ | tr '\0' '\n'  # environment variables (may contain secrets)
sudo readlink /proc/612/exe    # the actual executable on disk
sudo cat /proc/612/cgroup      # which cgroup the process belongs to
```

Illustrative output from `/proc/612/status`:

```text
# Example output on Ubuntu 24.04 (illustrative)
Name:   sshd
State:  S (sleeping)
Pid:    612
PPid:   1
Uid:    0   0   0   0
Gid:    0   0   0   0
CapEff: 00000000a80425fb
NoNewPrivs: 0
```

Interpretation: `Uid` shows real, effective, saved, and filesystem UIDs; all zero here means root. `CapEff` is the effective capability bitmask. A running service that unexpectedly has full capabilities is a hardening gap. `NoNewPrivs: 1` would indicate the process cannot gain new privileges through executables.

Useful system-wide `/proc` files include `/proc/cpuinfo`, `/proc/meminfo`, `/proc/net/tcp` (raw socket table), and `/proc/sys/` (kernel tunable parameters). Kernel parameters are a hardening topic in their own right and are touched in Module 3's [[Operating-System-Configuration]].

Security implication: `/proc/<pid>/environ` and `/proc/<pid>/mem` can expose secrets and process memory. Default permissions restrict other users, but a misconfigured `hidepid` mount option or a privileged attacker can bypass that. Access to these paths is itself a sensitive capability.

## Windows process inventory

Windows exposes process information through Task Manager, Resource Monitor, PowerShell, and the Sysinternals suite.

```powershell
# Purpose: list running processes with ID, name, and owning user.
# Syntax: Get-Process [-Name <name>] [options]
# Privileges: none for basic listing; administrator for full detail.
Get-Process | Select-Object Id, ProcessName, UserName, Path, StartTime

# A specific process:
Get-Process -Name spoolsv | Format-List *

# Map a listening port to a process (companion to ss on Linux):
Get-NetTCPConnection -LocalPort 445 -State Listen |
    ForEach-Object { Get-Process -Id $_.OwningProcess }
```

Illustrative output:

```text
# Example output on Windows 11 23H2 (illustrative)
   Id ProcessName  UserName                 Path
   -- -----------  --------                 ----
 1244 spoolsv      NT AUTHORITY\SYSTEM      C:\Windows\System32\spoolsv.exe
 3108 sshd         NT AUTHORITY\SYSTEM      C:\Windows\System32\openssh\sshd.exe
 4216 powershell   LAB-VM01\labuser         C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe
```

Security interpretation: services running as `NT AUTHORITY\SYSTEM` have very high privilege, equivalent in impact to root on Linux. The path field is important: a process named `svchost.exe` running from `C:\Users\labuser\AppData\` instead of `C:\Windows\System32\` is a strong malware indicator. Sysmon, covered in Module 6, records this kind of detail continuously.

`Get-CimInstance Win32_Process` adds the command line and parent process ID:

```powershell
Get-CimInstance Win32_Process |
    Select-Object ProcessId, ParentProcessId, Name, CommandLine |
    Format-Table -Wrap
```

Possible errors: `Get-Process` may show blank `Path` or `UserName` for protected processes or without elevation; "Cannot find a process with the name ..." means the process is not running. Verification: after changing a service account, restart the service and confirm the new owner in `Get-CimInstance Win32_Service`.

## Hardening daemons: a practical checklist

For every daemon that must remain, work through these questions:

1. Does it need to listen on all interfaces, or only loopback or one management address? See [[Network-Service-Hardening]].
2. Can it run as a dedicated unprivileged account with no login shell?
3. Does it need full root or SYSTEM, or can it use capabilities or a restricted service account?
4. Can `NoNewPrivileges`, `PrivateTmp`, `ProtectSystem`, and similar systemd properties be enabled safely?
5. Is its configuration file writable only by administrators, and owned by root or the service account as appropriate?
6. Is its logging enabled and forwarded, so a compromise is visible?
7. Is there a resource limit so a defect cannot consume all memory or CPU?
8. Is there a rollback and a monitoring rule for the change?

On Windows, translate items 2 and 3 into a dedicated service account, item 5 into NTFS permissions with `icacls`, and item 7 into Job Objects or service recovery settings.

> [!warning]+ Changing the account a daemon runs as can break it
>
> A daemon may rely on reading a key, writing a directory, or binding a port that only its current account can access. Test in the lab, check file ownership and capabilities, and keep a tested rollback. On Linux, remember to grant `CAP_NET_BIND_SERVICE` if a non-root daemon must bind port 443 or 80.

## Security analysis and advanced considerations

Attackers target process design in three ways. They exploit a reachable daemon to run code, then inherit its privileges; they inject code into a running process; or they create a new service or scheduled task to survive reboot. Hardening addresses the first by reducing privilege and exposure, the second through measures such as `NoNewPrivileges` and protected process settings, and the third through logging and baseline validation.

Advanced Linux hardening uses seccomp filters to restrict which system calls a process may make, Landlock or AppArmor to confine filesystem access, and cgroups to cap resources. These are powerful but require testing, because a blocked system call usually terminates the process. Mandatory access control configuration belongs to Module 3's operating-system configuration notes.

Performance implications are usually small; the main cost is operational complexity. A daemon split into several accounts and sandboxes is harder to debug and may need extra documentation for incident responders.

## Summary

Process security asks what code is running, with whose privileges, and with what isolation. Linux answers with `ps`, `/proc`, capabilities, and namespace-based isolation; Windows answers with `Get-Process`, `Get-CimInstance Win32_Process`, service accounts, and application control. The hardening goal is a small set of daemons, each with a dedicated identity, minimal capabilities, restricted filesystem reach, and visible logs.

## References

- [ps(1) manual page](https://man7.org/linux/man-pages/man1/ps.1.html) — Linux man-pages project, current. Accessed 2026-11-23.
- [proc(5) manual page](https://man7.org/linux/man-pages/man5/proc.5.html) — Linux man-pages project, current. Accessed 2026-11-23.
- [systemd.exec(5) manual page](https://www.freedesktop.org/software/systemd/man/latest/systemd.exec.html) — freedesktop.org, current. Accessed 2026-11-23.
- [namespaces(7) manual page](https://man7.org/linux/man-pages/man7/namespaces.7.html) — Linux man-pages project, current. Accessed 2026-11-23.
- [Get-Process (Microsoft.PowerShell.Management)](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-process) — Microsoft Learn, current. Accessed 2026-11-23.
- [Windows Service Accounts (Microsoft Learn)](https://learn.microsoft.com/en-us/windows/security/identity-protection/access-control/service-accounts) — Microsoft Learn, current. Accessed 2026-11-23.
