---
title: Rogue DHCP Server Lab
aliases:
  - Rogue DHCP Lab
  - Malicious DHCP Offer Exercise
tags:
  - network-security
  - network-attacks
  - dhcp
  - lab
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Rogue DHCP Server Lab

> [!info]+ Key idea
>
> A rogue DHCP server answers clients with a forged configuration, usually pointing them at an attacker-controlled default gateway or DNS server. In this isolated lab you run a legitimate and a rogue DHCP server on the same virtual network, let a client accept one offer, inspect the DHCP packets, then detect and prevent the forgery with DHCP snooping and DAI.

## Title

Rogue DHCP on an isolated virtual network: offering a false gateway, detecting the rogue offer, and stopping it with DHCP snooping.

## Objective

By the end of this lab you will be able to:

1. Explain the DHCP DORA exchange (Discover, Offer, Request, Acknowledgment) and the options that carry gateway and DNS information.
2. Run a legitimate lab DHCP server and a rogue server on one host-only virtual network.
3. Observe a single client accept the rogue offer and see the routing table change.
4. Detect the rogue server from a capture and from switch logs.
5. Mitigate the attack with DHCP snooping and trusted ports, and explain the link to Dynamic ARP Inspection.

The theory behind this exercise is in [[Rogue-DHCP-Server]], [[DHCP-Starvation]], and [[DHCP]].

## Difficulty

Intermediate. You need basic Linux networking, familiarity with `/etc/dnsmasq.conf`, and the ability to read a Wireshark packet list. Cisco IOS commands are shown for the mitigation but can also be demonstrated in Packet Tracer.

## Learning Outcomes

After this lab you can describe each DHCP message and the key options (53, 54, 3, 6), explain why a client accepts the first plausible offer, demonstrate a single rogue offer safely, identify the rogue server by its MAC address in a capture, and configure DHCP snooping so untrusted offers are dropped. You will also understand why DHCP snooping is a prerequisite for DAI.

## Prerequisites

- [[DHCP]] from `01-Networking-Fundamentals/`, including the DORA exchange and lease concept.
- [[IP]], [[Subnetting-Fundamentals]], and the idea of a default gateway.
- Basic Linux commands: `ip`, `systemctl`, `tcpdump`, and editing text files with `sudo`.
- [[ARP-Spoofing-Lab]] is helpful because DAI reuses the DHCP snooping binding table.

## Required Tools

- Three Ubuntu 24.04 LTS VMs on one host-only network: `dhcp-client` (`192.168.56.20` after leasing), `legit-dhcp` (`192.168.56.1`), and `rogue-dhcp` (`192.168.56.10`).
- `dnsmasq` on both DHCP VMs, `tcpdump` and Wireshark/TShark on the client or a monitor VM.
- Optional: Cisco IOS 15.x in Packet Tracer or GNS3 for the DHCP snooping configuration.
- Dummy credentials `labuser` / `Lab-Only-Password-123` on all VMs.

## Lab Environment

> [!warning]+ Isolation is mandatory
>
> Use only a host-only or internal virtual network. Take snapshots of all VMs (`dhcp-lab-clean`) before starting. Use only `192.168.56.0/24` and the dummy credentials `labuser` / `Lab-Only-Password-123`. Never run a rogue DHCP server on a real network, never connect this lab to a router that provides real DHCP, and never target a third-party system. Keep the rogue server's scope to a single client and a single lease so no address starvation occurs.

The legitimate server offers addresses from `192.168.56.100-150` with gateway `192.168.56.1`. The rogue server offers addresses from the same subnet but with gateway `192.168.56.10`, which is the attacker VM. A fourth VM or the attacker acts as a packet monitor using a capture on the shared virtual segment.

## Network Topology

```mermaid
flowchart LR
    C["DHCP client<br/>broadcasts Discover"]
    L["Legitimate DHCP<br/>192.168.56.1<br/>gateway .1"]
    R["Rogue DHCP<br/>192.168.56.10<br/>gateway .10 (attacker)"]
    C -->|"Discover to 255.255.255.255"| L
    C -->|"Discover to 255.255.255.255"| R
    L -->|"Offer: gateway 192.168.56.1"| C
    R -->|"Offer: gateway 192.168.56.10"| C
    Note1["Client may accept the first offer"]
```

Both servers see the broadcast Discover, and both may reply. Whichever Offer the client accepts determines its default gateway and DNS server. This is the trust weakness the lab demonstrates.

## IP Addressing Plan

| Role | Hostname | Static IP | DHCP role | Key option value |
|---|---|---|---|---|
| Client | `dhcp-client` | none initially | Requests a lease | receives gateway + DNS |
| Legitimate server | `legit-dhcp` | `192.168.56.1` | Authorised DHCP | option 3 = `192.168.56.1` |
| Rogue server | `rogue-dhcp` | `192.168.56.10` | Unauthorised DHCP | option 3 = `192.168.56.10` |
| Lab subnet | — | `192.168.56.0/24` | Broadcast domain | netmask `255.255.255.0` |

Every address is in the private `192.168.56.0/24` range. The rogue gateway is the attacker's own VM, not a real router.

## Safety Requirements

- Keep all VMs on one host-only adapter with no NAT or bridged connection to a production network.
- Snapshot before starting and restore afterwards.
- The rogue server serves exactly one small address pool and one client; do not use a starvation tool or send a flood of DISCOVER packets.
- Do not provide a real DNS service or intercept real credentials; the "attacker" VM only answers pings for demonstration.
- Do not repeat this configuration on any network you do not own or administer. Never target a public IP address or a third-party system.
- Record the legitimate server's MAC address so you can distinguish the two Offers in the capture.

## Initial Configuration

On `legit-dhcp`, configure a small authorised pool:

```bash
# Purpose: install dnsmasq and configure a legitimate lab DHCP pool.
sudo apt update
sudo apt install -y dnsmasq
sudo cp /etc/dnsmasq.conf /etc/dnsmasq.conf.bak
sudo tee /etc/dnsmasq.conf > /dev/null <<'EOF'
interface=enp0s8
listen-address=192.168.56.1
dhcp-range=192.168.56.100,192.168.56.150,255.255.255.0,12h
dhcp-option=3,192.168.56.1
dhcp-option=6,192.168.56.1
bind-interfaces
EOF
sudo ip addr add 192.168.56.1/24 dev enp0s8
sudo systemctl restart dnsmasq
```

Purpose: `dhcp-range` defines the pool and lease time; `dhcp-option=3` sets the default gateway (option 3), `dhcp-option=6` sets the DNS server (option 6); `bind-interfaces` makes dnsmasq listen only on the named interface. Requires root. Expected: `systemctl status dnsmasq` shows `active (running)`. An error such as `failed to create listening socket` means the address was not assigned — check `ip addr show dev enp0s8` first.

On `rogue-dhcp`, configure the malicious pool:

```bash
# Purpose: configure a rogue server that points clients at the attacker as gateway.
sudo apt install -y dnsmasq
sudo ip addr add 192.168.56.10/24 dev enp0s8
sudo tee /etc/dnsmasq.conf > /dev/null <<'EOF'
interface=enp0s8
listen-address=192.168.56.10
dhcp-range=192.168.56.151,192.168.56.160,255.255.255.0,12h
dhcp-option=3,192.168.56.10
dhcp-option=6,192.168.56.10
bind-interfaces
EOF
sudo systemctl restart dnsmasq
```

The only meaningful difference is `dhcp-option=3,192.168.56.10`, which tells clients to route through the attacker. Note that dnsmasq by default answers only one Offer per client in this simple setup; the "first offer wins" race is what you observe.

On the client, ensure no other DHCP service is active and prepare a capture:

```bash
# Purpose: capture DHCP broadcasts during a single lease request.
sudo tcpdump -i enp0s8 -w ~/rogue-dhcp.pcap 'udp port 67 or udp port 68' &
sudo dhclient -v enp0s8
```

`dhclient -v` requests a lease verbosely, printing each DORA step. Expected output includes `DHCPDISCOVER`, `DHCPOFFER from 192.168.56.x`, `DHCPREQUEST`, and `DHCPACK`. If both servers reply, you may see two OFFER lines. Stop the capture with `kill` or Ctrl-C after the ACK.

## Step-by-Step Procedure

1. On the legitimate server, record its interface MAC: `ip link show dev enp0s8`.
2. On the rogue server, record its interface MAC: `ip link show dev enp0s8`.
3. On the client, start the capture and run `dhclient -v enp0s8` once.
4. Note which server's Offer the client accepted and the gateway in the ACK.
5. On the client, inspect the routing table: `ip route show`. If the rogue Offer won, the default gateway is `192.168.56.10`.
6. Detection exercise A: open `~/rogue-dhcp.pcap` in Wireshark and filter `dhcp`. Identify DHCPOFFER packets and their Ethernet source MACs. The MAC that does not belong to the legitimate server is the rogue.
7. Detection exercise B: apply `bootp.option.dhcp == 2` (DHCPOFFER is message type 2) and note option 54 (server identifier), option 3 (router), and option 6 (DNS). An unexpected router value is the indicator.
8. Mitigation exercise: on a Cisco switch in Packet Tracer/GNS3, enable DHCP snooping, mark only the port toward `legit-dhcp` as trusted, and enable DAI. Repeat the capture; the rogue OFFER should no longer reach the client.
9. Restore the client's legitimate lease with `sudo dhclient -r enp0s8 && sudo dhclient -v enp0s8` after trusted ports are configured.
10. Document the before-and-after routing tables.

## Commands

| Command | Purpose | Syntax and key flags | Privileges | Expected output / errors |
|---|---|---|---|---|
| `tcpdump -i IFACE -w FILE 'udp port 67 or udp port 68'` | Capture DHCP | Quoted capture filter for BOOTP/DHCP ports; `-w` writes PCAP | `sudo` | `listening on enp0s8` then packet count |
| `dhclient -v IFACE` | Request a lease verbosely | `-v` prints DORA steps; `-r` releases | `sudo` | `DHCPOFFER from 192.168.56.1` etc.; `No DHCPOFFERS received` if servers are down |
| `ip route show` | Print the routing table | No flags needed | User | `default via 192.168.56.10 dev enp0s8` if rogue offer accepted |
| `ip link show dev IFACE` | Read the MAC address | `dev` selects interface | User | `link/ether 08:00:27:...` |
| Cisco `ip dhcp snooping` | Enable DHCP snooping globally | Global configuration mode | Privileged EXEC | Verify with `show ip dhcp snooping` |
| Cisco `ip dhcp snooping trust` | Trust a port to forward Offers | Interface configuration mode | Privileged EXEC | Untrusted ports drop DHCP server messages |
| Cisco `ip dhcp snooping binding` | Show learned bindings | Privileged EXEC | — | Lists MAC, IP, lease, VLAN, port |
| Cisco `ip arp inspection vlan 1` | Enable DAI using the binding table | Global configuration mode | Privileged EXEC | Verify with `show ip arp inspection` |

Verification after configuration: `show ip dhcp snooping` must list the trusted port, `show ip dhcp snooping binding` must show the client's lease, and a fresh `dhclient` run must obtain the gateway from the legitimate server only.

## Scripts

A short Wireshark/TShark extraction script, `~/dhcp-inspect.sh`, makes the detection step repeatable:

```bash
#!/usr/bin/env bash
# Purpose: list DHCP offers, their server identifiers, and offered gateway values.
PCAP="$HOME/rogue-dhcp.pcap"
echo "DHCP offers (message type 2) with server IDs:"
tshark -r "$PCAP" -Y "bootp.option.dhcp == 2" \
  -T fields -e frame.time_relative -e eth.src \
  -e bootp.option.dhcp_server_id -e bootp.option.router
echo
 echo "All DHCP message types in capture:"
tshark -r "$PCAP" -Y "dhcp" \
  -T fields -e bootp.option.dhcp | sort | uniq -c
```

`bootp.option.dhcp` is TShark's field for DHCP message type (1 Discover, 2 Offer, 3 Request, 5 ACK). `bootp.option.dhcp_server_id` is option 54, and `bootp.option.router` is option 3. The Ethernet source MAC (`eth.src`) identifies which VM sent the Offer. Expected output shows two Offers with different server IDs and router values if both servers replied.

Cisco mitigation snippet (Packet Tracer/GNS3, illustrative IOS 15.x):

```cisco
conf t
ip dhcp snooping
ip dhcp snooping vlan 1
interface GigabitEthernet0/1
 description TO-LEGIT-DHCP
 ip dhcp snooping trust
interface GigabitEthernet0/2
 description TO-ROGUE-DHCP
 no ip dhcp snooping trust
interface GigabitEthernet0/3
 description TO-CLIENT
 no ip dhcp snooping trust
exit
ip arp inspection vlan 1
end
show ip dhcp snooping
show ip arp inspection
```

Explanation: `ip dhcp snooping vlan 1` applies snooping to the lab VLAN. Only `Gi0/1` is trusted, so Offers arriving on `Gi0/2` or `Gi0/3` are dropped. `ip arp inspection vlan 1` then uses the binding table to validate ARP replies, linking this lab to [[ARP-Spoofing-Lab]].

## Expected Output

Illustrative Wireshark/TShark output for the detection step (DHCP fields, Wireshark 4.x):

```text
DHCP offers (message type 2) with server IDs:
0.000000000  08:00:27:11:00:01  192.168.56.1    192.168.56.1
0.004120000  08:00:27:AA:00:10  192.168.56.10   192.168.56.10
```

The second Offer's Ethernet source `08:00:27:AA:00:10` matches the rogue VM, and its router option points to the attacker. The client routing table after accepting it would show (illustrative Linux output):

```text
default via 192.168.56.10 dev enp0s8
```

If you only see the legitimate Offer, the rogue server was not running or dnsmasq bound to the wrong interface; check `systemctl status dnsmasq` on both servers.

## Packet-Level Explanation

DHCP is defined by RFC 2131 and uses UDP (server port 67, client port 68). The BOOTP-style header and key options are shown below.

| DHCP/BOOTP field | Size | Discover | Offer / ACK |
|---|---|---|---|
| OP (opcode) | 1 byte | `1` (request) | `2` (reply) |
| HTYPE / HLEN | 1 byte each | `1` / `6` for Ethernet | same |
| XID (transaction ID) | 4 bytes | Random, e.g. `0x4A3F21B0` | Copied from Discover |
| CIADDR | 4 bytes | `0.0.0.0` | `0.0.0.0` |
| YIADDR (your IP) | 4 bytes | `0.0.0.0` | Offered address, e.g. `.151` |
| SIADDR (server IP) | 4 bytes | `0.0.0.0` | Next-server, often `0.0.0.0` |
| CHADDR (client MAC) | 16 bytes | Client Ethernet MAC | Copied from Discover |
| Option 53 | 1 byte | `1` Discover | `2` Offer, `5` ACK |
| Option 54 | 4 bytes | absent | Server identifier |
| Option 3 | variable | absent | Default gateway |
| Option 6 | variable | absent | DNS server list |
| Option 1 | 4 bytes | absent | Subnet mask |

Normal behaviour: one authorised server replies with an Offer whose option 54 identifies it and whose option 3 points to the real gateway. Abnormal behaviour: another server replies with a different option 54 and a router option pointing elsewhere. Because the protocol has no authentication in its basic form (RFC 2131 predates security extensions), any server on the broadcast domain can reply. The client generally accepts the first valid Offer it receives, which is why response timing matters and why a rogue server placed closer to the client can win. DHCP snooping fixes this at the switch by allowing server-direction messages only on administratively trusted ports, creating a binding table that DAI then reuses for ARP validation.

## Security Analysis

The root cause is that basic DHCP has no server authentication: clients trust any Offer that matches their transaction ID. Prerequisites are Layer 2 adjacency and the ability to run a DHCP server on the segment. The impact is configuration poisoning — the attacker becomes the client's gateway and DNS server, enabling interception, phishing, and denial of service. Unlike ARP spoofing this does not require continuous packet injection; a single successful DORA exchange can persist for the whole lease.

Detection relies on knowing which MAC addresses and server identifiers are authorised. A capture showing two Offers with different option 54 values is conclusive. Switch logs from DHCP snooping also record dropped Offers on untrusted ports. Mitigation is DHCP snooping with a minimal set of trusted ports, plus DAI to prevent the follow-on ARP attacks. Limitations: DHCP snooping must be enabled on every switch in the VLAN, and legitimate servers with static clients need manually configured bindings. Authentication mechanisms defined in later DHCP security work are rarely deployed, so switch-level control remains the practical standard.

## Verification

- The capture contains at least one DHCPOFFER (option 53 = 2) from the rogue MAC `192.168.56.10`'s interface.
- `ip route show` on the client reflects whichever gateway the accepted Offer carried.
- `show ip dhcp snooping binding` on the switch lists the client MAC, leased IP, VLAN, and port.
- After DHCP snooping is enabled with only the legitimate port trusted, a fresh `dhclient` run yields `192.168.56.1` as the gateway and the switch logs show the rogue Offer dropped.
- No DISCOVER flood was sent: the PCAP contains a single DORA sequence.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `No DHCPOFFERS received` | dnsmasq bound to wrong interface | Check `interface=` and `listen-address=` and that the IP exists on that interface |
| Only legitimate Offer appears | Rogue dnsmasq failed to start | Check `systemctl status dnsmasq` and port 67 conflicts |
| Client keeps old lease | Lease not released | Run `sudo dhclient -r enp0s8` before requesting again |
| Snooping drops all DHCP | No trusted port configured | Mark only the legitimate server port trusted, then verify with `show ip dhcp snooping` |
| DAI drops legitimate ARP | Binding table empty | Confirm a lease was acquired after snooping was enabled |

## Cleanup

1. On the client, release the lease: `sudo dhclient -r enp0s8`, then restore its original network configuration.
2. On both DHCP VMs, restore `/etc/dnsmasq.conf` from the backup or remove the file you created, then `sudo systemctl restart dnsmasq`.
3. Remove the temporary addresses: `sudo ip addr del 192.168.56.1/24 dev enp0s8` and `sudo ip addr del 192.168.56.10/24 dev enp0s8`.
4. In Packet Tracer/GNS3, remove the snooping configuration or close without saving.
5. Delete `~/rogue-dhcp.pcap` and `~/dhcp-inspect.sh` if not needed, then shut down all VMs and restore the `dhcp-lab-clean` snapshot.

## Questions

1. What four messages make up DORA, and which option identifies the server?
2. Why is one rogue Offer enough to affect a client for hours?
3. How does DHCP snooping decide which Offers are allowed?
4. Why must DAI have a DHCP snooping binding table to work?
5. What is the difference between DHCP starvation and a rogue DHCP server?

## References

- [RFC 2131: Dynamic Host Configuration Protocol](https://www.rfc-editor.org/rfc/rfc2131) — IETF, 1997. Accessed 2026-11-23.
- [RFC 2132: DHCP Options and BOOTP Vendor Extensions](https://www.rfc-editor.org/rfc/rfc2132) — IETF, 1997. Accessed 2026-11-23.
- [Cisco: DHCP Snooping Configuration Guide](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst3560/software/release/12-2_55_se/configuration/guide/scg3560/swdhcpsn.html) — Cisco Systems, IOS 12.2/15.x era documentation. Accessed 2026-11-23.
- [dnsmasq man page](https://thekelleys.org.uk/dnsmasq/docs/dnsmasq-man.html) — Simon Kelley / dnsmasq project, current. Accessed 2026-11-23.
- [Wireshark User Guide: DHCP](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark, current. Accessed 2026-11-23.
- [ISC DHCP and ISC Kea documentation](https://kb.isc.org/docs/kea-administrator-reference-manual) — Internet Systems Consortium, current. Accessed 2026-11-23.
