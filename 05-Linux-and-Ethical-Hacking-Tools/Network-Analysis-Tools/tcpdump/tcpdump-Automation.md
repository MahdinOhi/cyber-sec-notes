---
title: Automating tcpdump
aliases:
  - tcpdump Bash Scripts
  - Python tcpdump Automation
  - Parsing PCAP with Scapy
tags:
  - linux
  - tcpdump
  - automation
  - python
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Automating tcpdump

> [!info]+ Key idea
>
> Reliable automation treats tcpdump as a bounded data producer: give it `-c`, `-w`, and a verified filter, then hand the resulting file to a parser such as Scapy or dpkt. Python's `subprocess` avoids shell quoting problems, while Bash is convenient for simple wrappers and scheduled collection.

## Why automate packet capture

Manual captures are fine for exploration, but many tasks are repetitive. You may want to collect a short sample every hour, watch a lab target for a specific protocol, or extract a summary of a saved capture for a report. Automation makes these tasks consistent and repeatable, and it records exactly which command produced which file.

A good automation design has four properties. It is bounded, so it cannot fill a disk or run forever. It is deterministic, so the same input produces the same output. It is safe, so it does not grant more privilege than needed. It is verifiable, so failures are reported rather than silently ignored.

> [!warning]+ Authorized lab only
>
> All examples here assume a lab interface such as eth1 on a host-only network and traffic you are authorized to observe. Use dummy credentials, protect capture files, and delete them after analysis. Do not point automated captures at networks you do not own.

## The shape of a safe capture command

A safe command includes an explicit interface, numeric output, a compiled filter, a packet limit, and a savefile in a writable directory.

```bash
tcpdump -d -i eth1 -- 'host 192.168.56.10 and tcp port 80'
sudo tcpdump -i eth1 -n -Z "$USER" -c 200 \
  -w "$HOME/lab-captures/sample.pcap" \
  -- 'host 192.168.56.10 and tcp port 80'
```

Each element has a purpose. `-i` removes dependence on interface guessing. `-n` avoids name resolution. `-d` validates the filter before the run. `-Z` drops privileges after the device opens. `-c` bounds the capture. `-w` preserves raw bytes for later parsing. The `--` delimiter and quotes protect the expression from the shell.

## Bash wrapper with validation and logging

A reusable Bash wrapper can accept a filter and a filename, validate the filter, run the capture, and write a log of what happened.

```bash
#!/bin/bash
# capture-wrapper.sh: bounded, logged lab capture
set -euo pipefail

IFACE="eth1"
OUTDIR="$HOME/lab-captures"
COUNT="${COUNT:-200}"
FILTER="${1:?usage: capture-wrapper.sh '<filter>'}"

mkdir -p "$OUTDIR"
OUT="$OUTDIR/capture-$(date +%Y%m%d-%H%M%S).pcap"
LOG="$OUTDIR/capture-$(date +%Y%m%d-%H%M%S).log"

echo "filter: $FILTER" > "$LOG"
echo "interface: $IFACE" >> "$LOG"
tcpdump -d -i "$IFACE" -- "$FILTER" >> "$LOG" 2>&1

sudo tcpdump -i "$IFACE" -n -Z "$USER" -c "$COUNT" -w "$OUT" \
  -- "$FILTER" >> "$LOG" 2>&1

tcpdump --count -r "$OUT" >> "$LOG" 2>&1
echo "saved $OUT, log at $LOG"
```

The script stores the compiled BPF program in the log, which is useful evidence of exactly what was captured. It uses `--count` after the run to record a packet total. The `set -euo pipefail` line makes the script fail on errors and undefined variables rather than continuing silently.

## Streaming text with -l

When you want to process printed output line by line as it arrives, use `-l` for line buffering. Without it, output to a pipe is buffered and a consumer may see nothing until the buffer fills.

```bash
# Count packets by protocol as they arrive
sudo tcpdump -i eth1 -n -l -c 100 | \
  awk '{print $2}' | sort | uniq -c | sort -nr
```

```bash
# Watch output live while also saving it
sudo tcpdump -i eth1 -n -l -c 100 | tee live-output.txt
```

The `awk` example assumes the protocol token is the second field, which is true for typical default output but not for every option combination. Verify against your version. For structured work, parsing a pcap file with a library is more reliable than parsing text.

## Scheduling with cron or a systemd timer

A scheduled capture must be bounded, or it will accumulate files without limit. A cron entry can run the wrapper once an hour with a fixed packet count.

```cron
# m h dom mon dow command
0 * * * * /home/lab/bin/capture-wrapper.sh 'icmp and host 192.168.56.10' >/dev/null 2>&1
```

The cron environment has a minimal PATH, so use absolute paths in the script and in the cron entry. Sudo from cron requires passwordless configuration for the specific command, which should be narrow and removed after the exercise.

A systemd timer is a more modern alternative and gives better logging through the journal. A minimal service unit runs the wrapper, and a timer unit triggers it hourly.

```ini
[Unit]
Description=Lab packet sample capture

[Service]
Type=oneshot
ExecStart=/home/lab/bin/capture-wrapper.sh icmp
```

```ini
[Unit]
Description=Run lab capture hourly

[Timer]
OnCalendar=hourly
Persistent=true

[Install]
WantedBy=timers.target
```

These unit files are illustrative and assume the script is executable and the service account has the necessary privileges. Verify with `systemctl status` after enabling.

## Python with subprocess

Python's `subprocess` is the cleanest way to invoke tcpdump because arguments are passed as a list and no shell is involved. That eliminates quoting problems with filters containing parentheses, ampersands, or brackets.

```python
import subprocess

iface = "eth1"
flt = "tcp[tcpflags] & tcp-syn != 0"
cmd = ["sudo", "tcpdump", "-i", iface, "-n", "-c", "100",
       "-w", "syns.pcap", "--", flt]

preflight = subprocess.run(
    ["tcpdump", "-d", "-i", iface, "--", flt],
    capture_output=True, text=True, check=True
)
print(preflight.stdout)

result = subprocess.run(cmd, capture_output=True, text=True,
                        check=True, timeout=90)
print(result.stderr)
```

The `check=True` argument raises an exception on failure, and `timeout` protects against a quiet network that never reaches the packet count. The summary appears in stderr, so that is the stream to inspect for drop counts.

When the capture must run for a fixed wall-clock time rather than a packet count, launch it with `Popen` and stop it with SIGINT so that files are flushed cleanly.

```python
import signal
import subprocess
import time

cmd = ["sudo", "tcpdump", "-i", "eth1", "-n", "-w", "timed.pcap",
       "--", "host 192.168.56.10"]
proc = subprocess.Popen(cmd)
time.sleep(30)
proc.send_signal(signal.SIGINT)
proc.wait(timeout=30)
print("exit status:", proc.returncode)
```

Using SIGKILL here would risk leaving an incomplete file. SIGINT lets tcpdump print its summary and close the savefile.

## Parsing with Scapy

Scapy is a Python library for constructing, sending, and reading packets. Installation is straightforward in a lab environment.

```bash
python3 -m pip install scapy
```

The following script reads a pcap file and prints a simple summary of the TCP source addresses and destination ports.

```python
from collections import Counter
from scapy.all import rdpcap, IP, TCP

packets = rdpcap("sample.pcap")
sources = Counter()
ports = Counter()
for pkt in packets:
    if IP in pkt:
        sources[pkt[IP].src] += 1
        if TCP in pkt:
            ports[pkt[TCP].dport] += 1

print("top sources:")
for addr, count in sources.most_common(5):
    print(" ", addr, count)
print("top destination ports:")
for port, count in ports.most_common(5):
    print(" ", port, count)
```

The script checks for the presence of layers before accessing them, because a capture may contain ARP frames or other packets without an IP layer. It uses counters to avoid storing every packet. Scapy also supports BPF filters directly when reading, which is useful for consistency.

```python
from scapy.all import rdpcap

syns = rdpcap("sample.pcap", "tcp[tcpflags] & tcp-syn != 0")
print("SYN packets:", len(syns))
```

This second example applies the same filter language learned for tcpdump, demonstrating that the skill transfers across tools.

## Parsing with dpkt

dpkt is a lighter library focused on encoding and decoding packet formats. It is fast and gives direct access to parsed fields.

```bash
python3 -m pip install dpkt
```

The following script counts protocols and reports captured versus original lengths, which is useful for checking truncation.

```python
import dpkt
from collections import Counter

protocols = Counter()
truncated = 0
with open("sample.pcap", "rb") as fh:
    reader = dpkt.pcap.Reader(fh)
    for timestamp, buf in reader:
        try:
            eth = dpkt.ethernet.Ethernet(buf)
        except dpkt.dpkt.NeedData:
            continue
        if isinstance(eth.data, dpkt.ip.IP):
            protocols[eth.data.p] += 1
        if len(buf) < 1500:
            truncated += 1

print("protocol numbers:", dict(protocols))
print("packets under 1500 bytes:", truncated)
```

dpkt exposes numeric protocol values, so a protocol number of 6 means TCP and 17 means UDP. The reader yields a timestamp and a raw buffer for each record. The `NeedData` exception handles incomplete records gracefully. This example does not resolve VLAN or cooked headers; for captures made on `any`, use the appropriate dpkt link type or prefer Scapy, which handles more link layers automatically.

## Combining capture and parsing in one script

A complete automation can capture a bounded file and immediately parse it, producing a report.

```python
import subprocess
from collections import Counter
from scapy.all import rdpcap, IP, TCP, UDP

flt = "host 192.168.56.10 and (tcp or udp)"
subprocess.run(["sudo", "tcpdump", "-i", "eth1", "-n", "-c", "200",
                "-w", "combined.pcap", "--", flt], check=True, timeout=90)

packets = rdpcap("combined.pcap")
counts = Counter()
for pkt in packets:
    if TCP in pkt:
        counts["tcp"] += 1
    elif UDP in pkt:
        counts["udp"] += 1
    else:
        counts["other"] += 1
print(dict(counts))
```

This is the core pattern for many lab reports: capture once with tcpdump, then analyse with a library that gives structured data rather than fragile text parsing.

## Error handling and verification

Automation should fail loudly. Check the return status of every subprocess call. Verify that the output file exists and is nonempty before parsing it. Parse the drop count from tcpdump's summary and warn if it is nonzero.

```python
import pathlib
import re
import subprocess

out = pathlib.Path("checked.pcap")
proc = subprocess.run(
    ["sudo", "tcpdump", "-i", "eth1", "-n", "-c", "100",
     "-w", str(out), "--", "icmp"],
    capture_output=True, text=True, check=True, timeout=60
)
if not out.exists() or out.stat().st_size == 0:
    raise SystemExit("capture produced no data")
match = re.search(r"(\d+) packets dropped by kernel", proc.stderr)
if match and int(match.group(1)) > 0:
    print("warning: capture reported dropped packets")
```

The exact wording of the summary should be verified on the installed version, since it varies across platforms.

## Security in automation

Automated captures amplify risk because they can run unattended. Bound every capture with `-c` or a timer. Use a dedicated unprivileged account with narrowly scoped privileges. Write to directories that account owns. Avoid embedding real credentials or production hosts in scripts. Protect capture files with appropriate permissions and delete them according to a retention policy.

If a script uses passwordless sudo, restrict it to the exact tcpdump command and remove it after the exercise. Never store passwords in scripts.

## Performance considerations

Parsing a large pcap in Python can be slower than capturing it, which is fine for bounded lab samples but not for continuous high-rate collection. Keep filters narrow, use small snap lengths when payloads are unnecessary, and consider dpkt for speed when Scapy's richer layer handling is not required. For very large captures, process a sample first to estimate runtime.

## Troubleshooting automation

If a scheduled capture never runs, check the cron PATH and the service account privileges. If a script hangs, it probably lacks `-c`; add a timeout. If parsing fails, inspect the file with `tcpdump -r` to confirm it is valid. If output is empty, verify the filter on the remote or local host before scheduling it. If permissions fail, check the `-Z` user and directory ownership.

## Summary

Automate tcpdump as a bounded producer: explicit interface, verified filter, `-c`, `-w`, and privilege dropping. Use Bash for simple wrappers and scheduling, and Python `subprocess` for reliable invocation without shell quoting. Parse resulting files with Scapy or dpkt rather than scraping text, and always verify file existence, packet counts, and drops.

## Producing structured reports

Automation becomes genuinely useful when it produces a report rather than raw text. A simple pattern captures a file, parses it with Scapy, and writes a Markdown summary that can be pasted into a lab notebook.

```python
from collections import Counter
from datetime import datetime, timezone
from scapy.all import rdpcap, IP, TCP, UDP, ICMP

packets = rdpcap("sample.pcap")
protocols = Counter()
sources = Counter()
for pkt in packets:
    if IP in pkt:
        sources[pkt[IP].src] += 1
        if TCP in pkt:
            protocols["tcp"] += 1
        elif UDP in pkt:
            protocols["udp"] += 1
        elif ICMP in pkt:
            protocols["icmp"] += 1
        else:
            protocols["other"] += 1

lines = [
    "# Capture summary",
    "",
    "Generated: " + datetime.now(timezone.utc).isoformat(),
    "",
    "Total packets: " + str(len(packets)),
    "",
    "Protocols: " + ", ".join(f"{k} {v}" for k, v in protocols.most_common()),
    "",
    "Top sources:",
]
lines += [f"- {addr}: {count}" for addr, count in sources.most_common(5)]
open("report.md", "w", encoding="utf-8").write("\n".join(lines) + "\n")
```

The report contains only derived information, not raw payloads, which makes it safer to store and share. Keep the original capture available for verification but avoid attaching full payloads to routine reports.

## Handling multiple captures

A scheduled collector produces a series of files. A second script can process all of them and produce a combined view.

```bash
#!/bin/bash
set -euo pipefail
for f in "$HOME/lab-captures"/*.pcap; do
  echo "=== $f ==="
  tcpdump --count -r "$f"
done
```

```python
import pathlib
from scapy.all import rdpcap, IP

total = 0
for path in sorted(pathlib.Path("lab-captures").glob("*.pcap")):
    packets = rdpcap(str(path))
    ip_count = sum(1 for pkt in packets if IP in pkt)
    total += ip_count
    print(path.name, "ip packets:", ip_count)
print("total ip packets:", total)
```

Using `glob` and sorting makes the output deterministic, which matters when a report is regenerated later.

## Testing automation safely

Before trusting a script, test it against a prepared pcap file rather than live traffic. This validates the parser without requiring privileges or generating network activity.

```bash
# Create a small test capture from a known file
tcpdump -n -r prepared.pcap -c 50 -w test-sample.pcap -- 'icmp'

# Run the parser against the test file
python3 report.py test-sample.pcap
```

Then run the full pipeline once in the lab with a small packet count and confirm that the numbers agree with `tcpdump --count`. If they disagree, the parser is dropping or double-counting records; investigate before scaling up.

A final safety habit is to make every script accept a packet count or a duration argument rather than hard-coding an unbounded capture. This single design choice prevents the most common automation failure: a process that runs forever and fills a disk.

## Keeping automation portable

Scripts that will be reused should avoid hard-coded interface names and paths. Accept them as arguments or environment variables, and validate them before use.

```bash
#!/bin/bash
set -euo pipefail
IFACE="${IFACE:-eth1}"
OUTDIR="${OUTDIR:-$HOME/lab-captures}"
command -v tcpdump >/dev/null || { echo "tcpdump not found"; exit 1; }
tcpdump -D | grep -q "^${IFACE}" || { echo "interface not available"; exit 1; }
mkdir -p "$OUTDIR"
echo "ready to capture on $IFACE into $OUTDIR"
```

This preflight fails early with a clear message instead of producing an empty file. The same principle applies in Python: check that the output directory exists and is writable before launching tcpdump.

## References

- [tcpdump(1) manual page](https://www.tcpdump.org/manpages/tcpdump.1.html) — tcpdump and libpcap developers, version 5.0.0-PRE-GIT manual page, updated 20 November 2026. Accessed 2026-11-25.
- [Python subprocess documentation](https://docs.python.org/3/library/subprocess.html) — Python Software Foundation, version 3.11+. Accessed 2026-11-25.
- [Scapy documentation](https://scapy.readthedocs.io/en/latest/) — Scapy project, current. Accessed 2026-11-25.
- [dpkt documentation](https://dpkt.readthedocs.io/en/latest/) — dpkt project, current. Accessed 2026-11-25.
- [cron(8) and crontab(5) manual pages](https://man7.org/linux/man-pages/man5/crontab.5.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [systemd.timer(5) documentation](https://www.freedesktop.org/software/systemd/man/latest/systemd.timer.html) — systemd project, current. Accessed 2026-11-25.
