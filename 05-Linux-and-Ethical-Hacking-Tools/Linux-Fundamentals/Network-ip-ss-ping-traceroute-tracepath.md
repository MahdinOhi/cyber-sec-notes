---
title: Network Commands - ip, ss, ping, traceroute, tracepath
aliases:
  - ip command
  - ss command
  - ping command
  - traceroute command
  - tracepath command
tags:
  - linux
  - command-reference
  - networking
  - diagnostics
type: command-reference
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Network Commands: ip, ss, ping, traceroute, tracepath

> [!info]+ Key idea
>
> `ip` configures and inspects interfaces, routes, and addresses, `ss` lists sockets, `ping` tests reachability with ICMP echoes, and `traceroute` and `tracepath` map the path packets take. They answer "how is this host networked?" and "where does communication break?".

These commands operate at different layers. `ip` works on the network configuration of the host itself. `ss` reports transport-layer sockets (TCP and UDP endpoints). `ping` and the traceroutes send probe packets and observe replies, testing the path through the network. Together they form the basic toolkit for network troubleshooting and for the early stages of authorized lab reconnaissance.

An IP address is a numerical label for a host on a network, for example `192.168.56.10`. A subnet mask or prefix length (such as `/24`) defines which part of the address identifies the network. A route is a rule that says which interface or gateway to use to reach a destination. A socket is one end of a network connection, identified by an address and a port.

```mermaid
flowchart TD
    CFG["Local configuration"] --> IP["ip - addresses and routes"]
    SK["Transport endpoints"] --> SS["ss - listening sockets"]
    PKT["Probe packets"] --> PING["ping - reachability"]
    PKT --> TR["traceroute and tracepath - path discovery"]
```

The diagram separates configuration, local endpoints, and active probing. Start with `ip` and `ss` to understand the local host, then use probing tools to test the network.

---

## ip

Purpose. `ip` is the modern Linux tool for managing network interfaces, addresses, routes, and related objects. It is part of the `iproute2` package and replaced the older `ifconfig` and `route` commands from the `net-tools` package. Its security importance lies in the fact that changing addresses or routes can redirect traffic, so it must be used deliberately.

Syntax.

```text
ip [OPTIONS] OBJECT { COMMAND | help }
```

Common objects are `link` (network interfaces), `addr` (addresses), `route` (routing table entries), `neigh` (neighbour or ARP cache), `rule` (policy routing rules), and `netns` (network namespaces).

Important options and subcommands.

- `ip link show` / `ip link`: list interfaces with their state and MAC addresses.
- `ip addr show` / `ip address`: list addresses assigned to interfaces.
- `ip route show` / `ip route`: display the routing table.
- `ip neigh show`: display the neighbour cache, which maps IP addresses to link-layer (MAC) addresses on the local network.
- `-s` / `-stats`: show additional statistics.
- `-4` / `-6`: restrict output to IPv4 or IPv6.
- `-br` / `-brief`: produce a compact one-line-per-interface summary.
- `-j` / `-json` (newer iproute2): output JSON for scripting.
- `ip link set DEV up|down`: enable or disable an interface. Requires root.
- `ip addr add ADDRESS/prefix dev DEV`: add an address. Requires root.
- `ip addr del ADDRESS/prefix dev DEV`: remove an address. Requires root.
- `ip route add DEST via GATEWAY dev DEV`: add a route. Requires root.
- `ip route del DEST`: remove a route. Requires root.
- `ip netns add NAME` and `ip netns exec NAME COMMAND`: create and use network namespaces, which are isolated network stacks used by containers and labs.

Arguments. An object, a command, and object-specific arguments. `ip help` lists objects; `ip OBJECT help` lists commands for that object.

Privileges. Viewing requires no special privileges. Changing interfaces, addresses, or routes requires root or the `CAP_NET_ADMIN` capability (a fine-grained privilege that permits network administration).

Expected output (illustrative). An abbreviated `ip -br addr` output looks like:

```text
lo               UNKNOWN        127.0.0.1/8 ::1/128
enp0s3           UP             192.168.56.10/24 fe80::a00:27ff:fe4e:1b2c/64
```

A routing table from `ip route` might show:

```text
default via 192.168.56.1 dev enp0s3 proto dhcp src 192.168.56.10 metric 100
192.168.56.0/24 dev enp0s3 proto kernel scope link src 192.168.56.10
```

The default route is used for destinations not covered by a more specific route.

Practical examples.

```bash
ip -br addr
ip link show
ip -4 route
ip neigh show
ip -s link show enp0s3
sudo ip link set enp0s3 up
sudo ip addr add 192.168.56.50/24 dev enp0s3
sudo ip netns add labns
```

Use lab ranges such as `192.168.56.0/24` when adding test addresses. Always snapshot a VM before changing its network configuration, because a wrong address can cut off remote access.

Common errors.

- `ip: command not found`: install `iproute2`. On minimal systems, `ifconfig` from `net-tools` may be present instead, but it is deprecated on Linux.
- `RTNETLINK answers: Operation not permitted`: you need root or `CAP_NET_ADMIN`.
- `RTNETLINK answers: File exists`: the address or route already exists.
- `Cannot find device "eth0"`: interface names on modern Linux are predictable names such as `enp0s3`, not `eth0`. List them with `ip link`.
- Losing connectivity after changing an address: the old address was removed or the default route was changed. Fix it from the console, not over SSH.

Security implications. Control over `ip` means control over network identity and traffic flow. An attacker with `CAP_NET_ADMIN` can create interfaces, change routes, redirect traffic through a malicious gateway, or spoof addresses. Defensively, limit who has this capability and audit changes to routing tables. `ip neigh` can reveal devices on the local segment and is useful for spotting unexpected neighbours, but the ARP cache is unauthenticated and can be poisoned, so do not treat it as authoritative. Network namespaces provide isolation for labs and containers, but they also offer an attacker a place to hide traffic. Avoid making changes to interfaces on systems outside your authorized lab.

Verification. Confirm an address with `ip -4 addr show dev INTERFACE` and connectivity with `ping -I INTERFACE TARGET`. Check the active route with `ip route get DESTINATION`, which shows exactly which path the kernel would use. Compare with `/proc/net/route` for raw data.

Related commands. `ss` shows sockets. `ifconfig` and `route` are the deprecated predecessors. `ethtool` inspects hardware settings. `arp` is the older neighbour tool. `resolvectl` manages DNS settings. `nmcli` controls NetworkManager.

Implementation differences. `ip` is Linux-specific and belongs to `iproute2`; it does not exist on BSD or macOS, which use `ifconfig` and `route`. BusyBox provides a limited `ip` applet in some builds, often supporting only `addr`, `link`, and `route` with a subset of options. Output format and the `-j`/`-br` options depend on iproute2 version; check `ip -V`. Predictable interface names are a systemd/udev convention rather than a kernel requirement.

---

## ss

Purpose. `ss` displays information about sockets, including TCP and UDP endpoints, listening ports, and established connections. The name stands for "socket statistics". It is part of `iproute2` and replaced `netstat` from `net-tools`. It is faster than netstat because it reads socket information directly from the kernel.

Syntax.

```text
ss [OPTION]... [FILTER]
```

Important options.

- `-t` / `--tcp`: show TCP sockets.
- `-u` / `--udp`: show UDP sockets.
- `-l` / `--listening`: show only listening sockets.
- `-a` / `--all`: show all sockets, including listening and established.
- `-n` / `--numeric`: show numeric addresses and ports instead of resolving names.
- `-p` / `--processes`: show the process ID and name using each socket. Requires root for other users' processes.
- `-e` / `--extended`: show extended information such as inode numbers and memory usage.
- `-s` / `--summary`: print a summary of socket counts by state rather than individual sockets.
- `-4` / `-6`: restrict to IPv4 or IPv6.
- `-i` / `--info`: show TCP internal information such as congestion window and retransmissions.
- `-o` / `--options`: show timer information.
- `-r` / `--resolve`: attempt to resolve addresses to names, the opposite of `-n`.
- `-H` / `--no-header`: omit the header line, useful in scripts.
- FILTER expressions: `dport = :22`, `sport = :80`, `dst = 192.168.56.10`, and combinations with `and` or `or`.

Arguments. Optional filters. With no options, `ss` lists established non-listening TCP sockets.

Privileges. Listing sockets is allowed for all users, but process information from `-p` for other users' sockets requires root.

Expected output (illustrative). A listening-socket listing looks like:

```text
State   Recv-Q  Send-Q  Local Address:Port  Peer Address:Port  Process
LISTEN  0       128     0.0.0.0:22         0.0.0.0:*
LISTEN  0       128     127.0.0.1:5432     0.0.0.0:*
```

`0.0.0.0` means the socket listens on all IPv4 interfaces, while `127.0.0.1` means it is reachable only locally. An established connection shows the remote address in the Peer column.

Practical examples.

```bash
ss -tuln
ss -ltnp
ss -ta
ss -uap
ss -s
ss -tnp 'dport = :443'
ss -ti
```

The first command, `ss -tuln`, is the standard quick inventory of listening TCP and UDP ports. Adding `-p` with root shows which process owns each port. The filter example shows connections to destination port 443.

Common errors.

- `ss: command not found`: install `iproute2`.
- No process names in `-p` output: you need root to see other users' processes.
- Confusing `Recv-Q` and `Send-Q`: for listening sockets they show the current length of the accept queue; large or growing values can indicate a service under load or a SYN flood.
- Expecting netstat syntax: `ss` filters use a different expression language, and some netstat flags such as `-p` differ in meaning.
- Resolving names causing delays: add `-n` to avoid DNS lookups.

Security implications. `ss` is essential for detecting unexpected listeners, which may indicate a backdoor or a misconfigured service. A socket bound to `0.0.0.0` is reachable from the network, while one bound to `127.0.0.1` is not, a crucial distinction during hardening. Attackers use `ss` to find services and to check whether their own listener is active. Established connections to unknown external addresses can indicate command-and-control traffic. Because `-p` reveals process names, restrict access to that information where appropriate. In labs, compare the listening-port inventory against an approved baseline.

Verification. Cross-check with `lsof -i` and with `netstat -tulpn` if netstat is installed. Confirm a listener by connecting to it from the same private lab network with `nc -vz HOST PORT`. Compare with `/proc/net/tcp` for raw socket data.

Related commands. `netstat` is the deprecated predecessor. `lsof -i` shows sockets with files. `ip` for interface and address configuration. `nmap` for remote port scanning in authorized labs. `fuser -n tcp PORT` identifies a process by port.

Implementation differences. `ss` is Linux-specific and part of iproute2. BSD and macOS use `netstat` and `sockstat` instead. BusyBox provides a limited `ss` in some builds. Filter syntax, `-j`/JSON output, and options such as `-i` depend on iproute2 version. Use `ss -V` to check the version before relying on newer options.

---

## ping

Purpose. `ping` tests whether a host is reachable over the network by sending ICMP echo request packets and reporting the replies. ICMP (Internet Control Message Protocol) is a supporting protocol used for diagnostics and error reporting. `ping` measures round-trip time, packet loss, and duplicate packets, making it the first test when connectivity fails.

Syntax.

```text
ping [OPTION]... DESTINATION
```

Important options.

- `-c N`: send N packets and stop. Without this, ping runs until interrupted, so always use `-c` in scripts.
- `-i SECONDS`: wait SECONDS between packets. Ordinary users are usually limited to one second or more.
- `-W SECONDS`: set the time to wait for a response.
- `-s BYTES`: set the number of data bytes in each packet.
- `-I INTERFACE` or `-I ADDRESS`: choose the outgoing interface or source address. Useful on multi-homed hosts.
- `-q` / `--quiet`: print only the summary, suppressing per-packet lines.
- `-4` / `-6`: force IPv4 or IPv6.
- `-n`: numeric output only, avoiding reverse DNS lookups.
- `-p PATTERN`: fill packet data with a specified hex pattern, useful for testing data corruption.
- `-f` / `--flood`: flood mode, sending packets rapidly. Requires root and should never be used outside a controlled lab because it can act as a denial of service.
- `-R` (IPv4): record the route, though most routers ignore this option.

Arguments. A destination, which may be an IP address or a hostname. If a hostname is given, ping resolves it first.

Privileges. Sending ICMP echo requests does not require root on Linux because ping uses a datagram socket with special kernel support. Flood mode and some raw-socket variants require root. Many hosts and firewalls block ICMP, so a failed ping does not prove a host is down.

Expected output (illustrative). A four-packet run produces per-packet lines and a summary:

```text
PING 192.168.56.10 (192.168.56.10) 56(84) bytes of data.
64 bytes from 192.168.56.10: icmp_seq=1 ttl=64 time=0.42 ms
64 bytes from 192.168.56.10: icmp_seq=2 ttl=64 time=0.38 ms

--- 192.168.56.10 ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3064ms
rtt min/avg/max/mdev = 0.380/0.412/0.451/0.027 ms
```

The `ttl` value is the time to live, decremented by each router; it can hint at the number of hops. `mdev` is the mean deviation of the round-trip times.

Practical examples.

```bash
ping -c 4 192.168.56.10
ping -c 3 -q 8.8.8.8
ping -c 2 -I enp0s3 192.168.56.1
ping -6 -c 3 2001:db8::1
ping -c 1 -W 2 192.168.56.99
```

Only use private lab ranges such as `192.168.56.0/24` for discovery exercises. Do not sweep public address ranges; that is outside authorized scope and may be illegal.

Common errors.

- `ping: unknown host`: DNS resolution failed. Test with `dig` from [[DNS-and-Web-dig-nslookup-host-curl-wget]] and check `/etc/resolv.conf`.
- `ping: sendmsg: Operation not permitted`: a restrictive firewall or security module is blocking the socket.
- 100 percent packet loss: the host may be down, ICMP may be blocked, or a firewall may be dropping requests. A failed ping is not conclusive.
- Forgetting `-c`: ping runs forever. Press `Ctrl+C`.
- Duplicate packets or out-of-order sequence numbers: usually a network path problem or multiple interfaces responding.

Security implications. ping is a double-edged discovery tool. It is a simple way to confirm that a lab host is alive, but many security policies block ICMP precisely to reduce reconnaissance. Attackers use ping sweeps to map networks, so defenders monitor for unusual volumes of ICMP echo requests. Flood mode can be a denial-of-service tool and must never be used outside a controlled lab. Because ICMP can be used for covert channels and tunneling, allow it only where needed. In authorized labs, record which hosts respond and note that a non-response is not proof of absence.

Verification. Confirm reachability with a TCP-based test such as `nc -vz HOST PORT` or `curl` to a known service. Check the ARP cache after a local ping with `ip neigh show`. Use `ping -R` or `traceroute` to inspect the path. Compare results from another source host to rule out local firewall rules.

Related commands. `traceroute` and `tracepath` map the path. `arping` tests reachability at the link layer. `mtr` combines ping and traceroute continuously. `fping` pings many hosts efficiently. `dig` resolves names. `nc` tests TCP ports.

Implementation differences. The `ping` from `iputils` on Linux supports `-c`, `-i`, `-W`, `-I`, `-q`, `-4`, `-6`, `-p`, and `-f`. BusyBox `ping` supports a smaller set, often `-c`, `-i`, `-s`, `-W`, and `-q`, and may not support `-I` by interface name. BSD and macOS `ping` use `-c`, `-i`, `-t` for TTL, and `-o` for quiet mode rather than `-q` in some versions. The unprivileged behaviour differs: some systems require root for raw ICMP sockets. Always prefer `-c` and numeric output for portability.

---

## traceroute

Purpose. `traceroute` discovers the sequence of routers that packets pass through to reach a destination. It works by sending packets with gradually increasing time-to-live (TTL) values. Each router decrements the TTL and, when it reaches zero, sends back an ICMP time-exceeded message that reveals the router's address. By starting at TTL 1 and increasing, the tool learns each hop in order.

Syntax.

```text
traceroute [OPTION]... DESTINATION [PACKETLEN]
```

Important options.

- `-n`: show numeric addresses instead of resolving hostnames, which speeds up output.
- `-m N` / `--max-hops=N`: set the maximum number of hops, 30 by default.
- `-q N` / `--queries=N`: send N probes per hop, three by default.
- `-w SECONDS` / `--waittime=SECONDS`: set the time to wait for a reply.
- `-I` / `--icmp`: use ICMP echo probes instead of UDP. Useful when UDP is filtered.
- `-T` / `--tcp`: use TCP SYN probes, useful when ICMP and UDP are blocked but a TCP port is reachable.
- `-p PORT` / `--port=PORT`: set the destination port for UDP or TCP probes.
- `-s ADDRESS` / `--source=ADDRESS`: choose the source address.
- `-i INTERFACE` / `--interface=INTERFACE`: choose the outgoing interface.
- `-F` / `--dont-fragment`: set the don't-fragment bit in probe packets.
- `-f N` / `--first-hop=N`: start at hop N instead of 1, which can skip known early hops.

Arguments. A destination and an optional packet length.

Privileges. No special privileges are needed; traceroute uses unprivileged UDP or ICMP sockets on Linux. Firewalls often block the reply messages, causing partial results.

Expected output (illustrative). Each hop line lists the routers that replied and the round-trip times of the probes:

```text
 1  192.168.56.1  0.512 ms  0.489 ms  0.472 ms
 2  10.0.0.1      4.120 ms  3.980 ms  4.050 ms
 3  * * *         Request timed out.
```

An asterisk means no reply arrived within the wait time. A hop that shows stars for all probes may be a router that does not send ICMP time-exceeded messages, not necessarily a failure.

Practical examples.

```bash
traceroute -n 192.168.56.10
traceroute -m 15 10.0.0.5
traceroute -I -n 192.168.56.1
traceroute -T -p 443 192.168.56.20
traceroute -q 1 -w 1 10.0.0.1
```

Use `-I` or `-T` when default UDP probes are filtered. Only traceroute destinations inside your authorized lab or systems you are permitted to test.

Common errors.

- All hops showing stars: firewalls are dropping probes or replies. Try `-I` or `-T`, or accept that the path cannot be mapped.
- Very slow output: the default wait time and three queries per hop take time. Reduce with `-q 1 -w 1` for quick checks.
- `traceroute: command not found`: install the `traceroute` package.
- Misreading star hops as outages: they often reflect filtering policy rather than failure.
- Large packet length causing fragmentation: keep the default unless you are deliberately testing MTU behaviour.

Security implications. traceroute reveals network topology, which is valuable during authorized reconnaissance and equally valuable to attackers. Many organisations filter ICMP time-exceeded messages or rate-limit them specifically to hinder topology discovery. The tool sends multiple probes to each hop, so a traceroute across a sensitive network can look like scanning; stay within scope. Some implementations can be used to discover firewall rules based on which probe types get replies. In labs, map the path to a target VM and record it as part of the network diagram.

Verification. Compare with `tracepath`, which needs no raw sockets and uses a slightly different method. Check the reverse path with `traceroute` from the target if you control it. Use `ping -R` where supported, and `mtr` for a continuous view. Confirm final-hop identity with `dig -x ADDRESS` for reverse DNS.

Related commands. `tracepath` is a simpler alternative that does not need root. `mtr` combines traceroute and ping. `ping` tests reachability. `dig` resolves names. `ip route` shows local routes. `nmap --traceroute` performs traceroute during a scan in authorized labs.

Implementation differences. Linux `traceroute` (iputils or the GNU/traceroute package) supports `-I`, `-T`, `-p`, `-q`, `-m`, and `-w`. BSD `traceroute` uses similar flags but may use `-P` to select the protocol instead of separate `-I` and `-T` flags. BusyBox `tracepath` and `traceroute` applets exist in some builds with a reduced option set. macOS `traceroute` supports `-I`, `-P`, `-q`, `-m`, and `-w`. Check local help before relying on a specific probe type.

---

## tracepath

Purpose. `tracepath` discovers the path to a destination without requiring root privileges or special options. It is simpler than traceroute and uses UDP packets with increasing TTL, automatically using the path MTU discovery mechanism. Its main advantages are availability on minimal systems and no need for any flags to get a useful result.

Syntax.

```text
tracepath [OPTION]... DESTINATION
```

Important options.

- `-n`: show numeric addresses only, avoiding reverse DNS lookups.
- `-b` / `-l`: print both the local and remote addresses at each hop.
- `-m N` / `--max-hops=N`: limit the number of hops.
- `-p PORT` / `--port=PORT`: set the destination UDP port, 33434 by default.
- `--mtu N` (iputils): set the initial maximum transmission unit.

Arguments. A destination hostname or IP address.

Privileges. No special privileges. Unlike traceroute, tracepath is designed to work entirely with unprivileged sockets.

Expected output (illustrative). A trace to a lab host might look like:

```text
 1?: [LOCALHOST]                      pmtu 1500
 1:  192.168.56.1                    0.412ms
 1:  192.168.56.1                    0.389ms
 2:  10.0.0.5                        3.950ms reached
     Resume: pmtu 1500 hops 2 back 2
```

The `pmtu` value is the path maximum transmission unit, the largest packet that can travel without fragmentation. Stars or `?:` indicate hops that did not reply.

Practical examples.

```bash
tracepath 192.168.56.10
tracepath -n 10.0.0.5
tracepath -b 192.168.56.1
tracepath -m 10 10.0.0.1
```

The `-n` form is the fastest because it skips reverse DNS, which can be slow or misleading in labs without a DNS server.

Common errors.

- No replies beyond the first hop: a firewall is blocking the probes or replies.
- `tracepath: command not found`: install `iputils-tracepath` on Debian-based systems or the equivalent package.
- Confusing the two lines per hop: tracepath sends two probes per TTL, so a hop may appear twice.
- Assuming the returned MTU applies in both directions: path MTU can differ between directions.

Security implications. Like traceroute, tracepath reveals topology and should be used only within authorized scope. It sends UDP probes to a high port, so it may be less likely to be filtered than ICMP-based methods, but it still generates traffic that can be detected. Its value in defense is confirming expected paths and detecting unexpected MTU changes that might indicate a man-in-the-middle device. Use private lab ranges for practice and record results as part of the lab network diagram.

Verification. Compare with `traceroute -n` to the same destination and with `ping -s` tests at different packet sizes to confirm the path MTU. Use `ip route get DESTINATION` to confirm the first hop the kernel expects.

Related commands. `traceroute` offers more probe types. `mtr` provides continuous tracing. `ping` with `-s` and the don't-fragment bit tests MTU directly. `ip route` shows local routing. `pathmtu` tools on some platforms do similar tests.

Implementation differences. `tracepath` comes from iputils on Linux and is available in BusyBox in some builds with fewer options. BSD systems generally do not ship tracepath; use traceroute there. The `-b`, `--mtu`, and `-p` options depend on version. Output format differs between iputils and BusyBox, so avoid parsing it strictly.

---

## Cross-cutting notes for this group

Troubleshooting order. Start with `ip -br addr` and `ip route` to verify local configuration, then `ss -tuln` to check local services, then `ping -c 3` to test reachability, and finally traceroute or tracepath to locate where the path fails. This order separates local misconfiguration from remote problems.

Name resolution. `ping`, `traceroute`, and `tracepath` accept hostnames and will resolve them first. Use numeric output (`-n`) when diagnosing DNS or when you want to avoid generating lookups. DNS tools are covered in [[DNS-and-Web-dig-nslookup-host-curl-wget]].

Authorized-lab framing. All probing tools generate traffic. Use them only against hosts in private lab ranges such as `192.168.56.0/24`, `10.0.0.0/24`, or `172.16.0.0/16`, or systems you own and are authorized to test. Never sweep public address spaces, never use flood mode outside a controlled lab, and record the scope before starting. Snapshot VMs before changing network configuration.

## Related commands

- [[DNS-and-Web-dig-nslookup-host-curl-wget]] for name resolution and application-layer tests.
- [[Netcat-and-tcpdump-Commands]] for direct TCP/UDP testing and packet capture.
- [[Process-Info-top-htop-ps-lsof-vmstat-iostat-dmesg]] for correlating sockets with processes via `lsof -i`.
- [[System-Info-uname-hostnamectl-uptime-free-df-du]] for the system baseline.

## References

- [iproute2 documentation and source](https://www.kernel.org/pub/linux/utils/net/iproute2/) — Linux kernel organisation, current. Accessed 2026-11-25.
- [Linux man-pages: ip(8)](https://man7.org/linux/man-pages/man8/ip.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Linux man-pages: ss(8)](https://man7.org/linux/man-pages/man8/ss.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [iputils project documentation](https://github.com/iputils/iputils) — iputils contributors, current. Accessed 2026-11-25.
- [traceroute(8) manual page](https://man7.org/linux/man-pages/man8/traceroute.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [RFC 792: Internet Control Message Protocol](https://www.rfc-editor.org/rfc/rfc792) — IETF, 1981. Accessed 2026-11-25.
- [BusyBox command list](https://busybox.net/downloads/BusyBox.html) — BusyBox Project, current. Accessed 2026-11-25.
- [Red Hat documentation: configuring IP networking with ip](https://docs.redhat.com/) — Red Hat, current. Accessed 2026-11-25.
