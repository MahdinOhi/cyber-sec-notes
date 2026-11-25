---
title: SSH Hardening Lab
aliases:
  - SSH Hardening Lab
  - sshd Configuration Review Lab
tags:
  - operating-system-security
  - linux-security
  - ssh
  - lab
type: lab
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# SSH Hardening Lab

> [!info]+ Key idea
>
> SSH is a common remote access path and a frequent attack target. This lab shows how to review and tighten `sshd` settings in a disposable VM while keeping a safe console path, and how to verify each change before it takes effect.

## Title and Objective

This lab is called SSH Hardening Lab. The objective is to understand the security-relevant options in `/etc/ssh/sshd_config` and to apply conservative settings in an isolated Ubuntu virtual machine. You will test the configuration, disable risky options, restrict authentication, verify the running server, and keep a rollback path open at all times.

The theory behind this lab is in [[SSH-Security-OS]] and [[PAM-Authentication-OS]]. It relates to [[Linux-Hardening-Lab]].

## Difficulty

Intermediate. You should understand basic networking and the SSH client.

## Learning Outcomes

After you finish this lab you can:

1. Explain why SSH needs hardening and what a default configuration permits.
2. Test a configuration file with `sshd -t` before reloading.
3. Disable root login, password authentication, and empty passwords safely.
4. Restrict SSH to a dedicated group and verify the effect.
5. Reload the service and confirm the effective settings with `sshd -T`.

## Prerequisites

- An Ubuntu 24.04 LTS virtual machine named `ssh-vm` with a snapshot named `ssh-clean`.
- OpenSSH server installed: `sudo apt install openssh-server`.
- Console access to the VM, either through the hypervisor or a local terminal.
- The concept note [[SSH-Security-OS]].

## Required Tools

- One Ubuntu 24.04 LTS virtual machine, `ssh-vm`.
- The `openssh-server` and `openssh-client` packages.
- A second VM or the host loopback interface for local client tests, used only with private addresses.
- `sshd -t`, `sshd -T`, and `systemctl`.
- Hypervisor snapshot support.

## Lab Environment

You work on one VM that runs the SSH server. You can test the client from the same VM using the loopback address `127.0.0.1`, which needs no network. Take the `ssh-clean` snapshot before any configuration change. Keep a console session open throughout so a bad setting cannot strand you.

The diagram shows the safe order for each change.

```mermaid
flowchart TD
    A["Edit sshd_config"] --> B["Test with sshd -t"]
    B --> C["Check effective settings with sshd -T"]
    C --> D["Reload the service"]
    D --> E["Test from a client"]
    E --> F["Keep console open for rollback"]
```

Testing before reload is what prevents a syntax error from stopping the server.

## Initial Configuration

Install the server, save the baseline, and confirm it is running.

```bash
# Purpose: install and start the SSH server in the VM.
sudo apt update
sudo apt install -y openssh-server
sudo systemctl status ssh --no-pager

# Purpose: save the original configuration and show key settings.
sudo cp /etc/ssh/sshd_config ~/sshd_config-baseline
sudo sshd -T | grep -E 'permitrootlogin|passwordauthentication|permitemptypasswords|port'
```

`systemctl status ssh` shows whether the service is active. `sshd -T` prints the effective configuration after all includes are applied, which is more reliable than reading the file alone. These steps need `sudo` for installation and for reading some settings.

If the service is not active, start it with `sudo systemctl start ssh`. If `sshd -T` reports an error, fix the existing configuration before continuing.

## Safety Requirements

> [!warning]+ Keep a console path open
>
> Keep the VM console open for the entire lab. Validate every change with `sshd -t` before reloading. Never close the current SSH session until you have confirmed a new login works. Work only in `ssh-vm`; never change SSH settings on the host or a production server. Take the `ssh-clean` snapshot before the first edit.

- Do not change the port unless you update the client test and keep the console open.
- Do not disable all authentication methods at once.
- Use only the test account created in the VM.
- Restore the snapshot if you lose access instead of experimenting from the host.

## Step-by-Step Procedure

1. Install the server and save the baseline as shown above.
2. Record the effective settings with `sshd -T` and keep the output.
3. Create a test group `sshusers` and add your lab account to it.
4. Edit `/etc/ssh/sshd_config` to set `PermitRootLogin no`, `PasswordAuthentication no`, `PermitEmptyPasswords no`, and `AllowGroups sshusers`.
5. Test the file with `sudo sshd -t` and view the result with `sshd -T`.
6. Reload the service with `sudo systemctl reload ssh`.
7. Verify the effective settings changed with `sshd -T`.
8. Test a connection from the loopback client with a key, and confirm password login is refused.
9. Confirm that an account not in `sshusers` cannot log in.
10. Restore the baseline file and reload, then restore the snapshot.

## Commands and Scripts

| Command | Purpose | Key options | Privileges | Expected output and errors |
|---|---|---|---|---|
| `sudo sshd -t` | Test the configuration syntax | `-t` test mode | root | No output on success; a line describing the error otherwise |
| `sudo sshd -T` | Print the effective configuration | `-T` extended test mode | root for full output | Lines such as `permitrootlogin no` |
| `sudo systemctl reload ssh` | Reload configuration without dropping sessions | `reload` sends a reload signal | root | No output; `Job failed` if the config is invalid |
| `sudo groupadd sshusers` | Create the allowed group | None | root | No output; `group already exists` if repeated |
| `sudo usermod -aG sshusers labuser` | Add the lab account to the group | `-aG` appends groups | root | No output |
| `ssh -o PreferredAuthentications=password localhost` | Force a password attempt | `-o` sets a client option | User | Permission denied when password auth is off |
| `ssh -i ~/.ssh/labkey localhost` | Connect with a key | `-i` selects the private key | User | A shell prompt, or a host key warning on first use |
| `grep -E 'PermitRootLogin|PasswordAuthentication' /etc/ssh/sshd_config` | Review specific directives | `-E` extended regex | User | Matching lines with values |

A minimal override file can be placed in `/etc/ssh/sshd_config.d/99-lab-hardening.conf` instead of editing the main file. This is easier to remove.

```text
# Authorized lab use only, inside ssh-vm.
PermitRootLogin no
PasswordAuthentication no
PermitEmptyPasswords no
AllowGroups sshusers
```

Create the file with `sudo nano`, then run `sudo sshd -t` and `sudo sshd -T | grep -E 'permitrootlogin|passwordauthentication|allowgroups'`. If your distribution reads drop-in files before the main file, the first value found wins, so verify with `sshd -T` rather than assuming.

## Expected Output

Illustrative `sshd -T` excerpt after hardening:

```text
permitrootlogin no
passwordauthentication no
permitemptypasswords no
allowgroups sshusers
port 22
```

Illustrative result of a forced password attempt:

```text
labuser@localhost: Permission denied (publickey).
```

Illustrative `sshd -t` success is no output. Illustrative failure:

```text
/etc/ssh/sshd_config.d/99-lab-hardening.conf: line 4: Bad configuration option: AllowGroup
```

The last line shows why testing before reload matters. All values are illustrative and depend on your VM.

## Technical Explanation

The SSH daemon reads `/etc/ssh/sshd_config` and any files included from it. The effective configuration is the first value found for each directive, so drop-in files can override or be overridden depending on their order. `sshd -t` parses the files and reports syntax errors. `sshd -T` prints the resolved values, including defaults, which is the correct way to confirm what the server will actually do.

`PermitRootLogin no` prevents direct root logins. Administrators sign in as a normal user and elevate with sudo, which preserves an audit trail. `PasswordAuthentication no` removes password guessing as an option and requires a key. `PermitEmptyPasswords no` blocks accounts with no password, which are sometimes created by mistake. `AllowGroups` limits who may connect, turning group membership into an access control list.

`systemctl reload ssh` tells the daemon to reread its configuration without killing existing connections. This is safer than a restart while you are connected. A reload with an invalid file can leave the old configuration running or fail, which is why the test step comes first.

Client tests use the loopback address so no external network is needed. Forcing `PasswordAuthentication=password` with `-o` proves that the server refuses it, because the phrase in the error message names the remaining method.

## Security Analysis

SSH is a high-value target because it provides remote administrative access. Default configurations expose password authentication and allow root login on many systems, both of which are heavily attacked. Hardening raises the cost of an attack and creates a clearer audit trail.

The most important risk in an SSH hardening task is lockout. Turning off password authentication before a working key is in place, or restricting the wrong group, can remove all access. This is why the lab keeps a console open and verifies with `sshd -T` before a reload. On a production system, a staged rollout with a maintenance window is standard practice.

Monitoring SSH involves reading authentication logs for failed passwords, invalid users, and connections from unexpected addresses. Tools such as fail2ban can add rate limiting, but they are a supplement, not a replacement for keys. See [[Suspicious-Login-Analysis-Lab]] for log analysis.

Limitations include the fact that key-based authentication is only as strong as the private keys. A key without a passphrase, stored on a shared machine, is a serious weakness. SSH also does not protect a compromised client that already holds a valid key.

## Verification

- `sudo sshd -t` produces no output before each reload.
- `sudo sshd -T` shows `permitrootlogin no`, `passwordauthentication no`, and the allowed group.
- A connection attempt with a password is refused with a publickey-only message.
- A connection with the lab key succeeds for a member of `sshusers`.
- An account outside `sshusers` is refused.
- Restoring the baseline file and reloading returns the original effective settings.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `sshd -t` reports a bad option | Typo in a directive | Correct the spelling and test again |
| Reload fails | Configuration test was skipped | Run `sshd -t`, fix the file, then reload from the console |
| All clients lose access | `AllowGroups` excludes your account | Use the console to add the account or restore the snapshot |
| Password login still works | A later configuration file overrides your value | Read `sshd -T` and check the include order |
| Key login refused | Key permissions are too open | Set the private key to mode 600 and the home directory to 700 |
| `systemctl reload` has no effect | Daemon does not support reload on that version | Use `sudo systemctl restart ssh` from the console only |

## Cleanup

1. Restore the original configuration with `sudo cp ~/sshd_config-baseline /etc/ssh/sshd_config` or remove the drop-in file.
2. Run `sudo sshd -t` and `sudo systemctl reload ssh`.
3. Remove the test group with `sudo groupdel sshusers` after checking it is unused.
4. Delete the key pair and baseline with `rm -rf ~/.ssh/labkey* ~/sshd_config-baseline`.
5. Shut down `ssh-vm` and restore the `ssh-clean` snapshot.

## Review Questions

1. Why is `sshd -T` more reliable than reading the configuration file by hand?
2. Why should root login be disabled?
3. What does `AllowGroups` control?
4. Why is a reload safer than a restart while you are connected?
5. What weakness remains even after password authentication is disabled?

## References

- [sshd_config(5) — OpenSSH Project](https://man.openbsd.org/sshd_config.5), current. Accessed 2026-11-25.
- [ssh(1) — OpenSSH Project](https://man.openbsd.org/ssh.1), current. Accessed 2026-11-25.
- [sshd(8) — OpenSSH Project](https://man.openbsd.org/sshd.8), current. Accessed 2026-11-25.
- [Ubuntu Server Documentation: OpenSSH — Canonical](https://documentation.ubuntu.com/server/how-to/security/openssh-server/), current. Accessed 2026-11-25.
- [CIS Benchmark for Ubuntu Linux — Center for Internet Security](https://www.cisecurity.org/cis-benchmarks), current. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5 — NIST](https://doi.org/10.6028/NIST.SP.800-53r5), 2020. Accessed 2026-11-25.
