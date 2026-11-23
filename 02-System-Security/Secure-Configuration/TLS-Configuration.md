---
title: TLS Configuration
aliases:
  - Web Server TLS Hardening
  - HTTPS Configuration
tags:
  - system-security
  - secure-configuration
  - tls
  - web
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# TLS Configuration

> [!info]+ Key idea
>
> TLS configuration chooses which protocol versions, cipher suites, and certificate behaviours a server accepts. The secure target is TLS 1.2 and TLS 1.3 only, strong cipher suites, HSTS to prevent downgrade, and test modes that validate the file before reload. This note assumes the TLS handshake itself is already understood.

## Version assumptions

Assume nginx 1.24 and Apache 2.4.58 on Ubuntu 24.04, with OpenSSL 3.0.13. Confirm versions because directive names and default cipher lists change:

```bash
nginx -v
apache2 -v
openssl version
```

> [!warning]+ Options differ by version
>
> TLS 1.3 cipher suites are not configured with the same `ssl_ciphers` list as TLS 1.2 in nginx; they use `ssl_conf_command` or OpenSSL configuration. Apache 2.4.58 introduced `SSLCipherSuite` changes for TLS 1.3. Always test with `nginx -t` or `apachectl configtest` and then verify with a live protocol probe.

> [!note+] Where the TLS handshake is explained
>
> The TLS 1.3 handshake, record layer, key schedule, and certificate authentication are explained in the networking domain note `01-Networking-Fundamentals/Protocols/TLS.md`. This note does not repeat that material; it focuses only on server configuration.

## Configuration goals

A TLS configuration should achieve five things.

- Accept only TLS 1.2 and TLS 1.3; refuse SSLv2, SSLv3, TLS 1.0, and TLS 1.1.
- Prefer authenticated encryption with forward secrecy.
- Present a valid certificate chain and allow stapling of OCSP status.
- Tell browsers to use HTTPS only, via HSTS.
- Fail safely: a bad configuration should be caught by a test mode before reload.

Cipher suite selection uses short names. AES-GCM and ChaCha20-Poly1305 are modern authenticated encryption modes. Forward secrecy means each session uses an ephemeral key, so a stolen long-term private key cannot decrypt past traffic. ECDHE (Elliptic Curve Diffie-Hellman Ephemeral) provides it.

The configuration controls the negotiation decisions shown below. A client that cannot meet the policy never reaches the point where data is exchanged.

```mermaid
flowchart TD
    C["Client sends supported versions and suites"] --> N{"Offers TLS 1.2 or TLS 1.3?"}
    N -->|No| F["Connection refused: unsupported protocol"]
    N -->|Yes| S["Server selects TLS 1.2 or TLS 1.3"]
    S --> K{"Suite in the configured cipher list?"}
    K -->|No| F2["Handshake fails"]
    K -->|Yes| H["Secure session established"]
    H --> R["HTTP response carries the HSTS header"]
```

The key point is that an old protocol or a weak suite stops the handshake. HSTS is delivered only after the secure session exists, which is why HTTPS must work before HSTS is enabled.

## Insecure nginx TLS configuration

```nginx
# INSECURE nginx TLS fragment (do not use)
server {
    listen 443 ssl;
    ssl_certificate     /etc/ssl/lab/lab.crt;
    ssl_certificate_key /etc/ssl/lab/lab.key;

    ssl_protocols SSLv3 TLSv1 TLSv1.1 TLSv1.2;
    ssl_ciphers ALL:!aNULL;
    ssl_prefer_server_ciphers on;
    server_tokens on;
}
```

Why it is insecure: old protocol versions are vulnerable to known attacks; `ALL` includes weak cipher suites; `server_tokens on` discloses the nginx version; and there is no HSTS or session configuration.

## Secure nginx TLS configuration

```nginx
# Secure nginx TLS configuration for nginx 1.24 / OpenSSL 3.0
server {
    listen 443 ssl;
    listen [::]:443 ssl;
    server_name lab.example.test;

    ssl_certificate     /etc/ssl/lab/lab.crt;      # server cert plus intermediates
    ssl_certificate_key /etc/ssl/lab/lab.key;      # mode 0600, root-owned
    ssl_protocols       TLSv1.2 TLSv1.3;           # modern versions only
    ssl_ciphers         ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305;
    ssl_prefer_server_ciphers off;                # let client choose for TLS 1.3 compatibility

    ssl_ecdh_curve      X25519:secp384r1;          # forward-secret key exchange curves
    ssl_session_cache   shared:SSL:10m;            # shared session resumption cache
    ssl_session_timeout 1d;                        # how long a session may be resumed
    ssl_session_tickets off;                       # avoid static ticket keys across restarts

    ssl_stapling        on;                        # OCSP stapling
    ssl_stapling_verify on;
    resolver            192.168.56.1 valid=300s;

    server_tokens       off;                       # hide version in responses

    add_header Strict-Transport-Security "max-age=63072000; includeSubDomains" always;

    location / {
        root /var/www/lab;
    }
}

# Redirect plain HTTP to HTTPS
server {
    listen 80;
    server_name lab.example.test;
    return 301 https://$host$request_uri;
}
```

Directive explanations:

- `ssl_protocols` limits accepted versions. TLS 1.3 cannot be negotiated if it is not listed.
- `ssl_ciphers` lists TLS 1.2 suites explicitly. All listed suites use ECDHE for forward secrecy and GCM or ChaCha20-Poly1305 for authenticated encryption.
- `ssl_prefer_server_ciphers off` is recommended because TLS 1.3 ignores server preference and forcing it can weaken TLS 1.2 negotiation in some deployments; follow current vendor guidance for your version.
- `ssl_ecdh_curve` chooses curves, preferring X25519 for speed and security.
- `ssl_session_cache`, `ssl_session_timeout`, and `ssl_session_tickets` control resumption. Disabling tickets avoids reusing a ticket key that is not rotated.
- `ssl_stapling` lets the server present a cached OCSP response, improving privacy and speed. [[Certificate-Management]] explains OCSP and revocation.
- `add_header Strict-Transport-Security` instructs browsers to use only HTTPS for two years (63072000 seconds) and for subdomains. `always` applies it to error responses too.
- `server_tokens off` removes the version from responses.
- The plain HTTP server performs a permanent redirect so users reach HTTPS.

Apply and verify:

```bash
sudo nginx -t                                     # syntax check
sudo systemctl reload nginx
curl -I https://lab.example.test                   # check HSTS header
openssl s_client -connect lab.example.test:443 -tls1_2 </dev/null   # should connect
openssl s_client -connect lab.example.test:443 -tls1   </dev/null   # should fail
```

Expected result: `nginx -t` reports success, the HSTS header is present, TLS 1.2 connects, and TLS 1.1 is rejected. Common errors: a certificate chain missing intermediates, an unsupported cipher name that causes `nginx -t` to fail, or HSTS added before confirming the HTTPS site works, which can lock users out.

> [!warning]+ HSTS is difficult to undo
>
> Once a browser caches HSTS, it will refuse HTTP for the stated period. Test the HTTPS site thoroughly with a short `max-age` first, then raise it. The `preload` directive should only be used when you are certain HTTPS will remain available.

## Insecure Apache TLS configuration

```apache
# INSECURE Apache TLS fragment (do not use)
<VirtualHost *:443>
    ServerName lab.example.test
    SSLEngine on
    SSLCertificateFile /etc/ssl/lab/lab.crt
    SSLCertificateKeyFile /etc/ssl/lab/lab.key
    SSLProtocol all -SSLv2
    ServerTokens Full
    ServerSignature On
</VirtualHost>
```

Why it is insecure: `all -SSLv2` still permits SSLv3, TLS 1.0, and TLS 1.1; no explicit cipher list is set; and version and OS details are disclosed.

## Secure Apache TLS configuration

```apache
# Secure Apache TLS configuration for Apache 2.4.58 / OpenSSL 3.0
<VirtualHost *:443>
    ServerName lab.example.test

    SSLEngine on
    SSLCertificateFile      /etc/ssl/lab/lab.crt
    SSLCertificateKeyFile   /etc/ssl/lab/lab.key
    SSLCertificateChainFile /etc/ssl/lab/chain.crt

    SSLProtocol             all -SSLv3 -TLSv1 -TLSv1.1
    SSLCipherSuite          ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305
    SSLHonorCipherOrder     off
    SSLCompression          off
    SSLSessionTickets       off

    SSLUseStapling          on
    SSLStaplingResponderTimeout 5

    Header always set Strict-Transport-Security "max-age=63072000; includeSubDomains"
</VirtualHost>

# Global settings (outside VirtualHost)
ServerTokens Prod
ServerSignature Off
SSLStaplingCache shmcb:/run/apache2/stapling_cache(128000)
```

Directive explanations:

- `SSLProtocol all -SSLv3 -TLSv1 -TLSv1.1` leaves TLS 1.2 and TLS 1.3 enabled.
- `SSLCipherSuite` mirrors the nginx list, selecting forward-secret authenticated suites.
- `SSLHonorCipherOrder off` lets the client choose, consistent with modern guidance.
- `SSLCompression off` disables compression, which is associated with CRIME-style attacks on compressed TLS.
- `SSLSessionTickets off` avoids static ticket keys.
- `SSLUseStapling on` with a configured stapling cache enables OCSP stapling.
- `ServerTokens Prod` and `ServerSignature Off` reduce information disclosure.
- `Header always set` requires `mod_headers` to be enabled.

Apply and verify:

```bash
sudo a2enmod ssl headers
sudo apachectl configtest                         # syntax check
sudo systemctl reload apache2
curl -I https://lab.example.test
openssl s_client -connect lab.example.test:443 -tls1_1 </dev/null   # should fail
```

Expected result: `configtest` reports `Syntax OK`, HSTS is present, and old protocols are refused. Common errors: a missing `SSLStaplingCache` when stapling is on, or a cipher list using names OpenSSL 3 does not recognise.

## Cipher suite selection in practice

A safe selection process is:

1. Choose TLS 1.2 and TLS 1.3 only.
2. Include only suites with ECDHE key exchange and AES-GCM or ChaCha20-Poly1305 encryption.
3. Prefer X25519 or P-256 curves.
4. Test with your actual client population; very old clients may not connect.
5. Re-check guidance periodically because algorithm recommendations change.

Automated scanners such as the SSL Labs service or the command-line `testssl.sh` can verify a lab server, but use them only against hosts you own or are authorised to test.

## Summary

TLS configuration selects versions, cipher suites, session behaviour, and HSTS. For nginx and Apache on current versions, allow TLS 1.2 and 1.3, use ECDHE with GCM or ChaCha20-Poly1305, disable compression and session tickets, enable OCSP stapling, hide version banners, and add HSTS only after HTTPS is proven to work. Validate with `nginx -t` or `apachectl configtest` and confirm with live protocol probes. The handshake mechanics live in the networking domain note `01-Networking-Fundamentals/Protocols/TLS.md`.

## References

- [nginx Documentation — Configuring HTTPS servers](https://nginx.org/en/docs/http/configuring_https_servers.html) — NGINX, current. Accessed 2026-11-23.
- [Apache HTTP Server Documentation — SSL/TLS](https://httpd.apache.org/docs/2.4/ssl/) — Apache Software Foundation, 2.4, current. Accessed 2026-11-23.
- [RFC 9325: Recommendations for Secure Use of TLS and DTLS](https://www.rfc-editor.org/rfc/rfc9325) — IETF, 2022. Accessed 2026-11-23.
- [RFC 6797: HTTP Strict Transport Security](https://www.rfc-editor.org/rfc/rfc6797) — IETF, 2012. Accessed 2026-11-23.
- [Mozilla SSL Configuration Generator](https://ssl-config.mozilla.org/) — Mozilla, current. Accessed 2026-11-23.
- [OWASP Transport Layer Protection Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Transport_Layer_Protection_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-23.
