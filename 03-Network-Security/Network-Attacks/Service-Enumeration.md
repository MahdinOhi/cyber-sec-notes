---
title: Service Enumeration
aliases:
  - Service Enumeration
  - Service Version Detection
  - Service Identification
tags:
  - network-security
  - reconnaissance
  - services
  - nmap
type: technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Service Enumeration

> [!info]+ Key idea
>
> Service enumeration identifies what software is actually running on an open port, including the product name and version. Knowing that port 22 is "SSH" is useful; knowing it is "OpenSSH 9.x on Ubuntu" is what turns a port list into a vulnerability hypothesis.

> [!warning]+ Authorized use only
>
> Enumerate only your own lab hosts (for example `192.168.56.10`). Probing services can log your activity and, with aggressive scripts, may crash fragile software. Use safe scripts, keep traffic low, and stay inside an isolated network.

## What service enumeration is

Service enumeration is the reconnaissance step that follows [[Port-Scanning]]. Once open ports are known, the tester determines which application and version owns each port. This is done by:

- Reading banners (see [[Banner-Grabbing]]).
- Sending protocol-specific probes and matching response fingerprints.
- Running safe Nmap Scripting Engine (NSE) scripts.
- Observing behaviour such as error messages and supported protocol features.

The result is a service inventory: port, protocol, product, version, and often the underlying operating system.

## Why it matters

Port numbers are conventions, not guarantees. A service can run on a non-standard port, and a standard port can host a different application. Enumeration resolves that ambiguity. It also supplies the exact version needed to check vulnerability databases, which is why it is a key input to [[Network-Mapping]] and later exploitation decisions.

## Prerequisites

- Port scanning, from [[Port-Scanning]].
- TCP and UDP basics, from [[TCP]] and [[UDP]].
- Familiarity with common application protocols (HTTP, SSH, SMTP) from [[HTTP]], [[HTTPS]], and [[SSH]].
- Basic Nmap use from [[Network-Reconnaissance]].

## Network layer and protocol

Service enumeration is an application-layer (layer 7) activity built on layer-4 connections. Nmap's `-sV` probes open ports by first completing a TCP handshake (or sending UDP datagrams), then sending protocol-specific requests and matching the replies against a fingerprint database.

There is no single packet structure to show because the probes depend on the protocol. What can be shown is the shape of the exchange and the kind of data returned. For example, an HTTP server replies to a request with headers that include a `Server` field.

### Illustrative HTTP service probe and reply

| Exchange step | Direction | Content (illustrative) |
|---|---|---|
| Probe | Scanner to server | `GET / HTTP/1.1` with `Host:` header |
| Reply | Server to scanner | `HTTP/1.1 200 OK`, `Server: Apache/2.4.x`, `X-Powered-By: ...` |
| Fingerprint match | Nmap local | Matches `Apache/2.4.x` to a product and version |

Nmap may also probe unusual ports by sending simple payloads and looking for any response; this is how it identifies a web server running on a non-standard port.

## Communication flow

```mermaid
sequenceDiagram
    participant Scanner as "Lab scanner (Nmap -sV)"
    participant Port22 as "SSH service on lab host"
    participant Port80 as "HTTP service on lab host"
    Note over Scanner,Port22: "Probe an SSH port"
    Scanner->>Port22: "TCP handshake, then read banner"
    Port22-->>Scanner: "SSH-2.0-OpenSSH_9.x"
    Note over Scanner,Port80: "Probe an HTTP port"
    Scanner->>Port80: "TCP handshake, then HTTP request"
    Port80-->>Scanner: "HTTP headers with Server field"
    Note over Scanner: "Match replies to fingerprint database"
```

The diagram shows that enumeration is active and connection-based for TCP services. Each open port receives a small, protocol-appropriate request and the response is classified. The final step happens locally in Nmap's fingerprint database, not on the network.

## Normal versus abnormal flow

Normal clients connect to a service to use it and typically send valid requests. Enumeration probes are unusual in that they often use generic or malformed requests designed to elicit a version-bearing error, and they touch many ports in sequence. Banners that are normal for a service (for example an SSH version string sent at connection start) become intelligence when collected systematically.

## Attack mechanism

The enumeration engine works by:

1. Taking the list of open ports from a scan.
2. Sending one or more probes per port from a probe database.
3. Matching replies by regular expression or pattern to product/version entries.
4. Assigning a confidence level; sometimes the exact version is unknown and Nmap reports a range.
5. Optionally running NSE scripts for deeper detail (for example `ssh-hostkey`, `http-title`).

Banner grabbing ([[Banner-Grabbing]]) is one component of this, but enumeration also uses behaviour that is not a simple banner.

## Security weakness and root cause

Services reveal themselves because interoperability requires it. SSH servers must send a version string to negotiate a protocol; HTTP servers commonly include a `Server` header; many protocols send a greeting on connect. Vendors have historically included detailed version and OS information, which makes fingerprinting easy. Hardening means reducing that detail where possible.

## Impact

- Converts a port list into a precise software inventory.
- Maps directly to known vulnerabilities and exploit availability.
- Reveals default configurations (for example an unauthenticated service) that can be abused later.
- Helps an attacker prioritize the weakest service instead of guessing.

## Detection methods

- Monitor for connections that end quickly after a banner is read, especially across many ports.
- Detect Nmap's probe patterns with IDS signatures tuned to your environment.
- Watch for multiple different protocol probes from one source in a short window.
- Correlate enumeration with the preceding port scan from the same source.

Lab capture filter for connections to a service port:

```bash
# Watch traffic to a lab HTTP service during enumeration
sudo tcpdump -i eth0 -n 'tcp port 80'

# Watch SSH version banners
sudo tcpdump -i eth0 -n 'tcp port 22 and tcp[tcpflags] & tcp-push != 0'
```

Wireshark display filter: `tcp.port == 80 || tcp.port == 22`, then follow the TCP stream to read the banner text.

## Prevention and mitigation

- Remove or genericize version banners where the software allows it (for example set a custom `Server` header).
- Disable unnecessary services and banners entirely.
- Use a reverse proxy or WAF to normalize headers.
- Patch services so that even if the version is known, no known exploit works.
- Rate-limit connection attempts and log quick banner-only connections.
- Deploy an IDS with scan/enumeration signatures and monitor alerts.

## Authorized lab example

Assume Nmap 7.9x on Ubuntu 24.04 and a lab host `192.168.56.10`.

```bash
# Version detection with safe default scripts on known open ports
sudo nmap -sS -sV -sC -p 22,80 192.168.56.10

# Version detection with higher intensity (lab only, may be noisier)
sudo nmap -sV --version-intensity 5 -p 22,80 192.168.56.10

# Grab a banner directly with netcat for a single port
nc -nv 192.168.56.10 22
```

Purpose and flags:

- `-sV` enables version detection probes.
- `-sC` runs the default safe NSE script set, which adds details such as HTTP titles or SSH host keys.
- `--version-intensity 5` raises how many probes Nmap tries; higher values are more thorough but noisier. Values run from 0 (light) to 9 (very aggressive). Use modest values in a lab.
- `nc -nv` opens a raw TCP connection; `-n` avoids DNS resolution and `-v` is verbose. Connecting to an SSH port prints the version banner, then you can close with Ctrl-C.

Expected output (illustrative, Nmap 7.9x):

```text
PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 9.x (Ubuntu Linux)
80/tcp open  http    Apache httpd 2.4.x
```

Errors: "Host seems down" (add `-Pn`); "VERSION" showing only a service name means the fingerprint did not match, which is common for unusual versions. Verification: use Wireshark's "Follow TCP Stream" on the SSH connection to see the raw banner string that Nmap classified.

## Limitations and misconceptions

- Version detection is inference and can be wrong; always corroborate with a second source if the result matters.
- Some services can be configured to hide or fake banners.
- Aggressive probes can affect unstable services; prefer safe scripts.
- A known version does not prove a vulnerability is present; configuration matters.

## Relationship to the rest of this module

Service enumeration extends [[Port-Scanning]] and overlaps [[Banner-Grabbing]] and [[OS-Fingerprinting]]. Its inventory feeds [[Network-Mapping]]. Protocol-level abuse of discovered services is covered in the protocol-attacks section (for example [[DNS-Attacks]] and [[DHCP-Attacks]]).

## References

- [Nmap Reference Guide: Service and Version Detection (-sV)](https://nmap.org/book/man-version-detection.html) — Nmap Project, version 7.9x. Accessed 2026-11-23.
- [Nmap Scripting Engine documentation](https://nmap.org/book/nse.html) — Nmap Project, current. Accessed 2026-11-23.
- [RFC 4253: The Secure Shell (SSH) Transport Layer Protocol](https://www.rfc-editor.org/rfc/rfc4253) — IETF, 2006. Accessed 2026-11-23.
- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110) — IETF, 2022. Accessed 2026-11-23.
- [MITRE ATT&CK: Active Scanning - Vulnerability Scanning](https://attack.mitre.org/techniques/T1595/002/) — MITRE, current. Accessed 2026-11-23.
- [Wireshark User Guide: Following TCP Streams](https://www.wireshark.org/docs/wsug_html_chunked/ChAdvFollowStreamSection.html) — Wireshark, current. Accessed 2026-11-23.
