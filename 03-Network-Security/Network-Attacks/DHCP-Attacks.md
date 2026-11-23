---
title: DHCP Attacks
aliases:
  - DHCP Starvation
  - Rogue DHCP Server
  - DHCP Option Abuse
tags:
  - network-security
  - dhcp
  - layer-2
  - protocol-attack
type: attack-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# DHCP Attacks

> [!info]+ Key idea
>
> DHCP assigns addresses and default settings to clients, but a client that has no address yet has no way to authenticate the server. An attacker can exhaust the address pool (starvation) and then offer clients a fake default gateway or DNS server, placing themselves in the middle of traffic.

## 1. Scope and background

Dynamic Host Configuration Protocol (DHCP, RFC 2131) automates IP address assignment. A client broadcasts a discover message, servers offer addresses, the client requests one, and the server acknowledges. Because the exchange happens before the client has an address, it is vulnerable to two related abuses:

- DHCP starvation: consume every address in the pool so legitimate clients get no address.
- Rogue DHCP server: answer clients with false configuration, typically a fake default gateway or DNS server.

The deeper network-level notes [[DHCP-Starvation]] and [[Rogue-DHCP-Server]] cover those attacks individually; this note explains the protocol mechanism, the option abuse, and the layers of defence. [[ARP-Attacks]] and [[Man-in-the-Middle-Attacks]] cover what follows once traffic is redirected.

> [!warning+] Authorised use only
>
> Only run DHCP tests on an isolated lab network that you own. A rogue DHCP server on a shared network disrupts real users. Use a private range such as `192.168.56.0/24` and a lab VM, and disable the lab service after the exercise.

## 2. DHCP packet fields

DHCP messages are based on the BOOTP format (RFC 2131, RFC 2132). No fields below are invented.

| Field | Size | Meaning | Relevance to attacks |
|---|---|---|---|
| op | 1 byte | 1 = request, 2 = reply | Distinguishes client and server messages |
| htype, hlen | 1 byte each | Hardware address type and length | Usually Ethernet, 6 bytes |
| hops | 1 byte | Relay-agent hop count | Used by relay agents |
| xid | 4 bytes | Transaction ID | Matches requests to replies |
| secs | 2 bytes | Seconds since client started | Used in starvation timing analysis |
| flags | 2 bytes | Broadcast flag | Affects how replies are sent |
| ciaddr | 4 bytes | Client IP address | Usually zero for a new client |
| yiaddr | 4 bytes | Your (offered) IP address | Where an attacker assigns a rogue address |
| siaddr | 4 bytes | Next server address | Can point to a malicious boot server |
| giaddr | 4 bytes | Relay agent address | Used by DHCP relay |
| chaddr | 16 bytes | Client hardware address | Attackers change this to request many addresses |
| sname, file | 64, 128 bytes | Server name and boot file | Used in some boot scenarios |
| options | variable | Magic cookie 0x63825363 then options | Carries gateway, DNS, lease time, and more |

### 2.1 Options commonly abused

| Option | Name | Normal use | Abuse |
|---|---|---|---|
| 3 | Router | Default gateway | Point clients at the attacker's machine |
| 6 | Domain name server | DNS resolvers | Point clients at a malicious resolver |
| 15 | Domain name | Local domain | Redirect name resolution behaviour |
| 51 | IP address lease time | How long the address is valid | Very short leases cause frequent renewals and load |
| 121 | Classless static routes | Extra routes | Insert routes that redirect traffic |

## 3. Normal flow and attack flow

```mermaid
sequenceDiagram
    participant C as Legitimate client
    participant S as Legitimate DHCP server
    participant A as Attacker
    C->>S: DHCPDISCOVER (broadcast)
    S-->>C: DHCPOFFER (yiaddr = 192.168.56.50)
    C->>S: DHCPREQUEST
    S-->>C: DHCPACK (router = 192.168.56.1)
    Note over C,S: Normal address assignment
    A->>C: DHCPOFFER (router = attacker address, DNS = attacker)
    Note over C: If the client accepts the rogue offer,
    C->>A: Traffic flows through the attacker
```

In a starvation attack, the attacker first sends many DHCPREQUESTs with different hardware addresses, consuming all offers in the server's pool. Legitimate clients then receive no address. The attacker starts a rogue server, so the only offers left are the attacker's — a combination known as starvation plus rogue server.

## 4. Mechanism and calculations

Starvation works because many servers allocate an address as soon as an offer is made, without verifying that the client really exists. By varying `chaddr`, an attacker makes each request look like a new client.

Illustrative calculation using lab numbers:

```text
DHCP pool: 192.168.56.10 - 192.168.56.250 = 241 addresses
Attacker request rate: 10 requests/s with unique chaddr values
Time to exhaust the pool = 241 / 10 ~= 24 seconds
Lease time = 3600 s, so addresses remain tied up for an hour unless released.
```

```text
Rogue server effect:
  Legitimate clients receive router = 192.168.56.1 (real gateway)
  Rogue offer sends router = 192.168.56.66 (attacker)
  Client's default route now points to the attacker -> full interception of
  traffic that leaves the local subnet, subject to the attacker forwarding it.
```

The option abuse is powerful because most clients trust the DHCP server completely. Option 3 changes the default gateway; option 6 changes DNS; option 121 can add routes that send specific networks through the attacker.

## 5. Normal versus abnormal behaviour

Normal DHCP traffic has a modest number of discover and request messages, replies from one or two known servers, and stable lease durations. Abnormal signs include:

- A sudden burst of discover or request messages with rapidly changing client hardware addresses.
- DHCPOFFER or DHCPACK messages from an unexpected MAC address.
- Clients reporting addresses with an unfamiliar gateway or DNS server.
- A sharp rise in the number of leases and pool utilisation.
- Short lease times that do not match the organisation's policy.

## 6. Weaknesses exploited

- No authentication in basic DHCP; RFC 3118 defines authentication but it is not widely deployed.
- Clients generally accept the first valid-looking offer.
- Servers track client identity by hardware address, which is trivially changed.
- Switches forward DHCP broadcasts to all ports in the VLAN by default, so a rogue server can reach every client.

## 7. Impact

- Denial of service: legitimate clients get no address or an unusable one.
- Man-in-the-middle: traffic passes through the attacker, enabling sniffing and manipulation; see [[Man-in-the-Middle-Attacks]].
- DNS redirection: clients resolve names through a malicious resolver, enabling phishing and further attacks.
- Loss of trust in network configuration, with difficult-to-diagnose intermittent failures.

## 8. Detection

- DHCP server logs: lease count, pool utilisation, and repeated requests from changing hardware addresses.
- Switch logs: DHCP snooping violations and untrusted ports sending DHCP replies.
- End-host checks: compare the assigned gateway and DNS against known-good values.
- Packet capture: Wireshark filters on a prepared capture.

```text
bootp                              // DHCP/BOOTP messages
bootp.opcode == 2                  // replies (OFFER/ACK)
dhcp.option.dhcp == 5              // DHCPACK messages
```

Suricata rule concept for DHCP replies from a source other than the authorised server MAC (replace the MAC with your lab value):

```text
alert udp any 67 -> any 68 (msg:"LAB Rogue DHCP server reply"; eth.src != 00:11:22:33:44:55; sid:900090; rev:1;)
```

Purpose: alert when a DHCP reply arrives from an unexpected Ethernet source. Privileges: read access to the interface. Expected output: alerts with the offending MAC. Common error: DHCP relay agents and legitimate backup servers can also send replies; build an explicit allowlist. The `eth.src` comparison is illustrative; verify the exact rule syntax against your Suricata version. Verify with a lab capture containing a known rogue offer.

## 9. Prevention and mitigation

The standard defence is DHCP snooping on switches, usually combined with Dynamic ARP Inspection and IP source guard.

- Enable DHCP snooping and mark only the port toward the legitimate server (or relay) as trusted. Untrusted ports cannot send DHCP replies, which stops a rogue server.
- Limit the rate of DHCP messages on access ports to slow starvation.
- Use port security to restrict the number of MAC addresses per port.
- Use 802.1X/network access control so only authorised devices connect.
- Use static addressing for critical infrastructure such as routers, servers, and switches.
- Consider DHCP authentication (RFC 3118) where supported.

Illustrative Cisco IOS configuration for a lab switch:

```cisco
ip dhcp snooping
ip dhcp snooping vlan 10
!
interface GigabitEthernet0/1
 description LAB-DHCP-SERVER
 ip dhcp snooping trust
!
interface GigabitEthernet0/2
 description LAB-ACCESS-PORT
 ip dhcp snooping limit rate 15
!
interface GigabitEthernet0/3
 description LAB-ROGUE-TEST-PORT
 ip dhcp snooping untrust
```

Purpose: enable snooping on VLAN 10, trust only the server port, and rate-limit an access port to 15 DHCP messages per second. Privileges: privileged configuration mode. Warn: misconfiguring the trusted port will break address assignment for the whole VLAN; take a backup and verify with `show ip dhcp snooping` and `show ip dhcp snooping binding`. Rollback includes `no ip dhcp snooping` and removing the interface commands. Verify that a client on the access port receives an address and that a simulated rogue offer is dropped.

## 10. Engineering depth and current practice

DHCP snooping creates a binding table of MAC address, IP address, lease time, VLAN, and port. That table is the foundation for two further controls: Dynamic ARP Inspection, which validates ARP packets against the bindings ([[ARP-Attacks]]), and IP source guard, which filters IP packets with spoofed source addresses. Together they address the chain of attacks that begins with a rogue DHCP server. The trade-off is operational complexity: relay agents, backup servers, and virtual machines that move between ports must be handled carefully, and the binding table must be maintained. In modern networks, 802.1X and network access control reduce the chance that an attacker can connect at all, but DHCP snooping remains a core Layer 2 defence.

## 11. Related notes

- [[DHCP-Starvation]], [[Rogue-DHCP-Server]] — dedicated network-level notes.
- [[ARP-Attacks]], [[ARP-Spoofing]] — the follow-on attack once traffic is intercepted.
- [[Man-in-the-Middle-Attacks]] — the goal of rogue configuration.
- [[DHCP]], [[DHCP-Services]] — fundamentals domain background.
- [[Network-Access-Control]] — planned Module 3 control.

## References

- [RFC 2131: Dynamic Host Configuration Protocol](https://www.rfc-editor.org/rfc/rfc2131) — IETF, 1997. Accessed 2026-11-23.
- [RFC 2132: DHCP Options and BOOTP Vendor Extensions](https://www.rfc-editor.org/rfc/rfc2132) — IETF, 1997. Accessed 2026-11-23.
- [RFC 3118: Authentication for DHCP Messages](https://www.rfc-editor.org/rfc/rfc3118) — IETF, 2001. Accessed 2026-11-23.
- [Cisco: DHCP Snooping configuration documentation](https://www.cisco.com/) — Cisco Systems, current. Accessed 2026-11-23.
- [Cisco IOS Security Configuration Guide](https://www.cisco.com/) — Cisco Systems, current. Accessed 2026-11-23.
- [MITRE ATT&CK: Man-in-the-Middle, T1557](https://attack.mitre.org/techniques/T1557/) — MITRE, current. Accessed 2026-11-23.
