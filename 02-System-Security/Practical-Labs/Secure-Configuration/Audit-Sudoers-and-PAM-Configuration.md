---
title: "Audit Sudoers and PAM Configuration"
aliases:
  - Sudoers and PAM Audit
  - Privilege and Authentication Review
tags:
  - system-security
  - secure-configuration
  - lab
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Audit Sudoers and PAM Configuration

> [!info]+ Key idea
>
> sudo decides who may gain elevated privileges, and PAM decides how users prove who they are. Auditing both answers two questions at once: who can become root, and how hard is it to authenticate. This lab reads the effective rules, finds over-permissive entries, and verifies every change.

> [!warning]+ Authorisation boundary
>
> Work only on owned virtual machines on an internal or host-only network. Never scan public IP addresses and never modify a system without written authorisation. All addresses and credentials here are private lab values.

## Lab Title

Audit Sudoers and PAM Configuration — reviewing privilege escalation and authentication policy on an owned Ubuntu 24.04 LTS virtual machine.

## Objective

By the end of this lab you will be able to:

1. List which users may run which commands as root with `sudo -l`.
2. Read `/etc/sudoers` and `/etc/sudoers.d/` safely using `visudo`.
3. Detect risky rules such as `NOPASSWD`, broad wildcards, and `ALL` grants.
4. Explain the four PAM management groups and the common control flags.
5. Inspect password-aging and lockout policy with `chage` and PAM files.
6. Apply a minimal hardening change and verify it without locking yourself out.

This lab applies the ideas in [[User-and-Group-Configuration]], [[Authentication-Configuration]], [[Password-Policies]], and [[Account-Lockout-Policies]].

## Difficulty Level

Intermediate. The logic of sudoers and PAM is more subtle than a single config file. Beginners should work slowly and keep a root console open. Every directive is explained before it is used.

## Required Knowledge

Review these notes first:

- [[Privilege-Reduction]] — why elevated privileges should be narrow and temporary.
- [[User-and-Group-Configuration]] — how accounts and groups are represented.
- [[Authentication-Configuration]] — what an authentication stack does.
- [[Password-Policies]] and [[Account-Lockout-Policies]] — aging and lockout controls.
- [[Principle-of-Least-Privilege]] — the decision rule behind every sudoers entry.

## Required Tools

- An owned Ubuntu 24.04 LTS VM with a host-only or internal adapter.
- A non-root account `labuser` with dummy password `P@ssw0rd-Lab-Only`.
- `sudo`, `visudo`, `chage`, `grep`, `cp`, and a VM console.
- Optional: the `pamtester` utility for testing a PAM stack in a lab.
- A VM snapshot taken before the lab.

## Lab Environment

| Role | Hostname | Address | Operating system |
|---|---|---|---|
| Target VM | `lab-auth` | `192.168.56.21` | Ubuntu 24.04 LTS |
| Network | — | `192.168.56.0/24` | Host-only, no bridge |

All work happens on `lab-auth`. You connect from the control VM at `192.168.56.10` or use the VM console. The network is host-only, so no experiment reaches a real machine.

## Network and System Architecture

```mermaid
flowchart TD
    A["labuser asks for sudo"] --> B["sudo reads /etc/sudoers and drop-ins"]
    B --> C{"Rule permits command?"}
    C -->|"No"| D["Access denied and event logged"]
    C -->|"Yes"| E["PAM auth stack checks identity"]
    E --> F{"Credentials valid and account unlocked?"}
    F -->|"No"| D
    F -->|"Yes"| G["Command runs with elevated privileges"]
```

The diagram shows the two distinct gates. sudoers answers an authorisation question: is this user allowed to run this command? PAM answers an authentication question: is the user really who they claim, and is the account in good standing? Both must pass. Understanding the separation prevents the common mistake of "fixing" a PAM problem by loosening sudoers.

## Safety Requirements

> [!warning]+ Isolate and snapshot first
>
> Use an isolated VM on a host-only or internal network. Take a snapshot before every configuration change. Do not use production systems.

Rules specific to this lab:

- Never scan public IP addresses or unauthorised systems.
- Keep a root shell open in the VM console before editing sudoers. If `visudo` saves an invalid file, that shell is your recovery path.
- Always edit sudoers with `visudo`, which checks syntax before saving. Never use a plain editor on the live file.
- Make a dated backup of every PAM file you change.
- Do not add `NOPASSWD` to any rule during this lab; you are auditing for it, not creating it.

## Initial System State

The VM is a fresh Ubuntu 24.04 LTS install. `labuser` belongs to the `sudo` group, which grants broad privileges through the packaged rule `%sudo ALL=(ALL:ALL) ALL`. There is one intentionally lab-only drop-in file, `/etc/sudoers.d/90-lab-nopasswd`, containing a permissive rule for a dummy account. The PAM files are at packaged defaults and `chage -l labuser` shows a password that never expires. A snapshot `before-sudoers-pam-audit` exists.

## Step-by-Step Procedure

1. Open a root console session and confirm snapshot availability.
2. Inventory current privileges with `sudo -l` as `labuser` and `sudo -l -U labuser` as root.
3. Read the main sudoers file and enumerate drop-in files with `visudo -c` and directory listing.
4. Flag risky rules: `NOPASSWD`, wildcards, `ALL`, and rules applying to groups that are too broad.
5. Read the PAM configuration files and identify which management groups they use.
6. Inspect password aging and lockout settings.
7. Apply one minimal hardening change with backup and syntax validation.
8. Verify with `visudo -c`, `sudo -l`, `chage -l`, and a test command.
9. Clean up and restore the snapshot if anything is inconsistent.

## Commands and Scripts

List effective privileges. As `labuser`, `sudo -l` shows what sudo believes you may run and prompts for the password:

```bash
# Run on lab-auth as labuser
sudo -l
```

As root, `-U` names another user, and `-l` lists their privileges without assuming their identity. This is useful for an audit:

```bash
sudo -l -U labuser
```

Validate all sudoers files. `visudo -c` parses the main file and every drop-in and reports syntax errors with file and line number. This must pass before and after edits:

```bash
sudo visudo -c
```

Enumerate drop-ins. `ls -l` shows ownership and permissions, which matter because sudo ignores files with unsafe permissions:

```bash
sudo ls -l /etc/sudoers.d/
```

Edit a rule safely. `visudo -f` targets a specific file with syntax checking. Never open it with `nano` directly:

```bash
sudo visudo -f /etc/sudoers.d/90-lab-nopasswd
```

Inspect PAM. The `auth` group checks identity, `account` checks account status, `session` sets up the environment, and `password` handles credential updates. `grep -v` hides comments and blank lines so the active rules are visible:

```bash
grep -vE '^\s*(#|$)' /etc/pam.d/common-auth /etc/pam.d/common-password
```

Check aging. `chage -l` prints password expiry and lock dates for an account:

```bash
sudo chage -l labuser
```

## Expected Output

Illustrative output from Ubuntu 24.04 LTS:

```text
# Example output on Ubuntu 24.04 (illustrative)
$ sudo visudo -c
/etc/sudoers: parsed OK
/etc/sudoers.d/90-lab-nopasswd: parsed OK

$ sudo -l -U labuser
User labuser may run the following commands on lab-auth:
    (ALL : ALL) ALL
    (ALL) NOPASSWD: /usr/bin/apt

$ sudo chage -l labuser
Last password change                                    : Nov 23, 2026
Password expires                                        : never
Account expires                                         : never
```

The `NOPASSWD: /usr/bin/apt` line is the finding: a user can run the package manager as root without a password, which can be abused to gain a shell or replace system files.

## Technical Explanation

sudoers rules follow the shape `who host=(runas) commands`. The packaged `%sudo ALL=(ALL:ALL) ALL` means members of the sudo group may run any command as any user on any host. That is acceptable for a single-user lab but too broad for a shared system. A drop-in such as `labuser ALL=(root) /usr/bin/systemctl status ssh` grants only one command, which is the pattern that [[Principle-of-Least-Privilege]] recommends.

`NOPASSWD` is dangerous because it removes the authentication gate: anyone who gains control of that user's session instantly has root for the listed commands. Wildcards such as `/usr/bin/*` are risky because they may include future binaries. Editor and package-manager commands are especially sensitive because they can spawn a shell or rewrite files.

PAM works as a stack of modules grouped by management type. Each module returns success or failure, and the control flag decides how that result affects the final decision. `required` failures still cause denial but let later modules run; `requisite` fails immediately; `sufficient` success can grant the group if no `required` module failed; `optional` rarely decides the outcome. Modules such as `pam_unix.so` check local passwords, `pam_pwquality.so` enforces password strength, and `pam_faillock.so` locks accounts after repeated failures. On Ubuntu, the `common-*` files are included by service files under `/etc/pam.d/`, so editing them affects many services at once.

Password aging comes from `/etc/login.defs` defaults and per-account values set by `chage`. An account whose password never expires is easier to attack with credential reuse over time; that policy lives in [[Password-Policies]].

## Verification Procedure

1. Run `sudo visudo -c` and require `parsed OK` for every file.
2. Re-run `sudo -l -U labuser` and confirm the risky `NOPASSWD` entry is gone after the fix.
3. Run `sudo chage -l labuser` and confirm an expiry date is set if you changed aging.
4. From a fresh session, run `sudo -k` to clear cached credentials, then `sudo -n true`; it should fail if a password is required, proving the gate is active.
5. Review the root console for errors and save all outputs.

## Common Errors

- Editing `/etc/sudoers` with a normal editor and saving a broken file, which can block all future sudo use.
- Running `visudo -c` without `sudo` and missing permission errors on protected files.
- Assuming a `%sudo` rule is harmless because it is packaged; on a multi-user VM it is broad.
- Changing `/etc/pam.d/common-auth` without a backup, affecting every service that includes it.
- Forgetting that sudo caches credentials for a short time, so a test appears to succeed without a password.

## Troubleshooting

If `visudo -c` reports an error, open the named file at the named line with `visudo -f` and correct it before doing anything else. If sudo stops working entirely, use the already-open root console to restore the backup copy. If a PAM change causes login failures, boot into recovery mode or use the VM console, restore the backed-up PAM file, and reboot. If `sudo -l` output looks stale, run `sudo -k` to clear the credential cache and re-authenticate. Check that drop-in files are owned by root and mode `0440`; sudo ignores files with looser permissions.

## Security Observations

Privilege and authentication are two halves of the same boundary. A perfect sudoers file cannot compensate for weak passwords, and strong passwords do not help if a `NOPASSWD` rule lets any process escalate. The audit habit to take away is to list effective privileges, not just read files, because drop-ins and group membership change the result. A scanner later in this module may report missing password aging as a finding; this lab shows how to confirm it manually. Keep notes on each rule you changed so the remediation report in [[Vulnerability-Reporting]] has evidence.

## Cleanup Procedure

1. Restore any modified sudoers or PAM file from its dated backup with `sudo cp`.
2. Run `sudo visudo -c` and confirm all files parse.
3. Run `sudo -l -U labuser` and confirm the state matches the pre-lab snapshot.
4. Remove temporary output files from the home directory.
5. If the VM behaves unexpectedly, revert to `before-sudoers-pam-audit`.

## Questions

1. What is the difference between what sudoers authorises and what PAM authenticates?
2. Why is `NOPASSWD` on a package manager more dangerous than on a status-only command?
3. Explain how a `sufficient` control flag differs from `required` in a PAM stack.
4. Why must you use `visudo` rather than a normal editor?
5. How would you prove that a password is again required after a change?

## References

- [sudoers manual](https://www.sudo.ws/docs/man/sudoers.man/) — sudo project, current manual. Accessed 2026-11-23.
- [visudo manual](https://www.sudo.ws/docs/man/visudo.man/) — sudo project, current manual. Accessed 2026-11-23.
- [The Linux-PAM System Administrators' Guide](https://linux-pam.org/Linux-PAM-html/Linux-PAM_SAG.html) — Linux-PAM project, current. Accessed 2026-11-23.
- [chage manual page](https://man7.org/linux/man-pages/man1/chage.1.html) — Linux man-pages project, current. Accessed 2026-11-23.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security, current. Accessed 2026-11-23.
