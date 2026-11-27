---
title: TLS Cheat Sheet
module: References and Resources
category: Cheat Sheets
resource_type: cheat-sheet
difficulty: intermediate
status: ACTIVE
last_verified: 2026-11-27
tags:
  - cheat-sheet
  - networking
  - cryptography
  - tls
url: https://www.rfc-editor.org/rfc/rfc9846.txt
related_modules:
  - 01-Networking-Fundamentals/
  - 04-Cryptography/
  - 07-Web-Security/
  - 15-References-and-Resources/
---

# TLS Cheat Sheet

> [!info]+ Key idea
>
> Transport Layer Security provides authentication, confidentiality, and integrity for a channel over a reliable transport. TLS 1.3 is currently specified by RFC 9846, which obsoletes RFC 8446, RFC 5246, and several earlier documents.

## 1. Topic and Purpose

RFC 9846 was published in July 2026. It states that the primary goal of TLS is to provide a secure channel between two communicating peers, with authentication of the server, optional authentication of the client, confidentiality of data after establishment, and integrity that detects modification. The document is a minor update to TLS 1.3 that keeps the same version number while tightening requirements and clarifying unclear text. It explicitly obsoletes RFC 8446 and RFC 5246, forbids negotiating TLS 1.0 and 1.1, and forbids reuse of KeyShare values between connections.

The protocol has two main components. The handshake protocol authenticates the parties, negotiates algorithms, and establishes shared secrets. The record protocol uses those secrets to protect traffic in independently protected records. TLS is application protocol independent; HTTP, SMTP, and other protocols layer on top of it, but each must define how identity verification works.

This cheat sheet collects the handshake sequence, the cipher suite concept, the extensions, the OpenSSL commands used to inspect a session, and the common errors. It supports labs in `01-Networking-Fundamentals/Protocols/` and `04-Cryptography/Cryptographic-Protocols/`. It does not replace the mathematical treatment in those modules.

> [!warning]+ Standards status
>
> Many older notes cite RFC 8446 as the TLS 1.3 specification. RFC 9846 now obsoletes it. The handshake is backward compatible, so command output still shows `TLSv1.3`, but references should point to RFC 9846.

## 2. Prerequisites

- TCP and the client-server model from [[TCP-IP-Cheat-Sheet]].
- Basic cryptography vocabulary: symmetric encryption, public key encryption, digital signature, hash function, and key derivation.
- Certificate concepts: a signed document that binds a public key to a name. See the planned `Cheat-Sheets/Certificates-Cheat-Sheet.md`.
- `openssl` and `curl` available in the lab.
- A lab TLS server with a locally trusted certificate. Do not probe third-party servers.

## 3. Command Summary

| Command | Purpose | Basic syntax |
|---|---|---|
| `openssl s_client -connect` | Start a TLS connection and show details | `openssl s_client -connect lab.example:443` |
| `openssl s_client -showcerts` | Print the presented certificate chain | `openssl s_client -showcerts -connect lab.example:443` |
| `openssl s_client -tls1_3` | Require TLS 1.3 | `openssl s_client -tls1_3 -connect lab.example:443` |
| `openssl s_client -servername` | Send SNI for virtual hosting | `openssl s_client -servername lab.example -connect lab.example:443` |
| `openssl x509 -text` | Decode a certificate | `openssl x509 -in cert.pem -noout -text` |
| `openssl verify` | Validate a certificate chain | `openssl verify -CAfile ca.pem cert.pem` |
| `curl -v` | Show TLS details during an HTTPS request | `curl -v -I https://lab.example/` |
| `curl --tlsv1.3` | Request TLS 1.3 specifically | `curl --tlsv1.3 -I https://lab.example/` |
| `ss -tlnp` | Show listening TLS endpoints | `ss -tlnp` |

## 4. Syntax and Parameters

### Handshake phases in TLS 1.3

RFC 9846 describes three phases.

1. Key Exchange. The client sends ClientHello with a random nonce, offered versions, cipher suites, key share values, signature algorithms, and optionally PSK identities. The server replies with ServerHello selecting the parameters. Everything after this phase is encrypted.
2. Server Parameters. The server sends EncryptedExtensions for extensions that do not determine cryptographic parameters, and optionally CertificateRequest if it wants client authentication.
3. Authentication. The server sends Certificate, CertificateVerify, and Finished. The client may send its own Certificate and CertificateVerify, then Finished. Finished is a MAC over the handshake that provides key confirmation and integrity.

If the client's key share is unacceptable, the server sends HelloRetryRequest and the client restarts with a suitable share. The handshake transcript includes both ClientHello messages. If no common parameters exist, the server aborts with an alert.

### Key exchange modes

RFC 9846 lists three basic modes: asymmetric key exchange, pre-shared key (PSK), and combined PSK with asymmetric key exchange. Asymmetric key exchange includes Diffie-Hellman over finite fields or elliptic curves; other specifications define key encapsulation mechanisms. A PSK obtained from a previous handshake provides resumption. A PSK used alone loses forward secrecy for application data. A low-entropy PSK is subject to dictionary attacks and is not a strong password-based authenticated key exchange.

### Cipher suites

TLS 1.3 separates the record protection algorithm and hash from authentication and key exchange. A suite name such as `TLS_AES_256_GCM_SHA384` names an AEAD algorithm and a hash. Static RSA and Diffie-Hellman cipher suites were removed. All public-key based key exchanges provide forward secrecy. Compression and DSA were removed. RFC 9846 removes earlier text requiring RSA PSS, matching a later specification.

### Extensions

| Extension | Purpose |
|---|---|
| `supported_versions` | Lists TLS versions the client supports |
| `key_share` | Carries the client's ephemeral key exchange value |
| `supported_groups` | Lists supported key exchange groups |
| `signature_algorithms` | Lists acceptable signature algorithms |
| `signature_algorithms_cert` | Lists algorithms acceptable for certificates |
| `pre_shared_key` | Identifies PSKs offered by the client |
| `psk_key_exchange_modes` | States which PSK modes are allowed |
| `early_data` | Requests 0-RTT data |
| `server_name` | Sends the requested hostname, commonly called SNI |
| `application_layer_protocol_negotiation` | Selects HTTP versions such as `h2` or `http/1.1` |

### 0-RTT caution

0-RTT data uses a PSK to send application data in the first flight. RFC 9846 states two important weaknesses: the protocol provides no forward secrecy guarantee for that data, and there are no guarantees of non-replay between connections. A server must apply anti-replay measures such as single-use tickets or freshness checks. Applications should not use 0-RTT for non-idempotent actions without careful design.

### `openssl s_client`

`openssl s_client` connects to a TLS server and prints negotiation details. `-connect host:port` gives the target. `-showcerts` prints all certificates in the chain. `-servername` sets the Server Name Indication value, which many virtual hosts require. `-tls1_3` restricts the version. `-CAfile` selects a trust anchor for verification. `-quiet` suppresses the certificate dump. The command can send data from standard input, so keep the lab session controlled.

```bash
openssl s_client -connect lab.example:443 -servername lab.example -showcerts
```

`openssl x509 -in cert.pem -noout -text` decodes a saved certificate and prints subject, issuer, validity dates, public key, and extensions. `openssl verify -CAfile ca.pem cert.pem` checks whether the chain is valid for the supplied trust anchor.

### `curl --tlsv1.3`

`curl` uses a TLS library to negotiate HTTPS. `--tlsv1.3` restricts the offered version. `-v` prints the negotiated version, cipher, certificate subject, issuer, and ALPN result. `-I` requests headers only. `-k` disables verification and is limited to lab certificates.

```bash
curl --tlsv1.3 -v -I https://lab.example/
```

## 5. Practical Examples

### Example 1 — Inspect a lab TLS session

```bash
openssl s_client -connect lab.example:443 -servername lab.example </dev/null
```

Redirecting standard input from `/dev/null` lets the command exit after the handshake. Illustrative output includes `Protocol : TLSv1.3`, `Ciphersuite : TLS_AES_256_GCM_SHA384`, and a verification result.

### Example 2 — Validate the chain against a lab CA

```bash
openssl s_client -connect lab.example:443 -servername lab.example -CAfile /etc/ssl/lab/ca.pem -verify_return_error </dev/null
```

`-verify_return_error` stops if verification fails. A successful result confirms that the presented chain terminates at the supplied lab CA and that the name matches when `-servername` is used.

### Example 3 — Decode a saved certificate

```bash
openssl x509 -in lab-cert.pem -noout -subject -issuer -dates
```

The flags select only the subject, issuer, and validity dates. This is useful for checking whether a lab certificate has expired.

### Example 4 — Compare versions in curl

```bash
curl -v --tlsv1.3 -I https://lab.example/ 2>&1 | grep -E "TLSv|subject:|issuer:|ALPN"
```

The pipeline filters verbose lines. If the lab server only supports TLS 1.2, the command fails; that result is a configuration fact, not a vulnerability by itself.

### Example 5 — Observe ALPN selection

```bash
openssl s_client -connect lab.example:443 -servername lab.example -alpn h2,http/1.1 </dev/null
```

`-alpn` offers a comma-separated list of application protocols. The output shows which one the server selected. ALPN lets HTTP/2 and HTTP/1.1 coexist on the same port.

## 6. Output Format

Illustrative `openssl s_client` summary:

```text
CONNECTED(00000003)
---
Protocol  : TLSv1.3
Ciphersuite : TLS_AES_128_GCM_SHA256
Peer signing digest: SHA256
Verify return code: 0 (ok)
---
```

Illustrative certificate fields:

```text
subject=CN = lab.example
issuer=O = Synthetic Lab CA, CN = Synthetic Lab Root
notBefore=Nov 27 00:00:00 2026 GMT
notAfter=Nov 27 00:00:00 2027 GMT
```

All values are synthetic and shown for format only. No connection was made in this environment.

## 7. Common Errors

| Error | Cause | Fix |
|---|---|---|
| `verify error:num=20:unable to get local issuer certificate` | Trust anchor not supplied | Use `-CAfile` with the lab CA bundle |
| `verify error:num=18:self signed certificate` | Self-signed lab certificate | Add the lab CA or use `-k` only in lab |
| `hostname mismatch` | Certificate name differs from the host | Use `-servername` and check SAN entries |
| `alert handshake failure` | No common cipher, group, or version | Compare client and server configurations |
| `unsupported protocol` | Server rejects TLS 1.3 | Check the server version configuration |
| `wrong version number` | Plaintext received on a TLS port | Check the port and service type |
| `certificate has expired` | Validity window passed | Reissue the lab certificate |
| `no applications protocol defined` | ALPN not configured | Check server ALPN settings |

## 8. Troubleshooting

1. Confirm the listener with `ss -tlnp` on the lab server.
2. Confirm DNS or use a numeric address with `-servername` set to the expected name.
3. Run `openssl s_client` without options to see the raw negotiation result.
4. Add `-servername` if the server uses virtual hosting.
5. Add `-CAfile` to test trust separately from name matching.
6. Check validity dates with `openssl x509 -noout -dates`.
7. Compare offered and selected cipher suites. A mismatch often indicates an old configuration.
8. Use `curl -v` to view ALPN and the HTTP response after the handshake.
9. Record the negotiated version, cipher, issuer, and verification code in the lab notes.

## 9. Security Considerations

- TLS 1.3 encrypts handshake messages after ServerHello, so passive observers see less than in TLS 1.2. They can still see IP addresses, ports, and traffic patterns.
- TLS does not hide the length of transmitted data. RFC 9846 notes that records can be padded to obscure lengths.
- Do not disable verification outside a lab. A self-signed certificate in a lab must be explicitly trusted, not ignored.
- 0-RTT data is replayable and not forward secret. Do not use it for state-changing requests without anti-replay controls.
- A PSK derived from a password is weak. Use high-entropy secrets.
- Certificates expire and trust stores change. Recheck validity when a previously working lab connection fails.
- Do not treat a successful handshake as proof that the application is secure. Application flaws remain.
- Keep private keys out of notes and repositories. Use environment variables or lab key stores.

## 10. Related Notes

- [[HTTP-HTTPS-Cheat-Sheet]] — HTTP semantics and the `https` scheme.
- [[TCP-IP-Cheat-Sheet]] — transport underneath TLS.
- [[DNS-Cheat-Sheet]] — name resolution and certificate names.
- [[Netcat-Cheat-Sheet]] — raw connection comparison in a lab.
- [[Nmap-Cheat-Sheet]] — service version detection often reports TLS versions.

## References

- [RFC 9846: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc9846.txt) — IETF, July 2026. Fetched 2026-11-27. Confirmed the obsoletion of RFC 8446 and RFC 5246, the three handshake phases, the three key exchange modes, the 0-RTT warnings, and the cipher suite changes.
- [RFC 5280: Internet X.509 Public Key Infrastructure Certificate and Certificate Revocation List Profile](https://www.rfc-editor.org/rfc/rfc5280.txt) — IETF, May 2008. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
- [RFC 8996: Deprecating TLS 1.0 and TLS 1.1](https://www.rfc-editor.org/rfc/rfc8996.txt) — IETF, March 2021. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
- [OpenSSL command documentation](https://docs.openssl.org/master/man1/openssl-s_client/) — OpenSSL project. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
- [curl documentation](https://curl.se/docs/manpage.html) — curl project. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
