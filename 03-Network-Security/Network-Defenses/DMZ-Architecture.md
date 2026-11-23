---
title: DMZ Architecture
aliases:
  - Demilitarized Zone Design
  - DMZ Network Design
tags:
  - network-security
  - dmz
  - firewalls
  - architecture
type: defense-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# DMZ Architecture

> [!info]+ Key idea
>
> A DMZ is a small network that holds public-facing services separated from the internal network by a firewall. Its purpose is to let the internet reach those services without ever giving internet traffic a direct path to internal systems.

## Why a DMZ exists

A demilitarized zone, named after the military term for a buffer area between opposing forces, solves a specific problem: some services must be reachable from untrusted networks. If you place a web server on the internal LAN and open port 443 to the internet, any flaw in that server gives an attacker a foothold inside your trusted network.

A DMZ puts such servers on a separate segment. The firewall policy permits internet clients to reach only the DMZ service, and blocks the DMZ from initiating connections into the internal network. If the web server is compromised, the attacker lands in a zone with no route to internal hosts except through a narrow, monitored flow.

The DMZ is described conceptually in `Security-Zones.md` and `Perimeter-Based-Security.md` in Security-Fundamentals; this note covers the designs and configurations.

## The three classic DMZ designs

### Design 1: single firewall with three interfaces

The most common small-office design uses one firewall with at least three interfaces: outside to the internet, DMZ to the public servers, and inside to the internal network.

```mermaid
flowchart LR
    INET["Internet"]
    FW["Firewall<br/>3 interfaces"]
    DMZ["DMZ<br/>web, mail, DNS"]
    LAN["Internal LAN<br/>users and servers"]

    INET -->|"WAN"| FW
    FW -->|"DMZ interface<br/>443 only inbound"| DMZ
    FW -->|"LAN interface<br/>no inbound from DMZ"| LAN
    DMZ -.->|"blocked by default"| LAN
```

All traffic between any two zones passes through the same device, so one policy set controls everything. The drawback is that the firewall is a single point of failure and must handle all traffic. The internal LAN and DMZ also share one device, so a firewall compromise affects both.

### Design 2: two firewalls, DMZ between them

A more robust design places the DMZ between two firewalls: an external firewall facing the internet and an internal firewall facing the LAN.

```mermaid
flowchart LR
    INET["Internet"]
    FW1["External firewall<br/>allow 80/443 to DMZ"]
    DMZ["DMZ<br/>public services"]
    FW2["Internal firewall<br/>DMZ to LAN restricted"]
    LAN["Internal LAN"]

    INET --> FW1
    FW1 --> DMZ
    DMZ --> FW2
    FW2 --> LAN
```

Here the two firewalls can be from different vendors, so a vulnerability in one does not automatically compromise the other. The internal firewall can be much stricter: it only permits specific DMZ-to-LAN flows, such as a web server talking to a database on a single port. This is the strongest of the classic designs, at the cost of more hardware and configuration.

### Design 3: host-based or "DMZ on a stick"

Where a separate interface is unavailable, a single firewall interface can carry both inside and DMZ traffic using different IP ranges and VLANs, or a server can run its own host firewall. This is cheaper but harder to reason about and weaker, because a misconfiguration can merge the zones. Use it only in a lab or for low-value services.

## Traffic flows and the rule matrix

A DMZ design is defined by the flows it allows. The table below is the policy most designs converge on.

| Source | Destination | Service | Action | Reason |
|---|---|---|---|---|
| Internet | DMZ web | TCP 80, 443 | Allow | Public service |
| Internet | DMZ web | TCP 22 | Deny | Admin from internet |
| Internet | Internal LAN | Any | Deny | Core purpose of DMZ |
| DMZ web | Internal database | TCP 1433 or 5432 | Allow, specific host | Application backend |
| DMZ web | Internal LAN | Anything else | Deny | Containment |
| Internal LAN | DMZ | TCP 22, 443 | Allow | Management and access |
| Internal LAN | Internet | Common services | Allow | User browsing |

The most important rule is the absence of a general DMZ-to-LAN allow. Only the single database flow crosses inward, and it goes to one host on one port. If the web server is compromised, the attacker cannot scan the internal network.

## Implementing design 1 with nftables

Assume a Linux firewall with `eth0` outside, `eth1` DMZ, and `eth2` inside. The DMZ web server is `172.16.40.10`, and the internal database is `10.0.30.20`.

```bash
# Purpose: three-interface DMZ policy on a lab firewall (Ubuntu 24.04, nftables 1.0.x)
sudo nft add table inet filter
sudo nft add chain inet filter forward '{ type filter hook forward priority 0; policy drop; }'
sudo nft add rule inet filter forward ct state established,related accept
sudo nft add rule inet filter forward iifname "eth0" oifname "eth1" tcp dport { 80, 443 } ct state new accept
sudo nft add rule inet filter forward iifname "eth1" oifname "eth2" ip daddr 10.0.30.20 tcp dport 5432 ct state new accept
sudo nft add rule inet filter forward iifname "eth2" oifname "eth0" ct state new accept
sudo nft add rule inet filter forward iifname "eth2" oifname "eth1" ct state new accept
```

Explanation of the rules in order: connection tracking allows replies; internet clients may reach DMZ web ports; the DMZ web may reach the one database on one port; internal hosts may go out to the internet; internal hosts may reach the DMZ. Anything else, including DMZ to internal LAN, is dropped by the default policy.

Verify with `sudo nft -a list ruleset` and test traffic:

```bash
# Purpose: verify DMZ policy from the external lab VM
curl -sS -o /dev/null -w "%{http_code}\n" http://172.16.40.10/
nc -vz -w 3 10.0.0.50 22
```

The first command should return an HTTP code such as 200; the second, an attempt from the external VM to an internal host, should fail. Run these only against your own lab hosts.

> [!warning]+ Access-affecting rule set
>
> Default-drop forwarding can cut off management access to the firewall or block your own return path. Keep a console session, snapshot the VM, and roll back with `sudo nft delete table inet filter`. If you manage the firewall over the inside interface, ensure the `eth2` to `eth0` and `eth2` to `eth1` rules exist before enabling policy drop.

## Implementing with pfSense

In pfSense, assign one interface per zone. On the WAN tab create allow rules for TCP 80 and 443 with destination the DMZ web address. On the DMZ tab, create a single allow rule to the internal database on port 5432, then rely on the implicit default deny for all other DMZ-to-LAN traffic. On the LAN tab allow all outbound traffic. pfSense is stateful, so return traffic is permitted automatically.

A common mistake is to add a broad "DMZ to any" allow rule and then try to deny specific internal addresses below it. Because pfSense evaluates top-down and stops at the first match, the broad rule wins and the denies never apply. Place narrow denies above broad allows, or avoid the broad allow entirely.

## NAT interaction and public addressing

Most DMZs use [[NAT]] to map a public address to a private DMZ server. With static NAT or a port forward, the firewall translates the destination address of inbound packets from the public IP to `172.16.40.10` before applying the filter policy. Order matters: in many firewalls destination NAT is processed before the filter decision, so the filter rule must match the private address after translation.

```bash
# Purpose: DNAT public 443 to DMZ web server (Ubuntu 24.04, nftables 1.0.x)
sudo nft add table inet nat
sudo nft add chain inet nat prerouting '{ type nat hook prerouting priority -100; }'
sudo nft add rule inet nat prerouting iifname "eth0" tcp dport 443 dnat to 172.16.40.10:443
```

The priority value `-100` ensures NAT happens before the filter hook at priority 0. [[NAT-and-Firewall-Interaction]] explains this ordering in depth. The filter rule must then permit traffic to `172.16.40.10`, not to the public address.

## Attack surface and containment

The DMZ is assumed to be the most attacked part of the network. Design for that assumption.

- No domain membership for DMZ servers where possible, so a compromise does not yield domain credentials.
- Local host firewall on each DMZ server permitting only its service port and management from the management subnet.
- Outbound filtering from the DMZ, because compromised servers often need to download tools or contact a command server; restrict this too.
- Logging of all denied DMZ-to-LAN attempts, which is a high-value intrusion indicator.
- Separate credentials for DMZ and internal systems; never reuse administrative accounts.

A stolen web shell on a DMZ host should find nothing to talk to internally except the single database flow. That is the containment goal.

## Failure scenarios

- If the internal firewall in design 2 fails closed, the DMZ service becomes unavailable to internal users but the network stays secure; plan for this in availability requirements.
- If NAT rules and filter rules disagree, public traffic reaches the real address but is dropped; always test from outside after changing either.
- If the DMZ server is dual-homed (has an interface on the LAN), the design is defeated. Physically and logically prevent this.
- If management traffic to the DMZ originates from the internet, the DMZ is only one credential away from the attacker; require a VPN or jump host from the management zone.

## Verification checklist

1. Confirm internet to DMZ 443 works and internet to internal does not.
2. Confirm DMZ to internal database works on the single allowed port only.
3. From a compromised-lab DMZ host, attempt a port scan of the internal LAN; all probes should be dropped and logged.
4. Review firewall counters and logs for the expected matches.
5. Check that the host firewall on the DMZ server mirrors the network policy.

## References

- [NIST SP 800-41 Rev. 1: Guidelines on Firewalls and Firewall Policy](https://doi.org/10.6028/NIST.SP.800-41r1) — NIST, September 2009. Accessed 2026-11-23.
- [RFC 3022: Traditional IP Network Address Translator (Traditional NAT)](https://www.rfc-editor.org/rfc/rfc3022) — IETF, January 2001. Accessed 2026-11-23.
- [nftables Wiki: NAT](https://wiki.nftables.org/wiki-nftables/index.php/Performing_Network_Address_Translation_(NAT)) — nftables project, current. Accessed 2026-11-23.
- [pfSense Documentation: Firewall Rule Methodology](https://docs.netgate.com/pfsense/en/latest/firewall/rule-methodology.html) — Netgate, current. Accessed 2026-11-23.
- [Cisco: Configuring IP Access Lists](https://www.cisco.com/c/en/us/support/docs/security/ios-firewall/23602-confaccesslists.html) — Cisco, IOS 15.x. Accessed 2026-11-23.
- [NIST SP 800-207: Zero Trust Architecture](https://doi.org/10.6028/NIST.SP.800-207) — NIST, August 2020. Accessed 2026-11-23.
