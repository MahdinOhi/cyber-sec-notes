---
title: Network Attack Surfaces
aliases:
  - Measuring Network Exposure
  - Reducing Network Attack Surface
tags:
  - network-security
  - fundamentals
  - attack-surface
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Network Attack Surfaces

> [!info]+ Key idea
>
> An attack surface is the sum of places where an adversary can interact with a system. For a network it includes reachable hosts, open ports, exposed protocols, management paths, and the trust relationships that let one host influence another.

## Definition and relationship to the host-side concept

The system security series defines the general idea in [[Attack-Surface]] and [[Attack-Surface-Reduction]]. On a network, the surface is not just a property of one machine but of the topology: which interfaces are reachable from which zones, which protocols are accepted, and which paths exist between zones. A host with three open ports has a small local surface; the same host in a flat network where every other host can reach those ports has a much larger network surface.

Three layers of surface are worth separating:

- Host surface: listening services, installed software, accounts, and applications on each device.
- Network surface: reachable addresses and ports, routing paths, tunnels, and wireless networks.
- Protocol surface: protocol features that are enabled and reachable, such as ICMP redirects, SNMP versions, or legacy TLS ciphers.

Reducing surface means removing what is not needed and constraining what remains. It is a design objective (what should be reachable) and an implementation task (what actually is reachable).

## A mental model: the reachable set

For a given adversary position, the reachable set is the collection of service endpoints the adversary can send packets to. It is determined by four things:

1. Addressing: does the adversary know or guess the destination?
2. Routing: is there a path from the adversary's position to the destination?
3. Policy: do ACLs, firewalls, or host rules permit the traffic?
4. Service state: is something actually listening on that port?

All four must be true for a direct attack. Removing any one of them shrinks the surface. Reconnaissance in Module 2 is largely the art of discovering this set; defensive scanning is the art of discovering it before an attacker does. A good mental check is to draw the set from each trust zone separately, because the surface seen by a guest Wi-Fi client is different from the surface seen by an administrator or an internet client.

## Measuring the host layer

On a Windows lab host, the following PowerShell command produces the local half of the inventory:

```powershell
Get-NetTCPConnection -State Listen |
    Select-Object LocalAddress, LocalPort, OwningProcess, State |
    Sort-Object LocalPort
```

Purpose: list sockets waiting for inbound connections. `LocalAddress` of `0.0.0.0` or `::` means all interfaces; `127.0.0.1` or `::1` means loopback only. Privileges: a normal user can run it; mapping process IDs to names may need elevation. Expected output is a table sorted by port. A common error is assuming that a listening socket is reachable remotely; it may be blocked by a host firewall or upstream device. Verify by attempting a connection from another lab host on `192.168.56.0/24` and comparing the result with the intended policy. No state is changed.

On Linux, `ss -tulpen` gives the equivalent view. Both commands should be run on every host in a representative sample and compared with a documented service inventory. Unexpected listeners are findings.

## Measuring the network layer from a lab vantage point

An authorised scan of your own lab host can reveal the reachable set from a specific position. With Nmap 7.9x in an isolated network:

```bash
nmap -sS -sV -p- 192.168.56.20
```

Purpose: enumerate TCP ports on a single lab host and detect service versions. Flags: `-sS` SYN scan (requires raw packet privileges on Linux), `-sV` version detection, `-p-` all 65535 TCP ports. Privileges: root or equivalent for SYN scanning; a normal user can run a connect scan with `-sT`. Expected output is an open/filtered/closed port table with service guesses. A common error is interpreting `filtered` as safe; it means a device dropped the probe, which can change with a rule update.

> [!warning+] Authorised scanning only
>
> Scan only addresses you own in an isolated lab. Do not scan public IP ranges, provider networks, or nearby wireless networks. Take a snapshot before scanning, keep the scan rate low, and have a rollback plan if a device becomes unstable. Scanning can trigger intrusion detection and can disrupt fragile services.

Defensive verification compares the scan result with the intended service list. Any port that is open but not approved is surface to remove. Any port that is approved but unreachable from an authorised zone is an availability problem to fix. [[Network-Security-Assessment]] develops the reporting format.

## Measuring the protocol layer

Some surface is not a port at all. Examples include ICMP redirects, IPv6 router advertisements, gratuitous ARP acceptance, SNMP community strings, and legacy TLS versions. These are protocol features that a host or device will act on. They can be measured by configuration review and by sending controlled probes in the lab.

A useful table for a lab inventory:

| Surface type | Example | Discovery method | Reduction method |
|---|---|---|---|
| Host listener | SSH on port 22 | `Get-NetTCPConnection`, `ss` | Disable service, bind to loopback, host firewall |
| Network reachability | Port 22 from guest VLAN | Authorised Nmap scan from that VLAN | Inter-VLAN ACL |
| Management path | HTTP admin page on data VLAN | Config review, scan from user VLAN | Dedicated management VLAN, HTTPS, source restriction |
| Protocol feature | ICMP redirect accepted | Sysctl/config review, controlled probe | Disable redirects, filter at firewall |
| Legacy crypto | TLS 1.0 enabled | TLS scanner in lab | Disable old versions, modern cipher suites |
| Wireless | Open guest SSID | Own AP inspection | WPA3 or WPA2, client isolation, guest VLAN |

## Reducing surface: the four levers

1. Remove: uninstall unused software, disable unused services and ports, delete stale firewall rules.
2. Restrict: limit which source zones may reach a service, bind services to specific addresses, use dedicated management interfaces.
3. Authenticate: require strong identity before access, so that reachability alone is insufficient.
4. Observe: monitor what remains, because surface reduction is never perfect.

The first lever is the most powerful and the most neglected. A service that does not exist cannot be exploited. [[Network-Vulnerabilities]] explains why unused defaults are dangerous; [[Network-Security-Controls]] explains the preventive and detective mix.

## Small office example

Baseline: one router, one switch, one AP, a NAS, twelve workstations. Initial state: all devices in one VLAN, NAS web management reachable from any workstation, SSH on the router allowed from any internal address, guest Wi-Fi bridged into the same VLAN.

Surface reduction steps: split into staff, guest, and management VLANs; move NAS management to the management VLAN; permit SSH to the router only from one admin workstation; disable the NAS HTTP interface in favour of HTTPS; set the guest SSID to VLAN 20 with client isolation. Measuring the result means a scan from a guest device should find only internet access, and a scan from a staff workstation should not find NAS management. The design (zones) and the implementation (rules) are then consistent.

## Enterprise example

A large enterprise has thousands of endpoints, hundreds of servers, multiple sites, and cloud workloads. Manual inventory fails at that scale. The reduction programme uses automated asset discovery (see [[Asset-Discovery]]), continuous scanning with credentials where appropriate ([[Authenticated-Scanning]]), configuration auditing ([[Network-Security-Assessment]]), and a change process that prevents new surface from being added silently ([[Network-Security-Policies]]).

Key structural reductions are: no direct management access from user zones; no flat server VLAN; no plain SNMP v1/v2c; no user-to-user traffic except through a policy point; no unauthenticated wireless; and egress filtering that limits destinations from server zones. Each reduction is written as a design statement and then verified with scans from the relevant vantage points. [[Microsegmentation]] in Module 3 is the fine-grained endpoint of this process.

## Surface, threats, and vulnerabilities together

The three concepts are often confused. A vulnerability is a weakness; a threat is a possible cause of harm; the attack surface is where they meet. Reducing surface does not remove a vulnerability (an unpatched service remains unpatched) but it can make the vulnerability unreachable from the adversary's position. That is why [[Network-Security-Architecture]] emphasises control placement: a patch might fix the bug, but segmentation can protect every host that cannot reach the bug.

> [!tip]+ Report wording
>
> Prefer "reachable from guest VLAN" over "open" when describing a port. It states the vantage point and makes the finding actionable. A port open only to the management workstation is a different risk from one open to all internal hosts.

## References

- "Attack Surface" and "Attack-Surface-Reduction" — vault companion series, `02-System-Security/System-Hardening/`, 2026. Local notes. Accessed 2026-11-23.
- "Nmap Reference Guide" — Nmap Project, current; `-sS`, `-sV`, `-p-` documented. https://nmap.org/book/man.html. Accessed 2026-11-23.
- "Get-NetTCPConnection (NetTCPIP)" — Microsoft, PowerShell reference, updated 2025. https://learn.microsoft.com/en-us/powershell/module/nettcpip/get-nettcpconnection. Accessed 2026-11-23.
- "ss(8) — Linux manual page" — man-pages project / iproute2, current. https://man7.org/linux/man-pages/man8/ss.8.html. Accessed 2026-11-23.
- "CIS Critical Security Controls Version 8.1" — Center for Internet Security, current. https://www.cisecurity.org/controls/v8. Accessed 2026-11-23.
- "Guidelines on Firewalls and Firewall Policy" (SP 800-41 Rev. 1) — NIST, 2009. https://doi.org/10.6028/NIST.SP.800-41r1. Accessed 2026-11-23.
