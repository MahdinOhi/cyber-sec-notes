---
title: "Lab: OpenSSL TLS Testing"
aliases:
  - openssl s_client s_server Lab
tags:
  - cryptography
  - openssl
  - lab
  - tls
type: lab
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Lab: OpenSSL TLS Testing

> [!info]+ Key idea
>
> `openssl s_server` and `openssl s_client` let you run a local TLS endpoint and inspect the handshake in detail. This lab starts a server bound to the loopback interface, connects with a client that trusts the lab CA, checks TLS 1.3 negotiation and hostname verification, and maps the observed messages to [[TLS-1.3]].

> [!warning]+ Loopback only
>
> Bind the server to `127.0.0.1` and use local dummy certificates. Do not expose a test server to a network, do not connect to public hosts, and do not install the lab CA in a system trust store. See [[TLS-Configuration-and-Testing]] for broader testing practice.

## Lab Title

Local TLS 1.3 Handshake Inspection with s_server and s_client

## Objective

You will start a local TLS server using the lab certificate, connect with a verifying client, inspect the negotiated protocol and cipher suite, test hostname verification, and compare TLS 1.3 with a forced TLS 1.2 connection. You will identify handshake messages and explain what each proves.

## Difficulty

Intermediate. You need the certificate generation lab and familiarity with TLS concepts; see [[TLS-Handshake]].

## Learning Outcomes

After completing this lab you will be able to:

- Start a local TLS server with `openssl s_server`.
- Connect with `openssl s_client` using `-CAfile`, `-verify_return_error`, and `-verify_hostname`.
- Confirm TLS 1.3 negotiation and inspect the cipher suite.
- Force TLS 1.2 and compare the handshake.
- Explain why hostname verification is separate from chain verification.
- Map observed messages to the TLS 1.3 handshake in [[TLS-1.3]].

## Prerequisites

- [[OpenSSL-Certificate-Generation]] and [[OpenSSL-Certificate-Verification]] from this category.
- [[Introduction-to-TLS]], [[TLS-1.3]], and [[TLS-Handshake]] from Module 5.
- Two terminal windows or a background process.

## Required Software

| Item | Purpose | Assumed version |
|---|---|---|
| OpenSSL CLI | TLS server and client | 3.x |
| Shell | Run processes | any |
| Local certificates | Server identity | from the certificate lab |

## Environment Setup

```bash
cd ~/crypto-labs/openssl/certs
openssl verify -CAfile lab_ca.crt lab_server.crt
```

The certificate must verify before you start the server. The server certificate has SAN entries for `DNS:localhost` and `IP:127.0.0.1`, which the client will check.

## Initial State

A directory containing the lab server key, server certificate, and CA certificate. No server is running. Port 8443 on the loopback interface should be free.

## Step-by-Step Procedure

1. Start `s_server` bound to 127.0.0.1 on port 8443 in one terminal.
2. Connect with `s_client` using the lab CA and hostname verification.
3. Inspect the negotiated version, cipher suite, and certificate chain.
4. Connect using the wrong hostname and observe the failure.
5. Force TLS 1.2 and compare.
6. Stop the server and clean up.

## Commands and Code

Start the local server:

```bash
openssl s_server \
  -accept 127.0.0.1:8443 \
  -cert lab_server.crt \
  -key lab_server.key \
  -CAfile lab_ca.crt \
  -tls1_3 \
  -ciphersuites TLS_AES_256_GCM_SHA384 \
  -www \
  -quiet
```

`-accept 127.0.0.1:8443` binds only to loopback, preventing external access. `-cert` and `-key` supply the server identity. `-CAfile` provides trusted CAs for client certificate verification if requested. `-tls1_3` restricts the server to TLS 1.3. `-ciphersuites` sets the TLS 1.3 cipher suite list; TLS 1.3 suites are separate from TLS 1.2 cipher suites. `-www` makes the server respond to HTTP requests with a status page. `-quiet` reduces diagnostic output.

Leave this running in one terminal. Use a second terminal for the client.

Connect and verify:

```bash
openssl s_client \
  -connect 127.0.0.1:8443 \
  -servername localhost \
  -CAfile lab_ca.crt \
  -verify_return_error \
  -verify_hostname localhost \
  -tls1_3 \
  -brief
```

`-connect` names the endpoint. `-servername localhost` sends the SNI extension so the server can select the right certificate. `-CAfile` supplies the lab trust anchor. `-verify_return_error` makes the client abort if chain verification fails instead of merely printing a warning. `-verify_hostname localhost` checks the certificate SAN against the requested name. `-tls1_3` restricts negotiation. `-brief` prints a concise summary instead of the full handshake dump.

Request a page:

```bash
printf 'GET / HTTP/1.0\r\n\r\n' | \
  openssl s_client -connect 127.0.0.1:8443 -servername localhost \
  -CAfile lab_ca.crt -verify_return_error -verify_hostname localhost \
  -tls1_3 -quiet 2>/dev/null
```

The `-quiet` flag suppresses handshake details so the HTTP response is readable. The `2>/dev/null` redirect hides certificate verification chatter from standard error.

Inspect the full handshake:

```bash
openssl s_client \
  -connect 127.0.0.1:8443 \
  -servername localhost \
  -CAfile lab_ca.crt \
  -verify_return_error \
  -verify_hostname localhost \
  -tls1_3 \
  -msg
```

`-msg` prints protocol messages in readable form. Look for ClientHello, ServerHello, EncryptedExtensions, Certificate, CertificateVerify, and Finished. These correspond to the TLS 1.3 handshake in [[TLS-Handshake]]. Note that most of the handshake after ServerHello is encrypted, so OpenSSL shows decrypted structures rather than raw bytes.

Test hostname failure:

```bash
openssl s_client \
  -connect 127.0.0.1:8443 \
  -servername wrong.example \
  -CAfile lab_ca.crt \
  -verify_return_error \
  -verify_hostname wrong.example \
  -tls1_3 -brief
```

The chain is still valid because it was signed by the lab CA, but the name does not match the SAN, so verification fails. This demonstrates why chain validation and hostname checking are separate steps.

Force TLS 1.2:

```bash
openssl s_server -accept 127.0.0.1:8444 \
  -cert lab_server.crt -key lab_server.key \
  -CAfile lab_ca.crt -tls1_2 -www -quiet
```

In a second terminal:

```bash
openssl s_client -connect 127.0.0.1:8444 \
  -servername localhost -CAfile lab_ca.crt \
  -verify_return_error -verify_hostname localhost \
  -tls1_2 -brief
```

TLS 1.2 uses a different cipher suite naming scheme and a longer handshake; see [[TLS-1.2]]. Compare the output with TLS 1.3.

Benchmark briefly:

```bash
openssl s_time -connect 127.0.0.1:8443 \
  -CAfile lab_ca.crt -servername localhost -new -time 3
```

`openssl s_time` measures connection performance. `-new` performs full handshakes rather than session resumption. `-time 3` limits the test to three seconds. Treat results as relative on an idle machine, not as a security metric.

## Expected Output

Illustrative output:

```text
Protocol version: TLSv1.3
Ciphersuite: TLS_AES_256_GCM_SHA384
Peer verification: OK
Hostname verification: OK
Verification: OK
```

The wrong-hostname run should fail with a hostname mismatch error. The TLS 1.2 run should report `TLSv1.2` and a cipher suite such as `ECDHE-RSA-AES256-GCM-SHA384`.

## Technical Explanation

TLS 1.3 handshake begins with the client sending a ClientHello containing supported versions, cipher suites, and key shares. The server replies with ServerHello selecting a version and suite, then sends its certificate and a CertificateVerify signature over the handshake transcript. Both sides derive session keys with HKDF and exchange Finished messages that authenticate the transcript.

The `-verify_return_error` flag is important. Without it, `s_client` prints verification errors but continues, which can mislead a tester into thinking the connection was secure. Always combine it with `-CAfile` and `-verify_hostname` for meaningful results.

SNI, set with `-servername`, lets a server hosting multiple certificates choose the right one. Hostname verification then compares the SAN in that certificate with the requested name. These are distinct steps: SNI is a client hint, verification is a security check.

TLS 1.3 cipher suites name only the AEAD and hash, for example `TLS_AES_256_GCM_SHA384`. Key exchange and authentication are negotiated separately through extensions. TLS 1.2 cipher suites bundle all algorithms into one name, which is one reason the lists look different.

### Reading the handshake output

When you use `-msg`, the messages appear in protocol order. ClientHello carries the client's supported versions, cipher suites, and key share. ServerHello selects a version and suite and supplies the server's key share. EncryptedExtensions carries extensions that are protected after ServerHello. Certificate and CertificateVerify provide the server's identity and a signature over the transcript. Finished authenticates the entire exchange. If any of these are missing or out of order, stop and investigate rather than accepting a connection that merely "works".

The `-brief` summary is easier to read but hides the transcript. Use it for quick checks and `-msg` or `-state` when diagnosing a handshake failure. The `-state` flag prints the state machine transitions, which is helpful for spotting where a connection stalls.

Remember that TLS 1.3 encrypts most of the handshake, so a raw packet capture shows less than the decrypted output from `s_client`. The decrypted view is exactly what a TLS endpoint sees, which is why it is the right teaching tool. For passive capture analysis, see [[Inspect-TLS-Handshake-Network]] in the network security labs.

## Mathematical Explanation

TLS 1.3 key derivation uses HKDF with the Diffie-Hellman shared secret as input keying material:

\[ \text{PRK} = \text{HKDF-Extract}(\text{salt}, \text{ECDHE secret}) \]

and then derives separate traffic secrets with HKDF-Expand using labels that include the handshake transcript hash. This gives key separation between directions and between handshake and application data. See [[HKDF-in-TLS]] and [[AEAD-in-TLS]].

The CertificateVerify signature covers a hash of the transcript up to that point, proving that the server possesses the private key corresponding to the certificate. An attacker who substitutes a certificate cannot produce this signature.

## Security Analysis

Local TLS testing with self-signed certificates is safe and useful. The risks come from misconfiguration patterns that can carry into production: disabling verification, accepting any hostname, using old protocol versions, or leaving a test server bound to all interfaces.

Never use `-verify_quiet` or skip `-verify_return_error` when the point is to validate trust. Testing with those flags only confirms that encryption happened, not that the peer was authenticated.

TLS 1.2 is not broken, but it carries more legacy baggage and more configuration choices than TLS 1.3. Prefer TLS 1.3 for new deployments and use TLS 1.2 only for compatibility; see [[TLS-Configuration-and-Testing]].

## Verification

Verify the following:

- TLS 1.3 is negotiated when both sides are restricted to it.
- The cipher suite is one of the TLS 1.3 AEAD suites.
- Chain verification and hostname verification both report success.
- A wrong hostname fails only the hostname check.
- TLS 1.2 uses a different suite name and a different handshake.
- The server is reachable only on 127.0.0.1.

## Common Errors

- Forgetting `-CAfile` on the client, causing chain verification to fail against the system trust store.
- Omitting `-verify_return_error`, so failures are printed but the connection continues.
- Using the wrong hostname in `-verify_hostname`, especially `127.0.0.1` when the SAN contains only DNS names; the lab certificate includes both.
- Port already in use, causing `s_server` to fail at startup.
- Confusing `-ciphers` with `-ciphersuites`. The former is TLS 1.2 and below; the latter is TLS 1.3.

## Troubleshooting

If the client reports a self-signed certificate error, check that `-CAfile lab_ca.crt` was supplied and that the server presented the leaf certificate, not the CA certificate.

If TLS 1.3 is not negotiated, verify that both server and client are restricted correctly and that the build supports TLS 1.3. Check `openssl version -a`.

If hostname verification fails for `localhost`, inspect SAN with `openssl x509 -ext subjectAltName`. Modern clients ignore the common name for this purpose.

## Cleanup

Stop both servers with Ctrl+C in their terminals. If they were started in the background, find and terminate them:

```bash
pkill -f 'openssl s_server' || true
```

Then leave the certificates in place for later labs. No keys were created in this lab.

## Knowledge Check

1. Why bind the test server to 127.0.0.1?
2. What does `-verify_return_error` change?
3. Why are hostname and chain verification separate checks?
4. How do TLS 1.3 cipher suite names differ from TLS 1.2 names?
5. Which TLS 1.3 handshake messages confirm that the server owns the private key?

## References

- [openssl-s_server command manual page](https://docs.openssl.org/3.0/man1/openssl-s_server/) — OpenSSL Project, 3.0. Accessed 2026-11-24.
- [openssl-s_client command manual page](https://docs.openssl.org/3.0/man1/openssl-s_client/) — OpenSSL Project, 3.0. Accessed 2026-11-24.
- [RFC 8446: TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446) — IETF, 2018. Accessed 2026-11-24.
- [RFC 5869: HKDF](https://www.rfc-editor.org/rfc/rfc5869) — IETF, 2010. Accessed 2026-11-24.
- [openssl-s_time command manual page](https://docs.openssl.org/3.0/man1/openssl-s_time/) — OpenSSL Project, 3.0. Accessed 2026-11-24.
