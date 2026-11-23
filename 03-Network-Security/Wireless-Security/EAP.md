---
title: EAP
aliases:
  - Extensible Authentication Protocol
  - EAP Framework and Methods
  - EAP-TLS PEAP TTLS
tags:
  - wireless-security
  - protocol
  - eap
  - authentication
  - certificates
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# EAP

> [!info]+ Key idea
>
> EAP (Extensible Authentication Protocol) is a framework, not one authentication method. It defines a small request-and-response envelope that carries many methods, so an access point can relay authentication to a server without understanding the method itself. The method determines the real security, especially whether the server is authenticated and protected credentials are used.

> [!note]+ Where this note fits
>
> [[IEEE-802.1X]] explains the local EAPOL transport and port control, [[RADIUS]] explains the backend transport, and [[Enterprise-Wi-Fi-Authentication]] follows the whole transaction. This note focuses on EAP itself: its packet format, method negotiation, tunnelled methods, and the key material it exports.

## Why EAP exists

EAP was originally defined for PPP and is specified in RFC 3748, published in 2004 and updated by RFC 5247 and RFC 7057. It was designed for network access where IP connectivity may not yet exist, so it runs directly over data-link layers such as PPP and IEEE 802. In Wi-Fi it travels inside EAPOL frames ([[IEEE-802.1X]]) and, between the AP and the server, inside RADIUS EAP-Message attributes ([[RADIUS]]).

The design goal is extensibility. Instead of requiring every AP to implement every authentication technology, EAP lets the AP act as a pass-through. The authentication method runs between the client (the peer, called the supplicant in 802.1X) and the EAP server, which usually lives on the RADIUS server. A new method needs client and server support, not AP upgrades.

EAP is deliberately minimal. RFC 3748 describes it as a lock-step protocol with one packet in flight, its own retransmission, duplicate detection through the Identifier field, and no fragmentation in the base protocol. Methods that need larger payloads, such as certificate exchanges, must implement their own fragmentation and reassembly.

## EAP packet format

The base EAP packet has a four-octet header followed by method-specific data:

| Field | Size | Meaning |
|---|---|---|
| Code | 1 octet | Packet category: Request, Response, Success, or Failure |
| Identifier | 1 octet | Matches a Response to its Request and detects duplicates |
| Length | 2 octets | Total packet length in octets, including the header |
| Data | Variable | Present for Request and Response; absent for Success and Failure |

The Code values are fixed by RFC 3748:

| Code | Name | Who sends it | Notes |
|---|---|---|---|
| 1 | Request | Authenticator/EAP server | Starts or continues a method; includes a Type field |
| 2 | Response | Peer | Must reuse the Identifier of the Request |
| 3 | Success | EAP server | Ends the conversation; no Type field |
| 4 | Failure | EAP server | Ends the conversation; no Type field |

Within Request and Response packets, the first octet of Data is the Type, which selects the method. The initial types defined in RFC 3748 include:

| Type | Name | Purpose |
|---|---|---|
| 1 | Identity | Ask for and return the peer's identity |
| 2 | Notification | Carry a displayable message |
| 3 | Nak | Propose an acceptable alternative method |
| 4 | MD5-Challenge | Simple challenge-response; no mutual authentication or key derivation |
| 5 | One-Time Password | OTP challenge via RFC 2289 |
| 6 | Generic Token Card | User enters a token response |
| 254 | Expanded Nak | Extended method negotiation |

Common method types assigned elsewhere include Type 13 for EAP-TLS (RFC 5216), Type 21 for EAP-TTLS (RFC 5281), and Type 25 for PEAP. The IANA EAP registry is authoritative for current assignments.

> [!important+] Success and Failure carry no method data
>
> Because Success and Failure have no Type field, they cannot carry information for a method. RFC 3748 and RFC 3579 require that these result indications be protected or bound to the method's outcome, otherwise an attacker who can modify packets could turn a failure into a success. RADIUS/EAP uses the Message-Authenticator attribute for integrity protection ([[RADIUS]]).

## Conversation flow

An EAP conversation normally starts with an Identity Request, then runs one authentication method to completion, then ends with Success or Failure. RFC 3748 forbids running a second method in the same conversation, mainly because method sequencing is vulnerable to man-in-the-middle attacks. Tunnelled methods are the exception: they appear to EAP as a single method even though several inner exchanges occur inside the tunnel.

```mermaid
sequenceDiagram
    participant P as Peer supplicant
    participant A as Pass-through authenticator
    participant R as EAP server RADIUS
    P->>A: EAPOL-Start optional
    A->>P: EAP-Request Identity Type 1 ID 1
    P->>A: EAP-Response Identity labuser ID 1
    A->>R: Access-Request EAP-Message Identity
    R->>A: Access-Challenge EAP-Request TLS Type 13 ID 2
    A->>P: EAP-Request TLS ID 2
    P->>A: EAP-Response TLS ID 2 fragment 1
    A->>R: Access-Request EAP-Message
    R->>A: Access-Challenge EAP-Request TLS ID 3
    A->>P: EAP-Request TLS ID 3
    P->>A: EAP-Response TLS ID 3
    A->>R: Access-Request EAP-Message
    R->>A: Access-Accept EAP-Success plus MSK
    A->>P: EAP-Success
    Note over P,R: MSK becomes the PMK for the 4-way handshake
```

Reading the diagram: each Request and Response carries the same Identifier on a given round. The RADIUS server chooses the method and may send many challenges, especially when a certificate chain has to be fragmented across EAP packets. The final Access-Accept includes both EAP-Success and keying material. The peer and server share a Master Session Key (MSK) of at least 64 octets; the server sends it to the authenticator, where it becomes the PMK used by the four-way handshake ([[WPA2]]). An Extended Master Session Key (EMSK) is also derived but is never shared with the authenticator; it is reserved for future uses.

Because EAP assumes an ordered lower layer and has no path-MTU discovery, certificate-heavy methods are sensitive to packet loss. The authenticator can include a Framed-MTU hint in the Access-Request so the server keeps EAP payloads small enough (RFC 3579).

## Method negotiation and errors

Negotiation is intentionally simple. If the peer does not support the type in an initial Request, it answers with a Nak listing acceptable types. The server then tries a supported method. RFC 3748 restricts when a Nak may be sent: a peer must not send a Nak after it has already begun answering a method, and a server should discard unexpected Naks. This prevents an attacker from repeatedly forcing method switches.

Common error patterns:

- Unknown EAP type: the peer replies with Nak; if the server has no mutually supported method, it sends Failure.
- Identifier mismatch: the authenticator discards a Response whose Identifier does not match the outstanding Request. This often indicates packet reordering or a buggy implementation.
- TLS certificate validation failure: the peer rejects the server certificate, producing `SSL: Certificate verification failed` in [[wpa_supplicant]] debug output.
- Excessive fragmentation: large certificate chains create many round trips, timeouts, and user-visible delays. Use a shorter chain and appropriate MTU.
- Missing Message-Authenticator: a RADIUS packet carrying EAP-Message without it should be silently discarded.

## EAP methods compared

| Method | Credential | Mutual authentication | Tunnel | Key derivation | Notes |
|---|---|---|---|---|---|
| EAP-MD5 | Password | No | No | No | Obsolete for WLAN; cannot derive keys |
| EAP-TLS (RFC 5216) | Client and server certificates | Yes | TLS is the method itself | Yes | Strongest common method; no reusable password |
| PEAP | Inner credentials such as MSCHAPv2 | Yes, if server certificate is validated | Yes | Yes | Widely deployed; validation is critical |
| EAP-TTLS (RFC 5281) | Inner credentials, including non-EAP methods | Yes, if server certificate is validated | Yes | Yes | Flexible inner authentication |
| TEAP (RFC 7170) | Inner EAP methods | Yes | Yes | Yes | Modern tunnelled method with protected result indications |

EAP-TLS (RFC 5216) carries a TLS handshake inside EAP. Both sides present certificates, so there is no password to guess and the client authenticates the server cryptographically. Its cost is a public-key infrastructure and certificate lifecycle ([[Enterprise-Wi-Fi-Authentication]]).

PEAP and EAP-TTLS are outer methods. They establish a TLS tunnel using a server certificate, then run an inner method inside it. The inner method may be a password-based protocol such as MSCHAPv2. The tunnel protects the inner credentials from passive observers and provides server authentication, but only if the client validates the server certificate against a trusted CA and checks the expected name. A client configured to accept any server certificate destroys that protection and enables credential harvesting by an [[Evil-Twin-Attacks|evil twin]] AP.

An anonymous outer identity (for example `anonymous@lab.example`) can hide the real username during the unprotected Identity exchange, with the real identity sent only inside the tunnel. This improves privacy but does not replace certificate validation.

## Level 3: abuse and defences

| Attack | Prerequisite | Mechanism | Defence |
|---|---|---|---|
| Credential harvesting | Client accepts any server certificate | Rogue AP and fake RADIUS run PEAP and capture inner credentials | Pin CA and server name; prefer EAP-TLS |
| Dictionary attack | Weak inner password method | Attacker records EAP exchange and guesses offline | Strong passwords, rate limiting, EAP-TLS |
| Method downgrade | Server allows weak methods | Attacker Naks toward EAP-MD5 or weak inner method | Restrict methods on both server and client |
| Result indication forgery | No integrity on EAP Success/Failure | Modify final packet to force a decision | Message-Authenticator in RADIUS; protected result indications in TEAP |
| Identity disclosure | Outer identity in clear | Passive capture reads Identity response | Anonymous outer identity |

EAP itself has no confidentiality or integrity for its outer packets. Those services come from the method (TLS) and from the transport (RADIUS Message-Authenticator and, ideally, RadSec). This layering is a frequent source of confusion and is the reason [[RADIUS-Configuration]] insists on correct shared secrets and protected management networks.

## Level 4: configuration and verification

A PEAP client block in `wpa_supplicant.conf` (lab values only):

```ini
network={
    ssid="Lab-Enterprise"
    key_mgmt=IEEE8021X
    eap=PEAP
    identity="labuser"
    password="Lab-Only-Password-123"
    ca_cert="/etc/ssl/certs/lab-ca.pem"
    phase2="auth=MSCHAPV2"
}
```

`ca_cert` is the trusted CA used to validate the server. Removing it or using `ca_cert="/etc/ssl/certs/ca-certificates.crt"` without server-name checking may allow an attacker's certificate. Start the supplicant with debugging:

```bash
sudo wpa_supplicant -i wlan0 -c /etc/wpa_supplicant/wpa_supplicant.conf -d
```

Illustrative output for a successful PEAP exchange:

```text
# Example output (illustrative), wpa_supplicant 2.11
CTRL-EVENT-EAP-STARTED EAP authentication started
EAP: Method 25 (PEAP) selected
SSL: SSLv3 read server certificate A
CTRL-EVENT-EAP-METHOD EAP vendor 0 method 25 (PEAP) selected
CTRL-EVENT-EAP-SUCCESS EAP authentication completed successfully
WPA: KEY_COMPLETED
```

Inspect EAP packets from your own lab capture with `tshark`:

```bash
# Print code, identifier, and type from EAP packets in a lab capture
tshark -r /tmp/lab-eapol.pcapng -Y eapol \
  -T fields -e eapol.code -e eapol.id -e eapol.type
```

Illustrative output:

```text
# Example output (illustrative), tshark 4.x
1  1  1
2  1  1
1  2  25
2  2  25
3  0
```

Interpretation: code 1 is Request, 2 is Response, 3 is Success; type 1 is Identity and type 25 is PEAP. The Success row has no type, which is why its type column is empty. Wireshark's `eapol` display filter and [[Wireshark-for-Wireless]] give the same view for your own AP.

For end-to-end testing without a wireless client, `eapol_test` (from the [[wpa_supplicant]] test utilities) drives EAP directly against a RADIUS server:

```bash
# Test EAP-TLS against the lab RADIUS server
eapol_test -c /tmp/eapol-tls.conf -a 10.0.0.10 -s Lab-Only-Password-123 -r 1
```

`-a` is the server address, `-s` the shared secret, and `-r` the retry count. A `SUCCESS` line confirms the method, certificates, and server policy work together. [[RADIUS-Configuration]] shows the server-side debug equivalent with `freeradius -X`.

## Level 5: deployment and scaling considerations

Method selection is a policy decision with long-term consequences:

- Prefer EAP-TLS where you control device certificates. It removes passwords from the protocol entirely and is the most phishing-resistant option.
- Where passwords are unavoidable, use a tunnelled method with strict server validation, strong inner credentials, and a plan to move to certificates.
- Disable EAP-MD5 and any method that cannot derive keying material; they cannot secure WLAN data.
- Keep certificate chains short and monitor EAP round-trip time. Certificate fragmentation is a common cause of slow authentication and roaming failures.
- Track EAP failure rates by method and client type. A rise in one method may indicate an expired CA, a misconfigured supplicant, or an attack; feed it to [[Wireless-Monitoring]] and [[Wireless-Intrusion-Detection]].
- For high-assurance networks, WPA3-Enterprise 192-bit mode constrains the EAP method and TLS cipher suite; see [[WPA3-Enterprise]].
- Roaming performance depends on whether EAP repeats at every AP. Key caching and 802.11r reduce this; see [[Secure-Roaming]].

## Summary

EAP is a small lock-step framework that carries authentication methods. Its packet has Code, Identifier, Length, and Data; Request and Response carry a Type, while Success and Failure do not. One method runs per conversation, with Nak used for negotiation at the start. Security comes from the method: EAP-TLS uses mutual certificates, while PEAP, EAP-TTLS, and TEAP build a TLS tunnel for an inner method. The exported MSK becomes the Wi-Fi PMK. Validate the server certificate, restrict weak methods, protect RADIUS with Message-Authenticator, and verify with `wpa_cli`, `tshark`, and `eapol_test` on your own lab.

## References

- [RFC 3748: Extensible Authentication Protocol (EAP)](https://www.rfc-editor.org/rfc/rfc3748) — IETF, June 2004. Accessed 2026-11-24.
- [RFC 5247: Extensible Authentication Protocol (EAP) Keying Framework](https://www.rfc-editor.org/rfc/rfc5247) — IETF, 2008. Accessed 2026-11-24.
- [RFC 5216: The EAP-TLS Authentication Protocol](https://www.rfc-editor.org/rfc/rfc5216) — IETF, 2008. Accessed 2026-11-24.
- [RFC 5281: Extensible Authentication Protocol Tunneled Transport Layer Security Authenticated Protocol Version 0 (EAP-TTLSv0)](https://www.rfc-editor.org/rfc/rfc5281) — IETF, 2008. Accessed 2026-11-24.
- [RFC 7170: Tunnel Extensible Authentication Protocol (TEAP) Version 1](https://www.rfc-editor.org/rfc/rfc7170) — IETF, 2014. Accessed 2026-11-24.
- [RFC 3579: RADIUS Support for EAP](https://www.rfc-editor.org/rfc/rfc3579) — IETF, September 2003. Accessed 2026-11-24.
- [wpa_supplicant.conf example configuration file](https://w1.fi/cgit/hostap/plain/wpa_supplicant/wpa_supplicant.conf) — wpa_supplicant / Jouni Malinen, current. Accessed 2026-11-24.
