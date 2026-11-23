---
title: Network TLS Deployment and Configuration
aliases:
  - TLS deployment
  - TLS configuration
  - Secure TLS settings
tags:
  - network-security
  - tls
  - configuration
  - protocols
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Network TLS Deployment and Configuration

> [!info]+ Key idea
>
> Deploying Transport Layer Security (TLS) well is mostly about configuration: choosing current protocol versions and cipher suites, obtaining and validating certificates, enabling forward secrecy, and avoiding settings that silently weaken the channel. This note covers deployment and hardening; the TLS handshake and protocol internals are in [[TLS]].

> [!important]+ Scope
>
> The TLS protocol, record layer, and handshake are documented once in `01-Networking-Fundamentals/Protocols/TLS.md` and linked here as [[TLS]]. This note does not repeat that material. It focuses on what an administrator configures and verifies, and how network-level monitoring sees TLS. [[Secure-Web-Transport]] covers HTTPS-specific headers and [[Network-Encryption]] covers the underlying primitives.

---

## 1. Deployment Decisions

A TLS deployment requires several decisions.

- Protocol versions. Use TLS 1.3 where possible and TLS 1.2 as a compatible fallback. Disable SSLv2, SSLv3, TLS 1.0, and TLS 1.1, all deprecated (RFC 8996).
- Cipher suites. Prefer authenticated encryption with associated data (AEAD) modes such as AES-GCM and ChaCha20-Poly1305. In TLS 1.3 the cipher list is small and strong by design; most hardening happens at the version and curve level.
- Key exchange. Require ephemeral Diffie-Hellman (ECDHE) for forward secrecy. TLS 1.3 mandates ephemeral key exchange for ordinary connections.
- Certificate type. Use certificates from a trusted certificate authority (CA), or a managed internal CA for private services. Wildcard and multi-domain certificates have different operational trade-offs.
- Key strength and rotation. Use strong private keys (for example, 2048-bit RSA or elliptic-curve keys) and plan rotation.
- Session resumption. Enables faster repeat connections but must be configured carefully to preserve forward secrecy.

> [!warning]+ Terminology trap
>
> Many configuration options contain the word "ssl" (for example `ssl_protocols` in nginx). In modern software these options control TLS, not the obsolete SSL protocol. The negotiated version is what matters; verify it with a scanner rather than trusting a setting name.

---

## 2. Certificate Acquisition and Validation

A certificate binds a public key to a name. The deployment steps are:

1. Generate a private key and a certificate signing request (CSR). The CSR contains the public key and the names the certificate should cover.
2. Submit the CSR to a CA, which validates control of the names and issues a signed certificate.
3. Install the certificate and any intermediate certificates on the server, forming a chain up to a trusted root.
4. Configure the application to present the full chain and to use the correct private key.
5. Configure clients to trust the appropriate root store and to validate the server name.

Certificates contain fields that clients check: the subject and subject alternative names (SANs, the names the certificate is valid for), the issuer, validity dates, the public key, and a signature. Modern clients rely on the SAN rather than the older common-name field.

```bash
openssl req -new -newkey rsa:2048 -nodes \
    -keyout /lab/tls/server.key \
    -out /lab/tls/server.csr \
    -subj "/CN=lab.example.test" \
    -addext "subjectAltName=DNS:lab.example.test,DNS:www.lab.example.test"
```

Explanation:

- `openssl req` creates a certificate request. `-new -newkey rsa:2048` generates a new 2048-bit RSA key.
- `-nodes` leaves the private key unencrypted, acceptable in an automated lab but risky on a real server because anyone who reads the file has the key.
- `-keyout` and `-out` set the key and CSR paths.
- `-subj` supplies the subject common name.
- `-addext` adds subject alternative names, which clients actually check.

This produces a CSR, not a certificate. In the lab you would sign it with your own CA; in production a public CA signs it. The `.test` domain is reserved for testing and will not resolve publicly, which is appropriate for a lab.

> [!warning]+ Protect private keys
>
> Private keys must be readable only by the service that uses them. Set restrictive permissions, never commit them to version control, and never paste real keys into documentation. The key above is lab-only and self-generated.

---

## 3. Server Configuration Example

The following nginx snippet shows a hardened TLS configuration. Assume Ubuntu 24.04 and nginx 1.24+.

```nginx
server {
    listen 443 ssl http2;
    server_name lab.example.test;

    ssl_certificate     /etc/nginx/certs/server.crt;
    ssl_certificate_key /etc/nginx/certs/server.key;
    ssl_trusted_certificate /etc/nginx/certs/chain.crt;

    ssl_protocols TLSv1.3 TLSv1.2;
    ssl_ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305;
    ssl_prefer_server_ciphers off;
    ssl_session_cache shared:TLS:10m;
    ssl_session_timeout 1d;
    ssl_session_tickets off;

    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
}
```

Explanation of each directive:

- `listen 443 ssl http2;` enables TLS on the standard HTTPS port with HTTP/2.
- `ssl_certificate` and `ssl_certificate_key` point to the server certificate and private key.
- `ssl_trusted_certificate` supplies the intermediate chain for validation and OCSP stapling.
- `ssl_protocols` permits only TLS 1.3 and 1.2.
- `ssl_ciphers` lists strong AEAD suites with ephemeral ECDHE key exchange.
- `ssl_prefer_server_ciphers off;` is appropriate with TLS 1.3, where the client chooses from strong options.
- `ssl_session_cache` and `ssl_session_timeout` configure resumption caching.
- `ssl_session_tickets off;` disables stateless tickets, avoiding the risk of stale ticket keys undermining forward secrecy. Some large deployments use tickets with automated key rotation instead; that is a deliberate trade-off.
- `add_header Strict-Transport-Security...` tells browsers to use only HTTPS for this host; see [[Secure-Web-Transport]].

Test the configuration before reloading nginx:

```bash
sudo nginx -t
sudo systemctl reload nginx
```

`nginx -t` checks syntax and certificate paths without applying changes. `systemctl reload` applies the configuration without dropping existing connections. If `nginx -t` reports an error, do not reload; fix the configuration first.

> [!warning]+ Change control
>
> Reloading a web server can disrupt a service if the configuration is wrong. Always run the syntax test first, keep the previous configuration available for rollback, and perform changes in a lab before production.

---

## 4. Verifying a Deployment

Verification confirms the negotiated settings rather than trusting the configuration file.

```bash
echo | openssl s_client -connect lab.example.test:443 -servername lab.example.test 2>/dev/null | \
    openssl x509 -noout -subject -issuer -dates -ext subjectAltName
```

Explanation: `openssl s_client` opens a TLS connection to the lab host; `-servername` sends Server Name Indication (SNI, the extension that tells the server which certificate to present). The output is piped to `openssl x509` to print the certificate's subject, issuer, validity dates, and subject alternative names. This confirms the server presents the expected certificate.

To check negotiated protocol and cipher:

```bash
echo | openssl s_client -connect lab.example.test:443 -servername lab.example.test 2>/dev/null | \
    grep -E "Protocol|Cipher|Verify return code"
```

Expected output (illustrative, OpenSSL 3.x):

```text
Protocol  : TLSv1.3
Cipher    : TLS_AES_256_GCM_SHA384
Verify return code: 0 (ok)
```

`Verify return code: 0` means the certificate chain validated against the local trust store. A non-zero code indicates a trust problem that must be investigated. A dedicated scanner such as `testssl.sh` or SSL Labs provides a broader audit, including checks for deprecated features and known weaknesses.

---

## 5. Client-Side Trust and mTLS

Clients must validate the server certificate: chain to a trusted root, correct name, unexpired, and not revoked. Disabling validation defeats authentication and enables man-in-the-middle attacks.

For higher assurance, mutual TLS (mTLS) requires the client to present a certificate too, authenticating both sides. This is covered in [[Certificate-Based-Authentication]]. mTLS is common for service-to-service communication and administrative interfaces, where a password alone is insufficient.

> [!note+] Internal CAs
>
> If you use a private CA, distribute its root certificate to clients through a managed trust store, not by telling users to click through warnings. Clicking through trains users to ignore the exact warning that indicates an attack.

---

## 6. Common Deployment Errors

| Error | Consequence | Fix |
|---|---|---|
| Enabling TLS 1.0/1.1 or SSL | Known weaknesses, downgrade risk | Restrict to TLS 1.2/1.3 |
| Missing intermediate certificates | Clients cannot build a chain | Install the full chain |
| Wrong hostname or missing SAN | Validation fails | Reissue with correct names |
| Private key exposed in repository or image | Impersonation possible | Rotate key and secure storage |
| Session tickets with static keys | Forward secrecy weakened | Disable or rotate ticket keys automatically |
| Ignoring expiry | Sudden outage when certificate expires | Monitor expiry and automate renewal |
| `ssl_verify_client` misconfigured in mTLS | Either no authentication or broken access | Verify against the correct CA and check revocation |

---

## 7. TLS in the Network Defender's View

Because TLS encrypts the payload, a network sensor ([[Network-Based-IDS]]) sees only metadata: the Server Name Indication (unless encrypted by newer extensions), the destination address, the certificate presented, TLS versions, and cipher suites. Zeek's `ssl.log` records much of this, and defenders use it to spot anomalies such as self-signed certificates on unexpected servers or outdated versions.

This metadata visibility is why getting TLS configuration right matters beyond the server: weak versions and unusual certificates are both detection signals and security weaknesses. [[Network-Security-Monitoring]] explains how this telemetry fits into a wider programme.

> [!warning]+ Authorized testing
>
> Scan and connect only to hosts in your own lab, such as `192.168.56.0/24`, or to services you are explicitly authorized to test. Do not scan public servers. Use reserved names like `lab.example.test` to avoid touching real infrastructure.

---

## References

- Rescorla, E. *RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3*. IETF, August 2018. https://www.rfc-editor.org/rfc/rfc8446. Accessed 2026-11-23.
- Moriarty, K. and Farrell, S. *RFC 9325: Recommendations for Secure Use of Transport Layer Security (TLS) and Datagram Transport Layer Security (DTLS)*. IETF, November 2022. https://www.rfc-editor.org/rfc/rfc9325. Accessed 2026-11-23.
- Dickinson, A. et al. *RFC 8996: Deprecating TLS 1.0 and TLS 1.1*. IETF, March 2021. https://www.rfc-editor.org/rfc/rfc8996. Accessed 2026-11-23.
- OpenSSL Project. *OpenSSL s_client and x509 documentation*. OpenSSL, current. https://docs.openssl.org/master/man1/openssl-s_client/. Accessed 2026-11-23.
- nginx. *Configuring HTTPS servers*. nginx documentation, current. https://nginx.org/en/docs/http/configuring_https_servers.html. Accessed 2026-11-23.
- Qualys SSL Labs. *SSL/TLS Deployment Best Practices*. Qualys, version 1.4, 2013. https://github.com/ssllabs/research/wiki/SSL-TLS-Deployment-Best-Practices. Accessed 2026-11-23.
