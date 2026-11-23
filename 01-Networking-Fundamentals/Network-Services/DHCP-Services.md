---
title: DHCP Services
aliases:
  - DHCP Service Deployment
  - DHCP Server Operations
tags:
  - networking
  - network-services
  - dhcp
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# DHCP Services

[[DHCP]] explains the DORA exchange (Discover, Offer, Request, Acknowledgment) and the message format. This note studies DHCP as a service: how servers are deployed, how address pools are designed, what options are handed to clients, how relays extend the service across networks, and how the service is made resilient and secure.

> [!info]+ Key idea
>
> A DHCP service automatically supplies clients with an IP address and network settings. The server's real value is in its configuration: address scopes, reservations, options, and relays. Because a client trusts the first DHCP offer it receives, an unauthorized DHCP server can redirect traffic, making rogue-server defenses essential.

## What the DHCP Service Provides

The Dynamic Host Configuration Protocol service gives a client the settings it needs to participate in a network. At minimum that is an IP address, a subnet mask, and a default gateway. In practice it also delivers a DNS server list, domain name, lease duration, and many other options.

Without DHCP, every device would need manual configuration. On a network with hundreds of devices, manual addressing is slow and error-prone. DHCP centralizes the decision, records which address is assigned to which device, and reclaims addresses when clients leave.

The service runs on the server using UDP (the server listens on port 67 and the client on port 68). Those ports and the message details are in [[DHCP]]. What matters at the service level is that DHCP is broadcast-based at discovery time, which shapes how it must be deployed.

## Server Roles and Placement

A DHCP server can be a dedicated appliance, a service on a server operating system, or a feature built into a router or firewall. In small networks a router often performs DHCP. In enterprises it is commonly a Windows Server role or a dedicated DHCP appliance, sometimes integrated with identity services.

Key roles and concepts:

- DHCP server: holds the configuration and hands out leases.
- DHCP client: any device requesting settings.
- DHCP relay agent: a device that forwards DHCP messages between clients on one network and a server on another, because DHCP discovery uses broadcasts that do not cross routers by default.
- Scope: a range of IP addresses that the server is allowed to lease on one network segment.
- Lease: the temporary assignment of an address to a client, valid for a limited time.

## Scope and Pool Design

A scope is the fundamental unit of DHCP configuration. It defines a block of addresses for one subnet and the settings that go with them.

Design steps:

1. Choose the subnet that the scope serves. Each physical or logical network (VLAN) normally needs its own scope, because addresses must belong to that subnet.
2. Define the address pool, the range of addresses the server may hand out. Keep it inside the subnet's usable range.
3. Exclude addresses that must stay fixed, such as router interfaces, servers with static addresses, printers, and management devices. Exclusions prevent the server from leasing an address already in use.
4. Set the subnet mask, default gateway, and DNS servers as options for the scope.
5. Choose a lease duration appropriate to the client population.

Lease duration is a trade-off. A long lease (days or weeks) reduces DHCP traffic and is fine for desktop computers. A short lease (minutes or hours) suits networks with many transient devices, such as guest Wi-Fi, because it reclaims addresses faster. Too short a lease increases broadcast traffic and load on the server; too long a lease delays recovery when many devices leave.

A scope can become exhausted when all its addresses are leased. Symptoms include clients receiving no offer or an address from a fallback range. Monitoring pool utilization and sizing the scope with growth in mind prevents this.

## Reservations and Options

### Reservations

A reservation binds an IP address permanently to a specific client, identified by its hardware (MAC) address. When that client requests an address, the server always gives it the reserved one. Reservations are useful for printers, servers, cameras, and any device that benefits from a stable address but still wants centralized configuration.

Reservations are different from static addressing. With a static address, the device is configured by hand and DHCP is not involved. With a reservation, the device still uses DHCP but always receives the same answer. The reservation lives in the server, so changing it is a central operation.

> [!note]+ MAC addresses are not identity
>
> A client can change the MAC address it presents (a technique called MAC spoofing). Reservations are a convenience, not an authentication mechanism. For real access control, use 802.1X or another authentication framework, not the DHCP reservation list.

### Options

DHCP options are additional settings delivered alongside the address. Common ones include:

| Option | Purpose |
|---|---|
| Subnet mask (option 1) | Defines the network portion of the address. |
| Routers (option 3) | The default gateway clients should use. |
| Domain name servers (option 6) | DNS resolver addresses. |
| Domain name (option 15) | The DNS domain clients belong to. |
| Lease time (option 51) | How long the address is valid. |
| TFTP/server name (options 66 and 67) | Used by network boot and IP telephony devices. |
| NTP servers (option 42) | Time sources, connecting to [[Network-Time-Synchronization]]. |

Options can be set globally (applying to all scopes), at the scope level, or per reservation, with more specific settings overriding general ones. This hierarchy is powerful but a common source of mistakes: a wrong option at the scope level can affect every client in that subnet.

Options are also a security surface. A malicious DHCP server can hand out its own address as the default gateway or DNS server, turning itself into a man-in-the-middle. This is the core reason rogue-server defenses matter.

## DHCP Relay Agents

DHCP discovery begins with a broadcast, and routers do not forward broadcasts between networks by default. Without help, a single DHCP server could only serve clients on its own local network.

A DHCP relay agent (also called a DHCP helper) solves this. It listens for DHCP broadcast messages on a client network and forwards them as unicast packets to a configured DHCP server on another network. It also adds information about which network the client is on, so the server knows which scope to use.

On Cisco routers this is configured with the `ip helper-address` command on the interface facing the clients:

```text
interface GigabitEthernet0/1
 ip address 192.0.2.1 255.255.255.0
 ip helper-address 10.0.0.5
```

In this snippet, the interface serves the 192.0.2.0/24 client network, and `ip helper-address 10.0.0.5` tells the router to forward DHCP broadcasts to the server at 10.0.0.5. This is a configuration fragment for a lab router, not a complete running configuration. Expected behavior: clients on that interface receive addresses from the server's 192.0.2.0 scope. A common error is a missing or incorrect scope on the server, which results in no offer even though the relay is working.

Relays let an organization centralize DHCP servers while serving many VLANs. They also create a trust boundary: the relay is the authorized path for DHCP messages, which is useful for snooping defenses described below.

## High Availability and Split Scopes

If the DHCP server fails, existing clients keep their addresses until leases expire, but new clients cannot get addresses. For critical networks, redundancy is needed.

Two common approaches:

- Split-scope 80/20: two servers each hold the whole scope conceptually, but one is configured to hand out roughly 80 percent of the addresses and the other 20 percent. The idea is that either server alone can serve most clients during a failure. Pools must not overlap, or two servers could lease the same address. The exact split and overlap rules depend on the vendor implementation.
- DHCP failover: the two servers coordinate lease state directly and share the load, with one acting as a partner that can take over. Modern Windows DHCP and ISC DHCP support failover partnerships.

> [!warning]+ Overlapping pools cause duplicate addresses
>
> In a split-scope design, the two servers must never be able to lease the same address to different clients. Vendors implement exclusions and failover relationships to prevent this. Verify the configuration carefully, because duplicate IP addresses produce intermittent, hard-to-diagnose failures.

High availability also covers the supporting infrastructure. If DHCP hands out a DNS server address that is down, clients get addresses but cannot resolve names. Design the whole set of options with redundancy in mind.

## Lease Management and Logging

The server maintains a lease database recording each address, the client it is assigned to, the lease start and expiry times, and the client identifier. Administrators can inspect this database to answer "who had this address at this time," which is valuable for incident response.

Lease lifecycle events include assignment, renewal, rebinding, release, and expiry. A client normally renews halfway through its lease. If the server is unavailable at renewal time, the client tries again later and may continue using the address until the lease expires.

Logging should capture lease assignments, renewals, declines (when a client detects an address is already in use), and errors. Centralized logging helps correlate DHCP events with other network activity. Retention should follow organizational policy, because lease records can identify users and devices.

Regular housekeeping includes checking for a near-full pool, stale reservations for devices that no longer exist, and scopes whose settings no longer match the network design.

## Rogue Server Defenses

Because clients generally accept the first valid-looking offer, an unauthorized DHCP server on the network can hand out malicious settings. This is the rogue DHCP server problem, and it is a classic local-network attack.

A rogue server can:

- Assign itself (or an attacker machine) as the default gateway, intercepting all client traffic.
- Assign a malicious DNS server, redirecting users to fake sites.
- Hand out invalid addresses to cause a denial of service.

The primary defense is DHCP snooping, a switch feature that classifies ports as trusted or untrusted. DHCP server messages are permitted only on trusted ports (those leading to the legitimate DHCP server or relay). If an untrusted port sends a DHCP offer, the switch drops it and can disable the port. This is a Layer 2 control implemented on managed switches; it is vendor-specific, so consult the switch documentation for exact commands.

Supporting measures:

- Enable DHCP snooping on access-layer switches, especially in user and guest VLANs.
- Use port security and 802.1X to limit who can connect.
- Monitor for unexpected DHCP servers and investigate repeated offers from unknown sources.
- Configure the same snooping database to support dynamic ARP inspection, which builds on the lease information to stop ARP spoofing.

These are defensive configurations for networks you administer. Testing them belongs in an isolated lab.

## Troubleshooting

A structured approach works best:

1. Confirm physical and VLAN connectivity. A client on the wrong VLAN will contact the wrong scope or no server.
2. Check that the client is set to obtain an address automatically rather than using a static address.
3. Verify the server is running and the relevant scope is active and not exhausted.
4. If a relay is involved, confirm the helper address is correct and the server has a scope for the client's subnet.
5. Examine the DORA exchange in a packet capture (see the DHCP Wireshark lab in the learning plan). If Discover packets go out but no Offer returns, the problem is server-side, relay-side, or a blocked path.
6. Check firewall rules for UDP ports 67 and 68.
7. On the client, examine the assigned settings. A correct address with a wrong gateway or DNS server points to a bad option configuration rather than a lease problem.

Common outcomes: no offer (server or relay problem), offer but no acknowledgment (scope or address conflict), or correct address but broken connectivity (gateway, mask, or DNS option wrong).

> [!tip]+ Lab practice
>
> Set up an isolated virtual network with a DHCP server and a client, capture the DORA exchange, then deliberately break one thing at a time: wrong scope, missing relay, exhausted pool. Observing the failure pattern builds troubleshooting skill far better than reading alone.

## Summary

DHCP as a service centers on scopes, pools, options, and relays. Reservations give stable addresses, options deliver the wider network configuration, and relay agents extend the service across routers. Redundancy through split scopes or failover keeps new clients working during a failure, while lease records and logs support operations and investigations. Because clients trust DHCP offers, DHCP snooping and good switch hygiene are essential defenses. The next note moves from automatic addressing to proxies and traffic intermediaries.

## References

- [RFC 2131: Dynamic Host Configuration Protocol](https://www.rfc-editor.org/rfc/rfc2131)
- [RFC 2132: DHCP Options and BOOTP Vendor Extensions](https://www.rfc-editor.org/rfc/rfc2132)
- [Microsoft Learn: DHCP overview](https://learn.microsoft.com/en-us/windows-server/networking/dhcp/dhcp-top)
- [ISC DHCP documentation](https://www.isc.org/dhcp/)
- [Cisco: DHCP Snooping Configuration Guide](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9500/software/release/16-12/configuration_guide/sec/b_1612_sec_9500_cg/configuring_dhcp_snooping.html)
