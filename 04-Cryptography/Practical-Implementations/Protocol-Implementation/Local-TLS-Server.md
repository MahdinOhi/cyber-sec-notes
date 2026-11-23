---
title: Lab - Local TLS Server
aliases:
  - Local TLS Server Lab
tags:
  - cryptography
  - protocols
  - lab
  - tls
type: lab
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Lab - Local TLS Server

> [!info]+ Key idea
>
> A local TLS server with self-signed certificates lets you observe a real handshake end to end without touching a public system. The server never becomes trusted by your machine; you point a client at the lab certificate explicitly.

## Lab Title

Building an isolated TLS 1.3 server with a locally generated self-signed certificate, observing the negotiated parameters, and testing what happens when the client does not trust the certificate.

## Objective

Generate a dummy certificate and private key, run a TLS server bound to the loopback interface, connect with a Python client that trusts only the lab certificate, and confirm that an unmodified client rejects it.

## Difficulty

Intermediate.

## Learning Outcomes

After finishing this lab the learner can:

- generate a self-signed lab certificate with OpenSSL;
- bind a TLS server to 127.0.0.1 only, so no external host can reach it;
- configure a Python SSL context to require TLS 1.3;
- pin trust to a specific lab certificate rather than disabling verification;
- inspect the negotiated protocol and cipher suite;
- explain why disabling certificate verification in production is dangerous.

## Prerequisites

- Module 5 notes on [[TLS-1.3]], [[TLS-Handshake]], and [[Certificate-Verification]].
- Basic shell and Python knowledge.

## Required Software

- Python 3.11+
- OpenSSL 3.x CLI
- `cryptography` 42 or newer

## Environment Setup

```bash
mkdir -p ~/crypto-lab/local-tls
cd ~/crypto-lab/local-tls
source ~/crypto-lab/file-gcm/.venv/bin/activate
openssl version
python -c "import ssl; print('TLS versions:', ssl.OPENSSL_VERSION)"
```

## Initial State

The directory is empty. All certificates generated here are self-signed lab artefacts with dummy subject names. They must never be installed into a system trust store.

## Step-by-Step Procedure

1. Generate a 2048-bit RSA private key and a self-signed certificate valid for `localhost`.
2. Write a minimal TLS server that listens only on 127.0.0.1 on a high port.
3. Write a client that loads the lab certificate as its sole trust anchor.
4. Start the server in the background and run the client.
5. Run a client with default trust and observe rejection.
6. Shut the server down and remove all artefacts.

## Commands and Code

Generate the dummy key and certificate:

```bash
openssl req -x509 -newkey rsa:2048 -noenc \
  -keyout lab-key.pem -out lab-cert.pem -days 2 \
  -subj "/CN=localhost/O=Crypto Lab/OU=Dummy" \
  -addext "subjectAltName=DNS:localhost,IP:127.0.0.1"
chmod 600 lab-key.pem
openssl x509 -in lab-cert.pem -noout -subject -dates
```

The `-noenc` flag writes an unencrypted key, which is acceptable only because this key is a disposable lab key used on loopback. Production keys should be encrypted or held in hardware; see [[Key-Storage]].

Save the server as `tls_server.py`:

```python
import ssl
from http.server import HTTPServer, BaseHTTPRequestHandler

class Handler(BaseHTTPRequestHandler):
    def do_GET(self):
        body = b"lab response over TLS\n"
        self.send_response(200)
        self.send_header("Content-Type", "text/plain")
        self.send_header("Content-Length", str(len(body)))
        self.end_headers()
        self.wfile.write(body)

    def log_message(self, fmt, *args):
        pass

context = ssl.SSLContext(ssl.PROTOCOL_TLS_SERVER)
context.minimum_version = ssl.TLSVersion.TLSv1_3
context.load_cert_chain("lab-cert.pem", "lab-key.pem")

server = HTTPServer(("127.0.0.1", 8443), Handler)
server.socket = context.wrap_socket(server.socket, server_side=True)
print("serving on 127.0.0.1:8443", flush=True)
server.serve_forever()
```

The server binds to 127.0.0.1, so it is unreachable from another machine. It requires TLS 1.3 as the minimum version and loads the lab certificate chain.

Save the trusting client as `tls_client.py`:

```python
import ssl, http.client

context = ssl.create_default_context(cafile="lab-cert.pem")
context.minimum_version = ssl.TLSVersion.TLSv1_3
conn = http.client.HTTPSConnection("localhost", 8443, context=context, timeout=5)
conn.request("GET", "/")
resp = conn.getresponse()
print("status:", resp.status)
print("body:", resp.read().decode().strip())

sslsock = conn.sock
print("version:", sslsock.version())
cipher = sslsock.cipher()
print("cipher:", cipher[0])
conn.close()
```

Here `cafile="lab-cert.pem"` makes the self-signed lab certificate the only trust anchor. This is certificate pinning in a simple form and is safe for an isolated lab; see [[Certificate-Pinning]].

## Expected Output

Illustrative output from a local run:

```text
status: 200
body: lab response over TLS
version: TLSv1.3
cipher: TLS_AES_256_GCM_SHA384
```

The exact cipher name depends on the OpenSSL build and client preferences. TLS 1.3 cipher suites are named independently of the certificate's key algorithm, which is why an RSA certificate can be used with an AES-GCM suite.

A client that uses the system trust store instead of the lab certificate fails:

```python
import http.client, ssl
context = ssl.create_default_context()
conn = http.client.HTTPSConnection("localhost", 8443, context=context, timeout=5)
try:
    conn.request("GET", "/")
    print("UNEXPECTED SUCCESS")
except ssl.SSLCertVerificationError as exc:
    print("rejected:", str(exc).split("(")[0].strip())
```

Expected illustrative output:

```text
rejected: certificate verify failed: self-signed certificate
```

## Technical Explanation

TLS 1.3 performs an ephemeral key exchange, normally ECDHE with X25519 or P-256, and authenticates the server with a signature over the handshake transcript. The certificate's public key is used for that signature, not for encrypting the session. The session keys come from the key exchange and a HKDF schedule with distinct labels for client-to-server and server-to-client traffic; see [[HKDF-in-TLS]].

The client verifies three things: that the certificate chains to a trust anchor, that the requested hostname appears in the subject alternative name extension, and that the certificate is within its validity period. All three must pass. A common lab mistake is to use only `CN=localhost` without a subject alternative name; modern clients require the SAN extension.

Using a self-signed certificate as a trust anchor works because the client explicitly says "I trust exactly this certificate." It is not the same as ignoring errors. Disabling verification would also accept an attacker's certificate.

## Mathematical Explanation

In the ECDHE exchange, the client and server each hold a private scalar, $a$ and $b$, and exchange public points $A = aG$ and $B = bG$. Both compute the shared point $S = abG$ and derive a shared secret from its encoded x-coordinate. A passive observer sees $A$ and $B$ but cannot compute $S$ without solving the elliptic-curve discrete logarithm problem.

HKDF then expands the secret into traffic keys:

\[
\text{key}_{i} = \text{HKDF-Expand}(\text{secret}, \text{label}_i, \text{length})
\]

Distinct labels produce distinct keys, which is an application of [[Key-Separation]].

## Security Analysis

This lab is safe because it uses only loopback, dummy keys, and an explicit trust anchor. It demonstrates the mechanics of TLS without exposing a service.

The main production lesson is about trust. A TLS server with a broken certificate is not "more secure" because encryption still happens; clients cannot know who they are talking to, so an active attacker can impersonate the server. Never ship code that sets `CERT_NONE` outside an isolated lab. Also avoid long-lived self-signed certificates in production; use a proper certificate authority and automated renewal.

## Verification

Confirm four properties. First, the negotiated version is TLS 1.3. Second, the trusted client receives HTTP 200. Third, the default-trust client fails with a certificate verification error. Fourth, the server is not reachable on a non-loopback address; from another host, a connection attempt should time out or be refused.

## Common Errors

- `certificate verify failed: self-signed certificate` in the trusting client: the `cafile` path is wrong or the certificate does not include the SAN for the hostname used.
- `SSL: WRONG_VERSION_NUMBER` often means the client connected to a plain HTTP port rather than the TLS port.
- The server fails to start with `address already in use`: another process holds port 8443. Choose a different high port.
- A hostname mismatch error when connecting to 127.0.0.1: use `localhost` as the client hostname so it matches the SAN, or generate a certificate with the IP SAN included.

## Troubleshooting

Use `openssl x509 -in lab-cert.pem -noout -text` to inspect the SAN extension and validity dates. Use `openssl s_client -connect 127.0.0.1:8443 -CAfile lab-cert.pem` for an independent view of the handshake. Confirm the server process is still running with `ps` or `Get-Process`.

## Cleanup

Stop the server with Ctrl+C in its terminal, then remove all artefacts:

```bash
rm -f lab-key.pem lab-cert.pem tls_server.py tls_client.py
cd ~
```

Confirm that nothing is listening on port 8443 afterwards.

## Knowledge Check

1. Why is the certificate's private key not used to encrypt the session data?
2. What three things does the client verify about the server certificate?
3. Why is pinning the lab certificate safer than disabling verification?
4. What problem does the subject alternative name extension solve?

Answers: (1) TLS 1.3 derives session keys from an ephemeral key exchange and uses the certificate key only for authentication signatures; (2) trust chain, hostname, and validity period; (3) pinning restricts trust to one known certificate while disabling verification accepts any certificate; (4) it provides the modern, authoritative way to bind a certificate to hostnames and IP addresses.

## References

- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — IETF, 2018. Accessed 2026-11-24.
- [RFC 5280: Internet X.509 Public Key Infrastructure Certificate and CRL Profile](https://www.rfc-editor.org/rfc/rfc5280) — IETF, 2008. Accessed 2026-11-24.
- [RFC 5869: HKDF](https://www.rfc-editor.org/rfc/rfc5869) — IETF, 2010. Accessed 2026-11-24.
- [Python ssl module documentation](https://docs.python.org/3/library/ssl.html) — Python Software Foundation, current. Accessed 2026-11-24.
- [OpenSSL x509 command documentation](https://docs.openssl.org/master/man1/openssl-x509/) — OpenSSL Project, current. Accessed 2026-11-24.
