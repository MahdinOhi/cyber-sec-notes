---
title: Saving Captures with tcpdump
aliases:
  - tcpdump -w Option
  - Writing PCAP Files
  - tcpdump Privilege Dropping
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

# Saving Captures with tcpdump

> [!info]+ Key idea
>
> The `-w` option writes raw packets to a savefile instead of printing them, preserving bytes for later analysis. Output is buffered unless `-U` is used, and `-Z` makes tcpdump drop root privileges after opening the capture device. The file uses a magic-number-based format, so the extension is a convention rather than a requirement.

## The -w option

The syntax of `-w` is `-w file`. It writes raw packets to the named file rather than parsing and printing them. The file can later be read with `-r`, by Wireshark, or by many other tools. If the file name is a single dash, tcpdump writes to standard output.

```bash
# Save all traffic on port 8080 to a file
sudo tcpdump -i eth1 -n -w session.pcap 'port 8080'

# Add -v to get a once-per-second count on stderr
sudo tcpdump -i eth1 -n -v -w session.pcap 'port 8080'

# Write to standard output for piping
sudo tcpdump -i eth1 -n -w - 'icmp' | gzip > icmp.pcap.gz
```

The privilege requirement is the same as for any live capture: opening the interface needs root or CAP_NET_RAW on Linux. After the device is open, privilege dropping may occur, as explained later. Output to the terminal is normally just the final summary, because the packets go into the file. With `-v`, a one-per-second count is written to standard error.

Common errors include a path that cannot be written, a full disk, and an unwritable directory after privileges are dropped. Verification is to check that the file exists, has nonzero size, and can be read back with `tcpdump -r`.

> [!warning]+ A runaway capture can fill a disk
>
> Without `-c` or a rotation strategy, `-w` writes until interrupted. On a busy link this can consume enormous disk space quickly. Use `-c` to bound the packet count or the rotation options described in Capture-Rotation.

## The savefile format

tcpdump writes the pcap savefile format by default. A file begins with a global header containing a magic number, version fields, a time zone offset, a timestamp accuracy field, the snap length, and the link-layer type. Each packet is then stored with a record header containing a timestamp, the captured length, and the original length, followed by the captured bytes.

The magic number identifies the file format and byte order. A nanosecond-precision capture uses a different magic number from a microsecond-precision one, which is why not all readers accept nanosecond files. tcpdump itself does not inspect the file extension when reading and does not add one when writing; it relies on the magic number.

```text
Illustrative field list from the documented format, not a file dump:

global header: magic, version_major, version_minor, thiszone,
               sigfigs, snaplen, network
per packet:    ts_sec, ts_usec or ts_nsec, incl_len, orig_len, packet data
```

The commonly used extension is `.pcap`, with `.cap` and `.dmp` also seen. The IANA has registered the MIME type application/vnd.tcpdump.pcap for these files. Adding `.pcap` is recommended because operating systems and applications often use the extension, even though tcpdump does not care.

The relationship between captured length and original length is central. The captured length is limited by the snap length set with `-s`. The original length is what was on the wire. See Snap-Length for the trade-offs.

## Buffering, -U, and -l

By default, output written to a file or pipe is buffered. That means a program reading the file or pipe may not see packets for an arbitrary time after they are received. This matters when you pipe tcpdump into a live analyser or write to a named pipe.

The `-U` option, long form `--packet-buffered`, changes this. When `-w` is specified, it causes each saved packet to be written to the output file as soon as it is saved. When `-w` is absent and output is printed, it makes printed output packet-buffered rather than line-buffered. On Windows, its behaviour overlaps with `-l`.

```bash
# Flush each packet to the file immediately
sudo tcpdump -i eth1 -n -U -w live.pcap

# Line-buffer printed output for a pipeline
sudo tcpdump -i eth1 -n -l | tee output.txt

# Packet-buffer printed output
sudo tcpdump -i eth1 -n -U | some-consumer
```

The `-l` option makes standard output line buffered, which is useful when piping printed output into `tee` or `tail -f`. The manual notes that on Windows, line buffered means unbuffered, so each character is written individually.

No special privilege is needed for buffering flags beyond that for the capture. Verification is to run tcpdump into a pipe with a consumer that timestamps its input and confirm that data arrives promptly. Many users report "missing" output that is actually sitting in a buffer; `-l` or `-U` is the fix.

## Privilege dropping with -Z

The `-Z user` option, long form `--relinquish-privileges=user`, changes the user ID to the specified user and the group ID to that user's primary group. The switch happens after the capture device or input file is opened, but before any output savefile is opened. If tcpdump is not running as root, the option has no effect.

```bash
# Drop to an unprivileged account after opening the interface
sudo tcpdump -i eth1 -n -Z nobody -w capture.pcap -c 100

# Explicitly use the dedicated tcpdump account where it exists
sudo tcpdump -i eth1 -n -Z tcpdump -w capture.pcap -c 100
```

The effect is a smaller privileged code path. Opening a raw capture socket needs privileges, but parsing arbitrary packets from the network does not. Dropping privileges limits the damage if a parser bug is triggered by a malicious packet.

> [!important]+ Dropping privileges can break file writing
>
> Because the switch happens before output files are opened, the target user must be able to write the savefile. If you run `sudo tcpdump -Z nobody -w /root/capture.pcap`, the open may fail after privileges are dropped. Write to a directory the target user can access, such as a dedicated lab directory with suitable ownership.

The manual notes that this behaviour can be enabled by default at compile time. Many Debian-derived distributions build tcpdump to drop to an unprivileged `tcpdump` account automatically. Check the local build with `tcpdump --version` or by observing file ownership during a capture. Do not assume the default; state the behaviour you actually verified.

Common errors include permission denied when opening the savefile, and confusion when a capture appears to start but writes nothing. Verification is to inspect the ownership of the resulting file and to check whether the process's user changed, for example with `ps -o user= -C tcpdump` during a long capture.

## Reading and writing at the same time

The `--print` option prints parsed packet output even when raw packets are being saved to a file with `-w`. This is useful when you want both a human-readable live view and a saved file.

```bash
# Save raw packets and also print them
sudo tcpdump -i eth1 -n --print -w both.pcap -c 50
```

The `--print-sampling=nth` option prints every nth packet and enables `--print`. It also enables `-S`, because relative TCP sequence numbers cannot be tracked for packets that are not printed. These options are mainly used when you want a sampled live view without the cost of parsing every packet for display.

## Rotation and post-processing

Saving a single file is only one pattern. The `-C` option limits file size, `-W` limits the number of files, `-G` rotates on a time interval, and `-z` runs a command on each closed file, such as gzip. These are covered fully in Capture-Rotation. This note focuses on `-w` itself and the privilege and buffering behaviour around it.

## A practical saving workflow

A careful workflow combines a narrow filter, a bounded count, a verified filter, and a checked result.

```bash
# 1. Compile the filter first
tcpdump -d -i eth1 -- 'tcp port 80 and host 192.168.56.10'

# 2. Capture a bounded number of packets into a lab directory
mkdir -p "$HOME/lab-captures"
sudo tcpdump -i eth1 -n -Z "$USER" -w "$HOME/lab-captures/web.pcap" \
     -c 200 -- 'tcp port 80 and host 192.168.56.10'

# 3. Verify the file by reading it back
tcpdump -n -r "$HOME/lab-captures/web.pcap" -c 5
ls -l "$HOME/lab-captures/web.pcap"
```

Using `-Z "$USER"` is safer than `nobody` because the invoking lab user usually owns the destination directory. Verify that the account name is valid on your system.

## Troubleshooting saving

If the file is empty, check that packets were actually captured by running without `-w`, that the filter is not too narrow, and that the process was allowed to write the file after privilege dropping. If output seems delayed, add `-U`. If a reader refuses the file, check whether it was written with nanosecond precision and whether the reader supports that magic number. If the disk fills, stop the capture and adopt `-c` or rotation.

A subtle error is writing to a path that exists but is owned by root while running with `-Z`. The fix is to choose a writable directory or omit `-Z` in a controlled lab where root ownership is acceptable.

## Security considerations

A savefile is a complete record of everything captured, including clear-text credentials. Treat it as sensitive evidence. Store it in a protected directory, avoid copying it to shared storage, and delete it when the exercise is complete. If the capture is part of an investigation, follow the evidence-handling guidance in `09-Digital-Forensics/`.

Privilege dropping is a genuine security control. Prefer to use it where possible. Keep tcpdump updated because packet parsers have had vulnerabilities historically, and a smaller privileged surface reduces risk.

## Automation example

A Bash wrapper can create a timestamped file in a writable directory, compile the filter, capture with privilege dropping, and verify the result.

```bash
#!/bin/bash
set -euo pipefail
DIR="$HOME/lab-captures"
mkdir -p "$DIR"
OUT="$DIR/capture-$(date +%Y%m%d-%H%M%S).pcap"
FILTER='host 192.168.56.10 and tcp port 80'
tcpdump -d -i eth1 -- "$FILTER" >/dev/null
sudo tcpdump -i eth1 -n -Z "$USER" -c 200 -w "$OUT" -- "$FILTER"
tcpdump -n -r "$OUT" -c 3
```

The Python version uses `subprocess` and checks that the output file has nonzero size before reporting success.

```python
import subprocess
import pathlib
import datetime

out = pathlib.Path.home() / "lab-captures" / (
    "capture-" + datetime.datetime.now().strftime("%Y%m%d-%H%M%S") + ".pcap")
out.parent.mkdir(exist_ok=True)
flt = "host 192.168.56.10 and tcp port 80"
subprocess.run(["tcpdump", "-d", "-i", "eth1", "--", flt],
               check=True, stdout=subprocess.DEVNULL)
subprocess.run(["sudo", "tcpdump", "-i", "eth1", "-n", "-Z",
                "nobody", "-c", "200", "-w", str(out), "--", flt], check=True)
print("saved:", out, "size:", out.stat().st_size)
```

Here `-Z nobody` is used with a home directory that may not be writable by nobody, so in practice replace it with your own account as shown in the Bash example. This is a deliberate reminder that privilege dropping and output paths must be designed together.

## Summary

The `-w` option writes raw packets in pcap format, identified by a magic number rather than an extension. Output is buffered by default, so use `-U` when consumers need immediate data. `-Z` drops privileges after the capture device opens, which is a real security improvement but requires a writable output path. Always bound captures with `-c` and verify files by reading them back.

## Choosing a storage strategy

The default pcap format is the right choice for almost every lab task. It is understood by tcpdump, Wireshark, Scapy, dpkt, and many security tools. Pcapng offers richer metadata and multiple interface descriptions but is primarily a Wireshark-side format in common workflows; verify that your tcpdump build can read it before depending on it.

Compression is usually applied after capture rather than by tcpdump itself. A gzip wrapper around a pcap file is fine for storage, but readers must decompress it first. Rotation with `-z gzip` automates this for long-running captures, as described in Capture-Rotation.

```bash
# Compress a finished capture for storage
gzip -9 finished.pcap

# Verify the compressed copy by decompressing into a reader
gzip -dc finished.pcap.gz | tcpdump -n -r - -c 3
```

Always keep an uncompressed working copy while analysing, because repeatedly decompressing a large file wastes time.

## Writing to pipes and special files

Because `-w -` writes raw pcap bytes to standard output, tcpdump can feed any consumer that understands the format. This is the foundation of remote capture over SSH and of live analysis pipelines.

```bash
# Feed a live capture into a Python parser
sudo tcpdump -i eth1 -n -w - 'icmp' | python3 count_icmp.py

# Save and compress in one pipeline
sudo tcpdump -i eth1 -n -c 500 -w - 'tcp port 80' | gzip > web.pcap.gz
```

When writing to a pipe, add `-U` so packets are flushed as they are produced. Without it, the consumer may see data only when the output buffer fills. This is especially noticeable with low-rate traffic.

A named pipe, also called a FIFO, can act as a durable endpoint for a pipeline.

```bash
mkfifo /tmp/capture-fifo
sudo tcpdump -i eth1 -n -U -w /tmp/capture-fifo 'icmp' &
tcpdump -n -r /tmp/capture-fifo -c 10
```

Clean up the FIFO with `rm /tmp/capture-fifo` when finished. Named pipes are useful in labs but add failure modes: if the reader stops, the writer can block.

## File ownership and permissions

Capture files often contain sensitive payloads, so permissions matter. When `-Z` drops privileges, the resulting file is owned by the target user. Without `-Z` under sudo, it is typically owned by root, which can make later analysis awkward.

```bash
# Check ownership after a capture
ls -l capture.pcap

# Give the lab user access to a root-owned file
sudo chown "$USER":"$USER" capture.pcap
chmod 600 capture.pcap
```

Mode 600 keeps the file readable and writable only by its owner. Use a dedicated directory for captures rather than scattering files across the home directory. Delete files when the exercise is complete, or archive them according to a documented retention policy.

## Confirming the file is complete

A capture that ends normally prints its summary and closes the file. A capture killed with SIGKILL may leave a file that lacks a clean ending, though pcap records written up to that point are usually still readable. Prefer SIGINT for termination, or use `-c` so tcpdump finishes on its own.

```bash
# Confirm a file can be read from end to end
tcpdump --count -r finished.pcap
```

If the count matches the expected number of packets, the file is usable.

## Linking capture and reading workflows

Saving and reading are two halves of one workflow. Because tcpdump identifies files by magic number rather than extension, a file written with any name can be read back with `-r`. Using a consistent extension such as `.pcap` still helps other tools and makes directory listings understandable.

```bash
# Save, then immediately verify
sudo tcpdump -i eth1 -n -c 100 -w roundtrip.pcap -- 'icmp'
tcpdump --count -r roundtrip.pcap
```

A successful round trip confirms that the filter, privileges, and output path all worked. It is the simplest end-to-end check available.

## References

- [tcpdump(1) manual page](https://www.tcpdump.org/manpages/tcpdump.1.html) — tcpdump and libpcap developers, version 5.0.0-PRE-GIT manual page, updated 20 November 2026. Accessed 2026-11-25.
- [pcap-savefile(5) manual page](https://www.tcpdump.org/manpages/pcap-savefile.5.html) — tcpdump and libpcap developers, current. Accessed 2026-11-25.
- [pcap(3PCAP) manual page](https://www.tcpdump.org/manpages/pcap.3pcap.html) — tcpdump and libpcap developers, current. Accessed 2026-11-25.
- [IANA media type registration for application/vnd.tcpdump.pcap](https://www.iana.org/assignments/media-types/application/vnd.tcpdump.pcap) — IANA, current. Accessed 2026-11-25.
- [Wireshark File Formats documentation](https://www.wireshark.org/docs/wsug_html_chunked/ChIOFileSectionOpenSave.html) — Wireshark developers, version 4.x. Accessed 2026-11-25.
- [Ubuntu tcpdump package documentation](https://packages.ubuntu.com/noble/tcpdump) — Ubuntu, 24.04 LTS. Accessed 2026-11-25.
