---
title: Banner Grabbing
aliases:
  - Banner Analysis
  - Service Banner Reading
tags:
  - penetration-testing
  - enumeration
  - fingerprinting
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Enumeration Concepts
difficulty: beginner
---

# Banner Grabbing

> [!info]+ Key idea
>
> Banner grabbing reads the text a service sends when a client connects. It is the fastest way to learn a product name and version, but a banner is a self-reported claim that must be corroborated before it supports a finding.

> [!warning]+ Authorized labs only
>
> Connect only to lab hosts you own or systems covered by written permission. A raw connection creates a log entry. Do not use banner data to harvest credentials or personal information.

## 1. Fundamentals: What a Banner Is

A banner is a short text string that a service sends at the start of a connection. It is the digital equivalent of a greeting. SSH sends a version line. FTP sends a welcome message. SMTP sends a 220 status line. Many HTTP servers send a `Server` header with every response. The purpose of a banner is to tell the client which protocol and implementation it is talking to.

Banner grabbing is the act of opening a connection and reading that greeting. It requires no authentication and no special tools in its simplest form. A tester can use a raw TCP client, a web client, or a scanner. The result is a line of text that may contain a product name, a version number, an operating system hint, or a policy notice.

The value is speed. A banner often answers two questions in one step: what service is this, and which release is it running. That is why banner grabbing sits at the front of service enumeration. [[Service-Enumeration]] uses banners as one input among several. [[Version-Detection]] treats banners as a first pass before deeper probes.

A banner is also a claim made by the service. The operator can change it. A security administrator may strip the version from the string. A developer may leave a default banner from a template. A tester therefore records a banner as observed text, not as verified truth. The habit of writing the exact string protects the report.

Terminology for this topic is small. A greeting is the first unsolicited message. A response header is data returned after a request. A version string is the portion that names a release. A default banner is the one shipped by the vendor. A customized banner has been changed by the operator.

Use cases include quick inventory, lab teaching, and vulnerability triage. A tester who sees an old version in a banner has a lead to investigate. A defender who removes version banners reduces passive information leakage. Students use banner exercises to learn raw protocol interaction.

### Historical Context

In early networking, banners were the primary way to identify services. A tester connected with telnet and read the greeting. There was no signature database and no automated version detection. The technique was simple and effective because servers announced themselves openly. Over time, administrators learned that banners help attackers. Many hardened services now suppress or alter them. Modern scanners compensate with probe databases, but the banner is still the first thing they read. This history explains why the skill remains useful even though it is no longer sufficient.

### Legal and Operational Notices

Some banners are not technical at all. A mail server may print a legal notice. A login service may display an authorized-use warning. These strings still matter. They tell the tester that the operator has configured the service deliberately. That fact suggests that other settings may also be customized, including version suppression. A tester records the notice as a configuration observation.

Operational notices can also contain hostnames, support addresses, or internal domain names. These are useful leads for later enumeration. The tester records them without acting on them. A support address is not a target. An internal domain name may guide a DNS query that is already inside scope. The distinction is kept explicit in the evidence log.

A warning banner has defensive value. It documents that access is restricted. In many jurisdictions, such a notice supports the authorized-use policy. The tester does not interpret the legal effect. The tester records that the notice was present and includes it in the service notes.

## 2. Core Theory: What Banners Reveal

A banner can reveal several classes of information. The protocol family is the most basic. `SSH-2.0` tells the tester that the service speaks Secure Shell version 2. The product name is next. `OpenSSH` names the implementation. The version follows. `8.9p1` names the release. A distribution suffix such as `Ubuntu-4` names the package build.

Some banners reveal more. An FTP greeting may include a site name. An SMTP greeting may include the mail server hostname. An HTTP header may include the application framework through `X-Powered-By`. A web server may include a session cookie name that identifies a product. Each detail adds context.

Banners can also reveal policy. A legal notice may state that only authorized users may connect. A mail server may advertise STARTTLS support. An SSH server may state which authentication methods are available. These are configuration facts with security relevance.

The limits are equally important. A banner may be false. A service may report a version that was changed by a backported patch. A load balancer may generate the banner, not the backend server. A honeypot may present a fake banner to attract attention. The tester never concludes from a banner alone.

Confidence grows through corroboration. When a banner, a protocol probe, and a client inventory agree, the fact is strong. When they conflict, the tester records the conflict. [[False-Positives-and-False-Negatives]] explains how unsupported conclusions become false findings.

### Signal and Noise

Not every line of text is useful. A welcome message may contain marketing language. A version string may be buried in a long notice. A tester learns to separate signal from noise by reading the structured part first. Status codes and protocol prefixes are signals. Free-form prose is usually noise.

Noise also appears when a service sends nothing. Some services wait for a request before replying. An HTTP server sends headers only after a GET or HEAD request. A database may require a handshake packet. The tester must know which protocols greet and which wait. Sending the correct request is part of the skill.

### Banners in Encrypted Protocols

Encryption changes when a banner can be read. SSH sends its version before encryption starts. TLS hides application data until the handshake completes. An HTTPS server therefore does not send an HTTP header until the tester completes the handshake and sends a request. A scanner that only performs the TLS handshake sees the certificate and cipher information, not the web server banner.

SMTP with STARTTLS shows the same pattern. The initial greeting is plain text. After the client requests STARTTLS, the connection becomes encrypted. The extension list from EHLO is visible before encryption. The subsequent dialogue is not. The tester records which part of the exchange was observed.

A tester must not assume that a hidden banner means a hidden service. The service is still present. The tester records the protocol and the fact that the application layer was not visible. [[Version-Detection]] explains how deeper probes work when the protocol allows them.

## 3. Technical Internals: How Banners Are Produced

Banners come from server configuration. A daemon reads a configuration file at startup and stores the string in memory. When a connection arrives, the server writes the string to the socket. The string is part of the protocol. The client reads it as the first data.

SSH format is defined by the protocol. The line begins with `SSH-` followed by the protocol version, a hyphen, and the software version. An optional comment follows a space. The specification requires this exchange before encryption. That makes SSH banners unusually reliable.

FTP format begins with a three-digit code. `220` means the service is ready. The text after the code is free-form. Many servers include the product name and version. Some include only a generic message.

SMTP format also begins with a three-digit code. `220` means the mail transfer agent is ready. The text often includes the hostname and the product. Sending `EHLO` produces a multiline reply listing extensions. Those lines reveal capabilities such as STARTTLS and AUTH (authentication).

HTTP is request-driven. A `GET / HTTP/1.1` request produces a status line and headers. The `Server` header often names the product. The `X-Powered-By` header often names the runtime. A redirect may reveal an internal hostname. HTTPS requires a TLS (Transport Layer Security) handshake before the request can be sent.

### Banner Formats by Protocol

The table below summarizes common banner sources.

| Protocol | Trigger | Typical first data |
|---|---|---|
| SSH | Connect | `SSH-2.0-OpenSSH_8.9` |
| FTP | Connect | `220` plus welcome text |
| SMTP | Connect | `220` plus hostname |
| POP3 | Connect | `+OK` plus greeting |
| IMAP | Connect | `* OK` plus greeting |
| HTTP | GET or HEAD | Status line and headers |
| MySQL | Connect | Binary handshake with version |
| Redis | Connect, send INFO | Version and configuration text |

Binary protocols deserve special mention. A MySQL handshake is not plain text. Reading it with a raw client produces unreadable characters. The tester uses a protocol-aware tool. Full tool documentation is in `05-Linux-and-Ethical-Hacking-Tools/`. This note explains the meaning of the data, not the tool syntax.

The following diagram shows how a banner becomes a recorded fact.

```mermaid
flowchart TD
  A["Open TCP port"] --> B["Open raw connection"]
  B --> C["Read initial data or send request"]
  C --> D["Extract protocol prefix"]
  D --> E["Extract product and version"]
  E --> F["Compare with deeper probe result"]
  F --> G{"Results agree"}
  G -->|Yes| H["Record as corroborated fact"]
  G -->|No| I["Record conflict and investigate"]
```

The diagram ends in a decision. A tester who stops before that decision has only a clue, not evidence.

### Tools and Raw Sockets

A raw TCP client is the simplest banner tool. It opens a connection and prints every byte the server sends. The tester reads the output and closes the connection. This gives complete control over timing. It also requires the tester to know when to send a request. A web server waits for a request, so a raw connection to port 80 produces silence until the tester sends `GET / HTTP/1.0`.

A scanner automates the same process across many ports. It stores the raw reply and applies signature matching. The advantage is consistency. The disadvantage is that the tester may not see the exact bytes. For a disputed result, the tester repeats the check with a raw client and records the exact output. That habit resolves conflicts between tools.

Some protocols need a protocol-aware client. Databases speak binary formats that a raw client cannot display meaningfully. The tester uses the appropriate client tool. Full tool documentation belongs in `05-Linux-and-Ethical-Hacking-Tools/`. This note explains how to interpret the result, not how to install the tool.

## 4. Practical Implementation: Banner Grabbing in a Lab

The lab uses `192.168.56.0/24`. The target VM is `192.168.56.10`. Open ports are known from [[Port-Enumeration]]. A snapshot exists. The lab is isolated from production networks.

```bash
# Read the SSH banner directly.
nc -nv 192.168.56.10 22

# Read HTTP response headers.
curl -I http://192.168.56.10:80

# Read the SMTP greeting in the lab.
nc -nv 192.168.56.10 25
```

Purpose: netcat opens a raw TCP connection and prints received data. curl sends a HEAD request and prints headers. Both are documented fully in `05-Linux-and-Ethical-Hacking-Tools/`.

Privileges: no special privilege is needed. These tools use ordinary connections. A SYN scan needs raw sockets, but banner grabbing does not.

Expected output: the SSH connection prints a version string. The HTTP request prints a status line and headers. The SMTP connection prints a 220 line. All output described here is illustrative. No live execution occurred.

### Worked Banner Analysis

Consider an illustrative SSH banner: `SSH-2.0-OpenSSH_8.9p1 Ubuntu-3ubuntu0.6`. The tester parses it into four parts. `SSH-2.0` is the protocol. `OpenSSH` is the product. `8.9p1` is the upstream version. `Ubuntu-3ubuntu0.6` is the distribution package. The tester records the full string in the evidence log.

The tester then runs version detection from [[Version-Detection]] and receives the same string. The two methods agree, so the tester records the version as corroborated. The tester checks the vendor advisory for that release and notes the affected configurations. No finding is written until the configuration check is complete.

Now consider an HTTP header that says `Server: Apache/2.4.57`. The tester cannot assume that the string is accurate. A reverse proxy may be rewriting it. The tester looks for other clues such as cookie names or error page formatting. If the clues conflict, the tester records an unidentified web server with a misleading header. That is a more honest result than a confident but unsupported version.

Common errors:

| Error | Effect | Correction |
|---|---|---|
| Treating a banner as proof | False finding | Corroborate with a probe |
| Missing the request trigger | No data | Send a valid protocol request |
| Copying a banner without context | Unreusable evidence | Record port, time, and method |
| Reading binary as text | Garbage output | Use a protocol-aware tool |

Troubleshooting: if no banner appears, confirm the port is open. If the connection closes immediately, the service may require a request first. If the text is unreadable, the protocol may be binary. Each symptom has a specific response.

Defensive relevance: every banner grab creates a connection log. A defender can alert on repeated short connections to many ports. Removing version strings from banners reduces easy information leakage. The tester records whether the lab service revealed a version, so the client can decide whether to suppress it.

### Reporting Banner Evidence

A finding that cites a banner must quote the banner. The quote belongs in the evidence section with the port, the timestamp, and the method. A paraphrase is weaker because a reviewer cannot confirm what the service actually said. The exact string also allows the client to search its configuration for the source of the banner.

The report should separate observation from interpretation. "The service returned this string" is an observation. "The service runs this version" is an interpretation. Keeping them apart lets the reader judge the inference. If the interpretation is wrong, the evidence is still correct and can be reanalyzed.

This discipline also helps during retesting. After remediation, the tester repeats the same banner grab. If the version string disappeared, the client can see the change. If the string is unchanged, the tester knows that suppression was not applied. Evidence written this way supports the whole engagement lifecycle.

## 5. Advanced Practice: Suppression, Honeypots, and Research

Banner suppression is a common hardening step. Administrators remove version strings from HTTP headers, FTP greetings, and SMTP banners. This raises the cost of enumeration but does not remove the service. A tester responds with deeper probes. [[Version-Detection]] explains those probes. The client should understand that banner suppression is defense in depth, not a fix for an unpatched service.

Honeypots use banners deliberately. A fake service may announce an old, vulnerable version to attract probing. The tester who reports that version without verification falls into the trap. Corroboration protects against this. A conflict between a banner and protocol behavior is a reason to pause.

Enterprise workflows treat banners as inventory data. A tester collects them in a structured table with columns for host, port, raw string, parsed product, parsed version, and corroboration status. The table feeds vulnerability analysis. [[Enumeration-Result-Analysis]] explains the judgment step. [[Introduction-to-Vulnerability-Analysis]] explains the handoff.

Automation is straightforward. A script connects to each open port, reads the first data, and stores it. The note [[Enumeration-Automation]] describes the larger pipeline. A safe script uses timeouts, respects the scope list, and records every connection. It does not try credentials.

Trade-offs:

| Approach | Benefit | Cost |
|---|---|---|
| Raw connection | Fast and simple | May lack detail |
| Scanner probe | Correlated with signatures | More visible |
| Authenticated read | Most accurate | Needs credentials and approval |
| Passive capture | No extra traffic | Depends on available traffic |

Research directions include natural language parsing of greetings and correlation of banners with certificate data. These methods help at scale. They do not replace verification. The professional rule stays the same: record the exact string and verify the claim.

### Ethical Boundaries for Banner Work

Banner grabbing is a low-impact technique, but it still crosses a boundary when used without permission. Connecting to a service is an interaction with a system that someone else operates. The interaction may be logged, may consume resources, and may be interpreted as hostile. A professional tester treats every connection as an action that must be authorized. The lab rule is not a formality. It is the habit that keeps later, more powerful techniques safe.

The data in a banner can also be sensitive. A greeting may reveal an internal hostname, a support contact, or a policy statement. The tester records this data in the engagement evidence store and applies the client's handling rules. A report should not repeat internal details that are not needed to explain a finding. Minimizing copied data is part of professional practice.

A tester should also avoid turning banner grabbing into credential testing. Some services prompt for a login immediately. The tester does not enter passwords, default credentials, or guessed values during enumeration. Testing credentials belongs to a separate activity with its own authorization. Keeping the phases separate prevents accidental scope expansion.

Finally, the tester records the exact command used. A reviewer may want to reproduce the observation. A command line with the target, port, and timestamp makes the evidence reproducible. Without it, a banner quote is an unsupported claim.

## Cross-References

- Module overview: [[Introduction-to-Enumeration]]
- Related: [[Service-Enumeration]], [[Version-Detection]], [[Operating-System-Fingerprinting]]
- Protocols: [[SSH-Enumeration]], [[FTP-Enumeration]], [[SMTP-Enumeration]], [[HTTP-and-HTTPS-Enumeration]], [[Database-Enumeration]]
- Quality: [[False-Positives-and-False-Negatives]], [[Enumeration-Result-Analysis]]
- Automation: [[Enumeration-Automation]]

## References

- [Nmap Reference Guide: Service and Version Detection](https://nmap.org/book/version-detect.html) — Nmap Project. Accessed 2026-11-26.
- [RFC 4253: The Secure Shell Transport Layer Protocol](https://www.rfc-editor.org/rfc/rfc4253) — IETF. 2006. Accessed 2026-11-26.
- [RFC 959: File Transfer Protocol](https://www.rfc-editor.org/rfc/rfc959) — IETF. 1985. Accessed 2026-11-26.
- [RFC 5321: Simple Mail Transfer Protocol](https://www.rfc-editor.org/rfc/rfc5321) — IETF. 2008. Accessed 2026-11-26.
- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110) — IETF. 2022. Accessed 2026-11-26.
- [MITRE ATT&CK T1046: Network Service Discovery](https://attack.mitre.org/techniques/T1046/) — MITRE. Accessed 2026-11-26.
- [NIST Special Publication 800-115](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. 2008. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/latest/) — OWASP. Accessed 2026-11-26.
