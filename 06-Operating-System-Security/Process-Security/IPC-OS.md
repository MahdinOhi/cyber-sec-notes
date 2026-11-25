---
title: Interprocess Communication in the Operating System
aliases:
  - IPC OS
  - Interprocess Communication
tags:
  - operating-system-security
  - process-security
  - linux-internals
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Interprocess Communication in the Operating System

> [!info]+ Key idea
>
> Interprocess communication lets separate processes exchange data and coordinate, but every channel is also a potential path for an attacker to cross a trust boundary. Choosing and configuring an IPC mechanism is therefore a security decision.

## Introduction

Processes are isolated by design. Isolation protects them from each other, but applications often need to cooperate. A web server passes a request to a worker; a desktop application talks to a helper; a build system coordinates compilers. Interprocess communication, abbreviated IPC, is the set of mechanisms that make this cooperation possible.

The kernel provides several IPC mechanisms, each with different speed, scope, and security properties. Some work within one machine; others work across a network. Some leave a name in the filesystem; others exist only between related processes. Attackers use IPC both for legitimate coordination and for covert control, so defenders must understand the channels.

This note explains the main IPC types, their kernel implementation, their security checks, and how to inspect them on Linux and Windows.

## Why Isolation Requires IPC

Virtual memory gives each process a private address space. One process cannot directly read another's variables. To exchange data, the processes must involve the kernel, which can copy data between address spaces or create a shared region with agreed permissions.

This involvement is a security benefit. The kernel can check whether the communicating processes are allowed to interact. It can also validate the data where appropriate. A well-designed IPC channel is a controlled gate, not an open hole. A poorly designed one becomes a path for privilege escalation or data leakage.

IPC also introduces risks that do not exist within a single process. Messages can be forged by any process with access to the channel. Shared memory can be changed concurrently, producing race conditions. Names in the filesystem can be pre-created by an attacker, producing a squatting attack. These issues are discussed below.

## Major IPC Mechanisms

### Pipes and FIFOs

A pipe is a one-way byte stream connecting two related processes. Shell pipelines use anonymous pipes: the shell creates a pipe and connects the standard output of one command to the standard input of the next. Anonymous pipes have no name and only related processes can access them through inherited file descriptors.

A named pipe, also called a FIFO (first-in first-out special file), has a path in the filesystem. Any process with the right permissions can open it. That convenience is also the weakness: an attacker who can create the FIFO path first may intercept data.

```bash
mkfifo /tmp/lab_fifo
echo "lab data" > /tmp/lab_fifo &
cat < /tmp/lab_fifo
rm /tmp/lab_fifo
```

`mkfifo` creates a named pipe. The `echo` writes to it in the background because opening a FIFO for writing blocks until a reader appears. `cat` reads and prints the data. `rm` removes the special file. Run this in a lab directory, and use a private path such as one under your own temporary directory to avoid interference. The expected output is `lab data`.

### Sockets

A socket is an endpoint for communication. Unix domain sockets (also called local sockets) communicate within one machine and use filesystem paths or abstract names. Internet sockets communicate over a network using IP addresses and ports. Unix domain sockets carry file descriptors and credentials, which makes them useful for privileged services.

```bash
ss -xl | head -20
```

`ss` reports socket statistics. `-x` selects Unix domain sockets and `-l` shows listening sockets. The expected output is a table of local socket paths. Reading needs no privilege for your own sockets; system sockets may show limited detail. See `01-Networking-Fundamentals/` for network socket concepts.

A security concern with Unix domain sockets is filesystem permission. If the socket path is writable by others, an attacker may replace it. Services should place sockets in directories with strict ownership and mode, and verify the peer credentials with `SO_PEERCRED`.

### Shared Memory

Shared memory maps the same physical pages into two or more address spaces. It is the fastest IPC form because data is not copied through the kernel on each exchange. POSIX shared memory uses names in a virtual filesystem; System V shared memory uses numeric keys.

Shared memory needs synchronisation, usually with semaphores (counters used to coordinate access). Without it, two processes may write the same location at once. From a security view, shared memory is dangerous when a privileged process trusts data in a region that a less privileged process can write. The privileged process must validate the data every time.

```bash
ls -la /dev/shm
```

`/dev/shm` is a temporary filesystem used for POSIX shared memory on Linux. The expected output is a listing of shared memory objects and their permissions. Objects are visible to users with access to the directory.

### Message Queues

A message queue stores discrete messages in the kernel until a receiver reads them. POSIX and System V variants exist. Messages have types or priorities, which lets a receiver select which to read. Queues are useful when processes need asynchronous communication.

The security issue is access control on the queue. System V queues use permission bits similar to files. A queue created with broad permissions lets any local user inject messages. Services should create queues with restrictive modes and validate message content.

### Signals

Signals are the simplest IPC form, carrying only a number. They are covered in detail in [[Signals-OS]]. Signals are useful for notifications but poor for data transfer.

### Remote Procedure Calls and D-Bus

Higher-level systems build on the basic mechanisms. D-Bus is a message bus used on Linux desktops that provides service discovery, method calls, and signals with policy checks. Windows uses RPC (remote procedure call) and COM (component object model) for similar purposes. These frameworks add an access-control layer, but misconfigured policies can expose methods to untrusted callers.

On Windows, named pipes and Windows Sockets are common IPC mechanisms. Named pipes use the `\\.\pipe\` namespace and support access control through security descriptors (data structures that specify who may access an object). A service that creates a pipe with a weak descriptor allows any local user to connect and issue commands. This is a known privilege escalation pattern.

## The IPC Diagram

```mermaid
flowchart TD
    A["Process A"] --> B["Kernel IPC object"]
    C["Process B"] --> B
    B --> D["Access check"]
    D --> E["Allowed transfer"]
    D --> F["Denied transfer"]
    E --> C
```

The diagram shows that all communication passes through a kernel object and an access check. Different IPC mechanisms implement the object differently: a pipe buffer, a socket structure, or a shared memory region. The access check is the security gate. A misconfigured gate is the root of most IPC vulnerabilities.

## Security Analysis

IPC vulnerabilities fall into several classes.

Weak permissions. A named pipe, socket, or shared memory object created with broad permissions lets untrusted processes connect. On Linux, the `umask` (a setting that removes permission bits from newly created files) affects FIFO and socket modes. On Windows, a security descriptor with an overly broad discretionary access control list allows unwanted access. See [[Process-Permissions]].

Name squatting. An attacker pre-creates a known path and waits for a privileged service to connect to it. The attacker then receives data or supplies malicious responses. The fix is to create objects in protected directories and to verify the peer after connecting.

Race conditions. A service checks a path, then opens it. An attacker swaps the path between the check and the open. This is the time-of-check to time-of-use problem. Covered in [[Race-Conditions]].

Unvalidated messages. A privileged process that acts on IPC data without checking it effectively lets the sender control its behaviour. Message validation and strict parsing are essential. This is the same principle as input validation in application security.

Cross-boundary data flow. Containers and sandboxes may share IPC namespaces. If a container shares the host IPC namespace, it can access host shared memory and System V queues. Container hardening recommends keeping IPC namespaces separate. See [[Linux-Namespaces-Process]].

> [!warning]+
>
> Do not create world-writable FIFOs, sockets, or shared memory objects on a shared system. Use private directories with mode 0700 and verify peer identity. In a lab, practise with your own user account only.

## Practical Inspection on Linux

List open sockets and pipes for a process:

```bash
ls -l /proc/self/fd
```

The `fd` directory lists open file descriptors with symbolic links to their targets. Pipes appear as `pipe:[number]`, sockets as `socket:[number]`, and files as paths. The expected output is a list of descriptors. Reading your own process needs no privilege; other users' processes may be restricted.

List System V IPC objects:

```bash
ipcs -a
```

`ipcs` reports IPC status. `-a` shows all object types: shared memory, semaphores, and message queues. The expected output is three tables with identifiers, owners, and permissions. If the command is missing, install the util-linux package.

List POSIX shared memory:

```bash
ls -la /dev/shm
```

This was shown above. An empty directory is normal on a quiet system.

Trace IPC system calls for a command:

```bash
strace -f -e trace=pipe,pipe2,socket,connect,shmget,mmap /bin/ls
```

`strace` traces system calls. The listed calls cover pipes, sockets, shared memory creation, and memory mapping. The expected output is system call lines on standard error. A simple `ls` may show none of these calls, which is itself informative. See [[strace]].

## Practical Inspection on Windows

List named pipes with PowerShell:

```powershell
[System.IO.Directory]::GetFiles("\\.\pipe\") | Select-Object -First 20
```

This calls the .NET method to list names in the named pipe namespace and keeps twenty entries. The expected output is a list of pipe paths. Some pipes are system-owned and cannot be connected to without the right permission.

Inspect a service pipe descriptor with Sysinternals tools in a lab, or use `Get-Acl` where a filesystem-backed object supports it. For true pipe security descriptors, a small C# or PowerShell interop program is needed; that is beyond the scope of this note. The concept to remember is that the descriptor decides who may connect.

Sysmon does not log every IPC operation by default, but it records process creation and can record named pipe creation with event identifier 17 and named pipe connection with event identifier 18 when configured. Those events are valuable for detecting misuse.

## Advanced Perspective

The kernel implements IPC objects in memory with reference counting. A pipe is a circular buffer with a fixed capacity; writers block when it is full. A socket has protocol-specific state machines. Shared memory uses page table entries pointing to the same physical pages, with copy-on-write disabled for the shared region. These implementation details explain performance and failure modes.

Security research has shown that IPC is a common escalation path. A vulnerable service that accepts commands over a named pipe and runs them with elevated privilege is effectively a back door for any local user who can connect. Real advisories in this area repeatedly cite weak pipe descriptors and missing peer checks. Defensive coding rules are simple: create objects with explicit restrictive security, verify the peer, validate every message, and avoid trusting data from a shared region.

Modern sandbox designs reduce IPC exposure. Chrome, for example, runs web content in low-privilege processes and communicates with a browser process through a narrow Mojo interface with typed messages. The design assumes the renderer is compromised and limits what it can ask the browser to do. This is a useful model: treat every IPC caller as hostile and expose only the minimum set of operations.

> [!important]+
>
> IPC is a trust boundary. Data crossing it must be treated as untrusted even when it comes from a process you own, because that process may already be compromised.

## Comparison of IPC Mechanisms

Choosing an IPC mechanism means trading speed, scope, and security. The table gives a compact comparison.

| Mechanism | Scope | Speed | Kernel checks | Main risk |
|---|---|---|---|---|
| Anonymous pipe | Related processes | High | Inherited descriptor | Descriptor leak to child |
| Named pipe | Any local process | High | Filesystem or security descriptor | Weak permissions, squatting |
| Unix domain socket | Local machine | High | Socket permissions, peer credentials | Path replacement |
| Internet socket | Local or remote | Medium | Firewall, application policy | Network exposure |
| Shared memory | Processes with access | Highest | Mapping permissions | Concurrent writes, stale data |
| Message queue | Processes with access | Medium | Queue permissions | Message injection |
| Signal | One process or group | Low overhead | Sender identity | Unauthorised termination |

The table shows why there is no single best choice. Shared memory is fastest but hardest to secure, because data in a writable region can change at any moment. Signals are cheap but carry no data. Named pipes are flexible but depend on correct permissions. A secure design picks the simplest mechanism that meets the need and then restricts access tightly.

## Common Mistakes and Misconceptions

One mistake is believing that IPC bypasses access control. It does not. Every channel passes through the kernel, and the kernel applies whatever policy the object carries. A world-writable FIFO is insecure because of its permissions, not because the kernel failed to check.

A second mistake is treating shared memory as private because it is mapped into your process. Another process may map the same pages. Data placed there is visible to every mapper. Sensitive values belong in private memory, not shared memory.

A third mistake is assuming that a successful connection proves the peer is trusted. On local sockets, the kernel can report peer credentials, but the application must ask for them and validate them. On named pipes, the server should check the client identity before accepting commands.

A fourth mistake is ignoring cleanup. Shared memory and semaphore objects persist until explicitly removed or until the system restarts. A lab exercise that forgets cleanup leaves objects behind that may confuse later exercises.

## Additional Lab Exercise

In an isolated Linux virtual machine, create a FIFO with mode 0600 in a private directory and confirm that another user account cannot write to it. Then recreate it with mode 0666 and confirm the opposite. Remove the object afterwards. On a Windows lab virtual machine, create a named pipe with a restrictive security descriptor and test connection from a standard user account, then repeat with a permissive descriptor. Record what changed. Do not perform these tests on a shared host.

## Summary

IPC lets isolated processes cooperate through kernel-managed channels. Pipes, sockets, shared memory, message queues, signals, and higher-level frameworks each have different performance and security properties. The kernel applies an access check at the channel, so configuration decides safety. Common flaws are weak permissions, name squatting, races, and unvalidated messages. Linux inspection uses `/proc`, `ipcs`, and `strace`; Windows uses named pipes and Sysmon pipe events. Keep IPC namespaces separate in containers and expose only minimal operations to callers.

## References

- [pipe(7) — Linux manual page](https://man7.org/linux/man-pages/man7/pipe.7.html) — Linux man-pages project. Accessed 2026-11-25.
- [unix(7) — Linux manual page](https://man7.org/linux/man-pages/man7/unix.7.html) — Linux man-pages project. Accessed 2026-11-25.
- [shm_overview(7) — Linux manual page](https://man7.org/linux/man-pages/man7/shm_overview.7.html) — Linux man-pages project. Accessed 2026-11-25.
- [ipcs(1) — Linux manual page](https://man7.org/linux/man-pages/man1/ipcs.1.html) — Linux man-pages project. Accessed 2026-11-25.
- [Named Pipes (Windows) — Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/ipc/named-pipes) — Microsoft. Accessed 2026-11-25.
- [Sysmon — Microsoft Learn](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) — Microsoft. Accessed 2026-11-25.
- [Linux kernel documentation: namespaces](https://www.kernel.org/doc/html/latest/admin-guide/namespaces/index.html) — Linux Kernel Organization. Accessed 2026-11-25.
- [MITRE ATT&CK: T1055 Process Injection](https://attack.mitre.org/techniques/T1055/) — MITRE. Accessed 2026-11-25.
