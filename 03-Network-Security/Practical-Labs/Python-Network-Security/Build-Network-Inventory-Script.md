---
title: "Lab: Build a Network Inventory Script"
aliases:
  - Inventory Script Lab
  - Python Network Inventory
tags:
  - network-security
  - python
  - lab
  - automation
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Lab: Build a Network Inventory Script

> [!info]+ Key idea
>
> You cannot defend what you cannot see. An inventory script sends ARP requests across a lab subnet and lists every device that answers, turning a vague network into a concrete table of IP and MAC addresses. The technique is active discovery, so it must be limited to a network you own.

> [!warning]+ Authorized scanning only
>
> Scan ONLY `192.168.56.0/24` in your isolated host-only lab. Never run this script against a network you do not own or a public range. Confirm the interface is attached to the lab network before starting. Do not use the results to target any device outside the lab.

## Title

Build a Network Inventory Script: ARP Discovery with Scapy

## Objective

You will write a complete Python program that uses Scapy to send ARP requests to every host in `192.168.56.0/24`, collect the ARP replies, and print a sorted inventory of live hosts with IP, MAC, and a vendor guess from a small local OUI (Organisationally Unique Identifier — the first three bytes of a MAC that identify a manufacturer) table. You will also write the inventory to a CSV file and explain every important line.

## Difficulty

Intermediate. You need Python basics (functions, dictionaries, loops) and the ARP concept from `[[ARP]]` in `01-Networking-Fundamentals/` and [[ARP-Spoofing]] in this domain.

## Learning Outcomes

After completing this lab you will be able to:

- Explain how an ARP request/reply reveals which IP addresses are live on a local network.
- Build a Python virtual environment and install Scapy.
- Send and receive ARP packets with Scapy, using `srp()` at Layer 2.
- Parse responses into a structured inventory and write it to CSV.
- Use the standard-library `logging` module for operational messages.
- Explain the ethical boundary of active discovery and when passive inventory is preferred.

## Prerequisites

- Python 3.11+ and basic scripting ability.
- A Linux VM (Ubuntu 24.04 assumed) on a host-only network `192.168.56.0/24`.
- Understanding of ARP from `01-Networking-Fundamentals/`: `[[ARP]]`.
- Root privileges for raw-socket packet sending (or Scapy run via `sudo`).

## Required Tools

| Tool | Purpose | Assumed version |
|---|---|---|
| Python 3.11 | Runtime | 3.11+ |
| `python3-venv` | Create virtual environment | Ubuntu 24.04 package |
| Scapy | Craft and receive ARP packets | 2.5.0 |
| `ip` (iproute2) | Find your interface and IP | 5.x |

## Lab Environment

- One Ubuntu 24.04 VM on a VirtualBox/VMware host-only adapter, interface `enp0s8`, address 192.168.56.10/24.
- One or two other lab VMs you own on the same network (for example 192.168.56.20 and 192.168.56.30) so the script has devices to discover.
- No bridge to a production network or the public internet. Use only the private range `192.168.56.0/24`.

## Network Topology

```mermaid
flowchart LR
    SCAN["Your scanner VM<br/>192.168.56.10<br/>interface enp0s8"]
    H1["Your VM A<br/>192.168.56.20"]
    H2["Your VM B<br/>192.168.56.30"]
    GW["Lab gateway<br/>192.168.56.1"]
    SCAN -->|"ARP who-has<br/>broadcast"| H1
    SCAN -->|"ARP who-has<br/>broadcast"| H2
    SCAN -->|"ARP who-has<br/>broadcast"| GW
    H1 -->|"ARP is-at reply"| SCAN
    H2 -->|"ARP is-at reply"| SCAN
    GW -->|"ARP is-at reply"| SCAN
```

The scanner broadcasts an ARP "who-has" request for each address in the subnet; each live lab device answers with its MAC address. ARP works only on the local link, which is why the scan is confined to one subnet.

## IP Addressing Plan

| Device | Interface | IP address | MAC (illustrative) | Purpose |
|---|---|---|---|---|
| Scanner VM | enp0s8 | 192.168.56.10 | 08:00:27:aa:00:01 | Runs the inventory script |
| Lab VM A | enp0s8 | 192.168.56.20 | 08:00:27:bb:00:02 | Discoverable test host |
| Lab VM B | enp0s8 | 192.168.56.30 | 08:00:27:cc:00:03 | Discoverable test host |
| Lab gateway | internal | 192.168.56.1 | 08:00:27:dd:00:04 | Host-only network gateway |
| Scan range | — | 192.168.56.0/24 | — | Only range the script may touch |

All addresses are in the private lab range. Change the MAC values to your real ones when you verify.

## Safety Requirements

> [!warning]+ Active discovery sends packets
>
> This lab sends ARP requests, which are real network traffic. Only point it at `192.168.56.0/24`. Verify your interface with `ip -br addr` first. Do not add public ranges, do not scan across a VPN or corporate network, and stop immediately if you see addresses you do not own answering.

- Run inside an isolated host-only network; never bridged to production.
- Take a VM snapshot before starting, as for all labs.
- Use root only for the packet-sending step; the parsing and reporting parts run as a normal user.
- Do not use discovered MAC addresses to attempt attacks; the inventory is a defensive asset list.
- Respect the rule that active discovery needs authorisation; on networks you do not own, use passive sources (DHCP logs, ARP caches) instead.

## Initial Configuration

1. Verify the lab interface and address:

```bash
ip -br addr show
```

Purpose: list interfaces and IPs. Expected output: a line such as `enp0s8 UP 192.168.56.10/24 ...`. Errors: if you see a public address or no 192.168.56.x, reconfigure the host-only adapter before continuing. Verification: `ip route` shows `192.168.56.0/24 dev enp0s8`.

2. Create the Python workspace and virtual environment:

```bash
mkdir -p ~/netsec-python/inventory && cd ~/netsec-python/inventory
python3 -m venv venv
source venv/bin/activate
python -m pip install --upgrade pip
python -m pip install scapy
```

Purpose: make an isolated environment so Scapy does not affect system Python. Expected output: `Successfully installed scapy-2.5.0`. Errors: `No module named venv` → `sudo apt install python3-venv`. Verification: `python -c "import scapy; print(scapy.__version__)"`.

3. Confirm the other lab VMs are up (for example by `ping -c 1 192.168.56.20` from your own VM).

## Step-by-Step Procedure

1. Write the inventory script to a file named `inventory.py`:

```python
#!/usr/bin/env python3
"""Passive-data-free ARP inventory of the authorised lab subnet only.

Sends ARP requests to 192.168.56.0/24 and prints/writes a host inventory.
Run with: sudo venv/bin/python inventory.py
"""
import csv
import logging
from scapy.all import ARP, Ether, srp

logging.basicConfig(level=logging.INFO, format="%(levelname)s: %(message)s")

SUBNET = "192.168.56.0/24"       # lab range ONLY - never change to a public network
IFACE = "enp0s8"                 # host-only interface verified with `ip -br addr`
OUTFILE = "inventory.csv"

# Tiny local OUI table for vendor guesses (lab devices are VirtualBox/PCS).
OUI = {
    "08:00:27": "Oracle VirtualBox",
    "00:1b:21": "Intel Corporate",
    "3c:22:fb": "Apple, Inc.",
}

def discover(subnet, iface):
    """Broadcast ARP requests and return a list of (ip, mac) tuples."""
    packet = Ether(dst="ff:ff:ff:ff:ff:ff") / ARP(pdst=subnet)
    answered, _ = srp(packet, iface=iface, timeout=2, verbose=False)
    hosts = []
    for sent, reply in answered:
        hosts.append((reply.psrc, reply.hwsrc.lower()))
    return hosts

def vendor_for(mac):
    prefix = ":".join(mac.split(":")[:3])
    return OUI.get(prefix, "Unknown")

def main():
    logging.info("Starting ARP inventory of %s on %s", SUBNET, IFACE)
    hosts = discover(SUBNET, IFACE)
    hosts.sort()
    logging.info("Discovered %d host(s)", len(hosts))
    with open(OUTFILE, "w", newline="", encoding="utf-8") as handle:
        writer = csv.writer(handle)
        writer.writerow(["ip", "mac", "vendor_guess"])
        for ip, mac in hosts:
            writer.writerow([ip, mac, vendor_for(mac)])
    print(f"{'IP':<16} {'MAC':<18} Vendor guess")
    for ip, mac in hosts:
        print(f"{ip:<16} {mac:<18} {vendor_for(mac)}")
    logging.info("Wrote %s", OUTFILE)

if __name__ == "__main__":
    main()
```

Line-by-line explanation of the important parts:

- `from scapy.all import ARP, Ether, srp` imports the ARP and Ethernet layer classes and the `srp()` function, which sends packets at Layer 2 (using MAC addresses) and waits for replies.
- `SUBNET` is deliberately fixed to the lab range; the comment warns against changing it. `IFACE` names the verified host-only adapter.
- `OUI` is a small dictionary mapping MAC prefixes to vendor names. A real tool would load a full OUI database; this keeps the lab offline and simple.
- In `discover()`, `Ether(dst="ff:ff:ff:ff:ff:ff") / ARP(pdst=subnet)` crafts one Ethernet broadcast frame containing an ARP request for the whole subnet. Scapy's `/` operator stacks layers.
- `srp(packet, iface=iface, timeout=2, verbose=False)` sends the frame and listens for replies for two seconds; it returns two lists (answered and unanswered). We keep the answered pairs.
- `for sent, reply in answered:` unpacks each request/reply pair; `reply.psrc` is the responding IP and `reply.hwsrc` is its MAC.
- `vendor_for()` extracts the first three MAC bytes and looks them up in `OUI`, defaulting to "Unknown".
- `main()` sorts results, writes a CSV with the standard-library `csv` module, and prints a formatted table. `logging.info` records operational steps using the required standard-library logging.

2. Run the script as root (raw sockets need privilege):

```bash
sudo venv/bin/python inventory.py
```

Purpose: execute the discovery. Privileges: root, because Scapy needs raw-socket access. Expected output: INFO lines and a table. Illustrative output:

```text
INFO: Starting ARP inventory of 192.168.56.0/24 on enp0s8
INFO: Discovered 4 host(s)
IP               MAC                Vendor guess
192.168.56.1     08:00:27:dd:00:04  Oracle VirtualBox
192.168.56.20    08:00:27:bb:00:02  Oracle VirtualBox
192.168.56.30    08:00:27:cc:00:03  Oracle VirtualBox
INFO: Wrote inventory.csv
```

3. Inspect the CSV output:

```bash
cat inventory.csv
```

Expected output: a header row plus one row per discovered host. Verification: cross-check one MAC against `arp -n` on your scanner VM; they should match.

## Commands

| Command | Purpose | Key flags | Privileges | Expected output | Common error |
|---|---|---|---|---|---|
| `ip -br addr show` | Find lab interface/IP | `-br` brief | none | `enp0s8 ... 192.168.56.10/24` | wrong IP → reconfigure adapter |
| `python3 -m venv venv` | Create virtual environment | `venv` | none | no output | missing python3-venv |
| `python -m pip install scapy` | Install Scapy | `install` | none | success line | offline → use local wheel |
| `sudo venv/bin/python inventory.py` | Run ARP discovery | — | root | INFO lines + table | `Permission denied` → forgot sudo |
| `cat inventory.csv` | View results | — | none | CSV rows | file missing → script error |

## Scripts

The complete script is in Step 1 (`inventory.py`). It depends only on Scapy (installed in a venv) and the Python standard library (`csv`, `logging`). It scans only `192.168.56.0/24`. To adapt it to a different lab range such as `10.0.0.0/24`, change both `SUBNET` and `IFACE` to match that isolated network, and never point it at a public or production range. A defensive enhancement is to replace active ARP scanning with passive collection from your DHCP server logs when you lack authorisation for active discovery.

## Expected Output

| Field | Example value | Meaning |
|---|---|---|
| IP | 192.168.56.20 | Address that answered the ARP request |
| MAC | 08:00:27:bb:00:02 | Hardware address of the responding interface |
| Vendor guess | Oracle VirtualBox | Manufacturer inferred from OUI prefix |

The deliverable is a sorted inventory of live lab hosts and a CSV file. The key learning point: a single broadcast ARP request per subnet reveals every responsive device, which is why network defenders maintain their own inventories and why unexpected hosts are a signal worth investigating. See [[Automated-Network-Inventory]] and [[Host-Discovery]].

## Packet-Level Explanation

ARP fields involved in the discovery:

| Field | Request value | Reply value |
|---|---|---|
| Hardware type | Ethernet (1) | Ethernet (1) |
| Protocol type | IPv4 (0x0800) | IPv4 (0x0800) |
| Operation | request (1) | reply (2) |
| Sender hardware address | scanner MAC | target MAC |
| Sender protocol address | scanner IP (192.168.56.10) | target IP (e.g. 192.168.56.20) |
| Target hardware address | broadcast (00:00:00:00:00:00) | scanner MAC |
| Target protocol address | scanned IP | scanner IP |

The Ethernet destination for the request is `ff:ff:ff:ff:ff:ff` (broadcast), so every host on the link receives it. Only the host whose IP matches the target protocol address replies, unicast, with its MAC. Normal behaviour: a few replies from your lab hosts. Abnormal behaviour: many unexpected IPs replying (a network you did not realise was there — a reason to stop and check scope), or no replies (wrong interface or all hosts isolated). Defenders detect rogue devices by comparing ARP-derived inventories to asset records; attackers abuse the same mechanism for host discovery, which is why active scanning requires authorisation. See [[ARP-Spoofing]] for the offensive misuse and its defences.

## Security Analysis

Inventory is a foundational defensive control: it supports asset management, incident response, and anomaly detection. A regularly refreshed inventory tells you when an unknown device appears. The ARP technique is fast and reliable on a local network but has limits. It only works within one broadcast domain (you cannot ARP across a router), it misses hosts with firewalls that ignore ARP requests (rare), and it reveals only IP and MAC, not operating system or services. For richer data, combine with the Nmap XML parser lab [[Parse-Nmap-XML]] that follows.

Ethically, active discovery is a form of scanning. On your own lab it is fine; on someone else's network it may be unauthorised and even unlawful. Prefer passive inventory (DHCP logs, 802.1X records, netflow) when you lack explicit permission. The script's fixed subnet constant is a simple but effective guardrail against accidental scope creep.

## Verification

- [ ] The virtual environment was created and Scapy imports successfully.
- [ ] `ip -br addr` confirmed the lab interface and 192.168.56.0/24 address.
- [ ] The script ran as root and discovered at least your own lab VMs.
- [ ] The printed table matches the `inventory.csv` contents.
- [ ] One MAC was cross-checked against `arp -n` on the scanner.
- [ ] No address outside 192.168.56.0/24 was contacted.
- [ ] The subnet constant in the script was never changed to a public range.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `Permission denied` on raw socket | Script not run as root | Use `sudo venv/bin/python inventory.py` |
| Zero hosts discovered | Wrong interface or hosts down | Check `ip -br addr`, verify lab VMs are powered on |
| `No module named scapy` | venv not active or not installed | Activate venv and `pip install scapy` |
| Unexpected public IPs appear | Interface bridged to wrong network | Stop immediately; reconfigure host-only adapter |
| `OSError: ... Network is down` | Interface administratively down | `sudo ip link set enp0s8 up` |

## Cleanup

1. Deactivate the virtual environment when finished: `deactivate`.
2. Remove generated files if no longer needed: `rm inventory.csv`. Keep `inventory.py` and the venv if you will extend it in later labs.
3. Power down the lab VMs you started, or leave them in their snapshotted state. No network configuration was changed, so no rollback is needed beyond removing files.
4. Confirm no Scapy process is still running: `pgrep -af inventory.py` should print nothing.

## Questions

1. Why does ARP discovery work only inside a single broadcast domain?
2. What does `srp()` do that a plain `sr()` (Layer 3) would not?
3. Why is the OUI vendor guess only an approximation, and when could it be misleading?
4. Name one situation where passive inventory is preferable to active scanning.
5. How would you extend this script to alert when a new, unauthorised MAC appears on the lab network?

## References

- [RFC 826: An Ethernet Address Resolution Protocol](https://www.rfc-editor.org/rfc/rfc826) — IETF, 1982. Accessed 2026-11-23.
- [Scapy documentation](https://scapy.readthedocs.io/en/latest/) — Scapy project, current. Accessed 2026-11-23.
- [Python csv module documentation](https://docs.python.org/3/library/csv.html) — Python Software Foundation, current. Accessed 2026-11-23.
- [Python logging documentation](https://docs.python.org/3/library/logging.html) — Python Software Foundation, current. Accessed 2026-11-23.
- [Nmap Reference Guide: host discovery](https://nmap.org/book/man-host-discovery.html) — Nmap Project, current. Accessed 2026-11-23.
- [NIST SP 800-53 Rev. 5: Security and Privacy Controls (CM-8 Information System Component Inventory)](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST, 2020. Accessed 2026-11-23.
