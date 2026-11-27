---
title: Sudo Rules Lab
module: Identity and Access Management
category: Privileged Access Management
difficulty: intermediate
tags:
  - privileged-access-management
  - lab
  - sudo
  - linux
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - sudo project documentation
---

# Sudo Rules Lab

> [!info]+ Key idea
>
> This lab builds a least-privilege sudo configuration on a local Linux lab host and verifies both allowed and denied commands. You will see how command scoping, full paths, and logging turn root access into an auditable control.

> [!warning]+ Authorized practice only
>
> Use a disposable virtual machine or container that you own. Do not run these steps on a production system. All identities are synthetic and no real credentials appear in this lab.

## Lab Title

Sudo Rules Lab: Scoped Elevation and Audit on a Linux Host

## Objective

By the end of this lab you will be able to:

1. Create a sudoers drop-in file with a narrowly scoped command rule.
2. Explain why full command paths and fixed arguments matter.
3. Use `visudo` to validate syntax safely.
4. Verify an allowed command and a denied command.
5. Locate sudo events in the system log and interpret them.
6. Describe how this pattern implements least privilege from [[22-Least-Privilege-for-Admin|Least Privilege for Admin]].

## Difficulty

Intermediate. You should be comfortable with a Linux shell, file permissions, and basic systemd commands. No prior sudo administration experience is required.

## Estimated Duration

60 to 90 minutes, including setup, testing, and cleanup.

## Prerequisites

- A disposable Linux virtual machine or container running Ubuntu 24.04 or a similar distribution.
- A user account with existing sudo rights to act as the lab administrator.
- Two synthetic users: `alice`, who will receive scoped rights, and `bob`, who will remain unprivileged.
- Internet access only if you need to install packages; otherwise use packages already present.
- Familiarity with the concepts in [[35-Linux-Sudo-Configuration|Linux Sudo Configuration]].

## Environment

The lab uses a single host in an isolated network. No external services are required. Use a host-only or NAT network with no production systems reachable.

| Item | Value |
|---|---|
| Host | `lab-sudo-01` (local VM or container) |
| Operating system | Ubuntu 24.04 or similar |
| Network | Isolated lab network only |
| Synthetic users | `alice`, `bob`, `labadmin` |
| Target service | A harmless placeholder service named `backup.service` |

> [!note]+ Placeholder service
>
> The lab uses `systemctl restart backup.service` as a stand-in for a real administrative command. If the service does not exist, you can use a harmless command such as `/usr/bin/true` for the allow rule while keeping the same structure.

## Required Tools

- `sudo` and `visudo`, included in the sudo package on most distributions.
- `systemd` and `journalctl`, for logging on systemd-based systems.
- A text editor invoked through `visudo`.
- Optional: `auditd`, if you want to add a file watch as an extension.

Install if needed on a Debian-based lab host:

```bash
sudo apt-get update
sudo apt-get install -y sudo
```

Explanation: `apt-get update` refreshes package metadata and `apt-get install` installs sudo. Expected output is standard package manager progress. Code validation: `NOT_TESTED`.

## Setup Instructions

1. Start the disposable VM and sign in as the lab administrator.
2. Create the synthetic users.

```bash
sudo useradd -m -s /bin/bash alice
sudo useradd -m -s /bin/bash bob
sudo passwd alice
sudo passwd bob
```

Explanation: `useradd -m` creates a home directory and `-s` sets the shell. `passwd` sets a lab-only password interactively. Use a value you will not reuse anywhere else. Expected output is a user creation success message and password prompts. Common errors include a user that already exists. Code validation: `NOT_TESTED`.

3. Confirm that `alice` and `bob` currently have no sudo rights.

```bash
sudo -l -U alice
sudo -l -U bob
```

Expected output reports that the users may not run sudo. If they do have rights, remove them before continuing by editing the applicable sudoers file with `visudo`.

4. Create a harmless target service unit if you want a real service to restart. For example, place a minimal unit in `/etc/systemd/system/backup.service` in the lab. If you skip this, use `/usr/bin/true` in the rules below.

## Test Identities

| User | Role in lab | Expected sudo rights |
|---|---|---|
| `labadmin` | Lab administrator | Full sudo, used only for setup |
| `alice` | Backup operator | Restart and status of `backup.service` only |
| `bob` | Standard user | None |

All names are synthetic. Do not map them to real people or real accounts.

## Step-by-Step Procedure

1. Create a scoped drop-in file with `visudo`.

```bash
visudo -f /etc/sudoers.d/lab_backup
```

Add this content in the editor:

```text
# Allow alice to manage only the lab backup service as root.
alice ALL=(root) /usr/bin/systemctl restart backup.service, \
                 /usr/bin/systemctl status backup.service
```

2. Validate all sudoers files.

```bash
visudo -c
```

3. Inspect the effective rules for `alice` and `bob`.

```bash
sudo -l -U alice
sudo -l -U bob
```

4. Sign in as `alice` and run the allowed command.

```bash
su - alice
sudo -n -l
sudo /usr/bin/systemctl status backup.service
```

5. Still as `alice`, try a command that is not allowed.

```bash
sudo /usr/bin/systemctl restart ssh.service
```

This should be denied. Record the denial message.

6. Sign in as `bob` and try any sudo command. It should be denied.

```bash
su - bob
sudo /usr/bin/true
```

7. Exit back to the lab administrator and review the log.

```bash
exit
exit
journalctl -t sudo --since "today" --no-pager
```

## Commands and Code

The core configuration is a single drop-in file. The rule grants two exact commands with fixed arguments:

```text
alice ALL=(root) /usr/bin/systemctl restart backup.service, \
                 /usr/bin/systemctl status backup.service
```

Explanation of the rule parts: `alice` is the synthetic invoking user, `ALL` means any host, `(root)` is the run-as user, and the comma-separated list contains two full paths with fixed arguments. A full path prevents a user from influencing which binary runs through `PATH`. Fixed arguments prevent managing arbitrary services.

The verification commands serve distinct purposes:

- `visudo -c` checks syntax in all sudoers files and reports parse errors before they can lock you out.
- `sudo -l -U alice` shows the rules that apply to the user without executing anything.
- `sudo -n -l` as `alice` lists rights non-interactively; `-n` avoids a password prompt.
- `journalctl -t sudo` shows logged invocations and denials.

```powershell
# Optional Windows comparison: review a local administrators group in a lab.
# Purpose: show how a different platform inventories privileged membership.
Import-Module ActiveDirectory
Get-ADGroupMember -Identity "Domain Admins" |
    Select-Object Name, SamAccountName
```

Explanation: this optional PowerShell snippet is provided only for comparison with the Windows approach in [[36-Windows-Privileged-Account-Management|Windows Privileged Account Management]]. It is not executed in this Linux lab. Code validation: `NOT_TESTED`.

## Expected Results

- After step 2, `visudo -c` reports that all files parsed correctly.
- `sudo -l -U alice` lists the two allowed `systemctl` commands as root.
- `sudo -l -U bob` reports no sudo rights.
- As `alice`, the status command succeeds and the restart of the lab backup service succeeds if the unit exists.
- As `alice`, the attempt to restart `ssh.service` is denied with a message stating that the command is not permitted.
- As `bob`, any sudo command is denied.
- The journal shows entries for successful commands and for denials, including the invoking user and command text.

> [!note+] Illustrative output
>
> Exact message wording varies by sudo version and distribution. The output described here is illustrative, not captured from a live run. Record your own observations in your notes.

## Technical Explanation

sudo evaluates rules in order and applies the last match. A rule that allows a full path with fixed arguments limits what the user can do. The `visudo` command locks the file and checks syntax before writing, which prevents a broken configuration from blocking all administration.

Authentication uses the invoking user's password, not root's password. This is why logs attribute actions to `alice` rather than to a shared root identity. The cached authentication timestamp, controlled by `timestamp_timeout`, allows repeated commands within a short window without re-entering a password. Reducing that value limits abuse of an unattended session.

Denials are logged as well as successes. That is valuable for detection: repeated denials from one user can indicate attempts to discover the boundaries of their access. Forwarding these logs to a central collector prevents a compromised user from deleting local evidence, as explained in [[41-Administrative-Session-Logging|Administrative Session Logging]].

The use of a drop-in file under `/etc/sudoers.d/` keeps the main sudoers file clean and makes rules easy to review and remove. Files in that directory should be owned by root and not writable by other users.

The rule structure deserves a closer look before you finish. A sudoers entry is read as user list, host list, run-as specification, and command list. In this lab the host list is `ALL` because there is only one machine. In a fleet you would use a host alias so that the same file can be distributed safely to many systems. The run-as specification `(root)` determines the identity of the resulting process. Using a dedicated service user instead of root would limit the damage if one of the allowed commands had an escape path.

The command list is where most mistakes happen. A full path such as `/usr/bin/systemctl` protects against a user placing a different executable earlier in the search path. Fixed arguments protect against managing arbitrary services. A rule that allows a bare command name or a wildcard gives far more power than it appears to. Before you deploy a rule, ask whether the command can edit an arbitrary file, spawn a shell, or load code. An editor, a shell, and a package manager almost always can. A status command usually cannot.

Order matters because sudo applies the last matching rule. If a broad rule appears after your narrow rule, the broad rule wins. This is why you inspected the effective rules with `sudo -l -U alice` rather than assuming the drop-in file was the only rule in play. Always verify the effective result, not just the file you wrote.

The log entries you reviewed are the other half of the exercise. A successful invocation records the invoking user, the run-as user, the working directory, and the command. A denial records the attempt. If you forward these records to a central collector, a compromised local user cannot delete the evidence. This is the same principle described in [[41-Administrative-Session-Logging|Administrative Session Logging]]. Repeated denials are also useful: they can show someone probing the boundaries of their access.

Consider extending the lab by adding a second drop-in file with a `NOPASSWD` rule for a single harmless command, then comparing the authentication behavior. You will see that the command runs without a password prompt. That convenience is why `NOPASSWD` should be reserved for tightly scoped automation and never given to an interactive user. Remove the extra file before cleanup.

Finally, think about how this pattern maps to other platforms. Windows uses group membership and user rights assignment instead of command allowlists, but the goal is the same: grant the narrowest elevated capability and record its use. The Windows comparison command in the Commands and Code section points to that approach.


One more detail is worth noting before you verify. sudo applies the last matching rule, so a narrow rule placed early can be overridden by a broad rule placed later. The effective view from `sudo -l -U alice` is the source of truth, not the drop-in file you just wrote. In a larger environment, this is why you inspect the combined result rather than reading a single file. Also remember that authentication caching means a password entered for one command may cover a second command issued minutes later. The cached window is controlled by the timestamp timeout. If you want to see the effect in the lab, lower that default in a separate drop-in and observe when a password prompt reappears. Restore the original value before cleanup. These details explain why a rule can appear correct in a file yet behave differently in practice.


## Verification

Confirm success by checking all of the following:

1. `visudo -c` returns no syntax errors.
2. `sudo -l -U alice` shows exactly the two intended commands.
3. The allowed command runs without error.
4. The disallowed command is denied.
5. `bob` cannot run any sudo command.
6. `journalctl -t sudo` shows entries for both success and denial.

If any check fails, return to the corresponding procedure step and correct the rule. Do not proceed until all six checks pass.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `visudo -c` reports a syntax error | Missing comma or wrong path | Reopen the file with `visudo -f` and correct it |
| Allowed command still denied | Command path or arguments differ from the rule | Compare `sudo -l` output with the typed command |
| sudo asks for root password | Rule missing or wrong run-as user | Confirm the `(root)` specification |
| No log entries | journald not collecting sudo or wrong time window | Widen the `--since` filter or check syslog |
| Locked out of sudo | Broken sudoers file | Boot into recovery mode and fix with `visudo` |

## Security Considerations

- Never grant `ALL=(ALL) ALL` for convenience. It defeats the purpose of the lab.
- Keep `NOPASSWD` out of interactive rules. If you experiment with it, scope it to one command and a service account.
- Avoid allowing editors or shells, because they can reach arbitrary files.
- Set drop-in file permissions to root-owned and mode `0440`.
- Remove the lab users at cleanup so they do not linger.
- Do not copy these rules to a production host without review and testing.

## Cleanup

1. Remove the drop-in file.

```bash
sudo rm -f /etc/sudoers.d/lab_backup
visudo -c
```

2. Remove the synthetic users and their home directories.

```bash
sudo userdel -r alice
sudo userdel -r bob
```

3. Remove the placeholder service unit if you created one, then reload the daemon.

```bash
sudo rm -f /etc/systemd/system/backup.service
sudo systemctl daemon-reload
```

4. If the VM is disposable, delete it entirely. This is the preferred cleanup because it removes all traces of the lab.

Explanation: removing the drop-in file and users restores the host to its earlier state. Deleting the VM is stronger. Code validation: `NOT_TESTED`.

## Review Questions

1. Why does a rule use a full path such as `/usr/bin/systemctl` instead of `systemctl`?
2. What is the difference between allowing `/usr/bin/systemctl` and allowing `/usr/bin/systemctl restart backup.service`?
3. Why is `visudo` safer than editing sudoers with a normal editor?
4. What does the last-match-wins rule mean for rule ordering?
5. How do sudo logs support incident investigation?
6. Why should `NOPASSWD` be avoided for interactive users?
7. How does this lab implement least privilege from [[22-Least-Privilege-for-Admin|Least Privilege for Admin]]?

## References

- [sudo project: sudoers manual](https://www.sudo.ws/docs/man/sudoers.man/) — sudo project. Accessed 2026-11-27.
- [sudo project: visudo manual](https://www.sudo.ws/docs/man/visudo.man/) — sudo project. Accessed 2026-11-27.
- [Linux man-pages: sudo(8)](https://man7.org/linux/man-pages/man8/sudo.8.html) — Linux man-pages project. Accessed 2026-11-27.
- [Ubuntu documentation: Sudoers](https://help.ubuntu.com/community/Sudoers) — Ubuntu. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5: AC-6 Least Privilege](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — NIST. Accessed 2026-11-27.
