---
title: SSH Hardening Linux
aliases:
  - sshd_config hardening
  - SSH server security
tags:
  - linux
  - security
  - ssh
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# SSH Hardening Linux

> [!info]+ Key idea
> SSH hardening means reducing the surface of the SSH daemon: prefer public-key authentication, disable direct root login, restrict which users and addresses may connect, limit authentication attempts, and verify the effective configuration with `sshd -T` because distro defaults and drop-in files can override what you think you changed.

## Fundamentals: why SSH is a high-value target

Secure Shell, abbreviated SSH, provides encrypted remote login and command execution. It is usually the first service an administrator exposes and often the only one reachable from the internet. That makes it a prime target for credential stuffing, brute force, and exploitation of obsolete protocol versions.

The server daemon is `sshd`. Its configuration lives mainly in `/etc/ssh/sshd_config`, with distribution-specific drop-in directories such as `/etc/ssh/sshd_config.d/` on Debian and Ubuntu. The client configuration is a different file, `/etc/ssh/ssh_config` or `~/.ssh/config`, and confusing the two is a common mistake.

SSH has two major protocol versions. SSH-1 is obsolete and insecure. Modern OpenSSH supports only SSH-2, so explicitly setting `Protocol 2` is unnecessary in current releases and is ignored or rejected by newer versions. Check the installed version before copying old configuration examples.

> [!important]+ Verify with sshd -T
> `sshd -T` prints the effective configuration after all includes and defaults are resolved. Reading `sshd_config` alone is not enough, because the first obtained value for each keyword wins and a drop-in file loaded earlier may already have set it.

## Technical internals: authentication and configuration resolution

### How sshd builds its configuration

OpenSSH reads the main configuration file and any include directives in order. For each keyword, the first value obtained is used. On Debian and Ubuntu, `/etc/ssh/sshd_config` commonly contains an `Include /etc/ssh/sshd_config.d/*.conf` line near the top, so drop-in files can override later settings.

`sshd -T` performs the same parsing, applies built-in defaults, and writes the resulting key-value pairs to standard output. Add `-C` with connection parameters to evaluate `Match` blocks for a specific user, host, and address:

```bash
sudo sshd -T -C user=root,host=labvm,addr=192.168.56.10 | grep -E 'permitrootlogin|passwordauthentication'
```

### Authentication methods

SSH supports several authentication methods:

- Public-key authentication uses asymmetric cryptography. The private key stays with the client; the server stores the public key in `~/.ssh/authorized_keys`.
- Password authentication sends a password over the encrypted channel. It is vulnerable to guessing and credential reuse.
- Keyboard-interactive authentication is a generic challenge-response method often used for multi-factor authentication.
- Host-based authentication trusts the client host identity, which is rarely appropriate outside specialised environments.
- GSSAPI authentication supports Kerberos single sign-on.

A hardened server normally enables public-key authentication and disables password and keyboard-interactive authentication, except where multi-factor authentication requires keyboard-interactive.

### Key types and algorithms

Modern key types include Ed25519 and RSA with a 3072-bit or 4096-bit modulus. ECDSA is also supported but Ed25519 is preferred for new keys due to its small size and strong security properties. DSA is obsolete and disabled in current OpenSSH.

Generate a lab key pair:

```bash
ssh-keygen -t ed25519 -f ~/.ssh/lab_ed25519 -C "lab-key"
ssh-keygen -lf ~/.ssh/lab_ed25519.pub
```

The first command creates a private key and public key; `-C` adds a comment that does not affect security. The second prints the fingerprint and key type. Keep private keys with mode 600 and never share them.

### Connection lifecycle

The daemon listens on a port, presents a host key, negotiates algorithms, and then authenticates. After authentication, a session channel is opened for shell or command execution. Relevant limits include:

- `MaxAuthTries` caps authentication attempts per connection.
- `LoginGraceTime` limits how long an unauthenticated connection may remain.
- `MaxStartups` limits concurrent unauthenticated connections.
- `ClientAliveInterval` and `ClientAliveCountMax` close idle sessions.

## Security analysis: threats and failure modes

Threats against SSH include password guessing, stolen private keys, weak host keys, authentication bypass through misconfigured `Match` blocks, and exploitation of unpatched daemon vulnerabilities.

Common misconfigurations and their detection follow.

Password authentication left enabled. Detection uses `sudo sshd -T | grep passwordauthentication`. Remediation sets `PasswordAuthentication no` after confirming all required keys work.

Root login permitted. Detection uses `sudo sshd -T | grep permitrootlogin`. A value of `yes` allows direct root login; `prohibit-password` allows key-based root login. Remediation uses `no` and forces administrator login through a named account plus `sudo`.

A drop-in file overriding the main file. Detection uses `sudo sshd -T` and `grep -R` across `/etc/ssh/sshd_config.d/`. Remediation edits the earliest-loaded file or renames the conflicting drop-in.

Broad `AllowUsers` or missing restrictions. Detection uses `sudo sshd -T | grep allowusers`. Remediation lists only required accounts and, where practical, source addresses.

Agent forwarding enabled globally. `AllowAgentForwarding yes` lets a remote host use the client's SSH agent, which can be abused after a compromise. Detection uses `sshd -T`. Remediation sets it to `no` except where explicitly required.

Weak or stale host keys. Detection uses `ssh-keygen -lf /etc/ssh/ssh_host_*_key.pub` and reviewing `HostKey` directives. Remediation generates strong keys and distributes fingerprints through trusted channels.

> [!warning]+ Authorized practice only
> SSH hardening changes belong on lab VMs you own, or on systems with documented administrative approval. Before disabling password authentication, confirm that a working key is installed and tested in a second session. Do not use real production credentials in labs; generate dummy keys and accounts.

### Detection engineering

SSH logs provide high-value signals. On Debian and Ubuntu, records appear in `/var/log/auth.log`; on RHEL-family systems, in `/var/log/secure`. Both are also available through `journalctl`.

```bash
sudo journalctl -u ssh.service --since today | grep -E 'Failed password|Invalid user|Accepted publickey'
sudo journalctl -u ssh.service --since today | grep 'Accepted password'
```

An `Accepted password` line after hardening indicates the configuration change did not take effect. Check `sshd -T` immediately.

Audit rules can watch configuration files:

```bash
sudo auditctl -w /etc/ssh/sshd_config -p wa -k ssh_config
sudo auditctl -w /etc/ssh/sshd_config.d/ -p wa -k ssh_config
sudo auditctl -w /root/.ssh/authorized_keys -p wa -k ssh_keys
sudo ausearch -k ssh_config -i
```

## Practical: harden and verify a lab server

Commands assume Ubuntu 24.04 with OpenSSH 9.x. On Fedora and RHEL the service name is `sshd.service`; on Debian and Ubuntu it is `ssh.service`. Verify with `systemctl status ssh` or `systemctl status sshd`.

### Inspect the effective configuration

```bash
sudo sshd -T | sort
sudo sshd -T | grep -E '^(port|permitrootlogin|passwordauthentication|pubkeyauthentication|kbdinteractiveauthentication|maxauthtries|loglevel) '
```

Purpose: dump the resolved daemon configuration and filter the most security-relevant keywords. `sshd -T` does not change anything and can be run at any time. It exits non-zero with a syntax error message if the configuration is invalid.

Common error: running `sshd -t` instead. `-t` checks syntax only and does not print the resolved values.

### Apply a hardened baseline

Create a drop-in file that is loaded early:

```bash
sudo tee /etc/ssh/sshd_config.d/10-hardening.conf > /dev/null <<'EOF'
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
PubkeyAuthentication yes
MaxAuthTries 3
LoginGraceTime 30
MaxStartups 10:30:60
AllowAgentForwarding no
AllowTcpForwarding no
X11Forwarding no
PermitEmptyPasswords no
ClientAliveInterval 300
ClientAliveCountMax 2
LogLevel VERBOSE
EOF
```

Each directive has a specific purpose:

- `PermitRootLogin no` blocks direct root login.
- `PasswordAuthentication no` and `KbdInteractiveAuthentication no` remove password-based guessing.
- `PubkeyAuthentication yes` keeps key authentication available.
- `MaxAuthTries 3` limits attempts per connection.
- `LoginGraceTime 30` reduces the unauthenticated window.
- `MaxStartups 10:30:60` begins random early drop at 10 connections and stops accepting at 60.
- `AllowAgentForwarding no` and `AllowTcpForwarding no` prevent pivoting through the server.
- `X11Forwarding no` disables graphical forwarding.
- `PermitEmptyPasswords no` blocks accounts with no password.
- The client alive settings close idle sessions after roughly 600 seconds.
- `LogLevel VERBOSE` records key fingerprints used for authentication.

Validate before reloading:

```bash
sudo sshd -t
sudo sshd -T | grep -E '^(permitrootlogin|passwordauthentication|kbdinteractiveauthentication|maxauthtries) '
sudo systemctl reload ssh
```

Never reload before `sshd -t` passes, because a syntax error can stop new connections.

### Restrict users and source addresses

```bash
sudo tee /etc/ssh/sshd_config.d/20-access.conf > /dev/null <<'EOF'
AllowUsers labuser@192.168.56.0/24 admin@192.168.56.5
EOF
sudo sshd -t
sudo systemctl reload ssh
```

`AllowUsers` accepts patterns of the form `user@host`. The first entry allows `labuser` from the lab subnet, and the second allows `admin` from one address. Verify with:

```bash
sudo sshd -T -C user=labuser,host=labvm,addr=192.168.56.10 | grep allowusers
```

On a RHEL-family host replace `ssh` with `sshd` in service commands.

### Test authentication safely

From the lab client:

```bash
ssh -i ~/.ssh/lab_ed25519 labuser@192.168.56.10 'id; hostname'
ssh -o PreferredAuthentications=password -o PubkeyAuthentication=no labuser@192.168.56.10
```

The first command should succeed with key authentication. The second should fail with `Permission denied (publickey)`, confirming password authentication is disabled. Use a second terminal with an existing session open during testing.

### Harden client-side keys

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/lab_ed25519
chmod 644 ~/.ssh/lab_ed25519.pub
```

Incorrect permissions cause ssh to refuse to use a private key. Check with `ssh -v` for `Permissions` warnings.

### Rate-limit with firewall or fail2ban

A simple lab iptables rule limits new SSH connections:

```bash
sudo iptables -I INPUT -p tcp --dport 22 -m state --state NEW \
  -m recent --set --name SSHLAB
sudo iptables -I INPUT -p tcp --dport 22 -m state --state NEW \
  -m recent --update --seconds 60 --hitcount 5 --name SSHLAB -j DROP
```

These rules drop a source after more than five new connections in 60 seconds. Insert limit rules before the general SSH accept rule. On production systems prefer a maintained tool such as fail2ban rather than hand-written rules.

## Advanced: multi-factor authentication and Match blocks

Multi-factor authentication can be added with PAM modules such as Google Authenticator or a vendor solution. This requires `KbdInteractiveAuthentication yes` and `UsePAM yes`, which weakens the pure key-only posture but adds a second factor. Evaluate the trade-off for each environment.

`Match` blocks allow per-user or per-address exceptions:

```text
Match Address 192.168.56.0/24
    PermitRootLogin prohibit-password

Match User backup
    AllowTcpForwarding yes
    PermitRootLogin no
```

Purpose: allow key-based root login only from the lab subnet and permit port forwarding only for a backup account. Because `Match` applies from that point until the next `Match`, place global settings before any `Match` block. Verify each block with `sshd -T -C` using the relevant user and address.

> [!tip]+ Use a staging client for every change
> Keep one SSH session open while testing a new configuration in another. A closed session is a strong signal that the new rules need revision; the open session gives you a path to revert.

## Summary

SSH hardening reduces exposed authentication methods and privileges. Use `sshd -T` to read the effective configuration because drop-in files and includes can override the main file. Prefer Ed25519 keys, set `PermitRootLogin no`, `PasswordAuthentication no`, and `KbdInteractiveAuthentication no`, restrict users and source addresses, limit authentication attempts, disable forwarding features that are not needed, and increase logging to `VERBOSE`. Validate with `sshd -t`, reload the correct service name for the distribution, and test from a second session. Monitor authentication logs and audit configuration changes.

## Worked example: full key-only configuration on a lab VM

This example ties the pieces together on a disposable Ubuntu 24.04 VM with a management address of `192.168.56.5`.

Generate a client key and install the public key for a lab user:

```bash
ssh-keygen -t ed25519 -f ~/.ssh/lab_ed25519 -C 'lab-only'
sudo useradd -m -s /bin/bash labssh
sudo mkdir -p /home/labssh/.ssh
sudo cp ~/.ssh/lab_ed25519.pub /home/labssh/.ssh/authorized_keys
sudo chown -R labssh:labssh /home/labssh/.ssh
sudo chmod 700 /home/labssh/.ssh
sudo chmod 600 /home/labssh/.ssh/authorized_keys
```

Purpose: create a dedicated account and install only a public key. Ownership and mode matter because sshd refuses to use an `authorized_keys` file that is writable by other users.

Apply the hardened settings and an access rule:

```bash
sudo tee /etc/ssh/sshd_config.d/10-lab.conf > /dev/null <<'EOF'
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
PubkeyAuthentication yes
AllowUsers labssh@192.168.56.5
MaxAuthTries 3
LogLevel VERBOSE
EOF
sudo sshd -t
sudo sshd -T -C user=labssh,host=labvm,addr=192.168.56.5 \
  | grep -E 'permitrootlogin|passwordauthentication|allowusers'
sudo systemctl reload ssh
```

Verify from the allowed client and from a disallowed one:

```bash
ssh -i ~/.ssh/lab_ed25519 labssh@192.168.56.10 'id'
ssh -i ~/.ssh/lab_ed25519 labssh@192.168.56.20 'id'
```

The first succeeds; the second fails with permission denied because `AllowUsers` restricts the source address to `192.168.56.5`. Use a second open session so a mistake does not lock you out.

## Troubleshooting SSH configuration problems

A change appears not to take effect. Check drop-in file order with `ls /etc/ssh/sshd_config.d/` and compare with `sshd -T`. The first value obtained wins, so a file named `00-override.conf` beats `10-lab.conf`.

Key authentication fails with permission denied. Verify the private key permissions with `ls -l ~/.ssh`, confirm the public key is present in `authorized_keys`, and run `ssh -vvv` to see which key was offered. Check the server journal for `Authentication refused` messages.

The daemon fails to start after a change. Run `sshd -t` to see the syntax error. A common cause is an unsupported keyword such as `Protocol 2` on a recent OpenSSH release, or a typo in a `Match` block.

A user is locked out unexpectedly. Check `AllowUsers`, `DenyUsers`, account expiry with `chage -l labssh`, and whether the account has a valid shell listed in `/etc/shells`.

> [!important]+ Keep an out-of-band path
> Console access, a recovery snapshot, or a secondary administration method is essential when changing SSH access rules. A default-deny change applied over the very connection it blocks is a self-inflicted outage.

## Comparison of authentication options

| Method | Resistance to guessing | Operational cost | Typical use |
|---|---|---|---|
| Password only | Low | Low | Legacy or temporary access |
| Public key | High | Key management | Standard administrator access |
| Key plus passphrase | High | User discipline | Laptops and portable keys |
| Key plus MFA | Very high | PAM integration | Privileged or regulated access |
| Host-based | Variable | Trust infrastructure | Specialised clusters |

For most servers, public-key authentication with `PasswordAuthentication no` is the best balance. Add multi-factor authentication only when the environment can support the enrollment and recovery workflow.

## Common mistakes checklist

- Editing `/etc/ssh/ssh_config` instead of `/etc/ssh/sshd_config` and wondering why the server did not change.
- Placing directives after a `Match` block so they apply only to a subset of connections.
- Disabling password authentication before confirming that key authentication works for every required account.
- Using the wrong service name when reloading. Debian-family systems use `ssh.service`; RHEL-family systems use `sshd.service`.
- Leaving root login set to `prohibit-password` when the policy requires named accounts and sudo.
- Forgetting to restrict `AllowAgentForwarding` and `AllowTcpForwarding`, which can turn one compromised session into a pivot point.

A final verification block after any change:

```bash
sudo sshd -t
sudo sshd -T | grep -E '^(port|permitrootlogin|passwordauthentication|pubkeyauthentication|allowusers|maxauthtries) '
systemctl is-active ssh.service 2>/dev/null || systemctl is-active sshd.service
```

Purpose: confirm syntax validity, print the effective security settings, and check that the daemon is still running. Record this output with the change ticket.

## References

- [OpenSSH sshd_config man page](https://man.openbsd.org/sshd_config) — OpenBSD Project, current. Accessed 2026-11-25.
- [OpenSSH sshd man page](https://man.openbsd.org/sshd) — OpenBSD Project, current. Accessed 2026-11-25.
- [OpenSSH ssh-keygen man page](https://man.openbsd.org/ssh-keygen) — OpenBSD Project, current. Accessed 2026-11-25.
- [Ubuntu SSH service documentation](https://documentation.ubuntu.com/server/how-to/security/openssh-server/) — Canonical, current. Accessed 2026-11-25.
- [Red Hat OpenSSH documentation](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/configuring_and_managing_networking/configuring-openssh-servers) — Red Hat, RHEL 9. Accessed 2026-11-25.
- [CIS OpenSSH Server Benchmark](https://www.cisecurity.org/benchmark/openssh_server) — Center for Internet Security, current. Accessed 2026-11-25.
- [NIST SP 800-53 IA-2 Identification and Authentication](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — NIST, 2020. Accessed 2026-11-25.
- [MITRE ATT&CK T1110 Brute Force](https://attack.mitre.org/techniques/T1110/) — MITRE, current. Accessed 2026-11-25.
