---
title: DHCP Configuration
aliases:
  - DHCP Server Lab
  - IOS DHCP Pool Lab
tags:
  - networking
  - packet-tracer
  - lab
  - services
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# DHCP Configuration

> [!info]+ Key idea
>
> DHCP automatically gives a device its IP address, subnet mask, default gateway, and other settings. This lab turns R1 into a DHCP server for the 192.168.1.0/24 LAN and watches PC1 and PC2 obtain addresses without any manual entry.

The previous lab assigned addresses by hand. Read [[DHCP]] for the protocol exchange and [[DHCP-Services]] for how the service is deployed. This lab uses the same topology as [[Static-IP-Configuration]] so the difference between manual and automatic addressing is easy to see.

## Objective

Configure a DHCP pool on R1 for 192.168.1.0/24, exclude the infrastructure addresses from the pool, and verify that two PCs receive correct addresses, masks, gateways, and a lease.

## Prerequisites

Theory notes already read:

- [[DHCP]] — the DISCOVER, OFFER, REQUEST, ACK exchange and the idea of a lease.
- [[DHCP-Services]] — where DHCP servers sit and how options are delivered.
- [[Static-and-Dynamic-IP-Addressing]] — why automatic assignment is useful.
- [[Default-Gateway]] and [[Subnetting-Fundamentals]] — the options the server must supply.
- [[Static-IP-Configuration]] — the same LAN built with manual addresses.
- [[DNS]] — what the DNS server option means.

Software needed: Cisco Packet Tracer 8.x with the NetAcad account described in [[Introduction-to-Cisco-Packet-Tracer]].

## Lab Environment

The DHCP server is a software process inside the simulated R1. It answers only the virtual PCs in this file and cannot assign addresses to anything on your real network.

> [!note]+ Simulator note
>
> Packet Tracer supports the Cisco IOS DHCP server commands used here. A real network often uses a dedicated DHCP server or the router's relay feature (`ip helper-address`) when the server is on another subnet. Relay is not needed in this single-LAN lab and is deliberately left out.

Addressing table:

| Device | Interface | IP address | Subnet mask | Default gateway |
|---|---|---|---|---|
| R1 (DHCP server) | GigabitEthernet0/0 | 192.168.1.254 | 255.255.255.0 | not applicable |
| SW1 | VLAN 1 (management) | 192.168.1.253 | 255.255.255.0 | 192.168.1.254 |
| PC1 | FastEthernet0 | DHCP, expected 192.168.1.10 or later | 255.255.255.0 | 192.168.1.254 |
| PC2 | FastEthernet0 | DHCP, expected 192.168.1.11 or later | 255.255.255.0 | 192.168.1.254 |

Addresses `.1` through `.10` are excluded so the router, switch, and any future static hosts never collide with the DHCP pool. If `.10` is excluded, the first leased address will be `.11`.

```mermaid
flowchart LR
    PC1["PC1<br/>DHCP client"] -->|"straight-through"| SW1["SW1 2960<br/>VLAN 1"]
    PC2["PC2<br/>DHCP client"] -->|"straight-through"| SW1
    SW1 -->|"straight-through"| R1["R1 2911<br/>Gi0/0 192.168.1.254/24<br/>DHCP pool LAN-POOL"]
    R1 -.->|"DHCPOFFER / DHCPACK<br/>via switch"| PC1
```

The dashed arrow shows the logical DHCP reply travelling from the server back through the switch to the client. DHCP messages use UDP and broadcast at the start, which is why the server must be reachable on the same LAN or through a relay agent.

## Step-by-Step Procedure

1. Open `PT-Lab05.pkt` and save it as `PT-Lab06.pkt`.

2. On R1, enter privileged EXEC mode with `enable` and then `configure terminal`.

3. Create the exclusion range with `ip dhcp excluded-address 192.168.1.1 192.168.1.10`. This keeps infrastructure addresses out of the assignable pool.

4. Create a pool named `LAN-POOL` with `ip dhcp pool LAN-POOL`. The prompt changes to `(dhcp-config)#`.

5. Define the network with `network 192.168.1.0 255.255.255.0`. This tells the server which subnet the addresses belong to.

6. Set the default gateway option with `default-router 192.168.1.254`.

7. Set the DNS option with `dns-server 8.8.8.8`. In this offline lab the address is only a value delivered to the client; no real DNS lookup will happen. DNS services are covered in [[DNS-Services]].

8. Set the lease time with `lease 7`, meaning seven days. Exit back to privileged EXEC mode.

9. Click PC1, open Desktop > IP Configuration, and select DHCP. Wait a few seconds. The fields should fill automatically with an address such as 192.168.1.11, mask 255.255.255.0, and gateway 192.168.1.254.

10. Repeat for PC2. It should receive the next address in the pool, for example 192.168.1.12.

11. On R1, run `show ip dhcp binding` and `show ip dhcp pool`. Confirm two bindings and the configured pool values.

12. From PC1, ping PC2 and the gateway. Both should succeed. Save the file.

## Commands and Configuration

Enter this configuration on R1:

```bash
R1> enable
R1# configure terminal
R1(config)# ip dhcp excluded-address 192.168.1.1 192.168.1.10
R1(config)# ip dhcp pool LAN-POOL
R1(dhcp-config)# network 192.168.1.0 255.255.255.0
R1(dhcp-config)# default-router 192.168.1.254
R1(dhcp-config)# dns-server 8.8.8.8
R1(dhcp-config)# lease 7
R1(dhcp-config)# exit
R1(config)# exit
R1# show ip dhcp binding
R1# show ip dhcp pool
R1# show running-config
R1# copy running-config startup-config
```

- `ip dhcp excluded-address 192.168.1.1 192.168.1.10` reserves a range that the server must never hand out. Without this command, the router could assign its own address to a PC and create a conflict. The syntax accepts a single address or a start and end address.
- `ip dhcp pool LAN-POOL` creates a named pool and enters DHCP configuration mode, shown by `(dhcp-config)#`. The name is local to the router and has no effect on clients.
- `network 192.168.1.0 255.255.255.0` defines the subnet from which addresses are allocated. The server chooses unused addresses inside this range.
- `default-router 192.168.1.254` supplies option 3, the default gateway, to clients. It must match R1's real interface address.
- `dns-server 8.8.8.8` supplies option 6, the DNS server list. Option numbers and their meanings are defined in RFC 2132, which is listed in the References.
- `lease 7` sets the lease duration to seven days. Shorter leases suit networks with many temporary devices.
- `show ip dhcp binding` lists each leased address, the client identifier, and the lease expiry. Expected output shows one row per PC.
- `show ip dhcp pool` displays the pool name, the network, the number of leased addresses, and the configured options.
- `show running-config` shows the complete active configuration, including the exclusion and pool commands.
- `copy running-config startup-config` saves the pool across a reload.

On each PC, the equivalent configuration is a single radio button: Desktop > IP Configuration > DHCP. Then verify with Desktop > Command Prompt:

```text
C:\> ipconfig
IP Address......................: 192.168.1.11
Subnet Mask.....................: 255.255.255.0
Default Gateway.................: 192.168.1.254
```

## Expected Observations

- After selecting DHCP, each PC's IP Configuration window shows an address from the pool rather than 0.0.0.0.
- The first client receives the lowest non-excluded address, typically 192.168.1.11, and the next client receives 192.168.1.12.
- `show ip dhcp binding` shows two bindings with lease expiration times. If a PC does not request an address, no binding appears.
- `show ip dhcp pool` shows `LAN-POOL`, the 192.168.1.0 network, and a leased address count of two.
- PC1 pings PC2 and 192.168.1.254 successfully.
- In Simulation mode, the exchange shows a broadcast DHCPDISCOVER from the client, a DHCPOFFER from R1, a DHCPREQUEST, and a DHCPACK. This four-message sequence is described in [[DHCP]].

## Explanation of Results

DHCP removes manual addressing by turning configuration into a short conversation. The client broadcasts a discover message because it has no address yet and does not know who the server is. The server replies with an offer containing a candidate address and options. The client requests the offered address, and the server acknowledges it. Once acknowledged, the client has an address, mask, gateway, and DNS server. The full state machine is specified in the DHCP RFC listed in the References.

Excluding addresses is essential. The pool must not include the router interface itself, the switch management address, or any server that has a static address. In this lab the exclusion of `.1` through `.10` protects those devices. Without it, two devices could end up with the same IP address, producing intermittent and confusing failures. Address conflicts are a classic fault in [[Troubleshooting-Network-Connectivity]].

The default-router option is what makes the leased configuration useful beyond the local network. A client can reach neighbours with just an address and mask, but it needs the gateway option to reach remote networks. That is why both values are delivered together in the same DHCPACK. The DNS option is delivered for name resolution, which becomes important in [[DNS-Services]] and the Wireshark DNS lab.

> [!warning]+ DHCP is a trust boundary
>
> Any device that answers a DHCP request can become the gateway and DNS server for other hosts. On real networks, limit which ports can carry DHCP replies, use DHCP snooping on switches, and keep unauthorised servers off the LAN. These defences are explored in later security domains.

## Learning Outcomes

- [ ] I can create an IOS DHCP pool with a network, default router, DNS server, and lease.
- [ ] I can exclude infrastructure addresses from a DHCP pool.
- [ ] I can configure a Packet Tracer PC as a DHCP client.
- [ ] I can verify leases with `show ip dhcp binding` and `show ip dhcp pool`.
- [ ] I can describe the four-message DHCP exchange and the role of a lease.
- [ ] I can explain why DHCP is a security-sensitive service.

## References

- [Cisco Packet Tracer — Cisco Networking Academy](https://www.netacad.com/cisco-packet-tracer)
- [RFC 2131: Dynamic Host Configuration Protocol](https://www.rfc-editor.org/rfc/rfc2131)
- [RFC 2132: DHCP Options and BOOTP Vendor Extensions](https://www.rfc-editor.org/rfc/rfc2132)
- [Cisco IOS IP Addressing Services Command Reference](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipaddr/command/ipaddr-cr-book.html)
