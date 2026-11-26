---
title: Nmap for Enumeration
aliases:
  - Nmap Enumeration
  - Network Mapper Enumeration
tags:
  - penetration-testing
  - enumeration
  - nmap
  - scanning
type: tool
status: reviewed
category: Enumeration Tools
difficulty: intermediate
created: 2026-11-26
updated: 2026-11-26
---

# Nmap for Enumeration

> [!info]+ Key idea
>
> Nmap (Network Mapper) is a network discovery and security auditing tool that turns raw IP responses into a structured service inventory. In penetration testing it supplies the host, port, service, version, and operating-system facts that every later phase depends on.

> [!warning]+ Authorization boundary
>
> Run every command in this note only against a local virtual machine, an isolated lab network, a container, or a target with written authorization. Scanning a system you do not own or have permission to test is illegal in most jurisdictions. The example addresses below are private lab ranges, not real targets.

---

## 1. Fundamentals

Nmap is an open-source tool created by Gordon Lyon (also known as Fyodor). It was first released in 1997 and is maintained by the Nmap Project. It is a command-line program with optional graphical front ends such as Zenmap. It ships with most penetration testing distributions and is available for Linux, Windows, and macOS.

The tool has four core jobs. First, it discovers which hosts are alive on a network. Second, it finds which TCP and UDP ports on those hosts accept connections. Third, it probes each reachable port to identify the service and its version. Fourth, it applies scripts and fingerprinting to learn more about the target. The result is an inventory that a tester can verify and act on.

Nmap matters because enumeration is an evidence-gathering phase. A penetration test that jumps from a port number straight to an exploit is guessing. A disciplined tester first establishes what is actually running, then decides what to test. Nmap provides that foundation. It is also a defensive tool: network administrators use the same scan techniques to audit their own networks and find unauthorized devices or unexpected services.

The word enumeration means listing the members of a set. In [[Introduction-to-Enumeration|introduction to enumeration]] the set is the services, users, shares, and configurations of a target. Nmap contributes the network-layer part of that inventory. It does not, by itself, list domain users or file shares; other tools in this section handle those jobs.

Nmap is deliberately flexible. It can be gentle, sending one probe at a time, or aggressive, scanning thousands of hosts with parallel probes. That flexibility is why a tester must understand flags before running them. The same program that audits your own lab can also overwhelm a fragile device if used carelessly.

---

## 2. Core theory

Nmap works by crafting packets and observing replies. It does not rely on the operating system's normal connection API for every scan type. Instead, it builds raw packets when it has permission, and falls back to ordinary connect calls when it does not. This distinction produces two families of scans.

A raw-packet scan, such as the TCP SYN scan, requires elevated privileges. On Linux this means root or the `CAP_NET_RAW` capability. Nmap sends a SYN packet and waits. If the target replies with SYN-ACK, the port is open. If it replies with RST, the port is closed. If nothing comes back, the port is filtered, meaning a firewall or other device is dropping the traffic. Because the handshake is never completed, this scan is often called a half-open scan.

A connect scan uses the operating system's `connect()` system call. It completes the full three-way handshake and then closes the connection. It works without special privileges, but it is slower and noisier because the target records a completed connection. Both approaches produce a port state, but they differ in speed, stealth, and logging footprint.

Nmap also performs host discovery before port scanning. By default it sends several probes: an ICMP echo request, a TCP SYN to port 80, a TCP ACK to port 443, and an ICMP timestamp request. A host that answers any probe is considered up. Understanding this step matters because a host that blocks ICMP may be reported as down even when it is alive. The `-Pn` flag disables discovery and treats every address as up, which is useful in a lab where you already know the host exists.

Version detection works by sending protocol-specific probes and matching replies against a database of service signatures. When Nmap sees the text `SSH-2.0-OpenSSH_8.9p1 Ubuntu`, it reports the service as ssh and the version as OpenSSH 8.9p1 Ubuntu. This is a fingerprint, not proof. A service can lie in its banner, and a vendor can backport a fix without changing the version string. [[Version-Detection|Version detection]] covers the limits of this inference in more detail.

OS fingerprinting sends a sequence of carefully crafted TCP, UDP, and ICMP probes and compares the replies to a database of known operating-system behaviours. Differences in initial TTL, window size, TCP options ordering, and ICMP quoting behaviour make systems distinguishable. The result is a guess with a confidence percentage, not a certainty.

The Nmap Scripting Engine, or NSE, extends the tool with Lua scripts. Scripts are grouped into categories such as `safe`, `default`, `discovery`, `version`, `vuln`, `auth`, `intrusive`, `exploit`, and `dos`. A penetration tester selects scripts deliberately. In an authorized lab, `safe` and `default` scripts are the normal starting point. Scripts in the `dos` and `exploit` categories can disrupt services and must never be run outside a controlled, explicitly permitted test.

---

## 3. Technical internals

The Nmap output model is precise, and reading it correctly is a skill of its own. A typical line looks like `22/tcp open ssh OpenSSH 8.9p1 Ubuntu`. The first field is the port number and protocol. The second is the state. The third is the service name derived from Nmap's services file or a probe. The remaining text is the version fingerprint.

The states defined by Nmap are worth memorising:

- open: the application accepted a connection on that port.
- closed: the host replied, but no application is listening.
- filtered: a device dropped the probe, so Nmap cannot tell whether the port is open.
- unfiltered: the port is reachable, but Nmap cannot determine whether it is open or closed. This occurs mainly with ACK scans.
- open|filtered: Nmap saw no reply, which is common for UDP ports where an open port may also stay silent.
- closed|filtered: used in idle and IP ID scans when the result is ambiguous.

The reason for a state can be shown with `--reason`. That flag adds text such as `syn-ack` or `reset`, which helps you distinguish a genuine answer from an ICMP error. [[TCP-Port-States|TCP port states]] explains the packet logic behind these labels.

Nmap accepts targets as hostnames, IPv4 addresses, IPv6 addresses with `-6`, CIDR ranges, and lists from a file with `-iL`. It supports exclusion with `--exclude` and `--excludefile`, which is essential when a range contains a printer or a production system that is out of scope.

Output formats matter for reporting. `-oN` writes normal human-readable text. `-oX` writes XML, which tools can parse. `-oG` writes grepable text, a legacy format that is still widely used but no longer recommended for new automation. `-oA` writes all three at once. Save evidence for every scan; a finding without a saved scan is hard to reproduce later.

The following diagram shows how Nmap turns inputs into an inventory. Each box is a stage, and the arrows show the order in which a typical enumeration run progresses.

```mermaid
flowchart TD
  A["Authorized target list"] --> B["Host discovery"]
  B --> C["TCP port scan"]
  B --> D["UDP port scan"]
  C --> E["Service version detection"]
  D --> E
  E --> F["OS fingerprinting"]
  F --> G["NSE scripts"]
  G --> H["Saved output and inventory"]
```

The diagram is a pipeline, not a single command. You can run only the stages you need. For example, `-sn` stops after host discovery, and `-sV` without `-O` skips OS fingerprinting. Each stage adds information but also adds packets, time, and detectability.

---

## 4. Practical implementation

This section uses a fictional isolated lab host at `192.168.56.10`. Nothing here is a captured result from a real target. All output labelled illustrative is reconstructed to teach interpretation, not copied from a live scan.

### Installation and privileges

On Debian and Ubuntu, install with `sudo apt install nmap`. On RHEL-based systems use `sudo dnf install nmap`. On Windows, download the installer from the official Nmap site and optionally install WinPcap or Npcap for raw-packet support. Verify the install with `nmap --version`. Raw-packet scans on Linux need root or `CAP_NET_RAW`; connect scans work as a normal user.

### Basic host discovery

```bash
nmap -sn 192.168.56.0/24
```

Purpose: find live hosts without scanning ports. The `-sn` flag means ping scan and disables port scanning. Expected output is a list of hosts that answered, with their MAC addresses and vendors when Nmap can resolve them. If a known lab host does not appear, it may block ICMP, so repeat with `-Pn`.

### TCP SYN scan with version and OS detection

```bash
sudo nmap -sS -sV -O --open -oA lab-host 192.168.56.10
```

Purpose: enumerate open TCP ports, identify service versions, guess the operating system, and save three output files. `-sS` selects the SYN scan. `-sV` enables version detection. `-O` enables OS fingerprinting. `--open` hides closed and filtered ports from the display. `-oA lab-host` creates `lab-host.nmap`, `lab-host.xml`, and `lab-host.gnmap`.

Illustrative output looks like this:

```text
PORT     STATE SERVICE  VERSION
22/tcp   open  ssh      OpenSSH 8.9p1 Ubuntu 3ubuntu0.1
80/tcp   open  http     Apache httpd 2.4.52
445/tcp  open  microsoft-ds?
```

Interpretation: port 22 runs a specific OpenSSH build, port 80 runs Apache, and port 445 may be SMB because the question mark indicates a weak signature. A question mark is a signal to verify manually, not a confirmed finding. A tester would follow up with [[smbclient-and-enum4linux-ng|smbclient and enum4linux-ng]] for port 445.

### Full port range and top ports

```bash
sudo nmap -sS -p- --min-rate 1000 192.168.56.10
nmap -sS --top-ports 1000 192.168.56.10
```

`-p-` scans all 65535 TCP ports and is appropriate for a lab host you control. `--min-rate 1000` requests at least 1000 packets per second to speed up a local scan. `--top-ports 1000` scans the most common ports and is faster but can miss a service on a high port. Choose the full range for thorough enumeration and the top-ports option for a first pass.

### UDP enumeration

```bash
sudo nmap -sU --top-ports 100 --reason 192.168.56.10
```

UDP scanning is slow because an open UDP port often sends no reply. Nmap marks such ports `open|filtered`. `--reason` shows why a state was assigned, for example `udp-response` or `port-unreach`. Common findings include DNS on 53, SNMP on 161, and DHCP on 67. Follow up with [[LDAP-and-SNMP-Utilities|LDAP and SNMP utilities]] when SNMP appears.

### Default and selected scripts

```bash
nmap -sC -sV 192.168.56.10
nmap --script "safe and discovery" 192.168.56.10
```

`-sC` runs the default script set, which is generally safe. The second command selects scripts by category expression. In an authorized lab you may add `vuln` scripts to look for known weaknesses, but treat every result as a hint that needs manual confirmation. Never select `dos` or `exploit` scripts against a shared or production network.

### Output and reporting flags

```bash
nmap -v -oA scan-01 -iL lab-hosts.txt --exclude 192.168.56.1
```

`-v` increases verbosity so you can see what Nmap is doing. `-iL` reads targets from a file. `--exclude` removes a specific address from the range. Combine these with `-oA` so every run leaves a record.

### Common errors and fixes

- `You requested a scan type which requires root privileges`: run with `sudo` or choose `-sT`.
- `Host seems down`: the host blocks discovery probes; add `-Pn`.
- `Failed to resolve`: check the hostname or use an IP address, and add `-n` to skip DNS if resolution is slow.
- Very slow scan on a local network: reduce retries with `--max-retries 2` or raise `--min-rate` carefully.
- Unexpected `filtered` on every port: a firewall is dropping traffic; record this as a result instead of forcing a scan.

### Defensive relevance

The same packet patterns that make Nmap useful also make it detectable. A defender can look for a single source address contacting many ports in a short time, SYN packets with unusual option ordering, and Nmap's default TTL values. Firewalls and intrusion detection systems can alert on these patterns. Understanding detection helps a tester respect the test window agreed in the rules of engagement and helps a defender tune alerts. It also explains why rate limits exist in a professional test.

---

## 5. Advanced

At scale, Nmap becomes a data source rather than a one-off command. A tester can parse the XML output with Python and feed the results into a prioritization workflow. Nmap's XML contains host states, port states, service names, version fields, and OS guesses in a structured form that is easier to correlate than plain text.

```python
# Illustrative parser for Nmap XML output. Run locally on a saved scan file.
import xml.etree.ElementTree as ET

def ports_for_host(xml_path):
    root = ET.parse(xml_path).getroot()
    result = []
    for host in root.findall("host"):
        address = host.find("address")
        ip = address.get("addr") if address is not None else "unknown"
        for port in host.findall("./ports/port"):
            state = port.find("state")
            service = port.find("service")
            if state is not None and state.get("state") == "open":
                result.append({
                    "ip": ip,
                    "port": port.get("portid"),
                    "service": service.get("name") if service is not None else "unknown",
                    "version": service.get("version") if service is not None else ""
                })
    return result

for row in ports_for_host("lab-host.xml"):
    print(row)
```

This script reads a saved scan, selects only open ports, and prints structured records. Dependencies are the Python standard library only. It does not scan anything, so it is safe to run on any workstation. It helps a tester build the service inventory that [[Enumeration-Result-Analysis|enumeration result analysis]] expects.

Advanced users also combine Nmap with other sources. Correlate Nmap versions with [[Vulnerability-Databases|vulnerability databases]] to find candidate weaknesses, then verify each one manually. Use [[Enumeration-Automation|enumeration automation]] to schedule repeat scans and detect changes over time. Keep scan output in a version-controlled evidence folder so a retest can compare results.

Trade-offs matter. A full TCP port scan on a lab host is cheap; a full UDP scan on a subnet is expensive and unreliable. Aggressive timing can cause packet loss and false negatives, which is why `--reason` and repeat scans are valuable. OS fingerprinting can be wrong when a host is behind a firewall that rewrites packets. Every inference should be labelled with its confidence.

---

## 6. Common mistakes, misconceptions, and test-plan fit

Several mistakes appear repeatedly when learners first use Nmap. The first is treating a version string as a confirmed vulnerability. A banner says what a service claims to run, not what code is actually inside it. A vendor may backport a security fix without changing the version number, and an administrator may change a banner deliberately. A tester records the banner as a lead, then verifies the finding by another method. This habit is formalised in [[Manual-Vulnerability-Verification|manual vulnerability verification]].

The second mistake is assuming that "host seems down" means the host does not exist. Host discovery relies on a small set of probes. Firewalls commonly block ICMP echo and the specific TCP ports Nmap uses for discovery. In a lab where you already know the address is in use, rerun with `-Pn`. In a client test, record that discovery was blocked and ask whether the scope permits a direct port scan.

The third mistake is confusing a filtered port with a closed port. A closed port produced a reply, which proves a host is alive at that address. A filtered port produced no reply, which proves only that Nmap did not receive one. A firewall may be dropping traffic, or the host may be offline. `--reason` makes the distinction visible in the evidence.

A fourth mistake is overusing aggressive flags. `-A` enables OS detection, version detection, default scripts, and traceroute in one step. It is convenient in a lab, but it sends many probes and can upset fragile devices. In a professional test, why you ran a flag matters as much as the result. Prefer a small set of explicit flags and document each one.

A fifth mistake is ignoring the rules of engagement. A scan that is technically accurate can still be a breach of contract if it runs outside the agreed window or touches an excluded address. Use `--exclude` and `--excludefile` for any range that contains out-of-scope hosts. Confirm the timing template and packet rate against the agreed limits. If the engagement forbids intrusive scripts, do not load them.

There is also a misconception that a quiet scan is invisible. SYN scans avoid a completed handshake, but they still generate packets that a firewall, a netflow collector, or an endpoint agent can record. Decoy and spoofing options do not make an authorized test anonymous. A tester should assume all activity is logged and keep a matching activity log.

The tool fits into a broader workflow rather than standing alone. Discovery from [[Reconnaissance-vs-Scanning-vs-Enumeration|reconnaissance]] supplies the target list. Nmap produces ports, services, and versions. Protocol-specific tools in this section deepen the inventory for the services that matter. [[Enumeration-Result-Analysis|Enumeration result analysis]] interprets the combined data. [[Vulnerability-Scanning|Vulnerability scanning]] then looks for candidate weaknesses against the confirmed inventory. Each step narrows the set of things worth testing.

For a beginner, a safe practice order is: discover hosts with `-sn`, scan the top ports on one lab host, add version detection, then add OS fingerprinting, and finally try a small set of safe scripts. Save output at every step with `-oA`. Compare the files after each run so you can see exactly what each flag added. This builds intuition faster than memorising a long flag list.

Version sensitivity is worth noting. Nmap is under active development, and flags, NSE script names, and fingerprint databases change between releases. The commands in this note reflect the common syntax of the 7.x series. Check `nmap --version` and the local reference guide before using an option that looks unfamiliar. Record the tool version in your evidence so a reviewer can reproduce the scan with the same build.

Finally, keep the distinction between observation and inference clear in writing. "Nmap reported port 80 open with Apache 2.4.52" is an observation. "The server is vulnerable" is an inference that needs a vulnerability record and verification. Reports that blur the two are hard to defend and can mislead a client. Precise language is part of professional practice.

---

## References

- [Nmap Reference Guide](https://nmap.org/book/man.html) — Nmap Project. Official flag and behaviour reference. Accessed 2026-11-26.
- [Nmap Scripting Engine Documentation](https://nmap.org/book/nse.html) — Nmap Project. Official NSE categories and usage. Accessed 2026-11-26.
- [Nmap Port Scanning Techniques](https://nmap.org/book/scan-methods.html) — Nmap Project. Official explanation of SYN, connect, ACK, UDP and other scans. Accessed 2026-11-26.
- [Nmap OS Detection Details](https://nmap.org/book/osdetect.html) — Nmap Project. Official fingerprinting method and limitations. Accessed 2026-11-26.
- [NIST SP 800-115, Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. 2008. Authorized testing guidance. Accessed 2026-11-26.
- [Nmap Installation Guide](https://nmap.org/install/) — Nmap Project. Platform installation and privileges. Accessed 2026-11-26.
