---
title: Audit Sudo Privileges
aliases:
  - Sudoers Audit
  - Privilege Escalation Review Linux
  - Sudo Configuration Check
tags:
  - system-security
  - linux-hardening
  - privilege
  - lab
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Audit Sudo Privileges

> [!info]+ Key idea
>
> sudo lets an ordinary user run commands as root, so a careless rule can effectively hand out administrator power. This lab teaches you to read sudoers rules, find overly broad or password-free grants, validate syntax safely, and apply least privilege.

## Lab Title

Audit sudo Privileges and Sudoers Rules on an Isolated Ubuntu Virtual Machine.

## Objective

By the end of this lab you will be able to list which users can use sudo, explain the structure of a sudoers rule, find dangerous grants such as unrestricted `ALL=(ALL) ALL` and `NOPASSWD`, check the permissions on sudoers files, validate configuration with `visudo -c`, replace one broad rule with a narrower command-specific rule, and verify the result without locking yourself out of sudo.

## Difficulty Level

Intermediate. Editing sudoers is sensitive: a syntax error can prevent privilege escalation, so validation and a recovery path are mandatory.

## Required Knowledge

sudo is a utility that lets a permitted user run a command as another user, usually root, after authentication. The policy lives in `/etc/sudoers` and files under `/etc/sudoers.d/`. A rule such as `labuser ALL=(ALL) ALL` means user `labuser` may run any command on any host as any user. `NOPASSWD` removes the password prompt, and `ALL` as the command list grants complete power. Least privilege means granting only the specific command a role needs, not everything. Read [[Privilege-Reduction]] and [[Principle-of-Least-Privilege]] for the principles, and [[Service-Management]] for the wider context of privileged operations.

## Required Tools

- VirtualBox or VMware Workstation Player.
- An Ubuntu 24.04 LTS VM on a host-only network, snapshot named `pre-sudo-audit`.
- A terminal with `sudo`, `visudo`, `getent`, and `stat`.
- The dummy account `labuser` with password `Lab-Only-Password-123`.
- A second admin-capable session or the hypervisor console for recovery.

## Lab Environment

Work inside one isolated Ubuntu VM on `192.168.56.0/24`. Use only dummy accounts and passwords. Take the snapshot before editing any sudoers file. Keep an existing root or sudo-enabled session open while testing so a mistake does not leave you unable to elevate.

## Network and System Architecture

The diagram shows the sudo decision path. The sudoers files define policy, and the PAM stack performs authentication before sudo runs the requested command as root.

```mermaid
flowchart TD
    USER["labuser requests sudo command"]
    SUDO["sudo reads /etc/sudoers and /etc/sudoers.d"]
    POLICY{"Rule matches and allows?"}
    AUTH["PAM authentication: dummy password"]
    EXEC["Command runs as root"]
    DENY["Request denied and logged"]
    CONSOLE["Root console session (recovery)"]
    SNAP["Snapshot: pre-sudo-audit"]
    USER --> SUDO
    SUDO --> POLICY
    POLICY -- "yes" --> AUTH
    AUTH -- "success" --> EXEC
    POLICY -- "no" --> DENY
    CONSOLE --- SUDO
    EXEC --- SNAP
```

The console link is the recovery route if a bad edit blocks sudo. The snapshot is the guaranteed restore point.

## Safety Requirements

> [!warning]+ Editing sudoers can lock out privilege escalation
>
> Always edit sudoers with `visudo`, which checks syntax before saving. Keep a root session or the hypervisor console open, and validate with `visudo -c` after every change. If sudo stops working, use the console to fix the file or restore the `pre-sudo-audit` snapshot. Never test sudo edits on a production host or a system you do not own.

Use only the isolated VM and dummy credentials. Do not grant `NOPASSWD` to any real account, and do not leave broad test rules in place after the lab.

## Initial System State

Confirm sudo works and record the initial policy:

```bash
sudo -v
sudo -l
sudo visudo -c
```

`sudo -v` refreshes your credentials without running a command and confirms sudo works. `sudo -l` lists the rules that apply to you. `visudo -c` checks all sudoers files for syntax errors. All require `sudo` or root; the first may prompt for the dummy password. Verification: `visudo -c` should report that the parsed files are OK.

## Step-by-Step Procedure

1. List the accounts in the sudo group and identify who can elevate.
2. Use `sudo -l` and `sudo -l -U <user>` to inspect effective rules for specific accounts.
3. Search all sudoers files for broad grants and `NOPASSWD` entries.
4. Check file ownership and modes of the sudoers configuration files.
5. Create a practice rule in a separate file under `/etc/sudoers.d/` using `visudo -f`.
6. Validate syntax and test the rule from the target account.
7. Narrow the broad practice rule to a single allowed command and retest.
8. Verify that disallowed commands are still refused.
9. Remove the practice file and restore the original state.

## Commands and Scripts

```bash
# Purpose: find who is in privileged groups and list sudo rules.
getent group sudo
sudo -l -U labuser
sudo -l -U root
```

`getent group sudo` lists members of the sudo group. `sudo -l -U labuser` shows the rules that apply to that user; `-U` selects the target user and requires root or sudo. This is the quickest way to answer "who can become root?".

```bash
# Purpose: search all sudoers sources for broad or password-free grants.
sudo grep -RnE 'NOPASSWD|\(ALL[[:space:]]*\)|ALL=\(ALL:ALL\)[[:space:]]+ALL' /etc/sudoers /etc/sudoers.d/
```

`-R` searches directories recursively and `-n` shows line numbers. The extended regular expression (`-E`) looks for `NOPASSWD`, `(ALL)` run-as specifications, and full unrestricted grants. Any hit is a candidate finding to review, not automatically a mistake, because some service roles legitimately need broad rights.

```bash
# Purpose: check that sudoers files are owned by root and not writable by others.
sudo stat -c '%a %U:%G %n' /etc/sudoers /etc/sudoers.d
sudo ls -la /etc/sudoers.d
```

`stat` prints numeric mode, owner, and name. Sudoers files should be owned by `root:root` and typically have mode `440` or `600`; a world-writable sudoers file is critical because any user could grant themselves root. `ls -la` reveals unexpected extra files in the drop-in directory.

```bash
# Purpose: create a practice sudoers drop-in safely.
sudo visudo -f /etc/sudoers.d/lab-practice
```

`visudo -f` edits a specific file and validates syntax before saving. Add this deliberately broad line, then save:

```text
labuser ALL=(ALL) NOPASSWD: ALL
```

This grants `labuser` any command as any user with no password, which is a finding you will detect and then narrow. Because this is an isolated lab with a dummy account, the change is safe here. If `visudo` reports a syntax error, fix the line before saving.

```bash
# Purpose: validate syntax and confirm the broad grant is visible.
sudo visudo -c
sudo grep -Rn 'lab-practice\|NOPASSWD' /etc/sudoers.d/
sudo -l -U labuser
```

`visudo -c` must report all parsed files OK. The grep confirms the new line exists, and `sudo -l -U labuser` shows the effective grant, including the `NOPASSWD` flag. This is your "before" evidence.

```bash
# Purpose: replace the broad rule with a least-privilege rule.
sudo visudo -f /etc/sudoers.d/lab-practice
```

Replace the line with a command-specific grant:

```text
labuser ALL=(root) /usr/bin/systemctl status ssh
```

This permits only that single command as root, still without a password for the practice. In a real environment you would usually require a password; `NOPASSWD` here is only to make the test easy to observe. Save and then validate again with `sudo visudo -c`.

```bash
# Purpose: verify the narrowed rule works and other commands are refused.
sudo -u labuser sudo -n /usr/bin/systemctl status ssh
sudo -u labuser sudo -n /usr/bin/apt update
```

The first command should succeed because it matches the allowed rule; `-n` makes sudo non-interactive so it fails rather than prompting. The second should be refused because `apt` is not in the allow list. Both are run through `sudo -u labuser` so you test from the target account's perspective.

## Expected Output

Before the change, `sudo -l -U labuser` shows `(ALL) NOPASSWD: ALL`. After narrowing, it shows only `(root) /usr/bin/systemctl status ssh`, possibly with `NOPASSWD`. The allowed command succeeds, and `apt update` is denied with a message that the command is not permitted. `visudo -c` reports OK after every edit. These descriptions are expected behavior; exact wording differs across sudo versions, so use the results from your own VM as evidence.

## Technical Explanation

sudo separates policy from authentication. The sudoers files describe who may run what, while PAM (Pluggable Authentication Modules) handles proving identity, usually with a password. A sudoers rule has the form `who host=(runas) commands`. The `who` field is a user or group, `host` is usually `ALL` on a standalone machine, `(runas)` lists the identities the command may run as, and `commands` lists the permitted programs. Reading this structure turns a confusing line into a precise statement of power.

A grant of `ALL=(ALL) ALL` is effectively root equivalence because the user can run any program as root and therefore bypass every other permission control. `NOPASSWD` removes the re-authentication prompt, so the grant becomes silently available to anyone who controls that account or can inject commands into its session. This is why audits focus on these two patterns. Narrowing to a specific absolute path limits the grant to one program, and listing full paths prevents a user from exploiting the `PATH` environment variable to run a different program with the same name.

Drop-in files under `/etc/sudoers.d/` are the recommended way to manage custom rules because they are easier to review and remove than edits to the main file. Using `visudo -f` is essential: it writes a temporary file, validates it, and only then installs it, so a syntax error cannot leave the system with no usable sudo policy. File permissions matter too, because sudo will ignore or warn about sudoers files that are writable by non-root users. This lab operationalises [[Privilege-Reduction]] and supports the review practices in [[Configuration-Auditing]].

## Verification Procedure

Confirm the final policy and that sudo still functions for your admin account:

```bash
sudo visudo -c
sudo -l -U labuser
sudo -n true
```

`visudo -c` must report OK. `sudo -l -U labuser` must show only the narrowed command. `sudo -n true` confirms your own sudo still works without interaction; if it fails, use the console recovery path before continuing. Also check file ownership with `sudo stat -c '%a %U:%G %n' /etc/sudoers.d/lab-practice`, which should be root-owned and not world-writable.

## Common Errors

- Editing `/etc/sudoers` directly with a normal editor and saving a syntax error, breaking sudo.
- Leaving `NOPASSWD: ALL` in place after the lab, which defeats the purpose of the exercise.
- Using relative command names instead of absolute paths, allowing PATH manipulation.
- Forgetting that `sudo -l -U` requires root privileges itself.
- Assuming a group listing is the full story; explicit sudoers rules can grant rights without group membership.

## Troubleshooting

If sudo stops working, open the hypervisor console, sign in as root, and run `visudo -c` to locate the syntax error, then correct or delete the offending file with `rm /etc/sudoers.d/lab-practice`. If you cannot gain root at all, restore the `pre-sudo-audit` snapshot from the hypervisor menu. If the narrowed command is refused, check that the path in the rule exactly matches `/usr/bin/systemctl` and that no typo exists. If a rule seems ignored, check the file name under `/etc/sudoers.d/` for invalid characters such as dots, which sudo skips.

## Security Observations

Sudo is a concentration point for privilege, so its policy deserves the same scrutiny as any administrative control. Broad grants are convenient but erase accountability because many people can perform the same powerful actions. Narrow, command-specific grants support least privilege and make logs more meaningful because each allowed action is explicit. The trade-off is administrative overhead: fine-grained rules need maintenance as roles change. For that reason many organisations combine group-based sudo rules with periodic audits and configuration management, themes covered in [[Configuration-Drift]] and [[System-Hardening-Automation]]. Remember that sudo controls elevation, not initial access; strong authentication and account hygiene remain necessary.

## Cleanup Procedure

Remove the practice rule and verify the original state:

```bash
sudo rm -f /etc/sudoers.d/lab-practice
sudo visudo -c
sudo -l -U labuser
```

`visudo -c` must still report OK, and `sudo -l -U labuser` should no longer show the practice grant. Then shut down the VM and restore the `pre-sudo-audit` snapshot to remove all lab state. Do not leave custom sudoers files behind, because future labs would inherit the altered policy.

## Questions

1. What does each field of `labuser ALL=(root) /usr/bin/systemctl status ssh` mean?
2. Why is `NOPASSWD: ALL` considered a serious finding?
3. How does `visudo` protect you from syntax errors?
4. Why should command names in sudoers be absolute paths?
5. What is the recovery path if a bad sudoers edit blocks sudo?

## References

- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security. Accessed 2026-11-23.
- [sudoers manual](https://www.sudo.ws/docs/man/sudoers.man/) — sudo project. Accessed 2026-11-23.
- [visudo(8) — Linux manual page](https://man7.org/linux/man-pages/man8/visudo.8.html) — Linux man-pages project. Accessed 2026-11-23.
- [Ubuntu Server Documentation](https://documentation.ubuntu.com/server/) — Canonical. Accessed 2026-11-23.
- [NIST SP 800-53 Rev. 5: Security and Privacy Controls](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST, 2020, updated 2022. Accessed 2026-11-23.
- [NIST SP 800-123: Guide to General Server Security](https://doi.org/10.6028/NIST.SP.800-123) — NIST, 2008. Accessed 2026-11-23.
