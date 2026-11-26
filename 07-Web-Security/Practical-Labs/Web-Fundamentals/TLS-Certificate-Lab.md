---
title: TLS Certificate Lab
aliases:
  - Certificate Inspection Lab
tags:
  - web-security
  - practical-lab
  - tls
type: lab
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# TLS Certificate Lab

> [!info]+ Key idea
>
> A TLS certificate binds a public key to a hostname. In this lab you create a local self-signed certificate, read its fields with `openssl`, and serve a page over HTTPS on loopback. You learn what a browser checks and why a self-signed certificate fails that check.

## Title

TLS Certificate Lab. Local certificate generation, inspection, and HTTPS serving with dummy data.

## Objective

You will generate a self-signed certificate for `localhost`. You will inspect its subject, issuer, validity dates, public key, and extensions. You will serve a page over HTTPS and connect with `curl` and a browser. You will compare the behavior with and without certificate verification. You will not create a certificate for any public host.

## Difficulty

Intermediate. You should know basic HTTP and the command line.

## Learning Outcomes

After finishing this lab, you can:

1. Generate a local self-signed certificate with `openssl`.
2. Explain the fields of an X.509 certificate: subject, issuer, validity, public key, and extensions.
3. Verify a certificate chain locally with `openssl verify`.
4. Explain why a browser rejects a self-signed certificate.
5. Explain the role of hostname verification and Subject Alternative Name.
6. Keep all TLS experiments on loopback with dummy data.

## Prerequisites

- Python 3.11 or newer.
- `openssl` 3.x.
- `curl` 8 or newer.
- A browser.

## Required Tools

| Tool | Purpose |
|---|---|
| `openssl` | Generates and inspects certificates. |
| Python 3.11+ | Serves a page over HTTPS with the standard library. |
| `curl` | Connects over HTTPS with and without verification. |
| Browser | Shows the certificate warning and details. |

## Software Versions

Use `openssl` 3.x, Python 3.11, and `curl` 8.x. Check versions first.

```bash
openssl version
python --version
curl --version
```

These commands print versions. Older `openssl` versions may use different subcommand flags. Record your version in your notes.

## Lab Architecture

The lab has one local HTTPS server and two clients. The server presents a self-signed certificate. `curl` can verify or skip verification. The browser shows a warning because it does not trust the certificate.

```mermaid
flowchart LR
  O["openssl generates key and certificate"] --> S["Local HTTPS server 127.0.0.1 8443"]
  S --> C["curl with verification"]
  S --> B["Browser with warning"]
  C --> V["Verification result"]
  B --> D["Certificate details view"]
```

The generation step happens once. The server loads the key and certificate. Both clients see the same certificate. The results differ because each client applies its own trust rules.

## Environment Setup

```bash
openssl req -x509 -newkey rsa:2048 -nodes \
  -keyout lab.key -out lab.crt -days 1 \
  -subj "/CN=localhost" \
  -addext "subjectAltName=DNS:localhost,IP:127.0.0.1"
```

This command creates a one-day self-signed certificate and a private key. `-x509` produces a certificate instead of a request. `-newkey rsa:2048` creates a 2048-bit RSA key. `-nodes` leaves the key unencrypted for the lab. `-days 1` limits the lifetime. `-subj` sets the subject name. `-addext` adds a Subject Alternative Name for both `localhost` and the loopback IP. Modern browsers rely on the alternative name, not the common name.

Store `lab.key` securely even in the lab. A private key must not be shared.

```python
# tls_server.py - local HTTPS server on 127.0.0.1:8443.
import http.server, ssl

class Handler(http.server.SimpleHTTPRequestHandler):
    def do_GET(self):
        body = b"<!doctype html><title>TLS lab</title><p>dummy secure page</p>"
        self.send_response(200)
        self.send_header("Content-Type", "text/html; charset=utf-8")
        self.send_header("Content-Length", str(len(body)))
        self.end_headers()
        self.wfile.write(body)

ctx = ssl.SSLContext(ssl.PROTOCOL_TLS_SERVER)
ctx.load_cert_chain("lab.crt", "lab.key")
srv = http.server.ThreadingHTTPServer(("127.0.0.1", 8443), Handler)
srv.socket = ctx.wrap_socket(srv.socket, server_side=True)
srv.serve_forever()
```

The server wraps its socket with TLS using the generated key and certificate. It binds only to loopback. The page contains dummy text.

```bash
python tls_server.py
```

Run it in one terminal.

## Safety Requirements

> [!warning]+ Authorized use only
>
> Generate certificates only for `localhost` in this lab. Never create or use a certificate for a public host you do not control. Never reuse the lab private key elsewhere.

- The certificate is self-signed and untrusted. Accept it only for `https://localhost:8443`.
- Do not install the certificate into your operating system trust store.
- Do not copy the private key into a repository or share it.
- Stop the server when you finish.

## Step-by-Step Procedure

1. Generate the key and certificate with the `openssl` command.
2. Inspect the certificate text with `openssl x509 -in lab.crt -text -noout`.
3. Identify the subject, issuer, validity dates, public key algorithm, and Subject Alternative Name.
4. Extract the serial number and fingerprint.
5. Run `openssl verify -CAfile lab.crt lab.crt` and explain the result.
6. Start the HTTPS server.
7. Connect with `curl https://localhost:8443/` and observe the verification failure.
8. Connect again with `curl -k https://localhost:8443/` and observe success.
9. Open the URL in a browser, view the warning, and inspect the certificate details.
10. Delete the key and certificate and stop the server.

## Commands and Code

```bash
openssl x509 -in lab.crt -text -noout
```

This prints all certificate fields in text form. `-in` selects the file. `-text` decodes it. `-noout` prevents printing the encoded certificate. Look for `Subject`, `Issuer`, `Validity`, `Subject Public Key Info`, and `X509v3 extensions`.

```bash
openssl x509 -in lab.crt -noout -subject -issuer -dates -serial -fingerprint -sha256
```

This prints selected fields. `-subject` shows who the certificate names. `-issuer` shows who signed it. For a self-signed certificate, subject and issuer match. `-dates` shows the validity window. `-fingerprint -sha256` prints a hash you can compare in a browser.

```bash
openssl verify -CAfile lab.crt lab.crt
```

This treats the lab certificate as a trust anchor and verifies the same certificate. It succeeds because the chain is one self-signed certificate. In a real site, the trust anchor is a root certificate authority, not the site certificate. See `04-Cryptography/` for chain depth.

```bash
curl https://localhost:8443/
```

Without `-k`, `curl` verifies the chain and hostname. It fails because the certificate is self-signed and untrusted. Read the error text.

```bash
curl -k https://localhost:8443/
```

The `-k` flag disables verification. The connection succeeds and the dummy page appears. Use `-k` only for this local self-signed lab.

## Expected Output

Illustrative, not captured evidence.

```text
Certificate:
    Data:
        Subject: CN = localhost
        Issuer: CN = localhost
        Validity:
            Not Before: Nov 26 00:00:00 2026 GMT
            Not After : Nov 27 00:00:00 2026 GMT
        Subject Public Key Info:
            Public Key Algorithm: rsaEncryption
                Public-Key: (2048 bit)
        X509v3 extensions:
            X509v3 Subject Alternative Name:
                DNS:localhost, IP Address:127.0.0.1
```

For `curl` without `-k`, expect a message about a self-signed certificate or an untrusted authority. With `-k`, expect the dummy page body. The browser shows a full-screen warning with an option to proceed only for this visit.

## Technical Explanation

An X.509 certificate is a signed data structure. It binds a public key to a subject name and a set of alternative names. A certificate authority signs the structure so that a client can trust the binding without contacting the site first. The client verifies the signature chain to a trusted root, checks that the certificate is valid at the current time, checks hostname matching, and checks revocation where configured.

A self-signed certificate is signed by its own key. It has no external trust anchor, so a browser cannot decide whether the binding is honest. That is why the warning appears. The warning is correct behavior, not a bug.

Subject Alternative Name, often shortened to SAN, is the extension modern clients use for hostname checks. The older Common Name field is not sufficient. A certificate without a SAN that matches the URL host fails validation in current browsers.

TLS versions matter. The style guide records that RFC 9846 from July 2026 obsoletes RFC 8446 as the current TLS 1.3 specification. When you read documentation, name both with their status. This lab does not depend on the version; it uses the default offered by Python's `ssl` module.

Certificate validation is separate from encryption. A self-signed certificate still provides encryption to whoever holds the key, but it does not prove identity. Skipping verification with `-k` accepts encryption without identity. That is acceptable only in a lab where you created the key yourself.

### Extended Certificate Reference

A certificate contains a version, a serial number, a signature algorithm, an issuer name, a validity window, a subject name, a public key, and optional extensions. Extensions carry important information. The Subject Alternative Name lists the hostnames the certificate is valid for. Basic Constraints says whether the certificate can sign other certificates. Key Usage and Extended Key Usage restrict what the key may do. Authority Information Access gives a path to the issuer. CRL Distribution Points give a path to revocation data.

A browser builds a chain from the site certificate to a trusted root. It checks each signature, the validity window, the hostname, and revocation where configured. A failure at any step produces a warning. A self-signed certificate fails at the trust anchor step, which is why the lab shows a warning even though all other fields are correct.

### Certificate Signing Requests

In a real deployment you do not generate a self-signed certificate. You generate a key and a certificate signing request, or CSR. The CSR contains the subject and public key. A certificate authority signs it and returns a certificate. The private key never leaves the server. This lab skipped the CSR step to stay isolated. See `04-Cryptography/` for the asymmetric cryptography behind the process.

### Revocation and Its Limits

Revocation tells a client that a certificate should no longer be trusted. Certificate Revocation Lists are downloaded and checked. The Online Certificate Status Protocol lets a client ask about one certificate. Both have operational limits, and browsers vary in how strictly they enforce them. Short certificate lifetimes reduce reliance on revocation. Modern certificate authorities issue certificates with lifetimes measured in months rather than years.

### Transport Layer Security Versions

The handshake negotiates a version and cipher suite. TLS 1.2 and TLS 1.3 are the versions you will encounter. TLS 1.3 removed several legacy mechanisms and reduced handshake round trips. The style guide records that RFC 9846 from July 2026 obsoletes RFC 8446 as the current TLS 1.3 specification. Name both with that status when you write about the protocol. This lab does not depend on the version; Python's `ssl` module chooses the offered version.

### Self-Check Questions

1. Which extension provides hostname coverage? Subject Alternative Name.
2. Why does a self-signed certificate warn? There is no trusted issuer in the chain.
3. What does a CSR contain? The subject and public key, signed with the private key.
4. What is the purpose of revocation? To invalidate a certificate before it expires.
5. What does `curl -k` disable? Certificate verification.

### Recording Your Evidence

Save the decoded certificate text in your notes, but never save the private key. Record the fingerprint and the validity window. Add the exact `curl` error message you saw without `-k`. That message is useful when you explain to a teammate why verification failed.

## Security Analysis

Certificate handling is a trust boundary. Common mistakes include:

- Disabling verification in production code. This allows a network attacker to present any certificate.
- Omitting the SAN entry for a hostname, causing validation failures.
- Using an expired certificate or one with a validity window that is too long.
- Sharing a private key between hosts, which widens the impact of a compromise.
- Accepting a wildcard certificate that is broader than needed.

HSTS helps after the first trusted HTTPS visit by forcing future HTTPS. See [[HSTS]]. Certificate pinning is a specialized control with operational risk. See [[Certificate-Pinning-Concepts]].

In this lab, all keys and data are dummy. The only risk is accidentally trusting the lab certificate in a real browser profile. Avoid that by never adding it to the trust store.

### Further Practice

Add a second certificate with a different Subject Alternative Name that does not include `localhost` and observe the hostname mismatch error from `curl` without `-k`. Add a certificate with an expired validity window and compare the error. These exercises separate identity failure from trust failure. Record each exact error message in your notes.

### Verifying a Chain

A real certificate chain has three levels: a leaf certificate for the site, one or more intermediate certificates, and a root certificate in the browser trust store. `openssl verify -CAfile` can check a chain file that contains the intermediates and root. The lab used a one-level self-signed chain, which is why the same file served as its own trust anchor. Do not generalize from that shortcut. See `04-Cryptography/` for certificate hierarchy depth.

### Self-Signed Versus Untrusted

A self-signed certificate is untrusted by definition unless you explicitly add it to a trust store. An untrusted certificate may also be signed by an authority you do not know. The browser warning text differs, but the practical result is the same: identity is not established. Encryption may still exist, so the connection is not readable by a passive observer. This is why skipping verification with `-k` is acceptable only when you created the key yourself.

### Configuration Review Checklist

Check the validity window, the key algorithm and size, the signature algorithm, the Subject Alternative Name list, Basic Constraints, Key Usage, and the chain file order. A leaf certificate that can sign other certificates is a configuration error. A missing intermediate breaks the chain on some clients. A wildcard that is broader than needed increases exposure if the key leaks.

### Self-Check

State why subject and issuer match in this lab. State which extension carries hostnames. State what `-k` disables. State what HSTS changes and what it cannot change. Explain why TLS 1.3 version facts matter when reading older documentation. Record the version facts from the style guide with both RFC numbers and dates.

## Verification

You completed the lab when:

1. The certificate shows `CN = localhost` and a SAN for both `localhost` and `127.0.0.1`.
2. Subject and issuer are the same.
3. `openssl verify` with the certificate as its own CA succeeds.
4. `curl` without `-k` rejects the connection.
5. `curl -k` returns the dummy page.
6. The browser shows a certificate warning and lets you view the fields.
7. The key and certificate are deleted in cleanup.

## Troubleshooting

| Problem | Likely cause | Fix |
|---|---|---|
| `openssl` rejects `-addext` | Old OpenSSL version | Upgrade or omit the extension and note the gap. |
| Browser still warns after adding SAN | Self-signed trust is the issue, not hostname | Expected. The issuer is untrusted. |
| `curl` says hostname mismatch | Connected with a name not in the SAN | Use `https://localhost:8443`. |
| Server fails to start | Key and certificate do not match | Regenerate both together. |
| Port in use | Another listener on 8443 | Use another free port and update the URL. |

## Cleanup

1. Stop the HTTPS server with Ctrl+C.
2. Delete `lab.key` and `lab.crt` from the lab folder.
3. Confirm the certificate was not added to any trust store.
4. Close the browser tab and clear any temporary exception you accepted.
5. Confirm no listener remains on port 8443.

## Review Questions

1. What does a certificate bind together?
2. Why do subject and issuer match in a self-signed certificate?
3. Which extension does a browser use for hostname verification?
4. What does `-k` change in `curl`?
5. Why is encryption without identity not enough for a public site?
6. What does `openssl verify -CAfile` do in this lab?
7. How does HSTS relate to certificate validation?

## References

- [RFC 5280: Internet X.509 Public Key Infrastructure Certificate](https://www.rfc-editor.org/rfc/rfc5280) — Internet Engineering Task Force. Accessed 2026-11-26.
- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — Internet Engineering Task Force. Accessed 2026-11-26.
- [RFC 9846: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc9846) — Internet Engineering Task Force. July 2026. Accessed 2026-11-26.
- [OpenSSL x509 command documentation](https://docs.openssl.org/master/man1/openssl-x509/) — OpenSSL Project. Accessed 2026-11-26.
- [Python ssl module](https://docs.python.org/3/library/ssl.html) — Python Software Foundation. Accessed 2026-11-26.
