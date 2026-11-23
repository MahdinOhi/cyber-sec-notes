---
title: Certificate Management
aliases:
  - X.509 Certificate Lifecycle
  - PKI Certificate Operations
tags:
  - system-security
  - secure-configuration
  - certificates
  - pki
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Certificate Management

> [!info]+ Key idea
>
> Certificate management is the full lifecycle of X.509 certificates: requesting, issuing, deploying, renewing, revoking, and inventorying them, while protecting the private keys. A certificate can be configured perfectly and still cause an outage if it expires or is revoked, so lifecycle discipline matters as much as cipher choice.

## Version assumptions

Assume OpenSSL 3.0.13 on Ubuntu 24.04 and certbot 2.x for ACME, or the equivalent Windows certificate store on Server 2022. Command flags differ between OpenSSL 1.1 and 3.x. Check with `openssl version` and `certbot --version`.

> [!warning]+ Options differ by version
>
> This note covers certificate operations and lifecycle, not the TLS handshake, which is explained in the networking domain note `01-Networking-Fundamentals/Protocols/TLS.md`. Do not copy OpenSSL commands between major versions without checking the manual, because subcommands and default formats have changed.

## What an X.509 certificate contains

An X.509 certificate binds an identity to a public key and is signed by a certificate authority (CA). Key fields include:

- Subject: who the certificate identifies, including the common name and subject alternative names (SANs).
- Issuer: the CA that signed it.
- Public key: the key corresponding to the private key held by the server.
- Validity period: not-before and not-after dates.
- Extensions: SAN, key usage, extended key usage, basic constraints, and authority information access pointing to OCSP.
- Signature: the CA's signature over the certificate.

Modern clients rely on the SAN extension rather than the common name. A certificate without the correct SAN will fail validation even if the common name matches.

## The lifecycle

The diagram shows the stages a certificate moves through and the feedback from monitoring.

```mermaid
flowchart TD
    A["Generate key and CSR"] --> B["Submit to CA or ACME"]
    B --> C["Validate identity and issue certificate"]
    C --> D["Deploy cert and chain to service"]
    D --> E["Monitor expiry and revocation"]
    E --> F{"Near expiry?"}
    F -->|Yes| G["Renew and redeploy"]
    F -->|No| H{"Compromised or misissued?"}
    H -->|Yes| I["Revoke and issue replacement"]
    H -->|No| E
    G --> D
    I --> B
```

The important detail is that renewal is a normal loop, while revocation is an exceptional path that returns to issuance. Both must be rehearsed. Monitoring is the input that tells you which path to take.

## Issuance: before and after

INSECURE example, a self-signed certificate with a weak key and no SAN:

```bash
# Insecure: 1024-bit RSA, no SAN, no expiry planning
openssl req -x509 -newkey rsa:1024 -nodes \
  -keyout /etc/ssl/lab/lab.key -out /etc/ssl/lab/lab.crt \
  -days 3650 -subj "/CN=lab.example.test"
```

Why it is insecure: a 1024-bit RSA key is too small; self-signed certificates are not trusted by clients; a 10-year lifetime makes rotation unlikely; and no SAN means modern clients reject it.

SECURE replacement using an ACME CA such as Let's Encrypt:

```bash
# Secure: ACME-issued certificate with SAN, automated renewal
sudo apt install certbot python3-certbot-nginx
sudo certbot --nginx -d lab.example.test --agree-tos -m lab-admin@example.test
# Check the certificate details
openssl x509 -in /etc/letsencrypt/live/lab.example.test/cert.pem -noout -text | grep -A2 'Subject Alternative Name'
# Test automatic renewal
sudo certbot renew --dry-run
```

What changed and why:

- ACME (Automatic Certificate Management Environment) automates validation and issuance, removing manual errors.
- The CA-issued certificate is trusted by clients and contains the requested SAN.
- Let's Encrypt certificates are valid for 90 days, which encourages automation and limits the damage of a leaked key.
- `certbot renew --dry-run` verifies that renewal works without actually renewing.

Required privileges: root for installation and for writing to `/etc/letsencrypt`. Expected result: the SAN line shows `lab.example.test`, and the dry run reports success. Common errors: port 80 or 443 not reachable for the HTTP-01 challenge, or DNS not pointing to the host.

For an internal CA, a CSR-based flow is used:

```bash
# Generate a strong private key and a CSR for the CA to sign
openssl req -new -newkey rsa:3072 -nodes \
  -keyout /etc/ssl/lab/lab.key -out /etc/ssl/lab/lab.csr \
  -subj "/CN=lab.example.test" \
  -addext "subjectAltName=DNS:lab.example.test,DNS:www.lab.example.test"
```

The `-addext` flag adds the SAN extension to the request so the CA can include it. The resulting CSR is submitted to the CA; do not copy it into documentation if it contains internal identifiers.

## Private key protection

The private key is the secret that proves ownership. If it leaks, an attacker can impersonate the server until the certificate is revoked.

Rules for private keys:

- Restrict permissions: `chmod 600` and root ownership for service keys.
- Never place a private key in source control, a container image, or a configuration backup that is broadly readable. Use [[Secrets-Management]] patterns instead.
- Prefer keys held in a hardware security module (HSM), a Trusted Platform Module (TPM), or a cloud key management service where practical.
- Use separate keys per service so one compromise does not affect all certificates.
- Generate keys on the host where they will be used when possible, so the private key never traverses a network.

INSECURE example:

```bash
# Insecure: world-readable private key in a shared directory
chmod 644 /etc/ssl/lab/lab.key
```

SECURE replacement:

```bash
# Secure: root-owned, owner-only, verified
sudo chown root:root /etc/ssl/lab/lab.key
sudo chmod 600 /etc/ssl/lab/lab.key
stat -c '%a %U %G %n' /etc/ssl/lab/lab.key
```

Expected result: `600 root root`. Common error: the service user cannot read the key after tightening permissions. On Linux, grant access through a group or capabilities rather than making the key world-readable.

## Renewal and deployment

Renewal should be automatic and monitored. A certificate that expires causes immediate client failures. Use a timer or scheduled task, test the renewal command, and alert when fewer than 30 days remain.

Deployment means installing the certificate, the intermediate chain, and the key, then reloading the service. For nginx the full chain is provided in `ssl_certificate`; for Apache, `SSLCertificateChainFile` or a combined file is used. [[TLS-Configuration]] shows the directives. After deployment, verify with:

```bash
echo | openssl s_client -connect lab.example.test:443 -servername lab.example.test 2>/dev/null | openssl x509 -noout -dates -issuer
```

Expected result: the dates show a valid current period and the issuer is the expected CA.

> [!note+] Chain completeness
>
> A missing intermediate certificate causes validation failures on some clients even though others work. Include the full chain as supplied by the CA and test with more than one client type.

## Revocation

Revocation cancels a certificate before its expiry. Two mechanisms exist:

- CRL (Certificate Revocation List): a periodically published list of revoked serial numbers.
- OCSP (Online Certificate Status Protocol): a request-response protocol for the status of one certificate.

OCSP stapling, shown in [[TLS-Configuration]], lets the server deliver a cached, signed status response, which is faster and more private than clients contacting the CA directly.

INSECURE example: a service with no stapling and no revocation monitoring, so a compromised certificate remains usable until expiry.

SECURE replacement: enable stapling in the web server, monitor CA revocation feeds where available, and have an incident runbook that revokes and replaces a certificate within a defined time. In a lab, practise revocation with an internal CA rather than revoking a public certificate, which is a significant action.

## Inventory and monitoring

You cannot protect certificates you do not know about. Maintain an inventory with:

- hostname and service,
- subject and SANs,
- issuer and serial number,
- issue and expiry dates,
- renewal method and owner,
- key storage location,
- revocation status.

Discovery can scan your own hosts with tools such as `testssl.sh` or certificate transparency logs for public certificates. Alert at 30, 14, and 7 days before expiry. Track not only certificate expiry but also the expiry of the ACME account and any internal CA certificates in the chain.

## Common mistakes

- Letting a certificate expire because renewal was configured but never tested.
- Using a self-signed certificate for a production-facing service.
- Omitting the SAN extension.
- Reusing one private key across many hosts.
- Treating revocation as a theoretical topic rather than rehearsing it.

## Summary

Certificate management spans issuance, deployment, renewal, revocation, and inventory. Use ACME or a managed CA to obtain trusted certificates with correct SANs, protect private keys with strict permissions or hardware, automate and test renewal, enable OCSP stapling for revocation status, and keep an inventory with expiry alerts. The TLS handshake itself belongs to the networking domain note `01-Networking-Fundamentals/Protocols/TLS.md` and is not repeated here.

## References

- [RFC 5280: Internet X.509 Public Key Infrastructure Certificate and CRL Profile](https://www.rfc-editor.org/rfc/rfc5280) — IETF, 2008. Accessed 2026-11-23.
- [RFC 8555: Automatic Certificate Management Environment (ACME)](https://www.rfc-editor.org/rfc/rfc8555) — IETF, 2019. Accessed 2026-11-23.
- [OpenSSL documentation](https://docs.openssl.org/) — OpenSSL Project, 3.x, current. Accessed 2026-11-23.
- [Certbot documentation](https://certbot.eff.org/docs/) — Electronic Frontier Foundation, current. Accessed 2026-11-23.
- [Let's Encrypt Documentation — Certificates](https://letsencrypt.org/docs/) — Internet Security Research Group, current. Accessed 2026-11-23.
- [NIST SP 800-57 Part 1 Rev. 5 — Key Management](https://doi.org/10.6028/NIST.SP.800-57pt1r5) — NIST, 2020. Accessed 2026-11-23.
