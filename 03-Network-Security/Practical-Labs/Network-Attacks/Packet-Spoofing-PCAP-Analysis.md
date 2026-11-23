---
title: Packet Spoofing PCAP Analysis Lab
aliases:
  - Spoofed Packet Analysis Lab
  - Source Address Forgery Analysis
tags:
  - network-security
  - network-attacks
  - ip-spoofing
  - pcap
  - lab
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Packet Spoofing PCAP Analysis Lab

> [!info]+ Key idea
>
> Packet spoofing means putting a false source address (or other identifying field) in a packet so it appears to come from somewhere else. In this lab you analyse a prepared capture, look for signs of forged source addresses and mismatched MAC/IP pairs, write a small Python detector, and then configure antispoofing defences on a lab router.

## Title

Analysing a prepared capture for spoofed packets: TTL and MAC/IP inconsistency checks, a Python detector, and ingress filtering as mitigation.

## Objective

By the end of this lab you will be able to:

1. Describe the IPv4 header fields that a spoofer must choose and which ones betray a forgery.
2. Use Wireshark and TShark to find suspicious source addresses in a prepared PCAP.
3. Explain how TTL, IP ID, MAC-to-IP mapping, and TCP behaviour reveal spoofing.
4. Write a Python script with Scapy that flags packets whose source address is outside the expected lab range.
5. Mitigate spoofing with ingress filtering (BCP 38 / RFC 2827) and unicast reverse-path forwarding (uRPF) on a lab router.

The theory behind this exercise is in [[IP-Spoofing]], [[IP]], and [[Packet-Sniffing]].

## Difficulty

Intermediate to advanced. You should understand IPv4 headers, be comfortable with TShark display filters, and be able to read a short Python script. No attack packets are sent in this lab.

## Learning Outcomes

After this lab you can identify the observable artefacts of source-address forgery, distinguish a genuinely spoofed packet from a misconfigured host, build a repeatable detector script, and describe the router configuration that prevents forged source addresses from leaving a network. You will also understand why antispoofing must be deployed at the network edge to be effective.

## Prerequisites

- [[IP]] and [[Subnetting-Fundamentals]] from `01-Networking-Fundamentals/`, including IPv4 header layout and TTL.
- [[ARP]] to understand the relationship between IP and MAC addresses on a LAN.
- Python 3.11+ basics and Scapy installed in a virtual environment, as in [[ARP-Spoofing-Lab]].
- Basic Wireshark/TShark usage.

## Required Tools

- One Ubuntu 24.04 LTS VM on a host-only network, user `labuser` / `Lab-Only-Password-123`.
- A prepared capture `spoofing-lab.pcap` from the instructor, containing normal traffic from `192.168.56.0/24` plus a small number of packets with forged source addresses such as `10.0.0.99` and `192.168.56.10` carrying the wrong MAC.
- TShark, Wireshark, Python 3.11+ with Scapy, and a text editor.
- Optional: Cisco IOS 15.x in Packet Tracer/GNS3 for the antispoofing configuration.

## Lab Environment

> [!warning]+ Isolation is mandatory
>
> Analyse only the prepared capture. Do not transmit any packet from this lab. Take a snapshot (`spoof-lab-clean`) before changing router configuration. Use only `192.168.56.0/24` and the dummy credentials `labuser` / `Lab-Only-Password-123`. Never target a public IP, capture third-party traffic, or apply antispoofing rules to a real production router as part of this exercise. The forged source addresses in the capture are fictional lab values.

The prepared PCAP mixes three traffic classes: normal lab traffic, packets with source addresses outside the lab subnet, and packets whose Ethernet source MAC does not match the legitimate owner of the claimed IP. Your job is to separate them.

## Network Topology

```mermaid
flowchart LR
    subgraph PCAP["Prepared capture spoofing-lab.pcap"]
        N["Normal host<br/>192.168.56.20 / MAC-B"] --> CAP["Capture point<br/>192.168.56.10"]
        F["Forged source IP<br/>10.0.0.99"] --> CAP
        M["Wrong MAC for<br/>192.168.56.10"] --> CAP
    end
    CAP --> AN["TShark + Python detector"]
    AN --> RPT["Findings report"]
    RPT --> FW["Antispoofing config<br/>on lab router"]
```

The capture point sees all three classes because the VMs share a broadcast domain. The detector compares each packet's claimed identity against a known-good inventory.

## IP Addressing Plan

| Identity in capture | Expected MAC | Suspicion trigger | Notes |
|---|---|---|---|
| `192.168.56.20` | `08:00:27:BB:00:20` | none | Normal lab host |
| `192.168.56.30` | `08:00:27:CC:00:30` | none | Normal lab host |
| `192.168.56.10` | `08:00:27:AA:00:10` | different MAC seen | Claimed IP with wrong MAC |
| `10.0.0.99` | arbitrary | outside `192.168.56.0/24` | Forged source address |
| Capture host | `192.168.56.10` | — | Analysis VM only |

All expected addresses are inside `192.168.56.0/24`; the `10.0.0.99` value exists only as a forged field inside the prepared file.

## Safety Requirements

- Keep the analysis VM on a host-only adapter with no route to a production network.
- Snapshot before any configuration change and restore afterwards.
- Work on a read-only copy of the PCAP; keep the original untouched and note its SHA-256 hash.
- Do not run a packet generator. This lab never transmits spoofed traffic.
- Do not apply the router configuration to equipment outside the lab, and never test against public IPs or third-party systems.
- The dummy credentials `labuser` / `Lab-Only-Password-123` are for lab VMs only.

## Initial Configuration

Copy the evidence and inspect its metadata:

```bash
# Purpose: create a workspace and fingerprint the prepared capture.
mkdir -p ~/spoof-lab
cp /path/to/spoofing-lab.pcap ~/spoof-lab/spoofing-lab.pcap
sha256sum ~/spoof-lab/spoofing-lab.pcap
capinfos ~/spoof-lab/spoofing-lab.pcap | head -20
```

`sha256sum` gives a hash for the evidence log. `capinfos` reports packet count and duration so you know the capture is not empty. Expected output includes a 64-character hex string and `Number of packets: ...`. If `capinfos` is missing, install `wireshark-common`.

Prepare the Python environment:

```bash
# Purpose: install Scapy for offline PCAP parsing.
python3 -m venv ~/spoof-venv
source ~/spoof-venv/bin/activate
python -m pip install scapy
python -c "import scapy; print(scapy.__version__)"
```

Expected output is a version string such as `2.5.0`. If `pip` is unavailable, install `python3-venv` with `sudo apt install python3-venv`.

## Step-by-Step Procedure

1. Open `~/spoof-lab/spoofing-lab.pcap` in Wireshark. Apply `ip.src == 10.0.0.99` and confirm packets whose source is outside the lab subnet.
2. Apply `ip.src == 192.168.56.10 && eth.src != 08:00:27:AA:00:10` to find a packet claiming a lab IP but carrying the wrong MAC.
3. Use TShark to list the top source addresses and their counts.
4. Compare TTL values for the same source: `tshark -r FILE -Y "ip.src==10.0.0.99" -T fields -e ip.ttl`. A TTL that differs from the lab hosts' typical value (usually 64 for Linux) suggests the packet was generated elsewhere or deliberately altered.
5. Compare IP ID values: constant or sequential IDs across many sources can indicate a single generator, while RFC 6864 recommends unpredictable IDs.
6. Detection exercise: run the Python detector (see Scripts) and record which packets it flags. For each flag, decide whether it is spoofing or a plausible misconfiguration.
7. Mitigation exercise: on a Cisco lab router, configure a standard ACL permitting only `192.168.56.0/24` as source on the LAN-facing interface (ingress filtering), and enable uRPF. Verify with `show access-lists` and `show ip interface`.
8. Capture a normal lab ping after the configuration and confirm it is still forwarded; no spoofed test traffic is generated.

## Commands

| Command | Purpose | Syntax and key flags | Privileges | Expected output / errors |
|---|---|---|---|---|
| `tshark -r FILE -Y FILTER` | Read and filter a capture | `-r` file, `-Y` display filter | User | Matching packet summary lines |
| `tshark -r FILE -T fields -e FIELD` | Extract fields | `-e ip.src`, `-e ip.ttl`, `-e eth.src`, `-e ip.id` | User | One value per packet per line |
| `sort | uniq -c | sort -rn` | Count occurrences | Standard Unix tools | Sorted counts for top talkers |
| `capinfos FILE` | Show capture metadata | File path | User | Packet count, duration, link type |
| `python3 detector.py FILE` | Run the Python detector | Script then PCAP path | User (venv active) | Flagged packet lines |
| Cisco `ip access-group` | Apply an ACL to an interface | Interface config mode, `in` for inbound | Privileged EXEC | Verify with `show ip interface` |
| Cisco `ip verify unicast source reachable-via rx` | Enable strict uRPF | Interface config mode | Privileged EXEC | Drops packets whose source is not reachable via the incoming interface |

Verification: after the ACL and uRPF are applied, `show access-lists` shows increasing match counters for normal traffic and deny hits only if a forged packet arrives (none are sent in this lab), and a normal `ping` from a lab host still succeeds.

## Scripts

Save as `~/spoof-lab/detect_spoof.py`. It reads a PCAP offline and flags sources outside the lab range or a known MAC/IP mismatch.

```python
#!/usr/bin/env python3
# Authorized lab use only: offline analysis of a prepared capture.
import sys
from scapy.all import IP, Ethernet, rdpcap

LAB_NET = "192.168.56.0/24"
KNOWN_MAC = {
    "192.168.56.10": "08:00:27:aa:00:10",
    "192.168.56.20": "08:00:27:bb:00:20",
    "192.168.56.30": "08:00:27:cc:00:30",
}

def in_lab(ip):
    return ip.startswith("192.168.56.")

def main(path):
    pkts = rdpcap(path)
    flagged = 0
    for i, pkt in enumerate(pkts, 1):
        if not (pkt.haslayer(IP) and pkt.haslayer(Ethernet)):
            continue
        src = pkt[IP].src
        mac = pkt[Ethernet].src.lower()
        reasons = []
        if not in_lab(src):
            reasons.append(f"source {src} outside {LAB_NET}")
        if src in KNOWN_MAC and mac != KNOWN_MAC[src]:
            reasons.append(f"MAC {mac} does not match known owner of {src}")
        if reasons:
            flagged += 1
            print(f"packet {i}: {'; '.join(reasons)}")
    print(f"Total packets: {len(pkts)}, flagged: {flagged}")

if __name__ == "__main__":
    if len(sys.argv) != 2:
        sys.exit("usage: python3 detect_spoof.py CAPTURE.pcap")
    main(sys.argv[1])
```

Explanation: `rdpcap()` loads the file without putting an interface into promiscuous mode, so nothing is transmitted. `in_lab()` checks the source prefix, and `KNOWN_MAC` encodes the lab inventory you recorded earlier. Expected output is one line per flagged packet and a summary such as `Total packets: 500, flagged: 7`. A common error is `ImportError: No module named scapy` — activate the virtual environment first.

Cisco antispoofing configuration (illustrative IOS 15.x):

```cisco
conf t
ip access-list standard LAB-SOURCES
 permit 192.168.56.0 0.0.0.255
 deny any
interface GigabitEthernet0/0
 description TO-LAB-LAN
 ip access-group LAB-SOURCES in
 ip verify unicast source reachable-via rx
end
show access-lists
show ip interface GigabitEthernet0/0
```

Explanation: the standard ACL permits only the lab subnet as a source and denies everything else. Applied with `ip access-group ... in` on the LAN interface, it blocks forged sources at entry (ingress filtering, RFC 2827). `ip verify unicast source reachable-via rx` enables strict uRPF, which drops a packet if the router's routing table cannot reach the source via the interface the packet arrived on.

## Expected Output

Illustrative TShark output (Wireshark 4.x, prepared capture):

```text
Top source addresses:
     12 192.168.56.20
      9 192.168.56.30
      7 10.0.0.99
      3 192.168.56.10

Suspicious TTL values:
TTL 64 -> normal lab hosts
TTL 32 -> 10.0.0.99 (unexpected for this lab)
```

Illustrative detector output:

```text
packet 118: source 10.0.0.99 outside 192.168.56.0/24
packet 119: MAC 08:00:27:de:ad:be does not match known owner of 192.168.56.10
Total packets: 500, flagged: 7
```

If the detector flags nothing, you are analysing the wrong capture or your `KNOWN_MAC` values do not match the file; inspect with `tshark -T fields -e eth.src -e ip.src | sort -u`.

## Packet-Level Explanation

IPv4 is defined by RFC 791. The header fields most useful for spotting forgery are listed below.

| IPv4 field | Size | Normal lab value | Suspicious value |
|---|---|---|---|
| Version / IHL | 4 bits each | `4` / `5` | unusual IHL suggests options |
| DSCP/ECN | 1 byte | `0` | arbitrary marking |
| Total length | 2 bytes | consistent with payload | inconsistent values |
| Identification (IP ID) | 2 bytes | varying per RFC 6864 | constant or predictable |
| Flags / fragment offset | 3 + 13 bits | DF set, offset `0` | unexpected fragmentation |
| TTL | 1 byte | `64` from Linux hosts | `32`, `128`, or varying |
| Protocol | 1 byte | `6` TCP, `17` UDP, `1` ICMP | as expected |
| Header checksum | 2 bytes | valid | valid even when forged |
| Source address | 4 bytes | within `192.168.56.0/24` | `10.0.0.99` or another IP |
| Destination address | 4 bytes | lab host | lab host |

A spoofed packet can have a perfectly valid checksum, so checksum validation alone does not detect forgery. The useful signals are contextual: a source address outside the assigned range, a TTL inconsistent with the rest of the lab, a MAC that does not match the claimed IP, or an IP ID pattern that reveals a single generator. Normal behaviour is a consistent identity across fields; abnormal behaviour is an inconsistency between them. Defensively, ingress filtering (RFC 2827/BCP 38) stops a network from emitting packets with source addresses it does not own, while uRPF checks the reverse path on the incoming interface. Both must be deployed at edges to be effective, and both can break legitimate traffic in asymmetric routing environments if applied carelessly.

## Security Analysis

The root cause is that classic IP does not verify that a packet's source address matches the sender. Prerequisites are the ability to craft packets and, for responses to reach the attacker, either on-path placement or blind techniques. Impact includes hiding the attacker's identity, bypassing IP-based access controls, and enabling reflection/amplification attacks. In this lab the forged packets are evidence only; nothing is transmitted.

Detection combines packet-level consistency checks with inventory data and flow telemetry. A single mismatch is weak evidence — a host may have a new MAC after a hardware change — but multiple signals together are strong. Mitigation at the edge (ingress filtering, uRPF) prevents a network from being a source of spoofed traffic; mitigation at the destination is harder because the packet has already traversed the internet. Operationally, BCP 38 deployment is a shared responsibility: every network must filter its own egress for the whole internet to benefit.

## Verification

- Wireshark shows packets with `ip.src == 10.0.0.99` and a TTL inconsistent with the lab hosts.
- TShark shows `192.168.56.10` appearing with more than one Ethernet source MAC.
- `python3 detect_spoof.py spoofing-lab.pcap` prints at least two flagged packets and a nonzero flagged count.
- `show access-lists` on the lab router shows the `LAB-SOURCES` ACL attached inbound to `GigabitEthernet0/0`.
- `show ip interface GigabitEthernet0/0` confirms uRPF is enabled, and a normal lab ping still succeeds.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Detector flags zero packets | Wrong MAC inventory or wrong file | Re-read `ip.src`/`eth.src` with TShark and update `KNOWN_MAC` |
| `rdpcap` raises an error | Corrupt or truncated capture | Re-copy the original PCAP and verify with `capinfos` |
| No suspicious TTLs visible | Capture filtered on export | Ask the instructor for the unfiltered evidence file |
| uRPF drops legitimate traffic | Asymmetric routing on the lab router | Use loose mode (`reachable-via any`) or disable on the lab only |
| ACL counters show no matches | ACL applied to wrong interface or direction | Check `show ip interface` and reapply with `in` |

## Cleanup

1. In Packet Tracer/GNS3, remove `ip access-group` and `ip verify unicast source reachable-via rx` from the lab interface, or close without saving.
2. Remove the virtual environment: `deactivate` then `rm -rf ~/spoof-venv`.
3. Delete `~/spoof-lab/detect_spoof.py` and the capture copy if not needed for a report; keep the original evidence file as supplied.
4. Shut down the VM and restore the `spoof-lab-clean` snapshot.
5. Confirm no interface was ever set to promiscuous mode during the lab by checking that no capture process remains: `pgrep -a tshark` should print nothing.

## Questions

1. Why does a valid header checksum not prove a source address is genuine?
2. Which two fields would you compare to link an IP address to a physical host on a LAN?
3. Why does uRPF with `rx` fail in networks with asymmetric routing?
4. Why must ingress filtering be applied at the network edge?
5. How would you tell a deliberate spoof from a host that was simply reconfigured?

## References

- [RFC 791: Internet Protocol](https://www.rfc-editor.org/rfc/rfc791) — IETF, 1981. Accessed 2026-11-23.
- [RFC 2827 / BCP 38: Network Ingress Filtering](https://www.rfc-editor.org/rfc/rfc2827) — IETF, 2000. Accessed 2026-11-23.
- [RFC 6864: Updated Specification of the IPv4 ID Field](https://www.rfc-editor.org/rfc/rfc6864) — IETF, 2013. Accessed 2026-11-23.
- [Scapy documentation](https://scapy.readthedocs.io/en/latest/) — Scapy project, current. Accessed 2026-11-23.
- [TShark man page](https://www.wireshark.org/docs/man-pages/tshark.html) — Wireshark, current. Accessed 2026-11-23.
- [Cisco: Unicast Reverse Path Forwarding Configuration Guide](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/sec_data_urpf/configuration/15-2mt/sec-data-urpf-15-2mt-book.html) — Cisco Systems, IOS 15.x. Accessed 2026-11-23.
