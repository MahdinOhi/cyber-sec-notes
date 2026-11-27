---
title: Network Connection Analysis
aliases:
  - Network Artifacts in Memory
  - Socket Analysis in Memory
tags:
  - digital-forensics
  - memory-forensics
  - artifacts
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Memory Artifacts
difficulty: intermediate
---

# Network Connection Analysis

> [!info]+ Key idea
>
> Network structures in memory record open sockets and connections at the moment of capture, including addresses, ports, state, and the owning process. They are a snapshot, not a history, and must be correlated with network logs to support conclusions.

A running computer keeps network state in memory. The operating system tracks sockets, open ports, established connections, and the processes that own them. A memory capture can reveal these structures even when the traffic was never logged or the connection has since closed. This makes network artifacts from memory highly valuable in incident response, especially for finding command-and-control channels and unexpected listeners.

The same artifacts are fragile. A connection can open and close between related structures, and sockets can be freed or reused. This note explains what network structures contain, how tools recover them, how to interpret the result, and where the limits lie. It follows [[Shared-Libraries]] and connects to [[Handle-Analysis]], [[Malware-Detection-in-Memory]], and the network forensics module in `07-Network-Forensics/`.

## 1. Fundamentals: What Network Artifacts Are

### 1.1 A working definition

A network artifact in memory is a kernel structure that represents a socket, a listening endpoint, or an established connection. It records local and remote addresses, ports, a protocol such as TCP or UDP, a state such as listening or established, and a link to the owning process. A forensic tool reads these structures and presents them as rows.

The artifact exists because the operating system needs it to route traffic. It is management data, not a log. It shows what the kernel was tracking at capture time. A connection that closed before capture may leave no structure at all, or a freed structure with stale values.

### 1.2 Why network memory artifacts matter

Network artifacts answer questions that disk and logs may not. Which process owned a suspicious connection? Was there a listening port on an unusual interface? Did a process connect to an external address that appears in no firewall log? A process name alone cannot answer these; the network structure links the connection to an identifier that can be traced to a process.

They are especially important for fileless activity, where no executable file exists on disk. A process may be legitimate but injected with code that opens a connection. Memory can show both the connection and the injected region, forming a much stronger finding than either alone.

### 1.3 A simple example

An image shows an established connection from a process with a legitimate name to an unfamiliar external address on a high port. The examiner observes the address, port, state, and owning process. The interpretation might be command-and-control traffic. Alternatives include a legitimate update service or a browser connection. The examiner checks the process tree, command line, modules, and network logs before concluding. The artifact is a lead that focuses the investigation.

### 1.4 Core terminology

- A socket is an endpoint for communication, identified by protocol, local address, and local port.
- A listening socket waits for incoming connections.
- An established connection is an active session between two endpoints.
- A network namespace on Linux isolates network state for a group of processes.
- A socket structure links to the process that created it.
- Command and control (C2) is communication between malware and an attacker-controlled system.

> [!note+] Snapshot, not history
>
> A memory image shows connections present at capture time. It does not list connections that opened and closed earlier. Use logs and packet captures for history.

## 2. Technical Internals: Structures and Recovery

### 2.1 Windows network structures

Windows stores network state in structures maintained by the networking stack. Tools decode these to produce rows with local and remote addresses, ports, protocol, state, and owning process. Volatility 3 provides documented plugins for this purpose on Windows images, but plugin names and support change between versions. The examiner must confirm the current plugin list from official documentation and match symbols to the image build.

Some structures record a creation time; others do not. A row without a timestamp can still be attributed by process identifier. The owning process identifier is the key that links the connection to the rest of the analysis.

### 2.2 Linux network structures

Linux represents sockets with kernel structures that link to a file descriptor table and a task. A tool enumerates them by walking kernel lists or scanning. Network namespaces complicate the view: a socket belongs to a namespace, and addresses visible in one namespace may differ from another. A tool that ignores namespace context can misattribute or omit sockets.

### 2.3 What a row contains

A recovered network row typically includes protocol, local address and port, remote address and port, state, owning process identifier, and sometimes a creation time. Each field has a different reliability. States and addresses can be transient. Process identifiers are stable for the process lifetime but can be reused after exit. Times depend on clock settings. Record the field's source when possible.

### 2.4 Sockets and handles

A socket is also a kernel object that a process references through a handle or file descriptor. Handle analysis can therefore reveal sockets even when a network plugin misses them. Conversely, a socket structure may remain after a process closes its handle. Cross-checking network structures with handle tables improves coverage. A handle to a socket object that has no corresponding network row may indicate a race or a tool limitation.

### 2.5 Closed and freed connections

When a connection closes, its structures may be freed but not overwritten. A scanner can find remnants with plausible addresses and ports. These are stale artifacts, not active connections. An examiner should look for signs such as a state that no longer makes sense, an owning process that no longer exists, or conflicting values in related structures. Report these as candidate or residual connections with explicit uncertainty.

The following diagram shows how network artifacts are recovered and checked. It emphasizes the snapshot nature and the cross-checks.

```mermaid
flowchart TD
  A["Memory image"] --> B["Enumerate socket structures"]
  B --> C["Read addresses ports state and owner"]
  C --> D["Map owner to process"]
  D --> E["Network rows"]
  A --> F["Handle and file descriptor tables"]
  F --> G["Socket object references"]
  G --> E
  E --> H["Correlate with logs and captures"]
  H --> I["Supported interpretation"]
```

The diagram shows two recovery paths that converge on the same rows. The final correlation step separates observation from interpretation. Without external sources, the rows remain facts about the captured state.

## 3. Forensic Analysis: Interpreting Network Rows

### 3.1 Observation

Observations are the recovered rows with protocol, addresses, ports, state, owner, and any time, plus the tool and symbol set used. A connection from process identifier 2488 to a given address is an observation. A listening port on a non-loopback interface is an observation. Do not label endpoints as malicious in the observation section.

### 3.2 Interpretation

Interpretation asks what the rows suggest in context. An established connection to an external address on a high port may be command and control or a legitimate service. A listening port in an unexpected process may be a malicious backdoor or a legitimate application server. A connection from a process with an unbacked executable region is stronger evidence of malicious behavior. Each interpretation needs alternatives and support from logs, packet captures, and file evidence.

### 3.3 Assumption

Assumptions include treating every external connection as suspicious, assuming the owning process is still running, and assuming a recovered timestamp is accurate. Test these against process enumeration, time zone records, and external sources. State untested assumptions as uncertainty.

### 3.4 Supported and unsupported conclusions

Supported: a socket with given endpoints and owner existed at capture time. Unsupported: that data was transferred, that a person initiated the connection, that the connection began at the recorded time, or that the endpoint is attacker-controlled without external evidence. A memory row shows state, not content or history.

### 3.5 Reliability and correlation

Reliability is moderate to high for live sockets with clear owners, lower for stale or freed structures and for states captured during transition. Correlate with firewall and proxy logs, packet captures, DNS records, process trees, and module lists. A connection confirmed by a log entry and tied to an injected process is a strong finding. A single row with no correlation is a lead.

## 4. Practical Implementation: Recovering and Screening Connections

### 4.1 Objective and dependencies

The goal is to recover network connections from an authorized image and screen them against private address ranges. The tool is Volatility 3 with matching symbols. Confirm plugin names from current documentation because they change between versions.

Recovering Windows connections:

```bash
python -m volatility3 -f /lab/sample.mem windows.netscan
```

Expected output is a table of network objects with protocol, addresses, ports, state, and owning process. Interpretation: focus on established connections and non-loopback listeners. Common errors include symbol mismatch and plugin unavailability. The image is read only.

### 4.2 Screening external addresses in Python

This script reads a network export and flags remote addresses outside common private ranges. It uses standard library only with the `ipaddress` module, which correctly handles IPv4 and IPv6.

```python
import csv
import ipaddress
from pathlib import Path

source = Path("/lab/out/netscan.csv")
for row in csv.DictReader(source.open(newline="", encoding="utf-8")):
    value = row.get("RemoteAddress", "")
    if not value or value in ("0.0.0.0", "::"):
        continue
    try:
        address = ipaddress.ip_address(value)
    except ValueError:
        continue
    if not address.is_private:
        print("EXTERNAL", row.get("PID", ""), value, row.get("RemotePort", ""))
```

The script parses each remote address with the standard library and prints rows whose address is not private. Expected output is zero or more lines. Interpretation: an external address is a screening result, not a finding. Legitimate services connect externally. Validation label: `NOT_TESTED`.

### 4.3 Correlating with a packet capture

When a packet capture exists, compare addresses and ports with the recovered rows. Agreement supports that the connection carried traffic during the capture window. A memory connection with no traffic in the capture may have occurred outside the window or used an interface not captured. Record the capture window and interface as part of the correlation.

## 5. Advanced: Namespaces, Encryption, and Scale

### 5.1 Network namespaces and containers

A containerized process may use a network namespace with addresses that differ from the host view. A tool that reports addresses without namespace context can mislead. Record namespace identifiers where available and compare with container configuration evidence. An address that appears private inside a namespace may map to a different host address through network address translation.

### 5.2 Encrypted traffic and memory

Encryption hides payload content but leaves addresses, ports, and timing visible. A memory connection to a known service over a encrypted transport may be legitimate or may be covert. Memory may also contain plaintext before encryption or keys in process memory, which links to [[Credential-Exposure-Risks-MF]]. Treat any key material as sensitive and handle it under case access controls.

### 5.3 Anti-forensic considerations

Malware can close a connection after use, leaving no live socket. It can also use a legitimate process's connection, making attribution harder. Scanning for freed structures may find remnants, but these are uncertain. Correlate with logs and packet captures to recover history that memory cannot show.

### 5.4 Automation and baselines

Fleet analysis compares external destinations against threat intelligence and clean baselines. Normalize addresses and ports and record confidence. Require analyst review because cloud services and content delivery networks produce many legitimate external connections. Store tool versions and hashes with outputs.

### 5.5 Research and validation

Network structures change with operating system versions. Validate recovery on a clean image with known connections. Keep symbol files. Test new plugins against a controlled lab before relying on them in casework. Community research on memory-only network artifacts is useful but must be verified.

## Worked Network Scenario

Consider an image with an established connection from a process whose role does not normally require external traffic. The case question is whether the connection is suspicious. The analyst treats the row as a snapshot and seeks independent context.

### Confirming the row

The analyst lists network objects with protocol, addresses, ports, state, and owning process, recording the plugin and symbol set. The flagged row's fields are checked for internal consistency. A state that conflicts with its addresses, or an owning identifier that does not exist in the process list, suggests a stale or freed structure. The analyst labels such a row as a candidate rather than a live connection.

### Attributing the owner

The owning process identifier is matched to the process list. The process name, parent chain, command line, modules, and executable regions are reviewed. A browser with an external connection is expected. A system utility with an external connection and an unbacked executable region is a lead. The analyst records each attribute separately with its source.

### Correlating externally

The address and port are compared with firewall logs, proxy logs, DNS records, and any packet capture from the same window. Agreement supports that the connection carried traffic during the capture period. A memory connection with no traffic in a capture may have occurred outside the window or on an unobserved interface. The capture window and interface are recorded.

### Considering namespaces

If the system uses network namespaces, the analyst records the namespace context. An address that appears private inside a namespace may map to a different host address through translation. An examiner who ignores namespace context can misattribute a connection. Where the tool cannot report namespace identifiers, this is stated as a limit.

### Reporting

The report gives the row as an observation with its tool and symbol source. Interpretation is limited to what the connection suggests, with alternatives such as update services and cloud clients listed. It does not claim that data was transferred or that a person initiated the connection. The acquisition method, image hash, and time basis are recorded.

## Common Errors and Misconceptions

- Treating a connection row as a history. It is a snapshot.
- Assuming an external address is malicious. Many legitimate services connect externally.
- Ignoring namespace context. Containerized views differ from host views.
- Assuming the owner identifier is still valid. Identifiers can be reused after exit.
- Treating a stale structure as live. Check consistency with the process list.
- Skipping symbol validation. Network structures differ across builds.

## Validation Notes

Validate network enumeration on a clean image with known connections. Test heuristics against legitimate external services. Keep symbol files and output hashes. A heuristic that flags a clean image is a screen, not a detection.

## Summary

Network structures in memory reveal sockets and connections at capture time with addresses, ports, state, and owning process. Recovery uses kernel structures cross-checked with handle tables. The rows are snapshots, so correlation with logs and packet captures is essential before drawing conclusions about history or intent. Treat external addresses as leads and state alternatives. The next note examines handles, which provide another route to network and file objects.

## References

- [Volatility 3 Documentation](https://volatility3.readthedocs.io/en/latest/) — Volatility Foundation. Accessed 2026-11-27.
- [The Art of Memory Forensics](https://www.wiley.com/en-us/The+Art+of+Memory+Forensics-p-9781118825098) — Ligh, Case, Levy, and Richard. Wiley. 2014. Accessed 2026-11-27.
- [Windows Internals, 7th Edition](https://learn.microsoft.com/en-us/sysinternals/resources/windows-internals) — Russinovich, Solomon, and Ionescu. Microsoft Press. 2017. Accessed 2026-11-27.
- [Linux man-pages: socket(7)](https://man7.org/linux/man-pages/man7/socket.7.html) — Linux man-pages project. Accessed 2026-11-27.
- [RFC 9293: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc9293) — Internet Engineering Task Force. 2022. Accessed 2026-11-27.
- [MITRE ATT&CK: Command and Control](https://attack.mitre.org/tactics/TA0011/) — MITRE. Accessed 2026-11-27.
