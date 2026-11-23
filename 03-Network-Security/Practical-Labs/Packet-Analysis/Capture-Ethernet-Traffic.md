---
title: Capturing Ethernet Traffic
aliases:
  - Ethernet Capture Lab
  - Frame Capture Lab
  - Capturing Ethernet Frames
tags:
  - network-security
  - packet-analysis
  - ethernet
  - wireshark
  - lab
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Capturing Ethernet Traffic

> [!info]+ Key idea
>
> Ethernet is the data-link protocol that moves frames between devices on the same local network. Capturing those frames with Wireshark or `tcpdump` on a network you own lets you see exactly what a defender sees, but a capture driver must first copy frames from the network interface into a buffer before any tool can decode them.

## Title

Capturing Ethernet Frames on an Isolated Lab Network with Wireshark and tcpdump

## Objective

You will capture real Ethernet frames on a private, isolated virtual network, open them in Wireshark, and identify the fields of an Ethernet II frame (destination MAC, source MAC, EtherType, and payload). You will compare a live capture with a prepared packet capture (PCAP, a saved file of recorded frames) and explain what a network defender observes during normal versus abnormal link-layer activity.

## Difficulty

Beginner to Intermediate. You need basic familiarity with the OSI model and IP addressing, but no prior capture experience is assumed.

## Learning Outcomes

- [ ] Capture Ethernet frames on an isolated host-only network using Wireshark and `tcpdump`.
- [ ] Identify the destination MAC, source MAC, EtherType, and payload fields in a captured frame.
- [ ] Explain the difference between a capture filter and a display filter.
- [ ] Describe the role of the capture driver and promiscuous mode.
- [ ] Distinguish normal broadcast and unicast frames from abnormal link-layer traffic a defender would investigate.
- [ ] Save, verify, and clean up capture files safely.

## Prerequisites

Read these theory notes first:

- [[OSI-Model]] — why a frame has several stacked headers.
- [[IP]] and [[ARP]] — which addresses live at Layer 3 and Layer 2.
- [[Data-Encapsulation-and-Decapsulation]] — how an IP packet is wrapped inside an Ethernet frame.
- The Wireshark installation lab in `01-Networking-Fundamentals/Practical-Labs/Wireshark/` for tool setup.

Software needed: Wireshark 4.x, `tcpdump`, and `tshark` on an Ubuntu 24.04 analysis VM. No internet access is required during the lab.

## Required Tools

| Tool | Purpose | Assumption |
|---|---|---|
| Wireshark 4.x | Graphical capture and decoding | Installed on the analysis VM |
| `tshark` | Command-line equivalent of Wireshark | From the `wireshark` package |
| `tcpdump` | Lightweight command-line capture using libpcap | Version 4.99 or later |
| VirtualBox or VMware | Host-only/internal virtual network | Snapshot capability available |

## Lab Environment

Use three virtual machines on a host-only or internal network that has no bridge to your physical or production network. Take a snapshot of every VM before starting. All addresses come from the private range `192.168.56.0/24`. Use the dummy credential `labuser` / `Lab-Only-Password-123` only inside these VMs. A prepared PCAP file is stored on the analysis VM so the lab can be completed even without generating live traffic.

> [!warning]+ Authorized use only
>
> Capture only on a network you own or are explicitly authorized to monitor. Never capture third-party traffic, never bridge the lab to a production network, and never scan public IP addresses. If you are on a shared network, use the prepared PCAP instead of a live capture.

## Network Topology

```mermaid
flowchart LR
    A["Analysis VM 192.168.56.10<br/>Wireshark + tcpdump"]
    B["Client VM 192.168.56.20"]
    C["Server VM 192.168.56.30"]
    SW["Isolated host-only switch<br/>192.168.56.0/24"]
    R["Lab router 192.168.56.1<br/>no upstream link"]
    A --- SW
    B --- SW
    C --- SW
    SW --- R
    A -.->|"prepared PCAP<br/>ethernet-lab.pcapng"| A
```

The analysis VM is attached to the same isolated segment as the client and server, so it sees frames addressed to those hosts. The router has no upstream link, which guarantees traffic cannot leave the lab. The prepared PCAP is a fallback that reproduces the same frames without any live capture.

## IP Addressing Plan

| Device | Role | IP address | Example MAC address | Notes |
|---|---|---|---|---|
| Lab router | Default gateway (lab only) | 192.168.56.1 | 02:00:00:00:00:01 | No physical uplink |
| Analysis VM | Capture and decode | 192.168.56.10 | 02:00:00:00:00:0A | Runs Wireshark and `tcpdump` |
| Client VM | Traffic generator | 192.168.56.20 | 02:00:00:00:00:14 | Sends ping and web requests |
| Server VM | Traffic receiver | 192.168.56.30 | 02:00:00:00:00:1E | Runs a local test service |
| Lab network | Isolated segment | 192.168.56.0/24 | — | Host-only, never bridged |

All MAC addresses above are locally administered example values (the `02` prefix) and are illustrative, not real hardware addresses.

## Safety Requirements

- Work only inside the isolated `192.168.56.0/24` host-only network.
- Take a VM snapshot before the first capture and restore it during cleanup.
- Use only the dummy credential `labuser` / `Lab-Only-Password-123`.
- Never scan public IPs, intercept third-party traffic, or bridge the lab adapter to a production network.
- Use prepared PCAPs if live capture is not explicitly authorized.
- Promiscuous mode is enabled only on the analysis VM's lab interface and only for this exercise.

## Initial Configuration

1. Power on all three VMs and confirm each has an address in `192.168.56.0/24` with `ip -4 addr show` (Linux) or `ipconfig` (Windows).
2. On the analysis VM, confirm the capture interface name (for example `eth0` or `enp0s8`) with `ip link show`.
3. On the client VM, start a harmless traffic generator, such as repeated pings to the server: `ping 192.168.56.30`.
4. Create a working directory for captures: `mkdir -p ~/lab-captures`.
5. Copy the prepared file `ethernet-lab.pcapng` into `~/lab-captures/`.
6. Confirm you can read the prepared file: `tshark -r ~/lab-captures/ethernet-lab.pcapng -c 5`.

## Step-by-Step Procedure

1. On the analysis VM, launch Wireshark from the application menu or with `sudo wireshark` if your user is not in the `wireshark` group.
2. Select the lab interface only (for example `eth0`), never a production adapter, and click Start.
3. While the capture runs, let the client ping the server for about ten seconds.
4. Stop the capture with the red square button.
5. In the packet list, find an ARP frame and a frame whose Info column shows an ICMP echo request. Click each one.
6. In the packet details pane, expand the Ethernet II section and read the destination MAC, source MAC, and Type fields.
7. Compare what you see with the prepared PCAP: open `ethernet-lab.pcapng` with File → Open and repeat step 6.
8. Apply the display filter `eth` to show only frames with an Ethernet header, then clear it with the filter bar's clear button.
9. Save your live capture with File → Save As as `~/lab-captures/my-ethernet.pcapng`.
10. Write down three observations: a broadcast frame, a unicast frame, and any frame you cannot immediately explain.

## Commands

Every command below runs on the analysis VM against the lab interface only.

```bash
# Show capture-capable interfaces and confirm the lab adapter name
ip link show

# Capture 20 frames on the lab interface and write them to a file
sudo tcpdump -i eth0 -c 20 -w ~/lab-captures/live-ethernet.pcap

# Read the saved capture back without capturing again (verification)
tcpdump -r ~/lab-captures/live-ethernet.pcap -n -e

# Use tshark to list Ethernet source, destination, and EtherType
tshark -r ~/lab-captures/live-ethernet.pcap -T fields \
  -e eth.src -e eth.dst -e eth.type
```

Purpose and syntax:

- `tcpdump -i eth0` selects interface `eth0`. Using the wrong interface is the most common mistake; verify with `ip link show` first.
- `-c 20` stops after 20 packets so the capture cannot grow without bound.
- `-w <file>` writes raw frames to a PCAP file for later study.
- `-r <file>` reads a saved file instead of capturing live. `-n` disables name resolution (faster, no DNS noise), and `-e` prints the link-layer header, which is how you see MAC addresses.
- `tshark -T fields -e <field>` prints only selected fields; `eth.src`, `eth.dst`, and `eth.type` are display-filter field names for the Ethernet header.
- Privileges: live capture needs root or membership of the `wireshark` group; reading a saved file does not.
- Expected errors: `tcpdump: eth0: No such device` means the interface name is wrong; `permission denied` means you need `sudo`.

```text
# Example output (illustrative), tcpdump 4.99 reading a lab capture
reading from file live-ethernet.pcap, link-type EN10MB (Ethernet)
12:00:00.000000 02:00:00:00:00:14 > ff:ff:ff:ff:ff:ff, ethertype ARP (0x0806), length 42:
    Who has 192.168.56.30? Tell 192.168.56.20
12:00:00.001120 02:00:00:00:00:1e > 02:00:00:00:00:14, ethertype ARP (0x0806), length 60:
    192.168.56.30 is at 02:00:00:00:00:1e
```

Wireshark capture filters use BPF (Berkeley Packet Filter) syntax and run before storage; display filters use Wireshark syntax and only hide rows on screen.

```text
# Capture filters (BPF, set before starting capture)
ether host 02:00:00:00:00:14   # frames to or from one MAC address
arp                            # only ARP frames
ether broadcast                # only broadcast frames

# Display filters (Wireshark syntax, typed in the filter bar)
eth.addr == 02:00:00:00:00:14  # frames whose source or destination is that MAC
eth.type == 0x0806             # ARP frames
eth.dst == ff:ff:ff:ff:ff:ff    # broadcast frames
```

Each filter must be typed into the correct bar: putting a display filter into the capture box (or the reverse) either captures nothing or produces a syntax error. Verification is simple: the packet count should drop to only matching frames.

## Scripts

This short Bash script captures a fixed number of frames, then prints a per-frame summary. It uses only lab addresses and a bounded packet count.

```bash
#!/usr/bin/env bash
# Capture a bounded number of lab frames and summarise their Ethernet headers.
set -euo pipefail
IFACE="eth0"                       # change only if your lab adapter differs
OUT="$HOME/lab-captures/script-capture.pcap"
COUNT=30

sudo tcpdump -i "$IFACE" -c "$COUNT" -w "$OUT"
echo "Captured $COUNT frames on $IFACE"
tshark -r "$OUT" -T fields -e frame.number -e eth.src -e eth.dst -e eth.type
```

Explanation: `set -euo pipefail` makes the script fail on errors; the variables keep the interface, output path, and count in one place; `tcpdump` is bounded by `-c`; `tshark` then reads the file back so you can verify what was recorded. Run with `bash capture-ethernet.sh`. If `IFACE` is wrong, the script stops immediately because of `set -e`.

## Expected Output

Your live capture should contain mostly ARP frames at the start (the client resolving the server's MAC address) followed by ICMP echo request and reply frames. Illustrative packet list:

| No. | Time | Source | Destination | Protocol | Length | Info |
|---|---|---|---|---|---|---|
| 1 | 0.000000 | 02:00:00:00:00:14 | Broadcast | ARP | 42 | Who has 192.168.56.30? Tell 192.168.56.20 |
| 2 | 0.001120 | 02:00:00:00:00:1e | 02:00:00:00:00:14 | ARP | 60 | 192.168.56.30 is at 02:00:00:00:00:1e |
| 3 | 0.002300 | 192.168.56.20 | 192.168.56.30 | ICMP | 98 | Echo (ping) request |
| 4 | 0.002800 | 192.168.56.30 | 192.168.56.20 | ICMP | 98 | Echo (ping) reply |

Exact values differ on every run; the structure is what matters. The Analysis VM may also see broadcast frames from the virtual switch. If your interface is in promiscuous mode you may see frames not addressed to it; that is expected on a shared segment.

## Packet-Level Explanation

An Ethernet II frame (defined by IEEE 802.3 and the Ethernet II framing used for IP) has these fields. Wireshark normally shows only the fields from Destination onward, because the preamble, start delimiter, and frame check sequence are usually handled by the network interface and not delivered to the capture driver.

| Field | Size (bytes) | Meaning |
|---|---|---|
| Preamble | 7 | Alternating bits that synchronise the receiver clock |
| Start Frame Delimiter | 1 | Marks the start of the frame (`10101011`) |
| Destination MAC | 6 | Unicast, multicast, or broadcast (`ff:ff:ff:ff:ff:ff`) address |
| Source MAC | 6 | Hardware address of the sending interface |
| EtherType / Length | 2 | Identifies the payload protocol, e.g. `0x0800` IPv4, `0x0806` ARP |
| Payload | 46–1500 | The encapsulated upper-layer data (IP packet, ARP message, etc.) |
| Frame Check Sequence | 4 | CRC used by the receiver to detect corruption |

In the captured ARP request above, the destination is the broadcast address because the sender does not yet know the target's MAC address. The reply is unicast to the requester's MAC. This is normal behaviour described in [[ARP]] and RFC 826. A defender expects broadcast ARP requests to be followed quickly by a unicast reply, and expects each IP address to map consistently to one MAC address.

Abnormal link-layer activity includes a single IP address answered by multiple MAC addresses (a possible ARP spoofing attempt), an unusually high rate of broadcast frames (possible flooding or a loop), or frames with a source MAC that changes rapidly (possible MAC spoofing). None of these are performed in this lab; you only learn to recognise the pattern. A defender investigates by filtering with `eth.dst == ff:ff:ff:ff:ff:ff` to measure broadcast volume and by comparing ARP traffic against a known-good baseline from [[Network-Reconnaissance]] notes.

## Security Analysis

Capturing at the link layer reveals information that higher-layer tools hide: MAC addresses, broadcast behaviour, and the ARP mapping between IP and MAC. This is why switches limit what each port sees and why attackers use spoofing to redirect traffic. For defenders, a PCAP is a source of evidence: it records what actually crossed the wire, including malformed frames that an application log would never mention. The limitation is that on a switched network you only see your own traffic and broadcasts unless a monitor port or tap is configured, and encryption at higher layers hides payload content even though headers remain visible. Always keep captures on access-controlled storage because they may contain sensitive data.

## Verification

1. Run `tcpdump -r ~/lab-captures/live-ethernet.pcap -n -e` and confirm the file contains both ARP and ICMP frames.
2. In Wireshark, set the display filter `eth.type == 0x0806`; only ARP frames should remain. Clear the filter and set `icmp`; only ping frames should remain.
3. Confirm the destination MAC of the ARP request is `ff:ff:ff:ff:ff:ff` and that the reply is unicast to the client's MAC.
4. Compare your live results with the prepared PCAP and note any differences in frame count or timing.

## Troubleshooting

- No frames appear: confirm the client is generating traffic and that you selected the lab interface, not the loopback interface.
- Permission denied: add your user to the `wireshark` group and log out and back in, or use `sudo` for the lab only.
- Only your own traffic is visible: this is normal on a switch; the client's ping to the server still produces ARP broadcasts you can see.
- `tshark` shows no fields: the field name may be misspelled; check the Wireshark display filter reference.
- The capture file grows too large: always use `-c` or stop manually after a fixed time.

## Cleanup

1. Stop the client ping and any test service on the server.
2. Disable promiscuous mode on the analysis interface if you changed it.
3. Delete the temporary files with `rm ~/lab-captures/live-ethernet.pcap ~/lab-captures/script-capture.pcap` if they are no longer needed, or move them to your evidence folder.
4. Restore each VM to the snapshot taken before the lab.
5. Confirm no capture process is running: `pgrep -a tcpdump` should return nothing.

## Questions

1. Why does an ARP request use a broadcast destination while the reply is unicast?
2. What does the EtherType value `0x0800` tell Wireshark about the payload?
3. Explain why a capture filter is irreversible but a display filter is not.
4. What would a defender conclude if one IP address appeared with two different source MAC addresses in ARP traffic?
5. Why might the preamble and frame check sequence not appear in a Wireshark capture?

## References

- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark Team, current stable 4.x, Accessed 2026-11-23.
- [Wireshark Display Filter Reference](https://www.wireshark.org/docs/dfref/) — Wireshark Team, current, Accessed 2026-11-23.
- [tcpdump man page](https://www.tcpdump.org/manpages/tcpdump.1.html) — tcpdump project, version 4.99 or later, Accessed 2026-11-23.
- [IEEE 802.3 standard information](https://standards.ieee.org/ieee/802.3/6871/) — IEEE, current, Accessed 2026-11-23.
- [RFC 826: An Ethernet Address Resolution Protocol](https://www.rfc-editor.org/rfc/rfc826) — D. C. Plummer, IETF, November 1982, Accessed 2026-11-23.
- [Wireshark Wiki: CaptureFilters](https://wiki.wireshark.org/CaptureFilters) — Wireshark community, current, Accessed 2026-11-23.
