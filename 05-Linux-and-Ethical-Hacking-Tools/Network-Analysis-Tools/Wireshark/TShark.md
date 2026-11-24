---
title: TShark
aliases:
  - tshark
  - Terminal Wireshark
  - Wireshark Command Line
tags:
  - wireshark
  - tools
  - cli
  - automation
type: command-reference
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# TShark

> [!info]+ Key idea
>
> TShark is the command-line front end to the Wireshark dissection engine. It can capture live traffic, read prepared capture files, apply capture and display filters, print summaries or full protocol trees, emit fields as CSV or JSON, and produce statistics, which makes it the natural tool for scripts and repeatable lab analysis.

## Introduction

TShark is distributed with Wireshark and calls the same dissectors as the graphical application. It is described in its manual page as a network protocol analyser that dumps and analyses network traffic. Without options it behaves much like `tcpdump`, printing one summary line per packet. With `-V` it prints the full protocol tree. With `-T` it emits structured output suitable for programs.

This note assumes Wireshark 4.x on Ubuntu 24.04 or Kali Linux 2025.x. Options are stable across the 4.x series but some statistics and field names change between releases. Use `tshark --version` and `tshark -h` to confirm what your installation supports.

> [!warning]+ Authorized use only
>
> Capture only on interfaces in your own lab, or read prepared capture files. Do not point TShark at networks you do not own or are not authorized to monitor.

## Installation and Dependencies

On Debian and Ubuntu, TShark is in the `tshark` package and Wireshark pulls in the same libraries. On Kali Linux it is usually present in the default installation.

```bash
# Debian and Ubuntu
sudo apt update
sudo apt install tshark

# Confirm installation and library versions
tshark --version

# List capture interfaces
tshark -D
```

Installing TShark may prompt about capture permissions. Prefer the capability method that grants `dumpcap` the required capabilities rather than running TShark as root. The graphical front end does not need to be installed for TShark to work, though both share configuration directories.

## How TShark Works

TShark accepts packets from a live interface or a file. For live capture it uses libpcap or Npcap, and a capture filter given with `-f` is compiled into kernel bytecode. For file input it uses the Wiretap library and can read pcap, pcapng, and many other formats, including compressed files when compression libraries are available.

In both cases packets are passed to the dissection engine, which builds a protocol tree. A display filter given with `-Y` is evaluated against that tree. Output is then produced according to the selected format.

```mermaid
flowchart TD
    A["Live interface or capture file"] --> B["Capture filter -f for live input"]
    B --> C["Dissection engine builds protocol tree"]
    C --> D["Display filter -Y selects packets"]
    D --> E["Output format chosen by -T and -E"]
    C --> F["Statistics chosen by -z"]
```

One important rule from the manual page: capture filters are much more efficient than display filters, and using a display filter on a busy live capture can cause packet drops. Use `-f` to reduce volume during capture and `-Y` when reading a file.

## Reading a Capture File

The basic form is `tshark -r file`. It prints one line per packet using the fields configured for the packet list in the active profile.

```bash
# One-line summary per packet
tshark -r lab-mixed.pcapng

# Limit to the first ten packets
tshark -r lab-mixed.pcapng -c 10

# Apply a display filter
tshark -r lab-mixed.pcapng -Y "dns"

# Full protocol tree for one packet
tshark -r lab-mixed.pcapng -c 1 -V

# Detailed tree for selected protocols only
tshark -r lab-mixed.pcapng -O dns,ip -V
```

`-r` names the input file. `-c` limits the number of packets read. `-Y` takes a display filter in the Wireshark language described in [[Display-Filters]]. `-V` prints every field of every protocol, which is verbose but exact. `-O` limits full detail to the named protocols and shows only top-level lines for the rest; use abbreviations from `tshark -G protocols`.

`-P` adds the summary line when used with `-V` or `-O`, which is useful when you want both the one-line view and the tree. `-R` applies a read filter during the first pass and only matters with two-pass analysis; for normal single-pass filtering use `-Y`.

## Capturing Live Traffic

A live capture uses `-i` to select an interface. If none is given, TShark picks the first non-loopback interface, or the first loopback interface if there is no other.

```bash
# Capture ten packets from loopback
tshark -i lo -c 10

# Capture with a BPF capture filter and save to a file
tshark -i lo -f "tcp port 8000" -c 30 -w lab-capture.pcapng

# Stop after ten seconds
tshark -i enp0s8 -a duration:10 -w lab-timed.pcapng

# Increase the capture buffer to reduce drops
tshark -i enp0s8 -B 4 -a duration:20 -w lab-buffered.pcapng

# Disable promiscuous mode
tshark -i enp0s8 -p -c 20
```

`-f` sets the capture filter described in [[Capture-Filters]]. `-w` writes raw packet data to a file; it does not write text, so redirect standard output if you want text. `-a` sets an autostop condition such as `duration:10`, `filesize:1000` in kilobytes, or `packets:100`. `-B` sets the capture buffer in MiB. `-p` disables promiscuous mode. `-s` sets the snapshot length, with zero meaning the full packet.

When `-w` is used, TShark normally suppresses packet printing. Add `-P` to print the summary as well, or `-V` to print details. `-q` suppresses the running count and prints only a final count; `-Q` suppresses even more, leaving only errors.

## Output Formats

The `-T` option selects the output format. The most useful values are `text`, `fields`, `json`, `jsonraw`, `ek`, `pdml`, `tabs`, `ps`, and `psml`.

```bash
# Default human-readable text
tshark -r lab-mixed.pcapng -T text -c 3

# Selected fields with a header and comma separator
tshark -r lab-mixed.pcapng -T fields -E header=y -E separator=, \
  -e frame.number -e ip.src -e ip.dst -e _ws.col.Protocol

# JSON output including raw hex bytes
tshark -r lab-mixed.pcapng -T json -c 2 -x

# Only named protocols in JSON
tshark -r lab-mixed.pcapng -T json -j "ip tcp dns" -c 2

# Newline-delimited JSON for bulk import
tshark -r lab-mixed.pcapng -T ek -j "ip tcp" -c 2
```

`-e` names a field to print and can be repeated. Giving a protocol abbreviation prints that protocol's summary line. Prefixing a field with `@` prints its raw bytes as hexadecimal. `-E` controls field printing: `header=y` adds a header row, `separator=,` sets the delimiter, `quote=d` surrounds values with double quotes, `occurrence=a` prints all occurrences, and `aggregator=,` joins multiple values.

JSON output is a list of packet objects. Each object has a `_source` member whose `layers` member contains protocol names as keys and field abbreviations as nested keys. With `-x`, a `_raw` key holds hexadecimal text for the frame. The `ek` format is newline-delimited JSON intended for bulk import into search systems.

`-j` limits JSON or PDML output to named protocol parents, and `-J` includes all children of named protocols. `-x` adds a hex and ASCII dump; `--hexdump` offers finer control over which data sources are dumped and whether timestamps are included.

## Statistics with TShark

`-z` collects statistics and prints them after processing. Use `-q` when reading a file so only statistics appear.

```bash
# List available statistics options
tshark -z help

# Protocol hierarchy statistics
tshark -r lab-mixed.pcapng -q -z io,phs

# Interval statistics at one second
tshark -r lab-mixed.pcapng -q -z io,stat,1

# TCP conversations
tshark -r lab-mixed.pcapng -q -z conv,tcp

# Expert information summary, if supported
tshark -r lab-mixed.pcapng -q -z expert

# Follow TCP stream number zero as ASCII
tshark -r lab-mixed.pcapng -q -z follow,tcp,ascii,0
```

Statistics are calculated independently of the main display filter, though many options accept their own filter parameter. Check `tshark -z help` before using a specific option in a script.

## Two-Pass Analysis

`-2` performs two passes over the file. The first pass gathers information that allows the second to fill in fields such as response references and to compute reassembly dependencies correctly.

```bash
tshark -2 -r lab-mixed.pcapng -T fields \
  -e frame.number -e dns.request_in -e dns.response_in
```

Two-pass analysis requires a seekable file. It cannot be used on a live capture or when reading from a pipe or FIFO. The extra pass costs time, so use it only when forward-looking fields matter.

## Internal Glossaries

`-G` dumps internal information and exits. It is read-only and useful when you need exact names.

```bash
# Available report types
tshark -G help

# Protocol abbreviations
tshark -G protocols

# Fields beginning with dns
tshark -G fields,dns

# Enabled dissectors
tshark -G dissectors

# Manufacturer table for MAC resolution
tshark -G manuf

# Configuration folders
tshark -G folders
```

These commands reflect the current configuration, including any profile selected with `-C`. They are the authoritative source for field abbreviations when a tutorial uses a name your version does not recognise.

## Useful Options at a Glance

| Option | Purpose |
|---|---|
| `-i` | Choose a capture interface |
| `-f` | Set a capture filter in libpcap syntax |
| `-Y` | Set a display filter in Wireshark syntax |
| `-r` | Read a capture file |
| `-w` | Write raw packets to a file |
| `-F` | Choose output file format |
| `-c` | Limit packet count |
| `-a` | Set an autostop condition |
| `-b` | Enable multiple files or a ring buffer |
| `-B` | Set capture buffer size in MiB |
| `-D` | List interfaces |
| `-L` | List data link types |
| `-n`, `-N` | Disable or select name resolution |
| `-o` | Override a preference for one run |
| `-O`, `-V` | Limit or expand protocol detail |
| `-p` | Disable promiscuous mode |
| `-q`, `-Q` | Suppress output for statistics or quiet operation |
| `-s` | Set snapshot length |
| `-T`, `-e`, `-E` | Select output format and fields |
| `-x`, `--hexdump` | Include raw byte dumps |
| `-z` | Collect statistics |
| `-C` | Select a configuration profile |
| `-2` | Enable two-pass analysis |
| `-l` | Flush output after each packet |
| `-I` | Enable monitor mode on supported wireless interfaces |

`-l` is useful when piping a live capture to another program because the consumer sees each packet promptly. `-F pcapng` or `-F pcap` selects the output file format; running `-F` without a value lists supported formats. `-b` supports ring buffers, for example `-b filesize:1000 -b files:5` creates five rotating files.

## Automation with Python

The two dominant patterns are field extraction as CSV and structured parsing of JSON. Both are shown here with prepared captures.

```python
"""Extract DNS query names as CSV from a prepared capture."""
import csv
import io
import subprocess

command = [
    "tshark", "-n", "-r", "lab-dns.pcapng",
    "-Y", "dns.flags.response == 0",
    "-T", "fields", "-E", "header=y", "-E", "separator=,", "-E", "quote=d",
    "-e", "frame.number", "-e", "dns.id", "-e", "dns.qry.name",
]
result = subprocess.run(command, capture_output=True, text=True, check=True)
rows = list(csv.DictReader(io.StringIO(result.stdout)))
for row in rows:
    print(f"{row['frame.number']}: {row['dns.qry.name']}")
```

Passing arguments as a list avoids shell quoting problems. `check=True` raises an error if TShark fails, which is better than silently parsing empty output.

```python
"""Summarise protocols from TShark JSON output."""
import json
import subprocess

command = [
    "tshark", "-n", "-r", "lab-mixed.pcapng", "-c", "100", "-T", "json"
]
result = subprocess.run(command, capture_output=True, text=True, check=True)
packets = json.loads(result.stdout)

for packet in packets:
    layers = packet["_source"]["layers"]
    protocols = [key for key in layers if not key.startswith("_")]
    number = layers.get("frame", {}).get("frame.number", "?")
    print(f"frame {number}: {' -> '.join(protocols)}")
```

JSON is slower to produce than fields but preserves nested structure and repeated fields. For large captures, prefer `-T fields` and aggregate in Python.

A third example runs a live capture with a timeout, which is safe on the loopback interface in a lab.

```python
"""Capture ten loopback packets with a BPF filter and count them."""
import subprocess

command = [
    "tshark", "-i", "lo", "-f", "tcp port 8000",
    "-c", "10", "-w", "lab-scripted.pcapng",
]
result = subprocess.run(command, capture_output=True, text=True, check=True)
print("capture complete")

info = subprocess.run(
    ["capinfos", "-c", "lab-scripted.pcapng"],
    capture_output=True, text=True, check=True,
)
print(info.stdout.strip())
```

The capture needs permission to open `lo`. Generate traffic from another terminal while it runs, or it will wait until traffic appears.

## Common Errors

A permission error when capturing means `dumpcap` lacks the required capability. Do not run TShark as root as a routine fix.

An unknown field error in `-e` or `-Y` usually means a typo or a version change. Confirm the abbreviation with `tshark -G fields`.

If `-f` appears to do nothing, you are reading a file rather than capturing. Use `-Y` for offline filtering.

If output looks different from a tutorial, compare `tshark --version` and check the active profile with `-C`.

If a live capture drops packets, use `-f`, increase `-B`, and disable name resolution with `-n`.

## Performance Notes

Capture filters are cheaper than display filters. For large files, use `-T fields` instead of `-V`, apply `-Y` early, and avoid two-pass analysis unless needed. Use `-n` to avoid lookup delays. Writing to a local disk is faster and safer than a network filesystem.

## Security Considerations

TShark has the same parsing surface as the GUI, so keep it updated when opening untrusted captures. Disable name resolution to avoid leaking addresses to resolvers. Protect files that contain clear-text credentials, and delete temporary captures after the lab.

## Summary

TShark is the scriptable face of Wireshark. Use `-i` and `-f` for capture, `-r` and `-Y` for offline analysis, `-T fields` or JSON for machine-readable output, `-z` for statistics, and `-C` for reproducible profiles. Validate field names with `-G` and prefer capture filters for busy links.

## Worked Example: From Raw Capture to a Clean Table

A typical lab task is to produce a table of DNS queries from a prepared capture. Work through it in stages so that each command can be verified.

Start by confirming the file is usable:

```bash
capinfos lab-mixed.pcapng
```

Check the packet count and duration. Next confirm that DNS is present with a broad filter:

```bash
tshark -n -r lab-mixed.pcapng -Y "dns" -c 5
```

If this prints summary lines, refine to queries only:

```bash
tshark -n -r lab-mixed.pcapng -Y "dns.flags.response == 0" \
  -T fields -E header=y -E separator=, -E quote=d \
  -e frame.number -e dns.id -e dns.qry.name -e dns.qry.type
```

The output has a header row and quoted values, so it can be parsed directly by Python's `csv` module. If the field names are rejected, confirm them with `tshark -G fields,dns`. If the filter returns nothing, verify the capture actually contains DNS by inspecting a packet in the GUI.

Finally, write a smaller capture containing only those packets:

```bash
tshark -n -r lab-mixed.pcapng -Y "dns" -w lab-dns-subset.pcapng
```

This sequence demonstrates the separation between validation, filtering, structured output, and export. It is the pattern used throughout [[Wireshark-Automation]].

## Compatibility Notes

Option names and statistics are the most version-sensitive part of TShark. The core options `-i`, `-f`, `-Y`, `-r`, `-w`, `-T`, `-e`, and `-z` are stable across the 4.x series, but individual `-z` statistics and some field abbreviations vary. Always check `tshark -z help` and `tshark -G fields` before building a long-lived script.

When a manual page mentions a feature that your build lacks, compare the version output with the documentation edition. The online User's Guide currently shows a newer major version than the 4.x series assumed here.

TShark does not save preferences. Use a named profile with `-C` for stable settings, and use `-o` only for temporary overrides. Record both in reports.

## References

- [tshark(1) manual page](https://www.wireshark.org/docs/man-pages/tshark.html) — Wireshark Foundation, current. Accessed 2026-11-25.
- [Wireshark User's Guide, tshark Terminal-based Wireshark](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark Foundation, online edition 5.1.0, Wireshark 4.x assumed. Accessed 2026-11-25.
- [wireshark-filter(4) manual page](https://www.wireshark.org/docs/man-pages/wireshark-filter.html) — Wireshark Foundation, current. Accessed 2026-11-25.
- [pcap-filter(7) manual page](https://www.tcpdump.org/manpages/pcap-filter.7.html) — The Tcpdump Group, current. Accessed 2026-11-25.
- [capinfos(1) manual page](https://www.wireshark.org/docs/man-pages/capinfos.html) — Wireshark Foundation, current. Accessed 2026-11-25.
- [Display Filter Reference](https://www.wireshark.org/docs/dfref/) — Wireshark Foundation, current. Accessed 2026-11-25.
- [Wireshark FAQ](https://gitlab.com/wireshark/wireshark/-/wikis/FAQ) — Wireshark Foundation, current. Accessed 2026-11-25.
