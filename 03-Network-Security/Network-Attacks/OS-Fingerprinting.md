---
title: OS Fingerprinting
aliases:
  - OS Fingerprinting
  - Operating System Detection
  - TCP/IP Stack Fingerprinting
tags:
  - network-security
  - reconnaissance
  - tcp
  - scanning
type: technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# OS Fingerprinting

> [!info]+ Key idea
>
> OS fingerprinting identifies a host's operating system by observing small differences in how its TCP/IP stack replies to unusual probes. These differences, such as initial TTL and TCP window size, are implementation quirks that act like a fingerprint.

> [!warning]+ Authorized use only
>
> Fingerprint only your own lab hosts (for example `192.168.56.10`). The probes are malformed or unusual packets that can look suspicious in logs and may disturb fragile devices. Keep all tests inside an isolated network and take a snapshot first.

## What OS fingerprinting is

OS fingerprinting is the reconnaissance technique of determining which operating system (and often which version family) a remote host runs. It does not require administrator access to the target; it works by sending crafted packets and analysing the replies.

Two broad approaches exist:

- Active fingerprinting: send unusual probes and observe responses (Nmap `-O`). This is the focus here.
- Passive fingerprinting: observe normal traffic passing by and infer the OS from header values, without sending anything.

The result is a guess such as "Linux 5.x" or "Windows 10/11". Combined with [[Service-Enumeration]], it helps an attacker choose relevant exploits.

## Prerequisites

- TCP and IP header fields, from [[TCP]] and [[IP]].
- ICMP message types, from [[ICMP]].
- Port scanning, from [[Port-Scanning]].
- The idea that standards allow implementation choices, from [[OSI-Model]].

## Network layers and protocol behaviour

Fingerprinting works at layers 3 and 4 because the IP and TCP headers contain fields whose values differ between operating system implementations. RFC 791 and RFC 793 define the fields but leave many values as implementation choices, which is exactly what creates a fingerprint.

### Fields commonly used for fingerprinting

| Field | Protocol | Where seen | Why it distinguishes OSes |
|---|---|---|---|
| Initial TTL | IP | IP header of replies | Common defaults: 64 (Linux/macOS), 128 (Windows), 255 (many network devices) |
| TCP window size | TCP | TCP header | Typical values differ (for example 64240 on Windows, 65535 on some Linux) |
| Window scale option | TCP option | SYN/SYN-ACK | Presence and multiplier vary |
| MSS value | TCP option | SYN | Default maximum segment size varies |
| TCP options order | TCP option | SYN | Order of options (MSS, SACK, timestamp, nop, window scale) differs |
| DF bit | IP | IP header | Whether "Don't Fragment" is set on probes/replies varies |
| Response to FIN/NULL/XMAS | TCP | crafted probe reply | Some OSes send RST for closed and ignore for open; Windows often replies RST to all |
| ICMP error quoting | ICMP | unreachable messages | How much of the original packet is echoed back varies |
| SYN-ACK quirks | TCP | reply to SYN | Initial sequence number behaviour and timestamp values vary |

Nmap's fingerprint database is built from thousands of such observations. A single field is weak evidence; the combination is strong.

## Normal versus abnormal flow

Normal traffic uses well-formed packets: a SYN with standard options, normal TTL, and a normal window. Active fingerprinting sends unusual combinations, such as a SYN to an open port with a strange option order, or a FIN/NULL to a closed port, and then records exactly how the stack answers.

```mermaid
sequenceDiagram
    participant Scanner as "Lab scanner (Nmap -O)"
    participant Target as "Lab target host"
    Note over Scanner,Target: "Probe 1: SYN to open port"
    Scanner->>Target: "SYN with unusual TCP options"
    Target-->>Scanner: "SYN-ACK, TTL=64, window=64240, options in order X"
    Note over Scanner,Target: "Probe 2: FIN to closed port"
    Scanner->>Target: "FIN-only packet"
    Target-->>Scanner: "RST (or silence, depending on OS)"
    Note over Scanner,Target: "Probe 3: ICMP error handling"
    Scanner->>Target: "Packet causing ICMP unreachable"
    Target-->>Scanner: "ICMP unreachable quoting N bytes of original"
    Note over Scanner: "Combine responses into an OS guess"
```

Each probe reveals one or more fields. The diagram shows three representative probes; a real Nmap OS detection run sends a sequence of many such packets to both open and closed ports.

## Attack mechanism

The fingerprinting engine works by:

1. Finding at least one open and one closed port on the target (from [[Port-Scanning]]).
2. Sending a series of TCP probes with varied flags and options to those ports.
3. Sending ICMP probes to observe error handling.
4. Collecting the replies and extracting the fields listed above.
5. Matching the field vector against a database of known OS fingerprints and reporting the best match with a confidence percentage.

Passive fingerprinting uses the same field logic but on captured traffic (see [[Packet-Sniffing]]), without any outbound probes.

## Security weakness and root cause

The standards define formats but not every value. RFC 791 leaves TTL defaults to the implementation; RFC 793 leaves window sizes and option ordering flexible. Those legitimate differences leak the OS. The weakness is inherent to protocol diversity: a perfectly standard-compliant stack still has a distinctive signature.

## Impact

- Reveals the OS family and version, which narrows the exploit set considerably.
- Helps an attacker know which service versions are plausible and which attack techniques will work (for example FIN scans are unreliable on Windows).
- Supports vulnerability mapping when combined with [[Service-Enumeration]].
- In defense, the same data can identify unauthorized or rogue devices by their unexpected OS fingerprint.

## Detection methods

- Alert on malformed or unusual TCP flag/option combinations arriving at a host.
- Detect sequences of probes to both open and closed ports from one source.
- Watch for ICMP probes that deliberately trigger error messages.
- Use IDS signatures for Nmap OS detection patterns, tuned to your baseline.

Lab capture filters:

```bash
# Capture packets with unusual flag combinations
sudo tcpdump -i eth0 -n 'tcp[tcpflags] & tcp-fin != 0 and tcp[tcpflags] & tcp-syn == 0'

# Capture all traffic from a suspected lab scanning host
sudo tcpdump -i eth0 -n 'src host 192.168.56.20'
```

Wireshark display filter: `tcp.flags.fin == 1 && tcp.flags.syn == 0` for FIN probes; `ip.src == 192.168.56.20` to isolate a lab scanner.

## Prevention and mitigation

- Normalize or scrub TCP/IP stack fields at firewalls where practical, though this is complex and can break legitimate features.
- Use IDS/IPS signatures to detect fingerprinting probes.
- Rate-limit and log unusual packets.
- Keep systems patched so that OS knowledge alone does not enable compromise.
- Remember that OS fingerprinting is only one recon input; defense in depth limits its value to an attacker.

## Authorized lab example

Assume Nmap 7.9x on Ubuntu 24.04 and a lab host `192.168.56.10` with an open port 22 and closed port 81.

```bash
# OS detection combined with a light port scan (requires root)
sudo nmap -O -p 22,81 192.168.56.10

# OS detection plus version detection and traceroute
sudo nmap -O -sV --traceroute -p 22,80 192.168.56.10

# Aggressive profile (includes -O, -sV, -sC, traceroute; lab only)
sudo nmap -A -p 22,80 192.168.56.10
```

Purpose and flags:

- `-O` enables OS detection. It needs at least one open and one closed port and requires raw-packet privileges (`sudo`), because it sends crafted packets.
- `-sV` adds version detection, `--traceroute` adds path discovery (see [[Network-Mapping]]).
- `-A` is an aggressive shorthand that enables OS detection, version detection, script scanning, and traceroute. Use it only in the lab.

Expected output (illustrative, Nmap 7.9x):

```text
OS details: Linux 5.x - 6.x
```

If Nmap cannot determine the OS it prints "No exact OS matches" or "Aggressive OS guesses". Errors: "OS detection requires root privileges" means run with `sudo`; "Not enough open/closed ports" means supply both via `-p`.

Verification: capture the probe sequence with Wireshark and inspect the IP TTL and TCP window in the SYN-ACK. Compare them with the field table above to see how the guess is derived.

## Limitations and misconceptions

- Fingerprinting is inference; VPNs, proxies, NAT, and firewalls can distort TTL and options, producing wrong guesses.
- Virtual machines and containers share the host kernel, which can confuse results.
- Passive fingerprinting is far less reliable than active because it depends on whatever traffic happens to pass.
- Newer operating systems and middleboxes actively normalize fields, reducing accuracy over time.

## Relationship to the rest of this module

OS fingerprinting complements [[Port-Scanning]] and [[Service-Enumeration]] and contributes to [[Network-Mapping]]. The scan flag behaviour it relies on is explained in [[Port-Scanning]]; passive collection is covered in [[Packet-Sniffing]].

## References

- [RFC 791: Internet Protocol](https://www.rfc-editor.org/rfc/rfc791) — IETF, 1981. Accessed 2026-11-23.
- [RFC 793: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793) — IETF, 1981. Accessed 2026-11-23.
- [Nmap Reference Guide: OS Detection (-O)](https://nmap.org/book/man-os-detection.html) — Nmap Project, version 7.9x. Accessed 2026-11-23.
- [Nmap Network Scanning: TCP/IP Fingerprinting Methods](https://nmap.org/book/osdetect-methods.html) — Nmap Project, current. Accessed 2026-11-23.
- [MITRE ATT&CK: Active Scanning](https://attack.mitre.org/techniques/T1595/) — MITRE, current. Accessed 2026-11-23.
- [Wireshark Display Filter Reference](https://www.wireshark.org/docs/dfref/) — Wireshark, current. Accessed 2026-11-23.
