---
title: Package Management with APT
aliases:
  - apt command
  - apt-get command
  - apt-cache command
  - dpkg command
  - Debian package management
tags:
  - linux
  - command-reference
  - package-management
  - debian
type: command-reference
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Package Management with APT

> [!info]+ Key idea
>
> `apt` is the user-facing package manager on Debian-based systems, `apt-get` and `apt-cache` are the older script-oriented tools, and `dpkg` is the low-level utility that installs individual `.deb` files. Use `apt` interactively and `apt-get` in scripts.

A package is an archive containing software files plus metadata such as its name, version, dependencies, and maintainer scripts. A package manager automates finding, installing, upgrading, and removing packages while resolving dependencies, which are other packages the software needs in order to work. Debian-based distributions, including Ubuntu, Kali, Linux Mint, and Debian itself, use the APT (Advanced Package Tool) family.

The tools form layers. `dpkg` works with local `.deb` files and maintains the database in `/var/lib/dpkg`, but it does not download packages or resolve dependencies automatically. `apt-get` and `apt-cache` work with repositories (remote collections of packages described in `/etc/apt/sources.list` and `/etc/apt/sources.list.d/`) and handle dependency resolution. `apt` is a newer front end that combines the most common `apt-get` and `apt-cache` functions with friendlier output.

```mermaid
flowchart TD
    REPO["Configured repositories"] --> Update["apt update - refresh index"]
    Update --> Cache["apt-cache - query index"]
    Cache --> Install["apt install - resolve and download"]
    Install --> DPKG["dpkg - unpack and configure"]
    DPKG --> DB["/var/lib/dpkg database"]
```

The diagram shows the flow from repository metadata to the local database. `apt update` refreshes the local copy of the repository index; it does not install anything.

---

## apt

Purpose. `apt` is the standard command-line package manager for interactive use on Debian-based systems. It can update package lists, search for packages, install and remove software, upgrade the system, and show package details. Its output is designed for humans, with progress bars and colour, which is why `apt-get` is recommended for scripts.

Syntax.

```text
apt [OPTION]... COMMAND [PACKAGE]...
```

Important commands.

- `update`: download the latest package lists from configured repositories. Run this before installing or upgrading.
- `upgrade`: upgrade installed packages to their newest versions, installing or removing packages only where necessary.
- `full-upgrade`: like upgrade but may remove installed packages to resolve conflicts. Read the preview carefully.
- `install PACKAGE...`: install one or more packages. Add `/path/file.deb` to install a local file.
- `remove PACKAGE...`: remove packages but leave their configuration files.
- `purge PACKAGE...`: remove packages and their configuration files.
- `autoremove`: remove packages that were installed automatically as dependencies and are no longer needed.
- `search PATTERN`: search package names and descriptions.
- `show PACKAGE`: display detailed information about a package.
- `list --installed`: list installed packages.
- `policy PACKAGE`: show which versions are available and from which repository.
- `edit-sources`: open the sources list for editing, where supported.

Important options.

- `-y` / `--yes`: assume yes to prompts. Useful in automation but dangerous if you have not reviewed the action.
- `--no-install-recommends`: skip recommended packages, reducing what is installed.
- `-s` / `--simulate`: perform a simulation without changing anything. Excellent for previewing.
- `-q` / `--quiet`: reduce output.
- `-o OPTION=VALUE`: set a configuration option temporarily, for example `-o Dpkg::Options::=--force-confdef`.
- `--allow-change-held-packages`: permit changes to packages marked as held back.
- `--no-download`: download nothing, useful with pre-fetched files.

Arguments. One or more package names for most commands. Package names are case-sensitive and may include a version or release suffix.

Privileges. Root or `sudo` is required for commands that change packages. Query commands such as `search`, `show`, `list`, and `policy` work as ordinary users.

Expected output (illustrative). An install preview looks like:

```text
The following additional packages will be installed:
  libfoo1 libbar2
The following NEW packages will be installed:
  libfoo1 libbar2 targettool
0 upgraded, 3 newly installed, 0 to remove and 12 not upgraded.
Need to get 1,234 kB of archives.
After this operation, 4,567 kB of additional disk space will be used.
Do you want to continue? [Y/n]
```

Read this preview: it tells you what will change and how much space is needed.

Practical examples.

```bash
sudo apt update
apt search nmap
apt show nmap
sudo apt install nmap
sudo apt install -y --no-install-recommends tcpdump
sudo apt remove oldtool
sudo apt purge oldtool
sudo apt autoremove
apt policy openssh-server
sudo apt -s full-upgrade
```

Install tools from official repositories only, as the learning plan requires. In labs, snapshot the VM before major upgrades.

Common errors.

- `E: Unable to locate package x`: the package list is stale or the repository is not configured. Run `sudo apt update` and check sources.
- `E: Could not get lock /var/lib/dpkg/lock-frontend`: another package process is running. Wait, or identify it with `ps aux | grep apt`. Do not delete the lock file casually.
- `E: Package 'x' has no installation candidate`: the version needed is not available from configured repositories.
- `W: GPG error ... NO_PUBKEY`: a repository signing key is missing. Add the correct key from the vendor; do not disable signature checks.
- `E: Unmet dependencies`: something is inconsistent. Running `sudo apt --fix-broken install` often resolves it.
- Prompts appearing in scripts: add `-y` only after you have reviewed the operation with `-s`.

Security implications. Package management is a supply-chain trust boundary. Packages run with root privileges during installation, so install only from repositories you trust and keep signature verification enabled. Adding an untrusted repository or key effectively grants its owner root on your system. Regular updates close known vulnerabilities, which is why `apt update` followed by `apt upgrade` is a core maintenance task. Attackers who gain root may install packages or add repositories to persist or to introduce malicious software; monitor `/etc/apt/sources.list.d/` and installed-package inventories. Repository metadata and package signatures are verified, but third-party `.deb` files installed with `dpkg -i` are not fetched through that path.

Verification. Confirm installation with `dpkg -s PACKAGE` or `apt policy PACKAGE`. Check the installed version with `PACKAGE --version` where supported. After an upgrade, review `apt list --upgradable` and reboot if the kernel changed. Review what was removed with `apt autoremove` before confirming.

Related commands. `apt-get` and `apt-cache` for script-oriented use. `dpkg` for local packages. `apt-mark` for holds. `add-apt-repository` for repositories. `apt-key` is deprecated; use signed-by keys in sources. `aptitude` is an alternative with a terminal interface.

Implementation differences. `apt` is available on Debian, Ubuntu, Kali, and derivatives but is not installed on minimal Debian images by default in all cases; `apt-get` always is. `apt` output and option names are not considered stable for scripting because the interface is intended for humans. `apt-get` and `apt-cache` have stable, machine-friendly behaviour. BusyBox and Red Hat systems do not include apt.

---

## apt-get

Purpose. `apt-get` is the original command-line package manager in the APT suite. It is designed for scripts and automation because its output format and options are stable across releases. Many of its commands mirror `apt`, but the older tool supports additional maintenance operations.

Syntax.

```text
apt-get [OPTION]... COMMAND [PACKAGE]...
```

Important commands.

- `update`: refresh package lists.
- `upgrade`: upgrade installed packages without removing or installing new ones unless required with `allow-newer`.
- `dist-upgrade`: upgrade with intelligent conflict handling, which may remove packages.
- `install PACKAGE...`: install packages. A version can be pinned with `PACKAGE=VERSION`.
- `remove PACKAGE...` and `purge PACKAGE...`: remove packages, with or without configuration files.
- `autoremove`: remove automatically installed dependencies that are no longer needed.
- `clean`: remove downloaded package files from `/var/cache/apt/archives`.
- `autoclean`: remove only package files that can no longer be downloaded.
- `build-dep PACKAGE`: install the dependencies needed to build a package from source.
- `check`: verify that the dependency database is consistent.
- `fix-broken` / `-f`: attempt to fix broken dependencies.

Important options.

- `-y` / `--yes`: assume yes.
- `-s` / `--simulate`: simulate without changes.
- `-q` / `--quiet`: reduce output; `-qq` suppresses almost everything.
- `-d` / `--download-only`: download packages without installing.
- `--reinstall`: reinstall the specified packages.
- `-o Dpkg::Options::=--force-confold`: choose how dpkg handles configuration file conflicts during upgrades.
- `-t RELEASE`: install from a specific release, such as `bookworm-backports`.
- `--no-install-recommends`: skip recommended packages.

Arguments. One or more package names.

Privileges. Root or `sudo` for changing operations. Query operations are better handled by `apt-cache`.

Expected output (illustrative). Output is plainer than `apt`, for example:

```text
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
The following NEW packages will be installed:
  tcpdump
0 upgraded, 1 newly installed, 0 to remove and 12 not upgraded.
```

Practical examples.

```bash
sudo apt-get update
sudo apt-get install -y nmap
sudo apt-get -s dist-upgrade
sudo apt-get -f install
sudo apt-get autoclean
sudo apt-get install package=1.2.3-1
DEBIAN_FRONTEND=noninteractive sudo apt-get install -y tzdata
```

The last example uses an environment variable to avoid interactive prompts during unattended installs, a common pattern in automation.

Common errors.

- `E: Unable to fetch some archives`: network problem or stale lists. Run `apt-get update` and retry.
- `dpkg: error processing package ... subprocess installed post-installation script returned error exit status`: a maintainer script failed. Read the output above the error and use `apt-get -f install` after fixing the cause.
- Holding back packages: check with `apt-mark showhold` and review with `apt-get -s dist-upgrade`.
- Interactively prompted during automation: set `DEBIAN_FRONTEND=noninteractive` or preseed answers with debconf.

Security implications. Same trust considerations as apt: install only from trusted repositories, keep signature verification enabled, and review upgrades. Because apt-get is used in automation, a compromised automation script can install packages silently with `-y`. Protect scripts that invoke it and log their output. Regular use of `apt-get update` and upgrade is a core patch-management control; unpatched packages are a common initial-access vector.

Verification. Use `dpkg-query -W -f='${Package} ${Version} ${Status}\n' PACKAGE` for precise installed state. Check for broken packages with `apt-get check`. Review held packages with `apt-mark showhold`. Confirm downloaded files with `apt-get --print-uris install PACKAGE` before fetching.

Related commands. `apt` for interactive use. `apt-cache` for queries. `dpkg` for local packages. `apt-mark` for holds and automatic flags. `unattended-upgrades` for automatic security updates.

Implementation differences. `apt-get` is Debian-family specific and is present on Debian, Ubuntu, Kali, and derivatives. BusyBox and Red Hat systems do not include it. Options such as `-o Dpkg::Options::` depend on dpkg behaviour. The `-t` release targeting syntax is stable in modern APT but was added after older releases.

---

## apt-cache

Purpose. `apt-cache` queries the local APT package index without changing the system. It can search for packages, show package metadata, list dependencies and reverse dependencies, and report policy details. It is the read-only counterpart to apt-get and is safe for ordinary users.

Syntax.

```text
apt-cache [OPTION]... COMMAND [ARG]...
```

Important commands.

- `search PATTERN`: search package names and descriptions using a regular expression by default.
- `show PACKAGE`: show detailed package information, including version, dependencies, size, and description.
- `policy PACKAGE`: show installed and candidate versions and the source repository.
- `depends PACKAGE`: list a package's dependencies.
- `rdepends PACKAGE`: list packages that depend on the named package.
- `pkgnames [PREFIX]`: list all known package names, optionally filtered by prefix.
- `showpkg PACKAGE`: show versions and dependency relationships in a lower-level format.
- `stats`: show statistics about the package cache.
- `dumpavail`: dump all available package records.

Important options.

- `-n` / `--names-only`: in `search`, match only package names, not descriptions.
- `-f` / `--full`: in `showpkg`, show full package records.
- `--no-all-versions` and `--all-versions`: control which versions are displayed in some commands.
- `-o DIR` / `--option`: set configuration options, including the cache directory.

Arguments. A pattern or package name depending on the command.

Privileges. No special privileges. `apt-cache` reads the local index in `/var/lib/apt/lists`.

Expected output (illustrative). A `policy` query looks like:

```text
nmap:
  Installed: 7.94svn-1
  Candidate: 7.94svn-1
  Version table:
 *** 7.94svn-1 500
        500 http://deb.debian.org/debian bookworm/main amd64 Packages
        100 /var/lib/dpkg/status
```

The candidate version is what `apt install` would choose. The numbers are priorities.

Practical examples.

```bash
apt-cache search '^nmap'
apt-cache show nmap
apt-cache policy nmap
apt-cache depends nmap
apt-cache rdepends nmap
apt-cache pkgnames | head -20
```

The `rdepends` query is useful before removing a package, because it shows what else might break.

Common errors.

- No results from `search`: the cache is stale. Run `sudo apt update`.
- `N: Unable to locate package`: the package is not in configured repositories.
- Surprising regex matches: `apt-cache search` uses regular expressions, so a pattern containing dots or brackets may match more than expected. Use `-n` and quote the pattern.
- Confusing installed version and candidate: `policy` shows both; the candidate is what would be installed.

Security implications. `apt-cache` is read-only and has no direct attack surface. Its security value is in verification: checking which version of a package is available helps confirm whether a vulnerability fix is present in the repositories. Attackers may query packages to learn what tools are available on a host, but the same information is often visible through installed binaries. Keep repository lists current so queries reflect reality.

Verification. Cross-check with `apt show`, `apt list`, and `dpkg -s` for installed status. Confirm repository sources with `apt-cache policy` and by inspecting `/etc/apt/sources.list.d/`.

Related commands. `apt` and `apt-get` for changing packages. `dpkg-query` for installed-package queries. `apt-file` searches file contents across packages when installed. `apt-mark` for holds.

Implementation differences. `apt-cache` is Debian-family specific. Output formatting has changed between APT versions, particularly in `search` and `show`, so scripts should not rely on exact column layout. BusyBox and Red Hat systems do not include it.

---

## dpkg

Purpose. `dpkg` is the low-level package manager for Debian-based systems. It installs, configures, and removes individual `.deb` packages, maintains the package database, and can report detailed status. It does not download packages or resolve dependencies automatically, which is why `apt` is usually preferred.

Syntax.

```text
dpkg [OPTION]... COMMAND
```

Important commands and options.

- `-i PACKAGE.deb` / `--install PACKAGE.deb`: install a local package file.
- `-r PACKAGE` / `--remove PACKAGE`: remove a package but leave configuration files.
- `-P PACKAGE` / `--purge PACKAGE`: remove the package and its configuration files.
- `-l [PATTERN]` / `--list`: list installed packages, optionally filtered.
- `-s PACKAGE` / `--status PACKAGE`: show the status of a package, including whether it is installed.
- `-L PACKAGE` / `--listfiles PACKAGE`: list files installed by a package.
- `-S PATTERN` / `--search PATTERN`: find which package owns a file.
- `-C` / `--audit`: check for packages with problems.
- `--configure PACKAGE`: configure a package that was unpacked but not configured.
- `--unpack PACKAGE.deb`: unpack files without configuring.
- `--compare-versions V1 OP V2`: compare version strings, useful in scripts.
- `-E` / `--skip-same-version`: do not install if the same version is already installed.
- `--force-...`: override checks in specific situations. Use with extreme care.
- `--print-architecture`: print the architecture dpkg is configured for.

Arguments. A command plus package names or file paths.

Privileges. Root or `sudo` is required for install, remove, purge, and configure. Query commands work as ordinary users.

Expected output (illustrative). A status query prints a block such as:

```text
Package: nmap
Status: install ok installed
Version: 7.94svn-1
Architecture: amd64
Description: Network exploration tool and security scanner
```

Practical examples.

```bash
sudo dpkg -i ./tool_1.0_amd64.deb
dpkg -l | grep -i nmap
dpkg -s nmap
dpkg -L nmap
dpkg -S /usr/bin/nmap
sudo dpkg --configure -a
dpkg --compare-versions 1.2 gt 1.1 && echo newer
```

After a failed dpkg install due to missing dependencies, run `sudo apt-get -f install` to resolve them using the repositories.

Common errors.

- `dpkg: error processing package (--configure): subprocess returned error exit status 1`: a maintainer script failed. Read earlier output for the real cause, then run `sudo dpkg --configure -a` after fixing it.
- `dpkg: dependency problems prevent configuration`: dependencies are missing. Let apt resolve them with `sudo apt-get -f install`.
- Installing a `.deb` built for the wrong architecture: check with `dpkg --print-architecture` and use the matching package.
- A half-configured package blocking apt: fix with `sudo dpkg --configure -a`.
- Using `--force` options carelessly: they can leave the system in an inconsistent state.

Security implications. Installing a `.deb` with dpkg bypasses repository signature checks and dependency resolution, so the file's origin and integrity must be verified independently, for example with a published SHA-256 checksum and, where available, a GPG signature. Maintainer scripts run as root during installation, meaning a malicious package can do anything to the system. Prefer official repositories; when a local package is necessary, obtain it from a trusted source. The dpkg database is a record of what is installed and is useful for inventory and incident response.

Verification. Confirm with `dpkg -s PACKAGE` and `dpkg -L PACKAGE`. Verify the binary's version with `PACKAGE --version`. Check system consistency with `dpkg -C` and `apt-get check`. Before installing a local file, inspect it with `dpkg-deb -I FILE.deb` and verify its checksum.

Related commands. `apt`, `apt-get`, and `apt-cache` for repository-based management. `apt-file` to map files to packages. `dpkg-deb` to inspect and build archives. `dpkg-query` for structured queries. `alien` converts packages between formats, with caveats.

Implementation differences. `dpkg` is specific to Debian-based systems. Red Hat-based systems use `rpm` instead, and Arch uses `pacman`; see [[Package-Management-DNF-RPM-Pacman]]. BusyBox does not include dpkg. Some embedded Debian derivatives use `opkg`, a lightweight variant with similar concepts but different commands.

---

## Repository configuration and safety

Repositories are configured in `/etc/apt/sources.list` and files under `/etc/apt/sources.list.d/`. Each entry names a distribution suite and components such as `main`, `universe`, or `contrib`. Repository metadata is signed with GPG keys stored under `/usr/share/keyrings/` and referenced by `signed-by=` options in modern configurations. Adding a repository or key is equivalent to trusting its owner to install root-level software, so only add sources you can verify.

After changing repository configuration, run `sudo apt update` and review the output for key errors. Use `apt-cache policy PACKAGE` to confirm which repository a package would come from. Remove unused repositories to reduce supply-chain exposure.

## Cross-cutting notes for this group

Choose the right layer. Use `apt` for interactive administration, `apt-get` for reliable automation, `apt-cache` for read-only queries, and `dpkg` only for local `.deb` files or low-level repair.

Patch discipline. A routine maintenance cycle is `sudo apt update`, `apt list --upgradable`, `sudo apt upgrade`, `sudo apt autoremove`, and a reboot when the kernel or core libraries change. Review proposed changes with `-s` on important systems. Snapshot lab VMs before major upgrades.

Authorized-lab framing. Install only from official repositories and only onto systems you own or administer. Do not add third-party repositories from untrusted sources, and never install packages to alter a system outside your authorized scope. Use dummy credentials and lab networks such as `192.168.56.0/24` for any exercises that involve network services.

## Related commands

- [[Package-Management-DNF-RPM-Pacman]] for the equivalent tools on Red Hat and Arch families.
- [[Service-Commands]] for managing services after installing packages.
- [[Permission-Commands]] for understanding the root privileges package installation uses.
- [[System-Info-uname-hostnamectl-uptime-free-df-du]] for checking architecture and disk space before installing.

## References

- [Debian APT User's Manual](https://www.debian.org/doc/manuals/apt-guide/) — Debian Project, current. Accessed 2026-11-25.
- [Ubuntu package management documentation](https://documentation.ubuntu.com/server/) — Canonical, current. Accessed 2026-11-25.
- [dpkg(1) manual page](https://man7.org/linux/man-pages/man1/dpkg.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Debian Policy Manual: Package relationships](https://www.debian.org/doc/debian-policy/ch-relationships.html) — Debian Project, current. Accessed 2026-11-25.
- [Kali Linux documentation: package management](https://www.kali.org/docs/) — Offensive Security, current. Accessed 2026-11-25.
- [CISA guidance on software supply chain](https://www.cisa.gov/) — Cybersecurity and Infrastructure Security Agency, current. Accessed 2026-11-25.
- [BusyBox command list](https://busybox.net/downloads/BusyBox.html) — BusyBox Project, current. Accessed 2026-11-25.
