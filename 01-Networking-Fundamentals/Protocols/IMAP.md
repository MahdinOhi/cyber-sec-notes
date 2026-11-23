---
title: Internet Message Access Protocol
aliases:
  - IMAP
  - IMAP4
tags:
  - networking
  - application-layer
  - email
  - protocol
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Internet Message Access Protocol

> [!info]+ Key idea
>
> IMAP is a Layer 7 protocol that lets an email client access and manage mail stored on a server. Unlike [[POP3]], it keeps messages and folders on the server and synchronizes state across devices. It uses TCP port 143 or port 993 with implicit TLS, and the current version is IMAP4rev2 (RFC 9051).

## Introduction and purpose

The Internet Message Access Protocol (IMAP) was designed to overcome the limitations of [[POP3]]. Where POP3 downloads mail to a single machine and often deletes it from the server, IMAP treats the server as the authoritative mailbox. The client connects, displays the server's folders and messages, and synchronizes changes such as read status, flags, and deletions back to the server.

This model is what makes modern email work across a phone, a laptop, and a webmail page: all of them see the same folders, the same read/unread state, and the same messages. IMAP was originally specified in RFC 3501 (IMAP4rev1, 2003) and updated as IMAP4rev2 in RFC 9051 (August 2021), which is the current standard. IMAP runs at the application layer (Layer 7) over [[TCP]].

Ports:

- TCP port 143: standard IMAP, cleartext by default; can be upgraded with STARTTLS.
- TCP port 993: IMAP over implicit TLS (IMAPS), assigned by RFC 8314, where TLS begins immediately.

## Server-side mailbox model

In IMAP, the server holds the mail and the client is a view into it. Key consequences:

- Folders (called mailboxes in IMAP terminology) live on the server. The special name `INBOX` is the user's primary mailbox.
- Messages have flags such as `\Seen` (read), `\Answered`, `\Flagged` (starred), `\Deleted`, and `\Draft`. Flags are stored on the server so all clients see them.
- A message can be fetched partially: a client can request just the headers or just one MIME part, which is important for mobile devices on slow links.
- Messages are identified by a unique identifier (UID) that persists across sessions, plus a message sequence number that is relative to the current mailbox. UIDs let a client resynchronize after being offline.

## Connection states

An IMAP session moves through four states, as described in RFC 9051:

```mermaid
stateDiagram-v2
    [*] --> NotAuthenticated: connect, server greeting
    NotAuthenticated --> Authenticated: successful LOGIN or AUTHENTICATE
    Authenticated --> Selected: successful SELECT or EXAMINE of a mailbox
    Selected --> Authenticated: CLOSE or UNSELECT
    Selected --> Selected: another SELECT / EXAMINE
    NotAuthenticated --> Logout: LOGOUT
    Authenticated --> Logout: LOGOUT
    Selected --> Logout: LOGOUT
    Logout --> [*]: connection closed
```

- Not Authenticated: the client must supply credentials before most commands work.
- Authenticated: the user is logged in but must select a mailbox before accessing messages.
- Selected: a mailbox is open; message commands are allowed.
- Logout: the session is ending; the server sends a BYE response and closes the connection.

Commands are tagged with a unique identifier (for example `A0001`), and each command gets a tagged completion response of OK, NO, or BAD. Untagged responses (prefixed with `*`) carry server data such as message counts and flag updates.

## Commands and responses

| Command | Purpose |
|---|---|
| LOGIN / AUTHENTICATE | Authenticate the user (password or SASL mechanism) |
| LIST / LSUB | List available mailboxes |
| SELECT / EXAMINE | Open a mailbox for reading and writing, or read-only |
| CREATE / RENAME / DELETE | Manage mailboxes |
| APPEND | Add a message to a mailbox |
| CHECK / EXPUNGE | Checkpoint / permanently remove messages marked `\Deleted` |
| SEARCH | Search the mailbox for messages matching criteria |
| FETCH | Retrieve message data (headers, body, flags, or parts) |
| STORE | Change flags on a message |
| COPY / MOVE | Copy or move messages between mailboxes |
| UID | Apply a command using UIDs instead of sequence numbers |
| IDLE | Request push notification of mailbox changes |
| LOGOUT | End the session |

A short example:

```text
S: * OK [CAPABILITY IMAP4rev2 ...] Server ready
C: A001 LOGIN alice secret
S: A001 OK LOGIN completed
C: A002 SELECT INBOX
S: * 2 EXISTS
S: * 1 RECENT
S: A002 OK [READ-WRITE] SELECT completed
C: A003 FETCH 1 BODY.PEEK[HEADER]
S: * 1 FETCH (BODY[HEADER] {42}
S: From: bob@example.net
S: Subject: Hello
S: )
S: A003 OK FETCH completed
C: A004 LOGOUT
S: * BYE Logging out
S: A004 OK LOGOUT completed
```

## Synchronization, flags, and IDLE

IMAP keeps client and server in sync in several ways:

- Flags such as `\Seen` are set on the server when a client fetches a message (unless `BODY.PEEK` is used, which avoids marking it read).
- Untagged responses inform clients of changes made by other sessions, such as a new message arriving or a flag changing.
- The UID mechanism (with UIDVALIDITY and UIDNEXT) lets an offline client determine what changed since it last connected and resynchronize without downloading everything.
- IDLE (RFC 2177) is an extension that lets a client keep a connection open so the server can push notifications of new messages or changes immediately, instead of the client polling repeatedly. This reduces delay and battery use on mobile devices.

## Comparison with POP3

| Feature | POP3 | IMAP |
|---|---|---|
| Default port | 110 (995 with TLS) | 143 (993 with TLS) |
| Mail location | Downloaded to client; often deleted from server | Stored on server |
| Folders | INBOX only | Multiple server-side folders |
| Flags and read state | Not synchronized | Synchronized across devices |
| Multi-device use | Poor | Good |
| Partial fetch of messages | No | Yes |
| Server-side search | No | Yes |
| Push updates | No | IDLE extension |
| Bandwidth use | Downloads whole messages | Can fetch only what is needed |
| Server storage requirement | Low | Higher |

## Security implications

- Cleartext by default on port 143: credentials and messages are exposed. Use IMAPS on port 993 (implicit TLS, RFC 8314) or STARTTLS, and require TLS before authentication.
- STARTTLS stripping and downgrade: clients should require encryption rather than negotiate down to cleartext.
- Credential attacks: brute-force login attempts; mitigate with rate limiting, strong authentication, and MFA.
- Because IMAP exposes rich commands, a compromised account can be used to read all mail, set forwarding rules, or send data out; protect accounts with strong credentials and monitor for suspicious activity.
- Server-side storage means the provider (or anyone who compromises it) can access all mail; end-to-end encryption (for example PGP or S/MIME) is the only way to protect content from the server itself, though it is not widely deployed.
- Extensions and capability negotiation can leak server software versions; keep servers patched.

> [!warning]+ Lab boundary
>
> Capture your own IMAP session in a lab to observe tagged commands and responses. Never access or probe someone else's mailbox.

## Inspecting IMAP in Wireshark

```text
imap
imap.request
imap.response
tcp.port == 143 || tcp.port == 993
```

The `imap` filter shows commands and responses with tags such as `A001`. "Follow > TCP Stream" displays the full conversation, including the LOGIN command and password on a cleartext connection. On port 993 everything after the TCP handshake is encrypted TLS, so only the encrypted stream is visible. Compare with [[POP3]] (simpler, download-oriented) and [[SMTP]] (sending).

## Real-world use cases

- Webmail systems (Gmail, Outlook Online) use IMAP for clients that connect directly, while their web interfaces use internal protocols.
- Mobile and desktop mail clients syncing multiple devices.
- Shared mailboxes and corporate email where state must be consistent across users and devices.
- Archiving and compliance systems that need server-side folders and flags.

## References

- [RFC 9051: Internet Message Access Protocol (IMAP) — Version 4rev2](https://www.rfc-editor.org/rfc/rfc9051)
- [RFC 3501: Internet Message Access Protocol — Version 4rev1](https://www.rfc-editor.org/rfc/rfc3501)
- [RFC 8314: Cleartext Considered Obsolete — Use of TLS for Email Submission and Access](https://www.rfc-editor.org/rfc/rfc8314)
- [RFC 2177: IMAP4 IDLE command](https://www.rfc-editor.org/rfc/rfc2177)
- [Wireshark: IMAP display filters](https://www.wireshark.org/docs/dfref/i/imap.html)
- [IANA: Service Name and Transport Protocol Port Number Registry](https://www.iana.org/assignments/service-names-port-numbers/service-names-port-numbers.xhtml)
