---
title: Certificate Exchange in TLS
aliases:
  - Certificate Message
  - TLS Certificate Chain
tags:
  - cryptography
  - protocols
  - tls
  - pki
type: protocol
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Certificate Exchange in TLS

> [!info]+ Key idea
>
> The TLS Certificate message carries the chain that lets the peer validate a public key and bind it to a name. In TLS 1.3 this message is encrypted with handshake traffic keys, so an observer cannot read the server's identity from the handshake.

---

> [!note]+ Standards status
>
> TLS 1.3 was originally specified in RFC 8446 (August 2018). The current specification is RFC 9846 (July 2026), a backward-compatible minor update that keeps the version number 1.3 and obsoletes RFC 8446. Among other clarifications, RFC 9846 forbids reusing key shares between connections, forbids negotiating TLS 1.0 and TLS 1.1, makes a key update before the usage limit a MUST, limits the number of KeyUpdate messages, adds the general_error alert, and replaces the term master secret with main secret. Section numbers quoted from RFC 8446 correspond to the same material in RFC 9846.

## 1. Purpose

Certificate exchange supplies the credential used for authentication. The server sends its certificate chain in a Certificate message; the client sends its own chain only if the server requested one. The receiving side validates the chain and then uses the leaf public key to verify the CertificateVerify signature.

The general X.509 infrastructure is covered in [[Public-Key-Infrastructure]] and [[Public-Key-Certificates]]. This note focuses on how certificates are carried in TLS and what changes between TLS 1.2 and TLS 1.3. The validation algorithm itself is in [[Certificate-Verification]].

---

## 2. Message Structure

```text
struct {
    opaque certificate_request_context<0..2^8-1>;
    CertificateEntry certificate_list<0..2^24-1>;
} Certificate;

struct {
    opaque cert_data<1..2^24-1>;
    Extension extensions<0..2^16-2>;
} CertificateEntry;
```

The certificate_request_context is empty in server Certificate messages and echoes the context from CertificateRequest in client Certificate messages. The certificate_list begins with the end-entity or leaf certificate, followed by intermediate certificates. The root anchor is normally omitted because the receiver must already have it in its trust store.

Per-certificate extensions can carry OCSP status information, signed certificate timestamps from certificate transparency logs, or other metadata. TLS 1.3 also defines a compress_certificate extension using RFC 8879, which can reduce handshake size substantially.

---

## 3. Chain Construction

A correct chain has three properties.

- Each certificate is signed by the private key corresponding to the next certificate's public key, except the last, which chains to a locally trusted root.
- Basic constraints allow each intermediate to act as a CA, and path length constraints are respected.
- The leaf certificate's subject alternative name matches the requested hostname, and its key usage permits digital signature.

```mermaid
flowchart TD
    CLIENT["Relying party with trust store"] --> LEAF["Leaf certificate"]
    LEAF --> SIG1["Signature by intermediate"]
    SIG1 --> INT["Intermediate CA certificate"]
    INT --> SIG2["Signature by root"]
    SIG2 --> ROOT["Trusted root certificate"]
    ROOT --> POLICY["Check validity and name constraints"]
    POLICY --> KEY["Accept leaf public key"]
```

The TLS implementation does not decide trust policy on its own; it consults the application's trust store. That is why a certificate valid in one browser may fail in another, and why pinning or a restricted trust store changes behavior. See [[Certificate-Pinning]].

---

## 4. Encryption of the Certificate Message

In TLS 1.2 the server's Certificate message was sent in cleartext. An observer could read the subject name, subject alternative names, issuer, and validity period. TLS 1.3 encrypts it with server handshake traffic keys derived from the fresh key exchange.

This is a privacy improvement with three consequences.

- Passive observers cannot enumerate which sites a user visits from certificate contents alone.
- Active attackers cannot modify the chain without invalidating the AEAD tag on the record.
- Debugging requires key logging or access to the endpoint, because packet captures show encrypted bytes.

The ClientHello is still visible, so SNI may reveal the hostname. Encrypted client hello is an evolving effort to close that gap; treat it as in progress rather than settled.

---

## 5. Certificate Request and Client Chains

If the server wants client authentication, it sends CertificateRequest before its own Certificate message. The request specifies acceptable signature algorithms, certificate authorities, and certificate types. The client responds after the server's Finished with its own Certificate and CertificateVerify.

If the client has no suitable certificate, it sends an empty certificate_list. The server then decides whether to allow the connection to continue. Mutual TLS is described in [[Mutual-TLS]].

Post-handshake authentication allows a server to request a certificate after the main handshake, provided the client advertised post_handshake_auth. RFC 9325 warns about using this with multiplexed protocols because of pitfalls similar to TLS 1.2 renegotiation.

---

## 6. Certificate Status and Transparency

Two extensions commonly appear in TLS certificates.

- OCSP stapling lets the server include a time-stamped status response from the CA, so the client does not need a separate network request. Status information can be carried as a CertificateEntry extension.
- Signed certificate timestamps from certificate transparency logs provide evidence that a certificate was publicly logged. This makes mis-issuance harder to hide.

Revocation checking is deployment-specific. RFC 9325 discusses revocation and notes that clients and servers should have a policy. A client that ignores revocation accepts certificates known to be compromised; a client that requires online revocation checks adds latency and privacy leaks.

---

## 7. Inspecting Chains Locally

```bash
openssl s_client -connect localhost:8443 -showcerts -tls1_3
```

Objective: print the certificate chain presented by a local TLS server. Dependencies: OpenSSL 3.x and a local server with a lab chain. Expected output: one or more PEM blocks beginning with `-----BEGIN CERTIFICATE-----`. The leaf comes first. Not executed here.

To generate a small lab chain:

```bash
openssl req -x509 -newkey rsa:2048 -keyout ca-key.pem -out ca-cert.pem -days 30 -nodes -subj "/CN=Lab CA"
openssl req -newkey rsa:2048 -keyout server-key.pem -out server.csr -nodes -subj "/CN=localhost"
openssl x509 -req -in server.csr -CA ca-cert.pem -CAkey ca-key.pem -CAcreateserial -out server-cert.pem -days 30
```

Objective: create a short-lived CA and a server certificate for local testing. Dependencies: OpenSSL 3.x. Use only inside an isolated lab. The `-nodes` flag means the private key is unencrypted; acceptable for throwaway lab keys only. Exact prompt behavior varies by OpenSSL version. Verify with local help. Not executed here.

---

## 8. Common Errors

- Sending the root certificate in the chain when it is not needed.
- Omitting an intermediate, causing path construction to fail.
- Using a leaf certificate without digitalSignature key usage.
- Sending certificates in the wrong order.
- Forgetting that the certificate_request_context must be echoed in client Certificate messages.
- Assuming encryption of the Certificate message removes the need for hostname validation.
- Treating a certificate transparency SCT as equivalent to chain validation.

Each of these produces either a handshake failure or a false sense of security. [[Certificate-Verification]] expands on the validation checks.

---

## 9. Summary

Certificate exchange carries the chain that binds a public key to an identity. TLS 1.3 encrypts this message and binds it to the transcript, so an attacker cannot read or alter it. The receiver must still perform full X.509 validation and hostname matching before using the leaf key to verify CertificateVerify.

---

## 9. Worked Example: A Three-Certificate Chain

A server presents three DER-encoded certificates in its Certificate message. The leaf is for `api.example.test`, issued by `Example Intermediate G2`, whose certificate is issued by `Example Root CA`. The client's trust store contains only `Example Root CA`.

The validator builds the path leaf to intermediate to root. It verifies the leaf signature with the intermediate's public key and the intermediate signature with the root's public key. It checks that each certificate's validity window contains the current time, that the intermediate has basicConstraints CA:TRUE, and that pathLenConstraint is not exceeded. It verifies that the leaf's subject alternative name contains `api.example.test` and that its key usage includes digitalSignature.

If any check fails, the handshake aborts. Suppose the intermediate is missing from the message. Some clients can fetch it from AIA information in the leaf, but many cannot; the robust server sends the full chain except the root. Suppose instead the leaf uses a common name but no subject alternative name. Modern clients reject it, because common-name handling is inconsistent across implementations.

In TLS 1.3 all of these bytes are encrypted with server handshake traffic keys. A passive observer sees only an encrypted record, not the certificate names. In TLS 1.2 the same chain was visible in cleartext.

---

## 10. Frequently Asked Questions

Why is the root usually omitted? The client must already have the root in its trust store; sending it does not add trust and wastes bytes. Some implementations tolerate it, but omitting it is standard.

What is a CertificateEntry extension used for? It can carry OCSP status information or signed certificate timestamps, allowing the client to check revocation or transparency evidence without a separate network request.

Does certificate compression weaken security? RFC 8879 compression is applied to the certificate message after encryption keys are available. CRIME-style attacks on TLS record compression do not apply, as RFC 9325 notes.

What if a client has no suitable certificate in mutual TLS? It sends an empty certificate_list. The server decides whether to proceed.

Can the chain be validated before the handshake completes? Yes, once the Certificate message is received and decrypted. The client must validate before using the leaf key to verify CertificateVerify.

Is the certificate the same as the identity? No. It binds a public key to a name under a CA's signature. The peer must also prove possession of the private key, which CertificateVerify does.

---

## 11. Review Questions

1. What order are certificates in? Leaf first, then intermediates, root normally omitted.

2. Which name field should be matched against the hostname? The subject alternative name extension.

3. Why does TLS 1.3 encrypt the Certificate message? To prevent passive observers from learning the server identity and active attackers from modifying the chain.

4. What is the purpose of an SCT? Evidence that the certificate was submitted to a transparency log.

5. What happens if an intermediate is missing? Path construction may fail, depending on client support for AIA fetching.

---

## 12. Security Analysis

Certificate exchange is where PKI trust meets protocol execution. The TLS implementation supplies bytes; the application supplies policy through its trust store and hostname. A mismatch between the two is a common source of both failures and vulnerabilities.

An attacker who can add a CA to the trust store can impersonate any site. An attacker who can modify a certificate in transit in TLS 1.2 could previously strip or replace it; TLS 1.3's encrypted handshake removes that path. An attacker who can cause the client to skip hostname validation defeats name binding entirely even with a valid chain.

The practical defense is layered: a small, well-managed trust store; strict hostname checking; transparency monitoring; and, in controlled deployments, pinning. See [[Certificate-Verification]] and [[Certificate-Pinning]].

---

## References

- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — IETF, 2018. Original specification, obsoleted by RFC 9846. Accessed 2026-11-24.
- [RFC 9846: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc9846) — IETF, July 2026. Current specification, backward-compatible minor update of RFC 8446. Accessed 2026-11-24.
- [RFC 5280: Internet X.509 Public Key Infrastructure Certificate and Certificate Revocation List Profile](https://www.rfc-editor.org/rfc/rfc5280) — IETF, 2008. Accessed 2026-11-24.
- [RFC 9325: Recommendations for Secure Use of Transport Layer Security and Datagram Transport Layer Security](https://www.rfc-editor.org/rfc/rfc9325) — IETF, 2022. Accessed 2026-11-24.
- [RFC 8879: TLS Certificate Compression](https://www.rfc-editor.org/rfc/rfc8879) — IETF, 2021. Accessed 2026-11-24.
- [OpenSSL x509 documentation](https://docs.openssl.org/master/man1/openssl-x509/) — OpenSSL Project, current. Accessed 2026-11-24.
