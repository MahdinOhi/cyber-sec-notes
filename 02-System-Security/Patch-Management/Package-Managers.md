---
title: Package Managers
aliases:
  - How Package Managers Work
  - Package Repositories and Signatures
  - Dependency Resolution
tags:
  - system-security
  - patch-management
  - package-managers
  - linux
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Package Managers

> [!info]+ Key idea
>
> A package manager automates installing, upgrading, and removing software by tracking versions in a database, fetching packages from repositories, verifying digital signatures, and solving dependency relationships so the system stays consistent.

## The problem package managers solve

Before package managers, installing software meant finding the right archive, compiling it, manually satisfying its dependencies, and keeping track of what was installed. Upgrading was worse. Package managers replaced this with a central system that knows what is installed, where updates come from, and what each package needs.

For patch management, the package manager is the primary mechanism on Linux. It is also the source of the inventory data and the tool that enforces consistency. Understanding how it works makes the commands in [[Linux-APT]] and [[Linux-DNF]] much easier to reason about.

## Architecture: two layers

Most Linux package systems have two layers.

- A low-level tool that installs, removes, and queries individual package files and maintains the local database. On Debian-family systems this is `dpkg`; on RHEL-family systems it is `rpm`.
- A high-level tool that handles repositories, metadata, dependency resolution, and transactions. On Debian-family systems this is `apt`; on RHEL-family systems it is `dnf` (and historically `yum`).

```mermaid
flowchart TD
    U["Administrator runs apt or dnf"] --> H["High-level tool: metadata, repositories, solver"]
    H --> M["Download signed repository metadata and packages"]
    M --> L["Low-level tool: dpkg or rpm installs files"]
    L --> DB["Local package database records installed versions"]
    H --> T["Transaction: plan all changes, then apply"]
```

The diagram shows the flow from an administrator command through the high-level tool, the repositories, the low-level installer, and the local database. The transaction box is important: the high-level tool plans the whole set of changes before applying any of them.

## The local package database

Every installed package is recorded in a local database. `dpkg` stores its information under `/var/lib/dpkg`, and `rpm` uses `/var/lib/rpm`. This database is what `dpkg -l`, `rpm -q`, and their variants query.

The database records:

- Package name, version, and architecture.
- Installed files and their checksums.
- Dependencies and provides relationships.
- Configuration file status.

Patch management relies on this database for discovery and verification. A query such as `rpm -q libwebcore` or `dpkg -l libwebcore` is reading this local record, not contacting the internet.

## Repositories and metadata

Packages are distributed through repositories, which are collections of packages plus metadata describing them. The metadata includes package names, versions, dependencies, checksums, and signatures.

Before installing anything, the high-level tool refreshes its local copy of the metadata:

```bash
# Ubuntu: refresh package metadata (illustrative)
sudo apt update
# Hit:1 http://archive.ubuntu.com/ubuntu noble InRelease
# Get:2 http://security.ubuntu.com/ubuntu noble-security InRelease
# Reading package lists... Done

# RHEL family: refresh metadata cache (illustrative)
sudo dnf makecache
# Metadata cache created.
```

`apt update` downloads index files; it does not install packages. `dnf makecache` does the equivalent for DNF. Running them regularly ensures the tool knows about the newest security fixes.

> [!important]+ Update is not upgrade
>
> `apt update` refreshes metadata; `apt upgrade` installs newer packages. Confusing them is a classic beginner mistake. Running `upgrade` without a recent `update` may install an outdated version.

Repositories are configured in files: `/etc/apt/sources.list` and `/etc/apt/sources.list.d/` on Debian-family systems, and `/etc/yum.repos.d/` on RHEL-family systems. Each entry names a location and, usually, a signing key.

## Digital signatures and trust

Package managers verify the authenticity of metadata and packages using digital signatures (cryptographic proofs that data came from a trusted key and was not altered). On Debian-family systems, repository metadata is signed with GPG keys; on RHEL-family systems, packages and metadata are signed with RPM GPG keys.

This matters for security. A compromised repository or a man-in-the-middle network attacker could otherwise serve a fake package containing malware. Signature verification breaks that attack: the package manager refuses data it cannot verify.

```bash
# Ubuntu: show configured repositories and their options (illustrative)
apt-cache policy
# 500 http://archive.ubuntu.com/ubuntu noble/main amd64 Packages
# 500 http://security.ubuntu.com/ubuntu noble-security/main amd64 Packages

# RHEL family: list repositories and signature setting (illustrative)
dnf repolist --verbose | grep -i gpg
# repo gpgcheck: 1
```

`gpgcheck: 1` means signature checking is enabled for that repository. Disabling it (`gpgcheck=0`) removes an important protection and should never be done to work around a problem without understanding the cause.

> [!warning]+ Never add untrusted repositories or disable signature checks
>
> A third-party repository is a supply-chain trust decision. Only add repositories you trust, keep signature checking enabled, and understand that software from such a repository is outside your distribution's security process.

Older Ubuntu guidance used `apt-key add` to add keys, a deprecated practice that gave added keys global trust. Modern practice stores keys as separate files with a `signed-by` option in the repository definition, limiting each key to a specific repository.

## Dependency resolution

Packages declare relationships:

- Depends: another package must be installed.
- Recommends / Suggests: optional but useful (Debian family).
- Conflicts / Breaks: the package cannot coexist with another.
- Provides: the package offers a capability that another package can depend on.

When you ask to install or upgrade a package, the high-level tool builds a plan that satisfies all relationships. Modern tools use a SAT solver (an algorithm from Boolean satisfiability) to find a consistent set of packages. This is why a single upgrade can touch many packages, and why a conflict can block an installation.

```bash
# Ubuntu: preview a transaction without applying it (illustrative)
sudo apt install --simulate nginx
# NOTE: This is only a simulation.
# The following additional packages will be installed:
#   nginx-common
# 0 upgraded, 2 newly installed, 0 to remove and 3 not upgraded.
```

The preview shows that installing `nginx` also requires `nginx-common`. In an emergency, reading this output prevents surprises such as a package being removed.

```bash
# RHEL family: show the full plan for an update (illustrative)
dnf upgrade --assumeno
# Dependencies resolved.
# Transaction Summary:
# Upgrade  3 Packages
```

`--assumeno` tells DNF to compute the transaction but not perform it.

## Transactions and consistency

A transaction is the complete set of changes the package manager will apply together. The goal is atomicity: either the whole transaction succeeds or the system is left in a consistent state. If a download fails or a script errors, the package manager tries to roll back.

DNF records transactions and can list or undo them:

```bash
# Illustrative
dnf history list
# ID | Command line | Date and time | Action(s) | Altered
# 42 | upgrade --security | 2026-11-23 | Upgrade | 3
```

APT does not have an equivalent high-level undo command, which is why snapshots and version-specific installs are more important for rollback on Debian-family systems ([[Patch-Rollback]]).

## Locking and concurrency

Package managers use lock files to prevent two operations from running at once, because simultaneous writes could corrupt the database.

```text
/var/lib/dpkg/lock-frontend   (APT / dpkg)
/var/lib/dnf/                 (DNF uses a lock at runtime)
```

A common error is:

```text
E: Could not get lock /var/lib/dpkg/lock-frontend. It is held by process 1234
```

The correct response is to wait or identify the running process with `ps`, not to delete the lock file. Deleting a lock while an operation is genuinely running can corrupt the database. Only remove a stale lock after confirming no package process is active, and as a last resort.

## Security analysis

The package manager is itself a high-value target. If an attacker can modify repository configuration, add a malicious repository, alter the local database, or exploit a vulnerable package script, they can install persistent code with administrator privileges.

Defensive practices include:

- Keep signature checking enabled and prefer official repositories.
- Restrict write access to repository configuration and the package database.
- Monitor for changes to `/etc/apt/sources.list.d/` and `/etc/yum.repos.d/`.
- Apply updates promptly so a vulnerable package is not left installed.
- Be cautious with automatic updates on critical systems, because they bypass human review.

## Comparing the two families side by side

The Debian and RHEL families solve the same problem with different names and slightly different behaviours. Recognising the equivalents makes it easier to move between them.

| Concept | Debian / Ubuntu | RHEL / Rocky / Fedora |
|---|---|---|
| Package format | `.deb` | `.rpm` |
| Low-level tool | `dpkg` | `rpm` |
| High-level tool | `apt` (older `apt-get`) | `dnf` (older `yum`) |
| Metadata refresh | `apt update` | `dnf makecache` |
| List updates | `apt list --upgradable` | `dnf check-update` |
| Upgrade | `apt upgrade`, `apt full-upgrade` | `dnf upgrade`, `dnf upgrade --security` |
| Query installed version | `dpkg -l`, `dpkg -s` | `rpm -q`, `rpm -qi` |
| Verify files | `dpkg -V` (and `debsums`) | `rpm -V`, `rpm -Va` |
| Security advisory | `apt-cache policy`, USN | `dnf updateinfo`, RHSA |
| Transaction undo | No direct equivalent | `dnf history undo` |
| Automatic updates | `unattended-upgrades` | `dnf-automatic` |
| Repository config | `/etc/apt/sources.list.d/` | `/etc/yum.repos.d/` |

The transaction-history difference is worth remembering: DNF can undo a transaction, while APT relies more on snapshots and installing a specific older version. That shapes rollback planning on each platform ([[Patch-Rollback]]).

## Package signing in practice

Signature verification happens at two levels. Repository metadata is signed so the client can trust the list of available packages, and individual packages are signed so the client can trust the file it downloads. The public keys used for verification are stored locally.

```bash
# Debian/Ubuntu: list trusted repository keys (illustrative)
gpg --list-keys --keyring /etc/apt/trusted.gpg.d/example.gpg

# RHEL family: list imported RPM keys (illustrative)
rpm -qa gpg-pubkey*
# gpg-pubkey-5a03b4f1-6f2c3d4e
```

An outdated or missing key produces errors such as `NO_PUBKEY` on APT or `NOKEY` on RPM. The correct fix is to obtain the vendor's key through a trusted channel and verify its fingerprint. Deleting the key, disabling `gpgcheck`, or adding `trusted=yes` to a repository line makes the error disappear while removing the protection. Treat any advice to do so with suspicion unless you fully understand the trust implications.

## Summary

Package managers combine a low-level installer (dpkg or rpm) with a high-level tool (apt or dnf) that manages repositories, verifies signatures, resolves dependencies with a solver, and applies changes as transactions. The local database is the source of truth for installed versions and the basis of inventory and verification. Understanding metadata refresh, signatures, dependency planning, transactions, and locking explains both the power of package managers and the errors administrators encounter.

## References

- [Debian GNU/Linux FAQ: Package management](https://www.debian.org/doc/manuals/debian-faq/) — Debian Project, current. Accessed 2026-11-23.
- [APT User's Guide](https://www.debian.org/doc/manuals/apt-guide/) — Debian Project, current. Accessed 2026-11-23.
- [Red Hat Enterprise Linux 9: Managing software with the DNF tool](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/9/html/managing_software_with_the_dnf_tool/) — Red Hat, current. Accessed 2026-11-23.
- [RPM man page](https://man7.org/linux/man-pages/man8/rpm.8.html) — Linux man-pages project, current. Accessed 2026-11-23.
- [dpkg man page](https://man7.org/linux/man-pages/man1/dpkg.1.html) — Linux man-pages project, current. Accessed 2026-11-23.
