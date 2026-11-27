---
title: Nmap Cheat Sheet
module: References and Resources
category: Cheat Sheets
resource_type: cheat-sheet
difficulty: intermediate
status: ACTIVE
last_verified: 2026-11-27
tags:
  - cheat-sheet
  - networking
  - nmap
  - scanning
url: https://nmap.org/book/man.html
related_modules:
  - 01-Networking-Fundamentals/
  - 03-Network-Security/
  - 05-Linux-and-Ethical-Hacking-Tools/
  - 08-Penetration-Testing/
  - 15-References-and-Resources/
---

# Nmap Cheat Sheet

> [!info]+ Key idea
>
> Nmap is an open source network exploration and security auditing tool. It discovers hosts, services, operating systems, and packet filters by sending crafted IP packets and analysing the replies.

## 1. Topic and Purpose

The Nmap Reference Guide describes Nmap as a tool for network exploration and security auditing that uses raw IP packets to determine which hosts are available, which services they offer, which operating systems they run, and what packet filters are in use. Administrators also use it for inventory, upgrade scheduling, and uptime monitoring.

Nmap output is a list of scanned targets with an "interesting ports table". A port state is `open`, `filtered`, `closed`, `unfiltered`, `open|filtered`, or `closed|filtered`. Open means an application is listening. Filtered means a firewall or filter blocks the probe so Nmap cannot tell whether the port is open. Closed means no application is listening. Unfiltered means the port responds but Nmap cannot determine its state.

This cheat sheet summarizes the option families from the official reference guide: target specification, host discovery, port scanning techniques, port specification, version detection, OS detection, scripting, timing, evasion, and output. Every example targets a local lab address.

> [!warning]+ Authorized use only
>
> Scan a host only when you own it or have explicit written permission. The examples use `192.168.56.0/24`, a private lab network. Scanning third-party systems can be illegal and can disrupt services.

## 2. Prerequisites

- A lab network with at least one target virtual machine.
- Nmap installed on the scanning host. The reference guide describes the latest version available from the official download page.
- Permission to send probes on the lab network.
- Understanding of TCP flags, ports, and IP addresses from [[TCP-IP-Cheat-Sheet]].
- A note-taking plan to record commands, versions, and results.

## 3. Command Summary

| Option family | Example option | Purpose |
|---|---|---|
| Target | `nmap 192.168.56.10` | Scan one lab host |
| Target | `nmap 192.168.56.0/24` | Scan a lab subnet |
| Host discovery | `-sn` | Ping scan, no port scan |
| Host discovery | `-Pn` | Treat hosts as up without discovery |
| Scan technique | `-sS` | TCP SYN scan, requires raw packet privilege |
| Scan technique | `-sT` | TCP connect scan, no raw privilege |
| Scan technique | `-sU` | UDP scan |
| Port specification | `-p 22,80,443` | Scan selected ports |
| Port specification | `-p-` | Scan all 65535 TCP ports |
| Version | `-sV` | Probe service versions |
| OS | `-O` | Guess the operating system |
| Aggressive | `-A` | Enable OS, version, scripts, and traceroute |
| Timing | `-T4` | Faster timing template |
| Output | `-oN` | Write normal output to a file |

## 4. Syntax and Parameters

The synopsis in the reference guide is `nmap [Scan Type...] [Options] {target specification}`. Options can appear before or after scan types, and the target is usually last.

### Target specification

| Form | Meaning |
|---|---|
| `192.168.56.10` | Single IPv4 address |
| `192.168.56.0/24` | CIDR network |
| `192.168.56.1-20` | Address range |
| `labhost.example` | DNS name |
| `192.168.56.10,12,15` | Comma-separated list |
| `-iL targets.txt` | Read targets from a file |

Nmap accepts IPv6 addresses and hostnames. Name resolution can add delay; use `-n` to disable it when working only with addresses.

### Host discovery

| Option | Meaning |
|---|---|
| `-sn` | Ping scan only, do not scan ports |
| `-Pn` | Skip host discovery |
| `-PSport` | TCP SYN discovery on a port |
| `-PAport` | TCP ACK discovery on a port |
| `-PUport` | UDP discovery on a port |
| `-PE` | ICMP echo discovery |
| `-n` | Never resolve DNS |

`-sn` is useful for building an inventory of live lab hosts. `-Pn` is useful when a host blocks discovery probes but you are authorized to scan its ports.

### Port scanning techniques

| Option | Technique |
|---|---|
| `-sS` | SYN scan, also called half-open scan |
| `-sT` | TCP connect scan using the operating system's connect call |
| `-sU` | UDP scan |
| `-sA` | TCP ACK scan, used to map firewall rules |
| `-sN`, `-sF`, `-sX` | NULL, FIN, and Xmas scans |
| `-sI` | Idle scan using a zombie host, advanced and lab only |
| `-sO` | IP protocol scan |

A SYN scan sends a SYN and examines the reply without completing the connection. A connect scan completes the TCP handshake and is used when raw packet privileges are unavailable. SYN scan requires appropriate privileges on most systems.

### Port specification

| Option | Meaning |
|---|---|
| `-p 22` | One port |
| `-p 22,80,443` | Several ports |
| `-p 1-1024` | A range |
| `-p-` | All ports from 1 to 65535 |
| `-F` | Fast mode, a smaller set of common ports |
| `--top-ports 100` | The 100 most common ports |

### Service and OS detection

`-sV` probes open ports to determine service name and version. `--version-intensity` controls how many probes are sent. `-O` guesses the operating system from TCP/IP stack behaviour. `-A` enables OS detection, version detection, script scanning, and traceroute together. The reference guide warns that `-A` is more intrusive than a simple scan and can be noisy in logs.

### Nmap Scripting Engine

`-sC` runs the default script set. `--script <name>` runs a named script. Scripts are grouped into categories such as `safe`, `discovery`, `default`, and `vuln`. Use only scripts you understand, and avoid vulnerability scripts outside an authorized lab. NSE output appears under each port or host.

### Timing and output

`-T0` through `-T5` select timing templates, with `-T3` as the default and `-T4` as a commonly used lab speed. `-T5` is aggressive and can cause inaccurate results or disruption. Output options include `-oN file` for normal text, `-oX file` for XML, `-oG file` for grepable text, and `-oA prefix` for all three.

## 5. Practical Examples

All examples below use the lab network `192.168.56.0/24`.

### Example 1 — Discover live lab hosts

```bash
nmap -sn 192.168.56.0/24
```

Output lists each responsive host with a MAC address and vendor when available. This is an inventory step, not a port scan.

### Example 2 — Scan common ports on one lab host

```bash
nmap -sS -F 192.168.56.10
```

`-sS` uses a SYN scan and `-F` limits the port set. The result shows open ports and service names from Nmap's services file.

### Example 3 — Version detection on selected ports

```bash
nmap -sV -p 22,80,443 192.168.56.10
```

The output adds a VERSION column, such as `OpenSSH 9.x` or `Apache httpd 2.4.x`. Version guesses are not proof of a vulnerability; verify against the official advisory.

### Example 4 — Save all output formats

```bash
nmap -A -T4 -oA lab-scan 192.168.56.10
```

This creates `lab-scan.nmap`, `lab-scan.xml`, and `lab-scan.gnmap`. Store the files with the command and timestamp in the lab report.

### Example 5 — Run default scripts in the lab

```bash
nmap -sC -sV -p 80,443 192.168.56.10
```

Default scripts may reveal HTTP titles, certificate information, or service metadata. Review each script's purpose before running it.

### Example 6 — UDP scan on a lab host

```bash
nmap -sU -p 53,123 192.168.56.10
```

UDP scans are slower because UDP has no handshake. Open ports may respond, while filtered ports produce ICMP errors. `open|filtered` is a common result.

## 6. Output Format

Illustrative Nmap output for a simple scan:

```text
Starting Nmap 7.9x at 2026-11-27 10:00 UTC
Nmap scan report for 192.168.56.10
Host is up (0.00041s latency).

PORT     STATE  SERVICE     VERSION
22/tcp   open   ssh         OpenSSH 9.x
80/tcp   open   http        Apache httpd 2.4.x
443/tcp  closed https

Nmap done: 1 IP address (1 host up) scanned in 1.23 seconds
```

The official reference guide shows a similar table with `PORT`, `STATE`, `SERVICE`, and `VERSION` columns, plus host information such as device type, OS details, and network distance when detection is requested. This output is illustrative and was not generated in this environment.

Port state meanings:

| State | Meaning |
|---|---|
| open | An application accepts connections |
| closed | No application listens, but the host responded |
| filtered | A filter blocks the probe |
| unfiltered | The port responds but state is unclear |
| open|filtered | Nmap cannot distinguish open from filtered |
| closed|filtered | Nmap cannot distinguish closed from filtered |

## 7. Common Errors

| Error | Cause | Fix |
|---|---|---|
| Requires root privileges | SYN scan needs raw packet access | Use `-sT` in the lab or grant the required capability |
| Host seems down | Discovery probes blocked | Use `-Pn` for an authorized host |
| All ports filtered | Firewall or wrong address | Verify the address and lab topology |
| Slow scan | Conservative timing or UDP | Use `-T4` in a controlled lab and narrow ports |
| Inaccurate OS guess | Firewall or unusual stack | Treat OS output as a guess, not a fact |
| Script error | Missing script dependencies | Update Nmap scripts and read the script documentation |
| XML parse error | Interrupted output | Rerun the scan and let it finish |

## 8. Troubleshooting

1. Confirm the target is in the authorized lab range.
2. Run `nmap -sn` first to see whether the host responds.
3. If the host blocks discovery, use `-Pn` with explicit permission.
4. Start with `-F` or a small port list before a full scan.
5. Compare `-sS` and `-sT` results; a difference suggests filtering or privilege issues.
6. Use `-v` to increase output detail during debugging.
7. Use `--reason` to see why Nmap assigned a port state.
8. Save output with `-oA` so results can be compared later.
9. Record Nmap version, command, date, and target scope in the report.

## 9. Security Considerations

- Scanning can be logged and can disturb fragile services. Keep ranges small in a lab.
- Version detection sends probes that may be interpreted as malicious by monitoring tools.
- Do not scan systems outside your authorization. A `/24` scan against an unrelated network is not a learning exercise.
- Nmap scripts can interact with services in ways that change state. Prefer `safe` category scripts.
- Treat OS and version guesses as leads. Confirm with local configuration or official documentation.
- Store scan output securely. It reveals internal topology and service versions.
- Do not use evasion options to hide activity from a network you do not control.
- Follow the rules of engagement in `08-Penetration-Testing/Rules-of-Engagement/` for any authorized engagement.

## 10. Related Notes

- [[Netcat-Cheat-Sheet]] — manual connections to a discovered service in the lab.
- [[Wireshark-Filters-Cheat-Sheet]] — inspect scan packets in a capture.
- [[tcpdump-Cheat-Sheet]] — command-line capture of scan traffic.
- [[TCP-IP-Cheat-Sheet]] — port states and TCP flags.
- [[Linux-Networking-Cheat-Sheet]] — local interface and firewall checks.

## References

- [Nmap Reference Guide](https://nmap.org/book/man.html) — Nmap Project. Fetched 2026-11-27. Confirmed the synopsis, port state definitions, option families, the `-A` description, and the representative output format.
- [Nmap official documentation](https://nmap.org/docs.html) — Nmap Project. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
- [Nmap Scripting Engine documentation](https://nmap.org/book/nse.html) — Nmap Project. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
- [RFC 793: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793.txt) — DARPA, September 1981. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
- [Nmap Download page](https://nmap.org/download.html) — Nmap Project. Referenced by the fetched manual page as the source of the latest version.
