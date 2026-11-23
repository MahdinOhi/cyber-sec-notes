---
title: SSH File Transfer Protocol
aliases:
  - SFTP
  - Secure FTP
tags:
  - networking
  - application-layer
  - file-transfer
  - ssh
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# SSH File Transfer Protocol

> [!info]+ Key idea
>
> SFTP is the SSH File Transfer Protocol: a secure way to transfer and manage files over a single encrypted [[SSH]] connection on TCP port 22. Despite the similar name, it is not related to [[FTP]] or FTPS, and it inherits SSH authentication and encryption.

## Introduction and purpose

Moving files between computers used to mean [[FTP]], which sends credentials and data in cleartext. [[SSH]] solved the remote-login security problem with encryption, and the SSH File Transfer Protocol (SFTP) extends that same secure connection to file operations.

SFTP is defined in a series of Internet Drafts (`draft-ietf-secsh-filexfer`) rather than a final RFC, but it is a stable, widely implemented standard. It runs as a subsystem of SSH on TCP port 22, so it needs only one open port, and everything, including passwords, commands, and file contents, is encrypted.

A common point of confusion: SFTP is not "FTP over SSH" and it is not FTPS. [[FTP]] is the old two-connection protocol on ports 20 and 21. FTPS is FTP wrapped in TLS. SFTP is a wholly different protocol that uses SSH as its transport. The three are not interoperable.

## How SFTP works

SFTP does not open its own network connection. Instead, the client establishes a normal SSH connection to the server (port 22), authenticates, and then requests the `sftp` subsystem. The SSH connection carries a binary packet protocol for file operations: opening and closing files, reading and writing data, listing directories, renaming, deleting, and setting permissions.

Because it rides inside SSH, SFTP uses the same encryption, integrity checks, and authentication as SSH sessions (see [[SSH]] for the architecture: transport layer, user authentication layer, and connection layer). The connection layer's concept of channels is what allows SFTP to run as a subsystem alongside other SSH services.

```mermaid
sequenceDiagram
    participant C as SFTP client
    participant S as SSH server (port 22)
    C->>S: TCP connect to port 22
    C->>S: SSH version exchange + key exchange
    C->>S: User authentication (password or public key)
    S->>C: Authentication successful
    C->>S: Request "sftp" subsystem (SSH channel)
    S->>C: Subsystem started
    C->>S: SSH_ENCRYPTED(OPEN "/home/alice/report.txt" read)
    S->>C: SSH_ENCRYPTED(HANDLE + file attributes)
    C->>S: SSH_ENCRYPTED(READ handle, offset, length)
    S->>C: SSH_ENCRYPTED(file data)
    C->>S: SSH_ENCRYPTED(CLOSE handle)
    Note over C,S: All packets encrypted inside SSH — no plaintext on the wire
```

The diagram emphasizes the key point: after the SSH connection is established, SFTP requests and file data travel as encrypted SSH packets. A passive observer sees only an SSH connection on port 22.

## Authentication

SFTP has no authentication mechanism of its own; it uses SSH authentication:

- Password authentication: the user's password is sent over the encrypted SSH channel, so it is not visible to a sniffer (unlike [[FTP]]).
- Public key authentication: the client proves possession of a private key, and the server checks it against the public key in the user's `authorized_keys` file. This is generally preferred because keys can be long, randomly generated, and protected with a passphrase, and they avoid sending a reusable password.
- Other SSH methods such as host-based authentication and multi-factor setups are possible.

Server identity is verified with host keys (see [[SSH]]): the client checks the server's key against its `known_hosts` file, which prevents man-in-the-middle attacks on first and subsequent connections.

## Encryption and integrity

All SFTP traffic is protected by the SSH transport layer. Key exchange establishes shared session keys, symmetric ciphers (for example AES-GCM or ChaCha20-Poly1305 in modern OpenSSH) provide confidentiality, and message authentication codes provide integrity. This means:

- Credentials cannot be sniffed.
- File contents cannot be read or altered in transit.
- Commands cannot be injected by an on-path attacker.

This is the fundamental advantage over [[FTP]] and a major reason SFTP replaced it.

## Advantages over FTP

| Aspect | FTP | SFTP |
|---|---|---|
| Ports | 21 plus 20 or dynamic data ports | Single port 22 |
| Credentials | Cleartext | Encrypted by SSH |
| File data | Cleartext | Encrypted by SSH |
| Integrity | None | Message authentication |
| Authentication | Username/password, often anonymous | SSH passwords, keys, multi-factor |
| Firewall friendliness | Difficult (two connections, dynamic ports) | Easy (one port) |
| Protocol basis | RFC 959 (1985) | SSH subsystem (Internet Draft) |

Additional benefits include strong key-based authentication, support for resuming transfers, and good integration with SSH key management and tooling.

## Common OpenSSH commands

The `sftp` client is part of OpenSSH and is installed by default on most Linux and macOS systems, and on Windows 10 and 11.

```bash
# Connect to a server (default port 22) and start an interactive SFTP session
sftp alice@server.example.com

# Connect to a server using a non-standard port (uppercase -P)
sftp -P 2222 alice@server.example.com

# Use a specific private key
sftp -i ~/.ssh/id_ed25519 alice@server.example.com

# Run a single command non-interactively
sftp alice@server.example.com <<EOF
put local.txt /home/alice/remote.txt
get /home/alice/report.pdf
bye
EOF
```

Inside the interactive session, useful commands include `ls`, `cd`, `pwd`, `get` (download), `put` (upload), `mkdir`, `rm`, `rename`, `chmod`, `lls` and `lcd` (local directory operations), and `bye` or `quit` to exit. Prefix a command with `help` to see options. The uppercase `-P` for port is easy to confuse with `-p` in the `scp` command; in `sftp`, `-P` means port.

After connecting, verify the host key fingerprint on first use. The client stores accepted host keys in `~/.ssh/known_hosts`.

## Security and key management

- Prefer public key authentication over passwords, and protect private keys with a passphrase.
- Use a strong key type such as Ed25519 or RSA with at least 3072 bits.
- Keep private keys permissions restrictive (`chmod 600 ~/.ssh/id_ed25519`), and never share them.
- Verify host key fingerprints out of band when connecting to a new server; accepting an unknown key blindly defeats man-in-the-middle protection.
- On the server, disable password authentication and root login once key authentication works (see [[SSH]] hardening), and restrict which users may use the SFTP subsystem.
- For automated transfers, use dedicated service accounts with least-privilege directory access, often combined with chroot jails.
- Note that SFTP protects data in transit, not at rest; the server still stores files and must be secured.

> [!warning]+ Lab boundary
>
> Practice SFTP against your own lab server or a disposable virtual machine. Host key and key management mistakes are easier to learn from in a safe environment.

## Inspecting SFTP in Wireshark

```text
ssh
tcp.port == 22
```

Because SFTP runs inside SSH, Wireshark shows an encrypted SSH connection on port 22. You can see the TCP handshake, SSH version strings (for example `SSH-2.0-OpenSSH_...`), and the key exchange, but not the SFTP commands or file contents. This is the opposite of [[FTP]], where `ftp` filter reveals everything. If the server uses a non-standard port, Wireshark may not label it as SSH automatically; use "Decode As" on the port. See [[SSH]] for the SSH packet structure and filtering.

## Real-world use cases

- Securely uploading website files to a hosting server.
- Automated batch transfers between business partners.
- Managing files on remote servers with graphical clients such as FileZilla, WinSCP, or Cyberduck (all of which support SFTP).
- Replacing legacy FTP in regulated environments that require encryption and auditability.

## References

- [SSH File Transfer Protocol Internet Draft (draft-ietf-secsh-filexfer)](https://datatracker.ietf.org/doc/draft-ietf-secsh-filexfer/)
- [OpenSSH sftp manual page](https://man.openbsd.org/sftp)
- [RFC 4251: The Secure Shell (SSH) Protocol Architecture](https://www.rfc-editor.org/rfc/rfc4251)
- [RFC 4254: The Secure Shell (SSH) Connection Protocol](https://www.rfc-editor.org/rfc/rfc4254)
- [RFC 959: File Transfer Protocol](https://www.rfc-editor.org/rfc/rfc959)
- [IANA: Service Name and Transport Protocol Port Number Registry](https://www.iana.org/assignments/service-names-port-numbers/service-names-port-numbers.xhtml)
