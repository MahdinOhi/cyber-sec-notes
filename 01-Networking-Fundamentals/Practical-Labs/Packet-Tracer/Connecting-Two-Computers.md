---
title: Connecting Two Computers
aliases:
  - PC to PC Lab
  - Crossover Cable Lab
tags:
  - networking
  - packet-tracer
  - lab
  - cisco
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Connecting Two Computers

> [!info]+ Key idea
>
> Two computers can talk without a switch, but only if they share the same subnet and are joined with the correct cable. This lab builds the smallest possible network: one crossover cable, two static IP addresses, and one successful ping.

The series starts with the simplest network so that each later device can be introduced one at a time. Read [[IPv4-Addressing]] and [[Subnetting-Fundamentals]] before this lab so that addresses and masks are familiar. The switch enters the picture in [[Basic-Switch-Configuration]] and the router in [[Router-Configuration]].

## Objective

Connect two PCs directly with a copper crossover cable, assign them addresses from 192.168.1.0/24, and verify with `ping` that they can exchange ICMP messages. You will also observe what happens when one address is changed to a different subnet.

## Prerequisites

Theory notes already read:

- [[IPv4-Addressing]] — what an IPv4 address is and why 32-bit addresses are written in dotted decimal.
- [[Subnetting-Fundamentals]] — how a subnet mask divides an address into network and host parts.
- [[Network-Address-and-Broadcast-Address]] — which addresses in a subnet cannot be assigned to a host.
- [[ICMP]] — the protocol that `ping` uses to test reachability.
- [[ARP-and-MAC-Resolution]] — how an IP address becomes a hardware address on the local link.
- [[Network-Devices]] and [[Introduction-to-Cisco-Packet-Tracer]] — device roles and the tool itself.

Software needed: Cisco Packet Tracer 8.x with a NetAcad account as described in [[Introduction-to-Cisco-Packet-Tracer]]. No real hardware and no network connection are required.

## Lab Environment

The entire lab is local simulation. The two PCs exist only inside Packet Tracer, and the cable between them is a modelled link. Nothing is sent to a real network.

> [!warning+] Simulator versus real hardware
>
> Packet Tracer draws a crossover cable as a dashed line and enforces the classic cabling rule: like devices use crossover, unlike devices use straight-through. Real network interface cards often support auto-MDIX, which automatically corrects the cable type, so a straight-through cable may also work on modern hardware. Learn the classic rule first; auto-MDIX is an enhancement, not a replacement for understanding it.

Addressing table:

| Device | Interface | IP address | Subnet mask | Default gateway |
|---|---|---|---|---|
| PC1 | FastEthernet0 | 192.168.1.1 | 255.255.255.0 | none needed |
| PC2 | FastEthernet0 | 192.168.1.2 | 255.255.255.0 | none needed |

Neither PC needs a default gateway because both hosts are on the same subnet. A gateway is only needed when traffic must leave the local network, as [[Default-Gateway]] explains.

```mermaid
flowchart LR
    PC1["PC1<br/>FastEthernet0<br/>192.168.1.1/24"] ---|"copper crossover"| PC2["PC2<br/>FastEthernet0<br/>192.168.1.2/24"]
```

The diagram shows a single link between two end devices. There is no switch and no router, so this is a peer-to-peer arrangement of the kind described in [[Peer-to-Peer-Architecture]].

## Step-by-Step Procedure

1. Start Packet Tracer and open a new file. Drag two PCs from End Devices onto the workspace. Label them PC1 and PC2.

2. Open the Connections palette. Select the copper crossover cable, the icon with a dashed line and crossed arrows. This is the correct choice because both ends are the same type of device. A straight-through cable would be wrong under the classic rule and Packet Tracer will show a link failure.

3. Click PC1, choose `FastEthernet0`, then click PC2 and choose `FastEthernet0`. Wait for the port indicators to turn green. If they stay amber, delete the cable and re-create it with the crossover icon.

4. Click PC1, open the Desktop tab, and choose IP Configuration. Select Static, enter IP address `192.168.1.1` and subnet mask `255.255.255.0`. Leave the default gateway blank. Close the window.

5. Click PC2 and repeat: IP address `192.168.1.2`, subnet mask `255.255.255.0`, no gateway.

6. On PC1, open Desktop > Command Prompt. Type `ipconfig` to confirm the address and mask were applied.

7. From the same command prompt, type `ping 192.168.1.2`. You should receive four replies.

8. On PC1's command prompt, type `arp -a`. The ARP cache should now contain an entry mapping 192.168.1.2 to a MAC address.

9. Create two deliberate faults. First, change PC2's address to `192.168.2.2` with the same mask and ping it from PC1; the ping fails because PC2 is in a different subnet. Restore PC2 to `192.168.1.2`. Second, change PC2 to `192.168.1.130` with mask `255.255.255.128` and ping again. PC1 with a /24 mask treats .130 as local, but PC2 with a /25 mask treats PC1 as remote and has no gateway, so replies fail. Restore PC2 to 192.168.1.2 /24 and confirm ping works again.

10. Save the file as `PT-Lab02.pkt`.

## Commands and Configuration

These commands were typed at the Packet Tracer PC command prompt under Desktop > Command Prompt. They resemble Windows commands because Packet Tracer models a PC-style end device.

```text
C:\> ipconfig

FastEthernet0 Connection:(default port)
   Link-local IPv6 Address.........: FE80::...
   IP Address......................: 192.168.1.1
   Subnet Mask.....................: 255.255.255.0
   Default Gateway.................: 0.0.0.0

C:\> ping 192.168.1.2

Pinging 192.168.1.2 with 32 bytes of data:
Reply from 192.168.1.2: bytes=32 time<1ms TTL=128
...

C:\> arp -a
  Internet Address      Physical Address      Type
  192.168.1.2           00D0.5897.8A1B        dynamic
```

- `ipconfig` displays the IP address, subnet mask, and default gateway of the PC. Expected output is the static values you entered. An address of `0.0.0.0` means no address was configured.
- `ping 192.168.1.2` sends four ICMP Echo Request messages and waits for Echo Replies. Four replies with `TTL=128` indicate a working local connection. `Request timed out` means no reply arrived; `Destination host unreachable` means the local device has no route to that destination.
- `arp -a` shows the Address Resolution Protocol cache. Expected output is one dynamic mapping from PC2's IP address to its MAC address. If no entry appears, the ping did not complete.

The configuration itself was entered through the GUI, not the CLI: Desktop > IP Configuration > Static. The dialog fields are the graphical equivalent of assigning an address to an interface on a real device.

## Expected Observations

- After connecting with crossover cable, both port indicators turn green within a few seconds.
- `ipconfig` on each PC shows the static address and `255.255.255.0` mask.
- The first `ping 192.168.1.2` may lose its first reply while ARP resolves the MAC address; the remaining replies succeed. This is normal and is explained in [[ARP]].
- `arp -a` lists PC2 as a dynamic entry. The MAC address is a hardware address assigned by Packet Tracer to the virtual NIC.
- After changing PC2 to 192.168.2.2, pings fail with `Destination host unreachable` or timeouts. Restoring 192.168.1.2 makes pings succeed again.
- With PC2 at 192.168.1.130 /25, PC1 still sees that address as local, but PC2 sees PC1 as remote and has no gateway, so replies fail.
- In Simulation mode, the first ping generates an ARP broadcast followed by ICMP packets, which makes the address-resolution step visible.

## Explanation of Results

A subnet mask of 255.255.255.0 means the first three octets identify the network and the last octet identifies the host. Both PCs are in 192.168.1.0/24, so each considers the other local. This calculation is the subject of [[Subnetting-Fundamentals]]. When PC2 moved to 192.168.2.2, it entered a different subnet and PC1 no longer treated it as a neighbour; without a router, there is no path, so the ping failed. This is exactly why a [[Default-Gateway]] is needed for remote destinations. The /25 fault showed a subtler version of the same problem: two hosts with different masks can disagree about whether a destination is local, which makes communication one-way and unreliable.

The crossover cable is required at the physical layer. Ethernet transmits on one pair of wires and receives on another. Two devices wired with straight-through cable would both transmit on the same pair and neither would hear the other. Crossover cable swaps the pairs so each transmitter meets a receiver. Modern auto-MDIX can do this swap electronically, but the principle remains the same. See [[Physical-Layer]] and [[Full-Duplex-Half-Duplex-and-Simplex]] for the underlying signalling.

Ping works because of ICMP, defined in [[ICMP]]. Before ICMP can be sent, the source needs the destination MAC address. ARP supplies it by broadcasting a question onto the link, as detailed in [[ARP-and-MAC-Resolution]]. The ARP cache you saw is the stored answer. This two-step process — resolve hardware address, then send packets — happens on almost every local Ethernet communication.

> [!note]+ Security connection
>
> ARP is a trust-based protocol: a host believes any reply that claims an IP-to-MAC mapping. That weakness makes ARP spoofing possible on local networks. Understanding this tiny two-PC lab is the first step toward recognising that attack later.

## Learning Outcomes

- [ ] I can explain why same-type devices need crossover cable and different-type devices need straight-through cable.
- [ ] I can assign a static IP address and mask to a Packet Tracer PC.
- [ ] I can use `ipconfig` to verify an address configuration.
- [ ] I can use `ping` to test reachability and interpret replies versus timeouts.
- [ ] I can use `arp -a` to see how an IP address is resolved to a MAC address.
- [ ] I can explain why two hosts in different subnets cannot communicate without a router.

## References

- [Cisco Packet Tracer — Cisco Networking Academy](https://www.netacad.com/cisco-packet-tracer)
- [RFC 1918: Address Allocation for Private Internets](https://www.rfc-editor.org/rfc/rfc1918)
- [RFC 792: Internet Control Message Protocol](https://www.rfc-editor.org/rfc/rfc792)
- [RFC 826: An Ethernet Address Resolution Protocol (ARP)](https://www.rfc-editor.org/rfc/rfc826)
