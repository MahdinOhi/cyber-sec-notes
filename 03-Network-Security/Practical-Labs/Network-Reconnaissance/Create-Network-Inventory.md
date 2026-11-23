---
title: Creating a Network Inventory from Lab Scan Data
aliases:
  - Network Inventory Lab
  - Asset Inventory Lab
  - Nmap XML Inventory Lab
tags:
  - network-security
  - reconnaissance
  - nmap
  - inventory
  - lab
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Creating a Network Inventory from Lab Scan Data

> [!info]+ Key idea
>
> A network inventory turns raw scan results into a structured list of hosts, addresses, and services. Nmap's XML output is designed for this: each host, port, state, and service is a real element that a short Python script can convert into a CSV report.

## Title

Building a Lab Network Inventory from Nmap XML, ARP Data, and a Prepared Capture

## Objective

You will scan only your own lab range, save the results as XML, and parse that XML with Python to produce a CSV inventory. You will cross-check the inventory against the ARP cache and a prepared PCAP, and explain what the defender gains and what the data cannot prove.

## Difficulty

Intermediate.

## Learning Outcomes

- [ ] Generate Nmap XML output for an authorized lab scan with polite timing.
- [ ] Identify the real XML elements and attributes Nmap uses for hosts, addresses, ports, and services.
- [ ] Write a short Python script that converts Nmap XML to a CSV inventory.
- [ ] Cross-check inventory entries against `ip neigh` and a prepared PCAP.
- [ ] Explain the packet-level behaviour of the Nmap flags used to gather the data.
- [ ] Complete verification and cleanup steps.

## Prerequisites

- The host discovery, port scan, and version detection labs in this directory.
- [[Automated-Network-Inventory]] — the concept note for inventory automation.
- [[Network-Reconnaissance]] — why asset visibility matters.
- Basic Python: dictionaries, lists, and the `csv` module.

## Required Tools

| Tool | Purpose | Assumption |
|---|---|---|
| Nmap 7.9x | Produce XML scan output | Installed on the control VM |
| Python 3.11+ | Parse XML and write CSV | Installed on the control VM |
| `ip neigh` | Cross-check IP-to-MAC mappings | Linux `iproute2` |
| Wireshark or `tshark` | Read the prepared PCAP | On the analysis VM |

## Lab Environment

Use a control VM and an analysis VM on a host-only `192.168.56.0/24` network with no bridge to production. Targets are the lab router and two lab VMs that you own. A prepared capture `inventory-lab.pcapng` and a sample XML file `inventory-sample.xml` are provided on the analysis VM. Take snapshots and use `labuser` / `Lab-Only-Password-123`.

> [!warning]+ Authorized use only
>
> Scan only the isolated `192.168.56.0/24` lab range and only hosts you own. Never scan public IPs, never probe unowned systems, never intercept third-party traffic, and never bridge the lab to production. Use `-T2` or `-T3`, no aggressive scripts, and no `-T4`/`-T5`. Treat the prepared XML as sample data, not a live target list.

## Network Topology

```mermaid
flowchart LR
    K["Control VM 192.168.56.10<br/>Nmap + Python"]
    A["Analysis VM 192.168.56.11<br/>tshark"]
    R["Lab router 192.168.56.1"]
    B["Lab VM 192.168.56.20"]
    C["Lab VM 192.168.56.30"]
    SW["Isolated host-only switch<br/>192.168.56.0/24"]
    P["Prepared PCAP + XML<br/>inventory-lab.pcapng<br/>inventory-sample.xml"]
    K --- SW
    A --- SW
    R --- SW
    B --- SW
    C --- SW
    P -.->|"offline cross-check"| K
```

The control VM is the only scanner. The prepared files support offline verification and a fallback if live VMs are unavailable.

## IP Addressing Plan

| Device | Role | IP address | Example MAC address | Notes |
|---|---|---|---|---|
| Lab router | Gateway (lab only) | 192.168.56.1 | 02:00:00:00:00:01 | No upstream link |
| Control VM | Scanner and parser | 192.168.56.10 | 02:00:00:00:00:0A | Runs Nmap and Python |
| Analysis VM | Offline cross-check | 192.168.56.11 | 02:00:00:00:00:0B | Reads prepared PCAP |
| Lab VM 1 | Inventory target | 192.168.56.20 | 02:00:00:00:00:14 | labuser |
| Lab VM 2 | Inventory target | 192.168.56.30 | 02:00:00:00:00:1E | labuser |
| Unused address | Negative control | 192.168.56.250 | — | Should be absent from inventory |
| Lab network | Isolated segment | 192.168.56.0/24 | — | Host-only, never bridged |

## Safety Requirements

- Scan only the isolated `192.168.56.0/24` network and only owned hosts.
- Snapshot all VMs before the lab; restore during cleanup.
- Use only `labuser` / `Lab-Only-Password-123`.
- Never scan public IPs or unowned systems, never intercept third-party traffic, never bridge the lab to production.
- Use `-T2`/`-T3`, no aggressive scripts, no `-T4`/`-T5`.
- Keep scan output on the lab VM and remove it during cleanup.

## Initial Configuration

1. Start the control and analysis VMs and confirm addresses with `ip -4 addr show`.
2. Create working folders: `mkdir -p ~/lab-reports ~/lab-captures`.
3. Copy `inventory-lab.pcapng` and `inventory-sample.xml` to the appropriate VMs and verify with `capinfos inventory-lab.pcapng` and `python3 -c "import xml.etree.ElementTree as E; E.parse('inventory-sample.xml')"`.
4. Confirm Python can import `csv` and `xml.etree.ElementTree`.
5. On the control VM, confirm Nmap with `nmap --version`.

## Step-by-Step Procedure

1. Run a lab-only discovery and port scan with XML output: `sudo nmap -sS -sV --version-light -O -T2 -p 22,80,8000 192.168.56.0/24 -oX ~/lab-reports/inventory.xml`. This combines SYN scanning, light version detection, and OS hints.
2. Confirm the XML is well-formed with the Python one-liner from Initial Configuration.
3. Inspect the first host block with `head -40 ~/lab-reports/inventory.xml` and identify the `host`, `address`, and `ports` elements.
4. Run the Python script from the Scripts section to write `inventory.csv`.
5. Open the CSV and confirm one row per open port, with address, MAC, port, state, service, and version columns.
6. Run `ip neigh` on the control VM and add the MAC address for each host where available.
7. On the analysis VM, use `tshark -r inventory-lab.pcapng -q -z endpoints,eth` to list MAC addresses seen in the prepared capture and compare them with the inventory.
8. Confirm the unused address `192.168.56.250` does not appear in the CSV.
9. Write a short note on which inventory fields are directly observed and which are inferred.

## Commands

```bash
# Lab-only combined scan producing XML (polite timing, explicit ports)
sudo nmap -sS -sV --version-light -O -T2 -p 22,80,8000 \
  192.168.56.0/24 -oX ~/lab-reports/inventory.xml

# Check the XML is well formed
python3 -c "import xml.etree.ElementTree as E; E.parse('$HOME/lab-reports/inventory.xml'); print('XML OK')"

# Show the first host block for inspection
head -40 ~/lab-reports/inventory.xml

# Cross-check MAC addresses from the ARP cache
ip neigh

# List MAC endpoints in the prepared capture (analysis VM)
tshark -r ~/lab-captures/inventory-lab.pcapng -q -z endpoints,eth
```

Purpose and syntax:

- `-sS` plus `-sV --version-light -O` collects ports, versions, and OS hints in one authorized scan. `-T2` keeps it polite.
- `-p 22,80,8000` limits the scan to three lab ports; `-oX <file>` writes XML.
- The Python one-liner uses `xml.etree.ElementTree.parse` to verify structure; it prints `XML OK` on success and raises a parse error otherwise.
- `head -40` shows the start of the file so you can see real element names.
- `ip neigh` supplies the IP-to-MAC mapping that Nmap's ARP discovery discovered.
- `tshark -q -z endpoints,eth` lists Ethernet endpoints with packet and byte totals, giving an independent MAC list.
- Privileges: `-sS` and `-O` need root; XML parsing and `ip neigh` do not.
- Expected errors: `XMLParseError` means the file was truncated; re-run the scan. `You are not root` means use `sudo` on the lab VM.
- Verification: every row in the CSV must correspond to a host and port present in the XML.

```text
# Illustrative Nmap XML fragment (real element names)
<host endtime="...">
  <address addr="192.168.56.30" addrtype="ipv4"/>
  <address addr="02:00:00:00:00:1E" addrtype="mac" vendor="..."/>
  <ports>
    <port protocol="tcp" portid="22">
      <state state="open" reason="syn-ack"/>
      <service name="ssh" product="OpenSSH" version="9.6p1"/>
    </port>
  </ports>
</host>
```

## Scripts

This Python script converts Nmap XML into a flat CSV inventory. It uses only the standard library.

```python
#!/usr/bin/env python3
# Convert lab Nmap XML into a CSV inventory (no network access).
import csv
import xml.etree.ElementTree as ET

SOURCE = "inventory.xml"
OUTPUT = "inventory.csv"

tree = ET.parse(SOURCE)
rows = []
for host in tree.findall("host"):
    addresses = {a.get("addrtype"): a.get("addr") for a in host.findall("address")}
    ip = addresses.get("ipv4", "")
    mac = addresses.get("mac", "")
    for port in host.findall("./ports/port"):
        state = port.find("state")
        service = port.find("service")
        rows.append([
            ip,
            mac,
            port.get("protocol", ""),
            port.get("portid", ""),
            state.get("state", "") if state is not None else "",
            service.get("name", "") if service is not None else "",
            service.get("product", "") if service is not None else "",
            service.get("version", "") if service is not None else "",
        ])

with open(OUTPUT, "w", newline="", encoding="utf-8") as f:
    writer = csv.writer(f)
    writer.writerow(["ip", "mac", "protocol", "port", "state", "service", "product", "version"])
    writer.writerows(rows)

print(f"Wrote {len(rows)} rows to {OUTPUT}")
```

Explanation: `findall("host")` iterates over each scanned host; the `address` elements are collected into a dictionary keyed by `addrtype`; `./ports/port` finds every port element under that host; `state` and `service` sub-elements supply the state and version fields. The CSV header names the eight columns. Run with `python3 xml_to_csv.py`. A `FileNotFoundError` means `inventory.xml` is not in the working directory.

## Expected Output

Illustrative CSV rows:

| ip | mac | protocol | port | state | service | product | version |
|---|---|---|---|---|---|---|---|
| 192.168.56.1 | 02:00:00:00:00:01 | tcp | 22 | open | ssh | Dropbear | unknown |
| 192.168.56.20 | 02:00:00:00:00:14 | tcp | 22 | open | ssh | OpenSSH | 9.6p1 |
| 192.168.56.30 | 02:00:00:00:00:1E | tcp | 8000 | open | http | Python | 3.11.x |

The unused address `192.168.56.250` is absent because it was down. MAC addresses may be missing for hosts that were reached through a router; in this lab all targets are local so ARP supplies them.

## Packet-Level Explanation

Nmap XML is a documented output format whose real elements and attributes are listed below. These are data fields, not invented names.

| XML element / attribute | Meaning |
|---|---|
| `<host>` | One scanned host record |
| `<address addr="..." addrtype="ipv4"/>` | IPv4 address of the host |
| `<address addr="..." addrtype="mac" vendor="..."/>` | MAC address and vendor guessed from the OUI |
| `<ports>` | Container for port results |
| `<port protocol="tcp" portid="22">` | One port result with protocol and number |
| `<state state="open" reason="syn-ack"/>` | Port state and the evidence for it |
| `<service name="..." product="..." version="..."/>` | Detected service name, product, and version |
| `<extraports state="closed" count="...">` | Summary of ports not listed individually |

Behind these records are real packet fields. The ARP reply gives the MAC address (RFC 826), the SYN-ACK gives the open-port state (RFC 793), and a banner inside a TCP stream gives the service version.

The six Nmap flags used across this module behave as follows at the packet level:

| Flag | Packet-level behaviour | Typical privilege |
|---|---|---|
| `-sS` | Send SYN; SYN-ACK means open, RST means closed, silence means filtered; no full connection | root |
| `-sT` | Use `connect()` to complete the full handshake; successful connect means open | any user |
| `-sU` | Send a UDP probe; ICMP port unreachable means closed, a reply means open, silence means open\|filtered | root preferred |
| `-sV` | Send protocol-specific probes to open ports and match response signatures to versions | any user |
| `-O` | Send crafted TCP, UDP, and ICMP probes and fingerprint replies to guess the OS | root |
| `-Pn` | Skip host discovery and assume the target is up | any user |

This lab uses `-sS`, `-sV`, and `-O` together to populate the inventory. A defender expects an inventory scan to originate from a designated management host and to cover known ranges only; scanning from a user PC or covering unexpected ranges is suspicious.

## Security Analysis

An accurate inventory is a defensive asset: you cannot patch what you do not know exists. It is also an attacker's target list, so scan data must be stored access-controlled and treated as sensitive. The limitation of inventory from active scanning is that it sees only hosts that respond at scan time; powered-off devices, firewalled hosts, and transient cloud instances are missed. Combine active scans with DHCP server leases, ARP caches, and endpoint management data for a fuller picture. The cross-checks in this lab illustrate that principle.

## Verification

1. Confirm the XML parses without error and contains a `host` element for each live lab address.
2. Open the CSV and confirm one row per open port, with the correct `state` value.
3. Confirm `192.168.56.250` is absent from both XML and CSV.
4. Compare MAC addresses in the CSV with `ip neigh` and with `tshark -z endpoints,eth` on the prepared capture.
5. Confirm the number of rows printed by the script equals the number of open-port elements in the XML.

## Troubleshooting

- XML parse error: the file may be truncated; re-run the scan with `-oX`.
- CSV has no rows: the scan found no open ports on the selected list; confirm listeners with `ss` on the target.
- MAC column empty: Nmap only records MAC addresses for hosts on the same Ethernet segment; all lab targets should be local, so check the ARP cache.
- Script cannot find the file: run it from the directory containing `inventory.xml` or change `SOURCE` to an absolute path.
- `tshark` endpoint list empty: the prepared capture may not include Ethernet traffic; verify with `capinfos`.

## Cleanup

1. Stop any running scan or capture.
2. Remove generated scan data if no longer needed: `rm ~/lab-reports/inventory.xml ~/lab-reports/inventory.csv`.
3. Restore all VMs to the pre-lab snapshot.
4. Confirm no scan process is running with `pgrep -a nmap`.

## Questions

1. Why is XML more useful than terminal output for building an inventory?
2. Which XML attribute records why a port was considered open?
3. Why might the MAC address be missing for a scanned host?
4. What other data sources should complement an active scan inventory?
5. Why should scan results be stored with access control?

## References

- [Nmap Reference Guide: Output Formats](https://nmap.org/book/output-formats.html) — Gordon Lyon (Fyodor), Nmap Project, current, Accessed 2026-11-23.
- [Nmap XML output DTD](https://nmap.org/book/nmap-dtd.html) — Nmap Project, current, Accessed 2026-11-23.
- [Nmap man page](https://nmap.org/man/en/man/nmap.html) — Nmap Project, current 7.9x, Accessed 2026-11-23.
- [Python `xml.etree.ElementTree` documentation](https://docs.python.org/3/library/xml.etree.elementtree.html) — Python Software Foundation, Python 3.11+, Accessed 2026-11-23.
- [RFC 826: An Ethernet Address Resolution Protocol](https://www.rfc-editor.org/rfc/rfc826) — D. C. Plummer, IETF, November 1982, Accessed 2026-11-23.
- [NIST SP 800-115: Technical Guide to Information Security Testing and Assessment](https://doi.org/10.6028/NIST.SP.800-115) — NIST, September 2008, Accessed 2026-11-23.
