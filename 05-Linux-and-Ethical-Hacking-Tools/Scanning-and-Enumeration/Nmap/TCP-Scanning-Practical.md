---
title: TCP Scanning Practical
aliases:
  - Nmap TCP Scan Lab
  - Practical SYN and Connect Scans
  - TCP Port Scanning Workflow
tags:
  - nmap
  - tcp
  - port-scanning
  - practical
  - lab
type: command-reference
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# TCP Scanning Practical

> [!info]+ Key idea
>
> A TCP port scan is a controlled experiment: Nmap sends a crafted packet to each port and classifies the reply. In the lab you already know which ports are listening, so you can connect every port state in the output to a real packet and a real reason.

> [!warning]+ Authorized use only
>
> Scan only `192.168.56.20` and the private range `192.168.56.0/24` on an isolated host-only network. Use `-T3` or slower. Do not scan public hosts. Take a snapshot before the exercises, and use the dummy lab account only.

## Relationship to the theory path

Packet construction details for each TCP scan belong to `Reconnaissance-Tools/Nmap/SYN-Scan.md`, `Reconnaissance-Tools/Nmap/TCP-Connect-Scan.md`, and `Reconnaissance-Tools/Nmap/Port-Scanning-Nmap.md`. The stealth-scan variants are explained in `Reconnaissance-Tools/Nmap/FIN-Scan.md`, `NULL-Scan.md`, `Xmas-Scan.md`, `ACK-Scan.md`, and `Window-Scan.md`. This note is only the hands-on layer: choosing flags, building commands, reading state and reason columns, and writing a defensible result. The shared lab setup is in [[Nmap-Practical-Overview]], and discovery comes first in [[Host-Discovery-Practical]].

> [!note]+ Version basis and verification
>
> Commands are written for Nmap 7.9x syntax from the official Reference Guide and were not executed while this note was written. Confirm with `nmap -V`. Output blocks labelled illustrative are interpretation examples, not captured results.

## Establish ground truth first

On the target `192.168.56.20`, record the listeners before scanning:

```bash
sudo ss -lntp
```

`sudo ss -lntp` lists listening (`-l`) TCP (`-t`) sockets with numeric addresses (`-n`) and owning processes (`-p`). Root privileges are needed to see process names for sockets owned by other users. Suppose the result shows `sshd` on port 22 and a Python HTTP server on port 80. Every scan result in this note should be checked against that list.

Decide in advance which ports to scan. Three selection styles cover most lab work:

```bash
nmap -sS -F 192.168.56.20
nmap -sS --top-ports 100 192.168.56.20
nmap -sS -p 21,22,80,443,445 192.168.56.20
```

`-F` scans the 100 most common ports from Nmap's service table, which is faster than the default 1,000. `--top-ports 100` is an explicit version of the same idea and makes the count visible in a report. `-p 21,22,80,443,445` scans an exact list, which is best when testing a known service set. Omitting `-p` scans the default 1,000 TCP ports.

## Choosing the scan type

| Flag | Method | Privilege needed | Lab use |
|---|---|---|---|
| `-sS` | SYN scan, half-open | Root or raw-socket capability | Default choice when privileged |
| `-sT` | Full TCP connect | None | Default when unprivileged; verbose application logs |
| `-sF` | FIN scan | Raw sockets | Compare how a stack answers unusual flags |
| `-sN` | NULL scan | Raw sockets | No flags set in the packet |
| `-sX` | Xmas scan | Raw sockets | FIN, URG, and PUSH set |
| `-sA` | ACK scan | Raw sockets | Firewall rule mapping rather than open-port discovery |
| `-sW` | Window scan | Raw sockets | Window-size behaviour on some systems |

Use `-sS` as the baseline in this path. Compare others only to observe how reply classification changes.

```mermaid
flowchart TD
    A["Ground truth from ss"] --> B["Select port set"]
    B --> C{"Root or raw sockets?"}
    C -->|"yes"| D["Run -sS"]
    C -->|"no"| E["Run -sT"]
    D --> F["Read state and reason"]
    E --> F
    F --> G["Compare with ss"]
    G --> H["Save XML and interpret"]
```

The branch exists because privileges change the packets. A report must name the scan type, otherwise the same open port can imply different evidence.

## Exercise 1: SYN scan with explicit ports

```bash
sudo nmap -sS -p 21,22,80,443,445 --reason 192.168.56.20 -oA nmap/tcp-syn
```

`sudo` supplies raw-socket privilege. `-sS` selects the SYN scan. `-p 21,22,80,443,445` limits the experiment to five ports with known expectations. `--reason` prints the reply that determined each state. `-oA nmap/tcp-syn` saves text, XML, and grepable output.

Illustrative output (lab demonstration, not captured from a live scan):

```text
PORT     STATE  SERVICE  REASON
21/tcp   closed ftp      reset
22/tcp   open   ssh      syn-ack
80/tcp   open   http     syn-ack
443/tcp  closed https    reset
445/tcp  closed microsoft-ds reset
```

Interpretation against the ground truth: ports 22 and 80 have listeners, so SYN-ACK is expected. Ports 21, 443, and 445 have no listener, so the target replies with RST and Nmap records `closed`. Note that `closed` is a positive finding: it proves a host answered, which is different from `filtered`, where no answer was attributed to the port.

Add verbosity to see Nmap's progress and any fallback:

```bash
sudo nmap -sS -v -p 21,22,80,443,445 192.168.56.20
```

`-v` increases verbosity. If Nmap cannot create a raw socket, it prints a warning and falls back to `-sT`; record that change because the packet evidence changes from half-open to a completed handshake.

## Exercise 2: connect scan as the unprivileged comparison

```bash
nmap -sT -p 21,22,80,443,445 --reason 192.168.56.20 -oA nmap/tcp-connect
```

`-sT` uses the operating system's `connect()` call, which completes the three-way handshake for open ports. `--reason` shows `syn-ack` for open ports and `reset` for closed ones. This command works without `sudo`, which makes it the safe choice on a system where you cannot obtain raw sockets.

Compare the two saved text files:

```bash
diff -u nmap/tcp-syn.nmap nmap/tcp-connect.nmap
```

`diff -u` prints unified differences between two files. Expect port states to match in a quiet lab, while headers, timing lines, and scan-type wording differ. The important lesson is that equal states do not mean identical traffic: the connect scan leaves completed connections in application logs, while the SYN scan generally does not complete the handshake.

## Exercise 3: the firewall-dependent states

To see `filtered`, add a temporary rule on the lab target that drops packets to a chosen port.

```bash
sudo iptables -A INPUT -p tcp --dport 8080 -j DROP
sudo nmap -sS -p 8080 --reason 192.168.56.20
```

`iptables -A INPUT` appends a rule to the input chain. `-p tcp --dport 8080` matches TCP packets to port 8080. `-j DROP` silently discards them. The scan then receives no reply for that port.

Illustrative output (lab demonstration, not captured from a live scan):

```text
PORT     STATE    SERVICE REASON
8080/tcp filtered http-proxy no-response
```

`filtered` means Nmap cannot determine whether the port is open because something between scanner and target prevented a verdict. `no-response` is the reason string after retransmissions fail. Remove the rule after the exercise:

```bash
sudo iptables -D INPUT -p tcp --dport 8080 -j DROP
```

`-D INPUT` deletes the matching rule. Always restore the target state before moving on.

> [!important]+ Do not over-claim filtered results
>
> A `filtered` port is not proof of a firewall rule. It can also mean a host is down, a route is broken, or a rate limit dropped the reply. In the lab you know which cause you introduced; in a real engagement you must say "no reply was received" and list possible causes.

## Exercise 4: unusual flag combinations

These commands compare how the target stack answers packets that do not start a normal connection:

```bash
sudo nmap -sF -p 22,80 --reason 192.168.56.20
sudo nmap -sN -p 22,80 --reason 192.168.56.20
sudo nmap -sX -p 22,80 --reason 192.168.56.20
sudo nmap -sA -p 22,80 --reason 192.168.56.20
```

`-sF` sets only the FIN flag, `-sN` sets no flags, `-sX` sets FIN, URG, and PUSH, and `-sA` sets only ACK. On many systems a closed port answers with RST while an open port ignores these probes, producing `open|filtered`. `--reason` records the decisive response or `no-response`.

Illustrative output (lab demonstration, not captured from a live scan):

```text
PORT    STATE         SERVICE REASON
22/tcp  open|filtered ssh     no-response
80/tcp  open|filtered http    no-response
```

The `open|filtered` state is deliberately ambiguous. Resolve it by adding `-sV` or by comparing with the `-sS` result. This is a practical rule, not a theory claim: the extra probes in `-sV` often generate a response that separates the two possibilities.

## Port state reference for reporting

| State | Decisive reply | What you may write in a report |
|---|---|---|
| open | SYN-ACK or application data | Service accepted a connection attempt |
| closed | RST | Host answered but no listener was found |
| filtered | No reply after retries | A device prevented a verdict |
| unfiltered | RST to ACK probe | Port is reachable but state undetermined by this scan |
| open\|filtered | No reply to certain probes | Ambiguous; needs a follow-up probe |
| closed\|filtered | Ambiguous ICMP error | Rare; needs a follow-up probe |

## Performance controls

Two timing controls are useful when a small lab scan behaves slowly:

```bash
sudo nmap -sS -p 22,80 --max-retries 1 --host-timeout 30s 192.168.56.20
sudo nmap -sS --top-ports 100 --min-rate 10 192.168.56.20
```

`--max-retries 1` limits retransmissions to one, reducing traffic when you already know the host is local and quiet. `--host-timeout 30s` stops work on a host after 30 seconds, which prevents one unresponsive address from consuming the whole exercise. `--min-rate 10` asks Nmap to maintain at least roughly 10 packets per second. Do not raise these aggressively in a shared lab; the purpose is learning classification, not speed.

## Python XML parsing: port states and reasons

The XML output stores each port as a `port` element with `state` and optional `service` children. This script produces a compact table from a TCP scan and counts each state.

```python
#!/usr/bin/env python3
from collections import Counter
import xml.etree.ElementTree as ET

tree = ET.parse("nmap/tcp-syn.xml")
root = tree.getroot()

counts = Counter()
for host in root.findall("host"):
    ports = host.find("ports")
    if ports is None:
        continue
    address = host.find("address")
    ip = address.get("addr") if address is not None else "unknown"
    for port in ports.findall("port"):
        state = port.find("state")
        service = port.find("service")
        if state is None:
            continue
        value = state.get("state")
        reason = state.get("reason", "none")
        name = service.get("name", "?") if service is not None else "?"
        counts[value] += 1
        print(f"{ip} {port.get('portid')}/{port.get('protocol')} "
              f"{value:14} {name:12} {reason}")

print("Summary:", dict(counts))
```

`ET.parse` loads the file from `-oA`. `host.find("ports")` may be `None` when a host was down or no ports were reported, so the script skips those entries. Each `port` element carries `portid` and `protocol` attributes. Its `state` child supplies `state` and `reason`; its optional `service` child supplies a name. `Counter` tallies the states for a quick sanity check.

Expected behaviour with the illustrative scan above is two `open` rows and three `closed` rows. If your counts differ, compare with `sudo ss -lntp` on the target before changing the scan.

## Security analysis

From the defender's perspective, each scan type has a different observable signature:

- SYN scans create half-open entries in the target's connection table and typically avoid application-layer logs.
- Connect scans appear in service logs as completed connections from the scanner address.
- FIN, NULL, and Xmas scans are unusual enough that a simple packet rule can flag them.
- ACK scans reveal firewall policy because they elicit RST replies from allowed paths.

Mitigation in a real environment includes stateful firewall rules, connection-rate limits, and logging of unusual TCP flag combinations. In the lab, use `tcpdump` on the target to verify what actually arrived:

```bash
sudo tcpdump -ni eth0 tcp and host 192.168.56.10
```

`-n` disables name resolution, `-i eth0` selects the interface, and the filter expression shows only TCP packets involving the scanner. Stop the capture with Ctrl+C. This gives independent evidence for the reason strings in Nmap's output.

Limitations to state in a report: port state is a point-in-time observation; retransmission and timing can change the verdict; NAT or a proxy between scanner and target may answer on behalf of the host; and `open|filtered` is not a finding until resolved.

## Common errors

| Symptom | Cause | Fix |
|---|---|---|
| Fallback message about raw sockets | Missing privilege | Use `sudo` or accept `-sT` and record it |
| All ports `filtered` | Wrong target or firewall rule left in place | Verify address and `sudo iptables -L` |
| Service names look wrong | Nmap guessed from port number | Add `-sV` to probe the actual service |
| Python script prints no ports | Parsed the discovery XML by mistake | Point it at `tcp-syn.xml` |
| `iptables` rule remains after lab | Cleanup skipped | Run the matching `-D INPUT` command |

## Option-by-option reference

Every flag used in this note has a specific effect on what Nmap sends or prints. The table collects them in one place for review before a scan.

| Option | Role | Practical consequence |
|---|---|---|
| `-sS` | SYN scan | Sends SYN only; needs raw sockets; avoids a completed handshake |
| `-sT` | Connect scan | Uses `connect()`; works without privilege; leaves completed connections in logs |
| `-sF` | FIN scan | Sets FIN only; often yields `open\|filtered` on modern stacks |
| `-sN` | NULL scan | Sets no TCP flags; same ambiguity as FIN |
| `-sX` | Xmas scan | Sets FIN, URG, and PUSH; easily recognised by defenders |
| `-sA` | ACK scan | Sets ACK only; maps firewall behaviour, not open ports |
| `-sW` | Window scan | Inspects TCP window values in RST replies |
| `-p` | Port specification | Limits the experiment to a named list or range |
| `-F` | Fast mode | Scans the 100 most common ports instead of the default 1,000 |
| `--top-ports N` | Top ports | Scans the N most common ports from Nmap's data files |
| `-r` | Sequential order | Disables random port order; useful when reading a capture |
| `--reason` | Explain states | Adds the reply that decided each state |
| `-v` | Verbose | Reports progress and any fallback from `-sS` to `-sT` |
| `--max-retries 1` | Retry cap | Reduces wait time but can increase ambiguous results |
| `--host-timeout 30s` | Host time limit | Stops a slow host from consuming the whole exercise |
| `--min-rate 10` | Minimum rate | Smooths slow scans; raise only with a reason |
| `-oA` | All formats | Saves text, XML, and grepable output together |

Port selection is a reporting decision as much as a technical one. `-F` and `--top-ports 100` are fast, but a report must name the selection method because a service outside that set would not be detected. An explicit `-p` list is the most reproducible choice when you already know what should be listening. `-r` is rarely needed, but it makes packet captures easier to follow because ports are scanned in numerical order.

The reason column is the most valuable part of `--reason`. `syn-ack` supports an open verdict, `reset` supports a closed verdict, and `no-response` after retries supports `filtered` or `open|filtered` depending on the scan type. Copy these strings into your working notes alongside the port number; they are what make a finding defensible.

## Verification checklist

Before finalising a TCP scan result, work through these checks:

1. Confirm the target address with `ip -4 addr show` on the target.
2. Record ground truth with `sudo ss -lntp` and note which ports should be open.
3. Confirm privilege with `id -u`; a zero result means raw sockets should work.
4. Check verbose output for a fallback message from `-sS` to `-sT`.
5. Confirm every `open` state has a matching listener in ground truth, or explain the discrepancy.
6. Confirm every `closed` state has a `reset` reason.
7. Remove any temporary `iptables` rule with `iptables -D INPUT` and repeat the scan once to confirm the state returned to normal.
8. Parse the XML and compare the port count with the `Not shown` line in normal output.

A mismatch between step 5 and the scan is not automatically an error. A firewall, a proxy, or a service bound to a different interface can explain it. Write the discrepancy down and investigate rather than editing the scan result.

## Cleanup

Delete any temporary firewall rules with `iptables -D`, stop services started only for the exercise, and restore both VM snapshots. Keep the XML files as evidence for [[Scan-Comparison]] and [[Result-Analysis-Practical]].

## Knowledge check

1. What reply makes Nmap report `open` in a SYN scan?
2. Why is `closed` stronger evidence of a live host than `open|filtered`?
3. What changes in the target logs between `-sS` and `-sT`?
4. Why must `-Pn` not be applied to an entire lab range by default?
5. Which XML child element holds the `reason` attribute for a port?

## References

- [Nmap Reference Guide: Scan Techniques](https://nmap.org/book/man-port-scanning-techniques.html) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap Port Scanning Documentation](https://nmap.org/book/scan-methods.html) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap Reference Guide: Port Specification and Scan Order](https://nmap.org/book/man-port-specification.html) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap XML Output Documentation](https://nmap.org/book/output-formats-xml-output.html) — Nmap Project, current. Accessed 2026-11-25.
- [Python `xml.etree.ElementTree` Documentation](https://docs.python.org/3/library/xml.etree.elementtree.html) — Python Software Foundation, 3.11+. Accessed 2026-11-25.
- [Linux `ss` Manual](https://man7.org/linux/man-pages/man8/ss.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Linux `iptables` Manual](https://man7.org/linux/man-pages/man8/iptables.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
