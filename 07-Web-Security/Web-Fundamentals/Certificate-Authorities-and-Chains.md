---
title: Certificate Authorities and Chains
aliases:
  - CA and Certificate Chain
  - Chain of Trust
tags:
  - web-security
  - web-fundamentals
  - pki
  - certificates
type: architecture
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Certificate Authorities and Chains

> [!info]+ Key idea
>
> A browser does not need to store a certificate for every website. It stores a small set of trusted root certificate authorities and checks a chain of signatures from a website's certificate up to one of those roots. The chain is what turns a single local trust decision into a global authentication system.

## 1. Introduction and Fundamentals

A certificate authority, abbreviated CA, is an organization that issues digital certificates. It acts as a trusted third party: the browser trusts the CA, and the CA vouches for the identity of the website. This arrangement scales because a browser only needs to trust a few dozen CAs rather than every website in the world.

The chain of trust is the sequence of certificates that links a website's certificate to a trusted root. At the bottom is the leaf certificate, the one the server presents. Above it may be one or more intermediate certificates. At the top is the root certificate, which is stored in the browser or operating system trust store. Each certificate in the chain is signed by the one above it.

The reason for intermediates is practical and security-related. Root CAs are extremely valuable; if a root private key were compromised, an attacker could issue certificates for any domain. CAs therefore keep roots offline and use intermediates for day-to-day issuance. An intermediate is a certificate authority certificate signed by the root, and it is the intermediate's private key that signs website certificates. If an intermediate is compromised, only the certificates under it are affected, and it can be revoked without replacing every root.

A trust store is the list of root certificates a client trusts. It is maintained by the operating system or browser vendor. Adding a root to a trust store is a powerful act because every certificate under that root becomes trusted.

Key terms include issuer (the CA that signed a certificate), subject (the entity a certificate represents), root certificate (a self-signed certificate at the top of a chain), intermediate certificate (a CA certificate between the root and the leaf), leaf certificate (the end-entity certificate), and trust anchor (the root certificate that begins validation).

## 2. Chain Structure

The following diagram shows a typical chain with one intermediate. The arrows point from a certificate to the certificate that signed it.

```mermaid
flowchart TD
  A["Leaf certificate for example.com"] --> B["Intermediate CA certificate"]
  B --> C["Root CA certificate in trust store"]
  C --> D["Browser trusts this root"]
  A --> E["Server sends leaf and intermediate"]
  C --> F["Client already has root locally"]
```

In the diagram, the server sends the leaf and the intermediate. The client already holds the root. The browser verifies the leaf's signature with the intermediate's public key, then verifies the intermediate's signature with the root's public key, and finally confirms the root is in its trust store. At that point the chain is anchored in local trust.

A chain can be longer, with several intermediates. Each additional level adds a signature check and a copy of another certificate sent by the server. The server must send all intermediates needed to reach a root the client trusts; if one is missing, the chain is incomplete and validation fails.

## 3. Technical Internals

### 3.1 How Signatures Link the Chain

Each certificate contains an issuer field and a signature. The issuer field of the leaf names the intermediate. The signature on the leaf was created with the intermediate's private key. To verify, the browser takes the intermediate's public key and checks the leaf's signature. It then repeats the process for the intermediate using the root's public key. A root is self-signed, meaning it signs itself, so the browser accepts it only because it is already in the trust store.

### 3.2 Basic Constraints and Path Length

The basic constraints extension marks whether a certificate is a CA. A leaf certificate must not have `CA:TRUE`, because otherwise an attacker could use it to issue further certificates. The path length constraint in a CA certificate limits how many intermediate CAs may appear below it. During validation the browser checks these constraints to prevent an end-entity certificate from acting as a CA.

### 3.3 Name Constraints and Key Usage

Name constraints restrict which hostnames a CA may issue certificates for. For example, an intermediate may be limited to a single organization's domain. Key usage and extended key usage further restrict what a certificate can do. A certificate with extended key usage of server authentication must not be used for code signing. These restrictions limit the damage if a CA behaves incorrectly.

### 3.4 Certificate Bundles

A server sends a certificate bundle, often in PEM format, containing the leaf followed by intermediates in order. The order matters: the first certificate is the leaf, and each subsequent certificate should be the issuer of the previous one. A misordered bundle is a common configuration error.

## 4. Security Analysis

### 4.1 Threat Model

The primary threat is an attacker presenting a certificate for a hostname they do not control. If the attacker can also produce a chain to a root in the victim's trust store, the browser accepts the connection. There are two ways this happens: the attacker obtains a misissued certificate from a legitimate CA, or the attacker compromises a CA's signing key.

### 4.2 Real Incidents

Several public incidents show the risk. In one case, an attacker obtained certificates for major domains by exploiting weak validation at a CA. In another, a company issued a certificate for Google domains that was never intended for public use. These events led to stronger validation rules, Certificate Transparency, and browser enforcement of technical controls such as name constraints.

### 4.3 Root Trust and Its Consequences

Trusting a root is transitive. Every certificate signed under it is trusted, so a careless or compromised root undermines the whole system. This is why browsers audit CAs and can remove a root from the trust store. Removing a root is a drastic step because it invalidates every certificate under it, but it is the ultimate defense against a compromised CA.

### 4.4 Detection and Mitigation

Defenders verify that a presented chain is complete, uses correct ordering, and ends at a trusted root. Tools include `openssl verify` and browser certificate viewers. Mitigation includes pinning in high-security applications (see `[[Certificate-Pinning-Concepts]]`), monitoring Certificate Transparency logs, and enforcing modern validation rules such as those in RFC 5280.

## 5. Practical Implementation

### 5.1 Verifying a Chain Locally

The following safe command verifies a leaf certificate against a trusted root bundle.

```bash
openssl verify -CAfile /lab/ca-bundle.pem -untrusted /lab/intermediate.pem /lab/leaf.pem
```

Purpose: check that the leaf chains to a trusted root using the supplied intermediate. The `-CAfile` flag names the file of trusted roots. `-untrusted` supplies the intermediate certificates that the server would normally send. The final argument is the leaf. Dependencies: OpenSSL and three certificate files in a lab. Expected output is `leaf.pem: OK` on success. On failure it prints an error such as "unable to get local issuer certificate" or "certificate has expired." This output is illustrative; values depend on the files. Common error: forgetting the intermediate file produces an incomplete chain error. Verification: intentionally swap the intermediate with an unrelated certificate and confirm the command fails.

### 5.2 Displaying the Chain from a Server

This command connects to a TLS server and prints the certificates it presents.

```bash
openssl s_client -connect 127.0.0.1:443 -servername localhost -showcerts </dev/null 2>/dev/null | grep -E "s:|i:|Verify return code"
```

Purpose: show the subject and issuer of each certificate in the presented chain and the verification result. The `-showcerts` flag prints the full chain. The `grep` filter keeps subject, issuer, and verification lines. Dependencies: a lab TLS server. Expected output lists one `s:` and one `i:` line per certificate plus a verification line. This output is illustrative. Common error: "Verify return code: 20" means the chain ends at an untrusted root, which is expected with a self-signed lab certificate. Verification: compare the issuer of each certificate with the subject of the next.

### 5.3 A Vulnerable and Secure Server Bundle

The vulnerable case sends only the leaf when an intermediate is required.

```nginx
ssl_certificate /lab/leaf-only.pem;
```

The secure case sends the leaf and intermediate together in one file.

```nginx
ssl_certificate /lab/leaf-with-intermediate.pem;
```

Purpose: show that the server must provide the full chain except the root. When only the leaf is sent, clients that do not have the intermediate cached cannot build a chain and reject the connection. Dependencies: Nginx and a combined PEM file. Security implication: including the root in the bundle is unnecessary and slightly wasteful, but not dangerous. Common error: placing the intermediate before the leaf. Verification: use the `s_client -showcerts` command and count the certificates.

### 5.4 Pinning a Root in Python for a Lab

Certificate pinning restricts trust to a specific certificate or key. The following example pins a certificate fingerprint for a lab host.

```python
import hashlib
import ssl
import socket

EXPECTED = "a1b2c3d4"  # illustrative truncated SHA-256 fingerprint

context = ssl.create_default_context()
with socket.create_connection(("127.0.0.1", 8443)) as sock:
    with context.wrap_socket(sock, server_hostname="localhost") as tls:
        der = tls.getpeercert(binary_form=True)
        fingerprint = hashlib.sha256(der).hexdigest()
        if fingerprint != EXPECTED:
            raise ValueError("certificate pin mismatch")
```

Purpose: connect to a lab TLS server and compare the leaf certificate's SHA-256 fingerprint with an expected value. The `create_default_context` function enables standard chain and hostname checks. The `wrap_socket` call performs the handshake. `getpeercert(binary_form=True)` returns the certificate in DER form. `hashlib.sha256` computes the fingerprint, and the comparison rejects a mismatch. Dependencies: Python 3.7 or newer and a lab server on port 8443. Expected behavior: the script completes quietly when the pin matches and raises `ValueError` otherwise. Security implication: a wrong pin locks out legitimate users, so keep a backup pin and test rotations carefully. Common error: an `SSLCertVerificationError` occurs before the pin check when the certificate is not trusted. Verification: first print the real fingerprint from the lab certificate, then set `EXPECTED` to that value.

## 6. Advanced Topics

### 6.1 Cross-Signing

Cross-signing occurs when one root signs another root's certificate. It helps older clients trust a newer CA. A chain may then have multiple valid paths to different roots. Validation must find at least one acceptable path. Cross-signing complicates chain building but improves compatibility during CA transitions.

### 6.2 Certificate Transparency Enforcement

Browsers require publicly trusted certificates to appear in Certificate Transparency logs. The proof is delivered as signed certificate timestamps. A certificate without valid timestamps is rejected. This makes it much harder for a CA to secretly misissue a certificate.

### 6.3 Private PKI

Organizations often run a private CA for internal systems. The root of that CA must be distributed to clients through device management. Private PKI gives control but adds the burden of securing the root and managing revocation. It is separate from the public web PKI and must never be trusted by public browsers.

## 7. Common Mistakes and Misconceptions

Believing the browser checks a certificate directly against a website is wrong. It checks a chain up to a locally trusted root.

Assuming any certificate can act as a CA is dangerous. The basic constraints extension must allow it, and path length limits apply.

Thinking that sending the root certificate in the bundle is required is incorrect. The client already has trusted roots; sending extras does not add trust.

Overestimating pinning is common. Pinning can break when certificates rotate, so it needs careful lifecycle planning and is generally reserved for high-security applications.

## 8. Worked Chain Exercise

This section builds and inspects a three-level chain in a lab so that each validation step becomes visible.

### 8.1 Building a Lab Hierarchy

The following commands create a root, an intermediate, and a leaf certificate. They run entirely on localhost and use dummy names.

```bash
openssl req -x509 -newkey rsa:2048 -nodes -days 3650 -keyout /lab/root.key -out /lab/root.crt -subj "/CN=Lab Root" -addext "basicConstraints=critical,CA:TRUE"
```

Purpose: create a self-signed root certificate authority. `-x509` produces a self-signed certificate. The basic constraints extension marks it as a CA. Dependencies: OpenSSL. Expected output is progress characters. Security implication: this root is trusted only because you explicitly add it in the lab; never distribute it widely.

```bash
openssl req -new -newkey rsa:2048 -nodes -keyout /lab/int.key -out /lab/int.csr -subj "/CN=Lab Intermediate"
openssl x509 -req -in /lab/int.csr -CA /lab/root.crt -CAkey /lab/root.key -CAcreateserial -days 1000 -out /lab/int.crt -extfile /lab/int.ext
```

Purpose: create an intermediate certificate signed by the root. The first command makes a request. The second signs it with the root key. The extension file should contain `basicConstraints=critical,CA:TRUE,pathlen:0`, which allows the intermediate to issue end-entity certificates but no further CAs. Dependencies: an extension file created in the lab. Expected output confirms signing. Common error: omitting `CA:TRUE` makes the intermediate unusable as a CA.

```bash
openssl req -new -newkey rsa:2048 -nodes -keyout /lab/leaf.key -out /lab/leaf.csr -subj "/CN=localhost"
openssl x509 -req -in /lab/leaf.csr -CA /lab/int.crt -CAkey /lab/int.key -CAcreateserial -days 365 -out /lab/leaf.crt -extfile /lab/leaf.ext
```

Purpose: create a leaf certificate signed by the intermediate. The leaf extension file should set `basicConstraints=CA:FALSE`, `subjectAltName=DNS:localhost`, and `extendedKeyUsage=serverAuth`. Dependencies: the intermediate files. Expected output confirms signing. Verification: run the verification command below.

### 8.2 Verifying and Viewing the Chain

```bash
openssl verify -CAfile /lab/root.crt -untrusted /lab/int.crt /lab/leaf.crt
```

Purpose: check that the leaf chains to the root through the intermediate. Expected output is `leaf.crt: OK`. Common error: a missing `-untrusted` file produces an incomplete chain error. Verification: remove the intermediate from the command and confirm the failure.

```bash
openssl crl2pkcs7 -nocrl -certfile /lab/leaf.crt -certfile /lab/int.crt | openssl pkcs7 -print_certs -noout
```

Purpose: list the subject and issuer of each certificate in a bundle, which confirms the order is correct. Dependencies: OpenSSL. Expected output shows the leaf first and the intermediate second. Verification: confirm that each issuer matches the next subject.

### 8.3 What the Exercise Demonstrates

| Observation | Security lesson |
|---|---|
| Root is self-signed | Trust comes from local storage, not the signature |
| Intermediate has pathlen:0 | Depth limits contain compromise |
| Leaf has CA:FALSE | End entities cannot issue certificates |
| Verification fails without intermediate | Servers must send the full chain |

> [!note+] Keep lab keys private
>
> The keys created here are for a local exercise only. Reusing them on a real host or adding this root to a production trust store would create a serious security gap.

## 9. Summary

Certificate authorities issue certificates and are organized into chains that end at trusted roots stored locally. Intermediates protect roots from direct exposure and limit the blast radius of a compromise. Validation checks signatures, constraints, and trust anchors step by step. Servers must send a complete and correctly ordered chain. Misissuance and CA compromise are the central threats, mitigated by Certificate Transparency, pinning, and strict validation. Next, the validation process itself is examined in detail.

## References

- [RFC 5280: Internet X.509 Public Key Infrastructure Certificate and Certificate Revocation List Profile](https://www.rfc-editor.org/rfc/rfc5280) — IETF. 2008. Accessed 2026-11-26.
- [RFC 6962: Certificate Transparency](https://www.rfc-editor.org/rfc/rfc6962) — IETF. 2013. Accessed 2026-11-26.
- [CA/Browser Forum Baseline Requirements](https://cabforum.org/baseline-requirements-documents/) — CA/Browser Forum. Accessed 2026-11-26.
- [Mozilla CA Certificate Policy](https://www.mozilla.org/en-US/about/governance/policies/security-group/certs/policy/) — Mozilla. Accessed 2026-11-26.
- [OpenSSL verify documentation](https://docs.openssl.org/master/man1/openssl-verify/) — OpenSSL Project. Accessed 2026-11-26.
- [Certificate chain](https://knowledge.digicert.com/generalinformation/what-is-certificate-chain) — DigiCert. Accessed 2026-11-26.
