---
title: Mutual TLS
aliases:
  - mTLS
  - Two-Way TLS
tags:
  - cryptography
  - protocols
  - tls
  - authentication
type: protocol
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Mutual TLS

> [!info]+ Key idea
>
> Mutual TLS authenticates both endpoints with certificates. The server sends CertificateRequest, the client answers with its own Certificate and CertificateVerify, and the server validates the client chain before granting access.

---

> [!note]+ Standards status
>
> TLS 1.3 was originally specified in RFC 8446 (August 2018). The current specification is RFC 9846 (July 2026), a backward-compatible minor update that keeps the version number 1.3 and obsoletes RFC 8446. Among other clarifications, RFC 9846 forbids reusing key shares between connections, forbids negotiating TLS 1.0 and TLS 1.1, makes a key update before the usage limit a MUST, limits the number of KeyUpdate messages, adds the general_error alert, and replaces the term master secret with main secret. Section numbers quoted from RFC 8446 correspond to the same material in RFC 9846.

## 1. One-Way Versus Mutual Authentication

In ordinary HTTPS, only the server presents a certificate. The client authenticates later at the application layer with a password, cookie, or token. The TLS connection proves the server's identity but says nothing about which user is connected.

Mutual TLS, often shortened to mTLS, adds client certificate authentication at the TLS layer. Both sides prove possession of a private key corresponding to a validated certificate. This is useful for machine-to-machine communication, service meshes, APIs, and enterprise networks where the client is a known device or service rather than an anonymous browser.

See [[Authentication-Protocols]] for the general model and [[Certificate-Verification]] for validation details.

---

## 2. Message Flow

```mermaid
sequenceDiagram
    participant C as "Client"
    participant S as "Server"
    C->>S: "ClientHello"
    S->>C: "ServerHello"
    S->>C: "EncryptedExtensions"
    S->>C: "CertificateRequest with acceptable CAs and algorithms"
    S->>C: "Certificate server chain"
    S->>C: "CertificateVerify server signature"
    S->>C: "Finished"
    C->>S: "Certificate client chain"
    C->>S: "CertificateVerify client signature"
    C->>S: "Finished"
    Note over C,S: "Application keys active after both Finished messages"
```

CertificateRequest appears in the server's flight before its own Certificate. The client sends its certificate only after the server's Finished, so it authenticates to a server it has already verified. The client's Certificate and CertificateVerify are encrypted with client handshake traffic keys.

The client CertificateVerify uses the context string "TLS 1.3, client CertificateVerify", which differs from the server's string. This role-specific domain separator prevents a client signature from being reused as a server signature. See [[Certificate-Verification]].

---

## 3. CertificateRequest

```text
struct {
    opaque certificate_request_context<0..2^8-1>;
    Extension extensions<2..2^16-2>;
} CertificateRequest;
```

The request carries acceptable signature algorithms, certificate authorities, and optionally OID filters. The certificate_request_context is echoed in the client's Certificate message, which lets a client distinguish multiple requests in post-handshake authentication.

If the client has no suitable certificate, it sends an empty certificate_list. The server decides whether to continue. A server that requires client authentication should abort with certificate_required or a similar fatal alert in that case.

---

## 4. Client Certificate Provisioning

The hard part of mTLS is not the protocol; it is managing client certificates.

- Each client needs a private key and a certificate issued by a CA the server trusts.
- Keys should be generated on the device and the private key should never be copied.
- Certificates expire and must be renewed and distributed.
- Revocation must be handled when a device is lost or compromised.
- The server must map the certificate identity to an authorization policy.

Common designs use a private CA for a managed fleet, a hardware security module or TPM for key storage, and short-lived certificates issued automatically. Service meshes often automate this with a control plane that issues workload identities.

A client certificate is a bearer credential in the sense that anyone holding the private key can use it. Protecting the private key is therefore essential. [[Session-Keys]] discusses memory handling, and the key-management notes in Module 7 in the vault covers lifecycle.

---

## 5. Advantages and Limitations

Advantages:

- Strong cryptographic authentication without passwords.
- Mutual proof of identity in one handshake.
- Credentials are not transmitted as reusable tokens.
- Works well for devices and services with managed identities.

Limitations:

- Certificate issuance and renewal add operational complexity.
- Client certificates are visible to the server and may identify a user across sessions.
- Revocation is often slower and less reliable than revoking a token.
- Browsers have limited user interfaces for selecting client certificates.
- A compromised client private key allows impersonation until revocation.

For human users, passwords or token-based authentication with multi-factor schemes may be more practical. For machines, mTLS is often the best fit.

---

## 6. Post-Handshake Authentication

TLS 1.3 allows a server to request client authentication after the main handshake if the client advertised post_handshake_auth. This replaces some uses of TLS 1.2 renegotiation.

RFC 9325 warns that post-handshake authentication has problems in multiplexed protocols such as HTTP/2, where requests from multiple users may share one connection. The identity in a post-handshake certificate may not be clearly associated with a particular request. Applications should prefer authenticating before the connection is used for user-sensitive operations.

---

## 7. Local Lab Example

Generate a client certificate with a local CA:

```bash
openssl req -newkey rsa:2048 -keyout client-key.pem -out client.csr -nodes -subj "/CN=lab-client"
openssl x509 -req -in client.csr -CA ca-cert.pem -CAkey ca-key.pem -CAcreateserial -out client-cert.pem -days 30
```

Then connect with a client that presents it:

```bash
openssl s_client -connect localhost:8443 -tls1_3 -cert client-cert.pem -key client-key.pem -CAfile ca-cert.pem
```

Objective: create a short-lived client credential and present it to a local server configured to require client certificates. Dependencies: OpenSSL 3.x, a local CA from [[Certificate-Exchange]], and a lab server with `verify_mode` set to require and verify client certificates. Expected output: the handshake completes and the server log identifies `lab-client`. Command flags vary by version. Not executed here. Use only in an isolated lab.

A Python server sets this up with:

```python
import ssl
ctx = ssl.SSLContext(ssl.PROTOCOL_TLS_SERVER)
ctx.load_cert_chain("server-cert.pem", "server-key.pem")
ctx.verify_mode = ssl.CERT_REQUIRED
ctx.load_verify_locations(cafile="ca-cert.pem")
```

The client context loads its certificate with `load_cert_chain` and verifies the server with `create_default_context` or a restricted CA file.

---

## 8. Summary

Mutual TLS adds client certificate authentication to the standard handshake. The client signs the transcript with a role-specific context string, and the server validates the client chain before granting access. It is a strong fit for managed devices and services but requires careful key provisioning, renewal, and revocation.

---

## 9. Worked Example: A Service Mesh Identity

Consider two microservices, an ordering service and a payment service, in a Kubernetes cluster. The platform issues each workload a short-lived X.509 certificate whose subject alternative name identifies the service account, valid for 24 hours. The payment service configures its TLS listener to require client certificates signed by the mesh CA.

When the ordering service connects, its TLS client presents its workload certificate. The payment server validates the chain to the mesh CA, checks that the certificate is within its validity window, verifies the hostname or SPIFFE identifier, and confirms extended key usage permits client authentication. Only then does the application layer see the request. A compromised container that steals the ordering service's private key can impersonate that service until the certificate expires or is revoked, which is why the lifetime is short.

The same design without mTLS would authenticate only the payment server. Any workload in the cluster could connect and call the payment API, relying on network policy alone for isolation. mTLS moves the identity check into the cryptographic handshake, where it cannot be bypassed by an attacker who can route packets.

Two operational details matter. First, the private key should never leave the workload's memory or hardware boundary; if it is written to a shared volume, the identity is no longer bound to one workload. Second, authorization must still map the authenticated identity to permissions. A valid certificate proves that the peer is the ordering service, not that it is allowed to issue refunds.

---

## 10. Security Analysis and Failure Modes

The strongest property of mutual TLS is that both peers prove possession of a private key bound to a validated identity. Because the client's CertificateVerify signature covers the transcript, an attacker cannot reuse a client signature from a different handshake. Because the labels differ for client and server, a server signature cannot be replayed as a client signature.

The main failure is over-trusting the certificate. A certificate issued by a CA your server trusts authenticates the name in that certificate; it says nothing about whether that name should be allowed to perform a particular operation. Applications must keep an authorization layer. A second failure is poor key protection. A client certificate is a bearer credential, and anyone who obtains the private key can act as that client until revocation takes effect.

Revocation is the weakest link in many deployments. Checking a CRL or OCSP responder adds latency and a network dependency, so many services skip it. Short-lived certificates and frequent rotation reduce the window in which a stolen key is useful. Another subtle issue is certificate renewal: a client with a hardcoded pinned server certificate may break when the server rotates keys, so pinning designs need overlap or an update path as described in [[Certificate-Pinning]].

Finally, post-handshake client authentication should be avoided for multiplexed protocols. RFC 9325 warns that associating a post-handshake identity with a particular request is difficult when many requests share one connection. Prefer authenticating before the connection carries user-sensitive traffic.

---

## 11. Troubleshooting and Common Errors

| Symptom | Likely cause | Check |
|---|---|---|
| Server rejects all clients | verify_mode not set or wrong CA loaded | Confirm load_verify_locations points to the issuing CA |
| Client reports unknown CA | Client does not trust the server's CA | Load the correct CA in the client context |
| Handshake fails with bad_certificate | Wrong signature algorithm or key usage | Check digitalSignature and clientAuth EKU |
| Certificate appears empty | Client has no matching certificate | Confirm the client loads its cert and key |
| Connection works without client cert | Server policy is optional, not required | Verify verify_mode is CERT_REQUIRED |
| Post-handshake auth rejected | post_handshake_auth not advertised | Add the extension to the client hello |

When debugging, start by printing the peer certificate on both sides. A server that logs the client subject name on every successful handshake makes policy mistakes obvious. Avoid disabling verification to get a connection working; instead build a local CA and correct certificates, as described in [[TLS-Configuration-and-Testing]].

---

## 12. Frequently Asked Questions

Does mutual TLS replace passwords? No. It authenticates a device or workload, not necessarily a human. If the same certificate is shared by every process on a machine, it proves nothing about which user made a request. Applications that need user identity still need user authentication.

Is a client certificate secret? The certificate itself is public; the private key is secret. An attacker who sees the certificate on the wire learns the identity name but cannot impersonate it without the private key. Nevertheless, client certificate identities leak privacy, so some deployments use short-lived anonymous workload identifiers.

Why not just use API keys? An API key is a bearer secret sent in each request. If it leaks, it can be replayed from anywhere. mTLS proves possession of a private key in a challenge-response exchange, and the key never leaves the device. For machine identities this is a meaningful improvement.

Does mTLS stop compromised applications? Only partially. A compromised process running on the legitimate machine can use its private key. Hardware-backed key storage and per-workload certificates limit the scope, but endpoint compromise is outside the protocol's threat model.

What happens when a client certificate expires? The handshake fails with a certificate-related alert. Renewal must happen before expiry. Short lifetimes reduce the benefit of stealing a key but increase the operational burden of renewal.

Can one certificate be used for both client and server authentication? Technically yes if key usage and extended key usage permit both, but it is poor practice. Separate credentials limit the damage of a compromise and make policy clearer.

Is post-handshake authentication safe? RFC 9325 warns about it in multiplexed protocols. If several requests share a connection, the identity from a post-handshake certificate may not be tied to the right request. Prefer authenticating before use.

Does mTLS hide the client identity from observers? No. In TLS 1.3 the client Certificate message is encrypted with client handshake traffic keys, so a passive observer cannot read it. However, the server sees it, and any application-level identifiers remain visible at higher layers.

---

## 13. Review Questions

1. Name the two TLS 1.3 messages a client sends to authenticate itself and state what each proves. The Certificate message carries the chain; CertificateVerify signs the transcript with the corresponding private key, proving possession.

2. Why does the client CertificateVerify context string differ from the server's? To prevent a signature from one role being accepted in the other, a role-specific domain separator.

3. Where does CertificateRequest appear in the server flight? Before the server's Certificate, so the client knows what credential to prepare.

4. What does an empty certificate_list mean? The client has no suitable certificate. The server decides whether to continue.

5. Why are short-lived certificates useful in a service mesh? They limit the window in which a stolen private key can be used, reducing reliance on revocation.

6. Which authorization step remains after mTLS succeeds? Mapping the authenticated certificate identity to permissions for the requested operation.

---

## 14. Additional Questions

How does a server revoke a client certificate? By publishing a CRL or OCSP response, by removing the certificate from an allowed set, or simply by letting short-lived certificates expire. Short lifetimes are the most reliable option in large fleets because they do not depend on clients checking revocation.

Can mTLS be combined with a PSK? Yes. A PSK can authenticate the resumption, and client certificates can be requested post-handshake if post_handshake_auth was negotiated. For multiplexed protocols, perform client authentication before sending sensitive requests.

What is the cost of a client certificate on the handshake? Larger messages and an extra signature verification. Certificate chains can be compressed with the compress_certificate extension, and ECDSA keys keep signatures small. See [[Certificate-Exchange]].

What if the client has several certificates? The server's CertificateRequest lists acceptable certificate authorities and signature algorithms, and the client selects a matching credential. Browsers may prompt the user; headless services should be configured with a single unambiguous identity.

Does TLS 1.3 encrypt the client certificate? Yes. Both the server and client Certificate messages are protected with the respective handshake traffic keys, so a passive observer cannot read workload identities.

---

## References

- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — IETF, 2018. Original specification, obsoleted by RFC 9846. Accessed 2026-11-24.
- [RFC 9846: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc9846) — IETF, July 2026. Current specification, backward-compatible minor update of RFC 8446. Accessed 2026-11-24.
- [RFC 9325: Recommendations for Secure Use of Transport Layer Security and Datagram Transport Layer Security](https://www.rfc-editor.org/rfc/rfc9325) — IETF, 2022. Accessed 2026-11-24.
- [RFC 5280: Internet X.509 Public Key Infrastructure Certificate and Certificate Revocation List Profile](https://www.rfc-editor.org/rfc/rfc5280) — IETF, 2008. Accessed 2026-11-24.
- [NIST SP 800-63B: Digital Identity Guidelines, Authentication and Authenticator Management](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-63b.pdf) — NIST, 2017. Accessed 2026-11-24.
- [Python ssl documentation](https://docs.python.org/3/library/ssl.html) — Python Software Foundation, current. Accessed 2026-11-24.
