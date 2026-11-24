---
title: Banner Grabbing
aliases:
  - Service Banner Grabbing
  - Banner Reading
tags:
  - scanning
  - enumeration
  - netcat
  - banners
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Banner Grabbing

> [!info]+ Key idea
>
> Banner grabbing is the simple act of connecting to a service and reading the greeting or header it sends, which often reveals the product name, version, host name, or supported features. It is the fastest way to get an initial identification, but banners are easy to change and must be verified with behavioural probes.

## Introduction and purpose

Many network services send text as soon as a connection is established, before any authentication or request. This greeting is called a banner. SSH sends a line naming its protocol and implementation. SMTP sends a 220 reply with the mail server name and software. FTP sends a 220 reply. HTTP does not send an unsolicited greeting, but its response to a minimal request includes a `Server` header that serves the same purpose.

Banner grabbing means capturing that text and interpreting it. It is one of the oldest enumeration techniques because it requires only a socket and a way to read what arrives. Netcat, covered in [[Netcat-Fundamentals]], is the classic tool, but the same idea appears in Nmap version detection and in manual protocol clients.

The purpose is quick identification. Before running a deep scan, a tester can connect to a few ports and learn which services are present. For a defender, understanding banners means understanding what a service volunteers to anyone who connects, which is a concrete information-disclosure decision.

## History and protocol background

Banners arose from early text protocols where the server spoke first to announce readiness. RFC 5321, which defines SMTP, specifies that a server sends a 220 service-ready reply on connection. RFC 959 for FTP does the same. SSH sends an identification string as the first step of its handshake, specified in RFC 4253. These greetings were designed for interoperability, not secrecy, and they naturally became a fingerprinting channel.

HTTP is different because the client speaks first. A bare TCP connection to port 80 produces no reply and eventually times out. To grab an HTTP banner you must send a request, typically `GET / HTTP/1.0`, and then read the response headers. The `Server` and `X-Powered-By` fields are the informational parts. HTTPS requires a TLS layer, so a plain Netcat connection cannot read the HTTP response; a TLS client such as `openssl s_client` or a dedicated HTTP tool is needed.

## Technical internals: what a banner contains and how it is read

A banner is just bytes arriving on a socket. The technique has three steps: open a TCP connection, optionally send a newline or a minimal request, and read whatever the service returns within a short time.

For SSH, the banner looks like `SSH-2.0-OpenSSH_9.6p1 Ubuntu-4ubuntu0.1`. The `SSH-2.0` part is the protocol version, and the rest is a software comment field that implementations fill with product and operating system details. RFC 4253 permits arbitrary comment text, which is why it can be changed.

For SMTP, the initial line is `220 mail.example.com ESMTP Postfix`. The numeric code 220 means service ready, the name is the server's configured host name, and the trailing words name the software. Sending `EHLO` produces a multiline reply listing supported extensions, which is a richer form of enumeration described in [[SMTP-Enumeration]].

For HTTP, a response begins with a status line and headers. The `Server` field names the web server and often the operating system, while `X-Powered-By` may name a language runtime or framework. These fields are informational and frequently altered for hardening.

The reading process must handle blocking. A service that sends no greeting will leave a `read` waiting forever. Netcat's `-w` option sets a timeout; Nmap's probes have built-in timeouts. A Python socket can set `settimeout()` to achieve the same effect. Always use a timeout when grabbing banners so a single silent port cannot stall a script.

```mermaid
flowchart TD
    A["Open TCP connection"] --> B{"Service sends greeting?"}
    B -->|"Yes"| C["Read banner"]
    B -->|"No"| D["Send minimal protocol request"]
    D --> E{"Response received?"}
    E -->|"Yes"| C
    E -->|"No - timeout"| F["Record no banner"]
    C --> G["Parse product and version"]
    G --> H["Verify with behaviour probes"]
```

The diagram shows that banner grabbing is not always a single read. Protocols where the client speaks first require a request. The final verification step is essential because a banner alone is weak evidence.

## Tools and commands

Netcat is the most direct tool. The following examples assume OpenBSD netcat as shipped with Kali 2025.x and Ubuntu 24.04, though flags differ between implementations as discussed in [[Common-Implementations]]. All targets are on a private lab network.

Read the SSH banner:

```bash
nc -nv -w 2 192.168.56.10 22
```

The `-n` flag disables DNS lookups, `-v` is verbose, and `-w 2` waits at most two seconds after connection. The banner appears immediately and the connection can be closed with Ctrl-C.

Read an HTTP header by sending a minimal request:

```bash
printf 'GET / HTTP/1.0\r\nHost: 192.168.56.10\r\n\r\n' | nc -nv -w 2 192.168.56.10 80
```

`printf` writes carriage-return and line-feed sequences, because HTTP requires CRLF line endings. Piping standard input into Netcat sends the request and, after the remote server closes the connection, Netcat exits. Illustrative response:

```text
HTTP/1.1 200 OK
Date: Wed, 25 Nov 2026 10:30:00 GMT
Server: Apache/2.4.58 (Ubuntu)
Content-Type: text/html; charset=UTF-8
```

This is illustrative output and not a recording of a specific machine. The `Server` header is the banner.

Read an SMTP greeting:

```bash
nc -nv -w 2 192.168.56.10 25
```

The initial `220` line is the banner. Typing `QUIT` closes the session politely.

For TLS services, use the OpenSSL client to complete the handshake and then send the request:

```bash
printf 'GET / HTTP/1.0\r\nHost: 192.168.56.10\r\n\r\n' \
  | openssl s_client -connect 192.168.56.10:443 -quiet 2>/dev/null
```

The `-quiet` option suppresses handshake diagnostics so the HTTP response is readable. Redirecting standard error to `/dev/null` hides certificate warnings, which is acceptable only in a self-signed lab; on a real authorized engagement you must inspect certificate errors, not discard them.

Nmap performs banner reads as part of version detection, and `--version-trace` displays the raw replies:

```bash
sudo nmap -sV --version-trace -p 22,25,80 192.168.56.10
```

See [[Version-Detection-Scanning]] for the matching process that turns these replies into version conclusions.

A short Python example shows the same idea with explicit control:

```python
import socket

def grab_banner(host, port, payload=b"", timeout=2):
    with socket.create_connection((host, port), timeout=timeout) as sock:
        sock.settimeout(timeout)
        if payload:
            sock.sendall(payload)
        try:
            data = sock.recv(4096)
        except socket.timeout:
            return b""
    return data

request = b"GET / HTTP/1.0\r\nHost: 192.168.56.10\r\n\r\n"
print(grab_banner("192.168.56.10", 80, request).decode("utf-8", "replace"))
```

`create_connection` opens the socket with a timeout, `sendall` writes the optional payload, and `recv` reads up to 4096 bytes. The `except socket.timeout` branch handles a service that returns nothing. Decoding with `replace` keeps binary bytes from crashing the print. Run this only against the lab host.

## Security analysis: disclosure, detection, and mitigation

Banner grabbing is an information-disclosure technique. The risk is not the banner itself but what it enables: a matching exploit, a targeted password attack, or an assumption about the operating system. MITRE ATT&CK places this behaviour under T1082 System Information Discovery and T1046 Network Service Discovery when used across a network.

Detection is possible because banner reads create connections followed by little or no data. A web server access log shows a request with a scanner user agent and no follow-up requests. A firewall or IDS can flag a single source that connects to many ports and reads a few bytes from each. SMTP and SSH servers log connections that close without authentication.

Mitigation reduces what is disclosed. Apache's `ServerTokens Prod` limits the `Server` header to the product name and `ServerSignature Off` removes version details from generated pages. nginx offers `server_tokens off`. OpenSSH can be built with a reduced version comment, and SMTP servers can be configured to print a generic greeting. These changes raise the effort of fingerprinting but do not fix vulnerabilities, so patching remains the primary control.

> [!warning]+ Authorized use only
>
> Grab banners only from local VMs, intentionally vulnerable applications, private ranges such as 192.168.56.0/24, 10.0.0.0/24, and 172.16.0.0/16, or systems with written permission. Do not collect banners from public or third-party services. Use dummy credentials and synthetic data.

> [!tip]+ Banners are hints
>
> Treat a banner as one clue among several. Combine it with TCP fingerprinting, HTTP response behaviour, and cookie names before concluding which product and version are running. A changed banner is trivial to configure.

## Advanced: automated grabbing and verification

Automating banner collection across many ports requires concurrency and careful timeouts. A Python script can use `concurrent.futures.ThreadPoolExecutor` to grab several ports in parallel, but the worker count should be modest so the target is not overwhelmed and results stay reliable. Each result should record the host, port, timestamp, and raw bytes so the evidence is reproducible.

Verification is the advanced skill that separates reliable findings from guesses. If an HTTP header claims Apache, check the behaviour of a request for a nonexistent path, the format of error pages, and the cookie names. If an SSH banner claims OpenSSH 9.6p1, compare the host key type and algorithm list with what that release supports. Behaviour is harder to falsify than a text banner, though not impossible.

Integration with detection engineering is direct. A defender can run the Python grabber against a lab host while capturing traffic with tcpdump, then write a rule that matches a connection to several ports with a small number of bytes read from each. Testing whether the rule fires across different client implementations is a practical exercise in detection coverage.

Failure scenarios include services that close without sending anything, services that send only after a specific newline, TLS services that produce certificate errors on a mismatched name, and rate-limited services that return a challenge instead of a banner. Each case should be recorded as a distinct observation rather than collapsed into "no result."

## Common mistakes and misconceptions

Believing that a banner always names the true version is wrong. Banners are configurable. Forgetting that HTTP requires a request is common; a plain Netcat connection to port 80 returns nothing. Ignoring timeouts can hang a script on a silent port. Assuming that a TLS port can be read with plain Netcat is wrong; a TLS handshake is required. Discarding certificate warnings outside a self-signed lab hides a genuine problem.

## Summary

Banner grabbing reads the greeting or header a service sends to identify its product, version, and configuration. Text protocols such as SSH, SMTP, and FTP send a greeting on connection, while HTTP requires a minimal request. Netcat, OpenSSL, and Nmap's `--version-trace` all perform the task, and a short Python socket script gives full control over timeouts. Banners are easily changed, so verify conclusions with behavioural probes and keep all activity inside authorized scope. The technique feeds both [[Service-Enumeration]] and [[Version-Detection-Scanning]].

## A catalogue of common banners

Recognising the shape of a banner helps a learner interpret results quickly. The examples below are illustrative protocol examples, not recordings of specific servers.

SSH sends a single line beginning with `SSH-2.0-` followed by a software comment. OpenSSH includes a version and a distribution tag; other implementations use their own comment format.

SMTP begins with a three-digit 220 code, a host name, and a software description. Later commands reveal extensions, so the greeting is only the first layer.

FTP begins with a 220 greeting. Some servers identify the software and version in the greeting; others print a generic welcome, which is a deliberate hardening choice.

HTTP does not send a greeting. The `Server` header may name the web server and operating system, and `X-Powered-By` may name a language runtime. Both are freely editable.

MySQL and PostgreSQL send a binary greeting packet that includes a version string and capability flags. Nmap decodes this for version detection, but raw Netcat output is not readable because the protocol is binary.

Redis and Memcached send simple text or binary replies depending on the command. A lab service that accepts the `INFO` command may return a detailed configuration, which is why these services should never be exposed beyond a management network.

Telnet sends a negotiation sequence rather than a friendly banner. Reading it with Netcat shows control codes, which illustrates why a protocol-aware client is usually preferable.

## Timing, truncation, and partial reads

A banner read is a race between the server sending data and the client giving up. Netcat's `-w` bounds the wait, but a slow server can produce a partial line. A Python socket `recv` returns whatever has arrived, which may be less than the full banner. For reliable collection, read until a newline or until a short overall deadline, buffering the bytes received.

The code example earlier in this note uses a single `recv` for simplicity. A more robust variant loops until a newline appears:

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

The loop appends chunks until a newline is seen or a size limit is reached. The empty-chunk branch handles a clean close. This is an educational helper for the lab, not a production client. Run it only against the lab host.

## Historical context and modern practice

Banner grabbing became a standard technique in the 1990s when text protocols dominated network services. Greetings were designed to announce readiness and software identity, and administrators often left detailed version strings in place. Over time, the security cost of that disclosure became clear, and hardening guides began recommending reduced banners.

Modern practice is nuanced. Hiding a banner does not fix a vulnerability, and behavioural fingerprinting can still identify many products. Nonetheless, reducing unnecessary disclosure is a reasonable defence-in-depth step. The order matters: patch first, then suppress. Reporting banner suppression as a fix for an unpatched service is misleading.

Nmap's version detection database contains thousands of match patterns precisely because banners alone are unreliable. It uses multiple probes and compares behaviour as well as text. [[Version-Detection-Scanning]] explains that process, and the two approaches complement each other: Netcat for direct observation and Nmap for structured identification.

## Extended detection and remediation detail

Every banner read creates a connection. A firewall or IDS can detect a source that connects to many ports and reads a small number of bytes from each. Web servers log a request with no follow-up. Mail and SSH servers log a connection that closes before authentication. These records let a defender reconstruct a banner-grabbing sweep after the fact.

In the lab, enable verbose logging on the services you probe, perform a banner read with Netcat and then with Nmap, and compare the log entries. Note which tool is easier to detect and why. Build an alert for the common pattern and test it against ordinary client connections to measure false positives.

Remediation verification follows the same loop as other enumeration findings. Reduce a banner on the lab server, reload it, and repeat the read. The reply should change. Record both the original and the reduced banner as before-and-after evidence, and note that the underlying software version must still be tracked through patching.

## Common mistakes extended

Forgetting that HTTP requires a request is the most common practical error. Using a plain Netcat connection for TLS produces no readable output. Treating a banner as proof of a version is risky because the comment field is configurable. Discarding certificate warnings outside a self-signed lab hides a genuine trust problem. Reading only the first chunk of a response can truncate a banner. Ignoring timeouts can hang a script on a silent port.

## References

- [RFC 4253: The Secure Shell Transport Layer Protocol](https://www.rfc-editor.org/rfc/rfc4253) — IETF, 2006. Accessed 2026-11-25.
- [RFC 5321: Simple Mail Transfer Protocol](https://www.rfc-editor.org/rfc/rfc5321) — IETF, 2008. Accessed 2026-11-25.
- [RFC 959: File Transfer Protocol](https://www.rfc-editor.org/rfc/rfc959) — IETF, 1985. Accessed 2026-11-25.
- [RFC 9112: HTTP/1.1](https://www.rfc-editor.org/rfc/rfc9112) — IETF, 2022. Accessed 2026-11-25.
- [Ncat Reference Guide](https://nmap.org/ncat/man.html) — Nmap Project, current. Accessed 2026-11-25.
- [Apache HTTP Server documentation — ServerTokens](https://httpd.apache.org/docs/2.4/mod/core.html#servertokens) — Apache Software Foundation, current. Accessed 2026-11-25.
- [MITRE ATT&CK T1082: System Information Discovery](https://attack.mitre.org/techniques/T1082/) — MITRE, current. Accessed 2026-11-25.
