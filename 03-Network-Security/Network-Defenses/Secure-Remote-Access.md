---
title: Secure Remote Access
aliases:
  - Remote Access Security
  - VPN and Bastion Access
tags:
  - network-security
  - vpn
  - remote-access
  - ssh
type: defense-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Secure Remote Access

> [!info]+ Key idea
>
> Secure remote access lets authorized users reach internal resources from untrusted networks without exposing those resources to the internet. It combines encrypted tunnels, strong authentication, least-privilege access, and logging.

## The remote access problem

A user at home or in a coffee shop needs to reach internal applications. Exposing those applications directly to the internet would make them targets for scanning and attack. The solution is a controlled gateway: the user first authenticates, then an encrypted tunnel carries traffic to an access point inside the network, where policy decides what the user may reach.

This note covers the defensive design of remote access. The secure protocol details of IPsec, WireGuard, and OpenVPN appear in the secure protocols section of this module; here we focus on how remote access fits into architecture and how it is implemented and verified. [[TLS]] is the encryption foundation for TLS-based VPNs.

## Common remote access models

- Remote access VPN: a client establishes an encrypted tunnel to a VPN concentrator and receives an internal address. All selected traffic goes through the tunnel.
- SSL/TLS VPN and identity-aware proxy: access is granted to specific applications rather than the whole network; this aligns with [[Zero-Trust-Network-Architecture]].
- Bastion host or jump server: a single hardened host is the only SSH entry point, from which administrators reach other systems.
- SSH port forwarding: tunnels a specific service through an SSH connection.

Each model has a different blast radius. A full-tunnel VPN that places the user on the internal network gives broad access; an application proxy gives narrow access. Least privilege favours the narrower options.

## Architecture of a secure remote access gateway

```mermaid
flowchart LR
    USER["Remote user<br/>untrusted network"]
    IDP["Identity provider<br/>MFA"]
    VPN["VPN / access gateway<br/>in DMZ"]
    FW["Internal firewall<br/>per-user policy"]
    APP["Internal application"]
    LOG["Logging and monitoring"]

    USER -->|"TLS tunnel + credentials"| VPN
    VPN -->|"verify MFA"| IDP
    IDP -->|"allow"| VPN
    VPN -->|"tunneled traffic"| FW
    FW -->|"only permitted resources"| APP
    VPN --> LOG
    FW --> LOG
```

The gateway sits in the DMZ, not on the internal LAN. It authenticates the user against an identity provider with multi-factor authentication (MFA), then passes traffic through an internal firewall that applies per-user or per-group policy. Logging at both points gives a complete record of who connected and what they reached.

## Design rules

1. Never expose internal services directly; expose only the gateway.
2. Require MFA. A password alone is not enough for remote administrative access.
3. Use current protocols: TLS 1.2 or 1.3, IPsec with strong ciphers, or WireGuard. Avoid deprecated PPTP and SSLv3.
4. Apply least privilege: grant access to specific resources, not the whole network.
5. Split tunneling by policy: full tunneling centralizes inspection, split tunneling reduces load but lets the client reach local networks.
6. Log authentication and session activity, and alert on anomalies such as impossible travel.
7. Provide a revocation path so a lost device or departed user can be cut off quickly.

## Practical implementation: SSH bastion with nftables

A lab bastion host is easy to build and demonstrates least privilege. The gateway has one interface facing the management network and one toward the server VLAN. It accepts SSH only from a trusted management subnet and forwards only SSH to one server.

```bash
# Purpose: harden a lab SSH bastion with nftables (Ubuntu 24.04, nftables 1.0.x)
sudo nft add table inet bastion
sudo nft add chain inet bastion input '{ type filter hook input priority 0; policy drop; }'
sudo nft add chain inet bastion forward '{ type filter hook forward priority 0; policy drop; }'
sudo nft add rule inet bastion input ct state established,related accept
sudo nft add rule inet bastion input iif lo accept
sudo nft add rule inet bastion input ip saddr 192.168.56.0/24 tcp dport 22 ct state new accept
sudo nft add rule inet bastion forward ct state established,related accept
sudo nft add rule inet bastion forward ip saddr 192.168.56.0/24 ip daddr 10.0.30.20 tcp dport 22 ct state new accept
```

Explanation: the input chain allows SSH only from the management subnet and drops all other traffic to the bastion itself. The forward chain permits SSH from management to one server and nothing else. Verify with `sudo nft list ruleset`, then test from a management host that SSH works and from another subnet that it fails.

> [!warning]+ Access-affecting rule set
>
> A default-drop input policy on the bastion will cut off your own SSH session if you are connected from outside the allowed subnet. Keep console access, snapshot the VM, and roll back with `sudo nft delete table inet bastion`. Always add your current source address before enabling the policy.

Harden the SSH service itself on the bastion: disable password authentication, use key-based or certificate authentication, and restrict which users may log in. The SSH configuration topic in System Security covers those settings in detail.

## Practical implementation: Windows Remote Desktop controls

Where RDP is required, restrict it at the host firewall and network level:

```powershell
# Purpose: allow RDP only from the management subnet (Windows Server 2022)
New-NetFirewallRule -DisplayName "Lab RDP from Mgmt" `
  -Direction Inbound -Protocol TCP -LocalPort 3389 `
  -RemoteAddress 192.168.56.0/24 -Action Allow
Get-NetFirewallRule -DisplayName "Lab RDP from Mgmt" | Select-Object DisplayName,Enabled,Action
```

Combine this with Network Level Authentication, account lockout policies, and MFA where possible. Rollback: `Remove-NetFirewallRule -DisplayName "Lab RDP from Mgmt"`. Never expose RDP directly to the internet.

## VPN considerations

When a full VPN is needed, the main choices are IPsec, TLS-based VPNs, and WireGuard. Key design points:

- Terminate the VPN in the DMZ, with a firewall between the VPN gateway and internal resources.
- Authenticate users with MFA and, ideally, device certificates.
- Give VPN clients addresses in a dedicated subnet so policy can distinguish them from local users.
- Enforce per-group access on the internal firewall; a contractor's VPN session should reach only their application.
- Set session timeouts and re-authentication intervals.

Because all remote traffic is encrypted, inspection must happen at an endpoint or after decryption at the gateway. Plan monitoring accordingly. [[Firewall-Logging]] explains what the gateway should record.

## Attack surface and mitigations

- Stolen credentials: MFA and certificates.
- Password guessing: rate limiting, lockout, and key-only SSH.
- Man-in-the-middle on untrusted Wi-Fi: strong TLS or IPsec with certificate validation.
- Compromised remote device: device posture checks and network segmentation.
- Overly broad VPN access: per-resource policy and microsegmentation.
- Orphaned accounts: regular access review and immediate revocation on departure.

## Failure scenarios

If the identity provider is unavailable, users cannot authenticate; decide whether cached sessions continue and document it. If the VPN gateway is compromised, the attacker has a foothold in the DMZ, so the internal firewall must still block access. If split tunneling is enabled, the client's local network may be at risk from a compromised remote host; consider endpoint controls.

## Verification checklist

1. Connect from an authorized lab client and confirm access only to permitted resources.
2. Attempt to reach a forbidden internal host and confirm the internal firewall blocks it.
3. Disconnect and confirm the session is terminated and logged.
4. Test from an unknown device and confirm authentication fails.
5. Confirm rollback restores normal access without leaving a broad allow rule behind.

## References

- [NIST SP 800-77 Rev. 1: Guide to IPsec VPNs](https://doi.org/10.6028/NIST.SP.800-77r1) — NIST, December 2020. Accessed 2026-11-23.
- [NIST SP 800-207: Zero Trust Architecture](https://doi.org/10.6028/NIST.SP.800-207) — NIST, August 2020. Accessed 2026-11-23.
- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — IETF, August 2018. Accessed 2026-11-23.
- [Microsoft Learn: New-NetFirewallRule](https://learn.microsoft.com/en-us/powershell/module/netsecurity/new-netfirewallrule) — Microsoft, current. Accessed 2026-11-23.
- [OpenSSH Manual: sshd_config](https://man.openbsd.org/sshd_config) — OpenBSD project, current. Accessed 2026-11-23.
- [nftables Wiki: Quick Start](https://wiki.nftables.org/wiki-nftables/index.php/Quick_start/nftables_examples) — nftables project, current. Accessed 2026-11-23.
