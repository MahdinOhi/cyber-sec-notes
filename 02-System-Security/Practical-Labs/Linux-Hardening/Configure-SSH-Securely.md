---
title: Configure SSH Securely
aliases:
  - SSH Hardening Lab
  - Secure sshd_config
  - Harden OpenSSH Server
tags:
  - system-security
  - linux-hardening
  - remote-access
  - lab
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Configure SSH Securely

> [!info]+ Key idea
>
> SSH is the main remote administration channel on Linux, so a weak SSH server exposes the whole host to password guessing and credential theft. This lab hardens `sshd_config` step by step, with a lockout warning and a tested recovery path.

## Lab Title

Harden the OpenSSH Server on an Isolated Ubuntu Virtual Machine.

## Objective

By the end of this lab you will be able to back up the SSH server configuration, set key directives such as `PermitRootLogin`, `PasswordAuthentication`, `PubkeyAuthentication`, `AllowUsers`, and `MaxAuthTries`, validate the configuration before restarting, restart the daemon safely, and verify the new behavior from a fresh connection. You will understand why each directive matters and how to recover if you lock yourself out.

## Difficulty Level

Intermediate. You will edit a system configuration file and restart a network service, and you must plan the order of operations to avoid losing access.

## Required Knowledge

SSH (Secure Shell) is a protocol for encrypted remote login and command execution. The server process is `sshd`, and its main configuration file is `/etc/ssh/sshd_config`. Authentication is the process of proving identity; the two common methods here are a password and a public-key pair. A public-key pair has a private half kept secret by the client and a public half placed on the server in `~/.ssh/authorized_keys`. Because a mistake can block all remote sign-ins, read [[SSH-Hardening]] and [[Remote-Access-Security]] before starting, and review [[SSH-Configuration]] for the directive-by-directive reasoning.

## Required Tools

- VirtualBox or VMware Workstation Player.
- An Ubuntu 24.04 LTS server VM on a host-only network (`192.168.56.10`) and a client machine on the same network (the host at `192.168.56.1`, or a second Ubuntu VM).
- `ssh-keygen` and `ssh-copy-id` on the client, and `sshd` on the server.
- Snapshot named `pre-ssh-hardening` on the server VM.
- Dummy account `labuser` with password `Lab-Only-Password-123`.

## Lab Environment

The server VM sits on the isolated `192.168.56.0/24` host-only network with no internet route. You will connect from a client on the same private network. All credentials are dummy. Take the snapshot on the server before editing anything. Keep an existing authenticated SSH session and the hypervisor console open throughout; both are your safety net.

## Network and System Architecture

The client connects to port 22 on the server. The console is a direct hypervisor connection that does not depend on SSH, so it remains available even if the network configuration breaks.

```mermaid
flowchart TD
    CLIENT["Client (192.168.56.1)"]
    SWITCH["Host-only switch (192.168.56.0/24)"]
    SERVER["Ubuntu VM / sshd (192.168.56.10)"]
    CONSOLE["Hypervisor console (out of band)"]
    SNAP["Snapshot: pre-ssh-hardening"]
    CLIENT -- "SSH :22" --> SWITCH
    SWITCH --- SERVER
    CONSOLE --- SERVER
    SERVER --- SNAP
```

The console path in the diagram is the recovery route. If a bad directive blocks SSH, sign in through the console and either fix the file or restore the snapshot.

## Safety Requirements

> [!warning]+ Lockout warning
>
> A wrong SSH setting can block every remote sign-in, including your own. Before you disable passwords, confirm that key-based login works from a fresh session. Keep one existing SSH session open while testing, and keep the VM console available. If you lose access, use the console to revert the file or restore the `pre-ssh-hardening` snapshot. Never perform these steps on a production server or a machine you do not own.

Work only on the isolated VM, use dummy credentials, and validate the configuration with `sshd -t` before every restart. Do not close your last working session until a brand-new connection has succeeded.

## Initial System State

The server VM has `openssh-server` installed and `sshd` listening on port 22. The account `labuser` exists with the dummy password. Confirm the starting state and make a backup:

```bash
sudo cp -p /etc/ssh/sshd_config /etc/ssh/sshd_config.bak
sudo cp -p /etc/ssh/sshd_config /etc/ssh/sshd_config.pre-lab
sshd -T | grep -E 'permitrootlogin|passwordauthentication|pubkeyauthentication'
```

Purpose: `cp -p` makes a backup that preserves permissions and timestamps. `sshd -T` prints the effective configuration that the daemon would use, and `grep` filters the three key settings. `sudo` is needed to copy into `/etc/ssh`. Verification: the backup files should exist; `ls -l /etc/ssh/sshd_config*` shows them.

## Step-by-Step Procedure

1. On the client, generate an Ed25519 key pair if you do not have one, protecting it with a passphrase you record in your lab notes.
2. Install the public key into `labuser`'s `authorized_keys` on the server with `ssh-copy-id`.
3. From a fresh client session, confirm key-based login succeeds before changing anything.
4. On the server, open `/etc/ssh/sshd_config` with a text editor using `sudo`.
5. Set the hardening directives described below, keeping a copy of the original file.
6. Validate syntax with `sshd -t` and review effective settings with `sshd -T`.
7. Restart `sshd` while keeping your existing session open.
8. Open a new client session and verify key login still works and password login is refused.
9. Confirm root login is refused and that only `labuser` is allowed.

## Commands and Scripts

```bash
# On the CLIENT: generate a key pair (Ed25519 is compact and strong).
ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519_lab -C "lab-key"
```

`-t ed25519` selects the Ed25519 public-key algorithm, `-f` chooses the output file, and `-C` adds a comment. The tool prompts for a passphrase; use a dummy lab passphrase and store it in your notes. It creates a private key (`id_ed25519_lab`) and a public key (`id_ed25519_lab.pub`). Never share the private key.

```bash
# On the CLIENT: install the public key on the server.
ssh-copy-id -i ~/.ssh/id_ed25519_lab.pub labuser@192.168.56.10
```

`-i` selects the public key file. `ssh-copy-id` signs in once with the dummy password and appends the key to `~/.ssh/authorized_keys` on the server. Verification: `ssh -i ~/.ssh/id_ed25519_lab labuser@192.168.56.10 'echo key-login-ok'` should print `key-login-ok` without asking for a password. Do not proceed until this works.

```bash
# On the SERVER: harden directives in /etc/ssh/sshd_config.
sudo nano /etc/ssh/sshd_config
```

Add or edit these lines (the file already contains many commented examples):

```text
PermitRootLogin no
PubkeyAuthentication yes
PasswordAuthentication no
PermitEmptyPasswords no
AllowUsers labuser
MaxAuthTries 3
X11Forwarding no
ClientAliveInterval 300
ClientAliveCountMax 2
```

`PermitRootLogin no` blocks direct root sign-in so administrators must log in as a normal user and then elevate. `PubkeyAuthentication yes` enables key login. `PasswordAuthentication no` removes password guessing as an option once keys work. `PermitEmptyPasswords no` is defense in depth. `AllowUsers labuser` restricts which accounts may sign in. `MaxAuthTries 3` limits attempts per connection to slow guessing. `X11Forwarding no` disables graphical forwarding, which is rarely needed on a server. The two `ClientAlive` settings close idle sessions after roughly ten minutes.

```bash
# On the SERVER: validate before restarting (critical safety step).
sudo sshd -t
sudo sshd -T | grep -E 'permitrootlogin|passwordauthentication|allowusers'
```

`sshd -t` tests the configuration and reports syntax errors without restarting the daemon. It must produce no error output. `sshd -T` then shows the effective values so you can confirm the file was interpreted as intended. If either command fails, fix the file before continuing.

```bash
# On the SERVER: restart the daemon while keeping your session open.
sudo systemctl restart ssh
systemctl is-active ssh
```

`restart` stops and starts `sshd` to load the new configuration. `systemctl is-active ssh` should report `active`. Keep your current session open; do not disconnect.

```bash
# On the CLIENT: verify with a brand-new session.
ssh -i ~/.ssh/id_ed25519_lab labuser@192.168.56.10 'echo hardened-login-ok'
ssh -o PreferredAuthentications=password -o PubkeyAuthentication=no labuser@192.168.56.10
```

The first command should succeed and print `hardened-login-ok`. The second deliberately forces password authentication with public-key auth disabled; it should fail with a permission-denied message, proving password login is no longer accepted. Use this as your verification evidence.

## Expected Output

Before hardening, `sshd -T` shows `permitrootlogin yes` or `prohibit-password` depending on defaults, and `passwordauthentication yes`. After hardening it shows `permitrootlogin no` and `passwordauthentication no`, with `allowusers labuser`. Key-based login from a fresh session succeeds, while forced password login fails. All example lines are descriptions of expected behavior; exact default values vary by Ubuntu release, so rely on `sshd -T` from your own VM as the truth.

## Technical Explanation

`sshd` reads `/etc/ssh/sshd_config` at startup, so a file edit has no effect until the daemon is restarted or reloaded. This is why validation and restart are separate steps. The `sshd -t` test parses the file and checks for unknown keywords and syntax errors, which prevents a restart from leaving you with no working daemon. The `sshd -T` mode goes further by printing the complete effective configuration, including defaults, so you can see what the daemon will actually enforce rather than guessing from comments.

Disabling root login is important because root is a guaranteed account name on every Linux system, making it a constant target for guessing. Requiring a normal user first means an attacker must know both a username and a valid key or password. Switching to key-only authentication removes password guessing entirely, provided the private key is protected: the key is long, random, and not transmitted during authentication, unlike a password that is sent to the server for verification. The server proves possession of the public key by issuing a challenge that only the matching private key can answer.

`AllowUsers` implements an allow-list, which is stronger than denying specific names because anything not listed is rejected by default. `MaxAuthTries` limits how many authentication attempts can occur on one connection, raising the cost of guessing. Idle-session timeouts reduce the window in which an unattended terminal can be misused. Together these directives apply defense in depth: even if one control fails, another still stands. This lab turns the theory in [[SSH-Hardening]] into verified practice and connects to [[Firewall-Configuration]] as a complementary network-layer control.

## Verification Procedure

Collect evidence that the intended policy is actually enforced:

```bash
sudo sshd -T | grep -E 'permitrootlogin|passwordauthentication|pubkeyauthentication|allowusers|maxauthtries'
systemctl is-active ssh
ssh -i ~/.ssh/id_ed25519_lab labuser@192.168.56.10 'echo verify-ok'
ssh -o PreferredAuthentications=password -o PubkeyAuthentication=no labuser@192.168.56.10 'echo should-not-print'
```

The effective-config output must match the directives you set, the service must be active, key login must print `verify-ok`, and the forced-password attempt must fail without printing `should-not-print`. Also attempt root login (`ssh root@192.168.56.10`) and confirm it is refused. Only when all checks pass is the hardening complete.

## Common Errors

- Disabling password authentication before confirming key login works, causing immediate lockout.
- Restarting `sshd` without running `sshd -t` first, so a syntax error stops the daemon.
- Forgetting that `AllowUsers` with an empty or wrong username locks out every account.
- Editing a commented example line in `sshd_config`; only uncommented lines take effect.
- Losing the private key or its passphrase, which makes key-only login impossible.

## Troubleshooting

If you are locked out, use the hypervisor console (not SSH) to sign in as root or a sudo-capable user, restore the backup with `sudo cp /etc/ssh/sshd_config.bak /etc/ssh/sshd_config`, run `sudo sshd -t`, and then `sudo systemctl restart ssh`. If the console is unavailable or the file is badly corrupted, restore the `pre-ssh-hardening` snapshot from the hypervisor menu; this is the guaranteed recovery path. If key login fails after restart, check that `~/.ssh/authorized_keys` has mode `600` and that the client uses the correct private key with `-i`.

## Security Observations

SSH hardening is a high-value change because it protects the management channel that administers every other control. Key-only authentication, restricted users, and disabled root login each remove a class of attack. The trade-off is operational: you must protect private keys, manage them across clients, and have an out-of-band console for recovery. Idle timeouts improve security but can interrupt long sessions, so choose values that fit the environment. These choices are explored further in [[Remote-Access-Security]] and [[Fail-Safe-Defaults]], and should be recorded as part of a documented baseline in [[Secure-System-Baselines]].

## Cleanup Procedure

Restore the original configuration and confirm access returns to normal:

```bash
sudo cp -p /etc/ssh/sshd_config.bak /etc/ssh/sshd_config
sudo sshd -t
sudo systemctl restart ssh
sudo rm -f /etc/ssh/sshd_config.pre-lab
```

Verify with `sshd -T | grep passwordauthentication` that password authentication is back to its original value and that a password login works again. Then shut down the VM and restore the `pre-ssh-hardening` snapshot to remove all lab state, including any installed keys. On the client, optionally remove the lab key pair with `rm -f ~/.ssh/id_ed25519_lab ~/.ssh/id_ed25519_lab.pub` once you no longer need it.

## Questions

1. Why must key-based login be verified before disabling password authentication?
2. What does `sshd -t` check, and why is it required before a restart?
3. How does `AllowUsers` differ from simply denying a few unwanted names?
4. Why is direct root login a desirable target to disable?
5. Describe the recovery path if a bad directive blocks all SSH access.

## References

- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security. Accessed 2026-11-23.
- [OpenSSH sshd_config manual](https://man.openbsd.org/sshd_config) — OpenBSD/OpenSSH project. Accessed 2026-11-23.
- [Ubuntu Server Documentation: OpenSSH](https://documentation.ubuntu.com/server/) — Canonical. Accessed 2026-11-23.
- [sshd(8) — Linux manual page](https://man7.org/linux/man-pages/man8/sshd.8.html) — Linux man-pages project. Accessed 2026-11-23.
- [NIST SP 800-123: Guide to General Server Security](https://doi.org/10.6028/NIST.SP.800-123) — NIST, 2008. Accessed 2026-11-23.
- [NIST SP 800-53 Rev. 5: Security and Privacy Controls](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST, 2020, updated 2022. Accessed 2026-11-23.
