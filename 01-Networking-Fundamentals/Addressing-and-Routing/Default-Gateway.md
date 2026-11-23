---
title: Default Gateway
aliases:
  - Gateway Router
  - Default Router
  - Default Gateway Address
tags:
  - networking
  - addressing
  - routing
  - troubleshooting
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Default Gateway

> [!info]+ Key idea
>
> A default gateway is the router on a host's own subnet that handles traffic destined for other networks. A host uses its subnet mask to decide local or remote; if the destination is remote, it sends the frame to the gateway's MAC address while keeping the remote IP address as the packet's destination.

## What a default gateway is

A default gateway is usually a router interface with an IP address in the same subnet as the host. The word gateway here means "the way out of the local network." It is called default because it is used only when no more specific route applies.

A host can reach any device on its own subnet directly, using ARP and Ethernet. It cannot reach a device on another subnet directly, because broadcasts do not cross routers. For every off-subnet destination, the host needs a router to accept the packet and forward it onward. That router is the default gateway.

> [!note]+ Gateway versus default route
>
> The default gateway is the next-hop router address. The default route is the routing table entry that points to it, written as `0.0.0.0/0`. [[Default-Routes]] explains the route entry; [[Routing-Tables]] explains how routes are selected.

## How a host decides local or remote

For every outgoing packet, the host performs a simple test:

1. AND the destination IP address with the host's own subnet mask to get the destination network address.
2. AND the host's own IP address with the same mask to get the local network address.
3. Compare the two results.

If they match, the destination is local. If they differ, the destination is remote and the packet must go to the default gateway. This is the bitwise AND operation from [[Subnet-Masks]], applied at packet-send time.

```mermaid
flowchart TD
    A[Host has a packet for a destination IP] --> B[AND destination IP with own mask]
    C[AND own IP with own mask] --> D{Network addresses equal?}
    B --> D
    D -->|Yes, local| E[ARP for the destination IP address]
    E --> F[Send frame directly to the destination MAC]
    D -->|No, remote| G[ARP for the default gateway IP address]
    G --> H[Send frame to the gateway MAC]
    H --> I[Gateway forwards the packet using its routing table]
```

The important detail in this diagram is the ARP step. In the local case the host asks for the destination's MAC address. In the remote case it asks for the gateway's MAC address, even though the packet's destination IP is still the far-away server. [[ARP-and-MAC-Resolution]] walks through that resolution process with a worked example.

## What happens at the gateway

When the gateway receives the frame, it reads the destination IP address, looks in its own routing table, and forwards the packet toward the next hop. At each router the IP destination stays the same while the Ethernet frame is rebuilt with a new source and destination MAC address. This is the two-layer addressing model from [[Introduction-to-Network-Addressing]].

The router also decrements a field called the time to live (TTL) in the IP header. When TTL reaches zero, the packet is discarded. This prevents packets from looping forever and is the basis of [[Traceroute-and-Packet-Forwarding]].

## Configuration examples

All examples below are for a lab or a network you administer. A wrong gateway setting on your own machine will immediately break access to other networks.

### Host-side default route on Linux

```bash
# Show the current routing table, including the default route
ip route show

# Add a default route through gateway 192.168.1.1
sudo ip route add default via 192.168.1.1 dev eth0

# Remove the default route
sudo ip route del default via 192.168.1.1 dev eth0
```

Here `default` means the `0.0.0.0/0` route, `via` names the next-hop router, and `dev` selects the outgoing interface. The gateway address must be reachable on a directly connected network; otherwise the kernel reports "Nexthop has invalid gateway." The `ip route` command is part of iproute2 and is documented in the Linux man-pages.

### Host-side gateway in Windows PowerShell

```powershell
# Assign address, prefix length, and default gateway in one command
New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress 192.168.1.50 -PrefixLength 24 -DefaultGateway 192.168.1.1

# Show the default routes
Get-NetRoute -DestinationPrefix "0.0.0.0/0"
```

Microsoft documentation notes that the gateway must be in the same subnet as the IP address being assigned. `Get-NetIPConfiguration` is a convenient way to see the address, gateway, and DNS settings together. The legacy equivalent is `netsh interface ip set address name="Ethernet" static 192.168.1.50 255.255.255.0 192.168.1.1`.

### Router interface in Cisco IOS (lab only)

```text
enable
configure terminal
interface GigabitEthernet0/0
 ip address 192.168.1.1 255.255.255.0
 no shutdown
 end
show ip interface brief
```

This gives the router an interface address in the host subnet, which is what hosts use as their gateway. The router also needs routes to remote networks, either static or learned through a dynamic protocol such as [[OSPF]]. See [[Static-Routing]] and [[Dynamic-Routing]].

## Failure symptoms and troubleshooting

A default gateway problem has a distinctive pattern: local communication works, remote communication fails.

| Symptom | Likely cause |
|---|---|
| Can ping devices in the same subnet but nothing outside | Missing, wrong, or unreachable default gateway |
| No reply when pinging the gateway itself | Gateway is down, wrong address, or firewall blocks ICMP |
| ARP cache has no entry for the gateway | Gateway unreachable on the local link or ARP is being blocked |
| Remote sites work for some hosts but not others | Inconsistent mask or gateway configuration |
| Intermittent remote failures | Duplicate IP address or two routers claiming the gateway address |

A practical troubleshooting sequence on the host is:

```bash
ip addr show dev eth0            # is my own address and mask correct?
ip route show                    # is there a default route, and does it point to the right router?
ip neigh show                    # can I resolve the gateway's IP to a MAC address?
ping 192.168.1.1                 # is the gateway itself reachable?
traceroute 8.8.8.8               # where does the path stop?
```

On Windows the equivalents are `ipconfig /all`, `route print`, `arp -a`, `ping`, and `tracert`. Work from the bottom up: confirm the local address and mask, then the gateway, then the path beyond it.

A wrong subnet mask can look exactly like a wrong gateway. If a host thinks a remote address is local, it will ARP for the remote IP instead of the gateway and fail. If it thinks a local address is remote, it will send local traffic to the gateway unnecessarily. Both cases were introduced in [[Subnet-Masks]].

## Security considerations

The default gateway is a choke point, which makes it attractive to attackers.

- ARP spoofing: an attacker on the local network can claim that the gateway's IP belongs to the attacker's MAC address, redirecting traffic through their machine. [[ARP-and-MAC-Resolution]] describes the addressing view and [[ARP]] describes the protocol in full.
- Rogue DHCP: a fake DHCP server can hand out a malicious gateway address. DHCP snooping on managed switches restricts DHCP replies to trusted ports.
- Gateway compromise: because all off-subnet traffic passes through it, a compromised gateway can inspect or modify large amounts of traffic. Gateways are frequently firewalled and monitored.
- Redundancy: networks often use a first-hop redundancy protocol so that hosts keep using one gateway address even if the physical router fails. The virtual address stays constant while the active router changes.

> [!warning]+ Authorized use only
>
> Test gateway changes and ARP behavior in an isolated lab, such as virtual machines on an internal-only network. Do not alter gateway settings or send forged ARP replies on a network you do not own or administer.

## Summary

A host uses its mask to decide whether a destination is local. Remote destinations are sent to the default gateway, whose MAC address is found with ARP, while the destination IP address remains unchanged. Misconfigured gateways produce a recognizable pattern: local connectivity works and remote connectivity fails. Troubleshooting should verify the host address, mask, default route, gateway reachability, and path in that order.

## References

- [RFC 1122: Requirements for Internet Hosts — Communication Layers](https://www.rfc-editor.org/rfc/rfc1122) — host requirements for subnet-based local versus remote delivery and gateway use.
- [RFC 826: An Ethernet Address Resolution Protocol](https://www.rfc-editor.org/rfc/rfc826) — defines how a host finds the MAC address of a next-hop router on the local link.
- [RFC 2131: Dynamic Host Configuration Protocol](https://www.rfc-editor.org/rfc/rfc2131) — how hosts commonly learn the default gateway address automatically.
- [Linux manual page: ip-route(8)](https://man7.org/linux/man-pages/man8/ip-route.8.html) — syntax for adding and removing default routes.
- [Microsoft Learn: New-NetIPAddress (NetTCPIP)](https://learn.microsoft.com/en-us/powershell/module/nettcpip/new-netipaddress) — gateway parameter behavior in Windows PowerShell.
