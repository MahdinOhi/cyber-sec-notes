---
title: Nmap Scan Comparison
aliases:
  - Compare Nmap Scan Types
  - SYN vs Connect vs UDP Lab
  - Nmap Timing Comparison
tags:
  - nmap
  - port-scanning
  - comparison
  - practical
  - lab
type: command-reference
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Nmap Scan Comparison

> [!info]+ Key idea
>
> Scan types are not interchangeable names for the same action. In this lab you run several scans against one known target and compare port states, privileges, traffic, and timing so that choosing `-sS`, `-sT`, or `-sU` becomes a deliberate decision.

> [!warning]+ Authorized use only
>
> Compare scans only against `192.168.56.20` inside `192.168.56.0/24`. Keep timing at `-T3` or slower and use small port lists. Do not run aggressive variants or public scans. Snapshot before and after, and restore firewall rules between exercises.

## Relationship to the theory path

Packet construction for each technique lives in `Reconnaissance-Tools/Nmap/Port-Scanning-Nmap.md`, `SYN-Scan.md`, `TCP-Connect-Scan.md`, `UDP-Scan.md`, `FIN-Scan.md`, `NULL-Scan.md`, `Xmas-Scan.md`, `ACK-Scan.md`, and `Window-Scan.md`. Timing templates are in `Reconnaissance-Tools/Nmap/Timing-Templates.md`. This note is the hands-on comparison: identical lab conditions, one changed variable at a time, and a table of observable differences. Individual techniques are introduced in [[TCP-Scanning-Practical]] and [[UDP-Scanning-Practical]].

> [!note]+ Version basis and verification
>
> Commands are written for Nmap 7.9x syntax from the official Reference Guide and were not executed while this note was written. Verify with `nmap -V`. Illustrative output is labelled and is not captured from a live scan.

## Keep the experiment fair

A comparison is only valid if the target, ports, timing, and output names are controlled. Use the same port list for every TCP scan:

```bash
sudo ss -lntp
```

Record ground truth on the target first. Then run each scan with the same `-p 21,22,80,443,8080,9999` list and a separate `-oA` base name. Change only the scan type or only the timing flag between runs.

```mermaid
flowchart TD
    A["Fixed target and port list"] --> B["Run -sS"]
    A --> C["Run -sT"]
    A --> D["Run -sU"]
    A --> E["Run -sF"]
    B --> F["Collect XML for each"]
    C --> F
    D --> F
    E --> F
    F --> G["Compare states and reasons"]
    G --> H["Compare timing and visibility"]
```

Each branch produces one XML file. The comparison happens after collection, not while scans are running, so timing measurements are not distorted by interleaved commands.

## Baseline commands

```bash
sudo nmap -sS -p 21,22,80,443,8080,9999 --reason 192.168.56.20 -oA nmap/cmp-syn
nmap     -sT -p 21,22,80,443,8080,9999 --reason 192.168.56.20 -oA nmap/cmp-connect
sudo nmap -sU -p 53,69,123,161,162     --reason 192.168.56.20 -oA nmap/cmp-udp
sudo nmap -sF -p 21,22,80,443,8080,9999 --reason 192.168.56.20 -oA nmap/cmp-fin
```

`-sS` is the privileged SYN scan. `-sT` is the unprivileged full connect scan. `-sU` switches protocol, so it uses a UDP port list instead of TCP ports. `-sF` sends FIN-only probes for comparison with the TCP baseline. `--reason` records the decisive reply in each case. `-oA` gives each run its own set of output files.

Illustrative TCP output (lab demonstration, not captured from a live scan):

```text
 -sS result                          -sT result
PORT     STATE  REASON               PORT     STATE  REASON
21/tcp   closed reset                21/tcp   closed reset
22/tcp   open   syn-ack               22/tcp   open   syn-ack
80/tcp   open   syn-ack               80/tcp   open   syn-ack
443/tcp  closed reset                443/tcp  closed reset
8080/tcp open   syn-ack               8080/tcp open   syn-ack
9999/tcp closed reset                9999/tcp closed reset
```

The states agree because both scans saw the same listeners. The difference is in traffic and logs, not in the state column. The SYN scan did not complete the handshake; the connect scan did, so the HTTP server may record completed connections from the scanner.

Illustrative FIN output (lab demonstration, not captured from a live scan):

```text
PORT     STATE         REASON
22/tcp   open|filtered no-response
80/tcp   open|filtered no-response
```

FIN, NULL, and Xmas scans often produce `open|filtered` on modern stacks. They are useful for learning how classification works but are poor choices for a definitive inventory in this lab. Use `-sS` as the baseline and treat unusual flag scans as a separate experiment.

## Scan type reference table

| Scan | Privilege | Reply for open port | Main advantage | Main limitation |
|---|---|---|---|---|
| `-sS` SYN | Root or raw socket | SYN-ACK | Fast, common, less application logging | Needs privilege; half-open entries visible to IDS |
| `-sT` connect | None | Completed handshake | Works anywhere; reliable | Noisier in application logs; slower |
| `-sU` UDP | Root or raw socket | UDP data or silence | Only way to enumerate UDP ports | Slow; `open|filtered` ambiguity |
| `-sF` FIN | Raw socket | Usually no reply | Tests unusual stack behaviour | Ambiguous on many systems |
| `-sN` NULL | Raw socket | Usually no reply | Same as FIN with no flags set | Ambiguous on many systems |
| `-sX` Xmas | Raw socket | Usually no reply | Tests FIN, URG, PUSH behaviour | Ambiguous on many systems |
| `-sA` ACK | Raw socket | RST on reachable port | Maps firewall behaviour | Does not find open ports |
| `-sW` Window | Raw socket | RST with window value | Sometimes distinguishes states | Depends on stack implementation |
| `-O` OS detection | Raw socket | TCP/IP fingerprint replies | Identifies OS family | Requires open and closed ports; guess accuracy varies |

Keep this table as a decision aid, not as memorised theory. The reasons behind each row are in the theory path.

## Timing comparison

Timing templates change delays, retries, and parallelism. Compare them on the same port list:

```bash
sudo nmap -sS -T2 -p 21,22,80,443,8080,9999 192.168.56.20 -oA nmap/cmp-t2
sudo nmap -sS -T3 -p 21,22,80,443,8080,9999 192.168.56.20 -oA nmap/cmp-t3
sudo nmap -sS -T4 -p 21,22,80,443,8080,9999 192.168.56.20 -oA nmap/cmp-t4
```

`-T2` is polite with longer delays and more time between probes. `-T3` is the default balanced template. `-T4` is aggressive and reduces delays; it must stay inside the lab and be used deliberately. `-T5` is even faster and is not needed for these exercises.

The final summary line of each scan reports elapsed time and the number of ports scanned. Record those values in a table with the template name. Do not expect dramatic differences on six local ports; the lesson is which settings change, not raw speed.

Two finer controls illustrate the same trade-off:

```bash
sudo nmap -sS -p 22,80 --max-retries 1 192.168.56.20
sudo nmap -sS -p 22,80 --min-rate 5 192.168.56.20
```

`--max-retries 1` reduces retransmissions and can turn an uncertain state into `filtered` on a lossy path. `--min-rate 5` asks Nmap to keep a minimum sending rate, which can increase traffic. Both must be reported when used.

## Observing the difference from the target

Run a capture on the lab target while a scan executes:

```bash
sudo tcpdump -ni eth0 host 192.168.56.10
```

`-n` disables name resolution, `-i eth0` selects the lab interface, and `host 192.168.56.10` limits capture to scanner traffic. Compare captures for `-sS` and `-sT`: the connect scan shows a completed three-way handshake for open ports, while the SYN scan shows the handshake stopping after the target's SYN-ACK.

For application-layer evidence, inspect HTTP logs after the connect scan:

```bash
sudo journalctl -u ssh --since "10 minutes ago" | tail -n 20
```

`journalctl -u ssh` filters SSH logs, `--since "10 minutes ago"` limits the window, and `tail -n 20` shows the newest lines. Completed connect scans are more likely to appear here. This is the detection side of the comparison.

## Python XML parsing: compare two scan types

This script reads two saved XML files and prints a side-by-side state table.

```python
#!/usr/bin/env python3
import xml.etree.ElementTree as ET

def load(path):
    table = {}
    for host in ET.parse(path).getroot().findall("host"):
        address = host.find("address")
        if address is None or address.get("addr") != "192.168.56.20":
            continue
        ports = host.find("ports")
        if ports is None:
            continue
        for port in ports.findall("port"):
            state = port.find("state")
            if state is not None:
                key = (port.get("portid"), port.get("protocol"))
                table[key] = state.get("state")
    return table

syn = load("nmap/cmp-syn.xml")
connect = load("nmap/cmp-connect.xml")

for key in sorted(set(syn) | set(connect)):
    a = syn.get(key, "absent")
    b = connect.get(key, "absent")
    marker = "same" if a == b else "DIFF"
    print(f"{key[0]}/{key[1]:3} SYN={a:14} CONNECT={b:14} {marker}")
```

`load` parses a file and builds a dictionary keyed by port number and protocol. The address filter keeps only the intended lab target. `set(syn) | set(connect)` covers ports present in either scan, and `absent` handles missing entries. The `marker` makes differences visible at a glance.

Expected behaviour with the illustrative TCP output is `same` on every row. Differences usually mean one scan used a different port list, a service changed state, or a firewall rule was left in place.

## Choosing a scan: practical guidance

- Use `-sS` as the default when you have privilege and need a fast, standard TCP inventory.
- Use `-sT` when privilege is unavailable or when you want application logs to show the scan, which can be appropriate in an authorised validation exercise.
- Use `-sU` only for known UDP services and expect to follow up with `-sV`.
- Use FIN, NULL, or Xmas scans as experiments in classification, not as the primary inventory method.
- Use `-T3` unless you have measured a reason to change it, and record any change.

These are operational habits, not absolute rules. The theory notes explain the packet behaviour that produces them.

## Security analysis

Every scan type has a detection profile:

- SYN scans appear as half-open connections in firewall or IDS logs.
- Connect scans appear in application logs as normal requests.
- UDP scans generate ICMP errors that can be logged by the target kernel.
- Unusual flag scans are easy to flag with simple packet rules.
- Faster templates increase packet rates and therefore alert probability.

Defensive response includes rate limiting, logging unusual flags, and correlating multiple signals from the same source address. In the lab, capture and log review are the detection exercise; nothing here should be pointed at a system you do not own.

Limitations of any comparison: a local host-only network has almost no latency or loss, so timing results will not generalise to real networks; state agreement does not mean traffic equivalence; and a single run is not a statistical measurement.

## Common errors

| Symptom | Cause | Fix |
|---|---|---|
| SYN scan falls back to connect | Missing privilege | Use `sudo` and record the fallback |
| UDP column mostly `open|filtered` | Normal UDP silence | Follow up with `-sV` |
| FIN results all ambiguous | Expected on modern stacks | Compare with `-sS` rather than relying on it |
| Timing table shows no difference | Only six local ports | Repeat with `--top-ports 100` if needed |
| Python table shows `absent` rows | Different port lists used | Re-run with one fixed `-p` list |

## Option-by-option reference

This note varies one flag at a time. The table records what each variation changes so that a comparison remains fair.

| Option | Role | What changes between runs |
|---|---|---|
| `-sS` | SYN scan | Half-open probes; needs raw sockets; standard TCP baseline |
| `-sT` | Connect scan | Completed handshake; no privilege; more application logs |
| `-sU` | UDP scan | Different transport; requires a UDP port list |
| `-sF` | FIN scan | Unusual flag set; often ambiguous results |
| `-p` | Port specification | Must stay identical for a fair TCP comparison |
| `--reason` | Explain states | Adds the decisive reply to normal output |
| `-T2`, `-T3`, `-T4` | Timing templates | Changes delays, retries, and parallelism |
| `--max-retries 1` | Retry cap | Reduces traffic; may increase filtered verdicts |
| `--min-rate 5` | Minimum rate | Keeps a minimum sending rate; may raise packet volume |
| `-oA` | All formats | Gives each run its own saved evidence set |

Two conditions make a comparison valid. First, the target and port list must not change between runs. Second, the target state must not change: a service started or stopped between scans invalidates the comparison. Check with `sudo ss -lntp` before and after the sequence.

The reason column is worth comparing alongside the state column. Two scans can agree on `open` while showing different reasons if one used a service-data response and the other used a SYN-ACK. Recording both makes the comparison more informative than a simple state table.

## Verification checklist

Use these checks before writing conclusions from a comparison:

1. Confirm one fixed target address for all runs.
2. Use one fixed TCP port list for all TCP scans and one fixed UDP list for UDP scans.
3. Confirm privilege with `id -u` and watch for a SYN-to-connect fallback message.
4. Confirm the target listener list with `sudo ss -lntp` before and after.
5. Save each run with a distinct `-oA` base name.
6. Verify each XML file with `head -n 5` and check the `args` attribute.
7. Confirm that timing values in the summaries correspond to the templates used.
8. Restore any firewall rule removed or added during the exercise.
9. Parse both XML files before stating that states are identical.

A local host-only network has almost no delay, so timing differences will be small. Report the settings and the observed values without claiming they generalise to other networks.

## Advanced: compare reasons from XML

States alone can hide differences. This script prints both state and reason from two saved scans.

```python
#!/usr/bin/env python3
import xml.etree.ElementTree as ET

def read(path):
    result = {}
    for host in ET.parse(path).getroot().findall("host"):
        address = host.find("address")
        if address is None or address.get("addr") != "192.168.56.20":
            continue
        ports = host.find("ports")
        if ports is None:
            continue
        for port in ports.findall("port"):
            state = port.find("state")
            if state is not None:
                key = (port.get("portid"), port.get("protocol"))
                result[key] = (state.get("state"), state.get("reason", "none"))
    return result

syn = read("nmap/cmp-syn.xml")
connect = read("nmap/cmp-connect.xml")
for key in sorted(set(syn) | set(connect)):
    a = syn.get(key, ("absent", "absent"))
    b = connect.get(key, ("absent", "absent"))
    print(f"{key[0]}/{key[1]:3} SYN {a[0]:10} {a[1]:10} "
          f"CONNECT {b[0]:10} {b[1]}")
```

`read` stores a tuple of state and reason for each port. The address filter keeps only the lab target. `set(syn) | set(connect)` covers both files, and `absent` marks missing entries. The final print shows both tuples side by side, making subtle differences visible.

## Cleanup

Remove any temporary firewall rules, restore both snapshots, and keep the comparison XML files for [[Result-Analysis-Practical]]. Confirm the lab network remains isolated.

## Knowledge check

1. Which scan works without raw-socket privilege?
2. Why can `-sS` and `-sT` report the same states but differ in logs?
3. Why do FIN scans often return `open|filtered`?
4. What does `--max-retries 1` trade away?
5. Which Python expression collects ports present in either scan?

## References

- [Nmap Reference Guide: Scan Techniques](https://nmap.org/book/man-port-scanning-techniques.html) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap Port Scanning Overview](https://nmap.org/book/scan-methods.html) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap Reference Guide: Timing and Performance](https://nmap.org/book/man-performance.html) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap XML Output Documentation](https://nmap.org/book/output-formats-xml-output.html) — Nmap Project, current. Accessed 2026-11-25.
- [Determining Firewall Rules with Nmap](https://nmap.org/book/determining-firewall-rules.html) — Nmap Project, current. Accessed 2026-11-25.
- [Python `xml.etree.ElementTree` Documentation](https://docs.python.org/3/library/xml.etree.elementtree.html) — Python Software Foundation, 3.11+. Accessed 2026-11-25.
- [Linux `tcpdump` Manual](https://man7.org/linux/man-pages/man8/tcpdump.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
