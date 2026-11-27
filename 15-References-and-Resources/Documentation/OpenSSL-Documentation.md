---
title: OpenSSL Documentation
module: References and Resources
category: Tool Documentation
resource_type: official-documentation
difficulty: Intermediate
status: ACTIVE
last_verified: 2026-11-27
tags:
  - references
  - official-documentation
  - openssl
  - cryptography
  - certificates
url: https://docs.openssl.org/
related_modules:
  - "03-Network-Security"
  - "04-Cryptography"
  - "05-Linux-and-Ethical-Hacking-Tools"
  - "07-Web-Security"
  - "11-Identity-and-Access-Management"
  - "15-References-and-Resources"
---

# OpenSSL Documentation

> [!info]+ Key idea
>
> The OpenSSL documentation is the authoritative manual for the `openssl` command-line tool and the OpenSSL library. This note explains its version selector, manual sections, and the pages most useful for certificate and cryptography labs.

> [!important]+ Match the version
>
> OpenSSL commands differ between release lines. The documentation site offers version-specific manual sets, including `3.0`, `3.5`, and `master`. Read the manual that matches the installed tool, not the newest one.

## Introduction

OpenSSL is an open-source toolkit for transport layer security and general cryptography. It provides a command-line tool, a C library, and providers that implement algorithms. It appears in almost every cryptography lab: generating keys, creating certificates, inspecting certificate chains, hashing files, and testing TLS connections.

The official documentation moved to `docs.openssl.org`. The older address `www.openssl.org/docs/` redirects there. Both redirects were observed on 2026-11-27. Version-specific manual paths such as `/3.0/man1/` and `/3.5/man1/` were fetched successfully, as was the master command page at `/master/man1/openssl/`.

This note explains how to use the documentation set. It does not replace the dedicated OpenSSL cheat sheet in `15-References-and-Resources/Cheat-Sheets/`.

## Reference record

| Field | Value |
|---|---|
| Official organization | OpenSSL project and OpenSSL Software Foundation |
| Documentation name | OpenSSL documentation and manual pages |
| Official URL | https://docs.openssl.org/ |
| Purpose | Document the `openssl` command, the library APIs, configuration, and providers |
| Main sections | man1 commands, man3 library functions, man5 configuration, man7 miscellaneous and SSL guides |
| Important technical topics | Keys, certificates, CSRs, hashing, encryption, TLS, EVP, providers, FIPS, configuration |
| Version information | Version-specific manual sets including 3.0, 3.5, and master were reached on 2026-11-27 |
| Target audience | Cryptography students, system administrators, application developers, security engineers |
| Recommended starting point | Open the version-specific `man1` section, then the page for the command you need |
| Related vault modules | `03-Network-Security`, `04-Cryptography`, `05-Linux-and-Ethical-Hacking-Tools`, `07-Web-Security`, `11-Identity-and-Access-Management`, `15-References-and-Resources` |
| Known limitations | Dense manual style; commands changed between release lines; master may document unreleased behaviour |
| Last verified | 2026-11-27 |

## Main sections

### man1: command-line tools

Section 1 documents commands. The central page is `openssl`, which lists all available subcommands. Individual pages cover `req`, `x509`, `pkey`, `pkeyutl`, `dgst`, `enc`, `rand`, `verify`, `ca`, `s_client`, `s_server`, and `cms`. A learner uses these pages to understand options before running a command.

### man3: library functions

Section 3 documents the C API. Topics include EVP for symmetric and asymmetric operations, SSL for transport connections, X509 for certificate handling, and BIO for input and output abstractions. Application developers use this section. Cryptography students use it to understand the layered design of the library.

### man5: configuration

Section 5 documents the configuration file format. It explains how algorithm providers are loaded and how default settings are applied. This matters when a lab command behaves differently from a manual example.

### man7: miscellaneous guides

Section 7 contains overview documents such as SSL, TLS, EVP, and provider guides. These are the best pages for conceptual understanding. A learner who reads the EVP guide before using the command-line tool understands what the tool is doing.

### Version selector

The site provides version-specific sets. This is the most important navigation feature. A command option available in one version may be absent in another. The `master` set describes the development tree and may include changes not present in a released version.

## Important technical topics

### Keys and certificates

The `req` command creates certificate signing requests. The `x509` command examines and signs certificates. The `verify` command checks a chain. The documentation defines every option, including output formats and extensions. A learner should read the relevant page before generating a certificate for a lab service.

### Hashing and random values

The `dgst` command computes message digests. The `rand` command generates random bytes. The documentation explains output formats and options. Use these commands with synthetic data in labs. Never treat a command-line hash as a password storage scheme; the OpenSSL documentation points to dedicated key derivation functions for that purpose.

### Encryption

The `enc` command performs symmetric encryption. The manual explains ciphers, modes, keys, and initialisation vectors. A learner in `04-Cryptography` should read the mode documentation before experimenting. A wrong mode or a reused initialisation vector is a common error.

### TLS testing

`s_client` connects to a TLS server and prints details of the handshake. `s_server` starts a test server. These commands are useful for inspecting protocol behaviour in a lab. The manual explains the options for certificates, protocol versions, and cipher suites.

```bash
openssl version
openssl list -digest-algorithms
```

The first command prints the installed version. The second lists available digest algorithms. Both are safe and read-only. Their output depends on the installed build, so no output is fabricated here.

## Navigating the documentation

The following diagram shows the route from a task to the correct versioned page.

```mermaid
flowchart TD
  A["Cryptography task"] --> B["Check the installed OpenSSL version"]
  B --> C["Open the matching documentation set"]
  C --> D["Read the command page"]
  D --> E["Read notes and warnings"]
  E --> F["Run in a local lab"]
  F --> G["Record version and command"]
```

The first step is a local version check, not a web search. Without it, a learner may read a manual for a different release. The notes section of a command page often contains warnings that matter more than the option list.

A practical sequence for a learner creating a lab certificate looks like this. Run `openssl version`. Open the matching documentation set. Read the `req` page. Identify the options you need. Generate a self-signed certificate in a lab directory. Inspect it with `x509`.

```text
https://docs.openssl.org/
https://docs.openssl.org/3.0/man1/
https://docs.openssl.org/3.5/man1/
https://docs.openssl.org/master/man1/openssl/
```

## Important pages for practical implementation

| Page or pattern | What it gives you | When to use it |
|---|---|---|
| `https://docs.openssl.org/` | Documentation entry point | Finding a manual set |
| Version-specific `man1` | Command syntax and options | Every command-line task |
| `man3` EVP pages | Library API behaviour | Development work |
| `man7` guides | Conceptual overviews | Learning the architecture |
| Configuration manual | Provider and default settings | Troubleshooting a command |
| `openssl version` output | Installed build information | Before reading any manual |

> [!warning]+ Master is not released
>
> The `master` documentation can describe features not present in your installed version. Use it only when you explicitly need to follow development work.

## Practical example

A learner wants to confirm the fields in a generated certificate. Check the installed version. Open the matching `x509` page. Generate a self-signed certificate with synthetic subject values in a local directory. Print the certificate and compare each field with the manual. No output is fabricated because it depends on the command you run.

```text
1. Run openssl version
2. Open the matching x509 page
3. Generate a synthetic certificate
4. Print the certificate fields
5. Record the version and command
```

The documentation supplies the field definitions. The lab supplies the certificate.

## Target audience and prerequisites

The documentation suits learners who understand basic cryptographic concepts such as key, certificate, and hash. A beginner should read `04-Cryptography` material first. System administrators can use the command pages without reading the library API.

## Reliability and limitations

The OpenSSL documentation is a primary source maintained by the project. Its main limitation is version drift. Commands changed substantially between older release lines and the 3.x series. Always check the installed version first.

The manual style is dense. Pages assume familiarity with cryptographic terms. The man7 guides help, but a learner may still need introductory material. This vault provides that context in `04-Cryptography`.

A successful command does not prove a secure design. A certificate generated in a lab is not trusted by a browser unless it is configured as a trusted root. The documentation explains the mechanics; the learner must understand the trust model.

## Recommended starting point

Run `openssl version`. Open the matching manual set. Read the man7 overview for the subject you are studying. Then read the man1 page for one command. Generate a synthetic certificate or hash in a lab and inspect the result. Record the version beside the command in your notes.

For applied web work, continue with `[[Wireshark-Documentation]]` to inspect a TLS handshake. For protocol rules, read `[[RFC-Index]]` and the TLS RFC notes.

## Related vault notes

- [[OpenSSH-Documentation]] — another tool that relies on keys and host authentication.
- [[Wireshark-Documentation]] — used to observe TLS traffic.
- [[Python-Documentation]] — the `ssl` and `hashlib` modules expose related operations.
- [[00-Documentation-Index]] — the entry point for this folder.

Use path text for modules outside this domain. Write `04-Cryptography/` as a folder reference rather than an Obsidian wiki link.

## Questions learners ask

Which manual should I read? The one matching the output of `openssl version`. The master set is for development work.

Is a self-signed certificate safe? It is fine for a local lab. It is not trusted by other systems unless explicitly configured. Read the trust guidance in the documentation.

Does OpenSSL define TLS? No. It implements the protocol. The specification lives in RFC documents listed in `[[RFC-Index]]`.

## Common mistakes

The first mistake is reading the master manual while running a released build. An option may not exist in your version. Run `openssl version` before opening any manual page. This single habit prevents many confusing errors.

The second mistake is treating a hash as a password storage scheme. A fast general-purpose hash is not suitable for passwords. The documentation points to dedicated key derivation functions. Use the library API or the appropriate command with documented parameters.

The third mistake is ignoring the notes section of a command page. Notes often describe format changes or compatibility issues. A learner who reads only the synopsis may produce output in an unexpected format.

The fourth mistake is assuming a self-signed certificate is trusted. It is useful in a local lab. Other systems will reject it unless it is explicitly configured as trusted. Read the trust guidance in the documentation and in `[[RFC-Index]]`.

## Practice plan

A learner can use a steady cycle with this documentation. Check the installed version. Open the matching manual set. Read a man7 overview for the subject. Read the man1 page for one command. Run the command on synthetic data. Record the version and the command in your notes.

For cryptography study, use this order. Start with `rand` and `dgst`, which are simple and safe. Move to key generation with `pkey` and `req`. Then create a certificate and inspect it with `x509`. Finish with `s_client` to observe a TLS connection in a lab.

Pair the TLS work with `[[Wireshark-Documentation]]`. The command shows what your client sends. The packet capture shows the handshake on the wire. Reading both makes the protocol concrete.

Keep all keys and certificates synthetic. Do not reuse a lab private key on a real service. Remove test files when the exercise ends.

## Deep dive: four areas of the manual

### Commands and library APIs

Section 1 of the manual documents commands. Section 3 documents library functions. A learner usually starts with commands. An application developer needs the library pages. The EVP pages in section 3 explain the high-level interface used for encryption, hashing, and signing. Reading them makes the command-line output easier to understand.

The command page for `openssl` lists every subcommand. Individual pages are more useful because they include notes. A learner should open the specific page rather than scanning the index.

### Providers and configuration

The 3.x release lines introduced providers. The documentation explains how algorithms are grouped into providers and loaded through configuration. A command may fail because a provider is not available, not because the algorithm is unknown. The man5 configuration pages describe this.

A learner who sees an unexpected error should read the configuration documentation before changing the command. This is a common source of confusion when following older tutorials.

### A certificate workflow

A typical lab workflow has four steps. Generate a private key. Create a certificate signing request. Issue a self-signed certificate or have it signed. Inspect the result. The manual pages for `pkey`, `req`, `x509`, and `verify` define each step.

Use synthetic subject values. Record the OpenSSL version and the exact commands. Do not reuse a lab key on a real service.

### Transport testing

`s_client` connects to a TLS server and prints handshake details. It is useful for checking which protocol version and cipher suite were negotiated. `s_server` provides a local test endpoint. The manual explains the options.

Pair this with `[[Wireshark-Documentation]]`. The command shows one side of the conversation. The capture shows the packets. Together they make the TLS handshake understandable.

## Verification record and scope

Four official addresses were reached on 2026-11-27. The documentation root, the 3.0 command manual, the 3.5 command manual, and the master command page all returned successful responses. The older `www.openssl.org/docs/` address redirects to the documentation root. That redirect is recorded rather than treated as a broken link.

Verification in this note means the addresses were reached. It does not mean every command page was rechecked. A learner who needs exact option syntax should open the page for the installed version.

No version number is asserted for the installed toolkit. The documentation site offers several version sets. A learner must check the local build with `openssl version` before reading a manual. This note records the observed manual sets, not a recommendation to use a particular one.

The documentation covers OpenSSL itself. It does not define the TLS protocol, which is specified in RFC documents reachable through `[[RFC-Index]]`. It also does not define application security requirements, which are described in `[[OWASP-Documentation]]`.

## Scope and limitations

The manual describes the toolkit. It does not make a design decision for the reader. A command can be run correctly while producing a certificate that is unsuitable for the intended purpose. The learner must understand the trust model.

Some commands need configuration that is not obvious from the synopsis. The provider and configuration pages explain this. A learner who sees an unexpected algorithm error should check the active configuration before changing the command.

Output formats change between release lines. A learner following an old tutorial may see a different layout. Read the manual for the installed version and record that version in the lab notes.

The documentation also does not define cryptography itself. Algorithm theory belongs in `04-Cryptography`. Protocol rules belong in the RFC notes reachable from `[[RFC-Index]]`.

Finally, the manual is dense. A learner should read the notes sections, which often carry the most important caveats. A short lab with synthetic data makes each page easier to understand.

## References

- [OpenSSL documentation](https://docs.openssl.org/) — OpenSSL project. Accessed 2026-11-27.
- [OpenSSL 3.0 command manual](https://docs.openssl.org/3.0/man1/) — OpenSSL project. Accessed 2026-11-27.
- [OpenSSL 3.5 command manual](https://docs.openssl.org/3.5/man1/) — OpenSSL project. Accessed 2026-11-27.
- [OpenSSL master command page](https://docs.openssl.org/master/man1/openssl/) — OpenSSL project. Accessed 2026-11-27.
