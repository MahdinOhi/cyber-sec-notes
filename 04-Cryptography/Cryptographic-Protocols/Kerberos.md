---
title: Kerberos
aliases:
  - Kerberos V5
  - Kerberos Authentication Protocol
tags:
  - cryptography
  - protocol
  - authentication
  - symmetric-key
type: protocol
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Kerberos

> [!info]+ Key idea
>
> Kerberos authenticates clients and services to each other using tickets issued by a trusted Key Distribution Center. All long-term secrets are symmetric, the client proves identity with an encrypted authenticator rather than by sending a password, and service tickets let a client authenticate to many services without contacting the KDC each time.

## Purpose and scope

Kerberos is a network authentication protocol developed at MIT and standardised as Kerberos Version 5 in RFC 4120 (2005), with earlier work dating to the 1980s. It solves the problem of proving identity over an insecure network without sending passwords and without requiring each service to maintain its own password database.

The identity-management role of Kerberos belongs in `11-Identity-and-Access-Management/`, and deployment in `06-Operating-System-Security/`. This note concentrates on the cryptographic design: tickets, authenticators, session keys, pre-authentication, encryption types, replay protection, and the well-known attacks that target weak configurations.

## Architecture, participants, and trust model

The participants are the client, the Authentication Service (AS), the Ticket Granting Service (TGS), the service server, and the Key Distribution Center (KDC), which usually combines the AS and TGS on one host. A realm is the administrative domain, and a principal is a named client or service within it.

The KDC holds a long-term secret for every principal. For a user, that secret is derived from the password. For a service, it is a key stored in a keytab. Every principal trusts the KDC because the KDC knows everyone's secrets and issues all tickets. This makes the KDC a single point of failure and a high-value target: if the special `krbtgt` key is stolen, an attacker can forge tickets for any service.

Cross-realm authentication works by sharing a key between two KDCs and registering each realm as a principal in the other. Trust is therefore transitive only to the extent that administrators configure it.

## Tickets, authenticators, and message sequence

A ticket is a data structure encrypted with the long-term key of the service it is for. It contains the client principal, the service principal, the client's network addresses, a lifetime, a timestamp, and a fresh session key. The client can carry the ticket without being able to read or modify it.

An authenticator is a short structure encrypted with the session key. It contains the client identity, a timestamp, an optional checksum, and optional sequence numbers. It proves that the bearer of the ticket also knows the session key, and its timestamp prevents replay.

The full exchange has three phases.

In the AS exchange, the client sends an AS-REQ containing its identity and a pre-authentication value, normally a timestamp encrypted with a key derived from its password. The KDC verifies the timestamp, which proves knowledge of the password without sending it, and returns an AS-REP. The reply contains a Ticket Granting Ticket (TGT) encrypted with the TGS long-term key and a client-TGS session key encrypted with the client's long-term key.

In the TGS exchange, the client sends the TGT together with a fresh authenticator encrypted with the client-TGS session key. The KDC decrypts the TGT, verifies the authenticator, and issues a service ticket encrypted with the service's long-term key plus a client-service session key encrypted with the client-TGS session key.

In the AP exchange, the client sends the service ticket and a new authenticator to the service. The service decrypts the ticket with its long-term key, decrypts the authenticator with the session key, and grants access. If mutual authentication is requested, the service returns an AP-REP containing the client's timestamp plus one, encrypted with the session key.

```mermaid
flowchart TD
    A["Client: AS-REQ with encrypted pre-auth timestamp"] --> B["AS: verify password-derived key, issue TGT and client-TGS session key"]
    B --> C["Client: TGS-REQ with TGT and authenticator"]
    C --> D["TGS: verify TGT and authenticator, issue service ticket"]
    D --> E["Client: AP-REQ with service ticket and authenticator"]
    E --> F["Service: decrypt ticket and authenticator, grant access"]
    F --> G["Optional AP-REP proves service identity to client"]
```

The three-phase design is what lets a user authenticate once and then reach many services. The TGT acts as a reusable credential whose lifetime is typically around ten hours, while each service ticket is scoped to one service.

## Cryptographic primitives and string-to-key

Kerberos V5 was designed around symmetric cryptography. Encryption types historically included DES, 3DES, RC4 with the NT hash, and AES. Modern deployments should use AES-128 or AES-256 with HMAC-SHA-256 or HMAC-SHA-384, standardised for Kerberos in RFC 8009. RC4 and DES are deprecated and should be disabled wherever possible.

The string-to-key function converts a password into a long-term key. In MIT Kerberos it uses a salt and an iterated hash, making offline guessing slower. In Active Directory, RC4 keys were derived from the NT password hash without a salt, which is why Kerberoasting is so effective against service accounts with weak passwords.

Kerberos integrity uses keyed checksums based on HMAC or, in the AES encryption types, AES-based CBC-MAC constructions defined in RFC 3961 and RFC 3962. Confidentiality uses AES in CBC or CTS mode with an HMAC. Newer mechanisms add authenticated encryption, but the classic encryption types are encrypt-and-MAC rather than AEAD, so implementations must check the checksum before using plaintext.

PKINIT, defined in RFC 4556, replaces password-derived initial authentication with public-key certificates. FAST, defined in RFC 6113, wraps pre-authentication in a protected channel using a strong key, which prevents offline dictionary attacks against the pre-authentication timestamp.

## Authentication, integrity, and freshness

Authentication is mutual when AP-REP is requested: the client proves knowledge of the service session key through the authenticator, and the service proves the same by encrypting the incremented timestamp. Without AP-REP, only the service is assured of the client's identity, which allows a fake service to accept a ticket and its authenticator without proving it holds the service key.

Integrity of ticket contents comes from the encryption and checksum applied with the service long-term key. Because the client cannot decrypt the ticket, it cannot alter the principal names, lifetime, or session key.

Freshness is enforced by timestamps in both pre-authentication and authenticators. A service rejects an authenticator whose timestamp differs from its own clock by more than a configurable skew, commonly five minutes. The combination of tight clock synchronisation and a replay cache makes a captured authenticator useless after a short time.

## Replay protection

Replay protection has two parts. First, the timestamp window bounds how long an authenticator remains acceptable. Second, each service keeps a replay cache recording recently seen authenticators, identified by client principal, timestamp, and microsecond component. A duplicate is rejected even inside the time window.

Network Time Protocol security is therefore a Kerberos dependency: an attacker who can shift a host's clock can replay authenticators or cause legitimate ones to be rejected. In practice, authenticated time sources and a small maximum skew are part of a correct deployment.

## Security assumptions

Kerberos assumes the KDC is trustworthy and physically and logically protected, that principals' long-term keys are strong where they come from passwords, that clocks are synchronised, that the replay cache is functioning, and that the encryption types in use are modern. It assumes clients can reach the KDC for initial authentication and ticket renewal, although they do not need to contact it for every service request.

The protocol does not provide forward secrecy for ticket contents. If a service's long-term key is compromised, every ticket ever issued to that service can be decrypted, exposing the embedded session keys. Regular rotation of service keys limits the damage.

## Common attacks and failure modes

AS-REP roasting targets accounts configured without pre-authentication. An attacker requests a TGT, receives an AS-REP whose encrypted part is keyed with the user's password-derived key, and cracks it offline. Enforcing pre-authentication for all principals eliminates this.

Kerberoasting requests service tickets for accounts whose long-term key is derived from a weak password. The ticket is encrypted with that key, so the attacker can test passwords offline. Random, long service keys and group managed service accounts make this impractical.

Golden ticket attacks use a stolen `krbtgt` key to forge TGTs with arbitrary privileges and long lifetimes. Silver tickets forge service tickets using a stolen service key. Both bypass the KDC and can survive password resets, which is why resetting `krbtgt` twice and rotating service keys are standard incident-response steps.

Pass-the-ticket attacks reuse a captured ticket without knowing the underlying password. Overpass-the-hash uses a captured password hash to request a TGT. Delegation abuse, including unconstrained delegation, lets a compromised service impersonate users to other services. The historical MS14-068 vulnerability exploited a flaw in PAC signature validation to forge privileged credentials.

## Defensive configuration and practical implementation

A hardened realm enforces pre-authentication, permits only AES encryption types, synchronises time, rotates service keys, and restricts delegation. On a Linux client, `/etc/krb5.conf` expresses much of this policy:

```ini
[libdefaults]
    default_realm = EXAMPLE.INTERNAL
    default_tgs_enctypes = aes256-cts-hmac-sha384-192
    default_tkt_enctypes = aes256-cts-hmac-sha384-192
    permitted_enctypes = aes256-cts-hmac-sha384-192
    clockskew = 300
    forwardable = false
```

Limiting `permitted_enctypes` prevents downgrade to RC4 or DES. Reducing `clockskew` narrows the replay window. Disabling forwardable tickets where not needed reduces delegation risk.

The following commands request a ticket, list cached credentials, and inspect a service keytab:

```bash
kinit alice@EXAMPLE.INTERNAL
klist -f
kvno host/server.example.internal@EXAMPLE.INTERNAL
klist -k -e /etc/krb5.keytab
```

The `-f` flag on `klist` shows ticket flags such as forwardable and renewable. The `klist -k -e` output lists the encryption types present in a keytab and is the practical check that weak types have been removed.

## Ticket contents and flags in detail

A Kerberos ticket is a structured object, not an opaque random string. Its encrypted part contains flags, a session key, the client and server principal names, the client's addresses, the authentication time, an initial and final validity time, and a renewal time. The flags determine how the ticket may be used. A forwardable ticket can be exchanged for one addressed to another service by a service that has been granted delegation rights. A renewable ticket can be extended within its renewal time without re-entering the user's password. A proxiable ticket permits a service to obtain tickets on behalf of the client for a different address.

A postdated ticket is valid only after a specified time, and a ticket may be marked invalid until it is postdated and validated by the KDC. These flags are authenticated because they sit inside the encrypted ticket. A client cannot set them itself, which is why a forged ticket requires compromise of the issuing key.

The Privilege Attribute Certificate, or PAC, is an extension used heavily in Active Directory. It carries group memberships and other authorisation data, signed by the KDC and included in the ticket. The service uses the PAC to make access decisions without querying a directory. Because the signature covers the PAC, a service must verify it; the MS14-068 flaw existed precisely because some implementations failed to do so correctly.

## Pre-authentication and online versus offline guessing

The original Kerberos design allowed any principal to request a TGT without proving knowledge of its password. The KDC would send back an AS-REP encrypted under a key derived from that password, and the client would demonstrate knowledge by decrypting it. This is an online authentication mechanism, but it hands an attacker an offline guessing oracle: capture the reply, test password candidates locally, and stop when one decrypts correctly.

Pre-authentication changes this. The client includes a PA-ENC-TIMESTAMP value encrypted with its long-term key before the KDC issues the TGT. An attacker who does not know the password cannot produce a valid timestamp, so the KDC refuses to send the encrypted reply. Accounts with pre-authentication disabled remain vulnerable to AS-REP roasting.

FAST, specified in RFC 6113, strengthens this further by establishing a protected channel using a strong key, often derived from a machine credential, before the user's pre-authentication data is exchanged. That prevents an attacker from modifying or replaying pre-authentication messages and blocks certain offline attacks against the wrapping itself. PKINIT replaces the password-derived key entirely with a certificate and private key, which is why smart-card logon is a strong Kerberos configuration.

## Cross-realm trust, delegation, and ticket lifetimes

Cross-realm authentication relies on a shared key between two KDCs and on each KDC registering the other realm as a principal. A client first obtains a TGT for its home realm, then requests a cross-realm TGT, then requests a service ticket in the resource realm. The chain of shared keys is the trust path. Because trust can be transitive, an organisation must limit which realms it links; a compromise in a trusted realm can produce tickets accepted in the home realm.

Delegation allows a service to act on behalf of a client. Unconstrained delegation gives the service a forwardable TGT and therefore the ability to impersonate the client to any service, which is extremely dangerous if the service host is compromised. Constrained delegation restricts the services to which the front-end can impersonate, and resource-based constrained delegation lets the resource itself decide which principals may delegate to it. These are policy mechanisms layered on the ticket flags rather than changes to the underlying cryptography.

Ticket lifetimes must balance usability and exposure. A TGT that lasts ten hours means a stolen ticket can be used for ten hours unless the KDC is notified. Shortening lifetimes forces more frequent authentication and more KDC traffic. Renewable tickets offer a compromise: a short initial lifetime with the option to renew, provided the client still holds the ticket and the KDC has not revoked it. Revocation itself is limited; Kerberos relies on disabling principals and on draining tickets by waiting out their lifetimes.

## A worked authentication timeline

Consider a user who logs in at 09:00. The client hashes the password with the realm salt and iterated string-to-key function, producing the user's long-term key. It encrypts the current time with that key and sends AS-REQ. The KDC decrypts, checks that the time is within the skew, and returns a TGT valid until 19:00 together with a client-TGS session key. The client stores both in its credential cache and erases the password-derived key from memory where the implementation permits.

At 09:05 the user opens a file share. The client builds an authenticator containing its name and the current time, encrypts it with the client-TGS session key, and sends it with the TGT in a TGS-REQ. The KDC decrypts the TGT with the TGS key, extracts the session key, verifies the authenticator, and issues a service ticket encrypted with the file server's key together with a fresh client-service session key. The KDC does not need the user's password at any point in this phase.

At 09:05 and a few milliseconds, the client sends the service ticket and a new authenticator to the file server. The server decrypts the ticket with its keytab key, verifies the authenticator with the session key, checks the replay cache, and grants access. If the client requested mutual authentication, the server returns the timestamp incremented by one, encrypted with the session key. Synchronised clocks and the replay cache are the two assumptions that make the five-minute window safe.

## Relationship to the rest of the vault

Kerberos is an authentication system rather than a general confidentiality protocol, so it connects to [[Authentication]] and [[Key-Establishment]]. The password-to-key derivation relates to [[Password-Hashing]] and [[Key-Derivation-Functions]]. The ticket and authenticator design is a concrete example of the ideas in [[Nonces-and-Challenges]] and [[Replay-Protection]]. Identity and access management belong in `11-Identity-and-Access-Management/`; host hardening in `06-Operating-System-Security/`.

## References

- [RFC 4120: The Kerberos Network Authentication Service (V5)](https://www.rfc-editor.org/rfc/rfc4120) — IETF, 2005. Accessed 2026-11-24.
- [RFC 3961: Cryptographic Framework for the Kerberos V5 Authentication Protocol](https://www.rfc-editor.org/rfc/rfc3961) — IETF, 2005. Accessed 2026-11-24.
- [RFC 3962: Advanced Encryption Standard (AES) Encryption for Kerberos 5](https://www.rfc-editor.org/rfc/rfc3962) — IETF, 2005. Accessed 2026-11-24.
- [RFC 4556: Public Key Cryptography for Initial Authentication in Kerberos (PKINIT)](https://www.rfc-editor.org/rfc/rfc4556) — IETF, 2006. Accessed 2026-11-24.
- [RFC 6113: A Generalized Framework for Kerberos Pre-Authentication](https://www.rfc-editor.org/rfc/rfc6113) — IETF, 2011. Accessed 2026-11-24.
- [RFC 8009: AES Encryption with HMAC-SHA2 for Kerberos 5](https://www.rfc-editor.org/rfc/rfc8009) — IETF, 2016. Accessed 2026-11-24.
- [MIT Kerberos Documentation](https://web.mit.edu/kerberos/krb5-latest/doc/) — MIT, current. Accessed 2026-11-24.
