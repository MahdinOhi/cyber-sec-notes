---
title: Reading Captures with tcpdump
aliases:
  - tcpdump -r Option
  - Reading PCAP Files
  - Offline Packet Analysis tcpdump
tags:
  - linux
  - tcpdump
  - packet-capture
  - pcap
type: command-reference
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Reading Captures with tcpdump

> [!info]+ Key idea
>
> The `-r` option reads packets from a saved file instead of a live interface, and requires no special privileges. `-V` reads a list of files, `--count` counts packets without parsing them, and a filter can be applied to the file just as to live traffic. Reading is the bridge between a quick CLI capture and deeper offline analysis.

## The -r option

The syntax is `-r file`. tcpdump reads packets that were created with `-w` or by other tools that write pcap or pcapng files. If the file name is a single dash, tcpdump reads from standard input.

```bash
# Read a saved capture
tcpdump -n -r session.pcap

# Apply a filter while reading
tcpdump -n -r session.pcap 'tcp port 80'

# Read from standard input
cat session.pcap | tcpdump -n -r -
```

The most important difference from live capture is privilege: reading a saved file needs no special privileges, because it is an ordinary file. No interface is opened and no capture socket is required. Output is the normal packet description, and the final summary reports how many packets were read.

Common errors include a missing file, a file that is not a valid capture, and a file written with a magic number the reader does not support. Verification is to list the file, check its size, and run `tcpdump -n -r file -c 1` to confirm that at least one packet can be decoded.

> [!tip]+ Reading is safe to experiment with
>
> Because no privileges are needed, you can freely experiment with filters on saved files. Compile a filter with `-d -r file` so it uses the file's link-layer type, then test it against the file with `-c` before using it live.

## Applying filters to saved files

A filter given with `-r` is applied to the packets in the file exactly as it would be to live packets. This makes offline analysis fast: you can repeatedly narrow a capture without recapturing traffic.

```bash
# All packets from one host in a saved file
tcpdump -n -r session.pcap 'host 192.168.56.10'

# Only TCP SYNs
tcpdump -n -r session.pcap 'tcp[tcpflags] & tcp-syn != 0'

# A narrow conversation
tcpdump -n -r session.pcap 'src host 192.168.56.10 and dst port 443'
```

When compiling a filter for a file, use `-d -r file` so libpcap uses the file's link-layer header type rather than assuming a default. This matters for captures made on `any`, Wi-Fi, or unusual interfaces.

```bash
# Compile using the file's link type
tcpdump -d -r session.pcap -- 'ether host 00:11:22:33:44:55'
```

## Link-layer headers and cooked captures

A capture made on the Linux `any` pseudo-interface uses a cooked header, not a real Ethernet header. When tcpdump reads such a file, it prints the interface name and a direction marker after the timestamp. Ethernet-level filters will not work on that file, because the Ethernet header was never stored.

```bash
# This reveals the cooked-header markers
tcpdump -n -r any-capture.pcap -c 10

# Prefer IP-level filters on a cooked capture
tcpdump -n -r any-capture.pcap 'ip host 192.168.56.10'
```

If you need to examine MAC addresses later, capture on a real interface in the first place. This is a design decision made at capture time that cannot be repaired offline.

## Reading multiple files with -V

The `-V file` option reads a list of filenames from the given file. Standard input is used if the argument is a single dash. This is useful when a long capture was split into rotated files and you want to process them as one stream.

```bash
# Create a list of files
cat > filelist.txt <<'EOF'
capture-001.pcap
capture-002.pcap
capture-003.pcap
EOF

# Read them in sequence
tcpdump -n -V filelist.txt 'tcp port 80'
```

No special privilege is needed. The files are read in the order listed. A common error is including blank lines or paths with spaces that are not handled as intended; keep the list simple and use absolute paths if the working directory may change. Verification is to check that the total packet count in the summary matches the sum of the individual files.

## Counting packets with --count

The `--count` option prints only a packet count on standard output when reading capture files, instead of parsing and printing packets. If a filter is specified, only matching packets are counted.

```bash
# Count all packets in a file
tcpdump --count -r session.pcap

# Count only matching packets
tcpdump --count -r session.pcap 'tcp port 80'
```

This is much faster than printing and is ideal for quick sanity checks in scripts. Output is a single number. No special privilege is needed. Verification is to compare the count with `tcpdump -r file -c N` for a small file, or with a library-based count for a large one.

## Time conversion while reading

When tcpdump reads a savefile, `--time-stamp-precision` converts timestamps to the selected precision for display. Requesting `micro` on a nanosecond file truncates the displayed values; requesting `nano` on a microsecond file adds trailing zeros. The file itself is not modified.

```bash
# Display a nanosecond file in microseconds
tcpdump -n -r nano.pcap --micro

# Display with epoch seconds for log correlation
tcpdump -n -r session.pcap -tt
```

The `-t` family applies to saved files exactly as to live captures. See Timestamp-Formats for the full set of display options.

## Pcapng files

tcpdump can read pcapng files as well as classic pcap, because libpcap supports both. Pcapng is a more flexible format that can store multiple interfaces, interface descriptions, and richer metadata. When reading a pcapng file with multiple interfaces, interface names may appear in the output.

```bash
# Read a pcapng capture produced by Wireshark
tcpdump -n -r capture.pcapng -c 20
```

When writing, tcpdump produces classic pcap by default in common builds. Check the local version if you specifically need pcapng output; this is a version-dependent area and should be verified rather than assumed.

## Combining reading with output options

All the display options work on saved files. Use `-v` for more header detail, `-e` for link-layer fields, `-A` or `-X` for payloads, and `-q` for terse lines. This is where offline analysis is most productive: capture once, then view the same packets in many ways.

```bash
# Verbose view of DNS packets in a saved file
tcpdump -n -r session.pcap -vv 'udp port 53'

# Payload view of web traffic
tcpdump -n -r session.pcap -A 'tcp port 80'

# Terse conversation overview
tcpdump -n -r session.pcap -q 'host 192.168.56.10'
```

Remember that verbosity cannot recover bytes lost to a small snap length at capture time. If a field is missing, the information was never written to the file.

## A worked offline analysis example

Imagine a lab capture of a suspected scan. A methodical analysis proceeds from a broad count to specific patterns.

```bash
# 1. How many packets are in the file
tcpdump --count -r scan.pcap

# 2. Which hosts are busiest, using a simple text summary
tcpdump -n -r scan.pcap -q -c 50

# 3. Look for TCP SYNs
tcpdump -n -r scan.pcap 'tcp[tcpflags] & tcp-syn != 0' -c 30

# 4. Look for resets from the target
tcpdump -n -r scan.pcap 'tcp[tcpflags] & tcp-rst != 0' -c 30

# 5. Inspect payloads of any unusual packets
tcpdump -n -r scan.pcap -X 'tcp port 9999' -c 10
```

This sequence moves from volume to behaviour to content. For deeper stream reconstruction, open the same file in Wireshark; see the Wireshark notes in this domain.

## Troubleshooting reading

An empty result usually means the filter excludes everything or the file uses a link-layer type the filter does not match. Test with no filter. A file that cannot be opened may be truncated or may use a compression wrapper; decompress it first. A reader that fails on nanosecond files may need a different tool or a copy written with microsecond precision.

If output looks garbled, the file may be from a different link-layer type than assumed. Use `-e` to inspect it, and compile filters with `-d -r file`. If timestamps look wrong, check whether the file came from a system with an unsynchronised clock.

## Security considerations

Capture files from other people are untrusted input. tcpdump has had parser vulnerabilities, so use a current version when reading files from unknown sources, and avoid running with unnecessary privileges. Reading a file needs no privilege at all, so there is no reason to use sudo for offline analysis.

The contents may include credentials and personal data. Analyse in a controlled environment, do not copy files to untrusted storage, and delete them after the exercise. If the file is evidence, preserve a read-only original and work on a copy, following the guidance in `09-Digital-Forensics/`.

## Automation example

A Python script can count matching packets in a file using `--count`, then extract a sample for inspection.

```python
import subprocess

path = "scan.pcap"
flt = "tcp[tcpflags] & tcp-syn != 0"
count = subprocess.run(
    ["tcpdump", "--count", "-r", path, "--", flt],
    capture_output=True, text=True, check=True
).stdout.strip()
print("SYN packets:", count)

sample = subprocess.run(
    ["tcpdump", "-n", "-r", path, "-c", "10", "--", flt],
    capture_output=True, text=True, check=True
)
print(sample.stderr)
```

For robust parsing, prefer a library that reads pcap records directly. The next note shows how Bash and Python can be combined with Scapy and dpkt for structured analysis.

## Summary

`-r` reads saved captures without privileges, `-V` reads a list of files, and `--count` counts packets quickly. Filters and display options apply offline, and compiling with `-d -r file` respects the file's link-layer type. Remember that cooked captures lack Ethernet headers and that verbosity cannot recover bytes lost to snap length.

## Correlating captures with application logs

A capture is most useful when it can be placed on the same timeline as other evidence. Epoch timestamps from `-tt` are the simplest bridge, because most application and system logs use the same seconds-since-epoch convention.

```bash
# Produce a timestamped event list from a capture
tcpdump -n -r session.pcap -tt 'tcp[tcpflags] & tcp-syn != 0'
```

Each line begins with an epoch value that can be compared directly with a web server log or an authentication log entry. If the capture came from a different machine, account for clock differences between the hosts; an unsynchronised clock can shift events by seconds or minutes and lead to wrong conclusions.

The `-tttt` format is better for reports because it includes the date. The `-tttt` output also makes captures spanning midnight readable, whereas the default `hh:mm:ss.frac` format repeats after 24 hours.

When precision matters, use `--time-stamp-precision=nano` on read only if the file was captured with nanosecond precision and the displayed extra digits are meaningful. Adding zeros to a microsecond file does not create accuracy.

## Working with multiple and large files

Offline analysis often starts with a collection of rotated files rather than one file. Besides `-V`, shell loops are useful for applying the same check across many files.

```bash
# Count matching packets in every pcap in a directory
for f in captures/*.pcap; do
  printf '%s ' "$f"
  tcpdump --count -r "$f" -- 'tcp port 80'
done
```

For very large files, avoid printing everything. Use `-c` to sample the first packets, `--count` for totals, and narrow filters. Reading a file with `-q` produces short lines that are cheaper to generate and easier to scan.

Splitting a large file by time or by filter is a common preparation step. tcpdump itself does not have a split mode, but you can read with a filter and write a new file.

```bash
# Create a smaller working file containing only DNS
tcpdump -n -r big.pcap -w dns-only.pcap -- 'udp port 53'
```

This new file is independent of the original and can be opened in Wireshark or parsed in Python. Keep the original unchanged so the analysis can be repeated.

## Link types and cooked captures revisited

The link-layer type stored in a pcap file determines which header bytes are present at offset zero. A file captured on Ethernet starts with an Ethernet header. A file captured on `any` starts with a Linux cooked header. A file captured on Wi-Fi in monitor mode may start with a radiotap header followed by 802.11 fields.

Filters that reference `ether` fields assume an Ethernet link type. Applying them to a cooked file produces no matches, not an error. The fix is to use IP-level filters or to recapture on a real interface.

```bash
# Identify the link type by inspecting output with -e
tcpdump -n -e -r mystery.pcap -c 3

# Compile a filter using the file's own link type
tcpdump -d -r mystery.pcap -- 'ip host 192.168.56.10'
```

When a file originates from an unfamiliar tool, spend a moment checking its link type before writing filters. This small step prevents hours of confusion.

## Building a repeatable offline workflow

Offline analysis is most effective when the steps are the same every time. A repeatable workflow for a new capture file is to establish its size, inspect a sample, apply the question-specific filter, and then hand off to a deeper tool if needed.

```bash
# 1. Establish size
tcpdump --count -r new.pcap

# 2. Inspect a sample with link-layer detail
tcpdump -n -e -r new.pcap -c 5

# 3. Apply the question-specific filter
tcpdump -n -r new.pcap -vv 'tcp port 443' -c 50

# 4. Save a narrowed working copy
tcpdump -n -r new.pcap -w narrowed.pcap 'host 192.168.56.10'
```

Each step produces something that can be recorded: a count, a sample, a filtered view, and a smaller file. This makes the analysis reproducible and lets a second person follow the same path.

## Reading files produced by other tools

Captures from Wireshark, Suricata, or a Python script using Scapy are usually readable with tcpdump, provided the link-layer type is one libpcap understands. The file may contain pcapng metadata or multiple interfaces, which tcpdump handles to varying degrees depending on the version.

```bash
# Check whether an unfamiliar file is readable
tcpdump -n -r unfamiliar.pcapng -c 3
```

If reading fails, check that the file is not compressed and that it is a capture rather than a text log. A file produced by `tcpdump -w` and one produced by `scapy wrpcap` should both open without special options.

## A note on file integrity

A capture file is a sequence of records, and a partially written file may still be readable up to the last complete record. If a reader stops early or reports a truncated file, check how the capture ended. A process killed with SIGKILL is the usual cause. When integrity matters, let the capture finish with `-c` or terminate it with SIGINT so the final summary is printed and buffers are flushed.

## References

- [tcpdump(1) manual page](https://www.tcpdump.org/manpages/tcpdump.1.html) — tcpdump and libpcap developers, version 5.0.0-PRE-GIT manual page, updated 20 November 2026. Accessed 2026-11-25.
- [pcap-savefile(5) manual page](https://www.tcpdump.org/manpages/pcap-savefile.5.html) — tcpdump and libpcap developers, current. Accessed 2026-11-25.
- [Wireshark pcapng documentation](https://www.wireshark.org/docs/wsug_html_chunked/ChIOFileSection.html) — Wireshark developers, version 4.x. Accessed 2026-11-25.
- [Scapy documentation](https://scapy.readthedocs.io/en/latest/) — Scapy project, current. Accessed 2026-11-25.
- [dpkt documentation](https://dpkt.readthedocs.io/en/latest/) — dpkt project, current. Accessed 2026-11-25.
- [Ubuntu tcpdump package documentation](https://packages.ubuntu.com/noble/tcpdump) — Ubuntu, 24.04 LTS. Accessed 2026-11-25.
