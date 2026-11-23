---
title: Router
aliases:
  - Network Router
  - Layer 3 Forwarding Device
tags:
  - networking
  - devices
  - routing
  - security
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Router

> [!info]+ Key idea
>
> A router is a layer-3 device that connects different IP networks and forwards packets toward their destination by consulting a routing table. It separates broadcast domains and is the device that stitches individual networks into the internet.

[[Network-Devices]] placed the router at the network layer. This note explains how it forwards, what its interfaces do, its common NAT and firewall roles, its security implications, and a few basic commands. The full theory of path selection is in [[Routing-Fundamentals]] and the structure of the table it consults is in [[Routing-Tables]].

## Purpose and OSI layer

A router's job is to move packets between networks that have different network addresses. A switch connects devices inside one network using MAC addresses; a router connects one network to another using IP addresses. Because it reads the IP header, a router operates at layer 3 of the OSI model.

Two consequences follow from this. First, a router terminates the layer-2 frame: it strips off the incoming Ethernet header, makes a decision from the IP header, and builds a new frame for the next link. Second, a router separates broadcast domains — a broadcast frame on one interface is not forwarded to another interface by default. This is why routers are the natural boundary between network segments and why firewalls are usually placed on or beside them.

## Interfaces: LAN and WAN sides

A router has at least two interfaces, each belonging to a different network.

- LAN interfaces connect to the internal, local network. They usually face switches and end devices, often over Ethernet, and use private IP addresses.
- WAN interfaces connect to an external network such as an internet service provider. They may use Ethernet, fiber, DSL, or a serial interface, and usually carry a public IP address or receive one automatically.

Because each interface is in a different network, the router is naturally positioned at the edge. The device a host sends off-network traffic to is its default gateway, a role described in [[Gateway]] and [[Default-Gateway]].

## How a router forwards a packet

Forwarding is a repeatable process. For each incoming packet on an interface:

1. The router checks the IP header, including the destination IP address, and verifies basic validity such as the header checksum and time-to-live (TTL). A packet whose TTL reaches zero is discarded, which prevents packets from looping forever.
2. It looks up the destination address in its routing table. The table lists known destination networks and, for each, the next hop (the next router to send to) or the outgoing interface.
3. It selects the best match. Routes are chosen by longest prefix match — the most specific network entry wins — and by administrative distance and metric when multiple routes exist. These rules are developed in [[Routing-Tables]] and [[Routing-Fundamentals]].
4. If no route matches, the router uses a default route (a route for all destinations) if one exists; otherwise it drops the packet.
5. It decrements the TTL, builds a new layer-2 frame addressed to the next hop, and sends the packet out the chosen interface.

```mermaid
flowchart TD
    A["Packet arrives on an interface"] --> B["Read destination IP from header"]
    B --> C["Look up destination in routing table"]
    C --> D{"Matching route?"}
    D -->|"Yes"| E["Choose next hop and outgoing interface"]
    D -->|"No default route"| F["Drop packet"]
    D -->|"Default route"| E
    E --> G["Decrement TTL, build new frame, forward"]
```

The key point is that the router does not know the entire path to the final destination. It only knows the best next hop. Each router along the way repeats the same decision, and the packet advances step by step. You can observe this path with the traceroute tool.

## Routing tables: where decisions come from

A routing table is the router's map. Entries arrive from three sources:

- Connected routes: networks directly attached to an interface, learned automatically when the interface is up.
- Static routes: entries an administrator types in manually, useful for simple or stable networks.
- Dynamic routes: entries learned from routing protocols such as OSPF (Open Shortest Path First) or BGP (Border Gateway Protocol), which exchange reachability information between routers.

A default route is an entry that matches any destination not covered by a more specific route; it is the "way out" toward the internet. See [[Default-Routes]] and [[Routing-Tables]] for the detailed reading of table entries.

## NAT and firewall roles

In practice, most edge routers do more than forward.

Network Address Translation (NAT) rewrites source IP addresses as packets leave the private network, allowing many devices with private addresses (RFC 1918 ranges) to share one or a few public addresses. The common form, PAT (Port Address Translation), also rewrites source port numbers so the router can distinguish the internal conversations. NAT is described in [[NAT]] and [[PAT]]. Because NAT hides internal addressing, it is often mistaken for a security control; it provides privacy of addressing, not genuine access control.

Access control lists (ACLs) are rules that permit or deny traffic based on fields such as source address, destination address, and port number. When applied to an interface, an ACL acts as a basic firewall. Stateful firewalls, which track the state of connections, go further. Both are usually present at the network edge. The learning plan's network-security domain develops firewall theory.

## Security implications

Routers are high-value targets because they sit at network boundaries and control reachability.

- A compromised router can redirect traffic to an attacker, enabling interception or man-in-the-middle attacks.
- Routing protocol attacks, such as injecting false OSPF or BGP advertisements, can black-hole or misroute traffic.
- Weak or default administrative credentials allow an attacker to reconfigure the device.
- Misconfigured ACLs or NAT rules can expose internal services unintentionally.
- The router logs and routing table are valuable forensic evidence during an incident.

Defenses include strong authentication, limiting management access to trusted networks, encrypting management sessions with SSH (Secure Shell) rather than Telnet, authenticating routing protocol updates, keeping firmware current, and monitoring configuration changes. These practices are a small sample of network hardening; the network-security domain covers them in depth.

## Basic commands in an authorized lab

The commands below are for a personal Packet Tracer file or a lab router you control. Do not run configuration commands on a network you do not own or administer. Cisco IOS (the router operating system) uses a command hierarchy; `show` commands are read-only and safe to run anywhere you are authorized.

Read-only commands:

```text
Router> enable
Router# show ip interface brief
Router# show ip route
Router# show running-config
Router# show interfaces
```

- `enable` moves from user EXEC mode to privileged EXEC mode; it may require a password.
- `show ip interface brief` lists interfaces with their IP addresses and up/down status. Expect a table with columns for interface, IP address, method, status, and protocol.
- `show ip route` prints the routing table. Expect codes such as `C` for connected and `S` for static, followed by destination networks and next-hop information.
- `show running-config` displays the current configuration in memory.
- `show interfaces` gives detailed statistics, including errors and drops, useful for troubleshooting.

Adding a static route (configuration mode, lab only):

```text
Router# configure terminal
Router(config)# ip route 192.168.2.0 255.255.255.0 192.168.1.1
Router(config)# end
Router# show ip route
```

The `ip route` command format is `ip route <destination-network> <subnet-mask> <next-hop>`. This example says: to reach network `192.168.2.0/24`, send packets to next-hop router `192.168.1.1`. Verify with `show ip route`, which should now list a static route (`S`) for that network. A common error is an incorrect mask or a next hop that is not directly reachable; in either case the route will not work.

Equivalent read-only commands on Linux, which uses the `ip` tool from the iproute2 package:

```bash
ip addr show
ip route show
ip route get 8.8.8.8
```

- `ip addr show` lists interfaces and addresses.
- `ip route show` prints the kernel routing table.
- `ip route get 8.8.8.8` reports which interface and next hop would be used to reach a given destination, which is an excellent way to confirm a routing decision. No special privileges are needed for these read-only forms.

## Where this leads

For the full logic of path selection and metrics, continue to [[Routing-Fundamentals]] and [[Routing-Tables]]. To see how the router's role as the default gateway fits into host configuration, read [[Default-Gateway]]. Return to [[Network-Devices]] to compare it with switches and other devices.

## References

- [RFC 791: Internet Protocol](https://www.rfc-editor.org/rfc/rfc791)
- [RFC 1918: Address Allocation for Private Internets](https://www.rfc-editor.org/rfc/rfc1918)
- [RFC 1812: Requirements for IP Version 4 Routers](https://www.rfc-editor.org/rfc/rfc1812)
- [Linux `ip` manual page (iproute2)](https://man7.org/linux/man-pages/man8/ip.8.html)
