---
title: Wireshark Automation
aliases:
  - Automating Wireshark
  - TShark Automation with Python
tags:
  - wireshark
  - tools
  - automation
  - python
type: tool
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Wireshark Automation

> [!info]+ Key idea
>
> Automation means driving the Wireshark command-line tools from scripts: capture with `dumpcap` or `tshark`, process with TShark filters and field output, and parse CSV or JSON in Python. The graphical application is for exploration; the command-line tools are for repeatable work.

## Introduction

Manual analysis does not scale. When you need to run the same filter across many prepared captures, produce a table of DNS names, or summarise TCP analysis flags for a report, scripts are faster and less error-prone. Wireshark supports this through a family of command-line programs that share the dissection engine.

This note brings together the automation patterns introduced throughout this directory. It assumes Python 3.11 or newer and Wireshark 4.x on Ubuntu 24.04 or Kali Linux 2025.x.

> [!warning]+ Authorized use only
>
> Automate only against prepared captures or interfaces in your own lab. A script can capture far more data than a person would collect by hand, so restrict interfaces, filters, and storage carefully.

## The Automation Toolchain

The Wireshark distribution provides several programs with distinct roles.

- `dumpcap` captures packets with minimal overhead and writes capture files.
- `tshark` captures or reads packets, dissects them, filters them, and emits summaries, field values, structured data, or statistics.
- `capinfos` reports file metadata such as packet count and duration.
- `editcap` selects, splits, converts, and deduplicates packets.
- `mergecap` combines files.
- `text2pcap` converts text hex dumps into capture files.

```mermaid
flowchart TD
    A["Planned lab task"] --> B["dumpcap or tshark capture"]
    B --> C["Capture file in pcapng"]
    C --> D["capinfos validation"]
    D --> E["tshark with -Y filters"]
    E --> F["CSV or JSON output"]
    F --> G["Python parsing and report"]
    C --> H["editcap and mergecap for file prep"]
```

Separating capture from processing is deliberate. Capture happens once and produces an immutable file. Processing can then be repeated with different filters without touching the evidence.

## Capturing in an Automated Pipeline

For a controlled lab capture, use a fixed duration or packet count so the script terminates without external intervention.

```bash
# Capture for ten seconds on loopback with a BPF filter
dumpcap -i lo -a duration:10 -f "tcp port 8000" -w lab-auto.pcapng

# The same through TShark
tshark -i lo -a duration:10 -f "tcp port 8000" -w lab-auto.pcapng -q

# Validate the result
capinfos -c -d lab-auto.pcapng
```

`dumpcap` is preferable when you only need to collect packets because it has no dissection or rendering overhead. TShark is preferable when you also want live statistics or printed output. In both cases use a capture filter to limit volume, and generate the traffic from another process in the lab.

## Choosing an Output Format

Three formats cover most automation needs.

`-T fields` with `-E` options produces compact CSV. It is fastest and best for large files. Use `-E header=y`, `-E separator=,`, `-E quote=d`, and `-e` field names.

`-T json` preserves the nested protocol tree and is convenient when you need fields that may be absent or repeated. It is slower and larger.

`-T ek` emits newline-delimited JSON intended for bulk import into search systems.

Use `-n` to disable name resolution for reproducible values, and `-C` to select a known profile.

```bash
# Fast CSV extraction
tshark -n -r lab-auto.pcapng -T fields -E header=y -E separator=, \
  -e frame.number -e ip.src -e ip.dst -e _ws.col.Protocol

# Structured JSON with raw bytes
tshark -n -r lab-auto.pcapng -T json -x -c 3
```

## Reliable Python Invocation

Always call TShark with a list of arguments rather than building a shell string. This avoids quoting problems and prevents a field name containing shell metacharacters from changing the command.

```python
"""A small wrapper that runs TShark and returns parsed CSV rows."""
import csv
import io
import subprocess


def tshark_rows(arguments, fields):
    command = ["tshark", "-n"] + arguments + [
        "-T", "fields", "-E", "header=y", "-E", "separator=,", "-E", "quote=d"
    ]
    for field in fields:
        command += ["-e", field]
    result = subprocess.run(
        command, capture_output=True, text=True, check=True
    )
    return list(csv.DictReader(io.StringIO(result.stdout)))


rows = tshark_rows(
    ["-r", "lab-auto.pcapng", "-Y", "tcp"],
    ["frame.number", "ip.src", "ip.dst", "tcp.srcport"],
)
print(f"read {len(rows)} TCP packets")
```

`check=True` turns a non-zero exit status into an exception, which prevents a failed command from being mistaken for an empty result. The wrapper centralises the output options so every script in a project produces the same CSV style.

## Parsing JSON Reliably

TShark JSON nests fields under `_source` and `layers`. Fields can be absent, and fields that occur more than once may be returned as a list. A robust parser handles both cases.

```python
"""Normalise a TShark field that may occur once or many times."""
import json
import subprocess


def values(entry, key):
    value = entry.get(key)
    if value is None:
        return []
    return value if isinstance(value, list) else [value]


command = [
    "tshark", "-n", "-r", "lab-auto.pcapng", "-T", "json", "-Y", "dns"
]
result = subprocess.run(command, capture_output=True, text=True, check=True)
packets = json.loads(result.stdout)

for packet in packets:
    layers = packet["_source"]["layers"]
    names = values(layers.get("dns", {}), "dns.qry.name")
    for name in names:
        print(name)
```

This pattern avoids the common bug of treating a list as a string. It applies to DNS names, IP addresses in namespaces, and repeated expert fields.

## A Complete DNS Reporting Pipeline

The following script combines validation, extraction, CSV parsing, and a written report from one prepared capture.

```python
"""Build a simple DNS report from a prepared lab capture."""
import csv
import io
import subprocess
from collections import Counter

CAPTURE = "lab-dns.pcapng"
REPORT = "lab-dns-report.txt"

metadata = subprocess.run(
    ["capinfos", "-c", CAPTURE], capture_output=True, text=True, check=True
)

result = subprocess.run(
    [
        "tshark", "-n", "-r", CAPTURE,
        "-Y", "dns.flags.response == 0",
        "-T", "fields", "-E", "header=y", "-E", "separator=,",
        "-e", "frame.number", "-e", "dns.qry.name", "-e", "dns.qry.type",
    ],
    capture_output=True, text=True, check=True,
)
rows = list(csv.DictReader(io.StringIO(result.stdout)))
counts = Counter(row["dns.qry.name"] for row in rows)

with open(REPORT, "w", encoding="utf-8") as handle:
    handle.write("DNS lab report\n")
    handle.write(metadata.stdout.strip() + "\n")
    handle.write(f"queries: {len(rows)}\n")
    for name, count in counts.most_common():
        handle.write(f"{name}: {count}\n")

print(f"wrote {REPORT}")
```

The script writes a text report rather than printing everything to the terminal. In a larger project you would add exception handling around each subprocess call and log failures with the command that caused them.

## Scheduling and Repeated Runs

A lab automation task may run on a schedule. Keep these rules:

- Use absolute paths for capture files and output directories.
- Write to a new filename each run, including a timestamp, rather than overwriting evidence.
- Lock the interface or check that no other capture is running.
- Limit duration and size with `-a` to prevent uncontrolled growth.
- Log the Wireshark version and the exact commands used.

```bash
# Example of a timestamped output name in Bash
STAMP=$(date +%Y%m%d-%H%M%S)
dumpcap -i enp0s8 -a duration:30 -f "net 192.168.56.0/24" \
  -w "lab-${STAMP}.pcapng"
```

The filter restricts capture to the lab subnet. In PowerShell the timestamp syntax differs, so adapt the command to the host shell.

## Error Handling and Verification

A script should verify that a capture exists and contains packets before analysis.

```python
"""Validate a capture before running analysis commands."""
import os
import subprocess

CAPTURE = "lab-auto.pcapng"

if not os.path.isfile(CAPTURE) or os.path.getsize(CAPTURE) == 0:
    raise SystemExit("capture file is missing or empty")

result = subprocess.run(
    ["capinfos", "-c", CAPTURE], capture_output=True, text=True, check=True
)
print(result.stdout.strip())
```

Checking both existence and size catches a failed capture that left an empty file. `capinfos` then confirms the packet count.

Common automation failures include an unknown field name after an upgrade, a profile difference between runs, a display filter that returns nothing, and insufficient permissions for live capture. Record standard error from every TShark call; it often contains the exact reason.

## Performance Considerations

Capture filters reduce work more effectively than display filters, so put volume reduction at the capture stage when you know what you need. When processing large files, prefer `-T fields` over JSON, avoid `-V`, and use `-n` to skip lookups. Use two-pass analysis only when forward-looking fields are required. Slice large files with `editcap` before detailed work.

For continuous collection, `dumpcap` with a ring buffer is appropriate.

```bash
dumpcap -i enp0s8 -b filesize:1000 -b files:5 -w lab-ring.pcapng
```

This creates a rotating set of five files of roughly one megabyte each. It is confined to the lab interface and should never be left running unattended without a clear retention plan.

## Security and Privacy in Automation

Automation can collect far more sensitive data than intended. Apply the following controls in every script:

- Restrict capture filters to lab addresses and ports.
- Disable name resolution with `-n` to avoid leaking queried addresses.
- Store captures in a protected directory and set a retention period.
- Avoid exporting reassembled streams unless the content is needed.
- Never include real credentials in generated traffic or reports.
- Keep Wireshark updated because dissectors parse untrusted bytes.

> [!note]+ Audit trail
>
> Write the version, interface, capture filter, display filter, and output filenames into the report. A result without its command line is hard to reproduce and weak as evidence.

## Prepared PCAP Exercise

Use prepared captures `lab-auto-dns.pcapng` and `lab-auto-http.pcapng`, or generate them locally with a lab resolver and web server.

1. Validate both files with `capinfos`.
2. Write a Python function that runs TShark with a given display filter and returns CSV rows using the wrapper shown above.
3. Extract all DNS queries and count them by name.
4. Extract all HTTP methods and status codes and count them.
5. Write a combined report with file metadata, counts, and the exact filters used.
6. Rerun the script with `-n` removed and compare the output values.
7. Explain which step would be affected if a field were renamed in a future Wireshark version.

```mermaid
flowchart TD
    A["Prepared captures"] --> B["Validate with capinfos"]
    B --> C["Run TShark CSV extraction"]
    C --> D["Parse and count in Python"]
    D --> E["Write report with commands and versions"]
    E --> F["Rerun without -n and compare"]
```

## Summary

Automation separates capture from processing: collect once with `dumpcap` or TShark, validate with `capinfos`, process with TShark filters and field output, and parse CSV or JSON in Python. Use argument lists, `check=True`, name-resolution flags, and explicit profiles for reproducibility. Keep all collection inside an authorized lab and protect the resulting files.

## Worked Example: A Repeatable TCP Health Check

A lab instructor wants one command that reports TCP analysis flags across a set of prepared captures. Build it in stages.

First, define the fields of interest: `tcp.analysis.retransmission`, `tcp.analysis.duplicate_ack`, `tcp.analysis.zero_window`, and `tcp.analysis.out_of_order`. Use TShark JSON once per file and count field presence.

```python
"""Count TCP analysis flags across several prepared captures."""
import json
import subprocess

CAPTURES = ["lab-session-1.pcapng", "lab-session-2.pcapng"]
FLAGS = [
    "tcp.analysis.retransmission",
    "tcp.analysis.duplicate_ack",
    "tcp.analysis.zero_window",
    "tcp.analysis.out_of_order",
]

for capture in CAPTURES:
    result = subprocess.run(
        ["tshark", "-n", "-r", capture, "-T", "json"],
        capture_output=True, text=True, check=True,
    )
    packets = json.loads(result.stdout)
    totals = {flag: 0 for flag in FLAGS}
    for packet in packets:
        tcp = packet["_source"]["layers"].get("tcp", {})
        for flag in FLAGS:
            if flag in tcp:
                totals[flag] += 1
    print(capture, totals)
```

The script is deterministic because it uses `-n` and reads fixed files. It produces a dictionary per capture, which can be written to JSON or a CSV row.

Second, add validation. Before the analysis loop, run `capinfos -c` on each file and skip any with zero packets, recording the reason. Third, add error handling: catch `subprocess.CalledProcessError`, print the command that failed, and continue with the next file so one bad capture does not stop the batch.

Fourth, write a small manifest beside the results with the Wireshark version, the field list, and the exact filters. This is the difference between a script that produces numbers and a reproducible analysis process.

## Handling Large Batches

When many files must be processed, keep memory bounded. Reading all JSON for a large file into a list can exhaust memory. Use `-T fields` with a small set of fields, or process files one at a time and discard results after aggregating.

For a long capture, take a slice with `editcap` before detailed analysis. For a live source, use a ring buffer with `dumpcap -b` so disk use stays bounded. Set the retention period explicitly and delete old files.

Parallel processing is possible but requires care. Each TShark invocation should write to a distinct output file, and interface-based captures must not compete for the same adapter. On a modest lab machine, sequential processing is usually fast enough for teaching-size captures.

## Testing Automation

Test scripts against a small prepared capture with known content before running them on a larger set. Verify three things: the packet count from `capinfos` matches the number of parsed rows, the field values match what the GUI shows for a sample packet, and the script behaves correctly when a filter matches nothing.

Add a self-check for every non-trivial parser. For example, if a script extracts DNS query names, assert that the number of extracted names equals the number of query packets reported by a separate TShark count. A mismatch indicates a parsing bug or a version change in field names.

Record output from a known-good run. When Wireshark is upgraded, rerun the same script against the same file and compare. Differences usually point to renamed fields or changed statistics options, both of which are called out in [[TShark]].

## Common Mistakes

Building commands by string concatenation with user input is the first mistake. Use argument lists so a value containing spaces or quotes cannot change the command.

Ignoring standard error is the second. TShark often prints the exact reason for a failure there. Capture it and include it in logs.

Assuming a field always exists is the third. Use `get` and normalise lists, as shown earlier.

Finally, running automation without an authorized scope is the most serious mistake. Restrict filters to lab addresses, disable name resolution, and keep captures in a protected directory.

## Further Practice

Use prepared captures `lab-auto-dns.pcapng` and `lab-auto-http.pcapng` for these exercises.

1. Write a function that returns CSV rows for any display filter and field list, using the wrapper shown earlier. Verify it against a TShark command typed directly.
2. Add a validation step that runs `capinfos -c` and refuses to analyse a file with zero packets. Test it with an empty prepared file.
3. Produce a report file that contains the version string, the profile name, the filters used, and one summary table. Rerun the script and confirm the report is byte-for-byte identical.

Identical reruns are the sign of a reproducible automation pipeline. If output drifts, compare versions and field names first.

## Version and Compatibility Notes

Field names, statistics options, and JSON structure are the parts most likely to change between Wireshark releases. Pin the version in a project file, and when upgrading, rerun a known-good script against a known-good capture and diff the output.

Python's `subprocess` interface is stable, but remember that TShark writes progress information to standard error during live capture. Use `-Q` when you want minimal noise and capture standard error for logging rather than discarding it.

Argument lists are safer than shell strings for every operating system. If a script must run on both Linux and Windows, avoid shell-specific syntax and let TShark handle file paths.

## References

- [tshark(1) manual page](https://www.wireshark.org/docs/man-pages/tshark.html) — Wireshark Foundation, current. Accessed 2026-11-25.
- [dumpcap(1) manual page](https://www.wireshark.org/docs/man-pages/dumpcap.html) — Wireshark Foundation, current. Accessed 2026-11-25.
- [capinfos(1) manual page](https://www.wireshark.org/docs/man-pages/capinfos.html) — Wireshark Foundation, current. Accessed 2026-11-25.
- [editcap(1) manual page](https://www.wireshark.org/docs/man-pages/editcap.html) — Wireshark Foundation, current. Accessed 2026-11-25.
- [Wireshark User's Guide, Related Command Line Tools](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark Foundation, online edition 5.1.0, Wireshark 4.x assumed. Accessed 2026-11-25.
- [Display Filter Reference](https://www.wireshark.org/docs/dfref/) — Wireshark Foundation, current. Accessed 2026-11-25.
- [Python subprocess documentation](https://docs.python.org/3/library/subprocess.html) — Python Software Foundation, current. Accessed 2026-11-25.
