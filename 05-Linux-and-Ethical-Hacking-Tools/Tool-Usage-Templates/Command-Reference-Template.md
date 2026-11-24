---
title: Command Reference Template
aliases:
  - Command Reference Template
  - Command Guide Template
tags:
  - template
  - command-reference
  - linux
  - ethical-hacking
type: template
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Command Reference Template

> [!info]+ Key idea
> A command reference explains individual commands with precision: exact syntax, every important option, required privileges, expected output, a worked example, likely errors, and the security meaning of the command. This template turns that list of requirements into a reusable structure with realistic filled text.

> [!warning]+ Authorized scope
> All examples in a command reference must be framed for authorized labs. Use local VMs, private address ranges, intentionally vulnerable applications, prepared captures, and generated test data. Never present a command against a public target as a normal example.

## 1. Purpose of this template

A tool overview answers what a tool is. A command reference answers how to drive it. The two notes serve different reading modes. A learner consults the overview while deciding whether a tool fits a task, and consults the command reference while actually typing. Because the reader is mid-action, the command reference must be accurate, scannable, and honest about risk.

This template follows the command documentation rules of the domain. For every important command it records purpose, syntax, each important option, required privileges, expected output, a practical example, common errors, security implications, verification steps, and related commands. It also requires an assumed version, because flags are the part of a tool most likely to change between releases. Commands that could affect real systems are clearly separated from lab-only commands.

The template is deliberately strict about output. Invented output teaches the wrong lesson because a beginner will trust it. Where you have not run a command, mark the output as illustrative and say what was not tested. This habit is one of the habits that separate a trustworthy textbook from a collection of copied tutorials.

## 2. When to use this template

Use this template for a note whose main subject is one command or a tight family of commands. Examples include `nmap -sV`, `tcpdump -i`, `hashcat -m`, `tshark -Y`, `sqlmap -u`, and a Bash builtin such as `read`. Use it also for a group note such as "Nmap Host Discovery Commands" when every command in the group shares a syntax pattern.

Do not use it for a whole tool. A note covering every option of Wireshark belongs in an overview or a dedicated feature note, written with [[Tool-Overview-Template]]. Do not use it for a lab; labs need the twenty-one sections of [[Practical-Lab-Template]]. If the note is mostly narrative explanation of why a protocol behaves a certain way, it is a concept note, not a command reference.

## 3. The template structure

The block below is a complete worked skeleton. It uses `nmap -sV` as the worked command so the fields contain realistic text. Keep the headings and order, replace the concrete values with your command's facts, and never leave a field blank.

```text
# <tool> <command> Command Reference

> [!info]+ Key idea
> <One sentence naming the command and the single job it performs.>

> [!warning]+ Authorized use only
> Run this command only against systems you own or have written permission to
> test, such as a local VM on 192.168.56.0/24.

## 1. Purpose
<What the command does and why a learner would use it. Two short paragraphs.>

## 2. Assumed versions and scope
Tool version: <for example Nmap 7.95>
Operating system: <Ubuntu 24.04 or Kali 2025.x>
Privileges: <ordinary user, sudo, or root>
Lab range used in examples: 192.168.56.0/24

## 3. Syntax
<command> [required-argument] [optional-flags] <target>

## 4. Options
| Option | Long form | Meaning | Notes |
| <flag> | <name> | <one sentence> | <constraint or risk> |

## 5. Required privileges and why
<Explain why root or sudo is needed, or why it is not.>

## 6. Worked example
<The exact command line, with a sentence explaining each argument.>

## 7. Expected output
<Describe the structure of the output. If you show text, label it illustrative.>
Illustrative output only, not captured during the writing of this note:
<short realistic excerpt>

## 8. Verification
<How to confirm the command did what was intended, using a second command.>

## 9. Common errors
| Message or symptom | Cause | Fix |

## 10. Security implications
<What the command reveals, what it sends on the wire, and who can detect it.>

## 11. Safe lab variant
<The least intrusive form of the command for a shared teaching lab.>

## 12. Related commands
<List two or three commands with one line each.>

## References
<Five to ten primary sources with title, organisation, URL, version or date,
and the line Accessed 2026-11-25.>
```

## 4. How to fill each section

### 4.1 Purpose, versions, and syntax

Open with two short paragraphs. The first names the command and its single job. The second explains why a learner would reach for it, using a concrete situation such as confirming that a service on a lab VM is reachable before testing it. Avoid a long list of features here; the options table does that work.

The versions section is short but compulsory. Write the tool version, the operating system, and the privilege level. State the lab range used in examples so a reader never mistakes an example for a scan of the internet. Syntax is a single line showing required arguments in angle brackets and optional ones in square brackets. Explain the notation the first time you use it in the domain, because a beginner may not know that angle brackets are placeholders rather than literal characters.

### 4.2 Options

Use a table because the information is genuinely comparative. Choose the options that matter for the command's job, typically five to twelve. Each meaning is one sentence in plain English. The notes column is where you record constraints: an option that needs root, one that is noisy, one that changes between versions, or one that can crash a fragile service. Do not document every flag from the manual; a learner cannot retain that and the manual is always available.

### 4.3 Privileges and worked example

Required privileges are a security topic, not an administrative detail. Explain why root is needed, for example because a raw socket is required to craft packets, or why a normal user is sufficient because the command only reads local files. The worked example is one exact command line followed by a sentence per argument. Keep it copyable. If the example writes a file, name the file and say where it appears.

### 4.4 Output and verification

Describe output structure first, then show a short excerpt. If you did not run the command, write the words "illustrative output only" directly above the block and add a sentence in the note stating what was not tested. Verification means a second command that confirms the first one worked, such as listing the output file or counting lines in a result set. A command reference without verification teaches typing rather than checking.

### 4.5 Errors, security meaning, and safe variant

The error table lists the exact message or symptom, the cause, and the fix. Beginners search by error text, so use realistic strings. Security implications explain what information the command exposes, what it transmits, and how a defender might see it. The safe lab variant is the least intrusive form of the command, for example a slower timing template or a narrower port set, so a reader working in a shared teaching environment does not disturb other machines.

### 4.6 Related commands

End with two or three related commands and one sentence for each. This is the main linking point to other command references and to [[Troubleshooting-Guide-Template]]. Keep the list short on purpose.

## 5. Worked example

The excerpt below shows how the purpose, syntax, options, and example sections look when filled for `nmap -sV`. It is illustrative text written for this template.

```text
## 1. Purpose
The -sV option probes open ports to determine which service and version is
listening on each one. A learner uses it after a port scan has found open
ports, because a port number alone does not tell you which software is running.

## 3. Syntax
nmap -sV [other options] <target>

## 4. Options
| Option | Long form | Meaning | Notes |
| -sV | --version | Probe open ports for service and version | Slower than a plain scan |
| --version-intensity | --version-intensity <level> | Set probe depth from 0 to 9 | Higher means more traffic |
| -p | --ports | Limit which ports are probed | Reduces scan time and noise |

## 6. Worked example
nmap -sV -p 22,80,443 192.168.56.10
This probes only ports 22, 80 and 443 on one lab host. The target is a private
address in the lab range, not a public system.
```

Every option in the excerpt is explained in a sentence and the example stays inside the lab range. That is the standard to hold across the whole reference.

## 6. Common mistakes to avoid

The most common mistake is copying the entire manual into the note. A reference that repeats everything is harder to use than the manual itself. Another mistake is showing output without labelling it as illustrative. A third is forgetting privileges, so a reader runs a raw-socket command as an ordinary user and blames the tool. A fourth is using public addresses in examples, which quietly teaches unsafe habits. Finally, do not skip verification; a command that appears to work but writes to the wrong path is a common source of confusion.

## 7. Safety and ethics reminder

Every command reference must state that the examples are for authorized labs. Repeat the private ranges and the rule that generated data is used rather than real credentials. Where a command can cause denial of service, place a warning directly beside it and give a gentler alternative. Link to [[Practical-Lab-Template]] for the exercise that follows the reference and to [[Tool-Overview-Template]] for the conceptual background.

## Adapting a command reference across tool families

Not every command reference fits the same shape. A useful way to adapt the template is to classify the command by what it does. Read-only commands such as a version query or a file listing need a short security section because they reveal little and change nothing. Probe commands such as a scan or a version detection send packets and need a full detection discussion. State-changing commands such as a configuration write or a service restart need a rollback note directly beside the worked example.

For network tools, the privilege section usually explains raw sockets or packet capture capability. A raw socket lets a program craft its own packets instead of asking the kernel to build them, which is why root is often required. For password tools, the privilege section explains why the input file must be generated and why the output must stay in the lab. For web tools, it explains which requests leave the proxy and how to keep them inside the local application. The syntax line stays the same in every case, but the notes column of the options table changes meaning. A flag that is harmless in one family may be intrusive in another, so never copy a notes column from a different tool without checking it.

When several commands share a prefix, write one reference for the family rather than one note per flag. A note about port selection options can document several related flags together because a learner chooses one of them at a time. Link the family note to the individual command notes so a reader can move between them. Keep the assumed version identical across all notes in a family, because an option that exists in one release may disappear in the next.

## Pre-save validation checklist

Before you save a command reference, confirm that every code block has a language identifier and that every important option has a one-sentence explanation in plain English. Check that privileges are stated, that the worked example uses a lab address, and that any output is labelled illustrative if you did not capture it yourself. Verify that the error table uses real message text, that verification uses a second independent command, and that the reference list ends with Accessed 2026-11-25. Finally, search the draft for public IP addresses and remove them.

## References

- Nmap Reference Guide — Nmap Project, current. https://nmap.org/book/man.html. Accessed 2026-11-25.
- Nmap man page — Nmap Project, current. https://nmap.org/man/nmap/manpage.html. Accessed 2026-11-25.
- Linux man-pages project — Linux Kernel Organization, current. https://www.kernel.org/doc/man-pages/. Accessed 2026-11-25.
- tcpdump man page — tcpdump.org, current. https://www.tcpdump.org/manpages/tcpdump.1.html. Accessed 2026-11-25.
- Wireshark tshark man page — Wireshark Foundation, current. https://www.wireshark.org/docs/man-pages/tshark.html. Accessed 2026-11-25.
- Hashcat documentation — Hashcat Project, current. https://hashcat.net/wiki/. Accessed 2026-11-25.
- Kali Linux Documentation — Offensive Security, current. https://www.kali.org/docs/. Accessed 2026-11-25.
- OWASP Testing Guide v4 — OWASP, 2014. https://owasp.org/www-project-web-security-testing-guide/. Accessed 2026-11-25.
