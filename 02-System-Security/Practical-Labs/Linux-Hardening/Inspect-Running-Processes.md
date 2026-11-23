---
title: Inspect Running Processes
aliases:
  - Linux Process Audit
  - Process Tree Inspection
  - Suspicious Process Discovery
tags:
  - system-security
  - linux-hardening
  - processes
  - lab
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Inspect Running Processes

> [!info]+ Key idea
>
> Every action on a Linux host is carried out by a process, so learning to read the process list is a core detection skill. This lab teaches you to inspect processes, map them to users and network sockets, understand the process tree, and recognise unusual entries.

## Lab Title

Inspect Running Processes and Map Them to Users and Sockets on an Isolated Ubuntu Virtual Machine.

## Objective

By the end of this lab you will be able to list processes with `ps`, interpret the most important columns, explore the process hierarchy with `pstree`, use `top` for a live view, inspect a process through the `/proc` filesystem, identify which process owns a listening socket, and create and then detect a harmless practice process. You will build a habit of correlating process, user, and network evidence.

## Difficulty Level

Beginner. The commands are read-only, and the practice process you create is harmless and easy to stop.

## Required Knowledge

A process is an instance of a program in execution, with its own memory, permissions, and identifier called a process ID (PID). Processes are started by other processes, forming a tree rooted at the init process (PID 1, usually systemd on Ubuntu). Each process runs as a particular user, which determines what it can access. A thread is a smaller unit of execution within a process, and a daemon is a background process providing a service. Read [[Process-and-Daemon-Security]] for the security model, and [[Host-Logging]] for how process activity becomes evidence.

## Required Tools

- VirtualBox or VMware Workstation Player.
- An Ubuntu 24.04 LTS VM on a host-only network with a snapshot named `pre-process-audit`.
- A terminal with `ps`, `top`, `pstree`, `lsof`, `ss`, and `sudo`. Install `psmisc` for `pstree` and `lsof` if needed with `sudo apt install psmisc lsof`.
- The dummy account `labuser` with password `Lab-Only-Password-123`.

## Lab Environment

Use one isolated Ubuntu VM on `192.168.56.0/24`. All processes you start are dummy practice tools. Take the snapshot before beginning so you can undo anything and return to a clean baseline. Never use these techniques to inspect a machine you do not own.

## Network and System Architecture

The diagram shows the process hierarchy and its link to a network socket. systemd is the root of the tree, and a service such as `sshd` appears beneath it with a listening socket.

```mermaid
flowchart TD
    P1["systemd (PID 1)"]
    SSH["sshd (root, listens :22)"]
    LOG["journald (logging)"]
    SHELL["bash (labuser)"]
    PRAC["sleep 600 (practice process)"]
    SOCK["TCP socket :22"]
    P1 --> SSH
    P1 --> LOG
    SSH --> SHELL
    SHELL --> PRAC
    SSH --- SOCK
```

Understanding this tree helps you tell a legitimate child process from an orphan or an unexpected parent, which is a common way to spot suspicious activity.

## Safety Requirements

Stay inside the isolated VM. Do not kill processes you do not understand, and never terminate PID 1 or core services. The only process you will stop is the practice `sleep` command you started yourself. Use `sudo` only where a command needs elevated visibility. Because killing the wrong process can disrupt the VM, verify a PID twice before acting, and use the snapshot as the rollback path.

## Initial System State

Start from the snapshot-ready VM, sign in as `labuser`, and note the current time so you can correlate later output:

```bash
date
whoami
echo $$
```

`date` gives a time reference, `whoami` confirms your identity, and `$$` prints the PID of your current shell. Verification: remember the shell PID, because your practice process will be a child of it.

## Step-by-Step Procedure

1. List all processes with `ps aux` and identify the columns.
2. Use a full-format listing with `ps -ef` and compare the two views.
3. Display the process tree with `pstree` and locate your own shell.
4. Open `top` for a live view, observe the busiest processes, and exit with `q`.
5. Inspect your shell through the `/proc` filesystem.
6. Map a listening port to its owning process with `lsof` and `ss`.
7. Start a harmless practice process in the background and find it with `ps`.
8. Examine its command line and environment with `/proc`.
9. Stop only that practice process and verify it is gone.

## Commands and Scripts

```bash
# Purpose: list all processes with user, CPU, and memory details.
ps aux
# Example output on Ubuntu 24.04 (illustrative):
# USER   PID %CPU %MEM  VSZ   RSS TTY  STAT START  TIME COMMAND
# root     1  0.1  0.5 168932 11000 ?  Ss   Nov23  0:02 /sbin/init
# labuser  1540 0.0  0.3 120000  6000 pts/0 Ss 10:00  0:00 bash
```

`ps` reports a snapshot of current processes. The flags `-a` show processes for all users, `-u` display user-oriented columns, and `-x` include processes without a controlling terminal. Key columns are USER (owner), PID, %CPU, %MEM, STAT (state, for example `Ss` means sleeping session leader), START, and COMMAND. The example is illustrative; real PIDs and values differ.

```bash
# Purpose: show a full-format list including parent PID.
ps -ef
```

`-e` selects every process and `-f` requests full format. The PPID column shows the parent process ID, which is how you reconstruct the hierarchy. Compare with `ps aux` to see that the same process appears in both views with slightly different columns.

```bash
# Purpose: display the process tree and highlight your shell.
pstree -p -s $$
```

`-p` includes PIDs and `-s` shows the parents of the given PID. Passing `$$` (your shell's PID) shows the chain of processes that led to your current shell. A typical chain is `systemd → sshd → bash`. This makes the abstract hierarchy concrete.

```bash
# Purpose: view processes live, then exit.
top
```

`top` refreshes periodically and shows CPU and memory usage, load average, and process states. Press `q` to quit. Use it to spot a process consuming unexpected resources; sustained high CPU by an unknown process can be a sign of abuse or malware. `top` is read-only, so it is safe.

```bash
# Purpose: inspect a process through the proc filesystem.
PID=$$
cat /proc/$PID/status
sudo tr '\0' ' ' < /proc/$PID/cmdline; echo
```

`/proc` is a virtual filesystem that the kernel populates with process information. `/proc/<PID>/status` shows state, owner, and memory details. `/proc/<PID>/cmdline` holds the exact command line with arguments separated by null bytes, which `tr` converts to spaces for readability. This is how you see the real arguments a process was started with, not a truncated `ps` line.

```bash
# Purpose: map a listening socket to its owning process.
sudo ss -tulpen | grep ':22'
sudo lsof -i :22
```

`ss -tulpen` lists listening sockets with process details, and `grep ':22'` filters for SSH. `lsof -i :22` does the same through a different tool. Both should point to `sshd`. This correlation between port and process is essential when you find an unfamiliar listener during a service audit.

```bash
# Purpose: create a harmless practice process, then find and stop it.
sleep 600 &
PRAC_PID=$!
echo "Practice PID: $PRAC_PID"
ps -p $PRAC_PID -o pid,ppid,user,cmd
kill $PRAC_PID
ps -p $PRAC_PID -o pid,cmd
```

`sleep 600 &` starts a ten-minute sleep in the background; `$!` captures its PID. `ps -p` filters for that PID and `-o` selects columns, confirming the process belongs to `labuser` and is a child of your shell. `kill` sends a termination signal to that exact PID. The final `ps` should return no row, verifying it stopped. Only kill the PID you captured.

## Expected Output

`ps aux` shows systemd as PID 1 and several root-owned daemon processes. `pstree` shows your shell beneath `sshd` or a login process. `ss` and `lsof` attribute port 22 to `sshd`. The practice `sleep` process appears with your shell as its parent and disappears after `kill`. Exact PIDs, timestamps, and CPU values vary, so record your own observations; the sample lines are illustrative examples, not captured output.

## Technical Explanation

The kernel maintains a process descriptor for every running task and exposes it through `/proc` and system calls that tools like `ps` use. `ps aux` and `ps -ef` are two formatting conventions over the same data: BSD-style and System V-style. Understanding that they show the same processes prevents confusion when output columns differ.

The parent-child relationship matters for security because a legitimate daemon is usually a child of the service manager, while a process whose parent is a user shell may be an interactive tool. Attackers often try to hide by giving their process a benign name or by detaching it from a terminal, so checking the real command line in `/proc/<PID>/cmdline` is more reliable than trusting the displayed name. The STAT column also helps: a process in state `Z` (zombie) has exited but not been reaped, which is usually harmless but can indicate a buggy parent if many appear.

Correlating processes with sockets closes an important gap. A listening port tells you something is accepting connections, and the owning process tells you what will handle them and under which user. If an unknown process owns a port, you can inspect its executable path with `ls -l /proc/<PID>/exe` and its open files with `lsof -p <PID>`. This is the practical foundation of host-level detection described in [[Process-and-Daemon-Security]] and [[Endpoint-Telemetry]]. Remember that a process list is only a snapshot; a short-lived malicious process can appear and vanish between polls, which is why continuous logging in [[Host-Logging]] is needed.

## Verification Procedure

Confirm your final state and that no practice process remains:

```bash
ps -p $PRAC_PID -o pid,cmd
ps aux | grep '[s]leep 600'
ss -tulpen | grep ':22'
```

The first command should return only a header or no row, and the second should show no leftover `sleep 600` process (the `[s]leep` trick avoids matching the grep command itself). The third should still show `sshd` on port 22, confirming you did not disturb essential services. If the practice process persists, repeat the `kill` with its current PID.

## Common Errors

- Killing a process by name with `pkill`, which can match more than intended; prefer an exact PID.
- Misreading `ps aux` CPU percentages as cumulative totals; they are averages over the process lifetime.
- Forgetting that `ps` is a snapshot, so a fast-moving process may not appear.
- Using `cat /proc/<PID>/cmdline` directly and seeing arguments run together, because the separator is a null byte.

## Troubleshooting

If a process will not die with a normal `kill`, try `kill -9 <PID>` only as a last resort after confirming the PID, because it gives the process no chance to clean up. If `lsof` shows no owner for a socket, run it with `sudo` to see processes owned by other users. If `pstree` is missing, install `psmisc`. If an unfamiliar process appears, gather evidence first with `ps -p`, `/proc/<PID>/exe`, and `lsof -p` before deciding it is malicious.

## Security Observations

Process inspection turns abstract threats into concrete evidence. A baseline of normal processes makes deviations visible, which is why you should capture a clean list before introducing changes. Useful signals include a daemon running as the wrong user, a process with a disguised command line, an unexpected parent, or a process holding a socket it should not. These are indicators, not proof: legitimate software can look odd, so always corroborate with logs and file evidence. This lab connects to [[Persistence-Detection]] for longer-lived threats and to [[Threat-Modeling-Fundamentals]] for deciding which processes matter most on a given host.

## Cleanup Procedure

Ensure the practice process is stopped and return the VM to its starting state:

```bash
kill $PRAC_PID 2>/dev/null || true
ps aux | grep '[s]leep 600' || true
```

Verify no practice process remains, then shut down the VM and restore the `pre-process-audit` snapshot from the hypervisor menu. This removes any state from the lab and leaves the VM clean for the next exercise. Do not leave background processes running.

## Questions

1. What is the difference between `ps aux` and `ps -ef`?
2. Why is `/proc/<PID>/cmdline` more trustworthy than the COMMAND column of `ps`?
3. What does the PPID column help you determine?
4. How do you find which process owns a listening TCP port?
5. Why is a single process snapshot insufficient for detecting short-lived malware?

## References

- [Ubuntu Server Documentation](https://documentation.ubuntu.com/server/) — Canonical. Accessed 2026-11-23.
- [ps(1) — Linux manual page](https://man7.org/linux/man-pages/man1/ps.1.html) — Linux man-pages project. Accessed 2026-11-23.
- [proc(5) — Linux manual page](https://man7.org/linux/man-pages/man5/proc.5.html) — Linux man-pages project. Accessed 2026-11-23.
- [lsof(8) — Linux manual page](https://man7.org/linux/man-pages/man8/lsof.8.html) — Linux man-pages project. Accessed 2026-11-23.
- [top(1) — Linux manual page](https://man7.org/linux/man-pages/man1/top.1.html) — Linux man-pages project. Accessed 2026-11-23.
- [NIST SP 800-53 Rev. 5: Security and Privacy Controls](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST, 2020, updated 2022. Accessed 2026-11-23.
