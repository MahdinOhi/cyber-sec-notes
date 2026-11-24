---
title: Scanning Fundamentals
aliases:
  - Network Scanning Fundamentals
  - Scanning Concepts
tags:
  - scanning
  - enumeration
  - methodology
  - nmap
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Scanning Fundamentals

> [!info]+ Key idea
>
> Scanning is the active phase of testing where you send packets to a target and analyse the replies to learn which hosts are alive, which ports are open, which services run on them, and which versions they use. It differs from reconnaissance because it touches the target directly and therefore produces more precise data but also creates detectable traffic.

## Introduction and purpose

Scanning and enumeration form the bridge between passive reconnaissance and active testing. During reconnaissance you collect information without sending packets to the target system itself, using search engines, public records, and DNS queries made to third-party servers. During scanning you address the target machine directly and observe how its network stack and services respond. That single change, from observing third parties to speaking to the target, defines the entire phase.

The purpose is to build an accurate map of the attack surface. An attacker or tester needs to know four things before any deeper work: which IP addresses are live, which transport ports are reachable, which application services listen on those ports, and which software versions those services run. Each answer narrows the set of possible weaknesses. A web server on port 443 running an old OpenSSL version suggests a different set of tests than a printer on port 9100.

The words are often used loosely, so define them precisely. Scanning is the systematic probing of hosts and ports to discover reachable services. Enumeration is the deeper extraction of details from those services, such as user names, share names, host names, or software banners. Scanning answers "what is there?" and enumeration answers "what is it exactly and what does it expose?" In practice the two overlap, and this domain treats them as one continuous workflow.

The importance in cybersecurity is twofold. Offensively, scanning turns a broad target into a specific list of testable services. Defensively, understanding scanning lets you detect it: the same packets an attacker sends are visible to intrusion detection systems, firewalls, and connection logs. A defender who recognises a SYN sweep or a burst of HTTP requests from one source can respond before exploitation begins.

## How scanning differs from reconnaissance

This distinction matters so much that it deserves its own treatment. Reconnaissance, also called recon or footprinting, is information gathering that does not interact with the target in a way that the target itself can attribute to you. Scanning is information gathering that does. The table below compares the two across the attributes that matter operationally.

| Attribute | Reconnaissance | Scanning |
|---|---|---|
| Contact with target | Indirect or none | Direct packets to the target address |
| Typical sources | Search engines, WHOIS/RDAP, DNS, social media, public code repositories | Nmap, Netcat, Gobuster, protocol clients |
| Noise and visibility | Low, blends with normal traffic | Higher, often logged by the target |
| Accuracy of host liveness | Inferred | Confirmed by replies |
| Legal sensitivity | Usually public data | Can be unauthorised access depending on scope and jurisdiction |
| MITRE ATT&CK mapping | T1595 Reconnaissance tactics | T1046 Network Service Discovery, T1595 Active Scanning |
| Example question answered | "What domains does the company own?" | "Is 192.168.56.10 port 22 reachable?" |

Passive reconnaissance uses tools such as Amass, theHarvester, and Whois, which are covered in `05-Linux-and-Ethical-Hacking-Tools/Reconnaissance-Tools/`. Those tools ask public databases and search engines. If you query a search engine for a company's email addresses, the company cannot see that query. If you send a TCP SYN packet to the company's web server, the server's kernel sees it, and its firewall may log it.

Active reconnaissance is a term that sits between the two. Some authors call DNS brute-forcing and subdomain enumeration "active" because you generate the queries yourself, even though the authoritative name server is a third party. In this vault, scanning means direct probing of the target host and its services. The distinction is about who receives the packet, not about how the tool is configured.

The practical consequence is scope. Reconnaissance on public data is usually safe to perform. Scanning a system you do not own or have written permission to test can be illegal and is always against this vault's rules. Every scanning exercise described here assumes a local virtual machine, a private range such as 192.168.56.0/24, 10.0.0.0/24, or 172.16.0.0/16, an intentionally vulnerable application, or a prepared packet capture.

> [!warning]+ Authorized use only
>
> All scanning in this domain must target local VMs, private lab networks, intentionally vulnerable applications such as DVWA or Juice Shop running locally, prepared PCAPs, or systems for which you hold explicit written permission. Never scan public IP addresses, third-party networks, or systems you do not own. Use dummy credentials and synthetic data only.

## Historical development

Network scanning grew from the Unix utility ecosystem of the 1990s. The original Netcat, written by *Hobbit* and released in 1995, could open TCP and UDP connections from the shell and quickly became a general-purpose network probe. It could test whether a port accepted a connection because a failed `nc host port` produced a different result from a successful one.

Nmap, released by Gordon Lyon (Fyodor) in 1997, specialised the idea. It introduced a scan engine that crafted raw packets rather than relying on the operating system's normal connect call, which allowed half-open scans, stealth scans, and operating system detection. The Nmap Scripting Library added protocol-specific probes in 2007, turning a port scanner into a service enumeration framework.

Gobuster appeared later, written in Go by Jordan Drysdale (OJ), to fill the web-content discovery niche quickly and concurrently. Its first releases focused on directory brute-forcing; later versions added DNS, virtual host, S3, GCS, TFTP, and generic fuzzing modes. The tool family in this domain therefore spans from raw packet scanning (Nmap) through HTTP content discovery (Gobuster) to manual socket work (Netcat and Ncat).

Understanding this history explains current behaviour. Nmap still uses raw sockets on Unix when it has root privileges and falls back to connect scans without them. Netcat implementations diverged into several incompatible branches, which is why flags differ between OpenBSD nc, GNU netcat, and Ncat. Gobuster's mode-based command structure replaced the older single-tool `-m` switch in version 3.0, so older tutorials use syntax that no longer works.

## Technical internals: what a scan actually does

A TCP scan relies on the three-way handshake defined in RFC 793. The scanner sends a SYN (synchronise) segment to a target port. If the port is open and a service listens, the target replies with SYN-ACK. The scanner then completes the handshake with ACK, or deliberately omits it to leave the connection half-open. If the port is closed, the target replies with RST (reset). If a firewall drops the packet, the scanner sees nothing and must rely on a timeout.

```text
scanner                     target
   |--- SYN to port 80 ------->|
   |<-- SYN-ACK ---------------|   port open
   |--- ACK ------------------>|
```

This exchange is the basis of the most common scan types. A connect scan asks the operating system to perform the full handshake through the `connect()` system call. It needs no special privileges and is reliable, but it is logged by the application because the connection is fully established. A SYN scan, also called a half-open scan, sends the SYN with a raw socket and stops after receiving SYN-ACK. The application never sees a completed connection, so many daemons do not log it. It requires root or the `CAP_NET_RAW` capability on Linux.

Other scan types exploit subtleties in RFC 793. A FIN scan sends a FIN flag to an open port; a conforming target drops it, while a closed port replies with RST. A NULL scan sends no flags, and an XMAS scan sets FIN, URG, and PUSH. These behave similarly and can pass some stateless filters, but they are unreliable against targets that do not implement the RFC strictly, which includes most Windows systems. An ACK scan maps firewall rules rather than open ports: it sends ACK packets and uses the presence of RST to infer whether a port is filtered.

UDP scanning is different because UDP is connectionless. There is no handshake. The scanner sends a UDP datagram and waits. An open port usually returns nothing, while a closed port returns an ICMP port-unreachable message from RFC 792. This makes UDP scans slow and ambiguous, because a dropped datagram and an open port look the same until an application-layer probe produces a reply. Nmap handles this by sending protocol-specific payloads for common UDP services such as DNS, SNMP, and NTP.

Every scan also needs a way to decide that a host is alive before scanning its ports. Host discovery uses a combination of an ICMP echo request, a TCP SYN to port 80, a TCP ACK to port 443, and an ICMP timestamp request. On a local network, ARP requests identify live hosts faster than any of these because ARP cannot cross a router and must be answered by the owner of the IP address.

## The scanning workflow

A disciplined scan proceeds in stages, each feeding the next. Skipping stages wastes time or produces misleading results.

1. Define scope and authorization. Record the exact IP ranges, domains, and testing window in writing.
2. Build a host list from reconnaissance and from a discovery scan of the authorized range.
3. Run a port scan over the live hosts to find reachable transport ports.
4. Detect service versions on those ports using probes and banner analysis.
5. Fingerprint the operating system when the result changes which tests are relevant.
6. Enumerate each service with protocol-appropriate queries, such as DNS zone transfer attempts, SMB share listing, or HTTP directory brute-forcing.
7. Analyse results, remove false positives, and map findings to known weaknesses.
8. Report evidence and remediation, and clean up any artefacts created in the lab.

```mermaid
flowchart TD
    A["Authorized scope"] --> B["Host discovery"]
    B --> C["Port scanning"]
    C --> D["Version detection"]
    D --> E["OS fingerprinting"]
    E --> F["Service enumeration"]
    F --> G["Result analysis"]
    G --> H["Report and cleanup"]
```

The diagram shows why scanning is called a funnel. Each stage reduces the number of targets but increases the detail collected about each one. A range of 254 addresses might produce 12 live hosts, 40 open ports, 9 distinct services, and 3 findings worth reporting. Later notes in this domain follow this funnel in order, from [[Host-Discovery-Scanning]] through [[Enumeration-Reporting]].

## Security analysis: attack surface and detection

Scanning is itself an observable action. From a defender's perspective, a scan is the early stage of an attack chain and a high-value detection opportunity. MITRE ATT&CK maps host and port discovery to T1046 Network Service Discovery and active scanning to T1595, which sits under the Reconnaissance tactic. Mapping a scan to these techniques helps a blue team select the right telemetry.

The attack surface relevant to scanning has three parts. The first is exposure: ports that listen on all interfaces rather than only on localhost. The second is information leakage: services that reveal version strings, software names, or default banners. The third is logging gaps: the absence of connection records that would let a defender reconstruct a scan after the fact.

Detection sources include firewall logs, Netfilter connection tracking, web server access logs, DNS query logs, and host intrusion detection rules. On Linux, `nft` and `iptables` can log packets that match a rule, and `auditd` can record connection-related syscalls. A simple SYN sweep from a single source to many ports in a short interval is a recognisable pattern. Web servers reveal directory brute-forcing as a burst of 404 responses for different paths from one client.

> [!tip]+ Defensive value of self-scanning
>
> The most reliable way to learn what an attacker sees is to scan your own authorized lab host from another machine on the same private network. Any port you find open is a port a defender must justify. Repeat the scan after applying a hardening change to verify that the change worked.

Mitigation reduces what a scan can learn. A default-deny firewall limits exposure to required ports. Disabling unnecessary services removes ports entirely. Replacing or suppressing version banners raises the cost of fingerprinting without providing real security by itself, because behaviour-based fingerprinting still works. Rate limiting and connection thresholds slow brute-force enumeration. Good logging makes any residual scan visible and attributable.

Limitations must be stated honestly. A scan is a snapshot, not a guarantee. Hosts may be down during the scan, firewalls may drop probes selectively, IPv6 may be enabled but unscanned, and a service may bind only after a condition is met. A clean scan result means "nothing was found with these probes at this time," not "no vulnerability exists."

## Practical: a first scan in the lab

The commands below assume an attacker VM on 192.168.56.0/24 and a target VM at 192.168.56.10. They are illustrative; do not run them against any system outside your authorized lab. Nmap 7.9x is assumed.

Check that your interface has an address on the lab range:

```bash
ip -brief address show
```

Confirm the target answers an ICMP echo request, which is a liveness check, not a port scan:

```bash
ping -c 3 192.168.56.10
```

Run a TCP connect scan of the most common 1,000 ports. The `-sT` flag selects a full connect scan, which needs no raw-socket privilege:

```bash
nmap -sT -Pn 192.168.56.10
```

`-Pn` tells Nmap to skip host discovery and treat the address as up, which is useful when a target blocks ICMP. Illustrative output has this shape:

```text
Starting Nmap 7.94 ( https://nmap.org ) at 2026-11-25 10:00 UTC
Nmap scan report for 192.168.56.10
Host is up (0.0012s latency).
Not shown: 997 closed tcp ports (conn-refused)
PORT     STATE SERVICE
22/tcp   open  ssh
80/tcp   open  http
3306/tcp open  mysql
Nmap done: 1 IP address (1 host up) scanned in 0.08 seconds
```

That output is illustrative and not a recording of a specific machine. The states to learn are open, closed, filtered, and unfiltered. Open means a service accepted the connection. Closed means the host replied but no service listens. Filtered means something dropped the probe so Nmap cannot tell.

Perform a minimal manual check with Netcat to see the same result at the socket level:

```bash
nc -nvz -w 2 192.168.56.10 22
```

Here `-n` disables DNS resolution, `-v` is verbose, `-z` uses zero-I/O mode so no data is sent, and `-w 2` sets a two-second timeout. A shell exit status of zero with a verbose "open" message indicates a reachable port. A non-zero status with "connection refused" indicates a closed port. Options differ between implementations, so verify with `nc -h` on your system; OpenBSD nc, GNU netcat, and Ncat are not identical.

## Advanced: performance, evasion, and detection engineering

Large scans raise two engineering problems: speed and visibility. Nmap controls speed with `-T` timing templates from 0 (paranoid) to 5 (insane), with `-T3` as the default. It also accepts explicit values such as `--max-retries`, `--scan-delay`, and `--min-rate`. Faster scans produce more packets per second, which is quicker but easier to detect and more likely to overwhelm a fragile service or trigger rate limiting.

Evasion techniques attempt to stay under detection thresholds or blend with normal traffic. Splitting a scan across many source addresses, adding delays, using decoys with `-D`, and spoofing source ports with `-g` all exist in Nmap. These techniques are documented here as concepts for understanding detection, not as advice for attacking systems without permission. In an authorized engagement they require explicit scope approval because decoys can make third-party addresses appear to scan the target.

Detection engineering turns observation into reliable alerts. Useful signals include a single source contacting more than a threshold number of distinct ports within a time window, a high ratio of TCP SYN packets without a completed handshake, repeated DNS names generated from a common base, and a web server log with many 404 responses for paths drawn from a wordlist. Each signal has false positives: monitoring systems, vulnerability scanners, and load balancer health checks produce similar patterns. Good detection therefore combines several signals and maintains an allowlist of known scanners.

Integration matters in enterprise environments. Scan results feed asset inventories, vulnerability management platforms, and configuration management databases. Exporting Nmap results to XML with `-oX` and parsing them with a short Python script lets a team diff scans over time and detect new services automatically. That automation must be rate-limited and scheduled so it does not itself become the anomaly an alert rule looks for.

> [!important]+ Scanning is evidence, not proof
>
> A scanning result is an observation under specific network conditions. Record the tool, version, flags, source address, target, and time with every result so another tester can reproduce it. Treat any conclusion that goes beyond the observed packets as a hypothesis to verify.

## Common mistakes and misconceptions

Believing that a closed port is safe is wrong. Services can move ports, bind to IPv6 only, or start after a scan. Believing that SYN scans are invisible is wrong. They avoid application logs but are still visible to firewalls, Netflow collectors, and kernel packet logging. Believing that a banner proves a version is risky, because administrators can change banners and vendors backport fixes without changing version strings.

Another mistake is scanning a whole public range out of curiosity. It is both unnecessary and potentially unlawful. Limit scans to the exact range in your scope statement. A final mistake is trusting a single scan. Re-running with different probe types often reveals ports that the first pass missed, especially for UDP.

## Summary

Scanning is the active, direct phase of testing that discovers live hosts, open ports, services, and versions. It differs from reconnaissance by contacting the target and therefore yields more accurate data at the cost of visibility and legal sensitivity. The workflow is a funnel from discovery to enumeration to analysis. TCP behaviour, especially the three-way handshake and the meaning of RST and ICMP replies, explains how scans work and why different scan types exist. Every scan must stay inside authorized scope, and every offensive demonstration must be paired with detection and remediation. The notes that follow implement each stage of this funnel with concrete tools.

## References

- [Nmap Reference Guide](https://nmap.org/book/man.html) — Nmap Project, current. Accessed 2026-11-25.
- [RFC 793: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793) — IETF, 1981. Accessed 2026-11-25.
- [RFC 792: Internet Control Message Protocol](https://www.rfc-editor.org/rfc/rfc792) — IETF, 1981. Accessed 2026-11-25.
- [MITRE ATT&CK T1046: Network Service Discovery](https://attack.mitre.org/techniques/T1046/) — MITRE, current. Accessed 2026-11-25.
- [MITRE ATT&CK T1595: Active Scanning](https://attack.mitre.org/techniques/T1595/) — MITRE, current. Accessed 2026-11-25.
- [Ncat Reference Guide](https://nmap.org/ncat/man.html) — Nmap Project, current. Accessed 2026-11-25.
- [OWASP Testing Guide: Testing Network Infrastructure](https://owasp.org/www-project-web-security-testing-guide/) — OWASP, current. Accessed 2026-11-25.
