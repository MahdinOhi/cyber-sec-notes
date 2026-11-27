---
title: tcpdump Cheat Sheet
module: References and Resources
category: Cheat Sheets
resource_type: cheat-sheet
difficulty: intermediate
status: ACTIVE
last_verified: 2026-11-27
tags:
  - cheat-sheet
  - networking
  - tcpdump
  - packet-analysis
url: https://man7.org/linux/man-pages/man8/tcpdump.8.html
related_modules:
  - 01-Networking-Fundamentals/
  - 03-Network-Security/
  - 05-Linux-and-Ethical-Hacking-Tools/
  - 09-Digital-Forensics/
  - 15-References-and-Resources/
---

# tcpdump Cheat Sheet

> [!info]+ Key idea
>
> tcpdump prints a description of packets that match a boolean expression on a network interface, or reads and writes saved capture files. It is the command-line counterpart of Wireshark and uses libpcap filter syntax.

## 1. Topic and Purpose

The tcpdump manual page states that the tool prints packet contents for packets matching a boolean expression. It can write raw packets to a savefile with `-w`, read them back with `-r`, and read a list of files with `-V`. Without `-c`, capture continues until interrupted by SIGINT or SIGTERM. When it finishes, tcpdump reports packets captured, packets received by filter, and packets dropped by the kernel.

This tool is essential when a graphical analyzer is unavailable, when working over a remote shell in a lab, or when capturing a small, focused set of packets for a report. It is also a good way to learn header fields because verbose output prints them directly.

This cheat sheet summarizes the flags, the pcap-filter expression syntax, the output format, common errors, and safe lab usage. Detailed protocol analysis belongs in `01-Networking-Fundamentals/Practical-Labs/` and [[Wireshark-Filters-Cheat-Sheet]].

> [!warning]+ Authorization
>
> Capturing traffic on a network you do not own or administer can violate privacy laws and policy. Use a personal virtual machine, an isolated lab segment, or an authorized assessment only.

## 2. Prerequisites

- A Unix-like lab host with tcpdump installed.
- Sufficient privilege to open a capture interface. Reading a saved file does not require special privileges.
- Understanding of IP, TCP, UDP, and ICMP from [[TCP-IP-Cheat-Sheet]].
- A lab address plan using documentation or private ranges.
- A terminal where you can stop the capture with Ctrl+C.

## 3. Command Summary

| Flag | Purpose | Example |
|---|---|---|
| `-i` | Select interface | `tcpdump -i eth0` |
| `-D` | List available interfaces | `tcpdump -D` |
| `-n` | Do not resolve names | `tcpdump -n` |
| `-c` | Stop after N packets | `tcpdump -c 10` |
| `-w` | Write raw packets to a file | `tcpdump -w lab.pcap` |
| `-r` | Read packets from a file | `tcpdump -r lab.pcap` |
| `-e` | Print link-layer header | `tcpdump -e` |
| `-v`, `-vv`, `-vvv` | Increase verbosity | `tcpdump -vv` |
| `-A` | Print payload as ASCII | `tcpdump -A` |
| `-X`, `-XX` | Print hex and ASCII | `tcpdump -X` |
| `-q` | Quick, shorter output | `tcpdump -q` |
| `-t`, `-tt`, `-ttt`, `-tttt` | Change timestamp format | `tcpdump -tttt` |
| `-s` | Set snapshot length | `tcpdump -s 128` |
| `-p` | Do not use promiscuous mode | `tcpdump -p` |
| `-Z` | Drop privileges after opening the device | `tcpdump -Z labuser` |

## 4. Syntax and Parameters

### Command form

The manual page recommends this pattern: options first, then a `--` delimiter, then the expression as a single quoted string. This works across shells and getopt implementations. On Windows with `cmd.exe`, single quotes must be replaced with double quotes.

```bash
tcpdump -n -i eth0 -c 20 -- 'tcp port 80'
```

If no expression is given, all packets on the chosen interface are dumped. If no interface is given, tcpdump searches for the lowest numbered configured up interface, excluding loopback. On Linux, the pseudo-interface `any` captures from all regular interfaces but does not use promiscuous mode.

### Expression primitives

| Primitive | Meaning |
|---|---|
| `host ADDRESS` | Packets to or from the address |
| `src host ADDRESS` | Packets from the address |
| `dst host ADDRESS` | Packets to the address |
| `net NETWORK` | Packets to or from a network |
| `src net`, `dst net` | Direction-specific network match |
| `port NUMBER` | Packets with the port in source or destination |
| `src port`, `dst port` | Direction-specific port match |
| `portrange A-B` | Any port in a range |
| `ether host MAC` | Ethernet address match |
| `ether broadcast`, `ether multicast` | Link-layer broadcast or multicast |
| `ip`, `ip6`, `arp`, `rarp` | Protocol match |
| `tcp`, `udp`, `icmp`, `icmp6` | Transport or control protocol match |
| `tcp[tcpflags] & tcp-syn != 0` | TCP flag bit test |

Primitives combine with `and`, `or`, and `not`. Parentheses must be quoted or escaped so the shell does not interpret them.

### Important flag details

- `-c count` exits after receiving or reading the given number of packets.
- `-C file_size` rotates savefiles before a file exceeds the size. The default unit is one million bytes; suffixes `k`, `m`, and `g` change the unit.
- `-W filecount` limits the number of rotated files.
- `-G rotate_seconds` rotates files on a time interval and expects a strftime time format in the `-w` name.
- `-s snaplen` sets bytes captured per packet. The default in the fetched manual page is 262144 bytes. Truncated packets are marked with `[|proto]`. Setting snaplen to 0 restores the default for backward compatibility.
- `-S` prints absolute TCP sequence numbers instead of relative ones.
- `-tttt` prints a date-prefixed timestamp; `-ttt` prints a delta from the previous line; `-ttttt` prints a delta from the first line.
- `-A` prints payload as ASCII and is useful for plain text protocols. It has no effect with `-x` or `-X`.
- `-X` prints hex and ASCII; `-XX` includes the link-layer header.
- `-e` prints the link-layer header, which reveals MAC addresses and VLAN tags.
- `-p` disables promiscuous mode but does not guarantee the interface is not already in that mode.
- `-Z user` changes the user after opening the capture device, reducing the privileges held during output.

## 5. Practical Examples

### Example 1 — List interfaces and capture on all of them

```bash
tcpdump -D
tcpdump -n -i any
```

`-D` lists interfaces with numbers and names. The `any` pseudo-interface captures from all regular interfaces on supported Linux systems. Captures on `any` are not promiscuous.

### Example 2 — Capture ICMP in the lab

```bash
tcpdump -n -c 5 -- 'icmp'
```

This captures five ICMP packets without name resolution. Run a ping in another terminal to generate traffic.

### Example 3 — Capture traffic for one lab host and port

```bash
tcpdump -n -i eth0 -- 'host 192.168.56.10 and port 53'
```

This shows DNS traffic to or from the lab host. Add `src host` or `dst host` to restrict direction.

### Example 4 — Show TCP handshake packets

```bash
tcpdump -n -- 'tcp[tcpflags] & (tcp-syn|tcp-fin) != 0'
```

This matches packets with SYN or FIN set, which are the start and end of TCP conversations. The manual page gives this exact example.

### Example 5 — Save and reread a capture

```bash
tcpdump -v -w lab.pcap -- 'port 8080'
tcpdump -n -r lab.pcap
```

The first command writes raw packets and prints a live packet count because of `-v`. The second reads them back. Savefiles use the pcap format, and a `.pcap` extension is recommended even though tcpdump does not add one.

### Example 6 — Print link-layer addresses

```bash
tcpdump -e -n -c 3 -- 'arp'
```

The output shows ARP requests and replies with MAC addresses. This makes the layer 2 mapping visible.

### Example 7 — Print payload as ASCII

```bash
tcpdump -A -n -c 5 -- 'tcp port 80'
```

Use this in the lab to see plaintext HTTP requests. It will not reveal HTTPS payloads because those are encrypted.

## 6. Output Format

Illustrative ICMP output:

```text
10:01:02.123456 IP 192.168.56.10 > 192.168.56.1: ICMP echo request, id 4, seq 1, length 64
10:01:02.124001 IP 192.168.56.1 > 192.168.56.10: ICMP echo reply, id 4, seq 1, length 64
```

Illustrative TCP output as described by the manual page:

```text
IP lab.1023 > server.80: Flags [S], seq 768512, win 4096, options [mss 1024]
IP server.80 > lab.1023: Flags [S.], seq 947648, ack 768513, win 4096, options [mss 1024]
IP lab.1023 > server.80: Flags [.], ack 1, win 4096
```

The flag letters are S for SYN, . for ACK, P for PSH, F for FIN, R for RST, and U for URG. The manual page notes that sequence numbers after the first line are printed relative to the initial sequence number unless `-S` is used. All addresses and values here are synthetic and illustrative.

The final summary resembles:

```text
5 packets captured
7 packets received by filter
0 packets dropped by kernel
```

The meaning of "received by filter" is platform dependent. "Dropped by kernel" indicates a lack of buffer space.

## 7. Common Errors

| Error | Cause | Fix |
|---|---|---|
| `tcpdump: permission denied` | No privilege for capture devices | Run in the lab with the required capability or privilege |
| `No suitable interface found` | Wrong `-i` value | List interfaces with `-D` |
| Expression parse error | Unquoted parentheses or operators | Quote the whole expression |
| `[|proto]` in output | Snapshot too small | Increase `-s` or use the default |
| `0 packets captured` | Wrong filter or no traffic | Start with a broad filter such as `icmp` and generate traffic |
| Dropped packets reported | Kernel buffer too small | Reduce traffic or increase the buffer with `-B` |
| Bad checksum messages | Checksum offload on the interface | Use `-K` to disable verification in the lab |
| Savefile unreadable | File truncated or wrong format | Recreate with `-w` and check with `-r` |

## 8. Troubleshooting

1. Verify the interface with `tcpdump -D`.
2. Run `tcpdump -n -c 5` with no filter to confirm capture works at all.
3. Add a protocol filter such as `icmp`, `tcp`, or `udp`.
4. Add host and port constraints one at a time.
5. Quote the expression to prevent shell interpretation of parentheses and operators.
6. If output is hard to read, add `-v` for headers, `-e` for link-layer data, or `-q` for shorter lines.
7. If packets are truncated, remove `-s` or use a larger snaplen.
8. If a live capture misses packets, lower the traffic rate or write to a file with `-w`.
9. Record the exact command, interface, filter, and summary counts in the lab notes.

## 9. Security Considerations

- Capture only on authorized interfaces. Even passive capture exposes plaintext credentials from legacy protocols.
- tcpdump can print payloads. Do not store captures containing real secrets, and redact before sharing.
- Privileged capture is powerful. Use `-Z user` where supported to drop privileges after opening the device.
- Promiscuous mode may be observable on a shared network. Use `-p` when only locally addressed packets are needed.
- A filter is not a security control; it only limits what tcpdump processes and displays.
- Saved captures are evidence-like data. Record hashes and timestamps if they may be used in a formal exercise.
- Do not use tcpdump to reconstruct conversations about systems outside the authorized lab.

## 10. Related Notes

- [[Wireshark-Filters-Cheat-Sheet]] — graphical analysis and display filters.
- [[TCP-IP-Cheat-Sheet]] — header fields shown in verbose output.
- [[DNS-Cheat-Sheet]] — DNS traffic filters.
- [[HTTP-HTTPS-Cheat-Sheet]] — plaintext versus encrypted payloads.
- [[Routing-Cheat-Sheet]] — path verification with traceroute.

## References

- [tcpdump(8) manual page](https://man7.org/linux/man-pages/man8/tcpdump.8.html) — Linux man-pages project. Fetched 2026-11-27. Confirmed the synopsis, the listed flags, the expression guidance, the recommended quoting pattern, and the output format descriptions.
- [pcap-filter(7) manual page](https://man7.org/linux/man-pages/man7/pcap-filter.7.html) — Linux man-pages project. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
- [Wireshark Display Filter Reference](https://www.wireshark.org/docs/dfref/) — Wireshark Foundation. Fetched 2026-11-27.
- [RFC 791: Internet Protocol](https://www.rfc-editor.org/rfc/rfc791.txt) — Information Sciences Institute, USC, September 1981. Fetched 2026-11-27.
- [tcpdump official site](https://www.tcpdump.org/) — tcpdump project. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
