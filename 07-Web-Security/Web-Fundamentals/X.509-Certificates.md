---
title: X.509 Certificates
aliases:
  - X.509 Certificate
  - Digital Certificate
tags:
  - web-security
  - web-fundamentals
  - pki
  - certificates
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# X.509 Certificates

> [!info]+ Key idea
>
> An X.509 certificate is a signed digital document that binds a public key to an identity such as a hostname. It carries the identity, the key, validity dates, and extensions that define how the key may be used. Certificates are the building blocks that let a browser trust that a TLS server is who it claims to be.

## 1. Introduction and Fundamentals

A certificate is a digital identity card for a key. In the context of HTTPS, it answers the question: "Does this public key belong to the server for `example.com`?" The answer is useful only if the certificate is signed by someone the browser trusts. X.509 is the standard that defines the format of these certificates.

X.509 was originally developed for directory services in the 1980s and was later adopted for the public key infrastructure, abbreviated PKI, used on the web. A public key infrastructure is the collection of roles, policies, and procedures for issuing, validating, and revoking digital certificates. The current profile used on the web is RFC 5280.

The simplest mental model is a signed statement. The statement says: "The public key K belongs to hostname H, and this statement is valid between these two dates." A certificate authority, abbreviated CA (an organization that issues certificates), signs the statement with its own private key. Anyone with the CA's public key can check the signature, and if it is valid, they can trust the binding.

Certificates matter in cybersecurity because they are the root of web authentication. Without them, encryption alone would protect a conversation with an impostor. With them, the browser can detect an impostor that cannot produce a valid certificate for the target hostname.

Key terms include public key (a value that can be shared widely and is used to verify signatures or encrypt data), private key (the matching secret value held only by the owner), signature (a value produced from data and a private key that verifies with the public key), and extension (an optional field in a certificate that adds information or restrictions).

## 2. Structure of an X.509 Certificate

An X.509 certificate is a structured set of fields. Understanding each field is necessary to interpret what a certificate actually asserts.

The version field indicates which version of the X.509 standard the certificate follows; version 3 is the one used on the web and the only one that supports extensions. The serial number is a unique identifier assigned by the issuer. The signature algorithm field names the algorithm used to sign the certificate, such as `sha256WithRSAEncryption`. The issuer field names the certificate authority that signed it. The validity field contains a "not before" and a "not after" date. The subject field names the entity the certificate represents. The subject public key information field carries the algorithm and the public key itself.

Version 3 certificates add extensions. The subject alternative name, abbreviated SAN, extension lists the hostnames and IP addresses the certificate covers; this is the field modern browsers check for hostname verification. The key usage extension restricts what the key may do, such as digital signature or key encipherment. The extended key usage extension further restricts purpose, such as server authentication or client authentication. The basic constraints extension marks whether the certificate is a certificate authority and limits the depth of the chain. The authority key identifier and subject key identifier extensions help link a certificate to its issuer.

The following diagram shows the main fields grouped by role.

```mermaid
flowchart TD
  A["X.509 v3 Certificate"] --> B["Identity fields: subject, SAN, issuer, serial"]
  A --> C["Cryptographic fields: public key, signature algorithm, signature"]
  A --> D["Validity: not before, not after"]
  A --> E["Extensions: key usage, basic constraints, EKU"]
  B --> F["What the certificate claims"]
  C --> G["How the claim is protected"]
  D --> H["When the claim is valid"]
  E --> I["How the key may be used"]
```

In the diagram, the fields are grouped by purpose. Identity fields say who the certificate is about. Cryptographic fields carry the key and the signature that protects the document. Validity fields bound the time window. Extensions constrain usage. A browser uses all four groups during validation.

## 3. Technical Internals

### 3.1 Encoding

Certificates on the wire are encoded with Distinguished Encoding Rules, abbreviated DER, a binary encoding for data structures defined by ASN.1 (Abstract Syntax Notation One, a language for describing data structures). The PEM (Privacy-Enhanced Mail) format is a base64 text encoding of DER wrapped in begin and end marker lines. PEM is what administrators usually see in certificate files because it is safe to copy into text editors and configuration files.

### 3.2 Signing and Verification

When a CA signs a certificate, it computes a hash of the certificate data (excluding the signature field) and encrypts that hash with its private key. The result is the signature. To verify, a browser decrypts the signature with the CA's public key to recover the hash, recomputes the hash from the certificate data, and compares the two. If they match and the CA key is trusted, the certificate is authentic.

A hash is a fixed-length digest of data produced by a mathematical function; changing any input bit changes the digest. Secure hash algorithms in use include SHA-256. Older algorithms such as MD5 and SHA-1 are deprecated for signatures because collisions have been demonstrated.

### 3.3 Certificate Types

Certificates are classified by what they validate. A domain validated certificate, abbreviated DV, proves control of a domain name. An organization validated certificate, abbreviated OV, adds verification of the organization's identity. An extended validation certificate, abbreviated EV, applies stricter identity checks. Wildcard certificates cover all subdomains at one level, such as `*.example.com`. Subject alternative names allow one certificate to cover many hostnames.

## 4. Security Analysis

### 4.1 Threats and Root Causes

The main threat is certificate forgery: an attacker creates a certificate for a hostname they do not control and tricks a browser into accepting it. The root cause of a successful forgery is usually a failure in validation, such as trusting a certificate from an untrusted issuer, ignoring hostname mismatch, or accepting an expired certificate. A compromised CA is a more serious scenario in which genuinely trusted signatures are misused.

### 4.2 Misissuance and Its Consequences

A CA may mistakenly issue a certificate to the wrong party. History provides examples where attackers obtained certificates for major domains through weak validation processes. The consequence is that an attacker with a misissued certificate can impersonate the site to users who trust that CA. Mitigations include Certificate Transparency, abbreviated CT, a public append-only log of issued certificates that makes misissuance visible. Browsers require CT for publicly trusted certificates.

### 4.3 Weak Keys and Algorithms

Certificates signed with deprecated algorithms or based on short keys weaken authentication. A 1024-bit RSA key is no longer considered secure; 2048 bits or more is the baseline. Signatures using SHA-1 are deprecated. Detection uses `openssl x509` to inspect the signature algorithm and key size. Mitigation is to reissue certificates with modern algorithms and to configure servers accordingly.

## 5. Practical Implementation

### 5.1 Inspecting a Certificate File

The following safe command reads a PEM certificate and prints its fields. It performs no network access.

```bash
openssl x509 -in /lab/example.com.crt -noout -text
```

Purpose: display the full decoded certificate. The `-in` flag names the file. `-noout` prevents printing the raw encoded bytes. `-text` prints the human-readable fields. Dependencies: OpenSSL installed and a certificate file in a lab directory. Expected output includes sections for version, serial number, signature algorithm, issuer, validity, subject, public key, and extensions. Common error: "Could not read certificate" means the path is wrong or the file is not PEM. Verification: confirm the subject alternative name includes the intended hostname.

### 5.2 Extracting Selected Fields

A shorter command prints only the fields most often needed.

```bash
openssl x509 -in /lab/example.com.crt -noout -subject -issuer -dates -ext subjectAltName
```

Purpose: show the subject, issuer, validity dates, and subject alternative names. The `-ext` flag requests a specific extension. Dependencies: same as above. Expected output is a few labeled lines. This output is illustrative because values depend on the certificate. Common error: an older OpenSSL version may not support `-ext`. Verification: compare the SAN list against the hostname in the URL.

### 5.3 Generating a Self-Signed Certificate for a Lab

For local experiments you can create your own certificate. This is safe only when used on localhost or an isolated lab.

```bash
openssl req -x509 -newkey rsa:2048 -nodes -days 365 -keyout /lab/key.pem -out /lab/cert.pem -subj "/CN=localhost" -addext "subjectAltName=DNS:localhost"
```

Purpose: create a self-signed certificate and private key for `localhost`. The `-x509` flag requests a self-signed certificate rather than a signing request. `-newkey rsa:2048` generates a 2048-bit RSA key. `-nodes` leaves the private key unencrypted, which is acceptable in a lab but not in production. `-days 365` sets the validity period. `-keyout` and `-out` name the key and certificate files. `-subj` sets the subject common name. `-addext` adds the subject alternative name, which modern browsers require. Expected output is progress dots and a note that a private key was written. Security implication: never use this certificate on a public server; it is signed by itself so no browser will trust it. Verification: inspect it with the `openssl x509` command above.

### 5.4 A Vulnerable and Secure Termination Setting

A server configuration that omits the SAN extension causes hostname checks to fail. The vulnerable case is an old certificate with only a common name. Modern browsers reject it.

```text
Vulnerable: certificate has CN=example.com but no subjectAltName extension.
```

The secure case includes the SAN extension for every hostname the service serves.

```text
Secure: subjectAltName=DNS:example.com,DNS:www.example.com
```

Purpose: show the difference in a way that is easy to remember. The common name field is deprecated for hostname verification. The SAN extension is authoritative. Verification: use `openssl x509 -ext subjectAltName` to confirm.

## 6. Advanced Topics

### 6.1 Certificate Transparency

Certificate Transparency logs record every publicly trusted certificate. Browsers require a signed certificate timestamp, abbreviated SCT, as proof that a certificate was logged. The SCT may be delivered in the certificate, in an extension, or through the Online Certificate Status Protocol. CT makes misissuance detectable by domain owners who monitor logs for unexpected certificates.

### 6.2 Certificate Chains and Intermediates

A leaf certificate is the one presented by the server. It is signed by an intermediate certificate authority, which is in turn signed by a root. The root is stored in the browser's trust store. The chain of trust is validated step by step. Details are in `[[Certificate-Authorities-and-Chains]]` and `[[Certificate-Validation]]`.

### 6.3 Certificate Lifetimes

Public certificates have a maximum lifetime that has shortened over time. Short lifetimes reduce the window in which a stolen key or misissued certificate can be abused and encourage automation. Automated issuance through the ACME (Automatic Certificate Management Environment) protocol makes short lifetimes practical. Students should expect certificate management to be automated rather than manual in modern systems.

## 7. Common Mistakes and Misconceptions

Thinking that the common name still determines hostname validity is outdated. Browsers use the subject alternative name extension.

Believing that an EV certificate means the site is safe is wrong. It means the identity checks were stricter; the site can still have vulnerabilities.

Assuming all certificates in a chain must be sent by the server is incorrect. The server typically sends the leaf and intermediates; the root comes from the client's trust store.

Confusing a certificate with its private key is dangerous. The certificate is public and safe to share. The private key must remain secret.

## 8. Worked Example and Extension Interpretation

Reading a real certificate field by field turns the abstract structure into something concrete. This section uses safe local inspection commands and explains what each output line means.

### 8.1 Decoding a Certificate Request

Before a CA issues a certificate, an administrator creates a certificate signing request, abbreviated CSR. The following command generates one in a lab.

```bash
openssl req -new -newkey rsa:2048 -nodes -keyout /lab/new.key -out /lab/new.csr -subj "/CN=www.example.com" -addext "subjectAltName=DNS:www.example.com,DNS:example.com"
```

Purpose: create a private key and a CSR that requests a certificate for two hostnames. `-new` creates a new request. `-newkey rsa:2048` generates a key. `-nodes` leaves it unencrypted for the lab. `-subj` sets the subject. `-addext` places the subject alternative names in the request. Dependencies: OpenSSL. Expected output is progress characters. Security implication: the private key must never be sent to the CA; only the CSR is sent. Common error: omitting the SAN extension, which causes modern CAs to reject the request. Verification: inspect the request with `openssl req -in /lab/new.csr -text -noout`.

### 8.2 Reading Extensions

The following command prints the extensions of an issued certificate.

```bash
openssl x509 -in /lab/leaf.pem -noout -text | grep -A2 -E "Basic Constraints|Key Usage|Extended Key Usage|Subject Alternative Name"
```

Purpose: isolate the extensions that matter most for validation. Basic Constraints must show `CA:FALSE` for a leaf. Key Usage should allow digital signature or key encipherment. Extended Key Usage should include TLS Web Server Authentication. Subject Alternative Name should list the served hostnames. Dependencies: OpenSSL and a PEM certificate. Expected output shows each extension and its values. This output is illustrative. Common error: a leaf with `CA:TRUE`, which browsers reject. Verification: compare each extension with the intended purpose.

### 8.3 Extension Reference

| Extension | Leaf value | Meaning |
|---|---|---|
| Basic Constraints | CA:FALSE | This certificate cannot issue others |
| Key Usage | Digital Signature, Key Encipherment | Allowed cryptographic operations |
| Extended Key Usage | Server Authentication | Intended application purpose |
| Subject Alternative Name | DNS names | Hostnames the certificate covers |
| Authority Key Identifier | Key ID | Links to the issuer key |

### 8.4 A Vulnerable and Secure Extension Set

A certificate with no SAN extension is obsolete and rejected by modern clients.

```text
Vulnerable: subject CN=www.example.com with no subjectAltName extension.
```

A certificate with explicit SAN entries and restrictive usage is preferred.

```text
Secure: subjectAltName=DNS:www.example.com, basicConstraints=CA:FALSE, extendedKeyUsage=serverAuth.
```

Purpose: contrast an identity claim that modern clients ignore with one they accept. Security implication: restrictive extensions limit what a stolen certificate can be used for. Verification: inspect the issued certificate with the command in section 8.2.

## 9. Summary

An X.509 certificate binds a public key to an identity and is signed by a certificate authority. Its fields cover identity, keys, validity, and usage restrictions carried as extensions. DER and PEM are the common encodings. Signatures rely on hashes and public-key cryptography. Security depends on trusted issuers, correct hostname entries in the SAN extension, modern algorithms, and transparency logs. These certificates are the input to the validation process examined next.

## References

- [RFC 5280: Internet X.509 Public Key Infrastructure Certificate and Certificate Revocation List Profile](https://www.rfc-editor.org/rfc/rfc5280) — IETF. 2008. Accessed 2026-11-26.
- [RFC 6962: Certificate Transparency](https://www.rfc-editor.org/rfc/rfc6962) — IETF. 2013. Accessed 2026-11-26.
- [RFC 8555: Automatic Certificate Management Environment (ACME)](https://www.rfc-editor.org/rfc/rfc8555) — IETF. 2019. Accessed 2026-11-26.
- [X.509](https://en.wikipedia.org/wiki/X.509) — Wikipedia, referencing ITU-T Recommendation X.509. Accessed 2026-11-26.
- [OpenSSL x509 documentation](https://docs.openssl.org/master/man1/openssl-x509/) — OpenSSL Project. Accessed 2026-11-26.
- [Certificate](https://developer.mozilla.org/en-US/docs/Glossary/Certificate) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
