---
title: Password Sniffing
aliases:
  - Cleartext Credential Capture
  - Network Password Eavesdropping
tags:
  - network-security
  - credential-attacks
  - sniffing
  - detection
type: attack-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Password Sniffing

> [!info]+ Key idea
>
> Password sniffing is the capture of a password while it travels across a network in a form the observer can read. It works when an application sends a credential in cleartext or in a trivially reversible encoding, and when the attacker can place a capture point on the path between the client and the server. Encryption of the transport, not password complexity, is the control that stops it.

> [!note]+ Prerequisites
>
> Read [[TCP]], [[IP]], [[ARP]], [[DNS]], [[HTTP]], [[FTP]], and [[TLS]] first. You should understand what a port, a socket, a frame, and a packet capture are. This note stays inside an isolated lab; see `03-Network-Security/Practical-Labs/` for the hands-on version. Identity and access management concepts belong in `11-Identity-and-Access-Management/` (planned, not yet written), so they are referenced here as path text only.

---

## 1. What Password Sniffing Means

Password sniffing, also called credential eavesdropping or passive credential capture, is the act of observing network traffic and extracting authentication secrets from it. The word "sniffing" comes from packet sniffing: putting a network interface into promiscuous mode so it accepts every frame it sees, not only frames addressed to it.

The important idea is that the attacker does not need to break cryptography in most cases. If the protocol sends the password as readable bytes, the attacker simply reads them. This is why password sniffing is usually classified as a design failure of the protocol or its configuration, not as a failure of the user's password length.

Sniffing can be passive or active.

- Passive sniffing means the attacker only listens. On a modern switched network a passive listener normally sees only its own traffic and broadcast frames, so passive sniffing is limited unless the attacker is on a hub, a mirror port, or a wireless network with a shared medium.
- Active sniffing means the attacker changes the path so traffic passes through them, for example by ARP spoofing, by running a rogue access point, or by changing a routing or DNS entry. This converts a switched network into something closer to a shared medium. Active techniques are covered in `[[ARP-Spoofing]]`, `[[DNS-Spoofing]]`, and `[[Man-in-the-Middle-Attacks]]`.

A useful distinction: sniffing collects credentials that are already being sent. Guessing and cracking, covered in `[[Password-Guessing]]`, `[[Brute-Force-Attacks]]`, and `[[Dictionary-Attacks]]`, create new authentication attempts offline or online. Sniffing is usually the first step in a chain: capture, then replay (see `[[Credential-Replay]]`), then move laterally (see `[[Lateral-Movement]]`).

---

## 2. Where Passwords Appear on the Wire

Authentication secrets can appear at several distinct places in a network conversation.

- In an application payload, for example the body of an HTTP POST request to a login form.
- In a protocol header or command, for example the `USER` and `PASS` commands of [[FTP]], or the `Authorization` header of [[HTTP]].
- In a protocol data field, for example the SNMP community string in an SNMPv1 packet.
- Inside a challenge-response exchange, where the password itself is not sent but a value derived from it is. NTLM and Kerberos work this way. Derived values are replayable even when they cannot be read as plain text, which is why `[[NTLM-Relay-Fundamentals]]` and `[[Credential-Replay]]` matter.
- Inside an encrypted tunnel. If the transport is properly protected with [[TLS]] or [[SSH]], a passive observer sees ciphertext, not the credential.

The layer at which the secret appears determines which observation point works. An application payload requires reassembling a TCP stream. A protocol field can be read from a single packet. An encrypted tunnel defeats both unless the attacker is an endpoint of the tunnel.

> [!important]+ Authentication protocols matter here
>
> The role of an authentication protocol is to prove identity across an untrusted network. A protocol that sends a reusable secret in the clear fails that role completely, because anyone who observes the exchange can later pretend to be the user. The identity controls that would compensate for this — centralised identity, strong authenticators, short-lived credentials, and account lockout — live in `11-Identity-and-Access-Management/` (path text; domain currently empty).

---

## 3. Cleartext and Weakly Protected Protocols

The table below lists protocols commonly encountered in labs and legacy networks. "Recoverable" means an observer can obtain the credential without attacking a cipher.

| Protocol | Default port | Layer | Credential carrier | Recoverable by sniffing |
|---|---|---|---|---|
| Telnet (RFC 854) | TCP 23 | Application | Login prompts and echoed characters | Yes, fully cleartext |
| FTP (RFC 959) | TCP 21 (control), 20 (data) | Application | `USER` / `PASS` commands | Yes, fully cleartext |
| HTTP Basic (RFC 7617) | TCP 80 | Application | `Authorization: Basic` header | Yes; Base64 is an encoding, not encryption |
| HTTP form login | TCP 80 | Application | POST body fields | Yes unless TLS is used |
| SNMPv1 / v2c (RFC 1157, RFC 1901) | UDP 161 | Application | Community string in the packet | Yes; the community string acts as a shared password |
| POP3 / IMAP without TLS | TCP 110 / 143 | Application | `USER` / `PASS` or `LOGIN` | Yes |
| SMTP AUTH without STARTTLS | TCP 25 / 587 | Application | AUTH payload | Often yes, depending on mechanism |
| NTLM (MS-NLMP) | TCP 445, 139, 80 | Application | Challenge-response fields | No plain password, but the response is replayable |
| Kerberos (RFC 4120) | UDP/TCP 88 | Application | Encrypted tickets and authenticators | No plain password; tickets can be stolen and reused |
| HTTPS, SSH, FTPS, SNMPv3 | 443, 22, 990, 161 | Application | Encrypted channel | No, assuming correct configuration |

A detail worth emphasising: HTTP Basic uses Base64. Base64 maps bytes to printable characters so binary data can travel in a text header. It has no key. Anyone who sees the header can decode it with a one-line command. Treating Base64 as protection is a common misconception.

```bash
# Purpose: decode an illustrative Basic credential captured in a lab.
# This is a demonstration of why Base64 is not encryption; use only with your own lab value.
printf 'bGFidXNlcjpMYWItT25seS1QYXNzd29yZC0xMjM=\n' | base64 --decode
# Example output (illustrative): labuser:Lab-Only-Password-123
```

The command reads the encoded string from standard input and prints the original bytes. `base64 --decode` reverses the encoding; it needs no key and no privileges. On Windows PowerShell the equivalent is `[Text.Encoding]::UTF8.GetString([Convert]::FromBase64String('...'))`.

---

## 4. Packet and Message Structure

To know what to look for, you must know the shape of the message. Below are simplified structures based on the cited specifications. These are the fields a Sniffer examines; no fields are invented here.

### 4.1 FTP control command

FTP uses a separate control connection on TCP port 21. Commands are plain ASCII lines terminated by carriage return and line feed.

```text
USER labuser\r\n
PASS Lab-Only-Password-123\r\n
```

The first line declares the username, the second supplies the password. Because the control connection is a normal TCP stream, Wireshark can display both lines with "Follow TCP Stream".

### 4.2 HTTP Basic request

```text
GET /login HTTP/1.1
Host: lab-server.lab.local
Authorization: Basic bGFidXNlcjpMYWItT25seS1QYXNzd29yZC0xMjM=
User-Agent: lab-client/1.0
```

The `Authorization` header contains the scheme (`Basic`) and the Base64-encoded `username:password` pair. It is sent on every request for the protected realm, not only once.

### 4.3 SNMPv1 message

An SNMPv1 message, per RFC 1157, contains a version field, a community string, and a protocol data unit.

| Field | Meaning | Sniffing relevance |
|---|---|---|
| Version | SNMP version, 0 for v1 | Identifies the protocol variant |
| Community | Octet string acting as a shared secret | Readable in the packet; often `public` or `private` |
| PDU type | GetRequest, GetNextRequest, GetResponse, SetRequest, Trap | A captured SetRequest can reveal write access |
| Request ID | Matches request to response | Useful for pairing packets |
| Variable bindings | Object identifiers and values | May expose device configuration |

SNMPv2c (RFC 1901) keeps the community-string model. SNMPv3 (RFC 3410 and related RFCs) replaces it with usernames and authenticated, encrypted security levels.

### 4.4 NTLM challenge-response

NTLM does not place the password on the wire. The client sends an NTLM Negotiate message, the server replies with a challenge, and the client returns a response computed from the challenge and a password-derived key. An observer cannot read the password but can record all three messages. This is the foundation of relay and replay attacks discussed in `[[NTLM-Relay-Fundamentals]]` and `[[Credential-Replay]]`.

---

## 5. How the Attacker Gets a View of the Traffic

A capture point must exist before bytes can be collected. In a lab there are four common ways to create one.

1. Promiscuous mode on a shared segment. A hub repeats every frame to every port, and older wireless networks share a radio medium. A network interface in promiscuous mode passes all frames to the operating system. This is largely historical on wired networks because switches are standard.
2. A SPAN or mirror port on a switch. An administrator configures the switch to copy frames from one port to another. This is a legitimate monitoring feature and is safe in a lab.
3. ARP spoofing. The attacker sends forged address resolution protocol replies so that the victim associates the attacker's MAC address with the gateway's IP address. Traffic then flows through the attacker. See `[[ARP-Spoofing]]`. This is active and will interrupt connectivity if done incorrectly.
4. A hostile or misconfigured network service. A rogue access point, a proxy, or a compromised host can see credentials that pass through it. See `[[Rogue-DHCP-Server]]` and `[[Credential-Interception]]`.

The following sequence shows an on-path capture in an isolated lab. It uses ARP spoofing to move the traffic, then a capture tool to read it.

```mermaid
sequenceDiagram
    participant C as "Lab client 192.168.56.10"
    participant A as "Attacker VM 192.168.56.20"
    participant S as "Lab server 192.168.56.30"
    Note over A: Enable IP forwarding
    A->>C: Forged ARP reply: gateway IP is at attacker MAC
    A->>S: Forged ARP reply: client IP is at attacker MAC
    C->>A: FTP USER command, destined for server
    A->>S: Forward frame to real server
    S->>A: FTP password prompt
    A->>C: Forward prompt to client
    C->>A: FTP PASS command with lab credential
    Note over A: Capture tool reads PASS from forwarded stream
    A->>S: Forward PASS command
    S->>A: Login accepted
    A->>C: Forward result
```

The attacker forwards traffic to avoid breaking the connection. If forwarding is disabled, the client loses connectivity, which is both noisy and detectable. The forwarding step is why this is an on-path attack rather than a simple denial of service.

---

## 6. Normal and Abnormal Behaviour

Normal behaviour on a modern network is that authentication secrets are inside an encrypted channel. A login to a web application uses [[HTTPS]]; remote administration uses [[SSH]]; network devices are managed with SNMPv3 or SSH. A capture of ordinary traffic should therefore contain TLS handshake records and encrypted application data, not readable `PASS` commands.

Abnormal behaviour includes any of the following.

- A TCP stream containing `USER` and `PASS` in readable ASCII on port 21, 23, 110, or 143.
- An HTTP `Authorization: Basic` header on port 80 rather than inside TLS.
- SNMP community strings other than the expected value, or SetRequest packets from an unexpected source.
- A host whose ARP table maps the gateway IP to a MAC address that does not belong to the router.
- A sudden increase in traffic between two workstation addresses that normally do not communicate.

The abnormal conditions fall into two groups: the protocol itself is weak, or the path has been redirected. Good detection looks for both, because fixing one without the other leaves the other exploitable.

---

## 7. Attack Mechanism, Prerequisites, and Root Cause

Prerequisites for successful password sniffing are:

- a credential transmitted in cleartext or reversible encoding, or a reusable challenge-response value;
- a capture point on the path, or the ability to create one;
- enough time for the target authentication to occur.

The root cause is a mismatch between the sensitivity of the data and the protection of the channel. A password is a bearer credential: whoever holds it can use it. Sending a bearer credential over a channel without confidentiality and integrity protection hands the credential to every observer.

A second root cause is trust in the local network. Older protocols were designed when networks were physically controlled and switches were rare. They assumed that only authorised people could see the cable. That assumption does not hold in a modern enterprise, a shared office, a wireless network, or a cloud environment.

---

## 8. Impact

The direct impact is loss of the credential. The consequences follow from where that credential is valid.

- A service account password may grant access to a single application.
- A domain user password may grant access to email, file shares, and remote desktop.
- An administrative password may grant control of a server or a network device.
- A reused password may unlock unrelated systems, because users frequently reuse credentials across services.

Replay is often more important than decoding. An NTLM response captured from one session can be relayed to a different server, as explained in `[[NTLM-Relay-Fundamentals]]`. A Kerberos ticket can be stolen and used until it expires, as explained in `[[Kerberos-Attack-Fundamentals]]`. The victim's password never needs to be cracked for those attacks to work.

---

## 9. Detection

Detection has two targets: the weak protocol on the wire, and the path redirection that enables the capture.

### 9.1 Wireshark display filters

```text
ftp.request.command == "PASS"
http.authorization
snmp
tcp.port == 23 || tcp.port == 110 || tcp.port == 143
arp.duplicate-address-detected
```

Each filter selects a specific evidence type.

- `ftp.request.command == "PASS"` shows FTP password commands with their arguments.
- `http.authorization` shows HTTP Authorization headers, including Basic credentials.
- `snmp` shows SNMP packets, where the community string is visible in the protocol tree.
- The port filter highlights legacy cleartext services that should not be present.
- `arp.duplicate-address-detected` is Wireshark's built-in indicator for an IP address claimed by more than one MAC address, a strong sign of ARP spoofing.

### 9.2 TShark extraction from a prepared capture

```bash
# Purpose: list FTP PASS commands from a lab PCAP without opening the GUI.
tshark -r lab-capture.pcapng -Y 'ftp.request.command == "PASS"' \
  -T fields -e frame.number -e ip.src -e ip.dst -e ftp.request.arg
```

`-r` reads the capture file, `-Y` applies a display filter, `-T fields` selects a field-only output, and `-e` names each field. No special privileges are needed to read a file you own. Expected output is one line per captured password command, labelled as lab data. Running this against third-party traffic would be illegal; use only your own capture or a prepared teaching PCAP.

### 9.3 Zeek

Zeek produces high-level logs rather than raw packets. Useful sources are `ftp.log` for FTP commands, `http.log` for headers, and `notice.log` for anomalies. A simple Zeek script that notices a Basic authorization header can be written as follows.

```zeek
@load base/protocols/http

event http_header(c: connection, is_orig: bool, name: string, value: string)
{
    if ( is_orig && to_lower(name) == "authorization" &&
         /^Basic[[:space:]]/ == value )
    {
        NOTICE([$note=Notice::ACTION_NOTE,
                $msg=fmt("Cleartext HTTP Basic credential from %s to %s",
                         c$id$orig_h, c$id$resp_h),
                $conn=c]);
    }
}
```

The event fires for every HTTP header. The condition requires the header to come from the originator, to be named `authorization`, and to begin with `Basic`. The notice records both endpoints. In a lab you would generate one request and confirm a single notice; a real deployment would forward notices to a log collector and alert on any occurrence.

### 9.4 Suricata

```suricata
alert http any any -> $HOME_NET any (msg:"LAB Cleartext HTTP Basic authorization"; flow:established,to_server; http.header; content:"Authorization|3A| Basic"; nocase; reference:url,www.rfc-editor.org/rfc/rfc7617; sid:1000101; rev:1;)

alert tcp any any -> $HOME_NET 21 (msg:"LAB FTP plaintext password command"; flow:established,to_server; content:"PASS "; depth:5; nocase; sid:1000102; rev:1;)
```

The first rule inspects HTTP headers on traffic toward the protected network and matches the literal header prefix. `flow:established,to_server` limits inspection to client-to-server traffic in an established session, reducing false positives. The second rule matches the FTP `PASS` command in the first five bytes of a payload. Both use lab-only signature identifiers in the 1000000 range. Test them against your own capture with `suricata -r lab-capture.pcapng -S local.rules` before enabling them on a live sensor.

### 9.5 Detecting the on-path position

Protocol detection alone does not reveal an attacker who is redirecting traffic. Add these checks:

- Compare the gateway IP to the observed MAC address on each segment. A mismatch is a strong indicator.
- Log ARP announcements and alert when one MAC claims many IPs or one IP is claimed by many MACs.
- Monitor for a host that sends an unusual number of gratuitous ARP replies.
- On wireless, monitor for duplicate BSSIDs and rogue access points using a wireless IDS.

---

## 10. Prevention and Mitigation

Prevention removes the cleartext protocol; mitigation limits the damage when a credential is exposed.

1. Encrypt every authentication channel. Use [[HTTPS]] instead of HTTP, SSH or SFTP instead of Telnet and FTP, SNMPv3 instead of SNMPv1 or v2c, and implicit TLS for mail protocols. See `[[Secure-Web-Transport]]` and `[[SNMPv3]]` in the planned `03-Network-Defenses/` module.
2. Disable legacy services. Remove Telnet and cleartext FTP from lab images; if FTP is required, use FTPS and document the difference between explicit and implicit TLS.
3. Protect the local network. Enable Dynamic ARP Inspection and DHCP snooping on switches, use 802.1X where possible, and segment sensitive systems so a sniffer on one segment cannot see another.
4. Prefer challenge-response or public-key authentication over reusable passwords where practical. [[SSH]] key authentication, certificate-based authentication, and Kerberos all reduce the value of a captured value.
5. Add multi-factor authentication. A stolen password alone is then insufficient. See `11-Identity-and-Access-Management/` (path text).
6. Rotate any credential suspected of exposure and review where it was reused.
7. Use credential protection features such as Windows Credential Guard and restricted admin groups on Windows systems. Microsoft documents these under credential protection in Microsoft Learn.

> [!warning]+ Scope of the lab exercise
>
> Capture only traffic you generate between your own VMs, or use a prepared PCAP. Never enable promiscuous capture on a network that carries other people's traffic, never run ARP spoofing outside the isolated lab, and never record real credentials. Active redirection can interrupt connectivity; take a VM snapshot first and keep a rollback plan (restore the ARP tables or reboot the lab VM).

---

## 11. Limitations and Common Misconceptions

- Sniffing encrypted traffic does not reveal the password. Modern TLS with correct certificate validation defeats this attack. SSL stripping is a separate, active technique, discussed in `[[Credential-Interception]]`.
- A strong password does not help if it is sent in cleartext. Length and complexity address guessing, not interception.
- Hashing a password does not make it safe to send in the clear if the hash is used directly as the credential, as with NTLM. This is the basis of pass-the-hash.
- Switches limit passive sniffing but do not stop active redirection. A switched network is not a security boundary.
- A capture tool is not inherently offensive. The same tools are used for troubleshooting and incident response; the difference is authorisation and scope.

---

## 12. Safe Lab Example

Assumed versions: Ubuntu 24.04 for the capture VM and the client, Windows Server 2022 for the lab FTP server, Wireshark 4.x and TShark 4.x. Use the private range `192.168.56.0/24` on a host-only virtual network. Dummy credential: `labuser` / `Lab-Only-Password-123`.

1. Take snapshots of all three VMs.
2. Confirm host-only networking and confirm no bridge to a production network.
3. Start a plain FTP service on the lab server and connect from the client using the dummy account.
4. Capture on the client interface with `sudo tcpdump -i eth0 -w ftp-lab.pcapng tcp port 21`, then reproduce the login.
5. Stop the capture and inspect it with the TShark command in section 9.2.
6. Record the evidence: the `USER` line, the `PASS` line, and the source and destination addresses.
7. Enable the Suricata rule from section 9.4 and replay the capture to confirm an alert.
8. Roll back by removing the FTP service, restoring snapshots, and deleting the capture file when the report is written.

This demonstrates the whole learning loop: weak protocol, observable packet, detection signature, and configuration change that removes the exposure.

---

## References

- [RFC 854: Telnet Protocol Specification](https://www.rfc-editor.org/rfc/rfc854) — IETF, May 1983. Accessed 2026-11-23.
- [RFC 959: FILE TRANSFER PROTOCOL (FTP)](https://www.rfc-editor.org/rfc/rfc959) — IETF, October 1985. Accessed 2026-11-23.
- [RFC 7617: The 'Basic' HTTP Authentication Scheme](https://www.rfc-editor.org/rfc/rfc7617) — IETF, September 2015. Accessed 2026-11-23.
- [RFC 1157: Simple Network Management Protocol (SNMP)](https://www.rfc-editor.org/rfc/rfc1157) — IETF, May 1990. Accessed 2026-11-23.
- [RFC 4120: The Kerberos Network Authentication Service (V5)](https://www.rfc-editor.org/rfc/rfc4120) — IETF, July 2005. Accessed 2026-11-23.
- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark, current. Accessed 2026-11-23.
- [TShark manual page](https://www.wireshark.org/docs/man-pages/tshark.html) — Wireshark, current. Accessed 2026-11-23.
- [Zeek Documentation](https://docs.zeek.org/en/master/) — Zeek, current. Accessed 2026-11-23.
