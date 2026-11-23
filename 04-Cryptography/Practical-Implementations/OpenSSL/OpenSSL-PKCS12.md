---
title: "Lab: OpenSSL PKCS12"
aliases:
  - openssl pkcs12 Lab
tags:
  - cryptography
  - openssl
  - lab
  - certificates
type: lab
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Lab: OpenSSL PKCS12

> [!info]+ Key idea
>
> PKCS#12 bundles a private key, an end-entity certificate, and optional chain certificates into one encrypted file, commonly with a `.p12` or `.pfx` extension. OpenSSL 3.x uses modern AES and PBKDF2 defaults, while older versions used 3DES and RC2. This lab creates, inspects, and extracts a local lab bundle.

> [!warning]+ Dummy certificates and passphrases only
>
> The key and certificates here are lab artefacts. A PKCS#12 file contains a private key, so protect it with restrictive permissions and a strong passphrase even in a lab.

## Lab Title

Creating, Inspecting, and Extracting a PKCS#12 Bundle

## Objective

You will package the lab server key and certificate into a PKCS#12 file, inspect its contents and algorithms, extract the certificate and key, and explain the OpenSSL 3.x changes that affect compatibility with older tools.

## Difficulty

Intermediate. You need the certificate generation lab and file permission awareness.

## Learning Outcomes

After completing this lab you will be able to:

- Create a bundle with `openssl pkcs12 -export`.
- Include the CA chain with `-certfile`.
- Inspect a bundle with `openssl pkcs12 -info -noout`.
- Extract certificates and keys with `-clcerts`, `-cacerts`, and `-nocerts`.
- Explain the OpenSSL 3.x default algorithms and the `-legacy` option.
- Explain when a PKCS#12 file is appropriate; see [[PKCS-Standards]].

## Prerequisites

- [[OpenSSL-Certificate-Generation]] from this category.
- [[PKCS-Standards]] and [[Key-Formats]] from Module 3.
- [[OpenSSL-Engine-and-Providers]] for the legacy provider.

## Required Software

| Item | Purpose | Assumed version |
|---|---|---|
| OpenSSL CLI | Build and read PKCS#12 | 3.x |
| Shell | Run commands | any |

## Environment Setup

```bash
cd ~/crypto-labs/openssl/certs
umask 077
openssl version
ls -l lab_server.key lab_server.crt lab_ca.crt
```

The three input files come from the certificate generation lab. The CA key is not needed for PKCS#12 creation.

## Initial State

A directory containing the lab CA certificate, the lab server certificate, and its private key. No bundle exists yet.

## Step-by-Step Procedure

1. Create a PKCS#12 bundle containing the server key, server certificate, and CA certificate.
2. Inspect the bundle without printing the key.
3. Print algorithms and MAC details.
4. Extract the certificates and the private key into separate PEM files.
5. Verify the extracted certificate against the lab CA.
6. Create a legacy-format bundle for comparison and explain the difference.

## Commands and Code

Create the bundle:

```bash
openssl pkcs12 -export \
  -inkey lab_server.key \
  -in lab_server.crt \
  -certfile lab_ca.crt \
  -name "Lab Server Key and Certificate" \
  -out lab_bundle.p12 \
  -passout pass:LabOnlyBundlePass
```

`-export` creates a PKCS#12 file. `-inkey` supplies the private key. `-in` supplies the end-entity certificate that matches the key. `-certfile` adds additional certificates, here the issuing CA, so a recipient can build the chain. `-name` sets a friendly name for the key and certificate pair. `-out` names the bundle. `-passout pass:...` sets the export passphrase; in real use supply it interactively or from a protected source.

Inspect without extracting the key:

```bash
openssl pkcs12 -in lab_bundle.p12 -info -noout \
  -passin pass:LabOnlyBundlePass
```

`-info` prints details about the contents. `-noout` suppresses the PEM output so the private key is not printed. `-passin` supplies the passphrase. The output lists the MAC algorithm, the certificate algorithms, and the friendly name.

Extract only certificates:

```bash
openssl pkcs12 -in lab_bundle.p12 -clcerts -nokeys \
  -out extracted_cert.pem \
  -passin pass:LabOnlyBundlePass

openssl pkcs12 -in lab_bundle.p12 -cacerts -nokeys \
  -out extracted_ca.pem \
  -passin pass:LabOnlyBundlePass
```

`-clcerts` keeps only the client or end-entity certificate, not the CA chain. `-cacerts` keeps only CA certificates. `-nokeys` prevents private key output. Combined, these flags let you split a bundle safely.

Extract the private key:

```bash
openssl pkcs12 -in lab_bundle.p12 -nocerts -nodes \
  -out extracted_key.pem \
  -passin pass:LabOnlyBundlePass
```

`-nocerts` omits certificates. `-nodes` leaves the private key unencrypted in the output file; the name historically means "no DES encryption". Use it only when you immediately re-protect the key or need it for a local test server. The resulting file has mode 0600 thanks to `umask`.

Verify the extracted certificate:

```bash
openssl verify -CAfile extracted_ca.pem extracted_cert.pem
```

This should print `OK`, confirming that the CA certificate was bundled correctly.

Create a legacy bundle for comparison:

```bash
openssl pkcs12 -export -legacy \
  -inkey lab_server.key -in lab_server.crt \
  -out lab_bundle_legacy.p12 \
  -passout pass:LabOnlyBundlePass
```

The `-legacy` flag uses older algorithms compatible with legacy clients. In OpenSSL 3.x it requires the legacy provider to be available. Only use this when a specific old system requires it.

## Expected Output

Illustrative output:

```text
MAC: sha256, Iteration 2048
PKCS7 Encrypted data: PBES2, KDF PBKDF2, Encryption algorithm AES-256-CBC
Certificate bag
lab_server.crt: OK
```

The exact algorithm names and iteration counts depend on the OpenSSL version and build. The verification result must be `OK`.

## Technical Explanation

A PKCS#12 file is a container with encryption and integrity protection. It can hold private keys, certificates, and other secrets. The passphrase protects the contents through password-based encryption, and a MAC allows detection of modification.

OpenSSL 3.x changed the default algorithms. Earlier releases typically used RC2 or 3DES with SHA-1 based key derivation, which modern clients increasingly reject. OpenSSL 3.x defaults to AES-256-CBC with PBKDF2 and SHA-256, which is interoperable with current systems but may be rejected by very old ones. The `-legacy` flag restores old behaviour when the legacy provider is loaded; see [[OpenSSL-Engine-and-Providers]].

The different extraction flags exist because a bundle can contain multiple objects. `-clcerts` selects the end-entity certificate, `-cacerts` selects CA certificates, and `-nokeys` or `-nocerts` restricts the object types. Using `-nodes` writes an unencrypted key; that is a deliberate choice with security consequences, not a default to accept blindly.

PKCS#12 is a transport and storage format, not a cryptographic protocol. It does not establish trust by itself. The receiving system must still validate the chain and hostname when using the contents.

### When to use a bundle

PKCS#12 is most useful when a single object must move as a unit: importing a key and certificate into a browser or operating-system store, configuring a server that expects one file, or backing up a small identity. It is less useful in automated systems that manage keys and certificates separately, where storing them as distinct PEM files with their own permissions gives finer control. If your deployment never needs the combined form, avoid creating it; every extra copy of a private key is another thing to protect.

The friendly name set with `-name` is used by some clients to label the imported identity. It is not a security field and should not be treated as one. A client choosing among several certificates by friendly name can pick the wrong one if names collide; prefer explicit certificate selection in configuration.

Compatibility deserves a final word. Older Java and Windows systems may reject modern PKCS#12 defaults, which is why `-legacy` exists. Before using it, confirm that the receiving system truly cannot handle AES and PBKDF2. If it cannot, treat that as a migration item rather than a permanent setting: legacy algorithms in a long-lived identity file are a liability; see [[OpenSSL-Engine-and-Providers]].

For a local TLS lab, a bundle is optional. [[OpenSSL-TLS-Testing]] uses separate key and certificate files, which makes it easier to see which object a command is consuming.

### Bundles in a PKI workflow

In a larger PKI, a PKCS#12 bundle is usually issued to an end entity after its certificate is approved. The CA operator packages the key generated by the requester (or generated centrally and delivered securely), the signed certificate, and any intermediates. The requester then imports the bundle into the application or operating-system store. Because the bundle includes the private key, delivery must be authenticated and protected; handing it over an ordinary email channel defeats the protection it provides.

If the key was generated centrally, the CA has seen the private key, which may be unacceptable under your policy. Generating the key on the end device and sending only a CSR, as in [[OpenSSL-Certificate-Generation]], avoids that issue. The resulting bundle then contains only material the end entity already had, plus the publicly signed certificate.

For automated services, storing the key and certificate as separate files with distinct permissions is often simpler than maintaining bundles. Keep PKCS#12 for the cases where a single importable object is genuinely required.

## Mathematical Explanation

PKCS#12 uses password-based key derivation to turn the passphrase into encryption and MAC keys. PBKDF2 applies a hash repeatedly with a salt, so each guessing attempt is expensive. The iteration count printed by `-info` controls that cost; higher is slower for attackers and for legitimate users.

The MAC is keyed with a value derived from the same passphrase. It covers the authenticated content of the file, so an attacker who modifies a certificate without knowing the passphrase cannot produce a valid MAC.

The private key inside the bundle is typically stored in PKCS#8 encrypted form, which itself uses password-based encryption. This layered design means the same passphrase may be used for several derivations with different salts and purposes.

## Security Analysis

A PKCS#12 file is a single point of failure. If it is lost or stolen, the attacker gets both the private key and the certificates. Protect it with a strong passphrase, restrictive file permissions, and careful distribution. Do not email it or place it in a source repository.

The passphrase on the command line is visible to other processes. Use interactive prompting for anything that matters. The lab uses an explicit passphrase only for reproducible output.

Legacy algorithms are a compatibility compromise. RC2 and SHA-1 based derivation are weak by modern standards. If an old client requires `-legacy`, plan to replace that client rather than making legacy the default.

## Verification

Verify the following:

- `openssl pkcs12 -info -noout` lists the algorithms without printing the key.
- The extracted end-entity certificate verifies against the extracted CA certificate.
- The extracted key matches the server certificate; check with `openssl pkey -in extracted_key.pem -pubout` and compare with `openssl x509 -in extracted_cert.pem -pubkey`.
- The bundle file has mode 0600.
- A wrong passphrase causes an error.

## Common Errors

- Forgetting `-nokeys` during inspection, printing the private key to the terminal.
- Using `-nodes` without understanding that the extracted key is now unencrypted.
- Omitting `-certfile`, producing a bundle whose chain cannot be built by the recipient.
- Using `-legacy` without the legacy provider available, causing an error.
- Supplying the passphrase on the command line in a real deployment.

## Troubleshooting

If a legacy client cannot read a 3.x bundle, check the algorithm names with `-info`. If the client only supports 3DES or RC2, regenerate with `-legacy` and confirm the provider is loaded.

If `pkcs12` reports MAC verification failure, either the passphrase is wrong or the file was modified. Do not ignore this error.

## Cleanup

```bash
rm -f lab_bundle.p12 lab_bundle_legacy.p12 extracted_cert.pem \
      extracted_ca.pem extracted_key.pem
```

The extracted key is a private key and must be deleted. Keep the original lab certificates for the TLS lab.

## Knowledge Check

1. What does a PKCS#12 bundle typically contain?
2. What changed in OpenSSL 3.x default PKCS#12 algorithms?
3. What does `-nokeys` accomplish during inspection?
4. What is the effect of `-nodes` during extraction?
5. Why is a bundle not a substitute for chain validation?

## References

- [openssl-pkcs12 command manual page](https://docs.openssl.org/3.0/man1/openssl-pkcs12/) — OpenSSL Project, 3.0. Accessed 2026-11-24.
- [RFC 7292: PKCS #12 v1.1](https://www.rfc-editor.org/rfc/rfc7292) — IETF, 2014. Accessed 2026-11-24.
- [RFC 8018: PKCS #5 v2.1 Password-Based Cryptography](https://www.rfc-editor.org/rfc/rfc8018) — IETF, 2017. Accessed 2026-11-24.
- [OpenSSL legacy provider overview](https://docs.openssl.org/3.0/man7/OSSL_PROVIDER-legacy/) — OpenSSL Project, 3.0. Accessed 2026-11-24.
