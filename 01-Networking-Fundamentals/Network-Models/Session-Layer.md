---
title: Session Layer
aliases:
  - OSI Layer 5
  - Session Layer of the OSI Model
tags:
  - networking
  - network-models
  - osi
  - layer-5
  - sessions
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Session Layer

> [!info]+ Key idea
>
> The OSI session layer manages the conversation between two applications: whose turn it is to speak, how to resume after an interruption, and how to mark progress in a long transfer. The internet has no separate session layer; those jobs are absorbed by applications, TCP connections, and TLS session state.

## What Layer 5 is supposed to do

The transport layer delivers a byte stream between two processes. The session layer, in the OSI reference model, organises what happens in the conversation that uses that stream. ITU-T X.200 lists functions such as establishing and releasing a session connection, managing the dialogue, and synchronising data exchange.

Think of a long telephone call between two people who are reading a document to each other. They need to agree on who reads next, they may say "I lost you, continue from paragraph seven," and they may pause and resume. Those are session layer ideas in human form. The data itself is handled by lower layers; the session layer manages the structure of the exchange.

Its three classic functions are dialog control, token management, and synchronization with checkpoints.

## Dialog control

Dialog control decides the direction and timing of communication. In a half-duplex dialogue, only one participant transmits at a time, and the participants take turns. In a full-duplex dialogue, both may transmit simultaneously. The session layer can also manage turn-taking explicitly, for example by allowing one side to request the turn and the other to grant it.

This is more abstract than the physical layer's half-duplex and full-duplex, which describe a shared transmission medium. Here the question is about the logic of the application conversation. A request-response protocol such as HTTP is naturally turn-taking at the application level, even though the underlying TCP connection is full duplex. See [[Full-Duplex-Half-Duplex-and-Simplex]] and [[HTTP]].

## Token management

In the OSI session service, a token is a temporary permission to perform a particular action. Only one participant holds a given token at a time, which prevents both sides from trying to do the same thing at once. Examples in the OSI session protocol include a data token (permission to send data) and a release token (permission to end the session). A participant may pass the token to the other side when its turn ends.

This idea was important in early distributed systems, where applications needed a formal way to coordinate actions over a network. It is largely historical now.

> [!note]+ Not the same token
>
> The Token Ring token defined by IEEE 802.5 is a Layer 2 mechanism for controlling access to a shared ring. It controls which device may put a frame on the medium. The OSI session token controls which application may perform an action in a dialogue. Similar name, completely different layer.

## Synchronization and checkpoints

This is the most practical of the session layer ideas. A very long transfer, such as a large file or a database load, is vulnerable to interruption. Without checkpoints, a failure near the end forces the whole transfer to restart.

The session layer solves this by inserting synchronisation points (checkpoints) into the data stream:

1. The sender marks a checkpoint at a defined point in the transfer.
2. Both sides record that they have reached the checkpoint.
3. If the connection fails, the session is re-established and both sides agree to continue from the last confirmed checkpoint rather than from the beginning.
4. Data already acknowledged before that point is not sent again.

The trade-off is overhead. More frequent checkpoints mean less repeated work after a failure but more control messages during normal operation. Fewer checkpoints reduce overhead but increase the amount of data that must be resent.

Modern protocols implement the same idea in their own ways. A download manager that resumes a file from a byte offset, a backup system that restarts from the last verified block, and a message queue that redelivers only unacknowledged records are all applying checkpoint thinking, even though none of them is "using the OSI session layer."

## Real-world mapping

No widely deployed protocol implements a clean, standalone OSI Layer 5. Several real mechanisms perform similar work:

- Remote procedure call (RPC): an RPC system hides a network call behind what looks like a local function call. It maintains a call context, matches replies to requests, and can define behaviour for lost or duplicate calls. That is session-like coordination. The classic ONC RPC specification is RFC 1831. RPC is not a separate note in the current roadmap, so its details stay here and in the Module 03 protocol notes.
- NetBIOS: IBM's Network Basic Input/Output System provides named communication endpoints and session services for applications on a local network. NetBIOS over TCP/IP (RFC 1001 and RFC 1002) carries those sessions across an IP network. It is a historical but influential example of a real session service.
- TLS session context: before application data flows, TLS negotiates cryptographic algorithms and keys. The negotiated state is called a session, and it can be resumed so a later connection avoids a full handshake. TLS 1.2 supported resumption with a session identifier or a session ticket; TLS 1.3 replaced that with PSK-based resumption using tickets. This is security context, not general dialog control, which is why some authors loosely place TLS at Layer 5 or 6 while others place it at the application boundary. See [[HTTPS]].
- Application-level sessions: a web login, a shopping cart, or a database connection is often called a "session." These are state maintained by an application on top of HTTP or TCP, at Layer 7 or above. They are not OSI Layer 5 sessions.

## Why TCP/IP has no separate session layer

RFC 1122 describes the internet protocol suite as having four layers and states that its application layer essentially combines the presentation and application layers of the OSI model. It does not define a session layer at all.

The reasons are practical:

- TCP already provides a connection: an ordered, reliable byte stream with a defined start and end. For most applications, that is all the "session" structure needed.
- The extra functions were pushed upward. Turn-taking, checkpoints, login state, and resume logic are application responsibilities, where they can be tailored to the task.
- Security context was handled by TLS where needed, rather than by a general-purpose session protocol.
- The OSI session protocol was complex and never saw broad implementation, so there was no implementation to inherit.

> [!important]+ Keep these four ideas separate
>
> | Concept | Where it lives | What it actually provides |
> |---|---|---|
> | OSI session layer | Reference model Layer 5 | Dialog control, tokens, checkpoints (mostly theoretical today) |
> | TCP connection | Layer 4 | Reliable, ordered byte stream between two ports |
> | TLS session | Between transport and application | Negotiated security parameters and fast resumption |
> | Web or application session | Above the model | User state such as login, cart, and preferences |

Calling all four "sessions" is common, but they are not the same thing. A TCP connection can exist with no login session; a login session can move across several TCP connections; and a TLS session can be resumed on a new connection.

## Security relevance

Even without a dedicated layer, session concepts matter to defenders.

- Session hijacking: stealing or predicting a session identifier lets an attacker take over an authenticated application session. This is an application-layer attack in practice, but the name reflects the session concept. Defenses include TLS, secure cookie attributes, rotating identifiers after login, and expiry.
- Session fixation: an attacker forces a victim to use a known session identifier, then reuses it after login. Generating a new identifier at authentication prevents this.
- TLS resumption: session tickets carry state that must be protected and rotated. Stolen or replayed ticket material undermines the security of resumed connections.
- Checkpoint integrity: if a protocol resumes from a checkpoint, the checkpoint must be authenticated. Otherwise an attacker could forge progress information and cause data loss or duplication.

## Common misconceptions

- "TCP is the session layer." No. TCP is Layer 4. It provides a connection, but not dialog control or application checkpoints.
- "HTTPS sessions are OSI Layer 5." No. TLS carries security state and HTTPS carries application state; neither is a pure OSI session service.
- "Layer 5 does not exist, so it is useless to learn." It is useful as a vocabulary item for describing dialog and resynchronisation behaviour, and for understanding why some documentation places TLS or RPC in this region of the stack.

## References

- [ITU-T Recommendation X.200 (07/1994): OSI Basic Reference Model](https://www.itu.int/rec/T-REC-X.200/en), definition of the session layer and its services
- [RFC 1122: Requirements for Internet Hosts — Communication Layers](https://www.rfc-editor.org/rfc/rfc1122), Section 1.1.3 on the internet protocol suite and its layer names
- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446), Section 2.2 on resumption and PSK tickets
- [RFC 1831: RPC: Remote Procedure Call Protocol Specification Version 2](https://www.rfc-editor.org/rfc/rfc1831)
- [RFC 1001: Protocol Standard for a NetBIOS Service on a TCP/UDP Transport](https://www.rfc-editor.org/rfc/rfc1001)
