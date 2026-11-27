---
title: Routing Cheat Sheet
module: References and Resources
category: Cheat Sheets
resource_type: cheat-sheet
difficulty: intermediate
status: UNVERIFIED
last_verified: 2026-11-27
tags:
  - cheat-sheet
  - networking
  - routing
url: https://man7.org/linux/man-pages/man8/ip-route.8.html
related_modules:
  - 01-Networking-Fundamentals/
  - 03-Network-Security/
  - 05-Linux-and-Ethical-Hacking-Tools/
  - 15-References-and-Resources/
---

# Routing Cheat Sheet

> [!info]+ Key idea
>
> Routing is the process of selecting a path for packets across networks. A router consults its routing table, chooses the longest matching prefix, and forwards the packet to a next hop on an outgoing interface.

## 1. Topic and Purpose

RFC 791 describes routing as the selection of a path for transmission. An internet module uses the destination address in the IP header to decide where to send a datagram. In a host, the routing table tells the kernel which interface and which next-hop router to use for a destination prefix. In a dedicated router, a routing protocol builds the table automatically.

A route entry contains a destination prefix, a prefix length, a next hop, an outgoing interface, a metric, and a protocol origin. The longest prefix match rule selects the most specific entry. A default route with prefix `/0` matches everything and is used only when no more specific route exists.

This cheat sheet gives the commands to display and change routes in a lab, explains metrics and route types, and shows how to troubleshoot a wrong next hop. It complements [[Subnetting-Cheat-Sheet]], which explains how prefixes are calculated. Detailed routing protocol theory belongs in `01-Networking-Fundamentals/Addressing-and-Routing/`.

> [!warning]+ Change control
>
> Adding or deleting routes changes how a host reaches networks. Do this only in an isolated lab or on a system you administer.

## 2. Prerequisites

- Subnet masks and CIDR notation from [[Subnetting-Cheat-Sheet]].
- Understanding of a next hop: the router address that is the next stop toward a destination.
- A lab host with `iproute2` installed. Windows uses `route` or `Get-NetRoute`.
- A small lab topology, for example two networks joined by a router at `192.168.56.1`.

## 3. Command Summary

| Command | Purpose | Basic syntax |
|---|---|---|
| `ip route show` | Display the IPv4 routing table | `ip route show` |
| `ip -6 route show` | Display the IPv6 routing table | `ip -6 route show` |
| `ip route add` | Add a static route | `ip route add 192.168.60.0/24 via 192.168.56.1` |
| `ip route del` | Delete a static route | `ip route del 192.168.60.0/24` |
| `ip route get` | Show the chosen path for a destination | `ip route get 192.168.60.10` |
| `ip rule` | Manage policy routing rules | `ip rule show` |
| `traceroute` | Show routers along a path | `traceroute 192.168.60.10` |
| `tracert` | Windows path display | `tracert 192.168.60.10` |
| `Get-NetRoute` | Windows route display | `Get-NetRoute -DestinationPrefix "192.168.60.0/24"` |

## 4. Syntax and Parameters

### Route entry fields

| Field | Meaning |
|---|---|
| Destination prefix | The network range reachable through this route |
| `via` | The next-hop router address |
| `dev` | The outgoing local interface |
| `proto` | How the route was installed, for example `kernel`, `static`, `ospf`, or `bgp` |
| `metric` | A preference value used when routes tie |
| `src` | Preferred source address for this route |

A connected route has no `via` value because the destination is on a directly attached network. A static route is installed by an administrator. A dynamic route is installed by a routing protocol such as OSPF or BGP.

### Longest prefix match

1. The kernel compares the destination address with every route prefix.
2. It keeps only routes whose prefix contains the destination.
3. Among those, it chooses the route with the longest prefix length.
4. If several routes remain, it uses metric and protocol preference.
5. If no route matches, the packet is dropped and the host may report "Network is unreachable".

A route to `192.168.60.0/24` is more specific than a default route `default via 192.168.56.1`, so it wins for any address in `192.168.60.0/24`.

### `ip route`

The general form is `ip route { add | del | change | replace | show } PREFIX [ via ADDRESS ] [ dev INTERFACE ] [ metric VALUE ]`. `ip route show` lists the table. `ip route add` installs a route. `ip route del` removes one. `replace` adds or updates. The `-4` and `-6` flags select the address family.

```bash
ip route show
ip route add 192.168.60.0/24 via 192.168.56.1 dev eth0 metric 100
ip route get 192.168.60.10
```

`ip route get` is a diagnostic command. It reports which route the kernel would use without sending traffic.

### `ip rule`

Policy routing lets a host use more than one routing table. `ip rule show` lists rules. A rule can select a table based on source address, destination, interface, or a firewall mark. `ip route show table TABLE_NAME` displays a non-default table. This is advanced and is usually unnecessary in a first lab.

```bash
ip rule show
ip route show table main
```

### `traceroute`

`traceroute` sends packets with increasing Time to Live values. Each router that decrements the TTL to zero returns an ICMP Time Exceeded message, revealing its address. The Linux default uses UDP probes; Windows `tracert` uses ICMP echo by default. Asterisks indicate no reply, which may be a firewall rather than a missing router.

```bash
traceroute -n 192.168.60.10
```

The `-n` flag disables name resolution and speeds up the output.

### Windows equivalents

`Get-NetRoute` returns route objects. `New-NetRoute` creates one, and `Remove-NetRoute` deletes one. The `Route` command is the older command-line tool. Both require administrative privileges for changes.

```powershell
Get-NetRoute -DestinationPrefix "192.168.60.0/24" | Format-Table InterfaceIndex, NextHop, RouteMetric
```

## 5. Practical Examples

### Example 1 — Inspect the table

```bash
ip route show
```

Illustrative output:

```text
default via 192.168.56.1 dev eth0 proto static metric 100
192.168.56.0/24 dev eth0 proto kernel scope link src 192.168.56.10 metric 100
192.168.60.0/24 via 192.168.56.1 dev eth0 proto static metric 100
```

The first line is the default route. The second is a connected route created when the address was assigned. The third is a static route to a second lab network.

### Example 2 — Add and verify a lab route

```bash
sudo ip route add 192.168.60.0/24 via 192.168.56.1 dev eth0
ip route get 192.168.60.10
ping -c 2 192.168.60.10
```

The first command changes state in the lab. The second confirms the selected path. The third tests end-to-end reachability.

### Example 3 — Remove the route

```bash
sudo ip route del 192.168.60.0/24
ip route show
```

Deleting the route leaves the default route. Traffic to `192.168.60.0/24` now goes through the default gateway, which may be wrong. This demonstrates why route order matters.

### Example 4 — Trace the path

```bash
traceroute -n 192.168.60.10
```

Each line shows a hop number, round-trip times, and a router address. A single hop with a private address indicates a local lab topology.

### Example 5 — Windows check

```powershell
Get-NetRoute | Where-Object { $_.DestinationPrefix -eq "192.168.60.0/24" } | Format-List
```

`Where-Object` filters objects by a property. `Format-List` displays all selected properties vertically.

## 6. Output Format

Illustrative `ip route get 192.168.60.10` output:

```text
192.168.60.10 via 192.168.56.1 dev eth0 src 192.168.56.10 uid 1000
    cache
```

The first line names the next hop, interface, and chosen source address. The `cache` line is historical Linux output and can be absent on newer kernels. Illustrative `traceroute` output:

```text
 1  192.168.56.1  0.412 ms  0.388 ms  0.401 ms
 2  192.168.60.10  1.204 ms  1.118 ms  1.190 ms
```

All addresses and times are synthetic.

## 7. Common Errors

| Error | Cause | Fix |
|---|---|---|
| `Network is unreachable` | No route matches the destination | Add a route or check the default route |
| `Nexthop has invalid gateway` | Next hop is not on a directly connected network | Use an address in the local subnet |
| `RTNETLINK answers: File exists` | Route already installed | Use `replace` or delete first |
| `Permission denied` on route change | Missing elevated privileges | Run in the lab with the required privileges |
| Ping works but traceroute shows stars | Firewall drops ICMP Time Exceeded | Do not treat stars as proof of a down router |
| Wrong path chosen | More specific route exists elsewhere | Inspect with `ip route get` |
| Asymmetric path | Different return route on the far host | Compare tables on both ends |

## 8. Troubleshooting

1. Check local addressing with `ip -br addr show`.
2. Check the routing table with `ip route show`.
3. Use `ip route get DESTINATION` to see the chosen path.
4. Ping the next-hop router. If the next hop is unreachable, the local interface or link is the problem.
5. Ping the destination. If the next hop responds but the destination does not, check the remote network.
6. Use `traceroute -n` to find where packets stop.
7. Compare the route tables on both hosts. Asymmetric routes often cause connection failures even when ping works.
8. Check that the next hop is directly reachable. A next hop outside the local subnet is invalid unless a recursive route exists.
9. Record each command and result in the lab notebook.

## 9. Security Considerations

- A malicious or mistaken route can redirect traffic through an attacker-controlled system. Protect router management interfaces.
- Default routes are broad. A wrong default gateway exposes all non-local traffic to the wrong path.
- Route changes can bypass network segmentation. Review static routes after any change.
- Source routing options in IPv4 are historical and are usually blocked. Do not rely on them.
- Do not run routing protocol daemons on a lab host connected to a shared network.
- Keep all topology addresses in lab ranges. Do not advertise lab routes to real networks.
- Traceroute output reveals topology. Treat it as information gathered only in authorized labs.

## 10. Related Notes

- [[Subnetting-Cheat-Sheet]] — prefix lengths and network boundaries.
- [[TCP-IP-Cheat-Sheet]] — IP header fields including TTL.
- [[Linux-Networking-Cheat-Sheet]] — interface configuration.
- [[OSI-Model-Cheat-Sheet]] — layer 3 responsibilities.
- [[IPv4-IPv6-Cheat-Sheet]] — IPv6 route syntax.

## 11. Routing Tables in Review

A useful way to read a routing table is to group entries by origin. Connected routes are created automatically when an interface receives an address. Static routes are written by an administrator. Dynamic routes are learned from a routing protocol. Local routes and broadcast routes are generated by the kernel for special addresses.

| Origin | Typical indicator | Trust consideration |
|---|---|---|
| Connected | `proto kernel scope link` | Depends on interface state |
| Static | `proto static` | Persists until removed or overwritten |
| Dynamic | `proto ospf`, `proto bgp`, and similar | Changes when the protocol learns a better path |
| Local | `scope host` | Applies only to addresses on this host |

A default route is a route to `0.0.0.0/0` in IPv4 or `::/0` in IPv6. It is a route of last resort. More than one default route can exist when multiple interfaces are active; metric and protocol preference decide between them. In a dual-stack host, the IPv4 and IPv6 default routes are separate entries.

Route metrics are local values used to break ties. A lower metric is usually preferred, but the exact comparison depends on the routing protocol and system policy. Policy routing rules can select a different table based on source address, which is why the same destination can take different paths for different source addresses.

Before changing a route, write down the current entry. Before removing one, confirm that no required service depends on it. After a change, use `ip route get` for several destinations rather than testing only one address. This habit catches a too-broad route or a missing more-specific entry.

## References

- [RFC 791: Internet Protocol](https://www.rfc-editor.org/rfc/rfc791.txt) — Information Sciences Institute, USC, September 1981. Fetched 2026-11-27. Confirmed that routing is path selection based on the destination address.
- [ip-route(8) manual page](https://man7.org/linux/man-pages/man8/ip-route.8.html) — Linux man-pages project. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
- [ip(8) manual page](https://man7.org/linux/man-pages/man8/ip.8.html) — Linux man-pages project. Fetched 2026-11-27. Confirmed the object and command syntax used here.
- [traceroute manual page](https://man7.org/linux/man-pages/man8/traceroute.8.html) — Linux man-pages project. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
- [Microsoft Learn: Get-NetRoute](https://learn.microsoft.com/en-us/powershell/module/nettcpip/get-netroute) — Microsoft. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
