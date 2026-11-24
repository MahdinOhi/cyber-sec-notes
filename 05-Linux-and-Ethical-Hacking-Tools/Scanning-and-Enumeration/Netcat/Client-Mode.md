---
title: Netcat Client Mode
aliases:
  - Netcat Connect Mode
  - nc Client
tags:
  - netcat
  - client
  - sockets
  - command-reference
type: command-reference
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Netcat Client Mode

> [!info]+ Key idea
>
> Client mode makes Netcat initiate a TCP or UDP connection to a host and port, then copies standard input to the socket and socket data to standard output. It is the mode used for connectivity checks, banner reads, and manual protocol conversations against local lab services.

## Purpose and scope

In client mode Netcat plays the role of a client application. It calls `connect()` on a socket, and once connected it bridges the terminal to the remote service. Anything you type goes to the service; anything the service sends appears on screen. This is the simplest way to speak a text protocol by hand.

All examples use local lab services on 192.168.56.10 and the loopback address 127.0.0.1. Output shown is illustrative and not a recording of a specific machine. OpenBSD netcat is assumed; check flags with `nc -h` because implementations differ, as described in [[Common-Implementations]].

## Syntax

```text
nc [options] host port
```

The host may be a name or an IP address, and the port is a decimal number. With `-n`, only numeric addresses are accepted, which avoids DNS lookups and makes results deterministic. Without `-n`, Netcat resolves the name first.

Common options in client mode:

- `-n` numeric mode, no DNS resolution.
- `-v` verbose, repeat for more detail.
- `-w SECONDS` set connection and final-read timeout.
- `-u` use UDP instead of TCP.
- `-z` zero-I/O mode, send no data.
- `-p PORT` bind a specific local source port, where supported.
- `-q SECONDS` wait after standard input reaches end of file before quitting, in implementations that support it.
- `-C` convert line endings to CRLF, where supported.

Ncat equivalents are documented in [[Ncat]].

## What happens during a client connection

Netcat creates a socket, asks the kernel to connect it to the target address and port, and waits for the handshake. On success, the socket enters ESTABLISHED. The program then runs two copy loops: input from the terminal to the socket, and input from the socket to the terminal.

If the target refuses the connection, Netcat reports a failure and exits with a non-zero status. If the target drops the SYN, Netcat waits until the `-w` timeout. If the connection succeeds but the service sends nothing, Netcat sits quietly until you type or close input.

Closing standard input often signals the end of the conversation. Pressing Ctrl-D sends EOF; some services respond by closing their side. Pressing Ctrl-C terminates Netcat abruptly and may send RST instead of FIN. The state differences are described in [[TCP-and-UDP-Connections]].

```mermaid
flowchart TD
    A["nc host port"] --> B["Create socket"]
    B --> C["connect to address"]
    C --> D{"Connection result"}
    D -->|"Success"| E["Copy stdin to socket"]
    D -->|"Refused or timeout"| F["Report error and exit"]
    E --> G["Copy socket data to stdout"]
    G --> H{"EOF or interrupt?"}
    H -->|"Yes"| I["Close socket and exit"]
```

The diagram shows that Netcat has no protocol logic. Everything after connection is a byte-copy loop.

## Practical examples in the lab

### Connect to a local web server

```bash
nc -nv -w 3 192.168.56.10 80
```

Purpose: open a raw TCP connection to the lab web server. A blank screen is normal because HTTP waits for a request. Type a minimal request:

```text
GET / HTTP/1.0
Host: 192.168.56.10

```

Press Enter twice after the Host line. The server replies with headers and HTML. Close with Ctrl-C. Illustrative response:

```text
HTTP/1.1 200 OK
Server: Apache/2.4.58 (Ubuntu)
Content-Type: text/html; charset=UTF-8
```

This is illustrative and not a recording of a specific server. [[Banner-Grabbing-Netcat]] covers this technique in detail.

### Send a request from a pipe

```bash
printf 'GET / HTTP/1.0\r\nHost: 192.168.56.10\r\n\r\n' | nc -nv -w 3 192.168.56.10 80
```

Purpose: send a correctly formatted HTTP request without typing interactively. CRLF line endings are required by RFC 9112. When standard input reaches EOF, Netcat closes its writing side and, with a short `-w`, exits after reading the reply.

### Connect to a local SSH service to read its banner

```bash
nc -nv -w 2 192.168.56.10 22
```

The version banner appears immediately. No login is attempted. Close with Ctrl-C. See [[SSH-Enumeration]] in the parent directory.

### Use a specific source port

```bash
nc -nv -p 50000 192.168.56.10 80
```

Purpose: bind the outgoing connection to source port 50000, where the implementation supports `-p`. This is occasionally useful when a lab firewall rule permits a particular source port. Privileged ports below 1024 require root.

### UDP client

```bash
nc -uv -w 2 192.168.56.10 53
```

Purpose: send datagrams to a lab DNS service. Type text and press Enter; each line is a datagram. A well-formed DNS query is binary, so ordinary text usually gets no answer. Netcat is useful here for confirming that the port accepts datagrams, not for real DNS queries; use `dig` for those.

### Connection refusal versus timeout

```bash
nc -nvz -w 2 192.168.56.10 9999
nc -nvz -w 2 192.168.56.254 80
```

The first targets a closed port on a live host and should return refused quickly. The second targets an unused address on the lab network and should time out. Recording both outcomes teaches the difference between an answer and silence.

## Verification and expected output

A verbose successful connection prints a line describing the connection, then passes data. A refused connection prints a failure message and exits with status 1. A timeout prints nothing beyond the verbose line and exits non-zero after the wait. Check the exit status in a script:

```bash
nc -nvz -w 2 192.168.56.10 80
echo "status: $?"
```

Use this only in the lab. [[Port-Connectivity-Testing]] expands the workflow into a port list.

## Security analysis and authorized use

Client-mode connections are logged by the target service. A connection to SSH appears in authentication logs even if no login is attempted. A raw HTTP request appears in the access log. These records are useful for detection exercises: run a client-mode probe, then find it in the lab logs.

> [!warning]+ Authorized use only
>
> Connect only to local VMs, intentionally vulnerable applications running locally, private lab ranges such as 192.168.56.0/24, 10.0.0.0/24, and 172.16.0.0/16, loopback, or systems with written permission. Never probe public services or third-party hosts. Use dummy credentials and synthetic data.

> [!important+] Plaintext traffic
>
> Client-mode Netcat sends data unencrypted unless a TLS wrapper is added. Never send real credentials through it, even in a lab. Use Ncat with `--ssl` when encryption is needed; see [[Secure-Alternatives]].

## Common errors and troubleshooting

A command that hangs means the service is silent and `-w` was omitted. A name-resolution error means `-n` was omitted and DNS is unavailable; use an IP address. A refusal means no process listens on that port. A connection to an HTTPS port with plain Netcat produces no readable HTTP because TLS is required; use an OpenSSL client instead. See [[Troubleshooting-Netcat]].

## Advanced: scripting and detection engineering

Client mode can be scripted with a loop over ports, keeping timeouts short and output parsed for the exit status. Keep the loop small so it does not become a denial of service. [[Port-Connectivity-Testing]] shows the pattern.

Detection engineering uses the target's logs. Send a client-mode request to the lab web server, confirm the entry in the access log, and build an alert for a connection that sends only one request before closing. Test the alert against a normal browser session to measure false positives. Capturing the session with tcpdump shows exactly which bytes the service received.

## Summary

Netcat client mode initiates a TCP or UDP connection and bridges standard input and output to the socket. Common flags control numeric addresses, verbosity, timeouts, source port, and zero-I/O scanning. A successful connection means the handshake completed; refusal and timeout are distinct outcomes. Use it for lab banner reads, manual protocol requests, and connectivity checks, with short timeouts and cleanup. All connections must stay in authorized scope. Continue with [[Listener-Mode]].

## Interactive versus piped input

Client mode has two useful forms. Interactive mode leaves standard input attached to the terminal, so you type commands and read replies. Piped mode supplies standard input from a file or a command, which makes the request deterministic and scriptable.

Interactive mode is best for learning. Connecting to the lab SMTP server and typing commands one at a time shows exactly when the server speaks and what each reply means. The risk is hesitation: a silent server can leave the session waiting, so a timeout is still important.

Piped mode is best for repetition and evidence. Using `printf` with explicit CRLF endings produces the same bytes every time, which matters when comparing two runs. A piped request also closes standard input at EOF, which often causes Netcat to close the connection after reading the reply. The combination of determinism and automatic close makes piped mode the right choice for automated checks.

## Source addresses and routing

Netcat connects from whichever local address the kernel chooses for the destination. On a machine with several interfaces, that address may not be the one you expect. A lab target with a firewall rule permitting only a specific source address can therefore refuse a connection that appears correct. Use `-s` in implementations that support it to choose the source address, or verify with `ip route get 192.168.56.10`.

Source port selection with `-p` is occasionally useful. A firewall rule may permit traffic from a particular source port, and Ncat's `--source-port` provides the same function. Use high ports to avoid needing root. Record the source address and port in evidence so a defender can correlate the connection.

## Reading exit status in scripts

A zero-I/O check is most useful in scripts when the exit status is interpreted correctly. A status of zero means the connection succeeded. A non-zero status means refusal, timeout, or an error. Verbose output explains which.

```bash
for port in 22 80 443; do
  if nc -nvz -w 2 192.168.56.10 "$port" >/dev/null 2>&1; then
    echo "$port reachable"
  else
    echo "$port not reachable"
  fi
done
```

Purpose: check a short list of lab ports and print a summary. Keep the list small and the timeout short. [[Port-Connectivity-Testing]] covers the interpretation of each outcome.

## Binary protocols and their limits

Netcat is most useful with text protocols. Binary protocols such as MySQL or DNS require a client that constructs correct frames. Sending random text to a binary service produces either silence or an error, neither of which identifies the service reliably. Nmap version detection sends crafted binary probes for these services, which is why it succeeds where Netcat does not.

A lab exercise can demonstrate the difference. Connect to the lab DNS service with Netcat and type text; observe the lack of a useful reply. Then query the same service with `dig` and observe a structured answer. The comparison explains why protocol-aware tools exist and prevents a learner from treating a silent Netcat session as evidence that a service is absent.

## Worked example with HTTP verify

After reading a banner with Netcat, verify the same fact with curl:

```bash
printf 'GET / HTTP/1.0\r\nHost: 192.168.56.10\r\n\r\n' \
  | nc -nv -w 3 192.168.56.10 80
curl -s -I http://192.168.56.10/ | head -n 10
```

Agreement between the raw headers and curl's parsed headers increases confidence. A difference usually reflects headers curl adds, such as `User-Agent` and `Accept`. Record both outputs when the difference matters. [[Scan-Result-Analysis]] describes the general corroboration method.

## Evidence and reproducibility

Record the implementation, command, target, source address, timeout, and observed result for every client-mode exercise. The implementation matters because flags differ, and the timeout matters because it determines whether a silent service was recorded as a timeout or left the command hanging.

A manifest entry:

```text
tool: nc (OpenBSD variant)
command: nc -nvz -w 2 192.168.56.10 22
source: 192.168.56.20
observed: verbose success, exit 0
```

Purpose: make the observation auditable. Values are illustrative.

## Extended detection and cleanup

Client-mode connections are logged by the target. A single banner read produces one entry. A short loop produces several. In the lab, confirm these entries after an exercise and build an alert for a source that opens connections without completing application activity. Test the alert against a normal browser or client session to measure false positives.

Client mode leaves no listener behind, so cleanup is simpler than in listener mode. Still stop any foreground session with Ctrl-C and confirm with `ss -tnp` that no connection remains. Record the cleanup in the lab log.

## Common mistakes extended

Omitting `-w` causes hangs. Using a name instead of an address in an isolated lab causes resolution delays. Expecting a blank HTTP screen to mean failure is wrong; HTTP waits for a request. Using plain Netcat for TLS produces unreadable output. Assuming the source address is obvious can mislead a firewall diagnosis. Treating a successful handshake as proof of application health is wrong.

## Final checklist for a client-mode exercise

Before starting, confirm the target is a local lab host or a system with written permission, the implementation is known, and a timeout will be used. During the exercise, record the command and raw output. Afterward, verify that no session remains and write the evidence into the lab directory.

A short checklist:

- Target address inside the authorized range.
- Implementation identified with `nc -h`.
- `-n` used where name resolution is not needed.
- `-w` set to a short, recorded value.
- Verbose output captured for explanation and exit status used for decisions.
- No credentials sent through the plaintext session.

These points are simple, but skipping them causes most of the errors seen in lab sessions. [[Troubleshooting-Netcat]] gives the full diagnostic sequence when something still fails.

## Connection direction recap

Client mode always initiates the connection. The target must have a listening service, and the handshake completes before data flows. This is distinct from listener mode, where Netcat waits. Keeping the roles clear prevents the common mistake of starting a client when a listener was expected. [[Listener-Mode]] covers the other side of the transaction.

When a client-mode check succeeds, it proves reachability at that moment. It does not prove the service will remain available or that the application behaves correctly. Corroborate with a banner read or a protocol client before recording a finding. [[Scan-Result-Analysis]] in the parent directory explains the confidence framework.

## Closing note

Every client-mode exercise is one connection with a beginning and an end. Record the target, the implementation, the flags, the verbose outcome, and the exit status, and confirm the session is closed. That short record is enough to reproduce the observation and to correlate it with the target's logs.

Client mode initiates a connection, so the target must already be listening. If no service answers, the correct response is to check the target rather than to add more flags. [[Listener-Mode]] covers the other side, and [[Troubleshooting-Netcat]] explains how to separate a tool problem from a target problem.

## References

- [Ncat Reference Guide](https://nmap.org/ncat/man.html) — Nmap Project, current. Accessed 2026-11-25.
- [OpenBSD netcat manual](https://man.openbsd.org/nc) — OpenBSD project, current. Accessed 2026-11-25.
- [RFC 9112: HTTP/1.1](https://www.rfc-editor.org/rfc/rfc9112) — IETF, 2022. Accessed 2026-11-25.
- [RFC 793: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793) — IETF, 1981. Accessed 2026-11-25.
- [MITRE ATT&CK T1046: Network Service Discovery](https://attack.mitre.org/techniques/T1046/) — MITRE, current. Accessed 2026-11-25.
- [curl documentation](https://curl.se/docs/manpage.html) — curl project, current. Accessed 2026-11-25.
