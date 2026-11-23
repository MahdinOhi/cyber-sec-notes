---
title: Basic Switch Configuration
aliases:
  - Switch Basics Lab
  - SW1 Configuration
tags:
  - networking
  - packet-tracer
  - lab
  - switching
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Basic Switch Configuration

> [!info]+ Key idea
>
> A switch joins devices on the same local network using MAC addresses, and it needs only a small configuration to be usable: a hostname, a management address, and basic access security. This lab configures SW1 and verifies which ports belong to which VLAN.

The two-PC link in [[Connecting-Two-Computers]] worked but did not scale. Adding a switch lets many devices share one network without crossovers. Read [[Switch]] and [[Data-Link-Layer]] first, then [[VLAN-Fundamentals]] to see where this configuration leads.

## Objective

Configure a Cisco 2960 switch with a hostname, a management IP address on VLAN 1, and console and privileged-mode passwords. Verify the configuration with `show` commands and confirm that two PCs attached to the switch can ping each other.

## Prerequisites

Theory notes already read:

- [[Switch]] — how a switch learns and forwards by MAC address.
- [[Data-Link-Layer]] — frames, MAC addresses, and the role of Layer 2.
- [[MAC-Addressing]] — the hardware addresses a switch uses.
- [[IPv4-Addressing]] and [[Subnetting-Fundamentals]] — the 192.168.1.0/24 addressing used here.
- [[Network-Devices]] and [[Introduction-to-Cisco-Packet-Tracer]] — device roles and tool basics.

Software needed: Cisco Packet Tracer 8.x with the NetAcad account described in [[Introduction-to-Cisco-Packet-Tracer]]. Keep the `PT-Lab02.pkt` file from the previous lab available if you want to compare the two topologies.

## Lab Environment

Everything runs locally in Packet Tracer. The switch is a software model of a Cisco 2960; the PCs and cables exist only in the simulation file. No packets leave your computer.

> [!note]+ Simulator note
>
> Packet Tracer's switch CLI accepts the common IOS commands used here, but it does not reproduce every real 2960 feature. In particular, real switches have more detailed spanning-tree and port-security options. The commands in this lab work in both the simulator and real IOS.

The 2960 in Packet Tracer uses FastEthernet user ports. If your device image uses GigabitEthernet ports, replace `fastEthernet` with `gigabitEthernet` in the commands below.

Addressing table:

| Device | Interface | IP address | Subnet mask | Purpose |
|---|---|---|---|---|
| PC1 | FastEthernet0 | 192.168.1.1 | 255.255.255.0 | end host |
| PC2 | FastEthernet0 | 192.168.1.2 | 255.255.255.0 | end host |
| SW1 | VLAN 1 (management) | 192.168.1.254 | 255.255.255.0 | remote management of the switch |

The switch management address is not a default gateway for the PCs. It is simply an address assigned to a virtual interface on the switch so that you can ping or connect to the switch itself.

```mermaid
flowchart LR
    PC1["PC1<br/>FastEthernet0<br/>192.168.1.1/24"] -->|"copper straight-through"| SW1["SW1 2960<br/>Fa0/1 and Fa0/2<br/>VLAN 1 mgmt 192.168.1.254/24"]
    PC2["PC2<br/>FastEthernet0<br/>192.168.1.2/24"] -->|"copper straight-through"| SW1
```

Each PC uses a straight-through cable because it joins an end device to a network device. This is the opposite of the crossover rule from [[Connecting-Two-Computers]].

## Step-by-Step Procedure

1. Open a new Packet Tracer file. Drag one 2960 switch and two PCs onto the workspace. Label them SW1, PC1, and PC2.

2. Select copper straight-through cable in the Connections palette. Connect PC1 FastEthernet0 to SW1 FastEthernet0/1, and PC2 FastEthernet0 to SW1 FastEthernet0/2. Both lights should turn green after boot.

3. Configure PC1 with `192.168.1.1` / `255.255.255.0` and PC2 with `192.168.1.2` / `255.255.255.0` using Desktop > IP Configuration > Static. Leave the gateway blank.

4. Click SW1 and open the CLI tab. Press Enter. At the `Switch>` prompt, type `enable` to enter privileged EXEC mode.

5. Type `configure terminal` to enter global configuration mode. The prompt becomes `Switch(config)#`.

6. Set the hostname with `hostname SW1`. The prompt immediately changes to `SW1(config)#`.

7. Create the management interface with `interface vlan 1`. The prompt becomes `SW1(config-if)#`. Assign `ip address 192.168.1.254 255.255.255.0`, then enable it with `no shutdown`, then type `exit` to return to global configuration mode.

8. Secure the console line with `line console 0`, then `password cisco`, then `login`, then `exit`. The `login` command is what actually enforces the password.

9. Set the privileged password with `enable secret class`. Leave global configuration mode with `exit`.

10. Back at `SW1#`, run `show vlan brief` and `show ip interface brief`. Confirm that ports Fa0/1 and Fa0/2 are in VLAN 1 and that interface Vlan1 shows the address you assigned.

11. Run `copy running-config startup-config` and press Enter to accept the default filename when prompted. This saves your work across a simulated reload.

12. From PC1's command prompt, ping `192.168.1.2` and then `192.168.1.254`. Both should succeed. Save the file as `PT-Lab03.pkt`.

## Commands and Configuration

Enter these commands on SW1 in the order shown. Each line indentation reflects the mode it belongs to.

```bash
Switch> enable
Switch# configure terminal
Switch(config)# hostname SW1
SW1(config)# interface vlan 1
SW1(config-if)# ip address 192.168.1.254 255.255.255.0
SW1(config-if)# no shutdown
SW1(config-if)# exit
SW1(config)# line console 0
SW1(config-line)# password cisco
SW1(config-line)# login
SW1(config-line)# exit
SW1(config)# enable secret class
SW1(config)# exit
SW1# show vlan brief
SW1# show ip interface brief
SW1# copy running-config startup-config
```

- `enable` moves from user EXEC (`>`) to privileged EXEC (`#`). You need privileged mode before you can configure anything.
- `configure terminal` enters global configuration mode, shown by `(config)#`. Changes made here affect the whole device.
- `hostname SW1` changes the device name. It appears in prompts and in `show` output.
- `interface vlan 1` enters interface configuration mode, `(config-if)#`, for the switch virtual interface (SVI). An SVI is a logical interface representing VLAN 1, not a physical port.
- `ip address 192.168.1.254 255.255.255.0` assigns the management address. It must be in the same subnet as the devices you want to manage the switch from.
- `no shutdown` enables the interface. Cisco interfaces are shut down by default; `no` reverses that state.
- `line console 0` enters line configuration mode, `(config-line)#`, for the physical console port.
- `password cisco` sets the console password. `login` tells IOS to ask for it. Both are needed.
- `enable secret class` sets the hashed password for entering privileged mode. It is preferred over the older `enable password` because it stores a hash rather than readable text.
- `show vlan brief` lists all VLANs and the ports assigned to them. Expected output shows VLAN 1 with ports Fa0/1 and Fa0/2 as active.
- `show ip interface brief` lists interfaces with addresses and states. Expected output shows Vlan1 as `up/up` with `192.168.1.254`.
- `copy running-config startup-config` saves the active configuration to non-volatile storage so it survives a reload.

## Expected Observations

- All three link lights turn green. PC-to-switch uses straight-through cable and Packet Tracer accepts it.
- The prompt changes from `Switch>` to `Switch#` to `Switch(config)#` to `SW1(config-if)#` as you move through modes. This is normal and confirms each command was accepted.
- `show vlan brief` shows VLAN 1 named `default` with Fa0/1 and Fa0/2 listed. All ports belong to VLAN 1 until you change them.
- `show ip interface brief` shows Vlan1 `up/up` with the management address, while unused physical ports stay `down`.
- Console reconnection now asks for a password, and `enable` asks for `class`.
- PC1 pings both PC2 and the switch management address successfully.
- The workspace shows two PCs feeding into one switch, unlike the single cable of the previous lab.

## Explanation of Results

The switch works without an IP address for ordinary forwarding. It learns MAC addresses by reading the source address of incoming frames and records them in its MAC address table. When a frame arrives, the switch looks up the destination MAC address and forwards the frame only out the matching port. This is the core behaviour of a [[Switch]] and belongs to the [[Data-Link-Layer]]. The management address you configured is for administrative access only; it does not control whether PC1 can reach PC2.

All ports start in VLAN 1. A VLAN (Virtual Local Area Network) is a logical grouping of ports that behave as if they were on a separate physical switch. VLAN 1 is the default and carries switch management traffic by convention. You will split ports into VLAN 10 and VLAN 20 in [[VLAN-Fundamentals]], and `show vlan brief` will then show the new grouping.

The prompt modes reflect IOS hierarchy. Global configuration commands apply to the device; interface and line commands apply to one component. This structure prevents accidental changes to the wrong port and is why `(config-if)#` and `(config-line)#` exist. Saving with `copy running-config startup-config` copies the running configuration in RAM to the startup configuration in non-volatile memory, so your work survives a restart.

> [!warning]+ Lab-only credentials
>
> The passwords `cisco` and `class` are for this isolated lab only. Never reuse them on real equipment. On production devices use unique, strong passwords and restrict management access to trusted networks.

## Learning Outcomes

- [ ] I can connect PCs to a switch using straight-through cable.
- [ ] I can move between user EXEC, privileged EXEC, global configuration, interface, and line configuration modes.
- [ ] I can set a hostname and a management SVI address on a switch.
- [ ] I can secure console and privileged access with a password and `login`.
- [ ] I can verify VLAN membership and interface state with `show vlan brief` and `show ip interface brief`.
- [ ] I can save a configuration with `copy running-config startup-config`.

## References

- [Cisco Packet Tracer — Cisco Networking Academy](https://www.netacad.com/cisco-packet-tracer)
- [Cisco IOS Configuration Fundamentals Command Reference](https://www.cisco.com/c/en/us/td/docs/ios/fundamentals/command/reference/cf_book.html)
- [Cisco IOS Interface and Hardware Component Command Reference](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/interface/command/ir-cr-book.html)
