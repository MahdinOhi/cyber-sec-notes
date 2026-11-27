---
title: TLS Certificate Inspection
aliases:
  - Certificate Inspection
  - TLS Certificate Analysis
tags:
  - osint
  - tls
  - certificates
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# TLS Certificate Inspection

> [!info]+ Key idea
>
> A Transport Layer Security certificate states which names a service claims and which authority issued the claim. Inspecting it reveals names, issuer, and validity dates, but fetching it from a server is direct interaction and needs authorisation.

This note explains certificate structure, chain validation, and safe inspection methods. Direct examples use owned or authorised hosts. Passive examples use public logs.

## Fundamentals

### TLS and certificates

Transport Layer Security (TLS) is a protocol that encrypts communication and authenticates a server. The current version is defined in Request for Comments (RFC) 8446. A certificate is a signed document that binds a name to a public key. The most common format is X.509, described in RFC 5280.

A browser or another client that connects to a site checks three things. These checks happen before any application data is exchanged. It checks that the certificate was issued by a trusted authority. It checks that the certificate covers the name in the address bar. It checks that the certificate is within its validity period. If all three pass, the browser accepts the identity claim. The claim is about a name, not about the honesty of the site owner.

### The certificate chain

A server presents a leaf certificate and usually a chain of intermediate certificates. The chain ends at a root certificate held in the client's trust store. A trust store is a collection of root certificates that a client trusts by default. The leaf identifies the service. Intermediate certificates link the leaf to the root. The root signs the intermediate, and the intermediate signs the leaf.

This structure lets a root authority stay offline while intermediates issue certificates. It also limits the damage if one intermediate key is lost. It also lets a client stop trusting one intermediate without removing the root. An investigator should record the whole chain, not just the leaf.

### Names and wildcards

The subject alternative name extension, usually called SAN, lists the names covered by a certificate. It is the field modern clients use. The common name in the subject field is a legacy fallback. A name may appear as an exact value or as a wildcard such as `*.example.com`. A wildcard covers one label level only.

Hostname verification rules were described in RFC 6125 and later updated by RFC 9525. An investigator should compare the name queried with the SAN list using the same logic a client would use. A certificate that covers a different name may be a configuration mistake, a shared platform certificate, or a deliberate default.

> [!note]+ Terminology
>
> Server Name Indication (SNI) is a TLS extension that tells a server which name the client wants. A server can then present the matching certificate. Without SNI, a server may present a default certificate.

## Technical Internals

### What a certificate contains

A certificate has several fields.

- The version and serial number identify the document.
- The signature algorithm says how the issuer signed it.
- The issuer names the certificate authority.
- The validity period gives a not-before and a not-after time.
- The subject names the entity, often a domain name for a leaf certificate.
- The subject public key information field holds the public key.
- Extensions add detail such as names, usage, and constraints.

Important extensions include subject alternative name, basic constraints, key usage, and extended key usage. Basic constraints say whether the certificate may sign other certificates. Key usage limits what the key may do. Extended key usage may say the certificate is for server authentication. Authority information access gives a URL for the issuer. Certificate distribution points give a URL for revocation data.

### The handshake in brief

A client opens a connection and sends a hello message with supported TLS versions and cipher suites. The server replies with a certificate chain. The client validates the chain and the name. The two sides then agree on keys and begin encrypted communication. The certificate is sent in the clear during this exchange. That is why it can be inspected with tools.

A server may host many names on one address. SNI tells it which certificate to present. An inspection tool that omits SNI may receive a default certificate that does not match the intended name. Always set the server name explicitly when inspecting a specific host.

### Passive and direct inspection

There are two ways to inspect a certificate.

Passive inspection reads a certificate already stored in a public log. [[Certificate-Transparency]] explains how to find logged certificates. This method does not contact the target.

Direct inspection connects to a server and receives the certificate it presents. This confirms what the server actually serves now. It also reveals the researcher's address in server logs. Direct inspection belongs only inside owned or authorised scope.

The two views can differ. A certificate may be logged but never deployed. A server may present a certificate that was not logged, which can happen with private certificates. Record which method produced each observation.

## Verification and Analysis

### Checks to perform

1. Does the certificate cover the queried name?
2. Is the chain complete and issued by a recognised authority?
3. Is the current time inside the validity period?
4. Does the certificate appear in public CT logs?
5. Does the served certificate match the logged certificate?
6. Is the certificate a shared platform certificate rather than a dedicated one?

A failure in any check is an observation. It is not proof of malicious activity. Expired certificates, missing intermediates, and wildcard mismatches are common operational mistakes.

### Interpretation table

| Observation | Likely meaning | Confidence rule |
|---|---|---|
| Name in SAN, valid chain | Identity claim is consistent | High for the certificate state. |
| Name absent from SAN | Wrong certificate or shared default | Check SNI and other names. |
| Expired certificate | Renewal failed or host is stale | Confirm with a second observation. |
| Self-signed leaf | Private or test service | Not a public trust failure. |
| Logged but not served | Planned or retired deployment | Two different observations. |
| Served but not logged | Private CA or logging gap | Do not call it suspicious yet. |

### False positives

A content delivery network may present a shared certificate that covers many customer names. The fact that two unrelated domains share a certificate does not link their owners. A default certificate on an address may cover the provider's own name. A wildcard may cover a name without that name being configured. An IPv4 address may host many names, so certificate inspection without SNI can be misleading.

> [!warning]+ Boundary
>
> Connecting to a third-party server is direct interaction. Do it only when the target is owned or authorised. Do not use certificate data to find vulnerable hosts or private information. Prefer public logs when the question can be answered passively.

## Practical Implementation

### Fetch a certificate with OpenSSL

`openssl` is a command-line toolkit for certificates and encryption. The `s_client` subcommand opens a TLS connection. The example below uses an owned host.

```bash
openssl s_client -connect www.example.com:443 -servername www.example.com -showcerts </dev/null
```

`-connect` selects the address and port. `-servername` sets SNI so the server sends the right certificate. `-showcerts` prints the whole chain. Redirection from `/dev/null` closes the input so the command exits. Expected output contains certificate blocks in a text format plus a verification line. A verification error means the local trust store could not validate the chain. Read the error before drawing a conclusion.

### Read certificate fields

Save a certificate to a file, then inspect it.

```bash
openssl s_client -connect www.example.com:443 -servername www.example.com </dev/null 2>/dev/null | openssl x509 -noout -subject -issuer -dates -ext subjectAltName
```

`x509` reads a certificate. `-noout` suppresses the encoded output. `-subject` and `-issuer` print the names. `-dates` prints validity times. `-ext subjectAltName` prints covered names. Expected output is five or six short lines. An empty extension line means the certificate has no subject alternative name extension. Modern public certificates should have one.

### Use curl for a quick view

```bash
curl -vI https://www.example.com/ 2>&1 | head -n 40
```

The `-v` flag shows connection details including the certificate subject and issuer. `-I` requests headers only. Expected output includes a certificate section and a subject line. Use this for a quick check on an authorised host. It performs a direct request and will appear in server logs.

### Python standard library check

The `ssl` module can read the certificate received from a server. It sends no HTTP request but does open a TLS connection.

```python
import socket
import ssl

context = ssl.create_default_context()
with socket.create_connection(("www.example.com", 443), timeout=10) as raw:
    with context.wrap_socket(raw, server_hostname="www.example.com") as tls:
        cert = tls.getpeercert()
        print(cert.get("subject"))
        print(cert.get("issuer"))
        print(cert.get("notBefore"), cert.get("notAfter"))
        print(cert.get("subjectAltName"))
```

`create_default_context` uses the system trust settings. `wrap_socket` performs the handshake and validates by default. `getpeercert` returns a dictionary of fields. Expected output shows subject, issuer, dates, and names. An `SSLCertVerificationError` means validation failed. A `socket.timeout` means the connection did not complete. Code in this note is `NOT_TESTED`; treat the output description as illustrative.

## Advanced Topics

### Certificate lifecycle

Certificates are issued for a limited period. Short lifetimes reduce the value of a stolen key. An operator must renew before expiry. An investigator who sees a certificate close to expiry can say that renewal is due. A claim that renewal will fail is an assessment without evidence.

Revocation is the process of cancelling a certificate before expiry. Online Certificate Status Protocol (OCSP) and certificate revocation lists provide revocation data. Clients vary in how strictly they check. An investigator should not assume that a valid-looking certificate has not been revoked.

### Certificate and CT comparison

Compare the served certificate with the logged one. Match the serial number and the public key. A match shows that the logged certificate is the one in use. A mismatch may mean a new certificate was issued and deployed after the log query. Record both timestamps. The comparison is a useful corroboration step.

### DANE and public key pinning

DNS-based Authentication of Named Entities uses DNSSEC-protected TLSA records to bind a key to a name. Public key pinning was an older browser mechanism that is now largely deprecated. Both topics are advanced. The relevant point for OSINT is that a certificate is one part of a trust decision. Other mechanisms can add or remove trust.

### Enterprise self-audit

An organisation can inventory the certificates presented by its own services. Check that names match, chains are complete, and expiry dates are tracked. Compare served certificates with CT entries. Look for certificates that appear in logs but were never deployed. Keep the inventory private, because it maps public services.

### Investigator OPSEC

A direct TLS connection reveals the researcher's address and the name requested through SNI. Use a dedicated research environment. Prefer public logs when possible. Keep research browsing separate from personal accounts. More guidance is in `10-Reporting-and-Operational-Security/`.

## Certificate Fields in More Detail

The serial number is assigned by the issuing authority. It is unique within that authority. A report can use the serial number to compare a served certificate with a logged one. The signature algorithm field names the hash and signature method used by the issuer. A weak algorithm is a sign of an old certificate. Most public certificates now use strong algorithms.

The subject field used to carry the main domain name in the common name attribute. Modern clients ignore it when a subject alternative name extension is present. An investigator may still see a common name that differs from the SAN list. That difference usually reflects legacy practice. Record the SAN list as the authoritative set of covered names.

Key usage and extended key usage restrict what the certificate may do. A leaf for a web server should allow digital signature and key encipherment, and should state server authentication in the extended usage. A certificate that allows certificate signing at the leaf level is unusual. An intermediate must allow certificate signing to do its job. These fields help an investigator understand the role of each certificate in a chain.

Authority information access often contains a URL where the issuer's certificate can be fetched. A client may use it to build a missing chain. A report can record the URL as a published field. Do not fetch arbitrary URLs from certificate fields unless they belong to your own infrastructure. A field in a certificate is untrusted input.

## Interpreting Common Errors

A verification error from `openssl s_client` can have several causes. The server may omit an intermediate. The local trust store may lack the root. The certificate may be expired. The name may not match. The clock may be wrong. Read the specific error text rather than reporting a generic failure.

A timeout means the connection did not complete. It does not say anything about the certificate. A connection refused message means no service accepted the connection. A certificate cannot be inspected in that case. A public log entry may still exist. Keep those two facts separate.

A certificate presented without correct SNI may be a default. Before reporting a name mismatch, repeat the query with the exact server name. If the second result matches, the first result was an artefact of the tool. Record the corrected result and note the initial mismatch as a method issue.

## Output Handling and Evidence

Save raw tool output to files before extracting fields. Include the command, the host, the port, the server name, and the time in the log. A certificate can change at renewal, so a raw file is the only way to settle a later question. A summary table is useful for reading but should not replace the raw record.

When comparing certificates, use the serial number and the public key fingerprint. A fingerprint is a short value computed from the key. Two certificates with the same fingerprint carry the same key. A renewed certificate may keep the key and get a new serial. Record both values.

## Historical Background and Detailed Chain Analysis

Early web encryption used a protocol called Secure Sockets Layer. TLS replaced it. The current specification, TLS 1.3, simplified the handshake and removed older algorithms. Certificates remained central. The X.509 format predates the web and came from directory standards. That history explains fields that seem odd today, such as the common name.

Chain validation walks from the leaf to a trusted root. A client builds the path using intermediates supplied by the server and its own store. It checks signatures, validity times, constraints, and name coverage. A failure at any step stops validation. An investigator can see the same data but should be careful about the meaning of a local error. A missing intermediate on the server may be fixed by a client that has it cached. A local trust store may differ from another client's store.

A leaf certificate with basic constraints marked as a certificate authority is unusual for a web server. It may indicate a test setup or a misissued document. Do not call it an attack without more evidence. An intermediate that lacks the constraint is a more serious validation problem, because clients should not accept it as an issuer.

## Worked Scenario

### Question and scope

A student owns a host and asks whether its published certificate matches the public log record. The scope allows a TLS connection to that host and a public log query.

### Collection

The student runs `openssl s_client` with the correct server name and saves the output. Certificate subject, issuer, dates, and SAN are extracted. A public log search returns a certificate entry for the same name. The serial numbers and validity dates are compared.

### Analysis

The serial numbers match. The SAN list covers the queried name. The chain contains a leaf and one intermediate. The validity period includes the observation time. The student records these as observed facts. The log timestamp is earlier than the observation time, which is expected.

### Reporting

The report states that the served certificate matched the logged certificate by serial number. It lists the issuer and the covered names. Limitations note that only one host and one moment were tested. The report does not claim that all services on the domain use the same certificate.

## Limitations and Common Mistakes

- A direct connection reveals the researcher to the server.
- A server may present a default certificate without correct SNI.
- A shared certificate does not link unrelated customers.
- A wildcard covers one label level only.
- Local trust stores differ, so validation errors vary.
- A logged certificate may never be deployed.
- A certificate proves a name claim, not service integrity.

Certificate inspection is strongest when it answers a narrow question. Does this host present a certificate for this name? Which authority issued it? When does it expire? Does it match the public log record? Those questions have checkable answers. Broader claims about trust or ownership need more sources. A certificate is a statement about a name and a key, not a verdict on the organisation behind a site.

## Related Notes

- [[Certificate-Transparency]] covers logged certificates.
- [[Subdomain-Discovery]] uses certificate names as leads.
- [[DNS-Records-Overview]] explains name resolution before a connection.
- [[TLS-Certificate-Lab]] inspects an authorised host.
- `07-Email-and-Username-OSINT/` covers mail authentication policies.

## References

- [RFC 5280 — Internet X.509 public key infrastructure certificate profile](https://www.rfc-editor.org/rfc/rfc5280) — IETF, 2008. Accessed 2026-11-27.
- [RFC 8446 — The Transport Layer Security protocol version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — IETF, 2018. Accessed 2026-11-27.
- [RFC 6125 — Domain-based service identity verification](https://www.rfc-editor.org/rfc/rfc6125) — IETF, 2011. Accessed 2026-11-27.
- [RFC 6962 — Certificate Transparency](https://www.rfc-editor.org/rfc/rfc6962) — IETF, 2013. Accessed 2026-11-27.
- [OpenSSL command documentation](https://docs.openssl.org/master/man1/openssl/) — OpenSSL project. Accessed 2026-11-27.
- [CA/Browser Forum baseline requirements](https://cabforum.org/baseline-requirements-documents/) — CA/Browser Forum. Accessed 2026-11-27.
