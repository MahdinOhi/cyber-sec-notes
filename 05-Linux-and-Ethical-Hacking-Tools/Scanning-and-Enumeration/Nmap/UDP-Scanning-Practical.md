---
title: UDP Scanning Practical
aliases:
  - Nmap UDP Scan Lab
  - Practical UDP Port Scanning
  - UDP Port State Lab
tags:
  - nmap
  - udp
  - port-scanning
  - practical
  - lab
type: command-reference
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# UDP Scanning Practical

> [!info]+ Key idea
>
> UDP scanning is a study in silence. An open UDP port may answer nothing, a closed port may answer with an ICMP error, and a filtered port may also answer nothing. In the lab you control the services and can see which probe produced which reply, so the ambiguous `open|filtered` state becomes understandable instead of mysterious.

> [!warning]+ Authorized use only
>
> Scan only `192.168.56.20` and the private range `192.168.56.0/24` on an isolated host-only network. UDP scans generate ICMP errors and take longer than TCP scans, so keep port lists small and use `-T3` or slower. Never scan public addresses. Restore snapshots after the exercises.

## Relationship to the theory path

UDP datagram structure, the meaning of ICMP port unreachable messages, and the reason Nmap marks UDP ports `open|filtered` are explained in `Reconnaissance-Tools/Nmap/UDP-Scan.md`. Timing behaviour is in `Reconnaissance-Tools/Nmap/Timing-Templates.md`, and firewall-related ambiguity is in `Reconnaissance-Tools/Nmap/Firewall-Detection.md`. This note covers only the hands-on workflow: building UDP commands, choosing ports, reading states, resolving ambiguity, and reporting. Setup is in [[Nmap-Practical-Overview]]; compare with [[TCP-Scanning-Practical]].

> [!note]+ Version basis and verification
>
> Commands are written for Nmap 7.9x syntax from the official Reference Guide and were not executed while this note was written. Verify with `nmap -V`. Illustrative output blocks are for interpretation practice, not captured results.

## Build a predictable UDP target

A UDP scan is only meaningful if you know what should answer. On the target `192.168.56.20`, start one or two simple UDP services in the lab. A loopback-only echo service or a local DNS resolver works; do not expose anything outside the host-only network.

Record ground truth with:

```bash
sudo ss -lnup
```

`sudo ss -lnup` lists listening (`-l`) UDP (`-u`) sockets with numeric addresses (`-n`) and owning processes (`-p`). Save the output. If port 53 is listening, Nmap should eventually report it open. If no service listens on port 123, the target may return an ICMP port unreachable, which Nmap interprets as closed.

Use a small port set for learning:

```bash
nmap -sU -p 53,67,68,69,111,123,161,162 192.168.56.20
```

`-sU` selects a UDP scan. `-p 53,67,68,69,111,123,161,162` names eight well-known UDP ports: DNS, DHCP server and client, TFTP, rpcbind, NTP, and SNMP trap and agent ports. Keeping the list short makes each state visible and the exercise fast.

## How Nmap classifies UDP replies

| Reply received | State assigned | Meaning in the lab |
|---|---|---|
| Any UDP payload from the port | `open` | A service answered a probe |
| ICMP port unreachable | `closed` | Host answered, no listener there |
| No reply after retries | `open|filtered` | Listener or filter; cannot tell yet |
| Other ICMP unreachable codes | `filtered` | A device blocked delivery |

The key practical difference from TCP is that absence of a reply is normal for UDP. Nmap therefore cannot call a silent port closed. This is why `-sU` results need a follow-up probe before a report claims anything about a specific service.

```mermaid
flowchart TD
    A["Send UDP probe"] --> B{"Reply type?"}
    B -->|"UDP data"| C["State open"]
    B -->|"ICMP port unreachable"| D["State closed"]
    B -->|"other ICMP error"| E["State filtered"]
    B -->|"no reply"| F["State open or filtered"]
    F --> G["Run -sV follow-up"]
    G --> H{"Service answered?"}
    H -->|"yes"| C
    H -->|"no"| I["Report as ambiguous"]
```

The diagram shows why a UDP scan often has two phases. The follow-up in `-sV` sends application probes that may provoke a reply from a real service.

## Exercise 1: a small UDP scan with reasons

```bash
sudo nmap -sU -p 53,67,68,69,111,123,161,162 --reason 192.168.56.20 -oA nmap/udp-basic
```

`sudo` is needed for raw socket access, as with other scan types. `-sU` selects UDP scanning. The `-p` list limits the experiment. `--reason` prints the packet evidence behind each state. `-oA nmap/udp-basic` saves text, XML, and grepable output.

Illustrative output (lab demonstration, not captured from a live scan):

```text
PORT    STATE         SERVICE  REASON
53/udp  open|filtered domain   no-response
67/udp  open|filtered dhcps    no-response
68/udp  open|filtered dhcpc    no-response
69/udp  closed        tftp     port-unreach
111/udp closed        rpcbind  port-unreach
123/udp open          ntp      udp-response
161/udp open|filtered snmp     no-response
162/udp closed        snmptrap port-unreach
```

Read each row against ground truth. `123/udp open` with `udp-response` means an NTP-like service answered a probe. Ports 69, 111, and 162 returned `port-unreach`, proving the host is alive but no listener was found. Ports 53, 67, 68, and 161 produced no reply; they remain `open|filtered` and must not be reported as open.

> [!important]+ Silence is not openness
>
> `open|filtered` means the scan could not decide. A report should say "port 53/udp did not respond to the probes used; state unresolved". It should not say "DNS is running".

## Exercise 2: resolve ambiguity with version probes

```bash
sudo nmap -sU -sV -p 53,161 --version-intensity 5 192.168.56.20 -oA nmap/udp-version
```

`-sV` enables version detection, which sends protocol-specific probes after a port is discovered. `-p 53,161` restricts the work to two ambiguous ports. `--version-intensity 5` sets probe intensity to the middle of the 0 to 9 range; higher values send more probes and are slower. `-oA nmap/udp-version` saves the result.

Illustrative output (lab demonstration, not captured from a live scan):

```text
PORT   STATE SERVICE VERSION
53/udp open  domain  dnsmasq 2.90
161/udp open|filtered snmp
```

The DNS port changed from `open|filtered` to `open` because a version probe produced an answer. Port 161 stayed ambiguous because no SNMP agent answered the probes. This is the expected outcome when you deliberately started DNS but not SNMP.

If a service still refuses to answer, verify with a protocol-specific client from the scanner:

```bash
dig @192.168.56.20 example.test A +short
```

`dig @192.168.56.20` queries the lab DNS server directly. `example.test` is a reserved test name, so no external query is needed. `+short` prints only the answer. A reply confirms the listening service independently of Nmap.

## Exercise 3: controlling UDP scan time

UDP scans are slower because Nmap waits for replies and retransmits silently. Three controls help without sacrificing correctness:

```bash
sudo nmap -sU --top-ports 20 --max-retries 1 192.168.56.20
sudo nmap -sU -p 53,111,161 --min-rate 5 --host-timeout 60s 192.168.56.20
```

`--top-ports 20` scans the 20 most common UDP ports from Nmap's data files. `--max-retries 1` limits retransmissions, which reduces wait time but can increase ambiguity for lossy paths. `--min-rate 5` asks for at least roughly five packets per second, smoothing slow scans. `--host-timeout 60s` caps the total time spent on one host.

> [!tip]+ Prefer a short port list over aggressive timing
>
> In a lab the goal is to understand states. Scanning 20 ports slowly with clear reasoning teaches more than scanning 1,000 ports with hidden trade-offs. Use `-F` and `--top-ports` deliberately, then confirm with an explicit `-p` list.

## Exercise 4: observing ICMP from the target

To verify the evidence behind `closed`, capture traffic while a scan runs. On the target:

```bash
sudo tcpdump -ni eth0 'icmp or udp' and host 192.168.56.10
```

`-n` disables name resolution, `-i eth0` selects the lab interface, and the quoted filter limits output to ICMP or UDP packets involving the scanner. Run a one-port scan from the scanner at the same time:

```bash
sudo nmap -sU -p 69 --reason 192.168.56.20
```

Illustrative output (lab demonstration, not captured from a live scan):

```text
IP 192.168.56.10.45678 > 192.168.56.20.69: UDP, length 4
IP 192.168.56.20 > 192.168.56.10: ICMP udp port unreachable
```

The capture confirms that the `closed` verdict came from an ICMP error generated by the target. This is stronger evidence than the reason string alone because it comes from an independent tool.

## Reporting UDP results

A defensible UDP report contains four elements for every port:

- The exact command, including the port list and timing flags.
- The state and reason string from Nmap.
- Whether a follow-up probe changed the state.
- An explicit statement when a state remains ambiguous.

Example wording for an unresolved port: "UDP port 161 on 192.168.56.20 returned no response to `-sU` or `-sV` probes at intensity 5; state `open|filtered`. SNMP agent status unverified." This is accurate and reproducible.

## Python XML parsing: UDP ports and ambiguity

This script reads the saved UDP XML and separates resolved from unresolved ports. It is intentionally small so it can be reused in later notes.

```python
#!/usr/bin/env python3
import xml.etree.ElementTree as ET

tree = ET.parse("nmap/udp-basic.xml")
root = tree.getroot()

resolved = []
ambiguous = []
for host in root.findall("host"):
    ports = host.find("ports")
    if ports is None:
        continue
    for port in ports.findall("port"):
        if port.get("protocol") != "udp":
            continue
        state = port.find("state")
        if state is None:
            continue
        value = state.get("state")
        reason = state.get("reason", "none")
        entry = (port.get("portid"), value, reason)
        if value == "open|filtered":
            ambiguous.append(entry)
        else:
            resolved.append(entry)

for portid, value, reason in resolved:
    print(f"{portid}/udp  {value:8} {reason}")
print(f"Ambiguous ports: {len(ambiguous)}")
for portid, value, reason in ambiguous:
    print(f"{portid}/udp  {value:14} {reason}")
```

`ET.parse` loads the file created by `-oA`. `ports.findall("port")` returns all ports in a host element. The filter `port.get("protocol") != "udp"` prevents TCP results from leaking in if you parsed the wrong file. The `state` child supplies both `state` and `reason`. Lists `resolved` and `ambiguous` separate clean verdicts from those needing follow-up.

Expected behaviour with the illustrative scan is three resolved ports and four ambiguous ones. Adjust the file name if you saved under a different base name.

## Security analysis and limitations

UDP scanning is both invasive and unreliable in ways a report must acknowledge:

- ICMP port unreachable messages can be rate-limited by the kernel, which changes `closed` into `open|filtered`.
- Firewalls may drop UDP probes without generating any error, making a filtered port indistinguishable from an open silent one.
- Some services respond only to a correctly formatted application probe, so `-sV` is often required for a definitive answer.
- A broadcast or multicast target can multiply traffic; stay with a unicast lab address.

Defensive measures on a real host include rate-limiting ICMP errors, restricting UDP services to required networks, and monitoring for repeated probes to common UDP ports. In the lab, the `tcpdump` check above is the detection exercise: it shows what a defender would see.

## Common errors

| Symptom | Cause | Fix |
|---|---|---|
| Scan appears to hang | Large port list with many silent ports | Use `--top-ports 20` or an explicit short `-p` |
| Every port is `open|filtered` | ICMP errors blocked on target | Check with `tcpdump`; add `-sV` where appropriate |
| No ICMP error for a closed port | Kernel ICMP rate limit reached | Slow down with `-T2` and retry |
| Python script shows TCP rows | Wrong XML file parsed | Use the UDP output base name |
| `dig` returns SERVFAIL | DNS service not started on target | Start the lab resolver and repeat |

## Option-by-option reference

The UDP workflow uses fewer flags than TCP, but each one changes timing or interpretation. Review this table before building a command.

| Option | Role | Practical consequence |
|---|---|---|
| `-sU` | UDP scan | Sends UDP datagrams; relies heavily on ICMP replies for closed states |
| `-sV` | Version detection | Sends application probes; can change `open\|filtered` into `open` |
| `-p` | Port specification | A short explicit list keeps a slow UDP scan manageable |
| `--top-ports N` | Top ports | Selects the N most common UDP ports from Nmap's data files |
| `--reason` | Explain states | Shows `udp-response`, `port-unreach`, or `no-response` |
| `--version-intensity 5` | Probe intensity | Middle setting; higher values send more probes |
| `--max-retries 1` | Retry cap | Speeds up silent ports but can hide real responses |
| `--min-rate 5` | Minimum rate | Keeps a small scan from stalling |
| `--host-timeout 60s` | Host time limit | Caps total time on one host |
| `-oA` | All formats | Saves text, XML, and grepable output |
| `-v` | Verbose | Shows progress during long silent scans |

The most important practical rule is that `-sU` alone cannot resolve silence. When a port returns no reply, the only way to ask a more specific question is `-sV` or a protocol-specific client such as `dig`. A report should name which of those was used.

Timing controls need care on UDP. `--max-retries 1` reduces the wait for silent ports, but if a reply arrives on the second attempt you will miss it and record `open|filtered` instead of `open`. Keep the default retry count when accuracy matters more than speed, and record any change in the report.

## Verification checklist

Work through these checks before recording UDP states:

1. Confirm the target address with `ip -4 addr show` on the target.
2. Record listening UDP sockets with `sudo ss -lnup` and save the output.
3. Start any service you intend to identify, then confirm it appears in `ss`.
4. Run the `-sU` scan with `--reason` and record each state and reason.
5. For every `open|filtered` port, either run `-sV` or mark the state unresolved in the report.
6. For every `closed` port, verify with `tcpdump` that an ICMP port unreachable arrived.
7. Parse the XML and confirm the counts of resolved and ambiguous ports match the text output.
8. Stop temporary services and restore snapshots.

Step 5 is the discipline that separates a useful UDP report from a misleading one. Writing "DNS open" for a port that returned `no-response` is an over-claim, even when you started a DNS service yourself. The lab teaches the correct habit because you can check whether the service actually answered.

## Advanced: a repeatable UDP follow-up

When you need to check the same ambiguous ports after a configuration change, keep the commands in a short script rather than retyping them.

```bash
#!/usr/bin/env bash
set -euo pipefail
mkdir -p nmap
sudo nmap -sU -p 53,161 --reason 192.168.56.20 -oA nmap/udp-check-initial
sudo nmap -sU -sV -p 53,161 --version-intensity 5 192.168.56.20 \
  -oA nmap/udp-check-probes
diff -u nmap/udp-check-initial.nmap nmap/udp-check-probes.nmap
```

`set -euo pipefail` makes the script fail on errors and unset variables. The first scan records states without application probes. The second adds `-sV` at intensity 5 to provoke a response from any real service. The backslash continues the long command onto the next line. `diff -u` shows what changed between the two runs, which is exactly the evidence needed to say that a probe resolved an ambiguous state.

Keep the port list fixed and the target inside the lab. The script intentionally uses two output base names so that neither scan overwrites the other.

## Cleanup

Stop any temporary UDP services, remove captures you no longer need, and restore both VM snapshots. Confirm the host-only network is still isolated. Keep the UDP XML for the comparison exercise in [[Scan-Comparison]].

## Knowledge check

1. Why does no reply produce `open|filtered` instead of `closed`?
2. Which ICMP message makes Nmap call a UDP port closed?
3. How does `-sV` help resolve an ambiguous UDP port?
4. Why should `--max-retries 1` be used carefully?
5. What independent evidence can confirm an ICMP port unreachable?

## References

- [Nmap Reference Guide: Scan Techniques](https://nmap.org/book/man-port-scanning-techniques.html) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap UDP Scan Documentation](https://nmap.org/book/scan-methods-udp-scan.html) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap Reference Guide: Service and Version Detection](https://nmap.org/book/man-version-detection.html) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap Reference Guide: Timing and Performance](https://nmap.org/book/man-performance.html) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap XML Output Documentation](https://nmap.org/book/output-formats-xml-output.html) — Nmap Project, current. Accessed 2026-11-25.
- [Python `xml.etree.ElementTree` Documentation](https://docs.python.org/3/library/xml.etree.elementtree.html) — Python Software Foundation, 3.11+. Accessed 2026-11-25.
- [Linux `tcpdump` Manual](https://man7.org/linux/man-pages/man8/tcpdump.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
