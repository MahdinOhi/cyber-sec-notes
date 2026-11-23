---
title: TLS Configuration and Testing
aliases:
  - TLS Testing
  - TLS Hardening
tags:
  - cryptography
  - protocols
  - tls
  - operations
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# TLS Configuration and Testing

> [!info]+ Key idea
>
> Secure TLS depends on configuration as much as protocol design. A local lab with self-signed certificates lets you verify versions, cipher suites, certificate chains, ALPN, resumption, and handshake messages without touching a production system.

---

> [!note]+ Standards status
>
> TLS 1.3 was originally specified in RFC 8446 (August 2018). The current specification is RFC 9846 (July 2026), a backward-compatible minor update that keeps the version number 1.3 and obsoletes RFC 8446. Among other clarifications, RFC 9846 forbids reusing key shares between connections, forbids negotiating TLS 1.0 and TLS 1.1, makes a key update before the usage limit a MUST, limits the number of KeyUpdate messages, adds the general_error alert, and replaces the term master secret with main secret. Section numbers quoted from RFC 8446 correspond to the same material in RFC 9846.

## 1. Scope and Safety

All commands in this note are intended for an isolated lab with localhost addresses and throwaway keys. Do not scan or test systems you do not own, and do not copy lab private keys into real deployments. The general TLS protocol is in [[TLS]]; the cryptographic message mechanics are in [[TLS-1.3]].

---

## 2. Building a Local Lab

Create a short-lived CA, a server certificate, and a client certificate.

```bash
openssl req -x509 -newkey rsa:2048 -sha256 -days 7 -nodes \
  -keyout lab-ca-key.pem -out lab-ca-cert.pem \
  -subj "/CN=Lab CA"

openssl req -newkey rsa:2048 -nodes -keyout lab-server-key.pem \
  -out lab-server.csr -subj "/CN=localhost"
openssl x509 -req -in lab-server.csr -CA lab-ca-cert.pem \
  -CAkey lab-ca-key.pem -CAcreateserial -days 7 -sha256 \
  -out lab-server-cert.pem
```

Objective: produce a CA and a leaf certificate valid for `localhost`. Dependencies: OpenSSL 3.x. The `-nodes` flag leaves the private key unencrypted; acceptable only for disposable lab keys. Seven-day validity limits exposure if a key leaks. Exact prompting varies by version. Not executed here.

The subject alternative name should include `DNS:localhost`; modern clients prefer SAN over the common name. Add it with an OpenSSL extension file if the local version does not add it automatically.

---

## 3. Starting a Test Server

OpenSSL can run a simple TLS server:

```bash
openssl s_server -accept 8443 -tls1_3 \
  -cert lab-server-cert.pem -key lab-server-key.pem \
  -www -quiet
```

Objective: listen on localhost port 8443 with TLS 1.3 only. Dependencies: OpenSSL 3.x and the lab certificate from the previous step. The `-www` option serves a minimal page. Keep this running in a separate terminal while testing. Not executed here.

A Python alternative gives more control over client certificate policy:

```python
import ssl
import socket

ctx = ssl.SSLContext(ssl.PROTOCOL_TLS_SERVER)
ctx.minimum_version = ssl.TLSVersion.TLSv1_3
ctx.load_cert_chain("lab-server-cert.pem", "lab-server-key.pem")
# Uncomment to require client certificates:
# ctx.verify_mode = ssl.CERT_REQUIRED
# ctx.load_verify_locations(cafile="lab-ca-cert.pem")

with socket.socket() as srv:
    srv.bind(("127.0.0.1", 8443))
    srv.listen(1)
    conn, _ = srv.accept()
    with ctx.wrap_socket(conn, server_side=True) as tls:
        tls.sendall(b"lab ok")
```

Objective: create a minimal TLS 1.3 listener with an explicit minimum version. Dependencies: Python 3.11 standard library. Expected output: a client receives `lab ok`. Not executed here.

---

## 4. Checking the Negotiated Parameters

```bash
openssl s_client -connect localhost:8443 -tls1_3 \
  -CAfile lab-ca-cert.pem -servername localhost -brief
```

Objective: verify the negotiated protocol, cipher suite, and certificate verification result. Dependencies: OpenSSL 3.x and a running lab server. Expected output includes `Protocol version: TLSv1.3`, the selected cipher, and `Verification: OK`. Not executed here.

Useful flags:

| Flag | Purpose |
|---|---|
| `-tls1_2` or `-tls1_3` | Restrict the offered version |
| `-ciphersuites` | Set TLS 1.3 suites |
| `-cipher` | Set TLS 1.2 suites |
| `-CAfile` | Specify a trusted CA instead of system defaults |
| `-servername` | Send SNI |
| `-alpn` | Offer application protocols |
| `-msg` | Print handshake messages |
| `-early_data` | Send 0-RTT data when a ticket allows it |

Exact flag names and behavior vary across OpenSSL versions; check `openssl s_client -help`.

---

## 5. Testing With Python

```python
import ssl
import socket

ctx = ssl.create_default_context(cafile="lab-ca-cert.pem")
ctx.check_hostname = True
ctx.verify_mode = ssl.CERT_REQUIRED

with socket.create_connection(("localhost", 8443)) as raw:
    with ctx.wrap_socket(raw, server_hostname="localhost") as tls:
        print(tls.version())
        print(tls.cipher())
        print(tls.getpeercert()["subjectAltName"])
```

Objective: verify chain, hostname, version, and cipher from a client. Dependencies: Python 3.11 and the lab CA. Expected output: `TLSv1.3`, a cipher tuple, and the SAN list. Common errors: using `localhost` as an IP string, omitting `server_hostname`, or pointing `cafile` at the leaf instead of the CA. Illustrative code, not executed here.

Use `ssl._create_unverified_context()` only to observe a broken lab server; never in a real client.

---

## 6. Observing the Handshake

Wireshark or TShark can display message types. A capture filter of `tcp port 8443` and a display filter of `tls.handshake.type` will show ClientHello and ServerHello in cleartext; later handshake messages are encrypted.

```bash
tshark -i lo -f "tcp port 8443" -Y "tls.handshake.type" -V
```

Objective: print TLS handshake message details from loopback traffic. Dependencies: TShark and permission to capture on the loopback interface. Expected output includes handshake type fields. Not executed here.

To decrypt the rest, set the `SSLKEYLOGFILE` environment variable in the client and load that file into Wireshark's TLS preferences. This works only when you control both endpoints. Enable it only in the lab, since the file contains session secrets.

---

## 7. Testing Specific Properties

### Versions and Downgrade

Connect with a TLS 1.2-only client to a TLS 1.3-capable server and inspect ServerHello.random's last eight bytes for the DOWNGRD pattern. See [[Downgrade-Attacks]].

### Cipher Suites

Offer two suites and confirm the server picks one of them. Confirm that removing both causes a handshake_failure rather than a silent fallback. See [[Cipher-Suites]].

### Resumption

Use OpenSSL's `-sess_out` and `-sess_in` to save and reuse session state. Confirm in Wireshark that the resumed handshake omits Certificate and CertificateVerify. See [[Session-Resumption]].

### Client Authentication

Uncomment the verification lines in the Python server, generate a client certificate, and connect with `openssl s_client -cert ... -key ...`. Confirm that a connection without a client certificate is rejected. See [[Mutual-TLS]].

### ALPN

Offer `-alpn h2,http/1.1` and confirm the server selects one. Confirm that a server with no common protocol sends a fatal alert. See [[TLS-Extensions]].

---

## 8. Automated Scanners

Tools such as testssl.sh and sslyze can enumerate supported versions, suites, and common misconfigurations. They are useful for auditing a lab server and for verifying that a configuration change had the intended effect.

Use them only on systems you own or are explicitly authorized to test. Scanner output can be noisy and version-dependent, so confirm important findings by hand with `s_client` or a packet capture. Keep tool versions current, because TLS feature detection changes over time.

---

## 9. Configuration Checklist

- TLS 1.3 enabled and preferred; TLS 1.2 enabled strictly if needed for interoperability.
- SSL 2, SSL 3, TLS 1.0, and TLS 1.1 disabled.
- Only AEAD cipher suites; no NULL, RC4, export, or CBC suites.
- Forward-secret key exchange required.
- Strong certificate chain with SAN matching the hostname.
- Ticket lifetime limited and ticket keys rotated.
- 0-RTT disabled unless the application defines safe uses.
- ALPN and strict transport policy enforced where applicable.
- Libraries patched; custom parsers fuzzed.
- Logs checked for handshake failures and unusual alert patterns.

RFC 9325 and NIST SP 800-52 Rev. 2 are the primary references; check for newer revisions of the NIST document.

---

## 10. Summary

A small local lab can demonstrate nearly every TLS security property: chain and hostname validation, version and suite negotiation, encrypted handshake messages, resumption, client authentication, and ALPN. Combine OpenSSL command-line tools, Python's `ssl` module, and packet capture with key logging, and keep all testing inside an isolated environment.

---

## References

- [RFC 9325: Recommendations for Secure Use of Transport Layer Security and Datagram Transport Layer Security](https://www.rfc-editor.org/rfc/rfc9325) — IETF, 2022. Accessed 2026-11-24.
- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — IETF, 2018. Original specification, obsoleted by RFC 9846. Accessed 2026-11-24.
- [RFC 9846: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc9846) — IETF, July 2026. Current specification, backward-compatible minor update of RFC 8446. Accessed 2026-11-24.
- [NIST SP 800-52 Rev. 2: Guidelines for the Selection, Configuration, and Use of Transport Layer Security Implementations](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-52r2.pdf) — NIST, 2019. Accessed 2026-11-24.
- [OpenSSL s_client documentation](https://docs.openssl.org/master/man1/openssl-s_client/) — OpenSSL Project, current. Accessed 2026-11-24.
- [Python ssl documentation](https://docs.python.org/3/library/ssl.html) — Python Software Foundation, current. Accessed 2026-11-24.
- [Wireshark TLS documentation](https://www.wireshark.org/docs/wsug_html_chunked/ChProtoTLSSecure.html) — Wireshark Project, current. Accessed 2026-11-24.
