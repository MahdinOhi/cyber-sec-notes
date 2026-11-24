---
title: RADIUS on Linux
aliases:
  - Remote Authentication Dial In User Service
  - FreeRADIUS
tags:
  - wireless
  - authentication
  - enterprise
  - linux
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# RADIUS on Linux

> [!info]+ Key idea
>
> RADIUS is the server protocol that verifies credentials for 802.1X and delivers the resulting key to the access point. It is what makes enterprise WiFi possible without a shared network password.

## 1. Fundamentals: what RADIUS does

Remote Authentication Dial In User Service, shortened to RADIUS, is a client-server protocol for authentication, authorization, and accounting. It was originally created for dial-up access but became the standard backend for 802.1X network access control, where it runs on a server rather than on the access point itself. In an enterprise WiFi network, the access point acts as a RADIUS client and forwards authentication requests to a RADIUS server. The server checks the credentials and replies with an accept or reject decision. On success it also delivers the key material needed to secure the session, so the access point can run the four-way handshake without learning the user's password. The 802.1X roles are described in [[802.1X-Linux]].

The protocol separates three functions. Authentication proves who the user or device is. Authorization decides what the user may access. Accounting records what happened, such as connection times and data used. These functions are carried in RADIUS messages with a common packet format. The separation matters because a network can make access decisions and keep logs without the access point knowing user credentials.

Linux has several RADIUS implementations, of which FreeRADIUS is the most widely used. It runs as a daemon with configuration files that define clients, users, and policies. A lab can run FreeRADIUS locally with dummy identities, which makes it possible to study enterprise authentication without touching a production identity system or any real user account.

> [!warning]+ Authorized lab only
>
> Configure RADIUS only for a local lab with dummy users and test certificates. Never connect a practice server to a production identity store and never use real credentials.

## 2. History and adoption

RADIUS was defined in RFC 2865, published in 2000, building on earlier work from the 1990s. It became the default backend for network access because it is simple, widely supported, and extensible through attributes. WiFi adopted it through the 802.11i framework, which used 802.1X for port control and RADIUS for the server side. This combination became WPA-Enterprise and carried forward into WPA2-Enterprise and WPA3-Enterprise.

The protocol has been extended over time. RFC 2866 added accounting, and many vendor-specific attributes were defined for particular equipment. The extensible nature is both a strength and a source of configuration complexity. Two vendors may implement the same attribute differently, which is why interoperability testing matters in enterprise deployments. For a lab, using one implementation on both sides avoids most of these issues.

RADIUS remains relevant because it underpins not only WiFi but also wired access control, VPNs, and other network services, so time spent learning it in a wireless lab pays off across several areas of network security. Understanding it in the wireless context transfers to those areas. The general access control material belongs in `03-Network-Security/Wireless-Security/`.

## 3. Technical internals: packets and attributes

A RADIUS packet has a fixed header followed by a list of attributes. The header contains a code identifying the packet type, an identifier used to match requests and responses, a length, and an authenticator field used for integrity. Attributes carry data such as the user name, the password in protected form, the called station identifier, and the key material returned to the authenticator. Each attribute has a type, a length, and a value.

The main packet types used in network access are Access-Request, Access-Accept, Access-Reject, Access-Challenge, and Accounting-Request. An Access-Request carries the credentials. An Access-Accept grants access and may carry key material. An Access-Reject denies access. An Access-Challenge requests another round of the exchange, which is how multi-round EAP methods work. Accounting-Request records session information.

```mermaid
flowchart TD
    C["Supplicant client"] -->|EAPOL| AP["Access point authenticator"]
    AP -->|Access-Request| R["RADIUS server"]
    R -->|Challenge or Accept or Reject| AP
    AP -->|EAPOL| C
    R -->|Key material in Accept| AP
```

The diagram shows the request and response flow. The access point translates between EAPOL on the wireless side and RADIUS on the server side. The server may issue several challenges before a decision, which is normal for methods such as EAP-TLS.

### 3.1 Shared secret and packet protection

The access point and RADIUS server share a secret configured on both. It is used to authenticate packets and to protect certain attributes, notably the user password. It is not used to encrypt the entire packet, so other attributes are visible to an observer with access to the network path. For this reason the management network carrying RADIUS traffic should be isolated from users. IPsec or TLS-based alternatives exist for protecting the full exchange, but classic RADIUS relies on the shared secret for packet integrity.

### 3.2 Key material delivery

On an Access-Accept, the server can include the master key derived by the EAP method. The access point uses it in the four-way handshake with the client, described in [[PMK]] and [[Four-Way-Handshake]]. This delivery is why the access point can establish session keys without knowing the user's password. Protecting the RADIUS path is therefore part of protecting the wireless keys.

### 3.3 Accounting

Accounting records record the start and end of sessions and can include the user identity, the access point, and traffic counts. These records are valuable for auditing and for investigating incidents. A lab server can write accounting records to a local file, letting you see the format without touching a production system. Treat log files as sensitive because they contain identities and timestamps.

## 4. Practical: a local FreeRADIUS lab

The following steps outline a minimal lab server on Ubuntu 24.04. Use dummy identities only and keep the server on an isolated network.

```bash
# Install FreeRADIUS
sudo apt update
sudo apt install -y freeradius

# Run the server in debug mode in the foreground for learning
sudo freeradius -X
```

Debug mode prints each request and response, which is the best way to learn the protocol. The server listens on UDP ports 1812 for authentication and 1813 for accounting by default. Older deployments used ports 1645 and 1646, which are sometimes still referenced.

A minimal test user can be added to the users file. In a real deployment you would use a database or directory service instead.

```text
# /etc/freeradius/3.0/users - lab only, dummy identity
labuser Cleartext-Password := "DummyLabPassword"
```

The access point must be configured as a client with the same shared secret. The lab access point uses the server address, port, and secret in its 802.1X settings. See [[Access-Points-Linux]] for the access point side.

```bash
# Test the server locally with a generated request
radtest labuser DummyLabPassword 127.0.0.1 0 testing123
```

The `radtest` tool sends an Access-Request and prints the response. The final value is the shared secret. Expected output is an Access-Accept when the credentials and secret are correct. The exact text depends on the version and is not reproduced here; record the output you actually see. Common errors include a mismatched secret, a firewall blocking UDP 1812, and a user entry in the wrong file.

> [!tip]+ Debug mode is your friend
>
> Running `freeradius -X` while a client associates shows the full exchange, including which attributes were received and why a decision was made. It is the fastest way to understand both the protocol and your configuration.

## 5. Security analysis: server as a trust anchor

The RADIUS server is a trust anchor for the network. It holds credentials or connects to a system that does, and it issues the key material for sessions. Compromise of the server can expose all users and allow an attacker to authorize devices. It must therefore be hardened like any authentication server: minimal services, restricted management access, current patches, and careful handling of logs. In a lab these practices should still be followed, even with dummy data.

The shared secret is a single point of protection for packet integrity between the access point and server. A weak secret can be guessed from captured packets, which would let an attacker forge responses. Use a long random secret and protect the network path. In an enterprise, RADIUS traffic should be carried on a dedicated management network or protected by a secure transport. These are infrastructure controls that sit above the radio protocol.

Another risk is configuration drift. A server that accepts any client, or that permits a weak EAP method, undermines the whole network. An audit should review the client list, the permitted methods, and the user database. In a lab, explicitly deny unknown clients and document every allowed method. The defense programme is in [[Wireless-Defense-Linux]].

Detection of RADIUS problems includes monitoring for repeated Access-Reject messages, which may indicate password guessing, and for requests from unexpected access points. A monitoring system can parse RADIUS logs and alert on patterns. The wireless side of monitoring is described in [[Wireless-Monitoring]].

## 6. Advanced: accounting and integration

Accounting data supports both operations and security. By correlating session records with wireless captures, an investigator can tie a device to a time and location. This is useful in incident response, where knowing which access point a client used matters. A lab can generate accounting records and export them as structured data for practice analysis. Keep the records local and use dummy identities.

Enterprise integration usually connects RADIUS to a directory or identity provider. This centralises account management and allows group-based authorization, such as giving guests a different network segment. The integration is a policy decision with security consequences, because a compromised identity can reach whatever the policy allows. The lab should not be connected to a real identity provider under any circumstances.

For automation, a script can start the server in debug mode, run a test with `radtest`, and parse the result into a pass or fail status. This is a useful regression check when changing configuration. Use dummy credentials and keep them in a local file with restricted permissions. Validate the output before treating a test as passed, because tool output varies between versions.

Load and redundancy matter in production. An enterprise may run several RADIUS servers behind a virtual address, with shared databases and failover. The access point is configured with primary and secondary servers. This is beyond a single lab server but worth understanding when reading an enterprise design. It also explains why a network can keep working if one server fails, and why logs may be split across systems.

## 7. Reading RADIUS with packet tools

Because classic RADIUS uses UDP on a dedicated port, it can be captured and decoded with Wireshark or tshark. This is useful in a lab because it shows exactly which attributes are exchanged and what the server decided. Place the capture interface on the management path between the access point and the server, which in a lab can be a small isolated network segment. Never capture authentication traffic for systems you do not own.

```bash
# Capture RADIUS authentication and accounting traffic on the lab segment
sudo tcpdump -i eth1 -s 0 -w radius_lab.pcap 'udp port 1812 or udp port 1813'
```

The filter selects the standard authentication and accounting ports. The `-s 0` option captures full packets, and `-w` writes to a file. Run this while a client associates so the request and response are recorded.

```bash
# List RADIUS packet codes and identifiers from the capture
tshark -r radius_lab.pcap -Y 'radius' \
  -T fields -e frame.number -e radius.code -e radius.identifier
```

The packet code identifies Access-Request, Access-Accept, Access-Reject, and the other types. The identifier matches a response to its request. Following the sequence shows the multi-round nature of an EAP exchange: several Access-Request and Access-Challenge pairs followed by a final Accept. Understanding the sequence turns a debugging exercise into a clear protocol lesson.

```bash
# Show selected attributes from Accept packets
tshark -r radius_lab.pcap -Y 'radius.code == 2' \
  -T fields -e radius.attr.user_name -e radius.attr.ms_mppe_recv_key
```

The exact field names depend on the Wireshark version and which dictionary attributes are loaded, so confirm them against the official dissector reference. The key attribute is what the access point uses for the four-way handshake, described in [[PMK]]. Seeing it in the clear in a lab capture is a strong motivation for isolating the RADIUS path and protecting it in production. Record only what your tools actually display.

## 8. Worked lab scenario

Start FreeRADIUS in debug mode on a local machine with a dummy user and a long shared secret. Configure a lab access point as a RADIUS client and set WPA2-Enterprise on the wireless network. Connect a test client with wpa_supplicant using a dummy identity and a configuration that validates the server certificate. Watch the debug output as the client associates: you should see an Access-Request, challenges, and a final Access-Accept. Capture the wireless exchange at the same time and identify the EAP frames followed by the four-way handshake. Then try a wrong password and observe the Access-Reject. Finally, capture the RADIUS traffic on the management segment and identify the packet codes. Record each observation with the commands used and never invent output. All credentials must be dummy values, and the server must stay isolated from any real identity system.

## 9. Common mistakes

A common mistake is assuming RADIUS encrypts the whole packet. It protects the password attribute and authenticates packets, but other attributes are readable on the path.

Another mistake is reusing a simple shared secret across many access points. Each pair should use a strong, distinct secret where possible.

A third mistake is connecting a lab server to a real directory. Use dummy identities exclusively so that no real credentials are exposed.

A fourth mistake is placing RADIUS traffic on the same network segment as ordinary users. The packet attributes are not fully encrypted, so an observer on that segment can learn identities and may see key material. Isolate the management path in the lab as well, even though the data is fake, because the habit carries into production.

A fifth mistake is treating Access-Accept as proof that encryption will work. The accept authorizes the port and delivers the master key, but the four-way handshake must still succeed. If a client fails after an accept, check the handshake rather than the RADIUS decision.

## References

- RFC 2865, "Remote Authentication Dial In User Service (RADIUS)" — C. Rigney et al., IETF, 2000. https://www.rfc-editor.org/rfc/rfc2865. Accessed 2026-11-25.
- RFC 2866, "RADIUS Accounting" — C. Rigney et al., IETF, 2000. https://www.rfc-editor.org/rfc/rfc2866. Accessed 2026-11-25.
- FreeRADIUS Documentation — FreeRADIUS project, 3.x. https://freeradius.org/documentation/. Accessed 2026-11-25.
- IEEE Standard for Local and Metropolitan Area Networks, "Port-Based Network Access Control," IEEE 802.1X-2020. https://standards.ieee.org/ieee/802.1X/6795/. Accessed 2026-11-25.
- `radtest(1)` man page — FreeRADIUS project, 3.x. https://networkradius.com/doc/FreeRADIUS/manpages/man1/radtest.html. Accessed 2026-11-25.
- Ubuntu Server Documentation, "FreeRADIUS" — Canonical, 24.04. https://documentation.ubuntu.com/server/. Accessed 2026-11-25.
