---
title: What Is a Computer System
aliases:
  - The System Stack
  - Hardware to User Stack
tags:
  - system-security
  - fundamentals
  - architecture
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# What Is a Computer System

> [!info]+ Key idea
>
> A computer system is a stack of layers, each trusting the one below it. Security follows that trust: if firmware, kernel, or a privileged service is compromised, every layer above it can be lied to, so defences placed only at the top are unreliable.

## Why define the system before defending it

It is tempting to begin security with a list of controls: install antivirus, set a firewall, use strong passwords. Those actions are useful, but without a model of the system they are hard to place correctly. You cannot decide where a control belongs until you know which component enforces which rule, and which component a rule depends on.

This note builds that model. It walks from the physical machine up to the people who use it, then shows what happens when each layer is subverted. The model is used throughout the series: [[Security-Boundaries-and-Trust-Boundaries]] formalises the edges between layers, [[Attack-Surface]] counts what is exposed at each layer, and [[System-Security-Architecture]] places controls in a full design.

## The full stack

### Hardware

Hardware is the physical machine: the central processing unit (CPU, the chip that executes instructions), random-access memory (RAM, working storage that disappears when power is lost), persistent storage such as a solid-state drive, network interfaces, and peripheral devices.

Hardware is not security-neutral. Modern CPUs implement privilege modes (for example, kernel mode and user mode), which are hardware-enforced levels of access. Code running in user mode cannot directly read kernel memory or talk to hardware; it must ask the kernel through a controlled entry point. Without this hardware distinction, no operating system could enforce permissions reliably. Other hardware security features include memory protection units, the Trusted Platform Module (TPM, a dedicated chip that stores keys and records boot measurements), and CPU virtualisation extensions that allow isolation between virtual machines.

### Firmware

Firmware is software stored in non-volatile memory on the device itself. On a PC the most visible example is UEFI (Unified Extensible Firmware Interface), the modern replacement for the Basic Input/Output System (BIOS). Firmware runs before the operating system, initialises hardware, and decides which boot loader to run.

This position gives firmware enormous power. It can load code into the boot process before any operating system security tool starts. If firmware is malicious, it can present a perfectly normal-looking operating system while secretly modifying it. Because firmware sits below the operating system, an antivirus running inside that operating system generally cannot inspect it.

Firmware security mechanisms include Secure Boot (a UEFI feature that verifies the digital signature of each boot component before running it), measured boot (recording hashes of boot components in the TPM so a remote party can check them), and firmware write protection.

### Operating system kernel

The kernel is the privileged core of the operating system. It manages processes (running instances of programs), memory, filesystems, device drivers, and networking. It implements the security rules that the hardware supports: which process may access which memory, which user may read which file, which program may open which port.

Everything the kernel does is based on its own internal state: tables of processes, permission bits, and access control policy. If an attacker can change that state, the rules change with it. A kernel exploit (a bug that lets an attacker execute code with kernel privileges) therefore defeats almost every higher control at once.

### Userspace, services, and applications

Userspace is everything outside the kernel: system libraries, command-line tools, background services (called daemons on Linux), and user applications. A service is a program that runs in the background, often started at boot, waiting for requests — a web server or SSH server, for example.

Applications are programs that interact directly with users. They are usually the most numerous and most frequently changing component, and therefore the largest source of bugs. Crucially, applications run with the privileges of the account that started them. A web application started as root has root privileges; the same application started as a dedicated unprivileged account has only those rights.

### Users, identities, and data

Users are people or service accounts that request access. Identities are the names and credentials that represent them: a username, a password, an SSH key, a certificate, or a token. Data is the information the system holds — documents, databases, configuration, logs, and secrets.

This layer is where many attacks actually begin. An attacker does not need to break encryption if they can persuade a legitimate user to type a password into a fake login page. That technique, phishing (a deceptive message that tricks a person into revealing credentials or installing malware), targets the human, but the consequence is system-layer: the valid credential grants access to the host.

### Controls and policy

Controls are the mechanisms and rules placed across all layers: file permissions, firewalls, encryption, logging, account policies, and procedures. They are not a separate layer; they are woven through the stack. A firewall rule protects the network edge of a host, file permissions protect data, and an audit policy records actions at the process layer.

The Mermaid diagram below shows the dependency direction. Read an arrow as "depends on" or "is built on."

```mermaid
flowchart BT
    subgraph HW["Hardware"]
        CPU["CPU privilege modes and memory protection"]
        STORE["Disk, RAM, TPM"]
    end
    subgraph FW["Firmware"]
        UEFI["UEFI or BIOS and boot loader"]
    end
    subgraph OSK["Operating system"]
        KERNEL["Kernel: processes, memory, files, permissions"]
        USERSPACE["Userspace libraries, tools, services"]
    end
    subgraph APP["Applications"]
        WEB["Web applications, browsers, office tools"]
    end
    subgraph PEOPLE["Identities and data"]
        IDENTITY["Users, credentials, service accounts"]
        DATA["Files, databases, logs, secrets"]
    end
    CPU --> UEFI
    STORE --> UEFI
    UEFI --> KERNEL
    KERNEL --> USERSPACE
    USERSPACE --> WEB
    WEB --> IDENTITY
    IDENTITY --> DATA
```

The bottom of the diagram is foundation, not detail. Each arrow is a trust relationship. The kernel trusts the firmware that loaded it. Applications trust the kernel to enforce permissions. Users trust applications to handle their credentials carefully. An attacker who controls a lower layer can lie to every layer above it, because the upper layers have no independent way to check.

## What happens when a layer fails

Four examples make the dependency concrete. Each is a different layer, and each produces a different kind of damage.

### Firmware rootkit

A firmware rootkit (malicious code implanted in firmware) is planted by an attacker with physical access or by exploiting a vulnerable firmware update mechanism. It runs before the operating system and can modify the boot loader or inject code into the kernel during startup. Because it is outside the filesystem and outside the running operating system's view, typical antivirus and file-integrity tools will not see it.

The practical consequence is that reinstalling the operating system does not remove the attacker. The machine keeps re-infecting itself at every boot. Defences include Secure Boot, firmware version monitoring, measured boot with remote attestation, and physical supply-chain controls.

### Kernel exploit

A kernel exploit takes advantage of a flaw in kernel code, such as a use-after-free (using memory after it has been released, which can be manipulated to execute attacker code) in a device driver. The attacker starts with an ordinary user process and ends with kernel privileges. With those privileges they can disable security agents, read any file, and bypass permission checks entirely.

This is the strongest argument for reducing the kernel's exposed surface: fewer drivers and fewer kernel interfaces mean fewer opportunities. It is also why modules such as [[Principle-of-Least-Privilege]] and [[Attack-Surface]] matter at the host level, not just in application code.

### Misconfigured service

A misconfigured service needs no exotic exploit. Suppose a backup agent runs as root and accepts commands from the network without authentication, because the default configuration was never changed. An attacker on the same network can instruct it to copy arbitrary files into an accessible location. The service is doing exactly what it was told, but its privilege and exposure make that behaviour dangerous.

The same class includes services bound to all interfaces when they should listen only on localhost, services with world-writable configuration files, and databases with default empty passwords. Each is a boundary mistake, not a code bug.

### Phishing user

Phishing targets the top of the stack. A staff member receives a convincing email, enters their credentials at a lookalike site, and the attacker now holds a valid account. The system sees nothing abnormal: the login uses the right username and password from a plausible location.

The consequence depends entirely on what that account can reach. If it is a standard user, the damage may be limited to that person's files. If it is a domain administrator account, the attacker inherits control of many hosts. This is why [[Principle-of-Least-Privilege]] and [[Separation-of-Duties]] are as important as any technical filter.

> [!important]+ The common thread
>
> None of these four examples requires the attacker to defeat every layer. Each attacks one layer and then rides the trust relationship upward.

## Seeing the stack on a real host

The following commands reveal parts of the stack on a Linux host. They are read-only and safe to run in a lab. Illustrative output is labelled; your values will differ.

The `uname` command prints kernel information. The `-a` flag means "all".

```bash
# Example output on Ubuntu 24.04 (illustrative)
uname -a
# Linux lab-host 6.8.0-45-generic #45-Ubuntu SMP PREEMPT_DYNAMIC
# Fri Aug 30 15:22:00 UTC 2026 x86_64 GNU/Linux
```

Reading it left to right: the kernel name is Linux, the hostname is lab-host, the kernel release is 6.8.0-45-generic, the build identifier follows, the date is the build date, and the architecture is x86_64. The kernel release matters because security fixes are tied to specific versions; tracking it is part of [[Introduction-to-Patch-Management]].

The `lscpu` command summarises the CPU, including virtualisation support in its feature flags. It is read-only and needs no privileges.

```bash
lscpu | grep -E 'Model name|Architecture|Flags' | head -n 1
# Example output (illustrative, truncated)
# Architecture: x86_64
# Model name: Intel(R) Core(TM) i5-1035G1 CPU @ 1.00GHz
```

`dmidecode` reads firmware tables (DMI/SMBIOS, metadata that describes the hardware). Showing the BIOS section requires root because firmware data can be sensitive.

```bash
sudo dmidecode -t bios
# Example output on a lab VM (illustrative)
# BIOS Information
#   Vendor: American Megatrends Inc.
#   Version: 2.05
#   Release Date: 12/11/2020
```

The `-t bios` flag selects only BIOS/UEFI information. This is how you learn the firmware version before checking vendor advisories; outdated firmware is a real risk described later in [[Firmware-Updates]].

`systemctl` inspects services managed by systemd (the init system and service manager on most modern Linux distributions). Listing active services shows what is running with what description.

```bash
systemctl list-units --type=service --state=running --no-pager
# Example output (illustrative, abbreviated)
# UNIT                     LOAD   ACTIVE SUB     DESCRIPTION
# cron.service             loaded active running Regular background program processing daemon
# ssh.service              loaded active running OpenBSD Secure Shell server
```

On Windows, the equivalent inspection uses PowerShell. `Get-LocalUser` lists local accounts, and the `sc` command queries a service's configuration, including the account it runs as.

```powershell
# Windows 11 23H2 / Windows Server 2022, PowerShell 7 (illustrative output)
Get-LocalUser | Select-Object Name, Enabled, LastLogon
# Name        Enabled LastLogon
# ----        ------- ---------
# Administrator   True 11/22/2026 09:14
# labuser         True 11/23/2026 08:02

sc.exe qc sshd
# Example output (illustrative)
# SERVICE_NAME: sshd
#   START_TYPE : 2   AUTO_START
#   SERVICE_START_NAME : LocalSystem
```

`SERVICE_START_NAME` is the key field: it tells you the privilege context of that service. Seeing `LocalSystem` for a service that does not need it is a least-privilege violation. These commands are the starting point for the hardening work in Module 2.

To see which accounts and groups your own process inherits, use `id` on Linux:

```bash
id
# Example output (illustrative)
# uid=1001(labuser) gid=1001(labuser) groups=1001(labuser),27(sudo)
```

This shows the effective user ID, primary group, and supplementary groups. Group membership such as `sudo` or `docker` is effectively a privilege, because Docker group membership can often be turned into root access on the host. Auditing groups is part of [[User-Account-Hardening]].

> [!warning]+ Read-only versus changing commands
>
> Everything above only reads state. Commands that change services, accounts, or firmware settings can cause outages or lock you out. In a lab, take a snapshot first and keep a rollback path. In production, use a tested change process.

## Trust, attack paths, and why the model matters

The stack model also explains how attacks move. An attacker rarely "breaks in" at the exact layer they care about. They enter wherever entry is easiest, then move toward the valuable layer.

```mermaid
flowchart TD
    PHISH["Phishing email to a user"] --> CRED["Valid credentials obtained"]
    CRED --> LOGIN["Interactive login succeeds"]
    EXPLOIT["Unpatched service flaw"] --> SHELL["Code execution as service account"]
    SHELL --> PRIV["Privilege escalation to kernel or admin"]
    PRIV --> DISABLE["Security agent disabled and logs cleared"]
    DISABLE --> DATA["Data read, modified, or encrypted"]
    LOGIN --> DATA
```

Two paths converge on the same goal. The phishing path starts at the human layer; the exploit path starts at an application service. Both become dangerous because the layers below grant authority: the login is accepted, the service has excessive privilege, and the logging system can be altered by the same account that uses it.

This picture is the seed of [[Threat-Modeling-Fundamentals]], which adds assets, adversaries, and trust boundaries, and of [[Attack-Surface]], which asks how many entry points exist at each layer.

## Advanced considerations

Three ideas become important later and are worth flagging now.

First, virtualisation adds another stack layer. A hypervisor (software that creates and runs virtual machines) sits below the guest operating system. A compromised hypervisor can observe every guest, so cloud security depends heavily on hypervisor isolation. This is a direct extension of the same trust rule.

Second, the stack is not strictly linear in real systems. Firmware can update itself from the operating system, applications can load kernel drivers, and cloud control planes can modify hosts remotely. These are cross-layer paths, and they are exactly where careful boundary design is needed; see [[Security-Boundaries-and-Trust-Boundaries]].

Third, not every layer is equally observable. You can easily list processes and files; you cannot easily inspect firmware or verify that a kernel has not been modified at runtime. Security programmes spend effort where observation is cheap, which is why lower-layer threats are often under-detected. Mature organisations add measured boot, hardware attestation, and independent telemetry to close that gap.

## Summary

A computer system is a ladder of trust: hardware supports firmware, firmware supports the kernel, the kernel supports userspace and applications, and applications serve users and data. Trust flows upward, so compromise at a lower layer defeats higher controls. The four examples — firmware rootkit, kernel exploit, misconfigured service, and phishing user — show the same pattern at different heights. The commands in this note let you inspect several layers directly, which is the first step toward defending them.

## References

- [NIST SP 800-12 Rev. 1: An Introduction to Information Security](https://doi.org/10.6028/NIST.SP.800-12r1) — National Institute of Standards and Technology, June 2017. Accessed 2026-11-23.
- [NIST SP 800-160 Vol. 1: Systems Security Engineering](https://doi.org/10.6028/NIST.SP.800-160) — National Institute of Standards and Technology, 2016. Accessed 2026-11-23.
- [UEFI Specification](https://uefi.org/specifications) — UEFI Forum, current version. Accessed 2026-11-23.
- [NIST SP 800-147B: BIOS Protection Guidelines for Servers](https://doi.org/10.6028/NIST.SP.800-147B) — National Institute of Standards and Technology, 2014. Accessed 2026-11-23.
- [The Protection of Information in Computer Systems](https://web.mit.edu/Saltzer/www/publications/protection/) — J. H. Saltzer and M. D. Schroeder, Proceedings of the IEEE, 63(9), 1975. Accessed 2026-11-23.
- [systemd.service manual page](https://www.freedesktop.org/software/systemd/man/latest/systemd.service.html) — freedesktop.org, current. Accessed 2026-11-23.
