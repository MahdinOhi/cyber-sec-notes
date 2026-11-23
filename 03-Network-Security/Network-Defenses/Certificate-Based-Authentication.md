---
title: Certificate-Based Authentication
aliases:
  - Client Certificate Authentication
  - Mutual TLS and Certificate Identity
tags:
  - network-security
  - pki
  - tls
  - identity
type: defense-technique
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Certificate-Based Authentication

> [!info]+ Key idea
>
> Certificate-based authentication proves identity with a private key and a signed X.509 certificate instead of a password. In mutual TLS both sides present certificates, which gives strong, phishing-resistant authentication for users, devices, and services.

## Why certificates instead of passwords

Passwords can be phished, guessed, reused, and replayed. A private key cannot be guessed, and in mutual TLS (mTLS) the client proves possession of it by signing handshake data. A stolen certificate without the private key is useless, and a private key stored in a Trusted Platform Module (TPM) or secure enclave cannot be copied.

Certificates are also a natural fit for device identity. A laptop, server, or network device can hold a certificate issued by the organization, and policy can refer to that identity rather than to an IP address. This is a building block of [[Zero-Trust-Network-Architecture]] and [[NAC-Implementation]].

The foundation is X.509, profiled for internet use in RFC 5280. [[TLS]] explains the handshake that carries the certificate; this note focuses on authentication, lifecycle, and operations.

## What a client certificate contains

A certificate binds an identity to a public key. The fields a verifier examines include:

| Field | Example | Purpose |
|---|---|---|
| Subject | `CN=lab-laptop-0142,O=Lab` | Identity of the holder |
| Subject Alternative Name | `DNS:laptop.lab.local` or URI | Modern identity field; preferred over CN |
| Issuer | `CN=Lab-Issuing-CA` | Who signed it |
| Serial number | unique value | Revocation and audit reference |
| Validity | notBefore, notAfter | Time window |
| Public key | RSA or ECDSA key | Used to verify the signature |
| Key Usage | `digitalSignature` | Permitted key operations |
| Extended Key Usage | `clientAuth` | Permits use as a client certificate |
| Authority Key Identifier | key ID | Links to the issuing CA |
| Basic constraints | `CA:FALSE` | Prevents an end-entity cert from acting as a CA |

Two common errors come from these fields. A certificate with only `serverAuth` in Extended Key Usage will be rejected as a client certificate, and a certificate whose identity is only in the Common Name may be rejected by modern verifiers that require a Subject Alternative Name.

## How mutual TLS works

In ordinary TLS the server presents a certificate and the client validates it. In mTLS the server also sends a `CertificateRequest` message listing acceptable certificate authorities, and the client must respond with a certificate and a signature over the handshake transcript.

```mermaid
sequenceDiagram
    participant C as Client with cert and key
    participant S as Server requiring mTLS

    C->>S: ClientHello with TLS 1.3, ALPN, key share
    S->>C: ServerHello, certificate, CertificateRequest, CertificateVerify, Finished
    C->>C: Validate server chain, name, EKU, revocation
    C->>S: Client certificate, CertificateVerify (signs transcript), Finished
    S->>S: Validate client chain, EKU=clientAuth, revocation
    S->>C: Application data permitted
    Note over S: If validation fails, handshake is aborted before application data
```

The order matters for troubleshooting. With TLS 1.3, the client certificate is sent late in the handshake, after the server has finished its flight. A failure therefore appears as a handshake abort after the server response, not as an immediate error. Packet captures show the `CertificateRequest` from the server and whether the client supplied a certificate in response.

Validation on the server includes building a chain to a trusted root, checking signatures and validity times, checking that the Extended Key Usage permits client authentication, and checking revocation through CRL or OCSP. All of these must pass; a valid chain with an expired leaf is still a failure.

## Server-side configuration example

Assume an nginx server in a lab that requires client certificates signed by the lab CA.

```nginx
# /etc/nginx/sites-available/lab-mtls (lab extract)
server {
    listen 443 ssl;
    server_name secure.lab.local;
    ssl_certificate     /etc/ssl/certs/server-chain.pem;
    ssl_certificate_key /etc/ssl/private/server.key;
    ssl_client_certificate /etc/ssl/certs/lab-ca.pem;
    ssl_verify_client on;
    ssl_verify_depth 2;
    location / { proxy_pass http://127.0.0.1:8080; }
}
```

`ssl_client_certificate` names the CA used to verify clients, and `ssl_verify_client on` requires a valid certificate. With `optional` instead, the server would accept clients without a certificate, which weakens the control. `ssl_verify_depth` limits chain length. Verify with `sudo nginx -t` then reload. Check with curl:

```bash
# Purpose: test mTLS against a lab server (Ubuntu 24.04)
curl -sS --cacert /etc/ssl/certs/lab-ca.pem \
  --cert /etc/ssl/certs/client.pem --key /etc/ssl/private/client.key \
  https://secure.lab.local/
```

Expected output is the application response. Without the client certificate, curl should receive an nginx error such as `400 Bad Request` or `403 Forbidden`. Common errors are `certificate verify failed` (wrong CA or expired server certificate), `SSL certificate problem` (client chain not trusted by server), and `no required SSL certificate was sent` (client did not send one, often because the CA name did not match the server's accept list).

> [!warning]+ Access-affecting configuration
>
> Enabling `ssl_verify_client on` on a service that administrators use can lock them out instantly. Add a break-glass path such as a console or a separate management listener, keep the previous configuration as a backup, and test with one lab client before enforcing. Roll back by restoring the previous nginx configuration and reloading.

## 802.1X and EAP-TLS

[[NAC-Implementation]] introduced 802.1X roles: supplicant, authenticator, and RADIUS server. EAP-TLS (RFC 5216, updated for TLS 1.3 by RFC 9190) uses certificates on both the supplicant and the server. The RADIUS server validates the client certificate and returns an authorization result, which may include a VLAN assignment.

The advantage over PEAP with passwords is that there is no password to phish or replay. The cost is operational: every device needs a certificate, the supplicant must have access to the private key, and revocation must be handled when a device is lost. On Windows this is usually managed through Group Policy and auto-enrolment; on Linux, NetworkManager can use a client certificate and key as shown in [[NAC-Implementation]].

A typical lab NetworkManager configuration uses `802-1x.eap tls`, `802-1x.client-cert`, `802-1x.private-key`, and `802-1x.ca-cert`. Verify authentication at the switch and in RADIUS logs, not just from the client's connection status.

## Lifecycle, revocation, and device identity

A certificate is useful only while its lifecycle is managed. The stages are:

1. Enrolment: the device generates a key and sends a certificate signing request. ACME (RFC 8555) automates this for servers; SCEP and EST are common for devices. The private key should never leave the device.
2. Distribution: certificates and trust anchors are deployed through MDM or configuration management.
3. Renewal: short lifetimes with automatic renewal reduce the value of a stolen key. Track expiry dates centrally.
4. Revocation: when a device is lost or a key is compromised, the CA revokes the certificate. RFC 5280 defines Certificate Revocation Lists; OCSP (RFC 6960) provides online status queries, and stapling lets the server deliver a signed OCSP response during the handshake.
5. Rotation and destruction: retire old keys and remove trust anchors when a CA is decommissioned.

Revocation checking has an operational trap. If a validator requires a fresh OCSP response and the OCSP responder is unreachable, authentication fails for everyone. Decide explicitly whether a failed revocation check fails closed or open, monitor responder availability, and test the behaviour. [[DNS-over-HTTPS]] mentions a related bootstrapping deadlock where certificate status checks need DNS before DNS is available.

Device identity works best when a certificate is tied to hardware. A TPM-backed key cannot be exported, so a cloned disk does not clone the identity. Inventory records should map certificate serial numbers to physical assets.

## Detection and common errors

Signals worth monitoring:

- spikes in TLS handshake failures or expired-certificate errors;
- client certificates presented from unexpected subnets;
- OCSP or CRL fetch failures;
- multiple devices presenting the same client certificate, which suggests key sharing or cloning;
- certificates nearing expiry without renewal.

| Symptom | Likely cause | Remedy |
|---|---|---|
| Client certificate rejected | Wrong EKU, missing intermediate, expired | Inspect with `openssl x509`, fix chain |
| Server certificate rejected by client | Wrong CA or name mismatch | Install correct CA, check SAN |
| Handshake succeeds but access denied | Certificate valid but policy denies identity | Check application authorisation rules |
| Revocation check times out | OCSP or CRL endpoint unreachable | Fix path, consider stapling |
| Certificate not sent at all | Server accept list excludes issuing CA | Include the CA in the accept list |

Verification commands:

```bash
# Purpose: inspect and verify a lab client certificate (Ubuntu 24.04)
openssl x509 -in client.pem -noout -subject -issuer -dates -ext extendedKeyUsage
openssl verify -CAfile /etc/ssl/certs/lab-ca.pem -purpose sslclient client.pem
```

Expected output (illustrative, OpenSSL 3.x) shows the subject and issuer, validity dates, `TLS Web Client Authentication` in the extensions, and `client.pem: OK` from the verify command. On Windows, `certutil -store My` lists the user store and `Get-ChildItem Cert:\LocalMachine\My` does the same in PowerShell. Use these to confirm the certificate actually exists on the host, because a missing client certificate is a frequent cause of failure.

## Enterprise deployment

At scale, certificate authentication is deployed through templates and automation. Short-lived certificates, central inventory, and automatic renewal reduce the risk of stale credentials. Services should validate chain, name, usage, and revocation consistently rather than relying on one application's defaults. Integration with identity systems lets policy refer to user or device groups while the certificate provides the cryptographic proof. [[Secure-Remote-Access]] and [[Zero-Trust-Network-Architecture]] show where this fits in a broader design.

## Design patterns and trade-offs

Certificate authentication can identify a user, a device, or a service, and the right choice depends on what policy needs to express.

| Pattern | Identity bound to certificate | Strength | Operational cost |
|---|---|---|---|
| Per-user client certificate | Person | Survives device changes | Must handle leavers and role changes |
| Per-device certificate | Machine | Resists credential sharing | Must handle repairs and replacements |
| Per-service certificate | Application instance | Strong service-to-service identity | Requires automation at scale |
| Short-lived certificate | Any of the above | Limits value of theft | Requires reliable automated renewal |

Most enterprises use a combination: a device certificate for network access and a user certificate or session token for applications. A hardware-backed key is preferable where available, because it prevents cloning. Short lifetimes, such as hours or days, reduce the window of exposure but make renewal infrastructure critical; if the issuance service is unavailable, no new sessions can start. That dependency should be tested before shortening lifetimes.

Trust hierarchy also matters. A single root with an issuing CA is simple but creates a large blast radius if the issuing CA is compromised. Separate CAs for users, devices, and services allow different policies and lifetimes. Cross-signing and CA migration need careful planning because clients must trust both old and new chains during the transition.

## Failure scenarios and recovery

| Failure | Symptom | Response |
|---|---|---|
| Issuance service down | New devices cannot authenticate | Use break-glass enrollment or temporary credentials |
| Revocation endpoint unreachable | All authentications fail if failing closed | Fix path or use stapling; document the choice |
| Clock skew | Valid certificates rejected | Enforce NTP on all endpoints and servers |
| Key compromised | Attacker can impersonate identity | Revoke immediately, issue replacement, audit use |
| CA private key compromised | Entire PKI untrustworthy | Revoke CA, rebuild hierarchy, reissue all certificates |

The last scenario is the reason CA keys are stored offline or in a hardware security module, and why CAs are kept short-lived in the chain. [[Secure-Remote-Access]] and [[NAC-Implementation]] show where certificate failures would interrupt access, which is why each needs a documented recovery path.

## Names and constraints

A valid chain is not enough: the verifier must also check that the certificate names the right identity. For a server this is normally a DNS name in the Subject Alternative Name; for a client it may be a user principal name, an email address, or a URI. Modern verifiers ignore the Common Name when a SAN is present, so a certificate with a correct CN but no SAN will fail. Wildcards are permitted only in limited positions, and a wildcard cannot match multiple labels.

Name constraints in a CA certificate can restrict the namespaces that subordinate certificates may assert, which is useful when a private CA should issue only names under `lab.local`. Key usage and extended key usage combine with name constraints: a certificate may be issued for the right name but still be rejected because it lacks `clientAuth` or because the basic constraints extension incorrectly marks it as a CA. When debugging, inspect the whole chain with `openssl x509 -text` on each certificate, not just the leaf.

## Verification checklist

1. Confirm both ends validate certificates, not just present them.
2. Confirm the client certificate has `clientAuth` extended key usage.
3. Confirm chain, name, validity, and revocation checks all pass.
4. Confirm a revoked or expired certificate is rejected.
5. Confirm a break-glass path exists if certificate authentication fails.
6. Confirm failures are logged and monitored.

## References

- [RFC 5280: Internet X.509 Public Key Infrastructure Certificate and Certificate Revocation List (CRL) Profile](https://www.rfc-editor.org/rfc/rfc5280) — IETF, May 2008. Accessed 2026-11-24.
- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — IETF, August 2018. Accessed 2026-11-24.
- [RFC 5216: The EAP-TLS Authentication Protocol](https://www.rfc-editor.org/rfc/rfc5216) — IETF, March 2008. Accessed 2026-11-24.
- [RFC 9190: EAP-TLS 1.3](https://www.rfc-editor.org/rfc/rfc9190) — IETF, February 2022. Accessed 2026-11-24.
- [RFC 6960: X.509 Internet Public Key Infrastructure Online Certificate Status Protocol - OCSP](https://www.rfc-editor.org/rfc/rfc6960) — IETF, June 2013. Accessed 2026-11-24.
- [RFC 8555: Automatic Certificate Management Environment (ACME)](https://www.rfc-editor.org/rfc/rfc8555) — IETF, March 2019. Accessed 2026-11-24.
- [RFC 7030: Enrollment over Transport (EST)](https://www.rfc-editor.org/rfc/rfc7030) — IETF, October 2013. Accessed 2026-11-24.
- [nginx Documentation: ngx_http_ssl_module](https://nginx.org/en/docs/http/ngx_http_ssl_module.html) — nginx, current. Accessed 2026-11-24.
