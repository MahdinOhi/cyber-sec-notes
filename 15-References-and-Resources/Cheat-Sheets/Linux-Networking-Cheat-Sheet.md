---
title: Linux Networking Cheat Sheet
module: References and Resources
category: Cheat Sheets
resource_type: cheat-sheet
difficulty: intermediate
status: ACTIVE
last_verified: 2026-11-27
tags:
  - cheat-sheet
  - linux
  - networking
  - iproute2
url: https://man7.org/linux/man-pages/man8/ip.8.html
related_modules:
  - 01-Networking-Fundamentals/
  - 02-System-Security/
  - 05-Linux-and-Ethical-Hacking-Tools/
  - 06-Operating-System-Security/
  - 15-References-and-Resources/
---

# Linux Networking Cheat Sheet

> [!info]+ Key idea
>
> Linux networking is configured and inspected with the `iproute2` tool set. The `ip` command manages addresses, links, routes, and neighbours, while `ss` inspects sockets and listeners.

## 1. Topic and Purpose

Older Linux used tools such as `ifconfig`, `route`, and `netstat` from the net-tools package. Modern systems use `iproute2`, whose main commands are `ip` and `ss`. The `ip` command groups operations by object: address, link, route, neighbour, rule, tunnel, and namespace. The fetched manual page lists these objects and confirms that names may be abbreviated, so `address` can be written `addr` or `a`.

This cheat sheet covers interface inspection and configuration, routing, neighbour tables, socket inspection, DNS configuration, link properties, and network manager commands. It explains each flag and gives lab-only examples. Companion sheets cover [[Subnetting-Cheat-Sheet]], [[Routing-Cheat-Sheet]], and [[Wireshark-Filters-Cheat-Sheet]].

> [!warning]+ State changes
>
> Commands that add addresses, routes, or firewall rules change system state. Use a dedicated virtual machine and record the original configuration before experimenting.

## 2. Prerequisites

- A Linux lab host with `iproute2` installed.
- An interface name such as `eth0`, `ens33`, or `enp0s3`. Discover it with `ip -br link show`.
- Basic CIDR knowledge from [[Subnetting-Cheat-Sheet]].
- Elevated privileges for configuration changes.

## 3. Command Summary

| Command | Purpose | Basic syntax |
|---|---|---|
| `ip -br link show` | List interfaces briefly | `ip -br link show` |
| `ip -br addr show` | List addresses briefly | `ip -br addr show` |
| `ip addr add` | Add an address in the lab | `sudo ip addr add 192.168.56.10/24 dev eth0` |
| `ip link set` | Change interface state | `sudo ip link set eth0 up` |
| `ip route show` | Show routes | `ip route show` |
| `ip neigh show` | Show ARP or neighbour cache | `ip neigh show` |
| `ss -tulnp` | Show listening sockets and owners | `ss -tulnp` |
| `ethtool eth0` | Show link speed and duplex | `ethtool eth0` |
| `nmcli device status` | Show NetworkManager devices | `nmcli device status` |
| `resolvectl status` | Show DNS resolver settings | `resolvectl status` |

## 4. Syntax and Parameters

### `ip` command structure

The manual gives the form `ip [ OPTIONS ] OBJECT { COMMAND | help }`. Useful options include `-4` and `-6` for address family, `-br` for brief output, `-s` for statistics, `-j` for JSON, `-p` for pretty JSON, `-n NETNS` for a network namespace, and `-N` for numeric protocol values.

```bash
ip -br -4 addr show
ip -s link show eth0
ip -j route show
```

If no command is given, the default is usually `list`. The `help` command prints available commands for an object.

### Address management

`ip addr show` lists addresses. `ip addr add ADDRESS dev INTERFACE` assigns one. `ip addr del ADDRESS dev INTERFACE` removes one. `ip addr flush dev INTERFACE` removes all addresses and should be used with care.

```bash
ip -br addr show dev eth0
sudo ip addr add 192.168.56.10/24 dev eth0
```

An address marked `scope link` with prefix `fe80::/64` is IPv6 link-local. The notation `/24` is the prefix length.

### Link management

`ip link show` lists interfaces with MAC addresses and state. `ip link set INTERFACE up` enables one; `down` disables it. `name` renames an interface, which usually requires the link to be down. `ip -s link` adds packet counters.

```bash
ip link show eth0
sudo ip link set eth0 up
ip -s link show eth0
```

### Routes and neighbours

`ip route show` prints the routing table. `ip route add PREFIX via NEXT_HOP dev INTERFACE` adds a static route. `ip route get ADDRESS` reports the selected path. `ip neigh show` displays resolved layer 2 addresses, corresponding to ARP for IPv4 and Neighbor Discovery for IPv6.

```bash
ip route show
ip route get 192.168.60.10
ip neigh show
```

A neighbour state of `REACHABLE` means recently confirmed. `STALE` means the entry is old but may still be used after revalidation. `INCOMPLETE` means resolution did not finish.

### `ss` socket inspection

`ss` replaces `netstat`. `-t` shows TCP, `-u` shows UDP, `-l` shows listening sockets, `-n` disables name resolution, `-p` shows the owning process, and `-a` shows all sockets. `-s` prints summary statistics.

```bash
ss -tuln
ss -tulnp
ss -tan state established
```

A listening address of `0.0.0.0:22` means all IPv4 interfaces. `127.0.0.1:5432` means loopback only. `:::443` is the IPv6 wildcard form.

### DNS and hostname

`/etc/resolv.conf` lists `nameserver` lines on traditional systems. `resolvectl status` shows the modern systemd-resolved configuration. `/etc/hosts` provides static name mappings. `hostname` shows or sets the system name; `hostnamectl` is the modern interface.

```bash
cat /etc/resolv.conf
resolvectl status
cat /etc/hosts
hostnamectl
```

### Link properties and network managers

`ethtool eth0` reports speed, duplex, auto-negotiation, and link detection. `ethtool -i eth0` shows the driver and version. `nmcli device status` lists devices managed by NetworkManager; `nmcli connection show` lists saved profiles.

```bash
ethtool eth0
ethtool -i eth0
nmcli device status
```

On servers using Netplan, configuration lives in YAML under `/etc/netplan/`; apply changes with `netplan apply` in the lab. On RHEL systems, `nmcli` or interface files under `/etc/sysconfig/network-scripts/` are common.

## 5. Practical Examples

### Example 1 — Inventory interfaces and addresses

```bash
ip -br link show
ip -br addr show
```

The first command shows each interface and its administrative state. The second shows assigned addresses in CIDR notation.

### Example 2 — Find the service on a port

```bash
ss -tlnp | grep ':22'
```

This shows the process name and PID for the SSH listener. It requires appropriate privileges to display all owners.

### Example 3 — Add a lab address and route

```bash
sudo ip addr add 192.168.56.20/24 dev eth0
sudo ip route add 192.168.60.0/24 via 192.168.56.1 dev eth0
ip route get 192.168.60.10
```

These commands change lab state. Verify the chosen path with `ip route get` before testing with `ping`.

### Example 4 — Confirm the DNS resolver

```bash
resolvectl status | head -n 20
```

Illustrative output shows the current DNS servers per interface. A missing resolver explains a `Could not resolve host` error.

### Example 5 — Detect link problems

```bash
ethtool eth0 | grep -E "Speed|Duplex|Link detected"
```

A `Link detected: no` result points to a cable, switch port, or virtual interface issue.

## 6. Output Format

Illustrative `ip -br addr show` output:

```text
lo               UNKNOWN        127.0.0.1/8 ::1/128
eth0             UP             192.168.56.10/24 fe80::a00:27ff:fe4e:1/64
```

Illustrative `ss -tuln` output:

```text
Netid  State   Recv-Q  Send-Q  Local Address:Port  Peer Address:Port
tcp    LISTEN  0       128     0.0.0.0:22          0.0.0.0:*
udp    UNCONN  0       0       127.0.0.53:53       0.0.0.0:*
```

Columns show protocol, state, queue sizes, local endpoint, and peer endpoint. All values are synthetic.

## 7. Common Errors

| Error | Cause | Fix |
|---|---|---|
| `ip: command not found` | iproute2 not installed | Install iproute2 in the lab |
| `Cannot find device "eth0"` | Interface name differs | List interfaces with `ip -br link show` |
| `RTNETLINK answers: File exists` | Address or route already present | Use a different value or delete first |
| `Network is unreachable` | No matching route | Check `ip route show` |
| `ss -p` shows no process names | Missing privilege | Use authorized elevation in the lab |
| `INCOMPLETE` neighbour entry | ARP or Neighbor Discovery failed | Check the address and link |
| DNS lookup fails | Resolver misconfigured | Inspect `resolvectl status` and `/etc/resolv.conf` |
| `Link detected: no` | Physical or virtual link down | Check the cable or VM network setting |

## 8. Troubleshooting

1. List interfaces and addresses with `ip -br link show` and `ip -br addr show`.
2. Confirm the interface is `UP`.
3. Check the subnet and prefix with [[Subnetting-Cheat-Sheet]].
4. Check the routing table and use `ip route get`.
5. Ping the gateway, then a remote lab host.
6. Check neighbours with `ip neigh show`.
7. Check DNS with `dig` as described in [[DNS-Cheat-Sheet]].
8. Inspect listeners with `ss -tulnp`.
9. Check link properties with `ethtool`.
10. Record each command and output in the lab notes.

## 9. Security Considerations

- Adding an address or route can bypass lab segmentation. Document every change.
- Promiscuous capture and interface changes require authorization.
- Do not disable firewall rules to make a lab service work without understanding the rule.
- A listener bound to `0.0.0.0` is reachable from every interface; bind to loopback when only local access is needed.
- Avoid storing real credentials in network configuration files.
- Use documentation ranges from RFC 5737 in written examples.
- Check both IPv4 and IPv6. A dual-stack host has two paths and two policy surfaces.
- Restore the original configuration after the lab.

## 10. Related Notes

- [[Routing-Cheat-Sheet]] — route selection and next hops.
- [[Subnetting-Cheat-Sheet]] — prefix calculation.
- [[IPv4-IPv6-Cheat-Sheet]] — address families.
- [[Process-Management-Cheat-Sheet]] — `ss -p` process ownership.
- [[tcpdump-Cheat-Sheet]] — capture on the interface being configured.

## 11. Network Namespaces

A useful namespace exercise is to create two namespaces, connect them with a virtual Ethernet pair, assign addresses in a lab-only subnet, and verify reachability with `ping` from one namespace to the other. This demonstrates that routing and neighbour discovery work independently inside each stack. Remove the namespaces when the exercise ends so that host networking is unchanged.

Persisting a namespace configuration requires extra steps. Changes made with `ip` are lost at reboot unless they are written into the distribution's network configuration. NetworkManager profiles, Netplan YAML files, or interface files serve that purpose. Write the configuration to disk only after the same result has been achieved interactively; this prevents a boot-time failure from leaving the lab host offline.

A network namespace is an isolated copy of the network stack. It has its own interfaces, addresses, routes, and firewall rules. Namespaces are the foundation of container networking and are useful in a lab because two namespaces on one host can simulate two machines without extra virtual machines.

```bash
sudo ip netns add labns
sudo ip link add veth0 type veth peer name veth1
sudo ip link set veth1 netns labns
sudo ip netns exec labns ip -br addr show
sudo ip netns del labns
```

The commands create a namespace, a virtual Ethernet pair, move one end into the namespace, inspect it, and remove the namespace. The `-n NETNS` option on `ip` is a shortcut for `ip netns exec NETNS ip ...`, as confirmed by the fetched manual page. These commands change host state and must be used only in a lab.

Namespaces matter for troubleshooting because a process inside a container sees a different routing table and different neighbours from the host. A command run in the host namespace is not equivalent to the same command inside the container. Use `nsenter` or `ip netns exec` to inspect the correct context.

A final lab checklist: confirm the interface name, confirm the address and prefix, confirm the route, confirm DNS, confirm the listener, confirm the neighbour, and confirm link properties. Working in this order prevents the common mistake of changing DNS settings when the link is down. Record each observed value so the topology can be reconstructed later.

## References

- [ip(8) manual page](https://man7.org/linux/man-pages/man8/ip.8.html) — Linux man-pages project. Fetched 2026-11-27. Confirmed the command form, objects, options, abbreviations, and examples.
- [ss(8) manual page](https://man7.org/linux/man-pages/man8/ss.8.html) — Linux man-pages project. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
- [ethtool(8) manual page](https://man7.org/linux/man-pages/man8/ethtool.8.html) — Linux man-pages project. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
- [resolvectl(1) manual page](https://man7.org/linux/man-pages/man1/resolvectl.1.html) — Linux man-pages project. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
- [NetworkManager nmcli documentation](https://networkmanager.dev/docs/api/latest/nmcli.html) — NetworkManager project. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
