---
title: TCP/IP Cheat Sheet
module: References and Resources
category: Cheat Sheets
resource_type: cheat-sheet
difficulty: beginner
status: ACTIVE
last_verified: 2026-11-27
tags:
  - cheat-sheet
  - networking
  - tcp
  - ip
url: https://www.rfc-editor.org/rfc/rfc791.txt
related_modules:
  - 01-Networking-Fundamentals/
  - 03-Network-Security/
  - 05-Linux-and-Ethical-Hacking-Tools/
  - 15-References-and-Resources/
---

# TCP/IP Cheat Sheet

> [!info]+ Key idea
>
> TCP/IP is a protocol suite that moves data between hosts on an internetwork. IP handles addressing and delivery of independent packets, while TCP adds reliability, ordering, and flow control on top.

## 1. Topic and Purpose

The name TCP/IP refers to two protocols and the larger family built around them. The Internet Protocol (IP) is defined in RFC 791, published in September 1981. RFC 791 states that IP provides two basic functions: addressing and fragmentation. It treats each datagram as an independent entity and explicitly does not provide acknowledgements, retransmission, or flow control. The Transmission Control Protocol (TCP) is defined in RFC 793 from September 1981. TCP supplies the missing reliability services by creating a connection between two endpoints and tracking every byte sent.

This cheat sheet exists to remind the learner of the fields that matter during packet analysis and of the commands that verify connectivity. It is not a replacement for the detailed protocol theory in `01-Networking-Fundamentals/Protocols/`. Use it during a lab when you need to recall a header field, a flag, a port number, or the exact syntax of a verification command.

Understanding TCP/IP matters in cybersecurity because almost every network attack and every network defence is expressed in these terms. A firewall rule refers to an IP address and a TCP port. A SYN flood abuses the TCP connection state machine. An intrusion detection rule matches a TCP flag combination. A packet capture is decoded according to the IP and TCP header layouts. Without this reference, the learner must constantly leave the lab to look up basic structure.

> [!note]+ Version note
>
> IP version 4 is specified by RFC 791. IP version 6 is specified by RFC 8200. This sheet focuses on IPv4 because the header is smaller and easier to learn first. The companion [[IPv4-IPv6-Cheat-Sheet]] covers both.

## 2. Prerequisites

- Basic binary and hexadecimal notation. A byte is eight bits; `0x3F` equals decimal 63.
- The idea of a network interface, such as `eth0` on Linux or `Ethernet0` on Windows.
- A lab host with a command shell and permission to run network commands.
- Familiarity with the concept of a port (a 16-bit number that identifies an application endpoint) and an IP address (a 32-bit logical address for IPv4).
- For packet inspection, Wireshark or tcpdump installed in the lab. See [[Wireshark-Filters-Cheat-Sheet]] and [[tcpdump-Cheat-Sheet]].

## 3. Command Summary

| Command | Purpose | Basic syntax |
|---|---|---|
| `ping` | Test reachability with ICMP echo | `ping -c 4 192.168.56.10` |
| `ping` (Windows) | Test reachability with ICMP echo | `ping -n 4 192.168.56.10` |
| `traceroute` | Show the path to a host | `traceroute 192.168.56.10` |
| `tracert` | Windows path display | `tracert 192.168.56.10` |
| `ss` | Show sockets and listening ports | `ss -tuln` |
| `netstat` | Older socket display tool | `netstat -tuln` |
| `ip addr` | Show interface addresses | `ip -br addr show` |
| `curl` | Make an HTTP request and view headers | `curl -I https://example.invalid/` |
| `getent` | Query the system name service | `getent hosts labhost.example` |

## 4. Syntax and Parameters

### IPv4 header fields

RFC 791 defines a 20-byte base header that can grow to 60 bytes with options. The fields are listed below in order.

| Field | Size | Meaning |
|---|---|---|
| Version | 4 bits | `4` for IPv4 |
| IHL | 4 bits | Internet Header Length in 32-bit words; minimum value is 5 |
| Type of Service | 8 bits | Historical precedence and delay, throughput, reliability bits |
| Total Length | 16 bits | Header plus data in bytes; maximum 65535 |
| Identification | 16 bits | Helps reassemble fragments |
| Flags | 3 bits | Reserved, DF (do not fragment), MF (more fragments) |
| Fragment Offset | 13 bits | Position of this fragment in 8-byte units |
| Time to Live | 8 bits | Upper bound on lifetime; decremented by each router |
| Protocol | 8 bits | Next protocol number, for example 6 for TCP and 17 for UDP |
| Header Checksum | 16 bits | One's complement checksum of the header only |
| Source Address | 32 bits | Sender address |
| Destination Address | 32 bits | Receiver address |
| Options | variable | Routing, timestamp, and security options |

RFC 791 notes that all hosts must be prepared to accept datagrams of at least 576 bytes. The DF bit prevents fragmentation; a datagram with DF set is discarded if it cannot be delivered without fragmentation. The TTL field is measured in seconds in the original specification, but every router that processes the datagram must reduce it by at least one, so in practice it behaves as a hop limit.

### TCP header fields

RFC 793 defines a 20-byte base TCP header with optional extensions.

| Field | Size | Meaning |
|---|---|---|
| Source Port | 16 bits | Sending application endpoint |
| Destination Port | 16 bits | Receiving application endpoint |
| Sequence Number | 32 bits | Byte position of the first data byte |
| Acknowledgment Number | 32 bits | Next byte the receiver expects |
| Data Offset | 4 bits | Header length in 32-bit words |
| Flags | 6 bits plus reserved | URG, ACK, PSH, RST, SYN, FIN |
| Window | 16 bits | Receive buffer space advertised to the peer |
| Checksum | 16 bits | Covers header and data |
| Urgent Pointer | 16 bits | Used with URG |
| Options | variable | MSS, window scale, timestamps, SACK |

The six flags are the most important part for a learner. SYN starts a connection. ACK acknowledges data. FIN ends a connection gracefully. RST resets a connection immediately. PSH asks the receiver to pass data to the application without buffering. URG marks urgent data.

### Three-way handshake

1. The client sends a segment with SYN set and an initial sequence number.
2. The server replies with SYN and ACK set, acknowledging the client sequence number plus one, and providing its own initial sequence number.
3. The client sends ACK, acknowledging the server sequence number plus one.

The connection can then carry data. A graceful close uses FIN and ACK in both directions. A RST indicates an error or a refusal and skips the graceful close.

### `ping`

`ping` sends ICMP echo request packets and reports echo replies. It tests reachability and round-trip time but does not prove that a TCP service is available. On Linux, `-c` sets the packet count. On Windows, `-n` sets the count. `-s` sets payload size on Linux; `-l` sets buffer size on Windows.

```bash
ping -c 4 -s 56 192.168.56.10
```

```powershell
ping -n 4 -l 56 192.168.56.10
```

Four echo requests are sent with a 56-byte payload. The reader must replace the example address with a lab host.

### `ss`

`ss` is the modern Linux socket statistics tool from iproute2. `-t` shows TCP sockets, `-u` shows UDP sockets, `-l` shows only listening sockets, and `-n` disables name resolution. Adding `-p` shows the process, which usually requires elevated privileges.

```bash
ss -tulnp
```

The output lists the protocol, receive and send queue sizes, local address and port, peer address and port, state, and process.

### `curl`

`curl` transfers data using a URL. `-I` requests only the response headers using the HEAD method. `-v` enables verbose protocol detail. `-k` disables certificate verification and must not be used outside a controlled lab.

```bash
curl -I https://www.example.com/
```

This is a synthetic illustration using a reserved example domain. No request is sent in this environment.

## 5. Practical Examples

### Example 1 — Verify lab reachability

```bash
ping -c 3 192.168.56.10
```

Expected result on a healthy lab network: three replies with a round-trip time in milliseconds. If the host is down, the tool reports 100 percent packet loss.

### Example 2 — Inspect listening TCP ports on the lab host

```bash
ss -tln
```

The reader should identify the local address `0.0.0.0:22` or `127.0.0.1:22` if an SSH service is listening. An address of `0.0.0.0` means all interfaces; `127.0.0.1` means loopback only.

### Example 3 — Follow a TCP handshake in a capture

```bash
tcpdump -n -i eth0 'tcp port 80 and host 192.168.56.10'
```

This uses tcpdump to display traffic to or from the lab host on HTTP port 80. The flags appear as `[S]`, `[S.]`, and `[.]` in the output, corresponding to SYN, SYN-ACK, and ACK. See [[tcpdump-Cheat-Sheet]] for flag filters.

### Example 4 — Display IPv4 header details

```bash
tcpdump -n -v -c 2 -i any icmp
```

The `-v` flag adds TTL, identification, total length, flags, and protocol to each printed line. This directly exposes the fields listed in the IPv4 header table.

## 6. Output Format

Illustrative `ping` output on Linux looks like this:

```text
PING 192.168.56.10 (192.168.56.10) 56(84) bytes of data.
64 bytes from 192.168.56.10: icmp_seq=1 ttl=64 time=0.412 ms
64 bytes from 192.168.56.10: icmp_seq=2 ttl=64 time=0.388 ms

--- 192.168.56.10 ping statistics ---
3 packets transmitted, 2 received, 33% packet loss, time 2043 ms
```

The `ttl=64` value suggests the remote host started with a TTL of 64 and the path did not decrement it, which is typical on a local network. The packet loss could indicate a dropped reply. This output is illustrative and was not generated in this environment.

Illustrative `ss -tln` output:

```text
State   Recv-Q  Send-Q  Local Address:Port  Peer Address:Port
LISTEN  0       128     0.0.0.0:22          0.0.0.0:*
LISTEN  0       511     127.0.0.1:5432      0.0.0.0:*
```

## 7. Common Errors

| Error | Cause | Fix |
|---|---|---|
| `ping: unknown host` | Name resolution failed | Use the numeric lab address or check DNS with `getent hosts` |
| 100 percent packet loss | Host down, firewall blocking ICMP, or wrong subnet | Verify with `ip addr`, check the lab topology |
| `ss: command not found` | Minimal system without iproute2 | Install iproute2 or use `netstat` if present |
| `curl: (60) SSL certificate problem` | Untrusted certificate | Use a valid lab certificate; avoid `-k` outside the lab |
| Connection refused | No service listening on the port | Check `ss -tln` and the service configuration |
| `tcpdump: permission denied` | Capture requires elevated privileges | Run in the lab with the required capability or as root |

## 8. Troubleshooting

1. Check the local address with `ip -br addr show`. Confirm the interface is up and has an address in the lab subnet.
2. Ping the default gateway first. A gateway failure indicates a local configuration or link problem.
3. Ping the target by address. If this works but pinging by name fails, the problem is DNS; use [[DNS-Cheat-Sheet]].
4. Use `ss -tln` to confirm that a service listens on the expected port and interface.
5. Capture with tcpdump while generating traffic. A SYN with no SYN-ACK suggests a firewall or a down service. A SYN-ACK with no final ACK suggests an asymmetric path or a client problem.
6. Check TTL in captured packets. A very low TTL on arrival may indicate a long path or a TTL manipulation issue.
7. Compare the DF flag with the path MTU. If a large packet disappears but a small one succeeds, fragmentation is involved.
8. Record the exact commands, output, and timestamps in the lab notebook.

## 9. Security Considerations

- ICMP reachability does not imply service availability. A host can answer ping while refusing every TCP connection.
- A low TTL can be used in traceroute-style discovery. Treat unexpected topology information as an observation, not proof.
- TCP flags can be spoofed. A packet capture shows what crossed the interface, not who truly originated the traffic.
- Port scanning produces traffic that can be logged. Scan only hosts you own or are authorized to test.
- Do not use `curl -k` against real services. Disabling certificate verification removes protection against interception.
- Freeze and store captures with a hash when they may be used as evidence. See `09-Digital-Forensics/` for chain-of-custody practice.
- Keep the lab on documentation ranges and private lab ranges. Do not point verification commands at third-party systems.

## 10. Related Notes

- [[IPv4-IPv6-Cheat-Sheet]] — address formats and the transition from IPv4.
- [[Subnetting-Cheat-Sheet]] — masks and subnet boundaries.
- [[Wireshark-Filters-Cheat-Sheet]] — graphical packet analysis.
- [[tcpdump-Cheat-Sheet]] — command-line capture.
- [[Netcat-Cheat-Sheet]] — manual TCP connections in a lab.

## References

- [RFC 791: Internet Protocol](https://www.rfc-editor.org/rfc/rfc791.txt) — Information Sciences Institute, USC, September 1981. Fetched 2026-11-27. Confirmed the header layout, TTL behaviour, DF and MF flags, and the 576-byte reassembly minimum.
- [RFC 793: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793.txt) — DARPA, September 1981. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
- [Wireshark Display Filter Reference](https://www.wireshark.org/docs/dfref/) — Wireshark Foundation. Fetched 2026-11-27.
- [tcpdump(8) manual page](https://man7.org/linux/man-pages/man8/tcpdump.8.html) — Linux man-pages project. Fetched 2026-11-27.
- [ss(8) manual page](https://man7.org/linux/man-pages/man8/ss.8.html) — Linux man-pages project. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
