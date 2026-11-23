---
title: Application Updates
aliases:
  - Patching Applications
  - Application-Level Updates
  - Third-Party Software Patching
tags:
  - system-security
  - patch-management
  - applications
  - third-party
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Application Updates

> [!info]+ Key idea
>
> Patching the operating system is not enough. Applications and their libraries have their own update mechanisms, and an unpatched browser, runtime, or server application can be the entry point an attacker uses.

## The application patching gap

Operating system updates are usually centralised and well understood. Application updates are more fragmented. A single host might run a web browser, a Java runtime, a database client, a PDF reader, a backup agent, and a dozen libraries, each with its own update mechanism, vendor, and schedule. Some update themselves silently; some require manual downloads; some are bundled inside the operating system's package manager; some are embedded in other applications.

This fragmentation creates a gap. An organisation can report 100 percent operating system compliance while a browser with a known exploited vulnerability remains installed. Attackers are well aware of this and frequently target applications rather than the operating system.

Application patching must therefore be managed with the same lifecycle as operating system patching: inventory, identification, prioritisation, testing, deployment, verification, rollback, and reporting. The mechanics differ but the discipline does not.

```mermaid
flowchart TD
    A["Application inventory: what is installed and at what version?"] --> B["Advisory mapping: which versions are affected?"]
    B --> C["Source of update: OS repo, vendor tool, auto-updater, or manual package"]
    C --> D["Test: does the application still work after update?"]
    D --> E["Deploy via management tool or auto-update policy"]
    E --> F["Verify installed version and re-scan"]
```

Reading the diagram: the biggest practical difference from operating system patching is step C, the variety of update sources. Everything else is the same lifecycle.

## Categories of application updates

- Operating-system-packaged applications: installed and updated through APT or DNF, for example `nginx` or `postgresql` from the distribution repository. These follow the OS patch cycle.
- Self-updating applications: browsers such as Chrome and Firefox, and tools such as VS Code, which check for updates and install them in the background.
- Vendor-managed applications: products such as Java, Adobe Reader, or database servers that have their own updater or management tool.
- Language ecosystem packages: Python packages, Node.js modules, and similar libraries installed with `pip`, `npm`, or `yarn`. These are the subject of [[Dependency-Updates]].
- Embedded or bundled libraries: libraries shipped inside an application, which may not be visible to the package manager. Log4Shell was notable because the vulnerable library was embedded in many products.
- Portable and containerised applications: standalone binaries or container images that are updated by replacing the file or image rather than patching in place.

## Practical update commands

### Windows: winget

The Windows Package Manager, `winget`, can list and upgrade applications that it manages.

```powershell
# Windows 11 (illustrative output)
winget list
# Name            Id                  Version   Source
# --------------- ------------------- --------- ------
# Example Browser Vendor.ExampleBrowser 121.0.1 winget
# Example Reader  Vendor.ExampleReader  23.1.0  winget

winget upgrade --all
# Upgrading Vendor.ExampleBrowser...
# Successfully installed
```

`winget list` shows installed applications known to the package manager. `winget upgrade --all` upgrades all of them. Use `-y` or `--accept-package-agreements` in automation to avoid prompts, but review the list first because an upgrade can change application behaviour. `winget` requires Windows 10 1809 or later and does not manage every installed application.

### Python: pip

```bash
# Check for outdated Python packages in a virtual environment (illustrative)
pip list --outdated
# Package   Version  Latest   Type
# -------   -------  -------  ----
# requests  2.30.0   2.32.3   wheel

# Upgrade one package
pip install --upgrade requests
```

`pip list --outdated` compares installed versions with the index. `pip install --upgrade <package>` installs the newest compatible version. Within a virtual environment these commands affect only that environment; system-wide use requires care because distributions often manage their own Python packages and discourages `pip` modification of them. For security-specific auditing, `pip-audit` is covered in [[Dependency-Updates]].

### Node.js: npm

```bash
# Check and audit Node dependencies (illustrative)
npm outdated
npm audit
# found 2 vulnerabilities (1 moderate, 1 high) in 250 scanned packages

npm audit fix
```

`npm outdated` lists packages with newer versions. `npm audit` checks the dependency tree against a vulnerability database. `npm audit fix` attempts to update to non-breaking versions; `npm audit fix --force` may make breaking changes and must be reviewed. These commands are explored further in [[Dependency-Updates]].

### Linux: distro packages

Applications installed from the distribution repository are updated with the ordinary system updater:

```bash
# Ubuntu: update only a specific application package (illustrative)
sudo apt install --only-upgrade nginx
# Setting up nginx (1.24.0-2ubuntu7.1) ...
```

`--only-upgrade` avoids installing the package if it is absent. Verify with `apt-cache policy nginx` and `nginx -v`.

## Auto-update: benefits and controls

Auto-update means the application checks for and installs updates without user action. It is valuable because it shortens the window of exposure for fast-moving software such as browsers. However, unmanaged auto-update has downsides:

- An update can arrive at an inconvenient time and disrupt work.
- Automatic updates can introduce a regression with no test gate.
- In a managed organisation, uncontrolled auto-update bypasses change control.
- Some auto-updaters run with elevated privileges, which expands their attack surface.

Enterprise tools let administrators control auto-update behaviour. For browsers, Group Policy or management templates can set update intervals and deferral periods. For Windows applications, Intune and Configuration Manager can manage updates. The right model for a business is usually central control with scheduled deployment, not thousands of independent auto-updaters.

> [!important]+ Central control still moves quickly
>
> Central management does not mean slow. A well-configured update ring can deliver browser updates within days while still passing a basic test. The point is that the organisation decides the timing, not each application.

## Version pinning

Version pinning means deliberately restricting an application or dependency to a specific version. It is common in development and operations because it makes builds reproducible and prevents a surprising update from breaking a system.

Examples of pinning:

- Python: `requirements.txt` with exact versions such as `requests==2.30.0`, or a lock file from Poetry or Pipenv.
- Node.js: `package-lock.json` records exact versions of the whole dependency tree.
- Containers: an image reference by digest, for example `app@sha256:...`, instead of the mutable `latest` tag.
- APT: `sudo apt-mark hold <package>` prevents a package from being upgraded.

Pinning creates a tension with security. A pinned version will not receive fixes automatically, so the team must monitor advisories and deliberately update the pin. The practice that resolves this is automated dependency update tools (Renovate, Dependabot), which open proposals to raise pinned versions when a new release appears. See [[Dependency-Updates]].

## Verification

After an application update, verify both presence and function:

```bash
# Illustrative: check application version on Linux
nginx -v
# nginx version: nginx/1.24.0 (Ubuntu)

dpkg -l nginx | tail -n 1
# ii  nginx  1.24.0-2ubuntu7.1 amd64  small, powerful, scalable web/proxy server
```

```powershell
# Illustrative: check an application's version on Windows
Get-Item "C:\Program Files\Example\ExampleApp.exe" |
    Select-Object -ExpandProperty VersionInfo |
    Select-Object ProductVersion
# 121.0.1.0
```

`nginx -v` prints the running application's version. `dpkg -l` confirms the installed package version. On Windows, the file's `VersionInfo` exposes the product version for applications that set it correctly. Then run the application's own health check and re-scan if the vulnerability was detected by a scanner.

## Risks of unpatched applications

- Browsers and email clients process untrusted content, so a flaw can be triggered by visiting a website or opening a message.
- Runtimes such as Java and .NET are widely deployed and often overlooked.
- Server applications such as web servers and content management systems are common initial access points.
- Embedded libraries are invisible to ordinary inventory, so organisations do not know they are affected until an incident.

The mitigation is a complete application inventory, subscription to vendor advisories, centralised deployment, and the same lifecycle used for operating systems.

## Building an application inventory

You cannot patch an application you have not recorded. An application inventory lists the product, version, installation path, update mechanism, and owner for each installed item. Sources differ by platform.

On Windows, installed programs are recorded in the registry and can be queried with PowerShell:

```powershell
# List installed 64-bit applications (illustrative output)
Get-ItemProperty HKLM:\Software\Microsoft\Windows\CurrentVersion\Uninstall\* |
    Select-Object DisplayName, DisplayVersion, Publisher |
    Where-Object DisplayName
# DisplayName          DisplayVersion  Publisher
# -----------          --------------  ---------
# Example Browser      121.0.1         Example Vendor
# Example Runtime      8.0.4           Example Vendor
```

This reads the uninstall registry keys that Windows applications populate. `Where-Object DisplayName` removes empty entries. Some 32-bit applications appear under `HKLM:\Software\WOW6432Node\...`, and per-user applications appear under `HKCU`, so a complete inventory queries several locations. `winget list` is an easier alternative for applications that winget recognises.

On Linux, the package database covers applications installed from repositories and their local `.deb` or `.rpm` files:

```bash
# Illustrative: list installed packages with versions
dpkg -l | grep '^ii' | awk '{print $2, $3}' | head
# libwebcore 3.4.2-1ubuntu1
# nginx 1.24.0-2ubuntu7.1
```

Applications installed outside the package manager, such as manually extracted archives or language-specific packages, will not appear here. Those require separate discovery, which is why application inventory is an ongoing activity rather than a one-time script.

| Update mechanism | Typical examples | Control point |
|---|---|---|
| Distribution repository | nginx, PostgreSQL from APT or DNF | OS patch cycle and package manager policy |
| Self-updater | Browsers, editors | Enterprise policy to set update interval and deferral |
| Vendor management tool | Java, database servers, endpoint agents | Vendor console or scheduled job |
| Language package manager | Python, Node.js libraries | Lock files and automated dependency updates |
| Manual download | Niche or legacy applications | Calendar reminder and owner assignment |

The rightmost column is the practical control: every mechanism needs a place where the organisation can decide when updates happen.

## Summary

Application patching extends the patch lifecycle beyond the operating system to browsers, runtimes, server applications, and installed tools. Update sources vary: distribution repositories, self-updaters, vendor tools, language package managers, and embedded libraries. Windows `winget`, Python `pip`, Node `npm`, and distribution package managers provide practical update commands. Auto-update shortens exposure but needs central control, and version pinning must be paired with monitored, automated updates so pins do not become permanent vulnerabilities.

## References

- [Microsoft Learn: winget command-line tool](https://learn.microsoft.com/en-us/windows/package-manager/winget/) — Microsoft, current. Accessed 2026-11-23.
- [pip documentation: pip list](https://pip.pypa.io/en/stable/cli/pip_list/) — Python Packaging Authority, current. Accessed 2026-11-23.
- [npm documentation: npm audit](https://docs.npmjs.com/cli/v10/commands/npm-audit) — npm, current. Accessed 2026-11-23.
- [NIST SP 800-40 Rev. 3: Guide to Enterprise Patch Management Technologies](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-40r3.pdf) — NIST, July 2013. Accessed 2026-11-23.
- [CISA Known Exploited Vulnerabilities Catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) — Cybersecurity and Infrastructure Security Agency, current. Accessed 2026-11-23.
