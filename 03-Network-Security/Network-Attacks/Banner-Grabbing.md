---
title: Banner Grabbing
aliases:
  - Banner Grabbing
  - Service Banner Collection
  - Greeting Capture
tags:
  - network-security
  - reconnaissance
  - services
  - tcp
type: technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Banner Grabbing

> [!info]+ Key idea
>
> Banner grabbing is the simple act of connecting to a service and reading the greeting text it sends. That greeting often contains the product name, version number, and sometimes the operating system, making it the fastest way to identify a service.

> [!warning]+ Authorized use only
>
> Grab banners only from your own lab hosts (for example `192.168.56.10`). Each connection is logged by the service and visible to network monitoring. Keep traffic minimal, use private ranges, and never probe third-party systems.

## What a banner is

Many network services send a short text greeting as soon as a client connects, before any login or request. This is the banner. Examples:

- SSH servers send `SSH-2.0-OpenSSH_9.x` immediately (RFC 4253).
- FTP servers send a `220 ...` welcome line (RFC 959).
- SMTP servers send `220 mail ... ESMTP ...` (RFC 5321).
- HTTP servers include a `Server:` header in responses (RFC 9110).

Banner grabbing means capturing that text. It is one part of [[Service-Enumeration]] and the most direct source of version information for [[OS-Fingerprinting]].

## Why it matters

A banner turns an anonymous port into an identified piece of software. Knowing the exact version lets a tester search vulnerability databases for known issues and decide what to test next. It also helps defenders: the same banner tells an administrator which services are exposing version details that should perhaps be hidden.

## Prerequisites

- TCP connections and the handshake, from [[TCP]] and [[TCP-Three-Way-Handshake]].
- Basic application protocols, from [[SSH]], [[HTTP]], and [[DNS]].
- Port scanning, from [[Port-Scanning]], to find the ports worth probing.
- Basic `nc` (netcat) use on Ubuntu 24.04.

## Network layer and protocol

Banner grabbing operates at the application layer (layer 7) over a TCP connection. There is no special packet format; the "banner" is just the first application-layer data the server sends after the connection is established.

A typical exchange looks like this:

| Step | Direction | Bytes on the wire (illustrative) |
|---|---|---|
| 1 | Client to server | TCP SYN to port 22 |
| 2 | Server to client | TCP SYN-ACK |
| 3 | Client to server | TCP ACK (handshake complete) |
| 4 | Server to client | ASCII text `SSH-2.0-OpenSSH_9.x\r\n` |
| 5 | Client to server | TCP FIN (close) |

For protocols that do not send a greeting spontaneously (such as HTTP), the client sends a minimal request first and reads the response headers, including `Server:` and `X-Powered-By:`.

Banner formats are defined by their own protocol specifications: SSH in RFC 4253, FTP in RFC 959, SMTP in RFC 5321, HTTP in RFC 9110. There is no single "banner packet" standard across all services.

## Communication flow

```mermaid
sequenceDiagram
    participant Collector as "Lab collector (netcat)"
    participant SSH as "SSH service on lab host"
    participant HTTP as "HTTP service on lab host"
    Note over Collector,SSH: "Greeting sent automatically"
    Collector->>SSH: "TCP handshake to port 22"
    SSH-->>Collector: "SSH-2.0-OpenSSH_9.x"
    Collector->>SSH: "TCP FIN"
    Note over Collector,HTTP: "Request needed to trigger response"
    Collector->>HTTP: "TCP handshake to port 80"
    Collector->>HTTP: "GET / HTTP/1.0"
    HTTP-->>Collector: "HTTP/1.1 200 OK + Server header"
    Collector->>HTTP: "TCP FIN"
```

The diagram shows the two common patterns. SSH and FTP volunteer a banner on connect; HTTP requires a request. In both cases the collector closes the connection immediately after reading the identifying text, which is why banner collection appears in logs as very short sessions.

## Normal versus abnormal flow

Normal clients read the banner as part of a real login or request and then continue. A banner-grabbing client connects, reads only the greeting, and disconnects. That short session pattern, repeated across many ports or hosts, is the abnormal behaviour defenders look for.

## Attack mechanism

The mechanism is deliberately simple:

1. Establish a TCP connection to an open port (from [[Port-Scanning]]).
2. Read the initial data the server sends.
3. If needed, send a minimal protocol request to trigger a response.
4. Parse the text for product and version strings.
5. Close the connection and repeat.

Nmap's `-sV` automates this with a large probe database (see [[Service-Enumeration]]). Manual tools such as `nc` or `telnet` work for simple cases.

## Security weakness and root cause

Services broadcast their identity to support protocol negotiation and client compatibility. SSH must exchange version strings to negotiate encryption (RFC 4253). HTTP servers commonly advertise their software by convention. Vendors historically included detailed build information. This openness is a design choice, not a bug, but it leaks exactly the data an attacker wants.

## Impact

- Provides exact product and version strings that map to known vulnerabilities.
- Reveals the operating system in some banners (for example OpenSSH on Ubuntu).
- Can expose misconfigurations, such as a default server page or a debug header.
- Feeds [[Network-Mapping]] and [[OS-Fingerprinting]] with reliable data.

## Detection methods

- Log short-lived connections that transfer only a few bytes and then close.
- Detect repeated connections to many ports from one source in a short window.
- Use IDS signatures for common banner probes (for example a bare `GET / HTTP/1.0`).
- Monitor for Nmap-style probe sequences.

Lab capture filter:

```bash
# Watch a lab SSH service for short banner-only connections
sudo tcpdump -i eth0 -n 'tcp port 22'

# Capture HTTP requests and responses on the lab interface
sudo tcpdump -i eth0 -n -A 'tcp port 80'
```

`-A` prints packet contents as ASCII, so the banner text is visible. Wireshark's "Follow TCP Stream" on the same connection shows the full exchange. Display filter: `tcp.port == 22 || tcp.port == 80`.

## Prevention and mitigation

- Configure services to hide or genericize version banners where supported (for example a custom HTTP `Server` header, or `Banner none` in sshd_config).
- Remove unnecessary `X-Powered-By` and similar headers.
- Patch services so that exposed version information does not translate into a working exploit.
- Rate-limit and log short connection bursts.
- Use a reverse proxy to normalize headers presented to the internet.
- Note that some protocols require banner exchange; you can reduce detail but rarely remove it entirely.

## Authorized lab example

Assume a lab host `192.168.56.10` with SSH on 22 and HTTP on 80, and Ubuntu 24.04 tooling.

```bash
# Read an SSH banner with netcat (Ctrl-C or close after the greeting)
nc -nv 192.168.56.10 22

# Trigger an HTTP response header manually
printf 'GET / HTTP/1.0\r\n\r\n' | nc -nv 192.168.56.10 80

# Let Nmap do banner-based version detection with safe scripts
sudo nmap -sS -sV -sC -p 22,80 192.168.56.10
```

Purpose and flags:

- `nc -nv` opens a raw TCP connection without DNS resolution and with verbose output. For SSH, the server greets you immediately; close after reading.
- The `printf` pipe sends a minimal HTTP/1.0 request to provoke a response. The `\r\n\r\n` sequence is the required blank line ending an HTTP request.
- Nmap `-sV` reads banners and matches fingerprints; `-sC` adds safe scripts. See [[Service-Enumeration]].

Expected output (illustrative): `SSH-2.0-OpenSSH_9.x` for the first command, and HTTP headers such as `HTTP/1.1 200 OK` and `Server: Apache/2.4.x` for the second. Nmap prints a VERSION column with the matched product.

Errors: "Connection refused" means no service is listening on that port; "Host seems down" in Nmap means discovery failed (use `-Pn` on a known lab host); netcat may need `netcat-openbsd` installed via `sudo apt install netcat-openbsd`.

Verification: capture with the tcpdump `-A` filter during the manual probes and confirm the banner text appears in the capture as plain ASCII.

## Limitations and misconceptions

- Many modern services hide or fake banners, so a missing version does not mean a missing vulnerability.
- Banners can be misleading: a service may report a version different from the binary actually running.
- Protocols without a greeting need a request, and malformed requests may be logged as errors.
- Banner grabbing is identification only; it does not test whether a vulnerability is exploitable.

## Relationship to the rest of this module

Banner grabbing is a sub-technique of [[Service-Enumeration]] and supports [[OS-Fingerprinting]] and [[Network-Mapping]]. It follows [[Port-Scanning]] in the recon workflow described in [[Network-Reconnaissance]].

## References

- [RFC 4253: The Secure Shell (SSH) Transport Layer Protocol](https://www.rfc-editor.org/rfc/rfc4253) — IETF, 2006. Accessed 2026-11-23.
- [RFC 959: File Transfer Protocol](https://www.rfc-editor.org/rfc/rfc959) — IETF, 1985. Accessed 2026-11-23.
- [RFC 5321: Simple Mail Transfer Protocol](https://www.rfc-editor.org/rfc/rfc5321) — IETF, 2008. Accessed 2026-11-23.
- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110) — IETF, 2022. Accessed 2026-11-23.
- [Nmap Reference Guide: Service and Version Detection](https://nmap.org/book/man-version-detection.html) — Nmap Project, version 7.9x. Accessed 2026-11-23.
- [netcat-openbsd man page](https://manpages.debian.org/bookworm/netcat-openbsd/nc.1.en.html) — Debian, current. Accessed 2026-11-23.
