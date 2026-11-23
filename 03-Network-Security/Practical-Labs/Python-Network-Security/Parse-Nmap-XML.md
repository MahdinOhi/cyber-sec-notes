---
title: "Lab: Parse Nmap XML Output"
aliases:
  - Nmap XML Parser Lab
  - Parse Nmap XML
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

# Lab: Parse Nmap XML Output

> [!info]+ Key idea
>
> Nmap is a scanner; its XML output is a structured data source. With Python's standard-library `xml.etree.ElementTree` you can turn that XML into a clean report of hosts, ports, services, and versions — the foundation of automated inventories and port audits. The XML is produced from a scan of your own lab host only.

> [!warning]+ Authorized scanning only
>
> Generate the input XML by scanning ONLY `192.168.56.0/24` in your isolated lab, and specifically your own host 192.168.56.20. Never scan public addresses or networks you do not own. Parsing XML is offline and safe, but the scan that produces it must stay inside the lab.

## Title

Parse Nmap XML Output with ElementTree: Hosts, Ports, and Services

## Objective

You will generate an Nmap XML report from a scan of your own lab VM, then write a complete Python program that parses the XML with `xml.etree.ElementTree` and prints a structured inventory: each host, its state, and every open TCP port with service name and version. You will explain the XML structure, the parser code line by line, and how such a report supports defensive audits.

## Difficulty

Intermediate. You need Python basics and familiarity with Nmap output; see [[Port-Scanning]] and [[Service-Enumeration]] in this domain, and the Nmap tool concepts in `05-Linux-and-Ethical-Hacking-Tools/` (path text only, that domain is currently empty).

## Learning Outcomes

After completing this lab you will be able to:

- Generate machine-readable Nmap output with `-oX`.
- Describe the structure of Nmap XML: `nmaprun`, `host`, `address`, `ports`, `port`, `service` elements.
- Parse XML with `xml.etree.ElementTree` using `findall()` and element attributes.
- Produce a report of live hosts and open ports with service/version data.
- Explain how parsed scan data feeds inventory and exposure management.
- Keep scanning confined to authorised lab ranges.

## Prerequisites

- Python 3.11+ and the previous venv setup habit from [[Build-Network-Inventory-Script]].
- Nmap 7.9x installed (`sudo apt install nmap`).
- A lab VM you own at 192.168.56.20 with at least one known service, such as SSH on port 22 (install/enable OpenSSH on that VM for a realistic result).
- Understanding of XML basics (tags, attributes, nesting).

## Required Tools

| Tool | Purpose | Assumed version |
|---|---|---|
| Nmap | Produce XML scan report | 7.9x |
| Python 3.11 | Runtime | 3.11+ |
| `xml.etree.ElementTree` | Parse XML (standard library) | bundled with Python |
| `logging` | Operational messages (standard library) | bundled |

No third-party Python packages are needed for this lab; ElementTree and logging are in the standard library. This satisfies the requirement to use `xml.etree.ElementTree` rather than a third-party XML library.

## Lab Environment

- One scanner VM (Ubuntu 24.04, 192.168.56.10) with Nmap and Python installed.
- One target VM you own at 192.168.56.20 with SSH (port 22) and optionally a web server (port 80) running.
- Host-only network 192.168.56.0/24; no production connectivity.
- The XML file `scan.xml` is created locally and parsed offline.

## Network Topology

```mermaid
flowchart LR
    SCAN["Scanner VM<br/>192.168.56.10<br/>Nmap + Python"]
    TARGET["Your target VM<br/>192.168.56.20<br/>SSH :22, HTTP :80"]
    XML["scan.xml<br/>local file"]
    SCAN -->|"nmap -sV -oX<br/>authorized lab scan"| TARGET
    TARGET -->|"scan results"| XML
    XML -->|"ElementTree parse"| SCAN
```

The diagram shows the two phases: Nmap scans only the lab target and writes `scan.xml`; Python reads that file and prints a report. Parsing never contacts the network.

## IP Addressing Plan

| Device | Interface | IP address | Purpose |
|---|---|---|---|
| Scanner VM | host-only | 192.168.56.10 | Runs Nmap and Python parser |
| Target VM | host-only | 192.168.56.20 | Scanned host you own |
| Optional web service | target | 192.168.56.20:80 | Generates a second open port |
| Scan scope | — | 192.168.56.20 (within 192.168.56.0/24) | Only address scanned |

Only private lab addresses. The scan target is a single host inside the lab subnet, never a public IP.

## Safety Requirements

> [!warning]+ Scan only your own lab host
>
> The Nmap command must target 192.168.56.20 (or at most 192.168.56.0/24) and nothing else. Do not use `-iR`, public domains, or any range outside the lab. A port scan of a system you do not own may be unauthorised and illegal.

- Confirm the target VM is yours before scanning.
- Scan during a lab session only; keep traffic local.
- Use a service scan (`-sV`) which sends probes to open ports on your own VM — acceptable in the lab, never on third-party systems.
- Do not use aggressive or intrusive scripts (`-A`, `--script`) outside the lab.
- Back up nothing is needed because scanning is read-only, but note the target's baseline so you can recognise unexpected changes.

## Initial Configuration

1. Verify the target is reachable and you own it:

```bash
ping -c 2 192.168.56.20
```

Expected output: two replies from your VM. Errors: no replies → power on the target or check the host-only network.

2. Prepare the Python workspace (no third-party packages needed):

```bash
mkdir -p ~/netsec-python/nmap-parse && cd ~/netsec-python/nmap-parse
python3 -m venv venv && source venv/bin/activate
python -m pip install --upgrade pip
```

Purpose: create an isolated environment. Even though this lab uses only the standard library, a venv keeps all Python labs consistent and ready for future packages. Verification: `python --version` shows 3.11+.

3. Confirm Nmap version:

```bash
nmap --version | head -n 2
```

Expected output: `Nmap version 7.9x`. Errors: `command not found` → `sudo apt install nmap`.

## Step-by-Step Procedure

1. Generate the XML report with a targeted service scan:

```bash
nmap -sV -oX scan.xml 192.168.56.20
```

Purpose: scan your own lab host for open ports and service versions, writing results to XML. Flag explanation: `-sV` enables version detection by probing open ports; `-oX scan.xml` writes output in Nmap XML format; the final argument `192.168.56.20` is the sole lab target. Privileges: normal user is fine for `-sV` on a lab host; root adds OS detection but is unnecessary here. Expected output: a console summary showing `PORT STATE SERVICE VERSION` lines such as:

```text
Starting Nmap 7.94 ( https://nmap.org ) at 2026-11-23 10:00 UTC
Nmap scan report for 192.168.56.20
Host is up (0.00021s latency).
PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 9.6p1 Ubuntu
80/tcp open  http    Apache httpd 2.4.58
Nmap done: 1 IP address (1 host up) scanned
```

Illustrative output — your versions and ports will differ.

2. Inspect the XML structure with a few lines:

```bash
head -n 40 scan.xml
```

Expected output: an XML declaration, a `<nmaprun ...>` root with attributes like `scanner`, `version`, `start`, and nested `<host>` elements. Identify these elements for the parser: `host`, `status` (attribute `state`), `address` (attributes `addr`, `addrtype`), `ports`, `port` (attribute `portid`), `protocol`, `state`, and `service` (attributes `name`, `product`, `version`).

3. Write the parser `parse_nmap.py`:

```python
#!/usr/bin/env python3
"""Parse an Nmap XML report into a simple host/port inventory.

Input comes from an authorized scan of your own lab host only.
Run with: python parse_nmap.py scan.xml
"""
import logging
import sys
import xml.etree.ElementTree as ET

logging.basicConfig(level=logging.INFO, format="%(levelname)s: %(message)s")

def parse_report(path):
    """Yield (ip, state, port, service_name, product, version) rows."""
    tree = ET.parse(path)              # read and parse the XML file
    root = tree.getroot()              # root is the <nmaprun> element
    for host in root.findall("host"):  # iterate each <host> element
        status = host.find("status")   # may be None if missing
        state = status.get("state") if status is not None else "unknown"
        address = host.find("address")
        ip = address.get("addr") if address is not None else "unknown"
        ports = host.find("ports")
        if ports is None:              # host had no reported ports
            yield (ip, state, None, None, None, None)
            continue
        for port in ports.findall("port"):
            portid = port.get("portid")
            service = port.find("service")
            name = product = version = ""
            if service is not None:
                name = service.get("name", "")
                product = service.get("product", "")
                version = service.get("version", "")
            yield (ip, state, portid, name, product, version)

def main():
    if len(sys.argv) != 2:
        logging.error("usage: python parse_nmap.py <scan.xml>")
        sys.exit(1)
    path = sys.argv[1]
    logging.info("Parsing Nmap XML: %s", path)
    rows = list(parse_report(path))
    logging.info("Parsed %d row(s)", len(rows))
    print(f"{'IP':<16} {'State':<8} {'Port':<7} {'Service':<10} Product/Version")
    for ip, state, portid, name, product, version in rows:
        port_text = portid or "-"
        print(f"{ip:<16} {state:<8} {port_text:<7} {name:<10} {product} {version}".rstrip())

if __name__ == "__main__":
    main()
```

Line-by-line explanation of the important parts:

- `import xml.etree.ElementTree as ET` imports the standard-library XML parser with a short alias (this is the required `xml.etree.ElementTree` usage; no third-party library).
- `ET.parse(path)` reads and parses the whole file into a tree; `tree.getroot()` returns the `<nmaprun>` root element.
- `root.findall("host")` returns a list of direct `<host>` children — one per scanned host that responded.
- `host.find("status")` finds the `<status>` child; `status.get("state")` reads its `state` attribute ("up" or "down"). The `if status is not None` guard prevents a crash if the element is absent.
- `host.find("address")` and `address.get("addr")` obtain the IP address from the `<address>` element's attributes.
- `host.find("ports")` gets the `<ports>` container; if it is `None`, the host had no ports reported, so we yield a row with `None` values.
- `ports.findall("port")` iterates each open/filtered port; `port.get("portid")` reads the port number and `port.find("service")` gets service details.
- `service.get("name")`, `service.get("product")`, and `service.get("version")` read the service name, product, and version attributes. Nmap may omit product/version if it could not identify them, so defaults are empty strings.
- The function `yield`s rows instead of building a list, which is memory-efficient for large scans; `main()` converts to a list for counting and printing.
- `logging.info` and `logging.error` use the standard-library logging module for operational messages; argument validation prevents running with no file.

4. Run the parser:

```bash
python parse_nmap.py scan.xml
```

Expected illustrative output:

```text
INFO: Parsing Nmap XML: scan.xml
INFO: Parsed 2 row(s)
IP               State    Port    Service    Product/Version
192.168.56.20    up       22      ssh        OpenSSH 9.6p1 Ubuntu
192.168.56.20    up       80      http       Apache httpd 2.4.58
```

5. Extend the report (optional) by filtering only high-risk ports such as 23 (Telnet), 445 (SMB), or 3389 (RDP), demonstrating how a parser can drive exposure auditing. This is the basis of [[Automated-Port-Auditing]].

## Commands

| Command | Purpose | Key flags | Privileges | Expected output | Common error |
|---|---|---|---|---|---|
| `ping -c 2 192.168.56.20` | Verify own target is up | `-c` count | none | two replies | unreachable → check VM |
| `nmap -sV -oX scan.xml 192.168.56.20` | Scan own lab host to XML | `-sV`, `-oX` | user (root optional) | port summary | wrong target → stop |
| `head -n 40 scan.xml` | Inspect XML structure | `-n` lines | none | XML tags | file missing → scan failed |
| `python parse_nmap.py scan.xml` | Parse and report | script arg | none (venv) | INFO lines + table | usage error → supply file |

## Scripts

The complete `parse_nmap.py` script is in Step 3. It uses only the Python standard library (`xml.etree.ElementTree`, `logging`, `sys`) and requires no pip installs; the venv is for consistency with the other Python labs. It reads a local XML file and never contacts the network. To reuse it for another authorised lab network, scan that network into XML first, then pass the new filename — but never scan outside private lab ranges such as 192.168.56.0/24, 10.0.0.0/24, or 172.16.0.0/16.

## Expected Output

| Nmap XML element | Parsed value | Report column |
|---|---|---|
| `host/address@addr` | 192.168.56.20 | IP |
| `host/status@state` | up | State |
| `host/ports/port@portid` | 22 | Port |
| `port/service@name` | ssh | Service |
| `port/service@product` + `@version` | OpenSSH 9.6p1 | Product/Version |

The deliverable is a clean table derived from XML. Compared with reading Nmap's human output, a parser gives repeatable, machine-consumable results that can feed dashboards, diff against baselines, and trigger alerts when a new port appears. That is the essence of security automation; see [[Network-Security-Automation]] and [[Log-Analysis-Automation]].

## Packet-Level Explanation

The XML does not itself contain packets, but the fields it reports come from Nmap's probes. For the lab target:

| Probe | Layer | What it reveals |
|---|---|---|
| ARP / ICMP echo | Layer 2/3 | Host is up and its MAC/IP |
| TCP SYN to port | Layer 4 | Port open (SYN-ACK) or closed (RST) |
| Service probe | Layer 7 | Banner/product/version strings |

A normal result is SSH on 22 and perhaps HTTP on 80 on your lab VM. Abnormal results would be an unexpected service (for example Telnet on 23 or a database on 3306 exposed to the lab network), which a parsed report makes obvious. Defenders use parsed inventories to spot exposure drift; attackers use the same data to plan. The difference is authorisation and intent. Because the scan in this lab is limited to 192.168.56.20, all packets stay on your isolated network.

## Security Analysis

Parsing Nmap XML turns a one-off scan into a repeatable control. Regular scans of your own lab, diffed over time, reveal new open ports or services — possible signs of misconfiguration or compromise. The report supports exposure management: you can flag risky services and track remediation. Limitations: version detection can be wrong (banners can be misleading or deliberately falsified), filtered ports appear differently from open ones, and a scan is only a point-in-time snapshot. hosts that are down or firewalled may be missed. Also, XML parsing assumes the file is trusted; a maliciously crafted XML could exploit a parser, so parse only files you generated. On real networks, prefer agent-based inventory and configuration management data where possible, and always have authorisation before active scanning.

## Verification

- [ ] The scan targeted only 192.168.56.20 inside the lab subnet.
- [ ] `scan.xml` exists and contains `<nmaprun>`, `<host>`, and `<port>` elements.
- [ ] The parser ran inside the venv with no third-party packages.
- [ ] The report lists the known open ports (22 and optionally 80) of your own VM.
- [ ] Service names and versions match the console Nmap output.
- [ ] No public or third-party address appears in the XML or report.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `nmap: command not found` | Nmap not installed | `sudo apt install nmap` |
| `ParseError` in parser | XML file truncated | Re-run Nmap to regenerate `scan.xml` |
| Empty report / zero rows | Target down or wrong file | Verify target with ping; check filename |
| `usage:` error printed | Missing filename argument | Run `python parse_nmap.py scan.xml` |
| Service version blank | Nmap could not identify service | Normal; product/version attributes may be absent |

## Cleanup

1. Deactivate the venv: `deactivate`.
2. Remove `scan.xml` if it contains details you no longer need, and optionally the `venv` directory. Keep `parse_nmap.py` for later labs.
3. Power down the target VM or leave it in its snapshotted lab state.
4. Confirm no Nmap process remains: `pgrep -af nmap` should print nothing.

## Questions

1. Why is `ElementTree` a good choice for parsing Nmap XML compared with regular expressions?
2. What is the difference between `find()` and `findall()` in ElementTree, and where is each used in the script?
3. Why does the script guard against `None` when reading `status`, `address`, or `ports`?
4. How could you extend the parser to alert on a newly opened high-risk port?
5. What are two limitations of using service banners for version detection?

## References

- [Nmap Reference Guide: XML output (`-oX`)](https://nmap.org/book/man-output.html) — Nmap Project, current. Accessed 2026-11-23.
- [Nmap XML output DTD](https://nmap.org/book/nmap-dtd.html) — Nmap Project, current. Accessed 2026-11-23.
- [Python xml.etree.ElementTree documentation](https://docs.python.org/3/library/xml.etree.elementtree.html) — Python Software Foundation, current. Accessed 2026-11-23.
- [Python logging documentation](https://docs.python.org/3/library/logging.html) — Python Software Foundation, current. Accessed 2026-11-23.
- [RFC 793: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793) — IETF, 1981. Accessed 2026-11-23.
- [NIST SP 800-53 Rev. 5 (CM-8 and RA-5 controls)](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST, 2020. Accessed 2026-11-23.
