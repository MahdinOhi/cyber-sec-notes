---
title: Scapy Fundamentals
aliases:
  - Scapy Packet Crafting
  - Scapy for Network Defense
tags:
  - network-security
  - scapy
  - python
  - packets
type: tool
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Scapy Fundamentals

> [!info]+ Key idea
>
> Scapy is a Python library that lets you construct, send, capture, and dissect network packets with precise control over every header field. For defenders it is a lab instrument: it builds test traffic to validate detection rules, sniffs traffic for analysis, and models attack behaviour safely in an isolated network. That same power makes scope discipline essential.

## 1. What Scapy Is and Why It Matters

Scapy is both a library and an interactive shell. Unlike a tool with fixed options, Scapy treats packets as Python objects built by layering protocol headers. You can create an Ethernet frame containing an IP packet containing a TCP segment with specific flags, then send it and inspect the reply. This makes it ideal for:

- Learning protocol behaviour by generating exactly the packet you want to study.
- Testing whether a firewall rule, IDS signature, or monitoring pipeline detects a pattern.
- Prototyping detection logic before writing production code.
- Capturing and dissecting traffic interactively.

> [!warning]+ Authorised lab use only
>
> Scapy can craft spoofed, malformed, and high-rate traffic. Use it only on networks you own: an internal virtual network (`192.168.56.0/24`, `10.0.0.0/24`, `172.16.0.0/16`), prepared PCAPs, or your own access point. Never send crafted packets to public IPs, never flood systems, never capture third-party traffic, and never collect real credentials. Every exercise here includes a detection and mitigation step.

## 2. Installation and Environment

Assume Ubuntu 24.04 and Python 3.11+. Scapy needs root or the `CAP_NET_RAW` capability to send and sniff raw packets.

```bash
# Purpose: create an isolated environment and install Scapy.
python3 -m venv ~/scapy-lab
source ~/scapy-lab/bin/activate
python -m pip install --upgrade pip
python -m pip install scapy
# Expected output: pip reports scapy installed into the venv.
# Verification: python -c 'from scapy.all import IP; print("scapy ok")'

# Purpose: launch the interactive shell (optional).
sudo ~/scapy-lab/bin/scapy
# The shell prompt is >>>; exit with exit().
```

On Windows, Npcap must be installed with "WinPcap API compatible mode" for Scapy to capture. Prefer a Linux VM for the exercises in this note. Common errors: `ModuleNotFoundError` means the venv is not active; `PermissionError` or "socket operation not permitted" means root capabilities are missing; "No interfaces found" means the interface name is wrong.

## 3. The Layer Model in Scapy

Scapy mirrors the OSI model: each protocol is a class, and packets are built by stacking layers with the `/` operator.

```python
from scapy.all import Ether, IP, TCP, UDP, ICMP, DNS, DNSQR

frame = Ether() / IP(src="192.168.56.10", dst="192.168.56.20") / \
        TCP(sport=50000, dport=443, flags="S")
```

This creates an Ethernet frame with an IPv4 header whose source is `192.168.56.10` and destination `192.168.56.20`, carrying a TCP SYN. Each layer's fields can be listed with `ls(IP)` or `ls(TCP)` in the interactive shell.

| Layer class | Key fields used here | Purpose |
|---|---|---|
| `Ether` | src, dst, type | Layer 2 frame |
| `IP` | src, dst, ttl, proto, flags | Layer 3 addressing |
| `TCP` | sport, dport, flags, seq, ack, window | Reliable transport |
| `UDP` | sport, dport | Datagram transport |
| `ICMP` | type, code | Diagnostics |
| `DNS`, `DNSQR` | qname, qtype | Name resolution |

Scapy computes checksums and length fields automatically when `show()` or send functions are called, which is one reason it is preferred over hand-building bytes.

## 4. Sending and Receiving

Scapy provides several send functions with different behaviour:

- `send(pkt)`: sends at Layer 3, lets the kernel route.
- `sendp(pkt, iface=...)`: sends at Layer 2, you choose the interface.
- `sr(pkt)`: sends at Layer 3 and receives replies.
- `sr1(pkt)`: sends and returns only the first reply.
- `srp(pkt)`: Layer 2 send/receive.
- `sniff(...)`: captures packets, optionally filtered.

> [!important]+ sr versus send
>
> `send` fires and forgets; `sr` waits for replies, which is what you need for a TCP handshake or a ping. Forgetting this leads to "no output" confusion.

## 5. Complete Documented Script 1: Lab SYN Probe and Detection Test

This script builds a single TCP SYN to a lab host, waits for a reply, and prints the result. It is a legitimate way to verify that a firewall or IDS logs a connection attempt. It sends exactly one packet, never a flood.

```python
#!/usr/bin/env python3
"""Illustrative: send one TCP SYN to a lab host and report the reply.

Purpose: validate that monitoring records a connection attempt.
Scope: 192.168.56.0/24 only. Privileges: root or CAP_NET_RAW.
"""
import argparse
import ipaddress
from scapy.all import IP, TCP, sr1

LAB_NET = ipaddress.ip_network("192.168.56.0/24")

def parse_args():
    parser = argparse.ArgumentParser(description="Single SYN probe for lab use")
    parser.add_argument("--target", required=True, help="lab host IP")
    parser.add_argument("--port", type=int, default=443, help="destination port")
    return parser.parse_args()

def main():
    args = parse_args()
    # Guard: reject anything outside the lab range before sending.
    target = ipaddress.ip_address(args.target)
    if target not in LAB_NET:
        raise SystemExit("REFUSED: target is outside 192.168.56.0/24")

    # Build one SYN packet. flags='S' sets only the SYN bit.
    pkt = IP(dst=str(target)) / TCP(sport=50000, dport=args.port, flags="S")
    print(f"Sending one SYN to {target}:{args.port}")

    # sr1 waits up to 2 seconds for the first reply (SYN-ACK or RST).
    reply = sr1(pkt, timeout=2, verbose=0)
    if reply is None:
        print("No reply: host down, filtered, or port silent")
    elif reply.haslayer(TCP) and reply[TCP].flags & 0x12:
        print("SYN-ACK received: port is open (lab confirmation only)")
    elif reply.haslayer(TCP) and reply[TCP].flags & 0x04:
        print("RST received: port is closed")
    else:
        print("Unexpected reply; inspect with reply.show()")

if __name__ == "__main__":
    main()
```

Line-by-line explanation of important parts:

- `ipaddress.ip_address(args.target)` parses input safely; a public IP such as `8.8.8.8` parses but is rejected by the next check.
- `if target not in LAB_NET: raise SystemExit(...)` is the safety guard. It runs before any packet is built or sent.
- `IP(dst=...) / TCP(...)` stacks layers; Scapy fills source IP, checksums, and other fields.
- `flags="S"` sets SYN only. `flags="SA"` would set SYN and ACK, `flags="R"` sets RST.
- `sr1(pkt, timeout=2)` sends one packet and waits up to two seconds. `verbose=0` suppresses Scapy's progress output.
- `reply[TCP].flags & 0x12` tests the SYN-ACK bitmask (0x02 SYN plus 0x10 ACK). `0x04` is RST.

Execution requirements: activate the venv, run with `sudo ~/scapy-lab/bin/python syn_probe.py --target 192.168.56.20 --port 443` on the lab network only. Expected output (illustrative): "Sending one SYN to 192.168.56.20:443" followed by "SYN-ACK received". Common errors: "REFUSED" means scope guard worked; "No reply" can mean the host is off or a firewall drops packets; `PermissionError` means elevation is missing. Verification: check Zeek `conn.log` for a connection from the lab host to the target with state `S1` or `RSTOS0`. Security implications: a SYN probe is active traffic; restrict it to the lab. Cleanup: no persistent state; stop any capture you started.

## 6. Complete Documented Script 2: Sniffer with Display-Style Filtering

This script captures lab traffic for a fixed number of packets and prints a summary, demonstrating sniffing and protocol dissection without storing payloads.

```python
#!/usr/bin/env python3
"""Illustrative: sniff lab traffic and print a compact per-packet summary.

Purpose: learn how capture filters and protocol layers work.
Privileges: root or CAP_NET_RAW. Scope: lab interface only.
"""
import argparse
from scapy.all import IP, TCP, UDP, DNS, ICMP, sniff

def summarize(pkt):
    """Print one line per packet containing an IP layer."""
    if IP not in pkt:
        return
    src, dst = pkt[IP].src, pkt[IP].dst
    if TCP in pkt:
        flags = pkt[TCP].flags
        print(f"TCP {src}:{pkt[TCP].sport} -> {dst}:{pkt[TCP].dport} flags={flags}")
    elif UDP in pkt:
        extra = ""
        if DNS in pkt and pkt[DNS].qd:
            extra = f" query={pkt[DNS].qd.qname.decode('utf-8', 'replace')}"
        print(f"UDP {src}:{pkt[UDP].sport} -> {dst}:{pkt[UDP].dport}{extra}")
    elif ICMP in pkt:
        print(f"ICMP {src} -> {dst} type={pkt[ICMP].type}")

def main():
    parser = argparse.ArgumentParser(description="Lab packet summary")
    parser.add_argument("--iface", default="enp0s8", help="lab interface")
    parser.add_argument("--count", type=int, default=20, help="packets to capture")
    args = parser.parse_args()

    # BPF filter restricts capture to the lab subnet; no payload is stored.
    sniff(iface=args.iface, filter="net 192.168.56.0/24",
          prn=summarize, count=args.count, timeout=30)

if __name__ == "__main__":
    main()
```

Explanation of important parts:

- `filter="net 192.168.56.0/24"` is a Berkeley Packet Filter expression applied by the capture driver, so only lab traffic reaches Python.
- `prn=summarize` registers a callback invoked for each captured packet; this is Scapy's streaming model.
- `count=20` and `timeout=30` guarantee the sniffer stops; unbounded sniffing risks filling memory.
- `if IP not in pkt: return` ignores non-IP frames such as ARP.
- `pkt[DNS].qd.qname.decode(...)` converts a DNS name from bytes to text; `replace` avoids crashes on odd bytes.
- The function prints only metadata, not payload, which reduces privacy risk.

Execution: `sudo ~/scapy-lab/bin/python sniffer.py --iface enp0s8 --count 20`. Expected output (illustrative): lines like `TCP 192.168.56.10:50000 -> 192.168.56.20:443 flags=S`. Errors: wrong interface produces "interface not found"; missing privileges produce a permission error; an empty result means no lab traffic crossed the interface (generate a `ping` from another lab VM). Verification: run `ping -c 5 192.168.56.20` in a second terminal and confirm ICMP lines. Security implications: capture sees traffic on the chosen interface; keep it on the lab interface. Cleanup: the script stores nothing; delete any output you redirect to disk.

## 7. Crafting Other Useful Lab Packets

```python
from scapy.all import IP, ICMP, UDP, DNS, DNSQR, Ether

# ICMP echo request (lab ping equivalent).
ping = IP(dst="192.168.56.20") / ICMP()

# DNS query for a lab test name, sent to a local resolver.
dns_q = IP(dst="192.168.56.1") / UDP(dport=53) / \
        DNS(rd=1, qd=DNSQR(qname="test.lab.local", qtype="A"))

# Ethernet frame with explicit MAC addresses (Layer 2).
frame = Ether(src="08:00:27:aa:bb:cc", dst="08:00:27:dd:ee:ff") / \
        IP(dst="192.168.56.20") / ICMP()
```

Each of these should be sent with `sr1` or `sendp` only inside the lab. DNS queries to a lab resolver are safe; querying public resolvers for generated names is not part of these exercises.

## 8. Detection and Mitigation Exercises

For every crafted packet, ask: would our monitoring see it?

- SYN probe: check Zeek `conn.log` for the connection and `S0`/`REJ` states; verify the firewall logged it. Mitigation: ensure default-deny rules exist and logs are enabled ([[Firewall-Logging]]).
- DNS query: check Zeek `dns.log` for the `test.lab.local` query. Mitigation: restrict DNS egress and log queries ([[DNS-Monitoring]]).
- Sniffer: confirm the traffic you generated appears. Detection of unauthorised sniffing itself is difficult; mitigation is switch port security, encryption, and monitoring for promiscuous-mode indicators.

> [!tip]+ Validate your IDS
>
> Crafting one packet at a time is the cleanest way to test a Suricata or Zeek rule. Save the rule, send one packet, and confirm the alert appears. This is detection engineering in miniature.

## 9. Packet-Level Ordering and Internals

Scapy builds bytes in layer order. For the SYN example, the Ethernet header (14 bytes) precedes the IPv4 header (20 bytes), which precedes the TCP header (20 bytes with no options). The TCP flags byte encodes SYN as bit 1 (value 0x02). Scapy recalculates the IP header checksum and the TCP checksum whenever the packet is serialised. If you modify a field after building the packet, call `del pkt[IP].chksum` or rebuild the packet so checksums are refreshed; stale checksums cause the receiver to drop the frame.

At high send rates Scapy can outpace the kernel, causing packet loss or CPU spikes. Rate-limit with `send(..., inter=0.1)` to space packets, and keep counts tiny in the lab.

## 10. Limitations and Failure Scenarios

- Scapy is not a high-performance traffic generator; use proper tools for load testing in a lab.
- Some operating systems generate RSTs for unseen SYNs, which can confuse results; check local firewall behaviour.
- Capturing on a switched network only works if your port sees the traffic (SPAN or TAP).
- Malformed packets may be dropped by the kernel before transmission; verify with a simultaneous capture.
- Library APIs change between versions; pin the Scapy version in `requirements.txt`.

## 11. Dissecting Packets with Fields and Layers

Crafting is only half of Scapy's value. Reading packets is equally important. Given a captured packet object `pkt`, several operations reveal its structure:

```python
from scapy.all import IP, TCP, rdpcap

packets = rdpcap("/tmp/lab.pcap")
pkt = packets[0]
pkt.show()                    # full layered view with all field values
print(pkt[IP].src)            # a single field
print(pkt[TCP].flags)         # flag object, printable as a string
print(pkt[TCP].payload)       # the next layer or raw bytes
print(pkt.summary())          # one-line summary
```

Scapy parses layers automatically when reading a PCAP, based on protocol numbers and ports. `pkt[IP].proto` tells you which transport follows, `pkt[TCP].dport` often suggests the application, and Scapy exposes common application layers such as DNS and HTTP.

| Operation | Returns | Use |
|---|---|---|
| `ls(TCP)` | Field list | Discover field names and defaults |
| `pkt.show()` | Layered dump | Full inspection during learning |
| `pkt[IP].ttl` | Field value | Read a specific header field |
| `bytes(pkt)` | Raw bytes | Inspect exact wire representation |
| `pkt.haslayer(DNS)` | Boolean | Conditional logic in sniffers |

A useful learning exercise is to capture a single DNS query and call `show()`, then compare every displayed field with the DNS header description in [[DNS]] and RFC 1035. This directly connects the textbook structure to a real packet.

## 12. Checksums, Offloading, and Why Bytes Differ

Scapy computes checksums when serialising or sending a packet. If you build a packet and then modify a field in place, the stored checksum becomes stale unless you delete it so Scapy recalculates it:

```python
pkt = IP(dst="192.168.56.20") / ICMP()
pkt[IP].ttl = 32
del pkt[IP].chksum
raw = bytes(pkt)   # checksum recomputed here
```

On modern operating systems, network interface cards may perform checksum offloading: the kernel leaves checksums incomplete and the NIC fills them in as the frame leaves. This means a packet captured on the sending host can show an incorrect checksum even though the receiver sees a correct one. Analysts must not treat every bad checksum in a local capture as corruption. Compare captures taken at the sender and at an intermediate sensor before drawing conclusions.

Other offloading features, such as TCP segmentation offload, can make a capture show very large frames that were never transmitted as such. These are implementation details worth knowing when a capture looks impossible.

## 13. Complete Documented Script 3: SYN Rate Detector

This defensive script uses Scapy's sniffer to count SYNs per source and print a warning when a threshold is crossed. It does not send anything. It is a small detection prototype, not a production IDS.

```python
#!/usr/bin/env python3
"""Illustrative: sniff lab traffic and report high SYN rates."""
import argparse
from collections import Counter, defaultdict
from scapy.all import IP, TCP, sniff

def main():
    parser = argparse.ArgumentParser(description="Lab SYN rate detector")
    parser.add_argument("--iface", default="enp0s8")
    parser.add_argument("--threshold", type=int, default=20)
    args = parser.parse_args()

    counts = Counter()
    start = defaultdict(dict)

    def on_packet(pkt):
        if IP not in pkt or TCP not in pkt:
            return
        flags = int(pkt[TCP].flags)
        # 0x02 is SYN, 0x12 is SYN-ACK; count only bare SYNs.
        if flags == 0x02:
            src = pkt[IP].src
            counts[src] += 1
            if src not in start:
                start[src] = pkt.time
            elapsed = pkt.time - start[src]
            if counts[src] == args.threshold:
                print(f"ALERT: {src} sent {counts[src]} SYNs in "
                      f"{elapsed:.2f}s (bare SYN count)")

    # BPF filter limits capture to lab traffic; prn registers the callback.
    sniff(iface=args.iface, filter="net 192.168.56.0/24 and tcp",
          prn=on_packet, timeout=60)

if __name__ == "__main__":
    main()
```

Explanation of important parts: `int(pkt[TCP].flags)` converts the flag object to its numeric bitmask; comparing with `0x02` selects SYN-only packets and excludes SYN-ACK; `Counter` keeps per-source totals; `defaultdict(dict)` records the first-seen time per source; `pkt.time` is Scapy's packet timestamp; the alert fires exactly once per source at the threshold because the equality check only matches one count value. Privileges: root or CAP_NET_RAW. Execution: `sudo ~/scapy-lab/bin/python syn_detector.py --iface enp0s8 --threshold 20`. Expected output (illustrative): `ALERT: 192.168.56.10 sent 20 SYNs in 0.84s`. Errors: wrong interface name or missing privileges. Verification: generate a small number of SYNs from another lab VM and confirm no alert, then raise the count and confirm the alert. Security implications: sniffing sees lab traffic; keep it on the lab interface. Cleanup: stop with Ctrl+C; the script writes no files.

## 14. Common Mistakes and Failure Scenarios

- Sending with `send` when a reply is needed; use `sr` or `sr1`.
- Forgetting elevation, which produces a permission error on raw sockets.
- Using a public destination in a crafted packet; always validate scope first.
- Sending at high rates, which can overload a lab device and produce meaningless results.
- Misreading the flags string: `SA` means SYN and ACK, not "server acknowledged".
- Assuming every crafted packet is transmitted; a local firewall or the kernel may block it. Verify with a simultaneous capture.
- Ignoring checksum offload when analysing locally captured packets.

## 15. Quick Verification Checklist

Before running any Scapy exercise, confirm: the interface is correct; the target is inside the lab range; the packet count is small; a capture is running if you need proof of transmission; and you know how to stop the process. After running, confirm: the expected packets appear in the capture; the monitoring system logged them; and no files contain sensitive data. This checklist is deliberately short so it gets used.

## References

- [Scapy Documentation](https://scapy.readthedocs.io/en/latest/) — Scapy project, current. Accessed 2026-11-23.
- [Scapy API Documentation: send and sniff](https://scapy.readthedocs.io/en/latest/api/scapy.sendrecv.html) — Scapy project, current. Accessed 2026-11-23.
- [Python Documentation](https://docs.python.org/3/) — Python Software Foundation, current. Accessed 2026-11-23.
- [Wireshark Display Filter Reference](https://www.wireshark.org/docs/dfref/) — Wireshark, current. Accessed 2026-11-23.
- [RFC 793: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793) — IETF, 1981. Accessed 2026-11-23.
- [NIST SP 800-94: Guide to Intrusion Detection and Prevention Systems](https://doi.org/10.6028/NIST.SP.800-94) — NIST, 2007. Accessed 2026-11-23.
