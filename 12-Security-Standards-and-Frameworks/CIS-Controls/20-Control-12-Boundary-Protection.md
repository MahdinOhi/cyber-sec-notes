---
title: CIS Control 12 — Network Infrastructure Management
module: Security Standards and Frameworks
category: CIS Controls
difficulty: Intermediate
tags:
  - cis-control-12
  - network-infrastructure
  - network-devices
  - segmentation
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://www.cisecurity.org/controls/cis-controls-list
  - https://www.cisecurity.org/controls/v8-1
---

# CIS Control 12: Network Infrastructure Management

> [!info]+ Key idea
>
> CIS Control 12 asks an organization to establish, implement, and actively manage network devices so attackers cannot exploit vulnerable network services and access points.

> [!note]+ Naming note
>
> The file name uses the earlier label "Boundary Protection." In v8.1, Control 12 is Network Infrastructure Management. Boundary and traffic defense topics are largely in Control 13, covered in [[21-Control-13-Data-Recovery]].

## Purpose and scope

The official description of Control 12 asks the organization to establish, implement, and actively manage network devices. The stated goal is to prevent attackers from exploiting vulnerable network services and access points.

Network devices include routers, switches, firewalls, wireless access points, and network management systems. These devices carry all traffic. A compromised router can redirect, inspect, or block communication without touching an endpoint.

Active management has the same meaning as in Control 1. It means tracking, reporting, and correcting. A device that is configured once and forgotten drifts into an unsafe state.

## Threat scenarios

1. A switch runs an old firmware version with a known flaw. An attacker takes over the device and redirects traffic.
2. A wireless access point uses default credentials. An attacker joins it and reaches the internal network.
3. A firewall rule allows all traffic between two segments. A compromised workstation reaches the server network.
4. A network device sends its configuration to a public backup service. The configuration contains shared secrets.
5. A shadow device is installed by a department. It bypasses the designed security boundary.

Control 12 addresses these through inventory, secure configuration, monitoring, and renewal.

## Technical requirements

The official safeguards group into themes. The table describes them in original words.

| Theme | Requirement in original words | Typical evidence |
|---|---|---|
| Establish | Maintain an inventory of network devices | Device register |
| Configure | Apply secure network device settings | Configuration export |
| Authenticate | Use strong authentication on devices | AAA configuration |
| Protect | Protect management interfaces | Management ACL |
| Update | Keep firmware current | Version report |
| Monitor | Monitor device health and changes | Alert records |
| Backup | Back up device configurations | Stored config with date |
| Renew | Replace or remediate unsupported devices | Lifecycle plan |

The official document has numeric identifiers. This note does not reproduce them.

### Device hardening themes

- Change default credentials before deployment.
- Disable unused ports and services.
- Restrict management access to a dedicated network.
- Use encrypted management protocols.
- Log configuration changes.
- Store configuration backups in a controlled location.
- Remove unsupported hardware from service.

```mermaid
flowchart TD
  A["Network device inventory"] --> B["Secure baseline"]
  B --> C["Deployment"]
  C --> D["Configuration backup"]
  D --> E["Change monitoring"]
  E --> F["Firmware review"]
  F --> G{"Unsupported or vulnerable?"}
  G -->|"yes"| H["Remediate or replace"]
  G -->|"no"| I["Continue monitoring"]
  H --> B
  I --> E
```

The diagram shows the lifecycle. Configuration backup and change monitoring prevent silent drift. Firmware review addresses aging hardware.

## Implementation steps

1. Inventory all network devices from Control 1.
2. Define a secure baseline per device type.
3. Restrict management access to a management network.
4. Replace default credentials with managed secrets.
5. Disable unused interfaces and services.
6. Enable logging and send logs to Control 8.
7. Back up configurations on a schedule.
8. Review firmware against vendor advisories.
9. Alert on configuration changes.
10. Plan replacement for end-of-life devices.

Step 3 gives the largest immediate benefit. Exposed management interfaces are a common initial access path.

## Tools

| Tool category | Example | Role |
|---|---|---|
| Discovery | Nmap, ARP scanning | Find network devices |
| Configuration backup | RANCID, Oxidized | Store device configs |
| Network management | Vendor platform | Monitor health |
| Authentication | RADIUS or TACACS+ | Centralize device logins |
| Firmware review | Vendor advisory feed | Track flaws |
| Segmentation | Firewalls and VLANs | Limit reachability |

## Linux implementation

The following Bash script probes a lab subnet for devices that answer ARP requests. Use it only on a network you own.

```bash
#!/usr/bin/env bash
# Enumerate responding hosts on an authorized lab subnet.
set -euo pipefail

SUBNET="${1:-192.0.2.0/24}"
command -v nmap >/dev/null 2>&1 || { printf 'nmap not installed\n'; exit 1; }

nmap -sn -n "$SUBNET" 2>/dev/null |
  awk '/Nmap scan report for/ {print $NF}'
```

Purpose. The script lists live hosts on a synthetic lab subnet. Prerequisites. A Linux lab host with `nmap`. Dependencies. `nmap`. Installation. Install with your package manager in the lab. Explanation. `nmap -sn` performs a ping scan without port scanning. `-n` disables reverse DNS. The `awk` pattern extracts the address from each report line. Execution. Run `./discover_lab.sh 192.0.2.0/24` on an authorized network. The address is from a documentation range. Expected output. One IP address per responding host. Error handling. The script exits with a message if nmap is missing. Security considerations. Scan only networks you own or are authorized to test. Scanning can disrupt fragile devices. Limitations. The scan misses hosts that block ICMP and ARP. It does not identify device type. Validation. Add a synthetic lab host and confirm it appears. Code status: NOT_TESTED.

## Windows implementation

PowerShell can list the local routing table and interfaces for a lab host.

```powershell
# Show local network configuration on a Windows lab host.
Get-NetIPConfiguration |
  Select-Object InterfaceAlias, IPv4Address, IPv4DefaultGateway |
  Format-Table -AutoSize
Get-NetRoute -DestinationPrefix '0.0.0.0/0' |
  Select-Object InterfaceIndex, NextHop, RouteMetric |
  Format-Table -AutoSize
```

Run with a normal account. Use the result to confirm the lab is on the expected segment. Do not use these commands to probe other networks.

## Cloud implementation

Cloud networks replace physical devices with virtual routers, security groups, and gateways. A synthetic network posture record follows.

```json
{
  "network": "synthetic-lab-vnet",
  "management_access": "restricted-subnet",
  "unused_ports": "disabled",
  "flow_logging": true,
  "gateway_logging": true,
  "owner": "lab-team"
}
```

Use real provider settings for production. Keep credentials out of the record.

## Verification and monitoring

Verification asks whether the device inventory matches the running network and whether management access is restricted. Test from an unauthorized segment. If you can reach a management interface, the design is weak.

Monitoring should alert on four events.

1. A configuration change.
2. A new device appears on the network.
3. Firmware is below the approved version.
4. Management login failures spike.

> [!warning]+ Configuration backups contain secrets
>
> Device configuration files may include hashed or plaintext secrets. Store them access-controlled and encrypt them at rest.

## Common mistakes

- Leaving management interfaces on user networks.
- Ignoring end-of-life network hardware.
- Backing up configurations without testing restore.
- Trusting a single discovery method.
- Forgetting cloud gateways and virtual appliances.

## Limitations

Control 12 manages the devices. It does not analyze the traffic that crosses them. That work belongs to Control 13. A perfectly managed router can still carry attacker traffic if no monitoring exists.

## Related controls

Control 1 supplies device inventory. Control 4 supplies configuration baselines. Control 8 collects device logs. Control 13 monitors traffic. Control 17 handles network incidents.

Read [[09-Control-01-Asset-Inventory]], [[16-Control-08-Audit-Log-Management]], [[21-Control-13-Data-Recovery]], and [[23-Control-15-Firewall-Configuration]] in this domain.

## Advanced network device operations

### Management plane protection

The management plane is the most sensitive part of a network device. It should be reachable only from a dedicated management network. Authentication should use a central service. Every login should be logged.

A synthetic management policy follows.

```text
management_network: 192.0.2.0/24
protocol: ssh-only
authentication: central-aaa
logging: central-syslog
change_window: lab-defined
```

The address is from a documentation range. Use real policy for production.

### Configuration backup and rollback

A device configuration should be stored after every approved change and on a schedule. The backup must be restorable. A team should test a rollback in a lab before relying on it during an incident.

Backups may contain secrets. Encrypt them at rest and restrict access. Device configuration files are a valuable target.

### Firmware lifecycle

Network devices age. A device out of support no longer receives fixes. Track the support date for each model. Plan replacement before expiry.

A firmware review should check vendor advisories and test new versions in a lab. Updating firmware without a rollback path can break the network.

### Segmentation design

Segmentation limits the damage of a compromise. A simple design separates users, servers, management, and backup networks. A more detailed design separates application tiers.

A rule set should be reviewed for shadowed rules and overly broad permits. A rule that allows any source to any destination on a common port should be justified or removed.

## References

- [The 18 CIS Critical Security Controls](https://www.cisecurity.org/controls/cis-controls-list) — Center for Internet Security. Accessed 2026-11-27.
- [CIS Controls Version 8.1](https://www.cisecurity.org/controls/v8-1) — Center for Internet Security. Accessed 2026-11-27.
- [Nmap Reference Guide](https://nmap.org/book/man.html) — Nmap Project. Accessed 2026-11-27.
- [Cisco network device hardening guidance](https://www.cisco.com/c/en/us/support/security/index.html) — Cisco. Accessed 2026-11-27.
- [Microsoft Get-NetIPConfiguration documentation](https://learn.microsoft.com/en-us/powershell/module/nettcpip/get-netipconfiguration) — Microsoft. Accessed 2026-11-27.
