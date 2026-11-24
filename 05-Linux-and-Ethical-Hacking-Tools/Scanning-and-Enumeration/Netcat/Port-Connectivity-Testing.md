---
title: Port Connectivity Testing with Netcat
aliases:
  - Netcat Port Checking
  - nc -z Scanning
tags:
  - netcat
  - ports
  - connectivity
  - command-reference
type: command-reference
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Port Connectivity Testing with Netcat

> [!info]+ Key idea
>
> Netcat's zero-I/O mode (`-z`) tests whether a port accepts a connection without sending application data. It is a quick, manual way to confirm a specific port result, but it completes a TCP handshake and is therefore visible to the target service.

## Purpose and scope

When Nmap reports a port open, a tester often wants a second, independent check. Netcat zero-I/O mode provides that: it attempts a connection, sends nothing, and reports success or failure. The result is a simple yes or no about reachability, which is exactly what is needed to corroborate one port.

This note covers single-port and small-list checks in a lab. General port scanning technique is in `05-Linux-and-Ethical-Hacking-Tools/Scanning-and-Enumeration/Port-Discovery.md`. Netcat is not a substitute for a port scanner on large ranges because it is slower and noisier per port.

All examples target lab hosts on 192.168.56.0/24. Output is illustrative and not a recording of a specific machine. OpenBSD netcat syntax is assumed; verify with `nc -h`.

## Syntax and options

```bash
nc -nvz -w 2 192.168.56.10 22
```

- `-z` zero-I/O mode: connect, send no data, then close.
- `-v` verbose: print the connection result.
- `-n` numeric: skip DNS resolution.
- `-w SECONDS` set the timeout for the connection and final read.
- `-u` test a UDP port instead of TCP.

The exit status is the machine-readable result. Status zero means the connection succeeded; non-zero means refused, timed out, or another error.

Check the status:

```bash
nc -nvz -w 2 192.168.56.10 80
echo "status: $?"
```

## Interpreting results

Three outcomes matter.

A successful connection with verbose output indicating an open port means a service accepted the handshake. This is strong evidence that something listens, though it does not identify the service. Follow with [[Banner-Grabbing-Netcat]] or Nmap version detection.

A refused connection means the target host replied with RST. The host is alive but nothing listens on that port, or a firewall actively rejected it. This is an answer, not silence.

A timeout means no reply arrived before the wait expired. The host may be down, the port may be filtered, or the address may be unused. This is the least informative outcome and should be recorded as unknown rather than closed.

```mermaid
flowchart TD
    A["nc -z host port"] --> B{"Handshake result"}
    B -->|"SYN-ACK then complete"| C["Open"]
    B -->|"RST"| D["Closed or rejected"]
    B -->|"No reply before timeout"| E["Filtered or unreachable"]
    C --> F["Verify with banner or Nmap"]
```

The diagram shows why a zero-I/O result is only the first step. It classifies reachability, not identity.

## Practical examples in the lab

### Single TCP port

```bash
nc -nvz -w 2 192.168.56.10 22
```

Purpose: confirm SSH reachability. Illustrative verbose output:

```text
Connection to 192.168.56.10 22 port [tcp/ssh] succeeded!
```

This is illustrative and not a recording of a specific run.

### A small port list with a loop

```bash
for port in 21 22 80 443 3306 8080; do
  if nc -nvz -w 2 192.168.56.10 "$port" 2>/dev/null; then
    echo "$port open"
  else
    echo "$port not reachable"
  fi
done
```

Purpose: check a short list on one lab host. The loop runs sequentially, which is slow but simple. Redirecting standard error with `2>/dev/null` hides verbose messages so the summary stays readable.

### Compare with a closed port

```bash
nc -nvz -w 2 192.168.56.10 9999
echo "status: $?"
```

A non-zero status and a refused message confirm the difference from an open port.

### Check a UDP port

```bash
nc -uvz -w 2 192.168.56.10 53
```

Purpose: test UDP reachability. Interpret with care: a success may mean the port is open or that no ICMP error was returned. A well-formed DNS query with `dig` is a better test for DNS specifically. See [[TCP-and-UDP-Connections]].

### Corroborate an Nmap result

```bash
sudo nmap -sT -p 80 192.168.56.10
nc -nvz -w 2 192.168.56.10 80
```

Agreement between the two methods is stronger evidence than either alone. Record both commands and results. See [[Scan-Result-Analysis]].

## Security analysis and authorized use

Zero-I/O mode still completes a TCP handshake. The application may log the connection even though no data is sent. A list of probes from one source is a recognisable pattern in firewall and host logs, and a high rate of connection attempts can trigger an alert or a rate limit.

> [!warning]+ Authorized use only
>
> Test ports only on local VMs, intentionally vulnerable local applications, private ranges such as 192.168.56.0/24, 10.0.0.0/24, and 172.16.0.0/16, or systems with written permission. Never check ports on public addresses or third-party hosts. Use dummy credentials and synthetic data.

> [!important+] A handshake is not a service verdict
>
> An open result means a connection was accepted. It does not prove the application is healthy or that the port will still be open later. Corroborate with a banner read or a version scan.

## Common errors and troubleshooting

A command that hangs means `-w` was omitted or the timeout is too long. A name-resolution error means `-n` was omitted and DNS is unavailable. A refusal on a port you expected open may mean the service binds only to loopback or IPv6. A UDP success that seems wrong reflects the ambiguity of connectionless probing. See [[Troubleshooting-Netcat]].

## Advanced: automation and detection engineering

A script can check many ports against one lab host, but keep the list short and the rate low. A sequential loop with a two-second timeout is predictable and safe. If a port is timed out rather than refused, mark it unknown and verify separately instead of assuming it is closed.

Detection engineering uses the target logs. Run a zero-I/O check against the lab SSH service, then inspect the authentication log for the connection record. Build an alert for repeated connection attempts from one source that end without authentication, and test it against normal lab access to measure false positives. Capturing the handshake with tcpdump shows that Netcat completed the full three-way handshake, unlike a SYN scan.

Integration with reporting means recording the exact command, the verbose output, and the exit status. A bare "port open" note is less useful than the evidence that produced it. [[Enumeration-Reporting]] describes the evidence format.

## Summary

Netcat zero-I/O mode tests reachability by completing a connection without sending data. `-z` selects the mode, `-w` bounds the wait, `-n` avoids DNS, and `-v` shows the result; the exit status is the machine-readable outcome. Open, refused, and timed out are distinct, and a timeout should be recorded as unknown. The check corroborates Nmap results but completes a visible handshake, so it must stay in authorized labs and be paired with detection. Continue with [[Banner-Grabbing-Netcat]].

## Interpreting verbose messages across implementations

The exact verbose text differs between Netcat variants, but the categories are stable. A success message names the host and port and says the connection succeeded. A refusal says the connection was refused. A timeout produces no success line and exits after the wait. A resolution error names the host. Record the category rather than depending on the exact wording.

Some implementations write the verbose message to standard error rather than standard output. A script that captures only standard output may see an empty result even though the connection succeeded. Redirect both streams when collecting evidence, as shown earlier with `2>/dev/null` for suppressing noise or `2>&1` for capturing it.

Exit status is the portable signal. Zero means success, non-zero means failure. A script should use the status for decisions and the verbose text for explanation. [[Common-Implementations]] explains why the wording varies.

## Scanning a small range safely

A loop over a short list is acceptable in a lab. A loop over a full /24 range is a scan and should be done with Nmap instead, because Netcat opens a full connection per port and is slower and noisier. The rule of thumb is that Netcat checks a specific port; Nmap scans a range.

If you do check a range in a lab, keep the timeout short, the loop sequential, and the total small:

```bash
for host in 192.168.56.10 192.168.56.11; do
  for port in 22 80; do
    nc -nvz -w 2 "$host" "$port" >/dev/null 2>&1 \
      && echo "$host:$port open" || echo "$host:$port not reachable"
  done
done
```

Purpose: a bounded two-host, two-port check on the lab network. Keep it small and record the command. Do not extend it to public addresses.

## Corroborating with packet captures

A zero-I/O check completes a full TCP handshake. Capture it on the lab interface and open the capture in Wireshark. The SYN, SYN-ACK, and ACK sequence is visible even though no application data was sent. This explains why the target application logs the connection: from its perspective a client connected and then closed.

A SYN scan with Nmap stops after SYN-ACK and does not complete the handshake, which is why it may not appear in application logs. Comparing the two captures is an effective lesson in detection. [[Port-Discovery]] in the parent directory covers scan types.

## Evidence and reproducibility

Record the implementation, command, target, source, timeout, verbose output category, and exit status. A bare "open" note is less useful than the evidence that produced it. A reader should be able to tell whether the check used TCP or UDP and what the timeout was.

A manifest entry:

```text
tool: nc (OpenBSD variant)
command: nc -nvz -w 2 192.168.56.10 22
source: 192.168.56.20
observed: verbose success, exit 0, TCP
```

Purpose: make the check reproducible. Values are illustrative.

## UDP verification in detail

A UDP zero-I/O result is weak evidence. A better check is a protocol-specific query. For DNS, use `dig @192.168.56.10 lab.local`. For SNMP, use `snmpget -v2c -c <string> 192.168.56.10 <oid>` with a synthetic community. For NTP, a query tool can report the server's response. Each produces a positive answer that proves a service exists, unlike silence.

Record the UDP method and the specific query used. An ambiguous Netcat result should be labelled unknown and followed up, not reported as open. [[DNS-Enumeration-Scanning]] and [[SNMP-Enumeration]] in the parent directory show protocol queries.

## Extended detection and cleanup

Connection checks are logged. A short loop produces several entries from one source, which is a recognisable pattern. In the lab, confirm the entries and build an alert for repeated connection attempts without application activity. Test it against normal access to measure false positives.

Netcat client checks leave no listener behind, so cleanup is limited to confirming no session remains. A script that times out may leave a process briefly; check with `ss -tnp` if a check hangs. Record any cleanup action.

## Common mistakes extended

Depending on verbose wording instead of exit status is fragile. Expecting a UDP zero-I/O result to be conclusive is wrong. Scanning a large range with Netcat is inefficient and noisy. Treating a timeout as closed is wrong. Omitting `-w` causes hangs. Not recording the implementation makes a result irreproducible.

## Practice sequence and evidence

A short lab session can cover the full range of outcomes. Check an open port on the lab target, a closed port on the same host, and an unused address on the lab network. Record the verbose category and exit status for each. Then repeat the open-port check with Nmap and confirm agreement.

Capture one zero-I/O check with tcpdump and observe that the full handshake completed. This explains why the application logs the connection. Compare with a Nmap SYN scan capture, which stops after SYN-ACK. The difference is the clearest lesson about scan visibility.

Write a manifest with the implementation, commands, targets, timeouts, categories, exit statuses, and capture file name. [[Scan-Result-Analysis]] in the parent directory shows how to carry the evidence into a report.

## Final checklist

Confirm the target is in scope, identify the implementation, use `-n` where possible, set a short timeout, use exit status for decisions, and record the outcome category. Do not treat a timeout as closed and do not treat a UDP zero-I/O success as proof of a service. Verify surprising results with a protocol client or Nmap.

## The portable skill

A zero-I/O check is a small piece of evidence. Its value is that it can be run with nothing more than a shell, which makes it useful for quick verification in a lab. The discipline of distinguishing an answer from silence is the transferable lesson: a refused connection tells you something, a timeout tells you much less, and neither proves the absence of a service.

## Closing note

A reachability check is a small piece of evidence with a precise meaning. A successful handshake says a service accepted a connection at that moment; a refusal says the host answered with RST; a timeout says the probes received no reply. None of these outcomes identifies the application, and none is permanent.

Use the exit status for automation and the verbose text for explanation. Keep the check on lab hosts, record the implementation and timeout, and corroborate important results with a banner read or Nmap. That is enough to turn a one-line command into a defensible observation. [[Scan-Result-Analysis]] in the parent directory describes the confidence framework.

## One-page recap of the method

Run a zero-I/O check with a numeric address, verbose output, and a short timeout. Use the exit status for the decision and the verbose text for the explanation. Classify the outcome as open, refused, or timeout, and record which one you observed. Corroborate an important result with a banner read, a protocol client, or Nmap.

The discipline is to say only what the check proves. A successful handshake proves reachability at that moment, not a healthy application. A timeout proves only that no reply arrived within the configured window. A refusal proves the host answered with a reset. Keeping those statements separate is what makes a lab result defensible. Keep every check on an authorized lab host.

## Final note

A port check is the simplest useful evidence a network tool can produce, and its simplicity is easy to underestimate. Run it against a closed port and an open port on the same lab host back to back, and compare the verbose message and exit status. The contrast teaches more about TCP replies than a paragraph of description. Capture both with tcpdump to see the handshake in one case and the reset in the other.

Keep the result honest: a check answers reachability, not identity or permanence. Corroborate important results, state the implementation and timeout, and stay inside authorized scope. [[Network-Debugging]] shows the next step once a port is known to be reachable.

## References

- [OpenBSD netcat manual](https://man.openbsd.org/nc) — OpenBSD project, current. Accessed 2026-11-25.
- [Ncat Reference Guide — Zero-I/O mode](https://nmap.org/ncat/man.html) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap Reference Guide — Port Scanning Techniques](https://nmap.org/book/man-port-scanning-techniques.html) — Nmap Project, current. Accessed 2026-11-25.
- [RFC 793: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793) — IETF, 1981. Accessed 2026-11-25.
- [MITRE ATT&CK T1046: Network Service Discovery](https://attack.mitre.org/techniques/T1046/) — MITRE, current. Accessed 2026-11-25.
- [MITRE ATT&CK T1595: Active Scanning](https://attack.mitre.org/techniques/T1595/) — MITRE, current. Accessed 2026-11-25.
