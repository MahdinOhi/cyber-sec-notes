---
title: Microsegmentation
aliases:
  - Workload Microsegmentation
  - Fine-Grained Segmentation
tags:
  - network-security
  - segmentation
  - zero-trust
  - virtualization
type: defense-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Microsegmentation

> [!info]+ Key idea
>
> Microsegmentation applies security policy to individual workloads or applications rather than to large network zones. It lets you allow a specific service to talk to a specific database and deny everything else, even when both run in the same subnet.

## From coarse zones to fine policy

Traditional segmentation, described in [[Internal-Network-Segmentation]], groups hosts into VLANs and subnets. That works when applications are stable and mapped to fixed address ranges. It struggles when applications are virtualized or containerized, because workloads move, scale, and share hosts. Two virtual machines on the same physical server but in different security roles may sit in the same VLAN, making network-based ACLs useless between them.

Microsegmentation solves this by moving enforcement closer to the workload. Policy is expressed in terms of identity (which application or service) rather than address, and it is enforced by a hypervisor, host agent, or distributed firewall at the virtual network interface. The result is that a compromised web server can be denied access to every other workload except the exact database it needs, regardless of IP subnet.

The concept is related to [[Zero-Trust-Network-Architecture]] because both assume the network location does not grant trust.

## Architecture of a microsegmented environment

```mermaid
flowchart TB
    APP["Policy controller<br/>defines intent"]
    HV1["Hypervisor host 1<br/>distributed firewall"]
    HV2["Hypervisor host 2<br/>distributed firewall"]
    WEB["Web VM<br/>app role: web"]
    API["API VM<br/>app role: api"]
    DB["Database VM<br/>app role: db"]
    UNKNOWN["Unknown workload<br/>no identity"]

    APP -->|"push policy"| HV1
    APP -->|"push policy"| HV2
    HV1 --- WEB
    HV1 --- API
    HV2 --- DB
    HV2 --- UNKNOWN
    WEB -->|"allowed: 443"| API
    API -->|"allowed: 5432"| DB
    WEB -.->|"denied: no path"| DB
    UNKNOWN -.->|"denied: no identity"| API
```

The controller holds the intended policy and pushes it to enforcement points on each host. Traffic between two virtual machines on the same physical host is filtered by the local hypervisor, so it never needs to reach a central firewall. The dotted lines show denied flows: the web role cannot reach the database directly, and an unknown workload has no permission at all.

## Enforcement models

There are three common ways to enforce microsegmentation.

- Hypervisor-based distributed firewall. Each virtual machine's virtual NIC has a firewall that follows it when it migrates. This is the classic approach in virtualized data centres.
- Host-agent-based. An agent on each server or container host enforces policy locally, which also works for physical servers and cloud instances.
- Network-based overlay. A fabric or software-defined network applies policy at virtual switches or gateways, centralizing enforcement without installing agents on every workload.

Each model has trade-offs. Hypervisor enforcement is efficient but only covers virtualized workloads. Agents cover everything but add software to every host. Overlays avoid host software but can become a bottleneck and a single point of policy failure.

## Policy model: identity instead of address

A microsegmentation policy usually has this structure:

- a workload identity or tag, such as `role=web`, `env=prod`, `app=shop`;
- a direction, such as inbound or outbound;
- a peer identity or group;
- a service, such as TCP 443;
- an action, allow or deny, plus logging.

For example: "allow workloads tagged `role=web` to connect to workloads tagged `role=api` on TCP 443; deny all other inbound to `role=api`." Because policy uses tags, moving a VM to a new IP does not require a rule change. This is a major operational advantage over static ACLs.

## Implementation example: host-level enforcement with nftables

On a Linux host you can approximate microsegmentation with nftables by tagging traffic using IP sets that represent roles. In a real platform these sets would be populated dynamically by the controller.

```bash
# Purpose: role-based allowlist on a lab workload (Ubuntu 24.04, nftables 1.0.x)
sudo nft add table inet microseg
sudo nft add set inet microseg web_peers '{ type ipv4_addr; elements = { 10.0.30.10, 10.0.30.11 }; }'
sudo nft add chain inet microseg input '{ type filter hook input priority 0; policy drop; }'
sudo nft add rule inet microseg input ct state established,related accept
sudo nft add rule inet microseg input iif lo accept
sudo nft add rule inet microseg input ip saddr @web_peers tcp dport 443 ct state new accept
```

This host accepts HTTPS only from the two members of `web_peers` and drops everything else. If a new web instance appears, the controller updates the set. Verify with `sudo nft list set inet microseg web_peers` and a test connection from a permitted and a non-permitted address.

> [!warning]+ Access-affecting rule set
>
> A default-drop input policy on a host will cut off SSH if you have not allowed it. Keep console or out-of-band access, snapshot the VM, and roll back with `sudo nft delete table inet microseg`. In a real microsegmentation platform, always create a management or break-glass policy before enabling enforcement.

## Implementation example: Windows host firewall

Windows Defender Firewall can express a similar host-level policy with PowerShell:

```powershell
# Purpose: allow one app role to reach local HTTPS only (Windows 11 23H2)
New-NetFirewallRule -DisplayName "Microseg Web Peers to 443" `
  -Direction Inbound -Protocol TCP -LocalPort 443 `
  -RemoteAddress 10.0.30.10,10.0.30.11 -Action Allow
Get-NetFirewallRule -DisplayName "Microseg Web Peers to 443" | Select-Object DisplayName,Enabled,Action
```

In a full microsegmentation product these addresses would be replaced by dynamic groups. The rollback is `Remove-NetFirewallRule -DisplayName "Microseg Web Peers to 443"`. Keep a separate management rule so you do not lose remote administration.

## Attack surface and containment

Microsegmentation is strongest against lateral movement and ransomware spread.

- A compromised web workload cannot scan the subnet, because only its specific API peers are reachable.
- Ransomware cannot encrypt shares on other workloads because the SMB flow is not in the policy.
- A new or rogue workload has no identity and therefore no permissions; it cannot participate.
- Administrative access is a separate policy, so compromising an application role does not grant management access.

Detection improves because every denied flow is logged with workload identity. A spike in denies from one workload is an early sign of compromise. This is level 5 detection engineering: using policy telemetry as an intrusion signal.

## Deployment strategy

A microsegmentation project should be incremental.

1. Discover: run in monitor-only mode to learn actual flows between workloads. Do not enforce yet.
2. Map: assign identities and tags to workloads based on role and environment.
3. Define intent: write allowlist policies for the flows that are genuinely required.
4. Simulate: test policies against recorded traffic to predict what would be blocked.
5. Enforce gradually: start with one application, keep a break-glass path, and monitor denies.
6. Iterate: refine rules as applications change.

Trying to enforce everything at once almost always breaks an application because some undocumented flow is missed. The monitor-first approach is the industry standard.

## Limitations and trade-offs

- Operational complexity is high. Policy must track application architecture, not just IP addresses.
- Visibility is essential; without good discovery you will block legitimate traffic.
- Not every workload can run an agent, and not every network supports an overlay.
- Encrypted traffic still hides application content, though identity-based policy reduces the need to inspect it.
- A compromised controller could push malicious policy, so the control plane needs strong authentication and auditing.

## Verification checklist

1. Confirm an allowed flow between two tagged workloads works.
2. Confirm a denied flow between the same workloads on a different port fails.
3. Migrate a workload to a different host or IP and confirm policy still applies.
4. Introduce an untagged workload in the lab and confirm it is isolated.
5. Review deny logs for unexpected blocked flows before moving to full enforcement.

## References

- [NIST SP 800-207: Zero Trust Architecture](https://doi.org/10.6028/NIST.SP.800-207) — NIST, August 2020. Accessed 2026-11-23.
- [NIST SP 800-41 Rev. 1: Guidelines on Firewalls and Firewall Policy](https://doi.org/10.6028/NIST.SP.800-41r1) — NIST, September 2009. Accessed 2026-11-23.
- [VMware: Micro-segmentation and the Software-Defined Data Center](https://www.vmware.com/content/dam/digitalmarketing/vmware/en/pdf/products/nsx/vmw-nsx-microsegmentation-wp.pdf) — VMware, whitepaper. Accessed 2026-11-23.
- [Cisco: Microsegmentation Solution Overview](https://www.cisco.com/c/en/us/products/security/microsegmentation/index.html) — Cisco, current. Accessed 2026-11-23.
- [nftables Wiki: Sets](https://wiki.nftables.org/wiki-nftables/index.php/Sets) — nftables project, current. Accessed 2026-11-23.
- [Microsoft Learn: New-NetFirewallRule](https://learn.microsoft.com/en-us/powershell/module/netsecurity/new-netfirewallrule) — Microsoft, current. Accessed 2026-11-23.
