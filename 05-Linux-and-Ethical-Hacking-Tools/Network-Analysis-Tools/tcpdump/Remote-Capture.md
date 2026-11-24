---
title: Remote Capture with tcpdump
aliases:
  - Capturing on a Remote Host
  - tcpdump over SSH
  - rpcap Remote Capture
tags:
  - linux
  - tcpdump
  - packet-capture
  - ssh
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Remote Capture with tcpdump

> [!info]+ Key idea
>
> tcpdump has no single "remote" flag, but two approaches work well. Running tcpdump on the remote machine and streaming its raw output over SSH is portable and encrypted; libpcap's rpcap mechanism opens a remote capture device directly but depends on build support and a capture daemon. Both require authorization on the remote host.

## Why remote capture is useful

A packet capture must happen where the traffic is. If the traffic of interest passes through a server in another location, you have two choices: install capture tooling on that server and collect results, or find a way to make the local tcpdump see the remote interface. The second is what remote capture means.

This is common in lab topologies. A vulnerable target VM may have no graphical environment and limited tools, while the analysis workstation has Wireshark. Capturing on the target and streaming packets to the workstation gives you both convenience and a complete record.

> [!warning]+ Authorized use only
>
> Remote capture must be performed only on hosts and networks you own or are explicitly authorized to observe. An SSH login to a host you control is fine; attempting to open a capture device on a third-party system is not. Keep all examples in a lab network such as 192.168.56.0/24.

## Method one: SSH with raw pcap streaming

The most portable method is to run tcpdump on the remote host with `-w -`, which writes raw packets to standard output, and pipe that stream through SSH to a file or to a local tcpdump.

```bash
# Save a remote capture to a local file
ssh labuser@192.168.56.10 \
  'sudo tcpdump -i eth0 -n -w - "host 192.168.56.20"' \
  > remote.pcap

# Feed the remote stream into a local tcpdump for live viewing
ssh labuser@192.168.56.10 \
  'sudo tcpdump -i eth0 -n -w - "icmp"' \
  | tcpdump -n -r -

# Feed the remote stream directly into Wireshark
ssh labuser@192.168.56.10 \
  'sudo tcpdump -i eth0 -n -w - "host 192.168.56.20"' \
  | wireshark -k -i -
```

How it works is straightforward. On the remote host, tcpdump writes raw pcap bytes to standard output instead of parsing them. SSH carries those bytes over an encrypted connection. Locally, the bytes are redirected to a file or piped into a reader that understands pcap.

Privileges are needed on the remote host to open the interface, typically through sudo. The local side needs no privilege if it only reads a file or a pipe. Output on the remote side is minimal because packets go to the stream; the final summary from tcpdump is written to standard error and may appear in your terminal.

Common errors include sudo prompting for a password when no terminal is allocated, SSH connection drops that truncate the file, and filtering mistakes that produce an empty stream. Verification is to check the local file with `tcpdump -n -r remote.pcap -c 5`.

To allow non-interactive sudo in a lab, you can use passwordless sudo for the specific tcpdump command, but this weakens security and should be limited to an isolated lab account.

```bash
# Example sudoers entry for a dedicated lab capture account
# Use visudo to edit, never edit /etc/sudoers directly
labuser ALL=(root) NOPASSWD: /usr/sbin/tcpdump
```

> [!important]+ Do not enable passwordless sudo broadly
>
> A narrow command-specific rule is acceptable in an isolated lab. Broad passwordless sudo on a reachable host is a serious security weakness. Remove the rule after the exercise.

## Buffering and timing over SSH

SSH adds latency and may buffer data. For a long capture, use `-U` on the remote tcpdump so each packet is flushed to the output stream as soon as it is saved, and consider `-l` if you are piping parsed text rather than raw pcap.

```bash
ssh labuser@192.168.56.10 \
  'sudo tcpdump -i eth0 -n -U -w - "tcp port 80"' > web.pcap
```

Without `-U`, packets may sit in a buffer and arrive in bursts. That does not usually corrupt the pcap stream, but it delays analysis and can make live viewing appear frozen.

Use `-c` on the remote capture to bound the run. A bounded capture finishes cleanly, flushes its file, and closes the SSH session, which is far more reliable than interrupting a stream manually.

## Method two: libpcap rpcap

Some libpcap builds support the Remote Packet Capture protocol, commonly called rpcap. On Windows, the capture daemon is rpcapd and is distributed with Npcap or WinPcap. On Linux, support depends on how libpcap was compiled and is not guaranteed.

Where supported, a remote device can be named directly with `-i` using a URL-style identifier.

```bash
# Illustrative form where rpcap support is present
sudo tcpdump -D
tcpdump -i 'rpcap://192.168.56.10/eth0' -n -c 10
```

The exact syntax and availability are version- and build-dependent. This note does not claim that rpcap works on your system, and the commands above should be treated as illustrative until you verify them with `tcpdump -D`, which lists the devices libpcap can see. If a rpcap URL does not appear or the command fails, use the SSH method instead.

```bash
# Discover whether any remote devices are visible
tcpdump -D
```

The advantage of rpcap is that the local tool treats the remote interface almost like a local one, so filters and output options behave normally. The disadvantages are configuration complexity, authentication setup, and the need for a listening daemon on the remote host.

> [!note]+ Verification status
>
> I have verified the SSH streaming method against the documented behaviour of `-w -` and `-r -`. I have not verified rpcap availability on your machine, because it depends on the local libpcap build. Always check `tcpdump -D` and your distribution's documentation before relying on rpcap.

## Security of remote capture transports

SSH is encrypted and authenticated, so it protects both the capture stream and the credentials used to start the capture. rpcap has its own authentication options, but older configurations could transmit data without strong protection. Prefer SSH unless you have a specific reason to use rpcap, and restrict rpcapd to a lab network with appropriate firewall rules.

A capture stream is sensitive data. Even encrypted in transit, it will be written to a local file that may contain credentials. Protect that file and delete it after analysis.

From a defensive viewpoint, an outbound SSH connection carrying large volumes of data to an unusual destination could be a data exfiltration indicator. In an authorized lab this is expected; in production it deserves investigation.

## Performance considerations

The network link carrying the capture stream must be faster than the capture rate, or packets will be effectively lost when the stream backs up. A capture on a gigabit interface cannot be streamed in full over a slow link. Apply a narrow filter on the remote host so that only relevant packets cross the connection.

```bash
# Narrow filter reduces stream volume
ssh labuser@192.168.56.10 \
  'sudo tcpdump -i eth0 -n -w - "tcp port 443 and host 192.168.56.30"' > tls.pcap
```

Also consider reducing snap length with `-s` if only headers are needed, and increasing the remote buffer with `-B`. See Snap-Length and Ring-Buffers for the reasoning.

If the SSH connection uses compression, it may help or hurt depending on payload entropy. Test with and without `ssh -C` for your traffic type rather than assuming.

## Troubleshooting remote capture

An empty local file usually means the remote filter matched nothing, the wrong interface was chosen, or the remote capture failed before producing data. Check the remote command by running it locally on the remote machine first.

A truncated file usually means the SSH connection was interrupted. Prefer a bounded capture with `-c` so the process ends normally.

A sudo prompt that hangs occurs because SSH did not allocate a terminal. Either configure a narrow passwordless sudo rule in the lab or use `ssh -t` to force a terminal for interactive authentication.

Permission errors on the local file mean the redirect target is not writable. Choose a path in your own home directory.

If the local reader reports an invalid pcap file, confirm that the remote command used `-w -` rather than printing text, and that no SSH banner text or other output was mixed into the stream. Batch-mode SSH with a clean command avoids most contamination.

## Automation example

A Bash helper can run a bounded remote capture and verify the resulting file.

```bash
#!/bin/bash
set -euo pipefail
REMOTE="labuser@192.168.56.10"
FILTER='host 192.168.56.20 and tcp port 80'
OUT="remote-$(date +%Y%m%d-%H%M%S).pcap"
ssh "$REMOTE" "sudo tcpdump -i eth0 -n -U -c 200 -w - '$FILTER'" > "$OUT"
tcpdump -n -r "$OUT" -c 3
```

Quoting the filter inside a remote command is fragile. A safer approach passes the filter as a quoted argument through a script on the remote host that does not rely on nested shell interpretation.

A Python example uses `subprocess` with a list and writes the raw bytes to a file, avoiding shell quoting issues entirely.

```python
import subprocess

remote_cmd = ("sudo tcpdump -i eth0 -n -U -c 200 -w - "
              "\"host 192.168.56.20 and tcp port 80\"")
with open("remote.pcap", "wb") as out:
    proc = subprocess.run(["ssh", "labuser@192.168.56.10", remote_cmd],
                          stdout=out, stderr=subprocess.PIPE)
print(proc.stderr.decode("utf-8", errors="replace"))
```

This still embeds a filter in a remote shell string, so validate the filter on the remote host before automation. In a controlled lab with fixed expressions, the risk is low.

## Cleanup

Stop remote captures cleanly with SIGINT so the pcap stream ends properly. Close SSH sessions. Remove any temporary sudoers rule you added, delete capture files after analysis, and restore any daemon configuration you changed for rpcap.

## Summary

Remote capture is best done by running tcpdump on the remote host with `-w -` and streaming the raw pcap over SSH, then saving or reading it locally. rpcap offers direct remote devices but depends on build support and should be verified with `tcpdump -D`. Use narrow filters, bounded captures, and `-U` to keep streams small and reliable, and handle all capture files as sensitive data.

## Estimating stream bandwidth

Before starting a remote capture, estimate how much data the stream will carry. A full-rate gigabit interface produces far more data than most SSH connections can transport, so a narrow filter is not optional; it is required for the method to work.

A rough calculation uses the average packet size and the packet rate. A thousand packets per second of 200-byte packets is about 200 kilobytes per second before overhead, which is manageable. A hundred thousand packets per second of full-size packets is close to 150 megabytes per second, which will overwhelm an ordinary link and almost certainly cause loss at the capture host.

The practical approach is to measure locally first. Run the intended filter on the remote host with `--count` over a short interval, then estimate the stream size before streaming it anywhere.

```bash
# Estimate volume locally before streaming
timeout 10 sudo tcpdump -i eth0 -n --count -- 'tcp port 443'
```

If the count is high, add snap length reduction with `-s` and tighten the filter. Always prefer capturing a summary remotely over streaming raw bytes you will not analyse.

## Alternative transports and topologies

SSH is not the only encrypted transport. A wireguard or IPsec VPN between the lab workstation and the remote host provides a network path over which tcpdump can be run interactively, with the pcap stream returned over the tunnel. This behaves like SSH streaming but allows other tools to use the same path.

A simpler alternative is to run tcpdump on the remote host, write to a local file there, and copy the completed file with `scp` or `rsync` after the capture. This avoids streaming constraints entirely and is often the most robust choice for long captures.

```bash
# Capture to a file on the remote host
ssh labuser@192.168.56.10 \
  'sudo tcpdump -i eth0 -n -c 500 -w /tmp/remote.pcap "icmp"'

# Copy the finished file locally
scp labuser@192.168.56.10:/tmp/remote.pcap ./remote.pcap
```

This pattern also makes verification easier: you can inspect the file on the remote host before transferring it, and the transfer can be retried if it fails.

## Coordinating multiple capture points

Some investigations need simultaneous captures from several hosts, for example to measure delays across a path or to see both sides of a conversation. Coordinating these captures requires attention to clock synchronisation and start times.

```bash
# On each host, start a bounded capture at the same scheduled minute
ssh hostA 'sudo tcpdump -i eth0 -n -c 300 -w /tmp/a.pcap "host 192.168.56.10"'
ssh hostB 'sudo tcpdump -i eth0 -n -c 300 -w /tmp/b.pcap "host 192.168.56.10"'
```

If the clocks differ by even a few hundred milliseconds, correlating events between files becomes unreliable. Use NTP or PTP to synchronise the hosts, and record the clock state with the captures. See Timestamp-Formats for the timestamp options that help with correlation.

A single coordinator script can start all captures, wait for a fixed period, and stop them with SIGINT so each file closes cleanly. This is more reliable than asking several people to press Ctrl+C at the same moment.

## Comparing the two methods

The table below summarises the trade-offs so you can choose deliberately.

| Property | SSH streaming | rpcap device |
|---|---|---|
| Portability | Works wherever SSH and tcpdump exist | Depends on libpcap build and daemon |
| Encryption | Provided by SSH | Depends on rpcap configuration |
| Setup effort | Low | Higher, needs daemon and authentication |
| Local tool behaviour | Read a file or pipe | Almost like a local interface |
| Reliability | Bounded captures end cleanly | Depends on daemon stability |
| Best use | Lab exercises and ad hoc collection | Repeated interactive remote analysis |

For a student, SSH streaming is the method to learn first. It uses only tools already covered in this domain and it fails in obvious ways. rpcap is worth knowing about because it appears in documentation and some GUI tools, but it should not be the first choice without a verified build.

## A final verification sequence

Before relying on a remote capture, run this sequence. Confirm you are authorized on the remote host. Run the tcpdump command locally on the remote host to verify the filter sees traffic. Add `-w -` and stream a short bounded capture to a local file. Read that file with `tcpdump -r` and confirm the expected packets. Only then extend the capture duration or change the filter.

```bash
# Local verification on the remote host
ssh labuser@192.168.56.10 'sudo tcpdump -i eth0 -n -c 5 icmp'

# Stream a short bounded capture
ssh labuser@192.168.56.10 'sudo tcpdump -i eth0 -n -c 20 -w - icmp' > verify.pcap

# Verify locally
tcpdump -n -r verify.pcap -c 5
```

This order separates filter problems from transport problems, which is the main difficulty in remote capture troubleshooting.

## References

- [tcpdump(1) manual page](https://www.tcpdump.org/manpages/tcpdump.1.html) — tcpdump and libpcap developers, version 5.0.0-PRE-GIT manual page, updated 20 November 2026. Accessed 2026-11-25.
- [OpenSSH ssh(1) manual page](https://man.openbsd.org/ssh.1) — OpenBSD project, current. Accessed 2026-11-25.
- [Npcap documentation](https://npcap.com/) — Nmap Project, current. Accessed 2026-11-25.
- [Wireshark Remote Capture documentation](https://www.wireshark.org/docs/wsug_html_chunked/ChCapCaptureFilterSection.html) — Wireshark developers, version 4.x. Accessed 2026-11-25.
- [sudoers(5) manual page](https://man7.org/linux/man-pages/man5/sudoers.5.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Ubuntu tcpdump package documentation](https://packages.ubuntu.com/noble/tcpdump) — Ubuntu, 24.04 LTS. Accessed 2026-11-25.
