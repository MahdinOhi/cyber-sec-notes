---
title: PCAP File Formats
aliases:
  - Wireshark PCAP Formats
  - pcap and pcapng
tags:
  - wireshark
  - tools
  - file-formats
  - forensics
type: tool
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# PCAP File Formats

> [!info]+ Key idea
>
> Wireshark stores packets in capture files, natively pcapng and also in the older pcap format. pcap is a simple global header followed by packet records, while pcapng is a block-based format that can hold multiple interfaces, name-resolution records, statistics, and comments. Understanding the containers helps you verify integrity, convert files, and debug decode problems.

## Introduction

A capture file is not just a sequence of packets. It also records timestamps, link-layer types, snapshot lengths, and sometimes interface names and comments. Wireshark reads these formats through a library historically called Wiretap, which also lets it open captures from many other tools.

This note describes the two formats you will meet in the lab, the commands for inspecting and converting them, and a small educational parser that shows the structure without replacing a production library.

> [!warning]+ Authorized use only
>
> Inspect files generated in your own lab or prepared for the course. Capture files can contain personal data and credentials, so protect them and delete temporary copies after exercises.

## The Classic pcap Format

The classic pcap format was defined for libpcap and is still widely supported. It starts with a twenty-four-byte global header followed by one record per packet.

The global header contains:

- A four-byte magic number that identifies the file and its byte order.
- Two-byte major and minor version numbers, normally 2 and 4.
- A four-byte time zone correction field, normally zero.
- A four-byte timestamp accuracy field, normally zero.
- A four-byte snapshot length, the maximum number of bytes captured per packet.
- A four-byte network field giving the link-layer type, such as 1 for Ethernet.

Each packet record begins with a sixteen-byte header:

- A four-byte seconds portion of the timestamp.
- A four-byte subsecond portion, normally microseconds.
- A four-byte included length, the number of bytes stored in the file.
- A four-byte original length, the length of the frame on the wire.
- The packet bytes themselves.

The magic number is the clue to byte order. A file beginning with `d4 c3 b2 a1` is little-endian, while `a1 b2 c3 d4` is big-endian. Variants with different magic values indicate nanosecond timestamps or modified formats. Wireshark detects this automatically.

```mermaid
flowchart TD
    A["pcap global header 24 bytes"] --> B["Magic version snaplen link type"]
    B --> C["Packet record header 16 bytes"]
    C --> D["Timestamp seconds and subseconds"]
    C --> E["Included length and original length"]
    E --> F["Packet bytes of included length"]
    F --> G["Next record repeats the header"]
```

A key field for troubleshooting is included length versus original length. If they differ, the capture used a snapshot length and the payload was truncated. This produces the "Packet size limited during capture" expert message described in [[Expert-Information]].

## The pcapng Format

pcapng, short for PCAP Next Generation, is the native format of Wireshark 4.x. It is designed as a sequence of blocks. Each block has a four-byte block type, a four-byte total length, a body, and the total length repeated at the end. The repeated length lets a reader detect truncated blocks.

Important block types include:

- Section Header Block, which starts a section and records byte order, version, and section length.
- Interface Description Block, which records a link-layer type, snapshot length, and options such as interface name.
- Enhanced Packet Block, which holds one packet with a timestamp, interface identifier, captured length, original length, and the packet data.
- Simple Packet Block, a compact packet record with no timestamp.
- Name Resolution Block, which stores address-to-name mappings.
- Interface Statistics Block, which stores counters for an interface.
- Comment blocks and custom blocks for additional metadata.

Options inside blocks carry extra information such as interface names, hardware descriptions, and application-specific data. Because blocks are self-describing, pcapng can hold traffic from several interfaces in one file, which is essential when capturing simultaneously on multiple adapters.

The specification is maintained by the IETF OPSAWG working group as a draft, and the Wireshark distribution includes pcapng support through Wiretap. When you open a pcapng file in Wireshark, the interface identifier in each packet record tells the tool which Interface Description Block to use for link-layer decoding.

## Link-Layer Types

Both formats record a link-layer type that tells the dissector how to interpret the first bytes of a frame. Ethernet is type 1, often shown as `EN10MB`. Raw IP, Linux cooked capture, and loopback types have their own values.

A wrong link-layer type produces nonsense in the protocol tree because the dissector starts at the wrong offset. This is a common problem when a file was written by a tool that guessed incorrectly. `capinfos` reports the link type, and TShark can override it with `-y` while reading.

```bash
# Inspect file metadata, including link-layer type and snapshot length
capinfos lab-format.pcapng

# Convert between formats
editcap -F pcap lab-format.pcapng lab-classic.pcap
editcap -F pcapng lab-classic.pcap lab-modern.pcapng

# Merge two files into one
mergecap lab-one.pcapng lab-two.pcapng -w lab-merged.pcapng

# Create a capture from a text hex dump
text2pcap -i 1 lab-hex.txt lab-from-text.pcapng
```

`mergecap` combines files in timestamp order by default. `text2pcap` needs a link-layer type, and `-i 1` selects Ethernet. Each of these utilities ships with Wireshark and uses the same format library.

## Compressed Files

TShark and Wireshark can read gzip, zstandard, and LZ4 compressed captures when the corresponding libraries are present. File format and compression are detected automatically, so the filename extension does not have to be exact. When writing, compression can be requested with `--compress` or inferred from the output filename extension.

```bash
# Write a compressed pcapng file
tshark -r lab-format.pcapng -w lab-compressed.pcapng.gz

# Read it directly
tshark -r lab-compressed.pcapng.gz -c 5
```

Compression is useful for storing large lab captures but adds CPU cost when reading. For interactive analysis, keep an uncompressed working copy.

## Inspecting a File with capinfos

`capinfos` prints metadata that helps validate a file before analysis.

```bash
# Full metadata report
capinfos lab-format.pcapng

# Selected values
capinfos -c -s -u -E lab-format.pcapng
```

Relevant fields include packet count, file size, capture duration, link-layer type, snapshot length, and whether the file contains multiple interfaces. A packet count of zero indicates a failed capture. A duration that is far shorter than expected indicates an early stop. A snapshot length smaller than expected explains missing payload bytes.

## Prepared PCAP Exercise

1. Capture a short local file with `tshark -i lo -c 20 -w lab-format.pcapng`.
2. Run `capinfos lab-format.pcapng` and record the format, link type, and snapshot length.
3. Convert it to classic pcap with `editcap -F pcap` and compare the metadata.
4. Convert back to pcapng and confirm the file still decodes with `tshark -r`.
5. Use `mergecap` to combine the file with a second prepared capture and confirm the packet count increases.
6. Compress the file and read it directly to confirm automatic detection.
7. Open each version in Wireshark and confirm that the protocol tree is identical.

```mermaid
flowchart TD
    A["Capture lab file"] --> B["Inspect with capinfos"]
    B --> C["Convert to pcap"]
    C --> D["Convert back to pcapng"]
    D --> E["Merge and compress"]
    E --> F["Verify decode in Wireshark"]
```

## An Educational pcap Header Parser

The following Python script reads only the classic pcap global header. It is an educational reimplementation intended to show the byte layout; for real work use `capinfos` or a maintained library.

```python
"""Educational parser for the classic pcap global header only."""
import struct

def describe(path):
    with open(path, "rb") as handle:
        header = handle.read(24)
    if len(header) != 24:
        raise ValueError("file is too short for a pcap global header")

    magic = header[:4]
    if magic == b"\xd4\xc3\xb2\xa1":
        order = "<"
        variant = "little endian"
    elif magic == b"\xa1\xb2\xc3\xd4":
        order = ">"
        variant = "big endian"
    else:
        raise ValueError("unrecognised pcap magic number")

    fields = struct.unpack(order + "HHiIII", header[4:])
    major, minor, timezone, accuracy, snaplen, network = fields
    print(f"byte order: {variant}")
    print(f"version: {major}.{minor}")
    print(f"snapshot length: {snaplen}")
    print(f"link-layer type: {network}")

describe("lab-classic.pcap")
```

The format string `HHiIII` reads two unsigned shorts, a signed int, and three unsigned ints, matching the header after the magic number. The script does not parse packet records and is not a general-purpose reader.

A production-oriented automation pattern uses TShark's JSON output instead of parsing the container by hand.

```python
"""Use TShark JSON to list frames and their captured lengths."""
import json
import subprocess

command = [
    "tshark", "-r", "lab-format.pcapng", "-c", "10", "-T", "json"
]
result = subprocess.run(command, capture_output=True, text=True, check=True)
packets = json.loads(result.stdout)

for packet in packets:
    frame = packet["_source"]["layers"].get("frame", {})
    print(
        f"frame {frame.get('frame.number')}: "
        f"length {frame.get('frame.len')}, "
        f"captured {frame.get('frame.cap_len')}"
    )
```

Comparing `frame.len` with `frame.cap_len` reveals truncation without touching the file format. This is the preferred approach in scripts.

## Common Errors

If a file opens as garbage, check the link-layer type with `capinfos` and override with `-y` when reading.

If Wireshark reports a truncated block in a pcapng file, the file may be incomplete because the capture was killed. `editcap` can sometimes recover the valid prefix.

If included and original lengths differ, the snapshot length was too small. Recapture with a larger value if payload is needed.

If a compressed file cannot be read, the compression library may be missing from the build. Check `tshark --version` for library information.

## Security and Forensics Notes

A capture file is evidence. Preserve the original, work on copies, and record hashes if the file may be used in a report. pcapng comments and interface names can contain information about the capture host, so review metadata before sharing a file externally. Name Resolution Blocks can reveal names that were resolved at capture time.

## Summary

Classic pcap is a global header plus packet records; pcapng is a block-based container with interfaces, timestamps, statistics, and names. Use `capinfos` to inspect, `editcap` and `mergecap` to transform, and TShark JSON for structured analysis. Check link type and snapshot length whenever a file decodes unexpectedly.

## Worked Example: Diagnosing a Truncated Capture

A prepared file opens in Wireshark, but HTTP headers are missing and the Expert Information window reports packets limited during capture. Start with `capinfos`. It reports a snapshot length smaller than the largest frame length, which confirms truncation at capture time rather than a dissection problem.

Select an affected packet and expand the Frame node. `frame.len` gives the original length on the wire, while `frame.cap_len` gives the number of bytes stored. The difference tells you how much payload was discarded. Expanding the Ethernet, IP, and TCP nodes shows that headers survived while the application layer did not.

Compare with a second prepared capture taken with a full snapshot length. The same conversation now shows HTTP fields. This comparison is the clearest way to teach why snapshot length matters: the packets are not corrupt, they are incomplete.

In TShark, confirm with field output:

```bash
tshark -n -r lab-truncated.pcapng -T fields \
  -e frame.number -e frame.len -e frame.cap_len -e _ws.col.Protocol
```

Rows where the two length fields differ identify truncated frames. If this is your own capture, recapture with `-s 0` or a larger value as described in [[Capture-Interfaces]]. If it is a prepared file, record the limitation and do not draw conclusions about payload content.

## Advanced File Handling

pcapng sections can contain more than one interface. Each Enhanced Packet Block carries an interface identifier that points to an Interface Description Block. This is how a simultaneous capture on two adapters keeps the link types separate. `capinfos` reports multiple interfaces, and Wireshark shows an interface column in some views. When exporting a subset, keep the interface information intact by writing pcapng rather than classic pcap.

Timestamps deserve attention in multi-file workflows. `mergecap` orders by timestamp, so two files with unsynchronised clocks produce an interleaved result that does not reflect real order. Check time ranges with `capinfos` before merging.

Named Resolution Blocks can be stripped when sharing a file if you want to avoid publishing names. Wireshark and TShark offer options when writing files to control whether name-resolution information is saved. Check `tshark -W` and the relevant preference in your version before relying on a specific behaviour.

Compressed files are transparent when reading, but not every build includes every compression library. `tshark --version` lists the libraries compiled in. If a compressed file fails to open, try decompressing it to a temporary file with the standard system tool and read that copy.

## Common Mistakes

Using a filename extension as evidence of format is unreliable. Wireshark detects the format and compression automatically. Trust `capinfos`, not the name.

Assuming a format conversion changes decoding is another. Converting pcap to pcapng preserves packet bytes; it does not repair a wrong link type or recover truncated payloads.

Confusing included length with original length leads to incorrect claims about packet size. The included length is what was stored; the original length is what appeared on the wire.

Finally, parsing the container by hand in a production script is unnecessary. The educational parser in this note is for learning the layout. Use `capinfos`, TShark JSON, or a maintained library for real work.

## Further Practice

Use prepared captures `lab-format.pcapng` and `lab-classic.pcap` for these exercises.

1. Run `capinfos` on both files and tabulate format, link type, snapshot length, packet count, and duration. Confirm that conversion did not change packet count.
2. Use `editcap` to select frames 5 through 15 from the pcapng file, then verify with TShark field output that the first frame number in the new file is 5 and the last is 15.
3. Merge the subset with a second prepared capture, then confirm that the merged file has the combined packet count and that timestamps remain ordered.

Record each transformation as a command line. A converted file without its command is difficult to trust.

## Version and Compatibility Notes

Wiretap supports many formats beyond the two described here, including files from commercial analysers. The User's Guide lists the supported input and output formats for your version. Wireshark 4.x writes pcapng by default; classic pcap remains available through `-F pcap` for compatibility with older tools.

The pcapng specification is an IETF draft rather than a final RFC, so block layouts can evolve. Wireshark handles current files correctly, but a very new option may be ignored by an older release. Keep the version recorded with any file you share.

Compression support depends on libraries compiled into the build. Check `tshark --version` and decompress to a temporary file if a compressed capture will not open.

## References

- [Wireshark User's Guide, Capture File Formats and Related Tools](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark Foundation, online edition 5.1.0, Wireshark 4.x assumed. Accessed 2026-11-25.
- [capinfos(1) manual page](https://www.wireshark.org/docs/man-pages/capinfos.html) — Wireshark Foundation, current. Accessed 2026-11-25.
- [editcap(1) manual page](https://www.wireshark.org/docs/man-pages/editcap.html) — Wireshark Foundation, current. Accessed 2026-11-25.
- [mergecap(1) manual page](https://www.wireshark.org/docs/man-pages/mergecap.html) — Wireshark Foundation, current. Accessed 2026-11-25.
- [text2pcap(1) manual page](https://www.wireshark.org/docs/man-pages/text2pcap.html) — Wireshark Foundation, current. Accessed 2026-11-25.
- [PCAP Next Generation file format specification](https://github.com/IETF-OPSAWG-WG/draft-ietf-opsawg-pcap) — IETF OPSAWG working group, current draft. Accessed 2026-11-25.
- [Wireshark wiki home](https://gitlab.com/wireshark/wireshark/-/wikis/home) — Wireshark Foundation, current. Accessed 2026-11-25.
