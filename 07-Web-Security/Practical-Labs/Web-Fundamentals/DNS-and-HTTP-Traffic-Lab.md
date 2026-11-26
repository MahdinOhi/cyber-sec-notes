---
title: DNS and HTTP Traffic Lab
aliases:
  - Loopback Traffic Observation Lab
tags:
  - web-security
  - practical-lab
  - networking
type: lab
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# DNS and HTTP Traffic Lab

> [!info]+ Key idea
>
> Before an HTTP request leaves the machine, the browser resolves a hostname to an IP address. In this lab you observe loopback resolution and HTTP traffic with local tools. You never capture traffic from a public network.

## Title

DNS and HTTP Traffic Lab. Local observation of hostname resolution and HTTP exchange on loopback.

## Objective

You will compare how `localhost` and `127.0.0.1` resolve. You will start a local HTTP server and capture only loopback traffic with a local tool. You will identify DNS resolution, TCP connection, and HTTP request and response in the captured data. You will explain which parts are visible without TLS and which parts TLS hides.

## Difficulty

Intermediate. Basic networking terms such as DNS, IP, and TCP are helpful.

## Learning Outcomes

After finishing this lab, you can:

1. Resolve `localhost` and `127.0.0.1` with platform tools.
2. Explain why a loopback address needs no external DNS answer.
3. Capture HTTP traffic on the loopback interface only.
4. Identify a TCP handshake and an HTTP exchange in a local capture.
5. Explain what TLS would hide from an observer.
6. Keep all capture and requests inside the local machine.

## Prerequisites

- Python 3.11 or newer.
- `curl` 8 or newer.
- Wireshark or `tshark` installed locally, optional but recommended.
- Platform name resolution tools: `nslookup` or `Resolve-DnsName` on Windows, `getent` or `dig` on Linux and macOS.

## Required Tools

| Tool | Purpose |
|---|---|
| Python 3.11+ | Runs the local HTTP server. |
| `curl` | Generates local HTTP requests. |
| Wireshark or `tshark` | Captures and displays loopback packets. |
| `nslookup` / `Resolve-DnsName` / `getent` | Resolves local names. |

## Software Versions

Use Python 3.11, `curl` 8.x, and a current Wireshark release if you capture packets. Record your versions.

```bash
python --version
curl --version
```

These commands print versions. Packet capture may require administrator rights on Windows.

## Lab Architecture

The client and server are on the same host. Resolution maps a name to a loopback address. The HTTP exchange travels through the loopback interface, which a local capture tool can observe.

```mermaid
flowchart LR
  N["Name localhost"] --> R["Local resolver and hosts file"]
  R --> IP["127.0.0.1 loopback"]
  CL["curl client"] --> IP
  IP --> SRV["Python server on port 8094"]
  SRV --> CAP["Local packet capture"]
  CAP --> AN["Analyze DNS and HTTP layers"]
```

The capture tool observes packets on the loopback interface. No traffic goes to a router or an external DNS resolver for `127.0.0.1`.

## Environment Setup

```python
# simple_server.py - local HTTP server on 127.0.0.1:8094.
from http.server import BaseHTTPRequestHandler, HTTPServer

class Handler(BaseHTTPRequestHandler):
    def do_GET(self):
        body = b"<!doctype html><title>Traffic lab</title><p>dummy page</p>"
        self.send_response(200)
        self.send_header("Content-Type", "text/html; charset=utf-8")
        self.send_header("Content-Length", str(len(body)))
        self.end_headers()
        self.wfile.write(body)

HTTPServer(("127.0.0.1", 8094), Handler).serve_forever()
```

This server returns a tiny dummy page. It binds to the loopback address only.

```bash
python simple_server.py
```

Start it in one terminal and leave it running.

## Safety Requirements

> [!warning]+ Authorized use only
>
> Capture only on the loopback interface and only traffic you generate yourself. Do not capture traffic from a shared network or a network interface belonging to other users.

- Do not run a capture in promiscuous mode on a public network.
- Do not resolve or request public hostnames in this lab.
- Stop the capture as soon as you finish the requests.
- Handle capture files as sensitive even though this one contains dummy data.

## Step-by-Step Procedure

1. Resolve `localhost` with your platform tool. Resolve `127.0.0.1` as a literal address.
2. Start the packet capture filtered to loopback traffic on port 8094.
3. Start the local HTTP server.
4. Send `curl http://127.0.0.1:8094/` and then `curl http://localhost:8094/`.
5. Stop the capture and open it in the analyzer.
6. Find the TCP handshake: SYN, SYN-ACK, ACK.
7. Find the HTTP GET request and the HTTP 200 response.
8. Compare the two requests and note any difference in the Host header.
9. Explain what an observer would see if the connection used HTTPS.

## Commands and Code

```powershell
# Windows: resolve localhost and inspect the hosts file mapping.
Resolve-DnsName localhost
Get-Content C:\Windows\System32\drivers\etc\hosts | Select-String "localhost"
```

The first command asks the system resolver for `localhost`. The second reads the hosts file entry that maps the name to loopback. A hosts file entry is checked before external DNS.

```bash
# Linux and macOS equivalents.
getent hosts localhost
```

This prints the loopback mapping from the system's name service switch. No external DNS query is needed for loopback resolution.

```bash
# Generate two requests to the local server.
curl http://127.0.0.1:8094/
curl http://localhost:8094/
```

The first request uses a literal IP. The second uses a name that resolves to the same IP. The server sees a different `Host` header in each case.

```bash
# Capture loopback traffic with tshark, if installed.
tshark -i lo -f "tcp port 8094" -w lab_capture.pcapng
```

This starts a capture on the loopback interface named `lo`. The capture filter `tcp port 8094` records only the lab traffic. On Windows the interface name differs; use `tshark -D` to list interfaces and pick the loopback adapter. Stop the capture with Ctrl+C.

> [!note]+ Platform difference
>
> Windows loopback capture needs Npcap installed in loopback mode. If capture is unavailable, use browser devtools and `curl -v` to observe the HTTP layer and record that packet capture was not performed.

```text
Frame summary to look for in the analyzer:
1  Client -> Server  TCP SYN
2  Server -> Client  TCP SYN, ACK
3  Client -> Server  TCP ACK
4  Client -> Server  HTTP GET / HTTP/1.1
5  Server -> Client  HTTP/1.1 200 OK
```

This list is a guide, not captured evidence. Real frame numbers and timing depend on your machine.

## Expected Output

Illustrative, not captured evidence.

```text
Host: 127.0.0.1:8094
```

and for the named request:

```text
Host: localhost:8094
```

Both reach the same server. The resolution step maps `localhost` to `127.0.0.1` before the TCP connection opens. The HTTP layer shows the request line, headers, status line, and body as plain text because TLS is not used.

## Technical Explanation

A URL with a hostname goes through several steps before data moves. The browser extracts the host, asks the system resolver for an address, opens a TCP connection, negotiates TLS if the scheme is HTTPS, and then sends the HTTP request. This course covers the full request journey in [[Browser-Request-Journey]]; this lab observes the first steps locally.

Name resolution uses a sequence of sources. The local hosts file is usually checked first. Then the operating system may use DNS, multicast name resolution, or other providers. Special names such as `localhost` are predefined. A literal IP such as `127.0.0.1` skips resolution entirely.

The loopback interface is a virtual network device that routes traffic back to the same machine. Packets on loopback do not reach a physical network. A capture tool can still see them because the operating system exposes the interface.

TCP opens a connection with a three-way handshake before HTTP data flows. The client sends SYN, the server replies SYN-ACK, and the client sends ACK. After the exchange, a close sequence ends the connection. HTTP is an application layer protocol carried inside TCP segments.

Without TLS, every HTTP header and body byte is visible to a local observer. With TLS, an observer can still see IP addresses, ports, timing, and approximate packet sizes. The request line, headers, and body are encrypted. DNS queries may also be visible unless encrypted DNS is used. This distinction is the reason HTTPS is the default for real sites.

### Extended Resolution Reference

Name resolution follows a local sequence before it asks external servers. The browser checks its own cache. The operating system checks the hosts file. It then queries configured name servers, possibly using encrypted transports. A result carries a time to live that tells caches how long to keep it. A negative result can also be cached. This sequence explains why a hosts file change may not take effect immediately and why flushing a DNS cache is a common troubleshooting step.

Special names are defined outside normal DNS. `localhost` maps to loopback by convention. The `.local` suffix often uses multicast name resolution. A lab should avoid these special cases unless the goal is to study them. Use literal addresses when you want deterministic behavior.

### Loopback in Detail

The loopback interface is a virtual device. Packets sent to `127.0.0.1` are delivered back to the same host without reaching a network adapter. On IPv6, `::1` serves the same role. A server bound to `127.0.0.1` cannot be reached from another machine, which makes it safe for labs. A server bound to `0.0.0.0` listens on every interface and may be reachable from a shared network. Check your bind address before running any lab server.

### Reading a Capture

Start with the layers. The lowest frames show IP addresses and protocol numbers. Above that, TCP shows ports, sequence numbers, and flags. The SYN, SYN-ACK, ACK sequence establishes a connection. Flags such as PSH and ACK carry data. Above TCP, HTTP shows the request line, headers, and body as readable text when TLS is absent. Follow one stream in the analyzer rather than reading frames in isolation. Most tools offer a Follow TCP Stream action that reassembles the conversation.

With TLS, the same layers exist but the HTTP payload appears as encrypted bytes. You still see the destination IP, the port, packet sizes, and timing. That residual information is why metadata privacy matters. Encrypted DNS removes the visible hostname query but not the destination address.

### Capture Ethics

A packet capture tool can see traffic from other users on a shared network. That is why this lab restricts both the interface and the port filter. Even on loopback, handle the capture file carefully. Delete it when you no longer need it. Never publish a capture that contains credentials or personal data, even from a lab.

### Self-Check Questions

1. Which file is often checked before DNS? The hosts file.
2. Why does `127.0.0.1` need no resolution? It is a literal address.
3. Name the three TCP handshake packets. SYN, SYN-ACK, ACK.
4. What does TLS hide from a capture? Request and response content.
5. Why is a port filter useful? It limits the capture to the lab traffic.

### Recording Your Evidence

Write a short table with the resolution result, the interface used, and the layers you observed. If capture was unavailable, state that plainly and describe what `curl -v` showed instead. An honest record of a limitation is more useful than a guessed answer.

## Security Analysis

Several security lessons come from this simple capture:

- Plain HTTP exposes metadata and content to anyone on the path. See [[HTTP-versus-HTTPS]].
- Hostname resolution is a trust boundary. If an attacker can change name resolution, they can redirect traffic. This is outside the lab and belongs to `03-Network-Security/`.
- Cookies in a plain HTTP request are readable by an observer. See [[Cookie-Inspection-Lab]].
- A local capture tool is powerful. Use it only on traffic you own.
- Encrypted DNS changes what an observer learns but does not replace HTTPS.

The lab uses dummy data and loopback only. No sensitive information crosses a real network.

### Further Practice

Send an HTTPS request to a local server with a self-signed certificate and capture it on loopback. Compare the captured bytes with the plain HTTP case. You will still see addresses, ports, and packet sizes, but the request line and headers are gone. Record the comparison in your notes. This single exercise makes the value of TLS concrete.

### Reading TCP Flags

A SYN packet begins a connection. A SYN-ACK replies from the server. An ACK completes the handshake. Data packets carry PSH and ACK. A FIN begins an orderly close, and RST signals an abrupt reset. A capture that ends with RST often means the service rejected the connection or an application closed a socket early. Understanding these flags helps you distinguish a server that never listened from one that listened and refused.

### Name Resolution in the Lab

The lab resolved `localhost` locally. A real request to a public host would query a recursive resolver. That query reveals the hostname to the resolver unless encrypted DNS is used. The resolved address then determines the destination IP visible to a network observer. This is why TLS does not hide the site you connect to, only what you send. Keep this distinction clear in your notes.

### Capture Hygiene

Use a capture filter that matches only the lab port. Stop the capture immediately after the last request. Delete the file after analysis. Never capture on an interface that carries traffic from other users. If your platform cannot capture loopback cleanly, note the limitation and use verbose client output instead. An honest limitation is better than a misleading capture.

### Self-Check

State why literal addresses skip resolution. State which file often overrides DNS locally. Name the three handshake packets. State what TLS hides and what it leaves visible. Explain why a port filter matters. Answer these before you close the lab.

## Verification

You completed the lab when:

1. `localhost` resolves to a loopback address on your platform.
2. The literal address `127.0.0.1` needs no name lookup.
3. Both requests reach the local server.
4. The capture shows a TCP handshake and an HTTP exchange, or you recorded that capture was unavailable.
5. The two requests differ in the `Host` header.
6. You can state what TLS would hide.
7. The capture stopped and no public traffic was recorded.

## Troubleshooting

| Problem | Likely cause | Fix |
|---|---|---|
| No packets in capture | Wrong interface selected | List interfaces and choose loopback. |
| Windows capture fails | Npcap not installed in loopback mode | Install Npcap or skip capture and note it. |
| Resolution returns an unexpected address | Local hosts file override | Inspect the hosts file entry. |
| Connection refused | Server not running | Start `simple_server.py` on port 8094. |
| Capture file is large | Filter not applied | Use the port filter and stop sooner. |

## Cleanup

1. Stop the packet capture with Ctrl+C.
2. Stop the HTTP server with Ctrl+C.
3. Delete `lab_capture.pcapng` if it contains no needed evidence.
4. Confirm no listener remains on port 8094.
5. Record any platform limitation you encountered.

## Review Questions

1. Why does `127.0.0.1` not need DNS resolution?
2. Which file often maps `localhost` before DNS is consulted?
3. What are the three packets of a TCP handshake?
4. Why do the two requests have different `Host` headers?
5. What can an observer still see when TLS is used?
6. Why must you capture only on loopback in this lab?
7. Which HTTP information is hidden by TLS?

## References

- [RFC 1035: Domain Names - Implementation and Specification](https://www.rfc-editor.org/rfc/rfc1035) — Internet Engineering Task Force. Accessed 2026-11-26.
- [RFC 1123: Requirements for Internet Hosts](https://www.rfc-editor.org/rfc/rfc1123) — Internet Engineering Task Force. Accessed 2026-11-26.
- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark Foundation. Accessed 2026-11-26.
- [curl documentation](https://curl.se/docs/manpage.html) — curl project. Accessed 2026-11-26.
- [Python http.server](https://docs.python.org/3/library/http.server.html) — Python Software Foundation. Accessed 2026-11-26.
