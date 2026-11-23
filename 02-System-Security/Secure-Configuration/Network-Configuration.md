---
title: Network Configuration
aliases:
  - Host Network Security Configuration
  - sysctl Network Settings
tags:
  - system-security
  - secure-configuration
  - networking
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Network Configuration

> [!info]+ Key idea
>
> Host network configuration controls how a machine communicates: which interfaces are active, which kernel network features are enabled, how the host responds to routing information, and which profile governs firewall behaviour. Hardening it removes opportunities for spoofing, redirection, and unintended exposure.

## Version assumptions

Assume Ubuntu 24.04 LTS with a 6.x kernel, `systemd-networkd` or Netplan, and sysctl, or Windows Server 2022 with PowerShell 7.4. sysctl names are stable, but defaults and which values are safe depend on the host's role. Check with `sysctl -a`, `ip -br addr`, and `Get-NetIPConfiguration`.

> [!warning]+ Options differ by version and role
>
> A router or firewall host legitimately needs `ip_forward=1`, which is a hardening target for an ordinary server. Never copy network sysctls from a template without deciding the host's role. Firewall rules are covered in [[Firewall-Rules]] and depend on correct interface configuration.

## What host network configuration covers

Three areas matter for security:

1. Kernel network parameters via sysctl, which govern routing, spoofing protection, and TCP behavior.
2. Interface configuration, which decides addresses, default routes, and whether interfaces are up.
3. Windows network profiles, which select a firewall posture based on where the host believes it is.

The diagram shows how these feed the host's network posture.

```mermaid
flowchart TD
    I["Interface configuration: address, route, up/down"] --> N["Host networking"]
    S["sysctl parameters: forwarding, rp_filter, redirects"] --> N
    W["Windows network profile: Domain, Private, Public"] --> F["Firewall profile applied"]
    N --> F
    F --> P["Effective network exposure"]
    W --> P
```

The important detail is that interface configuration and firewall profile interact. A Public profile on a server that should be internal will block needed traffic, while a Private profile on a laptop on public Wi-Fi may expose file sharing. Verify both.

## Linux: sysctl network hardening

INSECURE example, a host that forwards traffic and trusts routing information from the network:

```text
# Insecure /etc/sysctl.d/99-lab.conf
net.ipv4.ip_forward = 1
net.ipv4.conf.all.accept_redirects = 1
net.ipv4.conf.all.send_redirects = 1
net.ipv4.conf.all.accept_source_route = 1
net.ipv4.conf.all.rp_filter = 0
```

SECURE replacement:

```text
# Secure /etc/sysctl.d/99-lab-security.conf
net.ipv4.ip_forward = 0
net.ipv4.conf.all.accept_redirects = 0
net.ipv4.conf.all.send_redirects = 0
net.ipv4.conf.all.secure_redirects = 0
net.ipv4.conf.all.accept_source_route = 0
net.ipv4.conf.default.accept_source_route = 0
net.ipv4.conf.all.rp_filter = 1
net.ipv4.conf.default.rp_filter = 1
net.ipv4.tcp_syncookies = 1
net.ipv4.conf.all.log_martians = 1
net.ipv6.conf.all.accept_ra = 0
net.ipv6.conf.all.accept_source_route = 0
```

What changed and why:

- `ip_forward=0` stops the host routing packets between interfaces unless it is deliberately a gateway.
- Disabled ICMP redirect acceptance prevents an attacker from injecting malicious routes.
- Disabled source routing blocks packets that specify their own route, which can bypass filters.
- `rp_filter=1` enables reverse-path forwarding checks, dropping packets with forged source addresses.
- `tcp_syncookies` resists SYN flood attacks; `log_martians` records impossible addresses.
- Disabling IPv6 router advertisements stops an attacker on the local link from reconfiguring the host's IPv6 default route. Set this to 1 if IPv6 SLAAC is required.

Apply and verify:

```bash
sudo sysctl --system
sysctl net.ipv4.ip_forward net.ipv4.conf.all.rp_filter net.ipv6.conf.all.accept_ra
```

Expected result: 0, 1, and 0. Common error: a later file in `/etc/sysctl.d/` overriding these values; `sysctl --system` processes files in order and the last value wins. Use a high sort number and verify effective values.

> [!note+] Host role matters
>
> If the host is a VPN gateway, container host, or router, `ip_forward=1` is correct. In that case keep the anti-spoofing settings such as `rp_filter` even more carefully, and document why forwarding is enabled.

## Linux: interface configuration

On Ubuntu 24.04, Netplan commonly generates configuration for `systemd-networkd`. A static lab address on a host-only network looks like this.

INSECURE example, DHCP on an interface that should be static and no default route control:

```yaml
# Insecure netplan fragment: dynamic address on a lab server
network:
  version: 2
  ethernets:
    enp0s8:
      dhcp4: true
```

SECURE replacement:

```yaml
# Secure netplan fragment for a lab host on an internal network
network:
  version: 2
  ethernets:
    enp0s8:
      dhcp4: false
      addresses: [192.168.56.10/24]
      routes:
        - to: default
          via: 192.168.56.1
      nameservers:
        addresses: [192.168.56.1]
```

What changed and why:

- `dhcp4: false` makes the address predictable and prevents a rogue DHCP server from changing the host's address, gateway, or DNS.
- A static address and explicit route make the host's network position deterministic and reviewable.
- A known DNS server avoids silent redirection of name resolution. [[DNS-Configuration-Security]] covers resolver security in detail.

Apply with `sudo netplan try`, which offers a rollback if connectivity is lost, then `sudo netplan apply`. Verify with `ip -br addr`, `ip route`, and `resolvectl status`. Common error: applying a static address that conflicts with another host, or losing connectivity because the gateway is wrong; `netplan try` limits the damage.

> [!warning+] Network changes can disconnect you
>
> Use `netplan try` and keep an existing session open. On a remote host, have console access available. A wrong address or route can make the machine unreachable.

## Windows: network profiles

Windows assigns each network connection to one of three profiles.

- Domain: the machine is authenticated to a domain; this is normally the least restrictive profile.
- Private: a trusted network such as home or work; file and printer sharing may be allowed.
- Public: an untrusted network such as a café; sharing is disabled and firewall rules are stricter.

INSECURE example, a server interface classified as Public or an unknown network left unrestricted:

```powershell
# Inspect current profile for each interface
Get-NetConnectionProfile | Select-Object InterfaceAlias, NetworkCategory
```

SECURE replacement, setting a trusted lab interface to Private and confirming the firewall is enabled:

```powershell
# Set a known lab interface to Private and verify
Set-NetConnectionProfile -InterfaceAlias 'Ethernet' -NetworkCategory Private
Get-NetConnectionProfile | Select-Object InterfaceAlias, NetworkCategory
Get-NetFirewallProfile | Select-Object Name, Enabled, DefaultInboundAction
```

What changed and why:

- Setting the correct profile ensures the intended firewall rules apply. A Public profile on a server blocks inbound management traffic; a Private profile on an untrusted network may expose sharing.
- The verification commands show the resulting category and the per-profile firewall state.

Required privileges: administrator. Expected result: the interface shows `Private` and the firewall profile is enabled with a block default for inbound. Common error: a network being detected as Public because the domain controller was unreachable at boot; recheck after connectivity is restored.

## IPv6 considerations

Do not disable IPv6 globally without a reason; modern Windows and Linux features depend on it. Instead, secure it explicitly: disable router advertisements where static addressing is used, use `rp_filter` equivalent protections, and configure firewall rules for both address families. A common mistake is hardening IPv4 while leaving IPv6 unfiltered.

## Detection and monitoring

Network configuration changes should be rare and logged. On Linux, monitor Netplan or networkd file changes with file-integrity tools and audit `sysctl` writes. On Windows, event IDs connected to network profile changes and firewall rule changes are useful. Unexpected interface changes, new default routes, or a profile switching to Private on an untrusted network are signals to investigate.

## Summary

Host network configuration covers sysctl parameters, interface addressing and routes, and Windows network profiles. Secure Linux values disable forwarding on ordinary hosts, reject redirects and source routing, enable reverse-path filtering, and ignore IPv6 router advertisements where static addressing is used. Interfaces should use deterministic configuration, applied with a rollback-capable command such as `netplan try`. Windows profiles select the firewall posture, so the correct category must be verified. Host role always determines which values are appropriate.

## References

- [Linux kernel documentation — sysctl networking](https://www.kernel.org/doc/html/latest/admin-guide/sysctl/net.html) — Linux Kernel Organization, current. Accessed 2026-11-23.
- [Netplan documentation](https://netplan.io/reference/) — Canonical, current. Accessed 2026-11-23.
- [Microsoft Learn — Set-NetConnectionProfile](https://learn.microsoft.com/en-us/powershell/module/netconnection/set-netconnectionprofile) — Microsoft, current. Accessed 2026-11-23.
- [Microsoft Learn — Windows Firewall profiles](https://learn.microsoft.com/en-us/windows/security/operating-system-security/network-security/windows-firewall/) — Microsoft, current. Accessed 2026-11-23.
- [NIST SP 800-53 Rev. 5 — System and Communications Protection](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST, 2020, updated 2022. Accessed 2026-11-23.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security, current. Accessed 2026-11-23.
