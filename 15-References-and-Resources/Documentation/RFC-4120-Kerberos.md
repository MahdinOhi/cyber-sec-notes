---
title: "RFC 4120 — The Kerberos Network Authentication Service (V5)"
module: References and Resources
category: Documentation
resource_type: rfc
difficulty: intermediate
status: ACTIVE
last_verified: 2026-11-27
tags:
  - rfc
  - kerberos
  - authentication
  - identity
  - proposed-standard
url: https://www.rfc-editor.org/rfc/rfc4120
related_modules:
  - 11-Identity-and-Access-Management
  - 04-Cryptography
---

# RFC 4120 — The Kerberos Network Authentication Service (V5)

> [!info]+ Key idea
>
> RFC 4120 specifies Kerberos version 5, a trusted third-party authentication service that uses tickets and shared-secret cryptography to prove identities on an unprotected network.

## Verified identification

Metadata was verified from the RFC Editor info page and the RFC text on 2026-11-27.

| Field | Verified value |
|---|---|
| RFC number | 4120 |
| Exact title | The Kerberos Network Authentication Service (V5) |
| Publication date | July 2005 |
| Authors | C. Neuman, T. Yu, S. Hartman, K. Raeburn |
| Standardization status | Proposed Standard |
| Obsoletes | RFC 1510 |
| Updated by | RFC 4537, 5021, 5896, 6111, 6112, 6113, 6649, 6806, 7751, 8062, 8129, 8429, 8553 |
| Official text | https://www.rfc-editor.org/rfc/rfc4120 |
| Official info page | https://www.rfc-editor.org/info/rfc4120 |

> [!note]+ A heavily updated protocol
>
> Thirteen RFCs update this document, many of them adding pre-authentication mechanisms, encryption types, and administrative facilities. RFC 4120 is the core protocol definition, not a complete modern deployment guide.

## Why Kerberos exists

Kerberos verifies the identity of principals on an open network. It does not trust host operating system assertions, does not rely on host addresses, and does not require physical security of every host. It assumes an attacker can read, modify, and insert packets at will.

The system is based on the Needham and Schroeder trusted third-party protocol with modifications suggested by Denning and Sacco. Kerberos uses conventional, or shared-secret, cryptography. Extensions outside this document can add public key cryptography in certain phases.

Version 5 evolved from Version 4 to meet new requirements. RFC 1510 was the earlier Version 5 specification; RFC 4120 obsoletes it to clarify aspects of the protocol and its intended use.

## Core vocabulary

The document defines terms that appear throughout identity work:

- Principal: a named client or server entity with one canonical name.
- Realm: an administrative domain with its own Kerberos server and database.
- Credentials: a ticket plus the secret session key needed to use it.
- Ticket: a record containing the client identity, a session key, a timestamp, and other data, sealed with the server's secret key.
- Authenticator: a record showing that a message was recently generated using the session key known only to client and server.
- KDC: Key Distribution Center, the service that issues tickets and session keys.
- AS: Authentication Server, the initial ticket service.
- TGS: Ticket-Granting Server, the service that issues service tickets.
- TGT: Ticket-Granting Ticket, obtained from the AS and used with the TGS.

## The three exchanges

A typical authentication has three phases.

```mermaid
sequenceDiagram
  participant C as Client
  participant K as KDC with AS and TGS
  participant S as Application server
  C->>K: AS-REQ for a TGT
  K->>C: AS-REP with TGT and session key, encrypted in client key
  C->>K: TGS-REQ with TGT and authenticator
  K->>C: TGS-REP with service ticket and service session key
  C->>S: AP-REQ with service ticket and authenticator
  S->>C: AP-REP with mutual authentication proof
```

The AS exchange normally happens at login. The client sends a cleartext request for credentials, and the reply is encrypted in the client's secret key. That reply contains a TGT and a temporary session key.

The TGS exchange uses the TGT to request a service ticket. The client authenticates to the TGS with the TGT in the same way it would authenticate to any application server. The reply is encrypted in the session key from the TGT.

The client-server exchange presents the service ticket to the application server. Because the ticket is sent in the clear and might be replayed, the client also sends an authenticator encrypted in the session key. The authenticator contains a timestamp that proves the message is fresh.

## What Kerberos does not do

RFC 4120 is explicit about limits:

- Authentication is not authorization. Possession of a service ticket proves identity only. An application must run its own authorization check.
- Password guessing is not solved. A weak password permits an offline dictionary attack against an AS-REP encrypted with a key derived from that password.
- Denial of service is not solved. An attacker can prevent a principal from completing authentication.
- Host clocks must be loosely synchronized. The document states that five minutes is a typical tolerance and that any clock synchronization protocol used must itself be secured.
- Principal identifiers should not be recycled quickly, or stale access control entries could grant rights to a new principal.

These assumptions matter when designing a lab. Learners often wonder why Kerberos is sensitive to time. The answer is in this section: timestamps are the replay defense.

## Ticket flags

Tickets carry flags that control lifetime and delegation. Important ones include:

- INITIAL: issued by the AS rather than from a TGT.
- PRE-AUTHENT and HW-AUTHENT: describe the initial authentication.
- INVALID: the ticket is invalid and must be validated by the KDC before use.
- RENEWABLE: the ticket can be renewed before its expiration time, up to a latest permissible time.
- MAY-POSTDATE and POSTDATED: allow a ticket to be obtained now but activated later.
- PROXIABLE and PROXY: allow a service to act on behalf of a principal for a specific purpose.
- FORWARDABLE: allows delegation of the full identity by forwarding a TGT.
- OK-AS-DELEGATE: indicates that a server may be delegated to.

The document says clients must ignore unrecognized ticket flags except INVALID, and KDCs must ignore unrecognized options. It also warns that many RFC 1510 implementations ignore unknown authorization data, which can weaken restrictions.

## Cross-realm operation

Kerberos is designed to work across organizational boundaries. Each organization establishes a realm, and realms can share inter-realm keys. A client in one realm can obtain a TGT for a remote realm's ticket-granting service and use it to authenticate to servers there.

Realms may be organized hierarchically, with each realm sharing a key with its parent and children. An authentication path is the sequence of realms transited. A field in each ticket lists the realms involved, and the application server is responsible for checking that field and deciding how much trust to place in the result.

The document also warns against using insecure DNS queries to canonicalize service principal hostnames. An attacker who can modify DNS could redirect a client to a different principal. This is a classic example of mixing an unauthenticated service with an authentication protocol.

## Message formats and encoding

RFC 4120 defines messages using Abstract Syntax Notation One, abbreviated ASN.1, and encodes them with Distinguished Encoding Rules, abbreviated DER. The main message types are KRB_AS_REQ and KRB_AS_REP for initial authentication, KRB_TGS_REQ and KRB_TGS_REP for ticket-granting, KRB_AP_REQ and KRB_AP_REP for client-server authentication, KRB_SAFE for integrity-protected messages, KRB_PRIV for confidential messages, KRB_CRED for credential forwarding, and KRB_ERROR for errors.

A ticket contains an encrypted part sealed with the server's key. The client cannot read that part; it simply carries it to the server. This is why a ticket can be passed through an untrusted network without exposing the session key. The KRB_AP_REP message provides mutual authentication when the client needs proof that the server knows the session key.

The document includes a complete ASN.1 module in Appendix A and defines constants such as key usage numbers, encryption types, name types, and error codes in Section 7. Key usage numbers label the context in which a key is used, so the same key produces different results for different message types. This prevents an attacker from moving a valid encrypted blob from one context to another.

## Encryption and checksum types

Section 4 specifies encryption and checksum mechanisms. An encryption type tag identifies the algorithm used to encrypt data and selects the matching decryption algorithm. Encryption types are also exchanged in messages to list algorithms that are desired, supported, preferred, or allowed. A key version number, abbreviated kvno, identifies which key was used when a long-lived key changes over time.

A checksum protects message integrity. The document describes the use of collision-proof checksums keyed with the session key. Modern deployments rely on encryption types and pre-authentication mechanisms defined in updating RFCs, so students should treat the algorithms named in RFC 4120 as the starting point rather than a current recommendation.

## Administration and replication

The Kerberos database holds principals and their secret keys. Modifying it requires the Kerberos Administration Server, abbreviated KADM. RFC 4120 mentions this server and a protocol for maintaining replica databases but explicitly leaves both outside its scope. That separation explains why MIT and other implementations define additional administrative protocols.

Replicas matter operationally. A KDC is a single point of failure unless secondary KDCs hold read-only copies of the database. Because principals must keep their keys secret and clocks must be synchronized, deploying replicas is a security-sensitive task that belongs in `11-Identity-and-Access-Management/` labs.

## Study path

Read Section 1.1 for the basic protocol story, then Section 3 for the message exchanges, then Section 5 for message specifications. Do not start with Appendix A; the ASN.1 module is easier after the exchange flow is clear. A useful exercise is to draw the AS, TGS, and AP exchanges on one page and mark which key encrypts each message.

Another exercise is to inspect `klist` output in a lab and map each displayed flag to the flags section of this note. This turns an abstract list into something you can recognize during incident response.

## Practical observation

```bash
# Request a ticket for a principal in a local lab realm
kinit labuser@LAB.EXAMPLE

# List cached tickets and their flags
klist

# Destroy cached credentials
kdestroy
```

These commands target a realm you control. In a correctly configured lab, `klist` shows the TGT and any service tickets with their flags and expiration times. Compare those flags with the list above. Wireshark can display KRB5 traffic with the filter `kerberos`, but the packets are not readable without the relevant keys.

## Security considerations

- Long-lived keys must remain secret. A stolen key lets an attacker impersonate the principal or impersonate any server to that principal.
- Session keys and authenticators provide replay protection because they are bound to a timestamp.
- Encryption types are negotiated, and the document defines encryption and checksum specifications in Section 4. Many modern types were added by updating RFCs.
- Authorization data must be handled carefully. An unknown authorization element in an AP-REQ must cause authentication to fail for a non-TGS server, because the restriction might apply to that service.
- The documentation recommends folding user-entered service names to lowercase without other canonicalization to maximize interoperability and security.

## Relationship to other RFCs

RFC 4120 obsoletes RFC 1510 and is updated by thirteen later RFCs. Within this vault, it contrasts with [[RFC-4251-SSH]] for host-based trust and [[RFC-9700-OAuth-Security]] for delegated authorization in web systems. The companion [[RFC-4511-LDAP]] often supplies directory data used by identity systems. Metadata can be reproduced with [[Parse-RFC-Metadata]].

## Study path

Read Section 1.1 first for the basic exchange, then Section 3 for the message flows, Section 5 for specifications, and Section 10 for security considerations. Leave Appendix A until the message types are familiar. A useful exercise is to list which key protects each message in the three exchanges and explain why the ticket can travel in the clear.

## Limitations and common misconceptions

- It is a protocol specification, not an administrator guide.
- It covers authentication only; authorization is out of scope.
- It is a Proposed Standard, not an Internet Standard.
- Many encryption types and pre-authentication mechanisms in current deployments come from updating RFCs, not this one.

## Related vault notes

- `11-Identity-and-Access-Management/`: principals, realms, tickets, and single sign-on.
- `04-Cryptography/`: symmetric encryption, key derivation, and timestamps as replay defense.
- `12-Security-Standards-and-Frameworks/`: identity controls in governance frameworks.

## References

- [RFC 4120: The Kerberos Network Authentication Service (V5)](https://www.rfc-editor.org/rfc/rfc4120) — RFC Editor, July 2005. Accessed 2026-11-27.
- [RFC 4120 info page](https://www.rfc-editor.org/info/rfc4120) — RFC Editor, status and update relationships. Accessed 2026-11-27.
- [RFC Editor home](https://www.rfc-editor.org/) — IETF. Accessed 2026-11-27.
