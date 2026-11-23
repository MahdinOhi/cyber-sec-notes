---
title: Analyzing Nmap Output
aliases:
  - Nmap Output Analysis Lab
  - Interpreting Nmap Results
  - Port State Analysis Lab
tags:
  - network-security
  - reconnaissance
  - nmap
  - analysis
  - lab
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Analyzing Nmap Output

> [!info]+ Key idea
>
> Nmap output is a structured claim about what a host did or did not send back. Reading it correctly means understanding port states such as open, closed, filtered, and open|filtered, and the reason Nmap gives for each state.

## Title

Interpreting Nmap Text and XML Output from an Authorized Lab Scan

## Objective

You will run a small lab-only scan, read its text and XML output carefully, and map each port state to the packet evidence that produced it. You will compare ambiguous states with a prepared PCAP and explain how a defender turns scan output into a justified conclusion rather than a guess.

## Difficulty

Intermediate.

## Learning Outcomes

- [ ] Run a lab-only Nmap scan and save normal, XML, and grepable output.
- [ ] Interpret the port states open, closed, filtered, unfiltered, open|filtered, and closed|filtered.
- [ ] Read the `reason` attribute to identify the packet that determined each state.
- [ ] Explain how `-Pn`, `-sS`, `-sT`, `-sU`, `-sV`, and `-O` change the packets and therefore the output.
- [ ] Correlate Nmap output with a prepared PCAP and a known listener list.
- [ ] Complete verification and cleanup steps.

## Prerequisites

- The port scan and version detection labs in this directory.
- [[Port-Scanning]] — the theory behind port states.
- [[TCP]] and [[UDP]] — reply behaviour that determines states.
- Basic XML familiarity from the inventory lab.

## Required Tools

| Tool | Purpose | Assumption |
|---|---|---|
| Nmap 7.9x | Produce scan output | Installed on the control VM |
| Wireshark or `tshark` | Correlate with packet evidence | On the analysis VM |
| `ss` | Ground-truth listener list on the target | Linux `iproute2` |
| Python 3.11+ | Read XML attributes | Installed on the control VM |

## Lab Environment

Use a control VM, an analysis VM, and a target VM on a host-only `192.168.56.0/24` network with no bridge to production. Only the target at `192.168.56.30` is scanned, with polite timing and a small port list. Prepared files `nmap-output-sample.txt`, `nmap-output-sample.xml`, and `nmap-analysis.pcapng` are provided for offline comparison. Take snapshots and use `labuser` / `Lab-Only-Password-123`.

> [!warning]+ Authorized use only
>
> Scan only your own lab target. Never scan public IPs or unowned systems, never intercept third-party traffic, never bridge the lab to production. Use `-T2`/`-T3`, no aggressive scripts, and no `-T4`/`-T5`. Treat prepared output as sample data, not a target list.

## Network Topology

```mermaid
flowchart LR
    K["Control VM 192.168.56.10<br/>Nmap"]
    A["Analysis VM 192.168.56.11<br/>Wireshark"]
    S["Target VM 192.168.56.30<br/>listeners + firewall"]
    SW["Isolated host-only switch<br/>192.168.56.0/24"]
    P["Prepared output + PCAP<br/>nmap-output-sample.*"]
    K --- SW
    A --- SW
    S --- SW
    P -.->|"offline comparison"| K
```

The control VM produces the output, the analysis VM captures the evidence, and the prepared files allow the same analysis offline.

## IP Addressing Plan

| Device | Role | IP address | Example MAC address | Notes |
|---|---|---|---|---|
| Lab router | Gateway (lab only) | 192.168.56.1 | 02:00:00:00:00:01 | No upstream link |
| Control VM | Scanner | 192.168.56.10 | 02:00:00:00:00:0A | Runs Nmap |
| Analysis VM | Capture | 192.168.56.11 | 02:00:00:00:00:0B | Runs Wireshark |
| Target VM | Scan target | 192.168.56.30 | 02:00:00:00:00:1E | Owned lab host |
| Open port | SSH listener | 192.168.56.30:22 | — | Should report open |
| Closed port | No listener | 192.168.56.30:60000 | — | Should report closed |
| Filtered port (prepared only) | Dropped by firewall in sample data | 192.168.56.30:9999 | — | Exists only in prepared output |
| Lab network | Isolated segment | 192.168.56.0/24 | — | Host-only, never bridged |

## Safety Requirements

- Scan only `192.168.56.30`, a lab host you own.
- Snapshot all VMs before the lab; restore in cleanup.
- Use only `labuser` / `Lab-Only-Password-123`.
- Never scan public IPs or unowned systems, never intercept third-party traffic, never bridge the lab to production.
- Use `-T2`/`-T3`, no aggressive scripts, no `-T4`/`-T5`.
- Analyse prepared output offline only.

## Initial Configuration

1. Start all three VMs and verify addresses with `ip -4 addr show`.
2. On the target, record listeners with `sudo ss -ltnp` and confirm port 60000 is closed.
3. On the analysis VM, start Wireshark on the lab interface with capture filter `host 192.168.56.30`.
4. Copy the prepared files into `~/lab-reports/` and `~/lab-captures/` on the appropriate VMs.
5. Verify the sample XML parses: `python3 -c "import xml.etree.ElementTree as E; E.parse('nmap-output-sample.xml'); print('OK')"`.

## Step-by-Step Procedure

1. On the control VM, run a SYN scan with output in three formats: `sudo nmap -sS -T2 -p 22,60000 192.168.56.30 -oN out.txt -oX out.xml -oG out.gnmap`.
2. Open `out.txt` and identify the port table, the state column, the service column, and the summary line.
3. Open `out.xml` and find the `state` element with its `state` and `reason` attributes for each port.
4. In Wireshark, apply `tcp.flags.syn == 1 && tcp.flags.ack == 1` and confirm the SYN-ACK came from port 22.
5. Apply `tcp.flags.reset == 1` and confirm the RST came from port 60000.
6. Open the prepared `nmap-output-sample.txt` and find the filtered port `9999`; note that Nmap reports no reply.
7. Use `tshark -r nmap-analysis.pcapng -Y "ip.addr == 192.168.56.30 && tcp.flags.syn == 1"` to confirm that the prepared scan probed port 9999 and received nothing.
8. Compare the `reason` values in the XML with the packets you observed: `syn-ack` for open, `rst` for closed, and no reply for filtered.
9. Write a short conclusion stating which states are certain and which are ambiguous.

## Commands

```bash
# Lab-only SYN scan saving three output formats
sudo nmap -sS -T2 -p 22,60000 192.168.56.30 \
  -oN ~/lab-reports/out.txt -oX ~/lab-reports/out.xml -oG ~/lab-reports/out.gnmap

# Show the normal output
cat ~/lab-reports/out.txt

# Extract port states and reasons from XML with Python
python3 -c "
import xml.etree.ElementTree as E
for h in E.parse('$HOME/lab-reports/out.xml').findall('host'):
    for p in h.findall('./ports/port'):
        s = p.find('state')
        print(p.get('portid'), s.get('state'), s.get('reason'))
"

# Verify the prepared capture probed the filtered port
tshark -r ~/lab-captures/nmap-analysis.pcapng \
  -Y "ip.addr == 192.168.56.30 && tcp.flags.syn == 1 && tcp.dstport == 9999"
```

Purpose and syntax:

- `-oN`, `-oX`, and `-oG` write normal, XML, and grepable output respectively; they can be combined in one scan.
- `cat` displays the normal output; `-oN` is the format most similar to terminal output.
- The Python one-liner parses XML and prints, for each port, its number, state, and reason; the `reason` attribute is the packet evidence Nmap recorded.
- `tshark -Y` applies a display filter to the prepared capture; the expression looks for SYNs to the filtered port.
- Privileges: `-sS` needs root; parsing output and reading PCAPs need none.
- Expected errors: `XMLParseError` if the file is truncated; `tshark` returning no lines is expected if the prepared file did not probe that port.
- Verification: the `reason` for an open port should be `syn-ack` and for a closed port `rst`.

```text
# Illustrative Nmap normal output (lab only)
PORT      STATE  SERVICE
22/tcp    open   ssh
60000/tcp closed unknown

# Illustrative XML attributes
<state state="open" reason="syn-ack" reason_ttl="64"/>
<state state="closed" reason="rst" reason_ttl="64"/>
```

```text
# Wireshark display filters for output correlation
tcp.flags.syn == 1 && tcp.flags.ack == 0        # scan probes
tcp.flags.syn == 1 && tcp.flags.ack == 1 && tcp.srcport == 22   # open-port evidence
tcp.flags.reset == 1 && tcp.srcport == 60000     # closed-port evidence
ip.addr == 192.168.56.10 && ip.addr == 192.168.56.30            # scan conversation
```

## Scripts

This Python script prints a compact interpretation of Nmap XML, including ambiguous states, and explains the evidence in plain language.

```python
#!/usr/bin/env python3
# Read-only Nmap XML interpreter for lab output.
import xml.etree.ElementTree as ET

MEANING = {
    "open": "a reply showed the service is accepting connections",
    "closed": "the host replied with a reset; no service is listening",
    "filtered": "no reply; a firewall or drop rule may be blocking",
    "unfiltered": "the port is reachable but its state is unknown",
    "open|filtered": "no reply; the port may be open or filtered",
    "closed|filtered": "the state could not be determined",
}

tree = ET.parse("out.xml")
for host in tree.findall("host"):
    for addr in host.findall("address"):
        if addr.get("addrtype") == "ipv4":
            print(f"Host {addr.get('addr')}")
    for port in host.findall("./ports/port"):
        state = port.find("state")
        s = state.get("state", "") if state is not None else ""
        r = state.get("reason", "") if state is not None else ""
        print(f"  {port.get('portid')}/{port.get('protocol')}: {s} (reason={r})")
        print(f"     {MEANING.get(s, 'state not recognised')}")
```

Explanation: `ET.parse` reads the XML file without network access; `findall("host")` and `findall("./ports/port")` walk the structure; the `MEANING` dictionary maps each standard Nmap state to a plain-language explanation. Run with `python3 interpret_nmap.py`. If the state string is something unexpected, the script prints a neutral message rather than inventing an interpretation.

## Expected Output

Illustrative interpretation:

| Port | State | Reason | Conclusion |
|---|---|---|---|
| 22 | open | syn-ack | SSH accepting connections |
| 60000 | closed | rst | No listener |
| 9999 (prepared) | filtered | no-response | Possibly blocked by a firewall |

The filtered case is the important one: absence of a reply is ambiguous. A drop rule, a powered-off host, or a network failure all look the same at this level.

## Packet-Level Explanation

Nmap's port states are defined in terms of probe and response behaviour. The table below uses Nmap's own state names and real packet fields.

| Nmap state | Evidence from packets | Certainty |
|---|---|---|
| open | SYN-ACK to a TCP SYN probe, or any UDP application reply | High |
| closed | TCP RST to a SYN probe, or ICMP port unreachable for UDP | High |
| filtered | No reply and Nmap attributes silence to a firewall or drop | Moderate |
| unfiltered | Reply received but port state cannot be determined | Low |
| open\|filtered | No reply from a UDP or FIN/null probe | Low |
| closed\|filtered | No reply in an idle-scan or IP-ID scenario | Low |

The packet-level behaviour of the six core Nmap flags is:

| Flag | Packet-level behaviour | Typical privilege |
|---|---|---|
| `-sS` | Send SYN; SYN-ACK means open, RST means closed, silence means filtered; no full connection | root |
| `-sT` | Use `connect()` to complete the full handshake; successful connect means open | any user |
| `-sU` | Send a UDP probe; ICMP port unreachable means closed, a reply means open, silence means open\|filtered | root preferred |
| `-sV` | Send protocol-specific probes to open ports and match response signatures to versions | any user |
| `-O` | Send crafted TCP, UDP, and ICMP probes and fingerprint replies to guess the OS | root |
| `-Pn` | Skip host discovery and assume the target is up | any user |

Because `-Pn` skips discovery, a host that is actually down can still appear in output with all ports reported as filtered or open|filtered. This is why the `reason` column matters more than the STATE column alone.

```mermaid
flowchart TD
    A["Nmap probe sent"] --> B{"Reply received?"}
    B -->|SYN-ACK| C["open"]
    B -->|RST| D["closed"]
    B -->|ICMP port unreachable| D
    B -->|application data| C
    B -->|nothing| E{"probe type"}
    E -->|TCP SYN| F["filtered"]
    E -->|UDP / FIN / null| G["open|filtered"]
```

A defender expects scan output to be produced by an authorized process and to match the target's actual configuration. Unexpected scan output in an alert is a lead, not a conclusion: correlate it with firewall logs and the target's listener list, as this lab does.

## Security Analysis

Scan output is evidence, not truth. Each state is an inference from a limited set of packets, and ambiguous states are common when firewalls drop traffic. A defender who treats `filtered` as proof of a firewall, or `open|filtered` as proof of an open service, will produce false findings. The limitation is compounded by NAT, load balancers, and host-based firewalls, which can reply on behalf of other systems. Best practice is to record the probe type, the reason, the timestamp, and the tool version alongside every result, and to corroborate with independent sources.

## Verification

1. Confirm the XML `reason` for port 22 is `syn-ack` and for port 60000 is `rst`.
2. In Wireshark, confirm a SYN-ACK from port 22 and a RST from port 60000.
3. Confirm the three output files agree on the same port states.
4. Run the Python interpreter script and confirm each state has a plain-language explanation.
5. Confirm the prepared filtered port produced no reply, so `filtered` is based on silence.

## Troubleshooting

- Output shows all ports filtered: a firewall on the target or host may drop probes; check with `ss` and the lab firewall rules.
- XML has no `reason` attribute: an older Nmap version may omit it; check `nmap --version`.
- Python script prints "state not recognised": Nmap has added a state not in the dictionary; add it only after checking official documentation.
- `tshark` finds no probe to port 9999: the prepared capture may not include that scan; verify with `capinfos`.
- Normal and XML output disagree: confirm they came from the same scan invocation, not two different runs.

## Cleanup

1. Stop the Wireshark capture and any running scan.
2. Remove generated output files if no longer needed: `rm ~/lab-reports/out.txt ~/lab-reports/out.xml ~/lab-reports/out.gnmap`.
3. Restore all VMs to the pre-lab snapshot.
4. Confirm no scan or capture is running with `pgrep -a nmap` and `pgrep -a tshark`.

## Questions

1. What packet tells Nmap a TCP port is open?
2. Why is `open|filtered` considered ambiguous?
3. How does `-Pn` change the trustworthiness of a scan result?
4. What is the value of the `reason` attribute in XML output?
5. Which independent sources would you use to confirm a scan finding?

## References

- [Nmap Reference Guide: Port Scanning Techniques](https://nmap.org/book/port-scanning.html) — Gordon Lyon (Fyodor), Nmap Project, current, Accessed 2026-11-23.
- [Nmap Reference Guide: Output Formats](https://nmap.org/book/output-formats.html) — Gordon Lyon (Fyodor), Nmap Project, current, Accessed 2026-11-23.
- [Nmap man page](https://nmap.org/man/en/man/nmap.html) — Nmap Project, current 7.9x, Accessed 2026-11-23.
- [RFC 793: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793) — J. Postel, IETF, September 1981, Accessed 2026-11-23.
- [Wireshark Display Filter Reference](https://www.wireshark.org/docs/dfref/) — Wireshark Team, current, Accessed 2026-11-23.
- [NIST SP 800-115: Technical Guide to Information Security Testing and Assessment](https://doi.org/10.6028/NIST.SP.800-115) — NIST, September 2008, Accessed 2026-11-23.
