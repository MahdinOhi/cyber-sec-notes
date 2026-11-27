---
title: "RFC 4251 — The Secure Shell (SSH) Protocol Architecture"
module: References and Resources
category: Documentation
resource_type: rfc
difficulty: intermediate
status: ACTIVE
last_verified: 2026-11-27
tags:
  - rfc
  - ssh
  - remote-access
  - proposed-standard
  - cryptography
url: https://www.rfc-editor.org/rfc/rfc4251
related_modules:
  - 11-Identity-and-Access-Management
  - 03-Network-Security
---

# RFC 4251 — The Secure Shell (SSH) Protocol Architecture

> [!info]+ Key idea
>
> RFC 4251 describes the architecture of SSH: a transport layer for server authentication and confidentiality, a user authentication layer, and a connection layer that multiplexes channels over one encrypted tunnel.

## Verified identification

The metadata below was checked on the RFC Editor info page and the RFC text on 2026-11-27.

| Field | Verified value |
|---|---|
| RFC number | 4251 |
| Exact title | The Secure Shell (SSH) Protocol Architecture |
| Publication date | January 2006 |
| Authors | T. Ylonen, C. Lonvick (editor) |
| Standardization status | Proposed Standard |
| Obsoletes | No obsoletes relationship is listed |
| Updated by | RFC 8308, RFC 9141 |
| Official text | https://www.rfc-editor.org/rfc/rfc4251 |
| Official info page | https://www.rfc-editor.org/info/rfc4251 |

> [!note]+ One document in a set
>
> RFC 4251 is the architecture document. The transport layer, user authentication layer, and connection layer each have their own RFC. This note describes the architecture; consult the companion documents when implementing a specific layer. The info page lists RFC 8308 and RFC 9141 as updating this document.

## Why SSH has a layered architecture

SSH was designed to replace remote login tools that sent credentials and session data in clear text. Rather than defining one monolithic protocol, the working group split it into three layers, each with a clear job. The architecture document explains the split and the notation used by the rest of the set.

The design goal stated in the document is to improve security in a way that is easy to deploy, even at the cost of absolute security. That tradeoff appears most clearly in host key verification: the protocol allows the check to be skipped because a widely deployed public key infrastructure did not exist at the time. The document explicitly warns that skipping verification is not recommended and creates man-in-the-middle risk.

## The three components

```mermaid
flowchart TD
  A["Application or interactive session"] --> B["Connection Protocol: logical channels"]
  B --> C["User Authentication Protocol: client to server auth"]
  C --> D["Transport Protocol: server auth, confidentiality, integrity"]
  D --> E["Reliable data stream, usually TCP"]
```

The transport protocol provides server authentication, confidentiality, and integrity, and it may provide compression. It usually runs over a TCP connection but can run over any reliable data stream.

The user authentication protocol authenticates the client-side user to the server and runs over the transport layer. The connection protocol multiplexes the encrypted tunnel into logical channels and runs over the user authentication layer.

A client sends a service request after the transport connection is established. A second service request follows user authentication. This design allows new protocols to be defined later and to coexist with the original three.

## Host keys and trust models

Every server host should have a host key, and a host may have several keys using different algorithms. The host key is used during key exchange so the client can confirm it is talking to the correct server. The client needs prior knowledge of that public key.

The document describes two trust models:

- A local database maps each host name as typed by the user to a public host key. This requires no central infrastructure, but the database can be burdensome to maintain.
- A certification authority signs host keys. The client stores only the CA root key and verifies any certified host key. This eases maintenance but places significant trust in the central infrastructure.

The protocol also permits first connection without verification. This protects against passive eavesdropping but not against an active man-in-the-middle. Implementations are advised to make a best effort to check host keys, for example by accepting a key on first use, saving it, and comparing it on later connections. Fingerprints derived from a hash of the public key give users another way to verify out of band.

> [!warning]+ Trust on first use
>
> Accepting an unknown host key automatically is the default in many clients. That behavior is a usability choice, not a security guarantee. In `11-Identity-and-Access-Management/`, study how StrictHostKeyChecking and key distribution change this risk.

## Extensibility and algorithm naming

SSH was built to evolve. Organizations may want private encryption, authentication, or key exchange methods. Central registration of every extension is cumbersome, but no registration at all causes identifier conflicts. The solution is textual names with two forms:

- Names without an at-sign are reserved for IETF consensus and must be registered with IANA. Examples include `3des-cbc`, `sha-1`, `hmac-sha1`, and `zlib`.
- Names of the form `name@domainname` are locally defined extensions. The part after the at-sign must be a fully qualified domain name controlled by the party defining the name.

All names are case-sensitive, printable US-ASCII strings no longer than 64 characters. They must not contain commas, whitespace, or control characters. This naming scheme is still visible in modern SSH algorithm strings and in client configuration files.

## Data type representations

The architecture document defines the primitive types shared by all SSH documents. These types are a prerequisite for reading the transport and connection specifications.

| Type | Representation |
|---|---|
| byte | An arbitrary 8-bit value. Fixed arrays are written byte[n]. |
| boolean | One byte. Zero is false, one is true. All nonzero values must be interpreted as true. |
| uint32 | 32-bit unsigned integer in network byte order. |
| uint64 | 64-bit unsigned integer in network byte order. |
| string | A uint32 length followed by that many octets. Can contain arbitrary binary data. |
| mpint | Multiple precision integer in two's complement form, stored as a string. |
| name-list | A uint32 length followed by comma-separated names. |

The string type is used for both binary values and text. Internal names use US-ASCII, while text that might be displayed uses UTF-8. Terminating null characters are not used. The mpint rules require stripping unnecessary leading zero or 255 bytes, which is a detail that matters when implementing interoperability tests.

## Message numbers

SSH packets carry message numbers from 1 to 255, allocated in ranges:

- 1 to 19: transport layer generic messages.
- 20 to 29: algorithm negotiation.
- 30 to 49: key exchange method specific.
- 50 to 59: user authentication generic.
- 60 to 79: user authentication method specific.
- 80 to 89: connection protocol generic.
- 90 to 127: channel related.
- 128 to 191: reserved for client protocols.
- 192 to 255: local extensions.

Numbers from 0 to 191 are allocated by IETF consensus, and 192 to 255 are reserved for private use. This table explains why packet captures show message types in familiar numeric ranges.

## Security considerations

The document gathers security considerations from all three layers. Key themes include:

- Random numbers must be cryptographically secure and have sufficient entropy. If entropy is unavailable, refusing to run is preferable to proceeding.
- Control characters in displayed messages should be replaced with safe sequences to avoid terminal attacks.
- The "none" cipher and "none" MAC exist for debugging only and must not be used in production.
- Sequence numbers are 32 bits, so rekeying is required before they wrap. The transport document recommends rekeying after one gigabyte of data.
- Perfect forward secrecy is possible with Diffie-Hellman key exchange, and ephemeral parameters should be erased after use.
- Traffic analysis can reveal information such as password length, so padding and ignore messages may be used.
- The protocol does not eliminate covert channels, and denial of service is only partly addressed.

These points connect to `04-Cryptography/` for the primitive concepts and `03-Network-Security/` for defensive practice.

## Policy configuration

The protocol allows full negotiation of encryption, integrity, key exchange, compression, and public key algorithms. Encryption, integrity, public key, and compression algorithms can differ for each direction of a connection. That flexibility is powerful but requires clear local policy.

The document lists policy issues that every implementation should address in its configuration mechanisms. These include the preferred algorithm in each category, the public key and key exchange methods used for host authentication, the authentication methods required for each user, and the operations a user may perform through the connection protocol. The document also warns that a server should not be allowed to start sessions or run commands on the client machine, and that agent forwarding must not be allowed unless explicitly requested.

Port forwarding is another policy decision. Which TCP ports may be forwarded, and by whom, is a local matter that often interacts with firewall rules. In `03-Network-Security/`, treat SSH forwarding as a controlled capability rather than an inherent feature.

## Channels in the connection protocol

The connection protocol multiplexes the encrypted tunnel into channels. Standard methods exist for interactive shell sessions, executing a command, and forwarding arbitrary TCP/IP ports or X11 connections. Each channel has a local identifier and a remote identifier, and flow control is per channel.

This is why one SSH connection can carry a shell, a file transfer, and a forwarded port at the same time. The architecture document does not specify channel message formats, but it defines the ranges of message numbers used for channel-related messages. Reading a packet capture with the message number table in hand makes the structure much easier to follow.

## Localization and character sets

Although SSH does not often display text, several places can carry text to a user. The document requires the character set to be specified explicitly where applicable. Most displayed data uses ISO-10646 UTF-8, and a language tag may accompany it. Terminal session data is different: the terminal emulation type, such as `vt100`, implicitly determines the character set and encoding.

Internal names used to identify algorithms are never displayed and must be in US-ASCII. User names are inherently constrained by what the server accepts, but when displayed they must be encoded in UTF-8. These details matter when debugging interoperability problems across systems with different locale settings.

## Study path

Read Section 1 and Section 4 first to understand the three layers and the host key trust models. Then read Section 5 for shared data types and Section 6 for algorithm naming. Finish with Section 9 for security considerations. A productive exercise is to capture a local SSH handshake and label the transport, authentication, and connection phases using the message number ranges.

## Practical observation

```bash
# Show the algorithms a local client offers
ssh -Q cipher
ssh -Q key

# Verify a host key fingerprint without connecting interactively
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub

# Inspect a verbose handshake against a local lab server
ssh -vvv -o StrictHostKeyChecking=no labuser@127.0.0.1
```

The last command is for an isolated lab because it disables host key checking. In a production environment, never disable that check. Compare the verbose output with the layer order in the diagram above.

## Relationship to other RFCs

RFC 4251 is updated by RFC 8308 and RFC 9141. The transport, user authentication, and connection layers are defined in companion RFCs in the same set. Within this vault, compare [[RFC-4120-Kerberos]] for an alternative authentication architecture and [[RFC-9846-TLS-1-3]] for the transport security used by HTTPS. Metadata can be reproduced with [[Parse-RFC-Metadata]]; the index is [[RFC-Index]].

## Limitations and common misconceptions

- This RFC does not define the wire format of SSH packets. It defines architecture, terminology, and shared types.
- It is a Proposed Standard.
- It predates modern algorithm guidance, so current cipher recommendations come from later documents and local policy.
- The document's example algorithms, such as 3DES and SHA-1, are historical. Do not copy them into a modern configuration.

## Related vault notes

- `11-Identity-and-Access-Management/`: key-based authentication, certificates, and access control.
- `03-Network-Security/`: man-in-the-middle defense and host key distribution.
- `15-References-and-Resources/Cheat-Sheets/SSH-Cheat-Sheet.md`: command and configuration reference.

## References

- [RFC 4251: The Secure Shell (SSH) Protocol Architecture](https://www.rfc-editor.org/rfc/rfc4251) — RFC Editor, January 2006. Accessed 2026-11-27.
- [RFC 4251 info page](https://www.rfc-editor.org/info/rfc4251) — RFC Editor, status and update information. Accessed 2026-11-27.
- [RFC Editor home](https://www.rfc-editor.org/) — IETF. Accessed 2026-11-27.
