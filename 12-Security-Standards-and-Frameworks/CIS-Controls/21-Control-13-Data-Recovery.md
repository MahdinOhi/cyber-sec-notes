---
title: CIS Control 13 — Network Monitoring and Defense
module: Security Standards and Frameworks
category: CIS Controls
difficulty: Intermediate
tags:
  - cis-control-13
  - network-monitoring
  - ids
  - traffic-analysis
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://www.cisecurity.org/controls/cis-controls-list
  - https://www.cisecurity.org/controls/v8-1
---

# CIS Control 13: Network Monitoring and Defense

> [!info]+ Key idea
>
> CIS Control 13 asks an organization to operate processes and tooling for comprehensive network monitoring and defense across the network infrastructure and user base.

> [!note]+ Naming note
>
> The file name uses the earlier label "Data Recovery." In v8.1, Control 13 is Network Monitoring and Defense. Data Recovery is official Control 11 and is covered in [[19-Control-11-Secure-Configuration]].

## Purpose and scope

The official description of Control 13 asks the organization to operate processes and tooling to establish and maintain comprehensive network monitoring and defense against security threats across the enterprise network infrastructure and user base.

The Control covers traffic, not just devices. Control 12 manages the devices. Control 13 observes what passes through them. It includes intrusion detection, flow analysis, DNS monitoring, and blocks against malicious destinations.

The user base is explicitly in scope. A laptop on a home network still produces traffic through corporate services. Cloud workloads produce traffic that never touches a physical switch. A modern monitoring program covers all of these.

## Threat scenarios

1. An attacker moves laterally from one workstation to a server. No internal traffic monitoring exists, so the connection is invisible.
2. Malware contacts a command-and-control domain. DNS logs are not collected, so the beacon goes unnoticed.
3. A user uploads data to an unapproved service. Outbound traffic is not inspected.
4. A compromised cloud instance scans internal APIs. On-premises sensors see nothing.
5. An intrusion detection alert fires, but nobody investigates it.

Control 13 addresses these paths through visibility and response.

## Monitoring layers

| Layer | Signal | Example use |
|---|---|---|
| Perimeter | Traffic entering and leaving | Detect scans and exploit attempts |
| Internal | Traffic between segments | Detect lateral movement |
| DNS | Name resolution requests | Find malicious domains |
| Endpoint | Process and socket events | Correlate traffic to a process |
| Cloud | Flow logs and control plane | Cover virtual networks |
| Web | Proxy and browser telemetry | Detect data exfiltration |

A mature program covers several layers. A single perimeter sensor misses internal movement.

```mermaid
flowchart TD
  A["Traffic sources"] --> B["Sensors and flow logs"]
  B --> C["Normalize and correlate"]
  C --> D["Detection rules"]
  D --> E["Alert queue"]
  E --> F["Triage"]
  F --> G{"True positive?"}
  G -->|"yes"| H["Contain and escalate"]
  G -->|"no"| I["Tune rule"]
  H --> J["Incident process"]
  I --> D
```

The loop from tuning back to rules is essential. Untuned rules create alert fatigue. Analysts then ignore the queue.

## Technical requirements

The official safeguards group into themes. The table describes them in original words.

| Theme | Requirement in original words | Typical evidence |
|---|---|---|
| Establish | Deploy network monitoring tools | Architecture document |
| Collect | Gather network and DNS telemetry | Sensor coverage report |
| Detect | Use detection rules and signatures | Rule export |
| Alert | Notify analysts on key events | Alert sample |
| Block | Block malicious destinations | Block list configuration |
| Protect | Secure monitoring infrastructure | Access control on sensors |
| Review | Tune and maintain rules | Change log |
| Cover | Include cloud and remote assets | Coverage matrix |

The official document supplies numeric identifiers. This note does not reproduce them.

### Detection approaches

- Signature detection matches known malicious patterns.
- Anomaly detection looks for deviations from a learned baseline.
- Behavior detection looks for sequences of actions typical of attacks.
- Threat intelligence detection uses known bad domains, addresses, and hashes.

Each approach has weaknesses. Signatures miss new threats. Anomaly detection produces false positives. Behavior detection needs context. Threat intelligence decays quickly.

## Implementation steps

1. Define monitoring use cases based on threat scenarios.
2. Map traffic sources from the asset inventory.
3. Place sensors at perimeter, internal, and cloud boundaries.
4. Enable DNS and flow logging.
5. Build a small set of high-value detections.
6. Connect alerts to the review process from Control 8.
7. Define containment actions and authority.
8. Tune rules with feedback from analysts.
9. Test detections with safe synthetic traffic.
10. Report coverage monthly.

Step 3 requires design. A sensor on the internet link will not see traffic between two internal hosts.

## Tools

| Tool category | Example | Role |
|---|---|---|
| Intrusion detection | Suricata, Snort | Signature and rule detection |
| Network security monitoring | Zeek | Connection and protocol logs |
| Flow analysis | NetFlow collectors | Traffic volume and direction |
| DNS logging | Resolver logs | Name resolution visibility |
| Packet capture | tcpdump, Wireshark | Deep investigation |
| Cloud flow logs | Provider flow logs | Virtual network visibility |

## Linux implementation

The following Bash script captures a small number of packets on a lab interface for investigation. Use it only on an authorized network and store the capture securely.

```bash
#!/usr/bin/env bash
# Capture a short packet sample on an authorized lab interface.
set -euo pipefail

IFACE="${1:-lo}"
COUNT="${2:-20}"
OUT="${3:-/tmp/lab_capture.pcap}"

command -v tcpdump >/dev/null 2>&1 || { printf 'tcpdump not installed\n'; exit 1; }
tcpdump -i "$IFACE" -c "$COUNT" -n -w "$OUT" 2>/dev/null
printf 'wrote %s\n' "$OUT"
```

Purpose. The script collects a small packet sample for training. Prerequisites. A Linux lab host with `tcpdump` and rights to capture. Dependencies. `tcpdump`. Installation. Install with your package manager in the lab. Explanation. `-i` selects the interface. `-c` limits the packet count. `-n` avoids name resolution. `-w` writes a pcap file. Execution. Run `sudo ./capture_lab.sh lo 20 /tmp/lab_capture.pcap`. Expected output. A `wrote` line. Error handling. The script exits if tcpdump is missing. Security considerations. Packet captures may contain sensitive data. Store them access-controlled and delete them after the exercise. Limitations. A short capture may miss sparse events. Validation. Open the pcap with Wireshark in the lab and confirm frames appear. Code status: NOT_TESTED.

## Windows implementation

PowerShell can list active TCP connections on a lab host.

```powershell
# Show active TCP connections on a Windows lab host.
Get-NetTCPConnection -State Established |
  Select-Object LocalAddress, LocalPort, RemoteAddress, RemotePort, OwningProcess |
  Sort-Object RemoteAddress |
  Format-Table -AutoSize
```

Run with rights to query connections. Correlate `OwningProcess` with process names. The output is a snapshot, not continuous monitoring.

## Cloud implementation

Cloud monitoring uses flow logs and DNS query logs. A synthetic detection record follows.

```json
{
  "detection": "unusual_internal_scan",
  "scope": "synthetic-lab-vnet",
  "signal": "flow_log",
  "threshold": "100 connections per minute to distinct ports",
  "action": "alert",
  "owner": "lab-team"
}
```

Use real provider syntax in production. Keep credentials out of the record.

## Verification and monitoring

Verification uses safe synthetic traffic. Generate a known connection pattern in the lab and confirm an alert. Record the time from event to alert.

Monitoring health checks include the following.

1. Sensors reporting status.
2. Log volume within expected range.
3. Alert queue age.
4. Percentage of rules with recent tuning.

A drop in log volume may mean a sensor failed, not that traffic stopped.

> [!warning]+ Monitoring data is sensitive
>
> Network captures reveal users, destinations, and sometimes content. Restrict access and apply retention rules from Control 3.

## Common mistakes

- Monitoring only the perimeter.
- Ignoring cloud and remote traffic.
- Collecting logs without a review process.
- Never tuning detection rules.
- Having no defined authority to contain an incident.

## Limitations

Monitoring detects some attacks, not all. Encrypted traffic hides content. A quiet network is not proof of safety. Combine Control 13 with endpoint telemetry and vulnerability management.

## Related controls

Control 1 defines scope. Control 8 stores and reviews alerts. Control 12 manages devices. Control 16 reduces vulnerable applications. Control 17 handles response. Control 18 tests detection.

Read [[16-Control-08-Audit-Log-Management]], [[20-Control-12-Boundary-Protection]], [[22-Control-14-Incident-Response]], and [[26-Control-18-Security-Awareness-Training]] in this domain.

## Advanced network defense operations

### Sensor placement

Sensor placement determines visibility. A sensor at the internet edge sees external traffic. A sensor inside the network sees lateral movement. A sensor in the cloud sees virtual traffic. A single sensor cannot cover all three.

A practical design uses three tiers.

1. Perimeter sensors on inbound and outbound links.
2. Internal sensors on links between security zones.
3. Cloud flow logs and virtual sensors in virtual networks.

Remote workers connect through VPN or cloud access. Their traffic should pass a monitored point or report through endpoint telemetry.

### Detection engineering

Detection rules need a lifecycle. A rule is proposed, tested against synthetic events, deployed, tuned, and reviewed. Each rule should name the behavior it detects and the data source it uses.

A synthetic rule record follows.

```json
{
  "rule": "lateral_movement_port_scan",
  "data_source": "flow_log",
  "condition": "same_source_to_more_than_20_destinations_in_60s",
  "severity": "medium",
  "owner": "detection-team",
  "last_tuned": "2026-11-01"
}
```

Values are synthetic. Use real query syntax in production.

### Correlation

A single event is rarely conclusive. A failed login is common. A failed login followed by a successful login from a new location and a large download is suspicious. Correlation combines events into a story.

Correlation needs consistent identifiers. Hostname, user, and address fields should be normalized across sources. Without normalization, the same user appears as several people.

### Response authority

A detection is useful only if someone can act. Define who may isolate a host, block an address, or disable an account. Record the authority in the incident plan from Control 17.

### Measuring coverage

Useful metrics include the following.

- Percentage of network segments with monitoring.
- Percentage of cloud accounts with flow logs.
- Median alert triage time.
- Number of rules tuned in the last quarter.
- Number of detections validated by exercise.

A high alert count with low validation is a warning sign.

## References

- [The 18 CIS Critical Security Controls](https://www.cisecurity.org/controls/cis-controls-list) — Center for Internet Security. Accessed 2026-11-27.
- [CIS Controls Version 8.1](https://www.cisecurity.org/controls/v8-1) — Center for Internet Security. Accessed 2026-11-27.
- [Suricata documentation](https://docs.suricata.io/) — Suricata. Accessed 2026-11-27.
- [Zeek documentation](https://docs.zeek.org/) — Zeek. Accessed 2026-11-27.
- [tcpdump manual](https://www.tcpdump.org/manpages/tcpdump.1.html) — tcpdump. Accessed 2026-11-27.
- [Microsoft Get-NetTCPConnection documentation](https://learn.microsoft.com/en-us/powershell/module/nettcpip/get-nettcpconnection) — Microsoft. Accessed 2026-11-27.
