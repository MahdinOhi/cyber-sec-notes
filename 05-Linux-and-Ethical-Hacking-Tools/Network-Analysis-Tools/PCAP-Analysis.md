---
title: PCAP Analysis
aliases:
  - PCAP File Format
  - pcapng
  - Capture File Parsing
tags:
  - packet-analysis
  - pcap
  - pcapng
  - python
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# PCAP Analysis

> [!info]+ Key idea
>
> A capture file is a structured binary record of frames and timestamps. Understanding its headers, byte order, and link-layer type lets you parse it with confidence, choose the right tools, and avoid subtle errors such as misread timestamps or incorrect decoding. Scapy and dpkt provide two different ways to read the same bytes in Python.

## What a capture file contains

The classic pcap format was created for tcpdump and libpcap and is the most widely supported capture format. A pcap file begins with a global header describing the file, followed by a sequence of packet records. Each record has a small header with a timestamp and lengths, followed by the raw frame bytes exactly as captured.

A newer format called pcapng was designed to overcome pcap's limitations. It stores data in blocks, supports multiple interfaces in one file, allows richer metadata such as interface names and hardware descriptions, and can record resolved names. Wireshark writes pcapng by default, while tcpdump traditionally writes classic pcap. Most tools can read both.

> [!note]+ Why the format matters
>
> If you misread the magic number or byte order, every field in the file will be wrong. If you ignore the link-layer type, you will decode Ethernet bytes as if they were raw IP. These are common bugs when writing a parser, and they are the reason this note starts with the file structure.

## The classic pcap global header

The table below describes the 24-byte global header of a classic pcap file, based on the libpcap file format specification maintained by the tcpdump project.

| Field | Size in bytes | Purpose |
|---|---:|---|
| Magic number | 4 | Identifies the file and its byte order; common values are 0xa1b2c3d4 and 0xd4c3b2a1, with variants for nanosecond precision |
| Version major | 2 | Major version, usually 2 |
| Version minor | 2 | Minor version, usually 4 |
| Thiszone | 4 | Time zone correction in seconds, historically set to 0 |
| Sigfigs | 4 | Timestamp accuracy, historically set to 0 |
| Snaplen | 4 | Maximum number of bytes captured per frame, also called the snapshot length |
| Network | 4 | Link-layer type, for example 1 for Ethernet and 113 for Linux cooked capture |

The magic number is the key to correct parsing. The byte sequence a1 b2 c3 d4 indicates that the rest of the file uses big-endian byte order; d4 c3 b2 a1 indicates little-endian. The nanosecond variants use a different magic value and indicate that timestamps are in nanoseconds rather than microseconds. A parser must detect this before reading any other numeric field.

The snaplen records how much of each frame was captured. If a capture used a snaplen of 96 bytes, the file contains only the first 96 bytes of each frame, which may truncate application data. This is a critical limitation to check before drawing conclusions about payloads. See [[Packet-Capture-Linux]] for how snaplen is set with `tcpdump -s`.

The network field, also called the link-layer type or DLT, tells the decoder how to interpret the first bytes of each frame. Ethernet is 1, raw IP is 101, and Linux cooked capture is 113. Local area network shorthands such as 105 are also defined. A capture taken on a point-to-point link or a Linux cooked interface will not be Ethernet, and decoding it as Ethernet will produce nonsense.

## The packet record header

Each frame is preceded by a 16-byte record header.

| Field | Size in bytes | Purpose |
|---|---:|---|
| Timestamp seconds | 4 | Seconds since the Unix epoch, in the byte order of the file |
| Timestamp microseconds or nanoseconds | 4 | Fractional part of the timestamp, in units determined by the magic number |
| Included length | 4 | Number of bytes of frame data stored in this record |
| Original length | 4 | Length of the frame on the wire before any snaplen truncation |

The included length may be smaller than the original length when a snaplen was used. The difference tells you how much data is missing. If included equals original, the full frame was captured. A forensic analyst records both values because they reveal truncation, as discussed in [[Network-Forensics-Packets]].

```python
import struct
from collections import Counter

with open("lab.pcap", "rb") as fh:
    magic = fh.read(4)
    if magic == b"\xd4\xc3\xb2\xa1":
        endian = "<"
    elif magic == b"\xa1\xb2\xc3\xd4":
        endian = ">"
    else:
        raise ValueError("unsupported magic number")

    fh.read(20)
    counts = Counter()
    while True:
        header = fh.read(16)
        if len(header) < 16:
            break
        sec, frac, incl, orig = struct.unpack(endian + "IIII", header)
        data = fh.read(incl)
        counts[data[12:14].hex() if len(data) >= 14 else "short"] += 1

for ethertype, n in counts.most_common():
    print(f"EtherType {ethertype}: {n} frames")
```

This script parses a classic pcap file directly. It reads the magic number, chooses the byte order string for `struct.unpack`, skips the remaining 20 bytes of the global header, and then reads each 16-byte record header and its frame data. It counts EtherType values by reading bytes 12 and 13 of each Ethernet frame. The result shows the mix of IPv4, IPv6, ARP, and other protocols. This is an educational reimplementation intended to teach the format; for real work, use a maintained library.

> [!tip]+ Educational reimplementation
>
> The byte-level parser above is deliberately minimal and is labelled as educational. It does not handle pcapng, nanosecond variants correctly in all cases, or link-layer types other than Ethernet. Use libpcap-backed tools or maintained Python libraries for production analysis.

## pcapng in brief

pcapng stores information in blocks, each with a block type and length. The main block types are the section header block, which begins a new section and records byte order; the interface description block, which describes an interface including its link-layer type and timestamp resolution; the enhanced packet block, which holds a frame and its timestamp; and the simple packet block, a shorter alternative. There are also blocks for interface statistics, name resolution, and custom data.

The advantages are practical. A single pcapng file can hold traffic from several interfaces, each with its own link type and timestamp resolution. It can store the original interface name and operating system information, which helps later analysts understand the capture point. Timestamps can have higher precision. The trade-off is a more complex format, so older tools may not read all block types.

```bash
# Identify the file type and capabilities of a capture
capinfos lab.pcapng

# Convert pcapng to classic pcap for compatibility with older tools
editcap -F pcap lab.pcapng lab.pcap

# Read details of an enhanced packet block with tshark
tshark -r lab.pcapng -T fields -e frame.number -e frame.time_epoch -e frame.len | head -n 10
```

`capinfos` prints the encapsulation type, snaplen, duration, and other metadata. `editcap -F pcap` converts formats, which is useful when a tool cannot read pcapng; note that conversion may lose interface metadata. The tshark command prints frame numbers, epoch timestamps, and lengths. These commands assume Wireshark 4.x tools; verify options with `editcap -h` in your installation.

## The toolchain for capture files

A small set of command-line tools handles most file-level work.

| Tool | Purpose |
|---|---|
| tcpdump | Capture live traffic and read classic pcap files with filters |
| tshark | Command-line version of Wireshark, with rich dissectors and field output |
| capinfos | Print capture file metadata and statistics |
| editcap | Convert formats, split files, remove packets, and adjust timestamps |
| mergecap | Merge several capture files into one in timestamp order |
| text2pcap | Convert a hex dump into a capture file |

```bash
# Split a large capture into files of 100000 packets each
editcap -c 100000 big.pcap part.pcap

# Extract packets 1000 through 2000 into a new file
editcap -r big.pcap excerpt.pcap 1000-2000

# Merge two captures in timestamp order
mergecap -w merged.pcap a.pcap b.pcap

# Print a concise summary of a capture
capinfos -c -E big.pcap
```

`editcap -c` splits by packet count, which helps when a file is too large for an interactive tool. `editcap -r` with a range keeps selected packets; the numbering is one-based by default. `mergecap -w` writes a merged file and orders packets by timestamp. The `capinfos` flags request specific fields; check `capinfos -h` because available flags vary by version. After any transformation, hash the new file and record what was done, following the evidence handling in [[Network-Forensics-Packets]].

> [!warning]+ Do not modify evidentiary originals
>
> editcap and mergecap create new files, but a careless command can overwrite an original. Work on copies, use distinct output names, and verify hashes. Record every transformation in the investigation log so another analyst can reproduce the working file.

## Reading captures with Scapy

Scapy provides two main ways to read a file. `rdpcap` loads all packets into memory, which is convenient for small files. `PcapReader` streams packets one at a time, which is essential for large files.

```python
from scapy.all import rdpcap, PcapReader, IP, TCP, UDP, ARP

packets = rdpcap("lab.pcap")
print(f"loaded {len(packets)} packets")

with PcapReader("lab.pcap") as reader:
    for pkt in reader:
        if ARP in pkt:
            print("ARP:", pkt[ARP].psrc, "asks for", pkt[ARP].pdst)
        elif IP in pkt and TCP in pkt:
            print("TCP:", pkt[IP].src, "->", pkt[IP].dst, pkt[TCP].dport)
        elif IP in pkt and UDP in pkt:
            print("UDP:", pkt[IP].src, "->", pkt[IP].dst, pkt[UDP].dport)
```

`rdpcap` returns a list-like packet list, so `len` works. `PcapReader` is a context manager that yields packets lazily. The layer checks use Scapy's class membership test, and the field names follow Scapy's naming, such as `psrc` and `pdst` for ARP. Scapy can also apply BPF filters with the `filter` argument to `sniff` when reading offline files, as described in [[Packet-Filtering-Fundamentals]].

Scapy's strength is expression and packet crafting. Its weakness is that full dissection of every protocol is uneven, and its object model uses more memory than a minimal parser. It is the right choice for interactive exploration, protocol experiments, and small-to-medium files.

## Reading captures with dpkt

dpkt is a lean parsing library. It does not build rich packet objects; it returns lightweight protocol objects from raw buffers. This makes it fast and memory-efficient for large files.

```python
import dpkt

with open("lab.pcap", "rb") as fh:
    reader = dpkt.pcap.Reader(fh)
    print("link type:", reader.datalink())
    for ts, buf in reader:
        eth = dpkt.ethernet.Ethernet(buf)
        if not isinstance(eth.data, dpkt.ip.IP):
            continue
        ip = eth.data
        if isinstance(ip.data, dpkt.tcp.TCP):
            print(ts, "TCP", ip.src.hex(), ip.dst.hex(), ip.data.dport)
        elif isinstance(ip.data, dpkt.udp.UDP):
            print(ts, "UDP", ip.src.hex(), ip.dst.hex(), ip.data.dport)
```

`dpkt.pcap.Reader` yields a timestamp and a raw buffer. `datalink()` reports the link-layer type, which should be checked before choosing `dpkt.ethernet.Ethernet`. Addresses appear as bytes, so `.hex()` makes them readable. The `isinstance` checks select the protocol. dpkt also provides `dpkt.pcapng.Reader` for the newer format, which is a significant advantage over Scapy for files written by Wireshark.

| Aspect | Scapy | dpkt |
|---|---|---|
| Parsing style | Rich packet objects with layer classes | Lightweight protocol objects from buffers |
| Memory use | Higher, especially with rdpcap | Lower, streaming by default |
| Speed | Moderate | Fast |
| Packet crafting | Excellent | Limited |
| pcapng support | Limited in some versions | Available through dpkt.pcapng |
| Best for | Interactive work, protocol experiments | Large files, production batch jobs |

The choice is not exclusive. An analyst might explore a small sample in Scapy, then write the repeated extraction as a dpkt script for the full dataset. Both libraries are used throughout this module, with the larger patterns collected in [[Packet-Analysis-Automation]].

> [!note]+ Installation
>
> Both libraries are available from PyPI and are listed in the learning plan for this module. Install them in a virtual environment from the official package index, for example `python3 -m pip install scapy dpkt`. Verify versions with `python3 -c "import scapy, dpkt; print(scapy.__version__, dpkt.__version__)"`. Do not install from unverified sources.

## Common errors and troubleshooting

A parser that produces nonsense usually has one of a few problems.

- Wrong byte order: fields look like huge numbers. Check the magic number.
- Wrong link-layer type: the first header decodes as garbage. Check the network field or `datalink()`.
- Truncated frames: payload parsing fails partway. Check included versus original length and the snaplen.
- Mixed timestamps: events appear out of order. Check whether the file uses microseconds or nanoseconds and whether multiple interfaces are present.
- Unsupported block types: a pcapng reader skips data. Check the tool version and convert the file if needed.
- Checksum artefacts: values appear invalid on packets captured at the sending host, as described in [[Packet-Capture-Linux]].

Verify any surprising result with a second tool. If tshark and your script disagree, the script is wrong until proven otherwise. Comparing against raw bytes with a hex view is the final authority.

## Security and evidence considerations

A capture file may contain passwords, session tokens, and personal data. Treat it as sensitive. Store it encrypted, restrict access, and avoid sharing it unnecessarily. When sharing a sample for analysis, consider scrubbing sensitive payloads or extracting only the relevant fields. This is a recurring theme in [[Network-Forensics-Packets]].

Files from untrusted sources can be malicious. A crafted capture can exploit bugs in a dissector, so open unknown files in an isolated virtual machine with updated software. This is a genuine risk for security tools that parse untrusted input and is a reason to keep analysis environments patched and disposable.

> [!warning]+ Authorized lab only
>
> Practise with captures you generated in a private lab or with prepared training files. Never publish a capture containing real credentials or personal data, and never open an untrusted capture on a production workstation. Hash files before and after analysis and document any transformation.

## Worked example: decoding one record by hand

Imagine the first bytes of a classic pcap file are d4 c3 b2 a1. The magic number tells us the file is little-endian, so every multi-byte integer that follows must be read least significant byte first. The next eight bytes are the major and minor version numbers, typically 02 00 and 04 00. The following twelve bytes are the correction fields and snaplen. If the snaplen bytes read 00 00 01 00 in little-endian order, the value is 65536 bytes, meaning no truncation was intended.

The network field that follows might read 01 00 00 00, which is link-layer type 1, Ethernet. Everything after the 24-byte global header is a sequence of records. The first record header begins with the timestamp seconds and microseconds, followed by the included length and the original length. If both lengths are equal, the frame was captured in full. If the included length is smaller, the difference is the number of bytes lost to the snapshot length, a fact that must be recorded in any forensic report.

The frame data begins immediately after the 16-byte record header. For Ethernet, bytes twelve and thirteen are the EtherType. Reading them tells you which dissector to use next, as explained in [[Ethernet-Frames]]. The next record header follows directly after the frame data; there is no separator and no padding to worry about in classic pcap.

This exercise is educational rather than practical: maintained libraries handle byte order, nanosecond variants, and pcapng blocks correctly, while a hand-written parser does not. Its value is that it makes the abstract fields concrete. Once you have decoded one header by hand, the output of `capinfos` and the behaviour of the Python parsers above become much easier to interpret, and a format-related bug is easier to recognise. It also explains why a file copied between machines with different byte order still works: the magic number travels with the data and tells every reader how to interpret it.

## Where to go next

Read [[Packet-Analysis-Automation]] for production scripts, [[Network-Forensics-Packets]] for evidence handling, [[Packet-Capture-Linux]] for how files are written, and [[Packet-Filtering-Fundamentals]] for selecting packets. Tool-specific reading and filtering commands are in the `tcpdump/` and `Wireshark/` subdirectories.

## References

- [libpcap File Format](https://www.tcpdump.org/manpages/pcap-savefile.5.html) — The tcpdump developers, current. Accessed 2026-11-25.
- [pcapng File Format Specification](https://github.com/pcapng/pcapng) — pcapng working group, current. Accessed 2026-11-25.
- [Wireshark File Formats](https://www.wireshark.org/docs/wsug_html_chunked/ChIOFileSectionOpenSave.html) — Wireshark documentation team, current. Accessed 2026-11-25.
- [editcap man page](https://www.wireshark.org/docs/man-pages/editcap.html) — Wireshark documentation team, current. Accessed 2026-11-25.
- [mergecap man page](https://www.wireshark.org/docs/man-pages/mergecap.html) — Wireshark documentation team, current. Accessed 2026-11-25.
- [Scapy documentation](https://scapy.readthedocs.io/en/latest/) — Scapy contributors, current. Accessed 2026-11-25.
- [dpkt documentation](https://dpkt.readthedocs.io/en/latest/) — dpkt contributors, current. Accessed 2026-11-25.
