---
title: SSH Cheat Sheet
module: References and Resources
category: Cheat Sheets
resource_type: cheat-sheet
difficulty: intermediate
status: ACTIVE
last_verified: 2026-11-27
tags:
  - cheat-sheet
  - networking
  - ssh
  - remote-access
url: https://man.openbsd.org/ssh
related_modules:
  - 01-Networking-Fundamentals/
  - 02-System-Security/
  - 05-Linux-and-Ethical-Hacking-Tools/
  - 06-Operating-System-Security/
  - 15-References-and-Resources/
---

# SSH Cheat Sheet

> [!info]+ Key idea
>
> SSH is a protocol for secure remote login and command execution over an untrusted network. The OpenSSH client authenticates the server with host keys, authenticates the user with keys or other methods, and encrypts the session.

## 1. Topic and Purpose

The OpenSSH `ssh(1)` manual page describes ssh as a program for logging into a remote machine and executing commands on it, intended to provide secure encrypted communications between two untrusted hosts over an insecure network. X11 connections, TCP ports, and Unix-domain sockets can be forwarded over the secure channel.

SSH uses protocol version 2. The manual lists authentication methods in order: GSSAPI-based, host-based, public key, keyboard-interactive, and password. Public key authentication uses an asymmetric key pair; the server stores the public key in `authorized_keys` and the client proves possession of the private key. The client maintains a database of host keys in `known_hosts` and warns when a host key changes, which helps resist server spoofing and man-in-the-middle attacks.

This cheat sheet gives the client flags, key generation commands, configuration patterns, file transfer tools, port forwarding forms, output, errors, and hardening advice. It is written for lab hosts owned by the reader. Deep protocol design belongs in `01-Networking-Fundamentals/Protocols/`; server hardening belongs in `02-System-Security/` and `06-Operating-System-Security/`.

> [!note]+ Specification family
>
> The SSH architecture is RFC 4251, authentication is RFC 4252, transport is RFC 4253, and the connection protocol is RFC 4254. The OpenSSH manual lists these standards.

## 2. Prerequisites

- A lab SSH server on a host you own, for example `192.168.56.10`.
- An account on that host and a client with OpenSSH installed.
- Basic file permission concepts from `Cheat-Sheets/File-Permissions-Cheat-Sheet.md`.
- Understanding of public key cryptography at a conceptual level.
- Permission to connect to the host. Do not attempt access to unrelated systems.

## 3. Command Summary

| Command | Purpose | Basic syntax |
|---|---|---|
| `ssh` | Connect to a host | `ssh labuser@192.168.56.10` |
| `ssh -p` | Use a non-default port | `ssh -p 2222 labuser@192.168.56.10` |
| `ssh -i` | Use a specific private key | `ssh -i ~/.ssh/lab_ed25519 labuser@192.168.56.10` |
| `ssh -v` | Verbose diagnostics | `ssh -v labuser@192.168.56.10` |
| `ssh <host> <command>` | Run one remote command | `ssh labuser@192.168.56.10 uname -a` |
| `ssh-keygen` | Generate a key pair | `ssh-keygen -t ed25519 -f ~/.ssh/lab_ed25519` |
| `ssh-copy-id` | Install a public key on a lab server | `ssh-copy-id labuser@192.168.56.10` |
| `scp` | Copy files over SSH | `scp file.txt labuser@192.168.56.10:/tmp/` |
| `sftp` | Interactive file transfer | `sftp labuser@192.168.56.10` |
| `ssh -L` | Local port forwarding | `ssh -L 8080:localhost:80 labuser@192.168.56.10` |
| `ssh -R` | Remote port forwarding | `ssh -R 9090:localhost:8080 labuser@192.168.56.10` |
| `ssh -D` | Dynamic SOCKS forwarding | `ssh -D 1080 labuser@192.168.56.10` |
| `ssh -G` | Print effective configuration | `ssh -G labhost` |

## 4. Syntax and Parameters

### Client destination forms

The manual states that the destination can be `[user@]hostname` or a URI of the form `ssh://[user@]hostname[:port]`. If a command is supplied, it runs on the remote host instead of a login shell. Arguments after the command are appended and separated by spaces.

```bash
ssh labuser@192.168.56.10
ssh://labuser@192.168.56.10:2222
ssh labuser@192.168.56.10 'uname -a'
```

### Common client flags

| Flag | Meaning |
|---|---|
| `-4`, `-6` | Force IPv4 or IPv6 |
| `-A`, `-a` | Enable or disable agent forwarding |
| `-C` | Compress all data, useful on slow links |
| `-c cipher_spec` | Select ciphers in order of preference |
| `-D [bind_address:]port` | Dynamic application-level port forwarding, SOCKS4 and SOCKS5 |
| `-F configfile` | Use an alternative configuration file; `none` reads none |
| `-f` | Go to background before command execution |
| `-G` | Print the effective configuration and exit |
| `-i identity_file` | Select a private key file; may be repeated |
| `-J destination` | Connect through a jump host; shortcut for ProxyJump |
| `-l login_name` | Specify the remote user |
| `-N` | Do not execute a remote command, useful for forwarding |
| `-n` | Redirect standard input from `/dev/null` |
| `-o option` | Set a configuration option in config-file format |
| `-p port` | Connect to a specific port |
| `-q` | Quiet mode, suppress most warnings |
| `-t`, `-T` | Force or disable pseudo-terminal allocation |
| `-v`, `-vv`, `-vvv` | Increase verbosity, up to three times |
| `-V` | Print version and exit |
| `-X`, `-Y` | Enable X11 or trusted X11 forwarding |

The manual warns that agent forwarding and X11 forwarding carry risk. A user who can bypass file permissions on the remote host may access the local agent through a forwarded connection. An attacker cannot extract key material from the agent but can perform operations with loaded identities. A jump host with `-J` is described as a safer alternative for many cases.

### Key generation and `authorized_keys`

`ssh-keygen` creates a private key and a public key with a `.pub` suffix. The manual lists default identity filenames including `~/.ssh/id_ecdsa`, `~/.ssh/id_ed25519`, and `~/.ssh/id_rsa`. A passphrase encrypts the private key file.

```bash
ssh-keygen -t ed25519 -f ~/.ssh/lab_ed25519 -C "lab-client-2026"
```

`-t` selects the algorithm, `-f` selects the output file, and `-C` adds a comment. The private key must be readable only by the owner. `ssh` ignores a private key that is accessible by others.

The public key is copied to `~/.ssh/authorized_keys` on the lab server. `ssh-copy-id` automates this on systems where it is available.

```bash
ssh-copy-id -i ~/.ssh/lab_ed25519.pub labuser@192.168.56.10
```

### Client configuration

`~/.ssh/config` stores per-host settings. `/etc/ssh/ssh_config` is the system-wide file. A command-line `-F` overrides both, and `-F none` reads no configuration.

```text
Host lab
    HostName 192.168.56.10
    User labuser
    Port 2222
    IdentityFile ~/.ssh/lab_ed25519
```

With this file, `ssh lab` applies all four settings. `ssh -G lab` prints the effective configuration for verification.

### Port forwarding

`-L [bind_address:]port:host:hostport` forwards a local port to a remote destination. `-R [bind_address:]port:host:hostport` forwards a remote port to a local destination. `-D [bind_address:]port` creates a local SOCKS proxy where the remote host resolves the final destination. Only a superuser can forward privileged ports below 1024. For `-R`, the remote listen socket binds to loopback by default and can be exposed only if the server's `GatewayPorts` option permits it.

```bash
ssh -N -L 8080:localhost:80 labuser@192.168.56.10
```

This listens on local port 8080 and forwards to port 80 on the remote host. `-N` keeps the session open for forwarding without running a command.

### File transfer

`scp` copies files over SSH. `sftp` provides an interactive session. Both rely on the same authentication and host key checks as `ssh`.

```bash
scp ~/notes.txt labuser@192.168.56.10:/tmp/notes.txt
sftp labuser@192.168.56.10
```

Inside `sftp`, useful commands include `ls`, `cd`, `get`, `put`, and `exit`.

## 5. Practical Examples

### Example 1 — Connect with a specific key and port

```bash
ssh -i ~/.ssh/lab_ed25519 -p 2222 labuser@192.168.56.10
```

A successful connection presents a shell prompt on the lab server. Use `-v` if authentication fails.

### Example 2 — Run one command remotely

```bash
ssh labuser@192.168.56.10 'hostname; uptime'
```

The commands run on the remote host and their output is printed locally. Semicolons inside the quoted string are remote shell syntax, not local shell separators.

### Example 3 — Verify host key fingerprint

```bash
ssh-keygen -l -f /etc/ssh/ssh_host_ed25519_key.pub
```

Run on the lab server. The client can compare this fingerprint with the prompt shown on first connection. The manual also documents DNS-based verification with SSHFP records and `VerifyHostKeyDNS ask`.

### Example 4 — Jump through a lab bastion

```bash
ssh -J labuser@192.168.56.5 labuser@192.168.56.10
```

The client first connects to the jump host at `192.168.56.5`, then establishes a forwarding to the final host. Multiple jump hops may be separated by commas.

### Example 5 — Local forwarding to a lab web service

```bash
ssh -N -L 8080:localhost:80 labuser@192.168.56.10
```

While this session is open, a browser on the client connecting to `http://localhost:8080/` reaches the remote web service through the encrypted channel.

### Example 6 — Inspect effective configuration

```bash
ssh -G lab
```

Output includes hostname, user, port, identity file, and all default values after applying `Host` and `Match` blocks. This is useful when a connection behaves unexpectedly.

## 6. Output Format

Illustrative first-connection prompt:

```text
The authenticity of host '192.168.56.10 (192.168.56.10)' can't be established.
ED25519 key fingerprint is SHA256:syntheticvalue.
Are you sure you want to continue connecting (yes/no/[fingerprint])?
```

Illustrative verbose lines:

```text
debug1: Connecting to 192.168.56.10 [192.168.56.10] port 22.
debug1: Connection established.
debug1: Authentications that can continue: publickey,password
debug1: Offering public key: /home/labuser/.ssh/lab_ed25519 ED25519
debug1: Authentication succeeded (publickey).
```

All addresses and fingerprints are synthetic. The manual states that ssh exits with the status of the remote command or 255 if an error occurred.

## 7. Common Errors

| Error | Cause | Fix |
|---|---|---|
| `Connection refused` | No SSH server or wrong port | Check the service and `-p` value |
| `Permission denied (publickey,password)` | Key not accepted or permissions wrong | Check `authorized_keys` and private key permissions |
| `REMOTE HOST IDENTIFICATION HAS CHANGED` | Host key changed | Verify with the server owner; do not blindly delete the entry |
| `Load key ... bad permissions` | Private key readable by others | Set the private key to owner read/write only |
| `Could not resolve hostname` | DNS failure | Use the numeric lab address or add a `Host` entry |
| `Connection timed out` | Network or firewall | Check routing and lab firewall rules |
| `Bind: Address already in use` | Local forwarding port busy | Choose a different local port |
| `AdminDisabled` or unsupported algorithm | Server policy mismatch | Compare client and server configuration in the lab |

## 8. Troubleshooting

1. Confirm the server is listening with `ss -tlnp | grep 22` on the lab server.
2. Confirm network reachability with `ping` from the client.
3. Run `ssh -vvv` to see each stage: DNS, TCP, version exchange, host key, authentication.
4. Check private key permissions with `ls -l ~/.ssh`.
5. Check `authorized_keys` on the server and confirm the public key line is intact.
6. Use `ssh -G labhost` to confirm which configuration is applied.
7. If a host key warning appears, verify the fingerprint out of band before changing `known_hosts`.
8. For forwarding failures, confirm the destination port is open and the local port is free.
9. Record the exact error and verbose output with synthetic data only.

## 9. Security Considerations

- Verify host keys on first connection. A warning about a changed key may indicate a real attack or a legitimate rebuild; confirm before proceeding.
- Protect private keys with a passphrase and strict permissions. `ssh` ignores keys that are group or world accessible.
- Prefer key authentication over passwords where policy allows, and protect keys with an agent only on trusted systems.
- Avoid agent forwarding unless required. The manual explains that a remote user able to bypass socket permissions can use the forwarded agent.
- Disable X11 forwarding when unnecessary; trusted X11 forwarding removes security extension restrictions.
- Use `-J` jump hosts rather than broad network access where possible.
- Restrict root login and disable password authentication on lab servers where appropriate.
- Do not connect to systems outside the authorized lab. Host key prompts are not consent.
- Avoid `StrictHostKeyChecking no` except in disposable lab automation where the risk is understood.

## 10. Related Notes

- [[Netcat-Cheat-Sheet]] — unencrypted comparison to encrypted SSH sessions.
- [[Linux-Commands-Cheat-Sheet]] — shell commands used during a session.
- [[File-Permissions-Cheat-Sheet]] — key and directory permission rules.
- [[TCP-IP-Cheat-Sheet]] — port 22 and TCP behaviour.
- [[PowerShell-Cheat-Sheet]] — Windows client alternatives.

## References

- [ssh(1) OpenBSD manual page](https://man.openbsd.org/ssh) — OpenBSD project, OpenBSD-current, 2 November 2026. Fetched 2026-11-27. Confirmed the synopsis, flags, authentication order, forwarding forms, host key behaviour, files, and exit status.
- [RFC 4251: The Secure Shell (SSH) Protocol Architecture](https://www.rfc-editor.org/rfc/rfc4251.txt) — IETF, January 2006. Listed in the fetched manual; not separately fetched on 2026-11-27.
- [RFC 4252: The Secure Shell (SSH) Authentication Protocol](https://www.rfc-editor.org/rfc/rfc4252.txt) — IETF, January 2006. Listed in the fetched manual; not separately fetched on 2026-11-27.
- [RFC 4253: The Secure Shell (SSH) Transport Layer Protocol](https://www.rfc-editor.org/rfc/rfc4253.txt) — IETF, January 2006. Listed in the fetched manual; not separately fetched on 2026-11-27.
- [RFC 4254: The Secure Shell (SSH) Connection Protocol](https://www.rfc-editor.org/rfc/rfc4254.txt) — IETF, January 2006. Listed in the fetched manual; not separately fetched on 2026-11-27.
- [OpenSSH documentation](https://www.openssh.com/manual.html) — OpenSSH project. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
