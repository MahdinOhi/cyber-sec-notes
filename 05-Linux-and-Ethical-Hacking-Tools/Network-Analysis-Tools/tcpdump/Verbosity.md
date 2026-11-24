---
title: Verbosity Levels in tcpdump
aliases:
  - tcpdump -v Options
  - tcpdump -vv and -vvv
  - Checksum Verification tcpdump
tags:
  - linux
  - tcpdump
  - packet-capture
  - output
type: command-reference
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Verbosity Levels in tcpdump

> [!info]+ Key idea
>
> The `-v`, `-vv`, and `-vvv` flags increase the amount of protocol detail tcpdump prints, from IP header fields at one level to full SMB decoding and telnet options at higher levels. The first level also enables integrity checks such as IP and ICMP checksum verification. `-K` turns checksum verification off, which matters on interfaces where hardware computes checksums.

## The verbosity ladder

tcpdump has three increasing verbosity levels. Each one includes everything from the lower levels and adds more. Understanding what each adds lets you choose the smallest level that answers your question, which keeps output readable and reduces the cost of printing.

The `-v` option produces slightly more verbose output. For IPv4 it prints fields from the IP header that are hidden by default: type of service, time to live, identification, fragment offset, flags, protocol, total length, and options. The manual gives the general shape as a parenthesised group after the protocol name.

```bash
# One level of verbosity
sudo tcpdump -i eth1 -n -v -c 5
```

The `-vv` option produces more verbose output still. The manual gives additional fields from NFS reply packets and full decoding of SMB packets as examples. In practice you will also see more detail for many protocols, such as DNS and OSPF.

```bash
# Two levels of verbosity
sudo tcpdump -i eth1 -n -vv -c 5
```

The `-vvv` option produces the highest level. The manual notes that telnet SB and SE options are printed in full, and that with `-X` the telnet options are also printed in hex.

```bash
# Three levels of verbosity
sudo tcpdump -i eth1 -n -vvv -c 5
```

No special privilege is needed to request verbosity, but a live capture still needs root or CAP_NET_RAW. Output is the normal description with extra fields. Verification is to capture the same packet at each level and compare the lines, which makes the incremental detail obvious.

## What -v adds to an IPv4 line

An illustrative line from the manual shows the IP header fields that `-v` reveals. This is reproduced as documentation of the format, not as output captured from your system.

```text
Illustrative format from the tcpdump manual, not a live capture:

IP (tos 0x0, ttl 64, id 33409, offset 0, flags [DF], proto TCP (6), length 60)
    192.168.1.10.45678 > 192.168.1.20.80: Flags [S], seq 12345, win 64240
```

The fields have specific meanings. Type of service, sometimes shown with ECN bits such as ECT(0), ECT(1), or CE, reflects quality-of-service marking. Time to live limits the packet's lifetime and reveals how many routers it crossed when compared with the initial value. The identification field and fragment offset describe fragmentation. Flags show DF for do-not-fragment and MF for more fragments. The protocol field identifies the payload protocol. Length is the total IP datagram length.

The manual notes that time to live is not reported if it is zero, and that the offset is printed even when the datagram is not fragmented. It also describes special annotations for TCP segmentation offload and BIG TCP, where the original length was zero. These details matter when diagnosing performance on modern servers.

> [!note]+ Verbosity does not change what is captured
>
> Adding `-v` changes only how much tcpdump prints from bytes it already has. It does not make tcpdump capture more packets or copy more bytes. If a field is missing because the packet was truncated by a small snap length, more verbosity will not recover it. Increase `-s` for that.

## Integrity checks and checksum verification

At verbosity level one and above, tcpdump enables additional packet integrity checks. The manual specifically mentions verifying the IP and ICMP header checksums. This is useful because a bad checksum can indicate corruption, a misconfigured device, or deliberate manipulation.

When tcpdump sees a checksum it considers invalid, it marks it in the output. A student studying network reliability can use this to see whether packets arrive intact. A security analyst may see malformed checksums in crafted packets.

Checksum output must be interpreted carefully. Modern network cards often compute or offload checksums, so the bytes on the wire may show a zero or apparently incorrect value that the hardware fills in later. This is the reason the `-K` option exists.

## The -K option

The `-K` option, long form `--dont-verify-checksums`, tells tcpdump not to attempt to verify IP, TCP, or UDP checksums. Its syntax is just `-K`.

```bash
# Disable checksum verification on an interface with checksum offload
sudo tcpdump -i eth1 -n -v -K
```

The effect is that tcpdump stops flagging checksums as bad. No privilege is needed beyond that for the capture. Output is otherwise unchanged. Verification is to compare a capture with and without `-K`: if bad checksums disappear and you know the interface uses offload, the flag is appropriate.

> [!important]+ Do not hide real problems blindly
>
> Disabling checksum verification removes a useful signal. Before adding `-K`, confirm that the interface actually performs checksum offload. On Linux, `ethtool -k eth1` shows which checksums are offloaded. If offload is off and checksums are bad, investigate the real cause rather than hiding it.

Common errors include using `-K` on a virtual interface where offload is not the issue, which suppresses genuine evidence of corruption. Another mistake is assuming that a bad TCP checksum always means an attack; on many systems it means offload.

## Deeper protocol decoding

At `-vv` and `-vvv`, tcpdump expands several protocols considerably. NFS reply packets gain additional fields. SMB packets are fully decoded at `-vv`. Telnet option negotiation is printed in full at `-vvv`, including the SB and SE sequences that mark suboption start and end.

These extra details matter when studying legacy protocols or malware that uses them. For most modern traffic, `-v` is enough. For a beginner, the best approach is to start at `-v` and increase only when a specific field is missing.

Some decoders require tcpdump to have been compiled with particular features. For example, IPsec ESP decryption with `-E` requires cryptography support at build time. If a protocol is not decoded even at `-vvv`, check the build options reported by `tcpdump --version`.

## Periodic counts while writing to a file

When `-w` is used to save raw packets and `-r` is not used to read a file, `-v` has an extra effect: tcpdump reports to standard error, once per second, the number of packets captured.

```bash
# Live summary while saving packets
sudo tcpdump -i eth1 -n -v -w session.pcap
```

This is valuable for long captures because it reassures you that packets are arriving and reveals sudden changes in rate. The manual warns that on Solaris, FreeBSD, and possibly other systems this periodic update can cause packet loss on the way from the kernel to tcpdump. On Linux it is generally safe, but for a capture where completeness is critical you may prefer to omit `-v` when writing to a file and rely on the final summary instead.

The output goes to standard error, not into the capture file. This separation is important: the pcap file contains only raw packets, so adding verbosity does not contaminate the saved data.

## Interaction with payload and output options

Verbosity combines with the payload options described in Packet-Output. At `-vvv` with `-X`, telnet options appear both as decoded text and as a hex dump. Combining high verbosity with `-A` or `-X` produces large amounts of text, so use `-c` to bound the capture.

Verbosity also interacts with `-q`. The quick output option reduces detail, while `-v` increases it. Using both is contradictory; prefer one. In practice `-q` is for terse address-only views and `-v` is for field-level inspection.

The `-e` option adds link-layer detail and is independent of verbosity. Combine `-e -v` when you need both Ethernet and IP header fields.

## A worked lab example

Suppose a lab target at 192.168.56.10 is not responding to a service you expect on port 80. A methodical sequence uses verbosity to locate the problem.

```bash
# 1. See whether any packets are exchanged
sudo tcpdump -i eth1 -n -c 20 'host 192.168.56.10'

# 2. Add IP header detail to inspect TTL and flags
sudo tcpdump -i eth1 -n -v -c 20 'tcp port 80 and host 192.168.56.10'

# 3. Check whether checksums appear bad
sudo tcpdump -i eth1 -n -v -c 20 'icmp'

# 4. If offload is suspected, compare with -K
ethtool -k eth1 | grep -i checksum
sudo tcpdump -i eth1 -n -v -K -c 20 'icmp'
```

If the capture shows a SYN followed by a reset, the service is refusing the connection. If it shows a SYN with no reply, a firewall may be dropping it. If it shows replies with a low TTL, the path includes more routers than expected. Checksum marks that vanish with `-K` on an offload-enabled interface are not a real fault.

## Troubleshooting verbosity output

If output seems too sparse, increase the level or add `-e`. If output is overwhelming, decrease the level or add `-q`. If fields are shown as truncated with a marker such as `[|ip]`, the snap length is too small; increase `-s` rather than verbosity. If checksums are always bad on outbound traffic, suspect offload and test with `-K`.

If a protocol is not fully decoded, confirm that you are at a high enough level and that the binary was compiled with the relevant support. Version differences matter here: decoders improve between releases, so consult the manual page matching your installed version.

## Security considerations

Verbose output reveals more about systems on the network, including IP identification values, TTLs, and options that can fingerprint operating systems. That is useful for learning and for lawful analysis, but it is another reason to capture only in authorized environments. Verbose logs stored to disk should be protected and removed after the exercise.

From a defensive perspective, unusual IP options, unexpected fragmentation flags, and malformed checksums are all signals worth noticing. Verbosity is how you see them. Packet forgery tools can set these fields deliberately, so a field being unusual is not by itself proof of an attack; correlate with context.

## Automation example

A Bash script can capture verbose output to a log while saving raw packets separately, using `-v` for the live count and `-c` to bound the run.

```bash
#!/bin/bash
set -euo pipefail
sudo tcpdump -i eth1 -n -v -c 200 -w verbose-session.pcap 2> verbose-summary.log
cat verbose-summary.log
```

A Python example can request verbosity, capture stderr, and extract the final summary lines for reporting.

```python
import subprocess

cmd = ["sudo", "tcpdump", "-i", "eth1", "-n", "-v", "-c", "200",
       "-w", "verbose-session.pcap"]
proc = subprocess.run(cmd, capture_output=True, text=True, check=True, timeout=90)
summary = [line for line in proc.stderr.splitlines()
           if "packets" in line or "dropped" in line]
for line in summary:
    print(line)
```

The timeout protects against a quiet network. Parsing the summary by keyword is fragile across localisations and versions, so verify the wording on your system before depending on it.

## Summary

Use `-v` for IP header fields and basic checksum checks, `-vv` for deeper protocol decoding, and `-vvv` for the most detail including telnet options. When writing to a file, `-v` adds a once-per-second count to standard error. Use `-K` only when checksum offload makes verification misleading. Keep verbosity as low as the question allows and verify with controlled traffic.

## Verbosity across different protocols

The extra detail that verbosity adds is not uniform. Different protocol printers respond differently to each level, so it helps to know what to expect.

For IPv4, `-v` reveals the header fields described earlier. For ARP, verbosity adds little because the default output already includes the essential request and reply values. For ICMP, `-v` enables checksum verification and may print more fields. For DNS, `-vv` expands the decoded question and answer records. For NFS and SMB, higher levels unlock substantially more detail, as noted in the manual.

```bash
# Compare levels on the same saved file
tcpdump -n -r lab.pcap -c 1 -- 'icmp'
tcpdump -n -r lab.pcap -v -c 1 -- 'icmp'
tcpdump -n -r lab.pcap -vv -c 1 -- 'icmp'
```

Running this comparison once on a prepared capture is the fastest way to learn what each level does for the protocols you actually see. It also avoids the cost of generating live traffic repeatedly.

## Choosing a level deliberately

A useful rule is to choose the lowest level that contains the field you need. More verbosity means longer lines, more output volume, and more CPU time spent formatting. On a busy link those costs can translate into dropped packets.

The table below is a starting point.

| Question | Suggested level |
|---|---|
| Who talked to whom | default with `-n` |
| TTL, IP flags, fragmentation | `-v` |
| DNS record detail | `-vv` |
| SMB or telnet option detail | `-vvv` |
| Payload bytes | `-X` or `-A`, not verbosity |
| MAC addresses | `-e`, not verbosity |

Notice that payloads and link-layer addresses are controlled by separate options. Increasing verbosity will not show bytes that were hidden with `-q` or missing because of a short snap length.

## Verbosity and log volume

Verbose output to a file grows quickly. If you redirect `-vvv` output to a log during a long capture, that log can become larger than the pcap file itself. Use `-c` to bound the run, or write raw packets with `-w` and generate verbose output later from the saved file.

```bash
# Generate verbose text from a saved file instead of during capture
tcpdump -n -r bounded.pcap -vvv 'tcp port 23' > telnet-detail.txt
```

This approach keeps the capture efficient and makes the verbose view reproducible. If you decide later that you need a different level, the original file is still available.

## A note on decoder changes between versions

Protocol decoders improve over time. A field that appears at `-vv` in one release may appear only at `-vvv` in an older release, or may be decoded more completely in a newer one. If a detail you expect is missing, check `tcpdump --version` and consult the manual page matching that build before assuming the packet is malformed.

```bash
# Compare the installed version with the documentation you are reading
tcpdump --version
```

Keeping a note of the version used for a lab makes results reproducible and explains differences between machines.

## References

- [tcpdump(1) manual page](https://www.tcpdump.org/manpages/tcpdump.1.html) — tcpdump and libpcap developers, version 5.0.0-PRE-GIT manual page, updated 20 November 2026. Accessed 2026-11-25.
- [ethtool(8) manual page](https://man7.org/linux/man-pages/man8/ethtool.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [RFC 793 Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793) — IETF, September 1981. Accessed 2026-11-25.
- [Linux checksum offload documentation](https://www.kernel.org/doc/Documentation/networking/checksum-offloads.txt) — Linux kernel documentation, current. Accessed 2026-11-25.
- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark developers, version 4.x. Accessed 2026-11-25.
- [Ubuntu tcpdump package documentation](https://packages.ubuntu.com/noble/tcpdump) — Ubuntu, 24.04 LTS. Accessed 2026-11-25.
