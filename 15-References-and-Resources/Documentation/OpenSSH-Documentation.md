---
title: OpenSSH Documentation
module: References and Resources
category: Tool Documentation
resource_type: official-documentation
difficulty: Beginner to Intermediate
status: ACTIVE
last_verified: 2026-11-27
tags:
  - references
  - official-documentation
  - openssh
  - ssh
  - remote-access
url: https://www.openssh.com/manual.html
related_modules:
  - "02-System-Security"
  - "03-Network-Security"
  - "05-Linux-and-Ethical-Hacking-Tools"
  - "06-Operating-System-Security"
  - "11-Identity-and-Access-Management"
  - "15-References-and-Resources"
---

# OpenSSH Documentation

> [!info]+ Key idea
>
> The OpenSSH manual pages define remote access commands, daemon behaviour, configuration files, and key handling. This note explains where to find them and which pages matter for secure remote access labs.

> [!note]+ Observed redirect
>
> `https://www.openssh.com/manual.html` redirected to `https://www.openssh.org/manual.html` during a direct fetch on 2026-11-27. The OpenBSD manual site at `https://man.openbsd.org/` was also reached. Both are official sources.

## Introduction

OpenSSH is a suite of programs for secure remote login, file transfer, and tunnelling. It is developed as part of the OpenBSD project, with a portable version maintained for other systems. The documentation consists mainly of manual pages, release notes, and a small set of explanatory pages.

A learner meets OpenSSH early in system security work. It is used to administer lab machines, copy files, and forward ports. Because it handles authentication and encryption, it also appears in cryptography and identity lessons.

The manual pages are precise and compact. This note explains how to read them and which ones to open for a given task. It does not replace the SSH cheat sheet in `15-References-and-Resources/Cheat-Sheets/`.

## Reference record

| Field | Value |
|---|---|
| Official organization | OpenBSD project and OpenSSH developers |
| Documentation name | OpenSSH manual pages, release notes, and project documentation |
| Official URL | https://www.openssh.com/manual.html |
| Purpose | Document SSH clients, server daemon, configuration files, key tools, and security behaviour |
| Main sections | User commands, daemon, configuration files, key formats, release notes, security pages |
| Important technical topics | Key generation, host keys, known hosts, authorized keys, agent, forwarding, configuration |
| Version information | OpenSSH release numbers; portable releases track the upstream version with packaging differences |
| Target audience | System administrators, security learners, developers, identity engineers |
| Recommended starting point | Project manual index, then the `ssh` and `ssh-keygen` pages |
| Related vault modules | `02-System-Security`, `03-Network-Security`, `05-Linux-and-Ethical-Hacking-Tools`, `06-Operating-System-Security`, `11-Identity-and-Access-Management`, `15-References-and-Resources` |
| Known limitations | Manual style is terse; configuration options are numerous; platform paths differ |
| Last verified | 2026-11-27 |

## Main sections

### User commands

The manual index links to the main programs. `ssh` starts an encrypted remote session. `scp` copies files. `sftp` provides an interactive file transfer session. `ssh-keygen` creates and manages keys. `ssh-agent` and `ssh-add` manage private keys in memory.

### Daemon

`sshd` is the server process. Its manual page documents startup options and signal handling. The companion configuration page defines every directive.

### Configuration files

`ssh_config` controls the client. `sshd_config` controls the server. The pages list each directive with its default and effect. A learner should read them before changing a lab server, because a wrong directive can prevent access.

### Key formats and files

The documentation explains private keys, public keys, host keys, `known_hosts`, and `authorized_keys`. These files are central to how SSH establishes trust. A learner should understand their roles before troubleshooting a connection.

### Release notes and security pages

The project publishes release notes and security information. These describe fixes and changes that may affect configuration. A learner should check them when a behaviour changes after an update.

## Important technical topics

### Host keys and known hosts

SSH authenticates the server to the client using a host key. The client records the server key in a `known_hosts` file. If the key changes unexpectedly, the client warns. The manual explains how host key checking works. A learner should never disable host key checking in a lab just to remove a warning. Investigate the change instead.

### User keys and authorized keys

A user authenticates with a key pair. The private key stays with the user. The public key is placed in `authorized_keys` on the server. The `ssh-keygen` manual explains key generation and formats. Use a synthetic passphrase and synthetic key names in labs.

### Configuration

The client and server configuration files support many options. A learner should focus on a small set first: identity file, user, port, and host alias on the client; port, authentication methods, and permitted users on the server. Read the manual page for any option you change.

### Forwarding and agents

SSH supports port forwarding and agent forwarding. These features are powerful and easy to misuse. The manual states the risks. A learner should keep forwarding disabled unless the lab specifically requires it.

```text
https://www.openssh.com/manual.html
https://www.openssh.org/manual.html
https://man.openbsd.org/
```

These three addresses are the official documentation entry points observed on 2026-11-27.

## Navigating the documentation

The following diagram shows a safe route from a task to a documented option.

```mermaid
flowchart TD
  A["Remote access task"] --> B["Open the manual index"]
  B --> C["Choose client or server page"]
  C --> D["Read the option description"]
  D --> E["Check security notes"]
  E --> F["Apply in a local lab"]
  F --> G["Verify the connection"]
  G --> H["Record version and option"]
```

The security note step matters. Many SSH options trade convenience for risk. A learner who reads only the syntax may enable a behaviour they did not intend.

A practical sequence for a learner setting up key-based login in a lab looks like this. Open the manual index. Read the `ssh-keygen` page. Generate a key pair with a synthetic name. Read the `authorized_keys` explanation. Place the public key on a lab server. Connect and observe the result.

```text
1. Read ssh-keygen documentation
2. Generate a synthetic key pair
3. Read the authorized_keys explanation
4. Configure a lab server
5. Connect and record the result
```

No command output is fabricated because it depends on your lab. The documentation supplies the rules; the lab supplies the evidence.

## Important pages for practical implementation

| Page | What it gives you | When to use it |
|---|---|---|
| Manual index | Links to all OpenSSH manuals | Starting a task |
| `ssh` | Client options and behaviour | Connecting to a lab host |
| `sshd` | Server process behaviour | Running a lab server |
| `ssh_config` | Client configuration directives | Simplifying repeated connections |
| `sshd_config` | Server configuration directives | Hardening a lab server |
| `ssh-keygen` | Key generation and formats | Key-based authentication labs |
| Release notes | Fixes and changes | Understanding version differences |

> [!warning]+ Authorized systems only
>
> Use SSH against systems you own or have explicit permission to test. Do not scan or attempt login on systems you do not control. Keep lab keys separate from production keys.

## Practical example

A learner wants to confirm the effect of disabling password authentication on a lab server. Read the `sshd_config` manual page for the relevant directive. Snapshot the lab machine. Change the directive. Restart the service. Connect with a key and then attempt a password login. Record both results.

```text
1. Read the directive in the manual
2. Snapshot the lab server
3. Change one directive
4. Test key login
5. Test password login
6. Record both results
```

The expected result depends on the configuration. No output is invented. A backup access method prevents a locked-out lab.

## Target audience and prerequisites

The manual pages suit learners who know basic Linux commands and networking. A complete beginner should read `05-Linux-and-Ethical-Hacking-Tools` material first. Security learners benefit from prior study of public key cryptography in `04-Cryptography`.

## Reliability and limitations

OpenSSH documentation is a primary source maintained by the developers. Its limitation is style. Pages are terse and assume familiarity with system administration. The man pages at `man.openbsd.org` provide the same text in a consistent format.

Platform differences matter. Paths for configuration files and service management differ between systems. The manual describes the software; the platform documentation describes where files live on a specific system.

## Recommended starting point

Open the manual index. Read the `ssh` page, then the `ssh-keygen` page. Generate a synthetic key pair in a lab and use it to connect to a local server. Record the command and the version. Then read the two configuration pages to understand where defaults come from.

For protocol rules, read the SSH RFC note listed in `[[RFC-Index]]`. For host hardening, read `[[CIS-Documentation]]`.

## Related vault notes

- [[OpenSSL-Documentation]] — the cryptography toolkit behind encrypted transport.
- [[Linux-Documentation]] — the platform where OpenSSH is commonly used.
- [[Wireshark-Documentation]] — used to observe the encrypted session at the network level.
- [[00-Documentation-Index]] — the entry point for this folder.

Use path text for modules outside this domain. Write `02-System-Security/` as a folder reference rather than an Obsidian wiki link.

## Questions learners ask

Which host is official, openssh.com or openssh.org? Both appeared during verification. The `.com` address redirected to `.org`. Record the final address.

Should I disable host key checking in a lab? No. A warning means something changed. Investigate it. Disabling the check hides a real security signal.

Where is the configuration file on my system? The manual names the file. The platform documentation gives the path for your distribution or operating system.

## Common mistakes

The first mistake is disabling host key checking to remove a warning. The warning exists because the server identity changed. The correct response is to investigate. The manual explains how host keys establish server identity.

The second mistake is reusing a production private key in a lab. A key used in a lab can be copied or exposed. Generate a separate synthetic key pair for each lab environment.

The third mistake is enabling agent forwarding without a reason. Agent forwarding lets a remote host use your local agent. The manual states the risk. A learner should leave it disabled unless a specific lab requires it.

The fourth mistake is confusing the two configuration files. `ssh_config` controls the client. `sshd_config` controls the server. Changing the wrong file produces no effect and a confusing troubleshooting session.

## Practice plan

A learner can build skill with a short routine. Read the manual page for one command. Identify one option you have not used. Apply it in a lab between two local machines. Record the command and the result.

For security study, use this order. Start with `ssh` and basic connection options. Move to `ssh-keygen` and key pairs. Then read the host key and known hosts material. Next study the two configuration files. Finish with forwarding, which is the most powerful and easiest to misuse feature.

Pair the key work with `[[OpenSSL-Documentation]]`. The two tools use related cryptographic ideas. Understanding a key pair once makes both easier.

Pair the configuration work with `[[Wireshark-Documentation]]`. A capture shows which algorithms were negotiated. The manual explains the options that control that negotiation.

Always keep a backup access method when changing a server configuration. A wrong directive can prevent login. Snapshot the lab machine before editing `sshd_config`.

## Deep dive: four areas of the manual

### Key generation and formats

The `ssh-keygen` page documents key types, sizes, passphrases, and output formats. A learner should read the description before choosing options. A synthetic passphrase and a descriptive synthetic filename make lab keys easy to identify.

The manual also describes how a public key is represented in `authorized_keys`. Options on a key line can restrict what that key may do. A learner can create one restricted key and test the restriction in a lab. This is a concrete lesson in least privilege.

### Host keys and trust

A server presents a host key. The client records it in a known hosts file. If the key changes, the client warns. The manual explains the files and the checking behaviour. A learner should investigate a warning rather than remove the stored entry.

Pair this with `[[OpenSSL-Documentation]]`. Both tools rely on key pairs and trust decisions. Understanding one makes the other easier.

### Configuration layers

A client reads configuration from several locations. A command-line option may override a file setting. The `ssh_config` manual page states the order. A learner who does not know the order may change a file and see no effect.

The `sshd_config` page lists server directives and defaults. Change one directive at a time. Keep a backup access method and a snapshot before editing.

### Forwarding risks

Port forwarding and agent forwarding are powerful features. The manual describes both and states the risks. Agent forwarding can let a remote host use a local agent. A learner should leave it disabled unless a lab specifically needs it.

For protocol background, read the SSH RFC note reachable from `[[RFC-Index]]`. For host hardening, read `[[CIS-Documentation]]`.

## Verification record and scope

The project manual address was reached on 2026-11-27 and redirected to the `.org` host recorded in the references. The OpenBSD manual site was reached directly. Both are official sources for the same manual text.

Verification here means the addresses were reached. It does not mean every manual page was rechecked. A learner who needs exact option syntax should open the relevant page on the official site.

No OpenSSH version is asserted in this note. The project publishes releases with different defaults. A learner should check the installed version in the lab and record it beside any configuration note. Portable builds may differ in packaging from the OpenBSD original.

The manual describes the software. It does not describe where configuration files live on a particular operating system. Use the platform documentation in this folder for those paths. Protocol background belongs in the SSH RFC note reachable from `[[RFC-Index]]`.

## Scope and limitations

The manual describes the software. It does not describe operating system integration. Service management, firewall rules, and account policy differ between systems. Use the platform documentation for those subjects.

A correct configuration can still fail for external reasons. Name resolution, routing, and firewall rules affect a connection. The manual explains the software behaviour. It cannot explain a network problem outside the tool.

Some options trade convenience for risk. The manual states the risk, but the decision belongs to the reader. A learner should be able to explain why an option is enabled before enabling it in a lab.

The manual changes between releases. A learner should check the installed version and record it. Old guides may describe options that have been renamed or removed.

For the protocol behind the tool, use the SSH RFC note reachable from `[[RFC-Index]]`. For host hardening, use `[[CIS-Documentation]]`. For observing a connection, use `[[Wireshark-Documentation]]`.

## Final note on study order

A learner should not begin with the advanced options. The basic connection, key generation, and two configuration files cover most lab work. Once those are comfortable, the forwarding options become easier to understand because their risks are clear.

Keep a short record for each lab session. Write the client command, the server directive you changed, the result, and the OpenSSH version. That record becomes a personal reference more useful than a copied command list.

When a connection fails, work from the outside in. Check networking first. Then check the server process and its logs. Then check keys and configuration. The manual gives the rules for each layer. Following this order prevents the common mistake of changing a configuration file when the network is the real problem.

## References

- [OpenSSH manual index](https://www.openssh.com/manual.html) — OpenSSH project. Redirected to `openssh.org/manual.html` on 2026-11-27.
- [OpenSSH manual final address](https://www.openssh.org/manual.html) — OpenSSH project. Redirect target recorded on 2026-11-27.
- [OpenBSD manual pages](https://man.openbsd.org/) — OpenBSD project. Accessed 2026-11-27.
