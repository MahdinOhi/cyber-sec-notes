---
title: Certificates Cheat Sheet
module: References and Resources
category: Cheat Sheets
resource_type: cheat-sheet
difficulty: Intermediate
status: ACTIVE
last_verified: 2026-11-27
tags: [cheat-sheet, certificates, x509, tls, pki]
url: https://www.rfc-editor.org/rfc/rfc5280
related_modules: ["04-Cryptography", "01-Networking-Fundamentals", "07-Web-Security"]
---

# Certificates Cheat Sheet

> [!info]+ Key idea
>
> An X.509 certificate binds a public key to an identity. A chain of certificates leads to a trusted root. Validate the chain, name, dates, and revocation before trusting a site.

## 1. Topic and purpose

A certificate is a signed data structure. It contains a public key and information about the owner. A Certificate Authority, shortened to CA, signs it. A browser trusts a limited set of roots. It checks that a presented certificate chains to one of them.

Certificates enable HTTPS. They also secure email, code signing, and device identity. Understanding their fields helps you diagnose TLS errors and review PKI designs.

This cheat sheet covers X.509 version 3 as defined in RFC 5280. Commands use synthetic keys and a local lab CA.

## 2. Background

Early certificates had few fields. Version 3 added extensions. Extensions such as Subject Alternative Name and Basic Constraints carry modern requirements. A certificate without a SAN may be rejected even when the subject name looks correct.

Certificate validation is more than signature checking. The browser builds a path to a trusted root. It checks validity dates, key usage, name constraints, and revocation. It also checks that intermediate CAs are allowed to sign.

> [!note+] Name checking
>
> Browsers use the Subject Alternative Name extension for host names. The older Common Name field is not enough.

## 3. Prerequisites

- OpenSSL on a lab machine.
- A synthetic root key and certificate.
- Basic public key knowledge. See the RSA and ECC cheat sheets.

## 4. Certificate fields

| Field | Meaning |
|---|---|
| Version | X.509 version, usually 3 |
| Serial number | Unique identifier from the issuer |
| Signature algorithm | Algorithm used to sign the certificate |
| Issuer | Name of the CA |
| Validity | Not before and not after dates |
| Subject | Name of the certificate owner |
| Subject Public Key Info | The public key and algorithm |
| Extensions | Additional constraints and metadata |

## 5. Common extensions

| Extension | Purpose |
|---|---|
| Subject Alternative Name | Host names and addresses covered |
| Key Usage | Allowed key operations |
| Extended Key Usage | Allowed purposes such as server auth |
| Basic Constraints | Whether the key may sign certificates |
| Authority Key Identifier | Which issuer key signed this one |
| Subject Key Identifier | Identifier for this key |
| CRL Distribution Points | Where to find revocation lists |
| Authority Information Access | OCSP responder and issuer URL |

## 6. Syntax and commands

```bash
# Create a synthetic root key and self-signed CA certificate.
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out /labs/root-key.pem
openssl req -x509 -new -sha256 -days 3650 -key /labs/root-key.pem \
  -subj "/CN=LAB-ROOT-CA" -out /labs/root-cert.pem

# Create a server key and a certificate signing request.
openssl genpkey -algorithm EC -pkeyopt ec_paramgen_curve:P-256 -out /labs/server-key.pem
openssl req -new -key /labs/server-key.pem -subj "/CN=lab-app.local" \
  -addext "subjectAltName=DNS:lab-app.local" -out /labs/server.csr

# Sign the request with the lab CA.
openssl x509 -req -in /labs/server.csr -CA /labs/root-cert.pem \
  -CAkey /labs/root-key.pem -CAcreateserial -days 365 -sha256 \
  -extfile /labs/server-ext.cnf -extensions v3_req -out /labs/server-cert.pem
```

```text
Example extension file content:
[v3_req]
subjectAltName = DNS:lab-app.local
keyUsage = digitalSignature, keyEncipherment
extendedKeyUsage = serverAuth
basicConstraints = CA:FALSE
```

```bash
# Inspect and verify the certificate in the lab.
openssl x509 -in /labs/server-cert.pem -text -noout
openssl verify -CAfile /labs/root-cert.pem /labs/server-cert.pem
```

Extension files and flags vary by OpenSSL version. Check `openssl req -help` and `openssl x509 -help`. Treat unchecked syntax as `UNVERIFIED`.

## 7. Parameters explained

`openssl req -x509` creates a self-signed certificate instead of a request. `-days` sets the validity period. `-subj` supplies the subject without prompts. `-addext` adds an extension to a request.

`openssl x509 -req` signs a request. `-CAcreateserial` creates a serial number file. `-extfile` reads extensions from a file. `openssl verify` builds and checks the chain against a trust anchor.

`keyUsage` limits operations. A server certificate needs digital signature and key encipherment for RSA. `extendedKeyUsage` with `serverAuth` marks it for servers. `basicConstraints` with `CA:FALSE` prevents it from signing other certificates.

## 8. Practical examples in an authorized lab

### Example A: inspect a certificate

1. Generate the lab certificate.
2. Print it with `openssl x509 -text`.
3. Find the issuer, subject, validity dates, and SAN.
4. Record each field in your notes.

### Example B: break the chain

1. Verify the server certificate with the correct CA.
2. Verify with a different synthetic CA and observe failure.
3. Confirm the error names the chain problem.

### Example C: check name mismatch

1. Issue a certificate for `lab-one.local`.
2. Connect a lab browser to `lab-two.local`.
3. Observe the name mismatch warning.
4. Confirm that the SAN controls the accepted name.

## 9. Common errors

| Error or symptom | Likely cause | Fix |
|---|---|---|
| `unable to get local issuer certificate` | Missing intermediate or wrong CA | Provide full chain |
| `certificate has expired` | Validity window passed | Issue a new lab certificate |
| Hostname mismatch | SAN does not include name | Add correct SAN |
| Self-signed warning | Root not trusted | Trust the lab root in the lab profile |
| `invalid CA certificate` | Basic Constraints missing | Set CA:TRUE on the CA |
| Key usage error | Usage does not allow purpose | Add correct usage |

## 10. Troubleshooting

Print the certificate and read the issuer name. Then find the issuer certificate. Check the chain until you reach a root. Check dates at each level. Check Basic Constraints on intermediates.

If a browser fails but OpenSSL succeeds, check the SAN and the full chain sent by the server. A server that sends only the leaf certificate may fail in browsers.

## 11. Security considerations

- Keep CA private keys offline where possible.
- Use strong keys and SHA-256 or stronger signatures.
- Include SAN for every host name.
- Set Key Usage and Extended Key Usage deliberately.
- Monitor expiry dates.
- Check revocation status in real systems.
- Never copy a production private key into a lab.

## 12. Limitations

A certificate proves that a CA signed a key. It does not prove the site is safe. A compromised CA can issue false certificates. Validation depends on a trusted root store. Certificate transparency logs help detect misuse.

## 13. A repeatable learning workflow

1. Generate a synthetic root CA.
2. Create a server key and request.
3. Add a SAN and sign with the CA.
4. Inspect the certificate fields.
5. Verify with the correct CA.
6. Verify with a wrong CA and record the error.
7. Delete all keys and certificates when done.

## 14. Comparison: certificates and keys

A key is secret or public data used by an algorithm. A certificate is a signed container for a public key plus identity information. The certificate does not contain the private key. A server needs both the certificate and its private key.

## 15. Key terms

A CA issues signed certificates. A root is a trusted top-level CA. An intermediate is a CA signed by another CA. A CSR is a request to sign a certificate. A SAN lists covered names.

Revocation means marking a certificate invalid early. A chain is the path from leaf to root. A trust store holds trusted roots. Use these terms in a TLS review.

## 16. Study questions

Question: Which field do browsers use for host names? Answer: Subject Alternative Name.

Question: Why do intermediates need Basic Constraints? Answer: To show that they may sign certificates.

Question: What does `openssl verify` check? Answer: It builds a chain to a trusted root and checks signatures and constraints.

Question: Can a certificate be trusted if it is expired? Answer: No. Validation fails outside the validity window.

Question: Does a certificate prove a site is safe? Answer: No. It proves a CA bound a key to a name.

## 17. Summary

Certificates bind keys to identities through signed structures. Learn the fields and extensions, especially SAN and Basic Constraints. Use OpenSSL to issue and verify synthetic lab certificates. Read errors carefully; they usually name the broken link in the chain. Keep all keys local and delete them after the exercise.

## 18. Common mistakes and how to avoid them

A learner often reads a cheat sheet too quickly. The Certificates topic rewards slow reading. Write down what each command does before you run it. Predict the result. Then compare your prediction with the real result. That habit turns a list of steps into understanding.

- Mistake 1. Running commands without knowing the target. Write the lab scope first.
- Mistake 2. Copying a flag without reading its meaning. Look up every flag once.
- Mistake 3. Trusting tool output as proof. Verify a result with a second method.
- Mistake 4. Using real data in a practice exercise. Use synthetic values only.
- Mistake 5. Skipping the error section. Read the error before you change settings.
- Mistake 6. Forgetting to clean up. Remove lab files, containers, and sessions.
- Mistake 7. Ignoring version differences. Check the installed version before you script.
- Mistake 8. Treating the tool as the goal. The goal is to understand the underlying idea.

Each mistake has a simple fix. Slow down. Write notes. Use a lab you control. These habits apply to Certificates and to every other tool in this vault.

## 19. Verifying your work in a lab

Use this checklist when you practise Certificates. It keeps the exercise safe and repeatable.

1. Confirm the lab is isolated from production networks.
2. Write the scope in plain text and keep it beside you.
3. Check the tool version and record it.
4. Create synthetic input before you run a command.
5. Run the smallest useful example first.
6. Read the output line by line and explain each field.
7. Change one setting and observe the difference.
8. Force one error and read the message.
9. Record the command, the output, and your conclusion.
10. Delete temporary files and restore the lab to its starting state.

The tenth step matters as much as the first. A clean lab gives the same result next time. If you skip cleanup, a later exercise may fail for reasons you cannot see. Keep a short journal with a date, a command, and one sentence of interpretation.

## 20. Where this fits in the wider course

The Certificates material connects to several other parts of the vault. The theory lives in `04-Cryptography/`, `07-Web-Security/`, or `11-Identity-and-Access-Management/` depending on the subject. The practical side connects to `08-Penetration-Testing/`, `09-Digital-Forensics/`, and `14-Practical-Labs-and-CTFs/`. Read the related note when a term in this cheat sheet is unclear. A cheat sheet is a quick reminder. It is not a full explanation.

Standards and reference material live in `15-References-and-Resources/Documentation/`. Use those notes when you need the exact wording of a specification. Use this cheat sheet when you need the command syntax at hand. Keeping the two roles separate makes both more useful.

## 21. Quick reference checklist

| Check | What to look for |
|---|---|
| Scope | Only lab targets are listed |
| Version | Tool version is recorded |
| Input | Synthetic data is used |
| Syntax | Flags match the installed version |
| Output | Every field is understood |
| Error | One failure case was tested |
| Cleanup | Files and sessions are removed |

Print this table or copy it into your lab journal. Tick each row before you finish a session. A missed row is usually the cause of a confusing result later.

## 22. Self-test questions

Question: What is the first thing to check before running a tool? Answer: Confirm the target is inside your lab scope.

Question: Why record the tool version? Answer: Flags and defaults change. A command from a guide may not match your installation.

Question: Why use synthetic data? Answer: It avoids exposing real credentials or personal information.

Question: What should you do with an unfamiliar flag? Answer: Read the help output and write down its meaning before using it.

Question: Why test a failure case? Answer: Error messages teach the limits of the tool and help you troubleshoot later.

Question: What makes a cheat sheet useful? Answer: It is short enough to scan and accurate enough to trust. Both come from verification.


## Output format

OpenSSL prints certificate fields as labelled text. `openssl verify` prints either a success line or an error naming the failed check. Browser warnings describe the broken part of the chain. Record the issuer, subject, validity dates, and SAN when you inspect a lab certificate.

## References

- [RFC 5280: X.509 Certificate and CRL Profile](https://www.rfc-editor.org/rfc/rfc5280) — IETF. Accessed 2026-11-27.

Related vault paths: `04-Cryptography/`, `15-References-and-Resources/Cheat-Sheets/TLS-Cheat-Sheet.md`, `15-References-and-Resources/Cheat-Sheets/RSA-Cheat-Sheet.md`.
