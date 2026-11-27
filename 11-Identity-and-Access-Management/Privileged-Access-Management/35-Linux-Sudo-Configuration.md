---
title: Linux Sudo Configuration
module: Identity and Access Management
category: Privileged Access Management
difficulty: intermediate
tags:
  - privileged-access-management
  - linux
  - sudo
  - least-privilege
  - implementation
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - sudo project documentation
  - Linux man-pages
  - NIST
---

# Linux Sudo Configuration

> [!info]+ Key idea
>
> sudo lets a permitted user run specific commands as another user, usually root, after authentication. Good sudo configuration grants the narrowest command set needed and records every invocation, which turns root access into an auditable, least-privilege control.

> [!warning]+ Authorized practice only
>
> All examples use a local lab host and synthetic users such as `alice` and `svc_backup`. Apply changes only to systems you own. Always edit sudoers with `visudo`, which checks syntax before saving.

## Introduction

On Linux and Unix-like systems, the root account has unlimited power. Sharing the root password is dangerous: every user who knows it can do anything and logs attribute actions to a shared identity. The sudo tool solves this. A user authenticates with their own password and runs a permitted command with elevated rights. Logs record who ran what.

sudo is a core privileged access control. It implements least privilege at the command level instead of the account level. A user can be allowed to restart one service without being allowed to edit arbitrary files. That is a large security improvement over handing out root.

This note covers the sudoers file format, safe editing, command aliases, run-as rules, authentication defaults, logging, and common pitfalls. It also shows how to verify a configuration. The companion lab is [[Sudo-Rules-Lab|Sudo Rules Lab]].

## How sudo Works

### The sudoers Policy

sudo reads its policy from `/etc/sudoers` and files in `/etc/sudoers.d/`. The policy answers four questions for each request:

- Who is asking? The invoking user.
- On which host? The hostname, useful for centralized policy files.
- As which user may they run? The run-as user, often root but possibly another service user.
- Which commands may they run? The command list.

A rule has the general structure:

```text
user_list host_list=(runas_list) command_list
```

Parentheses contain the run-as specification. A command list can include aliases and options.

### Authentication and Timestamp

By default, sudo asks for the invoking user's password, not the target user's password. After success, it caches a timestamp for a short period so repeated commands do not require re-entry. The `timestamp_timeout` default controls this. Reducing the timeout limits the window in which a walked-up session can be abused.

> [!note]+ sudo is not a sandbox
>
> A command allowed through sudo runs with the target user's privileges. If that command can spawn a shell or edit files, the user effectively has broad rights. Command allowlists must account for escape paths.

### The sudoers File Format

The main file is `/etc/sudoers`. Files in `/etc/sudoers.d/` are included from it. The `visudo` command locks the file, checks syntax, and only writes a valid result. Never edit sudoers directly with a text editor.

A minimal safe pattern for a lab is:

```text
# /etc/sudoers.d/lab_backup
alice ALL=(root) /usr/bin/systemctl restart backup.service
```

This allows the lab user `alice` to run exactly one command as root. The full path prevents a user from placing a similarly named executable earlier in their `PATH`.

```mermaid
flowchart TD
  A["User runs sudo command"] --> B["sudo reads sudoers policy"]
  B["sudo reads sudoers policy"] --> C{"User host command allowed"}
  C -->|"No"| D["Deny and log failure"]
  C -->|"Yes"| E["Authenticate user"]
  E["Authenticate user"] --> F{"Password correct"}
  F{"Password correct"} -->|"No"| D["Deny and log failure"]
  F -->|"Yes"| G["Run command as target user"]
  G --> H["Log the invocation"]
```

The diagram shows the decision sequence. Denials and successes are both logged. That logging is what makes sudo valuable for audit, not just for access control.

## Design Principles

### Least Privilege at Command Level

Grant the exact command, not a category. A rule using `/usr/bin/systemctl` without arguments allows managing every service. A rule with `restart backup.service` is narrower. Verify that the allowed command cannot be abused to reach a shell.

### Use Full Paths

Specify absolute paths in the command list. If a rule allows `vim` by bare name, a user may control `PATH` and run a different program. sudo also resets `PATH` by default, but full paths remain the correct habit.

### Avoid Wildcards Where Possible

Wildcards are convenient but easy to over-grant. A rule such as `/usr/bin/apt *` gives broad package management rights. Where a wildcard is needed, document why and review it.

### Separate Administrative Accounts

Use a dedicated administrative account for elevated work and a separate daily account. This is the same separation described in [[23-Privileged-Account-Separation|Privileged Account Separation]]. It makes logs meaningful and reduces exposure.

### Prefer NOPASSWD Rarely

The `NOPASSWD` tag lets a command run without a password. It is useful for non-interactive automation, such as a backup script, but dangerous for interactive users. If an attacker gains that user's session, they gain the command without any authentication step. Scope it to a single command and a service account.

## Implementation Steps

### Step 1: Inspect the Current Configuration

```bash
# Purpose: view the effective sudo rules for the current user.
# Prerequisites: sudo installed; lab host.
# Security: read-only.
sudo -l
```

Expected output lists the rules that apply to the invoking user, including run-as users and allowed commands. If the user has no rules, sudo reports that they may not run sudo. Common errors include a syntax error in sudoers, which sudo reports before evaluation.

### Step 2: Create a Scoped Rule Safely

```bash
# Purpose: create a drop-in sudoers file for a lab backup operator.
# Prerequisites: root or an existing sudo-capable admin on a lab host.
# Dependencies: visudo (part of the sudo package).
# Security: visudo validates syntax before writing.
visudo -f /etc/sudoers.d/lab_backup
```

Place this content in the editor:

```text
# Allow alice to restart only the lab backup service as root.
alice ALL=(root) /usr/bin/systemctl restart backup.service
```

Explanation: `alice` is the synthetic user, `ALL` means any host, `(root)` is the run-as user, and the command is a full path with fixed arguments. Expected result: `visudo -c` reports that the file parses. Common errors include a missing absolute path or an unknown user, which `visudo` flags.

### Step 3: Verify Syntax and Test

```bash
# Purpose: validate all sudoers files, then test the rule.
# Prerequisites: the drop-in file created above.
visudo -c
sudo -l -U alice
sudo -u root /usr/bin/systemctl restart backup.service
```

Explanation: `visudo -c` checks all sudoers files for syntax errors. `sudo -l -U alice` lists rules for that user without running a command. The final line executes the allowed command. Expected output: a syntax OK message, a rule listing, and a successful service restart. A command that is not allowed produces a denial message and a log entry. Code validation: `NOT_TESTED`.

### Step 4: Add a Command Alias

```text
# Reusable group of related commands for lab operators.
Cmnd_Alias LAB_SERVICES = /usr/bin/systemctl restart backup.service, \
                          /usr/bin/systemctl status backup.service

alice ALL=(root) LAB_SERVICES
```

Explanation: a command alias groups commands under one name. The backslash continues the line. This keeps rules readable while staying specific. Expected result: `sudo -l -U alice` shows both commands. Limitations: an alias does not reduce the need to audit escape paths in each command.

### Step 5: Configure Logging

Modern sudo logs through syslog or journald. Add defaults in a drop-in file with `visudo -f`:

```text
Defaults log_host, log_year, loglinelen=0
```

Explanation: `log_host` records the host, `log_year` includes the year in timestamps, and `loglinelen=0` prevents long command lines from being truncated. For full command input and output capture, sudo supports I/O logging through `sudo_logsrvd` or the `log_input` and `log_output` defaults. Enable this in a lab first because it can produce large logs and may capture sensitive data. Verify the exact directives against the installed sudo version.

### Step 6: Restrict Authentication Defaults

```text
Defaults timestamp_timeout=5
Defaults pwfeedback
```

Explanation: `timestamp_timeout=5` reduces the cached authentication window to five minutes. The `pwfeedback` setting shows asterisks while typing, which improves usability but may leak password length to shoulder surfers. Weigh this trade-off. Code validation: `NOT_TESTED`.

## Common Pitfalls

- Using `ALL=(ALL) ALL` for a user who needs one command. This grants full root access.
- Allowing editors such as `vi` as root. An editor can open arbitrary files and spawn a shell.
- Allowing package managers without argument restrictions. They can install or remove anything.
- Forgetting that a command with shell escape can break out. Review each allowed binary.
- Placing a rule after a broader rule that already grants access. sudo uses the last matching rule, so order matters.
- Editing `/etc/sudoers` with a regular editor and saving a broken file, which can lock out administration. Use `visudo`.

> [!important]+ Last match wins
>
> sudo applies the last matching rule. A broad rule placed after a narrow one overrides it. Keep specific rules last and verify with `sudo -l -U <user>`.

## Auditing and Monitoring

### Reviewing sudo Logs

On systemd systems, sudo events appear in the journal. The following query lists recent sudo invocations.

```bash
# Purpose: show recent sudo invocations from the journal.
# Prerequisites: systemd journal; lab host.
# Security: read-only.
journalctl -t sudo --since "today" --no-pager
```

Explanation: the `-t sudo` filter selects messages tagged sudo. Expected output is a list of invocations with user, command, and time. Common errors include an empty result if journald is not collecting sudo messages. Limitations: a system without systemd requires the syslog file instead. Code validation: `NOT_TESTED`.

### Detecting Unusual Use

Forward sudo logs to a central store. Alert on:

- A user running a command outside their normal pattern.
- Repeated denials, which may indicate enumeration.
- Use of an administrative account on a workstation.
- A `NOPASSWD` command invoked at unusual times.

### Integration with PAM

sudo uses Pluggable Authentication Modules (PAM) for authentication. This means account policies, such as locked accounts, apply. It also means sudo can be integrated with centralized authentication. See the Authentication domain notes on PAM and MFA by path, for example `Authentication/`.

## Advanced Topics

### Runas Users and Groups

A rule can run commands as a non-root user. For example, a backup operator may run as `svc_backup` rather than root:

```text
alice ALL=(svc_backup) /usr/bin/rsync
```

This limits the damage if the command has an escape path, because the resulting process has the service user's rights, not root. Prefer a dedicated run-as user when root is not required.

### Centralized sudoers

Large fleets distribute sudoers through configuration management. Keep drop-in files in `/etc/sudoers.d/` with restrictive permissions, typically root-owned and mode 0440. Validate with `visudo -c` in the pipeline before rollout.

### Time-Bounded Elevation

sudo itself does not grant time-bounded group membership, but it can be combined with just-in-time processes. A user may be added to a sudo-capable group for a short window. See [[05-Just-in-Time-Access|Just-in-Time Access]] and [[40-Temporary-Privileged-Access|Temporary Privileged Access]].

### Container and Cloud Context

In containers, sudo may be replaced by running as a non-root user with capabilities dropped. Avoid granting sudo inside a container unless required. On cloud virtual machines, prefer identity-based access and short-lived credentials where possible.

## Testing Checklist

1. Run `visudo -c` after every change.
2. Use `sudo -l -U <user>` to confirm the effective rules.
3. Test the allowed command as the target user.
4. Test a command that should be denied and confirm the denial log.
5. Check the journal for both success and failure entries.
6. Verify that drop-in files are root-owned and not writable by others.
7. Confirm that the authentication timeout matches policy.

## Common Mistakes and Misconceptions

- Believing sudo makes a user safe with full root. It does not; `ALL` grants full rights.
- Using relative paths in the command list.
- Forgetting that `NOPASSWD` removes the authentication step entirely.
- Ignoring the last-match-wins rule.
- Not logging sudo events centrally, so evidence is lost if the host is compromised.

## Relationship to Other Controls

sudo implements command-level least privilege from [[22-Least-Privilege-for-Admin|Least Privilege for Admin]] and supports separation of duties in [[23-Privileged-Account-Separation|Privileged Account Separation]]. Its logs feed [[25-Command-Auditing|Command Auditing]] and [[41-Administrative-Session-Logging|Administrative Session Logging]]. The hands-on exercise is [[Sudo-Rules-Lab|Sudo Rules Lab]]. For Windows equivalent concepts, see [[36-Windows-Privileged-Account-Management|Windows Privileged Account Management]].

## sudoers Grammar in Detail

A sudoers rule follows the pattern `user_list host_list=(runas_list) command_list`. Each list can contain names, aliases, and negation. Understanding the grammar helps you avoid accidental broad grants.

The user list identifies who may run the command. It can include individual users, groups prefixed with a percent sign, and user aliases. The host list identifies where the rule applies. On a single lab host, `ALL` is acceptable. In a fleet, use host aliases so one file can be distributed safely.

The run-as list inside parentheses identifies the target user and optionally the target group. Omitting it defaults to root. Using a dedicated service user as the run-as target limits the damage if a command has an escape path. The command list identifies allowed commands. Each entry should be a full path, optionally followed by fixed arguments.

Tags such as `NOPASSWD` and `PASSWD` modify authentication for a command. Defaults lines set global behavior, such as logging options and the timestamp timeout. Command aliases group related commands. User aliases group users. Run-as aliases group target users. Use aliases to keep rules readable, but remember that an alias is only as safe as the commands it contains.

## Escape Paths and Why Allowlists Fail

An allowlist is only as narrow as the commands it permits. Many programs can reach a shell or edit arbitrary files. An editor run as root can open any file. A package manager can install a package that runs code. An archive tool may allow shell escapes. A scripting interpreter can execute arbitrary instructions.

Before allowing a command, ask whether it can create a file at an arbitrary path, spawn a child process, or change its own behavior through arguments. If the answer is yes, the allowlist is effectively broad. Prefer commands with fixed arguments and no interactive mode. Where a powerful command is unavoidable, run it as a dedicated non-root user rather than root.

Also consider environment variables. sudo resets some variables by default, but rules can be configured to preserve them. A preserved variable may change how a program behaves. Keep the default environment reset unless you have a specific need to preserve a variable.

## I/O Logging Deep Dive

Standard sudo logs record the command that was requested. They do not record what the command printed or what the user typed into it. Input and output logging closes that gap. When enabled, sudo captures the session input and output and stores it for later review. This is valuable for investigating what an administrator actually did.

I/O logging has costs. Recordings can be large. They may contain secrets typed at a prompt or displayed by a command. Store them with restricted access and a defined retention period. Test in a lab because some interactive programs behave differently when their input and output are captured.

sudo supports a log server for centralized I/O logging. Verify the exact configuration directives against the installed sudo version, because options differ between releases. Start with a small lab deployment and confirm that logs arrive before enabling it widely.

## Centralized Management at Scale

A fleet should not rely on hand-edited files. Keep sudoers drop-ins in configuration management and distribute them with a pipeline that validates syntax before rollout. Use `visudo -c` in the pipeline and fail the build on any error.

Organize drop-ins by role rather than by user. A file for backup operators contains the rules that all backup operators need. When a person joins or leaves the team, change group membership rather than editing sudoers. This reduces drift and makes reviews easier.

Audit the distributed files on each host. A local administrator with root rights could modify a drop-in file. A configuration management agent can report drift. Alert on any difference between the expected and actual file.

## Worked Example: A Three-Tier Rule Set

Consider a lab with three roles. A backup operator may restart one service. A log reviewer may read specific log files. A network operator may restart one network service. A naive configuration gives all three roles full root. A scoped configuration uses three drop-in files.

The backup file allows two exact `systemctl` commands with fixed arguments. The log file allows a read of specific paths with a dedicated run-as user that has read access only. The network file allows a single restart command. Each file is root-owned and mode 0440. Each rule uses full paths. No rule uses `NOPASSWD`.

After rollout, `sudo -l -U <user>` confirms each user sees only their intended commands. The journal shows invocations attributed to the individual user. A denied command produces a log entry. This pattern implements least privilege from [[22-Least-Privilege-for-Admin|Least Privilege for Admin]] in a way that is both auditable and maintainable.

## Verification Checklist Expanded

Use this checklist after every sudoers change:

1. Run `visudo -c` and confirm all files parse.
2. List effective rules for affected users with `sudo -l -U`.
3. Run each allowed command once and confirm success.
4. Try one command that should be denied and confirm the denial.
5. Check the journal or syslog for success and denial entries.
6. Confirm drop-in file ownership and permissions.
7. Confirm that no rule grants `ALL` where a narrow command would work.
8. Check that no `NOPASSWD` rule applies to an interactive user.
9. Confirm that configuration management reports no drift.
10. Record the change in the audit log with an approver.

## Extended Scenarios

Consider a host where a backup script must run as a service user rather than root. The naive rule allows the script as root with `NOPASSWD`. A better rule creates a dedicated run-as user that owns only the backup destination, and allows the script to run as that user with a fixed argument. Even if the script has a flaw, the resulting process cannot edit system files. This is the principle of a narrow run-as target from the earlier discussion.

Consider a fleet where administrators manage hosts in two regions. Instead of `ALL` in the host list, use host aliases that group hosts by region. A rule for the eastern region then applies only there. If a file is copied to a host in the western region by mistake, it grants nothing. This is a simple way to limit the damage of configuration drift.

Consider an incident where an administrator's account is compromised. Because sudo logs name the invoking user, investigators can see exactly which elevated commands ran. If I/O logging was enabled, they can also see what the commands printed. If logs were only local, the attacker may have deleted them. This is why forwarding matters as much as collection.

Consider a rule that allows a package manager. Even with fixed arguments, a package manager can install a package that includes scripts. The allowlist is not as narrow as it looks. Prefer a configuration management agent that pulls signed definitions, and allow only the agent to run with elevation.

For each of these scenarios, write the rule in the lab and inspect it with `sudo -l -U`. Try to find an escape path before an attacker does. If you find one, narrow the rule. This habit is more valuable than memorizing flags.


## Final Review Points

The sudoers file is a security policy written in a small language. Treat it with the same care as any other policy: validate before saving, review on change, and verify the effective result rather than the source text. The `visudo` command exists because a syntax error can remove all administrative access, which is a real operational risk.

Three rules cover most of the safe use of sudo. Use full paths so the command cannot be substituted. Use fixed arguments so the command cannot be redirected. Use a narrow run-as identity so an escape path does not lead to root. If you cannot satisfy all three, document why and add compensating logging.

Logging is what turns elevation into accountability. Without it, an administrator's actions are indistinguishable from a service's actions. Forward sudo events to a central store and alert on denials as well as successes. Denials often show someone learning the boundaries of their access.

Practice in the lab before changing a real host. Create a rule, list the effective rights, run an allowed command, try a denied command, and read both log entries. Record what you observe. This short cycle builds confidence faster than reading flags alone.


## Summary

sudo grants narrow, command-level elevation with authentication and logging. Use `visudo` to edit safely, specify full paths, avoid broad wildcards, prefer dedicated run-as users, and keep `NOPASSWD` tightly scoped. Verify with `sudo -l` and `visudo -c`, and forward logs to a central store so elevated actions are auditable.

## References

- [sudo project: sudoers manual](https://www.sudo.ws/docs/man/sudoers.man/) — sudo project. Accessed 2026-11-27.
- [sudo project: visudo manual](https://www.sudo.ws/docs/man/visudo.man/) — sudo project. Accessed 2026-11-27.
- [Linux man-pages: sudo(8)](https://man7.org/linux/man-pages/man8/sudo.8.html) — Linux man-pages project. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5: Access Control family](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — NIST. Accessed 2026-11-27.
- [Red Hat: Configuring sudo](https://docs.redhat.com/) — Red Hat. Accessed 2026-11-27.
- [Ubuntu documentation: Sudoers](https://help.ubuntu.com/community/Sudoers) — Ubuntu. Accessed 2026-11-27.
