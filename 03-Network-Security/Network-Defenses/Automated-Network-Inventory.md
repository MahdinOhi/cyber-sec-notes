---
title: Automated Network Inventory
aliases:
  - Network Discovery Automation
  - Asset Discovery Script
tags:
  - network-security
  - automation
  - python
  - inventory
type: tool
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Automated Network Inventory

> [!info]+ Key idea
>
> An automated network inventory discovers which hosts exist on a network and records identifying details such as IP, MAC address, hostname, and operating system. You cannot defend assets you do not know about. A small Python script using ARP discovery and Nmap XML parsing can produce a reliable lab inventory and a baseline for detecting unknown devices.

## 1. Purpose and Use Cases

Inventory answers "what is on my network?" It supports:

- Asset management and vulnerability scope ([[Asset-Inventory]] in the system security domain).
- Detection of rogue or unknown devices, a key part of [[NAC-Implementation]].
- Change detection: a new MAC or host indicates a new device.
- Input to port auditing ([[Automated-Port-Auditing]]) and configuration auditing.

> [!warning]+ Active discovery warning
>
> Host discovery sends packets. The script below uses ARP requests on the local lab network, which are low impact, but it is still active. Run it only on `192.168.56.0/24`, `10.0.0.0/24`, or `172.16.0.0/16` inside an isolated lab. Never scan public or third-party networks. Take a VM snapshot before running new tooling.

## 2. Discovery Methods

- ARP scanning: sends ARP requests for each address in the local subnet. Only works on the same Layer 2 domain, but is fast and reliable for local hosts. See [[ARP]].
- ICMP sweep: sends pings; hosts may block ICMP.
- TCP SYN probe: sends SYN to common ports; more intrusive.
- Passive discovery: observes ARP, DHCP, and flow data without sending anything; slower but invisible. See [[Network-Telemetry]] and [[Flow-Monitoring]].

For a lab, ARP scanning with Scapy is the cleanest approach because it reveals both IP and MAC addresses.

## 3. Dependencies and Execution Requirements

```bash
# Purpose: prepare an isolated environment for the inventory script.
python3 -m venv ~/inventory-venv
source ~/inventory-venv/bin/activate
python -m pip install scapy
# Privileges: root or CAP_NET_RAW for ARP sending and sniffing.
# Target: lab interface on 192.168.56.0/24 only.
# Verification: ip -br link shows the interface name before running.
```

## 4. Complete Documented Script

```python
#!/usr/bin/env python3
"""Illustrative: ARP-based inventory of one authorised lab subnet.

Writes CSV with ip, mac, and vendor prefix. Scope is hard-limited to
192.168.56.0/24. Privileges: root or CAP_NET_RAW.
"""
import argparse
import csv
import ipaddress
from datetime import datetime, timezone
from scapy.all import ARP, Ether, srp

LAB_NET = ipaddress.ip_network("192.168.56.0/24")

def parse_args():
    parser = argparse.ArgumentParser(description="Lab ARP inventory")
    parser.add_argument("--iface", default="enp0s8", help="lab interface")
    return parser.parse_args()

def discover(iface):
    """Send one ARP request per lab address and collect replies."""
    target = str(LAB_NET.broadcast_address)
    # Broadcast ARP asks "who has the broadcast address?", which each
    # live host answers; Scapy's srp waits for those replies.
    request = Ether(dst="ff:ff:ff:ff:ff:ff") / ARP(pdst=target)
    answered, _ = srp(request, iface=iface, timeout=2, verbose=0)
    hosts = []
    for _, reply in answered:
        hosts.append((reply[ARP].psrc, reply[ARP].hwsrc))
    return sorted(hosts)

def write_csv(hosts, path):
    """Write inventory rows with a timestamp."""
    now = datetime.now(timezone.utc).isoformat()
    with open(path, "w", newline="", encoding="utf-8") as handle:
        writer = csv.writer(handle)
        writer.writerow(["timestamp_utc", "ip", "mac"])
        for ip, mac in hosts:
            writer.writerow([now, ip, mac])

def main():
    args = parse_args()
    hosts = discover(args.iface)
    out = f"inventory-{datetime.now(timezone.utc):%Y%m%d}.csv"
    write_csv(hosts, out)
    print(f"Discovered {len(hosts)} hosts on {LAB_NET}; wrote {out}")
    for ip, mac in hosts:
        print(f"  {ip:16} {mac}")

if __name__ == "__main__":
    main()
```

Line-by-line explanation of important parts:

- `LAB_NET = ipaddress.ip_network("192.168.56.0/24")` fixes the scope in code, so an accidental argument cannot widen it.
- `Ether(dst="ff:ff:ff:ff:ff:ff") / ARP(pdst=target)` builds a broadcast ARP request. Using the subnet broadcast address is a common trick that prompts all live hosts to reply; it sends one frame rather than hundreds.
- `srp(...)` sends at Layer 2 and receives replies. `timeout=2` bounds the wait; `verbose=0` keeps output clean.
- `answered, _ = srp(...)` returns pairs of sent/received packets; the second list (unanswered) is ignored here.
- `reply[ARP].psrc` and `.hwsrc` are the IP and MAC from each reply.
- `write_csv` uses `csv.writer` with `newline=""` to avoid blank lines on Windows.
- `timezone.utc` timestamps are unambiguous, which matters for later correlation.

Execution: `sudo ~/inventory-venv/bin/python inventory.py --iface enp0s8`. Expected output (illustrative):

```text
Discovered 3 hosts on 192.168.56.0/24; wrote inventory-20261123.csv
  192.168.56.1     08:00:27:aa:bb:01
  192.168.56.10    08:00:27:aa:bb:0a
  192.168.56.20    08:00:27:aa:bb:14
```

Errors: "interface not found" means a wrong `--iface`; "permission denied" means missing root capability; zero hosts means the interface is not on the lab network or hosts have firewalls. Verification: compare with `arp -a` or `ip neigh` on the same host. Security implications: ARP requests are visible on the local network; use only in the lab. Cleanup: delete the CSV if it contains sensitive test data, and remove the venv when finished.

## 5. Adding Hostnames and Operating System Guesses

Nmap can enrich the inventory with hostnames and OS guesses. Its XML output is designed for parsing.

```bash
# Purpose: run a gentle lab-only discovery with hostname and OS detection.
# Warning: -O sends crafted packets; lab only. Never scan public IPs.
sudo nmap -sn -O 192.168.56.0/24 -oX /tmp/lab-inventory.xml
# -sn disables port scanning, -O enables OS detection, -oX writes XML.
# Expected output (illustrative): "Nmap scan report for labclient (192.168.56.10)".
```

A Python parser for this XML is shown in [[Automated-Port-Auditing]]. OS detection is a guess and should be labelled as such in reports.

## 6. Detecting Unknown Devices

The real security value comes from comparing inventories over time.

```bash
# Purpose: compare two daily inventories to find new MAC addresses.
cut -d, -f3 inventory-20261122.csv | tail -n +2 | sort > /tmp/old.txt
cut -d, -f3 inventory-20261123.csv | tail -n +2 | sort > /tmp/new.txt
comm -13 /tmp/old.txt /tmp/new.txt
# Illustrative output: 08:00:27:de:ad:be  (a new device appeared).
```

A new MAC is a candidate rogue device. Correlate with DHCP logs ([[Network-Log-Analysis]]) to identify it, and with [[NAC-Implementation]] controls to prevent unauthorised access.

> [!important]+ Static inventory is also needed
>
> Discovery misses devices that are off or isolated. Maintain a static expected-inventory list from procurement or asset records and compare both directions: found-but-unexpected and expected-but-missing.

## 7. Detection and Mitigation

- Detection of unauthorised discovery: many ARP requests from one host can indicate a scanning tool. Defenders can monitor ARP rates or use Dynamic ARP Inspection.
- Mitigation of rogue devices: port security, 802.1X, and DHCP snooping, as covered by [[NAC-Implementation]].
- Detection of inventory tampering: store reports on a separate system and hash them so changes are visible.

## 8. Limitations

- ARP works only on the local Layer 2 domain; a script on one VLAN cannot see others.
- Hosts with firewalls may ignore ARP requests for the broadcast address.
- Spoofed MAC addresses produce misleading records.
- A one-time snapshot misses transient devices. Schedule regular runs.
- Cloud and virtual environments change MAC addresses frequently; interpret carefully.

## 9. Passive Inventory as a Complement

ARP scanning is active and misses powered-off or isolated hosts. Passive inventory observes traffic without sending anything. Zeek's `conn.log` contains source and destination addresses for every connection it sees, and its `dhcp.log` contains hostnames and MAC addresses from DHCP leases. Combining these sources produces an inventory that includes devices which never answer a probe.

A simple passive approach reads `conn.log` and extracts every address seen in a 24-hour window, then marks each as internal or external using the lab ranges. Addresses that appear as sources are likely hosts; addresses that appear only as destinations may be servers or external services.

```bash
# Purpose: harvest internal addresses seen in a Zeek log.
awk -F '\t' '$1 !~ /^#/ {print $3; print $5}' /tmp/zeeklogs/conn.log \
  | sort -u | grep '^192\.168\.56\.'
# Illustrative output:
# 192.168.56.1
# 192.168.56.10
# 192.168.56.20
```

The two methods disagree in useful ways. A host found by ARP but never seen in connections may be new or silent. A host seen in connections but not in an ARP scan may be on another VLAN. Investigating these differences is more valuable than trusting either list alone.

## 10. Worked Example: Detecting a Rogue Device

Scenario: a daily inventory shows an unfamiliar MAC address.

1. Compare today's CSV with yesterday's using `comm`, as shown in Section 6.
2. Look up the vendor prefix of the MAC address with a local OUI table if available; treat vendor as a hint, not proof, because MAC addresses can be spoofed.
3. Check DHCP logs for the lease event, which often includes a hostname.
4. Check Zeek `conn.log` for connections from that IP to see what it talked to.
5. Check switch port tables to find the physical port, if management access is available in the lab.
6. Decide whether it is an authorised new device, a lab VM you created, or an unknown device requiring investigation.
7. Mitigate in the lab by disabling the port or applying [[NAC-Implementation]] controls, then re-run the inventory to confirm removal.

This workflow turns a simple CSV difference into a complete detection and response exercise.

## 11. Common Mistakes

- Scanning a range that includes addresses outside the lab because a subnet mask was typed incorrectly.
- Treating an ARP reply as proof of a host's identity; spoofed responses are possible.
- Assuming a missing host is removed; it may simply be powered off or blocking ARP.
- Forgetting to timestamp reports, which makes change detection impossible.
- Storing inventories on the same host you are monitoring, so host failure loses the data.

## 12. Limitations of Discovery

Discovery is a snapshot, not a census. It cannot see hosts behind firewalls that drop probes, hosts on other Layer 2 domains when using ARP, or transient devices that appear briefly between runs. Combine scheduled active scans with passive observation and static asset records. State the method in every report so readers understand what "not found" means.

## References

- [Scapy Documentation](https://scapy.readthedocs.io/en/latest/) — Scapy project, current. Accessed 2026-11-23.
- [Nmap Reference Guide](https://nmap.org/book/man.html) — Nmap Project, current. Accessed 2026-11-23.
- [Nmap XML Output Format](https://nmap.org/book/output-formats-xml-output.html) — Nmap Project, current. Accessed 2026-11-23.
- [RFC 826: Ethernet Address Resolution Protocol](https://www.rfc-editor.org/rfc/rfc826) — IETF, 1982. Accessed 2026-11-23.
- [Python Documentation: csv module](https://docs.python.org/3/library/csv.html) — Python Software Foundation, current. Accessed 2026-11-23.
