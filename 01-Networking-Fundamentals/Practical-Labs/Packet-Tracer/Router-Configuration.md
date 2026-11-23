---
title: Router Configuration
aliases:
  - Router Basics Lab
  - R1 Configuration
tags:
  - networking
  - packet-tracer
  - lab
  - routing
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Router Configuration

> [!info]+ Key idea
>
> A router connects different IP networks and makes forwarding decisions using its routing table. This lab brings R1 into the 192.168.1.0/24 LAN from the switch labs, gives it an interface address, and verifies that it appears as a connected route.

The switch in [[Basic-Switch-Configuration]] forwarded frames inside one network. A router is needed when traffic must reach another network. Read [[Router]], [[Network-Layer]], and [[Routing-Fundamentals]] before this lab. Static routes are added in [[Static-Routing]].

## Objective

Configure a Cisco 2911 router with a hostname, a numbered LAN interface address, and basic passwords. Verify with `show ip interface brief` and `show ip route` that the interface is active and that its network appears as a connected route.

## Prerequisites

Theory notes already read:

- [[Router]] — what a router does and where it operates.
- [[Network-Layer]] — IP packets, logical addresses, and forwarding.
- [[Routing-Fundamentals]] and [[Routing-Tables]] — how a routing table is built and read.
- [[Default-Gateway]] — why hosts need a router to leave their local network.
- [[Subnetting-Fundamentals]] — the 192.168.1.0/24 addressing used here.
- [[Basic-Switch-Configuration]] and [[Introduction-to-Cisco-Packet-Tracer]] — the previous topology and tool skills.

Software needed: Cisco Packet Tracer 8.x with a NetAcad account as described in [[Introduction-to-Cisco-Packet-Tracer]].

## Lab Environment

The router, switch, and PCs are simulated entirely inside Packet Tracer. No interface is connected to a real network, and no configuration is applied to any physical device.

> [!note]+ Simulator note
>
> Packet Tracer models a 2911 router with `GigabitEthernet0/0` and `GigabitEthernet0/1` interfaces. A real router may use FastEthernet or other interface types, so always check the interface list with `show ip interface brief` before configuring. The IOS command structure is the same.

Addressing table:

| Device | Interface | IP address | Subnet mask | Default gateway |
|---|---|---|---|---|
| R1 | GigabitEthernet0/0 | 192.168.1.254 | 255.255.255.0 | not applicable |
| SW1 | VLAN 1 (management) | 192.168.1.253 | 255.255.255.0 | 192.168.1.254 |
| PC1 | FastEthernet0 | 192.168.1.1 | 255.255.255.0 | 192.168.1.254 |
| PC2 | FastEthernet0 | 192.168.1.2 | 255.255.255.0 | 192.168.1.254 |

R1 uses `.254` so that it does not collide with the earlier switch management address of `.254` from the previous lab; here SW1 moves to `.253`. Keep these addresses in mind because [[Static-IP-Configuration]] and [[DHCP-Configuration]] reuse the same LAN.

```mermaid
flowchart LR
    PC1["PC1<br/>192.168.1.1/24<br/>GW 192.168.1.254"] -->|"straight-through"| SW1["SW1 2960<br/>Fa0/1 and Fa0/2"]
    PC2["PC2<br/>192.168.1.2/24<br/>GW 192.168.1.254"] -->|"straight-through"| SW1
    SW1 -->|"straight-through<br/>Fa0/3 to Gi0/0"| R1["R1 2911<br/>Gi0/0<br/>192.168.1.254/24"]
```

The router-to-switch cable is straight-through because the two ends are different device types. A router-to-router direct link would use crossover, as you will see in [[Static-Routing]].

## Step-by-Step Procedure

1. Open `PT-Lab03.pkt` from the previous lab and save it as a new file named `PT-Lab04.pkt`. This keeps the earlier lab intact.

2. Drag a 2911 router onto the workspace and label it R1.

3. Using copper straight-through cable, connect SW1 FastEthernet0/3 to R1 GigabitEthernet0/0. Wait for the link light to turn green.

4. Click R1, open the CLI tab, press Enter, and type `enable` at the `Router>` prompt.

5. Enter global configuration mode with `configure terminal`, then set `hostname R1`.

6. Enter interface configuration mode with `interface gigabitEthernet 0/0`. Assign `ip address 192.168.1.254 255.255.255.0`, then type `no shutdown`. Press `exit` twice to return to privileged EXEC mode.

7. Set console security with `line console 0`, `password cisco`, and `login`. Exit back to global configuration mode and set `enable secret class`, then exit again.

8. Run `show ip interface brief`. Confirm that GigabitEthernet0/0 shows `192.168.1.254` and a status of `up/up`.

9. Run `show ip route`. Look for a line beginning with `C` for `192.168.1.0/24` directly connected via GigabitEthernet0/0.

10. Change SW1's management SVI to 192.168.1.253 so it does not duplicate R1's address. Use `interface vlan 1`, `ip address 192.168.1.253 255.255.255.0` on SW1.

11. On both PCs, open Desktop > IP Configuration and set the default gateway field to `192.168.1.254`. Keep the existing addresses and masks.

12. From PC1, ping `192.168.1.254`. The ping should succeed. Save the file.

## Commands and Configuration

These commands are entered on R1. The prompts show which mode each line belongs to.

```bash
Router> enable
Router# configure terminal
Router(config)# hostname R1
R1(config)# interface gigabitEthernet 0/0
R1(config-if)# ip address 192.168.1.254 255.255.255.0
R1(config-if)# no shutdown
R1(config-if)# exit
R1(config)# line console 0
R1(config-line)# password cisco
R1(config-line)# login
R1(config-line)# exit
R1(config)# enable secret class
R1(config)# exit
R1# show ip interface brief
R1# show ip route
R1# copy running-config startup-config
```

- `enable` moves from user EXEC (`>`) to privileged EXEC (`#`).
- `configure terminal` enters global configuration mode, `(config)#`.
- `hostname R1` changes the device name and its prompt.
- `interface gigabitEthernet 0/0` enters interface configuration mode, `(config-if)#`. On a router, each physical port is a separate Layer 3 interface.
- `ip address 192.168.1.254 255.255.255.0` assigns the interface address and mask. This address becomes the default gateway for hosts on the LAN.
- `no shutdown` enables the interface. A router interface that is administratively shut down will show `administratively down/down` and will not forward traffic.
- `line console 0`, `password cisco`, and `login` secure the console port. `login` enables the password check.
- `enable secret class` sets the privileged-mode password.
- `show ip interface brief` lists interfaces with address and state. Expected output: `GigabitEthernet0/0  192.168.1.254  yes  up  up`.
- `show ip route` displays the routing table. Expected output includes `C 192.168.1.0/24 is directly connected, GigabitEthernet0/0`. The `C` means connected.
- `copy running-config startup-config` saves the configuration to non-volatile memory.

On SW1, only the management address changes:

```bash
SW1# configure terminal
SW1(config)# interface vlan 1
SW1(config-if)# ip address 192.168.1.253 255.255.255.0
SW1(config-if)# exit
SW1(config)# exit
SW1# copy running-config startup-config
```

## Expected Observations

- The link between SW1 and R1 turns green after boot.
- The router prompt changes through `>`, `#`, `(config)#`, `(config-if)#`, and `(config-line)#` as you enter each mode.
- `show ip interface brief` shows GigabitEthernet0/0 as `up/up` with address `192.168.1.254`. Any unused interface remains `administratively down`.
- `show ip route` shows a connected route for 192.168.1.0/24 and a local route for 192.168.1.254/32. The local route is generated automatically by IOS.
- PC1 can ping R1 at 192.168.1.254. The first ping may be lost while ARP resolves the router's MAC address.
- PC1 can still ping PC2 because both are on the same switch and subnet. The router is not involved in that local traffic.

## Explanation of Results

Assigning an IP address to a router interface does two things at once. It gives the router an identity on that network, and it tells the router which network is reachable out that interface. IOS automatically creates a connected route for the network defined by the address and mask. This is why `show ip route` shows a `C` entry even though you never typed a route command. Connected routes are the foundation of every routing table, described in [[Routing-Tables]] and [[Routing-Fundamentals]].

The `no shutdown` command matters because Cisco routers default to administratively disabled interfaces. Unlike a PC NIC, a router port does not come up merely because a cable is attached. An interface that is `administratively down` has no IP forwarding at all, which is a common beginner mistake and a frequent fault in [[Troubleshooting-Network-Connectivity]].

Setting the PCs' default gateway to 192.168.1.254 tells them where to send traffic whose destination is outside 192.168.1.0/24. Right now the PCs still only talk locally, so the gateway is unused. In [[Static-Routing]] the router will gain a second network, and that gateway setting will become essential. See [[Default-Gateway]] for the decision process a host uses.

> [!note]+ Security connection
>
> A host trusts its configured default gateway completely. If an attacker can change that setting, or impersonate the gateway with ARP spoofing, all off-network traffic can be diverted. This is why gateway configuration is both a basic networking task and a security-relevant one.

## Learning Outcomes

- [ ] I can configure a router hostname and interface address from global configuration mode.
- [ ] I can explain why `no shutdown` is required on a Cisco router interface.
- [ ] I can interpret `up/up` and `administratively down` in `show ip interface brief`.
- [ ] I can identify a connected route marked `C` in `show ip route`.
- [ ] I can set a default gateway on an end device and ping it successfully.
- [ ] I can save a router configuration with `copy running-config startup-config`.

## References

- [Cisco Packet Tracer — Cisco Networking Academy](https://www.netacad.com/cisco-packet-tracer)
- [Cisco IOS Configuration Fundamentals Command Reference](https://www.cisco.com/c/en/us/td/docs/ios/fundamentals/command/reference/cf_book.html)
- [Cisco IOS IP Routing: Protocol-Independent Command Reference](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/iproute_pi/command/iri-cr-book.html)
- [Cisco IOS Interface and Hardware Component Command Reference](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/interface/command/ir-cr-book.html)
