---
title: SSH Configuration
aliases:
  - sshd_config Hardening
  - Secure SSH Server Configuration
tags:
  - system-security
  - secure-configuration
  - ssh
  - remote-access
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# SSH Configuration

> [!info]+ Key idea
>
> SSH is the main remote administration path on Linux, so its configuration is a critical control. A secure `sshd_config` removes password guessing, disables direct root login, restricts which users and forwarding features are allowed, and uses modern cryptography, while a test mode verifies the file before it is applied.

## Version assumptions

This note assumes Ubuntu 24.04 LTS with OpenSSH 9.6p1 and the file `/etc/ssh/sshd_config`. Confirm the version before copying any directive:

```bash
ssh -V
sshd -T | head -n 20
```

> [!warning]+ Options differ by version
>
> Several SSH directives changed across versions. The `Protocol` directive was removed in OpenSSH 7.6 and must not be used. `ChallengeResponseAuthentication` was renamed to `KbdInteractiveAuthentication` in OpenSSH 8.7; older systems use the former name. Some cipher and MAC names were disabled by default in 9.x. Always validate with `sshd -t` and check the effective configuration with `sshd -T`.

## Why SSH configuration matters

SSH is typically reachable from the network and grants shell access, which makes it a prime target. Automated scanners probe for password authentication, root login, old protocol versions, and weak algorithms. A single permissive directive can undo otherwise good host hardening.

The goals of SSH hardening are:

- Remove guessable credentials by using keys instead of passwords.
- Remove privileged direct login so administration is attributable.
- Reduce the attack surface by restricting users and features.
- Negotiate only modern cryptography.
- Keep an auditable, testable configuration.

The secure policy makes the authentication decision path explicit. The diagram shows which methods are accepted and which are refused before a session is created.

```mermaid
flowchart TD
    C["SSH client connects"] --> M{"Authentication methods presented"}
    M -->|publickey| K{"Valid key for an allowed user?"}
    K -->|Yes| S["Session established and logged"]
    K -->|No| R["Rejected and event logged"]
    M -->|password| P["Refused: PasswordAuthentication no"]
    M -->|keyboard-interactive| I["Refused: KbdInteractiveAuthentication no"]
    P --> E["Connection ends after MaxAuthTries"]
    I --> E
```

The important detail is that only the key path reaches a session. The other paths are refused by policy before any credential is accepted, which is what removes online password guessing.

## Before: an insecure sshd_config

The following fragment shows common insecure values. It is illustrative and combines options that might appear across different files.

```text
# INSECURE /etc/ssh/sshd_config fragment (do not use)
Port 22
Protocol 2
PermitRootLogin yes
PasswordAuthentication yes
PermitEmptyPasswords yes
PubkeyAuthentication no
ChallengeResponseAuthentication yes
X11Forwarding yes
AllowTcpForwarding yes
AllowAgentForwarding yes
PermitTunnel yes
MaxAuthTries 10
LoginGraceTime 120
ClientAliveInterval 0
StrictModes no
LogLevel QUIET
AllowUsers root admin guest
GatewayPorts yes
```

Why each value is dangerous:

- `PermitRootLogin yes` allows direct root login, giving an attacker a guaranteed username and no individual accountability.
- `PasswordAuthentication yes` and `PermitEmptyPasswords yes` permit online guessing and even empty credentials.
- `PubkeyAuthentication no` disables the strongest common authentication method.
- `ChallengeResponseAuthentication yes` enables keyboard-interactive paths that may fall back to passwords.
- `X11Forwarding`, `AllowTcpForwarding`, `AllowAgentForwarding`, and `PermitTunnel` all let a logged-in user pivot or tunnel traffic through the server.
- `MaxAuthTries 10` and `LoginGraceTime 120` give attackers many guesses and a long window per connection.
- `ClientAliveInterval 0` never closes idle sessions.
- `StrictModes no` lets SSH ignore unsafe file and home directory permissions.
- `LogLevel QUIET` suppresses useful authentication logs.
- `AllowUsers root admin guest` leaves a broad and partly unnecessary set of accounts able to attempt login.
- `GatewayPorts yes` lets forwarded ports listen on all interfaces, exposing internal services.
- `Protocol 2` is obsolete in OpenSSH 9.x and will be rejected as an unsupported option.

## After: a secure, annotated sshd_config

The following is a secure reference configuration for a lab server on Ubuntu 24.04. Every directive is annotated. Where a comment explains a trade-off, read it before adopting the value.

```text
# Secure /etc/ssh/sshd_config reference for Ubuntu 24.04 / OpenSSH 9.x
# Validate with: sudo sshd -t   ; inspect effective values with: sudo sshd -T

# --- Network and protocol ---
Port 22                          # listener port; change only with a documented reason
AddressFamily inet               # listen on IPv4 only; remove if IPv6 is required
ListenAddress 192.168.56.10      # bind to the lab interface instead of all interfaces

# --- Host keys ---
HostKey /etc/ssh/ssh_host_ed25519_key   # prefer Ed25519 host keys
HostKey /etc/ssh/ssh_host_rsa_key       # RSA fallback for older clients

# --- Authentication ---
PermitRootLogin no               # no direct root login; use a named user then sudo
PasswordAuthentication no        # no password guessing over SSH
KbdInteractiveAuthentication no   # renamed from ChallengeResponseAuthentication in 8.7
ChallengeResponseAuthentication no # retained only for compatibility with older OpenSSH
PermitEmptyPasswords no          # never accept an empty password
PubkeyAuthentication yes         # require public key authentication
AuthorizedKeysFile .ssh/authorized_keys  # standard key location in the user's home
AuthenticationMethods publickey  # require exactly one method: a key
UsePAM yes                       # integrate PAM account and session checks

# --- Account access ---
AllowUsers labuser               # only this account may attempt SSH login
DenyUsers guest                  # explicit deny for a legacy account
PermitUserEnvironment no         # ignore ~/.ssh/environment supplied by the user

# --- Limits and timeouts ---
MaxAuthTries 3                   # at most three authentication attempts per connection
MaxSessions 4                    # limit multiplexed sessions per connection
LoginGraceTime 30                # 30 seconds to authenticate before disconnect
ClientAliveInterval 300          # probe idle clients every 5 minutes
ClientAliveCountMax 2            # disconnect after two unanswered probes

# --- Forwarding and features ---
X11Forwarding no                 # no X11 forwarding
AllowTcpForwarding no            # no TCP port forwarding through the server
AllowAgentForwarding no          # no SSH agent forwarding
PermitTunnel no                  # no layer 2 or 3 tunnel interfaces
GatewayPorts no                  # forwarded ports never bind to all interfaces
PermitUserRC no                  # ignore user-controlled RC files
AllowStreamLocalForwarding no    # no Unix socket forwarding

# --- Filesystem and privileges ---
StrictModes yes                  # refuse login if home or .ssh permissions are unsafe
ChrootDirectory none             # no chroot by default; set per Match block if needed

# --- Cryptography ---
KexAlgorithms curve25519-sha256,curve25519-sha256@libssh.org,diffie-hellman-group14-sha256
Ciphers chacha20-poly1305@openssh.com,aes256-gcm@openssh.com,aes128-gcm@openssh.com,aes256-ctr,aes192-ctr,aes128-ctr
MACs hmac-sha2-512-etm@openssh.com,hmac-sha2-256-etm@openssh.com,hmac-sha2-512,hmac-sha2-256

# --- SFTP subsystem ---
Subsystem sftp internal-sftp     # use the built-in SFTP implementation

# --- Logging ---
LogLevel VERBOSE                 # log key fingerprints and detailed auth events
SyslogFacility AUTH

# --- Optional MFA block (illustrative; requires pam_google_authenticator) ---
# Match Group mfa-users
#     AuthenticationMethods publickey,keyboard-interactive:pam
#     KbdInteractiveAuthentication yes
```

Directive explanations, grouped by purpose:

- `ListenAddress` binds the daemon to one interface, reducing exposure. Omit it if the server must listen everywhere.
- `HostKey` selects host key files. Ed25519 is preferred; RSA is kept for compatibility.
- `AuthenticationMethods publickey` makes a key mandatory. Requiring two methods here is how MFA is enforced.
- `UsePAM yes` connects SSH to the account and session phases of PAM described in [[Authentication-Configuration]].
- `AllowUsers` and `DenyUsers` restrict which accounts can attempt login, reducing the set of valid usernames.
- `MaxAuthTries`, `LoginGraceTime`, and the `ClientAlive` pair slow guessing and clean up idle sessions.
- The forwarding directives all default to limiting what an authenticated user can do, which contains a compromised session.
- `StrictModes yes` ties SSH security to filesystem permissions; see [[File-System-Security]].
- The `KexAlgorithms`, `Ciphers`, and `MACs` lists remove legacy algorithms while retaining widely supported modern ones.
- `LogLevel VERBOSE` records key fingerprints, which helps investigations.

## Applying the change safely

Follow this sequence exactly on a remote host.

1. Confirm a working key-based login for `labuser` before disabling passwords.
2. Back up the current file: `sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak`.
3. Test syntax: `sudo sshd -t -f /etc/ssh/sshd_config`. A silent return means the syntax is valid.
4. Inspect effective values: `sudo sshd -T | grep -E 'permitrootlogin|passwordauthentication|allowusers'`.
5. Keep one authenticated session open, then reload: `sudo systemctl reload ssh`.
6. From a second terminal, test a new login: `ssh labuser@192.168.56.10`.
7. Verify that root login and password login fail as expected.
8. If anything breaks, restore the backup and reload.

> [!warning]+ Lockout risk
>
> Setting `PasswordAuthentication no` before installing a working key will lock you out. Keep the original session open and have console access available. Consider a scheduled rollback job for high-risk changes.

Expected results:

- `sshd -t` prints nothing on success; on failure it prints the offending line and exits non-zero.
- `sshd -T` shows effective values, for example `permitrootlogin no` and `passwordauthentication no`.
- A password-only login attempt is refused with `Permission denied (publickey)`.

Common errors:

- "Unsupported option" from `sshd -t`: the directive does not exist in your OpenSSH version. Check with `sshd -T` and the manual page.
- "Bad owner or permissions on .ssh/authorized_keys": `StrictModes` is doing its job; fix ownership and mode 0700/0600.
- Valid syntax but no login: the public key is not installed, or `AllowUsers` does not include the account.
- Clients too old for the chosen algorithms: add a compatible algorithm temporarily, update the client, then remove it.

## Verifying the daemon

```bash
sudo sshd -t                                   # syntax check
sudo sshd -T | grep -E 'permitrootlogin|passwordauthentication|kbdinteractiveauthentication|allowusers'
systemctl status ssh --no-pager                # service state
sudo journalctl -u ssh -n 50 --no-pager        # recent auth events
ssh -o PreferredAuthentications=password labuser@192.168.56.10   # should be refused
```

## Advanced considerations

- Match blocks let you apply different rules per user or group, for example allowing SFTP-only access for a transfer account with `ChrootDirectory` and `ForceCommand internal-sftp`.
- Key management matters as much as server settings: protect private keys, use passphrases, and rotate them. See [[Certificate-Management]] for SSH certificate concepts and [[Secrets-Management]] for key storage.
- Bastion hosts centralise SSH access and reduce the number of servers exposed directly, but they become a high-value target requiring their own hardening and monitoring.
- In enterprise environments, short-lived SSH certificates issued by a CA can replace long-lived authorized keys, reducing the burden of key rotation.

## Summary

A secure SSH configuration removes password and root login, restricts accounts and forwarding, uses modern cryptography, and logs verbosely. Every directive has a version-dependent name and behavior, so validate with `sshd -t` and inspect effective values with `sshd -T`. Always install and test a key before disabling passwords, keep an existing session open during changes, and verify that both allowed and denied login paths behave as intended.

## References

- [OpenSSH sshd_config manual page](https://man.openbsd.org/sshd_config) — OpenBSD, current. Accessed 2026-11-23.
- [OpenSSH sshd manual page](https://man.openbsd.org/sshd) — OpenBSD, current. Accessed 2026-11-23.
- [Mozilla OpenSSH security guidelines](https://infosec.mozilla.org/guidelines/openssh.html) — Mozilla, current. Accessed 2026-11-23.
- [CIS Benchmark for Ubuntu — SSH server configuration](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security, current. Accessed 2026-11-23.
- [Linux man-pages: sshd(8) on Debian/Ubuntu](https://man7.org/linux/man-pages/man8/sshd.8.html) — Linux man-pages project, current. Accessed 2026-11-23.
- [NIST SP 800-53 Rev. 5 — Access Control and Audit families](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST, 2020, updated 2022. Accessed 2026-11-23.
