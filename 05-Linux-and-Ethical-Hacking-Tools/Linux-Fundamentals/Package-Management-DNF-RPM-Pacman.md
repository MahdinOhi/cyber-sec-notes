---
title: Package Management with DNF, RPM, and Pacman
aliases:
  - dnf command
  - yum command
  - rpm command
  - pacman command
tags:
  - linux
  - command-reference
  - package-management
  - redhat
  - arch
type: command-reference
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Package Management with DNF, RPM, and Pacman

> [!info]+ Key idea
>
> `dnf` is the package manager on modern Red Hat family systems, `yum` is its older predecessor, `rpm` is the low-level tool that installs individual package files, and `pacman` is the package manager on Arch Linux. They solve the same problem as APT but use different formats and databases.

The Red Hat family includes RHEL, Rocky Linux, AlmaLinux, Fedora, and CentOS Stream. It uses RPM (RPM Package Manager) files and a dependency-resolving front end: `yum` on older releases and `dnf` on newer ones. DNF is the default on RHEL 8 and later and on Fedora; yum remains available as a compatibility command on many systems. Arch Linux and its derivatives use `pacman` with `.pkg.tar.zst` packages and a different repository model.

The same layering idea from [[Package-Management-APT]] applies. `rpm` and `pacman` at the low level can install local package files, while `dnf` and `yum` add repository access and automatic dependency resolution. Understanding which layer you are using prevents the common mistake of installing a local RPM and then being surprised that its dependencies are missing.

```mermaid
flowchart TD
    REPO["Repositories"] --> DNF["dnf or yum - resolve dependencies"]
    LOCAL["Local package file"] --> RPM["rpm - install file"]
    DNF --> RPMDB["RPM database"]
    RPM --> RPMDB
    ARCHREPO["Arch repositories"] --> PACMAN["pacman - resolve and install"]
    PACMAN --> PACDB["Pacman database"]
```

The diagram shows two separate ecosystems: the RPM family with a shared database, and Arch with its own database.

---

## dnf

Purpose. `dnf` (Dandified YUM) is the modern package manager for Red Hat family distributions. It resolves dependencies, manages repositories, verifies package signatures, and maintains the RPM database. It replaced yum because of better performance, a cleaner plugin API, and improved dependency resolution.

Syntax.

```text
dnf [OPTION]... COMMAND [PACKAGE]...
```

Important commands.

- `check-update`: check for available updates.
- `update` or `upgrade`: upgrade installed packages. `dnf upgrade` is the more commonly used form and may remove obsolete packages depending on configuration.
- `install PACKAGE...`: install packages and their dependencies. A local `.rpm` file path can be given.
- `remove PACKAGE...` or `erase`: remove packages.
- `reinstall PACKAGE...`: reinstall installed packages.
- `search PATTERN`: search package names and summaries.
- `info PACKAGE`: show detailed package information.
- `list installed` / `list available` / `list updates`: list packages in each state.
- `provides FILE` / `whatprovides FILE`: find which package supplies a file.
- `repoquery PACKAGE`: query package details in detail, provided by the dnf-plugins-core package.
- `groupinstall GROUP`: install a group of related packages, such as a development toolchain.
- `clean all`: remove cached metadata and packages.
- `makecache`: download and cache repository metadata.
- `history`: list transactions; `history undo ID` reverts one, and `history redo ID` repeats it.
- `autoremove`: remove packages that were installed as dependencies and are no longer needed.

Important options.

- `-y` / `--assumeyes`: answer yes to prompts.
- `--assumeno`: answer no, useful for dry analysis.
- `--setopt=OPTION=VALUE`: set a configuration option temporarily, for example `--setopt=install_weak_deps=False`.
- `-q` / `--quiet`: reduce output.
- `-v` / `--verbose`: increase detail.
- `--best`: select the best available package version even if it requires removing packages.
- `--nobest`: allow a slightly older version if it avoids removals.
- `--refresh`: refresh repository metadata before the operation.
- `--enablerepo=REPO` and `--disablerepo=REPO`: control which repositories are used.
- `-c CONFIG` / `--config`: use an alternative configuration file.
- `--downloadonly` (plugin): download packages without installing.

Arguments. One or more package names, group names, or file paths depending on the command.

Privileges. Root or `sudo` is required for commands that change packages. Queries work as ordinary users.

Expected output (illustrative). An install transaction looks like:

```text
Dependencies resolved.
================================================================================
 Package          Architecture    Version                 Repository        Size
================================================================================
Installing:
 nmap             x86_64          2:7.94-1.fc39          fedora           1.1 M
Installing dependencies:
 nmap-ncat        x86_64          2:7.94-1.fc39          fedora           220 k

Transaction Summary
================================================================================
Install  2 Packages

Total download size: 1.3 M
Installed size: 4.0 M
Is this ok [y/N]:
```

The transaction summary is the important part: it tells you exactly what will change.

Practical examples.

```bash
sudo dnf check-update
dnf search nmap
dnf info nmap
sudo dnf install nmap
sudo dnf install -y --setopt=install_weak_deps=False tcpdump
dnf provides /usr/bin/nmap
sudo dnf update
sudo dnf autoremove
sudo dnf history list
sudo dnf clean all
```

Snapshot a lab VM before a full update, especially on a system used for coursework, because major upgrades can change configurations.

Common errors.

- `No match for argument: x`: the package is not available in enabled repositories. Check with `dnf search` and review `/etc/yum.repos.d/`.
- `Error: GPG check FAILED`: the repository signing key is missing or mismatched. Import the correct vendor key; do not disable `gpgcheck` except in a controlled lab.
- `Error: Failed to download metadata for repo`: network or repository problem. Try `dnf clean all && dnf makecache`.
- `Curl error (6): Couldn't resolve host name`: DNS failure. Check resolver configuration.
- `Package is already installed`: nothing to do. Use `dnf reinstall` if you want a fresh copy.

Security implications. DNF verifies package signatures by default, which is a crucial supply-chain control. Adding a third-party repository or importing its key extends root-level trust to that vendor, so verify the source. Regular updates are a core patch-management practice; unpatched packages are a common attack vector. DNF history provides an audit trail of package transactions, which supports incident response. Attackers who gain root may add repositories or install tooling, so monitor `/etc/yum.repos.d/` and compare installed-package inventories against a baseline. Use only official repositories for this textbook's labs.

Verification. Confirm installation with `rpm -q PACKAGE` or `dnf list installed PACKAGE`. Check the version with `PACKAGE --version`. Review the transaction log with `dnf history info ID`. Verify repository configuration with `dnf repolist all`.

Related commands. `yum` for older systems. `rpm` for local files and low-level queries. `dnf-plugins-core` adds repoquery and download tools. `flatpak` and `snap` are separate application packaging systems. `needs-restarting` from yum-utils identifies processes needing restart after updates.

Implementation differences. `dnf` is available on RHEL 8+, Fedora, Rocky, AlmaLinux, and recent CentOS Stream. On RHEL 9, `yum` is a symlink to dnf. Older RHEL 7 systems use yum and do not have dnf by default. Some options such as `--setopt` and `history undo` depend on version and plugins. BusyBox and Debian-family systems do not include dnf.

---

## yum

Purpose. `yum` (Yellowdog Updater, Modified) is the older dependency-resolving package manager for Red Hat family systems. It has been replaced by dnf on modern releases but is still encountered on RHEL 7 and older derivatives. Understanding it matters for maintaining legacy lab systems and for reading older documentation.

Syntax.

```text
yum [OPTION]... COMMAND [PACKAGE]...
```

Important commands.

- `check-update`: list available updates.
- `update`: update installed packages.
- `install PACKAGE...`: install packages and dependencies.
- `remove PACKAGE...` / `erase`: remove packages.
- `reinstall PACKAGE...`: reinstall.
- `search PATTERN`: search packages.
- `info PACKAGE`: show package details.
- `list installed` / `list available`: list packages.
- `provides FILE`: find the package that supplies a file.
- `grouplist` and `groupinstall`: manage package groups.
- `clean all`: clear cached data.
- `makecache`: refresh metadata.
- `history [INFO|undo|redo]`: view or revert transactions.
- `localinstall FILE.rpm`: install a local RPM with dependency resolution.

Important options.

- `-y` / `--assumeyes`: assume yes.
- `-q` / `--quiet`: reduce output.
- `--enablerepo=REPO` and `--disablerepo=REPO`: control repositories.
- `--exclude=PACKAGE`: skip a package during an operation.
- `--setopt=OPTION=VALUE`: set configuration values on newer yum versions.
- `--nogpgcheck`: disable signature checking. Never use this except in an isolated lab where you understand the risk.

Arguments. Package names or file paths depending on the command.

Privileges. Root or `sudo` for changing operations; queries are unprivileged.

Expected output (illustrative). A yum install reports a transaction similar to dnf:

```text
Resolving Dependencies
--> Running transaction check
---> Package nmap.x86_64 2:7.70-1.el7 will be installed
--> Finished Dependency Resolution

Install       1 Package
Total download size: 1.4 M
Installed size: 4.1 M
Is this ok [y/d/N]:
```

Practical examples.

```bash
sudo yum check-update
yum search nmap
sudo yum install nmap
sudo yum localinstall ./tool-1.0.rpm
sudo yum update
sudo yum clean all
sudo yum history undo 12
```

Common errors.

- `Could not resolve host`: DNS or network problem.
- `Cannot retrieve metalink for repository`: repository metadata is unreachable; try `yum clean all` and check network settings.
- `No package x available`: the package is not in enabled repositories, or the system is too old for current repositories.
- `warning: rpmts_HdrFromFdno: Header V3 RSA/SHA256 Signature key ID ... NOKEY`: missing repository key. Import the correct key.
- Slow operations: yum is substantially slower than dnf, especially on large repositories.

Security implications. Legacy yum systems are often out of support, which is itself a significant security risk. If a lab requires yum, keep it isolated on a private network and avoid exposing it to the internet. Signature verification and trusted repositories matter as with dnf. Disabling GPG checks or adding untrusted repositories can lead to root compromise through a malicious package. Plan migration to a supported distribution where possible.

Verification. Confirm with `rpm -q PACKAGE` and `yum list installed PACKAGE`. Review `yum history` for transactions. Check enabled repositories with `yum repolist all`.

Related commands. `dnf` is the modern replacement. `rpm` for local packages. `yum-config-manager` from yum-utils for repository management. `package-cleanup` for orphaned packages. `needs-restarting` for post-update restarts.

Implementation differences. `yum` is specific to Red Hat family systems and is absent on Debian and Arch. On RHEL 8 and 9, `yum` is often a symlink to dnf and accepts dnf options. On RHEL 7 it is the Python-based yum with the options shown. BusyBox does not include it.

---

## rpm

Purpose. `rpm` is the low-level package manager for RPM-based distributions. It installs, queries, verifies, and removes individual `.rpm` packages and maintains the RPM database. Unlike dnf or yum, it does not fetch dependencies from repositories, so installing a package with unmet dependencies will fail unless the dependency is already present or supplied at the same time.

Syntax.

```text
rpm [OPTION]... [PACKAGE]...
```

Important options, grouped by operation.

Install and upgrade:

- `-i PACKAGE.rpm`: install a package.
- `-U PACKAGE.rpm`: upgrade an installed package or install it if absent.
- `-F PACKAGE.rpm`: upgrade only if an older version is installed.
- `--replacepkgs`: reinstall even if already installed.
- `--replacefiles`: overwrite files owned by other packages, which is risky.
- `--nodeps`: ignore dependency checks. This can break the system and should be avoided.
- `--force`: a broad override combining several force options. Avoid it in normal use.
- `--test`: check what would happen without installing.

Remove:

- `-e PACKAGE`: erase (remove) an installed package.
- `--nodeps` and `--noscripts`: skip dependency checks or maintainer scripts, both risky.

Query:

- `-q PACKAGE`: check whether a package is installed.
- `-qa`: query all installed packages.
- `-qi PACKAGE`: show package information.
- `-ql PACKAGE`: list the files in a package.
- `-qf FILE`: find which package owns a file.
- `-qc PACKAGE`: list configuration files.
- `-q --changelog PACKAGE`: show the change log.

Verify:

- `-V PACKAGE` / `--verify PACKAGE`: check installed files against package metadata, reporting changed size, permissions, owner, checksum, and other attributes.
- `-Va`: verify all packages, which is a useful integrity check but can be slow.
- `--checksig PACKAGE.rpm`: verify a package file's signature and digest before installing.

Other:

- `-K` / `--checksig`: signature checking.
- `--import KEYFILE`: import a public key into the RPM database.
- `-q --qf FORMAT`: custom output format, for example `'%{NAME} %{VERSION}\n'`.

Arguments. Package names or `.rpm` file paths depending on the operation.

Privileges. Root or `sudo` is required for install, upgrade, erase, and key import. Query and verify operations work as ordinary users.

Expected output (illustrative). A query returns the package name and version:

```text
nmap-7.94-1.fc39.x86_64
```

A verification report shows symbols for changed attributes, for example:

```text
S.5....T.  c /etc/nmap/config
```

Each position corresponds to an attribute such as size, digest, or modification time. A `c` marks a configuration file.

Practical examples.

```bash
rpm -q nmap
rpm -qa | head -20
rpm -qi nmap
rpm -ql nmap | head
rpm -qf /usr/bin/nmap
rpm -V openssh-server
sudo rpm -Uvh ./nmap-7.94-1.x86_64.rpm
sudo rpm --checksig ./tool.rpm
sudo rpm -e oldtool
```

Prefer dnf or yum to install local RPMs when possible, because they resolve dependencies automatically; use `dnf install ./file.rpm` rather than `rpm -i` for that reason.

Common errors.

- `error: Failed dependencies`: the package needs software that is not installed. Use dnf or yum to install it.
- `package x is already installed`: use `--replacepkgs` if reinstalling is intentional.
- `error: cannot open Packages database`: the RPM database is corrupt or locked. Investigate before attempting repair with `rpm --rebuilddb` in a lab.
- Files conflicting with another package: avoid `--replacefiles`; determine the correct package instead.
- `Header ... NOKEY`: the signing key is not imported. Import the vendor key and verify its fingerprint.

Security implications. rpm runs maintainer scripts with root privileges during installation, so a malicious RPM is equivalent to root compromise. Always verify signatures with `rpm --checksig` and prefer trusted repositories through dnf. The `--nodeps` and `--force` options bypass safety checks and can leave a system in an inconsistent, insecure state; avoid them outside tightly controlled lab exercises. `rpm -V` is a useful integrity check that can reveal tampered binaries, although configuration-file changes are expected and not necessarily malicious. Attackers may check installed RPMs to learn what tools and versions are present.

Verification. Confirm with `rpm -q PACKAGE` and `rpm -V PACKAGE`. Use `rpm -ql` to list installed files and `sha256sum` to compare suspicious files with known-good copies. Check signatures before installing with `rpm --checksig`.

Related commands. `dnf` and `yum` for repository-managed installation. `rpmbuild` for building packages from source. `rpm2cpio` to extract a package without installing. `rpm --rebuilddb` for database repair. `alien` converts between package formats with limitations.

Implementation differences. `rpm` is available across the Red Hat family and also on some other distributions such as openSUSE. Options such as `-i`, `-U`, `-e`, `-q`, and `-V` are stable across versions. Newer rpm versions support stronger digest algorithms and additional query formats. Debian-family systems use dpkg instead; Arch uses pacman. BusyBox does not include rpm.

---

## pacman

Purpose. `pacman` is the package manager for Arch Linux and derivatives such as Manjaro and EndeavourOS. It combines low-level package handling with repository-based dependency resolution in a single tool, and it uses `.pkg.tar.zst` archives. It is known for a rolling release model, where packages are updated continuously rather than in fixed distribution releases.

Syntax.

```text
pacman [OPTION]... OPERATION [PACKAGE]...
```

Important operations.

- `-S` / `--sync`: install packages from repositories, resolving dependencies.
- `-Syu`: synchronise (refresh) package lists and upgrade the system. This is the standard Arch update command and should be run regularly on a rolling release.
- `-Sy`: refresh package lists only.
- `-Su`: upgrade packages only.
- `-U` / `--upgrade`: install a local package file.
- `-R` / `--remove`: remove a package.
- `-Rs`: remove a package and its unused dependencies.
- `-Rns`: remove a package, its unused dependencies, and its configuration files.
- `-Q` / `--query`: query the local package database. `-Qi` shows information, `-Ql` lists files, and `-Qo FILE` finds which package owns a file.
- `-F` / `--files`: query file lists in the repository database, useful with `-F 'path'` after `pacman -Fy`.
- `-Ss` / `--search`: search repositories.
- `-Sc` / `--clean`: remove old cached packages. `-Scc` removes all cached packages.
- `-Scc` and `-Qdt` combinations help reclaim disk space, but review what they will remove.

Important options.

- `--noconfirm`: answer yes to prompts. Use with care.
- `--needed`: skip reinstalling packages that are already up to date.
- `--asdeps` and `--asexplicit`: mark a package as an explicit install or as a dependency, which affects `-Rs` cleanup.
- `-d` / `--nodeps`: skip dependency checks. Avoid unless you know exactly why.
- `-dd`: skip dependency checks more aggressively.
- `-f` / `--force`: override file conflicts, which is risky.
- `--overwrite=GLOB`: allow overwriting specific conflicting files, a safer targeted alternative to `--force`.
- `--ignore PACKAGE`: skip a package during upgrade.
- `-v` / `--verbose`: show more detail.
- `--print`: print what would be done without doing it, useful for previewing.

Arguments. Package names, file paths, or search terms depending on the operation.

Privileges. Root or `sudo` is required for sync, upgrade, remove, and local install operations. Queries work as ordinary users.

Expected output (illustrative). A sync operation looks like:

```text
resolving dependencies...
looking for conflicting packages...

Packages (2) nmap-7.94-1  nmap-ncat-7.94-1

Total Download Size:   1.31 MiB
Total Installed Size:  4.02 MiB

:: Proceed with installation? [Y/n]
```

Practical examples.

```bash
sudo pacman -Syu
sudo pacman -S nmap
sudo pacman -S --needed base-devel
sudo pacman -Q nmap
sudo pacman -Qo /usr/bin/nmap
sudo pacman -U ./tool-1.0-1-any.pkg.tar.zst
sudo pacman -Rs oldtool
pacman -Ss wireshark
sudo pacman -Sc
```

On a rolling release, `pacman -Syu` should be run regularly, but read the Arch news first because some updates require manual intervention.

Common errors.

- `error: target not found`: the package name is wrong or the package is in the AUR rather than official repositories. Use `pacman -Ss` to search.
- `error: failed to synchronize all databases`: network or mirror problem. Refresh mirrors with `pacman-mirrors` on derivatives or edit `/etc/pacman.d/mirrorlist`.
- `error: could not open file ... No such file or directory`: the local package path is wrong.
- `warning: ... requires ...` after an update: an optional dependency. Decide whether you need it.
- A partially upgraded system after interruption: on Arch this can break dependencies. Avoid interrupting `-Syu`, and consult the Arch wiki before forcing repairs.

Security implications. Arch's rolling model means frequent updates and a need to follow distribution news, which is part of responsible maintenance. Packages are signed and verified by default; disabling signature checking defeats that protection. The Arch User Repository (AUR) contains user-submitted build scripts that are not officially audited, so they require careful review before use and are outside the scope of this textbook's official-repository rule. `pacman -Qo` is useful for identifying which package owns a suspicious binary during an integrity check. Attackers may add repositories or install AUR packages to establish persistence, so monitor pacman configuration.

Verification. Confirm with `pacman -Q PACKAGE` and `pacman -Ql PACKAGE`. Check file ownership with `pacman -Qo FILE`. Review the package database with `pacman -Qi`. Verify a local package with `pacman -U --print` before installing and check its source.

Related commands. `pacman-key` manages signing keys. `makepkg` builds packages from PKGBUILD files. `yay` and `paru` are AUR helpers, not official tools. `paccache` cleans cached packages. `pacman-mirrors` on Manjaro manages mirror lists. `checkupdates` reports available updates without upgrading.

Implementation differences. `pacman` is specific to Arch Linux and derivatives; it does not exist on Debian or Red Hat systems. Operation flags such as `-S`, `-Q`, `-R`, and `-U` are stable across versions, but options like `--overwrite` and `--print` depend on version. BusyBox does not include pacman. The package format changed from `.pkg.tar.xz` to `.pkg.tar.zst` in newer Arch releases, so older documentation may show the previous extension.

---

## Cross-cutting notes for this group

Choose the right tool by family. Debian and Ubuntu use apt, apt-get, apt-cache, and dpkg. Red Hat, Fedora, Rocky, AlmaLinux, and CentOS Stream use dnf or yum with rpm underneath. Arch uses pacman. Do not mix tools across families; an RPM cannot be installed with dpkg and a .deb cannot be installed with rpm or pacman directly.

Layering. Repository-aware tools resolve dependencies; low-level tools install single files. Prefer the repository-aware tool even for local package files where it supports them, such as `dnf install ./file.rpm`.

Signature verification. All three ecosystems sign packages and repository metadata. Keep verification enabled and import keys only from trusted sources. A malicious package runs with root privileges during installation.

Authorized-lab framing. Install only from official repositories on systems you own or administer. Snapshot VMs before major upgrades, especially rolling-release Arch updates. Remove unused repositories and keys, and document every change in lab notes.

## Related commands

- [[Package-Management-APT]] for the Debian-family equivalents.
- [[Service-Commands]] for managing services after installing packages.
- [[System-Info-uname-hostnamectl-uptime-free-df-du]] for checking architecture, distribution, and available disk space first.
- [[Permission-Commands]] for the root privileges that package installation requires.

## References

- [DNF documentation](https://dnf.readthedocs.io/) — DNF contributors, current. Accessed 2026-11-25.
- [Red Hat documentation: managing packages with DNF](https://docs.redhat.com/) — Red Hat, current. Accessed 2026-11-25.
- [RPM documentation](https://rpm.org/documentation.html) — RPM Project, current. Accessed 2026-11-25.
- [Arch Linux pacman documentation](https://wiki.archlinux.org/title/Pacman) — Arch Linux community, current. Accessed 2026-11-25.
- [Arch Linux pacman(8) manual](https://man.archlinux.org/man/pacman.8) — Arch Linux, current. Accessed 2026-11-25.
- [Fedora Documentation](https://docs.fedoraproject.org/) — Fedora Project, current. Accessed 2026-11-25.
- [CISA guidance on software supply chain](https://www.cisa.gov/) — Cybersecurity and Infrastructure Security Agency, current. Accessed 2026-11-25.
- [BusyBox command list](https://busybox.net/downloads/BusyBox.html) — BusyBox Project, current. Accessed 2026-11-25.
