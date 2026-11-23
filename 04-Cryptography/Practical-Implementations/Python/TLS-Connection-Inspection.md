---
title: "TLS Connection Inspection"
aliases:
  - Python TLS Inspection Lab
  - Local TLS Server and Cipher Inspection
tags:
  - cryptography
  - python
  - tls
  - lab
type: lab
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# TLS Connection Inspection

> [!info]+ Key idea
>
> A TLS connection negotiates a protocol version, a cipher suite, and a server certificate. This lab starts a local TLS 1.3 server with a self-signed certificate, connects to it with Python's `ssl` module, and inspects the negotiated parameters. It also shows why a default client rejects a self-signed certificate.

> [!warning+] Localhost only
>
> The server listens on `127.0.0.1` with a throwaway self-signed certificate. It does not expose a service to any network. Never disable certificate verification in real clients or connect to systems you do not own.

## Lab Title

TLS Connection Inspection — establishing a local TLS 1.3 session, reading the negotiated version and cipher, parsing the peer certificate, and observing verification failure.

## Objective

By the end of this lab you will be able to:

1. Create a self-signed certificate for a local TLS server.
2. Run a minimal TLS server and client on `127.0.0.1`.
3. Read the negotiated protocol version and cipher suite.
4. Parse the peer certificate from DER bytes.
5. Explain why a strict client rejects the lab certificate.
6. Relate the observed parameters to [[TLS-1.3]] and [[Cipher-Suites]].

## Difficulty

Intermediate. You need [[Introduction-to-TLS]], [[TLS-Handshake]], and [[Certificate-Inspection]].

## Learning Outcomes

After completing this lab you can:

- Describe the simplified TLS 1.3 handshake sequence.
- Explain what cipher suite negotiation selects in TLS 1.3.
- Distinguish encryption from authentication in a TLS connection.
- Explain the role of the certificate chain and hostname check.
- State where to go deeper for packet-level analysis with Wireshark or TShark.

## Prerequisites

- [[TLS-1.3]], [[TLS-Handshake]], [[Cipher-Suites]], [[Certificate-Verification]].
- [[Certificate-Inspection]] and [[AEAD-in-TLS]].
- Python 3.11+ with `cryptography` installed.

## Required Software

- Python 3.11+.
- `cryptography` version 42 or newer.
- Optional: Wireshark or TShark from `03-Network-Security/Practical-Labs/` for packet-level follow-up.

## Environment Setup

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install "cryptography>=42"
```

On Windows PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install --upgrade pip
pip install "cryptography>=42"
```

Validated with cryptography 50.0.0 and Python 3.13.

## Initial State

A fresh directory with an active environment. No certificate or server exists. The script generates everything in a temporary directory and removes it on exit.

## Step-by-Step Procedure

1. Confirm the environment and library version.
2. Create `tls_connection_inspection.py` with the code below.
3. Run it and read the negotiated version and cipher.
4. Confirm the peer certificate subject is `CN=localhost`.
5. Confirm a strict verification context rejects the self-signed certificate.
6. Complete verification and cleanup.

## Commands and Code

```python
"""Local TLS 1.3 connection inspection lab. Certificate is disposable."""

import datetime
import socket
import ssl
import tempfile
import threading
from pathlib import Path

from cryptography import x509
from cryptography.hazmat.primitives import hashes, serialization
from cryptography.hazmat.primitives.asymmetric import rsa
from cryptography.x509.oid import NameOID


def make_material(directory: Path) -> tuple[Path, Path]:
    """Write a self-signed localhost certificate and key to temporary files."""
    key = rsa.generate_private_key(public_exponent=65537, key_size=2048)
    name = x509.Name([x509.NameAttribute(NameOID.COMMON_NAME, "localhost")])
    now = datetime.datetime.now(datetime.timezone.utc)
    cert = (
        x509.CertificateBuilder()
        .subject_name(name)
        .issuer_name(name)
        .public_key(key.public_key())
        .serial_number(x509.random_serial_number())
        .not_valid_before(now - datetime.timedelta(days=1))
        .not_valid_after(now + datetime.timedelta(days=7))
        .sign(key, hashes.SHA256())
    )
    cert_path = directory / "cert.pem"
    key_path = directory / "key.pem"
    cert_path.write_bytes(cert.public_bytes(serialization.Encoding.PEM))
    key_path.write_bytes(
        key.private_bytes(
            encoding=serialization.Encoding.PEM,
            format=serialization.PrivateFormat.TraditionalOpenSSL,
            encryption_algorithm=serialization.NoEncryption(),
        )
    )
    return cert_path, key_path


def main() -> None:
    with tempfile.TemporaryDirectory(prefix="tls-lab-") as tmp:
        cert_path, key_path = make_material(Path(tmp))

        server_context = ssl.SSLContext(ssl.PROTOCOL_TLS_SERVER)
        server_context.load_cert_chain(str(cert_path), str(key_path))
        listener = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
        listener.bind(("127.0.0.1", 0))
        listener.listen(1)
        port = listener.getsockname()[1]

        def serve(sock: socket.socket) -> None:
            try:
                raw, _ = sock.accept()
                with server_context.wrap_socket(raw, server_side=True) as connection:
                    connection.sendall(b"hello from lab TLS")
            except OSError:
                pass

        thread = threading.Thread(target=serve, args=(listener,))
        thread.start()

        # Permissive client for inspection only; verification is disabled here.
        client_context = ssl.SSLContext(ssl.PROTOCOL_TLS_CLIENT)
        client_context.check_hostname = False
        client_context.verify_mode = ssl.CERT_NONE
        with socket.create_connection(("127.0.0.1", port)) as raw:
            with client_context.wrap_socket(raw, server_hostname="localhost") as tls:
                print("Local TLS inspection (self-signed lab certificate)")
                print("  negotiated version:", tls.version())
                name, protocol, bits = tls.cipher()
                print("  cipher suite:", name)
                print("  cipher protocol:", protocol)
                print("  symmetric bits:", bits)
                peer = x509.load_der_x509_certificate(tls.getpeercert(binary_form=True))
                print("  peer subject:", peer.subject.rfc4514_string())
                print("  application data:", tls.recv(100).decode())
        thread.join()
        listener.close()

        # A normally configured client must reject the self-signed certificate.
        strict = ssl.create_default_context()
        listener2 = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
        listener2.bind(("127.0.0.1", 0))
        listener2.listen(1)
        port2 = listener2.getsockname()[1]
        thread2 = threading.Thread(target=serve, args=(listener2,), daemon=True)
        try:
            with socket.create_connection(("127.0.0.1", port2)) as raw:
                with strict.wrap_socket(raw, server_hostname="localhost"):
                    print("\nStrict client accepted the certificate: True")
        except ssl.SSLCertVerificationError:
            print("\nStrict client accepted the certificate: False")
        listener2.close()


if __name__ == "__main__":
    main()
```

Line-by-line notes on the important parts:

- `make_material` generates a throwaway RSA key and self-signed certificate for `localhost`, writing PEM files to a temporary directory.
- `listener.bind(("127.0.0.1", 0))` asks the operating system for a free port, avoiding conflicts. The server thread accepts one connection and sends a short message.
- `ssl.SSLContext(ssl.PROTOCOL_TLS_CLIENT)` with `check_hostname = False` and `verify_mode = ssl.CERT_NONE` is used only to inspect a self-signed lab certificate. This configuration is insecure and must never appear in production.
- `tls.version()` and `tls.cipher()` report the negotiated parameters. In TLS 1.3, the cipher name describes the AEAD and hash, for example `TLS_AES_256_GCM_SHA384`.
- `getpeercert(binary_form=True)` returns DER bytes, parsed with `x509.load_der_x509_certificate` as in [[Certificate-Inspection]].
- The final block uses `ssl.create_default_context()`, which requires a trusted chain and hostname match. It raises `SSLCertVerificationError` for the lab certificate, demonstrating that inspection is not trust.
- The `serve` function is reused for the second listener with a daemon thread so the script can exit cleanly after the expected failure.

Run it:

```bash
python tls_connection_inspection.py
```

## Expected Output

Illustrative output from Python 3.13 with OpenSSL 3.x follows. The cipher suite depends on the local OpenSSL build, so that line is environment-dependent.

```text
Local TLS inspection (self-signed lab certificate)
  negotiated version: TLSv1.3
  cipher suite: TLS_AES_256_GCM_SHA384
  cipher protocol: TLSv1.3
  symmetric bits: 256
  peer subject: CN=localhost
  application data: hello from lab TLS

Strict client accepted the certificate: False
```

A different OpenSSL build may negotiate `TLS_AES_128_GCM_SHA256` or `TLS_CHACHA20_POLY1305_SHA256`. All three are valid TLS 1.3 AEAD suites.

## Technical Explanation

TLS 1.3 separates key agreement and authentication from the cipher suite. The handshake agrees on a key share, usually X25519, and the server authenticates with a certificate and signature. The cipher suite then names only the AEAD and hash used to protect records, which is why TLS 1.3 suites have shorter names than TLS 1.2 suites.

The server certificate is sent during the handshake and can be inspected without being trusted. Trust requires building a chain to a locally trusted root and checking hostname, validity, and purpose. A self-signed leaf fails all of those checks, which is exactly what the strict client demonstrates.

The negotiated cipher name such as `TLS_AES_256_GCM_SHA384` means AES-256-GCM for record encryption and SHA-384 for the handshake transcript hash and HKDF. The relationship between HKDF, transcript hashes, and traffic keys is explained in [[HKDF-in-TLS]] and [[AEAD-in-TLS]].

This lab inspects the result of a handshake, not its individual messages. To see ClientHello, ServerHello, Key Share, and Finished messages on the wire, capture localhost traffic with Wireshark or TShark and map it to [[TLS-Handshake]].

```mermaid
sequenceDiagram
    participant Client
    participant Server
    Client->>Server: ClientHello with key share
    Server->>Client: ServerHello with key share
    Server->>Client: Certificate and CertificateVerify
    Server->>Client: Finished
    Client->>Server: Finished
    Client->>Server: Application data
```

The diagram shows the simplified TLS 1.3 flow. After the key shares are exchanged, both sides derive traffic keys with HKDF. The certificate and CertificateVerify messages authenticate the server, and the Finished messages confirm that both sides agree on the transcript.

## Mathematical Explanation

TLS 1.3 derives traffic secrets with HKDF. After an X25519 exchange produces shared secret $Z$, the early secret is:

$$\text{EarlySecret} = \text{Extract}(0, Z)$$

and the handshake traffic secret is:

$$\text{HTS} = \text{Expand}(\text{EarlySecret}, \text{"c hs traffic"} \| \text{Hash(transcript)})$$

Define the variables:

- $Z$ is the Diffie-Hellman shared secret from [[X25519-Key-Exchange]].
- $\text{Hash(transcript)}$ binds the derived keys to all prior handshake messages.
- The label strings are fixed by RFC 8446 and provide domain separation.

Record protection then uses AES-GCM or ChaCha20-Poly1305 with keys derived from these secrets and per-record nonces. Transcript hashing means an attacker who modifies any handshake message causes the Finished verification to fail.

## Security Analysis

Disabling verification for inspection is safe only because the server is local and disposable. In any real client, `check_hostname` must remain `True` and `verify_mode` must be `CERT_REQUIRED`. Disabling either exposes the connection to man-in-the-middle attacks described in [[Man-in-the-Middle-Crypto]].

The cipher suite alone does not tell the whole security story. The key exchange method, certificate strength, signature algorithm, and protocol version all matter. TLS 1.3 removes weak options such as static RSA key transport and CBC modes, as discussed in [[TLS-Configuration-and-Testing]].

Localhost capture may be restricted by the operating system loopback interface. If packet inspection shows nothing, use a dedicated lab VM with a virtual interface, as suggested in the learning plan's environment section.

TLS 1.3 also includes explicit downgrade protection. A client that negotiates TLS 1.2 while its ClientHello advertised TLS 1.3 checks a special sentinel in the server's signature; if the sentinel is present, the client aborts. This makes it difficult for an attacker to strip the version down without detection, a failure mode studied in [[Downgrade-Attacks-Crypto]]. The negotiated version printed by this lab is the end result of that protection working as intended.

## Verification

1. Confirm the negotiated version is `TLSv1.3`.
2. Confirm the cipher name is one of the three TLS 1.3 AEAD suites.
3. Confirm the peer subject is `CN=localhost`.
4. Confirm the application data is received intact.
5. Confirm the strict client rejects the self-signed certificate.
6. Confirm the listener binds only to `127.0.0.1`.
7. Confirm temporary certificate files are removed after the run.

## Common Errors

- Forgetting to start the server thread before connecting, causing a timeout.
- Reusing a permissive SSL context outside a lab.
- Expecting a TLS 1.2-style cipher name with key exchange included.
- Confusing certificate parsing with certificate validation.
- Binding to `0.0.0.0` instead of `127.0.0.1`.

## Troubleshooting

If the connection times out, confirm the thread started and that no firewall blocks loopback. If verification does not fail in the strict block, confirm `ssl.create_default_context()` is used and the certificate is not installed in a trust store. If the cipher differs from the expected output, treat it as an environment difference rather than an error.

## Cleanup

```bash
deactivate
cd ..
rm -rf tls-connection-inspection-lab
```

On Windows PowerShell use `Remove-Item -Recurse -Force tls-connection-inspection-lab`. `TemporaryDirectory` removes the certificate and key files automatically.

## Knowledge Check

1. What does a TLS 1.3 cipher suite name specify?
2. Why must hostname checking accompany chain validation?
3. What does the Finished message prove?
4. Why is inspecting a certificate different from trusting it?
5. How does the transcript hash bind handshake messages to keys?
6. Where would you look to observe individual handshake messages on the wire?

## References

- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — IETF, 2018. Accessed 2026-11-24.
- [Python Documentation: ssl](https://docs.python.org/3/library/ssl.html) — Python Software Foundation, current. Accessed 2026-11-24.
- [Python cryptography documentation: X.509](https://cryptography.io/en/latest/x509/) — Python Cryptographic Authority, current. Accessed 2026-11-24.
- [RFC 5280: X.509 Certificate and CRL Profile](https://www.rfc-editor.org/rfc/rfc5280) — IETF, 2008. Accessed 2026-11-24.
- [Mozilla TLS Configuration Guidance](https://wiki.mozilla.org/Security/Server_Side_TLS) — Mozilla, current. Accessed 2026-11-24.
