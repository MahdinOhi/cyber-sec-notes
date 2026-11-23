---
title: Simple Mail Transfer Protocol
aliases:
  - SMTP
  - SMTP Protocol
tags:
  - networking
  - application-layer
  - email
  - protocol
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Simple Mail Transfer Protocol

> [!info]+ Key idea
>
> SMTP is the Layer 7 protocol used to send email. It uses TCP port 25 for server-to-server relay, ports 587 (STARTTLS) and 465 (implicit TLS) for submission from a user's client, and relies on DNS MX records to find the recipient's mail server. It is a text-based, store-and-forward protocol.

## Introduction and purpose

The Simple Mail Transfer Protocol (SMTP) moves email from one machine to another. It is defined in RFC 5321 (2008), which consolidated earlier specifications back to RFC 821 (1982). SMTP runs at the application layer (Layer 7) over [[TCP]] and is text-based: commands and replies are readable lines of ASCII.

SMTP's job is sending and relaying mail, not storing it for users to read. Retrieval is handled by [[POP3]] or [[IMAP]]. A useful mental model is that SMTP pushes mail between servers, while POP3 and IMAP pull mail from a server to a user.

Ports:

- TCP port 25: the original and still-standard port for server-to-server mail relay and historically for submission.
- TCP port 587: the standard message submission port (RFC 6409), normally used with STARTTLS.
- TCP port 465: originally registered as "smtps" and later revoked, then formally assigned by RFC 8314 as the "submissions" port for implicit TLS (TLS from the first byte). RFC 8314 recommends implicit TLS and supports both 465 and 587 during transition.

## Mail flow: MUA, MSA, MTA, MDA

Sending an email involves several roles:

- MUA (Mail User Agent): your email client or webmail app, which composes the message.
- MSA (Mail Submission Agent): the service that accepts mail from the MUA, usually on port 587 with authentication.
- MTA (Mail Transfer Agent): a mail server that relays mail toward the destination using SMTP; also called an SMTP server.
- MDA (Mail Delivery Agent): the final component that places the message into the recipient's mailbox, where [[POP3]] or [[IMAP]] can retrieve it.

```mermaid
sequenceDiagram
    participant U as Sender's MUA
    participant A as MSA (port 587)
    participant R as Recipient's MTA (port 25)
    participant D as MDA / mailbox
    U->>A: Submit message (SMTP AUTH + STARTTLS)
    A->>R: Relay message (SMTP, port 25)
    Note over A,R: A uses DNS MX record to find R
    R->>D: Deliver to local mailbox
    Note over D: Recipient reads via IMAP or POP3
```

Between the MSA and the recipient's MTA, there may be several intermediate MTAs, each accepting the message and forwarding it onward. This is the store-and-forward design: each hop stores the message until it can pass it to the next hop, which makes email resilient to temporary outages.

## Envelope vs header

A key concept is the difference between the SMTP envelope and the message header:

- The envelope is the information exchanged during the SMTP conversation: the `MAIL FROM` address and the `RCPT TO` address(es). Routers use these to deliver the message, and they can differ from what the user sees.
- The header is part of the message content, with fields such as `From`, `To`, `Subject`, and `Date`. These are what the recipient's client displays.

Because the two are separate, the visible `From` header can be forged (spoofing) while the envelope still reveals the actual sender. This distinction is the basis of email authentication checks: SPF checks the envelope sender's domain, while DKIM signs parts of the header and body.

```text
From: Alice <alice@example.com>
To: Bob <bob@example.net>
Subject: Meeting tomorrow
Date: Mon, 23 Nov 2026 09:00:00 +0000

Hello Bob,
See you tomorrow.
```

## An SMTP conversation

SMTP is a request/reply protocol: the client sends a command, and the server replies with a three-digit code and text. Replies follow the same class pattern as FTP: 2xx means success, 3xx means "send more", 4xx means temporary failure, and 5xx means permanent failure.

```text
S: 220 mail.example.com ESMTP ready
C: EHLO client.example.net
S: 250-mail.example.com
S: 250-STARTTLS
S: 250-AUTH PLAIN LOGIN
S: 250 HELP
C: STARTTLS
S: 220 Ready to start TLS
   ... TLS handshake occurs; connection becomes encrypted ...
C: EHLO client.example.net
S: 250-mail.example.com
S: 250 HELP
C: MAIL FROM:<alice@example.com>
S: 250 OK
C: RCPT TO:<bob@example.net>
S: 250 OK
C: DATA
S: 354 End data with <CRLF>.<CRLF>
C: From: Alice <alice@example.com>
C: To: Bob <bob@example.net>
C: Subject: Meeting tomorrow
C:
C: Hello Bob.
C: .
S: 250 OK: queued as 12345
C: QUIT
S: 221 Bye
```

Important commands:

| Command | Purpose |
|---|---|
| EHLO / HELO | Greet the server and request extended SMTP features; EHLO is the modern form |
| STARTTLS | Upgrade the connection to TLS encryption |
| AUTH | Authenticate the submitting user (on the submission port) |
| MAIL FROM | Specify the envelope sender |
| RCPT TO | Specify one envelope recipient; repeat for multiple recipients |
| DATA | Begin sending the message content, terminated by a line containing only a period |
| RSET | Abort the current transaction |
| QUIT | End the session |

## Store-and-forward and retries

When an MTA cannot deliver a message because the next hop is down, it queues the message and retries later. SMTP uses 4xx replies to signal "try again", and 5xx replies for permanent failures such as a nonexistent mailbox. This queueing is why email can take time to arrive and why a temporary failure does not immediately bounce a message back to the sender.

## STARTTLS and port 465

Classic SMTP is cleartext, so passwords and messages can be sniffed and modified. There are two ways to add TLS:

- STARTTLS (RFC 3207): the client connects in cleartext to port 25 or 587, issues `STARTTLS`, and then performs a TLS handshake to upgrade the connection. If the server does not advertise STARTTLS, a naive client might fall back to cleartext, which enables downgrade or stripping attacks.
- Implicit TLS on port 465 (RFC 8314): TLS starts immediately on connection, with no cleartext phase. RFC 8314 prefers this for submission and recommends that clients and servers support both mechanisms during transition.

For relay between MTAs, opportunistic TLS is common but not always enforced, which is why additional protections (MTA-STS, DANE) exist to require TLS for specific domains.

## SPF, DKIM, and DMARC

These email authentication mechanisms rely on DNS ([[DNS]]):

- SPF (Sender Policy Framework, RFC 7208): a TXT record lists which servers may send mail for a domain. The receiving server checks the connecting server's IP against the envelope sender's domain.
- DKIM (DomainKeys Identified Mail, RFC 6376): the sending server signs parts of the message with a private key; the receiver verifies using a public key published in DNS. This detects modification in transit.
- DMARC (RFC 7489): a TXT record tells receivers how to handle messages that fail SPF or DKIM and requests failure reports. It also aligns the domains used by SPF/DKIM with the visible `From` header, which addresses spoofing.

Together they reduce spoofing and phishing, but they do not encrypt messages and are not a substitute for TLS.

## Open relays and spam

An open relay is an SMTP server that accepts mail from anyone and relays it to anyone. Spammers abuse open relays to hide the origin of their messages. Modern mail servers are configured by default to relay only for authorized users or domains, and administrators test for open relay status. Other anti-spam tools include reputation lists (DNSBLs), greylisting, rate limiting, and content filtering.

## Security implications

- Cleartext by default: without TLS, credentials (on submission) and message content are exposed. Enforce TLS and prefer implicit TLS on 465.
- STARTTLS stripping: an attacker who removes the STARTTLS advertisement can force cleartext. Clients should require TLS rather than opportunistically use it; MTA-STS and DANE help for relay.
- Spoofing and phishing: the `From` header is easy to forge; SPF, DKIM, DMARC, and user education mitigate this.
- Open relays and spam: misconfiguration enables abuse and can get a server blacklisted.
- Header injection: untrusted input placed into mail headers can add recipients or headers; validate all input.
- Information leakage: SMTP banners and `VRFY`/`EXPN` commands reveal server software and valid users; disable unnecessary commands.

> [!warning]+ Lab boundary
>
> Operate a mail server only in an isolated lab. Sending test mail or probing relays on systems you do not own is abusive and often illegal.

## Inspecting SMTP in Wireshark

```text
smtp
smtp.req.command == "MAIL"
smtp.req.command == "RCPT"
smtp.response.code
tcp.port == 25 || tcp.port == 587 || tcp.port == 465
```

The `smtp` filter shows the conversation, including the envelope addresses and, with STARTTLS, where encryption begins. After the TLS handshake, commands and message content are no longer visible. Use "Follow > TCP Stream" to read the full dialogue up to the encryption point. Compare with [[POP3]] and [[IMAP]] for the retrieval side.

## Real-world use cases

- Sending email from clients and web applications.
- Server-to-server mail delivery across the internet.
- Notification systems (alerts, password resets, receipts).
- Mailing lists and automated reporting.

## References

- [RFC 5321: Simple Mail Transfer Protocol](https://www.rfc-editor.org/rfc/rfc5321)
- [RFC 6409: Message Submission for Mail](https://www.rfc-editor.org/rfc/rfc6409)
- [RFC 8314: Use of TLS for Email Submission and Access](https://www.rfc-editor.org/rfc/rfc8314)
- [RFC 3207: SMTP Service Extension for Secure SMTP over TLS](https://www.rfc-editor.org/rfc/rfc3207)
- [RFC 7208: Sender Policy Framework (SPF)](https://www.rfc-editor.org/rfc/rfc7208)
- [RFC 6376: DomainKeys Identified Mail (DKIM) Signatures](https://www.rfc-editor.org/rfc/rfc6376)
- [RFC 7489: Domain-based Message Authentication, Reporting, and Conformance (DMARC)](https://www.rfc-editor.org/rfc/rfc7489)
