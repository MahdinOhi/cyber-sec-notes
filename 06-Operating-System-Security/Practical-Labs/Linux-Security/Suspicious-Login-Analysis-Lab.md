---
title: Suspicious Login Analysis Lab
aliases:
  - Suspicious Login Analysis Lab
  - Authentication Log Analysis Lab
tags:
  - operating-system-security
  - linux-security
  - forensics
  - lab
type: lab
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Suspicious Login Analysis Lab

> [!info]+ Key idea
>
> Login records tell a story about who tried to access a host. This lab uses a generated log file in a disposable VM to practise finding failed passwords, invalid users, and a successful login after a burst of failures.

## Title and Objective

This lab is called Suspicious Login Analysis Lab. The objective is to analyse authentication logs for signs of password guessing and account misuse. You will generate benign test events in a disposable Ubuntu VM, locate them with `journalctl`, `grep`, and `last`, and interpret the sequence. All data is generated in the VM, and no real credentials or external systems are involved.

The theory behind this lab is in [[Linux-Authentication-Log-Analysis]] and [[Journald]]. It follows [[Audit-Rules-Lab]].

## Difficulty

Intermediate. Basic text search skills and familiarity with SSH from [[SSH-Hardening-Lab]] help.

## Learning Outcomes

After you finish this lab you can:

1. List the Linux log sources that record authentication events.
2. Search the journal for failed and successful SSH logins.
3. Use `last` and `lastb` to review login and bad-login history.
4. Recognise a pattern of repeated failures followed by success.
5. Describe defensive actions and their limits.

## Prerequisites

- An Ubuntu 24.04 LTS virtual machine named `loginlab-vm` with a snapshot named `loginlab-clean`.
- OpenSSH server installed and running locally.
- The concept notes [[Linux-Authentication-Log-Analysis]] and [[PAM-Authentication-OS]].
- No network access is required; use the loopback interface.

## Required Tools

- One Ubuntu 24.04 LTS virtual machine, `loginlab-vm`.
- `journalctl`, `grep`, `awk`, `last`, and `lastb`.
- The `openssh-server` and `openssh-client` packages.
- A test account created in the VM.
- Hypervisor snapshot support.

## Lab Environment

You work inside one Linux VM. You will intentionally fail a few SSH logins from the loopback address using a throwaway account, then succeed once with the correct key or password. The VM is isolated. Take the `loginlab-clean` snapshot before you begin.

The diagram shows how an authentication attempt produces log records.

```mermaid
flowchart TD
    A["SSH client sends credentials"] --> B["sshd asks PAM to authenticate"]
    B --> C["Authentication succeeds"]
    B --> D["Authentication fails"]
    C --> E["Accepted login record"]
    D --> F["Failed password or invalid user record"]
    E --> G["journal and auth log"]
    F --> G
```

Both outcomes are recorded, which is what makes retrospective analysis possible.

## Initial Configuration

Confirm the SSH service and create a test account.

```bash
# Purpose: confirm the SSH server is running.
sudo systemctl status ssh --no-pager

# Purpose: create a throwaway account for local login tests.
sudo useradd -m -s /bin/bash lablogin
sudo passwd lablogin

# Purpose: record the starting count of authentication events.
sudo journalctl -u ssh | wc -l
```

`systemctl status ssh` confirms the daemon. `useradd` and `passwd` create a local account with a throwaway password. `journalctl -u ssh | wc -l` counts existing SSH unit messages as a baseline. These steps need `sudo`.

If the SSH service is not running, start it with `sudo systemctl start ssh`. If the account exists, remove it with `sudo userdel -r lablogin` first.

## Safety Requirements

> [!warning]+ Generated data only
>
> Generate all login events locally with the loopback address `127.0.0.1`. Never attempt logins against any remote or public address. Do not use real usernames or passwords. Do not copy log files containing real data out of the VM. Work only inside `loginlab-vm`.

- Use only the `lablogin` account and loopback tests.
- Do not install or run automated password-guessing tools against any target.
- Do not clear or rotate logs during the lab.
- Restore the snapshot if the VM state changes unexpectedly.

## Step-by-Step Procedure

1. Confirm the service and create the account as shown above.
2. From the VM itself, attempt SSH to `127.0.0.1` with a wrong password three times as `lablogin`.
3. Attempt one login with a nonexistent user name to generate an invalid user record.
4. Perform one successful login with the correct password, then exit.
5. Search the journal for `Failed password` and `Invalid user` records.
6. Search for the `Accepted password` record and note its position relative to the failures.
7. Use `last` and `lastb` to view successful and bad login history.
8. Use `awk` to extract source addresses and counts from the failure lines.
9. Interpret the sequence and state what a defender would do.
10. Delete the account and generated events, then restore the snapshot.

## Commands and Scripts

| Command | Purpose | Key options | Privileges | Expected output and errors |
|---|---|---|---|---|
| `ssh lablogin@127.0.0.1` | Attempt a local SSH login | None | User in the VM | A password prompt, then success or permission denied |
| `sudo journalctl -u ssh` | Read SSH unit messages | `-u` selects the unit, `--since` filters time | root for full detail | Timestamped sshd messages |
| `sudo journalctl -u ssh | grep 'Failed password'` | Find failed password records | `grep` filters text | root | Lines with user, source address, and port |
| `sudo journalctl -u ssh | grep 'Invalid user'` | Find invalid user records | `grep` filters text | root | Lines naming the unknown user |
| `sudo journalctl -u ssh | grep 'Accepted password'` | Find successful logins | `grep` filters text | root | Lines with user, source, and authentication method |
| `last` | Show successful login history | `-n` limits lines | User | A list of sessions with source and duration |
| `sudo lastb` | Show bad login history | `-n` limits lines | root | Failed login records from the bad login database |
| `journalctl -u ssh --since '10 min ago'` | Limit to a recent window | `--since` time filter | User or root | Only messages from the last ten minutes |

A small script summarises the pattern. Save it as `~/login-lab-summary.sh`.

```bash
#!/bin/bash
# Purpose: summarize SSH authentication events from the journal.
# Authorized lab use only, inside loginlab-vm.
set -euo pipefail
echo "Failed password attempts:"
sudo journalctl -u ssh 2>/dev/null | grep -c 'Failed password' || echo 0
echo "Invalid user attempts:"
sudo journalctl -u ssh 2>/dev/null | grep -c 'Invalid user' || echo 0
echo "Successful password logins:"
sudo journalctl -u ssh 2>/dev/null | grep -c 'Accepted password' || echo 0
echo "Recent failure lines:"
sudo journalctl -u ssh 2>/dev/null | grep 'Failed password' | tail -5 || echo "  none"
```

Run it with `bash ~/login-lab-summary.sh`. The `grep -c` counts matching lines, and `tail -5` shows the most recent ones.

## Expected Output

Illustrative failed record:

```text
Nov 25 12:15:03 loginlab-vm sshd[2201]: Failed password for lablogin from 127.0.0.1 port 54321 ssh2
```

Illustrative invalid user record:

```text
Nov 25 12:15:10 loginlab-vm sshd[2205]: Invalid user nosuchuser from 127.0.0.1 port 54324
```

Illustrative success record:

```text
Nov 25 12:15:20 loginlab-vm sshd[2210]: Accepted password for lablogin from 127.0.0.1 port 54330 ssh2
```

Illustrative summary:

```text
Failed password attempts:
3
Invalid user attempts:
1
Successful password logins:
1
```

Timestamps, process identifiers, and ports are illustrative. Your VM will generate its own values.

## Technical Explanation

On a systemd Linux host, the SSH daemon sends authentication messages to the journal with the unit name `ssh`. The `journalctl -u ssh` filter selects those messages. A failed password produces the text `Failed password for USER from ADDRESS port N ssh2`. An unknown account produces `Invalid user USER from ADDRESS`. A successful login produces `Accepted password` or `Accepted publickey`, which tells you the method used.

The `last` command reads the `wtmp` database of successful sessions. `lastb` reads `btmp`, the database of failed attempts. These databases are separate from the journal, so checking both gives a fuller picture. Not all distributions enable `btmp` by default, so an empty `lastb` result is not proof that no failures occurred.

A burst of failures from one source followed by a success is a classic sign of password guessing that eventually worked. The analyst checks the user name, source address, method, and timing. A success using a different method such as publickey after many password failures may be unrelated, so correlation matters.

The `sshd` daemon delegates authentication to PAM, the Pluggable Authentication Modules framework. PAM decides whether credentials are valid and can add its own messages to the log. This is why some failures are recorded by PAM rather than by sshd directly.

## Security Analysis

Authentication logs are a primary source for detecting account attacks. Repeated failures against many usernames suggest username enumeration or a dictionary attack. A high count against one account suggests targeted guessing. A success after failures requires urgent verification because it may mean the password was guessed.

The defender should treat the pattern as a signal, not a conclusion. Legitimate users mistype passwords, and a single burst from a loopback address in this lab is harmless. In production, the source address and timing decide whether the event is suspicious. A burst from an external address at an unusual hour is far more concerning.

Detection is supported by rate limiting with tools such as fail2ban and by disabling password authentication entirely, as in [[SSH-Hardening-Lab]]. Keys remove the guessing surface. Monitoring should alert on invalid user bursts and on any success that follows a high failure count.

Limitations include log tampering by a compromised root account, incomplete `btmp` data, and the fact that a successful login does not prove the session was benign. Forwarding logs to a central collector and combining them with process monitoring gives a stronger basis for a conclusion.

## Verification

- `journalctl -u ssh` contains at least three `Failed password` lines from the loopback address.
- One `Invalid user` line is present from the nonexistent account test.
- One `Accepted password` line appears after the failures.
- The summary script counts match the visible lines.
- `last` shows the successful session for `lablogin`.
- `sudo lastb` shows failed records if `btmp` is enabled on this VM.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| No SSH messages in the journal | Unit name differs or service not running | Check `systemctl status ssh` and try `journalctl | grep sshd` |
| `lastb` shows nothing | `btmp` not enabled or not readable | Use `sudo lastb` and rely on the journal instead |
| Connection refused on loopback | SSH server not listening | Start with `sudo systemctl start ssh` |
| Password prompt does not appear | Client prefers publickey | Add `-o PreferredAuthentications=password` to the client command |
| Summary counts are zero | Time window or unit filter too narrow | Use `journalctl -u ssh --since '1 hour ago'` |
| `journalctl` requires a password | Journal access policy | Use `sudo` inside the VM |

## Cleanup

1. Delete the test account with `sudo userdel -r lablogin`.
2. Delete the summary script with `rm ~/login-lab-summary.sh`.
3. Do not copy journal or btmp files out of the VM.
4. Shut down `loginlab-vm` and restore the `loginlab-clean` snapshot.

## Review Questions

1. Which journal filter selects SSH authentication messages?
2. What does an `Invalid user` record tell you?
3. Why should you check both the journal and `last`/`lastb`?
4. What pattern suggests that password guessing succeeded?
5. Name one limitation of relying only on local authentication logs.

## References

- [journalctl(1) — Linux man-pages project](https://man7.org/linux/man-pages/man1/journalctl.1.html), current. Accessed 2026-11-25.
- [last(1) — Linux man-pages project](https://man7.org/linux/man-pages/man1/last.1.html), current. Accessed 2026-11-25.
- [sshd(8) — OpenSSH Project](https://man.openbsd.org/sshd.8), current. Accessed 2026-11-25.
- [PAM documentation — Linux-PAM Project](http://www.linux-pam.org/Linux-PAM-html/), current. Accessed 2026-11-25.
- [MITRE ATT&CK, Technique T1110: Brute Force — MITRE](https://attack.mitre.org/techniques/T1110/), current. Accessed 2026-11-25.
- [NIST SP 800-63B, Digital Identity Guidelines — NIST](https://doi.org/10.6028/NIST.SP.800-63b), 2017. Accessed 2026-11-25.
