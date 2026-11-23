---
title: "Lab: OpenSSL Certificate Verification"
aliases:
  - openssl verify Lab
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

# Lab: OpenSSL Certificate Verification

> [!info]+ Key idea
>
> Verification builds a chain from an end-entity certificate to a trusted root and checks signatures, validity dates, and intended use. `openssl verify` performs that chain validation but does not check hostnames. This lab verifies the local lab chain, tests failure cases, and explains what a relying party must add.

> [!warning]+ openssl verify does not check the hostname
>
> A certificate can chain to a trusted root and still be for the wrong host. TLS clients perform hostname checks separately; see [[OpenSSL-TLS-Testing]] and [[Certificate-Validation-Failures]].

## Lab Title

Chain Building and Failure Testing with openssl verify

## Objective

You will verify the lab server certificate against the local CA, print the chain, test expiry and purpose options, and create a deliberately invalid certificate to confirm rejection. You will explain each verification option and the limits of command-line verification.

## Difficulty

Intermediate. You need the certificate generation and inspection labs.

## Learning Outcomes

After completing this lab you will be able to:

- Verify a certificate with `openssl verify -CAfile`.
- Print the verification chain with `-show_chain`.
- Check a certificate for a specific purpose with `-purpose sslserver`.
- Test validity at a given time with `-attime`.
- Explain why hostname checking is a separate step.
- Describe the checks a real relying party performs; see [[Certificate-Verification]] from Module 5.

## Prerequisites

- [[OpenSSL-Certificate-Generation]] and [[OpenSSL-Certificate-Inspection]] from this category.
- [[Public-Key-Certificates]] and [[Certificate-Verification]] from Modules 3 and 5.
- RFC 5280 for the formal profile.

## Required Software

| Item | Purpose | Assumed version |
|---|---|---|
| OpenSSL CLI | Verify certificates | 3.x |
| Shell | Run commands | any |

## Environment Setup

```bash
cd ~/crypto-labs/openssl/certs
openssl verify -CAfile lab_ca.crt lab_server.crt
```

This should print `lab_server.crt: OK`. If it does not, complete the generation lab again; the CA certificate must have `basicConstraints CA:TRUE`.

## Initial State

A directory containing a valid lab CA and server certificate. All names are fictional. No system trust store is modified.

## Step-by-Step Procedure

1. Verify the server certificate against the lab CA.
2. Print the chain with `-show_chain` and `-verbose`.
3. Verify with the `sslserver` purpose.
4. Test verification at a time outside the validity window.
5. Verify the self-signed CA directly.
6. Create an invalid certificate signed by a different dummy CA and confirm rejection.
7. Explain which checks are missing from `openssl verify` alone.

## Commands and Code

Basic verification:

```bash
openssl verify -CAfile lab_ca.crt lab_server.crt
```

`-CAfile` supplies the trusted CA certificate. Without it, OpenSSL uses the system trust store, which does not include the lab CA. The output is the filename followed by `OK` or an error description.

Show the chain:

```bash
openssl verify -CAfile lab_ca.crt -show_chain -verbose lab_server.crt
```

`-show_chain` prints each certificate in the validated path with its depth. Depth 0 is the leaf, and higher depths are issuers. `-verbose` adds details about each step. In this two-level lab the chain has two entries.

Check purpose:

```bash
openssl verify -CAfile lab_ca.crt -purpose sslserver lab_server.crt
openssl verify -CAfile lab_ca.crt -purpose sslclient lab_server.crt
```

`-purpose` tells OpenSSL which use case to validate for. `sslserver` matches the `serverAuth` extended key usage in the lab certificate. `sslclient` may fail because the certificate lacks `clientAuth`; that is expected and demonstrates that purpose checking works.

Test time:

```bash
openssl verify -CAfile lab_ca.crt -attime 2000000000 lab_server.crt
```

`-attime` sets the validation time as a Unix timestamp instead of the current clock. A timestamp far outside the certificate's validity window produces an error about the certificate being expired or not yet valid. This is useful for testing historical or future scenarios.

Verify the CA itself:

```bash
openssl verify -CAfile lab_ca.crt lab_ca.crt
```

A self-signed root is trusted because it appears in the trust store. Verification of a root against itself is a sanity check, not proof of trust.

Create a deliberately invalid chain:

```bash
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out rogue_ca.key
openssl req -x509 -new -key rogue_ca.key -sha256 -days 30 \
  -subj "/CN=Rogue Lab CA" \
  -addext "basicConstraints=critical,CA:TRUE" \
  -out rogue_ca.crt

openssl verify -CAfile lab_ca.crt -untrusted rogue_ca.crt lab_server.crt
```

`-untrusted` supplies intermediate certificates that may help build a chain. Here the rogue CA cannot have signed the server certificate, so verification fails. This models a common misconfiguration where the wrong intermediate is bundled.

Check partial chains and trust store behaviour:

```bash
openssl verify -partial_chain -CAfile lab_ca.crt lab_server.crt
```

`-partial_chain` allows validation to stop before a self-signed root. It is occasionally needed for constrained environments but weakens the normal assumption that the trust anchor is a root. Use it only when the protocol requires it.

## Expected Output

Illustrative output:

```text
lab_server.crt: OK
lab_server.crt: OK
depth=0 CN=localhost
depth=1 CN=Lab Root CA
lab_server.crt: OK
lab_server.crt: verification fail
error 10 at 0 depth lookup: certificate has expired
```

Exact error numbers and wording vary by version. The important results are success for the correct chain and failure for the rogue chain and out-of-range time.

## Technical Explanation

Path validation walks from the leaf certificate to a trust anchor. For each issuer candidate it checks the signature, the validity interval, name chaining, basic constraints, and key usage. OpenSSL also checks revocation if a CRL or OCSP response is supplied, but `openssl verify` does not fetch revocation information automatically.

Each command flag changes one aspect of this process. `-CAfile` loads trusted roots. `-untrusted` loads intermediates that are not trusted but may link the leaf to a root. `-purpose` checks extended key usage against a use case. `-attime` replaces the current time. `-show_chain` reports the path that succeeded.

Hostname verification is not part of `openssl verify`. A certificate for `example.com` that chains to the lab CA will verify successfully even when you connect to `localhost`. TLS clients compare the SAN entries with the requested hostname. In OpenSSL's TLS tooling this is done with `s_client -verify_hostname`; see [[OpenSSL-TLS-Testing]].

Name constraints and policy processing exist in RFC 5280 and are supported to varying degrees by different tools. For serious PKI validation, use a library with complete path validation and explicit policy configuration.

### The checks in a complete validation decision

A real relying party does more than `openssl verify`. It builds a chain to a trust anchor it has chosen, checks every signature and validity interval, confirms that each CA in the path is allowed to sign certificates, checks the purpose against the certificate's extended key usage, verifies revocation status, and compares the requested hostname with the subject alternative name. Only then can it use the public key in the leaf certificate. Missing any one of these steps is a common source of real vulnerabilities; see [[Certificate-Validation-Failures]] and [[Certificate-Verification]].

The division of labour between OpenSSL tools reflects that list. `openssl verify` handles chain construction, signatures, dates, and purpose. Hostname checking happens in the TLS layer through `s_client -verify_hostname`. Revocation checking needs explicit configuration or an external mechanism. Understanding the division prevents the dangerous assumption that one green result covers everything.

Time deserves special care. Certificates are valid only between `notBefore` and `notAfter`, and a machine with a wrong clock will reject otherwise valid certificates or accept ones that have expired. Use `-attime` to test boundary behaviour deliberately. For long-lived systems, monitor expiry dates rather than discovering them through an outage.

Trust anchors also deserve care. Supplying `-CAfile` for each lab keeps trust explicit and local. Installing a lab CA into a system trust store would make every application on the machine trust certificates signed by that key, which is a much broader decision than it first appears.

## Mathematical Explanation

For each link in the chain, verification computes

\[ \text{Verify}_{\text{pubkey}_{i+1}}(\text{signature}_i, \text{tbs}_i) = \text{valid} \]

using the signature algorithm named in the certificate. For RSA this is a modular exponentiation followed by a padding check; for ECDSA and Ed25519 it is the corresponding curve operation. If any link fails, the chain is rejected.

Validity checking compares the chosen time $t$ with $notBefore \le t \le notAfter$. With `-attime` you control $t$ directly. The time is normally taken from the local clock, which is why clock errors cause puzzling verification failures.

## Security Analysis

Successful chain verification means the certificate was signed by a trusted CA and is valid for the requested purpose at the chosen time. It does not mean the server presenting it is the legitimate owner unless hostname verification and private-key possession are also confirmed. The TLS handshake confirms key possession because the server must sign handshake data with the private key.

Trust store hygiene is critical. Adding a lab CA to a system trust store would allow it to issue certificates trusted by every application using that store. Keep lab trust explicit with `-CAfile` and never install lab roots system-wide.

Revocation is a separate mechanism. A certificate can chain successfully yet have been revoked. Production validation must check CRLs or OCSP, or use short-lived certificates. See [[Key-Revocation]] in `Practical-Implementations/Key-Management/`.

## Verification

Verify the following locally:

- Correct chain verifies successfully.
- Rogue CA chain fails.
- `-purpose sslserver` succeeds; a mismatched purpose can fail.
- `-attime` outside validity fails.
- `-show_chain` shows depth 0 and depth 1.
- A certificate with a modified byte fails verification.

## Common Errors

- Omitting `-CAfile`, causing the system trust store to be used and the lab certificate to be untrusted.
- Expecting hostname verification from `openssl verify`. It is not performed.
- Confusing `-untrusted` with `-CAfile`. Intermediates are not trust anchors.
- Using a CA certificate without `CA:TRUE`, which produces an invalid CA error.
- Ignoring clock errors on the machine, which make valid certificates appear expired.

## Troubleshooting

If verification fails with a depth error, read which depth failed. Depth 0 is the leaf; depth 1 is its issuer. A failure at depth 1 usually means the CA certificate is missing, malformed, or incorrectly configured.

If a purpose check fails unexpectedly, inspect `extendedKeyUsage` with `openssl x509 -ext extendedKeyUsage`. The lab server certificate only permits `serverAuth`.

## Cleanup

```bash
rm -f rogue_ca.key rogue_ca.crt
```

Leave the main lab certificates in place for the TLS and PKCS#12 labs. The rogue CA is disposable.

## Knowledge Check

1. What does `-CAfile` provide?
2. What is the difference between `-CAfile` and `-untrusted`?
3. What check does `openssl verify` not perform by default?
4. What does `-purpose sslserver` validate?
5. Why can a valid chain still belong to the wrong host?

## References

- [openssl-verify command manual page](https://docs.openssl.org/3.0/man1/openssl-verify/) — OpenSSL Project, 3.0. Accessed 2026-11-24.
- [openssl-verification-options manual page](https://docs.openssl.org/3.0/man1/openssl-verification-options/) — OpenSSL Project, 3.0. Accessed 2026-11-24.
- [RFC 5280: Internet X.509 Public Key Infrastructure Certificate Profile](https://www.rfc-editor.org/rfc/rfc5280) — IETF, 2008. Accessed 2026-11-24.
- [RFC 8446: TLS 1.3, certificate and hostname validation](https://www.rfc-editor.org/rfc/rfc8446) — IETF, 2018. Accessed 2026-11-24.
