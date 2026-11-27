---
title: Netcat Cheat Sheet
module: References and Resources
category: Cheat Sheets
resource_type: cheat-sheet
difficulty: beginner
status: UNVERIFIED
last_verified: 2026-11-27
tags:
  - cheat-sheet
  - networking
  - netcat
  - lab
url: https://nmap.org/ncat/guide/index.html
related_modules:
  - 01-Networking-Fundamentals/
  - 05-Linux-and-Ethical-Hacking-Tools/
  - 08-Penetration-Testing/
  - 15-References-and-Resources/
---

# Netcat Cheat Sheet

> [!info]+ Key idea
>
> Netcat reads and writes data across network connections using TCP or UDP. It is a simple network plumbing tool: one end listens, the other connects, and bytes flow between them.

## 1. Topic and Purpose

Netcat is often called the Swiss army knife of networking because it can open a connection, listen for one, transfer a file, or probe whether a port accepts connections. It does not interpret application protocols. That simplicity makes it useful for learning: a learner can type an HTTP request by hand and see the raw response.

Several implementations exist. The original netcat is historical. `netcat-openbsd` provides the `nc` command on many Debian and Ubuntu systems. `ncat` is part of the Nmap project and adds TLS support and connection brokering. `socat` is a more general sibling tool that connects two data sources. Flags differ between versions, so the learner must check `nc -h` or the local man page before relying on an option.

This cheat sheet explains the common flags, the listener and client patterns, the file transfer workflow, output formats, errors, and security considerations. It is limited to authorized lab use. It does not include commands for establishing interactive shells or bypassing controls.

> [!warning]+ Plaintext tool
>
> Netcat does not encrypt traffic by default. Never send credentials, tokens, or personal data through it. Use SSH or TLS for anything sensitive.

## 2. Prerequisites

- Two lab hosts or two virtual machines on the same isolated network.
- `nc`, `ncat`, or `netcat` installed. Check the version with `nc -h` or `nc -V`.
- A lab address such as `192.168.56.10` for the listener and `192.168.56.11` for the client.
- Basic TCP understanding from [[TCP-IP-Cheat-Sheet]].
- A terminal on each host.

## 3. Command Summary

| Command | Purpose | Basic syntax |
|---|---|---|
| `nc -l` | Listen on a port | `nc -l 4444` |
| `nc -l -p` | Listen with explicit port on some builds | `nc -l -p 4444` |
| `nc host port` | Connect to a listener or service | `nc 192.168.56.10 4444` |
| `nc -v` | Verbose output | `nc -v 192.168.56.10 4444` |
| `nc -n` | Numeric addresses only | `nc -nv 192.168.56.10 4444` |
| `nc -z` | Zero input mode, port check | `nc -zv 192.168.56.10 22` |
| `nc -w` | Timeout in seconds | `nc -w 3 192.168.56.10 4444` |
| `nc -u` | Use UDP instead of TCP | `nc -u -l 4444` |
| `ncat --ssl` | TLS-protected lab connection | `ncat --ssl -l 4444` |
| `socat` | General-purpose connection tool | `socat - TCP:192.168.56.10:4444` |

## 4. Syntax and Parameters

### Listener and client roles

A listener opens a local port and waits for an inbound connection. A client opens a connection to a listener or to any TCP service. Netcat has no concept of client and server beyond this direction of connection.

On the listening lab host:

```bash
nc -lv 4444
```

`-l` means listen. `-v` prints connection details. Some builds require `-p` to specify the port, as in `nc -l -p 4444`. Check local help because the two syntaxes are not universal.

On the connecting lab host:

```bash
nc -v 192.168.56.10 4444
```

The target address and port follow the options. Text typed into the client terminal appears on the listener, and vice versa. Ctrl+C ends the session on most systems.

### Important flags

| Flag | Meaning | Notes |
|---|---|---|
| `-l` | Listen for an inbound connection | Cannot be combined with a host argument on most builds |
| `-p port` | Specify a local port | Required with `-l` on some implementations |
| `-v` | Verbose mode | Prints connection and error details |
| `-n` | Do not resolve names | Faster and avoids DNS in a lab |
| `-z` | Zero data mode | Used for checking whether a port accepts connections |
| `-w seconds` | Set connection and final net read timeout | Useful to avoid hanging sessions |
| `-u` | Use UDP | UDP has no handshake, so results are less certain |
| `-q seconds` | Quit after EOF with a delay | Available in some builds only |
| `-k` | Keep listening after a connection closes | Available in some builds only |
| `-e program` | Execute a program on connection | Dangerous and disabled in many builds; not used in this sheet |

The `-e` option is intentionally excluded from the examples. It can turn a listener into an execution service and is a common payload technique. This cheat sheet covers learning and administration tasks only.

### Checking a port

```bash
nc -zv 192.168.56.10 22
```

This attempts a connection and reports success or failure without sending data. It is a single-port check. For broader discovery use [[Nmap-Cheat-Sheet]], which is designed for that purpose and provides clearer state information.

### File transfer in the lab

On the receiving host:

```bash
nc -l 4444 > received.txt
```

On the sending host:

```bash
nc 192.168.56.10 4444 < notes.txt
```

The shell redirection connects file contents to the network stream. The listener writes the bytes to `received.txt`. Verify integrity with a hash:

```bash
sha256sum notes.txt
sha256sum received.txt
```

Both hashes should match. This is a lab-only workflow; the transfer is unencrypted.

### ncat and TLS

`ncat` is the Nmap project's implementation. `--ssl` enables TLS. `--allow` restricts source addresses. `--max-conns` limits concurrent connections. These options make it more suitable for controlled lab services.

```bash
ncat --ssl --allow 192.168.56.11 -l 4444
```

This accepts TLS connections only from the specified lab host.

## 5. Practical Examples

### Example 1 — Two-way text chat in the lab

Listener host:

```bash
nc -lv 4444
```

Client host:

```bash
nc -v 192.168.56.10 4444
```

Type a line and press Enter. The line appears on the other host. This demonstrates that netcat is a raw byte pipe.

### Example 2 — Hand-write an HTTP request

```bash
printf 'GET / HTTP/1.1\r\nHost: 192.168.56.10\r\nConnection: close\r\n\r\n' | nc 192.168.56.10 80
```

`printf` constructs the request with explicit carriage return and line feed characters. The pipe sends it to net cat, which forwards the response to standard output. Use only a lab web server.

### Example 3 — Check several lab ports

```bash
for port in 22 80 443 8080; do nc -zvw 1 192.168.56.10 "$port" 2>&1; done
```

The loop checks four common ports with a one-second timeout. Output states `succeeded` or `timed out`. This is a simple lab check, not a replacement for a port scanner.

### Example 4 — Receive a text file

```bash
nc -l 4444 > received.txt
```

Pair this with the sending command in the syntax section. Compare hashes afterwards.

### Example 5 — UDP listener and sender

```bash
nc -u -l 4444
nc -u 192.168.56.10 4444
```

UDP has no connection handshake, so the listener may start after the sender and still receive nothing. Start the listener first. Treat UDP results as less reliable than TCP.

## 6. Output Format

Illustrative verbose connection output:

```text
Connection to 192.168.56.10 4444 port [tcp/*] succeeded!
```

Illustrative port check output:

```text
nc: connect to 192.168.56.10 port 8080 (tcp) failed: Connection refused
```

Illustrative HTTP response after Example 2:

```text
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 42

<html><body>synthetic lab page</body></html>
```

All addresses and content are synthetic and shown for format only. No connection was made in this environment.

## 7. Common Errors

| Error | Cause | Fix |
|---|---|---|
| `nc: command not found` | Tool not installed | Install netcat-openbsd or ncat in the lab |
| `Connection refused` | No listener on the port | Start the listener and check the port number |
| `Address already in use` | Another process holds the port | Choose a different port or stop the lab process |
| Listener exits immediately | Client connected and disconnected | Use `-k` if the build supports keeping the listener open |
| `invalid option -- p` | Build uses a different syntax | Check `nc -h` and use `nc -l 4444` |
| Transfer hangs | No EOF sent | Close the sender's input after the file |
| Hash mismatch | Interrupted transfer or wrong listener | Retry and verify the connection was stable |
| UDP receives nothing | Listener started too late or firewall | Start the listener first and check lab firewall rules |

## 8. Troubleshooting

1. Identify the implementation with `nc -h` or `man nc`.
2. Confirm the listener is running with `ss -tlnp` on the listening host.
3. Confirm the client can reach the host with `ping` in the lab.
4. Try a simple text message before a file transfer.
5. Add `-v` to see connection details.
6. Add `-w 3` to prevent an indefinite wait.
7. Verify the port number on both hosts; a mismatch is common.
8. Check firewall rules on both lab hosts.
9. Compare hashes after any file transfer.

## 9. Security Considerations

- Netcat sends data in plaintext by default. Use `ncat --ssl` or SSH for anything sensitive.
- A listener on a high port accepts connections from any host unless restricted. Use `--allow` or lab firewall rules.
- Do not use `-e` or equivalent execution options. They create unauthenticated remote control and are outside this note's scope.
- Do not leave listeners running after the lab. Stop them with Ctrl+C.
- Netcat is commonly used in exploitation workflows. Only use it on systems you own or are explicitly authorized to test.
- Text captured from a service may contain secrets. Redact before saving notes.
- UDP traffic can be spoofed. Do not treat a UDP reply as proof of identity.
- Do not bridge a lab listener to a real network interface.

## 10. Related Notes

- [[Nmap-Cheat-Sheet]] — structured host and port discovery.
- [[SSH-Cheat-Sheet]] — encrypted remote access and file transfer.
- [[TCP-IP-Cheat-Sheet]] — ports and connection states.
- [[Wireshark-Filters-Cheat-Sheet]] — inspect netcat traffic in a capture.
- `Cheat-Sheets/Python-Local-Network-Scanner.md` is a safer scripted alternative for lab discovery when that note is written.

## 11. Implementation Differences

The name `nc` refers to several different programs, and the flags are not uniform. The OpenBSD variant used by `netcat-openbsd` supports `-l`, `-n`, `-p`, `-u`, `-v`, `-w`, and `-z`, but some builds omit keep-alive options. The traditional variant may use `-L` for a persistent listener. Ncat adds `--ssl`, `--allow`, `--deny`, `--max-conns`, and connection brokering. Socat uses an address syntax such as `TCP-LISTEN:4444` instead of separate flags.

Because of these differences, the first command in any lab should be `nc -h`, `ncat --help`, or `socat -h`. Record which implementation is installed. A command copied from a different distribution may fail or, worse, behave differently than expected.

Port checks with `-z` are single-connection probes. A closed port returns a refusal; a filtered port may time out. A timeout is not proof that a port is closed, and a success is not proof that the service is safe. Use [[Nmap-Cheat-Sheet]] when a structured port state is needed.

File transfer with netcat has no integrity or confidentiality by default. Always compare hashes after a transfer in the lab. If the file is large, prefer a tool designed for transfer, such as SSH file copy, because netcat does not resume interrupted transfers. For a temporary lab pipe, the workflow is acceptable as a teaching example.

When a UDP listener receives nothing, the cause is often timing. UDP has no handshake, so a datagram sent before the listener starts is lost. Start the listener first, use `-w` to bound the wait, and check that both hosts use the same port. A firewall that permits TCP may still drop UDP.

## References

- [Ncat Users' Guide](https://nmap.org/ncat/guide/index.html) — Nmap Project. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
- [Nmap Reference Guide](https://nmap.org/book/man.html) — Nmap Project. Fetched 2026-11-27. Confirms the project and documentation structure for Ncat.
- [OpenBSD nc(1) manual page](https://man.openbsd.org/nc) — OpenBSD project. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
- [Ubuntu netcat-openbsd package documentation](https://packages.ubuntu.com/noble/netcat-openbsd) — Ubuntu. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
- [RFC 793: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793.txt) — DARPA, September 1981. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
