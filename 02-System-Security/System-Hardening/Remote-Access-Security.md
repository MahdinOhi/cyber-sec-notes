---
title: Remote Access Security
aliases:
  - Secure Remote Access
  - VPN and RDP Security
  - Jump Hosts and Bastions
tags:
  - system-security
  - hardening
  - remote-access
  - vpn
  - authentication
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Remote Access Security

> [!info]+ Key idea
>
> Remote access extends a host's attack surface beyond its physical location. The safe pattern is to expose as little as possible: place remote services behind a VPN or a jump host, require multi-factor authentication, restrict who and what can connect, and log every session. Direct exposure of RDP or SSH to untrusted networks should be the exception, not the default.

## Why remote access is a special risk

Normal authentication assumes something about the person or the place asking. Remote access removes physical presence, so the system must rely entirely on credentials and network controls. That creates three problems:

- Remote services are discoverable by anyone who can reach the network, including attackers who have compromised another host on the same segment.
- A stolen credential can be used from anywhere, often without triggering any physical or social alarm.
- Remote access bypasses internal segmentation if it lands directly on a sensitive host.

The goal is to make remote access a deliberate, authenticated, logged path rather than an always-open door. This connects directly to the exposure decisions in [[Attack-Surface-Reduction]] and [[Network-Service-Hardening]].

> [!warning]+ Remote access changes can disconnect administrators
>
> Restricting RDP or SSH, enabling MFA, or moving a service behind a VPN can cut your own access. Keep console or out-of-band access, test from a second account and a second machine, take a snapshot, and write a rollback before changing policy. Use an isolated lab on `192.168.56.0/24` with dummy credentials such as `labuser` / `P@ssw0rd-Lab-Only`.

## Patterns for safe remote access

Four patterns appear repeatedly, from strongest exposure control to weakest:

1. VPN first, then normal internal access. The remote user authenticates to a VPN with MFA and receives an address on a restricted network; only then can they reach internal SSH or RDP. The remote desktop or shell service never faces the internet.
2. Jump host or bastion. A single hardened host is the only permitted entry point. Users authenticate there with MFA and then connect onward to internal hosts. All access is concentrated, which makes monitoring and control easier.
3. SSH gateway with key-based access and port forwarding restrictions. A variant of the jump host for Linux environments, using `ProxyJump` or a dedicated gateway account.
4. Direct exposure of the service with strong authentication and source restrictions. Acceptable only when the first three are impossible, and even then it should be limited to known source addresses with MFA and rate limiting.

The pattern choice is a baseline decision recorded in [[Secure-System-Baselines]] and tailored to the host's role with the methodology in [[Hardening-Methodology]].

```mermaid
flowchart LR
    U["Remote user"] --> MFA{"MFA to VPN or gateway"}
    MFA -->|Fail| X["No network access"]
    MFA -->|Pass| V["VPN or jump host with restricted network"]
    V --> ACL{"Allowed to target?"}
    ACL -->|No| Y["Blocked and logged"]
    ACL -->|Yes| T["Target host: SSH / RDP"]
    T --> L["Session logging and audit records"]
```

The diagram shows why the gateway pattern is powerful: a single authentication and authorisation point controls access to many hosts, and it produces a single place to collect logs. It is also a single point of failure, so availability and patching need attention; see [[Patch-Lifecycle]].

## VPN basics

A VPN (virtual private network) creates an encrypted tunnel over an untrusted network and gives the client an address on a private network. The important hardening decisions are:

- Use a modern protocol and strong cryptography, and keep the VPN software patched.
- Require MFA for VPN login rather than password alone.
- Restrict which internal subnets a VPN client can reach, based on the user's role.
- Use split tunnelling deliberately: full tunnelling sends all traffic through the VPN and gives better control, while split tunnelling reduces bandwidth but can let a compromised client bypass controls.
- Log connections with user, source address, time, and assigned address.

Checking VPN reachability in a lab is done from the client with `ping` and a service connection, but the configuration itself belongs to the network domain rather than this module. Mentioned here as path text, network-side VPN design will live in `03-Network-Security/`.

## SSH gateways and jump hosts

A jump host is a hardened Linux server with two network interfaces or firewall rules that allow it to reach internal hosts. Users log in there with keys and MFA, then connect onward.

OpenSSH supports this directly through `ProxyJump`:

```bash
# Purpose: connect to an internal host through a jump host.
# Syntax: ssh -J JUMP_USER@JUMP_HOST TARGET_USER@TARGET_HOST
ssh -J labuser@192.168.56.10 labuser@10.0.0.20

# Equivalent configuration in ~/.ssh/config (client side):
# Host internal-lab
#     HostName 10.0.0.20
#     User labuser
#     ProxyJump labuser@192.168.56.10
#     IdentityFile ~/.ssh/lab_ed25519
```

The jump host itself must be hardened according to [[SSH-Hardening]], with key authentication, no root login, restricted users, fail2ban, and detailed logging. Restrict forwarding on accounts that do not need it, because an unrestricted account can turn the jump host into a general proxy.

Verification: connect through the gateway, confirm the target sees the gateway's source address, and confirm direct connections to the target from outside are blocked by firewall rules. The firewall side is covered in [[Firewall-Configuration]].

## RDP security on Windows

RDP (Remote Desktop Protocol) provides a graphical remote session. A default-enabled RDP listener is a high-value target, so the following controls matter:

- Do not expose RDP directly to untrusted networks. Put it behind a VPN or gateway.
- Require Network Level Authentication, which authenticates the user before a full session is created.
- Restrict access to a dedicated group, not all administrators.
- Enable account lockout policy so repeated guessing is ineffective; see Module 3's [[Account-Lockout-Policies]].
- Limit sessions and disconnect idle ones.
- Keep the host patched, because RDP has had serious remotely exploitable vulnerabilities in the past.

Inspect and configure RDP settings with PowerShell and Local Security Policy:

```powershell
# Purpose: read Remote Desktop configuration from the registry.
# Privileges: none to read; administrator to change.
Get-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' |
    Select-Object fDenyTSConnections

Get-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server\WinStations\RDP-Tcp' |
    Select-Object UserAuthentication, PortNumber
```

`fDenyTSConnections = 1` means Remote Desktop is disabled; `UserAuthentication = 1` means Network Level Authentication is required. Possible errors: values may not reflect Group Policy until `gpupdate /force` is run. Verification: test a connection from an allowed account and confirm a denied account cannot connect.

To restrict RDP at the firewall to a lab management subnet:

```powershell
# WARNING: confirm your management source before applying. Run elevated.
New-NetFirewallRule -DisplayName 'Lab RDP from management' `
    -Direction Inbound -Action Allow -Protocol TCP -LocalPort 3389 `
    -RemoteAddress 192.168.56.0/24 -Profile Domain
```

`New-NetFirewallRule` and its flags are explained in [[Firewall-Configuration]]. Minimising the remote service footprint overall is the subject of [[Unnecessary-Services]].

## Multi-factor authentication

MFA requires two or more factors from different categories: something you know (password or PIN), something you have (a hardware token, phone, or certificate), and something you are (biometrics). The point is that stealing one factor is not enough.

For remote access:

- Prefer phishing-resistant methods such as FIDO2 security keys or certificate-based authentication over SMS codes, which can be intercepted or socially engineered.
- Apply MFA to the VPN or gateway, so all downstream access inherits the protection.
- Exempt service accounts from interactive MFA only where absolutely necessary, and replace them with managed service identities where possible.
- Maintain break-glass accounts with a separate, tightly controlled enrolment process so an MFA outage does not block all administration.

On Linux, PAM (Pluggable Authentication Modules) integrates MFA into SSH and local login; the configuration belongs to Module 3's [[Authentication-Configuration]]. On Windows, MFA is usually provided through Entra ID or a third-party provider integrated with Remote Desktop and VPN.

## Logging and session accountability

Remote access must be logged at three places:

- The gateway or VPN, recording who connected, from where, and when.
- The target host, recording authentication and session activity through `journalctl`, audit rules, or Windows Event Viewer; see [[Logging-and-Auditing]].
- The application or privileged tool, recording what the user did, for example sudo logs on Linux.

Log forwarding is important because an attacker with remote access may try to clear local logs. Reliable time from [[Time-Synchronization]] is what makes these records correlatable.

## Exposure reduction checklist

- Remove unused remote services entirely, following [[Unnecessary-Services]].
- Place required services behind a VPN or jump host.
- Restrict source addresses in the host firewall.
- Use MFA at the first authentication point.
- Use individual accounts, never shared remote accounts.
- Disable direct root or built-in Administrator remote login.
- Apply rate limiting such as fail2ban where applicable.
- Log and alert on new remote sessions and on failed attempts.
- Review access lists quarterly and remove dormant accounts and keys.

> [!tip]+ Treat the jump host as a critical asset
>
> A jump host sees credentials for many systems. Give it its own strict baseline, patch it first, monitor it most heavily, and never allow general web browsing or email from it. A compromised bastion is a shortcut to the entire internal network.

## Security analysis and trade-offs

The main trade-off is convenience. A VPN or jump host adds a step, requires availability, and can become a bottleneck. Direct exposure is simpler but dramatically increases the chance of credential attacks. Most organisations accept the friction for all administrative access and reserve direct exposure for tightly scoped lab or vendor scenarios with an expiry date.

Attackers exploit remote access in predictable ways: scanning for exposed RDP or SSH, guessing credentials, using leaked keys, exploiting VPN flaws, and targeting the jump host itself. Each pattern has a corresponding control in this note. Common mistakes include allowing a whole address range because a single address was inconvenient, leaving MFA disabled for a privileged account, and forgetting that a firewall rule for the old jump host remains after it is replaced.

## Advanced considerations

Modern approaches replace standing remote access with just-in-time access: a user requests elevation for a defined period, approval is recorded, and access expires automatically. Certificate-based SSH access with short-lived certificates removes long-lived keys from hosts. Both approaches reduce the window in which a stolen credential is useful. They build on the access-control foundations in [[Privilege-Reduction]] and [[User-Account-Hardening]].

## Summary

Remote access should be concentrated through a VPN or jump host, protected by MFA, restricted by source address and account, and logged at every layer. Keep RDP behind a VPN with Network Level Authentication, use SSH jump hosts with key-based access, and avoid direct exposure of management services. Always preserve an independent administrative path before changing remote access policy.

## References

- [NIST SP 800-113: Guide to SSL VPNs](https://doi.org/10.6028/NIST.SP.800-113) — NIST, 2008. Accessed 2026-11-23.
- [NIST SP 800-63B: Digital Identity Guidelines — Authentication and Authenticator Management](https://doi.org/10.6028/NIST.SP.800-63b) — NIST, 2017, updated 2020. Accessed 2026-11-23.
- [Remote Desktop Protocol Security (Microsoft Learn)](https://learn.microsoft.com/en-us/windows-server/remote/remote-desktop-services/rds-security) — Microsoft Learn, current. Accessed 2026-11-23.
- [Configure Network Level Authentication for RDP](https://learn.microsoft.com/en-us/windows-server/remote/remote-desktop-services/configure-rdp-network-level-authentication) — Microsoft Learn, current. Accessed 2026-11-23.
- [OpenSSH ProxyJump documentation](https://man.openbsd.org/ssh_config.5#ProxyJump) — OpenBSD, current. Accessed 2026-11-23.
- [NIST SP 800-46 Rev. 2: Guide to Enterprise Telework, Remote Access, and Bring Your Own Device Security](https://doi.org/10.6028/NIST.SP.800-46r2) — NIST, 2019. Accessed 2026-11-23.
