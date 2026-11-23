---
title: "Lab: OpenSSL Installation and Version Checking"
aliases:
  - Installing OpenSSL 3.x
tags:
  - cryptography
  - openssl
  - lab
  - installation
type: lab
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Lab: OpenSSL Installation and Version Checking

> [!info]+ Key idea
>
> OpenSSL commands changed substantially between 1.1.1 and 3.x. Before doing any lab work you must know which version you have, which providers are available, and whether you have the development headers if you plan to compile C code. This lab covers installation and inspection across common platforms.

> [!warning]+ Do not replace the system OpenSSL on shared machines
>
> On Linux, the system OpenSSL is used by many packages. Installing from source into `/usr/local` can break tooling that expects the distribution build. Prefer the package manager, or build into a private prefix and set `PATH` and `LD_LIBRARY_PATH` for that shell only.

## Lab Title

Installing, Locating, and Fingerprinting an OpenSSL 3.x Installation

## Objective

You will install or confirm OpenSSL 3.x on your platform, print full build details, locate the configuration directory, check provider availability, and install development headers for the C labs. You will then record the version-dependent syntax differences that affect later labs.

## Difficulty

Beginner. You only need a shell and basic package-manager knowledge.

## Learning Outcomes

After completing this lab you will be able to:

- Install OpenSSL 3.x using the appropriate package manager.
- Interpret `openssl version -a` output.
- Locate `openssl.cnf` with `openssl version -d`.
- Confirm that development headers and `pkg-config` metadata are present.
- Identify the most important command-syntax differences between OpenSSL 1.1.1 and 3.x.
- Decide whether to use the legacy or FIPS provider for a given task; see [[OpenSSL-Engine-and-Providers]].

## Prerequisites

- Basic shell usage.
- Administrator or `sudo` access if installation is needed.
- [[OpenSSL-Architecture]] for the layer model.

## Required Software

| Item | Purpose | Assumed version |
|---|---|---|
| Package manager | Install OpenSSL | apt, dnf, brew, or similar |
| OpenSSL CLI | Verify installation | 3.x |
| `pkg-config` | Verify development metadata | 0.29+ |

## Environment Setup

Create a work directory and check what is already installed:

```bash
mkdir -p ~/crypto-labs/openssl/install
cd ~/crypto-labs/openssl/install
openssl version -a
```

If the command is not found or reports a 1.x version, use one of the installation commands below.

## Initial State

Either an existing OpenSSL installation or a clean system. All commands in this lab are local; no keys, certificates, or network services are created.

## Step-by-Step Procedure

1. Check the current version with `openssl version -a`.
2. Install or upgrade OpenSSL with the package manager for your platform.
3. Install development headers and `pkg-config`.
4. Re-check the version and locate the configuration directory.
5. List providers and confirm the default provider is active.
6. Confirm `pkg-config` can find OpenSSL.
7. Record any version-specific differences in your notes before continuing.

## Commands and Code

Debian and Ubuntu:

```bash
sudo apt update
sudo apt install -y openssl libssl-dev pkg-config
openssl version -a
```

`apt update` refreshes package indexes. `apt install` installs the CLI, the development headers and static metadata in `libssl-dev`, and `pkg-config`.

Fedora, RHEL, Rocky, and AlmaLinux:

```bash
sudo dnf install -y openssl openssl-devel pkgconf-pkg-config
openssl version -a
```

Arch Linux:

```bash
sudo pacman -S openssl pkgconf
openssl version -a
```

macOS with Homebrew:

```bash
brew install openssl@3 pkg-config
brew --prefix openssl@3
```

Homebrew does not replace the system OpenSSL because macOS ships its own LibreSSL-based library. Add the Homebrew binary directory to `PATH` if you want that version by default.

Windows: use the official binaries or a package manager such as Chocolatey or Scoop, then check the path with:

```powershell
where.exe openssl
openssl version -a
```

Building from source is possible but rarely necessary:

```bash
./Configure --prefix=$HOME/openssl-3 no-shared
make -j$(nproc)
make install
```

The `--prefix` keeps the installation under your home directory. `no-shared` builds static libraries, avoiding runtime library path problems. This path is only for learners who need a specific build; the package-manager version is preferred.

Inspect the result:

```bash
openssl version -a
openssl version -d
openssl list -providers
pkg-config --modversion openssl
pkg-config --cflags --libs openssl
```

The `pkg-config` output prints include and link flags used in the C labs. If it prints nothing, the development package is missing or `PKG_CONFIG_PATH` is wrong.

## Expected Output

Illustrative output from a Debian system:

```text
OpenSSL 3.0.13 30 Jan 2024 (Library: OpenSSL 3.0.13 30 Jan 2024)
built on: Tue Jan 30 2024
platform: debian-amd64
OPENSSLDIR: "/usr/lib/ssl"
3.0.13
-I/usr/include -lssl -lcrypto
```

The version, date, platform, and directory vary. The important facts are the major version 3, a readable `OPENSSLDIR`, and non-empty `pkg-config` output.

## Technical Explanation

`openssl version -a` prints more than a version. It includes the build date, platform, compiler options, the `OPENSSLDIR` used for configuration, the modules directory, and enabled features. This is the first diagnostic to collect whenever behaviour differs between machines.

Version differences that affect this module include:

- OpenSSL 3.0 introduced providers and deprecated engines; `-engine` options are deprecated.
- The `genrsa` command is deprecated in favour of `genpkey`; see [[OpenSSL-RSA-Key-Generation]].
- `openssl enc -S` changed behaviour in 3.0: an explicit salt is no longer prepended to the ciphertext; see [[OpenSSL-Symmetric-Encryption]].
- The default digest for `openssl enc` key derivation changed from MD5 to SHA-256 in 1.1.0.
- The `openssl mac` command and EVP_MAC interface are the modern way to compute HMAC; `dgst -mac HMAC` also works; see [[OpenSSL-HMAC]].
- `openssl enc` does not support GCM or CCM in any 3.x release; see [[OpenSSL-Symmetric-Encryption]].

The configuration directory contains `openssl.cnf`, which controls default provider loading and various command defaults. Editing it globally is risky; for labs, use per-command `-provider` and `-config` options instead.

### Recording your environment

Write the output of `openssl version -a` into your lab notebook before doing anything else. The build string includes the platform, compiler options, and enabled features, all of which affect which algorithms and commands are present. A command that works on Ubuntu may fail on a minimal Alpine image built with fewer algorithms, and a Homebrew build on macOS uses a different `OPENSSLDIR` than the system library.

Keep headers and libraries from one installation. A C program compiled with OpenSSL 3.0 headers but linked against a 1.1.1 library can fail at link time or, worse, misbehave at runtime because structure layouts changed between those releases. `pkg-config` solves this when it is available: `pkg-config --cflags --libs openssl` returns paths and libraries from the same package. On macOS with Homebrew, set `PKG_CONFIG_PATH` to the Homebrew pkgconfig directory so both the compiler and linker use that build.

Two more checks are worth making part of your routine. First, run `openssl list -providers` and note which providers are active, because a command using a legacy or FIPS algorithm depends on them. Second, confirm that the `openssl` on your `PATH` is the one you think it is with `which openssl` or `where.exe openssl`. Systems with both a distribution build and a locally compiled build often surprise people this way.

For longer lab series, pin the version in your notes. When you upgrade, rerun the smoke checks in this lab before trusting any copied command. Most confusing errors in later labs come from version drift rather than from cryptography.

### A note on container images

Minimal container images often ship only the OpenSSL CLI and omit development packages, `pkg-config`, and configuration files. A command may work while C compilation fails, or `openssl list -providers` may report fewer providers than on a full distribution. Install the development package inside the image if you plan to compile the C labs, and confirm that `openssl.cnf` is present at the directory reported by `openssl version -d`.

Containers also share the host kernel entropy source, which is normally fine. If a container is started with restricted device access, random generation can fail or block. Treat a random-generation failure as an environment problem to fix, not a condition to work around by seeding with a fixed value.

## Mathematical Explanation

Version numbers do not affect the mathematics. They affect which algorithms are available and which defaults are applied. For example, a key generated with `genrsa` in 1.1.1 uses PKCS#1 PEM format by default, while `genpkey` produces PKCS#8. Both encode the same RSA key, but tools may expect one form; see [[OpenSSL-Key-Conversion]].

## Security Analysis

Running an old OpenSSL version is a real risk. OpenSSL 1.1.1 reached end of life in September 2023, and 1.0.2 is long unsupported. Unsupported versions do not receive security fixes. Use a supported 3.x release for all labs and production work.

Another risk is mixing multiple OpenSSL installations. A C program compiled against headers from one version but linked to a library from another can fail subtly. Use `pkg-config` consistently so headers and libraries come from the same installation. On macOS, be explicit about which OpenSSL you are using.

Do not download OpenSSL binaries from untrusted sites. Prefer the operating-system package manager or the official project release pages.

## Verification

Confirm the following before starting other labs:

1. `openssl version -a` reports 3.x.
2. `openssl list -providers` shows an active default provider.
3. `pkg-config --modversion openssl` returns the same major version.
4. A basic digest works:

```bash
printf 'installation check' | openssl dgst -sha256
```

5. A basic random command works:

```bash
openssl rand -hex 16
```

Record the exact version and platform in your lab notes so that later output can be interpreted correctly.

## Common Errors

- Installing only the CLI package and then failing to compile C code because headers are missing. Install `libssl-dev` or `openssl-devel`.
- On macOS, using the system `openssl` while compiling against Homebrew headers. Check `which openssl` and `pkg-config --modversion openssl` together.
- Assuming a package-manager update changes the `openssl` on `PATH`. Check the path after installation.
- Using a 1.1.1 tutorial with 3.x commands and misreading the resulting deprecation warnings.

## Troubleshooting

If `pkg-config` finds nothing on macOS with Homebrew, set the path explicitly:

```bash
export PKG_CONFIG_PATH="$(brew --prefix openssl@3)/lib/pkgconfig:$PKG_CONFIG_PATH"
```

If a command reports an unknown algorithm, confirm the version and provider list. Some algorithms moved to the legacy provider in 3.x.

## Cleanup

No keys or files were created. Remove nothing beyond temporary notes if you made any.

## Knowledge Check

1. Which command prints the full build description?
2. What is `OPENSSLDIR` used for?
3. Name two syntax differences between OpenSSL 1.1.1 and 3.x.
4. Why should you avoid replacing the system OpenSSL on a shared machine?
5. Why must headers and libraries come from the same installation when compiling C code?

## References

- [OpenSSL downloads and official source](https://www.openssl.org/source/) — OpenSSL Project, current. Accessed 2026-11-24.
- [openssl-version command manual page](https://docs.openssl.org/3.0/man1/openssl-version/) — OpenSSL Project, 3.0. Accessed 2026-11-24.
- [OpenSSL 3.0 migration guide](https://docs.openssl.org/3.0/man7/migration_guide/) — OpenSSL Project, 3.0. Accessed 2026-11-24.
- [pkg-config documentation](https://www.freedesktop.org/wiki/Software/pkg-config/) — freedesktop.org, current. Accessed 2026-11-24.
- [OpenSSL policy versions and support status](https://www.openssl.org/policies/releasestrat.html) — OpenSSL Project, current. Accessed 2026-11-24.
