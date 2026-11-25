---
title: Linux Capabilities Lab
aliases:
  - Linux Capabilities Lab
  - Fine Grained Privilege Lab
tags:
  - operating-system-security
  - access-control
  - linux
  - lab
type: lab
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Linux Capabilities Lab

> [!info]+ Key idea
>
> Linux splits the all-powerful root account into small units called capabilities. This lab shows how to inspect, grant, and remove capabilities, and why they are a safer alternative to set-user-ID for many networking and system tasks.

## Title and Objective

This lab is called Linux Capabilities Lab. The objective is to understand Linux capabilities and how they provide finer privilege control than a single root identity. You will read the capability sets of a process, run a program with a chosen capability using `setcap`, observe the effect of dropping a capability, and audit the system for files that hold capabilities. All work happens in a disposable virtual machine.

The theory behind this lab is in [[Linux-Capabilities]], [[Linux-Capabilities-OS]], and [[Privilege-Dropping]]. It relates to [[SUID-SGID-Analysis-Lab]].

## Difficulty

Intermediate. You need basic shell skills and familiarity with UIDs from [[Linux-Users-and-Groups-Lab]].

## Learning Outcomes

After you finish this lab you can:

1. Explain how capabilities divide root privileges into named units.
2. Read the capability sets of a process with `capsh` and `/proc`.
3. Grant a single capability to a binary with `setcap` and verify it with `getcap`.
4. Explain the difference between permitted, effective, and inheritable capability sets.
5. Audit a system for files with capabilities and judge which are risky.

## Prerequisites

- An Ubuntu 24.04 LTS virtual machine named `cap-vm` with a snapshot named `cap-clean`.
- The `libcap2-bin` package installed: `sudo apt install libcap2-bin`.
- The concept notes [[Linux-Capabilities]] and [[Linux-Capabilities-OS]].
- Completion of [[Linux-Permissions-Lab]].

## Required Tools

- One Ubuntu 24.04 LTS virtual machine, `cap-vm`.
- The `libcap2-bin` package providing `setcap`, `getcap`, and `capsh`.
- The `ping` and `capsh` utilities, and the C compiler for an optional helper.
- Shell tools: `grep`, `cat`, `id`, `find`, and `stat`.
- A hypervisor with snapshot support.

## Lab Environment

You work in `~/cap-lab` inside the VM. The exercise uses a copy of the `ping` utility and examines the capability that lets it open a raw socket. The VM is isolated and needs no network access to a real target; all tests are local. Take the `cap-clean` snapshot before you start.

The diagram shows the three capability sets attached to a thread and how the kernel uses them during an operation.

```mermaid
flowchart TD
    A["Process attempts a privileged operation"] --> B["Kernel checks the effective set"]
    B --> C["Capability present"]
    B --> D["Capability missing"]
    C --> E["Operation allowed"]
    D --> F["Operation denied with EPERM"]
    B --> G["Permitted set limits what can be made effective"]
    B --> H["Inheritable set passes rights to child processes"]
```

The kernel checks only the effective set at the moment of the call. The permitted and inheritable sets control what the process may raise and pass on.

## Initial Configuration

Install the tools, set up the workspace, and copy a test binary.

```bash
# Purpose: install capability tools and prepare a local workspace.
sudo apt update
sudo apt install -y libcap2-bin
mkdir -p ~/cap-lab
cd ~/cap-lab
cp "$(command -v ping)" ~/cap-lab/ping-copy

# Purpose: inspect the current process capability set and the copy of ping.
capsh --print
getcap ~/cap-lab/ping-copy
```

`command -v ping` prints the path to the `ping` executable, and `cp` copies it into the workspace. `capsh --print` prints the capability sets of the current shell. `getcap` reads file capabilities from the file's extended attributes. These commands need user privileges; only `apt` needs `sudo`.

If `capsh` is not found, install `libcap2-bin`. If `ping` is not installed, install `iputils-ping`. If `getcap` prints nothing, the file has no capabilities, which is expected for a plain copy in some distributions.

## Safety Requirements

> [!warning]+ Privileged capability experiment
>
> Work only inside `cap-vm` and only on files in `~/cap-lab`. Never use `setcap` on system binaries or on any file on the host. Take the `cap-clean` snapshot before the first `setcap` command. Remove all capabilities during cleanup.

- Do not grant `cap_sys_admin` or `cap_sys_module` in this lab; they are too broad.
- Do not copy capability-enabled binaries outside the VM.
- Use only the local `ping-copy` file for grants.
- If a capability change causes unexpected behaviour, restore the snapshot rather than experimenting on the host.
- Verify every grant with `getcap` immediately.

## Step-by-Step Procedure

1. Install tools and copy `ping` into the workspace as shown above.
2. Run `capsh --print` and record the current, permitted, and effective sets.
3. Inspect the original `ping` with `getcap` and note any capability such as `cap_net_raw`.
4. Run the copied `ping` from the workspace and observe whether it works without the capability.
5. Grant `cap_net_raw` to the copy with `sudo setcap cap_net_raw+ep`.
6. Verify the grant with `getcap -v` and run the copy again.
7. Drop the capability with `sudo setcap -r` and confirm the failure returns.
8. Use `capsh --drop` to start a shell without a chosen capability and inspect the result.
9. Scan the system for files with capabilities using `getcap -r`.
10. Remove all capabilities from test files and restore the snapshot.

## Commands and Scripts

| Command | Purpose | Key options | Privileges | Expected output and errors |
|---|---|---|---|---|
| `capsh --print` | Show capability sets of the current shell | `--print` prints all sets and the bounding set | User | Lines named Current, Permitted, Effective, and Bounding set |
| `getcap FILE` | Read file capabilities | `-v` verifies the format, `-r` recurses from a path | User | `FILE = cap_net_raw+ep` or empty output |
| `setcap cap_net_raw+ep FILE` | Grant a capability to a file | `+ep` adds to effective and permitted, `-r` removes all | `sudo` | No output; `Invalid argument` on unsupported filesystems |
| `setcap -r FILE` | Remove all file capabilities | `-r` removes the attribute | `sudo` | No output |
| `capsh --drop=cap_net_raw -- -c 'capsh --print'` | Start a shell with a capability dropped | `--drop` removes a capability from the bounding set | User | A capability set without the named item |
| `getcap -r /usr/bin 2>/dev/null` | Recursively list binaries with capabilities | `-r` descends into directories | User or `sudo` | Lines of the form `path = cap_...+ep` |
| `./ping-copy -c 1 127.0.0.1` | Test raw socket use locally | `-c 1` sends one packet | User | A one-line statistics reply or `ping: socket: Operation not permitted` |
| `grep -i cap /proc/self/status` | Read capability fields of a process | `-i` ignores case | User | Lines CapInh, CapPrm, CapEff, and CapBnd with hexadecimal masks |

A short script records the capability state of a process in readable form. Save it as `~/cap-lab/show-caps.sh`.

```bash
#!/bin/bash
# Purpose: show capability sets from /proc for the current process.
# Authorized lab use only, inside cap-vm.
set -euo pipefail
echo "Hexadecimal capability sets:"
grep -E 'Cap(Inh|Prm|Eff|Bnd)' /proc/self/status
echo "Human readable sets:"
capsh --print | grep -E 'Current|Permitted|Effective|Bounding'
```

Run it with `bash ~/cap-lab/show-caps.sh`. The `/proc/self/status` file is a kernel-generated snapshot of the calling process. The hexadecimal masks represent bit fields where each bit is one capability. `capsh` decodes those masks into names.

## Expected Output

Illustrative output of `capsh --print`, shortened:

```text
Current: = cap_chown,cap_dac_override,...,cap_net_raw,...)i
Bounding set =cap_chown,cap_dac_override,...
```

Illustrative output of `getcap` on a standard `ping` binary on Ubuntu:

```text
/usr/bin/ping = cap_net_raw+ep
```

Illustrative result of running the plain copy before any grant:

```text
ping: socket: Operation not permitted
```

Illustrative result after `sudo setcap cap_net_raw+ep ~/cap-lab/ping-copy`:

```text
PING 127.0.0.1 (127.0.0.1) 56(84) bytes of data.
1 packets transmitted, 1 received, 0% packet loss
```

Illustrative output after `setcap -r`, the operation is denied again. Illustrative scan output:

```text
/usr/bin/ping = cap_net_raw+ep
```

The exact capability list and paths depend on your distribution. Treat all output as illustrative and verify with your own VM.

## Technical Explanation

Root is not one privilege. The kernel divides the powers of the superuser into roughly forty independent units called capabilities. Examples include `cap_net_raw` for opening raw sockets, `cap_net_admin` for changing network configuration, `cap_dac_override` for bypassing file permission checks, and `cap_sys_admin` for a wide set of administrative operations. This split lets a program hold only what it needs.

Each thread has three capability sets. The permitted set is the maximum a thread may use. The effective set is what the kernel actually checks when the thread attempts a privileged operation. The inheritable set decides which capabilities can pass to a child process across an execve call. Files can hold capabilities too, stored in extended attributes. When a process executes such a file, the kernel combines the file capabilities with the process sets using a defined rule, producing new permitted and effective sets.

The notation `cap_net_raw+ep` means the capability is added to both the effective and permitted sets of the file. A process that executes the file gains that capability without becoming UID 0. This is why `ping` can open a raw socket on many systems without a SUID bit. The `capsh` tool decodes the hexadecimal masks found in `/proc/self/status`, where `CapPrm`, `CapEff`, and `CapInh` correspond to permitted, effective, and inheritable.

The bounding set limits which capabilities a process can ever gain, even from a file. Dropping a capability from the bounding set with `capsh --drop` is irreversible for that process and its children. This is used in sandboxing to reduce privilege permanently.

## Security Analysis

Capabilities reduce attack surface compared with SUID. A SUID root program runs with all root powers, so any flaw gives the attacker everything. A program with only `cap_net_raw` gives an attacker at most raw socket access. This follows least privilege and limits the blast radius of a bug.

The main risk is granting too much. `cap_dac_override` bypasses all file permission checks, and `cap_sys_admin` is close to full root. A file with `cap_setuid+ep` can change its UID and is a known escalation path. Auditing therefore looks for unexpected capability files with `getcap -r /`, especially in writable directories. A capability on a file that a normal user can modify is critical, because the user can replace the binary and inherit the capability.

Detection uses file integrity monitoring, since capabilities are stored as extended attributes and a change may not alter the file contents. Audit rules on `setcap` or on the relevant xattr syscalls capture changes; see [[Audit-Rules-Lab]].

Mitigation is to prefer the narrowest capability, to place capability binaries in directories not writable by untrusted users, and to remove capabilities from tools that no longer need them. A limitation is that capabilities are Linux-specific and interact in subtle ways with user namespaces, where a process may gain a full capability set inside a namespace. Container deployments need extra care because of this interaction.

## Verification

- `getcap ~/cap-lab/ping-copy` prints `cap_net_raw+ep` after the grant and nothing after `setcap -r`.
- Running `~/cap-lab/ping-copy -c 1 127.0.0.1` succeeds with the capability and fails without it.
- `capsh --print` lists the capability sets and the bounding set of the current shell.
- `grep -E 'Cap(Inh|Prm|Eff|Bnd)' /proc/self/status` returns four hexadecimal masks.
- `getcap -r /usr/bin 2>/dev/null` lists at least one capability-bearing binary on a standard Ubuntu install.
- After `setcap -r`, the effective capability is gone and the raw socket operation is denied again.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `setcap: Invalid argument` | Filesystem does not support extended attributes | Move the file to ext4 or xfs inside the VM |
| `ping-copy` still fails after a grant | Wrong capability name or wrong file | Recheck with `getcap -v` and use `cap_net_raw+ep` |
| `getcap` shows nothing | The binary never had capabilities | This is normal; grant one yourself with `setcap` |
| `capsh: command not found` | libcap2-bin not installed | Install with `sudo apt install libcap2-bin` |
| `Operation not permitted` when granting | Missing root privileges | Prefix the `setcap` command with `sudo` |
| Child process lacks the capability | Capability not inheritable or dropped from bounding set | Inspect with `capsh --print` and review the inheritable set |

## Cleanup

1. Remove capabilities from the test file with `sudo setcap -r ~/cap-lab/ping-copy`.
2. Confirm with `getcap ~/cap-lab/ping-copy` that no output remains.
3. Delete the workspace with `rm -rf ~/cap-lab`.
4. Close any shell started with `capsh --drop` by typing `exit`.
5. Shut down `cap-vm` and restore the `cap-clean` snapshot.

## Review Questions

1. Why is a capability safer than a SUID bit for a network tool?
2. Which capability set does the kernel check during a privileged operation?
3. What does the notation `cap_net_raw+ep` mean?
4. Why is a capability on a world-writable file especially dangerous?
5. How does the bounding set limit privilege in a child process?

## References

- [capabilities(7) — Linux man-pages project](https://man7.org/linux/man-pages/man7/capabilities.7.html), current. Accessed 2026-11-25.
- [setcap(8) — Linux man-pages project](https://man7.org/linux/man-pages/man8/setcap.8.html), current. Accessed 2026-11-25.
- [getcap(8) — Linux man-pages project](https://man7.org/linux/man-pages/man8/getcap.8.html), current. Accessed 2026-11-25.
- [capsh(1) — Linux man-pages project](https://man7.org/linux/man-pages/man1/capsh.1.html), current. Accessed 2026-11-25.
- [Linux kernel documentation — Linux Kernel Organization](https://www.kernel.org/doc/html/latest/), current. Accessed 2026-11-25.
- [MITRE ATT&CK, Technique T1548.001: Setuid and Setgid — MITRE](https://attack.mitre.org/techniques/T1548/001/), current. Accessed 2026-11-25.
