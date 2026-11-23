---
title: "Secure SSH Configuration Review"
aliases:
  - SSH Config Review Lab
  - sshd_config Audit
tags:
  - system-security
  - secure-configuration
  - lab
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Secure SSH Configuration Review

> [!info]+ Key idea
>
> A configuration review checks what a service is actually told to do, not what you assume it does. In this lab you read the effective OpenSSH daemon settings, compare them with a secure baseline, make the smallest safe change, and prove the result with a test login.

> [!warning]+ Authorisation boundary
>
> Work only on virtual machines you own, on an internal or host-only virtual network. Never scan public IP addresses and never probe or modify a system without written authorisation. All addresses and credentials here are private lab values.

## Lab Title

Secure SSH Configuration Review — auditing and hardening the OpenSSH daemon on an owned Ubuntu 24.04 LTS virtual machine.

## Objective

By the end of this lab you will be able to:

1. Locate the main SSH daemon configuration file and any drop-in overrides.
2. Print the effective configuration that the daemon will actually use with `sshd -T`.
3. Identify weak settings such as root login, password authentication, and unnecessary forwarding.
4. Apply a minimal, reversible hardening change with a verified syntax check.
5. Restart the daemon safely and confirm the new behaviour with a test connection.
6. Roll back cleanly using a backup and a VM snapshot.

This lab turns the theory in [[SSH-Configuration]] and [[SSH-Hardening]] into a repeatable review procedure. It complements [[Authentication-Configuration]] by focusing on the remote-access entry point.

## Difficulty Level

Beginner to intermediate. You need comfort with a Linux terminal, `sudo`, and reading a configuration file. No prior SSH administration is assumed. Every command is explained the first time it appears, and risky steps carry a warning.

## Required Knowledge

Before starting, review these notes in this domain:

- [[SSH-Configuration]] — structure of `/etc/ssh/sshd_config` and common directives.
- [[SSH-Hardening]] — why each setting reduces attack surface.
- [[Authentication-Configuration]] — the difference between password and key authentication.
- [[Service-Management]] — what `systemctl restart` does and how to check service status.

You should also know what a TCP port is and that SSH normally listens on port 22. Those ideas come from the networking fundamentals domain (`01-Networking-Fundamentals/`), which is described here by path because that domain is outside this series.

## Required Tools

- A host with VirtualBox or VMware Workstation Player.
- Two owned Ubuntu 24.04 LTS virtual machines with host-only or internal network adapters.
- OpenSSH server package (`openssh-server`) on the target VM.
- A non-root lab account: `labuser` with the dummy password `P@ssw0rd-Lab-Only`.
- Standard utilities: `sudo`, `cp`, `diff`, `grep`, `systemctl`, and a text editor such as `nano`.
- A snapshot of the target VM taken before the lab begins.

## Lab Environment

The lab uses the same isolated topology as the other Module 8 labs. The control VM is your working machine at `192.168.56.10`. The target VM that runs the SSH daemon is at `192.168.56.20`. Both sit on the `192.168.56.0/24` host-only network. Neither VM is bridged to a network that contains real machines, and neither has a route to the public internet during the exercise.

| Role | Hostname | Address | Operating system |
|---|---|---|---|
| Control VM | `lab-ctrl` | `192.168.56.10` | Ubuntu 24.04 LTS |
| Target VM | `lab-ssh` | `192.168.56.20` | Ubuntu 24.04 LTS |
| Network | — | `192.168.56.0/24` | Host-only, no bridge |

## Network and System Architecture

```mermaid
flowchart LR
    HOST["Host machine (learner)"]
    subgraph LABNET["Host-only network 192.168.56.0/24"]
        CTRL["lab-ctrl 192.168.56.10 (control VM)"]
        TGT["lab-ssh 192.168.56.20 (target VM, sshd)"]
    end
    HOST --> CTRL
    CTRL -->|"SSH to port 22"| TGT
```

The host machine is only the physical computer running the hypervisor. All review traffic stays inside `LABNET`. The control VM reads and changes the target through a normal SSH session or through the VM console. Keeping the target on a host-only adapter means a mistake in the firewall or SSH configuration cannot expose a real machine.

## Safety Requirements

> [!warning]+ Isolate and snapshot first
>
> Use an isolated VM on a host-only or internal network. Take a snapshot before every configuration change. Do not use production systems.

Additional rules specific to this lab:

- Never scan public IP addresses or systems you do not own or have written authorisation to test.
- Keep an existing SSH session or the VM console open while editing SSH settings. A mistake can lock you out.
- Always run `sshd -t` (syntax test) before restarting the daemon. Restarting with a broken file can stop all new SSH logins.
- Make a dated backup of the configuration file so you can restore it in seconds.
- Use only the dummy credentials supplied above. Do not reuse a real password or private key.

## Initial System State

The target VM has a default OpenSSH installation. The daemon is active, `labuser` can log in with the dummy password, and root login is permitted by password because that is common in fresh lab images. The file `/etc/ssh/sshd_config` contains mostly commented defaults, and no drop-in files exist under `/etc/ssh/sshd_config.d/`. A snapshot named `before-ssh-review` has been taken.

## Step-by-Step Procedure

1. On the target VM, open a console session and confirm you can reach a root shell with `sudo -i`.
2. Back up the configuration file before touching anything.
3. Print the effective configuration with `sshd -T` and save a copy for comparison.
4. Identify settings that differ from a secure baseline: root login, password authentication, forwarding, and authentication attempts.
5. Create a drop-in file in `/etc/ssh/sshd_config.d/` with the hardened values, leaving the packaged main file untouched.
6. Validate syntax with `sshd -t`, then inspect the effective configuration again.
7. Restart the daemon with `systemctl` and confirm it is active.
8. From the control VM, test a login as `labuser` and confirm that root password login is refused.
9. Record the before and after state, then perform cleanup.

## Commands and Scripts

Back up the file. `cp` copies a file; `-p` preserves permissions and timestamps, and the suffix records the date:

```bash
# Run on lab-ssh as a user with sudo rights
sudo cp -p /etc/ssh/sshd_config /etc/ssh/sshd_config.bak-2026-11-23
```

Print the effective configuration. `sshd -T` parses the file, applies `Match` blocks and defaults, then dumps the values the daemon would use. `-t` only tests syntax. Both need root because they read protected files:

```bash
sudo /usr/sbin/sshd -T | grep -E '^(permitrootlogin|passwordauthentication|x11forwarding|maxauthtries|allowusers|port) ' | tee ~/ssh-before.txt
```

Flags explained: `-T` prints effective settings; `-t` checks syntax and exits; `grep -E` filters lines with a regular expression; `tee` both displays and saves output. Expected result is a short list such as `permitrootlogin yes` and `passwordauthentication yes`.

Create a drop-in file. Drop-ins are read from `/etc/ssh/sshd_config.d/` before the main file; the first value obtained for a directive wins, so these values take effect:

```bash
sudo tee /etc/ssh/sshd_config.d/99-lab-hardening.conf > /dev/null <<'EOF'
# Lab hardening — owned VM only
PermitRootLogin no
PasswordAuthentication no
X11Forwarding no
MaxAuthTries 3
AllowUsers labuser
EOF
```

Here `<<'EOF'` feeds lines into `tee` until the marker; `> /dev/null` hides the normal terminal echo. Each directive is explained in the technical section.

Validate and restart:

```bash
sudo /usr/sbin/sshd -t && sudo systemctl restart ssh && systemctl is-active ssh
```

The `&&` chain runs the restart only if the syntax test succeeds. `systemctl is-active` prints `active` when the daemon is running.

## Expected Output

The following is illustrative output from Ubuntu 24.04 LTS; your real values will vary:

```text
# Example output on Ubuntu 24.04 (illustrative)
$ sudo /usr/sbin/sshd -T | grep -E '^(permitrootlogin|passwordauthentication|maxauthtries) '
permitrootlogin yes
passwordauthentication yes
maxauthtries 6

$ sudo /usr/sbin/sshd -T | grep -E '^(permitrootlogin|passwordauthentication|maxauthtries) '
permitrootlogin no
passwordauthentication no
maxauthtries 3
```

After the restart, an attempt to log in as root with a password should fail with `Permission denied (publickey)`, while `labuser` with a valid key still succeeds. If password authentication is disabled before a key is installed, you will lock yourself out; install the key first in a real deployment.

## Technical Explanation

The OpenSSH daemon reads its configuration at startup. It processes command-line options, then files in `/etc/ssh/sshd_config.d/` in alphabetical order, then `/etc/ssh/sshd_config`. A rule known as first-obtained-value wins: once a directive is set, later copies are ignored. This is why a drop-in named `99-lab-hardening.conf` is a clean way to override packaged defaults without editing the package-managed file, which may be replaced during upgrades.

Each directive changes a specific part of the attack surface:

- `PermitRootLogin no` removes the most targeted account from remote password guessing. An attacker must first compromise a normal user and then escalate.
- `PasswordAuthentication no` removes online password guessing entirely, leaving public-key authentication. This depends on keys being installed and protected.
- `X11Forwarding no` removes the graphical forwarding channel, which is rarely needed on a server and adds another mechanism to abuse.
- `MaxAuthTries 3` limits how many authentication attempts a single connection may make, slowing brute-force attempts.
- `AllowUsers labuser` is an allow-list: only the named account can log in, shrinking the set of reachable accounts.

The security value is defense in depth. No single setting makes the host safe, but together they reduce the number of ways a remote attacker can reach a login. These ideas are developed more fully in [[SSH-Hardening]] and [[Attack-Surface]].

## Verification Procedure

1. Re-run `sudo /usr/sbin/sshd -T | grep -E '^(permitrootlogin|passwordauthentication|x11forwarding|maxauthtries|allowusers)'` and confirm the values are `no`, `no`, `no`, `3`, and `labuser`.
2. Confirm the daemon is running with `systemctl status ssh --no-pager`.
3. From `lab-ctrl`, run `ssh -o PreferredAuthentications=password labuser@192.168.56.20` and confirm it is refused when keys are used instead.
4. Run `diff -u /etc/ssh/sshd_config.bak-2026-11-23 /etc/ssh/sshd_config.d/99-lab-hardening.conf` and read exactly what changed.
5. Save all outputs to a lab note. A change you cannot verify is not complete.

## Common Errors

- Editing `/etc/ssh/ssh_config` instead of `/etc/ssh/sshd_config`. The former is the client file and has no effect on the server.
- Forgetting `sudo`, which produces `Permission denied` when reading or writing the config.
- Restarting before `sshd -t` passes, causing the daemon to refuse to start.
- Setting `PasswordAuthentication no` before a key is installed, which locks out all users.
- Placing a directive inside a `Match` block unintentionally, so it applies only to some connections.

## Troubleshooting

If `sshd -t` reports a syntax error, read the line number in the message and inspect that line. If you are locked out, use the VM console, not SSH, restore the backup with `sudo cp /etc/ssh/sshd_config.bak-2026-11-23 /etc/ssh/sshd_config`, remove the drop-in, and restart. If `sshd -T` still shows an old value, search all config files with `grep -R` under `/etc/ssh/` to find a conflicting drop-in that is read later. Check file permissions: config files should not be writable by ordinary users.

## Security Observations

A default SSH install is designed for ease of first login, not for resistance to attack. The review shows how much of that default is unnecessary on a server: root login, password login, and forwarding all widen the path from the network to a shell. The safest configuration is the one that removes capability you do not need, which is the essence of [[Fail-Safe-Defaults]] and [[Principle-of-Least-Privilege]]. Remember that disabling password authentication shifts risk to key management, a topic in [[Secrets-Management]]. Scanning and remediation labs later in this module assume the host has already been reviewed this way.

## Cleanup Procedure

1. Remove the drop-in: `sudo rm /etc/ssh/sshd_config.d/99-lab-hardening.conf`.
2. Restart the daemon: `sudo systemctl restart ssh`.
3. Confirm with `sudo /usr/sbin/sshd -T` that the original values have returned.
4. Remove the temporary files `~/ssh-before.txt` and the dated backup only after you no longer need them.
5. If anything cannot be restored, revert the VM to the `before-ssh-review` snapshot.

## Questions

1. Why does `sshd -T` give a more trustworthy answer than reading `/etc/ssh/sshd_config` alone?
2. What is the risk of disabling password authentication before installing a public key?
3. Explain the first-obtained-value rule and why drop-in file names matter.
4. Which two settings in this lab most reduce the chance of a successful remote password-guessing attack?
5. How would you verify the change without restarting the daemon?

## References

- [OpenSSH sshd_config manual](https://man.openbsd.org/sshd_config) — OpenBSD/OpenSSH project, current manual. Accessed 2026-11-23.
- [OpenSSH manual pages index](https://www.openssh.com/manual.html) — OpenSSH project, current. Accessed 2026-11-23.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security, current. Accessed 2026-11-23.
- [Ubuntu Server Documentation: OpenSSH](https://documentation.ubuntu.com/server/how-to/security/openssh-server/) — Canonical, current. Accessed 2026-11-23.
- [NIST SP 800-53 Rev. 5: Security and Privacy Controls](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST, 2020, updated 2022. Accessed 2026-11-23.
