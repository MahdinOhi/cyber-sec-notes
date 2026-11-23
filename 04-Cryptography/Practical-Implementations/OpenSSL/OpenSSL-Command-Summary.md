---
title: "Lab: OpenSSL Command Summary"
aliases:
  - OpenSSL CLI Quick Reference
tags:
  - cryptography
  - openssl
  - lab
  - reference
type: lab
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Lab: OpenSSL Command Summary

> [!info]+ Key idea
>
> This note is a compact index of the commands covered in Module 7's OpenSSL labs. It groups commands by task, explains the recurring options, and records the safety rules that apply to all of them. It is a map back to the detailed labs, not a replacement for them.

> [!warning]+ Version and scope reminders
>
> Assumes OpenSSL 3.x. Check with `openssl version -a`. Use dummy keys, local files, and loopback addresses only. Never add a lab CA to a system trust store.

## Lab Title

OpenSSL 3.x CLI Quick Reference and Option Glossary

## Objective

You will build a personal command reference by grouping the commands you have used into categories, learning the shared option syntax, and creating a small local script that runs a safe subset of them. You will also identify which commands to avoid for new systems.

## Difficulty

Beginner to intermediate. It consolidates the earlier labs.

## Learning Outcomes

After completing this lab you will be able to:

- Find the right command for a given cryptographic task.
- Interpret common flags such as `-in`, `-out`, `-inkey`, `-CAfile`, and `-passin`.
- Distinguish modern commands from deprecated ones.
- Recall the safety rules for keys, certificates, and test servers.
- Create a reusable local reference file; see [[OpenSSL-Architecture]].

## Prerequisites

- The OpenSSL labs in this category, especially [[OpenSSL-Installation-and-Version]] and [[OpenSSL-Common-Errors]].
- Basic shell scripting if you create the optional script.

## Required Software

| Item | Purpose | Assumed version |
|---|---|---|
| OpenSSL CLI | All commands | 3.x |
| Shell | Run commands | any |

## Environment Setup

```bash
mkdir -p ~/crypto-labs/openssl/summary
cd ~/crypto-labs/openssl/summary
umask 077
openssl version -a
openssl list -commands
```

`openssl list -commands` prints the commands available in your build. Use it when a command from a reference is missing.

## Initial State

An empty directory. No keys or certificates are required for the reference commands in this lab. The optional script creates only temporary local files.

## Step-by-Step Procedure

1. Review the command groups below and compare them with `openssl list -commands`.
2. Learn the shared option syntax.
3. Identify deprecated commands and their replacements.
4. Create a local reference file with the commands you use most.
5. Run a safe smoke test covering version, randomness, digest, and key generation.
6. Clean up temporary files.

## Commands and Code

Inspection and version:

```bash
openssl version -a
openssl version -d
openssl list -commands
openssl list -providers
openssl list -digest-algorithms
openssl list -cipher-algorithms
openssl list -public-key-algorithms
```

Randomness:

```bash
openssl rand -hex 32
openssl rand -base64 24 -out token.b64
```

Hashing and MAC:

```bash
openssl dgst -sha256 file.txt
openssl dgst -sha3-256 file.txt
openssl mac -digest SHA256 -macopt hexkey:6b6579 -in file.txt HMAC
```

Symmetric encryption:

```bash
openssl enc -aes-256-cbc -pbkdf2 -iter 100000 -md sha256 \
  -in file.txt -out file.enc -pass pass:DummyLabPass
openssl enc -d -aes-256-cbc -pbkdf2 -iter 100000 -md sha256 \
  -in file.enc -out file.dec -pass pass:DummyLabPass
```

Remember that `openssl enc` does not support GCM or CCM; see [[OpenSSL-Symmetric-Encryption]].

Key generation and conversion:

```bash
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:3072 -out rsa.pem
openssl genpkey -algorithm EC -pkeyopt ec_paramgen_curve:prime256v1 \
  -pkeyopt ec_param_enc:named_curve -out ec.pem
openssl genpkey -algorithm ED25519 -out ed.pem
openssl genpkey -algorithm X25519 -out x.pem
openssl pkey -in rsa.pem -pubout -out rsa_pub.pem
openssl pkey -in rsa.pem -text -noout
openssl pkey -pubin -in rsa_pub.pem -text -noout
openssl rsa -in rsa.pem -check -noout
```

Signatures:

```bash
openssl dgst -sha256 -sign rsa.pem -sigopt rsa_padding_mode:pss \
  -sigopt rsa_pss_saltlen:digest -out sig.bin file.txt
openssl dgst -sha256 -verify rsa_pub.pem -sigopt rsa_padding_mode:pss \
  -sigopt rsa_pss_saltlen:digest -signature sig.bin file.txt
openssl pkeyutl -sign -inkey ed.pem -rawin -in file.txt -out ed_sig.bin
openssl pkeyutl -verify -pubin -inkey ed_pub.pem -rawin \
  -in file.txt -sigfile ed_sig.bin
```

Certificates:

```bash
openssl req -new -x509 -key ca.key -sha256 -days 3650 \
  -subj "/CN=Lab Root CA" -out ca.crt
openssl req -new -key server.key -subj "/CN=localhost" \
  -addext "subjectAltName=DNS:localhost" -out server.csr
openssl x509 -req -in server.csr -CA ca.crt -CAkey ca.key \
  -CAcreateserial -days 30 -extfile ext.cnf -out server.crt
openssl x509 -in server.crt -noout -text
openssl verify -CAfile ca.crt server.crt
openssl pkcs12 -export -inkey server.key -in server.crt \
  -certfile ca.crt -out bundle.p12
```

Local TLS testing:

```bash
openssl s_server -accept 127.0.0.1:8443 -cert server.crt \
  -key server.key -tls1_3 -www -quiet
openssl s_client -connect 127.0.0.1:8443 -servername localhost \
  -CAfile ca.crt -verify_return_error -verify_hostname localhost -brief
```

Format conversion:

```bash
openssl x509 -in cert.pem -outform DER -out cert.der
openssl x509 -inform DER -in cert.der -out cert.pem
openssl pkey -in key.pem -outform DER -out key.der
openssl pkcs8 -topk8 -nocrypt -in old.pem -out new.pem
```

A safe smoke test:

```bash
printf 'smoke test' > smoke.txt
openssl version
openssl rand -hex 16
openssl dgst -sha256 smoke.txt
openssl genpkey -algorithm ED25519 -out smoke_ed.pem
openssl pkey -in smoke_ed.pem -noout -text | head -3
rm -f smoke.txt smoke_ed.pem
```

Shared option glossary:

| Option | Meaning | Typical commands |
|---|---|---|
| `-in file` | Read input from a file | most commands |
| `-out file` | Write output to a file | most commands |
| `-inkey file` | Private or public key input | `pkeyutl`, `dgst` |
| `-pubin` | Treat `-inkey` as a public key | `pkey`, `pkeyutl` |
| `-pubout` | Output only the public key | `pkey`, `rsa` |
| `-CAfile file` | Trusted CA certificates | `verify`, `s_client` |
| `-passin`, `-passout` | Password source for input or output | `pkey`, `pkcs12`, `pkcs8` |
| `-noout` | Suppress encoded output | `x509`, `pkey`, `pkcs12` |
| `-text` | Print human-readable structure | `x509`, `pkey` |
| `-inform`, `-outform` | Input and output encoding | `x509`, `pkey`, `asn1parse` |
| `-provider` | Load a named provider | all commands |
| `-verify_return_error` | Abort on verification failure | `s_client` |

## Expected Output

Illustrative smoke-test output:

```text
OpenSSL 3.0.13 30 Jan 2024
5F3A... (32 hex characters)
SHA2-256(smoke.txt)= 9A7B...
ED25519
Private-Key: (256 bit)
```

The random value and digest differ on every run. The key type line confirms the generated algorithm.

## Technical Explanation

The command names reflect their layer. `dgst` handles digests and signatures, `pkeyutl` handles raw public-key operations, `pkey` handles key inspection and conversion, `x509` handles certificates, `req` creates certificate requests, `verify` validates chains, and `s_client` and `s_server` speak TLS. Choosing the right command is mostly a matter of identifying the object and operation.

Deprecated or restricted commands deserve special mention. `genrsa` is superseded by `genpkey`. `rsautl` is superseded by `pkeyutl`. `enc` does not support AEAD modes. `engine` options are deprecated in favour of providers. RC4, RC2, MD2, and RIPEMD160 live in the legacy provider.

Version checks prevent wasted time. OpenSSL 3.x changed `enc -S` semantics, default key formats, and provider behaviour. A command copied from a 1.1.1 tutorial may work but produce a different format; check the PEM header and the version string.

### Keeping the reference trustworthy

A quick reference becomes dangerous when it outlives the version it was written for. Put the exact output of `openssl version -a` at the top of your copy and re-run the smoke test after every upgrade. Commands that changed meaning across versions include `enc` with an explicit salt, `genrsa` output format, and anything involving engines or providers. A command that still runs may produce a different format than it did when you first recorded it.

Record the exit status check as part of the reference. In a script, a failing OpenSSL command may print an error and continue, and a downstream step can use a missing or stale file. Add `set -e` in bash scripts or check `$?` explicitly after each command. For verification commands, use the flags that turn a failure into a nonzero exit, such as `-verify_return_error` for `s_client`.

Keep secrets out of the reference itself. Dummy passphrases are fine in a lab file, but a reference that gets copied into a real project can carry those values with it. Prefer placeholders and interactive prompts. Similarly, keep local trust separate from system trust: every `-CAfile` in your reference should point at a lab file, never a system bundle.

Finally, link each reference line back to its detailed lab. A command without its explanation encourages cargo-cult use. The links in this note exist so that you can refresh the reasoning behind a flag before relying on it in an unfamiliar situation.

## Mathematical Explanation

The reference contains no new mathematics, but each command group maps to a primitive described earlier. Digests implement $H(m)$, MACs implement $\text{HMAC}_K(m)$, signatures implement $\text{Sign}_{sk}(H(m))$ or raw-message Ed25519 signing, encryption implements $E_K(m)$ with a mode, and key agreement implements $abG$. The detailed notebooks explain the equations; see the related labs linked throughout this note.

## Security Analysis

A quick-reference can become a source of unsafe habits. The commands above use dummy passphrases on the command line only because this is a lab. In production, supply passphrases interactively or from protected files, avoid printing private keys, and never disable verification to make an error go away.

Keep the reference local and version-specific. Record the exact OpenSSL version at the top so a future reader knows which syntax applies. When the version changes, re-run the smoke test before trusting the commands.

## Verification

Verify the following:

- `openssl list -commands` contains every command in the tables.
- The smoke test succeeds without errors.
- The generated Ed25519 key reports 256 bits.
- The digest of `smoke.txt` matches Python's `hashlib.sha256`.
- All temporary files are removed by the final command.

## Common Errors

- Copying a command without changing the filename or key path.
- Using `-verify_return_error` only on the client but forgetting `-CAfile`.
- Confusing `-ciphers` with TLS 1.3 `-ciphersuites`.
- Reusing a lab CA in a real trust store.
- Forgetting that `enc` output is unauthenticated.

## Troubleshooting

If a command is missing, check `openssl list -commands` and the installed package. Some builds omit less common commands.

If output differs from the illustrative examples, compare the OpenSSL version first, then the input bytes. Random values, fingerprints, certificates, and signatures are never fixed.

## Cleanup

```bash
rm -f token.b64 file.enc file.dec rsa.pem rsa_pub.pem ec.pem ed.pem \
      ed_pub.pem x.pem sig.bin ed_sig.bin ca.crt server.csr server.crt \
      bundle.p12 cert.der key.der old.pem new.pem
```

Keep only your own notes file. Do not leave lab keys or certificates in the working directory.

## Knowledge Check

1. Which command inspects a private key across algorithms?
2. Which command validates a certificate chain?
3. Why does `openssl enc` not support GCM?
4. Name two deprecated commands and their modern replacements.
5. Which two client flags make TLS verification meaningful?

## References

- [OpenSSL command documentation index](https://docs.openssl.org/3.0/man1/) — OpenSSL Project, 3.0. Accessed 2026-11-24.
- [openssl-list command manual page](https://docs.openssl.org/3.0/man1/openssl-list/) — OpenSSL Project, 3.0. Accessed 2026-11-24.
- [OpenSSL 3.0 migration guide](https://docs.openssl.org/3.0/man7/migration_guide/) — OpenSSL Project, 3.0. Accessed 2026-11-24.
- [FIPS 180-4: Secure Hash Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.180-4.pdf) — NIST, 2015. Accessed 2026-11-24.
- [RFC 8446: TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446) — IETF, 2018. Accessed 2026-11-24.
