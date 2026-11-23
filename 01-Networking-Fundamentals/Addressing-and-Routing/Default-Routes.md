---
title: Default Routes
aliases:
  - Default Route
  - Gateway of Last Resort
  - Route of Last Resort
tags:
  - networking
  - routing
  - ipv6
  - security
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Default Routes

> [!info]+ Key idea
>
> A default route is a route that matches every destination. Written as `0.0.0.0/0` in IPv4 or `::/0` in IPv6, it is used only when no more specific route matches, making it the router's last-resort path.

## What a default route is

A default route is an entry with a prefix length of zero. In IPv4 it is written `0.0.0.0/0`, which means "no bits of the address need to match." In IPv6 it is `::/0`. Because it matches any destination, it is the least specific route possible.

On Cisco IOS, the routing table reports it as `Gateway of last resort`, and the route line carries an asterisk to mark it as a candidate default:

```text
S*       0.0.0.0/0 [1/0] via 192.168.1.1
```

On Linux the same entry appears simply as:

```text
default via 192.168.1.1 dev eth0 proto dhcp metric 100
```

Both mean: if you do not know a better path, send the packet to `192.168.1.1`.

## When a router uses a default route

Forwarding uses longest prefix match, described in [[Routing-Tables]]. The router searches the table for all entries that match the packet's destination and picks the most specific one. A default route matches everything, so it is always a candidate, but it wins only when nothing more specific exists.

For example, a router with these entries:

| Prefix | Next hop |
|---|---|
| `0.0.0.0/0` | ISP router |
| `192.168.1.0/24` | directly connected LAN |

sends traffic for `192.168.1.10` directly onto the LAN because `/24` is more specific. Traffic for `8.8.8.8` matches only the default route, so it goes to the ISP router.

If there is no default route and no specific route, the router drops the packet and normally returns an ICMP Destination Unreachable message (Network Unreachable or Host Unreachable) to the source. This is why a host with a missing default gateway can talk to its own LAN but not the internet.

The decision process is:

```mermaid
flowchart TD
    A["Packet arrives at router"] --> B["Decrement TTL and validate header"]
    B --> C["Search routing table for all matching prefixes"]
    C --> D{"Any specific route matches?"}
    D -->|Yes| E["Forward using longest matching prefix"]
    D -->|No| F{"Default route present and usable?"}
    F -->|Yes| G["Forward to default next hop"]
    F -->|No| H["Drop packet"]
    H --> I["Send ICMP Destination Unreachable to source"]
```

## Configuring a default route

All commands below are for an isolated lab or a device you administer. Changing the default route on a production router can disrupt all off-network traffic.

### Cisco IOS

```text
R1(config)# ip route 0.0.0.0 0.0.0.0 192.168.1.1
R1(config)# ipv6 route ::/0 2001:db8:1::1
R1(config)# end
R1# show ip route 0.0.0.0
```

The IPv4 form uses destination `0.0.0.0` and mask `0.0.0.0`. The next hop must be directly reachable or resolvable through another route. An exit interface can be used instead of a next hop, but on Ethernet a next-hop address is preferred for the reason discussed in [[Static-Routing]]. The IPv6 form uses the all-zeros prefix `::/0`.

### Linux

```bash
sudo ip route add default via 192.168.1.1 dev eth0
sudo ip -6 route add default via 2001:db8:1::1 dev eth0
ip route get 8.8.8.8
```

`default` is accepted as shorthand for `0.0.0.0/0`. `ip route get` confirms which path the kernel would use. These changes are not persistent across reboot unless written into the distribution's network configuration.

### Windows

In an elevated Command Prompt:

```powershell
route add 0.0.0.0 mask 0.0.0.0 192.168.1.1
route /p add 0.0.0.0 mask 0.0.0.0 192.168.1.1
route print
```

The first command adds a temporary default route. Adding `/p` makes it persistent in the registry. Microsoft's reference confirms that omitting `mask 0.0.0.0` would default to a host mask, so the mask must be written explicitly for a default route. Most end hosts receive this route automatically from DHCP, so manual `route add` is mainly a lab or repair tool.

## How a default route is learned

A default route does not have to be typed by hand.

- DHCP. A DHCP server can supply a default gateway, which the client installs as its default route. This is the normal case for end hosts. The option is defined in the DHCP options registry.
- IPv6 Router Advertisements. An IPv6 router sends Router Advertisement messages that include a default router list, allowing hosts using SLAAC (Stateless Address Autoconfiguration) to install a `::/0` route without DHCP.
- RIP. A router can originate a default route with `default-information originate`, advertising `0.0.0.0/0` to its RIP neighbors.
- OSPF. The command `default-information originate` injects a default route into the OSPF domain; adding the `always` keyword originates it even if the router has no default route itself.
- BGP. A BGP speaker can send a default route to a selected peer with a `default-originate` policy, commonly used by providers toward customer routers.

Internal routers in an enterprise often have no direct internet connection. They learn a default route from the edge router through the IGP, so every device knows to send unknown destinations toward the internet edge.

## Stub networks and default route propagation

A stub network has only one exit path. A branch office with one router and one internet connection is a stub: there is no alternate route to consider, so a default route is sufficient and a full routing table is unnecessary.

This is why default propagation is useful and also why it needs care.

- In OSPF, a stub area blocks external LSAs and receives a default route from the area border router instead. A totally stubby area blocks inter-area routes as well, leaving only the default route and local routes. This reduces the table size on small branch routers.
- In BGP, a provider commonly sends only a default route to a customer that is not multihomed. The customer then sends all internet traffic to the provider.
- In RIP and EIGRP domains, a default route originated at the edge can flood inward, giving every router a simple way out.

> [!warning]+ Propagate defaults only where intended
>
> A default route that escapes into a routing domain that should carry full routes can cause traffic to be sent toward a router that cannot handle it. Propagation boundaries and route filters must be explicit and verified.

## Security implications

Default routes are convenient, but they concentrate power over traffic direction in a single entry.

- Route leaks. If an organization accidentally advertises a default route to peers that expected only specific prefixes, those peers may send large volumes of traffic toward it. This is a form of route leak and can create an unintended on-path position or cause an outage.
- Black holes. A default route pointing to a next hop that is reachable but has no onward path creates a black hole: traffic is accepted and silently discarded. A failed upstream link that leaves the static default in place produces exactly this result, because static routes do not withdraw themselves.
- Rogue default gateways. On a local network, an attacker who can send fake DHCP replies can assign themselves as the default gateway for other hosts, placing them on-path for traffic leaving the network. DHCP snooping and trusted ports are the standard defenses.
- Rogue IPv6 Router Advertisements. Because IPv6 hosts learn their default router from RAs, a forged RA can redirect traffic. RA Guard on switches and, where appropriate, 802.1X or port ACLs mitigate this.
- Default route hijacking. If a router accepts a false default from an untrusted peer, all unknown-destination traffic follows that path. Authenticate routing neighbors and filter incoming routes at every external boundary.
- Loss of visibility. A default route hides the detail of how traffic reaches its destination. The internet core is often called the default-free zone because those routers carry full routing tables and deliberately avoid default routes, preserving precise path control.

Fail-open versus fail-closed is another design choice. A lab firewall might keep a default route so traffic continues if a dynamic protocol fails, while a security-sensitive environment may withdraw the default and drop traffic instead, preferring an outage to an untrusted path.

## Verification in a lab

```text
R1# show ip route 0.0.0.0
R1# ping 8.8.8.8
R1# traceroute 8.8.8.8
```

On Linux and Windows hosts:

```bash
ip route show default
ip route get 8.8.8.8
```

```powershell
route print 0.0.0.0
ping 8.8.8.8
tracert 8.8.8.8
```

The first line in each set confirms that a default route exists and names the next hop. A `ping` to a known external address tests the path; `traceroute` or `tracert` shows where it stops. Use only destinations you are authorized to test; in a lab, use an address inside your own simulated network.

## Related notes

- [[Routing-Tables]] — longest prefix match and how the default entry is selected.
- [[Static-Routing]] — manual route configuration, including the default route form.
- [[Default-Gateway]] — the host-side equivalent.
- [[OSPF]], [[RIP]], [[BGP]] — protocols that can originate defaults.
- [[DHCP]] — how end hosts normally learn their default gateway.

## References

- [RFC 2132: DHCP Options and BOOTP Vendor Extensions](https://www.rfc-editor.org/rfc/rfc2132)
- [RFC 4861: Neighbor Discovery for IP version 6 (IPv6)](https://www.rfc-editor.org/rfc/rfc4861)
- [RFC 4271: A Border Gateway Protocol 4 (BGP-4)](https://www.rfc-editor.org/rfc/rfc4271)
- [Microsoft Learn: route command reference](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/route_ws2008)
- [Linux manual page: ip-route(8)](https://man7.org/linux/man-pages/man8/ip-route.8.html)
