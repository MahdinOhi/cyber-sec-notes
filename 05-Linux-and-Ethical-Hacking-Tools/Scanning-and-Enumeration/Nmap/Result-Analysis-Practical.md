---
title: Nmap Result Analysis Practical
aliases:
  - Analyze Nmap Results
  - Practical Scan Interpretation
  - Nmap Evidence to Findings
tags:
  - nmap
  - analysis
  - reporting
  - practical
  - lab
type: command-reference
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Nmap Result Analysis Practical

> [!info]+ Key idea
>
> Analysis is the step that converts scanner output into justified statements. In the lab you know the real state of the target, so you can test each claim against ground truth, a packet capture, and the saved XML before writing it into a report.

> [!warning]+ Authorized use only
>
> Analyse only scans you produced against `192.168.56.0/24` on the isolated lab network. Do not publish results about systems you do not own, and do not include real credentials in reports. Restore snapshots after the exercise.

## Relationship to the theory path

Output format definitions are in `Reconnaissance-Tools/Nmap/Output-Formats.md`, XML structure is in `Reconnaissance-Tools/Nmap/XML-Output.md`, and causes of unusual results are in `Reconnaissance-Tools/Nmap/Nmap-Troubleshooting.md`. Port-state theory is in `Reconnaissance-Tools/Nmap/Port-Scanning-Nmap.md`. This note is only the hands-on analysis workflow: reading a result, checking it against evidence, assigning confidence, and reporting. The full path is in [[Nmap-Practical-Overview]], with comparison data in [[Scan-Comparison]] and output handling in [[XML-Output-Practical]].

> [!note]+ Version basis and verification
>
> Commands are written for Nmap 7.9x syntax from the official Reference Guide and were not executed while this note was written. Verify with `nmap -V`. All output blocks labelled illustrative are interpretation examples, not captured results.

## The analysis workflow

```mermaid
flowchart TD
    A["Saved scan output"] --> B["Read header and summary"]
    B --> C["List host states and reasons"]
    C --> D["List port states and reasons"]
    D --> E["Check service and script evidence"]
    E --> F["Compare with ground truth"]
    F --> G["Compare with packet capture"]
    G --> H["Assign confidence per finding"]
    H --> I["Write report with commands"]
```

The two comparison steps are what turn output into analysis. Without them you are transcribing, not analysing.

## Prepare a scan with multiple outcomes

Run a scan that produces open, closed, and filtered states so there is something to interpret:

```bash
sudo iptables -A INPUT -p tcp --dport 8080 -j DROP
sudo nmap -sS -sV --top-ports 20 --reason 192.168.56.20 -oA nmap/analysis-main
```

The `iptables` rule drops packets to port 8080 on the lab target, creating a filtered state. `-sS` establishes states, `-sV` probes identified services, `--top-ports 20` limits the scan, and `--reason` records decisive replies. `-oA nmap/analysis-main` saves text, XML, and grepable output. Remove the rule after analysis:

```bash
sudo iptables -D INPUT -p tcp --dport 8080 -j DROP
```

On the target, save ground truth:

```bash
sudo ss -lntp
```

`sudo ss -lntp` lists listening TCP sockets with process names. This list is your reference for which ports should be open.

## Illustrative output for interpretation

Illustrative output (lab demonstration, not captured from a live scan):

```text
Starting Nmap 7.94 ( https://nmap.org ) at 2026-11-25 09:40 UTC
Nmap scan report for 192.168.56.20
Host is up (0.00019s latency).
Not shown: 17 closed tcp ports (reset)
PORT     STATE    SERVICE VERSION
22/tcp   open     ssh     OpenSSH 9.6p1 Ubuntu 3ubuntu13.5
80/tcp   open     http    SimpleHTTPServer 0.6 (Python 3.12.3)
8080/tcp filtered http-proxy
Nmap done: 1 IP address (1 host up) scanned in 3.21 seconds
```

Read this in five layers:

- The header records version, URL, and start time. A report should keep all three.
- `Host is up` with latency means a discovery probe produced a reply.
- `Not shown: 17 closed tcp ports (reset)` summarises ports that were probed but not listed individually. This is the text-output equivalent of XML `extraports`.
- Each listed port has a state, service name, and optional version.
- The summary records one address scanned and one host up.

The filtered state for `8080/tcp` matches the firewall rule you added, which is why the lab is valuable: you know the cause. In a real engagement you would write "no reply received after retries; cause unverified".

## Mapping state to evidence

| State | What Nmap saw | Claim you may write | Claim to avoid |
|---|---|---|---|
| open | SYN-ACK or service data | Service accepted a connection attempt | Service is secure or patched |
| closed | RST | Host answered; no listener detected | Host is not running services at all |
| filtered | No reply after retries | A device prevented a verdict | A firewall definitely exists |
| unfiltered | RST to ACK probe | Port is reachable; state undetermined | Port is open |
| open\|filtered | No reply to certain probes | Ambiguous; follow-up needed | Service is running |
| closed\|filtered | Ambiguous ICMP error | Rare; needs follow-up | Port is closed |

The last column is the discipline of analysis. A report earns trust by refusing to state more than the evidence supports.

## Step-by-step interpretation

### 1. Read the summary before the details

The final line states how many addresses were scanned and how many hosts were up. If the count differs from your scope, stop and fix the command before analysing anything else. A scan of `192.168.56.0/24` should report 256 addresses; a single-host scan should report one.

### 2. Check host reasons

Add `--reason` or parse XML to see why a host was marked up. A lab host on a local Ethernet segment usually produces `arp-reply`. If a known host is missing, see [[Host-Discovery-Practical]] for alternate probes.

### 3. Check port reasons

`reset`, `syn-ack`, and `no-response` are not decorations; they are the packet-level justification for a state. Record them next to the state in your working notes. If a port shows `syn-ack` but `ss` shows no listener, suspect a proxy, a different host answering, or a stale ground-truth file.

### 4. Evaluate service and version evidence

Separate three questions: what port is open, what service name Nmap assigned, and how confident that assignment is. The XML `method` and `conf` attributes answer the third question. `method="table"` means the name came from the port number; `method="probed"` means a response produced it. See [[Service-Detection-Practical]].

### 5. Evaluate script output

A script line is a named observation. Keep the script `id` and `output` together in notes. Never shorten "script `http-title` returned `Lab test page`" into "web server is misconfigured"; the second sentence is not supported.

### 6. Correlate with packet evidence

Capture traffic during a repeat scan to verify decisive replies:

```bash
sudo tcpdump -ni eth0 host 192.168.56.10
```

`-n` disables name resolution, `-i eth0` selects the lab interface, and `host 192.168.56.10` filters to scanner traffic. Compare observed packets with the reason strings. A `filtered` result should correspond to outgoing probes with no matching reply from the target port.

### 7. Assign confidence

Use three simple levels in the lab:

- High: state and reason agree, ground truth agrees, and a second tool confirms.
- Medium: state and reason agree, but no independent confirmation exists.
- Low: ambiguous state, weak match, or conflicting evidence.

Write the level beside each finding. This is a working habit, not an official standard.

## Python XML parsing: a finding table with confidence

This script builds a findings table from XML and assigns a confidence level using the rules above.

```python
#!/usr/bin/env python3
import xml.etree.ElementTree as ET

root = ET.parse("nmap/analysis-main.xml").getroot()

for host in root.findall("host"):
    status = host.find("status")
    if status is None or status.get("state") != "up":
        continue
    address = host.find("address")
    ip = address.get("addr") if address is not None else "unknown"
    ports = host.find("ports")
    if ports is None:
        print(f"{ip}: up, no port evidence")
        continue

    for port in ports.findall("port"):
        state = port.find("state")
        if state is None:
            continue
        value = state.get("state")
        reason = state.get("reason", "none")
        service = port.find("service")
        name = service.get("name", "?") if service is not None else "?"
        method = service.get("method", "unknown") if service is not None else "unknown"

        if "|" in value:
            confidence = "low"
        elif value == "open" and method == "probed":
            confidence = "high"
        elif value in ("open", "closed"):
            confidence = "medium"
        else:
            confidence = "low"

        print(f"{ip} {port.get('portid')}/{port.get('protocol')} "
              f"state={value:14} reason={reason:12} "
              f"service={name:12} method={method:6} "
              f"confidence={confidence}")
```

`ET.parse` loads the saved XML. The host loop skips hosts not marked up. `state` and `service` attributes are read with defaults so weak matches do not break the script. The confidence rules implement the three levels: ambiguous states with a pipe are low, probed open ports are high, and other clear states are medium, `filtered` included because its cause is unverified.

Expected behaviour with the illustrative scan is two high-confidence open rows and one low-confidence filtered row. Adjust the confidence rules if your lab uses different evidence sources.

## Writing the report section

A concise report section for this exercise would contain:

- Scope and command: `sudo nmap -sS -sV --top-ports 20 --reason 192.168.56.20`, run at the recorded time from `192.168.56.10`.
- Host state: `192.168.56.20` up, reason `arp-reply`.
- Port findings: port 22 open with SSH banner; port 80 open with HTTP banner; port 8080 filtered with no reply.
- Evidence: XML file name, ground-truth `ss` output, and packet capture file.
- Limitations: no reply does not prove a firewall rule outside this controlled lab; version strings are service claims.
- Cleanup: firewall rule removed and snapshots restored.

Do not include a vulnerability conclusion. That requires a separate, verified process outside this note.

## Common analysis mistakes

- Treating `filtered` as a confirmed firewall finding.
- Reporting `open|filtered` as an open service.
- Copying a version string into a report without recording the intensity used to obtain it.
- Ignoring `extraports` and claiming that only three ports were examined.
- Forgetting that the scanner itself and the gateway appear in a range sweep.
- Running a scan without saving output, then trying to reconstruct results from memory.

## Security analysis

Analysis has defensive value. The same reason strings a student reads can be matched against IDS alerts to confirm what a sensor saw. A defender who understands that `-sS` leaves half-open connections and `-sT` completes handshakes can distinguish scan noise from genuine client traffic more reliably.

Mitigations discussed in earlier notes apply here: restrict exposed services, rate-limit ICMP errors, log unusual flags, and correlate multiple sources. The lab exercise demonstrates why one signal alone is weak.

## Troubleshooting unexpected results

| Observation | Likely cause | Verification step |
|---|---|---|
| Known port reported filtered | Firewall rule left in place | `sudo iptables -L -n` on target |
| Version missing from report | `-sV` omitted | Check `args` attribute in XML |
| Host reported down | Discovery probe blocked | Repeat with `-PS22` or `-Pn` on single host |
| Service name looks wrong | Table-based guess | Check `method` attribute; add `-sV` |
| Capture shows no packets | Wrong interface or filter | Check `ip -4 addr` and tcpdump filter |

`iptables -L -n` lists rules with numeric addresses. Quick verification beats re-running a scan with different settings and hoping for a better answer.

## Option-by-option reference

The analysis scan uses flags chosen to maximise explanation, not just discovery. Review them before reconstructing a result.

| Option | Role | Why it matters for analysis |
|---|---|---|
| `-sS` | SYN scan | Produces clear open and closed states with simple reasons |
| `-sV` | Version detection | Adds service evidence that must be assessed separately |
| `--top-ports 20` | Top ports | Defines exactly which ports were examined |
| `--reason` | Explain states | Supplies the packet-level justification for each state |
| `-oA` | All formats | Preserves text for reading and XML for parsing |
| `-v` | Verbose | Adds progress and detection notices |
| `--packet-trace` | Packet trace | Shows packets sent and received for deep debugging |
| `-d` | Debugging | Adds internal diagnostics to normal output |

`--reason` is the single most useful option for analysis because it converts a state label into an evidence statement. `--packet-trace` and `-d` are diagnostic tools rather than routine reporting inputs; use them when a result conflicts with ground truth and you need to see the packets.

Port selection also belongs in the analysis record. `--top-ports 20` examines a defined set, so a service outside that set was not tested. A report that omits this detail can be read as a claim that the host has only the listed services, which the scan does not support.

## Verification checklist

Run through these checks before finalising an analysis:

1. Confirm the scope line of the final summary matches the target you were authorised to scan.
2. Confirm the Nmap version and start time from the header.
3. Record the host state and reason.
4. Record every port state with its reason.
5. Read `extraports` or the `Not shown` line so the examined port count is accurate.
6. Compare each open port with ground truth from `sudo ss -lntp` on the target.
7. Compare ambiguous states with a packet capture.
8. Assign a confidence level to every finding.
9. Confirm the XML file parses cleanly and that its `args` attribute matches the command.
10. Remove temporary firewall rules and restore snapshots.

Steps 6 and 7 are what distinguish analysis from transcription. A result that agrees with ground truth and with captured packets can be stated confidently. A result that lacks either check must be marked as unconfirmed rather than quietly promoted.

## Advanced: export a confidence table

For a final report artefact, write the findings table to CSV so it can be reviewed in a spreadsheet.

```python
#!/usr/bin/env python3
import csv
import xml.etree.ElementTree as ET

root = ET.parse("nmap/analysis-main.xml").getroot()
rows = []
for host in root.findall("host"):
    address = host.find("address")
    ip = address.get("addr") if address is not None else "unknown"
    ports = host.find("ports")
    if ports is None:
        continue
    for port in ports.findall("port"):
        state = port.find("state")
        if state is None:
            continue
        rows.append([
            ip,
            port.get("portid"),
            port.get("protocol"),
            state.get("state"),
            state.get("reason", "none"),
            "review",
        ])

with open("nmap/analysis-findings.csv", "w", newline="", encoding="utf-8") as handle:
    writer = csv.writer(handle)
    writer.writerow(["ip", "port", "protocol", "state", "reason", "confidence"])
    writer.writerows(rows)
```

`csv.writer` writes a header and one row per port. The `confidence` column starts with the word `review` so that nobody mistakes an unreviewed export for a finished report. You then fill in high, medium, or low using the rules explained earlier, supported by ground truth and packet evidence. `newline=""` and `encoding="utf-8"` follow the documented CSV pattern for portable files.

## Cleanup

Delete the temporary firewall rule with `iptables -D`, stop temporary services, restore snapshots, and keep the XML and written report as the final artefacts of this path. Confirm the host-only network is isolated.

## Knowledge check

1. Which parts of the header belong in a report, and why?
2. What is the difference between `closed` and `filtered` evidence?
3. Why is `open|filtered` assigned low confidence?
4. How does a packet capture strengthen an analysis?
5. What does `extraports` tell you about ports not listed individually?

## References

- [Nmap Reference Guide: Output Options](https://nmap.org/book/man-output.html) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap XML Output Documentation](https://nmap.org/book/output-formats-xml-output.html) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap Port Scanning Documentation](https://nmap.org/book/scan-methods.html) — Nmap Project, current. Accessed 2026-11-25.
- [Defenses Against Nmap](https://nmap.org/book/defenses.html) — Nmap Project, current. Accessed 2026-11-25.
- [Python `xml.etree.ElementTree` Documentation](https://docs.python.org/3/library/xml.etree.elementtree.html) — Python Software Foundation, 3.11+. Accessed 2026-11-25.
- [Linux `iptables` Manual](https://man7.org/linux/man-pages/man8/iptables.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Linux `tcpdump` Manual](https://man7.org/linux/man-pages/man8/tcpdump.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [MITRE ATT&CK: Active Scanning](https://attack.mitre.org/techniques/T1595/) — MITRE, current. Accessed 2026-11-25.
