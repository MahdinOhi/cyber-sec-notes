---
title: SSH Hardening
aliases:
  - Secure SSH
  - sshd_config Hardening
  - OpenSSH Security
tags:
  - system-security
  - hardening
  - ssh
  - remote-access
  - linux
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# SSH Hardening

> [!info]+ Key idea
>
> SSH is often the main administrative door into a Linux host, so it deserves the strongest configuration on the machine. Hardening it means using keys instead of passwords, refusing direct root login, allowing only the right users and addresses, keeping the protocol modern, testing the configuration before reload, and adding rate limiting such as fail2ban. Every step must preserve your own access.

## Why SSH needs deliberate hardening

SSH (Secure Shell) is a protocol for encrypted remote login and command execution. Its default installation is designed to work for almost everyone: password authentication is usually enabled, root login may be permitted, and the service listens on all interfaces. Those defaults make it a prime target. Attackers scan the internet and internal networks for port 22, then try default credentials, stolen passwords, and keys with weak passphrases.

A compromised SSH service is especially damaging because it commonly provides an interactive shell with the privileges of the logged-in user, and it is the path administrators use to fix everything else. Losing it during hardening is also a common way to lose the host entirely.

> [!warning]+ SSH changes can break your own access
>
> Editing `sshd_config`, changing the port, or restricting authentication can lock you out, especially on a remote host. Keep an existing SSH session open until the new configuration is verified, have console or out-of-band access available, test with `sshd -t` before reloading, and use an isolated lab on `192.168.56.0/24`. Write the rollback command before making any change.

> [!note+] Division with Module 3
>
> This note explains which SSH decisions to make and why, plus verification and rate limiting. The full line-by-line authoring and auditing of `/etc/ssh/sshd_config`, including include files and match blocks, belongs to Module 3's [[SSH-Configuration]]. Configuration-baseline context is in [[Security-Configuration-Baselines]].

## How SSH authentication works

Understanding the phases makes the hardening options clear:

1. A TCP connection is established to the SSH daemon (`sshd`), normally on port 22.
2. The two sides negotiate a protocol version and cryptographic algorithms (key exchange, encryption, message authentication).
3. The server proves its identity with its host key, which the client checks against `known_hosts`.
4. The client authenticates, commonly with a password or a public key.
5. Once authenticated, a session channel carries a shell or a command.

Key-based authentication uses a key pair: a private key kept by the user and a public key placed in the server's `~/.ssh/authorized_keys`. During authentication the server sends a challenge that only the private key holder can answer correctly. The private key never travels over the network. This is stronger than a password because it is not guessable and is not sent to the server.

Host keys matter too. The first connection to a server asks the user to trust its host key fingerprint. If that trust is given blindly, a man-in-the-middle attack can capture credentials. Good practice is to distribute host keys through configuration management or DNS-based verification where available.

## Inspecting the current configuration

Before changing anything, read the effective configuration rather than the raw file, because `sshd_config` can include other files and later directives can override earlier ones.

```bash
# Purpose: print the effective sshd configuration after all includes.
# Privileges: root or sudo, because the configuration is root-owned.
sudo sshd -T | grep -E '^(permitrootlogin|passwordauthentication|pubkeyauthentication|port|protocol|kbdinteractiveauthentication|allowusers|listenaddress)'

# Test the configuration syntax without applying it:
sudo sshd -t

# Verbose test that prints the config as parsed (useful for debugging):
sudo sshd -T | head -40
```

Illustrative output:

```text
# Example output on Ubuntu 24.04 (illustrative)
permitrootlogin yes
passwordauthentication yes
pubkeyauthentication yes
port 22
kbdinteractiveauthentication no
```

`sshd -t` produces no output on success and an explanatory message on error. Possible errors include `Bad configuration option: PermitRootLoginn` from a typo, and `Missing privilege separation directory: /run/sshd` on some minimal systems. A failed test must be fixed before reload; reloading a broken configuration can leave the daemon unable to accept new connections while existing ones continue.

## Key hardening decisions

The following options in `/etc/ssh/sshd_config` are the core of SSH hardening. Each is a decision with a rationale; Module 3 shows the exact file edits.

| Option | Hardened value | Why |
|---|---|---|
| `PermitRootLogin` | `no` or `prohibit-password` | Prevents direct root login, preserving accountability and removing a guaranteed username |
| `PasswordAuthentication` | `no` | Removes password guessing entirely once keys are in place |
| `PubkeyAuthentication` | `yes` | Enables strong key-based authentication |
| `KbdInteractiveAuthentication` | `no` | Closes keyboard-interactive password-style paths unless MFA requires them |
| `PermitEmptyPasswords` | `no` | Rejects accounts with blank passwords |
| `AllowUsers` or `AllowGroups` | explicit list | Limits which accounts may log in at all |
| `MaxAuthTries` | `3` | Limits guesses per connection |
| `LoginGraceTime` | `30` | Shortens the window for unauthenticated connections |
| `ClientAliveInterval` / `ClientAliveCountMax` | e.g. `300` / `2` | Closes idle sessions |
| `X11Forwarding` | `no` | Removes an often-unneeded feature with its own attack surface |
| `LogLevel` | `VERBOSE` | Records key fingerprints used for authentication |
| `Port` | non-default or 22 with firewall restriction | Reduces noise; not a security control on its own |

> [!important]+ Disable passwords only after keys are proven
>
> Set `PasswordAuthentication no` only after at least one non-root account can log in with a key and sudo works from that session. Test from a second terminal. Changing this setting while your only access is a password is a guaranteed lockout.

### Disabling root login

Root login is dangerous because it gives an attacker a guaranteed username and full privileges on success. It also destroys accountability when shared. The recommended sequence:

1. Create or confirm a named user, for example `labuser`, with sudo rights (see [[User-Account-Hardening]] and [[Privilege-Reduction]]).
2. Install that user's public key in `/home/labuser/.ssh/authorized_keys` with mode `600`, and ensure `.ssh` is `700` and the home directory is not group-writable.
3. From a second terminal, log in as `labuser` with the key and confirm `sudo -l` works.
4. Set `PermitRootLogin no` and reload.
5. Confirm a direct root SSH attempt fails while `labuser` still works.

Rollback: restore `PermitRootLogin prohibit-password` or `yes`, test with `sshd -t`, and reload. `prohibit-password` is a useful middle ground because it allows key-based root login while blocking password guessing, though named accounts remain preferable for accountability.

### Port changes

Changing the SSH port from 22 reduces automated noise but does not provide real security: a scanner can find any open port. Its value is mainly log hygiene. If you change it:

```ini
# Conceptual example; see Module 3's SSH-Configuration for file editing.
Port 2222
```

Then update the host firewall to allow the new port and, importantly, adjust any client configuration and monitoring. Forgetting the firewall rule or client config is a common self-inflicted outage. A better exposure control is to keep port 22 but restrict source addresses in the firewall, as described in [[Firewall-Configuration]].

### Allowing only specific users and addresses

`AllowUsers labuser@192.168.56.0/24` combines an account allowlist with a source-address restriction. This is powerful but easy to misconfigure: an address that changes, such as a VPN pool, can lock out legitimate administrators. Prefer a named group with `AllowGroups ssh-users` plus a firewall restriction, and keep an exception process documented.

## Key management essentials

- Generate keys with a strong algorithm, for example `ssh-keygen -t ed25519 -a 100`. The `-a` flag increases the number of key-derivation rounds for passphrase-protected keys.
- Protect private keys with a passphrase and store them in an agent rather than copying them between machines.
- Use a separate key per administrative destination so a compromise is contained.
- Keep the public key's authorized_keys entry restricted where possible, for example with `from="192.168.56.0/24"` and `no-pty` options for automation keys.
- Remove old keys when an administrator leaves; a dormant key is a permanent backdoor.
- Ensure the server's host keys are unique per host and backed up securely, because they identify the machine.

Module 3's [[SSH-Configuration]] covers the file-level key setup, and Module 3's [[Secrets-Management]] covers storing private material safely.

## Rate limiting with fail2ban

`fail2ban` is a log-watching utility that detects repeated authentication failures and updates firewall rules to block the offending source address for a period of time. It does not replace strong authentication; it reduces brute-force noise and slows credential guessing.

Install and inspect on Ubuntu:

```bash
# Purpose: install fail2ban and check the SSH jail status.
# Privileges: root or sudo.
sudo apt install fail2ban
sudo systemctl enable --now fail2ban

sudo fail2ban-client status sshd
```

Configuration is done in `/etc/fail2ban/jail.local` (a copy of `jail.conf` conventions, which must not be edited directly because upgrades overwrite it). A minimal local override:

```ini
# /etc/fail2ban/jail.local (illustrative lab example)
[DEFAULT]
bantime  = 600
findtime = 600
maxretry = 3
backend  = systemd

[sshd]
enabled = true
port    = ssh
```

Meaning of the settings: `maxretry` is the number of failures allowed within `findtime` seconds before a ban; `bantime` is how long the source is blocked; `backend = systemd` tells fail2ban to read the journal, which pairs with [[Logging-and-Auditing]].

Illustrative status output:

```text
# Example output on Ubuntu 24.04 (illustrative)
Status for the jail: sshd
|- Filter
|  |- Currently failed: 1
|  |- Total failed:     27
|  `- Journal matches:  _SYSTEMD_UNIT=sshd.service
`- Actions
   |- Currently banned: 2
   |- Total banned:     5
   `- Banned IP list:   192.168.56.77 192.168.56.88
```

Useful commands:

```bash
sudo fail2ban-client reload                 # apply configuration changes
sudo fail2ban-client set sshd unbanip 192.168.56.77   # recovery: release a blocked lab IP
sudo fail2ban-client set sshd banip 192.168.56.99     # manually block a lab test address
```

Possible errors: `ERROR: No file(s) found for glob /var/log/auth.log` means the backend does not match the log location; switch to `backend = systemd` on journald-based systems. A jail that never bans usually means the log path or journal match is wrong. Verification: intentionally fail three logins from a lab host and confirm the source appears in `fail2ban-client status sshd`.

> [!warning]+ fail2ban can block legitimate users
>
> An aggressive `maxretry` or long `bantime` can lock out administrators who mistype passwords. Use a whitelist for management addresses (`ignoreip = 127.0.0.1/8 192.168.56.0/24`) and know the `unbanip` command before enabling the jail.

## Verification and logging

After every SSH change:

1. Run `sudo sshd -t` and require success.
2. Reload with `sudo systemctl reload ssh.service`.
3. Keep the existing session open and open a new connection from an allowed client.
4. Confirm the intended denial, for example that a direct root login attempt fails.
5. Review logs: `sudo journalctl -u ssh.service -n 50` should show the new session and any failures.
6. Save the output as evidence for the change record, following [[Hardening-Methodology]].

Windows hosts with the OpenSSH Server feature use a similar `sshd_config` located in `C:\ProgramData\ssh\`, and the same authentication decisions apply. Verify with `Get-Service sshd` and the Event Viewer's OpenSSH operational log.

## Security analysis and common mistakes

SSH attacks include credential stuffing, brute force, stolen private keys, and man-in-the-middle through unverified host keys. Hardening addresses them with keys, restricted accounts, source limits, rate limiting, and good host-key hygiene.

Common mistakes:

- Disabling passwords before key login is verified.
- Leaving `PermitRootLogin yes` in place.
- Forgetting that `KbdInteractiveAuthentication` can provide another password path.
- Assuming a non-default port is a security control.
- Allowing all users with no `AllowUsers` or `AllowGroups` restriction.
- Ignoring file permissions on `authorized_keys` and its parent directories, which makes `sshd` reject the keys.
- Not monitoring SSH logs, so successful compromises go unnoticed.

## Advanced considerations

Harder environments add multi-factor authentication through PAM, certificate-based host authentication so clients do not rely on `known_hosts` prompts, bastion or jump hosts that concentrate access, and short-lived certificates instead of long-lived keys. These are developed in [[Remote-Access-Security]]. High-security deployments also use `MaxSessions`, `AllowTcpForwarding no`, and restricted `authorized_keys` options for automation accounts.

## Summary

SSH hardening replaces passwords with keys, refuses direct root login, restricts which accounts and sources may connect, keeps the configuration modern, and limits brute force with fail2ban. Always test with `sshd -t` before reload, keep an existing session and console access, and verify both allowed and denied connections. Module 3 owns the file-level configuration details; this note owns the security decisions and verification.

## References

- [sshd_config(5) manual page](https://man7.org/linux/man-pages/man5/sshd_config.5.html) — OpenBSD / Linux man-pages project, current. Accessed 2026-11-23.
- [OpenSSH manual pages and documentation](https://www.openssh.com/manual.html) — OpenBSD OpenSSH project, current. Accessed 2026-11-23.
- [Fail2Ban documentation](https://www.fail2ban.org/wiki/index.php/Main_Page) — Fail2Ban project, current. Accessed 2026-11-23.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security, current. Accessed 2026-11-23.
- [OpenSSH Server configuration (Ubuntu Server Documentation)](https://documentation.ubuntu.com/server/how-to/security/openssh-server/) — Canonical, current. Accessed 2026-11-23.
- [NIST SP 800-123: Guide to General Server Security](https://doi.org/10.6028/NIST.SP.800-123) — NIST, 2008. Accessed 2026-11-23.
