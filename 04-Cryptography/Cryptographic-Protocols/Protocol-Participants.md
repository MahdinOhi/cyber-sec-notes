---
title: Protocol Participants
aliases:
  - Principals
  - Protocol Roles
tags:
  - cryptography
  - protocols
  - roles
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Protocol Participants

> [!info]+ Key idea
>
> Every protocol message is sent by a role and received by a role, and security depends on keeping those roles distinct. Confusing an initiator with a responder, or trusting a third party more than the protocol allows, is a common source of reflection, replay, and impersonation attacks.

---

> [!note]+ Standards status
>
> TLS 1.3 was originally specified in RFC 8446 (August 2018). The current specification is RFC 9846 (July 2026), a backward-compatible minor update that keeps the version number 1.3 and obsoletes RFC 8446. Among other clarifications, RFC 9846 forbids reusing key shares between connections, forbids negotiating TLS 1.0 and TLS 1.1, makes a key update before the usage limit a MUST, limits the number of KeyUpdate messages, adds the general_error alert, and replaces the term master secret with main secret. Section numbers quoted from RFC 8446 correspond to the same material in RFC 9846.

## 1. Principals and Roles

A principal is an entity that participates in a protocol: a person, a process, a device, or a service. A role is the part a principal plays in one execution of the protocol. The same principal can play different roles in different executions. A web browser is a client in one TLS connection and a server in another if it accepts an incoming connection for a local debugging tool.

Standard role pairs include:

- initiator and responder,
- client and server,
- prover and verifier,
- claimant and relying party,
- sender and receiver,
- issuer, subject, and relying party in a certificate system.

TLS uses the terms client for the endpoint that initiates the connection and server for the endpoint that responds. These are protocol roles, not machine types. A server process can open an outbound TLS connection and thereby become the TLS client. Confusing the two leads to serious implementation mistakes.

> [!note]+ Roles are local knowledge
>
> Each participant knows its own role and the messages it has sent and received. It does not automatically know whether the peer is behaving according to its role. That must be checked, usually through a transcript-bound signature or MAC.

---

## 2. Honest Parties, Dishonest Parties, and the Attacker

Security analysis divides participants by behavior.

- Honest parties follow the protocol exactly, including all checks and all randomness requirements.
- A semi-honest or honest-but-curious party follows the protocol but tries to learn more than the protocol intends from the data it observes. This matters in multiparty computation and in privacy analysis of handshake messages.
- Malicious parties deviate from the protocol in any way that helps the attacker.
- The attacker, often called Mallory or the adversary, may be an external network attacker, a malicious participant, or both.

In the Dolev-Yao model described in [[Introduction-to-Cryptographic-Protocols]], the network attacker can read, delete, reorder, and inject messages. Importantly, the attacker can also open connections of its own. A client that accepts a connection from anyone, including the attacker, must not grant that connection more trust than it has earned.

---

## 3. Trusted Third Parties

Many protocols involve a party that is not one of the two communicating endpoints.

- A certificate authority (CA) issues digital certificates that bind a public key to an identity. The client trusts the CA to have verified that identity. See [[Certificate-Authorities]] and [[Public-Key-Infrastructure]].
- A key distribution center (KDC) in Kerberos shares secrets with each principal and issues tickets. See [[Kerberos]].
- An online certificate status responder provides revocation information.
- A time stamping authority or transparency log provides evidence that a certificate existed at a given time.

Trust is never absolute. A protocol should state what the third party is trusted for and what happens if it is compromised. TLS clients trust CAs for name-to-key binding, but they do not trust a CA to generate session keys. Certificate transparency (introduced in [[Certificate-Pinning]] context) reduces the damage of a mis-issued certificate by making issuance publicly observable.

> [!important]+ Trust must be minimal and explicit
>
> A design principle from [[Protocol-Design-Principles]] is to minimize what any single party can do. TLS 1.3 keeps the CA out of key agreement entirely: the CA only signs a static public key, while session keys come from an ephemeral exchange the CA never sees.

---

## 4. Authentication Relationships

It helps to name who authenticates whom.

| Pattern | Who proves identity | Typical mechanism | Example |
|---|---|---|---|
| One-way server authentication | Server to client | Certificate and signature | Ordinary HTTPS |
| Mutual authentication | Both sides | Two certificates or certificate plus PSK | [[Mutual-TLS]] |
| PSK authentication | Both sides implicitly | Possession of shared secret | [[PSK]] resumption |
| Challenge-response | Claimant to verifier | Signature or MAC over a nonce | [[Authentication-Protocols]] |

In TLS 1.3, the server always authenticates, either with a certificate or with a PSK. The client authenticates only if the server sent a CertificateRequest. The direction of authentication matters because it determines who can be impersonated. In ordinary HTTPS the client is not authenticated at the TLS layer, so a stolen session ticket alone does not prove the client's identity to the application.

---

## 5. Role Confusion and Reflection Attacks

A reflection attack occurs when a message meant for one role is replayed back to its sender and accepted as if it came from the other role. The attack works if both roles use the same keys and the same message format.

Consider a simplified challenge-response protocol where Alice sends a random challenge $r_A$ to Bob, and Bob replies with $\text{MAC}(K, r_A)$. If both sides use the same key $K$ and the same rule, an attacker can open a second connection, send $r_A$ as its own challenge, and obtain $\text{MAC}(K, r_A)$ from Bob. It then replays that value to Bob in the first connection, and Bob accepts it as proof that Alice knows $K$.

Two fixes are standard.

- Use different keys for the two directions, as TLS 1.3 does with client and server handshake traffic secrets.
- Include the role or identity in the authenticated data, for example by signing a string such as "server CertificateVerify" as TLS 1.3 does in CertificateVerify. A reflected client signature will not match the expected context string. See [[Certificate-Verification]].

The same principle applies to key agreement. A party must not accept its own key share echoed back as the peer's share. Implementations check that the received share differs from the one they sent, and the group and encoding must be unambiguous.

---

## 6. Identity: What Is Being Proved

Authentication always proves possession of something, and the strength of the identity depends on what that something is bound to.

- Possession of a private key proves control of that key. Binding the key to a domain name is the job of the X.509 certificate and the CA.
- Possession of a PSK proves that the party was part of a previous connection or was provisioned with the key. It says nothing about a human identity unless the provisioning process did.
- Possession of a password proves knowledge of a low-entropy secret and is vulnerable to guessing unless the protocol is specifically a PAKE (password-authenticated key exchange). RFC 8446 explicitly warns that TLS PSK authentication is not a strong password-based AKE.

A common mistake is to treat a successful TLS connection as proof of a user's identity. It proves that the peer holds the private key or PSK used in that connection. The application must add its own user authentication if it needs user identity.

---

## 7. Multi-Party Settings

Protocols with more than two participants introduce additional roles and additional attack surface.

- In a group key agreement protocol, every member contributes to the key and leaving members must not retain the ability to read future traffic.
- In a broadcast protocol, a sender authenticates to many receivers, and a receiver must be able to detect whether a message was altered by another receiver.
- In Kerberos, the client, the application server, and the KDC each have different secrets and different views of the exchange.
- In secure messaging, a server may relay messages without being able to read them, and each device is a separate participant even if it belongs to the same human.

Group settings make key separation harder. A single shared group key means any member can impersonate any other member to the group. Protocols such as [[Double-Ratchet-Algorithm]] solve this by giving each sender a separate sending chain and by constantly ratcheting keys forward.

---

## 8. Participants in TLS 1.3

A TLS 1.3 connection has two endpoints, but several implicit participants.

```mermaid
flowchart TD
    C["Client process"] --> CT["TLS client implementation"]
    S["Server process"] --> ST["TLS server implementation"]
    CT --> CA["Certificate authority chain"]
    ST --> CERT["Server private key and certificate"]
    CT --> RES["Resumption ticket store"]
    ST --> RES
    CA --> TR["Client trust store"]
```

The important distinctions are:

- The application that requests a TLS connection is not the TLS implementation. It decides which hostname to request and which certificate policy to accept through its configuration.
- The certificate subject is an identity, but the private key may live in a hardware module or a separate process. The TLS implementation proves possession of it without ever seeing it if the interface is designed that way.
- The trust store is a local configuration, not something negotiated. An attacker who can change the trust store can impersonate any site.
- In resumption, the client and server share a PSK that is a new participant-like secret: it was created by the server, stored by the client, and presented back by the client. Its security depends on both sides protecting it.

---

## 9. Impersonation and Insider Threats

An insider is a participant who is authorized in the system but abuses that authorization. Protocol design can limit the damage.

- A server that keeps its ticket-encryption key for months allows an insider with that key to resume many old sessions. [[Session-Resumption]] recommends rotating ticket keys regularly.
- A CA that issues a certificate for the wrong domain enables impersonation. Certificate transparency and pinning are mitigations.
- A client that logs session secrets to disk lets any process with file access decrypt recorded traffic.

There is no protocol that fully protects against a determined insider at a trusted endpoint. The realistic goal is to limit what each participant can learn and for how long. This is the principle of least privilege applied to cryptographic material.

---

## 10. Practical Identification in Python

When testing TLS locally, it is useful to see how client and server roles are represented. The Python `ssl` module creates a context whose role is fixed by how it is used.

```python
import ssl

# Client role: verifies the peer's certificate against system trust roots.
client_ctx = ssl.create_default_context()
client_ctx.check_hostname = True
client_ctx.verify_mode = ssl.CERT_REQUIRED

# Server role: presents a certificate and does not verify the client by default.
server_ctx = ssl.SSLContext(ssl.PROTOCOL_TLS_SERVER)
server_ctx.load_cert_chain("server-cert.pem", "server-key.pem")
```

Objective: show that the same library exposes two different role configurations. The client context requires a trusted certificate and hostname match; the server context only loads credentials. To require a client certificate, the server would set `verify_mode = ssl.CERT_REQUIRED` and load a CA file, which is exactly the [[Mutual-TLS]] pattern. Dependencies: Python 3.11 or later. The PEM files must be generated locally for a lab; see [[TLS-Configuration-and-Testing]]. Illustrative code, not executed here.

Common errors include creating a server context with `create_default_context()`, which is client-oriented, and forgetting `check_hostname = True` on the client. A client that sets `CERT_REQUIRED` without hostname checking verifies that the certificate is valid but not that it belongs to the intended host.

---

## 11. Summary

Roles, not machine names, determine protocol behavior. Honest parties, semi-honest parties, malicious participants, and trusted third parties each need to be named in the security model. Keeping roles distinct through directional keys and context strings prevents reflection and confusion attacks. TLS 1.3 applies these ideas by separating client and server traffic secrets, by using role-specific CertificateVerify context strings, and by keeping the CA out of key agreement.

---

## References

- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — IETF, 2018. Original specification, obsoleted by RFC 9846. Accessed 2026-11-24.
- [RFC 9846: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc9846) — IETF, July 2026. Current specification, backward-compatible minor update of RFC 8446. Accessed 2026-11-24.
- [RFC 9325: Recommendations for Secure Use of Transport Layer Security and Datagram Transport Layer Security](https://www.rfc-editor.org/rfc/rfc9325) — IETF, 2022. Accessed 2026-11-24.
- [RFC 5280: Internet X.509 Public Key Infrastructure Certificate and Certificate Revocation List Profile](https://www.rfc-editor.org/rfc/rfc5280) — IETF, 2008. Accessed 2026-11-24.
- [RFC 4949: Internet Security Terms and Definitions](https://www.rfc-editor.org/rfc/rfc4949) — IETF, 2007. Accessed 2026-11-24.
- [Python ssl documentation](https://docs.python.org/3/library/ssl.html) — Python Software Foundation, current. Accessed 2026-11-24.
