---
title: Kali Linux
aliases:
  - Kali
  - Kali Linux overview
tags:
  - linux
  - distribution
  - penetration-testing
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Kali Linux

> [!info]+ Key idea
>
> Kali Linux is a Debian-based, rolling-release security distribution maintained by Offensive Security, bundling hundreds of penetration-testing and forensics tools. It is the primary lab platform assumed by this textbook and must be used only in authorized environments.

## Overview and purpose

Kali Linux is designed for penetration testing, security research, digital forensics, and reverse engineering. Rather than installing tools one at a time on a general distribution, a learner gets a curated, preconfigured collection organized by task. The project also publishes documentation and a certification track, which is why Kali appears widely in training material.

Kali is not a hardened server and not a general-purpose desktop. Its value is convenience and breadth of tooling. The operating system underneath is ordinary Linux, so everything in Module 1 applies to it directly.

## History and project status

Kali Linux was released in 2013 by Offensive Security as a rebuild of BackTrack Linux, which itself descended from Knoppix and the WHAX and Auditor Security Collection live CDs. BackTrack had grown difficult to maintain, so the team started from Debian and built a clean system following Debian packaging practices.

Kali initially used fixed point releases with version numbers such as 1.0, 2.0, and 2016.2. In 2019 it moved to a rolling release model, so a single image receives continuous updates rather than a new version number for each refresh. The project publishes fresh installer and virtual-machine images periodically and maintains a package repository. As of late 2026, Kali remains actively maintained with frequent package updates and regular image releases; check kali.org for the current image and tool list. This textbook assumes Kali 2025.x where a version matters.

## Installation and requirements

Kali can be installed as a virtual machine, on physical hardware, on a Raspberry Pi, in Windows Subsystem for Linux, or as a live USB. For a learning lab, a virtual machine with at least 2 CPU cores, 4 GB of RAM, and 60 GB of disk is comfortable; more RAM helps for password recovery and running several VMs. Use a host-only or internal network adapter so the lab stays isolated.

```bash
# Confirm the distribution and release
cat /etc/os-release

# Confirm the kernel and architecture
uname -a

# Show the apt sources used for updates
grep -Rh '^deb ' /etc/apt/sources.list /etc/apt/sources.list.d/ 2>/dev/null
```

The `/etc/os-release` file identifies Kali and its version. `uname -a` shows the kernel string. Grepping the source list shows which repositories provide packages; official Kali systems reference kali.org. Extra third-party repositories should be investigated because they can override trusted packages.

> [!warning]+ Default credentials
>
> Official Kali images use the username `kali` and password `kali` for the local account, and the `root` account may be locked by default. Change the password immediately after first login and never reuse it. Keep the VM on an isolated lab network.

## Tool categories

Kali groups tools roughly by workflow. The following table names categories and representative tools, each of which has a dedicated note later in this textbook.

| Category | Representative tools | Textbook module |
|---|---|---|
| Information gathering | Nmap, Amass, theHarvester, Whois | 2 |
| Vulnerability scanning and enumeration | Gobuster, Netcat, Nikto | 3 and 5 |
| Network analysis | Wireshark, tcpdump | 4 |
| Web application testing | Burp Suite, OWASP ZAP, SQLMap | 5 |
| Password attacks | Hashcat, John the Ripper | 6 |
| Exploitation | Metasploit, SearchSploit | 7 |
| Wireless | Aircrack-ng | 8 |
| Forensics and reverse engineering | various utilities | scattered across modules |

List installed tools with the package manager and explore the desktop menu if a graphical environment is present.

```bash
# Count and sample installed packages
dpkg -l | wc -l
dpkg -l | awk '/^ii/ {print $2}' | grep -E 'nmap|wireshark|metasploit|hashcat' | head

# Show the metapackage that defines a full Kali install
dpkg-query -W kali-linux-large 2>/dev/null || true
```

`dpkg -l | wc -l` counts installed packages. The `awk` and `grep` pipeline lists matching package names. The final query checks whether the `kali-linux-large` metapackage is installed, which is one of several bundles that determine how many tools are present.

## Essential commands for a new Kali user

```bash
# Update the system on a rolling release
sudo apt update
sudo apt full-upgrade -y

# Search for a tool in the repositories
apt-cache search wireshark

# Show tool documentation location
ls /usr/share/doc/nmap 2>/dev/null | head

# Verify a tool version before reporting results
nmap --version | head -n 3
```

`apt update` refreshes package lists and `apt full-upgrade` applies updates, including changes that add or remove packages; this is normal on a rolling distribution. `apt-cache search` searches the repository. Listing `/usr/share/doc/nmap` finds local documentation. Recording `nmap --version` is essential because tool behaviour changes between releases and a report should state the version used.

> [!note]+ Update caution
>
> On a rolling distribution, updating after a long gap can change many packages at once. Do it in a lab with a snapshot, and recheck tool syntax afterwards. Do not update in the middle of an assessment.

## Security posture and analysis

Kali's default posture favour convenience over restriction. Historically it ran with a privileged user for some tasks and shipped default credentials. Current images use an unprivileged `kali` user and sudo for elevation, which is safer, but the VM is still not hardened. Services may be present, and the full tool set gives an attacker who gains access a ready-made arsenal.

Defensive measures are simple and important: change the default password, keep the system updated, disable unnecessary services, use a host-only network, take snapshots, and never store real credentials or client data on a lab image. If you must connect to a network, use a private range such as 192.168.56.0/24 and confirm the adapter mode.

## Practical lab workflow

A typical exercise follows this pattern: start the VM on an isolated network, snapshot it, verify tool versions, run the tool against a lab target, capture output, analyse the result, write detection and remediation notes, then restore the snapshot. This pattern appears in every lab in this textbook. It keeps the environment reproducible and prevents contamination between exercises.

## Troubleshooting

Common issues include a wireless card not entering monitor mode, tools missing because a smaller image was installed, keyboard layout mismatches, and a network adapter set to NAT instead of host-only. Check the adapter in the hypervisor, confirm the image variant, and consult the official Kali documentation before changing configuration. When a tool fails, run it with a harmless option such as `--help` first to separate a syntax error from a missing dependency.

## Current status and alternatives

Kali is the most widely used security distribution, with the largest documentation set and community. Alternatives include Parrot Security OS, which adds privacy and development tooling, and BlackArch, which offers an even larger tool repository for experienced users. If you only need one tool, installing it on Ubuntu or Debian is often lighter and more suitable for a server. See [[Linux-Security-Distributions]] and [[Parrot-Security-OS]].

## Related notes

See [[Linux-Security-Distributions]], [[Debian]], [[Linux-in-Cybersecurity]], and the tool notes in Modules 2 to 8.

## The tool catalogue and how to navigate it

Kali groups tools by the phase of an assessment, and the project publishes a tool list with descriptions and documentation links. Navigating that catalogue is easier once you know the categories. Information gathering includes network discovery, DNS, and web enumeration tools. Vulnerability analysis includes scanners and version fingerprinting. Wireless tools cover capture and injection. Password tools cover hash identification and recovery. Exploitation tools include frameworks and exploit databases. Forensics tools inspect disks, memory, and network captures.

```bash
# List installed packages in a few common tool groups
dpkg -l | awk '/^ii/ {print $2}' | grep -Ei 'nmap|wireshark|hashcat|john|metasploit|aircrack|sqlmap|zaproxy' | sort | head -n 20

# Show the menu categories if a desktop is installed
ls /usr/share/applications 2>/dev/null | head -n 10

# Show a tool's own documentation directory
ls /usr/share/doc/nmap 2>/dev/null | head -n 10
```

The first command lists installed tools from common families. The second shows desktop menu entries. The third finds local documentation. A tool's documentation directory often contains a changelog and copyright file, which are useful for version and licence information.

> [!note]+ Image variants
>
> Kali publishes several image sizes. A minimal image contains fewer tools, while larger bundles add categories. If a tool is missing, check the image variant before assuming an installation error.

## Working with Kali in a virtual machine

A practical VM uses two cores, four gigabytes of RAM, and at least sixty gigabytes of disk. Allocate more memory if you plan to run several VMs or password recovery. Use a host-only network adapter, not bridged or NAT, so the VM is isolated. Install the hypervisor's guest additions for better display and shared clipboard behaviour, but avoid shared folders containing sensitive host data.

Network mode is worth checking explicitly because a misconfigured adapter can expose the lab.

```bash
ip -brief address show
ip route
```

A host-only address in `192.168.56.0/24` with no default route through that interface is the expected result. If the VM has an address on your home network, reconfigure the adapter before running any tool.

## Updating a rolling system safely

Kali follows a rolling release model, so updates arrive continuously. Before a long gap, take a snapshot, read the official update notes, and then run a full upgrade.

```bash
sudo apt update
sudo apt full-upgrade -y
sudo apt autoremove -y
```

`apt update` refreshes the index, `full-upgrade` applies changes including additions or removals, and `autoremove` cleans packages no longer needed. Reboot if the kernel or core libraries changed. Verify tool versions afterwards, because syntax can shift. Do not update in the middle of an assessment; freeze the environment once work begins.

## Troubleshooting common Kali problems

Wireless cards may not enter monitor mode, especially USB adapters with chipsets lacking driver support. Check the adapter name with `ip` and the driver with `ethtool` or `lspci -k`. A tool that fails with a missing database often needs its data initialised according to the project documentation. A stale repository produces hash mismatches or not-found errors, which `apt update` resolves. A keyboard layout mismatch changes the meaning of keys used in prompts; set the layout during installation.

When a command fails, run it with `--help` first. This separates a syntax error from a missing dependency or a problem with the target. Record the exact error text and the tool version in your notes.

## Security analysis continued

Kali's default account and broad tool set make it a rich target if exposed. Change the default password immediately, keep the VM off public networks, disable services you do not need, and apply updates. Treat any credentials used in a lab as disposable. If the VM will be stored or shared, remove lab artefacts such as captured traffic and generated hashes.

From a detection perspective, traffic generated by Kali tools is not inherently stealthy. Scanners produce distinctive packet patterns, and exploit attempts generate logs on the target. A defensive exercise should explicitly identify what the target recorded, which turns an offensive demonstration into a validation of monitoring.

## Documentation and support ecosystem

One reason Kali is widely used is the quality of its supporting material. The project maintains an official documentation site with installation guides, tool descriptions, and notes on configuration. Each tool in the catalogue has a page summarising its purpose and linking to upstream documentation. This matters for a learner because it provides an authoritative starting point instead of scattered blog posts.

The wider community produces books, courses, and forums, but treat unofficial material with care: commands change between versions, and a tutorial written for a point release may not match a rolling system. Prefer the official documentation and the tool's own help output, then verify against the version you installed.

```bash
# Combine official local documentation with tool help
kali-linux --help 2>/dev/null | head -n 10 || true
nmap --help 2>/dev/null | head -n 15

# Show package metadata that points to upstream sources
dpkg -s nmap 2>/dev/null | grep -Ei 'homepage|version|maintainer' | head -n 5
```

The `kali-linux` metapackage tool may not be present on every image; the fallback keeps the command safe. `nmap --help` shows the current option set, and the package metadata reveals the upstream homepage and installed version.

## Recording evidence and writing reports

A tool result is not a report. For each exercise, record the target address within your private range, the tool and version, the exact command, the output, and your interpretation. Then add two short sections: how a defender would detect the activity, and what change would prevent or reduce it. This structure is required throughout the series and is what turns a demonstration into a professional deliverable.

```bash
# Capture tool output and version together in a lab report folder
mkdir -p ~/lab_reports
{
  echo "command: nmap -sV 192.168.56.20"
  echo "tool: $(nmap --version | head -n 1)"
  echo "date: $(date -Is)"
} > ~/lab_reports/nmap_header.txt
```

The braces group output into one file. Use a private target address and a dummy service. Never include results from systems outside authorized scope.

## Alternatives and when to use them

Kali is the most documented option, but it is not mandatory. Ubuntu 24.04 with manually installed tools is lighter and more representative of a production server. Parrot Security OS offers a similar tool set with a privacy focus. BlackArch provides an even larger repository for experienced Arch users. Security Onion is the right choice for defensive monitoring and detection practice.

Choose based on the exercise. If you are learning a tool for the first time, Kali removes setup friction. If you are validating a hardening change on a server, use a standard distribution that resembles the target. If you are building detection, use a monitoring platform. The concepts in this module apply regardless of the distribution.

## Common mistakes continued

A frequent mistake is treating the default credentials as acceptable because the VM is "only a lab". Change them before connecting the adapter. Another is running tools from a snapshot that already contains stale results, which contaminates evidence. A third is updating the system after starting an exercise, which changes tool behaviour mid-test. Freeze the environment once work begins and restore a clean snapshot afterwards.

## Current status continued

Kali Linux is actively maintained with rolling updates and periodic images. It remains the most widely used distribution for offensive security training and the assumed platform for parts of this textbook. Check the official site for the current image, tool list, and default account details rather than relying on an old tutorial.

## References

- [Kali Linux Documentation](https://www.kali.org/docs/) — Offensive Security, current. Accessed 2026-11-25.
- [Kali Linux tools](https://www.kali.org/tools/) — Offensive Security, current. Accessed 2026-11-25.
- [Kali Linux installation guide](https://www.kali.org/docs/installation/) — Offensive Security, current. Accessed 2026-11-25.
- [Kali Linux on WSL](https://www.kali.org/docs/wsl/) — Offensive Security, current. Accessed 2026-11-25.
- [Debian documentation](https://www.debian.org/doc/) — Debian Project, current. Accessed 2026-11-25.
- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE, current. Accessed 2026-11-25.
