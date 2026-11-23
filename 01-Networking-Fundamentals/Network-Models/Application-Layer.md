---
title: Application Layer
aliases:
  - OSI Layer 7
  - Application Layer of the OSI Model
tags:
  - networking
  - network-models
  - osi
  - layer-7
  - application-protocols
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Application Layer

> [!info]+ Key idea
>
> The OSI application layer is the point where network services meet user programs. It provides standardised services such as web resource transfer, name resolution, mail delivery, and file transfer. The programs themselves, including browsers and web applications, sit above this layer and use it.

## Services, not applications

The name is misleading. Layer 7 is not the browser, the mail client, or the game you are playing. Those are application processes (programs running on a host). The application layer is the set of standardised services and protocols that those programs use to communicate over a network.

The distinction matters because a program can do many things that are not networking at all. A browser renders pages, runs scripts, manages history, and displays images. Only a part of its behaviour involves HTTP requests and DNS lookups. That part is the application layer; the rest sits above or outside the OSI model.

ITU-T X.200 describes the application layer as the highest layer, providing the means for application processes to access the OSI environment. RFC 1122 makes a related but broader statement about the internet: its application layer essentially combines the functions of the OSI presentation and application layers. This is one of the major differences between the two models. See [[OSI-vs-TCP-IP]].

## What the layer provides

Application layer protocols define the rules for a specific kind of network service. They typically specify:

- The format of requests and responses.
- The meaning of commands and status codes.
- How names or resources are identified.
- How a client and server begin and end an interaction.
- How errors are reported.

Many application protocols follow a client-server pattern: one side requests a service and the other provides it. Some use peer-to-peer patterns instead. See [[Client-Server-Architecture]] and [[Peer-to-Peer-Architecture]].

The application layer hands its data down to the transport layer through an interface, usually a socket in real systems. It does not handle reliability, addressing, or routing; it relies on TCP or UDP for those services. See [[TCP-and-UDP-Sockets]] and [[Transport-Layer]].

## Common application layer protocols

| Protocol | Service | Default transport | Purpose |
|---|---|---|---|
| HTTP | Web resource transfer | TCP port 80 | Requests and returns web resources |
| HTTPS | Secure web resource transfer | TCP port 443 | HTTP protected by TLS |
| DNS | Name resolution | UDP port 53, also TCP | Converts names to addresses and holds other records |
| SMTP | Mail submission and delivery | TCP port 25 | Sends email between mail servers |
| FTP | File transfer | TCP ports 20 and 21 | Transfers files with separate control and data connections |
| DHCP | Address configuration | UDP ports 67 and 68 | Assigns IP addresses and network settings automatically |
| SNMP | Network management | UDP port 161 | Reads and writes device management information |
| NTP | Time synchronization | UDP port 123 | Synchronises clocks across networks |

These port numbers are IANA assignments and are conventions rather than guarantees; a service can be configured to use a different port. See [[Ports-and-Port-Numbers]] and the IANA registry in the references.

A few examples in more detail:

- [[HTTP]] is a stateless request-response protocol. A client sends a method such as GET and a target URI; a server replies with a status code and a representation of the resource. RFC 9110 is its current semantics specification.
- [[HTTPS]] is not a separate application protocol in the strictest sense; it is HTTP carried over TLS, which supplies confidentiality, integrity, and server authentication.
- [[DNS]] is a distributed directory service. It maps human-readable names to IP addresses and supports many other record types. Most queries use UDP because they are small, while large responses and zone transfers may use TCP.
- [[SMTP]] moves email between servers. A mail client typically submits a message using a related submission protocol, and receiving clients fetch it with POP3 or IMAP.
- [[FTP]] uses two connections: a control connection for commands and a data connection for file content. This design is unusual and creates firewall challenges.

Supporting services such as [[DHCP]], [[SNMP]], and [[NTP]] are also application layer protocols even though users rarely interact with them directly.

## The important caveat: what sits above Layer 7

This is the point that most often causes confusion.

A web browser is not a Layer 7 protocol. The HTML it receives, the CSS that styles it, the JavaScript it executes, the framework a web application is built with, and the business logic on the server are not defined by the OSI model. They are the content and behaviour of the application process that uses Layer 7 services.

The relationship looks like this:

```text
  User
    |
  Browser / web application (rendering, scripting, business logic)  <- above the model
    |
  Application layer services: HTTP, DNS, TLS context              <- Layer 7 (and 6/5 in OSI)
    |
  Transport: TCP or UDP                                            <- Layer 4
    |
  Network: IP                                                      <- Layer 3
    |
  Data Link and Physical: Ethernet, Wi-Fi, signals                 <- Layers 2 and 1
```

So when a security report says "an application layer attack," it may mean either an attack on an OSI Layer 7 protocol (for example, a malformed HTTP request) or an attack on the program above it (for example, SQL injection in application code). Both are called application layer attacks in practice, and the context decides which is meant. The Web Security domain of the vault covers the upper category; this note focuses on the protocol layer.

## Encapsulation context

At the top of the stack, the application layer produces a message (for example, an HTTP request). The transport layer wraps it in a header with port numbers, the network layer wraps that in a datagram with IP addresses, and the data link layer wraps it in a frame. On arrival the process reverses. The full walkthrough, including a web request example, is in [[Data-Encapsulation-and-Decapsulation]]. The names used for each unit are in [[PDUs-Protocol-Data-Units]].

## Security relevance

The application layer is where most user-facing attacks happen, because it is closest to user input and business logic.

- Input validation and injection: untrusted data can be interpreted as commands if the application does not validate and encode it properly.
- Authentication and authorisation: proving who a user is and what they may do is an application responsibility, supported by protocols such as TLS and by directory services.
- Malicious content: email attachments, crafted documents, and scripts exploit applications rather than the network.
- Protocol-specific abuse: DNS spoofing or cache poisoning redirects names; malicious SMTP traffic delivers phishing and malware; open FTP or SNMP services leak information.
- Availability: application exhaustion attacks target server resources rather than network bandwidth.

Defences include secure coding, strict input validation, least privilege, patching, web application firewalls, mail filtering, DNSSEC where appropriate, and careful service configuration. None of these replace lower-layer controls; defence in depth needs all layers. See [[Network-Layering-and-Communication-Flow]] and the Web Security domain.

## Common misconceptions

- "Layer 7 is where my app runs." The app runs on the host; Layer 7 is the network service it calls.
- "All application protocols use TCP." DNS and DHCP use UDP primarily; SNMP and NTP use UDP. The transport choice depends on the service.
- "Port 80 always means HTTP." A port number is a convention, and services can run elsewhere. Scanning and service identification are needed to know what is really listening.

## References

- [ITU-T Recommendation X.200 (07/1994): OSI Basic Reference Model](https://www.itu.int/rec/T-REC-X.200/en), definition of the application layer
- [RFC 1122: Requirements for Internet Hosts — Communication Layers](https://www.rfc-editor.org/rfc/rfc1122), Section 1.1.3 on the internet application layer and its relationship to OSI layers 6 and 7
- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110), the current definition of HTTP and the http/https URI schemes
- [IANA Service Name and Transport Protocol Port Number Registry](https://www.iana.org/assignments/service-names-port-numbers/service-names-port-numbers.xhtml), official port assignments
- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/), for inspecting application layer protocols in captures
