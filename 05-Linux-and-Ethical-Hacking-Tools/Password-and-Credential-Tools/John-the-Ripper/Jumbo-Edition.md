---
title: John the Ripper Jumbo Edition
aliases:
  - Jumbo John
  - bleeding-jumbo
tags:
  - john-the-ripper
  - password-cracking
  - builds
  - installation
type: tool
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# John the Ripper Jumbo Edition

> [!info]+ Key idea
>
> Jumbo is the community-enhanced build of John the Ripper. It adds hundreds of hash formats, converter utilities, and extra modes while keeping the core command line and configuration model of the original tool.

## Introduction

The free John the Ripper project is distributed in two main flavours. The core build focuses on the classic Unix crypt formats and a small set of additional types. The Jumbo build, developed in the community branch commonly called bleeding-jumbo, adds a much larger collection of formats and features. Security distributions such as Kali Linux normally ship a Jumbo-enabled package, which is why this series uses it as the textbook baseline.

Understanding which edition is installed matters. A command that works in Jumbo may fail in core, a format name may be absent, and a converter utility may not exist. This note explains what Jumbo adds, how it is installed and built, and what risks come with a fast-moving community branch.

> [!warning+] Authorized lab only
>
> Installation and testing are performed in a local VM or container. Do not use Jumbo features against systems for which the reader lacks explicit authorization.

## Fundamentals and history

Openwall maintains the original John the Ripper and a commercial Pro edition. Alongside these, a group of community contributors maintains an enhanced branch. The enhancements were originally gathered as patches because the core project deliberately kept a conservative scope. Over time the community branch became the practical standard for anyone doing password auditing with the free tool.

The name Jumbo refers to the enlarged feature set. The branch name bleeding-jumbo reflects its development nature: it receives new formats and changes more frequently than a stable release. This is useful because new application hash schemes appear regularly, but it means a reader should verify capabilities on the installed build rather than assume them from documentation.

The textbook baseline for this domain is John the Ripper 1.9.0 with Jumbo features. Older official pages describe 1.8.x behaviour, and the development branch continues to evolve. Every command in these notes should be checked with `john --help` and `john --list=formats` on the actual system.

## What Jumbo adds

The most visible addition is format coverage. Jumbo supports Windows LM and NTLM, NetNTLMv2, WPA handshakes, many application hash constructions, encrypted archives and documents, and raw hash families. It also provides dynamic formats for composed recipes, described in [[Custom-Formats]].

The second addition is converter utilities. Programs such as `zip2john`, `rar2john`, `7z2john`, `pdf2john`, and `ssh2john` extract verifier material from files into a hash line John can read. These are installed alongside the main binary in Jumbo packages. Without them, many file-based formats are inaccessible.

The third addition is extra modes and tuning. Mask mode, Markov-based candidate ordering, and additional rule commands from hashcat compatibility are Jumbo features. The core build concentrates on wordlist, single crack, incremental, and external modes.

The fourth addition is build-time parallelism through OpenMP and a wider set of runtime options for nodes and workers. These are documented in [[Performance-John]].

| Area | Core build | Jumbo build |
|---|---|---|
| Hash formats | Classic Unix types and a few others | Hundreds of formats plus dynamic recipes |
| Converters | Generally absent | Bundled `*2john` utilities |
| Modes | Wordlist, single, incremental, external | Adds mask, Markov, and extra rules |
| Parallelism | Varies by build | OpenMP, fork, and node options |
| Update cadence | Conservative releases | Active community development |

## Installation from packages

The simplest route on Ubuntu or Kali is the distribution package.

```bash
sudo apt update
sudo apt install john
john --version
john --list=formats | head -20
```

The first command refreshes metadata, the second installs the package, and the third prints the version. The fourth lists a slice of supported formats; if the list is long, the build is Jumbo-enabled. Root privileges are needed only for installation.

Locate the converter utilities after installation.

```bash
command -v zip2john
command -v ssh2john
ls /usr/sbin | grep '2john'
```

The `command -v` queries report whether each utility is on the path. Some packages install converters under `/usr/sbin`, which may not be on a normal user's path. This is a common reason a converter appears to be missing.

## Building from source

Building from source is appropriate when a newer format is needed or when the package is too old. The general pattern is to clone the official repository, read the `INSTALL` document, and run the supplied configuration and build steps.

```bash
git clone https://github.com/openwall/john.git
cd john/src
./configure
make -j"$(nproc)"
```

The clone fetches the source, `cd` enters the build directory, `configure` detects the environment, and `make` compiles using all available cores. The exact configure options and make targets change between releases, so the repository documentation is authoritative. Do not rely on remembered flags from older tutorials.

After building, run the binaries from the `run/` directory.

```bash
cd ../run
./john --list=build-info
./john --test=1
```

The build information command reports compilation options, including OpenMP support. The benchmark confirms that the compiled hash algorithms work and gives a hardware baseline. If a format is missing, the build configuration did not include it.

## Configuration differences

Jumbo reads the same basic configuration format as core John but ships a much larger `john.conf`. It includes dynamic format recipes, hashcat-compatible rule extensions, incremental definitions, mask placeholders, and user classes. A local override file is the recommended place for customisations.

Because the configuration file is larger, finding a section is easier with a text search.

```bash
grep -n '^\[' "$(command -v john | xargs dirname)/../etc/john.conf" | head -40
```

The exact path varies, so treat this as a diagnostic pattern rather than a fixed command. The goal is to locate the installed configuration and list its sections before editing.

Package upgrades can replace the configuration file. Keeping custom rules in `john.local.conf` avoids losing work. This practice was introduced in [[Custom-Formats]] and applies equally to mask definitions and incremental modes.

## Practical lab exercise

The exercise verifies a Jumbo installation without touching any external system.

```bash
mkdir -p ~/jtr-lab/jumbo
cd ~/jtr-lab/jumbo
john --list=build-info | head -30
john --list=formats | wc -l
john --test=1 --format=sha512crypt
```

The first command reports build details. The second counts supported formats, which is a quick indicator of a Jumbo build. The third benchmarks one format and confirms it is compiled in.

Next verify a converter.

```bash
command -v zip2john || echo 'converter not on path'
```

If the converter is present, create a small protected archive with a dummy password and convert it, then feed the result to John. This is a safe local exercise and demonstrates the conversion workflow. If it is absent, check `/usr/sbin` or install the Jumbo package.

Record the version, build options, format count, and converter availability in the lab notes. These details make the exercise reproducible.

## Flow diagram

```mermaid
flowchart TD
    A["Choose installation route"] --> B["Package install"]
    A --> C["Source build"]
    B --> D["Verify version"]
    C --> D
    D --> E["List formats"]
    E --> F["Test benchmark"]
    F --> G["Locate converters"]
    G --> H["Ready for lab exercises"]
```

The flow emphasizes verification. An unverified installation is a common source of confusing failures later.

## Security analysis

Using a community development branch has trade-offs. New formats arrive quickly, which is valuable, but changes can introduce regressions. A lab should pin the version and record it, so a result can be reproduced after an upgrade. If an audit is performed for a real client, the tool version and configuration checksums belong in the report.

Converters introduce another class of risk. They parse untrusted files, and a malformed archive could exploit a bug in the converter. In a lab, only convert files generated for the exercise. In professional work, process evidence in an isolated environment.

Detection of Jumbo usage is the same as for any John build: process command lines, credential store access, and compute load. The presence of converter utilities alongside a hash file is a stronger signal than the main binary alone, because conversion implies preparation.

Remediation is unchanged. Strong password hashing, salt, multi-factor authentication, and restricted access to credential stores reduce the value of any recovered hash.

## Advantages and limitations

The main advantage of Jumbo is breadth. It can handle formats that would otherwise require a different tool. The second advantage is integration: all modes, rules, and converters share one configuration and one pot file. The third is active development, which keeps pace with new application formats.

The limitations are a larger attack surface in the converters, more complex configuration, and version drift. A reader should resist the temptation to enable every feature. For learning, a small, verified set of formats and modes is better than a huge untested collection.

## Advanced usage

A lab can maintain two installations: a packaged Jumbo build for routine exercises and a source build pinned to a specific commit for reproducibility. Keep them in separate directories with separate configurations and pot files. This prevents a package upgrade from invalidating results.

Automation should begin with capability checks. A script can call `john --list=formats` and abort if a required format is absent, then call `john --test` and record the speed. This turns environment assumptions into explicit checks.

When building from source, record the compiler version and configure options. Performance can differ substantially between builds, and a report that omits this information is hard to interpret.

## Common errors

A format name is not recognized. The build may be core rather than Jumbo, or the name may differ. Check `john --list=formats`.

A converter command is not found. Check `/usr/sbin` and the package contents.

The source build fails at configure because a development header is missing. Install the required package and re-run according to the repository instructions.

Benchmarks differ from published figures. Hardware, compiler, and build options all matter, so compare only against a baseline measured on the same machine.

## Summary

Jumbo turns John into a broad password auditing platform by adding formats, converters, and modes. Install it from a trusted package or build it from the official repository, then verify version, formats, benchmarks, and converters before doing lab work. Keep custom configuration separate, record build details, and confine every exercise to authorized generated data.

## Verifying a fresh installation

A new installation should pass four checks before any lab work begins. Confirm the version, list the formats, run a short benchmark, and locate the converter utilities. Each check catches a different installation problem. A core build passes the version check but has a short format list. A broken compile fails the benchmark. A partial package lacks converters.

Record these results in the lab notes with the date. When a result changes unexpectedly months later, the record shows whether a package upgrade occurred. This matters because a format name or a default rule set may change between versions, invalidating a command that once worked.

## Build options and trade-offs

Building from source offers control but requires decisions. OpenMP support improves performance on many formats but adds thread overhead for others. Optional libraries enable additional formats but increase the dependency footprint. A minimal build is easier to audit and more portable; a maximal build covers more formats but takes longer to compile and verify.

For a learning environment, a standard package is usually best because it is tested by the distribution. Build from source only when a specific format is missing or when the exercise is about build configuration itself. If a source build is used, keep the configure command and the commit hash in the lab notes so the build can be reproduced.

## Automation and maintenance

Automation should begin with capability checks. A script can call `john --list=formats`, verify that the required name is present, call `john --test`, and record the speed before starting any exercise. This converts an environment assumption into an explicit gate.

Maintenance is mostly about configuration isolation. Keep custom rules, mask placeholders, and incremental definitions in a local override file so a package upgrade does not silently change behaviour. After an upgrade, run the same known-answer lab hash again and compare the result. A change in recovered count or speed is a signal to investigate.

## Comparison with other distributions

Security distributions differ in what they bundle. Some ship converters in a separate package, some place configuration under a different path, and some enable OpenMP by default. These differences are cosmetic at the level of concepts but operationally important when following a tutorial written for another distribution.

The safest approach is to verify paths with `command -v` and `find` rather than assuming them. The documented home directory in John's manual is a logical name, not a fixed path. Readers moving between Ubuntu and Kali should expect differences in where `john.conf` and `john.pot` live.

## Common mistakes

Assuming a format exists because another tutorial used it.

Running a converter from an untrusted archive file, which exposes the converter's parser to malformed input.

Editing the packaged configuration directly and losing changes after an upgrade.

Skipping the post-install benchmark and discovering a broken build during a timed exercise.

## Keeping a lab inventory

A Jumbo installation is easier to reason about when its contents are recorded. Maintain a short inventory file listing the version, build options, format count, configuration path, pot path, and converter paths. Update it after any package change. This small record turns a future error into a quick comparison rather than a long investigation.

The inventory also supports reproducibility. When a lab result is written up, the reader can quote the exact tool state instead of saying that John was used. Two runs that disagree can be explained by a version or configuration change visible in the inventory.

## Final check before a lab session

At the start of each exercise, spend a moment confirming that the version, format list, and configuration path match the inventory recorded earlier. This takes seconds and prevents a surprising amount of confusion. If anything differs, investigate before running a timed exercise, because a changed configuration can silently alter every candidate a run produces.

## Knowledge check

Explain why a core build might report fewer formats than a Jumbo build, and describe the command that confirms the difference on an installed system. Then list two capabilities that Jumbo adds beyond format coverage. Finally, explain why custom configuration belongs in a local override file rather than the packaged configuration.

Answer guidance: the core build intentionally supports a smaller set of schemes, and `john --list=formats` shows the installed list. Jumbo adds converter utilities, extra modes such as mask and Markov ordering, and hashcat-compatible rule commands. A local override survives package upgrades, which can replace the packaged file.

## References

- [John the Ripper password cracker, official overview](https://www.openwall.com/john/) - Openwall, current. Accessed 2026-11-25.
- [John the Ripper installation instructions](https://www.openwall.com/john/doc/INSTALL.shtml) - Openwall, current. Accessed 2026-11-25.
- [openwall/john source repository](https://github.com/openwall/john) - Openwall, current. Accessed 2026-11-25.
- [John the Ripper command line options](https://www.openwall.com/john/doc/OPTIONS.shtml) - Openwall, current. Accessed 2026-11-25.
- [Kali Linux documentation](https://www.kali.org/docs/) - Offensive Security, current. Accessed 2026-11-25.
- [NIST SP 800-63B, Digital Identity Guidelines](https://pages.nist.gov/800-63-3/sp800-63b.html) - NIST, current. Accessed 2026-11-25.
