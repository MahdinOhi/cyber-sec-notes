---
title: MAC Address Spoofing
aliases:
  - MAC Spoofing
  - MAC Address Spoofing
  - Hardware Address Cloning
tags:
  - network-security
  - spoofing
  - layer-2
  - ethernet
type: attack-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# MAC Address Spoofing

> [!info]+ Key idea
>
> MAC spoofing changes the hardware address that a network interface presents on the local network. Because switches forward frames by MAC address and many access controls trust MAC addresses, changing it lets a device impersonate another host or evade simple layer-2 restrictions.

> [!warning]+ Authorized use only
>
> Change addresses only on your own lab interfaces and only inside an isolated network such as `192.168.56.0/24`. Impersonating another device on a shared network can disrupt it. Take a snapshot and note the original MAC so you can restore it.

## What a MAC address is

A MAC (Media Access Control) address is a 48-bit identifier burned into a network interface card. It is used on the local network (Ethernet at layer 2) to deliver frames between devices on the same segment. The first three bytes identify the manufacturer (the OUI, Organizationally Unique Identifier); the last three are assigned by the vendor.

MAC spoofing replaces the address the operating system uses with a different one. Most drivers allow this because the address in use is written to a software register, not permanently fixed.

Common reasons in authorized work:

- Testing whether a network uses MAC-based access control.
- Impersonating another lab host as part of [[ARP-Spoofing]] or [[Man-in-the-Middle-Attacks]].
- Recovering from a MAC filter by using an allowed address (lab only).
- Privacy on networks you own.

## Prerequisites

- Ethernet frames and the OSI data link layer, from [[OSI-Model]].
- ARP and how IP maps to MAC, from [[ARP]].
- IPv4 addressing, from [[IP]].
- Basic Linux `ip` command use on Ubuntu 24.04.

## Network layer and protocol

MAC spoofing operates at layer 2. The altered field is the Source MAC Address in the Ethernet frame header and, indirectly, the sender hardware address in ARP messages.

### Ethernet II frame header

| Field | Size (bytes) | Meaning |
|---|---|---|
| Destination MAC | 6 | Receiver's hardware address (or broadcast `ff:ff:ff:ff:ff:ff`) |
| Source MAC | 6 | Sender's hardware address (the spoofed field) |
| EtherType | 2 | Payload type, for example 0x0800 for IPv4, 0x0806 for ARP |
| Payload | 46-1500 | Upper-layer data |
| FCS | 4 | Frame Check Sequence for integrity (added by hardware) |

Switches learn which MAC is on which port by looking at the Source MAC of incoming frames. If a frame arrives with a forged source, the switch updates its forwarding table (an effect used in [[MAC-Flooding]] and [[Switch-Table-Attacks]]).

## Normal versus abnormal flow

Normally a device uses its burned-in MAC and ARP publishes the correct IP-to-MAC mapping. Spoofing creates inconsistencies.

```mermaid
sequenceDiagram
    participant Legit as "Legit host MAC AA:BB"
    participant Switch as "Lab switch"
    participant Attacker as "Lab attacker"
    Note over Legit,Switch: "Normal"
    Legit->>Switch: "Frame with source MAC AA:BB"
    Switch->>Switch: "Learn: AA:BB is on port 1"
    Note over Attacker,Switch: "Spoofed"
    Attacker->>Switch: "Frame with source MAC AA:BB (cloned)"
    Switch->>Switch: "Overwrite: AA:BB now on port 2"
    Switch->>Legit: "Frames for AA:BB misdirected to attacker"
```

The diagram shows the key consequence: when the attacker sends a frame with the cloned MAC, the switch believes that MAC has moved to the attacker's port and starts forwarding the real host's traffic there. This is how MAC spoofing supports MITM and why detection looks for duplicate MACs.

## Attack mechanism

Steps for a typical lab spoof:

1. Record the original MAC (so it can be restored).
2. Bring the interface down, set a new hardware address, bring it up.
3. Optionally send an ARP announcement so peers update their caches (see [[ARP-Spoofing]]).
4. Use the new identity for the lab exercise, then restore the original address.

Tools include `ip link`, `macchanger`, and Scapy. Because the change is local to the interface, no special packet format is required beyond the normal Ethernet/ARP headers with the altered source.

## Security weakness and root cause

Ethernet and ARP were designed for trusted, small networks. Switches trust the Source MAC in frames, and ARP has no authentication (RFC 826). Consequently, a device can claim any identity. Access control based purely on MAC addresses is weak because addresses are both changeable and observable in traffic.

## Impact

- Evades MAC allowlists and simple port-access controls.
- Impersonates another host, redirecting its traffic (combined with ARP spoofing).
- Creates duplicate-MAC conflicts that cause intermittent connectivity for the real owner.
- Pollutes switch forwarding tables and DHCP records.
- Complicates incident response because logs attribute traffic to the wrong device.

## Detection methods

- Monitor for the same MAC address appearing on two switch ports at once.
- Enable DHCP snooping to bind MAC-to-IP-to-port and alert on mismatches.
- Use 802.1X port-based authentication so identity is cryptographic, not just an address.
- Watch for rapid MAC changes on a single port (some tools randomize per connection).
- Correlate ARP announcements with switch port mappings.

Lab capture filters:

```bash
# Look at Ethernet source addresses on an interface
sudo tcpdump -i eth0 -n -e 'arp or icmp'

# Filter for a specific spoofed MAC address
sudo tcpdump -i eth0 -n -e 'ether src aa:bb:cc:dd:ee:ff'
```

`-e` prints the Ethernet header including MACs. Wireshark display filters: `eth.src == aa:bb:cc:dd:ee:ff` and `eth.addr == ff:ff:ff:ff:ff:ff` for broadcasts.

## Prevention and mitigation

- Enable port security on switches to limit allowed MACs per port and restrict to the learned address.
- Use DHCP snooping plus Dynamic ARP Inspection (DAI) to validate IP-MAC bindings (see [[ARP-Spoofing]]).
- Deploy 802.1X with certificates so a device must authenticate regardless of its MAC.
- Disable unused switch ports and segment sensitive hosts with VLANs (see [[VLAN-Hopping]]).
- Avoid MAC addresses as the sole authentication factor anywhere.

## Authorized lab example

Only on your own lab interface. Replace `eth0` with your lab interface name (`ip link` lists interfaces).

```bash
# 1) Show the current MAC and record it for restoration
ip link show dev eth0

# 2) Bring the interface down, set a lab MAC, bring it back up
sudo ip link set dev eth0 down
sudo ip link set dev eth0 address 02:00:00:00:00:aa
sudo ip link set dev eth0 up

# 3) Verify the change
ip link show dev eth0

# 4) Restore using the original MAC from step 1 (illustrative value)
sudo ip link set dev eth0 down
sudo ip link set dev eth0 address 02:00:00:00:00:bb
sudo ip link set dev eth0 up
```

Purpose and flags: `ip link show` displays the link-layer details including the MAC after `link/ether`. `ip link set dev ... down/up` is required because most drivers refuse address changes on a live interface. The chosen address uses a locally administered OUI (the second nibble `2` in `02:...` marks it as locally administered), which avoids claiming a real vendor's prefix in the lab.

Expected output (illustrative): `link/ether 02:00:00:00:00:aa` appears after step 3. Errors: "Operation not permitted" means run with `sudo`; "Cannot find device" means the interface name is wrong; "Device or resource busy" means a service holds the interface, so bring it down first. If the VM loses connectivity, reconnect to the console, not SSH, and restore the original MAC.

Verification: run the `-e` tcpdump filter while pinging another lab host and confirm the source MAC matches the new value.

## Limitations and misconceptions

- Changing the OS-level MAC does not change the burned-in hardware address; a reboot or driver reload may restore the original on some systems.
- Some networks validate the OUI or use 802.1X, which defeats simple MAC cloning.
- Duplicate MACs cause unreliable connectivity, so restore the original promptly.
- Wireless interfaces may need different handling and have their own privacy features; those are covered in Module 4.

## Relationship to the rest of this module

MAC spoofing is the layer-2 counterpart of [[IP-Spoofing]]. It enables [[ARP-Spoofing]], [[Man-in-the-Middle-Attacks]], and [[VLAN-Hopping]], and interacts with [[MAC-Flooding]] and [[Switch-Table-Attacks]].

## References

- [IEEE 802.3 standard information](https://standards.ieee.org/ieee/802.3/7058/) — IEEE, current. Accessed 2026-11-23.
- [RFC 826: An Ethernet Address Resolution Protocol](https://www.rfc-editor.org/rfc/rfc826) — IETF, 1982. Accessed 2026-11-23.
- [Cisco: Port Security Configuration](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst2960/software/release/15-2_2_e/configuration/guide/b_1522e_2960c_nsg/b_1522e_2960c_nsg_chapter_0110.html) — Cisco, IOS 15.x. Accessed 2026-11-23.
- [MITRE ATT&CK: Impersonation - Masquerading](https://attack.mitre.org/techniques/T1656/) — MITRE, current. Accessed 2026-11-23.
- [Linux ip-link man page](https://man7.org/linux/man-pages/man8/ip-link.8.html) — Linux man-pages project, current. Accessed 2026-11-23.
- [tcpdump man page](https://www.tcpdump.org/manpages/tcpdump.1.html) — tcpdump project, current. Accessed 2026-11-23.
