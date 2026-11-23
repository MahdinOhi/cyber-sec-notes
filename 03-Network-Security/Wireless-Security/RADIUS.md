---
title: RADIUS
aliases:
  - Remote Authentication Dial In User Service
  - RADIUS Protocol Mechanics
  - AAA Protocol for Wi-Fi
tags:
  - wireless-security
  - protocol
  - radius
  - aaa
  - authentication
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# RADIUS

> [!info]+ Key idea
>
> RADIUS is the protocol that carries authentication, authorisation, and accounting between a network device and a central server. In enterprise Wi-Fi the AP is a RADIUS client, the server validates the user or device, and the Access-Accept can carry the VLAN and policy that decide what the client may reach.

> [!note]+ Where this note fits
>
> This note explains the protocol: packet format, attribute structure, message flow, the shared secret, accounting, RadSec, and scaling. [[RADIUS-Configuration]] gives server-side configuration procedures, [[EAP]] explains the payload carried in EAP-Message attributes, and [[Enterprise-Wi-Fi-Authentication]] shows the whole transaction.

## Background and purpose

RADIUS was originally specified in RFC 2138 and updated by RFC 2865 in 2000, with accounting in RFC 2866. RFC 3579 adds EAP support, RFC 2868 defines tunnel attributes used for VLAN assignment, and RFC 6614 defines RADIUS over TLS (RadSec).

The protocol follows a client-server model. The client is a Network Access Server (NAS), which in Wi-Fi is the AP or wireless controller. The server holds user or device policy and returns a decision. A RADIUS server can also act as a proxy, forwarding requests to another server, which is how roaming between organisations is implemented.

RADIUS runs over UDP. Authentication uses destination port 1812 and accounting port 1813; older deployments used 1645 and 1646, which conflicted with other services. RFC 2865 explains the choice of UDP: authentication is a short transaction where failing over quickly to a secondary server matters more than TCP's reliable delivery, and the protocol already implements its own retransmission and duplicate detection.

## RADIUS packet format

All RADIUS packets share a fixed 20-octet header followed by attributes:

| Field | Size | Meaning |
|---|---|---|
| Code | 1 octet | Packet type, for example Access-Request |
| Identifier | 1 octet | Matches responses to requests and helps detect duplicates |
| Length | 2 octets | Total packet length including header and attributes; 20 to 4096 |
| Authenticator | 16 octets | Random Request Authenticator or computed Response Authenticator |
| Attributes | Variable | Type-Length-Value triplets carrying data and policy |

The packet codes defined in RFC 2865 and RFC 2866 are:

| Code | Name | Direction | Role |
|---|---|---|---|
| 1 | Access-Request | Client to server | Carries identity and authentication data |
| 2 | Access-Accept | Server to client | Grants access and may carry policy attributes |
| 3 | Access-Reject | Server to client | Denies access |
| 4 | Accounting-Request | Client to server | Reports session events and usage |
| 5 | Accounting-Response | Server to client | Acknowledges an accounting record |
| 11 | Access-Challenge | Server to client | Requests another round of authentication data |

Each attribute is a TLV (Type-Length-Value) structure: one octet of Type, one octet of Length (including both header octets), and up to 253 octets of Value. This extensibility is why RADIUS has accumulated hundreds of attributes and vendor-specific extensions without changing the base packet format.

Common attributes relevant to Wi-Fi are:

| Type | Attribute | Typical use |
|---|---|---|
| 1 | User-Name | Identity being authenticated |
| 2 | User-Password | Password hidden with the shared secret |
| 3 | CHAP-Password | CHAP response |
| 4 | NAS-IP-Address | Source identity of the AP |
| 5 | NAS-Port | Logical port or radio identifier |
| 11 | Filter-Id | Name of a filter or role to apply |
| 18 | Reply-Message | Human-readable text |
| 24 | State | Opaque value echoed across challenges |
| 25 | Class | Opaque value echoed in accounting |
| 26 | Vendor-Specific | Vendor attribute encapsulated with an enterprise number |
| 30 | Called-Station-Id | AP radio MAC, often with SSID |
| 31 | Calling-Station-Id | Client MAC address |
| 32 | NAS-Identifier | AP name used for policy and logging |
| 33 | Proxy-State | Preserved by proxies across hops |
| 61 | NAS-Port-Type | Type of port, for example wireless IEEE 802.11 |
| 79 | EAP-Message | Encapsulated EAP packet (RFC 3579) |
| 80 | Message-Authenticator | HMAC-MD5 integrity check (RFC 3579) |
| 87 | Tunnel-Type | Tunnel attribute type, normally VLAN (RFC 2868) |
| 88 | Tunnel-Medium-Type | Tunnel medium, normally IEEE-802 (RFC 2868) |
| 89 | Tunnel-Private-Group-ID | VLAN identifier as a string (RFC 2868) |

## Authentication flow

```mermaid
sequenceDiagram
    participant C as Client supplicant
    participant A as AP authenticator NAS
    participant R as RADIUS server
    C->>A: EAPOL-Response Identity
    A->>R: Access-Request User-Name, EAP-Message, Message-Authenticator
    R->>A: Access-Challenge State, EAP-Message with next EAP-Request
    A->>C: EAP-Request
    C->>A: EAPOL-Response
    A->>R: Access-Request same State, new EAP-Message
    R->>A: Access-Accept EAP-Success, MSK, VLAN attributes
    A->>C: EAP-Success then 4-way handshake
    A->>R: Accounting-Request Start
    R->>A: Accounting-Response
    Note over A: Session active
    A->>R: Accounting-Request Interim-Update, then Stop
    R->>A: Accounting-Response
```

Reading the diagram: each EAP round trip from the client becomes an Access-Request and Access-Challenge pair between AP and server. The State attribute links the rounds. The server's final Access-Accept carries EAP-Success, the keying material (MSK in a Vendor-Specific or key attribute), and authorisation attributes such as the VLAN. Accounting records start, interim updates, and stop the session. [[IEEE-802.1X]] shows the EAPOL side of the same exchange.

RFC 3579 makes two rules important for security. First, any RADIUS packet carrying EAP-Message must also carry Message-Authenticator; packets without it should be discarded. Second, the NAS must base its access decision on the RADIUS packet type (Accept or Reject), not on the encapsulated EAP packet, so that contradictory messages cannot be exploited.

## The shared secret

The shared secret is configured independently on the AP and the server and is never sent over the network. It has two uses in authentication:

- Password hiding: the User-Password value is XORed with a digest derived from the shared secret and the random Request Authenticator (MD5-based per RFC 2865). This hides the password from a passive observer, but it is not modern encryption and is vulnerable to offline guessing of a weak secret.
- Response Authenticator: the server computes MD5 over the response packet plus the Request Authenticator and the shared secret, written as `MD5(Code + ID + Length + RequestAuth + Attributes + Secret)`. The client recomputes it to confirm the reply is genuine and bound to its request.

RFC 2865 recommends a secret of at least 16 octets, unique per client, never empty. Because a server chooses which secret to use based on the source IP of the UDP packet, every AP should have its own entry in `clients.conf` ([[RADIUS-Configuration]]).

> [!important]+ RADIUS does not encrypt the whole packet
>
> Only the password attribute is hidden; attributes such as User-Name, Called-Station-Id, and VLAN assignment are visible to anyone who can observe the management network. Protect that network with VLANs and ACLs, and use RadSec where available. Message-Authenticator (HMAC-MD5 over the packet using the shared secret) provides integrity for EAP packets but not confidentiality.

## Accounting

RFC 2866 defines accounting separately from authentication. An Accounting-Request carries attributes including Acct-Status-Type (Start, Interim-Update, Stop), Acct-Session-Id, Acct-Session-Time, Acct-Input-Octets, and Acct-Output-Octets. The Response Authenticator for accounting is computed with the Authenticator field treated as zeros, differing from the authentication flow.

Accounting serves several purposes: session audit ("who was on which AP at what time"), billing, capacity analysis, and investigation. The records contain personal data, so retention and access control matter. Feed authentication successes and failures into [[Wireless-Monitoring]] and correlate with AP events for [[Wireless-Intrusion-Detection]].

## RadSec: RADIUS over TLS

RFC 6614 defines RadSec, which carries RADIUS over TLS on TCP port 2083. It provides:

- Confidentiality for all attributes, not only User-Password.
- Mutual certificate-based authentication of client and server.
- Integrity and replay protection from TLS.
- Operation across untrusted networks without exposing identities or policy.

RadSec replaces the shared-secret trust model with a PKI trust model, so it needs certificate issuance, validation, and renewal on every AP or controller. Many controllers support it; check the vendor's documentation. Where RadSec is not available, keep RADIUS inside a dedicated management VLAN, use unique long secrets, and restrict UDP 1812/1813 with firewall rules.

## Load balancing and redundancy

RADIUS is request/response over UDP, which creates specific load-balancing constraints:

- Identifier and source IP/port identify a transaction. A retransmission must keep the same Identifier, Request Authenticator, and source port; changing attributes requires a new Identifier and Authenticator (RFC 2865). A load balancer that rewrites these breaks duplicate detection.
- Shared secrets are selected by source IP. If a load balancer changes the source address, all servers must share the same secret, or the balancer must preserve the client address. Unique secrets per AP are lost otherwise.
- State and EAP-Message must stay consistent. A multi-round EAP conversation may land on different servers behind a balancer; only servers sharing session state or a common backend can continue it. Sticky session behaviour by client MAC or NAS-Identifier is common.
- Accounting must reach a durable store. Start and Stop records for one session should be written to the same backend, or correlation by Acct-Session-Id must be reliable.
- Health checks should be lightweight. RFC 2865 discourages constant test requests; use a low-rate test user or management telemetry rather than flooding the server.

Deploy at least two RADIUS servers and configure both on each AP. Test failover in the lab by stopping the primary service and confirming new clients still authenticate, then restart it. [[Enterprise-Wi-Fi-Security]] covers the wider design.

## Threats and mitigations

| Threat | Mechanism | Mitigation |
|---|---|---|
| Shared secret guessing | Capture requests and test secret candidates offline | Unique 16+ octet random secrets; rotate; consider RadSec |
| Rogue NAS | Attacker impersonates an AP to run online guesses | Source-IP client definitions, Message-Authenticator, management VLAN |
| Response forgery | Inject Access-Accept | Response Authenticator validation; Message-Authenticator |
| EAP result tampering | Modify EAP-Success or Failure | Message-Authenticator mandatory with EAP-Message |
| Replay | Reuse an old Accept | Random Request Authenticator, Identifier matching |
| Accounting fraud | Fake or duplicated records | Validate source, correlate by session ID, protect management path |

## Verification and common errors

A lab check with `radclient` uses a local test user and a dummy secret:

```bash
# Send a simple authentication request to the lab RADIUS server
echo "User-Name = labuser, User-Password = Lab-Only-Password-123" | \
  radclient -x 10.0.0.10 auth Lab-Only-Password-123
```

Illustrative output:

```text
# Example output (illustrative), FreeRADIUS radclient 3.x
Packet Summary:
    Accept      : 1
    Reject      : 0
    Challenge   : 0
Received Access-Accept Id 42 from 10.0.0.10:1812
    Tunnel-Type = VLAN
    Tunnel-Medium-Type = IEEE-802
    Tunnel-Private-Group-ID = "10"
```

`-x` prints the decoded packet, `auth` selects port 1812, and the final argument is the shared secret (use `acct` for accounting on port 1813). An `Access-Reject` points to credentials or policy; no reply points to a firewall, routing issue, or mismatched secret.

Server-side debugging:

```bash
# Stop the service and run in foreground debug mode
sudo systemctl stop freeradius
sudo freeradius -X
```

Common errors: "Ignoring request from unknown client" means the AP's IP is missing from `clients.conf`; "Message-Authenticator is invalid" means the secret differs or a device stripped the attribute; "No EAP session matching State" means load balancing or retransmission broke the conversation. Roll back service changes with `sudo systemctl start freeradius`.

## Level 5: operation at scale

Large deployments treat RADIUS as critical infrastructure: multiple servers behind a broker, database-backed policy, realm-based proxying for partners, certificate-based RadSec to branch APs, and continuous monitoring of authentication latency and failure rates. Configuration is version-controlled and audited so that a change to shared secrets or VLAN attributes can be reviewed and rolled back. [[Wireless-Security-Auditing]] covers the evidence needed to verify that the running policy matches the intended policy.

## Summary

RADIUS carries AAA between an AP and a server using UDP ports 1812 and 1813. Its packet has Code, Identifier, Length, Authenticator, and TLV attributes; EAP travels inside EAP-Message with a mandatory Message-Authenticator. Access-Challenge supports multi-round methods, Access-Accept carries the decision, MSK, and VLAN attributes, and accounting records the session. The shared secret hides passwords and authenticates replies but not the whole packet, so protect the management path or use RadSec. Verify with `radclient` and `freeradius -X`.

## References

- [RFC 2865: Remote Authentication Dial In User Service (RADIUS)](https://www.rfc-editor.org/rfc/rfc2865) — IETF, June 2000. Accessed 2026-11-24.
- [RFC 2866: RADIUS Accounting](https://www.rfc-editor.org/rfc/rfc2866) — IETF, June 2000. Accessed 2026-11-24.
- [RFC 3579: RADIUS Support for EAP](https://www.rfc-editor.org/rfc/rfc3579) — IETF, September 2003. Accessed 2026-11-24.
- [RFC 2868: RADIUS Attributes for Tunnel Protocol Support](https://www.rfc-editor.org/rfc/rfc2868) — IETF, June 2000. Accessed 2026-11-24.
- [RFC 6614: Transport Layer Security (TLS) Encryption for RADIUS](https://www.rfc-editor.org/rfc/rfc6614) — IETF, 2012. Accessed 2026-11-24.
- [FreeRADIUS documentation](https://freeradius.org/documentation/) — FreeRADIUS Project, current. Accessed 2026-11-24.
