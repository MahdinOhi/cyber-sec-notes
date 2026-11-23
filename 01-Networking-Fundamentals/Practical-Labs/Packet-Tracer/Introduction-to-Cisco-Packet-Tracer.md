---
title: Introduction to Cisco Packet Tracer
aliases:
  - Packet Tracer Orientation
  - PT Workspace Tour
tags:
  - networking
  - packet-tracer
  - lab
  - cisco
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Introduction to Cisco Packet Tracer

> [!info]+ Key idea
>
> Cisco Packet Tracer is a network simulator that lets you drag devices onto a workspace, wire them together, and practise Cisco IOS commands without touching real hardware. This first lab only tours the tool; the router, switch, and PC you place here become the foundation for the rest of the Packet Tracer series.

The labs follow the order in [[LEARNING-PLAN]]. Read [[Introduction-to-Computer-Networking]] and [[Network-Devices]] before starting so that the words router, switch, and packet already mean something to you. Every later lab links back to the theory note it demonstrates.

## Objective

Build a small three-device topology in Packet Tracer and learn where to find the Physical workspace, the CLI tab, the device GUI, and the Realtime and Simulation modes. By the end you should be able to move between device tabs and read the two Cisco IOS command prompts with confidence.

## Prerequisites

Theory notes already read:

- [[Introduction-to-Computer-Networking]] — why networks exist and how data moves.
- [[Network-Devices]] — what a [[Router]], a [[Switch]], and an end device each do.
- [[Network-Topologies]] — how devices are arranged and cabled.
- [[LEARNING-PLAN]] — the roadmap that places this lab in Module 06.

Software needed:

- Cisco Packet Tracer 8.x (8.2 or later is recommended). Download it from the Cisco Networking Academy page listed in the References. A free NetAcad account is required to download the installer and, in some versions, to sign in on first launch. If your course supplies a different version, use that version instead.
- No other software is needed. All work stays inside a single `.pkt` file on your own computer.

## Lab Environment

This is a fully local simulation. Nothing you configure here connects to a real network, a real router, or the internet. Packet Tracer runs on your machine and models Cisco devices in software.

> [!warning]+ Simulator versus real IOS
>
> Packet Tracer is a teaching simulator, not the real Cisco IOS operating system. It implements a useful subset of IOS commands, and it simplifies timing, interface hardware, and some protocol behaviour. A command that works here may have more options or different output on a physical router. Treat the CLI as a faithful learning model, not as a production device.

No IP addresses are configured in this orientation lab. The table below shows the topology you will build and the addressing that later labs will use.

| Device | Interface | IP address | Cable to peer |
|---|---|---|---|
| PC1 | FastEthernet0 | none yet | copper straight-through to SW1 FastEthernet0/1 |
| SW1 | FastEthernet0/1 | none yet | copper straight-through to PC1 |
| SW1 | FastEthernet0/2 | none yet | copper straight-through to R1 GigabitEthernet0/0 |
| R1 | GigabitEthernet0/0 | none yet | copper straight-through to SW1 |

```mermaid
flowchart LR
    PC1["PC1<br/>FastEthernet0<br/>no IP yet"] -->|"copper straight-through"| SW1["SW1 2960<br/>FastEthernet0/1"]
    SW1 -->|"copper straight-through"| R1["R1 2911<br/>GigabitEthernet0/0<br/>no IP yet"]
```

The diagram reads left to right: the PC attaches to the switch, and the switch attaches to the router. Straight-through cable is correct because each cable joins two different kinds of device. Later, joining two PCs directly will require crossover cable, as shown in [[Connecting-Two-Computers]].

## Step-by-Step Procedure

1. Launch Packet Tracer. The top bar contains the menu, the main toolbar, and the workspace tabs. The lower-left corner has the device palette. The lower-right area holds the mode controls.

2. Choose the Physical workspace tab if it is not already selected. This is where you place devices on a rack or table. The Logical workspace is where the network diagram is drawn; Packet Tracer keeps both views of the same topology.

3. In the device palette, select Network Devices, then Routers, and drag a 2911 router onto the workspace. Name it R1 if the tool prompts you.

4. In the same palette, select Switches and drag a 2960 switch onto the workspace. Name it SW1.

5. Select End Devices and drag a PC onto the workspace. Name it PC1.

6. Open the Connections palette (the lightning-bolt icon). Select copper straight-through cable, the icon with two arrows in a straight line. Click PC1, choose `FastEthernet0` from the port list, then click SW1 and choose `FastEthernet0/1`. Repeat with a second straight-through cable from SW1 port `FastEthernet0/2` to R1 port `GigabitEthernet0/0`.

7. Look at the small indicator squares beside each connected port. Amber means the device is still starting; green means the link is up. Wait about thirty seconds in Realtime mode for all three devices to finish booting.

8. Click R1, then open the CLI tab. Press Enter once to wake the prompt. Type `enable` and press Enter. Notice how the prompt changes from `Router>` to `Router#`.

9. Run `show version` and read the output. Then run `show ip interface brief` to see the interface list. Type `disable` to return to the user prompt, then `exit` to close the session.

10. Click PC1 and open its GUI-style configuration. The Desktop tab contains a Command Prompt, IP Configuration, a web browser, and other tools. The Config tab shows the physical ports. The CLI tab on a PC is not used in this series; use Desktop > Command Prompt instead.

11. At the bottom right, switch between Realtime mode and Simulation mode. In Simulation mode you can pause time and watch individual packets move along the cables. Return to Realtime mode before saving.

12. Save the file as `PT-Lab01.pkt` in your own lab folder. You will reuse and extend it in later labs.

## Commands and Configuration

The following commands were entered on R1 in the CLI tab. They are read-only and safe to run on any device.

```text
Router>
Router> enable
Router# show version
Router# show ip interface brief
Router# disable
Router> exit
```

- `Router>` is the user EXEC prompt. The `>` shows that you are in a restricted mode where only harmless display commands work.
- `enable` moves you to privileged EXEC mode. The prompt becomes `Router#`. This mode allows full `show` output and, later, configuration commands. Cisco IOS does not display a password here because no enable password has been set yet.
- `show version` reports the IOS image, the device model, the uptime since boot, and the amount of memory. The expected output is a long scrolling list beginning with `Cisco IOS Software` and `System image file`. In Packet Tracer the model line should match the 2911 you dragged in.
- `show ip interface brief` lists every interface with its IP address, status, and protocol. Expected output here shows `GigabitEthernet0/0` with `unassigned` and a status of `down` or `administratively down`, because no address has been configured and the interface has not been enabled.
- `disable` returns to user EXEC mode, so the prompt changes back to `Router>`.
- `exit` ends the CLI session.

From PC1, open Desktop > Command Prompt and type `ipconfig`. Expected output shows the PC with no usable address yet (0.0.0.0 in many Packet Tracer builds), because DHCP has not been configured. This is normal for an unconfigured end device.

> [!note]+ The three prompt families
>
> `>` is user EXEC, `#` is privileged EXEC, and `(config)#` is global configuration mode. You will meet the third prompt in [[Basic-Switch-Configuration]]. Every command in this series states which prompt it belongs to.

## Expected Observations

- All three devices show green link lights on the ports you connected. Amber lights mean the device has not finished booting; wait rather than changing cables.
- The router CLI responds to Enter and shows `Router>`. After `enable`, the prompt ends with `#`.
- `show version` produces a multi-screen text report. In Packet Tracer you may need to press Space to see later screens.
- `show ip interface brief` shows interfaces with no IP addresses and a down state. This is expected because you have not configured anything.
- In Simulation mode, generating a simple PING from PC1 shows a small envelope travelling along the cable. That envelope is a model of an ICMP packet, described in [[ICMP]].
- The workspace shows PC1, SW1, and R1 in a line, matching the diagram above.

## Explanation of Results

The green lights confirm the physical layer is working. A link light means the network interface card has detected a valid electrical signal on the cable. This is the lowest layer of the [[OSI-Model]], the physical layer, covered in [[Physical-Layer]]. If a light stays amber or off, no signal is being detected and no higher layer can communicate.

The two prompts you saw reflect Cisco IOS security design. User EXEC mode (`>`) limits what a casual user can see or change. Privileged EXEC mode (`#`) unlocks the full command set. This separation is a small example of access control, a theme that returns throughout the vault in later security domains.

The fact that `show ip interface brief` reports unassigned addresses is important. A device does not gain an IP address just because a cable is plugged in. Addressing must be configured, either by hand as in [[Static-IP-Configuration]] or automatically as in [[DHCP-Configuration]]. This is why simply wiring devices together rarely produces a working network.

> [!tip]+ Why start with the simulator
>
> A simulator gives you unlimited devices and instant resets. You can break a configuration and start again in seconds, which is exactly what a beginner needs. The habit of checking the prompt and reading command output before making changes transfers directly to real equipment.

## Learning Outcomes

- [ ] I can find the Logical and Physical workspace tabs, the device palette, and the connection tool.
- [ ] I can drag a router, a switch, and a PC into a Packet Tracer workspace.
- [ ] I can choose a straight-through cable and connect a PC to a switch and a switch to a router.
- [ ] I can open a device CLI and explain the difference between `>` and `#`.
- [ ] I can run `show version` and `show ip interface brief` and describe their output.
- [ ] I can switch between Realtime and Simulation mode and save a `.pkt` file.

## References

- [Cisco Packet Tracer — Cisco Networking Academy](https://www.netacad.com/cisco-packet-tracer)
- [Cisco IOS Configuration Fundamentals Command Reference](https://www.cisco.com/c/en/us/td/docs/ios/fundamentals/command/reference/cf_book.html)
- [Cisco IOS Interface and Hardware Component Command Reference](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/interface/command/ir-cr-book.html)
