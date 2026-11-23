---
title: Packet Capture
aliases:
  - PCAP
  - Sniffing for Defense
tags:
  - network-security
  - monitoring
  - wireshark
  - tcpdump
type: defense-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Packet Capture

> [!info]+ Key idea
>
> Packet capture is the process of copying raw network frames as they pass an observation point and writing them to disk or analysing them live. It provides the highest possible fidelity for investigation, but only sees traffic that physically traverses the sensor, and it raises real privacy and storage concerns. Mastery of capture filters, display filters, and `tshark` is a core defensive skill.

## 1. What Capture Actually Observes

A network interface card (NIC) normally accepts frames addressed to its own MAC address, broadcast frames, and multicast groups it joined. Promiscuous mode tells the NIC to pass every frame on the wire to the operating system, whether addressed to it or not. On a switched network, however, a sensor in promiscuous mode still only sees traffic that the switch forwards to its port, which is why capture points matter: a network TAP (a hardware device that copies the electrical or optical signal) or a SPAN port (a switch feature that mirrors one port's traffic to another) is required to see someone else's conversation.

> [!warning]+ Authorised use only
>
> Capture only traffic on networks you own or are explicitly authorised to monitor. Capturing third-party traffic can violate privacy and intercept laws. In the lab use the internal network `192.168.56.0/24` and prepared PCAP files. Never attach a sensor to a production or public network for learning.

The capture path has four layers:

- The hardware or virtual switch copies frames to the sensor interface.
- The NIC driver and kernel packet socket (libpcap on Linux/BSD, Npcap on Windows) expose frames to user space.
- A capture tool (`tcpdump`, `dumpcap`, Wireshark) writes frames to a PCAP or PCAPNG file, adding timestamps and metadata.
- Analysis tools read the file offline with display filters and statistics.

## 2. PCAP and PCAPNG File Structure

A classic PCAP file begins with a 24-byte global header (magic number, version, timezone, snapshot length, and link type), followed by one 16-byte record header per packet (timestamp seconds, timestamp microseconds, captured length, original length) and the captured frame bytes. PCAPNG is a newer container that supports multiple interfaces, comments, and enhanced metadata. Understanding the headers matters because a wrong link type or snapshot length produces misleading analysis.

| Field | Purpose | Typical value |
|---|---|---|
| Magic number | Identifies byte order and format | `0xa1b2c3d4` (big-endian) or `0xd4c3b2a1` |
| Version | File format version | 2.4 |
| Snaplen | Maximum bytes stored per packet | 65535 (full) or 96–128 (headers only) |
| Network | Link-layer type | 1 = Ethernet, 101 = raw IP, 105 = 802.11 |
| incl_len | Bytes actually stored for this packet | Varies |
| orig_len | Original frame length on the wire | Varies |

A small snaplen is a privacy and storage win: capturing only the first 96 bytes records Layer 2–4 headers and often the start of application data, without payloads. The trade-off is that deep payload analysis becomes impossible.

## 3. Capture Filters versus Display Filters

This distinction confuses nearly every beginner.

- A capture filter is applied before packets are written, uses the Berkeley Packet Filter (BPF) syntax, and cannot be undone without recapturing. Use it to limit volume.
- A display filter is applied when reading a file or viewing a live capture, uses Wireshark's expression language, and can be changed freely. Use it to find things.

### 3.1 BPF capture filter examples

```bash
# Purpose: capture only lab traffic to/from one host.
# Syntax: sudo tcpdump -i <iface> -w <file> '<bpf expression>'
# Privileges: root or CAP_NET_RAW.
sudo tcpdump -i enp0s8 -w /tmp/lab-host.pcap 'host 192.168.56.10'
# Expected output: "listening on enp0s8, link-type EN10MB (Ethernet)".

# Purpose: capture only TCP traffic on port 80 or 443 in the lab.
sudo tcpdump -i enp0s8 -w /tmp/lab-web.pcap 'net 192.168.56.0/24 and tcp port (80 or 443)'

# Purpose: exclude noisy ARP and broadcast traffic.
sudo tcpdump -i enp0s8 -w /tmp/lab-clean.pcap 'net 192.168.56.0/24 and not arp'
```

Common errors: BPF expressions with shell-special characters must be quoted; `port (80 or 443)` needs parentheses or it parses incorrectly. Verification: `tcpdump -r file -nn` should show only matching packets.

### 3.2 Wireshark display filter examples

The following filters are used constantly in investigation. They are written for Wireshark 4.x; syntax is stable across versions.

| Filter | What it shows |
|---|---|
| `ip.addr == 192.168.56.10` | Any packet where either IP address matches |
| `tcp.flags.syn == 1 && tcp.flags.ack == 0` | TCP SYN packets, useful for spotting scans |
| `tcp.flags.reset == 1` | TCP resets, useful for blocked or aborted connections |
| `tcp.analysis.retransmission` | Packets Wireshark marks as retransmissions |
| `dns` | All DNS packets |
| `dns.qry.name contains "example"` | DNS queries containing a string |
| `http.request` | HTTP requests only |
| `tls.handshake.type == 1` | TLS Client Hello messages |
| `frame.len > 1400` | Large frames, useful for exfiltration hints |
| `ip.ttl < 20` | Unusually low TTL, possible spoofing or long path |

Display filters support logical operators (`&&`, `||`, `!`), comparisons (`==`, `>`, `contains`, `matches`), and field existence checks. A powerful pattern is to right-click a field in Wireshark and choose "Prepare as Filter" rather than typing long expressions from memory.

## 4. `tshark`: Command-Line Capture and Analysis

`tshark` is the command-line version of Wireshark. It is essential for automation and for analysing captures on headless servers. Assume TShark 4.x in the examples.

```bash
# Purpose: read a capture and print a one-line summary per packet.
# Syntax: tshark -r <file> [options]
# Privileges: normal user (reading a readable file).
tshark -r /tmp/lab.pcap -nn
# Example output (illustrative):
#   1   0.000000 192.168.56.10 -> 192.168.56.1  TCP 74 50000 > 443 [SYN]

# Purpose: extract selected fields as CSV for further analysis.
tshark -r /tmp/lab.pcap -Y 'dns' -T fields \
  -e frame.time_relative -e ip.src -e dns.qry.name -E separator=,
# -Y is the display filter, -T fields selects field output,
# -e names each field, -E sets the separator.

# Purpose: list the busiest TCP conversations.
tshark -r /tmp/lab.pcap -q -z conv,tcp
# -q suppresses per-packet output, -z requests a statistics tree.
# Example output (illustrative):
# 192.168.56.10:50000 <-> 192.168.56.20:443  frames: 42  bytes: 8192

# Purpose: capture live for 30 seconds, with a 2 GB file size cap.
# Privileges: root or CAP_NET_RAW for live capture.
sudo tshark -i enp0s8 -a duration:30 -b filesize:2000000 -w /tmp/ring.pcap
# -a duration stops after 30 seconds, -b enables ring buffers.
```

Common errors: "tshark: The file ... doesn't exist" indicates a bad path; an empty `-T fields` output means the display filter matched nothing; "You don't have permission to capture" means elevated privileges are required for live capture. Verification: run `tshark -r file -T fields -e frame.number | tail` to confirm packets were parsed.

Security implications: `-T fields` can export payload-derived fields such as URLs or DNS names, which are data. Store outputs inside the lab and remove them during cleanup.

## 5. Investigating Suspicious Traffic Step by Step

A structured workflow prevents analysts from jumping to conclusions. The following procedure uses a prepared PCAP in the lab.

1. Scope the capture. Check time range, interfaces, and snaplen: `capinfos /tmp/lab.pcap`. Confirm the clock with the NTP status on the sensor.
2. Get the shape of traffic. Run `tshark -r lab.pcap -q -z io,phs` to see the protocol hierarchy. A sudden dominance of one protocol is a clue.
3. Rank talkers. Use `-z conv,ip` and `-z endpoints,ip` to find the loudest hosts. Note any host contacting many destinations.
4. Look for connection patterns. Filter `tcp.flags.syn==1 && tcp.flags.ack==0` and count per source with `-z endpoints,ip`. Many SYNs from one source suggests a scan.
5. Check for failures. Filter `tcp.flags.reset==1` or `dns.flags.rcode != 0` to see rejections and DNS errors.
6. Inspect payloads where allowed. Follow a TCP stream in Wireshark (`tcp.stream eq N`) or extract DNS names with `-e dns.qry.name`.
7. Correlate with other sources. Compare with Zeek `conn.log` (see [[Connection-Monitoring]]) and firewall logs ([[Network-Log-Analysis]]). A single source is rarely conclusive.
8. Document and verify. Record timestamps, field values, and the filter used. State clearly what is proven and what is suspected.

> [!tip]+ Zeek as a complement
>
> Full capture answers "what was in the packet"; Zeek answers "what connections and sessions existed" in compact tab-separated logs. In a real investigation you use both. For example, Zeek's `conn.log` field `history` shows the TCP flag sequence of a connection, which quickly distinguishes a completed handshake from a scan.

## 6. Performance, Scaling, and Failure Scenarios

At high rates, capture drops packets. Drops are recorded in Linux as `dropped` counters visible with `ip -s link` or in the PCAP record's dropped count. Causes include a slow disk, an undersized ring buffer, an overloaded CPU, or a SPAN port that is oversubscribed (two mirrored sources feeding one destination). Mitigations include hardware TAPs, packet Fanout with AF_PACKET, newer high-speed interfaces, and capturing only headers.

> [!important]+ Capture is not a silver bullet
>
> Encryption hides payloads. A TLS Client Hello still reveals the server name in most cases, and packet sizes and timing remain visible, but the content does not. Flow and log sources become relatively more valuable as encryption increases; see [[Network-Telemetry]] and [[DNS-Monitoring]].

## 7. Cleanup and Safety

Stop live capture with Ctrl+C. Delete lab captures when finished, especially any that contain test credentials from `labuser` / `Lab-Only-Password-123`. Keep disk permissions restrictive. Never redistribute captures that include personal data. Rollback is simple: capture changes nothing on the network, so removing the files returns the system to its prior state.

## 8. Capture Architectures and High-Speed Considerations

The simple model of one NIC writing one PCAP file works at lab speeds. Production links at 10 Gbps and above require deliberate architecture.

A SPAN port (also called port mirroring) is the cheapest option, but it has limits. A switch may drop mirrored frames under load, may not mirror some control-plane traffic, and typically allows only a limited number of destination ports. Two busy source ports mirrored to one destination oversubscribe the destination and cause drops that look like missing packets. Always measure drops on the capture interface and treat a SPAN-based observation point as best effort.

A network TAP is a hardware device that copies the signal optically or electrically. It does not drop frames due to switch load and sees errors and physical-layer problems that a SPAN hides. Passive TAPs need no power; active TAPs can regenerate the signal to multiple destinations. The trade-off is cost and the need to insert a device into the link, which requires a maintenance window.

On Linux, high-rate capture uses AF_PACKET with fanout, where multiple processes read different hash-based subsets of traffic from one interface. Tools such as `dumpcap` can spread work across cores, and modern drivers support zero-copy paths. The practical lesson for the learner is that capture is a system-wide engineering problem: CPU, disk throughput, filesystem choice, and bus speed all matter. A fast disk on a slow USB controller still drops packets.

| Option | Sees errors | Drops under load | Cost | Best use |
|---|---|---|---|---|
| SPAN port | No | Possible | Low | Lab and troubleshooting |
| Passive TAP | Yes | No | Medium | Links needing fidelity |
| Active TAP | Yes | No | High | Multiple consumers |
| AF_PACKET fanout | Depends on sensor | Reduced | Low | High-rate software capture |

## 9. Common Mistakes and Misconceptions

- Confusing capture and display filters. A mistyped capture filter permanently removes packets from the file; a mistyped display filter can simply be corrected. When in doubt, capture broadly and filter narrowly at analysis time, as long as storage and privacy allow.
- Believing promiscuous mode sees everything. It only disables address filtering on the NIC; the switch still decides which frames reach the port.
- Ignoring snaplen. A capture with snaplen 96 cannot show application payloads, yet analysts sometimes draw conclusions about content from it.
- Trusting Wireshark's expert info blindly. "Retransmission" and "duplicate ACK" are heuristics based on sequence numbers and timing; they can be wrong on asymmetric paths or after packet reordering.
- Assuming encryption makes capture useless. TLS still exposes the Client Hello, certificate details in many cases, and all packet sizes and timing. Encrypted traffic analysis is a real discipline.

> [!tip]+ Label every PCAP
>
> Keep a small text file beside each capture recording the interface, snaplen, filter, start time, sensor clock source, and who generated the traffic. Six months later, that metadata is the difference between evidence and an unexplained file.

## 10. Worked Example: Verifying a Detection Rule

Suppose you have written a Suricata rule to detect SYN scanning and want to prove it works. Packet capture is the validation instrument.

1. Start a capture on the lab interface: `sudo dumpcap -i enp0s8 -w /tmp/detection-test.pcap`.
2. Generate one controlled probe from a lab VM against a lab host, using the techniques in [[Scapy-Fundamentals]]. Do not aim at anything outside the lab.
3. Stop the capture and confirm the packets are present: `tshark -r /tmp/detection-test.pcap -Y 'tcp.flags.syn==1 && tcp.flags.ack==0'`.
4. Replay the capture through the IDS in offline mode if available, or repeat the probe with the IDS running, and check the alert log.
5. Confirm the fields in the alert match the packet: source, destination, port, and flags.
6. Document the rule, the capture, and the result together.

If the rule does not fire, inspect whether the sensor saw both directions, whether the rule's protocol and port match, and whether the traffic was encrypted or fragmented. This loop of generate, capture, detect, and document is the core of detection engineering and is expanded in [[Detection-Rules]] and [[Network-Signature-Based-Detection]].

## References

- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark, current. Accessed 2026-11-23.
- [tshark Manual Page](https://www.wireshark.org/docs/man-pages/tshark.html) — Wireshark, current. Accessed 2026-11-23.
- [Wireshark Display Filter Reference](https://www.wireshark.org/docs/dfref/) — Wireshark, current. Accessed 2026-11-23.
- [tcpdump Manual Page](https://www.tcpdump.org/manpages/tcpdump.1.html) — tcpdump project, current. Accessed 2026-11-23.
- [Zeek Logs: conn.log](https://docs.zeek.org/en/master/logs/conn.html) — Zeek, current. Accessed 2026-11-23.
- [RFC 7600: IP Flow Information Export (IPFIX) Mediation](https://www.rfc-editor.org/rfc/rfc7600) — IETF, 2015. Accessed 2026-11-23.
