---
title: Post Office Protocol version 3
aliases:
  - POP3
  - Post Office Protocol
tags:
  - networking
  - application-layer
  - email
  - protocol
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Post Office Protocol version 3

> [!info]+ Key idea
>
> POP3 is a Layer 7 protocol that lets an email client download messages from a mail server, usually removing them from the server afterward. It uses TCP port 110 (or 995 with implicit TLS) and was designed for a simple download-and-delete model, in contrast to the server-side mailbox model of [[IMAP]].

## Introduction and purpose

SMTP ([[SMTP]]) delivers mail to a server, but it does not let a user read it. The Post Office Protocol version 3 (POP3), defined in RFC 1939 (1996), fills that role for retrieval. POP3 runs at the application layer (Layer 7) over [[TCP]].

POP3 was designed when most people used a single computer and wanted to download their mail to read it locally. Its model is simple: connect, authenticate, list messages, download them, delete them from the server, and disconnect. This is called the download-and-delete model. Because messages are typically removed from the server, POP3 is a poor fit for people who use several devices or want to keep mail organized on the server; [[IMAP]] was created for that.

Ports:

- TCP port 110: standard POP3, cleartext by default.
- TCP port 995: POP3 over implicit TLS (POP3S), assigned by RFC 8314, where TLS starts immediately.

POP3 can also use STARTTLS (RFC 2595) to upgrade a cleartext connection on port 110, though modern guidance prefers implicit TLS on 995.

## The download-and-delete model

In the default POP3 behavior:

1. The client connects and authenticates.
2. It lists the messages waiting in the mailbox.
3. It downloads messages to the local machine, typically with RETR.
4. It marks them for deletion with DELE.
5. When the client issues QUIT, the server permanently removes the marked messages.

A useful variant is "leave mail on server" (often combined with a maximum age), which keeps copies on the server so another device can fetch them. Many clients also use the UIDL command to remember which messages they have already downloaded, avoiding duplicate downloads.

> [!note]+ POP3 vs IMAP
>
> POP3 treats the server as a temporary holding area and the local machine as the real mailbox. IMAP treats the server as the authoritative mailbox and synchronizes clients to it. This difference affects folders, flags, and multi-device use. See [[IMAP]].

## Session states

A POP3 session moves through three states, defined by RFC 1939:

```mermaid
stateDiagram-v2
    [*] --> AUTHORIZATION: TCP connect on port 110/995, server greeting
    AUTHORIZATION --> TRANSACTION: USER + PASS accepted
    AUTHORIZATION --> UPDATE: QUIT before authentication
    TRANSACTION --> UPDATE: QUIT command
    UPDATE --> [*]: Server deletes marked messages, closes connection
```

- AUTHORIZATION: the client must identify itself with USER and PASS (or another SASL mechanism).
- TRANSACTION: the client may issue commands to examine and retrieve messages.
- UPDATE: entered on QUIT; the server deletes messages marked with DELE and closes the connection.

Commands that are not valid in the current state get an error reply.

## Commands and replies

POP3 is a line-oriented text protocol. Replies are either `+OK` (success) or `-ERR` (failure), optionally followed by text.

| Command | State | Purpose |
|---|---|---|
| USER | AUTHORIZATION | Send the username |
| PASS | AUTHORIZATION | Send the password |
| APOP | AUTHORIZATION | Authenticate with a challenge-response hash instead of a plaintext password |
| LIST | TRANSACTION | List message numbers and sizes |
| RETR | TRANSACTION | Retrieve (download) a message by number |
| DELE | TRANSACTION | Mark a message for deletion |
| NOOP | TRANSACTION | Do nothing; used as a keep-alive |
| RSET | TRANSACTION | Undo deletion marks |
| UIDL | TRANSACTION | List unique identifiers for messages |
| TOP | TRANSACTION | Retrieve only the headers and first N lines |
| QUIT | TRANSACTION / AUTHORIZATION | End the session; apply deletions |

A typical exchange (on cleartext port 110, shown for learning purposes):

```text
S: +OK POP3 server ready <1896.697170952@server.example.com>
C: USER alice
S: +OK User accepted
C: PASS secret
S: +OK Maildrop locked and ready
C: LIST
S: +OK 2 messages (320 octets)
S: 1 120
S: 2 200
S: .
C: RETR 1
S: +OK 120 octets
S: (message content follows, terminated by a line with a single period)
S: .
C: DELE 1
S: +OK message 1 deleted
C: QUIT
S: +OK dewey POP3 server signing off
```

Multi-line replies end with a line containing only a period. A dot-stuffing rule (adding an extra dot to lines that begin with a dot) prevents message content from accidentally terminating a reply.

## Limitations

- No server-side folders: POP3 only sees the INBOX, unlike [[IMAP]] folders.
- No synchronization of read/unread flags across devices.
- Messages are normally deleted from the server, so they exist only on the device that downloaded them.
- No server-side search or partial fetch of message parts (TOP is a limited exception).
- Designed for a single client and a single machine.
- No native support for sending mail; SMTP is used for that.

These limitations are why IMAP has largely replaced POP3 for everyday email.

## Security implications

### Cleartext credentials

On port 110 without TLS, USER and PASS are sent in cleartext. Anyone sniffing the connection (see [[HTTPS]] for the same problem on the web) can capture the password. The fix is to use POP3S on port 995 (implicit TLS) or STARTTLS, and to require a successful TLS negotiation before authenticating. RFC 8314 deprecates cleartext mail access and prefers implicit TLS.

### APOP

APOP (RFC 1939) is a simple challenge-response alternative. The server sends a timestamp in its greeting (as seen in the example); the client hashes it with a shared secret and sends the result. This avoids sending the password itself and prevents simple replay. However, APOP uses the MD5 hash, which is considered weak, and it still requires a shared secret in cleartext at setup. TLS is the stronger solution, so APOP is mostly of historical interest.

### Other concerns

- Brute-force attacks against POP3 logins; mitigate with rate limiting and account lockout.
- Information leakage through server banners and error messages.
- Deleting mail is irreversible in the basic model; a misconfigured client can lose messages that exist nowhere else.
- Because POP3 downloads whole messages, a malicious server could deliver large messages to fill a client's disk.

> [!warning]+ Lab boundary
>
> Capture your own POP3 session in a lab to see the plaintext commands. Never sniff or probe someone else's mail server.

## Inspecting POP3 in Wireshark

```text
pop
pop.request.command == "USER"
pop.request.command == "PASS"
tcp.port == 110 || tcp.port == 995
```

The `pop` filter shows the commands and replies, and "Follow > TCP Stream" reveals the whole conversation, including the password on a cleartext connection. On port 995 the traffic is encrypted TLS from the start, so only the SSH-like encrypted stream is visible (in this case TLS, not SSH). Compare with [[IMAP]], which has a richer command set, and [[SMTP]] for the sending side.

## POP3 vs IMAP at a glance

| Feature | POP3 | IMAP |
|---|---|---|
| Default port | 110 (995 with TLS) | 143 (993 with TLS) |
| Mail storage | Downloaded to the client; often deleted from server | Stored on the server |
| Folders | INBOX only | Multiple server-side folders |
| Flags/synchronization | No cross-device sync | Flags and state synchronized |
| Multi-device use | Poor | Good |
| Server-side search | No | Yes |
| Best for | Single device, offline reading | Multiple devices, webmail, mobile |

## Real-world use cases

POP3 is now mostly legacy: some small offices, embedded devices, and applications that need a simple way to pull mail from one mailbox. It still appears where bandwidth or storage on the server is limited, or where a single dedicated machine handles mail.

## References

- [RFC 1939: Post Office Protocol — Version 3](https://www.rfc-editor.org/rfc/rfc1939)
- [RFC 2595: Using TLS with IMAP, POP3 and ACAP](https://www.rfc-editor.org/rfc/rfc2595)
- [RFC 8314: Cleartext Considered Obsolete — Use of TLS for Email Submission and Access](https://www.rfc-editor.org/rfc/rfc8314)
- [RFC 5034: POP3 SASL Authentication Mechanism](https://www.rfc-editor.org/rfc/rfc5034)
- [Wireshark: POP display filters](https://www.wireshark.org/docs/dfref/p/pop.html)
- [IANA: Service Name and Transport Protocol Port Number Registry](https://www.iana.org/assignments/service-names-port-numbers/service-names-port-numbers.xhtml)
