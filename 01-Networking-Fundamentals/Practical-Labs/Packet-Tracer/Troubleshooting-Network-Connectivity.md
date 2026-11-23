---
title: Troubleshooting Network Connectivity
aliases:
  - Network Troubleshooting Lab
  - Connectivity Fault Lab
tags:
  - networking
  - packet-tracer
  - lab
  - troubleshooting
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Troubleshooting Network Connectivity

> [!info]+ Key idea
>
> Network troubleshooting is a disciplined walk up the layers: confirm the cable, confirm the IP settings, confirm ARP, confirm routing, and only then suspect policy. This lab gives you a repeatable process and a fault table for diagnosing a broken three-network topology.

The process follows the [[OSI-Model]] bottom-up and assumes the theory from [[Static-Routing]], [[ARP-and-MAC-Resolution]], [[ICMP]], and [[Routing-Tables]] is already familiar. The final lab in the sequence, it turns everything you built into a diagnostic skill.

## Objective

Apply a layer-by-layer troubleshooting method to a faulty multi-router topology, identify the root cause of a connectivity failure using `show` and `ping` commands, and apply the correct fix.

## Prerequisites

Theory notes already read:

- [[OSI-Model]] and [[Physical-Layer]] — the layer order used by the method.
- [[Static-Routing]], [[Routing-Tables]], and [[Routing-Fundamentals]] — route entries and next hops.
- [[ARP-and-MAC-Resolution]] and [[ARP]] — local address resolution.
- [[ICMP]] — what `ping` and `tracert` actually measure.
- [[Subnetting-Fundamentals]] and [[Default-Gateway]] — address and gateway mistakes.
- [[Static-IP-Configuration]] and [[Static-Routing]] — the topology reused here.
- [[Common-Network-Service-Misconfigurations]] — how configuration errors appear in practice.

Software needed: Cisco Packet Tracer 8.x with the NetAcad account described in [[Introduction-to-Cisco-Packet-Tracer]]. Bring `PT-Lab09.pkt` from [[Static-Routing]] or rebuild the topology from its addressing table.

## Lab Environment

The faults you introduce are contained in the simulation file. Clearing an ARP cache or removing a route affects only the virtual devices in this lab.

> [!warning]+ Lab-only commands
>
> Commands such as `clear arp-cache` and `no ip route` are safe here because the devices are simulated and isolated. On a production network, changing routes or ACLs can interrupt real users. Always get authorisation and make changes in a maintenance window.

Addressing table for the working topology:

| Device | Interface | IP address | Gateway |
|---|---|---|---|
| PC1 | FastEthernet0 | 172.16.1.10/24 | 172.16.1.1 |
| R1 | GigabitEthernet0/0 | 172.16.1.1/24 | not applicable |
| R1 | GigabitEthernet0/1 | 172.16.2.1/24 | not applicable |
| R2 | GigabitEthernet0/0 | 172.16.2.2/24 | not applicable |
| R2 | GigabitEthernet0/1 | 172.16.3.1/24 | not applicable |
| PC2 | FastEthernet0 | 172.16.3.10/24 | 172.16.3.1 |

```mermaid
flowchart LR
    PC1["PC1<br/>172.16.1.10/24<br/>GW 172.16.1.1"] -->|"straight-through"| R1["R1<br/>Gi0/0 172.16.1.1<br/>Gi0/1 172.16.2.1"]
    R1 -->|"crossover 172.16.2.0/24"| R2["R2<br/>Gi0/0 172.16.2.2<br/>Gi0/1 172.16.3.1"]
    R2 -->|"straight-through"| PC2["PC2<br/>172.16.3.10/24<br/>GW 172.16.3.1"]
    FAULT["Symptom: PC1 cannot ping PC2"] -.-> R1
```

The dashed box is the symptom, not a device. The job of the method below is to locate which link in the path is actually broken.

## Step-by-Step Procedure

Follow these stages in order. Do not skip ahead to routing until the earlier stages are clean.

### Stage 1: Physical layer

1. Look at the link lights on every port in the path. A light that is off or amber means no signal. Check that the cable type is correct: straight-through between unlike devices, crossover between like devices.

2. On each router, run `show ip interface brief`. An interface showing `administratively down` has been shut down; an interface showing `down/down` has no carrier signal.

3. If an interface is administratively down, enter interface configuration mode and type `no shutdown`. If it is down/down, replace the cable or choose the correct port.

### Stage 2: IP configuration

4. On each PC, run `ipconfig`. Confirm address, mask, and gateway against the table above.

5. On each router, compare `show ip interface brief` with the table. A mistyped address or mask is just as disabling as a missing cable.

6. Ping each device's own address from the device itself where possible, then ping the directly connected neighbour. Local failure points to configuration; remote failure points to routing.

### Stage 3: ARP and local delivery

7. From PC1, ping its gateway 172.16.1.1. If this fails while the link is up, inspect `arp -a` on PC1 and `show arp` on R1.

8. Look for an incomplete or wrong MAC mapping. If the mapping is stale, clear it with `arp -d *` on the PC and `clear arp-cache` on the router, then ping again.

9. Remember that ARP only works on the local link. It cannot resolve a remote address, so ARP failures point to a Layer 2 or local addressing fault, not a routing fault.

### Stage 4: Routing

10. On both routers, run `show ip route`. Confirm R1 has a static route to 172.16.3.0/24 via 172.16.2.2 and R2 has a static route to 172.16.1.0/24 via 172.16.2.1.

11. Check that each next hop is on a directly connected network. A next hop that is not reachable is useless, even if the route line exists.

12. Use `tracert 172.16.3.10` from PC1 to see where the path stops. A failure at the first hop suggests the PC gateway; a failure at the second suggests R1's route.

### Stage 5: Policy and ACLs

13. If all earlier stages are clean but traffic still fails, inspect access control lists with `show access-lists` and check whether one is applied with `show running-config | include access-group`.

14. Look at the hit counts. A deny line whose counter increases during your test is strong evidence of the cause. Remove or adjust the ACL only after confirming the rule.

### Fault reference table

| Layer | Fault | Typical symptom | Command that isolates it | Fix |
|---|---|---|---|---|
| Physical | Wrong or missing cable | Link light off; no interface traffic | `show ip interface brief` shows `down/down` | Replace with correct straight-through or crossover cable |
| Physical | Interface shut down | Link light off; `administratively down/down` | `show ip interface brief` | Enter the interface and type `no shutdown` |
| IP config | Wrong PC address or mask | Cannot ping own gateway; `ipconfig` values differ from plan | `ipconfig` on the PC | Correct address and mask in Desktop > IP Configuration |
| IP config | Wrong or missing default gateway | Local pings work, remote pings fail | `ipconfig`; then ping a remote address | Set gateway to the local router address |
| ARP | Stale or wrong MAC mapping | Intermittent failure; `arp -a` shows an unexpected MAC | `arp -a` on PC, `show arp` on router | `arp -d *` on PC, `clear arp-cache` on router, then retest |
| Routing | Missing static route | `Destination host unreachable` from the router | `show ip route` has no `S` entry for the destination | Add `ip route <network> <mask> <next-hop>` |
| Routing | Wrong next-hop address | Ping times out at the router | `show ip route` shows a next hop outside connected networks | Correct the next hop to a neighbour's connected address |
| ACL | Deny rule blocks ICMP | All layers look healthy; deny counter increases | `show access-lists` and `show running-config | include access-group` | Remove or edit the offending ACL entry |

## Commands and Configuration

These are the diagnostic commands used in the five stages. They are read-only unless noted.

```bash
R1# show ip interface brief
R1# show interfaces gigabitEthernet 0/1
R1# show ip route
R1# show arp
R1# show access-lists
R1# show running-config | include access-group
R1# configure terminal
R1(config)# interface gigabitEthernet 0/1
R1(config-if)# no shutdown
R1(config-if)# exit
R1(config)# ip route 172.16.3.0 255.255.255.0 172.16.2.2
R1(config)# exit
R1# clear arp-cache
R1# copy running-config startup-config
```

On the PCs, use the Desktop > Command Prompt:

```text
C:\> ipconfig
C:\> ping 172.16.1.1
C:\> ping 172.16.3.10
C:\> tracert 172.16.3.10
C:\> arp -a
C:\> arp -d *
```

- `show ip interface brief` gives the fastest view of every interface, its address, and its status. It is always the first router command to run.
- `show interfaces gigabitEthernet 0/1` gives detailed counters and errors for one port. Increasing CRC or collision counters suggest a physical problem.
- `show ip route` shows the routing table. Look for `C` connected routes and `S` static routes, and verify the next hop of each `S` entry.
- `show arp` displays the router's IP-to-MAC mappings. An incomplete entry means resolution never completed.
- `show access-lists` lists ACL rules and hit counts. `show running-config | include access-group` reveals where an ACL is applied; the pipe character filters the output.
- `no shutdown` enables an administratively disabled interface. `ip route` adds or corrects a static route.
- `clear arp-cache` removes stale ARP entries on the router. `arp -d *` does the same on the PC. Both force fresh resolution and are safe in this lab.
- `ipconfig` reports the PC's address, mask, and gateway. `ping` tests reachability with ICMP Echo; `tracert` shows each router on the path. `arp -a` shows the local ARP cache.

> [!note]+ Debug with care
>
> Real IOS offers commands such as `debug ip icmp` to watch packets in real time. Packet Tracer supports only a limited subset of debug commands, so rely on `show` output and `ping` here. On real equipment, debug can consume CPU and should be used briefly and with permission.

## Expected Observations

- With the working topology, PC1 pings PC2 and `tracert` shows 172.16.1.1 and then 172.16.3.10.
- With a shut-down R1 GigabitEthernet0/1, `show ip interface brief` shows `administratively down`, the link light is off, and end-to-end ping fails. `no shutdown` restores it.
- With a missing static route on R1, local pings still succeed but PC1's ping to 172.16.3.10 fails. `show ip route` has no `S` entry for 172.16.3.0/24. Adding the route restores connectivity.
- With a wrong next hop, the route exists but pings time out. `show ip route` reveals a next hop that is not on a connected network.
- With a wrong PC gateway, PC1 can ping 172.16.1.1 only if the gateway is correct; when it is wrong, local switch traffic works but remote ping fails. `ipconfig` exposes the error immediately.
- With a deny ACL applied, every earlier check passes but `show access-lists` shows the deny counter increasing during the ping test.

## Explanation of Results

The layer order is not arbitrary. A cable fault prevents any signal, so no amount of routing configuration can fix it. An incorrect IP address prevents local delivery, so ARP never produces a useful mapping. A stale ARP entry sends frames to the wrong MAC address. A missing route leaves the router with no instruction for the destination. An ACL can discard a packet that was correctly addressed and correctly routed. Working bottom-up eliminates whole categories of cause at each step.

Ping results are especially informative when read carefully. `Destination host unreachable` usually means the local device has no route to the destination. `Request timed out` means the packet was sent but no reply came back, which can indicate a remote problem, a filtering rule, or a broken return path. Four clean replies confirm both directions of the path, because ping requires a request and a reply. This behaviour follows from ICMP as specified in the RFC listed in the References.

Traceroute extends the same idea by deliberately expiring packets at each hop, so the routers along the path identify themselves with ICMP Time Exceeded messages. That is why the failure point becomes visible. The technique is covered in [[Traceroute-and-Packet-Forwarding]] and [[ICMP]].

> [!tip]+ Change one thing at a time
>
> The most common troubleshooting mistake is changing several settings at once. If the network then works, you will not know which change fixed it, and the real cause may return. Change one variable, retest, and record the result.

## Learning Outcomes

- [ ] I can follow a bottom-up troubleshooting process from physical layer to policy.
- [ ] I can use `show ip interface brief` and link lights to find physical and interface faults.
- [ ] I can verify PC and router addressing with `ipconfig` and `show ip interface brief`.
- [ ] I can use `arp -a`, `show arp`, and `clear arp-cache` to resolve local delivery faults.
- [ ] I can use `show ip route` and `tracert` to locate missing or incorrect routes.
- [ ] I can check ACLs with `show access-lists` and `show running-config | include access-group`.
- [ ] I can match a symptom to a fault and apply the correct fix without guessing.

## References

- [Cisco Packet Tracer — Cisco Networking Academy](https://www.netacad.com/cisco-packet-tracer)
- [Cisco IOS IP Routing: Protocol-Independent Command Reference](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/iproute_pi/command/iri-cr-book.html)
- [RFC 792: Internet Control Message Protocol](https://www.rfc-editor.org/rfc/rfc792)
- [RFC 826: An Ethernet Address Resolution Protocol (ARP)](https://www.rfc-editor.org/rfc/rfc826)
- [Cisco IOS Configuration Fundamentals Command Reference](https://www.cisco.com/c/en/us/td/docs/ios/fundamentals/command/reference/cf_book.html)
