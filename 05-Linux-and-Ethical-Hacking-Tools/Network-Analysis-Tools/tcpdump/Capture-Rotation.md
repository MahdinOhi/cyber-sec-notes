---
title: Capture Rotation in tcpdump
aliases:
  - tcpdump -C Option
  - Rotating PCAP Files
  - tcpdump -G and -W
tags:
  - linux
  - tcpdump
  - packet-capture
  - automation
type: command-reference
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Capture Rotation in tcpdump

> [!info]+ Key idea
>
> Rotation splits a long capture into multiple manageable files. `-C` rotates when a file reaches a size limit, `-G` rotates on a time interval, `-W` limits how many files are kept, and `-z` runs a command such as gzip on each closed file. Together they prevent disk exhaustion during long-running captures.

## Why rotation matters

A single capture file grows without bound until the process stops. On a busy link, a few minutes can produce gigabytes of data. Rotation solves two problems: it bounds each file so that tools can open them comfortably, and it enables retention policies where only a fixed number of files are kept.

tcpdump supports two independent rotation triggers. Size-based rotation is controlled by `-C` and checks the file size before writing each packet. Time-based rotation is controlled by `-G` and rotates on a wall-clock interval using a strftime time format in the filename.

```mermaid
flowchart TD
    A["Start capture with -w base.pcap"] --> B{"Before writing a packet"}
    B --> C["Check current file size against -C"]
    C -->|Exceeded| D["Close file and open next numbered file"]
    C -->|Not exceeded| E{"Time-based -G interval elapsed"}
    E -->|Yes| D
    E -->|No| F["Write packet to current file"]
    D --> G{"Run -z postrotate command"}
    G --> H["Continue with new file"]
```

## Size-based rotation with -C

The syntax is `-C file_size`. Before writing a raw packet to a savefile, tcpdump checks whether the current file is larger than file_size. If it is, the current file is closed and a new one is opened.

The default unit is millions of bytes, meaning 1,000,000 bytes rather than 1,048,576 bytes. A suffix of k or K selects KiB, m or M selects MiB, and g or G selects GiB.

```bash
# Rotate when the file exceeds about 10 MB
sudo tcpdump -i eth1 -n -C 10 -w capture.pcap

# Rotate at 100 MiB using an explicit suffix
sudo tcpdump -i eth1 -n -C 100m -w capture.pcap

# Rotate at 1 GiB
sudo tcpdump -i eth1 -n -C 1g -w capture.pcap
```

Files after the first are named with the base name plus a number starting at 1 and increasing. With `-w capture.pcap`, the files become capture.pcap, capture.pcap1, capture.pcap2, and so on. Note that the number is appended without another separator in the common behaviour, so verify the exact naming on your version before writing scripts that depend on it.

No special privilege is needed for rotation itself, but the live capture needs root or CAP_NET_RAW, and the process must be able to write files in the chosen directory after any privilege drop with `-Z`.

## Limiting file count with -W

Used with `-C`, the `-W filecount` option limits the number of files created. When the limit is reached, tcpdump begins overwriting files from the beginning, creating a rotating buffer of capture files. The files are named with enough leading zeros to support the maximum number, so they sort correctly.

```bash
# Keep at most five rotated files, each about 10 MiB
sudo tcpdump -i eth1 -n -C 10 -W 5 -w capture.pcap
```

This is a classic log-rotation pattern. It bounds total disk usage to roughly file_size multiplied by filecount. It also means older data is overwritten, so any analysis must happen before the ring wraps. That is a genuine trade-off: continuous capture with bounded storage necessarily discards history.

> [!warning]+ Rotation overwrites old data
>
> When `-W` is combined with `-C`, the oldest files are reused. If you need to preserve evidence, do not rely on a small rotating set. Increase the count, copy files elsewhere as they close, or use `-z` to move them.

Used with `-G`, `-W` limits the number of rotated files created and tcpdump exits with status 0 when it reaches the limit. This turns `-G -W` into a bounded time-based capture. When both `-C` and `-G` are used, the manual states that `-W` is currently ignored except for its effect on filenames.

## Time-based rotation with -G

The syntax is `-G rotate_seconds`. tcpdump rotates the dump file specified by `-w` every rotate_seconds seconds. The filename given with `-w` should include a time format defined by strftime, such as `%Y%m%d-%H%M%S`.

```bash
# One file per hour, with a timestamp in each filename
sudo tcpdump -i eth1 -n -G 3600 -w 'capture-%Y%m%d-%H%M%S.pcap'
```

If no time format is specified, each new file overwrites the previous one, which is almost never what you want. The manual warns that when a generated filename is not unique, tcpdump overwrites pre-existing data, so a time specification coarser than the capture period is a bad idea.

For example, rotating every 60 seconds with a filename that includes only the hour and minute is fine, but rotating every 60 seconds with a filename that includes only the hour will overwrite within the same hour. Use second-level precision for short intervals.

When `-G` is used with `-C`, filenames take the form of the base name plus a count. This lets you rotate on both triggers, though `-W` then has limited effect as noted above.

## Postrotate commands with -z

The `-z postrotate-command` option runs a command after each rotation. Its syntax is `-z command`, and tcpdump invokes it as `command file`, where file is the savefile just closed. Common uses are gzip and bzip2 compression.

```bash
# Compress each rotated file with gzip
sudo tcpdump -i eth1 -n -C 10 -W 5 -z gzip -w capture.pcap
```

The manual notes several important behaviours. The command runs in parallel with the capture at the lowest priority so that it does not disturb capture performance. The feature requires fork support and is not available on Windows. If a command needs its own flags or arguments, write a small shell script that takes the filename as its only argument and performs the required actions inside.

```bash
#!/bin/bash
# postrotate.sh: compress and move a closed capture file
set -euo pipefail
file="$1"
gzip "$file"
mv "${file}.gz" "$HOME/lab-captures/archive/"
```

```bash
# Use the custom script as the postrotate command
sudo tcpdump -i eth1 -n -C 10 -z /usr/local/bin/postrotate.sh -w capture.pcap
```

A common error is assuming the command receives extra arguments. It receives exactly one, the filename. Another is using a command that modifies the file before tcpdump has fully closed it; tcpdump closes the file first, so this should be safe, but verify with a small test.

## Choosing a rotation strategy

The right strategy depends on the goal. For a short lab capture, no rotation is needed; use `-c`. For a long capture where files must stay small, use `-C` with a size limit. For an unattended sensor where files are collected hourly, use `-G` with a strftime name. For continuous capture with bounded disk, add `-W`. For long retention of compressed evidence, add `-z gzip`.

```mermaid
flowchart TD
    A["What is the capture goal"] --> B{"Short bounded lab run"}
    B -->|Yes| C["Use -c with no rotation"]
    B -->|No| D{"Need small files"}
    D -->|Yes| E["Use -C with a size limit"]
    D -->|No| F{"Need time-based files"}
    F -->|Yes| G["Use -G with strftime name"]
    F -->|No| H["Single file, monitor disk"]
    E --> I{"Bound total disk"}
    I -->|Yes| J["Add -W"]
    I -->|No| K{"Need compression"}
    K -->|Yes| L["Add -z gzip"]
```

## File naming details

With `-C` only, the base name plus an increasing integer is used. With `-G`, the strftime format is expanded at each rotation. With `-W`, leading zeros are added so that files sort correctly, for example capture01, capture02, up to capture10.

tcpdump does not add an extension when writing, and it identifies files by magic number when reading. Adding `.pcap` is still recommended for compatibility with other tools and operating systems.

Verify the actual names produced on your system with a short test using small limits.

```bash
# Quick naming test with tiny files
sudo tcpdump -i eth1 -n -C 1 -W 3 -w naming-test.pcap -c 30
ls -l naming-test*
```

## Retention and cleanup

Rotation manages files but does not decide what to keep. Define a retention policy before starting a long capture. In a lab, a policy might be to keep the most recent five rotated files and delete them at the end of the session. In a production sensor, it might be to compress with `-z` and move files to archival storage.

Whatever the policy, monitor disk usage. Rotation with `-W` bounds usage, but rotation without `-W` does not; it only splits the data. Use `df -h` to check free space during long runs.

```bash
# Check disk usage while a rotated capture runs
df -h "$HOME/lab-captures"
```

## Troubleshooting rotation

If only one file is created, the traffic volume may never reach the `-C` limit, or the capture may have ended early. Lower the limit for a test. If filenames overwrite unexpectedly, the `-G` strftime format is too coarse; include seconds. If files are unreadable after `-z`, check that the compression command succeeded and that you are decompressing before reading.

If a permission error appears after rotation, the `-Z` user may not be able to write new files in the directory. Fix ownership or choose a writable path. If capture performance drops with `-z`, the postrotate command may be too expensive; use a lighter command or a dedicated script that runs asynchronously.

## Security considerations

Rotated files contain the same sensitive payload data as a single file, only split. Compressed files are still sensitive. Store them in protected directories and delete them according to policy. If a postrotate script moves files, ensure the destination is protected and that the script cannot be hijacked by another user; use absolute paths and restrict permissions.

For defenders, rotation patterns in log directories are normal, but an unexpected capture file rotation on a host could indicate unauthorized sniffing. Monitoring file creation in sensitive directories is a complementary detection technique.

## Automation example

A Bash script can start a rotated capture with a fixed retention count and report the resulting files.

```bash
#!/bin/bash
set -euo pipefail
DIR="$HOME/lab-captures/rotated"
mkdir -p "$DIR"
sudo tcpdump -i eth1 -n -C 5 -W 3 -z gzip -w "$DIR/capture.pcap"
```

Because this command runs until interrupted, a script that must finish should add `-c` as well.

```bash
#!/bin/bash
set -euo pipefail
DIR="$HOME/lab-captures/rotated"
mkdir -p "$DIR"
sudo tcpdump -i eth1 -n -C 1 -W 3 -z gzip -c 500 -w "$DIR/capture.pcap"
ls -lh "$DIR"
```

A Python example can launch the capture, wait for a defined period, then terminate it cleanly with SIGINT so that the final file is closed properly.

```python
import signal
import subprocess
import time

cmd = ["sudo", "tcpdump", "-i", "eth1", "-n", "-G", "60",
       "-w", "/home/lab/captures/traffic-%Y%m%d-%H%M%S.pcap"]
proc = subprocess.Popen(cmd)
time.sleep(180)
proc.send_signal(signal.SIGINT)
proc.wait(timeout=30)
print("capture stopped, exit status:", proc.returncode)
```

Use an unprivileged, lab-owned path in practice; the path above is illustrative. Sending SIGINT allows tcpdump to flush and close the current file, unlike SIGKILL.

## Summary

Rotation splits long captures into bounded files. `-C` rotates by size with units of millions of bytes by default, `-G` rotates on a time interval with strftime filenames, `-W` limits file count and may overwrite old files, and `-z` runs a command such as gzip on each closed file. Choose a strategy, verify naming with a short test, and define a retention policy.

## Designing a retention policy

Rotation is a mechanism, not a policy. A policy states how long data is kept, who may access it, and when it is deleted. Without one, rotating captures tend to accumulate until someone runs out of disk space and deletes them arbitrarily.

The first decision is whether the capture is evidence or telemetry. Evidence is collected for a specific purpose and must be preserved intact, usually with a read-only original and a documented chain of custody. Telemetry is collected continuously for operational visibility and is kept only as long as it is useful. Rotation with `-W` overwrites old files, which is appropriate for telemetry and wrong for evidence.

The second decision is the total storage budget. With size-based rotation, the upper bound is approximately the file size multiplied by the file count. A limit of 100 MiB per file and ten files consumes at most about 1 GiB. Verify this with `df -h` during a test run rather than trusting the arithmetic, because filesystem overhead and compression change the result.

The third decision is how files leave the capture host. A postrotate script can compress a file and move it to an archive directory, as shown earlier. For a distributed setup, a scheduled transfer can copy closed files to a central collector. Always transfer only completed files; a file currently being written is incomplete.

```bash
# Illustrative retention layout for a lab sensor
$HOME/lab-captures/
    active/          current rotated files
    archive/         compressed files moved by the postrotate script
    logs/            command logs and compiled filters
```

Document the policy in the lab notes. State the rotation trigger, the file count, the compression method, and the deletion rule. This turns an ad hoc command into a reproducible procedure.

## Compression pipelines and downstream processing

Compression reduces disk usage but changes the workflow. A gzip-compressed pcap cannot be read directly by tcpdump; it must be decompressed first. Use `zcat` or `gzip -dc` when reading an archived file.

```bash
# Read a compressed capture without creating a temporary file
gzip -dc capture.pcap1.gz | tcpdump -n -r - -c 20

# Search compressed files with --count
for f in capture.pcap*.gz; do
  printf '%s ' "$f"
  gzip -dc "$f" | tcpdump --count -r -
done
```

The loop prints a filename and a packet count for each archived file, which is a quick way to verify that rotation and compression produced usable data.

If downstream tools need immediate access, consider a postrotate script that copies rather than compresses, and compress older files on a separate schedule. This adds complexity, so adopt it only when there is a real requirement.

Be careful with compression CPU cost. The manual states that the postrotate command runs at the lowest priority so it does not disturb capture performance. A very expensive compression algorithm can still fall behind on a busy sensor, causing compressed files to lag. Use a fast default level unless storage is extremely constrained.

## Verifying a rotation setup

A rotation configuration should always be tested with small limits before it is trusted. Set `-C` to one megabyte and `-W` to three, generate modest traffic with repeated requests, and observe which files appear.

```bash
sudo tcpdump -i eth1 -n -C 1 -W 3 -c 300 -w verify.pcap
ls -l verify.pcap*
tcpdump --count -r verify.pcap1
```

Check that the expected number of files exists, that each can be read, and that the naming sorts correctly. If `-z` is used, confirm that compressed files decompress cleanly. Only after this test succeeds should you apply the same options to a long-running capture.

## References

- [tcpdump(1) manual page](https://www.tcpdump.org/manpages/tcpdump.1.html) — tcpdump and libpcap developers, version 5.0.0-PRE-GIT manual page, updated 20 November 2026. Accessed 2026-11-25.
- [strftime(3) manual page](https://man7.org/linux/man-pages/man3/strftime.3.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [pcap-savefile(5) manual page](https://www.tcpdump.org/manpages/pcap-savefile.5.html) — tcpdump and libpcap developers, current. Accessed 2026-11-25.
- [Linux signal(7) manual page](https://man7.org/linux/man-pages/man7/signal.7.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Ubuntu tcpdump package documentation](https://packages.ubuntu.com/noble/tcpdump) — Ubuntu, 24.04 LTS. Accessed 2026-11-25.
- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark developers, version 4.x. Accessed 2026-11-25.
