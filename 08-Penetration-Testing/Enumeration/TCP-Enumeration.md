---
title: TCP Enumeration
aliases:
  - TCP Scanning Concepts
  - Transmission Control Protocol Enumeration
tags:
  - penetration-testing
  - enumeration
  - tcp
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Enumeration Concepts
difficulty: intermediate
---

# TCP Enumeration

> [!info]+ Key idea
>
> TCP enumeration uses the behavior of the three-way handshake to find listening ports and infer their state. It is the most reliable form of port discovery because the protocol sends a clear reply for open and closed ports.

> [!warning]+ Authorized labs only
>
> Use only lab hosts you own or systems with written permission. TCP scans create connection attempts in firewall and application logs.

## 1. Fundamentals: TCP as a Discovery Channel

TCP (Transmission Control Protocol) is a connection-oriented transport protocol. Before data flows, the two hosts agree on a connection. That agreement is the three-way handshake. The handshake creates observable replies. Those replies are the basis of TCP enumeration.

The client sends a SYN (synchronize) segment. It contains an ISN (initial sequence number). The server replies with SYN-ACK if a process listens on the destination port. The server combines its own sequence number with an acknowledgment of the client's number. The client sends ACK (acknowledgment) to finish. Data can then flow.

If no process listens, the server replies with RST (reset). The client learns that the port is closed. If a firewall drops the SYN, no reply arrives. The client learns that the port may be filtered. These three outcomes form the basis of state classification. [[TCP-Port-States]] defines the full state set.

TCP enumeration matters because most enterprise services use TCP. Web, mail, file sharing, directory, and database services all run over TCP. A tester who understands handshake behavior can interpret scan results with confidence. A tester who does not understand it will misread ambiguous replies.

Terminology includes segment, flag, sequence number, acknowledgment number, and window. A segment is a unit of TCP data. A flag is a one-bit control field. The sequence number tracks data order. The acknowledgment number confirms receipt. The window advertises receive capacity. [[Service-Enumeration]] uses the connection after the handshake to identify the software.

Use cases include host discovery, port discovery, service probing, and OS (operating system) fingerprinting. A SYN probe to a common port can confirm that a host is alive. A full range scan finds all listening ports. A completed connection allows a protocol probe. Crafted flag combinations reveal stack behavior. [[Operating-System-Fingerprinting]] covers the last use.

### Connection State and the Kernel

The operating system kernel owns TCP state. A scanner using a connect scan asks the kernel to create a socket and connect. The kernel allocates memory, sends the handshake, and tracks the connection. When the scanner closes the socket, the kernel moves the connection through its closing states. This handles timers and retransmissions correctly.

A raw-packet scanner bypasses the kernel connection table. It builds segments itself and reads replies with a packet capture socket. That gives control over flags and timing. It also means the scanner must implement its own timeout and cleanup logic. A maintained tool does this reliably. A hand-written script can leave half-open entries if it fails.

The distinction matters for evidence. A connect scan result reflects the kernel's view of the connection. A SYN scan result reflects a constructed probe. Both are valid. The tester records which one produced each result so a reviewer knows how much of the observation came from the tool.

## 2. Core Theory: Handshake Variants and Scope

Different scan techniques use different parts of the handshake. Each technique trades speed, privilege needs, and visibility.

A SYN scan sends the first segment and reads the reply. It does not complete the handshake. After receiving SYN-ACK, it sends RST to tear down the half-open connection. This is fast and produces fewer application logs. It needs raw socket permission because the tester builds packets directly.

A connect scan asks the operating system to complete the handshake. The kernel handles the sequence. No special privilege is needed. The connection is visible in the service's log as a complete connection that ended without data or with a probe.

A FIN (finish) scan sends a segment with the FIN flag to a port. RFC 793 says a closed port replies with RST. An open port should ignore the FIN. Many stacks do not follow this exactly. The result is less reliable.

A NULL scan sets no flags. An XMAS scan sets FIN, URG (urgent), and PUSH. Both rely on RFC 793 behavior. Both are blocked by many stateful firewalls. Their main value is teaching stack behavior and supporting fingerprinting.

An ACK scan sets only the ACK flag. It does not find open ports. It maps filtering by observing TTL (time-to-live) and ICMP (Internet Control Message Protocol) replies. It helps explain why a SYN scan reported filtered ports.

Authorization is independent of technique. A quiet scan is not automatically allowed. A noisy scan is not automatically forbidden. The rules of engagement define the boundary. The tester records the technique in the evidence log so a reviewer knows what was visible.

The following sequence diagram shows the standard handshake.

```mermaid
sequenceDiagram
  participant C as Tester
  participant S as Lab Server
  C->>S: SYN with initial sequence number
  S->>C: SYN-ACK with server sequence number
  C->>S: ACK completes handshake
  C->>S: Application probe
  S->>C: Banner or response
```

The diagram shows a completed connection. A SYN scan stops after the second arrow and sends RST instead of ACK. That single difference explains most of the behavioral contrast between the two techniques.

### Half-Open Connections

A SYN scan creates a half-open connection on the target. The server has received SYN and sent SYN-ACK. It has allocated state and waits for the final ACK. The scanner sends RST instead. The server then releases the state. This sequence is fast and leaves little application-level evidence.

If the scanner fails to send RST, the half-open entry remains until the server's timeout expires. A few entries are harmless. Thousands can consume memory on a small device. That is why the tester uses a stable tool and a conservative scan rate. A lab router or old server can be fragile.

Half-open behavior also affects detection. A firewall can count SYNs that never complete and alert. An IDS (intrusion detection system) can flag a high ratio of half-open connections. The tester documents this risk in the engagement notes. In a purple-team lab, the blue team can be asked to detect the pattern.

## 3. Technical Internals: Fields and Reply Logic

The TCP header begins with a 16-bit source port and a 16-bit destination port. The sequence number and acknowledgment number follow. The data offset field gives the header length. The flags occupy the next bits. SYN, ACK, FIN, RST, PSH, and URG are the common flags. The window field follows. A checksum and urgent pointer complete the base header. Options may follow before data.

A SYN segment sets the SYN bit and carries an ISN. The reply from an open port sets both SYN and ACK. The acknowledgment number is the client's ISN plus one. The server's own ISN appears in the sequence field. The client's final ACK acknowledges the server's ISN plus one.

A closed port replies with RST. The reset segment has the RST and ACK bits set. Its sequence number is derived from the acknowledgment value. The tester does not need to compute this. The tester only needs to recognize that RST means no listener.

Filtering produces silence or an ICMP error. A stateful firewall may drop the SYN. A router may return ICMP administratively prohibited. The scanner records the state as filtered. The difference between closed and filtered is important. A closed port is reachable but unused. A filtered port is protected by policy.

Timeouts matter. The scanner waits for a reply for a set duration. A short timeout produces false filtered states on a slow network. A long timeout slows the scan. In a lab, the tester can adjust timing. On a client network, the tester agrees a rate with the client.

The table below summarizes reply logic.

| Probe | Open port | Closed port | Filtered port |
|---|---|---|---|
| SYN | SYN-ACK | RST | No reply or ICMP error |
| Connect | Connection succeeds | Connection refused | Timeout |
| FIN | Usually no reply | RST | ICMP error or no reply |
| ACK | RST in most cases | RST | No reply or ICMP error |

### Stack Differences

Operating systems implement edge cases differently. Some reply to a FIN on an open port with RST. Some preserve the DF (don't fragment) bit in replies. Some use distinctive ISN increments. These differences support OS fingerprinting. [[Operating-System-Fingerprinting]] explains how the signals are combined.

The tester should avoid assuming that a technique works everywhere. A result that depends on FIN behavior must be corroborated. A SYN result is more dependable because it exercises the standard handshake that every TCP stack implements.

### Interpreting a Mixed Result Set

A real scan rarely produces a clean list. One host may show ten open ports, three closed ports, and six filtered ports. The tester records all three groups. The open ports go to service enumeration. The closed ports are recorded as reachable but unused. The filtered ports are recorded as protected by policy. None of the groups is discarded.

The tester then looks for patterns. If all high ports are filtered and all low ports are closed, a firewall rule is likely. If one port is open among many filtered ports, that port may be a deliberate exception. If results change between runs, the target may use dynamic filtering or load balancing. Each pattern is written into the notes.

A mixed result set is better evidence than a clean one. It shows that the tester observed the environment as it is. A report that lists only open ports hides useful context about the network controls.

## 4. Practical Implementation: TCP Enumeration in a Lab

The lab network is `192.168.56.0/24`. The target VM is `192.168.56.10`. Written authorization is recorded and a snapshot exists. The tester machine is on the same host-only network.

```bash
# Host discovery using a TCP SYN probe.
nmap -sn -PS22 192.168.56.10

# SYN scan with version detection on all TCP ports.
nmap -sS -sV -p- 192.168.56.10

# Connect scan fallback without raw sockets.
nmap -sT -p 1-1000 192.168.56.10
```

Purpose: `-sn -PS22` sends a SYN to port 22 for discovery. `-sS` selects the SYN scan. `-p-` covers all ports. `-sT` selects a connect scan. Full tool documentation is in `05-Linux-and-Ethical-Hacking-Tools/`.

Privileges: `-sS` needs root. `-sT` does not. The tester confirms the environment before choosing.

Expected output: discovery reports the host as up. The SYN scan lists open ports with version data. The connect scan produces a similar port list but more service log entries. All output described here is illustrative. No live execution occurred.

Interpretation rules: record states exactly as reported. Compare SYN and connect results when a port is ambiguous. Note the technique beside each result. Treat a timeout as filtered, not closed.

Common errors:

| Error | Effect | Correction |
|---|---|---|
| No raw socket | SYN scan fails | Use root or connect scan |
| Wrong target address | Empty results | Verify the lab address |
| Timing too aggressive | False filtered states | Slow the scan in the lab |
| Ignoring RST meaning | Wrong closed state | Confirm with a second probe |

Defensive relevance: a SYN scan creates half-open connections in firewall state tables. An IDS (intrusion detection system) can alert on sequential SYN probes. A connect scan creates completed connections in service logs. The tester records which artifacts were produced so a blue team can validate detection.

### Service Log Artifacts

Every connect scan leaves a trace in the target service logs. An SSH daemon records a connection that closed before authentication. A web server records a request for a path. A mail server records a connection without a transaction. These entries are normal application events. They become evidence of the test.

The tester records which services were scanned with a connect scan. That list helps the client find the matching log entries. It also helps a blue team validate its detection rules. If a service produced no log, the tester notes that. The absence of telemetry is a finding about monitoring coverage.

A SYN scan produces fewer application logs but may appear in firewall and IDS telemetry. The tester notes that difference. A complete engagement records both the network-level and application-level artifacts. The client then knows what a real attacker would leave behind.

## 5. Advanced Practice: Scale, Middleboxes, and Handoff

Enterprise TCP enumeration is an exercise in scope management. A tester works from an inventory and scans only assigned hosts. Full-range scans are reserved for high-value systems. Timing templates are agreed in advance. A scan that overwhelms a firewall causes an outage and violates the engagement.

Middleboxes change results. A load balancer may answer for many backends. A stateful firewall may reset long scans. A proxy may complete connections itself. The tester identifies these effects when services on one address report different banners. The result is recorded as ambiguous rather than forced into a single answer.

Half-open connections are a resource concern. A SYN scan that sends RST properly leaves few entries. A scanner that fails to clean up can fill a connection table. The tester uses a maintained tool rather than a hand-written packet generator for routine work. Custom packets belong in a lab exercise with a small target set.

Automation uses the structured output of the scanner. A pipeline reads open ports and passes them to service and version detection. The note [[Enumeration-Automation]] describes the design. The pipeline must refuse out-of-scope addresses and respect the agreed rate.

The link to vulnerability analysis is direct. TCP port states define the services that will be checked. [[Introduction-to-Vulnerability-Analysis]] explains the handoff. [[False-Positives-and-False-Negatives]] explains how a wrong state becomes a wrong finding.

Research directions include scan evasion research and stateless filtering studies. These topics must stay inside the lab. The professional default is a standard, well-understood scan with documented scope.

### Authorization and Rate Control

TCP scanning is active and visible. A fast scan against a fragile device can cause an outage. That risk is why rules of engagement define test windows and rate limits. The tester reads those limits before the first packet. In a personal lab, the tester sets conservative defaults anyway. The habit prevents accidents when the same workflow is used on a client network.

A rate limit is not the same as a scope limit. A slow scan of an out-of-scope address is still a violation. The tester checks the target list before every scan stage. Automation must enforce the same check. A script that reads a file of addresses should refuse any address not in the approved list.

The tester also records the scan's effect. If a lab service slowed down or logged errors, the tester notes it. That information helps the client understand the intrusion potential of scanning. It also supports the decision to reduce intensity in later tests.

### Correlating TCP Results With Other Evidence

A TCP port list becomes more useful when combined with other enumeration data. An OS guess explains which stack behavior to expect. A DNS name explains why a port exists. A banner names the software. Together these facts turn a number into an inventory entry. [[Enumeration-Result-Analysis]] describes the correlation process in detail.

Conflict is common. A port may appear open in one scan and filtered in another. The tester looks for a cause. A firewall rule may have changed. A load balancer may have shifted the connection. A scanner timing setting may have produced a timeout. The tester records the resolution rather than deleting one result.

A reviewer should be able to trace every inventory entry back to raw output. That requirement shapes how the tester stores data. Raw scan output, parsed tables, and written interpretation all remain in the evidence store. The report links to them.

## Cross-References

- Module overview: [[Introduction-to-Enumeration]]
- States and techniques: [[TCP-Port-States]], [[Scanning-Techniques-Concepts]], [[Port-Enumeration]], [[UDP-Enumeration]]
- After discovery: [[Service-Enumeration]], [[Version-Detection]], [[Banner-Grabbing]], [[Operating-System-Fingerprinting]]
- Quality: [[False-Positives-and-False-Negatives]], [[Enumeration-Result-Analysis]]
- Handoff: [[Introduction-to-Vulnerability-Analysis]]

### Scan Timing and Accuracy

Timing is a quality control issue. A scanner that sends too fast may miss replies because the target or an intermediate device rate-limits. A scanner that sends too slowly may take longer than the test window. The tester chooses a timing profile that matches the environment. A local lab supports aggressive timing. A wide area network needs a conservative profile.

The effect of timing is visible in the results. If many ports report filtered in a pattern that follows the scan order, rate limiting is likely. The tester lowers the rate and repeats the affected range. If the second scan finds open ports that the first missed, the first result was a false negative. The tester records both runs and explains the correction.

Retries are part of the same problem. A scanner may resend a probe that produced no reply. Too few retries produce false filtered states. Too many retries increase load and logs. A maintained tool provides sensible defaults. The tester changes them only with a reason and records the change.

### Working With a Host Inventory

A professional assessment starts with an inventory. The inventory names the hosts, addresses, and business owners that are in scope. TCP enumeration validates that inventory. A scan may confirm the listed services and reveal unlisted ones. An unlisted open service is not automatically a finding. It may be a service the client forgot to document. The tester records it as an inventory discrepancy.

Discrepancies often lead to useful conversations. A host with an unexpected database port may belong to a development team that was not included in the engagement. The tester asks the client before probing it further. That decision keeps the test aligned with authorization.

The validated inventory becomes the backbone of the report. Every finding links to a host and a port from that inventory. A reviewer can trace the finding back to the original scope. This traceability is a major difference between a professional test and an informal scan.

## References

- [RFC 793: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793) — IETF. 1981. Accessed 2026-11-26.
- [Nmap Reference Guide: Port Scanning Techniques](https://nmap.org/book/man-port-scanning-techniques.html) — Nmap Project. Accessed 2026-11-26.
- [Nmap Reference Guide: Port States](https://nmap.org/book/port-states.html) — Nmap Project. Accessed 2026-11-26.
- [MITRE ATT&CK T1046: Network Service Discovery](https://attack.mitre.org/techniques/T1046/) — MITRE. Accessed 2026-11-26.
- [NIST Special Publication 800-115](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. 2008. Accessed 2026-11-26.
- [RFC 791: Internet Protocol](https://www.rfc-editor.org/rfc/rfc791) — IETF. 1981. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/latest/) — OWASP. Accessed 2026-11-26.
