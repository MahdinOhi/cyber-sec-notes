---
title: Weak Network Authentication
aliases:
  - Legacy Authentication Protocols
  - Insecure Network Authentication Survey
tags:
  - network-security
  - credential-attacks
  - protocols
  - hardening
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Weak Network Authentication

> [!info]+ Key idea
>
> Several widely deployed network protocols were designed before eavesdropping was treated as a routine threat. Telnet, FTP, SNMPv1 and v2c, HTTP Basic, and legacy VPNs expose credentials or rely on broken cryptography. Replacing them with [[SSH]], SFTP or FTPS, SNMPv3, [[HTTPS]], and modern VPNs removes entire classes of credential attack.

> [!note]+ Prerequisites
>
> Read `[[Weak-Authentication]]`, `[[Password-Sniffing]]`, and `[[Credential-Interception]]` first. Related protocol notes in the completed networking domain are [[FTP]], [[SNMP]], [[HTTP]], [[HTTPS]], [[TLS]], [[SSH]], and [[DNS]]. Active Directory and identity policy belong to `11-Identity-and-Access-Management/` (path text; domain empty).

---

## 1. Why Legacy Protocols Persist

Many weak authentication protocols are still present because of inertia. A device was configured years ago, a management tool only speaks an old dialect, or an embedded system has no firmware update path. The protocols were designed in an era of physically controlled networks, where the assumption was that anyone on the cable was authorised.

That assumption no longer holds. Traffic crosses shared switches, wireless networks, cloud links, and compromised hosts. A protocol that sends a reusable secret without encryption hands that secret to every observer. A protocol with a broken key exchange gives an observer the ability to derive session keys.

The correct response is not to make passwords longer. It is to change the protocol or wrap it in a secure channel.

---

## 2. Protocol-by-Protocol Analysis

### 2.1 Telnet

Telnet is defined in RFC 854 (1983). It provides a bidirectional, character-oriented text communication over TCP, usually on port 23. Login prompts, usernames, passwords, and every command are sent as plain bytes. Telnet also supports option negotiation using a special Interpret As Command byte, but this does not add security.

Normal behaviour: an administrator connects to a router or server and types a username and password. Abnormal behaviour: a capture on port 23 contains readable login text; a Telnet service is listening on a host in a modern network.

Replacement: [[SSH]], defined in RFC 4251 and related RFCs, provides encrypted transport, server authentication by host key, and supports public-key authentication. See `[[Secure-Remote-Administration]]` in the planned `03-Network-Defenses/` module.

### 2.2 FTP

FTP is defined in RFC 959 (1985). It uses two connections: a control connection on TCP port 21 and a data connection, traditionally port 20 in active mode or a negotiated port in passive mode. Authentication uses the `USER` and `PASS` commands in the control connection, in cleartext.

```text
USER labuser
PASS Lab-Only-Password-123
```

The control connection is a normal TCP stream, so Wireshark can display both commands. Replacement options are SFTP, which runs over [[SSH]] on port 22, and FTPS, which is FTP over [[TLS]]. The two are not the same and are often confused.

Normal behaviour: an encrypted file transfer service is used. Abnormal behaviour: port 21 traffic with readable `PASS` commands.

### 2.3 SNMPv1 and SNMPv2c

SNMPv1 is defined in RFC 1157, and community-based SNMPv2 in RFC 1901. Both use a community string as a shared secret sent in the packet. The community string acts like a password: the read community permits Get operations, and the write community permits Set operations. Commonly used default values such as `public` and `private` are publicly known.

| Field | Purpose | Security consequence |
|---|---|---|
| Version | Identifies SNMPv1 or v2c | Determines which security model applies |
| Community | Shared string | Visible in the packet; no encryption |
| PDU type | Get, GetNext, Set, Trap, others | A Set from an unauthorised source can change device state |
| Request ID | Correlates request and response | Useful for tracking in a capture |
| Variable bindings | OIDs and values | Exposes configuration and status |

SNMPv3, defined in RFC 3410 and related RFCs, replaces community strings with usernames and offers authPriv security level, which provides authentication and encryption. It is the recommended replacement. See `[[SNMPv3]]` in the planned `03-Network-Defenses/` module.

### 2.4 HTTP Basic authentication

HTTP Basic is defined in RFC 7617. The client sends an `Authorization` header containing the Base64 encoding of `username:password`. Base64 is an encoding scheme that maps bytes to printable characters; it has no key and is trivially reversible.

```text
Authorization: Basic bGFidXNlcjpMYWItT25seS1QYXNzd29yZC0xMjM=
```

Unless the request is inside [[TLS]], every observer can decode the credential. Even inside TLS, Basic sends the credential on every request, so a single server-side logging mistake can expose it. Digest authentication (RFC 7616) improves on this by using challenge-response, but it is still weaker than TLS with a modern authentication scheme.

Normal behaviour: Basic authentication only inside HTTPS, preferably with MFA at the application layer. Abnormal behaviour: a `Basic` header on plain HTTP, or Base64 values appearing in server logs.

### 2.5 Legacy VPNs

Legacy virtual private network technologies include PPTP and L2TP without IPsec, and IKEv1 with pre-shared keys in aggressive mode.

- PPTP uses GRE to carry PPP frames and has relied on MS-CHAPv2 for authentication. MS-CHAPv2 has well-documented cryptographic weaknesses, and PPTP is considered obsolete. Microsoft has deprecated PPTP in recent Windows releases; verify support for your exact version rather than assuming it is available.
- L2TP without IPsec provides tunnelling but no encryption or strong authentication. It must be paired with IPsec to be secure.
- IKEv1 aggressive mode with a pre-shared key exchanges a hash that can be captured and attacked offline to recover the shared secret. IKEv2 with certificates or strong pre-shared keys is the modern choice.

Replacement options are IPsec with IKEv2, WireGuard, and OpenVPN with TLS-based authentication. These are covered in the planned `03-Network-Defenses/` module: `[[IPsec]]`, `[[WireGuard]]`, `[[OpenVPN]]`, and `[[VPN-Technologies]]`.

> [!important]+ Authentication protocols and identity controls
>
> Each replacement above changes where identity is proved. SSH host keys authenticate the server and public keys authenticate the user. SNMPv3 uses usernames with authentication and privacy keys. IPsec and TLS use certificates. These shifts allow centralised identity, revocation, and MFA, which are the subject of `11-Identity-and-Access-Management/` (path text). A protocol upgrade without an identity policy still leaves weak credentials in place.

---

## 3. Packet and Message Structures

### 3.1 Telnet option negotiation

Telnet uses a byte called IAC (Interpret As Command, value 255) followed by a command and an option. For example, `IAC DO ECHO` asks the other side to enable echoing. Options can affect whether a password is echoed on screen, but they do not encrypt the data. Seeing `ff fd 01` in a hex view is a Telnet negotiation, not an encryption handshake.

### 3.2 FTP control commands

```text
USER labuser\r\n
PASS Lab-Only-Password-123\r\n
SYST\r\n
PASV\r\n
RETR report.txt\r\n
```

The `PASS` command is the credential. The `PASV` command negotiates a data port. Normal behaviour on a secure network is that these commands appear only inside an encrypted tunnel; abnormal behaviour is that they are visible in a capture.

### 3.3 SNMP message

The SNMPv1 message structure was given in section 2.3. The key point for an analyst is that the community string is an ordinary octet string in the packet, not a derived proof. Wireshark shows it as `snmp.community`.

### 3.4 HTTP Basic header

The header format is `Authorization: <scheme> <credentials>`, where the scheme is `Basic` and the credentials are Base64. There is no challenge-response in the basic scheme; the client sends the value proactively.

### 3.5 PPTP framing

PPTP encapsulates PPP frames in GRE (Generic Routing Encapsulation, IP protocol 47) and uses TCP port 1723 for control. Analysts should note that GRE has no inherent encryption; encryption comes from MPPE, whose security depends on the authentication protocol. The details are specified in Microsoft's PPTP documentation and related RFCs.

---

## 4. Normal and Abnormal Behaviour

Normal behaviour in a hardened network:

- remote administration uses SSH with key-based authentication;
- file transfer uses SFTP or FTPS;
- network management uses SNMPv3 with authPriv;
- web authentication uses HTTPS with modern schemes and MFA;
- remote access uses IKEv2/IPsec, WireGuard, or OpenVPN with certificates.

Abnormal behaviour:

- any traffic on TCP 23 or 21 to a production host;
- readable `PASS` commands or `Authorization: Basic` headers on port 80;
- SNMPv1 or v2c community strings on a network segment that carries management traffic;
- PPTP control traffic on TCP 1723 or GRE traffic to unexpected hosts;
- a legacy VPN client connecting with a pre-shared key in aggressive mode.

---

## 5. Attack Surface, Prerequisites, and Impact

Prerequisites for exploiting these protocols are modest: reach to the service and, for most of them, a capture point on the path. No user interaction is required for passive sniffing, and no password cracking is needed for cleartext protocols.

Root cause is a design that treats the network as trustworthy or relies on cryptography that has been broken. The protocol itself provides no confidentiality, no server authentication, or no resistant key exchange.

Impact ranges from credential loss to full device compromise:

- Telnet or FTP credentials can grant administrative access to a router or server.
- A writable SNMP community string can change device configuration.
- A Basic credential can unlock web applications and, if reused, other systems.
- A weak VPN pre-shared key can allow an attacker to join the private network.

---

## 6. Detection

### 6.1 Wireshark display filters

```text
tcp.port == 23
tcp.port == 21 && ftp.request.command == "PASS"
snmp.version == 0 || snmp.version == 1
http.authorization contains "Basic"
tcp.port == 1723 || ip.proto == 47
```

Each filter maps to one protocol weakness. `snmp.version` values 0 and 1 correspond to SNMPv1 and SNMPv2c. The last filter shows PPTP control and GRE traffic.

### 6.2 TShark inventory

```bash
# Purpose: count packets by protocol in a lab capture to find legacy services.
tshark -r lab-capture.pcapng -q -z io,phs
```

The protocol hierarchy statistics tree shows which protocols are present. It requires only read access to your capture. Use it as a quick inventory before writing targeted filters.

### 6.3 Zeek

Zeek produces `ftp.log`, `http.log`, and `snmp.log` for these protocols and records the `notice.log` for policy violations. A script that raises a notice for a plain FTP password command can follow the established pattern of hooking the protocol event and calling `NOTICE`. Verify the exact event signature against Zeek 6.x documentation before deployment; the analyser API differs between protocols.

### 6.4 Suricata

```suricata
alert tcp any any -> $HOME_NET 21 (msg:"LAB Cleartext FTP password command"; flow:established,to_server; content:"PASS "; depth:5; nocase; sid:1001101; rev:1;)
alert udp any any -> $HOME_NET 161 (msg:"LAB SNMPv1 or v2c community string"; content:"|30|"; depth:1; sid:1001102; rev:1;)
alert tcp any any -> $HOME_NET 23 (msg:"LAB Telnet session"; flow:to_server; sid:1001103; rev:1;)
```

The SNMP rule is intentionally loose and will need tuning; it is included to show how a version or structure pattern can be expressed. Validate all three with `suricata -T` and a lab PCAP replay. Test signatures before relying on them.

### 6.5 Active inventory

Use an authorized scanner against your own address space to find legacy listeners.

```bash
# Purpose: identify legacy authentication services on lab hosts only.
nmap -sV -p 21,23,80,161,1723 192.168.56.0/24
```

`-sV` probes service versions and `-p` limits the ports. Run this only inside your lab range. Expected output is a table of open ports with service and version details. Errors usually mean a host is offline or a firewall is dropping probes. The security implication is that this is a reconnaissance technique; authorisation is mandatory.

---

## 7. Prevention and Mitigation

| Weak protocol | Replacement | Additional control |
|---|---|---|
| Telnet | SSH with keys | Disable Telnet service, restrict management VLAN |
| FTP | SFTP or FTPS | Disable anonymous access, restrict source addresses |
| SNMPv1/v2c | SNMPv3 authPriv | Change default communities, apply ACLs to SNMP agents |
| HTTP Basic over HTTP | HTTPS with modern auth | HSTS, MFA, no credential logging |
| PPTP | IKEv2/IPsec, WireGuard, OpenVPN | Use certificates, retire pre-shared keys where possible |
| IKEv1 aggressive mode PSK | IKEv2 with certificates | Long random keys, monitor handshake patterns |

General steps:

1. Inventory every service that performs authentication, including embedded devices and management interfaces.
2. Disable weak protocols at the service and at the firewall. Defence in depth means both.
3. Migrate to the replacement protocol and verify that it is actually used, not merely available.
4. Change default credentials and community strings during commissioning.
5. Apply network segmentation so management protocols are reachable only from management networks.
6. Centralise identity and enforce MFA where the replacement protocol allows it. See `11-Identity-and-Access-Management/` (path text).
7. Monitor for reintroduction of weak protocols using the filters and rules in section 6.
8. Document exceptions and compensating controls for devices that cannot be upgraded.

---

## 8. Safe Lab Example

Assumed versions: Ubuntu 24.04, Cisco IOS 15.x in Packet Tracer or GNS3, Windows 11 23H2, Nmap 7.9x, Wireshark 4.x, Suricata 7.x. Network `192.168.56.0/24`.

1. Snapshot all lab VMs and the router configuration.
2. Enable Telnet and a lab FTP service temporarily on a lab host. Confirm from a capture that credentials are visible and record the evidence.
3. Replace Telnet with SSH using key authentication and replace FTP with SFTP. Confirm the capture now shows an encrypted channel.
4. On a lab Cisco router, configure SNMPv2c with a lab community string, capture it, then migrate to SNMPv3 with authentication and privacy. Verify the difference in Wireshark.
5. Run the Nmap command in section 6.5 before and after migration and record the change in the service inventory.
6. Load the Suricata rules, replay both captures, and confirm alerts only for the weak configurations.
7. Clean up: disable legacy services, restore the router configuration, delete captures, and restore snapshots.

> [!warning]+ Access-affecting changes
>
> Disabling Telnet or changing SNMP can lock you out of a device. Keep console access, verify the replacement method works before disabling the old one, and keep a saved configuration for rollback. Never apply these changes to systems outside your lab.

---

## 9. Limitations

- A secure replacement protocol can still be misconfigured; SSH with password authentication and a weak password is still weak.
- Encapsulating a cleartext protocol inside a tunnel helps only while the tunnel is up and correctly authenticated.
- Some embedded devices cannot be upgraded. Segmentation and monitoring are the compensating controls.
- Detection rules based on port numbers miss services running on non-standard ports; protocol-based detection is more robust.
- Legacy VPN deprecation varies by vendor and version; verify current support statements before making a claim about a specific product.

---

## References

- [RFC 854: Telnet Protocol Specification](https://www.rfc-editor.org/rfc/rfc854) — IETF, May 1983. Accessed 2026-11-23.
- [RFC 959: FILE TRANSFER PROTOCOL (FTP)](https://www.rfc-editor.org/rfc/rfc959) — IETF, October 1985. Accessed 2026-11-23.
- [RFC 1157: Simple Network Management Protocol (SNMP)](https://www.rfc-editor.org/rfc/rfc1157) — IETF, May 1990. Accessed 2026-11-23.
- [RFC 1901: Introduction to Community-based SNMPv2](https://www.rfc-editor.org/rfc/rfc1901) — IETF, January 1996. Accessed 2026-11-23.
- [RFC 7617: The 'Basic' HTTP Authentication Scheme](https://www.rfc-editor.org/rfc/rfc7617) — IETF, September 2015. Accessed 2026-11-23.
- [RFC 4251: The Secure Shell (SSH) Protocol Architecture](https://www.rfc-editor.org/rfc/rfc4251) — IETF, January 2006. Accessed 2026-11-23.
- [Nmap Reference Guide](https://nmap.org/book/man.html) — Nmap Project, current. Accessed 2026-11-23.
- [Wireshark Display Filter Reference](https://www.wireshark.org/docs/dfref/) — Wireshark, current. Accessed 2026-11-23.
