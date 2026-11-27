---
title: Metasploit Documentation
module: References and Resources
category: Tool Documentation
resource_type: official-documentation
difficulty: Intermediate
status: ACTIVE
last_verified: 2026-11-27
tags:
  - references
  - official-documentation
  - metasploit
  - penetration-testing
  - exploitation
url: https://docs.metasploit.com/
related_modules:
  - "02-System-Security"
  - "06-Operating-System-Security"
  - "08-Penetration-Testing"
  - "14-Practical-Labs-and-CTFs"
  - "15-References-and-Resources"
---

# Metasploit Documentation

> [!info]+ Key idea
>
> The official Metasploit documentation explains the framework's module system, console, database, and payload handling. This note shows how to use it for authorized lab exercises and which pages explain each part of an engagement.

> [!warning]+ Authorized use only
>
> Metasploit is an exploitation framework. Use it only against systems you own or have explicit written permission to test. This vault describes lab workflows only. Do not use it against real systems without authorization.

## Introduction

Metasploit Framework is a platform for developing and running exploit, payload, auxiliary, and post-exploitation modules. It is maintained by Rapid7 with a large open-source contributor community. The official documentation at `https://docs.metasploit.com/` was fetched successfully on 2026-11-27.

The documentation covers installation, the console, module types, payload generation, database use, and development. It is organized as a modern documentation site with navigation sections. A learner should start with the framework concepts before attempting a lab exercise.

This note explains the documentation, not exploitation technique. The technical theory behind vulnerabilities belongs in the system and web security modules of the vault.

## Reference record

| Field | Value |
|---|---|
| Official organization | Rapid7 and the Metasploit project |
| Documentation name | Metasploit Framework documentation |
| Official URL | https://docs.metasploit.com/ |
| Purpose | Document framework architecture, console usage, modules, payloads, and development |
| Main sections | Getting started, using the framework, module types, payloads, database, development, payload generation |
| Important technical topics | Exploits, payloads, auxiliary modules, post modules, handlers, workspaces, msfvenom |
| Version information | Framework releases have version numbers; documentation reflects the current framework |
| Target audience | Penetration testers, security students, lab builders, module developers |
| Recommended starting point | Getting started and the module type overview |
| Related vault modules | `02-System-Security`, `06-Operating-System-Security`, `08-Penetration-Testing`, `14-Practical-Labs-and-CTFs`, `15-References-and-Resources` |
| Known limitations | Documentation assumes security vocabulary; results depend on lab setup; product editions differ |
| Last verified | 2026-11-27 |

## Main sections

### Getting started

The getting started material covers installation and first use. It explains how to launch the console and what to expect. A learner should complete this before reading module reference pages.

### Using the framework

This section explains the console, workspaces, the database, and job management. It describes how results are stored and retrieved. The database is useful for keeping a lab engagement organized.

### Module types

Metasploit defines several module types. Exploit modules use a vulnerability to run a payload. Payload modules define what runs after exploitation. Auxiliary modules perform scanning and other tasks without exploitation. Post modules run on a compromised system. Encoder and nop modules support payload construction. The documentation explains each type and its role.

### Payloads and handlers

The payload documentation explains the difference between bind and reverse connections, staged and stageless payloads, and handler setup. These concepts matter in a lab because firewall rules and network topology affect which payload works.

### msfvenom

The payload generation tool has its own documentation. It explains output formats and options. A learner should generate only synthetic payloads for a lab and never run them against a system without permission.

### Development

The development section documents module structure, APIs, and testing. It is for advanced learners who want to build a module.

## Important technical topics

### The module workflow

An authorized lab exercise follows a sequence. Identify a target in a lab you control. Select an auxiliary module to gather information if needed. Select an exploit module that matches the vulnerability. Choose a payload. Configure options. Run the module. Review the result. Record the steps.

The documentation explains the commands for each step. A learner should understand why each step exists, not just memorize commands. This is the difference between tool use and security learning.

### Workspaces and evidence

Workspaces separate different lab engagements. The database stores hosts, services, and results. The documentation explains how to query them. This supports report writing in `08-Penetration-Testing`.

### Verification and impact

A successful module run changes the lab system. The documentation explains what a module does. The learner must decide whether the change is acceptable in the lab. Snapshot virtual machines before running exploit modules.

### Defensive perspective

Every module has a defensive counterpart. An exploit against a service implies a patch or configuration change. The documentation identifies the affected software. Use that information to find the vendor advisory and fix. This connects to `[[NIST-Publications]]` and `[[CIS-Documentation]]`.

## Navigating the documentation

The following diagram shows the route from a lab objective to a documented module.

```mermaid
flowchart TD
  A["Authorized lab objective"] --> B["Open the documentation"]
  B --> C["Identify the module type"]
  C --> D["Read the module options"]
  D --> E["Check payload requirements"]
  E --> F["Snapshot the lab system"]
  F --> G["Run the module"]
  G --> H["Record result and remediation"]
```

The snapshot step is placed before execution. The final remediation step turns an offensive exercise into a learning outcome. A learner should always ask how the issue would be prevented.

A practical sequence for a learner studying a lab service looks like this. Open the documentation. Read the module type overview. Find the relevant auxiliary module. Read its options. Run it against a lab virtual machine. Record the result.

```text
https://docs.metasploit.com/
```

No specific module commands are shown here. Module names and options change, and a command copied without understanding its target is dangerous. Read the current documentation for the module you intend to use.

## Important pages for practical implementation

| Page | What it gives you | When to use it |
|---|---|---|
| Documentation home | Section navigation | Starting a task |
| Getting started | Installation and console basics | First lab session |
| Module type overview | Roles of each module type | Understanding the framework |
| Console guide | Commands and workflow | Running modules |
| Payload documentation | Connection and staging concepts | Selecting a payload |
| msfvenom documentation | Payload generation options | Creating synthetic lab payloads |
| Development guide | Module APIs | Building a module |

> [!warning]+ No production targets
>
> Do not run exploit modules against production systems or systems outside your lab. A module may crash a service. Snapshot first.

## Practical example

A learner wants to understand what information an auxiliary module gathers. Read the module type overview and the relevant module page in the documentation. Snapshot the lab virtual machine. Run the module against that machine. Record the result and identify the defensive change that would address any finding.

```text
1. Read the module documentation
2. Snapshot the lab machine
3. Run the module against the lab machine
4. Record the result
5. Identify the remediation
```

No command output is fabricated. The result depends on your lab. The documentation supplies the module behaviour; the lab supplies the evidence.

## Target audience and prerequisites

The documentation suits learners with system and networking knowledge. A beginner should study `02-System-Security`, `05-Linux-and-Ethical-Hacking-Tools`, and basic networking before using the framework. The vault's authorized lab policy applies to every exercise.

## Reliability and limitations

Metasploit documentation is a primary source maintained by the project. Module availability changes as modules are added, updated, or removed. Check the current documentation rather than an old guide.

The framework does not replace vulnerability analysis. A module working in a lab does not prove a real-world impact. A learner should read the underlying vulnerability description and the vendor advisory.

Product editions differ. Some features belong to paid commercial products. This note describes the framework documentation and does not assume access to a commercial edition.

## Recommended starting point

Read the getting started material and the module type overview. Choose one lab virtual machine. Run a harmless auxiliary module, record the result, and identify the defensive lesson. Only then study exploit modules, and only in the same isolated lab.

For a structured test process, continue with `08-Penetration-Testing` material using path text. For network observation, use `[[Wireshark-Documentation]]` to see what a module sends.

## Related vault notes

- [[Nmap-Documentation]] — an earlier discovery step in an authorized test.
- [[Wireshark-Documentation]] — used to inspect traffic generated in the lab.
- [[CIS-Documentation]] — hardening guidance that addresses common findings.
- [[00-Documentation-Index]] — the entry point for this folder.

Use path text for modules outside this domain. Write `08-Penetration-Testing/` as a folder reference rather than an Obsidian wiki link.

## Questions learners ask

Can I use the framework on my own machine? Yes, if it is a dedicated lab machine. Snapshot it first. Do not use a machine that holds real data.

What is the difference between a payload and an exploit? The exploit uses a flaw to gain execution. The payload defines what runs after that. The documentation explains both.

Does a successful module mean a system is insecure? It means a specific condition existed in that lab at that time. Corroborate and document carefully.

## Common mistakes

The first mistake is running a module without understanding its options. A wrong target setting can affect the wrong lab host. Read the module page and check every option before execution.

The second mistake is skipping the snapshot. Exploit and post modules change a system. A lab virtual machine should be restored after each exercise. The snapshot is the safety net.

The third mistake is treating a successful module run as a complete finding. It shows that a condition existed in the lab. A learner must identify the cause and the remediation. Without that step, the exercise teaches only command use.

The fourth mistake is using a payload without understanding the connection direction. Bind and reverse payloads behave differently. The documentation explains the distinction. Firewall rules in the lab affect which one works.

## Practice plan

A learner should follow a conservative order. Read the getting started material. Launch the console in an isolated lab. Use an auxiliary module for information gathering. Record the result. Only then study an exploit module against a deliberately vulnerable machine.

For each exercise, write four things before running a module: the target, the purpose, the expected change, and the remediation. After the run, write what actually happened. This habit turns a tool session into a learning record.

Pair the framework work with `[[Nmap-Documentation]]` for discovery and `[[Wireshark-Documentation]]` for traffic observation. Pair the remediation step with `[[CIS-Documentation]]` and `[[NIST-Publications]]`.

Use only lab machines. Keep a written authorization record for every exercise. Remove generated artifacts when the lab ends.

## Deep dive: four areas of the framework

### Module types

The documentation separates exploit, payload, auxiliary, post, encoder, and nop modules. An exploit uses a vulnerability. A payload defines what runs afterwards. An auxiliary module performs a task without exploitation. A post module runs on a system already accessed. A learner should know the category before reading a module page, because the options differ by category.

An auxiliary module is the safest place to begin. It teaches the console and the option system without changing a system.

### Payloads and handlers

The payload documentation explains bind and reverse connections. A bind payload listens on the target. A reverse payload connects back to the tester. A staged payload downloads the rest of its code. A learner should understand these ideas before selecting a payload in a lab.

The lab network determines which payload works. Firewalls and address translation affect the connection. The documentation explains the options; the lab shows the result.

### Workspaces and records

The console supports workspaces. A workspace keeps hosts, services, and results together. The database stores these records. A learner should use one workspace per lab exercise and record the purpose in a note.

This habit supports reporting. It also prevents results from different exercises being mixed.

### Defensive translation

Every offensive step has a defensive counterpart. The documentation names the affected software or configuration. A learner should look up the vendor advisory and the hardening guidance. `[[CIS-Documentation]]` and `[[NIST-Publications]]` provide that guidance.

Without this step, a lab exercise teaches only tool use. With it, the exercise teaches security.

## Verification record and scope

The official documentation portal was reached on 2026-11-27. It is recorded in the references. Verification here means the address was reached. It does not mean every module page was rechecked.

No framework version is asserted in this note. Modules are added and removed over time. A learner should check the installed version and open the current documentation before selecting a module. A module name from an old guide may no longer exist.

The documentation describes the framework. It does not provide authorization. Every exercise in this vault requires a dedicated lab and a written scope. Snapshot systems before running modules.

The framework does not replace vulnerability analysis. A successful module shows that a condition existed in the lab. The learner must identify the cause and the fix. `[[CIS-Documentation]]` and `[[NIST-Publications]]` provide that guidance.

This note describes the framework documentation. It does not assume access to a commercial product edition. Check the official product pages for current edition differences.

## Scope and limitations

The documentation describes the framework. It does not provide targets or permission. A learner supplies both in the form of a lab and a written scope. Without those, the tool should not be used.

A module result is condition-specific. It shows that a vulnerability was present in a lab at that time. It does not prove the same result elsewhere. Corroborate and document carefully.

Modules can change system state. Snapshot a lab machine before running one. Keep a backup access method. Remove generated artifacts when the exercise ends.

The documentation assumes security vocabulary. A beginner should learn the underlying concepts first. `[[Nmap-Documentation]]` supports discovery work. `[[Wireshark-Documentation]]` supports traffic observation. `[[CIS-Documentation]]` and `[[NIST-Publications]]` support remediation.

Finally, the framework does not produce a report by itself. The learner writes the report from the evidence and explains both the finding and the fix.

## Final note on study order

Start with auxiliary modules. They teach the console, options, and workspaces without changing a system. Move to exploit modules only after you can explain what each option does. Payload selection comes last because it depends on network understanding.

Keep a written plan for every lab exercise. State the target, the expected change, and the remediation before you run anything. After the exercise, compare the plan with what happened. The difference is where learning occurs.

The framework documentation is one source among several. Discovery is documented in `[[Nmap-Documentation]]`. Traffic observation is documented in `[[Wireshark-Documentation]]`. Defensive guidance is documented in `[[CIS-Documentation]]` and `[[NIST-Publications]]`. Use all four.

## Closing note

Every exercise should end with cleanup. Remove generated payloads, close sessions, and restore the lab snapshot. Record the final state so the next learner starts from a known baseline.

The framework is one part of an authorized test. Scoping, reporting, and remediation are separate skills. The documentation describes the tool; the learner supplies the method.

## References

- [Metasploit Framework documentation](https://docs.metasploit.com/) — Rapid7 and the Metasploit project. Accessed 2026-11-27.
