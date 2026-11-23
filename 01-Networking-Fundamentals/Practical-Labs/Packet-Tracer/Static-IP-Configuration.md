---
title: Static IP Configuration
aliases:
  - Static Addressing Lab
  - Manual IP Assignment
tags:
  - networking
  - packet-tracer
  - lab
  - addressing
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Static IP Configuration

> [!info]+ Key idea
>
> A static IP address is typed in by an administrator and never changes on its own. This lab assigns static addresses to two PCs and their router gateway, verifies them, and then deliberately introduces mistakes so you can recognise the symptoms.

Automatic addressing is covered in [[DHCP-Configuration]]. Read [[Static-and-Dynamic-IP-Addressing]] first to understand the trade-off between the two methods. The addressing scheme here is the same one used in [[Router-Configuration]], so the series builds on itself.

## Objective

Assign static IPv4 settings to PC1, PC2, and R1 in 192.168.1.0/24, verify the settings with `ipconfig`, `show ip interface brief`, and `arp -a`, and diagnose two common addressing mistakes by observing their symptoms.

## Prerequisites

Theory notes already read:

- [[Static-and-Dynamic-IP-Addressing]] — the difference between manual and automatic address assignment.
- [[IPv4-Addressing]] and [[Subnetting-Fundamentals]] — dotted decimal addresses and masks.
- [[Network-Address-and-Broadcast-Address]] — why `.0` and `.255` are not usable host addresses in a /24.
- [[Default-Gateway]] — the router address hosts use for remote destinations.
- [[ARP-and-MAC-Resolution]] — how IP addresses are mapped to MAC addresses.
- [[Router-Configuration]] — the router and topology already built.

Software needed: Cisco Packet Tracer 8.x with the NetAcad account described in [[Introduction-to-Cisco-Packet-Tracer]].

## Lab Environment

All devices are local simulations. No address conflicts or misconfigurations in this lab can affect a real network.

> [!warning]+ Simulator note
>
> Packet Tracer is more forgiving than real operating systems about duplicate addresses and invalid gateways. It may not warn you when two devices share an address. Always verify with `ipconfig`, `show ip interface brief`, and `arp -a` instead of trusting the absence of an error message.

Addressing table:

| Device | Interface | IP address | Subnet mask | Default gateway |
|---|---|---|---|---|
| R1 | GigabitEthernet0/0 | 192.168.1.254 | 255.255.255.0 | not applicable |
| SW1 | VLAN 1 (management) | 192.168.1.253 | 255.255.255.0 | 192.168.1.254 |
| PC1 | FastEthernet0 | 192.168.1.1 | 255.255.255.0 | 192.168.1.254 |
| PC2 | FastEthernet0 | 192.168.1.2 | 255.255.255.0 | 192.168.1.254 |

Using `.253` for the switch and `.254` for the router leaves `.1` and `.2` for hosts, with the low end of the range available for later DHCP exclusions.

```mermaid
flowchart LR
    PC1["PC1<br/>Static 192.168.1.1/24<br/>GW 192.168.1.254"] -->|"straight-through"| SW1["SW1 2960<br/>mgmt 192.168.1.253/24"]
    PC2["PC2<br/>Static 192.168.1.2/24<br/>GW 192.168.1.254"] -->|"straight-through"| SW1
    SW1 -->|"straight-through"| R1["R1 2911<br/>Gi0/0 192.168.1.254/24"]
```

Every device in the diagram is in the same /24 network, so no routing beyond connected routes is required for this lab.

## Step-by-Step Procedure

1. Open `PT-Lab04.pkt` and save it as `PT-Lab05.pkt`.

2. Click PC1, go to Desktop > IP Configuration, and confirm Static is selected. Enter IP `192.168.1.1`, mask `255.255.255.0`, and gateway `192.168.1.254`.

3. Click PC2 and enter IP `192.168.1.2`, mask `255.255.255.0`, and gateway `192.168.1.254`.

4. On R1's CLI, verify the interface with `show ip interface brief`. The address should already be 192.168.1.254 from the previous lab. If not, enter interface configuration mode and set it as shown in the command block below.

5. From PC1's command prompt, run `ipconfig`, then `ping 192.168.1.2`, then `ping 192.168.1.254`. Both pings should succeed.

6. From R1's CLI, run `show arp`. You should see entries for both PCs with their IP and MAC addresses.

7. Create the first deliberate fault: change PC2 to `192.168.1.130` with mask `255.255.255.128`. PC1 with its /24 mask still treats .130 as local, but PC2 now sees PC1 as outside its 192.168.1.128/25 network and sends replies toward a gateway that is outside its own subnet. Ping PC2 from PC1 and observe the failure, then restore PC2 to `192.168.1.2` /24.

8. Create the second deliberate fault: change PC1's default gateway to `192.168.1.99`, an address no device owns. Ping PC1 from PC2 (local traffic still works), then imagine traffic to a remote network. Restore the correct gateway.

9. Run `arp -a` on PC1 and confirm the cached MAC address of 192.168.1.254 belongs to R1. Compare it with the MAC shown by `show arp` on R1 for 192.168.1.1.

10. Save the lab as `PT-Lab05.pkt`.

## Commands and Configuration

On the PCs, configuration is done through Desktop > IP Configuration. The verification commands are typed at Desktop > Command Prompt:

```text
C:\> ipconfig

IP Address......................: 192.168.1.1
Subnet Mask.....................: 255.255.255.0
Default Gateway.................: 192.168.1.254

C:\> ping 192.168.1.2
Reply from 192.168.1.2: bytes=32 time<1ms TTL=128

C:\> arp -a
  Internet Address      Physical Address      Type
  192.168.1.2           00D0.5897.8A1B        dynamic
  192.168.1.254         00E0.F7A8.3C11        dynamic
```

- `ipconfig` confirms the three static values. An address of `0.0.0.0` means the PC has not been configured or DHCP failed.
- `ping 192.168.1.2` tests local delivery. Four replies mean both address and mask agree.
- `arp -a` lists the IP-to-MAC mappings learned by the PC. Dynamic entries expire after a period of inactivity.

On R1, use these commands in privileged EXEC mode:

```bash
R1# show ip interface brief
R1# show arp
R1# configure terminal
R1(config)# interface gigabitEthernet 0/0
R1(config-if)# ip address 192.168.1.254 255.255.255.0
R1(config-if)# no shutdown
R1(config-if)# exit
R1(config)# exit
R1# copy running-config startup-config
```

- `show ip interface brief` confirms the router interface is `up/up` with the correct address.
- `show arp` displays the router's ARP cache, learned from the PCs. Expected output shows 192.168.1.1 and 192.168.1.2 mapped to hardware addresses.
- `ip address` and `no shutdown` set and enable the interface. Re-entering `ip address` replaces the previous address.
- `copy running-config startup-config` saves the change.

## Expected Observations

- With correct settings, PC1 pings PC2 and the gateway successfully. `ipconfig` shows the exact static values entered.
- `arp -a` on PC1 shows both the peer PC and the router. `show arp` on R1 shows both PCs. These caches are populated by the ping traffic.
- With PC2 at 192.168.1.130 /25, PC1 considers the destination local while PC2 considers PC1 remote, so ping fails even though both hosts are wired to the same switch. Restoring 192.168.1.2 /24 makes ping succeed again.
- With PC1's gateway set to an unused address, local pings to PC2 still work, because local delivery never involves the gateway. Only traffic to remote networks would fail. This distinction is a key diagnostic clue.
- After restoring correct values, all pings succeed again.

## Explanation of Results

A static address has three parts, and each has a distinct job. The IP address identifies the host. The subnet mask defines which portion of the address is the network, which decides whether a destination is local or remote. The default gateway is the router that forwards traffic when the destination is not local. Confusing these three fields is the most common source of beginner network faults.

When PC1 pings PC2 on the same subnet, it does not send the frame to the router. It uses ARP to find PC2's MAC address and delivers the frame directly through the switch. This is why changing PC1's gateway did not affect local pings. The gateway only matters for off-link destinations, a decision described in [[Default-Gateway]] and [[Routing-Fundamentals]].

A mask mismatch is more subtle. In the fault you created, PC1 with /24 saw 192.168.1.130 as a local neighbour, while PC2 with /25 saw 192.168.1.1 as remote and tried to send replies to its gateway. Because that gateway at .254 was outside PC2's 192.168.1.128/25 network, PC2 had no usable path back. Traffic was asymmetric and failed. This is why every device on a subnet must use the same mask; see [[Subnetting-Fundamentals]].

Static addressing gives predictable addresses, which is useful for servers, printers, and routers. Its drawbacks are administrative effort and the risk of duplicate addresses. [[DHCP-Configuration]] removes that effort by assigning addresses automatically.

> [!tip]+ When to use static addressing
>
> Use static addresses for infrastructure devices such as routers, switches, and servers that other devices refer to by a fixed address. Use DHCP for end-user devices that move or change frequently. This split is standard practice in both small labs and real networks.

## Learning Outcomes

- [ ] I can assign IP address, mask, and gateway statically on a Packet Tracer PC.
- [ ] I can verify end-device settings with `ipconfig` and router settings with `show ip interface brief`.
- [ ] I can interpret ARP cache entries from both a PC and a router.
- [ ] I can explain why a wrong mask breaks communication between hosts.
- [ ] I can explain why a wrong gateway does not break local but does break remote communication.
- [ ] I can describe when static addressing is preferable to DHCP.

## References

- [Cisco Packet Tracer — Cisco Networking Academy](https://www.netacad.com/cisco-packet-tracer)
- [RFC 1918: Address Allocation for Private Internets](https://www.rfc-editor.org/rfc/rfc1918)
- [RFC 826: An Ethernet Address Resolution Protocol (ARP)](https://www.rfc-editor.org/rfc/rfc826)
- [Cisco IOS Interface and Hardware Component Command Reference](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/interface/command/ir-cr-book.html)
