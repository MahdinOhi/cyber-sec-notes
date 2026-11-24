---
title: Wireshark Architecture
aliases:
  - Wireshark Internals
  - Wireshark Component Architecture
tags:
  - wireshark
  - tools
  - architecture
  - packet-analysis
type: tool
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Wireshark Architecture

> [!info]+ Key idea
>
> Wireshark is not a single program but a layered system: a privileged capture engine called dumpcap writes packets to a file, a shared analysis library called libwireshark dissects those packets into a protocol tree, and one or more front ends (the graphical `wireshark` application or the `tshark` command) present that tree. Knowing the layers explains why capture filters, display filters, profiles, and file formats behave the way they do.

## Introduction and Purpose

Wireshark is a network protocol analyser (a tool that records network traffic and decodes it field by field). It is used to troubleshoot networks, to learn how protocols behave, to verify that an application sends what it claims to send, and to investigate security incidents. The project began in 1998 when Gerald Combs released a tool called Ethereal. In 2006 the project was renamed Wireshark after a trademark dispute, and it is now maintained by the Wireshark Foundation with contributions from a large international community. The software is free and released under the GNU General Public License version 2 or later.

This note assumes Wireshark 4.x on Ubuntu 24.04 or Kali Linux 2025.x. The online User's Guide currently displays a newer major version, so a few menu labels and option names differ; where a difference matters it is called out explicitly. The underlying architecture described here has been stable across the 3.x and 4.x series.

> [!warning]+ Authorized use only
>
> All examples in this note use prepared capture files or traffic generated inside an isolated lab on `127.0.0.1` or the private range `192.168.56.0/24`. Capturing on a network you do not own or are not authorized to monitor can expose other people's data and may be illegal. Never capture third-party traffic to practise.

## The High-Level Picture

It helps to separate three jobs that a protocol analyser must do. First, it must obtain raw bytes from a network interface or a file. Second, it must interpret those bytes by applying protocol rules, a process called dissection. Third, it must show the result to a human or pass it to another program. Wireshark assigns each job to a different component, and those components communicate through well-defined boundaries.

```mermaid
flowchart TD
    NIC["Network interface or prepared PCAP file"] --> CAP["dumpcap with libpcap or Npcap"]
    CAP --> FILE["Capture file in pcap or pcapng format"]
    FILE --> WIRE["libwireshark dissectors and epan"]
    WIRE --> TREE["Protocol tree with typed fields"]
    TREE --> GUI["wireshark graphical front end"]
    TREE --> CLI["tshark command line front end"]
    TREE --> TAPS["Statistics taps and export functions"]
```

The diagram shows the central design decision: the capture engine writes to disk, and the analysis engine reads from disk. Even during a live capture, data normally passes through a file or an in-memory buffer in the same format. This is why a display filter cannot change what was recorded, and why you can open a saved capture later and apply completely different filters to it.

## Component 1: The Capture Engine

Capturing means copying packets from the operating system's network stack into a file. On Linux this work is done by `dumpcap`, a small program whose only job is capture. `dumpcap` uses libpcap, the standard packet-capture library, which in turn relies on kernel mechanisms. On Linux, modern kernels expose packet sockets (`AF_PACKET`) and optional memory-mapped ring buffers (`PACKET_MMAP`) that let the library copy or map packets efficiently. On Windows, Wireshark uses Npcap, the current successor to the older WinPcap driver, which provides a similar kernel-level hook.

The capture engine runs with elevated privileges because reading raw packets from an interface requires them. There are two common arrangements. On many Linux distributions the installer gives the `dumpcap` binary the `CAP_NET_RAW` and `CAP_NET_ADMIN` capabilities with `setcap`, so the binary can capture without the whole application running as root. On other systems the capture is delegated to a small privileged helper. The graphical front end and TShark itself should not be run as root; doing so is unnecessary and increases risk.

```bash
# Inspect the capabilities granted to dumpcap on a typical Ubuntu 24.04 install
getcap /usr/bin/dumpcap

# List the interfaces that the capture engine can see
dumpcap -D

# Capture ten packets from the loopback interface into a prepared lab file
dumpcap -i lo -c 10 -w lab-loopback.pcapng
```

The first command prints capability information such as `cap_net_raw,cap_net_admin=eip` when the capability method is used. The second lists interfaces with numeric indices. The third writes at most ten packets to a new file; it needs permission to capture on `lo`, which in a lab is harmless. The `-c` option limits the count and `-w` chooses the output file.

Capture filters belong to this layer. They are compiled by libpcap into a Berkeley Packet Filter (BPF) program (a small bytecode filter evaluated in the kernel). Because the kernel discards non-matching packets before they are copied to user space, capture filters are fast and reduce the size of the file. They also permanently decide what is stored. See [[Capture-Filters]] for the full syntax and [[Capture-Interfaces]] for interface details.

## Component 2: The Analysis Engine

The analysis engine is the library `libwireshark`, and the collection of code that performs protocol analysis is often called `epan` (short for "ethereal packet analyser", a historical name retained from the old project name). This library is shared by every front end, which is why a display filter works identically in the GUI and in TShark.

The engine contains several cooperating parts:

- A registry of dissectors. A dissector is a parser for one protocol, for example one for Ethernet, one for IPv4, one for TCP, and thousands more. Each dissector registers itself so that the engine can find it.
- Dissector tables and heuristics. These map values such as an EtherType or a TCP port number to a dissector. A heuristic dissector tries to recognise a protocol by inspecting bytes when no fixed mapping exists.
- A typed field database. Every field Wireshark understands, such as `ip.src`, `tcp.flags.syn`, or `dns.qry.name`, has a name, a data type, and a description. The command `tshark -G fields` dumps this database, and the online Display Filter Reference is generated from it.
- The protocol tree. For each packet the engine builds a nested tree whose nodes are protocols and fields. The graphical Packet Details pane is a rendering of this tree.
- Taps. A tap is a callback mechanism that lets statistics and export functions see every packet as it is dissected, without changing the dissection itself.

The raw bytes of a packet are held in a structure called a `tvbuff` (a testy buffer, historically named for the way it checks bounds). Dissectors never read memory outside the tvbuff; they ask it for bytes and it raises an exception if a field is truncated. This is why malformed packets produce an expert warning such as "Malformed Packet" rather than crashing the application.

```bash
# Show the registered protocols and their abbreviations
tshark -G protocols | head -n 20

# Show the field database entries beginning with dns
tshark -G fields,dns | head -n 20

# Confirm the version, which determines which options are available
tshark --version
```

These commands are read-only and safe. The first two produce tab-separated glossary output; piping to `head` keeps the result readable. The third prints version and library information, which you should record when reporting a problem.

## Component 3: The Front Ends

The graphical front end is the `wireshark` application, built with the Qt toolkit. It provides the packet list, the protocol tree, the byte view, the display filter bar, menus for statistics, and dialogs for capture and export. The command-line front end is `tshark`, which reads or captures packets and prints summaries, full details, selected fields, or statistics. A third small tool, `rawshark`, reads raw packet data from a pipe without a capture file wrapper, which is useful in specialised pipelines.

All three front ends call the same analysis library. That is why the field names you see by right-clicking a field in the GUI are the same names you pass to `tshark -e` or `-Y`. It also means TShark can be used to verify what the GUI is showing, a technique used throughout this directory.

## Component 4: The File Subsystem

Capture files are handled by a library historically called Wiretap. It reads and writes many formats, but the native format of Wireshark 4.x is pcapng (PCAP Next Generation). The older pcap format is still supported for compatibility. `dumpcap` and TShark write pcapng by default.

A pcapng file is made of blocks, including a Section Header Block, Interface Description Blocks that record link-layer type and snapshot length, Enhanced Packet Blocks that hold each packet with a timestamp, and Optional Comment blocks. This structure allows multiple interfaces, interface statistics, and name-resolution records in one file. The classic pcap format is simpler: a single global header followed by per-packet records. Both are described in [[PCAP-File-Formats]].

Related utilities ship with Wireshark and operate on capture files without the GUI:

- `capinfos` prints file metadata such as packet count, duration, and link type.
- `editcap` selects, splits, or adjusts packets and timestamps.
- `mergecap` combines files.
- `text2pcap` converts a text hex dump into a capture file.
- `reordercap` reorders packets by timestamp.

## Putting It Together: The Life of One Packet

Understanding the path of a single packet ties the components together. Suppose you generate a DNS query in the lab while a capture runs.

1. The application creates a DNS query and the kernel sends it out through the interface.
2. The kernel copies the frame to the capture engine through libpcap or Npcap. If a capture filter is set, the kernel BPF program decides at this point whether the copy happens.
3. `dumpcap` adds a timestamp, writes an Enhanced Packet Block, and stores it in the pcapng file.
4. Later you open the file. The front end asks libwireshark to dissect each packet.
5. The Ethernet dissector reads the EtherType, finds the IPv4 dissector, which reads the protocol field and finds the UDP dissector, which reads the port and finds the DNS dissector.
6. Each dissector adds nodes and typed fields to the protocol tree. The DNS dissector adds `dns.qry.name` with the queried name.
7. The front end renders the tree. A display filter such as `dns.qry.name contains "lab"` is evaluated against the typed fields, not against a text dump.
8. Taps optionally feed statistics windows or an export process.

```mermaid
flowchart TD
    A["Application creates DNS query"] --> B["Kernel sends frame"]
    B --> C{"Capture filter allows it?"}
    C -->|No| Z["Packet never reaches the file"]
    C -->|Yes| D["dumpcap writes packet block"]
    D --> E["Dissector chain builds protocol tree"]
    E --> F["Display filter evaluates typed fields"]
    F --> G["GUI, TShark output, or statistics"]
```

The important consequence is that step 2 and step 6 use different filter languages at different times. Confusing them is the single most common beginner error.

## Security Model and Least Privilege

Because capture requires access to raw packets, the security boundary sits between the privileged capture engine and the unprivileged analysis front end. Keep the following practices:

- Do not run the whole Wireshark GUI as root. Grant capabilities to `dumpcap` instead.
- Store captures containing credentials or personal data in a protected directory, and delete them when the lab is finished.
- Be aware that reassembled streams can contain passwords sent in clear text by misconfigured lab services. Treat capture files as sensitive data.
- Disable name resolution when analysing untrusted captures, because it can cause DNS lookups to third-party servers. This is covered in [[Name-Resolution]].

> [!note]+ Attack surface
>
> Dissectors parse untrusted input, so bugs in a dissector can be triggered by a crafted packet. Wireshark has historically fixed many such vulnerabilities. Keep the installation updated, open untrusted captures with a current version, and consider the `tshark` option `-o` to adjust preferences only when you understand the effect. In a security lab, a malformed-packet capture is a useful test of whether your version handles errors gracefully.

## Practical Verification in the Lab

A short verification workflow confirms that the components are installed and cooperating.

```bash
# 1. Confirm the tools and versions
wireshark --version
tshark --version
dumpcap --version

# 2. Confirm the capture engine can see an interface
tshark -D

# 3. Read a prepared capture and print one line per packet
tshark -r lab-dns.pcapng

# 4. Print full dissection of the first packet only
tshark -r lab-dns.pcapng -c 1 -V

# 5. Show only selected fields as CSV
tshark -r lab-dns.pcapng -T fields -E header=y -E separator=, \
  -e frame.number -e ip.src -e ip.dst -e dns.qry.name
```

Step 3 produces a one-line summary per packet, similar in style to `tcpdump`. Step 4 prints the entire protocol tree for one packet and is the command-line equivalent of expanding every node in the GUI. Step 5 emits comma-separated values with a header row; the `-e` options name the fields and `-E separator=,` sets the delimiter. The exact rows depend on your prepared capture, so treat any example output as illustrative rather than as a fixed result.

Common errors at this stage include a missing capability on `dumpcap` (captures fail with a permission message), an interface name that does not exist (TShark lists valid names with `-D`), and a field abbreviation that has changed between versions (check `tshark -G fields`).

## Performance and Optimization

High-rate links can overwhelm a capture host. The architecture gives you several levers:

- Use a capture filter to discard unwanted packets in the kernel before they reach the file.
- Increase the capture buffer with `dumpcap -B` or `tshark -B` when you see dropped packets.
- Write to a fast local disk, and avoid network filesystems for capture storage.
- Disable name resolution during capture; reverse DNS lookups add load and can leak information.
- Use `tshark` rather than the GUI for automated or headless analysis, because it avoids rendering costs.
- For very large files, filter with `-Y` while reading, or slice the file with `editcap` first.

Dropped packets are reported by Wireshark and are also visible in the Expert Information window, described in [[Expert-Information]]. A capture with drops is not a reliable basis for conclusions about rates or losses.

## Automation and Integration

Because all front ends share the dissectors, automation is straightforward. A typical pipeline captures with `dumpcap`, processes with `tshark -T fields` or `tshark -T json`, and parses the result with Python. The dedicated [[TShark]] and [[Wireshark-Automation]] notes cover this in detail. A simple JSON example is shown here to make the architecture concrete.

```python
"""Read a prepared lab capture through TShark and print DNS query names."""
import json
import subprocess

CAPTURE = "lab-dns.pcapng"
command = [
    "tshark", "-r", CAPTURE,
    "-Y", "dns.flags.response == 0",
    "-T", "json",
]
result = subprocess.run(command, capture_output=True, text=True, check=True)
packets = json.loads(result.stdout)

for packet in packets:
    layers = packet["_source"]["layers"]
    dns = layers.get("dns", {})
    name = dns.get("dns.qry.name")
    if name:
        print(name)
```

The script relies on the stable part of TShark's JSON structure: a list of packet objects, each with a `_source` object containing `layers`, where protocol names are keys and field abbreviations are nested keys. If a field is absent, `get` returns `None`, so the check avoids a crash. This is the same field database that the GUI uses, which is the practical benefit of the shared architecture.

## Limitations and Alternatives

Wireshark is an analyser, not a full intrusion detection system. It has no stateful alerting engine, and its display filters are not designed for continuous high-speed detection. For long-term monitoring, teams typically use dedicated sensors such as Suricata or Zeek and use Wireshark for deep inspection of selected packets. TShark can be scripted for small-scale automation, but for very large captures a purpose-built parser may be faster.

Another limitation is that Wireshark can only decode what a dissector understands. Encrypted payloads remain opaque unless keys are supplied, as discussed in [[TLS-Analysis-Wireshark]]. Protocol dissection depends on correct port mappings or heuristics, so unusual ports may need a Decode As setting, covered in [[Protocol-Dissection]].

## Troubleshooting Overview

- If no interfaces appear, check that the capture driver is installed and that the user has permission.
- If a live capture shows only outgoing traffic, the interface may be in non-promiscuous mode; check the capture options.
- If a field is missing from the tree, confirm that the dissector is enabled in the Enabled Protocols dialog.
- If output looks different from a tutorial, compare `tshark --version` with the version the tutorial assumed.
- If packets are reported as malformed, inspect the Packet Bytes pane described in [[Packet-Bytes]] before concluding that the capture is corrupt.

## Summary

Wireshark's architecture explains its behaviour: a privileged capture engine writes packets, a shared dissection library builds a typed protocol tree, front ends render that tree, and taps feed statistics. Capture filters act in the kernel at capture time; display filters act on typed fields at analysis time. Once this model is clear, the remaining notes in this directory become applications of the same few ideas.

## References

- [Wireshark User's Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark Foundation, online edition 5.1.0, Wireshark 4.x assumed. Accessed 2026-11-25.
- [Wireshark Developer's Guide](https://www.wireshark.org/docs/wsdg_html_chunked/) — Wireshark Foundation, current. Accessed 2026-11-25.
- [tshark(1) manual page](https://www.wireshark.org/docs/man-pages/tshark.html) — Wireshark Foundation, current. Accessed 2026-11-25.
- [wireshark-filter(4) manual page](https://www.wireshark.org/docs/man-pages/wireshark-filter.html) — Wireshark Foundation, current. Accessed 2026-11-25.
- [Display Filter Reference](https://www.wireshark.org/docs/dfref/) — Wireshark Foundation, current. Accessed 2026-11-25.
- [Wireshark source repository](https://gitlab.com/wireshark/wireshark) — Wireshark Foundation, current. Accessed 2026-11-25.
- [Wireshark wiki home](https://gitlab.com/wireshark/wireshark/-/wikis/home) — Wireshark Foundation, current. Accessed 2026-11-25.
- [Wireshark official website](https://www.wireshark.org/) — Wireshark Foundation, current. Accessed 2026-11-25.
