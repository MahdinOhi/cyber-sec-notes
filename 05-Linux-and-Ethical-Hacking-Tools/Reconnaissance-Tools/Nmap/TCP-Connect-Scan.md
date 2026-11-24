---
title: TCP Connect Scan
aliases:
  - TCP Connect Scan
  - Connect Scan
  - Full Handshake Scan
tags:
  - nmap
  - tcp
  - port-scanning
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# TCP Connect Scan

> [!info]+ Key idea
>
> A TCP connect scan asks the operating system to open a normal connection to each port. It needs no raw-packet privilege, but it completes the three-way handshake, which makes it slower, noisier, and more visible in application logs.

> [!warning]+ Authorized use only
>
> All examples target `192.168.56.10` inside the private lab range. A connect scan creates full connections on the target. Never scan systems outside a written scope.

## Introduction

The TCP connect scan is the fallback technique Nmap uses when it cannot send raw packets. Instead of constructing TCP headers itself, Nmap calls the operating system's connect function. The operating system performs the normal handshake, and Nmap observes whether it succeeded.

This approach is simple and portable. It works for any user on Linux and does not need a special driver on Windows. The cost is visibility and efficiency: a completed connection appears in application logs, consumes a file descriptor and a connection entry on the target, and takes longer than a half-open probe.

This note explains the exact packet exchange, the responses for each port state, why privileges are not required, how timing differs from a SYN scan, and how firewalls treat completed connections.

## TCP Background

A normal TCP connection starts with three packets. The client sends SYN with an initial sequence number. The server replies with SYN-ACK. The client sends ACK, and the connection enters the established state. Data can then flow in both directions.

A connect scan performs all three steps for an open port. Once the connection is established, Nmap closes it immediately, usually with RST or FIN, before any application data is exchanged. The application may still record the connection because the kernel completed the handshake.

## Exact Flags Sent

The connect scan is defined by a sequence of packets rather than a single probe.

| Step | Sender | Flags set | Flags byte | Purpose |
| --- | --- | --- | --- | --- |
| 1 | Nmap host | SYN | `0x02` | Start connection |
| 2 | Target | SYN and ACK | `0x12` | Accept connection |
| 3 | Nmap host | ACK | `0x10` | Complete handshake |
| 4 | Nmap host | RST or FIN | `0x04` or `0x01` | Tear down before data |

On a closed port, the target replies to step 1 with RST and the sequence stops. On a filtered port, step 1 produces no reply or an ICMP error.

The key difference from a SYN scan is step 3. A SYN scan never sends the ACK, so the connection never reaches the established state. A connect scan does.

## Scan Flow

```mermaid
flowchart TD
    A["Operating system sends SYN 0x02"] --> B{"Response?"}
    B -- "SYN-ACK 0x12" --> C["OS sends ACK 0x10"]
    C --> D["Connection established"]
    D --> E["Nmap sends RST or FIN"]
    E --> F["Port is open"]
    B -- "RST 0x04" --> G["Port is closed"]
    B -- "ICMP unreachable" --> H["Port is filtered"]
    B -- "no reply after retries" --> H
```

The diagram shows why the connect scan produces more target-side state than the SYN scan. The established connection is a real kernel object on the target, even if it exists only briefly.

## Expected Responses by Port State

| Port state | Target response to SYN | Flags byte | Nmap action | Reported reason |
| --- | --- | --- | --- | --- |
| Open | SYN-ACK | `0x12` | Complete handshake, then close | `syn-ack` |
| Closed | RST | `0x04` | Record closed | `reset` |
| Filtered | ICMP destination unreachable | Type 3 | Record filtered | `icmp-unreach` or `no-response` |
| Filtered | No response after retries | None | Record filtered | `no-response` |

An open port in a connect scan eventually reaches the application's accept queue. A server that limits concurrent connections can be affected when many ports are scanned quickly, which is one reason to use conservative timing.

## Required Privileges

No special privilege is required. The connect function is available to any user, and the operating system handles packet construction. This makes the connect scan the default when Nmap is run without root or `CAP_NET_RAW`.

```bash
# Connect scan as an ordinary user in the lab
nmap -sT -T3 -p 22,80 192.168.56.10

# Verify that no privilege is being used
id
```

The `-sT` option selects the technique explicitly. Without it, an unprivileged Nmap run uses connect scanning automatically for TCP ports.

## Timing and Performance

Connect scanning is slower than SYN scanning for several reasons. Each open port requires a full handshake, which adds a round-trip. The operating system limits the number of simultaneous connection attempts. Closing the connection also takes a step. On a target with many open ports, these costs add up.

Nmap still parallelises connect scans and adjusts timeouts from observed round-trip times. The same timing templates apply, and `-T3` is the default. The `--max-parallelism` option controls how many connection attempts are in flight. Increasing it too far can exhaust file descriptors or overload the target.

Unanswered SYN packets are retried before a port is classified as filtered. On a network that drops packets, a connect scan can be significantly slower than a SYN scan because it depends on the operating system's own timeouts as well as Nmap's.

## Firewall and IDS Interaction

A firewall that allows only established connections may treat a connect scan differently from a SYN scan. Because the connect scan completes the handshake, traffic that follows the handshake may be permitted. A stateful firewall still sees the initial SYN and can block it.

Application-level logging is the most important difference. A web server, SSH daemon, or mail server typically records a completed connection even when no data is sent. A connect scan therefore leaves entries in application logs that a SYN scan often avoids. Intrusion detection systems can also recognise the pattern of many completed connections followed by immediate disconnects.

Some proxies and load balancers terminate connections themselves. A connect scan through such a device reports the proxy's behaviour rather than the origin server's. This can make every port appear open.

> [!important]+ Why choose a noisier scan
>
> The connect scan is used because it works without privileges and through some network paths that block raw packets. It is not quieter than a SYN scan. Choose it for compatibility, not for stealth.

## Practical Lab Commands

```bash
# Connect scan of a limited port set
nmap -sT -T3 -p 1-1024 192.168.56.10 \
  -oX ~/recon-lab/outputs/connect-basic.xml

# Connect scan with service detection
nmap -sT -sV -T3 -p 22,80 192.168.56.10 \
  -oX ~/recon-lab/outputs/connect-version.xml
```

Both commands run without elevation. The first builds a port inventory; the second adds service identification on a narrow set. Using a small port list keeps the number of connections modest and the exercise easy to verify.

Expected result in a prepared lab is agreement with a SYN scan on the same host. A difference usually means the network treats half-open and completed connections differently, which is a useful observation rather than an error.

## Python: Parsing Connect Scan XML

The script below reads connect scan output and counts states.

```python
import xml.etree.ElementTree as ET
from pathlib import Path

path = Path.home() / "recon-lab" / "outputs" / "connect-basic.xml"
root = ET.parse(path).getroot()

scaninfo = root.find("scaninfo")
print("Recorded scan type:", scaninfo.get("type") if scaninfo is not None else "unknown")

states = {}
for port in root.findall(".//port"):
    state_el = port.find("state")
    if state_el is None:
        continue
    state = state_el.get("state", "unknown")
    states[state] = states.get(state, 0) + 1

for state in sorted(states):
    print(f"{state}: {states[state]}")
```

`ET.parse` loads the XML file, `find("scaninfo")` reads the recorded scan type, and `.//port` selects all port elements. The dictionary counts each state. Expected output is a count of open and closed ports matching the lab configuration.

The scan type check is deliberate. Because an unprivileged run may switch techniques, confirming the recorded type is a simple way to verify which scan actually happened.

## Detection and Remediation

Completed connections are visible in more places than half-open ones. Web servers record them in access logs, SSH daemons record them in authentication logs, and operating systems track them in connection tables. A burst of connections that close immediately is a recognisable pattern.

Defenders can rate-limit connection attempts, monitor for short-lived connections to many ports, and alert on repeated connection attempts from a single source. Filtering unused ports prevents the handshake from completing in the first place.

## Limitations

A connect scan reports the behaviour of the endpoint that accepts the connection. If that endpoint is a proxy or a load balancer, the result may not describe the origin service. The technique cannot distinguish an open port behind a device that answers all handshakes. It is also more likely to affect services that have low connection limits.

## Common Errors

One error is assuming a connect scan is quiet because it sends no malformed packets. It is actually more visible than a SYN scan in application logs. Another is raising parallelism too high and exhausting local resources. A third is ignoring the recorded scan type and mislabelling the evidence.

## Historical Context and Rationale

The connect scan is the oldest port-checking approach in Nmap. It mirrors what a normal client does, which makes it reliable and portable. Before raw sockets were convenient on every platform, a connect attempt was the only practical way to test a port. That is why Nmap still falls back to it automatically when privileges are unavailable.

The technique also illustrates a general principle: the operating system's own behaviour is often the limiting factor in a scan. A raw SYN packet can be crafted freely, but a full connection must obey kernel state tables, local port limits, and timeout rules. Understanding that difference explains many performance surprises for beginners.

## Verifying the Packet Exchange

A capture shows the full handshake that distinguishes this scan from a SYN scan.

```bash
# Capture the full exchange on the lab host
sudo tcpdump -i any -nn -c 12 'tcp and host 192.168.56.10' \
  -w ~/recon-lab/evidence/connect.pcap

# Run the connect scan while the capture is active
nmap -sT -T3 -p 22,80 192.168.56.10
```

Open ports should show SYN, SYN-ACK, ACK, and then a teardown packet from the scanner. Closed ports should show SYN followed by RST from the target. Comparing this capture with a SYN capture makes the difference between half-open and full-handshake scanning immediately visible.

## Interaction With Other Features

Version detection works with a connect scan because the connection is real and data can be exchanged. This is one reason the connect scan remains useful: it can reach services that require a complete connection before they send a banner. NSE scripts that need application data also work more naturally after a completed handshake.

OS detection does not work with an unprivileged connect scan because it depends on crafting unusual packets. The same applies to FIN, NULL, Xmas, and ACK scans. A tester without raw privileges therefore cannot use those techniques at all.

> [!note]+ Choosing deliberately
>
> Use a connect scan when privileges are unavailable or when a full connection is needed. Use a SYN scan when raw privileges exist and speed and lower log visibility matter.

## Advanced Considerations

A connect scan over a proxy or a load balancer reports the intermediary's behaviour. This is sometimes useful when testing the externally visible path, but it should never be mistaken for a test of the origin server. Record the network path in the evidence so that the result can be interpreted correctly.

Large connect scans consume local file descriptors and kernel connection entries. When the local system runs out, Nmap reports errors rather than silently skipping ports. The `--max-parallelism` option reduces concurrency to avoid this. On the lab host, a small explicit port list avoids the problem entirely.

## Summary

A connect scan completes the three-way handshake, needs no privilege, and is slower and more visible than a SYN scan. It is the correct choice for compatibility and for features that need application data, but it leaves records in application logs.

## Security Analysis for Defenders

Application logs are the clearest evidence of a connect scan. A burst of connections to many ports, each closing without data, is a strong indicator. Web servers record the requests, SSH daemons record the connections, and the operating system maintains connection state that can be sampled during the scan.

Mitigation includes connection rate limits, filtering unused ports, and alerting on short-lived connections across many destination ports. Because a connect scan leaves more evidence than a SYN scan, it is usually easier to detect. The trade-off is that legitimate scanners and monitoring systems can produce similar patterns, so alerts should be tuned carefully.

## Common Errors in Interpretation

A completed handshake proves that something accepted the connection at the scanned address. It does not prove that the intended application is listening, because a proxy may have accepted it. It does not prove that the service is safe, because a banner may be misleading. And it does not prove that the same port will be open later, because services can be reconfigured.

Treat each of these as a separate question. The connect scan answers the reachability question well. Version detection, manual validation, and repeated scans answer the others.

## Summary of Trade-offs

The connect scan is portable and needs no privilege, but it is slower and more visible than a SYN scan. It is the correct choice when raw packets are unavailable or when a service requires a complete connection before it will respond. It is the wrong choice when speed and low log visibility matter.

## Extended Discussion: When a Full Connection Helps

Some services will not send a meaningful banner until a connection is fully established. A SYN scan cannot reach that point, so it may identify a port as open without identifying the service. A connect scan followed by version detection can answer both questions in one run. This is the main practical advantage of the technique beyond its portability.

The cost is that the target records the connection. In a lab this is acceptable and even useful, because the logs can be examined afterwards to see what Nmap left behind. In a production engagement, the same visibility may be a reason to prefer a SYN scan. The choice is therefore a deliberate trade-off between information and evidence left on the target.

## Knowledge Check

- Which packet does a connect scan send that a SYN scan does not?
- Why does a connect scan require no raw-packet privilege?
- Which logs are more likely to record a connect scan than a SYN scan?
- Why can a proxy make every port appear open?

## References

- [Nmap TCP Connect Scan](https://nmap.org/book/man-port-scanning-techniques.html) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap Reference Guide](https://nmap.org/book/man.html) — Nmap Project, current. Accessed 2026-11-25.
- [RFC 793: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793) — IETF, 1981. Accessed 2026-11-25.
- [Nmap Timing and Performance](https://nmap.org/book/man-performance.html) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap XML Output](https://nmap.org/book/output-formats-xml-output.html) — Nmap Project, current. Accessed 2026-11-25.
- [Linux connect Manual](https://man7.org/linux/man-pages/man2/connect.2.html) — Linux man-pages, current. Accessed 2026-11-25.
- [MITRE ATT&CK: Active Scanning T1595](https://attack.mitre.org/techniques/T1595/) — MITRE, current. Accessed 2026-11-25.
