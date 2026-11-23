---
title: Linux Endpoint Inspection Script
aliases:
  - Linux Host Inspection Lab
  - Bash Endpoint Inventory Lab
tags:
  - system-security
  - endpoint-security
  - bash
  - lab
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Linux Endpoint Inspection Script

> [!info]+ Key idea
>
> A short Bash script can turn dozens of read-only Linux commands into one repeatable endpoint snapshot. In this lab you will write an inspection script that reports OS details, users, network state, listening services, cron jobs, and file permissions, then explain every line and clean up the artifacts.

## Lab Title

Linux Endpoint Inspection Script — writing a read-only Bash inventory of a local Linux host and interpreting what it reveals about security posture.

## Objective

By the end of this lab you will be able to:

1. Describe what a host-based inspection collects and why it supports hardening and detection.
2. Write a Bash script that gathers operating system, account, network, service, persistence, and permission facts without changing state.
3. Explain the purpose, flags, privileges, and expected output of each command used.
4. Route output into a timestamped report file and verify it against independent commands.
5. Interpret the findings in terms of attack surface and link them to the endpoint theory in [[Linux-Endpoint-Security]] and [[Host-Logging]].

This is the Linux counterpart to [[Endpoint-Inventory-with-PowerShell]].

## Difficulty Level

Beginner to intermediate. Basic shell navigation is enough; every command and flag is introduced.

## Required Knowledge

You should understand:

- Files, directories, users, groups, and file permissions (`rwx`) at a basic level.
- That a shell script is a text file of commands executed in order, and that `|` pipes output from one command to the next.
- What a listening service is: a program that accepts network connections on a port.
- The idea of attack surface from [[Attack-Surface]] and the role of logs from [[Logging-and-Auditing]].

Jargon: a cron job is a scheduled task in Linux, defined in a crontab (cron table) file. Persistence is any mechanism that makes code run automatically after a reboot or login, which attackers favour; see [[Persistence-Detection]].

## Required Tools

- An Ubuntu 24.04 LTS (or later LTS) VM. Commands also work on Debian stable and Rocky Linux 9 with small differences noted below.
- Bash (default on Ubuntu) and standard coreutils.
- Optional tools: `iproute2` (`ip` command), `procps` (`ps`), `lsof`. All are present on a default Ubuntu server or can be installed from the local repository.
- A text editor such as VS Code or `nano`.
- A host-only network adapter and a VM snapshot taken before the lab.

No scanning or exploitation tools are used. Everything runs locally and read-only.

## Lab Environment

> [!warning]+ Isolate the lab
>
> Run only in a local VM you own, on a host-only or internal network. Take a snapshot first. Use a lab-only account such as `labuser` with the dummy password `P@ssw0rd-Lab-Only`. Do not inspect a production host or export real credentials, real hostnames, or private keys.

Assumed environment:

- OS: Ubuntu 24.04 LTS.
- Shell: Bash as `labuser`; a few commands show more detail with `sudo`.
- Working folder: `~/endpoint-lab` (you create it).
- Network: `192.168.56.0/24` host-only, VM address `192.168.56.30` (illustrative).

## Network and System Architecture

The script is a local reader. It pulls facts from kernel interfaces (`/proc`, `/sys`), configuration files (`/etc`), and command output, then writes one report file. No network traffic leaves the VM.

```mermaid
flowchart LR
    A["inspect-endpoint.sh"] --> B["Kernel interfaces<br/>/proc, /sys, uname"]
    A --> C["Config files<br/>/etc/passwd, /etc/crontab"]
    A --> D["Commands<br/>ip, ss, ps, systemctl"]
    B --> E["Formatted text report"]
    C --> E
    D --> E
    E --> F["~/endpoint-lab/report-TIMESTAMP.txt"]
    F --> G["Manual review and comparison"]
```

The left node is the script. The middle nodes are the read-only sources. The report on the right is the only thing written. Because the script contains no `rm`, `chmod`, `systemctl stop`, or package-install commands, it cannot alter system state.

## Safety Requirements

- Use an isolated VM with a snapshot; never a production system.
- Keep the script read-only: use only inspection commands and redirect output to your own report file.
- Avoid printing password hashes or private keys. The script reads `/etc/passwd`, which does not contain password hashes on modern systems (those live in `/etc/shadow`, which the script deliberately does not read).
- If you add `sudo` to a command for more detail, close the elevated session when done.
- Clean up the report files at the end or store them only inside the lab VM.

## Initial System State

Start with a clean Ubuntu 24.04 VM:

- A standard user `labuser` with a dummy password.
- A host-only adapter on `192.168.56.0/24`.
- Default services plus one or two extra ones (for example an Nginx install from local media) so there is something interesting to find.
- No security settings changed for this lab.

Confirm your shell and user:

```bash
# Purpose: confirm shell, user, and OS before starting.
echo "$SHELL"
whoami
lsb_release -a 2>/dev/null || cat /etc/os-release
```

Illustrative output:

```text
# Example output on Ubuntu 24.04 (illustrative)
/bin/bash
labuser
Distributor ID: Ubuntu
Description:    Ubuntu 24.04 LTS
Release:        24.04
Codename:       noble
```

## Step-by-Step Procedure

1. Create the working folder.
2. Write the inspection script with a here-document and make it executable.
3. Run the script, sending output to a timestamped report.
4. Read the report section by section.
5. Verify key findings with independent commands.
6. Interpret findings as attack surface.
7. Remove the script and reports.

## Commands and Scripts

Create the folder:

```bash
# Purpose: create the lab working directory in the user's home.
mkdir -p ~/endpoint-lab
```

Now create the complete script. Save it as `~/endpoint-lab/inspect-endpoint.sh`:

```bash
#!/usr/bin/env bash
# inspect-endpoint.sh — read-only Linux endpoint inspection for an authorized lab.
# Purpose: print a structured snapshot of this host. It changes nothing.

# Line 1: stop on error, treat unset variables as errors, fail a pipeline if any stage fails.
set -euo pipefail

# Line 2: record when the snapshot was taken.
echo "--- Linux Endpoint Inspection ---"
echo "CollectedAt: $(date)"
echo "HostName:    $(hostname)"

# Line 3: OS identification from /etc/os-release (a key=value config file).
echo -e "\n[OS]"
. /etc/os-release
echo "PRETTY_NAME: $PRETTY_NAME"

# Line 4: kernel version and machine architecture.
echo -e "\n[KERNEL]"
uname -a

# Line 5: logged-in users and recent logins. who shows current sessions.
echo -e "\n[USERS]"
who
echo "--- last logins ---"
last -n 5 2>/dev/null || echo "last unavailable"

# Line 6: all accounts with a login shell; awk splits /etc/passwd on ':'.
echo -e "\n[LOGIN ACCOUNTS]"
awk -F: '$7 !~ /(nologin|false)$/ {print $1"  uid="$3"  shell="$7}' /etc/passwd

# Line 7: accounts with UID 0 (root-equivalent privilege).
echo -e "\n[ROOT EQUIVALENTS]"
awk -F: '$3 == 0 {print $1"  uid="$3}' /etc/passwd

# Line 8: network interfaces and addresses. The '-br' flag gives brief output.
echo -e "\n[NETWORK]"
ip -br addr
echo "--- default route ---"
ip route show default

# Line 9: listening TCP/UDP sockets with the owning process.
# -t TCP, -u UDP, -l listening, -n numeric (no DNS), -p process.
echo -e "\n[LISTENING PORTS]"
ss -tulnp 2>/dev/null || netstat -tulnp 2>/dev/null

# Line 10: scheduled tasks that could be persistence points.
echo -e "\n[CRON]"
cat /etc/crontab 2>/dev/null || echo "no /etc/crontab"
echo "--- user crontabs ---"
for u in $(cut -d: -f1 /etc/passwd); do
    crontab -l -u "$u" 2>/dev/null && echo "  (crontab for $u)"
done

# Line 11: systemd services that are currently active.
echo -e "\n[ACTIVE SERVICES]"
systemctl list-units --type=service --state=active --no-pager 2>/dev/null | head -n 30

# Line 12: world-writable files in /etc (a common permission weakness).
# find: -xdev stay on this filesystem, -perm -0002 world-writable.
echo -e "\n[WORLD-WRITABLE IN /etc]"
find /etc -xdev -perm -0002 -type f 2>/dev/null | head -n 20

# Line 13: top processes by CPU, a quick view of what is running.
echo -e "\n[TOP PROCESSES]"
ps -eo pid,comm,%cpu --sort=-%cpu | head -n 10

echo -e "\n--- End of inspection ---"
```

Explanation of the important lines:

- `set -euo pipefail` makes the script fail safely: `-e` exits on a command error, `-u` errors on unset variables, and `pipefail` makes a pipeline fail if any stage fails. This prevents a broken inspection from silently producing a partial report that looks complete.
- Sourcing `/etc/os-release` with `. /etc/os-release` loads its variables into the shell so `$PRETTY_NAME` is available. It is a read of a static file.
- `awk -F: '$3 == 0'` parses `/etc/passwd`, splitting each line on `:` and printing accounts whose third field (UID) is zero. Multiple UID 0 accounts are a classic indicator of a backdoor account.
- `ip -br addr` and `ss -tulnp` are the modern replacements for `ifconfig` and `netstat`. The flags are explained in the comment lines.
- The cron loop uses `cut -d: -f1 /etc/passwd` to list usernames, then `crontab -l -u "$u"` on each. Reading other users' crontabs usually needs root, so errors are suppressed; that is acceptable because the goal is a best-effort snapshot.
- `find /etc -xdev -perm -0002 -type f` finds files writable by any user. `-xdev` avoids crossing into other mounted filesystems, keeping the check local and fast.

Make it executable and run it, saving a timestamped report:

```bash
# Purpose: grant execute permission and run the inspection into a report file.
chmod u+x ~/endpoint-lab/inspect-endpoint.sh
~/endpoint-lab/inspect-endpoint.sh | tee ~/endpoint-lab/report-$(date +%Y%m%d-%H%M%S).txt
```

`chmod u+x` adds execute permission only for the owner. `tee` writes to the screen and the file at once, so you see the output live and keep a copy. `$(date +%Y%m%d-%H%M%S)` produces a sortable timestamp. Note that `tee` runs the script in a pipeline; with `set -euo pipefail` inside the script, failures are still reported.

> [!note]+ Distribution differences
>
> On Rocky Linux 9 the `ss` and `ip` commands are present, but `last` may live in a different package and `/etc/os-release` still works. On minimal images, `sudo apt install iproute2 procps` from your local repository adds `ip`, `ss`, and `ps`. Do this only inside the VM.

## Expected Output

A shortened, clearly illustrative excerpt:

```text
# Example output on Ubuntu 24.04 (illustrative)
--- Linux Endpoint Inspection ---
CollectedAt: Mon Nov 23 09:12:04 UTC 2026
HostName:    ubuntu-lab

[OS]
PRETTY_NAME: Ubuntu 24.04 LTS

[LOGIN ACCOUNTS]
root  uid=0  shell=/bin/bash
labuser  uid=1000  shell=/bin/bash

[ROOT EQUIVALENTS]
root  uid=0

[LISTENING PORTS]
Netid State  Local Address:Port
tcp   LISTEN 0.0.0.0:22
tcp   LISTEN 127.0.0.1:3306

--- End of inspection ---
```

Real output depends on the VM. The 127.0.0.1:3306 line illustrates a database bound only to loopback, which is safer than one bound to all interfaces.

## Technical Explanation

A host inspection is the Linux equivalent of the Windows inventory in [[Endpoint-Inventory-with-PowerShell]]. It matters because hardening and detection both need a baseline: you cannot tell whether a host has drifted unless you recorded what "normal" looked like. [[Security-Baseline-Validation]] and [[Configuration-Drift]] explain that idea in detail.

The script reads from three kinds of source. Kernel interfaces such as `/proc` and `/sys` and tools like `uname` describe the running system. Configuration files such as `/etc/passwd` and `/etc/crontab` describe the intended system. Command output from `ip`, `ss`, and `systemctl` describes the active network and service state. Cross-checking these layers is useful: a service that is configured to start but is not listening may be failing, and a listening port with no matching service unit may be an unmanaged process.

The security value is in the details. UID 0 accounts beyond `root` can indicate a hidden privileged account. World-writable files under `/etc` could allow an unprivileged user to alter configuration. Cron jobs are a common persistence mechanism, so an unexpected entry deserves investigation; see [[Persistence-Detection]] and [[Rootkit-Detection]]. Listening ports show the network attack surface, which connects to [[Unnecessary-Services]].

Limitations are important. The script is a snapshot, not a continuous monitor; it can miss short-lived processes or fileless activity. It also depends on the tools being present and trustworthy — if a rootkit replaces `ps` or `ss`, the report can lie. That is why production environments use dedicated agents and protected telemetry, discussed in [[Endpoint-Telemetry]] and [[Host-Based-Intrusion-Detection]].

## Verification Procedure

Check two findings with independent commands:

```bash
# Purpose: verify the hostname and the listening-port count outside the script.
hostname
ss -tuln | grep -c LISTEN
```

Compare the hostname with the report header. Compare the port count with the number of lines in the report's listening section. Then confirm the report file exists and has content:

```bash
# Purpose: confirm the report was written and is non-empty.
ls -lh ~/endpoint-lab/report-*.txt
wc -l ~/endpoint-lab/report-*.txt
```

`ls -lh` shows human-readable sizes and `wc -l` counts lines. A non-zero line count confirms the redirect worked.

## Common Errors

- `ss: command not found`: install `iproute2` from the local repository, or fall back to `netstat` as the script already attempts.
- Permission denied on `crontab -l -u`: expected for a standard user; the `2>/dev/null` suppresses it. Rerun with `sudo` only if you need other users' schedules.
- `set -euo pipefail` aborts the script early: one of the commands failed. Run with `bash -x ~/endpoint-lab/inspect-endpoint.sh` to trace which line, then fix or guard that line with `|| true` if the failure is expected.
- Empty network section: the host-only adapter may be down. Check `ip link` and enable it inside the VM.

## Troubleshooting

Debug incrementally. Execute individual lines at the prompt before putting them in the script. For example, run `awk -F: '$3 == 0 {print $1}' /etc/passwd` by itself to confirm it prints only `root`. Use `bash -n` to syntax-check the script without running it:

```bash
# Purpose: check Bash syntax without executing any command.
bash -n ~/endpoint-lab/inspect-endpoint.sh
```

If the report is truncated, the likely cause is a command that exited non-zero and triggered `set -e`. Add `|| echo "unavailable"` to that command so the script continues while recording the failure honestly.

## Security Observations

Read the report like an assessor. For each listening service ask whether the VM needs it; each one you remove reduces attack surface, as described in [[Attack-Surface-Reduction]]. For each login account ask whether it is required and whether it has a dummy lab password. For each cron entry ask whether you created it. These questions mirror the detection thinking in [[Behavioral-Detection]] and [[Endpoint-Monitoring]].

Be honest about limits: the script uses ordinary user-space commands, so a determined attacker with root could hide processes or files from it. Its value is consistency and repeatability, not adversarial resistance. Running it on a schedule and diffing reports turns it into a simple drift detector.

## Cleanup Procedure

```bash
# Purpose: remove the script and all generated reports from the lab VM.
rm -f ~/endpoint-lab/inspect-endpoint.sh ~/endpoint-lab/report-*.txt
rmdir ~/endpoint-lab 2>/dev/null || true
```

Confirm cleanup:

```bash
# Purpose: verify no lab artifacts remain.
ls -la ~ | grep endpoint-lab || echo "cleanup complete"
```

If you installed any packages from the local repository solely for this lab, you may leave them (they are harmless) or remove them with your package manager. If you took a pre-lab snapshot and want the exact original state, revert to it. No system configuration was changed by the script itself.

## Questions

1. Why does the script use `set -euo pipefail`, and what risk does it reduce?
2. Explain what `awk -F: '$3 == 0'` does and why UID 0 accounts are security-relevant.
3. Name two differences between this Bash inventory and the PowerShell inventory in the previous lab, and explain why each exists.
4. Why does the script read `/etc/passwd` but not `/etc/shadow`?
5. Give two reasons a report from this script might be incomplete even when it runs without errors.

## References

- [Ubuntu Server Documentation](https://documentation.ubuntu.com/server/) — Canonical, current. Accessed 2026-11-23.
- [iproute2 documentation (ip, ss)](https://www.kernel.org/doc/html/latest/networking/iproute2.html) — Linux Kernel Organization, current. Accessed 2026-11-23.
- [Bash Reference Manual](https://www.gnu.org/software/bash/manual/) — Free Software Foundation, current (Bash 5.x). Accessed 2026-11-23.
- [proc(5) — Linux manual page](https://man7.org/linux/man-pages/man5/proc.5.html) — Linux man-pages project, current. Accessed 2026-11-23.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security, current. Accessed 2026-11-23.
- [NIST SP 800-53 Rev. 5: Security and Privacy Controls](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST, 2020, updated 2022. Accessed 2026-11-23.
