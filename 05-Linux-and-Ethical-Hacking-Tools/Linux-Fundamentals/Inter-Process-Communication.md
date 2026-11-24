---
title: Inter-Process Communication
aliases:
  - IPC
  - Linux IPC mechanisms
tags:
  - linux
  - processes
  - internals
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Inter-Process Communication

> [!info]+ Key idea
>
> Inter-process communication lets separate processes exchange data and coordinate work. Linux provides pipes, signals, sockets, message queues, shared memory, semaphores, and file-based mechanisms, with pipes and sockets used most often in practice.

## Why processes need to communicate

A program that does everything alone is rare. A shell connects the output of one command to the input of another. A web server hands a request to a worker process. A browser separates tabs into processes that must share state. These are all examples of inter-process communication, abbreviated IPC.

IPC serves two purposes. It transfers data, and it coordinates timing so that one process does not act before another is ready. The mechanisms differ in speed, in whether they work across machines, and in how much setup they require. Choosing the right one is a design decision with security consequences.

## The main mechanisms

- Pipes carry a stream of bytes between processes with a common ancestor. Anonymous pipes exist only while the processes live; named pipes, also called FIFOs, have a path in the filesystem.
- Sockets carry data between processes, either on the same machine or across a network. Unix domain sockets are efficient for local communication and support passing file descriptors.
- Signals are short asynchronous notifications, described in [[Signals-Linux]]. They convey an event rather than data.
- Shared memory lets processes map the same physical pages into their address spaces, providing fast access but requiring explicit synchronisation.
- Semaphores provide counters used to coordinate access to shared resources.
- Message queues carry discrete messages with types, and are part of the older System V and POSIX IPC families.
- Files and memory-mapped files can be used for communication because they are shared through the filesystem or VFS.

## Pipes and the pipeline

A pipe is created with the `pipe` system call (22 on x86-64) or `pipe2` (293), which returns two file descriptors: one for reading and one for writing. Data written to the write end is read from the read end in order. A shell connects commands by creating a pipe and using `dup2` (33) to connect each child's standard input or output to the appropriate end.

```bash
# A pipeline connects three processes with two anonymous pipes
ps aux | grep -i ssh | wc -l

# A named pipe persists as a filesystem entry
mkfifo /tmp/lab_fifo
ls -l /tmp/lab_fifo

# Write to the fifo from one terminal and read from another
printf 'lab message\n' > /tmp/lab_fifo
cat /tmp/lab_fifo
rm -f /tmp/lab_fifo
```

The pipeline example is the familiar use of pipes; each vertical bar causes the shell to create a pipe. The `mkfifo` command creates a named pipe with a path, allowing unrelated processes to communicate. A write to a FIFO blocks until a reader opens it, so the two commands above must run in separate terminals or background jobs. The `rm` command cleans up the test file.

> [!note]+ SIGPIPE
>
> If a process writes to a pipe whose reader has closed, the kernel sends SIGPIPE, whose default action terminates the writer. This is why a command such as `head` can stop a producer early without leaving the producer running.

## Unix domain sockets

A Unix domain socket uses a filesystem path as an address but carries data through kernel buffers, not through the filesystem. It is faster than a network socket for local communication and supports passing open file descriptors between processes, a feature used by container runtimes and desktop services. The system calls are the familiar socket family: `socket` (41), `bind` (49), `listen` (50), `accept` (43), and `connect` (42) on x86-64, with `AF_UNIX` as the address family.

```bash
# Show listening Unix domain sockets and their paths
ss -xl | head -n 15

# Show a well-known example used by systemd
ls -l /run/systemd/private 2>/dev/null || true
```

The `ss -xl` command lists Unix domain sockets in listening state. Many system services expose control interfaces this way. Because a socket path is a filesystem object, permissions on it control which users can connect, which is a security feature.

## Shared memory and synchronisation

Shared memory is the fastest IPC form because data is not copied through the kernel. The POSIX shared-memory calls include `shm_open` and `mmap`; the older System V family uses `shmget`, `shmat`, and `shmctl`. On x86-64, `shmget` is 29. Once mapped, processes read and write the memory directly, so they must coordinate with mutexes or semaphores.

The `futex` system call, 202 on x86-64 and 98 on ARM64, is the basis of mutexes and condition variables in modern user-space threading. It provides a fast path in user memory and only enters the kernel when contention requires waiting or waking.

## Observing IPC

```bash
# List open pipes and sockets for a process
ls -l /proc/$$/fd | head -n 20

# Show System V IPC objects
ipcs -m 2>/dev/null | head -n 10
ipcs -s 2>/dev/null | head -n 10

# Count socket types currently in use
ss -s

# Show memory maps that may be shared
grep -E 'shared|/dev/shm' /proc/$$/maps 2>/dev/null | head
```

Listing `/proc/PID/fd` shows a process's descriptors, including pipes and sockets. `ipcs` reports System V shared memory segments and semaphores. `ss -s` summarises socket usage. Grep on `/proc/PID/maps` finds shared mappings. These are read-only observations useful for building a baseline.

> [!warning]+ Illustrative output
>
> Socket counts and identifiers vary with the machine and with time. Capture real values in the lab rather than reproducing invented ones.

## Security analysis

IPC channels are attack surfaces and evidence sources. A local attacker may abuse a world-writable socket path to impersonate a service, or use shared memory to inject data into a privileged process. Sockets without proper permission checks allow unauthorized local control. Named pipes with weak permissions can be used to feed malicious input.

Detection involves inventorying listening sockets and unusual IPC objects, checking their permissions, and watching for processes connecting to sockets they should not use. Remediation includes setting restrictive permissions, validating peer credentials with `getsockopt` options such as `SO_PEERCRED`, avoiding predictable socket paths in writable directories, and confining processes with mandatory access control. In an authorized lab, examine the sockets on a clean VM and verify their permissions as a baseline exercise.

## Advanced topics

Unix domain sockets can pass file descriptors with `SCM_RIGHTS`, which is how a privileged service can hand a connection to an unprivileged worker without granting broad access. D-Bus builds a message bus on top of Unix sockets and is central to desktop interprocess communication. Shared memory is used by graphics stacks and databases for high-throughput data. The `memfd_create` call, number 319 on x86-64, creates an in-memory file that can be shared by descriptor without a filesystem path. These techniques appear in modern services and in some malware.

## Common misconceptions

A common misconception is that named pipes store data on disk; they are kernel buffers with a path, not regular files. Another is that shared memory removes the need for synchronisation; it increases it. A third is that Unix domain sockets use TCP or UDP; they use the local socket address family and do not appear in network packet captures.

## Related notes

See [[Processes]], [[Threads]], [[Signals-Linux]], [[File-Descriptors]], [[Shared-Libraries]], and [[System-Calls]]. Network socket foundations are in `01-Networking-Fundamentals/`.

## Choosing an IPC mechanism

Each IPC mechanism has a sweet spot, and choosing well affects both performance and security.

- Use a pipe for a simple one-way stream between related processes, especially in a shell pipeline.
- Use a socket when communication crosses a privilege or machine boundary, or when peers need addresses and credentials.
- Use shared memory for large, frequently changing data where copying would dominate, and pair it with a semaphore or atomic operations.
- Use a signal when you only need to notify an event, not transfer data.
- Use a message queue when messages need boundaries and types, which older queue APIs provide.
- Use files or memory-mapped files when data must persist or be shared through the filesystem.

The decision usually trades simplicity against speed. Pipes and sockets copy data through the kernel, which costs time but gives the kernel a chance to enforce permissions. Shared memory avoids the copy but removes that check, so the application must coordinate and validate.

```bash
# Inspect the IPC facilities in use on a running system
ipcs -q 2>/dev/null | head -n 8
ipcs -m 2>/dev/null | head -n 8
ipcs -s 2>/dev/null | head -n 8
ss -xl 2>/dev/null | head -n 10
```

The `ipcs` commands list System V message queues, shared memory segments, and semaphores. `ss -xl` lists Unix domain sockets. A clean system usually has few of the older IPC objects; many may be worth investigating.

## Unix domain sockets and credentials

Unix domain sockets have two features that matter for security. First, access is controlled by filesystem permissions on the socket path, so the kernel applies ordinary checks. Second, the `SO_PEERCRED` option lets the server retrieve the process identifier, user identifier, and group identifier of the peer. A service can therefore make decisions about who is connecting rather than trusting data the client claims.

```bash
# Show a listening Unix socket and its file permissions
ss -xl | head -n 10
ls -l /run/systemd/private /run/dbus/system_bus_socket 2>/dev/null
```

The socket paths of system services show restrictive ownership and modes. A socket in a world-writable directory with permissive modes is a security problem because any local user could connect and impersonate a client.

## Passing file descriptors

The `SCM_RIGHTS` control message lets a process send an open file descriptor to another process over a Unix domain socket. The receiver gets a new descriptor referring to the same open file description. This is how a privileged service can hand a single accepted connection to an unprivileged worker without giving it access to the listening socket or broader privileges. It is a least-privilege pattern worth understanding.

```python
import socket, os

# Educational sketch: send a file descriptor over an AF_UNIX socket.
# A real program would also handle errors, alignment and credentials.
parent, child = socket.socketpair()
fd = os.open('/etc/hostname', os.O_RDONLY)
parent.sendmsg([b'fd'], [(socket.SOL_SOCKET, socket.SCM_RIGHTS,
                          __import__('array').array('i', [fd]))])
data, anc, flags, addr = child.recvmsg(64, 64)
received = __import__('array').array('i')
received.frombytes(anc[0][2][:4])
print('message:', data.decode().strip())
print('received fd content:', os.read(received[0], 32).decode().strip())
os.close(fd)
os.close(received[0])
parent.close()
child.close()
```

This Python sketch is educational and omits robust error handling. It shows that a descriptor, not the file contents, is transferred. The same mechanism is used in production service architectures.

## Security analysis continued

IPC channels are local attack surfaces. A predictable socket path in a writable directory allows a local attacker to replace the socket and intercept connections. An unprivileged server that accepts commands without checking peer credentials can be abused. World-readable shared memory may expose sensitive data to other users.

Defensive measures include creating sockets in trusted directories with restrictive modes, checking peer credentials, using abstract namespace sockets carefully, validating all data read from shared memory, and confining services with mandatory access control. In a lab, inventory Unix sockets with `ss -xl` and check their permissions as a baseline. After an exercise, compare and investigate new entries.

## Summary and study path

Linux provides pipes, sockets, signals, shared memory, semaphores, and message queues for communication between processes. Pipes and sockets are most common; shared memory is fastest but needs synchronisation; signals convey events, not data. Continue with [[Processes]], [[Signals-Linux]], [[File-Descriptors]], and [[System-Calls]].

## Shared memory APIs in outline

The POSIX shared-memory API creates a named object with `shm_open`, sizes it with `ftruncate`, and maps it with `mmap`. The older System V API uses `shmget`, `shmat`, and `shmctl`. Both produce memory that multiple processes can map, and both still require synchronisation. The difference is largely in naming and permissions: POSIX objects appear as files under `/dev/shm`, while System V objects are managed by kernel identifiers visible through `ipcs`.

```bash
# Show the tmpfs used for POSIX shared memory
findmnt /dev/shm

# List any System V shared memory segments
ipcs -m 2>/dev/null | head -n 10

# Show mappings that refer to shared memory in a process
grep -E 'dev/shm|shm' /proc/self/maps 2>/dev/null | head -n 10
```

The mount listing shows that `/dev/shm` is a memory-backed filesystem, so files there do not survive reboot. `ipcs -m` lists older segments. Grep on the memory map finds shared-memory regions in the current process. These are read-only checks.

## Semaphores and locked files

A semaphore is a counter with atomic wait and post operations, used to coordinate access to a resource. In the System V API it is created with `semget`; in POSIX it is a named object. A simpler pattern for many programs is file locking with `flock` or `fcntl`, which coordinates access through advisory locks on a file. Advisory means processes must cooperate; a process that ignores the lock can still access the file.

```bash
# Demonstrate an advisory lock using flock
(
  flock -x 9
  echo "holding lock for 3 seconds"
  sleep 3
) 9>/tmp/lab_lock_file
echo "lock released"
rm -f /tmp/lab_lock_file
```

The subshell opens a lock file on descriptor 9 and holds an exclusive lock while sleeping. Another process using `flock` on the same file would wait. This pattern is common in cron jobs that must not overlap.

## Performance considerations

Pipes and sockets copy data between user and kernel buffers, which costs time but gives the kernel control. Shared memory avoids the copy but leaves synchronisation to the program, which can be harder to get right. For small messages, the simplicity of a pipe usually wins. For large images or matrices, shared memory can be much faster. Event-driven servers often combine a socket for control messages with shared memory for bulk data.

## Summary continued

The choice of IPC mechanism determines where data is copied, where permissions are checked, and how much synchronisation the program must implement. Pipes and sockets provide kernel-mediated safety; shared memory provides speed with more responsibility. Continue with [[Processes]], [[Signals-Linux]], [[File-Descriptors]], and [[Memory-Management]].

## Verification checklist

Inventory the IPC mechanisms in use on a lab machine before and after an exercise. Check pipes and sockets through descriptors, older IPC objects with `ipcs`, and Unix socket paths with `ss`. Permissions on socket paths are a frequent security issue.

```bash
ls -l /proc/self/fd | head -n 12
ipcs -q 2>/dev/null | head -n 6
ipcs -m 2>/dev/null | head -n 6
ss -xl | head -n 10
```

A common mistake is assuming that named pipes store data on disk; they are kernel buffers with a path. Another is using shared memory without synchronisation, which produces races. A third is placing a socket path in a world-writable directory, which allows local impersonation.

## Study path

IPC connects the process, descriptor, and memory parts of this module. See [[Processes]], [[Signals-Linux]], [[File-Descriptors]], and [[Memory-Management]].

## References

- [pipe(2) — Linux manual page](https://man7.org/linux/man-pages/man2/pipe.2.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [unix(7) — Linux manual page](https://man7.org/linux/man-pages/man7/unix.7.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [shm_overview(7) — Linux manual page](https://man7.org/linux/man-pages/man7/shm_overview.7.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [futex(2) — Linux manual page](https://man7.org/linux/man-pages/man2/futex.2.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [ipcs(1) — Linux manual page](https://man7.org/linux/man-pages/man1/ipcs.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [ss(8) — Linux manual page](https://man7.org/linux/man-pages/man8/ss.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [The Linux Programming Interface](https://man7.org/tlpi/) — Michael Kerrisk, current. Accessed 2026-11-25.
