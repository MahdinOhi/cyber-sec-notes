---
title: Open-Source Software
aliases:
  - OSS
  - open source licensing
tags:
  - linux
  - open-source
  - licensing
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Open-Source Software

> [!info]+ Key idea
>
> Open-source software is software whose source code is available to use, study, modify, and redistribute under a licence that guarantees those rights. Linux and its security tools are open source, which is why analysts can verify how they behave instead of trusting a vendor.

## What open source means

The term open source describes a licensing and development model, not merely the availability of source code. A program may publish its source yet restrict what you can do with it; that is source-available software, not open source. The Open Source Initiative maintains a definition with ten criteria, including free redistribution, source availability, permission to modify and derive works, no discrimination against users or fields of endeavour, and no requirement that unrelated software also be open. Software that meets the definition can carry the Open Source Initiative approved label.

For a security learner, the practical value is threefold. First, you can read the code to understand exactly how a tool works. Second, you can verify claims by inspecting the implementation rather than trusting documentation. Third, the development process is public, so security fixes can be audited. These properties are why open source dominates security tooling.

## A short history of the idea

Open source has roots in the academic sharing culture of the 1960s and 1970s, when Unix source was distributed with licences to universities. In the 1980s, commercial vendors began treating Unix source as a trade secret. Richard Stallman responded with the GNU project and the concept of free software, expressed in the GNU Manifesto and the GNU General Public License. Free software emphasises freedom for users, not price; the word free refers to liberty, as in free speech.

In 1998, a group including Eric Raymond and Bruce Perens promoted the term open source as a more industry-friendly framing, founded the Open Source Initiative, and published the Open Source Definition. The new term did not change the licences; it changed the conversation. Netscape's release of the Mozilla source in 1998 and the subsequent growth of Linux made the model mainstream.

## Common licences

Licences differ mainly in what they require when you distribute modified or derived software.

| Licence family | Key requirement | Examples | Typical use |
|---|---|---|---|
| Permissive | Retain copyright and licence notice, no duty to share source | BSD, MIT, Apache 2.0 | Libraries, tools, most Python packages |
| Weak copyleft | Share source of changes to the licensed library, not the whole program | LGPL, MPL | Shared libraries such as glibc |
| Strong copyleft | Share source of the whole derived work when distributing | GPLv2, GPLv3 | Linux kernel, GNU utilities, many tools |
| Business-friendly source available | Source visible but redistribution restricted | Various custom licences | Not open source by the official definition |

The Linux kernel uses GPL version 2. GNU tools use a mix of GPL and LGPL. Many security tools use permissive licences; for example, Nmap is GPLv2, while many Python libraries are MIT or Apache 2.0. The distinction matters when you modify a tool and want to distribute your version.

> [!note]+ Copyleft in simple terms
>
> Copyleft licences use copyright law to require that derived works remain free. If you distribute a modified GPL program, you must provide the source under the same licence. This is not a restriction on using the program privately.

## How open-source development works

Open-source projects typically accept changes through a public review process. A contributor proposes a patch, maintainers review it, automated tests run, and the change is merged if it meets the project's standards. Linux uses Git, with subsystem maintainers and a hierarchical flow into mainline releases. This transparency is a security feature: malicious or buggy changes are harder to hide.

The same process applies to security tools. A new detection signature or exploit module passes through review before release. Analysts can also inspect the history of a change to understand why it was made, which is useful when a tool's behaviour changes between versions.

## Verification in practice

```bash
# Show the licence of an installed package from its metadata
dpkg-query -W -f='${binary:Package} ${Version}\n' bash 2>/dev/null
apt-cache show bash 2>/dev/null | grep -i '^Copyright\|^License' | head

# Inspect the licence file that ships with a tool
find /usr/share/doc/nmap -maxdepth 1 -type f 2>/dev/null | head

# Confirm the source package is available on a Debian family system
grep '^deb-src' /etc/apt/sources.list /etc/apt/sources.list.d/* 2>/dev/null | head
```

The `dpkg-query` and `apt-cache show` commands read package metadata on Debian family systems. The `find` command looks for a copyright file, which Debian packages include. The `grep '^deb-src'` line checks whether source repositories are enabled; on many installations they are not, and adding them is a deliberate choice. None of these commands change the system.

> [!warning]+ Distribution differences
>
> The commands shown are for Debian and Ubuntu. Fedora family systems use `rpm -qi` and `dnf info`. Do not assume one family's commands exist on another.

## Security implications of open source

Open source is not automatically more secure than closed source, but it changes how security is verified. Advantages include public review of code, rapid community patching, and the ability to audit a tool before trusting it with sensitive data. A defender can read the code of an authentication library or a packet parser to check its behaviour.

The limitations are equally real. Bugs are visible to attackers as well as defenders. Many projects are underfunded and have few reviewers. Supply-chain attacks can insert malicious code into a dependency or a build step, as seen in real incidents involving widely used libraries. Transparency helps only when someone actually reviews and when the build process is reproducible. Defence therefore includes verifying package signatures, pinning dependency versions, using reproducible builds where available, and tracking advisories.

> [!important]+ Verification habit
>
> Prefer installing tools from signed distribution repositories or official project releases. Record the version you used in every report. When a result matters, cross-check it against the source code or a second tool. This habit is the practical meaning of trusting but verifying.

## Open source in the ethical-hacking context

Every major tool in this textbook is open source: Nmap, Wireshark, Burp Suite's community edition, OWASP ZAP, Nikto, SQLMap, Hashcat, John the Ripper, Metasploit, SearchSploit, and Aircrack-ng. Their licences permit study and modification, which is why a learner can inspect how a scanner builds packets or how a password cracker schedules work. The licence does not grant permission to attack systems; authorization is a separate legal and ethical requirement covered throughout this domain.

## Licensing mistakes to avoid

Common mistakes include assuming that open source means no licence, copying code without keeping its licence notice, and redistributing a modified GPL tool without source. Another mistake is treating a tool's licence as permission to run it against third-party systems. Keep lab work isolated and attribute code you reuse.

## Current status

Open source is the default model for infrastructure software and security tooling. The Open Source Initiative continues to maintain the definition and approve licences. Linux, GNU, and all the tools in this series remain actively developed under their published licences. Licence versions can change between releases, so check the project's licence file when a version matters.

## Related notes

See [[GNU-and-Linux]], [[Linux-Distributions]], [[History-of-Unix-and-Linux]], and the individual tool notes across Modules 2 to 8.

## Copyleft and permissive licences compared in practice

The difference between licence families becomes concrete when you modify a tool. Suppose you patch Nmap, which is GPL version 2, to add a custom output format, and you give the modified binary to a colleague. Under the GPL you must also provide the corresponding source under the same licence. If instead you write a small Python script under the MIT licence, you may distribute it as a binary or source with only a copyright notice retained. Neither model is freer in an absolute sense; they make different choices about what freedom means after redistribution.

For security work this matters because practitioners often share modified tooling. A patch to a GPL scanner should be shared with source. A proprietary fork of the same scanner that withholds source is a licence violation. Understanding this avoids accidental non-compliance and helps you evaluate tools whose licences restrict use.

## Software supply chain and open source

Open source shifts trust from a closed vendor to a public process, but it does not remove trust. The software you install reaches you through a chain: upstream repository, release tarball, distribution packager, signed repository, and your package manager. Each link can be attacked. A maintainer account can be compromised, a build system can be subverted, and a dependency can be replaced.

Defensive practices include the following.

- Install from signed distribution repositories rather than arbitrary downloads.
- Verify release signatures and checksums against an independent channel when using upstream releases.
- Record exact versions in reports so results can be reproduced.
- Review dependencies before adding a new library to automation.
- Use reproducible builds where the project offers them.
- Monitor advisories for components you depend on.

```bash
# Confirm package signatures and repository trust on Debian family systems
apt-key list 2>/dev/null | head -n 10 || true
apt-cache policy nmap 2>/dev/null

# Verify a downloaded file against a published checksum when provided
sha256sum ./downloaded_tool.tar.gz 2>/dev/null || true
```

`apt-key list` shows trusted keys, though modern systems increasingly store keys in separate files under `/etc/apt/keyrings`. `apt-cache policy` shows the source of a package. `sha256sum` computes a hash to compare with a value published by the project. Never treat a checksum downloaded from the same untrusted page as independent verification.

## Open source in vulnerability research

Public source code is a double-edged resource for security research. It lets a defender audit a parser before deploying it and understand a vulnerability report in depth. It also lets an attacker find the same bug. The field has largely concluded that hiding source is a weak defence; most security-critical software is open source, and the practical defence is prompt patching and careful review.

Coordinated disclosure depends on this ecosystem. A researcher finds a bug, reports it privately to maintainers, and a fix is published before details are widely released. Distributions then ship the fix. Understanding that chain explains why updating quickly matters more than any single hardening tweak.

## Alternatives to open source

Not all security tooling is open source. Some commercial scanners and endpoint agents ship binaries only. The trade-off is between vendor support and independent auditability. A closed tool may be polished and supported, but you cannot verify its behaviour or inspect what it collects. In a learning context, open source is preferable because you can read the implementation. In an enterprise, a mix is normal, and the analyst must understand each tool's data handling.

## Current status continued

The open-source model continues to dominate infrastructure and security tooling. Licensing disputes occasionally arise when a company changes a project's licence, which reminds users that the legal terms matter. The Open Source Initiative maintains the definition, and SPDX provides standard licence identifiers used by package managers and scanners. Check the licence file of any tool before redistributing a modified version.

## Licence compliance for practitioners

Most learners will never be sued over a licence, but understanding the obligations prevents mistakes when sharing work. The three rules that matter in practice are simple. Keep copyright and licence notices when you reuse code. If you modify a copyleft program and distribute it, provide the source under the same terms. Do not assume that a permissive licence removes the need for attribution.

Security professionals sometimes publish scripts that wrap existing tools. A wrapper that merely calls a GPL program as a separate process is usually not a derivative work, but the boundary is subtle and depends on how tightly the code is integrated. When in doubt, keep your own code under a clear licence and include the notices of anything you bundle.

## Evaluating an open-source security tool

Before trusting a tool with real data or a lab environment, evaluate it systematically.

- Check the licence and confirm it permits your intended use.
- Check the last release date and the activity of the maintainer.
- Read the installation instructions and note dependencies.
- Look for a security policy and a way to report vulnerabilities.
- Prefer installation through a signed distribution repository.
- Run the tool in a disposable VM with harmless input first.
- Compare its output with a second tool before drawing conclusions.

```bash
# Gather basic provenance for an installed tool
dpkg -s nmap 2>/dev/null | grep -Ei 'package|version|maintainer|homepage' | head -n 6
apt-cache show nmap 2>/dev/null | grep -i '^Description' | head -n 4
```

`dpkg -s` shows the installed version and maintainer. `apt-cache show` displays the description and source information. This provenance belongs in a lab report because it makes the result reproducible.

## Governance and trust in community projects

Open-source projects differ in how decisions are made. Some are led by a single maintainer, some by a company, and some by a foundation with a written constitution. The Linux kernel uses a maintainer hierarchy; Debian has a constitution and elected roles; many security tools are led by a small team. Governance matters for security because it determines how quickly fixes are reviewed and whether a single compromised account can publish malicious code.

A healthy project has multiple reviewers, signed releases, a public change history, and a clear disclosure process. A project with one overloaded maintainer is a supply-chain risk even when the code is good. Distribution packagers partly mitigate this by reviewing and signing packages themselves.

## Open source and security standards

Frameworks from NIST, CIS, and ISO do not require open source, but open-source tooling supports many of their controls. Inventory, vulnerability management, logging, and access control can all be implemented with open components. The transparency of open source makes evidence easier to collect, because configuration and behaviour can be inspected rather than inferred from vendor documentation.

When mapping a control to a tool, record the tool version and configuration. A control is only demonstrably met if you can show what was installed and how it was set. This principle connects the licensing and provenance ideas in this note to the reporting templates later in the series.

## Current status continued

Open source remains the norm for security tools and infrastructure. Licence changes in individual projects occasionally remind the community that terms can change between releases, so record the licence alongside the version when a tool matters to your work. The Open Source Initiative and SPDX provide the definitions and identifiers used by package managers and compliance tools.

## References

- [The Open Source Definition](https://opensource.org/osd) — Open Source Initiative, current. Accessed 2026-11-25.
- [GNU General Public License version 2](https://www.gnu.org/licenses/old-licenses/gpl-2.0.html) — Free Software Foundation, 1991. Accessed 2026-11-25.
- [GNU Lesser General Public License](https://www.gnu.org/licenses/lgpl-3.0.html) — Free Software Foundation, current. Accessed 2026-11-25.
- [The GNU Manifesto](https://www.gnu.org/gnulist/manifesto.html) — Richard Stallman, 1985. Accessed 2026-11-25.
- [Open Source Guides: How to Contribute to Open Source](https://opensource.guide/how-to-contribute/) — GitHub, current. Accessed 2026-11-25.
- [SPDX License List](https://spdx.org/licenses/) — SPDX workgroup, current. Accessed 2026-11-25.
- [Linux Kernel Archives: COPYING](https://www.kernel.org/doc/Documentation/COPYING) — Linux kernel community, current. Accessed 2026-11-25.
