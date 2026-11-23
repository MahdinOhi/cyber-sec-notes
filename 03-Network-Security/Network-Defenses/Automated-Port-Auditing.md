---
title: Automated Port Auditing
aliases:
  - Nmap XML Parsing
  - Port Drift Detection
tags:
  - network-security
  - automation
  - nmap
  - python
type: tool
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Automated Port Auditing

> [!info]+ Key idea
>
> Automated port auditing parses Nmap XML output into a structured list of open ports per host and compares it with an approved baseline. A change, such as a new listening service on a lab server, is flagged for review. This turns a one-time scan into continuous detection of attack-surface drift.

## 1. Purpose and Safety

Port auditing answers "which services are exposed?" and "did anything change?". It supports vulnerability management, firewall verification, and detection of unauthorised services.

> [!warning]+ Active scanning warning
>
> Nmap sends packets to the target. Run scans only against hosts you own in an isolated lab (`192.168.56.0/24`, `10.0.0.0/24`, `172.16.0.0/16`). Never scan public IPs or third-party systems. Keep scan intensity low, take a snapshot, and know how to stop the scan. Scanning can disrupt fragile services or fill logs.

## 2. Nmap Output Modes

Nmap offers several output formats. The XML format (`-oX`) is designed for programs and is the only one this script parses.

```bash
# Purpose: scan the lab host and save machine-readable XML.
# Syntax: nmap -sS -sV --top-ports 20 <target> -oX <file>
# Warning: -sS requires root; lab only.
sudo nmap -sS -sV --top-ports 20 192.168.56.20 -oX /tmp/lab-scan.xml
# Expected output (illustrative): "Nmap scan report for 192.168.56.20" plus a port table.
# Verification: head /tmp/lab-scan.xml shows the <?xml ...> prolog.
```

Important flags:

- `-sS` TCP SYN scan, requires root, less noisy than a full connect scan.
- `-sT` TCP connect scan, works without root but is more visible in logs.
- `-sV` service version detection, sends additional probes.
- `-p-` scans all 65535 ports, slow; use sparingly in the lab.
- `--top-ports N` scans the N most common ports, a fast survey.
- `-oX file` writes XML; `-oN` writes normal text for humans.

## 3. Understanding Nmap XML Structure

An Nmap XML file has a root `<nmaprun>` element containing `<host>` elements. Each host contains `<address addr="..." addrtype="ipv4"/>`, optional `<hostnames>`, and a `<ports>` element with `<port portid="22" protocol="tcp">` children. Each port contains a `<state state="open"/>` and optionally a `<service name="ssh" version="..."/>`.

```xml
<host>
  <address addr="192.168.56.20" addrtype="ipv4"/>
  <ports>
    <port portid="22" protocol="tcp">
      <state state="open"/>
      <service name="ssh" version="OpenSSH 9.x"/>
    </port>
  </ports>
</host>
```

## 4. Complete Documented Script

```python
#!/usr/bin/env python3
"""Illustrative: parse Nmap XML, report open ports, and detect drift.

Dependencies: Python 3.11+ standard library only.
Privileges: none for parsing; the scan itself needs lab authorisation.
"""
import argparse
import ipaddress
import json
import xml.etree.ElementTree as ET
from pathlib import Path

LAB_NET = ipaddress.ip_network("192.168.56.0/24")

def parse_args():
    parser = argparse.ArgumentParser(description="Audit lab Nmap XML")
    parser.add_argument("--xml", required=True, help="Nmap XML file")
    parser.add_argument("--baseline", help="previous JSON baseline")
    parser.add_argument("--save", help="write current results as JSON")
    return parser.parse_args()

def load_open_ports(path):
    """Return {ip: {(port, proto): service_name}} from Nmap XML."""
    tree = ET.parse(path)
    result = {}
    for host in tree.findall(".//host"):
        addr_el = host.find("address[@addrtype='ipv4']")
        if addr_el is None:
            continue
        ip = addr_el.get("addr")
        if ipaddress.ip_address(ip) not in LAB_NET:
            continue  # safety: ignore anything outside the lab
        services = {}
        for port in host.findall("./ports/port"):
            state = port.find("state")
            if state is None or state.get("state") != "open":
                continue
            svc = port.find("service")
            name = svc.get("name", "unknown") if svc is not None else "unknown"
            services[(int(port.get("portid")), port.get("protocol"))] = name
        result[ip] = services
    return result

def flatten(current):
    """Flatten nested results into comparable 'ip:proto/port' strings."""
    return {
        f"{ip}:{proto}/{port}"
        for ip, services in current.items()
        for (port, proto) in services
    }

def compare(current, baseline):
    """Return sets of added and removed endpoints."""
    now, before = flatten(current), flatten(baseline)
    return now - before, before - now

def main():
    args = parse_args()
    current = load_open_ports(args.xml)
    for ip, services in sorted(current.items()):
        print(f"{ip}: {len(services)} open ports")
        for (port, proto), name in sorted(services.items()):
            print(f"   {proto}/{port:<5} {name}")

    if args.save:
        serializable = {
            ip: {f"{p}/{proto}": name for (p, proto), name in svcs.items()}
            for ip, svcs in current.items()
        }
        Path(args.save).write_text(json.dumps(serializable, indent=2), encoding="utf-8")
        print(f"Baseline written to {args.save}")

    if args.baseline:
        baseline = json.loads(Path(args.baseline).read_text(encoding="utf-8"))
        restored = {
            ip: {(int(key.split("/")[0]), key.split("/")[1]): name
                 for key, name in svcs.items()}
            for ip, svcs in baseline.items()
        }
        added, removed = compare(current, restored)
        print(f"New open ports: {sorted(added) or 'none'}")
        print(f"Closed ports:   {sorted(removed) or 'none'}")

if __name__ == "__main__":
    main()
```

Line-by-line explanation of important parts:

- `ET.parse(path)` parses the XML into a tree; malformed XML raises `ET.ParseError`, which callers can catch.
- `host.find("address[@addrtype='ipv4']")` selects only IPv4 addresses, skipping MAC or IPv6 address elements.
- `ipaddress.ip_address(ip) not in LAB_NET` enforces the lab scope during parsing so a stray public host in the file is ignored.
- `port.find("state").get("state") != "open"` filters out closed and filtered ports; only open ones are inventoried.
- `services[(int(port.get("portid")), port.get("protocol"))] = name` stores a tuple key of port number and protocol, because TCP/53 and UDP/53 are different services.
- `flatten(...)` converts the nested dictionary into strings such as `192.168.56.20:tcp/22`, which are easy to compare with set operations.
- `now - before` gives newly open ports; `before - now` gives ports that closed.
- The JSON baseline uses string keys because JSON cannot represent tuple keys; the `restored` comprehension converts them back.

Execution: parse and save a baseline, then scan again and compare.

```bash
python inventory-audit.py --xml /tmp/lab-scan.xml --save /tmp/baseline.json
python inventory-audit.py --xml /tmp/lab-scan-2.xml --baseline /tmp/baseline.json
```

Expected output (illustrative):

```text
192.168.56.20: 2 open ports
   tcp/22    ssh
   tcp/443   https
Baseline written to /tmp/baseline.json
New open ports: ['192.168.56.20:tcp/8080']
Closed ports:   none
```

Errors: `ET.ParseError` means the XML is truncated; a missing `--xml` file raises `FileNotFoundError`; an empty report means no open ports or a filter mismatch. Verification: run `nmap -sT -p 22 192.168.56.20` manually and confirm. Security implications: the report reveals exposed services; protect it. Cleanup: remove XML and JSON files from the lab when done.

## 5. Detection Engineering

- A new open port is a candidate unauthorised service or a newly deployed application. Check change records.
- A closed expected port can mean a service failure or a new firewall rule.
- A service name change can indicate a version change or Nmap misclassification.
- Schedule the scan weekly and diff against the approved baseline.

> [!tip]+ Use version pinning
>
> Nmap's service detection database changes between versions, which can alter reported service names. Pin the Nmap version and record it in the baseline report.

## 6. Limitations

- SYN scans require root; unprivileged scans use connect and are noisier.
- UDP scanning is slow and unreliable because UDP has no handshake.
- Firewalls may filter ports, producing `filtered` states that are not reported as open.
- A point-in-time scan misses services that start and stop quickly.
- Version detection can be wrong; confirm with a banner or configuration review.

## References

- [Nmap Reference Guide](https://nmap.org/book/man.html) — Nmap Project, current. Accessed 2026-11-23.
- [Nmap XML Output Format](https://nmap.org/book/output-formats-xml-output.html) — Nmap Project, current. Accessed 2026-11-23.
- [Python Documentation: xml.etree.ElementTree](https://docs.python.org/3/library/xml.etree.elementtree.html) — Python Software Foundation, current. Accessed 2026-11-23.
- [Python Documentation: json module](https://docs.python.org/3/library/json.html) — Python Software Foundation, current. Accessed 2026-11-23.
- [NIST SP 800-41 Rev. 1: Guidelines on Firewalls and Firewall Policy](https://doi.org/10.6028/NIST.SP.800-41r1) — NIST, 2009. Accessed 2026-11-23.
