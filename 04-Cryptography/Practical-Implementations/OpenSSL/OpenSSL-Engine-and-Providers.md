---
title: "Lab: OpenSSL Engines and Providers"
aliases:
  - OpenSSL providers Lab
tags:
  - cryptography
  - openssl
  - lab
  - providers
type: lab
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Lab: OpenSSL Engines and Providers

> [!info]+ Key idea
>
> OpenSSL 3.x replaced engines with providers as the way to supply algorithm implementations. Providers can be loaded on the command line or through configuration, and the FIPS provider is a distinct module. This lab lists providers, loads the legacy provider for an old digest, inspects the FIPS provider configuration, and explains the deprecation of engines.

> [!warning]+ Loading legacy algorithms is a deliberate exception
>
> The legacy provider contains algorithms such as RC2, RC4, MD2, and RIPEMD160 that are retained for compatibility. Load it only when a specific old file or system requires it, and never make it the default for new work.

## Lab Title

Managing Providers and Understanding Engine Deprecation in OpenSSL 3.x

## Objective

You will list loaded providers, load the legacy provider explicitly, verify that a legacy digest becomes available, examine the FIPS provider configuration mechanism, and compare provider-based and engine-based commands. You will explain why providers matter for FIPS validation and hardware acceleration.

## Difficulty

Intermediate. You need the architecture lab and basic configuration file editing.

## Learning Outcomes

After completing this lab you will be able to:

- List providers with `openssl list -providers`.
- Load a provider with `-provider` and combine providers correctly.
- Explain the roles of default, base, legacy, and FIPS providers.
- Describe how `openssl fipsinstall` creates a FIPS provider configuration.
- Explain why `-engine` is deprecated in OpenSSL 3.x.
- Explain property queries and how they select implementations; see [[OpenSSL-Architecture]].

## Prerequisites

- [[OpenSSL-Architecture]] and [[OpenSSL-Installation-and-Version]] from this category.
- [[OpenSSL-Common-Errors]] for provider-related failures.
- Basic config file editing.

## Required Software

| Item | Purpose | Assumed version |
|---|---|---|
| OpenSSL CLI | Manage providers | 3.x |
| Shell and editor | Inspect config | any |

## Environment Setup

```bash
mkdir -p ~/crypto-labs/openssl/providers
cd ~/crypto-labs/openssl/providers
openssl version -a
openssl list -providers
openssl version -d
```

`openssl version -d` prints the directory containing `openssl.cnf`. Do not edit the system file during this lab; use per-command flags and a local copy if needed.

## Initial State

An empty directory. The system has the default and base providers active. The legacy and FIPS providers may be installed but not loaded.

## Step-by-Step Procedure

1. List active providers and identify their names and versions.
2. Try a legacy digest and observe the failure.
3. Load the legacy provider and repeat.
4. Combine legacy and default providers so modern algorithms still work.
5. Inspect the FIPS provider module path and configuration mechanism.
6. Run a deprecated engine command to see the warning.
7. Explain how property queries select implementations.

## Commands and Code

List providers in detail:

```bash
openssl list -providers
openssl list -providers -verbose
openssl list -provider default -digest-algorithms | head -20
```

`openssl list -providers` prints name, version, and status. `-verbose` adds implementation details. The second list command restricts algorithm listing to the named provider.

Test a legacy digest:

```bash
printf 'abc' > sample.txt
openssl dgst -ripemd160 sample.txt
```

If RIPEMD160 is unavailable, this fails with an algorithm-not-found error. Now load the legacy provider:

```bash
openssl dgst -provider legacy -ripemd160 sample.txt
```

This may work for the digest itself, but loading only the legacy provider can remove access to other algorithms. The robust form loads both:

```bash
openssl dgst -provider default -provider legacy -ripemd160 sample.txt
openssl dgst -provider default -provider legacy -sha256 sample.txt
```

`-provider` can be repeated. Loading `default` alongside `legacy` keeps SHA-256 and other common algorithms available. The order matters only for implementation preference when multiple providers supply the same algorithm; see the property discussion below.

Explore property queries:

```bash
openssl list -digest-algorithms -propquery 'provider=default' | head -15
openssl list -digest-algorithms -propquery 'fips=yes' | head -15
```

`-propquery` filters implementations by properties. The `fips=yes` query typically returns nothing until the FIPS provider is installed and activated. Properties are how EVP chooses an implementation: a fetch request can ask for a name plus properties such as `provider=default` or `fips=yes`.

Inspect FIPS configuration support:

```bash
openssl list -providers -verbose | head -30
openssl info -modulesdir
```

`openssl info -modulesdir` prints the directory containing loadable modules, including `legacy.so` and `fips.so` on systems that ship them. Creating a FIPS configuration normally uses:

```bash
openssl fipsinstall -out fipsmodule.cnf \
  -module "$(openssl info -modulesdir)/fips.so"
```

`openssl fipsinstall` runs the known-answer self-tests required by the FIPS module and writes a configuration file containing the module path and MAC. Do not activate it globally in this lab. To use it for one command, pass `-config` with a configuration that references the file; see the FIPS module guide in the references.

Engines are deprecated:

```bash
openssl engine -t
openssl list -engines
```

These commands may print deprecation warnings. Engines were the pre-3.0 mechanism for hardware accelerators and alternative implementations. In OpenSSL 3.x, providers serve that role, and engine support is deprecated. Some hardware vendors still ship engines, so you may encounter `-engine` in older documentation; see [[OpenSSL-Common-Errors]].

## Expected Output

Illustrative output:

```text
Providers:
  base
    name: OpenSSL Base Provider
    status: active
  default
    name: OpenSSL Default Provider
    status: active
FIPS-160-5 for RIPEMD160 not available without legacy provider
```

Exact messages and algorithm names depend on the build. The key observation is the active provider list and the change when `-provider legacy` is added.

## Technical Explanation

A provider is a loadable module that registers implementations of algorithms with OpenSSL's core. When code calls `EVP_Digest` or `EVP_EncryptInit_ex`, the core fetches an implementation matching the requested name and properties. This indirection is why the same C code can use a software AES implementation, a CPU-accelerated one, or a FIPS-validated module without changes.

The four standard providers are:

- default: the general-purpose algorithms used by nearly everything.
- base: low-level support implementations, often pulled in automatically.
- legacy: old algorithms kept for compatibility.
- FIPS: algorithms validated under the FIPS 140-3 module, with self-tests and stricter behaviour.

Providers can be loaded with `-provider` on the CLI, configured in `openssl.cnf`, or loaded programmatically in C. Loading only a non-default provider can make common algorithms unavailable, which is why the lab loads both `default` and `legacy`.

`openssl fipsinstall` performs the module's power-on self-tests and records a MAC of the configuration to detect tampering. Activating the FIPS provider changes behaviour: some algorithms become unavailable, some key sizes are restricted, and certain unapproved operations fail. These restrictions are intentional.

Engines predate providers and were tied to specific APIs such as `RSA_METHOD` and `ENGINE_*`. They are deprecated in 3.x but still present in many builds for compatibility. New integrations should use providers.

### Provider selection in practice

Most commands never need an explicit `-provider` flag because the default provider is loaded automatically. You need one in three situations. First, when you deliberately use an algorithm from the legacy provider. Second, when your organisation requires FIPS-validated implementations and you must request them with a property query. Third, when a hardware vendor supplies a provider that you want to use for specific keys or algorithms.

When you do pass `-provider`, remember that it replaces the automatic default loading for that command. A command that loads only the legacy provider may lose SHA-256. Load both providers in one command, as the lab does, unless you are certain the command needs only legacy algorithms. The same rule applies to property queries: a strict `fips=yes` query will reject implementations outside the FIPS module even if they are otherwise correct.

Configuration files offer a persistent alternative to command-line flags. A custom `openssl.cnf` can define provider sections and activate them for every command that reads that configuration. That is convenient for a dedicated lab environment but risky on a shared machine, because a malformed configuration can break unrelated tools. Prefer per-command flags while learning, then move to configuration once you understand the effect.

For C programmers, the equivalent calls are `OSSL_PROVIDER_load`, `EVP_MD_fetch`, and property query strings passed to fetch functions. The CLI flags are a direct reflection of that API; see [[OpenSSL-Architecture]] and [[C-OpenSSL-AES-GCM]].

## Mathematical Explanation

A property query is a logical predicate over implementation properties. If an implementation has properties $P$, a query $q$ selects it when $q(P)$ is true. For example, `fips=yes` selects only implementations marked FIPS-approved. This is a selection mechanism, not a change to the underlying mathematics: SHA-256 produces the same digest in the default and FIPS providers.

FIPS validation adds operational requirements: self-tests, key generation checks, and restrictions on approved algorithms. The mathematics of AES or SHA-256 does not change; the assurance process and allowed usage do.

## Security Analysis

Providers affect assurance. A FIPS-validated implementation is required by some regulated environments, but using it does not make an application compliant by itself. Key management, protocol configuration, and operational controls still matter; see the `12-Security-Standards-and-Frameworks/` domain in the standards domain.

Loading the legacy provider increases attack surface. Algorithms such as RC4 and MD5 are broken or weak and should only be used to process old data, never to create new protected data. If you must load legacy, restrict it to the specific command that needs it rather than the global configuration.

Hardware acceleration through providers can change performance and sometimes behaviour. Verify that a hardware-backed provider performs the required checks and does not bypass key protections.

## Verification

Verify the following:

- `openssl list -providers` shows default and base as active.
- A legacy digest fails without the legacy provider and succeeds with it.
- Loading default alongside legacy keeps SHA-256 working.
- A property query for `fips=yes` returns no algorithms before FIPS activation.
- An engine command prints a deprecation warning if engines are present.

## Common Errors

- Loading only `legacy`, which removes access to standard algorithms in that command.
- Editing the system `openssl.cnf` and breaking every OpenSSL command on the machine.
- Assuming the FIPS provider is active just because the module file exists.
- Treating a deprecation warning for `-engine` as an error. It is a migration signal.
- Using a property query with a typo, which silently returns no implementations.

## Troubleshooting

If an algorithm disappears after loading a provider explicitly, remember that explicit `-provider` flags replace the automatic default loading. Add `-provider default` back.

If `fipsinstall` fails, check the module path with `openssl info -modulesdir` and confirm that `fips.so` or the platform equivalent exists. Also confirm that the build includes the FIPS module.

## Cleanup

```bash
rm -f sample.txt fipsmodule.cnf
```

No system configuration was modified. Leave the installed providers as they were.

## Knowledge Check

1. What are the four common OpenSSL providers?
2. Why load default alongside legacy?
3. What does `openssl fipsinstall` accomplish?
4. Why are engines deprecated?
5. What does a property query such as `fips=yes` do?

## References

- [provider overview](https://docs.openssl.org/3.0/man7/provider/) — OpenSSL Project, 3.0. Accessed 2026-11-24.
- [OSSL_PROVIDER-legacy manual page](https://docs.openssl.org/3.0/man7/OSSL_PROVIDER-legacy/) — OpenSSL Project, 3.0. Accessed 2026-11-24.
- [OSSL_PROVIDER-FIPS manual page](https://docs.openssl.org/3.0/man7/OSSL_PROVIDER-FIPS/) — OpenSSL Project, 3.0. Accessed 2026-11-24.
- [openssl-fipsinstall command manual page](https://docs.openssl.org/3.0/man1/openssl-fipsinstall/) — OpenSSL Project, 3.0. Accessed 2026-11-24.
- [OpenSSL 3.0 migration guide](https://docs.openssl.org/3.0/man7/migration_guide/) — OpenSSL Project, 3.0. Accessed 2026-11-24.
