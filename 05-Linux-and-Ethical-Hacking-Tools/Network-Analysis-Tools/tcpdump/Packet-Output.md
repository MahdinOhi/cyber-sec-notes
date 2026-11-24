---
title: Packet Output in tcpdump
aliases:
  - tcpdump Output Formats
  - Reading tcpdump Lines
  - tcpdump Payload Display
tags:
  - linux
  - tcpdump
  - packet-capture
  - output
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Packet Output in tcpdump

> [!info]+ Key idea
>
> tcpdump prints one description per packet, and a family of output options controls how much detail appears. `-n` and `-nn` stop name lookups, `-q` shortens lines, `-e` adds link-layer headers, `-A` and `-X` reveal payloads, and `-S`, `--lengths`, and `-T` adjust specific fields. Reading these lines fluently is the core skill of packet analysis.

## The default output line

By default each line begins with a timestamp, followed by the protocol and a compact description of the packet. For TCP, the description includes source and destination with ports, the TCP flags, sequence and acknowledgement numbers, the window, options, and payload length. For UDP it shows addresses, ports, and length. For ARP it describes the request or reply.

The manual provides canonical examples from an rlogin session. A TCP line looks like this, reproduced from the documented format and labelled as illustrative rather than captured from your system.

```text
Illustrative format from the tcpdump manual, not a live capture:

IP rtsg.1023 > csam.login: Flags [S], seq 768512, win 4096, opts [mss 1024]
IP csam.login > rtsg.1023: Flags [S.], seq 947648, ack 768513, win 4096, opts [mss 1024]
IP rtsg.1023 > csam.login: Flags [.], ack 1, win 4096
IP rtsg.1023 > csam.login: Flags [P.], seq 1:2, ack 1, win 4096, length 1
```

The flags use single letters: S for SYN, F for FIN, P for PSH, R for RST, U for URG, W for CWR, E for ECE, e for AE, and a dot for ACK. The notation `1:2` means sequence numbers from 1 up to but not including 2. After the first packet of a conversation, tcpdump prints sequence numbers relative to the initial sequence number, which makes them readable as byte positions.

No privilege is needed to interpret output; privileges affect only whether a live capture can be opened. Verification of output meaning is done by generating controlled traffic and comparing the printed fields with what you expect from the protocol.

## Address and port names: -n and -nn

The `-n` option stops tcpdump from converting addresses and ports into names. Its syntax is just `-n`, with no argument. The documented effect is that host addresses, port numbers, and similar values print numerically instead of being resolved through DNS and the services database.

```bash
# Numeric output, strongly recommended
sudo tcpdump -i eth1 -n

# Without -n, names may appear and resolution can stall
sudo tcpdump -i eth1
```

The `-nn` form is widely used and is simply `-n` written twice. In current tcpdump, `-n` already covers both addresses and ports, so the second `-n` is redundant but harmless. Historically, a single `-n` suppressed address resolution while a second `-n` was used to suppress port-name resolution; you will see this explanation in older tutorials. The safe modern statement is that `-n` gives numeric output for addresses and ports, and `-nn` is a common idiom that behaves the same way. Verify on your installed version by comparing output with known services.

> [!tip]+ Always use -n in labs and scripts
>
> Name resolution slows output, can hang when DNS is unavailable, and makes output dependent on external databases. Numeric output is deterministic and easier to parse. The only reason to omit `-n` is when you specifically want to see the names a host resolves.

Related flags include `-N`, which suppresses domain qualification so that a host prints as `nic` rather than `nic.ddn.mil`, and `-f`, which forces foreign IPv4 addresses to print numerically as a workaround for an old Sun NIS problem. Both are rarely needed. The distinction between `-n` and `-f` is that `-n` controls all name conversion in output, while `-f` is a narrow historical workaround tied to the interface netmask.

## Quick output with -q

The `-q` option, described as quick output, prints less protocol information so that lines are shorter. Its syntax is just `-q`.

```bash
# Short lines, useful when you only need addresses and ports
sudo tcpdump -i eth1 -n -q
```

The effect is that fields such as sequence numbers, acknowledgement numbers, and window sizes are omitted or reduced. This makes output easier to scan on a busy link and cheaper to produce, which can reduce packet loss when printing to a slow terminal. No special privilege is required beyond that needed for the capture itself.

A common mistake is using `-q` and then wondering why sequence numbers are missing. If you need them, remove `-q`. Verification is a short capture with and without the flag on the same traffic, comparing the lines.

## Link-layer detail with -e

The `-e` option prints the link-layer header on each dump line. Its syntax is just `-e`. On Ethernet it shows the source and destination MAC addresses, the EtherType, and the packet length. On 802.11 it shows frame control fields and all address fields.

```bash
# See MAC addresses alongside IP addresses
sudo tcpdump -i eth1 -n -e -c 5
```

An illustrative line shape from the manual looks like this.

```text
Illustrative format from the tcpdump manual, not a live capture:

RTSG Broadcast 0806 64: arp who-has csam tell rtsg
```

This says the Ethernet source is RTSG, the destination is the broadcast address, the EtherType is 0806 for ARP, and the frame length is 64 bytes. Combined with `-n`, the ARP addresses print numerically.

The `-e` option is essential when studying ARP, VLAN tagging, or any link-layer phenomenon. It is not meaningful on the cooked `any` pseudo-interface, which lacks the real link-layer header. Common errors include expecting MAC addresses on `any` or on a saved file created with a cooked link type.

## Payload display with -A, -X, -xx, and -x

Several options reveal packet data. They are mutually influential: the manual says `-A` has no effect when `-X` or `-XX` is used, and `-x` has no effect when `-X` or `-XX` is used.

The `-A` option prints each packet, minus its link-layer header, in ASCII. It is handy for reading web pages or other text protocols directly.

The `-X` option prints each packet, minus its link-layer header, in both hexadecimal and ASCII. It is very useful for analysing new protocols or inspecting binary payloads.

The `-x` option prints the packet data in hexadecimal only, again minus the link-layer header.

The `-XX` and `-xx` variants include the link-layer header as well.

```bash
# ASCII payload, good for text protocols
sudo tcpdump -i eth1 -n -A 'tcp port 80'

# Hex and ASCII payload, good for binary protocols
sudo tcpdump -i eth1 -n -X 'udp port 53'

# Hex only
sudo tcpdump -i eth1 -n -x 'icmp'

# Include the link-layer header in the hex dump
sudo tcpdump -i eth1 -n -XX -c 1
```

The amount of data printed is limited by the snap length, set with `-s`. If the packet is truncated, tcpdump indicates this with a marker such as `[|proto]`, where proto is the protocol level at which truncation occurred. Ethernet padding bytes may also appear when a higher-layer packet is shorter than the minimum frame size.

Output size grows dramatically with these options. A single packet can occupy many terminal lines, which is why combining payload display with `-c` is wise. Verification is to capture a known text payload, such as an HTTP request generated by `curl` against a local lab server, and confirm the readable text appears with `-A`.

> [!warning]+ Payloads may contain secrets
>
> Showing payloads can reveal passwords, session cookies, and personal data. Use dummy credentials in every lab, and store or delete capture files carefully. Displaying payloads from a network you do not own may expose data you are not authorized to see.

## Relative and absolute sequence numbers: -S

By default tcpdump prints TCP sequence numbers relative to the first sequence number seen in a conversation, so the first data byte is 1. The `-S` option, long form `--absolute-tcp-sequence-numbers`, prints the original absolute values instead.

```bash
# Absolute sequence numbers for detailed TCP analysis
sudo tcpdump -i eth1 -n -S 'tcp port 80'
```

This matters when correlating a capture with a tool that reports absolute sequence numbers, or when studying sequence number behaviour across a long-lived connection. No special privilege is needed. Verification is to capture the same traffic with and without `-S` and confirm that the numbers differ by a constant offset equal to the initial sequence number.

## Forcing protocol interpretation with -T

The `-T` option forces packets selected by the expression to be interpreted as a specified type. Its syntax is `-T type`. Supported types include `domain` for DNS, `rpc`, `snmp`, `tftp`, `rtp`, `rtcp`, `ptp`, `vxlan`, `geneve`, `quic`, and others listed in the manual.

```bash
# Force DNS interpretation on a non-standard port
sudo tcpdump -i eth1 -n -T domain 'udp port 5353'

# Force VXLAN decoding
sudo tcpdump -i eth1 -n -T vxlan 'udp port 4789'
```

The effect is that tcpdump decodes the payload according to the chosen type even though the port is non-standard. This is useful when an application uses a well-known protocol on an unusual port. A common error is choosing the wrong type, which produces misleading or garbled output; verify by comparing with a correctly decoded capture on the standard port.

## Showing captured and original lengths: --lengths

The `--lengths` option prints the captured length and the original on-wire length at the start of each line. These are often called caplen and len.

```bash
# See truncation at a glance
sudo tcpdump -i eth1 -n --lengths -s 96 -c 5
```

When caplen is smaller than len, the packet was truncated by the snap length. This is a direct way to see the effect of `-s` without guessing from `[|proto]` markers. Related to this is the `-s` option itself, explained fully in Snap-Length.

## Packet numbering with -# and the any interface view

The `-#` option, long form `--number`, prints a packet number at the beginning of each line. It is useful when discussing a specific packet with a colleague or when correlating output with a script.

```bash
# Numbered output
sudo tcpdump -i eth1 -n -# -c 10
```

When capturing on `any`, tcpdump also prints the interface name and a packet direction marker after the timestamp. In denotes a packet destined for the host, Out a packet originating from it, B broadcast, M multicast, and P a packet destined for another host. This extra text explains why lines from `any` look different from lines on a real interface.

## Reading output methodically

A productive reading order is to look first at the timestamp, then the protocol, then the addresses and ports, then the flags or message type, then the sequence and acknowledgement values, and finally the payload length or options. For TCP, flag combinations tell a story. A plain S is the start of a connection, S. is a SYN-ACK, a dot is an ACK, P. carries data, F is a FIN, and R is a reset. Seeing repeated S with no response suggests a filtered or unreachable service; seeing R suggests a service that actively refused the connection.

```mermaid
flowchart TD
    A["Read timestamp"] --> B["Read protocol"]
    B --> C["Read source and destination"]
    C --> D["Read flags or message type"]
    D --> E["Read sequence and ack"]
    E --> F["Read options and length"]
    F --> G["Inspect payload if needed"]
```

This sequence turns a wall of text into a structured investigation. It also helps you decide which output option to add: use `-e` if the question is about MAC addresses, `-A` if it is about text payload, `-S` if it is about sequence numbers.

## Troubleshooting output issues

If output is unreadable because of name lookups, add `-n`. If lines are too long, add `-q`. If you cannot see MAC addresses, add `-e` and check that you are not using `any`. If payloads appear truncated, increase `-s`. If output is buffered and arriving late, use `-l` for line buffering or `-U` for packet buffering; these are explained in PCAP-Saving. If the terminal is flooded, add `-c` or a tighter filter.

## Security and automation notes

Output options that reveal payloads increase the sensitivity of any log you create. If you redirect tcpdump output to a file, protect that file and delete it after analysis. `-l` is useful for piping output into another program because it makes stdout line buffered.

A Python example can run tcpdump with `-n`, `-q`, and `-#`, then parse the first fields of each line for a simple inventory of source addresses.

```python
import subprocess

cmd = ["sudo", "tcpdump", "-i", "eth1", "-n", "-q", "-#", "-c", "50"]
proc = subprocess.run(cmd, capture_output=True, text=True, check=True)
sources = set()
for line in proc.stderr.splitlines():
    parts = line.split()
    if len(parts) > 3 and "." in parts[3]:
        sources.add(parts[3].split(".")[0])
print("source tokens seen:", sorted(sources))
```

This is intentionally simple and depends on the exact output shape, so verify it against your version before relying on it. A more robust approach parses a saved pcap file with Scapy or dpkt, as shown in tcpdump-Automation.

## Summary

The default line gives timestamp, protocol, addresses, flags, and lengths. `-n` and `-nn` produce numeric output, `-q` shortens lines, `-e` adds link-layer detail, `-A` and `-X` reveal payloads, `-S` shows absolute sequence numbers, `-T` forces a protocol interpretation, and `--lengths` exposes truncation. Choose the option that answers your question and verify with controlled traffic.

## Output option reference

The table below collects the output options in one place so you can choose quickly.

| Option | Effect | When to use |
|---|---|---|
| `-n` | Numeric addresses and ports | Almost always |
| `-nn` | Same as `-n` in current builds, common idiom | Scripts and notes |
| `-q` | Shorter lines, fewer fields | Busy links, terse views |
| `-e` | Add link-layer header | ARP, VLAN, MAC questions |
| `-A` | Payload as ASCII | Text protocols |
| `-X` | Payload as hex and ASCII | Binary protocols |
| `-xx` | Hex including link-layer header | Link-layer byte work |
| `-S` | Absolute TCP sequence numbers | Correlating with other tools |
| `-T` | Force a protocol interpretation | Non-standard ports |
| `--lengths` | Show captured and original lengths | Checking truncation |
| `-#` | Number each packet | Discussing specific packets |

Remember that payload options are mutually influential. The manual states that `-A` has no effect when any `-x` or `-X` variant is used, and that `-x` has no effect when `-X` or `-XX` is used. Choosing one at a time avoids confusing output.

## References

- [tcpdump(1) manual page](https://www.tcpdump.org/manpages/tcpdump.1.html) — tcpdump and libpcap developers, version 5.0.0-PRE-GIT manual page, updated 20 November 2026. Accessed 2026-11-25.
- [pcap-filter(7) manual page](https://www.tcpdump.org/manpages/pcap-filter.7.html) — tcpdump and libpcap developers, version 1.11.1-PRE-GIT manual page, updated 16 September 2026. Accessed 2026-11-25.
- [RFC 793 Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793) — IETF, September 1981. Accessed 2026-11-25.
- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark developers, version 4.x. Accessed 2026-11-25.
- [Linux services(5) manual page](https://man7.org/linux/man-pages/man5/services.5.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Ubuntu tcpdump package documentation](https://packages.ubuntu.com/noble/tcpdump) — Ubuntu, 24.04 LTS. Accessed 2026-11-25.
