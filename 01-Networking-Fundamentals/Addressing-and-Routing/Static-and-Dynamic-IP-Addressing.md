---
title: Static and Dynamic IP Addressing
aliases:
  - IP Address Assignment
  - Static vs DHCP
  - SLAAC and APIPA
tags:
  - networking
  - addressing
  - dhcp
  - configuration
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Static and Dynamic IP Addressing

> [!info]+ Key idea
>
> A device can receive its IP address by manual configuration, DHCP, IPv6 stateless autoconfiguration, or automatic private addressing. Each method suits a different situation, and the same device can use different methods on different interfaces.

## The four ways a device gets an address

Every network interface needs an address before it can communicate using IP. There are four common ways to obtain one:

| Method | Who chooses the address | Typical use | Survives reboot | Main failure mode |
|---|---|---|---|---|
| Static (manual) | An administrator types it in | Servers, routers, printers, lab devices | Yes | Typo or duplicate address |
| DHCP | A DHCP server leases an address | Client computers, phones, most end devices | Yes, while the lease is valid | No server reachable |
| SLAAC | The device builds its own from a router advertisement | IPv6 clients | Yes, while the prefix is valid | No router advertisement |
| APIPA / link-local | The device picks an address itself when nothing else works | Small IPv4 link-local networks, fallback | Usually per boot | No off-network communication |

> [!note]+ These methods can overlap
>
> A server may have a static IPv4 address and an IPv6 address from SLAAC on the same interface. A laptop may use DHCP at work and APIPA at home when the router is misconfigured. Interface configuration is per interface, not per machine.

## Static addressing

Static addressing means typing the address, prefix length, and default gateway into the device by hand. It gives predictable results: the address never changes unless someone changes it.

Use static addressing for devices that other systems refer to by address, such as servers, network printers, routers, switches, and security appliances. It is also the standard approach in a small lab where you control every device.

The drawbacks are operational. Each address must be recorded, duplicates can be created by mistake, and moving a device to another network requires reconfiguring it. A static address that is no longer in use is not automatically reclaimed, so documentation matters.

## DHCP

Dynamic Host Configuration Protocol (DHCP) is the standard way IPv4 clients get addresses. It is defined in RFC 2131 and described in depth in [[DHCP]], with deployment patterns in [[DHCP-Services]].

In brief, the client and server exchange four messages, often remembered as DORA:

1. Discover: the client broadcasts a request for any DHCP server.
2. Offer: a server offers an address and configuration details such as the subnet mask, default gateway, and DNS servers.
3. Request: the client asks to use the offered address.
4. Acknowledgment: the server confirms, and the client installs the address.

The address is leased, not owned permanently. The client renews the lease before it expires. If the client leaves the network, the address eventually returns to the pool. This automation is why almost all end-user devices use DHCP.

### DHCP reservations

A reservation is a DHCP server rule that always gives the same address to a particular device, identified by its MAC address. The device still uses DHCP, so it also receives the mask, gateway, and DNS settings automatically, but its address is predictable.

Reservations combine the stability of static addressing with the convenience of centralized configuration. They are useful for printers, cameras, and lab machines. The trade-off is that changing a network card changes the MAC address and breaks the reservation. [[MAC-Addressing]] explains MAC addresses and why randomization can interfere with reservations.

## SLAAC

Stateless Address Autoconfiguration (SLAAC) is the IPv6 equivalent of "configure yourself." A router on the local link periodically sends Router Advertisement messages containing the network prefix. A device combines that prefix with an interface identifier of its own and assigns itself an address without any DHCP server. SLAAC is defined in RFC 4862 and covered in [[IPv6-Addressing]].

Because SLAAC has no server, it cannot hand out every setting a device might need. DNS information is normally delivered through other means, and the device still needs a default gateway, which it learns from the same router advertisement.

> [!important]+ IPv6 does not use ARP, and it has no broadcast
>
> IPv6 uses ICMPv6 Neighbor Discovery instead of ARP. See [[IPv6-Neighbor-Discovery]] and [[ARP-and-MAC-Resolution]].

## APIPA

Automatic Private IP Addressing (APIPA) is the Windows name for IPv4 link-local addressing defined in RFC 3927. If a device is set to use DHCP but no server answers, it assigns itself an address in the range `169.254.0.0/16` with a `/16` mask. Linux and other systems have equivalent link-local behavior.

APIPA lets devices on one local link talk to each other without any configuration. It does not provide a default gateway, so it does not give internet access. A device with a `169.254.x.x` address usually means DHCP failed, which is a useful troubleshooting clue.

## How a device decides which method to use

```mermaid
flowchart TD
    A[Interface comes up] --> B{IPv4 configured manually?}
    B -->|Yes| C[Use the static address]
    B -->|No| D{DHCP enabled and server responds?}
    D -->|Yes| E[Use leased DHCP address]
    D -->|No| F[Fall back to link-local 169.254/16]
    A --> G{IPv6 enabled?}
    G -->|Yes| H[Create link-local fe80 address automatically]
    H --> I{Router Advertisement received?}
    I -->|Yes| J[Add global address via SLAAC]
    I -->|No| K[Keep only the link-local address]
```

The two branches run independently: one for IPv4, one for IPv6. A host normally has an IPv6 link-local address (`fe80::`) even when no router is present, just as it may have an IPv4 link-local address when DHCP fails. Understanding that a single interface can hold several addresses at once prevents a lot of confusion when reading `ip addr` or `ipconfig` output.

## Configuring addresses in a lab

The commands below are for an isolated lab: a personal virtual machine, a local Packet Tracer file, or a network you own. Changing addresses on a production machine can disconnect it from the network.

### Linux with `ip`

The `ip` command comes from the iproute2 package and is present on most modern Linux distributions. The `address` object is commonly shortened to `addr`.

```bash
# Show all addresses on all interfaces
ip addr show

# Show addresses on one interface
ip addr show dev eth0

# Add a static IPv4 address with a /24 prefix to eth0
sudo ip addr add 192.168.1.50/24 dev eth0

# Add a default gateway (route for all destinations not on the local network)
sudo ip route add default via 192.168.1.1 dev eth0

# Remove the address again
sudo ip addr del 192.168.1.50/24 dev eth0
```

Explanation of the parts:

- `show` lists current addresses. Expect output such as `inet 192.168.1.50/24 brd 192.168.1.255 scope global eth0`, which gives the address, prefix, broadcast address, scope, and interface.
- `add` installs an address. `192.168.1.50/24` supplies both the address and the prefix length in one value, so no separate mask is needed.
- `dev eth0` selects the interface. Use `ip link show` first to find the real interface name, which may be `ens160` or similar on newer systems.
- `sudo` is required because changing network configuration needs administrator privileges.
- `del` removes exactly the address and prefix you specify. `ip addr flush dev eth0` removes every address on the interface and is dangerous because it can immediately break connectivity.

Addresses added with `ip addr add` disappear at reboot unless you also write them into the system's persistent configuration, such as Netplan or NetworkManager on Ubuntu, or `network-scripts` or NetworkManager on Red Hat family systems.

### Windows with PowerShell and `netsh`

Modern Windows uses PowerShell cmdlets from the NetTCPIP module. First find the interface name with `Get-NetAdapter`.

```powershell
# List network adapters and their names
Get-NetAdapter

# Show current IP addresses
Get-NetIPAddress

# Assign a static IPv4 address, prefix length, and default gateway
New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress 192.168.1.50 -PrefixLength 24 -DefaultGateway 192.168.1.1

# Verify the result
Get-NetIPAddress -InterfaceAlias "Ethernet" -AddressFamily IPv4
```

Explanation:

- `-InterfaceAlias` selects the adapter by its friendly name, as shown by `Get-NetAdapter`.
- `-IPAddress` sets the address, and `-PrefixLength 24` means a `255.255.255.0` mask. PowerShell uses the prefix length rather than a dotted mask.
- `-DefaultGateway` sets the router address. Microsoft documentation notes that the gateway must be in the same subnet as the address you assign.
- Running `New-NetIPAddress` on an interface that has DHCP enabled automatically disables DHCP on that interface.
- `Get-NetIPAddress` shows the result. Look for the `IPAddress`, `PrefixLength`, and `InterfaceAlias` columns.

The older `netsh` command is still present and useful on legacy systems:

```text
netsh interface ip set address name="Ethernet" static 192.168.1.50 255.255.255.0 192.168.1.1
netsh interface ip set address name="Ethernet" source=dhcp
```

The first line sets a static address with a dotted-decimal mask and gateway. The second returns the interface to DHCP. The interface name must match exactly, including capitalization.

### Cisco IOS router interface (lab only)

On a Cisco router, an interface must have an address and be administratively enabled before it can forward traffic.

```text
enable
configure terminal
interface GigabitEthernet0/0
 ip address 192.168.1.1 255.255.255.0
 no shutdown
 end
show ip interface brief
copy running-config startup-config
```

Explanation line by line:

- `enable` enters privileged EXEC mode. In a real environment this requires a password; in Packet Tracer it often does not.
- `configure terminal` enters global configuration mode.
- `interface GigabitEthernet0/0` selects the physical interface to configure. Use `show ip interface brief` first to see which interfaces exist.
- `ip address 192.168.1.1 255.255.255.0` sets the address and mask. Cisco IOS traditionally uses a dotted-decimal mask here rather than `/24`.
- `no shutdown` enables the interface. Cisco interfaces are shut down by default, and an interface that is administratively down shows as `down/down`.
- `end` returns to privileged EXEC mode.
- `show ip interface brief` verifies the state. Expect the interface to show `up/up` and the assigned address.
- `copy running-config startup-config` saves the change so it survives a reload. Without it, the configuration is lost on restart.

> [!warning]+ Authorized use only
>
> Only apply these commands on equipment you own or a lab environment. Misconfiguring a router interface can interrupt network access for every device that depends on it.

## Security considerations

Address assignment is a trust boundary. A device that controls addressing can steer traffic.

- Rogue DHCP server: an unauthorized DHCP server can hand out a wrong default gateway and DNS server, redirecting traffic through an attacker. DHCP snooping on managed switches limits DHCP replies to trusted ports.
- Rogue router advertisements: on IPv6, a falsely advertised prefix or default gateway can have the same effect. This is why Router Advertisement Guard exists on managed switches.
- Duplicate addresses: two devices with the same address cause intermittent connectivity and confusing ARP entries. Static documentation and DHCP conflict detection reduce the risk.
- MAC randomization: a device that randomizes its MAC address may stop matching a DHCP reservation. See [[MAC-Addressing]].
- Change tracking: static addresses are easy to audit because they are deliberate. Dynamically assigned addresses require DHCP lease logs to tie an address to a device at a specific time, which matters in incident investigations.

## Summary

Static addressing gives permanence, DHCP automates IPv4 configuration, SLAAC builds IPv6 addresses from router advertisements, and APIPA provides a limited fallback when DHCP fails. Any one interface can hold several addresses from several methods at the same time. Configuration commands differ by platform, but the underlying facts to supply are always the address, the prefix length or mask, and a default gateway where needed.

## References

- [RFC 2131: Dynamic Host Configuration Protocol](https://www.rfc-editor.org/rfc/rfc2131) — the DHCP specification, including lease states and the DORA exchange.
- [RFC 4862: IPv6 Stateless Address Autoconfiguration](https://www.rfc-editor.org/rfc/rfc4862) — defines SLAAC and duplicate address detection.
- [RFC 3927: Dynamic Configuration of IPv4 Link-Local Addresses](https://www.rfc-editor.org/rfc/rfc3927) — defines the `169.254.0.0/16` fallback behavior.
- [Linux manual page: ip-address(8)](https://man7.org/linux/man-pages/man8/ip-address.8.html) — syntax and examples for `ip addr add`, `show`, and `del`.
- [Microsoft Learn: New-NetIPAddress (NetTCPIP)](https://learn.microsoft.com/en-us/powershell/module/nettcpip/new-netipaddress) — parameters and behavior of the PowerShell cmdlet used above.
