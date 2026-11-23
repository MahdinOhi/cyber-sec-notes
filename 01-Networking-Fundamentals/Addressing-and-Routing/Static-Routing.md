---
title: Static Routing
aliases:
  - Static Routes
  - Manually Configured Routes
tags:
  - networking
  - routing
  - cisco
  - linux
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Static Routing

> [!info]+ Key idea
>
> A static route is a path to a destination network that a person enters manually into a router's configuration. It never changes by itself, which makes it predictable and cheap, but it also cannot adapt when a link fails.

## What static routing is

Static routing means filling the routing table with routes typed by an administrator instead of learned from a routing protocol. Each entry states a destination prefix, the mask, and either the next-hop router or the outgoing interface to use.

Every router always has some static knowledge even when a dynamic protocol is running: directly connected networks are effectively the most trusted routes, and a default route toward an internet provider is often entered by hand. Static routing becomes the primary method on small or stable networks where the set of destinations rarely changes.

> [!note]+ Where static routes come from
>
> On Cisco IOS they are configured in global configuration mode with the `ip route` command. On Linux the modern tool is `ip route add` from the `iproute2` package. On Windows the classic tool is `route add`. All three write an entry into the local IP routing table described in [[Routing-Tables]].

## When to use static routes

- Small networks with only a few routers, where listing destinations by hand is manageable.
- Stub networks (networks with only one exit path), where there is no alternative route to choose from.
- Default routes toward an ISP or a firewall, where there is only one reasonable path out.
- Backup paths, using a floating static route with a high administrative distance that is used only when the preferred dynamic route disappears.
- Labs and exams, where the point is to understand routing decisions without protocol complexity.

Static routes are a poor fit for a network with many routers, frequent changes, or multiple possible paths, because every change must be made on every affected router.

## Advantages and limitations

Advantages:

- Predictable. The path does not change unless an administrator changes it.
- No protocol overhead. No routing updates are sent, so no bandwidth or CPU is spent on neighbor discovery and route calculation.
- No convergence period. The route is present immediately after it is configured.
- Simple to troubleshoot, because the configuration is explicit.

Limitations:

- No adaptation. If the next-hop router or the outgoing link fails, the static route remains in the table and traffic is sent into a dead path until someone fixes it.
- Manual maintenance. Adding a network can require edits on several routers. A missed router creates an unreachable island.
- No automatic load balancing or backup path, unless extra static routes with different administrative distances are configured.
- Scaling. Large networks need dynamic protocols; see [[Dynamic-Routing]].

## Cisco IOS syntax

The classic Cisco IOS command is entered in global configuration mode:

```text
ip route <destination-network> <subnet-mask> <next-hop-address|exit-interface> [administrative-distance]
```

A default route uses the all-zeros prefix `0.0.0.0` with mask `0.0.0.0`:

```text
ip route 0.0.0.0 0.0.0.0 <next-hop-address|exit-interface>
```

Meaning of each part:

- `destination-network` is the network address of the remote destination, for example `192.168.3.0`. It must be a network address, not a host address.
- `subnet-mask` is the dotted-decimal mask, for example `255.255.255.0` for a `/24`.
- `next-hop-address` is the IP address of the directly connected router on the way to the destination.
- `exit-interface` names the local outgoing interface instead, for example `GigabitEthernet0/1`. This form is typical on point-to-point serial links; on a broadcast interface such as Ethernet it can cause excessive ARP requests because the router must resolve every destination address directly.
- `administrative-distance` is optional. It sets a local preference value. A high value creates a floating static route; see [[Routing-Tables]] for the default values and the selection order.

A safe lab example, to be typed only on a router you control:

```text
R1# configure terminal
R1(config)# ip route 192.168.3.0 255.255.255.0 10.0.12.2
R1(config)# ip route 10.0.23.0 255.255.255.252 10.0.12.2
R1(config)# end
R1# copy running-config startup-config
```

The first line says: to reach `192.168.3.0/24`, send packets to `10.0.12.2`. The second says: to reach the `10.0.23.0/30` link, use the same next hop. The second route is needed because the next hop for the first route is on that link; without a route to the next hop's network the entry might not be usable. `copy running-config startup-config` saves the change to non-volatile memory so it survives a reload. In a lab this is always safe. On a production device, confirm change control first.

> [!warning]+ Lab only
>
> These commands change the routing table of the device you are connected to. Run them in Cisco Packet Tracer, a personal virtual router, or an authorized lab. Never alter routing on a network you do not own or administer.

## Linux syntax

On Linux, `ip route` from the `iproute2` package manages routes:

```bash
ip route add <prefix> via <next-hop> dev <interface>
ip route add default via <gateway> dev <interface>
ip route show
```

Example in an isolated lab namespace or VM:

```bash
sudo ip route add 192.168.3.0/24 via 10.0.12.2 dev eth1
sudo ip route add default via 192.168.1.1 dev eth0
ip route get 192.168.3.10
```

- `add` creates the route; `del` removes it and `change` modifies it.
- `192.168.3.0/24` is the destination prefix in CIDR notation.
- `via` gives the next-hop router.
- `dev` names the outgoing interface.
- `default` means `0.0.0.0/0`.
- `ip route get <address>` shows which route the kernel would use for a destination, which is an excellent troubleshooting command.

Routes added this way disappear at reboot unless they are written into the distribution's network configuration, for example Netplan on Ubuntu or NetworkManager on Fedora. The exact persistence method varies by distribution, so check the local documentation rather than assuming one file name.

## Windows syntax

The Microsoft `route` command edits the local routing table. It requires an elevated Command Prompt (Run as administrator):

```powershell
route add <destination> mask <subnet-mask> <gateway> [metric <metric>] [if <interface-index>]
route print
```

Example:

```powershell
route add 192.168.3.0 mask 255.255.255.0 192.168.1.1 metric 10
route print 192.168.*
```

- `add` creates a route. Other commands are `change`, `delete`, and `print`.
- `mask` must be followed by the dotted-decimal subnet mask. Omitting it defaults to `255.255.255.255`, which would create a host route rather than a network route.
- `gateway` is the next-hop address. For a directly attached subnet it can be the address of the local interface.
- `metric` sets a cost used when several routes match; lower is preferred on Windows. Valid values are 1 to 9999.
- `if` selects an interface by index. Use `route print` to see the interface list. If omitted, Windows chooses based on the gateway address.
- Add `/p` after `route` to make the route persistent across reboots, for example `route /p add 192.168.3.0 mask 255.255.255.0 192.168.1.1`. Without `/p`, the entry is temporary.

The Microsoft reference documents a common error: `Route: bad gateway address netmask` appears when the destination has bits set where the mask has zeros. That means the address is not the network address.

## Worked three-router lab

The topology below is small enough to build in Cisco Packet Tracer or with three virtual routers. All interfaces are Ethernet, and the two inter-router links use `/30` networks (only two usable addresses each).

```mermaid
flowchart LR
    PCA["PC-A 192.168.1.10/24<br/>gateway 192.168.1.1"]
    R1["R1<br/>G0/0 192.168.1.1<br/>G0/1 10.0.12.1"]
    R2["R2<br/>G0/0 10.0.12.2<br/>G0/1 10.0.23.1"]
    R3["R3<br/>G0/0 10.0.23.2<br/>G0/1 192.168.3.1"]
    PCC["PC-C 192.168.3.10/24<br/>gateway 192.168.3.1"]
    PCA --- R1
    R1 ---|"10.0.12.0/30"| R2
    R2 ---|"10.0.23.0/30"| R3
    R3 --- PCC
```

Goal: PC-A must be able to ping PC-C using only static routes.

### Step 1 — Configure interfaces

Each router needs an address on each of its attached networks. The `no shutdown` command enables an interface that is administratively down by default on Cisco routers.

```text
R1# configure terminal
R1(config)# interface GigabitEthernet0/0
R1(config-if)# ip address 192.168.1.1 255.255.255.0
R1(config-if)# no shutdown
R1(config-if)# exit
R1(config)# interface GigabitEthernet0/1
R1(config-if)# ip address 10.0.12.1 255.255.255.252
R1(config-if)# no shutdown
R1(config-if)# end
```

```text
R2# configure terminal
R2(config)# interface GigabitEthernet0/0
R2(config-if)# ip address 10.0.12.2 255.255.255.252
R2(config-if)# no shutdown
R2(config-if)# exit
R2(config)# interface GigabitEthernet0/1
R2(config-if)# ip address 10.0.23.1 255.255.255.252
R2(config-if)# no shutdown
R2(config-if)# end
```

```text
R3# configure terminal
R3(config)# interface GigabitEthernet0/0
R3(config-if)# ip address 10.0.23.2 255.255.255.252
R3(config-if)# no shutdown
R3(config-if)# exit
R3(config)# interface GigabitEthernet0/1
R3(config-if)# ip address 192.168.3.1 255.255.255.0
R3(config-if)# no shutdown
R3(config-if)# end
```

The mask `255.255.255.252` is `/30`, giving four addresses of which two are usable, exactly enough for a point-to-point link.

### Step 2 — Add the static routes

Each router needs a route to every remote network it cannot see directly.

```text
R1(config)# ip route 10.0.23.0 255.255.255.252 10.0.12.2
R1(config)# ip route 192.168.3.0 255.255.255.0 10.0.12.2
```

```text
R2(config)# ip route 192.168.1.0 255.255.255.0 10.0.12.1
R2(config)# ip route 192.168.3.0 255.255.255.0 10.0.23.2
```

```text
R3(config)# ip route 10.0.12.0 255.255.255.252 10.0.23.1
R3(config)# ip route 192.168.1.0 255.255.255.0 10.0.23.1
```

Notice that R2 is in the middle: it needs routes to both LANs, while R1 and R3 need a route to the far LAN and to the link that lies beyond their neighbor.

### Step 3 — Floating static backup (optional)

A floating static route uses an administrative distance higher than the preferred protocol so it stays hidden until that protocol's route is removed. With OSPF installed (AD 110), a backup through another neighbor could be configured as:

```text
R1(config)# ip route 192.168.3.0 255.255.255.0 10.0.99.2 200
```

The final `200` raises the AD above 110. While the OSPF route exists, this static route is not installed. If OSPF withdraws its route, the static route appears in the table. See [[Routing-Tables]] for the full AD list.

## Verification and expected output

`show ip route` displays the routing table. On R1 after the configuration above, the relevant lines look like this:

```text
R1# show ip route
Codes: L - local, C - connected, S - static, R - RIP, O - OSPF, B - BGP

Gateway of last resort is not set

      10.0.0.0/8 is variably subnetted, 2 subnets, 2 masks
C        10.0.12.0/30 is directly connected, GigabitEthernet0/1
L        10.0.12.1/32 is directly connected, GigabitEthernet0/1
S        10.0.23.0/30 [1/0] via 10.0.12.2
C        192.168.1.0/24 is directly connected, GigabitEthernet0/0
L        192.168.1.1/32 is directly connected, GigabitEthernet0/0
S     192.168.3.0/24 [1/0] via 10.0.12.2
```

Reading the static lines:

- `S` in the first column is the route code for static.
- `[1/0]` is administrative distance 1 and metric 0, the Cisco defaults for a static route.
- `via 10.0.12.2` is the next hop.
- `C` means connected and `L` means local (the router's own interface address).

Other useful verification commands:

```text
R1# show ip route static
R1# show running-config | section ip route
R1# ping 192.168.3.1
R1# ping 192.168.3.10 source 192.168.1.1
R1# traceroute 192.168.3.10
```

- `show ip route static` filters the table to static routes only.
- `show running-config | section ip route` shows just the configured static route lines, with the pipe acting as a filter.
- `ping 192.168.3.1` tests reachability of R3's LAN interface. Five exclamation marks (`!!!!!`) mean five replies; periods (`.....`) mean timeouts.
- `ping ... source 192.168.1.1` forces the router to use its LAN address as the source, which tests the same path a host would use.
- `traceroute 192.168.3.10` lists each router the packets pass through. It should show `10.0.12.2` and then `10.0.23.2`.

From PC-A in the lab, use the host tool:

```powershell
ping 192.168.3.10
tracert 192.168.3.10
```

If the ping fails, check in this order: interface status with `show ip interface brief`, the presence of the expected routes with `show ip route`, the host default gateway setting, and any access control lists (ACLs) or firewall rules.

> [!tip]+ Common mistakes
>
> Using a host address instead of the network address in `ip route`, mistyping a mask, pointing a next hop at an address that is not directly reachable, and forgetting a route on the return path. Routing must work in both directions; a route from PC-A to PC-C without a return route from PC-C to PC-A produces one-way traffic and failed pings.

## Security considerations

Static routes do not advertise anything, so they cannot be spoofed by a forged routing update. That makes them useful on security-sensitive segments. However, an attacker with access to the device can change them, and a static route pointing at a compromised next hop will quietly send traffic to that system. Protect device configuration with authentication and access control, and monitor the running configuration for changes.

## Related notes

- [[Routing-Fundamentals]] — the role of routing and path selection.
- [[Routing-Tables]] — route codes, administrative distance, and longest prefix match.
- [[Dynamic-Routing]], [[OSPF]], [[RIP]], [[BGP]] — protocols that replace manual entries at scale.
- [[Default-Routes]] — the special static route `0.0.0.0/0`.
- [[Traceroute-and-Packet-Forwarding]] — how packets move hop by hop.

## References

- [Microsoft Learn: route command reference](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/route_ws2008)
- [Linux manual page: ip-route(8)](https://man7.org/linux/man-pages/man8/ip-route.8.html)
- [Cisco: Understand Administrative Distance](https://www.cisco.com/c/en/us/support/docs/ip/border-gateway-protocol-bgp/15986-admin-distance.html)
- [RFC 1812: Requirements for IP Version 4 Routers](https://www.rfc-editor.org/rfc/rfc1812)
