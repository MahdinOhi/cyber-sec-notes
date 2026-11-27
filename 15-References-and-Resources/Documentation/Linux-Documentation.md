---
title: Linux Documentation
module: References and Resources
category: Platform Documentation
resource_type: official-documentation
difficulty: Beginner to Advanced
status: ACTIVE
last_verified: 2026-11-27
tags:
  - references
  - official-documentation
  - linux
  - kernel
  - man-pages
url: https://www.kernel.org/doc/html/latest/
related_modules:
  - "01-Networking-Fundamentals"
  - "02-System-Security"
  - "04-Cryptography"
  - "05-Linux-and-Ethical-Hacking-Tools"
  - "06-Operating-System-Security"
  - "15-References-and-Resources"
---

# Linux Documentation

> [!info]+ Key idea
>
> Linux documentation comes from two main official sources: the Linux kernel documentation for internals and interfaces, and the Linux man-pages project for commands, system calls, and configuration files. This note explains which source answers which question.

> [!note]+ Two sources, two purposes
>
> Kernel documentation explains how the operating system kernel works. Man pages explain how to call and configure it. A learner writes a command with the man pages and understands the behaviour behind it with the kernel documentation.

## Introduction

Linux is an operating system kernel with a large surrounding ecosystem. The kernel project publishes documentation alongside its source code. The Linux man-pages project documents the user-visible interface: commands, system calls, library functions, and special files. Distribution maintainers also publish their own documentation for installation and administration.

Beginners often start with a tutorial site and never reach the official sources. That is a mistake for security work. A command flag may behave differently across distributions. A system call may have security implications that a short tutorial omits. The official pages give the precise definition.

This note covers the official documentation sets, not third-party wikis. It points to the kernel documentation at `kernel.org` and to the man pages at `man7.org`. Both were fetched successfully on 2026-11-27.

## Reference record

| Field | Value |
|---|---|
| Official organization | Linux kernel community and the Linux man-pages project |
| Documentation name | Linux Kernel Documentation and Linux man-pages |
| Official URL | https://www.kernel.org/doc/html/latest/ |
| Purpose | Document kernel interfaces, internals, system calls, commands, and configuration files |
| Main sections | Kernel admin guide, developer guide, core API, security docs, networking docs, man-pages sections 1 to 9 |
| Important technical topics | System calls, permissions, namespaces, cgroups, networking, filesystems, device drivers, security modules |
| Version information | Kernel documentation follows kernel releases; `latest` tracks the development tree; man-pages has its own release versions |
| Target audience | System administrators, kernel developers, security learners, forensic analysts |
| Recommended starting point | Open a man page for a command you use, then open the kernel security guide for the concept behind it |
| Related vault modules | `01-Networking-Fundamentals`, `02-System-Security`, `04-Cryptography`, `05-Linux-and-Ethical-Hacking-Tools`, `06-Operating-System-Security`, `15-References-and-Resources` |
| Known limitations | `latest` may include unreleased features; distribution behaviour differs; kernel docs assume technical background |
| Last verified | 2026-11-27 |

## The Linux kernel documentation

The kernel documentation home at `https://www.kernel.org/doc/` and the rendered HTML pages at `https://www.kernel.org/doc/html/latest/` were both fetched successfully. The HTML version is easier to read. The `latest` path tracks the current development documentation, so it may describe features not yet present in a stable distribution kernel.

The documentation is organized into guides. The admin guide covers installation, boot parameters, system administration, and security. The developer guide explains contribution rules and development tools. The core API guide describes kernel interfaces for driver authors. Architecture-specific guides describe hardware details. The security guide was fetched at `https://www.kernel.org/doc/html/latest/security/` and covers kernel security features and hardening options.

The networking guide describes the network stack. It is useful for a learner in `01-Networking-Fundamentals` who wants to see how a packet moves through the kernel. The filesystems guide explains the virtual file system layer and specific filesystems. The process guide explains scheduling and memory management.

A learner does not need to read these guides in order. Pick the guide that matches your current question. For security work, the security guide and the admin guide are the best starting points.

## The Linux man-pages project

The man pages at `https://man7.org/linux/man-pages/` were fetched successfully. They are organized into numbered sections. The table below explains the sections that matter most.

| Section | Content | Example use |
|---|---|---|
| 1 | User commands | Understanding `grep`, `ssh`, or `find` |
| 2 | System calls | Understanding `open`, `execve`, or `setuid` |
| 3 | C library functions | Understanding `malloc`, `socket`, or `getaddrinfo` |
| 4 | Special files | Understanding device and pseudo files |
| 5 | File formats and configuration | Understanding `/etc/passwd` or configuration syntax |
| 6 | Games and demos | Rarely relevant to security study |
| 7 | Miscellaneous conventions | Understanding capabilities, namespaces, or pipes |
| 8 | Administrative commands | Understanding `mount`, `iptables`, or `useradd` |
| 9 | Kernel routines | Kernel developer reference |

A page title includes the section number in parentheses, such as `open(2)`. That notation is precise. It tells you whether the subject is a shell command, a system call, or a library function. Confusing the sections is a common beginner error.

Each man page has a standard structure. The name gives the purpose. The synopsis gives the syntax. The description explains behaviour. Options or parameters are listed next. Return values, errors, files, and notes follow. The see also section points to related pages. The history and standards sections give context.

## Important technical topics

### Permissions and access control

Linux permissions are a core security topic. The man pages explain how file modes, ownership, and special bits work. Kernel documentation explains the underlying credentials and capability model. A learner in `06-Operating-System-Security` should read both. The man page gives the practical rule. The kernel guide explains why the rule exists.

### System calls

A system call is the interface between a user program and the kernel. The man pages in section 2 document each call, its arguments, and its errors. Security work often depends on this level. For example, understanding how a program requests privileges requires reading the relevant system calls.

### Namespaces and containers

Namespaces are a kernel feature that isolates system resources. They underpin containers. The man pages and kernel documentation explain each namespace type. This topic connects to `Docker-Documentation` and `Kubernetes-Documentation` in this folder.

### Networking

The kernel networking documentation and man pages together describe sockets, packet processing, and network configuration. A learner using Wireshark benefits from knowing where capture and filtering happen in the system.

### Security modules and capabilities

Kernel security modules such as SELinux and AppArmor add mandatory access control. Capabilities divide root privileges into smaller units. The kernel security guide introduces these features. Distribution documentation gives the practical configuration.

## Navigating the documentation

The following diagram shows how to move from a command to the concept behind it.

```mermaid
flowchart TD
  A["Question about Linux behaviour"] --> B{"User command or kernel concept"}
  B -->|User command| C["Open the man page section 1 or 8"]
  B -->|Kernel concept| D["Open kernel documentation"]
  C --> E["Read synopsis and description"]
  D --> F["Read the relevant guide"]
  E --> G["Test in an isolated lab"]
  F --> G
  G --> H["Record version and distribution"]
```

The final step matters because Linux behaviour varies. A note that records only the command is incomplete. Record the distribution and kernel version when a detail matters.

A practical sequence for a learner studying file permissions looks like this. Open a man page for the command that changes permissions. Read the synopsis and the description. Open the kernel documentation on credentials or security. Then create a test file in a lab directory and observe what changes.

```bash
man 1 chmod
man 2 open
```

The first command opens the user command page. The second opens the system call page. Both are local man pages on most Linux systems. The online man pages at `man7.org` are the authoritative published version when local pages are absent or outdated.

## Important pages for practical implementation

| Page | What it gives you | When to use it |
|---|---|---|
| `https://www.kernel.org/doc/html/latest/` | Rendered kernel documentation | Kernel concepts and internals |
| `https://www.kernel.org/doc/html/latest/security/` | Kernel security guide | Hardening and security features |
| `https://man7.org/linux/man-pages/` | Online man pages | Commands, system calls, and file formats |
| Kernel networking documentation | Network stack internals | Packet flow study |
| Kernel process documentation | Scheduling and memory | Advanced system study |
| Distribution documentation | Product-specific administration | Install and configure a specific distribution |

> [!warning]+ Latest is not your kernel
>
> The `latest` documentation path tracks the development tree. A feature described there may not exist in your installed kernel. Check `uname -r` in your lab and compare it with the documentation version.

## Practical example

A learner wants to understand why a process cannot read a file even though the file mode looks correct. The documentation path is short. Read the man page for the permission model. Read the kernel guide on credentials. Check the process capabilities in the lab. Then test with a new file.

```text
1. Open the relevant man page
2. Read the kernel security guide section on credentials
3. Inspect the process in an isolated lab
4. Change one variable
5. Record the before and after state
```

No command output is shown here because it depends on your system. The documentation supplies the rules; the lab supplies the observation.

## Target audience and prerequisites

The man pages are usable by beginners who know basic shell commands. Kernel documentation assumes knowledge of operating system concepts. A learner should read `02-System-Security` and `05-Linux-and-Ethical-Hacking-Tools` material before attempting advanced kernel guides.

## Reliability and limitations

The kernel documentation and man pages are primary sources. Their limitation is audience. They are written for people who already understand the system. A beginner may need a short tutorial to learn the vocabulary, then return to the official pages for accuracy.

The `latest` path is a moving target. For a stable citation, use a version-specific documentation path when available, or record the date you read the page. Distribution documentation may disagree with generic kernel documentation because distributors apply patches and defaults.

Older documentation projects are still online. Some were last updated years ago. This note does not present them as current. Prefer the kernel and man-pages sources linked here.

## Recommended starting point

Open the online man page for a command you use often. Read the synopsis and one option you have never used. Then open the kernel security guide and read one section on a feature you have heard about but do not understand. Record both in your notes with the date.

For security study, follow this order: permissions, system calls, capabilities, namespaces, networking. Each step builds on the previous one.

## Related vault notes

- [[Docker-Documentation]] — container technology built on kernel features.
- [[OpenSSH-Documentation]] — a tool documented in the same man-page style.
- [[Microsoft-Learn-Documentation]] — the equivalent platform source for Windows.
- [[00-Documentation-Index]] — the entry point for this folder.

Use path text for modules outside this domain. Write `05-Linux-and-Ethical-Hacking-Tools/` as a folder reference rather than an Obsidian wiki link.

## Questions learners ask

Are man pages the same as help pages? No. A help page is often written by the tool author for basic usage. A man page follows a formal structure and documents exact behaviour, errors, and related interfaces.

Which man page section should I read? Use section 1 for user commands, section 2 for system calls, section 5 for configuration files, and section 8 for administrative commands.

Can I rely on local man pages? Usually, but they reflect the installed version. For a current reference, use the online pages at `man7.org`.

## Common mistakes

The first mistake is treating `latest` documentation as a description of your system. The development tree may include features absent from your installed kernel. Check the kernel release in your lab before relying on a documented option.

The second mistake is confusing man page sections. A section 1 page describes a user command. A section 2 page describes a system call. A section 5 page describes a configuration file. The notation `open(2)` is precise. A learner who reads the wrong section may draw conclusions about a different interface.

The third mistake is assuming that generic Linux documentation matches a specific distribution. Distributors apply patches and defaults. Paths, service managers, and package names differ. Use distribution documentation for those details and the kernel documentation for the underlying behaviour.

The fourth mistake is skipping the notes and bugs sections of a man page. Those sections often contain the caveat that changes your decision. A function may have a known edge case. A command flag may be deprecated.

## Practice plan

A useful routine connects one command to one concept each week. Open a user command man page and read its options. Open the related system call page and identify what the command asks the kernel to do. Run the command in a lab. Inspect the result. Write a short note with the command, the section number, and the kernel version.

For security study, follow this order. Start with file permissions and ownership. Move to process inspection. Then study capabilities, which divide root privileges. Then study namespaces, which underpin containers. Finish with the networking guide. Each topic builds on the previous one.

Kernel guides are not linear tutorials. Use the table of contents and search within a guide. A learner who tries to read a guide from beginning to end usually stops before the useful section.

## Deep dive: making the two sources work together

### Anatomy of a man page

A man page follows a formal structure. The name states the subject. The synopsis gives exact syntax. The description explains behaviour. Options or parameters follow. Then come return values, errors, files, notes, and related pages. A learner should read the description and notes before the option list. The notes often contain the caveat that changes your decision.

The section number in a title is part of the identity of the page. `chmod(1)` is a command. `open(2)` is a system call. `passwd(5)` is a file format. When you cite a man page in the vault, include the section number. Without it, a reader may open the wrong page.

### Anatomy of a kernel guide

A kernel guide is not written as a tutorial. It is written as a reference for developers and administrators. Each guide has chapters with dense technical detail. The security guide, networking guide, and process guide are the most useful for this vault. A learner should search within a guide rather than reading it in order.

The `latest` path tracks development work. For a stable citation, use a version-specific path when available. If only `latest` is available, record the date you read it.

### The distribution layer

The kernel provides mechanisms. A distribution decides how those mechanisms are exposed. Service managers, default configurations, package names, and file paths differ. The kernel documentation will not tell you where a distribution stores a configuration file. Use the distribution's own documentation for that question.

This layering explains many beginner errors. A setting documented in the kernel may be overridden by a distribution default. A command may be wrapped by a distribution script. Knowing which layer you are reading prevents confusion.

### A security workflow

A practical security workflow uses both sources. Start with a man page to learn the command or interface. Move to the kernel guide to understand the mechanism. Apply one change in an isolated lab. Verify it with a command. Record the distribution, the kernel version, and the date.

For file permissions, this reveals how modes and credentials interact. For networking, it shows where filtering happens in the stack. For containers, it connects the tool to namespaces and control groups. Each example teaches the same habit: documentation first, then observation.

## References

- [Linux Kernel Documentation](https://www.kernel.org/doc/html/latest/) — Linux kernel community. Accessed 2026-11-27.
- [Linux kernel documentation home](https://www.kernel.org/doc/) — Linux kernel community. Accessed 2026-11-27.
- [Kernel security documentation](https://www.kernel.org/doc/html/latest/security/) — Linux kernel community. Accessed 2026-11-27.
- [Linux man-pages](https://man7.org/linux/man-pages/) — Linux man-pages project. Accessed 2026-11-27.
