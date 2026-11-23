---
title: "Lab: OpenSSL Architecture"
aliases:
  - OpenSSL Architecture Overview
tags:
  - cryptography
  - openssl
  - lab
  - architecture
type: lab
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Lab: OpenSSL Architecture

> [!info]+ Key idea
>
> OpenSSL is not one library. It is a command-line tool on top of two libraries, libcrypto and libssl, with a provider model that supplies algorithm implementations. Understanding these layers explains why a command can fail even when the syntax is correct, and why some operations work only after loading a provider.

> [!warning]+ Version assumption
>
> This lab assumes OpenSSL 3.x. OpenSSL 1.1.1 and earlier use engines instead of providers and have different command syntax. Always check `openssl version -a` before following any example.

## Lab Title

Mapping the OpenSSL CLI, libcrypto, libssl, EVP, and Provider Layers

## Objective

You will inspect an installed OpenSSL build, list its providers and algorithms, and trace how a simple command such as `openssl dgst -sha256` moves through the layers. You will identify which operations belong to libcrypto and which belong to libssl, and explain why providers matter for FIPS and legacy algorithms.

## Difficulty

Beginner to intermediate. You need a shell and no prior OpenSSL experience.

## Learning Outcomes

After completing this lab you will be able to:

- Name the two main OpenSSL libraries and state what each does.
- Explain the role of the EVP high-level interface.
- List loaded providers and distinguish default, base, legacy, and FIPS providers.
- Explain why the `openssl` command is a thin wrapper around the libraries.
- Interpret the output of `openssl version -a`.
- Explain the difference between an engine and a provider; see [[OpenSSL-Engine-and-Providers]].

## Prerequisites

- [[Cryptographic-Primitives]] and [[Introduction-to-TLS]] for context.
- A shell and an installed OpenSSL 3.x; see [[OpenSSL-Installation-and-Version]].

## Required Software

| Item | Purpose | Assumed version |
|---|---|---|
| OpenSSL CLI | Inspect build and providers | 3.x |
| Shell | Run commands | bash, zsh, or PowerShell |

## Environment Setup

```bash
mkdir -p ~/crypto-labs/openssl/architecture
cd ~/crypto-labs/openssl/architecture
openssl version -a
```

No keys or files are produced in this lab. Every command is read-only inspection of the installed toolkit.

## Initial State

An empty working directory. The OpenSSL installation is whatever the system provides. The output of `openssl version -a` varies by distribution, so treat the examples as illustrative rather than exact.

## Step-by-Step Procedure

1. Print the OpenSSL version and build details with `openssl version -a`.
2. Print the configuration directory with `openssl version -d`.
3. List loaded providers with `openssl list -providers`.
4. List digest algorithms, cipher algorithms, and key management algorithms.
5. Identify which algorithms come from the default provider.
6. Draw the layered structure yourself and label each command you ran.
7. Explain which layer a future C program would call.

## Commands and Code

Inspect the build:

```bash
openssl version
openssl version -a
openssl version -d
```

`openssl version` prints the version string and build date. The `-a` flag adds compiler settings, the platform, the directory used for configuration, and the list of enabled features. The `-d` flag prints only the configuration directory. On Debian and Ubuntu this is typically `/usr/lib/ssl` or `/usr/lib/x86_64-linux-gnu/ssl`; on macOS with Homebrew it differs.

List the providers:

```bash
openssl list -providers
openssl list -providers -provider default
openssl list -providers -verbose
```

`openssl list -providers` prints each provider's name, version, and status. The default provider is loaded automatically and contains the widely used algorithms. The base provider supplies low-level helpers. The legacy provider contains algorithms such as MD2, RIPEMD160, and RC4 that are retained for compatibility but are not recommended. The `-verbose` flag adds implementation details.

List algorithms:

```bash
openssl list -digest-algorithms
openssl list -cipher-algorithms
openssl list -key-mgmt-algorithms
openssl list -signature-algorithms
```

Each command prints the names you can pass to other commands, along with aliases. Use these lists instead of guessing names. For example, `SHA256` and `sha256` refer to the same digest, and `aes-256-gcm` is the AEAD cipher used in [[C-OpenSSL-AES-GCM]].

List public key algorithms:

```bash
openssl list -public-key-algorithms
```

This prints RSA, EC, ED25519, X25519, and others, including key types available through providers. It is the quickest way to confirm that your build supports a given algorithm before writing code.

## Expected Output

Illustrative output, abbreviated:

```text
OpenSSL 3.0.13 30 Jan 2024 (Library: OpenSSL 3.0.13 30 Jan 2024)
Providers:
  base
    name: OpenSSL Base Provider
    version: 3.0.13
    status: active
  default
    name: OpenSSL Default Provider
    version: 3.0.13
    status: active
```

Exact versions and provider names depend on your build. The key observation is that at least `default` is active. If `legacy` is missing, that is normal; see [[OpenSSL-Engine-and-Providers]].

## Technical Explanation

The OpenSSL architecture has four layers. At the bottom are providers, which contain implementations of algorithms. Above them sits libcrypto, the cryptography library, which exposes the EVP interface for ciphers, digests, MACs, key derivation, and public-key operations, plus lower-level APIs and utility routines for X.509, ASN.1, and BIOs. Above libcrypto sits libssl, which implements TLS and DTLS and depends on libcrypto for all cryptographic work. At the top is the `openssl` command-line tool, which is a set of commands calling the same libraries.

```mermaid
flowchart TD
    CLI["openssl CLI commands"] --> SSL["libssl: TLS and DTLS"]
    CLI --> CRYPTO["libcrypto: EVP, X.509, ASN.1, BIO"]
    SSL --> CRYPTO
    CRYPTO --> EVP["EVP high-level interfaces"]
    EVP --> PROV["Providers: default, base, legacy, FIPS"]
```

The diagram shows that the CLI does not implement cryptography itself. It parses arguments and calls library functions. This matters because a command and a C program using the same EVP call should produce identical results; the CLI is a convenient reference implementation.

Providers were introduced in OpenSSL 3.0. They replace the older engine mechanism for supplying algorithm implementations, especially for hardware and FIPS-validated modules. A provider can be loaded explicitly with `-provider` on the command line or configured in the OpenSSL configuration file. If an algorithm is unavailable, the first question is which provider supplies it.

The EVP layer is the recommended interface for new code. It offers algorithm-independent function names such as `EVP_Digest` and `EVP_EncryptInit_ex`, with the algorithm chosen by a parameter. This allows the library to route the call to the best available implementation.

### Following one command through the layers

It helps to trace a single command end to end. When you run `openssl dgst -sha256 file.txt`, the CLI first parses arguments and opens the input file through a BIO abstraction. It then asks libcrypto for a SHA-256 digest implementation through EVP. The core consults the loaded providers, finds the default provider's SHA2-256 implementation, and returns an EVP_MD object. The CLI feeds file bytes through `EVP_DigestUpdate`, finalises with `EVP_DigestFinal_ex`, and prints the resulting bytes as hexadecimal. No part of the CLI implements SHA-256 itself.

This trace explains several observations from the lab. Loading a different provider can change which implementation runs without changing the command. An algorithm can be absent even though the CLI is installed, because the provider that supplies it is not loaded. And a C program using `EVP_Digest` produces exactly the same output as the CLI, because both call the same function in the same library.

The same structure applies to public-key operations. A command such as `openssl pkeyutl -sign` builds an EVP_PKEY from a stored key, fetches a signature implementation, and performs the operation. Certificate commands add an X.509 layer on top, and TLS commands add libssl. Knowing which layer produced an error is the fastest way to choose the next diagnostic command; see [[OpenSSL-Common-Errors]].

### Why the CLI and C labs agree

The C labs in this module call the same EVP functions that the CLI commands call. That is why `openssl dgst -sha256` and the SHA-256 C program produce the same digest, and why the CLI can serve as an independent check on C code. When two implementations disagree, the cause is usually different input bytes or different parameters, not a different algorithm.

This relationship also explains deprecation warnings. A low-level function such as `SHA256_Update` bypasses the provider fetch that EVP performs, so it may not honour a property query or use a FIPS-validated module. The CLI always goes through EVP, which is one reason it is a good reference. New C code should do the same; see [[C-OpenSSL-SHA-256]].

## Mathematical Explanation

There is no mathematics specific to architecture, but the separation of layers has a useful analogy. A provider is like a set of arithmetic tables, libcrypto is the engine that selects and uses them, libssl is a protocol machine that requests cryptographic operations, and the CLI is a remote control. Knowing which layer reports an error tells you where to look. An error from the provider layer usually means an algorithm is unavailable; an error from libssl usually means a protocol or certificate problem.

## Security Analysis

Understanding the architecture has direct security consequences. Choosing a provider determines which implementation runs and whether it is FIPS-validated. Loading the legacy provider enables weak algorithms such as MD2 and RC4; that may be needed for old data but must not become the default for new systems.

Using the EVP interface rather than low-level algorithm-specific functions gives you consistent error handling, provider routing, and future compatibility. Low-level functions such as `AES_encrypt` and `SHA256_Update` are legacy APIs in OpenSSL 3.x; they still work but bypass some of the provider machinery.

The CLI can expose secrets through process arguments. Commands such as `openssl dgst -mac HMAC -macopt key:...` put the key in the process list. Prefer file-based or interactive password options where possible; see [[OpenSSL-HMAC]].

## Verification

Verify the following:

- `openssl version -a` reports a 3.x version.
- `openssl list -providers` shows an active default provider.
- `openssl list -digest-algorithms` includes SHA2-256.
- `openssl list -public-key-algorithms` includes ED25519 and X25519.
- A simple digest command works:

```bash
printf 'architecture test' | openssl dgst -sha256
```

If any of these fail, your build may be minimal or misconfigured. Record the exact output before asking for help.

## Common Errors

- Reading `openssl version` and assuming OpenSSL 1.1.1 syntax applies. Check the major version first.
- Assuming the legacy provider is always loaded. It is not, by design.
- Using `openssl list -cipher-algorithms` when you meant digest algorithms. The two lists are separate.
- Confusing libcrypto with libssl. A program that only hashes data needs libcrypto, not libssl.

## Troubleshooting

If `openssl list -providers` reports no active provider, check the OpenSSL configuration file path printed by `openssl version -d` and verify it is readable. A broken `openssl.cnf` can prevent automatic provider loading.

If an algorithm you expect is missing, confirm the exact spelling with the relevant `openssl list` command, then check whether a different provider supplies it.

## Cleanup

No files were created. Nothing to remove.

## Knowledge Check

1. What are libcrypto and libssl responsible for?
2. What does EVP provide to application developers?
3. Which provider is loaded by default?
4. Why might you deliberately load the legacy provider?
5. Why is the CLI considered a thin wrapper around the libraries?

## References

- [OpenSSL documentation home](https://docs.openssl.org/) — OpenSSL Project, current. Accessed 2026-11-24.
- [openssl-list command manual page](https://docs.openssl.org/3.0/man1/openssl-list/) — OpenSSL Project, 3.0. Accessed 2026-11-24.
- [openssl-version command manual page](https://docs.openssl.org/3.0/man1/openssl-version/) — OpenSSL Project, 3.0. Accessed 2026-11-24.
- [provider overview](https://docs.openssl.org/3.0/man7/provider/) — OpenSSL Project, 3.0. Accessed 2026-11-24.
- [EVP overview](https://docs.openssl.org/3.0/man7/evp/) — OpenSSL Project, 3.0. Accessed 2026-11-24.
