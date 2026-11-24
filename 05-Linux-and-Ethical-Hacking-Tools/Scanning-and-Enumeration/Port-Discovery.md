---
title: Port Discovery
aliases:
  - Port Scanning
  - TCP Port Scanning
tags:
  - scanning
  - ports
  - nmap
  - tcp
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Port Discovery

> [!info]+ Key idea
>
> Port discovery determines which transport endpoints on a live host accept connections. It interprets TCP handshake replies and ICMP errors to classify each port as open, closed, filtered, or unfiltered, and the choice of scan type trades reliability, privilege requirements, and visibility.

## Introduction and purpose

A host can expose thousands of transport ports, numbered 0 through 65535. Each port is a separate endpoint that an application can bind to. Port discovery finds the small subset that actually has a listening service, turning a live host into a short list of reachable endpoints. That list is the input to version detection and service enumeration.

The concept of a port exists so that one IP address can host many services at once. TCP and UDP include a 16-bit port number in their headers, allowing 65,536 distinct endpoints per protocol per address. Well-known ports below 1024 are conventionally assigned to common services by the Internet Assigned Numbers Authority, for example 22 for SSH, 80 for HTTP, and 443 for HTTPS. Registered ports from 1024 to 49151 and ephemeral ports above that are used by applications and for outgoing connections. These conventions are helpful but not enforced: any service can listen on any port an administrator chooses.

Port discovery matters because it is the most direct measurement of network attack surface. Every open port is a potential entry point, and every unknown open port is a question a defender must answer. For an attacker or tester it prioritises where to spend deeper effort. For a defender, an unexpected open port is often the first sign of a misconfiguration or an unauthorised service.

## TCP states and how a scan classifies ports

The TCP three-way handshake from RFC 793 underlies most port discovery. When a scanner sends a SYN to a port, four outcomes are possible.

If a service listens, the target replies with SYN-ACK. If nothing listens, the target replies with RST. If a firewall or packet filter drops the packet, no reply arrives and the scanner waits until a timeout. If the port is protected by a stateful filter that sends an ICMP error such as "communication administratively prohibited," the scanner learns that a filter is present.

From these replies, the standard port states follow:

- open: the target replied with SYN-ACK, showing a service accepts connections.
- closed: the target replied with RST, showing the host is alive but no service listens.
- filtered: no reply arrived or an ICMP error indicated blocking, so the scanner cannot tell whether the port is open.
- unfiltered: the port is reachable but the scan could not determine open or closed; this appears with ACK scans.
- open or filtered: typically a UDP port that produced no reply, so it may be open or the datagram may have been dropped.

These states are observations about reply behaviour, not facts about the application. A service can be present but silently drop a particular probe, and a firewall can answer on behalf of a host.

```mermaid
flowchart TD
    A["Send SYN to target port"] --> B{"Reply received?"}
    B -->|"SYN-ACK"| C["Open"]
    B -->|"RST"| D["Closed"]
    B -->|"ICMP prohibited"| E["Filtered"]
    B -->|"Nothing until timeout"| F["Filtered or open and silent"]
    C --> G["Record port for version detection"]
    D --> H["Skip port"]
    E --> H
    F --> I["Retry or use application probe"]
```

Read the diagram from the first probe downward. Only SYN-ACK leads directly to a port worth deeper testing. The "nothing" branch is the most common source of uncertainty, which is why retries and timing settings matter.

## Scan types, privileges, and visibility

Different scan types generate different packets and therefore different conclusions. Nmap implements all of the common forms; understanding them is more useful than memorising flags.

A TCP connect scan, selected with `-sT`, asks the kernel to perform the full handshake through `connect()`. It needs no special privilege because it uses ordinary system calls. It is accurate and works everywhere, but because the handshake completes, the target application usually logs the connection. On Linux without raw-socket access, this is the fallback Nmap uses.

A SYN scan, selected with `-sS`, crafts a SYN with a raw socket and stops after SYN-ACK, sending RST instead of ACK. It is the default when running as root. It is fast, avoids completing the connection, and is often not logged by the application. It requires root or `CAP_NET_RAW`. The same packet is visible to firewalls and network sensors.

A TCP ACK scan, selected with `-sA`, sends ACK packets and looks for RST. It does not find open ports; it maps which ports a stateful firewall allows through. Ports that reply with RST are unfiltered, and ports that are dropped or return ICMP errors are filtered.

FIN, NULL, and XMAS scans, selected with `-sF`, `-sN`, and `-sX`, send unusual flag combinations. RFC 793 says a closed port should reply with RST and an open port should drop the packet. They can pass some simple stateless filters, but many stacks, especially Windows, do not follow the RFC strictly and reply with RST for both open and closed ports, making the results useless. They are mainly of historical and detection-engineering interest.

An idle scan, selected with `-sI`, uses a silent third-party host as a decoy by observing its IP identification numbers. It is complex, requires a suitable zombie host, and is out of scope for ordinary lab work. It is mentioned here so the reader recognises the term.

UDP scans, selected with `-sU`, send datagrams with no handshake. An ICMP port-unreachable reply from RFC 792 means closed. A reply to an application-layer probe means open. Silence means open or filtered. Nmap sends empty datagrams for uncommon ports and protocol-specific payloads for common ones such as DNS on 53, SNMP on 161, and NTP on 123, which is why UDP results are more informative when version detection is enabled.

A version detection scan, selected with `-sV`, sends application-layer probes to open ports to identify the service and version. Full detail is in [[Version-Detection-Scanning]]. An aggressive scan `-A` combines version detection, OS fingerprinting, script scanning, and traceroute. It is convenient but noisy and should be reserved for authorized labs.

## Practical: port scanning in the lab

The following assumes an attacker VM on 192.168.56.0/24 and a target at 192.168.56.10, with Nmap 7.9x. All output is illustrative and not a recording of a specific machine.

Start from the live-host list produced by [[Host-Discovery-Scanning]]. Run a SYN scan of all TCP ports, which is feasible against a single local host:

```bash
sudo nmap -sS -p- 192.168.56.10
```

The `-p-` option means all 65,535 TCP ports. Without root, substitute `-sT`. Illustrative output has this shape:

```text
Starting Nmap 7.94 ( https://nmap.org ) at 2026-11-25 10:15 UTC
Nmap scan report for 192.168.56.10
Host is up (0.0009s latency).
Not shown: 65531 closed tcp ports (reset)
PORT      STATE SERVICE
22/tcp    open  ssh
80/tcp    open  http
3306/tcp  open  mysql
8080/tcp  open  http-proxy
Nmap done: 1 IP address (1 host up) scanned in 4.32 seconds
```

Now compare with a connect scan to see that the port list agrees even though the packets differ:

```bash
nmap -sT -p 22,80,3306,8080 192.168.56.10
```

The `-p` option accepts a comma-separated list. Both scans should report the same states for these ports, demonstrating that the classification depends on reply behaviour rather than on the scan type for a straightforward host.

Test a port that is filtered in the lab, for example by configuring a firewall rule on the target that drops port 9999, then scanning it:

```bash
sudo nmap -sS -p 9999 192.168.56.10
```

A filtered result shows that something is dropping the probe rather than the host refusing it. This distinction matters because a filtered port may hide a live service.

Perform a manual socket check with Netcat to see one port at the kernel level:

```bash
nc -nvz -w 2 192.168.56.10 80
```

Zero-I/O mode sends no application data, so this tests reachability only. Netcat options differ between OpenBSD nc, GNU netcat, and Ncat, so confirm with `nc -h` and see [[Port-Connectivity-Testing]].

For UDP, scan a small set of common ports and add version detection so Nmap can send meaningful probes:

```bash
sudo nmap -sU -sV -p 53,111,161 192.168.56.10
```

Expect this to be slower and less certain than the TCP scan. The `-sV` flag is what turns silence on a DNS port into an "open" verdict when a crafted DNS query returns a response.

## Security analysis: exposure and detection

Port discovery exposes the set of listening services, which is a high-value input to an attack. The relevant attack surface is the combination of ports bound to reachable interfaces and the information returned by each probe. A default installation often listens on more ports than intended, including database and management services that should be bound to localhost only.

Detection of port scanning relies on volume and pattern. A single source contacting hundreds of ports in seconds is recognisable in firewall logs, Netflow records, and IDS alerts. Modern scanners slow down and spread probes to evade simple thresholds, so defenders combine signals: a high ratio of RST responses generated by one source, SYN packets without a completed handshake, and sequential or random destination port patterns. Web application firewalls can detect HTTP-level probing that follows a port scan.

Mitigation reduces the value of what a scan reveals. A default-deny firewall ensures only required ports answer. Unused services should be stopped and disabled, not merely firewalled, because a local misconfiguration can re-expose them. Binding administrative services to localhost prevents remote scanning from finding them. Port knocking and single-packet authorisation exist but add complexity and are rarely worth it for a lab. Rate limiting slows brute-force probing but does not hide open ports.

> [!warning]+ Authorized use only
>
> Scan ports only on local VMs or private ranges such as 192.168.56.0/24, 10.0.0.0/24, and 172.16.0.0/16, or on systems with explicit written permission. Never scan public addresses or third-party hosts. Use dummy credentials and synthetic data in all lab targets.

> [!tip]+ Verify with two methods
>
> When a port result surprises you, confirm it with a different technique: a SYN scan followed by a connect scan, or Nmap followed by a Netcat zero-I/O check. Agreement between independent methods is stronger evidence than either alone.

## Advanced: performance, accuracy, and automation

Scanning all 65,535 ports on one host is fast on a local network but slow across many hosts. Nmap offers `-F` for a fast scan of the 100 most common ports, `--top-ports N` for the N most common ports, and `-p-` for everything. Choosing the right scope is a trade-off between coverage and time. A two-stage approach works well: scan common ports across all live hosts, then scan all ports on the hosts that matter.

Timing controls include `-T` templates and explicit options such as `--min-rate`, `--max-retries`, and `--scan-delay`. Increasing rate reduces runtime but raises packet loss and detection risk. Retries help on lossy links but slow scans against filtered ports, where no reply is expected. `--scan-delay` is useful against fragile services or when respecting a rate limit in an authorized engagement.

Accuracy problems include firewalls that answer RST for all TCP ports, services bound only to IPv6, and port knocking that opens a port only after a secret sequence. scanning with `-Pn` after discovery avoids re-checking liveness and can reveal ports on hosts that blocked discovery probes. Repeating a scan at a different time catches services that start conditionally.

Automation parses Nmap output into inventories. Nmap's `-oX` produces XML that Python can read with a short script using the standard library `xml.etree.ElementTree`. A simple loop over `host/ports/port` elements can extract port number, state, service name, and version, then write a CSV. Scheduled scans should run at a modest rate from a dedicated host, and their source address should be allowlisted in monitoring so they do not generate false alerts.

Integration with detection engineering is a two-way street. A blue team can run the same Nmap commands against its own hosts to learn exactly what an attacker would see, then tune alerts so that the scan is detected in the lab. The measured time between scan start and alert is a useful metric for detection coverage.

## Common mistakes and misconceptions

Believing that a SYN scan is invisible is wrong. It avoids application logs but remains visible to firewalls, network sensors, and flow records. Believing that closed means safe is wrong because services move and hosts change. Believing that UDP scanning is quick is wrong; it is slow and inherently ambiguous. Confusing filtered with closed is a frequent error: a filtered port may conceal a service that a different probe would reveal.

Another misconception is that well-known port numbers guarantee the service. Any process with sufficient privilege can bind port 80, and many services use non-standard ports. Always verify with version detection rather than trusting the port number.

## Summary

Port discovery classifies each transport endpoint on a live host as open, closed, filtered, or unfiltered by interpreting TCP handshake replies and ICMP errors. Connect scans are portable and visible; SYN scans are fast and privilege-dependent; ACK, FIN, NULL, and XMAS scans answer specialised questions; UDP scans are slow and ambiguous. Nmap's `-sS`, `-sT`, `-sU`, `-p-`, and timing flags implement these choices, and Netcat provides a manual socket-level cross-check. Results are observations under specific probes, so verify surprising findings with a second method. Open ports feed directly into [[Version-Detection-Scanning]] and then [[Service-Enumeration]].

## Reading Nmap port output precisely

A typical Nmap line carries more information than the state alone. The port number and transport protocol identify the endpoint. The state is the classification derived from reply behaviour. The service name is usually inferred from a mapping of well-known port numbers, not from probing, unless version detection was enabled. The version column is blank until `-sV` runs.

This distinction matters. A line reading `8080/tcp open http-proxy` with no version means Nmap guessed the service from the port number. Enabling `-sV` may reveal a different application on that port. Never report an inferred service name as a verified fact. [[Version-Detection-Scanning]] covers the probes that turn a guess into evidence.

The "Not shown" summary counts ports in states that were not printed. A count of 65,531 closed ports after a full TCP scan means 65,535 minus four open ports. A count of filtered ports is more significant because it suggests a firewall. Record these counts with the scan so a later reader knows the scope of the observation.

## Why filtered is different from closed

A closed port produces a reply, usually RST, which proves the host received the probe and no service listens. A filtered port produces no reply or an ICMP error indicating blocking, which means the observer cannot tell whether a service is present. This is a statement about the limits of the measurement, not about the host.

The practical consequence is that a filtered port deserves follow-up with a different probe type or from a different source address. In an authorized lab you can change the source VM and repeat the scan; a host may permit traffic from a management address and drop it from another. A result that changes with source address is evidence of a policy rule.

## UDP scanning in depth

UDP scanning is inherently uncertain because there is no handshake. The classic behaviour is that an open port returns nothing and a closed port returns an ICMP port-unreachable message. A firewall may drop everything, making all ports look open. Nmap improves on this by sending application-specific payloads for common ports, so a DNS query or SNMP request can produce a reply from an open service.

The `-sV` flag is therefore important in UDP scans. Without it, Nmap sends empty datagrams and many services ignore them. With it, crafted probes elicit responses that identify both the service and its state. The scan takes longer because each probe has a timeout. [[DNS-Enumeration-Scanning]] and [[SNMP-Enumeration]] provide protocols where this behaviour is easy to observe in the lab.

UDP results should be recorded with the probe set and timeout. A port reported as open or filtered is a lead to verify with a protocol client such as `dig` or `snmpget`, not a final conclusion.

## Scan types as questions

It helps to treat each scan type as a question rather than a better or worse answer. A connect scan asks the operating system to establish a full connection and reports what happened. A SYN scan asks the same question without completing the handshake. An ACK scan asks which ports a stateful filter permits. FIN, NULL, and XMAS scans ask how the stack handles unusual flags. An idle scan asks a third-party host to report indirectly.

Because the questions differ, the answers differ. A host may show open ports under a connect scan and filtered ports under a SYN scan if a firewall treats the two packet patterns differently. Agreement across methods increases confidence; disagreement is evidence to investigate rather than an error to discard.

## Extended detection and remediation detail

Port scanning is observable at several layers. Firewalls log denied packets, hosts log completed connections, and network sensors see packet patterns. A connect scan is the most visible because the application logs the session. A SYN scan avoids application logs but remains visible to the firewall and to flow telemetry. A sweep across many ports from one source is recognisable regardless of scan type.

Mitigation reduces the attack surface. Bind services to required interfaces only, stop unnecessary daemons, apply a default-deny firewall, and restrict management ports to authorized networks. Verify the live state with a scan from a lab attacker VM. A change that does not alter the scan result has not taken effect.

## Advanced experimental workflow

A good lab exercise scans one target with `-sT`, `-sS`, `-sA`, and `-sU` over a small port set, then records the differences. Add a firewall rule on the target that drops one port, and observe how that port's state changes under each scan type. Add a rule that rejects instead of drops, and observe the difference again. This builds an intuitive understanding of RST, silence, and ICMP errors.

Automation parses Nmap XML into a table of host, port, state, service, and version using `xml.etree.ElementTree`. Compare two scans taken at different times to detect new services. Rate-limit scheduled scans and allowlist the source address in monitoring so the automation does not generate false alerts. [[Scan-Result-Analysis]] describes the parsing pattern.

## Common mistakes extended

Treating a SYN scan as invisible is wrong. Treating closed as safe ignores change over time. Assuming UDP is fast is wrong. Confusing filtered with closed is a frequent error. Trusting a port-derived service name without version detection is risky. Scanning a broad public range out of curiosity is unlawful. Repeating a scan at a different time catches services that start conditionally.

## References

- [Nmap Reference Guide — Port Scanning Techniques](https://nmap.org/book/man-port-scanning-techniques.html) — Nmap Project, current. Accessed 2026-11-25.
- [RFC 793: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793) — IETF, 1981. Accessed 2026-11-25.
- [RFC 792: Internet Control Message Protocol](https://www.rfc-editor.org/rfc/rfc792) — IETF, 1981. Accessed 2026-11-25.
- [MITRE ATT&CK T1046: Network Service Discovery](https://attack.mitre.org/techniques/T1046/) — MITRE, current. Accessed 2026-11-25.
- [Ncat Reference Guide](https://nmap.org/ncat/man.html) — Nmap Project, current. Accessed 2026-11-25.
- [Service Name and Transport Protocol Port Number Registry](https://www.iana.org/assignments/service-names-port-numbers/) — IANA, current. Accessed 2026-11-25.
