---
title: Banner Grabbing with Netcat
aliases:
  - Netcat Banner Grabbing
  - nc Service Identification
tags:
  - netcat
  - banners
  - enumeration
  - command-reference
type: command-reference
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Banner Grabbing with Netcat

> [!info]+ Key idea
>
> Netcat reads service banners by connecting to a port and printing whatever the service sends. For protocols where the client speaks first, a short request must be piped in. The technique is fast and direct, but banners are configurable and must be verified with behavioural evidence.

## Purpose and scope

Banner grabbing is the manual counterpart of Nmap version detection. General theory, including which protocols send a greeting and how to interpret it, is in `05-Linux-and-Ethical-Hacking-Tools/Scanning-and-Enumeration/Banner-Grabbing.md`. This note focuses on the Netcat commands that perform it and the practical details of line endings and timeouts.

All examples target local lab services on 192.168.56.10 and an intentionally vulnerable local web application. Output is illustrative and not a recording of a specific machine. OpenBSD netcat is assumed; check flags with `nc -h`.

## Why Netcat works for banners

A service that sends a greeting on connection writes bytes to its socket. Netcat copies those bytes to standard output, so the banner appears in the terminal without any parsing. For SSH, SMTP, and FTP this needs no input at all. For HTTP, the client must send a request first because HTTP defines a request-response pattern.

The `-w` option is essential. A service that sends no greeting would otherwise leave Netcat waiting forever. A two- or three-second wait is enough for a local service. The `-n` option avoids DNS lookups that can delay the connection.

```mermaid
flowchart TD
    A["Connect to port"] --> B{"Service sends greeting?"}
    B -->|"Yes"| C["Print banner to stdout"]
    B -->|"No"| D["Send minimal request from pipe"]
    D --> E{"Response arrives?"}
    E -->|"Yes"| C
    E -->|"No - timeout"| F["Record no banner"]
```

The diagram shows the two paths: greeting-first protocols and request-first protocols.

## Reading a greeting on connection

SSH:

```bash
nc -nv -w 2 192.168.56.10 22
```

Illustrative output:

```text
SSH-2.0-OpenSSH_9.6p1 Ubuntu-4ubuntu0.1
```

Close with Ctrl-C. No login is attempted.

SMTP:

```bash
nc -nv -w 3 192.168.56.10 25
```

Illustrative output:

```text
220 mail.lab.local ESMTP Postfix
```

Type `QUIT` to close politely, or wait for the timeout.

FTP:

```bash
nc -nv -w 3 192.168.56.10 21
```

Illustrative output:

```text
220 Welcome to the lab FTP service
```

These lines are labels, not proof of a version. See [[Banner-Grabbing]] for the interpretation and [[SSH-Enumeration]], [[SMTP-Enumeration]], and [[FTP-Enumeration]] for protocol-specific follow-up.

## Sending a request for HTTP

HTTP requires CRLF line endings per RFC 9112. Use `printf` rather than `echo`:

```bash
printf 'GET / HTTP/1.0\r\nHost: 192.168.56.10\r\n\r\n' \
  | nc -nv -w 3 192.168.56.10 80
```

Illustrative output:

```text
HTTP/1.1 200 OK
Date: Wed, 25 Nov 2026 11:00:00 GMT
Server: Apache/2.4.58 (Ubuntu)
X-Powered-By: PHP/8.3.6
Content-Type: text/html; charset=UTF-8
```

This is illustrative and not a recording of a specific server. Piping standard input into Netcat sends the request; when the pipe reaches EOF, Netcat closes its writing side and prints the reply until `-w` expires or the server closes.

Some implementations offer `-C` to convert typed newlines to CRLF, which helps when interacting with HTTP by hand instead of piping. Check whether your build supports it.

For HTTPS, plain Netcat cannot read the response because TLS is negotiated first. Use the OpenSSL client:

```bash
printf 'GET / HTTP/1.0\r\nHost: 192.168.56.10\r\n\r\n' \
  | openssl s_client -connect 192.168.56.10:443 -quiet 2>/dev/null
```

The `-quiet` flag suppresses handshake details. Do not discard certificate errors outside a self-signed lab.

## Getting more from an interactive session

For SMTP, the extension list is more informative than the greeting:

```bash
nc -nv -w 5 192.168.56.10 25
```

Then type:

```text
EHLO lab-client
```

The server replies with a multiline list of extensions. For FTP, typing `FEAT` and `SYST` reveals features and system type. These are simple, read-only interactions with a local lab service.

To avoid typing mistakes in a script, pipe a sequence:

```bash
printf 'EHLO lab-client\r\nQUIT\r\n' | nc -nv -w 3 192.168.56.10 25
```

The CRLF endings match SMTP's requirements. This produces the extension list followed by a polite close.

## Verification and expected output

A banner read must be interpreted carefully. Record the raw bytes, the command, and the time. Cross-check with Nmap version detection:

```bash
sudo nmap -sV -p 22 192.168.56.10
```

If Nmap and Netcat agree, confidence increases. If they disagree, the banner may have been changed. Behaviour is a stronger signal: an SSH server claiming a recent version that still offers obsolete algorithms is inconsistent.

HTTP headers such as `Server` and `X-Powered-By` are the easiest to change. Verify with error page format, cookie names, or a known endpoint before drawing a conclusion. [[Version-Detection-Scanning]] explains the matching process.

## Security analysis and authorized use

Banner reads are logged. SSH records the connection, SMTP logs the session, and web servers record the request. A single read is low impact, but a sweep across many ports from one source is visible and can trigger an alert.

> [!warning]+ Authorized use only
>
> Grab banners only from local VMs, intentionally vulnerable applications running locally, private ranges such as 192.168.56.0/24, 10.0.0.0/24, and 172.16.0.0/16, or systems with written permission. Never collect banners from public or third-party services. Use dummy credentials and synthetic data.

> [!important+] Plaintext and passive limits
>
> Netcat sends nothing sensitive in a banner read, but the conversation is unencrypted. Never type credentials into a raw Netcat session. A changed banner can hide a product, so always corroborate.

## Common errors and troubleshooting

A command that hangs means `-w` was omitted. An empty HTTP response means no request was sent or the line endings were wrong; use `printf` with CRLF. A blank response on port 443 means TLS is required; use an OpenSSL client. A banner that differs from Nmap may be deliberately changed. See [[Troubleshooting-Netcat]].

## Advanced: automation and detection engineering

A script can read banners from a short list of lab ports and store the raw bytes for later analysis. Use a short timeout and sequential requests to keep the load modest. A Python script using sockets gives more control over partial reads and timeouts; an educational example appears in [[Banner-Grabbing]].

Detection engineering uses the lab service logs. Perform a Netcat banner read, confirm the entry in the SSH or web log, and write an alert for a connection that reads a greeting and closes without further activity. Test the rule against legitimate clients to measure false positives. Capturing the exchange with tcpdump shows the exact bytes the service returned.

## Summary

Netcat reads banners by connecting and printing what the service sends. Greeting-first protocols such as SSH, SMTP, and FTP need no input; HTTP needs a CRLF-formatted request piped to Netcat, and HTTPS needs a TLS client. `-w` prevents hangs and `-n` avoids DNS delays. Banners are hints, so corroborate with Nmap and behaviour, stay in authorized labs, and log the evidence. Continue with [[Data-Transfer]].

## A catalogue of raw replies

Seeing several examples helps a learner recognise a useful reply. The lines below are illustrative protocol examples, not recordings of specific servers.

An SSH banner is a single line beginning with `SSH-2.0-` and a comment field naming the implementation. An SMTP greeting begins with `220`, a host name, and a software description; a following EHLO produces a multiline extension list. An FTP greeting begins with `220` and may name software. An HTTP response begins with a status line such as `HTTP/1.1 200 OK` followed by headers.

A Redis service may answer a `PING` command with `+PONG`, which reveals both the product and that it accepts unauthenticated commands. A Memcached service may return version information for a `version` command. These services are commonly exposed in misconfigured labs and should be restricted to management networks.

A Telnet service sends option negotiation bytes rather than prose. Reading them with Netcat shows control characters, which illustrates why a protocol-aware client is usually preferable. A service that speaks a binary protocol produces unreadable output, which is a signal to use a dedicated client or Nmap version detection.

## Timeout and read strategy

A banner read must balance patience and speed. A two- to three-second timeout is enough for a local service. A remote lab service behind a slow link may need longer. A timeout that is too short produces a partial banner; one that is too long wastes time across many ports.

The Python example earlier uses a single `recv`. A more robust variant reads until a newline or a size limit:

```python
import socket

def read_line(host, port, timeout=2):
    buffer = bytearray()
    with socket.create_connection((host, port), timeout=timeout) as sock:
        sock.settimeout(timeout)
        while b"\n" not in buffer and len(buffer) < 4096:
            chunk = sock.recv(256)
            if not chunk:
                break
            buffer.extend(chunk)
    return bytes(buffer)

print(read_line("192.168.56.10", 22).decode("utf-8", "replace"))
```

Purpose: collect a complete line with a bounded wait. The empty-chunk branch handles a clean close. Run it only against the lab host. This is an educational helper, not a production client.

## Verification workflow

A banner is a clue. Confirm it in three ways where possible. Read it a second time to check stability. Compare it with Nmap version detection, which uses multiple probes. Check behaviour, such as the SSH algorithm list or the HTTP error page format, which is harder to falsify than a text string.

If the sources disagree, record the disagreement and investigate. A changed banner is a common finding in hardened environments. A behaviour that contradicts the banner is stronger evidence. [[Version-Detection-Scanning]] in the parent directory explains how Nmap reaches its conclusion.

## Evidence and reproducibility

Record the implementation, command, target, timeout, raw banner bytes, and verification method. A banner that will appear in a report must be traceable to a saved observation. Do not reproduce real credentials or personal data that a service might include in a greeting; use synthetic values in the lab.

A manifest entry:

```text
tool: nc (OpenBSD variant)
command: nc -nv -w 2 192.168.56.10 22
observed: SSH-2.0-OpenSSH_9.6p1 <illustrative>
verified with: nmap -sV -p 22
```

Purpose: make the observation auditable. Values are illustrative.

## Extended detection and remediation

A banner read creates a connection that closes without application activity. SSH and mail servers log it; web servers log a single request. A defender can alert on a source that connects to several ports and reads a small number of bytes from each. Test the rule in the lab and measure false positives from monitoring tools.

Remediation reduces disclosure but does not fix vulnerabilities. Remove or genericise version headers where practical, then patch. Verify by repeating the read and confirming the banner changed. Record both results as before-and-after evidence. [[Network-Service-Misconfiguration]] in the parent directory covers the wider control set.

## Common mistakes extended

Forgetting that HTTP requires a request is common. Using plain Netcat for TLS produces no readable output. Treating a banner as proof of a version is risky because the field is configurable. Reading only one chunk can truncate a banner. Discarding certificate errors outside a self-signed lab hides a real problem. Reporting a changed banner as a fix for an unpatched service is misleading.

## Practice sequence for a learner

A structured practice session builds the skill faster than random attempts. Work through these steps against local lab services only.

First, read the SSH and SMTP banners with Netcat and record the exact bytes. Second, send a minimal HTTP request with `printf` and compare the headers with curl output. Third, repeat the HTTP request against the HTTPS port with plain Netcat and observe that no readable response arrives, then use an OpenSSL client. Fourth, verify one result with Nmap version detection and note whether the two methods agree.

Write a short evidence directory for the session containing the commands, raw outputs, timeout values, and verification notes. Add the implementation string from `nc -h`. This set of files is the basis for a practice report and teaches the evidence discipline as well as the technique.

Finish by confirming that no listener or session remains. Banner reads are connectionless after they close, so cleanup is simple, but the habit of checking `ss` is worth building.

## Why this skill persists

Automated scanners identify services well, but they summarise what they find. A raw banner shows exactly what the service said, which is valuable when a result is surprising or when a scanner's inference is doubtful. The ability to connect with Netcat and read the bytes is therefore a permanent skill, not a relic of early networking. It is also a defensive skill: the same command verifies what your own service discloses to an unauthenticated client.

As protocols move toward encryption, the raw banner becomes less available, but TLS services still expose handshakes and certificates that can be inspected with the right tools. The habit of reading the primary source rather than a summary remains useful. [[Secure-Alternatives]] covers the encrypted case.

## Closing notes on interpretation

A banner is the service's own description of itself. Administrators can change it, and a backported fix can leave an old version string in place, so treat the text as a claim to verify. The habit of reading the raw bytes and then checking behaviour is more reliable than either step alone.

When a service sends no greeting, that is also information. A binary protocol or a service that requires authentication before speaking will not identify itself to Netcat. Use Nmap version detection or a protocol-specific client instead, and record the limitation. [[Version-Detection-Scanning]] in the parent directory explains how crafted probes identify services that stay silent.

Keep all banner reads on local lab services or authorized systems, use a short timeout, and record the implementation and raw output. These small habits turn a quick command into evidence a reader can trust.

## One-page recap of the method

Connect with a numeric address, verbose output, and a short timeout. Read whatever arrives. If the protocol expects the client to speak first, send a minimal request with CRLF line endings from `printf`. Capture the raw bytes in the evidence directory. Verify the result once with Nmap version detection and once with behaviour, then write a short conclusion that distinguishes what the service said from what you inferred.

The entire technique fits in that paragraph. The rest of this note covers the variations that matter in a lab: which protocols greet, how HTTPS changes the tooling, how timeouts prevent hangs, and how to interpret a changed banner. Keep the recap visible when working through a new service, because it keeps the method consistent across protocols.

## Final note

A banner read is a small, repeatable experiment. Keep the command short, the timeout short, and the evidence complete. Re-run the same read on a second lab service and compare the two banners; the contrast makes the idea of a service fingerprint concrete. When the text is ambiguous, behaviour is the tie-breaker. This habit of verifying a claim against the service itself is the main lesson of the note and carries forward into every later enumeration exercise.

## References

- [OpenBSD netcat manual](https://man.openbsd.org/nc) — OpenBSD project, current. Accessed 2026-11-25.
- [RFC 9112: HTTP/1.1](https://www.rfc-editor.org/rfc/rfc9112) — IETF, 2022. Accessed 2026-11-25.
- [RFC 4253: SSH Transport Layer Protocol](https://www.rfc-editor.org/rfc/rfc4253) — IETF, 2006. Accessed 2026-11-25.
- [RFC 5321: Simple Mail Transfer Protocol](https://www.rfc-editor.org/rfc/rfc5321) — IETF, 2008. Accessed 2026-11-25.
- [Nmap Reference Guide — Version Detection](https://nmap.org/book/man-version-detection.html) — Nmap Project, current. Accessed 2026-11-25.
- [MITRE ATT&CK T1082: System Information Discovery](https://attack.mitre.org/techniques/T1082/) — MITRE, current. Accessed 2026-11-25.
