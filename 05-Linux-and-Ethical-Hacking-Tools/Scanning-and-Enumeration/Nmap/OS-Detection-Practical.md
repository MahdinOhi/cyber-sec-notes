---
title: OS Detection Practical
aliases:
  - Nmap -O Lab
  - Practical Operating System Fingerprinting
  - Nmap OS Match Lab
tags:
  - nmap
  - os-detection
  - fingerprinting
  - practical
  - lab
type: command-reference
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# OS Detection Practical

> [!info]+ Key idea
>
> Nmap operating-system detection compares subtle TCP/IP behaviour against a fingerprint database. In the lab you know the target's real operating system, so you can judge an OS match by its accuracy figure and by the open and closed ports Nmap used to produce it.

> [!warning]+ Authorized use only
>
> Run `-O` only against `192.168.56.20` on the isolated host-only network. OS detection sends unusual packets and is more visible than a port scan. Never fingerprint public or third-party systems. Snapshot both VMs before the exercises.

## Relationship to the theory path

The fingerprinting tests, probe packets, and database structure are explained in `Reconnaissance-Tools/Nmap/OS-Detection.md`. Differences in proxy and firewall behaviour are covered in `Reconnaissance-Tools/Nmap/Firewall-Detection.md`. This note is the practical companion: preparing the required port conditions, running `-O`, reading match accuracy, and reporting a conclusion with the correct confidence. The lab baseline is in [[Nmap-Practical-Overview]].

> [!note]+ Version basis and verification
>
> Commands are written for Nmap 7.9x syntax from the official Reference Guide and were not executed while this note was written. Verify with `nmap -V`. Illustrative output blocks are interpretation examples, not captured results.

## What OS detection needs

OS detection is not performed in isolation. It uses responses to packets sent to an open port and a closed port. Before running `-O`, confirm both exist:

```bash
sudo ss -lntp
nmap -sS -p 22,9999 192.168.56.20
```

The first command lists listening TCP sockets on the target and should show SSH on port 22. The second scans port 22 and a high unused port; port 22 should be open and port 9999 should be closed. That combination gives the fingerprinting engine the contrast it needs.

```mermaid
flowchart TD
    A["Confirm one open TCP port"] --> B["Confirm one closed TCP port"]
    B --> C["Run nmap -O"]
    C --> D["Fingerprint tests run"]
    D --> E{"Exact match?"}
    E -->|"yes"| F["OS details and accuracy"]
    E -->|"no"| G["Aggressive guesses or no match"]
    F --> H["Parse XML osmatch"]
    G --> H
    H --> I["Report accuracy and limits"]
```

The decision node matters: a guess is not a match. The report must preserve which one Nmap produced.

## Exercise 1: basic OS detection

```bash
sudo nmap -O -p 22,9999 192.168.56.20 -oA nmap/os-basic
```

`sudo` supplies raw-socket privilege, which OS detection needs. `-O` enables operating-system detection. `-p 22,9999` specifies one likely open port and one likely closed port. `-oA nmap/os-basic` saves all output formats.

Illustrative output (lab demonstration, not captured from a live scan):

```text
PORT     STATE  SERVICE
22/tcp   open   ssh
9999/tcp closed unknown

OS details: Linux 5.4 - 5.15
Aggressive OS guesses: Linux 5.4 - 5.15 (95%), Linux 5.10 (94%)
OS detection performed. Please report any incorrect results at https://nmap.org/submit/ .
```

Read the result in three parts. The port table confirms the prerequisite conditions were met. `OS details` is the closest fingerprint match with its own version range. `Aggressive OS guesses` lists alternatives with percentages; these are possibilities, not confirmed identities. The submission line is Nmap's standard request for fingerprint corrections and belongs in the saved evidence.

Ask the target what it really runs:

```bash
uname -srmo
cat /etc/os-release | head -n 6
```

`uname -srmo` prints kernel name, release, machine architecture, and operating system. `cat /etc/os-release` prints distribution identity fields; `head -n 6` limits the display. Compare with the Nmap result. If Nmap says "Linux 5.4 - 5.15" and the host reports a newer kernel, the fingerprint database may lag behind the installed kernel. That is a normal limitation, not a scanning error.

## Exercise 2: increase output detail

```bash
sudo nmap -O -v -p 22,9999 192.168.56.20
```

`-v` increases verbosity. OS-related verbose output includes lines such as "OS detection performed" and "No exact OS matches for host" when a fingerprint cannot be matched. Record these lines exactly; they explain why an accuracy figure is low.

For a stricter experiment, limit detection to hosts that meet the port prerequisites:

```bash
sudo nmap -O --osscan-limit -F 192.168.56.0/24
```

`--osscan-limit` tells Nmap to attempt OS detection only on hosts with at least one open and one closed TCP port. `-F` scans the fast port set of 100 common ports. `192.168.56.0/24` is the authorized lab range. This command is useful when comparing several lab hosts, but it is slower than a single-host scan and should remain inside the lab.

Two flags change how hard Nmap tries when no exact match exists:

```bash
sudo nmap -O --osscan-guess -p 22,9999 192.168.56.20
sudo nmap -O --fuzzy -p 22,9999 192.168.56.20
```

`--osscan-guess` asks Nmap to present aggressive guesses even without an exact match. `--fuzzy` relaxes matching so that near matches are considered. Both increase the chance of a plausible name and the chance of a wrong one. Use them only when you will report the result as a guess with its accuracy figure.

`--max-os-tries` limits repeated fingerprint attempts:

```bash
sudo nmap -O --max-os-tries 2 -p 22,9999 192.168.56.20
```

`--max-os-tries 2` caps the number of OS detection attempts at two. It reduces traffic on a noisy link but can lower accuracy. Keep the default unless you have a reason to change it.

## Exercise 3: combine with service detection

```bash
sudo nmap -sS -sV -O -p 22,80,8080,9999 192.168.56.20 -oA nmap/os-and-services
```

`-sS` establishes port states, `-sV` identifies services, and `-O` fingerprints the stack. The port list contains two expected open services and one expected closed port. Combining these in one command saves time, but interpret each section separately: a service banner can suggest an operating system, while `-O` derives one from TCP/IP behaviour. Agreement between them is stronger evidence than either alone.

> [!important]+ Service Info is not OS detection
>
> `-sV` may print a `Service Info: OS: Linux` line based on banners. That line is a hint from services, not a fingerprint result. Report it as a hint unless `-O` also produced a match.

## Reading OS data in XML

Illustrative XML fragment (lab demonstration, not captured from a live scan):

```xml
<os>
  <portused state="open" proto="tcp" portid="22"/>
  <portused state="closed" proto="tcp" portid="9999"/>
  <osmatch name="Linux 5.4 - 5.15" accuracy="96" line="34567">
    <osclass type="general purpose" vendor="Linux" osfamily="Linux"
             osgen="5.X" accuracy="96">
      <cpe>cpe:/o:linux:linux_kernel:5</cpe>
    </osclass>
  </osmatch>
</os>
```

`portused` records the ports that made fingerprinting possible. `osmatch` gives a name and an accuracy percentage. `osclass` breaks the match into type, vendor, family, and generation, each with its own accuracy. The `cpe` child is a standardised identifier for the operating system family. A report can quote the `osmatch` name, the accuracy, and the `cpe` together.

## Python XML parsing: OS matches and accuracy

This script reads OS matches from the scan XML and prints the best match with its supporting ports.

```python
#!/usr/bin/env python3
import xml.etree.ElementTree as ET

tree = ET.parse("nmap/os-basic.xml")
root = tree.getroot()

for host in root.findall("host"):
    address = host.find("address")
    ip = address.get("addr") if address is not None else "unknown"
    operating_system = host.find("os")
    if operating_system is None:
        print(f"{ip}: no OS data")
        continue

    used = []
    for port in operating_system.findall("portused"):
        used.append(f"{port.get('proto')}/{port.get('portid')} "
                    f"({port.get('state')})")
    matches = operating_system.findall("osmatch")
    if not matches:
        print(f"{ip}: no match, ports used: {', '.join(used)}")
        continue

    best = max(matches, key=lambda item: int(item.get("accuracy", "0")))
    name = best.get("name", "unknown")
    accuracy = best.get("accuracy", "?")
    classes = []
    for osclass in best.findall("osclass"):
        cpe = osclass.findtext("cpe", "")
        classes.append(f"{osclass.get('osfamily', '?')} "
                       f"{osclass.get('osgen', '?')} {cpe}".strip())
    print(f"{ip}: {name} accuracy={accuracy}%")
    print(f"  ports used: {', '.join(used)}")
    for item in classes:
        print(f"  class: {item}")
```

`host.find("os")` may be missing when OS detection was not enabled, so the script handles that case. `portused` elements show which ports supported the fingerprint. `max` with `int(item.get("accuracy"))` selects the highest accuracy match. `osclass` children provide family, generation, and CPE values; `findtext` safely returns an empty string when CPE is absent.

Expected behaviour with the illustrative XML is one `osmatch` line with accuracy near 96 and two ports used. If you see "no OS data", confirm that the XML file came from a scan with `-O`.

## Reporting an OS result

A careful OS finding states:

- The exact command and the ports used for fingerprinting.
- The match name and accuracy percentage.
- Whether it was an exact match or an aggressive guess.
- The independently verified local kernel or distribution version.
- A limitation statement when the database range does not match the observed kernel.

Example wording: "TCP/IP fingerprint returned `Linux 5.4 - 5.15` with 96 percent accuracy using ports 22 (open) and 9999 (closed). Local check reported kernel 6.x, so the fingerprint identifies the family but not the exact kernel." That is honest and useful.

## Security analysis

OS fingerprinting is active reconnaissance. Its packets are unusual enough that an intrusion detection system can flag them, and it requires raw sockets so it may fail in restricted environments.

Defensive measures include normalising TCP/IP stack behaviour where possible, filtering unusual packet combinations at the perimeter, and alerting on repeated fingerprint-like probes from a single source. In the lab, observe the effect from the target:

```bash
sudo tcpdump -ni eth0 host 192.168.56.10
```

`-n` disables name resolution, `-i eth0` selects the lab interface, and `host 192.168.56.10` filters traffic to and from the scanner. The capture shows many packets with unusual flag and option combinations during `-O`, which explains why the technique is visible.

Limitations to record: NAT devices can answer instead of the real host, firewalls can alter TCP options and distort fingerprints, and a virtual machine may present a kernel different from the guest you expect. Never present an OS match as a vulnerability or as proof of patch state.

## Common errors

| Symptom | Cause | Fix |
|---|---|---|
| "No open ports" message | No open TCP port on target | Start SSH and re-run |
| "Not enough open ports" or weak result | Missing closed port for contrast | Add an unused port like 9999 to `-p` |
| All hosts skipped with `--osscan-limit` | Hosts lack the required port mix | Scan one host without the limit first |
| Low accuracy guesses only | Database does not know the kernel | Report as guess; check `uname` locally |
| Python prints "no OS data" | Parsed a scan without `-O` | Point script at `os-basic.xml` |

## Option-by-option reference

OS detection has several flags that change how hard Nmap tries and which hosts qualify. Use this table when choosing a command.

| Option | Role | Practical consequence |
|---|---|---|
| `-O` | Enable OS detection | Runs TCP/IP fingerprint tests against the target |
| `-sS` | SYN scan | Supplies port states that fingerprinting depends on |
| `-p` | Port specification | Should include at least one open and one closed TCP port |
| `--osscan-limit` | Limit candidates | Skips hosts without a suitable open and closed port pair |
| `--osscan-guess` | Aggressive guesses | Prints likely matches even without an exact fingerprint |
| `--fuzzy` | Relaxed matching | Considers near matches; increases false-positive risk |
| `--max-os-tries N` | Attempt cap | Limits repeated fingerprint attempts; may reduce accuracy |
| `-v` | Verbose | Shows messages such as no exact match or missing prerequisites |
| `-oA` | All formats | Saves text, XML, and grepable output |

The prerequisite pair of ports is the most common practical obstacle. If every scanned port is open, Nmap lacks the closed-port response that many fingerprint tests compare against. If every port is closed or filtered, it lacks the open-port response. Adding a deliberately unused high port such as 9999 to `-p` is the simplest fix in the lab.

The guess-related flags change the meaning of the output. An exact match with high accuracy is a different claim from an aggressive guess at 90 percent. Record which mode produced a result, because a report that drops that detail overstates certainty. `--max-os-tries 2` is useful on a slow link but should not be used when you need the strongest match.

## Verification checklist

Validate an OS result with these steps:

1. Confirm the target address with `ip -4 addr show` on the target.
2. Confirm one open and one closed TCP port with `nmap -sS -p 22,9999`.
3. Run `sudo nmap -O -p 22,9999` and save with `-oA`.
4. Record the `OS details` line and the accuracy percentage.
5. Check locally with `uname -srmo` and `/etc/os-release`.
6. Determine whether the result was an exact match or an aggressive guess.
7. Parse the XML and confirm the `portused` elements match the ports you selected.
8. Report the family match separately from any claim about the exact kernel version.

A mismatch between Nmap's version range and `uname` is common and does not invalidate the family identification. Fingerprint databases are updated in releases, so a newer kernel may fall outside a recorded range while still being clearly Linux. State that limitation rather than discarding the match.

## Advanced: track accuracy across repeated runs

Fingerprint results can vary when you change flags. This small script prints the best match from each saved XML file so you can compare modes.

```python
#!/usr/bin/env python3
import sys
import xml.etree.ElementTree as ET

for path in sys.argv[1:]:
    root = ET.parse(path).getroot()
    best = None
    for host in root.findall("host"):
        operating_system = host.find("os")
        if operating_system is None:
            continue
        for match in operating_system.findall("osmatch"):
            accuracy = int(match.get("accuracy", "0"))
            if best is None or accuracy > best[0]:
                best = (accuracy, match.get("name", "unknown"))
    if best is None:
        print(f"{path}: no OS match")
    else:
        print(f"{path}: {best[1]} accuracy={best[0]}%")
```

`sys.argv[1:]` takes file names from the command line, so the script can compare any number of runs. `ET.parse` loads each file. The nested loops look for `osmatch` elements and keep the one with the highest integer accuracy. When no match exists, the script says so instead of failing.

Run it as `python3 compare-os.py nmap/os-basic.xml nmap/os-guess.xml`. The output is a compact record of how `--osscan-guess` or `--fuzzy` changed the result, which belongs in the limitations section of a report.

## Working with virtual machines

The lab runs inside virtual machines, and that changes what a fingerprint can legitimately claim. A guest operating system runs on a virtual network adapter whose behaviour may be modified by the hypervisor. Nmap fingerprints the TCP/IP stack it can see on the wire, which in this case is partly the virtualised network path. That is why an OS match can name a kernel family correctly while missing the exact release reported by `uname` inside the guest.

When a result looks surprising, check the adapter type on the target with `ip -4 addr show` and compare the MAC vendor field in Nmap's output. A virtual adapter vendor is normal in this topology and should be recorded as part of the environment, not treated as an anomaly. Avoid changing virtual hardware in the middle of a comparison, because the fingerprint tests depend on consistent packet behaviour.

For reporting, phrase the result at the level the evidence supports. "Fingerprint matched the Linux family with 96 percent accuracy" is accurate. "The host runs exactly Linux 5.10" is stronger than the data warrants when the local kernel differs. This habit carries over to real assessments, where proxy devices and load balancers can answer on behalf of many systems.

## Cleanup

Stop temporary services, restore both VM snapshots, and keep only the OS XML needed for analysis. Confirm the host-only adapter remains isolated.

## Knowledge check

1. Which port conditions does OS detection need?
2. What does an accuracy percentage tell you about an OS match?
3. Why is `Service Info: OS: Linux` not a fingerprint result?
4. What changes when `--osscan-guess` is used?
5. Which XML element records the ports that supported fingerprinting?

## References

- [Nmap Reference Guide: OS Detection](https://nmap.org/book/man-os-detection.html) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap OS Detection Documentation](https://nmap.org/book/osdetect.html) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap Reference Guide: Timing and Performance](https://nmap.org/book/man-performance.html) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap XML Output Documentation](https://nmap.org/book/output-formats-xml-output.html) — Nmap Project, current. Accessed 2026-11-25.
- [Python `xml.etree.ElementTree` Documentation](https://docs.python.org/3/library/xml.etree.elementtree.html) — Python Software Foundation, 3.11+. Accessed 2026-11-25.
- [Linux `uname` Manual](https://man7.org/linux/man-pages/man1/uname.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Linux `tcpdump` Manual](https://man7.org/linux/man-pages/man8/tcpdump.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
