---
title: "Lab: OpenSSL Common Errors"
aliases:
  - OpenSSL troubleshooting Lab
tags:
  - cryptography
  - openssl
  - lab
  - troubleshooting
type: lab
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Lab: OpenSSL Common Errors

> [!info]+ Key idea
>
> OpenSSL error messages are terse but highly diagnostic once you know what they mean. This lab deliberately triggers the most frequent failures: wrong formats, missing certificates, bad passphrases, unsupported algorithms, verification errors, and version mismatches. Each case is paired with the exact fix.

> [!warning]+ Reproduce in a local lab
>
> Every failing command here uses local dummy keys and files. Do not use production keys or live systems to practise error handling.

## Lab Title

Diagnosing and Fixing Frequent OpenSSL CLI Failures

## Objective

You will reproduce a set of common OpenSSL errors, identify the root cause from the message, and apply the fix. You will learn to read error queues, check file formats before parsing, and recognise version-related differences between OpenSSL 1.1.1 and 3.x.

## Difficulty

Intermediate. It assumes the earlier OpenSSL labs because several errors depend on generated files.

## Learning Outcomes

After completing this lab you will be able to:

- Interpret `unable to load private key`, `no start line`, and `bad decrypt`.
- Diagnose verification failures by depth and reason.
- Recognise algorithm-unavailable errors caused by providers.
- Fix password-source and passphrase mistakes.
- Distinguish version-related syntax changes from real bugs.
- Use `ERR` output and `-verbose` flags effectively; see [[OpenSSL-Architecture]].

## Prerequisites

- [[OpenSSL-Installation-and-Version]], [[OpenSSL-Certificate-Generation]], [[OpenSSL-Certificate-Verification]], and [[OpenSSL-Engine-and-Providers]].
- Basic shell error redirection.

## Required Software

| Item | Purpose | Assumed version |
|---|---|---|
| OpenSSL CLI | Reproduce errors | 3.x |
| Shell | Run commands | any |

## Environment Setup

```bash
mkdir -p ~/crypto-labs/openssl/errors
cd ~/crypto-labs/openssl/errors
umask 077
openssl version
printf 'abc' > sample.txt
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out key.pem
```

The directory contains one valid dummy key and one text file. Errors will be triggered deliberately and files will be created as needed.

## Initial State

A clean directory with one key and one text file. No certificates yet.

## Step-by-Step Procedure

1. Trigger a wrong-format parse error and fix it with `-inform`.
2. Trigger a passphrase error and fix the password source.
3. Trigger a verification error and diagnose it by depth.
4. Trigger an algorithm-unavailable error and identify the provider.
5. Trigger a AEAD-related error with `openssl enc`.
6. Trigger a version-related option error and find the alternative.
7. Record each error, cause, and fix in a table.

## Commands and Code

Wrong input format:

```bash
openssl x509 -in sample.txt -noout -subject
```

This prints an error about no start line or unable to load certificate. `sample.txt` is not a certificate. Create a real certificate and try again:

```bash
openssl req -new -x509 -key key.pem -subj "/CN=localhost" -days 1 -out cert.pem
openssl x509 -in cert.pem -noout -subject
openssl x509 -inform DER -in cert.pem -noout -subject
```

The last command fails because the file is PEM but was declared DER. Remove `-inform DER` to fix it.

Wrong passphrase:

```bash
openssl pkey -in key.pem -aes-256-cbc -passout pass:Correct -out enc_key.pem
openssl pkey -in enc_key.pem -passin pass:Wrong -noout -text
openssl pkey -in enc_key.pem -passin pass:Correct -noout -text | head -3
```

The first decryption attempt prints a decrypt error. The second succeeds. Note that OpenSSL may report "bad decrypt" or a more generic error depending on the command.

Verification failure:

```bash
openssl verify -CAfile cert.pem cert.pem
```

A self-signed certificate used as its own trust anchor normally verifies. To create a real failure, issue a second self-signed certificate:

```bash
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out other.pem
openssl req -new -x509 -key other.pem -subj "/CN=other" -days 1 -out other.crt
openssl verify -CAfile cert.pem other.crt
```

The error names a depth and a reason. Depth 0 is the leaf. A self-signed certificate error means the certificate is not in the supplied trust store.

Algorithm unavailable:

```bash
openssl dgst -ripemd160 sample.txt
```

If the build does not load the legacy provider, this fails with an algorithm-not-found error. Check with:

```bash
openssl list -digest-algorithms | grep -i ripemd
openssl dgst -provider legacy -provider default -ripemd160 sample.txt
```

See [[OpenSSL-Engine-and-Providers]] for provider configuration.

AEAD unsupported:

```bash
openssl enc -aes-256-gcm -in sample.txt -out out.bin -pass pass:test
```

This fails with a message that authenticated encryption modes are not supported by `enc`. That is intentional; use EVP or `openssl cms`; see [[OpenSSL-Symmetric-Encryption]].

Version-related differences:

```bash
openssl genrsa -out old_style.pem 2048
```

`genrsa` is deprecated but still works in 3.x. It produces PKCS#1 by default in many builds. The modern equivalent is `genpkey`, shown earlier. Similarly, `-engine` options are deprecated and `-provider` should be used instead.

Inspect the error queue in C programs with `ERR_print_errors_fp(stderr)`. From the CLI, add `-verbose` where supported to get more detail.

## Expected Output

Illustrative output:

```text
Could not read certificate from sample.txt
error: self-signed certificate
AEAD ciphers not supported by the enc utility
```

Exact wording varies by version. The important skill is matching the message to the cause rather than memorising one string.

## Technical Explanation

OpenSSL reports failures through an error queue. Each entry contains a library, function, reason, file, and line. The CLI prints a filtered version. In C, `ERR_print_errors_fp` dumps the queue; see [[C-OpenSSL-RSA]].

Error categories:

- Parse errors: the file is not the expected format, the PEM header is wrong, or the file is DER without `-inform DER`.
- Password errors: wrong passphrase, wrong `-passin` or `-passout` syntax, or an encrypted key supplied where an unencrypted one is expected.
- Verification errors: untrusted issuer, expired certificate, wrong purpose, hostname mismatch, or malformed extensions.
- Algorithm errors: the algorithm is disabled at compile time, lives in another provider, or is misspelled.
- Usage errors: a flag belongs to a different command, or a mode is intentionally unsupported.

Version differences are not errors in the security sense but they produce errors. OpenSSL 3.x moved MD2, RIPEMD160, RC2, and RC4 to the legacy provider, deprecated engines, changed `enc -S` behaviour, and added `genpkey` as the recommended key generation command. Reading `openssl version -a` first prevents most confusion.

### A diagnostic checklist

Work through the same questions every time an OpenSSL command fails. First, is this the right version? Run `openssl version -a` and compare with the documentation you are following. Second, is the file what you think it is? Check the first line with `head`, the size with `wc -c`, and the format with `file`. A DER file read as PEM and a PEM file read as DER produce confusing parse errors that look like corrupted data.

Third, is the algorithm available? Use the relevant `openssl list` command and check the active providers. A digest that was available in OpenSSL 1.1.1 may now require `-provider legacy`. Fourth, is the input encrypted? An encrypted private key supplied without `-passin` produces an error that can be mistaken for a corrupt file. Fifth, did verification fail for a reason you can name? Read the depth and reason, then look at the relevant certificate with `openssl x509 -text`.

Sixth, check the simplest explanations: a typo in a filename, a missing output directory, a port already in use, or an extra byte in input from `echo` instead of `printf`. These account for a large share of lab failures and are easy to overlook when you expect a cryptographic problem.

Finally, capture the exact command and exact error text before changing anything. Error wording varies between versions, and a message that seems opaque in isolation often becomes obvious when you compare it with a working command from the same lab. The habit of recording both sides is more valuable than memorising a list of messages.

### Turning diagnostics into a habit

Make a short table in your notebook with three columns: exact error text, cause, and fix. Add a row each time a command surprises you. After a few labs, patterns emerge: most parse errors are format mismatches, most verification errors are a missing CA or a wrong purpose, and most algorithm errors are provider issues. That table becomes more useful than any fixed list because it reflects your own environment and version.

When you ask for help, include the exact command, the exact error, the OpenSSL version, and what you expected. Those four items are enough to diagnose nearly every issue in this module. Omitting the version is the most common reason a question goes unanswered, because the answer may be different for 1.1.1 and 3.x.

## Mathematical Explanation

There is little mathematics in error handling, but one point matters. A "bad decrypt" message does not necessarily mean the password was wrong. In authenticated modes, any modification to ciphertext produces authentication failure; in unauthenticated modes with padding, a wrong key usually produces a padding failure. The message describes a check that failed, not the root cause. This distinction is important when diagnosing [[Padding-Oracle-Vulnerabilities]].

## Security Analysis

Error messages can leak information. A server that distinguishes "padding error" from "authentication error" may be acting as an oracle. Applications must handle verification failures uniformly and avoid verbose errors to untrusted clients; see [[Insecure-Error-Handling]] and [[Padding-Oracle-Vulnerabilities]].

Conversely, suppressing all errors in a lab prevents learning. Use verbose diagnostics locally and careful, generic errors in production.

Do not "fix" a verification error by disabling verification. Flags such as `-verify_quiet` or omitting `-verify_return_error` change output behaviour, not trust. The correct fix is to supply the right CA, hostname, and purpose.

## Verification

Verify the following:

- A PEM file read as DER fails and the corrected command succeeds.
- A wrong passphrase fails and the correct one succeeds.
- A certificate not signed by the supplied CA fails verification.
- A legacy digest fails without the legacy provider and succeeds with it.
- `openssl enc -aes-256-gcm` fails by design.

Record each error message locally. Since wording varies across versions, your notes are more useful than a copied table.

## Common Errors

- Adding `-provider legacy` without also loading `default`, which can make common algorithms unavailable. Load both when you need legacy and modern algorithms together.
- Assuming a verify error at depth 0 concerns the CA. Depth 0 is the leaf.
- Using `-pass pass:...` in production, exposing the passphrase in process listings.
- Treating a deprecation warning as a fatal error. It is a signal to modernise the command.
- Ignoring the first error in a queue and reading only the last one.

## Troubleshooting

Start with three questions: what is the file format, what is the OpenSSL version, and which provider supplies the algorithm. They resolve most failures.

For C programs, print the full error queue immediately after the failing call. Delaying the print can allow later calls to add unrelated entries.

## Cleanup

```bash
rm -f sample.txt key.pem cert.pem enc_key.pem other.pem other.crt \
      old_style.pem out.bin
```

All keys and certificates are dummy lab material.

## Knowledge Check

1. What does `no start line` usually indicate?
2. Why does a wrong password often produce a padding error rather than a clear message?
3. What does verification depth 0 refer to?
4. Why might a digest be reported as unavailable?
5. Why should production code avoid verbose verification errors?

## References

- [openssl error handling overview](https://docs.openssl.org/3.0/man7/evp/) — OpenSSL Project, 3.0. Accessed 2026-11-24.
- [ERR_print_errors_fp manual page](https://docs.openssl.org/3.0/man3/ERR_print_errors_fp/) — OpenSSL Project, 3.0. Accessed 2026-11-24.
- [openssl-verification-options manual page](https://docs.openssl.org/3.0/man1/openssl-verification-options/) — OpenSSL Project, 3.0. Accessed 2026-11-24.
- [OpenSSL 3.0 migration guide](https://docs.openssl.org/3.0/man7/migration_guide/) — OpenSSL Project, 3.0. Accessed 2026-11-24.
- [RFC 8017: PKCS #1 v2.2, RSA padding requirements](https://www.rfc-editor.org/rfc/rfc8017) — IETF, 2016. Accessed 2026-11-24.
