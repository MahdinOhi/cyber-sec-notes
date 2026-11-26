---
title: API TLS
aliases:
  - TLS for APIs
  - API Transport Security
tags:
  - web-security
  - api
  - tls
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# API TLS

> [!info]+ Key idea
>
> Transport Layer Security (TLS) protects API traffic in transit. It encrypts data, proves the server identity, and can prove the client identity with mutual TLS. Every API request should travel over TLS. Plaintext traffic exposes tokens and data to any observer on the path. TLS is necessary but not sufficient. It does not authorize actions.

## 1. Fundamentals: why APIs need TLS

Transport Layer Security (TLS) is a cryptographic protocol that provides confidentiality, integrity, and authentication for network communication. Confidentiality means an observer cannot read the data. Integrity means an attacker cannot change it without detection. Authentication means the client can prove it is talking to the expected server.

An API carries sensitive material. Tokens travel in headers. Private data travels in responses. Without TLS, anyone on the network path can read both. This includes other users on the same wireless network, a compromised router, or an internal service with network access. Encryption removes that exposure.

TLS also protects the server from impersonation. A certificate links a public key to a host name. The client validates the certificate chain and the host name before sending data. Without that check, an attacker can run a fake server and collect credentials.

> [!note]+ Terminology
>
> TLS is Transport Layer Security, the successor to Secure Sockets Layer (SSL). A certificate is a signed document that binds a public key to a host name. A certificate authority (CA) is a trusted issuer of certificates. A cipher suite is the set of algorithms used for a TLS connection. Forward secrecy means that a stolen long-term key cannot decrypt past sessions. Mutual TLS means both sides present certificates.

### 1.1 Verified standard status

The current specification for TLS version 1.3 is RFC 9846, published in July 2026. It obsoletes RFC 8446, which was the earlier TLS 1.3 specification. When discussing TLS 1.3 details, refer to RFC 9846 as the current document and mention RFC 8446 as the older one. This status was verified on 2026-11-26. The note [[TLS-1.3-Handshake]] in the web fundamentals chapter explains the handshake in depth.

### 1.2 HTTPS and APIs

HTTPS is HTTP carried over TLS. An API URL should use `https://`. A server that accepts plaintext HTTP should redirect to HTTPS, but a redirect is not enough for API clients because the first request already leaks the credential. The correct control is to refuse plaintext entirely in production. HTTP Strict Transport Security (HSTS), covered in [[HSTS]], tells browsers to use HTTPS only. HSTS helps browsers but not non-browser API clients.

## 2. Architecture and technical internals

### 2.1 What TLS provides

```mermaid
flowchart LR
  A["Client and server negotiate TLS version"] --> B["Server sends certificate chain"]
  B --> C["Client validates chain and hostname"]
  C --> D["Both sides derive session keys"]
  D --> E["HTTP request encrypted with session keys"]
  E --> F["Server decrypts and processes request"]
  F --> G["Encrypted response returns"]
```

The figure shows the essentials. The client validates the certificate before sending any HTTP data. Session keys are derived from the handshake. Every request and response is encrypted with those keys. A common error is to disable certificate validation in a test client and leave it disabled in production.

### 2.2 Certificate validation

A client must check three things.

1. The certificate chain ends at a trusted certificate authority.
2. The certificate is valid for the host name in the URL.
3. The certificate is within its validity period and not revoked.

Skipping any check allows impersonation. Many API libraries have a `verify` option. It must stay enabled. The note [[Certificate-Validation]] explains the process in detail.

### 2.3 Mutual TLS

Mutual TLS (mTLS) requires the client to present a certificate as well as the server. The server validates the client certificate against a trusted authority. The client identity can then be derived from the certificate instead of a token. This is common in service-to-service communication and service meshes. The note [[Mutual-TLS]] explains the exchange. The note [[Service-Meshes]] explains how meshes issue and rotate certificates automatically.

mTLS is strong but operationally heavy. Certificates must be issued, distributed, rotated, and revoked. A compromised client certificate is hard to revoke quickly without a good validation endpoint.

### 2.4 TLS versions and configuration

Modern deployments should use TLS 1.2 or TLS 1.3. TLS 1.3 removed outdated algorithms and reduces handshake round trips. Older versions such as TLS 1.0 and 1.1 are deprecated and should be disabled. Cipher suites should use authenticated encryption such as AES-GCM or ChaCha20-Poly1305. The note [[TLS-Misconfigurations]] lists common errors.

## 3. Security analysis

### 3.1 Attack surface

The TLS surface for an API includes:

- Endpoints that still accept plaintext HTTP.
- Clients with certificate verification disabled.
- Weak protocol versions or cipher suites.
- Expired or misissued certificates.
- Missing host name checks.
- Internal traffic assumed to be safe without TLS.
- Termination points where TLS ends and plaintext continues.

The last point matters in layered architectures. A gateway may terminate TLS and forward plaintext to a backend on an internal network. That internal segment is then unprotected. The note [[Reverse-Proxies-API]] explains the architecture. Mutual TLS on the internal hop closes the gap.

### 3.2 Root causes

TLS failures come from five causes.

1. A service is deployed with TLS disabled for convenience.
2. A test client sets `verify=false` and the setting reaches production.
3. A certificate expires because nobody tracks renewal.
4. Internal traffic is trusted without encryption.
5. A gateway terminates TLS and the backend hop is plaintext.

The fixes are enforced TLS at deployment, verification enabled by default, certificate monitoring, encryption on internal hops, and mutual TLS where appropriate.

> [!warning]+ Common mistake
>
> A frequent mistake is to treat an internal network as trusted. An attacker who compromises one service can observe traffic to others. Tokens sent in plaintext internally can be replayed. Encrypt internal API calls as well as public ones.

### 3.3 Impact

Without TLS, an attacker can read tokens and data and can modify responses. A stolen token can be replayed. Modified responses can inject malicious content into a client. With mutual TLS misconfiguration, an attacker may impersonate a service and call internal endpoints.

### 3.4 Detection and prevention

Detection includes scanning deployed endpoints for plaintext availability, monitoring certificate expiry, and checking client configuration for disabled verification. Prevention follows these steps.

1. Require TLS on every endpoint and refuse plaintext.
2. Keep certificate verification enabled in all clients.
3. Use TLS 1.2 or 1.3 with strong cipher suites.
4. Monitor expiry and automate renewal.
5. Encrypt internal hops, using mutual TLS where identity matters.
6. Apply HSTS for browser clients.
7. Test configuration with TLS assessment tools in the testing domains, using path text such as `08-Penetration-Testing/` for other domains.

## 4. Practical implementation

All examples use localhost. Illustrative output is labelled.

### 4.1 Insecure and secure Python requests

```python
# INSECURE: certificate verification disabled
import requests
requests.get('https://api.local/data', verify=False)
```

This call accepts any certificate, so an attacker can impersonate the server. It also emits a warning that teams often silence. The secure version keeps verification on.

```python
# SECURE: verification enabled with a local development CA
import requests

CA_BUNDLE = './dev-ca.pem'
response = requests.get('https://api.local/data', verify=CA_BUNDLE, timeout=5)
response.raise_for_status()
print(response.json())
```

This version validates the server certificate against a local development certificate authority bundle and sets a timeout. Install with `pip install requests`. The host name `api.local` must resolve in the local environment. A common error is to point the CA bundle at the server certificate instead of the issuing authority. Illustrative output is the JSON body returned by the service. This output is not captured evidence.

### 4.2 Enforcing HTTPS in Express.js

```javascript
const express = require('express');
const fs = require('https');

const app = express();

app.use((req, res, next) => {
  if (req.headers['x-forwarded-proto'] && req.headers['x-forwarded-proto'] !== 'https') {
    return res.status(403).json({ error: 'https required' });
  }
  next();
});

const options = {
  key: fs.readFileSync('localhost-key.pem'),
  cert: fs.readFileSync('localhost-cert.pem'),
  minVersion: 'TLSv1.2'
};

https.createServer(options, app).listen(3443, '127.0.0.1');
```

This code sets a minimum TLS version and listens locally with a development certificate. The middleware checks a forwarding header, which must be set only by a trusted proxy. An insecure alternative listens with `http.createServer` and no check. A common error is trusting `X-Forwarded-Proto` from any client, which lets an attacker spoof it. Generate a local certificate with `openssl req -x509 -newkey rsa:2048 -nodes -keyout localhost-key.pem -out localhost-cert.pem -days 30 -subj '/CN=localhost'`.

### 4.3 Inspecting a local certificate with openssl

```bash
openssl s_client -connect localhost:3443 -CAfile dev-ca.pem -servername localhost
```

This command opens a TLS connection to the local service and validates it against a development certificate authority. The `-connect` flag sets the address, `-CAfile` supplies the trust anchor, and `-servername` sets the host name for validation. A common error is omitting `-servername`, which can hide a host name mismatch. The output shows the certificate chain and the verification result. This output is not captured evidence.

## 5. Advanced topics

### 5.1 TLS termination and re-encryption

A load balancer or gateway often terminates TLS. The internal hop to the backend may use a second TLS connection. This is called re-encryption. It preserves confidentiality end to end. Without it, plaintext crosses the internal network. The note [[API-Gateways]] explains gateway placement.

### 5.2 Certificate automation

Certificate expiry causes outages and tempting workarounds such as disabling verification. Automated issuance and renewal remove the problem. ACME is a protocol for automated certificate management. A development environment can use a local certificate authority. A production environment should monitor expiry and renew well before the deadline.

### 5.3 Forward secrecy and key management

Forward secrecy ensures that a stolen long-term private key cannot decrypt recorded past sessions. TLS 1.3 uses ephemeral key exchange by default. The note [[Forward-Secrecy]] explains the property. Private keys must be stored with restricted permissions or in a hardware module. A leaked key enables impersonation until revocation.

### 5.4 Research and current practice

Research on TLS deployment focuses on misconfiguration, deprecated versions, and certificate validation errors in client libraries. Scanning tools identify weak ciphers and expired certificates. Because RFC 9846 is the current TLS 1.3 specification as of 2026, teams should check which version their libraries implement. The note [[TLS-Downgrade-Protection]] explains how clients resist forced downgrades.

> [!important]+ Key takeaway
>
> Encrypt every API request with TLS and refuse plaintext. Validate certificates and host names; never disable verification outside a controlled lab. Use TLS 1.2 or 1.3 with strong suites. Encrypt internal hops too, and use mutual TLS when a service identity must be proven. TLS protects the channel, not the action. Authorization still runs on every request.

## 6. Summary

TLS gives API traffic confidentiality, integrity, and server authentication. TLS 1.3 is currently specified by RFC 9846, which obsoleted RFC 8446 in July 2026. Clients must validate the certificate chain, host name, and validity period. Mutual TLS proves the client identity with a certificate and is common in service meshes. Common failures include plaintext endpoints, disabled verification, expired certificates, and unencrypted internal hops. Python, Express.js, and openssl examples show secure local configuration.

## 7. Deployment checklist

Before an API goes live, confirm that every public address redirects or refuses plaintext, that all client libraries have verification enabled, and that the certificate chain is complete. Check that the minimum protocol version is TLS 1.2 or higher and that obsolete ciphers are disabled. Confirm that internal hops between gateway and backend are encrypted. Set an alert for certificate expiry with enough lead time to renew. Finally, test from a client that deliberately presents an invalid certificate and confirm the connection is rejected.

## 7. Extended analysis: TLS across the whole request path

TLS is easy to configure at the public edge and easy to forget everywhere else. A modern request often crosses several links. A browser connects to a content delivery network, which connects to a gateway, which connects to a service, which calls another service. TLS must protect each link or the plaintext exists somewhere. The note [[Content-Delivery-Networks]] explains the first hop, and [[Reverse-Proxies-API]] explains the gateway hop.

At each termination point, a component decrypts the traffic. That component becomes a trust boundary. It must be hardened, patched, and monitored. A gateway that terminates TLS and forwards plaintext over an internal network creates a segment where any observer can read tokens. Re-encryption closes that segment. Mutual TLS on the internal hop also proves the identity of both services, which supports the controls in [[Service-to-Service-Authorization]].

> [!warning]+ Verified standard detail
>
> RFC 9846, published in July 2026, is the current specification for TLS 1.3 and obsoletes RFC 8446. A team reviewing library support should check which document its implementation follows. This status was verified on 2026-11-26. The note [[TLS-1.3-Handshake]] explains the handshake in the fundamentals chapter.

Certificate management is an operational discipline. A certificate has a validity period, a chain, and a set of host names. A missing intermediate certificate causes validation failures in some clients but not others, which makes the problem hard to diagnose. An expired certificate causes an outage and tempts an operator to disable verification as a quick fix. Automated renewal and expiry alerts remove both pressures. A local development certificate authority can mimic the production setup for testing.

The following commands build a local certificate authority and a server certificate for a lab. They are illustrative and use localhost only.

```bash
openssl req -x509 -newkey rsa:2048 -nodes -days 30 -keyout ca-key.pem -out ca-cert.pem -subj '/CN=Local Dev CA'
openssl req -newkey rsa:2048 -nodes -keyout server-key.pem -out server.csr -subj '/CN=localhost'
openssl x509 -req -in server.csr -CA ca-cert.pem -CAkey ca-key.pem -CAcreateserial -out server-cert.pem -days 30
openssl verify -CAfile ca-cert.pem server-cert.pem
```

The first command creates a self-signed certificate authority. The second creates a server key and a signing request. The third signs the request with the local authority. The fourth verifies the chain. A common error is omitting the subject alternative name when a client validates a host name. Modern clients rely on that extension rather than the common name. Add `-addext 'subjectAltName=DNS:localhost'` to the signing request for strict validation.

A TLS test plan covers more than a successful connection. Try an expired certificate, a certificate for a different host name, an unknown certificate authority, and a client with verification disabled. A secure service rejects the first three. The fourth is a client-side problem that the service cannot detect, so it must be caught in client configuration review. The note [[Certificate-Validation]] explains each check.

| Check | Secure behaviour | Failure if omitted |
|---|---|---|
| Chain to trusted authority | Connection succeeds only for known issuers | Impersonation by any certificate holder |
| Host name match | Certificate must cover the URL host | Man in the middle with a valid certificate |
| Validity window | Expired certificates rejected | Stale credentials accepted |
| Minimum version | TLS 1.2 or 1.3 only | Deprecated protocol weaknesses |
| Cipher suites | Authenticated encryption only | Weak or broken algorithms |
| Internal hops | Encrypted and authenticated | Plaintext tokens on internal network |

A final point is that TLS does not replace application security. An encrypted connection to a vulnerable endpoint is still a vulnerable endpoint. Authentication, authorization, validation, and logging all run after decryption. The note [[REST-API-Authorization]] explains why those checks remain necessary.

## 8. Final considerations

A final operational point is that TLS configuration drifts. A library upgrade may enable a deprecated protocol, a certificate renewal may drop a subject alternative name, and a new service may be deployed with a plaintext port. Continuous scanning catches these changes. A scanner can check for plaintext availability, weak ciphers, expired certificates, and host name mismatches from a local test host. Record the results and treat a regression as a deployment failure.

Client configuration deserves equal attention. A developer may disable verification to work around a certificate problem and leave the setting in a shared configuration file. A code review should search for `verify=False`, `rejectUnauthorized: false`, and similar options. Each occurrence must have a documented reason and a localhost-only scope. A production client with verification disabled makes every other TLS control meaningless.

The last principle is layering. TLS protects the channel, tokens protect identity, authorization protects actions, and logging makes abuse visible. None of these replaces another. A service that has strong TLS but no authorization still leaks data. A service with perfect authorization but plaintext transport leaks tokens. Build all layers and test each one.

## Closing analysis

Transport security is a foundation, not a complete defence. A service with perfect TLS but no authorization still leaks data to any authenticated user. A service with perfect authorization but plaintext transport leaks tokens to any observer. Both layers are required, and each must be tested independently.

A final checklist covers the common gaps. Confirm that no public address accepts plaintext. Confirm that every client has certificate verification enabled. Confirm that the minimum protocol version is current. Confirm that internal hops are encrypted. Confirm that certificate expiry is monitored. Confirm that a client with an invalid certificate is rejected. Each check has a direct test that can run locally.

The verified standard status is worth repeating. RFC 9846 is the current TLS 1.3 specification as of July 2026 and obsoletes RFC 8446. A team that reviews library support should check which version it implements. This status was verified on 2026-11-26. The note [[TLS-Architecture]] in the fundamentals chapter explains how TLS fits into the wider protocol stack.

## References

- [RFC 9846: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc9846) - Internet Engineering Task Force. 2026. Accessed 2026-11-26.
- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) - Internet Engineering Task Force. 2018. Accessed 2026-11-26.
- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110) - Internet Engineering Task Force. 2022. Accessed 2026-11-26.
- [OWASP Transport Layer Protection Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Transport_Layer_Protection_Cheat_Sheet.html) - OWASP. Accessed 2026-11-26.
- [Mozilla: TLS configuration recommendations](https://wiki.mozilla.org/Security/Server_Side_TLS) - Mozilla. Accessed 2026-11-26.
- [Requests documentation: SSL certificates](https://requests.readthedocs.io/en/latest/user/advanced/#ssl-cert-verification) - Requests project. Accessed 2026-11-26.
- [Node.js https module documentation](https://nodejs.org/api/https.html) - Node.js project. Accessed 2026-11-26.
- [OpenSSL s_client documentation](https://docs.openssl.org/master/man1/openssl-s_client/) - OpenSSL project. Accessed 2026-11-26.
