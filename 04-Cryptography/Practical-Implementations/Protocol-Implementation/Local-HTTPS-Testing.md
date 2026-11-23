---
title: Lab - Local HTTPS Testing
aliases:
  - HTTPS Configuration Testing Lab
tags:
  - cryptography
  - protocols
  - lab
  - https
type: lab
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Lab - Local HTTPS Testing

> [!info]+ Key idea
>
> Local HTTPS testing checks that a server negotiates the protocols and certificates you intended. All checks in this lab run against a self-signed server on loopback, never against a public website.

## Lab Title

Probing a local TLS server for protocol version, cipher suites, certificate details, hostname behaviour, and common misconfigurations using OpenSSL and Python.

## Objective

Run a structured set of tests against the lab server from [[Local-TLS-Server]], record the negotiated parameters, and demonstrate how to detect TLS 1.0 fallback, hostname mismatch, and an untrusted certificate.

## Difficulty

Intermediate.

## Learning Outcomes

After finishing this lab the learner can:

- use `openssl s_client` to inspect a handshake;
- verify the negotiated TLS version and cipher suite;
- test that an old protocol version is rejected;
- distinguish a hostname mismatch from an untrusted issuer;
- check certificate dates and subject alternative names;
- produce a short, repeatable local test checklist.

## Prerequisites

- A working local TLS server from [[Local-TLS-Server]], or the commands below will create a fresh one.
- OpenSSL 3.x and Python 3.11+.

## Required Software

- OpenSSL 3.x CLI
- Python 3.11+
- A POSIX shell or PowerShell
- Optional: `curl` with OpenSSL support

## Environment Setup

```bash
mkdir -p ~/crypto-lab/https-testing
cd ~/crypto-lab/https-testing
source ~/crypto-lab/file-gcm/.venv/bin/activate
openssl req -x509 -newkey rsa:2048 -noenc -days 2 \
  -keyout lab-key.pem -out lab-cert.pem -subj "/CN=localhost/O=Crypto Lab" \
  -addext "subjectAltName=DNS:localhost,IP:127.0.0.1"
openssl req -x509 -newkey rsa:2048 -noenc -days 2 \
  -keyout wrong-key.pem -out wrong-cert.pem -subj "/CN=other.invalid/O=Crypto Lab" \
  -addext "subjectAltName=DNS:other.invalid"
```

The second certificate deliberately has the wrong name. It is used only to demonstrate hostname failure.

## Initial State

Two self-signed certificates exist: one for `localhost` and one for `other.invalid`. No server is running yet.

## Step-by-Step Procedure

1. Start a TLS 1.3-only server on 127.0.0.1:8443 using the correct certificate.
2. Connect with `openssl s_client` and record version and cipher.
3. Attempt a TLS 1.2 connection and observe rejection.
4. Verify the certificate with the correct trust anchor and hostname.
5. Repeat verification with the wrong-name certificate and observe hostname failure.
6. Confirm the server is not reachable externally.
7. Stop the server and clean up.

## Commands and Code

Start the server in a background terminal:

```bash
openssl s_server -accept 8443 -bind 127.0.0.1 -www -tls1_3 \
  -cert lab-cert.pem -key lab-key.pem -quiet
```

The `-bind 127.0.0.1` option is essential: it keeps the service off the network interface. `-www` serves a simple built-in page. `-tls1_3` restricts the version.

Inspect the handshake from a second terminal:

```bash
echo | openssl s_client -connect 127.0.0.1:8443 -servername localhost \
  -CAfile lab-cert.pem 2>/dev/null | grep -E 'Protocol|Cipher|Verify return code'
```

The `-servername` option sends the Server Name Indication extension, and `-CAfile` supplies the lab trust anchor.

Test forced TLS 1.2 downgrade:

```bash
echo | openssl s_client -connect 127.0.0.1:8443 -tls1_2 2>&1 | tail -n 5
```

Expected result is a handshake failure because the server refuses versions below TLS 1.3. This is the local equivalent of a downgrade-protection check; see [[Downgrade-Attacks]].

A Python test harness records the results in a repeatable way:

```python
import ssl, socket

def probe(port: int, cafile: str, servername: str, min_version=None, max_version=None):
    ctx = ssl.create_default_context(cafile=cafile)
    if min_version:
        ctx.minimum_version = min_version
    if max_version:
        ctx.maximum_version = max_version
    with socket.create_connection(("127.0.0.1", port), timeout=5) as raw:
        with ctx.wrap_socket(raw, server_hostname=servername) as tls:
            return tls.version(), tls.cipher()[0]

print("TLS 1.3 probe:", probe(8443, "lab-cert.pem", "localhost",
                              ssl.TLSVersion.TLSv1_3, ssl.TLSVersion.TLSv1_3))

# The wrong-name certificate must fail even though it is trusted as an anchor.
ctx = ssl.create_default_context(cafile="wrong-cert.pem")
try:
    with socket.create_connection(("127.0.0.1", 8443), timeout=5) as raw:
        with ctx.wrap_socket(raw, server_hostname="localhost"):
            print("UNEXPECTED SUCCESS")
except ssl.SSLCertVerificationError as exc:
    print("wrong CA rejected:", str(exc).split("(")[0].strip())
```

## Expected Output

Illustrative output from a local run:

```text
Protocol  : TLSv1.3
Cipher    : TLS_AES_256_GCM_SHA384
Verify return code: 0 (ok)
TLS 1.3 probe: ('TLSv1.3', 'TLS_AES_256_GCM_SHA384')
wrong CA rejected: certificate verify failed: self-signed certificate
```

With the wrong-name certificate presented by the server, the failure text differs:

```text
certificate verify failed: Hostname mismatch
```

The exact cipher and wording depend on the OpenSSL version, so treat the version and the success or failure of verification as the meaningful results.

## Technical Explanation

`openssl s_client` performs a real handshake and prints the negotiated parameters. It is not a vulnerability scanner: it shows what one client and one server agreed, which is exactly what a local configuration test needs.

Certificate verification has separate steps. Trust validation asks whether the certificate chains to a trust anchor. Hostname validation asks whether the certificate's subject alternative name matches the name in the URL or SNI. A certificate can pass one and fail the other, which is why both tests matter.

TLS 1.3 removed many legacy cipher suites and requires authenticated encryption. The negotiated cipher name therefore looks different from TLS 1.2 suites such as `ECDHE-RSA-AES128-GCM-SHA256`. Testing that only TLS 1.3 is accepted is a simple way to enforce a modern configuration in a lab.

## Mathematical Explanation

The handshake transcript is hashed and signed by the server using the certificate's private key:

\[
\sigma = \text{Sign}_{sk}(\text{Hash}(\text{transcript}))
\]

The client verifies $\sigma$ with the public key from the validated certificate. Because the transcript includes the key share and negotiated parameters, an attacker who modifies the handshake invalidates the signature. This is the mechanism that binds identity to the ephemeral key exchange; see [[Certificate-Verification]].

## Security Analysis

Testing is only useful if the test environment is isolated. This lab uses loopback and self-signed certificates, so nothing here can be mistaken for a production result. Never install the lab CA into a system trust store and never point testing tools at external hosts without explicit authorisation.

The checks demonstrated here cover version negotiation, cipher selection, trust, and hostname. A full production assessment would also check certificate lifetimes, OCSP or CRL behaviour, session resumption, HSTS headers, and the application layer, but those are outside this local lab.

## Verification

Produce a short checklist and confirm each item. TLS 1.3 negotiated; TLS 1.2 rejected; trust anchor recognised; hostname validated; wrong-name certificate rejected; server bound to loopback. If any item fails, record the exact command and output rather than assuming the result.

## Common Errors

- `s_client` reports `Verify return code: 18 (self signed certificate)` because `-CAfile` was omitted. Add the lab certificate as the anchor.
- A hostname mismatch when connecting to 127.0.0.1. Use `localhost` as the server name, or include the IP SAN.
- The server refuses TLS 1.2 but the test expected success. That is the correct behaviour for this lab; adjust the expectation, not the server.
- An empty response from `-www` mode because a newline was not sent. Pipe `echo` into the client.

## Troubleshooting

Check `openssl s_server -help` for version-specific options. Confirm only one process is bound to port 8443. Use `openssl x509 -in lab-cert.pem -noout -ext subjectAltName` to confirm the SAN extension.

## Cleanup

Stop the `s_server` process with Ctrl+C, then:

```bash
rm -f lab-key.pem lab-cert.pem wrong-key.pem wrong-cert.pem
cd ~
```

## Knowledge Check

1. What is the difference between a trust failure and a hostname mismatch?
2. Why is the Server Name Indication extension relevant to the test?
3. What does a forced TLS 1.2 connection prove when it fails?
4. Why must the test server bind only to loopback?

Answers: (1) trust asks whether the issuer is trusted, hostname asks whether the name matches; (2) it tells the server which certificate to present and is part of the client's identity check; (3) it proves the server enforces a TLS 1.3-only policy; (4) it prevents accidental exposure of the lab service to other machines.

## References

- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — IETF, 2018. Accessed 2026-11-24.
- [RFC 6066: Transport Layer Security Extensions, including Server Name Indication](https://www.rfc-editor.org/rfc/rfc6066) — IETF, 2011. Accessed 2026-11-24.
- [OpenSSL s_client documentation](https://docs.openssl.org/master/man1/openssl-s_client/) — OpenSSL Project, current. Accessed 2026-11-24.
- [Python ssl module documentation](https://docs.python.org/3/library/ssl.html) — Python Software Foundation, current. Accessed 2026-11-24.
- [NIST SP 800-52 Rev. 2: Guidelines for the Selection, Configuration, and Use of Transport Layer Security Implementations](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-52r2.pdf) — National Institute of Standards and Technology, 2019. Accessed 2026-11-24.
