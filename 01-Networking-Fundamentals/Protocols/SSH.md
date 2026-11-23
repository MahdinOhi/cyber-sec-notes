---
title: Secure Shell
aliases:
  - SSH
  - SSH Protocol
tags:
  - networking
  - application-layer
  - remote-access
  - cryptography
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Secure Shell

> [!info]+ Key idea
>
> SSH is a Layer 7 protocol for secure remote login and command execution over TCP port 22. It encrypts the entire session, authenticates the server with host keys and the user with passwords or public keys, and also supports tunneling and secure file transfer through [[SFTP]].

## Introduction and purpose

Before SSH, administrators used remote login tools such as Telnet and rlogin that sent everything, including passwords, in cleartext. SSH (Secure Shell), created by Tatu Ylönen in 1995 and standardized by the IETF in RFC 4251 and related RFCs, replaced them with an encrypted, authenticated alternative.

SSH is an application-layer (Layer 7) protocol that runs over [[TCP]] on port 22. It is used mainly to log into remote machines and run commands, but it is also a general secure transport: it can forward other protocols through encrypted tunnels and carry file transfers via the SFTP subsystem.

The core RFCs are RFC 4251 (architecture), RFC 4252 (authentication), RFC 4253 (transport layer), and RFC 4254 (connection layer). The dominant implementation is OpenSSH.

## Architecture: three layers

SSH is built from three clearly separated layers, which is worth understanding because it explains how features like SFTP and port forwarding fit in.

| Layer | RFC | Responsibility |
|---|---|---|
| Transport layer | RFC 4253 | Server authentication, key exchange, encryption, and integrity; provides a secure byte stream |
| User authentication layer | RFC 4252 | Proves the user's identity to the server (password, public key, and so on) |
| Connection layer | RFC 4254 | Multiplexes the secure connection into logical channels for shell sessions, command execution, forwarded connections, and subsystems such as SFTP |

The transport layer runs first and creates a secure pipe. The authentication layer then uses that pipe to verify the user. Finally, the connection layer carries many independent channels over the authenticated, encrypted connection.

```mermaid
flowchart TD
    A["Application: shell, SFTP, port forwarding"] --> B["Connection layer (RFC 4254): channels"]
    B --> C["User authentication layer (RFC 4252)"]
    C --> D["Transport layer (RFC 4253): encryption + integrity + host auth"]
    D --> E["TCP port 22"]
```

## Connection setup and handshake overview

An SSH connection proceeds in stages:

1. TCP connection: the client connects to the server on port 22 ([[TCP-Three-Way-Handshake]]).
2. version exchange: both sides send a banner such as `SSH-2.0-OpenSSH_9.6`, identifying the protocol version and software.
3. Key exchange (KEX): the sides negotiate algorithms and perform a Diffie-Hellman or elliptic-curve Diffie-Hellman exchange to derive shared session keys. The server presents its host key and proves possession of the corresponding private key, which authenticates the server. A hash of the exchange becomes the session ID.
4. Encryption begins: from this point the connection is encrypted and integrity-protected with symmetric algorithms such as AES-GCM or ChaCha20-Poly1305.
5. User authentication: the client authenticates using a password, a public key, or another method.
6. Connection layer: the client opens channels for a shell, a command, SFTP, or forwarding.

```mermaid
sequenceDiagram
    participant C as SSH client
    participant S as SSH server (port 22)
    C->>S: TCP connect + version banner
    S->>C: Version banner
    C->>S: KEXINIT (algorithm lists)
    S->>C: KEXINIT (chosen algorithms)
    C->>S: Key exchange (ECDH) + host key verification
    Note over C,S: Session keys established; encryption ON
    C->>S: USERAUTH request (public key / password)
    S->>C: USERAUTH_SUCCESS
    C->>S: Open session channel → shell or SFTP subsystem
    S->>C: Channel data (encrypted)
```

## Authentication methods

### Password authentication

The user's password is sent over the encrypted connection, so it cannot be read by a network sniffer. However, passwords can be guessed, so servers should rate-limit attempts and ideally disable password authentication once keys are set up.

### Public key authentication

The client has a private key (kept secret) and the server stores the corresponding public key in the user's `~/.ssh/authorized_keys` file. To authenticate, the client signs a message containing the session ID with its private key; the server verifies the signature with the public key. The private key never leaves the client.

Key types in common use include Ed25519 (recommended, short and strong), ECDSA, and RSA (at least 3072 bits). Private keys should be passphrase-protected. This method is stronger than passwords because a long random key cannot be brute-forced or phished as easily.

### Other methods

SSH also supports host-based authentication, GSSAPI (used with Kerberos), and multi-factor combinations. Key-based auth plus a second factor is common in high-security environments.

## Host keys and known_hosts

Server authentication works through host keys. When a client first connects to a server, it is shown the server's key fingerprint and asked to trust it. If accepted, the key is stored in `~/.ssh/known_hosts`. On later connections, the client compares the server's key to the stored one. If it changes, the client warns about a possible man-in-the-middle attack.

This "trust on first use" model is secure only if the first connection is genuine. For high-value servers, administrators distribute host keys out of band or via SSHFP DNS records with DNSSEC. The related `~/.ssh/authorized_keys` file is on the server and lists client public keys; do not confuse the two files:

- `known_hosts` (client side): servers the client trusts.
- `authorized_keys` (server side): clients allowed to log in.

## Port forwarding

SSH can carry other TCP traffic inside its encrypted connection, a feature called port forwarding or tunneling. There are three forms:

### Local forwarding

```bash
# Forward local port 8080 to the remote host's port 80, via the SSH server
ssh -L 8080:localhost:80 alice@server.example.com
```

Connecting to `localhost:8080` on your machine sends traffic through the SSH tunnel to `localhost:80` as seen from the server. Useful for reaching a service that is only available on the remote network.

### Remote forwarding

```bash
# On the server, port 9090 forwards back to local port 3389
ssh -R 9090:localhost:3389 alice@server.example.com
```

This opens a port on the remote server that forwards back to a service on your local machine. Useful for exposing a local service temporarily, for example to access your home machine from work.

### Dynamic forwarding

```bash
# Create a SOCKS proxy on local port 1080
ssh -D 1080 alice@server.example.com
```

Your applications can use `localhost:1080` as a SOCKS proxy, and SSH forwards connections to their final destinations from the remote server. This is a simple, secure proxy for browsing on an untrusted network.

> [!warning]+ Policy risk
>
> Port forwarding can bypass firewall rules and network monitoring. Many organizations restrict it. Only use it on systems and networks you are authorized to use.

## Secure file transfer context

SSH carries file transfer in two main ways:

- [[SFTP]]: the SSH File Transfer Protocol, a subsystem offering a rich set of file operations over one encrypted connection.
- SCP (secure copy): an older, simpler command for copying files, historically based on a different protocol but now implemented over SFTP in modern OpenSSH.

SSH is also the transport for remote commands, Git operations over SSH, and automated configuration management.

## Security hardening

Common hardening steps for an SSH server (in `/etc/ssh/sshd_config`):

```ini
# /etc/ssh/sshd_config — illustrative hardening settings
Port 22
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
AllowUsers alice bob
MaxAuthTries 3
X11Forwarding no
ClientAliveInterval 300
```

- Disable root login and use ordinary accounts with `sudo`.
- Prefer public key authentication; disable password authentication once keys work.
- Restrict which users and groups may log in.
- Limit authentication attempts and use rate limiting or tools such as fail2ban.
- Keep OpenSSH updated and use strong algorithms; disable legacy protocols and weak ciphers.
- Change the default port only as a minor noise-reduction measure, not as a real defense.
- Use multi-factor authentication for high-value access.
- Monitor logs for failed logins and unusual forwarding requests.

> [!warning]+ Lockout risk
>
> Disabling password authentication before confirming key-based login works can lock you out. Always test a key-based session before changing the setting.

## Common attacks

- Brute-force and credential stuffing against password authentication; mitigated by keys, rate limiting, and MFA.
- Stolen private keys; mitigated by passphrases, good file permissions, and hardware tokens.
- Man-in-the-middle attacks when host key changes are ignored; mitigated by verifying fingerprints.
- Scanner enumeration of the SSH version banner, which reveals the software and version for targeted exploits; keep software patched and consider banner reduction.
- Abused port forwarding to pivot inside a network; restrict `AllowTcpForwarding` and monitor.

## Inspecting SSH in Wireshark

```text
ssh
tcp.port == 22
ssh.protocol
```

Wireshark shows the TCP handshake, the SSH version banners, the key exchange messages, and then encrypted protocol traffic. After encryption starts, the contents of authentication, commands, and forwarded data are not visible. If SSH runs on a non-standard port, use "Decode As" to have Wireshark interpret it as SSH. Compare this with [[FTP]], where credentials are visible in cleartext.

## Real-world use cases

- Remote administration of Linux and Unix servers.
- Secure Git operations (`git@github.com:...` uses SSH).
- Tunneling database or web traffic through a bastion host.
- Automated backups and configuration management over an encrypted channel.
- File transfer via [[SFTP]] in place of [[FTP]].

## References

- [RFC 4251: The Secure Shell (SSH) Protocol Architecture](https://www.rfc-editor.org/rfc/rfc4251)
- [RFC 4252: The Secure Shell (SSH) Authentication Protocol](https://www.rfc-editor.org/rfc/rfc4252)
- [RFC 4253: The Secure Shell (SSH) Transport Layer Protocol](https://www.rfc-editor.org/rfc/rfc4253)
- [RFC 4254: The Secure Shell (SSH) Connection Protocol](https://www.rfc-editor.org/rfc/rfc4254)
- [OpenSSH sshd_config manual page](https://man.openbsd.org/sshd_config)
- [Wireshark: SSH display filters](https://www.wireshark.org/docs/dfref/s/ssh.html)
